---
name: api-patterns
description: Load this skill when building API routes in Next.js App Router. Covers request validation, response shapes, error handling, authentication middleware, and route organization. Use for any new endpoint or when modifying existing ones. Do NOT use for: Hono standalone APIs (separate skill), database schema design (use `schema-design`), or auth provider setup (use `auth-integration`).
---

# Skill: api-patterns

## Purpose

Consistent API routes that the Frontend agent can consume without surprises. Every route in the studio follows these patterns — deviating creates integration friction and review friction.

## Standard Route Structure

Every API route follows this three-layer pattern:

```
route handler (app/api/.../route.ts)
    ↓ validates input, calls service
service function (lib/[feature]/[feature].service.ts)
    ↓ contains business logic, calls db
database function (lib/[feature]/[feature].db.ts)
    ↓ contains queries, returns typed results
```

Never collapse these layers. A route handler that contains SQL is untestable and unreadable.

## Standard Route Handler

```typescript
// app/api/bookings/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { z } from 'zod'
import { createBooking } from '@/lib/bookings/bookings.service'
import { getSession } from '@/lib/supabase/auth'

const createBookingSchema = z.object({
  stylistId: z.string().uuid(),
  serviceId: z.string().uuid(),
  startsAt: z.string().datetime(),
})

export async function POST(request: NextRequest) {
  try {
    // 1. Auth check (if route is protected)
    const session = await getSession()
    if (!session) {
      return NextResponse.json(
        { error: 'Unauthorized', code: 'UNAUTHORIZED' },
        { status: 401 }
      )
    }

    // 2. Parse and validate body
    const body = await request.json()
    const parsed = createBookingSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json(
        { error: 'Invalid request', code: 'VALIDATION_ERROR', details: parsed.error.flatten() },
        { status: 400 }
      )
    }

    // 3. Call service
    const booking = await createBooking({
      userId: session.user.id,
      ...parsed.data,
    })

    // 4. Return result
    return NextResponse.json({ data: booking }, { status: 201 })

  } catch (error) {
    // 5. Handle known errors
    if (error instanceof BookingConflictError) {
      return NextResponse.json(
        { error: 'Time slot unavailable', code: 'BOOKING_CONFLICT' },
        { status: 409 }
      )
    }

    // 6. Log and return generic error for unknown errors
    console.error('[POST /api/bookings]', error)
    return NextResponse.json(
      { error: 'Internal server error', code: 'INTERNAL_ERROR' },
      { status: 500 }
    )
  }
}
```

## Standard Response Shape

Every response follows this envelope:

```typescript
// Success
{ data: T }                              // Single resource
{ data: T[] }                            // Collection
{ data: T[], meta: { total: number } }   // Paginated collection

// Error
{
  error: string        // Human-readable message
  code: string         // Machine-readable code (SCREAMING_SNAKE_CASE)
  details?: unknown    // Optional: Zod flatten output, field errors, etc.
}
```

**Never return raw data without the envelope.** The Frontend agent relies on consistent `data` and `error` keys.

**Standard error codes:**
- `UNAUTHORIZED` — Not logged in
- `FORBIDDEN` — Logged in but no permission
- `NOT_FOUND` — Resource doesn't exist
- `VALIDATION_ERROR` — Input failed Zod validation
- `BOOKING_CONFLICT` — Domain-specific conflict (name these per domain)
- `INTERNAL_ERROR` — Catch-all for unexpected errors

## Standard Service Function

