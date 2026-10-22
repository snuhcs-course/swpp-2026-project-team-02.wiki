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

## 1. Project Abstract

License Planner helps a job seeker find out **which certification they can realistically earn before a deadline**, and then turns that goal into a personal study plan that adapts when they fall behind.

The full product flow, designed in the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2005-260), is:

1. Paste a job posting (and optionally a resume).
2. AI extracts the required skills.
3. Show the certifications that can be earned before the deadline.
4. Run a diagnostic assessment for the chosen certification (컴퓨터활용능력 2급 필기).
5. Show the diagnostic results.
6. The user sets the times they can study.
7. Generate a study plan.
8. Daily check-in and re-planning.

**MVP scope.** The MVP focuses on steps 4–7 for one certification: the **컴퓨터활용능력 2급 (Computer Specialist Level 2) written exam (필기)**.

The current MVP is limited to this one written-exam certification. Support for additional certifications is planned as a post-MVP extension; it is not part of the current MVP commitment.

- The user enters a preparation start date and an exam date, answers a short diagnostic, and sets weekly study windows.
- The backend computes topic-level strengths and weaknesses. An AI agent (Gemini) decides how much to study per topic and per date.
- The backend places the sessions inside the user's available time, outside existing events.

**Iteration 2** adds a first version of step 8: the user opens a saved plan, selects a study session they missed, and the session is moved to a new valid time and saved to the same plan.

## 2. Customer

- **Job seekers and students** who need a certification for a specific job posting or application deadline.
- They do not know which certification fits the posting or whether they can pass it in time.
- They know roughly when they can study each week, but not how to divide that time among exam topics.
- They often miss planned sessions and need to re-plan without starting over.

## 3. Competitive Landscape

| Alternative | Limitation | How License Planner differs |
| --- | --- | --- |
| Generic calendar or to-do apps | The user must decide what to study and when | Plan is derived from diagnostic results and the user's real availability |
| Exam-prep apps with fixed curricula | Same schedule for everyone; no re-planning around missed sessions | Per-topic workload from the user's own results; missed sessions are moved automatically |
| Job sites listing "preferred certifications" | Do not say whether the user can earn one before the deadline | Starts from the posting and the deadline, then checks feasibility (planned, step 3) |
| Asking a general chatbot for a plan | Output is free text, not checked against the user's calendar or exam schedule | Backend validates every session against availability and busy events, and saves the plan |

## 4. User Stories

Stories are grouped by the three parts of the wireframes:
- **A** Find a certification
- **B** Diagnosis and plan
- **C** Daily log and re-planning

"Status" shows what the Android app implements now.

The summary table below is retained. Full Connextra-form stories and Given-When-Then acceptance criteria have been added in Section 4.1.

| ID | Part | As a… | I want to… | So that… | Status |
| --- | --- | --- | --- | --- | --- |
| US-A1 | A | job seeker | paste a job posting and optionally my resume | the app can find the skills the posting asks for | Planned (wireframe 01–02) |
| US-A2 | A | job seeker | see which certifications I can earn before my deadline, with exam dates and estimated study time | I pick a goal that is realistic | Planned (wireframe 03) |
| US-A3 | A | job seeker | see the written and practical exam path for a certification | I understand both stages before I start | Planned (wireframe 04) |
| US-B1 | B | learner | select the certification I am preparing for | the plan uses the right exam topics | Done (Iter 1; MVP has one certification) |
| US-B2 | B | learner | enter my preparation start date and exam date | the plan fits my preparation period | Done (Iter 1) |
| US-B3 | B | learner | describe my level and answer diagnostic questions, including "I don't know yet" | the plan focuses on my weak topics | Done (Iter 1, wireframe 05) |
| US-B4 | B | learner | see my results by topic and an estimated preparation time | I know where I stand | Partly done: topic results; AI time estimate planned (wireframe 06) |
| US-B5 | B | learner | set the weekday time windows when I can study | sessions are placed only when I am free | Done (Iter 1, wireframe 07) |
| US-B6 | B | learner | generate a plan and browse it by week and day | I know what to study each day | Done (Iter 1, wireframe 08) |
| US-B7 | B | learner | be told when my available time is not enough before the exam, with options such as changing the exam date or adding time | I can fix the input instead of getting a failure | Demo flavor done; backend capacity pre-check implemented on `feat/iteration2-plan-adjustment` (Iter 2 P0, wireframe 07a) |
| US-C1 | C | learner | choose between creating a new plan and adjusting an existing one on the home screen | I can go straight to what I need | Done (Iter 2) |
| US-C2 | C | learner | see the list of plans I have generated | I can pick the plan to adjust | Done (Iter 2) |
| US-C3 | C | learner | select a study session I missed and request an adjustment | the missed session is moved to a new valid time | Done (Iter 2; wireframe 09–10 in simplified form) |
| US-C4 | C | learner | see the updated plan, saved to the same plan | I keep one up-to-date plan | Done (Iter 2) |
| US-C5 | C | learner | see a clear message when there is no plan, an adjustment is in progress, or an error occurs | I know what is happening and what to do next | Done (Iter 2) |
| US-C6 | C | learner | mark today's session as done, partly done or missed, and record how long I studied | the plan reflects what I actually did | Planned (wireframe 09, 09b) |
| US-C7 | C | learner | be offered choices when missed work no longer fits before the exam (use a spare day, add time, or postpone the exam) | I decide how to recover | Planned (wireframe 08a, 10a) |
| US-C8 | C | learner | add my plan to my calendar | I get reminders where I already look | Planned (wireframe 08) |

