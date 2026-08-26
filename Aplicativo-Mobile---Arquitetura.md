# Aplicativo Mobile - Arquitetura

## Diagrama Geral

```
Mobile App (Expo/React Native)
    |
    v
API Gateway HTTP API (CORS: *, Content-Type, Authorization)
    |
    +---> AuthFunction (Python 3.12 + CommonLayer) ---> Cognito User Pool + ProfilesTable
    +---> ProfileFunction ------------------------------> Cognito + ProfilesTable
    +---> GarageFunction ------------------------------> GarageTable + PurchasesTable + ProfilesTable
    +---> TrackingFunction ----------------------------> TrackingTable + GarageTable
            |
            +---> CommonLayer (layers/common/python/common: responses, cognito, cognito_users, ddb)
```

API Gateway roteia direto por path/método. Cada Lambda resolve via `ROUTES` e retorna `response()` padronizado. Erros via `ApiError`.

## Fluxo de Comunicação

1. App chama `apiRequest()` com `EXPO_PUBLIC_API_URL` + `Authorization: Bearer <accessToken>`
2. HTTP API encaminha para Lambda correspondente (sem monolito)
3. Lambda valida config (`COGNITO_USER_POOL_ID`, etc.), extrai token, opera Cognito/DynamoDB via Layer
4. Retorna JSON padronizado (CORS habilitado) para o app

## Lambdas e Rotas (template.yaml)

| Lambda | Handler | Rotas |
|---|---|---|
| AuthFunction | services/auth/handler.lambda_handler | POST /auth/check-email, /auth/register (201), /auth/login, /auth/verify-email, /auth/resend-verification, /auth/refresh, /auth/set-password + trigger PreSignUp |
| ProfileFunction | services/profile/handler.lambda_handler | GET /profile, PUT /profile, GET /me |
| GarageFunction | services/garage/handler.lambda_handler | GET /garage/current, PUT /garage/current, POST /garage/resolve, POST /garage/link |
| TrackingFunction | services/tracking/handler.lambda_handler | GET /garage/status, POST /garage/ingest (+ payload IoT direto sem requestContext) |

## Camadas

| Camada | Responsabilidade |
|---|---|
| App | Interface, navegação, estados, chamadas de serviço |
| Services | `services/api.ts` única camada HTTP (timeout 15s, ApiError), `auth.ts`, `garage.ts`, `profile.ts` |
| Context | `AuthContext.tsx` estado global, SecureStore, refresh automático |
| HTTP API | Roteamento direto, CORS, sem authorizer Lambda (validação via token nas Lambdas) |
| Lambdas | Lógica de domínio isolada, sem import cross-service, tratamento único ApiError |
| Layer comum | Helpers genéricos: `responses.py` (response, ApiError, parse_body), `cognito.py`, `cognito_users.py`, `ddb.py` |
| DynamoDB | 4 tabelas PAY_PER_REQUEST (ver AWS Backend) |
| Cognito | User Pool + UserPoolClient (ALLOW_USER_PASSWORD_AUTH, ALLOW_REFRESH_TOKEN_AUTH), trigger PreSignUp → AuthFunction |

## Cross-Service e Layer

- Nenhum import entre `services/*`. Código compartilhado apenas via `layers/common`.
- Regra de negócio fica nos `flows.py` de cada service; helpers genéricos no layer.
- `legacy/auth_handler.py` mantido como referência até migração completa (Issue #234).
