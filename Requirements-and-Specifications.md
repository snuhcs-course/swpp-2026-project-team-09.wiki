# SNU Now: Requirements and Specifications

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026 · Version 2.0 (Iteration 2, 2026-10-22)

This page describes what SNU Now does and how it looks to its users, as built at the end of Iteration 2. From Iteration 2 it describes only what works end to end, in the app and on the servers. Features planned for later iterations are listed in [section 5.3](#53-planned-for-later-iterations). AI 매칭, frozen in Iteration 2, still shows in the 행사 tab (UI-05) and is described by no story.

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements): [terms and roles](#51-terms-and-roles), [user stories](#52-user-stories), [planned for later iterations](#53-planned-for-later-iterations)
6. [Non-functional Requirements](#6-non-functional-requirements)
7. [User Interface Requirements](#7-user-interface-requirements): [rules for every screen](#71-rules-for-every-screen), [screen flows](#72-screen-flows), [screens](#73-screens)

## 1. Document Revision History

| Version | Date | Key changes |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype. A Quest now carries recruiting (capacity, Join Policy, Boards) and a Party is the group sharing location now. Friends connect by Friend ID or Invite Link. One session per User, Onboarding and consent added. Competitive landscape checked again. Non-functional requirements carry the implemented values. UI requirements follow the wireframes, with screen flows and the built screens. |
| 2.0 | 2026-10-22 | **Retired:** the Meetup (a plan with a Friend is now a 비공개 파티). **Frozen:** AI 매칭, which stays in the app but is no longer developed and has no story. **Implemented:** the SNU Now AI assistant, a timetable read from a screenshot on the phone, timetable versions, a party's steps (일정) and waiting invitations, the 파티 tab, form and room redrawn after the wireframes, 내 정보 with the week grid. **DevOps:** the real servers run end to end, the Dev Server deploys `development` by itself once its server checks pass, Production runs on Amazon EKS in AWS and is deployed by per-server Release tags. **Document:** only what works end to end, gatherings called parties and the to-do list Quests, Iteration 2 values in the non-functional requirements with unmeasured targets kept for Iteration 3, requirements for the assistant and the on-device timetable reading, screens as built in Iteration 2. |

## 2. Project Abstract

SNU Now is a social map of Seoul National University's Gwanak campus for its students. A student signs in with an SNU Google account and sees the campus as a map with their friends' locations, events checked by an Administrator, the places of today's classes, cafeteria menus and the shuttle on its route. A student who wants company for an event joins or opens a party (파티) for it, on a Board or among invited Friends. About to meet, any member activates the party (활성 파티), and those who accept see each other on the map until they part. Friends connect by a Friend ID or a one-time Invite Link and plan together in a private party (비공개 파티) with a place and a time. Location Sharing is off until the User turns it on, stops the moment it is switched off, never shows anyone outside the campus and keeps no history. An AI assistant, "SNU Now AI", answers about menus, the shuttle, events and recruiting parties and sets up a party from one sentence, and a screenshot of a timetable becomes classes, read on the phone. SNU Now is an Android and iOS app with a web admin site.

## 3. Customer

**General audience.** Students of SNU's Gwanak campus who have an SNU Google account and a smartphone. They move between buildings on a hillside campus all day, and today they piece together timetables, events, menus and the shuttle from separate services.

**Specific customer types.**

| Customer type | Situation | What SNU Now gives them |
|---|---|---|
| A student who wants company for a campus event | Sees an event in the 행사 tab and does not want to go alone. | The parties already going, or the option to open one and recruit on a Board. On the day the active party shows the members on the map, so that they find one another. |
| Two friends with a gap between classes | Both are free for an hour somewhere on campus and would otherwise message "어디야?". | Each other's location on the map with the walking minutes, and a private party with a place and a time that both are in once it is accepted. |
| A student deciding where to eat or whether to wait for the shuttle | Close to lunchtime, near a shuttle stop. | Today's menus by restaurant with prices, the restaurants pinned on the map, and the shuttle's stops, route and vehicles, or the notice that it is not running. Or one question to SNU Now AI. |

Administrators are team members who use a separate admin site to check collected events before students see them. Event organizers are a future customer.

## 4. Competitive Landscape

The competitors were checked against their store pages, help pages and public code on 2026-10-08.

- **Live-location sharing:** Apple Find My, Google Maps, KakaoMap 친구 위치. Friends' positions anywhere, always on or for a set time.
- **Social maps:** Bump (formerly Zenly), whoo. Friends' live positions with a history of the places they visited.
- **Campus apps:** Campify (Canada, 2025) shows friends' presence on campus and reads a timetable from a screenshot, without a map. 에브리타임 and SNUTT offer timetables and boards.
- **SNU services:** 행샤 lists events read from notices, 서울대 캠퍼스 맵 shows buildings and a shuttle tab, and Siksha shows cafeteria menus.

O = offered, △ = partly, X = not offered.

| Feature | Find My / KakaoMap | Bump / whoo | Campify | 에브리타임 / SNUTT | 행샤 | 캠퍼스 맵 / Siksha | SNU Now |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Friends' live location on a map | O | O | X | X | X | X | **O** |
| Location shared only on campus, with no history | X | X | △ | X | X | X | **O** |
| Location shared within a group meeting now, Friends or not | △ | X | X | X | X | X | **O** |
| Campus events in a list and on the map | X | X | △ | △ | △ | △ | **O** |
| Finding companions for an event, recruiting on a Board | X | X | X | X | X | X | **O** |
| Today's classes shown with their place | X | X | △ | O | △ | X | **O** |
| Proposing a meeting with a place and a time | X | X | △ | X | X | X | **O** |
| Cafeteria menus / shuttle vehicles on the map | X | X | X | △ | X | O / △ | **O** |

**How SNU Now differs.**

1. **One chat for what the app does.** With the AI assistant, "SNU Now AI", a User asks in their own words instead of finding the screen: where to eat today, where the shuttle is, which events and recruiting parties suit them, or "내일 점심 비공개로 민수랑 밥". It answers from the collected data, shows the events and parties as the app's own cards and the restaurants or the shuttle on the map, and sets up the party with the right Friend, place and event, which the User confirms with one press.
2. **From an event, to the people going, to the place where they meet.** No competitor takes a student from an event to companions and then shows the group converging on the map.
3. **Location that is deliberate, short and bound to the campus.** Sharing is off by default, has a switch for each friendship and each active party, is hidden outside the campus, and keeps only the latest position for ten minutes. Bump and whoo keep a history, and Find My shares anywhere.
4. **One map for people, events and campus services**, where a student uses four apps today.

Iteration 2 added AI where it saves the most effort: the assistant above, and a timetable screenshot read on the phone (Design Documentation). A meeting proposed from the members' free time and walking times remains planned (section 5.3).

## 5. Functional Requirements

### 5.1 Terms and roles

The stories use the project's terms, written with a capital letter where they name a role or a record. The screens are in Korean, and some words on screen differ from the terms. A gathering of people is a **party**; the members of a party who share their locations now are its **active party**; a **Quest** is only an item of the User's to-do list.

| Term | On screen | Meaning |
|---|---|---|
| User | | A student signed in with an SNU Google account. A and B in the scenarios are any two Users. |
| Session | | The app signed in on one phone for a User. A User has at most one: signing in on another phone ends it. |
| Friend | 친구 | Two Users connected by an accepted Friend Request, an accepted Invite Link or an Administrator. Friendship is always mutual. |
| Friend ID | 친구 ID | The 8-character code by which others name a User when they send a Friend Request. Each User has one. |
| Friend Request | 친구 요청 | A request to become Friends, sent to the holder of a Friend ID, who accepts or declines it. |
| Invite Link | 초대 링크 | A one-time link a User sends so that whoever opens and accepts it becomes their Friend. It works for 24 hours. |
| Global Event | 행사 | An activity with a time and a place, published to every User by an Administrator. |
| Draft | | A Global Event that was collected or entered and is not yet published. Users never see it. |
| party | 파티 | A gathering of Users around an activity: a title, a time, a place, a capacity of 1 to 8 (4 unless set), a Leader and a Join Policy. An open or approval party is a "공개 파티", recruited on a Board; a private party is a "비공개 파티". |
| member | 멤버 | A User who belongs to a party. |
| Leader | 파티장 | The member of a party who holds authority over its settings and over who enters it. |
| step | 일정 | One step of a party, such as attending the event or going to a café afterwards, with its time and place. Each member marks it done for themselves. |
| Join Policy | 바로 참여, 승인 후 참여, 비공개 | How Users enter a party: open (at once), approval (the Leader accepts) or private (by the Leader's invitation only). |
| Board | 게시판 | One of four lists where open and approval parties recruit: 식사, 진로, 취미, 공연. |
| active party | 활성 파티, 활성화 | The members of one party who are together now and share their locations. It is activated by hand, and a User is in at most one. |
| Quest | 퀘스트 | An item of the User's to-do list, at the top right of the map and in 내 퀘스트: each party with a time, and each class of the User's timetable ("강의"). |
| Location Sharing | 위치 공유 | Mutual visibility on the map within one friendship or one active party, each with its own switch. |
| Master Switch | 친구와 위치 공유 | A User's single switch that turns all of their Location Sharing on or off. |
| Campus Boundary | | The outline of the campus plus 10 m. Outside it a User is hidden. |
| Place | 장소 | A building or a named spot on the campus, such as 제1공학관 (301동). A User picks one from the list of Places. |
| Timetable version | 시간표 | One of up to 10 timetables a User keeps on the phone; the current one is the User's timetable. |
| Assistant | SNU Now AI | The AI a User chats with from the map's input bar. It answers about campus services, finds Global Events and recruiting parties, and makes Proposals. |
| Proposal | | A party the Assistant filled in from what a User wrote, shown for the User to make or to edit first. Nothing exists until the User makes it. |

Each story has the form "As a (role), I want (capability), so that (benefit)". Its acceptance criteria are numbered scenarios in Given, When, Then form, marked **Positive** (the expected path) or **Negative** (a refusal or an edge). The roles are SNU student (a User), Leader, member of a party or of its active party, and Administrator (a team member who publishes events on the admin site).

| Epic | Stories | State at the end of Iteration 2 |
|---|---|---|
| 1. Sign-in | US-AUTH-01, 02 | Built |
| 2. Map and Location Sharing | US-LOC-01 to 04 | Built |
| 3. Global Events | US-EVENT-01 | Built |
| 4. Parties ("파티") | US-QUEST-01 to 04 | Built |
| 6. Active party ("활성 파티") | US-PARTY-01, 02 | Built |
| 7. Friends | US-FRIEND-01, 02 | Built |
| 8. Timetable and campus services | US-CLASS-01 to 03, US-DINING-01, US-SHUTTLE-01 | Built |
| 9. Administration | US-ADMIN-01 | Built |
| 10. AI Assistant | US-AI-01 to 03 | Built |

The three demo flows (from an event to companions, Friends, campus services) run automatically against the built servers on every change. The key stories for the user acceptance test are chosen by the end of Iteration 3.

### 5.2 User stories

#### Epic 1. Sign-in

##### US-AUTH-01 · Sign in with an SNU account

As an **SNU student**, I want to sign in with my SNU Google account, so that I need no extra password and only SNU students are in the app.

1. **First sign-in** (Positive)
   - **Given** a student opens the app for the first time
   - **When** they tap "서울대 계정으로 로그인", choose their SNU account and tap "동의하고 시작" on the consent screen (the legal texts are being written)
   - **Then** 프로필 만들기 opens with the name from Google. After they enter a department and tap "저장하고 시작하기", the map opens. Later starts open the map directly.
2. **An account outside SNU** (Negative)
   - **Given** a Google account outside the `snu.ac.kr` domain
   - **When** its owner tries to sign in
   - **Then** sign-in is refused with "로그인하지 못했어요" and "@snu.ac.kr 계정만 가능해요".

##### US-AUTH-02 · One phone at a time

As an **SNU student**, I want my account signed in on one phone at a time, so that nobody shares my location from a phone I no longer hold.

1. **A second phone** (Positive)
   - **Given** A is signed in on phone 1 with Location Sharing on
   - **When** A signs in on phone 2
   - **Then** phone 1 is signed out at once with "다른 기기에서 로그인했어요" and sends no more positions.
2. **Signing out** (Positive)
   - **Given** Friend B sees A's Avatar
   - **When** A taps "로그아웃" and confirms
   - **Then** A's Avatar disappears from B's map and A's position is removed.

#### Epic 2. Map and Location Sharing

##### US-LOC-01 · Sharing is off until I turn it on

As an **SNU student**, I want the campus map to show my own Avatar, and one switch, "친구와 위치 공유" under 내 정보 › 위치 공유, that is off until I turn it on, so that my location is never shared without my decision.

1. **A new User shares nothing** (Negative)
   - **Given** a new User who has not touched the switch
   - **When** they walk across campus with the app open
   - **Then** no position is sent and nobody sees them. The map itself works.
2. **Switching off** (Positive)
   - **Given** A shares with Friend B on campus
   - **When** A turns the switch off
   - **Then** A's Avatar disappears from B's map at once, and A no longer sees anyone.

##### US-LOC-02 · Hidden off campus, a switch for each relationship

As an **SNU student**, I want to be hidden outside the Campus Boundary and to have a separate switch for each Friend and for my active party, so that my life off campus stays private and I can stop sharing with one person only.

1. **Leaving the campus** (Negative)
   - **Given** A shares with Friend B
   - **When** A walks out of the Campus Boundary
   - **Then** A's Avatar disappears from B's map. A's map says "캠퍼스 밖에 있어요", and 내 정보 › 위치 공유 says "캠퍼스 밖이라 위치가 공유되지 않아요". B is not told why A is gone.
2. **One switch off, another on** (Positive)
   - **Given** A and B are Friends and in the same active party, with every switch on
   - **When** A turns "B님과 위치 공유" off in 친구 관리
   - **Then** they still see each other through the active party.

##### US-LOC-03 · Avatars that move, and say when they are old

As an **SNU student**, I want the Avatars of my Friends and of my active party's members to move in near real time and to be marked when old, so that I can find them and know when a position may be wrong.

1. **A Friend walks** (Positive)
   - **Given** A and B share their locations
   - **When** B walks across campus
   - **Then** B's Avatar glides to each new position on A's map within seconds.
2. **A phone stops reporting** (Negative)
   - **Given** B's phone has stopped reporting
   - **When** 2 minutes pass
   - **Then** B's Avatar is dimmed and labelled "N분 전". After 10 minutes it is removed.

##### US-LOC-04 · Sharing while the phone is locked

As an **SNU student** on Android, I want my position to keep updating while my phone is locked, under a notification I can always see, so that my companions can find me and I know that sharing is on.

1. **Locked phone** (Positive)
   - **Given** sharing and "백그라운드에서도 공유" are on, and location is allowed all the time ("항상 허용")
   - **When** the User locks the phone and walks
   - **Then** a permanent notification is shown ("앱을 열어 내 정보에서 끌 수 있어요") and a position is sent every 30 seconds.
2. **Permission only while in use** (Negative)
   - **Given** location is allowed only while the app is in use
   - **When** the User turns "백그라운드에서도 공유" on
   - **Then** a dialog explains that "항상 허용" is needed before the system's permission screen opens. Without it nothing is sent in the background, and "위치 권한을 '항상 허용'해야 백그라운드에서 공유할 수 있어요" is shown.

#### Epic 3. Global Events

##### US-EVENT-01 · Events in a list and on the map

As an **SNU student**, I want published Global Events in a list with filters and as pins on the map, so that I see what is happening on campus and where.

1. **A published event** (Positive)
   - **Given** an Administrator has published an event with a position on campus
   - **When** the User opens the 행사 tab or taps the event's pin
   - **Then** the 행사 tab shows its title, time, place and "같이 갈 파티 N개", with "파티 찾기/모집"; the pin's card offers "같이 갈 사람 찾기".
2. **Not published, or over** (Negative)
   - **Given** an event that is still a Draft, or has ended
   - **When** the User opens the 행사 tab
   - **Then** it is not listed.

#### Epic 4. Parties ("파티")

##### US-QUEST-01 · Go to an event with others

As an **SNU student**, I want to see the parties already going to an event and join one, or open a party of my own, so that I do not go alone.

1. **Joining a party that is going** (Positive)
   - **Given** two parties are recruiting for an event
   - **When** the User taps "파티 찾기/모집"
   - **Then** a sheet, "모집 중인 파티 2", lists both with places taken ("3/6명") and title. A row opens the party's post (or its room, for a party the User is in). On the post, "참여하기" on an open party makes the User a member at once after the confirmation sheet; "참여 신청" on an approval party waits for the Leader.
2. **Already going** (Negative)
   - **Given** the User is already in a party for that event
   - **When** they tap "파티 모집"
   - **Then** no second party is created. They are taken to their party's room with "이 행사에 함께 가는 파티가 이미 있어요".

##### US-QUEST-02 · Create a party and recruit on a Board

As an **SNU student**, I want to create a party with a title, time, place, capacity and Join Policy, open to all on a Board (공개 파티) or private among invited Friends (비공개 파티), so that I find people to do something with.

1. **Posting a party** (Positive)
   - **Given** a User fills in 파티 만들기 as 공개, with a description, the Board 식사 and "바로 참여"
   - **When** they tap "파티 올리기"
   - **Then** "파티를 올렸어요" is shown, and the party is listed first on that Board (newest first) and under 내 파티. Made as 비공개 instead, it is on no Board and only the invited Friends receive an invitation ("비공개 파티를 만들었어요 · n명에게 초대 요청").
2. **The last place** (Negative)
   - **Given** a party with one free place
   - **When** two Users tap "참여하기" at the same moment
   - **Then** one enters and the other is refused with the reason. A party never exceeds its capacity.

##### US-QUEST-03 · Run a party

As a **Leader**, I want to accept or decline join requests, invite Friends and see who has not answered, plan the party's steps, hand the role over and end the party, so that I decide who joins and the party ends when it is no longer needed.

1. **Accepting a request** (Positive)
   - **Given** B asked to join A's approval party
   - **When** Leader A taps "수락" in the party's room
   - **Then** B is a member, and every member's room shows B without refreshing.
2. **Ending the party** (Positive)
   - **Given** B has the room of A's party open
   - **When** Leader A confirms "파티 없애기"
   - **Then** the party and its post disappear, and B's room closes with "파티에서 빠졌어요". If the Leader only leaves, the member who joined earliest becomes Leader.
3. **The plan** (Positive)
   - **Given** A leads a party
   - **When** A adds a step under 일정 with a time and a place
   - **Then** every member sees it in the room's 일정 and marks it "완료로 표시" for themselves, and the party is listed as a Quest with its next time in the map's 퀘스트 list and in 내 정보 › 내 퀘스트.
4. **A Friend who has not answered** (Negative)
   - **Given** A invited Friend B, who has not answered
   - **When** A opens the room
   - **Then** B is listed under "초대 중" as "응답 대기" with "초대 취소". After A cancels, B's "수락" is refused with "이미 끝난 초대예요".

##### US-QUEST-04 · A private party with a Friend

As an **SNU student**, I want to plan something with a Friend from their card on the map, with a title, a place and a time, so that we agree where and when to meet the same way as with anyone.

1. **Accepted** (Positive)
   - **Given** A taps "파티 만들기" on B's card on the map, or "B님과 파티 만들기" in the Friend panel, and the form opens as 비공개 with B invited
   - **When** A fills in a title, a time and a place and taps "파티 만들기", and B taps "수락" under 파티 › 초대 ("A님이 비공개 파티에 초대했어요")
   - **Then** A and B are the members of one private party led by A, shown under 내 파티 and on the map. No active party is started yet.
2. **Cancelled** (Negative)
   - **Given** A invited B to a private party
   - **When** A taps "초대 취소" before B answers, and B then taps "수락"
   - **Then** B is told "이미 끝난 초대예요". A sent invitation shows only "응답 대기" until it is answered.

#### Epic 6. Active party ("활성 파티")

##### US-PARTY-01 · Activate the party

As a **member of a party**, I want to activate it when we are about to meet, or to accept or decline an activation that another member started, so that the members who accept see each other on the map.

1. **Activating and joining** (Positive)
   - **Given** a party of A, B and C with no active party running
   - **When** A taps "파티 활성화" and confirms, and B taps "참여" on the notice "{name}님이 파티를 활성화했어요"
   - **Then** A and B see each other's Avatars whether or not they are Friends, and A's map shows the button "활성 파티" with "1명 공유 중" (the others who share, the User left out). C, who has not answered, shares nothing.
2. **Already in another active party** (Negative)
   - **Given** B is in the active party of another party
   - **When** B taps "참여"
   - **Then** B is asked to leave the current one first ("나가고 참여"). A User is never in two active parties.

##### US-PARTY-02 · Pause, leave or end the active party

As a **member of an active party**, I want to pause my sharing, leave the active party, or end it as its Leader, so that I can go my own way and stop sharing at once.

1. **Leaving** (Positive)
   - **Given** A and B are in the same active party and not Friends
   - **When** A turns "내 위치 공유" off, or confirms "활성화에서 나가기"
   - **Then** A's Avatar disappears from B's map at once, and A stays a member of the party.
2. **Ending** (Positive)
   - **Given** a running active party
   - **When** its Leader confirms "활성화 끄기"
   - **Then** sharing through the active party stops for every member. The party and its post remain.

#### Epic 7. Friends

##### US-FRIEND-01 · Add a Friend by ID or by link

As an **SNU student**, I want to add a Friend by their Friend ID or by a one-time Invite Link, so that we connect the way we already talk and both agree to it.

1. **By Friend ID** (Positive)
   - **Given** A types B's 8-character Friend ID in 친구 추가 and taps "찾기", then "추가"
   - **When** B taps "수락" under 친구 요청
   - **Then** A and B are Friends ("{name}님과 친구가 됐어요").
2. **By Invite Link** (Positive)
   - **Given** A taps "초대 링크 보내기" and sends the link through a messenger
   - **When** B opens it, reads A's name and the notice that accepting shows each other's location, and taps "수락"
   - **Then** they are Friends.
3. **A link that no longer works** (Negative)
   - **Given** an Invite Link that was already used, or is older than 24 hours
   - **When** someone opens it
   - **Then** it is refused with its reason, such as "이미 사용된 초대 링크예요" or "기간이 지난 초대 링크예요".

##### US-FRIEND-02 · See and manage Friends

As an **SNU student**, I want my Friends in a list with a sharing switch each, and a way to end a friendship, so that I know whom I share with and can stop for good.

1. **The Friend list** (Positive)
   - **Given** A opens the Friend panel on the map
   - **When** the list loads
   - **Then** the panel lists A's Friends with a search, says "친구 N명과 위치 공유 중", and marks a Friend who cannot be seen "위치 꺼짐". Tapping a visible Friend moves the map to them.
2. **Ending a friendship** (Positive)
   - **Given** A and B are Friends
   - **When** A taps B in 친구 관리, then "친구 끊기", and confirms
   - **Then** the friendship ends for both at once, they disappear from each other's maps, and party invitations between them still waiting for an answer are cancelled.

#### Epic 8. Timetable and campus services

##### US-CLASS-01 · My classes, and the way there

As an **SNU student**, I want to enter my classes with their times, buildings and rooms, and to see the walking route to where I am going, so that today's classes appear in my list and I know how to get there.

1. **Adding a class** (Positive)
   - **Given** a User adds a class with weekdays, a start and end time, a building from the Place list and a room
   - **When** they save
   - **Then** on each of those weekdays it appears as a Quest in the 퀘스트 list on the map: "강의", "다음 강의 · N분 후" for the next one, or "강의 · 수업 중" while it runs.
2. **Overlap** (Negative)
   - **Given** the User has a class on Monday at 14:00
   - **When** they save another class that overlaps it
   - **Then** it is saved with the warning "{course} ({times})와 시간이 겹쳐요".
3. **The route** (Positive)
   - **Given** a User on campus
   - **When** they tap "길찾기" on a private party's card
   - **Then** the walking route to its place is drawn. If no route exists, "길을 찾지 못했어요".

##### US-CLASS-02 · A timetable from a screenshot

As an **SNU student**, I want to import my timetable from a screenshot, so that I do not type every class.

1. **A screenshot read** (Positive)
   - **Given** a screenshot of an SNUTT or 에브리타임 timetable in the phone's album, light or dark
   - **When** the User taps "이미지로 불러오기" in 내 정보 and picks it
   - **Then** the classes are read on the phone, with their buildings linked to Places, and become a new timetable version, which is made current. The image never leaves the phone.
2. **What could not be read** (Negative)
   - **Given** a screenshot with more than 15 classes, or with blocks the phone cannot read
   - **When** it is imported
   - **Then** at most 15 classes are kept and the message says so ("18개 중 15개만 넣었어요", "N개는 넣지 못했어요"). A picture with no timetable: "시간표를 찾지 못했어요".

##### US-CLASS-03 · Timetable versions

As an **SNU student**, I want to keep several timetables and switch between them, so that I can try a plan without losing the one I use.

1. **A second version** (Positive)
   - **Given** a User with one timetable
   - **When** they choose "지금 시간표 복제" or "빈 시간표 추가" in the 시간표 card's version menu, and then switch back and forth
   - **Then** the week grid and the classes on the map follow the version chosen. Versions can be renamed ("이름 바꾸기") and deleted ("이 시간표 삭제").
2. **The limits** (Negative)
   - **Given** a User with 10 versions
   - **When** they add or import another
   - **Then** it is refused with "시간표는 10개까지 저장할 수 있어요". Versions are kept on the phone; the server keeps only the current one, and a current timetable changed on another phone comes back as "다른 기기에서 바꾼 시간표".

##### US-DINING-01 · Today's menus

As an **SNU student**, I want the restaurants serving today pinned on the map and their menus by day and meal with prices, so that I can choose where to eat.

1. **A restaurant's menu** (Positive)
   - **Given** today's menus have been collected
   - **When** the User turns the "식당" layer on and taps a pin's "메뉴 보기"
   - **Then** the menu panel opens at that restaurant and the meal served next, with prices and the time the menus were collected.
2. **No menu** (Negative)
   - **Given** no menu was posted for the chosen day
   - **When** the User opens that day
   - **Then** the panel says "이날 올라온 메뉴가 없어요".

##### US-SHUTTLE-01 · The shuttle on the map

As an **SNU student**, I want the shuttle's stops, route and vehicles on the map, and to be told when it is not running, so that I know where to wait and do not wait for nothing.

1. **In service** (Positive)
   - **Given** a weekday between 08:00 and 21:00
   - **When** the User turns "셔틀버스" on
   - **Then** the stops, the route line and the vehicles appear, and a vehicle glides on as its position arrives every 15 seconds.
2. **Out of service** (Negative)
   - **Given** a weekend, or a time outside 08:00 to 21:00
   - **When** the User turns "셔틀버스" on
   - **Then** "지금은 셔틀버스가 운행하지 않아요" is shown with the service hours.

#### Epic 9. Administration

##### US-ADMIN-01 · Check, publish and maintain events

As an **Administrator**, I want to check each collected Draft against its source, complete its time and position, publish or discard it, enter an event by hand, and change or cancel it later, so that nothing reaches students unchecked and they always see the current time and place.

1. **Publishing** (Positive)
   - **Given** a Draft with a title, a start time and a position inside the campus
   - **When** a signed-in Administrator publishes it
   - **Then** it becomes a Global Event that Users see without restarting the app: the server tells every connected app, which fetches the events again.
2. **An incomplete Draft** (Negative)
   - **Given** a Draft without a start time or a position
   - **When** the Administrator tries to publish it
   - **Then** publishing is refused and the missing items are named.
3. **Changing a published event** (Positive)
   - **Given** Users are in parties for a published event
   - **When** the Administrator changes its time, or cancels it
   - **Then** the Users' lists and parties show the new time. A cancelled event disappears from the map.

#### Epic 10. AI Assistant

##### US-AI-01 · Ask about campus services

As an **SNU student**, I want to ask in my own words about today's menus or the shuttle, so that I get an answer without knowing which screen holds it.

1. **Menus** (Positive)
   - **Given** today's menus have been collected
   - **When** the User taps the map's input bar ("무엇이든 부탁해 보세요") and asks "오늘 점심 학식 뭐야?"
   - **Then** the "SNU Now AI" sheet answers from the collected menus with the time they were collected, and "지도에서 식당 보기" closes the sheet and turns the 식당 layer on. The shuttle works the same way, with "지도에서 셔틀 보기".
2. **Nothing collected, or the limit reached** (Negative)
   - **Given** no menu for the day asked, or a User who sent 50 messages today
   - **When** the User asks
   - **Then** the Assistant says plainly that there is no menu, never inventing one; over the daily limit it answers "오늘은 여기까지 답할 수 있어요. 내일 다시 물어봐 주세요" without calling the model. A failed answer shows "지금은 답할 수 없어요. 잠시 후 다시 시도해 주세요" with "다시 시도".

##### US-AI-02 · Find events and recruiting parties

As an **SNU student**, I want to describe what I am looking for and get matching Global Events and recruiting parties, so that I do not scroll every list and Board.

1. **Results found** (Positive)
   - **Given** published events and recruiting parties
   - **When** the User asks "이번 주 공연 있어?" or "오늘 저녁 같이 운동할 파티"
   - **Then** the answer shows them as the 행사 tab's and the Boards' own cards. An event card opens the 행사 tab at that event, a party card opens its post, and their buttons work as they do there.
2. **Nothing fits** (Negative)
   - **Given** no published event or recruiting party fits
   - **When** the User asks
   - **Then** the Assistant says so. A private party, a Draft or a cancelled event is never shown.

##### US-AI-03 · A party from one sentence

As an **SNU student**, I want to describe a party in a sentence and get it filled in, so that I do not fill in the form field by field.

1. **A Proposal made** (Positive)
   - **Given** the User has one Friend named 민수
   - **When** they write "내일 점심 비공개로 민수랑 밥"
   - **Then** a Proposal card shows the title, 비공개, tomorrow 12:00, the place and 민수 invited, with "만들기" and "수정". Nothing exists until "만들기", which makes the party as the form does; "수정" opens 파티 만들기 filled in.
2. **A name that is not clear** (Negative)
   - **Given** two Friends whose names fit the words, or none
   - **When** the User names them
   - **Then** the Assistant asks which one, or says that no Friend has that name. Only the User's Friends can be invited; a Place or an event named ambiguously is asked back the same way.

### 5.3 Planned for later iterations

The Iteration 1 review (2026-10-07) asked for more technical depth in one main feature, ideally solved with AI, and a clearer story about Friends. Iteration 2 answered it with the Assistant (Epic 10) and the on-device timetable reading (US-CLASS-02), and a plan with a Friend became a private party. What remains is planned below; iteration numbers follow the current schedule and may change.

| Planned | What it adds | Iteration |
|---|---|---|
| Reading notices with AI | A university notice becomes an event with its time and Place. The accuracy is measured on a labelled set. | 3 or later |
| A meeting proposed for the party | From the members' free time and positions the app proposes a place and a time that every member can reach before their next class, with walking times that know the campus's slopes. | 3 or later |
| Notifications | Push notifications for invitations, join requests and activations. | 3 or later |
| Private Events, Private Zones, blocking | Events only the User sees, areas where the User is hidden, and blocking a User. | 3 or later |
| Organizer accounts, study spaces | Organizers publishing their own events, and study spaces as a layer on the map. | 3 or later |

## 6. Non-functional Requirements

Values without a mark are implemented. *Target* marks a value that is stated and not yet measured on phones; it is to be measured in Iteration 3.

| Requirement | What must hold | How it is checked |
|---|---|---|
| **NFR-01** Location freshness | A position is reported at most every 5 seconds while the app is open and every 30 seconds while the phone is locked. An Avatar older than 2 minutes is dimmed, and it is removed at 10 minutes. Reports with the phone locked are sent on Android. | Server receipt times on a 5-minute walk, then 10 minutes locked. |
| **NFR-02** Response latency | A reported position appears on a viewer's map within 2 seconds. The map is shown within 3 seconds of opening the app. *Target.* *Not measured yet; to be measured in Iteration 3.* | Two phones filmed over 20 reports; at least 19 within the limit. |
| **NFR-03** Scalability | With 10 Users sharing at once, NFR-02 still holds. *Target.* *Not measured yet; to be measured in Iteration 3.* | Simulated Users (Iteration 3). |
| **NFR-04** Privacy: stopping | Turning a switch off, leaving an active party, ending a friendship or signing out removes the Avatar from every viewer at once (*target:* within 2 seconds). *The 2 seconds are not measured yet; to be measured in Iteration 3.* | Filmed on two phones, 10 trials. |
| **NFR-05** Privacy: no history, campus only | Only the latest position of a User is kept, for 10 minutes; no movement history exists. A position outside the Campus Boundary is never kept or delivered. The server also refuses a position measured more than 60 seconds ago, more than 10 seconds ahead, or with an accuracy radius over 100 m. | Stored data inspected after a walk; an automated test in which deliveries from outside must be 0. |
| **NFR-06** Privacy: consent | The Master Switch is off for a new User, so nothing is shared until the User turns it on; behind it each friendship's switch and the active party's "내 위치 공유" start on. The terms and each location permission are explained before they are asked; the consent is kept on the phone and asked once on each phone. Joining a party and activating it say that members will share location. | A new account carried across campus must cause no report. |
| **NFR-07** Security | Only `snu.ac.kr` Google accounts can sign in, verified on the server. A User has one session; signing in on another phone ends the earlier one. An Invite Link works once and for 24 hours. An access token lasts 1 hour and a refresh token 30 days; an Administrator's session lasts 8 hours. There is no general rate limit; only the Assistant has a daily limit (NFR-12). | Automated tests of refusal, session replacement and link reuse. |
| **NFR-08** Consistency | A party never exceeds its capacity (1 to 8). A User is never in two active parties. A repeated request is carried out once: a request repeated with the same `Idempotency-Key` within 24 hours gets the first answer. On the admin site a save never overwrites another Administrator's newer change. | Automated tests with simultaneous attempts. |
| **NFR-09** Reliability | After a lost connection the app shows the current state within 5 seconds of reconnecting (*target*). *Revised design: when its connection to the server returns, the app fetches everything on screen again, and every change on the server (parties, active parties, Friends, Global Events) tells the connected apps to fetch again. The 5 seconds are not promised, because the time depends on the phone's network; the refetch is what makes the state current, and its time is to be measured in Iteration 3.* A failed Collection keeps the data collected before. | Flight mode for 1 minute, timed; the admin site's Collection page. |
| **NFR-10** Data freshness | Menus are collected at 05:00 and 10:00, events at 00:00, 06:00, 12:00 and 18:00, shuttle stops daily at 07:00, and shuttle vehicles every 15 seconds on weekdays from 08:00 to 21:00. | The admin site's Collection page over one day. |
| **NFR-11** Usability and platform | The app runs on Android and iOS. Every label and message of the app is in Korean, and every refusal says why. The admin site is in English, since only team members operate it, except "친구 맺기" and "친구 끊기". | Screens read through against section 7. |
| **NFR-12** Assistant: cost and privacy | A User sends at most 50 messages a day, counted again from midnight in Korea. Per message the model takes at most 8 steps and 30 seconds, and writes at most 1000 tokens per call. Only the latest 20 messages are sent. Messages go to the model through OpenRouter, which the empty chat says ("대화 내용은 AI 제공자에게 전송돼요"); conversations are not stored on the server, and Friends' locations are never sent. The accuracy thresholds are to be set in the [Testing Documentation](Testing-Documentation) in Iteration 3, with the AI metric. | Automated tests of the limits with a scripted model; the AI metric (Iteration 3). |
| **NFR-13** Timetable reading on the phone | A timetable image is read on the phone and never leaves it. On the four reference screenshots, 48 of 50 class times are read and no building is linked wrongly. One import adds at most 15 classes. | Automated test over the saved readings of the four screenshots. |

## 7. User Interface Requirements

The wireframes cover the whole app and were drawn before implementation. Section 7.2 shows how the screens follow one another, and section 7.3 describes each screen next to the screen as built (captured on an Android emulator with sample data). The pictures are from Iteration 1; where a screen changed in Iteration 2, the text describes the screen as it is now.

### 7.1 Rules for every screen

- **The map is the main screen.** It fills the screen above the bottom tab bar, which has five places: 지도, 파티, a middle + (올리기, which answers "준비 중이에요"), 행사 and 내 정보. The map is limited to the campus. Lists, panels and cards open over the map. The back button closes the topmost one, and on another tab it returns to the map.
- **Every refusal says why.** An input that is not allowed keeps the User on the screen and shows the reason in Korean. A button whose form is incomplete stays disabled. A control that is not built yet answers "준비 중이에요".
- **Sharing and leaving are confirmed first.** Joining a party, starting or leaving an activation, ending a friendship and signing out each ask in a sheet before anything happens.
- **Loading, empty and error states look the same everywhere:** a spinner, the screen's own empty sentence, or "불러오지 못했어요" with "다시 시도".
- **A lost connection keeps what the screen showed.** The app fetches the current state by itself when the connection returns. A session that cannot be renewed, or was replaced on another phone, leads to Sign-in.

| Refused sign-in | A list that failed to load | An empty list | A warning in a form |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-login-refused.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-error-state.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-quests-empty.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-timetable-overlap.png) |

### 7.2 Screen flows

Each flow is a row of wireframes. An arrow carries the User's input that leads to the next screen. Under a screen, a red note is a failure case, where the User stays on the screen and reads the reason, and a grey note is another way on. A and B are two Users.

**Flow 1. Entering the app** (US-AUTH-01)<br>
![Flow 1: Sign-in, consent, profile, map](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/flow-1-entering.png)

**Flow 2. From an event to companions on the map** (US-EVENT-01, US-QUEST-01, US-PARTY-01)<br>
![Flow 2: 행사 tab, recruiting post, party room, map with members](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/flow-2-event-to-party.png)

**Flow 3. Friends and a private party** (US-FRIEND-01, US-QUEST-04). *The picture still shows Iteration 1's Meetup form; the Friend's "파티 만들기" now opens 파티 만들기 as 비공개 (UI-07).*<br>
![Flow 3: 친구 추가, Invite Link, 파티 만들기, 초대](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/flow-3-friends-meetup.png)

**Flow 4. Campus services** (US-DINING-01, US-SHUTTLE-01)<br>
![Flow 4: map, 편의기능 tiles, restaurant pins, 메뉴 panel](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/flow-4-campus-services.png)

**Flow 5. Timetable** (US-CLASS-01 to 03)<br>
![Flow 5: 내 정보, 시간표, class form, Place picker](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/flow-5-timetable.png)

### 7.3 Screens

#### UI-01 Sign-in and Onboarding

| Wireframe | Built | Wireframe | Built |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-sign-in.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-login.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-onboarding.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-onboarding-filled.png) |

- **Shows.** One round button, "서울대 계정으로 로그인 · @snu.ac.kr", and a character pointing at it. The character is a placeholder until the app's mascot is drawn. After the first sign-in, the consent screen ("약관에 동의해 주세요", with 이용약관, 개인정보 처리방침 and 위치정보 이용약관, whose texts are being written), then 프로필 만들기 with the name from Google, a department search, 학번 and 관심사 chips.
- **The User can** tap the button (the phone's account sheet opens), tap "동의하고 시작", enter a name and a department, add up to 20 interests, and tap "저장하고 시작하기".
- **Failure cases.** "로그인하지 못했어요" with "@snu.ac.kr 계정만 가능해요", and "다른 서울대 계정으로 로그인". A department that is not in the list: "결과 없음". "관심사는 20개까지 추가할 수 있어요". "저장하지 못했어요. 다시 시도해 주세요".
- **Differs from the wireframe.** The footer links to the terms became a consent screen.

#### UI-02 The map

| Wireframe | Built | Wireframe: Friend panel | Built: Friend panel |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-map.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-map.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-friend-panel.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-friends-panel.png) |

- **Shows.** The campus map with the User's Avatar, the Friends and active-party members who can be seen, and pins of events and of the User's parties. Top left, "친구" with the count and up to three Friends; top right, "퀘스트" with the count and the User's Quests that have a time: classes as "강의", "다음 강의 · N분 후" or "강의 · 수업 중", parties as "공개 파티 · n명" or "비공개 파티 · {name}", with "· 활성화 중" while activated. At the bottom, "활성 파티" with "{n}명 공유 중" (the others who share) or "응답 대기" while in an active party, the 편의기능 button, zoom, "내 위치로 이동" and the input bar "무엇이든 부탁해 보세요", which opens SNU Now AI (UI-12). The Friend panel has a search ("이름, 학과 검색"), a calendar button for each Friend ("{name}님과 파티 만들기", which opens UI-07 as 비공개 with the Friend invited), and at its foot "친구 N명과 위치 공유 중" with "공유 설정" (it opens 내 정보 › 위치 공유) and "친구 추가".
- **The User can** move and zoom the map, tap an Avatar or a pin (a card opens), tap a Friend row (the map moves to them), tap a class row (the map moves to its building), tap a party row (its room opens), and expand the 퀘스트 list to a screen of its own.
- **Failure cases.** Location not yet allowed: "내 위치를 지도에 표시할까요?" with "나중에" and "계속". Off campus: "캠퍼스 밖에 있어요". A Friend who cannot be seen is listed as "위치 꺼짐" ("{name}님은 위치가 꺼져 있어요" when tapped). An Avatar older than 2 minutes is dimmed with "N분 전". The 퀘스트 list without Quests: "오늘 일정 없음".
- **Differs from the wireframe.** The + button (올리기) is drawn and answers "준비 중이에요". The 친구와 위치 공유 switch is in 내 정보, not on the map.

#### UI-03 Cards and the route

| Built: Friend card | Built: event card | Built: party card | Built: route |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-map-person-card.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-map-event-card.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-map-quest-card.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-map-route.png) |

A card opens over the map when an Avatar or a pin is tapped.

| Card of | Shows | Main button |
|---|---|---|
| A Friend | Name, department, place, walking minutes ("도보 4분"). | "파티 만들기" opens 파티 만들기 as 비공개 with the Friend invited. |
| A Global Event | "공식 행사", title, time, place, "같이 갈 파티 N개 모집 중". | "같이 갈 사람 찾기" opens 파티 만들기 for the event, or the User's existing party for it. |
| An open party that is activated | "파티 · n/m명", title, "{time} {place}에서 출발". | "파티 열기" or "참여하기" opens the room. |
| A private party, or a party not activated | "비공개 파티 · {name}과" or "공개 파티 · n명", title, time, place. | "길찾기" draws the route. Failure: "길을 찾지 못했어요", "캠퍼스 밖에 있어요". |
| An active-party member who is not a Friend | "{department} · 친구 아님", "활성 파티 멤버 · 위치 공유 중". | "파티 열기" opens the room. |
| A restaurant, a stop, a vehicle | The meals served today; "{stop} 정류장 · 다음 정류장 {next}"; "운행 중". | "메뉴 보기"; none; "노선 보기". |

#### UI-04 편의기능: restaurants, menus, shuttle

| Wireframe | Built | Wireframe: 메뉴 | Built: 메뉴 |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-map-layers.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-map-shuttle.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-menus.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-menus.png) |

