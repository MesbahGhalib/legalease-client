# LegalEase

> **Copyright © 2026 Mesbah Ghalib. All rights reserved.** This repository is provided for academic evaluation and portfolio review only. No permission is granted to copy, reuse, modify, distribute, publish, sublicense, or submit this work, its design, assets, or documentation as another person's work.

LegalEase is an original legal-professional discovery platform. Guests can find published lawyers, Users can hire and pay after acceptance, Lawyers can manage verified professional listings, and Admins can moderate records and view live analytics.

Live application: https://legalease-sand.vercel.app

Production API: https://legalease-api.vercel.app

## Application preview

![LegalEase homepage](https://raw.githubusercontent.com/MesbahGhalib/MesbahGhalib/main/assets/project-screenshots/legalease.png)

## Stack

React, Vite, React Router, Tailwind CSS, TanStack Query, Axios, Framer Motion, Recharts, and Playwright/Vitest for verification.

## A problem I solved

Visitors who consented to analytics after a page loaded could stay on that screen without triggering its page view. I added a readiness event so the mounted layout can report the current path after consent. [Read the change and browser check](https://github.com/MesbahGhalib/legalease-client/commit/59200e9808697213c2c48d1f5b16f290867d557a).

## Local setup

Copy `.env.example` to `.env` and provide only public client values.

```bash
npm install
npm run dev
```

```bash
npm test
npm run test:e2e
npm run lint
npm run build
```

`test:e2e` uses runtime-only credentials when an authenticated browser audit is needed; do not commit them.

## Core capabilities

- Safe public lawyer discovery, filters, pagination, and details.
- Email/password and Google authentication with role-aware dashboards.
- Lawyer profile upload through the backend/imgBB path and verified publishing eligibility.
- Server-authorized hiring, Stripe Checkout payment verification, transaction visibility, and paid-client comments.
- Admin user/lawyer moderation, transactions, and Atlas-derived analytics.

## Production deployment

Client and API deploy as separate Vercel projects. The production browser uses `VITE_API_BASE_URL=/api/v1`; Vercel rewrites `/api/:path*` to the final API deployment before the SPA `index.html` fallback.

Production client environment names:

```text
VITE_API_BASE_URL
VITE_GOOGLE_CLIENT_ID
VITE_APP_NAME
```

Never expose server secrets, Stripe secrets, MongoDB credentials, imgBB API keys, or passwords in the client environment, source, or documentation.

## Intentional scope boundaries

LegalEase does not implement Stripe Connect payouts, refunds UI, subscriptions, ratings, or lawyer bank transfers.

## What I would improve

I would test the callback flow against an isolated database and cover the case where a save succeeds but the network drops before confirmation. Retrying should never create a second request.
