This page logs the team's daily standups, with one section per iteration and the newest day at the bottom. Kickoff meetings, mid-iteration check-ins, iteration reviews and other team meetings are in the [Team Meeting Log](Team-Meeting-Log).

## Format

Each member posts to the team DM around midnight. Each day has one entry, headed by its date, in which every member writes:

- **Today:** what they did today, with the task ID from the schedule.
- **Tomorrow:** what they will do tomorrow.
- **Issues:** what blocks them, and decisions or help they need from the team.

Every entry keeps all three lines. A line with nothing to report says None.

The PM of the iteration has (PM) next to their name. Link related issues or pull requests where possible. Click a date to open that day's log.

<details>
<summary><b>Daily standup template</b></summary>

```markdown
<details>
<summary><b>YYYY-MM-DD (Day)</b></summary>

**김태현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues:

**안진영**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues:

**윤유상**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues:

**함재현**
- ✅ Today:
- 🔧 Tomorrow:
- 💬 Issues:

</details>
```

</details>

## Iteration 1: Planning and Prototyping (2026-09-28 – 2026-10-09, PM: 윤유상)

<details>
<summary><b>2026-09-28 (Mon)</b></summary>

**김태현**
- ✅ Today:
  - Attended the Iteration 1 kickoff meeting (P1).
  - Read the official NestJS documentation to learn the overall backend workflow and its main building blocks.
  - Implemented some of the P4 tickets and reviewed code.
  - Wrote the Iteration 1 kickoff meeting log.
- 🔧 Tomorrow: Implement the remaining P4 tickets and finish the reviews.
- 💬 Issues: Git was unfamiliar at first and slowed things down early on, but it is fine now.

**안진영**
- ✅ Today:
  - Attended the Iteration 1 kickoff meeting (P1).
  - Set up the design system (logo, colors, button corner radius and other design elements) and sketched the main screen and some features in the wireframe (P9).
- 🔧 Tomorrow: Review the wireframe so far, organize the app's features, and list the prompts needed to continue the wireframe (P9).
- 💬 Issues:
  - The map in the wireframe is a screenshot from Kakao Map for now, because the map environment is not set up yet.
  - Some planned features need a feasibility check with the backend, and the team needs to judge whether the scope is right.

**윤유상 (PM)**
- ✅ Today:
  - Led the Iteration 1 kickoff meeting as PM (P1).
  - Implemented some of the P4 tickets and reviewed code.
  - Wrote the first versions of Requirements and Specifications (P2) and Design Documentation (P3).
  - Worked out and wrote a detailed spec for each task through grilling sessions, based on the schedule and the proposal.
- 🔧 Tomorrow: Implement the remaining P4 tickets and finish the reviews.
- 💬 Issues: The grilling sessions led to about 100 questions and took very long.

**함재현**
- ✅ Today:
  - Attended the Iteration 1 kickoff meeting (P1).
  - Set up the design system (logo, colors, button corner radius and other design elements) and sketched the main screen and some features in the wireframe (P9).
- 🔧 Tomorrow: Review the wireframe so far, organize the app's features, and list the prompts needed to continue the wireframe (P9).
- 💬 Issues:
  - The map in the wireframe is a screenshot from Kakao Map for now, because the map environment is not set up yet.
  - Some planned features need a feasibility check with the backend, and the team needs to judge whether the scope is right.

</details>

<details>
<summary><b>2026-09-29 (Tue)</b></summary>

**김태현**
- ✅ Today: Implemented and reviewed most of the remaining P4 tickets.
- 🔧 Tomorrow: Get a Kakao SDK key and ask about the shuttle data.
- 💬 Issues: None

**안진영**
- ✅ Today:
  - Revised the wireframe, editing, removing and adding parts of it (P9).
  - Thought through features beyond the proposal that would be good to have, including ideas 안진영 and 함재현 had discussed earlier, and worked out their interfaces and how to implement them.
- 🔧 Tomorrow: Continue the wireframe (P9).
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today: Implemented and reviewed most of the remaining P4 tickets.
- 🔧 Tomorrow: Finish P4 with the profile, onboarding and lobby ticket, and merge P4 into 1.0/Main.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Revised the wireframe, editing, removing and adding parts of it (P9).
  - Thought through features beyond the proposal that would be good to have, including ideas 안진영 and 함재현 had discussed earlier, and worked out their interfaces and how to implement them.
- 🔧 Tomorrow: Discuss with 안진영 what to fix and how to improve usability.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-09-30 (Wed)</b></summary>

**김태현**
- ✅ Today:
  - Got a Kakao SDK key.
  - Sent an email about the shuttle data.
- 🔧 Tomorrow: Refine the P7 spec against the real sources, then start implementing it.
- 💬 Issues: None

