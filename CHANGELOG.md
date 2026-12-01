# Changelog

All notable changes to `n8n-hubspot-deal-next-step-date-hygiene-nudge-bot` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-12-01

### Added
- Weekday morning schedule trigger (`0 8 * * 1-5`) and configuration normalization with safe defaults (`DRY_RUN=true`, `FAIL_CLOSED_ON_EMPTY_CONFIG=true`).
- Paginated HubSpot CRM v3 owner lookup and open-stage deal search with `429`/`5xx` exponential backoff, jitter, `Retry-After` handling, and `MAX_DEALS_PER_RUN` cap.
- Hygiene evaluation for blank/unparseable or past-due `notes_next_step_due_date` values using `APP_TIMEZONE` calendar dates (`YYYY-MM-DD`), with pipeline and `TEST_RECORD_PREFIX` filtering.
- Per-AE digest aggregation with clickable HubSpot deal URLs, overdue severity sorting, `MAX_ITEMS_PER_DIGEST` overflow summaries, dry-run preview mode, and rate-paced Slack `chat.postMessage` dispatch.
- Full repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).