- **Shows.** The 편의기능 button opens three tiles: 식당, 셔틀버스 and 메뉴. 식당 pins each restaurant serving today. 셔틀버스 draws the stops, the route line and the moving vehicles. The 메뉴 panel has seven days, 아침 · 점심 · 저녁, each restaurant's lines with prices, and the time the menus were collected.
- **The User can** turn a layer on or off (it stays on across tabs), open 메뉴 from its tile or from a pin's "메뉴 보기" (it opens at the meal served next), choose a day or a meal, and tap a stop or a vehicle.
- **Failure cases.** A restaurant without that meal: "운영하지 않아요". A day without menus: "이날 올라온 메뉴가 없어요". Outside the service hours: "지금은 셔틀버스가 운행하지 않아요". A vehicle that has not reported for 60 seconds disappears.
- **Differs from the wireframe.** There is no 공부공간 layer, because there is no data for it yet.

#### UI-05 The 행사 tab

| Wireframe | Built | Built: parties going |
| :-: | :-: | :-: |
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-events.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-events.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-event-recruiting-sheet.png) |

- **Shows.** Published events as cards (title, time, place, "같이 갈 파티 N개", "내 파티" when the User is in a party for it), the filters 전체 · 오늘 · 이번 주 · 파티 모집 중 and a search. Each card also carries "✦ AI 매칭", or "매칭 중" while the User's request waits; AI 매칭 is frozen and no story describes it.
- **The User can** tap "파티 찾기/모집" for a sheet, "모집 중인 파티 N", whose rows open the post (or the room of a party the User is in), with "파티 모집" at the foot; tap "자세히" to read the notice at its source; tap "AI 매칭" to ask to be matched with a group size, and "매칭 중" to open "AI 매칭 신청", where a waiting request can be withdrawn ("신청 취소").
- **Failure cases.** "예정된 행사가 없어요". "아직 모집 중인 파티가 없어요". "신청한 매칭이 없어요".
- **Differs from the wireframe.** There are no category tabs and no ☆ 관심 행사.

