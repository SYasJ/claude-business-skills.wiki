Welcome to the claude-practice-skills wiki!

# Practice Skills wiki

Claude Code skills for business work, written by Yasir Jilani. 587 skills, 48 domains, each one a `SKILL.md` folder in the Agent Skills format.

This is the GitHub wiki for the code repository. It is not an Anthropic product.

## Start here

- [Install](Install.md) — copy one domain onto your machine, or add the marketplace
- [Format](Format.md) — folder, `SKILL.md`, and the example file
- [Naming](Naming.md) — what to call a skill
- [Examples](Examples.md) — scenario, sample data, outcome
- [Domains](Domains.md) — every skill, by practice

## What a skill is

```text
plugins/finance/skills/cash-flow-forecast/SKILL.md
```

Claude reads the description at startup. It loads the body only when the task matches. Install `finance`, not all 587, unless you mean to.

## Publish these pages as the GitHub wiki

GitHub wikis are a separate repository. These files are the pages.

1. On GitHub, open the repository → Settings → General → Features → turn Wikis on.
2. Open the Wiki tab and create the first page. GitHub will not create the wiki git repo until that page exists.
3. Clone it: `git clone https://github.com/YOUR_USER/claude-practice-skills.wiki.git`
4. Copy every file in this `wiki/` folder into that clone, including `_Sidebar.md` and `_Footer.md`.
5. Commit and push.

The Home page of the wiki is this file. The sidebar is `_Sidebar.md`.
