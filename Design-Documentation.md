# Design Documentation

> **Revision history**
>
> | Version | Date | Changes |
> | --- | --- | --- |
> | Iteration 1 | 2026-10-02 | Initial structure (headings) |
> | Iteration 2 | 2026-10-19 | Described the architecture, plan storage, the plan list and adjustment APIs, the integration demo mode, and the Iteration 2 design decisions |

# Design Overview

License Planner has three parts:

- **Android app** (Kotlin, Jetpack Compose). Compose screens send user actions to `PlanFormViewModel`, which reads and writes data through repositories. The `demo` flavor plans on the device; the `live` and `integration` flavors call the backend.
- **Python HTTP API** (`/api/v1`, JSON over HTTP). `api_server.py` handles routing, CORS and errors, and `api_service.py` validates requests and converts them to domain objects. It uses four parts:
  - `license_planner/`: the Gemini planning agent, its tools and the scheduler
  - `schedule_adjuster/`: the Gemini adjustment agent, its tools and the schedule logic
  - `study_plan_store.py`: saved plan CSVs (list, read, atomic replace)
  - `demo_agents.py`: deterministic agents used with `--demo`, without Gemini
- **Gemini API**, called only from the backend over HTTPS.

**Principle:** the AI agent only *decides* (how much to study per topic and date, which tool to call).
Deterministic Python code *computes and validates*: topic statistics, slot placement, conflict checks and CSV I/O.
Every plan is checked against availability and busy events regardless of what the model returns.

### Main flows (Iteration 2)

**Plan generation**
1. Select the certification.
2. Enter the preparation and exam dates.
3. Choose a level and answer the diagnostic questions.
4. Set the weekly availability.
5. The app calls `POST /study-plans`.
6. The plan is shown by week and day.

**Plan adjustment**
1. On the home screen, choose **Adjust a plan**.
2. The app calls `GET /study-plans` and shows the plan list.
3. Select a plan, then select a missed study session.
4. The app calls `POST /schedules/adjust`.
5. The server updates the same file and returns the new rows, which the app displays.

# Frontend Design

**Stack:** Kotlin, Jetpack Compose, Navigation Compose, a single `:app` module, minSdk 26, target SDK 36.

### Architecture (MVVM)

| Layer | Package | Responsibility |
| --- | --- | --- |
| View | `ui/screens`, `ui/components`, `ui/theme` | Stateless Compose screens. They render state and send user events to the ViewModel. |
| ViewModel | `ui/PlanFormViewModel.kt` | Activity-scoped state for the whole input flow and the session's generated plans. It survives back navigation and rotation, but not process death. |
| Model: domain | `domain/` | Pure Kotlin logic: scoring, validation, plan grouping by week and day, wire date-time format, demo schedule adjuster. |
| Model: data | `data/` | Repositories (`QuestionRepository`, `PlanningRepository`, `AdjustmentRepository`) with live HTTP and demo implementations, JSON DTOs, request mapping, and API error mapping. |

Each build flavor provides its repositories through `FlavorRepositories.kt`. There is no runtime fallback between flavors.

### Screens and navigation

| Route | Screen | Notes |
| --- | --- | --- |
| `home` | HomeScreen | **New in Iteration 2.** Create a plan or adjust a plan. |
| `certification` → `dates` → `level` → `questions` → `results` → `availability` → `generate` → `plan` | Generation flow | Back from `plan` returns to availability. The transient `generate` step is replaced by its result. |
| `shortfall`, `edit-exam-date` | Demo shortfall warning | Shown when the available time cannot hold the required study time. The user can edit the exam date. |
| `plan_list` | PlanListScreen | **New.** Plans generated in this app session. Shows an empty state when there are no plans. |
| `adjust` | PlanAdjustmentScreen | **New.** Shows the sessions of the selected plan, lets the user select one missed study session, and requests the adjustment. |

The home and list screens sit at the bottom of the back stack, so pressing back from either flow returns to home.

### UI design: wireframes vs. implementation

The UI follows the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2005-260) (frame "flow"). They are organized in three parts:
- **A.** Find a certification
- **B.** Diagnosis and plan
- **C.** Daily log and re-planning

The MVP implements part B and a first slice of part C.

