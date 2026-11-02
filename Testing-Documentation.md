<html><head></head><body><h1>Testing Documentation</h1>
<p>This page describes how the License Planner app (Android frontend and Python backend) is tested. Plans and commands describe <code>iteration-3-pr4-base</code> (updated 2026-11-02); results keep the branch and commit they were measured on.
Each section has a <strong>Plan</strong> (what we commit to) and <strong>Results</strong> (what we actually measured).
Plans are not rewritten silently. If a goal changes, the original stays, the revised goal is added next to it, and the reason is given in Results.</p>

Section | First required | Status
-- | -- | --
1. Test Responsibility & Schedule | Iteration 2 | Done
2. Unit & Integration Testing | Iteration 2 | Plan and first results
3. AI Module Testing | Iteration 3 | Iteration 2 performance test linked; frozen evaluation set in Iteration 3
4. Acceptance Testing | Iteration 3 / 4 | Plan done (Iteration 3); results in Iteration 4
5. Alpha & Beta Testing | Iteration 5 | To be completed in Iteration 5


<h2>5. Alpha &amp; Beta Testing</h2>
<p><em>To be completed in Iteration 5.</em></p></body></html># Testing Documentation

This page describes how the License Planner app (Android frontend and Python backend) is tested. Plans and commands describe `iteration-3-pr4-base` (updated 2026-11-02); results keep the branch and commit they were measured on.
Each section has a **Plan** (what we commit to) and **Results** (what we actually measured).
Plans are not rewritten silently. If a goal changes, the original stays, the revised goal is added next to it, and the reason is given in Results.

