# Truelark Truthboard

A multi tenant grounding evaluation harness for Weave + TrueLark: replays real practice schedules, real recall lists and real call transcripts to score every agentic answer against ground truth - with fault injection, drift detection and a public style leaderboard per practice.

![Truelark Truthboard working dashboard](outputs/project_working.svg)

## Why it exists

TrueLark's agentic AI now handles scheduling, rescheduling and after hours bookings via SMS and web chat for Weave's 27,000+ practices (Weave x TrueLark page).

Most internal demos stop at a pretty chart. This repository is built around the harder part: a repeatable path from fixture, to failure, to evidence, to the operator action a serious team would actually trust.

## What is inside

- A deterministic replay harness tuned around truelark, agentic, and handles.
- Company-specific strategy code in `src/truelark_truthboard/strategy.py`, not just README-level customization.
- Citation-locked reports where every decision claim has to point back to a generated evidence ID.
- Two visual artifacts generated from the latest run: `outputs/project_working.svg` and `outputs/evidence_map.svg`.
- A portable demo pack with JSON, CSV, Markdown, HTML, SVG, and benchmark artifacts.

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
