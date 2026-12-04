# SNU Now Beta Testing Plan

**Team 9** · **김태현 윤유상 안진영 함재현**

## 1. Beta Objectives

- **Counted testers:** testers can join throughout the beta, so usage metrics cover only those who first use the app in the beta between December 7 and December 9, each measured over three days starting that day. An account that signed in before December 7, such as an in-class tester from the alpha, counts from December 7 if it is active by December 9; the first sign-in is the account’s earliest session in the database
- **Late joiners:** reported by number and excluded from usage metrics, but their survey responses, parties, and crashes still count

### O1. First-time users complete setup using only the in-app guidance and UI, and access the main tabs and core features at least once during the beta.

**Why it matters:** Without setup, nothing else can be used. Acceptance tests did not cover real sign-in or first-time setup, and the heuristic evaluation found the app’s purpose unclear after sign-up.

| Metric | Definition | Source | Target |
|---|---|---|---|
| **Setup completion** | Finished onboarding and added at least one class ÷ counted testers | Database | ≥ 70% |
| **Tab access** | Opened all five tabs (map, 파티, 행사, 오늘, 내 정보), an event pop-up, the party creation screen, and a party detail screen ÷ counted testers who finished setup | PostHog | ≥ 60% |
| **Core feature access** | Opened or used at least three of the four core features (SNU Now AI, parties, friends, location sharing) ÷ counted testers who finished setup (also reported per feature) | PostHog, database | ≥ 50% |

### O2. Students ask the AI questions in their own words and act on its answers.

**Why it matters:** SNU Now AI is our key differentiator, but acceptance tests used scripted questions. Only students’ own questions can show whether its answers are worth acting on.

| Metric | Definition | Source | Target |
|---|---|---|---|
| **AI usage** | Asked at least one question on every day they opened the app ÷ counted testers (also reported per tester as days with a question ÷ active days) | PostHog | ≥ 50% |
| **Answer delivery** | Answers received on the phone ÷ questions sent | PostHog | ≥ 95% |
| **Answer time** | Time from question to answer | PostHog | p95 ≤ 20 s |
| **In-app action** | Created or joined a party, booked a library seat, or saved a solo plan, starting from a button on an AI answer ÷ counted testers who received an answer they could act on (plan, party, event, study space, or library) | PostHog | ≥ 25% |
| **Real-world action** | Went somewhere, ate, studied, or met someone because of an answer ÷ respondents who used the AI | Survey | ≥ 40% |

### O3. Parties and invitations help students who do not know each other meet in person.

**Why it matters:** A party succeeds only when people actually meet, which acceptance tests could not verify. Targets are deliberately low because the beta lasts one week and overlaps with final exams; the goal is to check that the path from a party to a meeting works.

| Metric | Definition | Source | Target |
|---|---|---|---|
| **Public party use** | Created or joined a public party ÷ counted testers | PostHog (main server) | ≥ 10% |
| **Connected parties** | Parties whose members include strangers, whether they joined from a board or by invitation | PostHog (main server) | ≥ 3 |
| **Meetings** | Respondents who report meeting a stranger in person through a party | Survey | ≥ 3 |
| **Barriers** | Why testers did not join or meet, and whether they would have outside the exam period | Survey | Report only |

- **Strangers:** testers who were not friends in the app when they joined the same party; the survey confirms that they had not known each other
- **Scope:** connected parties and meetings cover all testers over the whole beta; missed targets are interpreted together with the reported barriers

## 2. Participants and Distribution

| Item | Plan |
|---|---|
| **In-class testers** | Four classmates assigned by the course; take part in the alpha (November 30) and the beta; reported separately |
| **Out-of-class testers** | Up to 60 students on SNU’s Gwanak campus who are not taking this course; accepted throughout the beta; limit may be adjusted based on server load |
| **Intended testers** | First-year students, students interested in campus events, and students who often make plans with others |
| **Requirements** | SNU Google account (snu.ac.kr) and their own Android phone (iPhones are out of scope) |
| **Recruitment** | APK link shared in school group chats, with friends, and on Instagram from the evening of December 6; no application form. Posts encourage joining with a friend, so that social features get real use, and opting in to usage data. Posts also link an open chat room for testers, used for announcements, update notices, and problem reports, not for walking testers through the app. |
| **Installation** | One Store registration is not possible for an app whose core feature is location-based, so the course’s alternative applies: APK link on GitHub Releases, open throughout the beta; over-the-air updates, with an in-app prompt for native changes |
| **Dates** | Monday, December 7 to Friday, December 11, 2026 |
| **Limitation** | Many testers come from our own networks, so results may skew favorable |

