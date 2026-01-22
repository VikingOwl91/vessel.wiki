# Development

This guide covers setting up Vessel for development, understanding the architecture, and contributing to the project.

## Prerequisites

- **Node.js** 20+
- **Go** 1.24+
- **Ollama** running locally
- **Git**

## Quick Start

### Clone the Repository

```bash
git clone https://github.com/VikingOwl91/vessel.git
cd vessel
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`

### Backend

```bash
cd backend
go mod tidy
go run cmd/server/main.go -port 9090
```

Backend runs at `http://localhost:9090`

## Project Structure

```
vessel/
├── frontend/                 # SvelteKit application
│   ├── src/
│   │   ├── lib/
│   │   │   ├── components/   # UI components
│   │   │   ├── stores/       # Svelte 5 state management
│   │   │   ├── services/     # Business logic services
│   │   │   ├── tools/        # Tool definitions & execution
│   │   │   ├── storage/      # IndexedDB (Dexie)
│   │   │   ├── ollama/       # Ollama API client
│   │   │   ├── api/          # Backend API clients
│   │   │   └── backend/      # Sync manager
│   │   └── routes/           # SvelteKit pages
│   ├── static/               # Static assets
│   └── Dockerfile
│
├── backend/                  # Go API server
│   ├── cmd/server/           # Entry point
│   └── internal/
│       ├── api/              # HTTP handlers
│       ├── database/         # SQLite operations
│       └── models/           # Data models
│
├── docker-compose.yml        # Production
└── docker-compose.dev.yml    # Development
```

## Architecture

### Frontend

The frontend is a **SvelteKit 5** application using:

- **Svelte 5 Runes** - Modern reactivity (`$state`, `$derived`, `$effect`)
- **TypeScript** - Full type safety
- **Tailwind CSS** - Utility-first styling
- **Dexie** - IndexedDB wrapper for local storage
- **Shiki** - Syntax highlighting
- **Marked** - Markdown parsing

### State Management

State is managed through store classes using Svelte 5 runes:

```typescript
// Example store pattern
class ExampleState {
  items = $state<Item[]>([]);
  loading = $state(false);

  selectedItem = $derived(
    this.items.find(i => i.selected)
  );

  async load() {
    this.loading = true;
    this.items = await fetchItems();
    this.loading = false;
  }
}

export const exampleState = new ExampleState();
```

**Key Stores:**

| Store | Purpose |
|-------|---------|
| `modelsState` | Model list, selection, capabilities |
| `promptsState` | Prompt library management |
| `toolsState` | Custom tools and enabled states |
| `chatState` | Active chat and messages |
| `modelCreationState` | Model create/edit operations |
| `modelPromptMappingsState` | Model-to-prompt assignments |

### Services

Services encapsulate business logic:

| Service | Purpose |
|---------|---------|
| `modelInfoService` | Fetch and cache model details |
| `promptResolution` | Resolve effective prompt for a model |
| `ollamaClient` | Typed Ollama API client |

### Backend

The backend is a **Go** application using:

- **Gin** - HTTP framework
- **SQLite** - Embedded database
- **Ollama Go Client** - Official Ollama SDK

### API Handlers

Handlers are organized by domain:

```
internal/api/
├── routes.go           # Route definitions
├── chats.go            # Chat CRUD
├── ollama_client.go    # Ollama proxy handlers
├── models.go           # Model registry
├── fetcher.go          # URL fetching
├── search.go           # Web search
├── tools.go            # Tool execution
└── sync.go             # Client sync
```

## Development Workflow

### Running in Development Mode

Use Docker Compose with hot reloading:

```bash
docker compose -f docker-compose.dev.yml up
```

Or run frontend and backend separately for faster iteration:

**Terminal 1 (Frontend):**
```bash
cd frontend && npm run dev
```

**Terminal 2 (Backend):**
```bash
cd backend && go run cmd/server/main.go -port 9090
```

### Type Checking

```bash
cd frontend
npm run check
```

### Linting

```bash
cd frontend
npm run lint
```

### Testing

```bash
cd frontend
npm run test           # Run tests
npm run test:watch     # Watch mode
npm run test:coverage  # With coverage
```

### Building

```bash
# Frontend
cd frontend
npm run build

# Backend
cd backend
go build -o vessel ./cmd/server
```

