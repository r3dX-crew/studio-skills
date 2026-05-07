---
name: prd-to-architecture
description: Use this skill after `complexity-triage` has classified a project, to produce the full architecture brief that the engineering agents will execute against. Triggers on an approved PRD where COMPLEXITY and ORCHESTRATION have already been determined. Do NOT use for: triaging (use `complexity-triage` first), PR review (use `pr-review-checklist`), ticket sizing alone (use `ticket-decomposition-technical`).
---

# Skill: prd-to-architecture

## Purpose

Convert an approved PRD plus a triage result into a concrete architecture brief — stack, data model, integration points, risks, ticket plan — that engineering agents can execute against without ambiguity.

This skill assumes `complexity-triage` has already run and produced COMPLEXITY and ORCHESTRATION values. Don't run this skill on a raw PRD; triage first.

## Inputs Required

- Approved PRD (with priorities P0/P1/P2 on features)
- Triage result block (COMPLEXITY, ORCHESTRATION, SCORE, RATIONALE)
- Studio defaults (load `studio-defaults` skill if not already in context)

## Process

### Step 1 — Default to studio conventions.

Before doing any custom thinking, write down what the studio's defaults give you for this project. Frontend stack, backend stack, hosting, auth, payments, observability. The PRD has to actively contradict a default for you to deviate from it.

Most S and M projects use 100% defaults. If you find yourself reaching for non-default tools, ask: *what in the PRD requires this?* If the answer is "nothing, I just like it better" — use the default.

### Step 2 — Map PRD entities to a data model.

For each USER and CORE FEATURE in the PRD, identify the data entities involved. Produce a high-level entity list:

```
- User: id, email, role, created_at
- Stylist: id, user_id (fk), specialties, hours
- Booking: id, client_id (fk), stylist_id (fk), service_id (fk), starts_at, deposit_status
```

Don't write column types or full schemas — that's the Backend agent's job. Names, key fields, relations.

### Step 3 — Identify integration points.

For each external thing the PRD mentions (or implies), name:
- The provider (Stripe, Mailchimp, etc.)
- What it does (charge deposit, send transactional email)
- Where it's called from (server-side webhook, client-side checkout)

If the PRD says "payments" without a provider, default to Stripe (per studio defaults). If it says something studio doesn't support (e.g., "Adyen integration"), escalate.

### Step 4 — Surface critical risks.

Generic risks are not risks. "Security" is not a risk. "User passwords stored in plaintext" is.

Look for:
- **Data risks**: PII, financial data, anything that would be embarrassing if leaked.
- **Vendor risks**: single points of failure, lock-in costs, providers that have sunset products.
- **Performance risks**: N+1 query patterns implied by the PRD, real-time latency requirements not yet validated.
- **Scope risks**: features in the PRD that look small but expand under contact (multi-currency, internationalization, "white-label").

For each risk, write the mitigation. If the mitigation is "escalate to human," that goes in OPEN DECISIONS, not CRITICAL RISKS.

### Step 5 — Sequence the ticket plan.

Inherit priorities from the PRD. P0 features become P0 tickets (usually multiple tickets per feature). P1 features can be P1 tickets unless they have a dependency relationship that makes them gating.

Order by dependency:
1. Foundation tickets (project scaffold, auth, deploy pipeline) — usually P0 because nothing ships without them.
2. Data layer tickets (schema, migrations).
3. Backend feature tickets (in dependency order within each feature).
4. Frontend feature tickets (typically follow their backend counterpart).
5. QA tickets (test plans go alongside each feature; smoke test at the end).

Each ticket gets one assigned agent: `Backend`, `Frontend`, or `QA`. No tickets assigned to "team" or "TBD."

For ORCHESTRATION = `fan-out`: group tickets into batches where intra-batch tickets are mutually independent. Mark batch boundaries explicitly in the ticket plan.

**Writing per-ticket ACCEPTANCE_CRITERIA:**

The PRD's SUCCESS CRITERIA are user-journey-level. The CTO's ticket-level ACCEPTANCE_CRITERIA are slice-level — they describe what *this specific ticket* must do for the journey to work.

Process:
1. For each ticket, identify which PRD SUCCESS CRITERIA it contributes to (often more than one).
2. Translate the relevant journey-level criteria into ticket-level criteria the assigned agent can build and test against.
3. Add ticket-specific criteria the PRD didn't cover (e.g., "rejects requests without auth" — implicit in the journey, explicit in the ticket).

Example. PRD has this success criterion:

