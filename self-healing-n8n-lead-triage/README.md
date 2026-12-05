# Agency Lead Intake — White-Label n8n Pipeline

A production-minded lead-pipeline starter for paid-ads, GoHighLevel, and HubSpot agencies: inbound webhook → field normalization → validation + idempotency → enrichment → structured AI qualification → client CRM/channel routing, with a companion global Error Workflow.

The exported workflows contain placeholder endpoints and **zero credentials**. Rename them, map the fields, and hand them off under your agency brand.

## Files

| File | Purpose |
|---|---|
| `workflows/lead-triage-main.json` | Main 12-node workflow. Imports with placeholder endpoints and no credentials. |
| `workflows/lead-triage-error.json` | Companion Error Workflow. Catches unhandled failures and alerts agency ops. |
| `index.html` | Browser-only sales page and interactive simulator. No API keys needed. |

## Agency fit

- **Paid-ad leads:** GHL forms, Meta/Google lead forms, or any webhook that can POST JSON.
- **Client-specific mapping:** change field names, endpoints, routing thresholds, and alert channels per sub-account without rebuilding the graph.
- **White-label:** the workflow name, labels, and setup notes can carry your agency brand. No agency-of-record lock-in.

## Node inventory

### Main workflow — Agency Lead Intake

| # | Node | Type | What it does |
|---|---|---|---|
| 1 | Webhook - Inbound Lead | Webhook `POST /agency-intake` | Accepts one JSON lead per request and acknowledges immediately. |
| 2 | Validate & Dedupe Guard | Code | Normalizes fields, validates email-or-company, hashes email + submission ID, and checks a 24-hour idempotency cache. |
| 3 | Route: Guard Result | Switch | `process` → enrichment; `quarantine` → alert; `duplicate` → no-op. |
| 4 | Enrich Company | HTTP Request + Retry On Fail | Calls a company enrichment endpoint. 3 attempts, 2s wait between tries. |
| 5 | AI Triage - Strict JSON | HTTP Request + Retry On Fail | OpenAI Chat Completions with a strict JSON schema for intent, fit score, urgency, summary, next steps. |
| 6 | Parse & Validate Triage | Code | Parses the AI response and rejects malformed schema, unknown keys, out-of-range scores, or bad enums. |
| 7 | Route: Triage | Switch | Fit score ≥ 75 → hot; below 75 → nurture. |
| 8 | CRM Upsert | HTTP Request + Retry On Fail | Upserts the qualified lead with its idempotency key. 3 attempts. Replace with the GHL/HubSpot node or API for a client. |
| 9 | Slack - Hot Lead | HTTP Request + Retry On Fail | Posts the summary and suggested next steps to the client channel. |
| 10 | Queue - Nurture | HTTP Request + Retry On Fail | Sends lower-priority leads to the nurture queue. |
| 11 | Quarantine Alert | HTTP Request + Retry On Fail | Posts invalid payloads with validation errors to an agency review channel. |
| 12 | Duplicate - Ack | No-Op | Lets duplicate webhook retries finish without any CRM/Slack write. |

### Error workflow — Agency Lead Intake Error Workflow

| # | Node | Type | What it does |
|---|---|---|---|
| 1 | Error Trigger | Error Trigger | Fires when any linked workflow execution fails. |
| 2 | Format Failure Alert | Code | Extracts execution ID, workflow name, failed node, error message, and execution URL. |
| 3 | Post Failure Alert | HTTP Request + Retry On Fail | Posts a clean failure alert to the agency ops webhook. |

## Configuration

Set these environment variables in the n8n instance (or replace the HTTP nodes with n8n credentials):

| Variable | Used by |
|---|---|
| `ENRICHMENT_API_KEY` | Enrich Company |
| `OPENAI_API_KEY` | AI Triage - Strict JSON |
| `CRM_API_KEY` | CRM Upsert |
| `SALES_SLACK_WEBHOOK_URL` | Slack - Hot Lead |
| `NURTURE_QUEUE_URL` | Queue - Nurture |
| `QUARANTINE_SLACK_WEBHOOK_URL` | Quarantine Alert |
| `OPS_SLACK_WEBHOOK_URL` | Post Failure Alert |

