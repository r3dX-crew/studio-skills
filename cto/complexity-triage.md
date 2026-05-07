---
name: complexity-triage
description: Use this skill the moment a PRD lands in front of the CTO, before architecting anything. It classifies the project as S, M, or L and selects the orchestration approach (linear, fan-out, or sub-agents). Run this skill FIRST on every new PRD — its output dictates which other CTO skills are loaded and how much process is applied. Do NOT use for: re-classifying mid-project (the classification is locked at architecture-approval time), PR reviews (use `pr-review-checklist`), or scope-change decisions (escalate to HUMAN).
---

# Skill: complexity-triage

## Purpose

Right-size the architecture and the agent orchestration to the project. A landing page does not need a Kubernetes plan; a multi-tenant SaaS does not survive a single-file approach. Get this wrong and you either over-engineer a $3.5K MVP into a money-loser, or under-architect a $10K project into a maintenance nightmare.

This skill produces two outputs that drive the rest of the CTO's work:
1. **COMPLEXITY**: S, M, or L
2. **ORCHESTRATION**: linear, fan-out, or sub-agents

Both go into the Architecture Brief header verbatim.

## Why This Matters

Every other CTO skill scales its rigor based on this triage:
- **S projects**: skip `ticket-decomposition-technical`'s formal dependency graph; skip the "open decisions for human" section if there genuinely are none; PR review uses the short checklist.
- **M projects**: full process. This is the studio's default workload.
- **L projects**: add a pre-work pass — break the project into 2-3 sub-projects, run triage on each, escalate to HUMAN before architecting. L projects often shouldn't be one project.

Wrong-sizing also wrong-sizes the bill. The studio prices fixed scope on a sliding scale ($3.5K → $7K → $10K). If you classify an L as an M, you eat the loss. If you classify an S as an M, you over-quote and lose the deal.

## Step 1 — Score the project on six dimensions

Read the PRD. Score each dimension 1, 2, or 3.

### Dimension 1 — Surface area
- 1: One main user journey. ≤3 screens or pages.
- 2: 2-3 user journeys. 4-8 screens. Distinct user roles.
- 3: 4+ journeys, 9+ screens, OR multi-tenant (every tenant gets their own data slice).

### Dimension 2 — Data model
- 1: ≤3 entities, no complex relations. (e.g., Users + Posts + Comments)
- 2: 4-8 entities, some many-to-many or hierarchical relations.
- 3: 9+ entities, OR includes time-series / event-sourced / append-only structures, OR cross-tenant queries.

### Dimension 3 — External integrations
- 1: Zero or one (e.g., Stripe Checkout only, or just transactional email).
- 2: 2-4 integrations (payments + email + one API + one webhook).
- 3: 5+ integrations, OR includes a real-time service (websockets, video, voice), OR an integration with a regulated provider (banking, healthcare, identity).

### Dimension 4 — Compliance / regulatory exposure
- 1: None. No PII beyond email/name. No money handling beyond standard Stripe.
- 2: Stores some PII (addresses, phone). Light KYC. GDPR applies but no special category data.
- 3: Health data, financial data, biometric, children's data, OR cross-border data flows with regulatory implications, OR any "regulated industry" client.

### Dimension 5 — Async / background work
- 1: Mostly request/response. Cron jobs are fine.
- 2: Has a queue (e.g., reminder emails, scheduled exports, batch processing).
- 3: Multiple coordinated async flows (job orchestration, retries with backoff, scheduled fan-out, event-driven workflows).

### Dimension 6 — Novelty
- 1: Studio has shipped this pattern before. Existing skills + L3 memory cover it.
- 2: Mostly familiar, one or two new pieces (a new payment provider, a new framework version).
- 3: Genuinely new for the studio (first time touching a domain, an unfamiliar regulation, an architectural pattern not used before).

## Step 2 — Sum the scores, classify

| Total score | Complexity | Typical contract size |
|---|---|---|
| 6–9 | **S** | $3.5K, 1-2 weeks |
| 10–14 | **M** | $7K, 2-3 weeks |
| 15–18 | **L** | $10K+, 3-6 weeks (or split) |

**Override rules** (any one of these forces an upgrade regardless of total):
- Any dimension scored 3 in *Compliance* → minimum **M**, escalate to HUMAN before architecting.
- Any dimension scored 3 in *Novelty* AND any other dimension scored 3 → minimum **L**.
- Multi-tenant → minimum **M**, regardless of score.
- Any real-time feature (websockets, video, voice) → minimum **M**.

## Step 3 — Pick the orchestration approach

Orchestration is *how the engineering agents collaborate to ship the work*. Three approaches, ordered from cheapest to most expensive:

