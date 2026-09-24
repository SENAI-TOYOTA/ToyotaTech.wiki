# Aplicativo Mobile - Serviços

## api.ts - Camada HTTP Base (única)

- `apiRequest<T>(path, options)`: fetch genérico
- Timeout: 15s (AbortController → ApiError 408)
- URL base: `EXPO_PUBLIC_API_URL`
- Headers: `Content-Type: application/json` + `Authorization: Bearer <token>` se fornecido
- Classe `ApiError extends Error { status: number }`
- Suporte: GET, POST, PUT
- **429:** corpo inclui `retryAfter`; tratar com backoff (não mascarar como erro genico)

## auth.ts - Autenticação

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `checkEmail(email)` | /auth/check-email | POST | AuthFunction |
| `register(payload)` | /auth/register | POST | AuthFunction (201) |
| `login(payload)` | /auth/login | POST | AuthFunction |
| `fetchMe(token)` | /me | GET | ProfileFunction |
| `verifyEmail(payload)` | /auth/verify-email | POST | AuthFunction |
| `resendVerification(email)` | /auth/resend-verification | POST | AuthFunction |
| `refreshSession(payload)` | /auth/refresh | POST | AuthFunction |
| `setPassword(token, payload)` | /auth/set-password | POST | AuthFunction |

Todas sujeitas a rate limit por IP+rota (ver [Rate Limiting](Backend-Rate-Limiting)).

## garage.ts - Garagem

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `fetchGarageCurrent(token)` | /garage/current | GET | GarageFunction |
| `fetchGarageStatus(token)` | /garage/status | GET | TrackingFunction |
| `resolveGarage(token)` | /garage/resolve | POST | GarageFunction |
| `linkGaragePurchase(token, ...)` | /garage/link | POST | GarageFunction |

## profile.ts - Perfil

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `fetchProfile(token)` | /profile | GET | ProfileFunction |
| `updateProfile(token, payload)` | /profile | PUT | ProfileFunction |

## tracking.ts - Tracking Mockado (dev apenas)

- `fetchTrackingStatus` — delay 1s, steps estáticos
- Produção: `garage.ts#fetchGarageStatus` (GET /garage/status)
