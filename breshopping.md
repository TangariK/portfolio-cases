# Breshopping

**Code:** [TangariK/breshopping](https://github.com/TangariK/breshopping)

## Problem

Thrift stores sell **unique items**, not SKUs. Generic inventory tools fight that model.

## What I built

Multi-tenant SaaS MVP: shop onboarding via slug, JWT session in httpOnly cookie, product catalog, inventory filters, and price history.

## Stack & decisions

- Next.js App Router + PostgreSQL
- Tenant isolation via `/[tenantSlug]/…`
- Explicit SQL migrations and documented architecture (Atomic Design + features)

## What I'd improve next

Public demo deploy, stronger test coverage on auth/tenant edges, richer inventory UX.
