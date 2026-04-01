<p align="center">
  <img src="https://img.shields.io/badge/LEAKED-2026--03--31-FF0000?style=for-the-badge&labelColor=1a1a2e" alt="Leak Date"/>
  <img src="https://img.shields.io/badge/TypeScript-Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Runtime-Bun-F9F1E1?style=for-the-badge&logo=bun&logoColor=000" alt="Bun"/>
  <img src="https://img.shields.io/badge/LOC-512%2C000%2B-blueviolet?style=for-the-badge" alt="Lines of Code"/>
  <img src="https://img.shields.io/badge/Files-~1%2C900-orange?style=for-the-badge" alt="File Count"/>
  <img src="https://img.shields.io/badge/Purpose-Research%20Only-green?style=for-the-badge" alt="Purpose"/>
</p>

<h1 align="center">Claude Code — Leaked Source<br/><sub>Forensic Architectural Analysis</sub></h1>

<p align="center">
  <i>A comprehensive reverse-engineering analysis of Anthropic's agentic CLI tool, documented for educational and research purposes.</i>
</p>

---

## ⚡ Incident Summary

On **March 31, 2026**, the complete source code of Anthropic's **Claude Code CLI** was leaked via a source map file (`.map`) left exposed in the npm registry.

**Discoverer:** [Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice)

