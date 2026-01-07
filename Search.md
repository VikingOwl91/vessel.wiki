# Search

Vessel provides powerful search across all your conversations with three search modes: semantic, title, and message content.

## Table of Contents

- [Overview](#overview)
- [Accessing Search](#accessing-search)
- [Search Modes](#search-modes)
- [Semantic Search](#semantic-search)
- [Title Search](#title-search)
- [Message Search](#message-search)
- [Search Results](#search-results)
- [URL Integration](#url-integration)
- [How Indexing Works](#how-indexing-works)
- [Tips](#tips)

## Overview

| Mode | Searches | Best For |
|------|----------|----------|
| **Semantic** | Meaning and concepts | Finding related discussions |
| **Title** | Conversation titles | Known conversations |
| **Message** | All message content | Specific phrases or terms |

## Accessing Search

Navigate to search via:

1. **Search icon** in the top navigation bar
2. **Keyboard shortcut** (if configured)
3. **Direct URL**: `/search`

## Search Modes

The search page has three tabs, each representing a different search mode.

### Tab Overview

```
┌─────────────┬─────────────┬─────────────┐
│  Semantic   │   Titles    │  Messages   │
└─────────────┴─────────────┴─────────────┘
```

All three searches run concurrently—switching tabs shows cached results without re-querying.

## Semantic Search

Semantic search finds conversations by meaning, not just keywords.

### How It Works

1. Your query is converted to an embedding (vector representation)
2. Vessel compares against indexed conversation embeddings
3. Results are ranked by similarity score

### Example Queries

| Query | Finds |
|-------|-------|
| "deploying to production" | Discussions about deployment, releases, CI/CD |
| "fixing the login bug" | Conversations about authentication issues |
| "database optimization" | Chats about queries, indexes, performance |

### Similarity Scores

Results show a match percentage:
- **80%+** - Very relevant
- **50-80%** - Related
- **15-50%** - Loosely related
- **<15%** - Not shown (below threshold)

### When Semantic Search Excels

- Finding conceptually similar content
- Discovering related conversations you forgot about
- Searching with natural language phrases

## Title Search

Title search matches against conversation titles only.

### How It Works

- Direct keyword matching on titles
- Case-insensitive
- Partial matches supported

### Example

If your conversation is titled "React hooks optimization guide":

| Query | Matches? |
|-------|----------|
| "React" | Yes |
| "hooks" | Yes |
| "optimization" | Yes |
| "Vue" | No |

### When to Use Title Search

- You remember part of the title
- Looking for a specific conversation
- Faster than semantic search for exact matches

## Message Search

Message search finds content within all messages across conversations.

### How It Works

- Searches both user and assistant messages
- Returns individual matching messages
- Shows context snippet around the match

### Results Include

- Message role (user/assistant badge)
- Parent conversation title
- Content snippet with match highlighted
- Link to full conversation

### When to Use Message Search

- Looking for exact phrases
- Finding code snippets
- Searching for specific terms or names

## Search Results

### Result Card Structure

**Semantic/Title Results:**
```
┌─────────────────────────────────────┐
│ Conversation Title            85%   │
│ "...matching snippet from..."       │
│ Model: llama3.2 • 12 messages       │
└─────────────────────────────────────┘
```

**Message Results:**
```
┌─────────────────────────────────────┐
│ [Assistant] from: Conversation Name │
│ "...matching content..."            │
└─────────────────────────────────────┘
```

### Navigating Results

Click any result to jump directly to that conversation.

### Empty States

If no results are found:
- Check your spelling
- Try different keywords
- Use semantic search for conceptual queries

## URL Integration

Search state is preserved in the URL.

### URL Format

```
/search?query=your+search+terms
```

### Benefits

- **Bookmarkable** - Save specific searches
- **Shareable** - Share search links (if data synced)
- **Browser history** - Navigate back/forward through searches

### Behavior

- URL updates as you type (after 1 second)
- Opening a search URL auto-fills the query
- Preserves search across page refreshes

## How Indexing Works

For semantic search to work, conversations must be indexed.

### Automatic Indexing

Vessel automatically indexes conversations:

1. After each assistant response
2. Messages are chunked (1500 chars, 200 overlap)
3. Embeddings generated via Ollama
4. Stored for similarity search

### Index Coverage

- New conversations: Indexed automatically
- Older conversations: May need time to index
- Deleted conversations: Removed from index

### Embedding Model

Uses your configured embedding model:
- `embeddinggemma:latest` (recommended)
- `nomic-embed-text`
- `mxbai-embed-large`
- Others available in Ollama

### Checking Index Status

While embeddings are being computed, semantic search may:
- Show fewer results
- Fall back to title search
- Display a loading indicator

## Tips

### Effective Semantic Queries

**Do:**
- Use natural language: "how to set up authentication"
- Describe what you're looking for: "debugging memory leaks"
- Be specific: "React useState infinite loop"

**Don't:**
- Use single words: "bug"
- Use operators: "auth OR login"
- Expect exact phrase matching

### Combining Search Modes

1. Start with **semantic** for broad discovery
2. Use **title** if you know the conversation name
3. Use **message** for exact phrases or code

### Performance

- Searches are debounced (300ms delay)
- Results cached per tab
- Large histories may take longer

### Keyboard Navigation

- `Tab` - Switch between search modes
- `Enter` - Execute search
- `Escape` - Clear search input

## Configuration

Search behavior can be adjusted:

| Setting | Default | Location |
|---------|---------|----------|
| Embedding model | `embeddinggemma:latest` | Settings > Knowledge |
| Similarity threshold | 0.15 | Hardcoded |
| Max results | 50 | Hardcoded |
| Debounce delay | 300ms | Hardcoded |
