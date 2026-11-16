# Aplicativo Mobile - Estrutura de Pastas

```
apps/mobile/
├── app/                          # Rotas (Expo Router file-based)
│   ├── _layout.tsx               # Layout raiz + AuthProvider + AppNavigator (guards)
│   ├── (auth)/
│   │   ├── _layout.tsx           # AuthScreenLayout
│   │   ├── index.tsx             # Entrada (email + Google PKCE)
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── verify-email.tsx
│   ├── (tabs)/
│   │   ├── _layout.tsx           # bottom tabs
│   │   ├── home.tsx
│   │   ├── financing.tsx
│   │   ├── vehicle-management.tsx
│   │   └── profile.tsx
│   ├── profile-setup.tsx
│   ├── tracking.tsx              # timeline produção (Stack raiz)
│   └── boleto.tsx                # boleto in-app (Stack raiz)
├── components/                   # Logo.tsx, ui/Button, Card, Badge, Skeleton, Screen, TextField, TextInput, ScreenSectionHeader, InteractivePressable, SocialButton, VehicleFallback
├── contexts/AuthContext.tsx      # SecureStore session
├── hooks/                        # useGarage, useProfileForm
├── services/                     # api.ts (HTTP única), auth, garage, profile, tracking, sessionStorage, sessionStore, pendingRegistration + __tests__/
├── types/                        # auth, garage, tracking, profile
├── utils/                        # format, vehicle
├── __tests__/                    # Skeleton, boletoScreens, designSystem, format, passwordPolicyParity, pendingRegistration, profileValidation, sessionPersistence, trackingState, useGarage, verifyEmailScreen
├── theme.ts
└── profileValidation.ts

apps/server/
├── template.yaml                 # SAM: 4 Lambdas + HttpApi (throttle/CORS) + 5 DynamoDB + Layer + Cognito
├── services/
│   ├── auth/                     # handler.py, flows.py, federation.py + test_*.py
│   ├── profile/
│   ├── garage/
│   └── tracking/
├── layers/common/python/common/
│   ├── responses.py              # response/ApiError/CORS/headers
│   ├── cognito.py
│   ├── cognito_users.py
│   ├── ratelimit.py              # token bucket AuthRateLimitTable
│   └── ddb.py
                                # (legacy/auth_handler.py removido — #234 fechada)

apps/client/                      # Next.js 15 (web) — fora do escopo desta wiki
```

## Descrição dos Grupos

| Pasta | Responsabilidade |
|---|---|
| app/ | Rotas Expo Router. `()` = grupo lógico. |
| components/ui | Componentes genéricos reutilizáveis. |
| contexts | Estado global de autenticação. |
| services | HTTP via `api.ts` única. |
| types | Interfaces TypeScript. |
| apps/server/services | Domínios isolados, sem import cruzado. |
| layers/common | Código compartilhado enxuto, sem regra de negócio. |

## Testes mobile

11 arquivos em `__tests__/` e 3 em `services/__tests__/`: **14 suítes / 120 testes** (`npm test` em 2026-11-15).

## Testes backend

```
apps/server/
├── conftest.py
├── services/auth/
│   ├── test_auth_functional.py
│   ├── test_contract_auth.py
│   ├── test_login_worst_case.py
│   ├── test_rate_limit.py
│   └── test_register_worst_case.py
├── services/garage/test_garage_flows.py
├── services/profile/test_profile_flows.py
├── services/tracking/test_tracking.py
└── tests/contract/test_contract_services.py
```

Total: **287 testes** (`.venv/bin/python -m pytest apps/server -q` em 2026-11-15).

Ver [Testes](Backend-Testes).

## Mudanças da Limpeza (Issue #231)

- Deletados: `react-logo*`, `Logo_TT.svg`, `utils/`, `constants/`, `knip` (`utils/` foi reintroduzido depois apenas para `format.ts` e `vehicle.ts`)
- Movidos: `constants/theme.ts` → `theme.ts`, `utils/profileValidation.ts` → `profileValidation.ts`
