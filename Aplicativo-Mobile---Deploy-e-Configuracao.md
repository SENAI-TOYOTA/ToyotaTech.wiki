# Aplicativo Mobile - Deploy e Configuração

## Pré-requisitos

- Node.js 22 (versão usada nos workflows de CI); 24.19 validado localmente em 2026-11-15
- Expo CLI / EAS CLI (EAS CLI ≥ 19.0.8, conforme `eas.json`)
- AWS CLI + SAM CLI
- Conta AWS Academy (credenciais temporárias LabRole — **expiram**; policy `voc-cancel-cred` invalida o par antigo)

Operação completa: [Backend - Operação](Backend-Operacao)

## Desenvolvimento Mobile

```bash
cd apps/mobile
npm ci
npm start
npm run android
npm run ios
```

`package-lock.json` é versionado: use `npm ci` para instalar exatamente as versões travadas (1270 pacotes em 2026-11-15).

Gates locais:

```bash
npx tsc --noEmit && npm run check && npm test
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

## Deploy Backend (SAM)

```bash
cd apps/server
sam build --template-file template.yaml
sam deploy \
  --template-file .aws-sam/build/template.yaml \
  --stack-name toyotatech \
  --capabilities CAPABILITY_IAM \
  --no-confirm-changeset \
  --no-fail-on-empty-changeset \
  --resolve-s3
```

Recursos: 4 Lambdas + CommonLayer, HTTP API (16 rotas, throttle 10/20, CORS ExposeHeaders Retry-After), **5 DynamoDB** (inclui AuthRateLimitTable), Cognito + PreSignUp.

O nome das Lambdas só é fixo na `AuthFunction` (`toyotatech-auth`). As outras três recebem nome gerado pelo SAM, com sufixo que muda a cada deploy — para concurrency e logs, ler os nomes de `lambda list-functions`.

Saídas: `ApiUrl`, `UserPoolId`, `UserPoolClientId` → `apps/mobile/.env`.

Validar:

```bash
aws cloudformation describe-stacks --stack-name toyotatech
aws logs tail /aws/lambda/toyotatech-auth --follow
curl -sS -o /dev/null -w "%{http_code}\n" -X POST "$API/auth/check-email" \
  -H "Content-Type: application/json" -d '{"email":"test@example.com"}'
```

Smoke: register → verify-email → login → GET /me → PUT /profile → GET /garage/current → GET /garage/status. Rate limit: burst paralelo deve gerar 429 + `Retry-After`.

## Destruir Backend

```bash
sam delete --stack-name toyotatech
```

## Build App

- `eas.json`: `newArchEnabled: true`, `reactCompiler: true`
- EAS Build: `eas build --platform android/ios`

## Notas

- Credenciais Academy expiram — reexportar `AWS_ACCESS_KEY_ID` / `SECRET` / `SESSION_TOKEN`.
- Se stack ficar em `UPDATE_ROLLBACK_FAILED` após deny de permissão: `continue-update-rollback` com credencial válida.
- `.aws-sam/` está no `.gitignore` (build local não versiona).
- Conta Academy pode ser desativada ao fechar o lab — ver [Operação](Backend-Operacao).
