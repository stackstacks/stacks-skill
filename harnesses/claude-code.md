# Claude Code

## Detection

Check if `~/.claude/` directory exists.

## Config paths

- **Global settings**: `~/.claude/settings.json`
- **Project settings**: `.claude/settings.json` (in project root)
- **Global instructions**: `~/.claude/CLAUDE.md`
- **Project instructions**: `CLAUDE.md` (in project root), `.claude/CLAUDE.md`

## MCP servers

- **Global**: `~/.claude/settings.json` → top-level `mcpServers` object. Each key is a server name; value has `command`, `args`, and optional `env`.
- **Project**: `.mcp.json` in the project root → same `mcpServers` structure.

Extract each server name and its config. Infer the GitHub repo from:
- npm package names in `args` (e.g. `@anthropic/mcp-server-foo` → look up on npm)
- GitHub URLs in `args`
- Binary paths containing org/repo patterns

## Skills

- **Global**: `~/.claude/skills/*/SKILL.md` — each subdirectory is a skill. Read the YAML frontmatter for `name` and `description`.
- **Project**: `.claude/skills/*/SKILL.md` — same structure, project-scoped.

## Plugins

- **Installed plugins**: `~/.claude/installed_plugins.json` — JSON array of plugin objects with `name`, `description`, `repository`.
- **Plugin directories**: `~/.claude/plugins/*/plugin.json` — each has `name`, `description`, `repository`.

## History / logs

- **Session transcripts**: `~/.claude/projects/*/` — JSONL files per session. Each line is a JSON object. Look for tool-use messages where the tool name matches an MCP server tool (format: `mcp__<server>__<tool>`), skill invocations, and plugin references.
- **Command history**: `~/.claude/commands/` — custom slash commands.

### Usage analysis hints

When scanning transcripts for usage evidence:
- MCP tool calls appear as `"type": "tool_use"` with tool names prefixed by `mcp__<server-name>__`
- Skill invocations reference the skill name in the message content or tool calls
- Scan the most recent 10-20 transcript files per project for a representative sample — don't try to read everything
