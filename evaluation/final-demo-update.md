# Public RAG update — 23 December 2026

## Published prototype
- Live workflow 04 version: 8a4cfffd-3d32-4ee8-980f-af86c49a2ba1; both webhook triggers activated.
- [Interactive lab](https://n8n-production-be73ae64.up.railway.app/webhook/groww-ai-lab) — opened in browser without login and successfully tested using the built-in synthetic DP-charge review and **Retrieve sources only (no AI)**. The page displayed four of six curated facts, matched topics, match scores, KB-04/01/02/03 links, checked date 2026-12-22 and cited source-only bullets; AI classification was explicitly not run.
- [Sanitized current export](../workflows/04-public-review-lab.json). It excludes credential references and server webhook identifiers and is inactive on import.

## Design
Retrieval now occurs *before* generation via a distinct n8n Code node. Keyword/tag ranking selects up to four relevant facts from six curated official sources; the existing Gemini node receives the redacted review and selected facts together and requests both classification and a source-grounded explanation. The validator rejects citations outside retrieved IDs, missing required structure and numerical/URL claims; the output labels whether it is model-generated or source-only. Structural validation is not semantic entailment verification. Sources older than 30 days are blocked until refreshed. No live search, embeddings, vector database, extra model call or retry. Public demo is isolated from internal approval/logging/Gmail.

## Controlled regression tests (synthetic input; Gemini pinned, not actual inference)
| n8n execution | Test | Observed result |
|---|---|---|
| 92 | DP charge confusion + valid simulated Gemini output | Four facts retrieved (KB-04, KB-01, KB-02, KB-03); valid citations accepted and RAG schema returned |
| 93 | AMC confusion, retrieval-only | KB-03 retrieved; AI branch bypassed |
| 94 | Unknown citation KB-99 from simulated model | SOURCE_FALLBACK_INVALID_GENERATION; source facts only |
| 95 | Non-fee app-freeze review | Zero fee facts; SKIPPED_NOT_FEE_RELATED |
| 96 | Simulated provider error | MODEL_UNAVAILABLE; no fabricated labels, retrieved source facts only |

All five completed successfully. These are implementation regression tests, not human labels or proof of actual model accuracy/live generation. Live browser validation verified retrieval and UI integration but did not call Gemini: remaining free quota/billing status is unconfirmed. No paid resources or subscriptions were added.

## Earlier version and other outstanding items
The previous public page (version c241249a-4d31-41dd-a0d1-b194aca390cb) displayed static fee guidance after Gemini classification; this has been replaced by retrieval before generation. Private weekly RAG and approval workflows are unchanged. Outstanding broader submission items remain private weekly report formatting and quotes, Google Docs append, free-quota confirmation for 425 pending classifications, genuine human review and direct Gmail verification.