## 3. Telemetry and Instrumentation Plan

### 3.1 Data Collected Now

| Source | Data collected | Covers |
|---|---|---|
| **PostHog** | App usage events (below), each with a random account ID and session ID, app release, device model, and OS version. The main server also sends completed core actions, except seat bookings, and the member counts of parties, with the AI conversation’s ID when the request came from one. | Opted-in testers |
| **Sentry** | App sessions, JavaScript errors, native crashes, and ANRs (app not responding), by app version | All testers, unless they turn it off |
| **Main server database** | Sign-ins, onboarding, timetables, friends, parties and their members, solo plans, location sharing, and usage-data choice | All testers |
| **AWS CloudWatch** | Requests, 5xx responses, and response times of the main server; server and database CPU | All requests |
| **Slack alerts** | Server warnings and errors; new and recurring app crashes | Servers and app |

PostHog events (\* is sent when the action is requested, completed, or failed, with the reason for a failure):

| Event | Recorded when | Properties |
|---|---|---|
| app\_opened | The app starts or returns to the foreground | – |
| screen\_viewed | The screen changes | Route (e.g., /party, /room/:id) |
| assistant\_reply\_\* | A question is sent to SNU Now AI | – |
| party\_creation\_\* | A party is created | Public or private |
| party\_join\_\* | A party is joined | Directly, by request, or by invitation |
| friendship\_creation\_\* | Two testers become friends | By request or invite link |
| seat\_booking\_\* | A 관정도서관 seat is booked | – |
| api\_request\_failed | A request to the main server fails | Route, method, reason |

### 3.2 Data to Be Added

All of these except the feedback survey and the bug report button were added on December 4 in an over-the-air update, and version 2 of the privacy policy names them.

| Addition | How it will be collected | Needed for |
|---|---|---|
| **Event and party pop-ups** | screen\_viewed is also sent when an event or party pop-up opens | Tab access (O1) |
| **Solo plans** | New event solo\_plan\_creation\_\*, sent when a solo plan is saved | In-app action (O2) |
| **Answer type** | Property of assistant\_reply\_completed, from a fixed list (plan, party, event, lookup, study space, library, 새내기 가이드, or text only), with whether the answer showed an action button; never the answer’s text | Answer time, in-app action, and action-button acceptance per AI feature (Section 4) |
| **Action source** | Property of the party, seat booking, and solo plan events: the type of AI answer the action started from, or none. Each AI conversation gets a random ID that is linked to nothing stored, and each question carries its turn number. An action started from an answer carries the same ID and the answer’s turn, and so do the main server’s events for it, so a conversation can be followed to its result | In-app action (O2) |
| **Timetable imports** | New event timetable\_import\_\*, sent when a timetable screenshot is read: the reader used (server or phone), the reading time, the number of classes added, and the number it could not add, by reason (left out as uncertain, refused by the rules, or over the limit of 15); never the screenshot, class names, or rooms | Timetable reading (Section 4) |
| **Timetable class changes** | New event timetable\_class\_\*, sent when a class is added, edited, or deleted, with whether it came from the latest import | Timetable reading (Section 4) |
| **Party member counts** | Main server events instead of database snapshots, because a party is deleted once it ends: when someone joins, how many members were already friends and how many were not; when a party ends or is deleted, party\_closed with its final members counted the same way | Public party use and connected parties (O3) |
| **Other usage events** | New events: assistant\_opened (with how SNU Now AI was opened), assistant\_action\_pressed, assistant\_reply\_cancelled, onboarding\_step, guide\_viewed, friend\_panel\_opened, location\_sharing\_changed, party\_activated, party\_entered, holder\_note\_saved, and push\_opened | Setup, tab, and core feature access (O1), AI usage (O2), feature usage (T5) |
| **Feedback survey** | In-app card, and email for testers who opt in (Section 5.1) | Real-world action (O2), meetings and barriers (O3) |
| **Bug report button** | 내 정보 (Section 5.2) | Wrong AI answers (Section 4), bug handling (Section 5.2) |

