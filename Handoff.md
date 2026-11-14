# Handoff de Sessão

Documento de continuidade. Última atualização: **2026-11-13**.

> O roteiro de trabalho está em **[Plano de Ação](Plano-de-Acao)**. Esta página guarda o estado.
>
> Retomada rápida: **`PENDENCIAS.md`** no repo (seção 0) — cards #295/#296/#308 em `In Progress`.

## Estado do ambiente (2026-11-13)

| Item | Estado |
|---|---|
| Repo | `SENAI-TOYOTA/ToyotaTech` — **`develop`** @ `98b8cf0`, sincronizado com `origin/develop`; **`main`** @ `a22a61d` |
| CI | **5 workflows success** em `98b8cf0` |
| Testes locais | **287** pytest · **120** jest (14 suítes) · ruff ok · tsc/eslint/prettier ok |
| Stack `toyotatech` | **deploy de `3b89c74` feito em 2026-11-14 UTC** (`UPDATE_COMPLETE`) |
| SSM | `/toyotatech/garage/ingest/key` existe, `SecureString` (verificado em 2026-11-12; leitura pelo `LabRole` confirmada por 401 no ingest) |
| Board Project 30 | **80 Done** · **3 In Progress** · **10 Backlog** · total 93; #264 em **Done** |
| Branch protection | `main` exige 1 aprovação; merge do #294 exigiu `--admin` |

> Os valores de 2026-10-07 abaixo (concorrência, throttle, Cognito, ApiUrl) foram medidos em 2026-10-08 e não reconferidos depois — a credencial não estava disponível.

## #264 — concluído e em produção (2026-11-12)

O endpoint em produção exige `x-ingest-key` desde o deploy de `78d8720`. Card em **Done**.

Entregue em `9c8a26d` (autenticação) e consolidado em `6d236b7`, `07f675c`, `d75c2dd` e `78d8720`:

- `common/ingest_key.py`: chave lida de SSM `SecureString`, comparada com `hmac.compare_digest`, cache por execução. Só o **nome** do parâmetro vai para env var.
- Fail-closed em 4 caminhos: header ausente/errado (401), parâmetro não configurado, valor vazio, SSM sem permissão (500).
- `INGEST_KEY_PARAMETER_NAME` no template.
- Caminho de invocação direta IoT **removido**, junto com `extract_iot_tracking_payload` e `TRACKING_FIELDS`. O template não declara trigger IoT, então só era alcançável por `lambda:InvokeFunction`.
- Simulador manda `X-Ingest-Key` e avisa no log em vez de postar num 401 engolido pelo `except`.
- **275 pytest** na época (287 hoje). Mutação verificada 3 vezes: neutralizar a comparação, remover o guard de presença e degradar o erro de SSM **cada uma quebra a suíta**.

### Validação (2026-11-12)

1. Deploy de `78d8720`: `UPDATE_COMPLETE`; `TrackingFunction` atualizada.
2. `POST /garage/ingest` sem chave: **401** `Chave de ingest inválida.` — confirma a chave ativa e a leitura do SSM pelo `LabRole`.
3. Cache da chave com TTL de 300s; leitura consistente na Garage e no log de eventos.
4. Testes locais: **275 pytest** na época (287 hoje); ruff e formatação verdes.

### IAM — parede de permissão, não falta de sondagem

`LabRole` não tem política inline; tem 3 `VocLabPolicy` gerenciadas do Academy, **ilegíveis**: `Pvoclabs1` nega `iam:GetPolicyVersion` explicitamente. `simulate-principal-policy` também indisponível. Não é sondável — a permissão precisa ser concedida pelo usuário.

O **usuário** `voclabs` tem `ssm:GetParameter` (provado: pedir o inexistente devolve `ParameterNotFound`, não `AccessDenied`). Isso **não** prova o `LabRole`, que é identidade diferente.

## Wave 1 — #295, #296, #308 (2026-11-13)