> *"Claude code source code has been leaked via a map file in their npm registry!"*
> — [@Fried_rice, March 31, 2026](https://x.com/Fried_rice/status/2038894956459290963)

**Attack Vector:** The published npm package's `dist/` contained a `.map` reference pointing to the full, unobfuscated TypeScript source hosted on Anthropic's R2 storage bucket. Standard browser devtools or `curl` was sufficient for retrieval.

**Impact Classification:** Complete source exposure — business logic, security architecture, API schemas, telemetry flows, internal feature flags, and credential handling logic.

---

## 📋 Table of Contents

- [Incident Summary](#-incident-summary)
- [What Is Claude Code?](#-what-is-claude-code)
- [Repository Contents](#-repository-contents)
- [Technology Stack](#-technology-stack)
- [High-Level Architecture](#-high-level-architecture)
- [Core Engine Deep Dive](#-core-engine-deep-dive)
- [Tool System Architecture](#-tool-system-architecture)
- [Command System](#-command-system)
- [Permission & Security Model](#-permission--security-model)
- [Bridge System (IDE Integration)](#-bridge-system-ide-integration)
- [Multi-Agent Orchestration](#-multi-agent-orchestration)
- [Plugin & Skill Architecture](#-plugin--skill-architecture)
- [State Management](#-state-management)
- [Memory System](#-memory-system)
- [Service Layer](#-service-layer)
- [Feature Flag Architecture](#-feature-flag-architecture)
- [Performance Engineering](#-performance-engineering)
- [Security Audit Findings](#-security-audit-findings)
- [Key File Reference](#-key-file-reference)
- [Design Pattern Catalog](#-design-pattern-catalog)
- [Disclaimer](#-disclaimer)

---

## 🔍 What Is Claude Code?

Claude Code is Anthropic's flagship **agentic CLI tool** — a terminal-native AI assistant that can:

- Read, write, and edit files across entire codebases
- Execute shell commands and interpret output
- Search code with ripgrep, glob matching, and LSP integration
- Manage git workflows (commits, PRs, reviews, diffs)
- Orchestrate multi-agent swarms for parallel task execution
- Connect to IDE extensions (VS Code, JetBrains) via a bidirectional bridge
- Install and run plugins and custom skills
- Operate in remote/headless modes for CI/CD integration
- Voice input and speech-to-text control
- Persistent memory across sessions

It is implemented as a **React-powered terminal UI** using [Ink](https://github.com/vadimdemedes/ink), orchestrated by a turn-based query engine, and bundled with [Bun](https://bun.sh).

---

## 📦 Repository Contents

This repository archives the **leaked `src/` directory** — the complete application source.

| Metric | Value |
|---|---|
| **Leaked On** | 2026-03-31 |
| **Language** | TypeScript (strict mode) |
| **Runtime** | Bun |
| **Terminal UI** | React + Ink |
| **Total Files** | ~1,900 |
| **Lines of Code** | 512,000+ |
| **Directories** | 35 top-level in `src/` |

---

## 🛠 Technology Stack

| Layer | Technology | Role |
|---|---|---|
| **Runtime** | [Bun](https://bun.sh) | JavaScript/TypeScript runtime, bundler, and package manager |
| **Language** | TypeScript (strict) | Primary language with advanced type narrowing |
| **Terminal UI** | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) | Declarative CLI rendering with component model |
| **CLI Parsing** | [Commander.js](https://github.com/tj/commander.js) (extra-typings) | Argument parsing, subcommands, and flags |
| **Schema Validation** | [Zod v4](https://zod.dev) | Runtime input validation for tools, configs, and API payloads |
| **Code Search** | [ripgrep](https://github.com/BurntSushi/ripgrep) | Blazing-fast regex search via `GrepTool` |
| **Protocol: MCP** | [MCP SDK](https://modelcontextprotocol.io) | Model Context Protocol for external tool servers |
| **Protocol: LSP** | Language Server Protocol | IDE-grade code intelligence |
| **API** | [Anthropic SDK](https://docs.anthropic.com) | Claude model API (streaming, prefill, tool_use) |
| **Telemetry** | OpenTelemetry + gRPC | Distributed tracing and metrics export |
| **Feature Flags** | GrowthBook | A/B testing, gradual rollouts, and remotely-toggled features |
| **Auth** | OAuth 2.0, JWT, macOS Keychain | Multi-strategy authentication with platform-native credential storage |
| **State** | Custom reactive store | Pub/sub state management with immutable snapshots |

---

## 🏗 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        ENTRYPOINT (main.tsx)                         │
│  Commander.js CLI Parser → React/Ink Renderer → Setup & Bootstrap   │
└────────────────┬─────────────────────────────────────────────────────┘
                 │
    ┌────────────▼────────────┐
    │    REPL / Print Mode    │
    │  (interactiveHelpers)   │
    └────────────┬────────────┘
                 │
    ┌────────────▼────────────┐      ┌───────────────────────┐
    │     QueryEngine.ts      │◄────►│   Anthropic API SDK   │
    │  (Turn loop, streaming, │      │  (Streaming, Prefill) │
    │   tool-call dispatch)   │      └───────────────────────┘
    └─────┬──────────┬────────┘
          │          │
    ┌─────▼──┐  ┌────▼──────┐       ┌───────────────────────┐
    │ TOOLS  │  │ COMMANDS  │       │    SERVICE LAYER      │
    │ (~40)  │  │  (~50)    │       │  API, MCP, LSP, OAuth │
    └────┬───┘  └────┬──────┘       │  Analytics, Plugins   │
         │           │              └────────┬──────────────┘
    ┌────▼───────────▼────┐                  │
    │  Permission System  │◄─────────────────┘
    │  (Multi-handler)    │
    └─────────────────────┘
         │
    ┌────▼──────────────────────────────────────────────┐
    │              INTEGRATION LAYER                     │
    │  Bridge (IDE) │ Coordinator │ Remote │ Server      │
    └───────────────────────────────────────────────────┘
```

---

## ⚙ Core Engine Deep Dive

### `QueryEngine.ts` (46,630 bytes)

The **QueryEngine** is the heart of Claude Code — a turn-based orchestrator managing the full lifecycle of user→model→tool interactions.

#### Lifecycle

```
User Input → Context Assembly → API Call (Streaming) → Response Parsing
     ↑                                                        │
     │                                                        ▼
     │                                              Tool Call Detected?
     │                                              │ YES        │ NO
     │                                              ▼            ▼
     │                                         Permission    Stream Text
     │                                         Check         to Terminal
     │                                              │
     │                                              ▼
     │                                         Execute Tool
     │                                              │
     │                                              ▼
     └───────────────────────────────── Append Result & Loop
```

#### Key Responsibilities

| Responsibility | Description |
|---|---|
| **Streaming** | Real-time SSE parsing of model responses with delta-based rendering |
| **Tool Loop** | Iteratively dispatches tool calls until the model produces a final text response |
| **Thinking Mode** | Extended thinking / chain-of-thought budget management |
| **Retry Logic** | Exponential backoff with jitter for rate limits and transient failures |
| **Token Counting** | Per-turn input/output/cache token tracking, forwarded to `cost-tracker.ts` |
| **Context Injection** | System prompt sections, memory files, and user context prepended per turn |
| **Speculation** | Speculative execution of expected user intents for latency reduction |
| **Abort Handling** | Cooperative cancellation via `AbortController` propagated to all tool calls |

### `query.ts` (68,683 bytes)

The **query pipeline** — handles the high-level orchestration of sending a query to the model, including:

- Context window management (compaction when approaching limits)
- Conversation history preparation and truncation
- System prompt assembly from multiple sources (CLAUDE.md, skills, memory)
- Pre-sampling and post-sampling hook execution
- Cost tracking integration

---

## 🔧 Tool System Architecture

### `Tool.ts` — The Foundation (29,516 bytes)

Every tool implements a common interface:

```typescript
interface Tool {
  name: string                              // Unique identifier (e.g., "BashTool")
  description: string                       // Model-facing description
  inputSchema: ZodSchema                    // Zod v4 runtime validation
  userFacingName: (input) => string         // Display name for UI
  isReadOnly: () => boolean                 // Side-effect classification
  needsPermission: (input, ctx) => boolean  // Dynamic permission gating
  validateInput: (input) => ValidationResult
  execute: (input, ctx) => Promise<ToolResult>
  inputsEquivalent?: (a, b) => boolean     // Diff detection for re-approval
}
```

**Permission Modes** defined per tool:
- `Default` — Always ask user
- `AllowAlways` — Pre-approved (read-only tools)
- `NeedsPermission` — Contextual (depends on input, path, command)
- `Coordinator` — Delegated to swarm leader

### `tools.ts` — Registry (17,294 bytes)

The **centralized tool registry** using conditional imports and feature flags for tree-shaking:

```typescript
export function getAllBaseTools(): Tool[] {
  const tools = [
    FileReadTool,
    FileWriteTool,
    FileEditTool,
    GlobTool,
    GrepTool,
    BashTool,           // Gated: !POWERSHELL_DEFAULT
    PowerShellTool,     // Gated: POWERSHELL_DEFAULT (Windows)
    AgentTool,          // Gated: AGENT_SWARMS
    WebFetchTool,
    WebSearchTool,
    NotebookEditTool,
    MCPTool,
    LSPTool,
    SkillTool,
    // ... 25+ more tools, many behind feature flags
  ]
}
```

### Complete Tool Inventory (40+ Tools)

| Tool | Category | Side Effects | Description |
|---|---|---|---|
| **`BashTool`** | Execution | ✅ Write | Shell command execution with timeout, sandbox, and output capture |
| **`PowerShellTool`** | Execution | ✅ Write | Windows-specific shell (gated behind `POWERSHELL_DEFAULT`) |
| **`FileReadTool`** | Filesystem | ❌ Read | Read files, images, PDFs, and Jupyter notebooks |
| **`FileWriteTool`** | Filesystem | ✅ Write | Create / overwrite files |
| **`FileEditTool`** | Filesystem | ✅ Write | Partial file modification via string replacement |
| **`GlobTool`** | Search | ❌ Read | File pattern matching (glob syntax) |
| **`GrepTool`** | Search | ❌ Read | ripgrep-powered content search |
| **`WebFetchTool`** | Network | ❌ Read | Fetch and parse URL content |
| **`WebSearchTool`** | Network | ❌ Read | Web search queries |
| **`AgentTool`** | Orchestration | ✅ Write | Spawn sub-agent with isolated context |
| **`SkillTool`** | Orchestration | ✅ Write | Execute registered skill workflows |
| **`MCPTool`** | Protocol | Varies | Invoke tools from MCP servers |
| **`LSPTool`** | Protocol | ❌ Read | Language Server Protocol queries |
| **`NotebookEditTool`** | Filesystem | ✅ Write | Jupyter `.ipynb` cell editing |
| **`TaskCreateTool`** | Tasks | ✅ Write | Create background agent tasks |
| **`TaskUpdateTool`** | Tasks | ✅ Write | Update running task state |
| **`TaskGetTool`** | Tasks | ❌ Read | Query task status |
| **`TaskListTool`** | Tasks | ❌ Read | List all tasks |
| **`TaskStopTool`** | Tasks | ✅ Write | Terminate running tasks |
| **`TaskOutputTool`** | Tasks | ❌ Read | Retrieve task output |
| **`SendMessageTool`** | Communication | ✅ Write | Inter-agent messaging |
| **`TeamCreateTool`** | Swarm | ✅ Write | Create team of parallel agents |
| **`TeamDeleteTool`** | Swarm | ✅ Write | Disband team |
| **`EnterPlanModeTool`** | Mode | ❌ Read | Switch to plan-only mode |
| **`ExitPlanModeTool`** | Mode | ✅ Write | Exit plan mode and execute |
| **`EnterWorktreeTool`** | Git | ✅ Write | Create isolated git worktree |
| **`ExitWorktreeTool`** | Git | ✅ Write | Merge and clean up worktree |
| **`ToolSearchTool`** | Meta | ❌ Read | Deferred tool discovery |
| **`ScheduleCronTool`** | Automation | ✅ Write | Create cron-triggered tasks |
| **`RemoteTriggerTool`** | Automation | ✅ Write | Remote webhook trigger |
| **`SleepTool`** | Utility | ❌ Read | Proactive mode wait timer |
| **`SyntheticOutputTool`** | Output | ❌ Read | Structured JSON output generation |
| **`TodoWriteTool`** | Utility | ✅ Write | Persistent todo/checklist management |
| **`REPLTool`** | Execution | ✅ Write | JavaScript/TypeScript REPL with persistent VM context |
| **`ConfigTool`** | Settings | ✅ Write | Read/write configuration |
| **`ListMcpResourcesTool`** | Protocol | ❌ Read | List resources from MCP servers |
| **`ReadMcpResourceTool`** | Protocol | ❌ Read | Read a specific MCP resource |
| **`McpAuthTool`** | Protocol | ✅ Write | Authenticate with MCP servers |
| **`AskUserQuestionTool`** | Interaction | ❌ Read | Explicitly prompt the user |
| **`BriefTool`** | Output | ❌ Read | Toggle brief output mode |

---

## 📟 Command System

### `commands.ts` — Registry (25,185 bytes)

Slash commands are user-facing actions invoked with a `/` prefix. The registry uses **memoized lazy loading** with conditional imports:

```typescript
const COMMANDS = once(() => {
  const commands: Command[] = [
    // Core commands always loaded
    helpCommand, clearCommand, compactCommand, ...

    // Feature-gated commands loaded conditionally
    ...(feature('VOICE_MODE') ? [voiceCommand] : []),
    ...(feature('BRIDGE_MODE') ? [bridgeCommand] : []),
    ...(feature('KAIROS') ? [kairosCommand] : []),
  ]
  return commands
})
```

### Complete Command Inventory (~50 Commands)

| Command | Category | Description |
|---|---|---|
| `/help` | Core | Show help and available commands |
| `/clear` | Core | Clear conversation history |
| `/compact` | Core | Compress context via summarization |
| `/cost` | Info | Display token usage and cost |
| `/diff` | Git | View uncommitted changes |
| `/commit` | Git | Create a git commit |
| `/review` | Git | AI-powered code review |
| `/pr_comments` | Git | View pull request comments |
| `/config` | Settings | Open settings management |
| `/login` / `/logout` | Auth | Authentication management |
| `/model` | Config | Switch active model |
| `/theme` | UI | Change terminal color theme |
| `/vim` | UI | Toggle Vim keybinding mode |
| `/context` | Debug | Visualize current context window |
| `/doctor` | Debug | Run environment diagnostics |
| `/memory` | Memory | Manage persistent memory entries |
| `/mcp` | Protocol | MCP server management |
| `/skills` | Skills | Browse and manage skills |
| `/tasks` | Tasks | Task management dashboard |
| `/resume` | Session | Restore a previous session |
| `/share` | Session | Share session transcript |
| `/desktop` | Handoff | Transfer session to desktop app |
| `/mobile` | Handoff | Transfer session to mobile app |
| `/voice` | Input | Voice input mode (feature-gated) |
| `/remote-control` | Bridge | Enable remote control bridge |
| `/ultraplan` | Planning | Launch ultraplan session (feature-gated) |
| `/plugin` | Plugins | Plugin management UI |
| `/bug` | Feedback | Report a bug |
| `/feedback` | Feedback | Submit general feedback |

---

## 🔒 Permission & Security Model

### Multi-Layered Permission Architecture

The permission system is a **multi-handler pipeline** with escalation semantics:

```
Tool Invocation
     │
     ▼
┌─────────────────┐
│  Pre-Check      │  → Tool.needsPermission(input, context)
│  (Static Rules) │  → isReadOnly() → auto-allow
└────────┬────────┘
         │
    ┌────▼─────────────────┐
    │   Hook Pipeline      │  → executePermissionRequestHooks()
    │   (Custom Hooks)     │  → User-defined hooks can allow/deny/modify
    └────────┬─────────────┘
             │ (if no hook decision)
    ┌────────▼─────────────┐
    │ Classifier (Bash)    │  → ML-based auto-approval for safe commands
    │ (Feature: BASH_      │  → Transcript-aware context analysis
    │  CLASSIFIER)         │
    └────────┬─────────────┘
             │ (if no classifier decision)
    ┌────────▼─────────────┐
    │ Interactive Handler  │  → UI prompt (approve/deny/always-allow)
    │ (User Prompt)        │  → Permission persistence (session/project/global)
    └────────┬─────────────┘
             │
    ┌────────▼─────────────┐
    │ Bridge Handler       │  → IDE-side permission callbacks
    │ (IDE Delegation)     │  → Used when connected to VS Code/JetBrains
    └────────┬─────────────┘
             │
    ┌────────▼─────────────┐
    │ Swarm Worker Handler │  → Delegate to swarm leader for approval
    │ (Coordinator)        │  → Used by sub-agents in swarm mode
    └──────────────────────┘
```

### Permission Modes

| Mode | Behavior | Use Case |
|---|---|---|
| `default` | Ask for each potentially-destructive tool use | Standard interactive use |
| `plan` | Read-only; must exit plan mode before writes | Review-first workflows |
| `auto` | Allow all tool use without prompting | Trusted/supervised environments |
| `bypassPermissions` | Skip all permission checks | Docker/sandbox only — **blocked on root, requires no internet** |

### Security Guardrails on `bypassPermissions`

```typescript
// Enforced in setup.ts — prevents use outside sandboxes
if (permissionMode === 'bypassPermissions') {
  // ❌ Blocked if running as root (except sandboxes)
  // ❌ Blocked if internet access detected
  // ❌ Blocked for internal ant users (except Desktop/local-agent)
  // ✅ Allowed only in Docker/Bubblewrap with no network
}
```

### Denial Tracking

The system implements a `DenialTrackingState` that monitors permission denials. In classifier/YOLO/headless modes, it falls back to user prompting once denial limits are exceeded — preventing infinite retry loops.

---

## 🌉 Bridge System (IDE Integration)

### Architecture (`src/bridge/` — 31 files, 440KB+)

The Bridge is a **bidirectional real-time communication channel** between the CLI process and IDE extensions:

```
┌─────────────────┐     WebSocket / UDS      ┌──────────────────┐
│   VS Code /     │ ◄─────────────────────► │   Claude Code    │
│   JetBrains     │                           │   CLI Process    │
│   Extension     │                           │                  │
└────────┬────────┘                           └────────┬─────────┘
         │                                             │
    ┌────▼───────┐                              ┌──────▼──────┐
    │ bridgeUI   │                              │ bridgeMain  │
    │ (IDE-side  │                              │ (115KB main │
    │  events)   │                              │  event loop)│
    └────────────┘                              └─────────────┘
```

### Bridge Components

| File | Size | Role |
|---|---|---|
| `bridgeMain.ts` | 115KB | Main bridge event loop and session management |
| `replBridge.ts` | 100KB | REPL session bridge for always-on connectivity |
| `remoteBridgeCore.ts` | 39KB | Remote bridge for cloud-connected sessions |
| `bridgeMessaging.ts` | 15KB | Message protocol (serialization, routing) |
| `bridgeApi.ts` | 18KB | API endpoints exposed to IDE extensions |
| `bridgeUI.ts` | 16KB | UI state synchronization |
| `sessionRunner.ts` | 18KB | Session lifecycle management |
| `jwtUtils.ts` | 9KB | JWT token generation, validation, and rotation |
| `trustedDevice.ts` | 7KB | Device trust establishment and verification |

### Key Bridge Features

- **JWT Authentication** — Mutual auth between CLI and IDE using signed tokens
- **Trusted Device Flow** — Device approval chain for first-time connections
- **Permission Delegation** — IDE can approve/deny tool permissions on behalf of the user
- **Session Forwarding** — Sessions can be "teleported" between CLI and IDE
- **Always-On Mode** — `replBridge` maintains persistent connection even when idle
- **Outbound-Only Mode** — Forward events to Claude.ai without accepting inbound control

---

## 🤖 Multi-Agent Orchestration

### Coordinator Pattern (`src/coordinator/coordinatorMode.ts`)

The **Coordinator** implements a hub-and-spoke multi-agent architecture:

```
                    ┌───────────────┐
                    │  Coordinator  │
                    │  (Leader)     │
                    └───────┬───────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
        ┌─────▼────┐  ┌────▼─────┐  ┌────▼─────┐
        │ Worker 1 │  │ Worker 2 │  │ Worker N │
        │ (Agent)  │  │ (Agent)  │  │ (Agent)  │
        └──────────┘  └──────────┘  └──────────┘
```

### Agent Types

| Agent Type | Module | Description |
|---|---|---|
| **Sub-Agent** | `AgentTool` | In-process child agent with isolated context |
| **In-Process Teammate** | `InProcessTeammateTask` | Lightweight parallel agent sharing the process |
| **Local Agent Task** | `LocalAgentTask` | Separate process agent with IPC |
| **Remote Agent Task** | `RemoteAgentTask` | Cloud-hosted agent with WebSocket connection |
| **Dream Task** | `DreamTask` | Background autonomous tasks |

### Communication

- **`SendMessageTool`** — Direct messaging between named agents via `agentNameRegistry`
- **UDS Messaging** — Unix Domain Socket inbox for cross-process communication (feature: `UDS_INBOX`)
- **Inbox polling** — `useInboxPoller` hook for periodic message retrieval

### Team Management

```typescript
// TeamCreateTool spawns parallel workers
{
  teamName: "refactor-team",
  agents: [
    { name: "analyzer", task: "Find all deprecated API calls" },
    { name: "migrator", task: "Update each call to the new API" },
    { name: "tester",   task: "Run test suite after each change" }
  ]
}
```

Workers can be assigned to **git worktrees** for isolated file system operations, with tmux sessions for terminal multiplexing.

---

## 🧩 Plugin & Skill Architecture

### Plugin System (`src/plugins/`)

**Three-tier plugin architecture:**

| Tier | Source | Persistence | Examples |
|---|---|---|---|
| **Built-in** | Compiled into CLI | `{name}@builtin` | Core skills, internal tools |
| **Marketplace** | External registries | `{name}@{marketplace}` | Community plugins |
| **Local** | User filesystem | Path-based | Custom plugins |

```typescript
// Plugin Definition (BuiltinPluginDefinition)
{
  name: "my-plugin",
  description: "...",
  version: "1.0.0",
  defaultEnabled: true,
  isAvailable: () => boolean,        // Runtime gating
  skills: BundledSkillDefinition[],  // Skill contributions
  hooks: HooksSettings,              // Hook contributions
  mcpServers: MCPServerConfig[],     // MCP server contributions
}
```

**Plugin Hot Reload** — Settings changes trigger `setupPluginHookHotReload()`, which re-evaluates plugin state without restart.

### Skill System (`src/skills/`)

Skills are **reusable, model-executable workflows** — essentially prompt templates with tool access control:

```typescript
interface BundledSkillDefinition {
  name: string
  description: string
  allowedTools?: string[]            // Restrict which tools the skill can use
  whenToUse?: string                 // model-facing usage guidance
  model?: string                     // Override model for this skill
  context?: 'inline' | 'fork'       // Run in current context or spawn sub-agent
  files?: Record<string, string>    // Reference files extracted to disk
  getPromptForCommand: (args, ctx) => Promise<ContentBlockParam[]>
}
```

**Skill Types:**
- **Bundled** — Ship with the CLI binary, registered at startup
- **User** — Defined in `~/.claude/skills/` or project `.claude/skills/`
- **Plugin** — Contributed by installed plugins

**Skill Reference Files** — Skills can bundle reference files that are extracted to a temporary directory on first use, allowing the model to read/grep them as needed. Path traversal is prevented via `resolveSkillFilePath()`.

---

## 📊 State Management

### `AppStateStore` (`src/state/`)

A **custom reactive store** pattern using pub/sub with deep immutability:

```typescript
type AppState = DeepImmutable<{
  settings: SettingsJson
  toolPermissionContext: ToolPermissionContext
  tasks: Record<string, TaskState>
  mcp: { clients, tools, commands, resources }
  plugins: { enabled, disabled, commands, errors }
  // ... 80+ state fields
}>
```

### Key State Domains

| Domain | Description |
|---|---|
| `toolPermissionContext` | Current permission mode, cached approvals, denial tracking |
| `tasks` | All background agent tasks and their lifecycle states |
| `mcp` | Connected MCP servers, available tools, resources |
| `plugins` | Loaded plugins, installation status, refresh flags |
| `agentNameRegistry` | Name→ID mapping for inter-agent messaging |
| `teamContext` | Swarm team state — members, tmux sessions, worktrees |
| `inbox` | Inter-agent message queue |
| `speculation` | Speculative execution state for predictive responses |
| `replBridge*` | Bridge connection state (20+ bridge-related fields) |
| `computerUseMcpState` | Computer-use session state (codename: "chicago") |
| `tungstenActiveSession` | Tmux integration state |
| `fileHistory` | File change snapshots for undo/diff |
| `attribution` | Commit attribution tracking |

---

## 🧠 Memory System

### `src/memdir/memdir.ts` (508 lines)

A **persistent, file-based memory system** with hierarchical organization:

```
~/.claude/
├── CLAUDE.md              # Global memory / instructions
├── memory/
│   ├── MEMORY.md          # Memory index
│   ├── project-patterns/  # Per-project learned patterns
│   └── user-preferences/  # Per-user preferences

<project>/.claude/
├── CLAUDE.md              # Project-specific instructions
├── memory/                # Project-scoped memories
└── settings.json          # Project settings
```

### Memory Features

- **Automatic Extraction** — `extractMemories` service mines conversation for memorable facts
- **Team Memory Sync** — `teamMemorySync` propagates memory across swarm members
- **Session Memory** — `SessionMemory` service tracks per-session ephemeral context
- **Context Injection** — Memory files are prepended to the system prompt each turn

---

## 🔌 Service Layer

### `src/services/` — 20 Subdirectories, 16 Files

| Service | Key Files | Description |
|---|---|---|
| **`api/`** | API client, bootstrap, file upload | Core Anthropic API client with retry, streaming, and caching |
| **`mcp/`** | Server connections, types | MCP server lifecycle — connect, discover tools, invoke, disconnect |
| **`oauth/`** | Token management | OAuth 2.0 PKCE flow for claude.ai authentication |
| **`lsp/`** | LSP manager | Language Server Protocol client for code intelligence |
| **`analytics/`** | GrowthBook integration | Feature flags, A/B testing, usage analytics |
| **`compact/`** | Context compression | Summarize conversation history when context window fills |
| **`plugins/`** | Plugin loader | Plugin discovery, validation, and lifecycle management |
| **`policyLimits/`** | Org policy enforcement | Organization-level rate limits and access controls |
| **`remoteManagedSettings/`** | MDM settings | Enterprise remote configuration management |
| **`extractMemories/`** | Auto-memory extraction | ML-powered extraction of memorable facts from conversations |
| **`teamMemorySync/`** | Memory propagation | Cross-agent memory synchronization via file watchers |
| **`SessionMemory/`** | Session context | Ephemeral session-scoped memory management |
| **`PromptSuggestion/`** | Predictive prompts | Suggest next user actions based on context |
| **`AgentSummary/`** | Agent summaries | Generate summaries of agent task completions |
| **`MagicDocs/`** | Documentation | Auto-generate documentation from code context |
| **`autoDream/`** | Background tasks | Autonomous background task execution |
| **`tips/`** | User tips | Contextual tips and onboarding guidance |
| **`toolUseSummary/`** | Summarization | Summarize tool usage for context compaction |
| **`voice.ts`** | Voice input | Speech-to-text service with streaming STT |
| **`tokenEstimation.ts`** | Token counting | Fast approximate token counting without API calls |

### Cost Tracking (`cost-tracker.ts` — 10,706 bytes)

Tracks per-session metrics:
- Input/output/cache tokens per turn
- API call duration and latency
- Lines of code added/removed
- Dollar cost estimation
- FPS metrics for UI performance monitoring

---

## 🚩 Feature Flag Architecture

### Build-Time Elimination via `bun:bundle`

Claude Code uses Bun's bundler-level feature flags for **zero-cost conditional compilation**:

```typescript
import { feature } from 'bun:bundle'

// Dead code elimination — inactive branches are stripped at build time
if (feature('VOICE_MODE')) {
  // This entire branch is removed from production if disabled
  const voiceModule = await import('./voice/voiceModeEnabled.js')
}
```

### Known Feature Flags

| Flag | Controls | Status |
|---|---|---|
| `PROACTIVE` | Proactive mode (unprompted agent actions) | Active |
| `KAIROS` | Assistant/Kairos mode | Feature-gated |
| `BRIDGE_MODE` | IDE bridge integration | Active |
| `DAEMON` | Background daemon process | Feature-gated |
| `VOICE_MODE` | Voice input/STT | Feature-gated |
| `AGENT_TRIGGERS` | Remote/cron triggers | Feature-gated |
| `MONITOR_TOOL` | System monitoring tool | Feature-gated |
| `UDS_INBOX` | Unix Domain Socket messaging | Active |
| `BASH_CLASSIFIER` | ML-based bash safety classifier | Active |
| `TRANSCRIPT_CLASSIFIER` | Transcript-aware command analysis | Feature-gated |
| `COMMIT_ATTRIBUTION` | Git commit attribution tracking | Feature-gated |
| `TEAMMEM` | Team memory synchronization | Feature-gated |
| `POWERSHELL_DEFAULT` | Default to PowerShell on Windows | Platform-gated |
| `CONTEXT_COLLAPSE` | Context window collapse/compression | Feature-gated |
| `CHICAGO_MCP` | Computer-use MCP integration | Feature-gated |

---

## ⚡ Performance Engineering

### Startup Optimization

Claude Code achieves fast startup through **parallel prefetching** and **deferred loading**:

```typescript
// main.tsx — fired as side-effects before heavy module evaluation
startMdmRawRead()          // MDM settings (enterprise config)
startKeychainPrefetch()    // macOS Keychain credentials
void preconnect()          // TCP connection to Anthropic API

// setup.ts — background jobs after critical path
void lockCurrentVersion()                    // Prevent deletion by other processes
void getCommands(getProjectRoot())           // Pre-warm command registry
void import('./utils/plugins/loadPluginHooks.js')  // Async plugin loading
```

### Lazy Loading Strategy

| Module | Size | Load Strategy |
|---|---|---|
| OpenTelemetry | ~400KB | Dynamic `import()` on first trace |
| gRPC | ~700KB | Dynamic `import()` on first RPC |
| Voice/STT | ~200KB | Feature-gated + dynamic import |
| Bridge | ~440KB | Feature-gated + dynamic import |
| Computer Use MCP | Variable | Feature-gated + dynamic import |

### Speculative Execution

The `SpeculationState` system predicts user intent and begins executing before the user submits:

```typescript
type SpeculationState =
  | { status: 'idle' }
  | {
      status: 'active'
      id: string
      abort: () => void               // Cancel if prediction wrong
      messagesRef: { current: Message[] }  // Mutable ref for zero-copy
      boundary: CompletionBoundary | null
      isPipelined: boolean             // Chained speculation
    }
```

### Rendering Performance

- **Virtual scrolling** — `useVirtualScroll.ts` (35KB) for message lists
- **Offscreen freezing** — `OffscreenFreeze.tsx` suspends invisible component rendering
- **FPS tracking** — `lastFpsAverage` and `lastFpsLow1Pct` metrics in session state

---

## 🔐 Security Audit Findings

### 1. Source Map Exposure (Root Cause)

The `.map` file in the npm package's `dist/` directory contained a `sourceMappingURL` pointing to the full TypeScript source on Anthropic's R2 bucket. This is a **build pipeline configuration failure** — the source map should have been stripped or made private before publishing.

### 2. Credential Handling

- **macOS Keychain** — Credentials stored via platform-native keychain APIs (`startKeychainPrefetch`)
- **JWT Tokens** — Bridge authentication uses short-lived JWTs with rotation (`jwtUtils.ts`)
- **OAuth 2.0 PKCE** — Standard PKCE flow for claude.ai auth (`src/services/oauth/`)
- **API Keys** — API key helper with trust verification (`prefetchApiKeyFromApiKeyHelperIfSafe`)

### 3. Sandbox Enforcement

The `bypassPermissions` mode has **multi-factor enforcement**:

```
✅ Must be in Docker, Bubblewrap, or IS_SANDBOX=1
✅ Must have no internet access
✅ Must not run as root (unless in sandbox)
✅ Internal users (ant) blocked except Desktop/local-agent entrypoints
```

### 4. Path Traversal Prevention

Bundled skill file extraction includes explicit path traversal guards:

```typescript
function resolveSkillFilePath(baseDir: string, relPath: string): string {
  const normalized = normalize(relPath)
  if (isAbsolute(normalized) || normalized.split(pathSep).includes('..')) {
    throw new Error(`bundled skill file path escapes skill dir: ${relPath}`)
  }
  return join(baseDir, normalized)
}
```

File writes use `O_NOFOLLOW | O_EXCL` flags to prevent symlink attacks, with `0o700`/`0o600` permissions.

### 5. Telemetry Surface

| Telemetry Point | Data Collected |
|---|---|
| `tengu_started` | Session start beacon |
| `tengu_exit` | Session metrics (cost, duration, tokens, lines changed) |
| `tengu_tool_use_cancelled` | Tool cancellation events |
| GrowthBook | Feature flag evaluations, A/B test assignments |
| OpenTelemetry | Distributed traces, spans, gRPC metrics |
| Diagnostic logs | Startup profiling, error states (PII-free) |

### 6. Rate Limiting & Abuse Prevention

- `claudeAiLimits.ts` (16KB) — Client-side rate limit tracking
- `mockRateLimits.ts` (29KB) — Extensive rate limit simulation for testing
- `rateLimitMessages.ts` (10KB) — User-facing rate limit messaging
- `DenialTrackingState` — Falls back to prompting when auto-approval limits exceeded

---

## 📁 Key File Reference

| File | Size | Purpose |
|---|---|---|
| `main.tsx` | **804KB** | Application entrypoint — CLI parsing, React/Ink initialization, parallel boot |
| `query.ts` | **69KB** | High-level query pipeline and context management |
| `interactiveHelpers.tsx` | **57KB** | REPL interaction logic and message processing |
| `QueryEngine.ts` | **47KB** | Core LLM API caller, streaming, tool-call loop |
| `Tool.ts` | **30KB** | Tool type definitions, interfaces, and permission models |
| `commands.ts` | **25KB** | Slash command registry with conditional loading |
| `dialogLaunchers.tsx` | **23KB** | UI dialog presentation layer |
| `state/AppStateStore.ts` | **22KB** | Central state type definitions (90+ fields) |
| `setup.ts` | **21KB** | Application setup, security checks, worktree management |
| `tools.ts` | **17KB** | Tool registry with feature-gated conditional imports |
| `context.ts` | **6KB** | System/user context collection (git, memory) |
| `cost-tracker.ts` | **11KB** | Token cost tracking and session metrics |
| `history.ts` | **14KB** | Conversation history serialization and restoration |

### Largest Components by Size

| Component | Size | Description |
|---|---|---|
| `useTypeahead.tsx` | 213KB | Typeahead/autocomplete engine |
| `LogSelector.tsx` | 200KB | Log filtering and display |
| `Stats.tsx` | 153KB | Statistics and metrics dashboard |
| `ScrollKeybindingHandler.tsx` | 149KB | Keyboard scroll management |
| `VirtualMessageList.tsx` | 149KB | Virtualized message rendering |
| `Messages.tsx` | 147KB | Core message display component |
| `bridgeMain.ts` | 116KB | Bridge main event loop |
| `useReplBridge.tsx` | 116KB | REPL bridge React hook |
| `MessageSelector.tsx` | 116KB | Message selection UI |
| `replBridge.ts` | 101KB | REPL bridge core logic |
| `useVoiceIntegration.tsx` | 99KB | Voice input integration |

---

## 🧬 Design Pattern Catalog

### 1. Conditional Loading via Feature Flags

```typescript
// Dead code is stripped at compile time
const tool = feature('AGENT_SWARMS')
  ? require('./tools/TeamCreateTool').default
  : null
```

### 2. Memoized Lazy Registration

```typescript
// Commands loaded once, cached for process lifetime
const COMMANDS = once(() => buildCommandList())
```

### 3. Parallel Prefetch Pattern

```typescript
// Fire-and-forget async work before critical path
startMdmRawRead()
startKeychainPrefetch()
void preconnect()
// ... then synchronously evaluate heavy modules
```

### 4. Claim-Based Resolution

```typescript
// PermissionContext uses atomic claim() to prevent double-resolution
// across concurrent permission handlers (hooks, classifier, UI, bridge)
const once = createResolveOnce(resolve)
if (once.claim()) {
  resolve(decision)  // Only the first handler to claim gets the resolution
}
```

### 5. Mutable Ref for Zero-Copy

```typescript
// SpeculationState avoids array spreads per message via mutable refs
type SpeculationActive = {
  messagesRef: { current: Message[] }     // Direct mutation, no copy
  writtenPathsRef: { current: Set<string> }
}
```

### 6. Pub/Sub Store with DeepImmutable

```typescript
// State is deeply frozen for consumers, mutable only through store dispatch
type AppState = DeepImmutable<{ ... }> & {
  // Mutable escapes for complex types (functions, Maps, Sets)
  tasks: Record<string, TaskState>
  agentNameRegistry: Map<string, AgentId>
}
```

### 7. Tiered Configuration Resolution

```
Enterprise MDM → Organization Policy → Global Config → Project Config → Session Override
```

### 8. Hook Pipeline Pattern

```typescript
// Hooks execute in order; first hook to return a decision wins
for await (const hookResult of executePermissionRequestHooks(...)) {
  if (hookResult.permissionRequestResult) {
    return hookResult.permissionRequestResult  // Short-circuit
  }
}
// Fall through to interactive prompt
```

---

## 📂 Complete Directory Map

```
src/
├── main.tsx                    # 🚀 Entrypoint (804KB) — CLI parsing + React boot
├── QueryEngine.ts              # ⚙️  Core LLM query engine (47KB)
├── query.ts                    # 📡 Query pipeline (69KB)
├── Tool.ts                     # 🔧 Tool type system (30KB)
├── tools.ts                    # 🗂️  Tool registry (17KB)
├── commands.ts                 # 📋 Command registry (25KB)
├── context.ts                  # 🧠 Context collector (6KB)
├── setup.ts                    # 🔒 Security setup (21KB)
├── cost-tracker.ts             # 💰 Cost tracking (11KB)
├── history.ts                  # 📜 Session history (14KB)
├── interactiveHelpers.tsx      # 🖥️  REPL logic (57KB)
├── dialogLaunchers.tsx         # 🪟 Dialog management (23KB)
│
├── tools/                      # 🔧 Tool implementations (42 tools)
│   ├── BashTool/               #    Shell execution + sandbox
│   ├── FileReadTool/           #    File reading (multi-format)
│   ├── FileWriteTool/          #    File creation
│   ├── FileEditTool/           #    Partial edits
│   ├── AgentTool/              #    Sub-agent spawning
│   ├── MCPTool/                #    MCP protocol tools
│   ├── TeamCreateTool/         #    Swarm team creation
│   └── ...                     #    (35+ more)
│
├── commands/                   # 📟 Slash commands (~50)
├── components/                 # 🎨 Ink UI components (144 files)
├── hooks/                      # 🪝 React hooks (85 files)
│   └── toolPermission/         #    Permission subsystem
│       └── handlers/           #    coordinator, interactive, swarmWorker
│
├── services/                   # 🔌 Service layer (36 files)
│   ├── api/                    #    Anthropic API client
│   ├── mcp/                    #    MCP server management
│   ├── oauth/                  #    Authentication
│   ├── analytics/              #    Feature flags + analytics
│   ├── compact/                #    Context compression
│   ├── lsp/                    #    Language Server Protocol
│   └── ...                     #    (14+ more services)
│
├── bridge/                     # 🌉 IDE integration (31 files, 440KB+)
├── coordinator/                # 🤖 Multi-agent orchestration
├── plugins/                    # 🧩 Plugin system
├── skills/                     # 🎯 Skill framework
├── tasks/                      # 📋 Task management (6 task types)
├── state/                      # 📊 State management (6 files)
├── memdir/                     # 🧠 Persistent memory
├── remote/                     # 🌐 Remote sessions
├── server/                     # 🖥️  Server mode
├── voice/                      # 🎤 Voice input
├── vim/                        # ⌨️  Vim mode
├── buddy/                      # 🐾 Companion sprite (Easter egg)
├── schemas/                    # 📐 Zod config schemas
├── migrations/                 # 🔄 Config migrations
├── types/                      # 📝 TypeScript type definitions
├── utils/                      # 🛠️  Utility functions
├── constants/                  # 📌 Constants
├── entrypoints/                # 🚪 Init logic
├── context/                    # 📚 Context subsystem
├── outputStyles/               # 🎨 Output formatting
├── ink/                        # 🖨️  Ink renderer wrapper
├── keybindings/                # ⌨️  Keybinding config
├── moreright/                  # ➡️  Extended right panel
├── native-ts/                  # 🔩 Native TS utilities
├── upstreamproxy/              # 🔄 Proxy configuration
├── bootstrap/                  # 🏁 Bootstrap and state init
├── cli/                        # 💻 CLI utilities
├── assistant/                  # 🤝 Assistant mode
├── screens/                    # 📺 Full-screen UIs
└── query/                      # 🔍 Query subsystem
```

---

## ⚖ Disclaimer

> This repository archives source code that was **leaked from Anthropic's npm registry on 2026-03-31**. All original source code is the intellectual property of [Anthropic, PBC](https://www.anthropic.com).
>
> This analysis is provided **strictly for educational, research, and architectural study purposes**. No warranty is provided. Use at your own risk.
>
> If you are a representative of Anthropic and wish this repository to be taken down, please open an issue or contact the repository maintainer.

---

<p align="center">
  <sub>Analysis by <a href="https://github.com/jackkalle">@jackkalle</a> • Documented with forensic precision • For research purposes only</sub>
</p>
