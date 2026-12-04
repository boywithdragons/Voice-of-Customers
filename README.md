# Voice of Customer → RICE → PM Approval (n8n)

Turn messy customer feedback into clear, prioritized product decisions — without losing the human in the loop.

This project is an import-ready **n8n** workflow that takes raw feedback from a form, webhook, or other channel, redacts sensitive data before any LLM call, extracts structured insights with Gemini, deduplicates similar issues with Qdrant, scores them using **RICE**, and asks a Product Manager for approval in Slack only when the score is high enough.

Everything is designed to run on **free tiers**: Google AI Studio (Gemini), Qdrant Cloud, Airtable, Slack, and optionally Jira Cloud.

## Why this exists

Most feedback workflows break down in the same places: feedback gets scattered across tools, duplicates pile up, sensitive data gets copied around, and prioritization becomes a gut-feel exercise. This workflow gives you a practical starting point for handling that pipeline in a more careful, repeatable way.

## Features

- **Multi-channel intake** — Accept feedback through an n8n Form Trigger or a webhook (`POST /webhook/voc-feedback`).
- **PII and secret redaction first** — Masks emails, phone numbers, cards, SSNs, IPs, JWTs, and common API keys before sending text to a third-party LLM.
- **Structured extraction with Gemini** — Pulls out a pain-point summary, category, user segment, product area, urgency, and sentiment.
- **Semantic deduplication with Qdrant** — Similar feedback bumps `Mention_Count` on an existing issue instead of creating duplicates.
- **ARR-weighted RICE scoring** — Calculates Reach × Impact × Confidence ÷ Effort, with CRM/ARR context (mocked by default, easy to replace).
- **Human-in-the-loop approval** — Sends a Slack Approve/Dismiss message when `RICE >= threshold`.
- **Airtable as the system of record** — Creates/updates issue records with score, status, dedup score, and redacted text.
- **Optional Jira handoff** — Can create a Jira Epic after approval (disabled by default).
- **Built-in guardrails** — Validation/clamping for LLM output, PII leak re-check, and safe behavior on first-run/missing Qdrant collection.

## Tech Stack