| Section | First required | Status |
| --- | --- | --- |
| [[1. Test Responsibility & Schedule](https://github.com/snuhcs-course/swpp-2026-project-team-02/wiki/Testing-Documentation/_edit#1-test-responsibility--schedule)](#1-test-responsibility--schedule) | Iteration 2 | Done |
| [[2. Unit & Integration Testing](https://github.com/snuhcs-course/swpp-2026-project-team-02/wiki/Testing-Documentation/_edit#2-unit--integration-testing)](#2-unit--integration-testing) | Iteration 2 | Plan and first results |
| [[3. AI Module Testing](https://github.com/snuhcs-course/swpp-2026-project-team-02/wiki/Testing-Documentation/_edit#3-ai-module-testing)](#3-ai-module-testing) | Iteration 3 | Iteration 2 performance test linked; frozen evaluation set in Iteration 3 |
| [[4. Acceptance Testing](https://github.com/snuhcs-course/swpp-2026-project-team-02/wiki/Testing-Documentation/_edit#4-acceptance-testing)](#4-acceptance-testing) | Iteration 3 / 4 | Plan done (Iteration 3); results in Iteration 4 |
| [[5. Alpha & Beta Testing](https://github.com/snuhcs-course/swpp-2026-project-team-02/wiki/Testing-Documentation/_edit#5-alpha--beta-testing)](#5-alpha--beta-testing) | Iteration 5 | To be completed in Iteration 5 |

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
| This document | Wiki | n/a | Kyungmin Nam |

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
| Before each iteration deadline | Model scenario runs and a manual walkthrough on a physical device against the deployed server (these need an API key or a device, so they are not in CI) | Section 2.1 commands; [`[docs/iter3-HE/](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/iteration-3-pr4-base/docs/iter3-HE)`](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/iteration-3-pr4-base/docs/iter3-HE) |

CI runs only for `main`. Work on `iteration-3*` branches is checked by running the commands in Section 2.1 locally before merging.

**Required before merge:** both CI jobs must pass.

- **Backend job:** unit tests in `tests/license_planner_tests` and `tests/schedule_adjuster_tests`, HTTP and persistence tests in `tests/api_tests`, then coverage report generation and validation.
- **Android job:**
  - Runs unit tests for the `demo` and `live` flavors.
  - Runs the FE ↔ BE request contract check.
  - Generates JaCoCo coverage reports.
  - Builds the two debug APKs and runs lint.

CI uses no model key, no running backend and no emulator. Passing CI does **not** verify live model planning, the deployed server or the Android UI.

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
python -m coverage html                                     # -> coverage-results/html/index.html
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
```

On Windows, use `.\gradlew.bat` instead of `bash ./gradlew` and `\` instead of `/` in the contract-check paths.

**Model scenario runs** (not in CI). These need `OPENROUTER_API_KEY` in the environment or `backend/.env`, network access and OpenRouter credit. Run from `backend/` as modules:

```bash
python -m scenarios.run_api_availability_integration_test   # HTTP + availability + schedule adjustment
python -m scenarios.run_license_planner_test_cases          # plan generation scenarios
python -m scenarios.run_schedule_adjuster_test_cases        # schedule adjustment scenarios
```

Results are written to `scenarios/results/<module>/` (Git-ignored).

**Manual device walkthrough** (before each deadline). Install the signed `liveRelease` APK on a physical device on mobile data and follow the fixed inputs in [`[docs/iter3-HE/02_he_cases.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-3-pr4-base/docs/iter3-HE/02_he_cases.md)`](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/iteration-3-pr4-base/docs/iter3-HE/02_he_cases.md):

1. Generate a plan.
2. Close and reopen the app, and open the saved plan.
3. Select a missed session and adjust it.
4. Turn on airplane mode during generation, then turn it off and retry.

### 2.2 Results

#### Iteration 3

*To be completed before the Iteration 3 deadline:* test date, commit, test counts and coverage against the targets above, run with the commands in Section 2.1. Test paths changed from Iteration 2 (`backend/<suite>` → `backend/tests/<suite>`), and the `integration` flavor and `HttpBackendIntegrationTest` were removed, so Iteration 2 and Iteration 3 counts are not directly comparable.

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

![[Backend coverage report](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/main/docs/images/iter2-backend-coverage.png)](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/main/docs/images/iter2-backend-coverage.png)

![[Android coverage report](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/main/docs/images/iter2-android-coverage.png)](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/main/docs/images/iter2-android-coverage.png)

#### CI results

| Run | Branch / commit | Date | Backend job | Android job | Link |
| --- | --- | --- | --- | --- | --- |
| CI #6 | `iteration-2-demo` / `f1cc42e` | 2026-10-19 00:41 KST | Success | Success | [[Run 39141618043](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/39141618043)](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/39141618043) |

![[CI run](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/main/docs/images/iter2-ci.png)](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-02/main/docs/images/iter2-ci.png)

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
| `study_plan_store.py` is not in the `include` list of `backend/.coveragerc` (`demo_agents.py`, also listed in Iteration 2, was removed; `openrouter_client.py`, added later, is also missing) | The plan store and model client are tested but their coverage is not measured | Add both to `.coveragerc` (Iter 3) |
| Backend API layer is at 56% against a 60% target | `api_tests` exercise only the plan routes. Several parts of `api_server.py` are never run by any test: config loading (`load_api_config`), server start-up (`main`), the CORS preflight (`do_OPTIONS`), the health, availability, certification and question GET routes, and their error branches. `api_server.py` is at 48%. | Add HTTP tests for these routes and error branches (Iter 3) |
| Backend domain logic is at 77% against an 80% target | Most uncovered lines are input-validation branches. The legacy problem-results CSV reader in `license_planner/csv_io.py` (50%) has no tests. The checks in `license_planner/tools.py` (66%) that reject invalid AI tool arguments (bad topic mappings and weights) are never triggered. | Add tests with invalid inputs and invalid tool arguments for these two files (Iter 3) |
| Plan list is kept only for the current app process | Restarting the app clears the list, though server files remain | Resolved: plans are saved on the device (PR #4) and tested by `PlanPersistenceViewModelTest` and `AtomicFilePlanStoreTest` |
| Live model planning and Android UI are not in CI | Not regression-tested automatically | Manual device check before each deadline; AI Module Testing in Iteration 3 |

---

## 3. AI Module Testing

*To be completed in Iteration 3:* a frozen evaluation set of at least 30 cases, thresholds declared in advance, model settings and the evaluation command.

### Iteration 2: plan generation performance test (already done)

**Full report (Korean):** [[License Planner Task 3 performance report](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/main/docs/performance/License_Planner_Task3_Report_KO.pdf)](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/main/docs/performance/License_Planner_Task3_Report_KO.pdf). The reproduction package (inputs, measurement scripts, raw logs and re-aggregation tool) is in [`[docs/performance/](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/main/docs/performance)`](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/main/docs/performance).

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

*To be completed in Iteration 3.* The 17 cases above will be the starting point for the frozen evaluation set. It must have at least 30 cases and thresholds committed before the results, as the guideline requires.

## 4. Acceptance Testing

### Plan (Iteration 3)

Seven user stories from [Requirements → User Stories](Requirements-and-Specifications#4-user-stories) are used for the UAT. They are frozen from Iteration 3. The other user stories are not part of the UAT.

| ID | Story (short) | Why it is in the UAT |
| --- | --- | --- |
| US-B3 | Answer diagnostic questions, including "I don't know yet" | Input for personalization |
| US-B5 | Enter weekly study times | Defines when sessions may be placed |
| US-B6 | Generate a plan and browse it by week and day | Core AI output |
| US-C3 | Move a missed session to another valid time | Plan stays usable after missed work |
| US-C4 | See the adjustment saved in the same plan | The user keeps one up-to-date plan |
| US-C8 | Add study sessions to the phone calendar | Sessions appear where the user already looks |
| US-C9 | Plan around existing phone calendar events | Main difference from generic study planners |

**Common setup**

| Item | Value |
| --- | --- |
| Build | Release APK. The exact branch, commit and build run are recorded with the results. |
| Backend | Deployed server, `http://swpp26t02.147-46-242-174.sslip.io/api/v1` |
| Device and network | Android phone on mobile data (Wi-Fi off) |
| Tester | A team member who did not implement the story under test |
| Certification and dates | 컴퓨터활용능력 2급 필기; preparation start 11/4, exam 11/25 (if these dates are in the past on the test day, shift both by the same number of weeks) |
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
3. Every session is between 11/4 and 11/24, on Mon, Wed, Fri or Sat, inside the entered study times, and no two sessions overlap.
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

### Results (Iteration 4)

*To be completed in Iteration 4.*

| Story | Pass / Fail | Test date | Tester | Build (commit) | Notes |
| --- | --- | --- | --- | --- | --- |
| US-B3 | | | | | |
| US-B5 | | | | | |
| US-B6 | | | | | |
| US-C9 | | | | | |
| US-C3 | | | | | |
| US-C4 | | | | | |
| US-C8 | | | | | |

## 5. Alpha & Beta Testing

*To be completed in Iteration 5.*