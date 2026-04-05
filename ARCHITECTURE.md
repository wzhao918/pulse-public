# Pulse — Architecture Overview

This document describes Pulse's system architecture at a conceptual level. It is intended to communicate design philosophy and structural decisions, not implementation specifics.

---

## Design Philosophy

Pulse is built around a few core convictions:

- **Architecture over code.** The shape of the system matters more than any individual component. Get the control flow right and the components become interchangeable.
- **Inspectable over clever.** Every decision the system makes should be traceable. If you can't explain why an artifact ended up where it did, the system has a transparency problem.
- **Isolation as a feature.** Components that can't see each other can't corrupt each other. Failures stay contained. Testing stays simple.
- **Earned belief.** AI-generated content is treated as unverified until it passes structured validation. The system does not trust itself by default.

---

## The Hub-and-Spoke Model

Pulse uses a centralized orchestration pattern. A single System Brain coordinates all activity, routing data between five isolated planes of action.

```
                 Intake ──> Storage ──> Synthesis ──> Reporting
                   |           |            |             |
                   +-----+-----+-----+------+------+------+
                         |                         |
                    System Brain              Observation
                   (Orchestrator)                Deck
```

**The System Brain** is the only component with visibility across the full pipeline. It:
- Dispatches work to the appropriate plane
- Enforces quality gates before data moves between planes
- Classifies errors and manages retry policy
- Logs every routing decision for auditability

**Workers are deliberately simple.** Each one does exactly one thing — conduct an interview, generate a summary, run a synthesis, produce a slide deck. They don't know about each other. They don't make routing decisions. They receive a task, do the work, and return a result.

This means the orchestrator carries the complexity burden, but that complexity is concentrated and auditable rather than distributed and hidden.

---

## The Five Planes

### Intake Plane
Where raw information enters the system. AI-conducted interviews produce transcripts, which are distilled into structured summaries. The interview agent adapts its questions in real time based on participant responses — it's a conversation, not a questionnaire.

### Storage Plane
The validated data layer. Seven specialized stores handle different artifact types, all backed by PostgreSQL with row-level security for tenant isolation. Data only enters storage after passing the quality gate — there is no "draft" state in the knowledge base.

### Synthesis Plane
Batch analysis across validated data. Once enough interviews from an engagement are validated, synthesis identifies cross-cutting patterns: where do participants agree? Where do they contradict each other? What themes emerge that no single interview could surface?

### Reporting Plane
Transforms synthesis outputs into executive-ready deliverables. Slide decks and written reports are generated across multiple narrative and aesthetic lenses — the same underlying analysis can be presented differently depending on the audience.

### Observation Deck
Operational visibility. Dashboards for pipeline health, interview progress, quality metrics, and system telemetry. Designed as a one-way view — the observation layer reads from the system but never writes back to it.

---

## The Quality Gate

The quality gate is Pulse's epistemic firewall. It sits between every plane transition and enforces a simple rule: **nothing becomes organizational belief without structured validation.**

The gate operates in tiers:

**Tier 1** runs on every artifact. These are deterministic, code-level checks — PII detection, schema validation, completeness requirements. They're fast, predictable, and catch the obvious problems.

**Tier 2** engages when Tier 1 flags something ambiguous. An AI reasoning agent reviews the flagged content and makes a judgment call: resolve it, reject it, or escalate it further.

**Tier 2b** handles edge cases that Tier 2 can't resolve — specialized agents for specific problem types like deadlocked reasoning or security-sensitive content.

If no tier can resolve an issue, it surfaces to a human operator as an alert. But this is designed to be rare. The system is structured so that automation handles the volume and humans handle the exceptions.

**Why this matters:** Organizations are trusting Pulse's output to inform real decisions. A hallucinated theme or a missed contradiction isn't just a bug — it's a bad recommendation waiting to happen. The quality gate exists to make that failure mode structurally difficult rather than relying on hope.

---

## Error Philosophy

Pulse classifies errors into three categories:

| Category | Example | Response |
|----------|---------|----------|
| **Transient** | API timeout, rate limit, temporary outage | Retry with exponential backoff |
| **Deterministic** | PII detected, missing required field | Fail fast, quarantine the artifact |
| **Unknown** | Unexpected response format | One conservative retry, then quarantine |

Failed artifacts are never silently dropped. They're preserved in a failure store with full context — what went wrong, which tier caught it, what the input looked like. This makes debugging possible and ensures nothing disappears into a void.

A circuit breaker monitors API health across the pipeline. If the upstream AI service is degraded, the system defers new work rather than generating a queue of failures.

---

## Tenant Isolation

Pulse is designed for multi-tenant operation from the ground up. Tenant isolation is enforced at the database layer through PostgreSQL's row-level security — not application-level filtering that could be bypassed by a bug.

Every query is scoped to the requesting tenant. Cross-tenant data access is structurally impossible under normal operation. Administrative access uses a distinct path with explicit audit logging.

---

## Observability

Four components provide operational visibility without affecting the pipeline:

- **Circuit Breaker** — Monitors upstream API health and defers work during degradation
- **Call Logger** — Records every AI API call with latency, token usage, and outcome
- **Telemetry Aggregator** — Computes throughput, processing times, and failure analytics
- **Health Monitor** — Answers "is the system healthy?" based on failure rates, stuck items, and queue depth

These are read-only observers. They watch the pipeline but never alter its behavior — a deliberate design choice to keep observability from becoming a source of side effects.

---

## What's Not Here

This document intentionally omits:
- Source code, file paths, and internal module names
- Database schemas and migration details
- Prompt engineering specifics
- API endpoint definitions
- Configuration parameters

These are implementation details maintained in the private repository. This document is about the *shape* of the system — the decisions that would survive a complete rewrite.
