# Handoff de Sessão

Documento de continuidade. Última atualização: **2026-09-29**.

> O roteiro de trabalho está em **[Plano de Ação](Plano-de-Acao)**. Esta página guarda o estado.

## Estado do ambiente

| Item | Estado |
|---|---|
| Repo | `SENAI-TOYOTA/ToyotaTech`, workdir local, branch **`develop`** |
| develop | sincronizada com `origin/develop` @ `eb80670` |
| CI | Backend Lint **success**, Frontend Lint **success** |
| Lab AWS | **FORA** — página de abertura do lab indisponível (2026-09-29) |
| Credenciais | nenhuma válida; anterior expirou (`ExpiredToken`) |
| `~/.aws/credentials` | contém credencial antiga; **escrita negada** no ambiente |
| Stack `toyotatech` | provavelmente destruída (DNS do `ApiUrl` não resolve); **não confirmável** sem credencial |
| Deploy | bloqueado até lab voltar |
| Wiki | `ToyotaTech.wiki.git` (clone de trabalho pode ser refeito se `/tmp` limpar) |
| Ambiente | sem Docker, sem navegador/playwright, sem `moto` |

## Trabalho concluído

### Issues com card alterado — **não fechar sem OK do usuário**

| # | Título | Board | Issue |
|---|---|---|---|
| **#260** | Adicionar WAF e rate limiting em `/auth/*` | **In Review** | **OPEN** |
| **#268** | Corrigir step forbid-comments no backend-lint | **Done** | **OPEN** |

### Issues fechadas (sessões anteriores)
| # | Título |
|---|---|
| #257 | AuthFunction sem COGNITO env no template |
| #258 | Validação de e-mail e Filter injection |
| #267 | Corrigir CI e lint frágil |

#### O que #260 entregou (commit `c30d4f8`)
- Token bucket DynamoDB `common/ratelimit.py` (20 tokens/`route#ip`, refill 1/s, TTL 1h)
- Handler auth: `enforce_rate_limit` + fail-open; Cognito throttle → 429 + `Retry-After`
- `flows.py`: `LimitExceeded`/`TooManyRequests` → 429 em register/verify/resend/login/refresh/set-password
- `template.yaml`: HttpApi throttle Burst 50 / Rate 100; `AuthRateLimitTable`; `ExposeHeaders: [Retry-After]`; PreSignUp nomeado
- **WAF fora de escopo** (WebACL só aceita REST API; projeto usa HTTP API)

#### Pendências #260 — atualizado 2026-09-29
1. ~~Lab voltar → credenciais novas~~ — **lab caiu de novo no mesmo dia**
2. ~~`continue-update-rollback`~~ — **anulado**: não havia stack anterior; criei do zero
3. ~~`sam deploy` do `ExposeHeaders`~~ — **feito**: stack `toyotatech` `CREATE_COMPLETE` já com o header
4. ~~Smoke 429 + CORS~~ — **feito**: `{200: 30, 429: 10}`, `retry-after: 1`, `access-control-expose-headers: retry-after`
5. **Resta**: lab acessível → redeploy → smoke de ponta a ponta → revisão do usuário

> O deploy e o smoke de 2026-09-29 rodaram num lab novo e foram perdidos quando o lab caiu. Evidência do resultado registrada; a stack não deve mais existir.

### Sessão 2026-09-29
- **#268** resolvido → commit `8e35cba` (CI verde)
  - Causa real do vermelho era `ruff format --check`, não o `grep '#'` — o step `Forbid comments` aparecia como *skipped*
  - Novo `apps/server/scripts/forbid_comments.py` via `tokenize`: ignora `#` em strings e docstrings, acusa comentário real
- **Deploy #260** do zero em lab novo + smoke completo (ver pendências)
- **`eb80670`** → `.env.example` atualizado + `apps/server/scripts/smoke_429.py` (lê `SMOKE_API_URL`)
- **Diagnóstico mobile** (somente leitura) → 5 lacunas mapeadas
- **Issues criadas: #282–#286**, todas **Project 30 → Backlog**
- **Plano de ação** documentado → [Plano de Ação](Plano-de-Acao)

### Sessão de limpeza (2026-09-23/24)
- Mapeamento read-only → [Backlog de Limpeza](Backlog-Limpeza)
- **14 issues criadas (#268–#281)**, todas **Project 30 → Backlog**
- Wiki ampliada: `Backend-Serverless`, `Backend-Rate-Limiting`, `Backend-Testes`, `Backend-Operacao` + páginas mobile

## Fluxo de trabalho (regras)
1. Board: **Project 30**, campo **Status** — Backlog `f75ad846`, In Progress `47fc9ee4`, In Review `3bebfd87`, Done `98236657`
2. Mutar card: GraphQL `updateProjectV2ItemFieldValue` (**NÃO** `updateProjectV2Item`)
3. Fechar issue **só** após OK do usuário
4. Mudança em issue em revisão → manter card **In Review**
5. Push develop exige check `lint` (**verde desde `8e35cba`**)
6. Commit: `tipo: mensagem (#issue)`; código sem comentários; ruff line 88
7. Instalar dependência nova só com autorização
8. Ação externa (deploy, nuvem) só com autorização

## IDs do projeto
| Item | ID |
|---|---|
| Project 30 | `PVT_kwDODH2gWs4Bg4CM` |
| Campo Status | `PVTSSF_lADODH2gWs4Bg4CMzhf18Dk` |
| #260 | `PVTI_lADODH2gWs4Bg4CMzg4_y7E` |
| #268 | `PVTI_lADODH2gWs4Bg4CMzg8pkhY` |
| #282–#286 | ver [Plano de Ação](Plano-de-Acao) e `gh project item-list 30` |

## Comandos da próxima sessão
```bash
git status -sb && git log --oneline -5
gh issue list --repo SENAI-TOYOTA/ToyotaTech --state open --limit 40
gh project item-list 30 --owner SENAI-TOYOTA --limit 100

cd apps/server
ruff check . && ruff format --check . && python3 scripts/forbid_comments.py
python3 -m pytest . -q

# só com credencial válida — exportar na MESMA chamada
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
aws sts get-caller-identity
aws cloudformation describe-stacks --stack-name toyotatech
```

## Próximos passos
Seguir o **[Plano de Ação](Plano-de-Acao)**: Fase 0 (revisões pendentes) → Fase 1 (#285, #286) → Fase 2 (#282–#284) → Fase 3 (lab) → Fase 4 (limpeza).

## Contexto
Projeto acadêmico SENAI/Toyota: mobile Expo + web Next + backend serverless AWS Academy (SAM, Lambda Py3.12, DynamoDB, Cognito). Fluxo humano no board; sem ação AWS sem lab ativo.
