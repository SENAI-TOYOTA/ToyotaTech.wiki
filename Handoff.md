# Handoff de Sessão

Documento de continuidade. Última atualização: **2026-10-06**.

> O roteiro de trabalho está em **[Plano de Ação](Plano-de-Acao)**. Esta página guarda o estado.

## Estado do ambiente (2026-10-06)

| Item | Estado |
|---|---|
| Repo | `SENAI-TOYOTA/ToyotaTech`, branch **`develop`** @ `319b290`, **ahead 10** (commits ainda não pushados) |
| CI | 4 workflows **success** (`backend-lint`, `backend-tests`, `frontend-lint`, `frontend-tests`); última run em `fe43c10` |
| Lab AWS | **aceso** — conta `voclabs`, `886885695506`, `us-east-1` |
| Credenciais | válidas, só via `export` na MESMA chamada (não persistem entre chamadas) |
| Stack `toyotatech` | **`UPDATE_COMPLETE`** — criada e atualizada sem rollback |
| ApiUrl | `https://a46zoh0zll.execute-api.us-east-1.amazonaws.com` (stage `$default`) |
| Cognito | pool `us-east-1_ZzJL63Bzk`, client `2d6otrpmbjagl0tnl98oojijc`, domínio `toyotatech-mobile` |
| Concorrência | auth 4 · garage 2 · profile 2 · tracking 1 = **9 de 10** |
| Throttle da stage | `BurstLimit 10` / `RateLimit 20` |
| Wiki | `ToyotaTech.wiki.git` |
| Ambiente | sem Docker, sem navegador/playwright, sem `moto` |

## Board Project 30 (2026-10-06)

| Status | Qtd | Issues |
|---|---|---|
| **In Review** | 6 | #260, #261, #266, #282, #283, #284 |
| **Backlog** | 15 | #262, #263, #264, #269, #270, #271, #272, #273, #274, #275, #277, #278, #279, #280, #289 |
| **Done** | 47 | — |

Nenhum card sai de **In Review** sem OK do usuário. Card só vai a **Done** após validação explícita.

## Issues fechadas

### Sessões anteriores
#238–#260 (validações), #257, #258, #265, #267, #268

### Sessão 2026-10-06
| # | Título | Referência |
|---|---|---|
| **#276** | CI: pytest no backend e typecheck no frontend | CI verde desde `fe43c10` |
| **#281** | Mobile/client: testes (jest 6) | — |
| **#287** | Reduzir chamadas frequentes nos Lambdas (ban AWS Lab 2×) | concorrência 4/2/2/1 |
| **#285** | CI frontend: `tsc --noEmit` como gate | — |
| **#286** | Testes de contrato backend↔mobile com `moto` | — |

## Entregas desta sessão (commits)

```
319b290 fix: drop offline_access scope unsupported by cognito (#266)
d86e08f fix: offline_access scope, auth guard fallback and secure storage fallback (#266)
9cab3b9 fix: strict password policy and cpf checksum validation (#261)
d7abb88 fix: translate profile save button and remaining ui strings
375273a fix: return 401 for unusable refresh tokens
0420db9 fix: translate remaining screens to pt-br
2f2167c feat: drop symbol requirement from cognito password policy
d89a2c7 fix: require symbol in client-side password validation
4feac88 fix: pt-br copy and client-side password validation on auth screens
76719a2 chore: sync mobile deps with expo sdk 57
```

- **#261**: `validate_password_policy` (8-128, regex, blocklist manual — **sem zxcvbn**), `is_valid_cpf` (DV Mod11 + sequencial), `normalize_cpf` sem truncar; no mobile `validateCpf` + blocklist
- **#266**: guard `segments[0] ?? "(auth)"`, SecureStore `isAvailableAsync` + `try/catch`. **Interceptor movido para #289**; **`offline_access` descartado** (`ScopeDoesNotExistException` no Cognito)
- **Bug corrigido fora de escopo**: `AllowedOAuthScopes` do app client era só `openid email profile` — o `aws.cognito.signin.user.admin` já usado pelo código dava `invalid_scope` e **quebrava o authorize do Google**. Scope adicionado via `cli-input-json` (12 campos preservados)
- **#260**: throttle real é `Burst 10 / Rate 20` (o plano pedia 50/100); **WAF descartado** (WebACL só aceita REST API, o projeto é HTTP API)
- 8 cards atualizados com o estado real: #260, #261, #262, #264, #266, #269, #270, #277
- **#289 criada**: interceptor de refresh com checklist de 9 riscos (loop, corrida, mascarar 401, endpoints de auth, rede fora, stale closure)

