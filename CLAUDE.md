# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Layout

This repo contains two independent Node.js projects (ES Modules throughout):

| Path       | What it is                                                                  |
| ---------- | --------------------------------------------------------------------------- |
| `app/`     | **LLM Study LS** — Electron desktop learning app (React + Express + xterm)  |
| `ai-flow/` | **AI-Flow** — a multi-agent AI workflow orchestrator CLI (experimental)     |

The two projects do not share dependencies and are developed/built separately.
Most work happens in `app/`.

---

## Project 1: `app/` — LLM Study LS

A desktop learning application for teaching LLM (Large Language Model) concepts.
It pairs markdown tutorials with runnable practice code and an integrated terminal
for hands-on practice. UI copy and content are primarily in Chinese.

### Development Commands

All commands run from the `app/` directory:

```bash
cd app

# Install dependencies (postinstall rebuilds native modules, e.g. node-pty)
npm install

# Start the full dev environment (Express backend + Vite + Electron)
npm run start:dev

# Individual processes:
npm run dev            # Vite dev server only (default port 3488)
npm run server:dev     # Express backend only (nodemon, port 3001)
npm run electron:dev   # Vite + Electron together (waits on :3488, then launches Electron)

# Production build
npm run build          # Vite build -> app/dist
npm run electron:build # Vite build + electron-builder packaging -> app/release
```

> **Port note:** The Vite dev server defaults to **3488** (`WINDOW_SERVER_PORT`),
> not 5173. Electron loads `http://localhost:${WINDOW_SERVER_PORT}` in dev.

### Architecture — Three Layers

1. **Electron Main Process** (`app/electron/`)
   - `main.js` — window management, IPC handlers for the terminal; loads the Vite URL in dev and `dist/index.html` in prod
   - `pty-service.js` — PTY terminal service backed by `node-pty`
   - `preload.js` — context bridge exposing terminal IPC to the renderer

2. **Express Backend Server** (`app/server/`)
   - `index.js` — server entry (port 3001), CORS + JSON, mounts routers, graceful shutdown
   - `routes/content.js` — serves content structure, step details, and code file contents
   - `routes/llm.js` — proxies LLM API calls (DeepSeek via the OpenAI-compatible SDK), normal + streaming
   - `services/content-scanner.js` — scans/caches content from the `content/` directory

3. **React Frontend** (`app/src/`)
   - Built with Vite; Ant Design **v6** + Tailwind CSS (Tailwind classes use the `tw-` prefix to avoid clashing with Ant Design)
   - `App.jsx` — main layout: sidebar + content area + terminal
   - `components/Sidebar/` — week/step navigation
   - `components/Terminal/` — xterm.js terminal integration
   - `pages/StepDetail.jsx` — renders markdown via react-markdown (remark-gfm + rehype-highlight)
   - `services/api.js` — axios HTTP client; base URL `http://localhost:${VITE_SERVER_PORT || 3001}/api`

### Content System

Learning content lives in `app/content/`. There are currently **15 weeks**
(`week1`–`week15`), each enabled in `content.config.json`.

```
app/content/
├── content.config.json    # Root config: title + ordered list of enabled weeks
├── week1/
│   ├── week.json          # Week metadata + step definitions
│   ├── docs/              # Markdown tutorials (step1.md, step2.md, ...)
│   └── code/              # Practice code, organized per step (test4/, test5/, ...)
└── week2/ ... week15/     # Most weeks are docs-only (no code/ directory)
```

**`week.json` step shape** (see `app/content/week1/week.json`):

```json
{
  "id": "step1",
  "title": "...",
  "description": "...",
  "docFile": "step1.md",
  "codeFiles": ["test1.js"],   // OR "codeDir": "test4" for a directory of files
  "canManual": false,
  "tags": ["基础", "API"]
}
```

**`ContentScanner` behavior** (`services/content-scanner.js`):
- Results cached in-memory for **5 minutes**; bypass with `?refresh=true`.
- If `content.config.json` is missing, weeks are auto-detected (any `weekN/` dir).
- If a week's `week.json` is missing, steps are auto-derived from `docs/*.md`.
- A step's code resolves from `codeDir` (a folder of `.js` files) or explicit `codeFiles`.
- `getCodeContent` guards against path traversal — paths must stay inside `content/`.
- In a packaged build, content is read from `process.resourcesPath/content`
  (electron-builder copies `content/` there via `extraResources`).

