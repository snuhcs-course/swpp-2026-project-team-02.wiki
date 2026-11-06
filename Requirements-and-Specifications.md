# Requirements & Specifications

> **Revision history**
>
> | Version | Date | Changes |
> | --- | --- | --- |
> | Iteration 1 | 2026-10-09 | Initial MVP: certification selection, diagnostic assessment, weekly availability, AI study-plan generation |
> | Iteration 2 | 2026-10-19 | Added plan list, missed-session selection, plan adjustment and saving, conflict/timeout handling, and the deterministic integration demo. Recorded the plan-generation performance results and P0 improvements. |
> | Iteration 2 follow-up | 2026-10-22 | Updated P0 plan-generation improvement status from Git history: implemented on `feat/iteration2-plan-adjustment`; the `iteration-2-demo` snapshot remains at `f1cc42e`. |
> | 2.2 | 2026-10-22 | Added full Connextra-form user stories and Given-When-Then acceptance criteria. Existing requirements and implementation details are retained. |
> | 2.3 | 2026-10-22 | Clarified that the current MVP supports only the Computer Specialist Level 2 written exam and that additional certifications are a post-MVP extension. |
> | 3.0 | 2026-11-02 | Added US-C9 (plan around existing calendar events). Selected the seven user stories for the User Acceptance Test (UAT); they are frozen from Iteration 3. |
> | 3.1 | 2026-11-02 | Removed US-A1 (job-posting analysis) and US-A2 (certification recommendations) from scope. Rewrote the abstract, customer and competitive landscape to match. Split Section 9 into decided limits, known limitations and open decisions, and removed outdated items. Replaced "MVP" wording with the supported scope. |
> | 3.2 | 2026-11-02 | Removed US-A3 and all practical-exam (실기) content: the app does not show stages it does not support. Brought requirements in line with `iteration-3-pr4-base`: OpenRouter model, plans saved on the device, `demo`/`live` variants only (the `integration` variant and `--demo` server were removed), merged FR-9/FR-10, explicit reload after an uncertain adjustment, deployment. |
> | 3.3 | 2026-11-06 | Recorded branch-specific calendar/export and scheduler status, the completed AI evaluation and remaining verification gaps. Preserved the frozen UAT set and recorded additional November 2 expectations separately. |

## 1. Project Abstract

License Planner turns a certification goal into a **personal study plan that fits the user's real schedule** and adapts when they fall behind. The user chooses a certification, answers a short diagnostic, and sets the times they can study. The app combines the diagnostic results with the user's availability and existing phone calendar events, and aims to produce a day-by-day plan in which weaker topics get more time. This personalization goal was not met consistently in the Iteration 3 evaluation (Section 9.2). When the user misses a session, the app moves it to another valid time and keeps one up-to-date plan, which can also be added to the phone calendar.

The product flow, designed in the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2005-260), is:

1. Choose the certification.
2. Run a diagnostic assessment for it.
3. Show the diagnostic results by topic.
4. Set the times the user can study; existing calendar events are taken into account.
5. Generate a study plan and, optionally, add it to the phone calendar.
6. Daily check-in and re-planning.

**Supported scope.** The app supports one certification: the **컴퓨터활용능력 2급 (Computer Specialist Level 2) written exam (필기)**. Other certifications and the practical exam (실기) are not supported (see Section 9).

- The user enters a preparation start date and an exam date, answers a short diagnostic, and sets weekly study windows.
- The backend computes topic-level strengths and weaknesses. An AI model decides how much to study per topic and per date.
- The backend places the sessions inside the user's available time, outside existing events.

**Iteration 3** deploys the backend to the course server and saves plans on the device so they survive an app restart. One-way calendar export is implemented on its feature branch; calendar reading is reported implemented on a separate local branch. The deterministic scheduler and its exam-date adjustment guard are implemented on `iteration-3-scheduler`. Integrated physical-device acceptance remains pending; these changes must not be treated as a single verified release. See the snapshot below.

**Iteration 2** added a first version of step 6: the user opens a saved plan, selects a study session they missed, and the session is moved to a new valid time and saved to the same plan.

### Iteration 3 snapshot — 2026-11-06

