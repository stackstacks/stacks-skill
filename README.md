# export-stack

> Export your AI coding environment as a StackStacks repo — across all your harnesses.

This skill scans your AI coding harnesses (Claude Code, Codex, Cursor, Gemini CLI, Amp, Pi Agent, OpenClaw) for MCP servers, skills, plugins, and extensions, then generates a [StackStacks](https://stackstacks.sh) repo that describes the desired end state of your setup.

A Stack is **instructions to an agent describing a desired end state** — not step-by-step install commands. The agent reading the stack figures out how to get there.

## What it does

1. **Discovers** your AI tools — reads harness reference files in `harnesses/`, detects which harnesses are installed, extracts MCP servers, skills, plugins, and extensions from each
2. **Interviews** you — name your stack, select which components to include, choose output location
3. **Generates** a natural-prose `SKILL.md` (desired end state for agents) and a `README.md` (for humans on GitHub)

## Harness reference files

The `harnesses/` directory contains one reference file per supported AI coding harness:

| File | Harness | What it finds |
|---|---|---|
| `claude-code.md` | Claude Code | MCP servers, skills, plugins, hooks |
| `codex.md` | OpenAI Codex CLI | MCP servers |
| `pi-agent.md` | Pi Agent | Skills (shared with Claude Code) |
| `cursor.md` | Cursor | MCP servers, rules |
| `gemini-cli.md` | Gemini CLI | MCP servers, extensions |
| `amp.md` | Amp | MCP servers, skills |
| `openclaw.md` | OpenClaw | MCP servers |

Each file tells the discovery phase where to look — detection method, config paths, MCP server format, and skill/plugin locations. To add support for a new harness, create a new `.md` file in `harnesses/`.

## Install

Symlink or copy this skill into your Claude Code skills directory:

```bash
# Option A: Symlink (recommended — stays up to date)
ln -s /path/to/stacks-skill ~/.claude/skills/export-stack

# Option B: Copy
cp -r /path/to/stacks-skill ~/.claude/skills/export-stack
```

## Usage

Start a Claude Code session and say any of:

- "export my stack"
- "create a stack"
- "share my dev setup"
- "generate a stackstacks repo"
- "stackstacks export"

Claude will scan your installed harnesses, walk you through a short interview, and output a stack repo with natural-prose instructions.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- `gh` CLI (optional — enables GitHub repo creation)

## License

MIT