```typescript
// lib/bookings/bookings.service.ts
import { createBookingRecord, getBookingById } from './bookings.db'
import { sendBookingConfirmation } from '@/lib/email/email.service'
import type { CreateBookingInput, Booking } from './bookings.types'

export async function createBooking(input: CreateBookingInput): Promise<Booking> {
  // 1. Business logic validation (beyond what Zod handles)
  const isAvailable = await checkSlotAvailability(input.stylistId, input.startsAt)
  if (!isAvailable) {
    throw new BookingConflictError(`Stylist ${input.stylistId} is not available at ${input.startsAt}`)
  }

  // 2. Database operation
  const booking = await createBookingRecord(input)

  // 3. Side effects (email, notifications, etc.)
  await sendBookingConfirmation(booking)

  return booking
}

export class BookingConflictError extends Error {
  constructor(message: string) {
    super(message)
    this.name = 'BookingConflictError'
  }
}
```

Key rules:
- Service functions throw typed errors, not return error objects
- Side effects (email, webhooks) happen in the service, not the route handler
- Service functions are fully unit-testable without HTTP context

## Standard Database Function

```typescript
// lib/bookings/bookings.db.ts
import { createClient } from '@/lib/supabase/server'
import type { CreateBookingInput, Booking } from './bookings.types'

export async function createBookingRecord(input: CreateBookingInput): Promise<Booking> {
  const supabase = createClient()

  const { data, error } = await supabase
    .from('bookings')
    .insert({
      client_id: input.userId,
      stylist_id: input.stylistId,
      service_id: input.serviceId,
      starts_at: input.startsAt,
      deposit_status: 'pending',
    })
    .select()
    .single()

  if (error) throw new Error(`Failed to create booking: ${error.message}`)
  return data
}
```

Key rules:
- Always check `error` from Supabase client — never assume success
- Use `.select()` after `.insert()` / `.update()` to return the created/updated record
- Return typed results — define types in `[feature].types.ts`

## Route Organization

```
app/api/
├── bookings/
│   ├── route.ts              # GET /api/bookings, POST /api/bookings
│   └── [id]/
│       └── route.ts          # GET /api/bookings/:id, PATCH, DELETE
├── stylists/
│   ├── route.ts
│   └── [id]/
│       ├── route.ts
│       └── availability/
│           └── route.ts      # GET /api/stylists/:id/availability
└── webhooks/
    └── stripe/
        └── route.ts          # POST /api/webhooks/stripe
```

## Webhook Routes (Stripe, etc.)

Webhooks are different from regular API routes — they come from external services, not authenticated users.

```typescript
// app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { handleStripeEvent } from '@/lib/stripe/stripe.service'

export async function POST(request: NextRequest) {
  const body = await request.text() // Raw body for signature verification
  const signature = request.headers.get('stripe-signature')

  if (!signature) {
    return NextResponse.json({ error: 'Missing signature' }, { status: 400 })
  }

  let event: Stripe.Event
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch (error) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 })
  }

  // Handle the event
  await handleStripeEvent(event)

  return NextResponse.json({ received: true })
}

// CRITICAL: Disable body parsing for webhook routes
export const config = {
  api: { bodyParser: false }
}
```

## Environment Variables Pattern

When a new env var is needed, document it in NOTES_FOR_CTO_REVIEW:

```
New env vars required:
- STRIPE_WEBHOOK_SECRET: Get from Stripe Dashboard → Webhooks → your endpoint → Signing secret
- RESEND_API_KEY: Get from Resend Dashboard → API Keys
```

Never hardcode values. Never commit `.env` files.

## Common Pitfalls

- **Forgetting `.select()` after insert/update.** Supabase returns null data without it.
- **Not verifying webhook signatures.** Every webhook must verify the signature before processing.
- **Throwing in the route handler instead of the service.** Route handlers catch; services throw.
- **Returning different shapes for success vs error.** Always use the envelope.
- **Missing `await` on async Supabase calls.** TypeScript won't always catch this.
- **Using `req.json()` twice.** It can only be consumed once — parse it once at the top.

## When to Stop and Escalate

- Ticket requires an integration not in the architecture brief → escalate to CTO
- Two endpoints need to share a type that doesn't exist yet → define it in `types/` and note it for the Frontend agent
- A schema change is needed mid-ticket that wasn't in the migration plan → escalate to CTO before touching the database
