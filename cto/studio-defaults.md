---
name: studio-defaults
description: Load this skill when making any stack decision. These are the studio's default technology choices for every project. A project must explicitly override a default in the PRD or architecture brief — silence means the default applies. Load before `prd-to-architecture`. Also load when the Backend or Frontend agent needs to know the studio's preferred tools, providers, or patterns.
---

# Skill: studio-defaults

## Purpose

Eliminate decision fatigue on solved problems. Every project that uses studio defaults ships faster, costs less to maintain, and benefits from accumulated studio knowledge. Deviation is allowed but must be justified in the architecture brief's OPEN DECISIONS FOR HUMAN section.

If a PRD says "use AWS" without justification → flag it. If a PRD says "use AWS because the client already has an enterprise contract and SSO requirements tied to AWS IAM" → that's a justified override.

---

## Stack Defaults

### Frontend
- **Framework**: Next.js (App Router)
- **Hosting**: Vercel
- **Styling**: Tailwind CSS
- **Component library**: shadcn/ui
- **State management**: Zustand (client state), React Query (server state)
- **Forms**: React Hook Form + Zod
- **Language**: TypeScript (strict mode)

### Backend
- **Runtime**: Node.js
- **Framework**: Next.js API routes (for simple projects) or Hono (for standalone APIs)
- **Language**: TypeScript (strict mode)
- **Validation**: Zod (shared schemas between frontend and backend where possible)

### Database
- **Primary**: Supabase (Postgres + pgvector + Row Level Security)
- **ORM**: Prisma (for complex schemas) or Supabase client directly (for simple projects)
- **Migrations**: Prisma Migrate or Supabase migrations
- **Vector search**: pgvector via Supabase (for AI/RAG features)
- **Caching**: Redis (via Upstash for serverless, self-hosted for VPS deployments)

### Authentication
- **Provider**: Supabase Auth
- **Default method**: Magic link (email)
- **Secondary method**: Google OAuth (if client requests social login)
- **Session management**: Supabase handles it
- **Authorization**: Supabase Row Level Security (RLS) for data-layer auth

### Payments
- **Provider**: Stripe
- **Default integration**: Stripe Checkout (hosted payment page)
- **Subscriptions**: Stripe Billing + webhooks
- **One-time payments**: Stripe Checkout in payment mode
- **Deposits**: Stripe PaymentIntents with manual capture
- **Currency**: EUR by default, configurable per project
- **Webhook handler**: Supabase Edge Function or Next.js API route

### Email (Transactional)
- **Provider**: Resend
- **Templates**: React Email
- **Use for**: Welcome emails, magic links, booking confirmations, reminders, receipts
- **NOT for**: Marketing campaigns (use a dedicated tool)

### File Storage
- **Provider**: Supabase Storage
- **Use for**: User uploads, generated documents, assets
- **CDN**: Supabase Storage CDN (built in)

### Observability
- **LLM observability**: Langfuse (self-hosted on studio desktop stack)
- **Error tracking**: Sentry (free tier for client projects)
- **Logging**: Vercel logs (frontend) + structured console logs (backend)
- **Uptime monitoring**: Better Uptime (free tier)

### AI / LLM
- **Primary provider**: Anthropic (Claude)
- **Default model**: claude-sonnet-4-5 (balance of cost and quality)
- **Heavy reasoning**: claude-opus-4-5 (CTO agent, architecture decisions only)
- **High volume / simple tasks**: claude-haiku-4-5 (QA agent, classification, extraction)
- **SDK**: Anthropic TypeScript SDK
- **Prompt management**: Langfuse (version prompts, track performance)
- **Embeddings**: Supabase pgvector + Anthropic embeddings API

### Infrastructure (Client Projects)
- **Frontend**: Vercel (automatic from GitHub)
- **Backend**: Vercel (API routes) or Railway (standalone services)
- **Database**: Supabase (managed Postgres)
- **Studio internal**: Desktop Docker stack (Postgres, Redis, n8n, pgAdmin)
- **Secrets**: Doppler (development) → Vercel env vars (production)

### CI/CD
- **Platform**: GitHub Actions
- **Pipeline**: lint → type-check → test → deploy
- **Branch strategy**: `main` = production, `dev` = staging, feature branches for work
- **Deploy**: Automatic on merge to `main` via Vercel/Railway GitHub integration

### Domain & DNS
- **DNS**: Cloudflare
- **SSL**: Cloudflare (automatic)
- **Studio internal tunnel**: Cloudflare Tunnel (`cloudflared`)

---

## Default Project Structure

### Next.js project (standard)
```
/
├── app/                    # Next.js App Router pages
│   ├── (auth)/            # Auth routes group
│   ├── (dashboard)/       # Protected routes group
│   └── api/               # API routes
├── components/            # Shared UI components
│   ├── ui/                # shadcn/ui components
│   └── [feature]/         # Feature-specific components
├── lib/                   # Shared utilities
│   ├── supabase/          # Supabase client + types
│   ├── stripe/            # Stripe helpers
│   └── validations/       # Zod schemas
├── hooks/                 # Custom React hooks
├── types/                 # TypeScript types
└── emails/                # React Email templates
```

### Supabase project structure
```
supabase/
├── migrations/            # Database migrations (versioned)
├── functions/             # Edge Functions (webhooks, crons)
└── seed.sql               # Development seed data
```

---

## Pricing Implications

These defaults are chosen to minimize cost at small scale and scale gracefully:

| Service | Free tier | Paid trigger |
|---|---|---|
| Vercel | Hobby (generous) | Team features, bandwidth |
| Supabase | 500MB DB, 1GB storage | >500MB or >50K MAU |
| Stripe | No monthly fee | 2.9% + 30¢ per transaction |
| Resend | 3,000 emails/mo | >3K emails/mo |
| Upstash Redis | 10K commands/day | >10K commands/day |
| Sentry | 5K errors/mo | >5K errors/mo |
| GitHub Actions | 2,000 min/mo | >2,000 min/mo |

For most $3.5K–$7K MVPs, free tiers cover the first 3–6 months post-launch.

---

## Override Rules

A default can be overridden when:
1. The client has an existing contract with a different provider (e.g., AWS, Azure) that can't be changed
2. A regulatory requirement mandates a specific provider or region
3. The project's performance requirements exceed what the default can handle
4. The client's team will own the codebase post-handoff and has existing expertise in a different stack

An override is NOT justified by:
- Personal preference ("I like MongoDB better")
- Novelty ("Let's try Bun")
- Vague future-proofing ("We might need to scale to millions of users")

Every override must appear in the architecture brief's OPEN DECISIONS FOR HUMAN with the justification. The human approves it before the Backend agent starts building.

---

## What This Skill Does NOT Cover

- Specific API integration patterns (covered in individual skill files per integration)
- Agent-to-agent communication protocols (covered in orchestration skills)
- Client-specific configurations (covered in per-project L2 memory)
- Security hardening beyond defaults (covered in `escalation-criteria` skill)
