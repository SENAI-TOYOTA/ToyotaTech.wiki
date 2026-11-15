# Aplicativo Mobile - Serviços

## api.ts - Camada HTTP Base (única)

- `apiRequest<T>(path, options)`: fetch genérico
- Timeout: 15s (AbortController → ApiError 408)
- URL base: `EXPO_PUBLIC_API_URL`
- Headers: `Content-Type: application/json` + `Authorization: Bearer <token>` se fornecido
- Classe `ApiError extends Error { status: number }`
- `apiErrorMessage(error, fallback)`: extrai `message` e `retryAfter` de `ApiError` para exibição
- Suporte: GET, POST, PUT
- **429:** corpo inclui `retryAfter`; o app **informa** o tempo de espera e **não faz retry automático**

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

> **Auto-login pós-OTP removido.** Não existe `services/pendingRegistration.ts` no código: `(auth)/verify-email.tsx` redireciona para `/(auth)/login` com o e-mail pré-preenchido após o código ser aceito.

## garage.ts - Garagem

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `fetchGarageCurrent(token)` | /garage/current | GET | GarageFunction |
| `resolveGarage(token)` | /garage/resolve | POST | GarageFunction |
| `linkGaragePurchase(token, ...)` | /garage/link | POST | GarageFunction |

`GarageFinancing` (`types/garage.ts`) expõe `bank`, `contractNumber?`, `paidInstallments`, `totalInstallments`, `installmentAmount`, `nextDueDate`, `boletoAvailable`, `status?`. A tela `(tabs)/financing` usa `boletoAvailable` apenas para habilitar/desabilitar o botão "Acessar boleto"; **não existe campo `boletoBarcode` nem rota de boleto** no app.

## profile.ts - Perfil

| Função | Endpoint | Método | Lambda |
|---|---|---|---|
| `fetchProfile(token)` | /profile | GET | ProfileFunction |
| `updateProfile(token, payload)` | /profile | PUT | ProfileFunction |

## tracking.ts - Status do veículo

- `fetchTrackingStatus(token)` — **GET /garage/status** (TrackingFunction). Chama a API real; não há mock.

> Correção 2026-10-08: esta seção dizia "Mockado (dev apenas)" e apontava para `garage.ts#fetchGarageStatus`. **Nenhuma das duas afirmações era verdadeira** — `fetchGarageStatus` não existe em lugar nenhum do código, e `tracking.ts` faz `apiRequest("/garage/status")`.

## sessionStorage.ts / sessionStore.ts — Persistência da sessão

| Arquivo | Papel |
|---|---|
| `services/sessionStorage.ts` | lê e grava no SecureStore (`toyotatech.auth.session`), com guarda de disponibilidade |
| `services/sessionStore.ts` | sessão em **memória pura**: sessão atual, subscribers, lock de renovação |
| `services/sessionStorage.types.ts` | `StoredSession` — tipo separado para o store não importar módulo nativo |

`api.ts` importa **só** o `sessionStore`, que não tem import de storage nem de React. Por isso a camada HTTP é testável sem mock de módulo nativo, e o `AuthContext` fica responsável por `renew` e `drop`.

Detalhes do fluxo: [Autenticação](Aplicativo-Mobile---Autenticacao)
