# Codex Plugin Wrapper

This directory exists for Codex marketplace discovery.

Current Codex plugin discovery expects marketplace entries to point at a plugin
root under `./plugins/<plugin-name>`. The repository also keeps shared
Token Optimizer skill sources at the repo-root `skills/` directory for Claude,
OpenCode, OpenClaw, and documentation compatibility.

The `skills/` directory here is intentionally duplicated from the repo-root
`skills/` directory. A symlink works for marketplace listing, but Codex's
installed plugin cache does not copy the symlinked skill directory, leaving the
installed plugin without skills. Keep both skill trees in sync until Codex
supports root plugin sources or follows plugin-root skill symlinks during
installation.
