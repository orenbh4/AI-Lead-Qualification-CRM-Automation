# AI Lead Qualification & CRM Automation

An end-to-end pipeline that captures inbound leads, scores them with an AI agent, writes the results back to HubSpot, and routes each lead to the right follow-up. Built from `lead-qualification-build-guide.md`.

## How it flows

```
Intake form (lead-intake-form.html)
      │  POST JSON
      ▼
Make scenario  "Lead Intake -> HubSpot -> n8n"
   1. Custom webhook  (receives the form)
   2. HubSpot: Create/Update Contact  (dedupes on email, returns Contact ID)
   3. HTTP POST  ──►  n8n webhook  (sends all fields + contact_id)
      ▼
n8n workflow  "Lead Qualification & Scoring"
   Webhook → Normalize → GPT scoring → Clamp → PATCH HubSpot contact
           → Route by tier:  Hot = create task · Warm = add note · Cold = none
           → Respond
      ▼
HubSpot contact updated with score, tier, reason, recommended action,
lead status; Hot/Warm leads get a task or note; work views surface them.
```

## What was built

### HubSpot (Part A)

A private-app **service key** was created for API access (used by n8n's Header Auth credential).

**9 custom contact properties** back the scoring and intake data:

| Property | Internal name | Type |
|---|---|---|
| AI Lead Score | `ai_lead_score` | Number |
| AI Lead Tier | `ai_lead_tier` | Dropdown (Hot, Warm, Cold) |
| AI Score Reason | `ai_score_reason` | Multi-line text |
| AI Recommended Action | `ai_recommended_action` | Multi-line text |
| Company Size | `company_size` | Single-line text (reused HubSpot's standard property) |
| Budget Range | `budget_range` | Dropdown (under-5k, 5k-15k, 15k-50k, 50k+, unknown) |
| Timeline | `timeline` | Dropdown (immediate, quarter, half, exploring) |
| Urgency | `urgency` | Dropdown (critical, high, medium, low) |
| Primary Interest | `primary_interest` | Dropdown (Workflow automation, AI agent / assistant build, CRM / data integration, Reporting & dashboards, Not sure yet) |

**3 contact list views** for daily work:

- **🔥 Hot leads — act now** (id 157265751) — tier = Hot, sorted by score.
- **Open leads by score** (id 157266193) — score-ranked pipeline.
- **Needs review** (id 157266259) — leads flagged for manual review.

### n8n workflow (Part D) — **ACTIVE**

- Name: **Lead Qualification & Scoring** (id `BxeaAtQDaG5NVfKH`)
- Production webhook: `https://orenbh4.app.n8n.cloud/webhook/lead-intake`
- 13 nodes: `Lead Intake` (webhook, Header-Auth protected) → `Normalize Lead` → `Score Lead` (Groq Llama 3.3 70B agent, temp 0.1, structured-output parser) → `Parse & Clamp` → `Update HubSpot Contact` (PATCH) → `Route by Tier` (switch) → `Create Follow-up Task` (Hot) / `Add Nurture Note` (Warm) / direct (Cold + fallback) → `Respond Success`.
- **Error safety:** if scoring or the HubSpot update fails, the lead is PATCHed to `hs_lead_status = NEW` with reason "auto-scoring failed - manual review" and a failure response is returned — no lead is ever lost.
- **Scoring rubric** (100 pts): company fit 20, budget 25, timeline 15, urgency 15, intent 15, contact quality 10. Tiers: Hot ≥ 75, Warm 50–74, Cold < 50.

Three n8n credentials power it: `Groq` (model — free tier, Llama 3.3 70B), `HubSpot Service Key` (Header Auth, Bearer token), `Webhook Secret` (Header Auth, `x-webhook-secret`).

### Make scenario (Part E) — **ACTIVE**

- Name: **Lead Intake -> HubSpot -> n8n** (id 6405962)
- Custom webhook URL (already wired into the form): `https://hook.eu1.make.com/2afwpucjm9mu6n7nt8a9x8f5d5a617gc`
- HubSpot connection: "My HubSpot CRM connection" (id 8695821).
- Module 3 (HTTP) posts to the n8n webhook with an `x-webhook-secret` header (secret set, matches the n8n `Webhook Secret` credential).
- Scenario is turned ON, schedule = Immediately.

### Intake form (Part F)

`lead-intake-form.html` — the webhook URL is set, and a **honeypot field** (`website_hp`, off-screen) silently drops bot submissions and is stripped from the payload before sending.

## Status: complete and live

Both remaining manual steps are now done — the webhook secret is pasted into the Make HTTP module (matching the n8n `Webhook Secret` credential) and the Make scenario is turned ON. The full pipeline is live end to end.

## Test it end to end

1. Open `lead-intake-form.html` in a browser, fill it in with a realistic corporate lead, and submit.
2. In Make, the scenario run should show green for all 3 modules.
3. In HubSpot, the new contact should have an AI Lead Score, tier, reason, recommended action, and updated lead status within a few seconds.
4. A **Hot** lead should also create a follow-up task; a **Warm** lead should get a nurture note. Check the "🔥 Hot leads — act now" view.

## Key references

| Thing | Value |
|---|---|
| HubSpot portal | app-eu1.hubspot.com · account 148812012 · owner 94823102 |
| n8n workflow | `BxeaAtQDaG5NVfKH` · https://orenbh4.app.n8n.cloud/workflow/BxeaAtQDaG5NVfKH |
| n8n production webhook | https://orenbh4.app.n8n.cloud/webhook/lead-intake |
| Make scenario | 6405962 (team 2062184) |
| Make webhook | https://hook.eu1.make.com/2afwpucjm9mu6n7nt8a9x8f5d5a617gc |