### API Endpoints

Content (`/api/content`):
- `GET /api/content/structure` — full week/step tree (`?refresh=true` to bust cache)
- `GET /api/content/week/:weekId/step/:stepId` — step detail incl. doc + code file list
- `GET /api/content/code?path=<rel>` — single code file content (sandboxed to `content/`)

LLM (`/api/llm`):
- `POST /api/llm/chat` — `{ messages, model?, temperature?, max_tokens? }` → `{ content, usage, finishReason }`
- `POST /api/llm/chat/stream` — Server-Sent Events; emits `data: {content}` chunks then `data: [DONE]`

Health:
- `GET /api/health` — `{ status: "ok", timestamp }`

### Terminal IPC Channels

`terminal:create`, `terminal:write`, `terminal:resize`, `terminal:destroy`
(renderer → main), and `terminal:data` (main → renderer for PTY output).
The main process tracks a single `currentTerminalId`; all PTYs are destroyed on quit.

### Environment Variables

Create `app/.env` (there is no committed `.env.example` in `app/`):

```
SERVER_PORT=3001
WINDOW_SERVER_PORT=3488
DEEPSEEK_API_KEY=your-key
DEEPSEEK_BASEURL=https://api.deepseek.com
```

The frontend reads `VITE_SERVER_PORT` (falls back to 3001) when building the API base URL.

### Key Technical Details

- ES Modules throughout (`"type": "module"`).
- Path alias `@` maps to `app/src/`.
- The LLM proxy targets a DeepSeek/OpenAI-compatible endpoint; default model is `deepseek-chat`.
- Packaging config: `app/electron-builder.json` (mac dmg/zip, win nsis/zip, linux AppImage/deb).

---

## Project 2: `ai-flow/` — Multi-Agent Workflow Orchestrator

An experimental CLI (`ai-flow`) that chains multiple AI models through a
configurable, YAML-defined state machine to complete software tasks
(analyze → review → implement → review → style → apply → summarize).
See `ai-flow/README.md` for the full design and roadmap.

### Development Commands

```bash
cd ai-flow
npm install

./bin/cli.js --help                          # CLI help
./bin/cli.js agents                          # list configured agents + API-key status
./bin/cli.js check                           # validate API-key configuration
./bin/cli.js run "<requirement>" --dry-run   # preview the workflow without executing
./bin/cli.js run "<requirement>" --doc ./spec.md -v
```

### Structure

```
ai-flow/
├── bin/cli.js                 # Commander-based CLI entry (run / agents / check / init)
├── config/
│   ├── agents.yaml            # Agent definitions: provider, model, roles, system prompts
│   └── workflow.yaml          # Workflow state machine (stages + transitions)
└── src/
    ├── config/loader.js       # YAML config loader
    ├── core/
    │   ├── orchestrator.js    # Workflow execution engine (state machine)
    │   ├── agent-manager.js   # Instantiates agents/providers
    │   └── context.js         # Cross-stage data passing
    └── providers/
        ├── openai-compatible.js  # DeepSeek/GLM (OpenAI-compatible APIs)
        ├── anthropic.js          # Claude API
        └── cli.js                # Bridges CLI tools (e.g. Codex)
```

### Environment Variables

Copy `ai-flow/.env.example` → `ai-flow/.env`. The CLI loads both
`ai-flow/.env` and a `.env` in the current working directory:

```
ANTHROPIC_API_KEY=     # Claude (planning / summary)
DEEPSEEK_API_KEY=      # DeepSeek (code implementation)
GEMINI_API_KEY=        # Gemini (style optimization)
GLM_API_KEY=           # GLM (fallback)
```

### Extending

- **New agent:** add it to `config/agents.yaml`; register a provider in `src/core/agent-manager.js` if needed.
- **New provider:** add `src/providers/<name>.js` exposing an async `chat(messages, options)` method.
- **Custom workflow:** copy `config/workflow.yaml`, edit stages/transitions, pass via `--workflow`.

---

## Conventions

- Both projects use ES Modules and Node 18+.
- Code, comments, content, and commit messages are frequently in Chinese — match the
  surrounding style of the file you're editing.
- `ai-flow/` is early-stage/experimental; treat its README roadmap as the source of truth
  for what is implemented vs. planned.
