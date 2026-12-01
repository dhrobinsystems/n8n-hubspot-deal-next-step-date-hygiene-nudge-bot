# n8n HubSpot Deal Next-Step Date Hygiene Nudge Bot

A weekday-morning n8n automation that scans open sales-stage deals in HubSpot, flags records with blank or past-due Next Step dates, and compiles **one actionable Slack digest per Account Executive (AE)** with direct record links instead of sending noisy per-deal pings.

```
Weekday Morning Schedule (08:00 Mon-Fri)
  -> Config & Dry-Run Guardrail
  -> HubSpot Owners & Open-Stage Deals Fetch (paginated + retry/backoff)
  -> Next Step Due-Date Evaluator & Per-AE Grouping
  -> Dry-Run Preview OR Rate-Paced Slack Digest Post
  -> Run Telemetry Summary
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Per-deal Slack alerts create notification fatigue, bury high-priority overdue commitments, and risk flooding shared channels when pipeline hygiene slips. This workflow centralizes hygiene detection into a single deterministic morning pass and consolidates findings by deal owner (`hubspot_owner_id`).

| Concern | Failure Mode in Naive Workflows | How This Workflow Addresses It |
| --- | --- | --- |
| **Notification Noise** | Posting a separate Slack message for every overdue or blank deal spams channels and DMs. | Aggregates all flagged deals for a given AE into one structured digest sorted by severity (`PAST_DUE` first, then `MISSING_DUE_DATE`). |
| **Idempotency & Cadence** | Ad-hoc runs or overlapping triggers duplicate nudges across the same morning window. | Runs on a single weekday cron schedule (`0 8 * * 1-5`) and tags every execution with a deterministic `runId` (`run_YYYYMMDD_<timestamp>`). |
| **Safety Gates** | Accidental live Slack posts during testing or empty stage filters scanning unintended records. | Defaults `DRY_RUN=true` for safe payload previews and halts fail-closed (`HALTED_CONFIG_INVALID`) if `HUBSPOT_OPEN_STAGE_IDS` is empty while `FAIL_CLOSED_ON_EMPTY_CONFIG=true`. |
| **Observability** | Silent failures or uncounted skips leave RevOps blind to partial runs. | Emits explicit status outcomes (`NO_ACTION_REQUIRED`, `DRY_RUN_PREVIEW`, `SENT_TO_SLACK`) and counts skipped vs. flagged deals in `summary`. |
| **Schema & Data Integrity** | Date strings, epoch timestamps, or missing owners cause `NaN` comparisons or crashes. | Normalizes dates to calendar `YYYY-MM-DD` in `APP_TIMEZONE`, handles missing/unassigned owners gracefully, and caps `MAX_DEALS_PER_RUN` and `MAX_ITEMS_PER_DIGEST`. |
| **Failure Modes** | HubSpot `429` rate limits, transient `5xx` responses, or Slack burst limits abort mid-run. | Applies exponential backoff with jitter and `Retry-After` respect on HTTP requests, plus configurable inter-message pacing (`SLACK_POST_DELAY_MS`). |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow

```text
+-----------------------------------+
| Weekday Morning Schedule Trigger  |  Cron: 0 8 * * 1-5
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| Normalize Config and Guardrails   |  Parses env/input, computes todayDateStr in APP_TIMEZONE
+-----------------+-----------------+
                  |
                  v
       +----------+----------+
       | Check Config        |---(configValid == false)---> [Halt on Invalid Config]
       | Guardrail           |
       +----------+----------+
                  | (configValid == true)
                  v
+-----------------------------------+
| Fetch HubSpot Deals and Owners    |  Paginates /crm/v3/owners & /crm/v3/objects/deals/search
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| Evaluate Hygiene and Group Per AE |  Flags blank/past-due dates, filters tests/pipelines, groups by AE
+-----------------+-----------------+
                  |
                  v
       +----------+----------+
       | Any Actionable AE   |---(hasDigests == false)----> [Emit Clean Run Summary]
       | Digests?            |
       +----------+----------+
                  | (hasDigests == true)
                  v
+-----------------------------------+
| Split Into Per-AE Digest Items    |  One item per AE digest with index and pacing config
+-----------------+-----------------+
                  |
                  v
       +----------+----------+
       | Is Dry-Run Mode     |---(dryRun == true)---------> [Format Dry-Run Digest Preview]
       | Enabled?            |                                           |
       +----------+----------+                                           |
                  | (dryRun == false)                                    |
                  v                                                      |
