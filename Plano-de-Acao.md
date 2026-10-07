# Plano de Ação

Documento de execução. Criado em **2026-09-29** (base `develop @ eb80670`). **Atualizado em 2026-10-06** (base `develop @ 319b290`).

Sequência fechada de trabalho, com issues e cards correspondentes. Substitui o rol de próximos passos do [Handoff](Handoff).

## 1. Estado de partida (2026-09-29) — atualizado em 2026-10-06

| Item | Estado |
|---|---|
| `develop` | `eb80670`, sincronizado, árvore limpa |
| CI | Backend Lint **success**, Frontend Lint **success** |
| Qualidade backend | `ruff check` ✓ · `ruff format --check` (42) ✓ · detector comments ✓ · **202 pytest** ✓ |
| Qualidade mobile | `tsc --noEmit` ✓ · `eslint` ✓ · `prettier` ✓ |
| Lab AWS | **aceso** — conta `voclabs`, `886885695506`, `us-east-1` |
| Credenciais | válidas; só via `export` na MESMA chamada (não persistem) |
| `~/.aws/credentials` | guarda credencial antiga; **escrita negada** no ambiente |
| Stack `toyotatech` | **`UPDATE_COMPLETE`** — `ApiUrl` resolve; `ReservedConcurrent` 4/2/2/1 = 9/10 |
| Docker / navegador / `moto` | indisponíveis |

### Cards alterados nesta sessão

| # | Issue | Card | Issue |
|---|---|---|---|
| #260 | WAF e rate limiting em `/auth/*` | **In Review** | OPEN |
| #268 | Corrigir step forbid-comments no backend-lint | **Done** | OPEN |

### Entregue nesta sessão

