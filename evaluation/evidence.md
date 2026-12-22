# AI Evaluation & Evidence Log — updated 23 December 2026

## Verified results

| Check | Evidence | Status |
|---|---|---|
| Intake | Historical source audit: 1,170 sampled reviews (170 iOS, 1,000 Android) | Observed |
| Current classification coverage | 745/1,170 valid labels (63.7%); 425 pending, 0 invalid against published label rules. 1,170 distinct analysis IDs. Re-read the classification columns on 23 Dec 2026. | Partial — 6 complete weeks |
| Weekly pulse | Live approved dashboard showed GP-W1-39, 126/126 labeled in Week 1, 20 negative/mixed, 24 actionable, 7 fee-related, 1 explicit confusion. | Verified |
| RAG | Published workflow has six tagged official sources; eligibility gate, Gemini generation, validation and deterministic fallback; approved output includes four source URLs and refuses account-specific amounts/refunds. | Configuration, output and six source references rechecked 23 Dec; KB-06 older indexed copy |
| MCP approval | Original persisted log row recorded APPROVED_BY_EXPLICIT_MCP_REQUEST and DRAFT_CREATED; exact-preview gating in published graph. | Verified by approved sheet evidence; rejection test #84 blocked before write |
| Gmail | Re-read the approved Sheets row: DRAFT_CREATED and the original private draft ID matched. Gmail direct read was unavailable; supplied text is the stored approved fee explanation. | Log evidence, not direct draft screenshot |
| Public lab | Browser opened without n8n login prompt and processed synthetic review below. | Pass |
| Dashboard | Public read-only dashboard loaded approved Week 1 report without n8n login prompt. | Pass |
| Privacy | No credentials or private storage resource IDs in exports; public lab is isolated from Sheets writes and Gmail; exported sample paraphrases omit identifying data. | Configuration and packaging check |
| Duplicate source IDs | 54 extra raw platform+ID occurrences across 37 iOS groups; all 37 contain distinct normalized review text; zero repeated normalized date/rating/title/text composites within these groups. | Source-ID reuse investigated; no automatic deletion |
| Basic label consistency | 0 contradictions across three automated rules among the 495 initially labeled rows. | Rule check only, not accuracy |
| Independent human-label accuracy | 0 of 20 prepared review cases have human ground-truth labels. | Not measurable |

## Live synthetic test — 22 December 2026

**Input:** I cannot understand why a transaction fee appeared after my trade. Where can I see the breakdown?

**Expected:** negative fee-related feedback, explicit confusion, actionable, no specific fee type asserted.

**Observed:** Negative; Fees and charges; Lack of fee transparency; fee-related Yes; fee type Unspecified; confusion about origin of transaction fee and finding a breakdown; actionable Yes.

**Result:** passes the authored synthetic scenario expectations. One live functional test, not a statistical accuracy estimate or human gold label.

## Current classification coverage (23 December 2026)

Read all 1,170 review rows' week numbers and seven classification fields. Applied the published weekly pulse's label enum and consistency rules. This measures completion and structural validity, not independent accuracy.

| Week | Sample size | Valid | Pending | Invalid |
|---|---:|---:|---:|---:|
| 1 | 126 | 126 | 0 | 0 |
| 2 | 118 | 118 | 0 | 0 |
| 3 | 119 | 119 | 0 | 0 |
| 4 | 124 | 124 | 0 | 0 |
| 5 | 115 | 115 | 0 | 0 |
| 6 | 118 | 118 | 0 | 0 |
| 7 | 110 | 25 | 85 | 0 |
| 8 | 116 | 0 | 116 | 0 |
| 9 | 115 | 0 | 115 | 0 |
| 10 | 109 | 0 | 109 | 0 |
| **Total** | **1170** | **745** | **425** | **0** |

Week 1's original approved report remains unchanged. No additional model processing, approvals or draft actions were performed for this audit. The existing Gemini credential is unmanaged, and billing/free quota could not be confirmed; 425 pending rows are not processed to avoid unapproved costs.

