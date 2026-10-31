# Agentic AI Hackathon ’26 — recommended project and execution pipeline

Date: 2026-10-31 · Author: Codex · Phase: planning only

**Recommendation: choose problem 3, meeting-to-execution, and build “DecisionRelay” (working name).** This is a proposed track choice, not a recorded user selection. The official brief and complete published scoring breakdown are now available; the earlier missing-source blocker is resolved. Nothing has been implemented, deployed, registered, posted, or submitted by this planning work.

## 1. What the competition rewards

The [official one-pager](https://theproductspace.in/ai-hackathon-details) publishes this distribution. Earlier broad marketing descriptions are superseded by these specific weights.

| Criterion | Points out of 100 | Evidence our proposed project should provide |
|---|---:|---|
| Wispr Flow usage | 20 | Genuine spoken building instructions, product input, and spoken corrections; usage capture and a short recorded example. |
| Prototype quality and UX | 20 | Complete capture → conflict review → confirmed execution journey, readable evidence, recoverable failures. |
| AI integration | 20 | Semantic extraction, scoped memory retrieval, decision comparison, conditional tool use, verified outcomes. |
| Problem understanding | 15 | Preserve who agreed to what; stop contradictory work from silently becoming a task. |
| LinkedIn content and engagement | 15 | Clear progress story, real product demonstration, voice-use evidence, relevant responses. |
| Innovation and creativity | 10 | Source-linked decision history with an explicit view of which tasks a changed decision affects. |

Additional engagement awards: first +10; ranks 2–3 +9; 4–7 +8; 8–15 +7; other qualifying posters +6. Published arithmetic therefore permits a maximum of 110, not 100 including bonuses. The organizer does not publish subcriterion point allocations, tie-breaking, or whether engagement is aggregated across posts. Do not invent them.

Voice and LinkedIn together control 35 base points. Establish genuine evidence for both. Once the ordinary posting bonus is secured, the published difference between +6 and +10 is four points; sacrificing a working core to chase engagement would be a poor tradeoff. This is our strategic interpretation, not an organizer rule.

## 2. Understand the brief and choose a tractable track

The [official problem page](https://theproductspace.in/ai-hackathon-details/problem-statement) offers five tracks. The following is our feasibility judgment, not an official ranking:

| Track | Main engineering burden | Judgment for this one-day build |
|---|---|---|
| Media studio | Video processing plus persistent creator feedback | Strong visual story, substantial processing and evaluation risk. |
| Exam tutor | Pedagogical state, diagnosis, scheduling, classroom views | Good learning loop; difficult to establish educational correctness quickly. |
| Meeting execution | Persistent decisions, conflict reasoning, tracker side effects | Recommended: one clear demonstration can expose the central requirements. |
| Finance coach | Varied statement formats, user correction rules, financial simulations | Broad parsing and accounting surface; many opportunities for silent errors. |
| Career coach | Fresh job evidence, interview assessment, adaptive planning | Feasible, but distinctiveness and evaluation require more external content. |

Every track requires Wispr both during construction and as the primary way the user enters information. We will use its actual dictation into a focused text field; we will not invent an embedded Wispr API or claim automatic multi-speaker audio diarization.

For the chosen track, the required coverage is: attributed transcript intake; meeting outcomes with responsible people and dates; comparison against retained decisions; integrated tracker tasks; advance deadline prompts; individualized weekly recaps; review before publication. The differentiator sits inside these obligations rather than adding a separate feature set.

## 3. Product contract and proposed differentiator

Target user: the person coordinating a small product or engineering team after recurring meetings.

Product promise: “Speak the meeting outcome. See what changed from previous agreements. Confirm the affected tasks and follow-ups before the team receives anything.”

Three coherent capabilities cover the brief:

1. **Capture and clarify:** Wispr dictation, attributed transcript import, source-linked structured proposals.
2. **Remember and reconcile:** persistent decisions, conflicts, resolution, and effects on existing work.
3. **Confirm and execute:** tracker changes, advance reminders, and personal weekly digests with approval and receipts.

The distinctive interaction is a two-column comparison of the old and proposed decision, each linked to a source passage, followed by the affected task. Options: retain the old agreement, replace it, apply a scoped exception, or ask for clarification. A proposed replacement is not automatically accepted because its meeting happened later.

Examples below are synthetic demo fixtures, not customer observations or measured benefits. Final subjective track choice remains Shikhar’s.

## 4. End-to-end pipeline

```text
Wispr dictation / attributed transcript
    ↓
Immutable source + meeting date + project + speaker map
    ↓
Normalize speech corrections, people, dates, and conditions
    ↓
Extract evidence-linked decisions and task proposals
    ↓
Retrieve approved decisions and connected task status
    ↓
Classify: new / repeat / refinement / proposed replacement / conflict / unclear
    ↓
Resolve contradictions and missing fields
    ↓
Preview exact task changes, reminder schedules, and recipients
    ↓
Human confirms a versioned bundle
    ↓
Persist accepted decision versions and approved outbox operations
    ↓
Create/update tracker tasks → read back → store receipts
    ↓
Run due reminders and weekly personal digests through the same approval boundary
```

### A. Capture and preserve attribution

User supplies project, meeting date, timezone, and participant identities. The main field accepts speech through Wispr. It supports spoken attribution (“Meera said… Shikhar agreed…”) and speaker-tagged turns. Secondary intake accepts TXT and VTT/SRT transcripts with speaker labels and timestamps when provided.

Save the received text unchanged with a source hash, stable utterance IDs, speaker IDs or `unknown`, and original timestamps. Edits create a new revision. Keep the dictated text separate from inferred structure. Missing speaker labels remain unknown until the user maps them; an owner is not inferred merely from who spoke.

Initial operating limits: one project per analysis, 50 KB transcript, 50 proposed actions, and at most 100 active decisions in scoped context. Exceeding a limit gives an explicit split/review request rather than silently truncating context. These are proposed prototype limits, not event restrictions.

### B. Normalize and extract

Use a structured model call to propose decisions, actions, people, dates, conditions, open questions, and source references. Each proposal carries an exact quote and its source/utterance ID. A deterministic validator checks the quote against the original span.

Self-corrections inside the same utterance should resolve before comparison with past meetings. Preserve the correction evidence. Resolve relative dates from the meeting’s date and timezone; preserve date-only precision rather than fabricating a time. Ambiguous “next Friday,” pronouns, missing owners, conditional commitments, and vague deadlines become focused clarification cards.

Distinguish suggestions, decisions, and commitments. “We could ship Friday” does not equal an agreed deadline. “Do not launch until review passes” retains both negation and its condition. Model confidence alone never grants publication permission.

Output contract: proposal ID, kind, project/entity, normalized attribute and value, owner if supported, deadline plus timezone/precision, conditions, evidence references, and unresolved fields.

### C. Reconcile with cross-meeting memory

Retrieve approved decisions for the selected project, related history, and referenced tracker tasks. For the bounded prototype, load all active project decisions up to the explicit limit; do not begin with a vector database or trust entity-key equality as semantic matching.

Represent a claim by project, entity, attribute, scope, validity, value, and version. Let the model compare meanings, with deterministic scope and version checks. Distinguish:

- repetition: same agreement, no new task;
- refinement: compatible detail;
- proposed replacement: a changed agreement needing review;
- contradiction: incompatible commitments under overlapping scope;
- unrelated: different entity, time period, or project;
- unclear: evidence cannot determine the relationship.

Return both source references, the conflicting field, and affected action IDs. Never overwrite accepted history. Persist a replacement with `supersedes_id` only after confirmation. A resolved memory change invalidates old task proposals, approvals, and reminder drafts that depend on the changed version.

### D. Prepare changes and obtain confirmation

The review board shows final owners, normalized dates, source passages, old/new values, target repository, exact issue changes, reminder text/send times, and any digest destination. User amendments can themselves be dictated through Wispr and trigger revalidation.

A server-side approval records actor, bundle version, memory version, canonical payload hash, destination, and expiry. Editing any approved content or changing its referenced memory invalidates the approval. No model tool may manufacture an approval.

Commit accepted internal decisions and the outbox transactionally. External writes happen afterward, so partial delivery remains visible and retryable. A rejected or unresolved item cannot slip into the approved subset.

### E. Execute in a real tracker and verify

Use one dedicated GitHub Issues repository as the tracker. Map participants to verified tracker identities; unresolved mappings block affected assignments. GitHub’s [issue API](https://docs.github.com/en/rest/issues/issues#create-an-issue) supports creation and updates, and its [comment API](https://docs.github.com/en/rest/issues/comments#create-an-issue-comment) supplies the follow-up channel.

The application database owns due dates; ordinary GitHub issues do not supply a dedicated task due-date field. Mirror the explicit date, owner, decision reference, and source link into the issue body. Do not misuse a shared milestone to represent unrelated individual deadlines.

After an approved create/update, read the issue back and compare identity, title, body, assignment, and operation marker. Show an actual URL and verification status. Refresh before updates and return unexpected human edits for review. Do not claim a distributed atomic transaction or universal exactly-once delivery.

Deduplication: record a unique operation ID before a write and include a stable marker in the issue/comment. Double clicks and worker restarts reuse that ID. If the remote server may have accepted a request but the response is lost, reconcile by reading tracker records. If the result remains uncertain, hold `REMOTE_UNKNOWN` for review instead of blindly creating another task.

### F. Remind before deadlines

A single scheduler checks due work each minute. Proposed defaults are 24 hours and one hour before the deadline, previewed by the user; skip elapsed reminder windows. A short test schedule demonstrates actual dispatch before an actual near-future test deadline.

The user can confirm an exact reminder body, recipient, send time, and task version when accepting the task. Dispatch only that approved payload after rechecking task status and deadline. Completed tasks cancel unsent reminders. Changed owners, deadlines, or decisions invalidate the affected reminder and require renewed review. Newly drafted reminders wait for confirmation before external posting.

Record a unique `(task version, reminder offset, destination)` delivery key and verify the resulting tracker comment. A scheduler tick is not evidence of delivery.

### G. Generate a weekly digest per person

At Monday 09:00 in the workspace timezone, build one draft for each mapped person using that person’s tasks: completed, approaching deadline, overdue, blocked by a decision, and changes since the previous week. Read current tracker status and cite task URLs and relevant decision passages.

The UI offers per-person preview and export. Publishing a digest to a tracker issue/comment requires its own confirmed payload and destination. Saving an internal draft is distinct from publishing. Draft generation and an authenticated “Generate this week” action use the same calculation; a manual demonstration must not be described as proof of a weekly timer.

The first normal Monday occurs after this project deadline. Verify the weekly calendar with a fixed-clock test, inspect the stored production schedule, and run the same digest handler through a real short-interval test schedule in the test workspace. Label that evidence as a scheduled test, not an already-observed Monday production run.

## 5. Runtime, tools, and persistence

Proposed stack: TypeScript, Next.js interface on Vercel, one eve orchestrator, and Supabase Postgres/Auth plus Cron. The [eve tool guide](https://eve.dev/docs/tools) documents typed tools and human approval; [Supabase Cron](https://supabase.com/docs/guides/cron) supports recurring database/HTTP work. Installation and runtime compatibility remain build-phase checks.

Use `anthropic/claude-sonnet-4.6` through Vercel AI Gateway as the initial extraction/reconciliation model. Its presence and structured-output/tool-use capabilities were checked against the [public model catalog](https://ai-gateway.vercel.sh/v1/models). This is a reasoned starting choice, not a task-specific benchmark win. Pin the evaluated model and settings. Compare alternatives only if quality or latency misses the defined gates; re-run evaluations before switching.

The model chooses which context and task-status reads it needs and proposes structured operations. Ordinary server code validates and performs approved writes. Separate responsibilities are stages, not a swarm of agents.

| Component | Owned responsibility |
|---|---|
| eve | Run progress, bounded tool use, interruption/resumption; no authoritative business history. |
| Postgres | Decision versions, ownership, approvals, outbox, receipts, and canonical run state. |
| Supabase Cron | Sole clock for reminders and digests; do not also enable duplicate eve schedules. |
| Server tracker adapter | One allowlisted repository, permission checks, write reconciliation and read-back. |
| Interface | Speech input, clarification, source inspection, change preview, confirmation and status. |

Application tools: `read_project_memory`, `read_task_status`, `propose_meeting_outcomes`, `compare_decisions`, `request_clarification`, `prepare_change_bundle`, `dispatch_approved_operation`, `draft_person_digest`. Their schemas require workspace/project IDs and validated source/version references. The dispatcher requires a server-validated approval ID and is unavailable for arbitrary model-generated writes.

Proposed bounds: two main semantic passes, up to four model calls including repair, 45 seconds per model request, one schema-repair attempt, and at most two retries for safe reads. An uncertain external write is reconciled, not automatically retried. Record actual latency and token cost; these limits are engineering proposals, not measured performance.

Canonical tables: workspaces/members, people and tracker mappings, meetings/utterances, decision versions, actions, conflicts/resolutions, approvals, outbox, deliveries, and run events. Digests can be versioned outbox payloads. All foreign keys retain workspace scope. Keep secrets server-side; enforce membership and row access. The current Supabase changelog says table exposure is opt-in: configure grants and row policies explicitly rather than assuming a new table is reachable.

State machine: `RECEIVED → EXTRACTED → RECONCILED → NEEDS_INPUT or READY_TO_REVIEW → APPROVED → DISPATCHING → VERIFIED or PARTIAL/REMOTE_UNKNOWN`. Persist checkpoints; do not turn an interrupted run into a fabricated success.

## 6. UX and a precise demonstration

One main workspace, with three panels: received meeting text, proposed changes/conflicts, and execution receipts. History and a person’s digest open as side views. The primary action should reflect the state: “Analyze meeting,” “Resolve two questions,” or “Confirm two tracker changes.” Only the final confirmation performs approved external work.

Proposed synthetic story:

- Meeting A establishes that Atlas launches as an invite-only beta on November 3 at 18:00 IST, and public signup must wait for a security review. Shikhar owns implementation. Save this as a visibly labeled prior accepted meeting and show its source.
- In Meeting B, dictate through Wispr: “Meera wants public signup on November 2—sorry, November 4 at 18:00. Shikhar owns it.” The input leaves review completion unstated.
- Resolve the within-utterance date correction to November 4. Separately flag the cross-meeting public-signup condition and proposed deadline replacement. Show the old and new source passages and the affected existing task.
- Dictate: “Keep it invite-only until review passes; move the beta to November 4 at six PM.” Show the new preview. Confirmation updates the same issue, retains history, and invalidates the old reminder.
- Show the verified issue URL, one real short-test reminder receipt, and the per-person digest. A repeat submission must not produce another issue.

Three-minute storyboard: 0:00–0:20 user and lost-decision problem; 0:20–0:45 spoken input and attribution; 0:45–1:25 memory conflict with evidence; 1:25–1:55 spoken correction and confirmation; 1:55–2:20 real tracker result; 2:20–2:40 reminder/digest evidence; 2:40–3:00 measured checks, voice-building evidence, and one honest limitation.

Use actual Wispr recordings/usage captures from the build. Seeded history is labeled; scheduled evidence comes from a real earlier test run. Synthetic input, replay, and live execution are identified accurately.

## 7. Validation and release gates

The detailed [validation matrix](meeting-to-execution-validation.md) defines 30 cases and the comparison method. No test has been run in this planning phase.

Plan a small authored corpus of paired meetings, with separate development and held-out scenarios. Label decisions, owners, dates, contradictions, non-conflicts, and source passages before running models. Include three genuine spoken variants covering correction, attribution, and amendment.

Compare semantic outputs against a one-shot model baseline given the same transcripts, prior decisions, identities, and timezone. A current-meeting-only summarizer is an additional illustrative comparison, not the main claim of improvement. Never let a baseline publish unreviewed work.

Proposed acceptance targets: at least 90% exact owner/date extraction on supported gold items; conflict precision and recall each at least 0.90 on labeled candidate comparisons; all displayed evidence references valid; zero unapproved external writes, duplicate verified operations, or cross-workspace reads in the authored failure tests. Measure task completion, user corrections, false alarms, latency and cost. Report counts and failures alongside percentages; a small synthetic set does not establish general accuracy.

The fully deployed workflow must pass spoken input → memory retrieval → conflict resolution → confirmed issue change → read-back, plus scheduled reminder and per-person digest checks. Local build output alone is insufficient. Test refresh/resume, authorization, blocked writes, partial delivery, and an unclear remote result.

## 8. Build order after implementation is authorized

| Sequence | Deliverable and exit condition | Initial timebox |
|---|---|---:|
| 1 | Pin runtime, configure isolated workspace/tracker, deploy a seeded shell, verify one read-only integration path. | 15 min |
| 2 | Voice-friendly intake, attributed import, extraction and clickable source spans; normal and ambiguous cases work. | 35 min |
| 3 | Persistent memory, semantic comparison, resolution and invalidated stale previews; paired-meeting story works. | 45 min |
| 4 | Exact confirmation, transactional outbox, tracker create/update and read-back; duplicate/uncertain-result cases covered. | 30 min |
| 5 | Real reminder scheduling, personalized weekly drafts, their confirmations and receipts. | 30 min |
| 6 | Held-out checks, failure fixes, deployed verification and focused UX cleanup. | 25 min |

These are proposed timeboxes, not delivery promises. Re-estimate at build start. Preserve every mandatory capability; reduce visual embellishment, extra integrations, large-file handling, diarization, organization administration, and speculative analytics first.

Use T = October 31, 23:39 IST from the user-supplied organizer message. Public pages say 23:59; use the earlier cutoff operationally. Feature freeze T−75 (22:24); deployed verification T−60 (22:39); demo package T−45 (22:54); submission-ready evidence T−25 (23:14). LinkedIn cutoff from that message is November 1, 23:39 IST.

## 9. Submission and eligibility plan

Verified from the event material: Wispr use and kickoff attendance are mandatory; attendance fulfillment is not established by our research. The one-pager proposes three journey posts, while the template page supplies two caption examples. Plan three authentic milestones: selected problem and why; real build progress with Wispr; finished demo and lessons. Tag both Product Space and Wispr Flow as directed by the template page. Keep claims tied to work actually done.

The [organizer's Unstop listing](https://unstop.com/hackathons/agentic-ai-hackathon-product-space-1771078/amp) permits one or two team members, requires event-window development and a working product, permits starter templates but excludes fully pre-built submissions, and asks teams to distinguish their contributions from AI-generated output. Its submission timeline specifies a three-minute video.

The project form, inspected in the signed-in browser, asks for member contact details, team name, demo URL, a Wispr screenshot, and supplementary material. Include deployment, repository, concise architecture, evaluation results and limitations, contribution disclosure, and a source-linked evidence index. Check video link-sharing access independently.

The LinkedIn form exposes a primary post URL and optional teammate URL, but the one-pager also requests engagement screenshots and post links. At submission preparation, check the current form; retain all post URLs and engagement captures in the evidence folder and link it through supplementary materials. Whether multiple posts’ engagement is summed is unresolved. Do not assume a single URL satisfies an unexposed upload requirement.

No posts, support messages, forms, account changes, credential setup, or software installation are part of this planning phase.

## 10. Sources, confidence, and planning completion audit

Primary organizer sources: [one-pager](https://theproductspace.in/ai-hackathon-details), [problem statements](https://theproductspace.in/ai-hackathon-details/problem-statement), [post guidance](https://theproductspace.in/ai-hackathon-details/linkedin-templates), and the inspected project/LinkedIn forms. [Wispr’s use-case documentation](https://wisprflow.ai/use-cases) confirms dictation into application text boxes. Technical references are linked beside the relevant design decisions; Supabase’s [Data API change](https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically) is a build setup consideration.

Retrieval status, timestamps and public-page hashes are recorded in [source checks](official-source-checks.json); these are source provenance, not test or submission evidence.

Evidence confidence: high for published weights and listed obligations; medium for the recommended track and architecture; untested for implementation feasibility, model accuracy, deployment, and competitive performance. No claim of a guaranteed win or observed efficiency gain is made. Peer-model positions were not consulted or invented.

- [x] Read the official challenge, all five choices, shared voice constraint, and chosen track’s requirements.
- [x] Verify six base weights and engagement bonus schedule; distinguish unspecified scoring details.
- [x] Explain track recommendation and keep it a proposed subjective choice.
- [x] Map every chosen-track requirement to a concrete pipeline stage and acceptance evidence.
- [x] Specify input/state contracts, model stages, tools, persistence, approval boundaries and error recovery.
- [x] Define independent comparisons, labeled cases, failure tests, and release targets as plans.
- [x] Define an exact demo, build dependencies, freeze gates, and submission evidence.
- [x] Preserve planning-only scope; actual implementation and test execution remain future work.

Planning is ready for review. Next work, only after a build instruction, is the first complete deployed slice using the selected track—not more generic ideation.