- **#268** → `8e35cba`: `ruff format` nos 2 arquivos que derrubavam o CI + `apps/server/scripts/forbid_comments.py` (detector `tokenize`, ignora `#` em strings) no lugar do `grep '#'` cru.
- **Deploy #260** → stack `toyotatech` criada do zero em lab novo (não havia stack anterior), `CREATE_COMPLETE`, com `ExposeHeaders: [Retry-After]`.
- **Smoke #260** → baseline 200 · preflight 204 · burst 40 = `{200: 30, 429: 10}` · `retry-after: 1` · `access-control-expose-headers: retry-after` no 429 cross-origin.
- **`eb80670`** → `.env.example` com Outputs novos + `apps/server/scripts/smoke_429.py` (lê `SMOKE_API_URL`).
- **Diagnóstico mobile** (somente leitura) → 5 lacunas, 4 viraram issue (#282–#285).

## 2. Sequência de execução

### Fase 0 — Pendências de revisão do usuário

Nada é executado sem ordem.

- [x] Fechar **#268** — fechada, card **Done**
- [ ] **#260** segue **In Review** — validação ao vivo feita; destino só por decisão do usuário

### Fase 1 — Preparação sem lab

Objetivo: transformar a validação feita por leitura de código em algo repetível.

- [x] **#286** Testes de contrato backend↔mobile — **Done**
  - [ ] Autorização para `pip install moto` (dependência nova — sem OK não instala)
  - [ ] Harness executando `flows.py` / `handler.py` / `ratelimit.py` / `responses.py` reais com Cognito e DynamoDB simulados
  - [ ] Shapes × tipos TS: `check-email`, `register` (201), `login`, `refresh`, `verify`, `resend`, `set-password`, `profile`, `me`, `garage`, `tracking`
  - [ ] Status: `403 EMAIL_NOT_VERIFIED`, `409 FEDERATED_USER_NO_PASSWORD`, `429 + retryAfter`
  - [ ] Headers: `Access-Control-Expose-Headers: Retry-After`, `Allow-Origin` via `ALLOWED_ORIGIN`
  - [ ] Ligar ao CI
- [x] **#285** `tsc --noEmit` como gate em `frontend-lint.yml` — **Done**

**Restrição:** sem escrita em nuvem e sem alteração em `flows.py`/`handler.py`. Código de teste à parte.

### Fase 2 — Lacunas de código

Issues criadas em 2026-09-29. **#282, #283, #284 estão em In Review** desde 2026-10-06.

| # | Issue | Lacuna |
|---|---|---|
| **#282** | Mobile: tratar 429 e Retry-After do rate limit | `ApiError` mobile guarda só `message`/`status`; zero menções a `429`/`retryAfter` em `app/`, `services/`, `contexts/`, `components/` |
| **#283** | Mobile: tratar 409 federado e consumir `isFederated` do `check-email` | `409` não tratado em nenhuma tela; `isFederated` declarado no tipo e nunca lido |
| **#284** | Template Cognito: declarar `UserPoolDomain` | template não declara domínio; fallback hardcoded não resolve; `UserPoolClient` sem Callback/Logout |
| **#285** | CI frontend: adicionar typecheck | `tsc` passa mas não é gate |
| **#286** | Testes de contrato backend↔mobile com `moto` | validação de contrato é manual e não repetível |

Ordem sugerida: **#285 → #286 → #282 → #283 → #284**.

> **#282 é consequência direta do #260.** Ao tocá-lo, o card do #260 permanece **In Review**.

### Fase 3 — Lab de volta: validação de condição real — **CONCLUÍDA (2026-10-06)**

Único momento que atende "tem que funcionar igual quando apontar pra nuvem".

- [ ] Lab acessível → credencial nova no Academy
- [ ] **Decisão**: stack de teste separada (`toyotatech-test`) vs. definitiva — *recomendação: separada até estabilizar*
- [ ] `aws sts get-caller-identity` → `describe-stacks` → `continue-update-rollback` somente se houver stack em `UPDATE_ROLLBACK_FAILED`
- [ ] `sam build` + `sam deploy` (procedimento em [Backend-Operacao](Backend-Operacao))
- [ ] Smoke: `SMOKE_API_URL=<ApiUrl> python3 scripts/smoke_429.py 40`
- [ ] Smoke de ponta a ponta no app: `check-email → register → verify → login → refresh → garage/profile`
- [ ] Revalidar domínio Cognito (#284) com lab ativo
- [ ] Só então decidir destino do card **#260** e fechamento da issue

### Fase 4 — Backlog de limpeza

1. ~~**#276** pytest no CI + cobertura de `apps/client`~~ — **Done**
2. **#272** / **#273** docs (README raiz, docs do monólito)
3. Resto do [Backlog de Limpeza](Backlog-Limpeza): #269, #270, #271, #274, #275, #277, #278, #279, #280 (~~#281~~ Done)

Issues de produto, fora da sequência de limpeza: **#261** e **#266** estão em **In Review** (2026-10-06); #262, #263, #264 em Backlog.

Nova issue de produto: **#289** — interceptor de refresh em `apiRequest` (escopo tirado de #266).

## 3. Regras vigentes

1. Board **Project 30**, campo **Status**: Backlog `f75ad846`, In Progress `47fc9ee4`, In Review `3bebfd87`, Done `98236657`
2. Mutar card via GraphQL `updateProjectV2ItemFieldValue` (nunca `updateProjectV2Item`)
3. Fechar issue somente após OK do usuário
4. Card em issue revisada sai de **In Review** só por decisão do usuário
5. Commit `tipo: mensagem (#issue)`; código sem comentários; `ruff` + `ruff format` + 202 pytest antes de push
6. Push em `develop` exige check `lint` verde
7. Instalar dependência nova só com autorização prévia
8. Ação externa (deploy, escrita em nuvem) só com autorização prévia

## 4. Ambiente

| Recurso | Status | Consequência |
|---|---|---|
| Docker | indisponível | `sam local invoke` descartado |
| Navegador / playwright | indisponível | automação de UI descartada por enquanto |
| `moto` | não instalado | bloqueia #286 até autorização |
| Node 24 + 596 deps mobile | ok | `tsc`/`eslint`/`prettier` executam |
| `flask`, `boto3`, `pytest`, `ruff`, `sam` | ok | backend testável localmente |
| Credencial AWS | válida no lab | exportar o trio na mesma chamada |
| Escrita em `~/.aws/credentials` | negada | credencial só via `export` na mesma chamada |
| Env vars entre chamadas | não persistem | cada chamada AWS reexporta o trio |

## 5. Comandos

```bash
# validação local completa
cd apps/server
ruff check . && ruff format --check . && python3 scripts/forbid_comments.py
python3 -m pytest . -q

cd ../mobile
npx tsc --noEmit && npx eslint . --max-warnings=0 && npx prettier --check .

# board
gh project item-list 30 --owner SENAI-TOYOTA --limit 100
gh issue list --repo SENAI-TOYOTA/ToyotaTech --state open --limit 40

# AWS — somente com credencial válida, exportar na MESMA chamada
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
aws sts get-caller-identity

# smoke (lab ativo)
cd apps/server
SMOKE_API_URL=https://<ApiUrl> python3 scripts/smoke_429.py 40
```

## 6. IDs

| Item | ID |
|---|---|
| Project 30 | `PVT_kwDODH2gWs4Bg4CM` |
| Campo Status | `PVTSSF_lADODH2gWs4Bg4CMzhf18Dk` |
| #260 | `PVTI_lADODH2gWs4Bg4CMzg4_y7E` |
| #268 | `PVTI_lADODH2gWs4Bg4CMzg8pkhY` |
| #282 | `PVTI_lADODH2gWs4Bg4CMzg9jCkw` |
| #283 | `PVTI_lADODH2gWs4Bg4CMzg9jCmU` |
| #284 | `PVTI_lADODH2gWs4Bg4CMzg9jCno` |
| #285 | `PVTI_lADODH2gWs4Bg4CMzg9jCo4` |
| #286 | `PVTI_lADODH2gWs4Bg4CMzg9jCqI` |
| #261 | `PVTI_lADODH2gWs4Bg4CMzg4_y-Q` |
| #266 | `PVTI_lADODH2gWs4Bg4CMzg4_zUE` |
| #276 | `PVTI_lADODH2gWs4Bg4CMzg8pko0` |
| #281 | `PVTI_lADODH2gWs4Bg4CMzg8pkvU` |
| #287 | `PVTI_lADODH2gWs4Bg4CMzg-A1Hs` |
| #289 | `PVTI_lADODH2gWs4Bg4CMzg_BDq4` |
