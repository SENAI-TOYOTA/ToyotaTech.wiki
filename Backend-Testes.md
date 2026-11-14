# Testes e Qualidade

## Comandos

```bash
# lint
ruff check apps/server
ruff format --check apps/server

# unit + contrato
python3 -m pytest apps/server -q
```

Referência recente (2026-11-13): **ruff clean, 43 arquivos formatados**, **284 passed**.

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
└── test_tracking.py         # patch store.get_table por path do serviço
apps/server/tests/contract/
├── conftest.py
└── test_contract_services.py
```

Há 1 `conftest.py` central em `apps/server/conftest.py` (sys.path, env stubs e reset do cache da chave).

## O que cobre

| Área | Casos |
|---|---|
| Rate limit | no-op sem tabela, criação, consome, 429 esgotado, `#ttl` names, fail-open vs rethrow, handler 429 + Retry-After, OPTIONS pula, Cognito → 429 em login/refresh/verify/resend/set-password |
| Register worst-case | validação e-mail, Filter injection, UsernameExists, InvalidPassword, LimitExceeded → 429, política de senha (regex + blocklist), CPF DV Mod11 |
| Login worst-case | federado, credenciais inválidas, UserNotConfirmed, throttling |
| Functional | fluxos happy-path das rotas |
| Tracking | ingest HTTP com chave, validação, idempotência/replay, consistência e mescla de status |
| Contrato | shapes backend × tipos mobile (profile, garage, me) |

`services/auth`, `services/garage`, `services/profile` e `services/tracking` têm suítes próprias; `tests/contract` cobre os shapes.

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
| `backend-tests.yml` | `pytest apps/server` (**284** testes) |
| `frontend-lint.yml` | `tsc --noEmit`, `eslint`, `prettier` (mobile) |
| `frontend-tests.yml` | `jest` (mobile, **112** testes em 12 suítes) |
| `client-lint.yml` | `tsc --noEmit`, `eslint` (`apps/client`) — criado em 2026-10-23 |

Gate antes de push: ruff + pytest no backend, tsc + eslint + prettier + jest no mobile, tsc + eslint no client.
