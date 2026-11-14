# Operação e Incidentes

## Conta / lab AWS Academy

| Item | Detalhe |
|---|---|
| Conta | Academy / VocLab (`LabRole`) |
| Região | `us-east-1` |
| Credenciais | Temporárias — expiram; policy `voc-cancel-cred` cancela par antigo |
| Status em 2026-09-23 | **Conta desativada** ~17:35 -07:00; lab fechado ao reabrir |
| Status em 2026-10-06 | **Lab ativo**, credenciais válidas (`voclabs`, `886885695506`); stack `toyotatech` **`UPDATE_COMPLETE`** |

Sintomas de expiração: `AccessDenied` com `voc-cancel-cred` em `cloudformation:*` / `lambda:UpdateFunctionCode`; `sts:GetCallerIdentity` pode continuar OK por pouco tempo.

### Recuperação (lab fora) — já executado em 2026-10-06

1. Gerar credenciais novas no Academy  
2. `aws sts get-caller-identity`  
3. `aws cloudformation describe-stacks --stack-name toyotatech`  
4. Se `UPDATE_ROLLBACK_FAILED`: `aws cloudformation continue-update-rollback --stack-name toyotatech`  
5. Deploy (ver abaixo)  
6. Smoke 429 / CORS  

Resultado de 2026-10-06: `UPDATE_COMPLETE` sem rollback, concorrência 4/2/2/1 = 9/10, smoke 7/7 + 4/4 aprovados.  
**Antes de qualquer deploy**: checar `describe-stacks` (sem `UPDATE_ROLLBACK_*`) e `get-function-concurrency` (9/10 — limite do lab é 10).

## Deploy

Regra: rodar `sam build` **sem** pipe mascarando exit code (um `--quiet` inexistente já passou despercebido e o deploy rodou com build velho).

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
| Em review (#260) | `ExposeHeaders` e 429 validados ao vivo; throttle real é `Burst 10 / Rate 20` |
| Lab | Ativo em 2026-10-06; credenciais só via `export` na mesma chamada |
| Decisão | WAF não aplicável a HTTP API no lab (WebACL só aceita REST API) |
| ~~Legado~~ | `apps/server/legacy/auth_handler.py` **removido** — #234 fechada |
| Pendente | Duplicidade legada de CPF; teste em aparelho/web; #288 (Google IdP) |

## Board (Project 30)

Fluxo: Backlog → In Progress → In Review → Done.  
Board em 2026-11-13: **Done (80)** · **In Progress (3)** #295, #296, #308 · **Backlog (10)** · total 93. Deploy `3b89c74` em produção.
