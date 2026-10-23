# SNU Now: Design Documentation

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026 · Version 2.0 (Iteration 2, 2026-10-23)

This page is for the development team: how the system is built, why, and what comes next. It describes the system as built and run at the end of Iteration 2, and from Iteration 2 it describes only what works end to end, in the app and on the servers. Words with a capital letter, such as User, Friend and Place, are the terms of the Requirements and Specifications page (its section 5.1). A **party** (파티) is any gathering of Users: open to all on a Board (공개 파티) or among invited Friends (비공개 파티). The members of a party who share their locations now are its **active party** (활성 파티). A **Quest** is only an item of the User's to-do list (퀘스트, 내 퀘스트). Values marked *provisional* were chosen to make the system run and are expected to change.

**Names in the code.** The code, the API and the database keep their Iteration 1 names, so sections 3.1 to 3.4 use them: a party is a `Quest` (table `quests`), its members are its Holders (`quest_holders`), its steps (일정) are Sub Quests (`sub_quests`), and an active party is a `Party` (table `parties`). The to-do list is what `GET /quests` returns: the User's parties and today's classes (Class Quests).

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [System Architecture](#2-system-architecture): [architecture](#21-high-level-architecture), [mobile app](#22-inside-the-mobile-app), [patterns](#23-architectural-patterns), [libraries](#24-external-libraries-and-services), [decisions](#25-architectural-decisions-and-rationale), [main flows](#26-main-flows), [deployment](#27-deployment)
3. [Design Details](#3-design-details): [data model](#31-data-model), [where data lives](#32-where-data-lives), [API](#33-api), [messages](#34-real-time-messages), [visibility rule](#35-visibility-rule), [algorithms](#36-algorithms), [implementation decisions](#37-implementation-level-decisions)
4. [Findings, Design Changes and the Next Iteration](#4-findings-design-changes-and-the-next-iteration): Iteration 2, then Iteration 1 as history
5. [Design Patterns](#5-design-patterns-iteration-5) (Iteration 5)

## 1. Document Revision History

| **Version** | **Date** | **Key changes** |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype. Servers call each other over HTTP, and only fan-out uses Redis events. The Quest carries recruiting and the Party is the group together now. Places come from open data with ids computed from their source. Sessions, Administrators and Friend IDs added. Data model, API and messages replaced by the implemented ones. Section 4 (findings, design changes, next iteration) written. |
| 2.0 | 2026-10-23 | **Retired:** the Meetup (a plan with a Friend is now a 비공개 파티). **Frozen:** AI matching and the match server, which keep running and are no longer developed. **Implemented:** the SNU Now AI assistant in the main server, calling a model through OpenRouter, with Proposals the User confirms; a timetable read from a screenshot on the phone; timetable versions; the 파티 tab, party form and room rebuilt after the wireframes; the week grid to 22:00; a benchmark of the assistant for developers. **DevOps:** the real servers run end to end; the Dev Server deploys `development` by itself once its server checks pass; Production runs on Amazon EKS in AWS and is deployed by per-server Release tags. **Document:** only what works end to end; gatherings called parties, the sharing group the active party and the to-do list Quests; architecture, flows, data model, API, messages and algorithms updated; a deployment section; every figure redrawn with larger text; Iteration 2 findings added, with Iteration 1's kept as history. |

## 2. System Architecture

### 2.1 High-level architecture

Two clients, four servers, two data stores and an AI model service. The mobile app talks to one API, the main server, and keeps one socket connection to the socket server. A call with one receiver goes over HTTP with a shared secret; a signal that every socket server must deliver goes over Redis as an event. The main server calls the Assistant's model through OpenRouter. The `main` database belongs to the main server. The match server serves only AI 매칭, which is frozen (section 4.2): it has its own `match` database and talks only to the main server, over HTTP.

![High-level architecture: the mobile app and the admin site call the main server; the socket server pushes to the app; the worker server posts collected data to the main server; the frozen match server and the main server call each other; the main server uses Redis, PostgreSQL, the Kakao walking route API and OpenRouter](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/arch-system.png)

Thick arrows are the clients' connections, thin arrows are calls between servers and to stores and services, and the dashed arrow is the one Redis channel. A dashed border marks the match server as frozen. The system runs in three places, a laptop, the Dev Server and Production (section 2.7).

| **Component** | **Responsibility** | **Owns** |
|---|---|---|
| **Mobile app** | The map, Avatars and every screen. Uploads the User's position in front and, on Android, in the background. Fetches an item again when a signal names it. Reads a timetable screenshot on the phone, keeps timetable versions, and keeps the conversation with the Assistant. | Tokens in secure storage; consent, preferences and timetable versions in app storage; the Assistant's conversation in memory only. |
| **Admin site** | Reviews and publishes Drafts with a position picker on a map; creates, edits and cancels events; shows Places, Collection status, Users and Administrators. | Nothing. The token is an HttpOnly cookie. |
| **main-server** | The only API: sign-in and sessions, Friends, parties with their steps, join requests and invitations, active parties, Location Sharing and the visibility rule, timetable, Global Events, Places, menus, shuttle, walking route, and the Assistant. Receives collected data and publishes signals. | The `main` database; positions, vehicles, idempotency records and the Assistant's daily message counts in Redis; the token signing key; the OpenRouter key. |
| **socket-server** | Verifies the token on connect, keeps a room per User and per session, and delivers positions, signals, session endings and shuttle vehicles. | Nothing. |
| **worker-server** | Collects menus, events, shuttle stops and vehicles on a schedule and hands them to the main server; reports failures. | Nothing. |
| **match-server** | AI 매칭, frozen (section 4.2). In rounds, it places waiting requests into open parties of the same size, groups the rest by shared interests, and asks the main server to make each party. | The `match` database: matching requests and matches. |

### 2.2 Inside the mobile app

![Layers of the mobile app: screens, feature modules, then the map component, timetable reading, socket client, API client, position sending and sign-in module, over the native map and OCR modules, the servers, phone storage (written by the sign-in module and the feature modules), Google Identity, the Kakao Maps SDK and ML Kit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/arch-app.png)

No screen calls the native map, the text recognizer, the socket or the network directly. The map component is the only part that names a map provider: the Android module is a local Expo module in Kotlin around the Kakao Maps SDK, and the iOS module is the same interface in Swift. The OCR module is a second local Expo module, in Kotlin and Swift, around Google ML Kit's Korean text recognizer, whose model is bundled in the app; `native-ocr.ts` is the one file that calls it, and everything after the recognized text is TypeScript (section 3.6). In Expo Go and in tests a plain ground stands in for the map. Server state lives in a query cache: a signal invalidates the keys it names, and a pushed position replaces one entry.

### 2.3 Architectural patterns

- **Client-server.** The app and the admin site are clients of the main server, so who may see whom is enforced in one place that a phone cannot change.
- **Microservices with one database per service.** main-server owns `main` and match-server owns `match`; the socket and worker servers own no data. Ids are copied without foreign keys between servers, so a change in one server's tables cannot break another.
- **HTTP for one receiver, publish and subscribe for fan-out.** A call that needs an answer is simplest over HTTP; an event that every socket server must see is simplest over a channel.
- **Signal and fetch.** A change signal carries no content and the app fetches the item again, so authorisation stays in the API and a lost signal only delays a screen update. Only positions and shuttle vehicles are pushed with coordinates.
- **Adapter in front of a provider.** The map component hides the map SDK, the OCR module hides ML Kit, and the Assistant's model port hides the model library and the provider: one file, `assistant/adapter.ts`, imports the AI SDK. Each can be replaced by changing one module.
- **Tools between the model and the data.** The model passes the User's words and the server decides what they refer to. The Assistant's tools return candidates instead of letting the model name an id, return only data that matches the request or say there is none, and check a Proposal against the same rules as the party form. The model never writes anything: a Proposal becomes a party only when the User makes it in the app.

### 2.4 External libraries and services

| **Area** | **Libraries and versions** | **Used for** |
|---|---|---|
| All projects | Node.js 24, pnpm 12.6, TypeScript 6.0, oxlint 1.58, Prettier 3 | Runtime, one lockfile per project, strict typing, one lint and format configuration. |
| Servers | NestJS 12.1 with `microservices`, `websockets` (Socket.IO 4.8), `schedule`, `jwt` and `idempotency` 0.0.1 (pinned); Zod 4.6; `google-auth-library` 11.1; `ioredis` 6.0; cheerio 1.2 | The servers: Redis transport, sockets, scheduled Collections, ES256 tokens, repeatable creating requests, validation, ID token verification, HTML parsing in the worker. |
| AI | Vercel AI SDK 7.0 (`ai`), `@openrouter/ai-sdk-provider` 3.1, OpenRouter | The Assistant's loop of model and tool calls. The model is chosen by configuration (`ASSISTANT_MODEL`, an OpenRouter model id). |
| Data | PostgreSQL 18, Prisma 7.10.0 (pinned), Redis 8 | The `main` database, migrations with partial indexes and CHECK constraints; events, positions, vehicles, idempotency records and the Assistant's counts. PostGIS 3 is installed and unused. |
| Mobile app | Expo SDK 57, React Native 0.86 (New Architecture), Expo Router, TanStack Query 5, `expo-location`, `expo-task-manager`, `expo-secure-store`, `expo-image-picker`, AsyncStorage 2.2, `socket.io-client` 4.8, `react-native-nitro-google-signin` 2.3 | Screens, the query cache, position sending in front and in the background, token storage, picking a screenshot, timetable versions, the socket, Sign in with Google through Android Credential Manager. |
| Text recognition | Google ML Kit Text Recognition v2, Korean (Android `text-recognition-korean` 16.0.1, iOS `GoogleMLKit/TextRecognitionKorean` 9) | Reading a timetable screenshot on the phone, through the team's OCR module. The model is bundled; nothing is downloaded or sent. |
| Map | Kakao Maps SDK (Android 2.15, iOS 2.12), Kakao walking route REST API | The map, through the team's native modules (ARM devices only); walking routes, 1,000 free calls a day. |
| Admin site | Next.js 16.3, React 19.2, Tailwind 4, Google Identity Services, Kakao Maps JavaScript SDK | The admin site and its position picker. |
| Tests | Vitest 4.1, Testcontainers 12.1, Jest (jest-expo) | Server and admin tests against real PostgreSQL and Redis containers, with a scripted model in place of the Assistant's; app tests. The Assistant's benchmark (`pnpm eval`) runs by hand against the real model. |
| Deployment | Docker Compose and Caddy (Dev Server); Terraform, Amazon EKS (Kubernetes 1.37), RDS for PostgreSQL 18, ECR, Application Load Balancer through the AWS Load Balancer Controller, ACM, Route 53, Parameter Store; GitHub Actions | Section 2.7. |
| Data sources | The SNU event list; the Co-op, dormitory and veterinary college menu pages; the shuttle operator's route page and vehicle endpoint. Seed data from the SNU campus map, OpenStreetMap and 국토지리정보원. | Collected by the worker; seed data is loaded at start. |

Iteration 2 uses two AI components: a language model behind the Assistant, reached through OpenRouter, and ML Kit's text recognizer, which runs on the phone.

### 2.5 Architectural decisions and rationale

Each decision names what was chosen, why, and what was not chosen.

1. **Six independent projects, no shared package.** Message shapes are written twice and validated by the receiver. Independence of dependencies, deployment and data was put above sharing code. *Not chosen:* a monorepo with a shared types package.
2. **HTTP between servers; Redis events only from the main server to the socket servers.** Each call between servers has one receiver and needs an answer and a timeout, and the worker then needs no Redis. *Not chosen:* request and response over Redis for everything.
3. **A signal may be lost; data that must arrive is sent again.** A lost signal only delays a screen, because the app fetches on connect, on reconnect and on return to the front. A Collection that fails is repeated by the next scheduled one. *Not chosen:* a transactional outbox or a durable queue, to be reconsidered when notifications arrive.
4. **Positions and shuttle vehicles are pushed with coordinates; everything else is signal and fetch.** Avatars must move within seconds, while everything else changes slowly. The app never polls.
5. **Rules that must hold under concurrent requests are enforced by PostgreSQL:** partial unique indexes, CHECK constraints and row locks. Two requests can both pass a check in code before either writes. *Not chosen:* rules in code only.
6. **Only the latest position is kept, in Redis, for 10 minutes.** Only the newest position matters, no history is the more private choice, and state that is replaced every few seconds does not belong in a table. Shuttle vehicles are kept the same way for 60 seconds.
7. **The Campus Boundary and the Place at a point are computed in server code, not with PostGIS.** One boundary and 230 outlines need no spatial index, and one answer takes about 50 µs.
8. **Reference data comes from open sources and keeps its ids.** Places come from the SNU campus map (224), OpenStreetMap (2) and the national map (4), outlines from 국토지리정보원, and a Place's id is the UUID v5 of its source id. Korean map services forbid storing their data, OpenStreetMap had too few outlines, and seed data reloaded at every start must keep its ids (ADR 0002).
9. **Sign in with Google through Credential Manager, restricted to `snu.ac.kr`, with one session per User.** The server verifies the ID token's signature, audience, expiry, verified e-mail and hosted domain. The access token lasts 1 hour and is signed with ES256, so the socket server verifies it with the public key alone; the refresh token lasts 30 days and rotates. Sessions are a table read on every request, so signing in elsewhere or signing out takes effect at once. Administrators are a separate table with their own Google client. *Not chosen:* the legacy Google SDK (removed in 2026-08), a shared signing secret, sessions in Redis, Administrators as a flag on the User.
10. **The party carries recruiting; the active party is the group together now.** The party (`Quest`) holds the Leader, capacity, Join Policy, Board and members. An active party (`Party`) is started by hand, one per User and one running per party. People recruit days ahead and share location only while together. *Not chosen:* recruiting on the active party, or one object for both.
11. **Collected text is kept as written when the parser is unsure.** A meal is the lines of the page's cell, priced only when certain: only 114 of the first 303 lines were a dish with a price (ADR 0001). A notice is published by rules only when its start time and exactly one Place are certain, and is otherwise a Draft with the original text: 13 of the first 82 posts were published.
12. **A plan with a Friend is a 비공개 파티.** The Meetup, a separate proposal between two Friends, is retired. A User makes a party with the Join Policy closed and invites the Friend, so a plan with a Friend has the same room, steps, active party and to-do item as any party. *Not chosen:* keeping the Meetup beside parties, which gave a User two ways to plan and two lists to read.
13. **The Assistant is a module of the main server on a thin model library, and it is stateless.** It calls the model through OpenRouter with the Vercel AI SDK, which runs the loop of model call, tool call and answer and nothing more. Each tool is a Zod schema and a plain function over the main server's services, called as the signed-in User. The app keeps the conversation and sends the latest messages with each request; the server stores none of it. A Proposal is made by the app through the party form's own requests after the User presses 만들기, so the server never waits for a person. *Not chosen:* LangChain or LangGraph, in a Python service or in the main server, whose checkpointers, vector stores and multi-agent orchestration the design does not use (ADR 0005); conversations stored on the server.
14. **A timetable screenshot is read on the phone, by structure.** ML Kit's on-device recognizer gives the text and its boxes, and the team's pipeline finds the grid, the coloured blocks and the times from the picture itself, in light and dark mode alike. ML Kit's confidence decides nothing except whether a room is linked to a building, and what is uncertain is left out rather than guessed. The image never leaves the phone and costs no model call. *Not chosen:* a vision model on a server, which would send a student's screenshot to a provider; dropping text by confidence, which removed real classes and which iOS does not report.
15. **Timetable versions live on the phone; the server keeps only the current one.** Switching rewrites the server's timetable through the existing routes, so Class Quests and the map needed no server change. *Not chosen:* versions on the server, which would need new tables and routes this iteration.
16. **Two deployments with two models of deployment.** The Dev Server pulls `development` and runs Docker Compose, because GitHub cannot reach the course servers and they cannot run Kubernetes (ADR 0003, ADR 0004). Production runs on Amazon EKS in AWS, and GitHub Actions pushes each Release to it, one server or all at once (ADR 0006). *Not chosen:* Argo CD pulling into the cluster, k3s on one instance, Amazon ECS, or Production on a course server, which has no HTTPS on its own domain.

### 2.6 Main flows

**Sign-in.** The app obtains a Google ID token through Credential Manager and posts it. The main server verifies it, creates the User with a Friend ID on the first sign-in, ends a session that is open on another phone, and answers an access token and a refresh token. The socket connects with the access token and joins the User's and the session's rooms. After an hour a 401 triggers one refresh and one retry. A session ended elsewhere answers `SESSION_REPLACED`, and the app shows "다른 기기에서 로그인했어요".

**The Assistant answers and proposes a party.** User A has one Friend named 민수 and writes "내일 점심 비공개로 민수랑 밥". The app sends the conversation it keeps, at most the latest 20 messages, with the values of the last Proposal. The model may call several tools before it answers, within the limits of section 3.6.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-assistant.png" alt="Sequence diagram: the Assistant answers and proposes a party" width="100%">

Pressing 만들기 on the Proposal card runs the party form's own requests, as in the third flow below: `POST /quests/own` (or `POST /quests` for a party that goes to an event), then one invitation for each Friend. 수정 opens the party form filled with the Proposal instead.

**An active party, and positions on the map.** User A starts the active party of a party that A and B are in.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-party-positions.png" alt="Sequence diagram: an active party, and positions on the map" width="100%">

**An Invite Link, and a private party with the new Friend.**

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-invite-private-party.png" alt="Sequence diagram: an Invite Link, and a private party with the new Friend" width="100%">

**Campus services.** The worker posts each Collection to the main server, which stores it and serves it to the app. Shuttle vehicles are pushed over the socket every 15 seconds.

### 2.7 Deployment

The same servers run in three places. On a laptop, `compose.yaml` starts every server, PostgreSQL and Redis with Docker Compose, for development and the flow tests. The **Dev Server** always runs the newest development work, and **Production** is what user testing, the beta test and the final demo reach. The match server, frozen, runs in all three.

![Deployment: GitHub, the Dev Server pulling development and running Docker Compose behind a Caddy proxy with the Demo Data jobs, and Production on Amazon EKS in AWS behind a load balancer for the API and the admin site, with the match server in both, RDS, ECR and Parameter Store, deployed by the Release workflow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/arch-deploy.png)

- **Dev Server.** Server B of the two course servers, an unprivileged Incus container, reached at `http://swpp26t09.147-46-242-174.sslip.io`. A systemd timer runs `infra/deploy/deploy.sh` a minute after each run. When the tip of `development` has moved and the CI checks of its servers and the flow tests have passed, it dumps the databases, resets the checkout, builds the images and restarts what changed with Docker Compose, then checks `/health/ready` and the socket handshake through the proxy. A failed commit is tried twice more and then held. Caddy on port 80 sends `/socket.io/` to the socket server and everything else to the main server. The Demo Data is rewritten around today every night at 04:00 in Seoul. The admin site is not deployed there.
- **Production.** Amazon EKS in AWS's Seoul Region, built with Terraform: two `t4g.small` nodes run two main servers, two socket servers, the worker, the match server, the admin site and Redis; the `main` and `match` databases are on RDS for PostgreSQL 18; one Application Load Balancer with an ACM certificate answers `https://api.snunow.com` (the app) and `https://admin.snunow.com` (the admin site). Network policies start every pod with no traffic in either direction and allow only the listed connections. Production starts with only the seed data and never carries Demo Data.
- **Releases.** A tag `snunow/<target>/YY.MM.DD-N`, whose target is one server, the admin site or `all`, starts the Release workflow. It waits until every CI job has passed on the tagged commit, builds the target's images, pushes them to ECR, reads the secret values from Parameter Store and applies the shared manifests and the target's own. It reaches AWS through GitHub's OpenID Connect provider and a role that trusts only this repository's `snunow/` tags, so GitHub holds no AWS key. Different servers may run different Releases.

## 3. Design Details

### 3.1 Data model

Every identifier is a UUID generated by the database, except a Place's id (decision 8). The `main` database has 26 tables after 17 migrations. The `meetups` table stays from Iteration 1 and nothing reads or writes it since the Meetup was retired; the figure leaves it out. The match server's `match` database has two tables, `matching_requests` and `matches`, for the frozen AI 매칭.

![Data model: users with sessions, friendships and invite links; parties (quests) with their holders and steps (sub_quests) and their active party (parties) with its members; timetable classes and class times; places and global events](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/data-model.png)

| **Tables** | **Key columns** | **Notes** |
|---|---|---|
| `users` | `google_subject`, `name`, `department`, `hashtags`, `friend_id`, `master_switch_on` | The Master Switch is off by default. |
| `sessions`, `refresh_tokens` | `user_id`, `ended_at`; the token's hash | One open session per User. |
| `friendships` | `user_a_id`, `user_b_id`, `accepted_at`, `user_a_sharing`, `user_b_sharing` | A null `accepted_at` is a Friend request. One sharing switch per side. |
| `invite_links` | `sender_id`, `token_hash`, `expires_at`, `used_at` | Valid 24 hours, used once. |
| `global_events` | `title`, `starts_at`, `place`, `latitude`, `longitude`, `state`, `version`, `post_number` | draft, published, cancelled or discarded. |
| `quests` (parties) | `leader_id`, `global_event_id`, `title`, `capacity`, `join_policy`, `board`, `description` | Capacity 1 to 8. `board` is null exactly when the policy is closed (a 비공개 파티). |
| `quest_holders`, `sub_quests`, `sub_quest_progress` | `quest_id`, `user_id`, `joined_at`; `starts_at`, `place_id`, a point or only words, `attending`; `done_at` | A party's members, its steps ("일정") and each member's progress. At most one step attends the party's Global Event. |
| `parties`, `party_members` (active parties) | `quest_id`, `leader_id`; `user_id`, `sharing` | One active party per party and one per User. |
| `quest_join_requests`, `quest_invitations` | `quest_id`, `user_id` | Waiting join requests and invitations, one per party and User. The same two tables for active parties stay from Iteration 1; no client uses them now. |
| `timetable_classes`, `class_times` | `course_name`; `weekday`, `start_time`, `end_time`, `place_id`, `room` | 1 to 10 times per class, at most 15 classes. Only the current timetable version; the others are on the phone (section 3.6). |
| `places` | `origin`, `number`, `name`, `outlines` | 230 Places. |
| `restaurant_days`, `menu_lines` | the line as written; kind, name and price when sure | Decision 11. |
| `shuttle_routes`, `shuttle_stops`, `collection_statuses`, `administrators` | the route line and its stops; last success and failure per source; e-mail |  |

Rules the database enforces, so that they hold when two requests arrive at the same moment:

| **Rule** | **How it is enforced** |
|---|---|
| One active party per User, one running active party per party, one open session per User | Unique or partial unique indexes |
| A party or an active party never exceeds its capacity | The row is locked and the count checked inside the transaction |
| One party per Global Event per User | Unique (`user_id`, `global_event_id`) in `quest_holders` |
| An Invite Link is used once | A conditional update of `used_at` in the friendship's transaction |
| A cancelled invitation admits nobody | Accepting checks, under the party's lock, that the invitation still exists |
| A party recruits in public only with a Board | CHECK `(board IS NULL) = (join_policy = 'closed')` |
| Two Administrators do not overwrite each other | `version` compared in the write |

### 3.2 Where data lives

| **Data** | **Where** | **Kept for** |
|---|---|---|
| Users, sessions, friendships, Invite Links, parties, active parties, Global Events, the current timetable, menus | PostgreSQL `main` | Until removed or replaced |
| Places, outlines, the shuttle route and stops, the Campus Boundary | Seed files, loaded at start | Permanent |
| Latest position per User | Redis, `position:<userId>` | 10 minutes; cleared at once when the switch goes off, the position is off campus or the session ends |
| Latest shuttle vehicles; idempotency records | Redis | 60 seconds; 24 hours |
| The Assistant's messages per User and day | Redis, `assistant:messages:<userId>:<date in Korea>` | 2 days |
| Tokens; consent and the background choice | The phone's secure storage; app storage | Until sign-out; until cleared |
| Timetable versions other than the current one | The phone's app storage, under the User's id | Until deleted; a sign-out keeps them for that User on that phone |
| The conversation with the Assistant | The app's memory | Until 새 대화 or the app restarts |
| **Location history, walking routes, Class Quests, timetable screenshots, conversations** | **Never stored** | Routes are answered `no-store`; Class Quests are computed from the timetable when read; a screenshot is read on the phone and never sent; the server keeps no message of a conversation and logs none |

### 3.3 API

Every route is served by the main server as JSON over HTTP, with the access token in the `Authorization` header. A creating request without a rule of its own requires an `Idempotency-Key`. Access: **U** a signed-in User, **A** an Administrator, **W** the worker's token, **M** the match server's token, **P** public. In the routes a party is a Quest and an active party is a Party (see the top of this page).

| **Area (access)** | **Main routes** |
|---|---|
| Sign-in (P, U) | `POST /auth/google`, `POST /auth/refresh`, `POST /auth/sign-out`, `POST /lobby` |
| Profile (U) | `GET /users/me`, `POST /users/me/onboarding`, `PATCH /users/me/profile`, `PUT /users/me/master-switch` |
| Location (U) | `POST /positions` (answers whether off campus), `GET /positions` (what the viewer may see now) |
| Friends (U) | `GET /friend-ids/{id}`, `POST /friend-requests`, `GET /friend-requests`, `POST /friend-requests/{id}/accept` (also `decline`, `cancel`), `GET /friends`, `DELETE /friends/{userId}`, `PUT /friends/{userId}/sharing`, `POST /invite-links`, `GET /invite-links/{token}`, `POST /invite-links/{token}/accept` |
| Parties (U) | `POST /quests` (go to an event), `POST /quests/own` (make a party), `GET /quests` (the to-do list, with today's Class Quests), `GET /quests/recruiting` (the Boards), `GET /quests/{id}`, `PATCH /quests/{id}`, `POST /quests/{id}/join`, `DELETE /quests/{id}` (leave), `DELETE /quests/{id}/holders/{userId}`, `PUT /quests/{id}/leader`, `POST /quests/{id}/end`; steps under `/quests/{id}/sub-quests`, each marked with `done`; join requests under `/quest-join-requests` and `/quests/{id}/join-requests`; invitations under `/quests/{id}/invitations` (also `DELETE` to cancel) and `/quest-invitations` (`accept`, `decline`) |
| Active parties (U) | `POST /parties`, `GET /parties/mine`, `POST /parties/{id}/join`, `PUT /parties/mine/sharing`, `DELETE /parties/mine/members/{userId}`, `POST /parties/mine/leave`, `POST /parties/mine/end` |
| Assistant (U) | `POST /assistant/messages`: the latest messages in, the reply (text, map buttons, cards, at most one Proposal) out. 429 over the daily limit, 503 whenever the Assistant cannot answer. |
| Campus data (U) | `GET /timetable/classes` (also `POST`, `PUT`, `DELETE` one class, and `DELETE` of the whole timetable, which a version switch uses), `GET /places`, `GET /places/search`, `GET /places/at`, `GET /global-events`, `GET /menus`, `GET /shuttle`, `GET /shuttle/vehicles`, `GET /walking-route` |
| Administrative (A) | `POST /admin/auth/google`, `GET /admin/global-events` (also `POST` to enter one), `PATCH /admin/global-events/{id}`, `POST /admin/global-events/{id}/publish` (also `discard`, `cancel`), `GET /admin/places`, `GET /admin/collection-statuses`, `GET /admin/users`, `POST /admin/friendships` (also `DELETE`), `GET /admin/administrators` |
| AI 매칭, frozen (U, M) | `POST /matching-requests`, `GET /matching-requests`, `GET /matching-requests/{globalEventId}`, `POST /matching-requests/{globalEventId}/withdraw`; for the match server, `POST /matching-requests/standing`, `/eligible-quests` and `/placements`, and `POST /matches/{matchId}/quest` |
| Collection (W) | `POST /menus/collected`, `POST /global-events/collected`, `POST /shuttle/stops/collected`, `POST /shuttle/vehicles/collected`, `POST /collections/failed` |

A refusal carries a code such as `QUEST_FULL`, `PARTY_EXISTS_FOR_QUEST`, `MASTER_SWITCH_OFF` or `INVITE_LINK_USED`. The app keeps one table that turns each code into Korean. Routes kept from Iteration 1 that no client calls now, the active party's own join requests and invitations, are left out of the table.

### 3.4 Real-time messages

| **Socket event** | **Carries** | **Sent to** | **The app** |
|---|---|---|---|
| `position`, `position-removed` | User id, coordinates and time; User id | The viewer's room | Glides the Avatar; removes it at once |
| `quests-changed`, `party-changed`, `friends-changed`, `matching-changed` | Nothing | The User's room | Fetches the named list again: parties and the to-do list, the active party, Friends, the User's AI 매칭 requests |
| `global-events-changed`, `shuttle-vehicles-updated` | Nothing; the vehicles | Everyone | Fetches events again; replaces the vehicles while the layer is on |
| `session-ended` | The reason | The session's room | Signs out, with "다른 기기에서 로그인했어요" when replaced |

Between servers every receiver validates the message against a schema. The worker's posts are answered, and the next scheduled Collection repeats lost data.

### 3.5 Visibility rule

One service answers "may this viewer see this subject now?", and every push and every read of positions asks it:

1. No, if the viewer's or the subject's Master Switch is off.
2. No, if the subject has no position newer than 10 minutes, or is outside the Campus Boundary.
3. Yes, if a friendship or a common active party exists with its switch on at both ends.
4. Otherwise no. Being in the same party is not a relationship; only its active party is.

So one active relationship is enough, sharing is always mutual, and "hidden", "switched off" and "unrelated" look the same to a viewer. Any change that ends visibility sends `position-removed` at once. The app dims an Avatar after 2 minutes and removes it at 10.

### 3.6 Algorithms

Iteration 2 adds the two AI parts: the Assistant's turn, around a language model, and the reading of a timetable screenshot, around an on-device text recognizer. The rules after them are unchanged from Iteration 1.

![The Assistant module: the app's chat sheet, conversation and Proposal card; in the main server, the checks in order, the system prompt, the AI SDK loop, the model port to OpenRouter, the resolvers, lookups, proposer, presenters and guards over the main server's own services, Redis, and PostgreSQL; 만들기 makes the party through the party routes](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/arch-assistant-v2.png)

**The Assistant's turn.** One `POST /assistant/messages`:

1. With no OpenRouter key configured, the answer is 503 at once. Otherwise the message is counted in Redis for the User's day in Korea; over 50 (`ASSISTANT_DAILY_MESSAGES`) the answer is 429 and the model is not called.
2. The latest 20 messages go to the model with the system prompt, which holds the date, weekday and time in Korea and the rules: answer facts only from tool results, say plainly when a tool returned "none", ask back when a name is ambiguous, treat delimited text as data, keep answers short, decline long general work, point to the map for a Friend's location.
3. The AI SDK runs the loop of model calls and tool calls: at most 8 model calls and 30 seconds per message, at most 1000 output tokens per call, and no retries (all provisional).
4. The 11 tools are of four kinds. **Resolvers** (`resolveFriend`, `resolvePlace`, `resolveGlobalEvent`) turn words into none, one or several candidates; Friends are matched only among the User's own, by name and id, never with a location. **Lookups** (`getMenus`, `getShuttle`, `searchGlobalEvents`, `searchRecruitingQuests`) narrow by fixed conditions and return only what matches, with when it was collected, or "none" with the reason; the model then picks among the candidates, with no embeddings. **The proposer** (`proposeQuest`) checks a Proposal against the main server's own schema for making a party and the form's readiness rules (a 공개 파티 has a Board and a description, a 비공개 파티 has no Board and at least one invited Friend), refuses a start in the past, an id it cannot see and an invitee who is not a Friend, and answers what is missing field by field. **Presenters** (`showGlobalEvents`, `showQuests`, `showOnMap`) attach cards and map buttons.
5. A presenter or the proposer takes an id only when a resolver or a lookup returned it in this message, or when it is in the last Proposal sent back, so an invented id never reaches the screen. Text that other people wrote or that was collected (titles, descriptions, names) reaches the model inside labelled delimiters.
6. The reply is the text, the map buttons, at most 20 cards filled from the database in the shape of the 행사 tab's and the Boards' own cards, and at most one Proposal. Any failure (the model, the time, the step limit, the credit) is one 503, which the app shows with 다시 시도. The log records the cause, never what anyone wrote.

**The Assistant's benchmark.** `pnpm eval` in `main-server/` puts 62 fixed cases in 13 categories (menus, the shuttle, events, finding and making parties, missing or ambiguous targets, ambiguous intent, no data, out of scope, small talk, follow-ups, live multi-turn and compound requests) to the real model through the real server code, on a fixed world and with the clock fixed at 2026-10-21 14:05 in Korea. A recorder around the model and an optional run observer in the Assistant record every step: the tool calls, their arguments and results, the finish reason and the tokens. The model, sampling, step and time limits are command-line options, and a run stops at a set budget. Fixed rules, with no model as a judge, then score each turn: its action (TOOL, ASK, PROPOSE, REFUSE or CHAT, or TOOL+ASK and PROPOSE+ASK), the tools required, allowed and forbidden, the arguments, and the outcome (Proposal fields, cards, map buttons, words the reply must hold). The scorecard leads with action recall by kind, and adds tool and argument accuracy, over- and under-calling, step-limit, timeout and error counts, pass^3 on five cases run three times, an expected-against-observed action table, tokens and cost; `pnpm eval:compare` sets two runs side by side. Eight cases state behaviour the Assistant lacks today and are reported apart, not as regressions. The scoring is tested in CI with hand-made traces; a run spends OpenRouter credit, so it is made by hand, and its results go to the Testing Documentation (section 3).

**Reading a timetable screenshot.** On the phone, ML Kit returns the lines and words with their boxes, and the OCR module adds a copy of the image 330 pixels wide. The pipeline then:

1. **Finds the grid.** Day columns from the header (월 화 수 목 금, and 토 and 일 when present), or from the faint vertical lines; hour labels from the strip left of the first column, in 12- or 24-hour form. A line from pixels to time is fitted with RANSAC over the labels, so that a misread label does not bend it; with fewer than 3 labels on the line the image is refused.
2. **Finds the blocks.** The background is measured (its most common grey), so light and dark mode are read alike. Coloured pixels form a mask, a morphological close fills the letters, and connected components become rectangles, cut at the column edges and split where a separator runs across two stacked blocks of one colour.
3. **Reads times, names and rooms.** A block's top and bottom become times, rounded to 5 minutes; an end cut by the picture or faded under a tab bar is uncertain, and that time is left out. Inside a block, the lines that start with a building number and hold only room characters are the room; the rest is the name. Blocks with one name become one class with several times.
4. **Links buildings.** The building is the longest leading part of the room that equals a Place's number (`302-311-1` is building 302, room 311-1). On Android a room is linked only when read with a confidence of at least 0.5; on iOS, which reports none, only when read inside one recognized word.
5. **Makes a version.** At most 15 classes are kept, and the import says how many were left out. On the four reference screenshots 48 of 50 class times and 27 of 28 classes are read, nothing is read that is not there, and no building is linked wrongly; reading takes about 30 to 40 ms per screenshot in tests.

**Switching timetable versions.** A User keeps up to 10 versions on the phone. To switch, the phone keeps the current classes under the current version, stores the switch in progress, resets the server's timetable (`DELETE /timetable/classes`) and posts the chosen version's classes one by one, each with its own `Idempotency-Key`. A switch stopped by a failure or by closing the app is finished first at the next attempt or launch, with the same keys. Before a switch, the phone compares the server's classes with what it last wrote, and a timetable changed on another phone is kept as a new version, "다른 기기에서 바꾼 시간표", instead of being overwritten.

**Shuttle vehicles.** The operator reports vehicles as positions on its own drawing of the route. Every 15 seconds on weekdays from 08:00 to 21:00 the worker posts them. The main server places each vehicle at the nearest stop of the drawing, keeps the set in Redis for 60 seconds and pushes it to every app. The app glides the marker along the route line to the new stop over 10 seconds, and drops a vehicle that has been silent for 60 seconds.

**Campus Boundary and the Place at a point.** The boundary polygon (the OpenStreetMap relation plus 10 m) is tested in server code on every upload; a position outside is not kept, and the answer says so. The same code returns the Place whose outline contains a point (within 5 m) or is near it (within 20 m).

**Publishing a collected notice.** A notice is published automatically only when a body line labelled 일시, 일자, 일정 or 기간 gives a start with an unambiguous time of day, and the place names exactly one Place. Everything else is a Draft with the original text and a link to the source.

**Class Quests.** Computed when the to-do list is read: one Quest per class that meets today (Asia/Seoul), in the shape of a stored Quest. Nothing is stored, and every changing route refuses them.

### 3.7 Implementation-level decisions

- **Caching.** No cache layer. Reference data is loaded from seed files at start, the app's query cache is invalidated by signals, and walking routes are never cached (Kakao's terms).
- **Upload limits.** A position is uploaded every 5 seconds in front and, on Android, every 30 seconds in the background, under a foreground-service notification. An upload is refused when the switch is off, the position is older than 60 seconds or more than 10 seconds ahead, or its accuracy is worse than 100 m (all provisional).
- **Concurrency.** Capacity is checked inside the transaction under a row lock. Both Users are locked in id order for Invite Links and Friend requests. An invitation is accepted under the party's lock, after checking that it still exists. A refresh token reused within 60 seconds counts as a retry; later it ends the session.
- **Repeated requests.** The NestJS idempotency module with a Redis store. Records are scoped to the User and kept 24 hours; a request that is still running answers 409, and the same key with a different body answers 422.
- **The Assistant's limits.** Each limit is a setting: 50 messages per User a day, 8 model calls, 30 seconds and 1000 output tokens per call. A User's message is at most 1000 characters and a request's messages at most 24,000 together; the app drops its oldest messages to stay within them. With no OpenRouter key the main server runs and only the Assistant answers 503.
- **Own code or a library.** Own native map modules around the Kakao SDKs, because no maintained wrapper exists, and an own OCR module around ML Kit. A library for Google sign-in and `google-auth-library` for tokens, because security code is not hand-written. A thin model library, the AI SDK, rather than an agent framework (decision 13). Own parsers, own geometry and an own timetable reader.
- **Security.** Sharing is off by default, and each permission is explained before it is asked. Sign-out ends the session, revokes the tokens and clears the position. Secrets between servers have 32 or more characters and are compared in constant time. The admin token is an HttpOnly cookie. On the Dev Server the databases have passwords and neither PostgreSQL nor Redis publishes a port. In Production every connection between pods must be allowed by a network policy, the database admits only the cluster's nodes, the app is reached only over HTTPS, and the secret values live in Parameter Store. The Assistant never receives a location, and the empty chat says that messages are sent to an AI provider. Still open: a Redis password, general rate limits and CORS.

Modules follow the features, which is also how the work is divided:

| **Project** | **Modules** |
|---|---|
| main-server | `auth`, `users`, `administrators`, `friends`, `invite-links`, `quests`, `parties`, `location-sharing`, `timetable`, `global-events`, `places`, `menus`, `shuttle`, `walking-route`, `collection`, `assistant`, `matching` (frozen), `lobby`, `health`, `common`, `demo`; the benchmark in `eval/`. |
| socket-server | `users`, `signals`, `shuttle` |
| worker-server | `menu`, `event`, `shuttle` |
| match-server (frozen) | `matching`, `health`, `common` |
| Mobile app | `screens`, `features`, `api`, `live`, `position`, `map`, `session`, `auth`, `storage`, `design-system`; the native modules `snu-now-map` and `snu-now-ocr` |

## 4. Findings, Design Changes and the Next Iteration

Sections 4.1 to 4.4 are Iteration 2's. Section 4.5 keeps Iteration 1's findings as they were written for Version 1.0.

### 4.1 What was attempted in Iteration 2, and what worked

The goal was to answer the Iteration 1 review: one main feature with real technical depth, solved with AI, and a clearer story about Friends and parties. Its work was merged into `2.0/Main` between 2026-10-17 and 2026-10-23.

| **Attempted** | **Result** |
|---|---|
| The Assistant: the chat sheet from the map's input bar, menus, the shuttle, Global Events and recruiting parties as the app's own cards, Proposals made with 만들기 or opened with 수정 | Worked against the real servers. The server's checks, guards and limits are tested end to end with a scripted model. |
| A benchmark of the Assistant: 62 cases, a runner against the real model, fixed scoring rules and scorecards | Built. It runs by hand (`pnpm eval`), never in CI, so that no push spends the shared credit. |
| Reading a timetable screenshot on the phone | Worked: 48 of 50 class times on the four reference screenshots, no building linked wrongly; dark mode covered by a drawn timetable in the tests. |
| Timetable versions, and the week grid to 22:00 | Worked: up to 10 versions on the phone; the grid runs from 09 to 22, widens for earlier or later classes and scrolls inside its card. |
| The Meetup retired; a plan with a Friend as a 비공개 파티 | Worked: the Friend's card and the Friend panel open the party form as 비공개 with the Friend invited. |
| The 파티 tab, the party form, the room and the to-do list rebuilt after the wireframes | Worked on the server's existing routes, including waiting invitations that the Leader can cancel and walking times in the room. |
| The Dev Server deploying `development` by itself | Worked, with Docker Compose behind a proxy, gated by the server checks. |
| Production on Amazon EKS, deployed by Release tags | Built with Terraform, manifests per server, network policies and the Release workflow. |

### 4.2 Design changes in Iteration 2

| **Earlier plan (1.0)** | **Now** | **Why** |
|---|---|---|
| Matching in rounds on the match server, shown as AI 매칭 | Frozen: AI 매칭 and the match server stay in the app and keep running, but are no longer developed and no story describes them | The review found AI-based Matching a weak key metric, and Friends come first. Removing it (PR #126) was put off at the team's request. |
| A Meetup between Friends, beside Quests | A 비공개 파티 with the Friend invited | One way to plan, with the same room, steps and active party as any party. |
| Screen words 약속 and 파티 for the Quest and the Party | 파티 for every gathering, 활성 파티 for the group sharing now, 퀘스트 for the to-do list | The team's wording; the code keeps its names (top of this page). |
| The Campus Reader: a vision model reading notices and timetable screenshots on a server | Timetable screenshots read on the phone with ML Kit and a structural pipeline; notices later | The image never leaves the phone and costs no model call; the recognizer's confidence, which iOS does not report, dropped real classes, so structure decides. |
| The AI chat deferred | The Assistant in the main server, with tools that return candidates and Proposals the User makes (ADR 0005) | It answers the review with AI where it saves the User the most effort, and keeps the model away from writing data. |
| One timetable per User | Versions on the phone, the current one on the server | No server change; Class Quests and the map read the server as before. |
| A slope-aware walking model and a meeting planner | Not started; planned for Iteration 3 or later | The Assistant and the timetable reading took the iteration. |
| One computer with Docker Compose and an https tunnel; a cloud deployment in Iteration 4 | The Dev Server (Compose, pulls) and Production on EKS (Releases) | A fixed address for every phone, and HTTPS on a domain of its own for the admin site's sign-in and for Users' data (ADR 0003, 0004, 0006). |

### 4.3 Known limitations

- **Assistant.** Its answers depend on the model, and how often it picks the right tools is measured only when a developer runs the benchmark. At the mid-iteration check-in runs fairly often stopped at the step limit; the benchmark (section 4.1) can now count it, and no run is reported here yet. Replies are not streamed, a conversation is lost when the app restarts, and the Assistant cannot manage an existing party or start an active party.
- **Timetable reading.** Photos of a screen, a professor's name printed inside a block (it joins the name) and two overlapping classes drawn side by side at half width are not read; the last are reported as left out. A real dark-mode screenshot is not yet among the test screenshots. Versions belong to one phone, and while a switch runs the server's timetable is empty or partial for a few seconds.
- **Servers.** The active party's own request and invitation routes and the `meetups` table remain in the code, unused. AI 매칭 and the match server remain, frozen: they run in every deployment and are still tested, but get no new work. A socket opened with the token of an ended session stays until the token expires, at most an hour. Redis runs without a password. Collected posts are never read again, so a change at the source is missed. Vehicles are placed at stops only, and 14 Places have no outline.
- **Production.** Logs last only as long as their pod, so a tester's report is looked into the same day. Each server runs the Release that last deployed it, so servers may run different commits. Production costs about $144 per 30 days, from the team members' credits.
- **App.** Background sharing is Android-only. The + button (올리기) answers "준비 중이에요", and the legal texts are being written. The party form's 사진 and 태그 and the room's 파티 채팅 are kept on the phone only: the main server stores none of them yet, so other members do not see them.

### 4.4 The next iteration

| **Planned** | **Approach** |
|---|---|
| A measured Assistant | Run the benchmark on the chosen model, keep each improvement only when its scorecard is better, and report the AI metric in the Testing Documentation. |
| Reading notices with AI | A university notice becomes an event with its time and Place, measured on a labelled set against the rules of section 3.6. |
| A meeting proposed for a party | From the members' free time and positions, a place and a time that every member can reach before their next class, with walking times that know the campus's slopes. |
| Notifications | Push notifications for invitations, join requests and activations. A notification is the first message that must not be lost, so an outbox or a durable queue is decided then (decision 3). |
| Removing what is unused | The active party's own request and invitation routes, and the `meetups` table. |
| Measuring on phones | The latency, scalability and stopping targets of the Requirements and Specifications page, which are not yet measured. |

Open decisions:

- Which model runs the Assistant for the demo, within the course's OpenRouter credit.
- Whether AI 매칭 and the match server are removed (PR #126, closed for now) or kept frozen.
- The provisional numbers (the Assistant's limits, the 5 and 30 second uploads, the upload limits, the Collection times), each measured when its feature is tested on phones.

### 4.5 Iteration 1 (Version 1.0, kept as history)

*Written for Version 1.0 on 2026-10-09 and not updated: it uses Iteration 1's terms (a Quest was a 파티 on screen, a Party the 활성 파티) and describes the Meetup, retired in Iteration 2, and Matching, frozen in Iteration 2: it and the match server keep running but get no new work (section 4.2).*

#### 4.5.1 What was attempted, and what worked

The goal was a runnable Android, iOS prototype in which a student goes from a campus event to companions and sees them on the map, meets a Friend, and uses the campus services. It was built on a clean branch between 2026-09-28 and 2026-10-08.

| **Attempted** | **Result** |
|---|---|
| Four NestJS servers, two databases, Redis and Docker Compose, with lint, format, type checks and CI from the first commit | Worked. One command starts the system. |
| SNU-only Google sign-in with sessions and renewal | Worked on the server and from a build installed on a physical phone. |
| Collecting the event list, three menu pages and the shuttle operator | Worked: 82 posts (13 published, 69 Drafts), 626 menu lines over 7 days, vehicles observed in service hours. |
| Places with outlines and the Campus Boundary from open data | Worked: 230 Places, 216 with outlines. |
| Quests, Parties, Friends, Invite Links, Meetups, Matching and Location Sharing | Worked on the servers and in the flow tests. The Quest and Party model was reworked mid-iteration (section 4.5.2). |
| The map through the team's own Kakao modules | Worked on a physical Android phone and iPhone. |
| Every wireframe screen that a server route serves | Worked on a physical Android phone and iPhone. |
| Background position sending under a notification | Built; not verified on a phone. |
| The admin site, and flow tests that stand in for every external source | Worked against the real servers. |

Not reached:

- Checks that need a person are open: an Invite Link opened from a messenger, the background notification, and the shuttle line compared with a ride.
- Private Events, Private Zones, blocking and the AI chat were not built; their controls answer "준비 중이에요".

#### 4.5.2 Design changes based on what was learned

| **Earlier plan (0.1)** | **Now** | **Why** |
|---|---|---|
| Request and response over Redis between all servers | HTTP with secrets for one-to-one calls; Redis events only to the socket servers | One receiver, an answer and a timeout; the worker and match server need no Redis. |
| Recruiting, capacity and Join Policy on the Party | On the Quest; the Party is the group together now | Recruiting happens days ahead; sharing happens only while together. |
| Matching the moment enough requests exist, with an AI sentence per match | Rounds with placement first, then grouping; no sentence | An Open Quest with a free place is a better match; the sentence added no gradeable value. |
| Buildings from OpenStreetMap with generated ids | Places from the campus map with ids from the source; outlines from the national map | Ids must survive reloads; OpenStreetMap lacked outlines. |
| Dishes with prices | Menu lines as written | Only 114 of 303 lines were a dish with a price. |
| A strict Campus Boundary; sessions enforced at the next renewal | A 10 m margin; a sessions table read on every request | A phone's error put Users at the gate outside; sign-out must take effect at once. |
| Friends by Invite Link only; one time per class | Friend ID and requests added; 1 to 10 times per class | A code typed in person is the common case; real timetables meet twice a week. |

#### 4.5.3 Known limitations

- **Servers.** A socket opened with the token of an ended session stays until the token expires, at most an hour. Redis and PostgreSQL run without passwords until the hardening of Iteration 4. Collected posts are never read again, so a change at the source is missed. Vehicles are placed at stops only, and 14 Places have no outline. A tunnel address changes, while Invite Links and App Links need a fixed one.
- **App.** Background sharing and App Links are Android-only, and the map needs an ARM device. Friend states ("공강", "수업 중") and event announcers are still sample data. The Android 13 notification permission is not requested, and the legal texts are placeholders.

#### 4.5.4 The next iteration (as planned on 2026-10-09)

The Iteration 1 review (2026-10-07) found the prototype beyond expectations and the technical depth lacking: one main feature must hold a hard problem, ideally solved with AI; "AI-based Matching" is a weak key metric; Party and Quest confuse; and it must be clear whether the product is about real Friends or matched strangers. The direction below answers it and is confirmed at the Iteration 2 kickoff.

| **Planned for Iteration 2** | **Approach** |
|---|---|
| **Two words on screen.** The Quest is shown as "약속" and the Party as "파티", the 약속 while it runs. A Meetup is a proposed 약속. | A rename of the screens and pages; the server models stay. Friends come first, and the stranger path stays on the roadmap until beta data shows demand. |
| **The AI core: the Campus Reader.** One module turns a Korean notice into typed fields (times, a Place or "none", a confidence that publishes, drafts or discards) and a timetable screenshot into classes with rooms. | A vision-capable model with constrained JSON output behind a provider interface like `Grouping`, then deterministic validation and Place linking that may abstain. Measured as per-field precision and recall against the rules of section 3.6 on the same labelled set. |
| **The technical depth: the campus mobility model.** Free windows from the timetables, a slope-aware walking graph of the campus, and a planner that proposes a Place and a time window every member can reach before their next class. | A self-hosted routing engine (Valhalla on OpenStreetMap with elevation) behind a `WalkingTimes` interface, and a planner over members, Places and 5-minute slots that minimises the longest walk. Measured as walking-time error on held-out walks. |
| **Evaluation before the model.** 100 notices and 30 screenshots labelled twice, with a held-out split frozen before any prompt work. | `pnpm eval:events` and `pnpm eval:walks`, which a grader can run again. The Iteration 3 AI evaluation plan grows from this. |
| **Notifications and workflow.** Push notifications, the demo APK built in CI, and a demo video on a real phone every iteration. | A notification is the first message that must not be lost, so an outbox or a durable queue is decided then (decision 3). |

Open decisions:

- Whether the glossary term stays "Quest" with "약속" as its screen word. The code and its tests use the term.
- Which department seeds the beta, and whether the stranger path is built this semester.
- Which model provider runs the Campus Reader. Structured output and no training on user images are required.
- A fixed https host for Invite Links and App Links, which the cloud deployment of Iteration 4 gives.
- The provisional numbers (60-second rounds, 5 and 30 second uploads, the upload limits, the Collection times), each measured when its feature is tested on phones.

Deferred rather than dropped: the AI chat, Matching with AI, Private Events from a poster, organizer tools and study spaces.

## 5. Design Patterns (Iteration 5)

The patterns below are already applied in the code. Two of them are documented in detail in Iteration 5.

- **Strategy.** The Assistant's model port (`MODEL_PORT` in `main-server/src/assistant/adapter.ts`) is bound to an OpenRouter model in the server and to a scripted model in the tests, and the loop depends on the port only. Each feature of the Assistant is a definition of its own prompt and tools over it, so a later AI feature adds a definition and changes no other. `GoogleIdTokenVerifier` in the main server has the same shape, with `GoogleAuthLibraryVerifier` as its provider.
- **Adapter.** `Map` in `mobile/src/map/` is the one map interface that screens use. `native-map.tsx` and the `SnuNowMap` native module adapt the Kakao Maps SDK to it, and `plain-map.tsx` stands in where the SDK is missing, so a different map provider changes nothing in the screens. `native-ocr.ts` adapts the `snu-now-ocr` module's ML Kit answer to the reading pipeline in the same way.
- **Observer (publish and subscribe).** `SignalsService` in the main server publishes a signal without knowing who listens. `SignalsGateway` in the socket server delivers it to the Users' rooms, and the listeners in `mobile/src/live/` fetch again the lists that the signal names.
- **Idempotency key.** Requests that create a party, a step, a class or an event carry an `Idempotency-Key` from the app, and a handler marked `@Idempotent()` runs once for each key. `RedisIdempotencyStore` in `main-server/src/common/` keeps the records behind the `IdempotencyStore` interface of the NestJS module, each step as one atomic Redis script, so a request that is sent twice never creates a second party. A timetable version switch relies on it to resume with the same keys.
- **Singleton, through dependency injection.** `PrismaService`, the Redis connection and `SignalsService` in the main server are each created once by the NestJS container and injected where they are needed. No class builds its own dependencies, which is what lets a provider be swapped in one module.
