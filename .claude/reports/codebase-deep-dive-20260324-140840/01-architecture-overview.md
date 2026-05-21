# Architecture Overview

**Codebase:** code-container v2.2.0
**Analysis Date:** 2026-03-24

## Architectural Pattern

**Layered Architecture** — four horizontal layers with strictly downward dependency flow:

```
┌─────────────────────────────────────────────────┐
│  Layer 4: CLI Entry Point (main.ts)             │  Arg parsing, TOS gate, routing
├─────────────────────────────────────────────────┤
│  Layer 3: Business Logic (commands.ts)          │  Workflow orchestration per command
├─────────────────────────────────────────────────┤
│  Layer 2: Infrastructure (docker.ts)            │  Docker subprocess invocation
│           + Config Loaders (mounts.ts, flags.ts)│  File-based config resolution
├─────────────────────────────────────────────────┤
│  Layer 1: Foundation (config.ts, utils.ts)      │  Paths, settings, I/O primitives
└─────────────────────────────────────────────────┘
```

This is not MVC — there is no model layer. The "view" is a thin I/O concern (ANSI-colored console output) rather than a first-class component.

## Core Components

```mermaid
graph TD
    main["main.ts<br/>CLI Entry Point"]
    cmds["commands.ts<br/>Business Logic"]
    docker["docker.ts<br/>Docker CLI Wrappers"]
    config["config.ts<br/>Paths & Settings"]
    mounts["mounts.ts<br/>Volume Mounts"]
    flags["flags.ts<br/>Docker Flags"]
    utils["utils.ts<br/>Console I/O"]

    main --> cmds
    main --> docker
    main --> config
    main --> mounts
    cmds --> docker
    cmds --> config
    cmds --> utils
    docker --> config
    docker --> mounts
    docker --> flags
    docker --> utils
    mounts --> config
    mounts --> utils
    flags --> config
    flags --> utils
```

| Component | Responsibility |
|-----------|---------------|
| `main.ts` | CLI surface: argument parsing, TOS gate, command dispatch |
| `commands.ts` | Workflow orchestration per CLI command (build, run, stop, remove, list, clean, init) |
| `docker.ts` | All Docker CLI subprocess calls; container naming (SHA1); session counting |
| `config.ts` | `~/.code-container/` path constants; Zod-validated settings; harness config copy |
| `mounts.ts` | Core mount list + user mount file merging; SSH prompt on first run |
| `flags.ts` | Safe parsing of user-defined Docker flags from `DOCKER_FLAGS.txt` |
| `utils.ts` | Colored ANSI console output, yes/no prompt, path resolution |

## Separation of Concerns

**Business Logic** (`commands.ts`) — Owns all decision-making: whether a container already exists, whether to prompt on first run, whether to build the image first. No Docker CLI strings appear here.

**Docker Interaction** (`docker.ts`) — All `spawnSync("docker", ...)` calls are contained in this single file. Also owns container naming convention and image constants. Cleanest boundary in the codebase.

**Configuration / State** (`config.ts`) — Path constants, settings persistence, harness config copying. No Docker or I/O knowledge beyond filesystem operations.

**Mount and Flag Resolution** (`mounts.ts`, `flags.ts`) — Read-only data providers. Load and return data; never mutate state beyond initial setup.

**I/O Primitives** (`utils.ts`) — Colored console output and interactive prompts. Zero business knowledge.

## Modularity & Coupling

**Strengths:**
- `docker.ts / commands.ts` split is the architectural highlight — genuine abstraction boundary that would survive swapping Docker CLI for Docker SDK
- `utils.ts` and `config.ts` have zero internal dependencies (only Node.js stdlib + zod)
- No circular dependencies anywhere in the module graph
- Communication is purely synchronous function call with return values — no events, no shared mutable state

**Concerns:**
- `docker.ts` imports `APPDATA_DIR` and `DOCKERFILE_PATH` from `config.ts`, coupling it to the storage layout
- `getOtherSessionCount` in `docker.ts` parses `ps ax` output — this is OS process inspection, not Docker
- `commands.ts` calls `process.exit(1)` directly (7 times), making business logic untestable
- `main.ts` bypasses `commands.ts` to call `docker.checkDocker` and `config.loadSettings` directly (pragmatic but breaks the layering)

## Strengths

- All Docker invocations centralized in one file — minimal blast radius for Docker API changes
- Shell injection prevention in `flags.ts` via `shell-quote` parse + operator rejection
- Zod schema for settings prevents corrupt JSON from propagating
- Deterministic container naming via SHA1 of absolute path — collision-resistant
- Multi-session awareness: counts active sessions before stopping containers
- Strict TypeScript (`strict: true`) catches null/undefined at compile time

## Concerns

- `getOtherSessionCount` is fragile: parses raw `ps ax` output with string matching, which varies across Linux/macOS/WSL
- `process.exit(1)` in business logic prevents unit testing error paths
- `postinstall.js` duplicates path constants from `config.ts` — maintenance drift risk
- `init()` function does dual duty via `isStartup: boolean` parameter (hidden state machine)
- Void-returning Docker functions (`stopContainer`, `startContainer`, `removeContainer`) silently ignore failures
