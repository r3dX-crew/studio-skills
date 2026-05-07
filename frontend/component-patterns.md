---
name: component-patterns
description: Load this skill when building any React component or page in Next.js App Router. Covers server vs client component decisions, data fetching patterns, composition, props design, and file organization. Use as the default reference for every Frontend ticket. Do NOT use for: form-specific patterns (use `form-patterns`), data-fetching deep dives (use `data-fetching`), or accessibility verification (use `accessibility-checklist`).
---

# Skill: component-patterns

## Purpose

Consistent component structure across every page, every project. The Frontend agent ships dozens of components per project — without patterns, the codebase becomes a museum of past decisions.

## Server vs Client Components

**Default: Server Component.** Faster, smaller bundle, can fetch data directly.

**Use `"use client"` ONLY when you need:**
- Hooks (`useState`, `useEffect`, `useReducer`, custom hooks)
- Browser APIs (`window`, `document`, `localStorage`)
- Event handlers (`onClick`, `onChange`, `onSubmit`)
- React Context consumers
- Animation libraries (Framer Motion, etc.)

**Decision flow:**

```
Does this component need interactivity or browser APIs?
├── No → Server Component (no directive)
└── Yes → Move client logic to the smallest possible leaf component
          The page can stay server, only the interactive bit is "use client"
```

**Bad pattern:**
```tsx
"use client"  // ❌ Whole page is now client

export default function BookingsPage() {
  const [filter, setFilter] = useState('all')
  const bookings = useBookings(filter)

  return (
    <div>
      <h1>Bookings</h1>
      <BookingFilter onChange={setFilter} />
      <BookingList bookings={bookings} />
    </div>
  )
}
```

**Good pattern:**
```tsx
// app/bookings/page.tsx — Server Component
import { BookingsView } from './BookingsView'

export default async function BookingsPage() {
  return (
    <div>
      <h1>Bookings</h1>
      <BookingsView />  {/* Client boundary inside */}
    </div>
  )
}

// app/bookings/BookingsView.tsx — Client Component
"use client"

export function BookingsView() {
  const [filter, setFilter] = useState('all')
  const { data: bookings } = useBookings(filter)

  return (
    <>
      <BookingFilter onChange={setFilter} />
      <BookingList bookings={bookings} />
    </>
  )
}
```

The page stays server, the heading stays server, only the interactive view is client.

## Data Fetching

**Server Components → fetch directly:**

```tsx
// app/stylists/page.tsx
import { createClient } from '@/lib/supabase/server'

export default async function StylistsPage() {
  const supabase = createClient()
  const { data: stylists } = await supabase.from('stylists').select('*')

  return (
    <div>
      {stylists?.map((stylist) => (
        <StylistCard key={stylist.id} stylist={stylist} />
      ))}
    </div>
  )
}
```

**Client Components → React Query:**

```tsx
// app/stylists/StylistAvailability.tsx
"use client"

import { useQuery } from '@tanstack/react-query'

export function StylistAvailability({ stylistId }: { stylistId: string }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['stylist-availability', stylistId],
    queryFn: async () => {
      const res = await fetch(`/api/stylists/${stylistId}/availability`)
      if (!res.ok) throw new Error('Failed to fetch availability')
      return res.json()
    },
  })

  if (isLoading) return <Skeleton />
  if (error) return <ErrorMessage error={error} />
  if (!data?.data) return <EmptyState />

  return <AvailabilityCalendar slots={data.data} />
}
```

**Never use `useEffect` for data fetching.** Use React Query.

## Loading, Error, Empty States

Every async component handles all three. No exceptions.

```tsx
"use client"

export function BookingList() {
  const { data, isLoading, error } = useBookings()

  if (isLoading) {
    return (
      <div className="space-y-2">
        {[1, 2, 3].map((i) => (
          <Skeleton key={i} className="h-16 w-full" />
        ))}
      </div>
    )
  }

  if (error) {
    return (
      <Alert variant="destructive">
        <AlertTitle>Failed to load bookings</AlertTitle>
        <AlertDescription>{error.message}</AlertDescription>
      </Alert>
    )
  }

  if (!data?.data || data.data.length === 0) {
    return (
      <EmptyState
        title="No bookings yet"
        description="Bookings will appear here once clients book appointments."
      />
    )
  }

  return (
    <ul className="space-y-2">
      {data.data.map((booking) => (
        <BookingCard key={booking.id} booking={booking} />
      ))}
    </ul>
  )
}
```

