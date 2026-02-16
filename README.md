# Ollama Docker Compose Setup

This project provides a Docker Compose configuration for running Ollama locally with Open WebUI for a user-friendly interface.

## Intended Use Case

This setup is designed for:

- **Local Desktop Environments**: Run Ollama and Open WebUI on your personal computer for local development, testing, or personal use
- **Web App Hosting**: Deploy Open WebUI as a web application accessible over your network or the internet, providing a user-friendly interface for interacting with Ollama models

Whether you're running this on your local machine or hosting it as a web service, this configuration provides a complete solution for managing and interacting with local LLM models.

## Overview

- **Ollama**: Local LLM server running on port `11434`
- **Open WebUI**: Web-based user interface for interacting with Ollama, accessible on port `3000`

## Prerequisites

- Docker and Docker Compose installed on your system
- Sufficient system resources:
  - At least 12GB of RAM available (10GB for Ollama + 2GB for Open WebUI)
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
- **Resource Limits**:
  - Memory: 2GB limit and reservation
  - CPUs: 1.0 limit and reservation
- **Restart Policy**: `unless-stopped`
- **Note**: A commented-out volume mount option exists in `compose.yml` for mounting a local directory

## Getting Started

### Start All Services

From the project root directory:

```bash
docker compose up -d
```

This will start both Ollama and Open WebUI services in detached mode.

### Access the Services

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

**For Open WebUI** (in `compose.yml`):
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

To enable authentication in Open WebUI, modify the `open-webui` service in `compose.yml`:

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
# Stop all services
docker compose down
```

## Troubleshooting

### Check Container Status

```bash
docker compose ps
```

### View Logs

```bash
# View all logs
docker compose logs

# View specific service logs
docker compose logs ollama
docker compose logs open-webui
```

### Restart Services

```bash
docker compose restart
```

## Notes

- Both services are defined in a single `compose.yml` file
- The `data/` folder in this directory is currently not used by the configuration
- Models downloaded through Ollama are stored in the Docker volume, not in the local filesystem
- Make sure port `11434` and `3000` are not already in use by other services
- No local directory mounts are currently active - both services use Docker named volumes only
- The Open WebUI service in `compose.yml` includes a commented-out example for mounting a local directory

