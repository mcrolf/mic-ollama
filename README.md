# Ollama Docker Compose Setup

This project provides a Docker Compose configuration for running Ollama locally with Open WebUI for a user-friendly interface. Models are pulled automatically on first start, and external API access (Cursor, scripts, SDKs) is protected with a Bearer token via a small Caddy proxy.

## Intended Use Case

This setup is designed for:

- **Local Desktop Environments**: Run Ollama and Open WebUI on your personal computer for local development, testing, or personal use
- **Web App Hosting**: Deploy Open WebUI as a web application accessible over your network or the internet, providing a user-friendly interface for interacting with Ollama models

Whether you're running this on your local machine or hosting it as a web service, this configuration provides a complete solution for managing and interacting with local LLM models.

## Overview

| Service | Role | Host access |
| --- | --- | --- |
| **Ollama** | LLM server (internal only) | Not exposed on the host |
| **ollama-init** | One-shot model pull on deploy | N/A (runs once per `compose up`) |
| **ollama-proxy** | Caddy reverse proxy with Bearer auth | `http://localhost:11434` |
| **Open WebUI** | Web UI for chatting with models | `http://localhost:3000` |

Open WebUI talks to Ollama directly on the Compose network (`http://ollama:11434`) without authentication. Only the Caddy proxy is exposed on port `11434` and requires an API key for external clients.

## Prerequisites

- Docker and Docker Compose installed on your system
- Sufficient system resources:
  - At least 12GB of RAM available (10GB for Ollama + 2GB for Open WebUI)
  - 2+ CPU cores recommended