#### UI-06 The 파티 tab: 찾기, Boards, 내 파티, 초대

| Wireframe: 찾기 | Built: 찾기 | Wireframe: 내 파티 | Built: 내 파티 |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-party-find.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-party-find.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-party-mine.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-party-mine.png) |

- **Shows.** 찾기: "파티 검색", the recruiting parties ("모집 중인 파티") with "전체 보기 ›" to 전체 파티, whose four Boards each list their posts newest first; a post card shows its Leader, places taken, description, time and place. 내 파티: the chips 전체 · 비공개 · 공개, and each party with its kind ("공개 파티" or "비공개 파티") and its state ("모집 중 · n/m명 · 초대 k명 대기", "멤버 n명", "활성화 중 · n명 위치 공유" or "활성화 중 · 응답 대기"), grouped as 활성화 중, 활성화 알림, then by day (오늘 to 그 이후) and 시간 미정. 초대: received invitations, "받은 초대 · n", each "{leader}님이 비공개 파티에 초대했어요" with "거절" and "수락".
- **The User can** tap "참여하기" or "참여 신청" and confirm the sheet, which says "멤버가 파티를 활성화하면, 수락한 멤버끼리 위치를 공유해요."; tap a card to open the room or the post; join an activation from its card; edit or remove their own post; make a party with "만들기".
- **Failure cases.** A full or ended party is refused with the reason. "아직 모집글이 없어요". "이미 참여 중인 파티예요". "이미 끝난 초대예요".

