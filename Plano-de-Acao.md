# Plano de Ação

Documento de execução. Criado em **2026-09-29** (base `develop @ eb80670`). **Atualizado em 2026-11-13** (base `develop @ aa21085`, `main @ a22a61d`).

Sequência fechada de trabalho, com issues e cards correspondentes. Substitui o rol de próximos passos do [Handoff](Handoff). As fases abaixo preservam o histórico; o estado corrente fica no Handoff e na seção 1.

## 1. Estado atual (2026-11-13)

| Item | Estado |
|---|---|
| `develop` / `main` | `aa21085` / `a22a61d`, sincronizados, árvore limpa |
| CI | 5 workflows **success** (inclui `client-lint`) |
| Qualidade backend | `ruff check` ✓ · `ruff format --check` (43) ✓ · detector comments ✓ · **287 pytest** ✓ |
| Qualidade mobile | `tsc --noEmit` ✓ · `eslint` ✓ · `prettier` ✓ · **120 jest** em 14 suítes ✓ |
| Deploy do HEAD | **feito** — `3b89c74` na stack `toyotatech`, `UPDATE_COMPLETE` em 2026-11-14 UTC |
| Lab AWS | credencial fornecida nesta sessão, usada só na mesma chamada; expira no fim |
| Credenciais | só via `export` na MESMA chamada (não persistem) |
| `~/.aws/credentials` | guarda credencial antiga; **escrita negada** no ambiente |
| Stack `toyotatech` | **`UPDATE_COMPLETE`** no deploy de `3b89c74` (2026-11-14 UTC), concorrência 9/10 |
| Docker / `moto` | Docker indisponível; `moto` instalado | Chromium headless disponível |

### Cards alterados em 2026-10-07

| # | Issue | Card | Issue |
|---|---|---|---|
| #261 | Política de senha e CPF | **Done** | CLOSED |
| #290 | `is_complete` exige CPF com DV | **Backlog** | OPEN (criada) |
| #291 | `$` do regex casa antes de `\n` | **Backlog** | OPEN (criada) |

### Entregue em 2026-10-07

- **`64539f1`** → revisão completa do #261 (código já mergeado). 5 desvios encontrados, 2 corrigidos, 1 virou issue, 2 eram cobertura. Detalhes em [Handoff](Handoff).
- **`132a56a`** → correção do erro próprio encontrado na validação ao vivo: rejeitar espaço nas pontas em vez de normalizar. API e mobile concordam, e o Cognito nunca recebe senha que recusa.
- **2 `sam deploy`** no lab, ambos `UPDATE_COMPLETE`. Concorrência 9/10 e throttle 10/20 reconferidos antes e depois, inalterados.
- **4 requisições** à API, todas em `/auth/register`, sequenciais. Tabela de resultados no [Handoff](Handoff).
- **210 pytest** (era 202) e **28 jest** (era 6). CI 4/4 verde em `132a56a`.
- **#291** — o bypass de `\n` final ficou inalcançável: a regra de whitespace roda antes do regex.

## 2. Sequência de execução

### Fase 0 — Pendências de revisão do usuário

Nada é executado sem ordem.

- [x] Fechar **#268** — fechada, card **Done**
- [x] Fechar **#261** — fechada em 2026-10-07 após revisão, card **Done**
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

> Os sub-itens da #286 seguem desmarcados porque **não há evidência de que cada um foi feito** — só o fechamento do card. O que existe hoje são 8 testes de contrato em `apps/server/tests/contract/`. Reconciliar na próxima revisão.

**Restrição:** sem escrita em nuvem e sem alteração em `flows.py`/`handler.py`. Código de teste à parte.

### Fase 2 — Lacunas de código

Issues criadas em 2026-09-29. **#282, #283, #284 continuam em In Review** em 2026-10-07.

