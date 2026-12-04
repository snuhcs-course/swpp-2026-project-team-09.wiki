This page logs the team's meetings, with one section per iteration. Every iteration has a kickoff meeting, a mid-iteration check-in and an iteration review, and other team meetings are added under their date. Daily updates are in the [Daily Standup Meeting Log](Daily-Standup-Meeting-Log).

## Format

Each meeting has one entry. Click a meeting to open it.

- **Agenda:** what the meeting is for.
- **Attendees:** who took part.
- **Decisions:** what the team agreed on.
- **Discussion:** what was said and why.
- **Open questions:** what is still open. Optional.
- **Action items:** who does what by when. Optional.

<details>
<summary><b>Meeting template</b></summary>

```markdown
<details>
<summary><b>Meeting name (YYYY-MM-DD)</b></summary>

**Agenda:**

**Attendees:**

#### 📌 Decisions

1. **Topic:**

#### 🗣️ Discussion

- **Topic:**

#### ❓ Open questions

1. **Topic:**

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|

</details>
```

</details>

## Iteration 1: Planning and Prototyping (2026-09-28 – 2026-10-09, PM: 윤유상)

<details>
<summary><b>🚀 Kickoff meeting (2026-09-28)</b></summary>

**Agenda:** Agree on the Iteration 1 goal, the roadmap, the way of working and the technical setup.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Iteration 1 goal:** a runnable Android prototype in which a student joins a Party for a campus event and finds its members on the map.
2. **Roadmap:** Iteration 1 finishes most of the core features. Iteration 2 connects the AI features and finishes implementing all features. From Iteration 3, the team focuses on testing, review, improving existing features and expansion, including starting deployment.
3. **Way of working:** spec, then tickets, then pull requests.
   1. The PM of each iteration writes the spec in `.scratch/` with `/grill-with-docs`, based on the final proposal, the schedule and team discussion.
   2. Each owner splits the spec into tickets with `/to-tickets` in their own session. One ticket becomes one pull request.
   3. The owner implements a ticket with `/implement`.
   4. The skill settings are kept in the repository, so that everyone works with the same skills and rules.
4. **Servers:** the backend is split into main, socket, match and worker servers. The match server has its own database. Redis holds volatile data and reduces load. PostgreSQL holds persistent data.
5. **Clients:** the mobile app uses Expo (React Native) and the admin web uses Next.js.
6. **Map:** Kakao Map, because it provides walking routes.
7. **Admin:** the admin web handles basic management of user data and events, which is inconvenient to do directly in the database. In Iteration 1 it covers creating and editing events.
8. **External APIs:** Google sign-in, dining, timetable and events are checked first. The shuttle is shown at the stop it is at. Between two stops, it is shown at the stop it left, because the source gives no position in between.
9. **Milestones:** the first pass of the backend is done by 10-02. The mid-iteration check-in on 10-04 reviews it together with the wireframes and adjusts the tasks.
10. **Meetings:** a daily standup in the team DM around midnight, a mid-iteration check-in at the end of the first week of each iteration, and an iteration review on its last day.

#### 🗣️ Discussion

- **Frontend:** work starts around 09-30 with provisional login, map and timetable screens. The wireframes matter most, and about a week until 10-04 goes into them. The event-to-party, friend meetup, dining and shuttle screens are built on the wireframes afterwards.
- **SNU SSO:** access to the SNU SSO login portal seems to be given only to larger institutions.

#### ❓ Open questions

To settle by the mid-iteration check-in.

1. **Deployment timing:** the team agreed to start deployment in Iteration 3, but the schedule has no deployment task before Iteration 5.
2. **Map switch:** the prototype uses Naver Map. Either the whole map moves to Kakao, or the map stays on Naver and only walking routes come from Kakao's REST API. Someone also needs to register the Kakao app and get its key.
3. **Socket role:** send location data over the socket, or send only a change signal and let the app fetch the data over HTTP, as the prototype does.
4. **Worker server:** keep it or move its jobs to the main server. This should be decided before the feeds are connected.
5. **AI matching:** keep matching rule-based in Iteration 1 and add AI in Iteration 2, or not.
6. **Admin scope:** when user data management is added. Iteration 1 covers events only.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 윤유상 | Write the Iteration 1 spec in `.scratch/` (P3) | 09-29 |
| 윤유상, 김태현 | Finish the first pass of the backend: feeds, basic matching and location sync (P7, P8) | 10-02 |
| 안진영, 함재현 | Demo use cases, wireframes and UI transitions (P9) | 10-04 |
| 윤유상 | Run the mid-iteration check-in, settle the open questions and update the tasks (P10, P11) | 10-04 |

</details>

<details>
<summary><b>🔍 Mid-iteration check-in (2026-10-04)</b></summary>

**Agenda:** Check the progress of the backend and the frontend, and settle how to work on P06 and its scope.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Way of working:** The frontend implements screens with fake data first. Once that is done, it passes its requirements to the backend, which then implements what is needed.
2. **Data integration:** Only the interfaces are fixed first, and the mock data is written to match them.
3. **Merge policy:** No separate branch is created for each P. Work is merged straight into main. Squash merge is used, so merging a whole P at once would erase all of its commit history. Merges into main are therefore done per ticket.
4. **P06 scope:** The scope is reduced to the login screen and the map screen that appears after login, on Android and iOS. Anything else is handled by adding a task when needed.

