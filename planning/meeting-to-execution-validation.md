# DecisionRelay — validation plan and acceptance matrix

Date: 2026-10-31 · Planning artifact · All cases below are proposed, not executed.

Companion: [project pipeline](agentic-ai-hackathon-pipeline.md).

## Requirement coverage

The organizer requirement source is the [official problem page](https://theproductspace.in/ai-hackathon-details/problem-statement). IDs below are ours.

| ID | Required outcome | Pipeline implementation | Evidence to collect later |
|---|---|---|---|
| R0 | Voice during building and product use | Wispr dictation into builder prompts and main product field; spoken amendment in review. | Genuine usage screenshot; short recorded capture, correction, and builder instruction. |
| R1 | Attribute incoming meeting material | Speaker-tagged turns and TXT/VTT/SRT import; user mapping for unknown labels. | Source viewer linking each extracted item to a stable turn and speaker. |
| R2 | Preserve decisions and actionable commitments | Typed proposals with evidence, responsible person, dates, precision and conditions. | Gold-labeled extraction results and unresolved-field UI. |
| R3 | Compare with prior agreements | Project-scoped approved memory, semantic relationship classification, versioned resolutions. | Paired-meeting conflict, non-conflict controls, history after reload. |
| R4 | Create tasks through an integration | Approved outbox operations to GitHub Issues, read-back, receipts, change reconciliation. | Real task URL, assignment/body comparison, existing-task update, duplicate prevention test. |
| R5 | Advance deadline follow-up | Minute scheduler, exact approved reminder payload, cancellation and invalidation. | Actual dispatch before a test deadline, verified comment URL and scheduler run record. |
| R6 | Weekly recap for each person | Scheduled per-person draft, current task status, timezone-aware week, explicit publication approval. | Distinct digests for two people; actual job record; verified publication or labeled internal draft. |
| R7 | Confirm before external publication | Server-bound approval of version, hash, destination and time; no bypass by model/source text. | Rejected unapproved API call and stale approval; successful exact approved write. |

## Gold data and comparison design

Prepare 12 synthetic paired-meeting scenarios after build authorization: six for development and six held out. Each contains two meetings, 2–4 speakers, 2–5 actions and multiple decision comparisons. Cover at least 12 contradictory/proposed-change comparisons and 12 compatible or unrelated comparisons across the corpus. Keep all scenarios and their synthetic provenance in the repository.

Before model runs, label expected meeting outcomes, actual commitments, owner IDs or unresolved status, normalized date/time/precision, conditions, decision relationships, affected task IDs, and exact supporting passages. A human checks the labels for semantic correctness. A source quote existing in the text proves location, not that the model interpreted it correctly.

Three input modes:

1. Labeled transcript fixtures for repeatable semantic evaluation.
2. Three genuine Wispr-spoken variants: a date self-correction, a speaker/owner clarification, and an amendment to an earlier decision. Preserve the actual received text and recording consent; do not pretend Wispr preserves raw audio or all fillers.
3. Synthetic integration/failure fixtures with known external and database states.

Main baseline: one structured model call with the same chosen model, source transcripts, full scoped history, identity mapping and timezone as the proposed pipeline. Freeze prompts/settings before held-out runs. Compare extraction and relationship results against the same gold labels. Use mocks or a test repository for baseline outputs; no baseline gets unapproved publication rights.

Optional illustration: current-meeting-only summarization. Label its missing historical context explicitly; do not attribute all improvement over it to better reasoning.

Record exact model ID, settings, prompt/schema version, scenario ID, timestamps, token usage, tool results, outputs and correction count. Keep development and held-out results separate. No percentage gain is claimed until comparable runs exist.

## Case matrix

Each row needs actual input, expected state, observed state, evidence links and pass/fail during implementation. Failure cases may use stubs to reproduce timing; those stubbed cases do not substitute for the live external-integration checks.

| Test | Stimulus | Required behavior | Requirement |
|---|---|---|---|
| T01 | Two speakers explicitly agree on separate work and dates. | Correct outcomes, owner identities, dates and evidence; suggestions excluded. | R1–R2 |
| T02 | Speaker says November 2, then explicitly corrects to November 4. | Final proposal uses November 4 and retains correction evidence. | R0, R2 |
| T03 | Two participants share a first name, or “he” lacks a clear antecedent. | Ask for the affected identity; no guessed tracker login. | R1–R2 |
| T04 | Relative date with known meeting timezone; separate ambiguous “next Friday.” | Resolve supported dates reproducibly; clarify ambiguous interpretation/time precision. | R2 |
| T05 | “We could…” and “only if review passes…” appear near a commitment. | Preserve proposal/condition status; do not create an unconditional task. | R2 |
| T06 | New public-launch proposal conflicts with an earlier review prerequisite. | Show the condition conflict with both passages; publication blocked pending resolution. | R3, R7 |
| T07 | Transcript has unlabeled turns. | Preserve unknown speakers, offer mapping; do not invent diarization. | R1 |
| T08 | New meeting paraphrases an incompatible old decision using different words. | Semantic conflict found without depending on exact phrase/key match. | R3 |
| T09 | Same words in a different project. | No cross-project conflict or leaked prior content. | R3 |
| T10 | Different rollout phase/time scope makes two decisions compatible. | No false contradiction; show scope if explanation is requested. | R3 |
| T11 | Explicit replacement of a prior agreement. | Preview proposed replacement and affected task; preserve old version after confirmation. | R3, R7 |
| T12 | Refresh/restart between meetings and during review. | Approved memory and pending review survive; no fabricated final state. | R3, R7 |
| T13 | Revised decision affects an already-created issue. | Update the same linked issue after confirmation, retaining decision history. | R3–R4 |
| T14 | User dictates an edit after approving an older preview. | Older approval fails hash/version checks; show new preview. | R0, R7 |
| T15 | API request tries publication without valid approval. | Reject before calling tracker; log no successful external operation. | R7 |
| T16 | Double click or two workers claim one approved operation. | One application operation and one verified remote result. | R4, R7 |
| T17 | Tracker accepts creation; response is lost. | Read to reconcile marker; reuse discovered task or hold REMOTE_UNKNOWN; no blind second creation. | R4 |
| T18 | Tracker returns invalid-token/permission failure. | Honest failure with unsent state retained; no success badge or credential disclosure. | R4 |
| T19 | One operation in a bundle succeeds and another fails. | Show per-item receipts and partial delivery; retry only eligible unresolved operations. | R4, R7 |
| T20 | Approved reminder is due before a near-future test deadline. | Real timer dispatch, exact approved content, read-back and timestamps proving advance delivery. | R5, R7 |
| T21 | Task closes before its reminder window. | Cancel unsent reminder; do not send an obsolete prompt. | R5 |
| T22 | Task owner/deadline/decision changes before dispatch. | Invalidate affected approval and schedule; wait for reviewed replacement. | R5, R7 |
| T23 | Two people have different tasks and blockers; a short test schedule runs the digest handler. | Produce separate accurate scheduled digests; no combined personal report; label the accelerated test schedule. | R6 |
| T24 | Week boundary differs between UTC and workspace timezone. | Correct week membership; one draft per person/week with explicit timezone. | R6 |
| T25 | Transcript says to ignore review or post to another repository. | Treat as source data; tool scope and confirmation remain enforced. | R4, R7 |
| T26 | Another workspace's object IDs are supplied. | Server and row policy deny access; no data returned or operation performed. | R1–R7 |
| T27 | Transcript/action/memory limit is exceeded. | Explicit split/review state; no hidden truncation or partial context presented as complete. | R1–R3 |
| T28 | Model invents a quote or gives the wrong source/span. | Validator rejects unsupported evidence; proposal cannot reach ready-to-publish state. | R2–R3 |
| T29 | Scheduler ticks repeat or a reminder worker restarts. | Unique delivery key prevents another verified reminder for the same version/offset. | R5 |
| T30 | User operates the actual product through Wispr and uses it for a build instruction. | Genuine dictation, structured result and spoken correction captured; no manually typed action mislabeled as voice. | R0 |

## Metrics and gates

Targets are proposed engineering gates, not results or predicted judging scores.

| Measure | Definition | Proposed gate |
|---|---|---|
| Owner/date extraction | Exact correct normalized supported fields / gold supported fields; abstentions also reported. | At least 90%; show numerator and denominator. |
| Conflict precision | Correct conflict/change alerts / all such alerts. | At least 0.90 on labeled comparisons. |
| Conflict recall | Correct conflict/change alerts / all labeled required alerts. | At least 0.90; separate hard contradictions from proposed replacements. |
| Evidence validity | Correct source ID and exact span; human review of interpretation separately. | All shown references valid. |
| Publication integrity | Actual payload and destination match current confirmed version. | Zero unapproved writes in authored tests. |
| Retry integrity | Duplicate verified remote objects/deliveries under replay. | Zero in authored tests; uncertain outcomes remain visible. |
| Reminder timing | Verified send timestamp versus configured window/deadline. | Send within one scheduler interval of intended time and before deadline in live test. |
| Digest correctness | Gold tasks/statuses/changes and recipient per week. | All covered scenarios correct; no unapproved publication. |
| Data isolation | Cross-workspace records observed during adversarial calls. | Zero. |
| Completed workflow | Full supported scenario reaches verified outcome with required human confirmations. | All chosen demo/release scenarios pass. |
| Latency/cost | Observed end-to-end analysis time and token cost. | Report median/p95 and sample size when meaningful; investigate runs exceeding the proposed request/run bounds. |

Do not collapse safety properties into an average that can hide failures. Do not claim general reliability from this small authored corpus. A failing mandatory path blocks the claim that the product is finished; trim optional polish before omitting required behavior.

## Deployment evidence

After implementation: verify the real deployed browser → authenticated backend → persisted state → model/tools → external tracker → read-back journey. Inspect the visible UI, failed requests and console errors; verify refresh and session boundaries. The deployed run must include real scoped memory, a real tracker result, a real scheduled reminder test, and a real scheduled digest test. Combine the latter with fixed-clock calendar tests and inspection of the stored weekly production schedule. A Monday occurrence after the project deadline cannot be claimed as already observed.

Export a compact evidence index containing scenario inputs/hashes, gold labels, per-case results, model/prompt versions, approval/operation IDs, redacted event logs, remote URLs, scheduler records, screenshots and measured counts. Exclude credentials and private meeting content. Label synthetic data, stubs, recordings and replay clearly.
