# Requirements & Specifications

**Build scope.** Beta evidence covers `0f88d37`. Current behavior includes [#31](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/31), [#32](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/32) and [#33](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/33) at `e653c7d`. Dated iteration sections preserve earlier behavior.

**In short**
- License Planner is an Android app that turns a diagnostic and the user's free hours into a study plan for a fixed exam date, and re-plans it when sessions are missed (§1).
- It has 18 user stories (§4). 16 are done, including all 7 frozen for acceptance testing; US-B4 and US-C7 are partly done. Three written exams are supported: 컴퓨터활용능력 2급, 공인중개사 1차 and 주택관리사보 1차.
- Release status: beta 7–11 December, 89.6% mission score, SUS 71.8. The decision is Conditional Go ([Release Readiness Report](Release-Readiness-Report)).

<details>
<summary><b>Revision history</b></summary>

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-09 | Initial MVP: certification selection, diagnostic assessment, weekly availability, AI study-plan generation |
| 2.0 | 2026-10-19 | Added plan list, missed-session selection, plan adjustment and saving, conflict/timeout handling, and the deterministic integration demo. Recorded the plan-generation performance results and P0 improvements. |
| 2.1 | 2026-10-22 | Updated P0 plan-generation improvement status from Git history: implemented on `feat/iteration2-plan-adjustment`; the `iteration-2-demo` snapshot remains at `f1cc42e`. |
| 2.2 | 2026-10-22 | Added full Connextra-form user stories and Given-When-Then acceptance criteria. Existing requirements and implementation details are retained. |
| 2.3 | 2026-10-22 | Clarified that the current MVP supports only the Computer Specialist Level 2 written exam and that additional certifications are a post-MVP extension. |
| 3.0 | 2026-11-02 | Added US-C9 (plan around existing calendar events). Selected the seven user stories for the User Acceptance Test (UAT); they are frozen from Iteration 3. |
| 3.1 | 2026-11-02 | Removed US-A1 (job-posting analysis) and US-A2 (certification recommendations) from scope. Rewrote the abstract, customer and competitive landscape to match. Split Section 9 into decided limits, known limitations and open decisions, and removed outdated items. Replaced "MVP" wording with the supported scope. |
| 3.2 | 2026-11-02 | Removed US-A3 and all practical-exam (실기) content: the app does not show stages it does not support. Brought requirements in line with `iteration-3-pr4-base`: OpenRouter model, plans saved on the device, `demo`/`live` variants only (the `integration` variant and `--demo` server were removed), merged FR-9/FR-10, explicit reload after an uncertain adjustment, deployment. |
| 3.3 | 2026-11-06 | Recorded branch-specific calendar/export and scheduler status, the completed AI evaluation and remaining verification gaps. Preserved the frozen UAT set and recorded additional November 2 expectations separately. |
| 3.4 | 2026-11-06 | Aligned the UI reference and calendar acceptance scope, added privacy and retention limits, and linked release and verification details. |
| 4.0 | 2026-11-20 | Iteration 4: 18-question, eight-topic diagnostic; P10 topic budgets; multiple and overnight study windows, week overrides and creation drafts; device-local study reports (US-C6); manual moves and remaining-work re-planning; calendar conflict review at generation and on app open. Recorded UAT cycle 1 and the HE-driven changes. Frozen UAT set unchanged. |
| 5.0 | 2026-12-04 | Iteration 5: calendar-first UI; re-plans and moves previewed before saving; per-installation device token, owner-scoped plans, rename and deletion; reassessment during a plan (US-C10) and saved-plan management (US-C11) added; P9 recovery time, 30-minute minimum and 5-minute placement; HTTPS API. Recorded UAT cycle 2 and alpha testing. Frozen UAT set unchanged. |
| 6.0 | 2026-12-13 | Three live exams, saved-plan creation flow, calendar behavior and reminders through #32. |

</details>


## 1. Project Abstract

License Planner turns a certification goal into a **personal study plan that fits the user's real schedule** and adapts when they fall behind. The user chooses a certification, answers a short diagnostic, and sets the times they can study. The app combines the diagnostic results with the user's availability and existing phone calendar events, and aims to produce a day-by-day plan in which weaker topics get more time. This personalization goal was not met consistently in the Iteration 3 evaluation (Section 9.2). When the user misses a session, the app moves it to another valid time and keeps one up-to-date plan, which can also be added to the phone calendar.

The product flow, designed in the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2209-2393), is:

1. Choose the certification.
2. Run a diagnostic assessment for it.
3. Show the diagnostic results by topic.
4. Set the times the user can study; existing calendar events are taken into account.
5. Generate a study plan and, optionally, add it to the phone calendar.
6. Reopen a saved plan and move one missed study session. Record progress from today's schedule.

