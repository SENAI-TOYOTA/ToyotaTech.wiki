# Aplicativo Mobile - Autenticação

## Fluxo Email/Senha

1. Usuário insere email em `(auth)/index.tsx`
2. `checkEmail` verifica se existe no Cognito
3. Existe → `login.tsx` | Não existe → `register.tsx`
4. Registro: `signUp` → `/auth/register` → Lambda cria no Cognito
5. Código OTP enviado por email
6. `verifyEmail` → `/auth/verify-email`
7. Login: `signIn` → `/auth/login` → Lambda usa `initiate_auth`
8. Tokens salvos em SecureStore
9. `fetchMe` → `/me` busca dados do usuário
10. Perfil incompleto → `profile-setup.tsx`

## Fluxo Google

1. Botão Google em `(auth)/index.tsx`
2. `expo-auth-session` OAuth2 com PKCE
3. Cognito Hosted UI → Google
4. Code retornado → `exchangeCodeAsync` → tokens
5. `fetchMe` busca dados
6. Se email já existe localmente, accounts são vinculadas

## Fluxo de Sessão

- Persistência: SecureStore (`toyotatech.auth.session`)
- Estrutura: `{ accessToken, idToken, refreshToken, expiresAt }`
- Hidratação ao iniciar o app
- Refresh automático se 401
- Se refresh falha → limpa sessão → login
- `isTokenFederated` detecta login Google via JWT

## Proteção de Rotas

- `_layout.tsx` → `AppNavigator` gerencia navegação por estado
- Não autenticado → `(auth)/`
- Perfil incompleto → `profile-setup`
- Perfil completo → `home`