+-----------------------------------+                                    |
| Post AE Digest to Slack           |                                    |
+-----------------+-----------------+                                    |
                  |                                                      |
                  +--------------------------+---------------------------+
                                             |
                                             v
                               +---------------------------+
                               | Build Run Telemetry       |
                               | Summary                   |
                               +---------------------------+
```

### Mermaid Flow

```mermaid
flowchart TD
    A["Weekday Morning Schedule Trigger"] --> B["Normalize Config and Guardrails"]
    B --> C{"Check Config Guardrail"}
    C -- "Invalid" --> D["Halt on Invalid Config"]
    C -- "Valid" --> E["Fetch HubSpot Deals and Owners"]
    E --> F["Evaluate Hygiene and Group Per AE"]
    F --> G{"Any Actionable AE Digests?"}
    G -- "No" --> H["Emit Clean Run Summary"]
    G -- "Yes" --> I["Split Into Per-AE Digest Items"]
    I --> J{"Is Dry-Run Mode Enabled?"}
    J -- "Yes" --> K["Format Dry-Run Digest Preview"]
    J -- "No" --> L["Post AE Digest to Slack"]
    K --> M["Build Run Telemetry Summary"]
    L --> M
```

### Stage-by-Stage Breakdown

1. **Trigger Stage (`Weekday Morning Schedule Trigger`)**: Fires at `08:00` Monday through Friday (`0 8 * * 1-5`). Can also be triggered manually in the n8n editor for testing.
2. **Config & Guardrail Stage (`Normalize Config and Guardrails`, `Check Config Guardrail`, `Halt on Invalid Config`)**: Reads environment variables and optional input overrides, enforces safe defaults (`DRY_RUN=true`), resolves the current calendar date (`YYYY-MM-DD`) in `APP_TIMEZONE`, and halts fail-closed if `HUBSPOT_OPEN_STAGE_IDS` is empty under `FAIL_CLOSED_ON_EMPTY_CONFIG=true`.
3. **Data Fetching & Extraction Stage (`Fetch HubSpot Deals and Owners`)**: Queries HubSpot CRM owners (`GET /crm/v3/owners`) and searches deals (`POST /crm/v3/objects/deals/search`) matching `HUBSPOT_OPEN_STAGE_IDS`, requesting `dealname`, `amount`, `dealstage`, `pipeline`, `hubspot_owner_id`, `hs_next_step`, `notes_next_step_due_date`, `closedate`, and `hs_lastmodifieddate` up to `MAX_DEALS_PER_RUN`.
4. **Validation, Filtering & Grouping Stage (`Evaluate Hygiene and Group Per AE`)**: Skips deals in `HUBSPOT_EXCLUDED_PIPELINE_IDS` and test deals starting with `TEST_RECORD_PREFIX` (unless `INCLUDE_TEST_RECORDS=true`). Normalizes `notes_next_step_due_date` to `YYYY-MM-DD`, flags deals that are blank/unparseable (`MISSING_DUE_DATE`) or `< todayDateStr` (`PAST_DUE`), calculates `daysPastDue`, builds clickable HubSpot record URLs, and groups items per AE.
5. **Routing, Rate-Limited Dispatch & Observability Stage (`Any Actionable AE Digests?`, `Split Into Per-AE Digest Items`, `Is Dry-Run Mode Enabled?`, `Format Dry-Run Digest Preview`, `Post AE Digest to Slack`, `Build Run Telemetry Summary`)**: Emits a clean summary when zero deals need action, previews formatted Block Kit + fallback text payloads when `DRY_RUN=true`, or posts each AE digest via `https://slack.com/api/chat.postMessage` with spacing and retry when `DRY_RUN=false`, ending with a consolidated run summary.

---

## Prerequisites & Required Scopes / Credentials

### Platform & Runtime

- **n8n**: Self-hosted or cloud n8n instance with `n8n-nodes-base.code` (v2), `n8n-nodes-base.scheduleTrigger` (v1.2), `n8n-nodes-base.if` (v2), and `n8n-nodes-base.stickyNote` (v1).
- **Node / Fetch Support**: Environment must support global `fetch` and `AbortController` (standard in modern n8n runtimes).
- **Environment Access**: Variables set in `.env` / n8n environment (such as `HUBSPOT_PRIVATE_APP_TOKEN` and `SLACK_BOT_TOKEN`) must be accessible via `$env`.

### Required Credentials & Scopes

- **HubSpot Private App Token (`HUBSPOT_PRIVATE_APP_TOKEN`)**:
  - `crm.objects.deals.read` — required to search and read deal properties.
  - `crm.objects.owners.read` — required to resolve `hubspot_owner_id` to AE names and email addresses.
  - *(Note: This workflow performs read-only queries against HubSpot and does not mutate CRM records.)*
