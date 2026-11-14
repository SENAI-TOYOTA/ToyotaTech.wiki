# Backend Serverless

Backend em `apps/server/` — AWS SAM, Lambda Python 3.12, API Gateway HTTP API, DynamoDB, Cognito. Branch de trabalho: `develop`.

## Stack

| Item | Valor |
|---|---|
| Runtime | Python 3.12 |
| IaC | AWS SAM (`template.yaml`) |
| API | HTTP API (API Gateway v2), stage `$default` |
| Auth | Cognito User Pool + App Client (sem secret) |
| Layer | `CommonLayer` (`layers/common/`) |
| IAM | `LabRole` existente (sem Role nova no template) |
| Memória / timeout | 256 MB / 10 s |

## Lambdas

| Lambda | Função fixa | Domínio |
|---|---|---|
| AuthFunction | `toyotatech-auth` | `/auth/*` + trigger PreSignUp |
| ProfileFunction | — | `/profile`, `/me` |
| GarageFunction | — | `/garage/current`, `resolve`, `link` |
| TrackingFunction | `toyotatech-TrackingFunction-NNdZQ6D6oxPp` | `/garage/status`, `ingest` |

Só a `AuthFunction` declara `FunctionName`. As outras três recebem nome gerado pelo SAM, com sufixo que **muda a cada deploy** — o `toytatech-profile` do Handoff nunca existiu. Para inspecionar concorrência, use os nomes de `lambda list-functions`, não os do template.

Handlers usam dict `ROUTES` + `ApiError`. Sem import entre `services/*`.

## Rotas HTTP

| Método | Path | Sucesso |
|---|---|---|
| POST | `/auth/check-email` | 200 |
| POST | `/auth/register` | 201 |
| POST | `/auth/login` | 200 |
| POST | `/auth/verify-email` | 200 |
| POST | `/auth/resend-verification` | 200 |
| POST | `/auth/refresh` | 200 |
| POST | `/auth/set-password` | 200 |
| GET/PUT | `/profile` | 200 |
| GET | `/me` | 200 |
| GET/PUT | `/garage/current` | 200 |
| POST | `/garage/resolve`, `/garage/link` | 200 |
| GET | `/garage/status` | 200 |
| POST | `/garage/ingest` | 200 (exige `X-Ingest-Key`; sem chave 401; payload inválido 400; acima de 16KB 413) |

OPTIONS → 204 no handler; CORS de fato gerenciado pelo **HTTP API** (`CorsConfiguration`).

## Layer comum (`layers/common/python/common/`)

| Módulo | Papel |
|---|---|
| `responses.py` | `ApiError`, `response(status, body, headers?)`, CORS, `parse_body`, `log_error`, `require`, `error_body` |
| `cognito.py` | Cliente Cognito, token, atributos, `initiate_auth`, `is_federated` |
| `cognito_users.py` | `find_by_email` (admin_get_user + Filter escape + fallback), sem full scan |
| `ratelimit.py` | Token bucket DynamoDB por `route#ip` |
| `ddb.py` | `get_table(name)` |

CORS no Lambda é sobrescrito pelo API Gateway. `ExposeHeaders: [Retry-After]` precisa estar no template.

## DynamoDB (5 tabelas, PAY_PER_REQUEST)

| Tabela | Chave | Uso |
|---|---|---|
| AuthRateLimitTable | `pk` HASH, TTL `ttl` | Bucket de tokens rate limit (`route#ip`) |
| ProfilesTable | `userId` | Perfil e reservas de CPF (`userId = cpf#<cpf>`, com `ownerUserId`) |
| GarageTable | `userId` + GSI `chassi-index` | Veículo/documentos do usuário. O índice existe para o ingest localizar por chassi sem varrer a tabela |
| PurchasesTable | `purchaseId` + 4 GSIs | Pedidos (email, cpf, orderId, userId) |
| TrackingTable | `vehicleId` + `timestamp` | Eventos IoT de produção; `put_item` condicional por timestamp |

> **Unicidade de CPF (2026-11-13, #295):** a reserva é um item `cpf#<cpf>` na ProfilesTable, gravado com `PutItem` condicional; colisão retorna 409. A liberação compensatória só ocorre em falha condicional definitiva em que o perfil não ficou com o CPF alvo; falhas transientes preservam a reserva. O backfill de 2026-11-13 criou reservas para os perfis existentes e encontrou 1 duplicidade legada (2 perfis com o mesmo CPF). Leitores atuais usam `get_item` por `userId`; qualquer `scan` futuro deve filtrar o prefixo `cpf#`.

## Cognito

- Pool `ToyotatechUserPool`, verificação de e-mail automática
- Client `toyotatech-client`: `ALLOW_USER_PASSWORD_AUTH`, `ALLOW_REFRESH_TOKEN_AUTH`, sem secret
- PreSignUp → ARN nomeado `toyotatech-auth` (evita ciclo CFN no trigger)
- Env na AuthFunction: `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `COGNITO_REGION`, `PROFILE_TABLE_NAME`, `RATE_LIMIT_TABLE_NAME`, `ALLOWED_ORIGIN`

## CORS (template)

```
AllowOrigins: AllowedOrigin (param, default *)
AllowHeaders: Content-Type, Authorization
AllowMethods: OPTIONS, GET, POST, PUT
ExposeHeaders: Retry-After
```

## Outputs

`ApiUrl`, `UserPoolId`, `UserPoolClientId` → `.env` mobile (`EXPO_PUBLIC_*`).

## Fluxo de request (auth)

1. HTTP API roteia path/método → AuthFunction  
2. OPTIONS → 204  
3. `enforce_rate_limit(sourceIp, "METHOD /path")` → 429 se sem tokens  
4. Rota `flows.*`  
5. `ApiError` / Cognito throttling → corpo + header `Retry-After`  
6. Sucesso → `response(ROUTE_STATUS...)`

## Referências de código

- `apps/server/template.yaml`
- `apps/server/services/auth/{handler,flows,federation}.py`
- `apps/server/layers/common/python/common/{responses,cognito,cognito_users,ratelimit,ddb}.py`
