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

- Persistência: SecureStore (`toyotatech.auth.session`), ou `localStorage` na web
- Estrutura: `{ accessToken, idToken, refreshToken, expiresAt }`
- **Refresh transparente (interceptor em `apiRequest`, desde `10ca54d`)**: um 401 numa requisição **que levou token** é repetido **uma vez** com token novo
- Cold start (`hydrateSession`) usa `expiresAt` para renovar antes de gastar uma chamada — evita o 401 previsível
- Refresh rejeitado (4xx) → limpa sessão → `/(auth)`
- `setPassword` POST /auth/set-password para federados criarem senha local

### Como a renovação é organizada

| Peça | Onde | Papel |
|---|---|---|
| `services/sessionStorage.ts` | SecureStore | persiste e lê |
| `services/sessionStore.ts` | memória pura | sessão atual, subscribers, **lock de renovação** |
| `services/sessionStorage.types.ts` | tipo | `StoredSession`, separado para o store não puxar módulo nativo |
| `AuthContext` | React | registra `renew` e `drop` no store |

`api.ts` **não importa nada de React nem do SecureStore**. A camada HTTP conhece só o store em memória, que é quem tem a sessão. O lado de persistência fica no `AuthContext`, via `registerSessionOps`.

### Quatro regras que sustentam isso

**1. Só renova se a requisição levou token.** É o guard que substitui a lista de endpoints de auth — não pode ser defeat por uma rota nova.

**2. O request de refresh não leva token.** Então ele **não pode recursar** no interceptor. Não existe flag de recursão porque não é preciso.

**3. Só renova se a sessão ainda carregar o token com que a requisição foi enviada.** Sem isso, o lock só coalesce renovações **simultâneas**: a primeira termina e libera, e os requests já em voo renovam de novo. Foi assim que 4 requests paralelos dispararam 4 renovações — exatamente o tráfego que tomou ban do lab uma vez (#287).

**4. Rede fora não desloga.** Renovação recusada com 4xx limpa a sessão. Timeout (408), 5xx e rede morta **mantêm** a sessão e falham só a requisição.

> **Mudança de comportamento:** antes, erro de rede derrubava a sessão. Agora não. É deliberado.

Validação: 12 testes em `services/__tests__/apiRenewal.test.ts`, um por risco. Verificado também em navegador real via Chromium headless — token envenenado com refresh válido foi substituído por JWT novo e o app seguiu autenticado.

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