#### 🗣️ Discussion

- **Documents:** The documents will be worked on and submitted on Thursday. Drafts already exist. The goal is to have the backend roughly done before Thursday.
- **Backend progress:** P4, P5 and P7 are done, and P8 is planned to start today. Once P8 is done, the backend will be almost complete. After that, the plan is to refine the backend based on the wireframes and implement additional APIs.
  - **P4** (about 16 tickets): `.github` includes CI and a PR template. The frontend PRs that are currently open should also be updated to follow the template. Attaching screenshots under Test results makes it faster to see the progress.
  - **P5:** researched how to get the shuttle, dining and event data.
  - **P7:** implemented the feeds based on the P5 research.
    - **Haengsha:** event information is crawled and then extracted with AI. AI was going to be left out of Iteration 1, but it will be added.
    - **Shuttle:** for now, it is only possible to see which stop the shuttle is at. The team is asking the university office and the operating company for the data.
    - **Dining:** the job that collects the menus periodically is implemented.
  - **P8** (planned): basic Party features and location sync.
- **Frontend progress:** The wireframes for all screens are done. Apart from small fixes, no big changes are expected.
- **Why the P06 scope was reduced:** The original P06 task had pulled in later steps, such as the P9 wireframes and the detailed implementation from P13 onward, and turned into one large task.

#### ❓ Open questions

1. **iOS:** the other parts seem to have no problems, but whether only the map module needs to be set up separately is not confirmed.

</details>

<details>
<summary><b>🏁 Iteration review (2026-10-09)</b></summary>

**Agenda:** Close Iteration 1 and talk about the direction of Iteration 2.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Closing Iteration 1:** After this meeting, only today's daily standup and this meeting log remain.
2. **Next meeting:** The Iteration 2 kickoff is on 2026-10-10 at 13:00.

#### 🗣️ Discussion

- **AI in Iteration 2:** Iteration 2 brings in AI, and the team needs criteria to evaluate it. A benchmark would record which model and which prompt gave which score, so that the choices rest on evidence.
- **Testing document:** The testing plan is written from the start of the iteration, not at its end.
- **Server:** The servers should be deployed. Checking the app against servers that run locally is getting hard.
- **Main feature:** The app has many small features and needs one main feature that ties them together.

#### ❓ Open questions

1. **Main feature:** What the main feature is. The team thinks it through and prepares to get the TA's feedback once more next week.

</details>

## Iteration 2: AI Features and Integration (2026-10-10 – 2026-10-23, PM: 안진영)

<details>
<summary><b>🚀 Kickoff meeting (2026-10-10)</b></summary>

**Agenda:** Agree on the Iteration 2 goal, the roadmap, the way of working and the technical setup.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Iteration 2 goal:** build the AI assistant, strengthen testing, set up CI/CD and run the backend on the Dev server. Until now the servers ran locally for debugging.
2. **Meetup retired:** the Meetup and the private Party overlapped. The Meetup is removed and its endpoint now makes a private Party, so networking keeps only public and private Parties.
3. **AI party matching dropped:** it is removed from the scope.
4. **Mocks replaced:** the features that run on the wireframe mocks are implemented for real. All logic lives in the backend, and the app only sends requests.

#### 🗣️ Discussion

- **Testing:** tests already exist, but they are strengthened in this iteration.
- **Why AI party matching was dropped:** it blurred the core experience, which is either friends meeting while sharing their locations or AI matching strangers, and the app should be about one of them. The scope was also too wide, and the matching is hard to evaluate.
- **Where the logic lives:** the team chose between writing the logic in the app and only sending requests to the backend, or the reverse, and decided to keep all logic in the backend.

#### ❓ Open questions

1. **AI backbone:** which model and framework the AI assistant is built on.
2. **Evaluation:** how to evaluate the AI assistant.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 안진영 | Write the Iteration 2 specs (P2) | 10-11 |
| 윤유상 | Build and test workflow (P3), and connect the backend to the server (P4) | 10-14 |
| 김태현 | Deploy to the Dev server (P5) | 10-15 |
| 안진영 | Party and Quest UI (P6) | 10-17 |
| 안진영 | Timetable OCR (P13) | 10-18 |
| 함재현 | AI activity chat (P7), personal events (P8) | 10-17 |
| 안진영, 윤유상, 김태현 | Unit, integration and end-to-end tests (P9–P11) | 10-17 |
| 윤유상, 김태현 | Cache updates and notifications (P12) | 10-18 |
| 안진영 | Run the mid-iteration check-in (P14) | 10-18 |

</details>

<details>
<summary><b>🔍 Mid-iteration check-in (2026-10-18)</b></summary>

