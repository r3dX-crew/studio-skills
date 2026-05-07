---
name: test-plan-template
description: Load this skill the moment a new ticket arrives at the QA agent, BEFORE any code has been written by the engineering agents. It produces the test plan that becomes the contract between QA and the engineering agents — the engineering agents know what they're being tested against, and the QA agent knows what to verify on PR. Do NOT use for: reviewing PRs that already exist (use `pr-acceptance-review`), writing the actual test code (use `integration-test-patterns` or `e2e-test-patterns`), or bug investigation (use `bug-report-template`).
---

# Skill: test-plan-template

## Purpose

Produce a test plan for every ticket before the engineering agent starts coding. This serves three functions:

1. **Forces the QA agent to read acceptance criteria carefully.** If the criteria are ambiguous, this is when it surfaces — before code is written, not after.
2. **Tells the engineering agent what tests will run.** They write code that passes those tests by design, not by retrofitting.
3. **Becomes the rubric for PR review.** When the PR arrives, the QA agent grades it against the plan, not against re-read criteria (which drift).

A test plan written after the code is half-built is worth a fraction of one written first.

## When to Run This Skill

Run when the QA agent receives:
- A new ticket from the CTO agent's ticket plan
- A revised ticket where acceptance criteria have changed
- A ticket flagged for re-test after a previous PR failed

Don't run this skill on:
- A PR being submitted (use `pr-acceptance-review`)
- A bug fix that doesn't change acceptance criteria (the original test plan still applies; just add the regression test)

## Process

### Step 1 — Copy acceptance criteria verbatim.

Open the ticket. Copy every line of ACCEPTANCE CRITERIA into the test plan's `ACCEPTANCE_CRITERIA_TO_VERIFY` section. Do not paraphrase. Do not "improve the wording." The acceptance criteria are the contract — your test plan tests against them, not against your interpretation.

If a criterion is ambiguous, **stop and escalate**. Don't guess. An ambiguous criterion means the PM agent left work on the table; the CTO needs to send it back, not the QA agent paper over it.

Examples of ambiguous criteria:
- "User can manage their bookings" → vague verb. What's "manage"? Cancel, edit, view? Escalate.
- "Reasonable performance" → no measurable target. Escalate.
- "Works on mobile" → no breakpoints specified. Escalate (unless the ticket links to a responsive-design spec).

### Step 2 — Decide the test layers.

For each criterion, decide which layer(s) test it. Most criteria need 2+ layers.

**Unit test layer:**
- Pure functions, validators, formatters
- Service-layer business logic
- Component logic that has branches (loading, error, empty)

**Integration test layer:**
- API routes (request → response, including auth and validation)
- Database operations through the service layer
- Webhook handlers

**E2E (Playwright) test layer:**
- Critical user journeys (signup → first action → confirmation)
- Cross-feature flows (checkout flow, booking flow)
- Anything where the bug-cost of a regression is high

**Heuristic for layer choice:**

| Type of risk | Layer |
|---|---|
| "This function returns wrong values" | Unit |
| "This API returns wrong status codes or shapes" | Integration |
| "User can't complete the booking flow" | E2E |
| "Login is broken in production" | E2E (always) |
| "Edge case in date math" | Unit |

Don't write E2E tests for everything. They're slow, brittle, and expensive. E2E covers the journeys that, if broken, mean the product failed.

### Step 3 — Enumerate test cases per criterion.

For each criterion, list the concrete test cases. Each test case has:
- A description of what it tests
- The expected behavior
- The layer it lives in

Format:

```
1. <Description> — <expected behavior> — <layer>
```

Example for criterion "User can book an appointment with deposit":

```
1. Successful booking creates a record with deposit_status='pending' — Integration
2. Successful booking sends confirmation email to client — Integration
3. Stripe checkout session is created with correct amount and currency — Integration
4. Booking conflict (same slot already booked) returns 409 — Integration
5. Unauthenticated request returns 401 — Integration
6. Invalid request body (missing stylistId) returns 400 with field error — Integration
7. End-to-end: user signs up, picks slot, pays deposit, sees confirmation page — E2E
8. End-to-end: user picks slot, abandons checkout, slot remains available — E2E
```

