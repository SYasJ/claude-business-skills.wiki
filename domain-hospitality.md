# Hospitality

Service recovery and shift briefs for hotels and restaurants, inside policy.

Install this domain only:

```bash
python3 scripts/install.py --tool claude --domain hospitality --dry-run
```

3 skills. The example file is the scenario, the sample data, and the outcome.

| Skill | Produces | Example |
| --- | --- | --- |
| `event-run-of-show` | event run of show | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/hospitality/event-run-of-show.md) |
| `guest-recovery` | guest recovery note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/hospitality/guest-recovery.md) |
| `shift-brief-hospitality` | shift brief | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/hospitality/shift-brief-hospitality.md) |

Format for a new skill in this domain: [Format](Format.md).
