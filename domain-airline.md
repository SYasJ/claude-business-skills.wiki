# Airline operations

Irregular operations, delays, and station notes. Not a way around duty limits or a maintenance release.

Install this domain only:

```bash
python3 scripts/install.py --tool claude --domain airline --dry-run
```

8 skills. The example file is the scenario, the sample data, and the outcome.

| Skill | Produces | Example |
| --- | --- | --- |
| `baggage-irregularity` | bag note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/baggage-irregularity.md) |
| `crew-duty-limit` | duty check | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/crew-duty-limit.md) |
| `delay-message` | passenger message | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/delay-message.md) |
| `disruption-message` | disruption note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/disruption-message.md) |
| `irrops-brief` | ops brief | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/irrops-brief.md) |
| `route-result-note` | route note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/route-result-note.md) |
| `station-open-check` | open check | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/station-open-check.md) |
| `station-turn-note` | turn note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/airline/station-turn-note.md) |

Format for a new skill in this domain: [Format](Format.md).
