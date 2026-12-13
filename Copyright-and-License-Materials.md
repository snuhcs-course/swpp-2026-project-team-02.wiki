# Copyright and License Materials

Team 2 · License Planner (package `com.swpp.licenseplanner`) · Updated 2026-12-13 (first written 2026-12-04)

## 1. Scope

| Item | Details |
| --- | --- |
| Target build | Final APK `team2-final.apk`: signed Live release build, `main` commit `e653c7d` (PR #33), GitHub Actions Prod APK run 49112514852, version 0.1.0 (versionCode 66) |
| Reference build | Beta LiveEvaluator APK (`0f88d37`, versionCode 5). The Firebase SDK is included only in this evaluation build |
| Method | Checked app resources (`res/`, `assets/`), Gradle dependencies (`libs.versions.toml`, `app/build.gradle.kts`) and the provenance records of the server question banks (`backend/assessment_questionnaire/`). Dependency declarations have not changed since the 2026-12-04 survey, so the Maven POM license check of the 121 liveRelease runtime libraries made then still applies |
| Coverage | Materials included in the APK first; then servers, external services and data the app uses but does not ship, and build and test tools |

### Changes since the 2026-12-04 version

- **Text and data:** With the certification expansion (PR #29, #30), the **Real Estate Agent and Assistant Housing Manager first-stage diagnostics use HRDK public past exam questions (KOGL Type 1)**. The app shows the source with each question (Section 7)
- **Adaptive question selection** uses per-question correct-rate figures from 전자문제집 CBT (Section 7)
- **Images:** Added the study reminder notification icon `ic_stat_study_reminder` (PR #31), the notification icon from Google Material Icons, Apache License 2.0 (Section 3)
- **Target build:** Changed from the ONE Store evaluation build (`562f268`) to the final Live release build (`e653c7d`). The final APK does not contain the Firebase SDK (Section 6)

## 2. Summary

| Category | Use | Notes |
| --- | --- | --- |
| Images | Own work + one external icon | App and UI icons were made from the team's Figma designs and web prototype. Only the study reminder notification icon comes from Google Material Icons (Apache 2.0). No external images or photos |
| Fonts | External (IBM Plex) | SIL Open Font License 1.1; the full license text ships with the app |
| Audio | Not used | No sounds or music in the app (reminders use the device's default notification sound) |
| Video | Not used | No video in the app |
| Code and libraries | External libraries + own code | AndroidX, Jetpack Compose, Kotlin, OkHttp and others under Apache 2.0. Firebase SDK only in the evaluation build |
| Text and data | Own work + public data | Computer Specialist Level 2 questions and UI text are the team's own. Real Estate Agent and Assistant Housing Manager questions are HRDK past exam questions (KOGL Type 1, attribution) |

## 3. Images

| Item | Source | License | Where used in the app |
| --- | --- | --- | --- |
| App icon (`ic_launcher`, `ic_launcher_round`, `ic_launcher_foreground`) | Own work (team Figma "02 · Brand & assets") | Own work | Home screen launcher icon |
| UI icons: back, close, alert, next (›), clock, answer indicator (`ic_back`, `ic_close`, `ic_alert`, `ic_chevron_right`, `ic_calendar_clock`, `ic_answer_indicator`) | Own work (vectors exported from the team's Figma wireframes) | Own work | Top toolbar, diagnostic question screen, alert banner, list items |
| Result and status icons (`ic_result_correct`, `ic_result_wrong`, `ic_plan_deleted`) | Own work | Own work | Correct/incorrect marks in diagnostic results, plan deletion notice |
| Study reminder notification icon (`ic_stat_study_reminder`) | External: notification (bell) icon from Google Material Icons, https://fonts.google.com/icons (added in PR #31) | Apache License 2.0 | Status bar icon of study reminder notifications |
| Calendar line icons (menu, previous/next, search, help, alert, back, calendar, edit, delete, clock) | Own work (drawn in code from the team's web prototype `calendar-prototype`, `CalendarIcons.kt`) | Own work | Calendar home toolbar, plan and session details, search |
| Photos and illustrations | Not used | Not applicable | Not used |

## 4. Fonts

| Item | Source | License | Where used in the app |
| --- | --- | --- | --- |
| IBM Plex Sans KR (Regular, Medium, SemiBold) | IBM Corp., https://github.com/IBM/plex | SIL Open Font License 1.1 | Body text and headings throughout the app (`res/font/ibm_plex_sans_kr_*.ttf`) |
| IBM Plex Mono (Regular, Medium) | IBM Corp., https://github.com/IBM/plex | SIL Open Font License 1.1 | Times, numbers and formulas (`res/font/ibm_plex_mono_*.ttf`) |

The font files are unmodified. The copyright notice and the full OFL text are included in the APK as `assets/licenses/IBM_Plex_OFL.txt`.

## 5. Audio and Video

| Item | Source | License | Where used in the app |
| --- | --- | --- | --- |
| Audio | Not used | Not applicable | Not used (study reminders use the device's default notification sound) |
| Video | Not used | Not applicable | Not used |

## 6. Code and Libraries (included in the APK)

| Item (version) | Source | License | Where used in the app |
| --- | --- | --- | --- |
| App source code (Android, Kotlin) | Own work (Team 2, https://github.com/snuhcs-course/swpp-2026-project-team-02) | Own work | Entire app |
| AndroidX Core KTX 1.18.0, Activity Compose 1.13.0 | Google / Android Open Source Project, https://developer.android.com/jetpack/androidx | Apache License 2.0 | App start (`MainActivity`), system feature calls (including AlarmManager and notifications for study reminders) |
| Jetpack Compose (BOM 2026.06.01: UI, Foundation, Runtime 1.11.4, Material3 1.4.0) | Google, https://developer.android.com/compose | Apache License 2.0 | All screen UI |
| Lifecycle ViewModel and Runtime Compose 2.10.0 | Google, https://developer.android.com/jetpack/androidx/releases/lifecycle | Apache License 2.0 | Screen state management (`PlanFormViewModel` and others) |
| Navigation Compose 2.9.7 | Google, https://developer.android.com/jetpack/androidx/releases/navigation | Apache License 2.0 | Screen navigation |
| Kotlin standard library 2.4.20, kotlinx.coroutines 1.9.0 | JetBrains, https://kotlinlang.org, https://github.com/Kotlin/kotlinx.coroutines | Apache License 2.0 | All app code, asynchronous work |
| kotlinx.serialization JSON 1.11.0 | JetBrains, https://github.com/Kotlin/kotlinx.serialization | Apache License 2.0 | JSON for server requests and responses, files saved on the device |
| OkHttp 5.4.0, Okio 3.17.0 | Square, https://square.github.io/okhttp/ | Apache License 2.0 | Server API communication |
| Other transitive dependencies (internal AndroidX modules, Guava ListenableFuture 1.0, JSpecify, JetBrains Annotations) | Google, JSpecify, JetBrains | Apache License 2.0 | Used internally by the libraries above |
| Firebase Crashlytics (Firebase BoM 35.2.0) | Google, https://firebase.google.com | Apache License 2.0 (SDK), Firebase Crashlytics Terms of Service | **Evaluation build only** (not in the final APK): crash reports, sent only when the tester chooses to send |
| Firebase Analytics (Firebase BoM 35.2.0) | Google, https://firebase.google.com | Android Software Development Kit License (measurement module), Google and Firebase Terms of Service | **Evaluation build only** (not in the final APK): usage diagnostics, collected only after consent under "테스트 참여 및 피드백" in the side panel |

All 121 libraries on the liveRelease runtime classpath are Apache License 2.0 according to their POMs. Study reminders (PR #31) use only Android system features (AlarmManager, notifications) and add no external library.

## 7. Text and Data

| Item | Source | License | Where used in the app |
| --- | --- | --- | --- |
| Computer Specialist Level 2: 18 diagnostic questions, 18 reassessment questions and explanations | Own work (written by the team from the KCCI Computer Specialist Level 2 written exam criteria 2024–2026; no past exam questions copied) | Own work | Diagnostic and reassessment screens (server `questions.json`, questions bundled in the demo build) |
| Real Estate Agent first-stage questions (bank of 232; 18 each selected for diagnosis and reassessment) | Human Resources Development Service of Korea (HRDK), national professional exam papers and final answers, 2023–2025 first stage, type A (Public Data Portal, https://www.data.go.kr/data/15166208/fileData.do) | **KOGL Type 1 (attribution)**. Each question is shown with "출처: 한국산업인력공단, … (공공누리 제1유형 (출처표시))" | Real Estate Agent diagnostic and reassessment screens (server `real_estate_agent_first_exam.json`) |
| Assistant Housing Manager first-stage questions (bank of 324; 18 each selected for diagnosis and reassessment) | HRDK, same dataset | **KOGL Type 1 (attribution)**, source shown with each question | Assistant Housing Manager diagnostic and reassessment screens (server `housing_manager_assistant_first_exam.json`) |
| Study scope and explanations for some selected questions of these two exams | Own work (the team wrote scope and explanations for 10 questions; the rest use the subject name and the HRDK final answer) | Own work / KOGL Type 1 | Explanations in diagnostic results |
| Correct rates for adaptive question selection | 전자문제집 CBT per-question correct rates by exam round (https://www.comcbt.com, collected 2026-12-05, per-item URLs recorded) | Only the statistics are used and they are not shown in the app. No question text was taken | Server `adaptive_professional_exams.json`: criteria for choosing easier or harder replacement questions |
| Exam topic names and structure | Computer Specialist Level 2: 8 topics classified by the team from the exam scope. Real Estate Agent and Assistant Housing Manager: HRDK exam subject names | Own work / KOGL Type 1 | Diagnostic results, study time per topic |
| UI text and help (including context help `docs/ui-context-help.json`) | Own work | Own work | Entire app |

Past exam questions that require a figure or table (`[원문참조]`) were left out, and question text and choices were not modified.

## 8. Servers and Services Used by the App but Not Included in the APK

| Item | Source | License | Where used |
| --- | --- | --- | --- |
| Backend server code (Python) | Own work (Team 2) | Own work | Plan generation, adjustment and reassessment API |
| Python 3 standard library | Python Software Foundation, https://www.python.org | PSF License | Backend server (standard library only, no external Python packages) |
| Nginx | https://nginx.org | BSD 2-Clause License | Reverse proxy on the team server |
| OpenRouter API (model `openai/gpt-6-luna`) | OpenRouter, https://openrouter.ai | OpenRouter Terms of Service (course-provided API key) | Daily study amounts during plan generation, adjustment and reassessment agents |
| School HTTPS gateway (`team2.swpp-2026-b.snu.ac.kr`) | Provided by the Seoul National University course | Course-provided infrastructure | TLS between the app and the server |
| Firebase console (Analytics, Crashlytics) | Google, https://firebase.google.com | Google and Firebase Terms of Service | Usage diagnostics and crash reports of the evaluation build (not used by the final APK) |

## 9. Build and Test Tools (not included in the APK)

| Item (version) | Source | License |
| --- | --- | --- |
| Android Gradle Plugin 9.5.1 | Google | Apache License 2.0 |
| Kotlin Compose and Serialization Gradle plugins 2.4.20 | JetBrains | Apache License 2.0 |
| Google Services Gradle plugin 4.6.0, Firebase Crashlytics Gradle plugin 3.0.8 (applied only to the evaluation build) | Google | Apache License 2.0 |
| JUnit 4.13.2 | JUnit, https://junit.org/junit4/ | Eclipse Public License 1.0 |
| OkHttp MockWebServer 5.4.0, kotlinx-coroutines-test 1.11.0, AndroidX Test (Runner 1.7.0, Ext JUnit 1.3.0), Compose UI Test | Square, JetBrains, Google | Apache License 2.0 |
| coverage.py (backend test coverage) | Ned Batchelder, https://coverage.readthedocs.io | Apache License 2.0 |
