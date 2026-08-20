# Aplicativo Mobile - Deploy e Configuração

## Pré-requisitos
- Node.js 18+
- Expo CLI
- Conta AWS Academy
- PowerShell (scripts de deploy)

## Desenvolvimento

```bash
cd apps/mobile
npm install
npm start
npm run android
npm run ios
```

## Configuração

1. Copiar `.env.example` para `.env`
2. Cognito User Pool com Google IdP
3. Configurar domínio Cognito Hosted UI
4. Deploy Lambda + DynamoDB via `aws/scripts/`

## Deploy Backend

```powershell
cd aws/scripts
./deploy.ps1
```

Cria: Cognito User Pool, App Client, Lambda, API Gateway.

## Destruir Backend

```powershell
./destroy.ps1
```

Remove: API Gateway, Lambda, User Pool, DynamoDB legada.

## Build App

- EAS Build em `eas.json`
- New Architecture: `newArchEnabled: true`
- React Compiler: `reactCompiler: true`
