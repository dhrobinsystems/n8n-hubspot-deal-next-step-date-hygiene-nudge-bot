# Sanitized Sample Output

Below is a sanitized dry-run execution example (`DRY_RUN=true`) illustrating how open deals with past-due or missing Next Step due dates are consolidated into a single per-AE Slack digest alongside the final run telemetry summary.

## Dry-Run AE Digest Preview (`Format Dry-Run Digest Preview`)

```json
{
  "status": "DRY_RUN_PREVIEW",
  "runId": "run_20261201_1764579200000",
  "todayDateStr": "2026-12-01",
  "ownerId": "10001",
  "ownerName": "Jordan Taylor",
  "ownerEmail": "jordan.taylor@example.invalid",
  "targetChannel": "YOUR_SLACK_CHANNEL_NAME",
  "totalFlagged": 2,
  "pastDueCount": 1,
  "missingCount": 1,
  "previewText": ":clipboard: *Deal Next-Step Date Hygiene Digest* (2026-12-01)\nHi *Jordan Taylor*, you have *2* open deal(s) needing a Next Step due-date update (*1* past due, *1* missing):\n• <[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800101](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800101)|Contoso Annual Renewal> — *Past Due (4d · 2026-11-27)* · $60,000 · _Next step:_ Confirm procurement sign-off date\n• <[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800102](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800102)|Fabrikam Expansion> — *Missing Due Date* · $32,000 · _Next step:_ Book architecture walkthrough",
  "previewBlocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": ":clipboard: *Deal Next-Step Date Hygiene Digest* (2026-12-01)\nHi *Jordan Taylor*, you have *2* open deal(s) needing a Next Step due-date update (*1* past due, *1* missing):"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "• <[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800101](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800101)|Contoso Annual Renewal> — *Past Due (4d · 2026-11-27)* · $60,000 · _Next step:_ Confirm procurement sign-off date\n• <[https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800102](https://app.hubspot.com/contacts/YOUR_PORTAL_ID/record/0-3/800102)|Fabrikam Expansion> — *Missing Due Date* · $32,000 · _Next step:_ Book architecture walkthrough"
      }
    }
  ]
}