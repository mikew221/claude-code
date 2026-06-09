# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **reverse-engineered / decompiled** version of Anthropic's official Claude Code CLI tool (v2.1.888). The goal is to restore core functionality while trimming secondary capabilities. Many modules are stubbed or feature-flagged off. The codebase originally had ~1341 tsc errors from decompilation (mostly `unknown`/`never`/`{}` types) — reduced to ~294 (~78% resolved). These do **not** block Bun runtime execution.

## Commands

```bash
# Install dependencies
bun install

# Dev mode (direct execution via Bun) — prints version "888" on success
bun run dev
# equivalent to: bun run src/entrypoints/cli.tsx

# Pipe mode
echo "say hello" | bun run src/entrypoints/cli.tsx -p

# Build (outputs dist/cli.js, ~25 MB, ~5326 modules)
bun run build
```

**No test runner is configured. No linter is configured** — Biome (`@biomejs/biome` 2.4.10) is installed as a dev dependency but no `bun run lint` script exists.

## Architecture

### Runtime & Build

- **Runtime**: Bun (not Node.js). All imports, builds, and execution use Bun APIs.
- **Build**: `bun build src/entrypoints/cli.tsx --outdir dist --target bun` — single-file bundle.
- **Module system**: ESM (`"type": "module"`), TSX with `react-jsx` transform.
- **TypeScript**: `strict: false`, `moduleResolution: bundler` (Bun-specific), `skipLibCheck: true`.
- **Path alias**: `src/*` → `./src/*` — imports like `import { ... } from 'src/utils/...'` are valid.
- **Monorepo**: Bun workspaces — internal packages live in `packages/` resolved via `workspace:*`.

### Entry & Bootstrap

1. **`src/entrypoints/cli.tsx`** — True entrypoint. Injects runtime polyfills at the top before any module loads:
   - `feature()` always returns `false` — all feature flags disabled.
   - `globalThis.MACRO` — simulates build-time macro injection: `VERSION`, `BUILD_TIME`, etc.
   - `BUILD_TARGET = "external"`, `BUILD_ENV = "production"`, `INTERFACE_TYPE = "stdio"`.
   - `process.env.NODE_OPTIONS = "--max-old-space-size=8192"` for CCR environments.
   - **Fast paths** checked before loading `main.tsx`: `--version`, `--dump-system-prompt`, `--claude-in-chrome-mcp`, `--computer-use-mcp`, `--daemon-worker=<kind>`, `remote-control`/`bridge` mode, `daemon` subcommand, background session flags.

2. **`src/main.tsx`** — Commander.js CLI definition. Parses args, initializes services (auth, analytics, policy), then launches the REPL or runs in pipe mode. Includes startup profiling (`profileCheckpoint()`) and parallel prefetching (MDM, Keychain, API, MCP).

3. **`src/entrypoints/init.ts`** — One-time initialization (telemetry, config, trust dialog).

### Core Loop

- **`src/query.ts`** — The main API query function. Builds system prompts, sends messages to Claude API, handles streaming responses, processes tool-use loops, manages auto-compaction, and tracks token attribution.
- **`src/QueryEngine.ts`** — Higher-level orchestrator wrapping `query()`. Manages conversation state, compaction, file history snapshots, attribution, and turn-level bookkeeping. Used by the REPL screen.
- **`src/screens/REPL.tsx`** — The interactive REPL screen (~5000 lines, React/Ink component). Handles user input, message display, tool permission prompts, and keyboard shortcuts.
- **`src/screens/ResumeConversation.tsx`** — Session recovery UI.
- **`src/screens/Doctor.tsx`** — Diagnostic/health-check screen.

### API Layer

- **`src/services/api/claude.ts`** — Core API client. Builds request params (system prompt, messages, tools, betas), calls the Anthropic SDK streaming endpoint, processes `BetaRawMessageStreamEvent` events.
- Supports multiple providers:
  | Provider | SDK | Auth |
  |----------|-----|------|
  | Anthropic Direct | `@anthropic-ai/sdk` | API Key + OAuth |
  | AWS Bedrock | `@anthropic-ai/bedrock-sdk` | Credential refresh + Bearer |
  | Google Vertex | `@anthropic-ai/vertex-sdk` | GCP credential refresh |
  | Azure Foundry | `@anthropic-ai/foundry-sdk` | API Key + Azure AD |
- Provider selection in `src/utils/model/providers.ts`.
- Beta flags and model-specific features via `getModelBetas()`.

### Tool System

- **`src/Tool.ts`** — Tool interface definition (`Tool` type) and utilities (`findToolByName`, `toolMatchesName`).
- **`src/tools.ts`** — Tool registry. Assembles the tool list; tools are conditionally registered by feature flag or env var.
- **`src/tools/<ToolName>/`** — Each tool in its own directory. Tools define: `name`, `description`, `inputSchema` (JSON Schema), `call()` (execution), and optionally a React component for rendering results.

