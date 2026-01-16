# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SillyTavern is a LLM frontend for power users. It's a Node.js + Express backend with a vanilla JavaScript frontend (jQuery-based, no framework).

**Version**: 1.15.0
**License**: AGPL-3.0
**Node Version**: >= 18 (also supports Deno, Bun, Electron)

## Common Commands

```bash
# Start the server
npm start                    # Standard start (port 8000)
npm run debug               # Debug mode with --inspect
npm run start:no-csrf       # Disable CSRF protection

# Linting
npm run lint                # Check all JS files
npm run lint:fix            # Auto-fix lint issues

# Testing (run from /tests directory)
cd tests && npm test        # Run all tests
cd tests && npm run test:unit   # Jest unit tests only
cd tests && npm run test:e2e    # Playwright E2E tests only

# Plugin management
npm run plugins:update      # Update all server plugins
npm run plugins:install <git-url>  # Install a plugin from git
```

## Architecture

### Backend (`/src/`)

- **Entry**: `server.js` → `src/server-main.js` → `src/server-startup.js`
- **API Endpoints**: `/src/endpoints/` (44 files) - RESTful API handlers
  - `characters.js`, `chats.js`, `groups.js` - Core data management
  - `backends/chat-completions.js` - Main AI API proxy (107KB, handles OpenAI/Claude/etc)
  - `backends/text-completions.js` - Text completion APIs
- **Middleware**: `/src/middleware/` - Auth, whitelist, CORS, logging
- **Plugin System**: `/src/plugin-loader.js` - Server plugins from `/plugins/`
  - Plugins export `info` object (id, name, description) and `init(router)` function
  - Routes registered under `/api/plugins/[plugin-id]`

### Frontend (`/public/`)

- **Entry**: `index.html` loads `scripts/script.js`
- **Core Modules** (`/public/scripts/`):
  - `script.js` - Main application
  - `chats.js` - Chat management
  - `characters.js` - Character loading/caching
  - `group-chats.js` - Group chat functionality
  - `openai.js` - OpenAI API integration
  - `extensions.js` - Client extension manager
  - `macros.js` - Macro processing engine

### Extension System (`/public/scripts/extensions/`)

17 built-in extensions (assets, attachments, caption, expressions, gallery, memory, quick-reply, regex, stable-diffusion, tts, translate, vectors, etc.)

Each extension has:
- `manifest.json` - Metadata and configuration
- `index.js` - Main extension code
- Optional CSS and assets

### Data Storage

- Default data directory: `./data/` (configurable in config.yaml via `dataRoot`)
- Default content templates: `/default/content/`
- Configuration: `/default/config.yaml` (copied to data dir on first run)

## Key Patterns

### Global Variables
- `globalThis.DATA_ROOT` - User data directory path
- `globalThis.COMMAND_LINE_ARGS` - CLI arguments

### Frontend Globals
- `SillyTavern` - Main application namespace
- `toastr` - Notification system
- `eventSource` / `event_types` - Event system for inter-module communication

### Code Style (from .eslintrc.cjs)
- Single quotes, semicolons required
- 4-space indentation
- Trailing commas in multiline
- Server code: Node.js ESM (`src/**/*.js`)
- Browser code: Browser ESM with jQuery (`public/**/*.js`)

## AI Backend Integration

The server proxies requests to multiple AI providers:
- OpenAI, Azure OpenAI, Anthropic Claude, Google Gemini
- NovelAI, KoboldAI, AI Horde, OpenRouter
- Local: Ollama, text-generation-webui

Main proxy logic in `/src/endpoints/backends/chat-completions.js`

## Configuration

Primary config: `config.yaml` (in data directory)

Key settings:
- `port`: Server port (default 8000)
- `whitelistMode`: IP whitelist enabled
- `enableUserAccounts`: Multi-user mode
- `enableServerPlugins`: Server-side plugins
- `extensions.enabled`: Client extensions