**Agenda:** Check the progress, find a way past the server issues that slow development down, and prepare the midterm presentation.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **AI backbone:** the AI assistant runs on Claude Haiku 5.5.
2. **Evaluation:** how to evaluate the AI assistant is decided after the midterm presentation.
3. **Timetable OCR:** its accuracy is improved again in the usage fixes (P20).
4. **Server and builds:** after the midterm presentation, the team tries moving the Dev server to AWS and adding OTA updates, so that a merged feature reaches a phone without a new build.

#### 🗣️ Discussion

- **Progress:** P6, P7 and P13 are implemented, and the AI assistant was confirmed to work.
- **Timetable OCR:** it fails on a fair number of screenshots.
- **Server:** the school server blocks connections from outside the campus network, which is the biggest bottleneck in development.
- **Builds:** every build takes long, so checking a merged feature on a phone is slow. Moving the server to AWS and adding OTA updates came up as the answer.

#### ❓ Open questions

1. **OCR accuracy:** how to raise the accuracy of the timetable OCR.
2. **Tool-call limit:** the AI assistant fails fairly often when it hits the limit on tool calls. How to solve this.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 안진영 | Prepare the midterm presentation (P15) | 10-19 |
| All | Midterm presentation (P16) | 10-21 |
| 김태현 | Move the Dev server to AWS and add OTA updates | After 10-21 |
| 함재현 | Improve the timetable OCR in the usage fixes (P20) | 10-22 |
| 함재현 | Fix the AI assistant's failures on the tool-call limit | 10-22 |
| 안진영, 함재현 | Decide how to evaluate the AI assistant (P19) | 10-22 |

</details>

<details>
<summary><b>🏁 Iteration review (2026-10-23)</b></summary>

**Agenda:** Review Iteration 2 and agree on the open decisions.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Push notifications:** Push alarms and notifications are held until Iteration 3.
2. **AWS:** Moving the servers to AWS is done.

#### 🗣️ Discussion

- **AI in Iteration 3:** After running the experiments with the AI metric, the team needs a plan to raise the Assistant's agentic performance.
- **SNU SSO:** The team asks the IT center (정보화본부) whether SNU's SSO can be used. If it can, plan features built on it, such as reserving study spaces.

#### ❓ Open questions

1. **STT and autocomplete for the AI chat:** Thinking through the user scenarios, neither seems likely to be used. STT is dropped. Autocomplete is checked against its scenarios again at the Iteration 3 kickoff, which decides whether to add it.
2. **Technical depth:** A user scenario that needs the AI Assistant and shows technical depth.

</details>

## Iteration 3: Advanced Testing and Evaluation (2026-10-24 – 2026-11-06, PM: 김태현)

<details>
<summary><b>🚀 Kickoff meeting (2026-10-24)</b></summary>

**Agenda:** Confirm the tasks Iteration 3 must cover, discuss additional features, and set the team's direction (user scenarios and technical depth).

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Tasks Iteration 3 must cover:** the midterm presentation, freezing the AI evaluation criteria, improving the AI chat, the heuristic evaluation (HE), evaluating AI performance, updating the testing document, and the design process and DevOps documentation.
2. **Midterm presentation:** over the weekend, the team decides what to say on each slide, short of a full script. A review then checks the keywords and anything left out.
3. **Freezing the AI evaluation criteria:**
   - The criteria go into section 3, AI module testing, of the testing document, and the thresholds are committed to the wiki before the first official measurement.
   - The metrics also cover the direction of the chat improvements and the new features.
4. **HE:** other teams test our app (to be announced). The team sorts the results by severity and decides what to fix. The fixes themselves are made in Iteration 4.
5. **Testing document:** two sections are new.
   - **3. AI module testing:** the evaluation criteria and the measured results.
   - **4. Acceptance testing:** the plan for the UAT in Iteration 4.
6. **Design process and DevOps documentation:** written so that the project's technical depth is recognized.
7. **Usage fixes:** if there is time, or a major bug appears, they get a task of their own.
8. **Additional features:**
   - In (+): OTA updates, location privacy, and autocomplete in the AI chat (depending on the direction).
   - Out for now (−):
     - **Timetable OCR:** already improved, and low priority.
     - **Notifications (push and in-app):** they work the same way on the server side and would serve friend requests, Party requests and so on.
     - **User data collection and admin site improvements:** a required item of Iteration 5.
9. **Direction:** the basic AI chat built so far keeps improving in performance, and the design process document is written alongside it.
10. **Final conclusion: make the user scenarios concrete through the AI Assistant.**
    - Add more events and Parties, and check whether the Assistant handles them well as it is.
    - Over the weekend, list what the AI Assistant can do and attach user scenarios to its main features.
    - Implement until the meeting, and fix things after it.
    - **Judging performance:**
      - Performance is judged by the *results* of the quests that come out of a scenario.
      - The team tries to draw objective metrics (final results, tool use) even from subjective aspects, including at the midterm presentation.
      - Figures such as token usage are intermediate metrics.

#### 🗣️ Discussion