#### UI-07 파티 만들기

| Wireframe | Built | Wireframe: private | Built: Meetup form *(Iteration 1)* |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-party-create.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-party-create.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-party-private.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-meetup-propose.png) |

- **Shows.** 관련 행사 (optional; a picker of the published events), 제목, 본문, 언제, 인원 (a stepper from 1 to 8, 4 at first, never below the members and the invited Friends), 어디서 (a search over the Places, or a pin on the map), 공개 범위 (공개, "찾기에 올라가요", or 비공개, "초대한 친구만 볼 수 있어요"), for 공개 바로 참여 or 승인 후 참여 and 게시판, and 친구 초대. Opened from a Friend it is set to 비공개 with the Friend invited; opened from an event, the title "{event} 같이 가요", the place and the time are filled; opened from a Proposal's "수정" (UI-12) every field is filled.
- **The User can** fill in the form and submit it with "파티 올리기" (공개), "파티 만들기" (비공개) or "수정 완료". A message confirms, such as "파티를 올렸어요 · n명에게 초대 요청" or "비공개 파티를 만들었어요".
- **Failure cases.** The button stays disabled until there is a title and, for an open or approval party, a description and a Board, or for a private one at least one Friend. Friends the server refused: "· m명은 초대하지 못했어요". "저장하지 못했어요. 다시 시도해 주세요".
- **Differs from the wireframe.** The form also has 사진 (camera or album) and 태그. They are kept on the phone only, because the server does not store them yet, so other Users do not see them.

