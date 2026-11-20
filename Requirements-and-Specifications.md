# SNU Now: Requirements and Specifications

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026 · Version 4.0 (Iteration 4, 2026-11-20)

This page describes what SNU Now does and how it looks to its users, as built at the end of Iteration 4. It describes only what works end to end. Work that is switched off, frozen or planned, and the parts of the app that show only sample data, are listed in [section 5.3](#53-switched-off-frozen-and-planned).

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements): [terms and roles](#51-terms-and-roles), [user stories](#52-user-stories), [switched off, frozen and planned](#53-switched-off-frozen-and-planned)
6. [Non-functional Requirements](#6-non-functional-requirements): the requirements, key constraints
7. [User Interface Requirements](#7-user-interface-requirements): [rules for every screen](#71-rules-for-every-screen), [screen flows](#72-screen-flows), [screens](#73-screens)

## 1. Document Revision History

| Version | Date | Key changes |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype. A Quest now carries recruiting (capacity, Join Policy, Boards) and a Party is the group sharing location now. Friends connect by Friend ID or Invite Link. One session per User, Onboarding and consent added. Competitive landscape checked again. Non-functional requirements carry the implemented values. UI requirements follow the wireframes, with screen flows and the built screens. |
| 2.0 | 2026-10-22 | **Retired:** the Meetup (a plan with a Friend is now a 비공개 파티). **Frozen:** AI 매칭, kept in the app with no story. **Added:** the SNU Now AI assistant, a timetable read from a screenshot on the phone, timetable versions, a party's steps (일정) and invitations, the 파티 tab, and 내 정보 with the week grid; the real servers run end to end. The document describes only what works end to end, calls gatherings parties and to-do items Quests, and shows the screens as built. |
| 3.0 | 2026-11-06 | **Retired:** the 메뉴 tile of 편의기능 (menus open from a 식당 pin). **Added:** in SNU Now AI, joining before recruiting, 공강 파티 and meals with the Friends who are free (US-AI-04, 06 to 08); the new Epic 10, 새내기 튜토리얼 (US-TUTOR-01 to 05), and Epic 11, 관정도서관 (US-LIB-01 to 05); profile editing, the 학번, 학적상 이름 and 소속 in the profile, and app updates (US-AUTH-03 to 05); one pin for things at one place (US-LOC-05); events published on their own (US-EVENT-03); 알림 and choosing a party (US-QUEST-05, 06); the 공부공간 layer (US-STUDY-01); how each event was published and what collection left unsettled, on the admin site (US-ADMIN-02, 03); events that run for days; NFR-14 to 16; UI-13, UI-14 and Flows 6 to 8. **Changed:** the epics are numbered without a gap (Active party 6→5, Friends 7→6, Timetable 8→7, Administration 9→8, AI Assistant 10→9), and Epics 1 and 7 are now "Sign-in and profile" and "Timetable, routes and campus services"; the Leader hands the role over before leaving; ending a friendship keeps waiting party invitations; the member who activated a party ends its activation; NFR-12 adds answer quality, and what is not measured yet, including the targets of NFR-02 to 04 and 09 set for Iteration 3, is to be measured in Iteration 4. **Dropped from the plan:** organizer accounts. **Document:** section 5.3 lists switched-off, frozen and planned work and the parts of the app that show sample data, and the NFR table gives each requirement's result at Iteration 3. |
| 4.0 | 2026-11-20 | **Added: SNU Now AI answers on the map, in an answer frame that replaces the chat sheet, with plans the server computes, invitations sent from a plan and a plan taken alone (US-AI-09 to 12; US-AI-01, 02, 04, 07 and 08 changed); push notifications and the Notifications kept in 알림 (US-QUEST-05, 08, 09); Favorite Events and watched interests (US-EVENT-04, 05); a level for each Friend, Private Zones and what each Friend sees (US-LOC-02, 06, 07); a first run and a tour of the tabs (US-AUTH-06, 07); sent requests, and a Friend Request to a fellow member (US-QUEST-07, US-FRIEND-03); a pressed building's card (US-CLASS-04); a timetable screenshot read by the server's AI after the User agrees (US-CLASS-02, NFR-13); the admin site's Settings page (US-ADMIN-04); a study room at a time the Assistant finds (US-LIB-06). Changed: the + tab opens 파티 만들기; the 행사 tab is rows with a detail sheet; the 새내기 튜토리얼 is a list with guides on the map; the 관정도서관 seat card has a time bar and a seat picture; the name and department come from the SNU account and cannot be edited. Retired: the chat sheet, AI 매칭 in the app, 파티 채팅, 오늘의 발자국 and 빈 시간 말하기. Document: section 5.3 and the NFR table are at Iteration 4; section 6.2 lists the key constraints; NFR-01 to 04, 09 and 10 are still not measured, and their measurement moves from Iteration 4 to Iteration 5; the map's events in US-EVENT-01 and UI-02 are described as built; the screenshots of the changed screens were taken again from releases 26.11.18-2 and 26.11.20-1, apart from the few named in their sections.** |

## 2. Project Abstract

SNU Now is a social map of Seoul National University's Gwanak campus for its students. A student signs in with an SNU Google account and sees on one map their friends, the events they starred or that match their interests, today's classes, cafeteria menus, the shuttle and places to study (공부공간). Events from university notices are published automatically when their time and place are clear, otherwise after an Administrator checks them. A student who wants company for an event joins or opens a party (파티), on a Board or with invited Friends. Members who accept an activation (활성 파티) see each other on the map until they part. Friends connect by a Friend ID or a one-time Invite Link and plan in a private party (비공개 파티). Location Sharing is off until the User turns it on, works only on campus and keeps no history. Each Friend sees the User at a level the User chooses: the Timetable only, the building, or the exact position. Nobody sees the User inside a Private Zone the User draws. The AI assistant "SNU Now AI" answers on the map. It draws a plan for a meal or a meeting with Friends, with each person's way and time to leave, shows events, recruiting parties and study spaces where they are, sends the invitations for a plan, and books 관정도서관 seats and study rooms. SNU Now sends push notifications for invitations, the time to leave and new events that match what a User asked it to watch. New and exchange students get a 새내기 튜토리얼 of fifteen quests. SNU Now is an Android and iOS app with a web admin site.

## 3. Customer

**General audience.** Students of SNU's Gwanak campus who have an SNU Google account and a smartphone. They move between buildings on a hillside campus all day, and today they piece together timetables, events, menus, the shuttle and library seats from separate services.

**Specific customer types.**

| Customer type | Situation | What SNU Now gives them |
|---|---|---|
| A student who wants company for a campus event | Sees an event in the 행사 tab and does not want to go alone. | The parties already going, or one to open and recruit on a Board; SNU Now AI first shows those they could join. On the day the active party shows the members on the map. |
| Two friends with a gap between classes | Both are free for an hour somewhere on campus and would otherwise message "어디야?". | Each other's location on the map and a private party with a place and a time. Or SNU Now AI: "오늘 점심에 누구 돼?" draws on the map where and when they can eat together, and "이대로 초대" sends the invitation. Or "만나고 싶다" on a Friend's card. |
| A student deciding where to eat or whether to wait for the shuttle | Close to lunchtime, near a shuttle stop. | Today's menus by restaurant with prices, the restaurants pinned on the map, and the shuttle's stops, route and vehicles, or the notice that it is not running. Or one question to SNU Now AI. |
| A new or exchange student | In the first weeks, does not know where to get the student card or how 관정도서관 is booked. | The 새내기 튜토리얼: fifteen quests with their places on the map and official links, shown to students whose admission year is this year or later or whose 소속 is 교환학생, and turned on by anyone else from 내 정보. |

Administrators are team members who use a separate admin site to check and publish the events not published on their own, to correct or cancel any event, and to choose the AI's key on its Settings page.

## 4. Competitive Landscape

The competitors were checked against their store pages, help pages and public code on 2026-10-08.

- **Live-location sharing:** Apple Find My, Google Maps, KakaoMap 친구 위치. Friends' positions anywhere, always on or for a set time.
- **Social maps:** Bump (formerly Zenly), whoo. Friends' live positions with a history of the places they visited.
- **Campus apps:** Campify (Canada, 2025) shows friends' presence on campus and reads a timetable from a screenshot, without a map. 에브리타임 and SNUTT offer timetables and boards.
- **SNU services:** 행샤 lists events read from notices, 서울대 캠퍼스 맵 shows buildings and a shuttle tab, and Siksha shows cafeteria menus.

O = offered, △ = partly, X = not offered.

| Feature | Find My / KakaoMap | Bump / whoo | Campify | 에브리타임 / SNUTT | 행샤 | 캠퍼스 맵 / Siksha | SNU Now |
|---|---|---|---|---|---|---|---|
| Friends' live location on a map | O | O | X | X | X | X | **O** |
| Location shared only on campus, with no history | X | X | △ | X | X | X | **O** |
| Location shared within a group meeting now, Friends or not | △ | X | X | X | X | X | **O** |
| Campus events in a list and on the map | X | X | △ | △ | △ | △ | **O** |
| Finding companions for an event, recruiting on a Board | X | X | X | X | X | X | **O** |
| Today's classes shown with their place | X | X | △ | O | △ | X | **O** |
| Proposing a meeting with a place and a time | X | X | △ | X | X | X | **O** |
| Cafeteria menus / shuttle vehicles on the map | X | X | X | △ | X | O / △ | **O** |

**How SNU Now differs.**

1. **One question, answered on the map. A User asks SNU Now AI in their own words, such as "오늘 점심에 누구 돼?" or "반납해줘". The plan, the ways, the places and the times are drawn where they are, and are corrected with chips or by dragging the time band.** Nothing is made, joined or booked until the User presses the card's button. Free time, walking times on the campus's paths and which options fit are computed by SNU Now itself, not guessed by the AI.
2. **From an event, to the people going, to the place where they meet.** No competitor takes a student from an event to companions and then shows the group converging on the map.
3. **Location that is deliberate, short and bound to the campus.** Sharing is off by default, has a level for each Friend (the Timetable only, the building or the exact position) and a switch for each active party, is never kept inside a Private Zone, is hidden outside the campus, and keeps only the latest position for ten minutes. Bump and whoo keep a history, and Find My shares anywhere.
4. **One map for people, events and campus services**, including the places to study, where a student uses several apps today.

## 5. Functional Requirements

### 5.1 Terms and roles

The stories use the project's terms, written with a capital letter where they name a role or a record. The screens are in Korean, and some words on screen differ from the terms. Two different fields are labelled "학번" on screen: the Admission year and the Student Number.

| Term | On screen | Meaning |
|---|---|---|
| User |  | A student signed in with an SNU Google account. |
| Session |  | The app signed in on one phone for a User. |
| Admission year | 학번 (기본 정보, such as "22학번") | The year a User entered SNU. |
| Student Number | 학번 (도서관 예약 정보) | A User's nine-digit student number at SNU, such as "2026-12345". |
| Affiliation | 소속 | Whether a User is an undergraduate (학부), a graduate student (대학원) or an exchange student (교환학생). |
| Avatar | 아바타 | The figure that stands for a User on the map. |
| Friend | 친구 | Two Users connected to each other. Friendship is always mutual. |
| Friend ID | 친구 ID | A User's 8-character code, by which others send them a Friend Request. |
| Friend Request | 친구 요청 | A request to become Friends, sent to the holder of a Friend ID. |
| Invite Link | 초대 링크 | A one-time link that makes whoever accepts it the sender's Friend. |
| Global Event | 행사 | An activity with a time and a place, published to every User. |
| occurrence (회차) | session (admin site) | One time and place of an event, as read from a post. |
| Administrator | Administrator (admin site) | A team member who checks, publishes and corrects events on the admin site, who can make two Users Friends or end their friendship, and who chooses the AI's key on the Settings page. |
| Draft |  | A Global Event that is not yet published. |
| Collection | Collection status (admin site) | One run of the worker server reading a source outside the project, such as the university's events list, the Co-op's menu page or the shuttle's vehicle positions. |
| Publication Route | Publication Route (admin site) | How a published Global Event came to be published: by an Administrator, by a Rule, or by a Judgement (AI reading, which is switched off). |
| party | 파티 | A gathering of Users around an activity, with a title, a time, a place, a capacity, a Leader and a Join Policy. |
| member | 멤버 | A User who belongs to a party. |
| Leader | 파티장 | The member of a party who holds authority over its settings and over who enters it. |
| step | 일정 | One part of a party's plan, such as attending the event or going to a café afterwards, with its own time and place. |
| Join Policy | 공개 (바로 참여, 승인 후 참여), 비공개 | How Users enter a party: open (at once), approval (the Leader accepts) or private (by the Leader's invitation only). Open and approval parties are 공개 파티, private ones 비공개 파티. |
| Board | 게시판 | One of four lists where open and approval parties recruit: 식사, 진로, 취미, 공연. |
| active party | 활성 파티 | The members of one party who are together now and share their locations. |
| activation | 활성화 | The start of a party's active party by one member with "파티 활성화"; the other members accept it ("참여") or decline it ("거절"). |
| Quest | 퀘스트 | An item of the User's to-do list: a party with a time, or a class of the User's timetable. |
| Location Sharing | 위치 공유 | Visibility on the map within one friendship or one active party. In a friendship each Friend picks a level for the other (the Timetable only, the building, or the exact position), and both see the lower one. The members of an active party see exact positions. |
| Campus Boundary |  | The outline of the campus plus 10 m. |
| Place | 장소 | A building or a named spot on the campus, such as 제1공학관 (301동). |
| Study Space | 공부공간 | A place on the campus to study, such as a reading room or a student lounge. |
| Timetable version | 시간표 | One of the timetables a User keeps; the current one is the User's timetable. |
| Free Time | 공강 | A stretch of a User's day not taken by a class or by a timed step of their parties. |
| Travel Time | 이동 시간 ("도보", "셔틀") | The time from one Place to another on foot or by the circular shuttle. |
| Restaurant | 식당 | A dining place on the campus whose daily menu is collected. |
| Assistant | SNU Now AI | The AI a User asks in the app. Its answer is drawn on the map. |
| Proposal |  | A party the Assistant filled in from what a User wrote, for the User to make or edit. |
| Tutorial | 새내기 튜토리얼 | A guide to campus life for new students, made of 15 Tutorial Quests. |
| Tutorial Quest | 퀘스트 (in the 새내기 튜토리얼) | One task of the Tutorial, such as getting the student card. It is not a Quest; "quest" in lowercase means a Tutorial Quest. |
| Master Switch | 위치 공유 (내 정보) | The one switch that turns a User's Location Sharing on or off. It is off at first. |
| Friend level | 시간표만, 지금 있는 건물, 정확한 위치 | How much of a User one Friend sees. Each side chooses, and both see the lower of the two. |
| Private Zone | 비공개 구역 | An area a User draws in which their position is not kept. At most five. |
| Favorite Event | ☆ 즐겨찾기 | A Global Event a User starred. It stays on the User's map until it ends. |
| Watched interest | 관심사 | Words a User asked SNU Now to watch. A new event or recruiting party that matches is marked on the map and sent as a Notification. The 관심사 of the profile are apart from them: their matches stand on the map too, without "!" and without a Notification. |
| Notification | 알림 | Something a User is told at a time: an answer to an invitation, the time to leave, a changed step, an arrival, a group study room's news, or a new match. Kept 30 days; on Android all but the answers to an invitation are also sent as push notifications. |
| Plan |  | A place, a time and each person's way there, computed by SNU Now for a meal, a meeting, an event or a party, and drawn on the map. |
| Quest taken alone | 퀘스트 | A Quest for one User, made from a Plan taken with "여기로" or from a booked seat. It is not a party. |

The roles in the stories are SNU student (a User), SNU student new to the campus (in Epic 10; who counts as new is in US-TUTOR-01), Leader, member of a party or of its active party, and Administrator.

### 5.2 User stories

Each story has the form "As a (role), I want (capability), so that (benefit)". Its acceptance criteria are numbered scenarios in Given, When, Then form, marked **Positive** (the expected path) or **Negative** (a refusal or an edge).

| Epic | Stories | Screens and flows |
|---|---|---|
| 1. Sign-in and profile | US-AUTH-01 to 07 | UI-01, UI-09 · Flow 1 |
| 2. Map and Location Sharing | US-LOC-01 to 07 | UI-02, UI-03, UI-09 · no flow |
| 3. Global Events | US-EVENT-01, 03 to 05 | UI-02, UI-03, UI-05 · Flow 2 |
| 4. Parties ("파티") | US-QUEST-01 to 09 | UI-03, UI-05, UI-06, UI-07, UI-08, UI-09 · Flows 2, 3 |
| 5. Active party ("활성 파티") | US-PARTY-01, 02 | UI-02, UI-03, UI-06, UI-08 · Flow 2 |
| 6. Friends | US-FRIEND-01 to 03 | UI-02, UI-03, UI-09 · Flow 3 |
| 7. Timetable, routes and campus services | US-CLASS-01 to 04, US-DINING-01, US-SHUTTLE-01, US-STUDY-01 | UI-02, UI-03, UI-04, UI-10 · Flows 4, 5 |
| 8. Administration | US-ADMIN-01 to 04 | UI-11 · no flow |
| 9. AI Assistant | US-AI-01 to 04, 06 to 12 | UI-02, UI-07, UI-12 · Flow 6 |
| 10. 새내기 튜토리얼 | US-TUTOR-01 to 05 | UI-02, UI-09, UI-12, UI-13 · Flow 7 |
| 11. 관정도서관 | US-LIB-01 to 06 | UI-04, UI-06, UI-09, UI-12, UI-14 · Flow 8 |

Story IDs are never reused, so a removed story leaves a gap (US-EVENT-02, US-AI-05). US-QUEST stories are about parties and US-PARTY stories about active parties; the prefixes keep their Iteration 1 names, when a party was called a Quest and an active party a Party. Work that is switched off, frozen or planned is listed in section 5.3.

How each story is tested is described in the [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), and the key stories for the acceptance test of Iteration 4 are chosen in its [section 4](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation#4-acceptance-testing).

#### Epic 1. Sign-in and profile

##### US-AUTH-01 · Sign in with an SNU account

As an **SNU student**, I want to sign in with my SNU Google account, so that I need no extra password and only SNU students are in the app.

1. **First sign-in** (Positive)
   - **Given** a student opens the app for the first time
   - **When** they tap "서울대 계정으로 로그인", choose their SNU account and tap "동의하고 시작"
   - **Then** 프로필 만들기 opens with the name and the department from the SNU account. Both are locked, under "이름과 학과는 SNU 계정에서 가져와요". After "저장하고 시작하기" the map opens. Later starts open the map directly.
2. **An account outside SNU** (Negative)
   - **Given** a Google account outside the `snu.ac.kr` domain
   - **When** its owner tries to sign in
   - **Then** sign-in is refused with "로그인하지 못했어요" and "@snu.ac.kr 계정만 가능해요".

##### US-AUTH-02 · One phone at a time

As an **SNU student**, I want my account signed in on one phone at a time, so that nobody shares my location from a phone I no longer hold.

1. **A second phone** (Negative)
   - **Given** A is signed in on phone 1 with Location Sharing on
   - **When** A signs in on phone 2
   - **Then** phone 1 is signed out at once with "다른 기기에서 로그인했어요" and sends no more positions.
2. **Signing out** (Positive)
   - **Given** Friend B sees A's Avatar
   - **When** A taps "로그아웃" in 내 정보 and confirms
   - **Then** A's Avatar disappears from B's map, A's position is removed, and the phone's 관정도서관 login ends.

##### US-AUTH-03 · Edit my profile

As an **SNU student**, I want to change my admission year and interests after Onboarding, so that my profile stays right. My name and department come from my SNU account and cannot be changed.

1. **Editing the profile** (Positive)
   - **Given** A's 내 정보 shows "컴퓨터공학부 · 22학번"
   - **When A taps "프로필 편집", chooses "23학번" and taps "저장"**
   - **Then** 내 정보 shows "컴퓨터공학부 · 23학번". The name and the department are shown and cannot be edited.
2. **A save that fails** (Negative)
   - **Given** A's phone is offline
   - **When** A taps "저장"
   - **Then** "저장하지 못했어요. 다시 시도해 주세요" is shown and the form keeps what A entered.

##### US-AUTH-04 · My 학번, 학적상 이름 and 소속

As an **SNU student**, I want to keep my 학번, 학적상 이름 and 소속 privately in my profile, so that a group study room can be booked with me and the app offers what fits me.

1. **Saving the details** (Positive)
   - **Given** A has 프로필 편집 open
   - **When** A enters "202612345" as the 학번, chooses "교환학생" as the 소속 and taps "저장"
   - **Then** the 학번 shows as "2026-12345" next time.
2. **A 학번 of the wrong length** (Negative)
   - **Given** A has 프로필 편집 open
   - **When** A enters "2026-1234" as the 학번 and taps "저장"
   - **Then** it is not saved, and "학번은 2026-12345처럼 숫자 9자리로 적어 주세요" is shown.
3. **Nobody else sees them** (Negative)
   - **Given** A saved a 학번 and a 학적상 이름, and B is A's Friend and party member
   - **When** B opens 친구 관리 or the party
   - **Then** neither is shown. They go only to a booker's phone, after A agrees (US-LIB-05).

##### US-AUTH-05 · The app keeps itself up to date

As an **SNU student**, I want the app to update itself and to tell me when I must install a new version, so that I always run the current app.

1. **An update or a new build** (Positive)
   - **Given** an update of the app's screens and logic was published for the installed build, or a newer build exists and the installed one may still be used
   - **When** the User opens the app
   - **Then** the app starts at once. A published update runs at the next start; while a newer build exists, "업데이트가 필요합니다" opens at every start: Android offers "업데이트 하기" and "계속 사용하기", an iPhone only "계속 사용하기".
2. **A build that may no longer be used** (Negative)
   - **Given** the installed build is older than the oldest one allowed
   - **When** the User opens the app
   - **Then** the dialog cannot be closed: Android shows only "업데이트 하기", an iPhone no button.

##### US-AUTH-06 · A first run that asks for three things

As an SNU student new to the app, I want to be asked for my timetable, my interests and one Friend, so that the map is useful from the first day.

- **The three cards (Positive)**
   - **Given** a User who has just finished Onboarding
   - **When** the map opens
   - **Then** three cards, "시작하기 · n/3", ask for a Timetable, interests and one Friend, each with "나중에". The interests card says "관심을 맡기면 맞는 행사를 알려 드려요".
- **What the User already has (Negative)**
   - **Given** a User in the first run who already has a Friend, or who adds a Class on 시간표 before its card is answered
   - **When** the map opens
   - **Then** no card asks for what the User already has: only the cards for what is still missing are shown.

##### US-AUTH-07 · A tour of the four tabs

As an SNU student new to the app, I want to be shown what each tab is for, so that I know where things are.

- **The tour (Positive)**
   - **Given** the first run is over
   - **When** the tour starts
   - **Then** it names 지도, 파티, 행사 and 내 정보 in turn, with "건너뛰기" and "다시 보지 않기". "탭 안내 다시 보기" in 내 정보 shows it again.
- **While a card still waits (Negative)**
   - **Given** a card of the first run still waits to be shown
   - **When** the map opens
   - **Then** the tour does not start until no card waits. While the tour shows, a press anywhere but its buttons does nothing, and Android's back button skips it.

#### Epic 2. Map and Location Sharing

##### US-LOC-01 · Sharing is off until I turn it on

As an **SNU student**, I want "위치 공유" (내 정보) off until I turn it on, so that my location is never shared without my decision.

1. **A new User shares nothing** (Negative)
   - **Given** a new User who has not touched the switch
   - **When** they walk across campus with the app open
   - **Then** no position is sent. The map itself works.
2. **Switching off** (Positive)
   - **Given** A shares with Friend B
   - **When** A turns the switch off
   - **Then, the first time A does this, A is asked "위치 끄기", "건물까지만" or "취소". After "위치 끄기", A's Avatar disappears from B's map at once and A no longer sees anyone's position. Timetables stay visible between Friends.**

##### US-LOC-02 · Hidden off campus, a level for each Friend

As an **SNU student**, I want to be hidden off campus, to choose for each Friend how much they see (시간표만, 지금 있는 건물 or 정확한 위치), and to have a switch for my active party, so that I can show one person less than another.

1. **Leaving the campus** (Negative)
   - **Given** A shares with Friend B
   - **When** A walks out of the Campus Boundary
   - **Then** A's Avatar disappears from B's map, the server keeps no position of A, and A's 위치 공유 says "캠퍼스 밖이라 위치가 공유되지 않아요". B is not told why.
2. **A lower level for one Friend (Positive)**
   - **Given** A and B are Friends and in the same active party
   - **When A sets B to "시간표만" on the 위치 공유 screen**
   - **Then** they still see each other through the active party.

##### US-LOC-03 · Avatars that move, and say when they are old

As an **SNU student**, I want my Friends' and active party members' Avatars to move in near real time and be marked when old, so that I know when a position may be wrong.

1. **A Friend walks** (Positive)
   - **Given** A and B share their locations
   - **When** B walks across campus
   - **Then** B's Avatar glides to each new position on A's map within seconds, with a green dot, when A sees B's exact position. At the building level B's Avatar stands at the building B is in.
2. **A phone stops reporting** (Negative)
   - **Given** B's phone has stopped reporting
   - **When** 2 minutes pass
   - **Then** B's Avatar is dimmed and marked "N분 전". After 10 minutes it is removed.

##### US-LOC-04 · Sharing while the phone is locked

As an **SNU student** on Android, I want my position to keep updating while my phone is locked, under a permanent notification, so that my companions can find me.

1. **Locked phone** (Positive)
   - **Given** sharing and "백그라운드에서도 공유" are on, with location allowed "항상 허용"
   - **When** the User locks the phone and walks
   - **Then** "친구에게 내 위치를 공유하고 있어요" stays in the notifications and a position is sent every 30 seconds.
2. **Permission only while in use** (Negative)
   - **Given** location is allowed only while the app is in use
   - **When** the User turns "백그라운드에서도 공유" on
   - **Then** a dialog explains that "항상 허용" is needed. Without it nothing is sent in the background, and "위치 권한을 '항상 허용'해야 백그라운드에서 공유할 수 있어요" is shown.

##### US-LOC-05 · Everything at one place behind one pin

As an **SNU student**, I want things at the same place to share one pin that lists them, so that pins do not hide each other.

1. **A party and a restaurant at one building** (Positive)
   - **Given** A and B hold a 비공개 파티 at 학생회관 (63동), and the "식당" layer shows 학생회관식당
   - **When** A taps the pin at 63동
   - **Then** one card titled "63동" says "파티 1개 · 식당 1개" and lists each thing; a row opens its own card. If a layer is turned off and one thing is left, its own pin returns.
2. **People are never merged** (Negative)
   - **Given** Friend B stands where a published event has its pin
   - **When** A looks at the map
   - **Then** B's Avatar stays on its own. Only things that stand still are grouped, and only at exactly the same point.

##### US-LOC-06 · Private Zones

As an SNU student, I want to draw areas where I am never shown, so that some places stay private.

- **Inside a zone (Positive)**
   - **Given** A drew a Private Zone on 비공개 구역, opened from the 위치 공유 screen
   - **When** A walks into it
   - **Then** A's position is not kept, and A's Friends see only A's Timetable.
- **A sixth zone (Negative)**
   - **Given** A has five Private Zones
   - **When** A tries to draw another
   - **Then** it is refused.

##### US-LOC-07 · What each Friend sees of me

As an SNU student, I want to see what each Friend sees of me, so that I can check my sharing.

- **My own dot (Positive)**
   - **Given** A shares with Friends at different levels
   - **When** A presses their own dot on the map
   - **Then** "지금 친구에게 보이는 나" shows what each Friend sees, with "바꾸기". A Friend's card also says "어디까지 보이나".
- **No Friend yet (Negative)**
   - **Given** A has no Friend
   - **When** A presses their own dot on the map
   - **Then** the card says "아직 친구가 없어요".

#### Epic 3. Global Events

##### US-EVENT-01 · Events in a list and on the map

As an **SNU student**, I want published Global Events in a filtered list, and the ones I care about on the map, with the last day of an event that runs for days, so that I see what happens on campus, where and until when.

1. **A published event** (Positive)
   - **Given** an event on campus is published and two parties recruit for it
   - **When the User opens the 행사 tab and presses its row**
   - **Then** the 행사 tab lists it as a row with its date, time, place and "모집 중인 파티 2". The row opens a sheet with "원문 보기", when its post is known, and "모집 중인 파티 2 · 찾기/모집". The event is on the map only when the User starred it or it matches one of the User's interests, from the profile or watched (US-EVENT-04, 05). A User with no interest at all sees up to three of today's events, faded.
2. **Not published, or over** (Negative)
   - **Given** an event that is a Draft, cancelled, discarded or ended
   - **When** the User opens the 행사 tab or the map
   - **Then** it is not listed and has no pin.
3. **An exhibition open until 11월 30일** (Positive)
   - **Given** a published event from 11월 5일 to 11월 30일
   - **When** the User sees it anywhere in the app
   - **Then** its time reads "11월 30일까지", and while it runs it is listed under 오늘 and 이번 주 until its end.

##### US-EVENT-03 · Events published on their own

As an **SNU student**, I want a collected event with a clear time and place to appear without an Administrator, so that I see it soon after it is posted.

1. **Time and place read** (Positive)
   - **Given** a new notice on the university's events list says "- 일시: 2026. 11. 13.(금) 17:00" and "- 장소: 서울대학교 301동 118호"
   - **When** the next collection runs
   - **Then** the event is published at 301동 with no person involved. Its Publication Route on the admin site is "Rule".
2. **Not sure of the time or the place** (Negative)
   - **Given** a notice whose only date is its header's, or whose place is online, off campus, or names no known Place or several
   - **When** the collection has run
   - **Then it stays a Draft until an Administrator publishes it.**

##### US-EVENT-04 · Favorite Events

As an SNU student, I want to star an event, so that it stays on my map.

- **Starring (Positive)**
   - **Given** a published event
   - **When** the User presses ☆ on its row, its sheet or its card
   - **Then** the star fills at once, and the event stays on the map with a star until it ends.
- **A star that is not saved (Negative)**
   - **Given** the phone is offline
   - **When** the User presses ☆
   - **Then** the star goes back and a message says so.

##### US-EVENT-05 · Watched interests and New Events

As an SNU student, I want to say what I care about and be told when something new fits, so that I do not check the list every day.

- **A new match (Positive)**
   - **Given** the User added an interest in 내 정보 › 관심사, or asked SNU Now AI "채용 행사 뜨면 알려 줘"
   - **When** a matching event is published or a matching party starts recruiting
   - **Then** it is marked on the map, with "!" until the User opens it, and the User gets a Notification.
- **Too many (Negative)**
   - **Given** the User watches 20 interests
   - **When** they add another
   - **Then** it is refused.

#### Epic 4. Parties ("파티")

##### US-QUEST-01 · Go to an event with others

As an **SNU student**, I want to join a party going to an event, or open my own, so that I do not go alone.

1. **Joining a party that is going** (Positive)
   - **Given** two parties are recruiting for an event
   - **When** the User taps "파티 찾기/모집"
   - **Then** a sheet, "모집 중인 파티 2", lists both with places taken ("3/6명") and title. A row opens the party's post. "참여하기" on an open party makes the User a member at once; "참여 신청" on an approval party waits for the Leader.
2. **Already going** (Negative)
   - **Given** the User is already in a party with others for that event
   - **When** they tap "파티 모집"
   - **Then** no second party is created. They are taken to their party's room with "이 행사에 함께 가는 파티가 이미 있어요".

##### US-QUEST-02 · Create a party and recruit on a Board

As an **SNU student**, I want to create a party with a Join Policy, open on a Board (공개 파티) or among invited Friends (비공개 파티), so that I find people to do something with.

1. **Posting a party** (Positive)
   - **Given** a User fills in 파티 만들기 as 공개 on the Board 식사
   - **When** they tap "파티 올리기"
   - **Then** "파티를 올렸어요" is shown, and the party is listed first on that Board and under 내 파티. Made as 비공개, it is on no Board and only the invited Friends receive an invitation ("비공개 파티를 만들었어요 · n명에게 초대 요청").
2. **The last place** (Negative)
   - **Given** a party with one free place
   - **When** two Users tap "참여하기" at the same moment
   - **Then** one enters and the other is refused with "자리가 다 찼어요". A party never exceeds its capacity.

##### US-QUEST-03 · Run a party

As a **Leader**, I want to manage members, plan and edit the party, hand the role over and end it, so that I decide who joins and the party ends when it is no longer needed.

1. **Accepting and removing a member** (Positive)
   - **Given** B asked to join A's approval party
   - **When** Leader A taps "수락" in the party's room, and later "내보내기" on B's row
   - **Then** "B님을 멤버로 추가했어요" is shown and every member's room shows B without refreshing. Removed, B is told "{title} 파티에서 빠졌어요" on whatever screen B is on. B can come back only by a request that the Leader accepts, even to an open party.
2. **Ending the party** (Positive)
   - **Given** B has the room of A's party open
   - **When** Leader A confirms "파티 없애기"
   - **Then** the party and its post disappear, and B's room closes with "파티에서 빠졌어요". The Leader has no "나가기": to leave without ending the party, A first hands the role over with "파티장 넘기기".
3. **The plan and the event** (Negative)
   - **Given** A leads an approval party going to an event
   - **When** A edits the steps, or the party with "수정"
   - **Then** the event's step and the event cannot be changed, the last step cannot be deleted, and 인원 cannot go below the members. A change the server still refuses says "행사 일정은 바꿀 수 없어요" or "지금 멤버 수보다 적게 정할 수 없어요".

##### US-QUEST-04 · A private party with a Friend

As an **SNU student**, I want to plan something with a Friend from their card on the map, so that we agree where and when to meet.

1. **Accepted** (Positive)
   - **Given** A taps "파티 만들기" on B's card, and the form opens as 비공개 with B invited
   - **When** A fills in a title, time and place and taps "파티 만들기", and B taps "수락" under 파티 › 초대
   - **Then** "파티에 참여했어요" is shown to B, and A and B are the members of one private party led by A. No active party is started yet.
2. **Cancelled** (Negative)
   - **Given** A invited B to a private party
   - **When** A taps "초대 취소" before B answers, and B then taps "수락"
   - **Then** B is told "이미 끝난 초대예요".

##### US-QUEST-05 · 알림: what I was told and what waits for me

As an **SNU student**, I want one list of what I was told and of what waits for my answer, and a push notification for what cannot wait, so that I do not miss anyone waiting for me.

1. **Something waits** (Positive)
   - **Given** B sent A a Friend Request, and C asked to join A's party "저녁 같이 먹어요"
   - **When** A taps the bell in 내 정보, which shows 2
   - **Then** 알림 lists "B님의 친구 요청" and "참여 신청 1명". The kept Notifications come first, newest first, each with its time: an answer to an invitation, the time to leave, a changed step, a member who arrived, a new event that matches a watched interest, and group study room news. Then what waits, in order: activations, Friend Requests, party invitations, join requests.
2. **Nothing waits** (Negative)
   - **Given** everything has been answered and no activation runs
   - **When** A opens 알림
   - **Then** it says "새 알림이 없어요" and no number is shown. Notifications are kept on the server for 30 days. On Android all of them but the answers to an invitation are also sent as push notifications, and tapping one opens its card.

##### US-QUEST-06 · Choose a party that suits me

As an **SNU student**, I want to search parties, hide ones I do not want and see why one is suggested, so that I find a party that fits my timetable and my Friends.

Tags, the tag order of 찾기 and the reason "관심사" are sample data and not part of this story (section 5.3).

1. **Searching** (Positive)
   - **Given** other Users' parties are recruiting
   - **When** the User types "탁구" in "파티 검색" under 파티 › 찾기
   - **Then** the posts whose title, text, place or tags hold the word are listed; the User's own parties are not.
2. **Why it is suggested** (Positive)
   - **Given** the User's class ends at 15:00 today, and Friend 최유나 posted a party at 18:00
   - **When** the User opens its post
   - **Then** "추천 이유" shows "오늘 수업이 15:00에 끝나서 18:00에 비어 있어요." and "친구 최유나님이 모집했어요."
3. **Hiding a post** (Negative)
   - **Given** a post the User does not want
   - **When** they tap "관심 없음"
   - **Then** it leaves 찾기 ("숨긴 파티 1개 · 다음 추천에 반영할게요"). The hiding is kept on this phone only; the post stays on its Board.

##### US-QUEST-07 · My sent requests

As an SNU student, I want to see the join requests I sent and take one back, so that I am not left waiting for a party I no longer want.

- **Taking a request back (Positive)**
   - **Given** A asked to join an approval party
   - **When** A opens 파티 › 초대
   - **Then** "보낸 신청" lists it with "신청 취소", which asks first.
- **Answered meanwhile (Negative)**
   - **Given** the Leader accepted or declined the request meanwhile
   - **When** A presses "신청 취소"
   - **Then** A is told "이미 파티에 들어갔어요" or "파티장이 신청을 받지 않았어요".

##### US-QUEST-08 · Told what changed in my party

As a member of a party, I want to be told when a step changes or a member arrives, so that I need no chat to follow the party.

- **A change, an arrival (Positive)**
   - **Given** a party of A and B with a step at a Place
   - **When** the Leader changes the step, or B comes within 50 m of the place
   - **Then** A gets a Notification for each. A member cannot yet say they are late from the app: the server takes the report, but no screen sends it (section 5.3).
- **Not sharing with the party (Negative)**
   - **Given** the party is not activated, or B is not in its active party, or B turned "내 위치 공유" off there
   - **When** B comes within 50 m of the step's place
   - **Then** nobody gets a Notification of the arrival. An arrival is told once for a step, from 30 minutes before the step's time until it ends, and only to the members who see B's exact position. A change to a step that has ended is told to nobody.

##### US-QUEST-09 · Time to leave

As a member of a party, I want to be told when to leave, so that I arrive on time.

- **Leaving on time (Positive)**
   - **Given** A holds a party with a step at a Place
   - **When** the time to leave comes, by A's walk or shuttle time from where A is
   - **Then** A gets "지금 나서요" with the travel time, and its "파티 켜기" activates the party.
- **A party not made from a plan (Negative)**
   - **Given** A made a party in 파티 만들기, or joined one from a Board
   - **When** the party's time comes near
   - **Then** A gets no "지금 나서요". It is kept only for the Leader of a party made from a plan, for a Friend who accepted an invitation, for a Quest taken alone and for a booked 관정도서관 seat. A Friend who accepted and has no walk to the place gets none either.

#### Epic 5. Active party ("활성 파티")

##### US-PARTY-01 · Activate the party

As a **member of a party**, I want to activate it when we are about to meet, or accept or decline another member's activation, so that the members who accept see each other on the map.

1. **Activating and joining** (Positive)
   - **Given** a party of A, B and C with no active party running, and "위치 공유" on for A and B
   - **When** A taps "파티 활성화" and confirms with "활성화", and B taps "참여" on "{name}님이 파티를 활성화했어요"
   - **Then** A and B see each other's Avatars whether or not they are Friends, and A's map shows "활성 파티" with "1명 공유 중". C shares nothing; after "거절", C can still tap "참여" later.
2. **Already in another active party** (Negative)
   - **Given** B is in the active party of another party
   - **When** B taps "참여"
   - **Then** B enters only with "나가고 참여", which takes B out of the other one; if B leads the other one, it is turned off for everyone. A User is never in two active parties.

##### US-PARTY-02 · Pause, leave or end the active party

As a **member of an active party**, I want to pause my sharing, leave, or end it as the one who activated it, so that I can stop sharing at once.

1. **Pausing and leaving** (Positive)
   - **Given** A and B are in the same active party and not Friends
   - **When** A turns "내 위치 공유" off, or confirms "활성화에서 나가기"
   - **Then** A's Avatar disappears from B's map at once, and A stays a member. Sharing through an active party is mutual, so A no longer sees B either.
2. **Ending** (Positive)
   - **Given** a running active party
   - **When** the member leading it, who activated it or, after they left, joined it earliest, confirms "활성화 끄기"
   - **Then** sharing stops for every member. The party and its post remain.
3. **Not the one who activated it** (Negative)
   - **Given** A activated the party and B joined it
   - **When** B opens the room
   - **Then** B has no "활성화 끄기", and a request from B to end it is refused with "활성화를 켠 사람만 끌 수 있어요".

#### Epic 6. Friends

##### US-FRIEND-01 · Add a Friend by ID or by link

As an **SNU student**, I want to add a Friend by Friend ID or by a one-time Invite Link, so that we both agree to it.

1. **By Friend ID** (Positive)
   - **Given** A types B's 8-character Friend ID in 친구 추가 and taps "찾기", then "추가"
   - **When** B taps "수락" under 친구 요청
   - **Then** A and B are Friends ("{name}님과 친구가 됐어요").
2. **By Invite Link** (Positive)
   - **Given** A taps "초대 링크 보내기" and sends the link through a messenger
   - **When** B opens it and taps "수락"
   - **Then** they are Friends.
3. **A link that no longer works** (Negative)
   - **Given** an Invite Link that was already used, or is older than 24 hours
   - **When** someone opens it
   - **Then** it is refused with its reason, such as "이미 사용된 초대 링크예요" or "기간이 지난 초대 링크예요".

##### US-FRIEND-02 · See and manage Friends

As an **SNU student**, I want my Friends in a list with where each one is and the walk there, and a way to end a friendship, so that I know whom I share with. Each Friend's level is set on the 위치 공유 screen (US-LOC-02).

1. **The Friend list** (Positive)
   - **Given** A opens the Friend panel from "친구" on the map
   - **When** the list loads
   - **Then** it lists A's Friends with a search. A Friend's line shows the nearest Place, how old the position is and "도보 N분" or "근처"; a Friend who cannot be seen is marked "위치 꺼짐". "공유 설정" opens the 위치 공유 screen.
2. **Ending a friendship** (Positive)
   - **Given** A and B are Friends
   - **When** A taps "친구 끊기" on B in 친구 관리 and confirms with "끊기"
   - **Then** the friendship ends for both at once and they no longer see each other through the friendship; an active party they are both in still shows them. Parties they share stay, and waiting party invitations between them stay and can still be accepted.

##### US-FRIEND-03 · Add a fellow member as a Friend

As a member of a party, I want to send a Friend Request to another member from the room, so that I need not ask for their Friend ID.

- **From the room (Positive)**
   - **Given** A and B are members of the same party and not Friends
   - **When** A presses "친구 추가" on B's row in the room
   - **Then** the row shows "요청됨", and B sees "수락" on A's row.
- **Not in the same party (Negative)**
   - **Given** two Users who share no party
   - **When** one tries to add the other this way
   - **Then** the server refuses; they connect by Friend ID or Invite Link.

#### Epic 7. Timetable, routes and campus services

##### US-CLASS-01 · My classes, and the way there

As an **SNU student**, I want my classes in my list and the walking route to them, so that I know where to go.

1. **Adding a class** (Positive)
   - **Given** a User adds a class with weekdays, a start and end time, a building from the Place list and a room
   - **When** they save
   - **Then** on those weekdays it appears in the 퀘스트 list on the map as "강의", "다음 강의 · N분 후" (or "N시간 후") for the next one, or "강의 · 수업 중" while it runs.
2. **Overlap** (Negative)
   - **Given** the User has a class on Monday at 14:00
   - **When** they fill in another class that overlaps it and save
   - **Then** the form warns "{course} ({times})와 시간이 겹쳐요" before saving. It can still be saved ("저장했어요 · 겹치는 수업이 있어요"), and the timetable marks it "겹침".
3. **The way** (Positive)
   - **Given** a User on campus (for a tap, anywhere)
   - **When** they open the map with a Quest with a place next today, such as a class, or tap "길찾기" on a 비공개 파티's card, another Quest of theirs with a place, or a 공부공간 building
   - **Then** the walking route is drawn, with "{title}까지 길 안내" after a tap. A tap with no route says "길을 찾지 못했어요", or off campus "캠퍼스 밖에 있어요". On opening the map no message is shown, and a failed route is not drawn.

##### US-CLASS-02 · A timetable from a screenshot

As an **SNU student**, I want to import my timetable from a screenshot, so that I do not type every class.

1. **A screenshot read** (Positive)
   - **Given** a screenshot of an SNUTT or 에브리타임 timetable in the phone's album, light or dark
   - **When** the User taps "이미지로 불러오기" in 내 정보 and picks it
   - **Then** the User is asked once, "시간표 사진을 AI로 읽어요", with "보내기" or "휴대폰에서 읽기". After "보내기" the picture is read by the server's AI, which keeps no copy. After "휴대폰에서 읽기", or when the server gives nothing, the phone reads it and the picture stays on the phone. Either way the classes, with their buildings linked to Places, become a new current timetable version.
2. **What could not be read** (Negative)
   - **Given** a screenshot with more than 15 classes, or with blocks the phone cannot read
   - **When** it is imported
   - **Then** at most 15 classes are kept and the message says so ("18개 중 15개만 넣었어요", "N개는 넣지 못했어요"). A picture with no timetable: "시간표를 찾지 못했어요".

##### US-CLASS-03 · Timetable versions

As an **SNU student**, I want to keep several timetables and switch between them, so that I can try a plan without losing the one I use.

1. **A second version** (Positive)
   - **Given** a User with one timetable
   - **When** they choose "지금 시간표 복제" or "빈 시간표 추가" in the 시간표 card's version menu and switch between them
   - **Then** the week grid and the classes on the map follow the version chosen. The current version can be renamed or deleted, except the last one.
2. **The limits** (Negative)
   - **Given** a User with 10 versions
   - **When** they add or import another
   - **Then** it is refused with "시간표는 10개까지 저장할 수 있어요". A switch cut off halfway shows "시간표를 다 옮기지 못했어요" with "다시 시도".
3. **Another phone** (Negative)
   - **Given** a User who keeps several timetable versions on phone 1
   - **When** they change the current timetable on phone 2
   - **Then** phone 1 shows the change under its current version. If phone 1 has itself changed or switched its timetable before, its next switch, add, duplicate or import first keeps the change as a version of its own, "다른 기기에서 바꾼 시간표"; with 10 versions already, that action is refused with "시간표는 10개까지 저장할 수 있어요". Phone 1's other versions never leave it.

##### US-DINING-01 · Today's menus

As an **SNU student**, I want today's restaurants pinned on the map with their menus and prices, so that I can choose where to eat.

1. **A restaurant's menu** (Positive)
   - **Given** today's menus have been collected
   - **When** the User turns the "식당" layer on in 편의기능 and taps a pin's "메뉴 보기"
   - **Then** the 메뉴 panel opens at that restaurant and the meal served next, with prices and the time the menus were collected.
2. **No menu** (Negative)
   - **Given** no menu was posted for the chosen day
   - **When** the User opens that day
   - **Then** the panel says "이날 올라온 메뉴가 없어요". If the menus cannot be loaded, the panel says "불러오지 못했어요" with "다시 시도"; if the 식당 layer cannot be loaded, "식당 정보를 불러오지 못했어요" is shown.

##### US-SHUTTLE-01 · The shuttle on the map

As an **SNU student**, I want the shuttle's stops, route and vehicles on the map, and to be told when it is not running, so that I know where to wait.

1. **In service** (Positive)
   - **Given** a weekday between 08:00 and 21:00
   - **When** the User turns "셔틀버스" on
   - **Then** the stops, the route line and the vehicles appear, and a vehicle glides on as its position arrives every 15 seconds.
2. **Out of service** (Negative)
   - **Given** a weekend, or a time outside 08:00 to 21:00
   - **When** the User turns "셔틀버스" on
   - **Then** "지금은 셔틀버스가 운행하지 않아요" is shown with the service hours.
3. **No data** (Negative)
   - **Given** the shuttle layer is on
   - **When** a vehicle is silent for 60 seconds, or the route cannot be loaded
   - **Then** the vehicle disappears, or "셔틀버스 정보를 불러오지 못했어요" is shown.

##### US-STUDY-01 · Where to study

As an **SNU student**, I want the study spaces on the map with their hours and who may use them, so that I do not walk to a room I cannot enter.

1. **A building's study spaces** (Positive)
   - **Given** a User on the map
   - **When** they turn "공부공간" on in 편의기능 and tap a building's pin
   - **Then** its card shows "공부공간 · {동}" and each Study Space with its hours ("운영 시간 확인 필요" when unknown), with "길찾기", or "좌석 현황" for 관정관. The layer pins 15 buildings.
2. **A room for another college** (Negative)
   - **Given** a User whose 내 정보 says 국어국문학과
   - **When** they open 경영학도서관's card and tap 열람실
   - **Then** 열람실 and 그룹스터디룸·세미나실 are grey and the tap says "경영대학 학생만 사용할 수 있어요"; 자유열람석 stays. A building with no space the User may use, such as 제1공학관, has a grey pin.

##### US-CLASS-04 · A pressed building's card

As an SNU student, I want to press any building and see how far it is and how long I could stay, so that I can decide where to go between classes.

- **A building pressed (Positive)**
   - **Given** A is on campus and has a class later today
   - **When** A presses a building on the map
   - **Then** its card shows the walk there, how many minutes A can stay before the next item, and what is there now, with "가는 길". The shuttle is used when it is 3 or more minutes faster.
- **No time to stay, or no start (Negative)**
   - **Given** A's next class leaves no time to stay at the building, or where A sets out from is not known
   - **When** A presses the building
   - **Then** the card says, for example, "13:00 수업 전까지 머물 시간이 없어요"; without a start it shows no walk.

#### Epic 8. Administration

##### US-ADMIN-01 · Check, publish and maintain events

As an **Administrator**, I want to complete and publish or discard each Draft not published on its own, enter events by hand, and change or cancel published events, so that every event students see is placed on the campus and current.

1. **Publishing** (Positive)
   - **Given** a Draft with a title, a start time and a position inside the campus
   - **When** a signed-in Administrator publishes it after confirming
   - **Then** it becomes a Global Event that Users see without restarting the app. Its Publication Route is "Administrator".
2. **An incomplete Draft** (Negative)
   - **Given** a Draft without a start time or a position
   - **When** the Administrator opens it to publish it
   - **Then** "Publish" stays disabled and the form names what is missing, such as "To publish, add a start and a position." The server refuses such a Draft too.
3. **Changing a published event** (Positive)
   - **Given** Users are in parties for a published event
   - **When** the Administrator changes its time, or cancels it after confirming
   - **Then** the Users' lists and parties show the new time at once. A cancelled event leaves the 행사 tab and the map, and its step in the parties' 일정 is dimmed. A changed event's Publication Route becomes "Administrator".

##### US-ADMIN-02 · See how each event was published

As an **Administrator**, I want to see how each published event was published and which posts it came from, so that I know which events nobody has looked at and can undo an attachment made by mistake.

1. **Filtering by Publication Route** (Positive)
   - **Given** events an Administrator published or changed, and events the rules published (US-EVENT-03)
   - **When** the Administrator chooses "Rule" above the Published table
   - **Then** only the events the rules published are listed, and "← Events" returns to the filtered list.
2. **A notice that links another** (Positive)
   - **Given** a published event, and a new notice whose body links that event's notice and states another time
   - **When** the new notice is collected
   - **Then** it is attached to the existing event, which keeps its time and is marked "Needs an Administrator". "Detach" under "Source Posts" makes an occurrence attached by mistake its own Draft again.
3. **A queued Draft that lacks something** (Negative)
   - **Given** a new notice that links two stored notices waits in "Same-event queue" as a Draft without a start
   - **When** the Administrator presses "Publish as its own event"
   - **Then** it is refused because the Draft has no start. It stays in the queue until it is published or discarded on its page, or attached to a candidate.

##### US-ADMIN-03 · See what collection left unsettled

As an **Administrator**, I want to see whether each source is collected and which posts were left unsettled, so that a failure shows without reading the server's logs.

1. **Everything settled** (Positive)
   - **Given** each source's last collection succeeded and no post is left unsettled
   - **When** the Administrator opens "Collection status"
   - **Then** each source reads "Working", and the page says "Every post is settled."
2. **A failing source and an unsettled post** (Negative)
   - **Given** the events list's last collection failed after an earlier success, and the publication step failed on one post
   - **When** the Administrator opens "Collection status"
   - **Then** "SNU events list" reads "Failed since the last success" in red, and the post is listed under "Unsettled posts".

##### US-ADMIN-04 · Change a global setting

As an Administrator, I want to choose the AI's key on the admin site, so that the provider can be switched without a Release.

- **Switching the key (Positive)**
   - **Given** two keys are registered
   - **When** the Administrator picks another value for llm.key on the Settings page and confirms
   - **Then** the page says when the change applies ("applies at HH:MM"), every server uses the new key within a minute, and History lists the change.
- **A value that is not allowed (Negative)**
   - **Given** a key name that no Release handed to the servers
   - **When** the Administrator looks for it
   - **Then** it is not among the values that can be chosen.

#### Epic 9. AI Assistant

##### US-AI-01 · Ask about campus services

As an **SNU student**, I want to ask in my own words about today's menus or the shuttle, so that I get an answer without knowing which screen holds it.

1. **Menus** (Positive)
   - **Given** today's menus have been collected
   - **When** the User taps the map's input bar ("무엇이든 부탁해 보세요") and asks "오늘 점심 학식 뭐야?"
   - **Then** the answer frame on the map, a pill at the top and one card at the bottom, answers from the collected menus with the time they were collected, and "지도에서 식당 보기" turns the 식당 layer on. The shuttle works the same way, with "지도에서 셔틀 보기".
2. **Nothing collected, or the limit reached** (Negative)
   - **Given** no menu for the day asked, or a User who sent 50 messages today
   - **When** the User asks
   - **Then** the Assistant says there is no menu, never inventing one; over the limit it answers "오늘은 여기까지 답할 수 있어요. 내일 다시 물어봐 주세요" A failed answer shows "답을 가져오지 못했어요" with "다시 시도", and what the User wrote stays in the input.
3. **Outside what it does** (Negative)
   - **Given** any User
   - **When** they ask "리포트 써 줘" or "민수 지금 어디야?"
   - **Then** the Assistant declines long general work, and asked where a Friend is, it says only what the User's own map shows of that Friend. It answers in the User's language, in 해요체 in Korean, and understands the campus's short names, such as 학관 and 중도.

##### US-AI-02 · Find events and recruiting parties

As an **SNU student**, I want to describe what I am looking for, such as a time, places left or a building nearby, and get matching Global Events and recruiting parties, so that I do not scroll every list and Board.

1. **Results found** (Positive)
   - **Given** published events and recruiting parties
   - **When** the User asks "이번 주 공연 있어?" or "오늘 저녁 같이 운동할 파티"
   - **Then** the answer draws them on the map as plans, the first one first, each with when the User would arrive and how long they can stay. Arrows move between them. With an approval party among them, and unless the answer already says how it is entered, the answer ends with "승인제 파티는 참여 신청 후 파티장이 수락하면 참여돼요."
2. **Nothing fits** (Negative)
   - **Given** no published event or recruiting party fits
   - **When** the User asks
   - **Then** the Assistant says so plainly. It never shows a Draft, a cancelled event, or a party the User cannot join: one that is private, full or already started (for an event, once the event has ended), one the User is in or asked to join, or one for an event the User already goes to with others.
3. **After an event card** (Positive)
   - **Given** the Assistant showed an event's card
   - **When** the User asks "그 행사 파티 있어?"
   - **Then** it shows the parties going to that event, and parties for the same activity during it.
4. **Places left, near a building** (Positive)
   - **Given** recruiting parties at 301동 and at 302동 nearby, one with a single place left
   - **When** the User asks "301동 근처에 2자리 이상 남은 파티 있어?"
   - **Then** the Assistant shows the parties within 300 m of 301동 with at least two places left.

##### US-AI-03 · A party from one sentence

As an **SNU student**, I want to describe a party in a sentence and get it filled in, so that I do not fill in the form field by field. **\[TODO owner of P01 and P02: since the agentic map, a meal, a meeting and a new recruiting party are answered as plans on the map (US-AI-08, 09). Say which sentences still give this card, or retire the story.\]**

1. **A Proposal made** (Positive)
   - **Given** the User has one Friend named 이민수
   - **When** they write "내일 점심 학생회관에서 이민수랑 밥 약속 잡아줘"
   - **Then** a "새 파티" card shows 비공개, "내일 12:00", "학생회관", 이민수 and "2명", with "수정" and "만들기". Nothing exists until "만들기"; "수정" opens 파티 만들기 filled in. At a Place booked online, such as 71동, the Proposal card shows "시설 예약하기" once the party is made; the Assistant books nothing.
2. **A party for an event, then a change** (Positive)
   - **Given** a published event 가을 음악제 and a Friend 이민수
   - **When** the User writes "가을 음악제 민수랑 비공개로 같이 가자", then "시간만 1시로"
   - **Then** the card takes the event, its start and its place; a time after the event starts is not taken, and the Assistant asks for a time before it. The change gives a new card with every other field kept.
3. **A name not clear, or a Proposal that cannot be made** (Negative)
   - **Given** two Friends whose names fit the words, or a Proposal whose start has passed
   - **When** the User names them, or presses "만들기"
   - **Then** the Assistant asks which one; only Friends can be invited. For the passed start nothing is made and the app says "시작 시간이 지났어요. 새 시간을 채팅으로 알려 주세요".

##### US-AI-04 · Join before recruiting

As an **SNU student**, I want the Assistant to look for a party I could join before it makes a new one, so that I join people already going.

1. **A party to join** (Positive)
   - **Given** an open party for 배드민턴 tomorrow at 19:20 with 3 members, and an approval one at 18:50 with 2, both within 30 minutes of the time asked
   - **When** the User writes "내일 저녁 7시에 민턴 칠 사람 구해 줘"
   - **Then** the Assistant draws both on the map as parties to join and asks whether to join one; it never joins for the User.
2. **None fits** (Positive)
   - **Given** no recruiting party for 볼링 within 30 minutes of the time
   - **When** the User writes "내일 저녁 7시에 볼링 칠 사람 나 포함 4명 모집해 줘"
   - **Then** the Assistant says none was found and plans a new party for 4 people, on the Board the activity fits, with "새로 모집". "그래도 새로 만들어 줘" after a search, or "찾지 말고 바로 열어 줘", proposes a new party without searching.
3. **Not enough to compare, or never offered** (Negative)
   - **Given** a request "파티 하나 모집해 줘", or only parties that are for another activity or that the User cannot join (as in US-AI-02)
   - **When** the User asks to recruit
   - **Then** for the first the Assistant asks for the activity and the day, and neither searches nor proposes; the others are never offered.

##### US-AI-06 · A party in my free time (공강 파티)

As an **SNU student**, I want to ask which parties and events I can reach in a gap between my classes and still be on time for the next one, so that I need not check every Board and walking time myself.

1. **Candidates in a gap** (Positive)
   - **Given** the User has 멀티코어컴퓨팅 and then 현대암호학개론 today, both with a building, and parties and events start between them
   - **When** they ask "오늘 멀티코어컴퓨팅이랑 현대암호학개론 사이에 갈 수 있는 파티 있어?"
   - **Then** the Assistant states the gap and shows, soonest first, up to 20 cards for the parties and events the User can reach in time and either attend to the end with time left to reach the next class or, if one has no end or ends late, attend for at least 30 minutes. Each card has a travel box ("가는 길 도보 N분", "다음 수업까지 N분"). Travel Times follow NFR-15.
2. **Nothing the User can use** (Negative)
   - **Given** the only parties in the gap are full, already joined or asked, or have no known place
   - **When** the User asks
   - **Then** the Assistant says nothing fits and shows no card, never saying what was left out or why. A day before today or more than a week ahead is refused the same way.
3. **A class without a place** (Negative)
   - **Given** the item before the gap has no building, such as a 과외 off campus
   - **When** the User asks "목요일 과외 끝나고 갈 수 있는 파티 있어?"
   - **Then** the Assistant first asks where they leave from (and, if they leave from off campus, where and when they enter the campus). The answer is not saved.

##### US-AI-07 · Who is free for a meal (공강에 밥)

As an **SNU student**, I want to ask which Friends are free with me at lunch or dinner, so that I know whom to ask without comparing timetables.

1. **The Friends who are free** (Positive)
   - **Given** 이민수 has no class or timed party at lunch today
   - **When** the User asks "오늘 점심에 누구 돼?"
   - **Then** the Assistant says the User's free time at lunch (11:00 to 14:30; dinner is 17:00 to 19:30) and names the Friends who share at least 15 minutes of it, 이민수 among them. A Friend with no timetable counts as free.
2. **Who is not free stays private** (Negative)
   - **Given** a Friend with classes through the whole lunchtime
   - **When** the User asks who is free, or "민수 오늘 무슨 수업 들어? 몇 동에 있어?"
   - **Then** that Friend is not named. No Friend's course name or room is shown or sent to the AI provider. A Friend's building and the time a class ends are shown only as far as that Friend's level allows.
3. **No free time, or breakfast** (Negative)
   - **Given** the User has no free time at that meal, or asks about breakfast
   - **When** the User asks who is free
   - **Then** no Friend is named and the Assistant says why; for breakfast it says lunch and dinner are covered.

##### US-AI-08 · Where to eat together, and the meal party

As an **SNU student**, I want restaurants that serve the meal, leave time to eat and are close for everyone, and a plan in one press, so that lunch with Friends takes one message.

1. **Meal plans on the map (Positive)**
   - **Given** today's lunch menus are collected, and the User and 이민수 share free time at lunch
   - **When** the User writes "오늘 점심 민수랑 밥"
   - **Then** the Assistant draws meal plans on the map, one card at a time: a restaurant that serves that meal where all can eat for at least 15 minutes, with its menu and closing time, the time, and each person's way there. The restaurant whose farthest member is closest comes first. Chips, "＋ 같이", the time band and "여기면 어때?" change the plan.
2. **One press to the plan** (Positive)
   - **Given a plan at 학생회관식당 whose meal starts at 12:40**
   - **When the User taps "이대로 초대" on the plan**
   - **Then** the 비공개 파티 and 이민수's invitation are made at once, without asking the AI again. 이민수 gets a push notification and sees the invitation on the map with his own way there. "여기로" instead makes a Quest for the User alone.
3. **No shared time, no menu or no restaurant** (Negative)
   - **Given** no shared free time at that meal, no menu that day, or no restaurant leaving 15 minutes
   - **When** the User asks
   - **Then** the Assistant says so plainly and shows no card (privacy as in US-AI-07). A missing day or meal ("이민수랑 밥 약속 잡아줘") is asked back.

##### US-AI-09 · Meet a Friend, and invite from a plan

As an SNU student, I want a plan to meet a Friend and to send the invitation from it, so that we agree on a place and a time in one step.

- **A plan to meet (Positive)**
   - **Given** A and the Friend 민수 are both free for a while today
   - **When** A presses "만나고 싶다" on 민수's card, and then "이대로 초대"
   - **Then** the plan is drawn on the map with a place, a time and each one's way. The 비공개 파티 and the invitation are made, and 민수 sees the invitation on the map with his own way, with "수락" and "거절".
- **The Friend declines (Negative)**
   - **Given** 민수 got the invitation
   - **When** 민수 presses "거절"
   - **Then** A sees the answer in 알림, without a push. The server can work out a better plan for the people left, but no screen shows it yet (section 5.3).

##### US-AI-10 · A plan taken alone

As an SNU student, I want to take a plan for myself, so that I get the way and the time to leave without making a party.

- **Taking it alone (Positive)**
   - **Given** a plan on the map
   - **When** the User presses "여기로"
   - **Then** it becomes a Quest of the User's own, with no members and no activation. A booked 관정도서관 seat becomes such a Quest too.
- **A plan that changed, or a party already held (Negative)**
   - **Given** the plan on the map no longer starts when it was shown to, or the plan is for an event the User already goes to with a party of their own
   - **When** the User presses "여기로"
   - **Then** no Quest is made. For a changed plan the app says "계획이 바뀌었어요. 다시 확인해 주세요" and plans again; for the event it says "이 행사에 함께 가는 파티가 이미 있어요".

##### US-AI-11 · Lookups on the map

As an SNU student, I want to ask for a way, a menu, a Friend or my day and see the answer on the map, so that I do not open a screen for each.

- **Four questions (Positive)**
   - **Given** a signed-in User on campus
   - **When** they ask the way to a Place, a named restaurant's menu, where a Friend is, or what classes they have today
   - **Then** the answer is drawn on the map: the way, the menu at that restaurant, the Friend at the level the User may see, or today's classes.
- **Nothing to draw (Negative)**
   - **Given** the User has no item with a Place later today, the person named is not a Friend, the day asked has no class, or no menu of the named restaurant was collected for that meal
   - **When** the User asks the way to their next item, where that person is, what classes they have, or that restaurant's menu
   - **Then** the Assistant says so and why, and draws nothing on the map.

##### US-AI-12 · A place to study nearby

As an SNU student, I want to ask for a place to study near what I am looking at, so that I find one without leaving the map.

- **Near here (Positive)**
   - **Given** the map shows part of the campus
   - **When** the User asks "이 근처 조용히 공부할 곳"
   - **Then** the study spaces within what the map shows are drawn on it.
- **Nothing in view (Negative)**
   - **Given** no study space of the kind asked lies in what the map shows, or every one there is open only to others
   - **When** the User asks "이 근처 조용히 공부할 곳"
   - **Then** the Assistant says so and draws none. It looks only inside what the map shows.

#### Epic 10. 새내기 튜토리얼

##### US-TUTOR-01 · The tutorial reaches new students

As an **SNU student**, I want the 새내기 튜토리얼 offered when I am new to the campus and switchable otherwise, so that it reaches the students it is for and stays out of everyone else's way.

1. **A freshman or an exchange student** (Positive)
   - **Given** a User whose admission year is this year or later (such as "26학번" in 2026), or whose 소속 is "교환학생", who has not stopped the tutorial and has started no quest yet
   - **When** they open the map
   - **Then** "새내기 튜토리얼 시작하기" is at the bottom left of the map. A later change of the admission year or the 소속 does not take it away.
2. **Any other User turns it on** (Positive)
   - **Given** any other User
   - **When** they press "진행하기" on the row "새내기 튜토리얼" in 내 정보
   - **Then** the start button appears on the map, and the row says "켜 두었어요 · 지도 화면 아래 버튼으로 시작해요" with "끄기".
3. **Not wanted** (Negative)
   - **Given** a User who has not turned the tutorial on, or turned it off with "끄기"
   - **When** they open the map
   - **Then** there is no start button and no tutorial row in the 퀘스트 list. After "끄기" the row in 내 정보 says "그만두었어요 · 다시 하려면 진행하기를 눌러요"; for a User who never turned it on, ✕ removes the row.

##### US-TUTOR-02 · Browse the quests and start the ones I want

As an **SNU student** new to the campus, I want to browse the quests by category and start the ones I want, so that I learn campus life in my own order.

1. **Browsing** (Positive)
   - **Given** the tutorial is on
   - **When** the User presses "새내기 튜토리얼 시작하기"
   - **Then** a list opens on the category of the first quest not completed, with the tabs "생활", "공부·학사", "이동", "건강" and "문화·여가". Each quest has its icon and "진행 중" or "다음", and the list has "튜토리얼 그만하기" and "닫기".
2. **Starting** (Positive)
   - **Given the list shows "관정도서관 예약하기"**
   - **When the User presses the quest**
   - **Then** the quest is started, shows "진행 중", and its guide opens on the map. Other quests can be started too.
3. **A completed quest (Negative)**
   - **Given the list holds a completed quest**
   - **When** the User looks at it
   - **Then it shows "완료" and cannot be started again.**

##### US-TUTOR-03 · Do a quest, see its place and complete it

As an **SNU student** new to the campus, I want to read a quest, see its place on the map and say when I have done it, so that I know where to go and that it counted.

1. **Reading and the place** (Positive)
   - **Given** the started quest "학생증(S-CARD) 발급받기"
   - **When the User opens its guide**
   - **Then** the guide shows the quest on the map as steps. Each step has a pin at its place, a few words, chips and "길찾기", and the panel has "다음 →" and "✓ 완료". A quest without a guide shows a sheet with its text, "나중에" and "✓ 완료".
2. **Completing** (Positive)
   - **Given the guide of a started quest, on its last step**
   - **When the User presses "✓ 완료"**
   - **Then** the quest is saved as completed, and the list comes back with the next quest marked "다음", or with "n / n" once every quest is completed.
3. **Closed before it is saved** (Negative)
   - **Given a guide that is open**
   - **When the User closes it before "✓ 완료"**
   - **Then nothing is saved, and the quest is still started.**

##### US-TUTOR-04 · Stop, come back, and keep my progress

As an **SNU student** new to the campus, I want to stop the tutorial and come back later, on any phone, so that I can leave it without losing my progress.

1. **Stopping and coming back** (Positive)
   - **Given** a User with two quests completed
   - **When** they press "튜토리얼 그만하기", and later "진행하기" in 내 정보
   - **Then the start button and the guide go,** and the row says "그만두었어요 · 다시 하려면 진행하기를 눌러요". After "진행하기" it says "진행 중 · 완료 2/15 · 지도 화면 아래 버튼으로 이어서 해요".
2. **Another phone** (Positive)
   - **Given** a User who started and completed quests on one phone
   - **When** they sign in on another phone
   - **Then** the same quests are started and completed there, since the progress is kept on the server.
3. **After the last quest** (Negative)
   - **Given** a User who completed every quest
   - **When** they open the map and 내 정보
   - **Then** there is no start button, and the row says "모두 완료했어요". If quests are added later, it says "모두 완료했어요 · 새 퀘스트가 있어요" with "진행하기".

##### US-TUTOR-05 · Ask SNU Now AI about a quest

As an **SNU student** new to the campus, I want to ask SNU Now AI about a quest in my own words, so that I get the tutorial's facts and never an invented one.

1. **A fact the tutorial holds** (Positive)
   - **Given** the tutorial's quests, which the Assistant can read with the User's status of each
   - **When** the User asks "학생증 어디서 받아?"
   - **Then** the Assistant answers from the quest's text and facts, such as 학생지원센터 in 67동 NH농협두레문예관 2층 on weekdays 9:00–17:50, with the place and the official link.
2. **A fact it does not hold, or a request to complete** (Negative)
   - **Given** a question nothing in the app answers, such as "방학에도 보건진료소 열어?", or "이 퀘스트 완료해줘"
   - **When** the User asks
   - **Then** the Assistant says it is not confirmed, such as "확인되지 않아요", with the link to check, never a guessed value. It never starts, completes or stops a quest; it says where the buttons are.

#### Epic 11. 관정도서관

##### US-LIB-01 · Log in to the library on my own phone

As an **SNU student**, I want to log in to 관정도서관 on the school's own page, kept on my phone only, so that SNU Now never sees my password and the next person on the phone never sees my bookings.

1. **Logging in** (Positive)
   - **Given** the card "관정도서관 로그인" in 내 정보 says "로그인하지 않음"
   - **When** the User presses "로그인" and signs in on the school's page inside the app
   - **Then** the card says "로그인됨" with "로그아웃". The library's cards in the chat then work until the library ends the login.
2. **Logging out** (Positive)
   - **Given** a User logged in to the library
   - **When** they press "로그아웃", sign out of SNU Now, or are signed out by a sign-in on another phone
   - **Then** the library login on the phone ends, and the next User on that phone can read none of the previous User's bookings.
3. **Not logged in, or the login ended** (Negative)
   - **Given** a library card in the chat while the User is not logged in, or after the library ended the login
   - **When** the card loads
   - **Then** it says "관정도서관 로그인이 필요해요" or "관정도서관 로그인이 끝났어요. 다시 로그인해 주세요." with "로그인". After five minutes the login page closes by itself with "로그인하지 못했어요".

##### US-LIB-02 · Book a seat or a room in the chat

As an **SNU student**, I want to book a 관정도서관 seat or room by asking SNU Now AI and confirm it on a card, so that I need neither the library's app nor its names, and nothing is booked at a guessed time.

1. **A seat** (Positive)
   - **Given** a User logged in to the library, before 17:00
   - **When** they write "7층 7A 열람실 2구역 5시부터 두 시간 잡아줘" and press "예약하기" on the card "관정관 7층 7A 열람실 2 구역 · 7193번", "오늘 17:00–19:00"
   - **Then** "7193번 예약되었어요!" shows the booking, with "예약한 뒤 30분 안에 좌석배정기(키오스크)에서 확인해 주세요. 확인하지 않으면 자동으로 반납돼요.". Nothing is booked before "예약하기".
2. **A room** (Positive)
   - **Given** a request for 창의미디어스페이스 on a weekday at 15:00 for an hour
   - **When** the card opens
   - **Then** it offers the free rooms under "방" when two or more are free, asks the "사용 용도" unless the request gave it, and shows the 서약서 with "서약서 동의"; "예약하기" waits for both. With no free room it says "그 시간에 빈 방이 없어요" and offers "가까운 빈 시간".
3. **Asked back or refused** (Negative)
   - **Given** words that fit several spaces or give no time, or a seat for tomorrow
   - **When** the User asks
   - **Then** the Assistant asks which space or what time, or gives the reason, such as "열람실은 당일만 예약할 수 있어요", and shows no card. A seat taken by someone else just before "예약하기" says "그 자리는 방금 다른 사람이 예약했어요", and the card offers the next free one.

##### US-LIB-03 · See the free seats and pick one

As an **SNU student**, I want to see how many seats are free in 관정관 and the library's seat map with the free seats lit, and to book a seat by tapping it, so that I know before I walk there and can pick the seat I want.

1. **The seat map** (Positive)
   - **Given** a User logged in to the library, before the last booking time of the day
   - **When** they ask "지금 7층 7A 열람실 2 구역 자리 있어?"
   - **Then** the card shows the seat map with the free seats in orange, "관정관 7층 7A 열람실 2 구역 · 지금 기준 · 빈 자리 N석" and "자리 예약하기".
2. **Tapping a seat** (Positive)
   - **Given** the seat map
   - **When** the User taps the free seat 7193
   - **Then** "관정관 7층 7A 열람실 2 구역 7193번으로 예약할까요?" appears with its booking card, for two hours unless the card says otherwise. The time bar's two handles change its start and its end in 30-minute steps. "자리 선택하기" opens the room's picture, which zooms and shows every seat number, and a seat is picked there with "\<n>번 선택".
3. **Free seats on 관정관's card** (Positive)
   - **Given** a User logged in to the library
   - **When** they open 관정관's card on the 공부공간 layer
   - **Then** it shows "남은 좌석 k / 전체 n" for the seat sectors the User may book online now, 노트북존 included, and "좌석 현황" sends "관정도서관 좌석 현황 보여줘" to SNU Now AI.
4. **Closed for today, or rooms** (Negative)
   - **Given** a time after the last booking of the day, or a room sector
   - **When** the sector's card opens
   - **Then** after the last booking it says "오늘은 예약 시간이 끝났어요" and no seat can be tapped. A room sector has no seat map: the card lists its rooms with their free times, or says "그날 빈 방이 없어요".

##### US-LIB-04 · Return, cancel and see my bookings

As an **SNU student**, I want to return a seat, cancel a booking and see my bookings from the chat, each confirmed with a press, so that I am not banned for a seat I forgot.

1. **Returning and cancelling** (Positive)
   - **Given** a User using seat 7193
   - **When** they write "반납해줘" and press "반납하기"
   - **Then** the card says "반납했어요. 이용해 주셔서 고마워요!". "예약 취소해줘" works the same with "취소하기". "그만두기" leaves the booking as it was.
2. **My bookings** (Positive)
   - **Given** bookings in the last week and the next three days
   - **When** the User writes "내 예약 보여줘"
   - **Then** each booking is listed with the library's status, and with "취소" or "반납" where the library allows one.
3. **Nothing to do** (Negative)
   - **Given** no booking to cancel, no seat in use, or no booking at all
   - **When** the User asks
   - **Then** the card says "취소할 예약이 없어요", "지금 사용 중인 좌석이 없어요" or "예약 내역이 없어요". Asked "반납했어?", the Assistant says that it cannot see the User's bookings.

##### US-LIB-05 · A group study room with Friends

As an **SNU student**, I want to book a group study room with Friends, each asked to share their 학번 for this booking only, so that nobody's 학번 is shared without their agreement.

1. **Asking and agreeing** (Positive)
   - **Given** a User with the Friends 민수, 지은 and 현우
   - **When** they write "내일 3시부터 한 시간 2층 6인실에서 민수, 지은, 현우랑 팀플", press "동의 요청 보내기", and a Friend opens their map
   - **Then** a 비공개 파티 "관정 그룹스터디룸 6인실 예약" is made with the three Friends invited, and the card says "친구들의 동의를 기다리고 있어요 (0/3)". Each Friend is asked "{their 학적상 이름, or 이름 if none is saved}님의 학번이 필요해요. 제공해도 될까요?" with the 학적상 이름 and 학번 to be sent, and joins the party on "제공하고 참여".
2. **Booking** (Positive)
   - **Given** every Friend agreed
   - **When** the booker presses "예약하기" on the card that says "모두 동의했어요"
   - **Then** the Friends' 학적상 이름 and 학번 go only to the booker's phone, which checks them with the library and books the room, and the Friends are told "{booker}님이 그룹스터디룸 6인실 {M월 D일 HH:MM} 예약을 마쳤어요".
3. **A Friend declines** (Negative)
   - **Given** that request before the booking
   - **When** a Friend presses "거절" or "철회", leaves the party, or ends the friendship
   - **Then** that Friend leaves the request, and the booker is told "{name} 못 온대요" with how many more are needed. Only when no companion is left, or the booker leaves, is every member told "파티 구성원이 제안을 거절했습니다" and the party made for the booking deleted.
4. **Too many people** (Negative)
   - **Given** a request for a group study room for 9 or more people
   - **When** the User sends it
   - **Then the Assistant gives the reason and shows no card.**

##### US-LIB-06 · A study room with Friends, at a time the Assistant finds

As an SNU student, I want to ask for a group study room with Friends without naming a time, so that I do not compare timetables first.

- **A time that suits all (Positive)**
   - **Given** the User and two Friends share free time tomorrow
   - **When** the User asks for a group study room with them and names no time
   - **Then** the Assistant proposes a room and a time all of them can make.
- **Before the booking window opens (Negative)**
   - **Given** a day the library does not take bookings for yet
   - **When** the User sends the request
   - **Then** the request waits, and the booker gets "예약 창이 열렸어요" when the window opens. Before a booked room ends, "10분 뒤 끝나요".

### 5.3 Switched off, frozen and planned

This section lists work that is built but not switched on, frozen, or shown but not working yet, the Iteration 3 improvements measured before and after, and work still to do. Iteration numbers may change.

| Work | State and what it adds | Iteration |
|---|---|---|
| Reading collected posts with AI | Built, not switched on: an AI model reads the posts the rules cannot read, and only the occurrences that pass every server check are published. It stays off until it reaches the quality required. | 5 or later |
| The same event, recognised | Built, not switched on: a new post of an event already in the app joins that event, instead of showing it twice, when its title and start equal the event's or when the AI model judges it the same event. Already on: a post that links the collected notice of an event joins that event. | 5 or later |
| extra.snu programmes | Built, not switched on: the university's extra-curricular programmes as events. They wait until a new post of an existing event is recognised (above), so that none is shown twice. | 5 or later |
| The 관정 quest checked | Built, not switched on: the tutorial's 관정도서관 quest completes when the phone finds the User's booking at the library. Until then "완료했어요" marks it done, like every quest. | 5 or later |
| AI 매칭 | Removed from the app in Iteration 4. The server part still runs and is described by no story. | 4 |
| Shown but not working yet | Sample data, also in the live app: other parties' photos and tags (and with them the 관심사 part of 찾기's order and of "추천 이유"). The event announcer caption, 공식 recruiting and 지난 일정 parties appear only with sample data. Party photos and tags stay on the phone that entered them. Since Iteration 4, 올리기 opens 파티 만들기, the Friend panel's lines are real, and 오늘의 발자국, 빈 시간 말하기 and 파티 채팅 are removed. | 5 or later |
| Clearer search results for SNU Now AI, better AI reading | SNU Now AI's search, on since Iteration 3: each result the Assistant receives says which words matched, whether it starts in the time asked or is under way, and how to enter, and too many results can be narrowed by Board, day or word. Built, not switched on: the AI reading handles places and conflicting times better. Both measured before and after (Testing Documentation, sections 3.4 and 3.5). | 3 (search); 5 or later (AI reading) |
| A meeting proposed for the party | Partly built in Iteration 4: SNU Now AI plans a meeting between Friends (US-AI-09). Built on the server only, with no screen yet: a better plan for the Leader after a decline, and a member's report of being late. Still planned: a meeting place for an existing party's members, from their positions. | 4; the rest 5 or later |
| Interactive results on the map | Built in Iteration 4: SNU Now AI's answers are drawn on the map (Epic 9). | 4 |
| Push notifications | Built in Iteration 4, on Android: invitations, the time to leave, arrivals, changed steps, group study rooms and new matches of a watched interest (US-QUEST-05, 08, 09). Still planned: join requests, activations, returning a 관정도서관 seat, and iPhones. | 4 |
| Private Events, Private Zones, blocking | Planned: events only the User sees, and blocking a User. Private Zones were built in Iteration 4 (US-LOC-06). | 5 or later |
| Finding parties by meaning on the server | Planned: server search by meaning and spelling. Today the Assistant adds related words and corrects typos itself (US-AI-02, 04). | 5 or later |
| iOS distribution | Planned: builds through TestFlight or the App Store. Today they are made by hand, and the update notice on iOS has nothing to download. | 5 or later |
| Usage data, admin site | Planned: recording how the app is used, and a better admin site. | 5 |

## 6. Non-functional Requirements

### 6.1 Non-functional requirements

Each requirement states what must hold and how it is checked. The last column gives the result at the end of Iteration 4: a measured result with its source, the automated tests that check it, or "Target; not measured in Iteration 4, to be measured in Iteration 5".

| Requirement | What must hold | How it is checked | Result at Iteration 4 |
|---|---|---|---|
| **NFR-01** Location freshness | While the app is open, a User's position is reported at most every 5 seconds; with the phone locked (Android), every 30 seconds. | Server receipt times on a 5-minute walk, then 10 minutes locked. | Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-02** Response latency | A reported position appears on a viewer's map within 2 seconds, and the map is shown within 3 seconds of opening the app. | Two phones filmed over 20 reports; at least 19 within the limit. | Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-03** Scalability | With 10 Users sharing at once, NFR-02 still holds. | Simulated Users. | Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-04** Privacy: stopping | Turning a switch off, lowering a Friend's level, entering a Private Zone, leaving an active party, ending a friendship or signing out removes the User's Avatar from every viewer at once (within 2 seconds). | Filmed on two phones, 10 trials. | Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-05** Privacy: no history, campus only | Only a User's latest position is kept, for 10 minutes, and no movement history exists. A position outside the Campus Boundary, inside one of the User's Private Zones, or one too old or too inaccurate, is never kept or delivered. | Stored data inspected after a walk; an automated test in which deliveries from outside the campus must be 0. | Automated test passes (Testing Documentation, section 2); the inspection after a walk: Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-06** Privacy: consent | A User's live position is not shared before they decide: Location Sharing starts off (US-LOC-01). A Friend always sees the buildings and end times of the User's classes, never the course names or rooms. Also, each permission is explained before it is asked, and a 학번 reaches a booker only after its holder agrees (US-LIB-05). SNU Now AI shows of a Friend no more than the asker's own map shows at that Friend's level. | A new account carried across campus causes no report; an automated test of the companions' consent. | Automated test passes (Testing Documentation, section 2); the walk with a new account: Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-07** Security | Only `snu.ac.kr` Google accounts can sign in, verified on the server, and a User has one session at a time. An access token lasts 1 hour and a refresh token 30 days, replaced at each refresh. An Invite Link works once, for 24 hours. The 학번 and 학적상 이름 are never logged or sent to the Assistant. | Automated tests of refusal, session replacement, link reuse and the log. | Automated tests pass, including end-to-end journey A1 (Testing Documentation, section 2). |
| **NFR-08** Consistency | A party never exceeds its capacity, a User is never in two active parties, a repeated request is carried out once, and on the admin site a save never overwrites another Administrator's newer change. | Automated tests with simultaneous attempts. | Automated tests pass (Testing Documentation, section 2). |
| **NFR-09** Reliability | After a lost connection the app fetches everything on screen again as soon as it reconnects, and every change on the server tells the connected apps to fetch again (the current state within 5 seconds). A failed Collection keeps the data collected before. | Flight mode for 1 minute, timed; the admin site's Collection status page. | Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-10** Data freshness | Menus are collected at 05:00 and 10:00 for today and the next six days, the university's events every 6 hours, and the shuttle's vehicles every 15 seconds while it runs. 관정관's free seats are read by the phone when its card opens, if the User is logged in to the library. Study Spaces come from a file checked by hand. Each restaurant's opening hours are read from its menu page. The topics of new events and parties are read every 60 seconds, and Notifications that are due are sent every 15 seconds. | The admin site's Collection status page over one day. | Target; not measured in Iteration 4, to be measured in Iteration 5. |
| **NFR-11** Usability and platform | The app runs on Android and iOS; sharing with the phone locked and installing a new build from the app are Android only. Every label and message is in Korean and every refusal says why; SNU Now AI answers in the language it is written to. The admin site is in English, except "친구 맺기", "친구 끊기" and the map's credit. | Screens read through against section 7; the heuristic evaluation by other teams. | Target; checked by the heuristic evaluation by other teams in Iteration 3, with its fixes made in Iteration 4. |
| **NFR-12** Assistant: cost, privacy and answer quality | A User sends at most 50 messages a day, and the model spends at most 30 seconds on each message. Messages go to the model through the Anthropic API or through OpenRouter, where providers that collect data are excluded; an Administrator chooses which on the admin site. The User's position goes to SNU Now's server for planning, not to the model. Friends' positions, 관정도서관 bookings and 학번 are never sent; the User's own course names and Friends' names may be, and conversations are not stored on the server. Answers meet the thresholds of the evaluations in the Testing Documentation, section 3. | Scripted-model tests of the limits and of what is sent; the evaluations in the [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), section 3. | Automated tests pass (Testing Documentation, section 2). In the reported runs not every evaluation threshold is met (Testing Documentation, section 3): free time, 2 of 5 thresholds met (overall 76.7% against 80%); join or recruit, and finding, 23 of 26 pass thresholds met; 관정도서관 and tutorial, 5 of 10 thresholds met. |
| **NFR-13 Timetable reading** | A timetable image is read by the AI only after the User agrees. It then passes through SNU Now's server to the model, and the server neither stores nor logs it. "휴대폰에서 읽기" keeps it on the phone. A User gets at most 10 AI readings a day. Class times and buildings are read correctly. | The reading evaluation on nine screenshots, each read three times; for the phone's reader, an automated test over four reference screenshots. | The AI reading: 345 of 345 class times right on the nine screenshots; not yet checked on a phone. The phone's reader: 48 of 50 class times and no building linked wrongly; its test passes (Testing Documentation, section 2). |
| **NFR-14** Privacy: the library | The 관정도서관 login is the library's own page, so SNU Now never sees the password. The library login stays on the phone: it never reaches SNU Now's servers or the model, and it ends when the User signs out. | Automated tests of sign-out, the companions' reply and what the Assistant receives. | Automated tests pass (Testing Documentation, section 2). |
| **NFR-15** Travel Time accuracy | A walking time is read from a table of every pair of Places, built on OpenStreetMap's paths at a pace fitted to stopwatch walks. At least 70% of test walks are within the tolerance. | 30 test walks, timed and compared with the table. | Scored on 2026-11-05: mean error 70.4 seconds; 24 of 30 walks within 2 minutes, which meets 70%, but 16 of 30 within the stricter tolerance set that day, which misses it. Recorded in [P11's before and after](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/.scratch/iteration-3/P11-free-time-meals-parties-improve/before-after.md). |
| **NFR-16** Collection: what is published | A collected event is published without an Administrator only when the rules read a clear start and exactly one Place (US-EVENT-03). At most 1 in 30 may be published wrongly, and none at a wrong Place. | The collected-posts evaluation on 60 held-out posts ([Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), section 3.5). | Not measured for the rules yet: the evaluation holds only posts the rules could not publish. On those posts the AI reading, which is switched off (section 5.3), published 41 occurrences, 1 of them wrongly: within 1 in 30, but at a Place where the answer key gives none, which misses "none at a wrong Place". The team judged the answer key wrong, a label error (Testing Documentation, section 3.5). |

### 6.2 Key constraints

The constraints restrict how SNU Now is built and where it can be used. The requirements above hold within them.

- **SNU accounts only.** A User signs in with a Google account of the snu.ac.kr domain. There is no other way to sign in and no guest (NFR-07).
- **The Gwanak campus only.** The map is limited to the campus, a Place is one of its buildings or named spots, and a position outside the Campus Boundary is never kept (NFR-05).
- **Android and iOS, with parts on Android only.** The app is one code base for both, and the admin site is a web page. The team releases the Android app as an APK, and iOS builds are made by hand (section 5.3). Sharing with the phone locked, push notifications and installing a new build from the app work on Android only (NFR-11).
- **Kakao's map.** The map is drawn with Kakao's map and the team's keys. Walking times are computed on OpenStreetMap's paths (NFR-15).
- **Data from services the team does not run.** Events come from the university's events list, menus from the Co-op's menu page, the shuttle's vehicles from the positions it reports, and 관정도서관's seats and bookings from the library's own system. SNU Now shows what they publish, at the times of NFR-10, and a Collection that fails keeps what was collected before (NFR-09).
- **The library only from the User's phone.** 관정도서관 is reached with the User's own login on the library's page, from the phone. SNU Now's servers never log in to the library and cannot book for a User (NFR-14).
- **An AI model from outside.** SNU Now AI and the AI reading of a timetable call a model through the Anthropic API or OpenRouter, with the key an Administrator chooses (US-ADMIN-04). Each call costs money, which sets the limits of NFR-12 and NFR-13.
- **A connection.** The app needs the network. Without one it keeps what the screen showed, and fetches again when the connection returns (section 7.1).
- **Four servers.** The system runs as four servers (main, socket, worker and match) with PostgreSQL and Redis, in production on Amazon EKS. The app's screens and logic are updated over the air, and a change to its native part needs a new build (US-AUTH-05).

## 7. User Interface Requirements

The wireframes were drawn before implementation, for the whole app in Iteration 1 and for later features in Iterations 2, 3 and 4. Section 7.2 shows how the screens follow one another, and section 7.3 describes each screen as it is now, next to the screen as built, captured with sample data or, for the Iteration 3 screens, from the live app. The built screens of Iteration 4 were captured on 2026-11-20 from the app (version 1.0.3) signed in to the live servers: the screens that release snunow/all/26.11.20-1 changed from that release, the others from snunow/app/26.11.18-2. A picture that is still Iteration 3's is named in its section. Parts of the live app that are placeholders or show sample data are listed in section 5.3.

### 7.1 Rules for every screen

- **The map is the main screen.** It fills the screen above the bottom tab bar: 지도, 파티 (with a red number of party 알림), a middle + (올리기), which opens 파티 만들기, 행사 and 내 정보. The map is limited to the campus. Lists, panels and cards open over the map. The back button closes the topmost one, and on another tab it returns to the map.
- **Every refusal says why.** An input that is not allowed keeps the User on the screen and shows the reason in Korean. A button whose form is incomplete stays disabled. A control that is not built yet answers "준비 중이에요".
- **Sharing and leaving are confirmed first.** Joining, leaving or ending a party, starting or leaving an activation, ending a friendship, handing over the Leader's role and signing out from 내 정보 ask first, in a sheet or a dialog. Joining an activation another member started enters at once, unless the User must leave another active party. The first time 위치 공유 is turned off, the app asks: "위치 끄기", "건물까지만" or "취소". A 학번 goes to a Friend's booking only after its holder agrees (US-LIB-05), and nothing is booked, cancelled or returned at 관정도서관 until the User presses "예약하기", "취소하기" or "반납하기".
- **Loading, empty and error states look the same everywhere:** a spinner, an empty state that says what the screen is for and offers a button (such as "여기서는 학교 행사를 모아 볼 수 있어요"), or "불러오지 못했어요" with "다시 시도".
- **A lost connection keeps what the screen showed.** The app fetches the current state by itself when the connection returns. A session that cannot be renewed, or was replaced on another phone, leads to Sign-in.
- **A newer build is announced at start.** "업데이트가 필요합니다" opens over the first screen; smaller updates apply at the next start (US-AUTH-05).
- A new User is shown the way in. After Onboarding, three cards ("시작하기 · n/3") ask for a Timetable, interests and one Friend, each with "나중에". Then a tour names the four tabs, with "건너뛰기" and "다시 보지 않기"; "탭 안내 다시 보기" in 내 정보 shows it again (US-AUTH-06, 07).

<table>
<tr>
<td align="center" valign="top"><b>Refused sign-in</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/rules-refused-sign-in.png" width="200" alt="Refused sign-in"></td>
<td align="center" valign="top"><b>A list that failed to load</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/rules-a-list-that-failed-to-load.png" width="200" alt="A list that failed to load"></td>
<td align="center" valign="top"><b>An empty list</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/rules-for-every-screen-an-empty-list.png" width="200" alt="An empty list"></td>
</tr>
</table>

### 7.2 Screen flows

Each flow is a row of wireframes. An arrow carries the User's input that leads to the next screen. Under a screen, a red note is a failure case, where the User stays on the screen and reads the reason, and a grey note is another way on. A and B are two Users.

**Flow 1. Entering the app** (US-AUTH-01)

![Flow 1 Entering the app ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-1-entering-the-app.png)

**Flow 2. From an event to companions on the map** (US-EVENT-01, US-QUEST-01, US-PARTY-01)

![Flow 2 From an event to companions on the map ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-2-from-an-event-to-companions-on-the-map.png)

**Flow 3. Friends and a private party** (US-FRIEND-01, US-QUEST-04)

![Flow 3 Friends and a private party ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-3-friends-and-a-private-party.png)

**Flow 4. Campus services** (US-DINING-01, US-SHUTTLE-01, US-STUDY-01)

![Flow 4 Campus services ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-4-campus-services.png)

**Flow 5. Timetable** (US-CLASS-01 to 03)

![Flow 5 Timetable ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-5-timetable.png)

**Flow 6. SNU Now AI: lunch with Friends** (US-AI-07, US-AI-08)

![Flow 6 SNU Now AI](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-6-snu-now-ai-lunch-with-friends.png)

**Flow 7. 새내기 튜토리얼** (US-TUTOR-01 to 03)

![Flow 7 새내기 튜토리얼 ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-7-tutorial.png)

**Flow 8. 관정도서관 booking** (US-LIB-02, US-LIB-03)

![Flow 8 관정도서관 booking ](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/flow-8-library-booking.png)

### 7.3 Screens

#### UI-01 Sign-in and Onboarding

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-01-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-01-built.png" width="200" alt="Built"></td>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-01-wireframe-2.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-consent.png" width="200" alt="Built"></td>
</tr>
<tr>
<td align="center" valign="top"><b>Built: the tab tour</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-01-built-the-tab-tour.png" width="200" alt="Built: the tab tour"><br>After the first run, or 탭 안내 다시 보기: 1/4 지도, with 건너뛰기 and 다시 보지 않기</td>
<td align="center" valign="top"><b>Built: the tab tour, 2/4</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-01-built-the-tab-tour-2-4.png" width="200" alt="Built: the tab tour, 2/4"><br>파티: 함께할 파티를 찾고, 내 파티와 초대를 모아 봐요</td>
<td align="center" valign="top"></td>
<td align="center" valign="top"></td>
</tr>
</table>

- **Shows.** One round button, "서울대 계정으로 로그인 · @snu.ac.kr", "다른 서울대 계정으로 로그인", under the SNU Now wordmark. After the first sign-in on a phone, the consent screen ("약관에 동의해 주세요", with 이용약관, 개인정보 처리방침 and 위치정보 이용약관). Then 프로필 만들기: 이름 and 학과 from the SNU account, which cannot be changed ("이름과 학과는 SNU 계정에서 가져와요"), 학번 chosen from a list (such as "22학번"), an optional 성별, and 관심사 chips. 성별 is kept only on the phone.
- **The User can** tap either sign-in button, tap "동의하고 시작", add up to 20 interests, and tap "저장하고 시작하기". "로그아웃" on both screens signs out without asking.
- **Failure cases.** "로그인하지 못했어요" with "@snu.ac.kr 계정만 가능해요" or "잠시 후 다시 시도해 주세요". "관심사는 20개까지 추가할 수 있어요". "저장하지 못했어요. 다시 시도해 주세요".
- **Differs from the wireframe.** The footer links to the terms became a consent screen; most of the documents' text is not written yet.

#### UI-02 The map

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-02-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-02-built.png" width="200" alt="Built"></td>
<td align="center" valign="top"><b>Wireframe: Friend panel</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-02-wireframe-friend-panel.png" width="200" alt="Wireframe: Friend panel"></td>
<td align="center" valign="top"><b>Built: Friend panel</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-02-built-friend-panel.png" width="200" alt="Built: Friend panel"></td>
</tr>
</table>

- **Shows.** The campus map with the User's Avatar, the Friends and active-party members who can be seen, and pins of the User's parties and of the events the User starred, and of the events and recruiting parties that match one of the User's interests (from the profile or watched), with "!" on a new match of a watched interest (a User with no interest at all sees up to three of today's events, faded); things at one place share one pin (UI-03). A Friend seen at the exact position has a green dot. Top left, "친구" with the count and the Friends in a scrolling window of three rows. Top right, "퀘스트" with the count: classes ("다음 강의 · N분 후", "강의 · 수업 중") and parties ("공개 파티 · n명", "비공개 파티 · {name}") that have a time. At the bottom: "새내기 튜토리얼 시작하기" while it can be started (UI-13), "활성 파티" with "{n}명 공유 중", the 편의기능 button (UI-04), "내 위치로 이동" and the input of SNU Now AI, whose answer is drawn on this map (UI-12). The credit "© OpenStreetMap · 국토지리정보원" opens "지도 데이터 출처". The Friend panel has a search, a calendar icon for each Friend that opens UI-07 as 비공개 (read aloud as "{name}님과 파티 만들기"), with "공유 설정" and "친구 추가". A Friend's line shows the nearest Place, how old the position is and the walk there.
- **The User can** move and zoom the map and tap an Avatar or a pin (a card opens). A Friend row moves the map to them, a class row to its building, and a party row opens the room. A press on the User's own dot shows "지금 친구에게 보이는 나" with "바꾸기". A press on any building opens its card (UI-03), and a tap on the empty map clears the route. Either list can be folded, and 퀘스트 expands to a screen of its own.
- **Failure cases.** Location not yet allowed: "내 위치를 지도에 표시할까요?" with "나중에" and "계속". "캠퍼스 밖에 있어요" off campus. A Friend who cannot be seen is "위치 꺼짐". An Avatar older than 2 minutes is dimmed with "{name} · N분 전"; a position older than 10 minutes is not shown. Without Quests: "오늘 일정 없음".
- **Differs from the wireframe.** The 위치 공유 switch is in 내 정보. 오늘의 발자국 was removed in Iteration 4, and the Friend panel's lines are now real.

#### UI-03 Cards and the route

<table>
<tr>
<td align="center" valign="top"><b>Built: Friend card</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-friend-card.png" width="200" alt="Built: Friend card"></td>
<td align="center" valign="top"><b>Built: event card</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-03-built-event-card.png" width="200" alt="Built: event card"></td>
<td align="center" valign="top"><b>Built: party card</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-party-card.png" width="200" alt="Built: party card"></td>
<td align="center" valign="top"><b>Built: route</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-route.png" width="200" alt="Built: route"></td>
</tr>
<tr>
<td align="center" valign="top"><b>Built: building card</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-building-card.png" width="200" alt="Built: building card"><br>A pressed building: the walk there and 가는 길 (US-CLASS-04)</td>
<td align="center" valign="top"><b>Built: things at one place</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-things-at-one-place.png" width="200" alt="Built: things at one place"><br>62-1동: 퀘스트 6 and 공부 1 behind one pin (US-LOC-05)</td>
<td align="center" valign="top"><b>Built: 지금 친구에게 보이는 나</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-visible-to-friends.png" width="200" alt="Built: 지금 친구에게 보이는 나"><br>A press on the User's own dot: what each Friend sees (US-LOC-07)</td>
<td align="center" valign="top"><b>Built: restaurant card</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-03-built-restaurant-card.png" width="200" alt="Built: restaurant card"><br>자하연식당 at the top of the map, with 메뉴 보기</td>
</tr>
</table>

A card opens over the map when an Avatar or a pin is tapped (a restaurant's at the top, the others at the bottom). Zoomed out, cards other than a restaurant's also offer "가까이 보기".

| Card of | Shows | Main button |
|---|---|---|
| A Friend | A profile: name, department, "어디까지 보이나" (the level between the two), the Friend ID and since when they are Friends, and "마지막 위치 N분 전" for an old position. | "만나고 싶다" asks SNU Now AI for a plan to meet. "파티 만들기" opens 파티 만들기 as 비공개 with the Friend invited. |
| A Global Event | "공식 행사", title, time, place, "같이 갈 파티 N개 모집 중", and the ☆ star of a Favorite Event. | "같이 갈 사람 찾기" opens 파티 만들기 for the event, or the User's existing party for it. |
| An open party that is activated | "파티 · n/m명", title, "{time} {place}에서 출발". | "파티 열기" or "참여하기" opens the room. |
| A private party, or a party not activated | "비공개 파티 · {name}과" or "공개 파티 · n명", title, time, place. | "길찾기" draws the walking route. |
| An active-party member who is not a Friend | "{department} · 친구 아님", "활성 파티 멤버 · 위치 공유 중". | "파티 열기" opens the room. |
| A restaurant, a stop, a vehicle | The meals served today; "{stop} 정류장" and "다음 정류장 {next}"; "셔틀버스 · 운행 중". | "메뉴 보기"; none; "노선 보기". |
| A 공부공간 building | Each Study Space with its hours, grey if the User may not use it; for 관정관 its free seats (UI-04). | "길찾기"; for 관정관 "좌석 현황". |
| Things at one place | The place's name and how many of each kind ("행사 2개 · 식당 1개"), with a chip per kind when there are two or more. People and vehicles are never grouped. Any other building that is pressed also gets a card: the walk there (the shuttle when it is 3 minutes faster), how long the User can stay before the next item, what is there now, and "가는 길". | A row opens that thing's own card. |

When the map opens on campus, the route to the User's next Quest of today with a place is drawn once; "길찾기" replaces it.

- **Failure cases.** After "길찾기", "길을 찾지 못했어요" when no route is found and "캠퍼스 밖에 있어요" off campus. If the route drawn on opening the map fails, nothing is drawn and no message is shown.
- **Differs from the wireframe.** No wireframe is shown for the cards. The event card's announcer caption is sample data (section 5.3). The event card's picture is still Iteration 3's.

#### UI-04 편의기능: restaurants, menus, shuttle, study spaces

<table>
<tr>
<td align="center" valign="top"><b>Wireframe: 편의기능</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-04-wireframe-services.png" width="200" alt="Wireframe: 편의기능"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-04-built.png" width="200" alt="Built"></td>
<td align="center" valign="top"><b>Wireframe: 메뉴</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-04-wireframe-menu.png" width="200" alt="Wireframe: 메뉴"></td>
<td align="center" valign="top"><b>Built: 메뉴</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-04-built-menu.png" width="200" alt="Built: 메뉴"></td>
</tr>
</table>

- **Shows.** The 편의기능 button opens three toggles: 식당, 셔틀버스 and 공부공간. 식당 pins each restaurant with a menu for a meal today. 셔틀버스 draws the stops, the route line and the moving vehicles. 공부공간 pins the 15 buildings with places to study (US-STUDY-01), merged where they would overlap at campus zoom. A building's card lists each Study Space with its hours ("운영 시간 확인 필요" when unknown). To a User logged in to 관정도서관, 관정관's card shows "남은 좌석 k / 전체 n" (US-LIB-03). The 메뉴 panel has seven days, 아침 · 점심 · 저녁, each restaurant's lines with prices, and the time the menus were collected.
- **The User can** turn a layer on or off (off at start, kept across tabs). 메뉴 opens from a 식당 card's "메뉴 보기" at the meal served next; there the User can choose a day or a meal. The User can tap a stop or a vehicle ("노선 보기"). On 관정관's card, "좌석 현황" asks SNU Now AI "관정도서관 좌석 현황 보여줘".
- **Failure cases.** "운영하지 않아요" for a restaurant without that meal; "이날 올라온 메뉴가 없어요" for a day without menus. Outside the service hours: "지금은 셔틀버스가 운행하지 않아요". A vehicle silent for 60 seconds disappears. A Study Space for another college or department is grey, and a tap says, for example, "경영대학 학생만 사용할 수 있어요". 관정관 without a login: "로그인하면 좌석 현황을 볼 수 있어요". A layer that cannot load says so once, such as "공부공간 정보를 불러오지 못했어요".
- **Differs from the wireframe.** The Iteration 1 wireframe had a 메뉴 tile and no 공부공간; the wireframe shown was drawn later.

#### UI-05 The 행사 tab

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-05-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-05-built.png" width="200" alt="Built"></td>
<td align="center" valign="top"><b>Built: an event's sheet</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-05-built-an-event-s-sheet.png" width="200" alt="Built: an event's sheet"></td>
</tr>
</table>

- **Shows.** Under "다가오는 행사", one row for each published event, with a date column: the source, the title, the time and place, a party line ("모집 중인 파티 n" or "함께 갈 파티 찾기") and the ☆ star. A row opens a sheet with 언제, 어디, the description, "원문 보기" and "파티 찾기/모집". An event over more than a day shows "M월 D일까지" (US-EVENT-01). The filters 전체 · 오늘 · 이번 주 · 파티 모집 중 and a search ("제목·장소·내용 검색").
- **The User can** tap "파티 찾기/모집" for the sheet "모집 중인 파티 N", whose rows open the post or the room, with "파티 모집" at the foot; tap "원문 보기" in the sheet to read the notice at its source; and star an event with ☆, which keeps it on the map until it ends.
- **Failure cases.** "여기서는 학교 행사를 모아 볼 수 있어요" when there is none. "해당하는 행사가 없어요". "아직 모집 중인 파티가 없어요".
- **Differs from the wireframe.** There are no category tabs. The star is ☆ 즐겨찾기, the same mark as on the map and in the answers. AI 매칭 was removed in Iteration 4. The announcer caption is sample data (section 5.3).

#### UI-06 The 파티 tab: 찾기, Boards, 내 파티, 초대

<table>
<tr>
<td align="center" valign="top"><b>Wireframe: 찾기</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-06-wireframe-find.png" width="200" alt="Wireframe: 찾기"></td>
<td align="center" valign="top"><b>Built: 찾기</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-06-built-find.png" width="200" alt="Built: 찾기"></td>
<td align="center" valign="top"><b>Wireframe: 내 파티</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-06-wireframe-my-parties.png" width="200" alt="Wireframe: 내 파티"></td>
<td align="center" valign="top"><b>Built: 내 파티</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-06-built-my-parties.png" width="200" alt="Built: 내 파티"></td>
</tr>
</table>

- **Shows.** 찾기: "파티 검색" and "모집 중인 파티" with "전체 보기 ›" to 전체 파티, whose four Boards list their posts "최신순". A card shows places taken ("3/8명"), title, time, place and members ("{leader} 외 n명 · 친구 k명 포함"), with "관심 없음" and "참여하기" or "참여 신청". 파티 모집글 adds "추천 이유": 시간대 (such as "오늘 수업이 15:00에 끝나서 18:00에 비어 있어요.") and 친구 (such as "친구 최유나님이 모집했어요."). 내 파티: the chips 전체 · 비공개 · 공개, and each party with its kind and state ("모집 중 · n/m명", "멤버 n명", "활성화 중 · n명 위치 공유" or "활성화 중 · 응답 대기"), grouped as 활성화 중, 활성화 알림, 다른 활성 파티, then by day and 시간 미정. For the Leader a red number counts waiting join requests. A group study room booked with Friends appears as the 비공개 파티 "관정 {space} 예약" (US-LIB-05). 초대: "받은 초대 · n", each "{leader}님이 비공개 파티에 초대했어요" ("{leader}님이 파티에 초대했어요" for an open or approval party), with "거절" and "수락"; and "보낸 신청 · n", the User's own join requests, each with "신청 취소".
- **The User can** tap "참여하기" or "참여 신청" and confirm the sheet ("멤버가 파티를 활성화하면, 수락한 멤버끼리 위치를 공유해요."); withdraw a request ("신청 취소"); hide a post with "관심 없음"; join or decline an activation from its card; edit or remove ("없애기") their own post; and make a party with "만들기".
- **Failure cases.** "자리가 다 찼어요". "이미 끝난 파티예요". "참여 방식이 바뀌었어요. 다시 확인해 주세요". "이미 참여 중인 파티예요". "이미 끝난 초대예요". "아직 모집글이 없어요". "받은 초대가 없어요".
- **Differs from the wireframe.** Official recruiting ("공식"), past parties ("지난 일정"), other parties' photos and tags, and the 관심사 part of 모집 중인 파티's order and of "추천 이유" are sample data (section 5.3).

#### UI-07 파티 만들기

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-07-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-07-built.png" width="200" alt="Built"></td>
<td align="center" valign="top"><b>Wireframe: private</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-07-wireframe-private.png" width="200" alt="Wireframe: private"></td>
</tr>
</table>

- **Shows.** 사진, 관련 행사 (optional), 제목 (up to 30 characters), 본문 (up to 200), 언제, 인원 (1 to 8, 4 at first, never below the members and the invited Friends), 어디서 (a Place or a pin on the map), 공개 범위 (공개, "찾기에 올라가요", or 비공개, "초대한 친구만 볼 수 있어요"), for 공개 바로 참여 or 승인 후 참여 and 게시판, 친구 초대 and 태그. Opened from a Friend it is 비공개 with the Friend invited; from an event, "{event} 같이 가요", the place and the time are filled; from a Proposal's "수정" or a Restaurant card's "파티 만들기" (UI-12), the Assistant's fields are filled. When editing, the event cannot be changed. The tab bar's + also opens the form.
- **The User can** submit the form with "파티 올리기" (공개), "파티 만들기" (비공개) or "수정 완료". A message confirms, such as "파티를 올렸어요 · n명에게 초대 요청".
- **Failure cases.** The button stays disabled until there is a title and, for an open or approval party, a description and a Board, or, for a new private one, at least one Friend. Friends the server refused: "· m명은 초대하지 못했어요". "저장하지 못했어요. 다시 시도해 주세요".
- **Differs from the wireframe.** The form adds 사진 and 태그, which the server does not store yet (section 5.3).

#### UI-08 The party's room

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-08-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built: not activated</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-08-built-not-activated.png" width="200" alt="Built: not activated"></td>
<td align="center" valign="top"><b>Built: activated</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-08-built-activated.png" width="200" alt="Built: activated"></td>
<td align="center" valign="top"><b>Wireframe: leaving</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-08-wireframe-leaving.png" width="200" alt="Wireframe: leaving"></td>
</tr>
</table>

- **Shows.** Badges ("파티 · n/m명", or "파티 · n명" for a private party, "내가 만든 파티", "비공개"), the title and tags, "모집글 보기" for an open or approval party and "수정" for the Leader. Then the activation box, the event card, 일정 (the steps, each with time and place), "신청 n" (join requests, for the Leader; an open party has them only from members the Leader removed, each marked "전에 내보낸 멤버"), "멤버 n" with the Leader marked "파티장", each member's state and, while sharing, "{place}까지 도보 n분" or "{place}에 있어요"; "초대 중 n" ("응답 대기" with "초대 취소"); "친구 추가" on a member who is not a Friend; and "나가기" or, for the Leader, "파티 없애기". The activation box is in one of four states: not activated ("아직 활성화하지 않았어요", "파티 활성화"); activated with the User ("활성화 중", the "내 위치 공유" switch, and "활성화에서 나가기" or, for the member leading it (US-PARTY-02), "활성화 끄기"); activated without the User ("{name}님이 파티를 활성화했어요" with "거절" and "참여"); declined ("나는 참여하지 않는 중 · 위치를 공유하지 않아요" with "참여").
- **The User can** press any button above and confirm in a sheet, mark a step done, and tap a member to move the map to them. The Leader can also edit the steps, hand the role over ("파티장 넘기기") and remove a member ("내보내기"); a removed member comes back only when the Leader accepts their "참여 신청", even to an open party. Ending sheet: "파티가 사라지고 모집글도 내려가요." or "파티가 사라져요.", with "활성화 중이라 위치 공유도 바로 멈춰요." while activated.
- **Failure cases.** Two members activate at once: the second enters the active party ("이미 활성화된 파티에 참여했어요"). Already in another active party: "나가고 참여". "활성화 자리가 다 찼어요". "행사 일정은 바꿀 수 없어요". A member not sharing is marked "위치 꺼짐", "공유 일시정지" or "응답 대기". The party was ended meanwhile: "파티에서 빠졌어요".
- **Differs from the wireframe.** Any member can activate the party. 파티 채팅 was removed in Iteration 4: a changed step and a member's arrival reach the members as Notifications instead (US-QUEST-08). The picture of an activated room is still Iteration 3's.

#### UI-09 내 정보 and Friends

<table>
<tr>
<td align="center" valign="top"><b>Wireframe: 내 정보</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-09-wireframe-my-info.png" width="200" alt="Wireframe: 내 정보"></td>
<td align="center" valign="top"><b>Built: 내 정보</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-09-built-my-info.png" width="200" alt="Built: 내 정보"></td>
<td align="center" valign="top"><b>Wireframe: 친구 추가</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-09-wireframe-add-friend.png" width="200" alt="Wireframe: 친구 추가"></td>
<td align="center" valign="top"><b>Built: 친구 추가</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-09-built-add-friend.png" width="200" alt="Built: 친구 추가"></td>
</tr>
<tr>
<td align="center" valign="top"><b>Built: 프로필 편집</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-09-built-profile-edit.png" width="200" alt="Built: 프로필 편집"><br>The profile and its 관심사, with 도서관 예약 정보 below</td>
<td align="center" valign="top"><b>Built: 위치 공유</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-09-built-location-sharing.png" width="200" alt="Built: 위치 공유"><br>A level for each Friend, and what is never kept (US-LOC-02)</td>
<td align="center" valign="top"><b>Built: 비공개 구역</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-09-built-private-zones.png" width="200" alt="Built: 비공개 구역"><br>Areas drawn on the map, up to five (US-LOC-06)</td>
<td align="center" valign="top"><b>Built: 관심사</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-09-built-interests.png" width="200" alt="Built: 관심사"><br>Profile interests and watched interests (US-EVENT-05)</td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><b>Wireframe: 프로필 편집</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-09-wireframe-profile-edit.png" width="200" alt="Wireframe: 프로필 편집"></td>
<td align="center" valign="top"><b>Built: 알림</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-09-built-notifications.png" width="200" alt="Built: 알림"></td>
</tr>
</table>

- **Shows.** 내 정보: a bell for 알림 with the number of waiting rows; the profile card ("컴퓨터공학부 · 22학번", "SNU 계정 인증됨", "프로필 편집"); the 새내기 튜토리얼 row (UI-13); the 시간표 card (UI-10); 위치 공유 with one switch, "위치 공유 보기" and, on Android, "백그라운드에서도 공유"; 관심사; "탭 안내 다시 보기"; 친구 관리, 참여 중인 파티 and 내 퀘스트; "관정도서관 로그인" with "로그인됨" or "로그인하지 않음" (UI-14); "로그아웃"; and the version line "앱 {version} · 업데이트 {tag} ({commit})".
- **알림 lists the kept Notifications, newest first, and then what waits for the User now (US-QUEST-05);** a declined activation stays until the activation ends.
- **프로필 편집:** 이름 and 학과, shown and not editable, 학번 (the admission year), 관심사, and 도서관 예약 정보 (학번, 학적상 이름, 소속), shown to no one else (US-AUTH-04); 소속 also decides which reading rooms the User may book.
- **Friends.** 친구 관리: "친구 검색", 친구 추가, 친구 요청 (with "요청 취소" for sent ones), every Friend in a list, and "친구 끊기". The 위치 공유 screen sets each Friend's level (시간표만, 지금 있는 건물 or 정확한 위치), says what is never kept, and opens 비공개 구역, where the User draws up to five areas in which their position is not kept. 친구 추가: "내 친구 ID", "친구 ID로 추가" with "찾기" and "추가", and "초대 링크 보내기" (one person, 24 hours).
- **The User can** flip the switches (a missing permission is explained first, naming "항상 허용" for the background switch), edit the profile and tap "저장", log in to or out of 관정도서관 (UI-14), manage the tutorial (UI-13), open an 알림 row, and answer "수락", "거절", "친구 끊기" and "로그아웃" with a confirmation.
- **Failure cases.** "위치 권한을 허용해야 공유할 수 있어요". "캠퍼스 밖이라 위치가 공유되지 않아요". "학번은 2026-12345처럼 숫자 9자리로 적어 주세요". "이 친구 ID를 가진 사람이 없어요", "{name}님과는 이미 친구예요", "이미 처리된 요청이에요".
- **Differs from the wireframe.** There are no 알림 설정, 친한 친구 or 차단. 도서관 예약 정보 has no wireframe, and the 내 정보 wireframe has no "관정도서관 로그인" row or version line; the 새내기 튜토리얼 row follows its frame in UI-13.

#### UI-10 The timetable

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-10-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Built</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-10-built.png" width="200" alt="Built"></td>
<td align="center" valign="top"><b>Wireframe: overlap</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-10-wireframe-overlap.png" width="200" alt="Wireframe: overlap"></td>
<td align="center" valign="top"><b>Built: overlap</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-10-built-overlap.png" width="200" alt="Built: overlap"></td>
</tr>
</table>

- **Shows.** In 내 정보, the 시간표 card: a version menu (up to 10 versions; "빈 시간표 추가", "지금 시간표 복제", and a pencil and a trash can on the current version), the week grid from 09 to 22 (토 and 일 only when used), and the two buttons "직접 입력/수정" and "이미지로 불러오기". A block of the grid opens its class. The timetable screen lists each class with its weekdays, times, building and room ("겹침" on an overlap), and "수업 추가". The class form has 과목명, 요일, 시작·종료 시각, 장소 ("장소 선택") and 강의실.
- **The User can** add, edit and delete a class, import a screenshot with 이미지로 불러오기 (first "시간표 사진을 AI로 읽어요" with "보내기" or "휴대폰에서 읽기", then the sheet "시간표 읽기", then a new version), and switch versions. Today's classes then appear as "강의" in the 퀘스트 list on the map.
- **Failure cases.** "종료 시각이 시작 시각보다 늦어야 해요". An overlap is a warning, not a refusal: "{course} ({times})와 시간이 겹쳐요" and "그대로 저장할 수 있어요". "수업은 15개까지 넣을 수 있어요". The version limit and a switch cut off halfway are described in US-CLASS-03.
- **Differs from the wireframe.** 빈 시간 말하기 was removed in Iteration 4. The wireframe's 학기 card, with the start and end dates, was left out.

##### 이미지로 불러오기 and timetable versions

No wireframe was drawn for these screens; the pictures are from the built app.

<table>
<tr>
<td align="center" valign="top"><b>Built: the version menu</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-10-built-the-version-menu.png" width="200" alt="Built: the version menu"><br>The current version checked, with a pencil and a trash can; 빈 시간표 추가, 지금 시간표 복제</td>
<td align="center" valign="top"><b>Built: 이미지로 불러오기, asking first</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-10-built-image-import-asking-first.png" width="200" alt="Built: 이미지로 불러오기, asking first"><br>A screenshot picked from the album is read by the AI after the User agrees, or on the phone</td>
<td align="center" valign="top"><b>Built: the version made from the image</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-10-built-the-version-made-from-the-image.png" width="200" alt="Built: the version made from the image"><br>A new version named from the screenshot's title opens in the timetable screen: "시간표를 만들었어요"</td>
</tr>
</table>

#### UI-11 Admin site

A web page for Administrators, without a wireframe. It is in English, except "친구 맺기", "친구 끊기" and the map's credit.

- **Shows.** A menu of Events, Same-event queue, Places, Users, Collection status, Administrators and Settings.
   - **Events.** The Drafts with what publishing still needs ("Still needs": a start, a position, or "Nothing"), and the published events with their Publication Route and a filter by it. Events to look at are marked "Needs an Administrator".
   - **An event's page.** Its state, "Publication Route: …", "Mark as looked at", its source post, "Source Posts" with "Detach", and the form: title, description, start and end, place name and a position picker on a map.
   - **Same-event queue.** New posts the system could not decide about, which Users do not see: each waiting occurrence with why it waits, its candidate events with "Attach", and "Publish as its own event", or "No session is waiting.".
   - **Other pages.** Places (a map with a search). Collection status: each source's status (such as "Working" or "Never succeeded"), its last success and failure with the reason, and "Unsettled posts", the posts the publication step did not finish. Users, with each User's Friends, "친구 맺기" and "친구 끊기". Administrators. Settings: each global setting, today only the AI's key (llm.key), with its value, the values allowed, the last change and a history. A save asks first and says when it applies ("applies at HH:MM") (US-ADMIN-04).
- **The Administrator can** sign in with Google; enter an event by hand; save, publish or discard a Draft, or cancel any event; filter the published events by Publication Route (US-ADMIN-02); mark a flagged event as looked at; detach an occurrence attached by mistake, which becomes its own Draft again while the event keeps its parties; attach a queued occurrence to a candidate or publish it as its own event; read which sources fail and which posts are unsettled (US-ADMIN-03); make two Users Friends or end their friendship; and register or remove Administrators.
- **Failure cases.** A person who is not an Administrator is refused at sign-in ("This Google account is not a registered Administrator."). Publish stays disabled while something is missing, and the form names it ("To publish, add a start and a position."). From the queue, an incomplete Draft is not published and the occurrence stays. Saving over someone else's change asks to load the current version. The last Administrator cannot be removed.

#### UI-12 SNU Now AI

The 공강에 밥 boards are in Flow 6 (section 7.2).

<table>
<tr>
<td align="center" valign="top"><b>Wireframe</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-12-wireframe.png" width="200" alt="Wireframe"></td>
<td align="center" valign="top"><b>Wireframe: 공강 파티</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-12-wireframe-free-time-party.png" width="200" alt="Wireframe: 공강 파티"></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><b>Built: 배고파 at night</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-hungry-at-night.png" width="200" alt="Built: 배고파 at night"><br>Asked after dinner: the answer frame says today's dinner is over and offers 내일 점심 보기</td>
<td align="center" valign="top"><b>Built: a plan on the map</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-a-plan-on-the-map.png" width="200" alt="Built: a plan on the map"><br>내일 점심 보기: 학생회관식당 drawn on the map, with the time band, 여기로 and the next plan</td>
<td align="center" valign="top"><b>Built: a plan with a Friend</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-a-plan-with-a-friend.png" width="200" alt="Built: a plan with a Friend"><br>김태현 added with + 같이: the same lunch becomes 이대로 초대 (US-AI-08)</td>
<td align="center" valign="top"><b>Built: no time today</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-no-time-today.png" width="200" alt="Built: no time today"><br>김태현이랑 만나고 싶어, asked late in the evening: "함께 15분 이상 있을 수 있는 곳이 없어요"</td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><b>Built: meeting next Monday</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-meeting-next-monday.png" width="200" alt="Built: meeting next Monday"><br>The same request for 다음 주 월요일 점심: a place to meet and 82 minutes together, with 이대로 초대 (US-AI-09)</td>
<td align="center" valign="top"><b>Built: an event tomorrow</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-an-event-tomorrow.png" width="200" alt="Built: an event tomorrow"><br>내일 볼 만한 거 있어?: tomorrow's event on the map, with 여기로, 같이 갈 파티 and 새로 모집 (US-AI-02)</td>
</tr>
<tr>
<td align="center" valign="top"><b>Built: a new recruiting party</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-a-new-recruiting-party.png" width="200" alt="Built: a new recruiting party"><br>새로 모집 on tomorrow's event: an open party, with the Friends who are free then</td>
<td align="center" valign="top"><b>Built: choosing who comes</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-12-built-choosing-who-comes.png" width="200" alt="Built: choosing who comes"><br>+ 같이 on the lunch plan: the Friends to pick from</td>
</tr>
</table>

- **Shows.** Since Iteration 4 the chat sheet is gone and the answer is drawn on the map, in an answer frame. At the top, a pill with ✕ ("답 닫기") and "새 대화". At the bottom, one card that is raised by its handle. While the Assistant works, dots with "그만". Below the input, before a question: the examples 배고파, 오늘 볼 만한 거 있어? and 공부할 자리, with the line "대화 내용은 AI 제공자에게 전송돼요". "지난 답 N개" brings earlier answers back. \[TODO owner of P01 and P02: check this entry against the app; release 26.11.20-1 shows no examples under the input, where it has the 이전 답 button.\] An answer can carry:
   - a plan on the map: the place, the time, each person's way and marks, with "이대로 초대" (make the party and send the invitations), "여기로" (a Quest for the User alone), "처음으로" and "근거". Arrows move between plans, and chips and the time band change one.
   - in a gap between classes, a box under a card: "가는 길 도보 N분" (or 셔틀), "다음 수업까지 N분", or "HH:MM엔 나서야 해요".
   - a lookup on the map: the way to a Place, a named restaurant's menu, where a Friend is, today's classes, or a study space near what the map shows.
   - 관정도서관's cards (UI-14).
   - a Proposal card ("새 파티" with its fields as rows, the recruiting text, "수정" and "만들기", then "만들었어요").
   - "지도에서 식당 보기" or "지도에서 셔틀 보기".
- **The User can** ask, press an example, move between plans, change a plan with its chips or time band, send it with "이대로 초대" or take it alone with "여기로", make or edit a Proposal, use 관정도서관's cards, start over with "새 대화" and close the answer. A press outside the input closes the keyboard. The conversation is gone when the app restarts. Behaviour and messages: US-AI-01 to 04, 06 to 12.
- **Failure cases.** "답을 가져오지 못했어요" with "다시 시도"; what the User wrote stays in the input. A Proposal that cannot be made: "빠진 내용이 있어요. 채팅으로 알려 주세요".
- **Differs from the wireframe.** The wireframes above show the chat of Iteration 3. The answer frame follows the agentic-map boards on the team's canvas.

#### UI-13 새내기 튜토리얼

Apart from the 내 정보 row below, the frames are in Flow 7 (section 7.2).

<table>
<tr>
<td align="center" valign="top"><b>Wireframe: 내 정보 row</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/requirements/ui-13-wireframe-my-info-row.png" width="200" alt="Wireframe: 내 정보 row"></td>
<td align="center" valign="top"><b>Built: the list</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-13-built-the-list.png" width="200" alt="Built: the list"></td>
<td align="center" valign="top"><b>Built: a guide on the map</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-13-built-a-guide-on-the-map.png" width="200" alt="Built: a guide on the map"></td>
</tr>
<tr>
<td align="center" valign="top"><b>Built: 새내기 튜토리얼 시작하기</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-13-built-start-tutorial.png" width="200" alt="Built: 새내기 튜토리얼 시작하기"><br>The button at the bottom left of the map, for a 26학번 User</td>
<td align="center" valign="top"></td>
<td align="center" valign="top"></td>
</tr>
</table>

- **Shows.** On the map, "새내기 튜토리얼 시작하기" at the bottom left while the tutorial is on and quests remain. It opens a list with five category tabs; each quest has its icon and "진행 중", "다음" or "완료", and the list has "튜토리얼 그만하기" and "닫기". Pressing a quest starts it and opens its guide on the map: the quest as steps, each with a pin, a few words, chips and "길찾기", and a panel with "다음 →", "✓ 완료" and "튜토리얼 목록으로". A quest without a guide shows a sheet with its text, "나중에" and "✓ 완료". In 내 정보, the row "새내기 튜토리얼" with its state.
- **The User can** open the list, start one or several quests, follow a guide step by step, ask for the way with "길찾기", complete a quest with "✓ 완료", ask SNU Now AI to book 관정도서관 (UI-14), stop the tutorial, and turn it on again in 내 정보 with the progress kept. Behaviour and messages: US-TUTOR-01 to 05.
- **Failure cases.** A change not saved: "지금은 바꿀 수 없어요. 잠시 후 다시 시도해 주세요". After the last quest, the list shows "n / n".
- **Differs from the wireframe.** The list and the guides follow the boards drawn for Iteration 4. The 관정 quest is completed with its button like the others (section 5.3).

#### UI-14 관정도서관

The chat's frames are in Flow 8 (section 7.2).

<table>
<tr>
<td align="center" valign="top"><b>Built: booking card</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-14-built-booking-card.png" width="200" alt="Built: booking card"></td>
<td align="center" valign="top"><b>Built: seat picture</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-14-built-seat-picture.png" width="200" alt="Built: seat picture"></td>
</tr>
<tr>
<td align="center" valign="top"><b>Built: a seat, before the login</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-14-built-a-seat-before-the-login.png" width="200" alt="Built: a seat, before the login"><br>공부할 자리: a seat in 7A, with 관정도서관 로그인이 필요해요</td>
<td align="center" valign="top"><b>Built: 관정도서관 로그인</b><br><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/requirements/ui-14-built-library-login.png" width="200" alt="Built: 관정도서관 로그인"><br>The school's login page, opened from the card's 로그인</td>
</tr>
</table>

- **Shows.** "관정도서관 로그인": the school's own login page, full screen, with ✕. In the chat:
   - a seat booking card ("관정관 7층 노트북존 · 7672번", "오늘 18:30–21:30") with "예약하기", "자리 선택하기", "닫기" and the library's rules. The time is a bar: each end is dragged in 30-minute steps, and a drag on the bar moves the whole time. "자리 선택하기" opens a picture of the room with every seat number, which zooms with two fingers or with 확대 and 축소; a seat is picked with "\<n>번 선택".
   - for a room, the free rooms, "사용 용도" and the 서약서 for a media room; with Friends, "동의 요청 보내기" (US-LIB-05).
   - the seats card with "자리 예약하기" (US-LIB-03) and, from "크게 보기", the larger "{space} 좌석 현황".
   - the done card (US-LIB-02) with 장소, 좌석, 시간, 예약 번호 and "좌석 현황 보기".
   - cancel and return cards, and 내 예약 with each booking's status (US-LIB-04).
- **The User can** log in or out in 내 정보, or from a card's "로그인"; book with "예약하기" or close the card with "닫기"; move the start and the end on the time bar; pick a seat on the room's picture; choose a room and a 사용 용도; send the consent request; cancel or return; and, as an invited Friend, agree in the dialog on their map (with fields to fill when their 학번 or 학적상 이름 is missing), decline or withdraw. A login takes effect at once, without a second press. Behaviour and messages: US-LIB-01 to 06.
- **Failure cases.** "도서관 서버에 연결하지 못했어요. 잠시 후 다시 해 주세요.". "예약하지 못했어요: {the library's message}", or "예약하지 못했어요" when the library gives none. "그 시간에 빈 자리가 없어요" with "좌석 현황 보기". For a group study room, "예약 시간이 지나 요청이 끝났어요". A request from an app older than 1.0.1 is answered with the reason.
- **Differs from the wireframe.** The large seat view draws each seat's number, and the seats card adds the hint "빈자리를 누르면 그 자리로 예약할 수 있어요". The login page, the group study room's consent and 내 예약 were added.
