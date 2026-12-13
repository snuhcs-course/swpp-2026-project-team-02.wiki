# Team Coordination Logs

Dates and times are KST. Iterations 3 and 4 used asynchronous progress updates and task assignments. Each entry records the person, completed/reported work, next action and blocker. Detailed test/release evidence is in [Testing](Testing-Documentation#22-results).

**In short**
- This page is a chronological record of team decisions, progress and blockers across five iterations.
- Use [Requirements](Requirements-and-Specifications) for current product scope and [Testing](Testing-Documentation) for measured outcomes; the logs preserve context, not a current status summary.

# Iteration 1

| Posted | Person | Update | Next action / blocker |
| --- | --- | --- | --- |
| September 25, 11:36 | 양진혁 | Proposed finalizing scope, acceptance criteria and task allocation; offered to own app flow and UI. | Assessment and planning work to be split across the other developers. |
| September 25, 11:44-12:14 | 손훈일 | Added proposal-feedback discussion and shared a meeting link. | Attendance and detailed minutes were not retained. |
| October 2, 13:24-13:30 | 손훈일 | Moved the mid-iteration update to asynchronous messages and requested progress reports by 20:00. | Reassign work after reviewing reports. |
| October 2, 19:02 | 양진혁 | Shared the first Figma flow and proposed written-exam diagnosis and planning as the MVP. | Prepare the API contract and Android UI. |
| October 2, 19:58 | 남경민 | Shared the schedule-input investigation document. | Continue the assessment work. |
| October 2, 21:23 | 손훈일 | Set the October 9 planning MVP and allocated UI/API contract to 양진혁, assessment to 남경민 and planner/integration to 조준우. | Aim for a minimal integrated build by October 6. |

# Iteration 2

| Posted | Person | Update | Next action / blocker |
| --- | --- | --- | --- |
| October 13, 15:32-15:42 | 조준우 | Assigned Android adjustment to 양진혁, backend adjustment to 손훈일 and plan-performance evaluation to 남경민. | Implementation/evaluation by October 17; integration and improvement proposals by October 18. |
| October 17, 18:42 | 양진혁 | Reported the home → plan list → missed-session adjustment flow and automated backend/Android checks. | Verify same-plan storage and availability handling after backend integration. |
| October 17, 20:18 | 손훈일 | Reported plan lookup, same-file adjustment, conflict protection and frontend contract comparison. | Add integration coverage; verify real model calls and the integrated app. |
| October 17, 21:33 | 남경민 | Reported 85 performance runs: 77 successes and eight failures, with distribution/utilization metrics. | Finish the report and reproduction package. |
| October 17, 21:34 | 조준우 | Requested the report before reallocating follow-up work. | Review results and assign improvements. |
| October 17, 23:56 | 양진혁 | Requested a PR for the backend branch after its checks. | Integrate frontend/backend work. |

# Iteration 3

| Posted | Person | Update | Next action / blocker |
| --- | --- | --- | --- |
| October 28, 20:09-23:04 | 양진혁 | Set HE delivery goals, owners and deadlines: external API/APK, persistence/recovery, fixed device cases and evaluator package. | 손훈일: infrastructure; 조준우: API/build; 남경민: cases/device/package. |
| October 28, 21:05 | 조준우 | Asked for clarification of the OpenRouter HE task and schedule. | Confirm the assigned scope with the PM. |
| October 30, 14:26 | 조준우 | Reported public API/release workflow and restart/persistence checks. | Use the agreed PR #4 base and retain build identity. |
| October 30 | 손훈일 | Reported deployment and external-network verification. | Keep the service and plan data available for HE. |
| October 31-November 1 | 남경민 | Reported device HE and package preparation; adjustment needed retries after HTTP 307. | Retain the failure and canonical HE inputs. |
| November 2 | 양진혁 | Assigned week-2 export, scheduler, calendar reading, CI, AI evaluation and submission work. | Integrate from the merged PR #8 baseline. |
| November 3 | 손훈일 | Reported delayed calendar-export integration. | Complete integration the following morning. |
| November 3 | 양진혁 | Clarified one-way export: re-export creates copies and app adjustment does not update old calendar events. | Keep connected synchronization as separate work. |
| November 4 | 손훈일 | Reported export tests, lint/build and emulator Calendar Provider checks. | Final integrated APK and physical-device acceptance pending. |
| November 4 | 남경민 | Reported the 37-case AI evaluation: 119 actual requests, seven/eight thresholds passed, overall FAIL. | Investigate weakest-topic allocation, short sessions and beyond-exam adjustment. |
| November 4, 19:21 | 조준우 | Posted scheduler research: retain the existing Python scheduler, use fixed busy intervals and preserve half-open time windows. | Connect the device reader; five fixed scenarios reported passed. |
| November 4, 19:21 | 조준우 | Posted the exam-date adjustment guard and Android request update; backend/repository and emulator checks reported. | Final signed release and reader integration pending. |
| November 4 | 양진혁 | Coordinated HTTP 307 investigation; the step-limit 502 did not explain it. | Collect request/proxy evidence when it recurs. |
| November 5, 21:46 | 조준우 | Posted CI/coverage automation and report validation; CI #48 and local suites reported passed. | Add the fixed-backend Android E2E path. |
| November 5, 21:46 | 조준우 | Posted fixed-backend Android E2E results: CI #57, API 35 emulator and artifact evidence. | Verify the signed APK against the public server separately. |
| November 6, 15:33 | 조준우 | Posted final CI/live evidence: generation, reopen, insufficient-time adjustment and adjusted-plan reopen on an emulator using the signed APK/public API. | Integrate calendar reading and complete device acceptance. |
| November 6, 17:32 | 손훈일 | Reported calendar reading, permission/empty states, recurring/all-day occurrences and 16 feature tests. | Publish the reader source and integrate it; physical-device checks pending. |
| November 6, 17:53-18:26 | 손훈일 | Supplied the revised HE workbook and reported manual wording/security/setup work. | Commit/release the local wording work with its remaining HE fixes. |
| November 6, 18:06 | 양진혁 | Requested the Iteration 3 manual-edit details for the AI report. | Consolidate documents and the submission package. |
| November 6, 18:43-18:50 | 남경민 | Reported the signed-APK physical-device demo recorded at 18:11: generation, reopen, adjustment and insufficient-time recovery. | Calendar export/reader tests require an integrated build. |

# Iteration 4
 
| Posted | Person | Update | Next action / blocker |
| --- | --- | --- | --- |
| November 10 | 남경민 | Assigned week-1 work: UAT sheet, merge and deployment, HE fixes, P10, UAT build freeze on November 15. Asked everyone to enter estimated hours in the schedule. | UAT cases due November 11; sheet submitted November 13. |
| November 11, 17:44 | 양진혁 | Merged PR #15: 18 questions and eight topics. | Write UAT cases for B3 and C3/C4/C6. |
| November 11 | 손훈일 | Reviewed questions, restored the AI evaluation tools, deployed `e1f5cc3` to the course server (existing plans backed up) and handed the APK to 조준우. | Old plans have no exam date; P10 not yet implemented. |
| November 12 | 조준우 | Calendar read/export test on a Galaxy S24+: 8 of 8 checks passed; report pushed (`cc8b6ff`). | Re-export creates duplicates. |
| November 12–13 | 남경민 | Reviewed the UAT sheet against the app; fixed untestable inputs, step order and calendar steps; submitted the sheet. | Asked whether P21, A1 and P6 would reach the UAT build. |
| November 13 | 양진혁 | Finished P21 (manual moves, overnight windows, with A1 week changes merged in) and P6 study reports. | — |
| November 14 | 손훈일 | Finished P10 topic budgets; froze the 46-case evaluation set (`eae17c7`). | Real-model run blocked by a key quota. |
| November 14 | 조준우 | HE fixes HE-01, 09/23, 11, 12, 13, 14 with before/after evidence on `fix/iter4-p8-he-issues`. | — |
| November 15, 19:25 | 손훈일 | Opened PR #16. Real-model evaluation passed all eight criteria; short sessions 99.3% → 37.2%. | Seven Windows-only storage tests failing. |
| November 15, 21:38 | 손훈일, 양진혁 | Combined the branches on `feat/iteration-4-week-1`, CI verified, froze the UAT build (tag `iter4-uat-20261115`) and deployed the server. | Keep server and APK fixed until UAT ends. |
| November 16 | Team | UAT cycle 1 in class with three testers. | — |
| November 17 | 남경민 | Collected results: 159 of 163 executed steps passed. TA notice: cycle 2 sheet must fit 45 minutes. | Rework the cycle 2 sheet. |
| November 18 | 남경민 | Presented progress and UAT results at the TA meeting. | Fix UAT findings; Iteration 4 documents. |
| November 20 | 남경민 | Wrote the UAT analysis and updated the wiki. | Demo branch and submission package. |

# Iteration 5

| Posted | Person | Update | Next action / blocker |
| --- | --- | --- | --- |
| November 21, 19:47 | 손훈일 | Assigned November 21–25 work: alpha survey and ONE Store registration (P2), question-bank format and preparation (P3–P5), UAT sheet cut to 50 steps or fewer with clearer user actions (P6), plan-quality metrics and improvement (P7–P9), reassessment UI/API contract and implementation (P10–P12). | Estimates due November 22; UAT cycle 2 November 23; TA meeting November 25. |
| November 22, 15:48 | 손훈일, 남경민 | Confirmed the ONE Store registration screenshot had been submitted. | — |
| November 23 | Team | UAT cycle 2 in class with the reduced 49-step sheet; two testers (이은우, TA). 69 of 79 executed steps passed; five of ten rejections were failed or hanging server calls. | Find the cause of the server failures. |
| November 24, 21:13 | 손훈일 | Requested standup logs by noon November 25 for the TA meeting materials and APK. | — |
| November 25, 11:59 | 남경민 | P7 metrics finalized (weak-topic allocation, utilization, short sessions, conflicts, movability, spacing, final review, subject balance). P8 on 46 cases: no conflicts and weak-topic order kept, but plans filled 100% of available time, so missed sessions could not move; 0 of 42 passed all metrics. P9 recovery days and final review: 17 of 42. | Decide whether plans fill all available time; 14 existing tests assume they do. |
| November 25, 12:29 | 조준우 | P12 reassessment backend: reassessment questions, preview/commit through `mode: reassessment`, server-side answer check, topic re-split of future unreported sessions; Windows test fixes; 490 backend tests passed on Linux. PR #18, CI passed after adding the branch trigger. | — |
| November 25, 13:34 | 양진혁 | Reassessment on Android (다시 진단하기, preview, apply), 18 draft follow-up questions, shared FE/BE fixture; nine review fixes. Same branch: 30-minute sessions, device-scoped plans and deletion, free-time follow-up sessions. | Emulator and Figma check, live server, full Android tests. |
| November 25 | Team | TA meeting: UAT cycle 2 results, implementation status and the plan-quality evaluation method. | Schedule for alpha and beta. |
| November 27, 08:00 | 손훈일 | Assigned November 27–29 work: reassessment allocation without short sessions (조준우), plan slack and P9 (남경민), prototype UI port on `ui-redesign` with plan deletion, summary and progress (양진혁). | Branches shared November 28; results by November 29 18:00, then APK and deployment. |
| November 29, 00:48 | 조준우 | Reassessment allocation: high-score reduction rules, minimum and capped additions for weak topics, agent-proposed topic budgets placed by the backend. Real-model A/B run: additions spread across all weak topics, no new sessions under 15 minutes. 543 backend tests passed. PR #20, CI passed. | — |
| November 29, 18:03 | 남경민 | P9 on `feat/p9-plan-buffer`: plans with six or more study days keep slack. 42 cases: median movable sessions 0% → 100%, no conflicts or order violations, 27 of 42 passed all metrics. | Check real app data after deployment. |
| November 29, 18:22 | 양진혁 | UI port: calendar home and plan menu joined with the assessment; batch edits and remaining-study preview APIs local. In progress: view switching, swipe, plan hiding, phone events, date detail, search, plan summary, progress, undo. | — |
| November 29, 18:34–22:49 | 손훈일, 양진혁 | 손훈일 noted the UI port was larger than planned and offered device testing and independent parts. 양진혁 pointed to `14f27e0` and `80c8330` (batch edits, exam-date change, remaining preview, revision conflicts). 손훈일 pushed the UI backend, including `automatic_preview`, to `ui-redesign-BE` with its API contract. | UI follows the contract; deploy before alpha. |
| November 30 | 손훈일 | Moved the API to HTTPS (`team2.swpp-2026-b.snu.ac.kr`); the server-failure cause was a 307 injected on the cleartext path. Deployed `3005d29` and built the alpha evaluator APK (`1115df2`). | — |
| November 30 | Team | Alpha test with three students: 13 of 15 scenario runs completed, mean SUS 68.3. | S3 wording, explanation of the allocation, connection reset. |
| December 2 | 양진혁 | Asked someone with server log access to check issue #24. | No one was able to check the server log immediately; check on 12/5. |
| December 4 | 손훈일 | Built the release-signed evaluator APK (Actions run 47247670101) and submitted it to ONE Store. | Store review; direct APK link as fallback. |

## Actions recorded before UAT cycle 2

These November action items are historical. See [Testing](Testing-Documentation#results-iteration-5) for cycle 2 and the [release report](Release-Readiness-Report) for December follow-up.

- Fix the UAT cycle 1 findings before cycle 2 (November 23): per-topic totals in the plan summary, the first-attempt generation failure, the missing calendar-row notice, the time picker.
- Shorten the UAT sheet to fit 45 minutes and collect SUS.
- Before merging into main, restore the HE, P10 and evaluation documents.
- Decide whether entered study time is a limit or a target (HE-14).

The records use team-supplied progress reports from September 25 through December 4. Test claims remain tied to their build and device in Testing; an asynchronous update does not imply a separate live acceptance run.
