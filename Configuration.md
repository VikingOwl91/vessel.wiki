# Configuration

Vessel uses environment variables for configuration. All variables have sensible defaults, so you only need to set what you want to change.

## Quick Start

Copy `.env.example` to `.env` in the project root:

```bash
cp .env.example .env
```

Edit `.env` as needed, then restart Vessel.

## Environment Variables

### Backend (Go)

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8080` | HTTP server port |
| `DB_PATH` | `./data/vessel.db` | SQLite database file path |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama API endpoint |
| `LLAMACPP_URL` | `http://localhost:8081` | llama.cpp server endpoint |
| `LMSTUDIO_URL` | `http://localhost:1234` | LM Studio server endpoint |
| `GITHUB_REPO` | `VikingOwl91/vessel` | GitHub repo for version checking |

### Frontend (SvelteKit)

| Variable | Default | Description |
|----------|---------|-------------|
| `BACKEND_URL` | `http://localhost:9090` | Backend API endpoint |
| `OLLAMA_API_URL` | `http://localhost:11434` | Ollama API endpoint (for proxy) |
| `DEV_PORT` | `7842` | Vite development server port |

## Port Configuration

| Service | Default Port | Notes |
|---------|--------------|-------|
| Frontend (dev) | 7842 | Vite dev server |
| Backend | 8080 | Go server default |
| Backend (recommended) | 9090 | Used by justfile and Docker |
| Ollama | 11434 | Standard Ollama port |
| llama.cpp | 8081 | llama-server OpenAI-compatible API |
| LM Studio | 1234 | LM Studio local server |

> **Note:** The frontend's Vite proxy expects the backend on port 9090. When running the backend manually, either use `PORT=9090` or set `BACKEND_URL=http://localhost:8080` for the frontend.

## Naming Convention

You'll notice both `OLLAMA_URL` and `OLLAMA_API_URL` exist:

- **`OLLAMA_URL`** — Used by the Go backend
- **`OLLAMA_API_URL`** — Used by the Node.js/SvelteKit frontend

Both should point to the same Ollama instance. The naming difference exists because they're in different technology stacks with different conventions. We keep both to avoid breaking existing configurations.

## Example Configurations

### Local Development (Default)

```env
PORT=9090
OLLAMA_URL=http://localhost:11434
BACKEND_URL=http://localhost:9090
OLLAMA_API_URL=http://localhost:11434
```

### Remote Ollama Server

```env
OLLAMA_URL=http://192.168.1.100:11434
OLLAMA_API_URL=http://192.168.1.100:11434
```

### Alternative Backends (llama.cpp / LM Studio)

```env
# llama.cpp on custom port
LLAMACPP_URL=http://localhost:8082

# LM Studio on default port
LMSTUDIO_URL=http://localhost:1234

# Remote llama.cpp server
LLAMACPP_URL=http://192.168.1.100:8081
```

> **Note:** See [[LLM Backends]] for complete setup instructions for each backend.

### Docker Compose

When using Docker Compose, the services communicate via Docker networking:

```env
# In docker-compose.yml, services use container names:
# Backend connects to: http://ollama:11434
# Frontend connects to: http://backend:9090
```

### Custom Database Location

```env
DB_PATH=/var/lib/vessel/vessel.db
```

## Configuration Files

| File | Purpose |
|------|---------|
| `.env` | Your local configuration (git-ignored) |
| `.env.example` | Template with all available options |
| `docker-compose.yml` | Docker service configuration |
| `justfile` | Development command defaults |

## Troubleshooting

### Backend not reachable from frontend

Check that `BACKEND_URL` matches the port your backend is running on:

```bash
# If backend runs on 8080 (default)
BACKEND_URL=http://localhost:8080

# If backend runs on 9090 (justfile/Docker default)
BACKEND_URL=http://localhost:9090
```

### Ollama connection refused

1. Verify Ollama is running: `ollama list`
2. Check the URL matches your Ollama setup
3. If Ollama is remote, ensure the firewall allows connections

### Port already in use

Change the conflicting port:

```env
# If 9090 is taken
PORT=9091
BACKEND_URL=http://localhost:9091

# If 7842 is taken
DEV_PORT=3000
```

## See Also

- [[Getting Started]] — Installation and first run
- [[LLM Backends]] — Configure Ollama, llama.cpp, or LM Studio
- [[Development]] — Contributing and local setup
- [[Troubleshooting]] — Common issues
