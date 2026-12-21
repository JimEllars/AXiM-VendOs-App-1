# AXiM VendOS

Operations cockpit for AXiM's vending machine fleet, plus the Cloudflare Worker that ingests
machine telemetry. The React app is the operator view; the worker (`cloudflare-workers/`) is the
webhook and edge API in front of the fleet data.

## Frontend (repo root)

React 18 + Vite + Tailwind + ECharts + Leaflet, routed with react-router:

| Route | Page |
| --- | --- |
| `/` | Dashboard — summary cards, fleet status grid, live ledger feed, fleet economics chart |
| `/map` | Fleet map (Leaflet) |
| `/inventory` | Inventory and planogram visualiser |
| `/logistics` | Restock routes and logistics |
| `/finance` | Revenue, fees, margin |
| `/settings` | Settings and overrides |
| `/auth/callback` | Passport SSO callback (`passport.axim.us.com`) |

Services (`src/services/`) talk to the worker API (`/v1/internal/vending/*`) through
`machineService`/`safeFetch`. When `VITE_USE_MOCK_API` is not `"false"` the app runs against the
in-repo mock adapter (`src/services/mocks/adapter.js`), so it works without a worker.

### Frontend environment variables

| Variable | Used for |
| --- | --- |
| `VITE_AXIM_API_URL` | Worker base URL (default `http://localhost:8787`) |
| `VITE_AXIM_API_SECRET` | Sent as `Authorization: Bearer …` on write requests |
| `VITE_USE_MOCK_API` | `"false"` switches from the mock adapter to the live worker |
| `VITE_SPREADSHEET_ID` | Legacy value still read by settings |

### Scripts

```bash
npm ci --include=dev --legacy-peer-deps
npm run dev       # Vite dev server
npm run lint      # eslint
npm run build     # eslint, then vite build
```

`npm ci` needs `--legacy-peer-deps` (react-leaflet 5 peers on React 19, the app is on React 18).

## Worker (`cloudflare-workers/`)

`vendos-telemetry-webhook` — a single Cloudflare Worker (`index.js`) with:

- **Telemetry webhook** (`POST /telemetry` or any `*/telemetry` path): verifies the
  `X-Nayax-Signature` HMAC-SHA256 over the raw body with `WEBHOOK_SECRET`, then writes the event to
  the machine-state KV, D1 and the `vendos-telemetry` queue. Validated payloads are re-signed and
  forwarded to AXiM Core (`/functions/v1/satellite-telemetry`), and high temperature / fault events
  open a support ticket on `support.axim.us.com`.
- **Queue consumer** (`queue()`): consumes `vendos-telemetry` and writes transactions and stock
  updates to D1.
- **Internal API** (write requests need `Authorization: Bearer <AXIM_API_SECRET>`; telemetry paths are excluded from that check and use the webhook signature instead):
  `GET /v1/internal/vending/machines`, `GET /inventory`, `PUT /inventory/deplete`,
  `GET /ledger`, `GET|PUT /settings`, `GET|PUT /planogram`, `GET /dlq`, plus
  `POST /api/telemetry/heartbeat|ingest` and `GET /api/telemetry/recent`.
- **Daily cron** (`0 12 * * *`): aggregates the previous day's revenue and posts a settlement to the
  Green Machine ledger, then emails the fleet briefing (low stock, temperature, faults) through
  EmailIt with signed approve-route / dispatch-maintenance links (`GET /api/v1/route/action`,
  `GET /api/v1/maintenance/action`).

### Worker bindings and secrets (`wrangler.toml`)

| Binding | Type | Notes |
| --- | --- | --- |
| `DB` | D1 | Schema in `schema.sql`, seed in `seed.sql`. Add a `[[d1_databases]]` block before deploy — it is not declared in `wrangler.toml` today |
| `VENDOS_MACHINE_STATE`, `VENDOS_INVENTORY_CACHE` | KV | Live cache namespaces |
| `VENDOS_STATE_KV`, `VENDOS_DLQ_KV` | KV | Holds HITL tokens and failed email payloads; ids are placeholders |
| `TELEMETRY_QUEUE` | Queue producer | Queue `vendos-telemetry` |
| `WEBHOOK_SECRET` | secret | Nayax webhook HMAC key and HITL link signing key |
| `AXIM_API_SECRET` | secret | Bearer token for worker write endpoints |
| `EMAILIT_API_KEY` | secret | Daily briefing email |

Set secrets with `wrangler secret put <NAME>`; never in `[vars]`.

## Ecosystem notes and known gaps

- **No AXiM Core entitlement check.** Access is gated by Passport SSO only; billing and plan checks
  for VendOS do not exist yet.
- **Alerts have no durable destination.** Low stock, temperature and fault alerts are summarised in
  the daily email, but there is no outbox table, no payload contract, and no Commodore Fleet
  Management repo to route them to.
- **`wrangler.toml` is not deployment-ready.** Some KV ids are placeholders (`mock-…-for-sprint`)
  and the D1 binding is missing.
- **Mock by default.** The frontend runs against the mock API unless `VITE_USE_MOCK_API=false`.