### 4.1 Connextra User Stories and Acceptance Criteria

The stories below expand the summary in Section 4 without replacing it. Each story follows the Connextra format and has at least one scenario-based acceptance criterion in Given-When-Then form. Status is as of 2026-10-22.

#### US-A1 — Extract skills from a job posting

**Story:** As a job seeker, I want to provide a job posting and optionally my resume, so that the app can identify the skills required for the role.

**Acceptance criteria:** Given I have entered a job posting, when I request an analysis, then the app shows the skills it identified and indicates when the text could not be analyzed.

#### US-A2 — Find feasible certifications

**Story:** As a job seeker, I want to see certifications that fit my career goal and deadline, so that I can choose a realistic certification to pursue.

**Acceptance criteria:** Given the app has a career goal, deadline, and supported certification information, when I request recommendations, then it shows relevant options with available exam information and preparation estimates and identifies information that is unavailable or unverified.

#### US-A3 — Understand the certification path

**Story:** As a learner, I want to see the stages of a certification, so that I understand which exam I am preparing for.

**Acceptance criteria:** Given I select a supported certification, when I open its overview, then the app shows its written and practical exam stages and distinguishes supported planning from stages not yet supported by the app.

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

**Acceptance criteria:** Given I have generated one or more plans during the current app process, when I open the plan list, then the app shows those plans and lets me select one; when no plans are available, then it shows an empty-state message.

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

## 5. User Interface Requirements

The screens below come from the team's [Figma wireframes](https://www.figma.com/design/bBGUci8yPyPwFP6dHnUszW/License-Planner-%E2%80%94-Team-2-Basic-Wireframes--Copy-?node-id=2005-260) (frame "flow"). They define what each screen must show and how the user moves between screens. Screen IDs match the wireframe labels and the user stories in Section 4. The implementation status of every wireframe is tracked in [Design Documentation → Frontend Design](Design-Documentation#frontend-design).

### 5.1 Overall flow

The wireframes are split into three parts:

- **A. Find a certification (planned):** 01 Goal → 02 Posting vs. resume → 03 Feasible certifications → 04 컴활 2급 pathway. Choosing a certification leads to part B.
- **B. Diagnosis and plan (MVP):** 05 Diagnostic → 06 Results → 07 Study time → 08 Plan. Two edge-case screens belong here: 07a Not enough time and 08a Plan no longer fits.
- **C. Daily log and re-planning:** 09 Today → 09b Log partial study → 10 Plan updated, with 10a Missed work does not fit as the edge case.

The wireframes also set a few rules for every screen. Content produced by AI, such as time estimates and study tips, is shown in a dashed box labeled AI; everything else is computed by deterministic code. Decisions such as "not enough time" or "no free slot" never depend on the AI. Changing the exam date keeps the completed diagnosis (04a/04b). Each screen has one primary action, a full-width dark button at the bottom.

### 5.2 Key screens