**Tool availability tiers:**

| Tier | Tools |
|------|-------|
| Always available | `AgentTool`, `SkillTool`, `BashTool`, `FileEditTool`, `FileReadTool`, `FileWriteTool`, `GlobTool`, `GrepTool`, `NotebookEditTool`, `WebFetchTool`, `TaskStopTool`, `BriefTool` |
| `USER_TYPE === 'ant'` only | `REPLTool`, `SuggestBackgroundPRTool`, `ConfigTool` |
| `CLAUDE_CODE_VERIFY_PLAN=true` | `VerifyPlanExecutionTool` |
| Feature-gated (always false) | `SleepTool`, `MonitorTool`, `SendUserFileTool`, `PushNotificationTool`, `SubscribePRTool`, `CronCreate/Delete/ListTool`, `RemoteTriggerTool` |

**All 56 tool directories:**
```
AgentTool, AskUserQuestionTool, BashTool, BriefTool, ConfigTool, DiscoverSkillsTool,
EnterPlanModeTool, EnterWorktreeTool, ExitPlanModeTool, ExitWorktreeTool, FileEditTool,
FileReadTool, FileWriteTool, GlobTool, GrepTool, LSPTool, ListMcpResourcesTool, MCPTool,
McpAuthTool, MonitorTool, NotebookEditTool, OverflowTestTool, PowerShellTool, REPLTool,
ReadMcpResourceTool, RemoteTriggerTool, ReviewArtifactTool, ScheduleCronTool (3 variants),
SendMessageTool, SendUserFileTool, SkillTool, SleepTool, SyntheticOutputTool, TaskCreateTool,
TaskGetTool, TaskListTool, TaskOutputTool, TaskStopTool, TaskUpdateTool, TeamCreateTool,
TeamDeleteTool, TerminalCaptureTool, TestingPermissionTool, TodoWriteTool, ToolSearchTool,
TungstenTool, VerifyPlanExecutionTool, WebBrowserTool, WebFetchTool, WebSearchTool
```

### UI Layer (Ink)

- **`src/ink.ts`** — Ink render wrapper with ThemeProvider injection.
- **`src/ink/`** — Custom Ink framework (forked/internal): custom reconciler, hooks (`useInput`, `useTerminalSize`, `useSearchHighlight`), virtual list rendering.
- **`src/components/`** — 50+ React components rendered in terminal via Ink:
  - `App.tsx` — Root provider (AppState, Stats, FpsMetrics).
  - `messages/` / `MessageRow.tsx` — Conversation message rendering.
  - `PromptInput/` — User input handling.
  - `permissions/` — Tool permission approval UI.
  - `TrustDialog/`, `ManagedSettingsSecurityDialog/`, `AutoModeOptInDialog/` — Security dialogs.
  - `skills/`, `tasks/`, `agents/`, `teams/` — Feature-area components.
  - `mcp/`, `memory/`, `grove/`, `wizard/` — Advanced feature UIs.
  - `design-system/`, `ui/` — Base UI primitives.
- Components use React Compiler runtime (`react/compiler-runtime`) — decompiled output has `_c()` memoization calls throughout. This is normal.

### State Management

- **`src/state/store.ts`** — Generic `createStore<T>()` factory with `getState()` / `setState()` / `subscribe()`.
- **`src/state/AppState.tsx`** — Central app state type and context provider. Contains messages, tools, permissions, MCP connections, etc.
- **`src/bootstrap/state.ts`** — Module-level singletons for session-global state: session ID, CWD, project root, token counts, cost tracking, telemetry counters, hook registration, OpenTelemetry providers.

### Context & System Prompt

- **`src/context.ts`** — Builds system/user context for the API call (git status, date, CLAUDE.md contents, memory files).
- **`src/utils/claudemd.ts`** — Discovers and loads CLAUDE.md files from project hierarchy.

### Permissions System

Permission modes (`src/types/permissions.ts`):
- **External modes**: `acceptEdits`, `bypassPermissions`, `default`, `dontAsk`, `plan`
- **Internal modes**: `auto` (feature-gated via TRANSCRIPT_CLASSIFIER), `bubble`

Permission rules have a `source` (where the rule came from: `userSettings`, `projectSettings`, `localSettings`, `policySettings`, `flagSettings`, `cliArg`, `command`, `session`) and a `ruleBehavior` (`allow` / `deny` / `ask`).

### MCP Integration

MCP services in `src/services/mcp/` (20+ files):
- `client.ts` — Main MCP client, tool/command/resource prefetching.
- `config.ts` — Config parsing, policy filtering, deduplication.
- `auth.ts`, `xaaIdpLogin.ts` — OAuth/IDP authentication.
- `channelPermissions.ts`, `channelAllowlist.ts` — Enterprise permission management.
- `officialRegistry.ts` — Official MCP registry.
- `vscodeSdkMcp.ts`, `SdkControlTransport.ts`, `InProcessTransport.ts` — Transport layers.
- Supports stdio, SDK control, and in-process transports.