- **Slack Bot Token (`SLACK_BOT_TOKEN`)**:
  - `chat:write` — required to post AE digest messages via `chat.postMessage`.
  - If posting to private channels, invite the bot user to `SLACK_FALLBACK_CHANNEL`.

### Pre-Run Checklist

- [ ] Confirm `HUBSPOT_OPEN_STAGE_IDS` matches your active open sales stage internal IDs (and excludes `closedwon` / `closedlost`).
- [ ] Verify `HUBSPOT_PORTAL_ID` matches your HubSpot account ID so record links open the right portal.
- [ ] Keep `DRY_RUN=true` for initial validation and point `SLACK_FALLBACK_CHANNEL` to a non-production test channel.
- [ ] Seed synthetic test deals prefixed with `zzz_TEST_` to verify filtering and due-date logic without disturbing live reps.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Prepare Environment & Import Workflow

1. Copy `.env.example` to `.env` and populate non-secret configuration values plus your `HUBSPOT_PRIVATE_APP_TOKEN` and `SLACK_BOT_TOKEN`.
2. In n8n, select **Import from File** and load `workflow.json`.
3. Keep the workflow **Inactive** while running staged verification.

### Step 2: Dry-Run Test with Synthetic Records (`DRY_RUN=true`)

1. Ensure `DRY_RUN=true` and `INCLUDE_TEST_RECORDS=false` in your configuration.
2. Create synthetic deals in HubSpot with names like `zzz_TEST_Blank_Next_Step` (blank `notes_next_step_due_date`) and `zzz_TEST_Overdue_Deal` (`notes_next_step_due_date` set in the past).
3. Click **Execute Workflow** manually in n8n and inspect `Format Dry-Run Digest Preview` and `Build Run Telemetry Summary`. Confirm `zzz_TEST_` deals are excluded by default and real overdue/blank deals appear in the preview.

### Step 3: Controlled Live Post to a Staging Channel (`DRY_RUN=false`)

1. Set `SLACK_FALLBACK_CHANNEL` to a dedicated staging/test channel (for example, `YOUR_TEST_SLACK_CHANNEL`).
2. Set `DRY_RUN=false` and run the workflow once manually.
3. Verify the Slack digest renders cleanly, contains clickable HubSpot deal URLs, and shows accurate `PAST_DUE` and `MISSING_DUE_DATE` counts.

### Step 4: Enable Weekday Schedule

1. Update `SLACK_FALLBACK_CHANNEL` to your target live digest channel and confirm `HUBSPOT_OPEN_STAGE_IDS` and `APP_TIMEZONE`.
2. Toggle the workflow to **Active** so it runs automatically at `08:00` Monday through Friday (`0 8 * * 1-5`).

---

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `HUBSPOT_PRIVATE_APP_TOKEN` | string (secret) | `""` | Bearer token for HubSpot CRM v3 owners and deal search endpoints. Also falls back to `HUBSPOT_ACCESS_TOKEN`. |
| `HUBSPOT_PORTAL_ID` | string | `"YOUR_PORTAL_ID"` | Used to construct `https://app.hubspot.com/contacts/<portalId>/record/0-3/<dealId>` links in digests. |
| `HUBSPOT_OPEN_STAGE_IDS` | CSV string | `"appointmentscheduled,qualifiedtobuy,presentationscheduled,decisionmakerboughtin,contractsent"` | Open sales stage internal IDs queried in HubSpot deal search. |
| `HUBSPOT_EXCLUDED_PIPELINE_IDS` | CSV string | `""` | Pipeline internal IDs skipped during hygiene evaluation (`skipped.excludedPipeline`). |
| `APP_TIMEZONE` | string | `"UTC"` | IANA timezone used to compute `todayDateStr` (`YYYY-MM-DD`) and normalize timestamps. |
| `DRY_RUN` | boolean | `true` | When `true`, formats Slack digest previews without calling `chat.postMessage`. |
| `FAIL_CLOSED_ON_EMPTY_CONFIG` | boolean | `true` | When `true` and `HUBSPOT_OPEN_STAGE_IDS` is empty, halts with `HALTED_CONFIG_INVALID`. |
| `TEST_RECORD_PREFIX` | string | `"zzz_TEST_"` | Prefix used to detect synthetic test deals by `dealname`. |
| `INCLUDE_TEST_RECORDS` | boolean | `false` | When `false`, deals starting with `TEST_RECORD_PREFIX` are skipped (`skipped.testRecordFiltered`). |
| `MAX_DEALS_PER_RUN` | integer | `500` | Upper bound (`1`–`5000`) on deals fetched per run to protect API quota and memory. |
| `MAX_ITEMS_PER_DIGEST` | integer | `12` | Max (`1`–`50`) flagged deals listed per AE digest before summarizing the remainder (`overflowCount`). |
| `SLACK_BOT_TOKEN` | string (secret) | `""` | Slack bot token (`xoxb-...` in live env) used when `DRY_RUN=false`. |
| `SLACK_FALLBACK_CHANNEL` | string | `"YOUR_SLACK_CHANNEL_NAME"` | Target Slack channel name or channel ID receiving AE digests. |
| `SLACK_OWNER_USER_ID_MAP` | JSON string | `""` | Optional map of lowercase AE email to Slack user ID (`{"ae@example.invalid":"U01234567"}`) for `@mention` formatting. |
| `SLACK_POST_DELAY_MS` | integer | `600` | Delay (`0`–`10000` ms) before each Slack `chat.postMessage` call to smooth burst traffic. |
| `HTTP_MAX_RETRIES` | integer | `4` | Max (`0`–`8`) retry attempts for `429`, `5xx`, or transient network errors. |
| `RETRY_BASE_DELAY_MS` | integer | `1000` | Base (`100`–`30000` ms) exponential backoff delay (`base * 2^(attempt-1) + jitter`). |
| `HTTP_TIMEOUT_MS` | integer | `15000` | Per-request timeout (`2000`–`120000` ms) enforced via `AbortController`. |

