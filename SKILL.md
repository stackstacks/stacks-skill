---
name: stacks-skill
description: "Export your AI coding environment as a StackStacks repo. Scans installed harnesses (Claude Code, Cursor, Codex, Gemini CLI, Amp, Pi Agent, OpenClaw) for MCP servers, skills, plugins, and extensions, then generates a natural-prose SKILL.md describing the desired end state. Use when the user wants to export, create, or share their dev stack."
---

# Export Stack

You are running the StackStacks export skill. This skill scans the user's AI coding environment across multiple harnesses (Claude Code, Codex, Cursor, Gemini CLI, Amp, Pi Agent, OpenClaw), interviews them about what to include, and generates a ready-to-publish StackStacks repo.

A Stack is **instructions to an agent describing a desired end state** — what tools, MCP servers, skills, and configurations should be present. The interpreting agent figures out how to get there.

Execute the phases below in order. Do NOT skip phases or combine them.

---

## Phase 0: Inform and scope (conversational — ask before scanning)

Before doing any scanning, tell the user:

> "This skill will create a new StackStacks export by reading your local config files and generating output files. It does **not** make any outside requests — no network calls, no publishing, no GitHub API usage. Everything stays local. You'll review the result and decide what to do with it."

Then ask the user how they'd like to scope the scan:

- **Full system scan** (default) — scan all detected AI coding harnesses across the system (`~/.claude`, `~/.codex`, `~/.gemini`, etc.)
- **Focus on a specific harness** — e.g. "just Claude Code", "just Gemini CLI"
- **Focus on a specific directory** — e.g. scan only a project directory for `.mcp.json`, `.claude/`, etc.
- **Manual entry** — skip scanning entirely and just describe the stack by hand

Wait for the user's answer before proceeding to Phase 1. Use their choice to narrow the scope of discovery accordingly. If they pick a specific harness, only load and check that harness reference file. If they pick a directory, only look for harness configs within that directory tree.

---

## Phase 1: Discovery (silent — no user interaction)

Scan the user's environment (within the scope chosen in Phase 0) for AI coding harnesses and their components. Focus exclusively on AI-related tools and workflows — do NOT probe editors, shells, non-AI CLI tools, or general-purpose utilities.

### 1a. Load harness reference files

Read every `.md` file in the `harnesses/` directory co-located with this skill. Each file describes one AI coding harness: how to detect it, where its config lives, where MCP servers are defined, and where skills/extensions/plugins are stored.

### 1b. Detect installed harnesses

For each harness reference file, run the detection check described in that file. If the harness is not installed, skip it entirely and move on. Do not mention skipped harnesses to the user.

### 1c. Extract components from installed harnesses

For each detected harness, follow the reference file instructions to extract:

- **MCP servers**: Read the config file(s) listed in the reference. Extract server names, commands, args. Infer GitHub repos from npm package names, GitHub URLs in args, or binary paths.
- **Skills**: Read skill directories listed in the reference. Extract name and description from frontmatter or metadata files.
- **Plugins**: Read plugin manifests listed in the reference. Extract name, description, and repository.
- **Extensions**: Read extension metadata files listed in the reference.
- **Hooks / custom commands**: Note any custom hooks or slash commands configured.

If a path doesn't exist, skip it silently.

### 1d. Deduplicate and merge

Build a unified component list across all detected harnesses. Each component has:
- `name` — human-readable name
- `type` — one of: `mcp-server`, `skill`, `plugin`, `extension`, `hook`
- `source_harness` — which harness(es) it was found in
- `repo` — GitHub org/name if known, else null
- `description` — what it does
- `config` — the raw configuration (e.g. the MCP server JSON block)

Deduplicate components that appear in multiple harnesses (e.g. an MCP server configured in both Claude Code and Cursor). Keep the richest config.

Sort by type, then name.

---

## Phase 2: Interview (conversational — 4 question groups)

Present the discovery results and ask the user 4 groups of questions. Wait for each answer before proceeding.

### Question Group 1: Usage analysis (optional)

