# SNU Now: Release Readiness Report

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 6.0 · **Evaluated build:** commit d0176d10 on main · **Final commit:** 06c27526 · **Last updated:** 2026-12-13

**Contents**

1. [Executive Summary and Release Decision](#1-executive-summary-and-release-decision)  
2. [Quantitative Telemetry Analysis](#2-quantitative-telemetry-analysis)  
3. [App-specific AI Quality Evaluation](#3-app-specific-ai-quality-evaluation)  
4. [Defects, Regression Evidence, and Test Readiness](#4-defects-regression-evidence-and-test-readiness)  
5. [Final Readiness Assessment and Hypothetical Action Plan](#5-final-readiness-assessment-and-hypothetical-action-plan)

## 1. Executive Summary and Release Decision

**Decision: Conditional Go.** In the beta, testers asked SNU Now AI where to eat or study, got an answer on the map, and acted on it. The server and the app were stable, and no severity 1 defect was found. One condition remains: answer time must meet its threshold in the controlled AI evaluation.

### 1.1 Evaluated build and beta
**Evaluated build:** APK 1.0.5 with update snunow/app/26.12.07-6, commit [d0176d10](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0176d10314e9cb23f260379ade6931ce513f602).

**Beta:** December 7 to 11, 2026 (KST), with 16 testers who opened the app (3 of the 4 in-class testers and 13 out-of-class testers) and 13 survey responses.

**Final build:** APK 1.0.8 at commit a67c9817, released as snunow/app/26.12.13-5 on December 13. The AI evaluation and the tests of December 13 ran on commit 472187c8, and the only changes since are the app’s version, its update setting, and the size of one map mark (commit 06c27526, sent as an update to the same APK). The two commits after it change only the README and one test file.

### 1.2 Key findings
The beta supported release on five points.

* Testers **acted on answers** from SNU Now AI. Eight of 12 survey respondents did so in the real world: 7 ate at a suggested restaurant, and 3 studied at a suggested place. In the app, 3 of 15 traced conversations ended in a completed action.  
* SNU Now AI answered **all 26** of the testers’ questions, and 10 of 12 survey respondents rated its accuracy 4 or 5 out of 5.  
* The server and the app were **stable**. The load balancer counted no server errors in 18,427 requests, with a p95 of 301 ms (limit 500 ms), and the app had no crashes or freezes (ANRs) in 226 sessions.  
* **All 16,434 tests passed** on the evaluated commit, and no release-blocking defect is open.  
* Testers found the app **usable**. Its usability score (SUS) was 71.9 against a usual average of 68, and 10 of 13 respondents found it easy to use.

It fell short on three points.

* Parties were **little used**. Nine of 13 survey respondents neither made nor joined one.  
* Setup and return **fell short**: 4 of 12 added a class, and 4 of 12 came back the next day.  
* The beta found two minor defects, and both are now fixed. A fresh install ran the APK’s older code on its first start, and SNU Now AI found the dormitory restaurant only under its official name.

### 1.3 Release condition
One condition remains. Answer time must meet its threshold in the controlled evaluation. The evaluation was run on the final commit on December 13 (Testing Documentation 3.10). It passed 89.5% of 825 runs and met five of six criteria. Answer time had a p95 of 8.9 s against 8 s. The slow answers are requests that take four or more model calls (3.4), and cutting those calls is the first action in Section 5.

The misses in setup, return, and parties (1.2) are not conditions. With 12 testers in an exam week, the beta cannot tell whether the app or the timing caused them, so a larger beta outside exams should measure them again.

## 2. Quantitative Telemetry Analysis

**In short:** Testers who asked SNU Now AI acted on its answers, and the server and the app met their stability targets. Timetable setup, next-day return, and party use missed their targets, in a five-day beta during final exams.

![Beta stability and use at a glance: server response p95 301 ms, 0 server errors, 0 crashes and ANRs, AI answer time p95 8.4 s, and 1 party with non-friends against a target of 3](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/figure-01.png)

![Beta targets met and missed, each against its target](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/figure-02.png)

### 2.1 Sources and definitions
All figures come from five sources and cover December 7 to 11 (KST). The survey was answered on December 11 and 12.

* Sentry gives crashes and ANRs, and AWS CloudWatch gives the server’s figures over every request at the load balancer.  
* PostHog gives usage from 7 of 8 opted-in testers with events. Figures marked “new testers” count the 5 who first opened the app from December 7 to 9.  
* A survey gives real-world action and meetings.  
* The main server’s database gives tester counts, setup, and retention. A sign-in or a token refresh counts as opening the app.  
* Usage figures leave out the in-app tour’s practice actions and activity only among the team’s own accounts.  
* Core actions are AI answers, party creation, party joins, friendships, and seat bookings.

### 2.2 Reliability and performance
Every target was met. Server response time had a median of 19 ms, a p95 of 301 ms, and a p99 of 414 ms. Of all requests, 99.42% finished within the course’s limit of 500 ms. The daily p95 stayed between 210 ms and 341 ms, against the plan’s limit of 1 s. The load balancer counted no server errors in 18,427 requests.

### 2.3 App stability
The app had no crashes and no ANRs. Sentry recorded 226 sessions from 19 users, team devices included, and every session was crash-free. There were no ANRs (0 of 226, against the course’s limit of 1%). No issue recorded an event during the beta, so there was nothing to triage. Testers’ apps logged 125 failed requests: 110 expected refusals, 14 network failures, and 1 server error on an older build.

### 2.4 Conversations traced end to end
Following whole conversations shows that testers went from a question to a finished action. Each conversation carries one ID, made on the phone and passed to the server, so its questions, answers, button presses, and actions read as one flow across turns, the app, and the server.

* The 26 questions came in 15 conversations from 4 testers. Ten had one turn, and five had two to five.  
* Of the 15 conversations, 10 offered an action button, 4 had it pressed, and 3 ended in a completed action: a party, a library seat, and a personal plan. None failed.  
* Every completed action with a recorded start began from an answer. One account has server events only, so the start of its two parties and one join is unknown.

One conversation shows the whole flow. On December 8, a tester asked one question, got a plan in 5 s, changed its conditions five times, and pressed its button. The party was created 84 s after the question, and the server recorded it under the same ID. The invited person took part, the party became active with two people about 2 minutes later, and it ran for 2 hours and 38 minutes.

Another tester reached a plan on the third turn and saved it 162 s after the first question. The ID ends at the action, so what followed the party is linked by that tester’s later events.

### 2.5 What worked
Most of the 5 new testers reached the core features. Four used SNU Now AI on 7 of their 12 active days, 4 used friends, and 3 used location sharing, and 3 of 5 used at least three of the four core features (target 50%). Every core action requested was completed: 26 AI answers, 1 party creation, 3 friendships, and 1 seat booking.

Testers acted on the answers. In the survey, 8 of 12 respondents acted on an answer in the real world. Two of the 4 tester accounts that were given an answer they could act on completed the action in the app (target 25%). One of 8 tester accounts with usage data created or joined a public party (target 10%). The System Usability Scale (SUS) score was 71.9, above the usual average of 68, and the mean answer accuracy rating was 4.33 out of 5.

Respondents also liked the app as a whole. Ten of 13 agreed that it is easy to use, 8 of 13 wanted to use it often, and the mean likelihood of recommending it to a friend was 7.7 out of 10. Usefulness was spread across five features, led by friends’ locations on the map and the event tab (6 of 13 each) and SNU Now AI (5).

### 2.6 What did not
Timetable setup, next-day return, and party use missed their targets. All 12 counted testers finished onboarding, but 4 added a class, the plan’s measure of setup (target 70%). Four of 12 came back the day after their first day (target 80%). One of 5 new testers asked SNU Now AI on every day they opened the app (target 50%), and 1 of 5 opened all eight main screens, which are the five tabs, the event sheet, party creation, and a party room (target 60%).

Nine of 13 respondents neither made nor joined a party. Their reasons were that no party appealed to them, that they were uneasy about strangers, and that their friends were not on the app. One of the 3 active parties brought together non-friends (target 3). No respondent reported meeting a new person (target 3 meetings). When asked whether they would have joined more parties outside the exam period, respondents gave a mean of 3.38 out of 5.

### 2.7 Limitations
The beta was small. It ran in final exam week and needed an SNU account, an Android phone, and an APK installed by hand. There were 16 testers. The 12 active by December 9 are counted, and 4 joined later. On the five days, 8, 6, 5, 7, and 8 testers were active.

Usage data is opt-in, and 8 of the 16 opted in (50%). When the evaluated build asked again, noting the beta, 4 of the 11 testers who answered still declined. Testers who opened a fresh install only once are missing too. The one party with non-friends was the private party of 2.4, which a tester made from an answer, and one person who was not a friend joined.

One of the 4 in-class testers was active by December 9, so the two groups are reported together. Many testers came from the team’s own networks. The survey received 13 responses, all from testers, a response rate of 13 of 16 (81%).

### 2.8 Departures from the plan
The beta departed from the plan in five ways.

* A Google Form replaced the planned in-app survey and bug-report button.  
* The AI evaluation was run on the final commit on December 13, not on the beta build (Section 3).  
* Bugs were not tracked as GitHub issues.  
* Usage rates count only opted-in accounts. Tab and feature rates are divided by the 5 new testers among them, and retention is read from the database.  
* Rates are given as counts, not with 95% Wilson intervals, because the groups are small, and in-class and out-of-class testers are reported together (2.7).

### 2.9 Unplanned findings
Four findings came from outside the plan’s measures: the fresh-install fault and the missed restaurant names (1.2), the 4 of 11 who declined usage data when asked again (2.7), and the survey’s usability, recommendation, and feature ratings (2.5).

## 3. App-specific AI Quality Evaluation

**In short:** Five of six criteria passed in the controlled evaluation, run on the final commit on December 13. Answer time (8.9 s against 8 s) missed its threshold. In the beta, every question was answered.

![AI evaluation at a glance: 89.5% of runs passed on the final commit, 345 of 345 class times read, answer time p95 8.9 s against 8 s, and 26 of 26 beta questions answered](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/figure-03.png)

![Share of evaluation runs passed by feature on the final commit, against the 80% threshold](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/figure-04.png)

### 3.1 Method
The evaluation ran 275 cases three times each and scored them by rules in code.

* Of the 825 runs, 89.5% passed (Testing Documentation 3.10).  
* Plans passed at 91.4% and 87.9%, search at 94.7% and 94.2%, lookups from 80.8% to 96.7%, booking at 94.1%, and timetable reading at 345 of 345 (Testing Documentation 3.8).  
* One missed. Answer time had a p95 of 8.9 s and a median of 4.1 s. Study spaces, the lowest feature before the last fixes, passed at 82.4%.  
* Routes and 새내기 가이드 passed 5 of 6 and 9 of 15 runs, too few to read. They are not plan criteria. The 6 failed 새내기 가이드 runs come from two cases with an outdated expectation, and their corrected twins passed 6 of 6.  
* The suite keeps cases whose expectation was later found wrong. In the campus world, 12 such cases passed 7 of 36 runs, and their corrected twins passed 35 of 36.

### 3.2 Beta use
All 26 questions from testers were answered (target 95%). Answer time had a median of 4.3 s and a p95 of 8.4 s, against the plan’s beta target of 20 s. The 8 s threshold applies to the controlled evaluation. Of the 14 answers that showed an action button, 4 had it pressed, and 3 led to a completed action (2.4). The one timetable import succeeded.

### 3.3 Successes
Compound requests and long conversations went well, and testers found the answers accurate. Messages with several requests passed 99.0% of runs. Long conversations rose from 42.2% to 82.5% after two rounds of fixes on December 4, and passed 86.0% on the final commit. In the survey, 10 of 12 respondents rated answer accuracy 4 or 5 out of 5.

### 3.4 Failure modes
Answer time missed its controlled threshold, and the AI occasionally refused a request it should have answered. In the survey, two respondents were given a wrong place or route, two said a request was misunderstood, and three said the AI refused something they expected it to do. One refusal, about a convenience store, was right, since stores are outside the app’s data. A tester also reported that the AI did not find the dormitory restaurant by its everyday name.

Slow answers follow the number of model calls. Model calls take 95% of an answer’s time, at a median of 1.7 s each. An answer of two calls took a median of 3.5 s, and every answer of five calls passed 8 s. These are requests that need several tools, such as a friend’s free time and the events in it, or two requests in one message (804 turns of the final run).

Some failures were intermittent. In the evaluation, 18 of 275 cases passed some of their three runs and failed others. In the beta, when asked for events in tomorrow’s free time, the AI first showed a refusal card and answered when asked again. The same request passed 9 of 9 runs afterward.

### 3.5 Reliability
The AI is reliable enough for a release limited to campus data. It met both of the plan’s beta targets and five of six controlled criteria. The failures differ in what they cost a user. A wrong place or route, which 2 of 12 respondents reported, can send a student to the wrong place. A refusal or a slow answer costs a retry and does not mislead. Every fix made after the beta is in the evaluated commit. A run that morning, before the day’s last six fixes, passed 88.1% of 813 runs, a difference within the margin of error. Answer time was measured on a development machine under load.

## 4. Defects, Regression Evidence, and Test Readiness

**In short:** No severity 1 defect was found. The two defects that the beta found are of severity 3, and all tests passed on the evaluated commit.

![Defects by severity and status: none of severity 1, 9 of severity 2, and 17 of severity 3](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/figure-05.png)

### 4.1 Scope
Twenty-six defects were found, 24 before the beta and 2 in it. The 24 came from the alpha test of November 30 and the team’s own use up to December 7. In all, 14 are fixed, and 2 are fixed in part. Five are known minor issues of severity 3, left open because they do not block a release. Five were declined: one works as the requirements specify, three ask for new features, and one was expected behavior. Fixes are linked by pull request, since bugs were not tracked as GitHub issues (2.8).

### 4.2 Release blockers
There are none. No severity 1 defect was found, and Sentry shows no crashes in the beta.

The beta found two defects, both of severity 3 and both reported by out-of-class testers. A fresh install showed an older consent screen and tutorial at its first start and the current ones at its second. Later APKs carry the current screens, and from APK 1.0.8 the app waits up to 10 s for a published update at its start, so a fresh install runs the newest code. SNU Now AI also did not find a restaurant by its everyday name, and the fix was released on December 13.

### 4.3 Fix verification
Every fix but one carried a test in its pull request and passed CI. The exception is the in-app tour on iPhone. All but two of the alpha fixes were also checked on a phone. Each alpha finding is listed with its pull request or its reason in Testing Documentation 6.2.

### 4.4 Regression and tests
All tests passed. The nightly run on the evaluated commit passed 16,434 of 16,434 tests. Later releases followed up to December 13, and the full CI run passed on the final commit. Of 16,520 unit and integration tests run on December 13, 16,518 passed, and the 2 that failed were outdated tests, fixed the same day. Line coverage is from 76.72% to 96.39% across the five components, and the 14 end-to-end flows passed (Testing Documentation 2.2). The 645 tests of the AI evaluation tooling passed, and the evaluation’s results are in Section 3.

## 5. Final Readiness Assessment and Hypothetical Action Plan

**In short:** The app is ready as an AI campus assistant. Its social side, parties, still needs a larger beta outside exams to prove itself.

* **Social value (high risk):** Few testers used parties. Nine of 13 respondents neither made nor joined one, and 1 party brought together non-friends (target 3).  
* **AI quality (medium risk):** Five of six criteria passed, and answer time alone was missed.  
* **Usability (medium risk):** The usability score is above average, but class setup (4 of 12) and next-day return (4 of 12) missed their targets.  
* **Stability (low risk):** The beta had no server errors, crashes, or ANRs.  
* **Core functionality (low risk):** Every core action requested in the beta was completed, though the counts are small outside AI answers.  
* **Deployment (low risk):** The app runs on Android only and installs from an APK, not from a store. Updates reach installed apps over the air.  
* **Privacy and security (low risk):** No privacy or security defect was reported, and 9 of 13 respondents felt that they shared their location only as much as they wanted. Five of the 9 who limited sharing were still uneasy about being located.

With additional time, in priority order:

1. **Cut the model calls in a slow answer.** Have the model call independent tools in the same step, merge tools that always run in a row, and time answers on a server, not on a loaded development machine. Verified by a p95 under 8 s, with every AI criterion passing in one run on the release commit.  
2. **Widen what the AI knows.** It should also cover convenience stores, printers, shower rooms, cafés, and restaurants that publish no daily menu. Verified by new cases for these places and for the beta’s failures passing at 80%.  
3. **Make parties easier to start and to join.** Adding a friend by QR code or link would address the barrier that friends were not on the app. Verified by at least 3 connected parties and 3 meetings in a two-week beta.  
4. **Run a larger beta outside exams.** Verified by at least 30 opted-in testers, with team accounts marked, and by setup of 70% and next-day return of 80%.  
5. **Keep watching crashes and ANRs as use grows.** Verified by an ANR rate below 1% and no open crashes for two weeks.

Item 1 is the release condition. Item 2 addresses the failures testers noticed most, and items 3 and 4 address the high risk, the social objective that the beta missed. Item 5 guards a public release.