---

## Data / Payload / Field / Assertion Reference

### HubSpot Deal Fields Queried & Hygiene Rules

| HubSpot Property | Purpose in Workflow | Hygiene / Formatting Rule |
| --- | --- | --- |
| `dealname` | Display label and test-prefix filter | Defaults to `Untitled Deal (<id>)`; filtered if starting with `TEST_RECORD_PREFIX` when `INCLUDE_TEST_RECORDS=false`. |
| `dealstage` | Queried via `filterGroups` (`EQ`) | Must match one of `HUBSPOT_OPEN_STAGE_IDS`. |
| `pipeline` | Pipeline exclusion check | Skipped if present in `HUBSPOT_EXCLUDED_PIPELINE_IDS`. |
| `hubspot_owner_id` | AE grouping key and owner lookup | Resolved via `/crm/v3/owners`; defaults to `unassigned` (`Unassigned AE`) if blank. |
| `notes_next_step_due_date` | Primary hygiene target | Normalized to `YYYY-MM-DD`. Flagged as `MISSING_DUE_DATE` if blank/unparseable; flagged as `PAST_DUE` if `< todayDateStr`. |
| `hs_next_step` | Context snippet in digest bullet | Truncated to 140 chars; falls back to `(No next step note recorded)`. |
| `amount` | Deal value context | Formatted as whole USD (`$45,000`) when numeric, or `N/A` if blank/non-numeric. |

### Per-AE Digest Payload Structure

```json
{
  "runId": "run_20261201_1764579200000",
  "todayDateStr": "2026-12-01",
  "dryRun": true,
  "slackChannel": "YOUR_SLACK_CHANNEL_NAME",
  "slackUserId": null,
  "ownerId": "10001",
  "ownerName": "Alex Rivera",
  "ownerEmail": "alex.rivera@example.invalid",
  "totalFlagged": 2,
  "pastDueCount": 1,
  "missingCount": 1,
  "overflowCount": 0,
  "digestText": ":clipboard: *Deal Next-Step Date Hygiene Digest* (2026-12-01)\nHi *Alex Rivera*, you have *2* open deal(s) needing a Next Step due-date update (*1* past due, *1* missing):\n• <https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/900001|Acme Expansion> — *Past Due (3d · 2026-11-28)* · $48,000 · _Next step:_ Send revised security packet\n• <https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/900002|Northwind Pilot> — *Missing Due Date* · $24,000 · _Next step:_ Schedule technical scoping call",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": ":clipboard: *Deal Next-Step Date Hygiene Digest* (2026-12-01)\nHi *Alex Rivera*, you have *2* open deal(s) needing a Next Step due-date update (*1* past due, *1* missing):"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "• <https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/900001|Acme Expansion> — *Past Due (3d · 2026-11-28)* · $48,000 · _Next step:_ Send revised security packet\n• <https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/900002|Northwind Pilot> — *Missing Due Date* · $24,000 · _Next step:_ Schedule technical scoping call"
      }
    }
  ]
}
```

