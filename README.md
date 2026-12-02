# FAMIL_IA — CasaOS App

**🇧🇷 [Português](#-português) · 🇺🇸 [English](#-english)**

Repositório público com o `docker-compose.yml` e o ícone do **FAMIL_IA**, prontos para o [CasaOS](https://casaos.io/) como app personalizado. **Copy & run**: não é preciso preencher senhas nem tokens.

---

## 🇧🇷 Português

### Instalação (CasaOS)
1. CasaOS → **App Store** → **+ Instalar app personalizado / Importar Docker Compose**.
2. Importe o [`docker-compose.yml`](./docker-compose.yml) deste repositório.
3. Instale. Não há segredos para preencher.
4. Acesse em `http://IP-DO-CASAOS:3333`.

### Login inicial
- E-mail: `admin@familia.local`
- Senha: **gerada automaticamente no 1º boot** e impressa no log do container `familia_web` com a linha `Senha inicial do admin: ...`. Troque a senha após o primeiro login.

### Como funcionam os segredos (sem nada no compose)
- **Glue interno** (URLs `postgres`/`codex-api`, usuário/nome do banco, `CODEX_API_TOKEN` interno, modelo padrão) vem **embutido nas imagens** — só circula na rede Docker privada.
- **Segredos reais** (`SESSION_SECRET`, `API_VAULT_SECRET` e a senha inicial do admin) são **gerados no 1º boot** e guardados em `/DATA/AppData/famil_ia/web-secrets`.
- O PostgreSQL usa `POSTGRES_HOST_AUTH_METHOD=trust` porque **a porta não é publicada** (apenas o `3333` fica exposto). Rede isolada.

### Volumes / backup
| Caminho no host | Conteúdo |
|-----------------|----------|
| `/DATA/AppData/famil_ia/postgres` | Banco de dados |
| `/DATA/AppData/famil_ia/codex-auth` | Sessão OAuth da conta ChatGPT/Codex |
| `/DATA/AppData/famil_ia/web-secrets` | **Chaves geradas** (contém `API_VAULT_SECRET`) |

> ⚠️ Faça backup de `web-secrets`. Se ele for apagado, os tokens do cofre de APIs deixam de ser descriptografados e será preciso cadastrá-los novamente. As sessões também são invalidadas.

### Modelos de IA
- **ChatGPT/Codex por login** (OAuth Device Flow) — sem custo por token.
- **Chaves de API** (OpenAI, Anthropic, DeepSeek, Grok) via cofre de APIs do app.

---

## 🇺🇸 English

### Install (CasaOS)
1. CasaOS → **App Store** → **+ Install custom app / Import Docker Compose**.
2. Import this repo's [`docker-compose.yml`](./docker-compose.yml).
3. Install. No secrets to fill in.
4. Open `http://YOUR-CASAOS-IP:3333`.

### Initial login
- Email: `admin@familia.local`
- Password: **auto-generated on first boot** and printed in the `familia_web` container log as `Senha inicial do admin: ...`. Change it after the first login.

### How secrets work (nothing in the compose)
- **Internal glue** (`postgres`/`codex-api` URLs, DB user/name, internal `CODEX_API_TOKEN`, default model) is **baked into the images** — it only travels on the private Docker network.
- **Real secrets** (`SESSION_SECRET`, `API_VAULT_SECRET`, and the initial admin password) are **generated on first boot** and stored in `/DATA/AppData/famil_ia/web-secrets`.
- PostgreSQL uses `POSTGRES_HOST_AUTH_METHOD=trust` because **its port is not published** (only `3333` is exposed). Isolated network.

### Volumes / backup
| Host path | Content |
|-----------|---------|
| `/DATA/AppData/famil_ia/postgres` | Database |
| `/DATA/AppData/famil_ia/codex-auth` | ChatGPT/Codex OAuth session |
| `/DATA/AppData/famil_ia/web-secrets` | **Generated keys** (includes `API_VAULT_SECRET`) |

> ⚠️ Back up `web-secrets`. If it is deleted, API vault tokens can no longer be decrypted (re-register them) and sessions are invalidated.

### AI models
- **ChatGPT/Codex via login** (OAuth Device Flow) — no per-token cost.
- **API keys** (OpenAI, Anthropic, DeepSeek, Grok) through the app's API vault.

---

## Requirements / Requisitos
- Docker + Docker Compose (CasaOS includes both). / Docker Compose (o CasaOS já inclui).
- Port `3333` free. / Porta `3333` livre.
- Volumes under `/DATA/AppData/famil_ia/`. / Volumes em `/DATA/AppData/famil_ia/`.

