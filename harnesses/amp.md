# Amp

## Detection

Check if `~/.config/amp/` directory exists, or `command -v amp` succeeds.

## Config paths

- **Global settings**: `~/.config/amp/settings.json`
- **Project instructions**: `AMP.md` or `.amp/instructions.md` in project root

## MCP servers

- **Config location**: `~/.config/amp/settings.json` → `mcpServers` or equivalent MCP configuration block.

## Skills

- **Skill directories**: `.amp/skills/` in project root — skill files with instructions.
- **Global skills**: `~/.config/amp/skills/` if present.

## History / logs

- **Session history**: `~/.config/amp/history/` or `~/.config/amp/sessions/`

### Usage analysis hints

Scan session files for MCP tool call patterns and skill invocation references to determine actual usage.
