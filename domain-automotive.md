# Automotive

Dealer, service, and recall notes. Not a safety-system repair procedure and not a recall determination.

Install this domain only:

```bash
python3 scripts/install.py --tool claude --domain automotive --dry-run
```

8 skills. The example file is the scenario, the sample data, and the outcome.

| Skill | Produces | Example |
| --- | --- | --- |
| `dealer-launch-check` | launch check | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/dealer-launch-check.md) |
| `dealer-morning-review` | morning note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/dealer-morning-review.md) |
| `fleet-replace-note` | replacement note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/fleet-replace-note.md) |
| `handover-checklist-auto` | handover checklist | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/handover-checklist-auto.md) |
| `parts-backorder-note` | backorder note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/parts-backorder-note.md) |
| `recall-owner-note` | owner note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/recall-owner-note.md) |
| `service-lane-plan` | lane plan | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/service-lane-plan.md) |
| `warranty-file-review` | file review | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/automotive/warranty-file-review.md) |

Format for a new skill in this domain: [Format](Format.md).