- **How user data is collected:** companies record events through analytics, event servers and clients, and test by user story and flow. Doing the same would need a separate server.
- **User scenarios and technical depth:** how to define the user scenarios, whether AI can reach them more efficiently, and where the technical depth lies in that process.
- **윤유상**
  1. **Quest packages by student type:**
     - Freshmen, senior students and exchange students each want different scenarios. Individual quests, such as getting a student ID, finding study spaces or registering a card, are offered as a package.
     - Since the point is asking about what you do not know, it belongs inside the AI Assistant, which tells users what it can do.
     - The AI does not go online. The team prepares the information in advance and serves fixed lines as packages, depending on the request.
     - Questions the Assistant cannot answer are recorded and patched.
     - The Assistant learns abbreviations such as 학관, 공간 and 윗공, through personalization or an evolving agent. Where 함재현's idea centers on profiles, this task centers on geographic information.
  2. **Using poster photos:**
     - Information is extracted from a photo of a poster the user is interested in, and a quest and a recruitment post are made from it.
     - A Gmail integration pulls in more detailed information.
     - Duplicate events are detected, and recruitment posts for the same event are grouped. Judging well whether two posts are about the same event is the technical depth. The board exists, but it does not group posts.
- **함재현: matching people**
  - Looking into the problems freshmen, third- and fourth-year students and exchange students actually face, the core is human interaction.
  - 밥약 (a senior treating a junior to a meal) works, but the relationship often ends after one meeting, the purpose fades, or only the senior pays. It is also hard to know whom to ask.
  - **Goal:** fix one-off relationships. Users are matched by the similarity of the preferences in their profiles, so that a match is more likely to last from the start.
  - **What the AI does:**
    - Each match is managed by a shared agent assigned to it. It passes on the junior's questions or suggests icebreakers.
    - Before they meet, it suggests to the senior what the junior is curious about and topics to break the ice.
  - **Advantage over just using Claude:** matching is based on the users' information, and that information is known in advance and applied automatically. Matching starts within the same department, with strangers as an option.
  - **Technical depth:** whether matching similarity leads to real satisfaction remains a weakness. A user survey could justify it.
  - **What sets it apart:** compared with older matching platforms without AI, it has to stand out in the icebreaking and the matching itself.
- **안진영: focusing on one feature**
  - It is doubtful whether human interaction would be rated well. It is strong as a user story, but the measure of whether it works is heuristic.
  - As an alternative, the team could focus on one feature, the Gwanjeong Library seat reservation. If the app opens the login page and the user logs in, it can fetch the token and look up the seats.
  - It would likely be done as a script. It is a hard task and so adds technical depth, but the legal issues need to be considered.
- **Privacy:** some people are sensitive about what information the AI can reach.
  - It is unknown how well the app protects privacy now, and there is reportedly no metric for it.
  - Building technical depth here could let the app serve these people too.

#### ❓ Open questions

1. **Evaluating matching:** how to show that similarity leads to real satisfaction.
2. **Gwanjeong Library reservation:** whether it raises legal issues.
3. **Privacy metric:** how to measure privacy protection.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 김태현 | Midterm presentation (P2) | 10-26 |
| 안진영 | Add OTA updates (P3) | 10-27 |
| 김태현 | Add an AI Assistant feature: meals and Parties in free time (implementation and metric) (P4) | 11-01 |
| 함재현 | Add an AI Assistant feature: join or recruit (implementation and metric) (P5) | 11-01 |
| 안진영 | Add an AI Assistant feature: freshman package and Gwanjeong Library (implementation and metric) (P6) | 11-01 |
| 윤유상 | Add an AI Assistant feature: chat input that learns from use (implementation and metric) (P7) | 11-01 |
| 윤유상, 김태현, 안진영, 함재현 | Freeze the AI evaluation criteria (eval set, thresholds) (P8) | 11-01 |
| 김태현 | Run the mid-iteration check-in (P9) | 11-01 |
| 윤유상, 김태현 | Improve location privacy (auto-off zones) (P10) | 11-03 |
| 김태현 | Prepare the heuristic evaluation (APK, core features and UI flows) (P15) | 11-03 |
| 김태현 | Improve the AI Assistant feature from the evaluation results: meals and Parties in free time (P11) | 11-04 |
| 함재현 | Improve the AI Assistant feature from the evaluation results: join or recruit (P12) | 11-04 |
| 안진영 | Improve the AI Assistant feature from the evaluation results: freshman package and Gwanjeong Library (P13) | 11-04 |
| 윤유상 | Improve the AI Assistant feature from the evaluation results: chat input that learns from use (P14) | 11-04 |
| 김태현 | TA meeting (P16) | 11-04 |
| 안진영 | Evaluate AI performance (P17) | 11-04 |
| 김태현 | Heuristic evaluation (P18) | 11-04 |
| 윤유상 | Review the HE feedback (P19) | 11-05 |
| 윤유상, 김태현, 안진영, 함재현 | Write the AI Assistant design documentation (P22) | 11-05 |
| 윤유상 | Write the DevOps documentation (P23) | 11-05 |
| 김태현 | Update the test document (AI evaluation results, UAT stories) (P20) | 11-06 |
| 김태현 | Update requirements and design (P21) | 11-06 |
| 안진영 | Update the AI Collaboration Report (P24) | 11-06 |
| 김태현 | Update the schedule and review progress (P25) | 11-06 |
| 김태현 | Run the Iteration 3 review (P26) | 11-06 |

