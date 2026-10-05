# Daily Standup Meeting Log

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

This page keeps a short log of the team's meetings. Each iteration has its own section with two parts:

- **Team meetings:** the three meetings scheduled in every iteration, which are the kickoff meeting, the mid-iteration check-in and the iteration review.
- **Daily standups:** short daily updates, listed in date order with the newest at the bottom.

## Format

- **Team meetings** record what was discussed, what was decided and the action items that follow, with an owner for each item.
- **Daily standups** have one entry per day, headed by its date. Each member posts to the team DM around midnight and writes:
  - **Today:** what they did today, with the task ID from the schedule.
  - **Tomorrow:** what they will do tomorrow.
  - **Issues & Needs:** anything the team should know, such as what blocks them, decisions they need from the team, help they need from others, and risks or suggestions to think about.

  Write "None" when there is nothing to report. Key points lists decisions and action items that came out of the day.
- Link related issues or pull requests where possible.

<details>
<summary><b>Daily standup template</b></summary>

```markdown
<details>
<summary><b>YYYY-MM-DD (Day)</b></summary>

**김태현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>
```

</details>

## Iteration 1: Planning and Prototyping (2026-09-28 – 2026-10-09, PM: 윤유상)

### 🚀 Kickoff meeting (2026-09-28)

**PM:** 윤유상

**Iteration 1 goal:** a runnable Android prototype in which a student joins a Party for a campus event and finds its members on the map.

#### 📌 Decisions

1. **Roadmap:** Iteration 1 finishes most of the core features. Iteration 2 connects the AI features and finishes implementing all features. From Iteration 3, the team focuses on testing, review, improving existing features and expansion, including starting deployment.
2. **Way of working:** spec, then tickets, then pull requests.
   1. The PM of each iteration writes the spec in `.scratch/` with `/grill-with-docs`, based on the final proposal, the schedule and team discussion.
   2. Each owner splits the spec into tickets with `/to-tickets` in their own session. One ticket becomes one pull request.
   3. The owner implements a ticket with `/implement`.
3. The skill settings are kept in the repository, so that everyone works with the same skills and rules.
4. **Servers:** the backend is split into main, socket, match and worker servers. Redis holds volatile data and reduces load. PostgreSQL holds persistent data.
5. **Clients:** the mobile app uses Expo (React Native) and the admin web uses Next.js.
6. **Map:** Kakao Map, because it provides walking routes.
7. **Admin:** the admin web handles basic management of user data and events.
8. **External APIs:** Google sign-in, dining, timetable and events are checked first. The shuttle is shown by its approximate position between stops instead of exact GPS.
9. **Milestones:** the first pass of the backend is done by 10-02. The mid-iteration check-in on 10-04 reviews it together with the wireframes and adjusts the tasks.
10. **Meetings:** each member posts a daily scrum in the team DM around midnight, with what they did today and will do tomorrow. The mid-iteration check-in is held at the end of the first week of each iteration, and the iteration review on its last day.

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

| Owner | Action | Due | Task |
|---|---|---|---|
| 윤유상 | Write the Iteration 1 spec in `.scratch/` | 09-29 | P3 |
| 윤유상, 김태현 | Finish the first pass of the backend: feeds, basic matching and location sync | 10-02 | P7, P8 |
| 안진영, 함재현 | Demo use cases, wireframes and UI transitions | 10-04 | P9 |
| 윤유상 | Run the mid-iteration check-in, settle the open questions and update the tasks | 10-04 | P10, P11 |
| Everyone | Post the daily scrum in the team DM around midnight | Daily | - |

Owners and deadlines of the other tasks are in the project schedule.

---

### 🔍 Mid-iteration check-in (planned 2026-10-04)

---

### 🏁 Iteration review (planned 2026-10-09)

---

### 🗓️ Daily standups

<details>
<summary><b>2026-09-28 (Mon)</b></summary>

**김태현**
- ✅ Today:
  - Attended the Iteration 1 kickoff meeting (P1).
  - Read the official NestJS documentation to learn the overall backend workflow and its main building blocks.
  - Implemented some of the P4 tickets and reviewed code.
  - Wrote the Iteration 1 kickoff meeting log.
- 🔧 Tomorrow: Implement the remaining P4 tickets and finish the reviews.
- 💬 Issues & Needs: Git was unfamiliar at first and slowed things down early on, but it is fine now.

**안진영**
- ✅ Today:
  - Attended the Iteration 1 kickoff meeting (P1).
  - Set up the design system (logo, colors, button corner radius and other design elements) and sketched the main screen and some features in the wireframe (P9).
- 🔧 Tomorrow: Review the wireframe so far, organize the app's features, and list the prompts needed to continue the wireframe (P9).
- 💬 Issues & Needs:
  - The map in the wireframe is a screenshot from Kakao Map for now, because the map environment is not set up yet.
  - Some planned features need a feasibility check with the backend, and the team needs to judge whether the scope is right.

**윤유상**
- ✅ Today:
  - Led the Iteration 1 kickoff meeting as PM (P1).
  - Implemented some of the P4 tickets and reviewed code.
  - Wrote the first versions of Requirements and Specifications (P2) and Design Documentation (P3).
  - Worked out and wrote a detailed spec for each task through grilling sessions, based on the schedule and the proposal.
- 🔧 Tomorrow: Implement the remaining P4 tickets and finish the reviews.
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
  - Attended the Iteration 1 kickoff meeting (P1).
  - Set up the design system (logo, colors, button corner radius and other design elements) and sketched the main screen and some features in the wireframe (P9).
