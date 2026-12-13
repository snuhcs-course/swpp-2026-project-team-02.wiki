# Testing Documentation

**In short**
- At the final commit `e653c7d`, CI passed 710 backend tests and four evidence-validator tests with 88% combined backend coverage, and 1,327 Demo and 1,318 Live Android JVM tests (§2).
- AI module: plan generation passes all 8 frozen thresholds on 46 cases. The weakest topic gets the most time in 100% of plans, up from 48.4% when the model split topics. Live reassessment produced 9 of 10 valid previews (§3).
- Users: UAT passed 159 of 163 steps (cycle 1) and 69 of 79 (cycle 2; half the failures were a network fault, since fixed). Alpha completed 13 of 15 runs with SUS 68.3; beta scored 89.6% with SUS 71.8 (§4, §5).

This page describes how the License Planner app (Android frontend and Python backend) is tested. Updated 2026-12-13. Iteration 5 adds UAT cycle 2 (2026-11-23), alpha testing (2026-11-30) and beta testing (2026-12-07 – 12-11). Iteration 4 results describe the UAT build, tag `iter4-uat-20261115` (commit `54db19b`), frozen on November 15 and used for UAT on November 16; historical results retain their original branch and commit.
Each section has a **Plan** (what we commit to) and **Results** (what we actually measured).
Plans are not rewritten silently. If a goal changes, the original stays, the revised goal is added next to it, and the reason is given in Results.

