# Finance utilities

**Code:** [TangariK/utilities_financeiras](https://github.com/TangariK/utilities_financeiras)

## Problem

Personal finance + investment tracking usually lives in disconnected spreadsheets. I wanted one typed app for planning, debts, and portfolio views.

## What I built

Next.js app with monthly planning (versioned forecasts), debts, investment wallet, analytics, and JWT multi-tenant auth — backed by PostgreSQL (Neon) and Cloudflare Worker deploy path.

## Stack & decisions

- Strong domain modeling (people/sources, recurring entries, versions)
- Neon Postgres for relational reporting
- Secrets synced to Worker only via env tooling — not committed

## What I'd improve next

Demo dataset + public read-only tour, and tighter import UX for bank CSVs.
