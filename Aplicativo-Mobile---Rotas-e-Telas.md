# Aplicativo Mobile - Rotas e Telas

## Fluxo de Navegação (AppNavigator em app/_layout.tsx)

```
Não autenticado → (auth)/index.tsx → login ou register
Register → verify-email → (auto-login) home/profile-setup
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
- Sucesso → auto-login com a senha efêmera em memória; sem ela, fallback para login com o e-mail

## Telas Autenticadas `(tabs)/` (bottom tabs)

_Removida: `notifications-tab.tsx` (retornava null) + entrada na tab bar. Notificações agora apenas `notifications.tsx` modal._

### `(tabs)/home.tsx`
- Saudação primeiro nome
- Card hero `corolla-main.png`
- Botão "Verificar Status" → `/tracking` (Stack raiz)
- Carousel destaques + "Guia e Novidades"

### `(tabs)/financing.tsx`
- Card veículo, badge "12 / 60" parcelas
- Contrato: banco, valor, vencimento
- Botão "Acessar boleto" → `/boleto` (linha digitável e compartilhar); desabilitado com motivo quando indisponível

### `(tabs)/vehicle-management.tsx`
- Documentos: Nota fiscal, CRLV-e, Garantia, Manual, Plano revisões
- Recalls

### `(tabs)/profile.tsx`
- Nome, data nascimento, CPF, email (bloq), senha (bloq)
- CPF bloqueado após preenchimento
- "Sair da conta" + "Salvar" (`updateProfile` PUT /profile)

## Telas Fora das Abas

### `profile-setup.tsx`
- Obrigatória se `needsProfile`
- Nome, data nascimento, CPF
- Google: opção criar senha via `setPassword` POST /auth/set-password

### `tracking.tsx`
- Rota fora das abas (Stack raiz) acessada a partir da Home ("Verificar Status")
- Botão voltar com fallback seguro (`canGoBack` ? `back` : `replace('/home')`)
- Card veículo
- Timeline: Início → Pintura → Montagem → Embarque → Trânsito → Entrega
- Status: completed / current / pending
- Dados reais via `tracking.ts#fetchTrackingStatus` — GET /garage/status (TrackingFunction mescla GarageTable + TrackingTable). **Não há mock**: chama a API real.

### `boleto.tsx`
- Rota fora das abas (Stack raiz), aberta pelo financiamento
- Banco, contrato, parcela e vencimento; linha digitável selecionável
- Compartilhar via `Share` nativo; sem PDF externo e sem dependência nova
- Estados de skeleton, indisponível e erro

### `notifications.tsx`
- Modal full-screen placeholder (caixa de entrada vazia)
