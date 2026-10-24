# Backlog de Limpeza

Mapeamento read-only do repositório (2026-09-23, `develop @ c30d4f8`). Cada item virou issue + card no **Project 30**.

**Status em 2026-10-24: todos os itens desta página estão `Done`** — #269, #270, #271, #272, #273, #274, #275, #276, #277, #278, #279 e #280 fechados entre 2026-10-20 e 2026-10-24. As tabelas abaixo ficam como registro histórico do mapeamento original.

Dois itens mudaram de decisão na execução: os **PDFs e PNGs acadêmicos foram mantidos** (#274 removeu apenas código e SVGs default) e as imagens `corolla-*.png` foram convertidas para JPEG (#278, 5,5 MB → 660 KB), em vez de descartadas.

## Visão geral do repo

| Área | Arquivos tracked | ~Tamanho | Estado |
|---|---|---|---|
| `apps/client` | 48 | 2,9 MB | dormante (últ. commit jun/2026) |
| `apps/mobile` | 58 | 6,8 MB | ativo |
| `apps/server` | 39 | 217 KB | ativo |
| `docs` | 19 | 7,9 MB | ~95% binários (PNG/PDF) |
| `infra` | 8 | 14 KB | sem refs em CI/docs |
| `.github` | 4 workflows | 4 KB | lint + tests (todos verdes) |
| **Total tracked** | **176** | **~18,4 MB** | `.git` ~24 MB |

Verificado: `legacy/` e monolito C# **já removidos** (2026-08-26); sem TODO/FIXME; sem segredos reais no git (só stubs `AWS_*_KEY="testing"` e `admin123` local no compose).

## P1 — urgente

| Issue | Card | Problema | Esforço |
|---|---|---|---|
| [#268](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/268) **Done** | CI forbid-comments | `backend-lint.yml` faz `grep '#'` e casa `#` em strings (`ratelimit.py` `f"{route}#{ip}"`, `#ttl`; `test_rate_limit.py`) → check vermelho desde #260 | S–M |
| [#269](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/269) | .gitignore raiz | Falta `.env*`, `coverage/`, `node_modules` raiz (`.venv/` e `.env` já cobertos) | S |
| [#270](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/270) | Refs quebradas | `api.ts:101` cita `deploy.ps1` deletado; `SAGA.md:58` imagem com path errado | S |
| [#271](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/271) | infra volumes | Compose ↔ .gitignore divergentes; README com serviços inexistentes; `version: 3.8` | S |

## P2 — should

| Issue | Card | Problema | Esforço |
|---|---|---|---|
| [#272](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/272) | README raiz | "cinco partes" lista 7; sem `apps/`/serverless; typo "Driagrama" | M |
| [#273](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/273) | Docs monolito | `docs/backend.md`, `frontend.md`, `BD/UML/CD.md` descrevem C#/Postgres deletado; 0 inbound na maioria | M |
| [#274](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/274) | Código/assets órfãos | `client/status`, `mobile/notifications.tsx`, ~5,5 MB PDFs/PNGs/SVGs sem ref | S–M |
| [#275](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/275) | Deps não usadas | client: `three`/`react-360`; mobile: 11 candidatas (validar peers) | S–M |
| [#276](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/276) **Done** | CI pytest + client | pytest e typecheck agora rodam na CI (4 workflows) | — |
| [#277](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/277) | Testes garage/profile | 0 testes nesses services; 3 conftest divergentes | M |
| [#279](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/279) | Decisão infra/ | Manter ou remover stack docker local IoT | S (decisão) |

## P3 — polish

| Issue | Card | Problema | Esforço |
|---|---|---|---|
| [#278](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/278) | Higiene mobile | app.json slug/package, imagens 5,5 MB, naming PT/raiz | M |
| [#280](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/280) | Git branches | main/develop divergidas (~16/18); órfãs `chatbot-toyota-giza`, `feature/web-restructure` | S |
| [#281](https://github.com/SENAI-TOYOTA/ToyotaTech/issues/281) **Done** | Testes mobile/client | jest no mobile (6 testes); `apps/client` segue sem lint CI | — |

## Lixo local (sem issue — limpar na estação)

Untracked/ignored, não versiona:
- `.aws-sam/` na raiz e em `apps/server/` (bundle com `test_*.py` copiados)
- `__pycache__` ×5, `.pytest_cache`, `.ruff_cache` ×3 (inclui `apps/mobile`)
- `apps/mobile/node_modules/` ~612 MB

## Não é problema
- Sem artefato de build rastreado; sem `.env` real no git
- Workflows apontam para paths existentes
- Mobile: components/hooks/services/utils/assets todos referenciados

## Fluxo do board
Backlog → In Progress → In Review → Done. Card só vai a Done após revisão sem modificações necessárias; se a revisão exigir mudança, permanece em In Review.
