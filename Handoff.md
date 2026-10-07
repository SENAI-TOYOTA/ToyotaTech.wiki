# Handoff de Sessão

Documento de continuidade. Última atualização: **2026-10-07**.

> O roteiro de trabalho está em **[Plano de Ação](Plano-de-Acao)**. Esta página guarda o estado.

## Estado do ambiente (2026-10-07)

| Item | Estado |
|---|---|
| Repo | `SENAI-TOYOTA/ToyotaTech`, branch **`develop`** @ `132a56a`, **sincronizado** com `origin/develop` |
| CI | 4 workflows **success** (`backend-lint`, `backend-tests`, `frontend-lint`, `frontend-tests`); última run em `132a56a` |
| Testes locais | **210** pytest · **28** jest · ruff ok · forbid_comments ok · tsc/eslint/prettier ok |
| Lab AWS | **ativo** — conta `886885695506`, `us-east-1`, credenciais fornecidas nesta sessão |
| Credenciais | só via `export` na MESMA chamada (não persistem entre chamadas) |
| Stack `toyotatech` | **`UPDATE_COMPLETE`** — 2 deploys nesta sessão, ambos sem rollback |
| ApiUrl | `https://a46zoh0zll.execute-api.us-east-1.amazonaws.com` (stage `$default`) |
| Cognito | pool `us-east-1_ZzJL63Bzk`, client `2d6otrpmbjagl0tnl98oojijc`, domínio `toyotatech-mobile` |
| Concorrência | auth 4 · garage 2 · profile 2 · tracking 1 = **9 de 10** (verificada após cada deploy) |
| Throttle da stage | `BurstLimit 10` / `RateLimit 20` |
| Wiki | `ToyotaTech.wiki.git` |
| Ambiente | sem Docker, sem navegador/playwright, sem `moto` |

> Os deploys de 2026-10-07 ficaram **dentro do orçamento de requests**: 4 chamadas à API no total, todas em `/auth/register`, sequenciais. Concorrência e throttle reconferidos antes e depois e inalterados.

## Cuidados com o lab

