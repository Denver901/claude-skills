---
name: read-marketing-ops
description: Load and activate the marketing-ops skill — the central router for all marketing questions, campaign orchestration, and cross-skill coordination. Usage: /read-marketing-ops [question or campaign goal]
---

# /read-marketing-ops

Load the marketing-ops skill to route marketing questions, orchestrate multi-skill campaigns, or run a cross-functional marketing audit.

## Usage

```bash
/read-marketing-ops
/read-marketing-ops <marketing question>
/read-marketing-ops campaign: <goal>
/read-marketing-ops audit
```

## Examples

```
/read-marketing-ops
/read-marketing-ops What should I do to improve SEO?
/read-marketing-ops campaign: Q2 product launch
/read-marketing-ops audit
```

## Modes

- **Route a question** — Identify the right specialist skill for a marketing task
- **Campaign orchestration** — Plan and coordinate a multi-skill campaign sequence
- **Marketing audit** — Cross-functional audit across SEO, content, CRO, and channels

## Output

| Input | Output |
|-------|--------|
| Marketing question | Routing recommendation: skill name + why + what to expect |
| Campaign goal | Orchestration plan with skill sequence + timeline |
| "audit" | Cross-functional audit with prioritized recommendations |
| No input | Skill overview + routing matrix prompt |

## Skill Reference

- `marketing-skill/marketing-ops/SKILL.md` — Full routing matrix, campaign orchestration sequences, quality gates
- `marketing-skill/marketing-context/SKILL.md` — Run first if no marketing context exists

## Scripts

- `marketing-skill/marketing-ops/scripts/campaign_tracker.py` — Track campaign tasks, owners, and deadlines across skills
