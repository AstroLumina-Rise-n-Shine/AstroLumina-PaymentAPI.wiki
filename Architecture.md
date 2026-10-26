# Architecture

The PaymentAPI is a **stateless microservice** acting as a proxy between the frontend and Revolut Pay: it creates Revolut Pay orders via the Merchant API and returns the order token (`publicId`) for the frontend widget. It keeps no database and no persistent state — the only artifact of a successful call is the `token` returned to the caller.

## Request flow

```mermaid
flowchart TD
    FE["Frontend (React)<br/>(Embedded Checkout UI)"] -->|"POST /create-checkout-session/:product"| MW["Security middleware<br/>(Helmet, CORS, rate limit)"]
    MW --> VAL["Routes (Zod validation)"]
    VAL -->|"Amount + Currency"| REV["Revolut Merchant API<br/>(Create Order)"]
    STR --> OUT["Return clientSecret<br/>(stateless — no DB)"]
    OUT --> FE
```

- Healthcheck: `GET /health` every 30s.
- Container resources: 0.125–1 CPU, 128M–1G RAM.
- Monitoring: Sentry error tracking + profiling, with Revolut Pay keys scrubbed from error reports; Prometheus metrics on `GET /metrics` (scraped in-cluster by the ServiceMonitors in the [Monitoring wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki); not exposed through Traefik).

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
│   ├── checkout.ts      # Revolut Pay order endpoints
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
| `POST /create-order` | Creates a Revolut Pay order via Merchant API; body: `amount` (cents), `currency` (ISO 4217), `ticketCount` (number, default `1`), `eventId` (string, optional metadata), `product` (string, optional metadata). Returns `{ "token": "order_public_id" }` |
| `GET /session-status?session_id={ID}` | Status of a checkout session |
| `GET /products` | All available products with keys, names, descriptions |

Error responses: `400` invalid input, `404` route not found, `413` payload > 1 MB, `429` rate limit, `500` internal (Revolut API failure). Stack traces ship only in non-production modes — see [Security](Security).
