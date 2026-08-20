# Aplicativo Mobile - Rotas e Telas

## Fluxo de Navegação

```
Não autenticado → (auth)/index.tsx → login ou register
Register → verify-email → login
Google OAuth → tokens → home
Autenticado sem perfil → profile-setup → home
Autenticado com perfil → (tabs)/home
```

## Grupo de Autenticação `(auth)/`

### `(auth)/index.tsx` - Tela de Entrada
- Campo de email + botão "Prosseguir"
- Botão Google (SocialButton)
- Checkbox de Termos
- Verifica email via `checkEmail`, redireciona para login ou registro

### `(auth)/login.tsx` - Login
- Email (pré-preenchido) + senha
- Toggle visibilidade da senha
- Erro 403 (email não verificado) → verificação
- Link "NÃO TEM CONTA? CRIAR CONTA"

### `(auth)/register.tsx` - Registro
- Email (pré-preenchido) + senha
- Dica de requisitos (8+ caracteres)
- Após cadastro → verificação de email

### `(auth)/verify-email.tsx` - Verificação
- OTP 6 dígitos (react-native-otp-entry)
- Botões "Verificar" e "Reenviar código"

## Telas Autenticadas `(tabs)/`

### `(tabs)/home.tsx` - Home
- Saudação com primeiro nome
- Card hero com imagem do veículo
- Botão "Verificar Status" → tracking
- Carousel de destaques
- Seção "Guia e Novidades"

### `(tabs)/financing.tsx` - Financiamento
- Card com dados do veículo
- Badge parcelas pagas (ex: "12 / 60")
- Contrato: banco, valor, vencimento
- Botão "2ª via do boleto"

### `(tabs)/vehicle-management.tsx` - Gestão do Veículo
- Documentos: Nota fiscal, CRLV-e, Garantia, Manual, Plano de revisões
- Programas de recall

### `(tabs)/profile.tsx` - Perfil
- Nome, data nascimento, CPF, email (bloq), senha (bloq)
- CPF bloqueado após preenchimento
- "Sair da conta" + "Salvar"

### `(tabs)/tracking.tsx` - Tracking (rota oculta, href: null)
- Card do veículo
- Timeline: Início → Pintura → Montagem → Embarque → Trânsito → Entrega
- Status: completed / current / pending

## Telas Fora das Abas

### `profile-setup.tsx` - Completar Perfil
- Obrigatória se perfil incompleto
- Nome, data nascimento, CPF
- Usuários Google: opção criar senha

### `notifications.tsx` - Caixa de Entrada
- Modal full-screen (placeholder vazio)