**안진영**
- ✅ Today: Revised the wireframe (P9).
- 🔧 Tomorrow: Add the Party screens and the loading screen to the wireframe (P9).
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today:
  - Finished P4: the profile, onboarding and the lobby ([#18](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/18)), and two fixes for tests that failed now and then ([#16](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/16), [#19](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/19)).
  - Reviewed and merged the sign-out and session ticket ([#9](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/9)), then merged P4 into 1.0/Main ([#21](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/21)).
  - Added CI that runs every project's checks on each push ([#22](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/22)) and closed the data stores to the network ([#23](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/23)).
  - Put the team's agent skills in the repository.
- 🔧 Tomorrow: Review the P5 research and the P7 spec and tickets.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Refined the wireframe's main map, bottom navigation and login screen (P09).
  - Added the Today's Footprints replay animation to the wireframe (P09).
- 🔧 Tomorrow: Work out how to bring the wireframe into the project: share it as an artifact link, or add it to the repository as code.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-01 (Thu)</b></summary>

**김태현**
- ✅ Today: Refined the spec before starting P7, then started implementing it.
- 🔧 Tomorrow: Implement P7 tickets 2 to 5 with the agent and follow up on the shuttle data.
- 💬 Issues: None

**안진영**
- ✅ Today:
  - Added to the wireframe (P9): tabs for public parties and personal meetups; creating, editing and deleting parties and party recruitment posts; a loading screen; and more.
  - Updated the wireframe so that almost every button leads to its function or screen.
- 🔧 Tomorrow: Continue the wireframe (P9).
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today:
  - Refined the spec before starting P7, then started implementing it.
  - Implemented P7 ticket 1 and finished reviewing it.
- 🔧 Tomorrow: Review P7 tickets 2 to 5.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Added to the wireframe (P9): tabs for public parties and personal meetups; creating, editing and deleting parties and party recruitment posts; a loading screen; and more.
  - Updated the wireframe so that almost every button leads to its function or screen.
- 🔧 Tomorrow: Decide whether to remove the buttons that aren’t clickable in the app wireframe, connect them to actual functionality, or revise them.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-02 (Fri)</b></summary>

**김태현**
- ✅ Today:
  - Implemented P7 tickets 2 to 5 using AI.
  - Researched the shuttle data and sent an email about it.
- 🔧 Tomorrow: Wrap up the P7 implementation.
- 💬 Issues: None

**안진영**
- ✅ Today:
  - Worked on setting a party as public or private and adding friends to it in the wireframe (P9).
  - Created the event AI matching tab in the wireframe (P9).
  - Organized the terms the frontend and backend use for feature elements.
- 🔧 Tomorrow: Start planning the frontend (P6).
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today:
  - Reviewed and revised the implemented P7 tickets 2 to 5.
  - Finished tickets 3 and 5 and merged them.
- 🔧 Tomorrow: Finish P07-06, which takes building outlines from the national map, and review the shuttle ticket.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Worked on setting a party as public or private and adding friends to it in the wireframe (P9).
  - Created the event AI matching tab in the wireframe (P9).
  - Organized the terms the frontend and backend use for feature elements.
- 🔧 Tomorrow: Work out the scope of P06 and what work the finished wireframe calls for.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-03 (Sat)</b></summary>

**김태현**
- ✅ Today: Wrapped up the P7 implementation, which should be done soon.
- 🔧 Tomorrow: Attend the mid-iteration check-in (P10) and finish P7.
- 💬 Issues: None

**안진영**
- ✅ Today: Read the repository and the wireframes, and wrote the first spec and tickets for P6 ([#33](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/33)).
- 🔧 Tomorrow: Settle the scope of P6.
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today:
  - Merged P07-06: the list's entries are now Places, with outlines from the national map ([#32](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/32)).
  - Reviewed the shuttle ticket, P07-04 ([#31](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/31)).
- 🔧 Tomorrow: Hold the mid-iteration check-in, and split the P8 spec into tickets.
- 💬 Issues: Building outlines from OpenStreetMap did not line up well with Kakao Map, so P07-06 switched to the national map. Finding and adopting it took longer than planned.

**함재현**
- ✅ Today: Thought through the scope of P06 and, based on the finished wireframe, what work it should include.
- 🔧 Tomorrow: Review the P06 spec and tickets.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-04 (Sun)</b></summary>

**김태현**
- ✅ Today:
  - Attended the mid-iteration check-in (P10) and wrote up the meeting notes.
  - Finished implementing P7.
- 🔧 Tomorrow: Review the implemented P8 tickets and post the mid-iteration check-in notes on the GitHub Wiki.
- 💬 Issues: None

**안진영**
- ✅ Today: After the mid-iteration check-in (P10), reduced P6 to the login and map screens with mock data first, and rewrote its spec into 12 tickets ([#49](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/49)).
- 🔧 Tomorrow: Start implementing P6.
- 💬 Issues: The first plan for P6 was too large, so the first attempt (#33, #34) was closed and implementation started a day late.

**윤유상 (PM)**
- ✅ Today:
  - Held the mid-iteration check-in.
  - Reviewed and merged the events ticket, P07-02 ([#30](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/30)).
  - Split the P8 spec into tickets ([#35](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/35)) and opened pull requests for P08-01 to P08-12 ([#36](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/36)–[#48](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/48)).
- 🔧 Tomorrow: Review and merge the P8 pull requests.
- 💬 Issues: None

**함재현**
- ✅ Today: Reviewed the changes and risks in the P06 spec PR ([#49](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/49)).
- 🔧 Tomorrow: Re-review the updated [#49](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/49) and review the P06 ticket PRs that follow.
- 💬 Issues:
  - The P06 rewrite leaves no clear owner for the timetable and Private Event server APIs.
  - The P07 and P08 specs need to be aligned with it.

</details>

<details>
<summary><b>2026-10-05 (Mon)</b></summary>

**김태현**
- ✅ Today:
  - Reviewed the implemented P8 tickets and left comments.
  - Added the mid-iteration check-in notes to the Team Meeting Log.
- 🔧 Tomorrow: Prepare the iOS and Android builds and the demo.
- 💬 Issues: None

**안진영**
- ✅ Today: Implemented P6 tickets 1 to 6 on mock data: the wireframes' design system ported to the app, the mock API client, and the loading, login, onboarding and map-component screens (#50–#55).
- 🔧 Tomorrow: Continue the P6 screens.
- 💬 Issues: Google sign-in could not be checked on a device yet: it needs an Android build and a registered client.

**윤유상 (PM)**
- ✅ Today:
  - Merged the P8 tickets: Friends, Quests, Parties, Meetups, Matching, timetables and Class Quests ([#37](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/37)–[#48](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/48), [#58](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/58), [#60](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/60)).
  - Revised the P8 spec so that people gather around a Quest and a Party is for being together now ([#57](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/57), [#63](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/63)).
- 🔧 Tomorrow: Connect the app to the servers and start the remaining tasks, P12 to P20.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built P06-07 (Android Kakao map module), opened [#56](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/56) and merged it.
  - Set up the Android emulator to run the app.
  - Reviewed [#49](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/49) again, plus [#50](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/50)–[#52](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/52) and the P06-04–06 PRs, and merged [#50](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/50) and [#51](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/51).
- 🔧 Tomorrow:
  - Build P06-11 (iOS Kakao map module).
  - Build P06-12 (server connection and Google sign-in).
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-06 (Tue)</b></summary>

**김태현**
- ✅ Today: After the frontend–backend integration PRs went up (#65–#72), started preparing the iOS build for the demo: got an extra native app key, prepared the `.env` files and looked up how to configure them.
- 🔧 Tomorrow: Set up the demo environment (servers and builds) for the TA meeting and run the flows end to end.
- 💬 Issues: None

**안진영**
- ✅ Today: Finished the main screen of P6: markers, cards and the route ([#61](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/61)) and the lists and controls around the map ([#62](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/62)), and reviewed the Android map module ([#56](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/56)).
- 🔧 Tomorrow: Present at the TA meeting and make the Android demo build.
- 💬 Issues: CI on 1.0/Main failed after #56 and #59 were both merged; the fix went in with #61.

**윤유상 (PM)**
- ✅ Today:
  - Decided to implement the rest of the integration tasks in one shot from the finished wireframes.
  - Built them in one orchestrated agent run and opened pull requests: the admin site (P12), the Party and event flow (P13), Friends and Meetups (P14), the dining and shuttle layers (P15), flow tests (P16), background sharing (P17), the setup guide (P18), wireframe adaptation (P19) and the demo data (P20-01) ([#65](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/65)–[#72](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/72)).
  - Tested the app on an Android device and fixed the map and pin problems found ([#73](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/73)).
- 🔧 Tomorrow: Draft the slides for the TA meeting and continue testing the open pull requests.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built P06-11 and tested it on the iOS simulator and my own iPhone.
  - Fixed four items from the [#64](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/64) review (Kakao logo visibility, scene plugin, Podfile check error, queuing requests before the app is ready) and pushed them.
  - Built P06-12 (server connection and Google sign-in) and pushed it so a teammate could take it over.
- 🔧 Tomorrow:
  - Review open PRs ([#70](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/70), [#71](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/71)).
  - Test the development branch on real devices.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-07 (Wed)</b></summary>

**김태현**
- ✅ Today: Set up the demo environment (servers and builds) for the TA meeting and ran the real flow tests.
- 🔧 Tomorrow: Review the TA meeting feedback, propose ideas, and finish the draft of the AI Collaboration Report.
- 💬 Issues: None

**안진영**
- ✅ Today: Presented at the TA meeting and made the Android demo build.
- 🔧 Tomorrow: Prepare the wireframe materials for submission.
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today: Drafted the slides for the TA meeting.
- 🔧 Tomorrow: Merge the open pull requests and study how to answer the TA's feedback.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Reviewed [#70](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/70) and [#71](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/71).
  - Built the development branch on a real Android phone and an iPhone and tested it.
- 🔧 Tomorrow: Pull the latest 1.0/main and turn the usability problems found during testing into a spec.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-08 (Thu)</b></summary>

**김태현**
- ✅ Today:
  - Reviewed the TA meeting feedback and proposed ideas (friend status prediction).
  - Finished the draft of the AI Collaboration Report for Iteration 1.
- 🔧 Tomorrow:
  - Review the Requirements and Specifications and the Design Documentation.
  - Sharpen the ideas for the direction of Iteration 2.
  - Attend the Iteration 1 review meeting and write up the meeting notes.
- 💬 Issues: None

**안진영**
- ✅ Today: Prepared the wireframe materials for submission.
- 🔧 Tomorrow: Wrap up Iteration 1.
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today:
  - Merged the remaining pull requests into 1.0/Main ([#65](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/65)–[#73](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/73)).
  - Researched directions for the project after the TA feedback.
- 🔧 Tomorrow: Prepare the `iteration-1-demo` branch with its README and demo video, finish the documents, submit, and hold the iteration review.
- 💬 Issues: The project needs an AI feature that clearly shows technical depth, but it is hard to come up with one.

**함재현**
- ✅ Today:
  - Ran a grilling session on the usability fixes, which produced the P27 spec and 9 tickets.
  - Started building them on 1.0/P27-usage-fixes and finished P27-01 and P27-08.
- 🔧 Tomorrow:
  - Finish the remaining P27 tickets and open the PR.
  - Build iteration-1 demo and test app usabilities.
- 💬 Issues: Running tests in parallel across agents overloaded the Mac and forced a hard restart. I turned off iCloud sync, which was the cause, and capped how many tests run at once.

</details>

<details>
<summary><b>2026-10-09 (Fri)</b></summary>

**김태현**
- ✅ Today:
  - Reviewed the documents to be submitted.
  - Attended the Iteration 1 review meeting, wrote up the meeting notes and updated the wiki.
- 🔧 Tomorrow:
  - Attend the Iteration 2 kickoff meeting.
  - Write and refine the spec.
- 💬 Issues:
  - A rule for leaving comments in the code needs to be added from now on.
  - Prompts need to be recorded on the wiki as we go.

**안진영**
- ✅ Today: Wrapped up Iteration 1.
- 🔧 Tomorrow: Plan Iteration 2.
- 💬 Issues: None

**윤유상 (PM)**
- ✅ Today:
  - Drafted the Requirements and Specifications and the Design Documentation, the documents the PM submits.
  - Reviewed the AI Collaboration Report.
  - Held the Iteration 1 review meeting.
  - Made the final Iteration 1 submission.
- 🔧 Tomorrow:
  - Attend the Iteration 2 kickoff meeting.
  - Think through the AI feature and the direction of the app so that both can be settled, and ask the TA about them.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built P27-02–07 and P27-09, applied the fixes from code review, and opened PR [#74](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/74).
  - Reviewed the risks in [#74](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/74) and wrote a summary of its test, backend and API changes.
  - Built a demo with the fixes and used it on real phones.
  - Recorded a live demo video.
  - Updated the README for the Iteration 1 demo.
- 🔧 Tomorrow:
  - Discuss the direction and scope of the Iteration 2 implementation with the team to start Iteration 2.
  - Think about where to take novelty and technical depth.
- 💬 Issues: None

</details>

## Iteration 2: AI Features and Integration (2026-10-10 – 2026-10-23, PM: 안진영)

<details>
<summary><b>2026-10-10 (Sat)</b></summary>

**김태현**
- ✅ Today:
  - Attended the Iteration 2 kickoff meeting (P1).
  - Received the access details for the CPU and GPU servers.
- 🔧 Tomorrow: None
- 💬 Issues: It is still unclear how we will build enough technical depth into the project.

**안진영 (PM)**
- ✅ Today: Attended the Iteration 2 kickoff meeting (P1).
- 🔧 Tomorrow: Write the specs for the Iteration 2 tasks (P2).
- 💬 Issues: None

**윤유상**
- ✅ Today:
  - Attended the Iteration 2 kickoff meeting (P1).
  - Researched the app's direction and AI features after the TA feedback.
- 🔧 Tomorrow: None
- 💬 Issues: Hard to find an AI feature that clearly shows technical depth.

**함재현**
- ✅ Today:
  - Brainstormed AI feature ideas for Iteration 2 beyond recommendation and matching, aiming for novelty, technical depth and a clear evaluation metric.
  - Put the most promising ideas (an AI chat Assistant among them) into a direction note.
- 🔧 Tomorrow: Narrow the ideas down into one theme for Iteration 2.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-11 (Sun)</b></summary>

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Wrote the specs for the Iteration 2 tasks (P2).
- 🔧 Tomorrow: Update the wireframes for the new features.
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: Research a fast input for the AI chat.
- 💬 Issues: None

**함재현**
- ✅ Today: Organized and refined the materials on technical depth and novelty for the meeting on the project's direction.
- 🔧 Tomorrow: Discuss the direction of Iteration 2 at the meeting.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-12 (Mon)</b></summary>

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Updated the wireframes for the new Iteration 2 features.
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Researched a fast input for the AI chat and surveyed AI-heavy mobile apps for ideas.
- 🔧 Tomorrow: None
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Extended "make a Quest in one sentence" so the AI can also edit, find and join Parties through the backend. Listed what the AI can and cannot do and what the server must handle.
  - Checked whether voice input is feasible (STT → LLM → our own tools). Proposed a harness for it, with accuracy and prompt-injection safety as the metrics.
  - Combined the ideas into one theme, "a campus Assistant that makes plans", with its test plan and metrics, and wrote it up as a summary for the meeting.
- 🔧 Tomorrow: Turn the Assistant theme into a P07 spec.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-13 (Tue)</b></summary>

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**함재현**
- ✅ Today: Reviewed the wireframe frames 안진영 updated for the Assistant chat.
- 🔧 Tomorrow: None
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-14 (Wed)</b></summary>

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: None
- 🔧 Tomorrow: Research the AI agent system and the OCR pipeline.
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**함재현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-15 (Thu)</b></summary>

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Researched the AI agent system and checked a pipeline for timetable OCR.
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**함재현**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-16 (Fri)</b></summary>

**김태현**
- ✅ Today: Checked the specs and status of the CPU server.
- 🔧 Tomorrow: Write the Dev Server deployment spec and build the deployment (P04-05).
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: None
- 🔧 Tomorrow: Write the P6 and P13 specs and start their tickets.
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: Review the team's pull requests.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Listed what the Assistant should handle first (menus, shuttle, Global Events, Quests, making Parties) to start the P07 spec.
  - Looked into how an LLM calls tools and whether the chat needs an agent framework such as LangChain or LangGraph.
- 🔧 Tomorrow: Write the P07 spec and tickets through a grilling session.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-17 (Sat)</b></summary>

**김태현**
- ✅ Today:
  - Wrote the Dev Server deployment spec ([#78](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/78)) and built the deployment ([#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82)) (P04-05).
  - Fixed the Sub Quest tests that failed once their day had passed ([#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79)).
- 🔧 Tomorrow: Apply the review round of [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82) (P04-05).
- 💬 Issues: Even port 80 of the server cannot be reached from off campus.

**안진영 (PM)**
- ✅ Today: Wrote the P6 spec and tickets ([#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)) and finished P06-01, 02, 07; wrote the P13 spec and tickets ([#88](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/88)) and finished P13-03.
- 🔧 Tomorrow: Finish the remaining P6 and P13 tickets.
- 💬 Issues: None

**윤유상**
- ✅ Today:
  - Reviewed, fixed, and merged [#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79).
  - Found a race around `matching-changed` in a flow test and put a fix on a branch.
  - Supported 김태현's deployment to the school server by reviewing [#78](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/78) and [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82) (P04-05).
- 🔧 Tomorrow: Finish reviewing #78 and #82 (P04-05).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Ran a grilling session for the AI activity chat (P07): scope, tool design, OpenRouter budget and the case for not using LangChain or LangGraph. Wrote the spec and split it into 8 tickets ([#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)).
  - Reviewed the P06 spec PR ([#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)) twice, and applied the review feedback to the P07 tickets.
  - Compared OpenRouter models, chose Haiku and added the API key setting to the server's `.env`.
  - Started implementing P07-01.
- 🔧 Tomorrow: Finish P07-01 and implement the rest of the P07 tickets.
- 💬 Issues: Tests and agents running in parallel can overload the Mac, so each run is capped at 3 at a time.

</details>

<details>
<summary><b>2026-10-18 (Sun)</b></summary>

**김태현**
- ✅ Today: Applied the review round of [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82) (P04-05).
- 🔧 Tomorrow:
  - Go to campus, connect to the server and check that the deployment works.
  - Publish the deployed version as a GitHub release.
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Finished P06-03~06, P06-08 and P13-01, 02, 04; P6 and P13 are done.
- 🔧 Tomorrow: Build the Android APK and prepare the midterm presentation (P15).
- 💬 Issues: None

**윤유상**
- ✅ Today:
  - Attended the mid-iteration check-in (P14).
  - Supported 김태현's deployment to the school server: approved [#78](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/78) and reviewed [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82) (P04-05).
- 🔧 Tomorrow: Review the midterm slides (P15).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Implemented and merged P07-01 to 08: the chat sheet with menus and small talk ([#84](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/84), [#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87)), keeping the conversation and failing safely ([#90](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/90)), the shuttle ([#97](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/97)), finding Global Events ([#101](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/101)) and recruiting Quests ([#102](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/102)), proposing and making Parties ([#103](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/103), [#104](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/104)), and opening the filled party form from 수정 ([#105](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/105)).
  - Reviewed 안진영's P06 and P13 PRs ([#83](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/83), [#85](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/85), [#88](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/88), [#89](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/89)). Then reviewed, approved and merged the rest ([#91](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/91)–[#100](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/100)).
  - Drew a diagram of how the AI chat handles a user's input.
  - Built 2.0/Main with P06, P07 and P13 on an iPhone with a local server and started using it.
- 🔧 Tomorrow: Fix the chat problems found on the phone and summarize the features Iteration 2 added.
- 💬 Issues: P07-01 was merged into the wrong base by mistake, so it was reverted ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/86)) and opened again as [#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87).

</details>

<details>
<summary><b>2026-10-19 (Mon)</b></summary>

**김태현**
- ✅ Today:
  - Went to campus, connected to the server and checked that the deployment works.
  - Published the deployed version as a GitHub release ([dev-2026-10-19](https://github.com/snuhcs-course/swpp-2026-project-team-09/releases/tag/dev-2026-10-19)).
- 🔧 Tomorrow: None
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Built the Android APK, drafted the midterm presentation (P15), and recorded the agent hours and tokens of P6 and P13.
- 🔧 Tomorrow: Revise the midterm presentation.
- 💬 Issues: The APK cannot reach the Dev server from off campus.

**윤유상**
- ✅ Today:
  - Reviewed the midterm slides (P15).
  - Looked into a vector database for the AI chat.
- 🔧 Tomorrow: Assess the current tests (P09–P11).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Wrote P07-09 from bugs found on the phone: the chat input shook, hid behind the keyboard and the keyboard could not be dismissed. Fixed them, rebuilt the app and opened [#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106).
  - Went through how the chat turns a prompt into tool calls, and compared it with the agent structures in related papers to find what to improve.
  - Reviewed and redrew the diagrams of the party-making chat flow and of the whole app's features in mid-term presentation document.
- 🔧 Tomorrow: Improve the chat's tool-calling flow based on the paper comparison, and work out how to measure its accuracy.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-20 (Tue)</b></summary>

**김태현**
- ✅ Today: Reviewed the midterm presentation materials.
- 🔧 Tomorrow: Review and prepare the materials for the TA session.
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Revised the midterm presentation (P15) and added the Iteration 2 section to this log.
- 🔧 Tomorrow: Give the midterm presentation (P16).
- 💬 Issues: None

**윤유상**
- ✅ Today: Assessed the tests against the testing lectures and guidelines, and chose Maestro for end-to-end tests on an emulator (P09–P11).
- 🔧 Tomorrow: Merge #82 (P04-05).
- 💬 Issues: None

**함재현**
- ✅ Today: Worked out how to improve the P07 chat's structure: carry a short summary of each turn's tool calls into the next turn, log the tools it calls, ask back when a request is ambiguous, and measure its accuracy with an evaluation harness.
- 🔧 Tomorrow: Turn the improvements and the evaluation harness into a spec and tickets.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-21 (Wed)</b></summary>

**김태현**
- ✅ Today:
  - Wrote up the results of the TA meeting.
  - Approved [#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109), the spec for running Production on EKS (A01).
- 🔧 Tomorrow: Write the specs and tickets for the tests (P09–P11) and start implementing them.
- 💬 Issues:
  - The direction for Iteration 3 needs to be set based on the TA meeting results.
  - The migration of the servers to AWS needs to be researched.

**안진영 (PM)**
- ✅ Today: Wrote the P19 AI metric spec and its three tickets ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)) and applied 함재현's two reviews.
- 🔧 Tomorrow: Build P19's runner, scorer and dataset.
- 💬 Issues: None

**윤유상**
- ✅ Today:
  - Approved and merged 김태현's deployment to the school server, [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82) (P04-05).
  - Decided to keep building the Dev Server's images on the server instead of pulling them from GHCR.
  - Designed Production on AWS EKS and wrote its spec and tickets ([#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109)) (A01).
  - Looked into booking library rooms through the AI chat.
- 🔧 Tomorrow: Build Production on AWS (A01).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Reviewed the AI metric spec PR ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)) and decided how its benchmark cases score ambiguous requests: answer one option, then ask about the other.
- 🔧 Tomorrow: Re-review #107 and review the P19 benchmark PRs.
- 💬 Issues: None


</details>

<details>
<summary><b>2026-10-22 (Thu)</b></summary>

**김태현**
- ✅ Today:
  - Approved [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112) (Production on EKS) and [#114](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/114) (splitting the mobile tests in CI).
  - Opened [#123](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/123) with the specs and tickets for the tests (P09–P11).
  - Opened [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124), which implements them.
  - Built an APK that connects to the AWS servers and released it.
- 🔧 Tomorrow: Apply the review of [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124).
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Merged P19's runner, scorer and 62 cases ([#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)), fixed the timetable OCR and the timetable grid ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113), [#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)), and drafted the Testing Documentation (P21).
- 🔧 Tomorrow: Update the requirements and design documents (P22) and the AI Collaboration Report (P23).
- 💬 Issues: None

**윤유상**
- ✅ Today:
  - Built Production on AWS EKS and released the first version ([#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109), [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)) (A01).
  - Cut CI from about 12 to about 4 minutes by splitting the mobile tests ([#114](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/114)) (P3).
  - Reviewed [#123](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/123) (P09–P11).
- 🔧 Tomorrow: Finish reviewing #123 and #124 (P09–P11).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Re-reviewed and merged the AI metric spec ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)), then reviewed and merged the benchmark PRs ([#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)) and the timetable fixes ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113), [#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)).
  - Set the scope of the usability fixes (P20): checked each problem found while using the app against the code, then wrote a plan and split it into 6 tickets ([#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)).
  - Implemented P20-01 to 05 and opened their PRs ([#118](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/118)–[#122](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/122)).
  - Started P20-06.
- 🔧 Tomorrow: Finish P20-06 and check every P20 ticket on a phone.
- 💬 Issues: Since the server moved to AWS, front-end changes can only be tried before merging with a new app build against a local server.


</details>

<details>
<summary><b>2026-10-23 (Fri)</b></summary>

**김태현**
- ✅ Today: Applied the review of [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124) and resolved its conflicts with [#123](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/123).
- 🔧 Tomorrow: Attend the Iteration 3 kickoff meeting.
- 💬 Issues: None

**안진영 (PM)**
- ✅ Today: Published Requirements and Specifications 2.0 and Design Documentation 2.0 (P22), drafted the AI Collaboration Report and Prompt Log (P23), opened the removal of AI matching ([#126](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/126)), and reviewed 함재현's P20 PRs.
- 🔧 Tomorrow: Iteration 3 kickoff meeting (P1).
- 💬 Issues: Dropping `quests.match_id` in #126 needs the team's decision.

**윤유상**
- ✅ Today:
  - Reviewed and merged [#123](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/123) and [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124) (P09–P11).
  - Added test guards to CI and lint on a branch.
  - Started preparing the Iteration 2 submission.
- 🔧 Tomorrow: Attend the Iteration 3 kickoff meeting (P1).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Finished P20-06, swiping back from the left edge and between the 파티 tab's tabs, and opened [#125](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/125).
  - Built all P20 tickets together on an Android phone with a local server, checked them and recorded the results in the tickets.
  - Fixed the taps that P20-06's left-edge swipe blocked, from its review, and checked the fix on the phone.
- 🔧 Tomorrow: Discuss the user stories and the direction of development for Iteration 3.
- 💬 Issues: None


</details>

## Iteration 3: Advanced Testing and Evaluation (2026-10-24 – 2026-11-06, PM: 김태현)

<details>
<summary><b>2026-10-24 (Sat)</b></summary>

**김태현 (PM)**
- ✅ Today: Completed the Iteration 3 schedule and ran the kickoff meeting.
- 🔧 Tomorrow: Brainstorm user stories and AI Assistant ideas, and prepare the midterm presentation.
- 💬 Issues: None

**안진영**
- ✅ Today: Joined the Iteration 3 kickoff and took P3 (OTA updates) and P6 (freshman package and 관정 booking).
- 🔧 Tomorrow: Plan P3 and write its spec.
- 💬 Issues: None

**윤유상**
- ✅ Today: Drafted ideas on user scenarios and AI depth, and attended the kickoff meeting (P1).
- 🔧 Tomorrow: Refine the user scenarios.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Attended the Iteration 3 kickoff meeting.
  - Brainstormed Iteration 3's AI direction from user stories: researched what freshmen, seniors and exchange students struggle with, and wrote up the ideas.
  - Developed the 밥약 idea, where the AI connects 선후배 and suggests, summarizes and passes on questions. Compared existing 밥약 services in a feature table, and looked through 2025–2026 hackathons for technical depth.
  - Designed a numeric metric for the matching: a synthetic benchmark with a hidden compatibility formula, against which we tune what goes into the embeddings' cosine similarity. Wrote it up with references and limits.
- 🔧 Tomorrow: Ask the TA about the matching metric.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-25 (Sun)</b></summary>

**김태현 (PM)**
- ✅ Today: Prepared the midterm presentation.
- 🔧 Tomorrow: Give the midterm presentation.
- 💬 Issues: None

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Wrote the user scenarios and key features for the new direction.
- 🔧 Tomorrow: Plan scenario 4, chat input that learns from use (P7).
- 💬 Issues: None

**함재현**
- ✅ Today: Asked the TA about the matching's scope and evaluation, and made the metric note mutual (both sides' fit).
- 🔧 Tomorrow: None
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-26 (Mon)</b></summary>

**김태현 (PM)**
- ✅ Today: Gave the midterm presentation and held a short team meeting.
- 🔧 Tomorrow: Start on P4.
- 💬 Issues: None

**안진영**
- ✅ Today: Wrote the P3 spec and tickets (#127).
- 🔧 Tomorrow: Start P3-01, taking the app's JavaScript from EAS Update.
- 💬 Issues: None

**윤유상**
- ✅ Today: Researched self-improving assistants for P7, attended the midterm presentation (P2), and built P07-01.
- 🔧 Tomorrow: Write the P7 spec and tickets.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Prepared Q&A for the midterm presentation.
  - Reviewed 안진영's P3 spec PR (#127).
- 🔧 Tomorrow: None
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-27 (Tue)</b></summary>

**김태현 (PM)**
- ✅ Today: Started grilling the P4 spec: designed the travel-time table and the evaluation metrics, and added the 공강에 밥 and 공강 파티 cards to the wireframe.
- 🔧 Tomorrow: Keep grilling the P4 spec.
- 💬 Issues: None

**안진영**
- ✅ Today: Merged the P3 spec (#127) and released the 1.0.0 APK as the native base for OTA updates.
- 🔧 Tomorrow: Build P3-01 to 05 and test an update on a phone.
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: Write the P7 spec and build tickets 02–05.
- 💬 Issues: None

**함재현**
- ✅ Today: Re-reviewed the new commits on #127.
- 🔧 Tomorrow: Review the P3 PRs and read the P5 preliminary research.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-28 (Wed)</b></summary>

**김태현 (PM)**
- ✅ Today: Kept grilling P4: revised the card UI and added a 파티 만들기 button.
- 🔧 Tomorrow: Write the P4 spec.
- 💬 Issues: None

**안진영**
- ✅ Today: Merged P3-01 to 05 (#128–#133): EAS Update, publishing from a Release tag, the update-needed screen, iOS docs and the APK build in CI; checked updates and a rollback on a phone.
- 🔧 Tomorrow: Start grilling P6.
- 💬 Issues: The iOS build needs a Mac, so 함재현 checks it.

**윤유상**
- ✅ Today: Wrote the P7 spec and built tickets 02–05; reviewed 안진영's P3 PRs ([#131](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/131), [#132](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/132)).
- 🔧 Tomorrow: Run P7 on the real server and model.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Summarized the P5 preliminary research, and looked into 행샤's crawling and AI filling.
  - Reviewed 안진영's P3 PRs (#128–#133).
  - Built the Production iOS app from the OTA release tag to check P3.
- 🔧 Tomorrow: Work out what P5 should cover.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-29 (Thu)</b></summary>

**김태현 (PM)**
- ✅ Today: Drafted the P4 spec.
- 🔧 Tomorrow: Start on P4.
- 💬 Issues: None

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Ran P7 live on the real server and model, and recorded the gaps it found.
- 🔧 Tomorrow: None
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Looked for campus-wide event sources, and listed P5's tasks and the decisions it needs.
  - Researched Onyx-style hybrid search.
- 🔧 Tomorrow: Settle P5's scope.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-30 (Fri)</b></summary>

**김태현 (PM)**
- ✅ Today: Did the preliminary research for P4.
- 🔧 Tomorrow: Finalize the P4 spec and tickets, and start building.
- 💬 Issues: None

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Added a clock offset for testing the server on a laptop.
- 🔧 Tomorrow: Write P7 ticket 06.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Set P5's scope for Iteration 3, and wrote its plan, metrics note and search improvement steps.
  - Started grilling the P5 spec.
- 🔧 Tomorrow: Write the P5 spec and tickets.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-10-31 (Sat)</b></summary>

**김태현 (PM)**
- ✅ Today: Merged the P4 spec and tickets (#135), opened P4-01 to 05 (#137–#142), and reviewed 함재현's P5 spec (#134).
- 🔧 Tomorrow: Merge the P4 PRs and review the P5 PRs.
- 💬 Issues: None

**안진영**
- ✅ Today: Grilled P6 and finalized its spec (freshman tutorial and 관정 booking).
- 🔧 Tomorrow: Split P6 into tickets and start building them.
- 💬 Issues: None

**윤유상**
- ✅ Today: Wrote P7 ticket 06.
- 🔧 Tomorrow: Build P7 tickets 06, 07 and 09.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Wrote the P5 spec and 12 tickets (#134).
  - Built evaluation sets P05-01 and 02 (#136, #140), with 김태현 as the second labeler, and P05-03 (#143).
  - Reviewed 김태현's P4 spec (#135) and his P4 PRs.
- 🔧 Tomorrow: Merge the evaluation sets and build the remaining P5 tickets.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-01 (Sun)</b></summary>

**김태현 (PM)**
- ✅ Today: Merged P4-01 to 05 (#137–#142), opened and merged the P4-06 evaluation report (#159, #160), and reviewed 함재현's P5 PRs (#136–#158).
- 🔧 Tomorrow: Review the remaining P5 PRs.
- 💬 Issues: None

**안진영**
- ✅ Today: Merged the P6 spec and tickets (#156) and opened P6-01 to 04 (#161–#165); reviewed 함재현's P5 PRs (#157, #158, #164).
- 🔧 Tomorrow: Finish P6-05 to 10 and freeze the P6 eval set.
- 💬 Issues: None

**윤유상**
- ✅ Today: Built P7 tickets 06, 07 and 09, and attended the mid-iteration check-in (P9).
- 🔧 Tomorrow: Open the P7 PRs.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Merged P05-01 to 03, with the C0 tags and R0 baselines.
  - Built and merged P05-04 to 08b (#145–#158).
  - Reviewed 김태현's P4 PRs and 안진영's P6 PRs.
  - Started P05-09 and 10a.
- 🔧 Tomorrow: Finish P05-09 to 12 and run R1.
- 💬 Issues: Each evaluation run takes a long time, which slows down P5.

</details>

<details>
<summary><b>2026-11-02 (Mon)</b></summary>

**김태현 (PM)**
- ✅ Today: Reviewed 함재현's P5 PRs (#166–#168, #185).
- 🔧 Tomorrow: Prepare the HE.
- 💬 Issues: None

**안진영**
- ✅ Today: Merged all ten P6 tickets (#161–#183), froze the P6 eval set at C0 and ran R0 and R1 (4/192 → 140/192); wrote the A1 spec (#186); reviewed 함재현's P5 and 윤유상's P7 PRs (#166–#176, #184, #185).
- 🔧 Tomorrow: Release 1.0.1 and fix the release pipeline.
- 💬 Issues: P6 R1 misses four thresholds, two partly from scorer bugs; P13 fixes them.

**윤유상**
- ✅ Today: Opened the P7 PRs ([#169](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/169)–[#176](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/176)), and prepared questions for the professor meeting.
- 🔧 Tomorrow: Fix the P7 PRs after review.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built and merged P05-09 to 12a (#164–#185).
  - Analyzed the failures in evaluations A to D.
  - Reviewed 안진영's P6 PRs, and shared P5's progress with the team.
- 🔧 Tomorrow: Plan how to restructure P5's AI to raise its scores.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-03 (Tue)</b></summary>

**김태현 (PM)**
- ✅ Today: Prepared the HE, submitted the APK, and drafted the TA meeting slides.
- 🔧 Tomorrow: Run the HE and the TA meeting.
- 💬 Issues: None

**안진영**
- ✅ Today: Deployed the P6 servers, fixed the APK build twice (Gradle Metaspace #190, apksigner format #191) and released the 1.0.1 APK; re-reviewed and approved 윤유상's P7 PRs (#169–#176).
- 🔧 Tomorrow: Write the P13 spec, and start A1 once P7 merges.
- 💬 Issues: The P6 chat change raised input from 44k to 70k tokens per turn.

**윤유상**
- ✅ Today: Fixed the P7 PRs after review ([#169](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/169)–[#176](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/176)).
- 🔧 Tomorrow: Attend the HE and the professor meeting (P16, P18).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Planned a redesign of the collection's Judgements and the chat's tools and prompt to raise the A to D scores.
  - Reviewed 안진영's P3 fix PR (#191).
- 🔧 Tomorrow: Prepare for the TA meeting.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-04 (Wed)</b></summary>

**김태현 (PM)**
- ✅ Today: Ran the HE and the TA meeting.
- 🔧 Tomorrow: Improve P4 from the evaluation results, and write the AI Assistant design document and the test document.
- 💬 Issues: The feedback HTML file, and a revision of the direction.

**안진영**
- ✅ Today: Diagnosed P6 R1 and grilled the P13 spec (new freshman quests, a 공부공간 map layer, seat numbers, facility booking links).
- 🔧 Tomorrow: Finish the P13 spec and tickets.
- 💬 Issues: None

**윤유상**
- ✅ Today: Attended the HE and the professor meeting (P16, P18), reworked the app's direction from the feedback, and put P7 on hold.
- 🔧 Tomorrow: Keep the on-hold P7 PRs mergeable.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Checked the TA meeting slides against the code and PRs (test counts, evaluation sets).
  - Attended the TA meeting.
  - Reviewed 안진영's P13 spec and PRs (#192, #194–#197).
- 🔧 Tomorrow: Set the scope of the P5 AI improvements (P12) and write its spec.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-05 (Thu)</b></summary>

**김태현 (PM)**
- ✅ Today: Merged the P11 spec and tickets (#198, #199), and opened and merged P11-01 to 07 (#200–#204).
- 🔧 Tomorrow: Update the Requirements and Specifications, Design and Testing documents, and run the Iteration 3 review meeting.
- 💬 Issues: None

**안진영**
- ✅ Today: Made a tap on the map remove the freshman tutorial's place pin while panning keeps it (P13, [#205](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/205)), and built A01 tickets 01 and 02, the Assistant and the Judgement on the Anthropic API ([#210](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/210), [#207](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/207)).
- 🔧 Tomorrow: Measure A01's caching modes and run the Anthropic baseline of every eval suite.
- 💬 Issues: A01 merges only after P07 ([#169](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/169)–[#176](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/176)).

**윤유상**
- ✅ Today: Merged 3.0/Main into the on-hold P7 PRs ([#169](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/169)–[#176](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/176)), and aligned its Board choice with P12.
- 🔧 Tomorrow: Review the HE feedback (P19).
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Split the P5 improvements into work units, set P12's scope, and settled its open questions.
  - Wrote P12's spec and six tickets (#206), and built tickets 01–05 in parallel sessions (#211–#215).
  - Ran P12's before set.
  - Reviewed 김태현's P4 and P11 PRs (#198–#204) and 안진영's P13 and A01 PRs (#205, #207, #209, #210).
- 🔧 Tomorrow: Run P12's after set and compare it with the before set.
- 💬 Issues: CI failed because the Judgement tests' event dates had passed. Moved them ahead so they no longer expire (#208).

</details>

<details>
<summary><b>2026-11-06 (Fri)</b></summary>

**김태현 (PM)**
- ✅ Today: Updated the Requirements and Specifications and Design documents, re-measured the Testing Documentation and wrote the Iteration 3 Coverage Details page, wrote the Iteration 3 Prompt Log, and ran the Iteration 3 review meeting.
- 🔧 Tomorrow: Run the Iteration 4 kickoff meeting.
- 💬 Issues: None

**안진영**
- ✅ Today: Measured A01's caching modes: breakpoints cuts a chat turn's cost by 85% with no change in pass rates ([#217](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/217)). Drafted the Iteration 3 AI Collaboration Report and my part of the Prompt Log.
- 🔧 Tomorrow: Finish A01's Anthropic baseline (A01-03) and compare it with the last OpenRouter runs.
- 💬 Issues: A01 still waits for P07 to merge.

**윤유상**
- ✅ Today: Reviewed the HE feedback and added section 6 to the Testing Documentation (P19).
- 🔧 Tomorrow: Attend the Iteration 4 kickoff meeting.
- 💬 Issues: P7 ([#169](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/169)–[#176](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/176)) is on hold.

**함재현**
- ✅ Today:
  - Ran P12's after set, and wrote the before/after table and each ticket's reading (#216). The one wrong-place publication came from a labeling error.
  - Updated the Iteration 3 testing documentation with P12's results.
  - Reviewed the team's Iteration 3 requirements & specification and design documents against the guidelines, and wrote up what to fix.
- 🔧 Tomorrow: Sort out what Iteration 4 needs and prepare for it.
- 💬 Issues: P12's two evaluation sets cost USD 13.79, more than the USD 9 estimate.

</details>

## Iteration 4: Hardening and User Acceptance Testing (UAT) (2026-11-07 – 2026-11-20, PM: 함재현)

<details>
<summary><b>2026-11-07 (Sat)</b></summary>

**함재현 (PM)**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: Brainstorm ideas for integrating the AI Assistant with the map.
- 💬 Issues:

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-08 (Sun)</b></summary>

**함재현 (PM)**
- ✅ Today: Brainstormed ideas for integrating the AI agent with the map, such as a freshman tutorial quest whose next stop is lit up on the map with the route to it.
- 🔧 Tomorrow: Hold the Iteration 4 kickoff meeting.
- 💬 Issues: None

**김태현**
- ✅ Today: Brainstormed ideas for integrating the AI Assistant with the map.
- 🔧 Tomorrow: Attend the Iteration 4 kickoff meeting.
- 💬 Issues:

**안진영**
- ✅ Today: Read the notes of the 11-04 meeting with the professor on joining the AI agent with the map, and listed what the Assistant's tools can do today.
- 🔧 Tomorrow: Attend the Iteration 4 kickoff meeting.
- 💬 Issues: None

**윤유상**
- ✅ Today: None
- 🔧 Tomorrow: Attend the Iteration 4 kickoff meeting.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-09 (Mon)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Held the Iteration 4 kickoff meeting.
  - Set up Iteration 4's tasks in the project schedule: merged the requirements and design updates into one task, added the UAT tasks, and moved beta test preparation to Iteration 5.
  - Created the `4.0/Main` branch from the Iteration 3 demo.
  - Developed the AI–map idea of asking from the map: press a place, pick two points or circle an area, and suggested questions show up on the map. Researched existing services where an AI agent works on a map, and checked whether our walking data can offer several routes with their elevation.
- 🔧 Tomorrow: Refine the AI–map feature with the team.
- 💬 Issues: None

**김태현**
- ✅ Today: Attended the Iteration 4 kickoff meeting and summed up the direction of a map-based Assistant.
- 🔧 Tomorrow: Attend the AI–map integration ideation meeting.
- 💬 Issues:

**안진영**
- ✅ Today: Attended the Iteration 4 kickoff meeting.
- 🔧 Tomorrow: Attend the meeting on the AI–map feature.
- 💬 Issues: None

**윤유상**
- ✅ Today: Attended the Iteration 4 kickoff meeting and proposed a planning system for everyday questions.
- 🔧 Tomorrow: Work out the AI–map storylines and attend the ideation meeting.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-10 (Tue)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Held a team meeting to refine the AI–map integrated feature. We dropped my route-suggestion idea so the effort goes elsewhere.
  - Rebalanced Iteration 4's tasks in the schedule: split P6, added UAT preparation, and checked each member's hours.
  - Set up the Iteration 4 section of the team meeting log.
- 🔧 Tomorrow: Prepare the UAT documents.
- 💬 Issues: None

**김태현**
- ✅ Today: Attended the AI–map integration ideation meeting, and added and revised wireframe screens where the Assistant interacts with the map.
- 🔧 Tomorrow: None
- 💬 Issues:

**안진영**
- ✅ Today: Attended the team meeting that refined the AI–map integrated feature.
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Worked out the AI–map storylines from the 11-04 professor meeting, made the 배고파 wireframe, and attended the AI–map ideation meeting.
- 🔧 Tomorrow: Go over the wireframe changes from the meeting.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-11 (Wed)</b></summary>

**함재현 (PM)**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: Write the UAT plan.
- 💬 Issues:

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Went over the wireframe changes from the meeting.
- 🔧 Tomorrow: Work out the study seat storyline.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-12 (Thu)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Read the UAT exercise in the Week 11-1 slides, and drafted the UAT scenarios from our requirements, design documentation and code.
  - Collected the fixes from the heuristic evaluation sheet, and added my own: in-app notifications for 파티 events such as being removed or a 파티 closing.
- 🔧 Tomorrow: Finish the UAT scenarios and the list of heuristic evaluation fixes.
- 💬 Issues: None

**김태현**
- ✅ Today: Started writing the UAT plan from the Acceptance Testing lecture and the UAT sheet.
- 🔧 Tomorrow: None
- 💬 Issues:

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Worked out the study seat storyline at Kwanjeong Library.
- 🔧 Tomorrow: Work out the event storyline.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-13 (Fri)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Revised the UAT scenarios: fixed cases that don't match the code, added the missing ones.
  - Added more fixes to the heuristic evaluation list: newly crawled events marked on the map until checked, and starred favorite events.
  - Checked which parts of the app's UI belong to matching.
- 🔧 Tomorrow: Sort the heuristic evaluation fixes into what to do and what to hold, and write the P6 spec.
- 💬 Issues: None

**김태현**
- ✅ Today: None
- 🔧 Tomorrow: Start on the AI–map integration.
- 💬 Issues:

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: None
- 💬 Issues: None

**윤유상**
- ✅ Today: Reviewed the UAT sheet before its submission, and worked out the event storyline and the answers only a map can give.
- 🔧 Tomorrow: Finish the agentic map design and start building it.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-14 (Sat)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Sorted the heuristic evaluation results into fixes and holds. Held the AI Assistant items until the rework of its replies lands.
  - Wrote the HE revision spec, eight tickets and the revision log (#232), and addressed its review comments.
- 🔧 Tomorrow: Build the P6 tickets.
- 💬 Issues: None

**김태현**
- ✅ Today: Set up Firebase and FCM, built and merged push notifications P04-01 to 04 (#227–#230), and reviewed the AI–map integration's implementation.
- 🔧 Tomorrow: Attend the mid-iteration check-in, prepare the UAT, and keep reviewing the AI–map integration.
- 💬 Issues:

**안진영**
- ✅ Today: Went over Iteration 3's A01 results (Anthropic API against OpenRouter) and planned A2 with 윤유상: the AI's key and provider switched from the admin site.
- 🔧 Tomorrow: Write the A2 spec and tickets, and start building them.
- 💬 Issues: A2 replaces the A01 pull requests ([#207](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/207), [#210](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/210), [#217](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/217)), which are closed.

**윤유상**
- ✅ Today: Wrote the agentic map design and split it into four packages. Built its first steps: a meal's Plan computed on the server and changed from words, the answer drawn on the map, a Plan turned into a Quest with invitations, and kept Notifications in 알림. Reviewed the teammates' push and HE revision work, and planned the admin settings work with 안진영.
- 🔧 Tomorrow: Build the rest of the four packages.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-15 (Sun)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Held the mid-iteration meeting.
  - Built P06-01, 03 and 04 in parallel sessions (#261, #260, #264), then P06-02, 05 and 06 (#279, #280, #285).
  - Addressed review comments, and added screenshots to the PRs.
  - Checked what the UAT needs from us before the 11-16 and 11-18 sessions.
- 🔧 Tomorrow: Fix the remaining review comments, merge P06-01 to 06, and build 07 and 08.
- 💬 Issues: None

**김태현**
- ✅ Today: Attended the mid-iteration check-in, prepared the UAT (scenarios, guide PDF and the choice of server), and reviewed the AI–map integration's implementation.
- 🔧 Tomorrow: Run the UAT.
- 💬 Issues:

**안진영**
- ✅ Today: Attended the mid-iteration meeting. Wrote the A2 spec and tickets ([#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)) and revised them after 윤유상's review. Built A02-01 to 04 ([#273](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/273), [#274](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/274), [#272](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/272), [#298](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/298)): global settings kept in the database and copied into each pod, the AI's keys by name through the Release, and the admin site's Settings page.
- 🔧 Tomorrow: Run A2's baseline on both providers and write its docs (A02-05).
- 💬 Issues: None

**윤유상**
- ✅ Today: Built most of the agentic map: corrections on the map (chips, Friends, time band, words), invitations answered on the map, answers about places, walks, shuttles, menus, Friends, and Classes, 만나고 싶다 and 여기면 어때?, Notifications of watched interests, and each Friend's sharing level. Made CI run only what a change reaches. Attended the mid-iteration check-in. Reviewed the teammates' admin settings and HE revision work.
- 🔧 Tomorrow: Finish the agentic map, make a Release, and try it on the AWS Production server.
- 💬 Issues: CI runs take too long.

</details>

<details>
<summary><b>2026-11-16 (Mon)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Fixed the must-fix comments and merged P06-01 to 06.
  - Built and merged P06-08 (#326), and started P06-07.
  - Commented on #261 about the migrations the tickets overlap on.
- 🔧 Tomorrow: Finish P06-07 and try the merged changes in the app.
- 💬 Issues: None

**김태현**
- ✅ Today: Prepared the UAT environment again on the swpp-a server, and ran the UAT.
- 🔧 Tomorrow: Fix the issues found in the UAT.
- 💬 Issues:

**안진영**
- ✅ Today: Ran the A2 baseline on the Anthropic path and wrote ADR 0013 and the docs ([#300](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/300)); a chat turn costs 77–86% less there, with scores within noise. Released the main server so that it takes the AI's keys from the Parameter Store.
- 🔧 Tomorrow: Review the P15 spec and pick my clean-up items.
- 💬 Issues: The P5 run on OpenRouter was cut off when my laptop slept, so that one comparison is against the last OpenRouter record.

**윤유상**
- ✅ Today: Built the Private Zone drawn on the map, 이 근처 over the visible map area, the nearest plan when conditions cannot be met, the time band dragged to plan again, and Quests taken alone, and made the answer frame the only chat screen. Released the new map (snunow/all/26.11.16-1). Reviewed the teammates' admin settings and HE revision work again.
- 🔧 Tomorrow: Fix what the phone check finds and release again.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-17 (Tue)</b></summary>

**함재현 (PM)**
- ✅ Today: Reviewed 김태현's P15 spec PR (#346).
- 🔧 Tomorrow: Review the P15 PRs and open P06-07's PR.
- 💬 Issues: None

**김태현**
- ✅ Today: Merged the app clean-up (P15) spec (#346), drew before and after wireframes for each item, and wrote the tickets.
- 🔧 Tomorrow: Build the P15 tickets.
- 💬 Issues:

**안진영**
- ✅ Today: Reviewed the P15 clean-up spec ([#346](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/346)). Found that the time written in the chat's system prompt stops its cache from being shared across minutes and Users, and listed my P15 items.
- 🔧 Tomorrow: Write and build P15-51 (the system prompt) and P15-52 (reading a timetable image).
- 💬 Issues: None

**윤유상**
- ✅ Today: Kept Quests taken alone apart from the parties, and polished the app: the shuttle notice as a toast, the Private Zone kept while the map moves, the chat history, follow-up questions under a reply, and the camera kept when an answer opens. Released snunow/all/26.11.17-1 and 26.11.17-2.
- 🔧 Tomorrow: Review the teammates' app clean-up.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-18 (Wed)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Reviewed 김태현's P15 PRs (#347, #349–#352, #355, #356, #361, #366), 안진영's P15 PRs (#358, #360, #362, #367) and 윤유상's PRs (#363–#365).
  - Opened and merged P06-07 (#348).
  - Got the app running on my iPhone with Xcode, after registering the new bundle ID for Kakao Map and Google sign-in.
  - Collected the HE revision log from the P6 tickets, and wrote the usability improvements into the testing documentation.
  - Went through the testers' comments from UAT cycle 1.
  - Prepared the TA meeting slides and script.
  - Wrote the 11-15 mid-iteration meeting log on the wiki.
- 🔧 Tomorrow: Try the app on my iPhone and note what needs fixing.
- 💬 Issues: None

**김태현**
- ✅ Today: Built and merged P15-01 to 10 (#347, #349–#352, #355–#357, #361, #366), including the new app icon, splash and wordmark, the keyboard that closes on a press outside, and the Invite Link opening from a stopped app, and released the app to AWS (snunow/app/26.11.18-2).
- 🔧 Tomorrow: Fix the issues found in the UAT, and update the test document.
- 💬 Issues:

**안진영**
- ✅ Today: Merged P15-51 ([#354](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/354), the cached system prompt and campus short names) and P15-52 ([#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353), a timetable image read by Claude Haiku). Built and merged P15-54 ([#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358), the 행사 tab as rows), P15-55 ([#367](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/367), a tap on the map clears the route), P15-56 ([#362](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/362), walking routes along the paths), P15-57 ([#360](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/360), the 관정 seat card with a time bar and a seat picture) and P15-58 ([#368](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/368), a 관정 card keeps one time). Reviewed 김태현's P15 PRs.
- 🔧 Tomorrow: Merge P15-53 (the 새내기 튜토리얼 with guides on the map) and check the merged items on a phone.
- 💬 Issues: One test run used all the memory and stopped my development machine; tests now run one file at a time under a memory cap.

**윤유상**
- ✅ Today: Reviewed the first-run tour and the teammates' app clean-up. Made the merge queue run the basic checks and the main branch every job, steadied the tests of the settings copy, and let the answer card be raised to the pill by its handle.
- 🔧 Tomorrow: Finish the app: use it myself and fix what I find.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-19 (Thu)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Installed the current Release build on my iPhone.
  - Tried the app on my iPhone and noted what needs fixing.
- 🔧 Tomorrow: Revise and review the design, requirements & specification and testing documentation, and wrap up Iteration 4.
- 💬 Issues: None

**김태현**
- ✅ Today: Listed the remaining fixes, designed UI improvements for the party members' buttons and the tab bar, and reviewed 윤유상's P15 pull requests (#373, #374).
- 🔧 Tomorrow: Write the Testing Documentation.
- 💬 Issues:

**안진영**
- ✅ Today: Merged P15-53 ([#359](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/359), the 새내기 튜토리얼 as a list with guides on the map) and P15-63 ([#375](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/375), one globe icon and a test of a tap on the map during a guide).
- 🔧 Tomorrow: Write the Iteration 4 documents and the demo README.
- 💬 Issues: None

**윤유상**
- ✅ Today: Removed the party chat, a mock only the sender saw, and made a party's members get told when a step changes, a member arrives, or a member is late. Fixed what using the app showed: a building's card takes the shuttle when it is faster, the events search says what it searches, and the name and department always come from the SNU account. Reviewed the teammates' tutorial and map fixes.
- 🔧 Tomorrow: Add my prompts to the AI Collaboration Report and release the app.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-20 (Fri)</b></summary>

**함재현 (PM)**
- ✅ Today:
  - Tried the app on my iPhone and noted what needs fixing.
  - Revised and reviewed the design, requirements & specification and testing documentation.
  - Wrapped up Iteration 4: checked once more what has to be submitted, and submitted it.
- 🔧 Tomorrow: Prepare Iteration 5, and QA and build the AI–map integrated feature.
- 💬 Issues: None

**김태현**
- ✅ Today: Wrote the Testing Documentation.
- 🔧 Tomorrow: Prepare for Iteration 5.
- 💬 Issues:

**안진영**
- ✅ Today: Wrote the Iteration 4 AI Collaboration Report and my Prompt Log, drafted the Iteration 4 changes to the Design Documentation and the Requirements and Specifications, redrew six design figures, wrote the demo README ([#379](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/379)), cut `iteration-4-demo`, and filled my rows of the schedule.
- 🔧 Tomorrow: Retake the app's screenshots on the emulator and check the P15 items on a phone.
- 💬 Issues: The P15 items merged in the last three days are not yet checked on a phone.

**윤유상**
- ✅ Today: Added my prompts to the Iteration 4 Prompt Log and gathered the material for the AI Collaboration Report. Fixed two tests that the latest merges broke, and released snunow/all/26.11.20-1, which takes the match server out of Production. Reviewed the AI evaluations' rerun, the match server's removal, and the demo README.
- 🔧 Tomorrow: Attend the Iteration 5 kickoff meeting.
- 💬 Issues: None

</details>

## Iteration 5: Release and Beta Testing (2026-11-21 – 2026-12-04, PM: 김태현)

<details>
<summary><b>2026-11-21 (Sat)</b></summary>

**김태현 (PM)**
- ✅ Today: Worked on registering the app on ONE store.
- 🔧 Tomorrow: Finish the ONE store registration.
- 💬 Issues: The registration failed: ONE store asks for a location-based service business report certificate (위치기반서비스사업 신고필증).

**안진영**
- ✅ Today: None
- 🔧 Tomorrow: Review 김태현's P06 PRs.
- 💬 Issues: None

**윤유상**
- ✅ Today: Fixed the Assistant's answer errors found in the usage test, wrote the map-first answer screen's spec and built its first parts, moved the app's integration tests to a nightly run, and released the app.
- 🔧 Tomorrow: Build the rest of the map-first answer screen.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Reviewed 윤유상's PRs (#381–#420).
  - Checked the new Release for my iPhone build, and which APK to upload to ONE store.
- 🔧 Tomorrow: Prepare UAT cycle 2.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-22 (Sun)</b></summary>

**김태현 (PM)**
- ✅ Today: Prepared the copyright and license list and the submission zip, wrote the spec and tickets for the app fixes outside the AI (P06, #472), fixed P06-06 and 07 (#475, #480), and wrote P06's wrap-up (#489).
- 🔧 Tomorrow: Take part in UAT cycle 2.
- 💬 Issues:

**안진영**
- ✅ Today: Reviewed 김태현's P06 spec and fixes (#472, #475, #480, #489).
- 🔧 Tomorrow: Take part in UAT cycle 2, and plan the app's telemetry (P08).
- 💬 Issues: None

**윤유상**
- ✅ Today: Built the rest of the map-first answer screen (numbered candidates, menus, kinds of food, earlier questions), let the Assistant read the User's Quests and change a made 파티 in place, added "@" mentions of a Friend, and released the app.
- 🔧 Tomorrow: Take part in UAT cycle 2, and put the study-seat answer on the map.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Prepared UAT cycle 2: checked the scenario sheet against the latest Release, fit it into the 45-minute session, applied the TA's feedback on cycle 1, set up fake persona accounts on the school server, and made an English copy of the sheet.
  - Finished removing the match server: deleted its SSM parameters and dropped its database.
  - Reviewed 윤유상's PRs (#419–#493).
- 🔧 Tomorrow: Run UAT cycle 2.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-23 (Mon)</b></summary>

**김태현 (PM)**
- ✅ Today: Took part in UAT cycle 2, and sent the main server's warnings and errors to Slack (A02): spec and tickets (#529), JSON logs and Fluent Bit (#530, #531), and the wrap-up (#532).
- 🔧 Tomorrow: Extend A02 to the worker and socket servers, and write the specs for Iteration 5's tasks.
- 💬 Issues:

**안진영**
- ✅ Today: Ran UAT cycle 2 on the school server with fake accounts, planned P08's telemetry (Sentry for crashes, PostHog for usage), and reviewed A02 (#530–#532).
- 🔧 Tomorrow: Write P08's spec and start the crash reports.
- 💬 Issues: None

**윤유상**
- ✅ Today: Took part in UAT cycle 2. Put the study-seat answer on the map, made the answer two sheets, answered a Restaurant's hours from its serving hours, and released the app.
- 🔧 Tomorrow: Make every answer one card that lowers into its dock.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Checked the UAT branch's server and test accounts, and installed the build on the test phones.
  - Ran UAT cycle 2.
  - Found that the shuttle data was not reaching the server, and checked which scenarios it affects.
  - Reviewed 윤유상's PRs (#490–#528).
- 🔧 Tomorrow: Plan the beta readiness work.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-24 (Tue)</b></summary>

**김태현 (PM)**
- ✅ Today: Sent the worker and socket servers' warnings and errors to Slack too (#533–#535) and released both servers, set up Iteration 5's tasks in the schedule, wrote their specs, and prepared the TA meeting slides.
- 🔧 Tomorrow: Hold the TA meeting.
- 💬 Issues:

**안진영**
- ✅ Today: Wrote P08's spec and tickets (#539), and built the app's crash reports to Sentry (#541) with alerts to the team's Slack channel (P08-02, #543).
- 🔧 Tomorrow: Finish the crash report tickets (P08-03 to 07).
- 💬 Issues: The scope was narrowed to crash reports first, after a teammate's feedback.

**윤유상**
- ✅ Today: Made every answer one card that lowers into its dock, gave each main-server request one log line with a request ID, enlarged Production's node disks, and released the app and the main server.
- 🔧 Tomorrow: Attend the TA meeting, and make the answer's sheet one surface.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Looked into moving the AI chat history from the app to the server: why it was kept on the app, how big the move is, and what it would allow.
  - Planned beta readiness from the lecture slides: what telemetry is for, the four golden signals, and how similar social, map and AI apps use telemetry.
  - Drafted the beta readiness report in English and Korean, with metrics and formulas sized for 30–50 beta testers.
  - Reviewed 윤유상's PRs (#536–#545).
- 🔧 Tomorrow: Turn the draft into the beta testing plan for the TA meeting.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-25 (Wed)</b></summary>

**김태현 (PM)**
- ✅ Today: Held the TA meeting, and made app fixes P06-02, 03, 08 and 09 (#554–#556, #559).
- 🔧 Tomorrow: Keep working on the app fixes outside the AI (P06).
- 💬 Issues:

**안진영**
- ✅ Today: Built P08-03 to 07: the User's id and an off switch (#546), source maps on Release (#547), and the privacy policy for crash reports (#548, #549); reviewed 김태현's #554–#556.
- 🔧 Tomorrow: Check the crash reports on a phone, and write the usage data part of P08 (PostHog).
- 💬 Issues: None

**윤유상**
- ✅ Today: Attended the TA meeting. Made the answer's sheet one surface moved by a drag, left out Restaurants whose menu closes the meal, and released the app.
- 🔧 Tomorrow: Polish the meal answer on the map.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Turned the beta readiness draft into the beta testing plan for the TA meeting.
  - Wrote the spec and tickets for the in-app tour (#551), with the guide character 샤샤, and checked whether the character is safe to use beyond the course.
  - Set the scope of the UI and usability polish, and wrote its spec and seven tickets (#560). Captured every screen on the emulator, and started A04-01, 04 and 05 in parallel sessions.
  - Reviewed 안진영's PRs (#546–#549).
- 🔧 Tomorrow: Finish the A04 tickets.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-26 (Thu)</b></summary>

**김태현 (PM)**
- ✅ Today: Installed 5.0/Main on my phone and collected feedback on the app.
- 🔧 Tomorrow: Write and build P06 tickets from the feedback.
- 💬 Issues:

**안진영**
- ✅ Today: Closed the crash report tickets after a phone check (#606), wrote P08's usage data spec (tickets 10–16, #590), and built consent on the account (#599), the server's PostHog events (#601) and the consent screen's choice (#603).
- 🔧 Tomorrow: Build the app's PostHog layer and its events.
- 💬 Issues: None

**윤유상**
- ✅ Today: Polished the meal answer: people picked in the time card, coral marks, ways with the shuttle's ride, walking times that count the climb, a price ceiling, and a cancelled Class left out. Fixed the nightly app tests and released the app.
- 🔧 Tomorrow: Build the study answer on the map.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built A04-01 and 03 to 07 (#561–#564, #571, #572): a glass layer with Liquid Glass blur on iOS, word-tab filters, the 파티 tab, the map's marks, and the 행사 and timetable layouts.
  - Built P06-10 (#586) from a UAT cycle 1 finding, and P06-11 (#594), which adds a time slot per set of class hours.
  - Released the changes and installed them on my phone.
  - Reviewed 윤유상's PRs (#552–#618).
- 🔧 Tomorrow: Find what users of 파티 and 행사 cannot tell from the app.
- 💬 Issues: A04-02 waits for the AI work it builds on.

</details>

<details>
<summary><b>2026-11-27 (Fri)</b></summary>

**김태현 (PM)**
- ✅ Today: Improved the 찾기, 행사 and 내 파티 screens (P06-12 to 18, #621, #633, #636, #638, #649, #668, #670), fixed the event collection failing on a post (#628), and opened PRs for the party room, the sheets and 파티 만들기 (#688, #705, #712).
- 🔧 Tomorrow: Finish the open P06 PRs.
- 💬 Issues:

**안진영**
- ✅ Today: Built the app's PostHog layer (P08-12, #659), its action and failure events (P08-13, #660), and the policy's PostHog part with the Beta dashboard (P08-15, 16, #664).
- 🔧 Tomorrow: Fix the map markers and the 새내기 튜토리얼's design (P06).
- 💬 Issues: None

**윤유상**
- ✅ Today: Built the study answer on the map: ranked study places with opening hours and holidays, the 관정 seat ticket, and a group study room booked once every Friend consents. Released the app.
- 🔧 Tomorrow: Show each step of several requests with its own answer.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built P06-11a (#680): two slots of a class may share a day.
  - Went through the app's logic for what users of 파티 and 행사 cannot tell, and wrote P06 tickets 20 to 33 (#692, #696).
  - Built P06-20, 22, 23 and 32 (#699, #701, #702, #704).
  - Summarized my A04 and P06 work with before/after screenshots, and captured the in-app AI flows for A04-02.
  - Reviewed 윤유상's PRs (#619–#698).
- 🔧 Tomorrow: Build the rest of P06 tickets 20 to 33.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-28 (Sat)</b></summary>

**김태현 (PM)**
- ✅ Today: Merged the party room, sheet and 파티 만들기 changes (#688, #705, #712), and added the place sheet to the room's 일정 form (#749).
- 🔧 Tomorrow: Write the Beta Testing Plan.
- 💬 Issues:

**안진영**
- ✅ Today: Redrew the 새내기 튜토리얼 in the wireframe and built it (P06, #780), made map markers easier to see (P06-61, #779), and restyled 친구 추가 (#784).
- 🔧 Tomorrow: Make the usage data choice required on the consent screen, and simplify the tutorial.
- 💬 Issues: None

**윤유상**
- ✅ Today: Showed each step of several requests with its own answer, gave each kind one colour on every screen, added Quests taken alone, fixed the sheets, searches and starred events, repaired the nightly integration tests, and released the app.
- 🔧 Tomorrow: Fix the timetable reading and the form of a Quest taken alone.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built the rest of P06 tickets 20 to 33 (#707–#721).
  - Wrote P06 tickets 37 to 40 (#747, #750) and built them (#752–#755): 알림 counts the unread, groups by day, deletes by a swipe, and opens the 파티's room.
  - Built A04-08 (#759) and P06-42 (#764), fixed 알림's screen transition (#785), and added switches for AI 분류, 중복제거 and 비교과 수집 to the admin site (#786, #790).
  - Wrote A04 tickets 09 to 12 (#793).
  - Reviewed 윤유상's PRs (#685–#794).
- 🔧 Tomorrow: Build A04-09 to 12.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-29 (Sun)</b></summary>

**김태현 (PM)**
- ✅ Today: Wrote the Beta Testing Plan and published it on the wiki, wrote and built A05, a 한마디 from each party member (#804, #819), and prepared the app release submission.
- 🔧 Tomorrow: Take part in the alpha test, and start updating the Requirements and Specifications.
- 💬 Issues:

**안진영**
- ✅ Today: Made the usage data choice required on the consent screen (P08-17, #803), turned the tutorial into the information-only 새내기 가이드 (P06-75, 76, #817, #821), fixed the solo 퀘스트 marker (P06-71, #809), and reviewed 25 teammates' PRs.
- 🔧 Tomorrow: Review 윤유상's PRs.
- 💬 Issues: PostHog showed 2 daily users while 4 teammates used the app, because usage data was off by default; P08-17 fixes it.

**윤유상**
- ✅ Today: Attended the mid-iteration check-in. Made the timetable reading keep every class, made a 비공개 Quest with nobody invited a Quest taken alone, polished the 메뉴 screen, the small maps and the cards on the map, and released the app.
- 🔧 Tomorrow: Take part in the alpha test, and answer about events and 파티 in the answer frame.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Built A04-09 to 14 (#798–#802, #807, #812): the AI in the middle of the bottom bar, the 오늘 tab with 관정 bookings, the counts, and the lowered AI sliding down with the map's credit.
  - Revised the beta testing plan's AI evaluation in English and Korean: the offline sets, and beta signals such as AI usage, action button acceptance, SUS and timetable reading misses. Moved it to the wiki.
  - Reviewed 윤유상's PRs (#740–#831).
- 🔧 Tomorrow: Set up a development server.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-11-30 (Mon)</b></summary>

**김태현 (PM)**
- ✅ Today: Made sample parties and events for the alpha test, and started updating the Requirements and Specifications.
- 🔧 Tomorrow: Keep updating the Requirements and Specifications.
- 💬 Issues:

**안진영**
- ✅ Today: Reviewed 윤유상's PRs (#826–#833).
- 🔧 Tomorrow: Check which telemetry the Beta Testing Plan needs.
- 💬 Issues: None

**윤유상**
- ✅ Today: Took part in the alpha test. Answered about events and 파티 in the answer frame, made a card on the map the chat's context, built one card per place, the received invitation's scene and the time card set by hand, moved the main server's integration tests to the nightly run, and released the app.
- 🔧 Tomorrow: Move the map's marks and the cards' buttons onto shared parts.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Set up a new AWS account and a Dev Server answering HTTPS at dev.snunow.com (#902).
  - Reinstalled the expired builds on the iPhones.
  - Reviewed 윤유상's PRs (#816–#909).
- 🔧 Tomorrow: Finish the Dev Server's setup.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-12-01 (Tue)</b></summary>

**김태현 (PM)**
- ✅ Today: Rewrote sections 1 to 4 of the Requirements and Specifications and put them on the wiki, restarted the PR review watch, and trimmed the glossary in section 5.
- 🔧 Tomorrow: Update the remaining sections of the Requirements and Specifications.
- 💬 Issues:

**안진영**
- ✅ Today: Listed the telemetry the Beta Testing Plan's metrics need but the app does not send yet (P08), and reviewed 17 PRs (#897–#972).
- 🔧 Tomorrow: Write the spec for the beta's usage data.
- 💬 Issues: None

**윤유상**
- ✅ Today: Moved the map's marks, button rows, notices and glass surfaces onto shared parts, merged overlapping marks by one rule, gave every 새내기 가이드 item facts from official pages, let 파티 만들기 take more 일정, and released the app.
- 🔧 Tomorrow: Build one Quest screen, and tie a route to its card.
- 💬 Issues: None

**함재현**
- ✅ Today: Reviewed 윤유상's PRs (#901–#974).
- 🔧 Tomorrow: Check what the Dev Server still lacks.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-12-02 (Wed)</b></summary>

**김태현 (PM)**
- ✅ Today: Updated sections 5 to 7 of the Requirements and Specifications and put version 5.1 on the wiki.
- 🔧 Tomorrow: Update the other Iteration 5 documents and prepare the submission.
- 💬 Issues:

**안진영**
- ✅ Today: Wrote the spec and ticket for the beta's usage data (P08-18, #989).
- 🔧 Tomorrow: Build the frozen timetable test set.
- 💬 Issues: None

**윤유상**
- ✅ Today: Built one Quest screen for the form, the room and the 모집글, let a Quest be marked done, gave a class its own card on the map, tied a route to its card, set one mark size per zoom, and released the app.
- 🔧 Tomorrow: Polish the friend panel, and move the timetable reading to the server.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Checked what the Dev Server still lacks for releasing and building the app from the dev branch.
  - Reviewed 윤유상's PRs (#897–#988).
- 🔧 Tomorrow: Shorten the design documentation.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-12-03 (Thu)</b></summary>

**김태현 (PM)**
- ✅ Today: Started preparing the Iteration 5 submission.
- 🔧 Tomorrow: Write, review and submit the Iteration 5 deliverables.
- 💬 Issues:

**안진영**
- ✅ Today: Built and checked the frozen timetable test set of 40 pictures (P06-215, #1006).
- 🔧 Tomorrow: Fix the misread rooms found by the test set, and build the beta's usage data.
- 💬 Issues: None

**윤유상**
- ✅ Today: Built the friend panel's requests and the friend moment, a month calendar for a Quest's day, and the Quest list's done mark. Stopped the phone from reading a timetable picture itself, made a collection evaluation set, and released the app.
- 🔧 Tomorrow: Run the evaluations of the metrics and record their results.
- 💬 Issues: None

**함재현**
- ✅ Today:
  - Shortened the design documentation: redrew its figures in one style, matched its tables to the requirements document, made a Korean version, and applied the fixes from an independent review.
  - Reviewed 윤유상's PRs (#996–#1005).
- 🔧 Tomorrow: Wrap up Iteration 5.
- 💬 Issues: None

</details>

<details>
<summary><b>2026-12-04 (Fri)</b></summary>

**김태현 (PM)**
- ✅ Today: Reviewed, revised and put together the documents due for submission, and submitted them.
- 🔧 Tomorrow: Check the Beta Testing Plan and the telemetry.
- 💬 Issues:

**안진영**
- ✅ Today: Fixed 에브리타임 rooms read with "(무선랜제공)" (P06-216, #1007), built the beta's usage data with a context_id per flow (P08-18, #1020) and consent version 2 (#1021), added the dashboard's five sections, and reviewed 윤유상's PRs (#1005, #1016–#1023).
- 🔧 Tomorrow: Release consent version 2 before the beta's recruiting, and add the remaining events (assistant_opened, onboarding_step).
- 💬 Issues: None

**윤유상**
- ✅ Today: Moved the timetable reading's block finding to the main server, ran the evaluations of the shuttle's arrival estimate, the same-event step, collection by rule, interest matching, the chat suite and the timetable reading, and released the app and the main server.
- 🔧 Tomorrow: Finish the demo video and prepare the beta test.
- 💬 Issues: The same-event step caught fewer true duplicates on its test set than its target.

**함재현**
- ✅ Today:
  - Drafted the Iteration 5 AI Collaboration Report in the shared Google Doc, kept to one page and checked against the guideline.
  - Updated the Requirements & Specification doc to the latest code: checked the changes since 12-01, retook the app screenshots on the iPhone, rebuilt the annotated figures and recorded the commit the update is based on.
  - Checked the Design and Testing docs against the code, PRs and ADRs, and fixed the critical items in the Design doc.
  - Reviewed 윤유상's PRs (#1013–#1028).
- 🔧 Tomorrow:
  - Prepare the beta test.
  - Discuss what to put on the poster.
- 💬 Issues:
  - The app screenshots had to be taken on a cable-connected iPhone, which had to be unlocked and tapped by hand at each step.

</details>
