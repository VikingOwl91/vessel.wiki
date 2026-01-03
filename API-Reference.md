# API Reference

Vessel's backend provides REST APIs for chat management, model operations, tool execution, and proxied access to Ollama.

## Base URL

```
http://localhost:9090/api/v1
```

## Endpoints Overview

### Core APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/version` | Get Vessel version |

### Chat Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/chats` | List all chats |
| `GET` | `/chats/grouped` | List chats grouped by date |
| `POST` | `/chats` | Create new chat |
| `GET` | `/chats/:id` | Get chat by ID |
| `PUT` | `/chats/:id` | Update chat |
| `DELETE` | `/chats/:id` | Delete chat |
| `POST` | `/chats/:id/messages` | Add message to chat |

### Sync

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/sync/push` | Push local changes |
| `GET` | `/sync/pull` | Pull remote changes |

### Models

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/models/local` | List local models |
| `GET` | `/models/local/families` | Get model families |
| `GET` | `/models/local/updates` | Check for updates |
| `GET` | `/models/remote` | List remote models |
| `GET` | `/models/remote/families` | Get remote families |
| `GET` | `/models/remote/:slug` | Get remote model details |
| `POST` | `/models/remote/:slug/details` | Fetch model details |
| `POST` | `/models/remote/:slug/sizes` | Fetch tag sizes |
| `POST` | `/models/remote/sync` | Sync from ollama.com |
| `GET` | `/models/remote/status` | Get sync status |

### Proxy Services

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/proxy/fetch` | Fetch URL content |
| `GET` | `/proxy/fetch-method` | Get fetch method info |
| `POST` | `/proxy/search` | Web search |
| `GET` | `/location` | IP geolocation |

### Tools

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/tools/execute` | Execute custom tool |

