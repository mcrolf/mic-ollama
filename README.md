# Ollama Docker Compose Setup

This project provides a Docker Compose configuration for running Ollama locally with Open WebUI for a user-friendly interface.

## Overview

- **Ollama**: Local LLM server running on port `11434`
- **Open WebUI**: Web-based user interface for interacting with Ollama, accessible on port `3000`

## Prerequisites

- Docker and Docker Compose installed on your system
- Sufficient system resources:
  - At least 10GB of RAM available
  - 2+ CPU cores recommended

## Services

### Ollama Service

- **Image**: `ollama/ollama:latest`
- **Port**: `11434` (mapped to host)
- **Container Name**: `ollama`
- **Data Storage**: Uses Docker named volume `ollama-data` (persists models and data)
- **Resource Limits**:
  - Memory: 10GB limit and reservation
  - CPUs: 2.0 limit, 1.0 reservation
- **Restart Policy**: `unless-stopped`

### Open WebUI Service

- **Image**: `ghcr.io/open-webui/open-webui:main`
- **Port**: `3000` (mapped from container port 8080)
- **Container Name**: `open-webui`
- **Authentication**: Disabled (`WEBUI_AUTH=false`)
- **Data Storage**: Uses Docker named volume `open-webui`
- **Ollama Connection**: Connects to Ollama via `host.docker.internal:11434`
- **Note**: A commented-out volume mount option exists in `compose.yml` for mounting a local directory

## Getting Started

### 1. Start Ollama Service

From the project root directory:

```bash
docker compose up -d
```

This will start the Ollama service in detached mode.

### 2. Start Open WebUI (Optional)

If you want to use the web interface:

```bash
cd open-web-ui
docker compose up -d
```

### 3. Access the Services

- **Ollama API**: `http://localhost:11434`
- **Open WebUI**: `http://localhost:3000`

## Usage

### Pulling Models

You can pull models using the Ollama CLI or API:

```bash
# Using curl
curl http://localhost:11434/api/pull -d '{"name": "llama2"}'

# Or using the ollama CLI (if installed locally)
docker exec ollama ollama pull llama2
```

### Interacting via Open WebUI

1. Open `http://localhost:3000` in your browser
2. Select or pull a model from the interface
3. Start chatting with your models

### Using the API Directly

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama2",
  "prompt": "Why is the sky blue?",
  "stream": false
}'
```

## Configuration

### Adding Read-Only Access to Local Directory

Currently, neither service mounts a local directory. If you want to mount your local Development directory:

**For Ollama service** (`compose.yml`):
```yaml
volumes:
  - ollama-data:/root/.ollama
  - /path/to/your/directory:/app/data:ro
```

**For Open WebUI** (`open-web-ui/compose.yml`):
Uncomment and modify the volume mount:
```yaml
volumes:
  - open-webui:/app/backend/data
  - /path/to/your/directory:/app/backend/data:ro
```

Replace `/path/to/your/directory` with your actual directory path. The `:ro` flag makes it read-only.

### Adjusting Resource Limits

Edit the `deploy.resources` section in `compose.yml` to adjust CPU and memory limits based on your system capabilities.

### Enabling Authentication in Open WebUI

To enable authentication in Open WebUI, modify `open-web-ui/compose.yml`:

```yaml
environment:
  - OLLAMA_BASE_URL=http://host.docker.internal:11434
  - WEBUI_AUTH=true  # Change to true
```

## Data Persistence

- **Ollama models and data**: Stored in Docker volume `ollama-data`
- **Open WebUI data**: Stored in Docker volume `open-webui`

These volumes persist even if containers are removed. To remove volumes:

```bash
# Remove Ollama volume
docker volume rm ollama-data

# Remove Open WebUI volume
docker volume rm open-webui
```

## Stopping Services

```bash
# Stop Ollama
docker compose down

# Stop Open WebUI
cd open-web-ui
docker compose down
```

## Troubleshooting

### Check Container Status

```bash
docker compose ps
```

### View Logs

```bash
# Ollama logs
docker compose logs ollama

# Open WebUI logs
cd open-web-ui
docker compose logs open-webui
```

### Restart Services

```bash
docker compose restart
```

## Notes

- The `data/` folder in this directory is currently not used by the configuration
- Models downloaded through Ollama are stored in the Docker volume, not in the local filesystem
- Make sure port `11434` and `3000` are not already in use by other services
- No local directory mounts are currently active - both services use Docker named volumes only
- The Open WebUI `compose.yml` includes a commented-out example for mounting a local directory