| # | Issue | Lacuna |
|---|---|---|
| **#282** | Mobile: tratar 429 e Retry-After do rate limit | `ApiError` mobile guarda só `message`/`status`; zero menções a `429`/`retryAfter` em `app/`, `services/`, `contexts/`, `components/` |
| **#283** | Mobile: tratar 409 federado e consumir `isFederated` do `check-email` | `409` não tratado em nenhuma tela; `isFederated` declarado no tipo e nunca lido |
| **#284** | Template Cognito: declarar `UserPoolDomain` | template não declara domínio; fallback hardcoded não resolve; `UserPoolClient` sem Callback/Logout |
| **#285** | CI frontend: adicionar typecheck | `tsc` passa mas não é gate |
| **#286** | Testes de contrato backend↔mobile com `moto` | validação de contrato é manual e não repetível |

Ordem sugerida: **#285 → #286 → #282 → #283 → #284**.

> **#282 é consequência direta do #260.** Ao tocá-lo, o card do #260 permanece **In Review**.

### Fase 3 — Lab de volta: validação de condição real — **PARCIAL (2026-10-06)**

Único momento que atende "tem que funcionar igual quando apontar pra nuvem". Reconciliado em 2026-10-07 com o que o [Handoff](Handoff) registra.

- [x] Lab acessível → credencial nova no Academy
- [ ] **Decisão**: stack de teste separada (`toyotatech-test`) vs. definitiva — *recomendação: separada até estabilizar*. Não há registro da decisão; a stack `toyotatech` foi criada como definitiva
- [x] `aws sts get-caller-identity` → `describe-stacks` (sem `continue-update-rollback`; a stack foi `CREATE_COMPLETE` de zero)
- [x] `sam build` + `sam deploy` (procedimento em [Backend-Operacao](Backend-Operacao))
- [x] Smoke: `SMOKE_API_URL=<ApiUrl> python3 scripts/smoke_429.py 40` → `{200: 30, 429: 10}`, `retry-after: 1`
- [~] Smoke de ponta a ponta: `check-email`, `login`, `refresh`, `register` validados ao vivo. **`verify` e `garage`/`profile` ainda não** — o app exige navegador, que só ficou disponível em 2026-10-08 (Chromium headless via CDP, ver Handoff)
- [ ] Revalidar domínio Cognito (#284) com lab ativo
- [ ] Decidir destino do card **#260** — segue **In Review**

> A fase continua **aberta** pelos itens acima. Fechá-la depende de #284 e da decisão sobre #260.

### Fase 3b — #264 concluído (2026-11-12)

- [x] `common/ingest_key.py` com `hmac.compare_digest`, cache com TTL de 300s, fail-closed em 4 caminhos
- [x] `INGEST_KEY_PARAMETER_NAME` no template — **só o nome**, o valor fica no SSM
- [x] Caminho de invocação direta IoT removido (`extract_iot_tracking_payload`, `TRACKING_FIELDS`)
- [x] Simulador manda `X-Ingest-Key` e avisa no log em vez de postar num 401 engolido
- [x] Parâmetro `/toyotatech/garage/ingest/key` criado, `SecureString`, Version 1
- [x] `9c8a26d` pushed, CI 4/4 verde em 2026-10-16
- [x] **`sam deploy` de `78d8720`** — `UPDATE_COMPLETE` em 2026-11-12
- [x] IAM `ssm:GetParameter` no `LabRole` — 401 sem chave no primeiro request pós-deploy
- [x] Validação ao vivo: 401 sem chave; 200 com a chave segue com o usuário
- [x] Fechar #264 e mover o card — card em **Done** (2026-11-12)

### Fase 3c — Wave 1 do backlog (2026-11-13) — **EM ANDAMENTO**

- [x] **#295** unicidade de CPF — `0c04e05` + `4a25016` + `3b89c74`; corrida fechada e rate limit no `/profile`
- [x] **#296** auto-login pós-OTP — `aea6f05` + `d3f74c4` + `8cad1aa`; 429 e testes de tela
- [x] **#308** boleto — `ee77cae` + `d781d86` + `de512ba`; backfill, aviso e testes de tela
- [x] Merge sequencial, auditoria, correções finais e deploy — `3b89c74`, `UPDATE_COMPLETE`
- [ ] Cards #295, #296 e #308 permanecem em **In Progress** por decisão do Senhor
- [x] Duplicidade legada de CPF removida (2 perfis + reserva); contas preservadas
- [ ] Validação em aparelho/web
- [ ] Wave 2 — #303–#307, #310–#312, #313; #288 segue bloqueado por insumo externo

### Fase 4 — Backlog de limpeza — **CONCLUÍDA (2026-10-24)**

1. [x] **#276** pytest no CI + cobertura de `apps/client` — **Done**; `client-lint.yml` criado em `e4bef36`
2. [x] **#272** / **#273** docs (README raiz, docs do monólito) — **Done**
3. [x] Resto do [Backlog de Limpeza](Backlog-Limpeza): #269, #270, #271, #274, #275, #277, #278, #279, #280 — **Done**

Issues de produto: #262, #263, #266, #289, #290, #291 — **Done**. #264 **Done** em 2026-11-12. Backlog atual: **#288** (insumo externo) e os 9 cards de produto da Wave 2.

### Fase 5 — Reconciliação de branches — **CONCLUÍDA (2026-10-24)**

- [x] PR **#294** (`chore/280-reconcile`): merge de `develop` em `main`, 2 conflitos resolvidos (`.gitignore` união; `test_tracking.py` de `develop`), `deploy.md` de `main` preservado
- [x] Workflows passaram a rodar em `main` e o `client-lint` foi criado
- [x] `main` @ `a22a61d`; `develop` totalmente contido; 5 checks verdes
- [ ] Poda de `origin/chatbot-toyota-giza` e `origin/feature/web-restructure` — decisão da equipe

**#292** — fallback de sessão quando o SecureStore falha (logout silencioso). Saída da revisão do #266. Decisão de produto.

## 3. Regras vigentes

1. Board **Project 30**, campo **Status**: Backlog `f75ad846`, In Progress `47fc9ee4`, In Review `3bebfd87`, Done `98236657`
2. Mutar card via `gh project item-edit` (nunca `updateProjectV2Item`)
3. Fechar issue somente após OK do usuário
4. Card em issue revisada sai de **In Review** só por decisão do usuário
5. Commit `tipo: mensagem (#issue)`; código sem comentários; `ruff` + `ruff format` + **216** pytest + **56** jest antes de push
6. Push em `develop` exige os 4 checks verdes
7. Instalar dependência nova só com autorização prévia
8. Ação externa (deploy, escrita em nuvem) só com autorização prévia
9. **Orçamento de requests no lab**: o limite é apertado e já houve ban 2×. Contar as chamadas antes, sequencial, com intervalo. Não rodar `smoke_429.py` no volume padrão
10. `sam build` sem pipe mascarando exit code

## 4. Ambiente

| Recurso | Status | Consequência |
|---|---|---|
| Docker | indisponível | `sam local invoke` descartado |
| Navegador | Chromium headless via CDP | UI automatizável |
| `moto` | não instalado | bloqueia #286 até autorização |
| Node 24 + 596 deps mobile | ok | `tsc`/`eslint`/`prettier` executam |
| `flask`, `boto3`, `pytest`, `ruff`, `sam` | ok | backend testável localmente |
| Credencial AWS | fornecida em 2026-10-07 | exportar o trio na mesma chamada |
| Escrita em `~/.aws/credentials` | negada | credencial só via `export` na mesma chamada |
| Env vars entre chamadas | não persistem | cada chamada AWS reexporta o trio |

## 5. Comandos

```bash
# validação local completa
cd apps/server
ruff check . && ruff format --check . && python3 scripts/forbid_comments.py
python3 -m pytest . -q
npx jest

cd ../mobile
npx tsc --noEmit && npx eslint . --max-warnings=0 && npx prettier --check .
npx jest

# board
gh project item-list 30 --owner SENAI-TOYOTA --limit 100
gh issue list --repo SENAI-TOYOTA/ToyotaTech --state open --limit 40

# AWS — somente com credencial válida, exportar na MESMA chamada
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
aws sts get-caller-identity
aws cloudformation describe-stacks --stack-name toyotatech
aws lambda get-function-concurrency --function-name toyotatech-auth

# smoke — NÃO usar o volume padrão; o lab tem limite apertado
cd apps/server
SMOKE_API_URL=https://<ApiUrl> python3 scripts/smoke_429.py 5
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
| #290 | `PVTI_lADODH2gWs4Bg4CMzg_QxE8` |
| #291 | `PVTI_lADODH2gWs4Bg4CMzg_QxGA` |
