# Codex (OpenAI Codex CLI)

## Detection

Check if `~/.codex/` directory exists, or `command -v codex` succeeds.

## Config paths

- **Global config**: `~/.codex/config.toml`
- **Project instructions**: `AGENTS.md` (in project root), `codex.md`

## MCP servers

- **Config location**: `~/.codex/config.toml` → `[mcp_servers.*]` sections.
- Each section key is the server name. Fields include `command`, `args`, `env`.

Example:
```toml
[mcp_servers.my-server]
command = "npx"
args = ["-y", "@some/mcp-server"]
```

## Skills / extensions

Codex does not have a dedicated skills system. It uses MCP tools directly and follows instructions in `AGENTS.md`.

## History / logs

- **Session history**: `~/.codex/history/` — past session data.

### Usage analysis hints

Scan session files for MCP tool call patterns to determine which configured servers are actually used.
