# Design Documentation

**Build scope.** Beta evidence covers `0f88d37`. Current behavior includes [#31](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/31), [#32](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/32) and [#33](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/33) at `e653c7d`. Dated iteration sections preserve earlier behavior.

**In short**
- Three parts: a Kotlin/Compose Android app (MVVM) that keeps plans and study records on the phone; a Python API behind the school's HTTPS gateway; and an OpenRouter model called only by the server (Design Overview).
- The model proposes daily study minutes and, after a reassessment, new topics. Code splits minutes by diagnostic score, places sessions on a 5-minute grid, and rejects any plan with overlaps or a weaker topic getting less time (Backend Design).
- Schedule adjustments are previewed before saving. Batch saves carry the plan revision, so a save from an outdated screen gets HTTP 409. Reassessment previews are signed, so confirming one does not call the model again (API Design, Key Design Decisions).

<details>
<summary><b>Revision history</b></summary>

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-02 | Initial structure (headings) |
| 2.0 | 2026-10-19 | Described the architecture, plan storage, the plan list and adjustment APIs, the integration demo mode, and the Iteration 2 design decisions |
| 3.0 | 2026-11-02 | Updated to `iteration-3-pr4-base`: OpenRouter model client, plans saved on the device, `demo`/`live` variants only (integration variant and `--demo` server removed), explicit reload after an uncertain adjustment, deployment architecture, and decisions D10–D12. Removed part A and practical-exam content. |
| 3.1 | 2026-11-03 | Updated the wireframe section to the reorganized Figma: four status tiers and the S/C/V/A/E/K/P screen IDs mapped to app routes |
| 3.2 | 2026-11-06 | Reconciled deployment/source provenance, scheduler deadline contract, one-way export and reported calendar reading. Checked Figma overview `2209:2393`; retained planned connected-calendar and check-in flows. |
| 3.3 | 2026-11-06 | Added architecture diagrams and Android dependencies; aligned the current UI reference and privacy/retention limits. |
| 4.0 | 2026-11-20 | Iteration 4 integration (`feat/iteration-4-week-1`, UAT tag `iter4-uat-20261115`): P10 topic budgets, duration/overnight windows and week overrides, plan metadata sidecar, manual and remaining-work modes, device-local study reports and drafts, calendar conflict review and notices, HE changes. Decisions D16–D21. |
| 5.0 | 2026-12-04 | Iteration 5 (`iteration-5-demo` = alpha build `1115df2`; later work on `ui-redesign`): calendar-first UI, HTTPS behind the school gateway, per-installation device token and owner-scoped plans with deletion, revisioned `batch` edits and previews, signed reassessment, P9 recovery time, 30-minute minimum and 5-minute placement grid, evaluator telemetry. Decisions D22–D29. |
| 6.0 | 2026-12-13 | Three live exams, saved-plan creation flow, calendar behavior and reminders through #32. |

</details>


# Design Overview

The Android app creates, displays and adjusts study plans through the Python API. Calendar export and calendar reading are separate integration work. The demo release contains the scheduler flow; integrated US-C8/US-C9 device acceptance is pending. [Testing §2.2](Testing-Documentation#22-results) records the exact branches, releases and runtime evidence.

License Planner has three parts:

- **Android app** (Kotlin, Jetpack Compose). Compose screens send user actions to `PlanFormViewModel`, which reads and writes data through repositories and saves the plan list on the device. The `demo` flavor plans on the device; the `live` flavor calls the backend.
- **Python HTTP API** (`/api/v1`, JSON over HTTP). `api_server.py` handles routing, CORS and errors, and `api_service.py` validates requests and converts them to domain objects. It uses four parts:
  - `license_planner/`: the planning agent, its tools and the scheduler
  - `schedule_adjuster/`: the adjustment agent, its tools and the schedule logic
  - `study_plan_store.py`: saved plan CSVs (list, read, atomic replace)
  - `openrouter_client.py`: the shared model client (OpenRouter Responses API)
- **OpenRouter**, called only from the backend over HTTPS. The model is `openai/gpt-6-luna` unless the server sets `OPENROUTER_MODEL`.

**Principle:** the AI agent only *proposes* (minutes per date, new topics after a reassessment, which tool to call); since P10 the split by topic is computed by code.
Deterministic Python code *computes and validates*: topic statistics, slot placement, conflict checks and CSV I/O.
Every plan is checked against availability and busy events regardless of what the model returns.

**Iteration 5 (December 4):** the app was rebuilt around a calendar home that follows the team's web `calendar-prototype`, and changes that move or re-place sessions are previewed on the calendar before they are saved. The server identifies each installation with a device token and keeps its plans apart from other installations. The principle above is unchanged: the reassessment agent only proposes new topics for future sessions, and code checks and places them. The submitted demo branch `iteration-5-demo` is the alpha build `1115df2`; fixes made after the alpha (December 1–2) are on `ui-redesign`.

**Iteration 4 (November 20):** calendar reading, conflict review and export are now in the same build as planning and adjustment (UAT tag `iter4-uat-20261115`, `54db19b`). The principle above still holds and is stronger: with P10 the model no longer chooses topics for diagnosed requests; it proposes only how many minutes to study on each date.

### Deployment

```text
Android (live APK) --HTTPS--> school gateway (TLS, *.swpp-2026-b.snu.ac.kr) --HTTP--> Nginx :80 /api/v1/ --> api_server.py 127.0.0.1:8000 --HTTPS--> OpenRouter
                                                                                   (team VM, systemd licenseplanner.service)
```

- **(Iter 5)** Public API: `https://team2.swpp-2026-b.snu.ac.kr/api/v1`. The school gateway terminates TLS with its certificate and forwards plain HTTP to the team VM on the campus network. Release builds allow no cleartext traffic. The server runs `3005d29`.
- **(Iter 5)** Why HTTPS: on the old cleartext host, a device on the network path intermittently answered requests itself with an HTTP 307 (later a 302 with a rewritten path) and an empty body. None of these appear in the server's Nginx logs. This caused the "unknown error" and hanging requests in UAT cycle 2 ([Testing §4](Testing-Documentation#results-iteration-5)). An intermediary cannot rewrite encrypted responses.
- **(Iter 5)** The Android client uses HTTP/1.1 (OkHttp): with HTTP/2 through the gateway, reused connections that the gateway had closed failed with "Connection reset".
- Before Iteration 5: `http://swpp26t02.147-46-242-174.sslip.io/api/v1` (APKs built before 2026-11-30). Port 8000 is not exposed.
- The October 30 deployment used `iteration-3-pr4-base`. The November 6 live-verification record reports server and signed APK source `5216f41` on `iteration-3-scheduler`. These are dated records, not a fresh inspection of the running server. Generated plan CSVs remain inside the configured output directory and must be preserved on update.
- **(Iter 5)** Every plan route requires `Authorization: Bearer <device token>`. Each token's plans are stored in their own directory, and generation and adjustment are limited per hour per token, per client IP and per server process (`api_admission.py`; e.g. generation 10 / 60 / 120). Because all phones reach the server through the gateway, the per-IP limit is effectively shared by every client. Limits are kept in memory and reset on restart.
- OpenRouter credentials are server-only (process environment or server-local configuration); never included in the Android app or documentation.
- Setup, update and verification steps are in [deploy/README.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/deploy/README.md).

### Architecture diagram

![Android, API, scheduling and storage architecture](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-02/images/iter3-architecture.png)

The device plan store keeps the user's local plan list. The server's CSV store is shared and retains the newest 100 generated plans. Busy intervals are persisted as external rows and are publicly readable in the current unauthenticated deployment. Keeping event titles on the device reduces disclosed data but does not make busy times anonymous.

### Plan data

| Object | Owns / relates to |
| --- | --- |
| Device PlanSnapshot | Original creation request, current schedule rows and server CSV identity; one record per saved device plan. |
| StudyPlanRequest | Certification, preparation/exam dates, authored assessment answers, weekly windows and optional busy intervals. |
| ScheduleRow | Study or external ID, start/end times and topic; rows belong to one generated plan. |
| Server CSV | The plan rows; same-file adjustment preserves the returned identity. Current release CSVs do not store the original exam deadline. |
| Plan metadata sidecar **(Iter 4)** | `<plan>.meta.json` next to each server CSV: `exam_date`, `preparation_start`, `availability_snapshot` (base windows + week overrides). Written with the plan, read for every adjustment; makes the deadline server-authoritative (a request `exam_date` must match it). Plans saved before Iteration 4 have no sidecar: they stay viewable, but moving their study sessions returns 422 and the user must create a new plan. |
| Study windows **(Iter 4)** | `{"start": "HH:MM", "duration_minutes": 1–1439}` per weekday, several per day, may end the next day; `availability_overrides` maps a Monday date to a replacement week (`{}` = no study). |
| Study reports **(Iter 4)** | Device-local only, stored with the device plan snapshot: status (done / partly / missed) and actual minutes per study row; never sent to the server. |
| Creation draft **(Iter 4)** | Device-local atomic snapshot of an unfinished creation flow; one draft per build/server list. |
| Device token **(Iter 5)** | Random 64-hex credential created once per installation and stored on the device; it identifies an installation, not an account (no sign-in, recovery or transfer). |
| Plan revision **(Iter 5)** | Server revision returned with each plan; every `batch` edit carries it, and a stale revision is rejected with 409. |
| Progress and carried minutes **(Iter 5)** | Per session: reported percent of its scheduled minutes. When a re-plan, adjustment, exam-date change or deletion replaces a session, its credited minutes stay in the plan as carried minutes; follow-up sessions record the minutes they took over. Device snapshot v8 (earlier versions are still read). |
| Reassessment records **(Iter 5)** | Per plan, device-local: date, score, per-topic first vs. latest result and every question shown with the chosen and correct answers. |
| Local plan settings **(Iter 5)** | Plan name (1–40 characters) and calendar visibility, kept only on the device. |

Server-authoritative deadline metadata is planned separately; the published demo source still uses the client's original exam date. It is not a database or a completed migration.

### Main flows

**Plan generation**
1. Select the certification.
2. Enter the preparation and exam dates.
3. Choose a level and answer the diagnostic questions.
4. Set the weekly availability.
5. In the reported calendar-reader branch, the user may explicitly load calendar busy intervals before generation; denial/empty states permit calendar-free continuation. The demo release supplies no device calendar events. The app calls `POST /study-plans` with whatever `busy_schedules` are available.
6. The plan is shown by week and day and saved on the device.

**Plan adjustment**
1. On the home screen, choose **Adjust a plan**.
2. The app shows the plans saved on the device.
3. Select a plan, then select a missed study session.
4. The app calls `POST /schedules/adjust`. On the scheduler branch it includes the saved creation request's `exam_date`; the backend rejects missing deadlines for study rows and refuses a continuation that cannot end by that deadline.
5. The server updates the same file and returns the new rows, which the app displays and saves on the device.

**Plan generation (Iteration 4 changes)**
1. Study times are edited as several windows per weekday plus optional week replacements.
2. On 계획 만들기 the app reads the device calendar (with permission) for every effective study window. If events overlap, the user chooses 겹치지 않게 계획 만들기 (send busy intervals), 하나씩 확인 (keep or avoid each) or 공부 시간 수정. The app re-reads just before sending and returns to review if anything changed.
3. The backend analyzes the diagnostic, the model proposes `daily_minutes`, and `topic_budget.py` turns them into topic budgets and contiguous blocks (P10, below).
4. The response includes `availability_snapshot`; the server stores it and the dates in the sidecar.
 
**After generation (Iteration 4)**
- **Study report:** 공부 기록하기 under a study row (from its scheduled day) → status + minutes → saved on the device.
- **Manual move:** choose a new start → `POST /schedules/adjust` `mode: manual` → deterministic checks → same-file replace. Outside-window or calendar-overlap moves need explicit confirmation flags.
- **Remaining re-plan:** 남은 공부 다시 계획하기 → review planned/actual/remaining → `mode: remaining` batch → first-fit placement in the stored context → same-file replace, or no change on failure.
- **Calendar notices:** on foreground entry with existing permission, upcoming study intervals are compared with device events; conflicts can be moved or explicitly kept (a local acknowledgment, stored as digests).

**Plan creation (Iteration 5)**
1. `+` or the drawer's 학습 계획 생성 starts three stages: 자격증 선택, 진단 평가, 시간·날짜 설정.
2. Weekly study time is painted on a half-hour grid (minute-exact windows are kept, with 분 단위로 직접 입력하기 for exact edits), with optional per-week changes.
3. Generation saves the plan before 학습 계획 요약 appears. 일정 미리보기 opens the calendar. 확정 keeps the plan. 이전 단계 returns to the summary, where 삭제하고 돌아가기 removes the plan after confirmation and restores the inputs.
4. Diagnosed live plans keep recovery time (P9, below) and end with a weakest-first final review.

**Changing a plan (Iteration 5).** Re-plans, exam-date changes, moves and reassessment are first shown as an unsaved preview on the calendar and saved only after 적용하기 (or 이대로 바꾸기). Edits to a saved plan carry its revision, so a stale screen cannot overwrite a newer plan.
- **Report** (saved at once, device only): a session's page records 다 했어요 / 일부 했어요 / 못 했어요 (or a slider in 오늘의 일정).
- **Follow-up:** after a partial or missed report, 남은 N분 이어서 공부하기 adds a session in the first free time. The original session and its report stay.
- **Remaining re-plan:** 남은 진행도로 일정 다시 짜기 on the plan detail places every session's remaining minutes from now until the exam (`remaining_preview`).
- **Exam-date change:** 수정 next to the exam date re-places sessions that would end after the new date. Sessions with no remaining minutes stay.
- **Move:** drag a session (15-minute steps in week/day view), 날짜·시간 수정, or 자동 수정하기 (`automatic_preview`). A reported session from a past date can move only within that date. Today's sessions can move earlier today. Moving a recorded session to a future date requires consent to reset its report to 미확인. Only a successful date change clears that report. Cancellation and same-day edits preserve it. A move that would leave a future block under 30 minutes lists those blocks and asks first.
- **Add / delete** (no preview): 학습 일정 추가 asks first if the time is outside the study windows or over another entry; a deletion can be undone for 8 seconds before it is sent.
- **Reassessment:** a new set of questions, then an agent preview of new topics for future unreported sessions, then 이대로 바꾸기. Times do not move. The preview is signed, so confirming makes no second model call.
- **Plan deletion:** the plan disappears with 8 seconds of undo, then it is deleted on the server and the device.

# Frontend Design

### Changes after the beta

- Live loads three certification banks. The diagnostic separates required questions from adaptive follow-ups. The summary displays the server’s topic allocation explanation when available and retains the basic breakdown otherwise.
- The Sunday-first availability grid maps each date to its Monday-based storage week. The device excludes recognized all-day holiday feeds from busy intervals while retaining them for display. Unknown feeds remain busy.
- [Study reminders](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/study-schedule-reminders.md) use Android AlarmManager. The default is ten minutes before study. Per-session overrides use plan and session IDs. Only saved changes update alarms. Missing permissions retain preferences without scheduling notifications.

**Stack:** Kotlin, Jetpack Compose, Navigation Compose, a single `:app` module, minSdk 26, target SDK 36.

### Android libraries

| Library | Version in scheduler source | Purpose |
| --- | --- | --- |
| Jetpack Compose UI / Material3 | Compose BOM 2026.06.01 | Screen rendering and controls. |
| Navigation Compose | 2.9.7 | Screen routes and back stack. |
| Lifecycle ViewModel / runtime Compose | 2.10.0 | UI state and lifecycle integration. |
| OkHttp | 5.4.0 | Live HTTP requests and timeouts. |
| kotlinx.serialization JSON | 1.11.0 | Request/response DTO encoding. |
| JUnit / MockWebServer / coroutines-test | 4.13.2 / 5.4.0 / 1.11.0 | JVM tests and controlled transport. |
| AndroidX test runner / ext-junit | 1.7.0 / 1.3.0 | Instrumentation tests. |

Source: `frontend/gradle/libs.versions.toml` and `frontend/app/build.gradle.kts` at the scheduler revision in Testing §2.2. Compose UI and Material3 versions are selected by the BOM.

### Architecture (MVVM)

| Layer | Package | Responsibility |
| --- | --- | --- |
| View | `ui/screens`, `ui/components`, `ui/theme` | Stateless Compose screens. They render state and send user events to the ViewModel. |
| ViewModel | `ui/PlanFormViewModel.kt` | Activity-scoped state for the input flow, the plan list and adjustment. The form survives back navigation and rotation; the plan list is also saved on the device and survives process death. |
| Model: domain | `domain/` | Pure Kotlin logic: scoring, validation, plan grouping by week and day, wire date-time format, demo schedule adjuster. |
| Model: data | `data/` | Repositories (`QuestionRepository`, `PlanningRepository`, `AdjustmentRepository`) with live HTTP and demo implementations, JSON DTOs, request mapping, API error mapping, and the device plan store (`LocalPlanStore`, `AtomicFilePlanStore`, `PlanSnapshot`). |

Each build flavor provides its repositories through `FlavorRepositories.kt`. There is no runtime fallback between flavors.

### Screens and navigation (Iteration 5)

The UI follows `calendar-prototype/` (the team's web prototype) instead of the Iteration 4 screen list below.

| Area | Screen | Notes |
| --- | --- | --- |
| Home | Calendar (year / month / week / day) | Opens on today's month. Shows study sessions with report status, phone events as gray stripes (read-only, titles kept in memory only), exam dates and `!` on sessions with a calendar conflict. Supports swipe paging, search and long-press drag. |
| Drawer | Plan list | Each plan has a D-N, a visibility switch and a red dot when behind. It also offers 저장된 계획, 전체 학습 현황 and, in evaluator builds only, 테스트 참여 및 피드백 (opt-in usage diagnostics). |
| Plan | Plan detail | Dates with D-N, progress against the expected pace, counts by status, time per topic, session list, reassessment history, rename, delete, exam-date change, 남은 진행도로 일정 다시 짜기, self-check and calendar export. |
| Session | Session detail | Plan and topic with status, a time card (날짜·시간 수정, 자동으로 옮기기), progress choices, an overlap banner (직접 수정하기, 자동 수정하기) and deletion. |
| Creation | Three-stage flow | Certification, then level and example questions, then results, dates and the study-time grid, then generation, summary and calendar preview. |
| Combined | 전체 학습 현황 | Progress and sessions summed over the visible plans. |

Back from a detail keeps the calendar view, date and scroll position.

### Screens and navigation (Iteration 4, superseded)

| Route | Screen | Notes |
| --- | --- | --- |
| `home` | HomeScreen | Create a plan or adjust a plan. Shows how many plans are saved on the device. |
| `certification` → `dates` → `level` → `questions` → `results` → `availability` → `generate` → `plan` | Generation flow | Back from `plan` returns to availability. The transient `generate` step is replaced by its result. |
| `shortfall`, `edit-exam-date` | Demo shortfall warning | `demo` flavor only. Shown when the available time cannot hold the required study time. The user can edit the exam date. In `live`, the backend's explanation is shown on the generation error screen. |
| `plan_list` | PlanListScreen | Plans saved on the device, numbered 계획 1, 계획 2, …. Shows an empty state when there are no plans, and a loading or read-error state while the saved list is read. |
| `adjust` | PlanAdjustmentScreen | Shows the sessions of the selected plan, lets the user select one missed study session, and requests the adjustment. Offers 최신 계획 불러오기 when the result is unknown. |

The home and list screens sit at the bottom of the back stack, so pressing back from either flow returns to home.

### UI design: wireframes vs. implementation

The UI follows the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2209-2393). The page **01 · 화면 흐름 (기준)** is the reference for screen design. It starts with an overview map and a legend, and is split into four tiers by implementation status:

| Tier | Status | Contents |
| --- | --- | --- |
| 1 · 구현됨 | Implemented (Android commit `25fc235`) | Saved plans (S01–S06), plan creation (C01–C10), plan viewing (V01–V03), plan adjustment (A01–A09) |
| 2 · 구현됨 · 기기 검증 전 | Implemented on `feat/calendar-export` (`bf72249`, implementation `11dae93`); November 4 emulator-provider integration reported, final integrated physical-device acceptance pending | Calendar export (E01–E04) |
| 3 · 다음 계획 · 구현 전 | Agreed design target; connected event-edit recovery and study check-in are not established as implemented. Reported read-only busy-event import is a separate, narrower feature. | Calendar interactions (K01–K10), study check-in (P01–P03) |
| 4 · 장기 구상 · 현재 범위 아님 | Long-term vision; out of scope | The original A–C wireframes (01 Goal … 10a), kept for reference only |

Every screen uses the same example data: 계획 1 · 컴퓨터활용능력 2급, preparation from 11월 4일, written exam on 11월 29일. In each section the main flow runs left to right and variants sit below their parent screen. Each frame has a note listing its links; prototype starting points are S01 홈, E01, K01, P01 and 01 Goal. A second page, **02 · Brand & assets**, holds the app icon (charcoal `#1A1A1A` and white, a planner with an ascending check) as the master and launcher foreground components.

**Main flow:** 홈 (S01) → 계획 만들기 (C01–C10) → 계획 보기 (V01–V03) → 저장된 계획 목록 (S02–S06) → 계획 조정 (A01–A09). Calendar export (E01–E04) or calendar interactions (K01–K10) branch from plan viewing and adjustment, followed by study check-in (P01–P03).

#### Tier 1: implemented

| Frames | Purpose | Route | Variants in Figma |
| --- | --- | --- | --- |
| S01 홈 | Create a plan or adjust a plan; shows the number of saved plans after the device store is restored | `home` | S04 불러오는 중, S05 불러오기 실패, S06 저장 실패 / 홈 |
| S02 계획 목록 | Saved plan cards (number, certification, dates, session count); a card opens A01 | `plan_list` | S03 목록 비어 있음, S04/S05 for the list, S06 저장 실패 (shown cards marked 저장 안 됨, 다시 저장하기), S06 / 생성 직후 |
| C01 자격증 | Single certification choice | `certification` | — |
| C02 필기 시험 준비 | Preparation start and written exam date | `dates` | 날짜 순서 오류, 시험일 선택 전 |
| C03 현재 실력 | Self-assessed level | `level` | — |
| C04 예시 문항 | Sample questions, marked as examples | `questions` | 5번째 문항, 불러오는 중, 불러오기 실패 |
| C05 결과 | Topic scores (no readiness or hour estimate) | `results` | — |
| C06 공부 시간 | Start time and duration per weekday | `availability` | 요일 없음, 자정 넘김 |
| C07 생성 중 / C08 생성 실패 | Generation loading (back blocked) and failure with 다시 시도 / 입력 수정하기 | `generate` | C08 / 시간 부족 (live) |
| C09 데모 시간 부족 / C10 시험 일정 바꾸기 | Demo shortfall warning and exam date editor | `shortfall`, `edit-exam-date` (demo) | C09 / 날짜 변경 후, C10 / 여전히 부족한 날짜 |
| V01 내 계획 | The plan by week and day, with actual session times | `plan` | 마지막 주, V02 일정 없음, V03 데모 계획 |
| A01 일정 선택 → A02 선택 완료 → A03 조정 중 → A04 조정 완료 | Select one missed study session and move it | `adjust` | A04 / 다른 일정 선택 |
| A05–A09 | 조정 실패 (다시 시도), 최신 계획 확인 필요, 다시 불러오기 (진행·실패·성공), 조정 불가 (서버 식별 정보 없음, 공부 일정 없음), 데모 시간 없음 | `adjust` | — |

Compared with the original wireframe "08 Plan", the implemented plan screen drops the readiness badge, the practical-exam timeline, the reserve day and the per-session instructions.

**Adjustment result text:** the intended localized old → new time description and generation label “계획 요약” remain a design direction. Source reviewed at `66a225d` still reads `plan.current.agentSummary` in `PlanAdjustmentScreen` and uses “AI가 작성한 설명” in `PlanScreen`. Generation summaries are assembled by server code; the label remains a copy improvement item.

#### Tier 2: calendar export and reading (implemented; integrated in Iteration 4)

E01 내보내기 진입 (plan screen with "캘린더에 N개 일정 추가") → E02 캘린더 선택 (permission check and request, denied, loading, read failure, no writable calendar, nothing to export) → E03 추가 확인 (separate demo variant) → E04 추가 결과 (adding, partly added, result unknown, cannot add to calendar, cannot export, calendar check failed). E01 also has variants for an adjusted saved plan, a disabled button and a plan with no study sessions.

This is a one-way copy of all study sessions in the current plan, including past ones; existing events are not exported. The user must choose the destination calendar; there is no default. Each export creates new copies, and later adjustments do not change them, so the confirmation text must not suggest syncing, automatic updates or rollback.

### Reported calendar reading and deterministic scheduling

The November 6 implementation report identifies local branch `codex/iteration-3-calendar-read`, commit `3093bde`, with `CalendarReadRepository`, `AndroidCalendarReadRepository`, `PlanFormViewModel` and `AvailabilityScreen` changes. It reports:

- An explicit calendar-load action before generation, permission retry/settings and calendar-free continuation on denial or no events.
- `CalendarContract.Instances` occurrences for recurring events, whole-day blocking for all-day events, and invalidation when preparation/exam dates change.
- Busy time ranges passed as the existing `busy_schedules` contract without reading or sending personal event titles.
- Demo/live unit tests and lint, 16 feature tests and emulator-provider checks using one normal, three recurring and one all-day occurrence. Physical-device checks were explicitly deferred.

Reader source publication remains pending; the November 6 status comes from the implementer's report. They do not establish connected event links, updates of previously exported events, or saved-plan calendar-conflict recovery.

The source-reviewed scheduler at `66a225d` subtracts busy intervals from availability before both capacity calculation and placement. Intervals are `[start, end)`, so adjacent events are allowed and overlapping busy intervals must not remove capacity twice. It reuses the existing Python scheduler rather than adding an external dependency. The [approach and input contract](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/P30_SCHEDULER_APPROACH.md) document the decision and fixed-input checks.

#### Tier 3: next plan (not implemented)

- **Calendar interactions (K01–K10):** connect a plan to one writable Android calendar (Calendar Provider; Google Calendar for the first acceptance walkthrough). All upcoming study sessions are linked, the links survive restarts, and a linked event is updated when its session changes. On app open or resume (K03), the app reads calendar changes and lists them (K04). Moved sessions (K05), overlaps (K06), deleted events (K07) and new times (K08) are resolved one by one, and the result is saved (K09) with recovery screens (K10). Other events, including all-day ones, are read only as busy intervals, sent anonymously to the backend, and drawn as 사용 중. Calendar access and event IDs stay on the phone. This needs backend support for confirmed calendar edits, skipped sessions and anonymous busy intervals.
- **Starting edit policies (to be validated):** renaming an event or changing its reminder keeps the user's edit and does not ask anything. Converting an event to all-day or recurring asks on the next app open; the saved study time is kept until the user picks a timed slot or restores the original event.
- **Study check-in (P01–P03):** per-session 다 했어요 / 못 했어요 / 이미 아는 내용이에요. Reporting a missed session and rescheduling it are separate actions. Check-in state is kept separate from calendar and elapsed-time state. *Iteration 4 implemented the basic version (다 했어요 / 일부 했어요 / 못 했어요 + minutes, saved on the device); 이미 아는 내용이에요 is not implemented.*


#### Tier 4: long-term vision

The original A–C wireframes (job posting and resume analysis, feasible certifications, practical exam, readiness prediction, reserve days, partial study logs, "plan no longer fits" recovery) are kept for reference only. They are not part of the product; see [Requirements §9.1](Requirements-and-Specifications#91-not-supported).

The wireframe notes state two rules that the implementation keeps:
- **Deterministic edge cases:** all failure and edge-case decisions (such as not enough time or no free slot) are made by deterministic code, not by the AI.
- **Changing the exam date keeps the completed diagnosis.**

### Figma reference

[Overview 2209:2393](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW?node-id=2209-2393) maps the current S/C/V/A screens, one-way export E screens, and the planned K/P flows. Requirements §5 uses the same reference. The overview's example dates are illustrative; test inputs use the dates specified in Testing.

![Current Figma screen-flow overview](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-02/images/iter3-wireframe-overview.png)

# Backend Design

**Stack:** Python 3.14, standard library only (`http.server`, `json`, `csv`, `urllib`), and the OpenRouter Responses API with tool calling.

| Module | Responsibility |
| --- | --- |
| `api_server.py` | HTTP server, routing, CORS, request size limit, JSON error bodies. Logs sanitized upstream failures without the API key. |
| `api_service.py` | Validates JSON requests, converts them to domain objects, calls the planner or adjuster, and builds responses. |
| `assessment_service.py` | Certification list and question bank. Validates `assessment_results`. |
| `study_plan_store.py` | Creates, lists, reads and atomically replaces plan CSVs under `license_planner/output/` (or `APP_STUDY_PLAN_DIR`). Keeps the newest 100. |
| `license_planner/` | Planning agent (`agent.py`), tools (`tools.py`: certification profile, exam result analysis, schedule building), and scheduler (`scheduler.py`: places study minutes into windows outside busy periods). |
| `schedule_adjuster/` | Adjustment agent and tools (`inspect_schedule`, `inspect_topic_schedule`, `reschedule_failed_study`, `remove_cancelled_external_schedule`). `schedule_logic.py` finds the new interval; `availability.py` applies weekly windows. |
| `openrouter_client.py` | Sends Responses API requests with the tool declarations, reads the key only when a request is sent, and maps provider failures to `UPSTREAM_ERROR`. 45-second timeout per request. |
| `license_planner/topic_budget.py` **(Iter 4)** | P10: splits the model's daily minutes into topic budgets from diagnostic scores, places each topic in contiguous blocks and checks that weaker topics never get fewer minutes. |
| `study_availability.py` **(Iter 4)** | Shared study-window model for planner and adjuster: duration windows, overnight spill and week overrides. |
| `schedule_adjuster/remaining_study.py` **(Iter 4)** | Places all remaining study minutes of a plan in one deterministic batch (`mode: remaining`). |
| `api_admission.py` **(Iter 5)** | In-memory rolling one-hour admission limits per device owner, client IP and service for the budgeted POST routes. |
| `schedule_adjuster/study_sessions.py` **(Iter 5)** | Shared placement rules: 30-minute minimum for automatic placement (`MIN_STUDY_SESSION_MINUTES`), 5-minute placement grid (`PLACEMENT_STEP_MINUTES`). |
| `schedule_adjuster/reassessment*.py` **(Iter 5)** | Reassessment agent, preview signing and placement: changes topics of future unreported sessions without moving them, then validates the result. |
| `license_planner/plan_quality.py` **(Iter 5)** | P9 plan improvement: keeps recovery dates and the final window free, adds the weakest-first final review and splits blocks over 60 minutes. |

### Agent loop

1. The agent receives the request and the tool declarations.
2. The model chooses tool calls, and Python runs each tool and returns the result to the model.
3. The loop ends when the model returns a final answer or the step limit is reached. The adjuster limit is `AGENT_MAX_STEPS = 5`; each model request times out after 45 seconds.
4. The tool trace is returned in `tool_calls` for debugging.

Two Iteration 2 P0 fixes are part of the planner (merged in PR #4):
- **Capacity pre-check:** before calling the model, the planner checks that the available time can give every required topic at least one minute, and otherwise returns HTTP 422 with a `NOT_ENOUGH_TIME` explanation.
- **Early stop:** the agent stops right after `build_study_schedule` succeeds, instead of repeating calls until the step limit.

There is no automatic fallback to another model or to demo data. A missing key returns 503; provider, credit, rate-limit, network and malformed-reply failures return 502 and are not retried.

### P10 topic allocation (Iteration 4)

The Iteration 3 evaluation showed weak topics were not prioritized (T5 48.4%), so the topic split moved from the model to code. For a diagnosed request the model proposes only minutes per date (`daily_minutes`). `topic_budget.py` reserves one minute per topic, splits the rest by weight `2 − score/100` (0% → 2, 100% → 1), packs each topic into consecutive dates to avoid short fragments, and rejects any placement in which a weaker topic gets fewer minutes. Example: scores 0/50/100% and 183 minutes → 81/61/41. The model still chooses the total workload.

### P9 recovery time and placement grid (Iteration 5)

- **Recovery time (P9, PR #22):** diagnosed live plans with at least six study dates leave every fourth date before the final review free, plus the last 60 minutes of the last study date. They end with a weakest-first final review and split blocks over 60 minutes. Remaining-study and exam-date re-plans first try to keep the same recovery time, then only the tail, then none.
- **30-minute minimum:** capacity and placement use continuous free segments of at least 30 minutes, and automatic moves and remaining-work suggestions follow the same rule. Times confirmed by the learner are kept as entered.
- **5-minute grid:** backend-proposed sessions start and end on 5-minute marks, and topic minutes are rebalanced in 5-minute units. A tie-break prefers less-used dates, which keeps 27 of 42 all-metric passes (28 before; [Testing §3](Testing-Documentation#iteration-5-5-minute-placement-plan-quality)).

# Database Design

There is no database server. Data is kept in shared files on the server and in one JSON snapshot on each device. There are no user accounts or server-side per-user isolation; a device-local plan list is not an access-control boundary.

| Data | Location | Format |
| --- | --- | --- |
| Generated plans (server) | `backend/license_planner/output/study_plan_<timestamp>_<random>.csv`; **(Iter 5)** in production, one directory per device token | CSV `schedule_id,start_date,end_date,topic` |
| Plan metadata (server) **(Iter 4)** | `backend/license_planner/output/<plan>.meta.json` | JSON: `exam_date`, `preparation_start`, `availability_snapshot`; read on every adjustment |
| Plan list (device) | App's private no-backup directory, one file per demo build or live base URL | Versioned JSON snapshot: plan number, creation request, current rows, CSV text, summary, reload state |
| Weekly availability profile | `backend/config/user_availability.json` | `{"weekly_availability": {"monday": [{"start": "18:00", "end": "21:00"}], ...}}` |
| Certifications and topics | `backend/config/certifications.json` | JSON for three live exams. Computer Specialist has eight topics: 스프레드시트 기본, 함수와 데이터 관리, 차트와 분석, 페이지 설정과 인쇄, 매크로 활용, 컴퓨터 시스템 활용, 인터넷 자료 활용, 컴퓨터 시스템 보호 |
| Question bank | `backend/assessment_questionnaire/questions.json` | JSON |

### Schedule row

| Field | Format | Notes |
| --- | --- | --- |
| `schedule_id` | `study-N` or `external-N` | Unique within a plan; unchanged by adjustment |
| `start_date`, `end_date` | `YYYY/MM/DD/HH/MM` | Start included, end excluded |
| `topic` | text | Certification topic for study rows; may be empty for external events |

### Plan identity and updates

- **Identity:** a plan is identified by `schedule_csv_file`, its backend-relative path, which is returned at generation time. Clients treat it as opaque.
- **Update sequence:**
  1. Read the plan under a process lock and compute its digest.
  2. Compare the submitted rows with the file. Order does not matter. On a mismatch, return 409.
  3. Run the agent and tools.
  4. Re-check the digest. If it changed, return 409.
  5. Write to a temporary file in the same directory and `os.replace` it over the original.
- **Limits:** there is no cross-process lock and no idempotency key. The deployed server runs one process, so these are accepted limitations.

# API Design

Base path `/api/v1`. All bodies are JSON (UTF-8). Errors use the shape `{"error": {"code": "...", "message": "..."}}`.

| Method & path | Purpose | Iteration |
| --- | --- | --- |
| `GET /health` | Connectivity check, returns `{"status":"ok"}` | 1 |
| `GET /certifications` | Selectable certifications | 1 |
| `GET /certifications/{id}/questions` | Diagnostic questions, including answer keys for local scoring | 1 |
| `GET /certifications/{id}/reassessment-questions` **(Iter 5)** | Follow-up questions for reassessment during a plan | 5 |
| `GET /availability`, `PUT /availability` | Read or save the weekly availability profile | 1 |
| `POST /study-plans` | Generate and save a plan | 1 (response gained `schedule_csv_file`) |
| `GET /study-plans` | List saved plans, newest first; `?schedule_csv_file=<identifier>` returns one plan (used by the app's reload) | 2 |
| `GET /study-plans/{filename}` | Download a plan CSV | 1 |
| `DELETE /study-plans/{filename}` **(Iter 5)** | Delete one of this device's plans (204) | 5 |
| `POST /schedules/adjust` | Move a missed study session or remove a cancelled external event; **(Iter 4)** `mode: manual` moves one session to a chosen time and `mode: remaining` re-plans all remaining work, both without a model call; **persists to the selected plan** when `schedule_csv_file` is given | 1 (extended in 2 and 4) |

**(Iter 5)** Plan routes require the device token. `POST /schedules/adjust` modes:

| `mode` | Model call | Saves | Use |
| --- | --- | --- | --- |
| `automatic` (default) | yes | yes | Move one missed session (adjustment agent) |
| `manual` | no | yes | Move one session to a chosen time |
| `automatic_preview` | no | no | Suggest a time for one session |
| `remaining_preview` | no | no | Re-place all remaining minutes (remaining re-plan, exam-date change) |
| `batch` | no | yes | Revisioned save of moves, additions, deletions, exam date and availability; stale revision → 409 |
| `remaining` | no | yes | Iteration 4 remaining-work batch (demo-era screen) |
| `reassessment`, `commit: false` | yes | no | Agent preview of new topics; returns signed rows and `preview_token` |
| `reassessment`, `commit: true` | no | yes | Save the signed preview; expired preview → 422 `REASSESSMENT_PREVIEW_EXPIRED` |

### `GET /study-plans`

```json
{"plans": [{
  "schedule_csv_file": "license_planner/output/study_plan_20261017T120000000000+0900_ab12cd34.csv",
  "schedule_csv_url": "/api/v1/study-plans/study_plan_20261017T120000000000+0900_ab12cd34.csv",
  "schedules": [{"schedule_id": "study-1", "start_date": "2026/10/19/18/00", "end_date": "2026/10/19/19/00", "topic": "Functions"}]
}]}
```

### `POST /schedules/adjust`

Request (scheduler branch; study rows require `exam_date`):

```json
{
  "schedule_csv_file": "license_planner/output/study_plan_20261017T120000000000+0900_ab12cd34.csv",
  "schedule_id": "study-1",
  "exam_date": "2026/11/30/09/00",
  "schedules": [{"schedule_id": "study-1", "start_date": "2026/10/19/18/00", "end_date": "2026/10/19/19/00", "topic": "Functions"}],
  "weekly_availability": {"monday": [{"start": "18:00", "end": "21:00"}]}
}
```

Response (200): the same `schedule_csv_file` and `schedule_csv_url`, plus the updated `schedules`, `schedule_csv`, `action` (`rescheduled_study` or `removed_external`), `target_schedule_id`, `agent_summary` and `tool_calls`.

If `schedule_csv_file` is omitted, the legacy non-persistent mode is used: nothing is saved and the file fields are absent. On the scheduler branch, the study-row deadline requirement also applies in this mode. Older clients without `exam_date` are incompatible with this study-adjustment request validation and receive 422. The server uses the supplied date; it is not stored in the CSV or independently authenticated.

### Status codes

| Status / code | Meaning | App behavior |
| --- | --- | --- |
| 422 `INVALID_INPUT` | Invalid fields, duplicate IDs, missing target, unusable availability; scheduler study adjustments also reject a missing `exam_date` | Show a Korean explanation and keep the inputs |
| 422 `NOT_ENOUGH_TIME` | Proven infeasibility before generation, or no deadline-bounded adjustment slot on the scheduler branch | Preserve inputs and existing plan; explain insufficient time before the exam |
| 404 `PLAN_NOT_FOUND` | Plan file missing or pruned | Refresh the list |
| 409 `PLAN_CONFLICT` | Stale snapshot or competing update | Offer 최신 계획 불러오기; never overwrite |
| 500 `STORAGE_ERROR` | Unreadable or malformed plan file | Current Android maps this to a generic server failure with retry; specific storage wording is not implemented |
| 502 / 503 `UPSTREAM_ERROR` | Model provider failure (502) or missing key (503) | Show an error with retry |
| 422 manual-move codes **(Iter 4)** | Time in the past, before the start, after the exam, or overlapping a study session; outside study windows or over a calendar event needs explicit confirmation | Explain and keep the editor open; ask before resending with confirmation |
| 401 `INVALID_DEVICE_TOKEN` / 429 `RATE_LIMITED` **(Iter 5)** | Missing or invalid device token; admission limit reached (`Retry-After` header) | Show the error with retry later |

The scheduler-branch contract is in [backend/FRONTEND_INTEGRATION_GUIDE.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/backend/FRONTEND_INTEGRATION_GUIDE.md). The older `main` baseline must not be assumed to enforce the new study-adjustment deadline.

# Key Design Decisions

| # | Decision | Alternatives considered | Reason |
| --- | --- | --- | --- |
| D1 | The AI decides workload; deterministic code places and validates sessions | Let the model output the final timetable | Model output can violate availability or overlap events. Code guarantees correctness and keeps the plan testable. |
| D2 | Answers are scored on the device; the server receives `assessment_results` and does not re-grade | Server-side grading | Simpler with authored example questions. The endpoint is documented as not secure grading. |
| D3 | **(Iter 2)** Use `schedule_csv_file` from the generation response as the plan identifier | New plan-ID scheme or database | Reuses the existing generation output with no extra storage. The client keeps it opaque, so the format can change later. |
| D4 | **(Iter 2)** The client sends the full displayed schedule, and the server rejects stale snapshots with 409 | Last write wins; send only the failed row | Prevents silently overwriting a newer plan. Lets the server verify the user saw the current version. |
| D5 | **(Iter 2)** Atomic replace with a digest re-check after the agent runs | In-place write | A crash or agent failure never leaves a half-written plan. Concurrent updates in one process cannot both commit. |
| D6 | **(Iter 2; revised in Iter 3)** After an uncertain result, never resend; require an explicit reload of that plan | Automatic retry; automatic reload before retry; idempotency keys | The first request may already be saved. An explicit reload avoids moving the session twice without adding server state, and the user sees why the plan is locked. |
| D7 | **(Iter 2; superseded in Iter 3)** Explicit `--demo` server mode and an `integration` flavor; no automatic fallback | Mock the backend in the app; fall back to demo on errors | Let graders run the HTTP and file flow without a model key. Removed once the backend was deployed: graders use the `liveRelease` APK against the public server. The no-fallback rule is kept. |
| D8 | **(Iter 2)** File-based storage (CSV and JSON) instead of a database | SQLite or a hosted database | Single-user app; files are easy to inspect and reuse with the CLI tools. Kept for the single-process deployment; to be revisited if user accounts are added. |
| D9 | **(Iter 2, P0; merged in PR #4)** Check capacity before calling the model and stop the agent after a successful schedule build | Rely on the model to detect infeasible input | The performance test showed tiny-capacity inputs ended in HTTP 502 after repeated calls. A pre-check is cheaper and gives the user a clear fix. |
| D10 | **(Iter 3)** One shared OpenRouter client; the model is chosen by server configuration (`OPENROUTER_MODEL`) | Call one provider's SDK directly from each agent | Both agents share one request path and error mapping, and the model can change without changing the app or the API contract. Uses only the standard library. |
| D11 | **(Iter 3)** Save the plan list on the device as one atomically replaced JSON snapshot | Keep plans only in memory; import the server's list | Plans must survive closing the app. The server's list lacks the original creation inputs, and each device should see only its own plans. |
| D12 | **(Iter 3)** Deploy behind Nginx on the course server over HTTP; the release APK allows cleartext only to that host | HTTPS with a custom domain; expose the Python server directly | The course server provides HTTP only. Nginx is the only public listener, and limiting cleartext to one host keeps the exception narrow. |
| D13 | **(Iter 3, scheduler branch)** Extend the existing deterministic scheduler; subtract supplied busy intervals before capacity and placement | Import study-planner, PrepFlow or task_scheduler as dependencies | Reuses the Python request/storage contracts and keeps conflict rules testable without a model. External projects supplied ideas only. |
| D14 | **(Iter 3, scheduler branch)** Require the original `exam_date` in study-adjustment requests and bound candidate end times by it | Unbounded continuation; redesign CSV storage | Addresses the 4/14 beyond-exam adjustments found in evaluation with a small contract change. Legacy clients must be updated; persisted server-side deadline metadata remains absent. |
| D15 | **(Iter 3)** Keep one-way export, reported busy-event reading, and planned connected-calendar recovery distinct | Describe all calendar work as synchronization | Export has no persistent event link; reading busy intervals for generation does not implement later calendar-edit recovery. |
| D16 | **(Iter 4)** Code computes topic budgets from diagnostic scores; the model proposes only minutes per date | Stronger prompt instructions | Prompting alone failed T5 (48.4%); the code rule passed T5 at 100% under the same criteria. |
| D17 | **(Iter 4)** Place each topic in contiguous blocks | Spread every topic across every day | The first P10 version made 99.3% of sessions shorter than 15 minutes; blocks reduced this to 37.2%. |
| D18 | **(Iter 4)** Store exam date, start date and study windows in a sidecar file next to the CSV | Change the CSV format | Keeps plan files and IDs unchanged and makes the adjustment deadline server-side. |
| D19 | **(Iter 4)** Manual moves and remaining-work re-planning run without the model | Ask the adjustment agent | The user already chose the time or the rule is fixed; code is faster and checkable. |
| D20 | **(Iter 4)** Study reports stay on the device | Send them to the shared server | The server has no accounts or per-user privacy. |
| D21 | **(Iter 4)** Check calendar conflicts only at plan creation and when the app opens, with the user's consent | Background sync | Needs no background permission and never edits the user's calendar. |
| D22 | **(Iter 5)** Calendar-first UI following the web prototype | Keep the step-by-step Iteration 4 screens | Learners plan around their week; UAT and HE showed that the plan list and adjustment screens hid where sessions went. |
| D23 | **(Iter 5)** Changes that move or re-place sessions are shown as an unsaved calendar preview and saved only by 적용하기 | Save immediately and show the result | UAT cycle 2 testers could not tell what moved (3.7, 3.8); a preview shows it before anything changes. |
| D24 | **(Iter 5)** HTTPS through the school gateway; HTTP/1.1 client | Stay on cleartext HTTP; HTTP/2 | Injected 307/302 responses on the cleartext path broke requests; reused HTTP/2 connections were reset by the gateway. |
| D25 | **(Iter 5)** Per-installation device token and owner-scoped plan directories | User accounts; keep the shared store | Gives each device its own plans and deletion without sign-in. It is not an account: no recovery or transfer. |
| D26 | **(Iter 5)** Revisioned `batch` saves for all confirmed edits | One endpoint per edit type | One validated, atomic save path; stale screens are rejected with 409 instead of overwriting. |
| D27 | **(Iter 5)** Signed reassessment preview, committed without a second model call | Re-run the agent on confirm | The saved plan equals the preview the learner approved. |
| D28 | **(Iter 5)** 30-minute minimum and recovery time in diagnosed plans (P9) | Fill every free minute | The Iteration 4 AI evaluation found 37.2% of sessions under 15 minutes, and plans left no time to catch up after missed study. |
| D29 | **(Iter 5)** Backend-proposed times on a 5-minute grid, with a less-used-date tie-break | 1-minute placement | Times are easier to read and follow; the tie-break keeps plan quality (27 vs. 28 of 42). |
