# SNU Now: Release Readiness Report

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026

This report evaluates the app at commit [d0176d10](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0176d10314e9cb23f260379ade6931ce513f602) on main (merged 2026-12-07).

**Contents**

1. [Executive Summary and Release Decision](#1-executive-summary-and-release-decision)
2. [Quantitative Telemetry Analysis](#2-quantitative-telemetry-analysis)
3. [App-specific AI Quality Evaluation](#3-app-specific-ai-quality-evaluation)
4. [Defects, Regression Evidence, and Test Readiness](#4-defects-regression-evidence-and-test-readiness)
5. [Final Readiness Assessment and Hypothetical Action Plan](#5-final-readiness-assessment-and-hypothetical-action-plan)

## 1. Executive Summary and Release Decision

**Decision: Conditional Go.** The server is stable and SNU Now AI was used and acted on, but three conditions must hold before a public release.

- **For release:** the main server answered 18,427 requests with no server error and a p95 of 301 ms. All 42 AI questions in the beta were answered, and 8 of 12 survey respondents acted on an answer in the real world. No severity 1 defect was found, and all 16,434 tests pass on the evaluated commit.
- **Conditions:** (1) Sentry shows an ANR rate below 1% and no open crash [Sentry figures: pending]; (2) the one open severity 2 defect is fixed; (3) the AI evaluation is run on the release build and passes, since the latest run, on December 4, missed two of six criteria.
- **Not shown by the beta:** parties did not bring strangers together, and usage data covers only 12 opted-in accounts.

**Evaluated build:** APK version 1.0.5 with the over-the-air update snunow/app/26.12.07-6, commit d0176d10314e9cb23f260379ade6931ce513f602. Beta period: December 7 to 11, 2026 (KST). Testers: [tester counts: pending]; 13 answered the survey.

## 2. Quantitative Telemetry Analysis

**In short:** the server met its targets, and SNU Now AI met its usage targets. Testers did not explore the whole app, and no party brought strangers together. The sample is too small for more than an indication.

![Beta metrics against their targets. Met: server response time p95 301 ms (target 1 s or less), server errors 0 of 18,427 (1% or less), AI answer time p95 8.5 s (20 s or less). Missed: 0 meetings with strangers (3 or more). Pending: ANR rate and crashes, from Sentry. Shares reached: core actions completed 51 of 51 (target 95%), AI answers delivered 42 of 42 (95%), acted on an answer in the real world 8 of 12 (40%), new testers who used a core feature 3 of 5 (50%), active days with an AI question 26 of 46 (50%), accounts that used a public party 5 of 12 (10%), and, missed, new testers who opened every main place 1 of 5 (60%)](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/fig-telemetry.png)

- **Sources and definitions:** Sentry for ANRs and crashes; AWS CloudWatch for the server, over every request of the beta, timed from the load balancer to the start of the response; PostHog for usage, from accounts that opted in; a survey for real-world action and meetings. Core actions are AI answers, party creation, party joins, and friendships, after one valid refusal.
- **What worked:** testers asked SNU Now AI on most active days and acted on it: 7 ate at a restaurant from an answer and 3 studied at a place from one. The usability score (SUS) is 71.9 and the mean answer accuracy rating 4.33 of 5.
- **What did not:** only 1 of 5 new testers opened all eight main places, and party creation and party rooms were reached least. Nine of 13 respondents made or joined no party, naming no party they liked, unease about strangers, and friends not on the app.
- **Limitations:** 13 survey responses and 12 opted-in accounts, of which 5 first opened the app in the beta; team accounts could not be confirmed as left out. The beta ran five days during final exams, and many testers came from the team’s own networks.
- **Departures from the plan:** the in-app survey and bug report button were not built, so a Google Form was used. A fresh install ran the APK’s older code at its first start, so the usage-data choice was asked only at the second start. Setup completion and next-day retention are not yet computed. [Setup and retention: pending]

## 3. App-specific AI Quality Evaluation

**In short:** four of six criteria passed in the controlled evaluation; study spaces and answer time narrowly missed. In the beta every question was answered. The evaluation was last run on December 4, not on the final build.

![Share of evaluation runs passed by feature, against the 80% threshold: event search 96.5%, schedule lookup 96.5%, shuttle lookup 93.3%, party search 91.3%, 관정도서관 booking 90.2%, meal plans 88.3%, meeting plans 87.9%, restaurant lookup 85.9%, and, below the threshold, study spaces 79.6%, routes 50.0% (6 runs), and 새내기 가이드 33.3% (9 runs). Class times read from timetable screenshots: 345 of 345, met. Answer time p95 9.9 s against a threshold of 8 s, missed. All runs passed: 87.7% of 271 cases with 3 runs each](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/fig-ai.png)

- **Method:** 271 cases with three runs each, scored by rules in code; 87.7% of all runs passed ([Testing Documentation](Testing-Documentation) 3.8 and 3.10). Routes and 새내기 가이드 have only 6 and 9 runs.
- **Beta use:** 42 of 42 questions were answered, with a median of 3.8 s. Of 16 presses of the button that creates a party from an answer, 15 completed. Both timetable imports succeeded.
- **Failure modes:** wrong facts (a plan for “내일” made for today; two respondents met a wrong place or route); wrong refusals (three respondents asked for places outside the campus data); slow answers (p95 above 8 s); and unstable cases (50 of 271 fail at least one of three runs).
- **Reliability:** enough for a release limited to campus data, once the evaluation passes on the release build. Plans, search, and booking passed clearly, and the failures testers noticed were mostly about what the AI does not know.

## 4. Defects, Regression Evidence, and Test Readiness

**In short:** no severity 1 defect was found, one severity 2 defect is open, and all tests pass on the evaluated commit.

![Defects by severity and status. Severity 1 (severe): none found. Severity 2 (significant): 9 found, of which 7 fixed, 1 unresolved, and 1 deferred. Severity 3 (minor): 16 found, of which 4 fixed, 1 unresolved, and 11 deferred](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/release-readiness/fig-defects.png)

- **Scope:** the alpha test of November 30, the team’s own use up to December 7, and one report from a beta tester. Other beta reports are still to be added. [Beta defect reports: pending]
- **Release blockers:** one open severity 2 defect, where some interest marks on the map answer “답을 가져오지 못했어요” ([PR #1036](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1036)), and any crash Sentry shows. The beta tester’s report, a consent screen shown again at the second start of a fresh install, is severity 3 and needs a new APK ([PR #1060](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1060)).
- **Fix verification:** each fix carried a test in its pull request and passed CI; the alpha fixes were also checked on a phone.
- **Regression and tests:** the nightly run on the evaluated commit passed 16,434 of 16,434 tests, and nothing was released after it. Unit and integration tests pass in all five components with line coverage from 76.72% to 96.67%, and the 14 end-to-end flows pass ([Testing Documentation](Testing-Documentation) 2.2).

## 5. Final Readiness Assessment and Hypothetical Action Plan

**In short:** the app is ready as a campus assistant and not yet as a way to meet new people.

- **Social value (high risk):** no stranger met another through a party.
- **AI quality (medium):** two criteria missed, and the final build was not evaluated.
- **Usability (medium):** new testers did not find party creation and party rooms.
- **Stability (to confirm):** the server had no errors; app crashes and ANRs wait for Sentry.
- **Privacy (medium):** 5 of 9 respondents who limited location sharing were uneasy about being located.

With additional time, in priority order:

1. **Review Sentry and fix open crashes.** Verified by an ANR rate below 1% and no open crash for two weeks.
2. **Fix PR #1036 and evaluate the release build.** Verified by every AI criterion passing on the release commit.
3. **Widen what the AI knows.** Verified by new cases from beta failures passing at 80%.
4. **Make parties among strangers easier to start.** Verified by at least 3 connected parties in a two-week beta.
5. **Run a larger beta outside exams.** Verified by at least 30 opted-in testers, with team accounts marked.

The first two are the conditions of the release decision and cost little. The last two address the objective the beta missed and need more testers and time than a course beta.