Replace the two placeholder hosts:

- `https://api.example.com/v1/company/enrich` — enrichment provider or a thin proxy in front of GHL/HubSpot.
- `https://api.example.com/v1/crm/contacts/upsert` — the client's CRM endpoint.

If environment access is disabled in your n8n instance, create Header Auth credentials instead and update those HTTP Request nodes. The AI node expects a model that supports JSON Schema structured outputs; `gpt-4o-mini` is the default placeholder.

## Setup

1. Import `lead-triage-error.json` first, then `lead-triage-main.json`.
2. Open the main workflow → **Settings → Error Workflow** → select **Agency Lead Intake - Global Error Workflow**. Imported IDs can change, so verify this link.
3. Fill the environment variables above and replace placeholder endpoints with the client's CRM/enrichment/queue services.
4. Rename the workflows and nodes for the agency handoff if you want. The graph does not depend on branding.
5. Add webhook authentication before production. The demo webhook is intentionally public.
6. Activate the workflow. Test via the production webhook URL so n8n persists the static dedupe cache.

## Test scenarios

### 1. Valid paid-ad lead

```bash
curl -X POST http://localhost:5678/webhook/agency-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Marcus Bell",
    "email": "marcus@cedarridge.com",
    "company": "Cedar Ridge Properties",
    "source": "Google Ads / quote form",
    "event_id": "sub_cr_1042",
    "message": "Commercial roofing quote for three properties before storm season. Need a site visit this week and a fixed proposal."
  }'
```

Expect: guard passes → enrichment + AI qualification → CRM sync → client channel alert.

### 2. Duplicate submission

Send the exact same request a second time. Expect: guard returns `route: duplicate`; no enrichment, CRM write, or channel alert.

### 3. Missing field

```bash
curl -X POST http://localhost:5678/webhook/agency-intake \
  -H "Content-Type: application/json" \
  -d '{"name":"Lena Ortiz","email":"","company":"","source":"TikTok lead form","message":"Saw the ad. Interested in a quote for our clinic build-out. Call me.","event_id":"sub_lo_044"}'
```

Expect: quarantine alert; no AI spend and no CRM write.

### 4. Simulated API failure

Temporarily point **Enrich Company** at a failing endpoint such as `https://httpstat.us/503`, or make your mock enrichment server return 503/timeout. Expect: retries are exhausted → execution fails → Error Workflow posts the execution ID, workflow name, failed node, error message, and execution URL to `OPS_SLACK_WEBHOOK_URL`.

## Production notes

- Dedupe is a best-effort 24-hour cache in n8n static data. For multiple instances or stronger guarantees, replace the guard's cache with Redis/Postgres using the same idempotency key.
- The key is stored **before** enrichment. A failed run still reserves the key; alert and retry the failed execution rather than replaying the same submission ID blindly.
- Retry settings are a starting point. Tune attempts and wait time to the provider's rate limits; for longer or provider-specific backoff, use a Wait/IF retry loop or a dedicated retry subworkflow.
- GHL/HubSpot field names vary by sub-account. Keep normalization in the guard or add a field-map node before the CRM upsert. Do not silently discard unknown fields; quarantine them.
- The simulator is a local simulation with sample data. It calls no pipeline APIs and writes nothing to a CRM or Slack. The page loads Google Fonts for typography and falls back to system fonts when blocked.
- No credentials, API keys, account IDs, or live webhook URLs are embedded in the exported workflows.

## Commercial terms

- **Phase 1 / pilot pipeline:** from $1,500. One workflow plus the companion error workflow, tested against four scenarios.
- **Phase 2 / multi-workflow system:** from $4,500. Three to six connected workflows, parameterized for sub-accounts.
- **Optional monitoring:** from $600/month. Failure triage, field-map changes, small updates, and a monthly health check.
- **Payment:** 50% upfront / 50% on delivery of the `.json` exports and setup notes. USD-denominated; settled in USDC, USDT, or BTC. Client covers network fees.
- Final scope and price are fixed in writing before work starts.
