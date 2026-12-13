# Beta Testing Plan

**In short**
- Five days of free use (7–11 December 2026) with goal-only missions S1–S7: the missions say what to achieve, not which buttons to press. The build was the signed LiveEvaluator APK from `0f88d37`.
- Success criteria: ≥ 80% of testers create and reopen a plan unaided; ≥ 80% adapt it; half are active on 3 days; 0 crashes; mean SUS ≥ 70.
- Results are in the [Release Readiness Report](Release-Readiness-Report): creation and usability met their targets. Adaptation met the completion threshold, with persistence incompletely verified. Daily logs fell short of the sustained-use target. Server-side p95 met the latency limits (from the access log; on-device time unmeasured), and the ANR rate was 0% over only 12 tester-days.

<details>
<summary><b>Revision history</b></summary>

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-11-29 | Initial plan: objectives, participants and distribution, candidate scope, LiveEvaluator telemetry and consent, planning and AI quality evaluation, feedback and triage |
| 2.0 | 2026-12-07 | Replaced the single scripted session with goal-only missions during five days of free use (start, during the week, last day, optional). Added a sustained-use objective, SUS target and alpha follow-up table (A1–A8). Moved SUS and closing questions to a Google Form exit survey; the task sheet became one shared Google Sheet with a tab per tester. Recorded the beta build (`main` at `0f88d37`), Google Drive distribution, contact channels, team contacts and 30-day retention; removed references to the alpha build, `ui-redesign` and PR #22. |

</details>

