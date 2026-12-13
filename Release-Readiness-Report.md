# License Planner — Release Readiness Report

Team 2 · Beta 7–11 December 2026 · Written 13 December 2026

**In short**
- **Conditional Go** for invitation-only testing after the affected missions pass on a phone. **No-Go** for public release. The post-beta fixes need human verification, sustained use fell short, and two reassessment reports remain unexplained.
- Six testers completed 21.5 of 24 weighted mission points (89.6%). Five of six created and reopened a plan unaided, everyone completed the two adaptation missions, and nobody gave up. Mean SUS was **71.8** (n=7), up from 68.3 in alpha and above the 70 target; median usefulness was 4 of 5.
- No crash or ANR reports were submitted. Reporting coverage is incomplete. Only 2 of 6 testers used the app on 3 or more days, short of the "half" target. Per-operation response times could not be exported (§2.3).

**Evaluated build.** LiveEvaluator APK `LicensePlanner-beta-0f88d37.apk`, built from `main` at [`0f88d37523d5956323ee709f56305c52463a79ed`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/0f88d37) (PR #30), release-signed and distributed through an invitation-only Google Drive link. Live server `https://team2.swpp-2026-b.snu.ac.kr/api/v1`.

**Post-beta app revision.** [`04bf7df163acc175f7ef87050ec311104123b97d`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/04bf7df) (11 December). It adds PR #31 and #32, which fix beta findings (§4). These fixes were checked with unit and emulator tests, not by testers.

**Plan.** [Beta Testing Plan](Beta-Testing-Plan) v2.0. Earlier evidence: [Testing Documentation](Testing-Documentation).

## Contents

1. [Executive summary and release decision](#1-executive-summary-and-release-decision)
2. [Quantitative telemetry analysis](#2-quantitative-telemetry-analysis)
3. [AI quality evaluation](#3-ai-quality-evaluation)
4. [Defects, regression evidence and test readiness](#4-defects-regression-evidence-and-test-readiness)
5. [Final readiness assessment and action plan](#5-final-readiness-assessment-and-action-plan)

## 1. Executive summary and release decision

| Item | Value |
| --- | --- |
| Beta period | Mon 7 – Fri 11 December 2026: five days of free use with goal-only missions |
| Testers | 7 in total: 3 assigned classmates (the alpha testers, Testers 1–3) and 4 testers from outside the class (Testers 4–7), above the plan's minimum of 3. Testers 1–6 kept task sheets; Tester 7 used the app and submitted only the exit survey. Reported as Tester 1–7 under the plan's privacy rule. |
| Devices | Testers' own Samsung Galaxy phones (Android 13–17 where reported); all six task-sheet participants opted in to usage diagnostics |
| Data | Shared task sheet (missions and daily log), exit survey (SUS), Firebase Analytics event report for 7–11 December, Crashlytics |

### Results against the beta objectives

| Objective (plan §1) | Criterion | Result | Verdict |
| --- | --- | --- | --- |
| Create and find a plan unaided | ≥ 80% of testers do S1 and S5 unaided | 5 of 6 (83%); one needed searching on S1 | Met |
| Adapt a plan safely | ≥ 80% of those attempting S3 and S6 succeed on their own or after searching; 0 lost plans | S3 6 of 6, S6 6 of 6 (4 unaided both); 0 gave up; no lost plan or changed record reported | Completion met. Restart persistence unverified. See §3.2 |
| Keep using the plan | ≥ half active on 3 of 5 days | 2 of 6 by the daily log | **Below target by self-report**. Installation-level data unavailable |
| Stable and responsive | 0 fatal crashes; ANR < 1%; p95 within 30 s / 15 s / 30 s | No crash or ANR reports submitted. Beta p95 unavailable (§2.3) | No reported fatal crashes. ANR and latency thresholds unverified |
| Usable and useful | Mean SUS ≥ 70; median usefulness ≥ 4 | SUS 71.8; usefulness median 4 (one 2, one 3, four 4s, one 5; n=7) | Met |

Weighted mission score (unaided = 1, after searching = 0.5, gave up = 0): S1 and S5 11.5 of 12 (95.8%), S3 and S6 10 of 12 (83.3%), total 21.5 of 24 (89.6%).

**Exit survey (open answers).** Testers found these most helpful: a concrete plan built from the diagnosis (3 of 6 answers), the daily "did you finish?" check-in (2), automatic carry-over of unfinished study, and phone calendar sync. Requests for the next version: ignore public holidays (fixed in #32), undo a record and change plans more freely (D12), more exams and question variety, breaks between sessions, and more consistent screens. One tester said a reassessment changed the plan too much, which matches D2. One tester noted that study speed differs between people, so the same plan may be too loose for some and too tight for others.

### Decision: Conditional Go

**Conditional Go** for continued invitation-only distribution once the affected missions pass on a phone, as required by the beta plan. All six task sheets record completion of the required missions. No lost plan or crash was reported. The limited reporting coverage and unresolved S6 findings rule out stronger conclusions.

**No-Go** for a public ONE Store release until these conditions are met:

1. The beta fixes in PR #31 and #32 pass a human re-run of S1–S7 on a real phone. So far they were checked only by unit and emulator tests.
2. Sustained use is shown over a longer period. Only 2 of 6 testers met the 3-day target.
3. We explain the two S6 reports in which the reassessment showed no change or did not apply (§3.2).

4. Resolve the unexpected S4 acceptance (D1) and collect per-operation latency, failure and ANR data with known denominators. Confirm performance against the targets in §2.3.

## 2. Quantitative telemetry analysis

### 2.1 Sources and definitions

| Source | What it gives | Limits |
| --- | --- | --- |
| Firebase Analytics event report, 7–11 December (LiveEvaluator build, opt-in) | Event and user counts per event name | The report shows no per-task, per-operation or `elapsed_ms` breakdown. BigQuery export permission was missing, so the planned SQL report ([`evaluator-telemetry-report.sql`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/evaluator-telemetry-report.sql)) did not run. QA traffic is not filtered. |
| Crashlytics | Crash and ANR reports | Collection is consent-based. A report waits on the phone until the tester sends it, so coverage depends on testers reopening the app. |
| Task sheet | Mission outcomes and minutes, daily log | Self-reported. Four testers did not fill every day. |
| Exit survey | SUS, usefulness, open answers | 7 responses; one tester (Tester 7) had no task sheet |

### 2.2 Usage

| Event | Events | Installations |
| --- | --- | --- |
| `lp_task_start` (a feature flow started) | 156 | 7 |
| `lp_task_result` (a flow ended: success, failure, cancel or expected rejection) | 139 | 7 |
| `lp_request_result` (an API call finished) | 103 | 7 |
| `lp_adjustment_stage` (a stage of a move or re-plan) | 83 | 7 |

The event totals do not separate features or outcomes. The 17-event difference between starts and results cannot be classified as failures. The table below counts distinct testers reporting an attempt, so repeated uses are not counted. Per-feature event counts remain unavailable.

| Feature (mission) | Testers who used it | Completed |
| --- | --- | --- |
| Diagnose and generate a plan (S1) | 6 | 6 |
| Reopen the saved plan (S5) | 6 | 6 |
| Move missed study (S3) | 6 | 6 |
| Re-diagnose and apply (S6) | 6 | 6 |
| Phone calendar conflicts and export (S2, optional) | 5 | 5 |
| Too little time (S4, optional) | 3 | 2; one tester got a plan where a rejection was expected (D1) |
| Other certification (S7, optional) | 3 | 3 |

**Active days** (daily log): Testers 2 and 3 used the app on 3 days, Testers 1 and 4 on 2, and Testers 5 and 6 on 1. Most testers began mid-week (start dates 7–11 December), which caps the possible days. The per-installation `lp_active_day` count was not exportable.

**App-specific metric:** the weighted mission score, 89.6% (§1). All 24 required mission runs took no longer than the expected minutes.

### 2.3 Reliability and performance

| Metric | Target | Result |
| --- | --- | --- |
| Crash reports | Review each | 0 received (three testers chose to send pending reports) |
| ANR rate | < 1% | 0 reports submitted. Rate unavailable because reporting was incomplete |
| Request failures by operation | Report | Not available from the event report |
| Response time | Course: < 500 ms. Plan: p95 30 s generation, 15 s adjustment, 30 s reassessment preview | **No beta timing distribution available.** See the controlled run below. |

The response times we do have come from a controlled run on the test server on 10 December. It used the real model, one run per certification ([record](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/testing/swpp-a-real-model-20261210.json)):

| Operation | Median and range (n=3 each) | Course 500 ms target |
| --- | --- | --- |
| Plan generation (model call) | 2,940 ms (2,830–3,550) | Not met |
| Reassessment preview (model call) | 3,660 ms (3,460–7,190) | Not met |
| Confirming a reassessment (save) | 40 ms (30–40) | Met |
| Remaining-study preview | 30 ms (10–30) | Met |

The test server recorded time for remaining-study preview only. All three generation and reassessment-preview samples exceeded 500 ms. Each fell within the corresponding plan limit, but three samples cannot establish beta p95. No tester reported a timeout or connection reset after the [client recovery changes](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/28). The beta failure share is unknown.

## 3. AI quality evaluation

The model (`openai/gpt-6-luna` through OpenRouter) does two jobs. It proposes how many minutes to study per day, and it proposes the new topic split after a reassessment. Code splits the minutes by diagnostic score, validates every plan, and saves only a previewed, signed result.

### 3.1 Controlled evaluation (frozen cases, criteria set before each run)

| Evaluation | Criterion | Result | Verdict |
| --- | --- | --- | --- |
| Plan generation, 46 frozen cases (Iteration 4, P10) | T1–T8, e.g. weakest topic gets most time ≥ 80%, 0 hard-constraint violations, p95 ≤ 90 s | 8 of 8 thresholds; weakest topic first 100% (was 48.4% when the model split topics); p95 8.22 s | Pass |
| Plan quality, 42 generated plans (P9 v2, 5-minute grid) | 0 conflicts, 0 weak-order violations | 0 and 0; 27 of 42 pass every quality metric | Pass on safety; quality partial |
| Live reassessment, 10 runs on 5 cases (5 December) | ≥ 9 of 10 valid previews; protected rows and windows intact | 9 of 10 replanned; 1 upstream model error left the plan unchanged; 0 correctness violations | Pass |
| Real model, 3 certifications (10 December, test server) | Preview is read-only; saved plan equals preview | Passed for all three certifications across generation, preview, confirmation and remaining-study placement | Pass |

Details: [Testing Documentation §3](Testing-Documentation#3-ai-module-testing), [P9 v2 results](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/iter5-plan-quality/P9_V2_RESULTS.md), [replanning results](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/replanning-evaluation/RESULTS.md).

**What the replay establishes.** The [offline replay](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/replanning-evaluation/RESULTS.md) ran six scenarios across 46 fixtures (276 records, including exclusions and refusals). After the placement change, successful missed-work replans rose from 1 to 16. The live sample used five cases with poor and strong scores. This differs from the planned five repeats of two opposite mixed-score profiles, so the 9/10 outcome supports the numerical target only for the tested cases.

For A06, weaker topics gained time from 42.9% to 57.1% of 420 minutes. With uniformly strong scores, E01 fell from 420 minutes to 45. This is permitted by the planner and could feel excessive to a learner. The beta records cannot establish whether it caused D2. B01 returned an upstream error and preserved the previous plan.

### 3.2 Beta-use evidence

- **Generation (S1).** No tester reported a wrong time allocation. One tester checked and confirmed that topics they got wrong received more time.
- **Reassessment (S6).** All six completed the mission, four unaided. Two testers report a problem. One saw no change in the plan after applying. The other first got the "could not apply the self-assessment" result and then found the changes extreme. The task sheet cannot tell whether the model failed, as in the 1-in-10 upstream error above, or whether the new scores really did not change the split. This is open item D2.
- **Explanation.** Testers asked why time was split as it was in alpha (A8) and again in beta. PR #31 adds a per-topic allocation explanation computed by code, with no extra model call.

**AI readiness.** Resume invitation-only use after the device checks. Code guards every model output, and a model failure leaves the saved plan unchanged. For a public release, D2 must be explained first (§5).

## 4. Defects, regression evidence and test readiness

### 4.1 Beta defects

No P0 (data loss, privacy) or P1 (crash, ANR, blocked core task) defect was confirmed in the reported observations. Every defect below is P2: a confusing or missing behavior.

| ID | Defect (testers) | Status |
| --- | --- | --- |
| D1 | S4 made a plan although the time was far too short (T6) | **Open**: reproduce with the tester's inputs |
| D2 | Reassessment showed no change, or failed to apply (T4, T5) | **Open**: see §3.2 |
| D3 | Public holidays from the phone calendar shown as conflicts (T3, T6) | Fixed in #32 for recognized all-day holiday feeds. Other all-day commitments remain busy |
| D4 | A recorded session could not move to another date, with no warning (T5) | Changed in #31. A reported session from a past date can move only within that date. Today's sessions can move earlier today. Moving a recorded session to a future date requires consent to reset its report to 미확인. Only a successful date change clears that report. Cancellation and same-day edits preserve it. |
| D5 | Study-time setup starts on Monday, the calendar on Sunday (T4) | Fixed in #32 (Sunday first everywhere) |
| D6 | Session titles cut off in the calendar (T1, T3) | Improved in #31 and #32 |
| D7 | Move mode needed a second long press; how to move was unclear (T4, T5) | Fixed in #31 (drag directly in move mode) |
| D8 | Self-assessment hard to find (T4, T5) | Fixed in #31 (offered from re-plan) and #32 (button in today's schedule) |
| D9 | Diagnostic question count changed from 6 to 12 mid-test (T2) | Fixed in #31 (required and adaptive questions shown separately) |
| D10 | "+" menu buttons not understood; week view opened at midnight (T5) | Fixed in #31 (labelled menu; scrolls to sessions) |
| D11 | Auto-move sometimes proposed a time earlier than now (T3) | **Open**: re-check after #31's same-day move rule |
| D12 | A check-in could not be undone (T3) | **Open** |
| D13 | Relaunch asked again about sessions already recorded; today's popup shown with no sessions (T1) | **Open** (#32 changed the popup layout only) |
| D14 | A conflict could not be resolved when no free time was left (T1) | Partly addressed in #32 (confirmation for moves outside preferred hours); verify |
| D15 | Text too small for older users (T6) | **Open** |

Statuses refer to [PR #31](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/31) and [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/32). “Fixed” means implemented. Human retesting is pending. D1 and D2 block public release. D11–D15 remain follow-up work.

### 4.2 Regression evidence

| Earlier finding | Beta result |
| --- | --- |
| A1: S3 instructions did not match the app | Missions named no buttons; S3 6 of 6 completed (alpha 2 of 3) |
| A2: a rescheduled session could be rescheduled again | No duplicate continuation reported |
| A3: S4 recovery unclear | 2 of 3 attempts succeeded; the third is D1, not the recovery path |
| A4: blocked move | D14 remains partly addressed. Verify recovery when no free slot exists |
| A6–A8: touch targets, weekly settings and explanations | Layout and allocation explanations changed. Beta feedback does not establish closure |
| A9: schedule flexibility | Only two of six logged at least three active days. The reason is unknown |
| A5: intermittent connection reset | No report in beta; fixed in #24/#28 before the beta |
| UAT 2: "unknown error" and moves that never finished (HTTP 307) | No report in beta; HTTPS since 30 November |

### 4.3 Test readiness

- **Automated tests** at the post-beta app commit `04bf7df` (PR #32, local runs): Android JVM 1,327 (Demo) and 1,318 (Live), 0 failures. Calendar Provider device tests: 4 of 4. Emulator UI scenarios for the changed screens: 15 of 15.
- **Backend.** [CI run 48985039786](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/48985039786) passed 710 backend tests and four evidence-validator tests. Combined backend coverage was 88% ([breakdown](Testing-Documentation#22-results)).
- **Pending checks.** Re-run the missions on a phone and verify deployment of the backend explanation module from PR #31. The app falls back to the old summary until then.

## 5. Final readiness assessment and action plan

| Area | Readiness | Main risk |
| --- | --- | --- |
| Core functionality | Ready | D1 (a plan made when it should be refused) |
| Usability | Mostly ready | Discoverability; 2 of 6 needed searching on S3 or S6; small text (D15) |
| Stability | Ready for small groups | Incomplete incident reporting prevents an ANR rate estimate |
| AI quality | Ready with guards | D2; 1 in 10 live reassessments hit an upstream error |
| Performance | Partly verified | Model calls take 3–7 s; beta percentiles unavailable |
| Privacy and security | Ready | Opt-in telemetry with no plan contents; raw data scheduled for deletion by 10 January 2027 |
| Deployment | Public rollout on hold | Verify the live server revision and allocation explanation before rollout |

If development continued after the course, we would do the following, in order:

| Priority | Action | Why first | Done when |
| --- | --- | --- | --- |
| 1 | Verify #31 deployment, then re-run S1–S7 with two testers on the final build | The fixes have no human evidence yet | All required missions completed; server commit recorded |
| 2 | Reproduce D1 and D2; log the reassessment outcome (applied, unchanged, model error) as telemetry | They touch the product's core promise: a plan you can trust | Cause found for both; outcome visible per attempt |
| 3 | Fix BigQuery access; report p50, p95 and failure share per operation | Beta latency data could not be extracted | Report task counts and outcomes, request percentiles, timeouts and failures by operation, plus ANR coverage and denominator |
| 4 | A 4-week beta with study reminders (added in #31) | Sustained use was not shown | ≥ 50% active on 3 days a week |
| 5 | Show a code-made draft plan in under 500 ms, then refine it with the model | Model calls take 3–7 s | p95 first response < 500 ms |
| 6 | Close D11–D15: undo a check-in, larger text option | Smaller usability gaps | Fixed and confirmed by one tester each |