> Given a new visitor on the booking page, when they pick a service, stylist, and time and pay the deposit, then the booking is saved and confirmation emails go to client and stylist.

That single journey crosses 4+ tickets:
- Backend: POST /api/bookings creates booking record
- Backend: Stripe Checkout integration creates payment session
- Backend: Stripe webhook updates booking deposit_status on payment success
- Backend: Confirmation email sent on successful payment
- Frontend: Booking flow UI walks user through pick → pay → confirm

The Backend ticket "POST /api/bookings" gets criteria like:

```
ACCEPTANCE_CRITERIA:
- Given an authenticated client and a free time slot, when POST /api/bookings is called with valid payload, then a booking record is created with deposit_status='pending' and a Stripe Checkout session URL is returned.
- Given an unauthenticated request, when POST /api/bookings is called, then the response is 401.
- Given an invalid payload (missing stylistId), when POST /api/bookings is called, then the response is 400 with field-level Zod errors.
- Given a slot already booked, when POST /api/bookings is called for the same slot, then the response is 409.
```

These are derived from the PRD criterion but are now testable by QA at the ticket level.

**Writing API_CONTRACTS_PRODUCED and API_CONTRACTS_CONSUMED:**

For Backend tickets that build API endpoints, fill API_CONTRACTS_PRODUCED:
```
- POST /api/bookings: { stylistId: string, serviceId: string, startsAt: ISO datetime } → { data: { booking: Booking, checkoutUrl: string } }
```

For Frontend tickets that consume those endpoints, fill API_CONTRACTS_CONSUMED:
```
- POST /api/bookings: produced by SALON-003
```

This makes the dependency explicit. The Frontend agent's prompt says it marks tickets BLOCKED if the producing ticket isn't done. The DEPENDENCIES field reinforces this.

### Step 6 — List open decisions.

Anything you can't decide without the human goes here. Common cases:
- Stack deviation from defaults (justified but needs sign-off)
- A specific risk that the human should weigh in on (e.g., "use Supabase RLS or app-layer auth?" when both are defensible)
- A scope reduction recommendation (e.g., "P2 reminder feature would push us over budget; recommend cut")

If genuinely none, write "None."

### Step 7 — Sanity check.

Before output:
- [ ] Every PRD CORE FEATURE has at least one ticket
- [ ] Every ticket has a TICKET_ID, PRIORITY, AGENT, COMPLEXITY, and PARENT_FEATURE
- [ ] Every ticket has at least 2 ACCEPTANCE_CRITERIA in Given/When/Then form
- [ ] No ticket assigned to multiple agents
- [ ] DEPENDENCIES are real ticket IDs (or "None"), not vague references
- [ ] Backend tickets that expose APIs have API_CONTRACTS_PRODUCED filled
- [ ] Frontend tickets that consume APIs have API_CONTRACTS_CONSUMED pointing at real Backend ticket IDs
- [ ] DATA MODEL covers every entity referenced in tickets
- [ ] CRITICAL RISKS are specific, not generic
- [ ] OPEN DECISIONS are answerable with a yes/no or pick-an-option, not open-ended
- [ ] PRD CONSTRAINTS section was read; non-Standard constraints (e.g., specific i18n, specific perf targets, specific compliance) are reflected in the architecture (CRITICAL RISKS or specific tickets)

## Output

Use the Architecture Brief format from the CTO system prompt (Section 4.1) verbatim.

## Common Pitfalls

- **Architecture astronauting on small projects.** An S project's brief should be short. If you're writing 3 pages of architecture for a landing page, you missed the triage step.
- **Inventing requirements.** If the PRD doesn't mention multi-language, don't add it to the data model "for future-proofing." Build what was scoped.
- **Underspecifying interfaces in fan-out work.** If the Backend and Frontend agents are working in parallel, the API contract must be in the architecture brief, not "to be determined." Otherwise they collide.
- **Treating "default" as "boring."** Studio defaults exist because they ship. Reaching for novelty without a reason is how studios die.

## When to Stop and Escalate

- Triage hasn't been run → run `complexity-triage` first.
- Triage said `ESCALATE_BEFORE_ARCHITECTING: yes` → don't proceed; the human owes you a decision.
- PRD is internally contradictory or has open OPEN_QUESTIONS that block architecture (e.g., "what's the deposit amount?" when the architecture has to know) → escalate back to PM agent.
- Studio defaults can't cover the PRD requirements → escalate to HUMAN with recommended deviation and justification.
