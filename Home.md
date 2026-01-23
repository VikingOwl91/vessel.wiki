# Vessel Wiki

Welcome to the Vessel documentation! Vessel is a modern, feature-rich web interface for local LLMs. It supports multiple backends including [Ollama](https://ollama.com), [llama.cpp](https://github.com/ggerganov/llama.cpp), and [LM Studio](https://lmstudio.ai).

## Quick Links

| Section | Description |
|---------|-------------|
| [[Getting Started]] | Installation, configuration, and your first chat |
| [[LLM Backends]] | Configure Ollama, llama.cpp, or LM Studio |
| [[Configuration]] | Environment variables and deployment options |
| [[Projects]] | Organize conversations, documents, and links |
| [[Knowledge Base]] | Upload documents for RAG (semantic retrieval) |
| [[Search]] | Semantic, title, and message search |
| [[Custom Tools]] | Create JavaScript, Python, or HTTP tools for your models |
| [[System Prompts]] | Manage prompts with model-specific defaults |
| [[Custom Models]] | Create Ollama models with embedded system prompts |
| [[Built-in Tools]] | Reference for web search, calculator, and more |
| [[API Reference]] | Backend endpoints and Ollama proxy |
| [[Development]] | Contributing, architecture, and testing |
| [[Troubleshooting]] | Common issues and solutions |

## What is Vessel?

Vessel is a **local-first UI for local LLMs**. It supports multiple backends (Ollama, llama.cpp, LM Studio) and prioritizes:

- Clean, distraction-free interface
- Minimal configuration
- Fast, responsive experience
- Privacy (everything runs locally)

## Key Features

### Chat
- Real-time streaming responses with token metrics
- Message branching — edit any message to create alternative paths
- Thinking mode — native support for reasoning models
- Markdown rendering with syntax highlighting
- Dark/Light themes

### Projects & Organization
- Projects — group related conversations together
- Pin and archive conversations
- Smart title generation
- Global search — semantic, title, and content search

### Knowledge Base (RAG)
- Upload documents to build a knowledge base
- Semantic search using embeddings
- Project-specific or global knowledge bases
- Automatic context injection

### Tools
- 5 built-in tools (web search, calculator, URL fetching, etc.)
- Create custom tools in JavaScript, Python, or HTTP
- Test tools before saving

### LLM Backends
- **Ollama** — Full model management (pull, delete, create custom)
- **llama.cpp** — High-performance inference with GGUF models
- **LM Studio** — Desktop app integration
- Switch backends without restart
- Auto-detection of available backends

### Models
- Browse and pull models from ollama.com (Ollama backend)
- Create custom models with embedded prompts
- Per-model parameters — temperature, context size, top_k/top_p
- Track model updates and capability detection

### Prompts
- Save and organize system prompts
- Assign default prompts to specific models
- Capability-based auto-selection (vision, code, tools, thinking)

## Requirements

- [Ollama](https://ollama.com/download) installed and running
- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- A modern web browser

## Getting Help

- **Issues**: [GitHub Issues](https://github.com/VikingOwl91/vessel/issues)
- **Source**: [GitHub Repository](https://github.com/VikingOwl91/vessel)

---

*Vessel is open source under the GPL-3.0 license.*