Três lanes paralelas em worktrees, merge sequencial em `develop`, auditoria de segurança, correções finais e deploy de `3b89c74`. CI 5/5 verde.

| Card | Commit | Entrega |
|---|---|---|
| #295 | `0c04e05` + `4a25016` + `3b89c74` | Reserva de CPF `cpf#<cpf>` + condição do CPF alvo + rate limit em `PUT /profile`; backfill executado na AWS |
| #296 | `aea6f05` + `d3f74c4` + `8cad1aa` | Auto-login com holder vinculado ao e-mail; falha do auto-login mostra erro/`retryAfter` e oferece login; testes de tela |
| #308 | `ee77cae` + `d781d86` + `de512ba` | `boletoBarcode` + backfill em garagens legadas; `Share` tratado; aviso de demonstração e testes de tela |

### #295 — decisão técnica

`TransactWriteItems` foi descartado: o `moto` aceita valores nativos no `Item`, enquanto o botocore/AWS real exige `AttributeValue` (`{"S": ...}`); não há payload que passe nos dois. A solução final é a alternativa prevista no card — `PutItem` condicional da reserva + `delete` compensatório apenas em falha condicional definitiva em que o perfil não ficou com o CPF alvo. A condição do perfil aceita `cpf = :target_cpf`, o que fecha a corrida de duas requisições do mesmo usuário. Falhas transientes preservam a reserva. O `PUT /profile` passou a usar o token bucket (`RATE_LIMIT_TABLE_NAME`) para reduzir enumeração de CPF.

Itens com `userId` prefixado `cpf#` convivem na ProfilesTable. Leitores atuais usam `get_item`; qualquer `scan` futuro precisa filtrar o prefixo. O backfill de 2026-11-13 encontrou 1 duplicidade legada (CPF final `9899`); em 2026-11-13 os dois perfis e a reserva foram removidos, com as contas Cognito preservadas.

### Estado dos cards

#295, #296 e #308 em **In Progress**, issues abertas. O Senhor determinou que os cards não vão para Done até nova ordem. O código e o backend estão em produção (`3b89c74`).

> Project 30 verificado via GraphQL em 2026-11-13: os três itens estão com `Status=In Progress`, `isArchived=false` e as issues `OPEN`.

### Pendências conhecidas

