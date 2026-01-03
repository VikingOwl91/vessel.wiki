# Custom Models

Create specialized Ollama models with embedded system prompts. Custom models behave as if the system prompt is built-in, simplifying workflows and enabling model sharing.

## Table of Contents

- [Overview](#overview)
- [Creating a Custom Model](#creating-a-custom-model)
- [Editing Custom Models](#editing-custom-models)
- [How It Works](#how-it-works)
- [Use Cases](#use-cases)
- [Managing Custom Models](#managing-custom-models)
- [Sharing Models](#sharing-models)

## Overview

Vessel allows you to create custom Ollama models that have system prompts embedded directly in them. This means:

- **No prompt selection needed** - The behavior is built into the model
- **Consistent behavior** - Same response style every time
- **Shareable** - Export and share your customized models
- **Fast switching** - Just select the model, no extra configuration

## Creating a Custom Model

### Step-by-Step

1. Navigate to **Models** in the sidebar
2. Click **Create Custom** in the header
3. Fill in the form:
   - **Base Model** - Select an installed model to build from
   - **Model Name** - Give your custom model a unique name
   - **System Prompt** - Write or select from prompt library
4. Click **Create Model**
5. Watch the progress as Ollama creates your model

### Form Fields

| Field | Description | Example |
|-------|-------------|---------|
| **Base Model** | The model to derive from | `llama3.2:8b` |
| **Model Name** | Unique name for your model | `my-coding-assistant` |
| **System Prompt** | The embedded prompt | "You are an expert..." |

### Naming Guidelines

- Use lowercase letters, numbers, and hyphens
- Keep names descriptive but concise
- Avoid special characters or spaces

Good names:
- `python-expert`
- `creative-writer-v2`
- `code-reviewer`

### Using the Prompt Library

Instead of writing a new prompt, you can select from your saved prompts:

1. Click **Use from library**
2. Select a prompt from the dropdown
3. Preview the prompt content
4. The selected prompt will be embedded

## Editing Custom Models

Custom models show a **Custom** badge and an **Edit** button in the models list.

### To Edit:

1. Go to **Models** > **Local Models** tab
2. Find your custom model (has "Custom" badge)
3. Click the **Edit** (pencil) icon
4. Modify the system prompt
5. Click **Update Model**

### Important Notes

- **Editing re-creates the model** - This is an Ollama limitation
- **Progress is shown** - Same as creation
- **Model name stays the same** - Only the prompt changes
- **Quick operation** - Usually takes seconds

## How It Works

### Under the Hood

When you create a custom model, Vessel:

1. Sends a request to Ollama's `/api/create` endpoint
2. Specifies the base model and system prompt
3. Ollama creates a new model manifest
4. The model appears in your model list

### The Modelfile

Ollama uses a `Modelfile` format internally:

```dockerfile
FROM llama3.2:8b
SYSTEM """
You are an expert Python developer who writes clean,
well-documented code with comprehensive error handling.
"""
```

Vessel handles this automatically—you just provide the base model and prompt.

### Storage

Custom models:
- Are stored by Ollama (not Vessel)
- Take minimal disk space (just a manifest pointing to base model)
- Inherit all capabilities from the base model

## Use Cases

### Specialized Assistants

Create models for specific tasks:

| Model Name | Base | Purpose |
|------------|------|---------|
| `sql-expert` | mistral:7b | Database queries and optimization |
| `react-dev` | codellama:13b | React/TypeScript development |
| `tech-writer` | llama3.2:8b | Documentation and tutorials |

### Persona Models

Embed personality and style:

```
You are Alex, a friendly and patient tutor who explains
concepts using analogies and real-world examples. You
celebrate progress and gently correct mistakes.
```

### Domain Experts

Configure for specific knowledge domains:

```
You are a financial analyst assistant. When analyzing data:
- Focus on key metrics and trends
- Highlight risks and opportunities
- Use standard financial terminology
- Provide actionable recommendations
```

### Language-Specific

Create models that respond in specific languages:

```
Antworte immer auf Deutsch. Verwende formelle Sprache
und erkläre technische Begriffe verständlich.
```

## Managing Custom Models

### Identifying Custom Models

Custom models are marked with:
- **Custom** badge in the model list
- **Edit** button (pencil icon) on hover

### Viewing the Embedded Prompt

1. Click the Edit button
2. The current system prompt is displayed
3. Cancel if you don't want to modify

### Deleting Custom Models

Same as any Ollama model:

1. Click the **Delete** button
2. Confirm deletion
3. The model is removed from Ollama

### Updating Base Model

To use a newer version of the base model:

1. Pull the updated base model (`ollama pull llama3.2:8b`)
2. Edit your custom model
3. Save (this re-creates it with the new base)

## Sharing Models

### Exporting

Currently, you need to use Ollama CLI:

```bash
# Show the Modelfile
ollama show my-coding-assistant --modelfile

# Save to file
ollama show my-coding-assistant --modelfile > my-coding-assistant.Modelfile
```

### Importing

On another machine:

```bash
# Create from Modelfile
ollama create my-coding-assistant -f my-coding-assistant.Modelfile
```

### Sharing Prompts Only

If you just want to share the prompt:

1. Open the prompt library
2. Copy the prompt content
3. Share as text

The recipient can create their own custom model using the prompt.

## Tips

### Start Simple

Begin with a focused, single-purpose prompt:

```
You are a code reviewer. Review code for:
- Bugs and logic errors
- Security vulnerabilities
- Performance issues
- Code style consistency
```

### Iterate

1. Create initial model
2. Test with real conversations
3. Edit to refine behavior
4. Repeat until satisfied

### Combine with Tools

Custom models work with all Vessel tools. Consider prompts that leverage tools:

```
You are a research assistant with access to web search.
When asked about current events or facts, use the web_search
tool to find accurate, up-to-date information.
```

### Version Your Models

Use version suffixes when iterating:

- `code-reviewer-v1`
- `code-reviewer-v2`
- `code-reviewer-v3`

This lets you compare versions and roll back if needed.

## Troubleshooting

### Creation Fails

- **Check base model exists** - Run `ollama list` to verify
- **Check Ollama is running** - Ensure the service is active
- **Check model name** - Avoid special characters

### Model Doesn't Appear

- **Refresh the model list** - Click the refresh button
- **Wait for completion** - Creation must finish completely
- **Check for errors** - Look at the progress messages

### Prompt Not Working as Expected

- **Test the prompt directly** - Use it as a regular system prompt first
- **Check for conflicts** - Embedded prompts override per-chat prompts
- **Simplify** - Complex prompts may confuse some models

## API Reference

### Create Model Endpoint

```
POST /api/v1/ollama/api/create
```

Request:
```json
{
  "model": "my-custom-model",
  "from": "llama3.2:8b",
  "system": "You are a helpful assistant..."
}
```

Response (streaming NDJSON):
```json
{"status": "reading model metadata"}
{"status": "creating new layer sha256:abc..."}
{"status": "writing manifest"}
{"status": "success"}
```