</details>

<details>
<summary><b>🔍 Mid-iteration check-in (2026-11-01)</b></summary>

**Agenda:** Each member shares the progress of their task, the plan from here, and what the others need to know.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **No development merges during the shuttle collection:** from 11-02 08:00 to 11-03 21:00, nothing is merged into `development`, because a restart from a deploy drops that stretch from the shuttle data. Merges into `3.0/Main` are fine.
2. **Frozen evaluation sets stay frozen:** a frozen set is never edited. A fix goes in as a new version.
3. **Changes to the chat prompt or tools are announced first:** they move the baseline, as when R0p had to be run again after the P04 PRs ($3.21). Ticket 07 changes the chat prompt and tools, so 안진영 times its merge with 함재현 to stay clear of the P05 measurement.
4. **P05's AI stays off in production:** `AUTOMATIC_JUDGEMENT`, `EXTRA_SNU_COLLECTION`, `SAME_EVENT_TITLE_RULE` and `SAME_EVENT_AI_CHOICE` are all off, and a person turns them on after the evaluation.
5. **Deploy order for P05:** the collection message format changed, so the server and the worker go out in the same Release, with the main server first.
6. **Native changes need a version bump:** a change to `app.json`, a config plugin or a native package, even a one-line comment, is a native change and breaks OTA updates. The version must go up, or CI fails (CLAUDE.md, "The app's native files").
7. **1.0.1 native release:** it adds a webview module and ships soon. After it, everyone installs the new APK once to keep receiving updates, and the app shows an update notice.
8. **Gwanjeong booking behind a switch:** it can be turned off with `LIBRARY_BOOKING_ENABLED` until the school's rules are checked.

#### 🗣️ Discussion

- **P03 OTA updates (안진영):** all five tickets are merged into `3.0/Main`.
  - When only JavaScript changes, a tag is enough, and the app updates itself on its next launch (EAS Update; rollback checked).
  - An app below the required version shows "업데이트가 필요합니다", checked on real Android and iOS phones.
  - When native code changes, CI builds the Android APK and attaches it to the Release. This is merged, and the real build is checked with the 1.0.1 release.
- **P04 공강 파티 and 공강에 밥 (김태현):** all six tickets are merged into `3.0/Main`. The chat now finds Parties to go to in free time, and friends and restaurants to eat with.
  - The criteria are frozen: 40 Assistant cases (80% overall, 70% per category), 30 walking pairs, and the shuttle times.
  - The shuttle collector is installed and collects automatically from 11-02 08:00.
  - Left: the first official Assistant run (only a one-case smoke run so far), and the walking and shuttle measurements.
- **P05 join if one exists, recruit if not (함재현):**
  - Done: tickets 01 to 10a, with the evaluation sets, answers and thresholds frozen (as promised for 11-01), the extra.snu collector as a new source, AI Judgement and publishing of events, same-event detection, and the admin screen.
  - In progress: the collection evaluation (ticket 09). There is no official score yet.
  - Left, about three tickets: better chat search (time, seats, ranking, place), "join if one exists, recruit if not", one full evaluation, a phone check of the period cards, and a check of the extra.snu collector on the real site.
- **P06 freshman package and Gwanjeong (안진영):** the spec and ten tickets are merged, and four phase-1 PRs are in review.
  - Done: the freshman package except its backend integration, and Gwanjeong sign-in and booking.
  - In progress: the metric, the package's backend integration, and the Gwanjeong GUI and features beyond booking.
- **P07 input that learns from use (윤유상):** the server and app are built but not merged.
  - Abbreviations such as 학관 and ㅎㄱ are read by rules.
  - When there are several candidate places or friends, the user picks one from chips.
  - A chosen word becomes the user's own alias at once, and an alias agreed by three or more accounts becomes global.
  - Opening the chat shows a one-line gray suggestion without calling the model.
  - Of the rules the model proposes, only those verified by replay run without the model.
  - The measurement tool is done. On the dev set, top-1 is 33/38 with rules alone and 35–36/38 after alias learning (tuning figures). The test set and thresholds are not frozen yet (P8).
- **Repeated text after #164:** once #164 is merged, every chat reply shows the text of all its steps, not only the last one, so parts of an answer can repeat (of 40 samples, 5 were almost doubled and 18 partly overlapped). This is the same change 윤유상 committed. 함재현 tries to fix the overlap with a prompt rule in ticket 11.

#### ❓ Open questions

