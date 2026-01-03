# System Prompts

System prompts shape how models behave. Vessel provides a complete system for managing, organizing, and automatically selecting prompts.

## Table of Contents

- [Overview](#overview)
- [Prompt Library](#prompt-library)
- [Using Prompts in Chat](#using-prompts-in-chat)
- [Model-Specific Prompts](#model-specific-prompts)
- [Capability-Based Defaults](#capability-based-defaults)
- [Prompt Resolution](#prompt-resolution)
- [Best Practices](#best-practices)

## Overview

Vessel offers three layers of prompt management:

| Layer | Description |
|-------|-------------|
| **Prompt Library** | Save and organize reusable prompts |
| **Model Mappings** | Assign default prompts to specific models |
| **Capability Defaults** | Auto-select prompts based on model capabilities |

## Prompt Library

The prompt library stores all your system prompts.

### Creating a Prompt

1. Navigate to **Prompts** in the sidebar
2. Click **New Prompt**
3. Enter:
   - **Name** - Descriptive title (e.g., "Python Expert")
   - **Content** - The system prompt text
   - **Capability Tag** - Optional, for auto-selection (see below)
4. Click **Save**

### Managing Prompts

- **Edit** - Click any prompt to modify it
- **Delete** - Remove prompts you no longer need
- **Set Default** - Mark one prompt as the default for new chats
- **Duplicate** - Copy a prompt as a starting point

### Example Prompts

**General Assistant:**
```
You are a helpful, friendly AI assistant. Provide clear, accurate responses.
If you're unsure about something, say so. Keep responses concise unless
asked for detail.
```

**Code Expert:**
```
You are an expert software developer. When writing code:
- Use clear, descriptive variable names
- Add comments for complex logic
- Follow best practices for the language
- Explain your implementation choices
- Consider edge cases and error handling
```

**Creative Writer:**
```
You are a creative writing assistant. Help with:
- Story development and plot structure
- Character creation and dialogue
- Prose style and tone
- Editing and revision suggestions

Be encouraging and constructive in feedback.
```

## Using Prompts in Chat

### Selecting a Prompt

Above the chat input, you'll see the **System Prompt** selector:

1. Click the dropdown
2. Choose from your saved prompts
3. The prompt applies to new messages in this conversation

### Quick Actions

- **Clear** - Remove the current system prompt
- **View** - See the full prompt content
- **Edit** - Modify the prompt (opens editor)

### Per-Conversation Prompts

Each conversation remembers its system prompt. Switching models or prompts mid-conversation is supported—the new prompt applies to subsequent messages.

## Model-Specific Prompts

Assign default prompts to specific models so they auto-select when you switch models.

### Setting Up Model Mappings

1. Go to **Settings** > **Model Prompts**
2. Find the model you want to configure
3. Select a prompt from the dropdown
4. The mapping is saved automatically

### How It Works

When you select a model in the chat interface:

1. Vessel checks if that model has a mapped prompt
2. If yes, the prompt is auto-selected
3. You can still manually change it

### Example Setup

| Model | Prompt |
|-------|--------|
| `codellama:13b` | "Code Expert" |
| `llava:13b` | "Vision Assistant" |
| `mistral:7b` | "General Assistant" |
| `deepseek-coder:6.7b` | "Code Expert" |

## Capability-Based Defaults

Models have capabilities (vision, tools, code, thinking). You can assign prompts to capabilities for automatic selection.

### Capability Tags

| Tag | Models With This Capability |
|-----|----------------------------|
| `vision` | llava, bakllava, moondream, etc. |
| `tools` | Models supporting function calling |
| `code` | codellama, deepseek-coder, starcoder, etc. |
| `thinking` | Models with chain-of-thought reasoning |

### Assigning Capability Tags

1. Go to **Prompts**
2. Edit a prompt
3. Set the **Capability Tag** dropdown
4. Save

### How Capability Matching Works

When you select a model:

1. **Model mapping checked first** - If this model has a specific prompt, use it
2. **Capability matching second** - Check if the model has capabilities with tagged prompts
3. **Default prompt third** - Use your default prompt if set
4. **None** - No auto-selection

### Priority Order

```
1. Model-specific mapping (highest priority)
2. Capability-tagged prompt
3. User default prompt
4. No prompt (lowest priority)
```

### Example

You have:
- Prompt "Vision Helper" with capability tag `vision`
- Prompt "Code Expert" with capability tag `code`
- No model-specific mappings

When you select:
- `llava:13b` → "Vision Helper" auto-selects (vision capability)
- `codellama:13b` → "Code Expert" auto-selects (code capability)
- `mistral:7b` → No auto-selection (no matching capability)

## Prompt Resolution

Understanding how Vessel resolves which prompt to use:

```
┌─────────────────────────────────────────┐
│ User selects model in chat              │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Check: Model has specific mapping?      │
│   YES → Use mapped prompt               │
│   NO  → Continue                        │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Check: Model has known capabilities?    │
│   YES → Look for capability-tagged      │
│         prompts matching any capability │
│   NO  → Continue                        │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Check: User has default prompt?         │
│   YES → Use default prompt              │
│   NO  → No prompt auto-selected         │
└─────────────────────────────────────────┘
```

### Capability Priority

If a model has multiple capabilities with tagged prompts:

1. `vision` (highest - most specific)
2. `thinking`
3. `tools`
4. `code` (lowest)

## Best Practices

### Writing Effective Prompts

**Be Specific:**
```
❌ "Be helpful"
✅ "You are a Python expert. When writing code, always include type hints
    and docstrings. Prefer list comprehensions over loops when readable."
```

**Set Boundaries:**
```
✅ "Keep responses under 200 words unless the user asks for more detail."
✅ "If you don't know something, say so rather than guessing."
```

**Define Format:**
```
✅ "When explaining code, use this format:
    1. Brief overview
    2. Code block with comments
    3. Key points to remember"
```

### Organizing Your Library

- **Use clear names** - "Python Expert" not "Prompt 1"
- **Group by purpose** - Coding, writing, analysis, etc.
- **Version prompts** - "Code Expert v2" when iterating
- **Delete unused** - Keep the library manageable

### Model Mappings Strategy

- Map prompts to models you use frequently
- Use capability tags for families of models
- Keep a general default for unmapped models

### Testing Prompts

1. Create the prompt
2. Start a new chat
3. Test with various inputs
4. Refine based on responses
5. Compare against baseline (no prompt)

## Storage

Prompts are stored locally in IndexedDB:

```typescript
interface Prompt {
  id: string;
  name: string;
  content: string;
  isDefault: boolean;
  capabilityTag?: 'vision' | 'tools' | 'code' | 'thinking';
  createdAt: number;
  updatedAt: number;
}
```

Model mappings are stored separately:

```typescript
interface ModelPromptMapping {
  modelName: string;  // e.g., "llama3.2:8b"
  promptId: string;   // Reference to prompt
}
```

All data stays on your device—nothing is sent to external servers.
