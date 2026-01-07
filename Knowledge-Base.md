# Knowledge Base

The Knowledge Base feature allows you to upload documents that the model can reference during conversations. This is often called RAG (Retrieval-Augmented Generation).

## Table of Contents

- [Overview](#overview)
- [How RAG Works](#how-rag-works)
- [Accessing the Knowledge Base](#accessing-the-knowledge-base)
- [Uploading Documents](#uploading-documents)
- [Embedding Models](#embedding-models)
- [Document Processing](#document-processing)
- [Using Documents in Chat](#using-documents-in-chat)
- [Project Knowledge Bases](#project-knowledge-bases)
- [Managing Documents](#managing-documents)
- [Statistics](#statistics)
- [Troubleshooting](#troubleshooting)

## Overview

The Knowledge Base lets you:

| Feature | Description |
|---------|-------------|
| **Upload documents** | Add text files, markdown, code, and more |
| **Semantic retrieval** | Find relevant content by meaning |
| **Context injection** | Automatically include relevant info in chats |
| **Project scoping** | Separate knowledge bases per project |

## How RAG Works

RAG enhances your conversations by retrieving relevant information from your documents:

```
┌──────────────────────────────────────────────────────────┐
│ 1. You ask a question                                    │
│    ↓                                                     │
│ 2. Your question is converted to an embedding            │
│    ↓                                                     │
│ 3. Similar document chunks are retrieved                 │
│    ↓                                                     │
│ 4. Relevant context is added to the prompt               │
│    ↓                                                     │
│ 5. Model responds with knowledge from your documents     │
└──────────────────────────────────────────────────────────┘
```

### Why Use RAG?

- **Current information** - Include docs the model wasn't trained on
- **Specific knowledge** - Add your project docs, APIs, guides
- **Accurate responses** - Ground answers in your actual documents
- **No fine-tuning** - Works with any model

## Accessing the Knowledge Base

Two ways to manage the knowledge base:

1. **Settings** → **Knowledge** tab
2. **Direct URL**: `/knowledge`

Both provide the same functionality.

## Uploading Documents

### Steps

1. Navigate to Settings → Knowledge (or `/knowledge`)
2. Select an **Embedding Model**
3. Upload files:
   - Drag and drop files onto the upload area
   - Or click **Browse** to select files

### Supported File Types

| Type | Extensions |
|------|------------|
| Text | `.txt` |
| Markdown | `.md` |
| JSON | `.json` |
| CSV | `.csv` |
| XML | `.xml` |
| HTML | `.html` |
| Code | `.js`, `.ts`, `.py`, `.go`, `.rs`, `.java`, etc. |

### File Size Considerations

- Larger files take longer to process
- Files are split into chunks (~1500 characters each)
- Each chunk generates one embedding

## Embedding Models

Embeddings convert text into numerical vectors that capture meaning.

### Available Models

| Model | Dimensions | Notes |
|-------|------------|-------|
| `embeddinggemma:latest` | 768 | Recommended, good quality |
| `nomic-embed-text` | 768 | Fast, general purpose |
| `mxbai-embed-large` | 1024 | Higher quality, larger |
| `all-minilm` | 384 | Smallest, fastest |
| `snowflake-arctic-embed` | 1024 | Large, high quality |

### Selecting a Model

1. The model dropdown shows available embedding models from Ollama
2. Select before uploading documents
3. All chunks in a document use the same model

### Pulling Embedding Models

If no embedding models are installed:

```bash
ollama pull nomic-embed-text
# or
ollama pull mxbai-embed-large
```

## Document Processing

### Processing Pipeline

1. **Upload** - File received, metadata stored
2. **Chunking** - Text split into ~1500 character segments
3. **Embedding** - Each chunk converted to a vector
4. **Storage** - Embeddings saved to IndexedDB

### Document Status

| Status | Description |
|--------|-------------|
| **Queued** | Waiting to be processed |
| **Generating embeddings...** | Processing in progress |
| **Ready** | Available for retrieval |
| **Failed** | Error during processing |

### Chunking Strategy

Documents are split intelligently:

- **Chunk size**: ~1500 characters
- **Overlap**: 200 characters between chunks
- **Purpose**: Overlap prevents losing context at boundaries

### Processing Time

Factors affecting speed:
- Document size
- Number of chunks
- Embedding model complexity
- Ollama performance

## Using Documents in Chat

Once documents are ready, they're automatically used during chat.

### Automatic Retrieval

When you send a message:
1. Your message is embedded
2. Top matching chunks are retrieved
3. Context is formatted and included
4. Model sees relevant document excerpts

### Context Format

The model receives context like:

```
Relevant context from knowledge base:

[From: api-docs.md]
The authentication endpoint accepts POST requests...

[From: architecture.md]
The system uses a microservices architecture...
```

### Retrieval Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Top K | 5 | Maximum chunks retrieved |
| Threshold | 0.5 | Minimum similarity score |

## Project Knowledge Bases

Documents can be scoped to specific projects.

### Global vs Project Documents

| Scope | Available In | Upload Location |
|-------|--------------|-----------------|
| **Global** | All conversations | Settings → Knowledge |
| **Project** | Project conversations only | Project → Files tab |

### Uploading to a Project

1. Open the project page
2. Go to the **Files** tab
3. Upload documents as usual

### Benefits of Project Scoping

- Keep irrelevant info out of other conversations
- Organize documents by topic
- Faster retrieval (smaller search space)

## Managing Documents

### Viewing Documents

The knowledge base page shows:
- Document name
- Chunk count
- Embedding status
- Upload date

### Deleting Documents

1. Click the **Delete** button on a document
2. Confirm deletion

Deletion removes:
- Document metadata
- All associated chunks
- Embeddings

### Stuck Documents

If documents are stuck in "processing":
1. Check that Ollama is running
2. Check that the embedding model is available
3. Wait for processing to complete
4. If still stuck, delete and re-upload

## Statistics

The knowledge base shows aggregate stats:

| Metric | Description |
|--------|-------------|
| **Documents** | Total number of uploaded files |
| **Chunks** | Total segments across all documents |
| **Tokens** | Estimated token count (for context planning) |

### Interpreting Stats

- More chunks = more potential matches
- Token count helps estimate context usage
- Large knowledge bases may slow retrieval

## Troubleshooting

### Documents Not Being Used

**Symptoms:** Model doesn't reference uploaded documents

**Solutions:**
1. Check document status is "Ready"
2. Verify embedding model is installed
3. Check your question relates to document content
4. Try more specific queries

### Embedding Generation Fails

**Symptoms:** Document stuck at "Failed" status

**Solutions:**
1. Ensure Ollama is running
2. Pull the embedding model: `ollama pull nomic-embed-text`
3. Check Ollama logs for errors
4. Try a different embedding model

### Slow Processing

**Symptoms:** Documents take a long time to process

**Solutions:**
1. Use a smaller embedding model (`all-minilm`)
2. Upload smaller documents
3. Process fewer documents at once
4. Check system resources

### Irrelevant Results

**Symptoms:** Retrieved chunks don't match queries

**Solutions:**
1. Use a higher quality embedding model
2. Ensure document content is relevant
3. Check chunk boundaries aren't breaking context
4. Consider re-uploading with different chunking

## Storage

All knowledge base data is stored locally.

### Data Structure

```typescript
interface StoredDocument {
  id: string;
  name: string;
  mimeType: string;
  size: number;
  chunkCount: number;
  embeddingModel: string;
  embeddingStatus: 'pending' | 'processing' | 'ready' | 'failed';
  projectId?: string;  // For project-scoped docs
  createdAt: number;
  updatedAt: number;
}

interface StoredChunk {
  id: string;
  documentId: string;
  content: string;
  embedding: number[];  // Vector (384-1024 dimensions)
  startIndex: number;
  endIndex: number;
  tokenCount: number;
}
```

### Privacy

- Documents never leave your device
- Embeddings generated locally via Ollama
- No cloud storage or external APIs
