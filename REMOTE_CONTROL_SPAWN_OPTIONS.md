# Remote Control Spawn Options for Server Mode

## Overview

Claude Code's Remote Control feature lets you continue a local session from your phone, tablet, or any browser. **Server mode** (`claude remote-control`) is designed for headless operation — the process stays running in your terminal, waiting for remote connections without a local interactive prompt.

By default, server mode handles one session at a time. The `--spawn` flag changes this: it tells the server how to create new sessions when additional connections arrive, enabling multiple concurrent sessions from a single process.

## Starting Server Mode

```bash
claude remote-control
```

The process displays a session URL and supports pressing spacebar to show a QR code for quick mobile access.

## Spawn Options

Use `--spawn <mode>` to control how concurrent sessions are created. You can also press `w` at runtime to toggle between modes.

### `same-dir` (default)

```bash
claude remote-control --spawn same-dir
```

All sessions share the current working directory. This is the simplest setup, but sessions can conflict if they edit the same files simultaneously.

**Best for:**
- Projects where each session works on independent files
- Quick multi-session access without repository overhead

### `worktree`

```bash
claude remote-control --spawn worktree
```

Each on-demand session gets its own [git worktree](https://git-scm.com/docs/git-worktree), providing an isolated copy of the repository. Requires the working directory to be inside a git repository.

**Best for:**
- Parallel development on the same codebase
- Avoiding file conflicts between concurrent sessions
- CI-like workflows where each task should be isolated

## Capacity

Use `--capacity <N>` to set the maximum number of concurrent sessions. The default is 32.

```bash
claude remote-control --spawn worktree --capacity 8
```

## All Server Mode Flags

| Flag | Description |
| --- | --- |
| `--name "My Project"` | Set a custom session title visible in the session list at claude.ai/code |
| `--spawn <mode>` | How concurrent sessions are created: `same-dir` (default) or `worktree`. Press `w` at runtime to toggle |
| `--capacity <N>` | Maximum number of concurrent sessions (default: 32) |
| `--verbose` | Show detailed connection and session logs |
| `--sandbox` / `--no-sandbox` | Enable or disable sandboxing for filesystem and network isolation (off by default) |

## Examples

### Run a multi-session server with worktree isolation

```bash
claude remote-control --name "Backend API" --spawn worktree --capacity 4
```

This starts a server named "Backend API" that supports up to 4 concurrent sessions, each in its own git worktree.

### Run a basic server with verbose logging

```bash
claude remote-control --name "Debug Session" --verbose
```

Sessions share the working directory (default `same-dir` mode) and detailed logs are printed.

### Run a sandboxed server

```bash
claude remote-control --spawn worktree --sandbox
```

Each session is isolated both at the git level (worktree) and at the OS level (sandbox).

## Comparison: Server Mode vs Interactive Remote Control

| | Server mode (`claude remote-control`) | Interactive (`claude --rc`) | Slash command (`/rc`) |
| --- | --- | --- | --- |
| Local prompt | No | Yes | Yes (existing session) |
| Multi-session support | Yes, with `--spawn` | No (one remote session) | No (one remote session) |
| Concurrent capacity | Configurable via `--capacity` | 1 | 1 |
| Carries conversation history | No (fresh sessions) | No (new session) | Yes |
| Accepts `--spawn` | Yes | No | No |

## How It Works

1. The server process registers with the Anthropic API over outbound HTTPS — no inbound ports are opened.
2. When a remote client connects, the server spawns a new session based on the `--spawn` mode.
3. Messages are routed between the client and the local session over a streaming connection.
4. All traffic travels through the Anthropic API over TLS.

## Limitations

- **Terminal must stay open**: the server runs as a local process. Closing the terminal ends all sessions.
- **Network timeout**: if the machine cannot reach the network for roughly 10 minutes, the session times out.
- **Git required for worktree mode**: `--spawn worktree` only works inside a git repository.
- **Plan availability**: Remote Control is available on Pro, Max, Team, and Enterprise plans. API keys are not supported.

## Requirements

- Claude Code **v2.1.51** or later (`claude --version` to check)
- Signed in via `claude auth login`
- Workspace trust accepted (run `claude` in the project directory at least once)

## Useful Links

- [Remote Control Documentation](https://code.claude.com/docs/en/remote-control)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Git Worktrees in Claude Code](https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