Use shadcn `<Skeleton>` for loading. Use shadcn `<Alert>` for errors. Build a reusable `<EmptyState>` component once and use it everywhere.

## File Organization

```
app/
├── (auth)/                    # Route group (no URL segment)
│   ├── login/
│   │   └── page.tsx
│   └── signup/
│       └── page.tsx
├── (dashboard)/               # Protected routes
│   ├── layout.tsx             # Auth check + dashboard chrome
│   ├── bookings/
│   │   ├── page.tsx           # Server Component
│   │   ├── BookingsView.tsx   # Client Component (if needed)
│   │   ├── BookingCard.tsx    # Used only here
│   │   └── new/
│   │       └── page.tsx
│   └── stylists/
│       ├── page.tsx
│       └── [id]/
│           └── page.tsx
└── layout.tsx                 # Root layout

components/
├── ui/                        # shadcn/ui components (don't edit unless customizing)
│   ├── button.tsx
│   ├── input.tsx
│   └── ...
├── shared/                    # Reusable across features
│   ├── EmptyState.tsx
│   ├── ErrorBoundary.tsx
│   ├── Skeleton.tsx
│   └── PageHeader.tsx
└── [feature]/                 # Feature-shared components
    └── BookingStatusBadge.tsx

lib/
├── api/                       # API client wrappers
│   └── bookings.ts
├── hooks/                     # Custom hooks
│   └── useBookings.ts
└── utils/
    └── formatDate.ts
```

**Rules:**
- A component used in only one page → live next to that page
- A component used by 2+ pages in one feature → live in `components/[feature]/`
- A component used across features → live in `components/shared/`
- Never put business logic in `components/ui/` — those are shadcn primitives

## Props Design

```tsx
// ✅ Good
interface BookingCardProps {
  booking: Booking
  onCancel?: (bookingId: string) => void
  className?: string
}

export function BookingCard({ booking, onCancel, className }: BookingCardProps) {
  return (
    <div className={cn("rounded-lg border p-4", className)}>
      {/* ... */}
    </div>
  )
}
```

**Rules:**
- Always type props with an `interface` (not inline)
- Pass entire objects, not individual fields, when 3+ fields are needed (`booking={booking}` not `bookingId={...} bookingDate={...}`)
- Make callbacks optional when reasonable; allow the component to be used without them
- Always accept `className` for layout flexibility — use `cn()` helper to merge with internal classes

## Composition Over Variants

**Bad — variant explosion:**
```tsx
<BookingCard variant="cancelled" hasPayment={true} isPast={false} canEdit={true} />
```

**Good — compose:**
```tsx
<BookingCard booking={booking}>
  {booking.status === 'cancelled' && <CancelledBadge />}
  {booking.payment && <PaymentInfo payment={booking.payment} />}
  {canEdit && <BookingActions booking={booking} />}
</BookingCard>
```

If a component has more than 3 boolean props, it's signaling that it should be composed instead.

## Server Actions vs API Routes

**Use Server Actions for:**
- Form submissions that don't need to be called from non-React code
- Mutations called from one place

**Use API Routes for:**
- Mutations called from multiple places
- Endpoints that webhooks or external services consume
- When you need fine-grained HTTP control

When in doubt, use API Routes — they're more portable and the Backend agent already has them set up.

## Common Pitfalls

- **Marking everything "use client"** because it's easier. Bundle size grows, performance degrades.
- **Fetching in `useEffect`.** Causes waterfalls and loading flashes. Use React Query or move to a server component.
- **Missing loading states.** Users see a blank page during data fetch. Always show skeleton or spinner.
- **Forgetting `key` props in lists.** React warning, occasional rendering bugs.
- **Inline styles instead of Tailwind.** Breaks consistency with the design system.
- **Building a custom button when shadcn has one.** Audit `components/ui/` before building.
- **Hardcoding API base URLs.** Use relative paths (`/api/...`) — works in dev and production.

## When to Stop and Escalate

- The Backend API contract doesn't match what the ticket implies → escalate to BACKEND
- A required shadcn component isn't installed and the architecture brief didn't list it → escalate to CTO with the specific component name
- The design implied by the ticket would create accessibility violations (e.g., custom modal without focus trap) → escalate to CTO with specifics
