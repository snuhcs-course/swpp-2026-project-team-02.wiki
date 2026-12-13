# AI Collaboration Report – Iteration 4

**Period reviewed:** 2026-11-07–2026-11-20
**Written by:** 남경민 (PM) | **Contributors:** 손훈일, 조준우, 양진혁, 남경민
**Tools:** Codex (손훈일: `gpt-6.1-sol`, `gpt-6.2-sol`; 조준우: `gpt-6-luna`; 양진혁: `gpt-6.1-sol`, `gpt-6.2-sol`), Claude Code (양진혁: `claude-opus-5-5`, `claude-sonnet-5-5`), Claude (남경민: `claude-opus-5-5`), ChatGPT web (양진혁: model unrecorded)

**In short**
- AI supported P10 topic-budget planning, Iteration 4 integration and UAT, and heuristic-evaluation fixes.
- The frozen UAT build passed P10 T1–T8; later integration-branch adjustment runs exposed separate failures. The report distinguishes those builds and records corrections.

## 1. Where AI Was Used

- **손훈일 (Codex):** PR #15 review and merge readiness, restoring the P10 evaluation runner (`eedb57d`); P10 evaluation freeze and topic budgets (`eae17c7`, `3ef1a0b`, `73f5699`); CI emulator fix and UAT freeze (`9b931ff`, `54db19b`); actual-model result analysis.
- **조준우 (Codex):** P8 HE fixes on `fix/iter4-p8-he-issues`: HE-01 help (`100aed1`), HE-11 destination (`0e05eb6`), HE-12 errors (`497c465`), HE-13 graph (`eea21c4`), HE-14 review rounds (`7341607`), HE-09/23 Back confirmation (`5543f03`), with before/after evidence (`5397391`, `45ecc55`, `221a9ac`, `19e3937`).
- **양진혁 (Codex, Claude Code):** flexible study windows, week changes and manual moves (`70ce07f`, `4e4e1aa`), study reports (`1686986`), calendar conflict review (`98f4daf`, `677374e`), remaining-work re-planning (`9d922b8`); after the UAT freeze, calendar free-time search for adjustments (`73d35bb`, `369523b`) on [PR #17](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/17).
- **남경민 (Claude):** PM work — weekly assignments, checking teammates' reports against GitHub, UAT sheet review and rehearsal, Korean copies of the UAT sheets, the TA-meeting deck, a 4-minute demo cut, the UAT analysis, a backend test rerun of the UAT build, and Iteration 4 wiki drafts. Uploads, merges and submissions were done by hand.

**Evaluation:** the UAT build's P10 passed T1–T8 ([Testing §3](Testing-Documentation#3-ai-module-testing)). Two later runs on the integration branch, not in the UAT build, failed: a full-capacity candidate (`73a3c0b`) moved 0 of 15 missed sessions, and the v4 adjustment benchmark failed T8b/T8c for both variants (양진혁).

## 2. Prompt History

[Verbatim prompt log](AI-Collaboration-Prompt-Log-Iteration-4) (appendix of this PDF). Examples:

- [손훈일] "아니다, 설명을 먼저 해. 그리고 배포를 최신 커밋으로 진행할지에 대한 내 판단을 기다려"
- [조준우] "도움말이 너무 화면에 몰려 있어. 도움말을 분류한 다음에 각각 필요한 화면에 배치해"
- [양진혁] "We should utilize time not explicitly mentioned by user but nevertheless free in calendar"
- [남경민] "지난번에 내가 보낸 엑셀 시트 있잖아 uat sheet 그거 원본은 건들지 말고 번역해서 따로 보내줄 수 있어?"

## 3. What AI Did Well

- **Weak-topic rule moved into code (손훈일).** Codex turned the P10 requirement into backend budgets and block placement; after the first actual-model run showed fragmentation, the revision reached 126/126 valid generations and 14/15 adjustments under the frozen T1–T8 criteria.
- **Independent checks of the frozen build (손훈일).** At `54db19b`: CI with 1,028 Android JVM tests, 30 demo UI cases and 4 live instrumented cases ([CI run](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/43712319097)); 382 backend tests; an external-network emulator run of the signed APK.
- **UX feedback turned into visible behavior (조준우).** HE-11 went from "show availability" to a marker at the old position, the destination, and animated navigation to it.
- **Root cause of failed moves (양진혁).** Claude Code matched the evaluation against the scheduler and found that all 15 failed automatic moves had no slot left inside the study windows; Codex then built a confirmed move into free calendar time.
- **UAT sheet checked against the code (남경민).** Step 4.1 asked for 2-minute input while the app accepts 30-minute steps (`Availability.kt`); calendar steps expected the permission prompt at the wrong button. Both were fixed before submission.

## 4. Hallucinations and Errors

- **Unlabeled number (손훈일).** Codex said short sessions fell to about 17% without naming the run; 17.8% came from an offline replay of P10 v1 workloads, while the fresh v2 run gave 37.2%. 손훈일 noticed the mismatch and corrected the TA explanation.
- **Outdated test status (손훈일).** Codex kept seven Windows JVM storage-test failures as open; the frozen-commit CI and local validation showed 515 demo and 513 live JVM tests passing.
- **One cause for different failures (조준우).** HTTP 307 was first treated as the cause of several failed adjustments; on-device results showed different outcomes, so the cases were reported separately.
- **Reused case IDs (양진혁).** Claude Code assigned F/G to new v4 adjustment groups, but F01–F02 and G01–G04 were already used in the frozen v3 set. Codex caught it before the freeze; the new groups became N/S/H/R.
- **Stale repository state (남경민).** Claude told 손훈일 to merge PRs #13/#14 on November 11, although #14 (containing #13) had been merged on November 8; it also counted 77 UAT steps instead of 75 and cited a cycle 2 date of November 18 instead of 23. Each was corrected the same day.

## 5. Prompt Revisions

- **Before (손훈일):** "iteration-4-week-1 브랜치의 최신 커밋을 기준으로 배포 절차를 다시 진행해"
- **After:** "아니다, 설명을 먼저 해. 그리고 배포를 최신 커밋으로 진행할지에 대한 내 판단을 기다려"

**Why:** comparing versions first kept the UAT deployment on `54db19b`, the commit with a passing CI result.

- **Before (양진혁, P0403):** "How should we fix the issues from this report?" → Claude Code proposed replacing the benchmark.
- **After (P0405):** "We should utilize time not explicitly mentioned by user but nevertheless free in calendar"

**Why:** a concrete product rule produced a design (show free-time options, move after confirmation) instead of a change to the measurement.

## 6. What Was Fixed by Hand and Why

- **손훈일** reviewed the 13 new written-exam questions before the PR #15 merge, supplied the evaluation credit, chose the UAT baseline after comparing commits, and stopped extended testing once the signed-APK flow had enough evidence.
- **조준우** ran the device and emulator scenarios himself and compared before/after captures with the task expectations instead of accepting the implementation as proof; for HE-13 he required the spare-time explanation to stay next to the graph.
- **양진혁** decided the product rule (use free calendar time only after user confirmation) and the evaluation scope (keep existing generation cases, replace only adjustment cases).
- **남경민** removed her own section from assignment messages, chose deadlines, cut slides that did not suit the audience, and made every GitHub, wiki and eTL change herself.

## 7. Next Iteration

- Label every reported number with the run, commit and model it came from.
- Re-read the repository before stating its state in team messages.
- Re-run the frozen evaluation before merging the post-UAT integration work into `main`.
