# SNU Now: Design Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 6.0 · **Describes:** commit 472187c8 on main · **Last updated:** 2026-12-13

This page describes how the final SNU Now is built and why.

**Contents**

1. [Document Revision History](#1-document-revision-history)  
2. [System Architecture](#2-system-architecture)  
3. [Design Details](#3-design-details)  
4. [Design Patterns](#4-design-patterns)

**Key points**

1. **A map-based agent, bound both ways.** The map is the input and the output of SNU Now AI, the Assistant. Each turn carries what the map shows and where the User is, and the answer comes back on the same map as marks, routes, a camera move, and a time card (2.6, 3.7.1).  
2. **Plans are computed, not generated.** The hard problem is when and where several people can meet. The model reads the conditions and chooses among 43 tools. Server code intersects everyone's Classes and Quests, tries each open Place with walking times between 230 Places measured over the campus's paths, and orders the Plans, so no time or place is invented (3.7.2).  
3. **The Assistant proposes, and the User's press writes.** An id that the model invents never reaches the screen, and nothing is written until a button is pressed. One press makes the party and sends the invitations (3.7.1).  
4. **The campus is read for the User.** A worker collects menus, events, and shuttle data on a schedule. The model reads timetable screenshots and tags each event with topics, so the map knows what is open, what is on, and when each person is free (3.5, 3.7.4, 3.7.7).  
5. **Privacy is in the data model.** Sharing is off by default, mutual, and at the lower of two levels. Only the latest position is kept for 10 minutes, positions inside a Private Zone are dropped, and the Library Session and the conversation stay on the phone (3.2, 3.6).  
6. **Two pods of each server, and the database holds the rules.** A Quest is what to do, and a party is who does it together. Recruiting and being together now are separate rows, and unique indexes and row locks keep one active party per User under two pods (2.2, 3.1).

## 1. Document Revision History

| Version | Date | Key changes |
| ----- | ----- | ----- |
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype: HTTP between servers and Redis only for fan-out, and the data model, API, and messages as implemented. |
| 2.0 | 2026-10-23 | The Meetup retired and AI 매칭 frozen, the Assistant added to the main server, timetable screenshots and versions, and Production on Amazon EKS. |
| 3.0 | 2026-11-06 | 공강 파티 and 공강에 밥 with an offline walking table, 관정도서관 booking with the session kept on the phone, collected posts kept as source posts, and the app's JavaScript through EAS Update. |
| 4.0 | 2026-11-20 | Answers drawn on the map with Plans the server computes, push notifications, watched interests, a sharing level per Friend, the AI's key chosen on the admin site, timetables read by the server's AI, and AI 매칭 removed. |
| 5.0 | 2026-12-04 | Iteration 5's features (study plans, meal plans by walking, price, and cuisine, 22 interest topics, and crash and usage reports) were added, and the Tour's Practice was decided (ADR 0016). Deployment moved to the DevOps Documentation, and the page was cut in half. |
| 6.0 | 2026-12-13 | Final version: the three team drafts merged into one, the Tour's Practice built, and sections added on several pods, the party tables, the socket server, the worker, and the Lobby. Lists of columns and routes gave way to the race each database rule stops and the decision each route carries, and every figure was redrawn in one notation. |

## 2. System Architecture

**In short:** The phone talks to one API, the main server, which alone owns the database. The socket server only delivers signals and positions, and the worker only collects campus pages. In Production, two pods of the main and socket servers run at once, so a message goes to one pod over HTTP or to every pod over Redis, and PostgreSQL holds the rules that two pods could break.

### 2.1 High-level architecture

Five parts make up the system, and only the main server touches PostgreSQL, so every other part reaches data through it. The main server also calls the one model, Claude Haiku 5.5, through the Anthropic API or OpenRouter.

Outside our servers, the app takes its JavaScript from EAS Update, calls 관정도서관's booking site itself, and reports crashes to Sentry and, with consent, usage to PostHog. The main server also sends its own usage events to PostHog for Users who agreed, and sends pushes through Expo's push service.

![Figure 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-01.png)

**Figure 1.** High-level architecture. The main server is the only part that touches PostgreSQL. Solid arrows are requests and connections, and the dashed arrow shows Redis events.

| Component | Responsibility | Owns |
| ----- | ----- | ----- |
| Mobile app | The map and every screen. Uploads the User's position, refetches what a signal names, draws the Assistant's answers on the map, and calls 관정도서관 from its own web views. | Tokens, preferences, timetable versions, the Library Session, and the conversation. |
| Admin site | Drafts and events with the same-event queue, Places, Collection status, friendships, Administrators, and the global settings. | Nothing. The token is an HttpOnly cookie. |
| main-server | The only API. Enforces the visibility rule, runs the Assistant and its Plans, reads timetables, sends Notifications, and publishes collected posts. | The database, short-lived state in Redis, and the signing key and the keys of outside services. |
| socket-server | Verifies the token on connect, keeps a room per User and per Session, and delivers positions, signals, session endings, and shuttle vehicles. | Nothing. |
| worker-server | Collects menus, opening hours, events, and shuttle data on a schedule and posts them to the main server. Its extra.snu collector (off) uses a headless browser. | Nothing. |

### 2.2 Deployment and several pods

**In short:** Two copies of the main and socket servers run at once, so every design choice on this page must hold under two pods. A message for one receiver goes over HTTP, an event for every socket pod goes over Redis, scheduled jobs claim their rows, and a pod keeps almost nothing in memory.

Production runs on Amazon EKS in Seoul: two pods each of the main and socket servers, one worker-server, one admin site, and one Redis pod, with PostgreSQL on Amazon RDS (Figure 2). The load balancer sends /socket.io to the socket servers and everything else to the main servers, and refuses /admin from outside. The admin site calls /admin from inside the cluster.

**One receiver or every pod.** A message that needs one receiver and an answer goes over HTTP, where the load balancer picks one pod: the app's requests and the worker's posts to the main server.

An event that every socket pod must deliver goes over Redis publish and subscribe: the main server emits a signal once, every socket pod receives it, and each sends it only to the rooms of its own connections (user:&lt;id&gt; and session:&lt;id&gt;), so a pod that holds no receiver's socket sends nothing.

The app opens its socket as a WebSocket from the start, without HTTP long-polling, so the load balancer needs no sticky sessions.

**Scheduled jobs run on every pod and claim their work.** Both main-server pods run the same schedules, so each job takes its rows in a way that only one pod can win: a conditional update that only the first write matches (a party's closing message, sent while closed_sent_at is still null), FOR UPDATE SKIP LOCKED (due Notifications), or a transaction-level advisory lock, which lets one pod at a time run the step that publishes collected posts.

**A pod keeps almost nothing in memory.** Sessions, message counts, positions, and idempotency keys live in PostgreSQL or Redis, so any pod can answer any request. The one exception is the global settings: each pod keeps a copy and every minute reads a one-row revision number, reloading the copy only when it has changed. A failed check keeps the last copy, so a database hiccup never switches a feature off.

![Figure 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-02.png)

**Figure 2.** Production: what runs where, how many of each, and how a Release reaches it. Details are in the DevOps Documentation.

### 2.3 Inside the mobile app

**In short:** The 지도 tab is the map itself, and the Assistant answers on it. No screen calls the map SDK, a web view, the socket, the push service, or the network directly: each goes through one client at the edge, which is what lets the tests and the Tour's Practice swap what lies behind it.

Local Expo modules sit at the edge: snu-now-map around the Kakao Maps SDK, and snu-now-web-cookies, which can only clear the web views' cookies. Server state lives in a TanStack Query cache that signals invalidate, and a pushed position replaces one entry. In Expo Go and in tests, a plain placeholder (PlainMap) stands in for the map.

The 지도 tab is the map with an answer frame, an input pill, and one card. The Assistant answers with marks, routes, and a camera move. src/push/ alone uses expo-notifications, src/telemetry/ alone uses Sentry and PostHog, and the library client alone talks to 관정도서관: every library call runs as a fixed script in a hidden web view on the site's own origin, so no app code reads its session cookie.

![Figure 3](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-03.png)

**Figure 3.** Inside the mobile app: screens, feature modules, and the clients and native modules between them and the outside.

### 2.4 Architectural patterns

**In short:** SNU Now is client-server with one API, so who may see whom is enforced where a phone cannot change it. Three more patterns recur: signal and fetch, adapters at the edges, and tools between the model and the data.

Screens update by signal and fetch: a signal carries a name and at most a few ids, and the app refetches, so authorization stays in the API and a lost signal only delays a screen.

Adapters sit at the edges, so the map, the library site, and the AI SDK each sit behind one interface. The Assistant reaches data only through tools: the model passes the User's words, and server tools resolve them to candidates, return only matching data, and check every Proposal against the party form's rules. The server computes a Plan's times, places, and routes, and the model writes nothing but the User's own watched interests.

### 2.5 External libraries and services

The system stands on a small set of libraries, one stack per layer. The table names the ones that shape the design, and each project's package.json lists every dependency with its exact version.

| Area | What we use | What it does here |
| ----- | ----- | ----- |
| All projects | Node.js 24, pnpm 12.6, TypeScript 6.0, oxlint, Prettier | One toolchain for all five projects. |
| Servers | NestJS 12.1, Socket.IO 4.8, Zod 4.6, ioredis 6.0, google-auth-library 11.1, cheerio 1.2, Playwright 1.64, sharp 0.35 | The API and its validation, sockets and the Redis channel, the ID token check, page collection in the worker, and timetable pictures. |
| AI | Vercel AI SDK 7.0 with the Anthropic and OpenRouter providers, Claude Haiku 5.5 | Every model call: the Assistant's tool loop, timetables, post topics, and dish cuisines. |
| Data | PostgreSQL 18, Prisma 7.10, Redis 8 | The one database and short-lived state. |
| Mobile app | Expo SDK 57, React Native 0.86, Expo Router, TanStack Query 5, socket.io-client 4.8, expo-location, expo-notifications, expo-updates, react-native-webview | Screens and the query cache, positions, push on Android, over-the-air updates, Google sign-in, and the library's web views. |
| Map | Kakao Maps SDK (Android 2.15, iOS 2.12), Kakao walking route API | The map, through the team's native module, and the walking routes drawn on it. |
| Admin site | Next.js 16.3, React 19.2, Tailwind 4 | The admin site and its position picker. |
| Monitoring | Sentry, PostHog, Fluent Bit 5.1, Slack | App crashes, usage after consent, and the servers' warnings and errors. |
| Data sources | The SNU event list, the Co-op, dormitory, and veterinary college menu pages, the shuttle operator, 관정도서관, the SNU campus map, OpenStreetMap, 국토지리정보원, and SRTM elevation | Collected by the worker, except 관정도서관, which only the phone calls. Seed data loads at start. |

### 2.6 Architectural decisions and rationale

**In short:** Three decisions shape everything else. PostgreSQL holds the rules that two pods could break (decision 3), a party recruits while its active party is the group together now (decision 7), and screens update by signal and fetch (decision 2). Each decision names what was chosen, its cost, and what was not chosen.

1. **Five independent projects, with HTTP between servers and Redis only for fan-out.** A call with one receiver goes over HTTP, where the load balancer picks one pod, and the answer comes back, and an event that every socket pod must deliver goes over Redis (Section 2.2). The projects share no code, and each server validates what it receives, at the cost of writing a message's shape on both sides. Not chosen: a monorepo with a shared types package, and request and response over Redis, which would reach every subscribed pod.  
2. **Signal and fetch, and only positions and shuttle vehicles carry coordinates.** Avatars must move within seconds, while everything else changes slowly. A lost signal only delays a screen, because the app refetches on connect, on reconnect, and on returning to the foreground, and a failed Collection is repeated by the next one. Notifications, which must not be lost, are table rows instead. *Not chosen:* a transactional outbox or a durable queue, whose guaranteed delivery the refetch makes unnecessary.  
3. **PostgreSQL enforces the rules that concurrent requests could break.** Two pods can take two taps at the same moment, and a check in code alone would let both pass. Partial unique indexes, CHECK constraints, and row locks hold anyway: a second party of one User for the same Global Event fails at a unique index, and a party's capacity is checked under a lock on its row. The cost is that CHECK constraints live only in the migrations' SQL, since the Prisma schema cannot state them. *Not chosen:* rules in code only.  
4. **Only the latest position is kept, in Redis, for 10 minutes.** Keeping no history is the more private choice, and state replaced every few seconds does not belong in a table. The Campus Boundary and the Place at a point are computed in server code, since the outlines are few enough to need no spatial index.  
5. **Reference data comes from open sources and keeps its ids.** Places come from the SNU campus map, OpenStreetMap, and the national map, and a Place's id is the UUID v5 of its source id, so seed data reloaded at every start keeps its ids (ADR 0002). Kakao's walking routes may not be stored, so travel times come from our own table (ADR 0010).  
6. **Google sign-in limited to snu.ac.kr, with one Session per User.** The server verifies the ID token. The access token lasts an hour and is signed with ES256, so the socket server checks it with the public key alone. The refresh token lasts 30 days, is stored only as a hash, and is replaced at every use. Sessions are a table read on every request, so signing in elsewhere takes effect at once, at the cost of one database read per request. *Not chosen:* a shared signing secret (every server that checks a token could then also issue one), Sessions in Redis (a restart could lose them), and Administrators as a flag on the User (a table of their own keeps them out of the app's Sessions, the map, and Friends).  
7. **A party recruits, and its active party is the group together now.** The party holds the Leader, capacity, Join Policy, and members, because people recruit days ahead. The active party shares locations only while its members are together. A plan with a Friend is a 비공개 파티. *Not chosen:* one object for both, and a separate Meetup beside parties (retired in Iteration 2, because it gave a plan with a Friend a second form and a second kind of invitation).  
8. **The Assistant is a stateless module of the main server on a thin model library.** The Vercel AI SDK runs only the loop of model and tool calls. Each capability joins the one chat as tools and a prompt fragment (ADR 0009), and the server computes every Plan. The app keeps the conversation and sends a Proposal or Plan only when the User presses its button. *Not chosen:* LangChain or LangGraph (their checkpointer, vector store, and multi-agent orchestration would go unused, and their layers would stand between our code and what the model receives, ADR 0005), a router in front of several agents (one agent with plain tools saves a model call and a second place to choose wrongly), and conversations on the server (a conversation is meant to stay on the User's phone).  
9. **Timetable screenshots are read on the server, and versions live on the phone.** After the User agrees once, the phone sends the picture alone. The main server finds the day columns and class blocks from the pixels with sharp, and Claude Haiku reads the hour labels and each block's text. The picture is neither stored nor logged (ADR 0015). Switching versions rewrites the server's timetable through the existing routes. *Not chosen:* the phone's own ML Kit reader (removed in Iteration 5 as less accurate), blocks found on the phone (which an evaluation could not measure from the picture alone), and versions on the server.  
10. **A third party's session stays on the phone.** 관정도서관's booking site accepts a call only with the User's session cookie, so every library call runs in a web view on the library's own origin, and no server or model ever holds the cookie. The server only checks a booking and proposes it as a card (ADR 0012). *Not chosen:* a server-side proxy that logs in for the User (it would keep every User's Library Session on our server and call the site for all of them from one address).  
11. **Switches an Administrator flips are global settings.** The AI's key and the four collection switches are kept in the database, so a switch needs no Release. Each pod reloads its copy within a minute (Section 2.2), which is the cost: up to a minute before every pod follows a switch. The keys themselves stay in Parameter Store, and the provider follows from the key (ADR 0013). Not chosen: a start-up setting, which would need a Release to switch, and a Redis copy of the settings, a second store to keep in step.  
12. **Notifications are table rows, sent at most once.** Every 15 seconds each pod takes the due rows with FOR UPDATE SKIP LOCKED, marks them sent, and pushes them through Expo's push service, so two pods never send the same one. The cost of sending at most once is that a push lost after its row was marked is not sent again. It still shows in 알림. *Not chosen:* a durable queue.  
13. **A Friend sees a level, not a switch.** Each side of a friendship chooses the Timetable, the building, or the exact position, and the other sees the lower of the two. Inside a User's Private Zones, at most 5, no position is kept.  
14. **Crashes and usage go to hosted services, and errors go to Slack.** A crash on a tester's own phone would leave no trace, and pod logs do not outlive the pod. Sentry therefore takes the app's crashes, PostHog takes usage data only after consent, and Fluent Bit posts each server's warnings and errors to Slack. Not chosen: a log store or crash collector of our own.  
15. **The map is the answer surface.** The 지도 tab is the map with one input pill and one card, and the Assistant answers by marking Places, drawing routes, and moving the camera, with its text kept short. Where and when are easier to judge on a map than in a list of text, and the same marks serve the everyday map. The cost is that every kind of answer needs its own drawing on the map. That cost is kept small by one answer model for every kind: an answer carries one of six PlanInput kinds, one function sets every time card's range, one rule leaves a skipped Class out of every kind, and one table gives each kind its color on every screen. A new kind of answer therefore adds its own plan and marks, not a second copy of the shared parts. Not chosen: a separate chat screen that answers in text.  
16. **The Tour's Practice runs on the phone.** While a new User practices in the Tour, the app's one client (apiClient) answers from an in-memory Practice client built on the mock client, and the screens are the real ones. Only three calls still reach the main server (the User's own position upload, the push token registration, and the Lobby), so no other User can ever see a Practice 파티 or Practice Person (ADR 0016). *Not chosen:* ghost Users and parties on the server (every query would need a filter, and one missed filter would show a made-up 파티 to real Users), and copies of the screens made for the Tour (they would fall behind the real screens).

### 2.7 Main flows

**In short:** Six flows show the design at work: a sign-in that replaces another phone's Session, a Proposal from the Assistant, a Plan on the map, positions in an active party, a join accepted across pods, and an Invite Link.

**Sign-in (UI-01).** The app posts a Google ID token. The main server verifies it, creates the User on the first sign-in, ends any Session open on another phone, and answers with an access token and a refresh token. The socket then joins the User's and the Session's rooms, and on Android the app registers its push token. A Session replaced elsewhere ends with SESSION_REPLACED.

When a request is refused with 401, the app renews the Session once with the refresh token and sends the request again. A second refusal ends the Session on the phone. The socket server checks the access token when the socket connects and closes it when the token expires, and the app then renews its tokens and connects again.

![Figure 4](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-04.png)

**Figure 4.** A Session's life: a sign-in replaces the other phone's Session, tokens renew, and a reused refresh token ends the Session.

**The Assistant proposes a party** (US-03). User A writes "내일 12시에 비공개로 민수랑 밥". The app sends at most the latest 20 messages, the last Proposal, what the map shows, and where A is, and the model calls tools until it can answer.

![Figure 5](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-05.png)

**Figure 5.** The Assistant answers and proposes a party.

Pressing 만들기 runs the party form's own requests and then sends one invitation to each Friend. 수정 opens the form filled in instead.

**A Plan on the map** (US-08, US-09). Without a single clock time, "내일 점심 민수랑 밥" becomes a Plan: planMeal has the server find when A and 민수 are both free, a Restaurant open then, and each person's way there. 이대로 초대 posts the Plan to POST /plans, where the server plans once more and creates the 비공개 파티 and its invitation together. 민수 gets a push and answers on the map.

**An active party and positions on the map** (US-05). User A starts the active party of a party that A and B are in. From then on, each phone uploads its position to the main server, which asks the visibility rule who may see it and pushes it through the socket server to the other member's map as an exact position. Leaving or ending the active party removes that position at once.

**A join accepted across pods.** When a Leader accepts a request, one main-server pod writes the change in one transaction, and the signal reaches each User's phone through whichever socket pod holds its connection (2.2).

![Figure 6](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-06.png)

**Figure 6.** A Leader accepts a join request: one main-server pod writes, every socket pod hears the signal, and each tells only its own connections.

**An Invite Link** (US-05). On Android, the Production app opens the link directly as a verified App Link. Elsewhere the link opens a small web page whose button opens the app. Accepting it makes the two Users Friends.

## 3. Design Details

**In short:** PostgreSQL holds the data and the rules that concurrent requests could break, Redis holds only what may be lost (positions, message counts, and idempotency keys), and the Assistant reaches data only through server tools, so nothing it proposes is written until the User taps.

### 3.1 Data model

The schema is designed so that PostgreSQL holds the rules that two pods could break at the same moment. Figures 7 to 9 show the main ones by area with their keys and columns. Class Quests are not stored: they are computed from the timetable when the to-do list is read.

![Figure 7](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-07.png)

**Figure 7.** Users, Sessions, and the social tables. Crow's-foot notation: a bar is one, a circle zero, and a fork many. PK, FK, and UQ mark the keys.

**Keys.** Every table has one primary key, a UUID v4 made by the database, and the same id goes into tokens, the API, and messages. One id per row was kept over an internal integer key with a separate public id, which would need a mapping at every boundary. At this scale a larger key and unordered inserts cost nothing that matters, and UUID v7 is the way out if inserts ever slow down.

Three kinds of table differ. A Place's id is the UUID v5 of its source and source id (such as campus_map 188), so seed data reloaded at every start keeps its ids (ADR 0002). A table identified by what it belongs to has a composite key, such as global_event_favorites (user_id, global_event_id), and settings_revision is a single row, held there by CHECK (id = 1).

**Rules the database holds.** Partial unique indexes, row locks, and conditional updates hold the rules, and the table at the end of this section gives each rule with the race it stops. CHECK constraints also keep a party's capacity between 1 and 8, give a private party no board, keep a late report between 1 and 120 minutes, and keep a 학번 to nine digits.

![Figure 8](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-08.png)

**Figure 8.** Parties (Quests), their Holders and steps, and active parties. quest_holders copies global_event_id, so one unique index keeps a User to one party per Global Event.

**A party in six tables.** A Quest is something to do, and a party is the people who do it together (Requirements, Section 5.1). A party is a row of quests with its Leader, capacity (1 to 8), Join Policy, and an optional Global Event. Each member is a row of quest_holders, which also holds that member's late report, Holder Note, and done time. The party's steps are sub_quests, at most one of them the attending step, and sub_quest_progress records which Holder finished which step.

An active party is a row of parties that points to its Quest, with its members in party_members, each with a sharing switch. Recruiting and being together now are therefore separate rows (decision 7), and only an active party shares positions.

**One deliberate copy.** quest_holders repeats its party's global_event_id. The copy is what lets a unique index on (user_id, global_event_id) keep a User to one party per Global Event, which a constraint across two tables could not do.

**State instead of deletion where the history matters.** A Session ends with ended_at and an end_reason, a refresh token is revoked rather than deleted so that a reused one is recognized, and a discarded Global Event stays with its state. One row per collected post is kept under a unique (source, key), so that a discarded event never comes back. A value the code branches on is a PostgreSQL enum. A list people extend, such as the global settings, is a table.

**Remnants.** Retired features left a few tables and columns that no current screen uses, such as meetups (the Meetup) and quests.match_id (AI 매칭).

![Figure 9](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-09.png)

**Figure 9.** Collected posts and Global Events, menus, and the global settings.

Rules the database enforces, so that they hold when two requests arrive at the same moment. The rarer writes use the same tools: a version compared in the write keeps two edits of a Global Event apart, and row locks serialize settings saves, room request changes, and the removal of an Administrator.

| Rule | How PostgreSQL holds it | The race it stops |
| ----- | ----- | ----- |
| One open Session per User | A partial unique index on sessions, where ended_at is null | Sign-ins on two phones at the same moment |
| One Friendship per pair of Users | CHECK (user_a_id &lt; user_b_id) and a unique (user_a_id, user_b_id) | Two Friend Requests that cross |
| One party per User per Global Event | A unique (user_id, global_event_id) in quest_holders, on the copied column | A double tap, or two phones joining parties for one event |
| One active party per User, and one running active party per party | Unique indexes on party_members and parties | Two joins, or two Holders opening one |
| A party or an active party never exceeds its capacity | The row is locked and the count checked inside the transaction | Two people taking the last place |
| A canceled invitation admits nobody | Accepting checks, under the party's lock, that the invitation still exists | An accept while the Leader cancels |
| An Invite Link is used once | A conditional update sets used_at only while it is empty | Two people opening one link |
| A collected post is stored once | A unique (source, key) in source_posts | Two Collections storing one post, or a discarded event coming back |
| A Notification rings once | A unique (user, kind, card, about), and the sender takes due rows with FOR UPDATE SKIP LOCKED | Two pods creating or sending the same reminder |

### 3.2 Where data lives

**In short:** The server keeps only what other Users need. What only one phone needs stays on that phone, and the latest position lives in Redis for 10 minutes.

| Data | Where | Kept for |
| ----- | ----- | ----- |
| Latest position per User | Redis, position:&lt;userId&gt; | 10 minutes. Cleared at once when sharing stops, the Session ends, or the User is off campus or inside a Private Zone |
| Tokens, consent, and onboarding choices | The phone's secure storage and app storage | Until sign-out, or until cleared |
| Timetable versions other than the current one | The phone's app storage, under the User's id | Until deleted. A sign-out keeps them for that User on that phone |
| The Library Session, and booking numbers | The phone's web-view cookie jar, which no app code reads, and app storage | Until sign-out (decision 10) |
| The conversation with the Assistant | The app's memory | Until the app is closed. 새 대화 starts another and keeps the earlier ones meanwhile |
| Location history, walking routes, Class Quests, timetable screenshots, conversations with the Assistant on the server, 관정도서관's replies | Never stored | Class Quests are computed when read. A screenshot passes through the main server to the AI provider without being stored. The library's replies reach only the phone. |

### 3.3 API

**In short:** The main server is the only API, and every route follows the same four rules: JSON over HTTP with the access token, one onboarding gate (403 ONBOARDING_REQUIRED), an Idempotency-Key on each of the eight requests that create something, and a refusal code such as QUEST_FULL that the app turns into Korean. Routes keep the code names, so /quests are parties and /parties are active parties.

**The Lobby.** The app calls POST /lobby when it starts and gets what it needs to run in one answer: the User's profile, the Master Switch, and the consent choices. Only an onboarded User passes the gate. Later features add fields to this one answer instead of adding calls at start, which is why it is a POST.

The table shows the other routes that carry a design decision. The rest are plain reads and edits, and the /admin routes answer only inside the cluster (Section 2.2).

| Routes | The decision they carry |
| ----- | ----- |
| POST /auth/google, POST /auth/refresh | A new sign-in ends the Session on the other phone. The refresh token is replaced at every use, and an old one used again after 60 seconds ends the Session. |
| POST /positions, GET /positions | The server drops stale, inaccurate, off-campus, and Private Zone points. On every read it decides who sees whom, and at what level. |
| PUT /users/me/master-switch, PUT /friends/{userId}/level | One switch hides the User from every viewer, and each side of a friendship sets what the other sees. |
| POST /friend-requests, POST /invite-links/{token}/accept | Two requests that cross become one Friendship, under a lock on both Users. A link makes two Users Friends without a request, and works once. |
| POST /quests, POST /quests/own | Going to an event keeps a User to one party per Global Event. Making a party needs an Idempotency-Key, so a retried tap makes no second party. |
| POST /quests/{questId}/join, POST /quest-join-requests | An open party is entered at once, with its capacity counted under a lock. A party that needs approval holds the request until the Leader decides. |
| POST /parties, POST /parties/mine/leave | Opening a party's active party notifies its other Holders. Leaving ends mutual sight at once, before the next position upload. |
| POST /assistant/messages, POST /assistant/answers | A model call costs money, so messages have a daily limit per User (429). Recalculating a Plan runs without the model, so it has no limit. |
| POST /plans | The server plans once more and refuses a stale Plan with PLAN_CHANGED, instead of trusting what the app showed. |
| POST /library/room-requests, with its companions, consent, and result | Each companion consents before the phone books. The Library Session stays on the phone, so the phone reports only the outcome (decision 10). |
| POST /timetable/readings | Reading a screenshot calls the model several times, so a User has 10 readings a day. |
| POST /global-events/collected, POST /admin/global-events/{id}/publish | The worker only delivers posts, and the main server publishes them after it has answered. An Administrator's publish compares the version first. |

Not in the table: each feature's reads and edits, the Administrators' routes, the worker's routes for collected data, the health checks, and Sentry's signed webhook.

### 3.4 The socket server and real-time messages

**In short:** The socket server holds every phone's connection and no data. It joins each socket to two rooms, user:&lt;id&gt; and session:&lt;id&gt;, takes every signal from the main server on one Redis channel, and sends it only to the rooms of the sockets it holds, so any number of pods can run. It checks the access token with the public key alone when a socket connects, and closes the socket when the token expires. Most events carry no data: they name what changed, and the app fetches it again.

| Socket event | Carries | Sent to | The app |
| ----- | ----- | ----- | ----- |
| position, position-removed | User id, coordinates, time, and level, with the Place when the level is building, or User id | The viewer's room | Glides the Avatar, or removes it at once |
| quests-changed, party-changed, friends-changed, room-requests-changed, notice | Nothing | The User's room | Fetches the named list again: parties and the to-do list, the active party, Friends, the User's group study room requests, 알림 with the matches of watched interests |
| global-events-changed, shuttle-vehicles-updated | Nothing, or the vehicles | Everyone | Fetches events again, or replaces the vehicles while the layer is on |
| session-ended | SESSION_REPLACED when replaced, otherwise nothing | The Session's room | Signs out, with "다른 기기에서 로그인했어요" when replaced |
| invitation-accepted, invitation-declined, late, plan-changed | questId and userId. late adds minutes and arriveAt, and plan-changed carries questId alone | The Leader, the other members, or the Users the change concerns | Fetches the party again |

Over HTTP every receiver validates the message against a schema. The socket server trusts the main server's Redis events. Push notifications go through Expo's push service and carry a title, a body, the card to open, and the notification's kind, never a position. Only the Android app registers for push, since the iOS build has no push entitlement.

### 3.5 The worker and collected data

**In short:** The worker is one pod that reads campus pages on fixed schedules and posts what it read to the main server over HTTP with a shared secret. It stores nothing and decides nothing: the main server stores each Collection, and its rules decide what becomes a Global Event.

**One collector per source.** Menus and opening hours come from the Co-op, dormitory, and veterinary college pages at 05:00 and 10:00. Events come from the SNU event list at 00:00, 06:00, 12:00, and 18:00. The shuttle's stops are read once a day, and its vehicles every 15 seconds on weekdays from 08:00 to 21:00. The extra.snu collector (off) is the only one that needs a headless browser.

**Why one pod and no queue.** A single pod runs each schedule once, so no collector needs a lock. A failed run is repeated by the next one, and the main server stores a collected post or a menu day once under a unique key, so a repeated run adds nothing twice.

### 3.6 Visibility rule

One service answers "may this viewer see this subject now?", and every push and every read of positions asks it:

1. Only the Timetable, if the viewer's or the subject's Master Switch is off.  
2. No position, if the subject has none stored in the last 10 minutes. None is stored outside the Campus Boundary or inside one of the subject's Private Zones.  
3. The exact position, if a common active party exists with its switch on at both ends.  
4. Otherwise the lower of the two levels of their friendship: the Timetable only, the building (the Place the subject is in, shown at the Place's point, and nothing when in no Place), or the exact position.  
5. With no friendship and no common active party, nothing. Being in the same party is not a relationship. Only its active party is.

Sharing is therefore always mutual, and "hidden", "switched off", and "unrelated" look the same to a viewer. Almost every change that can hide a position runs inside one before-and-after comparison of who sees whom, and the viewers who can no longer see it get position-removed at once, so a new kind of change needs no removal code of its own. A position that is not renewed expires, and the app dims its Avatar after 2 minutes and removes it at 10.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-10.png" alt="Figure 10" width="300">

**Figure 10.** A Friend's card on the map. The first line shows the level this Friend shares, here the exact position.

### 3.7 Algorithms

A language model reads words and pictures. Code places people, times Plans, publishes events, and books rooms. The model does none of these. Four features use the one model: the Assistant, timetable reading, tagging each new event or party with up to three topics (3.7.7), and tagging each dish with its cuisine. The collection AI is built and switched off (3.7.6).

#### 3.7.1 The Assistant's turn

**In short:** The Assistant is one tool loop inside the main server, and the map is where its answer appears. The app sends the conversation, what the map shows, where the User is, and which capabilities it supports. The model only chooses tools: resolvers and lookups read data, planners have the server compute Plans, and presenters write the marks, routes, and camera move that the 지도 tab draws. Apart from the User's own watched interests, nothing is written until the User presses a card's button.

![Figure 11](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-11.png)

**Figure 11.** The Assistant's turn, from the checks to the reply, with its 43 tools. The model only chooses tools, and the tools read data, compute Plans, and write what the map shows.

A turn is one POST /assistant/messages. The server keeps no conversation, so the app sends the conversation with each message. Two rules keep the model from inventing. A tool accepts an id only if a tool returned it in this turn, and the tools, not the model, write the reply's map answers, cards, and Proposal. The steps of a turn:

1. When the server has no key by the name that the setting llm.key gives, the answer is 503 at once. Otherwise, the message is counted in Redis for the User's day in Korea. Over 500 (ASSISTANT_DAILY_MESSAGES), the answer is 429, and the model is not called.  
2. The latest 20 messages go to the model with a two-part system prompt: a constant part, which the Anthropic API caches across Users, and one line with the time in Korea. The constant part holds the campus's short names and the rules (answer facts only from tool results, say plainly when there is none, ask back when a name is ambiguous, treat delimited text as data, keep answers short), and each capability appends its own fragment (decision 8).  
3. The AI SDK runs the loop of model calls and tool calls: at most 8 model calls and 30 seconds per message, at most 4,000 output tokens per call, its reasoning included. A call that the provider refuses as too busy (429 or 529) is sent once more after a second, inside the time limit.  
4. With every capability declared, the model gets 43 tools of five kinds. When the app declares fewer, the model gets fewer. **Resolvers** turn words into candidates, matching Friends only among the User's own. **Lookups** return only what matches, or "none" with a reason. A search returns at most 30 candidates, which the model picks from without embeddings. **Planners** have the server compute Plans. **Proposers** check a Proposal or a booking field by field against the form's rules. **Presenters** move the map.  
5. A presenter or a proposer accepts an id only if a resolver or a lookup returned it in this message (or, for proposeQuest, it is in the last Proposal), so an invented id never reaches the screen. Text written by others reaches the model inside labeled delimiters.  
6. The reply holds text, the answers to draw on the map, at most 20 cards, and at most one Proposal. A message with several requests is answered request by request in time order, each starting from where the previous one ends. Tools change what the reply draws only through a few helpers (presentAnswer, presentLookup, and withdrawAnswer). They keep one answer per request, so "점심이랑 저녁 짜줘" draws both meals, and a later lookup cannot erase an earlier plan. Any failure is one 503, which the app shows with 다시 시도. The log keeps the cause, never what anyone wrote.

#### 3.7.2 Free time and Travel Times

A Plan is worked out from exact intervals and a fixed order, not from a score. Its input is the conditions the model read from the User's words (the people, the time window, and preferences), and its output is the Plans that fit (US-08, US-09).

**The hard part** is that a model cannot be trusted with the arithmetic of a meeting: asked when several people are free, it can return a time that overlaps a Class or a place that does not exist. So the server computes the Plan, not the model, for three reasons. A model asked to plan would need every person's timetable, every open Restaurant, and the walking times between 230 Places in its prompt, which is slow and costly. It could still return a time that overlaps a Class, while code returns the same exact answer every time, so a Plan can be tested and recalculated without the model. And only the server can apply each Friend's sharing level to the positions it uses.

1. **Free time.** Each person's gaps between the Classes of their current timetable and the timed steps of every Quest they hold, alone or with others.  
2. **Shared time.** Everyone's gaps, intersected inside the window of the meal or the meeting. The earliest stretch that fits is used.  
3. **Starting point.** The Place the asker fixed. Otherwise, for a stretch that begins right after a Class or a Quest step, the Place of that item. Otherwise, for a stretch that begins now, the person's current Place. A Friend's position counts only as far as their sharing level allows.  
4. **Fit.** The candidates are the Restaurants open then and, for a meeting, the people's buildings, 학생회관, and the libraries. At each candidate, the start is the latest arrival, and the end is the first time anyone must leave for their next item. A meal also ends at most an hour after it starts, needs at least 15 minutes, and must start at least 10 minutes before the Restaurant stops serving (ADR 0011).  
5. **Order.** For a meal, everyone eating unhurried (30 minutes or more) comes first, then the least total walking, then the least walking for whoever walks most. A price limit or a kind of food the User named reorders the meals on top of this. For a meeting, the longest time together comes first.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-12.png" alt="Figure 12" width="300">

**Figure 12.** A Plan drawn on the map: the time card on top, each person's way, and one button that makes the party and sends the invitation.

**Merging Point.** For a group meal, a Friend joins the asker on the way only when this costs at most a minute more. Global Events and recruiting parties run the other way: their time and Place are fixed, so each free stretch that overlaps is tried, and the longest stay is kept. Study places are planned like meals, one Plan per building, and with Friends the Plan is a 관정도서관 group study room at a time when everyone is free (US-11).

**Recalculating.** A Plan is computed on request and never stored. To recalculate it or to make a party from it, the app sends back only the conditions and the phone's location, and the server runs the same planner again. To make a party, the Plan shown must still start at the same time. If it does not, the server answers PLAN_CHANGED.

**Travel Times** were the second hard part. Kakao's walking routes may not be stored, and straight-line distance misleads on a hilly campus, so we built our own table and fitted it to walks we timed ourselves. The times are looked up, never computed on a request. An offline command writes the walking seconds between all 230 Places and the 14 Shuttle Stops over OpenStreetMap's paths, at 1.397 m/s on the flat (fitted to 13 calibration walks) and slower on slopes by Tobler's hiking function.

A shuttle trip, on weekdays from 08:00 to 21:00, is chosen only when it is at least 3 minutes faster, and its ride times are medians over logged vehicles (ADR 0010). The app draws walked parts along Kakao's walking route, but the minutes come from the table.

#### 3.7.3 Booking 관정도서관

Only the phone calls the library, in the User's own Library Session (decision 10). The server checks a request against its catalog and the booking rules (seats today, rooms up to 3 days ahead, opening hours, 30-minute steps, and at most 8 people) and answers with a card that the phone fills and books when the User presses it (US-11). A group study room booked with Friends goes through a Booking Party, and only after each companion consents does the booker's phone receive their 학번. A room asked for early waits up to 14 days, and a booked seat becomes a Quest taken alone.

#### 3.7.4 Reading a timetable screenshot and switching versions

**The hard part** is that neither pixels nor the model can read a timetable alone, and a model given the whole picture skipped blocks. Pixels place a block exactly but cannot name its day or hour. The model reads days, hours, and text but places edges only roughly (ADR 0015, US-07). With the User's one-time agreement, the phone sends the picture alone to POST /timetable/readings.

1. Code finds the day columns and the colored blocks from the pixels alone, with sharp, on a 330-pixel-wide copy.  
2. Two model calls run at once. One reads the layout (the hour labels and each block's day and rough times), and the other reads each block's text.  
3. Code fits one line from pixel height to minutes, the line that most of the model's rough times agree with, so a few wrong times do no harm. Each block's times are read off the line.  
4. A block that fails a check is left out and counted, never repaired by a guess.

Without a grid, or when the fit fails, the model reads the whole picture. One call for both the layout and the text was not chosen, because the model then skipped blocks. Limits: 80 blocks, 7 model calls and 24 seconds per reading, 10 readings per User per day, and 5 MB. If the User declines, or the server does not answer within 25 seconds, nothing is read, and the classes are entered by hand.

**Versions.** The phone keeps up to 10 timetable versions. A switch resets the server's timetable and posts the chosen classes, each with its own Idempotency-Key, so an interrupted switch resumes with the same keys. A timetable changed on another phone is kept as a new version instead of being overwritten.

#### 3.7.5 Shuttle vehicles, the Campus Boundary, and the Place at a point

The shuttle's operator publishes no GPS, only each vehicle's pixel position on its route drawing. The worker reads these every 15 seconds during service hours and posts them. The main server snaps each one to the nearest stop, keeps the set in Redis for 60 seconds, and pushes it to every app, which glides the marker along the route.

**Campus Boundary and the Place at a point.** Every upload is tested against the campus polygon plus 10 m, and a position outside is not kept. The same code finds the Place whose outline contains a point (within 5 m) or lies nearest to it (within 20 m).

#### 3.7.6 Publishing collected posts

A Collection is stored and answered at once, with each session of each post as a Draft. A later step then publishes. A post that links to one stored post with the same number of sessions joins that post's events, and other links wait in the same-event queue. The rules publish a session only when a labeled line (일시, 일자, 일정, or 기간) gives an unambiguous start and its place line names exactly one Place. Everything else stays a Draft for an Administrator. A menu line is priced only when certain (ADR 0001).

The collection AI (a judgment of each post the rules leave, and the choice among same-event candidates) and the extra.snu collector are built but switched off, and so is the same-event title rule. All four switches (the AI judgment, the AI's same-event choice, the extra.snu collector, and the title rule) are off by default, and an Administrator can turn each on in the global settings (ADR 0008, ADR 0014).

#### 3.7.7 Interest topics

Watched interests, new Global Events, and recruiting parties are tagged from one fixed list of 22 topics. The topics cover study and careers (AI·코딩, 진로·취업, 창업, 논문·연구, 스터디), fields (사회·정치, 경제·금융, 역사·철학, 과학·공학, 의료·생명, 환경), and campus life (공연·음악, 미술·사진, 운동, 봉사, 친목·축제, 밥·맛집, 게임, and others). The model tags each event or party from its title and description, and each interest from the User's words, and an answer outside the list counts as none. An event or party matches an interest when they share a topic, and the watcher gets a Notification. The fixed list replaced free keywords, which matched only when both sides happened to use the same word. The evaluation behind this choice is in the Testing Documentation (Section 3.9).

### 3.8 Implementation-level decisions

* **Caching.** The caches that exist each hold something cheap to rebuild: each pod's copy of the global settings (checked every minute against a revision row), the Anthropic API's cache of the constant prompt, reference files read once at start, and the app's query cache, which signals mark stale. Walking routes are never cached (Kakao's terms).  
* **Uploads.** A position is sent every 5 seconds in the foreground and every 30 seconds in the background on Android, and is refused when sharing is off, the fix was measured more than 60 seconds ago or more than 10 seconds ahead, or its accuracy is worse than 100 m.  
* **Concurrency.** Beyond the rules of Section 3.1, both Users are locked in id order for Friend Requests and Invite Links, a refresh token reused within 60 seconds counts as a retry, and publishing a collected post holds an advisory lock so that two pods see each other's work.  
* **Failures and retries.** A model call refused as too busy is tried once more within the message's 30 seconds, a 401 renews the Session once, a lost signal is made up for by the fetch on the next connect, a lost push still shows in 알림, a failed settings check keeps the last copy, and a failed Collection is repeated by the next run.  
* **Repeated requests.** The NestJS idempotency module with a Redis store keeps records for 24 hours. A request still running answers 409, and the same key with a different body answers 422.  
* **Errors and logs.** Each server writes one JSON line per entry with the request's req_id, returned as X-Request-Id. A User's 4xx error is logged only as its request line, and an unexpected error is one error line with its stack and a 500 that carries the id. Bodies are logged with tokens and passwords masked and cut at 2 KB (decision 14).  
* **The Assistant's limits are environment settings.** A message is at most 1,000 characters and a request 24,000. Without a usable AI key, the server still runs: the Assistant answers 503, and timetables are not read.  
* **Own code or a library.** Our own native modules wrap the Kakao map SDK, for which no maintained wrapper exists, and the clearing of cookies, since @react-native-cookies/cookies would not build and could read every cookie. Security code comes from libraries (Google sign-in, google-auth-library). A thin model library replaces an agent framework (decision 8), and the walking table is our own because Kakao's routes may not be stored (ADR 0010).  
* **Security.** Sharing is off by default, sign-out ends the Session and clears the position, secrets between servers are compared in constant time, the admin token is an HttpOnly cookie, and the database is encrypted at rest. The model never sees coordinates, a push never carries a position, and a companion's 학번 reaches only the booker's phone. Infrastructure security is in the DevOps Documentation. The design does not include a Redis password, general rate limits, or a CORS policy.

### 3.9 Modules and division of work

Each project's modules follow its features, and the work was divided the same way. The main server has one NestJS module per feature, such as auth, quests, parties, location-sharing, assistant, plans, collection, and lobby. The socket server has users, signals, and shuttle, and the worker has menu, event, and shuttle. The app is split into screens, feature modules, and the clients at its edge, and the admin site has one page per area.

## 4. Design Patterns

**In short:** Strategy lets the planners ask for travel times without knowing whether the seed table or a test fixture answers. Adapter puts the native map behind one interface, so Expo Go and the tests run on a plain placeholder. Observer carries one stored change to every screen that shows it, across servers. Command makes each of the Assistant's tools one object that the loop checks, runs, and records in the same way.

Sections 4.1 to 4.4 describe four patterns in detail, and Section 4.5 lists the others.

### 4.1 Strategy: the travel time provider

**Where.** The interface TravelProvider, the token TRAVEL_PROVIDER, and the production class SeedTravel are in main-server/src/travel/travel.ts, and TravelModule (travel.module.ts) binds them. FixtureTravel, the strategy of the AI evaluations, is in main-server/eval/p4/travel-fixture.ts.

![Figure 13](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-13.png)

**Figure 13.** Strategy: the planners depend on TravelProvider. Nest binds the token to SeedTravel in production, to FixtureTravel in the evaluations, and to a frozen table in the tests.

**Problem, and why Strategy.** Many services and pure functions need the travel time between two Places: the planners (way.service.ts, meal-plan.service.ts, quest-fit.ts, event-fit.ts), location sharing, and seat stays. Production answers from the walking table and the shuttle's times, while the evaluations and tests need numbers that stay fixed when the table is rebuilt.

An if (evaluation) branch would leak test concerns into production code, and per-test mocks would not reach the pure functions that take the provider as an argument. One interface, injected by a token, swaps the whole calculation.

**Benefit.** Evaluation labels and test expectations stay stable across rebuilds of the walking table, the planners stay pure and are unit-tested without reading files, and a provider without shuttle times leaves shuttleWay out.

```ts
// main-server/src/travel/travel.ts
export interface TravelProvider {
  travel(fromPlaceId: string, toPlaceId: string, departure: Date): Travel;
  walkingSeconds(fromPlaceId: string, toPlaceId: string): number;
  shuttleWay?(fromPlaceId: string, toPlaceId: string, departure: Date): ShuttleWay | null;
}

export const TRAVEL_PROVIDER = 'TRAVEL_PROVIDER';

export class SeedTravel implements TravelProvider {
  travel(fromPlaceId: string, toPlaceId: string, departure: Date): Travel {
    const walk = cell(this.table.placeToPlace, this.row(fromPlaceId), this.row(toPlaceId));
    const shuttle = this.bestShuttle(/* ... */)?.seconds ?? Number.POSITIVE_INFINITY;
    return shuttle + SHUTTLE_ADVANTAGE_SECONDS <= walk
      ? { seconds: Math.round(shuttle), mode: 'shuttle' }
      : { seconds: walk, mode: 'walk' };
  }
  // ...
}

// main-server/src/travel/travel.module.ts
providers: [{ provide: TRAVEL_PROVIDER, useFactory: () => readSeedTravel(SEED_DIRECTORY) }],

// main-server/src/assistant/lookup/way.service.ts (a client)
constructor(/* ... */ @Inject(TRAVEL_PROVIDER) private readonly travel: TravelProvider) {}
```

**Roles.**

* **Strategy.** TravelProvider, the interface every provider keeps.  
* **Concrete strategies.** SeedTravel (the walking table and the shuttle's times) in production, FixtureTravel (a frozen fixture) in the evaluations, and in the tests SeedTravel over a frozen walking table (test/frozen-travel.ts).  
* **Context.** The planners and services that receive it through @Inject(TRAVEL_PROVIDER) or as an argument.  
* **Selector.** Nest's dependency injection: TravelModule binds the production strategy, and startApp (main-server/test/start-app.ts) overrides the token with FixtureTravel for the evaluations or the frozen table for the tests.

The same shape is used for GoogleIdTokenVerifier (main-server/src/auth/), with GoogleAuthLibraryVerifier in production and a test verifier in the tests, and for the model port (ModelPort and MODEL_FACTORY in main-server/src/assistant/model-port.ts), which binds the Anthropic or OpenRouter model of the chosen key, or a scripted model in the tests.

### 4.2 Adapter: the native map

**Where.** The target interface is MapProps and MapHandle in mobile/src/map/types.ts. The adapter is NativeMap in mobile/src/map/native-map.tsx. The adaptee is the native view SnuNowMap, the team's Expo module around the Kakao Maps SDK (mobile/modules/snu-now-map). Screens render Map (mobile/src/map/map.tsx), which picks the implementation.

![Figure 14](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/design/figure-14.png)

**Figure 14.** Adapter: screens use one map interface. NativeMap adapts the Kakao native view, and PlainMap stands in where it is missing.

**Problem, and why Adapter.** Screens need markers, gliding Avatars, lines, a padded fit of several points, and camera rules. The native module speaks a flatter interface: things with anchorX and anchorY instead of markers, a single padding value, no passive markers, and a zoom scale that drifts on Android when the view's height changes.

If screens called the SDK directly, each would repeat these conversions and break in Expo Go and in Jest, where the module is absent. An adapter keeps one interface shaped for the app and puts every translation in the one file that names the native view.

**Benefit.** No screen imports a map SDK. The same screens run on PlainMap where there is no native build, and what the module lacks is filled in once, in TypeScript, so a change on the native side, or another map provider, touches one file.

```tsx
// mobile/src/map/native-map.tsx (trimmed)
function thing(
  { id, position, image, text: words, order, passive }: MapMarker,
  glideMs: number,
): NativeThing {
  return {
    id, latitude: position.latitude, longitude: position.longitude, uri: image.uri,
    anchorX: image.anchor.x, anchorY: image.anchor.y, text: words ?? null,
    order: order ?? 0, glideMs, passive: passive ?? false, /* ... */
  };
}

// With camera rules, MapHandle.fitTo becomes the module's moveCamera.
// Without them, it is the module's own fitTo with the widest padding.
fitTo: (points, options): void => {
  const animated = options?.animated ?? false;
  const camera = fit(points, options ?? {}, rules);
  if (camera !== null) {
    void sentToView(
      view.current?.moveCamera({ ...camera.centre, zoom: camera.zoom - shift, animated }),
    );
  }
},

// mobile/src/map/map.tsx
function chooseMap(): ComponentType<MapProps> {
  if (!hasNativeMap()) return PlainMap;
  const file: unknown = require('./native-map');
  return holdsMap(file) ? file.default : PlainMap;
}
```

**Roles.**

* **Target.** MapProps and MapHandle, the contract every map keeps.  
* **Adapter.** NativeMap, which converts markers, works out fits and zooms, and ignores presses on passive markers.  
* **Adaptee.** The SnuNowMap native view around the Kakao Maps SDK.  
* **Client.** Every screen, through Map, which chooses NativeMap or PlainMap at runtime.

Other adapters: HiddenViewTransport (mobile/src/library/hidden-transport.ts) adapts a hidden web view to LibraryTransport, and adapter.ts (main-server/src/assistant/) is the one file in the Assistant that adapts the Vercel AI SDK to the Assistant's own types (ADR 0005).

### 4.3 Observer: change signals (publish–subscribe across servers)

**Where.** SignalsService (main-server/src/common/signals.service.ts) publishes a signal over Redis. SignalsController and SignalsGateway (socket-server/src/signals/) deliver it to the Users' rooms. On the phone, mobile/src/live/ (connection.ts, live-updates.tsx, listeners.ts) passes it to its subscribers. Across servers, a signal travels by publish–subscribe through Redis. On the phone, listenersOf() makes the subject that observers register with, as in onLateReport (late-reports.ts) and onInvitationAnswer (invitation-answers.ts).

**Problem, and why Observer.** When one User's action changes another User's data, the other User's app must update without polling. The main server holds no socket, and the socket server relays a signal by its name without reading it (2.4, signal and fetch).

**Benefit.** A service calls one method after it stores a change, and the gateway relays every signal the same way. On the phone, a signal refetches the lists it names or tells the hooks that subscribed. A lost signal only delays a screen.

```ts
// main-server/src/common/signals.service.ts (publisher)
send(to: SignalRecipients, name: string, payload?: unknown): void {
  const event: SignalEvent =
    to === 'everyone' ? { name, payload } : { userIds: [...to], name, payload };
  this.messaging.emit('signal', event).subscribe({ error: /* log */ });
}

// mobile/src/live/listeners.ts (subject on the phone)
export function listenersOf<Value>(): Listeners<Value> {
  const listeners = new Set<(value: Value) => void>();
  return {
    add: (listener) => {
      listeners.add(listener);
      return () => { listeners.delete(listener); };
    },
    tell: (value) => { for (const listener of listeners) listener(value); },
  };
}
```

**Roles.**

* **Publishers.** Domain services, such as friends.service.ts with signals.send(\[a, b\], 'friends-changed').  
* **Channel.** Redis, then SignalsController and SignalsGateway, which emit to each User's room.  
* **Subjects on the phone.** listenersOf() instances, such as onLateReport and onInvitationAnswer.  
* **Observers.** Hooks such as use-plan-invitation.ts, and the query cache, through the lists each signal refetches.

### 4.4 Command: the Assistant's tools

**Where.** The command interface Tool and its builder defineTool are in main-server/src/assistant/feature.ts, the tools in the folders beside it (such as tools/resolve-place.ts), and the invoker runFeature in adapter.ts.

**Problem, and why Command.** In a turn (3.7.1), the model chooses what to do by naming a tool and writing its input as JSON. The server must run whatever the model names, check the input first, repair input that is nearly right (a null for a field to leave out, or "7,000원" for a number), and record each call for the usage log and the evaluations. Written as the AI SDK's own tool objects, every tool would be tied to one library, and each would repeat the checking and the recording.

**Benefit.** Each tool is a command object: the description the model reads, a Zod schema of its input, and run, which calls the main server's services as the signed-in User. The loop names no tool, so validation, repair, and recording hold for all of them, and a new capability is a module of tools and a prompt fragment (ADR 0009). The tools never import the SDK, so moving the Assistant to another library would replace only adapter.ts (ADR 0005).

```ts
// main-server/src/assistant/feature.ts
export interface Tool {
  readonly description: string; // what the model reads to choose the tool
  readonly input: z.ZodType;
  readonly run: (input: unknown, context: ToolContext) => Promise<unknown>;
}

export function defineTool<Schema extends z.ZodType>(
  definition: { /* description, input: Schema, run */ },
): Tool {
  const { description, input, run } = definition;
  return { description, input, run: (value, context) => run(input.parse(value), context) };
}

// main-server/src/assistant/adapter.ts (the invoker registers every tool the same way)
function toolSetOf(
  { tools }: Feature,
  context: ToolContext,
  observer: RunObserver | undefined,
): ToolSet {
  return Object.fromEntries(
    Object.entries(tools).map(([name, { description, input, run }]) => {
      const execute = (value: unknown): Promise<unknown> => run(value, context);
      return [
        name,
        tool({
          description,
          inputSchema: input,
          execute: observer === undefined ? execute : observed(name, execute, observer),
        }),
      ];
    }),
  );
}
```

**Roles.**

* **Command.** Tool: a description, an input schema, and run, which takes the model's input with each call instead of holding it.  
* **Concrete commands.** The tools built with defineTool, such as resolvePlace, and a few that wrap another tool, such as proposeQuestChange.  
* **Invoker.** runFeature: toolSetOf registers the tools, repairedToolCall retries a refused input, and observed reports each call to the RunObserver.  
* **Client.** chatAssistant (chat/chat-assistant.ts), which builds the chat's tools over their services.  
* **Receivers.** The services each tool calls.

### 4.5 Other patterns

* **Decorator.** In main-server/src/assistant/adapter.ts, loggedModel wraps a language model, and retriedOnce is a middleware applied through the AI SDK's wrapLanguageModel. Together they add logging and one retry on 429 or 529 without changing the model's interface.  
* **Factory.** modelThrough (main-server/src/assistant/model-port.ts) builds the model for the chosen AI key.  
* **Singleton through dependency injection.** PrismaService, the Redis connection, and SignalsService are each made once by the NestJS container and injected where they are needed.  
* **Idempotency Key, a reliability pattern.** RedisIdempotencyStore (main-server/src/common/redis-idempotency.store.ts) runs one atomic Redis script per step, so a request sent twice never creates a second party (3.8).
