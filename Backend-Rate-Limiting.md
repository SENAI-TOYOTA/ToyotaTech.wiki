# Rate Limiting e Segurança

Issue [#260](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/260) — mitigação de enumeração e brute-force em check-email / login / register / verify.

> **O token bucket só cobre `/auth/*`.** As demais rotas dependem apenas do throttle da stage. Ver "Lacuna conhecida" no fim.

## Camadas

| Camada | Regra | Onde |
|---|---|---|
| HTTP API | Burst **10** / Rate **20** req/s (por stage) | `template.yaml` → `DefaultRouteSettings` |
| Lambda (token bucket) | **20** tokens por `route#ip`, refill **1/s**, TTL **1h** — **só `/auth/*`** | `common/ratelimit.py` |
| Cognito | `LimitExceededException` / `TooManyRequestsException` → **429** | `flows.py` + `handler.THROTTLING_CODES` |
| WAF | **Fora de escopo** (ver abaixo) | — |

> O plano original pedia Burst 50 / Rate 100. **O que está no ar é 10/20**, porque 50/100 é acima do teto do lab da AWS Academy. Confirmado com `apigatewayv2 get-stage` em 2026-10-07 e 2026-10-08. Não "corrigir" o template para casar com o plano — o limite do lab não permite.

## WAF — decisão

`AWS::WAFv2::WebACLAssociation` só aceita ARN de **REST API** (`/restapis/.../stages/...`). O projeto usa **HTTP API** (`/apis/...`). Migrar para REST por causa do WAF foi descartado (custo/complexidade no lab). Entrega: throttle da stage + token bucket na Lambda. Documentado na issue #260.

## Token bucket (`ratelimit.py`)

- Chave: `pk = "{METHOD} {path}#{sourceIp}"`
- Criação condicional `attribute_not_exists(pk)`; consumo com CAS (`tokens` + `last_refill`)
- Numéricos como `Decimal` (DynamoDB rejeita `float`)
- Atributo reservado `ttl` → `ExpressionAttributeNames={"#ttl": "ttl"}`
- Sem tabela / sem IP (`RATE_LIMIT_TABLE_NAME` vazio) → no-op (testes e dev)

### Fail policy

| Falha | Comportamento |
|---|---|
| Sem tokens | `ApiError(429, "Muitas requisições.", {retryAfter})` |
| Throughput Dynamo (`ProvisionedThroughputExceeded`, `ThrottlingException`, `RequestLimitExceeded`, `ServiceUnavailable`) | **fail-open** (libera request) |
| Outros `ClientError` da store no handler | log + **fail-open** (disponibilidade da auth) |
| Cognito throttle | 429 + `Retry-After: 60` |

**Racional:** erro do armazenamento de rate limit não pode derrubar o login.

## Resposta 429

```json
{ "message": "Muitas requisições.", "retryAfter": <segundos> }
```

Headers: `Retry-After: <segundos>` (Lambda) + CORS `Access-Control-Expose-Headers: Retry-After` (**template** — API Gateway ignora headers de expose vindos só da Lambda).

Body `retryAfter` é fallback confiável quando o browser não expõe o header.

## Onde vale

Todas as rotas do AuthFunction (rate limit por rota, não global):  
`check-email`, `register`, `login`, `verify-email`, `resend-verification`, `refresh`, `set-password`.

OPTIONS e PreSignUp não passam pelo bucket.

**Não vale para:** `/me`, `/profile`, `/garage/*`. Essas rotas só têm o throttle da stage.

## `POST /garage/ingest` — chave compartilhada

Issue [#264](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/264). Registrado aqui porque esta página é a referência de segurança do backend.

**A escrita anônima está fechada no código** (`9c8a26d`, CI 4/4 verde). O deployed ainda não recebeu o commit — ver [Handoff](Handoff).

A rota `POST /garage/ingest` (`TrackingFunction`) **não** usa JWT de usuário, por desenho. O único chamador é o simulador IoT (`infra/docker/simulador/simulador.py`), não o app — `apps/mobile/services/tracking.ts` só chama `/garage/status`. Exigir token de cliente para telemetria de fábrica é desenhado ao contrário.

| | `ingest` | demais rotas |
|---|---|---|
| `authenticated_user()` | **não** (por desenho) | sim |
| chave no header `X-Ingest-Key` | **sim** | — |
| authorizer JWT no template | **não** (por desenho) | — |
| token bucket | **não** | `/auth/*` tem |

### Onde a chave mora

O valor vive em SSM `SecureString` (`/toyotatech/garage/ingest/key`) e é lido por `common/ingest_key.py` com `hmac.compare_digest`, em cache por execução (1 leitura de SSM por cold start).

**Só o nome do parâmetro vai para variável de ambiente** (`INGEST_KEY_PARAMETER_NAME`), nunca o valor — env var de Lambda é legível por `lambda:GetFunctionConfiguration`.

O nome não está em `_validate_config()`, que roda para a função inteira: um erro de configuração da fábrica derrubaria `/garage/status`, o caminho do cliente, que nada tem com isso.

### Falha fechada

| Situação | Resultado |
|---|---|
| header ausente | 401 |
| header errado | 401 |
| `INGEST_KEY_PARAMETER_NAME` vazio | 500 `Parâmetro da chave de ingest não configurado.` |
| valor vazio no SSM | 500 `Chave de ingest vazia no SSM.` |
| SSM sem permissão / `ParameterNotFound` | 500 `Chave de ingest indisponível no SSM.` |

O ingest nunca segue sem chave. Os testes verificam que `put_item` não acontece em nenhum desses casos, não só o status.

### Caminho de invocação direta IoT — removido

O handler aceitava evento sem `requestContext` e gravava direto, sem passar pela rota. O template **não declara trigger IoT**, então esse caminho só era alcançável por `lambda:InvokeFunction` — que já é uma fronteira de confiança IAM — e mantê-lo dava um segundo caminho a proteger. Removidos `extract_iot_tracking_payload` e `TRACKING_FIELDS` com ele. `coerce_iot_tracking_payload` continua, porque `/garage/ingest` usa o mesmo normalizador.

### O simulador precisa da chave

`INGEST_KEY` no `docker-compose.yml`, no mesmo formato do `INGEST_URL`. Sem ela o simulador não envia nada e avisa no log — enviar sem chave só produziria 401, engolido pelo `except` do `enviar_ingestao`.

### Continue aberto

**Rate limit próprio no ingest.** O bucket é opt-in por variável de ambiente e chaveado por `route#ip` (`common/ratelimit.py`), então a fábrica inteira cairia num balde só. O dimensionamento atual (`CAPACITY 20`, refill 1/s) foi feito para `/auth/*` e pode barrar ingest legítimo. Precisa do padrão real de chamadas da fábrica.

**A permissão de SSM do `LabRole` não foi verificada.** O papel é do lab, suas políticas não são legíveis pelo usuário do Academy (`Pvoclabs1` nega `iam:GetPolicyVersion`) e `simulate-principal-policy` não está disponível. Se faltar `ssm:GetParameter`, o primeiro request dá 500 com a mensagem dizendo isso — falha fechada, mas o ingest fica fora até ser concedido.

### Correção de redação

A issue diz que quem sabe um chassi "sobrescreve o tracking". O ingest não sobrescreve nada: `save_event` só faz `put_item` numa tabela append-only. Quem sobrescreve é a **leitura** — `/garage/status` sobrepõe o evento mais recente ao `garage.tracking` quando `receivedAt >= trackingUpdatedAt`. O dano é observável e real; o mecanismo está na projeção, não na escrita.

## Smoke (produção, conta Academy)

- Baseline: 200  
- Burst paralelo (necessário — refill 1/s; egress do lab com 2 IPs): dezenas de 429 + 200  
- Confirmação: `HTTP/2 429`, `retry-after: 1`

## Testes

- `apps/server/services/auth/test_rate_limit.py`
- `test_register_worst_case.py`, `test_login_worst_case.py` (throttling Cognito → 429)
- `test_auth_functional.py`

Rodar: `ruff check apps/server` e `python3 -m pytest apps/server -q` (auth, tracking e tests/contract — **216 testes** em 2026-10-08)

## Pendência operacional

Conta AWS Academy ficou desativada em **2026-09-23** e voltou em **2026-10-06**. Ficou desligada de novo na madrugada de 2026-10-08 e o senhor religou: com o lab fora, **as quatro Lambdas respondem 500** (`Internal Server Error` do API Gateway), enquanto `OPTIONS` segue 204 porque é tratado no gateway. Stack e pool do Cognito sobreviveram.

Throttle real da stage: `BurstLimit 10` / `RateLimit 20` (o plano original pedia 50/100 — ver a nota na tabela de camadas).
