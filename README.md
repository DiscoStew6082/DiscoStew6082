# Stewart Emberton

AI/LLM systems builder focused on grounded generation, eval gates, provenance, local-first agents, and accessibility-aware workflows. Former Microsoft Escalation Engineer.

## Public proof

### [Groundball](https://github.com/DiscoStew6082/groundball) — eval-gated local AI over structured data

Groundball is a local-first baseball analytics assistant that answers MLB history questions with DuckDB-backed facts, visible SQL, provenance metadata, stat-claim verification, and deterministic release gates.

What it demonstrates:

- **Grounded generation:** LLM prose is constrained by typed routing, source rows, and dataset manifests.
- **Eval-gated releases:** deterministic CI checks guard supported questions, unsupported cases, SQL visibility, and provenance coverage.
- **Audit-ready answers:** responses expose SQL templates, row evidence, checksums, license metadata, route metadata, and review queues.
- **Local-first AI workflow:** Python, FastAPI, DuckDB, Typer, Gradio, pytest, and local/open-weight model integration.

Repo: <https://github.com/DiscoStew6082/groundball>

## Current focus

Building practical AI systems that make model behavior inspectable: grounded answers, reliable fallbacks, provenance, evals, accessibility, and local-first automation.
