# Awesome Agentic Terminals

> Terminals, runtimes and managers built for coding agents that keep running.

Coding agents moved into the terminal, and the terminal was not built for them. An agent
runs for twenty minutes, blocks on a question, and dies when you close the window. A
growing set of tools exists to fix that: some keep the processes alive, some tell you which
agent is waiting on you, some let you reach them from another machine.

This list covers those tools and the agent CLIs they run. Star counts were checked on
11 September 2026 and go stale quickly; treat them as a rough signal of maturity, not a
ranking.

## Contents

- [Runtimes and multiplexers](#runtimes-and-multiplexers)
- [Agentic terminals](#agentic-terminals)
- [Manager and dashboard apps](#manager-and-dashboard-apps)
- [Clients built on other runtimes](#clients-built-on-other-runtimes)
- [Agent CLIs](#agent-clis)
- [How these differ](#how-these-differ)
- [Contributing](#contributing)

## Runtimes and multiplexers

A server owns the terminals; whatever you look at is a client attaching to it. Close the
client and the work continues.

- [herdrdev/herdr](https://github.com/herdrdev/herdr) - The runtime your coding agents live on. A server holds real terminals open; TUI, CLI and plain SSH all attach to it. Knows whether a pane is blocked, working or done, and exposes an API agents can drive themselves. Rust, Apache-2.0, macOS/Linux/Windows. 37.8k stars.
- [tmux/tmux](https://github.com/tmux/tmux) - The original terminal multiplexer. Keeps processes alive across detach and SSH, with no notion of what an agent is. C, ISC. 49.2k stars.
- [zellij-org/zellij](https://github.com/zellij-org/zellij) - A terminal workspace with batteries included, a plugin system and a friendlier default UX than tmux. Rust, MIT. 35.4k stars.

## Agentic terminals

Terminal emulators in their own right, built with agents in mind rather than layered on top
of an existing terminal.

- [cpracideli/orbit](https://github.com/cpracideli/orbit) - Native Rust terminal workspace (Iced + alacritty_terminal) built around CLI agents (Claude Code, Codex, Gemini, Copilot, OpenCode), with command blocks, live run-flow graphs, Git/LSP editor, and optional E2E-encrypted mobile remote via a separate relay and headless daemon (`orbit-server`). Trades embedded PTY persistence in the desktop binary for running `orbit-server` when 24/7 sessions are needed; no prebuilt macOS binary yet. Rust, MIT, Windows/Linux.
- [hydraterm/hydra-local](https://github.com/hydraterm/hydra-local) - Desktop terminal where a PTY daemon owns the sessions and the grid, so closing the app leaves agents running and reattachment is exact. Reads the session stores Claude Code, Codex, Copilot and Cursor already keep on disk, so prior conversations are listed and resumable on first launch. Remote access dials out rather than using SSH, so a browser or phone works with no inbound port. Rust + wgpu, Apache-2.0, macOS/Linux. 9 stars.
- [wezterm/wezterm](https://github.com/wezterm/wezterm) - GPU-accelerated terminal emulator with its own multiplexer, scriptable in Lua. Not agent-aware, but a common host for agent work. Rust. 28.9k stars.
- [warpdotdev/warp](https://github.com/warpdotdev/warp) - Agentic development environment built as a terminal replacement, with blocks, AI commands and a proprietary core. Rust, AGPL-3.0. 65k stars.

## Manager and dashboard apps

A window that manages agents. Useful for worktrees, diffs and review queues; the agents
usually stop when the app does.

- [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) - Runs many coding agents in parallel containers with diffs and review built in. 27k stars.
- [generalaction/emdash](https://github.com/generalaction/emdash) - Desktop app for running several coding agents across git worktrees. 5.7k stars.
- [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) - Orchestrates parallel Gemini CLI agents across worktrees. 3.7k stars.
- [eneskirca/nodeterm](https://github.com/eneskirca/nodeterm) - Node-based terminal manager for AI coding agents, backed by tmux. TypeScript. 1.8k stars.
- [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) - Terminal session manager for AI coding agents. One TUI for Claude, Gemini and others. Go, MIT. 871 stars.
- [dcouple/Pane](https://github.com/dcouple/Pane) - Terminal-first open-source agent manager for any CLI agent. TypeScript. 454 stars.

## Clients built on other runtimes

Evidence that the runtime model works: these attach to Herdr rather than reimplementing it.

- [AltanS/collie](https://github.com/AltanS/collie) - PWA to manage Herdr on the go, reachable over a tailnet with push notifications. TypeScript, MIT. 937 stars.
- [furkankly/zoetrope](https://github.com/furkankly/zoetrope) - Watch a Claude Code or Codex session as a live flow graph, in your terminal or browser. Rust, MIT. 837 stars.
- [missuo/herdrm](https://github.com/missuo/herdrm) - Native macOS console for Herdr, showing every agent and live terminal across devices. C. 679 stars.
- [persiyanov/herdr-reviewr](https://github.com/persiyanov/herdr-reviewr) - Code review and file viewer sidebar for Herdr. Comment on a diff and send it back to the agent. Rust, MIT. 676 stars.

## Agent CLIs

The agents these tools run.

- [anthropics/claude-code](https://github.com/anthropics/claude-code) - Agentic coding tool that lives in your terminal. 145k stars.
- [openai/codex](https://github.com/openai/codex) - Lightweight coding agent that runs in your terminal. Rust, Apache-2.0. 123k stars.
- [opencode-ai/opencode](https://github.com/opencode-ai/opencode) - AI coding agent built for the terminal, with free models available. 13.7k stars.

## How these differ

The question that sorts this field is what happens to your agents when the thing you are
looking at goes away.

| | Runtime | Agentic terminal | Multiplexer | Manager app |
|---|---|---|---|---|
| Work survives its UI closing | yes, a server owns it | yes, a daemon owns it | yes, detach | usually not |
| Runs inside your existing terminal | yes | no, it is the terminal | yes | no |
| Knows an agent from a shell | yes | yes | no | yes |
| Reach it from elsewhere | SSH, any tty | varies | SSH | some |

No column is better than another. A multiplexer and a terminal app solve real problems and
solve them well. Pick by which trade you want: keeping the terminal you already chose, or
getting a terminal built around agents.

## Contributing

Pull requests welcome. To keep this useful:

- One entry per tool, alphabetical within its section.
- Say what it is and what it trades away, not what it is best at.
- No marketing language, and no claims about another project you have not verified in its
  own documentation.
- Open source preferred; proprietary tools are listed when they are a significant part of
  the landscape, marked as such.

Corrections are especially welcome. If something here misrepresents your project, open an
issue and it will be fixed.

## Licence

[CC0](LICENSE) - public domain.
