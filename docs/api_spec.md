# AlpFlow Exchange — REST API Reference
**v0.9.1** (last updated: 2026-06-09, yes I know the changelog says 0.9.0, I'll fix it)

Base URL: `https://api.alpflow.exchange/v1`

Auth: Bearer token in `Authorization` header. Get tokens from the dashboard. Don't ask me about OAuth, that's Teodora's problem right now (see JIRA-1142).

---

## Authentication

All endpoints require a valid API token unless marked `[public]`. Tokens expire after 24h. Refresh endpoint below.

```
POST /auth/refresh
```

Body:
```json
{
  "refresh_token": "your_refresh_token_here"
}
```

Response: new `access_token`, same refresh token. This will change — Teodora wants us to rotate refresh tokens too. Fine. Not my week.

---

## Water Futures — Core Endpoints

### GET /futures `[public]`

Returns the current order book and open contracts. Paginated. Default page size is 50 which I think is too small but nobody asked me.

Query params:

| param | type | default | notes |
|---|---|---|---|
| `basin_id` | string | required | e.g. `"rhone-upper"`, `"inn-east"` |
| `contract_month` | string | `"nearest"` | ISO month string or the literal `nearest` |
| `limit` | int | 50 | max 200, we rate-limit hard above that |
| `cursor` | string | — | pagination cursor from previous response |

Example:
```
GET /futures?basin_id=rhone-upper&contract_month=2026-09&limit=20
```

Response shape (abbreviated — full schema in `/docs/schemas/futures.json`, which Kaspar still hasn't finished):

```json
{
  "basin": "rhone-upper",
  "contract_month": "2026-09",
  "last_updated": "2026-06-09T23:41:07Z",
  "bids": [...],
  "asks": [...],
  "cursor": "eyJwIjo..."
}
```

---

### POST /futures/order

Place a new order. Requires `trader` scope on your token.

```json
{
  "basin_id": "rhone-upper",
  "side": "buy",
  "volume_m3": 12000,
  "price_per_m3": 0.42,
  "contract_month": "2026-09",
  "order_type": "limit",
  "client_ref": "your-internal-ref-optional"
}
```

`order_type` is `limit` or `market`. Market orders on illiquid contracts will get a warning in the response, not an error. We debated this for two weeks. This is where we landed. C'est la vie.

On success: HTTP 201, body contains `order_id` and current status. On validation error: HTTP 422 with field-level errors. On auth failure: 401. On basin not found: 404 — but check your `basin_id` spelling first, I'm not kidding, half our support tickets are this.

---

### GET /futures/order/{order_id}

Get current state of a single order. Polling this too fast will get you throttled. Use the websocket feed if you need real-time (see section 7, when I write it).

---

### DELETE /futures/order/{order_id}

Cancel an open order. Returns 204 on success. Returns 409 if order is already filled or partially filled — partially filled cancels are... a mess. Ticket CR-2291 is open. For now, partial cancel is not supported and I'm not apologizing for it.

---

## Glacier Index Data

### GET /index/melt `[public]`

Returns the AlpFlow Melt Index for a given glacier source. This is our proprietary composite — don't ask how it's calculated, it's in the whitepaper that Benedikt wrote in 2024 and hasn't touched since.

| param | type | notes |
|---|---|---|
| `glacier_id` | string | e.g. `"aletsch"`, `"morteratsch"` |
| `from` | ISO date | |
| `to` | ISO date | max range 365 days |

Response includes daily melt estimates, confidence intervals, and a `data_quality` flag. If `data_quality` is `"degraded"` it means the satellite pass was cloudy. We still return data, it's just worse. This is fine, upstream users know.

---

### GET /index/flow `[public]`

Current and projected flow rates by river segment. The `projected` array is 90-day rolling forecast. Accuracy drops off after about 45 days but the downstream municipalities still want the 90-day number so here we are.

---

## Allocations

### GET /allocations/me

Returns the current user's water allocation rights — what they hold, expiry dates, basin breakdown. Requires `allocation_read` scope.

TODO: this endpoint should probably also return pending transfers. Ask Fatima.

---

### POST /allocations/transfer

Transfer allocation rights to another registered counterparty. Requires KYC verification on both sides. We check this server-side — do not try to transfer to unverified accounts, it just returns 403 and wastes everyone's time.

```json
{
  "to_account_id": "counterparty-uuid",
  "basin_id": "inn-east",
  "volume_m3": 5000,
  "effective_date": "2026-07-01"
}
```

Transfers are not instant. They go through a 48h validation window (regulatory, can't change it, believe me I tried). You'll get a `transfer_id` back and can poll `/allocations/transfer/{transfer_id}` for status.

---

## Rate Limits

| Tier | Requests/min | Notes |
|---|---|---|
| Free | 30 | read-only effectively |
| Trader | 120 | standard |
| Institutional | 600 | contact us |
| Internal | none | don't abuse this |

Exceeded limits return HTTP 429 with a `Retry-After` header. The header value is in seconds. Yes seconds, not milliseconds. I know, one of our early SDKs got this wrong. See the migration notes.

---

## Errors

We try to follow RFC 7807 (Problem Details). Emphasis on "try". The older error formats from before v0.7 are still kicking around in some endpoints. Known inconsistency, on the list, JIRA-884.

---

## Changelog

- **0.9.1**: Added `/index/flow` endpoint, fixed wrong 500 docs on order cancel, noted partial-fill behavior
- **0.9.0**: Allocations transfer endpoint, KYC enforcement
- **0.8.x**: don't use 0.8.x, there's a pricing bug, just upgrade

---

*Questions: api-support@alpflow.exchange. For urgent trading issues: page the oncall. Do not email me directly, I am not the oncall.*