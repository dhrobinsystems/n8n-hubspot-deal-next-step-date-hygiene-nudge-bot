# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-deal-next-step-date-hygiene-nudge-bot`  
**Publisher:** dhRobin Systems

## Educational & Architectural Demonstration Purpose

Use at your own risk. The code, workflows, configurations, documentation, and scripts provided in this repository (`n8n-hubspot-deal-next-step-date-hygiene-nudge-bot`) are provided for educational and architectural demonstration purposes only.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, lost profits, lost revenue, lost pipeline, lost or corrupted data, business interruption, or reputational harm—resulting from the use, misuse, modification, or deployment of these scripts, workflows, or examples. Everything in this repository is provided "as is" and "as available," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, and non-infringement.

## CRM Data, Lead Routing & Alerting Risks

CRM and messaging automation carries inherent operational and technical risks. Misconfigured stage or pipeline filters, timezone mismatches, incorrect property mappings, malformed payloads, unexpected API responses, or aggressive polling and retry intervals can:

- Produce inaccurate or misleading pipeline or SLA hygiene alerts.
- Cause deals, accounts, or leads to be overlooked, mis-prioritized, or mis-routed.
- Unintentionally overwrite, alter, or corrupt CRM or messaging state if extended or modified.
- Exhaust HubSpot, Slack, or n8n API rate limits or execution quotas.
- Flood Slack channels or direct messages with repetitive or unintended notifications.

Even when a workflow is designed around read-only checks and dry-run defaults, you must always verify behavior, inspect generated payloads, and test thoroughly in a non-production or sandbox environment before enabling live notifications or connecting to production CRM data.

## User Responsibility & Legal Compliance

You are solely responsible for:

1. **Regulatory & Legal Compliance:** Ensuring your use of this workflow complies with all applicable laws, regulations, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA/CPRA, and CASL) as well as employment, labor, and workplace-monitoring rules that may apply to automated rep-level reporting or nudges.
2. **Platform Terms & Rate Limits:** Adhering to the terms of service, acceptable use policies, security requirements, and API rate limits of HubSpot, Slack, n8n, and any third-party services you integrate.
3. **Testing, Access Control & Operational Oversight:** Properly configuring authentication, least-privilege scopes, secret management, channel permissions, and staging/sandbox testing prior to any production rollout.