### Run Telemetry Output Assertions

- **Empty stage config + fail-closed enabled**: `status === "HALTED_CONFIG_INVALID"` and zero outbound HubSpot or Slack calls occur.
- **Zero flagged deals**: `status === "NO_ACTION_REQUIRED"` and `summary.totalDigestsToSend === 0`.
- **Dry-run mode with flagged deals**: `status === "COMPLETED_DRY_RUN"` and `dryRunPreviews === totalDigestsToSend`.
- **Live mode with flagged deals**: `status === "COMPLETED_LIVE"` and `sentToSlack === totalDigestsToSend`.

---

## Error Handling, Rate Limits & Edge Cases

- **HTTP `429` & `5xx` Responses**: Both HubSpot and Slack fetch helpers retry on `429`, `5xx`, and `AbortController` timeouts up to `HTTP_MAX_RETRIES` using exponential backoff with jitter, honoring `Retry-After` headers when provided.
- **Missing Tokens**: Throws an explicit error immediately if `HUBSPOT_PRIVATE_APP_TOKEN` (or `HUBSPOT_ACCESS_TOKEN`) is missing during HubSpot fetch, or if `SLACK_BOT_TOKEN` is missing when `DRY_RUN=false`.
- **Pagination & Safety Cap**: Iterates cursor paging (`paging.next.after`) across owners and deal search results, stopping cleanly when `MAX_DEALS_PER_RUN` is reached (`fetchMeta.cappedAtMaxDeals = true`).
- **Empty or Malformed Inputs**: Handles empty deal lists, blank `notes_next_step_due_date`, non-ISO date strings, missing owners (`Unassigned AE`), and malformed `SLACK_OWNER_USER_ID_MAP` JSON without crashing.
- **Concurrency & Rollback**: Designed for single-instance scheduled runs (`0 8 * * 1-5`). Because the workflow does not write mutations back to HubSpot, no CRM rollback is required; if a Slack post fails after retries, re-running after resolving the Slack/channel issue replays the morning digest cleanly.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Workflow ends with `HALTED_CONFIG_INVALID` | `HUBSPOT_OPEN_STAGE_IDS` is empty while `FAIL_CLOSED_ON_EMPTY_CONFIG=true`. | Set valid comma-separated HubSpot deal stage IDs in `HUBSPOT_OPEN_STAGE_IDS` or set `FAIL_CLOSED_ON_EMPTY_CONFIG=false` if intentional. |
| `HubSpot HTTP 401` or `403` | Invalid token or missing `crm.objects.deals.read` / `crm.objects.owners.read` scopes. | Regenerate or update `HUBSPOT_PRIVATE_APP_TOKEN` with both required scopes enabled. |
| No Slack messages posted even when deals are overdue | `DRY_RUN` is still `true`, or `hasDigests` is `false`. | Set `DRY_RUN=false` for live posting and verify `HUBSPOT_OPEN_STAGE_IDS` and `APP_TIMEZONE` match your deals. |
| Slack returns `channel_not_found` or `not_in_channel` | Bot is not invited to `SLACK_FALLBACK_CHANNEL` or channel name/ID is wrong. | Invite the Slack app (`/invite @YourBotName`) to the channel and verify `SLACK_FALLBACK_CHANNEL`. |
| Deals marked overdue on the wrong day | `APP_TIMEZONE` does not match your sales team's local business date. | Set `APP_TIMEZONE` to your team's IANA timezone (for example, `America/New_York` or `Europe/Berlin`). |
| Long AE lists truncated in Slack | An AE has more flagged deals than `MAX_ITEMS_PER_DIGEST`. | Increase `MAX_ITEMS_PER_DIGEST` (up to `50`) or rely on the overflow line noting remaining deals in HubSpot. |

---

## Repository Layout

```text
n8n-hubspot-deal-next-step-date-hygiene-nudge-bot/
├── workflow.json              # Importable n8n workflow with guardrails, hygiene logic, and Slack digest
├── README.md                  # Engineering documentation, architecture, setup, and troubleshooting guide
├── DISCLAIMER.md              # Standalone liability limitation and CRM automation risk notice
├── LICENSE                    # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md               # Release history starting at v1.0.0
├── .env.example               # Environment configuration template with safe placeholders
├── .gitignore                 # Git ignore rules for secrets, credentials, test outputs, and OS/IDE files
└── examples/
    └── sample-output.md       # Sanitized sample dry-run preview and telemetry output
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-deal-next-step-date-hygiene-nudge-bot`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
