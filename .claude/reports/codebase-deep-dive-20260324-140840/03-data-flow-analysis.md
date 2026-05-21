# Data Flow Analysis

## Overview

All external effects funnel through a single chokepoint: `spawnSync("docker", args)` in `docker.ts`. Data flows from three sources (CLI args, config files, environment) through transformation layers into Docker CLI argument arrays.

## Data Sources

| Source | Type | Entry Point | Trust Level |
|--------|------|-------------|-------------|
| CLI arguments (`process.argv`) | User input | `main.ts` | Untrusted |
| `settings.json` | Persisted state | `config.ts:loadSettings` | Validated (Zod) |
| `MOUNTS.txt` | User-edited file | `mounts.ts:loadMounts` | Partially trusted (comments stripped) |
| `DOCKER_FLAGS.txt` | User-edited file | `flags.ts:loadFlags` | Filtered (shell-quote operator rejection) |
| Interactive prompts | `stdin` | `utils.ts:promptYesNo` | Trusted (y/n only) |
| Environment | `os.homedir()`, `process.cwd()` | Various | Trusted |

## Data Transformations

| Transform | Function | Input → Output |
|-----------|----------|----------------|
| Path normalization | `resolveProjectPath` | relative/empty → absolute path |
| Container naming | `generateContainerName` | absolute path → `container-{basename}-{sha1[:8]}` |
| Settings validation | `loadSettings` | raw JSON → Zod-validated `Settings` object |
| Flag parsing | `loadFlags` | text lines → safe `string[]` (operators rejected) |
| Mount deduplication | `loadMounts` | core mounts + user mounts → deduplicated `string[]` via Set |

## Primary Data Flow: User Input → Docker CLI Args

```mermaid
flowchart LR
    CLI["CLI args<br/>(process.argv)"] --> Parse["main.ts<br/>arg parsing"]
    Parse --> Path["projectPath"]
    Parse --> Flags["cliFlags[]"]
    Path --> Resolve["resolveProjectPath()"]
    Resolve --> Hash["generateContainerName()<br/>SHA1 hash"]
    Hash --> Name["containerName"]

    MFile["MOUNTS.txt"] --> LM["loadMounts()"]
    FFile["DOCKER_FLAGS.txt"] --> LF["loadFlags()<br/>shell-quote parse"]
    LM --> Mounts["mounts[]"]
    LF --> DFlags["flags[]"]

    Name --> Create["createNewContainer()"]
    Resolve --> Create
    Mounts --> Create
    DFlags --> Create
    Flags --> Create
    Create --> Docker["spawnSync('docker', args)"]
```

## Assembled Docker Args (exact order)

```
["run", "-d", "--name", containerName]           // static
["-e", "TERM=xterm-256color"]                    // hardcoded env
["-w", "/root/${projectName}"]                   // from path.basename
["-v", "projectPath:/root/projectName"]          // project bind-mount
["-v", "<core_mount_1>"], ..., ["-v", "<core_mount_8>"]  // getCoreMounts()
["-v", "<user_mount>", ...]                      // from MOUNTS.txt
...spread(loadFlags())                           // from DOCKER_FLAGS.txt
...spread(cliFlags)                              // from CLI after "--"
["code-container:latest", "sleep", "infinity"]   // image + entrypoint
```

## Control Flow: `container run` Command

```mermaid
sequenceDiagram
    participant User
    participant main.ts
    participant commands.ts
    participant docker.ts
    participant Docker Daemon

    User->>main.ts: container run /path
    main.ts->>main.ts: ensureTosAccepted()
    main.ts->>main.ts: ensureMountsFile()
    main.ts->>docker.ts: checkDocker()
    docker.ts->>Docker Daemon: docker info
    main.ts->>commands.ts: runContainer(path, flags)
    commands.ts->>docker.ts: generateContainerName(path)
    commands.ts->>docker.ts: imageExists()
    alt Image missing
        commands.ts->>docker.ts: buildImageRaw()
    end
    alt Container running
        commands.ts->>docker.ts: execInteractive()
        Note over docker.ts: BLOCKS until user exits
    else Container exists (stopped)
        commands.ts->>docker.ts: startContainer()
        commands.ts->>docker.ts: execInteractive()
    else New container
        commands.ts->>docker.ts: createNewContainer()
        commands.ts->>docker.ts: execInteractive()
    end
    commands.ts->>docker.ts: stopContainerIfLastSession()
    docker.ts->>docker.ts: getOtherSessionCount() via ps ax
    alt Last session
        docker.ts->>Docker Daemon: docker stop
    end
```

## Error Handling Patterns

| Pattern | Example | Concern |
|---------|---------|---------|
| Boolean return + process.exit | `buildImageRaw()` → `buildImage()` exits on false | Untestable |
| Void return, unchecked | `stopContainer()`, `startContainer()` | Silent failure |
| Zod validation on load | `loadSettings()` → parse error throws | Correct |
| Guard clauses + early exit | Path validation in `runContainer()` | Correct pattern, wrong boundary |

## State Management

- **No singleton state** — `loadSettings()` re-reads from disk on every call
- **Module-level constants** are computed once at import: `APPDATA_DIR`, `IMAGE_NAME`, `IMAGE_TAG`
- **Settings object mutation** — loaded, mutated in-place, saved back (no immutability)
- **Config changes to MOUNTS.txt/DOCKER_FLAGS.txt after container creation are ignored** — only applied when a new container is created (`createNewContainer`), not when an existing one is restarted (`startContainer`)

## Security-Relevant Data Paths

1. **CLI `--` flags → Docker args**: No filtering at all. Raw passthrough to `spawnSync` args array.
2. **DOCKER_FLAGS.txt → Docker args**: Shell-quote operator check only. Legitimate-but-dangerous flags (`--privileged`) pass through.
3. **MOUNTS.txt → `-v` args**: No format validation, no path traversal check. `/var/run/docker.sock` mount would be accepted.