Before presenting findings, ask the user:

- "I found N components across M harnesses. Would you like me to do a deep search of your session history to see which tools you actually use? This takes a bit longer but helps separate the signal from the noise."

If the user says yes:

- For each detected harness, check the history/logs paths described in its reference file.
- Scan session transcripts for evidence of actual tool usage — MCP tool calls, skill invocations, plugin references.
- Build a usage frequency map: which components appear in real sessions vs. just sitting in config.
- Annotate each component in the list with a usage indicator (e.g. "frequently used", "occasionally used", "configured but never used", "unknown").

If the user says no, skip this and move on. All components keep a neutral "unknown" usage status.

### Question Group 2: Stack identity + findings review

Present findings grouped by harness. For each detected harness, list the components found. If usage analysis was performed, include usage indicators next to each component. Then ask:

- "What would you like to name this stack?" — suggest a name based on what was found
- "Give it a short description (1-2 sentences)"

### Question Group 3: Component selection

Show the full component list. Ask:

- "Which of these should be included? I'll include all by default."
- "Anything missing you'd like to add manually?" — let the user type name + description + optional repo

### Question Group 4: Output destination

Ask:
- "Where should I create the stack?"
  - Option A: `./stack-{name}/` in the current directory (default)
  - Option B: A specific path (let user type)
  - Option C: Create a GitHub repo (only offer if `gh` CLI is available)

Tags are auto-generated from the included components — do not ask about tags separately.

---

## Phase 3: Generation

### 3a. Generate tags

Auto-generate 3-6 tags from the included components. Use the component types, harness names, and domains (e.g. `mcp`, `claude-code`, `codex`, `web-dev`).

### 3b. Generate SKILL.md (the stack itself)

Write a **natural-prose SKILL.md** that describes the desired end state. This is NOT a rigid template — write it as clear instructions that any AI agent could read and act on.

The SKILL.md should:

0. open with skill required metadata.  include name, description, and tags name must match directory name

1. **Open with a description** — what this stack is for, who it's for, what kind of work it supports.

2. **Describe the desired end state** in plain prose, organized by component type. For each component:
   - What it is and what it does
   - Where it should be configured (which harness config files)
   - The exact configuration block if applicable (e.g. MCP server JSON)
   - The repo URL if known

   Example tone: "This stack expects the filesystem MCP server to be available. In Claude Code, add it to `~/.claude/settings.json` under `mcpServers`. In Cursor, add it to `.cursor/mcp.json`. The server is provided by `@anthropic/mcp-server-filesystem` and needs read access to the project directory."

3. **List skills and plugins** that should be installed — where to find them, how to install them.

4. **End with a verification section** — how to confirm everything is working. Keep this short and practical.

5. **Include tags at the bottom**: `` `tag1` `tag2` `tag3` ``

Do NOT use:
- Numbered step-by-step install instructions (the agent figures that out)
- Star counts or GitHub badges
- Rigid section templates
- Prerequisites lists (the agent handles dependency resolution)

### 3c. Generate README.md

Write a short README.md for GitHub discoverability:

```markdown
# {Stack Name}

> {Short description}

{1-2 paragraphs about what this stack provides and who it's for.}

## What's Included

{Bulleted list of components with repo links where available.}

## Usage

To install this stack, give your AI coding agent the contents of `SKILL.md` — it describes the desired end state and the agent will figure out how to get there.

Works with: Claude Code, Codex, Cursor, Gemini CLI, Amp, and other AI coding agents.

## Tags

`tag1` `tag2` `tag3`

---

*Generated by [StackStacks](https://stackstacks.sh)*
```

### 3d. Write files

- Create the output directory if it doesn't exist
- If the output directory already exists and contains files, ask the user: overwrite, choose a different name, or cancel
- Write `README.md` and `SKILL.md` to the output directory



### 3f. Report results

Print a summary:
- Stack name
- Number of components included
- Harnesses represented
- Output path
- GitHub repo URL (if created)
- Remind user they can edit the files and publish to https://stackstacks.sh
