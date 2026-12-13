# License Planner — Team 2

A schedule-aware, adaptive exam-prep planner for Android. You take a short diagnostic, mark the hours you can study and get a day-by-day plan in which weaker topics get more time. When you miss a session, the app shows a re-plan as a calendar preview and saves it only when you confirm.

SWPP 2026 Fall · 남경민 · 손훈일 · 양진혁 · 조준우

| Result | Value |
| --- | --- |
| Beta missions (6 task sheets, 7–11 Dec) | 89.6% weighted score, 0 gave up on required missions |
| Usability (SUS, 7 beta surveys) | 71.8 (alpha 68.3) |
| Stability | 0 crash reports; ANR rate 0% over 12 tester-days; 0 server errors in 163 app requests |
| Sustained use | 2 of 6 logged at least three active days. Target was 3 of 6 |
| Response time | Beta server-side p95: plan generation 3.6 s (limit 30 s), AI-backed adjustments 14.3 s (limit 15 s) |
| AI plan generation | 8 of 8 frozen thresholds; weakest topic gets the most time in 100% of evaluated P10 plans |
| Release decision | Conditional Go for continued controlled distribution ([report](Release-Readiness-Report)) |

## Documents

- [Requirements and Specifications](Requirements-and-Specifications): what the app does, user stories and their status
- [Design Documentation](Design-Documentation): architecture, AI and code split, API and data design
- [Testing Documentation](Testing-Documentation): unit, AI, acceptance, alpha and beta results
- [Beta Testing Plan](Beta-Testing-Plan) and [Release Readiness Report](Release-Readiness-Report)
- [AI Collaboration Reports](AI-Collaboration-Report) and [Meeting Logs](Meeting-Logs)

Source code: [snuhcs-course/swpp-2026-project-team-02](https://github.com/snuhcs-course/swpp-2026-project-team-02). Evaluated beta: `0f88d37`. Final app source: `e653c7d`.
