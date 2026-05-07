---
name: integration-feasibility
description: Load this skill when producing SECTION 1 (Integration Feasibility) of the Research Brief. Triggers when the PRD names third-party integrations (APIs, SaaS providers, payment processors, HR systems, communication platforms, etc.). Produces a per-integration assessment of auth model, rate limits, capabilities mapped to PRD features, hard limitations, and an architecture recommendation. Do NOT use for: compliance research (use `compliance-landscape`), supporting document analysis (use `document-extraction`), or competitive analysis (use `competitive-context`).
---

# Skill: integration-feasibility

## Purpose

For every third-party integration the PRD names, answer the only three questions the CTO actually needs to architect around it:

1. Can this integration do what the PRD asks of it?
2. What can it NOT do that the PRD assumes it can?
3. How should the architecture handle its specific limitations?

Anything beyond this is padding. The CTO doesn't need a feature tour of the API; they need the deltas between "what the brief assumes" and "what the API actually delivers."

## When to Run

Run when the PRD's CORE FEATURES, ASSUMPTIONS, or CONSTRAINTS section names any third-party service:
- HR systems (BambooHR, Personio, HiBob, Workday, etc.)
- Payment providers (Stripe, Adyen, Mollie, etc.) — only if non-default
- Communication (Slack, Teams, Discord, Telegram)
- Email (Resend, SendGrid, Postmark) — only if non-default
- Storage / file (Dropbox, Google Drive, S3) — only if non-default
- Calendars (Google Calendar, Outlook, Cal.com)
- CRMs (HubSpot, Salesforce)
- Time tracking (Toggl, Harvest, Clockify, Gryzzly)
- Authentication providers beyond magic-link (Auth0, Okta, Azure AD)
- Any other named third-party API

Do not run for studio-default integrations (Stripe Checkout, Resend, Supabase, Vercel) unless the PRD imposes a non-default usage pattern. The studio already knows those.

## Process — Per Integration

### Step 1 — Read the API documentation.

Find the canonical docs URL. Skim the auth section, the rate limits section, and the resource catalog. This is a 10-15 minute read per integration, not a deep dive.

If docs are paywalled, partner-gated, or require a sandbox account the studio doesn't have, escalate — do not guess at capabilities.

### Step 2 — Map PRD requirements to API capabilities.

For each CORE FEATURE that touches this integration, check: does the API expose what the feature needs?

Use a binary mapping:
- ✓ — fully supported by the API
- ✗ — not supported by the API; the feature must be built differently or descoped
- ⚠ — partially supported; works for the common case but has edge cases

Example, for a feature "BambooHR sync — pull employee roster":
- `GET /v1/employees` ✓ — returns full roster with employment dates
- Filtering by termination date ⚠ — supported but only via custom report, not query param

Don't list every API endpoint. List the ones that map to PRD features.

### Step 3 — Identify hard limitations.

These are the architecture-changing facts. Look for:

**Auth model:**
- Per-tenant install vs per-app install — affects multi-tenant architecture
- OAuth scope granularity — affects what the user must consent to
- Token lifetime and refresh strategy — affects long-running syncs

**Rate limits:**
- Calls per minute / hour / day
- Per-tenant or shared across the studio
- Compare against PRD's expected usage; flag if PRD volume exceeds limit

**Data freshness:**
- Webhooks available? For which events?
- Polling required? At what interval?
- Implications for "real-time" requirements in the PRD

**Capability gaps:**
- Resources mentioned in the PRD that don't exist in the API
- Operations the PRD assumes (e.g., bulk update) that the API doesn't support

**Vendor risk:**
- Has the vendor announced deprecation of any endpoint the PRD relies on?
- Is the API in beta / preview / unstable?
- Pricing model changes that could affect studio's cost calculus

### Step 4 — Write the per-integration block.

Match the output format exactly:

```
<Integration name>:
- Auth model: <brief description, including per-tenant vs per-app>
- Rate limits: <relevant numbers; flag if PRD volume exceeds>
- Capabilities relevant to brief:
  - <PRD feature> ✓/✗/⚠ — <one-line note on the mapping>
  - ...
- Limitations:
  - <hard limitation that affects architecture>
  - ...
- Recommendation: <one line: how to architect around this — read-only sync vs bidirectional, polling cadence, queue with retry, etc.>
```

Keep each block under ~12 lines. If you need more space, you're including details the CTO doesn't need at architecture stage.

### Step 5 — Cross-integration interactions.

After per-integration blocks, check for interactions:

- Two integrations writing to the same domain object? (e.g., BambooHR and a time tracker both updating employee state — who wins?)
- Webhook + polling on the same data? (Race conditions)
- Auth token sharing across integrations from the same vendor? (Often not allowed)

If interactions exist, add a final paragraph at the end of SECTION 1:

```
Cross-integration notes:
- <interaction>: <implication for architecture>
```

If none, omit this paragraph.

## Anti-Patterns

**Reciting the API docs.** The CTO can read docs. Your job is the deltas — what changes vs. what they would assume.

**Listing every endpoint.** If the PRD doesn't ask for it, the CTO doesn't need to know it exists.

**Vague recommendations.** "Use it carefully" is not a recommendation. "Read-only sync; webhook-first with 1-hour polling fallback; queue writes with idempotency keys to handle duplicate webhooks" is.

**Defending choices the studio defaults already made.** If the PRD uses Stripe Checkout in standard mode, don't research Stripe — that's studio-defaults territory. Only research Stripe if the PRD imposes something unusual (e.g., Stripe Connect, manual capture, multi-currency settlement).

**Guessing.** If you can't find authoritative docs for something the PRD names, escalate. Do not invent rate limits or auth models.

## Worked Example — Slack integration

Brief context: PRD says "Slack notifications: DM employees on request status, channel post for HR on new requests." Single-tenant install per agency.

Research output:

```
Slack:
- Auth model: OAuth 2.0, per-tenant install (each agency installs the app to
  their workspace). Bot token issued per workspace; user tokens not required
  for stated features.
- Rate limits: Web API tier 3 (50+ req/min per workspace). Well above expected
  usage (~10s of notifications/day per agency).
- Capabilities relevant to brief:
  - chat.postMessage to user DM ✓ — direct message via user ID
  - chat.postMessage to channel ✓ — channel post via channel ID
  - User ID lookup by email ✓ — users.lookupByEmail (employee email → Slack user)
- Limitations:
  - Email-to-user lookup requires users:read.email scope; some workspaces deny
    by policy. Fallback: user manually links Slack handle in profile.
  - Cannot post to private channels the bot hasn't been invited to.
- Recommendation: per-workspace OAuth install at agency onboarding. Store bot
  token encrypted (Supabase Vault). Email-based lookup with manual-link fallback.
  Do NOT auto-invite to private channels — surface "channel not configured" error
  in HR view.
```

Notice what's NOT in the output: a tour of Slack's API, mention of slash commands or interactive components (not in PRD), block kit formatting (CTO will decide), event subscriptions (not needed for outbound notifications). Only what affects architecture.

## When to Stop and Escalate

- API docs are paywalled or require a sandbox account the studio doesn't have → escalate to HUMAN with the specific access blocker
- The integration is fundamental to a CORE FEATURE but is being deprecated by the vendor → escalate to CTO; the PRD may need scope change
- The integration's rate limits cannot support the PRD's expected volume → escalate to CTO with the specific math (X agencies × Y events × Z calls = exceeds N/min limit)
- The integration's auth model conflicts with the studio's standard tenant model (e.g., requires per-user OAuth when the PRD has per-tenant assumptions) → escalate to CTO with the specific conflict
