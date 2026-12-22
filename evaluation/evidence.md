# AI Evaluation & Evidence Log — 22 December 2026

## Verified results

| Check | Evidence | Status |
|---|---|---|
| Intake | Historical source audit: 1,170 sampled reviews (170 iOS, 1,000 Android) | Observed |
| Initial classification coverage | 495/1,170 labeled; 675 pending at initial audit. Subsequent batches ran, but current total was not re-read in this packaging pass. | Partial / historical |
| Weekly pulse | Live approved dashboard showed GP-W1-39, 126/126 labeled in Week 1, 20 negative/mixed, 24 actionable, 7 fee-related, 1 explicit confusion. | Verified |
| RAG | Published workflow has six tagged official sources; eligibility gate, Gemini generation, validation and deterministic fallback; approved output includes four source URLs and refuses account-specific amounts/refunds. | Configuration and output verified; source content freshness not independently rechecked |
| MCP approval | Original persisted log row recorded APPROVED_BY_EXPLICIT_MCP_REQUEST and DRAFT_CREATED; exact-preview gating in published graph. | Verified by approved sheet evidence; no new write |
| Gmail | Recorded DRAFT_CREATED; supplied text is the stored approved fee explanation (not a new direct Gmail read). | Log evidence, not direct draft screenshot |
| Public lab | Browser opened without n8n login prompt and processed synthetic review below. | Pass |
| Dashboard | Public read-only dashboard loaded approved Week 1 report without n8n login prompt. | Pass |
| Privacy | No credentials or private storage resource IDs in exports; public lab is isolated from Sheets writes and Gmail; exported sample paraphrases omit identifying data. | Configuration and packaging check |
| Duplicate source IDs | 54 extra occurrences across 37 platform+ID groups in initial audit; not necessarily duplicate review content. | Requires source review |
| Basic label consistency | 0 contradictions across three automated rules among the 495 initially labeled rows. | Rule check only, not accuracy |
| Independent human-label accuracy | 0 of 20 prepared review cases have human ground-truth labels. | Not measurable |

## Live synthetic test — 22 December 2026

**Input:** I cannot understand why a transaction fee appeared after my trade. Where can I see the breakdown?

**Expected:** negative fee-related feedback, explicit confusion, actionable, no specific fee type asserted.

**Observed:** Negative; Fees and charges; Lack of fee transparency; fee-related Yes; fee type Unspecified; confusion about origin of transaction fee and finding a breakdown; actionable Yes.

**Result:** passes the authored synthetic scenario expectations. One live functional test, not a statistical accuracy estimate or human gold label.

## Independent review protocol

The existing 20-case evaluation workbook was read; the privacy-safe sample is exported in [golden_set.csv](golden_set.csv). Predictions are original AI output. Human fields are intentionally blank. An independent reviewer should label the original redacted reviews without seeing predictions, record corrections and reconcile disagreement before scoring. Agreement per field = matching independently reviewed rows / independently reviewed rows; report numerator and denominator. Do not calculate an accuracy percentage with a zero denominator.

| Field | Human reviewed | Accuracy |
|---|---:|---|
| Sentiment | 0/20 | N/A |
| Primary theme | 0/20 | N/A |
| Fee-related | 0/20 | N/A |
| Actionable | 0/20 | N/A |
| Fee type | 0/20 | N/A |

Remaining limitations: no independent labels, no current full-corpus coverage reread, no load/abuse test, no fresh source-content verification. The prototype and approved report were verified in a live browser; source reports are historic snapshots. No claims of population representativeness.
