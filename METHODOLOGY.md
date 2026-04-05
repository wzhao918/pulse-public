# Building Pulse: AI-Collaborative Development

Pulse was built through a development methodology we're calling **AI-collaborative architecture** — a workflow where AI isn't just the runtime engine, but a full development partner involved in design, implementation, testing, and documentation.

This document describes how that process works and what it's produced.

---

## The Partnership Model

Pulse is developed by a systems thinker (human) working with Claude (Anthropic) as an implementation and architecture partner. The human brings domain knowledge, design instincts, and product vision. Claude brings code, pattern recognition, and the ability to hold an entire codebase in working memory.

The collaboration follows a few ground rules:

- **Architecture before code.** Every significant change starts with a planning discussion. The human describes the desired system behavior; Claude proposes an implementation; they debate trade-offs before any code is written.
- **Proposals, not assumptions.** Claude labels new ideas as proposals and discusses them before implementing. The human approves, modifies, or rejects before anything lands in the codebase.
- **Documentation is for the next session.** Because each conversation starts fresh, persistent documentation is the connective tissue between sessions. It's written to be understood by a future AI collaborator, not as an afterthought.

---

## Emergent Documentation

One of the more interesting outcomes of this workflow is what we call **emergent documentation** — a practice where documentation isn't written after the fact, but grows naturally from the development process itself.

### How it works

Each development session produces a **snapshot**: a point-in-time record of what was discussed, what was decided, what was built, and what comes next. These snapshots serve multiple purposes:

- **Session continuity.** They let a new conversation pick up exactly where the last one left off, with full context on recent decisions and their rationale.
- **Decision archaeology.** Months later, you can trace not just *what* was built, but *why* — what alternatives were considered, what constraints drove the choice, what trade-offs were accepted.
- **Honest progress tracking.** Snapshots capture bugs found, approaches that failed, and scope that shifted. They're an unfiltered record of how the system actually evolved, not a cleaned-up narrative.

### The documentation hierarchy

Over time, the documentation naturally organized itself into layers:

| Layer | Purpose | Lifespan |
|-------|---------|----------|
| **Living docs** | Current source of truth for active systems (architecture, QA pipeline) | Updated continuously, always reflects present state |
| **Snapshots** | Point-in-time session records | Permanent — historical record |
| **Reference** | Stable specs, audit results, test artifacts | Long-lived, rarely updated |
| **Archive** | Superseded docs | Historical record only |

This structure wasn't planned upfront — it emerged from the practical need to keep documentation useful rather than ceremonial. Living docs drift if you don't update them. Snapshots go stale by definition but remain valuable as history. The hierarchy reflects those different lifespans.

---

## The Audit Practice

Pulse's development includes regular **system audits** — structured reviews where the AI examines the full codebase and produces findings categorized by severity (Critical, High, Medium, Low).

These aren't security audits in the traditional sense (though security is covered). They're comprehensive reviews of:

- Architectural consistency — does the code match the documented design?
- Dead code and unnecessary complexity
- Error handling gaps
- Test coverage blind spots
- Documentation drift — do the docs still describe reality?

Findings are tracked, prioritized, and resolved in subsequent sessions. The audit history becomes a record of how the system's quality has evolved over time.

---

## What This Produces

The AI-collaborative workflow has some properties that are hard to replicate with traditional development:

**Deep architectural memory.** Every design decision is documented with its rationale. When a question comes up about why something works a certain way, the answer exists in the documentation — not in someone's head.

**Consistent voice.** The codebase reads like it was written by one developer with a clear style, because it largely was — with AI maintaining consistency across sessions and components.

**Rapid iteration with guardrails.** AI can write code fast. The methodology adds structure — planning discussions, quality gates, audits — that prevents speed from becoming recklessness.

**Transferable context.** Because documentation is written for AI consumption, it's unusually precise and complete. This has the side effect of making it highly readable for humans too — the ambiguity that technical docs often contain is squeezed out because the reader can't fill in gaps with tribal knowledge.

---

## A Note on Transparency

We're sharing this methodology because we think the AI-collaborative development model is genuinely new and worth discussing openly. The specific implementation details of Pulse remain proprietary, but the *process* of building it is something we believe the broader community can learn from — and improve on.

If you're building something similar, or thinking about it, we'd welcome the conversation.

**Contact:** [TBD]