- Disk space for your chosen model(s) — check [Ollama model library](https://ollama.com/library) for sizes

## Environment Variables

Copy `.env.example` to `.env` and set the required values before starting:

```bash
cp .env.example .env
```

| Variable | Required | Description |
| --- | --- | --- |
| `OLLAMA_MODELS` | Yes | Comma-separated Ollama model tags to pull on deploy (e.g. `llama3.2:3b` or `qwen2.5:14b,llama3.3:8b`) |
| `OLLAMA_API_KEY` | Yes | Bearer token for external API access. Generate with `openssl rand -hex 32` |
| `OLLAMA_IMAGE_TAG` | No | Pin Ollama image tag (default: `latest`) |
| `WEBUI_IMAGE_TAG` | No | Pin Open WebUI image tag (default: `main`) |

If `OLLAMA_MODELS` or `OLLAMA_API_KEY` are missing, `docker compose` fails at parse time with a clear error.

## Getting Started

### Deploy

```bash
cp .env.example .env
# Edit .env: set OLLAMA_MODELS and generate OLLAMA_API_KEY
docker compose up -d
```

On first start, `ollama-init` pulls the configured model(s). This can take several minutes depending on model size and bandwidth. Open WebUI starts after the pull completes.

Monitor the pull:

```bash
docker compose logs -f ollama-init
```

On later deploys, `ollama pull` is idempotent — if the model already exists in the `ollama-data` volume, init finishes in seconds.

### Access the Services

- **Open WebUI**: `http://localhost:3000`
- **Ollama API** (authenticated): `http://localhost:11434` — requires `Authorization: Bearer <OLLAMA_API_KEY>`

Verify the API before configuring external tools:

```bash
curl http://localhost:11434/v1/models \
  -H "Authorization: Bearer $OLLAMA_API_KEY"
```

## Services

### Ollama

- **Image**: `ollama/ollama:latest`
- **Container name**: `ollama`
- **Host port**: None (internal Compose network only)
- **Data**: Docker volume `ollama-data`
- **Healthcheck**: `ollama list` — other services wait until healthy
- **Resources**: 10GB memory, 2 CPU limit

### ollama-init

- **Image**: `ollama/ollama:latest`
- **Purpose**: Pulls `OLLAMA_MODELS` against the running Ollama server via `OLLAMA_HOST=http://ollama:11434`
- **Restart**: `no` — runs once per `docker compose up`, not on daemon restarts
- **Depends on**: `ollama` healthy

### ollama-proxy

- **Image**: `caddy:2-alpine`
- **Host port**: `11434` → Caddy `8082`
- **Auth**: Validates `Authorization: Bearer <OLLAMA_API_KEY>` (see `Caddyfile`)
- **Depends on**: `ollama` healthy

### Open WebUI

- **Image**: `ghcr.io/open-webui/open-webui:main`
- **Host port**: `3000` (container `8080`)
- **Ollama URL**: `http://ollama:11434` (internal, no Bearer token)
- **Default models**: `DEFAULT_MODELS` from `OLLAMA_MODELS`
- **Authentication**: Disabled (`WEBUI_AUTH=false`)
- **Data**: Docker volume `open-webui`
- **Depends on**: `ollama` healthy, `ollama-init` completed successfully
- **Resources**: 2GB memory, 1 CPU limit

## Usage

### Interacting via Open WebUI

1. Open `http://localhost:3000`
2. The default model from `OLLAMA_MODELS` should appear in the model picker
3. Start chatting

### API with Bearer Authentication

All requests to `localhost:11434` must include your API key:

```bash
# List models (OpenAI-compatible)
curl http://localhost:11434/v1/models \
  -H "Authorization: Bearer $OLLAMA_API_KEY"

# Chat completion (OpenAI-compatible)
curl http://localhost:11434/v1/chat/completions \
  -H "Authorization: Bearer $OLLAMA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2:3b",
    "messages": [{"role": "user", "content": "Why is the sky blue?"}]
  }'

# Native Ollama generate endpoint
curl http://localhost:11434/api/generate \
  -H "Authorization: Bearer $OLLAMA_API_KEY" \
  -d '{
    "model": "llama3.2:3b",
    "prompt": "Why is the sky blue?",
    "stream": false
  }'
```

Replace `llama3.2:3b` with the exact tag from your `OLLAMA_MODELS`.

### Pulling Additional Models

The primary path is to add models to `OLLAMA_MODELS` in `.env` and run `docker compose up -d` again. You can also pull manually inside the stack:

```bash
docker exec ollama ollama pull <model-tag>
```

Manual pulls are stored in the same `ollama-data` volume. Open WebUI will see them without restarting.

### Changing Models

1. Update `OLLAMA_MODELS` in `.env`
2. Run `docker compose up -d`
3. `ollama-init` pulls any new tags; existing models remain in the volume

To free disk space after switching models:

```bash
docker exec ollama ollama rm <old-model-tag>
```

## External Client Setup

All external clients connect through the authenticated Caddy proxy using Ollama's OpenAI-compatible API. Use these values everywhere:

| Setting | Value |
| --- | --- |
| Base URL | `http://localhost:11434/v1` |
| API Key | Value of `OLLAMA_API_KEY` from `.env` |
| Model name | Exact tag from `OLLAMA_MODELS` (e.g. `llama3.2:3b`) |

Verify the proxy before configuring any client:

```bash
curl http://localhost:11434/v1/models \
  -H "Authorization: Bearer $OLLAMA_API_KEY"
```

**Localhost caveat:** Some IDE assistants route requests through a cloud backend and cannot reach `localhost` on your machine. Chat features that run locally usually work; others may need a public HTTPS tunnel (ngrok, Cloudflare Tunnel, etc.) with the tunnel URL as the base URL instead.

### Cursor

In Cursor settings (Models → OpenAI API):

| Setting | Value |
| --- | --- |
| Override OpenAI Base URL | `http://localhost:11434/v1` |
| API Key | `OLLAMA_API_KEY` from `.env` |
| Model | Exact tag from `OLLAMA_MODELS` |

Cursor's behavior with local endpoints varies by feature and version — Chat and Cmd+K with a localhost override often work from the local client, but some flows may require a tunnel as described above.

### Continue (VS Code / JetBrains)

[Continue](https://continue.dev) supports OpenAI-compatible local endpoints. Add a model entry to your Continue config (`~/.continue/config.json` or via the Continue UI):

```json
{
  "models": [
    {
      "title": "Ollama (local)",
      "provider": "openai",
      "model": "llama3.2:3b",
      "apiBase": "http://localhost:11434/v1",
      "apiKey": "your-ollama-api-key-from-env"
    }
  ]
}
```

Replace `llama3.2:3b` with your `OLLAMA_MODELS` tag and `apiKey` with `OLLAMA_API_KEY`. Continue runs in your editor and typically reaches `localhost` without a tunnel.

### OpenAI Python SDK (scripts and apps)

Use the official OpenAI client pointed at the proxy — no Ollama-specific SDK required:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key=os.environ["OLLAMA_API_KEY"],
)

response = client.chat.completions.create(
    model="llama3.2:3b",
    messages=[{"role": "user", "content": "Why is the sky blue?"}],
)
print(response.choices[0].message.content)
```

Set `OLLAMA_API_KEY` in your shell or load it from `.env` before running. Replace the model string with your configured tag.

## Configuration

### Adjusting Resource Limits

Edit the `deploy.resources` section in `compose.yml` to adjust CPU and memory limits. Pick a model that fits your Ollama memory reservation (e.g. `llama3.2:3b` ~2GB; 7B/8B models often need 4–5GB+).

### Enabling Authentication in Open WebUI

To require login in Open WebUI (separate from the Ollama API key):

```yaml
environment:
  - OLLAMA_BASE_URL=http://ollama:11434
  - DEFAULT_MODELS=${OLLAMA_MODELS}
  - WEBUI_AUTH=true
```

### Adding Read-Only Access to a Local Directory

For Open WebUI, uncomment and modify the volume mount in `compose.yml`:

```yaml
volumes:
  - open-webui:/app/backend/data
  - /path/to/your/directory:/opt/open-webui/knowledge_base:ro
```

Replace `/path/to/your/directory` with your actual path. The `:ro` flag makes it read-only.

## Data Persistence

- **Ollama models and data**: Docker volume `ollama-data`
- **Open WebUI data**: Docker volume `open-webui`

Volumes persist when containers are removed. To delete data:

```bash
docker volume rm ollama-data
docker volume rm open-webui
```

## Stopping Services

```bash
docker compose down
```

## Troubleshooting

### Check container status

```bash
docker compose ps
```

Expected after a successful deploy:

- `ollama` — running, healthy
- `ollama-init` — exited (0)
- `ollama-proxy` — running
- `open-webui` — running

### View logs

```bash
docker compose logs
docker compose logs ollama-init    # model pull progress
docker compose logs ollama-proxy  # auth / proxy errors
docker compose logs open-webui
```

### `docker compose up` fails immediately

- Ensure `.env` exists with `OLLAMA_MODELS` and `OLLAMA_API_KEY` set
- Compose validates these at parse time — missing vars produce an error like `Set OLLAMA_MODELS in .env`

### Open WebUI starts but no models appear

- Check `ollama-init` finished successfully: `docker compose ps` (should show exit 0)
- If init failed, inspect logs: `docker compose logs ollama-init`
- Confirm models on the server: `docker exec ollama ollama list`

### `401 Unauthorized` from the API

- Requests to `localhost:11434` must include `Authorization: Bearer <OLLAMA_API_KEY>`
- The key in your request must match `OLLAMA_API_KEY` in `.env`
- After changing `.env`, recreate the proxy: `docker compose up -d ollama-proxy`

### `ollama-init` fails or hangs

- Ensure `ollama` is healthy: `docker compose ps`
- Check network and disk space
- Verify the model tag exists on [ollama.com/library](https://ollama.com/library)
- Re-run: `docker compose up -d` (init runs again on each `compose up`)

### Port already in use

Ensure ports `11434` and `3000` are free, or change the host mappings in `compose.yml`.

### Out of memory during inference

- Choose a smaller model or increase the Ollama memory limit in `compose.yml`
- Models load into RAM on first inference (not kept warm at startup)

### Restart services

```bash
docker compose restart
```

## Security Notes

- Raw Ollama is **not** exposed on the host — only `ollama-proxy` listens on `11434`
- Treat `OLLAMA_API_KEY` like a password; do not commit `.env` to version control
- Open WebUI has no login by default (`WEBUI_AUTH=false`); enable it if exposing WebUI beyond your machine

## Notes

- All services live in a single `compose.yml`
- Models are stored in the Docker volume `ollama-data`, not in the local project directory
- `ollama-init` runs on every `docker compose up`, not on container daemon restarts — this is intentional so model changes in `.env` are applied on redeploy
