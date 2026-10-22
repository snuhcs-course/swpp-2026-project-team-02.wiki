# AI Collaboration Report – Iteration 2

**Period:** 2026-10-17–2026-10-19
**Tools:** Codex (`gpt-6.1-sol`), Claude Code (model not recorded)

## 1. Where AI Was Used

Codex supported requirements/OpenSpec review, persistent backend storage and schedule-adjustment APIs, FE-BE contract review and integration, the HTTP demo, tests, and run documentation. Key files: `backend/study_plan_store.py`, `backend/api_service.py`, and `backend/api_server.py`; related commits: `c14b925`, `c71f5a5`, `f1cc42e`. Claude Code supported bounded Android implementation and testing for the home, plan-list, missed-session selection, and adjustment screens; commits retain Claude co-author credits. People decided product scope and priorities, approved the API contract, accepted and pushed changes, and recorded the demo video. Gemini is optional in `liveDebug`; the reproducible `integrationDebug` demo and control-server verification did not call it.

## 2. Prompt History

Available verbatim prompts are preserved in the [Iteration 2 prompt log](AI-Collaboration-Prompt-Log-Iteration-2.md), with translations. Examples:

- Initial: “앱의 동작을 검증하고, 기능의 동작 방식을 설명해” (“Verify the app and explain how its features work.”)
- Completion criterion: “완료 기준: 다른 팀원이 README를 따라 데모를 실행할 수 있고, 영상에서 핵심 흐름을 확인할 수 있으며, 통합 코드와 테스트 결과가 iteration-2-demo 브랜치에 반영되어 있습니다.” (“A teammate can run the demo from the README; the video shows the key flow; integrated code and test results are on `iteration-2-demo`.”)
- Branch clarification: “팀원은 feat/iteration2-plan-adjustment 브랜치에서 작업 중이야.” (“The teammate is working on `feat/iteration2-plan-adjustment`.”)

The Android report describes prompt-writing practices but does not include those prompt originals. The available log mainly covers the Codex session, not every tool’s full history.

## 3. What AI Did Well

`StudyPlanStore` validates server-issued plan IDs (`backend/study_plan_store.py:52`); requests with `schedule_csv_file` update the saved plan (`backend/api_service.py:157-171`). Commit `c14b925` added 229 lines of regression tests for stale snapshots, concurrent updates, invalid paths, agent failures, and atomic-replacement failures. Android reloads the saved plan before retrying an uncertain request (`LiveAdjustmentRepository.kt:21-104`) and preserves screen state until confirmation (`PlanFormViewModel.kt:216-248`). Detailed CI results: 45 backend tests and 318 Android tests passed, 2 Android tests skipped; contract checks, APK builds, and lint passed. This follows the detailed CI count, which differs from the Android report’s “320 passed” summary. Regression tests addressed duplicate adjustment requests. Time saved was not measured.

## 4. Hallucinations and Errors

A generated test command referenced nonexistent `tests.test_*` modules and raised `ModuleNotFoundError`. Repository inspection led to `unittest discover` (about 3 minutes). A README draft referenced nonexistent `scripts/check_adjustment_contract.py`; repository search found `frontend/contract_checks/verify_request.py` (about 5 minutes). Running commands and checking files exposed both errors.

## 5. Prompt Revisions

- **Before:** “앱의 동작을 검증하고, 기능의 동작 방식을 설명해” (“Verify the app and explain how its features work.”)
- **After:** “완료 기준: 다른 팀원이 README를 따라 데모를 실행할 수 있고, 영상에서 핵심 흐름을 확인할 수 있으며, 통합 코드와 테스트 결과가 iteration-2-demo 브랜치에 반영되어 있습니다.” (“A teammate can run the demo from the README; the video shows the key flow; integrated code and test results are on `iteration-2-demo`.”)

The demo task also specified generation, listing, selection, adjustment, saving, error flows, CI, and README instructions. Naming the source branch reduced integration ambiguity.

## 6. What Was Fixed by Hand and Why

Android Studio rejected AGP 9.4.1, so it was changed to 9.3.0 and all variants were rebuilt. Visual review after automated tests caught a missing schedule-selection indicator; a person fixed it, though the supplied report gives no file or commit. The README checker path was corrected. Reloading after timeouts distinguished a saved plan with a delayed response from an unsaved request. Server logs for retries about 5 seconds apart were inconsistent, so that case remains unresolved.

## 7. Next Iteration

Record tools, models, file contributions, and prompts per task. Run documented commands and retain evidence of key screens as well as test results.
