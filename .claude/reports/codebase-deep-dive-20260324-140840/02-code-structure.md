# Code Structure

## Directory Hierarchy

```
code-container/
├── src/                    # TypeScript source (7 files, ~700 LOC)
│   ├── main.ts             # CLI entry point (shebang: #!/usr/bin/env node)
│   ├── commands.ts         # Business logic (7 exported functions)
│   ├── docker.ts           # Docker CLI wrappers (19 exports)
│   ├── config.ts           # Config paths & settings (Zod-validated)
│   ├── mounts.ts           # Volume mount resolution
│   ├── flags.ts            # Docker flags parsing (shell-quote)
│   └── utils.ts            # Console I/O primitives
├── scripts/                # Build/utility scripts
│   ├── postinstall.js      # NPM post-install hook (creates ~/.code-container/)
│   ├── migrate.sh          # Config migration from old shell version
│   └── cleanup.sh          # Old config cleanup
├── internal/               # Internal documentation
│   └── ConsumerGuide.md    # End-user setup guide
├── dist/                   # Compiled JS output (generated, gitignored)
├── .github/workflows/
│   └── publish.yml         # NPM publish on GitHub release
├── Dockerfile              # Base container image (Ubuntu 24.04)
├── package.json            # NPM manifest v2.2.0
├── tsconfig.json           # TypeScript strict mode, ES2020 target
├── AGENTS.md               # Developer/consumer routing instructions
├── CLAUDE.md               # AI assistant context
├── README.md               # Public documentation
├── Permissions.md          # Harness permissions matrix
└── LICENSE.md              # MIT license
```

## Module Organization

**Functional architecture** — no classes, no inheritance. Pure functions organized by concern domain.

| Layer | Module | Exports | LOC (approx) |
|-------|--------|---------|-------------|
| Entry | `main.ts` | `main()` | 180 |
| Business | `commands.ts` | 7 functions | 190 |
| Infrastructure | `docker.ts` | 19 functions + 2 constants | 230 |
| Foundation | `config.ts` | 6 constants + 6 functions | 100 |
| Foundation | `mounts.ts` | 2 functions (+ 1 private) | 70 |
| Foundation | `flags.ts` | 1 function | 45 |
| Foundation | `utils.ts` | 6 functions | 40 |

## Entry Points

- **CLI**: `src/main.ts` → compiled to `dist/main.js` → exposed as `container` binary via `package.json` bin field
- **Postinstall**: `scripts/postinstall.js` — runs on `npm install`, creates `~/.code-container/` directory structure

## Configuration

**Build-time:**
- `tsconfig.json` — TypeScript strict, ES2020, CommonJS output to `dist/`
- `package.json` — NPM metadata, scripts, dependencies

**Runtime (user-side, `~/.code-container/`):**
- `settings.json` — Zod schema: `{ completedInit: boolean, acceptedTos: boolean }`
- `Dockerfile` — User-customizable container image definition
- `MOUNTS.txt` — Additional volume mounts (one per line, `#` comments)
- `DOCKER_FLAGS.txt` — Additional `docker run` flags (parsed with `shell-quote`)
- `configs/` — Harness config directories mounted into containers

## Test Structure

**No test directory exists.** No test framework configured. No test scripts in `package.json`. The only quality gate is `tsc --strict` compilation.
