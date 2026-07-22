# MkTrufas (MkSystem)

**Live:** [mk-system.vercel.app](https://mk-system.vercel.app) · **Code:** [TangariK/MkSystem](https://github.com/TangariK/MkSystem)

## Problem

Confectioneries need inventory, recipes, menu, suppliers, and role-based access in one place — not a spreadsheet stack.

## What I built

Full web app for stock, recipes, cardápio, supplier management, movements, and dashboards by role (admin / manager / user).

## Stack & decisions

- **Next.js + TypeScript** for a single deployable product surface
- **Supabase** for auth, Postgres, and storage
- **Role-based UX** so each persona sees the right modules
- Server-side admin client only via `SUPABASE_SERVICE_ROLE_KEY` (never in the browser)

## What I'd improve next

Automated tests around auth boundaries, clearer onboarding for first-time shop owners, and tighter observability on cron/alert jobs.
