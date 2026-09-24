# Testes e Qualidade

## Comandos

```bash
# lint
ruff check apps/server

# unit (auth + tracking)
python3 -m pytest apps/server/services/auth apps/server/services/tracking -q
```

Referência recente: **ruff clean**, **175 passed**.

## Layout

```
apps/server/services/auth/
├── conftest.py              # sys.path + RATE_LIMIT_TABLE_NAME=""
├── test_auth_functional.py
├── test_login_worst_case.py
├── test_register_worst_case.py
├── test_rate_limit.py
apps/server/services/tracking/
├── conftest.py              # sys.path inclui service dir
└── test_tracking.py         # patch store.get_table por path do serviço
```

## O que cobre

| Área | Casos |
|---|---|
| Rate limit | no-op sem tabela, criação, consome, 429 esgotado, `#ttl` names, fail-open vs rethrow, handler 429 + Retry-After, OPTIONS pula, Cognito → 429 em login/refresh/verify/resend/set-password |
| Register worst-case | validação e-mail, Filter injection, UsernameExists, InvalidPassword, LimitExceeded → 429 |
| Login worst-case | federado, credenciais inválidas, UserNotConfirmed, throttling |
| Functional | fluxos happy-path das rotas |
| Tracking | ingest IoT/HTTP, mescla status, patches de `get_table` |

## Convenções

- Sem comentários no código; logs mínimos  
- `RATE_LIMIT_TABLE_NAME` vazio em teste → bucket desligado por default  
- Fakes para Dynamo/Cognito; `pytest.raises(ApiError)` quando esperado  
- Ruff: line-length 88, exclui `.aws-sam/`

## CI / pré-commit local

Não há pipeline de CI ativa documentada no repo. Gate local: ruff + pytest acima antes de commit.