## Validação ao vivo (API real)

- 7/7: senha fraca (`password123`, `12345678`, `short`) → 400; CPF `12345678901` e sequencial → 400; CPF válido `529.982.247-25` → 201; refresh inválido → 401
- 4/4 após mudança no app client: `check-email` 200 · login errado 401 · refresh 401 · register 201
- Authorize: `openid email profile aws.cognito.signin.user.admin` → **302 para tela de login**; com `offline_access` → `invalid_scope`

## Fluxo de trabalho (regras)
1. Board: **Project 30**, campo **Status** — Backlog `f75ad846`, In Progress `47fc9ee4`, In Review `3bebfd87`, Done `98236657`
2. Mutar card: `gh project item-edit --project-id PVT_kwDODH2gWs4Bg4CM --field-id PVTSSF_lADODH2gWs4Bg4CMzhf18Dk --id <item.id> --single-select-option-id <option>`
3. Fechar issue **só** após OK do usuário
4. Mudança em issue em revisão → manter card **In Review**
5. Push develop exige os 4 checks verdes
6. Commit: `tipo: mensagem (#issue)`; código sem comentários; ruff line 88
7. Instalar dependência nova só com autorização
8. Ação externa (deploy, nuvem) só com autorização
9. **Cuidado com deploy**: checar antes `describe-stacks` (sem rollback) e `get-function-concurrency` (9/10); limite de 10 Lambdas simultâneas no lab
10. `sam build` **sem** pipe mascarando exit code (um `--quiet` inexistente já passou despercebido)

## IDs do projeto
| Item | ID |
|---|---|
| Project 30 | `PVT_kwDODH2gWs4Bg4CM` |
| Campo Status | `PVTSSF_lADODH2gWs4Bg4CMzhf18Dk` |
| #260 | `PVTI_lADODH2gWs4Bg4CMzg4_y7E` |
| #261 | `PVTI_lADODH2gWs4Bg4CMzg4_y-Q` |
| #266 | `PVTI_lADODH2gWs4Bg4CMzg4_zUE` |
| #276 | `PVTI_lADODH2gWs4Bg4CMzg8pko0` |
| #281 | `PVTI_lADODH2gWs4Bg4CMzg8pkvU` |
| #287 | `PVTI_lADODH2gWs4Bg4CMzg-A1Hs` |
| #289 | `PVTI_lADODH2gWs4Bg4CMzg_BDq4` |

## Comandos da próxima sessão
```bash
git status -sb && git log --oneline -5
gh issue list --repo SENAI-TOYOTA/ToyotaTech --state open --limit 40
gh project item-list 30 --owner SENAI-TOYOTA --limit 300

# validação local
export PATH="$HOME/.local/bin:$PATH"
ruff check apps/server && ruff format --check apps/server
.venv/bin/python -m pytest apps/server -q
cd apps/mobile && npx tsc --noEmit && npx eslint . && npx prettier --check . && npx jest

# AWS — exportar na MESMA chamada
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
aws sts get-caller-identity
aws cloudformation describe-stacks --stack-name toyotatech
```

## Próximos passos
1. **Push da develop** (ahead 10) — só com os 4 checks verdes
2. Revisão dos 6 cards em **In Review** (#260, #261, #266, #282, #283, #284)
3. **#289** (interceptor de refresh) — o único item pesado do Backlog
4. Backlog de limpeza: [Backlog de Limpeza](Backlog-Limpeza)

## Contexto
Projeto acadêmico SENAI/Toyota: mobile Expo (SDK 57) + web Next + backend serverless AWS Academy (SAM, Lambda Py3.12, DynamoDB, Cognito). Fluxo humano no board; sem ação AWS sem autorização.
