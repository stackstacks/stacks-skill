# OpenClaw

## Detection

Check if `openclaw.json` exists in the current working directory, or `command -v openclaw` succeeds.

## Config paths

- **Project config**: `openclaw.json` in the project root — primary configuration file.

## MCP servers

- **Config location**: `openclaw.json` → `mcp.servers` object.
- Each key is a server name with connection details.

## Skills / extensions

OpenClaw does not have a dedicated skills or extensions system. Configuration is driven entirely by `openclaw.json`.

## History / logs

- **Session history**: `.openclaw/history/` in the project root, if present.

### Usage analysis hints

Scan session files for MCP tool call patterns to determine actual usage.
