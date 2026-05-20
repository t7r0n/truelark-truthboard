# Operator Brief: Weave Communications

Weave Communications gets a local, deterministic pressure test around truelark, agentic, and handles. The useful part is not the dashboard; it is the repeatable evidence path from fixture to failure to operator action.

## Highest-leverage checks

- truelark evidence replay -> block release until cited evidence is regenerated (truelark_coverage, evidence ev_0000).
- scheduling operator packet -> accept only if decision claims cite fixture evidence (agentic_risk, evidence ev_0143).
- handles regression harness -> open a regression issue with trace and benchmark delta (handles_precision, evidence ev_0022).
- agentic boundary probe -> route to reviewer with evidence packet (scheduling_latency, evidence ev_0077).

## What makes this useful

The workflow is intentionally local and deterministic. A reviewer can run the same fixture set, inspect the evidence IDs, open the dashboard, and see exactly why a recommendation passed, went to review, or blocked.
