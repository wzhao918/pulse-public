# Pulse

**Don't invite consulting. Invite yourself.**

Pulse is a self-administered organizational diagnostic powered by AI. It conducts structured interviews with your people, validates and cross-references what it hears, and delivers executive-ready deliverables — all without an outside firm walking your halls.

This isn't a replacement for traditional consulting, which takes engagements through to full completion and implementation. Pulse is a **rapid diagnostic**: a way for organizations to surface patterns, blind spots, and alignment gaps on their own terms, on their own timeline.

---

## What It Does

Pulse runs a complete interview-to-insight pipeline:

1. **AI-Conducted Interviews** — Conversational, structured interviews adapted in real time to each participant's responses. No scheduling consultants. No observer bias.

2. **Automated Validation** — A multi-tier quality gate ensures nothing becomes organizational "belief" without passing deterministic checks and AI-powered reasoning review. Flagged content is quarantined, not quietly accepted.

3. **Cross-Interview Synthesis** — Once enough interviews are validated, Pulse performs batch analysis across participants — identifying patterns, contradictions, and emergent themes that no single interview could reveal.

4. **Executive Deliverables** — Generates slide decks and written reports across multiple narrative and aesthetic lenses, letting leadership choose the framing that fits their audience.

5. **Operator Oversight** — A real-time dashboard gives administrators visibility into pipeline health, interview progress, and quality metrics.

---

## Architecture at a Glance

Pulse follows a **hub-and-spoke** design. A central orchestrator (the "System Brain") routes data between five isolated planes of action. No component talks directly to another — everything flows through the center.

```
                        +-----------------+
                        |  System Brain   |
                        |  (Orchestrator) |
                        +-------+---------+
                                |
          +---------------------+---------------------+
          |           |           |           |        |
     +---------+ +---------+ +---------+ +--------+ +------------+
     | Intake  | | Storage | |Synthesis| |Reporting| |Observation |
     | Plane   | | Plane   | | Plane   | | Plane  | |   Deck     |
     +---------+ +---------+ +---------+ +--------+ +------------+
      Interviews   Validated    Cross-      Slide      Dashboards
      & Summaries  Data Store   Interview   Decks &    & Analytics
                                Analysis    Reports    (future)
```

**Why hub-and-spoke?** Isolation means each plane can be tested, audited, and evolved independently. The orchestrator enforces policy — retry logic, error classification, quality gates — so individual workers stay simple and single-purpose.

**Key architectural principles:**
- **Epistemic Firewall** — Nothing enters the knowledge base without passing the quality gate
- **Artifact Preservation** — Failed items are quarantined for review, never silently discarded
- **Tenant Isolation** — Row-level security at the database layer ensures data separation
- **Traceability** — Every routing decision, validation result, and error is logged

---

## Quality Gate

One of Pulse's defining features is its approach to data integrity. Rather than trusting AI output at face value, every artifact passes through a structured validation pipeline:

| Tier | What It Does |
|------|-------------|
| **Tier 1 — Deterministic** | Code-level checks: PII detection, schema validation, behavioral pattern matching. Runs on every artifact. |
| **Tier 2 — Reasoning Gate** | AI-powered review of flagged items. Resolves ambiguity that deterministic checks can't handle. |
| **Tier 2b — Deep Reasoning** | Specialized agents for edge cases: deadlock resolution and security incident analysis. |

If something can't be resolved automatically, it surfaces to a human operator — but as an alert, not a queue. The system is designed so that human intervention is the exception, not the workflow.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| AI | Anthropic Claude (interviews, synthesis, reasoning, reporting) |
| Backend | Python, FastAPI |
| Database | PostgreSQL with Row-Level Security |
| Infrastructure | Docker, Docker Compose |
| Deliverables | PPTX slide decks, DOCX written reports |

---

## Built With Claude

Pulse is built on Anthropic's Claude — not just as the runtime AI, but as a development collaborator. The codebase, architecture, and documentation were developed through an AI-collaborative workflow using Claude Code. The system's documentation practices, audit processes, and architectural decisions emerged from this partnership.

See [METHODOLOGY.md](METHODOLOGY.md) for more on how this shaped the product.

---

## Also in the Family: Round Table

**Round Table** is Pulse's sibling product, designed for smaller teams. Same core architecture, different philosophy:

- **Pulse** — Organizational diagnostic. Confidential interviews, executive-facing deliverables, pattern detection across large groups.
- **Round Table** — Team ritual. Less confidential, more personal. Deliverables go to all participants simultaneously. Think of it as a pre-meeting practice that helps a team hear itself before the conversation starts.

The two products share a common foundation and are designed to eventually link — insights from Round Table sessions could feed into broader Pulse diagnostics, and vice versa.

---

## Status

Pulse is in active development. The core pipeline (interviews through deliverables) is functional, with ongoing work on cloud deployment, CI/CD, and client-facing features.

**Contact:** [TBD]
**Demo:** [TBD]
**Website:** [TBD]

---

## License

This repository contains documentation and architectural overviews only. The source code for Pulse is proprietary and maintained in a private repository.