| Wireframe | Purpose | Implemented as | Status |
| --- | --- | --- | --- |
| A-01 Goal | Paste job posting / resume, set deadline | none | Planned |
| A-02 Posting vs. resume | AI-extracted required skills vs. resume | none | Planned |
| A-03 Feasible certifications | Certifications that fit the deadline, with exam dates and AI time estimates | `certification` (single fixed choice) | Simplified |
| A-04 컴활 2급 pathway | Written and practical exam stages, target written-exam date | `dates` | Simplified (written exam only) |
| A-04a/b Change exam date | Edit the date without redoing the diagnosis | `edit-exam-date` | Done (demo flavor) |
| B-05 Diagnostic | One question per screen, progress, "아직 모르겠어요" | `level`, `questions` | Done |
| B-06 Results | Topic scores and AI estimate of preparation hours | `results` (topic scores) | Partly done (no AI hour estimate) |
| B-07 Study time | Hours per weekday, spare day, feasibility summary | `availability` | Done (time windows per weekday) |
| B-07a Not enough time | Shortfall warning with "change exam date" / "add study time" | `shortfall` | Demo flavor done; backend capacity pre-check implemented on `feat/iteration2-plan-adjustment` (P0) |
| B-08 Plan | Milestone timeline, this week's sessions with AI tips, calendar export | `plan` (by week and day) | Partly done (no AI tips or calendar export) |
| B-08a Plan no longer fits | Recovery choices when missed work exceeds remaining time | none | Planned |
| C-09 Today | Today's session; done / partly done / missed | `plan_list` → `adjust` (select a missed session) | Simplified (Iteration 2) |
| C-09b Log partial study | Record how long the user studied | none | Planned |
| C-10 Plan updated | Show where missed time moved; confirm, pick another day, or undo | `adjust` result view | Simplified (shows the moved session) |
| C-10a Missed work does not fit | Choices: use a spare day, add time, postpone exam | none | Planned |

The wireframe notes state two rules that the implementation keeps:
- **Deterministic edge cases:** all failure and edge-case decisions (such as not enough time or no free slot) are made by deterministic code, not by the AI.
- **Changing the exam date keeps the completed diagnosis.**

### UI state model

```kotlin
sealed interface GenerationState { Idle; Loading; Success(response, isDemo); Failure(error); DemoShortfall(required, available) }
sealed interface AdjustmentState { Idle; Loading; Success(targetScheduleId); Refreshed; Failure(error); DemoNoSlot }
```

- **Errors:** `ApiError` distinguishes invalid input (422), not found (404), conflict (409), upstream (502/503), timeout and network errors. `ErrorMessages.kt` maps each one to a user message.
- **Recovery:** after a failed or uncertain adjustment, the next attempt first reloads `GET /study-plans`.
  - If the saved rows changed, the app shows the saved plan (state `Refreshed`) and clears the selection without sending a new request.
  - If the rows are unchanged, it retries.
  - If the refresh itself fails, no mutation is sent.
- **Duplicate requests:** the adjust button is disabled while a request is in flight, which fixes a bug where the adjustment request was sent twice.

### Build variants

| Flavor | Repositories | Banner |
| --- | --- | --- |
| `demo` | Local deterministic planner and adjuster | "demo" on every screen |
| `integration` (**new**) | HTTP to `api_server.py --demo` | "HTTP 통합 데모 · AI 아님" |
| `live` | HTTP to `api_server.py` (Gemini) | none |

The API base URL defaults to `http://10.0.2.2:8000/api/v1` (the host machine as seen from the emulator). It can be changed with the Gradle property `licensePlanner.apiBaseUrl`.

# Backend Design

**Stack:** Python 3.14, standard library only (`http.server`, `json`, `csv`, `urllib`), and the Gemini REST API with function calling.

| Module | Responsibility |
| --- | --- |
| `api_server.py` | HTTP server, routing, CORS, request size limit, JSON error bodies. The `--demo` flag selects deterministic agents explicitly; the live server never falls back to them. |
| `api_service.py` | Validates JSON requests, converts them to domain objects, calls the planner or adjuster, and builds responses. |
| `assessment_service.py` | Certification list and question bank. Validates `assessment_results`. |
| `study_plan_store.py` | **New.** Creates, lists, reads and atomically replaces plan CSVs under `license_planner/output/` (or `demo_output/` in demo mode). Keeps the newest 100. |
| `license_planner/` | Planning agent (`agent.py`), tools (`tools.py`: certification profile, exam result analysis, schedule building), and scheduler (`scheduler.py`: places study minutes into windows outside busy periods). |
| `schedule_adjuster/` | Adjustment agent and tools (`inspect_schedule`, `inspect_topic_schedule`, `reschedule_failed_study`, `remove_cancelled_external_schedule`). `schedule_logic.py` finds the new interval; `availability.py` applies weekly windows. |
| `demo_agents.py` | **New.** `DemoPlannerAgent` creates one 30-minute example per topic within the availability. `DemoAdjustmentAgent` calls the same production adjustment tools. |

### Agent loop

1. The agent receives the request and the tool declarations.
2. Gemini chooses tool calls, and Python runs each tool and returns the result to the model.
3. The loop ends when the model returns a final answer or the step limit is reached. The adjuster limit is `AGENT_MAX_STEPS = 5`, with a 45-second Gemini timeout.
4. The tool trace is returned in `tool_calls` for debugging.

