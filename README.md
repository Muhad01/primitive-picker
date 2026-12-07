# primitive-picker

A [Claude Code](https://claude.com/claude-code) skill that tells you **where a customization belongs** — CLAUDE.md, a skill, a slash command, a subagent, a hook, a settings permission, an MCP server, or a plugin — and then creates the file for you.

## Why

Claude Code has many overlapping extension points, and it is easy to put a rule in the wrong one:

- "Always run tests before committing" written in `CLAUDE.md` — Claude can skip a written rule. A hook cannot be skipped.
- "Never read `.env`" written as an instruction — a `permissions.deny` rule enforces it.
- A 500-line reference pasted into `CLAUDE.md` — it costs context in every session. A skill loads only when needed.

primitive-picker asks what the behaviour needs, picks the smallest primitive that does the job, scaffolds it, and explains the choice in one line.

## What it does

1. **Classifies the need.** Must it always happen? Is it about allowing or blocking a tool? Does it reach an outside system? Is it a short rule or a long procedure? Is it a big side task? Is it for sharing?
2. **Picks the scope.** Personal (`~/.claude/`), shared with the project (`.claude/`, `CLAUDE.md`), or project-only for you (`settings.local.json`, `CLAUDE.local.md`).
3. **Scaffolds the file**, with a way to test it.
4. **Explains the choice:** `Chose <primitive> because <need>. Not <runner-up> because <reason>.`
5. **Catches common mistakes**, such as vague skill descriptions, rules duplicated in two places, or a subagent for a 2-step task.

## Install

Personal (all your projects):

```bash
git clone https://github.com/Muhad01/primitive-picker.git ~/.claude/skills/primitive-picker
```

One project only (shared with your team through git):

```bash
git clone https://github.com/Muhad01/primitive-picker.git .claude/skills/primitive-picker
```

On Windows, `~` is `%USERPROFILE%`, for example `C:\Users\<you>\.claude\skills\primitive-picker`.

Restart Claude Code after installing.

## Usage

Type `/primitive-picker`, or ask in plain words. The skill triggers on requests like:

- "Should this be a skill or a hook?"
- "What's the difference between skills, hooks, plugins, agents and CLAUDE.md?"
- "How do I make Claude automatically format files after every edit?"
- "How do I give Claude access to our Postgres database?"
- "How do I share my Claude setup with my team?"

### Example

> **You:** I want Claude to run prettier every time it edits a file.
>
> **Claude:** Chose a `PostToolUse` hook because formatting must run after every edit. Not CLAUDE.md, because Claude can skip a written rule.
> *(adds the hook to `.claude/settings.json` and tells you how to check it with `/hooks`)*

## Decision table

| The need | Primitive |
|---|---|
| Must happen every time, no exceptions | Hook |
| Allow or block a tool without prompting | Settings permission |
| Reach an outside system (API, DB, SaaS) | MCP server |
| Short rule for almost every task | CLAUDE.md |
| Procedure needed only for some tasks | Skill |
| Triggered by typing `/name` | Skill (slash command) |
| Big side task, keep main chat clean | Subagent |
| Bundle several of these for others | Plugin |

## Files

- `SKILL.md` — the skill itself (instructions Claude follows).
- `README.md` — this file.

## Note

Claude Code changes often. If an event name or file path in the skill looks outdated, the skill tells Claude to check the current [Claude Code docs](https://docs.claude.com/en/docs/claude-code) first. Issues and pull requests are welcome.