1. **P04 regressions:** `follow-up-yes-after-menus` fails since #142 (G1 = 1), and `live-lunch-then-seven` went from 3/3 to 0/3 in R0a. Is this a regression or noise?
2. **More event sources:** is adding more event sites to P05 worth the effort?
3. **Gwanjeong booking rules:** does the school allow booking from the app? This is checked at the TA meeting.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 김태현 | Run the first official P04 Assistant evaluation, walk the 30 pairs, ride the shuttle five times, and collect the shuttle location logs (P11) | 11-04 |
| 김태현 | Check the `follow-up-yes-after-menus` failure and the `live-lunch-then-seven` drop | — |
| 함재현 | Finish P05: chat search, join or recruit, one full evaluation, the phone check and the real-site check of the extra.snu collector | — |
| 함재현 | Tune the prompt rules and tools from the AI test results, including the repeated text after #164 (P12) | 11-04 |
| 함재현 | Look into whether more event sources are worth adding | — |
| 안진영 | Finish P06: the metric, the package's backend integration, and the Gwanjeong GUI and extra features | — |
| 안진영 | Ship the 1.0.1 native release | — |
| 안진영 | Look into booking and lookup for other campus facilities, and more freshman package scenarios | — |
| 안진영 | Check the Gwanjeong booking rules at the TA meeting | 11-04 |
| 윤유상 | Freeze the P07 test set and thresholds (P8) | — |
| 윤유상 | Show the gray suggestion after every reply too, then try inline completion while typing | — |

</details>

<details>
<summary><b>🏁 Iteration review (2026-11-06)</b></summary>

**Agenda:** Review Iteration 3 and set the direction for Iteration 4 from the professor's feedback.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Iteration 4 direction:** the Assistant's work is shown on the map and in the UI, interactively and visually, instead of only in the chat. The Assistant's goals, its current work and its features stay the same.
2. **How, not what:** Iteration 4 changes how the existing behavior is shown, rather than adding new ideas as new features.

#### 🗣️ Discussion

- **Iteration 3:** the team added several Assistant features and evaluated them.
- **Professor's feedback:** late in the iteration, the professor's feedback shifted the direction slightly. The app's core is the map and the Assistant working on it, but the Assistant now leads the user to actions through chat and cards. Put simply, the feedback asked why the app does not use the map it has.

#### ❓ Open questions

1. **Held items:** which of the held items go into Iteration 4, once their priority is ranked again against the new direction.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 함재현 | Run the Iteration 4 kickoff (P1) | 11-07 |
| All | Rank the held items again and settle the Iteration 4 tasks | — |

</details>

## Iteration 4: Hardening and User Acceptance Testing (UAT) (2026-11-07 – 2026-11-20, PM: 함재현)

<details>
<summary><b>🚀 Kickoff meeting (2026-11-09)</b></summary>

**Agenda:** Confirm the tasks Iteration 4 must cover, settle the items held from Iteration 3, and share ideas for the AI-map integrated feature.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Tasks Iteration 4 must cover:** developing the AI-map integrated feature, fixing the issues found in the HE, and preparing, running and reviewing the UAT. If needed, the code and documentation for measuring the software in production are prepared too.
2. **UAT:** the team likely turns its user stories into positive, negative and boundary test cases and gives them to the testers as the acceptance criteria.
3. **Items held from Iteration 3:** chat autocomplete, the move from OpenRouter to the Claude Console, and whether to write the AI design documentation.
   - **Chat autocomplete:** it is ready. It goes in once the main work of Iteration 4, the AI-map integrated feature, is done, if it is still worth adding.
   - **OpenRouter to the Claude Console:** it is ready too. The TAs can provide more OpenRouter keys, so the move happens only if the keys look like running short.
   - **AI design documentation:** still held.

#### 🗣️ Discussion

- **AI-map integrated feature:** each member shared an idea.
- **윤유상: a planning system for everyday questions**
  - Even for everyday lines such as "심심해" (I'm bored) or "배고파" (I'm hungry), the agent plans its answer around the user's timetable and location.
  - The timetable and the locations on the map shape the answer, and the result is shown on the map. The team agreed on this shape.
- **함재현**
  1. **Asking with gestures on the map:**
     - The other members' ideas show the results of a conversation on the map. This idea turns that around: the question itself is a gesture on the map.
     - For example, circling an area leads to questions about what can be done there or the nearest shuttle, so the AI works on the map.
  2. **Smart routing:**
     - Users often move around while looking for events and Parties.
     - From the OSM data on the campus's slopes, stairs, walking paths and forest trails, the app offers several routes, and the AI recommends one.
- **김태현: answers drawn on the map**
  - The agent's chat answers happen on the map, and it does not call a separate feature for each question.
  - Instead, it picks and combines, as the situation needs, the seven tools of a "map vocabulary": reach, route, what is here, people, time fit, meeting and order.
  - Answers are drawn only in fixed forms, such as result cards and lists, a timeline and chips for the next question.
  - **Answering on the map before being asked:** above a certain zoom, answers to frequent questions appear on the map as cards without the user asking.
- **안진영: choices gathered on the map**
  - Once the agent gets the first instruction in the chat, it gathers the user's choices interactively on the map, shows the information along the way, and goes as far as the action.
  - This would show visually how the map-based service and the AI features come together. 안진영 is thinking about a feature that draws the results of the existing chat answers graphically on the map.

#### ❓ Open questions

