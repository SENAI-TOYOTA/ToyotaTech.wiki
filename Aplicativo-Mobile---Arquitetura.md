# Aplicativo Mobile - Arquitetura

## Diagrama Geral

```
Mobile App (Expo/React Native)
    |
    v
API Gateway HTTP API (CORS + throttle 50/100)
    |
    +---> AuthFunction (Python 3.12 + CommonLayer)
    |         |-- rate limit token bucket (AuthRateLimitTable)
    |         +--> Cognito User Pool + ProfilesTable
    +---> ProfileFunction ------------------------------> Cognito + ProfilesTable
    +---> GarageFunction ------------------------------> GarageTable + PurchasesTable + ProfilesTable
    +---> TrackingFunction ----------------------------> TrackingTable + GarageTable
            |
            +---> CommonLayer (responses, cognito, cognito_users, ratelimit, ddb)
```

API Gateway roteia por path/método. Cada Lambda resolve via `ROUTES` e retorna `response()` padronizado. Erros via `ApiError`.

## Fluxo de Comunicação

1. App chama `apiRequest()` com `EXPO_PUBLIC_API_URL` + `Authorization: Bearer <accessToken>`
2. HTTP API aplica CORS/throttle e encaminha para a Lambda
3. Auth: `enforce_rate_limit` por IP+rota antes do `flows.*`
4. Lambda valida config, extrai token, opera Cognito/DynamoDB via Layer
5. Retorna JSON padronizado (429 inclui `retryAfter` + `Retry-After`)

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
| Services | `services/api.ts` única camada HTTP (timeout 15s, ApiError + renovação transparente), `auth.ts`, `garage.ts`, `profile.ts`, `tracking.ts`, e a sessão em `sessionStorage.ts` / `sessionStore.ts` |
| Context | `AuthContext.tsx` estado global, SecureStore, refresh automático |
| HTTP API | Roteamento, CORS, throttle stage; sem authorizer Lambda (token validado nas Lambdas) |
| Lambdas | Lógica de domínio isolada, sem import cross-service, tratamento único ApiError |
| Layer comum | Helpers: `responses.py`, `cognito.py`, `cognito_users.py`, `ratelimit.py`, `ddb.py` |
| DynamoDB | 5 tabelas PAY_PER_REQUEST (ver AWS Backend) |
| Cognito | User Pool + UserPoolClient, trigger PreSignUp → AuthFunction |

## Cross-Service e Layer

- Nenhum import entre `services/*`. Código compartilhado apenas via `layers/common`.
- Regra de negócio nos `flows.py`; helpers genéricos no layer.
- Rate limit e mapeamento 429 documentados em [Rate Limiting](Backend-Rate-Limiting).
- ~~`legacy/auth_handler.py`~~ — **removido**. A issue #234 está fechada e o arquivo não existe mais no repo.