## Code Style

### TypeScript/Svelte

- Use TypeScript for all new code
- Prefer `const` over `let`
- Use explicit types for function parameters and returns
- Keep components focused and composable

### Go

- Follow standard Go conventions
- Use meaningful variable names
- Handle errors explicitly
- Add comments for exported functions

### CSS

- Use Tailwind utility classes
- Keep custom CSS minimal
- Use CSS variables for theming

## Adding Features

### New Tool

1. Define the tool in `frontend/src/lib/tools/builtin.ts`
2. Add the handler function
3. Register in the tools list
4. Update documentation

### New API Endpoint

1. Add handler in `backend/internal/api/`
2. Register route in `routes.go`
3. Update API types in frontend
4. Add client function if needed

### New Store

1. Create store file in `frontend/src/lib/stores/`
2. Use Svelte 5 runes pattern
3. Export singleton instance
4. Import in components as needed

### New Component

1. Create in appropriate `components/` subdirectory
2. Use TypeScript with proper props interface
3. Keep styling with Tailwind
4. Export from index if shared

## Database

### Frontend (IndexedDB)

Uses Dexie.js with schema defined in `frontend/src/lib/storage/db.ts`:

```typescript
class VesselDB extends Dexie {
  chats!: Table<Chat>;
  messages!: Table<Message>;
  prompts!: Table<Prompt>;
  // ...
}
```

### Backend (SQLite)

Migrations in `backend/internal/database/migrations.go`:

```go
var migrations = []Migration{
  {Version: 1, SQL: `CREATE TABLE chats (...)`},
  {Version: 2, SQL: `ALTER TABLE chats ADD COLUMN ...`},
}
```

## Environment Setup

### VS Code Extensions

Recommended extensions:
- Svelte for VS Code
- Go
- Tailwind CSS IntelliSense
- ESLint
- Prettier

### Settings

`.vscode/settings.json`:
```json
{
  "editor.formatOnSave": true,
  "svelte.enable-ts-plugin": true,
  "go.formatTool": "gofmt"
}
```

## Branching Strategy

```
main          (protected - releases only)
  └── dev     (default development branch)
       └── feature/your-feature
       └── fix/bug-description
```

**Branch Rules:**
- `main` - Production releases only. Protected, requires PR from `dev`
- `dev` - Active development. All feature branches merge here first
- `feature/*` - New features, branch from `dev`
- `fix/*` - Bug fixes, branch from `dev`

## Contributing

1. **Clone** and switch to dev:
   ```bash
   git clone https://github.com/VikingOwl91/vessel.git
   cd vessel
   git checkout dev
   ```

2. **Create a feature branch** from `dev`:
   ```bash
   git checkout -b feature/my-feature
   ```

3. **Make changes** with clear, focused commits

4. **Test** your changes

5. **Push** and create a PR targeting `dev`:
   ```bash
   git push -u origin feature/my-feature
   # Then create PR to dev branch
   ```

### Commit Messages

Follow conventional commits:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance

### PR Guidelines

- Keep PRs focused and small
- Target the `dev` branch (not `main`)
- Include description of changes
- Reference any related issues
- Ensure tests pass
- Update documentation if needed

### Release Workflow

Releases are created by merging `dev` into `main`:
1. Create PR from `dev` to `main`
2. Review and merge
3. Tag the release on `main`: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`
4. Push tags: `git push origin vX.Y.Z`

## Debugging

### Frontend

- Browser DevTools for component inspection
- Console for state logging
- Network tab for API calls
- Svelte DevTools extension

### Backend

```go
import "log"

log.Printf("Debug: %+v", variable)
```

Or use delve debugger:
```bash
dlv debug ./cmd/server -- -port 9090
```

## Building for Production

### Docker

```bash
docker compose build
docker compose up -d
```

### Manual Build

```bash
# Frontend
cd frontend
npm run build
# Output in build/

# Backend
cd backend
CGO_ENABLED=1 go build -o vessel ./cmd/server
```

## Resources

- [SvelteKit Documentation](https://kit.svelte.dev/docs)
- [Svelte 5 Runes](https://svelte-5-preview.vercel.app/docs/runes)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Gin Framework](https://gin-gonic.com/docs/)
- [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md)
