# Aplicativo Mobile - Deploy e Configuração

## Pré-requisitos

- Node.js 18+
- Expo CLI / EAS CLI
- AWS CLI + SAM CLI
- Conta AWS Academy (credenciais temporárias LabRole, expiram)
- PowerShell ou Bash (scripts legados removidos, SAM é padrão)

## Desenvolvimento Mobile

```bash
cd apps/mobile
npm install
npm start
npm run android
npm run ios
```

## Configuração Mobile (.env)

1. Copiar `.env.example` → `.env` em `apps/mobile/`
2. Preencher após deploy SAM:
```
EXPO_PUBLIC_API_URL=https://<httpApi>.execute-api.us-east-1.amazonaws.com
EXPO_PUBLIC_AWS_REGION=us-east-1
EXPO_PUBLIC_COGNITO_USER_POOL_ID=us-east-1_XXXX
EXPO_PUBLIC_COGNITO_CLIENT_ID=xxxxxxxxxxxxxxxx
EXPO_PUBLIC_COGNITO_DOMAIN=toyotatech-xxx.auth.us-east-1.amazoncognito.com
```
3. Cognito User Pool: Google IdP configurado manualmente, Hosted UI domain + callback `toyotatech://`.

## Deploy Backend (SAM - atual)

Substitui `aws/scripts/deploy.ps1` (legado).

```bash
cd apps/server
sam build
sam deploy --guided
# ou sam deploy (após guided)
```

Recursos criados (template.yaml):
- 4 Lambdas (auth, profile, garage, tracking) com CommonLayer
- HTTP API com 16 rotas
- 4 DynamoDB (Profiles, Garage, Purchases com 4 GSIs, Tracking)
- Cognito UserPool + UserPoolClient + PreSignUp trigger → AuthFunction + Permission

Saídas: `ApiUrl`, `UserPoolId`, `UserPoolClientId` → atualizar `apps/mobile/.env`.

Validar:
```bash
aws cloudformation describe-stacks
aws logs tail /aws/lambda/toyotatech-auth --follow
curl https://<ApiUrl>/auth/check-email -X POST -H "Content-Type: application/json" -d '{"email":"test@example.com"}'
```

Smoke test: register → verify-email → login → GET /me → PUT /profile → GET /garage/current → GET /garage/status

## Destruir Backend

```bash
sam delete
# ou
aws cloudformation delete-stack --stack-name toyotatech
```

Remove: HTTP API, Lambdas, Layer, DynamoDB, UserPool, Permission. (Antes: `aws/scripts/destroy.ps1`).

## Build App

- `eas.json`: `newArchEnabled: true`, `reactCompiler: true`
- `app.json`: Expo 57, `expo-router`, `splash-icon.png`
- EAS Build: `eas build --platform android/ios`

## Notas

- Credenciais Academy expiram - reexportar `AWS_ACCESS_KEY_ID`/`SECRET`/`SESSION_TOKEN`.
- Todas Lambdas usam `LabRole` (`arn:aws:iam::<account>:role/LabRole`).
- Layer `common` é empacotada automaticamente no `sam build` via `ContentUri: layers/common/`.
