# Pi Agent

## Detection

Check if `command -v pi` succeeds.

## Config paths

- **Global config**: `~/.pi/agent/config.json` or `~/.pi/config.json`
- **Project instructions**: `PI.md` or `.pi/instructions.md` in project root

## MCP servers

Pi Agent does not have built-in MCP server configuration. It may share MCP configuration with Claude Code if both are installed.

## Skills

- **Pi-native skills**: `~/.pi/agent/skills/` — skill directories with instruction files.
- **Shared skills**: Pi Agent can read skills from `~/.claude/skills/` if Claude Code is also installed.

Read any skill files found in these directories and extract name/description.

## History / logs

- **Session history**: `~/.pi/agent/history/` or `~/.pi/history/`

### Usage analysis hints

Scan session files for skill invocation references to determine actual usage.
