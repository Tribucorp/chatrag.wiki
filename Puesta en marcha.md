# Puesta en marcha (desarrollo local)

Requisitos: Node 22+, `uv`, Rust (`cargo`, para los módulos nativos del SDK), acceso de lectura a
`Tribucorp/tribu-sdk` y a los paquetes npm de la organización.

```bash
# Variables: .env.example lleva las del frontend y las del backend (CHATRAG_*, comentadas).
cp .env.example .env.local

# Frontend — @tribu/auth sale de GitHub Packages (privado)
export NODE_AUTH_TOKEN=$(gh auth token)   # token con read:packages
npm install
npm run dev                               # http://localhost:3000

# Backend — instala los tribu-* desde git (tag fijada en backend/pyproject.toml)
gh auth setup-git
cd backend
uv sync
uv run uvicorn chatrag_api.app:create_app --factory --reload --port 8080
```

Sin NIM ni Milvus la api arranca igual (los construye en segundo plano con reintentos), pero
`/query` responde 503 «arrancando». Para desarrollar sin GPU, los tests inyectan dobles:
`create_app(retriever=..., generator=...)`.

## Tests

```bash
cd backend
uv run pytest -q                 # unitarios
uv run pytest -m "" -q           # + integración con el SDK real
uv run ruff check . && uv run mypy --strict src
cd .. && npm test && npm run lint && npx tsc --noEmit
```

La CI (`.github/workflows/ci.yml`) hace lo mismo en cada PR: backend con el SDK real (secret
`TRIBU_SDK_PAT`) y Postgres efímero para `tribu-audit`; frontend con `npm ci`, lint, vitest y
`next build`.

## Variables más usadas

| Variable | Dónde | Para qué |
|---|---|---|
| `CHATRAG_API_URL` | app | URL de la api (server-only) |
| `CHATRAG_SERVICE_BEARER_TOKEN` | app + api | El BFF es el único que declara identidad |
| `CHATRAG_ADMIN_TOKEN` | app + api | Bearer de `/admin/*`; lo pone el BFF, nunca el navegador |
| `CHATRAG_AUTH_SECRET` | app | Secreto de sesión (obligatorio, sin default) |
| `CHATRAG_AUTH_DEMO_SEED` | app | `1` crea las cuentas demo de contraseña pública |
| `CHATRAG_SECRETS_DIR` | app + api | Secretos de primer arranque (si no hay variables) |
| `CHATRAG_VOICE_ENABLED` | app + api | Voz Riva, apagada por defecto |
| `CHATRAG_MILVUS_URI`, `CHATRAG_NIM_*_URL` | api | Milvus y NIM on-prem |
| `CHATRAG_EGRESS_HOSTS` | api | Allowlist de salida de `tribu-http` |
| `CHATRAG_AUDIT_DATABASE_URL`, `CHATRAG_AUDIT_CHAIN_KEY` | api | Traza WORM (opcional) |

Ver también: [[Home]] · [[Arquitectura]] · [[Despliegue]]