#### UI-08 The party's room

| Wireframe | Built: not activated | Built: activated | Wireframe: leaving |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-party-room.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-party-room.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-party-room-active.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-party-leave.png) |

- **Shows.** Badges ("파티 · n/m명", "내가 만든 파티", "비공개"), "모집글 보기" for an open or approval party only, the description, the activation box, the event card, 일정 (the party's steps, each with time and place), "초대 중" (invited Friends as "응답 대기" with "초대 취소"), "신청" (join requests, for the Leader of an approval party), the members with their state and, while sharing, "{place}까지 도보 n분" or "{place}에 있어요", and "나가기" or, for the Leader, "파티 없애기".
- **The activation box has four states:** not activated ("아직 활성화하지 않았어요", "파티 활성화"); activated with the User ("활성화 중 · N명이 서로 위치를 공유하고 있어요", the "내 위치 공유" switch, and "활성화에서 나가기" or, for the active party's Leader, "활성화 끄기"); activated without the User ("{name}님이 파티를 활성화했어요" with "거절" and "참여"); declined.
- **The User can** press any button above and confirm in a sheet, add, edit, delete or mark done a step of 일정, hand the Leader's role over ("파티장 넘기기"), and tap a visible member to move the map to them. Ending sheet: "파티가 사라지고 모집글도 내려가요." for an open or approval party, "파티가 사라져요." for a private one, with "활성화 중이라 위치 공유도 바로 멈춰요." while it is activated.
- **Failure cases.** Two members activate at once: one active party runs and the second member enters it ("이미 활성화된 파티에 참여했어요"). Already in another active party: "나가고 참여". A member who is not sharing is marked "위치 꺼짐", "공유 일시정지" or "응답 대기". The party was ended meanwhile: "파티에서 빠졌어요".
- **Differs from the wireframe.** Any member can activate the party. The room ends with 파티 채팅, whose messages are kept on the phone that sent them until the server carries the conversation, so the other members do not see them yet.

#### UI-09 내 정보 and Friends

| Wireframe: 내 정보 | Built: 내 정보 | Wireframe: 친구 추가 | Built: 친구 추가 |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-profile.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-profile.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-friends-add.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-friends-add.png) |

- **Shows.** 내 정보: a bell for 알림; the profile card with "SNU 계정 인증됨" and "프로필 편집" (name, department, 학번, 관심사); the 시간표 card (UI-10); 위치 공유 with the switches "친구와 위치 공유" and, on Android, "백그라운드에서도 공유"; the rows 친구 관리, 참여 중인 파티 and 내 퀘스트; "로그아웃". 친구 관리: a search, 친구 추가 and 친구 요청, every Friend with a switch "{name}님과 위치 공유", and "친구 끊기". 친구 추가: "내 친구 ID", "친구 ID로 추가" with "찾기" and "추가", and "초대 링크 보내기".
- **The User can** flip the switches (a missing permission is explained first, in a dialog that names "항상 허용" for the background switch, then the system prompt opens), edit the profile, and answer "수락", "거절", "친구 끊기" and "로그아웃" with a confirmation.
- **Failure cases.** "위치 권한을 허용해야 공유할 수 있어요". "캠퍼스 밖이라 위치가 공유되지 않아요". "이 친구 ID를 가진 사람이 없어요", "내 친구 ID예요", "{name}님과는 이미 친구예요", "이미 친구 요청을 보냈어요".
- **Differs from the wireframe.** There are no 비공개 구역, 알림 설정, 친한 친구 or 차단.

#### UI-10 The timetable

| Wireframe | Built | Wireframe: overlap | Built: overlap |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-timetable.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-timetable.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-timetable-overlap.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/app-timetable-overlap.png) |

