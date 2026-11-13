# Aplicativo Mobile - AWS Backend

## Arquitetura Serverless (SAM - template.yaml)

`AWSTemplateFormatVersion: 2010-09-09`, `Transform: AWS::Serverless-2016-10-31`, Runtime `python3.12`, `MemorySize 256`, `Timeout 10`, `LabRole`.

Detalhe técnico: [Backend Serverless](Backend-Serverless) · [Rate Limiting](Backend-Rate-Limiting)

## Lambdas (4)

| Lambda | CodeUri | Handler | Env | Rotas HTTP API |
|---|---|---|---|---|
| AuthFunction (`toyotatech-auth`) | services/auth/ | handler.lambda_handler | COGNITO_USER_POOL_ID, COGNITO_CLIENT_ID, COGNITO_REGION, PROFILE_TABLE_NAME, RATE_LIMIT_TABLE_NAME | POST /auth/check-email, /register (201), /login, /verify-email, /resend-verification, /refresh, /set-password + PreSignUp trigger |
| ProfileFunction | services/profile/ | handler.lambda_handler | COGNITO_USER_POOL_ID, COGNITO_CLIENT_ID, PROFILE_TABLE_NAME | GET /profile, PUT /profile, GET /me |
| GarageFunction | services/garage/ | handler.lambda_handler | COGNITO_USER_POOL_ID, COGNITO_CLIENT_ID, GARAGE_TABLE_NAME, PURCHASE_TABLE_NAME, PROFILE_TABLE_NAME | GET /garage/current, PUT /garage/current, POST /garage/resolve, POST /garage/link |
| TrackingFunction | services/tracking/ | handler.lambda_handler | TRACKING_TABLE_NAME, GARAGE_TABLE_NAME, INGEST_KEY_PARAMETER_NAME | GET /garage/status, POST /garage/ingest |

Todas com `Layers: CommonLayer` e `Role: LabRole`. Cada handler usa `ROUTES` dict e `ApiError`.

## Layer Comum

`CommonLayer`: `ContentUri: layers/common/`, `CompatibleRuntimes: python3.12`

`layers/common/python/common/`:
- `responses.py`: `ApiError`, `response(status, body, headers?)` (Decimal, CORS, optional headers), `parse_body`, `log_error`, `require`, `error_body`
- `cognito.py`: `cognito_client` (boto3), `COGNITO_USER_POOL_ID/CLIENT_ID`, `extract_token`, `parse_attributes`, `build_user`, `is_federated`, `link_provider`, `get_user_by_access_token`, `initiate_auth`
- `cognito_users.py`: `find_by_email` (admin_get_user + list_users Filter com escape de `\` e `"`; sem full scan), `find_local_by_email`, `link_federated_if_needed`
- `ratelimit.py`: token bucket DynamoDB por `route#ip` (ver [Rate Limiting](Backend-Rate-Limiting))
- `ingest_key.py`: `require_ingest_key(event)` — chave compartilhada do ingest, lida de SSM `SecureString` com `hmac.compare_digest`, cache com TTL de 300s, falha fechada
- `ddb.py`: `dynamodb_resource`, `get_table(name)`

Sem regra de negócio no layer; sem import cross-service.

## HTTP API

`AWS::Serverless::HttpApi`, stage `$default`.

- **Throttle:** `DefaultRouteSettings` Burst 10 / Rate 20
- **CORS** (propriedade do API Gateway; ignora headers de expose da Lambda):
  - `AllowOrigins`: parâmetro `AllowedOrigin` (default `*`)
  - `AllowHeaders`: Content-Type, Authorization
  - `AllowMethods`: OPTIONS, GET, POST, PUT
  - `ExposeHeaders`: **Retry-After**

Saída `ApiUrl`: `https://${HttpApi}.execute-api.${AWS::Region}.${AWS::URLSuffix}`

## DynamoDB (5 tabelas PAY_PER_REQUEST)

| Tabela | PK / SK | GSIs | Uso |
|---|---|---|---|
| AuthRateLimitTable | pk (S) HASH, TTL `ttl` | - | tokens, last_refill — bucket por `METHOD /path#ip` |
| ProfilesTable | userId (S) HASH | - | fullName, birthDate, cpf, updatedAt (int) |
| GarageTable | userId (S) HASH | **chassi-index** (chassi HASH) | order, vehicle, financing, documents, recalls, tracking, trackingUpdatedAt, **chassi (topo)** |
| PurchasesTable | purchaseId (S) HASH | email-index, cpf-index, orderId-index, userId-index | purchaseId, orderId, userId, chassi, email, cpf |
| TrackingTable | vehicleId (S) HASH, timestamp (N) RANGE | - | vehicleId, timestamp, receivedAt, payload |

> **`chassi` desnormalizado no topo do item do `GarageTable`** (commit `551b275`, issue #262). O `chassi` vivia em `vehicle.chassi`, e **GSI do DynamoDB não indexa atributo aninhado** — sem um atributo de topo não há índice possível. Por isso os dois caminhos de escrita (`garage/demo.py#build_garage` e `garage/projection.py#project_garage`) gravam `chassi` também na raiz.

Item legado escrito antes da mudança **não tem** o atributo e fica invisível para o ingest até passar por backfill.
`find_garage_by_chassi` faz **uma query** no índice — antes eram dois `table.scan(...)` de tabela inteira por chamada.

## Cognito

- `UserPool`: `ToyotatechUserPool`, `AutoVerifiedAttributes: email`
- `LambdaConfig.PreSignUp`: ARN nomeado `function:toyotatech-auth` (evita ciclo CFN)
- `UserPoolClient`: `toyotatech-client`, `GenerateSecret: false`, `ALLOW_USER_PASSWORD_AUTH`, `ALLOW_REFRESH_TOKEN_AUTH`
- `AuthFunctionCognitoPermission`: `Principal: cognito-idp.amazonaws.com`, `SourceArn: UserPool.Arn`

## Variáveis de Ambiente (Mobile .env)

| Variável | Descrição | Origem |
|---|---|---|
| EXPO_PUBLIC_API_URL | URL HTTP API | Outputs.ApiUrl |
| EXPO_PUBLIC_AWS_REGION | us-east-1 | AWS::Region |
| EXPO_PUBLIC_COGNITO_USER_POOL_ID | User Pool ID | Outputs.UserPoolId |
| EXPO_PUBLIC_COGNITO_CLIENT_ID | App Client ID | Outputs.UserPoolClientId |
| EXPO_PUBLIC_COGNITO_DOMAIN | Cognito Hosted UI domain | Config manual (Google IdP) |

## Ingest Tracking

`TrackingFunction` aceita `POST /garage/ingest` por HTTP, protegido pela chave `X-Ingest-Key` (ver [Rate Limiting](Backend-Rate-Limiting)). `ingest.coerce_iot_tracking_payload` normaliza os formatos de fábrica; `store` grava em `TrackingTable`; `GET /garage/status` mescla o evento mais recente se o `timestamp` do evento for maior que `trackingUpdatedAt` (fallback `receivedAt` para eventos legados) e repara a projeção da Garage. A invocação direta IoT (evento sem `requestContext`) foi removida no `9c8a26d`.

## Legado

~~`apps/server/legacy/auth_handler.py`~~ — **removido** (issue #234 fechada). O monolito C# e esse handler Python não existem mais no repo.