### 3.3 Metrics

O1–O3 metrics are defined in Section 1. Besides them, we monitor T1–T8.

- **Tester:** an snu.ac.kr account that uses the app during the beta, excluding team and test accounts; in-class and out-of-class testers are reported separately and together
- **Active:** opened the app that day (KST)
- **Coverage:** PostHog metrics, including the main server’s events, cover opted-in testers only and are reported with the opt-in rate; database metrics cover everyone
- **Reporting:** rates with their counts and 95% Wilson intervals, times as median and p95; targets are fixed before the alpha (AI metrics in Section 4 by December 4), and later changes go in the change log with their reasons

| # | Metric | Definition | Source | Target |
|---|---|---|---|---|
| T1 | Unique users | Total testers and daily active testers | Database, PostHog | Report only |
| T2 | Usage-data opt-in | Opted-in testers ÷ all testers | Database | Report only |
| T3 | Retention | Opened the app again on the day after their first day in the beta ÷ counted testers | PostHog | ≥ 80% |
| T4 | Core action success | Completed ÷ requested for each of the five core actions (\*), counted from the app’s events and excluding valid refusals (e.g., a full party) | PostHog | ≥ 95% each |
| T5 | Feature usage | Opened each screen ÷ counted testers | PostHog | Report only |
| T6 | Error rate | 5xx responses ÷ requests; failed app requests by route and reason, excluding valid refusals | CloudWatch, PostHog | 5xx ≤ 1% |
| T7 | Crashes and ANRs | Number of crashes and ANRs with the number of sessions, by app version | Sentry | ANRs ÷ sessions &lt; 1%; all triaged within 24 hours |
| T8 | Latency | Daily p95 response time of the main server, read with server and database CPU to adjust the tester limit | CloudWatch | ≤ 1 s |

### 3.4 Privacy and Consent

- **Consent:** before onboarding, testers are told what is collected, why, who receives it (Sentry and PostHog, both in the US), and how long it is kept, and give their consent
- **Opt-in and opt-out:** usage data and survey emails are opt-in, and every feature works without them; usage data and crash reports can be turned off at any time in 내 정보
- **Data minimization:** PostHog and Sentry receive only random account and conversation IDs, app and device information, route patterns, error messages, and types and counts such as an answer’s type or a party’s number of members; no names, emails, student IDs, GPS positions, friends, party titles, AI questions or answers, or session replays. Sentry also keeps the country, region, and city it infers from the connection, but not the IP address. Database records are reported only in aggregate
- **Access and retention:** team members only, and results do not identify testers; Sentry up to 90 days, PostHog one year, survey responses and bug reports until the course ends

## 4. App-specific AI Quality Evaluation

### 4.1 Quality Criteria and Thresholds

| AI feature | Quality criterion | Threshold |
|---|---|---|
| **Meal and meeting plans, invitations, and solo plans (US-AI-07 to 10)** | Plans for the right day, meal, time, and price | ≥ 80% |
| **Event and party search, joining before recruiting, and creating a party (US-AI-02, 03, 04, 06)** | Finds the right events and parties, offers joining before recruiting, and creates a party as asked | ≥ 80% |
| **Lookups and study spaces (US-AI-01, 11, 12)** | Finds the right menu, hours, place, schedule, or study space, or says there is none | ≥ 80% |
| **관정도서관 booking (US-LIB-02)** | Right space and time, or a refusal with the reason | ≥ 80% |
| **Timetable screenshot reading (US-CLASS-02)** | Every class time within 5 minutes, name and room exact, classes grouped right, and nothing invented | 100% |
| **All features** | Server answer time | p95 ≤ 8 s |

### 4.2 Method

