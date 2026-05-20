# Practice Agent Truthboard

A multi tenant grounding evaluation harness for practice operations: replays real practice schedules, real recall lists and real call transcripts to score every agentic answer against ground truth — with fault injection, drift detection and a public style leaderboard per practice.

![Practice Agent Truthboard working dashboard](outputs/project_working.svg)

## Why it exists

practice agent's agentic AI now handles scheduling, rescheduling and after hours bookings via SMS and web chat for multi-location practices. The Principal SWE job spec is explicit that voice, text and email must converge on the new RAG platform (Ashby).

The project is intentionally built as a local replay harness instead of a slide. It creates fixtures, plants realistic failure modes, produces citation-locked evidence, and turns the result into a dashboard a reviewer can inspect without credentials or hosted services.

## What is inside

- Deterministic fixture generation for the company-specific risk surface.
- Strategy code in `src/practice_agent_truthboard/strategy.py` with project-specific scoring and visual evidence.
- Citation-locked reports where every decision claim points to a generated evidence ID.
- Two regenerated visual artifacts: `outputs/project_working.svg` and `outputs/evidence_map.svg`.
- A portable demo pack with JSON, CSV, Markdown, HTML, SVG, benchmark, and test artifacts.

![Practice Agent Truthboard evidence map](outputs/evidence_map.svg)

## Signals it measures

- `practice_agent coverage`
- `agentic risk`
- `handles precision`
- `scheduling latency`

## Failure modes it plants

- practice_agent drift
- agentic gap
- handles misroute
- scheduling blindspot

## Run it locally

```bash
uv sync
uv run practice-agent-truthboard all
uv run pytest -q
uv run ruff check .
```

## Outputs worth opening

- `outputs/dashboard.html`
- `outputs/project_working.svg`
- `outputs/evidence_map.svg`
- `outputs/operator_brief.md`
- `outputs/decision_report.md`
- `outputs/strategy_model.json`
- `outputs/demo_pack.zip`

## Boundary

Everything runs locally against synthetic fixtures. There are no credentials, no customer records, no outreach files, and no hosted API dependency.
