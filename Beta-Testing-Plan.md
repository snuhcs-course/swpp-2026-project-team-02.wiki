LICENSE PLANNER / TEAM 2

# Beta Testing Plan

## 1. Beta objectives

| Question and rationale | Evidence and success criterion |
| --- | --- |
| **Can users create and find a plan unaided?** A plan is useful only if users can get back to it. | At least 80% of testers who start the core task create a plan and reopen it after restarting the app without help. Count each tester once and capture the first point of difficulty. |
| **Can users adapt a plan safely?** Missed study and new diagnostic results should lead to a usable change. | At least 80% of starters complete each assigned adjustment or reassessment task and verify it after reopening. Require zero confirmed lost plans or unintended changes to protected sessions. |
| **Is the app stable and responsive?** Slow or failed requests can prevent task completion. | Target ANR rate <1% and zero observed fatal crashes during core tasks. Targets for live API p95 are 30 s for generation, 15 s for adjustment and 30 s for reassessment preview. Report sample sizes and timeouts. |

## 2. Participants and distribution

Run beta testing from 7-11 December 2026. Recruit five out-of-class volunteers through personal invitations, with three as the minimum. Seek Android users with varied certification-prep experience. Report this cohort separately from the roughly three assigned classmates. Participants use their own phones with a 15-20 minute task sheet and no developer assistance.

Use a closed beta with an approved ONE Store build if available, or an invitation-only link to a signed APK. Provide Android 8.0 or later (API 26), network and version checks, installation steps, and optional calendar permission instructions. Use synthetic exam dates, study times and answers.

**Core tasks.** Create a Computer Specialist Level 2 written-exam plan, restart and reopen it, move a missed session, then preview, apply and reopen a reassessed plan. Offer calendar conflict and offline recovery as optional tasks. Record independent completion per tester on the task sheet.

## 3. Candidate scope and release checks

