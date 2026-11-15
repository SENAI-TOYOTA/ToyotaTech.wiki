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
│   │   ├── tracking.tsx          # timeline produção, href: null (fora da tab bar)
│   │   ├── vehicle-management.tsx
│   │   └── profile.tsx
│   └── profile-setup.tsx
├── components/
│   ├── Logo.tsx
│   └── ui/                       # Button, InteractivePressable, ScreenSectionHeader, SocialButton, TextInput, VehicleFallback
├── contexts/AuthContext.tsx      # SecureStore session
├── hooks/                        # useGarage, useProfileForm
├── services/                     # api.ts (HTTP única), auth, garage, profile, tracking, sessionStorage, sessionStorage.types, sessionStore
│   └── __tests__/                # api, apiRenewal, sessionStorage
├── types/                        # auth, garage, tracking, profile
├── utils/                        # format, vehicle
├── __tests__/                    # passwordPolicyParity, profileValidation, sessionPersistence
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

```
apps/mobile/
├── __tests__/
│   ├── passwordPolicyParity.test.ts   # paridade com WEAK_PASSWORDS do server
│   ├── profileValidation.test.ts
│   └── sessionPersistence.test.ts
└── services/__tests__/
    ├── api.test.ts
    ├── apiRenewal.test.ts
    └── sessionStorage.test.ts
```

Total atual: 6 suítes, 68 testes (`npm test` em 2026-11-15).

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

Ver [Testes](Backend-Testes).

## Mudanças da Limpeza (Issue #231)

- Deletados: `react-logo*`, `Logo_TT.svg`, `utils/`, `constants/`, `knip`
- Movidos: `constants/theme.ts` → `theme.ts`, `utils/profileValidation.ts` → `profileValidation.ts`
