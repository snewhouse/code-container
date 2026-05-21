# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## User Identification

**Read AGENTS.md first.** Determine if the user is a **consumer** (wants help using/configuring `container`) or a **developer** (wants to modify the codebase). Consumers should be guided via `internal/ConsumerGuide.md`.

## Build & Development Commands

```bash
npm install          # Install dependencies (triggers postinstall: creates ~/.code-container/ and copies Dockerfile)
npm run build        # Compile TypeScript → dist/ (tsc && chmod u+x dist/main.js)
npm run clean        # Remove dist/
npm run start        # Run compiled CLI (node dist/main.js)
```

To test changes locally: `npm run build && node dist/main.js [command] [args]`

There is no test suite, linter, or formatter configured. The only quality gate is `tsc` strict mode compilation.

### Publishing

CI publishes automatically on GitHub release via `.github/workflows/publish.yml`. Manual: `npm run publish-latest` or `npm run publish-nightly`.

## Architecture

Three-layer CLI with synchronous Docker operations via `spawnSync`:

```
main.ts          CLI entry: arg parsing, TOS acceptance gate, command routing
  ↓
commands.ts      Business logic: build, run, stop, remove, list, clean, init
  ↓
docker.ts        Docker CLI wrappers: all operations via spawnSync (never async)
```

Supporting modules:
- **config.ts** — Paths under `~/.code-container/`, Zod-validated settings persistence, config copying from host `~/` harness dirs
- **mounts.ts** — Core volume mounts (harness configs, gitconfig:ro) + user-defined mounts from `MOUNTS.txt`
- **flags.ts** — Custom `docker run` flags from `DOCKER_FLAGS.txt`, parsed via `shell-quote` with shell operator rejection
- **utils.ts** — Colored console output helpers and `promptYesNo`

### Key Design Decisions

- **Container naming**: `container-{basename}-{sha1(absolutePath).slice(0,8)}` — deterministic per absolute path
- **Multi-session awareness**: `getOtherSessionCount` scans `ps ax` for sibling `docker exec -it` processes before stopping. Container only stops when last session detaches.
- **Container lifecycle**: PID 1 is `sleep infinity`. Interactive sessions attach via `docker exec -it`. This enables multiple concurrent terminals into one container.
- **Image source**: `~/.code-container/Dockerfile` (user's copy, not the package's). Copied from package on first `npm install` via `scripts/postinstall.js`.
- **Postinstall side effect**: `npm install` triggers `scripts/postinstall.js` which creates `~/.code-container/`, `configs/`, copies `Dockerfile`, and creates `DOCKER_FLAGS.txt`. Be aware when testing installs.

### Dependencies

- **zod** — Settings schema validation (`config.ts`)
- **shell-quote** — Safe flag parsing with operator rejection (`flags.ts`)
- **@types/shell-quote** — Misplaced in `dependencies` instead of `devDependencies`
