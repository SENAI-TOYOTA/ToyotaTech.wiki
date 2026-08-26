# Aplicativo Mobile - Autenticação

## Fluxo Email/Senha

1. Usuário insere email em `(auth)/index.tsx`
2. `checkEmail` POST /auth/check-email → AuthFunction verifica Cognito (`admin_get_user` + `list_users` + scan)
3. Existe → `login.tsx` | Não existe → `register.tsx`
4. Registro: `register` POST /auth/register (201) → Cognito `sign_up`, OTP enviado por email
5. `verifyEmail` POST /auth/verify-email (código 6 dígitos)
6. Login: `login` POST /auth/login → `initiate_auth` (ALLOW_USER_PASSWORD_AUTH)
7. Tokens salvos em SecureStore
8. `fetchMe` GET /me (ProfileFunction, valida token via `get_user`)
9. Perfil incompleto (`needsProfile`: sem fullName/birthDate/cpf) → `profile-setup.tsx`

## Fluxo Google (PKCE)

1. Botão Google em `(auth)/index.tsx` (SocialButton)
2. `expo-auth-session` OAuth2 PKCE → Cognito Hosted UI → Google IdP
3. Code → `exchangeCodeAsync` → tokens (access/id/refresh)
4. `fetchMe` busca dados; `is_federated` detecta `EXTERNAL_PROVIDER` ou `google_` prefix
5. PreSignUp trigger: `federation.pre_sign_up` valida email duplicado e vincula federado via `admin_link_provider_for_user` (link_provider). Falhas `ResourceNotFound/Conflict/AliasExists` apenas logam aviso.

## Fluxo de Sessão

- Persistência: SecureStore (`toyotatech.auth.session`)
- Estrutura: `{ accessToken, idToken, refreshToken, expiresAt }`
- Hidratação ao iniciar o app (`AuthContext`)
- Refresh automático se 401 via `refreshSession` POST /auth/refresh (ALLOW_REFRESH_TOKEN_AUTH)
- Se refresh falha → limpa sessão → redireciona `/(auth)`
- `setPassword` POST /auth/set-password para federados criarem senha local
- `isTokenFederated` detecta login Google via JWT (`identities` claim)

## Proteção de Rotas

- `_layout.tsx` → `AppNavigator` gerencia navegação por estado
- Não autenticado → `/(auth)` (`isInAuthGroup` check)
- Autenticado sem perfil → `/profile-setup` (`needsProfile`)
- Autenticado com perfil → `/home` (`(tabs)/home`)
- `isLoadingSession` mostra `ActivityIndicator` até hidratar
