# Operação e Incidentes

## Conta / lab AWS Academy

| Item | Detalhe |
|---|---|
| Conta | Academy / VocLab (`LabRole`) |
| Região | `us-east-1` |
| Credenciais | Temporárias — expiram; policy `voc-cancel-cred` cancela par antigo |
| Status em 2026-09-23 | **Conta desativada** ~17:35 -07:00; lab fechado ao reabrir |

Sintomas de expiração: `AccessDenied` com `voc-cancel-cred` em `cloudformation:*` / `lambda:UpdateFunctionCode`; `sts:GetCallerIdentity` pode continuar OK por pouco tempo.

### Recuperação (quando o lab voltar)

1. Gerar credenciais novas no Academy  
2. `aws sts get-caller-identity`  
3. `aws cloudformation describe-stacks --stack-name toyotatech`  
4. Se `UPDATE_ROLLBACK_FAILED`: `aws cloudformation continue-update-rollback --stack-name toyotatech`  
5. Deploy (ver abaixo)  
6. Smoke 429 / CORS  

## Deploy

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...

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

Outputs: `ApiUrl`, `UserPoolId`, `UserPoolClientId`.

## Smoke auth

```bash
API=https://<ApiUrl>

# baseline
curl -sS -o /dev/null -w "%{http_code}\n" -X POST "$API/auth/check-email" \
  -H "Content-Type: application/json" -d '{"email":"a@b.co"}'

# esperado no limite: 429 + retry-after
# (burst paralelo — refill 1/s; egress do lab pode ter 2 IPs)
```

Validar também: `access-control-expose-headers: Retry-After` no 429 e no preflight OPTIONS (depende do deploy do `CorsConfiguration.ExposeHeaders`).

## Logs

```bash
aws logs tail /aws/lambda/toyotatech-auth --follow
```

Eventos úteis: `Rate limit store error.`, `Cognito error.`, `Internal error.` (JSON com `requestId`, `method`, `path`, `sourceIp`).

## Known issues / backlog

| Status | Assunto |
|---|---|
| Em review (#260) | Deploy do `ExposeHeaders` pode faltar se stack não recuperada |
| Conta off | Sem deploy/smoke novos até reabrir lab |
| Decisão | WAF não aplicável a HTTP API no lab |
| Legado | `apps/server/legacy/auth_handler.py` (exclusão prevista #234) |

## Board (Project 30)

Fluxo: Backlog → In Progress → In Review → Done.  
Issue #260 permanece **aberta**, card **In Review** até revisão e deploy validados.
