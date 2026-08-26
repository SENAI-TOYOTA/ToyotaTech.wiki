# Aplicativo Mobile - AWS Backend

## Arquitetura Serverless (SAM - template.yaml)

`AWSTemplateFormatVersion: 2010-09-09`, `Transform: AWS::Serverless-2016-10-31`, Runtime `python3.12`, `MemorySize 256`, `Timeout 10`, `LabRole`.

## Lambdas (4)

| Lambda | CodeUri | Handler | Env | Rotas HTTP API |
|---|---|---|---|---|
| AuthFunction | services/auth/ | handler.lambda_handler | COGNITO_USER_POOL_ID, COGNITO_CLIENT_ID, PROFILE_TABLE_NAME | POST /auth/check-email, /register (201), /login, /verify-email, /resend-verification, /refresh, /set-password + PreSignUp trigger |
| ProfileFunction | services/profile/ | handler.lambda_handler | COGNITO_USER_POOL_ID, COGNITO_CLIENT_ID, PROFILE_TABLE_NAME | GET /profile, PUT /profile, GET /me |
| GarageFunction | services/garage/ | handler.lambda_handler | COGNITO_USER_POOL_ID, COGNITO_CLIENT_ID, GARAGE_TABLE_NAME, PURCHASE_TABLE_NAME, PROFILE_TABLE_NAME | GET /garage/current, PUT /garage/current, POST /garage/resolve, POST /garage/link |
| TrackingFunction | services/tracking/ | handler.lambda_handler | TRACKING_TABLE_NAME, GARAGE_TABLE_NAME | GET /garage/status, POST /garage/ingest |

Todas com `Layers: CommonLayer` e `Role: LabRole`. Cada handler usa `ROUTES` dict e `ApiError`.

## Layer Comum

`CommonLayer`: `ContentUri: layers/common/`, `CompatibleRuntimes: python3.12`

`layers/common/python/common/`:
- `responses.py`: `ApiError`, `response(status, body)` (Decimal handling, CORS), `parse_body`, `log_error`, `require`, `error_body`
- `cognito.py`: `cognito_client` (boto3), `COGNITO_USER_POOL_ID/CLIENT_ID`, `extract_token`, `parse_attributes`, `build_user`, `is_federated`, `link_provider`, `get_user_by_access_token`, `initiate_auth`
- `cognito_users.py`: `scan_by_email`, `find_by_email` (admin_get_user + list_users Filter email + scan), `find_local_by_email`, `link_federated_if_needed`
- `ddb.py`: `dynamodb_resource`, `get_table(name)`

Sem regra de negócio no layer; sem import cross-service.

## HTTP API

`AWS::Serverless::HttpApi` com `CorsConfiguration`: `AllowOrigins *`, `AllowHeaders Content-Type,Authorization`, `AllowMethods OPTIONS,GET,POST,PUT`.

Saída `ApiUrl`: `https://${HttpApi}.execute-api.${AWS::Region}.${AWS::URLSuffix}`

## DynamoDB (4 tabelas PAY_PER_REQUEST)

| Tabela | PK / SK | GSIs | Uso |
|---|---|---|---|
| ProfilesTable | userId (S) HASH | - | fullName, birthDate, cpf, updatedAt (int) |
| GarageTable | userId (S) HASH | - | order, vehicle, financing, documents, recalls, tracking, trackingUpdatedAt |
| PurchasesTable | purchaseId (S) HASH | email-index (email HASH), cpf-index (cpf HASH), orderId-index (orderId HASH), userId-index (userId HASH) | purchaseId, orderId, userId, chassi, email, cpf - queried por `purchases.py`/`resolver.py` |
| TrackingTable | vehicleId (S) HASH, timestamp (N) RANGE | - | vehicleId, timestamp, receivedAt, payload - escrita por `ingest.py`/`store.py`, leitura `latest_event()` |

## Cognito

- `UserPool`: `ToyotatechUserPool`, `AutoVerifiedAttributes: email`, `LambdaConfig PreSignUp: AuthFunction.Arn`
- `UserPoolClient`: `toyotatech-client`, `GenerateSecret: false`, `ExplicitAuthFlows: ALLOW_USER_PASSWORD_AUTH, ALLOW_REFRESH_TOKEN_AUTH`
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

`TrackingFunction` aceita `POST /garage/ingest` (HTTP) e invocação direta IoT (sem `requestContext`). `ingest.extract_iot_tracking_payload` + `coerce_iot_tracking_payload` normaliza formatos variados; `store` grava em `TrackingTable`; `GET /garage/status` mescla evento mais recente se `receivedAt >= trackingUpdatedAt`.

## Legado

`apps/server/legacy/auth_handler.py` (monolito 2135 linhas) preservado como referência. Exclusão prevista Issue #234 após validação SAM.