## Independent review protocol

The existing 20-case evaluation workbook was read; the privacy-safe sample is exported in [golden_set.csv](golden_set.csv). Predictions are original AI output. Human fields are intentionally blank. An independent reviewer should label the original redacted reviews without seeing predictions, record corrections and reconcile disagreement before scoring. Agreement per field = matching independently reviewed rows / independently reviewed rows; report numerator and denominator. Do not calculate an accuracy percentage with a zero denominator.

| Field | Human reviewed | Accuracy |
|---|---:|---|
| Sentiment | 0/20 | N/A |
| Primary theme | 0/20 | N/A |
| Fee-related | 0/20 | N/A |
| Actionable | 0/20 | N/A |
| Fee type | 0/20 | N/A |

Remaining limitations: no independent human labels, 425 pending review classifications, no load/abuse test, no direct Gmail draft read (connector requires reauthentication), sanitized exports not re-imported and executed. Six references reviewed; one was an older indexed copy. The prototype and approved report were verified in a live browser; source reports are historic snapshots. No claims of population representativeness.


## Secondary AI review — 23 December 2026

A second AI-assisted reviewer examined the 20 original review records against the same five classification fields. Original predictions were available in prior project context, so this is **non-blinded**, not independent human ground truth. The [case-level comparison](secondary_ai_review.csv) records secondary labels and rationale without raw review text or reviewer identifiers. Original predictions and blank human fields remain unchanged.

| Field | Agreement | Percentage |
|---|---:|---:|
| Sentiment | 18/20 | 90% |
| Primary theme | 20/20 | 100% |
| Fee-related | 20/20 | 100% |
| Actionable | 20/20 | 100% |
| Fee type | 20/20 | 100% |
| All field comparisons | 98/100 | 98% |

18/20 cases agreed on all five fields. The sample is purposive, not representative; close agreement is not an estimate of model accuracy. Two disagreements flagged for genuine human adjudication: GR-0005 (neutral vs negative: text expresses friction locating intraday movers) and GR-0008 (positive vs neutral: a feature request without explicit praise). No labels are silently replaced.

## Additional workflow guardrail tests

| Test | Expected | Observed | Outcome |
|---|---|---|---|
| Approval input decision REJECT | Stop before write/draft | Execution 84 stopped at Validate explicit approval with BLOCKED: explicit human APPROVE required | PASS |
| Public review 5 characters | Reject before model | Execution 86 stopped at Validate and redact input, 10–1000 character constraint | PASS |
| Public review 1,001 characters | Reject before model | Execution 85 stopped at Validate and redact input, 10–1000 character constraint | PASS |
| Verify approved log after rejection | No new appended report; original status persists | One existing report GP-W1-39; APPROVED_BY_EXPLICIT_MCP_REQUEST; DRAFT_CREATED; private draft ID matches | PASS |
| Official fee reference content | Stored general procedures supported by official Groww references | Six retrieved; KB-06 from older index, five current crawl. No fee amount asserted. | PASS with freshness qualification |

The three intentional error executions are successful **guardrail checks**, not successful workflow runs. They ended before provider generation or external writes. No load or adversarial model test was run; no fresh Gmail draft created.

## Human review status

Human verification cannot be completed by AI. 0/20 human independent cases remain and no human agreement rate is reported. See the labeling template. No human sign-off has been fabricated.

## Source identifier investigation — 23 December 2026

Read 1,170 records' platform, source ID, date, rating, title and text; compared normalized text and date/rating/title/text composites within repeated platform+source-ID groups. There were 37 groups (all iOS) with 54 extra source-ID occurrences. All 37 groups contain distinct normalized text; there were **0 repeated normalized texts within the same platform+source-ID group and 0 duplicate composites** within those groups. This strongly suggests source identifier reuse or collision, not duplicate content on that test. Preserve distinct review records and use the unique `analysis_id` key; no source rows were deleted. This does not prove cross-ID review uniqueness; general repeated short texts are not reliable deletion criteria.