- **Shows.** In 내 정보, the 시간표 card: a version menu (up to 10 versions on the phone; "빈 시간표 추가", "지금 시간표 복제", "이름 바꾸기", "이 시간표 삭제"), the week grid from 09 to 22 (wider when a class needs it, with 토 and 일 only when used, scrolling through the hours), and the tiles 직접 입력, 이미지로 불러오기 and 빈 시간 말하기. The timetable screen lists each class with its weekdays, times, building and room, and "+ 수업 추가". The class form has 과목명, 요일, 시작·종료 시각, 장소 (the Place picker, "강의실 선택") and 강의실.
- **The User can** add, edit and delete a class, import a screenshot with 이미지로 불러오기 ("시간표를 읽고 있어요", then a new version), and switch versions. Today's classes then appear as "강의" in the 퀘스트 list on the map.
- **Failure cases.** "종료 시각이 시작 시각보다 늦어야 해요". An overlap is a warning, not a refusal: "{course} ({times})와 시간이 겹쳐요 · 그대로 저장할 수 있어요". "수업은 15개까지 넣을 수 있어요". "시간표를 찾지 못했어요". "시간표는 10개까지 저장할 수 있어요".
- **Differs from the wireframe.** 빈 시간 말하기 answers "준비 중이에요".

##### 이미지로 불러오기 and timetable versions

