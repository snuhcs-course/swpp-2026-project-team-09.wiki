# SNU Now: Design Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

> **Status: draft, version 0.1.** Written during Iteration 1 planning on 2026-09-28. The system is not built yet, so everything on this page is the plan. The page is updated as implementation confirms or changes it.

SNU Now is a social map for Seoul National University's Gwanak campus. It is made for SNU students, who use it to attend events with companions, meet friends between classes and use campus services.

This page is written for the development team. It says which parts the system has, who owns which data, how the parts talk to each other and why each choice was made. Words with a capital letter, such as User, Party and Quest, are terms of the project glossary (`CONTEXT.md` in the repository) and are used with exactly that meaning.

Three marks are used on this page:

- **Decided** means the specs or the decision brief state it.
- **Planned** means a name, a path or a column was chosen to make this page complete. It is confirmed or changed during implementation.
- **Not decided** means the team has not chosen yet. Section 5 lists these points.

## Table of contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Architecture](#2-system-architecture)
  - [2.1 High-level architecture](#21-high-level-architecture)
  - [2.2 Components](#22-components)
  - [2.3 Inside the mobile app](#23-inside-the-mobile-app)
  - [2.4 Architectural patterns](#24-architectural-patterns)
  - [2.5 External libraries and services](#25-external-libraries-and-services)
  - [2.6 Architectural decisions and rationale](#26-architectural-decisions-and-rationale)
  - [2.7 The flows as sequence diagrams](#27-the-flows-as-sequence-diagrams)
- [3. Design Details](#3-design-details)
  - [3.1 Data model](#31-data-model)
  - [3.2 Where data lives](#32-where-data-lives)
  - [3.3 API](#33-api)
  - [3.4 Socket messages and messages between servers](#34-socket-messages-and-messages-between-servers)
  - [3.5 Visibility rule](#35-visibility-rule)
  - [3.6 Algorithms and AI](#36-algorithms-and-ai)
  - [3.7 Implementation-level decisions](#37-implementation-level-decisions)
  - [3.8 Planned feature modules](#38-planned-feature-modules)
- [4. Prototype findings and next steps](#4-prototype-findings-and-next-steps)
- [5. Not decided yet](#5-not-decided-yet)
- [6. Design Patterns](#6-design-patterns)

Sections 2, 3 and 6 together are the System Design that the course guideline asks for: System Architecture, Design Details and Design Patterns.

## 1. Document Revision History

| Version | Date | Key changes |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft |

## 2. System Architecture

### 2.1 High-level architecture

The system has two clients, four servers and two data stores. The mobile app talks to one API (main-server) and keeps one socket connection (socket-server). The servers talk to each other only through messages over Redis. Each database belongs to one server.

```mermaid
flowchart LR
  APP["Mobile app<br/>Expo, Android"]:::cli
  ADM["Admin site<br/>Next.js"]:::cli
  GOO["Google Identity"]:::ext
  KMAP["Kakao map SDK"]:::ext
  MAIN["main-server<br/>the only API"]:::srv
  SOCK["socket-server<br/>holds no data"]:::srv
  MATCH["match-server<br/>Matching, explanation"]:::srv
  WORK["worker-server<br/>collects only"]:::srv
  RED[("Redis")]:::db
  PGM[("PostgreSQL<br/>database main")]:::db
  PGX[("PostgreSQL<br/>database match")]:::db
  KROUTE["Kakao walking<br/>route API"]:::ext
  AI["AI model<br/>runtime"]:::ext
  SRC["Campus<br/>sources"]:::ext

  APP --->|"sign-in: ID token"| GOO
  ADM --->|"sign-in: ID token"| GOO
  APP --->|"map"| KMAP
  ADM --->|"map"| KMAP
  APP ==>|"HTTPS: all reads<br/>and changes"| MAIN
  ADM ==>|"HTTPS:<br/>administrative API"| MAIN
  SOCK ==>|"Socket.IO: positions<br/>and change signals"| APP
  MAIN -..->|"event over Redis:<br/>change signal,<br/>position"| SOCK
  MAIN -..->|"request and response<br/>over Redis:<br/>Matching request"| MATCH
  MATCH -..->|"request and response<br/>over Redis, retried:<br/>create Shared Quest"| MAIN
  WORK -.->|"request and response<br/>over Redis:<br/>collected data"| MAIN
  MAIN -->|"latest<br/>positions"| RED
  MAIN -->|"SQL"| PGM
  MAIN -->|"HTTPS:<br/>walking route"| KROUTE
  MATCH -->|"SQL"| PGX
  MATCH -->|"hashtags and<br/>event title"| AI
  WORK --->|"HTTPS: pages and<br/>shuttle endpoint"| SRC

  classDef cli fill:#e8f1ff,stroke:#3b6fb6,color:#111
  classDef srv fill:#eaf7ea,stroke:#3c8a3c,color:#111
  classDef db fill:#fff4d6,stroke:#b58a00,color:#111
  classDef ext fill:#f1f1f1,stroke:#777,color:#111
```

How to read the picture:

- An arrow points from the part that starts the exchange to the part that answers. The label says what travels.
- Colours: blue boxes are clients, green boxes are servers, yellow cylinders are data stores, grey boxes are external services.
- Thick arrows are the two connections of the clients to the servers. Dotted arrows are messages between servers. They pass through the Redis instance and are drawn from server to server so that the picture stays readable.
- The two databases are in one PostgreSQL 18 instance. The database `main` has PostGIS 3. Redis is version 8.
- main-server verifies a Google ID token with Google's public keys, which its library fetches from Google. This arrow is left out of the picture. Flow 4 in section 2.7 shows the check.
- The AI model runtime is a free model that runs on the server host. It is drawn as an external service because it is not the team's code.
- The mobile app never calls match-server or worker-server. The admin site has no data of its own.
- The servers run on a laptop with docker compose behind an https tunnel in Iteration 1.

### 2.2 Components

| Component | Responsibility | Owns which data | Talks to |
|---|---|---|---|
| **Mobile app** (`mobile`) | Shows the map, the Avatars and every panel laid over the map. Uploads the User's position. Fetches an item again when a change signal names it. | Access token and refresh token in the phone's secure storage. Nothing else is kept. A walking route is dropped when the screen is left. | main-server (HTTPS), socket-server (Socket.IO), Google Identity, Kakao map SDK |
| **Admin site** (`admin`) | Lets an Administrator review Drafts, set time, place and position, publish, edit and cancel Global Events, and read the collection status. | None. The Administrator's token is held in a cookie and forwarded. | main-server (HTTPS, from the server side of the site), Google Identity, Kakao map SDK |
| **main-server** | The only API. Sign-in and tokens, profile, timetable, Private Events, Global Events, Quests, Parties, Friends, Invite Links, Meetups, location and the visibility rule, buildings, dining, shuttle, walking route, administrative API. Sends change signals and positions to socket-server. | The main database. The latest positions in Redis. The private key that signs access tokens. | Both clients, PostgreSQL (main), Redis, socket-server, match-server, worker-server, Google Identity, Kakao walking route API |
| **socket-server** | Keeps the open connections. Verifies the access token when a connection is opened. Puts the connection in the User's own room. Pushes positions and change signals to the Users that main-server names. | None. | Mobile app (Socket.IO), main-server (events over Redis) |
| **worker-server** | Collects menus, events, shuttle stops and shuttle vehicle positions on a schedule and hands them to main-server. | None. | Campus sources (HTTPS), main-server (request and response over Redis) |
| **match-server** | Holds Matching requests, completes matches, produces the explanation sentence and asks main-server to create the Shared Quest. | The match database. | main-server (request and response over Redis), AI model runtime |
| **PostgreSQL 18** | One instance with two databases and separate roles: `main` (with PostGIS) and `match`. | | main-server uses `main` only. match-server uses `match` only. |
| **Redis 8** | One instance. Carries the messages between servers and keeps the latest positions. | | All four servers |

A seventh project at the repository root holds the tests that run the servers together. It is described in the Testing Documentation.

### 2.3 Inside the mobile app

No screen calls the native map module, the socket or the network directly. Each of them sits behind one module of the app.

```mermaid
flowchart TB
  SCR["Screens and panels<br/>Expo Router"]
  MAPC["Map component<br/>provider-neutral interface"]
  NAT["Native map module<br/>local Expo module, Kotlin"]
  KSDK["Kakao Maps Android SDK 2.15"]
  API["API client<br/>renews the session once, then repeats"]
  SOC["Socket client<br/>one connection"]
  SIGN["Sign-in module<br/>two operations: sign in, sign out"]
  BG["Background location task<br/>expo-location, expo-task-manager"]
  SEC["Secure storage<br/>tokens"]

  SCR -->|"markers, Avatars, route line,<br/>camera, tap events"| MAPC
  MAPC -->|"calls"| NAT
  NAT -->|"wraps"| KSDK
  SCR -->|"reads and changes"| API
  SOC -->|"positions move Avatars,<br/>signals cause a fetch"| SCR
  SCR -->|"sign in, sign out"| SIGN
  SIGN -->|"stores tokens"| SEC
  API -->|"reads tokens"| SEC
  BG -->|"uploads a position<br/>every 30 seconds"| API
```

### 2.4 Architectural patterns

| Pattern | Where it is used | Why |
|---|---|---|
| **Client-server** | The app and the admin site are clients of main-server. | Rules about who may see whom must be enforced in one place that the User's phone cannot change. The app never decides by itself who may be seen. |
| **Microservices with one database per owning service** | main-server owns the `main` database and match-server owns the `match` database. No server reads or writes another server's database. | Data ownership per service. A change in one server's tables cannot break another server. |
| **Event-based messaging between services** | NestJS messaging over the Redis transport. Two styles are used: events, which expect no answer, and request and response. | Servers stay independent: they share message shapes, not code or tables. |
| **Publish and subscribe for realtime delivery** | main-server publishes change signals and positions. socket-server delivers them to the rooms of the Users that main-server names. There is one room per User. | The sender does not need to know which phones are connected. |
| **Feature modules inside each NestJS service** | Each feature has its own module and folder directly under the source root, with its data transfer objects and entities inside. Code shared by the features of one server lives in `common`. | A teammate finds code by feature name in any server. It is the layout of the framework's own documentation and generator. |
| **Thin native module behind a provider-neutral component** | The Kakao Maps Android SDK is wrapped by the team's own native module. The rest of the app depends on one map component that does not mention Kakao. | The provider can be replaced by changing one component. Screens stay free of native calls. |

### 2.5 External libraries and services

Versions are the ones fixed on 2026-09-28. Where no version is given, none was fixed in the inputs. The version is then chosen at installation and recorded in the project's lockfile.

**Tools and data stores**

| Name | Version | Used by | Purpose |
|---|---|---|---|
| Node.js | 24 LTS | All projects | Runtime. Required by the NestJS CLI. |
| pnpm | not fixed | All projects | Package manager. Each project has its own manifest and lockfile. |
| TypeScript | 6.0.x | All projects | Language, strict mode. NestJS 12 and the lint tooling support up to 6. |
| oxlint | 1.85 | All projects | Linter with type-aware rules. |
| Prettier | 3.9 | All projects | Formatter. Print width 120, single quotes, trailing commas. |
| Vitest | 4.1.x | Servers, admin site | Test runner. The version the NestJS starter uses. |
| jest-expo | follows Expo SDK 57 | Mobile app | Test runner for the app. |
| PostgreSQL | 18 | main-server, match-server | Relational database. |
| PostGIS | 3 | main-server | Spatial functions for the shuttle position. |
| Redis | 8 | All servers | Messages between servers and latest positions. |
| Docker Compose | not fixed | Development and demo | Starts every server and data store with one command. |

**Servers**

| Name | Version | Purpose |
|---|---|---|
| NestJS (`@nestjs/core`) | 12.1.x | Server framework, ES modules, standard mode. |
| `@nestjs/config` | follows NestJS 12 | Settings, validated at startup. |
| `@nestjs/microservices` | follows NestJS 12 | Messages between servers over the Redis transport. |
| `@nestjs/websockets`, `@nestjs/platform-socket.io` | follows NestJS 12 | Socket connections in socket-server. |
| Socket.IO | 4.8 | Realtime delivery to the app. |
| `@nestjs/schedule` | follows NestJS 12 | Collection schedules inside worker-server. |
| `@nestjs/terminus` | follows NestJS 12 | Liveness and readiness checks. |
| `@nestjs/idempotency` | 0.0.1, pinned exactly | Makes creating requests safe to repeat. The official module, published 2026-09-25, so every upgrade is a deliberate step. |
| Prisma (`prisma`, `@prisma/client`, `@prisma/adapter-pg`) | 7.10.0, pinned exactly | Database access and migrations. The registry's `latest` tag points at the 8.0 release candidate, so the version is pinned. |
| `google-auth-library` | not fixed | Verifies Google ID tokens. |
| `ioredis` | not fixed | Redis client for the latest positions. |
| Zod | not fixed | Validates settings and incoming messages against a schema. |
| An HTML parser | not chosen | Reads the collected pages in worker-server. |

**Admin site**

| Name | Version | Purpose |
|---|---|---|
| Next.js | 16.3.x, newest patch | App Router, source folder. |
| React | 19.2 | Library for building the pages. |
| Tailwind CSS | not fixed | Styling. |
| Kakao Maps JavaScript SDK | not fixed | Map of the position picker. |

**Mobile app**

| Name | Version | Purpose |
|---|---|---|
| Expo SDK (`expo`) | 57 | App framework. New Architecture is mandatory. |
| React Native | 0.86 | Comes with Expo SDK 57. |
| `expo-router` | follows Expo SDK 57 | Navigation, template folder layout. |
| `expo-location`, `expo-task-manager` | follows Expo SDK 57 | Position while the app is open and in the background. |
| `expo-secure-store` | follows Expo SDK 57 | Keeps the tokens. |
| `socket.io-client` | 4.8 | The one socket connection. |
| `react-native-nitro-google-signin` | not fixed | Default implementation of sign-in with Credential Manager. |
| androidx.credentials | 1.6 | Android Credential Manager. |
| Kakao Maps Android SDK | 2.15 | The map, through the team's own native module. ARM devices only. |

**External services**

| Service | Used for | Called by |
|---|---|---|
| Google Identity | Sign in with Google, restricted to the hosted domain `snu.ac.kr` | Mobile app, admin site, main-server (verification) |
| Kakao map SDK | Drawing the map | Mobile app, admin site |
| Kakao walking route REST API | Walking route between two points | main-server, with a server key |
| SNU Co-op menu page, dormitory menu page, veterinary college cafeteria page | Menus | worker-server |
| SNU official events list and detail pages | Events, stored as Drafts | worker-server |
| The shuttle operator's route page and vehicle position endpoint (Busin), circular route 41946 | Shuttle stops and vehicle positions | worker-server |
| OpenStreetMap | Buildings, the shuttle route line and the Campus Boundary, loaded once as seed data | Loaded into the main database |
| AI model runtime | One explanation sentence per match. The model is not chosen yet. | match-server |

### 2.6 Architectural decisions and rationale

Each entry gives the decision, what else was considered and the reason. Costs are stated where the team accepted one.

**Structure and tools**

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| D1 | Six independent projects at the repository root: `main-server`, `socket-server`, `worker-server`, `match-server`, `admin`, `mobile`. Each has its own dependencies and configuration. There is no shared root configuration. | NestJS monorepo mode with `apps/` and `libs/` and one package manifest | The team wants a microservice architecture. Independence of dependencies, deployment and data matters more than sharing code. Standard mode is NestJS's default mode. **Cost:** message types are copied between servers, so payloads are kept small and are validated by the receiver. |
| D2 | NestJS 12.1, ES modules, TypeScript 6.0.x, Node 24, Vitest. Feature modules sit directly under `src/<feature>/`. | `src/modules/<feature>/` as in the earlier prototype | Follow the framework's own conventions. All official documents, samples and the CLI generator use `src/<feature>/`. |
| D3 | oxlint with type-aware rules, and Prettier with a print width of 120. | ESLint with the strict presets of typescript-eslint | oxlint is the default of the NestJS 12 starter. It covers 65 of the 66 rules of the strict type-checked preset of typescript-eslint. |
| D4 | Expo SDK 57 with React Native 0.86, New Architecture and Expo Router. | An older SDK for library compatibility | It is the most used SDK, with about half of weekly downloads. With Kakao chosen, no native library forces an older SDK. |
| D5 | Admin site on Next.js 16.3 with the App Router, a source folder and Tailwind. | None recorded | Latest stable version. |
| D6 | Demo environment: the servers run on a laptop with docker compose behind an https tunnel. | Cloud deployment | No cost. https is required for background upload. Cloud deployment is planned for the acceptance test (UAT) in Iteration 4. |

**Data**

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| D7 | PostgreSQL 18 with PostGIS, accessed through Prisma 7.10.0. | TypeORM 1.1, which has typed spatial columns. No PostGIS at all. | Prisma has the strongest query typing for the ordinary tables. The only spatial computation in Iteration 1 is placing the shuttle on its route, and it is kept in one module with raw SQL. Prisma 8 is still a release candidate. |
| D8 | One database per owning server (`main`, `match`). No access across databases. | A shared database | Data ownership per service. |
| D9 | Redis 8 keeps the latest location per User with an expiry of 10 minutes and no history. Redis also carries the messages between servers. | Storing locations in PostgreSQL. Keeping a history. | Only the newest position matters. Keeping no history is the more private choice. Documented practice (Uber, Grab, Redis) keeps the latest position only. |
| D10 | Coordinates of buildings, the shuttle route line and the Campus Boundary come from OpenStreetMap. | Reading them from Kakao, Naver or Google maps or their route APIs | The terms of Naver, Kakao, TMAP and Google forbid or limit storing their results. OpenStreetMap's licence (ODbL) allows storing and drawing with attribution. |

**Messaging and realtime delivery**

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| D11 | Positions are pushed to viewers with their coordinates over Socket.IO. Every other change is a small signal, after which the app fetches the item again. | Signal and fetch for positions too. Polling. | Published practice for live location pushes the payload at intervals of 2 to 10 seconds. Ten Users who all see each other and upload every 5 seconds cause 2 uploads per second, each pushed to 9 viewers, which is about 18 small messages per second in total. For data that changes slowly, fetching again keeps authorisation in one place. |
| D12 | Messages between servers use NestJS event-based messaging over Redis, delivered at most once. | A transactional outbox. A durable queue (BullMQ). | A lost signal only delays a screen update. Stored data stays correct, and the app fetches on connect, on reconnect and on return to the foreground. There is no periodic polling. The one message that must not be lost, match-server asking main-server to create the Shared Quest, is retried until acknowledged and handled once. A durable queue is reconsidered when notifications arrive in Iteration 2. |
| D13 | The app has one API (main-server) and one socket connection (socket-server). | The app calling match-server and worker-server directly | One address to expose through the tunnel and one place for authorisation. |
| D14 | worker-server only collects and hands data to main-server. | The worker writing its own database and serving its own API | The app keeps a single API. No server writes another server's tables. |

**Map, sign-in and tokens**

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| D15 | The map is the Kakao Maps Android SDK v2, reached through the team's own native module (a local Expo module). | Naver map with an existing React Native library. Google Maps. The Kakao JavaScript SDK in a web view. | Only Kakao offers both a map and a public walking route API in Korea. Naver's route API is for driving only. Google offers no directions in Korea. No maintained React Native library wraps the Kakao native SDK, and Kakao staff recommend the native SDK for apps. The Kakao SDK has built-in smooth marker movement. **Cost:** the team maintains Kotlin code, and the SDK runs on ARM devices only. |
| D16 | Sign-in uses Android Credential Manager (Sign in with Google), restricted to the hosted domain `snu.ac.kr` and verified again on the server. The default implementation is the free library listed in Expo's guide (`react-native-nitro-google-signin`). The fallback is the team's own native module. | The legacy Google Sign-In SDK. Browser-based OAuth. | Google removed the legacy sign-in APIs from play-services-auth 22.0.0 on 2026-08-26. |
| D17 | The access token lasts 1 hour. It is signed with a private key held by main-server and verified by the other servers with the public key. The refresh token lasts 30 days and rotates. | A secret shared by all servers. A 1-hour token without refresh, as in the earlier prototype. | Background location upload must survive longer than one hour. Other servers verify a token without calling main-server. |

**Domain**

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| D18 | Shuttle vehicles are placed on the real route. The operator's schematic position is converted into a fraction of the loop, and PostGIS returns the point at that fraction. | Straight lines between stops. Showing the schematic drawing. | The operator's endpoint returns pixel positions on a drawing, not coordinates. |
| D19 | Collected events are read by rules and stored as Drafts. An Administrator confirms time, place and position before publishing. | Extracting with a language model. Publishing automatically. | Dates and places written as free text are unreliable. In a later iteration AI fills what the rules could not read, the way the Haengsha project does, and the Administrator still confirms. |
| D20 | AI in Iteration 1 is an explanation module in match-server. It writes one sentence about what the matched Users have in common, using a free model run on the server, with a fixed fallback sentence. | AI deciding who is matched. A paid API. | The budget is not decided. The interface is built first so that later iterations extend it. A match never waits on the model. |
| D21 | Matching produces a Shared Quest, never a Party. | Matching creating a Party at once | Matching happens ahead of the event. A Party means being together now, with Location Sharing on and one Party per User. |
| D22 | Quest progress is kept per Holder. The Sub Quests themselves are shared. | One shared done-state | It removes every rule about who may end a step for everyone. |
| D23 | Positions outside the campus are discarded by server code that checks the Campus Boundary. | A PostGIS query per upload | The check runs on every upload. One fixed polygon does not need a round trip to the database. |
| D24 | Creating requests are made safe to repeat with NestJS's official idempotency module and a Redis store. The client sends a key in the `Idempotency-Key` header, and the server runs the handler once for each key. | Letting the app alone prevent repeats. Storing the key in PostgreSQL in the same transaction as the change. Letting the client choose the identifier of the new item. An interceptor written by the team. | The button can be protected in the app, but the phone's network library can resend a request by itself, and a lost response makes the app retry. The official module follows the same contract as widely used APIs. Redis is already part of the system and expires the records by itself. Cost: the module is new, so its version is pinned, and the team writes an interceptor with the same contract if the module proves unusable. |

### 2.7 The flows as sequence diagrams

The three demo flows of Iteration 1, and sign-in. Solid arrows are requests or pushed messages. Dashed arrows are answers.

#### Flow 1: Event participation

```mermaid
sequenceDiagram
  autonumber
  participant A as App of<br/>User A
  participant B as App of<br/>User B
  participant M as main-server
  participant X as match-server
  participant AI as AI model<br/>runtime
  participant S as socket-server

  Note over A,S: A published Global Event exists. Both Users are signed in and connected.

  A->>M: HTTPS, ask for Matching<br/>(Global Event, size 2)
  M->>X: request over Redis,<br/>open Matching request
  X-->>M: request is open
  M-->>A: request is open
  B->>M: HTTPS, ask for Matching<br/>(same event, size 2)
  M->>X: request over Redis,<br/>open Matching request
  X-->>M: request is open
  M-->>B: request is open

  Note over X: Enough requests for this<br/>event and size. The match is<br/>recorded as awaiting its Quest.
  X->>AI: interest hashtags and<br/>event title, with a time limit
  alt the model answers in time
    AI-->>X: one Korean sentence
  else absent, failed or too slow
    Note over X: fixed fallback sentence
  end

  loop repeated until main-server answers
    X->>M: request over Redis,<br/>create Shared Quest
  end
  Note over M: The match id is handled once.<br/>Quests held alone for this<br/>event are merged.
  M-->>X: Quest id
  M->>S: event over Redis, change signal (Quest)
  S->>A: Socket.IO, change signal
  S->>B: Socket.IO, change signal
  A->>M: HTTPS, read Quest
  B->>M: HTTPS, read Quest

  A->>M: HTTPS, create Party<br/>marked with the Quest
  Note over M: The database allows one<br/>running Party per Quest and<br/>one Party per User.
  M->>S: event over Redis, change signal (Quest)
  S->>B: Socket.IO, change signal
  B->>M: HTTPS, read Quest,<br/>which now names the Party
  B->>M: HTTPS, join Party
  Note over M: B holds the marked Quest and<br/>enters at once. Capacity is<br/>checked in the same transaction.
  M->>S: event over Redis, change signal (Party)
  S->>A: Socket.IO, change signal
  A->>M: HTTPS, read Party

  Note over A,B: Both turn the Master Switch on.
  A->>M: HTTPS, upload position
  Note over M: Check the upload and the<br/>Campus Boundary. Keep the latest<br/>position in Redis. Ask the<br/>visibility rule who may see A.
  M->>S: event over Redis, position of A for viewer B
  S->>B: Socket.IO, position of A with coordinates
```

#### Flow 2: Friend meetup

```mermaid
sequenceDiagram
  autonumber
  participant A as App of<br/>User A
  participant B as App of<br/>User B
  participant M as main-server
  participant S as socket-server

  A->>M: HTTPS, create Invite Link
  M-->>A: https address with a one-time token,<br/>valid 24 hours
  A-->>B: the link, sent through<br/>any messenger

  B->>M: HTTPS, read Invite Link
  M-->>B: who sent it, and that accepting<br/>starts Location Sharing
  B->>M: HTTPS, accept
  Note over M: One transaction. The link is<br/>marked used. The friendship is<br/>created with both switches on.
  M->>S: event over Redis,<br/>change signal (Friends)
  S->>A: Socket.IO, change signal
  A->>M: HTTPS, read Friends

  Note over A,B: Both have the Master Switch on<br/>and are inside the Campus Boundary.
  B->>M: HTTPS, upload position
  M->>S: event over Redis,<br/>position of B for viewer A
  S->>A: Socket.IO, position of B with coordinates

  A->>M: HTTPS, propose Meetup<br/>(title, place, start, optional finish)
  M->>S: event over Redis,<br/>change signal (Meetup)
  S->>B: Socket.IO, change signal
  B->>M: HTTPS, read Meetups
  B->>M: HTTPS, accept Meetup
  Note over M: A Shared Quest held by both is<br/>created with one Sub Quest built<br/>from the Meetup. No Party is created.
  M->>S: event over Redis,<br/>change signals (Meetup, Quest)
  S->>A: Socket.IO, change signals
  S->>B: Socket.IO, change signals
  A->>M: HTTPS, read Quests
  B->>M: HTTPS, read Quests
```

#### Flow 3: Campus services

```mermaid
sequenceDiagram
  autonumber
  participant C as Campus<br/>sources
  participant W as worker-server
  participant M as main-server
  participant D as PostgreSQL<br/>main
  participant R as Redis
  participant S as socket-server
  participant P as App

  Note over W: Menus are collected twice a day.
  W->>C: HTTPS, read the<br/>three menu pages
  C-->>W: pages
  Note over W: The team's own parsers<br/>read the pages.
  W->>M: request over Redis,<br/>collected menus
  Note over M: Validate against a schema.<br/>The same menu sent twice<br/>is stored once.
  M->>D: store menus and<br/>the collection time
  M-->>W: stored

  P->>M: HTTPS, read menus for a day and a meal
  M-->>P: menus by restaurant, prices, hours, last collection time
  P->>M: HTTPS, read shuttle route, stops and current vehicles
  M-->>P: route line, stops, latest vehicle positions

  loop every 15 seconds, weekdays 08.00 to 21.00
    W->>C: HTTPS, read the vehicle<br/>position endpoint
    C-->>W: positions on the<br/>operator's drawing
    W->>M: request over Redis,<br/>collected vehicle positions
    M->>D: PostGIS, point at this<br/>fraction of the route line
    D-->>M: coordinates
    M->>R: keep the latest position of each vehicle
    M-->>W: stored
    M->>S: event over Redis, vehicle position
    S->>P: Socket.IO, vehicle position<br/>with coordinates
  end
```

#### Flow 4: Sign-in and token renewal

```mermaid
sequenceDiagram
  autonumber
  participant P as App
  participant G as Google<br/>Identity
  participant M as main-server
  participant S as socket-server

  P->>G: Credential Manager, Sign in with Google,<br/>hosted domain snu.ac.kr
  G-->>P: Google ID token
  P->>M: HTTPS, sign in with the ID token
  Note over M: Verify signature, audience, expiry,<br/>verified email and that the hosted<br/>domain claim is snu.ac.kr.<br/>The first sign-in creates the User.
  M-->>P: access token (1 hour) and refresh token (30 days)
  Note over P: Tokens are kept in<br/>secure storage.

  P->>S: Socket.IO, connect with the access token
  Note over S: Verify the token with the<br/>public key. Join the User's own room.

  Note over P,M: More than one hour later
  P->>M: HTTPS, any request with the old access token
  M-->>P: refused as unauthorised
  P->>M: HTTPS, renew with the refresh token
  alt the refresh token is valid
    Note over M: The refresh token is replaced.<br/>The old one stops working.
    M-->>P: new access token and new refresh token
    P->>M: HTTPS, the same request again, once
    M-->>P: answer
  else renewal fails
    Note over P: Show the sign-in screen.
  end
```

## 3. Design Details

### 3.1 Data model

Every identifier is a UUID v4 generated by the database. Table and column names are **planned**. The specs fix the entities, their fields and their rules, not the names.

The entity for the glossary term User is `user`. `user` is a reserved word in PostgreSQL, so the table name is written in quotes in SQL or mapped to another name. This is settled when the first migration is written.

#### Main database (owned by main-server)

The main database is drawn in four parts, because one diagram of all 23 entities is too wide to read. Each part shows keys, references and state fields only. An entity that belongs to another part appears with its identifier only. The table after the diagrams lists the other fields.

**Users, Friends and Meetups**

```mermaid
erDiagram
  user {
    uuid id PK
    string google_subject UK
    string email
    boolean master_switch "off by default"
  }
  refresh_token {
    uuid id PK
    uuid user_id FK
    string token_hash UK
    timestamp expires_at
  }
  friendship {
    uuid id PK
    uuid user_a_id FK
    uuid user_b_id FK
    boolean a_sharing_on
    boolean b_sharing_on
  }
  invite_link {
    uuid id PK
    uuid inviter_id FK
    string token UK
    timestamp expires_at
    timestamp used_at
  }
  meetup {
    uuid id PK
    uuid proposer_id FK
    uuid receiver_id FK
    string state
    uuid quest_id FK
  }
  quest {
    uuid id PK
  }

  user ||--o{ refresh_token : "signs in with"
  user ||--o{ friendship : "is one side of"
  user ||--o{ invite_link : creates
  user ||--o{ meetup : "proposes or receives"
  meetup |o--o| quest : "becomes, when accepted"
```

**Quests and Parties**

```mermaid
erDiagram
  user {
    uuid id PK
  }
  global_event {
    uuid id PK
  }
  quest {
    uuid id PK
    uuid global_event_id FK
    uuid match_id UK
    string title
  }
  sub_quest {
    uuid id PK
    uuid quest_id FK
    string completion_kind
    boolean follows_event
  }
  holder {
    uuid id PK
    uuid quest_id FK
    uuid user_id FK
  }
  sub_quest_progress {
    uuid id PK
    uuid holder_id FK
    uuid sub_quest_id FK
    timestamp done_at
  }
  party {
    uuid id PK
    uuid leader_id FK
    uuid quest_id FK
    int capacity
    string join_policy
    timestamp ended_at
  }
  party_member {
    uuid id PK
    uuid party_id FK
    uuid user_id FK
    boolean sharing_on
    timestamp joined_at
  }
  join_request {
    uuid id PK
    uuid party_id FK
    uuid user_id FK
    string state
  }
  party_invitation {
    uuid id PK
    uuid party_id FK
    uuid invitee_id FK
    string state
  }

  global_event ||--o{ quest : "is pointed at by"
  quest ||--|{ sub_quest : "is made of"
  quest ||--|{ holder : "is held by"
  user ||--o{ holder : holds
  holder ||--o{ sub_quest_progress : records
  sub_quest ||--o{ sub_quest_progress : "is tracked in"
  quest |o--o{ party : marks
  user ||--o{ party : leads
  party ||--o{ party_member : has
  user ||--o| party_member : "is in at most one"
  party ||--o{ join_request : receives
  user ||--o{ join_request : sends
  party ||--o{ party_invitation : issues
  user ||--o{ party_invitation : "is invited by"
```

**Events and timetable**

```mermaid
erDiagram
  user {
    uuid id PK
  }
  global_event {
    uuid id PK
    string state
    string source_key UK
    int version
    uuid building_id FK
  }
  private_event {
    uuid id PK
    uuid owner_id FK
  }
  timetable {
    uuid id PK
    uuid user_id FK
    date first_day
    date last_day
  }
  timetable_entry {
    uuid id PK
    uuid timetable_id FK
    uuid building_id FK
    int weekday
  }
  building {
    uuid id PK
    string number
    string name
    point position
  }

  user ||--o{ private_event : owns
  user ||--o| timetable : keeps
  timetable ||--o{ timetable_entry : contains
  building ||--o{ timetable_entry : "is the place of"
  building |o--o{ global_event : "is the place of"
```

**Campus data**

```mermaid
erDiagram
  shuttle_route {
    uuid id PK
    string code UK
    linestring line
  }
  shuttle_stop {
    uuid id PK
    uuid route_id FK
    string name
    point position
  }
  restaurant {
    uuid id PK
    string name
    string source
  }
  menu_entry {
    uuid id PK
    uuid restaurant_id FK
    date served_on
    string meal_type
  }
  collection_status {
    uuid id PK
    string source UK
    timestamp last_success_at
    timestamp last_failure_at
  }

  shuttle_route ||--|{ shuttle_stop : has
  restaurant ||--o{ menu_entry : serves
```

A **place** appears in Global Events, Private Events, Sub Quests and Meetups. It is a building from the building list or a point on the map. To keep the diagrams readable, the reference to `building` is drawn for timetable entries and Global Events only.

| Entity | Fields from the specs | Notes |
|---|---|---|
| `user` | Google subject identifier, email, name, department, admission year, interest hashtags, Master Switch | Identified by the Google subject identifier. The first sign-in creates the row. An Administrator is a User whose email is on a list in main-server's settings. There is no Administrator table. |
| `refresh_token` | User, hash of the token, expiry | Stored hashed. Using a token replaces it. Signing out revokes all tokens of the User. |
| `friendship` | The two Users, one switch for each side | Created with both switches on. Ending it removes it for both. |
| `invite_link` | Inviter, random token, expiry after 24 hours, time of use | Works once. |
| `meetup` | Proposer, receiver, title, place, start time, optional finish time, state, Quest | States: proposed, accepted, declined, withdrawn, expired. A proposed Meetup cannot be edited. |
| `quest` | Title, optional Global Event, optional match identifier, optional explanation sentence | A wrapper. Time and place belong to the Sub Quests. Several Quests may point at the same Global Event. |
| `sub_quest` | Quest, title, place, start time, optional finish time, completion kind, whether it follows the Global Event | One level deep. Every Quest has at least one. The attending Sub Quest takes its time and place from the Global Event and cannot be edited by Holders. Completion kinds now: by time, by hand. |
| `holder` | Quest, User | One row per User who holds the Quest. |
| `sub_quest_progress` | Holder, Sub Quest, time it was marked done | Progress is personal. A Sub Quest whose finish time has passed counts as finished for everyone. This is computed when read, and nothing is written. |
| `party` | Title, capacity 1 to 8 (default 4), Join Policy, Leader, optional mark naming one Quest, time it ended | The mark is set at creation and never changes. The Party ends when the last Party member leaves. |
| `party_member` | Party, User, switch for the Party, time of joining | The switch starts on. The Party member who joined earliest becomes Leader when the Leader leaves. |
| `join_request` | Party, User, state | Used by Parties with the Join Policy Approval. |
| `party_invitation` | Party, invited Friend, state | The Leader invites Friends. An invited Friend enters on accepting, within capacity. |
| `global_event` | Title, description, start and finish time, place text, building, position, state, source link, original text, source key, whether an Administrator edited it, version | States: Draft, published, cancelled. The version is used for the check on Administrator edits. |
| `private_event` | Owner, title, start time, optional finish time, place, note | Only the owner can read or change it. |
| `timetable` | User, first and last day of the semester | One per User. |
| `timetable_entry` | Course name, weekday, start time, finish time, building, room text | Overlapping entries are accepted with a warning. |
| `building` | Building number, name, coordinates | Seed data from OpenStreetMap. |
| `shuttle_route`, `shuttle_stop` | Route code 41946, route line, stop names and coordinates | Spatial data from OpenStreetMap. |
| `restaurant` | Name, source site, operating hours as the original line of text | Three source sites. |
| `menu_entry` | Restaurant, date, meal type, menu name, optional price | The veterinary college page has no prices and no year in its dates. The year is taken from the collection date. |
| `collection_status` | Source, time of the last success, time and message of the last failure | When a collection fails, the stored data stays. |

States and allowed changes:

| Entity | States | Allowed changes |
|---|---|---|
| Global Event | Draft, published, cancelled, discarded | Draft to published. Draft to discarded. Published to cancelled. A discarded event stays stored, so that the next collection does not bring it back as a new Draft. A published event can be edited and stays published. Publishing requires a title, a start time and a position. |
| Meetup | proposed, accepted, declined, withdrawn, expired | Proposed to any of the other four. An unanswered Meetup expires at its start time. |
| Matching request | open, matched, withdrawn, expired | Open to any of the other three. An open request expires when the event starts or is cancelled. |
| Party | running, ended | Running to ended when the last Party member leaves. It never ends by itself. |

#### Match database (owned by match-server)

```mermaid
erDiagram
  matching_request {
    uuid id PK
    uuid user_id "identifier from main-server"
    uuid global_event_id "identifier from main-server"
    int group_size "2 to 4"
    string state "open, matched, withdrawn, expired"
    timestamp created_at "arrival order"
    uuid match_id FK
  }
  match {
    uuid id PK
    uuid global_event_id "identifier from main-server"
    int group_size
    string explanation
    string quest_state "awaiting Quest, Quest created"
    uuid quest_id "set by the answer of main-server"
  }
  match ||--|{ matching_request : "is formed from"
```

`user_id`, `global_event_id` and `quest_id` are plain identifiers. They are not foreign keys, because the rows they name live in another server's database.

#### Constraints that the database enforces

These rules must hold even when two requests arrive at the same moment. Checking them in server code alone is not enough, because two requests can both pass a check before either one writes.

| Rule | How the database enforces it (planned) |
|---|---|
| A User is in at most one Party. | A unique index on the User in `party_member`. The row is removed when the User leaves. |
| At most one running Party is marked with a given Quest. | A unique index on the Quest in `party` that covers only Parties that have not ended. |
| A Party never has more Party members than its capacity. | The capacity is checked inside the transaction that adds the Party member. The Party row is locked first, so two joins are handled one after the other. |
| A User has at most one open Matching request per Global Event. | In the match database, a unique index on User and Global Event that covers only open requests. |
| An Invite Link is used once. | The time of use is set by an update that succeeds only while it is empty and the link has not expired. The friendship is created in the same transaction. |
| A match creates one Shared Quest, however often the request is repeated. | A unique index on the match identifier in `quest`. A repeated request returns the Quest created the first time. |
| Collected data is stored once. | A unique source key per Global Event, per menu entry and per shuttle stop. |

### 3.2 Where data lives

| Data | Stored in | Kept for |
|---|---|---|
| Users, refresh tokens (hashed), friendships, Invite Links, Meetups | PostgreSQL, database `main` | Until removed |
| Quests, Sub Quests, Holders, progress per Holder | PostgreSQL, database `main` | Until removed |
| Parties, Party members, join requests, invitations | PostgreSQL, database `main` | Until removed |
| Global Events (Draft, published, cancelled), Private Events, timetables | PostgreSQL, database `main` | Until removed |
| Buildings, shuttle route line and stops, Campus Boundary | PostgreSQL, database `main`, as seed data. Spatial columns use PostGIS. The Campus Boundary is read into memory when main-server starts (planned). | Permanent |
| Restaurants, menu entries, collection status | PostgreSQL, database `main` | Until replaced by a later collection |
| Matching requests and matches | PostgreSQL, database `match` | Until removed |
| Latest position per User | Redis only | 10 minutes after the last upload |
| Latest position per shuttle vehicle | Redis only | Replaced by each collection |
| Access token and refresh token of the signed-in User | The phone's secure storage | Until sign-out |
| Administrator's token | A cookie of the admin site | Until sign-out |
| **Location history** | **Never stored** | |
| **Walking routes** | **Never stored or cached.** Kakao's policy does not allow it. The app drops the route when the screen is left. | |
| **Class Quests** | **Never stored.** They are computed from the timetable when the Quest list is read. | |
| Names, email addresses and locations of Users | **Never given to the AI model.** | |

### 3.3 API

**Planned; exact paths are confirmed during implementation.** The specs leave paths open on purpose.

- All paths are served by main-server. Requests and answers are JSON over HTTPS.
- A request carries the access token in the `Authorization` header, except sign-in and renewal.
- Positions and coordinates travel in the request body, not in the address, so that they do not end up in address logs.
- "Called from" names the screen or panel of the specs. The names are provisional until the wireframes exist.
- Access: **None** means no token is needed. **User** means any signed-in User. A narrower rule is written in brackets. **Administrator** means a User whose email is on the Administrator list, checked on every request. **Internal** means used by developers and the container setup.

| Area | Method | Path | Purpose | Called from (screen) | Access |
|---|---|---|---|---|---|
| Sign-in and tokens | POST | `/auth/google` | Exchange a Google ID token for an access token and a refresh token. The first sign-in creates the User. Refuses accounts outside `snu.ac.kr`. | Sign-in screen; admin sign-in page | None |
| Sign-in and tokens | POST | `/auth/refresh` | Replace the refresh token and return a new pair. | API client of the app; background location task | None (refresh token in the body) |
| Sign-in and tokens | POST | `/auth/sign-out` | Revoke the User's refresh tokens and turn the Master Switch off. | Profile screen | User |
| Profile | GET | `/users/me` | Read own profile. | Profile screen | User |
| Profile | PATCH | `/users/me` | Edit name, department, admission year and interest hashtags. | Profile screen | User |
| Timetable | GET | `/timetable` | Read own timetable: semester days and class entries. | Timetable screen | User |
| Timetable | PUT | `/timetable/semester` | Set the first and last day of the semester. | Timetable screen | User |
| Timetable | POST | `/timetable/entries` | Add a class. The answer carries a warning when it overlaps another class. | Timetable screen | User |
| Timetable | PATCH | `/timetable/entries/{entryId}` | Edit a class. | Timetable screen | User |
| Timetable | DELETE | `/timetable/entries/{entryId}` | Delete a class. | Timetable screen | User |
| Private Events | GET | `/private-events` | List own Private Events. | Map | User (owner only) |
| Private Events | POST | `/private-events` | Create a Private Event. | Private Event form | User |
| Private Events | PATCH | `/private-events/{eventId}` | Edit a Private Event. | Private Event form | User (owner only) |
| Private Events | DELETE | `/private-events/{eventId}` | Delete a Private Event. | Private Event form | User (owner only) |
| Global Events | GET | `/global-events` | List published Global Events for the markers. | Map | User |
| Global Events | GET | `/global-events/{eventId}` | Read title, time, place and source. Says whether the User holds a Quest for it. | Global Event card | User |
| Global Events | GET | `/global-events/{eventId}/parties` | List the Open and Approval Parties marked with a Quest for this event. | Global Event card | User |
| Quests | GET | `/quests` | List own Quests. Today's Class Quests are included in the same shape. | Quest list | User |
| Quests | POST | `/quests` | Attend a Global Event alone. Creates a Quest with the attending Sub Quest. | Global Event card | User |
| Quests | GET | `/quests/{questId}` | Read Sub Quests, Holders, the explanation sentence and the Party marked with this Quest. | Quest detail | User (Holder only) |
| Quests | DELETE | `/quests/{questId}/holders/me` | Drop the Quest. | Quest detail | User (Holder only) |
| Quests | POST | `/quests/{questId}/cancel` | Cancel the Shared Quest of an accepted Meetup. | Quest detail | User (Holder only) |
| Sub Quests | POST | `/quests/{questId}/sub-quests` | Add a Sub Quest. | Quest detail | User (Holder only) |
| Sub Quests | PATCH | `/quests/{questId}/sub-quests/{subQuestId}` | Edit a Sub Quest that a Holder added. | Quest detail | User (Holder only) |
| Sub Quests | DELETE | `/quests/{questId}/sub-quests/{subQuestId}` | Cancel a Sub Quest that a Holder added. | Quest detail | User (Holder only) |
| Sub Quests | PUT | `/quests/{questId}/sub-quests/{subQuestId}/done` | Mark a Sub Quest as done for this Holder only. | Quest detail | User (Holder only) |
| Matching | POST | `/global-events/{eventId}/matching-request` | Ask for Matching with a group size from 2 to 4. main-server passes it to match-server. | Global Event card | User |
| Matching | GET | `/global-events/{eventId}/matching-request` | Read the state of own request. | Global Event card | User |
| Matching | DELETE | `/global-events/{eventId}/matching-request` | Withdraw own request. | Global Event card | User |
| Party | GET | `/parties` | List Open and Approval Parties. Closed Parties are never listed. | Party list | User |
| Party | POST | `/parties` | Create a Party with a title, a capacity, a Join Policy and an optional mark. Refused when a running Party already carries that Quest; the answer names that Party. | Party form; Quest detail | User |
| Party | GET | `/parties/me` | Read own Party with its Party members and the Leader. | Party member list | User |
| Party | GET | `/parties/{partyId}` | Read one Party. | Party list; Quest detail | User |
| Party | PATCH | `/parties/{partyId}` | Change title, capacity and Join Policy. | Party settings | User (Leader only) |
| Party | POST | `/parties/{partyId}/join` | Enter, or create a join request when the Join Policy is Approval. A Holder of the marked Quest enters at once. | Party list; Quest detail; Global Event card | User |
| Party | DELETE | `/parties/{partyId}/members/me` | Leave the Party. | Party member list | User (Party member only) |
| Party | DELETE | `/parties/{partyId}/members/{userId}` | Remove a Party member. | Party member list | User (Leader only) |
| Party | PUT | `/parties/{partyId}/leader` | Hand the Leader role to another Party member. | Party settings | User (Leader only) |
| Party | GET | `/parties/{partyId}/join-requests` | List waiting join requests. | Party settings | User (Leader only) |
| Party | PATCH | `/parties/{partyId}/join-requests/{requestId}` | Accept or decline a join request. | Party settings | User (Leader only) |
| Party | POST | `/parties/{partyId}/invitations` | Invite a Friend. | Party settings | User (Leader only) |
| Party | GET | `/party-invitations` | List invitations sent to the User. | Party list | User |
| Party | PATCH | `/party-invitations/{invitationId}` | Accept or decline an invitation. | Party list | User (invited User only) |
| Party | PUT | `/parties/{partyId}/sharing` | Turn own Location Sharing with the Party on or off. | Party member list | User (Party member only) |
| Friends | POST | `/invite-links` | Create an Invite Link. | Friend list | User |
| Friends | GET | `/invite/{token}` | The https address inside an Invite Link. Android opens the app on the accept screen. | Opened from a messenger | None |
| Friends | GET | `/invite-links/{token}` | Read who sent the link and whether it can still be used. | Invite accept screen | User |
| Friends | POST | `/invite-links/{token}/accept` | Accept. Creates the friendship with both switches on. | Invite accept screen | User |
| Friends | GET | `/friends` | List Friends with the switch for each. | Friend list | User |
| Friends | DELETE | `/friends/{userId}` | End the friendship for both. | Friend list | User |
| Friends | PUT | `/friends/{userId}/sharing` | Turn own Location Sharing with one Friend on or off. | Friend list | User |
| Meetup | POST | `/meetups` | Propose a Meetup to a Friend. | Meetup form | User |
| Meetup | GET | `/meetups` | List Meetups proposed to the User and sent by the User, with their state. | Meetup list | User |
| Meetup | POST | `/meetups/{meetupId}/accept` | Accept. Creates the Shared Quest. | Meetup list | User (receiver only) |
| Meetup | POST | `/meetups/{meetupId}/decline` | Decline. | Meetup list | User (receiver only) |
| Meetup | POST | `/meetups/{meetupId}/withdraw` | Withdraw a Meetup that was not answered yet. | Meetup list | User (proposer only) |
| Location | PUT | `/location/master-switch` | Turn the Master Switch on or off. | Map | User |
| Location | POST | `/location/positions` | Upload a position with its time and accuracy. | Map; background location task | User |
| Location | GET | `/location/visible` | Read the positions the User may see now. Fetched once on connect. | Map | User |
| Buildings | GET | `/buildings` | List buildings, or search them by number or name. | Place picker | User |
| Dining | GET | `/dining/menus` | Read menus for a day and a meal, grouped by restaurant, with operating hours and the time of the last collection. | Dining view | User |
| Shuttle | GET | `/shuttle/route` | Read the route line and the stops of route 41946. | Shuttle layer of the map | User |
| Shuttle | GET | `/shuttle/vehicles` | Read the latest vehicle positions and whether the shuttle is in service. | Shuttle layer of the map | User |
| Walking route | POST | `/routes/walking` | Return the line, the distance and the duration between two points, or "no route". | Quest list; map | User |
| Administrative API | GET | `/admin/global-events` | List Drafts and published events. | Admin: event list | Administrator |
| Administrative API | GET | `/admin/global-events/{eventId}` | Read one event with its source link and original text. | Admin: event form | Administrator |
| Administrative API | POST | `/admin/global-events` | Create a Global Event by hand. | Admin: event form | Administrator |
| Administrative API | PATCH | `/admin/global-events/{eventId}` | Edit. The request carries the version that was loaded. Refused when the stored version is newer. | Admin: event form | Administrator |
| Administrative API | POST | `/admin/global-events/{eventId}/publish` | Publish a Draft. Refused without a title, a start time and a position. | Admin: event form | Administrator |
| Administrative API | POST | `/admin/global-events/{eventId}/cancel` | Cancel a published event. | Admin: event form | Administrator |
| Administrative API | POST | `/admin/global-events/{eventId}/discard` | Discard a Draft that is not an event. | Admin: event list | Administrator |
| Administrative API | GET | `/admin/collection-status` | Read when each source was last collected and whether it failed. | Admin: collection status page | Administrator |
| Health | GET | `/health/live` | Liveness check. Every server has it. | Not called from a screen | Internal |
| Health | GET | `/health/ready` | Readiness check. Every server has it. | Not called from a screen | Internal |

Refusals carry a reason that the app shows in Korean, for example: Party full, already in a Party, a Party already exists for this Quest, request waiting.

### 3.4 Socket messages and messages between servers

Message names and fields are **planned**.

#### From socket-server to the app (Socket.IO)

| Message | Carries | What the app does |
|---|---|---|
| `position` | User identifier, latitude, longitude, time of the report | Moves that User's Avatar smoothly from the previous position to the new one. |
| `shuttle-position` | Vehicle identifier, latitude, longitude, time of the report | Moves that vehicle on the shuttle layer. |
| `changed` | What changed and its identifier. Kinds: Party, Quest, Friends, Meetup, Matching, Global Event, invitation, join request, visible positions. | Fetches the named item again through the API. The signal carries no content. |

The app sends nothing over the socket except the access token when it connects. Positions are uploaded over HTTPS. The token travels in the connection's authentication data, not in the address.

When something ends visibility, such as leaving a Party, ending a friendship or turning a switch off, the viewer's app receives `changed` for visible positions. It fetches the visible positions again and removes every Avatar that is no longer in the answer.

#### Between servers (NestJS messaging over Redis)

| From | To | Style | Message (planned name) | Carries | Delivery |
|---|---|---|---|---|---|
| main-server | socket-server | Event | `signal.changed` | The Users or the Party to tell, what changed, its identifier | At most once |
| main-server | socket-server | Event | `position.push` | The viewers allowed at this moment, the User, the coordinates, the time | At most once. Lossy on purpose: only the newest position matters. |
| main-server | socket-server | Event | `shuttle.position.push` | Vehicle, coordinates, time | At most once |
| worker-server | main-server | Request and response | `collect.menus` | Menu entries and operating hours of one source | Answered with stored or refused |
| worker-server | main-server | Request and response | `collect.events` | Title, description, times, place text, source link and original text of each event | Answered with stored or refused |
| worker-server | main-server | Request and response | `collect.shuttle-stops` | Stops of route 41946 | Answered with stored or refused |
| worker-server | main-server | Request and response | `collect.shuttle-vehicles` | Each vehicle's position on the operator's drawing | Answered with stored or refused |
| worker-server | main-server | Request and response | `collect.failed` | Source, time, reason | Recorded in the collection status |
| main-server | match-server | Request and response | `matching.open` | User, Global Event, group size, interest hashtags, event title and start time | The answer goes back to the app |
| main-server | match-server | Request and response | `matching.withdraw` | User, Global Event | The answer goes back to the app |
| main-server | match-server | Request and response | `matching.status` | User, Global Event | The answer goes back to the app |
| main-server | match-server | Event | `global-event.changed` | Global Event, new start time or cancelled | At most once |
| match-server | main-server | Request and response, **retried** | `match.create-shared-quest` | Match identifier, Global Event, the matched Users, the explanation sentence | Repeated until main-server answers, also after a restart. main-server handles a match identifier once. |

The receiver validates every message against a schema, because message types are copied between servers and not shared.

### 3.5 Visibility rule

One module in main-server answers one question: **may this viewer see this subject now?** Every push and every read of positions asks this module. The app never decides by itself.

Decision procedure:

1. If the viewer's Master Switch is off, the answer is **no**.
2. If the subject's Master Switch is off, the answer is **no**.
3. If the subject is outside the Campus Boundary, or has no position newer than 10 minutes, the answer is **no**.
4. Look at each relationship between the two: their friendship, and a Party they are both in. If a relationship exists and its switch is on at both ends, the answer is **yes**.
5. Otherwise the answer is **no**.

Truth table. "On at both ends" means that the viewer's switch and the subject's switch for that relationship are both on. "Any" means the value does not matter.

| Viewer's Master Switch | Subject's Master Switch | Subject inside the Campus Boundary | Friendship, on at both ends | Common Party, on at both ends | Viewer sees the subject |
|---|---|---|---|---|---|
| Off | Any | Any | Any | Any | No |
| On | Off | Any | Any | Any | No |
| On | On | No | Any | Any | No |
| On | On | Yes | Yes | Any | **Yes** |
| On | On | Yes | No | Yes | **Yes** |
| On | On | Yes | No | No | No |

Consequences:

- One active relationship is enough. A User who turned off the switch for one Friend is still seen by that Friend when both are in the same Party with the Party switch on.
- Sharing is always mutual. Turning a relationship's switch off also stops the User from seeing the people of that relationship.
- Hidden, sharing off and no relationship look the same to a viewer: no Avatar. Nobody can tell why a User is not shown.
- The Master Switch starts off. Switches for a Friend and for the Party start on.
- The viewer's app dims an Avatar whose last report is older than 2 minutes and shows the time since that report. It removes the Avatar at 10 minutes.
- Any change that ends visibility removes the Avatar from the viewer's map at once.

### 3.6 Algorithms and AI

#### Matching

| Item | Design |
|---|---|
| Input | A request naming a Global Event and a group size from 2 to 4. |
| Grouping | Requests are grouped by Global Event and group size, in the order they arrived. |
| Completion | A match completes the moment enough requests exist for the same event and the same size. The earliest requests are taken. |
| Result | One Shared Quest for the matched Users. Never a Party. A Quest that a User held alone for the same event is merged into it. |
| Expiry | An open request expires when the event starts or when the event is cancelled. The User can withdraw it before. |
| Not used in Iteration 1 | Interests and timetables do not influence who is matched. Being in a Party does not prevent a request. |
| Same-moment requests | Planned: a request is stored and the match is formed inside one transaction in the match database, so that one request cannot end up in two matches. |

#### Explanation module

| Item | Design |
|---|---|
| Operation | One: given a match, return one sentence. |
| Input | The interest hashtags of the matched Users and the title of the event. Names, email addresses and locations are not given to the model. |
| Output | One Korean sentence about what the matched Users have in common. |
| Model | A free model run on the server. Which model is not decided. Running it is optional in the development setup. |
| Time limit | The model has a time limit. The number is not decided. |
| Fallback | A fixed sentence is used when the model is absent, fails or exceeds its time limit. A match never waits on the model. |
| Why a module of its own | AI is central to the product. The interface is built first so that later iterations extend it to deciding who is matched and to adding Sub Quests. |

#### Shuttle position on the route

The operator reports each vehicle as a position on a drawing, not as coordinates.

1. worker-server reads the vehicle positions on the drawing and sends them to main-server.
2. main-server finds the two stops between which the vehicle lies on the drawing, and how far it is from the first to the second, as a share between 0 and 1.
3. Each stop has a known fraction along the real route line, where 0 is the start of the loop and 1 is the point where the loop closes.
4. The vehicle's fraction of the loop is the first stop's fraction plus the share times the distance between the two stops' fractions. The step across the point where the loop closes is handled separately.
5. PostGIS returns the point at that fraction on the route line. Planned functions: `ST_LineLocatePoint` for the stops and `ST_LineInterpolatePoint` for the vehicle.
6. Only the latest position of each vehicle is kept. It is pushed to the apps with its coordinates.

The spatial queries are raw SQL in one module with a small interface. The rest of the code contains no spatial SQL. If the operator provides coordinates later, they replace the computed position.

#### Campus Boundary check

The Campus Boundary is one polygon from OpenStreetMap. main-server checks every uploaded position against it in server code, without a database query. Planned: the polygon is read into memory at startup and the check is a point-in-polygon test. A position outside is discarded and the User is recorded as hidden. The app sends every position it gets. Deciding is the server's job.

#### Class Quests from the timetable

Class Quests are computed when the Quest list is read. They are not stored.

1. Take today's date in the Asia/Seoul time zone.
2. If today is outside the semester's first and last day, there are no Class Quests.
3. Take the timetable entries whose weekday is today.
4. For each entry, return a Quest in the same shape as a stored Quest, with one Sub Quest. Its place is the class's building and its time is the class's time.

The Quest list shows stored Quests and Class Quests through one interface. The screen tells them apart by an icon only.

### 3.7 Implementation-level decisions

#### Caching and expiry

| Decision | Reason |
|---|---|
| The latest position per User is kept in Redis with an expiry of 10 minutes. Nothing else about location is kept. | Only the newest position matters, and no history is the more private choice. The expiry removes a User who stopped reporting without any clean-up job. |
| The app does not poll. It fetches the current state when it connects, when it reconnects and when it returns to the foreground. | A lost signal is repaired at the next of these moments. Polling would cost battery and requests for data that rarely changes. |
| The app fetches the visible positions and the shuttle positions once, then relies on pushed messages. | The first picture is complete at once. After that only changes travel. |
| The app uploads every 5 seconds while it is open, and only after the User moved a few metres. In the background it uploads every 30 seconds. | A User who stands still causes no traffic. The longer interval in the background saves battery. |
| Walking routes are never cached, on the server or in the app. | Kakao's policy does not allow it. |
| A Sub Quest whose finish time has passed counts as finished. This is computed when read. | No job has to write a state change at the right second. |

#### Concurrency handling

| Situation | Handling | Reason |
|---|---|---|
| Two Users join the last free place of a Party. | The capacity is checked inside the transaction that adds the Party member. | A check before the transaction could pass for both. |
| One User joins two Parties at the same moment. | The database allows one Party per User. | The rule holds whatever the server code does. |
| Two Holders create a Party for the same Quest at the same moment. | The database allows one running Party per Quest. The second Holder is led to the existing Party. | Matched companions do not split by accident. |
| Two Administrators edit the same Global Event. | An edit carries the version that was loaded. main-server refuses it when the stored version is newer. | The second Administrator is warned instead of overwriting the first one's work. |
| A collection arrives after an Administrator edited or published the event. | Later collections do not change that event. | The Administrator's work survives. |
| The same message arrives twice. | Storing is repeatable: the same event, menu or stop sent twice results in one record. A match identifier is handled once. | Repeating a message is always safe, so the sender may retry. |
| The same Invite Link is accepted twice. | The link is marked used in the transaction that creates the friendship. | A leaked link cannot be used a second time. |

#### Third-party SDK or own implementation

| Part | Choice | Reason |
|---|---|---|
| Map | Own native module (local Expo module, Kotlin) that wraps the Kakao Maps Android SDK. It offers: showing the map, moving the camera, image markers, Avatars that move smoothly between two positions, a route line, and tap events on markers and on the map. The map is not shown in a web view. | No maintained React Native library wraps this SDK. Kakao staff recommend the native SDK for apps. |
| Sign-in | A library first (`react-native-nitro-google-signin`), behind one module with two operations. If the library fails verification, the team writes its own native module of the same shape. | The library is the free one that Expo's guide lists for Credential Manager. The module boundary makes the replacement invisible to the screens. |
| Verification of Google ID tokens | A library (`google-auth-library`). The email address alone is not accepted as proof of the domain; the hosted domain claim must equal `snu.ac.kr`. | Token verification is security code that should not be written by hand. |
| Parsers for campus pages | Written by the team. | The source code of Siksha and Haengsha was read to learn which sources exist and how their pages are built. No code, pattern list or keyword list is copied from them, because their repositories carry no licence. |
| Spatial computation | PostGIS through raw SQL in one module. | Prisma was chosen for the ordinary tables. One module keeps the raw SQL in one place. |
| Background location | Expo's location and task modules with a foreground service and a permanent notification. | They are part of the SDK the app already uses. It requires a development build. |
| Position picker of the admin site | Kakao Maps JavaScript SDK. | The admin site is a web page on a registered domain, which is the use that SDK is meant for. |

#### Repeated requests

A phone can send the same request twice without the User doing anything: the response was lost, or the network library resent the request. main-server handles this with NestJS's official idempotency module, configured as the official documentation describes.

| Situation | Answer |
|---|---|
| A key arrives for the first time | The handler runs. The status and the body are stored for 24 hours. |
| The first request with that key has finished | The stored status and body, with the header `Idempotent-Replayed: true`. The handler does not run. |
| The first request with that key is still running | 409 with `Retry-After`. |
| The same key arrives with a different body or address | 422. It shows a defect in the client. |
| The first request ended with a server error | Nothing is stored. The same key can be tried again. |
| A request that requires a key arrives without one | 400. |

| Decision | Reason |
|---|---|
| Records are kept in Redis, which is configured never to evict them. | A record is small and expires by itself, so no cleanup job is needed. An evicted record would let a repeat run again. |
| Keys are scoped to the User. | Two Users can send the same key without meeting each other's results. |
| The key is required for requests that create something and have no rule of their own: adding a class to the timetable, creating a Private Event, proposing a Meetup, adding a Sub Quest, creating a Global Event by hand. | A repeat of these would create a second item. |
| Requests protected by a rule keep that rule: one Party for each User, one running Party for each Quest, one open Matching request for each Global Event, an Invite Link that works once. | The key removes repeats of one attempt. Two taps that make two keys are two attempts, and only the rule stops the second. |
| The app makes the key once for each action of the User, when the User confirms, and sends the same key on every retry. The key is a UUID from Expo's crypto module. | The server can only remove repeats that the client marks as repeats. |
| The app disables a button while its request is pending. | It prevents the second tap, which the key alone does not. |

#### Delivery guarantees

| Message | Guarantee | What happens when it is lost |
|---|---|---|
| Change signal | At most once | A list updates late. Stored data is always correct. The app catches up on connect, reconnect and return to the foreground. |
| Position | At most once, lossy on purpose | The next position arrives within seconds. |
| Create Shared Quest, from match-server to main-server | Retried until acknowledged, handled once | It cannot be lost. A User is never told about a match without getting the Quest. |
| Collected data, from worker-server to main-server | Request and response | The next scheduled collection sends the data again. Storing is repeatable. |

There is no general outbox and no durable queue in Iteration 1.

#### Security and privacy

| Decision | Reason |
|---|---|
| The Master Switch is off until the User turns it on. Consent is explained the first time. | Nothing is shared by default. |
| An upload is refused when the Master Switch is off, when its time is too old or in the future, or when its accuracy is implausible. | The switch means what it says, and false positions do not reach other Users. |
| Signing out revokes the refresh tokens and turns the Master Switch off. | No location is shared after the User left. |
| socket-server verifies the access token with the public key when a connection is opened. | It does not need to call main-server, and it cannot issue tokens. |
| The Administrator list is checked on every administrative request. In the admin site, access is checked where data is read or changed, not in the request proxy alone. | A single check at the entrance can be bypassed. |
| Each server validates its settings at startup and stops with a message naming the faulty setting. | Nobody debugs a half-configured server. |

#### Code quality rules that affect design

| Decision | Reason |
|---|---|
| The lint categories correctness, suspicious, pedantic and perf are errors. Explicit `any` and non-null assertions are banned. Return types are explicit. | Loosely typed code does not reach review. |
| The rule that rewrites imports into type-only imports is off in the servers. | It can break dependency injection. |
| The lint categories style and restriction are not enabled as a whole. | They contain rules that contradict each other. |
| The database image is built from the official PostgreSQL image with the PostGIS package added. | It runs without emulation on Apple Silicon. The official PostGIS image under emulation is the fallback. |

### 3.8 Planned feature modules

Module names are **planned**. Each module is a folder directly under the source root of its server. The task identifiers name the spec that describes the behaviour.

| Server | Module | Responsibility | Spec |
|---|---|---|---|
| main-server | `auth` | Sign-in with Google, access and refresh tokens, sign-out, Administrator check | P04 |
| main-server | `user` | Profile | P04 |
| main-server | `timetable` | Timetable and class entries | P06 |
| main-server | `private-event` | Private Events | P06 |
| main-server | `global-event` | Storing Global Events and serving published ones | P07 |
| main-server | `admin-event` | Administrative API | P12 |
| main-server | `collection` | Receives the worker's messages, validates and stores them, keeps the collection status | P07 |
| main-server | `building` | Building list and search, Campus Boundary | P07 |
| main-server | `dining` | Menus | P07 |
| main-server | `shuttle` | Stops, route line, vehicle positions, the module with the spatial SQL | P07 |
| main-server | `route` | Walking route through Kakao's API | P07 |
| main-server | `friend` | Friendships and Invite Links | P08 |
| main-server | `quest` | Quests, Sub Quests, Holders, progress, Class Quests | P08 |
| main-server | `party` | Parties, Party members, join requests, invitations | P08 |
| main-server | `location` | Upload, latest position in Redis, Master Switch | P08 |
| main-server | `visibility` | The one question of section 3.5 | P08 |
| main-server | `signal` | Sends change signals and positions to socket-server | P08 |
| main-server | `meetup` | Meetups | P08 |
| main-server | `matching` | Passes Matching requests to match-server and creates the Shared Quest of a match | P08 |
| socket-server | `gateway` | Connections, token check, rooms, pushing | P08 |
| worker-server | `menu`, `event`, `shuttle` | One module per kind of source, each with its schedule and parsers | P07 |
| match-server | `matching` | Requests, grouping, expiry, the retried request | P08 |
| match-server | `explanation` | The explanation module | P08 |
| every server | `health`, `common` | Health checks; code shared by the features of that server | P04 |

In P08 the pull requests follow this order: Friends, Quest, Party, Location, Signals, Meetup, Matching.

## 4. Prototype findings and next steps

### 4.1 Findings from the pre-iteration prototype and what changed

The team built a rushed prototype before Iteration 1 (branch `0.0/Main`). Iteration 1 restarts on a clean branch and uses the prototype as reference only.

| Attempted in the prototype | Result | Change for Iteration 1 |
|---|---|---|
| React Native 0.81 with Expo SDK 54, development build | Worked on an emulator | Kept. Upgraded to Expo SDK 57. |
| Naver map through a community library | Worked on an emulator with markers | Replaced by Kakao through the team's own native module, because only Kakao has a walking route API. |
| Legacy Google Sign-In library | Worked | Replaced by Credential Manager. Google removed the legacy API in August 2026. |
| Access token of 1 hour without refresh | Background uploads stopped at expiry | Refresh tokens added. |
| Four NestJS servers and the Next.js admin site, 9 containers | Ran locally | Four servers kept. One Redis instead of two. Sources organised as real feature modules instead of single files. |
| Location: upload over HTTP, latest position in Redis with an expiry of 120 seconds, the socket carried only hints, the app also polled every 30 seconds | Worked in tests. Never verified with two real phones. | Positions are now pushed with their coordinates. Polling removed. Expiry of 10 minutes, with dimming after 2 minutes. |
| Hand-written transactional outbox in main-server | Worked | Dropped. At-most-once signals, with a fetch on reconnect. |
| An accepted Meetup created a private Party of two | Led to an unresolved rule conflict when sharing with the Friend was off but sharing with the Party was on | A Meetup now creates a Shared Quest and no Party. Each relationship's switch is independent, and one active relationship is enough to be visible. |
| A Matching request put the User into a new Party at once | No result recorded | Matching now creates a Shared Quest. Users form the Party themselves. |
| PostGIS installed | Never used by any query | Used for the shuttle position. |
| Events were parsed only when the text matched one date pattern, and only the first 5 links were read | Most events were skipped | Every event is stored as a Draft with its original text. An Administrator completes it. |
| Menus stored as raw cell text from one site | Menu and price were not separated | Three sites. Menu name and price are separated. |
| Shuttle endpoint read every 60 seconds | Every response was empty, because all observations fell outside service hours | Observation during service hours is the first step. Vehicles are placed on the route line. |
| No linter, no formatter, no continuous integration. Large single-file screens and server code compressed into one line. | Hard to read and review | Strict lint and format from the first commit. Feature modules. A house rule of at most 30 changed files per pull request. |
| Background location | Never verified on a real device | A dedicated task (P17) with a verification list. |

### 4.2 Assumptions that Iteration 1 must confirm

These technical assumptions carry the design. Each has a stated fallback or consequence. The results are written into this section at the end of Iteration 1, together with the findings of the walk-through on two phones.

| Assumption | If it does not hold |
|---|---|
| Type-aware linting runs with TypeScript 6. | The TypeScript compiler runs in strict mode as a separate check. |
| The database image with PostGIS runs on Apple Silicon without emulation. | The official PostGIS image under emulation is used. |
| A real SNU account's ID token carries the hosted domain claim, and a Gmail account's does not. | The sign-in check must be redesigned. Not decided. |
| The native map module shows the map and moves an Avatar under the New Architecture. | The team lead decides the next step. A web view is not the fallback. |
| The sign-in library builds together with the Kakao SDK. | The team writes its own native sign-in module of the same shape. |
| The shuttle operator's endpoint returns vehicles during service hours. | The vehicle layer can only be built against saved samples. |
| The https tunnel address can be fixed. | Invite Links change with every restart of the tunnel, and old links stop working. |
| The roads in OpenStreetMap cover the whole shuttle loop. | The route line is corrected after the loop has been ridden once. |
| Background upload keeps running with the screen off and survives token expiry. | Recorded as a known limitation. Phone makers differ in how they stop background work. |

### 4.3 Planned for the next iteration and how

Iteration 1 builds the first part of the product that the proposal describes. The iterations named here follow the current schedule and may change.

| Planned | How |
|---|---|
| Reading collected events with AI (Iteration 2) | The Haengsha project's method: rules read first, then AI fills the start, the end and the place that the rules could not read. Every collected event is already stored as a Draft with its original text, so AI works from that text. An Administrator still confirms before publishing. Only the method is taken from Haengsha; no code is copied. |
| Matching with AI (Iteration 2) | The explanation module's interface is extended so that AI can also decide who is matched and add Sub Quests. Interest hashtags, the companions a User describes and free time start to influence who is matched. AI also recommends an existing match, whose Users will form a Party, to someone who is looking for companions. |
| Meetup with AI (Iteration 2) | AI suggests an activity, a place and a time that fit both Friends' timetables. The timetable API and the Meetup that becomes a Shared Quest exist after Iteration 1; the suggestion fills the proposal's fields before it is sent. |
| Notifications and cache updates (Iteration 2) | A notification must not be lost, unlike a change signal. A durable queue or an outbox is reconsidered at that point. |
| AI activity chat (Iteration 2) | The design has not started. The proposal describes a chat that calls the app's functions in sequence, with permissions checked by code before anything is carried out. |
| Private Events from a poster image, and the timetable from an image (Iteration 2) | The design has not started. The APIs for Private Events and for the timetable exist after Iteration 1. |
| Build and test workflow (Iteration 2) | Every project already runs lint, format and tests with one command each. The workflow runs the same commands. |
| Map interface and location privacy with Private Zones, updates to Shared Quests, improvements to the AI chat (Iteration 3) | The design has not started. Only the Campus Boundary hides a User in Iteration 1. |
| Verified completion of a Sub Quest, such as scanning a code at the venue (later) | The completion kind is a field of the Sub Quest, so a new kind is added without changing the structure. |
| Cloud deployment (Iteration 4, for the acceptance test, UAT) | The servers already run as containers with docker compose. |
| Release and beta test (Iteration 5) | The design has not started. |

## 5. Not decided yet

These points are open. Nothing on this page should be read as deciding them.

| Open point | Why it matters |
|---|---|
| Wireframes and screen transitions (P09) | Screen names on this page come from the specs and are provisional. |
| Exact API paths, message names, table names and columns | Everything in sections 3.1, 3.3, 3.4 and 3.8 is planned. |
| Numbers for non-functional requirements other than the ones stated here | For example the distance a User must move before an upload, the limits for a refused upload, and the time limit of the AI model. |
| Which free model runs the explanation | The module works with the fallback sentence until then. |
| Whether the tunnel address can be fixed | Invite Links need a fixed https address. |
| Which HTML parser worker-server uses | |
| Which connections receive shuttle positions | All connected apps, or only those with the shuttle layer on. |
| How match-server learns that a Global Event was cancelled or that its start time changed | Planned as an event from main-server. An event can be lost. |
| The identifier of a Class Quest | Class Quests are not stored, so the database does not generate one. |
| Whether declining an Invite Link uses it up | |
| What the address of an Invite Link shows when the app is not installed | |
| Where the state "hidden" of a User outside the Campus Boundary is recorded | |

## 6. Design Patterns

The course asks for this section in Iteration 5: a list of the design patterns applied in the code, with at least two documented in detail. It will be written when patterns are introduced or refactored in the code. No pattern is claimed before the code exists.
