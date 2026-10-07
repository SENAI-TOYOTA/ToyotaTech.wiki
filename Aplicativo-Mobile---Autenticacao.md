# Aplicativo Mobile - Autenticação

## Fluxo Email/Senha

1. Usuário insere email em `(auth)/index.tsx`
2. `checkEmail` POST /auth/check-email → AuthFunction (`admin_get_user` + `list_users` Filter; sem scan)
3. Existe → `login.tsx` | Não existe → `register.tsx`
4. Registro: `register` POST /auth/register (201) → Cognito `sign_up`, OTP por email
5. `verifyEmail` POST /auth/verify-email (código 6 dígitos)
6. Login: `login` POST /auth/login → `initiate_auth` (USER_PASSWORD_AUTH)
7. Tokens salvos em SecureStore
8. `fetchMe` GET /me (ProfileFunction)
9. Perfil incompleto (`needsProfile`) → `profile-setup.tsx`

## Fluxo Google (PKCE)

1. Botão Google em `(auth)/index.tsx` (SocialButton)
2. `expo-auth-session` OAuth2 PKCE → Cognito Hosted UI → Google IdP
3. Code → `exchangeCodeAsync` → tokens
4. `is_federated` detecta `EXTERNAL_PROVIDER` ou prefixo `google_`
5. PreSignUp: `federation.pre_sign_up` valida email duplicado e vincula via `admin_link_provider_for_user`

## Fluxo de Sessão

- Persistência: SecureStore (`toyotatech.auth.session`)
- Estrutura: `{ accessToken, idToken, refreshToken, expiresAt }`
- Refresh roda no cold start (`hydrateSession`) e num retry manual de 401. **Sem interceptor**: chamada com access token expirado no meio da sessão ainda derruba o usuário — é o escopo de [#289](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/289)
- Refresh falha → limpa sessão → `/(auth)`
- `setPassword` POST /auth/set-password para federados criarem senha local

## Rate limit / 429

Todas as rotas `/auth/*` passam por token bucket por IP+rota e pelo throttle da HTTP API.

- 429 body: `{ "message": "Muitas requisições.", "retryAfter": <s> }`
- Header `Retry-After` exposto via CORS `ExposeHeaders` no template
- Cognito `LimitExceededException` / `TooManyRequestsException` → 429 (não 500)

Detalhes: [Rate Limiting](Backend-Rate-Limiting)

## Proteção de Rotas

- `_layout.tsx` → `AppNavigator` gerencia navegação por estado
- Não autenticado → `/(auth)`
- Autenticado sem perfil → `/profile-setup`
- Autenticado com perfil → `/home`
- `isLoadingSession` mostra `ActivityIndicator` até hidratar
