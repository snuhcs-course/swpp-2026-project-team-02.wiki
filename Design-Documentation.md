<html><head></head><body><h1>Design Documentation</h1>
<blockquote>
<p><strong>Revision history</strong></p>

Version | Date | Changes
-- | -- | --
Iteration 1 | 2026-10-02 | Initial structure (headings)
Iteration 2 | 2026-10-19 | Described the architecture, plan storage, the plan list and adjustment APIs, the integration demo mode, and the Iteration 2 design decisions
Iteration 3 | 2026-11-02 | Updated to iteration-3-pr4-base: OpenRouter model client, plans saved on the device, demo/live variants only (integration variant and --demo server removed), explicit reload after an uncertain adjustment, deployment architecture, and decisions D10–D12. Removed part A and practical-exam content.

</body></html># Design Documentation

> **Revision history**
>
> | Version | Date | Changes |
> | --- | --- | --- |
> | Iteration 1 | 2026-10-02 | Initial structure (headings) |
> | Iteration 2 | 2026-10-19 | Described the architecture, plan storage, the plan list and adjustment APIs, the integration demo mode, and the Iteration 2 design decisions |
> | Iteration 3 | 2026-11-02 | Updated to `iteration-3-pr4-base`: OpenRouter model client, plans saved on the device, `demo`/`live` variants only (integration variant and `--demo` server removed), explicit reload after an uncertain adjustment, deployment architecture, and decisions D10–D12. Removed part A and practical-exam content. |

# Design Overview

