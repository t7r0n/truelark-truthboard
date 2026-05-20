# Truelark Truthboard

A multi tenant grounding evaluation harness for Weave + TrueLark: replays real practice schedules, real recall lists and real call transcripts to score every agentic answer against ground truth - with fault injection, drift detection and a public style leaderboard per practice.

## Why This Exists

TrueLark's agentic AI now handles scheduling, rescheduling and after hours bookings via SMS and web chat for Weave's 27,000+ practices (Weave x TrueLark page). The Principal SWE job spec is explicit that voice, text and email must converge on the new RAG platform (Ashby).

## What It Builds

- Replays synthetic `truelark` and `agentic` cases against the project's evidence rules.
- Scores `truelark_coverage`, `agentic_risk`, and `handles_precision` so regressions are visible in CSV and JSON.
- Plants `truelark drift` and `agentic gap` failures as negative controls.
- Writes citation-locked decision claims; unsupported claims fail verification.
- Exports a review dashboard and demo pack for `truelark-truthboard` without hosted services.

## Local Run

```bash
uv sync
uv run truelark-truthboard all
uv run pytest -q
uv run ruff check .
```

## Outputs

- `outputs/analysis.json`
- `outputs/scenario_report.csv`
- `outputs/decision_report.md`
- `outputs/evidence_packet.md`
- `outputs/domain_rubric.json`
- `outputs/failure_matrix.md`
- `outputs/trace_graph.mmd`
- `outputs/dashboard.html`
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

This repository uses synthetic fixtures only. It has no credentials, no customer data, no outreach data, and no dependency on a hosted API.