1. **AI-map integrated feature:** the ideas are out, but they need more elaboration. The team meets again on 11-10 for this.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 함재현 | Write the Iteration 4 specs (P2) | 11-08 |
| All | AI-map integration ideation meeting (A1) | 11-10 |
| 함재현 | Write the UAT sheet draft (scenarios and acceptance criteria) (P3) | 11-12 |
| 안진영 | Write the HE revision log (P4) | 11-13 |
| 윤유상 | Design the map-integrated AI Assistant (artifacts, system prompt and input handling) (P5) | 11-13 |
| 함재현 | Fix the HE issues and clean up the features outside the main UI (P6) | 11-14 |
| 김태현, 안진영 | Improve the AI Assistant into the map-integrated version (P7) | 11-15 |
| 함재현 | Run the mid-iteration check-in (P8) | 11-15 |
| 윤유상, 김태현 | Prepare the UAT (APK, accounts and test data) (P9) | 11-15 |
| 함재현 | User acceptance testing, session 1 (P10) | 11-16 |
| 함재현 | User acceptance testing, session 2 (P11) | 11-18 |
| 함재현 | TA meeting (P12) | 11-18 |
| 함재현 | Review the UAT feedback (P13) | 11-19 |
| 김태현, 안진영 | Fix the critical issues from the UAT (P14) | 11-19 |
| 윤유상 | Clean up the features outside the main UI (P15) | 11-19 |
| 함재현 | Add the AI Assistant metric (P16) | 11-19 |
| 김태현 | Update the test document (P17) | 11-20 |
| 함재현 | Update requirements and design (P18) | 11-20 |
| 윤유상 | Update the AI Collaboration Report (P19) | 11-20 |
| 함재현 | Update the schedule and review progress (P20) | 11-20 |
| 함재현 | Run the Iteration 4 review (P21) | 11-20 |

The schedule was confirmed on 11-10.

</details>

<details>
<summary><b>💡 AI-map integration ideation meeting (2026-11-10)</b></summary>

**Agenda:** Make the direction of the AI-map integrated feature from the kickoff concrete, and settle the Iteration 4 tasks and schedule.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Smart routing dropped:** 함재현's smart routing is not built, so that the team's time and effort go to the main feature.
2. **Two steps, design first:** the artifacts and the system design of the map-integrated Assistant are settled first, and the implementation starts after them.
3. **New AI metric:** the Assistant's behavior changes in the new scenarios, so its metric is revised. This is added as a new task (P16).
4. **Clean-up beyond the HE fixes:** besides the HE fixes, the team reworks parts from early development that drifted away from the main feature.
   - **Events on the map:** a newly posted event shows on the map with an exclamation mark, which goes away once the user reads it. An event the user is interested in stays marked.
   - **Matching:** it is taken out of the main UI.
5. **Fewer, larger tasks:** the HE-fix and UAT-fix tasks were split by area, such as UI, AI and backend, and some tasks did not fit the schedule. They are cut down or merged.
6. **Owners and schedule:** the tasks are assigned and the schedule is confirmed. See the action items of the kickoff meeting (2026-11-09).

#### 🗣️ Discussion

- **Wireframes:** 김태현, 안진영, 윤유상 and 함재현 each brought a wireframe.
  - **What they share:** the Assistant's answer is shown on the map, using the elements already on it.
  - **Where they overlap:** several wireframes cover the same features but answer them with different UIs.
  - 윤유상's wireframe covers one scenario: for "배고파" (I'm hungry), the Assistant reads the user's situation, lets the user choose in the UI whether to include friends, and recommends restaurants using the friends' locations.
- **Why design comes first:** the Assistant can do many things. Fixing the UI that each of those features returns as its result, before building, keeps the overlapping wireframes from conflicting in the implementation.
- **Smart routing:** it is useful while moving between events and Parties, but it is far from the core of the AI-map integration.
- **Metric:** the Iteration 3 metric measured answers in the chat. Once the Assistant answers on the map, the same cases no longer measure what it does.

</details>

<details>
<summary><b>🔍 Mid-iteration check-in (2026-11-15)</b></summary>

**Agenda:** Share the progress of each task, and decide which version and scenarios the UAT runs with.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **UAT runs on the previous version:** other teams take part in both UAT sessions and give feedback, so the UAT runs on the version released before the recent merges, with the scenarios the team already prepared.
2. **UAT on the school server, AWS Prod for the new release:** the UAT runs on the school server with the previous version, even though invite links do not work there, because the school server serves only HTTP. The AWS Production server is used to merge the open PRs and try deploying them.
3. **New features between the two UAT sessions are fine:** the plan was to fix only the defects the UAT finds from 11-16. New features merged between session 1 and session 2 do not affect this.

#### 🗣️ Discussion

- **Progress:**
  - Most of what the design artifacts list is done.
  - 윤유상 has nearly finished the AI-map integrated system. What is left is merging the open PRs and checking the result.
  - 함재현 has two P06 tickets left.
- **Releasing the recent merges:** 윤유상 clears the open PRs, releases a new version overnight, and tries it on the AWS Production server, apart from the UAT.
- **Which version to test:** 윤유상 wanted to update the scenarios and run the UAT on the new version once everything is merged. 함재현 agreed in principle, but preparing the sheet and the data server again for a new version is a burden. The team planned to decide on the morning of 11-16, and in the end chose the previous version because other teams take part.
- **Remaining work:** reviewing the UAT feedback (P13), fixing the critical issues from the UAT (P14), cleaning up the features outside the main UI (P15), adding the AI Assistant metric (P16), and the documentation.