| Layer | Tool | Notes |
|---|---|---|
| Workflow automation | [n8n](https://n8n.io/) (2.x recommended) | Main orchestration |
| LLM extraction | [Google AI Studio / Gemini](https://aistudio.google.com/) | Chat + embeddings on free tier |
| Vector dedup | [Qdrant Cloud](https://cloud.qdrant.io/) | Cosine similarity search |
| Issue tracking/data | [Airtable](https://airtable.com/) | `Issues` table |
| Human approval | [Slack](https://api.slack.com/) | `sendAndWait` approval message |
| Optional ticketing | [Jira Cloud](https://www.atlassian.com/software/jira) | Epic creation, disabled by default |

## Repository Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── airtable-schema-check.json      # Utility workflow: verifies required Airtable fields
├── voc-rice-pipeline.json          # Main n8n workflow (import this)
├── airtable/
│   └── issues-template.csv         # Airtable Issues table template/sample rows
└── LinkedIn/
    ├── LinkedIn-post.md            # Optional launch/post draft
    └── video-demo-examples.md      # Optional demo script/examples
```

## Installation

### 1. Prerequisites

- An **n8n** instance (self-hosted or n8n Cloud), **n8n 2.x recommended**.
- Free accounts for:
  - [Google AI Studio](https://aistudio.google.com/apikey) (Gemini API key)
  - [Qdrant Cloud](https://cloud.qdrant.io/) (free cluster + API key)
  - [Airtable](https://airtable.com/create/tokens) (Personal Access Token)
  - [Slack](https://api.slack.com/apps) (bot/app with chat permissions)
  - Jira Cloud (optional)

### 2. Import the workflows

1. In n8n, go to **Workflows → Import from File**.
2. Import `voc-rice-pipeline.json`.
3. (Recommended) Import `airtable-schema-check.json` too — it helps catch Airtable field mismatches before you run the main flow.

### 3. Set up Airtable

1. Create an Airtable base and a table named **`Issues`**.
2. Import `airtable/issues-template.csv` into that table (easiest path).
3. Confirm the table has the expected 21 fields. You can run `airtable-schema-check.json` once to verify.

> **Important:** Airtable does not auto-create missing fields. Field names must match exactly (for example, `Mention_Count` is not the same as `Mention Count`).

### 4. Create credentials in n8n

The workflow JSON contains **no secrets**. After import, attach your own credentials:

| n8n Credential | Used by | What you need |
|---|---|---|
| `Google Gemini(PaLM) Api` | Gemini chat + embedding nodes | Google AI Studio API key |
| `Qdrant API` | Qdrant search/insert nodes | Qdrant cluster URL + API key |
| `Airtable Personal Access Token` | Airtable nodes | PAT with `data.records:read`, `data.records:write`, `schema.bases:read` |
| `Slack API` | Slack approval/notice nodes | Bot token with `chat:write`, `channels:read`; invite bot to channel |
| `Jira Cloud` (optional) | `Create Jira Epic (optional)` | Jira site + API token; node is disabled by default |

## Usage

### Quick demo (recommended first run)

1. Open the **Workflow Config** node and fill in your values (see [Configuration](#configuration)).
2. Attach credentials to nodes showing warnings.
3. Open the **Demo Form** trigger in n8n and use the Test/Production form URL.
4. Submit sample feedback, for example:

   - `Billing keeps double-charging us every month. Support said to wait. This is blocking our renewal.`  
     with `account_domain = acme-corp.com` and `source = zendesk`

5. Check the result:
   - A new/updated record appears in Airtable.
   - High-score items trigger Slack approval.
   - Low-score items are marked `Triaged`.

### Ingest via webhook

Send a `POST` request to your n8n webhook URL:

- **Production:** `https://YOUR-N8N-HOST/webhook/voc-feedback`
- **Test:** use the Webhook node's test URL in n8n

Example:

```bash
curl -X POST "https://YOUR-N8N-HOST/webhook/voc-feedback" \
  -H "Content-Type: application/json" \
  -d '{
    "feedback_text": "Billing keeps double-charging us every month. Support said to wait. This is blocking our renewal.",
    "source": "zendesk",
    "customer_email": "ops@acme-corp.com",
    "account_domain": "acme-corp.com",
    "product_area": "Billing"
  }'
```

**Payload fields**

| Field | Required | Description |
|---|---:|---|
| `feedback_text` | Yes | Raw feedback (min ~10 chars after normalization/redaction). Aliases like `text`/`body.text` are also handled. |
| `source` | No | `slack`, `zendesk`, `intercom`, `app_store`, `g2`, `form`, `webhook`, `email`; unknown becomes `other`. |
| `customer_email` | No | Hashed before storage; never stored in plain text. |
| `account_domain` | No | Used by mock CRM lookup (e.g., `acme-corp.com`). |
| `product_area` | No | Optional hint; LLM may refine it. |

## Configuration

All main settings live in the **Workflow Config** node. Keep **Include Other Input Fields** enabled, or the trigger payload will be dropped.

| Key | Default | What it controls |
|---|---|---|
| `similarity_threshold` | `0.85` | Cosine score for semantic duplicate detection |
| `rice_threshold` | `50` | Score at/above which Slack PM approval is requested |
| `airtable_base_id` | `appXXXXXXXXXXXXXX` | Your Airtable base ID |
| `airtable_table_name` | `Issues` | Airtable table name or table ID |
| `qdrant_collection` | `voc_issue_index` | Qdrant collection name (auto-created on first insert) |
| `slack_channel_id` | `CXXXXXXXXXX` | Slack channel ID (not `#channel-name`) |
| `jira_project_key` | `VOC` | Used only if Jira node is enabled |
| `pipeline_version` | `1.0.0` | Informational |

### RICE model (default)

```text
RICE = (Reach × Impact × Confidence) / Effort
```

- **Reach** = `Mention_Count × segment weight` (Free 10, SMB 50, Enterprise 200)
- **Impact** = urgency map × ARR multiplier
- **Confidence** = rule-based 0.4–0.95 (text quality, search/PII-leak penalties)
- **Effort** = category map (Pricing 2, Bug 3, UX Friction 5, Feature Request 8)

Tune weights in `Compute RICE Score`; tune only the approval trigger in `Workflow Config`.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Airtable 403/404 | PAT scopes/base access missing, or wrong `airtable_base_id`. |
| Airtable `Unknown field name` | Field missing or misnamed. Run `airtable-schema-check.json`; import `airtable/issues-template.csv` for a clean schema. |
| Slack `channel_not_found` / `missing_scope` | Use channel ID (`C...`), invite bot, add `chat:write` and `channels:read`, reinstall app. |
| Qdrant collection not found (first run) | Expected on first search; insert creates it. If inserts fail, check URL/key/cluster status. |
| Qdrant dimension mismatch / empty dense vector | Keep both embedding nodes on the same model (`models/gemini-embedding-001` recommended). If changed, recreate collection with matching dimensions. |
| Gemini 404/429 | Model unavailable in your project/region, or free-tier quota hit. Pick another available model or retry later. |
| No Slack approval triggered | `RICE < rice_threshold` or item already approved. Check `RICE_Score` in Airtable. |
| `Feedback text is empty or too short` from form | `Workflow Config` likely has **Include Other Input Fields** turned off. |

## Security & Privacy

- **No secrets in this repo.** n8n credentials are stored in n8n, not in exported workflow JSON.
- **Redaction before LLM.** PII/secrets are masked before third-party model calls.
- **LLM output re-check.** Output is scanned again for obvious PII leakage signals.
- **No raw reporter email stored.** A salted hash (`Customer_Hash`) is persisted instead.
- **Raw redacted text only.** `Raw_Redacted_Text` stores redacted content, not the original raw input.
- **Human approval gate.** High-impact actions (like Jira Epic creation) happen after explicit PM approval.

If you plan to publish a fork, also review git history for previously committed secrets — deleting them from current files is not enough if they exist in old commits.

## Contributing

Contributions are welcome. A good PR is small, clear, and easy to review.

1. Fork the repo and create a branch.
2. Make your change (workflow, docs, schema, or bug fix).
3. If you modify the workflow JSON, sanity-check it imports cleanly into n8n 2.x.
4. If you change Airtable fields, update **all** of: `voc-rice-pipeline.json`, `airtable-schema-check.json`, `airtable/issues-template.csv`, and this README.
5. Open a PR with:
   - what changed,
   - why it changed,
   - how you tested it.

Please do **not** include real credentials, real customer data, or private instance URLs/IDs in contributions.

## License

MIT — see [`LICENSE`](./LICENSE).