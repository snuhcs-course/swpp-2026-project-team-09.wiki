# SNU Now: Design Documentation

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026 · Version 5.0 (Iteration 5, 2026-12-04)

This page is for the development team: how SNU Now is built and why. It describes the system as it runs at the end of Iteration 5; a part marked (off) is built but switched off. Terms follow section 5.1 of the Requirements and Specifications page and GLOSSARY.md in the repository, where SNU Now AI is the Assistant of this page. Values marked provisional may still change.

**Names in the code.** The code, the API and the database keep their Iteration 1 names: a party is a Quest (table quests), its members are Holders (quest_holders), its steps (일정) are Sub Quests (sub_quests), and an active party is a Party (table parties). "ADR NNNN" is the architecture decision record of that number in docs/adr/.

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [System Architecture](#2-system-architecture): [architecture](#21-high-level-architecture), [mobile app](#22-inside-the-mobile-app), [patterns](#23-architectural-patterns), [libraries](#24-external-libraries-and-services), [decisions](#25-architectural-decisions-and-rationale), main flows
3. [Design Details](#3-design-details): [data model](#31-data-model), [where data lives](#32-where-data-lives), [API](#33-api), [messages](#34-real-time-messages), [visibility rule](#35-visibility-rule), [algorithms](#36-algorithms), [implementation decisions](#37-implementation-level-decisions), [modules](#38-modules-and-division-of-work)
4. [Design Patterns](#4-design-patterns)

## 1. Document Revision History

| Version | Date | Key changes |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype: HTTP between servers and Redis only for fan-out; the data model, API and messages as implemented. |
| 2.0 | 2026-10-23 | The Meetup retired and AI matching frozen; the Assistant added to the main server; timetable screenshots and versions; Production on Amazon EKS. |
| 3.0 | 2026-11-06 | 공강 파티 and 공강에 밥 with an offline walking table; 관정도서관 booking with the session kept on the phone; collected posts kept as source posts; the app's JavaScript through EAS Update. |
| 4.0 | 2026-11-20 | Answers drawn on the map with Plans the server computes; push notifications; watched interests; a sharing level per Friend; the AI's key chosen on the admin site; timetables read by the server's AI; AI 매칭 removed. |
| 5.0 | 2026-12-04 | Iteration 5's design: several requests per message, study plans, meal plans by walking, price and cuisine, the Holder Note, crash reports and usage data, the collection switches on the admin site, a timetable's class blocks found on the server, interests matched by a fixed list of 22 topics, and the Tour's Practice on the phone decided (ADR 0016; not built yet). The page was checked against the code and cut by half: deployment moved to the DevOps Documentation, the decisions grouped into 16, history and duplicated detail removed, and the Design Patterns written in detail. |

## 2. System Architecture

### 2.1 High-level architecture

The mobile app talks to one API, the main server, and keeps one socket to the socket server. A call with one receiver goes over HTTP with a shared secret; a signal that every socket server must deliver goes over Redis. The main server owns the database and calls one model, Claude Haiku 5.5, through the Anthropic API or OpenRouter (decision 11). Outside our servers, the app takes its JavaScript from EAS Update, calls 관정도서관's booking site itself (decision 10), and reports crashes to Sentry and, with consent, usage to PostHog (decision 14).

![Figure 1 High-level architecture](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/design/arch-system.png)

**Figure 1.** High-level architecture. Solid arrows are requests and connections; the dashed arrow is Redis events.

| Component | Responsibility | Owns |
|---|---|---|
| **Mobile app** | The map, Avatars and every screen. Uploads the User's position, refetches what a signal names, sends a timetable screenshot to be read, draws the Assistant's answers on the map, registers for push on Android and calls 관정도서관 from its own web views. | Tokens, preferences, timetable versions, the library session and the conversation (section 3.2). |
| **Admin site** | Drafts and events with the same-event queue, Places, Collection status, friendships, Administrators and the global settings. | Nothing. The token is an HttpOnly cookie. |
| **main-server** | The only API (modules in section 3.8). Enforces the visibility rule, runs the Assistant and its Plans, reads timetables, sends Notifications, publishes collected posts and publishes signals. | The database; short-lived state in Redis; the signing key and the keys of outside services. |
| **socket-server** | Verifies the token on connect, keeps a room per User and per session, and delivers positions, signals, session endings and shuttle vehicles. | Nothing. |
| **worker-server** | Collects menus, opening hours, events and shuttle data on a schedule and posts them to the main server. Its extra.snu collector (off) uses a headless browser. | Nothing. |

### 2.2 Inside the mobile app

![Figure 2 Inside the mobile app](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/design/arch-app.png)

**Figure 2.** Inside the mobile app: screens, feature modules, and the clients and native modules between them and the outside.

No screen calls the map SDK, the text recognizer, a web view, the socket, the push service or the network directly. Three local Expo modules sit at the edge: snu-now-map around the Kakao Maps SDK (section 4.2); snu-now-ocr around ML Kit, which no screen uses since the main server finds a timetable's class blocks itself (ADR 0015); and snu-now-web-cookies, which can only clear the web views' cookies. Server state lives in a TanStack Query cache that signals invalidate, and a pushed position replaces one entry. In Expo Go and in tests a plain ground stands in for the map.

The 지도 tab is the map with an answer frame, an input pill and one card; the Assistant answers with marks, routes and a camera move. src/push/ alone uses expo-notifications, src/telemetry/ alone uses Sentry and PostHog, and the library client alone talks to 관정도서관: every library call runs as a fixed script in a hidden web view on the site's own origin, so no app code reads its session cookie (decision 10).

### 2.3 Architectural patterns

- **Client-server.** The app and the admin site are clients of one API, so who may see whom is enforced where a phone cannot change it.
- **One database, owned by the main server.** The socket and worker servers hold no data, and ids cross servers without foreign keys.
- **HTTP for one receiver, publish and subscribe for fan-out.** A call that needs an answer uses HTTP; an event that every socket server must see uses a Redis channel.
- **Signal and fetch.** A signal carries only a name and the app refetches, so authorisation stays in the API and a lost signal only delays a screen (section 4.3).
- **Adapters at the edges.** The map, text recognition, the library site and the AI SDK each sit behind one interface (section 4.2).
- **Tools between the model and the data.** The model passes the User's words; server tools resolve them to candidates, return only matching data, and check every Proposal against the party form's rules. The model writes nothing but the User's own watched interests.
- **The server plans, not the model.** The times, places and routes of a Plan are computed by server code; the model only chooses which plan to ask for.

### 2.4 External libraries and services

| Area | Libraries and versions | Used for |
|---|---|---|
| All projects | Node.js 24, pnpm 12.6, TypeScript 6.0, oxlint 1.85, Prettier 3 | Runtime, one lockfile per project, strict typing, one lint and format configuration. |
| Servers | NestJS 12.1 with `microservices`, `websockets` (Socket.IO 4.8), `schedule`, `jwt` and `idempotency` 0.0.1 (pinned); Zod 4.6; `google-auth-library` 11.1; `ioredis` 6.0; cheerio 1.2; Playwright 1.64 with headless Chromium; yaml 2.9; sharp 0.35 (libvips) | Redis transport, sockets, scheduled Collections, ES256 tokens, repeatable creating requests, validation, ID token checks, HTML parsing and a headless browser in the worker, YAML content files, and finding a timetable picture's class blocks. |
| AI | Vercel AI SDK 7.0 (ai), @ai-sdk/anthropic 4.0, @openrouter/ai-sdk-provider 3.1; the Anthropic API and OpenRouter | The Assistant's tool loop and every other model call: timetables, post topics, dish cuisines and the collection AI. One model, Claude Haiku 5.5, through the provider of the key chosen on the admin site; on the Anthropic API the constant prompt is cached. |
| Data | PostgreSQL 18, Prisma 7.10.0 (pinned), Redis 8 | The main database with partial indexes and CHECK constraints; short-lived state in Redis. PostGIS is installed but unused. |
| Mobile app | Expo SDK 57, React Native 0.86 (New Architecture), Expo Router, TanStack Query 5, `expo-location`, `expo-task-manager`, `expo-secure-store`, `expo-image-picker, expo-updates, expo-notifications 57.0,` AsyncStorage 2.2, `socket.io-client` 4.8, `react-native-nitro-google-signin` 2.3, `react-native-webview 13.16, react-native-reanimated 4.5, react-native-svg 15.15, react-native-view-shot 5.1, expo-image 57.0, @expo/ui 57.0` | Screens, the query cache, positions in the foreground and background, secure token storage, over-the-air updates, push through Firebase Cloud Messaging, Google sign-in through Credential Manager, and the library's web views. |
| Text recognition | Google ML Kit Text Recognition v2, Korean (Android `text-recognition-korean` 16.0.1, iOS `GoogleMLKit/TextRecognitionKorean` 9) | Bundled in the OCR module, which the app no longer uses: the main server finds a timetable's blocks itself (ADR 0015). |
| Map | Kakao Maps SDK (Android 2.15, iOS 2.12), Kakao walking route REST API | The map, through the team's native modules (ARM devices only); walking routes, 1,000 free calls a day. |
| Admin site | Next.js 16.3, React 19.2, Tailwind 4, Google Identity Services, Kakao Maps JavaScript SDK | The admin site and its position picker. |
| **Monitoring** | Sentry (@sentry/react-native 8.36), PostHog (posthog-react-native 4.87, posthog-node 6.0), Fluent Bit 5.1, Slack | App crashes with source maps; usage events after consent; the servers' warnings and errors in Slack (decision 14). |
| Data sources | The SNU event list and extra.snu (off); the Co-op, dormitory and veterinary college menu pages; the shuttle operator's route and vehicles; 관정도서관 (k-rsv.snu.ac.kr). Seed data from the SNU campus map, OpenStreetMap, 국토지리정보원 and SRTM elevation. | Collected by the worker, except 관정도서관, which only the phone calls. Seed data loads at start; the walking table and the shuttle's times are built offline from it. |

### 2.5 Architectural decisions and rationale

Each decision names what was chosen and why, and what was not chosen where there was an alternative.

1. **Six independent projects; HTTP between servers, Redis only for fan-out.** Each server validates what it receives, and each call between servers has one receiver and needs an answer, so the worker needs no Redis. Independent dependencies and deployments were put above shared code. *Not chosen:* a monorepo with a shared types package; request and response over Redis.
2. **Signal and fetch; only positions and shuttle vehicles carry coordinates.** Avatars must move within seconds, while everything else changes slowly. A lost signal only delays a screen, because the app refetches on connect, on reconnect and on returning to the foreground, and a failed Collection is repeated by the next one. Notifications, which must not be lost, are table rows instead (decision 12). *Not chosen:* a transactional outbox or a durable queue.
3. **PostgreSQL enforces the rules that concurrent requests could break.** Partial unique indexes, CHECK constraints and row locks hold even when two requests pass a check in code at the same moment (section 3.1). *Not chosen:* rules in code only.
4. **Only the latest position is kept, in Redis, for 10 minutes.** Keeping no history is the more private choice, and state replaced every few seconds does not belong in a table. The Campus Boundary and the Place at a point are computed in server code, since the outlines are few enough to need no spatial index.
5. **Reference data comes from open sources and keeps its ids.** Places come from the SNU campus map, OpenStreetMap and the national map, and a Place's id is the UUID v5 of its source id, so seed data reloaded at every start keeps its ids (ADR 0002). Kakao's walking routes may not be stored, so travel times come from our own table (ADR 0010).
6. **Google sign-in limited to snu.ac.kr, with one session per User.** The server verifies the ID token. The access token lasts an hour and is signed with ES256, so the socket server checks it with the public key alone; the refresh token lasts 30 days and rotates. Sessions are a table read on every request, so signing in elsewhere takes effect at once. *Not chosen:* a shared signing secret; sessions in Redis; Administrators as a flag on the User.
7. **A party recruits; its active party is the group together now.** The party holds the Leader, capacity, Join Policy and members, because people recruit days ahead; the active party shares locations only while they are together. A plan with a Friend is simply a 비공개 파티. *Not chosen:* one object for both; a separate Meetup beside parties.
8. **The Assistant is a stateless module of the main server on a thin model library.** The Vercel AI SDK runs only the loop of model and tool calls. Each capability joins the one chat as tools and a prompt fragment (ADR 0009), and the server computes every Plan. The app keeps the conversation and sends a Proposal or Plan only when the User presses its button. *Not chosen:* LangChain or LangGraph (ADR 0005); conversations on the server.
9. **Timetable screenshots are read on the server; versions live on the phone.** After the User agrees once, the phone sends the picture alone. The main server finds the day columns and class blocks from the pixels with sharp, and Claude Haiku reads the hour labels and each block's text. The picture is neither stored nor logged (ADR 0015). Switching versions rewrites the server's timetable through the existing routes. *Not chosen:* the phone's own ML Kit reader, removed in Iteration 5 as less accurate; blocks found on the phone, which an evaluation could not measure from the picture alone; versions on the server.
10. **A third party's session stays on the phone.** 관정도서관 knows the User only by a session cookie, so every library call runs in a web view on the library's own origin, and no server or model ever holds the cookie. The server only checks a booking and proposes it as a card (ADR 0012). *Not chosen:* a server-side proxy that logs in for the User.
11. **Switches an Administrator flips are global settings.** The AI's key and the four collection switches are kept in the database, and each pod rechecks them every minute, so a switch needs no Release. The keys themselves stay in Parameter Store, and the provider follows from the key (ADR 0013). *Not chosen:* a start-up setting for the provider, which would need a Release to switch; one key per provider; a Redis copy of the settings; keys added on the admin site and stored in the database (ADR 0013).
12. **Notifications are table rows, sent at most once.** Every 15 seconds the due rows are marked sent and then pushed through Expo's push service, so two pods never send the same one, and a lost push still shows in 알림. *Not chosen:* a durable queue.
13. **A Friend sees a level, not a switch.** Each side of a friendship chooses the Timetable, the building or the exact position, and the other sees the lower of the two; inside a User's Private Zones, at most 5, no position is kept.
14. **Crashes and usage go to hosted services; errors go to Slack.** Sentry takes the app's crashes, and its alerts reach Slack through the main server; PostHog takes usage data only after consent; Fluent Bit posts each server's warnings and errors to Slack. The alpha and beta tests put the app on testers' own phones, where a crash would leave no trace, and pod logs do not outlive the pod. *Not chosen:* a log store or crash collector of our own.
15. **Two deployments with two models.** The Dev Server pulls the development branch and runs Docker Compose, because GitHub cannot reach the course servers (ADR 0003, ADR 0004); Production runs on Amazon EKS, and GitHub Actions pushes each Release to it (ADR 0006). The app's JavaScript goes to EAS Update from the same Release tags. Details are in the DevOps Documentation.
16. **The Tour's Practice will run on the phone (planned for P09, not built yet).** While a new User practises in the Tour, the app's one client (apiClient) will answer from an in-memory Practice client built on the mock client, and the screens will be the real ones. Nothing will reach the main server, so no other User can ever see a Practice 파티 or Practice Person (ADR 0016). *Not chosen:* ghost Users and parties on the server, filtered out of every query; copies of the screens made for the Tour.

### 2.6 Main flows

**Sign-in** (UI-01). The app posts a Google ID token; the main server verifies it, creates the User on the first sign-in, ends any session open on another phone, and answers an access token and a refresh token. The socket then joins the User's and the session's rooms, and on Android the app registers its push token. A session replaced elsewhere ends with SESSION_REPLACED.

**The Assistant proposes a party** (US-03). User A writes "내일 12시에 비공개로 민수랑 밥". The app sends at most the latest 20 messages, the last Proposal, what the map shows and where A is, and the model calls tools until it can answer (section 3.6.1).

![Figure 3 The Assistant answers and proposes a party](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/design/flow-assistant.png)

**Figure 3.** The Assistant answers and proposes a party.

Pressing 만들기 runs the party form's own requests and then sends one invitation to each Friend; 수정 opens the form filled in instead.

**A Plan on the map** (US-08, US-09). Without a single clock time, "내일 점심 민수랑 밥" becomes a Plan: planMeal has the server find when A and 민수 are both free, a restaurant open then and each person's way there. 이대로 초대 posts the Plan to POST /plans, where the server plans once more and creates the 비공개 파티 and its invitation together; 민수 gets a push and answers on the map.

**An active party and positions on the map** (US-05). User A starts the active party of a party that A and B are in.

![Sequence diagram: an active party, and positions on the map](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-party-positions.png)

**Figure 4.** An active party and positions on the map.

**An Invite Link** (US-05). The link opens a web page that opens the app, and accepting it makes the two Users Friends.

![Sequence diagram: an Invite Link, and a private party with the new Friend](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/design/flow-invite-private-party.png)

**Figure 5.** An Invite Link and a private party with the new Friend.

## 3. Design Details

### 3.1 Data model

Every identifier is a UUID made by the database, except a Place's id (decision 5) and a few tables keyed by what they belong to. The main database has 47 tables after 54 migrations. Figure 6 shows how the main ones relate, and the table below lists their columns; the tables the figure already explains (Invite Links, the collection AI's answers, the guide's progress, Places, watched interests, Favorite Events and Private Zones) are left out of it. Class Quests are not stored: they are computed from the timetable when the to-do list is read. Two remnants of retired features stay in the schema, written by no code: the table meetups (the Meetup) and the column quests.match_id (AI 매칭).

![Figure 6 The main tables of the main database and how they relate](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/design/data-model.png)

**Figure 6.** The main tables of the main database and how they relate.

| Tables | Main columns | Notes |
|---|---|---|
| `users` | `google_subject, name, department, friend_id, master_switch_on, student_number, affiliation, consent_version, usage_consent` | The Master Switch is off by default; the name and department come from the SNU account. The 학번 serves only 관정도서관 group rooms. |
| `sessions, refresh_tokens, push_tokens` | `user_id, ended_at; the token's hash; session_id, token` | One open session per User; a push token lives as long as its session. |
| `friendships` | `user_a_id, user_b_id, sender_id, accepted_at, user_a_level, user_b_level` | A null accepted_at is a request. One sharing level per side; each sees the lower of the two. |
| `global_events` | `title, starts_at, place, state, version, publication_route, topics` | draft, published, cancelled or discarded; the route says who published it. |
| `source_posts`, `source_post_sessions` | `source`, `key`, `address`, `links`, `step_finished_at`; `number`, `global_event_id`, `attached_by`, `held_for` | One row per collected post, kept so that a discarded event never comes back; each numbered session links to its Global Event. |
| `quests` (parties) | `leader_id, global_event_id, title, capacity, join_policy, board, meal, meet, taken_alone, topics` | Capacity 1 to 8; board is null exactly when the party is private. taken_alone marks a Quest for one person. |
| `quest_holders`, `sub_quests`, `sub_quest_progress` | `quest_id, user_id, joined_at, late_minutes, note, done_at; starts_at, place_id, a point or only words, attending` | Members, each with a Holder Note (1 to 40 characters) and a done mark for the whole Quest; steps (일정), at most one attending the Global Event. |
| `parties`, `party_members` (active parties) | `quest_id`, `leader_id`; `user_id`, `sharing` | One running active party per party, and one per User. |
| `quest_join_requests, quest_invitations, quest_declines, quest_removals` | `quest_id, user_id, invited_by_id` | Waiting requests and invitations, one per party and User; who declined, and whom the Leader removed. |
| `timetable_classes`, `class_times` | `course_name`; `weekday`, `start_time`, `end_time`, `place_id`, `room` | At most 15 classes; only the current version (the others are on the phone). |
| `room_requests`, `room_consents`, `room_notices` | `quest_id, requester_id, space_id, date, start, minutes, status, study_input, booked_room; user_id, consented; user_id, text` | A group study room booked with a party's members; a consent lives until the request is booked or ends, and no 학번 is copied. |
| `restaurant_days, menu_lines, restaurant_hours, dish_cuisines` | the line as written; opening hours; a cuisine per dish name | A menu line is priced only when certain (ADR 0001). |
| `shuttle_routes`, `shuttle_stops`, `collection_statuses`, `administrators` | the route line and its stops; last success and failure per source; e-mail |  |
| `notifications` | user_id, kind, card_kind, card_id, about, at, title, body, rings, sent_at, read_at | One row per thing a User is told, with the time it rings; sent at most once, unread while read_at is null, kept 30 days. |
| `settings, setting_changes, settings_revision` | name, value_type, value; old_value, new_value, administrator_id, revision; revision | The global settings, their history, and a revision number that each pod checks every minute. |

Rules the database enforces, so that they hold when two requests arrive at the same moment:

| Rule | How it is enforced |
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
| A Notification rings once | `Unique (user, kind, card, about) in notifications; the sender locks each due row and skips rows another pod holds` |
| Two Administrators change settings in order | `Each save locks the one row of settings_revision` |

### 3.2 Where data lives

| Data | Where | Kept for |
|---|---|---|
| Latest position per User | Redis, `position:<userId>` | 10 minutes; cleared at once when sharing stops, the User leaves campus or enters a Private Zone |
| Tokens, consent and onboarding choices | The phone's secure storage and app storage | Until sign-out; until cleared |
| Timetable versions other than the current one | The phone's app storage, under the User's id | Until deleted; a sign-out keeps them for that User on that phone |
| The library session; booking numbers | The phone's web-view cookie jar, which no app code reads; app storage | Until sign-out (decision 10) |
| The conversation with the Assistant | The app's memory | Until 새 대화 or the app restarts |
| **Location history, walking routes, Class Quests, timetable screenshots, conversations with the Assistant on the server, 관정도서관's replies** | **Never stored** | Class Quests are computed when read; a screenshot passes through the main server to the AI provider without being stored; the library's replies reach only the phone. |

### 3.3 API

Every route is served by the main server as JSON over HTTP, with the access token in the Authorization header. The eight requests that create something (a party, a step, a class, an event, a room request, a companion, a seat stay and a Plan) require an Idempotency-Key. Access: **U** a signed-in User, **P** public.

| Area (access) | Main routes |
|---|---|
| Sign-in (P, U) | `POST /auth/google`, `POST /auth/refresh`, `POST /auth/sign-out`, `POST /lobby` |
| Profile (U) | `GET and PATCH /users/me/profile; POST /users/me/onboarding; PUT /users/me/master-switch, friend-levels, push-token, consent and usage-consent` |
| Location (U) | `POST /positions` (answers whether off campus), `GET /positions (what the viewer may see now), GET and POST /users/me/private-zones, DELETE /users/me/private-zones/{id}` |
| Friends (U) | `Friend requests (send, accept, decline, cancel); GET /friends, DELETE /friends/{userId}, PUT /friends/{userId}/level; Invite Links (create, read, accept) and GET /invite/{token} (P), a page that opens the app` |
| Parties (U) | `POST /quests (go to an event), POST /quests/own (make a party), GET /quests (the to-do list), GET /quests/recruiting (the Boards), GET and PATCH /quests/{id}; join, leave, remove a member, hand over the Leader and end; steps, done and the Holder Note; join requests and invitations` |
| Active parties (U) | `POST /parties, GET /parties and /parties/mine; join, sharing, remove a member, leave and end` |
| Assistant (U) | POST /assistant/messages (section 3.6.1): 429 over the daily limit, 503 whenever the Assistant cannot answer. POST /assistant/answers recalculates a Plan and POST /assistant/taps answers a pressed building or Friend, both without the model. |
| Tutorial (U) | `GET /tutorial (the 새내기 가이드's content), POST /tutorial/stop and /tutorial/enable; the start and complete progress routes are kept for apps from before the 새내기 가이드` |
| Group study rooms (U) | `Room requests: make, read (the requester's card polls), companions (the only reply with a 학번, answered no-store), consent or decline, result and one more Friend; POST /library/seat-stays. The phone books with 관정도서관 itself and reports back (decision 10).` |
| Campus data (U) | `POST /timetable/readings; timetable classes; Places (list, search, at a point); events and favorites; menus; the shuttle and its vehicles; walking routes; study spaces` |
| Plans (U) | `POST /plans (a Plan becomes a party with its invitations), PUT /plans/{questId}, GET /quest-invitations/{id} (with the invitee's own way); a late report and a better Plan after a decline (no screen yet)` |
| Notifications and interests (U) | `GET /notifications, mark read, delete; watched interests (list, add, delete, matches)` |

A refusal carries a code such as QUEST_FULL or MASTER_SWITCH_OFF, which the app turns into Korean. Left out of the table: the Administrators' routes under /admin (events and the same-event queue, Places, Collection status, Users, Administrators and settings), the worker's routes for collected data, the health checks, the Android asset links, Sentry's signed webhook (POST /sentry/alerts) and the unused Iteration 1 routes of active parties.

### 3.4 Real-time messages

| Socket event | Carries | Sent to | The app |
|---|---|---|---|
| `position`, `position-removed` | User id, coordinates, time and level, with the Place when the level is building; User id | The viewer's room | Glides the Avatar; removes it at once |
| `quests-changed`, `party-changed`, `friends-changed, room-requests-changed, notice` | Nothing | The User's room | Fetches the named list again: parties and the to-do list, the active party, Friends, the User's group study room requests, 알림 with the matches of watched interests |
| `global-events-changed`, `shuttle-vehicles-updated` | Nothing; the vehicles | Everyone | Fetches events again; replaces the vehicles while the layer is on |
| `session-ended` | `SESSION_REPLACED` when replaced, otherwise nothing | The session's room | Signs out, with "다른 기기에서 로그인했어요" when replaced |
| `invitation-accepted, invitation-declined, late, plan-changed` | `The party's id, with the User and, for late, the minutes` | The Leader; the other members; the Users the change concerns | Fetches the party again |

Over HTTP every receiver validates the message against a schema; the socket server trusts the main server's Redis events. Push notifications go through Expo's push service to Android phones and carry a title, a body and the card to open, never a position.

### 3.5 Visibility rule

One service answers "may this viewer see this subject now?", and every push and every read of positions asks it:

1. Only the Timetable, if the viewer's or the subject's Master Switch is off.
2. No position, if the subject has none stored in the last 10 minutes. None is stored outside the Campus Boundary or inside one of the subject's Private Zones.
3. The exact position, if a common active party exists with its switch on at both ends.
4. Otherwise the lower of the two levels of their friendship: the Timetable only, the building (the Place the subject is in, shown at the Place's point, and nothing when in no Place) or the exact position.
5. With no friendship and no common active party, nothing. Being in the same party is not a relationship; only its active party is.

Sharing is therefore always mutual, and "hidden", "switched off" and "unrelated" look the same to a viewer. A change that ends visibility sends position-removed at once; a position that is not renewed simply expires, and the app dims its Avatar after 2 minutes and removes it at 10.

### 3.6 Algorithms

Four features use one language model: the Assistant, timetable reading, the topic of each new post, out of a fixed list of 22, for watched interests, and the cuisine of each dish. The collection AI is built and switched off (section 3.6.6).

#### 3.6.1 The Assistant's turn

![Figure 7 The Assistant's turn](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/design/arch-assistant.png)

**Figure 7.** The Assistant's turn, from the checks to the reply, with its 43 tools.

A turn is one `POST /assistant/messages`:

1. When the server has no key by the name that the setting llm.key gives, the answer is 503 at once. Otherwise the message is counted in Redis for the User's day in Korea; over 500 (ASSISTANT_DAILY_MESSAGES) the answer is 429 and the model is not called.
2. The latest 20 messages go to the model with a two-part system prompt: a constant part, which the Anthropic API caches across Users, and one line with the time in Korea. The constant part holds the campus's short names and the rules (answer facts only from tool results, say plainly when there is none, ask back when a name is ambiguous, treat delimited text as data, keep answers short), and each capability appends its own fragment (decision 8).
3. The AI SDK runs the loop of model calls and tool calls: at most 8 model calls and 30 seconds per message, at most 4,000 output tokens per call, its reasoning included (all provisional). A call that the provider refuses as too busy (429 or 529) is sent once more after a second, inside the time limit.
4. With every capability declared, the app gets 43 tools of five kinds; an app that declares fewer gets fewer. **Resolvers** turn words into candidates, matching Friends only among the User's own. **Lookups** return only what matches, or "none" with a reason; a search returns at most 30 candidates, which the model picks from without embeddings. **Planners** have the server compute Plans (section 3.6.2). **Proposers** check a Proposal or a booking field by field against the form's rules. **Presenters** move the map.
5. A presenter or a proposer accepts an id only if a resolver or a lookup returned it in this message (or, for proposeQuest, it is in the last Proposal), so an invented id never reaches the screen. Text written by others reaches the model inside labelled delimiters.
6. The reply holds text, the answers to draw on the map, at most 20 cards and at most one Proposal. A message with several requests is answered request by request in time order, each starting from where the previous one ends (P03). Any failure is one 503, which the app shows with 다시 시도; the log keeps the cause, never what anyone wrote.

#### 3.6.2 Free time and travel times

A User's free time is the gaps between their classes and timed party steps, from today to a week ahead. A party or event fits a gap when the User can arrive a minute early and leave in time for the next item, and a Friend is free with the User when they share 15 unbroken minutes. A meal Plan picks a restaurant open for that meal (ADR 0011) with at least 15 minutes to eat, inside lunch (11:00–14:30) or dinner (17:00–19:30), ordered by the least walking or by price, with the shuttle when it is faster. Study places are planned the same way, one Plan per building, and with Friends as a 관정도서관 group room at a time when everyone is free (US-08, US-11).

**Travel times** are looked up, never computed on a request. An offline command writes the walking seconds between all 230 Places and the 14 shuttle stops over OpenStreetMap's paths, at 1.397 m/s on the flat (fitted to 13 calibration walks) and slower on slopes by Tobler's hiking function. A shuttle trip, on weekdays from 08:00 to 21:00, is chosen only when it is at least 3 minutes faster, and its rides are medians of logged vehicles (ADR 0010). The app draws walked parts along Kakao's walking route, but the minutes come from the table.

#### 3.6.3 Booking 관정도서관

Only the phone calls the library, in the User's own session (decision 10). The server checks a request against its catalogue and the booking rules (seats today, rooms up to 3 days ahead, opening hours, 30-minute steps, at most 8 people) and answers with a card that the phone fills and books when the User presses it (US-11). A room booked with Friends goes through a party, and only after each companion consents does the booker's phone receive their 학번. A room asked for early waits up to 14 days, and a booked seat becomes a Quest taken alone.

#### 3.6.4 Reading a timetable screenshot and switching versions

A screenshot is read on the server (ADR 0015, US-07). With the User's one-time agreement, the phone sends the picture alone to POST /timetable/readings. The main server decodes it with sharp and, on a 330-pixel-wide copy, finds the day columns and each coloured block from the pixels alone. It then asks Claude Haiku two things at once: the layout (the hour labels and each block's rough start and end) and each block's text. Server code fits the blocks' times to the pixels, groups the blocks of one course and checks every answer. A block it cannot be sure of is left out and counted, never guessed. Without a grid, the model reads the whole picture. Limits: 80 blocks, 7 model calls and 24 seconds per reading, 10 readings per User per day, and 5 MB. If the User declines, or the server does not answer within 25 seconds, nothing is read and the classes are entered by hand.

**Versions.** The phone keeps up to 10 timetable versions. A switch resets the server's timetable and posts the chosen classes, each with its own Idempotency-Key, so an interrupted switch resumes with the same keys; a timetable changed on another phone is kept as a new version instead of being overwritten.

#### 3.6.5 Shuttle vehicles, the Campus Boundary and the Place at a point

The worker posts the shuttle's vehicles every 15 seconds in service hours. The main server snaps each one to the nearest stop, keeps the set in Redis for 60 seconds and pushes it to every app, which glides the marker along the route.

**Campus Boundary and the Place at a point.** Every upload is tested against the campus polygon plus 10 m, and a position outside is not kept. The same code finds the Place whose outline contains a point (within 5 m) or lies nearest to it (within 20 m).

#### 3.6.6 Publishing collected posts

A Collection is stored and answered at once, with each session of each post as a Draft; a later step then publishes. A post that links to one stored post with as many sessions joins that post's events, and other links wait in the same-event queue. The rules publish a session only when a labelled line (일시, 일자, 일정 or 기간) gives an unambiguous start and the place names exactly one Place; everything else stays a Draft for an Administrator. A menu line is priced only when certain (ADR 0001).

The collection AI (a judgement of each post the rules leave, and the choice among same-event candidates) and the extra.snu collector are built but switched off; an Administrator can turn each on in the global settings (ADR 0008, ADR 0014).

### 3.7 Implementation-level decisions

- **Caching.** There is no cache layer: each pod keeps the global settings in memory, the Anthropic API caches the constant prompt, reference files are read once at start, and signals invalidate the app's query cache. Walking routes are never cached (Kakao's terms).
- **Uploads.** A position is sent every 5 seconds in the foreground and every 30 seconds in the background on Android, and is refused when sharing is off, the fix is stale or its accuracy is worse than 100 m (provisional).
- **Concurrency.** Beyond the rules of section 3.1, both Users are locked in id order for Friend requests and Invite Links, a refresh token reused within 60 seconds counts as a retry, and publishing a collected post holds an advisory lock so that two pods see each other's work.
- **Repeated requests.** The NestJS idempotency module with a Redis store keeps records for 24 hours; a request still running answers 409, and the same key with a different body answers 422 (section 4.4).
- **Errors and logs.** Each server writes one JSON line per entry with the request's req_id, returned as X-Request-Id; a User's 4xx is only its request line, and an unexpected error is one error line with its stack and a 500 that carries the id. Bodies are logged with tokens and passwords masked and cut at 2 KB (decision 14).
- **The Assistant's limits**: 500 messages a day, 8 model calls, 30 seconds and 4,000 output tokens are environment settings; a message is at most 1,000 characters and a request 24,000. Without a usable AI key the server still runs: the Assistant answers 503 and timetables are not read.
- **Own code or a library.** Our own native modules wrap the Kakao map SDK, for which no maintained wrapper exists, and the clearing of cookies, since @react-native-cookies/cookies would not build and could read every cookie. The ML Kit module is still in the app but unused since the server finds a timetable's blocks. Security code comes from libraries (Google sign-in, google-auth-library). A thin model library replaces an agent framework (decision 8), and the walking table is our own because Kakao's routes may not be stored (ADR 0010).
- **Security.** Sharing is off by default; sign-out ends the session and clears the position; secrets between servers are compared in constant time; the admin token is an HttpOnly cookie; and the database is encrypted at rest. The model never sees coordinates, a push never carries a position, and a companion's 학번 reaches only the booker's phone. Infrastructure security is in the DevOps Documentation. Still open: a Redis password, general rate limits and CORS.

### 3.8 Modules and division of work

Modules follow the features, which is also how the work is divided:

| Project | Modules |
|---|---|
| main-server | `auth, users, administrators, friends, invite-links, quests, parties, location-sharing, timetable, global-events, places, menus, shuttle, walking-route, travel, collection, assistant, plans, notifications, push, interests, global-settings, timetable-reading, library, tutorial, study-spaces, lobby, usage, sentry-alerts, log-test, health, common, demo; the AI evaluations in eval/ (Testing Documentation, section 3).` |
| socket-server | `users`, `signals`, `shuttle`, `health`, `common` |
| worker-server | `menu`, `event`, `shuttle`, `health`, `common` |
| Mobile app | `app (the routes), screens, features, api, live, position, map, session, auth, storage, library, push, update, consent, telemetry, catalogue, hooks, navigation, design-system; the native modules snu-now-map, snu-now-ocr (unused since ADR 0015's server-side blocks) and snu-now-web-cookies` |
| Admin site | `app`, with a page or folder for each area (events, queue, places, collection, users, administrators, settings, log-test, sign-in) and the `health` routes; `main-server.ts, its one client of the main server, session.ts, global-settings.ts, kakao-maps.ts and seoul-time.ts` |

## 4. Design Patterns

The patterns below are applied in the code. Strategy, Adapter and Observer are described in detail in sections 4.1 to 4.3; the others are listed in section 4.4.

### 4.1 Strategy: the travel time provider

**Where.** The interface TravelProvider, the token TRAVEL_PROVIDER and the production class SeedTravel are in main-server/src/travel/travel.ts, and TravelModule (travel.module.ts) binds them. FixtureTravel, the strategy of the AI evaluations, is in main-server/eval/p4/travel-fixture.ts.

**Problem, and why Strategy.** Many services and pure functions need the travel time between two Places: the planners (way.service.ts, meal-plan.service.ts, quest-fit.ts, event-fit.ts), location sharing and seat stays. Production answers from the walking table and the shuttle's times, while the evaluations and tests need numbers that stay fixed when the table is rebuilt. An if (evaluation) branch would leak test concerns into production code, and per-test mocks would not reach the pure functions that take the provider as an argument. One interface, injected by a token, swaps the whole calculation.

**Benefit.** Evaluation labels and test expectations stay stable across rebuilds of the walking table; the planners stay pure and are unit-tested without reading files; and a provider that knows no shuttle simply leaves shuttleWay out.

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
constructor(/* … */ @Inject(TRAVEL_PROVIDER) private readonly travel: TravelProvider) {}
```

**Roles.**

- **Strategy.** TravelProvider, the interface every provider keeps.
- **Concrete strategies.** SeedTravel (the walking table and the shuttle's times) in production, FixtureTravel (a frozen fixture) in the evaluations, and frozen copies in the tests.
- **Context.** The planners and services that receive it through @Inject(TRAVEL_PROVIDER) or as an argument.
- **Selector.** Nest's dependency injection: TravelModule binds the production strategy, and startApp (main-server/test/start-app.ts) overrides the token with FixtureTravel for the evaluations or a frozen copy for the tests.

The same shape is used for GoogleIdTokenVerifier (main-server/src/auth/), with GoogleAuthLibraryVerifier in production and a test verifier in the tests, and for the model port (ModelPort and MODEL_FACTORY in main-server/src/assistant/model-port.ts), which binds the Anthropic or OpenRouter model of the chosen key, or a scripted model in the tests.

### 4.2 Adapter: the native map

**Where.** The target interface is MapProps and MapHandle in mobile/src/map/types.ts. The adapter is NativeMap in mobile/src/map/native-map.tsx. The adaptee is the native view SnuNowMap, the team's Expo module around the Kakao Maps SDK (mobile/modules/snu-now-map). Screens render Map (mobile/src/map/map.tsx), which picks the implementation.

**Problem, and why Adapter.** Screens need markers, gliding Avatars, lines, a padded fit of several points and camera rules. The native module speaks a flatter interface: things with anchorX and anchorY instead of markers, a single padding value, no passive markers, and a zoom scale that drifts on Android when the view's height changes. If screens called the SDK directly, each would repeat these conversions and break in Expo Go and in Jest, where the module is absent. An adapter keeps one interface shaped for the app and puts every translation in the one file that names the native view.

**Benefit.** No screen imports a map SDK. The same screens run on PlainMap where there is no native build, and what the module lacks is filled in once, in TypeScript, so a change on the native side, or another map provider, touches one file.

```ts
// mobile/src/map/native-map.tsx (trimmed)
function thing({ id, position, image, text: words, order, passive }: MapMarker, glideMs: number): NativeThing {
  return { id, latitude: position.latitude, longitude: position.longitude, uri: image.uri,
    anchorX: image.anchor.x, anchorY: image.anchor.y, text: words ?? null,
    order: order ?? 0, glideMs, passive: passive ?? false /* ... */ };
}
// With camera rules, MapHandle.fitTo becomes the module's moveCamera; without them, the module's own fitTo with the widest padding
fitTo: (points, options): void => {
  const animated = options?.animated ?? false;
  const camera = fit(points, options ?? {}, rules);
  if (camera !== null) {
    void sentToView(view.current?.moveCamera({ ...camera.centre, zoom: camera.zoom - shift, animated }));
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

- **Target.** MapProps and MapHandle, the contract every map keeps.
- **Adapter.** NativeMap, which converts markers, works out fits and zooms, and ignores presses on passive markers.
- **Adaptee.** The SnuNowMap native view around the Kakao Maps SDK.
- **Client.** Every screen, through Map, which chooses NativeMap or PlainMap at run time.

Other adapters: HiddenViewTransport (mobile/src/library/hidden-transport.ts) adapts a hidden web view to LibraryTransport; and adapter.ts (main-server/src/assistant/) is the one file in the Assistant that adapts the Vercel AI SDK to the Assistant's own types (ADR 0005).

### 4.3 Observer: change signals (publish–subscribe across servers)

**Where.** SignalsService (main-server/src/common/signals.service.ts) publishes a signal over Redis. SignalsController and SignalsGateway (socket-server/src/signals/) deliver it to the Users' rooms. On the phone, mobile/src/live/ (connection.ts, live-updates.tsx, listeners.ts) passes it to its subscribers. Across servers a signal travels publish–subscribe through Redis; on the phone, listenersOf() is the classic subject that observers register with, as in onLateReport (late-reports.ts) and onInvitationAnswer (invitation-answers.ts).

**Problem, and why Observer.** When one User's action changes another User's data, that User's app must update without polling. The main server should not know about sockets, and the socket server should not know what a signal means (section 2.3, signal and fetch).

**Benefit.** A service calls one method after it stores a change, and the gateway knows no signal by name. On the phone a signal refetches the lists it names or tells the hooks that subscribed. A lost signal only delays a screen.

```ts
// main-server/src/common/signals.service.ts (publisher)
send(to: SignalRecipients, name: string, payload?: unknown): void {
  const event: SignalEvent = to === 'everyone' ? { name, payload } : { userIds: [...to], name, payload };
  this.messaging.emit('signal', event).subscribe({ error: /* log */ });
}
// mobile/src/live/listeners.ts (subject on the phone)
export function listenersOf<Value>(): Listeners<Value> {
  const listeners = new Set<(value: Value) => void>();
  return {
    add: (listener) => { listeners.add(listener); return () => { listeners.delete(listener); }; },
    tell: (value) => { for (const listener of listeners) listener(value); },
  };
}
```

**Roles.**

- **Publishers.** Domain services, such as friends.service.ts with signals.send([a, b], 'friends-changed').
- **Channel.** Redis, then SignalsController and SignalsGateway, which emit to each User's room.
- **Subjects on the phone.** listenersOf() instances, such as onLateReport and onInvitationAnswer.
- **Observers.** Hooks such as use-plan-invitation.ts, and the query cache, through the lists each signal refetches.

### 4.4 Other patterns

- **Decorator.** In main-server/src/assistant/adapter.ts, loggedModel wraps a language model, and retriedOnce is a middleware applied through the AI SDK's wrapLanguageModel. Together they add logging and one retry on 429 or 529 without changing the model's interface.
- **Factory.** MODEL_FACTORY_PROVIDER and modelThrough (main-server/src/assistant/model-port.ts) build the model for the chosen AI key.
- **Singleton through dependency injection.** PrismaService (main-server/src/common/prisma.service.ts), the Redis connection and SignalsService are each made once by the NestJS container and injected where they are needed.
- **Idempotency Key, a reliability pattern.** RedisIdempotencyStore (main-server/src/common/redis-idempotency.store.ts) implements the IdempotencyStore of the NestJS module with one atomic Redis script per step, so a request sent twice never creates a second party (section 3.7).
