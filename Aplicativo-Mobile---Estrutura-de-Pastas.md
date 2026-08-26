# Aplicativo Mobile - Estrutura de Pastas

```
apps/mobile/
├── app/                          # Rotas (Expo Router file-based)
│   ├── _layout.tsx               # Layout raiz + AuthProvider + AppNavigator (guards)
│   ├── (auth)/                   # Grupo de autenticação
│   │   ├── _layout.tsx
│   │   ├── index.tsx             # Tela inicial (email + Google PKCE)
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── verify-email.tsx      # OTP 6 dígitos (react-native-otp-entry)
│   ├── (tabs)/                   # Telas autenticadas (bottom tabs)
│   │   ├── _layout.tsx
│   │   ├── home.tsx
│   │   ├── financing.tsx
│   │   ├── vehicle-management.tsx
│   │   ├── profile.tsx
│   │   └── tracking.tsx          # Rota oculta (href: null), timeline produção
│   ├── profile-setup.tsx         # Completar perfil (obrigatório após cadastro)
│   └── notifications.tsx         # Caixa de entrada (modal full-screen)
├── components/
│   ├── Logo.tsx
│   └── ui/
│       ├── Button.tsx            # primary/outline/ghost, sombra deslocada
│       ├── TextInput.tsx         # borda preta, sem prop icon (removida)
│       ├── SocialButton.tsx      # 60x60, borda preta
│       └── ScreenSectionHeader.tsx
├── contexts/
│   └── AuthContext.tsx           # SecureStore toyotatech.auth.session
├── services/
│   ├── api.ts                    # Camada HTTP única (ApiError, 15s timeout)
│   ├── auth.ts
│   ├── garage.ts
│   ├── profile.ts
│   └── tracking.ts               # Mockado (fetchTrackingStatus com delay 1s)
├── types/
│   ├── auth.ts
│   ├── garage.ts
│   ├── tracking.ts
│   └── profile.ts
├── theme.ts                      # Cores, fontes, espaçamentos (ex-constants/theme.ts)
├── profileValidation.ts          # Validação data nascimento (ex-utils/)
├── assets/images/                # icon.png, splash-icon.png, corolla-*.png, google-icon.png
│                                 # Removidos: react-logo*, partial-react-logo.png, Logo_TT.svg
├── app.json / eas.json / eslint.config.js / tsconfig.json
└── package.json                  # Expo 57, sem knip

apps/server/
├── template.yaml                 # SAM: 4 Lambdas + HttpApi + 4 DynamoDB + Layer + Cognito
├── services/
│   ├── auth/                     # handler.py, flows.py, federation.py (PreSignUp)
│   ├── profile/                  # handler.py, flows.py, validation.py
│   ├── garage/                   # handler.py, flows.py, demo.py, projection.py, purchases.py, resolver.py, validation.py
│   └── tracking/                 # handler.py, ingest.py, store.py
├── layers/common/python/common/  # responses.py, cognito.py, cognito_users.py, ddb.py
└── legacy/auth_handler.py        # Monolito legado (2135 linhas) - referência

apps/client/                      # Next.js 15 (web) - fora do escopo desta wiki (mobile-only)
```

## Descrição dos Grupos

| Pasta | Responsabilidade |
|---|---|
| app/ | Rotas Expo Router. Cada arquivo = tela. `()` = grupo lógico. |
| components/ui | Componentes genéricos reutilizáveis. |
| contexts | Estado global compartilhado (autenticação). |
| services | Chamadas HTTP à API Gateway, agrupadas por domínio, via `api.ts` única. |
| types | Interfaces TypeScript compartilhadas. |
| theme.ts | Valores fixos: colors, fonts (Afacad), spacing, fontSize. |
| profileValidation.ts | Função pura de validação, co-locada na raiz (pasta utils/ dissolvida). |
| apps/server/services | Domínios isolados, sem import cruzado. |
| layers/common | Código compartilhado enxuto, sem regra de negócio. |
| legacy | Monolito preservado até exclusão (Issue #234). |

## Mudanças da Limpeza (Issue #231)

- Deletados: `react-logo*.png`, `partial-react-logo.png`, `Logo_TT.svg`, `notifications-tab.tsx`, `utils/`, `constants/`, `knip` (+ `knip.json`)
- Movidos: `constants/theme.ts` → `theme.ts`, `utils/profileValidation.ts` → `profileValidation.ts` (atualizar 19 imports)
- Removidos: prop `icon` do `TextInput`, fontes Italic não usadas.
