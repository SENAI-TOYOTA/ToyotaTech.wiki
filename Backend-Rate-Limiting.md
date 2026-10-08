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

## Lacuna conhecida — `POST /garage/ingest` sem proteção

Issue [#264](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/264). Registrado aqui porque esta página é a referência de segurança do backend.

A rota `POST /garage/ingest` (`TrackingFunction`) acumula três ausências:

| | `ingest` | demais rotas |
|---|---|---|
| `authenticated_user()` | **não** | sim |
| authorizer JWT no template | **não** | — |
| token bucket | **não** | `/auth/*` tem |

Ou seja: **quem souber um chassi consegue sobrescrever o tracking daquele veículo**, e a chamada não passa por nenhum limite próprio além do `Burst 10 / Rate 20` da stage.

Mitigações já aplicadas:
- **Custo:** o `find_garage_by_chassi` não varre mais a tabela. Era dois `table.scan(...)` completos por chamada, hoje é uma query no `chassi-index` (issue #262). O custo por request caiu ordens de grandeza.
- **Visibilidade:** todo ingest loga a referência do veículo com `requestId`/`method`/`path`/`sourceIp`, nos casos aceito e recusado. O caso recusado é a assinatura de varredura de chassis válidos (commit `977c395`).

**O que continua aberto:** a escrita anônima. Exige decidir **quem tem permissão para ingerir** — o endpoint tem cara de fonte IoT, então exigir JWT de usuário quebraria o consumidor real. Rate limit próprio também continua pendente, porque o dimensionamento do bucket (`CAPACITY 20`, refill 1/s) foi feito para `/auth/*` e pode barrar ingest legítimo da fábrica.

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
