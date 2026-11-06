# SNU Now: Design Documentation

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026 · Version 3.0 (Iteration 3, 2026-11-06)

This page is for the development team: how the system is built, why, and what comes next. It describes the system as built and run at the end of Iteration 3, and since Version 2.0 it describes only what works end to end, in the app and on the servers. A part marked (off) is built but switched off in Production and on the Dev Server. Words with a capital letter, such as User, Friend and Place, are the terms of the Requirements and Specifications page (its section 5.1). A **party** (파티) is any gathering of Users: open to all on a Board (공개 파티) or among invited Friends (비공개 파티). The members of a party who share their locations now are its **active party** (활성 파티). A **Quest** is only an item of the User's to-do list (퀘스트, 내 퀘스트). Values marked *provisional* were chosen to make the system run and are expected to change.

**Names in the code.** The code, the API and the database keep their Iteration 1 names, so sections 3.1 to 3.4 use them: a party is a `Quest` (table `quests`), its members are its Holders (`quest_holders`), its steps (일정) are Sub Quests (`sub_quests`), and an active party is a `Party` (table `parties`). The to-do list is what `GET /quests` returns: the User's parties and today's classes (Class Quests). "ADR NNNN" refers to the architecture decision record of that number in `docs/adr/` of the repository.

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [System Architecture](#2-system-architecture): [architecture](#21-high-level-architecture), [mobile app](#22-inside-the-mobile-app), [patterns](#23-architectural-patterns), [libraries](#24-external-libraries-and-services), [decisions](#25-architectural-decisions-and-rationale), [main flows](#26-main-flows), [deployment](#27-deployment)
3. [Design Details](#3-design-details): [data model](#31-data-model), [where data lives](#32-where-data-lives), [API](#33-api), [messages](#34-real-time-messages), [visibility rule](#35-visibility-rule), [algorithms](#36-algorithms), [implementation decisions](#37-implementation-level-decisions), [modules](#38-modules-and-division-of-work)
4. [Design Patterns](#4-design-patterns-iteration-5) (Iteration 5)
5. [Findings, Design Changes and the Next Iteration](#5-findings-design-changes-and-the-next-iteration): Iteration 3

## 1. Document Revision History

| **Version** | **Date** | **Key changes** |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype. Servers call each other over HTTP, and only fan-out uses Redis events. The Quest carries recruiting and the Party is the group together now. Places come from open data with ids computed from their source. Sessions, Administrators and Friend IDs added. Data model, API and messages replaced by the implemented ones. Section 4 (findings, design changes, next iteration) written. |
| 2.0 | 2026-10-23 | **Retired:** the Meetup (a plan with a Friend is now a 비공개 파티). **Frozen:** AI matching and the match server, which keep running and are no longer developed. **Implemented:** the SNU Now AI assistant in the main server, calling a model through OpenRouter, with Proposals the User confirms; a timetable read from a screenshot on the phone; timetable versions; the 파티 tab, party form and room rebuilt after the wireframes; the week grid to 22:00. **DevOps:** the real servers run end to end; the Dev Server deploys `development` by itself once its server checks pass; Production runs on Amazon EKS in AWS and is deployed by per-server Release tags. **Document:** only what works end to end; gatherings called parties, the sharing group the active party and the to-do list Quests; architecture, flows, data model, API, messages and algorithms updated; a deployment section; Iteration 2 findings added, with Iteration 1's kept as history. |
| 3.0 | 2026-11-06 | **Implemented:** in the Assistant, 공강 파티 and 공강에 밥, with travel times from an offline walking table and logged shuttle times; a party to join looked for before one is recruited; 관정도서관 booking, with the library session kept on the phone. In the app, the 새내기 튜토리얼 and the 공부공간 layer. Collected posts kept as source posts and published after they are stored, with a same-event queue on the admin site. **Built and switched off:** the collection AI, the same-event title rule, the extra.snu collector and the tutorial's library check. **DevOps:** the app's JavaScript through EAS Update from Release tags; the APK built in CI. **Document:** updated to Iteration 3, with its findings; the findings of Iterations 2 and 1 no longer kept in the page (they stay in Versions 2.0 and 1.0); Design Patterns placed before the findings. |

## 2. System Architecture

### 2.1 High-level architecture

The mobile app talks to one API, the main server, and keeps one socket connection to the socket server; a call with one receiver goes over HTTP with a shared secret, and a signal that every socket server must deliver goes over Redis as an event. The main server owns the `main` database and calls the Assistant's model through OpenRouter (also for the collection AI, off) and Kakao's walking route API for walking routes; the match server, frozen (decision 19), has its own `match` database. Outside our servers, the app takes its JavaScript from EAS Update, reads its latest native build from a GitHub Release and calls 관정도서관's booking site itself (decision 18).

![High-level architecture: the mobile app and the admin site call the main server; the socket server pushes to the app; the worker server posts collected data to the main server; the frozen match server and the main server call each other; the main server uses Redis, PostgreSQL, the Kakao walking route API and OpenRouter; the app also takes its JavaScript from EAS Update, reads its latest native build from a GitHub Release and calls 관정도서관's booking site](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/design/arch-system.png)

**Figure 1.** High-level architecture. Solid arrows are requests and connections, and the dashed arrow is the Redis events. A dashed border marks the match server as frozen. The system runs in three places: a laptop, the Dev Server and Production (section 2.7).

| **Component** | **Responsibility** | **Owns** |
|---|---|---|
| **Mobile app** | The map, Avatars and every screen. Uploads the User's position in the foreground and, on Android, in the background. When a signal arrives, fetches again the lists its name maps to. Reads a timetable screenshot on the phone, keeps timetable versions, and keeps the conversation with the Assistant. Calls 관정도서관's booking site as the User, from its own web views, for the library cards and the library's seats on the 공부공간 layer. Takes its JavaScript from EAS Update and, at start, offers a newer native build. | Tokens, consent and preferences, timetable versions, the library session and the Assistant's conversation (section 3.2). |
| **Admin site** | Manages Drafts and events, with each event's publication route and the same-event queue; Places and Collection status; friendships between Users; and Administrators. | Nothing. The token is an HttpOnly cookie. |
| **main-server** | The only API: sign-in and sessions, Administrators, Friends, parties and active parties, Location Sharing and the visibility rule, timetable and campus data, the 새내기 튜토리얼, the Assistant and the frozen AI 매칭 (its modules: section 3.8). Receives collected data, keeps every post, and publishes what its rules pass. Publishes signals. | The `main` database; positions, vehicles, idempotency records and the Assistant's daily message counts in Redis; the token signing key; the OpenRouter key and the Kakao REST key. |
| **socket-server** | Verifies the token on connect, keeps a room per User and per session, and delivers positions, signals, session endings and shuttle vehicles. | Nothing. |
| **worker-server** | Collects menus, events, shuttle stops and vehicles on a schedule and hands them to the main server; reports failures. Its extra.snu collector (off) reads that site's programmes in a headless browser. | Nothing. |
| **match-server** | AI 매칭, frozen (decision 19). In rounds, it places waiting requests into open parties of the same size, groups the rest by shared interests, and asks the main server to make each party. | The `match` database: matching requests and matches. |

### 2.2 Inside the mobile app

![Layers of the mobile app: screens, feature modules, then the map component, timetable reading, library client, update check, socket client, API client, position sending and sign-in module, over the native map, OCR and cookie modules and the web views, the servers, 관정도서관's booking site, EAS Update and the GitHub Release, phone storage (written by the sign-in module, the library client and the feature modules), Google Identity, the Kakao Maps SDK and ML Kit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/design/arch-app.png)

**Figure 2.** Inside the mobile app: screens, feature modules, and the clients and native modules between them and the outside.

No screen calls the native map, the text recognizer, a web view, the socket or the network directly. The map component is the only part that names a map provider: the Android module is a local Expo module in Kotlin around the Kakao Maps SDK, and the iOS module is the same interface in Swift. The OCR module is a second local Expo module, in Kotlin and Swift, around Google ML Kit's Korean text recognizer, whose model is bundled in the app; `native-ocr.ts` is the one file that calls it, and everything after the recognized text is TypeScript (section 3.6.4). At start the update check reads `app-version.json` from a GitHub Release and offers a newer native build; the JavaScript itself comes from EAS Update (section 2.7). In Expo Go and in tests a plain ground stands in for the map. Server state lives in a query cache: a change signal carries only its name, which the app maps to the lists it fetches again, and a pushed position replaces one entry.

The library client is the only part that calls 관정도서관's booking site. The User logs in on a login web view, and every library call, read or write, runs as one fixed script in a hidden web view on the site's own origin, so the browser adds the session cookie itself and no app code reads it (decision 18). Signing out, or the app's session ending, logs out of the site and clears every web-view cookie through the third local Expo module, `snu-now-web-cookies`, which can only clear them.

### 2.3 Architectural patterns

- **Client-server.** The app and the admin site are clients of the main server, so who may see whom is enforced in one place that a phone cannot change.
- **Microservices with one database per service.** main-server owns `main` and match-server owns `match`; the socket and worker servers own no data. Ids are copied without foreign keys between servers, so a change in one server's tables cannot break another.
- **HTTP for one receiver, publish and subscribe for fan-out.** A call that needs an answer is simplest over HTTP; an event that every socket server must see is simplest over a channel.
- **Signal and fetch.** A change signal carries no content and the app fetches the item again, so authorisation stays in the API and a lost signal only delays a screen update. Only positions and shuttle vehicles are pushed with coordinates.
- **Adapter in front of a provider.** The map component hides the map SDK, the OCR module hides ML Kit, and the library client reaches the booking site through one transport. In the Assistant, `adapter.ts` is the one file that knows the AI SDK, and the loop runs over a model port bound to OpenRouter or, in the tests, to a scripted model (see section 4).
- **Tools between the model and the data.** The model passes the User's words and the server decides what they refer to. The Assistant's tools return candidates instead of letting the model name an id, return only data that matches the request or say there is none, and check a Proposal against the same rules as the party form. The model never writes anything: a Proposal becomes a party only when the User makes it in the app, and a library card writes to the library only when the User presses its confirm button.

### 2.4 External libraries and services

| **Area** | **Libraries and versions** | **Used for** |
|---|---|---|
| All projects | Node.js 24, pnpm 12.6, TypeScript 6.0, oxlint 1.85, Prettier 3 | Runtime, one lockfile per project, strict typing, one lint and format configuration. |
| Servers | NestJS 12.1 with `microservices`, `websockets` (Socket.IO 4.8), `schedule`, `jwt` and `idempotency` 0.0.1 (pinned); Zod 4.6; `google-auth-library` 11.1; `ioredis` 6.0; cheerio 1.2; Playwright 1.64 with headless Chromium; `yaml` 2.9 | The servers: Redis transport, sockets, scheduled Collections, ES256 tokens, repeatable creating requests, validation, ID token verification, HTML parsing in the worker, a browser for extra.snu's pages (off), the tutorial and the 관정도서관 space list read from YAML files. |
| AI | Vercel AI SDK 7.0 (`ai`), `@openrouter/ai-sdk-provider` 3.1, OpenRouter | The Assistant's loop of model and tool calls; one call with a fixed answer schema that reads a collected post's time and place, and one that chooses among same-event candidates (both off). One model serves all of them, chosen by configuration (`ASSISTANT_MODEL`, an OpenRouter model id): Claude Haiku 5.5 (`anthropic/claude-haiku-5.5`) on the Dev Server and in Production. |
| Data | PostgreSQL 18, Prisma 7.10.0 (pinned), Redis 8 | The `main` and `match` databases, migrations with partial indexes and CHECK constraints; events, positions, vehicles, idempotency records and the Assistant's counts. PostGIS 3 is installed and unused. |
| Mobile app | Expo SDK 57, React Native 0.86 (New Architecture), Expo Router, TanStack Query 5, `expo-location`, `expo-task-manager`, `expo-secure-store`, `expo-image-picker`, `expo-updates`, AsyncStorage 2.2, `socket.io-client` 4.8, `react-native-nitro-google-signin` 2.3, `react-native-webview` 13.16 | Screens, the query cache, position sending in the foreground and in the background, token storage, picking a screenshot, the app's JavaScript from EAS Update, timetable versions, the socket, Sign in with Google through Android Credential Manager, 관정도서관's booking site in web views that keep its session on the phone. |
| Text recognition | Google ML Kit Text Recognition v2, Korean (Android `text-recognition-korean` 16.0.1, iOS `GoogleMLKit/TextRecognitionKorean` 9) | Reading a timetable screenshot on the phone, through the team's OCR module. The model is bundled; nothing is downloaded or sent. |
| Map | Kakao Maps SDK (Android 2.15, iOS 2.12), Kakao walking route REST API | The map, through the team's native modules (ARM devices only); walking routes, 1,000 free calls a day. |
| Admin site | Next.js 16.3, React 19.2, Tailwind 4, Google Identity Services, Kakao Maps JavaScript SDK | The admin site and its position picker. |
| Tests | Vitest 4.1, Testcontainers 12.1, Jest (jest-expo), Playwright 1.64, Maestro 2.11 | Vitest: server, worker, admin and end-to-end tests; Testcontainers: real PostgreSQL or Redis containers for the main, socket and match servers; Jest (jest-expo): app tests; Playwright: the admin site in a browser (`flow-tests`); Maestro: app flows on the Android emulator. Test plans and results: Testing Documentation. |
| Deployment | Docker Compose and Caddy (Dev Server); Terraform, Amazon EKS (Kubernetes 1.37), RDS for PostgreSQL 18, ECR, Application Load Balancer through the AWS Load Balancer Controller, ACM, Route 53, Parameter Store; GitHub Actions; EAS Update (eas-cli 26.0.0) for the app's JavaScript, GitHub Releases for the Android APK | Section 2.7. |
| Data sources | The SNU event list and extra.snu (off); the Co-op, dormitory and veterinary college menu pages; the shuttle operator's route page and vehicle endpoint; 관정도서관's booking site (`k-rsv.snu.ac.kr`). Seed data from the SNU campus map, OpenStreetMap, 국토지리정보원 and SRTM 30 m elevation; files written by hand for restaurants, study spaces, facility booking pages and departments' colleges. | Collected by the worker, except 관정도서관's booking site, which only the phone calls, in the User's own session. Seed data is loaded at start; the walking table is built from it by hand (`pnpm walking:build`), and the shuttle's times from logged vehicles (`pnpm shuttle:derive`). |

### 2.5 Architectural decisions and rationale

Each decision names what was chosen, why, and, where there was one, what was not chosen.

1. **Six independent projects, no shared package.** Message shapes are written twice, and each server validates what it receives over HTTP. Independence of dependencies, deployment and data was put above sharing code. *Not chosen:* a monorepo with a shared types package.
2. **HTTP between servers; Redis events only from the main server to the socket servers.** Each call between servers has one receiver and needs an answer and a timeout, and the worker then needs no Redis. *Not chosen:* request and response over Redis for everything.
3. **A signal may be lost; data that must arrive is sent again.** A lost signal only delays a screen, because the app fetches on connect, on reconnect and on returning to the foreground. A Collection that fails is repeated by the next scheduled one, and a post whose publication did not finish is taken up again at the next Collection of its source. *Not chosen:* a transactional outbox or a durable queue, to be reconsidered when notifications arrive.
4. **Positions and shuttle vehicles are pushed with coordinates; everything else is signal and fetch.** Avatars must move within seconds, while everything else changes slowly. The app polls only for a group study room request: the requester's card fetches it every 3 seconds, besides the signal, until the room is booked or the request ends.
5. **Rules that must hold under concurrent requests are enforced by PostgreSQL:** partial unique indexes, CHECK constraints and row locks. Two requests can both pass a check in code before either writes. *Not chosen:* rules in code only.
6. **Only the latest position is kept, in Redis, for 10 minutes.** Only the newest position matters, no history is the more private choice, and state that is replaced every few seconds does not belong in a table. Shuttle vehicles are kept the same way for 60 seconds.
7. **The Campus Boundary and the Place at a point are computed in server code, not with PostGIS.** One boundary and the outlines of 216 Places need no spatial index.
8. **Reference data comes from open sources and keeps its ids.** Places come from the SNU campus map (224), OpenStreetMap (2) and the national map (4), outlines mostly from 국토지리정보원, and a Place's id is the UUID v5 of its source id. Korean map services forbid storing their data, OpenStreetMap had too few outlines, and seed data reloaded at every start must keep its ids (ADR 0002).
9. **Sign in with Google through Credential Manager, restricted to `snu.ac.kr`, with one session per User.** The server verifies the ID token's signature, audience, expiry, verified e-mail and hosted domain. The access token lasts 1 hour and is signed with ES256, so the socket server verifies it with the public key alone; the refresh token lasts 30 days and rotates. Sessions are a table read on every request, so signing in elsewhere or signing out takes effect at once. Administrators are a separate table with their own Google client. *Not chosen:* the deprecated legacy Google SDK, a shared signing secret, sessions in Redis, Administrators as a flag on the User.
10. **The party carries recruiting; the active party is the group together now.** The party (`Quest`) holds the Leader, capacity, Join Policy, Board and members. An active party (`Party`) is started by hand, one per User and one running per party. People recruit days ahead and share location only while together. *Not chosen:* recruiting on the active party, or one object for both.
11. **Collected text is kept as written when the parser is unsure.** A meal is the lines of the page's cell, priced only when certain: only 114 of the first 303 lines were a dish with a price (ADR 0001). A notice is published by rules only when its start time and exactly one Place are certain, and is otherwise a Draft with the original text: 13 of the first 82 posts were published.
12. **A plan with a Friend is a 비공개 파티.** The Meetup, a separate proposal between two Friends, is retired. A User makes a party with the Join Policy private and invites the Friend, so a plan with a Friend has the same room, steps, active party and to-do item as any party. *Not chosen:* keeping the Meetup beside parties, which gave a User two ways to plan and two lists to read.
13. **The Assistant is a module of the main server on a thin model library, and it is stateless.** The Vercel AI SDK, through OpenRouter, runs only the loop of model call, tool call and answer. Each tool is a Zod schema and a plain function called as the signed-in User. A capability such as 공강 파티 or 관정도서관 booking joins the one chat as a module of tools and a prompt fragment, since a User has one input bar (ADR 0009). The app keeps the conversation and makes each Proposal after 만들기, so the server stores none of it and never waits for a person. *Not chosen:* LangChain or LangGraph (ADR 0005); conversations on the server; a router in front of the chat.
14. **A timetable screenshot is read on the phone, by structure.** ML Kit's on-device recognizer gives the text and its boxes, and the team's pipeline finds the grid, the coloured blocks and the times from the picture itself, in light and dark mode alike. ML Kit's confidence decides nothing except whether a room is linked to a building, and what is uncertain is left out rather than guessed. The image never leaves the phone and costs no model call. *Not chosen:* a vision model on a server, which would send a student's screenshot to a provider; dropping text by confidence, which removed real classes and which iOS does not report.
15. **Timetable versions live on the phone; the server keeps only the current one.** Switching rewrites the server's timetable through the existing routes, so Class Quests and the map needed no server change. *Not chosen:* versions on the server, which would have needed new tables and routes in Iteration 2.
16. **Two deployments with two models of deployment.** The Dev Server pulls `development` and runs Docker Compose, because GitHub cannot reach the course servers and they cannot run Kubernetes (ADR 0003, ADR 0004). Production runs on Amazon EKS in AWS, and GitHub Actions pushes each Release to it: one server, the admin site, or all of them (ADR 0006); the app's bundle goes to EAS Update (decision 17). *Not chosen:* Argo CD pulling into the cluster, k3s on one instance, Amazon ECS, or Production on a course server, which has no HTTPS on its own domain.
17. **The app's JavaScript reaches phones through EAS Update, from the same Release tags as the servers.** Most changes to the app are JavaScript, and each used to need an APK built by hand and installed again by every tester. An `all` Release publishes the bundle only after the servers and the admin site have rolled out, so that a bundle never calls a server that is not there yet, and a bundle reaches only the native builds it fits (section 2.7). *Not chosen:* a new APK for every change; EAS Build for the native builds, which are made in GitHub Actions for Android and by hand on a Mac for iOS.
18. **A third party's session stays on the phone.** 관정도서관's booking site knows the User only by a session cookie. Every library call runs in a web view on the site's own origin, so no app code reads the cookie and no server or model holds it (section 2.2). The server proposes a booking as a card, and the phone sends it only when the User confirms. *Not chosen:* a server-side proxy that logs in for the User, which would put the User's school session on our server; reading the cookie into the app's own requests (ADR 0012).
19. **AI 매칭 and the match server are frozen.** They keep running in every deployment and are still tested, but get no new work and no story describes them. The Iteration 1 review found AI-based Matching a weak key metric, and Friends come first. *Not chosen:* removing them now (PR #126, closed and put off at the team's request).

### 2.6 Main flows

**Sign-in.** The app obtains a Google ID token through Credential Manager and posts it. The main server verifies it, creates the User with a Friend ID on the first sign-in, ends a session that is open on another phone, and answers an access token and a refresh token. The socket connects with the access token and joins the User's and the session's rooms. After an hour a 401 triggers one refresh and one retry. A session ended elsewhere answers `SESSION_REPLACED`, and the app shows "다른 기기에서 로그인했어요".

**The Assistant answers and proposes a party.** User A has one Friend named 민수 and writes "내일 12시에 비공개로 민수랑 밥". The app sends the conversation it keeps, at most the latest 20 messages, with the values of the last Proposal. The model chooses among 24 tools and may call several before it answers, within the limits of section 3.6.1.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/design/flow-assistant.png" alt="Sequence diagram: the Assistant chooses among 24 tools, finds 민수 and proposes a 비공개 파티 at 12:00" width="100%">

**Figure 3.** The Assistant answers and proposes a party.

Pressing 만들기 on the Proposal card runs the party form's own requests: `POST /quests/own`, or `POST /quests` and then `PATCH /quests/{id}` for a party that goes to an event (and a step when it meets before the event), then one invitation for each Friend. 수정 opens the party form filled with the Proposal instead. Once made, a Proposal at a Place whose facilities are booked online shows 시설 예약하기, which opens that booking page; the Assistant books nothing itself.

Without a Place or a single clock time, "내일 점심 민수랑 밥" is 공강에 밥: the Assistant finds the time A and 민수 share with `findMealRestaurants` and shows restaurant cards, whose 파티 만들기 opens the party form filled with a 비공개 파티 at that restaurant. 공강 파티, the search for a party to join before one is proposed, and the library cards work the same way: candidates first, and nothing written until A presses a button (section 3.6).

**An active party, and positions on the map.** User A starts the active party of a party that A and B are in.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-party-positions.png" alt="Sequence diagram: an active party, and positions on the map" width="100%">

**Figure 4.** An active party and positions on the map.

**An Invite Link, and a private party with the new Friend.**

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-invite-private-party.png" alt="Sequence diagram: an Invite Link, and a private party with the new Friend" width="100%">

**Figure 5.** An Invite Link and a private party with the new Friend.

**Campus services.** The worker posts each Collection to the main server, which stores it and serves it to the app. A post of events is stored once as a source post; after the main server has answered the worker, a separate step publishes the events the rules can read, and the rest stay Drafts for an Administrator. Shuttle vehicles are pushed over the socket every 15 seconds in service hours.

### 2.7 Deployment

The same servers run in three places. On a laptop, `compose.yaml` starts every server, PostgreSQL and Redis with Docker Compose, for development and the flow tests. The **Dev Server** runs the `development` branch, and **Production** is what user testing, the beta test and the final demo reach. The match server, frozen, runs in all three.

![Deployment: GitHub, the Dev Server pulling development and running Docker Compose behind a Caddy proxy with the Demo Data jobs, and Production on Amazon EKS in AWS behind a load balancer for the API and the admin site, with the match server in both, RDS, ECR and Parameter Store, deployed by the Release workflow, which also publishes the app's bundle to EAS Update and its APK and app-version.json to GitHub Releases, both of which the app checks at start](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/design/arch-deploy.png)

**Figure 6.** The three places the servers run, and how Releases reach them.

- **Dev Server.** Server B of the course servers, at `http://swpp26t09.147-46-242-174.sslip.io`. It pulls `development`, deploys only after the CI checks of its servers and the flow tests pass, and checks its health through Caddy, the proxy in front. Its Demo Data lets every feature be tried: sample Users, Global Events and parties are rewritten around today every night at 04:00 in Seoul, and a walker keeps uploading moving Avatars and, outside the shuttle's service hours, shuttle vehicles. Its menus are the real collected ones. The admin site is not deployed there.
- **Production.** Amazon EKS in AWS's Seoul Region, built with Terraform: two `t4g.small` nodes run two main and two socket servers, the worker, the match server, the admin site and Redis, and the `main` and `match` databases are on RDS for PostgreSQL 18. One Application Load Balancer with an ACM certificate answers `https://api.snunow.com` and `https://admin.snunow.com`. Network policies deny all traffic by default. Production starts with only the seed data and never carries Demo Data.
- **Releases.** A tag `snunow/<target>/YY.MM.DD-N`, for one server, the admin site, the app or `all`, starts the Release workflow. It waits for CI on the tagged commit; for a server or the admin site it then pushes the images to ECR and reads the secrets from Parameter Store. It reaches AWS through an OpenID Connect role, so GitHub holds no AWS key. Different servers may run different Releases.
- **App updates.** The app takes its JavaScript and images from EAS Update, on the `production` channel. Its runtime version is a fingerprint of its native part, so an update reaches only matching builds. An `app` or `all` Release publishes the bundle, `all` only after the servers and the admin site roll out. A native change needs a raised `version` in `app.json`; the Release then builds the Android APK and updates `app-version.json`, which names the latest native build, and an app older than it asks the User to update at start.

## 3. Design Details

### 3.1 Data model

Every identifier is a UUID generated by the database, except a Place's id (decision 8) and three tables keyed by what they belong to: `tutorial_progress` by its User, `tutorial_quest_progress` by its User and quest, and `room_consents` by its room request and User. The `main` database has 35 tables after 26 migrations. The `meetups` table stays from Iteration 1 and nothing reads or writes it since the Meetup was retired; figure 7 leaves it out. The match server's `match` database has two tables, `matching_requests` and `matches`, for the frozen AI 매칭.

![Data model: users with sessions, friendships, invite links and tutorial progress; parties (quests) with their holders, steps (sub_quests) and active party (parties) with its members; room requests with their consents and notices; timetable classes and class times; places; global events with the collected posts and sessions they came from, and the AI's judgements and same-event answers](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/design/data-model.png)

**Figure 7.** The main tables of the `main` database and how they relate.

| **Tables** | **Main columns** | **Notes** |
|---|---|---|
| `users` | `google_subject`, `name`, `department`, `hashtags`, `friend_id`, `master_switch_on`, `student_number`, `registered_name`, `affiliation` | The Master Switch is off by default. The 학번 (nine digits) and 학적상 이름 serve only booking a group study room at 관정도서관 (section 3.6.3). 소속 is 학부, 대학원 or 교환학생. |
| `sessions`, `refresh_tokens` | `user_id`, `ended_at`; the token's hash | One open session per User. |
| `friendships` | `user_a_id`, `user_b_id`, `accepted_at`, `user_a_sharing`, `user_b_sharing` | A null `accepted_at` is a Friend request. One sharing switch per side. |
| `invite_links` | `sender_id`, `token_hash`, `expires_at`, `used_at` | Valid 24 hours, used once. |
| `global_events` | `title`, `starts_at`, `place`, `latitude`, `longitude`, `state`, `version`, `publication_route`, `needs_administrator` | draft, published, cancelled or discarded. The publication route says whether an Administrator, the rules or a judgement published it. A collected event's post is in `source_posts`; the old `post_number` and `source_url` are read by nothing. |
| `source_posts`, `source_post_sessions` | `source`, `key`, `address`, `links`, `step_finished_at`; `number`, `global_event_id`, `attached_by`, `held_for` | One row per collected post, kept whatever becomes of its events, so that the next Collection does not bring a discarded event back. Each numbered session of a post (회차, not a sign-in session) links to its Global Event: its own, or one a rule, the AI or an Administrator attached it to as the same event. `held_for` says why a session waits for an Administrator. |
| `judgements`, `same_event_answers` | `source_post_id`, `attempts`, `outcome`, `sessions`, `model_id`; `starts_at`, `asked_event_ids`, `chosen_event_id`, `outcome` | The AI's reading of a post the rules left as Drafts, in at most two tries, and its answer, asked at most once, to which stored event a session repeats (off, section 3.6.6). Only Administrators see them. |
| `quests` (parties) | `leader_id`, `global_event_id`, `title`, `capacity`, `join_policy`, `board`, `description` | Capacity 1 to 8. `board` is null exactly when the Join Policy is private (`closed` in the code; a 비공개 파티). |
| `quest_holders`, `sub_quests`, `sub_quest_progress` | `quest_id`, `user_id`, `joined_at`; `starts_at`, `place_id`, a point or only words, `attending`; `done_at` | A party's members, its steps ("일정") and each member's progress. At most one step attends the party's Global Event. |
| `parties`, `party_members` (active parties) | `quest_id`, `leader_id`; `user_id`, `sharing` | One running active party per party, and one per User. |
| `quest_join_requests`, `quest_invitations` | `quest_id`, `user_id` | Waiting join requests and invitations, one per party and User. The same two tables for active parties stay from Iteration 1; no client uses them now. |
| `timetable_classes`, `class_times` | `course_name`; `weekday`, `start_time`, `end_time`, `place_id`, `room` | 1 to 10 times per class, at most 15 classes. Only the current timetable version; the others are on the phone (section 3.6.4). |
| `tutorial_progress`, `tutorial_quest_progress` | `enabled_at`, `stopped_at`, `finished_at`, `row_hidden_at`; `quest_key`, `started_at`, `completed_at`, `completed_by` | The 새내기 튜토리얼: one row per User who has one, and one per quest the User started. The quests themselves are in `content/tutorial.yaml`; a tutorial quest is not a party. |
| `room_requests`, `room_consents`, `room_notices` | `quest_id`, `requester_id`, `space_id`, `date`, `start`, `minutes`, `status`; `user_id`, `consented`; `user_id`, `text` | A request to book a group study room at 관정도서관 with companions, the other members of a party; its status is gathering, ready, booked, cancelled, dissolved or expired. A consent is for that request only and is deleted when the request is booked or ends; a notice is deleted once seen. No 학번 is copied into them. |
| `places` | `origin`, `number`, `name`, `outlines` | 230 Places. |
| `restaurant_days`, `menu_lines` | the line as written; kind, name and price when sure | Decision 11. |
| `shuttle_routes`, `shuttle_stops`, `collection_statuses`, `administrators` | the route line and its stops; last success and failure per source; e-mail |   |

Rules the database enforces, so that they hold when two requests arrive at the same moment:

| **Rule** | **How it is enforced** |
|---|---|
| One active party per User, one running active party per party, one open session per User | Unique or partial unique indexes |
| A party or an active party never exceeds its capacity | The row is locked and the count checked inside the transaction |
| One party per Global Event per User | Unique (`user_id`, `global_event_id`) in `quest_holders` |
| An Invite Link is used once | A conditional update of `used_at` in the friendship's transaction |
| A cancelled invitation admits nobody | Accepting checks, under the party's lock, that the invitation still exists |
| A party recruits in public only with a Board | CHECK `(board IS NULL) = (join_policy = 'closed')` |
| A collected post is stored once, so a discarded event's post does not come back | Unique (`source`, `key`) in `source_posts` |
| A room request follows its party's members | The party's row, then the request's, are locked before each change |
| Two Administrators do not overwrite each other | `version` compared in the write |

### 3.2 Where data lives

| **Data** | **Where** | **Kept for** |
|---|---|---|
| Users, sessions, friendships, Invite Links, parties, active parties, Global Events and the posts they were collected from, the current timetable, menus, tutorial progress, room requests, Places and their outlines, the shuttle's route line and stops (loaded from files in the repository at every start) | PostgreSQL `main` | Until removed or replaced; a room request's consents until it is booked or ends, a notice until it is seen |
| The Campus Boundary, the walking table, the shuttle's times, the Place of each restaurant, the study spaces, the facility booking links, the 관정도서관 catalogue and the tutorial's content | Files in the repository, read once by the server | Permanent |
| Latest position per User | Redis, `position:<userId>` | 10 minutes; cleared at once when the switch goes off, the position is off campus or the session ends |
| Latest shuttle vehicles; idempotency records | Redis | 60 seconds; 24 hours |
| The count of the Assistant's messages per User and day | Redis, `assistant:messages:<userId>:<date in Korea>` | 2 days |
| Tokens; consent, the background choice, and the course level and gender given at Onboarding | The phone's secure storage; app storage | Until sign-out; until cleared |
| Timetable versions other than the current one | The phone's app storage, under the User's id | Until deleted; a sign-out keeps them for that User on that phone |
| The library session; the booking number of each room request booked on the phone | The phone's web-view cookie jar, which no app code reads, with a "logged in" flag in app storage; app storage | Until 로그아웃 in 내 정보, sign-out or the forced end of the app's session (decision 18) |
| The conversation with the Assistant | The app's memory | Until 새 대화 or the app restarts |
| **Location history, walking routes, Class Quests, timetable screenshots, conversations with the Assistant on the server, 관정도서관's replies** | **Never stored** | Routes are answered `no-store`; Class Quests are computed from the timetable when read; a screenshot is read on the phone and never sent; the server keeps no message of a conversation and logs none; the library's seats and bookings go from the library to the phone only, which keeps no more than a booking number |

### 3.3 API

Every route is served by the main server as JSON over HTTP, with the access token in the `Authorization` header. Five creating requests require an `Idempotency-Key`: making a party with `POST /quests/own`, adding a step or a class, entering an event and making a room request. Access: **U** a signed-in User, **A** an Administrator, **W** the worker's token, **M** the match server's token, **P** public. In the routes a party is a Quest and an active party is a Party (see the top of this page).

| **Area (access)** | **Main routes** |
|---|---|
| Sign-in (P, U) | `POST /auth/google`, `POST /auth/refresh`, `POST /auth/sign-out`, `POST /lobby` |
| Profile (U) | `GET /users/me/profile`, `POST /users/me/onboarding`, `PATCH /users/me/profile`, `PUT /users/me/master-switch` |
| Location (U) | `POST /positions` (answers whether off campus), `GET /positions` (what the viewer may see now) |
| Friends (U) | `GET /friend-ids/{id}`, `POST /friend-requests`, `GET /friend-requests`, `POST /friend-requests/{id}/accept` (also `decline`, `cancel`), `GET /friends`, `DELETE /friends/{userId}`, `PUT /friends/{userId}/sharing`, `POST /invite-links`, `GET /invite-links/{token}`, `POST /invite-links/{token}/accept` |
| Parties (U) | `POST /quests` (go to an event), `POST /quests/own` (make a party), `GET /quests` (the to-do list, with today's Class Quests), `GET /quests/recruiting` (the Boards), `GET /quests/{id}`, `PATCH /quests/{id}`, `POST /quests/{id}/join`, `DELETE /quests/{id}` (leave), `DELETE /quests/{id}/holders/{userId}`, `PUT /quests/{id}/leader`, `POST /quests/{id}/end`; steps under `/quests/{id}/sub-quests`, each marked with `done`; join requests under `/quest-join-requests` and `/quests/{id}/join-requests`; invitations under `/quests/{id}/invitations` (also `DELETE` to cancel) and `/quest-invitations` (`accept`, `decline`) |
| Active parties (U) | `POST /parties`, `GET /parties` (those the User can see and is not in), `GET /parties/mine`, `POST /parties/{id}/join`, `PUT /parties/mine/sharing`, `DELETE /parties/mine/members/{userId}`, `POST /parties/mine/leave`, `POST /parties/mine/end` |
| Assistant (U) | `POST /assistant/messages`: the latest messages and what the app can show (`clientCapabilities`, `library` for library cards) in, the reply (text, map buttons, cards, at most one Proposal) out. 429 over the daily limit, 503 whenever the Assistant cannot answer. |
| Tutorial (U) | `GET /tutorial` (the 새내기 튜토리얼), `POST /tutorial/enable` (also `stop`, `hide-row`), `POST /tutorial/quests/{key}/start` (also `complete`); each `POST` answers as `GET /tutorial` does |
| Group study rooms (U) | `POST /library/room-requests` (with Friends, which makes a 비공개 파티, or with a party the User is in), `GET /library/room-requests`, `GET /library/room-requests/{id}` (which the requester's card polls), `GET /library/room-requests/{id}/companions` (the only reply with a 학번, answered `no-store`), `POST /library/room-requests/{id}/consent` (also `decline`), `POST /library/room-requests/{id}/result` (also `cancelled`), `POST /library/room-notices/{id}/seen`. The phone books with 관정도서관 itself and reports the result (decision 18). |
| Campus data (U) | `GET /timetable/classes` (also `POST`, `PUT`, `DELETE` one class, and `DELETE` of the whole timetable, which a version switch uses), `GET /places`, `GET /places/search`, `GET /places/at`, `GET /global-events`, `GET /menus`, `GET /shuttle`, `GET /shuttle/vehicles`, `GET /walking-route`, `GET /study-spaces` (the 공부공간 layer, each space marked usable or not for the User) |
| Administrative (A) | `POST /admin/auth/google` (P), `POST /admin/auth/sign-out`, `GET /admin/auth/me`, `GET /admin/global-events` (also `POST` to enter one), `GET /admin/global-events/{id}` (also `PATCH`), `POST /admin/global-events/{id}/publish` (also `discard`, `cancel`, `acknowledge`), `GET /admin/global-events/unsettled-posts`, `GET /admin/global-events/queue` (the same-event queue) with `POST /admin/global-events/queue/{sessionId}/attach` (also `publish`), `GET /admin/global-events/{id}/sessions` with `POST /admin/global-events/sessions/{sessionId}/detach`, `GET /admin/places`, `GET /admin/collection-statuses`, `GET /admin/users` with `GET /admin/users/{id}/friends`, `POST /admin/friendships` (also `DELETE`), `GET /admin/administrators` (also `POST`, and `DELETE` of one) |
| AI 매칭, frozen (U, M) | `POST /matching-requests`, `GET /matching-requests`, `GET /matching-requests/{globalEventId}`, `POST /matching-requests/{globalEventId}/withdraw`; for the match server, `POST /matching-requests/standing`, `/eligible-quests` and `/placements`, and `POST /matches/{matchId}/quest` |
| Collection (W) | `POST /menus/collected`, `POST /global-events/collected`, `POST /global-events/stored-posts` (which posts are stored already), `POST /shuttle/stops/collected`, `POST /shuttle/vehicles/collected`, `POST /collections/failed` |

A refusal carries a code such as `QUEST_FULL`, `PARTY_EXISTS_FOR_QUEST`, `MASTER_SWITCH_OFF` or `INVITE_LINK_USED`. The app turns each code into Korean words. Left out of the table: the health checks, the Android asset links, `GET /users/me`, which only the flow tests call, and the routes kept from Iteration 1 that no client calls now: the active party's own join requests, invitations, edit and Leader change.

The Assistant's request holds `messages`, the conversation so far with the User's new message last, and `clientCapabilities`. An Assistant message sent back carries its `cards` by `kind` and `id`, and its `proposal`; only the last Proposal is sent back, with its Global Event by `id` and `title`. The reply holds `text`, `mapButtons` (`dining`, `shuttle`), `cards` (at most 20, of kind `quest`, `globalEvent`, `restaurant` or `library`) and `proposal`, null or one Proposal. A Proposal holds `title`, `description`, `joinPolicy`, `board`, `capacity`, `startsAt`, `place`, `globalEvent` and `invitees`.

### 3.4 Real-time messages

| **Socket event** | **Carries** | **Sent to** | **The app** |
|---|---|---|---|
| `position`, `position-removed` | User id, coordinates and time; User id | The viewer's room | Glides the Avatar; removes it at once |
| `quests-changed`, `party-changed`, `friends-changed`, `matching-changed`, `room-requests-changed` | Nothing | The User's room | Fetches the named list again: parties and the to-do list, the active party, Friends, the User's AI 매칭 requests, the User's group study room requests |
| `global-events-changed`, `shuttle-vehicles-updated` | Nothing; the vehicles | Everyone | Fetches events again; replaces the vehicles while the layer is on |
| `session-ended` | `SESSION_REPLACED` when replaced, otherwise nothing | The session's room | Signs out, with "다른 기기에서 로그인했어요" when replaced |

Over HTTP every receiver validates the message against a schema; the socket server trusts the main server's Redis events. The worker's posts are answered once stored; for collected events, the step that publishes them runs after the answer, so the worker never waits for it. The next scheduled Collection repeats lost data.

### 3.5 Visibility rule

One service answers "may this viewer see this subject now?", and every push and every read of positions asks it:

1. No, if the viewer's or the subject's Master Switch is off.
2. No, if the subject has no position stored in the last 10 minutes, or is outside the Campus Boundary.
3. Yes, if a friendship or a common active party exists with its switch on at both ends.
4. Otherwise no. Being in the same party is not a relationship; only its active party is.

So one active relationship is enough, sharing is always mutual, and "hidden", "switched off" and "unrelated" look the same to a viewer. Any change that ends visibility sends `position-removed` at once. A position that is simply not renewed expires without a message: the app itself dims an Avatar after 2 minutes and removes it at 10.

### 3.6 Algorithms

Two parts in use are built around AI: the Assistant's turn, around a language model, and the reading of a timetable screenshot, around an on-device text recognizer. A third, the collection AI, is built and switched off (section 3.6.6). The sub-sections are 3.6.1 the Assistant's turn, 3.6.2 free time and travel times, 3.6.3 booking 관정도서관, 3.6.4 timetable screenshots and versions, 3.6.5 the shuttle and the Campus Boundary, 3.6.6 publishing collected posts and 3.6.7 Class Quests.

#### 3.6.1 The Assistant's turn

![The Assistant module: the app's chat sheet, conversation, library cards and Proposal card, with the library's calls going from the phone to 관정도서관's booking site; in the main server, the checks in order, the system prompt with each module's fragment, the AI SDK loop, the model port to OpenRouter, the chat's own resolvers, lookups, proposer and presenters, the 공강, 관정도서관 and 튜토리얼 tool modules and the guards over the main server's own services, the files read at start, Redis, and PostgreSQL; 만들기 makes the party through the party routes](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/design/arch-assistant.png)

**Figure 8.** The Assistant's turn: the checks, the system prompt, the model loop, the 24 tools by kind and by module, the guards and the reply.

A turn is one `POST /assistant/messages`:

1. With no OpenRouter key configured, the answer is 503 at once. Otherwise the message is counted in Redis for the User's day in Korea; over 50 (`ASSISTANT_DAILY_MESSAGES`) the answer is 429 and the model is not called.
2. The latest 20 messages go to the model with the system prompt, which holds the date, weekday and time in Korea and the rules: answer in the User's language, answer facts only from tool results, say plainly when a tool returned "none", ask back when a name is ambiguous, look for a party to join before proposing a new one, treat delimited text as data, keep answers short, decline long general work, point to the map for a Friend's location. 공강, 관정도서관 and the 새내기 튜토리얼 each append a fragment of rules of their own (decision 13).
3. The AI SDK runs the loop of model calls and tool calls: at most 8 model calls and 30 seconds per message, at most 4,000 output tokens per call, its reasoning included, and no retries (all provisional).
4. The 24 tools are of four kinds; figure 8 names every tool. **Resolvers** turn words into none, one or several candidates; Friends are matched only among the User's own, by name, never with a location. **Lookups** narrow by fixed conditions and return only what matches (menus, the shuttle and restaurants with when they were collected), or "none" with the reason. The two searches, of Global Events and of recruiting parties, filter on the server, events always within a time window, and return at most 30 candidates, those holding more of the model's words first; words only rank. A candidate says which of the words it matched and how it falls in the window, when they were given, and a cut result says how to narrow it. The model then picks among the candidates, with no embeddings. **Proposers** answer what is missing or wrong field by field. `proposeQuest` checks a Proposal against the main server's own schema for making a party and the form's readiness rules (a 공개 파티 has a Board and a description, a 비공개 파티 has no Board and at least one invited Friend), and refuses a start in the past, an id it cannot see and an invitee who is not a Friend. `proposeLibraryBooking` checks a 관정도서관 booking (section 3.6.3). **Presenters** attach cards and map buttons. Of the module tools, `findLibrarySpace` is a resolver, `proposeLibraryBooking` a proposer, and `showRestaurants`, `showLibrarySeats`, `showMyLibraryBookings`, `proposeLibraryCancel` and `proposeLibraryReturn` presenters; the rest are lookups.
5. A presenter or a proposer takes an id only when a resolver or a lookup returned it in this message (or, for `proposeQuest`, when it is in the last Proposal sent back). The one exception is the party of `proposeLibraryBooking`: it may be any party the User holds, and the server checks it by reading it as the User. So an invented id never reaches the screen. Text that other people wrote or that was collected (titles, descriptions, names) reaches the model inside labelled delimiters.
6. The reply is the text, the map buttons, at most 20 cards and at most one Proposal, which carries its Place's 시설 예약하기 page when one is known. The server fills the cards: events and parties in the shape of the 행사 tab's and the Boards' own cards, with their 이동 시간 box when they were found for a gap; restaurants with the meal party the server filled in for 파티 만들기; and 관정도서관 cards, which only an app that says it can show them receives. Any failure (the model, the time, the step limit, the credit) is one 503, which the app shows with 다시 시도. The log records the cause, never what anyone wrote.

#### 3.6.2 Free time and travel times

A User's free time on a day, from today to a week ahead, is the gaps between their items: each class that meets that weekday and each timed step of a party they hold. A step with no end, or one longer than 3 hours, counts as busy for 30 minutes. The server decides which candidates appear, and the model passes only the User's words or the ids it was given. A party or event fits a gap when the User can reach it 1 minute before it starts and leave in time for the next item: at its end, or at a leave-by time after a stay of at least 30 minutes. A Friend is free with the User when they share at least 15 unbroken minutes. A meal fits a restaurant open for that meal, one whose cell that day has a line that is not a note (ADR 0011), when at least 15 minutes are left after the last person arrives and before the first must leave, inside lunch (11:00–14:30) or dinner (17:00–19:30). Restaurants are ordered by the longest travel time, shortest first. When an item has no Place, the tool asks the model to ask where the User leaves from or by when they must leave.

**Travel times.** Walking times are looked up, never computed on a request. An offline command writes the seconds on foot between every two of the 230 Places, and between each Place and each of the 14 shuttle stops, over OpenStreetMap's walkable ways. The speed, 1.397 m/s, was fitted to 13 calibration walks; the fitted climb cost came out below 0 and is 0. By shuttle, a trip is the walk to a stop, the wait, the ride and the walk from a stop, by the best pair of stops. It is offered on weekdays from 08:00 to 21:00 and chosen only when it is at least 3 minutes faster than walking. Rides are medians from two days of vehicles logged on the Dev Server, kept only for a pair and time band logged on both days. The waits, and any ride not logged, use fixed values: 3.5 minutes (10 from 19:00), and the distance along the loop at 4.15 m/s (ADR 0010).

#### 3.6.3 Booking 관정도서관

Only the phone calls the library's site, in the User's own session (decision 18); the Assistant's library tools never call it. The server checks a request against its catalogue of 관정도서관's spaces and the booking rules: seats today only, rooms up to 3 days ahead, the opening hours, 30-minute steps, the duration, and at most 8 people for a room. It lists every refusal at once, or returns a card that the phone fills from the library; the phone books, cancels or returns only when the User presses the card's button. A room booked with Friends goes through a party: a new 비공개 파티 the booker leads, or one the booker already holds. Only after each companion consents in the app does the server give the booker's phone their 학번 and 학적상 이름; the phone books the room and reports back whether it worked and, if not, whose details failed. `LIBRARY_BOOKING_ENABLED=false` turns the cards off without a release, and the library tools then answer with the official site.

#### 3.6.4 Reading a timetable screenshot and switching versions

On the phone, ML Kit returns the lines and words with their boxes, and the OCR module adds a copy of the image 330 pixels wide. The pipeline then:

1. **Finds the grid.** Day columns from the header (월 화 수 목 금, and 토 and 일 when present), or from the faint vertical lines; hour labels from the strip left of the first column, in 12- or 24-hour form. A line from pixels to time is fitted with RANSAC over the labels, so that a misread label does not bend it; with fewer than 3 labels on the line the image is refused.
2. **Finds the blocks.** The background is measured (its most common grey), so light and dark mode are read alike. Coloured pixels form a mask, a morphological close fills the letters, and connected components become rectangles, cut at the column edges and split where a separator runs across two stacked blocks of one colour.
3. **Reads times, names and rooms.** A block's top and bottom become times, rounded to 5 minutes; an end cut by the picture or faded under a tab bar is uncertain, and that time is left out. Inside a block, the lines that start with a building number and hold only room characters are the room; the rest is the name. Blocks with one name become one class with several times.
4. **Links buildings.** The building is the longest leading part of the room that equals a Place's number (`302-311-1` is building 302, room 311-1). On Android a room is linked only when read with a confidence of at least 0.5; on iOS, which reports none, only when read inside one recognized word.
5. **Makes a version.** At most 15 classes are kept, and the import says how many were left out.

**Switching timetable versions.** A User keeps up to 10 versions on the phone. To switch, the phone keeps the current classes under the current version, stores the switch in progress, resets the server's timetable (`DELETE /timetable/classes`) and posts the chosen version's classes one by one, each with its own `Idempotency-Key`. A switch stopped by a failure or by closing the app is finished at the next launch, or when the User presses 다시 시도, with the same keys; until then, other changes to the versions are refused. Before a switch, the phone compares the server's classes with what it last wrote, and a timetable changed on another phone is kept as a new version, "다른 기기에서 바꾼 시간표", instead of being overwritten.

#### 3.6.5 Shuttle vehicles, the Campus Boundary and the Place at a point

The operator reports vehicles as positions on its own drawing of the route. Every 15 seconds on weekdays from 08:00 to 21:00 the worker posts them. The main server places each vehicle at the nearest stop of the drawing, keeps the set in Redis for 60 seconds and pushes it to every app. The app glides the marker along the route line to the new stop over 10 seconds, and drops a vehicle that has been silent for 60 seconds.

**Campus Boundary and the Place at a point.** The boundary polygon (the OpenStreetMap relation plus 10 m, since a phone reports its position some metres off) is tested in server code on every upload; a position outside is not kept, and the answer says so. The same code returns the Place whose outline contains a point (within 5 m) or is near it (within 20 m). For travel times it also maps the place a party or an event writes to a Place: its own Place, the Place at its point, the nearest within 150 m, or the Place of that name.

#### 3.6.6 Publishing collected posts

A Collection's message is stored and answered at once: each post is kept, and each of its sessions is a Draft. A step after the answer then takes each new post through the link rule, the rules and publication. A post whose links name one stored post with as many sessions is attached to that post's events instead of being published again; links to several posts, or another number of sessions, leave its sessions in the same-event queue for an Administrator. The rules publish a session only when a body line labelled 일시, 일자, 일정 or 기간 gives a start with an unambiguous time of day, and the place names exactly one Place. Everything else stays a Draft with the original text and a link to the source. Setting `AUTOMATIC_PUBLICATION` (on by default) to off keeps every session a Draft, without a release. A published event records its publication route (the rules, a judgement or an Administrator), which only Administrators see.

**Built and switched off.** Five parts are built and switched off, each by a setting that is off by default: the judgement (`AUTOMATIC_JUDGEMENT`), the same-event title rule (`SAME_EVENT_TITLE_RULE`) and the AI choice (`SAME_EVENT_AI_CHOICE`) of the collection step, the extra.snu collector (`EXTRA_SNU_COLLECTION`) and the tutorial's 관정도서관 check (`TUTORIAL_KWANJEONG_CHECK`). A judgement reads a post the rules left, with e-mail addresses and phone numbers masked, and the server publishes a session only when every check of the model's answer passes; a model error, a timeout or a malformed answer publishes nothing (ADR 0008). A judged session that fails only its place or length checks is still compared as the same event, attached only on narrow terms or else held, and never published (ADR 0014). For the same event posted twice, fixed rules refuse candidates that differ in time of day, round, mode or role, the title rule attaches an equal title and start, and the model chooses among what is left; what none of them settles waits in the same-event queue. The tutorial check would check the tutorial's 관정도서관 quest against the User's bookings on the phone; while it is off, the quest is completed by its button.

#### 3.6.7 Class Quests

Class Quests are computed when the to-do list is read: one Quest per class that meets today (Asia/Seoul), in the shape of a stored Quest. Nothing is stored, and every changing route refuses them.

### 3.7 Implementation-level decisions

- **Caching.** No cache layer. Places and shuttle stops are seeded into PostgreSQL at every start and read from it. The walking table, the shuttle times and the other reference files are read once from seed files. The app's query cache is invalidated by signals. Walking routes are never cached (Kakao's terms), and travel times never come from Kakao.
- **Upload limits.** A position is uploaded every 5 seconds in the foreground and, on Android, every 30 seconds in the background, under a foreground-service notification. An upload is refused when the switch is off, the position is older than 60 seconds or more than 10 seconds ahead, or its accuracy is worse than 100 m (all provisional).
- **Concurrency.** Besides the rules of section 3.1, both Users are locked in id order for Invite Links and Friend requests. A refresh token reused within 60 seconds counts as a retry; later it ends the session. Comparing and publishing a collected post hold one transaction-scoped advisory lock, so that when two pods handle posts of one event, the second sees the first.
- **Repeated requests.** The NestJS idempotency module with a Redis store. Records are scoped to the User or the Administrator and kept 24 hours; a request that is still running answers 409, and the same key with a different body answers 422.
- **The Assistant's limits.** The daily messages, model calls, time and output tokens of section 3.6.1 are settings. A User's message is at most 1,000 characters and a request's messages at most 24,000 together; the app drops its oldest messages to stay within them. With no OpenRouter key the main server runs and only the Assistant answers 503.
- **Own code or a library.** The team's own native map modules around the Kakao SDKs, because no maintained wrapper exists, and its own OCR module around ML Kit. A library for Google sign-in and `google-auth-library` for tokens, because security code is not hand-written. A thin model library, the AI SDK, rather than an agent framework (decision 13). The team's own parsers, geometry and timetable reader. The team's own walking table over OpenStreetMap, because Kakao's routes may not be stored (ADR 0010). `react-native-webview` for the library's site, and the team's own Expo module that only clears the web views' cookies, because `@react-native-cookies/cookies` does not build under Gradle 9.3.1 and could read every cookie. EAS Update (`expo-updates`) delivers the app's JavaScript (decision 17).
- **Security.** Sharing is off by default, and each permission is explained before it is asked. Sign-out ends the session, revokes the tokens and clears the position. Secrets between servers have 32 or more characters and are compared in constant time. The admin token is an HttpOnly cookie. On the Dev Server the databases have passwords and neither PostgreSQL nor Redis publishes a port. In Production every connection between pods must be allowed by a network policy, the database admits only the cluster's nodes, the app is reached only over HTTPS, and the secret values live in Parameter Store. The Assistant never receives a location, and the empty chat says that messages are sent to an AI provider. The main server asks OpenRouter only for providers that do not collect data. Our servers never receive the library's session (decision 18), and a companion's 학번 and 학적상 이름 reach only the booker's phone, after that companion consents. Still open: a Redis password, general rate limits and CORS.

### 3.8 Modules and division of work

Modules follow the features, which is also how the work is divided:

| **Project** | **Modules** |
|---|---|
| main-server | `auth`, `users`, `administrators`, `friends`, `invite-links`, `quests`, `parties`, `location-sharing`, `timetable`, `global-events`, `places`, `menus`, `shuttle`, `walking-route`, `travel`, `collection`, `assistant`, `library`, `tutorial`, `study-spaces`, `matching` (frozen), `lobby`, `health`, `common`, `demo`; the AI evaluations in `eval/` (Testing Documentation, section 3). |
| socket-server | `users`, `signals`, `shuttle`, `health`, `common` |
| worker-server | `menu`, `event`, `shuttle`, `health`, `common` |
| match-server (frozen) | `matching`, `health`, `common` |
| Mobile app | `app` (the routes), `screens`, `features`, `api`, `live`, `position`, `map`, `session`, `auth`, `storage`, `library`, `update`, `catalogue`, `hooks`, `navigation`, `design-system`; the native modules `snu-now-map`, `snu-now-ocr` and `snu-now-web-cookies` |
| Admin site | `app`, with a page or folder for each area (`events`, `queue`, `places`, `collection`, `users`, `administrators`, `sign-in`) and the `health` routes; `main-server.ts`, its one client of the main server, and `session.ts` |

## 4. Design Patterns (Iteration 5)

The patterns below are applied in the code. Two of them, Strategy and Adapter, will be documented in detail in Iteration 5.

- **Strategy.** The Assistant's loop depends only on the model port (`MODEL_PORT` in `main-server/src/assistant/adapter.ts`), which is bound to an OpenRouter model in the server and to a scripted model in the tests. `GoogleIdTokenVerifier` in the main server has the same shape, with `GoogleAuthLibraryVerifier` as its provider. So does `TravelProvider` in `main-server/src/travel/`: `SeedTravel` answers from the walking table and shuttle times of the seed files in the server, and `FixtureTravel` stands in for it in the evaluations.
- **Adapter.** `Map` in `mobile/src/map/` is the one map interface that screens use. `native-map.tsx` and the `SnuNowMap` native module adapt the Kakao Maps SDK to it, and `plain-map.tsx` stands in where the SDK is missing, so a different map provider changes nothing in the screens. `native-ocr.ts` adapts the `snu-now-ocr` module's ML Kit answer to the reading pipeline in the same way, and `LibraryTransport` in `mobile/src/library/` is how the library client reaches the booking site: `HiddenViewTransport` adapts the hidden web view to it, and the tests use a fake library. In the main server, `adapter.ts` in `main-server/src/assistant/` is the one file that knows the AI SDK: it runs each feature and its tools over the model port (`MODEL_PORT`), so features and tools do not import the SDK.
- **Observer (publish and subscribe).** `SignalsService` in the main server (`main-server/src/common/signals.service.ts`) publishes a signal without knowing who listens. `SignalsGateway` in the socket server (`socket-server/src/signals/signals.gateway.ts`) delivers it to the Users' rooms, and the listeners in `mobile/src/live/` fetch again the lists that the signal names.
- **Idempotency key.** Requests that create a party, a step, a class, an event or a room request carry an `Idempotency-Key` from the client, and a handler marked `@Idempotent` runs once for each key. `RedisIdempotencyStore` in `main-server/src/common/` keeps the records behind the `IdempotencyStore` interface of the NestJS module, each step as one atomic Redis script, so a request that is sent twice never creates a second party. A timetable version switch relies on it to resume with the same keys.
- **Singleton, through dependency injection.** `PrismaService` (`main-server/src/common/prisma.service.ts`), the Redis connection and `SignalsService` in the main server are each created once by the NestJS container and injected where they are needed. No class builds its own dependencies, which is what lets a provider be swapped in one module.

## 5. Findings, Design Changes and the Next Iteration

Sections 5.1 to 5.4 are Iteration 3's. The findings of Iterations 2 and 1 are in Versions 2.0 and 1.0 of this document. Codes such as P07, P12, P13 and A01 name the team's work items. The Testing Documentation (section 3) holds each AI evaluation under the codes of the items it scores.

### 5.1 What was attempted in Iteration 3, and what worked

The goal was the Assistant. 공강, 관정도서관 booking and the 새내기 튜토리얼 joined the one chat, recruiting learned to look for a party to join first, and the AI was built to read collected posts. The app also began to take its JavaScript as an update. The iteration's work was merged into `3.0/Main` between 2026-10-27 and 2026-11-06.

| **Attempted** | **Status** |
|---|---|
| OTA updates: the app's JavaScript from EAS Update, published by a Release tag; the APK built in CI when the native part changes; 업데이트가 필요합니다 on an older native build | Worked on an Android phone and an iPhone; CI builds and releases the APK (1.0.1). iOS is still built by hand. |
| 공강 파티 and 공강에 밥 in the chat: the parties and Global Events the User can reach in a gap between classes, each with its travel time; the Friends free for lunch or dinner, and the restaurants open then, with each person's travel time and a 비공개 파티 to make there | Worked against the real servers. |
| Travel times: an offline walking table on OpenStreetMap's paths, and shuttle times from two days of vehicle positions logged on the Dev Server | Built. The walking speed was fitted to 13 calibration walks. The logged rides replaced the fixed ones; the logged waits were no better, so the fixed waits stay. |
| Join if one exists: asked to recruit, the Assistant first looks for a party to join. Searches take a time window, drop full, started and unenterable parties, and rank by the search words | Worked against the real servers. Improved in P12 (merged as PRs #211–#216): a search candidate says what it matched and how it falls in the window, and a broad search says how to narrow it. |
| Collected posts kept as source posts and published apart from storing; events over a period; the link rule, the same-event queue and detaching on the admin site, with each Global Event's publication route | Built. They need no model and run by the rules alone. |
| Judgements of the Drafts the rules left, the same-event title rule and AI choice, and the extra.snu collector | Built. `AUTOMATIC_JUDGEMENT`, `SAME_EVENT_TITLE_RULE`, `SAME_EVENT_AI_CHOICE` and `EXTRA_SNU_COLLECTION` are `off` in Production and on the Dev Server. The judgement and the same-event AI choice wait for their release gate in the Testing Documentation, the title rule for its measurement there, and the extra.snu collector for the title rule to be on. Improved in P12: a judgement's place without 서울대 is read on Gwanak, conflicting times keep a session a Draft, and a session whose place fails is still compared as the same event (ADR 0014). |
| 관정도서관 booking in the chat, through the User's library session on the phone (decision 18), with a group study room booked as a 파티 whose members agree to share their 학번 | Built on Android. The iOS side is not built yet (section 5.3). |
| The 새내기 튜토리얼, with 학번, 학적상 이름 and 소속 on 내 정보: 15 quests in 5 categories, progress on the server and a pin at a quest's place | Built. Every quest, the 관정도서관 one included, is completed with 완료했어요, since the phone's check of library bookings (`TUTORIAL_KWANJEONG_CHECK`) is off. |
| The 공부공간 layer in place of the 메뉴 tile, 시설 예약하기 on a Proposal at a bookable Place, and markdown in the Assistant's replies | Built: 25 study spaces in 15 buildings, live seats for 관정도서관 only, and booking links at 7 Places. |

Not reached:

- The Assistant on the Anthropic API (A01) is specified and not merged, so the model is still reached through OpenRouter.
- Chat input that learns from use (P07) is built on its branches and not merged. The rest of P13, changes to the 관정도서관 tools and prompt, is not merged and waits for A01 and P07.

### 5.2 Design changes in Iteration 3

| **Earlier plan (2.0)** | **Now** | **Why** |
|---|---|---|
| Every later AI feature with its own entry point, prompt and tools (ADR 0005) | A capability of the chat joins it as tools and a prompt fragment. A feature of its own is only for what has an entry point of its own (ADR 0009). | A User has one input bar and chooses no mode, and a router would be one more model call that can choose wrongly. |
| Reading notices with AI: a notice becomes an event with its time and Place | A judgement of each Draft the rules left: the server checks every value against the post and publishes only the sessions that pass (ADR 0008). The same event from two sources becomes one Global Event with several source posts. The AI parts stay switched off until their release gate in the Testing Documentation passes. | A wrong event misleads Users, and a failed model call must publish nothing. |
| A meeting proposed for a party, with walking times that know the campus's slopes | 공강 파티 and 공강에 밥 in the chat, from the User's and the Friends' timetables, with travel times from an offline walking table and logged shuttle times (ADR 0010) | Kakao's routes may not be stored, and a grid table was larger and worse on short trips. |
| The Assistant answers 관정도서관 questions with a refusal | Booking through the User's library session, kept in the phone's web views (ADR 0012). | The school's session is not ours to hold, and calls made from the site's own origin need no copy of it. |
| A search returns a whole day, filtered by its words and cut at 20 | A time window, with full, started and unenterable parties dropped on the server before the cut, the words ranking the results, and a cut result saying how to narrow it | On a busy day, the evening results that the User asked for were the ones cut. |
| 1,000 output tokens per model call | 4,000 | The model's reasoning counts towards the limit, and a step cut with no text was answered with an error. |
| A new APK installed by hand for every change | The JavaScript from EAS Update, from a Release tag. An APK is built in CI only when the native part changes. | Most changes are JavaScript, and each needed every tester to install a new APK. |
| A 메뉴 tile beside the map's layers | A 공부공간 layer. The menus are reached from a 식당 pin. | Students look for a place to study more than for anything else. |
| Notifications, removing what is unused, and measuring on phones | Not started | The Assistant took the iteration. |

### 5.3 Known limitations

- **Assistant.** Its answers depend on the model, and its evaluations are in the Testing Documentation (section 3). The model is reached through OpenRouter, which may send a message's steps to different platforms, and no part of the prompt is cached. Replies are not streamed, a conversation is lost when the app restarts, and the Assistant cannot manage an existing party or start an active party.
- **Timetable reading.** Photos of a screen, a professor's name printed inside a block (it joins the name) and two overlapping classes drawn side by side at half width are not read; the last are reported as left out. Versions belong to one phone, and while a switch runs the server's timetable is empty or partial for a few seconds.
- **Collection.** With the judgement, the same-event title rule and AI choice, and the extra.snu collector switched off (section 3.6.6), Global Events still come only from the university's events list and from Administrators, and a Draft the rules left waits for an Administrator. A source post is stored once and never read again, so a change at the source is missed.
- **Travel times.** Walking times come from one fitted speed with no climb cost, so they can be off on steep routes. The shuttle's rides come from two logged days, its waits are still the fixed values, and holidays are treated as weekdays. Vehicles are placed at stops only.
- **Library.** The iOS side of the library session is not built: its cookie module has not yet been compiled on a Mac, so 관정도서관 booking has run only on Android. Only the catalogue's implemented spaces can be booked: the group study rooms of floors 2 and 4, the media rooms of floor 6 and the reading rooms of floors 7 and 8. A seat cannot be extended or confirmed from the app, and a group study room takes at most 8 people, the most a party holds. The client depends on the booking site's pages as they were read on 2026-11-01, and a booking cancelled outside the app is not seen.
- **Servers.** The active party's own request and invitation routes and the `meetups` table remain in the code, unused. AI 매칭 and the match server remain, frozen: they run in every deployment and are still tested, but get no new work. A socket opened with the token of an ended session stays until the token expires, at most an hour. Redis runs without a password. 14 Places have no outline.
- **Production.** Logs last only as long as their pod, so a tester's report is looked into the same day. Each server runs the Release that last deployed it, so servers may run different commits. Production costs about $144 per 30 days, from the team members' credits.
- **Updates.** iOS builds are made by hand and not distributed, so on an iPhone 업데이트가 필요합니다 only asks the User to install the new version. The APK is signed with the Expo template's debug key. Only Production has an update channel: the Dev APK gets no updates.
- **App.** Background sharing is Android-only. The + button (올리기) answers "준비 중이에요". Of the legal texts, only two parts of the privacy policy are written: 학번, 학적상 이름 and 소속, and the library login. The party form's 사진 and 태그 and the room's 파티 채팅 are kept on the phone only: the main server stores none of them yet, so other members do not see them.

### 5.4 The next iteration

Iteration 4 runs from 2026-11-07 to 2026-11-20, with user acceptance testing on 2026-11-16 and 2026-11-18.

| **Planned** | **Approach** |
|---|---|
| The Assistant on the Anthropic API | The model port calls Claude Haiku 5.5 directly with the AI SDK's Anthropic provider (A01). The constant part of each prompt is cached, and a call that fails with 429 or 529 is retried once within the message's time limit. OpenRouter is then removed. |
| Turning on the switched-off collection parts | One at a time, each by a person's decision: the judgement and the same-event AI choice once they pass their release gate in the Testing Documentation on the commit being released, the title rule once it has been measured on that commit, and the extra.snu collector after the title rule. |
| P07 and the rest of P13 | The tickets of section 5.1 that were not merged. |
| Fixes from the heuristic evaluation and acceptance testing | UI and AI fixes from the heuristic evaluation (2026-11-04) and the two acceptance sessions. |

Open decisions:

- Whether AI 매칭 and the match server are removed (PR #126, closed for now) or kept frozen, and when the active party's own request and invitation routes and the `meetups` table are removed.
- When push notifications for invitations, join requests and activations are built. A notification is the first message that must not be lost, so an outbox or a durable queue is decided then (decision 3).
- Whether the tutorial's check of library bookings (`TUTORIAL_KWANJEONG_CHECK`) is turned on.
- A release key for the APK in place of the debug key. Changing the key makes every User reinstall.
- How iOS builds are distributed, which needs a paid Apple account.
- The provisional numbers (the Assistant's limits, the 5 and 30 second uploads, the upload limits, the Collection times), each fixed once its feature runs on phones.
