# Claude Code Business Skills

601 Claude Code Agent Skills for business work, across 48 domains. Written by Yasir Jilani.

Each skill is a folder containing a `SKILL.md` file in the Agent Skills format. Claude reads the short description at startup and loads the full body only when your task matches it.

This is the documentation wiki. The code lives at [SYasJ/claude-business-skills](https://github.com/SYasJ/claude-business-skills). It is an independent library, not an Anthropic product.

## Start here

| Page | What it covers |
| --- | --- |
| [Install](Install) | Copy one domain onto your machine, or add the marketplace |
| [Format](Format) | The folder layout, `SKILL.md` frontmatter, and the example file |
| [Naming](Naming) | What to call a skill so Claude loads it at the right moment |
| [Examples](Examples) | The scenario / sample data / outcome standard every example meets |
| [Domains](Domains) | All 601 skills, grouped by practice |

## Install in 30 seconds

```bash
git clone https://github.com/SYasJ/claude-business-skills.git
cd claude-business-skills
python3 scripts/install.py --tool claude --domain finance
```

That copies the 23 finance skills to `~/.claude/skills/`. No network call, no API key, no telemetry — the installer verifies a checksum manifest and copies files.

Preview before you install:

```bash
python3 scripts/install.py --tool claude --domain finance --dry-run
```

See [Install](Install) for Cursor, Gemini CLI, Codex, Windsurf, OpenCode, and local models.

## What a skill looks like

```text
plugins/finance/skills/cash-flow-forecast/
└── SKILL.md
```

Install the domain you need, not all 601. Every installed description costs context at startup, so `--domain all` is a deliberate choice rather than a default.

## Why the guardrails

Skills in regulated domains — finance, legal, HR, medical, tax — instruct Claude to draft for a qualified human rather than self-sign, to use only the data you supplied, and to state what is missing instead of filling the gap.

A worked example: ask for a bank reconciliation and the skill shows the unexplained difference rather than plugging it to zero, and flags deposits older than your threshold as decisions rather than carrying them forward again.

This library does not provide legal, tax, medical, or investment advice.

## License

MIT. Copyright 2026 Yasir Jilani.