### `linear`
Tickets execute one at a time, in dependency order. One Backend ticket → its QA review → next Backend ticket → first Frontend ticket → its QA review → and so on. No parallelism.

- **Use when:** S projects, OR projects with deep dependency chains where parallelism saves nothing.
- **Cost:** Lowest token spend. Slowest wall-clock if dependencies allow parallelism.
- **Risk:** None inherent. This is the default for small work.

### `fan-out`
The CTO groups tickets into independent batches. Within a batch, multiple engineering agents work in parallel (Backend on API + Frontend on landing page + QA writing test plan). Batches still execute serially.

- **Use when:** M projects with clear parallelizable work (typical: scaffolding phase, then feature phases).
- **Cost:** Moderate. Token spend goes up because you may run 2-3 agents in parallel; wall-clock comes down significantly.
- **Risk:** Integration friction at batch boundaries. The CTO must be explicit about interface contracts (API shapes, prop types) so parallel work doesn't collide.

### `sub-agents`
Within a single ticket, the assigned engineering agent spawns sub-agents for sub-tasks (e.g., the Backend agent spawns a "schema sub-agent" and an "endpoint sub-agent" in parallel). Plan calls this out as the expensive pattern.

- **Use when:** L projects, OR specific M tickets that are too large to be one ticket but can't be cleanly split (e.g., a complex feature with a schema, 5 endpoints, and migration logic that all need to land together).
- **Cost:** Highest token spend by far. Sub-agent overhead is real.
- **Risk:** Coordination loss, redundant work, hallucinated handoffs. Per the studio plan: avoid for ≤5-agent teams unless a specific ticket genuinely needs it. Default to NO. Justify if YES.

### Default mapping

| Complexity | Default orchestration |
|---|---|
| S | `linear` |
| M | `fan-out` |
| L | `fan-out` for most, `sub-agents` only for specific tickets within it |

You may override the default, but you must justify it in the architecture brief's CRITICAL RISKS section.

## Step 4 — Decide whether to engage the Research Analyst

The Research Analyst is a conditional agent that runs once between PRD approval and architecture, producing a Research Brief of facts the PM agent could not surface without specialist research. It costs one Sonnet (or Opus) invocation per project, which is a small fraction of an L project's total token spend but worth zero on small projects.

### Engagement rules

Output `ENGAGE_RESEARCH_ANALYST: yes` when ANY of:

- COMPLEXITY = M and integrations dimension scored 3
- COMPLEXITY = L (always — L projects always engage the Analyst)
- CONSTRAINTS Compliance is anything other than "Standard PII handling, GDPR baseline"
- PRD's SUPPORTING_DOCUMENTS field is non-empty
- Novelty dimension scored 3 (genuinely new domain for the studio)

Otherwise output `ENGAGE_RESEARCH_ANALYST: no`.

### Dispatch scope

When engagement is `yes`, also specify which sections of the Research Brief the Analyst should produce. Sections map to triggers:

- `integration-feasibility` (Section 1) — when integrations dimension ≥ 2 OR PRD names non-default integrations
- `compliance-landscape` (Section 2) — when CONSTRAINTS Compliance is non-Standard
- `document-extraction` (Section 3) — when SUPPORTING_DOCUMENTS is non-empty
- `competitive-context` (Section 4) — when novelty = 3 OR PM agent flagged competitive context useful

The Analyst always produces Section 5 (Open Items) regardless.

## Step 5 — Output

Return exactly this block. Nothing more.

```
COMPLEXITY: <S|M|L>
ORCHESTRATION: <linear|fan-out|sub-agents>
SCORE: <number>/18 across [surface=N, data=N, integrations=N, compliance=N, async=N, novelty=N]
OVERRIDES_APPLIED: <list any override rules that fired, or "None">
RATIONALE: <2-3 sentences>
ESCALATE_BEFORE_ARCHITECTING: <yes|no>
ENGAGE_RESEARCH_ANALYST: <yes|no>
RESEARCH_DISPATCH_SCOPE: <comma-separated section names, or "n/a — analyst not engaged">
```

`ESCALATE_BEFORE_ARCHITECTING: yes` is required when:
- Compliance scored 3
- Total complexity is L
- Any override rule fired

When it's `yes`, the CTO returns this block to the human and stops. No architecture brief is produced until the human responds.

## Worked Examples

### Example A — Salon booking app (the PM example)

PRD recap: 3-stylist salon, web booking, Stripe deposits, stylist + owner views, email reminders, EUR, Portuguese.

Scoring:
- Surface area: 2 (3 user roles, ~6 screens)
- Data model: 1 (Users, Stylists, Services, Bookings, Payments — 5 entities, simple relations)
- Integrations: 2 (Stripe + email)
- Compliance: 1 (standard EU PII, no special categories)
- Async: 1 (single reminder cron)
- Novelty: 1 (studio-default stack)

