# Examples

Every skill has one example file:

```text
examples/by-skill/<domain>/<skill-name>.md
```

The file has four parts. Nothing else.

1. What this is for
2. Scenario
3. Example data
4. Example outcome

Example data is the file a person would hand over. The outcome is the document they would send. It is not a sentence that describes the document.

## A complete example

Skill: `cash-flow-forecast`

**What this is for.** Build a 13-week cash forecast from collections and commitments, not from booked revenue.

**Scenario.** Mara Chen runs Northline Studio in Calgary. On 14 September 2026 she asks whether two producers can start next month without missing payroll. She will not finish a week under 40,000 CAD. Harbor & Co owes 90,000 and usually pays 20 days late. That money is not in the bank.

**Example data**

```text
opening cash: 180000 CAD, operating account, 14 Sep 2026
payroll: 70000 on the 1st and the 15th
rent: 12000 due in week 3
receivable: Harbor & Co, 90000, usually 20 days late
buffer: 40000
proposed hires: 2 producers, 8500 each per month, start week 5
```

**Example outcome**

Decision: do not send the offers. Week 3 closes at 19,600, under the buffer, before Harbor pays.

| Week | Opening | In | Out | Closing | Vs 40,000 |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | 180,000 | 0 | 70,000 | 110,000 | above |
| 3 | 101,600 | 0 | 82,000 | 19,600 | below |

The 90,000 is a collection, not revenue. The hires are not in the table.

The full file in the repository is [the cash example](https://github.com/SYasJ/claude-business-skills/blob/main/examples/by-skill/finance/cash-flow-forecast.md). The index of all 601 files is [examples/INDEX.md](https://github.com/SYasJ/claude-business-skills/blob/main/examples/INDEX.md).

## What to reject

Reject an example that only says "a note that records the shortage." Show the 32 boxes and the 8 missing. Reject invented metrics, copied scripts, and figures the scenario did not supply.