**Iteration 2 follow-up (implemented on `feat/iteration2-plan-adjustment`; absent from the `iteration-2-demo` snapshot at `f1cc42e`):**
- **Capacity pre-check:** the planner checks available capacity against the required topics *before* calling Gemini, and returns an explanatory input error.
- **Early stop:** the agent stops right after `build_study_schedule` succeeds. Previously this path could repeat calls until it hit the step limit and then failed.

# Database Design

There is no database server. Data is kept in files, which is enough for a single-user MVP and easy to inspect.

| Data | Location | Format |
| --- | --- | --- |
| Generated plans | `backend/license_planner/output/study_plan_<timestamp>_<random>.csv` (demo: `backend/demo_output/`) | CSV `schedule_id,start_date,end_date,topic` |
| Weekly availability profile | `backend/config/user_availability.json` | `{"weekly_availability": {"monday": [{"start": "18:00", "end": "21:00"}], ...}}` |
| Certifications and topics | `backend/config/certifications.json` | JSON; the MVP topics are 스프레드시트 기본, 함수와 데이터 관리, 차트와 분석 |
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
- **Limits:** there is no cross-process lock and no idempotency key. These are documented limitations of the single-process MVP.

# API Design

Base path `/api/v1`. All bodies are JSON (UTF-8). Errors use the shape `{"error": {"code": "...", "message": "..."}}`.

| Method & path | Purpose | Iteration |
| --- | --- | --- |
| `GET /health` | Connectivity check, returns `{"status":"ok"}` | 1 |
| `GET /certifications` | Selectable certifications | 1 |
| `GET /certifications/{id}/questions` | Diagnostic questions, including answer keys for local scoring | 1 |
| `GET /availability`, `PUT /availability` | Read or save the weekly availability profile | 1 |
| `POST /study-plans` | Generate and save a plan | 1 (response gained `schedule_csv_file`) |
| `GET /study-plans` | **List saved plans**, newest first | **2** |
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
| 422 `INVALID_INPUT` | Invalid fields, duplicate IDs, missing target, unusable availability, or insufficient capacity before generation (P0 implementation is on `feat/iteration2-plan-adjustment`) | Show the reason and keep the inputs |
| 404 `PLAN_NOT_FOUND` | Plan file missing or pruned | Refresh the list |
| 409 `PLAN_CONFLICT` | Stale snapshot or competing update | Reload the plan; never overwrite |
| 500 `STORAGE_ERROR` | Unreadable or malformed plan file | Show a storage error |
| 502 / 503 `UPSTREAM_ERROR` | Gemini failure or missing configuration | Show an error with retry |

The full contract is in [`backend/FRONTEND_INTEGRATION_GUIDE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-2-demo/backend/FRONTEND_INTEGRATION_GUIDE.md).

# Key Design Decisions

| # | Decision | Alternatives considered | Reason |
| --- | --- | --- | --- |
| D1 | The AI decides workload; deterministic code places and validates sessions | Let the model output the final timetable | Model output can violate availability or overlap events. Code guarantees correctness and keeps the plan testable. |
| D2 | Answers are scored on the device; the server receives `assessment_results` and does not re-grade | Server-side grading | Simpler for the MVP with authored example questions. The endpoint is documented as not secure grading. |
| D3 | **(Iter 2)** Use `schedule_csv_file` from the generation response as the plan identifier | New plan-ID scheme or database | Reuses the existing generation output with no extra storage. The client keeps it opaque, so the format can change later. |
| D4 | **(Iter 2)** The client sends the full displayed schedule, and the server rejects stale snapshots with 409 | Last write wins; send only the failed row | Prevents silently overwriting a newer plan. Lets the server verify the user saw the current version. |
| D5 | **(Iter 2)** Atomic replace with a digest re-check after the agent runs | In-place write | A crash or agent failure never leaves a half-written plan. Concurrent updates in one process cannot both commit. |
| D6 | **(Iter 2)** After a timeout, reload before retrying; no automatic resend | Automatic retry; idempotency keys | The first request may already be saved. Reloading avoids moving the session twice without adding server state. |
| D7 | **(Iter 2)** Explicit `--demo` server mode and an `integration` flavor; no automatic fallback | Mock the backend in the app; fall back to demo on errors | Graders can run the real HTTP and file flow without a Gemini key. The banner makes clear the output is not AI, and live errors are never hidden. |
| D8 | **(Iter 2)** File-based storage (CSV and JSON) instead of a database | SQLite or a hosted database | Single-user MVP; files are easy to inspect and reuse with the CLI tools. To be revisited with user accounts and deployment. |
| D9 | **(Iter 2, P0; implemented on `feat/iteration2-plan-adjustment`)** Check capacity before calling the model and stop the agent after a successful schedule build | Rely on the model to detect infeasible input | The performance test showed tiny-capacity inputs ended in HTTP 502 after repeated calls. A pre-check is cheaper and gives the user a clear fix. The follow-up implementation is not part of the `iteration-2-demo` snapshot at `f1cc42e`. |
