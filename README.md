# FAMIL_IA — CasaOS App

**🇧🇷 Português · 🇺🇸 [English](./README.en.md)**

Repositório público com o `docker-compose.yml` e o ícone do **FAMIL_IA**, prontos para o [CasaOS](https://casaos.io/) como app personalizado. **Copy & run**: não é preciso preencher senhas nem tokens.

## Instalação (CasaOS)
1. CasaOS → **App Store** → **+ Instalar app personalizado / Importar Docker Compose**.
2. Importe o [`docker-compose.yml`](./docker-compose.yml) deste repositório.
3. Instale. Não há segredos para preencher.
4. Acesse em `http://IP-DO-CASAOS:3333`.

## Login inicial
- E-mail: `admin@familia.local`
- Senha: **gerada automaticamente no 1º boot** e impressa no log do container `familia_web` com a linha `Senha inicial do admin: ...`. Troque a senha após o primeiro login.

## Como funcionam os segredos (sem nada no compose)
- **Glue interno** (URLs `postgres`/`codex-api`, usuário/nome do banco, `CODEX_API_TOKEN` interno, modelo padrão) vem **embutido nas imagens** — só circula na rede Docker privada.
- **Segredos reais** (`SESSION_SECRET`, `API_VAULT_SECRET` e a senha inicial do admin) são **gerados no 1º boot** e guardados em `/DATA/AppData/famil_ia/web-secrets`.
- O PostgreSQL usa `POSTGRES_HOST_AUTH_METHOD=trust` porque **a porta não é publicada** (apenas o `3333` fica exposto). Rede isolada.

## Volumes / backup
| Caminho no host | Conteúdo |
|-----------------|----------|
| `/DATA/AppData/famil_ia/postgres` | Banco de dados |
| `/DATA/AppData/famil_ia/codex-auth` | Sessão OAuth da conta ChatGPT/Codex |
| `/DATA/AppData/famil_ia/web-secrets` | **Chaves geradas** (contém `API_VAULT_SECRET`) |

> ⚠️ Faça backup de `web-secrets`. Se ele for apagado, os tokens do cofre de APIs deixam de ser descriptografados e será preciso cadastrá-los novamente. As sessões também são invalidadas.

## Modelos de IA
- **ChatGPT/Codex por login** (OAuth Device Flow) — sem custo por token.
- **Chaves de API** (OpenAI, Anthropic, DeepSeek, Grok) via cofre de APIs do app.

## Requisitos
- Docker + Docker Compose (o CasaOS já inclui).
- Porta `3333` livre.
- Volumes em `/DATA/AppData/famil_ia/`.


