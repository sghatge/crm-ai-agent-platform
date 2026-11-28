# MarketingSkills integration map — CRM AI Agent Platform

Upstream: https://github.com/coreyhaines31/marketingskills (MIT; retain licence and attribution when redistributing).

The eight existing deterministic CRM workflows remain primary. Selected marketing skills may provide optional structured guidance:
- email-sequence, churn-prevention → Lifecycle & Segmentation
- analytics-tracking, ab-test-setup → Performance Analyst
- customer-research → Campaign Manager
- revops → lifecycle handoff
- copywriting / copy-editing → draft content only
- seo-audit / content-strategy → optional acquisition planning

## Guardrails
This starter remains a local prototype unless integrations are separately configured. Skills do not create live CRM connectivity or execution authority. Keep deterministic checks, evidence labels, and downloadable outputs. Use synthetic data and never commit secrets or customer data. No sends, CRM writes, audience activation, consent changes, or production workflow actions without policy enforcement, audit logging, and named human approval.

Review and pin upstream commit, import into a separate namespace, inspect scripts and dependencies, and run existing tests before enabling routing. Do not overwrite existing agent workflows.
