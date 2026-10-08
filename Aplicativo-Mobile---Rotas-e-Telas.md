# Aplicativo Mobile - Rotas e Telas

## Fluxo de Navegação (AppNavigator em app/_layout.tsx)

```
Não autenticado → (auth)/index.tsx → login ou register
Register → verify-email → login
Google OAuth (PKCE) → tokens → fetchMe → profile-setup? → home
Autenticado sem perfil (fullName/birthDate/cpf incompleto) → /profile-setup → /home
Autenticado com perfil → (tabs)/home
isLoadingSession → loading (ActivityIndicator)
```

Guards: `isAuthenticated`, `isInAuthGroup`, `isInProfileSetup`, `needsProfile` controlam `router.replace()`.

## Grupo de Autenticação `(auth)/`

### `(auth)/index.tsx` - Tela de Entrada
- Campo email + botão Prosseguir
- SocialButton Google (expo-auth-session PKCE via Cognito Hosted UI)
- Checkbox Termos
- `checkEmail` decide: existe → login, não existe → register

### `(auth)/login.tsx`
- Email pré-preenchido + senha, toggle visibilidade
- Erro 403 (não verificado) → verify-email
- Link "NÃO TEM CONTA? CRIAR CONTA"

### `(auth)/register.tsx`
- Email pré-preenchido + senha (dica: 8-128 caracteres, com maiúscula, minúscula e número)
- Após `register` (201) → verify-email

### `(auth)/verify-email.tsx`
- OTP 6 dígitos (react-native-otp-entry)
- Botões Verificar (`verifyEmail`) e Reenviar (`resendVerification`)

## Telas Autenticadas `(tabs)/` (bottom tabs)

_Removida: `notifications-tab.tsx` (retornava null) + entrada na tab bar. Notificações agora apenas `notifications.tsx` modal._

### `(tabs)/home.tsx`
- Saudação primeiro nome
- Card hero `corolla-main.png`
- Botão "Verificar Status" → `tracking` (hidden)
- Carousel destaques + "Guia e Novidades"

### `(tabs)/financing.tsx`
- Card veículo, badge "12 / 60" parcelas
- Contrato: banco, valor, vencimento
- Botão "2ª via do boleto"

### `(tabs)/vehicle-management.tsx`
- Documentos: Nota fiscal, CRLV-e, Garantia, Manual, Plano revisões
- Recalls

### `(tabs)/profile.tsx`
- Nome, data nascimento, CPF, email (bloq), senha (bloq)
- CPF bloqueado após preenchimento
- "Sair da conta" + "Salvar" (`updateProfile` PUT /profile)

### `(tabs)/tracking.tsx` (hidden, href: null)
- Card veículo
- Timeline: Início → Pintura → Montagem → Embarque → Trânsito → Entrega
- Status: completed / current / pending
- Dados reais via `tracking.ts#fetchTrackingStatus` — GET /garage/status (TrackingFunction mescla GarageTable + TrackingTable). **Não há mock**: chama a API real.

> Correção 2026-10-08: esta linha citava `fetchGarageStatus`, função que não existe, e afirmava que o tracking "permanece mock apenas para dev". As duas coisas estavam erradas.

## Telas Fora das Abas

### `profile-setup.tsx`
- Obrigatória se `needsProfile`
- Nome, data nascimento, CPF
- Google: opção criar senha via `setPassword` POST /auth/set-password

### `notifications.tsx`
- Modal full-screen placeholder (caixa de entrada vazia)
