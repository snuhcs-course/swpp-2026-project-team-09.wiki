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

<details>
<summary><b>🔍 Mid-iteration check-in (2026-11-01)</b></summary>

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

<details>
<summary><b>🏁 Iteration review (2026-11-06)</b></summary>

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
