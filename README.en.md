# FAMIL_IA — CasaOS App

**🇺🇸 English · 🇧🇷 [Português](./README.md)**

Public repository with the `docker-compose.yml` and icon of **FAMIL_IA**, ready to be added to [CasaOS](https://casaos.io/) as a custom app. **Copy & run**: no passwords or tokens to fill in.

## Install (CasaOS)
1. CasaOS → **App Store** → **+ Install custom app / Import Docker Compose**.
2. Import this repo's [`docker-compose.yml`](./docker-compose.yml).
3. Install. No secrets to fill in.
4. Open `http://YOUR-CASAOS-IP:3333`.

## First access (administrator)
On the first access — while there is **no administrator yet** — the screen asks you to **register an administrator e-mail and password**. After registering you are signed in directly, and on subsequent boots this option **disappears** (the normal login screen applies).

## Reset the administrator (optional)
If you need to reset the administrator e-mail/password, uncomment in `docker-compose.yml`:
```yaml
    environment:
      INITIAL_ADMIN_EMAIL: "new-admin@example.com"
      INITIAL_ADMIN_PASSWORD: "StrongNewPassword123"
```
Restart **once** and then **comment it again** (if left uncommented, the password is reapplied on every boot).

## How secrets work (nothing in the compose)
- **Internal glue** (`postgres`/`codex-api` URLs, DB user/name, internal `CODEX_API_TOKEN`, default model) is **baked into the images** — it only travels on the private Docker network.
- **Real secrets** (`SESSION_SECRET` and `API_VAULT_SECRET`) are **generated on first boot** and stored in `/DATA/AppData/famil_ia/web-secrets`.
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
