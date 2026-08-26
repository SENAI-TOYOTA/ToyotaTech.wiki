# Aplicativo Mobile - Serviços

## api.ts - Camada HTTP Base (única)

- `apiRequest<T>(path, options)`: fetch genérico
- Timeout: 15s (AbortController → ApiError 408)
- URL base: `EXPO_PUBLIC_API_URL` (trim + remove trailing /) - erro se não configurada
- Headers: `Content-Type: application/json` + `Authorization: Bearer <token>` se fornecido
- Classe `ApiError extends Error { status: number }`
- Suporte: GET, POST, PUT
- Parse: `response.text()` → `JSON.parse`, log em `__DEV__` se inválida
- Log de erro suprimível via `suppressErrorLog` (usado em refresh/fetchMe)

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

Todas via `apiRequest`. `fetchMe`/`refreshSession` aceitam `suppressErrorLog`.

## garage.ts - Garagem

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `fetchGarageCurrent(token)` | /garage/current | GET | GarageFunction |
| `fetchGarageStatus(token)` | /garage/status | GET | TrackingFunction |
| `resolveGarage(token)` | /garage/resolve | POST | GarageFunction |
| `linkGaragePurchase(token, {purchaseId|orderId})` | /garage/link | POST | GarageFunction |

`fetchGarageStatus` retorna `{ tracking: TrackingInfo }`, mesclando `GarageTable.tracking` + último evento `TrackingTable` se `receivedAt >= trackingUpdatedAt`.

## profile.ts - Perfil

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `fetchProfile(token)` | /profile | GET | ProfileFunction |
| `updateProfile(token, payload)` | /profile | PUT | ProfileFunction |

Validação de `birthDate`/`cpf` no backend (`validation.py`), `updatedAt` como int.

## tracking.ts - Tracking Mockado (dev apenas)

- `fetchTrackingStatus(vehicleId): Promise<TrackingInfo>` - delay 1s, steps estáticos (Início → Pintura → Montagem → Embarque → Trânsito → Entrega, currentIndex 3)
- Não chama API. Em produção, usar `garage.ts#fetchGarageStatus`.
- Mantido para desenvolvimento isolado de UI.
