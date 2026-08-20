# Aplicativo Mobile - Serviços

## api.ts - Camada HTTP Base

- `apiRequest<T>(path, options)`: requisição HTTP genérica
- Timeout: 15s
- URL base: `EXPO_PUBLIC_API_URL`
- Headers: Content-Type JSON + Authorization Bearer
- Classe `ApiError` com `status` e `message`
- Suporte: GET, POST, PUT

## auth.ts - Autenticação

| Função | Endpoint | Método |
|---|---|---|
| `checkEmail` | `/auth/check-email` | POST |
| `register` | `/auth/register` | POST |
| `login` | `/auth/login` | POST |
| `fetchMe` | `/me` | GET |
| `verifyEmail` | `/auth/verify-email` | POST |
| `resendVerification` | `/auth/resend-verification` | POST |
| `refreshSession` | `/auth/refresh` | POST |
| `setPassword` | `/auth/set-password` | POST |

## garage.ts - Garagem

| Função | Endpoint | Método |
|---|---|---|
| `fetchGarageCurrent` | `/garage/current` | GET |
| `fetchGarageStatus` | `/garage/status` | GET |
| `resolveGarage` | `/garage/resolve` | POST |
| `linkGaragePurchase` | `/garage/link` | POST |

## profile.ts - Perfil

| Função | Endpoint | Método |
|---|---|---|
| `fetchProfile` | `/profile` | GET |
| `updateProfile` | `/profile` | PUT |

## tracking.ts - Tracking (Mockado)

- `fetchTrackingStatus(vehicleId)`: dados mockados
- Usado apenas em desenvolvimento
