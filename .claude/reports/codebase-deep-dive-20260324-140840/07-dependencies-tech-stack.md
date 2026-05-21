# Dependencies & Tech Stack

## Primary Technologies

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | TypeScript | 5.9.3 |
| Runtime | Node.js | ≥14.17 (ES2020 target) |
| Module System | CommonJS | — |
| Container | Docker | CLI (via `spawnSync`) |
| Base Image | Ubuntu | 24.04 |

## External Libraries

### Runtime Dependencies

| Name | Version (spec) | Locked | Purpose | Risk |
|------|---------------|--------|---------|------|
| `shell-quote` | ^1.7.4 | 1.8.3 | Safe parsing of `DOCKER_FLAGS.txt` — rejects shell operators | Low |
| `@types/shell-quote` | ^1.7.5 | — | Type definitions (misplaced — should be devDep) | Low |
| `zod` | ^4.3.6 | — | Schema validation for `settings.json` | Low |

### Dev Dependencies

| Name | Version | Purpose | Risk |
|------|---------|---------|------|
| `@types/node` | ^20.19.37 | Node.js type definitions | None |
| `typescript` | ^5.9.3 | TypeScript compiler | None |

## Node.js Built-in Modules

| Module | Functions Used | Context |
|--------|--------------|---------|
| `child_process` | `spawnSync` | All Docker CLI invocations and `ps ax` session counting |
| `fs` | `existsSync`, `statSync`, `readFileSync`, `writeFileSync`, `copyFileSync`, `cpSync`, `mkdirSync`, `chmodSync` | Config persistence, mounts, flags, settings |
| `path` | `resolve`, `basename`, `join` | Path construction throughout |
| `os` | `homedir` | `~/.code-container/` base path and SSH mount source |
| `crypto` | `createHash("sha1")` | Deterministic container naming |
| `readline` | `createInterface` | Interactive yes/no prompts |

## Version Concerns

**shell-quote version mismatch:** `package.json` specifies `^1.7.4` but lock file pins `1.8.3`. Consider pinning to exact version for reproducibility.

**@types/shell-quote misplacement:** Listed in `dependencies` instead of `devDependencies`. Ships to production as a runtime dependency despite being type-only. No functional impact, but adds unnecessary install weight.

## Internal Module Dependencies

```
main.ts ─────┬──→ commands.ts ──┬──→ docker.ts ──┬──→ config.ts
             │                  │               ├──→ mounts.ts ──→ config.ts
             │                  │               ├──→ flags.ts ──→ config.ts
             │                  │               └──→ utils.ts
             │                  ├──→ config.ts
             │                  └──→ utils.ts
             ├──→ docker.ts (checkDocker only)
             ├──→ config.ts (loadSettings/saveSettings)
             ├──→ mounts.ts (ensureMountsFile)
             └──→ utils.ts
```

**No circular dependencies.** Dependency flow is strictly downward through the layers.

## Container Image Tech Stack (Dockerfile)

| Tool | Purpose |
|------|---------|
| Node.js 22 (via NVM) | JavaScript/TypeScript development |
| Python 3 + pip + venv | Python development |
| Claude Code | Anthropic AI coding harness |
| OpenCode (opencode-ai) | AI coding harness |
| Codex CLI (@openai/codex) | OpenAI AI coding harness |
| Gemini CLI (@google/gemini-cli) | Google AI coding harness |
| Copilot CLI (@github/copilot) | GitHub AI coding harness |
| build-essential, git, curl, wget | System development tools |

## Supply Chain Risk Assessment

| Category | Assessment |
|----------|-----------|
| External dependency count | 3 runtime — minimal surface |
| Known vulnerabilities | None detected |
| Maintenance status | All actively maintained |
| Lock file integrity | shell-quote version gap (medium) |
| Overall supply chain risk | **Low** |
