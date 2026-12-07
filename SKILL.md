---
name: primitive-picker
description: Decide which Claude Code extension to use — CLAUDE.md, skill, slash command, subagent, hook, MCP server, plugin, or settings permission — then scaffold it. Use when the user asks "should this be a skill or a hook", "what's the difference between skills, hooks, plugins, agents and CLAUDE.md", "how do I make Claude always/automatically do X", "how do I give Claude access to X", "how do I share my setup with my team", or wants to customize Claude Code and is not sure where it goes.
---

# Primitive Picker

Problem: Claude Code has many overlapping extension points. Users put rules in the wrong place: a "must always run" check written as a skill (Claude may skip it), or a 500-line reference dumped into CLAUDE.md (bloats every session).
Fix: ask what the behaviour needs, map it to one primitive, scaffold the file, and explain the choice in one line.

## Step 1: Classify the need

Ask only the questions the request does not already answer.

| Question | If yes, go to |
|---|---|
| Must it happen **every time**, with no exceptions, even if Claude "forgets"? | Hook |
| Is it about **allowing or blocking** a tool/command without a prompt? | Settings permission |
| Does Claude need to **reach an outside system** (API, database, SaaS app)? | MCP server |
| Is it a **short fact or rule** that applies to almost every task in this project? | CLAUDE.md |
| Is it a **procedure or know-how** needed only for some tasks? | Skill |
| Does the user want to **trigger it by typing** `/name`? | Skill (invoked as slash command) |
| Is it a **big side task** whose file reads should stay out of the main chat (search, review, research)? | Subagent |
| Must several of the above be **shared or installed as one unit** across projects or a team? | Plugin |

Rules of thumb:
- Deterministic beats instructed. If skipping it once causes harm (formatting, secrets check, tests before commit), use a hook, not text.
- CLAUDE.md costs context on every session. Keep it under ~200 lines. Move long how-to material to a skill.
- A skill loads only its `description` until needed. Write the description with the exact words users say.
- Prefer the smallest primitive. Do not build a plugin for one skill used by one person.

## Step 2: Pick scope

- Personal, all projects: `~/.claude/...`
- This project, shared via git: `<repo>/.claude/...` and `<repo>/CLAUDE.md`
- This project, only me: `<repo>/.claude/settings.local.json`, `<repo>/CLAUDE.local.md`

## Step 3: Scaffold

Write the file. Then show the user its path and how to test it.

### CLAUDE.md
```markdown
# Project rules
- Package manager: pnpm. Never use npm or yarn.
- Run `pnpm test` before saying a task is done.
```
Test: start a new session and ask "what package manager do we use?"

### Skill — `.claude/skills/<name>/SKILL.md`
```markdown
---
name: <kebab-case-name>
description: <what it does>. Use when the user says "<phrase 1>", "<phrase 2>", or <situation>.
---

# <Title>
<steps, rules, one good example and one bad example>
```
Long reference material goes in sibling files (`reference.md`, `scripts/`) that SKILL.md points to.
Test: type `/<name>`, then try a natural request that should trigger it without the slash.

### Subagent — `.claude/agents/<name>.md`
```markdown
---
name: <name>
description: <when the main agent should delegate to it>
tools: Read, Grep, Glob
---

<system prompt: role, scope, exact output format to return>
```
Test: ask for the task and check the agent was used (`/agents` lists it).

### Hook — in `.claude/settings.json`
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "npx prettier --write \"$CLAUDE_PROJECT_DIR\"" }]
      }
    ]
  }
}
```
Common events: `PreToolUse` (can block a tool call), `PostToolUse`, `UserPromptSubmit`, `SessionStart`, `Stop`, `PreCompact`.
A hook command gets event JSON on stdin. Exit code 2 blocks the action and sends stderr back to Claude.
Test: do the triggering action and confirm the command ran. Use `/hooks` to inspect.

### Settings permission — in `.claude/settings.json`
```json
{
  "permissions": {
    "allow": ["Bash(npm run test:*)"],
    "deny": ["Read(./.env)", "Read(./secrets/**)"]
  }
}
```

### MCP server — `.mcp.json` in the repo root, or `claude mcp add`
```bash
claude mcp add <name> -- <command> <args>
```
Test: `/mcp` shows the server as connected.

### Plugin — only when bundling for others
```
my-plugin/
  .claude-plugin/plugin.json   # {"name": "my-plugin", "version": "0.1.0", "description": "..."}
  skills/<name>/SKILL.md
  agents/<name>.md
  hooks/hooks.json
```

## Step 4: Explain in one line

Format: `Chose <primitive> because <need>. Not <runner-up> because <reason>.`

Example: "Chose a PostToolUse hook because formatting must run after every edit. Not CLAUDE.md, because Claude can skip a written rule."

## Common mistakes to catch

- "Always run tests before commit" written in CLAUDE.md. Suggest a `PreToolUse` hook on `Bash(git commit:*)`.
- Secrets protection written as an instruction. Use `permissions.deny`.
- A skill with a vague description ("helps with code"). Rewrite it with trigger phrases.
- A subagent for a 2-step task. Do it inline.
- Rules copied into both CLAUDE.md and a skill. Keep one source.

If a detail here may be outdated (event names, file paths), check the current Claude Code docs before scaffolding. Prefer the docs over this file.
