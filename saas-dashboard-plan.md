# SaaS Dashboard / Admin Panel - Portfolio Project Plan

## Project Overview
**Name:** `saas-dashboard` (working title - can be renamed)
**Stack:** Next.js 15 (App Router), TypeScript, Tailwind CSS, Prisma ORM, PostgreSQL, NextAuth v5, Stripe
**Target:** Upwork portfolio flagship demonstrating full-stack SaaS capabilities

---

## Goals
- [ ] Production-ready SaaS dashboard with auth, organizations, billing, and admin features
- [ ] Clean, deployable code with comprehensive README for portfolio presentation
- [ ] Demonstrates: Next.js 15 App Router, Server Actions, RSC, middleware, Prisma, Stripe webhooks, RBAC
- [ ] Accessible, responsive, dark mode support

## Non-Goals
- No real-time features (WebSockets) - keep it simple
- No complex UI builders or drag-drop
- No multi-region deployment complexity

---

## Architecture

### Tech Stack
| Layer | Technology |
|-------|------------|
| Framework | Next.js 15 (App Router, Server Components) |
| Language | TypeScript (strict mode) |
| Styling | Tailwind CSS + shadcn/ui components |
| Database | PostgreSQL via Prisma ORM |
| Auth | NextAuth v5 (credentials, OAuth, magic links) |
| Payments | Stripe (Subscriptions, Checkout, Portal, Webhooks) |
| Validation | Zod + React Hook Form |
| Charts | Recharts |
| Icons | Lucide React |
| Utils | clsx, tailwind-merge, date-fns |

### Project Structure
```
src/
├── app/
│   ├── (auth)/          # Login, register, password reset
│   ├── (dashboard)/     # Protected dashboard routes
│   │   ├── organizations/
│   │   ├── settings/
│   │   ├── billing/
│   │   └── admin/
│   ├── api/
│   │   ├── auth/        # NextAuth routes
│   │   ├── stripe/      # Webhooks, checkout, portal
│   │   └── organizations/
│   └── layout.tsx
├── components/
│   ├── ui/              # shadcn/ui base components
│   ├── dashboard/       # Dashboard-specific components
│   └── forms/           # Form components
├── lib/
│   ├── auth.ts          # NextAuth config
│   ├── prisma.ts        # Prisma client
│   ├── stripe.ts        # Stripe client
│   ├── utils.ts         # cn(), formatters
│   └── validations/     # Zod schemas
├── hooks/               # Custom React hooks
├── types/               # TypeScript types
└── middleware.ts        # Auth protection
```

---

## Database Schema (Prisma)

### Core Models
- **User** - Authentication, profile, global role
- **Account/Session/VerificationToken** - NextAuth required tables
- **Organization** - Multi-tenant containers (name, slug, logo, owner)
- **OrganizationMember** - User ↔ Org many-to-many with roles (OWNER, ADMIN, MEMBER)
- **Subscription** - Stripe integration (customer ID, subscription ID, price ID, plan, status)

### Enums
- `Role` (ADMIN, MEMBER) - Global platform role
- `OrgRole` (OWNER, ADMIN, MEMBER) - Per-organization role
- `Plan` (FREE, PRO, ENTERPRISE)
- `SubStatus` (ACTIVE, PAST_DUE, CANCELED, TRIALING)

---

## Features & Implementation Order

### Phase 1: Foundation (Week 1)
- [ ] Project setup with all dependencies
- [ ] Prisma schema + migrations
- [ ] NextAuth v5 configuration (credentials + GitHub OAuth)
- [ ] Middleware for route protection
- [ ] Base UI components (shadcn/ui: button, input, card, dropdown, table, dialog, toast)
- [ ] Layout: Sidebar navigation, header, user menu
- [ ] Dark mode + responsive design

### Phase 2: Auth & Organizations (Week 1-2)
- [ ] Login / Register / Password reset pages
- [ ] Email verification flow
- [ ] Organization creation + switching
- [ ] Organization settings (name, logo, slug)
- [ ] Member invitation + role management (OWNER/ADMIN/MEMBER)
- [ ] Role-based access control (RBAC) helpers

### Phase 3: Billing & Subscriptions (Week 2)
- [ ] Stripe integration (client + server)
- [ ] Pricing page with plan comparison
- [ ] Checkout session creation (Pro/Enterprise)
- [ ] Stripe Customer Portal (manage subscription)
- [ ] Webhooks: subscription.created, updated, deleted, invoice.payment_failed
- [ ] Subscription status sync to database
- [ ] Usage-based features (feature flags per plan)

### Phase 4: Dashboard & Polish (Week 2-3)
- [ ] Overview dashboard with metrics cards
- [ ] Charts (Recharts): revenue, users, activity
- [ ] Settings pages: Profile, Security (2FA placeholder), Notifications
- [ ] Admin panel: User management, organization overview
- [ ] Empty states, loading skeletons, error boundaries
- [ ] SEO metadata, Open Graph tags
- [ ] Deployment configuration (Vercel + Neon/PostgreSQL)

### Phase 5: Portfolio Polish (Week 3)
- [ ] Comprehensive README with:
  - Project overview & live demo link
  - Architecture diagram
  - Setup instructions (local + production)
  - Environment variables reference
  - Deployment guide
  - Demo credentials
- [ ] Screenshots/GIFs for portfolio
- [ ] License (MIT)
- [ ] Contributing guide (optional)

---

## Environment Variables Required
```env
# Database
DATABASE_URL="postgresql://..."

# NextAuth
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="http://localhost:3000"

# OAuth (optional)
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_PUBLISHABLE_KEY="pk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
STRIPE_PRICE_ID_PRO="price_..."
STRIPE_PRICE_ID_ENTERPRISE="price_..."

# Email (optional - for verification)
EMAIL_SERVER_HOST=""
EMAIL_SERVER_PORT=""
EMAIL_SERVER_USER=""
EMAIL_SERVER_PASSWORD=""
EMAIL_FROM=""
```

---

## Deployment Targets
- **Frontend:** Vercel (recommended for Next.js)
- **Database:** Neon (serverless PostgreSQL) or Supabase
- **Email:** Resend or SendGrid (optional)
- **Monitoring:** Vercel Analytics + Sentry (optional)

---

## Risks & Mitigations
| Risk | Mitigation |
|------|------------|
| Stripe webhook complexity | Use Stripe CLI for local testing; implement idempotency |
| NextAuth v5 beta changes | Pin version; follow migration guide if needed |
| Prisma migration issues | Use `prisma migrate dev` locally; `prisma migrate deploy` in CI |
| Time overrun | Phase 1-2 are core; Phase 3-4 can be simplified if needed |

---

## Success Criteria
- [ ] Deploys successfully to Vercel with Neon DB
- [ ] Auth flow works end-to-end (register → verify → login → dashboard)
- [ ] Organization create/switch/invite works
- [ ] Stripe Checkout → Subscription → Portal flow works
- [ ] RBAC enforced on API routes and UI
- [ ] README enables any developer to run locally in <10 min
- [ ] Code passes `npm run lint` and `npm run build` with no errors