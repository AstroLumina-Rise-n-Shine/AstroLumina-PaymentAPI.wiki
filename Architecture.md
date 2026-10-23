# Architecture

The PaymentAPI is a **stateless microservice** acting as a proxy between the frontend and Stripe: it creates Stripe Embedded Checkout sessions and reads back their status. It keeps no database and no persistent state — the only artifact of a successful call is the `clientSecret` returned to the caller.

## Request flow

```mermaid
flowchart TD
    FE["Frontend (React)<br/>(Embedded Checkout UI)"] -->|"POST /create-checkout-session/:product"| MW["Security middleware<br/>(Helmet, CORS, rate limit)"]
    MW --> VAL["Routes (Zod validation)"]
    VAL -->|"Product → Price ID"| STR["Stripe API<br/>(Embedded Checkout)"]
    STR --> OUT["Return clientSecret<br/>(stateless — no DB)"]
    OUT --> FE
```

- Healthcheck: `GET /health` every 30s.
- Container resources: 0.125–1 CPU, 128M–1G RAM.
- Monitoring: Sentry error tracking + profiling, with Stripe keys scrubbed from error reports; Prometheus metrics on `GET /metrics` (scraped in-cluster by the ServiceMonitors in the [Monitoring wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki); not exposed through Traefik).

## Project structure

```text
src/
├── server.ts            # Express entry point + graceful shutdown
├── instrument.ts        # Sentry initialization (imported first)
├── config/env.ts        # Zod-based environment validation
├── middleware/
│   ├── security.ts      # Helmet, CORS, rate limiter
│   └── error-handler.ts # Error types and handlers
├── routes/
│   ├── checkout.ts      # Stripe checkout endpoints
│   └── health.ts        # Health check
└── types/products.ts    # Product catalog
```

## Product catalog

| Product key | Description |
|---|---|
| `soarele-stralucirea-ta` | Soarele Stralucirea Ta |
| `ghid-saturn-in-berbec` | Ghid complet Saturn in Berbec |
| `astrograma-natala-si-karmica` | Astrograma natala si karmica |
| `astrograma-relationala` | Astrograma relationala |
| `astrograma-previzionala` | Astrograma previzionala |
| `eveniment-constelatii` | Eveniment constelatii |

## Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /health` | Status, uptime, memory, Node version, environment |
| `GET /metrics` | Prometheus exposition (Node.js defaults + `http_requests_total`, `http_request_duration_seconds`) |
| `POST /create-checkout-session/:product` | Creates a Stripe Embedded Checkout session; optional body: `ticketCount` (number, default `1`, used for event products), `eventId` (string, optional metadata). Returns `{ "clientSecret": "cs_test_..." }` |
| `GET /session-status?session_id={ID}` | Status of a checkout session |
| `GET /products` | All available products with keys, names, descriptions |

Error responses: `400` invalid input (including unknown product), `404` route not found, `413` payload > 1 MB, `429` rate limit, `500` internal (Stripe API failure). Stack traces ship only in non-production modes — see [Security](Security).
