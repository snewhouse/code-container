# Code Quality Assessment

**Overall Grade: B**

Clean, purposeful codebase with consistent naming, good module separation, and appropriate use of TypeScript strict mode. Primary weaknesses: zero test coverage, `process.exit` in business logic, and DRY violations between TypeScript and postinstall script.

## Metrics Summary

| Metric | Value |
|--------|-------|
| Lines of Code | ~700 (7 TypeScript source files) |
| Cyclomatic Complexity (max) | 10 (`main()`) |
| Code Duplication | 4 path constants duplicated across language boundary |
| Test Coverage | **0%** — no test framework, no test files |
| Documentation | Sparse inline; no TSDoc on exports |

## Cyclomatic Complexity

| Function | File | CC | Notes |
|----------|------|----|-------|
| `main()` | `main.ts:93` | 10 | At threshold; arg parsing drives this |
| `init()` | `commands.ts:44` | 6 | Two-branch `isStartup` split |
| `runContainer()` | `commands.ts:90` | 5 | Three execution paths |
| `loadFlags()` | `flags.ts:7` | 5 | Loop + operator-check branch |
| `getOtherSessionCount()` | `docker.ts:152` | 4 | Loop + 5-condition AND |

## SOLID Principles

| Principle | Rating | Notes |
|-----------|--------|-------|
| Single Responsibility | Good | Each module has a clear concern. Minor issue: `config.ts` mixes path constants with `copyConfigs` logic |
| Open/Closed | N/A | CLI tool with no extension points — appropriate for scope |
| Liskov Substitution | N/A | No inheritance hierarchy |
| Interface Segregation | Good | Modules expose focused APIs |
| Dependency Inversion | Partial | `process.exit()` in business logic prevents testable abstractions |

## DRY Violations

1. **Path constants**: `APPDATA_DIR`, `CONFIGS_DIR`, `DOCKERFILE_PATH`, `FLAGS_PATH` duplicated between `config.ts:6-11` and `scripts/postinstall.js:7-10`. Fix: shared `paths.json`.
2. **Harness list**: `SHARED_DIRS` (`config.ts:13`), `CONFIG_SOURCES` (`config.ts:52`), `getCoreMounts()` (`mounts.ts:6`) all enumerate the same harness set independently. Fix: derive from single registry.
3. **Working directory string**: `/root/${projectName}` repeated in `createNewContainer()`, `execInteractive()`, and `getOtherSessionCount()`. Fix: extract helper.

## Code Smells

- **Boolean flag argument**: `init(isStartup: boolean)` — two behaviors in one function (`commands.ts:44`)
- **process.exit in business logic**: 5 exits in `commands.ts`, 1 in `docker.ts` — makes unit testing impossible
- **Silent void functions**: `stopContainer`, `startContainer`, `removeContainer`, `execInteractive` discard `spawnSync` results
- **Redundant write**: `init(true)` called on every non-init invocation but is a no-op after first run, yet still saves settings

## Strengths

- Consistent naming: verb-first functions (`buildImage`, `generateContainerName`), `ensure*` prefix for idempotent setup
- File permissions set correctly throughout (`0o700` dirs, `0o600` files)
- `shell-quote` for flag parsing is the right security choice
- SHA1 + truncation for container naming is deterministic and collision-resistant
- Zod validation for settings provides runtime safety for user-edited JSON
- TypeScript `strict: true` — full null safety, no implicit `any`

## Prioritized Improvements

1. **Add test framework** (Vitest) and test pure functions: `generateContainerName`, `loadFlags`, `resolveProjectPath`
2. **Replace `process.exit` with thrown errors** in `commands.ts` — catch at `main.ts` boundary
3. **Consolidate path constants** — shared JSON between TypeScript and postinstall.js
4. **Split `init()` boolean parameter** into `initOnStartup()` and `initExplicit()`
5. **Check `spawnSync` return values** in void Docker functions — at minimum log warnings
6. **Unify harness registration** — single source of truth for `SHARED_DIRS` / `CONFIG_SOURCES` / `getCoreMounts()`
7. **Extract arg parsing** from `main()` into a `parseArgs()` function
