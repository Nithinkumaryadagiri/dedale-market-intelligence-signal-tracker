# Market Intelligence Signal Tracker

Synthetic-data learning project built in December 2026 to practise the skills in the Dedale Intelligence Investment and Strategy Analyst Intern job description. It uses invented demo records only, not real company or user data.

## What it does
- Tracked hiring, product, pricing and partnership signals for software markets with dated source records.
- Deduplicated repeated announcements and scored signal strength so noise does not look like momentum.
- Flagged sudden changes in signal volume for analyst follow up, with context and prior baselines.
- Published weekly market briefs separating confirmed facts, interpretations and unverified claims.

## Architecture
```mermaid
flowchart LR
  A[Synthetic records] --> B[Validation and scoring]
  B --> C[Ranking and flagging]
  C --> D[Report with monitoring guardrails]
  D --> E[Human review before action]
```

## Run
```bash
python3 main.py
python3 test_main.py
```

## Metrics and monitoring
- Mean score and flagged share tracked per run; drift check compares weekly means.
- Guardrail: flagged cases need human review; scores never trigger action alone.
- Limitations: synthetic data, simple weights, no production integration yet.
