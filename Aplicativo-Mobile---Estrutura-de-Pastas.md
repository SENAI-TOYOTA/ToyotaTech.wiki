# Aplicativo Mobile - Estrutura de Pastas

```
apps/mobile/
├── app/                          # Rotas (Expo Router file-based)
│   ├── _layout.tsx               # Layout raiz + AuthProvider + AppNavigator (guards)
│   ├── (auth)/
│   │   ├── index.tsx             # Entrada (email + Google PKCE)
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── verify-email.tsx
│   ├── (tabs)/
│   │   ├── home.tsx
│   │   ├── financing.tsx
│   │   ├── vehicle-management.tsx
│   │   └── profile.tsx
│   ├── profile-setup.tsx
│   ├── tracking.tsx              # timeline produção (Stack raiz)
│   ├── boleto.tsx                # boleto in-app (Stack raiz)
│   └── notifications.tsx
├── components/                   # Logo.tsx, ui/Button, Card, Badge, Skeleton, Screen, TextField, SocialButton
├── contexts/AuthContext.tsx      # SecureStore session
├── services/                     # api.ts (HTTP única), auth, garage, profile, tracking, sessionStorage, sessionStore, pendingRegistration
├── types/                        # auth, garage, tracking, profile
├── __tests__/                    # jest: design system, sessão, tracking, garage, format, pendingRegistration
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
| legacy | Monolito até exclusão (Issue #234). |

## Testes backend

```
apps/server/services/auth/
├── conftest.py
├── test_auth_functional.py
├── test_login_worst_case.py
├── test_register_worst_case.py
└── test_rate_limit.py
apps/server/services/tracking/
├── conftest.py
└── test_tracking.py
```

Ver [Testes](Backend-Testes).

## Mudanças da Limpeza (Issue #231)

- Deletados: `react-logo*`, `Logo_TT.svg`, `utils/`, `constants/`, `knip`
- Movidos: `constants/theme.ts` → `theme.ts`, `utils/profileValidation.ts` → `profileValidation.ts`
