# Energy and utilities operations

Outage communication and work planning. Not a permit and not a bypass of isolation rules.

Install this domain only:

```bash
python3 scripts/install.py --tool claude --domain energy --dry-run
```

8 skills. The example file is the scenario, the sample data, and the outcome.

| Skill | Produces | Example |
| --- | --- | --- |
| `asset-maintenance-priority` | maintenance priority | [example](../examples/by-skill/energy/asset-maintenance-priority.md) |
| `curtailment-note` | curtailment note | [example](../examples/by-skill/energy/curtailment-note.md) |
| `demand-response-offer` | offer note | [example](../examples/by-skill/energy/demand-response-offer.md) |
| `grid-connection-brief` | connection brief | [example](../examples/by-skill/energy/grid-connection-brief.md) |
| `isolation-work-plan` | isolation plan review | [example](../examples/by-skill/energy/isolation-work-plan.md) |
| `outage-communication` | outage message | [example](../examples/by-skill/energy/outage-communication.md) |
| `tariff-change-note` | tariff note | [example](../examples/by-skill/energy/tariff-change-note.md) |
| `utility-bill-check` | bill check | [example](../examples/by-skill/energy/utility-bill-check.md) |

Format for a new skill in this domain: [Format](Format.md).