### Feature Flag System

All `feature('FLAG_NAME')` calls come from `bun:bundle` (a build-time API). In this decompiled version, `feature()` is polyfilled to always return `false` in `cli.tsx`. ~30 feature flags exist; all are disabled. Code behind feature flags is dead code in this build.

Known feature flags: `COORDINATOR_MODE`, `KAIROS`, `PROACTIVE`, `AGENT_TRIGGERS`, `AGENT_TRIGGERS_REMOTE`, `MONITOR_TOOL`, `TRANSCRIPT_CLASSIFIER`, `LSP_SERVER`, `REACTIVE_COMPACT`, and others.

### Stubbed/Deleted Modules

| Module | Status |
|--------|--------|
| `color-diff-napi` | ✅ Fully implemented (~997 lines TypeScript) |
| `audio-capture-napi` | ❌ Stub — returns false/empty |
| `image-processor-napi` | ❌ Stub — returns null |
| `modifiers-napi` | ❌ Stub — macOS modifier key detection |
| `url-handler-napi` | ❌ Stub — returns null |
| `@ant/claude-for-chrome-mcp` | ❌ Stub |
| `@ant/computer-use-mcp` | ❌ Stub — subpath exports: `sentinelApps`, `types` |
| `@ant/computer-use-input` | ❌ Stub — type declarations only |
| `@ant/computer-use-swift` | ❌ Stub — type declarations only |
| Analytics / GrowthBook / Sentry | Empty implementations |
| Magic Docs / Voice Mode / LSP Server | Removed |
| Plugins / Marketplace | Removed |
| MCP OAuth | Simplified |

### Helper Scripts (`scripts/`)

- `create-type-stubs.mjs` — Analyzes tsc errors, generates stub modules for missing exports.
- `fix-default-stubs.mjs` — Fixes default export patterns in stubs.
- `fix-missing-exports.mjs` — Supplements missing named/default exports in stubs.
- `remove-sourcemaps.mjs` — Post-build cleanup.

### Key Type Files

- **`src/types/global.d.ts`** — Declares `MACRO`, `BUILD_TARGET`, `BUILD_ENV` and internal Anthropic-only identifiers.
- **`src/types/internal-modules.d.ts`** — Type declarations for `bun:bundle`, `bun:ffi`, `@anthropic-ai/mcpb`.
- **`src/types/message.ts`** — Message type hierarchy (UserMessage, AssistantMessage, SystemMessage, etc.).
- **`src/types/permissions.ts`** — Permission mode and result types.

### Key Utility Modules (`src/utils/`)

100+ utilities organized by concern:
- **Auth**: `auth.ts`, `authFileDescriptor.ts`, `authPortable.ts`
- **Models**: `model/model.ts`, `model/modelStrings.ts`, `model/deprecation.ts`, `model/providers.ts`
- **Permissions**: `permissions/PermissionMode.ts`, `permissions/permissionSetup.ts`
- **Settings**: `settings/settings.ts`, `settings/settingsCache.ts`, `settings/validation.ts`
- **Sessions**: `sessionStorage.ts`, `sessionStart.ts`, `conversationRecovery.ts`
- **Context**: `context.ts`, `analyzeContext.ts`, `contextWindow.ts`
- **Git**: `git.ts`
- **Terminal/UI**: `renderOptions.ts`, `fpsTracker.ts`, `ansiTo*.ts` (PNG/SVG conversion)
- **Infrastructure**: `config.ts`, `crypto.ts`, `log.ts`, `json.ts`, `tempfile.ts`

## Working with This Codebase

- **Don't try to fix all tsc errors** — they're from decompilation and don't affect runtime.
- **`feature()` is always `false`** — any code behind a feature flag is dead code in this build.
- **React Compiler output** — Components have decompiled memoization boilerplate (`const $ = _c(N)`). This is normal; don't remove or restructure it.
- **`bun:bundle` import** — In `src/main.tsx` and other files, `import { feature } from 'bun:bundle'` works at build time. At dev-time, the polyfill in `cli.tsx` provides it.
- **`src/` path alias** — tsconfig maps `src/*` to `./src/*`. Imports like `import { ... } from 'src/utils/...'` are valid.
- **No Node.js APIs** — Use Bun equivalents. `Bun.file()`, `Bun.write()`, `Bun.spawn()` etc. instead of `fs`, `child_process`.
- **Settings are not at repo root** — Runtime config lives in `~/.claude/settings.json` and `~/.claude/settings.local.json`; no `.env` file at project root.
- **Version string** — `MACRO.VERSION = "2.1.888"` is injected in `cli.tsx`. A successful `bun run dev --version` prints `1.0.888` (package major + MACRO minor.patch).