Rendered from the app (Iteration 2, mock data, web build at phone size); the canvas has no frames for these.

| Built: the version menu | Built: 이미지로 불러오기, reading | Built: the version made from the image |
|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-timetable-versions.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-timetable-import.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-timetable-import-result.png) |
| The current version checked, with 이름 바꾸기 and 삭제; 빈 시간표 추가, 지금 시간표 복제 | A screenshot picked from the album is read on the phone: "시간표를 읽고 있어요" | A new version named from the screenshot's title opens in the timetable screen: "시간표를 만들었어요" |

#### UI-11 Admin site

A web page for Administrators, without a wireframe. It is in English, except "친구 맺기" and "친구 끊기".

- **Shows.** The event list: Drafts with what publishing still needs ("Still needs"), and published events. An event page with title, description, start and end, place name, a position picker on a map, the original text and the source link. The pages Places (a map with a search), Collection status (each Source's last success and failure), Users (with each User's Friends, "친구 맺기" and "친구 끊기") and Administrators.
- **The Administrator can** sign in with Google, enter a new event by hand, and save, publish, discard a Draft or cancel an event, make two Users Friends or end their friendship, and register or remove Administrators.
- **Failure cases.** A person who is not an Administrator is refused at sign-in ("This Google account is not a registered Administrator."). Publishing without a start time or a position names what is missing. Saving over someone else's change asks to load the current version. The last Administrator cannot be removed.