Beta runs **7–11 December 2026** as five days of free use guided by goal-only missions. The alpha (2026-11-30, [Testing Documentation §5](Testing-Documentation#5-alpha--beta-testing)) used one scripted session that named the buttons to press, so "unaided" completion did not show whether users could find features, and its S3 script did not match the app (A1). Beta missions state only the goal and the success condition; testers find the way in the app themselves, use it freely for the rest of the week and log one line a day.

## 1. Beta objectives

| Question and rationale | Evidence and success criterion |
| --- | --- |
| **Can users create and find a plan unaided?** A plan is useful only if users can get back to it. | At least 80% of testers create a plan (S1) and find it again after restarting the app (S5) on their own (result "스스로 해냄"). Count each tester once and capture the first point of difficulty. |
| **Can users adapt a plan safely?** Missed study and new diagnostic results should lead to a usable change. | At least 80% of testers who attempt S3 (move missed study to another free time) and S6 (re-diagnose and apply to the remaining plan) succeed on their own or after some searching, and the result survives a relaunch. Report "찾다가 포기" separately with where testers got stuck. Require zero confirmed lost plans or unintended changes to recorded sessions. |
| **Do users keep using the plan?** Alpha testers said fixed schedules are hard to follow (A9). | At least half of opted-in testers are active on 3 or more of the 5 beta days (`lp_active_day`), with daily check-ins recorded on the task sheet. Reported as descriptive evidence. |
| **Is the app stable and responsive?** Slow or failed requests can prevent task completion; alpha saw `Connection reset` (A5). | Zero observed fatal crashes during tasks; ANR rate <1% when a denominator is available. Live API p95 targets: 30 s generation, 15 s adjustment, 30 s reassessment preview. Report request failure share by operation, sample sizes and timeouts. |
| **Is it usable and useful?** Alpha mean SUS was 68.3. | Mean SUS ≥ 70 and median usefulness ≥ 4 of 5 (exit survey). |

## 2. Participants and schedule

Recruit five out-of-class volunteers through personal invitations, with three as the minimum, and report them separately from the roughly three assigned classmates. Seek Android users with varied certification-prep experience. Testers use their own phones (Android 8.0 or later), synthetic exam dates, study times and answers, and get no developer help during tasks.

| When | What the tester does | Time | Recorded |
| --- | --- | --- | --- |
| **Start** (first day) | Install, usage-diagnostics opt-in (requested, optional), **S1** make a two-week Computer Specialist Level 2 written-exam plan, **S5** restart and find the plan again | 15 min | Result (on own / after searching / gave up / not tried), minutes, where stuck |
| **During the week** (until Thu 10) | Free use. Record today's sessions once a day and log one line; at any point do **S3** (move missed study) and **S6** (re-diagnose and apply) | 2–3 min/day + missions | Daily log, mission results, `lp_active_day`, task and request outcomes |
| **Last day** (Thu 10 – Fri 11) | Exit survey (Google Form, linked to the sheet by the tester's name) | 10 min | SUS, usefulness, open answers |
| **Optional** (any time) | **S2** calendar conflicts and export, **S4** a plan with too little time, **S7** a Real Estate Agent or Assistant Housing Manager plan | — | Result only |

Missions never name screens or buttons. Diagnostic answers are free; an optional fixed answer pattern lets a tester check that a weaker topic gets at least as much time (S1) and that a reassessment shifts time toward a newly weak topic (S6).

A tester who can join only on 11 December does the start missions, S3, S6 and the last-day questions in one sitting, with S3 on today's session; report that tester separately and do not count them toward the three-person minimum.

The release-signed LiveEvaluator APK (`LicensePlanner-beta-0f88d37.apk`) is distributed through an invitation-only Google Drive link; if the replacement ONE Store binary is approved during the beta, it can be offered as an in-place update (same signing key, higher version code). The Korean participant guide (`BETA_PARTICIPANT_GUIDE_KO.md`) covers installation, consent, data handling and problem reports; the task sheet is one shared Google Sheet in which each tester duplicates the TESTER TEMPLATE tab under their own name to record missions and the daily log, and the exit survey holds SUS and the closing questions.

## 3. Build and scope

**Beta build.** LiveEvaluator APK built by GitHub Actions "Evaluator APK" from `main` at `0f88d37` (PR #30), phase `beta`, with the in-app problem-report form prefilled with build and device. Analytics event delivery was confirmed on a team phone on 2026-12-06 (`lp_task_start`, `lp_task_result` and `lp_request_result` logged with `phase=beta`). The server is updated to the same `main` revision on 7 December; record the deployed commit and note any tester activity before the update.

**Scope.** Calendar-first UI, device-saved plans, generation, check-ins, continuing missed study, manual moves, reassessment with a consented AI preview, calendar conflict review and export. Three certifications are selectable: Computer Specialist Level 2 written exam (required missions), and the Real Estate Agent and Assistant Housing Manager first-stage exams (optional free use, attributed public questions).

Record APK version, signing fingerprint, server commit and API origin. Verify a clean install, an in-place update and use on an external network before enrolling testers.

## 4. Alpha follow-up

| Alpha finding | Beta check |
| --- | --- |
| A1 S3 script did not match the app | Missions name no labels; S3 result and where testers searched |
| A2 a rescheduled session could be rescheduled again | No duplicate continuation of the same missed session in S3 or daily use |
| A3 S4 recovery path unclear | S4 (optional): tester returns to the study-time step with inputs kept |
| A4 blocked move gave no reason | Problem reports and S2 notes mention no unexplained block |
| A5 intermittent `Connection reset` | `lp_request_result` failure share by operation; reload prompts reported by testers |
| A7, A8 weekly override and allocation reasons unclear | Exit-survey questions Q4–Q6 on why time was split, replanning and study-time editing |

## 5. Telemetry and instrumentation

The LiveEvaluator build contains Firebase Analytics and Crashlytics; ordinary release builds omit them.

| Metric | Definition and capture |
| --- | --- |
| **Feature usage and outcomes** | `lp_task_start` / `lp_task_result` by task (`generate`, `plan_reopen`, `study_check_in`, `remaining_study`, `reassess_*`, `calendar_*`) and phase. Report success, failure, cancellation and expected rejection separately; use the sheet for per-tester mission results. |
| **Active days** | `lp_active_day`, once per installation per day. Report active days per opted-in installation next to the sheet's daily log. |
| **API response time and failures** | `lp_request_result`: elapsed time and outcome per operation. Report median, p95, sample size, timeouts and failure share. |
| **Crashes and ANRs** | Crashlytics. Automatic collection stays off; reports wait on the device until the tester sends or deletes them, so report submitted incidents and mark rates unavailable when coverage is incomplete. |

**Consent and data handling.** Analytics starts off and requires opt-in; crash reports need a separate send action. Telemetry carries no answers, plan contents, calendar details, exact times or credentials. The reassessment preview asks first and sends topic-level scores, study quantities and the length and topic of changeable sessions to the server's OpenRouter model. Raw data is limited to the four team members and deleted within 30 days after beta (by 2027-01-10); aggregate findings stay in the report.

## 6. Planning and AI quality

Offline evaluation stays with the team and is reported separately from tester results: replay the fixed generation and adjustment cases (42 generated plans, four documented rejections, zero overlaps and weak-topic order violations), the replanning scenarios on `main`, and the two opposite mixed-score reassessment profiles five times each (target 9/10 valid previews, protected rows and time windows intact, preview and save agree). Record build, server revision, planner mode and model ID, and count model errors and timeouts as failed live runs.

## 7. Feedback, bug handling and exit

Testers report problems through the in-app form (build and device prefilled), the team's open chat room or the Slack testing channel. Team contacts: 남경민, 손훈일, 양진혁, 조준우. The exit survey (Google Form sent before the last day, no sign-in; testers enter their name to link it to the sheet) collects active days, completed missions, SUS, usefulness and questions on finding features, following the plan for several days, allocation reasons, replanning and study-time editing. Sheets and responses carry names only to link records (testers can see each other's tabs in the shared sheet, so nothing beyond the name is collected there); they follow the same 30-day retention, and reports use Tester 1, 2, … instead of names.

Triage daily in GitHub Issues with sanitized details, severity, assignee and build. **P0** data loss or privacy exposure pauses the affected flow. **P1** crashes, ANRs or blocked core tasks get same-day triage. **P2** defects are prioritized by impact and frequency. Reproduce on the affected build, retest on the fix and check telemetry for regressions; ship a fixed build only after re-running the affected mission, and note the build each tester used.
