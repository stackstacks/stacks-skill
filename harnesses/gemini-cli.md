# Gemini CLI

## Detection

Check if `~/.gemini/` directory exists, or `command -v gemini` succeeds.

## Config paths

- **Global settings**: `~/.gemini/settings.json`
- **Project instructions**: `GEMINI.md` in project root

## MCP servers

- **Config location**: `~/.gemini/settings.json` → top-level `mcpServers` object.
- Same key/value format: server name → `command`, `args`, `env`.

## Extensions

- **Extension directories**: `~/.gemini/extensions/*/gemini-extension.json` — each file describes an extension with metadata.

Read each `gemini-extension.json` for name and description.

## History / logs

- **Session history**: `~/.gemini/history/` — past session transcripts.

### Usage analysis hints

Scan session transcript files for MCP tool call patterns and extension references to determine actual usage.
