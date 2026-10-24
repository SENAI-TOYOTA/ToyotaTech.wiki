# Testes e Qualidade

## Comandos

```bash
# lint
ruff check apps/server
ruff format --check apps/server

# unit + contrato
python3 -m pytest apps/server -q
```

Referência recente (2026-10-08): **ruff clean, 42 arquivos formatados**, **216 passed**.

## Layout

```
apps/server/services/auth/
├── conftest.py              # sys.path + RATE_LIMIT_TABLE_NAME=""
├── test_auth_functional.py
├── test_contract_auth.py
├── test_login_worst_case.py
├── test_rate_limit.py
└── test_register_worst_case.py
apps/server/services/tracking/
├── conftest.py              # sys.path inclui service dir
└── test_tracking.py         # patch store.get_table por path do serviço
apps/server/tests/contract/
├── conftest.py
└── test_contract_services.py
```

São **3** `conftest.py` divergentes entre si (sys.path e env stubs) — ver #277.

## O que cobre

| Área | Casos |
|---|---|
| Rate limit | no-op sem tabela, criação, consome, 429 esgotado, `#ttl` names, fail-open vs rethrow, handler 429 + Retry-After, OPTIONS pula, Cognito → 429 em login/refresh/verify/resend/set-password |
| Register worst-case | validação e-mail, Filter injection, UsernameExists, InvalidPassword, LimitExceeded → 429, política de senha (regex + blocklist), CPF DV Mod11 |
| Login worst-case | federado, credenciais inválidas, UserNotConfirmed, throttling |
| Functional | fluxos happy-path das rotas |
| Tracking | ingest IoT/HTTP, mescla status, patches de `get_table` |
| Contrato | shapes backend × tipos mobile (profile, garage, me) |

`services/garage/` e `services/profile/` seguem com **0 testes** (#277).

## Convenções

- Sem comentários no código; logs mínimos
- `RATE_LIMIT_TABLE_NAME` vazio em teste → bucket desligado por default
- Fakes para Dynamo/Cognito; `pytest.raises(ApiError)` quando esperado
- Ruff: line-length 88, exclui `.aws-sam/`

## CI

5 workflows em `.github/workflows/`, todos **success** (rodam em `develop` e `main`):

| Workflow | O que roda |
|---|---|
| `backend-lint.yml` | `ruff check`, `ruff format --check`, detector de comentários via `tokenize` |
| `backend-tests.yml` | `pytest apps/server` (**249** testes) |
| `frontend-lint.yml` | `tsc --noEmit`, `eslint`, `prettier` (mobile) |
| `frontend-tests.yml` | `jest` (mobile, **68** testes em 6 suítes) |
| `client-lint.yml` | `tsc --noEmit`, `eslint` (`apps/client`) — criado em 2026-10-23 |

Gate antes de push: ruff + pytest no backend, tsc + eslint + prettier + jest no mobile, tsc + eslint no client.
