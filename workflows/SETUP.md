# Sanitized n8n workflow snapshots

These five JSON files derive from the **published** n8n graphs read on 22 December 2026, not the visually reorganized editor drafts. Node parameters, expressions, wiring and model configuration are retained. Credentials, webhook IDs, production sheet IDs/tab IDs, private data table ID and original node IDs were removed or replaced. Imported workflows are inactive; the live deployment was not changed.

| Workflow | File | Role |
|---|---|---|
| 1 | [01-review-classification.json](01-review-classification.json) | Private classification |
| 2 | [02-weekly-pulse-rag.json](02-weekly-pulse-rag.json) | Private weekly pulse + RAG preview |
| 3 | [03-approval-and-draft.json](03-approval-and-draft.json) | Private human-approved log and optional draft |
| 4 | [04-public-review-lab.json](04-public-review-lab.json) | Public isolated sample lab |
| 5 | [05-public-approved-dashboard.json](05-public-approved-dashboard.json) | Public approved read-only dashboard |

## Configure a test environment

1. Install n8n on your own environment; use a version supporting the node types in these exports (Google Gemini, Sheets, Gmail, data tables, webhooks). Import each JSON separately.
2. Connect your own Google Sheets, Gemini and Gmail credentials using n8n's credential manager. Do not paste secrets in files. Verify model availability in your account; the live private classifier/RAG use Gemini 3.5 Flash Lite and the public lab uses Gemini 3.1 Flash Lite.
3. Create a test spreadsheet with tabs `Combined reviews` and `Approved Product Pulse`. Replace the placeholder Google Sheet ID and tab IDs in every Sheets node; replace the placeholder ID in the weekly pulse source-link expression too.
4. Use the following column headers for the input tab (full original dataset not published): 

`platform,review_id,review_date,rating,review_title,review_text,app_version,week_number,week_start,week_end,source,source_url,privacy_redaction,analysis_id,sentiment,primary_theme,sub_theme,fee_related,fee_type,customer_confusion,actionable`

Use unique `analysis_id` values and sanitized, non-sensitive text. The included CSV is a paraphrased evidence sample, not a ready-to-import full schema.

5. Create approved output tab headers:

`report_id,week_number,week_start,week_end,sample_reviews,negative_or_mixed_count,actionable_count,fee_related_count,fee_confusion_count,top_issue_themes,week_over_week_changes,weekly_report,fee_explanation_draft,official_source_urls,approved_at_ist,approval_status,gmail_draft_status,gmail_draft_id`

6. Create a private n8n data table for staged approvals with columns `preview_id` (string), `week_number` (number), `payload_json` (string), `created_at` (string). Replace `YOUR_PREVIEW_TABLE_ID` in workflows 02 and 03. Re-select any resource locators after import.
7. Verify model prompts, retrieval facts and source freshness; test on synthetic data. Use private, authenticated MCP access for workflows 01–03, explicitly enable MCP access for those only if needed; do not expose private tools to anonymous users. Configure HTTPS and rate limits for public webhooks; publish 04 and 05 only after testing. Change webhook paths/HTML endpoint references if needed on your test host.
8. Follow the order in the root README, with human approval only for the exact reviewed preview. Do not create or send real customer email in the test environment.

**Reproduction limitation:** sanitized snapshots are structurally checked but were not re-imported/executed. Resource placeholders and credentials must be reconfigured; the hosted demo is the verified working prototype.
