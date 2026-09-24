# Handoff de Sessão

Documento de continuidade. Última atualização: **2026-09-24**.

## Estado do ambiente

| Item | Estado |
|---|---|
| Repo | `SENAI-TOYOTA/ToyotaTech`, workdir local, branch **`develop`** |
| develop | sincronizada com `origin/develop` @ `c30d4f8` |
| Conta AWS Academy | **DESATIVADA** 2026-09-23T17:35:32-07:00 (lab fechado; reabrir gera credencial nova) |
| Credenciais antigas | canceladas por policy `voc-cancel-cred` (deny em CloudFormation/Lambda) |
| Deploy | **bloqueado** até lab reabrir; última tentativa pode ter deixado stack em `UPDATE_ROLLBACK_FAILED` |
| Wiki | `ToyotaTech.wiki.git` (clone de trabalho pode ser refeito se `/tmp` limpar) |

## Trabalho concluído

### Issues fechadas
| # | Título | Board |
|---|---|---|
| #257 | AuthFunction sem COGNITO env no template | Done |
| #258 | Validação de e-mail e Filter injection | Done |

### Issue em revisão — **não fechar sem OK do usuário**
| # | Título | Board | Issue |
|---|---|---|---|
| **#260** | Adicionar WAF e rate limiting em `/auth/*` | **In Review** | **OPEN** |

#### O que #260 entregou (commit `c30d4f8`)
- Token bucket DynamoDB `common/ratelimit.py` (20 tokens/`route#ip`, refill 1/s, TTL 1h, `Decimal`, `#ttl`)
- Handler auth: `enforce_rate_limit` + fail-open na store; Cognito throttle → 429 + `Retry-After`
- `flows.py`: `LimitExceeded`/`TooManyRequests` → 429 em register/verify/resend/login/refresh/set-password
- `template.yaml`: HttpApi throttle Burst 50 / Rate 100; `AuthRateLimitTable`; `ExposeHeaders: [Retry-After]`; PreSignUp ARN nomeado
- **WAF fora de escopo** (WebACL só aceita ARN de REST API; projeto usa HTTP API) — documentado na issue
- Qualidade: ruff clean, **175 pytest** passed
- Smoke em produção (antes do ban): baseline 200, burst 429, `retry-after` OK

#### Pendências #260
1. Lab AWS voltar → credenciais novas no Academy
2. `aws sts get-caller-identity` → `describe-stacks` → se `UPDATE_ROLLBACK_FAILED`: `continue-update-rollback`
3. `sam deploy` (inclui CORS `ExposeHeaders` se não subiu)
4. Smoke: `access-control-expose-headers: Retry-After` em 429 + preflight
5. Revisão do usuário → card In Review → **Done** e fechar issue

### Sessão de limpeza (2026-09-23/24)
- Mapeamento read-only completo → [Backlog de Limpeza](Backlog-Limpeza)
- **14 issues criadas (#268–#281)**, todas **Project 30 → Backlog**
- Wiki ampliada: `Backend-Serverless`, `Backend-Rate-Limiting`, `Backend-Testes`, `Backend-Operacao` + páginas mobile atualizadas
- Commits: repo `c30d4f8` (push develop), wiki `997bf5a` + desta sessão

## Fluxo de trabalho (regras)
1. Board: **Project 30**, campo **Status** — options: Backlog `f75ad846`, In Progress `47fc9ee4`, In Review `3bebfd87`, Done `98236657`
2. Mutar card: GraphQL `updateProjectV2ItemFieldValue` (**NÃO** `updateProjectV2Item`)
3. Fechar issue **só** após revisão externa do usuário
4. Mudança em issue em revisão → manter card **In Review**
5. Push develop exige check `lint` (**hoje vermelho — #268**)
6. Commit: `tipo: mensagem (#issue)`; código sem comentários; ruff line 88; `rg` indisponível (usar grep)

## IDs do projeto
| Item | ID |
|---|---|
| Project 30 | `PVT_kwDODH2gWs4Bg4CM` |
| Campo Status | `PVTSSF_lADODH2gWs4Bg4CMzhf18Dk` |
| #260 | `PVTI_lADODH2gWs4Bg4CMzg4_y7E` |
| #261–#266 | ver `gh project item-list 30` |

## Comandos da próxima sessão
```bash
git status -sb && git log --oneline -5
gh issue list --repo SENAI-TOYOTA/ToyotaTech --state open --limit 30
gh project item-list 30 --owner SENAI-TOYOTA --limit 100

ruff check apps/server
python3 -m pytest apps/server/services/auth apps/server/services/tracking -q

# só com lab AWS ativo
aws sts get-caller-identity
aws cloudformation describe-stacks --stack-name toyotatech
# se preciso:
# aws cloudformation continue-update-rollback --stack-name toyotatech
```

## Próximos passos (ordem sugerida)
1. **AWS lab** → recuperar stack + deploy de #260 → smoke → fechar #260
2. **#268** CI verde
3. **#276** pytest no CI
4. **#272/#273** docs
5. Restante do [Backlog de Limpeza](Backlog-Limpeza)

## Outras issues abertas relevantes
#261 GarageTable GSI/chassi, #262 PUT /profile CPF, #263 senha/CPF, #264 tracking ingest auth, #266 mobile refresh/router — todas em Backlog.

## Contexto
Projeto acadêmico SENAI/Toyota: mobile Expo + web Next + backend serverless AWS Academy (SAM, Lambda Py3.12, DynamoDB, Cognito). Fluxo humano no board; sem ação AWS sem lab ativo.