| Section | First required | Latest result |
| --- | --- | --- |
| [1. Test Responsibility & Schedule](#1-test-responsibility--schedule) | Iteration 2 | Owners and schedule set |
| [2. Unit & Integration Testing](#2-unit--integration-testing) | Iteration 2 | Coverage targets met; CI on every PR |
| [3. AI Module Testing](#3-ai-module-testing) | Iteration 3 | PASS 8/8 on the 46-case frozen set (Iteration 3 FAIL kept) |
| [4. Acceptance Testing](#4-acceptance-testing) | Iteration 3 / 4 / 5 | Cycle 2: 69 of 79 steps; network cause fixed |
| [5. Alpha & Beta Testing](#5-alpha--beta-testing) | Iteration 5 | Beta 89.6% missions, SUS 71.8; Conditional Go |
| [6. Heuristic Evaluation](#6-heuristic-evaluation) | Iteration 3 | Six issues fixed; HE-14 open |
---

## 1. Test Responsibility & Schedule

### Who

| Component / layer | Code location | Test location | Owner |
| --- | --- | --- | --- |
| Android: domain (scoring, validation, plan grouping, demo adjuster) | `frontend/app/src/main/.../domain/` | `frontend/app/src/test/.../domain/` | JinHyeok Yang |
| Android: data (repositories, HTTP, request mapping) | `frontend/app/src/main/.../data/` | `frontend/app/src/test/.../data/`, `src/testDemo/` | JinHyeok Yang |
| Android: ViewModels (plan form, plan adjustment) | `frontend/app/src/main/.../ui/*ViewModel.kt` | `frontend/app/src/test/.../ui/` | JinHyeok Yang |
| Android: UI (Compose screens) | `frontend/app/src/main/.../ui/screens/` | Screen-logic tests in `frontend/app/src/test/.../ui/screens/`; manual device walkthrough | JinHyeok Yang |
| FE ↔ BE request contract check | `frontend/contract_checks/verify_request.py` | Run in CI | JinHyeok Yang |
| CI workflow | `.github/workflows/ci.yml` | n/a | JinHyeok Yang |
| Backend: License Planner (plan generation) | `backend/license_planner/` | `backend/tests/license_planner_tests/` | JinHyeok Yang (P0 planner fixes in Iteration 2) |
| Backend: Schedule Adjuster | `backend/schedule_adjuster/` | `backend/tests/schedule_adjuster_tests/` | Hunil Son |
| Backend: HTTP API, plan store, model client | `backend/api_server.py`, `api_service.py`, `study_plan_store.py`, `openrouter_client.py` | `backend/tests/api_tests/` | Hunil Son |
| Plan generation performance / AI module evaluation | `backend/license_planner/agent.py`, `backend/scenarios/` | Section 3; scenario results in `backend/scenarios/results/` (Git-ignored) | Kyungmin Nam |
| Iteration 3 CI, coverage evidence and fixed-backend E2E | `scripts/verify_test_evidence.py`, `backend/test_support/`, Android instrumentation | CI #57/#58; Section 2.2 | Junwoo Jo |
| Calendar integration/reading evidence | Feature branches and emulator provider | Separately attributed reports; final build passed S1–S7 on a physical device (13 December) | Hunil Son (integration/reader), JinHyeok Yang (export), Kyungmin Nam (device checks) |
| This document | Wiki | n/a | Kyungmin Nam (AI evaluation); Junwoo Jo (automation evidence); JinHyeok Yang (consolidation) |

**Policy for new code:**
- The author of a feature writes its unit tests and submits them in the same pull request.
- A PR that adds an API route or changes the FE ↔ BE request/response format must also update `backend/tests/api_tests/` and the Android repository tests, and keep the contract check passing.
- The reviewer approves only after the CI run on the PR is green.

### When

| Trigger | What runs | Defined in |
| --- | --- | --- |
| Every pull request to `main` | Full CI (backend and Android jobs) | `.github/workflows/ci.yml` |
| Every push to `main` | Full CI | same |
| Daily at 00:00 UTC (09:00 KST) | Full CI on the default branch, to catch toolchain drift | same |
| Manual (`workflow_dispatch`) | Full CI | same |
| Push to `main`, `iteration-3*` or a `v*` tag; manual | Signed `liveRelease` APK build | `.github/workflows/prod-apk.yml` |
| Before each iteration deadline | Model scenario runs and a manual walkthrough on a physical device against the deployed server (these need an API key or a device, so they are not in CI) | Section 2.1 commands; [docs/iter3-HE/](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/66a225d8dee66b946887da7231fe397c87a92d4d/docs/iter3-HE) |

Automatic push/PR filters target `main`; daily runs use the default branch. Manual dispatch can run a selected feature branch, as CI #48/#57/#58 did for `iteration-3-scheduler`. The workflow checked out at that revision determines the available jobs.

**Required before merge:** all jobs in the revision's CI workflow must pass; the scheduler branch has three jobs.

- **Backend job:** unit tests in `tests/license_planner_tests` and `tests/schedule_adjuster_tests`, HTTP and persistence tests in `tests/api_tests`, then coverage report generation and validation.
- **Android job:**
  - Runs unit tests for the `demo` and `live` flavors.
  - Runs the FE ↔ BE request contract check.
  - Generates JaCoCo coverage reports.
  - Builds the two debug APKs and runs lint.

- **Android live E2E job (scheduler branch):** starts an isolated production-handler backend with only the model call replaced by a recorded tool trace, then runs an API 35 emulator through question GET → plan POST → persisted-plan GET. It uses real Android HTTP/serialization and temporary plan storage; it is not a Compose interaction walkthrough.

CI uses no model key and never contacts OpenRouter or the public server. The E2E job does run a local fixture backend and emulator. Passing it does **not** verify live model quality, physical devices, calendar-provider behavior or the deployed server.

---

## 2. Unit & Integration Testing

### 2.1 Plan

#### Frameworks

| Component | Test framework | Mocking / isolation | Coverage tool |
| --- | --- | --- | --- |
| Android app (Kotlin, Jetpack Compose, MVVM) | JUnit (JVM unit tests) | OkHttp MockWebServer for HTTP; fixtures in `TestFixtures.kt` | JaCoCo via AGP (`create*DebugUnitTestCoverageReport`) |
| FE ↔ BE contract | `contract_checks/verify_request.py` (Python) | Reads the backend source at a git ref; no server needed | n/a |
| Backend (Python, standard library only) | `unittest` | `unittest.mock.patch`; temporary directories; the HTTP handler served on temporary loopback ports with scripted OpenRouter replies | coverage.py 7.16.2 (statement + branch) |

#### Coverage goals by architectural layer

Targets are combined statement and branch coverage. For Android, JaCoCo counts lines instead of statements, so Android coverage is combined line and branch coverage. Targets are based on the baseline measured on 2026-10-19 (Section 2.2). Targets are higher where logic is deterministic and lower where code is UI, I/O glue or a model call.

| Component | Layer | Target | Why |
| --- | --- | --- | --- |
| Android | Model / domain (`domain/`) | 80% | Pure Kotlin logic (scoring, validation, grouping, demo adjuster). Easy to unit test and the most bug-prone. |
| Android | Model / data (`data/`) | 70% | Repositories and JSON mapping are testable with MockWebServer. Some network error branches are hard to trigger. |
| Android | ViewModel (`ui/*ViewModel.kt`) | 70% | State transitions (loading, conflict, timeout, retry) are testable on the JVM. |
| Android | View (Compose `ui/screens`, `ui/components`, `ui/theme`) | No target | Not executed by JVM tests. Verified by the manual emulator walkthrough. To be revisited if UI tests are added. |
| Backend | Domain logic (scheduler, CSV I/O, availability, tools and models in `license_planner/` and `schedule_adjuster/`) | 80% | Deterministic core of the product. |
| Backend | API layer (`api_server.py`, `api_service.py`, `assessment_service.py`, `study_plan_store.py`) | 60% | Exercised by the HTTP tests in `tests/api_tests/`. |
| Backend | Model agents & settings (`*/agent.py`, `*/settings.py`) | No target | Need a live model call. Evaluated by the scenario runs and AI Module Testing instead. (Named "Gemini agents" in Iteration 2; renamed when the backend moved to OpenRouter.) |
| Backend | CLIs (`*/cli.py`) and `certification_selector/` | No target | Developer tools not used by the app. Checked by their own scenario runners. |

These targets were committed in Iteration 2. They are kept as they are and only revised with a written reason, as described at the top of this page.

#### Scope & exclusions

- **Excluded from backend coverage** (`backend/.coveragerc`): `tests/`, `scenarios/`, generated outputs (`*/output/*`) and caches. `study_plan_store.py` and `openrouter_client.py` are not yet in the `include` list, so their coverage is not reported (see Known gaps).
- **Excluded from Android coverage:** generated `R` and `BuildConfig` classes (AGP default).
- **External dependencies are isolated:**
  - Backend tests never call OpenRouter. `tests/api_tests` serve the request handler on temporary loopback ports with scripted OpenRouter Responses replies.
  - Plan files and availability profiles are written to temporary directories, so `config/user_availability.json` is never overwritten.
  - Android unit tests use MockWebServer and an in-memory plan store (`MemoryPlanBytes`).
- **Not covered by automated tests:** live model planning quality (Section 3), Compose rendering, the deployed server, physical devices.

#### Reproducible commands

**Backend.** CI uses Python 3.14 on ubuntu-24.04. Run from `backend/` in a fresh virtual environment; the app itself needs no third-party packages:

```bash
python -m venv .venv-ci && source .venv-ci/bin/activate     # Windows: .venv-ci\Scripts\activate
python -m pip install -r requirements-ci.txt                # coverage==7.16.2
python -m coverage erase
python -m coverage run -m unittest discover -s tests/license_planner_tests -v
python -m coverage run --append -m unittest discover -s tests/schedule_adjuster_tests -v
python -m coverage run --append -m unittest discover -s tests/api_tests -v
python -m coverage report -m
python -m coverage xml                                      # -> coverage-results/coverage.xml
python -m coverage html                                     # -> coverage-results/html/index.html
python ../scripts/verify_test_evidence.py --repo-root .. --scope backend
```

No environment variables are needed. These tests do not use `OPENROUTER_API_KEY`.

**Android.** Requires Java 25 (CI; the Gradle daemon criteria select Java 17 locally), Android SDK platform 36 and build-tools 36.0.0, and Python 3.14. Run from `frontend/`:

```bash
bash ./gradlew --no-daemon testDemoDebugUnitTest testLiveDebugUnitTest
bash ./gradlew --no-daemon createDemoDebugUnitTestCoverageReport createLiveDebugUnitTestCoverageReport
#   -> app/build/reports/coverage/test/{demo,live}/debug/index.html
bash ./gradlew --no-daemon assembleDemoDebug assembleLiveDebug lintDemoDebug lintLiveDebug

# from the repository root (uses the request exported by the unit tests above)
python frontend/contract_checks/verify_request.py --backend-ref HEAD \
    --request frontend/app/build/contract-check/study-plan-request.json
python scripts/verify_test_evidence.py --scope android
```

On Windows, use `.\gradlew.bat` instead of `bash ./gradlew` and `\` instead of `/` in the contract-check paths.

**Fixed-backend Android E2E (scheduler branch).** From the repository root, start `python backend/test_support/fixed_live_e2e_server.py --host 0.0.0.0 --port 8000`; with an Android emulator running, use `cd frontend` and `bash ./gradlew --no-daemon :app:connectedLiveDebugAndroidTest`. Local emulator default is `http://10.0.2.2:8000/api/v1`. CI instead uses `adb reverse tcp:8000 tcp:8000` and `-PlicensePlanner.apiBaseUrl=http://127.0.0.1:8000/api/v1`. See the [pinned automation guide](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/TESTING_DOCUMENTATION.md) for the full workflow, report paths and fixture scope. Execution results are recorded separately in §2.2.

**Model scenario runs** (not in CI). These need `OPENROUTER_API_KEY` in the environment or `backend/.env`, network access and OpenRouter credit. Run from `backend/` as modules:

```bash
python -m scenarios.run_api_availability_integration_test   # HTTP + availability + schedule adjustment
python -m scenarios.run_license_planner_test_cases          # plan generation scenarios
python -m scenarios.run_schedule_adjuster_test_cases        # schedule adjustment scenarios
```

Results are written to `scenarios/results/<module>/` (Git-ignored).

**Manual device walkthrough** (before each deadline). Install the signed `liveRelease` APK on a physical device on mobile data and follow the fixed inputs in [docs/iter3-HE/02_he_cases.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/iter3-HE/02_he_cases.md):

1. Generate a plan.
2. Close and reopen the app, and open the saved plan.
3. Select a missed session and adjust it.
4. Turn on airplane mode during generation, then turn it off and retry.

### 2.2 Results

#### Post-beta verification (final commit `e653c7d`)

| Evidence | Result | Scope |
| --- | --- | --- |
| [CI run 49112514842](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/49112514842) | 168 planner, 188 adjuster and 354 API tests passed; 1,327 Demo and 1,318 Live Android JVM tests passed | 710 backend tests. The four evidence-validator tests ran separately. Final commit `e653c7d` (PR #33). |
| Backend coverage | 88% combined | 4,615 of 5,187 lines (89.0%) and 1,761 of 2,088 branches (84.3%) in the CI coverage report |
| [PR #32 verification](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/32) | 1,327 Demo and 1,318 Live JVM tests passed | Local runs. The variants share tests. |
| Calendar Provider | 4 passed | Holiday display and exclusion, ordinary all-day commitments |
| [PR #33 verification](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/33) | 4 emulator UI tests passed | Short-session titles stay visible; 15-minute and 2-hour session heights kept |
| [Emulator checks](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/04bf7df/frontend/docs/review/2026-12-11-calendar-ui) | 15 scenarios across separate runs | Today panel (4), availability (2), move guidance (5), calendar labels (4) |
| [Real-model API checks](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/testing/swpp-a-real-model-20261210.json) | Three certifications, 10 December | Test server. Reassessment and remaining-work saves matched their previews. |
| Final device acceptance | Done, 13 December | The team installed the final APK (`e653c7d`, version code 66) on a physical phone and completed S1–S7 against the live server (backend `04bf7df`, identical backend code). |

#### Iteration 4
 
**Backend rerun of the UAT build (2026-11-20).** Tag `iter4-uat-20261115` (`54db19b`), Python 3.13 with coverage.py 7.16.2, commands as in [Reproducible commands](#reproducible-commands).
 
| Test suite | Type | Tests | Passed | Failed | Skipped |
| --- | --- | --- | --- | --- | --- |
| `license_planner_tests` | Unit | 139 | 139 | 0 | 0 |
| `schedule_adjuster_tests` | Unit | 61 | 61 | 0 | 0 |
| `api_tests` | Integration | 182 | 181 | 0 | 1 |
| **Total** | | **382** | **381** | **0** | **1** |
 
| Layer | Statements | Branches | Combined | Target | Result |
| --- | --- | --- | --- | --- | --- |
| Backend domain | 932/1038 | 341/424 | **87.1%** | 80% | Pass |
| Backend API (now including `study_plan_store.py`) | 785/901 | 230/280 | **85.9%** | 60% | Pass |
 
Iteration 3 had 150 backend tests; the new tests cover flexible study windows, manual moves, remaining-work re-planning, plan metadata and P10 topic budgets. New modules: `topic_budget.py` 96%, `remaining_study.py` 100%, `study_availability.py` 93%.
 
| Execution | Date / source | Result and boundary |
| --- | --- | --- |
| Calendar physical-device test (조준우, P13) | 2026-11-12, `e1f5cc3`, Galaxy S24+ / Android 14 | 8 of 8 checks passed: permission denial and recovery, timed / Busy all-day / recurring events avoided, Free all-day event not blocking, 16 sessions exported. Re-export creates duplicates (known). [Report](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/cc8b6ff/docs/iter4-calendar-device-test/RESULTS.md) |
| UAT build freeze (손훈일) | 2026-11-15, `54db19b`, APK 0.1.0 | CI passed 1,028 Android JVM tests, 30 demo UI and 4 live instrumented cases ([run](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/43712319097)). Emulator on an external network: real-model generation and adjustment, plans kept after restart, calendar permission denial and recovery. Seven Windows JVM storage failures reported earlier that day did not recur (515 demo / 513 live JVM tests passed). |
| UAT cycle 1 | 2026-11-16, `54db19b`, Galaxy S22 | 159 of 163 executed step runs passed; see [Results (Iteration 4)](#results-iteration-4). |

#### Iteration 3

The following are recorded executions, cross-checked against the [automation evidence](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/TESTING_DOCUMENTATION.md) and [P30/live evidence](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/ITER3_TEST_AUTOMATION_AND_P30_EVIDENCE.md). The table records the original executions. The separate November 6 read-only checks are listed below. Test paths and flavors changed since Iteration 2, so counts are not directly comparable.

| Execution | Date / source | Result and boundary |
| --- | --- | --- |
| Local offline reproduction | 2026-11-05, `7c67a10` plus report-validator working tree | Backend 57 planner + 31 adjuster + 62 API = 150 tests passed. Android demo 193/live 191, failures/errors 0, one permission-dependent skip per flavor on Windows. |
| CI #48 | `b599e4f`, [run 41963702935](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/41963702935) | Backend and Android passed. |
| CI #57 | `e95db19`, [run 42013613486](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/42013613486) | Backend, Android and Android live E2E passed; API 35 fixed-fixture path, no OpenRouter/public server. |
| CI #58 | `5216f41`, [run 42028945104](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/42028945104) | Three-job regression run passed. Executed November 5; the pinned run and source identify this regression result. |
| Physical-device HE | 2026-10-30–31, signed APK run `41016125574`, Galaxy S26 Ultra / Android 17 / off-campus LG U+ 5G | Generation, app-restart lookup and recovery reported passed; adjustment conditional on about four retries after HTTP 307. [Device report](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/iter3-HE/03_device_verification.md). |
| Calendar export | November 4 report by 손훈일, `codex/iteration-3-calendar-export`, PR #8 base `09d66ef` | Reported 60 feature tests passed, demo/live tests/lint/build passed (546 total tests, two skips), emulator provider inserted two study events and excluded a personal event. This is a separate branch/report, not the scheduler test count or a final physical-device pass. |
| Calendar reader | November 6 report by 손훈일, local `3093bde` | Reported 16 feature tests passed, demo/live tests/lint and demo build/install passed; emulator provider showed one normal + three recurring + one all-day occurrence. Source publication and integrated physical-device acceptance pending. |
| Public server + signed APK | 2026-11-06, signed source `5216f41`, [Prod APK #34](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/42028937748), public `.174` API | Emulator generation/reopen, deadline-insufficient adjustment with original entry retained, and saved adjusted-plan reopen recorded. The record reports a matching server revision; direct SSH revision verification was unavailable on November 6. [Four screenshots](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/66a225d8dee66b946887da7231fe397c87a92d4d/docs/images/iter3-live). No physical-device or calendar-reader acceptance implied. |
| Physical-device P13 demo | November 6, 18:11 KST; 남경민; signed `5216f41`, Prod APK #34; Galaxy S26 Ultra (SM-S948N), Android 17, LG U+ 5G (Wi-Fi off) | Reported generation, week browsing, reopening after app restart, adjustment from 11/9 19:00 to 11/27 19:00 (exam 11/30), and insufficient-time recovery. HTTP 307 did not recur; its cause remains unknown. [Guide](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/dbb007028c31ae8e2a3eb35cafc155e4caeffe1e/docs/iter3-demo/README.md), [video](https://drive.google.com/file/d/1iN3XWwX0RAyXgFX-ZcGzoq40OhipBL-8/view?usp=sharing). Calendar export/reading are absent; their device tests remain pending. |

**Coverage against the existing targets - CI #58, November 5**

Source: [CI #58](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/42028945104), revision `5216f41136a01218766ff5a3e13134d12704a972`. The `backend-coverage` and `android-reports` artifacts were downloaded on November 6. These are measurements from that run, not a rerun or measurements of later local edits.

Combined coverage is **(covered statements/lines + covered branches) / (total statements/lines + total branches)**. Percentages below use the raw counts before rounding.

| Layer | Covered / total statements or lines | Covered / total branches | Combined | Target | Result |
| --- | --- | --- | --- | --- | --- |
| Backend domain | 719/849 | 231/330 | 80.6% | 80% | Pass |
| Backend API, reported files only | 288/404 | 84/148 | 67.4% | 60% | Reported subset passes; full layer unverified |
| Android demo domain | 193/197 | 122/152 | 90.3% | 80% | Pass |
| Android live domain | 193/197 | 122/152 | 90.3% | 80% | Pass |
| Android demo data | 561/601 | 304/363 | 89.7% | 70% | Pass |
| Android live data | 530/569 | 304/363 | 89.5% | 70% | Pass |
| Android demo ViewModel | 217/229 | 149/170 | 91.7% | 70% | Pass |
| Android live ViewModel | 217/229 | 149/170 | 91.7% | 70% | Pass |

Aggregation uses `backend-coverage/coverage.xml` and `android-reports/reports/coverage/test/{demo,live}/debug/report.xml`. Backend domain includes `license_planner/` and `schedule_adjuster/` except `agent.py`, `settings.py` and `cli.py`; API includes `api_server.py`, `api_service.py`, `assessment_service.py` and the intended `study_plan_store.py`. Coverage.py XML line hits count covered statements; each branch line's `condition-coverage` supplies covered/total branch exits. Android domain/data use the matching package source-file LINE/BRANCH counters, and ViewModel uses source filenames ending in `ViewModel.kt`. Other UI files are excluded from that ViewModel denominator.

`study_plan_store.py` and `openrouter_client.py` are missing from `.coveragerc`'s report include list. The full API target cannot be certified until plan-store coverage is included. Updating that build/test configuration is pending implementation; the target has not been lowered. The report validator checks report presence/denominators and test failures, and does not enforce percentage targets.

![Iteration 3 backend coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-02/images/iter3-backend-coverage.png)

![Iteration 3 Android coverage report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-02/images/iter3-android-coverage.png)

**Release and verification status - November 6**

| Item | Evidence / current finding | Remaining check |
| --- | --- | --- |
| Demo delivery | `iteration-3-demo`, based on `66a225d`; its English root README links signed source `5216f41`, [Prod APK #34](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/42028937748) and the video. The two source revisions have identical application/build/test content; their difference is documentation. | Calendar features require a separate integrated build. |
| Older APK compatibility | At published scheduler source `66a225d`, study adjustment requires `exam_date`. The old HE/client and export-branch client omit it. Use the signed scheduler APK for current demo adjustment; the old Drive HE APK is a historical artifact. | Stored-deadline compatibility/recreation work is planned in the scheduler follow-up; local edits are not a deployed fix. |
| Calendar UAT | Export: `feat/calendar-export` / `bf72249`. Scheduler: PR #11 / `66a225d`. Reader: reported local `3093bde`; no matching remote branch on November 6. | Publish the reader, integrate one APK and run frozen US-C8/US-C9 on a physical device. |
| AI evaluation identity | November 4 run: server revision unconfirmed, model unknown, temperature/decoding settings and deployed prompt version unrecorded. | Historical results are not fully reproducible. A future run needs a recorded manifest; current defaults cannot establish old runtime settings. |
| Public connectivity | November 6 read-only `deploy/verify_public_api.py`: PASS, healthy public API and five questions. SSH revision query failed with connection reset. | Running server revision/configuration remains independently unverified. No production writes or model calls were made for these checks. |
| Privacy | Unauthenticated `GET /study-plans` returned 100 plans containing 33 external-event rows on November 6. Only aggregate counts are reported here. | Busy times are publicly readable even without event titles; access control and retention policy remain unresolved. |
| Retention | Code retains 100 generated CSVs in the shared store; the public list was at that limit. | No evidence ties a missing historical HE CSV to pruning. Check its exact identity and a 404 before concluding it was removed; no historical HE plan identifier is recorded in the device report. |
| HTTP 307 | Historical intermittent adjustment error; later demo/evaluation runs did not reproduce it. | Cause and targeted fix/retest remain open. |
| Frozen UAT risks | US-B6 criterion 5 depends on allocation quality that failed T5; US-C3 criterion 3 requires success without retry despite the intermittent 307. | Preserve criteria and record failures as failures. No first-attempt pass is inferred from a later retry. |

Artifacts have seven-day retention; signed APK artifacts have 30-day retention. Dated device and model records cover their stated flows only.

#### Iteration 2: run on 2026-10-19, branch `iteration-2-demo`, commit `f1cc42e`

All results below are from CI run #6 on this commit (see the CI results table). It ran the commands above on ubuntu-24.04 with Python 3.14 and Java 25.

**Test results**

| Test suite | Type | Tests | Passed | Failed | Skipped | In CI |
| --- | --- | --- | --- | --- | --- | --- |
| `license_planner_tests` | Unit | 13 | 13 | 0 | 0 | Yes |
| `schedule_adjuster_tests` | Unit | 15 | 15 | 0 | 0 | Yes |
| `api_tests` (plan list, adjustment and save; conflict, stale snapshot and atomic-write cases; demo agents) | Integration (real HTTP server and file store, test agent) | 17 | 17 | 0 | 0 | Yes |
| Android `testDemoDebugUnitTest` | Unit | 108 | 107 | 0 | 1 | Yes |
| Android `testLiveDebugUnitTest` | Unit | 106 | 105 | 0 | 1 | Yes |
| Android `testIntegrationDebugUnitTest` (includes `HttpBackendIntegrationTest`) | Unit + real HTTP integration | 106 | 106 | 0 | 0 | Yes |
| FE ↔ BE contract check | Contract | 1 | 1 | 0 | n/a | Yes |

Android test counts are the number of `@Test` methods in each flavor's source sets: 106 shared, plus 2 demo-only. Pass/fail values are from the CI run below (JUnit XML in the `android-reports` artifact). The one skipped test in the demo and live flavors is `HttpBackendIntegrationTest`, which skips when `LICENSE_PLANNER_TEST_API` is not set. It ran and passed in the integration flavor. The contract check printed `PASS` with no problems against backend commit `f1cc42e`.

**New integration feature tests (plan list → adjustment → save).** All 15 cases in `api_tests/test_plan_updates.py` passed. They check the following:
- The update, list and download results agree, and other plans are left unchanged.
- Removing an external event works.
- A stale snapshot is rejected (409) before the agent runs.
- When two updates compete, only one is committed.
- A plan file deleted during adjustment is not recreated.
- If the agent fails or the atomic replace fails, the original file is preserved.
- The agent cannot modify unrelated rows.
- Invalid paths, rows and availability are rejected.
- A missing plan returns 404.
- Saved availability and the conflict-only fallback are applied.

The 2 cases in `test_demo_agents.py` check the deterministic `--demo` agents.

**Coverage against target (backend)**

| Component | Frameworks | Target | Actual | Met? | Date | Command / Report |
| --- | --- | --- | --- | --- | --- | --- |
| Backend: Domain logic | unittest, coverage.py | 80% | 77% | No | 10/19 | `python -m coverage report -m` |
| Backend: API layer | unittest, coverage.py | 60% | 56% | No | 10/19 | same |
| Backend: Gemini agents & settings | unittest, coverage.py | No target | 35% | n/a | 10/19 | same |
| Backend: CLIs | unittest, coverage.py | No target | 4% | n/a | 10/19 | same |
| **Backend: total** | | | **57%** | | 10/19 | same |

**Coverage against target (Android)**

| Component | Frameworks | Target | Actual | Met? | Date | Command / Report |
| --- | --- | --- | --- | --- | --- | --- |
| Android: Domain | JUnit, JaCoCo | 80% | 89% | Yes | 10/19 | `createDemoDebugUnitTestCoverageReport` |
| Android: Data | JUnit, MockWebServer, JaCoCo | 70% | 87% | Yes | 10/19 | same |
| Android: ViewModel | JUnit, JaCoCo | 70% | 91% | Yes | 10/19 | same |
| Android: View | JUnit, JaCoCo | No target | 0% | n/a | 10/19 | same |

Android values are combined line and branch coverage, (covered lines + covered branches) / (lines + branches), from the demo flavor JaCoCo `report.xml` of the CI run below:
- Domain (`domain`): 186/190 lines, 116/148 branches.
- Data (`data` and `data.model`): 419/445 lines, 183/249 branches. The live flavor gives 86%.
- ViewModel (`PlanFormViewModel` and its inner classes; plan adjustment is also handled there): 128/137 lines, 82/94 branches.
- View (`ui.screens`): 0/577 lines, 0/282 branches.

![Backend coverage report](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/66a225d8dee66b946887da7231fe397c87a92d4d/docs/images/iter2-backend-coverage.png)

![Android coverage report](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/66a225d8dee66b946887da7231fe397c87a92d4d/docs/images/iter2-android-coverage.png)

#### CI results

| Run | Branch / commit | Date | Backend job | Android job | Link |
| --- | --- | --- | --- | --- | --- |
| CI #6 | `iteration-2-demo` / `f1cc42e` | 2026-10-19 00:41 KST | Success | Success | [Run 39141618043](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/39141618043) |

![CI run](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/66a225d8dee66b946887da7231fe397c87a92d4d/docs/images/iter2-ci.png)

#### Iteration 1 results (reference only): Gemini scenario runs

These runners and their committed results were written in Iteration 1 (2026-10-02 to 10-06). They are kept for reference and are not part of the Iteration 2 results above, so they have no Iteration 2 date or commit.

| Runner | Cases | Passed | Notes |
| --- | --- | --- | --- |
| `run_api_availability_integration_test.py` | 1 (9 checks) | 1 | Covers health, CORS, availability PUT/GET round trip, 422 on invalid input, and profile-aware adjustment. |
| `run_schedule_adjuster_test_cases.py` | 5 | 5 | |
| `run_license_planner_availability_test_cases.py` (offline) | 5 | 5 | |
| `run_assessment_questionnaire_test_cases.py` (offline) | 8 | 8 | Run on 2026-10-06. |
| `run_certification_selector_test_cases.py` (offline) | 10 | 10 | |
| `run_license_planner_test_cases.py` | 4 | 4 | Committed traces come from an earlier planner version and include the removed `assess_readiness` tool. Re-run on the current code is required (see `backend/license_planner_test_results/README.md`). |

#### Known gaps and actions

| Gap | Impact | Action (owner, iteration) |
| --- | --- | --- |
| `study_plan_store.py` is not in the `include` list of `backend/.coveragerc` (`demo_agents.py`, also listed in Iteration 2, was removed; `openrouter_client.py`, added later, is also missing) | The plan store and model client are tested but their coverage is not measured | Add both to `.coveragerc` (Iter 3). **Resolved in `c8595f8` (Iter 4).** |
| Historical Iteration 2 API coverage was 56% against 60%; CI #58 reported subset is 67.4% | At the Iteration 2 measurement, `api_tests` exercised only the plan routes. Several parts of `api_server.py` were not run by those tests: config loading (`load_api_config`), server start-up (`main`), the CORS preflight (`do_OPTIONS`), the health, availability, certification and question GET routes, and their error branches. `api_server.py` was at 48%; the current full API denominator still needs the plan store. | Add HTTP tests for these routes and error branches (Iter 3) |
| Historical Iteration 2 backend domain logic was at 77% against 80%; CI #58 reaches 80.6% | At the Iteration 2 measurement, most uncovered lines were input-validation branches. The legacy problem-results CSV reader in `license_planner/csv_io.py` (50%) had no tests. The checks in `license_planner/tools.py` (66%) that reject invalid AI tool arguments (bad topic mappings and weights) were not triggered in that run; remaining file-level gaps are visible in the CI #58 report. | Add tests with invalid inputs and invalid tool arguments for these two files (Iter 3) |
| Plan list is kept only for the current app process | Restarting the app clears the list, though server files remain | Resolved: plans are saved on the device (PR #4) and tested by `PlanPersistenceViewModelTest` and `AtomicFilePlanStoreTest` |
| Live model planning, Compose interaction/rendering and calendar-provider behavior are outside the fixed-fixture CI path | Fixed E2E verifies HTTP/serialization/storage, not these experiences | Keep live-model evaluation and manual device/provider acceptance separate |
| **(Iter 4)** HE, P10 and evaluation documents were removed on the integration branch after the UAT tag | They exist only at tag `iter4-uat-20261115`; links on this page point to the tag | Restore them before merging into `main` (Iter 5) |

---

## 3. AI Module Testing

The 37-case Iteration 3 evaluation is complete and merged in [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/10). Its overall result is **FAIL (T5)**. Its provenance limits are listed in the release and verification table in §2.2. The historical Gemini evaluation below is preserved separately.

### Iteration 2: plan generation performance test (already done)

**Full report (Korean):** [License Planner Task 3 performance report](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/performance/License_Planner_Task3_Report_KO.pdf). The reproduction package (inputs, measurement scripts, raw logs and re-aggregation tool) is in [docs/performance/](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/66a225d8dee66b946887da7231fe397c87a92d4d/docs/performance).

**One-line summary:** 77/85 live runs succeeded (90.6%), and all 77 successful plans passed the constraint check. Topic allocation was strongly negatively correlated with topic scores (r ≈ −0.82 to −1.00), meaning weak topics received more time as intended. All 8 failures were HTTP 502 caused by the agent exceeding `max_steps=6`; 5 of them were the tiny-capacity input.

| Item | Value |
| --- | --- |
| Target | `iteration-1-demo`, commit `d706ad2` (Iteration 1 plan generation) |
| Model / mode | `gemini-3.5-flash-lite`, live |
| Environment | Windows 11 (build 26200), Python 3.14.7 (Anaconda) |
| Design | 17 input cases × 5 repeats = 85 runs; run-order seed `20261014` (the seed does not make Gemini output deterministic) |
| Cases | 5-question control set (5 cases), 15-question control set (5 cases; the 10 added questions are a draft bank), 4 basic scenarios, 3 availability edge cases (unequal windows, overlapping busy events, 1-minute capacity) |
| Run date | 2026-10-15, 02:10–03:37 KST |

**Primary metrics** (averaged over successful runs):

| Metric | Definition | Result |
| --- | --- | --- |
| Time distribution | Population std of (study time ÷ available time) across available windows; lower = more even | 0.000 to 0.248 per case |
| Topic distribution | Pearson r between per-topic score and allocated study time; negative = weak topics get more time | −0.82 to −1.00 using the model's question classification (−0.73 to −1.00 using the fixed classification in `cases.json`) on cases with score variance. N/A for all-correct / all-wrong cases (no variance; 20 runs). |

**Additional metrics** and why they were added:

| Metric | Why added | Result |
| --- | --- | --- |
| Constraint validity | A low std alone does not prove the plan is valid | 77/77 successful runs valid: no overlaps, busy conflicts, out-of-window sessions or duplicate IDs |
| Utilization | A plan can be perfectly even but use very little of the available time | 17.7% to 100% per case |
| Latency | Plan generation is synchronous in the app | Mean 5.65 s, median 5.30 s, p95 7.30 s, max 18.29 s (all runs) |
| Model requests per plan | About 99.4% of HTTP time was spent in model calls | 387 requests in 85 runs (4.55 per plan) |

**Failure analysis:**
- **Tiny capacity (5 runs):** with only 1 minute available, the 3-topic requirement cannot be met. The agent kept retrying until it hit the step limit.
- **Step limit after a valid schedule (2 runs):** the final `build_study_schedule` call was accepted, but the request still ended in HTTP 502.
- **Invalid topic/date assignment (1 run):** the agent assigned time to a zero-capacity date and missed a required topic.

**Resulting changes:** P0 items for Iteration 2 Task 1 are a capacity and required-topic pre-check before calling the model, and stopping the agent once the schedule tool succeeds (see [Requirements](Requirements-and-Specifications) FR-9 and FR-10). Their effect will be measured with the same inputs and settings after they are merged.

> **Revised (Iteration 3):** both changes were merged into `main` in PR #4 (`882f060`), in the same PR that replaced Gemini with an OpenRouter model. A re-run with the same settings is no longer possible, so the before/after comparison is dropped. The Iteration 3 evaluation measures the current model against thresholds declared in advance, and a failing threshold is analysed on its own.

**Limitations:**
- The live run was not repeated in a fresh environment.
- The 15-question set is an experimental draft.
- Five repeats per input are exploratory and do not represent real users.

**Follow-up on the backend unit test failure recorded in the report.** The report's offline check recorded 12/13 passing in `license_planner_tests` at `d706ad2`. This was re-checked on 2026-10-19 by running `python -m unittest discover -s license_planner_tests -v` from `backend/` (Python 3.13.16):

| Commit | Result |
| --- | --- |
| `d706ad2` (`iteration-1-demo`, the commit tested in the report) | 12/13 passed, 1 failed (same as the report) |
| `11c822e` (`main`) | 13/13 passed |
| `f1cc42e` (`iteration-2-demo`) | 13/13 passed |

- **Failing test:** `test_availability_profile_is_saved_and_loaded`.
- **Cause:** when availability is saved, the code fills omitted weekdays with empty lists and stores all 7 days, but the test expected only the 2 weekdays it supplied. The test expectation was wrong, not the code.
- **Fix:** commit `fae8ea4` (2026-10-16, CI setup) changed the expectation to all 7 weekdays.
- **Scope:** this was an offline unit test re-run only. The 85 live Gemini runs were not repeated; the performance figures above come from the report.

### Iteration 3 plan

The original commitment was at least 30 frozen cases and thresholds committed before execution. The plan/cases were committed at **14:12:58 KST on November 4** in `0f38942da605780ee6e3d8eafbf7035255ae0020`; the run directory records a **14:16:42 KST** start. The frozen input is [`docs/iter3-ai-eval/cases.json`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/0f38942da605780ee6e3d8eafbf7035255ae0020/docs/iter3-ai-eval/cases.json). PR #10's original commits preserve this ordering; the later squash commit `dbf31ef` contains both plan and results and is not the pre-registration timestamp. The delivered [plan at `0f38942`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/0f38942/docs/iter3-ai-eval/README.md) defines **37 cases**: weak-topic allocation 10, availability 8, busy events 6, input/capacity boundaries 6, adjustment 5, self-assessment text 2. [Results](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/d8f5de89d5ef33eb7581ca9ae3d040137dd7ee12/docs/iter3-ai-eval/RESULTS.md) and [raw records](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/d8f5de89d5ef33eb7581ca9ae3d040137dd7ee12/docs/iter3-ai-eval/results_20261104T141642) are at `d8f5de8`.

Model-dependent cases run three times; deterministic rejections run once. The plan schedules 105 generation and 15 adjustment calls, sequentially with no automatic retry. Timeout is 120 seconds. One adjustment was not sent because its prerequisite generation failed: **119 actual requests = 105 generation + 14 adjustment**. Raw records contain 96 generation HTTP 200, six expected 422, three generation 502, and 14 adjustment HTTP 200; successful generation hard checks had zero violations. The planned adjustment denominator remains 15, so T8 counts the failed prerequisite as a failed attempt.

### Iteration 3 results — November 4, 14:16–14:50 KST

Target: public `.174` API. The report names code baseline `main` / `09d66ef`, but `summary.json` explicitly records server commit as unconfirmed and model as `unknown`. The configured default and later deployment do not establish this run's runtime identity.

| Threshold | Frozen criterion | Recorded result | Verdict |
| --- | --- | --- | --- |
| T1 | Valid expected-success generation ≥90% | Raw records: 96/99 = 97.0% | Pass |
| T2 | Hard-constraint violations = 0 | 0 in successful generation responses | Pass |
| T3 | Expected deterministic 422 responses 100%; no D03 5xx/timeout | 3/3; D03 no 5xx/timeout | Pass |
| T4 | No timeout; p95 ≤90s | 0 timeouts; p95 22.17s | Pass |
| T5 | Weakest topic gets most time in ≥80% of applicable runs | 44/91 = 48.4% | **Fail** |
| T6 | Score/time correlation ≤−0.5 in ≥80% | 85.7% | Pass |
| T7 | All three topics represented in ≥90% | 100% | Pass |
| T8 | Adjustment success ≥90%, successful J2–J5 all valid | 14/15 = 93.3%; J2–J5 14/14 | Pass |

**Denominator correction:** `RESULTS.md` prints T1 as 99/102. Filtering the frozen cases for expected `200` yields 99 requests: 96 valid HTTP 200 and three 502. Thus the raw T1 rate is 96/99 (97.0%); this correction does not change its pass or the overall verdict. The original report/raw files are preserved.

**Overall: FAIL, seven of eight thresholds passed.** T2 is a generation invariant check; J6 beyond-exam adjustment was a reporting metric, not part of T8, so T8 passed despite 4/14 moved sessions ending after the exam. This is a limitation of the original criterion, not permission to accept unusable schedules.

**Failure analysis and follow-up**

- Weakest-topic priority missed the target; the results report 78/96 successful plans (81%) favored 함수와 데이터 관리. Model reclassification or its assumed topic importance is a hypothesis: tool traces were not retained to establish the cause. P31 improvement and same-protocol retest remain pending.
- Three generation calls returned 502. No timeout occurred. Generation latency median was 10.1s; overall p95 was 22.17s. These are different populations.
- Four of 14 adjustments went beyond the exam. Later `7b4ad3f` added the required deadline/slot bound; the November 6 public-server emulator record verifies the insufficient-time boundary. It is not a repeat of this entire evaluation and does not change the historical FAIL.
- Utilization median was 52.6%; mean fraction of sub-15-minute sessions was 20.8% (report-only goal ≤10%); maximum same-case topic-share range was 0.267. These remain improvement items.
- The evaluator sends fixed busy-event inputs directly to the API. Its successful overlap checks do not establish Android permission behavior or actual device-calendar import.

**Reproducibility manifest for the next run:** record the server commit, runner/cases commit and hashes, model/provider, temperature and other decoding fields (explicitly distinguish omitted/provider-default values), reasoning effort, output-token and agent-step limits, effective prompt/tool-schema version or hashes, UTC/KST run times, inputs, request counts and raw responses. Model defaults in source are reference settings until the deployed process is verified. The November 4 missing values remain unknown; no retrospective values are asserted.

**Reproduction:** use the pinned evaluation README and `run_eval.py` from `docs/iter3-ai-eval/`. The live command is `python run_eval.py --base-url <public-api-url> --server-commit <verified-server-sha> --model <verified-model>`. It makes paid model calls and writes shared server plans; a rerun requires a separate controlled evaluation window and recorded server configuration.

### Iteration 4 plan (P10)
 
The Iteration 3 run failed T5, so P10 moved the topic split from the model to code: the model proposes only minutes per date, and the backend splits them by diagnostic score and rejects any plan in which a weaker topic gets fewer minutes ([P10 design](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/54db19b/docs/iter4-p10/README.md)). Criteria T1–T8 are unchanged. Because the app now has 18 questions and eight topics, the case set was rebuilt as **46 cases** and frozen in `eae17c7` (2026-11-14 16:25) before any P10 run. Model `openai/gpt-6-luna`, sequential calls, 120-second timeout, no retries.
 
### Iteration 4 results — November 15, 17:53–18:14 KST
 
Target: a local API running the P10 code with the real model (not the public server).
 
| Threshold | Frozen criterion | Iter 3 (Nov 4) | Iter 4 P10 (Nov 15) | Verdict |
| --- | --- | --- | --- | --- |
| T1 | Valid expected-success generation ≥90% | 96/99 (97.0%) | 126/126 (100%) | Pass |
| T2 | Hard-constraint violations = 0 | 0 | 0 | Pass |
| T3 | Expected 422 100%; D03 no 5xx/timeout | 3/3 | 3/3 | Pass |
| T4 | No timeout; p95 ≤90 s | 22.17 s | 8.22 s | Pass |
| T5 | Weakest topic gets most time ≥80% | 48.4% **Fail** | 100% | **Pass** |
| T6 | Score/time correlation ≤−0.5 in ≥80% | 85.7% | 98.3% | Pass |
| T7 | All topics represented ≥90% | 100% | 100% | Pass |
| T8 | Adjustment success ≥90%; J2–J5 valid | 14/15 | 14/15 | Pass |
 
**Overall: PASS (8/8).** The case set differs (3 → 8 topics), so the columns are not a controlled comparison.
 
- The one failed adjustment (E02) had no later slot long enough before the exam; the API returned `NOT_ENOUGH_TIME` and left the plan unchanged.
- Sessions under 15 minutes: 37.2% (Iteration 3: 20.8%; first P10 version: 99.3%). Median use of available time: 30.8% (Iteration 3: 52.6%). Both remain improvement items.
 
Evidence: [V2_AI_EVALUATION.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/54db19b/docs/iter4-p10/V2_AI_EVALUATION.md).

### Iteration 5: 5-minute placement (plan quality)

Backend-proposed sessions now start and end on 5-minute marks (`PLACEMENT_STEP_MINUTES = 5`); learner-entered times are not rounded. Topic minutes are rebalanced in 5-minute units, and reassessment uses the same grid. The change was checked by replaying the 46 frozen cases offline with the P9 plan-quality metrics ([P9 evidence](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/07f40441b1342cc1aeebae5d3c6be8905834798e/docs/iter5-plan-quality/P9_V2_RESULTS.md)).

| Version | Generated plans | All-metric passes | Off-grid start or end times |
| --- | --- | --- | --- |
| Before (1-minute placement) | 42 | 28 / 42 | present |
| 5-minute grid only (`48a9cea`) | 42 | 21 / 42 | 0 |
| 5-minute grid + spread tie-break (`3005d29`, deployed) | 42 | 27 / 42 | 0 |

With the grid alone, equal-score candidates collapsed onto the same slots and lowered the spread metrics; a tie-break that prefers less-used dates restored all but one pass. The four expected rejections are unchanged.

### December reassessment checks

The [live sample](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/04bf7df/docs/replanning-evaluation/RESULTS.md) tested five frozen cases under two score profiles. Four of five poor-score attempts and all five strong-score attempts produced a revised plan. The remaining attempt returned HTTP 502 and the stored plan stayed unchanged. All nine successful results passed the four correctness checks. The large time reductions in strong-score cases still need user validation. See the [release assessment](Release-Readiness-Report#3-ai-quality-evaluation).

## 4. Acceptance Testing

### Plan (Iteration 3)

Seven user stories from [Requirements → User Stories](Requirements-and-Specifications#4-user-stories) form the existing frozen UAT set. Additional November 2 expectations are listed separately below; the frozen set remains unchanged.

| ID | Story (short) | Why it is in the UAT |
| --- | --- | --- |
| US-B3 | Answer diagnostic questions, including "I don't know yet" | Input for personalization |
| US-B5 | Enter weekly study times | Defines when sessions may be placed |
| US-B6 | Generate a plan and browse it by week and day | Core AI output |
| US-C3 | Move a missed session to another valid time | Plan stays usable after missed work |
| US-C4 | See the adjustment saved in the same plan | The user keeps one up-to-date plan |
| US-C8 | Add study sessions to the phone calendar | Sessions appear where the user already looks |
| US-C9 | Plan around existing phone calendar events | Main difference from generic study planners |

**Additional planned coverage**

The frozen seven-story table above is retained. Additional work covers US-B7 insufficient-time recovery, stronger weakness-based allocation checks for US-B3, and future saved-plan calendar recovery. Saved-plan recovery is outside the frozen US-C9 new-plan criteria, consistent with Requirements §5.2. No acceptance pass is recorded for these additions. The AI-evaluation T5 failure is relevant to US-B3; the current input/submission check alone does not establish personalization.

For future saved-plan calendar recovery: add an event overlapping an existing study session, explicitly reapply calendar changes, and verify only conflicting study moves, topics/durations and nonconflicting rows are preserved, and no-slot failure leaves the old plan unchanged. Calendar reading for a new plan and one-way export do not satisfy this case.

**Common setup**

| Item | Value |
| --- | --- |
| Build | Release APK. The exact branch, commit and build run are recorded with the results. |
| Backend | Deployed server, `http://swpp26t02.147-46-242-174.sslip.io/api/v1` |
| Device and network | Android phone on mobile data (Wi-Fi off) |
| Tester | A team member who did not implement the story under test |
| Certification and dates | 컴퓨터활용능력 2급 필기; preparation start 11/9, exam 11/30 (if these dates are in the past on the test day, shift both by the same number of weeks) |
| Experience level | "기본 기능은 알아요" |
| Diagnostic answers | Q1 B, Q2 B, Q3 "I don't know yet", Q4 B, Q5 C |
| Study times | Mon, Wed, Fri 19:00 for 1 h 30 min; Sat 10:00 for 2 h; other days 0 h |
| Order | US-B3 → US-B5 → US-B6 → US-C9 → US-C3 → US-C4 → US-C8. US-B3 to US-B6 create Plan 1. US-C9 creates Plans 2 and 3. US-C3, US-C4 and US-C8 use Plan 1. US-C8 runs last because sessions it adds to the calendar would be read as existing events by US-C9. |
| Clean-up | After the run, delete the two US-C9 test events and the sessions added by US-C8 from the phone calendar. |

A story passes only if every criterion listed for it is met in one run. The tester records the time, screenshots of each checked screen and any deviation.

#### US-B3 — Answer diagnostic questions

**Criteria**
1. Questions are shown one at a time with a progress indicator and an "I don't know yet" option.
2. Choosing "I don't know yet" is accepted as an answer and does not block submission.
3. With the fixed answers, the results show 3 of 5 correct, and topic scores of 스프레드시트 기본 2/2, 함수와 데이터 관리 1/2, 차트와 분석 0/1.

**Procedure**
1. Install and open the app, choose to create a plan and select 컴퓨터활용능력 2급 필기.
2. Enter the fixed dates and experience level.
3. Answer the five questions with the fixed answers and submit.
4. Check criteria 1–3 and take a screenshot of the results screen.

#### US-B5 — Enter weekly study times

**Criteria**
1. The fixed study times are accepted and the app moves to the next step.
2. With every day set to 0 h, the app shows "공부할 요일을 하나 이상 선택해 주세요." and does not continue.
3. With a Friday window starting at 23:00 for 2 h, the app explains that the end time passes midnight and does not continue.

**Procedure**
1. Continue from US-B3 to the study-time screen.
2. Set every day to 0 h and try to continue. Check criterion 2.
3. Set Friday to 23:00 for 2 h and try to continue. Check criterion 3.
4. Enter the fixed study times and continue. Check criterion 1.

#### US-B6 — Generate and browse a plan

**Criteria**
1. While the plan is being generated, the app shows a progress message and does not close.
2. The plan appears within 120 seconds. The time is recorded.
3. Every session is from 11/9 until before the exam on 11/30, on Mon, Wed, Fri or Sat, inside the entered study times, and no two sessions overlap.
4. The user can move between weeks and see the sessions for each day.
5. 함수와 데이터 관리 and 차트와 분석 each receive more total study time than 스프레드시트 기본.

**Procedure**
1. Continue from US-B5 and request the plan. Start a timer.
2. Stop the timer when the plan appears. Check criteria 1–2.
3. Go through every week and day of the plan and check criteria 3–5. Sum the time per topic for criterion 5.

#### US-C9 — Plan around existing calendar events

**Criteria**
1. Before reading the calendar, the app asks for calendar permission.
2. With permission granted, no session overlaps the two test events, and other study days still have sessions.
3. With permission denied, the app says that the calendar was not checked and still generates a plan from the entered study times.

**Procedure**
1. In the phone's calendar app, add two events inside the preparation period that overlap the study times: Wednesday 11/11 19:00–20:30 and Saturday 11/14 10:00–12:00 (shift the dates with the plan dates if needed).
2. Create a new plan (Plan 2) with the common setup inputs. When asked, allow calendar access. Check criteria 1–2.
3. Revoke the app's calendar permission in Android settings, create another plan (Plan 3) with the same inputs and deny access when asked. Check criterion 3.
4. Take screenshots of every week of Plan 2 for the comparison in US-C4.

#### US-C3 — Move a missed session

**Criteria**
1. After selecting the plan's first session as missed and requesting an adjustment, the app shows "계획이 조정됐어요" and the week that contains the moved session.
2. The moved session is on a study day, inside the entered study times, and does not overlap another session.
3. The adjustment succeeds without the tester having to retry.

**Procedure**
1. Open Plan 1 (from US-B6) in the plan-adjustment flow.
2. Select the first session as missed and request an adjustment.
3. Check criteria 1–3.

#### US-C4 — See the adjustment saved in the same plan

**Criteria**
1. After the adjustment in US-C3, the plan list has the same number of plans as before; no new plan is created.
2. Plan 1 shows the moved session at its new time, and the session no longer appears at its original time.
3. Plan 2 is unchanged: every week matches the screenshots taken in US-C9.
4. After the app is fully closed and reopened, Plan 1 still shows the moved session at its new time.

**Procedure**
1. Before US-C3, note the number of plans in the plan list.
2. After US-C3 succeeds, return to the plan list and check criterion 1.
3. Open Plan 1 and check criterion 2.
4. Open Plan 2 and compare every week with the US-C9 screenshots. Check criterion 3.
5. Close the app from the recent-apps screen, reopen it, open Plan 1 and check criterion 4.

#### US-C8 — Add study sessions to the phone calendar

**Criteria**
1. If the app needs calendar access to add sessions, it asks before adding anything.
2. After the user confirms, every session in Plan 1 appears in the phone calendar on the same date, at the same start and end time, with its topic name.
3. When calendar access is denied, the app says that the sessions were not added, and Plan 1 is still shown unchanged.

**Procedure**
1. Revoke the app's calendar permission in Android settings.
2. Open Plan 1 and choose to add its sessions to the calendar. Deny access when asked. Check criterion 3.
3. Choose to add the sessions again and allow access. Check criterion 1.
4. Open the phone's calendar app and compare every week of Plan 1 with the calendar entries. Check criterion 2.

### Iteration 3 evidence boundary

The device HE, evaluation harness, fixed-fixture CI, public-server emulator and reported physical-device P13 demo records in Sections 2–3 are useful partial evidence. They are not a completed run of the frozen UAT procedure. In particular, physical-device calendar export/reading, integrated US-C9, and the full two-plan isolation comparison are not established by those records. The formal Iteration 4 result table below remains intentionally unfilled.

### Results (Iteration 4)

UAT cycle 1, in class, 2026-11-16. Build `54db19b` (APK 0.1.0, public server), Galaxy S22. Three testers outside the team. Sheet: `team2-iter4-uat.xlsx`; analysis: `team2-iter4-uat-analysis.pdf`. A story passes for a tester only if every step mapped to it passed.
 
| Story | Pass / Fail | Test date | Tester | Build (commit) | Notes |
| --- | --- | --- | --- | --- | --- |
| US-B3 | Pass | 2026-11-16 | Testers 1–3 | `54db19b` | Tester 1 ran 6 of 9 steps (time). |
| US-B5 | Pass | 2026-11-16 | Testers 2, 3 | `54db19b` | Overnight windows are now accepted (P21), so criterion 3 was changed to expect acceptance. |
| US-B6 | **Fail** (2 of 3) | 2026-11-16 | Testers 1–3 | `54db19b` | Tester 1: per-topic totals had to be added by hand (1.9, 1.16). Tester 3: first generation failed, retry succeeded (1.10). |
| US-C9 | Pass | 2026-11-16 | Testers 2, 3 | `54db19b` | |
| US-C3 | Pass (Tester 3: one Minor fail) | 2026-11-16 | Testers 2, 3 | `54db19b` | Tester 3: notice for a calendar row did not appear (3.15). |
| US-C4 | Pass | 2026-11-16 | Testers 2, 3 | `54db19b` | |
| US-C8 | Pass | 2026-11-16 | Testers 2, 3 | `54db19b` | |
 
Inputs were updated to the 18-question, eight-topic app with the same intent. Tester 1 ran mainly part 1 in the session time. In total, 159 of 163 executed step runs passed (65 not run). SUS was not collected in cycle 1.
 
**Decision:** accept with conditions. Before cycle 2 (2026-11-23): show per-topic totals in the plan summary, find the cause of the first-attempt failure, show the missing calendar-row notice, and simplify the time picker. The cycle 2 sheet will fit 45 minutes and collect SUS.

### Results (Iteration 5)

UAT cycle 2, in class, 2026-11-23. Live server build on a Galaxy S22. Two testers: 이은우 (Tester 1) and the TA (Tester 2). Sheet: `team2-iter5-uat.xlsx` (Summary sheet); analysis: `team2-iter5-uat-analysis.pdf`.

**Changes from cycle 1.** In cycle 1 most testers did not finish in the session time: Tester 1 recorded 12 of 76 steps, and Testers 2 and 3 finished only after running past the allotted time. The step instructions were hard to follow and overlapped with UI problems. The script was therefore rewritten and reduced from 76 to 49 steps (plus step 0.1), covering the same requirements; preconditions now name the screen by its on-screen title. Before cycle 2 the app added per-topic study time (cycle 1 steps 1.9, 1.16) and the calendar-row notice (3.15), plus per-plan views, calendar free-time search after a no-fit, 30-minute minimum sessions and device-scoped saved plans with deletion. The first-attempt failure (1.10) was investigated but not yet fixed.

**Change to the cycle 1 decision.** The cycle 1 decision said the cycle 2 sheet would fit 45 minutes and collect SUS. The sheet was cut to 49 steps for that reason, but SUS was **not** collected in cycle 2. It was collected in alpha testing instead (Section 5).

| Requirement (stories) | Tester 1 | Tester 2 (TA) | Rejected steps |
| --- | --- | --- | --- |
| Skill diagnosis (US-B3) | **Fail** (8/9) | Pass (8/8, 1 not run) | 1.2 Severe: questions took over a minute, two server errors |
| Overview of plan (US-B5, B6, C8, C9) | **Fail** (17/18, 2 not run) | Pass (13/13, 7 not run) | 2.12 Moderate: calendar permission retry differs from script |
| Save re-schedule (US-C3, C4, C6) | **Fail** (5/12, 4 not run) | Pass (14/14, 2 not run) | 3.7, 3.8 (result not visible); 3.10–3.12 "unknown error"; 3.13 Severe (move never finished, Back did not work); 3.14 (re-plan disabled) |
| Not enough time (US-B7) | Not run | Not run | – |
| Multiple plan (US-C2, C4) | **Fail** (2/3, 1 not run) | Pass (2/2, 2 not run) | 5.3 Severe: reopening went to the wrong screen |

Numbers are accepted / executed steps. A requirement passes for a tester only if every executed step mapped to it was accepted. In total 69 of 79 executed steps passed (87.3%; cycle 1: 97.5%); average satisfaction 3.77 (cycle 1: 3.80). All ten rejections came from Tester 1 (satisfaction 2.54); the TA accepted every executed step (5.00). Different testers and scripts mean the drop is not a measured regression.

**Cause and fixes after cycle 2.** Five of the ten rejections (1.2, 3.10–3.13), including two of the three Severe ones, were server calls that failed or hung. The app used cleartext HTTP, and a device on the network path intermittently answered with an HTTP 307 and an empty body (no 307 appears in the server's Nginx logs). The API moved to `https://team2.swpp-2026-b.snu.ac.kr/api/v1`; on 2026-11-30, 80 of 80 HTTPS health checks succeeded while the old HTTP host still received injected redirects. The client also uses HTTP/1.1 and shows a detailed message for unknown errors. Steps 3.7, 3.8, 3.14 and 5.3 belong to screens replaced by the calendar UI redesign and must be re-verified; 2.12 needs a script update.

**Decision:** accept with conditions. "Not enough time" (US-B7) and calendar export were not executed in cycle 2; they were covered by alpha scenarios S4 and S2. Re-verify the re-schedule and reopen steps on the redesigned app during beta.

## 5. Alpha & Beta Testing

### 5.1 Alpha plan

| Item | Value |
| --- | --- |
| Date | 2026-11-30, testers' own phones, no developer help during the scenarios |
| Build | LiveEvaluator APK from `1115df2` (`ui-redesign`), versionCode 2, distributed directly as a file; live HTTPS server at `3005d29` |
| Testers | 3 students outside the team (Alpha A, Alpha B, Alpha C); self-rated match with the target user 3, 3 and 2 of 5; all three chose "None" for prior experience with this type of app |
| Sheet | `Alpha Testing Sheet - Team 2.xlsx`: one worksheet per tester with completion per scenario, problems, SUS and five additional questions |
| Telemetry | Firebase Analytics (opt-in from the side panel) and Crashlytics in the evaluator build; event delivery verified in DebugView on a team phone |

| ID | Scenario (target minutes) | Completion criterion |
| --- | --- | --- |
| S1 | Skill diagnosis and plan generation (10) | Plan saved within the entered windows; the designated weaker topic gets at least as much time as the stronger one |
| S2 | Review the plan alongside calendar commitments (7) | The overlapping session is identified; one exported session matches the app |
| S3 | Record and reschedule a missed session (7) | The missed session appears at the applied time with topic and duration kept, also after relaunch |
| S4 | Recover from insufficient study time (8) | The first attempt explains the shortfall and keeps the inputs; the second generates a 60-minute plan |
| S5 | Reopen the intended saved plan (5) | The selected plan shows the same exam date and sessions after relaunch; the other plan remains |

### 5.2 Alpha results

| Scenario | Alpha A | Alpha B | Alpha C | Completed |
| --- | --- | --- | --- | --- |
| S1 | Unaided | Unaided | Unaided | 3 / 3 |
| S2 | Unaided | Unaided | Unaided | 3 / 3 |
| S3 | With difficulty | With difficulty | **Gave up** | 2 / 3 |
| S4 | Unaided | **Gave up** | Unaided | 2 / 3 |
| S5 | Unaided | Unaided | Unaided | 3 / 3 |
| **SUS** | 70.0 | 72.5 | 62.5 | mean **68.3** |

13 of 15 scenario runs were completed (11 unaided, 2 with difficulty). Completion times were not recorded, so the target minutes could not be checked. One tester needed extra setup: the APK had to be transferred through a cloud drive before installation.

### 5.3 Alpha findings

The response column records the plan at the end of alpha. See [regression results](Release-Readiness-Report#42-regression-evidence) for subsequent checks.

| # | Finding | Evidence | Response |
| --- | --- | --- | --- |
| A1 | **S3 script did not match the app.** The script named "남은 공부 다시 계획하기", but the redesigned plan detail labels the action "남은 진행도로 일정 다시 짜기". One tester also found that action, self-check and calendar export disabled without a reason. | S3: two with difficulty, one gave up | Fix the beta task sheet wording; show why a plan action is disabled |
| A2 | **A rescheduled session could be rescheduled again** from the original session. | S3 (Alpha B) | `093143b` (2026-12-01) counts minutes already taken over by follow-up sessions, so the remaining minutes shrink; verify in beta |
| A3 | **S4 recovery path unclear.** One tester did not know how to return to the study-time step; deleting a plan and generating a shorter one showed no response. | S4 (Alpha B), Q1 | `ed76911` reopens the study-time step with its inputs after cancelling; the "no response" was not reproduced and will be checked against the per-IP request limit, which all clients behind the school gateway share |
| A4 | **Unclear blocked move.** The overlap was shown, but the session said "지금은 이 학습 일정의 날짜와 시간을 수정할 수 없어요" without saying how to resolve it. | S2 (Alpha C), SUS item 7 comment | Explain the reason and offer the next step in the overlap banner |
| A5 | **Intermittent `java.net.SocketException: Connection reset`**, apparently on the first request, needing a retry. | S1 (Alpha C) | Open; beta telemetry (`lp_request_result`) records request failures by operation |
| A6 | **Small touch targets and nested scrolling**: the study-time grid cells, the middle area of manual move, and many short sessions on the calendar. | S1, S2, S4 comments (all three testers) | Usability backlog for beta |
| A7 | **"이번 주만 바꾸기" vs "매주 기본"** was hard to understand; switching back seemed to discard the weekly override. | Q1 (Alpha A) | Show the difference between the default and this week's override |
| A8 | **The plan does not explain itself.** Testers asked why time was split this way and why the reschedule chose that time. One confirmed that weaker topics got more time, one found the split appropriate, and one expected a bigger difference and found the split fairly even. | Q3, Q4 (all three) | Show the allocation basis (diagnosis score per topic) before confirming, and a reason for each proposed move |
| A9 | **Fixed schedules are hard to follow.** All three said they study irregularly; suggestions were deadline-style goals, a warning when the entered time is far too short for the diagnosis, practice-exam work near the exam instead of topic order, and more certifications. | Q2, Q5, free comments | Inputs for beta questions and Iteration 6 scope; more certifications are beta candidates |

What testers liked: automatic plans from the diagnosis, easy spotting of conflicting or overdue sessions, and re-planning after falling behind.

### 5.4 Beta

Beta ran 2026-12-07 – 12-11 on the release-signed LiveEvaluator APK from `main` at `0f88d37`, distributed by invitation link. Objectives and criteria are in the [Beta Testing Plan](Beta-Testing-Plan); the full analysis and release decision are in the [Release Readiness Report](Release-Readiness-Report).

| Objective | Criterion | Result |
| --- | --- | --- |
| Create and find a plan unaided (S1, S5) | ≥ 80% of testers | 5 of 6 (83%), met |
| Adapt a plan (S3, S6) | ≥ 80% succeed on their own or after searching | 6 of 6 each completed. Persistence after restart was not independently verified |
| Keep using the plan | ≥ half active on 3 of 5 days | 2 of 6, not met |
| Stability | 0 crashes; ANR < 1% | 0 crash reports; ANR rate 0% over 12 tester-days (small denominator); 0 server errors in 163 app requests |
| Responsiveness | p95 generation / adjustment / reassessment ≤ 30 / 15 / 30 s | Server-side p95: generation 3.6 s (n = 20), AI-backed adjustments 14.3 s (n = 10); on-device time not measured |
| Usability | Mean SUS ≥ 70; median usefulness ≥ 4 | SUS 71.8 (n=7; alpha 68.3); usefulness median 4; met |

Seven testers took part: the three alpha testers (assigned classmates) and four from outside the class; six kept task sheets. Their beta findings (D1–D15, all P2) and the fixes in PR #31, #32 and #33 are listed in the [Release Readiness Report §4](Release-Readiness-Report#4-defects-regression-evidence-and-test-readiness).

## 6. Heuristic Evaluation

The revised submitted **team2-iter3-he.xlsx** consolidates three evaluators: 이예원 (Team 16), 이민규 (Team 11), and 윤유상 (Team 9). Across the workbook's 33 records, 32 have ratings: 16 rated 0, six rated 1, seven rated 2 and three rated 3; one additional comment is unrated. The ten ratings at severity 2-3 are individual evaluator records, not ten distinct bugs.

| Major issue / improvement area | Evaluation finding | Planned response and status |
| --- | --- | --- |
| Schedule usefulness and flexibility | Severity 3: unused availability, uneven distribution and fragmented adjustment results; cross-midnight input is limited. | Define allocation/block-length policy and reproduce adjustment differences on fixed inputs. Overnight availability needs an agreed frontend/backend contract. |
| Help and calendar meaning | Severity 3/2: missing help and unclear calendar-add step. | Add a short example-based tutorial and explain device plan saving versus one-way calendar copies. Planned. |
| Navigation and control | Severity 2: surprising Back behavior, draft continuation and lack of plan deletion. | Reproduce on the evaluated/current APKs; define draft and deletion scope before changing behavior. |
| Result wording and saved state | Mixed English/technical wording and confusion about saving adjustment results. | Show clear old/new times and persistence state. Revised workbook reports local backend summary work; release/APK verification is pending. |
| Input and error feedback | Study-time controls, apparent preselected answers and network/server error distinctions need checking. | Reproduce answer/state behavior and verify offline/timeout/HTTP recovery while preserving inputs. |

The workbook's **Priority Findings**, **Evaluation Details** and **Improvement Plan** retain the evaluator-specific reasons, source cells and follow-up conditions. Backend wording/utilization-summary work is reported as local, uncommitted and undeployed, with 147 offline tests; it is not a released HE fix. The full improvement plan also retains question expansion, result accessibility and official-date selection as separate scope decisions. The failed AI weakest-topic criterion and unresolved HTTP 307 remain open alongside the usability findings.

### Iteration 4 improvements
 
Changes were made on `fix/iter4-p8-he-issues` (조준우) and `feat/iteration-4-week-1` (양진혁) and are in the UAT build. Before/after evidence: [HE evidence index](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/54db19b/docs/HE-evidence-index.md).
 
| HE item | Change | Status |
| --- | --- | --- |
| HE-01 Help missing | Help on each screen: study times, calendar reading, saved plan vs. calendar copy, adjustment, export (`100aed1`) | Done |
| HE-09/23 Back during generation | Dialog to keep waiting or cancel; inputs kept (`5543f03`) | Done |
| HE-11 Adjustment jumps to another week | Stay on the week, link to the destination, highlight the moved session (`0e05eb6`) | Done |
| HE-12 Errors shown only as "server problem" | Separate messages for no network, timeout and server errors, with details (`497c465`) | Done |
| HE-13 Less time assigned than entered | Weekly available vs. assigned time graph (`eea21c4`) | Done (explanation) |
| HE-02/10 Adjustment result and saved state unclear | Show the accepted move and the local save status (`929d9a6`, `6744791`) | Done; UAT US-C4 passed |
| HE-14 Unused availability | Review rounds were made on the HE branch (`7341607`) but are not in the UAT build | **Open:** the team must decide whether entered time is a limit or a target |
 
Remaining Iteration 3 items move to Iteration 5. UAT cycle 1 added one usability finding (time picker).
