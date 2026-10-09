# SNU Now: Requirements and Specifications

> **Status:** Draft version 0.1, written during Iteration 1 planning on 2026-09-28. This version has no wireframe images. They follow from the team's wireframe task.

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

Words written with capital letters, such as User, Party or Quest, are the project's own terms. They are defined in [Terms](#9-terms) at the end of this page.

## Table of contents

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements)
6. [Acceptance tests](#6-acceptance-tests)
7. [Non-functional Requirements](#7-non-functional-requirements)
8. [User Interface Requirements](#8-user-interface-requirements)
9. [Terms](#9-terms)

## 1. Document Revision History

| Version | Date | Key changes |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft |

## 2. Project Abstract

SNU Now is a social map for Seoul National University's Gwanak campus. A student signs in with an SNU Google account and sees the campus as a map that fills the screen, with their own Avatar moving on it. The map shows Global Events, each checked and published by an Administrator, and Private Events that only the person who registered them sees. A User who wants to attend a Global Event gets a Quest for it, alone or through Matching with others who want companions for the same event. A sentence written by AI tells matched Users what they have in common. Users who are together form a Party and see each other's Avatars move in near real time. Friends connect through a one-time Invite Link and propose Meetups, which become Shared Quests when accepted. The app also shows cafeteria menus and the campus shuttle moving along its route. Location Sharing is off until the User turns it on, stops at once when switched off, and never shows anyone outside the Campus Boundary. The first version is an Android app. An AI chat assistant and reading posters and timetables from images are planned for later iterations.

## 3. Customer

### 3.1 General audience

SNU students on the Gwanak campus who have an SNU Google account and an Android phone. They spend the day moving between buildings, and they put together timetables, events, menus and the shuttle from several separate services.

### 3.2 Specific customer types

| Customer type | Use case | What SNU Now gives them |
|---|---|---|
| A student who wants companions for a recruiting event | The student sees a company's recruiting event on the map and does not want to go alone. | Matching with others who chose the same event, a Shared Quest with them, a Party on the day, and each other's Avatars on the map so that they can find one another. |
| Two friends with a gap between classes | Both have an hour free and are somewhere on campus. They would otherwise ask "where are you?" by message. | Each other's Avatars on the map, a Meetup proposed with a place and a time, and a Shared Quest once it is accepted. |
| A student deciding where to eat or whether to wait for the shuttle | It is close to lunchtime, and the student is at a shuttle stop. | Today's menus by restaurant with prices and operating hours, and the shuttle vehicles moving along the route on the map. |

### 3.3 Future customer: event organizers

The proposal names event organizers, such as companies promoting recruiting events on campus, as a customer. They are a future customer. In Iteration 1 they have no account and no features of their own. When an organizer sends an event to the team, an Administrator enters it as a Global Event.

## 4. Competitive Landscape

### 4.1 Competitors

| Service | What it is |
|---|---|
| Bump | A map of friends' live locations that works anywhere. It also builds a record of the places a person has visited. |
| Everytime | A timetable and anonymous community boards for each university. Friends can see each other's timetables. |
| Siksha | Cafeteria menus of SNU, with operating hours, favourites and ratings. Made by an SNU student club. |
| Haengsha | SNU events in a calendar, with search, filters, bookmarks and a timetable. Made by the same SNU student club. |
| KakaoMap | A general map with route finding. People can share their live location with KakaoTalk friends in groups. |

### 4.2 Feature comparison

O means the service has the feature. X means it does not. ? means the team has not verified it yet.

| Feature | Bump | Everytime | Siksha | Haengsha | KakaoMap | SNU Now |
|---|---|---|---|---|---|---|
| Friends' live location on a map | O | X | X | X | O | O |
| Location Sharing inside a Party (people who are together now, Friends or not) | ? | X | X | X | O (1) | O |
| List of campus events | X | ? | X | O | X | O |
| Campus events shown on a map | X | X | X | X (2) | X | O |
| Finding companions for an event | X | X (3) | X | X | X | O |
| Cafeteria menus of SNU | X | ? (4) | O | X | X | O |
| Campus shuttle moving on the map | X | ? (4) | X | X | ? | O |
| Personal timetable | X | O | X | O | X | O |
| Today's classes shown as Quests with their place on the map | X | X | X | X | X | O |
| Location hidden automatically outside the campus | X | X (5) | X (5) | X (5) | X | O |

Notes:

1. KakaoMap shares location inside groups that people make with their KakaoTalk friends. It has no Party that Users who are not yet friends can join for an event.
2. Haengsha shows events in a calendar and in lists. Its public description does not mention a map.
3. People can write a post on a board to look for companions. There is no feature that matches them.
4. Everytime offers menus and campus information for some universities. The team has not checked what it offers for SNU.
5. These services do not share location at all.

Sources checked on 2026-09-28: the [Bump help centre](https://help.bumpmaps.com/en/articles/11604192-ghost-mode), the [Everytime site](https://everytime.kr/), the [Siksha site](https://siksha.wafflestudio.com/), the [Haengsha description](https://github.com/wafflestudio/hangsha-android) and a [news report on KakaoMap's friend location feature](https://v.daum.net/v/20251118063217966).

### 4.3 How SNU Now differs

- **One map for people, events and campus services.** Today a student opens one app for friends' locations, another for events, another for menus and a web page for the shuttle. SNU Now puts them on one map of the campus.
- **From an event to companions.** No competitor takes a student from an event to people to go with. SNU Now does it in steps: Matching gives a Shared Quest, the Users form a Party on the day, and Party members see each other on the map.
- **Privacy tied to the campus.** A User outside the Campus Boundary is hidden from everyone. The Master Switch is off until the User turns it on. Each Friend and the Party have their own switch. SNU Now keeps only the latest position and no history of movement, while Bump keeps a record of places visited.
- **Events checked by a person.** Every Global Event is confirmed by an Administrator before Users see it.
- **Not a replacement for a general map.** SNU Now covers the Gwanak campus only. It does not try to replace KakaoMap for finding the way outside the campus.

## 5. Functional Requirements

### 5.1 How to read this section

- The requirements are user stories in the form "As a (role), I want (capability), so that (benefit)".
- Stories are grouped into nine epics that follow the product.
- Each story has an ID, such as `US-PARTY-03`. Each acceptance criterion has an ID, such as `AC-PARTY-03-1`, and is written as Given, When, Then.
- Each criterion is tagged **Positive** (the expected path) or **Negative** (a refusal, a failure or a case where nothing must happen).
- The roles are SNU student, Holder, Leader, Party member and Administrator. An SNU student who signed in is a User in the project's terms. Stories name the role in full, and the acceptance criteria say User. A person who has not signed in yet is called a person.
- Users A and B in the criteria are any two Users.

The course requires the team to choose the key user stories for the user acceptance test by the end of Iteration 3. After that, the key stories cannot be changed. Until then the stories below may change. The team has not chosen the key stories yet.

### 5.2 Overview of epics

| Epic | Stories | Count | Iteration |
|---|---|---|---|
| 1. Sign-in and profile | US-AUTH-01 to US-AUTH-03 | 3 | 1 |
| 2. Map and Location Sharing | US-LOC-01 to US-LOC-06 | 6 | 1 |
| 3. Global Events and Private Events | US-EVENT-01 to US-EVENT-02 | 2 | 1 |
| 4. Quests | US-QUEST-01 to US-QUEST-04 | 4 | 1 |
| 5. Matching | US-MATCH-01 to US-MATCH-03 | 3 | 1 |
| 6. Party | US-PARTY-01 to US-PARTY-06 | 6 | 1 |
| 7. Friends and Meetup | US-FRIEND-01 to US-FRIEND-03, US-MEETUP-01 to US-MEETUP-02 | 5 | 1 |
| 8. Campus services | US-DINING-01, US-SHUTTLE-01 to US-SHUTTLE-02 | 3 | 1 |
| 9. Administration | US-ADMIN-01 to US-ADMIN-03 | 3 | 1 |
| **Total** | | **35** | |

All 35 stories belong to Iteration 1. Features planned for later iterations are listed in [5.12](#512-planned-for-later-iterations).

### 5.3 Epic 1: Sign-in and profile

*Entering the app with an SNU Google account, leaving it, and saying who you are.*

#### US-AUTH-01: Sign in with an SNU Google account (Iteration 1)

**As an** SNU student, **I want** to sign in with my SNU Google account, **so that** I do not need another password.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-AUTH-01-1 | Positive | A person with an SNU Google account is on the Sign-in screen. | They choose that account in the phone's account sheet. | They are signed in as a User and the Map opens. |
| AC-AUTH-01-2 | Negative | A person's Google account does not belong to SNU. | They try to sign in with it. | Sign-in is refused, a message says that only SNU Google accounts can sign in, and the Sign-in screen stays. |
| AC-AUTH-01-3 | Positive | A User signed in earlier, did not sign out, and used the app within the last 30 days. | They open the app. | The Map opens without asking them to sign in again. |

#### US-AUTH-02: Sign out (Iteration 1)

**As an** SNU student, **I want** to sign out, **so that** nobody else can use my account on this phone and my location is not shared after I leave.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-AUTH-02-1 | Positive | A signed-in User has the Master Switch on, and a Friend sees the User's Avatar. | The User signs out. | The Sign-in screen is shown, the Master Switch is turned off, and the Avatar disappears from the Friend's map. |
| AC-AUTH-02-2 | Negative | A User has signed out. | The phone is carried across the campus. | No position is sent, neither with the app open nor in the background. |

#### US-AUTH-03: Profile (Iteration 1)

**As an** SNU student, **I want** to view and edit my name, department, admission year and interest hashtags, **so that** others and Matching know who I am.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-AUTH-03-1 | Positive | A signed-in User is looking at their profile. | They change their interest hashtags and save. | The profile shows the new hashtags, and the explanation of a later match uses them. |

### 5.4 Epic 2: Map and Location Sharing

*The map is the app. Location is shared only by decision, only inside the campus, and only between people who both agreed.*

#### US-LOC-01: The map with my Avatar (Iteration 1)

**As an** SNU student, **I want** the map to fill the screen with my Avatar at my position, **so that** I see the campus and where I am on it.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-LOC-01-1 | Positive | A signed-in User allowed the location permission. | The Map opens and the User walks. | The map fills the screen and opens on the campus, and the User's Avatar moves smoothly with them. |
| AC-LOC-01-2 | Negative | A User refused the location permission. | The Map opens. | The map works without the User's own Avatar, and the User can still look around the campus. |
| AC-LOC-01-3 | Positive | A User moved the map away from their own position. | They tap the button that returns to their position. | The map moves back to their Avatar. |

#### US-LOC-02: Master Switch (Iteration 1)

**As an** SNU student, **I want** one Master Switch that is off until I turn it on, **so that** my location is never shared without my decision and I can disappear for everyone at once.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-LOC-02-1 | Positive | A User has never turned the Master Switch on. | They turn it on for the first time. | An explanation of who will see their location is shown, and sharing starts only after they agree. |
| AC-LOC-02-2 | Negative | A newly signed-in User has not touched the Master Switch. | They walk across the campus with the app open. | The Master Switch is off, no position is sent, and nobody sees their Avatar. |
| AC-LOC-02-3 | Positive | User A shares location with Friend B, and both are on campus. | A turns the Master Switch off. | A's Avatar disappears from B's map at once, and A no longer sees the Avatar of B or of anyone else. |

#### US-LOC-03: Hidden outside the Campus Boundary (Iteration 1)

**As an** SNU student, **I want** to be hidden whenever I am outside the Campus Boundary, **so that** my life off campus stays private.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-LOC-03-1 | Negative | User A has sharing on, and Friend B sees A's Avatar. | A walks out of the Campus Boundary. | A's Avatar disappears from B's map. B cannot tell whether A left the campus or turned sharing off. |
| AC-LOC-03-2 | Positive | A is outside the Campus Boundary and hidden, with sharing still on. | A walks back inside the Campus Boundary. | A's Avatar appears on B's map again. |

#### US-LOC-04: A switch for each relationship (Iteration 1)

**As an** SNU student, **I want** a separate switch for each Friend and for my Party, **so that** I can stop sharing with one of them without hiding from the others.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-LOC-04-1 | Positive | A and B are Friends and are not in the same Party. Both have the switch for their friendship on. | A turns the switch for B off. | B stops seeing A, and A stops seeing B. A's other Friends still see A. |
| AC-LOC-04-2 | Positive | A and B are Friends and also members of the same Party. The Party's switch is on for both. | A turns the switch for Friend B off. | A and B still see each other, because one relationship with its switch on at both ends is enough. |
| AC-LOC-04-3 | Negative | A and B are Friends only. A has the switch for B on, and B has the switch for A off. | A opens the Map. | A does not see B's Avatar, because sharing is always mutual. |

#### US-LOC-05: Live Avatars, dimmed when old (Iteration 1)

**As an** SNU student, **I want** the Avatars of my Friends and Party members to move in near real time and to be marked when their position is old, **so that** I can find them and know when a position may be wrong.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-LOC-05-1 | Positive | A and B may see each other, and B is walking with the app open. | A watches the Map. | B's Avatar moves smoothly to each new position without A refreshing anything. |
| AC-LOC-05-2 | Negative | B's phone has stopped reporting its position. | More than 2 minutes have passed since B's last report. | B's Avatar is dimmed and shows the time since the last report. When 10 minutes have passed, it is removed from the map. |

#### US-LOC-06: Sharing while the phone is in my pocket (Iteration 1)

**As an** SNU student, **I want** my position to keep updating while my phone is locked, under a notification I can always see, **so that** my companions can find me and I always know that sharing is happening.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-LOC-06-1 | Positive | The Master Switch is on, and the User allowed location all the time. | The User locks the phone and walks. | A permanent notification says that location is being shared, and a companion who is watching sees the Avatar keep moving. |
| AC-LOC-06-2 | Negative | The User allowed location only while the app is in use. | The User opens the app, and later puts it in the background. | Sharing works while the app is open. Nothing is sent while the app is in the background. |
| AC-LOC-06-3 | Negative | Background sharing stopped because the User closed the app by swiping it away. | The User opens the app again. | The app tells the User that background sharing had stopped. |

### 5.5 Epic 3: Global Events and Private Events

*What is happening on campus, and what the User noted for their own use.*

#### US-EVENT-01: Global Events on the map (Iteration 1)

**As an** SNU student, **I want** published Global Events as markers on the map, **so that** I see what is happening and where.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-EVENT-01-1 | Positive | An Administrator has published a Global Event. | A User taps its marker on the Map. | A card shows the event's title, time, place and source. |
| AC-EVENT-01-2 | Negative | An event was collected and is still a Draft. | A User opens the Map. | The event does not appear. |
| AC-EVENT-01-3 | Positive | A User has the Map open. | An Administrator publishes, changes or cancels a Global Event. | The marker appears, changes or disappears on the User's map without restarting the app. |

#### US-EVENT-02: Private Events (Iteration 1)

**As an** SNU student, **I want** to register Private Events that only I see, **so that** my own events are on my map and stay mine.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-EVENT-02-1 | Positive | A User is on the Private Event editor. | They enter a title, a start time and a place chosen from the building list or by pointing on the map, and save. | A marker for the Private Event appears on their own map. |
| AC-EVENT-02-2 | Negative | User A has a Private Event, and B is A's Friend. | B opens the Map. | A's Private Event does not appear on B's map. |
| AC-EVENT-02-3 | Positive | A User has a Private Event. | They edit it or delete it. | The marker changes or disappears on their map. |

### 5.6 Epic 4: Quests

*A Quest is what a User sets out to do. It is made of steps called Sub Quests, and the User who holds it is its Holder.*

#### US-QUEST-01: Attend a Global Event (Iteration 1)

**As an** SNU student, **I want** to choose a Global Event to attend and get a Quest for it, **so that** what I set out to do is recorded even when I go alone.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-QUEST-01-1 | Positive | A User has the card of a published Global Event open and holds no Quest for it. | They tap the button to attend. | A Quest appears in their Quest list. It has a Sub Quest for attending that carries the event's time and place. |
| AC-QUEST-01-2 | Negative | A User already holds a Quest for the Global Event. | They open the event's card. | The card shows that they already hold the Quest, and no second Quest is created. |
| AC-QUEST-01-3 | Negative | A Holder has a Quest for a Global Event. | An Administrator changes the event's time or place, or cancels the event. | The Sub Quest for attending shows the new time or place. If the event was cancelled, the Sub Quest is cancelled. |

#### US-QUEST-02: Timetable and Class Quests (Iteration 1)

**As an** SNU student, **I want** to enter my classes in a timetable, **so that** today's classes appear as Class Quests in the same list as my other Quests.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-QUEST-02-1 | Positive | A User entered a class with its name, weekday, start time, end time, building and room. Today is that weekday, inside the semester. | They open the Quest list. | The class appears as a Class Quest whose place is the class's building. |
| AC-QUEST-02-2 | Negative | A User has a class in the timetable. | They enter another class whose time overlaps the first. | The class is saved, and a warning says that the two classes overlap. |
| AC-QUEST-02-3 | Negative | Today is before the first day or after the last day of the semester that the User set. | They open the Quest list. | No Class Quest appears. |

#### US-QUEST-03: Shared steps, personal progress (Iteration 1)

**As a** Holder, **I want** to add steps to a Quest and mark my own steps as done, **so that** the Quest covers what we do next and my list moves on without changing anyone else's.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-QUEST-03-1 | Positive | Two Holders have a Shared Quest. | One of them adds a Sub Quest, such as going to a café afterwards, with its time and place. | Both Holders see the new Sub Quest. |
| AC-QUEST-03-2 | Positive | Two Holders have a Shared Quest. | One of them marks a Sub Quest as done. | It is done for that Holder only. The other Holder's list is unchanged. |
| AC-QUEST-03-3 | Negative | A Quest points at a Global Event. | A Holder opens the Sub Quest for attending. | Editing is not offered, because its time and place follow the Global Event. |

#### US-QUEST-04: The way to a Quest's place (Iteration 1)

**As an** SNU student, **I want** to tap a Quest and see the walking route to its place, **so that** I know how to get there.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-QUEST-04-1 | Positive | A User is on campus, and the current Sub Quest of one of their Quests has a place. | They tap the Quest in the Quest list. | The walking route from their position to that place is drawn on the map. |
| AC-QUEST-04-2 | Negative | No walking route can be found to the place. | The User taps the Quest. | The map moves to the place, and a message says that no route was found. |

### 5.7 Epic 5: Matching

*Finding companions for a Global Event. A match gives a Shared Quest. It never forms a Party.*

#### US-MATCH-01: Ask for Matching (Iteration 1)

**As an** SNU student, **I want** to ask for Matching on a Global Event and choose a group size from 2 to 4, **so that** I find companions.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-MATCH-01-1 | Positive | A User has the card of a Global Event open. | They ask for Matching, choose a group size, read that a match gives them a Shared Quest with people they do not know, and confirm. | The card shows that their request is waiting. |
| AC-MATCH-01-2 | Negative | A User already has a waiting request for the Global Event. | They open the event's card. | The card shows the waiting request and offers to withdraw it. It does not offer a second request. |
| AC-MATCH-01-3 | Negative | A User has a waiting request. | The event starts, or is cancelled, before enough requests exist. | The request expires, and the User is not matched. |

#### US-MATCH-02: Get matched (Iteration 1)

**As an** SNU student, **I want** to be matched as soon as enough requests for the same Global Event and the same group size exist, **so that** I do not wait needlessly.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-MATCH-02-1 | Positive | User A has a waiting request for a Global Event with group size 2. | User B asks for Matching on the same event with group size 2. | A and B hold one Shared Quest for the event, each sees the other as a Holder, and no Party is formed. |
| AC-MATCH-02-2 | Positive | User A already held a Quest for the event alone. | A is matched. | A's Quest is merged into the Shared Quest, and A holds only one Quest for the event. |
| AC-MATCH-02-3 | Negative | A asked with group size 2 and B asked with group size 3 for the same event. | No other request exists. | Neither is matched, and both requests keep waiting. |

#### US-MATCH-03: What we have in common (Iteration 1)

**As a** matched SNU student, **I want** one sentence explaining what we have in common, **so that** I have something to start with.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-MATCH-03-1 | Positive | The matched Users entered interest hashtags in their profiles. | One of them opens the Shared Quest. | One sentence written by AI says what the matched Users have in common. |
| AC-MATCH-03-2 | Negative | The AI is not available, fails or takes too long. | The match completes. | The Shared Quest is created all the same, and a standard sentence is shown in place of the AI's sentence. |

### 5.8 Epic 6: Party

*A Party is a set of Users who are together now. A User is in at most one Party at a time.*

#### US-PARTY-01: Create a Party (Iteration 1)

**As an** SNU student, **I want** to create a Party with a title, a capacity and a Join Policy, **so that** I can gather the people I am with.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-PARTY-01-1 | Positive | A User is in no Party. | They enter a title, keep the capacity of 4 or choose one from 1 to 8, choose a Join Policy and create the Party. | The Party exists, the User is its Leader, and the Party member list appears at the side of the Map. |
| AC-PARTY-01-2 | Negative | A User is already in a Party. | They try to create or join another Party. | They are refused, and a message says that they must leave their current Party first. |
| AC-PARTY-01-3 | Negative | A User is creating a Party. | They enter a capacity below 1 or above 8. | The Party is not created, and a message gives the allowed range of 1 to 8. |

#### US-PARTY-02: One Party for a Quest (Iteration 1)

**As a** Holder, **I want** at most one running Party for my Quest, which every Holder can join at once, **so that** matched companions neither split by accident nor wait to get in.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-PARTY-02-1 | Negative | A Party marked with a Shared Quest is running. | Another Holder of that Quest tries to create a Party for it. | No second Party is created. A message says that a Party already exists for this Quest, and the Holder is led to that Party to join it. |
| AC-PARTY-02-2 | Positive | A Party marked with a Quest has the Join Policy Approval or Closed, and a free place. | A Holder of that Quest joins. | The Holder becomes a Party member at once, without waiting for the Leader. |
| AC-PARTY-02-3 | Positive | A User does not hold the Quest that a Party is marked with. | They enter that Party. | They become a Holder of the Quest, and it appears in their Quest list. |

#### US-PARTY-03: Find and join a Party (Iteration 1)

**As an** SNU student, **I want** to browse Parties and join one, **so that** I can find people to be with, for an event or without one.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-PARTY-03-1 | Positive | A Party with the Join Policy Open and a free place is listed. | A User taps to join, reads that Party members share their location, and confirms. | The User is a Party member at once. |
| AC-PARTY-03-2 | Positive | A Party with the Join Policy Approval is listed. | A User asks to join. | The screen shows that the request is waiting. The User becomes a Party member only when the Leader accepts. |
| AC-PARTY-03-3 | Negative | A Party with a capacity of 4 has 3 members. | Two Users try to join at the same moment. | One of them becomes the fourth member. The other sees a message that the Party is full. |

#### US-PARTY-04: See my Party (Iteration 1)

**As a** Party member, **I want** the members listed at the side of the map and their Avatars on it, **so that** I see who I am with and where they are.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-PARTY-04-1 | Positive | A Party member has the Map open. The list at the side shows the members, with the Leader marked. | They tap a member in the list. | The map moves to that member's Avatar. |
| AC-PARTY-04-2 | Positive | A Party member has the Map open. | Another User joins or leaves the Party. | The list and the map change without the member doing anything. |
| AC-PARTY-04-3 | Negative | One Party member cannot be seen, for example because their sharing is off. | Another member looks at the list. | A mark next to that member says "sharing off", and the map shows no Avatar for them. The mark is the same whether the member turned sharing off or is outside the Campus Boundary. |

#### US-PARTY-05: Lead a Party (Iteration 1)

**As a** Leader, **I want** to decide who enters my Party, **so that** I control who shares their location with us.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-PARTY-05-1 | Positive | A Party with the Join Policy Approval has a waiting request. | The Leader accepts the request, or declines it. | On accepting, the User who asked becomes a Party member. On declining, they do not. |
| AC-PARTY-05-2 | Negative | The Leader set the Join Policy to Closed. | Another User browses Parties. | The Party is not listed. |
| AC-PARTY-05-3 | Positive | The Leader invited a Friend. | The Friend accepts the invitation, or declines it. | On accepting, the Friend becomes a Party member whatever the Join Policy is. On declining, nothing changes. |

#### US-PARTY-06: Leave a Party (Iteration 1)

**As a** Party member, **I want** to leave the Party, **so that** I can go my own way and stop sharing with the Party at once.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-PARTY-06-1 | Positive | A and B are members of the same Party and are not Friends. | A leaves the Party. | A's Avatar disappears from B's map at once, and A keeps every Quest that A holds. |
| AC-PARTY-06-2 | Positive | A Party has a Leader and other members. | The Leader leaves. | The member who joined earliest becomes the Leader, and the Party goes on. |
| AC-PARTY-06-3 | Positive | A Party has one member. | That member leaves. | The Party ends and is no longer listed. |

### 5.9 Epic 7: Friends and Meetup

*Becoming Friends through an Invite Link, and agreeing to meet.*

#### US-FRIEND-01: Create an Invite Link (Iteration 1)

**As an** SNU student, **I want** to create an Invite Link and send it through any app on my phone, **so that** I can invite someone the way I already talk to them.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-FRIEND-01-1 | Positive | A User is on the Friend list. | They create an Invite Link. | The phone's share sheet opens with the link, and the User is told that the link works once and for 24 hours. |

#### US-FRIEND-02: Accept an Invite Link (Iteration 1)

**As an** SNU student who opened an Invite Link, **I want** to see who sent it and what accepting means, **so that** I consent knowingly before we become Friends.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-FRIEND-02-1 | Positive | User B opened a valid Invite Link from User A. | B reads A's name and the notice that accepting starts mutual Location Sharing, and accepts. | A and B are Friends, and each appears in the other's Friend list. |
| AC-FRIEND-02-2 | Negative | An Invite Link was already used, or is older than 24 hours. | A User opens it. | A message says that the link was already used, or that it has expired. No friendship is created. |
| AC-FRIEND-02-3 | Positive | A person who is not signed in taps an Invite Link. | They sign in with their SNU Google account. | The accept screen for that Invite Link is shown, so that the invitation is not lost. |

#### US-FRIEND-03: My Friends (Iteration 1)

**As an** SNU student, **I want** my Friends in a list that also lets me end a friendship, **so that** I know whom I share with and can stop it for good.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-FRIEND-03-1 | Positive | A and B are Friends and may see each other. | A taps B in the Friend list. | The map moves to B's Avatar. |
| AC-FRIEND-03-2 | Positive | A and B are Friends. | A ends the friendship and confirms. | The friendship is removed for both, and each disappears from the other's map at once. |
| AC-FRIEND-03-3 | Negative | A tapped to end the friendship with B. | A does not confirm. | Nothing changes. |

#### US-MEETUP-01: Propose a Meetup (Iteration 1)

**As an** SNU student, **I want** to propose a Meetup to a Friend with a title, a place, a start time and an optional end time, **so that** we can agree to meet.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-MEETUP-01-1 | Positive | A and B are Friends. | A proposes a Meetup with a title, a start time and a place chosen from the building list or by pointing on the map. | B sees the proposal with A's name without doing anything, and A sees it as waiting. |
| AC-MEETUP-01-2 | Negative | A sent a Meetup that B has not answered. | A wants to change it. | A is told that a sent Meetup cannot be edited. A can withdraw it and send a new one. |
| AC-MEETUP-01-3 | Negative | A Meetup was not answered. | Its start time passes. | The Meetup expires and can no longer be accepted. |

#### US-MEETUP-02: Answer a Meetup (Iteration 1)

**As an** SNU student who received a Meetup, **I want** to accept or decline it, **so that** the proposer knows and an accepted Meetup becomes a Shared Quest for both of us.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-MEETUP-02-1 | Positive | B has a Meetup proposed by A. | B accepts. | A and B hold one Shared Quest with a Sub Quest built from the Meetup. It appears in both Quest lists, and no Party is formed. |
| AC-MEETUP-02-2 | Negative | B has a Meetup proposed by A. | B declines. | A sees the Meetup as declined, and no Quest is created. |
| AC-MEETUP-02-3 | Positive | A and B hold the Shared Quest of an accepted Meetup. | Either of them cancels it. | The other sees that it is off. |

### 5.10 Epic 8: Campus services

*Deciding where to eat and whether to wait for the shuttle.*

#### US-DINING-01: Today's menus (Iteration 1)

**As an** SNU student, **I want** today's menus grouped by restaurant and meal, with prices and operating hours, **so that** I can choose where to eat.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-DINING-01-1 | Positive | Menus were collected. | A User opens the dining view. | It opens on today and on the meal that is served next. Menus are grouped by restaurant, with the price next to each menu, each restaurant's operating hours, and the time the menus were last collected. |
| AC-DINING-01-2 | Positive | The dining view is open. | The User switches between breakfast, lunch and dinner, or moves to one of the following days. | The menus of that meal and day are shown. The view covers 7 days starting today. |
| AC-DINING-01-3 | Negative | The menus cannot be loaded, a menu has no price, or a restaurant has no menu for the chosen meal. | The User opens the dining view. | If loading fails, a message says so and offers to try again. A menu without a price is shown without one. A restaurant without a menu is marked as not serving. |

#### US-SHUTTLE-01: Shuttle on the map (Iteration 1)

**As an** SNU student, **I want** the shuttle's stops, route and vehicles on the map, **so that** I know where to wait and how far the next shuttle is.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-SHUTTLE-01-1 | Positive | It is a weekday between 08:00 and 21:00. | The User turns the shuttle layer on. | The stops, the route line and the vehicles appear. The vehicles keep moving along the route without the User refreshing anything. |
| AC-SHUTTLE-01-2 | Positive | The shuttle layer is on. | The User taps a stop. | The stop's name is shown. |
| AC-SHUTTLE-01-3 | Positive | The shuttle layer is on. | The User turns it off. | The stops, the route and the vehicles disappear from the map. |

#### US-SHUTTLE-02: Shuttle not in service (Iteration 1)

**As an** SNU student, **I want** to be told when the shuttle is not in service, **so that** I do not wait for nothing.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-SHUTTLE-02-1 | Negative | It is a weekend, or a weekday before 08:00 or after 21:00. | The User turns the shuttle layer on. | The stops and the route are shown with a notice that the shuttle is not in service and with its service hours. |

### 5.11 Epic 9: Administration

*Administrators are team members. They use a separate admin site in a web browser.*

#### US-ADMIN-01: Administrator access (Iteration 1)

**As an** Administrator, **I want** to sign in to the admin site with my SNU Google account, **so that** I need no separate account and only the team manages Global Events.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-ADMIN-01-1 | Positive | A team member is on the list of Administrators. | They sign in to the admin site with their SNU Google account. | The Draft list opens. |
| AC-ADMIN-01-2 | Negative | A User is not an Administrator. | They sign in to the admin site. | They are refused and see no Draft and no event. |

#### US-ADMIN-02: Review and publish a Draft (Iteration 1)

**As an** Administrator, **I want** to check each Draft against its source, correct it and publish it, **so that** nothing reaches Users unchecked.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-ADMIN-02-1 | Positive | A Draft has a title, a start time and a position set from the building list or by pointing on a map. | The Administrator publishes it. | It becomes a Global Event that Users see on their map. |
| AC-ADMIN-02-2 | Negative | A Draft lacks a title, a start time or a position. | The Administrator tries to publish it. | Publishing is refused, and the missing items are named. |
| AC-ADMIN-02-3 | Negative | The time or place of a collected event could not be read. | The Administrator opens the Draft list. | The Draft is there, marked as not fully read. It keeps the original text and a link to its source, so that the Administrator can fill in what is missing. |

#### US-ADMIN-03: Create, change and cancel a Global Event (Iteration 1)

**As an** Administrator, **I want** to create a Global Event by hand and to change or cancel a published one, **so that** events sent by organizers can be entered and nobody is sent to an event that will not happen.

| ID | Type | Given | When | Then |
|---|---|---|---|---|
| AC-ADMIN-03-1 | Positive | An organizer sent an event to the team. | The Administrator creates a Global Event by hand with a title, a start time and a position, and publishes it. | Users see it on their map. |
| AC-ADMIN-03-2 | Positive | Users hold Quests for a published Global Event. | The Administrator cancels the event. | It disappears from the Users' maps, and the Sub Quest for attending is cancelled in those Quests. |
| AC-ADMIN-03-3 | Negative | Two Administrators opened the same event. | The second saves after the first has saved. | The second is warned that the event was changed meanwhile, and the first Administrator's work is not overwritten. |

### 5.12 Planned for later iterations

Iteration 1 builds the first part of the product that the proposal describes. The features below complete it. They have no acceptance criteria yet. The iterations named here follow the current schedule and may change.

| Area | Planned | Iteration in the current schedule |
|---|---|---|
| AI chat | An assistant through which a User uses the app's functions by chatting. | 2, improved in 3 |
| Matching with AI | Matching that uses interest hashtags, the companions a User describes and free time. Recommending an existing match, whose Users will form a Party, to someone who is looking for companions. Feedback on suggested companions. | 2 |
| Meetup with AI | Suggesting an activity, a place and a time that fit both Friends' timetables. | 2 |
| Events with AI | Private Events read from a poster image. Collected events read by rules first, with AI filling the start, the end and the place that the rules could not read, the way the Haengsha project does. An Administrator still confirms every event. | 2 |
| Timetable | Timetable read from an image. | 2 |
| Keeping data current | Notifications. Keeping shown data up to date. | 2 |
| Privacy | Private Zones. Blocking a User. | 3 |
| Shared Quests | Updates of Shared Quests. | 3 |
| Event organizers | Accounts, check-in codes, rewards and participation counts. | Not scheduled yet |
| Campus services | Study spaces and library seats. Arrival times of the shuttle. | Not scheduled yet |
| Evaluation and release | Heuristic evaluation, hardening and the user acceptance test, release and beta test. | 3 to 5 |

Conversation inside a Party or between Friends, and an iOS app, were raised during planning. They are not part of the proposal and are not planned.

## 6. Acceptance tests

Each test is run on real phones on campus by two team members, called A and B. A third team member acts as the Administrator where needed. A test passes when every step shows its expected result.

Conditions for all tests:

- A and B each have an SNU Google account and an Android phone with the app installed.
- Both phones are inside the Campus Boundary unless a step says otherwise. Outside it, Users are hidden by design.
- Tests AT-01, AT-02 and AT-03 are the three demo flows of Iteration 1. Tests AT-04 and AT-05 cover privacy. Test AT-06 covers refusals.

### AT-01: Event participation

Starting state: A and B are not Friends and are in no Party. One Draft is ready on the admin site.

| Step | Action | Expected result | Stories |
|---|---|---|---|
| 1 | A and B sign in with their SNU Google accounts. | The Map opens on each phone. | US-AUTH-01, US-LOC-01 |
| 2 | The Administrator publishes the Draft on the admin site. | The marker of the Global Event appears on both maps without restarting the app. | US-ADMIN-02, US-EVENT-01 |
| 3 | A taps the marker, asks for Matching with group size 2, reads the explanation and confirms. | The card shows that A's request is waiting. | US-MATCH-01 |
| 4 | B does the same. | A Shared Quest appears in both Quest lists. Each sees the other as a Holder and reads one sentence about what they have in common. | US-MATCH-02, US-MATCH-03 |
| 5 | A opens the Quest and creates the Party for it. | A is the Leader. The Party member list appears at the side of A's map. | US-PARTY-01 |
| 6 | B opens the Quest, sees that a Party exists, taps to join and confirms the notice about location. | B is a Party member at once. Both lists show both members. | US-PARTY-02, US-PARTY-04 |
| 7 | A and B turn the Master Switch on, agree to the explanation, and walk. | Each sees the other's Avatar move on the map. | US-LOC-02, US-LOC-05 |
| 8 | A taps the Quest in the Quest list. | The walking route to the event's place is drawn on A's map. | US-QUEST-04 |

### AT-02: Friend meetup

Starting state: A and B are signed in, are not Friends, and have the Master Switch on.

| Step | Action | Expected result | Stories |
|---|---|---|---|
| 1 | A creates an Invite Link and sends it to B through a messenger. | The share sheet opens. A is told that the link works once and for 24 hours. | US-FRIEND-01 |
| 2 | B taps the link in the messenger. | The app opens on the accept screen. It shows A's name and says that accepting starts mutual Location Sharing. | US-FRIEND-02 |
| 3 | B accepts. | A and B appear in each other's Friend list, and each sees the other's Avatar on the map. | US-FRIEND-02, US-LOC-05 |
| 4 | A proposes a Meetup to B with a title, a place and a start time. | B sees the proposal with A's name without doing anything. A sees it as waiting. | US-MEETUP-01 |
| 5 | B accepts the Meetup. | A Shared Quest appears in both Quest lists. No Party is formed. | US-MEETUP-02 |
| 6 | A ends the friendship and confirms. | Each disappears from the other's Friend list and map at once. | US-FRIEND-03 |

### AT-03: Campus services

Starting state: A is signed in. It is a weekday between 08:00 and 21:00.

| Step | Action | Expected result | Stories |
|---|---|---|---|
| 1 | A opens the dining view. | Today's menus of the meal that is served next are shown by restaurant, with prices, operating hours and the time they were last collected. | US-DINING-01 |
| 2 | A switches to another meal and then to tomorrow. | The menus of that meal and day are shown. | US-DINING-01 |
| 3 | A closes the dining view and turns the shuttle layer on. | The stops, the route line and the vehicles appear on the map. The vehicles move along the route while A watches. | US-SHUTTLE-01 |
| 4 | A taps a stop. | The stop's name is shown. | US-SHUTTLE-01 |
| 5 | A turns the shuttle layer off. | The stops, the route and the vehicles disappear. | US-SHUTTLE-01 |

### AT-04: Hidden outside the Campus Boundary

Starting state: A and B are Friends. Both have the Master Switch on. B stays inside the campus and watches the map.

| Step | Action | Expected result | Stories |
|---|---|---|---|
| 1 | A walks inside the campus. | B sees A's Avatar move. | US-LOC-05 |
| 2 | A walks out through a campus gate and continues outside the Campus Boundary. | A's Avatar disappears from B's map. Nothing on B's screen says why. | US-LOC-03 |
| 3 | A stays outside for 5 minutes and keeps walking. | A's Avatar does not appear on B's map at any moment. | US-LOC-03 |
| 4 | A walks back inside the Campus Boundary. | A's Avatar appears on B's map again. | US-LOC-03 |

### AT-05: Switching off stops sharing at once

Starting state: A and B are Friends and members of the same Party. All switches are on. Both are inside the campus.

| Step | Action | Expected result | Stories |
|---|---|---|---|
| 1 | A turns the switch for Friend B off. | A and B still see each other, because the Party's switch is on for both. | US-LOC-04 |
| 2 | A turns the switch for the Party off. | A's Avatar disappears from B's map at once, and B's Avatar disappears from A's map. | US-LOC-04 |
| 3 | A turns the switch for the Party on again. | A and B see each other again. | US-LOC-04 |
| 4 | A leaves the Party. The switch for Friend B is still off. | A's Avatar disappears from B's map at once. A keeps the Quests that A holds. | US-PARTY-06 |
| 5 | A turns the switch for Friend B on again. | A and B see each other again. | US-LOC-04 |
| 6 | A turns the Master Switch off. | A's Avatar disappears from B's map at once. A sees no Avatar of anyone else. | US-LOC-02 |
| 7 | A locks the phone and walks for 2 minutes with the Master Switch off. | B never sees A. A's phone shows no notification about sharing. | US-LOC-02, US-LOC-06 |

### AT-06: Refusals

Starting state: as described in each step.

| Step | Action | Expected result | Stories |
|---|---|---|---|
| 1 | A person signs in with a Google account that does not belong to SNU. | Sign-in is refused with a message. The Sign-in screen stays. | US-AUTH-01 |
| 2 | B taps an Invite Link that was already used. | A message says that the link was already used. No friendship is created. | US-FRIEND-02 |
| 3 | A Party is running for a Shared Quest. B, a Holder of that Quest, tries to create a Party for it. | No second Party is created. B is led to the existing Party. | US-PARTY-02 |
| 4 | A Party with a capacity of 1 has its one member. B tries to join it. | B sees a message that the Party is full. | US-PARTY-03 |
| 5 | B is a member of one Party and tries to join another. | B sees a message that B must leave the current Party first. | US-PARTY-01 |
| 6 | A Draft exists on the admin site and is not published. A opens the Map. | The event does not appear on A's map. | US-EVENT-01 |

## 7. Non-functional Requirements

**Decided** means that the team has fixed the value. **Proposed** means that this draft suggests the value and the team has not confirmed it yet.

| ID | Category | Requirement | How it is measured | Status |
|---|---|---|---|---|
| NFR-01 | Location freshness | While the app is open and the Master Switch is on, the app reports the User's position every 5 seconds, and only after the User has moved a few metres. | A test phone is carried on a 5-minute walk. The times at which the server received the reports are compared. | Decided. The distance of "a few metres" has no number yet. |
| NFR-02 | Location freshness | While the app is in the background, it reports the position every 30 seconds. | The same walk with the phone locked for 10 minutes. | Decided |
| NFR-03 | Speed | A reported position appears on the map of a connected viewer within 2 seconds. | Two phones are held side by side and filmed. The delay is read from the recording for 20 reports. At least 19 are within the limit. | Proposed |
| NFR-04 | Honest map | An Avatar whose last report is older than 2 minutes is dimmed and shows the time since that report. It is removed at 10 minutes. | One phone is put in flight mode. The changes on the other phone are timed. | Decided |
| NFR-05 | Privacy: revoking | Turning a switch off, leaving a Party, ending a friendship or signing out removes the Avatar from the map of every connected viewer at once, which means within 2 seconds. | Two phones are filmed. The time from the tap to the disappearance is read for 10 trials. All 10 are within the limit. | "At once" is decided. 2 seconds is proposed. |
| NFR-06 | Privacy: no history | The system keeps only the latest position of each User and deletes it 10 minutes after the last report. No history of movement is stored anywhere. | After a test walk the stored data is inspected. It holds one position for each User, and none after 10 minutes of silence. | Decided |
| NFR-07 | Privacy: off campus | A position outside the Campus Boundary is discarded on arrival. It is never delivered to any viewer. | An automated test sends positions outside the boundary and counts deliveries. The count must be 0. Test AT-04 repeats it on foot. | Decided |
| NFR-08 | Privacy: consent | The Master Switch is off for every new User. No position leaves the phone while it is off. An explanation is shown before the first sharing, before accepting an Invite Link, before joining a Party and before asking for Matching. | A new account is carried across the campus. The server must receive no report until the switch is on. The four explanations are checked on screen. | Decided |
| NFR-09 | Privacy: AI | The AI that writes the explanation of a match receives only interest hashtags and the title of the event. It never receives names, email addresses or locations. | An automated test records what is handed to the AI and checks its content. | Decided |
| NFR-10 | Security: entry | Only SNU Google accounts can sign in. The server makes the check, not only the app. Every other account is refused. | Automated tests sign in with an account of another domain, an unverified email address and an expired proof of identity. All must be refused. | Decided |
| NFR-11 | Security: session | A User stays signed in for 30 days without signing in again (refresh token, replaced at each use). The short pass that the app presents with each request (access token) is valid for 1 hour and is renewed silently, also in the background. | Automated tests of renewal. A phone left locked for more than 1 hour must keep sharing. | Decided |
| NFR-12 | Security: Invite Link | An Invite Link works once and expires 24 hours after it was created. | Automated tests use a link twice and use a link after 24 hours. Both must be refused. | Decided |
| NFR-13 | Security: connection | All communication between the app, the admin site and the servers is encrypted. | The demo setup is inspected. The app must not connect over an unencrypted address. | Decided |
| NFR-14 | Fresh data | Menus are collected twice a day and events four times a day. Shuttle stops are collected once a day. Shuttle vehicle positions are collected every 15 seconds on weekdays from 08:00 to 21:00, Korean time. | The admin site shows the time of the last collection of each source. The times are compared with the schedule over one day. | Decided |
| NFR-15 | Reliability: sources | When a source cannot be reached, the data collected before stays available, and the failure is recorded with its time. | An automated test makes a source unreachable and reads the menus and the collection status. | Decided |
| NFR-16 | Reliability: AI | A match never waits for the AI. When the AI is not available, fails or is too slow, the match completes with a standard sentence. | An automated test runs a match with the AI switched off. The Shared Quest must be created. | Decided. The time limit for the AI has no number yet. |
| NFR-17 | Reliability: catching up | After the connection was lost, the app shows the current state when it reconnects or returns to the front, within 5 seconds. | One phone is put in flight mode for 1 minute while the Party changes on the other phone. The time from reconnecting to the correct list is measured. | The behaviour is decided. 5 seconds is proposed. |
| NFR-18 | Reliability: acting at the same moment | A Party never has more members than its capacity. A User is never in two Parties. A Quest never has two running Parties. This holds when two Users act at the same moment. | Automated tests make the attempts at the same moment and count the results. | Decided |
| NFR-19 | Speed | For a signed-in User the Map is shown within 3 seconds of opening the app. | The test phone is filmed for 10 starts on the campus network. At least 9 are within the limit. | Proposed |
| NFR-20 | Speed | The Quest list, the Friend list, the Party list and the dining view show their content within 2 seconds of being opened. | The same method, 10 openings of each. | Proposed |
| NFR-21 | Capacity | The system of Iteration 1 serves at least 10 Users who share their location at the same time and still meets NFR-03. | An automated test simulates 10 Users who report every 5 seconds for 5 minutes. | Proposed |
| NFR-22 | Openness | While location is shared in the background, the phone shows a permanent notification. | A walk of 10 minutes with the phone locked and sharing on. The notification must be visible the whole time. | Decided |
| NFR-23 | Platform and language | The app runs on Android phones. Every label is in Korean. | The demo runs on two Android phones. Every screen is read through once. | Decided |
| NFR-24 | Map data | Positions of buildings, the shuttle route and the Campus Boundary come from OpenStreetMap, which is credited on an information screen. A walking route is never stored. | The information screen and the stored data are inspected. | Decided |
| NFR-25 | Reliability: repeated requests | A request that creates something is carried out once, even when the phone sends it twice. The repeat receives the answer of the first request. | Automated tests send the same request twice with the same key, one after the other and at the same moment. One item must exist afterwards, and both answers must be the same. | Decided |

Tests under load are planned for Iteration 3 and battery measurements for Iteration 5. Until then the speed requirements are measured by hand as described.

## 8. User Interface Requirements

### 8.1 State of this section

There are no wireframe images yet. The team's wireframe task produces them. Until then this section describes each screen in words and tables, as the course guideline allows.

- The diagram in 8.3 shows the transitions between screens, with the User's input on each arrow. It also shows where an input is refused.
- The tables in 8.4 give, for each main screen, its purpose, what the User sees, the allowed inputs, what happens on each input, and the failure cases with the message shown.
- After the wireframe task, wireframe images will replace the column "What the User sees".
- The arrangement of the screens is provisional and may change with the wireframes. What each screen does will stay.

### 8.2 Rules for every screen

- **The map fills the screen.** It is the main screen of the app. The User's own Avatar moves on it as the User moves.
- **Lists are laid over the map at its sides.** The Party member list is on one side and the Quest list on the other.
- **Cards and detail views open over the map as panels** and close back to it. The User never loses their place on the map.
- **The phone's back button closes the topmost panel.**
- **Every label and message is in Korean.** The messages in the tables below are given by their meaning in English. Their Korean wording is fixed together with the wireframes.
- **Every refusal is shown with its reason.** The app never fails silently.
- **Empty, loading and error states look the same on every screen.**

Failure cases that apply to every screen:

| Failure case | What the User sees |
|---|---|
| The phone has no connection, or the server cannot be reached. | "Could not connect. Check the connection and try again." The screen keeps what it showed before. |
| The connection returns. | The app fetches the current state by itself. No message is shown. |
| The User's session can no longer be renewed. | The Sign-in screen. |

### 8.3 Screen transitions

```mermaid
flowchart TB
    subgraph S1["1. Entering the app"]
        direction LR
        OPEN(["App opened"])
        LINK(["Invite Link tapped<br/>in a messenger"])
        SIGNIN["UI-01 Sign-in"]
        MAP1["UI-02 Map<br/>(main screen)"]
        ACCEPT["UI-07 Invite Link<br/>accept screen"]
        FRIENDS1["UI-07 Friend list"]
        OPEN -->|"not signed in"| SIGNIN
        OPEN -->|"signed in"| MAP1
        SIGNIN -->|"choose SNU<br/>Google account"| MAP1
        SIGNIN -->|"account outside SNU:<br/>refused with message"| SIGNIN
        MAP1 -->|"sign out"| SIGNIN
        LINK -->|"not signed in"| SIGNIN
        LINK -->|"signed in"| ACCEPT
        SIGNIN -->|"signed in after<br/>tapping an Invite Link"| ACCEPT
        ACCEPT -->|"accept"| FRIENDS1
        ACCEPT -->|"decline, or link used<br/>or expired: message"| MAP1
    end

    subgraph S2["2. Global Event, Quest and Party"]
        direction LR
        MAP2["UI-02 Map<br/>(main screen)"]
        EVENT["UI-03 Global Event card"]
        QUEST["UI-04 Quest detail"]
        PSET["UI-05 Party create<br/>and settings"]
        PBROWSE["UI-06 Party browse"]
        MAP2 -->|"tap a Global Event marker"| EVENT
        EVENT -->|"tap Attend: Quest added<br/>to the Quest list"| MAP2
        EVENT -->|"ask for Matching, choose<br/>size 2 to 4, confirm"| EVENT
        EVENT -->|"tap a Party going<br/>to this event"| PBROWSE
        MAP2 -->|"tap a Quest in<br/>the Quest list"| ROUTE(["Walking route<br/>drawn on the map"])
        MAP2 -->|"open a Quest"| QUEST
        QUEST -->|"create the Party<br/>for this Quest"| PSET
        QUEST -->|"join the existing Party,<br/>confirm location notice"| MAP2
        PSET -->|"create or save"| MAP2
        PSET -->|"a Party already exists:<br/>refused, led to it"| QUEST
        MAP2 -->|"open Party settings"| PSET
        MAP2 -->|"open Party browse"| PBROWSE
        PBROWSE -->|"join, confirm<br/>location notice"| MAP2
        PBROWSE -->|"Party full, or already<br/>in a Party: refused"| PBROWSE
    end

    subgraph S3["3. Friends and Meetup"]
        direction LR
        MAP3["UI-02 Map<br/>(main screen)"]
        FRIENDS["UI-07 Friend list"]
        MPROP["UI-08 Meetup propose"]
        MLIST["UI-08 Incoming Meetups"]
        MAP3 -->|"open Friend list"| FRIENDS
        FRIENDS -->|"create Invite Link:<br/>share sheet opens"| FRIENDS
        FRIENDS -->|"tap a Friend: map<br/>moves to the Avatar"| MAP3
        FRIENDS -->|"propose Meetup"| MPROP
        MPROP -->|"send"| MLIST
        MAP3 -->|"open Meetups"| MLIST
        MLIST -->|"accept: Shared Quest added<br/>to both Quest lists"| MAP3
        MLIST -->|"decline or withdraw"| MLIST
    end

    subgraph S4["4. Timetable, Private Event, campus services and sharing"]
        direction LR
        MAP4["UI-02 Map<br/>(main screen)"]
        TIME["UI-09 Timetable"]
        PEVENT["UI-10 Private Event editor"]
        DINING["UI-11 Dining"]
        SHUTTLE["UI-12 Shuttle layer"]
        SHARE["UI-13 Sharing switches<br/>and consent"]
        MAP4 -->|"open Timetable"| TIME
        TIME -->|"close"| MAP4
        MAP4 -->|"add or tap own<br/>Private Event"| PEVENT
        PEVENT -->|"save, delete or close"| MAP4
        MAP4 -->|"open Dining"| DINING
        DINING -->|"close"| MAP4
        MAP4 -->|"turn shuttle layer<br/>on or off"| SHUTTLE
        MAP4 -->|"open sharing switches"| SHARE
        SHARE -->|"close"| MAP4
        SHARE -->|"Master Switch on for the first<br/>time: read explanation, agree"| SHARE
    end

    subgraph S5["5. Admin site"]
        direction LR
        ASIGN["Admin sign-in"]
        DRAFTS["UI-14 Draft list"]
        EDITOR["UI-14 Event editor"]
        ASIGN -->|"Administrator signs in"| DRAFTS
        ASIGN -->|"not an Administrator:<br/>refused"| ASIGN
        DRAFTS -->|"open a Draft or a published<br/>event, or create one"| EDITOR
        EDITOR -->|"save, publish, cancel the<br/>event or discard the Draft"| DRAFTS
        EDITOR -->|"publish without title, start<br/>time or position: refused"| EDITOR
    end

    S1 ~~~ S2
    S2 ~~~ S3
    S3 ~~~ S4
    S4 ~~~ S5
```

How to read the diagram:

- A box is a screen. A rounded box is a starting point or a result on the map.
- An arrow is a transition. The text on an arrow is the User's input. Text after a colon is what the app does in answer.
- An arrow that returns to the same screen is an input that keeps the User on that screen. Refusals are drawn this way.
- The diagram has five parts so that it stays readable. The Map appears once in each part of the mobile app. It is the same screen.
- Every panel of the mobile app also closes back to the Map with its close button or with the phone's back button. The diagram does not draw all of these arrows.

### 8.4 Screens

#### UI-01 Sign-in

| Purpose | What the User sees |
|---|---|
| To let a person enter the app with an SNU Google account. | The name of the app and a button to sign in with Google. On tapping, the phone's account sheet lists the person's Google accounts. |

| Allowed input | What happens |
|---|---|
| Choose an SNU Google account in the account sheet. | The person is signed in. The Map opens. If the app was opened by an Invite Link, the accept screen opens. |
| Tap the sign-in button when the sheet offers no account. | Google's own sign-in steps open. Afterwards the same as above. |
| Close the account sheet. | The Sign-in screen stays. |

| Failure case | Message shown |
|---|---|
| The account does not belong to SNU. | "Only SNU Google accounts can sign in." The Sign-in screen stays. |
| The server cannot be reached. | "Could not sign in. Check the connection and try again." |

#### UI-02 Map (main screen), with the Quest list and the Party member list

| Purpose | What the User sees |
|---|---|
| To show the campus, the User, the people the User may see, and what the User set out to do. Every other screen opens from here. | The map of the campus, filling the screen. The User's own Avatar. Avatars of Friends and Party members who may be seen. Markers of published Global Events and of the User's own Private Events. A marker at the place of each Quest's current Sub Quest. At one side, the Quest list: each Quest with its title and its current Sub Quest beneath it, and Class Quests with their own icon. At the other side, the Party member list with the Leader marked. A button that returns to the User's position. Entries to the Friend list, Meetups, Party browse, the Timetable, Dining, the shuttle layer, the sharing switches and an information screen that credits the sources of the map data. |

| Allowed input | What happens |
|---|---|
| Move or zoom the map. | The map follows the fingers. |
| Tap the button that returns to the User's position. | The map moves to the User's Avatar. |
| Tap the marker of a Global Event. | The Global Event card opens (UI-03). |
| Tap the marker of an own Private Event, or the entry to add one. | The Private Event editor opens (UI-10). |
| Tap a Quest in the Quest list. | The walking route to the place of its current Sub Quest is drawn. |
| Open a Quest. | The Quest detail opens (UI-04). |
| Tap a Party member or a Friend in a list. | The map moves to that person's Avatar. |
| Tap an entry to another screen. | That screen opens as a panel over the map. |
| Sign out. | The Sign-in screen opens. The Master Switch is turned off. |

| Failure case | Message shown |
|---|---|
| The location permission was refused. | Before the phone asks for the permission, the app explains why it is needed. After a refusal the map works without the User's own Avatar. |
| No walking route is found. | "No walking route was found." The map moves to the place. |
| A person's position is older than 2 minutes. | The Avatar is dimmed and shows the time since the last report, for example "3 min ago". At 10 minutes it is removed. |
| A person in a list cannot be seen now. | A mark next to the name that says "sharing off". It is the same for every reason, so it does not reveal why. |

#### UI-03 Global Event card

| Purpose | What the User sees |
|---|---|
| To let the User decide whether to go to a Global Event, alone or with companions. | The event's title, time, place and source. Whether the User already holds a Quest for the event. The state of the User's request for Matching, if any. The Parties going to this event. Buttons to attend and to ask for Matching. |

| Allowed input | What happens |
|---|---|
| Tap the button to attend. | A Quest for the event is added to the Quest list. The card shows that the User holds it. |
| Tap the button to ask for Matching. | The User chooses a group size from 2 to 4 and reads what Matching does. After confirming, the card shows that the request is waiting. |
| Tap to withdraw a waiting request. | The request is removed. |
| Tap a Party in the list. | The User joins or asks to join, as the Party's Join Policy says (UI-06). |
| Close the card. | The Map is shown. |

| Failure case | Message shown |
|---|---|
| The User already holds a Quest for the event. | The card shows "You hold a Quest for this event." The button to attend is not offered. |
| The User already has a waiting request. | The card shows "Your request is waiting." with the button to withdraw. A second request is not offered. |
| The event started or was cancelled while the request was waiting. | "Your request for Matching has expired." |

#### UI-04 Quest detail

| Purpose | What the User sees |
|---|---|
| To show all steps of a Quest and the people who hold it, and to lead to its Party. | The title of the Quest. All Sub Quests with their times and places. The other Holders of a Shared Quest. For a match, the sentence about what the matched Users have in common. Whether a Party exists for this Quest. |

| Allowed input | What happens |
|---|---|
| Add a Sub Quest with a title, a time and a place. | Every Holder sees the new Sub Quest. |
| Edit or cancel a Sub Quest that a Holder added. | Every Holder sees the change. |
| Mark a Sub Quest as done. | It is done for this Holder only. The Quest list moves on to the next Sub Quest. |
| Drop the Quest. | The Quest leaves this User's Quest list. Other Holders keep it. |
| Tap to join the existing Party and confirm the notice about location. | The User becomes a Party member at once, whatever the Join Policy is. |
| Tap to create the Party for this Quest. | Party create opens (UI-05) with this Quest as the Party's mark. |

| Failure case | Message shown |
|---|---|
| The Sub Quest for attending a Global Event. | Editing is not offered. A note says that its time and place follow the event. |
| A Party already exists for this Quest. | "A Party already exists for this Quest." The User is led to that Party to join it. |
| The Party is full. | "This Party is full." |
| The User is in another Party. | "Leave your current Party first." |
| All Sub Quests of the Quest have passed. | Creating a Party for this Quest is not offered. |

#### UI-05 Party create and settings

| Purpose | What the User sees |
|---|---|
| To create a Party and, for the Leader, to manage it. For every Party member, to stop sharing with the Party or to leave it. | When creating: fields for the title, the capacity (1 to 8, with 4 filled in) and the Join Policy (Open, Approval or Closed) with one line explaining each, and the Quest that will mark the Party, if any. In settings, for the Leader: the same fields, waiting requests, the Friends who can be invited, and the members with buttons to hand over the role or remove a member. For every Party member: the switch for the Party and a button to leave. |

| Allowed input | What happens |
|---|---|
| Enter the fields and create. | The Party exists. The User is its Leader. The Party member list appears at the side of the Map. |
| Leader: change the title, the capacity or the Join Policy. | The change applies at once and reaches the other members without their doing anything. |
| Leader: accept or decline a waiting request. | On accepting, the User who asked becomes a Party member. |
| Leader: invite a Friend. | The Friend sees the invitation and can accept or decline it. |
| Leader: hand over the role to a member. | That member becomes the Leader. |
| Leader: remove a member. | The member leaves the Party. Their Avatar disappears from the other members' maps. |
| Party member: turn the switch for the Party off or on. | Sharing with the Party stops or starts, in both directions. |
| Party member: leave. | The User leaves the Party and keeps their Quests. |

| Failure case | Message shown |
|---|---|
| The User is already in a Party. | "Leave your current Party first." |
| A Party already exists for the chosen Quest. | "A Party already exists for this Quest." The User is led to it. |
| The capacity is below 1 or above 8. | "The capacity must be from 1 to 8." |
| The title is empty. | "Enter a title." |

#### UI-06 Party browse

| Purpose | What the User sees |
|---|---|
| To find a Party to join, for an event or without one. | A list of Parties with the Join Policy Open or Approval: title, Join Policy, number of members and capacity, and the Global Event if the Party is going to one. Parties with the Join Policy Closed are not listed. Invitations from Leaders to this User. The state of this User's own request, if one is waiting. |

| Allowed input | What happens |
|---|---|
| Tap to join a Party with the Join Policy Open. | A notice says that Party members share their location. After confirming, the User is a Party member at once. |
| Tap to ask to join a Party with the Join Policy Approval. | The same notice. After confirming, the list shows that the request is waiting. |
| Accept or decline an invitation. | On accepting, the User becomes a Party member. On declining, nothing changes. |
| Close. | The Map is shown. |

| Failure case | Message shown |
|---|---|
| The Party is full. | "This Party is full." |
| The User is already in a Party. | "Leave your current Party first." |
| The Leader declined the request. | "Your request was declined." |

#### UI-07 Friend list and Invite Link accept screen

| Purpose | What the User sees |
|---|---|
| To show whom the User shares with, to invite a new Friend, and to let an invited User decide knowingly. | Friend list: each Friend with a switch next to the name and a "sharing off" mark when the Friend cannot be seen now, and a button to create an Invite Link. Accept screen: the name of the User who sent the link, a notice that accepting starts mutual Location Sharing, and buttons to accept and to decline. |

| Allowed input | What happens |
|---|---|
| Tap to create an Invite Link. | A notice says that the link works once and for 24 hours. The phone's share sheet opens with the link. |
| Tap a Friend. | The map moves to the Friend's Avatar. |
| Turn the switch next to a Friend off or on. | Sharing with that Friend stops or starts, in both directions. |
| Tap to propose a Meetup to a Friend. | Meetup propose opens (UI-08). |
| Tap to end a friendship, then confirm. | The friendship is removed for both. Each disappears from the other's map at once. |
| Accept screen: accept. | The two Users are Friends. The Friend list opens and shows the new Friend. |
| Accept screen: decline. | Nothing changes. The Map is shown. |

| Failure case | Message shown |
|---|---|
| The Invite Link was already used. | "This Invite Link was already used." |
| The Invite Link is older than 24 hours. | "This Invite Link has expired." |
| The User opened their own Invite Link. | "This is your own Invite Link." |
| The two Users are already Friends. | "You are already Friends." |
| The person is not signed in. | The Sign-in screen opens first. After sign-in the accept screen is shown. |

#### UI-08 Meetup propose and incoming Meetups

| Purpose | What the User sees |
|---|---|
| To agree with a Friend on a place and a time to meet. | Propose: the chosen Friend and fields for the title, the place (from the building list or by pointing on the map), the start time and an optional end time. Meetups: the Meetups proposed to the User with the name of the proposer, and the Meetups the User sent with their state (waiting, accepted, declined or expired). |

| Allowed input | What happens |
|---|---|
| Enter the fields and send. | The Friend sees the proposal without doing anything. The proposer sees it as waiting. |
| Accept a Meetup. | A Shared Quest appears in both Quest lists. No Party is formed. |
| Decline a Meetup. | The proposer sees it as declined. |
| Proposer: withdraw a waiting Meetup. | The Meetup is removed for both. |

| Failure case | Message shown |
|---|---|
| The proposer wants to edit a sent Meetup. | "A sent Meetup cannot be edited. Withdraw it and send a new one." |
| The start time of an unanswered Meetup has passed. | The Meetup is shown as expired. It cannot be accepted. |
| The title, the place or the start time is missing. | "Enter a title, a place and a start time." |
| The end time is not after the start time. | "The end time must be after the start time." |

#### UI-09 Timetable

| Purpose | What the User sees |
|---|---|
| To tell the app the User's classes, so that they appear as Class Quests. | The first and the last day of the semester. The classes of the week, each with its name, weekday, start time, end time, building and room. |

| Allowed input | What happens |
|---|---|
| Set the first and the last day of the semester. | Class Quests appear only between these days. |
| Add a class: name, weekday, start time, end time, building from the list, room as text. | The class is saved. On its weekday it appears as a Class Quest in the Quest list. |
| Edit or delete a class. | The timetable and the Class Quests follow. |

| Failure case | Message shown |
|---|---|
| The class overlaps another class. | The class is saved with the warning "This class overlaps another class." |
| The end time is not after the start time. | "The end time must be after the start time." |
| The name or the building is missing. | "Enter a name and choose a building." |

#### UI-10 Private Event editor

| Purpose | What the User sees |
|---|---|
| To register an event for the User's own use. | Fields for the title, the start time, an optional end time, the place (from the building list or by pointing on the map) and a note. For an existing Private Event, a button to delete it. |

| Allowed input | What happens |
|---|---|
| Enter the fields and save. | A marker appears on the User's own map. Nobody else sees it. |
| Change the fields of an existing Private Event and save. | The marker follows. |
| Delete. | The marker disappears. |

| Failure case | Message shown |
|---|---|
| The title, the start time or the place is missing. | "Enter a title, a start time and a place." |
| The end time is not after the start time. | "The end time must be after the start time." |

#### UI-11 Dining

| Purpose | What the User sees |
|---|---|
| To help the User choose where to eat. | A choice of 7 days starting today. A choice of breakfast, lunch and dinner. For the chosen day and meal, the restaurants with their operating hours and their menus with prices. The time the menus were last collected. |

| Allowed input | What happens |
|---|---|
| Open the view. | It shows today and the meal that is served next. |
| Choose another meal. | The menus of that meal are shown. |
| Choose another day. | The menus of that day are shown. |
| Close. | The Map is shown. |

| Failure case | Message shown |
|---|---|
| A restaurant has no menu for the chosen meal. | The restaurant is marked "Not serving". |
| A menu has no price. | The menu is shown without a price. |
| The menus cannot be loaded. | "Menus could not be loaded. Try again." with a button to try again. |
| A source could not be reached at the last collection. | The menus collected before are shown with the time they were collected. |

#### UI-12 Shuttle layer

| Purpose | What the User sees |
|---|---|
| To show where to wait for the shuttle and how far the next vehicle is. | On the Map: the stops as markers, the route as a line, and the vehicles moving along the route. The layer covers the circular route. |

| Allowed input | What happens |
|---|---|
| Turn the layer on. | The stops, the route and the vehicles appear. The vehicles move while the User watches. |
| Tap a stop. | The stop's name is shown. |
| Turn the layer off. | The stops, the route and the vehicles disappear. |

| Failure case | Message shown |
|---|---|
| It is outside weekdays from 08:00 to 21:00. | The stops and the route are shown with the notice "The shuttle is not in service. Service hours: weekdays 08:00 to 21:00." |

#### UI-13 Sharing switches and consent

| Purpose | What the User sees |
|---|---|
| To give the User control over who sees their location, and to make sure that every start of sharing is a decision. | The Master Switch, which is off for a new User. The explanation of who will see the User's location, shown the first time the Master Switch is turned on. The explanation shown before the phone asks for the location permission, and the one shown before it asks for location all the time. While sharing in the background, a permanent notification on the phone. The switch for each Friend is in the Friend list (UI-07), and the switch for the Party is in the Party settings (UI-05). |

| Allowed input | What happens |
|---|---|
| Turn the Master Switch on for the first time. | The explanation is shown. After the User agrees, the phone asks for the location permission. Then sharing starts. |
| Turn the Master Switch on at a later time. | Sharing starts. |
| Turn the Master Switch off, in the app or from the notification. | The User disappears from every map at once. The User sees no Avatar of anyone else. |
| Turn on sharing in the background. | The app explains why location all the time is needed. Then the phone asks for that permission. |

| Failure case | Message shown |
|---|---|
| The User does not agree to the explanation. | The Master Switch stays off. |
| The location permission was refused. | "Location Sharing needs the location permission." The Master Switch stays off. The Map works without the User's Avatar. |
| The permission for location all the time was refused. | Sharing works while the app is open only. |
| The User closed the app by swiping it away while sharing in the background. | At the next opening: "Background sharing had stopped." |

#### UI-14 Admin site: Draft list and event editor

This screen is a web page for Administrators. Users of the mobile app never see it.

| Purpose | What the Administrator sees |
|---|---|
| To check collected events before Users see them, and to enter, change and cancel Global Events. | Draft list: the Drafts ordered by start time, with a mark on each Draft that could not be read fully; the published Global Events; and for each source the time of the last collection and whether it failed. Event editor: fields for the title, the description, the start time, the end time and the name of the place; a way to set the position from the building list or by pointing on a map; the link to the source and the original text; buttons to save, publish, cancel the event and discard the Draft. |

| Allowed input | What happens |
|---|---|
| Sign in with an SNU Google account that is on the list of Administrators. | The Draft list opens. |
| Open a Draft or a published Global Event. | The event editor opens with its content. |
| Tap to create a Global Event. | The event editor opens empty. |
| Edit the fields and save. | The change is stored. A change to a published Global Event reaches the Users' maps and Quests. |
| Publish. | The Draft becomes a Global Event. Users see it on their map. |
| Cancel a published Global Event. | It disappears from the Users' maps. The Sub Quest for attending is cancelled in the Quests that point at it. |
| Discard a Draft that is not an event. | The Draft leaves the list. |

| Failure case | Message shown |
|---|---|
| The account is not on the list of Administrators. | "This account is not an Administrator." No Draft and no event is shown. |
| The title, the start time or the position is missing. | The button to publish cannot be used. A note names the missing items. |
| Someone else changed the event while it was being edited. | "This event was changed by someone else. Load it again before saving." The save is refused. |
| A source failed at its last collection. | The source is marked as failed, with the time. |

### 8.5 Placed with the wireframes

The profile (US-AUTH-03) and the button to sign out (US-AUTH-02) open from the Map in a panel of the User's own. The panel also holds the information screen that credits the map data. Its arrangement comes with the wireframe task.

## 9. Terms

| Term | Meaning |
|---|---|
| User | A person who signed in with an SNU Google account. User stories name this role "SNU student". |
| Administrator | A team member allowed to confirm, publish and create Global Events. |
| Avatar | The figure that stands for a User on the map and moves as the User moves. |
| Friend | A User connected to another by an accepted Invite Link. Friendship is mutual. |
| Invite Link | A one-time link a User sends so that whoever opens and accepts it becomes their Friend. |
| Event | An activity held at a set time and place. Every Event is either a Global Event or a Private Event. |
| Global Event | An Event published to every User, such as a departmental notice or an organizer's submission. |
| Draft | A Global Event that was collected or entered but is not yet visible to Users. An Administrator publishes it. |
| Private Event | An Event a User registers for their own use, visible only on that User's map. |
| Party | Users who are together now. A Party is formed on its own, not under an Event, and a User belongs to at most one Party at a time. A Party can be marked with one Quest when it is created. |
| Leader | The one member of a Party who holds authority over its settings and membership. |
| Join Policy | The Leader's setting for how Users enter a Party: Open (anyone joins at once), Approval (the Leader accepts each request) or Closed (unlisted, entry by the Leader's invitation only). |
| Quest | An activity a User sets out to do, held by one or more Users and made of one or more Sub Quests. A Quest can point at a Global Event. |
| Sub Quest | One step of a Quest, such as attending the event or going to a café afterwards. It carries the step's time and place. |
| Holder | A User who holds a Quest. Each Holder tracks their own progress through its Sub Quests. |
| Shared Quest | A Quest with two or more Holders, such as matched Users or the two Friends of an accepted Meetup. |
| Class Quest | A Quest for attending one of the User's own classes on a given day, derived from the User's timetable. |
| Meetup | A proposal between Friends to meet. Accepting it creates a Shared Quest and does not form a Party. |
| Matching | Bringing together Users who want companions for the same Global Event. A finished match gives those Users a Shared Quest. They form a Party themselves when the time comes. |
| Location Sharing | Mutual visibility of live location within one relationship, either a friendship or a Party. Each relationship is switched on and off on its own. |
| Master Switch | A User's single switch that turns all of their Location Sharing on or off. |
| Campus Boundary | The outline of the Gwanak campus. A User outside it is hidden from everyone. |
| Private Zone | An area in which a User's location is hidden from everyone else. Planned for Iteration 3. |
