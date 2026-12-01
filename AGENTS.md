# binks-agent-orchestrator instructions

This repo houses Rust MCP servers and shared crates. The autonomous Binks Agent that used to live here was extracted to `~/dev/home/binks/` (archived, 2026-04-30).

## Scope

- All work happens within this repo: MCP servers under `mcps/` (one capability each), the shared `common/mcp-common/`, scripts, manifests, docs.
- There is no separate frontend worktree associated with this repo anymore: the previous `binks-chat` frontend was tied to the archived agent.

## Conventions

- Branches: `feat/` (new features), `fix/` (bug fixes), `chore/` (maintenance, docs, dependencies), `refactor/` (restructuring with no behavior change); never commit to `master` directly. Push the branch and open a PR.
- Conventional commits: `type(scope): description`.
- Build and lint one MCP with `cargo build -p <crate-name>` and `cargo clippy -p <crate-name>`; verify the workspace with `cargo build --workspace` and `cargo clippy --workspace -- -D warnings`.

See [README.md](README.md) for the full layout and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the architecture.
