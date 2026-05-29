# Start With WHY — Golden Circle Narrative (Claude Skill)

A public [Claude Agent Skill](https://docs.claude.com/en/docs/claude-code/skills)
that applies Simon Sinek's **"Start With Why"** Golden Circle framework
(**WHY → HOW → WHAT**) to draft, structure, and pressure-test any business
narrative — pitches, investor stories, positioning and brand statements, About
pages, sales and outreach copy, recruiting messages, keynotes, and product
stories.

The skill is defined in [`SKILL.md`](SKILL.md).

## What it does

People don't buy *what* you do, they buy *why* you do it. This skill turns that
idea into a repeatable method:

- Forces the **WHY → HOW → WHAT** order instead of leading with features.
- Applies the **three tests** (clarity of WHY, discipline of HOW, consistency of WHAT).
- Uses the **Celery Test** to cut anything that doesn't prove the WHY.
- Aims the message at believers and early adopters, not the skeptical majority.
- Ships a ready-to-use **output template** (WHY / HOW / WHAT / CTA).

## Install

This skill works with **Claude Code** and any tool that loads Agent Skills.

### Option A — install just this skill (recommended)

Clone the repo straight into your skills folder so the folder name matches the
skill:

```bash
# Personal (available in every project)
git clone https://github.com/FSTDB/Claude-skill_Start_with_WHY_SS.git \
  ~/.claude/skills/golden-circle-narrative

# …or project-scoped (shared with a repo's collaborators)
git clone https://github.com/FSTDB/Claude-skill_Start_with_WHY_SS.git \
  .claude/skills/golden-circle-narrative
```

On Windows (PowerShell):

```powershell
git clone https://github.com/FSTDB/Claude-skill_Start_with_WHY_SS.git `
  "$env:USERPROFILE\.claude\skills\golden-circle-narrative"
```

### Option B — copy the file manually

Download [`SKILL.md`](SKILL.md) and place it at
`~/.claude/skills/golden-circle-narrative/SKILL.md`.

Restart Claude Code (or reload skills) and the skill becomes available.

## Use

The skill triggers automatically when you ask for things like:

- "Draft the pitch for …"
- "Help me position …" / "Write our messaging"
- "Tell the story of …" / "Make this more compelling"

Or invoke it directly: `/golden-circle-narrative`.

## Credits

Framework: Simon Sinek, *Start With Why* (the Golden Circle). This skill is an
independent application of that framework and is not affiliated with or endorsed
by Simon Sinek.