#### ❓ Open questions

1. **TA feedback on the UAT sheet:** how to prepare session 1 depends on the TA's reply. The team continues on Slack once it arrives.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 윤유상 | Merge the open PRs of the AI-map integrated system, release a new version and try it on the AWS Production server | 11-16 |
| 함재현 | Finish the two remaining P06 tickets | — |
| All | Settle the UAT preparation on Slack once the TA replies on the UAT sheet | 11-16 |
| 함재현 | Review the UAT feedback (P13) | 11-19 |
| 김태현, 안진영 | Fix the critical issues from the UAT (P14) | 11-19 |
| 윤유상 | Clean up the features outside the main UI (P15) | 11-19 |
| 함재현 | Add the AI Assistant metric (P16) | 11-19 |

</details>

<details>
<summary><b>🏁 Iteration review (2026-11-20)</b></summary>

**Agenda:** Review Iteration 4, and plan UAT cycle 2, which runs on 11-23 at the start of Iteration 5 (Release and Beta Testing, PM: 김태현).

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Testing in Iteration 5:** the team prepares the UAT, the alpha test and the beta test carefully.
2. **Every document read by a person:** Iteration 5 is the last iteration, so team members read all the documentation themselves and give feedback on it.
3. **What Iteration 5 still has to do:** the app shows its selling points more clearly, and its usability and tutorial become easier to understand.

#### 🗣️ Discussion

- **Iteration 4 retrospective:** students rate the app well, which is encouraging. What is left is making the app's selling points come across better, and making its usability and tutorial easier to follow.
- **UAT cycle 2:** it runs on Monday 11-23, early in Iteration 5.

</details>

## Iteration 5: Release and Beta Testing (2026-11-21 – 2026-12-04, PM: 김태현)

<details>
<summary><b>🚀 Kickoff meeting (2026-11-23)</b></summary>

**Agenda:** Set the Iteration 5 roadmap: who does what, and in what order.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Finishing the app (윤유상):** 윤유상 keeps polishing the app until it is finished.
2. **Server error monitoring (김태현):** 김태현 sets up monitoring for the app server's errors. Client errors are optional.
   - Alerts go to a channel such as Slack or Discord.
   - About three log levels are enough: info, warn and error.
   - A simple API test page on the admin site sends a message at each level, so the alerts can be tried by hand.
   - One person owns it, and the goal is to finish it today.
3. **Telemetry (안진영):**
   - The basics, such as counting logins, start now, in parallel with item 1.
   - The rest follows once the app is finished.
   - Where the dashboard lives is decided next week.
4. **Key metrics (함재현):** 함재현 owns the key metrics.
5. **How the team works from here:** tasks are no longer split strictly by person. Members ask each other for help and share the load as it comes.
6. **Checking a PR:** before merging a PR, test it on a phone connected to a laptop. It is the fastest way to check.

#### 🗣️ Discussion

- **Planned work:** strengthening the metric and adding a simple tutorial come after the app is finished.
- **Alert channel:** it is not yet known whether the Slack integration needs a paid plan.
- **Order of the telemetry work:** the screens and flows to record are settled only once the app is finished, so only the basics start now and the rest waits for item 1.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 윤유상 | Finish the app | — |
| 김태현 | Set up server error monitoring: log levels, an alert channel and an API test page on the admin site | 11-23 |
| 안진영 | Start the basic telemetry, such as counting logins | — |
| 안진영 | Finish the telemetry once the app is done, and decide where the dashboard lives | — |
| 함재현 | Key metrics | — |

</details>

<details>
<summary><b>🔍 Mid-iteration check-in (2026-11-29)</b></summary>

**Agenda:** Share where each member stands, and divide the rest of the iteration before the alpha test.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **윤유상:** keeps fixing the app, and finishes strengthening the metric.
2. **김태현 and 함재현:** start on the documentation, and take on more code work if it is needed.
3. **안진영:** strengthens the telemetry, and revises the beta testing plan and the documentation.

#### 🗣️ Discussion

- **Alpha test:** it runs in class tomorrow, 11-30.
- **Documentation:** before the final submission, every document has to be read through by a person, cleared of slop and polished.
- **Beta testing plan:** it still has to be finalized.

</details>

<details>
<summary><b>🏁 Iteration review (2026-12-04)</b></summary>

**Agenda:** Plan the beta test and the wrap-up of the project.

**Attendees:** 김태현, 안진영, 윤유상, 함재현

#### 📌 Decisions

1. **Checking the app before the beta:** until the beta test starts, the team uses the app and looks for anything left to improve.
2. **Finalizing the beta testing plan:** the telemetry and the schedule of the beta are finalized.
3. **Finishing the metric:** the metric is completed.
4. **Final update of the documents:** the documents get their final update, with the finished metric and as of the end of the project.
5. **Poster presentation and final submission:** the team prepares the poster presentation and the final submission.

#### 🗣️ Discussion

- **Remaining issues:** checking the app before the beta, finalizing the beta testing plan, and preparing the poster presentation and the final submission are what is left for the last iteration.

</details>