This page describes `iteration-3-pr4-base`, the branch that the deployed server and the evaluator APK were built from. `main` has the same app and backend code (PR #4) without the deployment files.

License Planner has three parts:

- **Android app** (Kotlin, Jetpack Compose). Compose screens send user actions to `PlanFormViewModel`, which reads and writes data through repositories and saves the plan list on the device. The `demo` flavor plans on the device; the `live` flavor calls the backend.
- **Python HTTP API** (`/api/v1`, JSON over HTTP). `api_server.py` handles routing, CORS and errors, and `api_service.py` validates requests and converts them to domain objects. It uses four parts:
  - `license_planner/`: the planning agent, its tools and the scheduler
  - `schedule_adjuster/`: the adjustment agent, its tools and the schedule logic
  - `study_plan_store.py`: saved plan CSVs (list, read, atomic replace)
  - `openrouter_client.py`: the shared model client (OpenRouter Responses API)
- **OpenRouter**, called only from the backend over HTTPS. The model is `openai/gpt-6-luna` unless the server sets `OPENROUTER_MODEL`.

**Principle:** the AI agent only *decides* (how much to study per topic and date, which tool to call).
Deterministic Python code *computes and validates*: topic statistics, slot placement, conflict checks and CSV I/O.
Every plan is checked against availability and busy events regardless of what the model returns.

### Deployment

```text
Android (liveRelease APK) --HTTP--> Nginx :80 /api/v1/ --> api_server.py 127.0.0.1:8000 --HTTPS--> OpenRouter
                                    (course CPU server, systemd licenseplanner.service)
```

- Public API: `http://swpp26t02.147-46-242-174.sslip.io/api/v1`. Port 8000 is not exposed.
- The server runs a checkout of `iteration-3-pr4-base`; generated plan CSVs are stored inside that checkout.
- The OpenRouter key exists only in the server's `backend/.env`.
- Setup, update and verification steps are in [`[deploy/README.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-3-pr4-base/deploy/README.md)`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-3-pr4-base/deploy/README.md).

### Main flows

**Plan generation**
1. Select the certification.
2. Enter the preparation and exam dates.
3. Choose a level and answer the diagnostic questions.
4. Set the weekly availability.
5. The app calls `POST /study-plans`.
6. The plan is shown by week and day and saved on the device.

**Plan adjustment**
1. On the home screen, choose **Adjust a plan**.
2. The app shows the plans saved on the device.
3. Select a plan, then select a missed study session.
4. The app calls `POST /schedules/adjust`.
5. The server updates the same file and returns the new rows, which the app displays and saves on the device.

# Frontend Design

**Stack:** Kotlin, Jetpack Compose, Navigation Compose, a single `:app` module, minSdk 26, target SDK 36.

### Architecture (MVVM)

| Layer | Package | Responsibility |
| --- | --- | --- |
| View | `ui/screens`, `ui/components`, `ui/theme` | Stateless Compose screens. They render state and send user events to the ViewModel. |
| ViewModel | `ui/PlanFormViewModel.kt` | Activity-scoped state for the input flow, the plan list and adjustment. The form survives back navigation and rotation; the plan list is also saved on the device and survives process death. |
| Model: domain | `domain/` | Pure Kotlin logic: scoring, validation, plan grouping by week and day, wire date-time format, demo schedule adjuster. |
| Model: data | `data/` | Repositories (`QuestionRepository`, `PlanningRepository`, `AdjustmentRepository`) with live HTTP and demo implementations, JSON DTOs, request mapping, API error mapping, and the device plan store (`LocalPlanStore`, `AtomicFilePlanStore`, `PlanSnapshot`). |

Each build flavor provides its repositories through `FlavorRepositories.kt`. There is no runtime fallback between flavors.

### Screens and navigation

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
| 2 · 구현됨 · 기기 검증 전 | Implemented on `feat/calendar-export` (`11dae93`), not merged to `main`; device check not done yet | Calendar export (E01–E04) |
| 3 · 다음 계획 · 구현 전 | Agreed next scope; not in the app | Calendar interactions (K01–K10), study check-in (P01–P03) |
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

**Adjustment result text (decided):** the adjust response's `agent_summary` is model text that may be in English or contain dates like "11/04 19:00", so the app neither shows nor stores it. The app builds the line itself from the moved row, for example "차트와 분석 · 11월 4일 (수) 19:00 → 11월 27일 (금) 19:30", and shows it in the "계획이 조정됐어요" box (only the new time if the earlier row is unknown). The generation summary (`_build_summary`) is shown as "계획 요약" without an AI tag. No server change is needed. The code change is in commit `d576a00`, which has not been pushed yet; `feat/calendar-export` was branched before it, so `PlanAdjustmentScreen` may conflict when the two are merged.

#### Tier 2: calendar export (implemented, device check pending)

E01 내보내기 진입 (plan screen with "캘린더에 N개 일정 추가") → E02 캘린더 선택 (permission check and request, denied, loading, read failure, no writable calendar, nothing to export) → E03 추가 확인 (separate demo variant) → E04 추가 결과 (adding, partly added, result unknown, cannot add to calendar, cannot export, calendar check failed). E01 also has variants for an adjusted saved plan, a disabled button and a plan with no study sessions.

This is a one-way copy of all study sessions in the current plan, including past ones; existing events are not exported. The user must choose the destination calendar; there is no default. Each export creates new copies, and later adjustments do not change them, so the confirmation text must not suggest syncing, automatic updates or rollback.

#### Tier 3: next plan (not implemented)

- **Calendar interactions (K01–K10):** connect a plan to one writable Android calendar (Calendar Provider; Google Calendar for the first acceptance walkthrough). All upcoming study sessions are linked, the links survive restarts, and a linked event is updated when its session changes. On app open or resume (K03), the app reads calendar changes and lists them (K04). Moved sessions (K05), overlaps (K06), deleted events (K07) and new times (K08) are resolved one by one, and the result is saved (K09) with recovery screens (K10). Other events, including all-day ones, are read only as busy intervals, sent anonymously to the backend, and drawn as 사용 중. Calendar access and event IDs stay on the phone. This needs backend support for confirmed calendar edits, skipped sessions and anonymous busy intervals.
- **Starting edit policies (to be validated):** renaming an event or changing its reminder keeps the user's edit and does not ask anything. Converting an event to all-day or recurring asks on the next app open; the saved study time is kept until the user picks a timed slot or restores the original event.
- **Study check-in (P01–P03):** per-session 다 했어요 / 못 했어요 / 이미 아는 내용이에요. Reporting a missed session and rescheduling it are separate actions. Check-in state is kept separate from calendar and elapsed-time state.

#### Tier 4: long-term vision

The original A–C wireframes (job posting and resume analysis, feasible certifications, practical exam, readiness prediction, reserve days, partial study logs, "plan no longer fits" recovery) are kept for reference only. They are not part of the product; see [Requirements §9.1](Requirements-and-Specifications#91-not-supported).

The wireframe notes state two rules that the implementation keeps:
- **Deterministic edge cases:** all failure and edge-case decisions (such as not enough time or no free slot) are made by deterministic code, not by the AI.
- **Changing the exam date keeps the completed diagnosis.**

### UI state model

```kotlin
sealed interface GenerationState { Idle; Loading; Success(response, isDemo); Failure(error); DemoShortfall(required, available) }
sealed interface AdjustmentState { Idle; Loading; Success(targetScheduleId); Failure(error); DemoNoSlot; Reloading; ReloadFailure(error); Reloaded }
```

- **Errors:** `ApiError` distinguishes invalid input (422), not found (404), conflict (409), upstream (502/503), timeout and network errors. `ErrorMessages.kt` maps each one to a user message.
- **Recovery:** a confirmed failure (422, 500, 502, 503) keeps the plan and selection and offers 다시 시도, which resends the identical request. An uncertain result (timeout, lost connection, unexpected 409, unreadable response) is never resent:
  - The plan keeps its earlier rows and cannot be adjusted until the user taps 최신 계획 불러오기.
  - That button sends `GET /study-plans?schedule_csv_file=<identifier>` and replaces the rows with the server's copy (`Reloading` → `Reloaded`, or `ReloadFailure`).
  - The reload requirement is saved with the plan, so it survives an app restart.
- **Device storage:** the whole plan list is one versioned JSON snapshot, replaced atomically (`AtomicFile`) in the app's private no-backup directory. It is saved after every generation, adjustment and reload, and the next action waits until the save finishes. The `demo` flavor and each live API base URL keep separate lists.
- **Connections:** every request is sent with `Connection: close`, because reusing the socket that the Python server had just closed made an adjustment fail before it reached the server.
- **Duplicate requests:** the adjust button is disabled while a request is in flight, which fixes a bug where the adjustment request was sent twice.

### Build variants

| Variant | Repositories | API base URL | Banner |
| --- | --- | --- | --- |
| `demoDebug` | Local deterministic planner and adjuster | none | "demo" on every screen |
| `liveDebug` | HTTP to a local `api_server.py` | `http://10.0.2.2:8000/api/v1` (Android Emulator → host) | none |
| `liveRelease` | HTTP to the deployed server | Set by the Prod APK workflow (`LIVE_API_BASE_URL`); the evaluator APK uses `http://swpp26t02.147-46-242-174.sslip.io/api/v1` | none |

The base URL can be changed with the Gradle property `licensePlanner.apiBaseUrl`. Debug builds allow cleartext HTTP to local hosts and the deployed host; the release build allows it only to the deployed host. The signed release APK is built by the Prod APK workflow (`.github/workflows/prod-apk.yml`) on pushes to `main` and `iteration-3*`. The Iteration 2 `integration` flavor was removed.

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

### Agent loop

1. The agent receives the request and the tool declarations.
2. The model chooses tool calls, and Python runs each tool and returns the result to the model.
3. The loop ends when the model returns a final answer or the step limit is reached. The adjuster limit is `AGENT_MAX_STEPS = 5`; each model request times out after 45 seconds.
4. The tool trace is returned in `tool_calls` for debugging.

Two Iteration 2 P0 fixes are part of the planner (merged in PR #4):
- **Capacity pre-check:** before calling the model, the planner checks that the available time can give every required topic at least one minute, and otherwise returns HTTP 422 with a `NOT_ENOUGH_TIME` explanation.
- **Early stop:** the agent stops right after `build_study_schedule` succeeds, instead of repeating calls until the step limit.

There is no automatic fallback to another model or to demo data. A missing key returns 503; provider, credit, rate-limit, network and malformed-reply failures return 502 and are not retried.

# Database Design

There is no database server. Data is kept in files on the server and in one JSON snapshot on the device. This suits a single-user app and is easy to inspect.

| Data | Location | Format |
| --- | --- | --- |
| Generated plans (server) | `backend/license_planner/output/study_plan_<timestamp>_<random>.csv` | CSV `schedule_id,start_date,end_date,topic` |
| Plan list (device) | App's private no-backup directory, one file per demo build or live base URL | Versioned JSON snapshot: plan number, creation request, current rows, CSV text, summary, reload state |
| Weekly availability profile | `backend/config/user_availability.json` | `{"weekly_availability": {"monday": [{"start": "18:00", "end": "21:00"}], ...}}` |
| Certifications and topics | `backend/config/certifications.json` | JSON; the topics are 스프레드시트 기본, 함수와 데이터 관리, 차트와 분석 |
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
| `GET /availability`, `PUT /availability` | Read or save the weekly availability profile | 1 |
| `POST /study-plans` | Generate and save a plan | 1 (response gained `schedule_csv_file`) |
| `GET /study-plans` | List saved plans, newest first; `?schedule_csv_file=<identifier>` returns one plan (used by the app's reload) | 2 |
| `GET /study-plans/{filename}` | Download a plan CSV | 1 |
| `POST /schedules/adjust` | Move a missed study session or remove a cancelled external event; **persists to the selected plan** when `schedule_csv_file` is given | 1 (extended in 2) |

### `GET /study-plans`

```json
{"plans": [{
  "schedule_csv_file": "license_planner/output/study_plan_20261017T120000000000+0900_ab12cd34.csv",
  "schedule_csv_url": "/api/v1/study-plans/study_plan_20261017T120000000000+0900_ab12cd34.csv",
  "schedules": [{"schedule_id": "study-1", "start_date": "2026/10/19/18/00", "end_date": "2026/10/19/19/00", "topic": "Functions"}]
}]}
```

### `POST /schedules/adjust`

Request:

```json
{
  "schedule_csv_file": "license_planner/output/study_plan_20261017T120000000000+0900_ab12cd34.csv",
  "schedule_id": "study-1",
  "schedules": [{"schedule_id": "study-1", "start_date": "2026/10/19/18/00", "end_date": "2026/10/19/19/00", "topic": "Functions"}],
  "weekly_availability": {"monday": [{"start": "18:00", "end": "21:00"}]}
}
```

Response (200): the same `schedule_csv_file` and `schedule_csv_url`, plus the updated `schedules`, `schedule_csv`, `action` (`rescheduled_study` or `removed_external`), `target_schedule_id`, `agent_summary` and `tool_calls`.

If `schedule_csv_file` is omitted, the legacy non-persistent mode is used: nothing is saved and the file fields are absent.

### Status codes

| Status / code | Meaning | App behavior |
| --- | --- | --- |
| 422 `INVALID_INPUT` | Invalid fields, duplicate IDs, missing target, unusable availability, or insufficient capacity before generation (`NOT_ENOUGH_TIME`) | Show a Korean explanation and keep the inputs |
| 404 `PLAN_NOT_FOUND` | Plan file missing or pruned | Refresh the list |
| 409 `PLAN_CONFLICT` | Stale snapshot or competing update | Offer 최신 계획 불러오기; never overwrite |
| 500 `STORAGE_ERROR` | Unreadable or malformed plan file | Show a storage error |
| 502 / 503 `UPSTREAM_ERROR` | Model provider failure (502) or missing key (503) | Show an error with retry |

The full contract is in [`[backend/FRONTEND_INTEGRATION_GUIDE.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-3-pr4-base/backend/FRONTEND_INTEGRATION_GUIDE.md)`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-3-pr4-base/backend/FRONTEND_INTEGRATION_GUIDE.md).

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