#### UI-12 SNU Now AI

The wireframe was drawn before implementation, when the AI chat was planned. The built screens are rendered from the app (Iteration 2, mock data, web build at phone size).

| Wireframe |
|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-ai-chat.png) |

| Built: empty chat | Built: cards | Built: Proposal | Built: failure |
|:-:|:-:|:-:|:-:|
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-ai-chat-empty.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-ai-chat-cards.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-ai-chat-proposal.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/wf-ai-chat-error.png) |
| Opened from the map's input bar, with the three examples | "파티 찾기": recruiting parties as the Boards' cards | A 비공개 파티 for an event, with 수정 and 만들기 | "지금은 답할 수 없어요" with 다시 시도 |

- **Shows.** A translucent sheet over the map, with the bottom tabs still visible, headed "SNU Now AI" with "새 대화" and a close button. An empty chat greets with "무엇을 도와드릴까요?", the line "대화 내용은 AI 제공자에게 전송돼요" and three example buttons: 식사 메뉴 추천, 현재 통학/순환 셔틀 위치, 파티 찾기. The User's messages are on the right and the Assistant's on the left, with "···" while it works. An answer can carry the 행사 tab's event cards, the Boards' post cards, a Proposal card (its fields as rows, with "만들기" and "수정"), and "지도에서 식당 보기" or "지도에서 셔틀 보기".
- **The User can** type a message and send it with the send button, press an example, press a card (an event opens the 행사 tab at it, a post opens the post), make or edit a Proposal, show a layer on the map, start over with "새 대화", and close the sheet; the conversation stays while the app runs and is gone when it restarts.
- **Failure cases.** "지금은 답할 수 없어요. 잠시 후 다시 시도해 주세요" with "다시 시도". "오늘은 여기까지 답할 수 있어요. 내일 다시 물어봐 주세요". A Proposal that cannot be made: "빠진 내용이 있어요. 채팅으로 알려 주세요", or "시작 시간이 지났어요. 새 시간을 채팅으로 알려 주세요".
- **Differs from the wireframe.** The examples replace the library seat check, since study spaces are not built; results are the app's own cards rather than rows; "새 대화" and the notice line are added.

#### Planned screens (wireframes only)

| 오늘의 발자국 | Private Event | Private Zones |
| :-: | :-: | :-: |
| ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-footprints.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-private-event-create.png) | ![](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-1/wf-private-zones.png) |