| Item | Plan |
|---|---|
| **Evaluation set** | Cases in main-server/eval/cases written for answers on the map. Cases and metrics for the recent AI improvements will be added by December 4. The timetable reading keeps its frozen set in main-server/eval/timetable-reading (9 screenshots with 115 class times, each read 3 times) and runs it again on the beta build, since its code changed after November 20 |
| **Same as the beta app** | Every case is sent with all the capabilities the beta app declares, and expected answers are corrected for this before the freeze |
| **Scoring** | At least three runs per case; judged by code, not by a model: action, tool, conditions, cards, and wording. Percentages are shares of passing case-runs |
| **Freeze** | Cases, metrics, thresholds, and scoring code are committed by December 4, before the first official run, and never edited; a correction is added beside the original with its reason |
| **Runs** | By December 6 and on the last beta build (December 11); results added to the Testing Documentation |
| **Earlier evaluations** | Testing Documentation 3.3, 3.4, 3.6, and 3.7 (November 20) asked as older app versions do, without answers on the map, so their thresholds and results are not carried over. Questions that still apply are reused with new expected answers |

### 4.3 Failure Analysis and Use of Beta Data

| Source | What we review | When |
|---|---|---|
| **Evaluation runs** | Every failed case-run, from its saved record | After each run |
| **PostHog** | Failed answers by reason; answer time and in-app action (O2) by answer type; action-button acceptance: answers whose action button the tester pressed and that led to its result (a party created or joined, a seat booked, or a solo plan saved) ÷ answers that showed an action button, by answer type | Daily |
| **PostHog (timetable reading)** | Imports that added at least one class ÷ imports started. Misses the app knows of: classes it could not add, by reason. Misreads: imported classes the tester edited or deleted within a day ÷ imported classes. Misses found by testers: classes added by hand within a day of an import ÷ (imported classes + classes added by hand), read as an upper bound, since some may not have been in the screenshot. Also the reader used and the reading time | Daily |
| **Slack alerts** | SNU Now AI errors on the main server | Daily |
| **Bug reports** | Wrong answers reported by testers | Daily |
| **Survey** | How useful the answers were and what testers did with them | After December 11 |

- **Failure categories:** wrong tool or action, wrong facts, unclear request not clarified, wrong refusal, wrong map display, too slow
- **Use of beta data:** a failure we can reproduce becomes a new case in the evaluation set and is reported separately from the frozen cases
- **Sensitive inputs:** questions and answers are not collected, and new cases are written without testers’ personal details

## 5. Feedback and Bug Handling

### 5.1 Feedback Survey

| Item | Plan |
|---|---|
| **When** | December 11 |
| **How** | In-app card for everyone (to be added), plus email for testers who opted in; voluntary |
| **Topics** | Ease of setup and of using the main features; usefulness of SNU Now AI’s answers and what testers did with them; meeting new people through parties, and what got in the way; overall satisfaction and suggestions |
| **Reward** | Small prize draw among all respondents, regardless of their answers; contact details collected in a separate form |
| **Analysis** | Reported with the response rate; open-ended answers grouped by theme and read alongside the related metrics |

### 5.2 Bug Handling

| Severity | Criteria | Fixed within |
|---|---|---|
| **1 (Severe)** | A crash, a privacy leak, or a core flow (first run, friends and location sharing, SNU Now AI, or parties) that cannot be completed | 24 hours |
| **2 (Significant)** | A core flow that needs a workaround, or a misleading answer such as a wrong departure time | Before the beta ends |
| **3 (Minor)** | Cosmetic issues, or problems outside the core flows | Backlog |

- **Reporting channels:** the open chat room for testers and a bug report form, both linked in recruitment posts; the bug report button in 내 정보 (to be added); Sentry crash alerts, Slack server alerts, and the team’s own use
- **Priority:** by severity, then by number of testers affected; privacy issues are always severity 1
- **Tracking:** one GitHub issue per bug with a severity label, linked to its Sentry issue or Slack alert; new reports triaged at the daily standup
- **Fix verification:** CI passes → fix released → reporter or team member repeats the steps on the released build → no new Sentry events → issue closed
- **Recovery:** a JavaScript fix goes out over the air. A bad update or server release is undone by running the Release workflow again on the previous release’s tag. A native crash cannot be fixed over the air: it needs a new APK with a higher version, which the in-app update prompt asks testers to install

## Change Log

| Date | Change | Reason |
|---|---|---|
| **November 29, 2026** | Plan submitted; later changes are added below | – |
| **December 4, 2026** | O3’s party counts come from main server events instead of database snapshots. The events of Section 3.2 were added, with a conversation ID that links an AI answer to the action taken from it | A party is deleted when it ends, so snapshots taken a few times a day miss short parties; the ID shows which answer an action came from |
