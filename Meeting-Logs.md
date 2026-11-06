# Team Coordination Logs

Dates and times are KST. Iteration 3 used asynchronous progress updates and task assignments. Each entry records the person, completed/reported work, next action and blocker. Detailed test/release evidence is in [Testing](Testing-Documentation#22-results).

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

## Next actions

- Publish and integrate the calendar reader, then verify US-C8/US-C9 on one signed APK and a disposable device calendar.
- Investigate and retest weakest-topic allocation. The AI evaluation remains failed.
- Investigate HTTP 307 when reproducible; later successful runs do not close it.
- Keep the submission PDF/XLSX package aligned with the published documents and schedule.

The records use team-supplied progress reports from September 25-November 6. Test claims remain tied to their build and device in Testing; an asynchronous update does not imply a separate live acceptance run.
