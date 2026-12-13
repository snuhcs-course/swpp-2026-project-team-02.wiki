# AI Collaboration Report – Iteration 2

**Period reviewed:** 2026-10-17–2026-10-22
**Tools:** Codex (`gpt-6.1-sol`), Claude Code (model not recorded)

**In short**
- AI supported persistent plan storage, adjustment APIs, Android plan-list and adjustment flows, contract review, and regression tests.
- Human review caught incorrect test/documentation commands and a UI-state claim; the report records these corrections and unresolved retry behavior. See the linked prompt log for original requests.

## 1. Where AI Was Used

Codex supported requirements/OpenSpec review, persistent backend storage and schedule-adjustment APIs, FE-BE contract review and integration, the HTTP demo, tests, and run documentation. Key files: `backend/study_plan_store.py`, `backend/api_service.py`, and `backend/api_server.py`; related commits: `c14b925`, `c71f5a5`, and `f1cc42e`. Exported sessions also show AI-assisted work on exam-date return, adjustment error recovery, retry transport, and emulator checks. Claude Code supported bounded Android implementation and testing for the home, plan-list, missed-session selection, and adjustment screens; commits retain Claude co-author credits. People decided product scope and priorities, approved the API contract, accepted and pushed changes, and recorded the demo video. Gemini is optional in `liveDebug`; the reproducible `integrationDebug` demo and control-server verification did not call it.

## 2. Prompt History

Verbatim prompts remain in the [Iteration 2 prompt log](AI-Collaboration-Prompt-Log-Iteration-2). Prompts are kept in the language sent, without translations. It includes reviewed project-related prompts through October 22; private paths, a spreadsheet link, and a Git identity value are redacted, and routine confirmations and unrelated sessions are omitted.

## 3. What AI Did Well

`StudyPlanStore` validates server-issued plan IDs (`backend/study_plan_store.py:52`); requests with `schedule_csv_file` update the saved plan (`backend/api_service.py:157-171`). Commit `c14b925` added 229 lines of regression tests for stale snapshots, concurrent updates, invalid paths, agent failures, and atomic-replacement failures. Android reloads the saved plan before retrying an uncertain request (`LiveAdjustmentRepository.kt:21-104`) and preserves screen state until confirmation (`PlanFormViewModel.kt:216-248`). Detailed CI results show 45 backend tests and 318 Android tests passed, with 2 Android tests skipped. Later targeted runs passed 142 demo and 140 live Android tests; builds, lint, and the contract check passed. Controlled-server checks exercised conflicts, missing plans, timeouts, reloads, and busy states.

## 4. Hallucinations and Errors

A generated test command referenced nonexistent `tests.test_*` modules and raised `ModuleNotFoundError`; repository inspection led to `unittest discover` (about 3 minutes). A README draft referenced nonexistent `scripts/check_adjustment_contract.py`; search found `frontend/contract_checks/verify_request.py` (about 5 minutes). An earlier status also incorrectly said the selected-row marker remained visible during reload/missing states. Emulator review disproved that claim; the marker was fixed and retested. The time spent on this correction was not recorded. A rapid retry within about 10 seconds also failed before reaching the server; its cause was identified in controlled-server testing, but the fix remained open in the reviewed logs.

## 5. Prompt Revisions

- **Before:** “Maybe I shouldn't have one-shotted iteration2 plan adjustment flow”
- **After:** “Split the work.”

The work was separated into smaller changes, including plan adjustment and exam-date return. Other prompts named concrete 404/409, timeout, reload, and controlled-server checks. Defining boundaries and observable outcomes made review and verification more specific.

## 6. What Was Fixed by Hand and Why

Android Studio rejected AGP 9.4.1, so it was changed to 9.3.0 and all variants were rebuilt. Manual emulator review found the selected-row marker missing in reload/missing states; it was restored in shared choice components and retested. People also constrained date-editor changes to the approved Figma/spec scope and moved unreachable live-only scenarios to JVM evidence. The rapid-retry connection defect remained open, so the related emulator task was not marked complete.

## 7. Next Iteration

Record tools, models, file contributions, and prompts per task. Run documented commands, and retain evidence of key screens as well as test results.
