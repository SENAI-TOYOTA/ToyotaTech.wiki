# Rate Limiting e Segurança (`/auth/*`)

Issue [#260](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/260) — mitigação de enumeração e brute-force em check-email / login / register / verify.

## Camadas

| Camada | Regra | Onde |
|---|---|---|
| HTTP API | Burst **50** / Rate **100** req/s (por stage) | `template.yaml` → `DefaultRouteSettings` |
| Lambda (token bucket) | **20** tokens por `route#ip`, refill **1/s**, TTL **1h** | `common/ratelimit.py` |
| Cognito | `LimitExceededException` / `TooManyRequestsException` → **429** | `flows.py` + `handler.THROTTLING_CODES` |
| WAF | **Fora de escopo** (ver abaixo) | — |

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

## Smoke (produção, conta Academy)

- Baseline: 200  
- Burst paralelo (necessário — refill 1/s; egress do lab com 2 IPs): dezenas de 429 + 200  
- Confirmação: `HTTP/2 429`, `retry-after: 1`

## Testes

- `apps/server/services/auth/test_rate_limit.py`
- `test_register_worst_case.py`, `test_login_worst_case.py` (throttling Cognito → 429)
- `test_auth_functional.py`

Rodar: `ruff check apps/server` e `python3 -m pytest apps/server -q` (auth, tracking e tests/contract — 202 testes)

## Pendência operacional

Conta AWS Academy ficou desativada em **2026-09-23** e voltou em **2026-10-06**. Nesse meio tempo a stack foi criada do zero e recriada: hoje está `UPDATE_COMPLETE`, com `ExposeHeaders` e 429 validados ao vivo. Throttle real da stage: `BurstLimit 10` / `RateLimit 20` (o plano original pedia 50/100).
