# Cursor

## Detection

Check if `~/.cursor/` directory exists.

## Config paths

- **Global settings**: `~/.cursor/settings.json`
- **Project rules**: `.cursor/rules/` directory — markdown files with instructions.
- **Legacy project rules**: `.cursorrules` file in project root.

## MCP servers

- **Global**: `~/.cursor/mcp.json` → `mcpServers` object. Same key/value format as Claude Code (server name → `command`, `args`, `env`).
- **Project**: `.cursor/mcp.json` in project root → same structure.

## Skills / extensions

Cursor does not have a skills system. It uses:
- **Rules**: `.cursor/rules/*.md` — instruction files that guide agent behavior.
- **VS Code extensions**: Inherited from VS Code if migrated. Extension list in `~/.cursor/extensions/`.

## History / logs

- **Composer history**: `~/.cursor/User/workspaceStorage/*/state.vscdb` — SQLite databases with conversation history.

### Usage analysis hints

Cursor stores composer conversations in SQLite. Look for tool call references to MCP server names within conversation data. This may require `sqlite3` to query — if unavailable, skip Cursor usage analysis.
