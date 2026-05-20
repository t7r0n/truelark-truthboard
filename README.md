# Truelark Truthboard

A multi tenant grounding evaluation harness for Weave + TrueLark: replays real practice schedules, real recall lists and real call transcripts to score every agentic answer against ground truth — with fault injection, drift detection and a public style leaderboard per practice.

![Truelark Truthboard working dashboard](outputs/project_working.svg)

## Why it exists

TrueLark's agentic AI now handles scheduling, rescheduling and after hours bookings via SMS and web chat for Weave's 27,000+ practices (Weave x TrueLark page). The Principal SWE job spec is explicit that voice, text and email must converge on the new RAG platform (Ashby).

The project is intentionally built as a local replay harness instead of a slide. It creates fixtures, plants realistic failure modes, produces citation-locked evidence, and turns the result into a dashboard a reviewer can inspect without credentials or hosted services.

## What is inside

- Deterministic fixture generation for the company-specific risk surface.
- Strategy code in `src/truelark_truthboard/strategy.py` with project-specific scoring and visual evidence.
- Citation-locked reports where every decision claim points to a generated evidence ID.
- Two regenerated visual artifacts: `outputs/project_working.svg` and `outputs/evidence_map.svg`.
- A portable demo pack with JSON, CSV, Markdown, HTML, SVG, benchmark, and test artifacts.

![Truelark Truthboard evidence map](outputs/evidence_map.svg)

## Signals it measures

- `truelark coverage`
- `agentic risk`
- `handles precision`
- `scheduling latency`

## Failure modes it plants

- truelark drift
- agentic gap
- handles misroute
- scheduling blindspot

## Run it locally

```bash
uv sync
uv run truelark-truthboard all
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

## Sources

- https://www.getweave.com/call-intelligence/
- https://www.getweave.com/truelark/
- https://www.getweave.com/weave-communications-to-acquire-truelark/
- https://www.businesswire.com/news/home/20250505777895/en/Weave-Communications-to-Acquire-TrueLark-Accelerating-AI-Powered-Front-Office-Automation
- https://www.businesswire.com/news/home/20250519093381/en/Weave-Completes-TrueLark-Acquisition
- https://investors.getweave.com/news-events/press-releases/detail/192/weave-launches-enhanced-ai-powered-call-intelligence-for
- https://jobs.ashbyhq.com/weave/7a9f0c91-2bdc-476d-9154-c0bbbd34ac91
- https://jobs.ashbyhq.com/weave/df4c4089-56e1-4055-849e-3e7b13933cbc/application
- https://jobs.ashbyhq.com/weave/d8291713-9369-4ddc-b372-06e7dfa7a0ec

## Boundary

Everything runs locally against synthetic fixtures. There are no credentials, no customer records, no outreach files, and no hosted API dependency.
