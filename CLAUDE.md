# OpenWork - Life360 Fork

This is a customized fork of [langchain-ai/openwork](https://github.com/langchain-ai/openwork) with Life360 branding and expanded model support.

---

## Project Overview

**OpenWork** is an Electron-based desktop application that provides an AI agent interface with:
- Multi-provider model support (Anthropic, OpenAI, Google, OpenRouter)
- Thread-based conversation management
- Workspace file browsing and editing
- Human-in-the-loop (HITL) tool approval

### Custom Changes from Upstream

1. **Life360 | OPENWORK Co-branding** - Header badge displays Life360 branding
2. **Expanded OpenRouter Support** - Additional models from Claude 4.5, GPT-5.x, Gemini 3.x, Gemini 2.5 series
3. **Configurable OpenRouter Base URL** - Set custom base URL in API key dialog

---

## Git Remote Configuration

This repo maintains sync with the upstream langchain-ai/openwork repository.

### Current Remote Setup

```bash
# View remotes
git remote -v

# Expected output:
# origin    https://github.com/jrenaldi79/openwork.git (fetch/push)
# upstream  https://github.com/langchain-ai/openwork.git (fetch/push)
```

### Syncing with Upstream

To pull in changes from the original langchain-ai/openwork repo:

```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream main into your branch
git checkout main
git merge upstream/main

# Resolve any conflicts, then push
git push origin main
```

### Setting Up Remotes (First Time)

If remotes aren't configured:

```bash
# Add upstream (original repo)
git remote add upstream https://github.com/langchain-ai/openwork.git

# Verify
git remote -v
```

---

## Development

### Prerequisites

- Node.js 18+
- npm

### Commands

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Type checking
npm run typecheck

# Linting
npm run lint

# Build for production
npm run build
```

### Project Structure

```
src/
├── main/           # Electron main process
│   ├── agent/      # AI agent runtime (LangChain integration)
│   ├── ipc/        # IPC handlers (models, threads, workspace)
│   └── storage.ts  # API key and settings storage
├── preload/        # Electron preload scripts (IPC bridge)
└── renderer/       # React frontend
    ├── components/ # UI components
    └── lib/        # State management (Zustand)
```

---

## Key Files for Custom Features

### OpenRouter Support

| File | Purpose |
|------|---------|
| `src/main/ipc/models.ts` | Model definitions (lines 199-350) and IPC handlers |
| `src/main/agent/runtime.ts` | Model instantiation with OpenRouter API |
| `src/main/storage.ts` | API key and base URL storage |

### Life360 Branding

| File | Purpose |
|------|---------|
| `src/renderer/src/App.tsx` | Header badge component (lines 136-142) |
| `src/renderer/src/index.css` | Badge styling (`.app-badge-*` classes) |

### API Key Dialog

| File | Purpose |
|------|---------|
| `src/renderer/src/components/chat/ApiKeyDialog.tsx` | API key + base URL input |
| `src/preload/index.ts` | IPC bridge for base URL methods |

---

## Adding New OpenRouter Models

To add a new model, edit `src/main/ipc/models.ts`:

```typescript
{
  id: "openrouter/provider/model-name",      // Prefixed with openrouter/
  name: "OR Model Display Name",              // Short display name
  provider: "openrouter",
  model: "provider/model-name",               // Actual API model ID
  description: "Description via OpenRouter",
  available: true
}
```

The runtime automatically strips the `openrouter/` prefix when making API calls.

---

## Environment Variables

API keys are stored in `~/.openwork/.env`:

| Variable | Description |
|----------|-------------|
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `GOOGLE_API_KEY` | Google AI API key |
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `OPENROUTER_BASE_URL` | Custom OpenRouter base URL (optional) |

---

## Future Work

### MCP (Model Context Protocol) Support

Research completed - recommended approach is `@langchain/mcp-adapters` package:

```typescript
import { MultiServerMCPClient } from "@langchain/mcp-adapters"

const client = new MultiServerMCPClient({
  servers: {
    filesystem: {
      transport: "stdio",
      command: "npx",
      args: ["-y", "@anthropic-ai/mcp-filesystem"]
    }
  }
})

const tools = await client.getTools()
```

Implementation would require:
1. MCP server configuration UI
2. Tool integration with existing agent runtime
3. Persistent server configuration storage

---

## Testing

Follow TDD practices as defined in the parent CLAUDE.md:

1. Write failing tests first
2. Implement to make tests pass
3. Refactor while keeping tests green

```bash
# Run tests
npm test

# Run specific test file
npm test path/to/test.ts
```

---

## Troubleshooting

### "Missing credentials" Error with OpenRouter

Ensure:
1. API key is saved (check `~/.openwork/.env`)
2. Model is selected from OpenRouter provider
3. Base URL is correct (default: `https://openrouter.ai/api/v1`)

### Models Not Appearing

1. Check that the provider has a valid API key
2. Restart the app after adding/changing API keys
3. Check console for errors: View > Toggle Developer Tools

---

## Contributing

When making changes:
1. Follow existing code patterns
2. Update this CLAUDE.md if adding new features
3. Test with `npm run typecheck` before committing
4. Sync with upstream regularly to minimize merge conflicts
