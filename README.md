# Groww AI Review Intelligence

Independent educational prototype by Mudit Dubey — NextLeap PM Fellowship, Milestone 5. Not affiliated with Groww.

## Try it
- [Interactive AI Review Lab](https://n8n-production-be73ae64.up.railway.app/webhook/groww-ai-lab)
- [Approved Weekly Product Pulse](https://n8n-production-be73ae64.up.railway.app/webhook/groww-public-demo)

The public review lab was updated and republished on 23 December 2026. Live browser retrieval-only testing succeeded; the new generation path was tested with pinned model output, not a fresh Gemini call. See [public RAG test evidence](evaluation/final-demo-update.md) and [evaluation evidence](evaluation/evidence.md).

## Problem and fee issue

Raw Android and iOS app-store reviews are hard to convert into a weekly product pulse. Week 1 (5–11 Oct 2026) had 126 sampled reviews, 7 fee-related (5.6%) and one explicit fee-confusion case (1/7 fee-related; 1/126 overall). The recurring concern is understanding transaction charges and locating the fee breakdown; the review does not establish an incorrect charge. The source-backed response explains fee history and contract notes without determining account-specific fees.

## How to run

**Public demo:** open the lab, enter one non-sensitive review (up to 1,000 characters), select **Analyze with AI + RAG** for labels and a cited fee explanation when eligible. Inspect the retrieved facts, source IDs, match scores, official links, and generation status. Choose **Retrieve sources only (no AI)** to test dynamic retrieval without using Gemini quota. Open the dashboard for the human-approved aggregate report.

**Private workflow:** see [setup guide](workflows/SETUP.md). Import the five sanitized published workflow snapshots, configure your own test Google Sheets, data table and credentials. Imports are inactive and intentionally stripped of credential and private resource identifiers.

1. **01 Review Classification:** manual or authorized MCP run; `batch_limit` 1–50. Repeat for pending reviews until the selected week is complete.
2. **02 Weekly Product Pulse & RAG:** preview `week_number` (0 = latest complete week; 1–10 specific week). Review evidence, metrics and source-backed fee explanation.
3. **03 Human Approval & Gmail Draft:** use exact `preview_id`, `decision=APPROVE`, and explicit `create_gmail_draft` true/false only after reviewing the preview. A report is logged and an optional recipient-free unsent draft is created.
4. **04 Interactive Review Lab:** public sample → redact → keyword/tag rank → retrieve up to four of six curated official facts → one Gemini call for classification and a cited fee draft → citation/amount checks → display evidence, product suggestion and simulated approval. No internal writes.
5. **05 Approved Product Pulse Dashboard:** read-only public approved aggregates.

## Where MCP approval happens

Between private preview and the Sheets write/optional Gmail draft, in workflow 03. Human approval is required for the exact staged preview. No automatic email sending; public visitors cannot approve or write data. See [approved entry](approved_entry.md) and [draft text](email_draft.md).

## Architecture and RAG

Google Sheets → Gemini classification → structured-label validation → weekly aggregation → deterministic retrieval by fee tags from six curated official Groww sources → Gemini grounded generation when eligible → source/amount validation and safe template fallback → private preview → explicit human approval → approved log and optional draft. No vector database or embeddings. Public demos are separate from privileged actions.

### Public prototype RAG

The public RAG node is `Retrieve official fee knowledge`. It matches fee-related words and product tags to six curated facts, ranks and selects up to four, and passes only the selected facts and redacted review into Gemini in the same request used for classification. For example, a DP-charge review retrieves DP guidance, transaction history, contract note and pricing; an AMC-only review retrieves pricing; an app-freeze review retrieves zero fee sources. Each generated bullet must cite at least one retrieved ID. Stale knowledge (>30 days since 22 Dec 2026), unmatched facts, non-fee reviews, and absence of explicit fee confusion suppress generation or guidance as applicable. Unknown citations or invalid generation return the retrieved facts only, not an invented AI answer. API errors also return source-only fallback; no fabricated classification. Sources are curated, not live web retrieval, and citation checks are structural rather than proof of semantic entailment. The public UI links citations to official pages; approval is simulation only.

Import the updated [public workflow export](workflows/04-public-review-lab.json), attach your own existing Gemini credential for AI mode, and publish both webhooks. Retrieval-only works without a model invocation. No new paid services, vector store, model retry, or extra model request were added. A fresh live-generation call was intentionally not made during this update because remaining free quota/billing status was not independently confirmed.

## Submission evidence

| Required artifact | File |
|---|---|
| Weekly product pulse | [Weekly report](weekly_product_pulse.md) |
| Notes showing appended entry | [Approved log evidence](approved_entry.md) |
| Email draft text | [Draft evidence](email_draft.md) |
| Review CSV sample | [Ten privacy-safe paraphrased records](reviews_sample.csv) |
| Official source list | [Six curated URLs](sources.md) |
| Evaluation | [Evidence and limitations](evaluation/evidence.md), [20-case labeling template](evaluation/golden_set.csv), [case-level secondary AI review](evaluation/secondary_ai_review.csv) |
| Sanitized exports | [Five workflows and setup](workflows/SETUP.md) |

## Limitations

The weekly report is a historical snapshot, not population prevalence. Latest read-only coverage audit: 745/1,170 sampled review records have valid structured labels (63.7%); six weeks are complete and 425 reviews remain pending. Review paraphrases are not direct quotes or independent human labels. There are zero independently human-labeled cases of the 20 prepared; accuracy is not yet measurable. A secondary AI review of all 20 actual cases agreed on 98/100 field comparisons (18/20 sentiment, 20/20 each for theme, fee-related, actionable and fee type). This is non-blinded AI-to-AI agreement, not accuracy or human verification. The 23 Dec source recheck located all six official references; rejection and public input-boundary checks passed. Usage limits require ongoing monitoring. No financial advice, account-specific charge determination or refund promises.

The live hosted page and retrieval-only path are browser-verified; new generation/validation branches were tested using synthetic pinned model outputs, not a new live Gemini request. Sanitized exports are for inspection and reconstruction, not independently deployed/tested after redaction. Do not commit secrets or private customer data.