### Ollama Proxy

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/ollama/api/tags` | List models |
| `POST` | `/ollama/api/show` | Show model info |
| `POST` | `/ollama/api/pull` | Pull model |
| `POST` | `/ollama/api/create` | Create model |
| `DELETE` | `/ollama/api/delete` | Delete model |
| `POST` | `/ollama/api/copy` | Copy model |
| `POST` | `/ollama/api/chat` | Chat completion |
| `POST` | `/ollama/api/generate` | Text generation |
| `POST` | `/ollama/api/embed` | Embeddings |
| `GET` | `/ollama/api/version` | Ollama version |

---

## Chat Endpoints

### List Chats

```
GET /api/v1/chats
```

**Response:**
```json
{
  "chats": [
    {
      "id": "uuid",
      "title": "Chat Title",
      "model": "llama3.2:8b",
      "createdAt": "2024-01-15T10:00:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

### List Chats Grouped

```
GET /api/v1/chats/grouped
```

**Response:**
```json
{
  "today": [...],
  "yesterday": [...],
  "thisWeek": [...],
  "thisMonth": [...],
  "older": [...]
}
```

### Create Chat

```
POST /api/v1/chats
```

**Request:**
```json
{
  "title": "New Chat",
  "model": "llama3.2:8b",
  "systemPrompt": "You are a helpful assistant."
}
```

**Response:**
```json
{
  "id": "uuid",
  "title": "New Chat",
  "model": "llama3.2:8b",
  "createdAt": "2024-01-15T10:00:00Z"
}
```

### Get Chat

```
GET /api/v1/chats/:id
```

**Response:**
```json
{
  "id": "uuid",
  "title": "Chat Title",
  "model": "llama3.2:8b",
  "systemPrompt": "...",
  "messages": [
    {
      "id": "uuid",
      "role": "user",
      "content": "Hello",
      "createdAt": "2024-01-15T10:00:00Z"
    }
  ]
}
```

### Add Message

```
POST /api/v1/chats/:id/messages
```

**Request:**
```json
{
  "role": "user",
  "content": "Hello, how are you?"
}
```

---

## Model Endpoints

### List Local Models

```
GET /api/v1/models/local
```

**Query Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `search` | string | Filter by name |
| `family` | string | Filter by family |
| `sort` | string | Sort: `name_asc`, `name_desc`, `size_asc`, `size_desc`, `modified_asc`, `modified_desc` |
| `limit` | integer | Results per page (default: 20) |
| `offset` | integer | Pagination offset |

**Response:**
```json
{
  "models": [
    {
      "name": "llama3.2:8b",
      "model": "llama3.2:8b",
      "modifiedAt": "2024-01-15T10:00:00Z",
      "size": 4500000000,
      "digest": "sha256:...",
      "family": "llama",
      "parameterSize": "8B",
      "quantizationLevel": "Q4_0"
    }
  ],
  "total": 15,
  "limit": 20,
  "offset": 0
}
```

### Check Updates

```
GET /api/v1/models/local/updates
```

**Response:**
```json
{
  "updates": [
    {
      "name": "llama3.2:8b",
      "hasUpdate": true,
      "remoteUpdatedAt": "2024-01-20T00:00:00Z"
    }
  ],
  "totalLocal": 15,
  "updatesAvailable": 3
}
```

### List Remote Models

```
GET /api/v1/models/remote
```

**Query Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `search` | string | Search query |
| `type` | string | `official` or `community` |
| `family` | string | Filter by family |
| `capabilities` | string | Comma-separated: `vision,tools,code,thinking,embedding` |
| `sizeRanges` | string | Comma-separated: `small,medium,large,xlarge` |
| `sort` | string | `name_asc`, `name_desc`, `pulls_asc`, `pulls_desc`, `updated_desc` |
| `limit` | integer | Results per page |
| `offset` | integer | Pagination offset |

**Response:**
```json
{
  "models": [
    {
      "slug": "llama3.2",
      "name": "Llama 3.2",
      "description": "Meta's latest model",
      "modelType": "official",
      "pullCount": 1000000,
      "tags": ["8b", "1b", "latest"],
      "capabilities": ["completion", "tools"],
      "updatedAt": "2024-01-15T00:00:00Z"
    }
  ],
  "total": 500,
  "limit": 20,
  "offset": 0
}
```

---

## Proxy Endpoints

### Fetch URL

```
POST /api/v1/proxy/fetch
```

**Request:**
```json
{
  "url": "https://example.com/article",
  "maxLength": 50000,
  "timeout": 30
}
```

**Response:**
```json
{
  "url": "https://example.com/article",
  "title": "Article Title",
  "content": "Extracted text content...",
  "contentLength": 12345,
  "truncated": false,
  "fetchMethod": "curl"
}
```

### Web Search

```
POST /api/v1/proxy/search
```

**Request:**
```json
{
  "query": "rust programming language",
  "numResults": 5,
  "site": "",
  "freshness": "week",
  "region": "us-en"
}
```

**Response:**
```json
{
  "results": [
    {
      "title": "The Rust Programming Language",
      "snippet": "A language empowering everyone...",
      "url": "https://www.rust-lang.org/"
    }
  ],
  "query": "rust programming language"
}
```

### IP Geolocation

```
GET /api/v1/location
```

**Response:**
```json
{
  "ip": "203.0.113.1",
  "city": "London",
  "region": "England",
  "country": "United Kingdom",
  "countryCode": "GB",
  "latitude": 51.5074,
  "longitude": -0.1278,
  "timezone": "Europe/London"
}
```

---

## Tool Execution

### Execute Tool

```
POST /api/v1/tools/execute
```

**Request:**
```json
{
  "language": "python",
  "code": "import json, sys\nargs = json.loads(sys.stdin.read())\nprint(json.dumps({'result': args['x'] * 2}))",
  "args": {"x": 21},
  "timeout": 30
}
```

**Response:**
```json
{
  "success": true,
  "result": {"result": 42},
  "stdout": "{\"result\": 42}",
  "stderr": ""
}
```

**Error Response:**
```json
{
  "success": false,
  "error": "Execution timed out",
  "stdout": "",
  "stderr": "..."
}
```

---

## Ollama Proxy

All Ollama API endpoints are proxied through `/api/v1/ollama/*`. This enables CORS and allows the frontend to communicate with Ollama.

### Chat Completion

```
POST /api/v1/ollama/api/chat
```

**Request:**
```json
{
  "model": "llama3.2:8b",
  "messages": [
    {"role": "system", "content": "You are helpful."},
    {"role": "user", "content": "Hello!"}
  ],
  "stream": true,
  "tools": []
}
```

**Response (streaming NDJSON):**
```json
{"model":"llama3.2:8b","message":{"role":"assistant","content":"Hello"},"done":false}
{"model":"llama3.2:8b","message":{"role":"assistant","content":"!"},"done":false}
{"model":"llama3.2:8b","message":{"role":"assistant","content":""},"done":true,"done_reason":"stop"}
```

### Create Model

```
POST /api/v1/ollama/api/create
```

**Request:**
```json
{
  "model": "my-custom-model",
  "from": "llama3.2:8b",
  "system": "You are a helpful coding assistant."
}
```

**Response (streaming NDJSON):**
```json
{"status": "reading model metadata"}
{"status": "creating new layer sha256:abc123..."}
{"status": "writing manifest"}
{"status": "success"}
```

### Pull Model

```
POST /api/v1/ollama/api/pull
```

**Request:**
```json
{
  "name": "llama3.2:8b"
}
```

**Response (streaming NDJSON):**
```json
{"status": "pulling manifest"}
{"status": "downloading sha256:abc...", "completed": 1000000, "total": 5000000000}
{"status": "verifying sha256 digest"}
{"status": "success"}
```

### Delete Model

```
DELETE /api/v1/ollama/api/delete
```

**Request:**
```json
{
  "name": "my-custom-model"
}
```

**Response:**
```
200 OK (empty body)
```

### Show Model

```
POST /api/v1/ollama/api/show
```

**Request:**
```json
{
  "model": "llama3.2:8b"
}
```

**Response:**
```json
{
  "modelfile": "FROM llama3.2:8b\nSYSTEM ...",
  "parameters": "temperature 0.7",
  "template": "{{ .System }}...",
  "details": {
    "parent_model": "",
    "format": "gguf",
    "family": "llama",
    "parameter_size": "8B",
    "quantization_level": "Q4_0"
  },
  "capabilities": ["completion", "tools"]
}
```

---

## Error Responses

All endpoints return errors in this format:

```json
{
  "error": "Error message describing what went wrong"
}
```

Common HTTP status codes:

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request (invalid input) |
| 404 | Not found |
| 500 | Internal server error |
| 502 | Ollama unavailable |

---

## Environment Variables

### Backend

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8080` | Server port |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama API URL |
| `GIN_MODE` | `debug` | Gin mode (`debug`, `release`) |
| `GITHUB_REPO` | `VikingOwl91/vessel` | For version checking |

### Frontend

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_API_URL` | `http://localhost:11434` | Ollama endpoint |
| `BACKEND_URL` | `http://localhost:9090` | Backend API |
