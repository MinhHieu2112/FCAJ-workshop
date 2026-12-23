---
title: "Week 2 worklog"
date: 2026-11-09
weight: 2
chapter: false
pre: " <b> 1.2.2. </b> "
---

### Week 2 objectives:

* Set up the Next.js 16 application shell, Clerk authentication routes, and cookie-based theme synchronization.
* Align Supabase, Clerk, and theme integration using token-carrying Supabase clients.
* Design and migrate the multi-tenant PostgreSQL schema with Row-Level Security (RLS) enabled across all tables.
* Build the organization dashboard and verify cross-organization isolation via automated checks.

---

### Tasks carried out this week:

| Day | Task | Date | Reference |
|-----|------|------|-----------|
| Mon | - Scaffold Next.js 16 application routes (`app/layout.tsx`, `app/globals.css`, `app/sign-in`, `app/sign-up`, `proxy.ts`) <br> - Configure root dashboard redirect in `next.config.ts` to prevent prerender redirect validation errors | 09/11/2026 | <https://nextjs.org/docs/app> |
| Tue | - Implement authenticated app shell (`app/(app)/layout.tsx`), cookie-backed theme synchronization (`theme-toggle.tsx`), and `org-switcher.tsx` <br> - Refactor Supabase and Clerk integration so clients carry Clerk session JWTs consistently | 10/11/2026 | <https://clerk.com/docs> |
| Wed | - Author core multi-tenant schema migration (`supabase/migrations/20261123000000_create_core_schema.sql`) and `supabase/config.toml` <br> - Enforce RLS on public tables using organization ID claims from JWT tokens | 11/11/2026 | <https://supabase.com/docs/guides/database/postgres/row-level-security> |
| Thu | - Build organization dashboard (`app/(app)/dashboard/page.tsx`) displaying workspace projects <br> - Create database seed data (`supabase/seed.sql`) for multi-tenant testing | 12/11/2026 | |
| Fri | - Write and run verification script `scripts/verify-phase-02.sh` to confirm RLS enforcement and cross-org isolation <br> - Review auth shell, theme persistence across reloads, and query isolation | 13/11/2026 | |

---

### Week 2 achievements:

* Completed the Next.js 16 application shell with Clerk authentication, organization switching, and flicker-free cookie theme synchronization.

* Deployed the multi-tenant PostgreSQL schema (`20261123000000_create_core_schema.sql`) with default RLS policies scoped by organization claim.

* Verified through `scripts/verify-phase-02.sh` that cross-organization queries return zero unauthorized rows at the database layer.

---

### Knowledge / experience gained:

* Learned how to integrate Clerk session tokens with Supabase SSR/client instances so database authorization relies on PostgreSQL policies rather than manual `.eq('org_id', ...)` filters.

* Understood how Next.js `next.config.ts` redirects avoid static prerender errors compared to runtime root `redirect()` calls.