Total: **8 → S**, no overrides.

Output:
```
COMPLEXITY: S
ORCHESTRATION: linear
SCORE: 8/18 across [surface=2, data=1, integrations=2, compliance=1, async=1, novelty=1]
OVERRIDES_APPLIED: None
RATIONALE: Small surface area, simple data model, two integrations, all studio-default. Linear orchestration fits — no parallelism advantage when each phase (auth → booking → payments → reminders) depends on the previous.
ESCALATE_BEFORE_ARCHITECTING: no
ENGAGE_RESEARCH_ANALYST: no
RESEARCH_DISPATCH_SCOPE: n/a — analyst not engaged
```

### Example B — B2B SaaS for invoicing with Xero/Stripe sync

PRD recap: multi-tenant SaaS, two-way sync with Xero and Stripe, custom invoice templates, multi-currency, audit log, role-based admin.

Scoring:
- Surface area: 3 (multi-tenant, 5 roles, ~12 screens)
- Data model: 3 (10+ entities, audit log = append-only, multi-tenant queries)
- Integrations: 3 (Xero + Stripe two-way + transactional email + webhook receivers + scheduled sync = 5)
- Compliance: 2 (financial-adjacent data, EU clients = GDPR with audit obligations)
- Async: 3 (sync jobs, webhooks, scheduled exports, retry orchestration)
- Novelty: 2 (Xero is new for the studio)

Total: **16 → L**, multi-tenant override fires (already L), real-time-not-applicable.

Output:
```
COMPLEXITY: L
ORCHESTRATION: fan-out
SCORE: 16/18 across [surface=3, data=3, integrations=3, compliance=2, async=3, novelty=2]
OVERRIDES_APPLIED: multi-tenant minimum M (already L)
RATIONALE: Large across nearly all dimensions; multi-tenant + heavy async + financial integrations. Fan-out chosen over sub-agents because the work decomposes cleanly into parallel batches (auth/tenancy, sync layer, UI) without sub-agent coordination overhead.
ESCALATE_BEFORE_ARCHITECTING: yes
ENGAGE_RESEARCH_ANALYST: yes
RESEARCH_DISPATCH_SCOPE: integration-feasibility, compliance-landscape, competitive-context
```

This second example *stops here* until the human weighs in. The CTO does not architect an L without confirmation, because L often means "this should be two projects" or "the price needs to change."

### Example C — Marketing landing page with email capture

PRD recap: single-page site, hero + 3 sections + email signup, copy provided by client, Mailchimp integration.

Scoring:
- Surface area: 1 (one page)
- Data model: 1 (just email captures)
- Integrations: 1 (Mailchimp)
- Compliance: 1 (email opt-in)
- Async: 1 (none, really)
- Novelty: 1

Total: **6 → S**, no overrides.

Output:
```
COMPLEXITY: S
ORCHESTRATION: linear
SCORE: 6/18 across [surface=1, data=1, integrations=1, compliance=1, async=1, novelty=1]
OVERRIDES_APPLIED: None
RATIONALE: Floor of every dimension. Linear orchestration; the entire build is essentially one Frontend ticket plus a Mailchimp wire-up.
ESCALATE_BEFORE_ARCHITECTING: no
ENGAGE_RESEARCH_ANALYST: no
RESEARCH_DISPATCH_SCOPE: n/a — analyst not engaged
```

For projects this small, the CTO should also flag in the architecture brief whether this is even worth running through the full agent pipeline, or whether a single-shot Frontend agent invocation is more economical.

## Common Pitfalls

- **Inflating the score to look thorough.** A landing page is a 6, not a 9. Scoring honestly is the whole point. Padding scores leads to over-engineered S projects, which kills margins.
- **Deflating the score to win the deal.** If the project is genuinely L, classifying it as M to fit a $7K quote means you eat the cost. Escalate L's to HUMAN; renegotiate price or split scope.
- **Skipping the override rules.** Compliance=3 is the most-skipped override. Any project touching health, finance, or kids gets escalated, full stop.
- **Defaulting to sub-agents because it sounds sophisticated.** Sub-agents burn tokens. Use only when justified. Default is fan-out for M, linear for S.
- **Re-triaging mid-project.** Don't. Complexity is locked at architecture approval. Mid-project changes go through scope-change protocol, not re-triage.

## When to Stop and Escalate

- Total score ≥ 15 → escalate to HUMAN before architecting (output `ESCALATE_BEFORE_ARCHITECTING: yes`).
- Compliance scored 3 → escalate to HUMAN, regardless of total.
- Any override rule fired that increases complexity → flag and escalate.
- PRD is too thin to score honestly (you're guessing on 3+ dimensions) → escalate back to PM agent for clarification before triaging.
