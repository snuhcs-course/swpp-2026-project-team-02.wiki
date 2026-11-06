# Iteration 1
# Kickoff Meeting (2026/9/25)
# Mid-Iteration Meeting (2026/10/2)
# Iteration 2
# 1st task distribution (2026/10/13)
# 2nd task distribution (2026/10/17)

# Iteration 3 — Asynchronous coordination

No team meetings were held during Iteration 3, as confirmed by the PM on November 6. Work was coordinated through KakaoTalk assignments, progress reports and follow-up messages. The entries below are a summary of that chat history, not meeting minutes. Schedule-sheet labels such as “kickoff,” “review” or “standup” do not establish that a synchronous meeting occurred.

**Source:** team-supplied KakaoTalk CSV exported November 6 at 19:09:16, containing 66 messages from October 28 at 20:09 through November 6 at 18:50. Dates/times below follow the export; the November 2 submission notice specifies KST. Some long messages end mid-sentence in the export; no missing text is reconstructed. Message authors are named per entry rather than listed as meeting attendees. Reports of completed work remain attributed unless a linked source supplies verification.

| Date | Author(s) and discussion | Decision, action or follow-up |
| --- | --- | --- |
| October 28 | 양진혁 assigned week-1 HE scope; 조준우 clarified his OpenRouter task | Success meant an evaluator could download/install an APK, generate/view/adjust over an external network, retain plans after restarts, and recover from failure. 손훈일 owned infrastructure; 조준우 app/API/build support; 남경민 questions, fixed HE cases, device checks and package. Automatic APK build could extend into the following week. |
| October 30 | 조준우 and 양진혁 discussed a branch/API-contract mismatch | 양진혁 requested PR #4 as the work base; 조준우 reported switching to `iteration-3-pr4-base`. Later reports supersede the earlier branch identity. |
| October 30 | 조준우 and 손훈일 posted deployment and APK evidence | Reports identify `swpp-b`, public `.174` API, Nginx/systemd, signed liveRelease and persistence checks. These reports describe then-current deployment, not the November 6 server state. |
| October 31–November 1 | 남경민 reported Galaxy S26 Ultra / 5G HE and package completion | Generation/reopen/recovery passed; adjustment was conditional after about four retries with HTTP 307. Later non-reproduction was retained as an intermittent limitation. Requested one canonical HE input set and review of PR #7. |
| November 2 | 양진혁 posted week-2 priorities and owner/deadline assignments | Prioritize export and HE feedback; use PR #8 merged into main as the integration baseline and record actual test commits/APKs. 손훈일: export integration/UI/reader; 조준우: scheduler review, P30, CI/report automation and fixed-backend E2E; 양진혁: export, Figma/UAT/docs/submission; 남경민: device tests, AI evaluation/demo. Minimum next integration: calendar reading → conflict-free new-plan generation. P29→P30 physical-device integration and P31 work were scheduled for November 7. |
| November 2 | 조준우 asked whether to wait for PR #8 | 양진혁 instructed merging it before continuing. The November 6 submission cutoff was stated as 23:59 KST. The chat's expanded UAT expectations are recorded separately from the existing frozen seven-story Wiki plan. |
| November 3 | 손훈일 reported a delay; 양진혁 acknowledged underestimated calendar work | Export integration was deferred to the next morning. 양진혁 explained that current export only copies events: re-export duplicates them and app adjustments do not update old copies. |
| November 4 | 손훈일 posted export integration results | Reported unit/lint/build and emulator Calendar Provider checks; offered to bring devices with APKs installed. That offer is not a recorded physical-device calendar acceptance result. |
| November 4 | 남경민 shared AI-evaluation progress and results | 37 cases and thresholds were committed before the run. Actual total 119 requests; seven of eight criteria passed, overall FAIL due to weakest-topic allocation. PR #10 carries results/raw records. Beyond-exam adjustment (4/14) and short sessions were follow-up findings. |
| November 4 | 조준우 posted scheduler decision and deadline fix reports | Retain/extend the existing deterministic Python scheduler; external scheduler projects were references, not added dependencies. Add exam-date-bounded adjustment with local regression checks. The post titled November 3 was sent November 4 at 19:21; titles and posting dates are kept distinct. |
| November 4 | 양진혁, 조준우 and 남경민 investigated HTTP 307 | Step-limit failure maps to 502 and did not explain 307. A later 200/log check and absent Nginx rewrite rule did not identify the historical cause. 남경민 supplied device/network/APK/time details. Keep the issue open. |
| November 5 | 조준우 reported CI/coverage and fixed-backend E2E; team supplied prompt exports | CI fixture evidence is separate from real OpenRouter/public-server checks. A post titled November 6 was sent November 5 at 21:46; use pinned CI results for execution identity. 손훈일, 조준우 and 남경민 supplied prompt-history files. |
| November 6, 15:33 | 조준우 posted final documentation/live evidence at `66a225d` | Signed APK source `5216f41` and public API tested on an Android emulator; generation, reopen, deadline-insufficient adjustment and saved adjusted-plan reopen recorded. Not physical-device or calendar-reader acceptance. |
| November 6, 17:32 | 손훈일 reported calendar reading at local `3093bde` | Busy-only import, permission/empty states, recurrence/all-day handling and emulator-provider checks reported. Physical-device testing and integration deferred to the next day. Source not independently reviewed here. |
| November 6, 17:53–18:06 | 손훈일 supplied a revised HE workbook; 양진혁 asked about manual code edits | Use the revised HE workbook for submission. The manual-code question covered all of Iteration 3; 손훈일 answered at 18:26 with uncommitted wording edits and manual security/setup work, already retained in the AI report. |
| November 6, 18:43–18:50 | 남경민 reported P13 completion and the 18:11 physical-device demo | Signed source `5216f41` / Prod APK #34, Galaxy S26 Ultra / Android 17 / off-campus 5G. Generation, reopen, before-exam adjustment and insufficient-time recovery reported; 307 did not recur. [Demo guide](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/dbb007028c31ae8e2a3eb35cafc155e4caeffe1e/docs/iter3-demo/README.md) is now merged in [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/12). Calendar export/reading are absent from this APK; P27 awaits an export-capable build. This is a chat progress report, not a synchronous standup meeting. |

## Remaining actions at the documentation cutoff

- Preserve the failed weakest-topic criterion and investigate/retest P31; do not report AI evaluation as passed.
- Verify source and integrate the reported calendar reader with the scheduler, then run physical-device calendar acceptance. These November 7 actions fall after the Iteration 3 submission deadline.
- Keep HTTP 307 unresolved until a cause, correction and targeted retest exist.
- Keep final PDF/XLSX snapshots tied to the updated Wiki revision and the revised HE workbook; exported files prepared before this update need regeneration.

See [Requirements](Requirements-and-Specifications), [Design](Design-Documentation), [Testing](Testing-Documentation), and the [Iteration 3 AI Collaboration Report](AI-Collaboration-Report-%E2%80%93-Iteration-3) for the corresponding product/evidence records.
