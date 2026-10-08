This page logs the team's meetings, with one section per iteration. Every iteration has a kickoff meeting, a mid-iteration check-in and an iteration review, and other team meetings are added under their date. Daily updates are in the [Daily Standup Meeting Log](Daily-Standup-Meeting-Log).

## Format

Each meeting has one entry. Click a meeting to open it.

- **Agenda:** one line on what the meeting is for.
- **Attendees:** who took part.
- **Decisions:** what the team agreed on. They come first, because they are what a reader looks for.
- **Discussion:** what was said and why, without repeating the decisions.
- **Open questions:** what is still open and by when it should be settled. Leave the section out when there are none.
- **Action items:** who does what by when, with the task ID from the schedule. Leave the section out when there are none.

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
5. **Servers:** the backend is split into main, socket, match and worker servers. Redis holds volatile data and reduces load. PostgreSQL holds persistent data.
6. **Clients:** the mobile app uses Expo (React Native) and the admin web uses Next.js.
7. **Map:** Kakao Map, because it provides walking routes.
8. **Admin:** the admin web handles basic management of user data and events.
9. **External APIs:** Google sign-in, dining, timetable and events are checked first. The shuttle is shown by its approximate position between stops instead of exact GPS.
10. **Milestones:** the first pass of the backend is done by 10-02. The mid-iteration check-in on 10-04 reviews it together with the wireframes and adjusts the tasks.
11. **Meetings:** each member posts a daily scrum in the team DM around midnight, with what they did today and will do tomorrow. The mid-iteration check-in is held at the end of the first week of each iteration, and the iteration review on its last day.

#### 🗣️ Discussion

- **Server roles:** the main server handles most APIs and connects to the main database (PostgreSQL with PostGIS). The socket server is the direct channel to the app over Socket.IO, and its main job is delivering locations. The match server does event matching with AI and has its own database. The worker server runs background data updates and may turn out to be unnecessary.
- **Backend guidelines:** the backend side will give the frontend some guidelines to build on.
- **Frontend:** work starts around 09-30 with provisional login, map and timetable screens. The wireframes matter most, and about a week until 10-04 goes into them. The event-to-party, friend meetup, dining and shuttle screens are built on the wireframes afterwards.
- **Admin:** the admin web covers tasks that are awkward to do directly in the database. In Iteration 1 it covers creating and editing events.
- **External APIs:** official access seems to go through larger institutions. The feeds are actually connected in the feed task on 10-01.
- **Wrap-up order:** backend tests, then the test plan and results, then the iteration review, then the meeting logs.
- **Naming:** the mid-iteration check-in is called that so that it is not confused with the course's midterm presentation.

#### ❓ Open questions

To settle by the mid-iteration check-in.

1. **Deployment timing:** the team agreed to start deployment in Iteration 3, but the schedule has no deployment task before Iteration 5.
2. **Map switch:** the prototype uses Naver Map. Either the whole map moves to Kakao, or the map stays on Naver and only walking routes come from Kakao's REST API. Someone also needs to register the Kakao app and get its key.
3. **Socket role:** send location data over the socket, or send only a change signal and let the app fetch the data over HTTP, as the prototype does.
4. **Worker server:** keep it or move its jobs to the main server. This should be decided before the feeds are connected.
5. **AI matching:** keep matching rule-based in Iteration 1 and add AI in Iteration 2, or not.
6. **Admin scope:** when user data management is added. Iteration 1 covers events only.
7. **Spec folders:** one `.scratch/` folder per iteration, or one per feature as in the current rules.
8. **Skills in the repository:** only the settings documents, or the skill files as well.
9. **Backend guidelines:** who writes them and in what format.

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|
| 윤유상 | Write the Iteration 1 spec in `.scratch/` (P3) | 09-29 |
| 윤유상, 김태현 | Finish the first pass of the backend: feeds, basic matching and location sync (P7, P8) | 10-02 |
| 안진영, 함재현 | Demo use cases, wireframes and UI transitions (P9) | 10-04 |
| 윤유상 | Run the mid-iteration check-in, settle the open questions and update the tasks (P10, P11) | 10-04 |
| Everyone | Post the daily scrum in the team DM around midnight | Daily |

Owners and deadlines of the other tasks are in the project schedule.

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
  - **P4** (about 16 tickets)
    - The skills are also kept and managed inside the project.
    - `.github` includes CI and a PR template. The frontend PRs that are currently open should also be updated to follow the template. Attaching screenshots under Test results makes it faster to see the progress.
    - The four servers, main, match, socket and worker, are set up.
  - **P5:** researched how to get the shuttle, dining and event data.
  - **P7:** implemented the feeds based on the P5 research.
    - **Haengsha:** event information is crawled and then extracted with AI. AI was going to be left out of Iteration 1, but it will be added. Token usage is close to zero, so a personal AI is connected for now.
    - **Shuttle:** for now, it is only possible to see which stop the shuttle is at.
      - Campus Management Division: there was a miscommunication. The email was rewritten for the on-campus circular shuttle and sent again.
      - 학사공 (배프팀): the team has been put in touch with the company. If needed, the team has to ask the staff member in charge again to move forward, and there will be a cost.
    - **Dining:** the job that collects the menus periodically is implemented.
  - **P8** (planned): basic Party features and location sync.
- **Frontend progress:** The wireframes for all screens are done. Apart from small fixes, no big changes are expected.
- **Why the P06 scope was reduced:** The original P06 task had pulled in later steps, such as the P9 wireframes and the detailed implementation from P13 onward, and turned into one large task.

#### ❓ Open questions

1. **iOS:** the other parts seem to have no problems, but whether only the map module needs to be set up separately is not confirmed.

</details>

<details>
<summary><b>🏁 Iteration review (2026-10-09)</b></summary>

**Agenda:**

**Attendees:**

#### 📌 Decisions

#### 🗣️ Discussion

#### 📋 Action items

| Owner | Action | Due |
|---|---|---|

</details>
