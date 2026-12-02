# FAMIL_IA — CasaOS App

Repositório público apenas com o `docker-compose.yml` e o ícone do app **FAMIL_IA**, pronto para ser adicionado ao [CasaOS](https://casaos.io/) como app personalizado.

## Instalação no CasaOS

1. Abra o CasaOS → **App Store** → **+ (Instalar um app personalizado)** ou **Importar do Docker Compose**.
2. Cole/importe o conteúdo do [`docker-compose.yml`](./docker-compose.yml) deste repositório.
3. Ajuste os valores marcados com ⚠️ (senhas e tokens) antes de instalar.
4. Acesse em `http://IP-DO-CASAOS:3333`.

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| `docker-compose.yml` | Definição dos serviços `postgres`, `codex-api` e `familia-web` + metadados `x-casaos` |
| `icon.png` | Ícone do app (512×512) usado pelo CasaOS |
| `icon.svg` | Versão vetorial do ícone |

## Avisos importantes de segurança

Este repositório é **público** e contém apenas valores de **exemplo**. Antes de usar em produção:

- Troque `POSTGRES_PASSWORD` e mantenha igual em `DATABASE_URL`.
- Gere um `CODEX_API_TOKEN` seguro e use o **mesmo valor** em `codex-api` e `familia-web`.
- Gere `SESSION_SECRET` (mín. 32 caracteres).
- Gere `API_VAULT_SECRET` com `openssl rand -hex 32` (não altere após cadastrar tokens no cofre).
- Altere `INITIAL_ADMIN_PASSWORD`.

## Requisitos

- Docker + Docker Compose (CasaOS já inclui).
- Porta `3333` livre.
- Volume em `/DATA/AppData/famil_ia/` (bind mounts do PostgreSQL e da sessão do codex).

## Modelos de IA

- Conta **ChatGPT/Codex** via OAuth (Device Flow) — sem custo por token.
- Chaves de **API** (OpenAI, Anthropic, DeepSeek, Grok) via cofre de APIs do app.
