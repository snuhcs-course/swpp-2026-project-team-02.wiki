# AI Collaboration Report – Iteration 3

**Period reviewed:** 2026-10-26–2026-11-06
**Written by:** 양진혁 (PM) | **Contributors:** 손훈일, 조준우, 남경민, 양진혁
**Tools:** Codex (손훈일: model not recorded; 조준우: `gpt-5.6-terra`; 양진혁: `gpt-6.1-sol` with Codex auto-review), Claude on claude.ai (남경민: model not recorded), Claude Code with Claude Opus 5.5 (양진혁)

## 1. Where AI Was Used

- **손훈일 (Codex):** server setup, deployment checks and deploy guides ([PR #6](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/6)), calendar-export integration (P26, P28) and phone-calendar reading (P29, local branch).
- **조준우 (Codex):** server setup, the signed release-APK workflow (via [PR #8](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/8)), and P30 scheduling, CI checks and live E2E in open [PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/11).
- **남경민 (Claude):** HE cases, device-test steps and the HE package ([PR #7](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/7)); the AI evaluation and `run_eval.py` (open [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/10)). Claude credit lines were removed before commit (prompts [040], [088]), so this report is their attribution record.
- **양진혁 (Claude Code, Codex):** PR #8 integration fixes ([`e673372`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/e673372), [`c997ba1`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/c997ba1), [`8de1621`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/8de1621)), calendar export ([`11dae93`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/11dae93), branch `feat/calendar-export`), the first schedule-sheet draft, the HTTP 307 investigation and document checks.
- **Not delegated:** physical-device HE runs, canonical HE inputs, final task allocation and scope decisions.

## 2. Prompt History

Full verbatim prompts are in the [Iteration 3 prompt log](AI-Collaboration-Prompt-Log-Iteration-3). Examples:

- [손훈일] “개인 키 관련 세팅이 git에 업로드되지 않도록 해줘”
- [남경민] “남의 팀 평가해야하는데 평가 기준 한국어로 해석좀 해줘 수정은 절대하지 말고”

## 3. What AI Did Well

- **Evaluation found a defect, and a fix followed the same day.** 남경민's Claude-built harness ran 105 generation and 14 adjustment requests; 4 of 14 adjustments landed after the exam date ([RESULTS.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/d8f5de89d5ef33eb7581ca9ae3d040137dd7ee12/docs/iter3-ai-eval/RESULTS.md)). 조준우 pointed his Codex session at that result, and it bounded rescheduling by the exam date with a regression test ([`7b4ad3f`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/7b4ad3f)).
- **CI reached a real E2E path.** An Android-to-backend E2E job passed after six follow-up CI commits ([CI #57](https://github.com/snuhcs-course/swpp-2026-project-team-02/actions/runs/42013613486)); only the model call is stubbed.
- **Deployment checks.** Codex-run checks confirmed off-campus access and persistence across restart and reboot ([deploy/README.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/09d66ef957ade70ef72dc42e3045d5ce4d604139/deploy/README.md)).
- **Rough effort.** On the eight AI-heavy coding and evaluation tasks with recorded hours (P5, P6, P11, P18, P19, P24, P25, P30), the schedule sheet shows 39 planned hours against 17 human and 15.5 agent hours. This is a sheet comparison, not a measured saving.

## 4. Hallucinations and Errors

- **Misattributed team update.** Codex drafted a week-1 progress message for 양진혁 to send that described deployment, OpenRouter integration and CI as his own work; 조준우 and 손훈일 had done them. 양진혁 caught it before sending (2026-11-01).
- **Deployment docs written from assumptions.** Codex-prepared `deploy/` drafts on `codex/iteration-3-infra-prep` named the `.169` host, `swpp-a`, Gemini and `/srv/team/...`, while the service ran on `swpp-b` (`.174`) with OpenRouter `openai/gpt-6-luna`. The mismatch surfaced only when 손훈일 asked about infrastructure changes and `deploy/` (Prompts 19–20); the guides were rewritten against the live configuration ([`7134399`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/7134399)).
- **Wrong shell.** Server setup instructions used bash (`chmod`, `export`) in 조준우's Windows PowerShell and failed with `CommandNotFoundException` until rewritten as `$env:` assignments (2026-10-30). Time costs were not recorded for any of these.

## 5. Prompt Revisions

- **Before (손훈일, Prompt 1):** “10/30(금)까지의 Task를 위해 무엇을 수행해야 하는지 자세하게 알려줘”
- **After (Prompt 17):** “이번에는 학교 네트워크와의 연결을 끊었어. 학교 네트워크 외부에서도 연결이 정상적으로 동작하는지에 대한 전체적인 테스트를 수행해줘. 10/30, 10/31일 둘 모두의 Task에 대한 검증 작업이 이루어져야 해.”

**Why it worked:** naming the real network condition and both days' criteria turned a plan into observations against the live server.

## 6. What Was Fixed by Hand and Why

- **User-facing wording (손훈일).** To address HE feedback that the guidance sounded AI-generated, 손훈일 rewrote the user-facing text in `backend/license_planner/agent.py` and `backend/schedule_adjuster/tools.py` by hand. He reported these edits on 2026-11-06 as uncommitted work, pending a combined commit with other HE fixes; they are not attributed to a release commit here.
- **Security-sensitive setup and documentation (손훈일).** He also handled SSH-key setup and `.gitignore` settings directly, and wrote the sensitive parts of the `deploy/` documentation by hand for security reasons.

- **HTTP 307 on adjustment.** On a Galaxy S26 Ultra over 5G, adjustment returned HTTP 307 and succeeded after about four retries ([030]) and reappeared during HE ([093]). Agent investigations by 양진혁 and 조준우 found no cause, and a step-limit theory failed against the code: exceeding `max_steps` returns 502 (`backend/api_server.py:237-244`), not 307. It stays a documented limitation ([ITER3_SUBMISSION.md](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/09d66ef957ade70ef72dc42e3045d5ce4d604139/ITER3_SUBMISSION.md)).
- **Schedule and scope.** 양진혁 rewrote the AI-generated schedule sheet's task allocation by hand, commenting on questionable items (2026-11-02). 남경민 chose the canonical HE inputs ([053]), aligned in [`24d9f9f`](https://github.com/snuhcs-course/swpp-2026-project-team-02/commit/24d9f9f).
- **Server commands.** 조준우 ran the Nginx and systemd setup on `swpp-b` himself, pasting output back to Codex for diagnosis.

## 7. Next Iteration

- Keep AI credit rather than stripping it, and check who an AI-drafted message credits.
- Require one human reviewer before any merge, docs included.
- Record the server commit and model with every evaluation run.
