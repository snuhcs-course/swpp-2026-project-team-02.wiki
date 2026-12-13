# AI Collaboration Report – Iteration 5

**Period reviewed:** 2026-11-21–2026-12-04
**Written by:** 손훈일 (PM) | **Contributors:** 손훈일, 조준우, 양진혁, 남경민
**Tools:** Codex (손훈일: `gpt-6.2-sol`, `gpt-6.2-astra`; 조준우: `gpt-6.1-sol`, with `gpt-6-luna` and `gpt-6-sol` once each; 양진혁: `gpt-6.2-sol`, `gpt-6.1-terra`), Claude Code (손훈일: `claude-opus-5-5`; 양진혁: `claude-opus-5-5`, `claude-sonnet-5-5`), Claude (남경민: `claude-opus-5-5`)

**In short**
- AI supported the calendar-first Android redesign, reassessment and schedule editing, backend safeguards, and plan-quality evaluation.
- Evaluation improved from 0 to 27 passing plans out of 42 after P9 v2; UAT cycle 2 and alpha results are reported with their limits. The report also records mistakes and hand fixes.

## 1. Where AI Was Used

- **손훈일 (Codex):** Question-source research for more certifications (P3), review and merge of [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/19), the P11/P12 integration branch and the TA-meeting APK (P5); backend for the redesigned UI, including `automatic_preview` and the API contract ([PR #23](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/23), `3d187c1`).
- **손훈일 (Claude Code):** porting the calendar prototype to Android on `ui-redesign` (plan and session detail, previewed edits, creation flow, drag moves; `9e577d7`–`0332c7b`); the HTTP 307 diagnosis and HTTPS move (`0d35c55`); 5-minute placement (`48a9cea`, `3a9be17`, `3005d29`); HTTP/1.1 client (`d3d87a4`); evaluator telemetry for the new screens (`1115df2`); alpha scenarios and tester guide; the signed evaluator APK workflow (`cfd678c`).
- **조준우 (Codex):** P12 reassessment backend ([PR #18](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/18), `b259e47`, `fd3da9c`); reassessment allocation after alpha feedback — agent-proposed topic budgets checked by the server, no new sessions under 15 minutes ([PR #20](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/20), `6bc6d7e`, `2ff1265`); the HTML calendar prototype (`6ecd412`); reviews of PR #21–#23.
- **양진혁 (Claude Code, Codex):** P11 reassessment on Android and FE/BE contract checks (PR #19, `adb4ab3`, `b6ca02a`, `0131be1`); device-scoped plans and free-time follow-ups (`01adfc1`, `affef5e`); calendar home shell and progress percent (`7f24b2e`, `7aacceb`); evaluator diagnostics and beta problem report (`5ef6078`, `1c18240`); post-alpha fixes (`093143b`, `480c673`, `ee23c14`).
- **남경민 (Claude):** P7 plan-quality metrics, P8 evaluation of the integration branches and P9 criteria check ([PR #21](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/21)); P9 v2 recovery time in generated plans (`50e0646`, `f856436`, merged as [PR #22](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/22), `fbb905b`).

**Evaluation:** on the 46 frozen cases (42 generated plans), all plan-quality metrics passed in 0 plans before P9, 17 after P9 v1 and 27 after P9 v2; the 5-minute grid kept 27 with a spread tie-break (21 without it). UAT cycle 2 passed 69 of 79 executed steps, and alpha testers completed 13 of 15 scenario runs with a mean SUS of 68.3 ([Testing §4–5](Testing-Documentation#results-iteration-5)).

## 2. Prompt History

[Verbatim prompt log](AI-Collaboration-Prompt-Log-Iteration-5) (appendix of this PDF). Examples:

- [손훈일] "백엔드가 직접 제시하는 일정만 5분 단위로 배치하도록 바꾸고 싶어. 계획의 기존 품질을 최대한 유지하면서 그렇게 할 수 있을까?"
- [조준우] "기존 세 조건은 유지하고, 추가 시간이 일부 취약 토픽에만 몰리지 않도록 진단 점수·학습 기록·원본 잔여 분량을 고려해 배분하도록 에이전트를 보완해줘. 같은 원본과 A·B 답안으로 실제 재실행해서 결과를 표로 비교해줘."
- [양진혁] "Fully compare our and their implementation about all the redesign choices, and our plan should be mostly thrown away unless it has a genuine advantage."
- [남경민] "다른 팀원들의 작업 완료에 따라 내 일이 달라지는게 있어? 영향받는게 있어? 아니면 그냥 각자 하면 되는거야?"

## 3. What AI Did Well

- **Cause of the intermittent 307 (손훈일).** Claude Code checked the server's Nginx logs and found no 307 for the failed requests, then reproduced injected redirects on the cleartext host. Moving the API behind the school's HTTPS gateway removed them: 80 of 80 HTTPS checks succeeded on 2026-11-30.
- **Same plan, different answers (조준우).** Codex reran the real reassessment agent on one generated plan with two opposite answer sets. Weak-topic additions spread to 135/105/90/30 minutes (A) and 25 minutes each (B), no new session was under 15 minutes, and preview, save, authenticated readback and the file on disk matched.
- **FE checked against the real backend (양진혁).** Codex compared the Android reassessment flow with the backend contract and added handling for `NOTHING_TO_REVISE` and plans without stored study context; 1,348 Android JVM tests and 20 backend reassessment tests passed.
- **Evaluation without a model (남경민).** Claude found that the backend decides workload and topic split, so all 46 frozen cases could be generated offline; P9 v2 measured movable sessions with the app's own adjuster (median 0% → 100%).

## 4. Hallucinations and Errors

- **Result from an uncommitted file (손훈일).** Claude Code reported 27/42 for the 5-minute grid, but the run had used an uncommitted `topic_budget.py` change; the committed grid gave 21/42. 손훈일 asked why the file had changed at that time, and the change was reviewed and committed as the spread tie-break (`3005d29`).
- **Assumed design (조준우).** The first reallocation was a fixed scoring function, although the agreed design used an agent; a later proposal that passed format checks still gave 450 minutes to one topic. 조준우 found both from the per-topic tables and specified the reduction rules.
- **Preview and saved plan could differ (양진혁).** AI-written reassessment code saved a different schedule from the preview if the question bank changed in between. Codex reproduced it; confirmation now carries the previewed rows and the server checks them before saving (`b6ca02a`, `0131be1`).
- **Overstated movability (남경민).** Claude first measured movable sessions with its own check (62%); measuring with the app's adjuster showed it stayed low, which led to P9 v2.

## 5. Prompt Revisions

- **Before (손훈일):** "마지막으로 1가지 남은 백엔드 수정 사항은, 백엔드 공부 시간 배치를 1분 단위가 아니라 5분 단위로 하는 거야."
- **After:** "백엔드가 직접 제시하는 일정만 5분 단위로 배치하도록 바꾸고 싶어. 계획의 기존 품질을 최대한 유지하면서 그렇게 할 수 있을까?"

**Why:** limiting the change to backend-proposed sessions kept learners' own times unchanged, and asking about quality made the change go through the frozen evaluation before deployment.

- **Before (양진혁, P0154):** "Implement the rest of ui redesign, starting from c2 gate."
- **After (P0166):** "Fully compare our and their implementation about all the redesign choices, and our plan should be mostly thrown away unless it has a genuine advantage."

**Why:** after `origin/ui-redesign` changed, comparing first kept only progress carry-over, reassessment history and calendar edit rules (`093143b`, `480c673`) instead of a second implementation.

## 6. What Was Fixed by Hand and Why

- **손훈일** ran every server step himself (SSH, Nginx changes, deployment of `3005d29`), built and distributed the alpha APK, set up Firebase, chose the 5-minute scope.
- **조준우** set the reallocation policy (high-score reduction rules, minimum weak-topic additions) and widened the checks to A/B answers, all-high and all-low scores, and Linux runs of tests skipped on Windows.
- **양진혁** decided product behavior: keeping reassessment history, keeping inputs when a new plan's preview is cancelled, and which reviewed question-topic changes to accept.
- **남경민** kept the first P9 change as a proposal because it broke the team's "fill all usable time" design, and sent coordination notes so reassessment and the new UI would keep the recovery time.

## 7. Next(Post) Iteration

- Report a result only from committed code, with the commit and run named.
- Let one tool review the other's plan before implementation, as done for the UI redesign.
