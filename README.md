# n8n template: enrich or import leads, verify, add to a FoxReach campaign

An n8n workflow template that uses FoxReach’s official API and the official community node [`n8n-nodes-foxreach`](https://www.npmjs.com/package/n8n-nodes-foxreach) (version 0.13.0+).

It can:

1. **Enrich a Lead Finder list** — reveal work emails on a list you already built in FoxReach, then add those revealed people to workspace leads, or
2. **Import a CSV-style list** — bulk-import up to 1,000 leads per call,

then **verify** those leads in the background and **add them to a campaign you already created**. The template does **not** start the campaign. Review verification results first, then launch from FoxReach.

Endpoints this follows, from [FoxReach’s docs index](https://www.foxreach.io/docs/llms.txt) (checked 2 December 2026):

| Step | Docs | HTTP |
| --- | --- | --- |
| Bulk import | [Bulk Import Leads](https://www.foxreach.io/docs/api-reference/leads/import-leads.md) | `POST https://api.foxreach.io/api/v1/leads/import` (max 1,000 leads) |
| Bulk verify | [Bulk Verify Leads](https://www.foxreach.io/docs/api-reference/leads/bulk-verify.md) | `POST https://api.foxreach.io/api/v1/leads/bulk/verify` (up to 10,000 leads; `202` + job) |
| Add to campaign | [Add Leads to Campaign](https://www.foxreach.io/docs/api-reference/campaigns/add-campaign-leads.md) | `POST https://api.foxreach.io/api/v1/campaigns/{campaign_id}/leads` |
| Auth | [Introduction](https://www.foxreach.io/docs/introduction.md) | Base URL `https://api.foxreach.io/api/v1`, header `X-API-Key` |
| n8n node | [Automate cold email with n8n](https://www.foxreach.io/docs/integrations/n8n.md) | Community package `n8n-nodes-foxreach` |

## Affiliate disclosure

This repository is published by S M Saad Uddin. It is **not affiliated with, endorsed by, or run by FoxReach**. I earn a commission if you buy FoxReach through these referral links. I do not work for FoxReach.

- Lifetime license (usually the better software-cost fit for solo or smaller desks): https://www.foxreach.io/lifetime?ref=10offlifetime
- Subscriptions for larger Growth or Agency teams (10% off the **first 3 months only**, then the normal price): https://www.foxreach.io/?ref=10offlifetime

Independent review, buying guide and a free cost calculator:

- https://foxreach-lifetime-deal.vercel.app/
- https://foxreach-lifetime-deal.vercel.app/calculator/

Confirm prices at checkout. Never drop the `ref=10offlifetime` parameter. Do not replace `ref=` with `coupon=`.

## Credits and limits (be honest about cost)

These are FoxReach’s published add-on rates, checked 2 December 2026, and they are **not** included in the software license:

- Lead Finder reveals: **$9.50 per 500**. The “Reveal list emails” node spends reveal credits. A reveal that finds nothing, or an address already in the account, returns the credit (per FoxReach’s plans-and-billing docs).
- Email verification: **$2.50 per 1,000**. Bulk verify spends one credit per `good` or `bad` verdict, and nothing for `unknown` or `error`. The API checks that your plan allows verification and that your balance covers the selection before it queues the job.
- Managed mailboxes, if you buy them in-app, are **$4.50 per mailbox per month**, plus yearly domain registration.
- API rate limit: **100 requests per minute**. A bulk import of 1,000 leads counts as one request.

## What you need

- A FoxReach account and an API key with **read and write** scopes (Settings → API & webhooks → API keys). The key starts with `otr_` and is shown once. Never commit it.
- n8n (self-hosted or n8n Cloud)
- The community node: Settings → Community Nodes → install `n8n-nodes-foxreach` (use 0.13.0 or newer)
- At least one campaign already created in FoxReach (draft is fine). Paste its ID into the **Config** node.
- For the Lead Finder path: a list of people in Lead Finder. Revealing emails spends credits.
- For the CSV path: replace the sample Code node with a sheet, CSV, or webhook that outputs an `email` field

## Import the workflow

1. In n8n: **Workflows → Import from File** and choose `foxreach-enrich-verify-add-to-campaign.json`.
2. Open any FoxReach node, create a **FoxReach API** credential, and paste your API key. n8n sends it as `X-API-Key`.
3. Open **Config**:
   - `campaignId` — required, a real campaign ID
   - `importTag` — default `n8n-import`; used to select leads for verify and for “get many”
   - `leadFinderListId` — if this is set, the workflow takes the enrich path; if it is empty, it takes the sample/CSV import path
4. Replace **Sample or imported leads** with your real source when you leave the demo data behind.
5. Run it once on a tiny list. Read the verification job result. Start the campaign yourself in FoxReach.

For production, prefer a second workflow started by the **FoxReach Trigger** event `Verification Completed` instead of a fixed 30-second wait. The wait node is only a simple default.

Bounced or unsubscribed leads that you add to a campaign are **not** queued to send (API behaviour).

## Files

- `foxreach-enrich-verify-add-to-campaign.json` — the n8n workflow export (inactive; no secrets)

A copy also lives in the marketing kit at `/workspace/team/marketing/foxreach/n8n/` on the working machine.

## License

You may use and adapt this template. The FoxReach product, API, and community node are FoxReach’s. This repo is only an independent example.