O lab da AWS Academy tem limite rígido e **já aplicou ban 2×** (ver #287). Antes de qualquer ação:

1. **Concorrência em 9/10.** `sam deploy` que suba um Lambda extra pode ser barrado. Conferir `get-function-concurrency` antes e não mexer em `ReservedConcurrent` sem decisão do usuário.
2. **Throttle 10/20.** Flush de requisições gera 429. Nunca rodar `scripts/smoke_429.py` com o volume padrão — ele dispara requisições de propósito.
3. **Orçamento de requests.** Se a validação exigir rede, contar as chamadas antes. Sequencial e com intervalo; 4 requests é o orçamento padrão para um smoke.
4. **Antes de qualquer deploy:** `describe-stacks` (checar `UPDATE_ROLLBACK_FAILED`), `sam build` sem pipe mascarando exit code.

## Board Project 30 (2026-10-07)

| Status | Qtd | Issues |
|---|---|---|
| **In Review** | 5 | #260, #266, #282, #283, #284 |
| **Backlog** | 17 | #262, #263, #264, #269, #270, #271, #272, #273, #274, #275, #277, #278, #279, #280, #289, #290, #291 |
| **Done** | 48 | — |

Nenhum card sai de **In Review** sem OK do usuário. Card só vai a **Done** após validação explícita.

> **#288** (provisionar Identity Provider Google no Cognito) está **aberta e sem card** no Project 30. Depende de #284. Pendente de decisão sobre criar o card.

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

### Sessão 2026-10-07 — revisão do #261
| # | Título | Referência |
|---|---|---|
| **#261** | Corrigir política de senha e CPF | `64539f1` |

### Issues criadas em 2026-10-07
| # | Título | Card |
|---|---|---|
| **#290** | `is_complete` exige CPF com DV válido antes de liberar garage | Backlog |
| **#291** | `$` do `PASSWORD_PATTERN` casa antes de quebra de linha final | Backlog |

## Entregas desta sessão (commits)

```
132a56a fix: reject passwords with edge whitespace instead of normalizing them (#261)
64539f1 fix: keep password validation aligned with what cognito stores (#261)
```

Push em `develop` feito, CI 4/4 verde nos dois commits. Dois `sam deploy` no lab, ambos `UPDATE_COMPLETE`.

### Registro da sessão 2026-10-06 (preservado)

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

- **#261 (entrega original)**: `validate_password_policy` (8-128, regex, blocklist manual — **sem zxcvbn**), `is_valid_cpf` (DV Mod11 + sequencial), `normalize_cpf` sem truncar; no mobile `validateCpf` + blocklist
- **#266**: guard `segments[0] ?? "(auth)"`, SecureStore `isAvailableAsync` + `try/catch`. **Interceptor movido para #289**; **`offline_access` descartado** (`ScopeDoesNotExistException` no Cognito)
- **Bug corrigido fora de escopo**: `AllowedOAuthScopes` do app client era só `openid email profile` — o `aws.cognito.signin.user.admin` já usado pelo código dava `invalid_scope` e **quebrava o authorize do Google**. Scope adicionado via `cli-input-json` (12 campos preservados)
- **#260**: throttle real é `Burst 10 / Rate 20` (o plano pedia 50/100); **WAF descartado** (WebACL só aceita REST API, o projeto é HTTP API)
- 8 cards atualizados com o estado real: #260, #261, #262, #264, #266, #269, #270, #277
- **#289 criada**: interceptor de refresh com checklist de 9 riscos (loop, corrida, mascarar 401, endpoints de auth, rede fora, stale closure)

> Esse bloco é histórico e foi **substituído** na revisão de 2026-10-07: o `offline_access` e o `AllowedOAuthScopes` seguem válidos, mas o blocklist do #261 foi corrigido (ver abaixo).

### Revisão do #261

O código do card já estava mergeado. A revisão do fonte encontrou 5 desvios; 2 eram reais, 1 virou issue, 2 eram cobertura.

- **Validação ≠ envio.** `validate_password_policy` validava via `coerce_text`, que aplica `.strip()`, mas `register` (`flows.py:93`) e `set_password` (`flows.py:290`) enviam a senha crua ao Cognito. `"Abc1234 "` era aceito pelo mobile (`register.tsx:36` valida, `:53` envia sem strip) e devolvia 400 do backend. `git show 9cab3b9` confirma que o desvio foi introduzido pelo próprio card.
- **Blocklist inerte.** Comparação é `password.lower() in WEAK_PASSWORDS`; nenhuma das 27 entradas tem maiúscula, então todas eram barradas antes pelo regex. E entradas com maiúscula nunca casam, porque só o lado consultado é normalizado. Adicionadas 4 em minúsculas que passam pela complexidade: `admin@2024`, `abc@1234`, `mudar@123`, `teste@123`.
- **Cobertura mobile.** `apps/mobile/__tests__/profileValidation.test.ts` — senha e CPF.
- **Paridade py ↔ ts.** `apps/mobile/__tests__/passwordPolicyParity.test.ts` lê a `frozenset` do fonte Python e valida a lista do mobile.
- **`is_complete` aceita CPF sem DV** — pré-existente (`git show 9cab3b9~1`), não é regressão. Virou #290.

**Revisado em 2026-10-07:** as correções foram validadas ao vivo. Ver a tabela abaixo.

## Validação ao vivo (API real)

- 7/7 (2026-10-06): senha fraca (`password123`, `12345678`, `short`) → 400; CPF `12345678901` e sequencial → 400; CPF válido `529.982.247-25` → 201; refresh inválido → 401
- 4/4 após mudança no app client: `check-email` 200 · login errado 401 · refresh 401 · register 201
- Authorize: `openid email profile aws.cognito.signin.user.admin` → **302 para tela de login**; com `offline_access` → `invalid_scope`

### 2026-10-07 — validação ao vivo do #261

**4 requisições**, todas em `/auth/register`, sequenciais. Zero chamadas fora desse orçamento.

| # | Senha | Resultado | O que provou |
|---|---|---|---|
| 1 | `"Abc1234 "` | 400 `Dados inválidos.` | Cognito **recusa** senha com espaço nas pontas (`InvalidParameterException`) |
| 2 | `"Admin@2024"` | 400 mensagem de política | **blocklist funcionando** |
| 3 | `"P@ssw0rd2026"` | **201** | controle: register íntegro, mesmo padrão de e-mail |
| 4 | `"Abc1234 "` | 400 `A senha não pode começar ou terminar com espaço.` | correção do `132a56a` no ar |

**Erro próprio, corrigido:** o `64539f1` removeu o `.strip()` partindo da premissa de que espaço em senha é legítimo. A premissa é falsa para o Cognito. O servidor passava a validar a senha e o Cognito recusava com mensagem opaca — a divergência com o mobile só mudou de camada. O `132a56a` troca normalização por **rejeição explícita** nos dois lados, com mensagem que nomeia o problema. Espaço interno segue passando intacto.

Pendência menor: usuário de teste `qa261c@example.com` ficou criado e não confirmado no pool do lab. Sem efeito.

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
| #290 | `PVTI_lADODH2gWs4Bg4CMzg_QxE8` |
| #291 | `PVTI_lADODH2gWs4Bg4CMzg_QxGA` |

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
1. Revisão dos 5 cards em **In Review** (#260, #266, #282, #283, #284)
2. **#289** (interceptor de refresh) — o único item pesado do Backlog
3. **#290** e **#291** — os dois achados da revisão do #261
4. **#288** — sem card no board; criar card ou fechar a issue
5. Deploy do `64539f1` quando o lab liberar, para validar as correções de senha ao vivo
6. Backlog de limpeza: [Backlog de Limpeza](Backlog-Limpeza)

> ~~Push da develop~~ — feito em `64539f1`, CI 4/4 verde.

## Contexto
Projeto acadêmico SENAI/Toyota: mobile Expo (SDK 57) + web Next + backend serverless AWS Academy (SAM, Lambda Py3.12, DynamoDB, Cognito). Fluxo humano no board; sem ação AWS sem autorização.
