# skills_for_claude_and_opencode

A small collection of hand-written agent skills (reusable prompt instructions) for Claude Code and OpenCode. The goal is to stop retyping the same prompts in every new session: each folder holds one skill as a Markdown file that the agent can load when it is relevant. Written after going through Anthropic's course on skills - experimental, built by trial and error.

## Skills

| Skill | File | What it does |
|-------|------|--------------|
| `limit` | `limit/SKILL.MD` | "Answer only" mode: the agent replies in plain prose and does not run tools, write files, search the web, spawn subagents or emit code unless the same message explicitly asks for it. Triggered by phrases like "limit", "/limit", "just answer", "no tools". |
| `opencode-memory` | `memory/SKILL.md` | Creates and maintains an `AGENTS.md` project-memory file (OpenCode's equivalent of `CLAUDE.md`) with project overview, structure, commands, key files and a dated changelog of decisions. Includes a template and rules for keeping it under ~100 lines. |
| bug finder / spec review | `bug_finder/SKILLS.md` | A prompt that makes the agent act as a senior architect reviewing a specification document for consistency, completeness, technical correctness, design quality and risk, with a severity (Critical/High/Medium/Low) and suggested fix per finding, plus a prioritised summary. |

## Structure

```
.
├── bug_finder/SKILLS.md
├── limit/SKILL.MD
└── memory/SKILL.md
```

## Usage

Copy (or symlink) a skill folder into a directory your agent scans for skills, for example:

```bash
# Claude Code (personal skills)
mkdir -p ~/.claude/skills
cp -r memory ~/.claude/skills/opencode-memory
```

For OpenCode, place the skill folders wherever your OpenCode setup loads skills from. The `memory` skill itself works with OpenCode out of the box because OpenCode reads `AGENTS.md` at session start.

## Known limitations

- Claude Code expects the file to be named exactly `SKILL.md`. `limit/SKILL.MD` (uppercase extension) and `bug_finder/SKILLS.md` (extra `S`) need renaming to `SKILL.md` to be picked up on case-sensitive file systems.
- `bug_finder/SKILLS.md` has no YAML front matter (`name` / `description`), so it cannot be auto-triggered; use it as a pasted prompt or add front matter.
