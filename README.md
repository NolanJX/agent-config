# agent-config

My personal configs for agent CLIs.

- `antigravity-cli/` — Antigravity CLI
- `claude-code/` — Claude Code, migrated from [claude-code-config](https://github.com/NolanJX/claude-code-config)
- `cursor-cli/` — Cursor CLI, migrated from [cursor-cli-config](https://github.com/NolanJX/cursor-cli-config)

## AGENTS.md

The `◈ ` response prefix acts as a canary: if it disappears, the agent has likely lost context.

## Skills

My skills live in [agent-skills](https://github.com/NolanJX/agent-skills).

## Plugins

Reference docs:

- Antigravity CLI — [Build plugins](https://antigravity.google/docs/build-plugins/)

## Permissions

Reference docs:

- Antigravity CLI — [Permissions](https://antigravity.google/docs/permissions/)
- Claude Code — [Configure permissions](https://code.claude.com/docs/en/permissions)

Cursor CLI `approvalMode`: `allowlist`, `auto-review`, `unrestricted` — prefer `unrestricted` in dev containers.