**Implemented on main.** Device-scoped plans and deletion, plan generation and adjustment, and agent-assisted reassessment with a signed preview and confirmed save. [PR #20](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/20) is merged. The current Computer Specialist bank has 18 initial and 18 distinct follow-up items, with one follow-up set.

**Integration candidates.** The P9 buffer and review changes are under review in [PR #22](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/22). The calendar-first UI and evaluator instrumentation are on [ui-redesign](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/7f24b2ea866e6669985f5553d55b3412b294863e). Assign tasks for summary, progress, search, undo or batch editing only after the corresponding flow is verified in the chosen APK.

**Certification scope.** Alpha covers the Computer Specialist Level 2 written exam. The Real Estate Agent and Assistant Housing Manager first-stage exams are beta candidates with local question banks. Assign those beta tasks after verifying Android selection, source display, diagnosis, generation and any advertised reassessment.

Select the beta build after integration and regression checks. Record APK version, signing fingerprint, server commit, API origin and enabled tasks. Verify a clean install, in-place update and external-network use.

## Telemetry and readiness

### 4. Telemetry and instrumentation

The [LiveEvaluator build](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/7f24b2ea866e6669985f5553d55b3412b294863e/frontend/README.md#evaluator-builds) contains Firebase Analytics and Crashlytics. Collect beta evidence from a signed evaluator build configured for the beta phase. Ordinary Live Release builds omit these SDKs. Confirm delivery from a real phone before enrolling testers.

| Metric | Definition and capture |
| --- | --- |
| **ANR rate** | Crashlytics captures eligible ANR reports. Target <1% of active monitored installations affected during beta when a compatible denominator is available. Report affected installations, coverage and the denominator source. With incomplete reporting or an incompatible denominator, report the submitted incident count and mark the rate unavailable. |
| **Crash reports** | Count fatal incidents and affected installations by build and OS in Crashlytics. Reports wait on the device for the tester to send or delete them. Check that a controlled QA crash is visible after restart and submission. |
| **Feature usage and outcomes** | Use `lp_task_start` and `lp_task_result` to count starts and outcomes by task and phase. Report success, failure, cancellation and expected rejection separately. Compare aggregate starts with results. Use the task sheet for per-tester completion and abandonment. |
| **Active installations** | Count opted-in installations active in the beta window as available in Firebase using `lp_active_day`. Report daily activity separately from the participant roster and note collection gaps. |
| **API response time** | Use `lp_request_result` for elapsed time from dispatch through complete response or failure. Report median and p95 by operation, with sample size and outcome. Track timeout count and user-perceived delays separately using task outcomes or the task sheet. |

#### Consent and data handling

Explain data fields, purpose and withdrawal through the participation notice and tester guide. Analytics starts off and requires opt-in. Crash and ANR reports require a separate send action. Keep telemetry free of raw answers, plan contents, calendar details, exact schedule times and API credentials. Limit raw access to named team members and apply the planned 30-day retention after beta. Keep aggregate findings for the report.

Explain live model processing separately. The app asks before sending a reassessment preview, and the server sends the model topic-level scores, study quantities and revisable block summaries. Keep telemetry, app API requests and observer notes separate when interpreting the results.

#### Pre-beta instrumentation check

On a test phone, record a known sequence of starts, outcomes and live requests. Compare event counts and elapsed times in Firebase, inspect transmitted fields, then repeat with collection off. Use a separate QA build and verification project for a controlled crash and ANR. Check send and delete behavior after restart. Keep QA traffic out of beta metrics.

Exercise offline and timeout recovery and confirm that the app keeps its saved plan and can retry or reload. Document actual event delivery after reconnect and any missing data. Release the instrumented beta after all four required streams are observed. Treat small-cohort stability results as descriptive and report collection coverage.

## Evaluation and triage

### 5. Planning and AI quality

Record the build, server revision, planner mode and model ID. Separate offline scheduling, fixed HTTP fixtures and live model calls. Count model errors and timeouts as failed live runs.

| Evaluation | Procedure and threshold |
| --- | --- |
| **Generation and adjustment** | Replay 46 fixed cases. Require 42 generated plans, the four documented rejections, zero overlaps and zero weak-topic order violations. With P9, target 28/42 all-metric passes and 36/42 plans with at least 90% of eligible sessions movable. Report utilization, short sessions and final review separately. |
| **Agent reassessment** | Apply two mixed-score profiles with opposite weaknesses to the same saved plan five times each. Target 9/10 valid previews with plausible weak-topic allocation. Require protected rows, time windows and mixed-score remaining time to stay intact, preview and save to agree, and zero new rows under 15 minutes. Test all-high and all-low profiles separately. Verify that any permitted reduction appears in the preview and matches saved metadata. |
| **Safety and usefulness** | Check that stale or rejected previews leave the plan intact. Ask for a 1-5 usefulness rating with median 4 as an exploratory target. Reproduce outliers with synthetic inputs and classify failures by input, scheduling, provider, save or UI. Treat quiz changes as limited evidence. |

[P9 integration evidence](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/07f40441b1342cc1aeebae5d3c6be8905834798e/docs/iter5-plan-quality/P9_V2_RESULTS.md) records 28/42 all-metric passes, which sets the beta target above the earlier 17/42 result. The utilization target pass count fell from 40 to 38/42. [PR #20 real-model evidence](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/fdf232aa99f21df3ca6ab9ab86f89e31a4dafc9b/docs/reassessment-time-conservation-exception.md) shows 600 to 150 minutes for all-high scores and 600 minutes retained for all-low scores.

### 6. Feedback, bug handling and exit

Use a private form for completion, usefulness and an optional comment. Use the in-app report link when configured. Collect steps, expected and actual behavior, build, OS, approximate time and redacted screenshots. Offer a follow-up with consent and compare findings by cohort and task.

Triage daily in GitHub Issues with sanitized details, severity, assignee and build. **P0** data loss or privacy exposure pauses the affected flow. **P1** crashes, ANRs or blocked core tasks get same-day triage. **P2** defects are prioritized by impact and frequency.

Reproduce on the affected build, repeat the task on the fix, and check telemetry and regressions. Record unresolved issues and close confirmed P0 and P1 issues before widening distribution.