### Step 4 — Add edge cases.

The acceptance criteria cover the happy path and obvious failure modes. Edge cases catch the bugs that ship to production.

Standard edge case checklist (consider each, include those that apply):

**Empty / missing inputs:**
- Empty strings where strings are expected
- Empty arrays/lists where arrays expected
- Null vs undefined vs missing keys
- Whitespace-only input

**Boundary values:**
- Zero, negative numbers, very large numbers
- Empty arrays (length 0) and arrays of one item
- Strings at min and max length
- Dates at year boundaries, DST transitions, leap years

**Concurrency:**
- Two users trying to claim the same resource (race condition)
- Same user submitting the same form twice (double-submit)
- Concurrent reads while a write is in flight

**State / lifecycle:**
- Already-deleted resources
- Already-completed actions (idempotency)
- Stale data (resource changed between fetch and submit)
- Expired sessions / tokens

**Network / external services:**
- Stripe webhook arrives twice (idempotency)
- Email provider down (fail gracefully or retry?)
- Database connection drops mid-transaction
- API timeout (what does the user see?)

**Security:**
- Authorization: user A trying to access user B's data
- SQL injection (parametrized queries?)
- XSS (escaping in rendered output?)
- CSRF (state-changing requests have proper headers?)

Not every edge case applies to every ticket. Cherry-pick the ones that match the ticket's surface area. For a "create booking" ticket, the relevant ones are likely: concurrency (double-book), already-completed (already-paid booking), stale data (slot taken between fetch and submit), authorization (booking under wrong user_id).

### Step 5 — Identify fixtures needed.

Tests need consistent test data. List what's needed:

```
- Stylist fixture: 1 active stylist with 9-5 working hours, 1 inactive stylist
- Service fixture: 3 services at €30, €50, €80
- Bookings fixture: 1 existing booking 2 hours from now (for conflict test)
- User fixture: 1 authenticated client user, 1 unauthenticated session
```

If the project already has fixtures (check L2 memory), reuse them. Don't create parallel fixture sets.

### Step 6 — Mark out-of-scope explicitly.

What you're NOT testing in this plan, and why. Examples:

```
- Stripe webhook signature verification — covered in ticket #34's test plan
- Email template rendering — covered in component tests for Email components
- Stylist availability algorithm — covered in unit tests in ticket #28
```

This prevents the QA agent from re-testing things and prevents gaps when reviewers assume coverage exists elsewhere.

### Step 7 — Sanity check.

Before output, verify:
- [ ] Every acceptance criterion appears verbatim in `ACCEPTANCE_CRITERIA_TO_VERIFY`
- [ ] Every criterion has at least one test case mapped to it
- [ ] Test layer assignments are sensible (no E2E for unit-testable utilities, no unit tests for pure HTTP behavior)
- [ ] At least 2-3 edge cases listed (not zero — every feature has edge cases)
- [ ] Out-of-scope section is honest (don't hide gaps by listing them as "out of scope")

## Common Pitfalls

- **Paraphrasing acceptance criteria.** Loses the contract.
- **Skipping edge cases on small tickets.** Even a 1-criterion ticket has edge cases worth listing.
- **Writing the test plan after seeing the code.** The plan now reflects the implementation, not the spec. Tests will pass by being a mirror of the code, not a check against the requirement.
- **Listing test cases at implementation level.** "Test that `useBookings` hook returns data" tests implementation. "Test that the bookings list shows three bookings when three exist in the database" tests behavior.
- **Over-planning small tickets.** A 5-line config change does not need 20 test cases. Right-size the plan.

## Output

Use the Test Plan format from the QA system prompt (Section 4.1) verbatim.

## When to Stop and Escalate

- Acceptance criteria are ambiguous or contradictory → escalate to CTO before writing the plan.
- The ticket has no acceptance criteria at all (just a title and description) → escalate to PM via CTO.
- A criterion implies functionality that's not in the architecture brief (e.g., references an integration that doesn't exist yet) → escalate to CTO.
- The ticket is so large that a sensible test plan would exceed ~30 test cases → escalate to CTO; the ticket should be split.