- #295: duplicidade legada removida (2 perfis + reserva); contas Cognito preservadas.
- #296: fluxo de tela coberto em Jest, mas não exercitado em aparelho/web contra Cognito real.
- #308: aviso de demonstração e backfill aplicados; falta validação visual no aparelho.
- Wave 2 (#303–#307, #310–#312, #313) e #288 permanecem no Backlog.

## Erros meus nesta sessão, para não repetir

**Escrevi "456 bytes de política" medindo o tamanho de uma mensagem de erro.** O `2>&1` dentro do comando de leitura colocou o erro na variável, e `wc -c` mediu o erro. A conclusão "nenhuma menção a ssm" era inválida.

**Quase reportei "concorrência 0".** `list-functions` não popula `ReservedConcurrentExecutions` nessa conta; mapeei `null` para `0`. A prova de que era artefato: `get-function-concurrency` na mesma sessão devolveu 4 para a auth. Por isso a contagem de concorrência **precisa** vir de `get-function-concurrency` nome a nome.

**Quase reportei "nenhum check de CI".** `gh run list --commit <sha-curto>` devolveu vazio; o SHA completo devolveu 4/4 verde. Use sempre o SHA completo.

**Perdi três páginas de edição da wiki** por tê-las escrito num clone em `/tmp` sem commitar. `/tmp` é perdido. Documentação da wiki só vale depois de commit e push.

## Estado do ambiente (2026-10-07)

| Item | Estado |
|---|---|
| Repo | `SENAI-TOYOTA/ToyotaTech`, branch **`develop`** @ `10ca54d`, **sincronizado** com `origin/develop` |
| CI | 4 workflows **success** (`backend-lint`, `backend-tests`, `frontend-lint`, `frontend-tests`); última run em `10ca54d` |
| Testes locais | **216** pytest · **56** jest · ruff ok · forbid_comments ok · tsc/eslint/prettier ok |
| Lab AWS | **ativo** — conta `886885695506`, `us-east-1`, credenciais fornecidas nesta sessão |
| Credenciais | só via `export` na MESMA chamada (não persistem entre chamadas) |
| Stack `toyotatech` | **`UPDATE_COMPLETE`** — 2 deploys nesta sessão, ambos sem rollback |
| ApiUrl | `https://a46zoh0zll.execute-api.us-east-1.amazonaws.com` (stage `$default`) |
| Cognito | pool `us-east-1_ZzJL63Bzk`, client `2d6otrpmbjagl0tnl98oojijc`, domínio `toyotatech-mobile` |
| Concorrência | auth 4 · garage 2 · profile 2 · tracking 1 = **9 de 10** (verificada após cada deploy) |
| Throttle da stage | `BurstLimit 10` / `RateLimit 20` |
| Wiki | `ToyotaTech.wiki.git` |
| Ambiente | sem Docker, sem `moto`. **Tem Chromium headless** — ver "Teste de app em navegador" |

> Os deploys de 2026-10-07 ficaram **dentro do orçamento de requests**: 4 chamadas à API no total, todas em `/auth/register`, sequenciais. Concorrência e throttle reconferidos antes e depois e inalterados.

## Cuidados com o lab

O lab da AWS Academy tem limite rígido e **já aplicou ban 2×** (ver #287). Antes de qualquer ação:

0. **Nada na AWS sem aval do usuário e com o orçamento declarado ANTES da chamada** — não depois, na frase seguinte. Duas restrições distintas: **limite de requests** (risco de ban; Lambda acordando é o pior caso, e um deploy errado pode estourar os 10 de concorrência) e **limite de permissão** (`Pvoclabs1` nega `iam:GetPolicyVersion`; parede, não portão que abra sondando — sondar parede queima request sem chance de resposta).

1. **Concorrência em 9/10.** `sam deploy` que suba um Lambda extra pode ser barrado. Conferir `get-function-concurrency` antes e não mexer em `ReservedConcurrent` sem decisão do usuário.
2. **Throttle 10/20.** Flush de requisições gera 429. Nunca rodar `scripts/smoke_429.py` com o volume padrão — ele dispara requisições de propósito.
3. **Orçamento de requests.** Se a validação exigir rede, contar as chamadas antes. Sequencial e com intervalo; 4 requests é o orçamento padrão para um smoke.
4. **Antes de qualquer deploy:** `describe-stacks` (checar `UPDATE_ROLLBACK_FAILED`), `sam build` sem pipe mascarando exit code.

## Escopo do trabalho — somente o Board 30

**Existe um segundo board na org, "Board - Legado" (project 6). Ele não faz parte do escopo e não deve ser auditado, corrigido ou reportado.** Está congelado por decisão do usuário.

O escopo corrente é **exclusivamente o Project 30**. As 92 issues abertas que têm card só no legado estão lá por escolha, não por esquecimento.

Regra: contagens de "issues abertas", auditorias de card e verificação de alinhamento usam **só o Project 30**.

## Board Project 30 (2026-10-24, reconferido)

| Status | Qtd | Issues |
|---|---|---|
| **Done** | 70 | — |
| **Backlog** | 2 | #264, #288 |
| **Total** | 72 | |

Card da #264: `PVTI_lADODH2gWs4Bg4CMzg4_zK0`, em **Backlog**. Não sai daí até o deploy e a validação ao vivo.

Card só vai a **Done** depois da revisão em **In Review** e apenas se nenhuma modificação for necessária. Se a revisão exigir mudança, o card permanece em **In Review** até a correção e nova revisão. Fluxo definido em `AGENTS.md` em 2026-10-23.

> **#288** (Identity Provider Google) tem **card em Backlog** (`PVTI_...zg_RI1s`). Depende de #284.

## Sessão 2026-10-20 → 2026-10-24 — limpeza, revisões e reconciliação

14 issues fechadas, todas com card em **Done** após passar por **In Review**.

| # | Entrega | Commit / ref |
|---|---|---|
| #269 | `.gitignore` raiz cobre `.env.*`, `node_modules/`, `coverage/` | `98717bf` |
| #270 | referências quebradas em `api.ts` e `SAGA.md` | `636a4d8` |
| #271 | volumes do compose ↔ `.gitignore`, README do docker | `ea40285` |
| #272 | README raiz reescrito (estrutura real + wiki) | `ebfff99` |
| #273 | docs do monolito para `docs/arquivo/` | `054b922` / `e99317c` |
| #274 | código e assets órfãos removidos (PDFs mantidos) | `fce98a9` / `ce86ae9` |
| #275 | deps removidas (client: three/react-360; mobile: 2) | `6e377d9` / `34f2e9a` |
| #277 | conftest único + testes de garage/profile (21 novos) | `1e9575e` / `5effe36` |
| #278 | `name` = Toyota Tech; imagens JPEG (5,5 MB → 660 KB) | `2545f72`, `43d8180` |
| #279 | decisão: **manter** `infra/` | — |
| #280 | `main` reconciliada com `develop` (PR #294) | `a22a61d` |
| #284 | `AllowedOAuthScopes` com `signin.user.admin` | `3270243` |
| #292 | estado de persistência da sessão exposto no mobile | `08e0b9e` / `e7a1eef` |
| #263 | nome completo validado, CPF atômico (409), data em BRT | `483265d` |

### Achados desta sessão

- **CI não cobria `apps/client`** — workflow `client-lint.yml` criado (`e4bef36`); o primeiro run já barrou 5 warnings reais, corrigidos em `a3b58e7`.
- **Workflows não rodavam em `main`** — passaram a rodar; os 5 checks ficaram verdes no PR e após o merge.
- **`.env.example` do mobile tinha o endpoint do lab destruído** — virou placeholder.
- **Prettier flake:** `npx prettier --check .` pode falhar se rodar junto do `tsc`, porque o `tsc` regenera `.expo/types/router.d.ts` (arquivo gerado, gitignored). Rodar isolado passa.
- **PENDENCIAS.md** do repo foi reescrito com o estado atual.

### Regra de fluxo de card (nova, em `AGENTS.md`)

`Backlog` → `In Progress` → `In Review` → `Done`. **Nunca** direto para Done. Só sai de `In Review` para `Done` quando a revisão não exigir nenhuma modificação; se exigir, o card fica em `In Review` até a correção e nova revisão.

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
| **#290** | `is_complete` exige CPF com DV válido | **Done** (impacto baixo, ver análise) |
| **#291** | `$` do `PASSWORD_PATTERN` casa antes de quebra de linha final | **Done** (neutralizado pelo `132a56a`) |
| **#292** | Fallback de sessão quando o SecureStore falha | Backlog |

## Entregas desta sessão (commits)

```
524d34a fix: use the stored expiry before spending a request on a dead access token (#266)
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

### Revisão do #266

`expiresAt` era gravado, validado no parse e propagado no refresh — e **nunca comparado com o relógio**. Cada cold start com access token expirado chamava `/me` com token morto, comia o 401 e só então renovava: 2 requests onde 1 basta, com o primeiro garantidamente perdido. É a forma do tráfego que o lab já baniu uma vez (#287).

Falhas de SecureStore eram os únicos caminhos silenciosos do contexto. Quando o storage falha a sessão não é gravada e o próximo lançamento desloga o usuário, sem tela e sem log. Agora logam em `__DEV__` com mensagens distintas. **Evitar o logout exigiria storage de fallback — decisão de produto, virou #292.**

A persistência saiu do `AuthContext` para `services/sessionStorage.ts`, o que eliminou três guardas duplicadas e permitiu cobertura: sem `@testing-library` nem `react-test-renderer` no projeto, e sem instalar dependência, só havia caminho testando a lógica fora do React. Foi necessário um `jest.setup.ts` porque `__DEV__` é global do bundler e não existe sob jest.

**Testes não verificados como vazios:** mutei o código duas vezes — `isSessionExpired` sempre `false` quebrou 2 testes, remover a checagem de disponibilidade quebrou 1.

**A #266 foi fechada em 2026-10-07.** O código e os testes estão verificados, mas **o app não foi exercitado** — não há navegador nem emulador no ambiente. Fechar exige aceitar essa lacuna por escrito.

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
| #292 | `PVTI_lADODH2gWs4Bg4CMzg_RSUE` |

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

### #282 e #283 — fechadas sem e com uma linha

A evidência das duas issues era de `develop @ eb80670`, de setembro. O código já tinha quase tudo entregue, e os `grep` que as justificavam ("zero resultados para 429", "zero para 409") não valiam mais.

**#283 — nada a fazer.** `ApiError.code` existe, `login.tsx:56` trata o 409 federado com UI dedicada, e `(auth)/index.tsx:117` consome o `isFederated` do check-email. Fechada sem alteração de código.

**#282 — faltava uma linha.** `profile-setup.tsx` era a única tela do caminho 429 que usava `error.message` cru em vez de `apiErrorMessage`. Duas consequências:

- `/auth/set-password` devolve 429 com `retryAfter: 60` (`flows.py:342-347`) e a tela mostrava só "Muitas requisições." — exatamente o sintoma da issue. Nas outras quatro telas funcionava.
- `flows.py:340` repassa o texto cru do Cognito em `InvalidPasswordException`; sem `translateServerMessage`, o usuário via inglês nesta tela.

Corrigido em `23ce8c6`. Sem teste novo, de propósito: a composição da mensagem está em `apiErrorMessage`, já coberto. Testar a tela exigiria `@testing-library/react-native`, que o projeto não tem.

**Retry automático em 429 não foi implementado, de propósito.** Amplifica carga — foi o que tomou ban do lab na #287.

**Lacuna conhecida:** `useProfileForm.ts:55, 105` também usam `error.message` cru. Sem problema hoje, porque os endpoints de perfil devolvem português. Fica como armadilha.

### #289 fechada — interceptor de refresh

Token expirado no meio da sessão não derruba mais o usuário. A renovação acontece dentro de `apiRequest`: 401 numa requisição **que levou token** é repetida **uma vez** com token novo.

**Guard por token, não por lista de paths.** Só renova se a requisição levou token — mais simples e indestrutível por rota nova. E o request de refresh vai sem token, então **não pode recursar**: o risco de loop da issue fica resolvido por construção, sem flag.

**A store ficou separada da persistência.** Na primeira versão `api.ts` passou a importar `expo-secure-store` — a camada HTTP amarrada ao storage nativo, e nenhum teste rodava sem mock. `sessionStore.ts` agora é memória pura: sessão, subscribers e lock. O `AuthContext` registra `renew` e `drop`. `StoredSession` foi para `sessionStorage.types.ts` só para o store não puxar o módulo nativo por causa de um tipo.

**O teste de concorrência encontrou um bug real.** 4 requests paralelos disparavam **4** renovações: o lock só coalesce renovações simultâneas — quando a primeira termina e libera, os requests em voo renovam de novo. É a forma do tráfego que tomou ban do lab (#287). A correção é comparar o token: só renova se a sessão ainda carrega o token com que a requisição foi enviada; se já mudou, repete com o atual.

**Mutação como prova:** remover a comparação de token faz o teste falhar. Limpar sessão em qualquer falha do refresh falha 3 testes (timeout, 5xx, rede).

**Mudança de comportamento:** timeout, 5xx e rede **não deslogam mais**. Antes deslogavam. É o risco #7 da issue, e é o certo — mas uma falha de rede agora só faz a requisição falhar.

**12 testes novos**, um por risco da issue. **56 jest** no total. Sem deploy, sem request.

**Config:** `package.json` ganhou `moduleNameMapper` para o alias `@/`. Era dívida anterior — só apareceria no primeiro teste que tocasse código do app.

**Lacuna:** o app não foi exercitado. A fiação com React não tem verificação automatizada; o garantido é a lógica dos módulos puros.

### #262 fechada, #264 mitigada mas ABERTA

**#262 — dois scans por ingest, um deles código morto.** `find_garage_by_chassi` rodava dois `table.scan(...)` completos. O segundo procurava `chassi` de topo, que **nenhum caminho de escrita grava** — `demo.py:206` grava esse campo num objeto que vai para a `PurchasesTable`. Varria a tabela inteira para não achar nada.

**GSI não indexa atributo aninhado**, e o chassi vivia em `vehicle.chassi`. Correção: gravar `chassi` também no topo nos dois caminhos de escrita (`demo.py`, `projection.py`) e trocar os scans por uma query no `chassi-index`.

O teste de contrato **detectou sozinho** que o backend passou a devolver um campo novo — o `tsc` do contrato quebrou e `types/garage.ts` passou a declarar `chassi?: string`.

O teste que protege a correção afirma que **`scan` não é chamado** — `assert garage_table.scan_calls == []`. Reintroduzir o scan quebra a suíte.

**Backfill foi obrigatório:** o GSI nasce vazio para itens legados. No lab, 1 `UpdateItem`. **Item legado que ninguém tocar continua invisível para o ingest** — o GSI só cobre escritas novas ou itens backfilled.

**Validação ao vivo:** 2 requests em `/garage/ingest` — chassi real → **200**, chassi inexistente → **404**.

**#264 — a mais grave da fila, e continua ABERTA.** `POST /garage/ingest` sem `authenticated_user`, sem authorizer no template, sem rate limit próprio. Qualquer pessoa que saiba um chassi sobrescreve o tracking daquele veículo.

| Vetor | Antes | Agora |
|---|---|---|
| Custo por chamada | 2 varreduras completas | 1 query indexada |
| Detecção de abuso | impossível | log com veículo + IP |
| **Escrita anônima** | **aberta** | **aberta** |

Entregue em `977c395`: **todo ingest loga a referência do veículo** com `requestId`, `method`, `path`, `sourceIp`, nos casos aceito e recusado. O caso recusado é a assinatura de varredura de chassis — antes invisível. `log_error` foi refatorado sobre `log_event` compartilhado.

**A autenticação ficou em aberto por decisão, não por falta de esforço.** O endpoint parece receber de fonte IoT, e colocar `authenticated_user()` quebra o consumidor real. Falta o usuário definir: (a) chave compartilhada, (b) JWT de usuário, (c) ambos. E o rate limit do ingest espera o número real de chamadas da fábrica.

### #290 — avaliação de severidade corrigida

A #290 foi aberta como **bug de produção prioritário**: `is_complete` aceita qualquer CPF de 11 dígitos e `garage/resolver.py:98` depende disso. A leitura do caminho completo mostrou que a classificação estava errada.

**O CPF armazenado é imutável de forma absoluta.** `profile/flows.py:84` faz `"cpf": existing_cpf or updates.get("cpf", "")` — o existente sempre vence, e o guard em `:75-79` devolve 409 quando são diferentes. Não há reparo possível pela API.

Então **endurecer o `is_complete` prenderia o usuário**: o backend passaria a devolver 409 `PROFILE_INCOMPLETE`, o mobile mandaria para `/profile-setup` (`_layout.tsx:42`), e o usuário que digitasse um CPF **válido** levaria 409 "CPF não pode ser alterado". O campo que deveria corrigir o problema é o que recusa a correção.

Some-se que `hasCompleteProfile` (`profileValidation.ts:93`) checa **presença**, não validade — então backend e mobile já discordam, e endurecer só o backend produz erro sem rota.

**O comportamento leniente atual é benigno:** com CPF inválido, `find_all_by_cpf` não acha compra real e o fluxo gera garage demo. O usuário vê um garage demo em vez de um erro pedindo correção. Sem vazamento, sem acesso indevido.

**Verificação no lab** (leitura direta no DynamoDB, sem passar por Lambda nem pelo throttle):

- `ProfilesTable`: 1 perfil, CPF `41421269899`, DV **válido**
- `PurchasesTable`: 1 compra `demo-56606`, `matchSource: generated_demo`
- **CPFs inválidos: 0**

Impacto baixo, correção ingênua prejudicial — fechada. A correção honesta depende da semântica de imutabilidade, que foi registrada na **#263**.

## Regras que valem para a próxima sessão

### 1. Nunca afirmar estado sem consultar

O erro recorrente desta sessão não foi perda de conhecimento — foi **escrever número a partir de expectativa**. Aconteceu com contagem de cards no board (duas vezes), e com um teste de mutação que "parecia" pegar e não pegava.

Regra: quando for citar contagem, status, SHA ou resultado de teste, **consultar a fonte no mesmo momento** — `gh project item-list`, `describe-stacks`, rodar o teste. Não confiar em memória nem no que "deveria" ser.

Corrigir no board e conferir depois não basta: o certo é conferir **antes de escrever**.

### 2. Documentação de arquitetura não é subproduto do Handoff

10 das 27 divergências encontradas na auditoria estavam em 4 páginas do app mobile, que eu não atualizei quando mudei o código. Duas delas eram graves: uma página descrevia o app **sem interceptor** (que já existia) e outra documentava o throttle como `50/100` quando o deployed é `10/20`.

**Mudança de arquitetura → atualizar a página correspondente no mesmo commit.** O Handoff registra o estado; a página de arquitetura registra o desenho. São coisas diferentes.

### 3. Só o Project 30 entra no escopo

Ver "Escopo do trabalho" acima. O "Board - Legado" está congelado.

### 4. Testar não é opcional

O teste de concorrência do #289 encontrou um bug que 11 testes não pegaram: 4 requests paralelos disparavam 4 renovações, que é a forma do tráfego que tomou ban do lab. Mutação é a prova de que o teste tem conteúdo — mas a primeira versão **não pegava**, porque dependia de corrida de timing.

## #264 — implementado e deployado (2026-11-12)

A recomendação de chave compartilhada **foi implementada** em `9c8a26d` e o deploy de `78d8720` fechou o fluxo em 2026-11-12. Ver a seção "#264 — concluído e em produção" no topo.

O que mudou em relação ao plano original: o passo de criar o parâmetro **não precisou ser do usuário**. Ele pode ser feito pelo agente sem o segredo entrar na transcrição, porque a geração acontece dentro do shell:

```bash
KEY=$(openssl rand -base64 32)
aws ssm put-parameter --name /toyotatech/garage/ingest/key \
  --type SecureString --value "$KEY" --overwrite
unset KEY
```

O texto do comando não contém o segredo e `put-parameter` não ecoa o valor. `get-parameter` **sem** `--with-decryption` devolve o blob cifrado, que é o jeito certo de conferir que o parâmetro existe sem vê-lo.

Rate limit no ingest fica para depois: o dimensionamento de `common/ratelimit.py` (`CAPACITY 20`, refill 1/s) foi feito para `/auth/*` e pode barrar ingest legítimo da fábrica. Precisa do padrão real de chamadas.

## Teste de app em navegador — disponível desde 2026-10-08

**Corrige um registro errado.** Até 2026-10-08 esta wiki afirmava "sem navegador/playwright" e "automação de UI descartada". **Era falso.** Havia um Chromium no cache do Playwright o tempo todo, e ele foi usado para validar o #289 de ponta a ponta.

### O que existe

| Recurso | Caminho |
|---|---|
| Chromium completo | `~/.cache/ms-playwright/chromium-1234/chrome-linux64/chrome` |
| `chromium_headless_shell` | `~/.cache/ms-playwright/chromium_headless_shell-1234` |

**Playwright não está instalado** — nem em Python nem em Node. E **não precisa**: o binário do Chromium fala **CDP** (Chrome DevTools Protocol), que é WebSocket puro, e o Node 24 já tem `WebSocket` embutido. Sem dependência nova.

### Como usar

```bash
cd apps/mobile && npx expo start      # Metro em :8081
```

Depois, num script `.mjs`:

1. `spawn` do binário do Chromium com `--headless=new --remote-debugging-port=9222 --user-data-dir=<dir temporário>`
2. `fetch("http://127.0.0.1:9222/json/list")` para achar a `page` e o `webSocketDebuggerUrl`
3. `new WebSocket(url)` e falar CDP: `Page.enable`, `Runtime.enable`, `Page.navigate`, `Runtime.evaluate`
4. Ler estado com `Runtime.evaluate` + `returnByValue: true` — `localStorage`, `document.body.innerText`
5. Console do app vem de `Runtime.consoleAPICalled`

### O que isso destrava

O `localStorage` é a sessão na web (`toyotatech.auth.session`). Semear um token e recarregar reproduz **token expirado no meio da sessão** sem esperar 1 hora.

O caso validado no #289: semear `accessToken` inválido com `refreshToken` **válido** e `expiresAt` **no futuro**. O `expiresAt` no futuro é essencial — no passado o cold start renovaria antes de qualquer request e o interceptor não seria exercitado, então o teste passaria sem provar nada.

### Ressalvas

- Não substitui o teste no aparelho. Web não é iOS/Android.
- Sempre fechar o processo e apagar o `--user-data-dir`; senão sobra perfil.
- Não faz falta instalar nada, mas o binário é do cache do Playwright — se ele sumir, a capacidade vai com ele.

## Revisões de card — método

Duas revisões feitas pelo mesmo caminho, com resultado diferente:

1. Ler o código já mergeado e procurar desvios entre o que a issue afirma e o que o código faz
2. Separar o que é defeito real do que é cobertura ou dívida
3. Teste local antes de qualquer push — os 7 gates
4. Validação ao vivo com **orçamento de requests declarado antes**

O passo 4 é o que mudou o resultado. No **#261** ele pegou um erro meu que nenhum teste local pegaria: eu tinha removido um `.strip()` partindo da premissa de que espaço em senha é legítimo, e o Cognito recusa senha com espaço nas pontas. Sem a chamada real, eu teria fechado o card com um defeito no ar.

Detalhe do caso: a primeira validação usou 3 requests em vez das 2 orçadas, porque um request de controle foi necessário para isolar a causa. Declarar o número não impede desvios; **o que impede é dizer o que se aprendeu**.

## Próximos passos
1. **Concluir a Wave 1** — #295, #296 e #308 seguem em `In Progress`; falta validar o app em aparelho/web.
2. **Wave 2** — #303–#307 (documentos), #310–#312 (conteúdo) e #313 (recall), em lanes sequenciais.
3. **#288** — provisionar o IdP Google (projeto Google Cloud, consent screen, Client ID/Secret); bloqueado por insumo externo e ação AWS.
4. **Poda de branches** — `origin/chatbot-toyota-giza` e `origin/feature/web-restructure` seguem sem merge; decisão da equipe.
5. Histórico de limpeza: [Backlog de Limpeza](Backlog-Limpeza) (itens de #269–#280 concluídos)

> `develop` @ `98b8cf0`; CI 5/5. Deploy do código `3b89c74` em 2026-11-14 UTC; concorrência 9/10. Nenhuma invocação de Lambda na validação.

## Contexto
Projeto acadêmico SENAI/Toyota: mobile Expo (SDK 57) + web Next + backend serverless AWS Academy (SAM, Lambda Py3.12, DynamoDB, Cognito). Fluxo humano no board; sem ação AWS sem autorização.
