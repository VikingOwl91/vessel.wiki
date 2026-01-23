# LLM Backends

Vessel supports multiple LLM backends, allowing you to use Ollama, llama.cpp, or LM Studio interchangeably.

## Supported Backends

| Backend | Description | Model Management | Default Port |
|---------|-------------|------------------|--------------|
| **Ollama** | Full-featured model management | Pull, delete, create custom models | 11434 |
| **llama.cpp** | OpenAI-compatible server | Models loaded at startup | 8081 |
| **LM Studio** | Desktop app with model library | Managed via LM Studio UI | 1234 |

## Quick Comparison

| Feature | Ollama | llama.cpp | LM Studio |
|---------|--------|-----------|-----------|
| Pull models from UI | Yes | No | No |
| Delete models | Yes | No | No |
| Create custom models | Yes | No | No |
| Native thinking mode | Yes | No | No |
| Native tool calling | Yes | No | No |
| Switch models at runtime | Yes | No | Yes |

## Ollama (Default)

Ollama is the default and most feature-rich backend. It provides:

- Model browsing and pulling from ollama.com
- Model deletion and management
- Custom model creation with embedded prompts
- Native thinking mode support
- Native tool calling support

### Setup

1. Install Ollama from [ollama.com](https://ollama.com/download)
2. Start Ollama: `ollama serve`
3. Pull a model: `ollama pull llama3.2`

Vessel auto-detects Ollama on the default port (11434).

## llama.cpp

llama.cpp provides a lightweight, high-performance inference server with an OpenAI-compatible API.

### Setup

1. Build or download llama.cpp from [GitHub](https://github.com/ggerganov/llama.cpp)
2. Download a GGUF model (e.g., from HuggingFace)
3. Start the server:

```bash
# Basic usage
llama-server -m model.gguf --host 0.0.0.0 --port 8081

# With GPU acceleration
llama-server -m model.gguf --host 0.0.0.0 --port 8081 -ngl 99

# With vision model (requires mmproj file)
llama-server -m model.gguf --mmproj mmproj.gguf --host 0.0.0.0 --port 8081 -ngl 99
```

> **Important:** Use `--host 0.0.0.0` to allow connections from Docker containers. Without it, llama-server only listens on `127.0.0.1` and won't be reachable from Vessel running in Docker.

### Using the Justfile

Vessel includes convenience commands for llama.cpp:

```bash
# List available models in ~/.vessel/models/
just models

# Start llama-server with a model
just llama-server mistral-7b-instruct-v0.2.Q4_K_M.gguf

# Custom configuration
just llama-server-custom model.gguf 8081 4096 99
```

### Model Storage

Place GGUF models in `~/.vessel/models/` for easy access via the justfile commands.

### Limitations

- Single model loaded at startup (no runtime switching)
- No model management from Vessel UI
- No native thinking or tool calling (text-based fallback works)

## LM Studio

LM Studio is a desktop application with a built-in model library and local server.

### Setup

1. Download LM Studio from [lmstudio.ai](https://lmstudio.ai/)
2. Download models through the LM Studio interface
3. Go to **Developer** tab → Start the server
4. In **Server Settings**, enable **"Serve on Local Network"**

> **Important:** Enable "Serve on Local Network" to allow connections from Docker containers. Without it, the server only listens on `127.0.0.1`.

### Limitations

- Model management through LM Studio app only
- No native thinking or tool calling
- Must keep LM Studio running

## Switching Backends

### Via Settings UI

1. Go to **Settings > AI Providers > Backends**
2. Click **Auto-Detect** to discover available backends
3. Click **Set Active** on your preferred backend

### Backend Persistence

Vessel remembers your last selected backend. On startup, it will:

1. Load backends from the server
2. Check if your last backend is still connected
3. Automatically activate it if available

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_URL` | `http://localhost:11434` | Ollama server URL |
| `LLAMACPP_URL` | `http://localhost:8081` | llama.cpp server URL |
| `LMSTUDIO_URL` | `http://localhost:1234` | LM Studio server URL |

### Example .env

```bash
# Use Ollama on a remote server
OLLAMA_URL=http://192.168.1.100:11434

# Use llama.cpp on a custom port
LLAMACPP_URL=http://localhost:8082

# Use LM Studio
LMSTUDIO_URL=http://localhost:1234
```

## Auto-Detection

Vessel can automatically detect available backends by probing default ports:

- Ollama: 11434
- llama.cpp: 8081, 8080
- LM Studio: 1234

Click **Auto-Detect** in Settings > AI Providers > Backends to scan for available backends.

## API Endpoints

The unified backend API is available at `/api/v1/ai/*`:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/ai/backends` | GET | List configured backends |
| `/api/v1/ai/backends/discover` | POST | Auto-detect available backends |
| `/api/v1/ai/backends/active` | POST | Set active backend |
| `/api/v1/ai/backends/:type/health` | GET | Health check for a backend |
| `/api/v1/ai/models` | GET | List models from active backend |
| `/api/v1/ai/chat` | POST | Chat completion (streaming) |

## Troubleshooting

### Backend shows "disconnected"

1. Verify the backend server is running
2. Check the URL in Settings > AI Providers > Backends
3. Ensure no firewall is blocking the connection

### llama.cpp not detected

1. Confirm llama-server is running: `curl http://localhost:8081/v1/models`
2. Check the port matches `LLAMACPP_URL`
3. **If using Docker**: Ensure llama-server was started with `--host 0.0.0.0` (not just `127.0.0.1`)

### LM Studio not detected

1. Confirm the server is running (Developer tab → Status: Running)
2. **If using Docker**: Enable **"Serve on Local Network"** in Server Settings

### Model not showing for llama.cpp

llama.cpp loads a single model at startup. The model name shown in Vessel is the filename of the loaded model.

### Chat fails with "model not found"

Ensure the active backend has a model available:
- **Ollama**: Pull a model first
- **llama.cpp**: Start with `-m model.gguf`
- **LM Studio**: Load a model in the app

## See Also

- [[Getting Started]] — Installation and first run
- [[Configuration]] — Environment variables
- [[Custom Models]] — Create Ollama models with embedded prompts
- [[Troubleshooting]] — Common issues
