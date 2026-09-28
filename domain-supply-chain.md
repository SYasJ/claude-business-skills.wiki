# Supply chain

Demand, inventory, suppliers, and shortages using the user's own lead times.

Install this domain only:

```bash
python3 scripts/install.py --tool claude --domain supply-chain --dry-run
```

17 skills. The example file is the scenario, the sample data, and the outcome.

| Skill | Produces | Example |
| --- | --- | --- |
| `customs-packet-check` | packet check | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/customs-packet-check.md) |
| `demand-plan-review` | demand plan review | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/demand-plan-review.md) |
| `dock-exception-note` | dock note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/dock-exception-note.md) |
| `inventory-policy` | inventory policy note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/inventory-policy.md) |
| `landed-cost` | landed cost note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/landed-cost.md) |
| `lead-time-review` | lead-time note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/lead-time-review.md) |
| `logistics-exception` | logistics exception note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/logistics-exception.md) |
| `otif-review` | OTIF note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/otif-review.md) |
| `purchase-order-control` | PO control review | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/purchase-order-control.md) |
| `returns-process` | returns process | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/returns-process.md) |
| `s-and-op` | S&OP brief | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/s-and-op.md) |
| `safety-stock` | safety stock review | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/safety-stock.md) |
| `shortage-playbook` | shortage playbook | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/shortage-playbook.md) |
| `sku-cut-review` | cut list | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/sku-cut-review.md) |
| `supplier-onboarding` | supplier onboarding checklist | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/supplier-onboarding.md) |
| `supplier-risk-note` | risk note | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/supplier-risk-note.md) |
| `supplier-scorecard` | supplier scorecard | [example](https://github.com/SYasJ/claude-practice-skills/blob/main/examples/by-skill/supply-chain/supplier-scorecard.md) |

Format for a new skill in this domain: [Format](Format.md).
