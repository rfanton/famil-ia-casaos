# FAMIL_IA — CasaOS App

**🇺🇸 English · 🇧🇷 [Português](./README.md)**

Public repository with the `docker-compose.yml` and icon of **FAMIL_IA**, ready to be added to [CasaOS](https://casaos.io/) as a custom app. **Copy & run**: no passwords or tokens to fill in.

## Install (CasaOS)
1. CasaOS → **App Store** → **+ Install custom app / Import Docker Compose**.
2. Import this repo's [`docker-compose.yml`](./docker-compose.yml).
3. Install. No secrets to fill in.
4. Open `http://YOUR-CASAOS-IP:3333`.

## Initial login
- Email: `admin@familia.local`
- Password: **auto-generated on first boot** and printed in the `familia_web` container log as `Senha inicial do admin: ...`. Change it after the first login.

## How secrets work (nothing in the compose)
- **Internal glue** (`postgres`/`codex-api` URLs, DB user/name, internal `CODEX_API_TOKEN`, default model) is **baked into the images** — it only travels on the private Docker network.
- **Real secrets** (`SESSION_SECRET`, `API_VAULT_SECRET`, and the initial admin password) are **generated on first boot** and stored in `/DATA/AppData/famil_ia/web-secrets`.
- PostgreSQL uses `POSTGRES_HOST_AUTH_METHOD=trust` because **its port is not published** (only `3333` is exposed). Isolated network.

## Volumes / backup
| Host path | Content |
|-----------|---------|
| `/DATA/AppData/famil_ia/postgres` | Database |
| `/DATA/AppData/famil_ia/codex-auth` | ChatGPT/Codex OAuth session |
| `/DATA/AppData/famil_ia/web-secrets` | **Generated keys** (includes `API_VAULT_SECRET`) |

> ⚠️ Back up `web-secrets`. If it is deleted, API vault tokens can no longer be decrypted (re-register them) and sessions are invalidated.

## AI models
- **ChatGPT/Codex via login** (OAuth Device Flow) — no per-token cost.
- **API keys** (OpenAI, Anthropic, DeepSeek, Grok) through the app's API vault.

## Requirements
- Docker + Docker Compose (CasaOS includes both).
- Port `3333` free.
- Volumes under `/DATA/AppData/famil_ia/`.
