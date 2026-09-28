# Transport and logistics operations

Dispatch and exception handling that follow the safety rules the user states.

Install this domain only:

```bash
python3 scripts/install.py --tool claude --domain transport --dry-run
```

3 skills. The example file is the scenario, the sample data, and the outcome.

| Skill | Produces | Example |
| --- | --- | --- |
| `delivery-exception` | delivery exception | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/transport/delivery-exception.md) |
| `dispatch-plan` | dispatch plan | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/transport/dispatch-plan.md) |
| `fleet-safety-review` | fleet safety review | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/transport/fleet-safety-review.md) |

Format for a new skill in this domain: [Format](Format.md).
