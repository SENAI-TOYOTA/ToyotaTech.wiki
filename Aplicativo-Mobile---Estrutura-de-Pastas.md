# Aplicativo Mobile - Estrutura de Pastas

```
apps/mobile/
├── app/                          # Rotas (Expo Router file-based)
│   ├── _layout.tsx               # Layout raiz + AuthProvider + navegação
│   ├── (auth)/                   # Grupo de autenticação
│   │   ├── _layout.tsx           # Layout comum das telas de auth
│   │   ├── index.tsx             # Tela inicial (email + Google)
│   │   ├── login.tsx             # Login com email/senha
│   │   ├── register.tsx          # Cadastro com email/senha
│   │   └── verify-email.tsx      # Verificação de email (OTP)
│   ├── (tabs)/                   # Telas autenticadas (abas)
│   │   ├── _layout.tsx           # Layout das abas (bottom tabs)
│   │   ├── home.tsx              # Home
│   │   ├── financing.tsx         # Financiamento
│   │   ├── vehicle-management.tsx # Gestão do veículo
│   │   ├── notifications-tab.tsx # Notificações (placeholder)
│   │   ├── profile.tsx           # Perfil do usuário
│   │   └── tracking.tsx          # Tracking de produção (rota oculta)
│   ├── profile-setup.tsx         # Completar perfil (obrigatório após cadastro)
│   └── notifications.tsx         # Caixa de entrada (modal)
├── components/
│   ├── Logo.tsx                  # Logo ToyotaTech
│   └── ui/
│       ├── Button.tsx            # Botão com variantes
│       ├── TextInput.tsx         # Campo de texto com ícone
│       ├── SocialButton.tsx      # Botão de login social
│       └── ScreenSectionHeader.tsx # Cabeçalho de seção
├── contexts/
│   └── AuthContext.tsx           # Contexto de autenticação global
├── services/
│   ├── api.ts                    # Camada HTTP base
│   ├── auth.ts                   # Serviços de autenticação
│   ├── garage.ts                 # Serviços de garagem
│   ├── tracking.ts               # Tracking mockado
│   └── profile.ts                # Serviços de perfil
├── types/
│   ├── auth.ts                   # Tipos de autenticação
│   ├── garage.ts                 # Tipos de garagem
│   ├── tracking.ts               # Tipos de tracking
│   └── profile.ts                # Tipos de perfil
├── constants/
│   └── theme.ts                  # Cores, fontes, espaçamentos
├── utils/
│   ├── profileValidation.ts      # Validação de data de nascimento
│   └── vehiclePresentation.ts    # Lógica de exibição de imagens
├── assets/images/                # Imagens estáticas
├── aws/
│   ├── lambda/auth_handler.py    # Lambda única do backend
│   ├── seeds/                    # Dados de exemplo
│   └── scripts/                  # Scripts de deploy (PowerShell)
└── app.json                      # Configuração Expo
```

## Descrição dos Grupos

| Pasta | Responsabilidade |
|---|---|
| `app/` | Rotas do Expo Router. Cada arquivo = uma tela. `()` = grupo lógico. |
| `components/` | Componentes reutilizáveis. `ui/` = genéricos. |
| `contexts/` | Estado global compartilhado (autenticação). |
| `services/` | Chamadas HTTP à API Gateway, agrupadas por domínio. |
| `types/` | Interfaces TypeScript compartilhadas. |
| `constants/` | Valores fixos: cores, fontes, espaçamentos. |
| `utils/` | Funções puras de validação e formatação. |
| `aws/` | Código da Lambda, scripts de deploy, dados de exemplo. |