**B-05 Diagnostic.** One question per screen, with a progress bar and the topic name. The user can choose "아직 모르겠어요" (I don't know yet) instead of guessing.

**B-06 Results.** Score per topic, with the weakest topic marked. An AI box estimates written-exam preparation hours before and after the diagnosis, per topic. Practical-exam time is shown as a general estimate only. Primary action: "공부 시간 정하기" (set study time).

**B-07 Study time / B-07a Not enough time.** Hours per weekday with − / + controls, plus one spare day. A summary shows weekly study time, the planned finish date and whether the exam date is reachable. If the time is not enough, 07a explains the shortfall and offers "시험 일정 바꾸기" (change exam date) or "공부 시간 늘리기" (add study time).

**B-08 Plan.** A milestone timeline (start → written study → written exam → practical study → practical exam → deadline) and this week's sessions. Each session shows its topic and length, with an AI study tip. Actions: add sessions to the calendar, or view the full plan.

**C-09 Today → C-10 Plan updated.** The user marks today's session as done, partly done (and logs minutes in 09b) or missed. The app then shows where the missed time moved, with "확인" (confirm), "다른 날 고르기" (pick another day) and "되돌리기" (undo).

**B-08a / C-10a Recovery choices.** When missed work no longer fits before the exam, the user chooses how to recover: use a spare day, add weekly hours, or postpone the written exam. The plan is updated only after the user confirms.

### 5.3 Iteration 2 implementation note

The Android app implements B-05 to B-08 and the B-07a shortfall screen in the `demo` flavor. Iteration 2 also adds:
- a home screen with **Create a plan** and **Adjust a plan**
- a plan list
- an adjustment screen where the user selects one missed session

This is a simplified form of C-09 and C-10. Daily check-in, partial-study logging and the recovery choices (09b, 08a, 10a) are planned.

## 6. Functional Requirements

### 6.1 Plan generation (Iteration 1, unchanged unless noted)

| ID | Requirement |
| --- | --- |
| FR-1 | The app lists selectable certifications from `GET /api/v1/certifications`. The MVP enables only `computer_specialist_level_2`. |
| FR-2 | The app validates that the preparation start date is before the exam date. |
| FR-3 | The app loads diagnostic questions from `GET /api/v1/certifications/{id}/questions`, scores answers locally, and sends the results as `assessment_results`. The user may answer "모르겠음" (UNKNOWN). |
| FR-4 | The user sets at least one weekday time window (`HH:MM`–`HH:MM`). Overlapping windows on the same day are rejected. |
| FR-5 | `POST /api/v1/study-plans` returns the plan rows (`schedule_id`, `start_date`, `end_date`, `topic`), the CSV text, and the saved plan identifier `schedule_csv_file`. |
| FR-6 | Study sessions are placed only inside weekly availability, between the preparation start and the exam date, and never overlap busy events. Intervals include the start and exclude the end. |
| FR-7 | The AI agent maps each question to one or more fixed topics with weights summing to 1, and decides date-specific study minutes per topic. The backend validates the result and places it within capacity. |
| FR-8 | Each generated plan is saved as a CSV file. The server keeps the 100 most recent generated plans. |
| FR-9 | **(Iteration 2, P0; implemented on `feat/iteration2-plan-adjustment`, commit `1d0e3c0`)** Before calling the model, the backend checks that the available time can hold the required topics. If it cannot, it returns an input error that explains the reason and how to fix it, instead of HTTP 502. |
| FR-10 | **(Iteration 2, P0; implemented on `feat/iteration2-plan-adjustment`, commit `076c3a9`)** After the schedule-building tool succeeds, the agent stops without further tool calls, so the request does not fail on the step limit. |

### 6.2 Plan adjustment (new in Iteration 2)

| ID | Requirement |
| --- | --- |
| FR-11 | The home screen offers **Create a plan** and **Adjust a plan**. |
| FR-12 | `GET /api/v1/study-plans` returns saved plans, newest first, each with `schedule_csv_file`, `schedule_csv_url` and `schedules`. An empty store returns an empty list. |
| FR-13 | The app treats `schedule_csv_file` as an opaque plan identifier and never constructs a filename itself. |
| FR-14 | In the adjustment screen the user sees the plan's sessions and selects one missed study session (`study-N`). |
| FR-15 | `POST /api/v1/schedules/adjust` receives `schedule_csv_file`, the target `schedule_id`, the complete displayed schedule, and optionally `weekly_availability`. |
| FR-16 | A missed study session moves to the earliest valid interval after the latest session of the same topic. Its length, topic and ID stay the same, and all other rows are unchanged. If availability is given or saved, the new interval must fit it. |
| FR-17 | A cancelled external event (`external-N`) is removed and all other rows are kept. |
| FR-18 | On success the server atomically replaces the selected plan file and returns the updated rows. The plan identifier and download URL do not change. Other plans are not modified. |
| FR-19 | If the submitted schedule differs from the saved file (stale snapshot), or another update was committed first, the server returns **409 `PLAN_CONFLICT`** and writes nothing. |
| FR-20 | If the plan file does not exist, the server returns **404 `PLAN_NOT_FOUND`**. |
| FR-21 | After a timeout or uncertain network failure, the app keeps the current plan and offers a retry. Before retrying, it reloads the plan list. If the earlier request was already saved, the app shows the saved result and does not send the adjustment again. |
| FR-22 | The app shows distinct states: no plans, adjusting, adjusted, conflict (reload required), not found, and generic error with retry. It never falls back to demo data silently. |

### 6.3 Build variants

| Variant | Backend | Plan generation | Purpose |
| --- | --- | --- | --- |
| `demoDebug` | None | Local deterministic planner, labeled "demo" | Evaluation without a backend |
| `integrationDebug` | `api_server.py --demo` | Deterministic server agents (no Gemini key) | Reproducible end-to-end demo of HTTP and file storage |
| `liveDebug` | `api_server.py` with `GEMINI_API_KEY` | Gemini | Real AI planning |

## 7. Non-Functional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-1 | Security | The Gemini API key exists only in `backend/.env`. It is never placed in the app, logs or traces. |
| NFR-2 | Data integrity | Plan updates use atomic file replacement and a digest check after the agent runs. A failed update leaves the original file unchanged. |
| NFR-3 | Concurrency | Within one server process, competing updates to the same plan cannot overwrite each other; only one is committed. |
| NFR-4 | Responsiveness | Plan generation may take tens of seconds. The app request timeout is 120 seconds, and the app shows a loading state. |
| NFR-5 | Reproducibility | The integration demo runs without credentials, so any team member or grader can reproduce the full flow. |
| NFR-6 | Testability | Every PR passes CI: backend unit and API tests, Android unit tests for all flavors, FE ↔ BE contract check, build and lint. See [Testing Documentation](Testing-Documentation). |
| NFR-7 | Compatibility | Android minSdk 26, target SDK 36. Backend uses only the Python standard library (Python 3.14). |

## 8. Plan Generation Performance (Iteration 2)

Plan generation from the Iteration 1 demo (`iteration-1-demo` branch) was evaluated with two primary metrics:

1. **Time distribution:** the standard deviation of the share of each available window that is used for study.
2. **Topic distribution:** the correlation coefficient between the time allocated to each topic and the diagnostic results for that topic.

Results, the reproduction procedure and the prioritized improvements are in the [License Planner Task 3 performance report](https://github.com/snuhcs-course/swpp-2026-project-team-02/blob/main/docs/performance/License_Planner_Task3_Report_KO.pdf) (Korean). Summary:
- 77/85 live runs succeeded (90.6%), and every successful plan was valid.
- Weak topics received more time (r ≈ −0.82 to −1.00).
- All 8 failures were HTTP 502 from the agent step limit, 5 of them on a 1-minute-capacity input.

See [Testing Documentation §3](Testing-Documentation#3-ai-module-testing).

The P0 improvements from the report became requirements FR-9 and FR-10. Git history shows both implemented on `feat/iteration2-plan-adjustment`: the available-capacity pre-check (`1d0e3c0`) and stopping after a successful schedule build (`076c3a9`). They are not included in the `iteration-2-demo` snapshot at `f1cc42e`. The Iteration 2 CI results in [Testing Documentation](Testing-Documentation) are for that demo snapshot; no test result for the follow-up branch is claimed here.

## 9. Out of Scope / Open Decisions

- **Practical exam (실기):** not supported; the MVP covers the written exam only.
- **Question bank:** the questions are authored examples, not an official or validated diagnostic.
- **Users and deployment:** no authentication or per-user storage. Plans and the availability profile are local files on one server.
- **Plan list persistence in the app:** in the integration demo, the list in the app holds only plans created in the current app process. Server files remain after a restart.
- **Exam-date bound on adjustment:** the plan CSV does not keep the exam date, so adjustment does not check that a moved session ends before the exam.
- **Part A (posting → skills → feasible certifications):** designed in the wireframes but not implemented. The MVP starts at the certification diagnosis.
- **Progress tracking and richer re-planning (US-C6–C8):**
  - Planned: daily check-in, partial-study logging, recovery choices, and calendar export (wireframes 09–10a), plus the tracking methods proposed in the performance report.
  - Iteration 2 implements only the "move one missed session" case.
- **Re-planning rule in the wireframes:** missed time moves to the nearest free spare slot before the exam; if none exists, the user is offered choices. The current backend instead moves the session after the latest session of the same topic (FR-16). The two rules need to be reconciled when US-C7 is implemented.
