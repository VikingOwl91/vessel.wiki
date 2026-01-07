# Projects

Projects help you organize related conversations, documents, and reference links into logical groups.

## Table of Contents

- [Overview](#overview)
- [Creating a Project](#creating-a-project)
- [Project Page](#project-page)
- [Conversations](#conversations)
- [Documents](#documents)
- [Reference Links](#reference-links)
- [Project Instructions](#project-instructions)
- [Searching Within a Project](#searching-within-a-project)
- [Managing Projects](#managing-projects)
- [Storage](#storage)

## Overview

Projects provide:

| Feature | Description |
|---------|-------------|
| **Conversation Grouping** | Keep related chats together |
| **Project Documents** | Upload files specific to a project |
| **Reference Links** | Store URLs and resources |
| **Custom Instructions** | Inject context into all project chats |
| **Semantic Search** | Search across project conversation history |

## Creating a Project

1. In the sidebar, click **Create Project**
2. Enter a **Name** (required)
3. Optionally set:
   - **Color** - Visual identifier (8 preset colors)
   - **Description** - What the project is about
   - **Instructions** - Custom context for all project chats
4. Click **Create**

The project appears in the sidebar as a collapsible folder.

### Project Colors

Available colors: emerald, blue, violet, amber, red, pink, cyan, lime.

Colors help visually distinguish projects in the sidebar.

## Project Page

Click a project in the sidebar to open its detail page.

### Layout

The project page has three main areas:

1. **Header** - Project name, settings button
2. **New Chat Input** - Start conversations within this project
3. **Tabs** - Switch between Chats, Files, and Links

### Tabs

| Tab | Contents |
|-----|----------|
| **Chats** | Project conversations with semantic search |
| **Files** | Uploaded documents for the project |
| **Links** | Reference URLs and resources |

## Conversations

### Starting a Chat in a Project

1. Open the project page
2. Type your message in the input at the top
3. Select a model
4. Press Enter

The conversation is automatically linked to the project.

### Moving Conversations

Conversations can be moved between projects:

1. Open a conversation
2. Access conversation settings
3. Change the project assignment

### Project Conversation List

The Chats tab shows:
- Conversation titles
- Model used
- Message count
- Last updated time

Click any conversation to open it.

## Documents

Upload documents to build a project-specific knowledge base.

### Uploading Files

1. Go to the **Files** tab
2. Select an **Embedding Model** (defaults to `embeddinggemma:latest`)
3. Either:
   - Drag and drop files onto the upload area
   - Click **Browse** to select files

### Supported File Types

- Text files (`.txt`)
- Markdown (`.md`)
- JSON (`.json`)
- CSV (`.csv`)
- XML (`.xml`)
- HTML (`.html`)
- Code files (`.js`, `.ts`, `.py`, `.go`, etc.)

### Document Status

After upload, documents show status:

| Status | Meaning |
|--------|---------|
| **Queued** | Waiting to be processed |
| **Generating embeddings...** | Processing in progress |
| **Ready** | Available for retrieval |
| **Failed** | Embedding generation failed |

### How Documents Are Used

Project documents are automatically included as context when chatting within the project:

1. Your message is converted to an embedding
2. Similar chunks are retrieved from project documents
3. Relevant context is prepended to the system prompt
4. The model receives the enriched context

## Reference Links

Store URLs and resources related to the project.

### Adding a Link

1. Go to the **Links** tab
2. Click **Add Link**
3. Enter:
   - **URL** - The web address
   - **Title** - Display name
   - **Description** - Optional notes
4. Click **Save**

### Managing Links

- Click a link to open it in a new tab
- Edit links to update details
- Delete links you no longer need

## Project Instructions

Instructions are custom text injected into all conversations within the project.

### Setting Instructions

1. Open project settings (gear icon)
2. Enter text in the **Instructions** field
3. Save

### How Instructions Work

When chatting in a project:
1. Your system prompt is loaded
2. Project instructions are appended
3. The combined prompt guides the model

### Example Instructions

```
This project is for developing a React e-commerce application.

Key information:
- Using Next.js 14 with App Router
- Tailwind CSS for styling
- Stripe for payments
- PostgreSQL database

When writing code, follow the existing patterns in the codebase.
```

## Searching Within a Project

The Chats tab includes semantic search across all project conversations.

### Using Search

1. Open the project page
2. Go to the **Chats** tab
3. Type your search query
4. Results appear with:
   - Conversation title
   - Matching snippet
   - Similarity percentage

### Search Behavior

- **Semantic search** - Finds conceptually similar content, not just keyword matches
- **300ms debounce** - Waits for you to finish typing
- **Threshold** - 15% similarity minimum
- **Fallback** - Title search while embeddings are being computed

### Example Searches

- "authentication flow" - Finds conversations about login, auth, sessions
- "database schema" - Finds discussions about tables, models, migrations
- "API endpoints" - Finds chats about routes, controllers, handlers

## Managing Projects

### Editing a Project

1. Open the project page
2. Click the **Settings** button (gear icon)
3. Update name, color, description, or instructions
4. Click **Save**

### Deleting a Project

1. Open project settings
2. Click **Delete Project**
3. Confirm deletion

**Warning:** Deleting a project:
- Removes the project
- Removes all project links
- Removes all project documents and embeddings
- **Does NOT delete conversations** (they become unassigned)

### Collapsing Projects

Click the arrow next to a project name in the sidebar to collapse/expand it. This state is persisted.

## Storage

Projects are stored locally in IndexedDB.

### Data Structure

```typescript
interface Project {
  id: string;
  name: string;
  description: string;
  instructions: string;
  color: string;
  isCollapsed: boolean;
  createdAt: number;
  updatedAt: number;
}

interface ProjectLink {
  id: string;
  projectId: string;
  url: string;
  title: string;
  description: string;
  createdAt: number;
}
```

### Related Tables

| Table | Relationship |
|-------|--------------|
| `projects` | Main project data |
| `projectLinks` | Reference links for projects |
| `conversations` | Link via `projectId` field |
| `documents` | Link via `projectId` field |

All project data stays on your device.