| Area | Source and status | Evidence boundary |
| --- | --- | --- |
| Shared baseline | `main` at `dbf31ef`; PR #8 supplies deployment/HE work and [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/10) merges the AI evaluation | Merging evaluation documentation does not fix the measured quality failures. |
| Calendar export (US-C8) | `feat/calendar-export` at `bf72249`, including implementation `11dae93`; export integration and emulator-provider checks reported November 4 | One-way copies only; physical-device acceptance of the final integrated APK is not established. |
| Scheduler and adjustment (US-C3/C4, US-C9 input handling) | [PR #11](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/11), `iteration-3-scheduler` at `66a225d`, open at this review | Fixed busy-interval API checks, CI and a separate November 6 signed-APK/public-server emulator record exist. |
| Calendar reading (US-C9) | November 6 report by 손훈일: local `codex/iteration-3-calendar-read`, `3093bde` | Reported implementation and emulator-provider checks; no matching remote branch was found in this review. Source and physical-device integration remain unverified here. |
| P13 demo build | Signed source `5216f41`, Prod APK #34; November 6 18:11 physical-device demo reported by 남경민; [guide](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/dbb007028c31ae8e2a3eb35cafc155e4caeffe1e/docs/iter3-demo/README.md) merged in [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-02/pull/12) | This APK excludes calendar export and reading. The demo does not establish US-C8/US-C9 acceptance. |
| AI quality | [37-case evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/d8f5de89d5ef33eb7581ca9ae3d040137dd7ee12/docs/iter3-ai-eval/RESULTS.md), November 4 | Overall FAIL: weakest-topic priority 48.4% against 80%; no same-protocol post-fix rerun is recorded. |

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

**UAT stories (frozen from Iteration 3):** US-B3, US-B5, US-B6, US-C3, US-C4, US-C8 and US-C9. Their test criteria and procedures are in [Testing Documentation → Acceptance Testing](Testing-Documentation#4-acceptance-testing). The other stories are not part of this frozen UAT set. The November 2 KakaoTalk assignment also requested US-B7 insufficient-time recovery, stronger US-B3 allocation checks, and US-C9 conflict recovery for an existing plan. These additional expectations are retained as planned coverage in Testing Documentation; they do not silently replace the frozen set or establish implementation.

The summary table below is retained. Full Connextra-form stories and Given-When-Then acceptance criteria have been added in Section 4.1.

| ID | Part | As a… | I want to… | So that… | Status |
| --- | --- | --- | --- | --- | --- |
| US-B1 | B | learner | select the certification I am preparing for | the plan uses the right exam topics | Done (Iter 1; one certification is supported) |
| US-B2 | B | learner | enter my preparation start date and exam date | the plan fits my preparation period | Done (Iter 1) |
| US-B3 | B | learner | describe my level and answer diagnostic questions, including "I don't know yet" | the plan focuses on my weak topics | Done (Iter 1, wireframe 05) |
| US-B4 | B | learner | see my results by topic and an estimated preparation time | I know where I stand | Partly done: topic results; AI time estimate planned (wireframe 06) |
| US-B5 | B | learner | set the weekday time windows when I can study | sessions are placed only when I am free | Done (Iter 1, wireframe 07) |
| US-B6 | B | learner | generate a plan and browse it by week and day | I know what to study each day | Done (Iter 1, wireframe 08) |
| US-B7 | B | learner | be told when my available time is not enough before the exam, with options such as changing the exam date or adding time | I can fix the input instead of getting a failure | Done: the backend returns an explanation before calling the model (FR-9) and the live app shows it in Korean with 입력 수정하기; the demo flavor also offers an exam-date change (wireframe 07a) |
| US-C1 | C | learner | choose between creating a new plan and adjusting an existing one on the home screen | I can go straight to what I need | Done (Iter 2) |
| US-C2 | C | learner | see the list of plans I have generated | I can pick the plan to adjust | Done (Iter 2; saved on the device since Iter 3) |
| US-C3 | C | learner | select a study session I missed and request an adjustment | the missed session is moved to a new valid time | Done (Iter 2; wireframe 09–10 in simplified form) |
| US-C4 | C | learner | see the updated plan, saved to the same plan | I keep one up-to-date plan | Done (Iter 2) |
| US-C5 | C | learner | see a clear message when there is no plan, an adjustment is in progress, or an error occurs | I know what is happening and what to do next | Done (Iter 2) |
| US-C6 | C | learner | mark today's session as done, partly done or missed, and record how long I studied | the plan reflects what I actually did | Planned (wireframe 09, 09b) |
| US-C7 | C | learner | be offered choices when missed work no longer fits before the exam (use a spare day, add time, or postpone the exam) | I decide how to recover | Planned (wireframe 08a, 10a) |
| US-C8 | C | learner | add my plan to my calendar | I get reminders where I already look | Implemented on export branch; emulator integration reported, final physical-device acceptance pending |
| US-C9 | C | learner with other commitments | have the app read my phone calendar and place sessions around my existing events | my plan does not conflict with my schedule | Partial: scheduler verified with fixed inputs; reader reported on local branch; integrated device acceptance pending |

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
- **Additional target from the November 2 coordination:** Given a new calendar event overlaps a saved study session, when I explicitly reapply calendar changes, then the conflicting study is moved to a valid free time while nonconflicting study, topics and durations remain unchanged; if no time fits, the original plan is preserved with an explanation. This saved-plan calendar recovery remains planned, not established by reading events for a new plan.

## 5. User Interface Requirements

The screens below come from the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2005-260) (frame "flow"). They define what each screen must show and how the user moves between screens. Screen IDs match the wireframe labels and the user stories in Section 4. The implementation status of every wireframe is tracked in [Design Documentation → Frontend Design](Design-Documentation#frontend-design).

### 5.1 Overall flow

The wireframes are split into three parts:

- **A. Find a certification:** 01 Goal → 02 Posting vs. resume → 03 Feasible certifications → 04 컴활 2급 pathway. Part A is not part of the product (Section 9.1). The app starts with a certification selection that offers only 컴퓨터활용능력 2급 필기 and then goes to part B. Only the exam-date editor from 04a/04b is used, in the shortfall flow.
- **B. Diagnosis and plan:** 05 Diagnostic → 06 Results → 07 Study time → 08 Plan. Two edge-case screens belong here: 07a Not enough time and 08a Plan no longer fits.
- **C. Daily log and re-planning:** 09 Today → 09b Log partial study → 10 Plan updated, with 10a Missed work does not fit as the edge case.

The wireframes also set a few rules for every screen. Content produced by AI, such as time estimates and study tips, is shown in a dashed box labeled AI; everything else is computed by deterministic code. Decisions such as "not enough time" or "no free slot" never depend on the AI. Changing the exam date keeps the completed diagnosis. Each screen has one primary action, a full-width dark button at the bottom.

### 5.2 Key screens

**B-05 Diagnostic.** One question per screen, with a progress bar and the topic name. The user can choose "아직 모르겠어요" (I don't know yet) instead of guessing.

**B-06 Results.** Score per topic, with the weakest topic marked. An AI box estimates preparation hours before and after the diagnosis, per topic. Primary action: "공부 시간 정하기" (set study time).

**B-07 Study time / B-07a Not enough time.** Hours per weekday with − / + controls, plus one spare day. A summary shows weekly study time, the planned finish date and whether the exam date is reachable. If the time is not enough, 07a explains the shortfall and offers "시험 일정 바꾸기" (change exam date) or "공부 시간 늘리기" (add study time).

**B-08 Plan.** A milestone timeline (start → study → exam) and this week's sessions. Each session shows its topic and length, with an AI study tip. Actions: add sessions to the calendar, or view the full plan.

**C-09 Today → C-10 Plan updated.** The user marks today's session as done, partly done (and logs minutes in 09b) or missed. The app then shows where the missed time moved, with "확인" (confirm), "다른 날 고르기" (pick another day) and "되돌리기" (undo).

**B-08a / C-10a Recovery choices.** When missed work no longer fits before the exam, the user chooses how to recover: use a spare day, add weekly hours, or postpone the exam. The plan is updated only after the user confirms.

### 5.3 Implementation status

The app implements B-05 to B-08, a simplified C-09 and C-10, and the B-07a shortfall case:
- a home screen with **Create a plan** and **Adjust a plan**
- a plan list of plans saved on the device
- an adjustment screen where the user selects one missed session

In the `live` variant the shortfall is the backend's explanation shown on the generation error screen; the `demo` variant shows the 07a screen with an exam-date editor. Calendar export (B-08) is implemented on the export branch, with emulator-provider evidence and final integrated physical-device acceptance pending. Calendar reading is a separate reported local-branch feature, not connected synchronization. The AI hour estimate (B-06), AI study tips (B-08), daily check-in, partial-study logging and the recovery choices (09b, 08a, 10a) are planned. Per-screen status is in [Design Documentation → Frontend Design](Design-Documentation#frontend-design).

## 6. Functional Requirements

### 6.1 Plan generation

| ID | Requirement |
| --- | --- |
| FR-1 | The app lists selectable certifications from `GET /api/v1/certifications`. Only `computer_specialist_level_2` is enabled. |
| FR-2 | The app validates that the preparation start date is before the exam date. |
| FR-3 | The app loads diagnostic questions from `GET /api/v1/certifications/{id}/questions`, scores answers locally, and sends the results as `assessment_results`. The user may answer "모르겠음" (I don't know yet). |
| FR-4 | The user sets at least one weekday time window (`HH:MM`–`HH:MM`). Overlapping windows on the same day are rejected. |
| FR-5 | `POST /api/v1/study-plans` returns the plan rows (`schedule_id`, `start_date`, `end_date`, `topic`), the CSV text, and the saved plan identifier `schedule_csv_file`. |
| FR-6 | Study sessions are placed only inside weekly availability, between the preparation start and the exam date, and never overlap busy events. Intervals include the start and exclude the end. |
| FR-7 | The AI agent maps each question to one or more fixed topics with weights summing to 1, and decides date-specific study minutes per topic. The backend validates the result and places it within capacity. |
| FR-8 | Each generated plan is saved as a CSV file. The server keeps the 100 most recent generated plans. |
| FR-9 | **(Iteration 2, P0; merged into `main` in PR #4)** Before calling the model, the backend checks that the available time can hold the required topics. If it cannot, it returns HTTP 422 with a `NOT_ENOUGH_TIME` explanation (usable minutes and required topics) instead of HTTP 502. |
| FR-10 | **(Iteration 2, P0; merged into `main` in PR #4)** After the schedule-building tool succeeds, the agent stops without further tool calls, so the request does not fail on the step limit. |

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

### 6.3 Calendar behavior

| ID | Requirement and status |
| --- | --- |
| FR-24 | Export copies study sessions from the current plan to a user-selected writable Android calendar. The confirmation identifies the destination and session count; denied access or failed writes are explained. Existing personal events are not exported. Re-export creates new copies and later app adjustments do not update them. Implemented on the export branch; final integrated physical-device acceptance pending. |
| FR-25 | Before generating a new plan, the calendar-reading flow lets the user explicitly load busy intervals for the preparation period. Permission denial and an empty calendar allow an informed calendar-free continuation. Personal event titles are not sent to the backend. Reported implemented at local `3093bde`; recurrence, all-day handling and request mapping require source and integrated device verification before US-C9 is accepted. |

### 6.4 Build variants

| Variant | Backend | Plan generation | Purpose |
| --- | --- | --- | --- |
| `demoDebug` | None | Local deterministic planner, labeled "demo" on every screen | Evaluation without a backend |
| `liveDebug` | Local `api_server.py` (default `http://10.0.2.2:8000/api/v1`) | OpenRouter model, called by the backend | Development against a local backend |
| `liveRelease` (signed) | Deployed server (`http://swpp26t02.147-46-242-174.sslip.io/api/v1` in the evaluator APK) | OpenRouter model, called by the backend | APK for evaluators and testers, built by the Prod APK workflow |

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
| NFR-8 | Network security | The deployed server is reachable only through Nginx on port 80; the backend listens on `127.0.0.1:8000`. Because the course server uses HTTP, the release APK allows cleartext traffic only to the deployed host. |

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

- **Other certifications and the practical exam (실기):** the app plans for the 컴퓨터활용능력 2급 written exam (필기) only and does not show other certifications or exam stages it cannot plan for.
- **Finding a certification (wireframe part A; former US-A1–A3):** job-posting analysis, certification recommendations and the certification path overview were removed in Iteration 3 because they could not be built reliably within the course schedule. The user starts by choosing the certification.
- **User accounts:** there is no login or per-user storage. Plans are saved on the device, and the server stores all plans in shared files.
- **Validated diagnostic:** the questions are authored examples, not an official or validated diagnostic.

### 9.2 Known limitations

- **Weak-topic allocation:** the November 4 evaluation failed its 80% weakest-topic-priority target (44/91, 48.4%). Passing schedule constraints does not establish pedagogical adequacy. See [Testing §3](Testing-Documentation#3-ai-module-testing).
- **Exam-date bound on adjustment:** the older evaluated API moved 4/14 adjusted sessions past the exam. The scheduler branch adds a required request `exam_date` and a deterministic bound (`7b4ad3f`), with a November 6 signed-APK/public-server emulator retest. The CSV still does not persist the deadline; the API relies on the client-supplied date. No full 37-case rerun is recorded after this fix.
- **Calendar integration:** one-way export, reported event reading, busy-interval scheduling and connected calendar-edit recovery are distinct. No integrated physical-device US-C9 pass is established.
- **HTTP 307:** intermittent adjustment failure was observed on a physical device. Later non-reproduction does not identify a cause or establish a fix.
- **Release provenance:** results from different branches/APKs are not interchangeable. The November 6 live record identifies signed APK source `5216f41`; the November 4 AI evaluation leaves the actual server revision and model unknown.

### 9.3 Open decisions

- **Question bank:** five authored spreadsheet questions; computer-general questions are missing. Whether and how to expand it is undecided.
- **Re-planning rule:** the wireframes move missed time to the nearest free slot before the exam; the backend moves it after the latest session of the same topic (FR-16). To be reconciled when US-C7 is built.
