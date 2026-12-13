# AI Collaboration Report – Iteration 1

**Period reviewed:** 2026-09-25–2026-10-09
**Tools:** Codex (`gpt-6.1-sol`, `gpt-6-luna`, `gpt-6-astra`), Claude Code (`claude-opus-5-5`), ChatGPT (model not recorded)

**In short**
- AI helped build the Android MVP, backend planning and adjustment APIs, diagnostic questions, and the initial FE–BE contract review.
- Team members set scope, reviewed outputs and tests, and accepted the changes. Some contributors' full prompt exports were unavailable; the report marks that limitation.

## 1. Where AI Was Used

| Area | Tool / model | Contribution and human review |
| --- | --- | --- |
| Android development (양진혁) | Codex / `gpt-6.1-sol`, Claude Code / `claude-opus-5-5` | Generated Compose screens, repositories, request mapping and tests. The developer controlled scope and reviewed builds and emulator flows. |
| Backend development (조준우) | Codex / `gpt-6-luna` | Implemented planning, schedule adjustment, HTTP APIs and tests. The developer refined scheduling constraints and examined outputs and tool traces. |
| Assessment development (남경민) | ChatGPT / model not recorded | Generated eight questions and grading functions. 남경민 reviewed alignment with the prototype and tested scores. |
| API contract analysis (손훈일, PM) | Codex / `gpt-6-astra` | Inspected the frontend/backend contracts. 손훈일 supplied the proposal and requested an analysis of the existing MVP to write the design document; no code changes were requested. |

Gemini `gemini-3.5-flash-lite` is a runtime component for planning and adjustment, distinct from the development assistants. No deliberately AI-free implementation task was documented. People remained responsible for scope, review and acceptance.

## 2. Prompt History

Verbatim prompts are kept in the [Iteration 1 prompt log](AI-Collaboration-Prompt-Log-Iteration-1), in the language sent. 손훈일's and 조준우's logs are exports of their sessions; the full logs of 양진혁 and 남경민 could not be exported because the request came late, so their sections keep only the prompts quoted below. Examples:

- [손훈일, Codex, October 9] "첨부한 파일은 프로젝트의 proposal이고, 현재 프로젝트는 mvp를 구현한 상태야. 프로젝트의 코드를 확인하고 FE-BE API contract를 설명해줘."
- [조준우, Codex, October 2] "개인용 앱으로 설계하기 때문에 user_id가 필요없을 수도 있음."
- [조준우, Codex, October 7] "현재 Git의 feat/android-mvp에 FE 구현 내용이 올라와서 현재 작업 공간의 임시 FE 대신 그걸 연결해야 해."
- [양진혁, Claude Code, October 7] "My teammate is creating the final branch, but we need to build and test that."
- [남경민, ChatGPT, translated] "Wait, are the correct answers to all eight questions option 1?"

## 3. What AI Did Well

Recorded Android verification at commit `d706ad2` reported 60 demo and 58 live unit tests passing, both APKs building, both emulator flows reaching a plan, and request-contract verification passing. 조준우 separately reported 15 planner tests, 15 adjustment tests, five availability scenarios and nine HTTP integration checks passing.

Assessment tests reportedly produced 8/8 for all-correct answers and 2/8 for another combination. The reported implementation path, `backend/license_planner/assessment.py`, is absent from the current checkout, so these results remain historical contributor evidence.

The API analysis identified local frontend grading, synchronous generation, and backend endpoints not connected to Android. Relevant code includes `backend/assessment_service.py:68`, `backend/api_service.py:169` and `frontend/app/src/main/java/com/swpp/licenseplanner/data/RequestMapper.kt:21`. This analysis involved no runtime testing.

## 4. Hallucinations and Errors

Claude incorrectly claimed that a SUM example was absent from the question bank. Further checking identified it as question 2, avoiding an unnecessary change; the cost was another verification cycle, and the time was not measured. ChatGPT initially placed every correct answer in option 1; human testing exposed the predictable pattern and prompted a correction.

A Gemini adjustment test recorded an unexpected tool-call sequence. The developer supplied the discrepancy and requested prerequisite and trace checks before rerunning. Another backend run passed 27/28 tests; the failure concerned omitted weekdays versus normalized seven-day availability. A live rehearsal produced only nine study hours across a 53-day preparation period, so passing capacity checks did not establish adequate preparation effort.

When drafting the design document, Codex said schedule adjustment was implemented in the backend and proposed database design and other undecided items. 손훈일 asked it to confirm the claim and to list what it had added beyond the proposal, the code and the requirements document, then limited the design document to decided and implemented parts.

## 5. Prompt Revisions

- **Before (남경민, translated):** "Wait, are the correct answers to all eight questions option 1?"
- **After:** "Yes, rearrange the answer choices so the correct answers are evenly distributed across the four options."

Specifying that the choices should be reordered clarified the correction; the resulting sequence was 1, 3, 2, 4, 1, 3, 2, 4.

- **Before (양진혁, Codex):** "fr and nfr has too strong of AI odor. What we've done at class:" followed by the class exercise. Codex still proposed rewriting the NFRs.
- **After:** "What I meant is the user story and acceptance should be in req and spec file, not some generated one. don't write nfr yet"

Naming the document, requiring the original stories and excluding NFRs resolved the ambiguity. The agent restored the team's three stories and Given–When–Then criteria in `Requirements-and-Specifications.md` and removed the generated replacements and the NFR section.

- **Before (손훈일):** "Design Document 문서를 제출 가능하게 수정할 거야. 현재까지 제공한 정보를 바탕으로 제출물에 어떤 정보를 포함해야 적절할지 자세하게 설명해줘"
- **After:** "Design Document는 구현 방법에 대한 내용이니, 정해지지 않은 사항을 추가하는 것은 적절하지 못할 것 같아" and "구현된 부분과 최종 설계가 차이가 있다면 그 부분도 언급해야 하지 않아?"

Stating that only decided items belong in the design document, and that gaps between the MVP and the final design must be named, kept undecided database and adjustment details out of the submitted document.

Backend requests were also refined to apply personal availability during adjustment, not only initial generation; the exact before-and-after wording was not preserved in the report.

## 6. What Was Fixed by Hand and Why

남경민 entered and reviewed the assessment code and ran local tests; the answer-order correction was directed through AI. Android and backend corrections were likewise mainly human-directed, agent-applied changes. No specific case of abandoning prompting and manually rewriting an implementation was documented.

AI-generated-code attribution markers and reviewer references were not verified and remained a submission gap. Physical-device behavior, assessment validity and learning benefit remained unverified. No measured time savings are claimed.

## 7. Next Iteration

Preserve original prompts and commit-linked edit notes, add reviewed authorship markers, and evaluate educational usefulness separately from API compatibility and passing tests.
