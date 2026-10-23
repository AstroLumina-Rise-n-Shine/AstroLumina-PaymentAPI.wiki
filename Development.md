# Development

## Prerequisites

- Node.js 24 (Dockerfile base `node:24-alpine`) with TypeScript 5.8 (strict mode, ESM).
- A Stripe secret key plus a Price ID per product — source them from your secret management flow, never commit them: `.env` is gitignored, `.env.example` is the template.

## Commands

```bash
# Install dependencies
npm install

# Configure environment
cp .env.example .env   # then edit with your Stripe keys

# Development (auto-reload with tsx watch)
npm run dev

# Production build and run
npm run build
npm start
```

The server runs on `http://localhost:<PORT>` (configured via `PAYMENT_API_SERVER_PORT`). `npm run render-build` performs the clean install + build used by the Render option in [Deployment](Deployment).

## Environment variables

All variables are required unless stated otherwise; the Zod-validated `env.ts` fails fast at startup when one is missing.

| Variable | Required | Description |
|---|---|---|
| `NODE_ENV` | Yes | `development`, `staging` or `production` |
| `PAYMENT_API_SERVER_PORT` | Yes | Listen port (local process and inside the container) |
| `PAYMENT_API_SENTRY_DSN` | Yes | Sentry DSN for error tracking |
| `STRIPE_SK` | Yes | Stripe secret key |
| `STRIPE_API_VER` | Yes | Stripe API version |
| `STRIPE_SOARELE_STRALUCIREA_TA` | Yes | Price ID for Soarele Stralucirea Ta |
| `STRIPE_GHID_SATURN_IN_BERBEC` | Yes | Price ID for Ghid Saturn in Berbec |
| `STRIPE_ASTROGRAMA_NATALA_SI_KARMICA` | Yes | Price ID for Astrograma Natala si Karmica |
| `STRIPE_ASTROGRAMA_RELATIONALA` | Yes | Price ID for Astrograma Relationala |
| `STRIPE_ASTROGRAMA_PREVIZIONALA` | Yes | Price ID for Astrograma Previzionala |
| `STRIPE_EVENIMENT_CONSTELATII` | Yes | Price ID for Eveniment Constelatii |
| `CORS_ORIGINS` | No | Comma-separated origins; when omitted the whitelist is built from the `*_SERVER_*` endpoint pairs below plus the Cloudflare Pages domains |
| `ASTROLOGY_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Astrology API endpoints (for CORS) |
| `BOOKING_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Booking API endpoints (for CORS) |
| `PAYMENT_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Payment API endpoints |
| `FRONTEND_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Frontend endpoints (for CORS) |

The dynamic default CORS whitelist covers the four services over HTTP + HTTPS on `localhost`, `192.168.122.10-12` and each service DNS, plus `astrolumina.pages.dev`, `develop.astrolumina.pages.dev`, `astrolumina.com` and `astrolumina.ro` (see [Security](Security)).

## Tests

Suites live in `test/` (CORS behavior, the product catalog mapping in `test/products.test.ts`, shared setup in `test/setup-env.ts`), run with `npm test` (`node:test` via tsx).
