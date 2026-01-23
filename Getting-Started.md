# Getting Started

This guide will help you install Vessel and start chatting with local LLMs. Vessel supports multiple backends: **Ollama** (recommended), **llama.cpp**, and **LM Studio**.

## Prerequisites

Before installing Vessel, ensure you have:

1. **An LLM Backend** (choose one):
   - **Ollama** (recommended) - [Download here](https://ollama.com/download)
   - **llama.cpp** - [GitHub](https://github.com/ggerganov/llama.cpp)
   - **LM Studio** - [Download here](https://lmstudio.ai/)
2. **Docker** and **Docker Compose** - [Get Docker](https://docs.docker.com/get-docker/)
3. At least one model available in your chosen backend

> **Note:** This guide focuses on Ollama setup. For llama.cpp or LM Studio, see [[LLM Backends]].

## Configuring Ollama

Ollama must listen on all interfaces for Docker containers to connect.

### Option A: Using systemd (Linux, Recommended)

```bash
sudo systemctl edit ollama
```

Add these lines:
```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
```

Then restart:
```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

### Option B: Manual Start

```bash
OLLAMA_HOST=0.0.0.0 ollama serve
```

### Option C: Environment Variable

Add to your shell profile (`~/.bashrc` or `~/.zshrc`):
```bash
export OLLAMA_HOST=0.0.0.0
```

## Installation

### One-Line Install (Recommended)

```bash
curl -fsSL https://somegit.dev/vikingowl/vessel/raw/main/install.sh | bash
```

### Clone and Install

```bash
git clone https://github.com/VikingOwl91/vessel.git
cd vessel
./install.sh
```

The installer will:
- Check for Docker, Docker Compose, and Ollama
- Start the frontend and backend services
- Optionally pull a starter model (llama3.2)

### Manual Docker Compose

```bash
# Make sure Ollama is running
ollama serve

# Clone and start
git clone https://github.com/VikingOwl91/vessel.git
cd vessel
docker compose up -d
```

## Accessing Vessel

Once running, open your browser to:

```
http://localhost:7842
```

## Your First Chat

1. **Select a Model** - Use the model dropdown in the header to choose an installed model
2. **Type a Message** - Enter your prompt in the text area at the bottom
3. **Send** - Press Enter or click the send button
4. **Watch the Response** - See the model's response stream in real-time

## Interface Overview

### Header
- **Model Selector** - Switch between installed models
- **New Chat** - Start a fresh conversation
- **Search** - Search across all conversations
- **Theme Toggle** - Switch between dark and light modes

### Sidebar
- **Chat History** - Access previous conversations (grouped by date)
- **Projects** - Organize conversations into project folders
- **Models** - Browse, pull, and manage models
- **Tools** - Configure built-in and custom tools
- **Prompts** - Manage system prompt library
- **Knowledge** - Upload documents for RAG
- **Settings** - Configure preferences (unified settings hub)

### Chat Area
- **Messages** - Your conversation with the model
- **Input** - Type your messages here
- **System Prompt** - Optional prompt selector above input
- **Attachments** - Add images or files to your message

## Configuration

### Environment Variables

Create a `.env` file or set these variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_API_URL` | `http://localhost:11434` | Ollama API endpoint |
| `BACKEND_URL` | `http://localhost:9090` | Vessel backend |

### Docker Compose Override

Create `docker-compose.override.yml` for customizations:

```yaml
services:
  frontend:
    environment:
      - OLLAMA_API_URL=http://192.168.1.100:11434
    ports:
      - "3000:3000"  # Use different port
```

## Updating Vessel

### Via Install Script

```bash
./install.sh --update
```

### Via Docker Compose

```bash
docker compose pull
docker compose up -d
```

## Uninstalling

```bash
./install.sh --uninstall
```

Or manually:
```bash
docker compose down -v
```

## Next Steps

- [[LLM Backends]] - Configure llama.cpp or LM Studio as alternatives
- [[Projects]] - Organize conversations into projects
- [[Knowledge Base]] - Upload documents for RAG
- [[Search]] - Find conversations by content
- [[Custom Tools]] - Extend model capabilities with custom tools
- [[System Prompts]] - Set up prompts for different use cases
- [[Custom Models]] - Create specialized model variants
- [[Troubleshooting]] - Solutions to common issues