**Supported scope.** The app supports three written exams: **컴퓨터활용능력 2급 (Computer Specialist Level 2) 필기**, and since 6 December (PR #29, #30) **공인중개사 1차** and **주택관리사보 1차**, whose diagnostic questions show their public source. Practical exams (실기) are not supported (see Section 9).

- The user enters a preparation start date and an exam date, answers a short diagnostic, and sets weekly study windows.
- The backend computes topic-level strengths and weaknesses. An AI model proposes how many minutes to study per date; code splits them by topic score (P10).
- The backend places the sessions inside the user's available time, outside existing events.

**Iteration 5** rebuilds the app around a calendar home (year, month, week and day) with a plan drawer, plan and session detail pages, and drag-to-move. Re-plans, exam-date changes, moves and reassessment are shown as a calendar preview and saved only after confirmation. Each installation has its own plans on the server, which can be renamed and deleted. A learner can reassess during a plan, and the topics of future sessions follow the new result. The API moved to HTTPS, which removed the injected HTTP 307 failures seen in UAT. UAT cycle 2 ran on November 23 and alpha testing on November 30; beta testing ran December 7–11.

**Iteration 4** combines planning, adjustment and calendar features in one build (UAT tag `iter4-uat-20261115`, deployed November 15). The diagnostic now covers both written-exam subjects (18 questions, eight topics), and weaker topics get more time by code (P10). Users can set several and overnight study windows, record what they studied, move sessions by hand and re-plan remaining work. UAT cycle 1 ran on November 16.

**Iteration 3** deploys the backend to the course server and saves plans on the device so they survive an app restart. One-way calendar export is implemented on its feature branch; calendar reading is reported implemented on a separate local branch. The deterministic scheduler and its exam-date adjustment guard are implemented on `iteration-3-scheduler`. Integrated physical-device acceptance remains pending; these changes must not be treated as a single verified release. See the snapshot below.

**Iteration 2** added a first version of step 6: the user opens a saved plan, selects a study session they missed, and the session is moved to a new valid time and saved to the same plan.


### Iteration 5 and beta status — December 13

| Area | Status |
| --- | --- |
| Calendar-first UI | Done: calendar home, plan drawer with D-N and visibility switch, plan detail (progress vs. expected pace, time per topic, reassessment history), session detail, combined progress, search. Submitted demo `iteration-5-demo` = alpha build `1115df2`; post-alpha fixes on `ui-redesign`. |
| Previewed plan changes (US-C3, C4, C7) | Done: remaining re-plan, exam-date change and moves (drag, 날짜·시간 수정, 자동 수정하기) are previewed on the calendar before saving. Saves carry the plan revision; a stale screen gets 409 and nothing is overwritten. |
| Reassessment during a plan (US-C10) | Done: follow-up questions, agent preview of new topics for future unreported sessions, signed confirmation. |
| Saved-plan management (US-C11) | Done: per-installation device token, owner-scoped server storage, rename (device-local) and deletion with undo. |
| Plan quality | P9 recovery time and weakest-first final review; 30-minute minimum session; 5-minute placement grid (27 of 42 all-metric passes on the frozen set; 28 before). |
| Network | HTTPS through the school gateway; HTTP/1.1 client. Injected 307 resolved; intermittent "Connection reset" reported in alpha. Client recovery changed before beta. No recurrence was reported, but failure rates are unavailable. |
| UAT cycle 2 (2026-11-23) | 69 of 79 executed steps passed; five of ten rejections were server failures caused by the injected 307, fixed afterwards. See [Testing §4](Testing-Documentation#results-iteration-5). |
| Alpha (2026-11-30) | Three testers, 13 of 15 scenario runs completed, mean SUS 68.3. Main requests: explain the allocation and proposed moves, show why actions are disabled, larger touch targets. See [Testing §5](Testing-Documentation#5-alpha--beta-testing). |
| Beta | 2026-12-07 – 12-11, signed LiveEvaluator APK `0f88d37`, invitation link. Six task sheets, 89.6% weighted mission score, seven survey responses, SUS 71.8; Conditional Go. See [Release Readiness Report](Release-Readiness-Report). |

### Iteration 4 status - November 20

| Area | Status |
| --- | --- |
| Diagnostic | 18 authored questions (nine per subject), eight topics; teammate content review of the questions still pending. |
| Weak-topic allocation (P10) | Done: topic budgets from diagnostic scores; frozen AI evaluation T1–T8 PASS (T5 100%). |
| Study times (US-B5) | Done: multiple windows per weekday, overnight windows, week-specific overrides, creation drafts. |
| Calendar reading and conflict review (US-C9) | Done in the UAT build; physical-device test passed on 2026-11-12; UAT passed for two of two testers who reached it. |
| Calendar export (US-C8) | Done in the UAT build; physical-device test and UAT passed. Re-export creates duplicate copies (documented). |
| Study reports (US-C6) | Done, stored on the device only. |
| Manual move and remaining-work re-planning (US-C6/C7 related) | Done: deterministic server placement, no model call. |
| UAT cycle 1 | Accept with conditions: per-topic totals, first-attempt generation failure, one missing notice, time picker. See [Testing §4](Testing-Documentation#results-iteration-4). |
| Merge to `main` | Pending: `main` is still at `e1f5cc3`; the integration branch must be merged with its evidence documents restored. |


### Iteration 3 status - November 6

| Area | Status |
| --- | --- |
| Plan creation, weekly/day viewing and device-local saved plans | Available in the demo release. |
| Missed-session adjustment before the exam | Available in the scheduler demo release. Older APKs need the updated client. |
| Calendar export (US-C8) | Implemented separately; integrated physical-device acceptance pending. |
| Calendar reading (US-C9) | Implementation and emulator checks reported; source publication and integration pending. |
| AI personalization | Improvement needed: weakest-topic priority reached 48.4% against the 80% target. |
| Demo | [English README and source](https://github.com/snuhcs-course/swpp-2026-project-team-02/tree/iteration-3-demo); [video](https://drive.google.com/file/d/1iN3XWwX0RAyXgFX-ZcGzoq40OhipBL-8/view?usp=sharing). |

Release identities, test results and outstanding checks are recorded in [Testing §2.2](Testing-Documentation#22-results).

## 2. Customer

- **Students and job seekers** who have chosen a certification and need to pass it by a fixed date, such as a job application, graduation or enlistment.
- They do not know how much preparation they need or whether they can be ready in time.
- They know roughly when they can study each week, but not how to divide that time among exam topics.
- They often miss planned sessions and need to re-plan without starting over.

## 3. Competitive Landscape

| Alternative | Limitation | How License Planner differs |
| --- | --- | --- |
| Generic calendar or to-do apps | The user must decide what to study and when | Plan is derived from diagnostic results and the user's real availability |
| Exam-prep apps with fixed curricula | Same schedule for everyone; no re-planning around missed sessions | Per-topic workload from the user's own results; missed sessions are moved automatically |
| Asking a general chatbot for a plan | Output is free text, not checked against the user's calendar or exam schedule | Backend validates every session against availability and busy events, and saves the plan |

## 4. User Stories

Stories are grouped by the parts of the wireframes:
- **B** Diagnosis and plan
- **C** Daily log and re-planning

Part A of the wireframes (finding a certification) is not part of the product (Section 9.1), so it has no stories.

"Status" shows what the Android app implements now.

**UAT stories (frozen from Iteration 3):** US-B3, US-B5, US-B6, US-C3, US-C4, US-C8 and US-C9. Their test criteria and procedures are in [Testing Documentation → Acceptance Testing](Testing-Documentation#4-acceptance-testing). The other stories are not part of this frozen UAT set. The November 2 task assignment also requested US-B7 insufficient-time recovery, stronger US-B3 allocation checks, and calendar conflict recovery for an existing plan. These additional expectations are retained as planned coverage in Testing Documentation; they do not silently replace the frozen set or establish implementation.

The summary table below is retained. Full Connextra-form stories and Given-When-Then acceptance criteria have been added in Section 4.1.

| ID | Part | As a… | I want to… | So that… | Status |
| --- | --- | --- | --- | --- | --- |
| US-B1 | B | learner | select the certification I am preparing for | the plan uses the right exam topics | Done (Iter 1; Iter 5: three written exams) |
| US-B2 | B | learner | enter my preparation start date and exam date | the plan fits my preparation period | Done (Iter 1) |
| US-B3 | B | learner | describe my level and answer diagnostic questions, including "I don't know yet" | the plan focuses on my weak topics | Done (Iter 4: 18 questions, eight topics; weak topics get more time by code, P10) |
| US-B4 | B | learner | see my results by topic and an estimated preparation time | I know where I stand | Partly done: topic results; AI time estimate not planned for this release |
| US-B5 | B | learner | set the weekday time windows when I can study | sessions are placed only when I am free | Done (Iter 4: several windows per day, overnight windows, week overrides) |
| US-B6 | B | learner | generate a plan and browse it by week and day | I know what to study each day | Done (Iter 1, V01; Iter 5: calendar year/month/week/day views, new plan shown as a preview to confirm or cancel) |
| US-B7 | B | learner | be told when my available time is not enough before the exam, with options such as changing the exam date or adding time | I can fix the input instead of getting a failure | Done: the backend returns an explanation before calling the model (FR-9) and the live app shows it in Korean with 입력 수정하기; the demo flavor also offers an exam-date change (C09-C10) |
| US-C1 | C | learner | choose between creating a new plan and adjusting an existing one on the home screen | I can go straight to what I need | Done (Iter 2; Iter 5: the calendar home offers `+` → 학습 계획 생성, and plans open from the drawer) |
| US-C2 | C | learner | see the list of plans I have generated | I can pick the plan to adjust | Done (Iter 2; saved on the device since Iter 3; Iter 5: plan drawer and 저장된 계획 with D-N and progress) |
| US-C3 | C | learner | select a study session I missed and request an adjustment | the missed session is moved to a new valid time | Done (Iter 2; Iter 5: from the session page, by drag, 자동 수정하기 or 남은 진행도로 일정 다시 짜기, each previewed first) |
| US-C4 | C | learner | see the updated plan, saved to the same plan | I keep one up-to-date plan | Done (Iter 2; Iter 5: preview on the calendar, saved by 적용하기 as one revisioned save) |
| US-C5 | C | learner | see a clear message when there is no plan, an adjustment is in progress, or an error occurs | I know what is happening and what to do next | Done (Iter 2) |
| US-C6 | C | learner | mark today's session as done, partly done or missed, and record how long I studied | the plan reflects what I actually did | Done (Iter 4; Iter 5: progress percent and plan progress against the expected pace; 남은 N분 이어서 공부하기 adds a follow-up session) |
| US-C7 | C | learner | be offered choices when missed work no longer fits before the exam (use a spare day, add time, or postpone the exam) | I decide how to recover | Partly done (Iter 5: remaining re-plan and exam-date change are previewed; diagnosed plans keep recovery time (P9) that re-plans reuse; the three choices are not offered as one decision) |
| US-C8 | C | learner | add my plan to my calendar | I get reminders where I already look | Done (Iter 4: integrated; physical device 2026-11-12; UAT 2026-11-16) |
| US-C9 | C | learner with other commitments | have the app read my phone calendar and place sessions around my existing events | my plan does not conflict with my schedule | Done (Iter 4: conflict review before generation, notices on app open; UAT 2026-11-16; Iter 5: phone events drawn on the calendar, overlap banner on the session page) |
| US-C10 | C | learner | take a short reassessment during my plan and have future sessions follow the new result | my remaining study matches what I still find hard | Done (Iter 5) |
| US-C11 | C | learner | rename and delete plans, and keep my plans separate from other people's | I can find the plan I am using | Done (Iter 5: device token per installation; no account or transfer) |

### 4.1 Connextra User Stories and Acceptance Criteria

The stories below expand the summary in Section 4 without replacing it. Each story follows the Connextra format and has at least one scenario-based acceptance criterion in Given-When-Then form. Status is updated to the branch-specific November 6 snapshot above. Passing assessment input checks does not establish correct weakness-based time allocation.

#### US-B1 — Select a certification

**Story:** As a learner, I want to select the certification I am preparing for, so that my assessment and study plan use the correct exam topics.

**Acceptance criteria:** Given Computer Specialist Level 2 is available, when I start creating a plan, then I can select it and continue to its assessment flow.

#### US-B2 — Set the preparation period

**Story:** As a learner, I want to enter my preparation start date and target exam date, so that my plan fits the time I have before the exam.

**Acceptance criteria:** Given I am entering a preparation period, when I provide a start date before the target exam date, then the app accepts the dates; when the dates are missing or invalid, then it explains what I need to correct before generating a plan.

#### US-B3 — Complete a diagnostic assessment

**Story:** As a learner, I want to describe my experience and answer diagnostic questions, including choosing “I don't know yet,” so that the plan can focus on topics I need to study.

**Acceptance criteria:** Given I have started the assessment, when I submit my answers, then the app shows results based on those answers and treats “I don't know yet” as a valid response.

#### US-B4 — Review topic results and preparation estimate

**Story:** As a learner, I want to see my results by topic and an estimate of preparation time, so that I understand where I stand before planning.

**Acceptance criteria:** Given I have completed the assessment, when I open the results, then the app shows my topic-level results and, when the estimate feature is available, labels preparation hours as an estimate rather than a guarantee.

#### US-B5 — Set weekly study availability

**Story:** As a learner, I want to enter the times I am available to study each week, so that the proposed sessions fit my schedule.

**Acceptance criteria:** Given I am setting weekly availability, when I enter at least one valid study time window, then the app accepts it; when I enter overlapping or invalid times, then it explains the problem and asks me to correct them.

#### US-B6 — Generate and review a study plan

**Story:** As a learner, I want to generate and browse a study plan by week and day, so that I know what to study and when.

**Acceptance criteria:** Given I have selected the certification, completed the assessment, and entered a valid preparation period and availability, when I request a plan, then the app displays study sessions within the preparation period and my available study times, or explains why a plan cannot be produced.

#### US-B7 — Resolve insufficient preparation time

**Story:** As a learner, I want to know when my available time is insufficient and how I can adjust my plan, so that I can revise my exam date or study availability instead of receiving an unexplained failure.

**Acceptance criteria:** Given the requested plan cannot fit the required study topics into the time available, when I request plan generation, then the app explains the shortfall and lets me revise the exam date or available study time before trying again.

#### US-C1 — Choose a plan action

**Story:** As a learner, I want to choose between creating a new plan and adjusting an existing plan, so that I can go directly to the task I need.

**Acceptance criteria:** Given I am on the home screen, when I choose “Create a plan” or “Adjust a plan,” then the app opens the corresponding flow.

#### US-C2 — View generated plans

**Story:** As a learner, I want to see the plans I have generated, so that I can choose which plan to review or adjust.

**Acceptance criteria:** Given I have generated one or more plans on this device, when I open the plan list, then the app shows those plans and lets me select one; when no plans are available, then it shows an empty-state message.

#### US-C3 — Select a missed session for adjustment

**Story:** As a learner, I want to select a study session I missed, so that the app can find another valid time for it.

**Acceptance criteria:** Given I have opened a saved plan, when I select a missed study session and request an adjustment, then the app submits that session for rescheduling and shows progress or a clear error state.

#### US-C4 — Review a saved plan adjustment

**Story:** As a learner, I want to see the adjusted session saved in the same plan, so that I can continue using one up-to-date schedule.

**Acceptance criteria:** Given an adjustment succeeds, when the app refreshes the selected plan, then it shows the moved session in that plan and leaves other plans unchanged.

#### US-C5 — Understand plan and adjustment states

**Story:** As a learner, I want clear messages when there are no plans, an adjustment is in progress, or an error occurs, so that I know what is happening and what to do next.

**Acceptance criteria:** Given the plan list or an adjustment is loading, empty, successful, or has failed, when the app displays its current state, then it identifies the state and provides an appropriate next action, such as retrying or reloading after a conflict.

#### US-C6 — Record daily study progress

**Story:** As a learner, I want to mark a session done, partly done, or missed and record my actual study time, so that my plan can reflect what I completed.

**Acceptance criteria:** Given a study session is scheduled for today, when I record its completion status and actual study time, then the app saves that progress with the session for use in future plan reviews.

#### US-C7 — Choose how to recover when work no longer fits

**Story:** As a learner, I want to choose how to recover when missed work no longer fits before the exam, so that I can decide whether to use a spare day, add study time, or postpone the exam.

**Acceptance criteria:** Given the remaining work cannot fit in my current availability before the exam, when I request recovery options, then the app explains the shortfall and offers the supported choices before changing the plan.

#### US-C8 — Add sessions to a calendar

**Story:** As a learner, I want to add my study sessions to my calendar, so that I can see them alongside my other commitments.

**Acceptance criteria:** Given I am viewing a study plan, when I choose to add sessions to my calendar and approve the requested access, then the app adds the selected sessions or explains why it could not do so.

#### US-C9 — Plan around existing calendar events

**Story:** As a learner with other commitments, I want the app to read the events already in my phone calendar and place study sessions around them, so that my study plan does not conflict with my existing schedule.

**Acceptance criteria:**
- Given I have allowed calendar access and my calendar has events during my study times, when I generate a plan, then no study session overlaps those events and my other study times are still used.
- Given I have not allowed calendar access, when I generate a plan, then the app tells me that my calendar was not checked and creates the plan from the study times I entered.

**Future scope, outside US-C9 acceptance:** saved-plan calendar recovery is specified separately below.

#### US-C10 — Reassess during a plan (Iteration 5)

**Story:** As a learner, I want to take a short reassessment while following my plan and have my future sessions follow the new result, so that my remaining study matches what I still find hard.

**Acceptance criteria:**
- Given a live plan with future unreported study sessions, when I answer the reassessment questions and request a preview, then the app shows which sessions would change topic without moving their times, and nothing is saved yet.
- Given I confirm the preview with 이대로 바꾸기, then the plan saves exactly the previewed topics and adds a record with the date, score and per-topic change; given the preview has expired or the plan changed, then nothing is saved and the app explains why.

#### US-C11 — Manage saved plans (Iteration 5)

**Story:** As a learner, I want to rename and delete my plans and see only the plans made on my phone, so that I can find the plan I am using.

**Acceptance criteria:**
- Given I have several plans, when I open the plan drawer, then I see only plans created on this installation, each with its exam date and D-N.
- Given I delete a plan, then it disappears with 실행 취소 for 8 seconds and is deleted from the server and this device afterwards; given the deletion fails, then the plan reappears with the reason.

**Iteration 5 note on US-C1, US-C3 and US-C4:** the home screen is now the calendar, and an adjustment is confirmed from a calendar preview (적용하기) instead of a separate adjustment screen. The frozen criteria still apply to the outcome: the chosen flow opens, the missed session moves to a valid time, and the same plan is updated.

## 5. User Interface Requirements

The reference is Figma page **01 · 화면 흐름 (기준)**, [overview 2209:2393](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW?node-id=2209-2393). The original A-C concept screens are retained as long-term ideas. Their AI hour estimates, readiness predictions and daily logs are outside the current release.

![Current screen-flow wireframe overview](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-02/images/iter3-wireframe-overview.png)

### 5.1 Current flow (Iteration 5, calendar-first)

The Iteration 5 screens follow the team's web prototype (`calendar-prototype/`) instead of the Figma S/C/V/A frames. Calendar home → `+` 학습 계획 생성 (자격증 선택 → 진단 평가 → 시간·날짜 설정) → 학습 계획 요약 → 일정 미리보기 → 확정 → plan detail and session detail. Re-plans, exam-date changes, moves and reassessment are shown as a preview first.

| Screen | What the user must see |
| --- | --- |
| Calendar home | Year/month/week/day views; study sessions with report status; exam dates; phone events as read-only gray stripes; `!` on sessions with a calendar conflict; a legend (`?`). |
| Plan drawer | Every plan of this installation with exam date and D-N, a visibility switch, a mark when behind; 저장된 계획, 전체 학습 현황. |
| Creation | Three stages with back and ×; a half-hour study-time grid with exact-minute editing and per-week changes. Generation saves the plan before 학습 계획 요약 appears. 일정 미리보기 opens the calendar. 확정 keeps the plan. 이전 단계 returns to the summary, where 삭제하고 돌아가기 removes the plan after confirmation and restores the inputs. |
| Plan detail | Dates and D-N, progress against the expected pace, counts by status, time per topic, sessions, reassessment history; rename, delete (with undo), exam-date change, 남은 진행도로 일정 다시 짜기, export. A disabled action must say why (alpha finding). |
| Session detail | Topic and status, date and time with 날짜·시간 수정 / 자동으로 옮기기, progress choices, overlap banner with 직접 수정하기 / 자동 수정하기, deletion. |
| Change preview | The proposed sessions blink on the calendar with before/after information; 적용하기 saves, 취소 discards; a move that shortens a future block under 30 minutes lists those blocks first. |
| Reassessment | Questions, a preview of topic changes, 이대로 바꾸기, and a read-only record afterwards. |

#### Iteration 3–4 flow (superseded)

Home → certification → preparation/exam dates → experience level → example questions → topic results → weekly study times → generation → weekly/day plan. From Home, saved plans → select a missed session → adjustment → updated plan.

| Screens | What the user must see |
| --- | --- |
| S01-S06 Home and saved plans | Create/adjust actions, plans saved on this device, and loading, empty and storage-error states. |
| C01-C04 Setup and example questions | The supported written exam, valid dates, experience level, question progress and an “I don't know yet” answer. Questions are labeled as authored examples. |
| C05 Results | Topic scores from the example answers. No readiness prediction or preparation-hour estimate. |
| C06 Study times | Start time and duration for each weekday, with invalid or midnight-crossing windows explained. |
| C07-C08 Generation | Progress, an explained failure, retry and input correction. A live capacity failure preserves the inputs. |
| C09-C10 Demo shortfall | The demo warning and exam-date editor preserve the completed assessment and study windows. |
| V01-V03 Plan | Week/day navigation, session topics and actual times, empty days, and explicit demo labeling. |
| A01-A09 Adjustment | Select one missed study session, show progress and result, preserve the earlier plan on failure, and offer explicit reload when the server result is uncertain. |
| E01-E04 Calendar export | Choose a writable calendar, confirm the destination and count, and show full/partial/uncertain results. Export makes one-way copies. Integrated device acceptance is pending. |


**Iteration 4 screens added to the flow** :

| Screen | What the user must see |
| --- | --- |
| Study times (공부 시간) | Every window per weekday with 시간대 추가 / 수정 / 삭제; minutes 1–1439; a window ending the next day is labeled 다음 날. A week picker (`N / M주`) limited to the preparation period; each week is 기본 시간 or its own replacement (이번 주 시간 바꾸기, 이번 주 공부 안 함, 기본 시간으로 되돌리기). |
| Creation draft | Back during setup can save a draft; home then offers 이어서 만들기. |
| Calendar conflict review | Before generation, a conflict offers 겹치지 않게 계획 만들기, 하나씩 확인 and 공부 시간 수정; denied/failed reads show 캘린더 확인 안 됨 with 다시 확인, 취소, 확인 없이 계속. |
| Study report | Under each study row: 공부 기록하기 / 기록 수정하기, available from the session's scheduled day; status plus actual minutes. |
| Manual move | Choose a new date and time; overlap, past time, before start and after exam are refused; outside study windows or over a calendar event needs explicit confirmation. |
| Remaining study re-plan | 남은 공부 다시 계획하기 shows planned / actual / remaining minutes per row and the total, then places all remaining minutes in one batch. |
| Calendar notices | On app open, plans with sessions that now overlap a calendar event show counts; 시간 옮기기 or 그대로 두기. |
| Contextual help, error details, weekly time graph | From the HE fixes (HE-01, HE-12, HE-13). |


### 5.2 Planned flows

Connected calendar editing and recovery (K01–K10) remain planned. Daily progress reporting is available. The original P01–P03 flow also proposed an “already know this” option outside the current check-in.

**Saved-plan calendar recovery:** As a learner, I want to explicitly apply new calendar conflicts to an existing plan so that conflicting study can move without losing other work. Given a new event overlaps a saved session, when I reapply calendar changes, then only conflicting study moves, its topic/duration and nonconflicting rows are preserved, and a no-slot result leaves the original plan unchanged. This future requirement is outside the frozen US-C9 new-plan criteria and has no acceptance pass yet.

### 5.3 Example dates

HE, demo and the planned UAT use preparation start **November 9, 2026** and exam date **November 30, 2026**. Historical test records retain the dates actually used. Figma's November 4-November 29 dates are illustrative screen data, not test inputs. Detailed implementation mappings are in [Design](Design-Documentation#frontend-design).

## 6. Functional Requirements

### 6.1 Plan generation

| ID | Requirement |
| --- | --- |
| FR-1 | The app lists selectable certifications from `GET /api/v1/certifications`. Live supports `computer_specialist_level_2`, `real_estate_agent_first_exam` and `housing_manager_assistant_first_exam`. Demo supports the first only. |
| FR-2 | The app validates that the preparation start date is before the exam date. |
| FR-3 | The app loads diagnostic questions from `GET /api/v1/certifications/{id}/questions`, scores answers locally, and sends the results as `assessment_results`. The user may answer "모르겠음" (I don't know yet). |
| FR-4 | The user sets at least one weekday time window (`HH:MM`–`HH:MM`). Overlapping windows on the same day are rejected. |
| FR-5 | `POST /api/v1/study-plans` returns the plan rows (`schedule_id`, `start_date`, `end_date`, `topic`), the CSV text, and the saved plan identifier `schedule_csv_file`. |
| FR-6 | Study sessions are placed only inside weekly availability, between the preparation start and the exam date, and never overlap busy events. Intervals include the start and exclude the end. |
| FR-7 | The AI agent maps each question to one or more fixed topics with weights summing to 1, and decides date-specific study minutes per topic. The backend validates the result and places it within capacity. |
| FR-8 | Each generated plan is saved as a CSV file. The server keeps the 100 most recent generated plans. |
| FR-9 | **(Iteration 2, P0; merged into `main` in PR #4)** Before calling the model, the backend checks that the available time can hold the required topics. If it cannot, it returns HTTP 422 with a `NOT_ENOUGH_TIME` explanation (usable minutes and required topics) instead of HTTP 502. |
| FR-10 | **(Iteration 2, P0; merged into `main` in PR #4)** After the schedule-building tool succeeds, the agent stops without further tool calls, so the request does not fail on the step limit. |
| FR-26 | **(Iter 4)** The Iteration 4 Computer Specialist diagnostic used 18 authored questions (nine 컴퓨터 일반, nine 스프레드시트 일반) covering eight topics. Reviewed questions have fixed topics; the model may classify only unreviewed ones. |
| FR-27 | **(Iter 4, P10)** For a diagnosed request the model proposes only total and per-date minutes. The backend splits them into topic budgets (one minute per topic, the rest by weight `2 − score/100`, largest-remainder rounding), places each topic in contiguous blocks, and rejects a placement in which a weaker topic receives fewer minutes than a stronger one. |
| FR-28 | **(Iter 4)** A study window is a start time and a duration of 1–1439 minutes and may end on the next day. A weekday may have several windows; effective windows (including next-day spill) must not overlap. |
| FR-29 | **(Iter 4)** `availability_overrides` replaces whole weeks (keyed by Monday); `{}` means no study that week. The accepted base and overrides are returned as `availability_snapshot` and stored with the plan for later adjustment. |
| FR-30 | **(Iter 4)** Before `POST /study-plans`, the app reads the device calendar for the effective study windows and, on conflict, lets the user avoid all conflicts, review them one by one or edit study times. Only busy start/end times are sent; titles, accounts and attendees are never read for comparison. |
| FR-31 | **(Iter 4)** An unfinished creation flow can be saved as a device-local draft and resumed from home. |

### 6.2 Plan list and adjustment

| ID | Requirement |
| --- | --- |
| FR-11 | The home screen offers **Create a plan** and **Adjust a plan**. |
| FR-12 | `GET /api/v1/study-plans` returns saved plans, newest first, each with `schedule_csv_file`, `schedule_csv_url` and `schedules`. An empty store returns an empty list. `?schedule_csv_file=<identifier>` returns only that plan; the app uses it to reload one plan. |
| FR-13 | The app treats `schedule_csv_file` as an opaque plan identifier and never constructs a filename itself. |
| FR-14 | In the adjustment screen the user sees the plan's sessions and selects one missed study session (`study-N`). |
| FR-15 | `POST /api/v1/schedules/adjust` receives `schedule_csv_file`, the target `schedule_id`, the complete displayed schedule, and optionally `weekly_availability`. On the scheduler branch, study-row adjustments also require the original plan's `exam_date` (`YYYY/MM/DD/HH/MM`). Older clients omitting it receive 422; this is a branch-specific compatibility change. |
| FR-16 | A missed study session moves to the earliest valid interval after the latest session of the same topic. Its length, topic and ID stay the same, and all other rows are unchanged. If availability is given or saved, the new interval must fit it. On the scheduler branch, the moved session must end no later than `exam_date`; if no slot fits, HTTP 422 `NOT_ENOUGH_TIME` is returned without changing the saved plan. |
| FR-17 | A cancelled external event (`external-N`) is removed and all other rows are kept. |
| FR-18 | On success the server atomically replaces the selected plan file and returns the updated rows. The plan identifier and download URL do not change. Other plans are not modified. |
| FR-19 | If the submitted schedule differs from the saved file (stale snapshot), or another update was committed first, the server returns **409 `PLAN_CONFLICT`** and writes nothing. |
| FR-20 | If the plan file does not exist, the server returns **404 `PLAN_NOT_FOUND`**. |
| FR-21 | After a timeout, lost connection, unexpected 409 or unreadable response, the result is unknown. The app keeps the earlier rows, never resends the request, and blocks further adjustment of that plan until the user taps **최신 계획 불러오기**, which reloads only that plan from the server. This requirement survives an app restart. |
| FR-22 | The app shows distinct states: no plans, adjusting, adjusted, conflict (reload required), not found, and generic error with retry. It never falls back to demo data silently. |
| FR-23 | **(Iteration 2, saved on the device)** The plan list is stored on the device and survives rotation, closing the app and process death. Each plan keeps its creation inputs and current rows. The `demo` variant and each live server keep separate lists. Uninstalling the app or clearing its data removes the list. |
| FR-32 | **(Iter 4)** Each plan stores `exam_date`, `preparation_start` and `availability_snapshot` in a sidecar file (`.meta.json`) next to its CSV. Automatic and manual moves use the stored deadline; a request value must match it. Plans saved without a sidecar remain viewable, but their study sessions cannot be moved (422; create a new plan). |
| FR-33 | **(Iter 4)** Manual move: `POST /schedules/adjust` with `mode: manual` moves one `study-N` row to `new_start_date` without a model call. Refused: past time, before preparation start, after the exam, overlap with another study row. Allowed only with explicit confirmation: outside study windows (`confirm_outside_availability`), overlapping a calendar row (`confirm_external_overlap`). |
| FR-34 | **(Iter 4)** Remaining-work re-planning: `mode: remaining` places the remaining minutes of several study rows in one deterministic batch from `replan_from` within the plan's stored context. Done rows contribute 0, missed/unreported rows their scheduled minutes, partly done rows the difference. A first-fit failure leaves the plan unchanged. |
| FR-35 | **(Iter 4)** Study reports (done / partly done / missed, positive whole minutes) are stored on the device with the plan and are not sent to the server. A new report is allowed from the session's scheduled local date. |
| FR-36 | **(Iter 4)** On each foreground entry, if read permission already exists, the app checks upcoming study intervals against device events and shows plan-scoped conflict notices. It never requests permission, calls the backend or edits the calendar during this check. |
| FR-37 | **(Iter 5)** Every plan route requires a per-installation device token (`Authorization: Bearer`). The server stores each token's plans separately and returns only that installation's plans. Missing or invalid tokens get 401. |
| FR-38 | **(Iter 5)** `DELETE /study-plans/{filename}` deletes one of this installation's plans (204). The app hides the plan for 8 seconds with undo before sending the deletion. Plan names are device-local (1–40 characters). |
| FR-39 | **(Iter 5)** Additions, deletions, exam-date changes and applied re-plan previews are saved with `mode: batch` and the plan's current revision; a stale revision returns 409 and saves nothing. |
| FR-40 | **(Iter 5)** `remaining_preview` and `automatic_preview` propose placements without saving. The app shows them on the calendar and saves only after 적용하기, after checking that the previewed sessions, minutes and reports have not changed. |
| FR-41 | **(Iter 5)** Reassessment: `GET /certifications/{id}/reassessment-questions`; `mode: reassessment` with `commit: false` returns an agent preview of new topics for future unreported sessions and a signed `preview_token`; `commit: true` saves the signed rows without another model call. An expired preview returns 422 `REASSESSMENT_PREVIEW_EXPIRED`. |
| FR-42 | **(Iter 5)** Automatic placement does not leave or create a study block under 30 minutes. A learner's own move that would do so lists the affected blocks and needs confirmation. |
| FR-43 | **(Iter 5)** Backend-proposed sessions start and end on 5-minute marks; times entered or chosen by the learner are not rounded. |
| FR-44 | **(Iter 5, P9)** Diagnosed live plans with at least six study dates keep every fourth date before the final review and the last 60 minutes of the last study date free, end with a weakest-first final review and split blocks over 60 minutes. Re-plans first keep the same recovery time, then the tail only, then none. |
| FR-45 | **(Iter 5)** Generation, adjustment and reassessment preview are limited per hour per installation, per client IP and per server process; over the limit the server returns 429 with `Retry-After`. |

### 6.3 Calendar behavior

| ID | Requirement and status |
| --- | --- |
| FR-24 | Export copies study sessions from the current plan to a user-selected writable Android calendar. The confirmation identifies the destination and session count; denied access or failed writes are explained. Existing personal events are not exported. Re-export creates new copies and later app adjustments do not update them. Integrated in the Iteration 4 build; physical-device test passed on 2026-11-12 and UAT steps 6.1–6.6 passed on 2026-11-16. |
| FR-25 | Before generating a new plan, the calendar-reading flow lets the user explicitly load busy intervals for the preparation period. Permission denial and an empty calendar allow an informed calendar-free continuation. Personal event titles are not sent to the backend. Integrated in the Iteration 4 build and extended by FR-30/FR-36; physical-device test passed on 2026-11-12 and UAT steps 2.4–2.8 passed on 2026-11-16. |
| FR-46 | A reported session from a past date can move only within that date. Today's sessions can move earlier today. Moving a recorded session to a future date requires consent to reset its report to 미확인. Only a successful date change clears that report. Cancellation and same-day edits preserve it. |
| FR-47 | Show all-day events from recognized holiday calendars without blocking study. Ordinary all-day commitments remain busy. |
| FR-48 | Display Sunday first. Preserve weekly overrides when the display spans two Monday-based storage weeks. |
| FR-49 | Allow a default study alarm and session overrides. Schedule saved sessions only when notification and exact-alarm permissions allow it. |

### 6.4 Build variants

| Variant | Backend | Plan generation | Purpose |
| --- | --- | --- | --- |
| `demoDebug` | None | Local deterministic planner, labeled "demo" on every screen | Evaluation without a backend |
| `liveDebug` | Local `api_server.py` (default `http://10.0.2.2:8000/api/v1`) | OpenRouter model, called by the backend | Development against a local backend |
| `liveRelease` (signed) | Deployed server (**Iter 5:** `https://team2.swpp-2026-b.snu.ac.kr/api/v1`; before 2026-11-30 `http://swpp26t02.147-46-242-174.sslip.io/api/v1`) | OpenRouter model, called by the backend | APK for evaluators and testers, built by the Prod APK workflow |
| `liveEvaluator` **(Iter 5)** | Deployed server (HTTPS) | Same as `liveRelease` | Alpha/beta APK with opt-in Firebase Analytics and Crashlytics; signed by the Evaluator APK workflow |

The `integration` variant and the `--demo` server mode from Iteration 2 were removed.

## 7. Non-Functional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-1 | Security | The OpenRouter API key exists only in the server's environment or `backend/.env`. It is never placed in the app, Git, CI, logs or traces. |
| NFR-2 | Data integrity | Plan updates use atomic file replacement and a digest check after the agent runs. A failed update leaves the original file unchanged. |
| NFR-3 | Concurrency | Within one server process, competing updates to the same plan cannot overwrite each other; only one is committed. |
| NFR-4 | Responsiveness | Plan generation may take tens of seconds. The app request timeout is 120 seconds, and the app shows a loading state. |
| NFR-5 | Reproducibility | The `demo` variant runs without a backend or credentials. The signed `liveRelease` APK runs the full flow against the deployed server with no local setup. |
| NFR-6 | Testability | Every PR to `main` passes CI: backend unit and API tests, Android unit tests for the `demo` and `live` variants, FE ↔ BE contract check, build and lint. See [Testing Documentation](Testing-Documentation). |
| NFR-7 | Compatibility | Android minSdk 26, target SDK 36. Backend uses only the Python standard library (Python 3.14). |
| NFR-8 | Network security | **(Iter 5)** The app reaches the API only over HTTPS; the school gateway terminates TLS and forwards to Nginx on the team VM, and release builds allow no cleartext traffic. The backend listens on `127.0.0.1:8000`. (Before Iteration 5: cleartext HTTP to the deployed host only.) |
| NFR-9 | Privacy | Calendar import must be limited to busy intervals and temporary IDs; personal titles remain on the device. The shared HTTP evaluation server provides no private storage or user isolation; personal calendar use requires an access-control and retention decision. |
| NFR-10 | Telemetry **(Iter 5)** | Only evaluator builds contain Firebase. Analytics is off until the tester opts in; crash reports need a separate send. Events carry no answers, plan contents, calendar details, exact schedule times or credentials. |

### Privacy and retention limits

Calendar import is limited to busy start/end times and temporary identifiers; personal titles must remain on the phone. Busy times can still reveal a person's routine. The current public HTTP server has no authentication or per-user isolation: its plan-list and CSV routes expose stored rows, including external busy intervals. It is a shared evaluation deployment and does not provide private calendar storage. Authentication, access control and an appropriate retention policy remain required decisions before personal use.

FR-8's 100-plan limit applies to the shared server, not to each person. Further generation can remove an older server CSV while the device still has its local plan. Reload/adjustment can then return 404; a local saved plan is not a server backup. The November 6 read-only check and its limits are in [Testing §2.2](Testing-Documentation#22-results).

## 8. Plan Generation Performance (Iteration 2)

Plan generation from the Iteration 1 demo (`iteration-1-demo` branch) was evaluated with two primary metrics:

1. **Time distribution:** the standard deviation of the share of each available window that is used for study.
2. **Topic distribution:** the correlation coefficient between the time allocated to each topic and the diagnostic results for that topic.

Results, the reproduction procedure and the prioritized improvements are in the [License Planner Task 3 performance report](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/66a225d8dee66b946887da7231fe397c87a92d4d/docs/performance/License_Planner_Task3_Report_KO.pdf) (Korean). Summary:
- 77/85 live runs succeeded (90.6%), and every successful plan was valid.
- Weak topics received more time (r ≈ −0.82 to −1.00).
- All 8 failures were HTTP 502 from the agent step limit, 5 of them on a 1-minute-capacity input.

See [Testing Documentation §3](Testing-Documentation#3-ai-module-testing).

The P0 improvements from the report became requirements FR-9 and FR-10 and were merged into `main` in PR #4 (`882f060`). These measurements used Gemini; the backend now uses an OpenRouter model, and the Iteration 3 AI evaluation is reported in [Testing Documentation §3](Testing-Documentation#3-ai-module-testing).

## 9. Scope Limits and Open Decisions

### 9.1 Not supported

These are decided. The app does not do them.

- **Exam scope.** Live covers the three exams listed in §1. Practical exams and other qualifications are outside this release.
- **Finding a certification (wireframe part A; former US-A1–A3):** job-posting analysis, certification recommendations and the certification path overview were removed in Iteration 3 because they could not be built reliably within the course schedule. The user starts by choosing the certification.
- **User accounts:** there is no login. **(Iter 5)** A per-installation device token keeps each installation's plans separate on the server, but it is not an account: there is no sign-in, recovery or transfer to another phone, and reinstalling loses access to earlier plans.
- **Validated diagnostic:** the questions are authored examples, not an official or validated diagnostic.

### 9.2 Known limitations

- **Weak-topic allocation:** the November 4 evaluation failed its 80% weakest-topic target (48.4%). P10 enforces the order in code; the November 15 frozen re-evaluation passed T5 at 100%. **Iteration 4 baseline before P9:** 37.2% of sessions are under 15 minutes and median utilization is 30.8%; whether the model's total workload is enough preparation is not established. See [Testing §3](Testing-Documentation#3-ai-module-testing).
- **(Iter 4) Plan explanation:** UAT cycle 1 testers could not see per-topic totals and had to add minutes by hand (steps 1.9, 1.16). **(Iter 5)** Time per topic is now shown; alpha testers still asked why time was split this way and why a re-plan chose its time. PR #31 adds allocation reasons when supported by the server. Explanations for individual moves remain an open issue.
- **(Iter 4) Review rounds (HE-14):** implemented on the HE branch but not part of the integrated build; how much of the entered time to use is an open decision (9.3). **(Iter 5)** P9 recovery time, the final review and the 30-minute minimum (FR-42, FR-44) address fragmentation and slack; the limit-or-target question remains open.
- **(Iter 4) Study reports** live only on the device; reinstalling or clearing app data removes them.
- **(Iter 4) Re-export** of the same plan creates duplicate calendar copies; the app warns before exporting again.
- **Exam-date bound on adjustment:** the older evaluated API moved 4/14 adjusted sessions past the exam. The scheduler branch adds a required request `exam_date` and a deterministic bound (`7b4ad3f`), with a November 6 signed-APK/public-server emulator retest. The CSV still does not persist the deadline; the API relies on the client-supplied date. No full 37-case rerun is recorded after this fix.
- **Calendar integration:** one-way export, reported event reading, busy-interval scheduling and connected calendar-edit recovery are distinct. No integrated physical-device US-C9 pass is established.
- **HTTP 307:** intermittent adjustment failure was observed on a physical device. Later non-reproduction does not identify a cause or establish a fix. **(Iter 5, resolved)** The 307 (and later 302) responses were injected on the cleartext network path and never reached the server; moving the API to HTTPS removed them (80 of 80 HTTPS checks on 2026-11-30). APKs built before 2026-11-30 still use the old host.
- **(Iter 5) Connection reset:** one alpha tester saw an intermittent `java.net.SocketException: Connection reset`, apparently on the first request, even with the HTTP/1.1 client. The beta event totals do not show per-operation failure rates.
- **(Iter 5) Shared per-IP limit:** all phones reach the server through the school gateway, so the per-IP admission limit (FR-45) is effectively shared by every tester.
- **Release provenance:** results from different branches/APKs are not interchangeable. The November 6 live record identifies signed APK source `5216f41`; the November 4 AI evaluation leaves the actual server revision and model unknown.

### 9.3 Open decisions

- **Computer Specialist question bank (Iteration 4):** 18 authored questions sample every major section of the 2024–2026 written syllabus with one to four items each, so one answer can move a topic score a long way. Teammate content review pending; the 2027 syllabus update is planned separately.
- **(Iter 4) Use of entered study time:** the model's workload leaves spare time (median utilization 30.8%). The beta did not establish whether learners mean entered time as a limit or a target before review rounds or a minimum workload are adopted.
- **(Iter 5) Fixed schedule vs. flexible goals:** all three alpha testers said a fixed timetable would be hard to follow, and one suggested deadline-style goals instead; only two of six logged three active days. The cause remains unresolved.
- **Additional exam coverage.** All three optional S7 attempts succeeded. The sample cannot establish question quality for each exam.
- **Re-planning rule:** the wireframes move missed time to the nearest free slot before the exam; the backend moves it after the latest session of the same topic (FR-16). US-C7 remains partial because the app does not present all recovery options together.