- 🔧 Tomorrow: Review the wireframe so far, organize the app's features, and list the prompts needed to continue the wireframe (P9).
- 💬 Issues & Needs:
  - The map in the wireframe is a screenshot from Kakao Map for now, because the map environment is not set up yet.
  - Some planned features need a feasibility check with the backend, and the team needs to judge whether the scope is right.

**Key points**
- The Iteration 1 kickoff meeting was held. Its decisions, open questions and action items are in [Kickoff meeting](#-kickoff-meeting-2026-09-28).
- First drafts of [Requirements and Specifications](01.-Requirements-and-Specifications) and [Design Documentation](02.-Design-Documentation) are on the wiki.
- The wireframe uses a Kakao Map screenshot until the map environment is ready. This ties into the open question on how to switch the map.
- The frontend (안진영, 함재현) will check with the backend (윤유상, 김태현) whether the planned features are feasible and whether the scope is right.

</details>

<details>
<summary><b>2026-09-29 (Tue)</b></summary>

**김태현**
- ✅ Today: Implemented and reviewed most of the remaining P4 tickets.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
  - Revised the wireframe, editing, removing and adding parts of it (P9).
  - Thought through features beyond the proposal that would be good to have, including ideas 안진영 and 함재현 had discussed earlier, and worked out their interfaces and how to implement them.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today: Implemented and reviewed most of the remaining P4 tickets.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
  - Revised the wireframe, editing, removing and adding parts of it (P9).
  - Thought through features beyond the proposal that would be good to have, including ideas 안진영 and 함재현 had discussed earlier, and worked out their interfaces and how to implement them.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

<details>
<summary><b>2026-09-30 (Wed)</b></summary>

**김태현**
- ✅ Today:
  - Got a Kakao SDK key.
  - Sent an email about the shuttle data.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

<details>
<summary><b>2026-10-01 (Thu)</b></summary>

**김태현**
- ✅ Today: Refined the spec before starting P7, then started implementing it.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
  - Added to the wireframe (P9): tabs for public parties and personal meetups; creating, editing and deleting parties and party recruitment posts; a loading screen; and more.
  - Updated the wireframe so that almost every button leads to its function or screen.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
  - Refined the spec before starting P7, then started implementing it.
  - Implemented P7 ticket 1 and finished reviewing it.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
  - Added to the wireframe (P9): tabs for public parties and personal meetups; creating, editing and deleting parties and party recruitment posts; a loading screen; and more.
  - Updated the wireframe so that almost every button leads to its function or screen.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

<details>
<summary><b>2026-10-02 (Fri)</b></summary>

**김태현**
- ✅ Today:
  - Implemented P7 tickets 2 to 5 using AI.
  - Researched the shuttle data and sent an email about it.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
  - Worked on setting a party as public or private and adding friends to it in the wireframe (P9).
  - Created the event AI matching tab in the wireframe (P9).
  - Organized the terms the frontend and backend use for feature elements.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
  - Reviewed and revised the implemented P7 tickets 2 to 5.
  - Finished tickets 3 and 5 and merged them.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
  - Worked on setting a party as public or private and adding friends to it in the wireframe (P9).
  - Created the event AI matching tab in the wireframe (P9).
  - Organized the terms the frontend and backend use for feature elements.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

<details>
<summary><b>2026-10-03 (Sat)</b></summary>

**김태현**
- ✅ Today: Wrapped up the P7 implementation, which should be done soon.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

<details>
<summary><b>2026-10-04 (Sun)</b></summary>

**김태현**
- ✅ Today:
  - Attended the mid-iteration check-in (P10) and wrote up the meeting notes.
  - Finished implementing P7.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

<details open>
<summary><b>2026-10-05 (Mon)</b></summary>

**김태현**
- ✅ Today: Reviewed the implemented P8 tickets and left comments.
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**안진영**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**윤유상**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**함재현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues & Needs:

**Key points**
-

</details>

## Iteration 2: Implementation and Testing (2026-10-10 – 2026-10-23, PM: 안진영)

### 🚀 Kickoff meeting (planned 2026-10-10)

---

### 🔍 Mid-iteration check-in (planned 2026-10-18)

---

### 🏁 Iteration review (planned 2026-10-23)

---

### 🗓️ Daily standups

## Iteration 3: Advanced Testing and Evaluation (2026-10-24 – 2026-11-06, PM: 김태현)

### 🚀 Kickoff meeting (planned 2026-10-24)

---

### 🔍 Mid-iteration check-in (planned 2026-11-01)

---

### 🏁 Iteration review (planned 2026-11-06)

---

### 🗓️ Daily standups

## Iteration 4: Hardening and UAT (2026-11-07 – 2026-11-20, PM: 함재현)

### 🚀 Kickoff meeting (planned 2026-11-07)

---

### 🔍 Mid-iteration check-in (planned 2026-11-15)

---

### 🏁 Iteration review (planned 2026-11-20)

---

### 🗓️ Daily standups

## Iteration 5: Release and Beta Testing (2026-11-21 – 2026-12-04, PM: 김태현)

### 🚀 Kickoff meeting (planned 2026-11-21)

---

### 🔍 Mid-iteration check-in (planned 2026-11-29)

---

### 🏁 Iteration review (planned 2026-12-04)

---

### 🗓️ Daily standups
