# License Planner — Release Readiness Report

Team 2 · Beta 7–11 December 2026 · Written 13 December 2026

**Release decision — Conditional Go.** License Planner is ready for continued controlled distribution. All six testers who kept task sheets completed every required workflow, earning **89.6%** of the available points after accounting for whether they had to search for features. Mean usability rose from 68.3 in alpha to **71.8** in beta (seven SUS responses), above the target of 70.

Post-beta changes address reported problems with calendar conflicts, moving sessions and finding reassessment. The automated regression suites passed (§4). Server-side response times from the production access log stay within the plan limits (plan generation p95 3.6 s, AI-backed adjustments p95 14.3 s), with no server errors. Before broader distribution, we recommend investigating the two reassessment reports, measuring latency on the device and checking whether learners continue using their plans over several weeks.

**Evaluated build.** LiveEvaluator APK `LicensePlanner-beta-0f88d37.apk`, built from `main` at [`0f88d37523d5956323ee709f56305c52463a79ed`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/0f88d37) (PR #30), release-signed and distributed through an invitation-only Google Drive link (version 0.1.0, version code 5). Live server `https://team2.swpp-2026-b.snu.ac.kr/api/v1`, updated to the same commit on 7 December at 08:47 KST, before testers started.

**Final build (submitted as `team2-final.apk`).** `main` at [`e653c7dfd63367d5f98fe342aa5aeeaf3480d5df`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/e653c7d) (13 December). It adds PR #31, #32 and #33, which fix beta findings (§4). These fixes were checked with unit and emulator tests and by the team on a physical device with the final APK, not by testers. Signed live release APK built by GitHub Actions ([run 49112514852](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/49112514852)), version 0.1.0, version code 66. The live server runs `04bf7df` (since 12 December 00:07 KST, service active, `/health` ok); the later commits change only the Android app and documentation, so the deployed backend matches the final commit. Both APKs are signed with the team key (certificate SHA-256 `a4e7bf2b5a84a47cc0c41b304019a2fcfa28c9968a649a4ffad5597156838669`).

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
| Testers | 7 in total: 3 assigned classmates (the alpha testers, Testers 1–3) and 4 testers from outside the class (Testers 4–7), above the plan's minimum of 3. Testers 1–6 kept task sheets; Tester 7 used the app and submitted only the exit survey. Reported as Tester 1–7 under the plan's privacy rule. Tester 6 joined only on 11 December and did all missions in one sitting; as the plan requires, Tester 6 is reported separately (§2.2) and not counted toward the minimum of three external testers, which Testers 4, 5 and 7 still meet. All testers used the beta build `0f88d37`; no fixed build was distributed during the beta. |
| Devices | Testers' own Samsung Galaxy phones (Android 13–17 where reported); all six task-sheet participants opted in to usage diagnostics |
| Data | Shared task sheet (missions and daily log), exit survey (SUS), Firebase Analytics event report for 7–11 December, Crashlytics, production nginx access log for 7–11 December |

### Results against the beta objectives

| Objective (plan §1) | Criterion | Result | Verdict |
| --- | --- | --- | --- |
| Create and find a plan unaided | ≥ 80% of testers do S1 and S5 unaided | 5 of 6 (83%); one needed searching on S1 | Met |
| Adapt a plan safely | ≥ 80% of those attempting S3 and S6 succeed on their own or after searching; 0 lost plans | S3 6 of 6, S6 6 of 6 (4 unaided both); 0 gave up; no lost plan or changed record reported | Completion met. Restart persistence unverified. See §3.2 |
| Keep using the plan | ≥ half active on 3 of 5 days | 2 of 6 | **Below target** |
| Stable and responsive | 0 fatal crashes; ANR < 1%; p95 within 30 s / 15 s / 30 s | No crash reports. ANR rate 0% (0 ANRs over 12 tester-days, §2.3). Server-side p95 (access log): generation 3.6 s; AI-backed adjustments 14.3 s; 0 server errors in 163 app requests (§2.3) | No reported fatal crashes. ANR 0%, uncertain with a small denominator. Server-side latency met (adjustments close to the limit); on-device latency unverified |
| Usable and useful | Mean SUS ≥ 70; median usefulness ≥ 4 | SUS 71.8; usefulness median 4 (one 2, one 3, four 4s, one 5; n=7) | Met |

Weighted mission score (unaided = 1, after searching = 0.5, gave up = 0): S1 and S5 11.5 of 12 (95.8%), S3 and S6 10 of 12 (83.3%), total 21.5 of 24 (89.6%).

**Exit survey (open answers).** Testers found these most helpful: a concrete plan built from the diagnosis (3 of 6 answers), the daily "did you finish?" check-in (2), automatic carry-over of unfinished study, and phone calendar sync. Requests for the next version: ignore public holidays (fixed in #32), undo a record and change plans more freely (D12), more exams and question variety, breaks between sessions, and more consistent screens. One tester said a reassessment changed the plan too much, which matches D2. One tester noted that study speed differs between people, so the same plan may be too loose for some and too tight for others.

### Decision: Conditional Go

We recommend keeping distribution invitation-only. Five of six testers created and reopened a plan unaided. All six completed both adaptation missions, and nobody reported losing a plan. The team received no crash reports, and the ANR rate was 0% over 12 tester-days, although a denominator this small makes that figure uncertain.

The strongest evidence concerns completing tasks during a short trial. Only two of six testers logged three active days, below the target of three. One tester generated a plan despite very limited study time (D1), and two reported unexpected reassessment results (D2). The server refused 14 of 70 adjustment requests (20%) without changing the plan, which users see as "could not apply". Latency was measured on the server only, and AI-backed adjustments came close to their 15-second limit. These findings guide the proposed follow-up in §5.

## 2. Quantitative telemetry analysis

### 2.1 Sources and definitions

| Source | What it gives | Limits |
| --- | --- | --- |
| Firebase Analytics event report, 7–11 December (LiveEvaluator build, opt-in) | Event and user counts per event name | The report shows no per-task, per-operation or `elapsed_ms` breakdown. BigQuery export permission was missing, so the planned SQL report ([`evaluator-telemetry-report.sql`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/evaluator-telemetry-report.sql)) did not run. QA traffic is not filtered. |
| Crashlytics | Crash and ANR reports | Collection is consent-based. A report waits on the phone until the tester sends it, so coverage depends on testers reopening the app. |
| Production nginx access log, 7–11 December | Server time (`$request_time`), method, path and status of every API request | Requests from the Android client only; health checks and other clients excluded. Server time only (no phone network). One endpoint serves every adjustment mode and the log has no request body, so modes cannot be separated. All traffic comes through the school gateway, so tester and team requests cannot be separated. Aggregated on the server; no addresses or tokens were copied. |
| Task sheet | Mission outcomes and minutes, daily log | Self-reported. Four testers did not fill every day. |
| Exit survey | SUS, usefulness, open answers | 7 responses; one tester (Tester 7) had no task sheet |

### 2.2 Usage

| Event | Events | Installations |
| --- | --- | --- |
| `lp_task_start` (a feature flow started) | 156 | 7 |
| `lp_task_result` (a flow ended: success, failure, cancel or expected rejection) | 139 | 7 |
| `lp_request_result` (an API call finished) | 103 | 7 |
| `lp_adjustment_stage` (a stage of a move or re-plan) | 83 | 7 |

The event totals do not separate features or outcomes, because the task and result parameters were not registered in Analytics. The 17-event difference between starts and results cannot be classified as failures.

**Usage counts per feature** (7–11 December). Check-ins, phone calendar import and export, and reminders are not included. Counts include team devices.

| Feature | Uses | Outcome |
| --- | --- | --- |
| Start a diagnostic (load questions) | 21 | 21 succeeded |
| Generate a plan | 20 | 19 created; 1 refused (422, the S4 too-little-time case) |
| Open saved plans (plan list) | 29 | 29 succeeded |
| Start a self-reassessment (load reassessment questions) | 19 | 19 succeeded |
| Adjust a plan (move, auto move, re-plan, reassessment preview and apply) | 70 | 55 succeeded; 14 refused (422); 1 stale save rejected (409) |
| — of which involved the model (≥ 1 s) | 10 | 10 succeeded |
| Delete a plan | 4 | 4 succeeded |

Adjustment modes are counted together, and a reassessment counts twice (preview and apply). No use failed with a server error or timed out (§2.3).

The table below counts distinct testers reporting an attempt, so repeated uses are not counted.

| Feature (mission) | Testers who used it | Completed |
| --- | --- | --- |
| Diagnose and generate a plan (S1) | 6 | 6 |
| Reopen the saved plan (S5) | 6 | 6 |
| Move missed study (S3) | 6 | 6 |
| Re-diagnose and apply (S6) | 6 | 6 |
| Phone calendar conflicts and export (S2, optional) | 5 | 5 |
| Too little time (S4, optional) | 3 | 2; one tester got a plan where a rejection was expected (D1) |
| Other certification (S7, optional) | 3 | 3 |

Tester 6, who joined on 11 December only, completed S1 and S5 (S1 after searching) and S3 and S6 (both after searching) in that one sitting; excluding Tester 6, S1 and S5 were done unaided by 5 of 5 and S3 and S6 completed by 5 of 5.

**Active days:** Testers 2 and 3 used the app on 3 days, Testers 1 and 4 on 2, and Testers 5 and 6 on 1, 12 tester-days in total (1, 0, 3, 4 and 4 testers on 7–11 December). Most testers began mid-week (start dates 7–11 December), which caps the possible days.

**App-specific metric:** the weighted mission score, 89.6% (§1). All 24 required mission runs took no longer than the expected minutes.

### 2.3 Reliability and performance

| Metric | Target | Result |
| --- | --- | --- |
| Crash reports | Review each | 0 received (three testers chose to send pending reports) |
| ANR rate | < 1% | **0%**: 0 ANRs over 12 user-days. Following the Android vitals definition, the denominator is daily active users per device (12 tester-days, §2.2). With so small a denominator a single ANR would have meant 8%, so the result is uncertain. |
| Request failures by operation | Report | 0 server errors (HTTP 5xx) and 0 timeouts in 163 app requests (longest request 14.7 s). 15 adjustment refusals (14 × 422, 1 × 409) and 1 generation refusal (422); the plan was left unchanged each time |
| Response time | Course: < 500 ms. Plan: p95 30 s generation, 15 s adjustment, 30 s reassessment preview | Server-side p95 below; within the plan limits, not within 500 ms for model calls |

Server-side request times from the production access log, app requests only, 7–11 December:

| Request | n | 2xx | 4xx | 5xx | p50 | p90 | p95 | max |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `POST /study-plans` (generate, model call) | 20 | 19 | 1 | 0 | 3.05 s | 3.58 s | 3.64 s | 4.47 s |
| `POST /schedules/adjust` (all modes) | 70 | 55 | 15 | 0 | 17 ms | 5.83 s | 7.82 s | 14.69 s |
| Successful adjustments of ≥ 1 s (model involved) | 10 | 10 | – | – | 6.73 s | – | 14.27 s | 14.69 s |
| Reads (saved plans, diagnostic and reassessment questions) | 69 | 69 | 0 | 0 | < 10 ms | ≤ 20 ms | ≤ 20 ms | 20 ms |

- **Adjustments.** Deterministic moves finish in milliseconds (45 of 55 successful adjustments took under 0.5 s). Requests of a second or more involve the model (re-plan or reassessment preview). Their p95 of 14.3 s meets the 30-second reassessment-preview limit and, only just, the 15-second adjustment limit. With ten such requests, p95 is close to the maximum.
- **Refusals.** 14 of 70 adjustment requests (20%) ended in HTTP 422, the server's refusal for a change it cannot satisfy. The log does not record the reason; in the offline replay almost all such refusals were `NOT_ENOUGH_TIME`. The plan stayed unchanged, as designed, but the user sees "could not apply". This may explain part of D2. One 409 was a stale save rejected by design. The single generation 422 matches the S4 mission.
- **Course target.** Reads and saves stay under 500 ms. Model calls do not; priority 5 in §5 addresses this.
- **Limits.** Server time excludes the phone network and app processing, so users waited longer than these values.

A controlled run on the test server on 10 December, with the real model and one run per certification ([record](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/testing/swpp-a-real-model-20261210.json)), gives consistent figures: generation 2,830–3,550 ms, reassessment preview 3,460–7,190 ms, confirming a reassessment 30–40 ms. No tester reported a timeout or connection reset after the [client recovery changes](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/28).

## 3. AI quality evaluation

The model (`openai/gpt-6-luna` through OpenRouter) does two jobs. It proposes how many minutes to study per day, and it proposes the new topic split after a reassessment. Code splits the minutes by diagnostic score, validates every plan, and saves only a previewed, signed result.

### 3.1 Controlled evaluation (frozen cases, criteria set before each run)

| Evaluation | Revision and model | Criterion | Result | Verdict |
| --- | --- | --- | --- | --- |
| Plan generation, 46 frozen cases (Iteration 4, P10) | `54db19b` (tag `iter4-uat-20261115`) | T1–T8, e.g. weakest topic gets most time ≥ 80%, 0 hard-constraint violations, p95 ≤ 90 s | 8 of 8 thresholds; weakest topic first 100% (was 48.4% when the model split topics); p95 8.22 s | Pass |
| Plan quality, 42 generated plans (P9 v2, 5-minute grid) | Deterministic placement, no model call | 0 conflicts, 0 weak-order violations | 0 and 0; 27 of 42 pass every quality metric | Pass on safety; quality partial |
| Live reassessment, 10 runs on 5 cases (5 December) | `db93ada`, `openai/gpt-6-luna` | ≥ 9 of 10 valid previews; protected rows and windows intact | 9 of 10 replanned; 1 upstream model error left the plan unchanged; 0 correctness violations | Pass |
| Real model, 3 certifications (10 December, test server) | `1605e24` with the #31 date-cutoff changes, `openai/gpt-6-luna` | Preview is read-only; saved plan equals preview | Passed for all three certifications across generation, preview, confirmation and remaining-study placement | Pass |

Details: [Testing Documentation §3](Testing-Documentation#3-ai-module-testing), [P9 v2 results](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/iter5-plan-quality/P9_V2_RESULTS.md), [replanning results](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/replanning-evaluation/RESULTS.md).

**What the replay establishes.** The [offline replay](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/replanning-evaluation/RESULTS.md) ran six scenarios across 46 fixtures (276 records, including exclusions and refusals). After the placement change, successful missed-work replans rose from 1 to 16. The live sample used five cases with poor and strong scores. This differs from the planned five repeats of two opposite mixed-score profiles, so the 9/10 outcome supports the numerical target only for the tested cases.

For A06, weaker topics gained time from 42.9% to 57.1% of 420 minutes. With uniformly strong scores, E01 fell from 420 minutes to 45. This is permitted by the planner and could feel excessive to a learner. The beta records cannot establish whether it caused D2. B01 returned an upstream error and preserved the previous plan.

### 3.2 Beta-use evidence

- **Generation (S1).** No tester reported a wrong time allocation. One tester checked and confirmed that topics they got wrong received more time.
- **Reassessment (S6).** All six completed the mission, four unaided. Two testers report a problem. One saw no change in the plan after applying. The other first got the "could not apply the self-assessment" result and then found the changes extreme. The task sheet cannot tell whether the model failed, as in the 1-in-10 upstream error above, whether the server refused the change for lack of free time (14 of 70 adjustment requests in the access log were refused with HTTP 422, with no server error), or whether the new scores really did not change the split. This is open item D2.
- **Explanation.** Testers asked why time was split as it was in alpha (A8) and again in beta. PR #31 adds a per-topic allocation explanation computed by code, with no extra model call.

**AI readiness.** The results support controlled use. The validator protected the saved plan during the observed upstream failure. Before expanding distribution, investigate why two testers saw unexpected outcomes (D2).

## 4. Defects, regression evidence and test readiness

### 4.1 Beta defects

Severity follows the plan's triage levels: P0 data loss or privacy exposure, P1 crash, ANR or blocked core task, P2 any other defect. No P0 or P1 defect was confirmed in the reported observations, so **there is no release blocker**. Every defect below is P2: a confusing or missing behavior. Status uses fixed, unresolved or deferred; "partly fixed" names the part that remains.

| ID | Defect (testers) | Sev. | Status | Fix or next step |
| --- | --- | --- | --- | --- |
| D1 | S4 made a plan although the time was far too short (T6) | P2 | **Unresolved** | Reproduce with the tester's inputs |
| D2 | Reassessment showed no change, or failed to apply (T4, T5) | P2 | **Unresolved** | See §3.2 |
| D3 | Public holidays from the phone calendar shown as conflicts (T3, T6) | P2 | Fixed | Fixed in #32 for recognized all-day holiday feeds. Other all-day commitments remain busy |
| D4 | A recorded session could not move to another date, with no warning (T5) | P2 | Fixed | Changed in #31. A reported session from a past date can move only within that date. Today's sessions can move earlier today. Moving a recorded session to a future date requires consent to reset its report to 미확인. Only a successful date change clears that report. Cancellation and same-day edits preserve it. |
| D5 | Study-time setup starts on Monday, the calendar on Sunday (T4) | P2 | Fixed | Fixed in #32 (Sunday first everywhere) |
| D6 | Session titles cut off in the calendar (T1, T3) | P2 | Partly fixed; rest deferred | Improved in #31, #32 and #33 (week and day views wrap titles and keep at least one line in short sessions); month view still truncates |
| D7 | Move mode needed a second long press; how to move was unclear (T4, T5) | P2 | Fixed | Fixed in #31 (drag directly in move mode) |
| D8 | Self-assessment hard to find (T4, T5) | P2 | Fixed | Fixed in #31 (offered from re-plan) and #32 (button in today's schedule) |
| D9 | Diagnostic question count changed from 6 to 12 mid-test (T2) | P2 | Fixed | Fixed in #31 (required and adaptive questions shown separately) |
| D10 | "+" menu buttons not understood; week view opened at midnight (T5) | P2 | Fixed | Fixed in #31 (labelled menu; scrolls to sessions) |
| D11 | Auto-move sometimes proposed a time earlier than now (T3) | P2 | **Unresolved** | Re-check after #31's same-day move rule |
| D12 | A check-in could not be undone (T3) | P2 | Deferred | Feature request (undo a check-in); planned in §5 priority 6 |
| D13 | Relaunch asked again about sessions already recorded; today's popup shown with no sessions (T1) | P2 | **Unresolved** | #32 changed the popup layout only; re-check on the final build |
| D14 | A conflict could not be resolved when no free time was left (T1) | P2 | Partly fixed; rest unresolved | Partly addressed in #32 (confirmation for moves outside preferred hours); verify |
| D15 | Text too small for older users (T6) | P2 | Deferred | Accessibility (larger text option); planned in §5 priority 6 |

Statuses refer to [PR #31](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/31), [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/32) and [PR #33](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/33). “Fixed” identifies changes in the post-beta code. Section 4.3 lists the verification evidence. D1 and D2 have the highest priority before broader distribution.

### 4.2 Regression evidence

Alpha (30 November) and UAT findings, with severity and status at the final build:

| Earlier finding | Sev. | Status | Beta result |
| --- | --- | --- | --- |
| A1: S3 instructions did not match the app | P2 | Fixed | Missions named no buttons; S3 6 of 6 completed (alpha 2 of 3) |
| A2: a rescheduled session could be rescheduled again | P2 | Fixed (`093143b`) | No duplicate continuation reported |
| A3: S4 recovery unclear | P2 | Fixed (`ed76911`) | 2 of 3 attempts succeeded; the third is D1, not the recovery path |
| A4: blocked move | P2 | Partly fixed; rest unresolved | Reappeared as D4 (fixed in #31); D14 remains. Verify recovery when no free slot exists |
| A5: intermittent connection reset | P2 | Fixed | No report in beta; fixed in #24/#28 before the beta |
| A6–A8: touch targets, weekly settings and explanations | P2 | Partly fixed; rest unresolved | Layout and allocation explanations changed. Beta feedback does not establish closure |
| A9: schedule flexibility | P2 | Deferred | Only two of six logged at least three active days. The reason is unknown; §5 priority 4 |
| UAT 2: "unknown error" and moves that never finished (HTTP 307) | P1 | Fixed | No report in beta; HTTPS since 30 November |

### 4.3 Test readiness

- **Automated tests at the final commit `e653c7d`.** [CI run 49112514842](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/49112514842) passed 1,327 Demo and 1,318 Live Android JVM tests (0 failures) and 710 backend tests plus four evidence-validator tests. Combined backend coverage was 88% ([breakdown](Testing-Documentation#22-results)).
- **Device and emulator checks.** PR #32: Calendar Provider device tests 4 of 4; emulator UI scenarios for the changed screens 15 of 15. PR #33: emulator UI tests for short-session titles and session heights 4 of 4. Final build: on 13 December the team installed the final APK (`e653c7d`, version code 66) on a physical phone and completed all seven beta missions, S1–S7, against the live server.
- **Scope of verification.** Tester feedback covers the evaluated beta. The post-beta checks cover the client, test environments and a physical-device run of all seven missions (S1–S7) with the final APK against the live server. The app retains its basic summary when the live server does not supply allocation explanations.

## 5. Final readiness assessment and action plan

| Area | Readiness | Main risk |
| --- | --- | --- |
| Core functionality | Ready | D1 (a plan made when it should be refused) |
| Usability | Mostly ready | Discoverability; 2 of 6 needed searching on S3 or S6; small text (D15) |
| Stability | Ready for small groups | ANR rate 0% rests on only 12 user-days |
| AI quality | Ready with guards | D2; 1 in 10 live reassessments hit an upstream error |
| Performance | Ready, close to limit | Server-side p95 within plan limits (generation 3.6 s, AI-backed adjustments 14.3 s of 15 s); on-device time unmeasured; model calls exceed the course 500 ms target |
| Privacy and security | Ready | Opt-in telemetry with no plan contents; raw data scheduled for deletion by 10 January 2027 |
| Deployment | Invitation-only distribution | Live server runs `04bf7df` (verified 12 December), whose backend is identical to the final commit `e653c7d`; single team server with manual deploys |

If development continued after the course, we would do the following, in order:

| Priority | Action | Why first | Done when |
| --- | --- | --- | --- |
| 1 | Repeat S1–S7 with two external testers on their own phones using the final APK (`e653c7d`) and the deployed backend before distributing it | The team has run S1–S7 on the final build; testers have not yet used the revised flows or seen the new warnings | Record mission outcomes and any regressions. Confirm that all affected missions pass |
| 2 | Reproduce D1 and D2; log the adjustment mode and outcome (applied, unchanged, refused with reason, model error) on the server and in telemetry | They touch the product's core promise: a plan you can trust | Cause found for both; outcome visible per attempt |
| 3 | Fix BigQuery access; report p50, p95 and failure share per operation on the device | Server-side times exist, but on-device latency and per-operation outcomes could not be extracted | Report task counts and outcomes, on-device request percentiles, timeouts and failures by operation, plus ANR coverage and denominator |
| 4 | A 4-week beta with study reminders (added in #31) | Sustained use was not shown | ≥ 50% active on 3 days a week |
| 5 | Show a code-made draft plan in under 500 ms, then refine it with the model | Model calls take 3–15 s on the server | p95 first response < 500 ms |
| 6 | Close D11–D15: undo a check-in, larger text option | Smaller usability gaps | Fixed and confirmed by one tester each |

### Planned measurements and unplanned findings

- **Planned and reported:** mission outcomes S1–S7, weighted mission score, active days, SUS, usefulness, crash and ANR reports, the controlled AI evaluations in §3.1.
- **Planned but not obtained:** per-operation outcomes and on-device latency from Analytics (BigQuery export unavailable), an ANR rate over a larger sample, five external testers (four took part), and the exit-survey questions on allocation reasons, replanning and study-time editing (Q4–Q6), which were left out of the final form. Beta defects were fixed through PRs #31 and #32 without separate GitHub Issues, and no fixed build was redistributed for a mission re-run. Server-side latency and error share were recovered from the access log instead.
- **Unplanned findings:** public holidays shown as conflicts (D3); a plan accepted with far too little time (D1); one in five adjustment requests refused by the server (§2.3); in-class testers (also alpha testers) rating usability higher than external testers (mean SUS 81.7 versus 64.4).
