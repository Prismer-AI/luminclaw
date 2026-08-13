# CLAUDE.md — Lumin Agent Core

## Project Overview

`@prismer/agent-core` is a standalone agent runtime with three delivery surfaces:

- Node.js/TypeScript, the primary implementation and public npm package;
- a Rust workspace containing `lumin-core` and `lumin-server` with partial feature parity;
- a Node-free embedded TypeScript entry for JavaScriptCore, Hermes, and Electron hosts.

The package version is defined by `package.json` and `src/version.ts`. Use the dated [project status audit](docs/operations/PROJECT_STATUS.md) for current source size, test results, security findings, and known gaps instead of copying those values here.

## Documentation

Start at [docs/README.md](docs/README.md):

- [API reference](docs/reference/API.md)
- [single/dual-loop architecture](docs/architecture/DUAL_LOOP_ARCHITECTURE.md)
- [memory architecture](docs/architecture/MEMORY.md)
- [tool completion invariants](docs/architecture/TOOL_COMPLETION_INVARIANTS.md)
- [project status](docs/operations/PROJECT_STATUS.md)
- [test and verification status](docs/operations/TEST_COVERAGE.md)

Historical analyses, completed plans, measurements, and unused assets live under `docs/archive/` and are not current contracts.

## Branch Workflow

- `main` is the protected release branch. Only a reviewed pull request from `develop` may update it.
- `develop` is the protected integration and large-scale test branch. Feature work enters it through reviewed pull requests.
- `feature/<topic>` branches are created from an up-to-date `develop` and are used for implementation and small-scale validation.

Start work with:

```bash
git fetch origin
git switch develop
git pull --ff-only
git switch -c feature/<topic>
```

Before opening `feature/<topic> → develop`, run at least `npm run typecheck` and `npm test -- --reporter=dot`. Promotion from `develop → main` additionally requires the integration workflow, including the embedded build, package inspection, and Rust workspace tests. Use squash merges and never push directly to, force-push, or delete `develop` or `main`.

## Quick Start

Requirements: Node.js 20 or newer and npm.

```bash
npm ci
npm run typecheck
npm test
npm run build
```

Run the CLI after building:

```bash
node dist/cli.js agent --message "Hello"
node dist/cli.js serve --port 3001
node dist/cli.js health --url http://localhost:3001
```

Development mode:

```bash
npm run dev -- agent --message "Hello"
npm run dev -- serve --port 3001
```

Agent calls require an OpenAI-compatible provider configuration. Server startup itself may succeed without a key, but the health endpoint currently reports missing provider/plugin configuration as degraded; see the API reference.

## Source Layout

```text
src/
├── agent.ts                    core AsyncGenerator agent loop
├── index.ts                    Node runtime composition and public exports
├── embedded.ts                 Node-free embedded runtime factory
├── server.ts / cli.ts / ipc.ts HTTP, WebSocket, CLI, and IPC entrypoints
├── provider.ts                 OpenAI-compatible and fallback providers
├── tools.ts / tools/           registry, built-ins, plan mode, plugin loader
├── loop/                       single/dual loop adapters and task UI routing
├── task/                       task state, store, queue, and disk metadata
├── memory.ts                   cross-platform memory facade/interfaces
├── memory-file-backend.ts      Node-only Markdown file backend
├── world-model/                dual-loop world model and handoff builder
├── channels/                   Telegram and Prismer Cloud IM adapters
└── prompt.ts / workspace.ts    dynamic workspace prompt composition

rust/
├── Cargo.toml                  workspace definition
└── crates/
    ├── lumin-core/             Rust runtime library
    └── lumin-server/           Rust HTTP/WebSocket server

templates/
└── base/AGENTS.md              runtime workspace prompt template
```

The root `AGENTS.md` is a repository collaboration guide. It is intentionally different from `templates/base/AGENTS.md`, which is copied into user workspaces and becomes model prompt content.

## Runtime Modes

| Mode | Selection | Completion model |
|------|-----------|------------------|
| `single` | default | request waits for the final agent result |
| `dual` | `LUMIN_LOOP_MODE=dual` | request returns a task ID; clients poll task state/result |
| embedded | `@prismer/agent-core/embedded` | injected provider/tools/memory, single-loop only |

Do not assume TypeScript/Rust feature parity or that internal EventBus events are all forwarded over WebSocket. Consult the architecture and API documents before changing protocol behavior.

## Configuration

Configuration is validated in `src/config.ts`. Common environment variables:

| Variable | Purpose |
|----------|---------|
| `OPENAI_API_KEY` | provider credential |
| `OPENAI_API_BASE_URL` | OpenAI-compatible endpoint |
| `AGENT_DEFAULT_MODEL` | default model identifier |
| `MODEL_FALLBACK_CHAIN` | comma-separated fallback models |
| `WORKSPACE_DIR` | workspace root |
| `PRISMER_PLUGIN_PATH` | optional workspace plugin entry |
| `LUMIN_PORT` | server port |
| `LUMIN_LOOP_MODE` | `single` or `dual` |
| `MAX_CONTEXT_CHARS` | context character budget |
| `APPROVAL_TIMEOUT_MS` | sensitive-tool approval timeout |
| `PRISMER_ENABLED_MODULES` | comma-separated tool module filter |
| `LOG_LEVEL` / `DEBUG` | logging controls |

Some schema fields are not fully wired into runtime selection. Check `src/config.ts`, its consumers, and the project-status audit before documenting a setting as operational.

## Verification

Use checks proportional to the change:

```bash
npm run typecheck
npm test -- --reporter=dot
npm run build:embedded

cd rust
cargo test --workspace
```

Real-LLM and capability suites require explicit credentials/flags and may otherwise skip. The Rust suite also contains environment-sensitive network cases. Follow [TEST_COVERAGE.md](docs/operations/TEST_COVERAGE.md) for reproducible commands and interpretation; do not infer coverage percentages from test counts.

## Development Rules

- Preserve existing user changes and keep runtime edits separate from documentation-only work.
- Do not edit generated `dist/`, `node_modules/`, `rust/target/`, or workspace state.
- Treat synchronous bash cancellation, dual-loop persistence, WebSocket task delivery, and approval wiring as known boundaries, not completed guarantees.
- Keep Node-only imports out of `src/embedded.ts` and its transitive dependency graph.
- Update current docs when API, task state, memory behavior, runtime parity, or verification results change.
- Move completed designs and plans to `docs/archive/plans/`; do not use archived documents as current specifications.
