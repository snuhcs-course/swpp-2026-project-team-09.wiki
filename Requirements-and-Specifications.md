# SNU Now: Requirements and Specifications

**Team 9, Bonnie and Claude** · Software Development Principles and Practice, Fall 2026

This document describes the app at commit [d0176d10](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0176d10314e9cb23f260379ade6931ce513f602) on main (merged 2026-12-07).

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements): [terms](#51-terms), [user stories](#52-user-stories)
6. [Non-functional Requirements](#6-non-functional-requirements)
7. [User Interface Requirements](#7-user-interface-requirements): [overview](#71-overview), [screen flows](#72-screen-flows)

## 1. Document Revision History

| Version | Date | Key changes |
|---|---|---|
| 0.1 | 2026-09-28 | Initial draft, written from the specs before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype. **Added:** friends by friend ID or invite link, onboarding and consent. **Changed:** recruiting for a party (파티) is separated from sharing location in an active party (활성 파티); the user interface requirements follow the wireframes and the built screens. |
| 2.0 | 2026-10-22 | **Added:** the SNU Now AI assistant, a timetable read from a screenshot, party steps (일정) and invitations, and the "파티" tab. **Changed:** a private party (비공개 파티) replaces the meetup between friends. **Frozen:** AI 매칭. |
| 3.0 | 2026-11-06 | **Added:** parties and meals in free time (공강) with SNU Now AI, the 새내기 튜토리얼 (a guide for new students), 관정도서관 (a campus library) booking, notifications (알림), the "공부공간" layer, profile editing, and automatic publication of collected events. **Changed:** epics 5 to 9 are renumbered. |
| 4.0 | 2026-11-20 | **Added:** SNU Now AI answers drawn on the map, with plans and invitations; push notifications; favorite events and watched interests (관심사); a location sharing level for each friend and private zones (비공개 구역); a first run and a tour of the tabs. **Changed:** timetable screenshots are read by the server's AI. **Retired:** the chat sheet, AI 매칭, "파티 채팅", "오늘의 발자국" and "빈 시간 말하기". |
| 5.0 | 2026-12-01 | **Changed:** the project abstract, customer, and competitive landscape sections are rewritten to be shorter and clearer. |
| 5.1 | 2026-12-02 | **Added:** usage data, sent only with the user's consent. **Changed:** the 새내기 튜토리얼 becomes the 새내기 가이드, with information only; the functional, non-functional, and user interface requirements are rewritten as twelve user stories, seven non-functional requirements, and twelve screen flows drawn on the app's screens. |
| 5.2 | 2026-12-04 | **Changed:** the terms, user stories and screen flows follow the app at 182df9ac. Watched interests are matched by 22 interest topics (관심 주제), which can also be chosen on 관심사. A party is made in one Quest form with a month calendar. Timetable screenshots are read only by the server's AI. Friend requests can be answered on the map. Everyone is asked again for the usage data. |
| 5.3 | 2026-12-12 | **Added:** the Tour (앱 둘러보기), a walk through the app on example screens after the profile is made, and a tour of each tab on its first visit, both of which can be replayed from 내 정보. **Changed:** the screen flows follow the app at d0176d10. The consent screen has a checkbox for each document and asks once about usage data if that box is left unticked. A new user is asked once whether to share their location. |

## 2. Project Abstract

SNU Now is a social campus map app with a built-in AI assistant for students at Seoul National University. It aims to make campus information quicker and easier to reach and to bring students together in person. Students can see where the friends sharing their location are on campus, and use parties (파티) to plan meetups and activities with friends or meet new people. Shuttle information, cafeteria menus, study spaces, and events are all available in one place. The AI assistant, SNU Now AI, finds parties and events that match what a student is looking for, and plans meals and meetups around timetables and travel times, drawing each plan on the map.

## 3. Customer

SNU Now is designed for students on Seoul National University's Gwanak campus, especially those who want to:

- Find people to join them for campus events and activities
- Meet up with friends without the back-and-forth over when and where
- Look up cafeteria menus, the shuttle, study spaces, events, and other campus information in one place

## 4. Competitive Landscape

O = offered, X = not offered.

| Feature | KakaoMap / Bump | SNUTT | 행샤 | 캠퍼스 맵 | Siksha | SNU Now |
|---|---|---|---|---|---|---|
| Friends' location sharing | O | X | X | X | X | **O** |
| Organizing meetups | X | X | X | X | X | **O** |
| Class timetable | X | O | O | X | X | **O** |
| Campus events | X | X | O | O | X | **O** |
| Cafeteria menus | X | X | X | X | O | **O** |
| Real-time shuttle location | X | X | X | X | X | **O** |
| Campus AI assistant | X | X | X | X | X | **O** |

Each of these services covers a part of campus life, such as timetables, events, cafeteria menus, or friends' locations. SNU Now brings them together in one app.

Its defining feature is SNU Now AI, a map-based AI agent. Instead of replying with text alone like a typical AI chatbot, it answers from where the user is and draws the places and routes on the map. It also weighs timetables, menus, the shuttle, and events together. Ask for "lunch with a friend" and it finds a time when everyone is free, picks a restaurant, and maps each person's way there.

SNU Now also helps people actually meet. Users can invite friends or recruit new people, settle on a time and place, and share their locations as they meet up.

## 5. Functional Requirements

### 5.1 Terms

The following terms are used throughout the rest of this document.

| Term | On screen | Meaning |
|---|---|---|
| party | 파티 | A group of users who get together for an activity, such as an event or a meal. |
| open / approval / private party | 공개 (바로 참여) / 공개 (승인 후 참여) / 비공개 | How a party admits people: an open party lets anyone in right away, an approval party requires the Leader's approval, and a private party is by invitation only. |
| Board | 게시판 | One of the four lists where open and approval parties look for members: 식사 (meals), 진로 (careers), 취미 (hobbies), and 공연 (performances). |
| step | 일정 | A single item on a party's schedule, such as attending an event or going to a café afterwards. |
| active party | 활성 파티 | The members of a party who are sharing their exact locations with each other right now. One member activates the party, and the others join by accepting. |
| Quest | 퀘스트 | An item on a user's to-do list: a party, a class, or something to do alone. Each user marks a Quest done for themselves, and it then leaves their map. |
| sharing level | 시간표만 / 지금 있는 건물 / 정확한 위치 | How much of a user's location a friend can see: only their timetable, the building they are in, or their exact location. Each side chooses a level, and the lower of the two applies to both. |
| watched interest | 관심사 | One of 22 interest topics (관심 주제) a user has chosen, or something the user has asked SNU Now AI to watch for, matched to the nearest topics. The user is notified when a matching event or party appears afterwards. Not to be confused with the interests (관심사) on a profile, which are shown but never matched. |
| Plan |  | A time, a place, and each person's way there, worked out by SNU Now AI and drawn on the map. |
| Administrator | Administrator (admin site) | A team member who reviews, publishes, and corrects events on the admin site. |

### 5.2 User stories

Every story assumes a user signed in with an SNU Google account. Its acceptance criteria are scenarios in Given-When-Then form, marked **Positive** (the expected path), **Negative** (a refusal, a failure, or no result), or **Boundary** (behavior at a limit).

#### A. Finding people to do things with

##### US-01 · Go to a campus event with others (UAT-1)

As an **SNU student**, I want to find a campus event, join a party going to it, and see my companions when we meet, so that I do not go alone and we find each other.

1. **Find an event and the parties going to it** (Positive)
   - **Given** an event published for a certain day or week, with parties going to it
   - **When** the user looks through the events for that day or week
   - **Then** the user finds the event with its time and place, and sees the parties going to it and how many places are taken in each.
2. **Join a party** (Positive)
   - **Given** an event with an open party and an approval party, both with places left
   - **When** the user joins the open party, or asks to join the approval party
   - **Then** the user becomes a member of the open party at once, but has to wait until the Leader, the member in charge, accepts the request to the approval party.
3. **Meet up in an active party** (Positive)
   - **Given** A and B are members of the same party, and both have location sharing on
   - **When** B activates the party and A then accepts
   - **Then** A shares nothing until accepting, and from then on A and B see each other's positions on the map, whether or not they are friends.
4. **Start a second party for the same event** (Negative)
   - **Given** the user is already in a party with others for an event
   - **When** the user tries to open another party for it
   - **Then** no second party is made, and the user is taken to the party they are in.
5. **Look for an event that is over** (Negative)
   - **Given** an event that has been cancelled or has ended
   - **When** the user looks for it
   - **Then** it is no longer offered anywhere in the app.

##### US-02 · Recruit people and run a party (UAT-2)

As an **SNU student**, I want to post a party, decide who joins it and end it when it is no longer needed, so that I find people to do something with.

1. **Post a party on a Board** (Positive)
   - **Given** A wants to find people for an activity
   - **When** A posts an open or approval party
   - **Then** the party appears on its Board for other users, and among A's own parties.
2. **Make a private party** (Positive)
   - **Given** A wants to do something with certain friends only
   - **When** A makes a private party and invites them
   - **Then** the party appears on no Board, and only the friends A invited are asked to join.
3. **Let people in** (Positive)
   - **Given** A has posted an approval party and an open party, both with places left
   - **When** B asks to join the approval party, or joins the open party
   - **Then** B becomes a member of the approval party only after A accepts the request, and every member then sees B in the party. B becomes a member of the open party at once.
4. **Fill the last place** (Boundary)
   - **Given** a party with one place left
   - **When** someone takes that place, and another user then tries to join
   - **Then** the second user is refused and told that the party is full, and the party never has more members than its capacity.
5. **Remove a member** (Positive)
   - **Given** B is a member of a party that A leads
   - **When** A removes B
   - **Then** B is out of the party and is told so.
6. **Leave as the Leader** (Negative)
   - **Given** the user is the Leader of a party
   - **When** the user tries to leave without ending the party or handing the role over to another member
   - **Then** the user cannot leave until they have done one or the other.
7. **End a party** (Positive)
   - **Given** A is the Leader of a party that is on a Board and has other members
   - **When** A ends the party
   - **Then** it disappears from the Board and from every member's parties, and the members are told.

##### US-03 · Find or make a party by asking SNU Now AI (UAT-4)

As an **SNU student**, I want to tell SNU Now AI in my own words what I want to do, and have it find the events and parties that fit, offer a party I could join before a new one, and set up a new one only when I confirm it, so that I need not search every list and form myself.

1. **Ask for events and parties that fit** (Positive)
   - **Given** events and parties that fit what the user wants, and others that do not
   - **When** the user asks SNU Now AI for events or parties with conditions, such as an activity, a time, places left, or being near a building
   - **Then** it presents the events and parties that meet every condition and none that breaks one. From each, the user can see its details and join or ask to join, as from its Board.
2. **Ask when there is nothing to join** (Negative)
   - **Given** parties the user cannot join, because they are private, full, already started, or ones the user is in or has asked to join, and events that are unpublished or cancelled
   - **When** the user makes a request that they would otherwise match
   - **Then** SNU Now AI presents none of them and, when nothing else fits, says so plainly.
3. **Be offered existing parties first** (Positive)
   - **Given** parties the user could join for an activity near a certain time
   - **When** the user asks SNU Now AI to recruit people for that activity at that time
   - **Then** it presents those parties first, and joins none of them for the user.
4. **Set up a new party** (Positive)
   - **Given** no existing party fits, or the user wants a new one
   - **When** the user tells SNU Now AI about the party they want
   - **Then** it proposes a party filled in from the user's words: the activity or title, the time, the place, the size, and the invited friends. The user can change the proposal, and nothing is made until the user confirms it.
5. **Leave out the activity or the day** (Negative)
   - **Given** the user wants to find or set up a party
   - **When** the user makes a request that lacks the activity or the day
   - **Then** SNU Now AI asks for what is missing instead of guessing.
6. **Name someone who is not a friend** (Negative)
   - **Given** a person who is not the user's friend
   - **When** the user asks SNU Now AI for a party with that person
   - **Then** nobody who is not the user's friend is invited.

##### US-04 · Hear about new events and parties of interest

As an **SNU student**, I want to keep the events I like on my map and be notified of new events and parties on topics I choose, so that I do not miss them or have to keep checking.

1. **Star an event** (Positive)
   - **Given** an event the user is interested in
   - **When** the user stars it
   - **Then** it stays on the user's map until it ends or is cancelled, and the user can list their starred events alone.
2. **Watch for new events and parties** (Positive)
   - **Given** the user has told SNU Now AI in their own words what to watch for, and it is now a watched interest, matched to the nearest interest topics
   - **When** an event on that topic is published or an open or approval party on it is posted, even if it is worded differently
   - **Then** the user is notified, and the event or party is marked on the map.
3. **Add a 41st watched interest** (Boundary)
   - **Given** the user already has 40 watched interests, chosen topics included
   - **When** the user asks SNU Now AI to watch for another
   - **Then** it is not added, and the user is told to remove one first.
4. **Ask to watch for something else** (Negative)
   - **Given** the user wants to know when a library seat becomes free
   - **When** the user asks SNU Now AI to watch for one
   - **Then** nothing is added, and the user is told that only events and parties can be watched for.

#### B. Meeting up with friends

##### US-05 · Become friends and share location by choice (UAT-3)

As an **SNU student**, I want to add a Friend with their agreement and share my location with them only when and where I choose, so that we can find each other on campus and my location is never shared against my decision.

1. **Become friends** (Positive)
   - **Given** A and B, who are not friends
   - **When** A sends B a friend request using B's friend ID, or a one-time invite link
   - **Then** they become friends only if B accepts.
2. **Open a used invite link** (Negative)
   - **Given** an invite link that has already been used
   - **When** someone opens it
   - **Then** it is refused, and they are told why.
3. **Stay unseen until sharing is on** (Negative)
   - **Given** a user who has friends but has not turned location sharing on
   - **When** the user and their friends open the map
   - **Then** the friends see nothing of the user, and the map still works for the user.
4. **See each other on the map** (Positive)
   - **Given** A and B, who are friends and on campus
   - **When** both have turned location sharing on
   - **Then** each sees the other's position on the map, and it follows them as they walk.
5. **Stop sharing** (Positive)
   - **Given** A and B, who see each other on the map
   - **When** A turns location sharing off, either for everyone or for B alone
   - **Then** A disappears from B's map at once.
6. **Walk off campus** (Boundary)
   - **Given** A, on campus and visible on B's map
   - **When** A crosses the edge of the campus
   - **Then** A disappears from B's map. A is told that sharing stops off campus, but B is not told why A disappeared.

##### US-06 · Choose how much each friend sees

As an **SNU student**, I want to set a sharing level for each friend and mark places where I stay hidden, so that I share only as much as I am comfortable with.

1. **Choose a sharing level for a friend** (Positive)
   - **Given** A and B, who are friends, are sharing their exact locations with each other, and are in no active party together
   - **When** A lowers the sharing level for B to the building
   - **Then** each sees only which building the other is in, even though B still allows the exact location.
2. **Stay hidden in a private zone** (Negative)
   - **Given** a user who is sharing their location and has drawn a private zone around a place on the campus map
   - **When** the user enters the zone
   - **Then** their position disappears from everyone else's map, including those of friends at the exact level and fellow members of an active party.
3. **Reach the limit of private zones** (Boundary)
   - **Given** a user with four private zones
   - **When** the user draws and saves a fifth
   - **Then** it is saved, and a sixth cannot be added until one of the five is deleted.

##### US-07 · Import a timetable from a screenshot

As an **SNU student**, I want to turn a screenshot of my timetable into one SNU Now can use, so that it knows when I am busy and where my classes are without my entering them one by one.

1. **Import a screenshot** (Positive)
   - **Given** a user who has agreed to send screenshots to an outside AI service
   - **When** the user picks a screenshot of their timetable
   - **Then** the classes found become a new timetable, which is in use right away. Each room number that matches a campus building is linked to that building.
2. **Import a picture without a timetable** (Negative)
   - **Given** a picture in which no timetable can be found
   - **When** the user tries to import it
   - **Then** they are told that no timetable was found, and nothing is saved.
3. **Import more than 15 classes** (Boundary)
   - **Given** a screenshot from which 18 classes can be read
   - **When** the user imports it
   - **Then** the first 15 classes by day and time are kept, and the user is told that 15 of the 18 were added.
4. **Switch timetables** (Positive)
   - **Given** a user with a timetable for each semester
   - **When** the user switches to another one
   - **Then** it becomes the timetable SNU Now uses, and the user can add, edit, or delete its classes by hand.

##### US-08 · Use free time between classes with SNU Now AI (UAT-5)

As an **SNU student**, I want SNU Now AI to tell me what I can do in a gap between my classes and which Friends are free for a meal, and to set up the meal, so that I need not compare timetables and walking times myself.

1. **Find something to do between classes** (Positive)
   - **Given** A, who has a gap between two of today's classes
   - **When** A asks SNU Now AI what they can do in the gap
   - **Then** it states the gap and presents only the parties and events A can reach and still be on time for the next class, or attend for at least 30 minutes. For each, A can see the time it takes to get there and the time left before the next class.
2. **Leave out parties A cannot use** (Negative)
   - **Given** parties during the gap that are full, have no known place, or are ones A has already joined or asked to join
   - **When** A asks SNU Now AI what they can do in the gap
   - **Then** none of these parties is presented. If there is nothing else A can use, it says so and presents nothing.
3. **Ask who is free for a meal** (Boundary)
   - **Given** one friend who shares exactly 15 minutes of A's free time at lunch or dinner, the least that counts, and another who is busy
   - **When** A asks who is free for it
   - **Then** SNU Now AI names the first friend but not the second.
4. **Ask about a friend's classes** (Negative)
   - **Given** a friend who is busy
   - **When** A asks SNU Now AI directly which classes the friend has, in which rooms, or why the friend is busy
   - **Then** it reveals none of these.
5. **Find a place to eat together** (Positive)
   - **Given** a friend who is free for the same meal as A
   - **When** A asks to eat with that friend
   - **Then** SNU Now AI presents restaurants serving that meal where both can eat for at least 15 minutes, with the time each person needs to get there.
6. **Set up the meal** (Positive)
   - **Given** A has chosen one of these restaurants
   - **When** A confirms it
   - **Then** a private meal party is made at that restaurant and time with the friend invited. Until A confirms, nothing is made.
7. **Find no meal possible** (Negative)
   - **Given** no free time shared with the friend, no menu that day, or no restaurant that leaves time to eat
   - **When** A asks to eat with the friend
   - **Then** SNU Now AI says so plainly and presents no restaurants.

##### US-09 · Plan a meetup on the map and get there on time

As an **SNU student**, I want SNU Now AI to work out when and where my friends and I can meet and tell us when to leave, so that we meet on time without going back and forth over the details.

1. **Get a Plan for a meetup** (Positive)
   - **Given** a user and friends who have free time in common today or within the next seven days
   - **When** the user asks SNU Now AI to plan a meetup with them
   - **Then** it offers up to five Plans, each with a place and a time that fit everyone's timetable and leave at least 15 minutes together. The place and each person's way there are drawn on the map.
2. **Change the Plan and invite friends** (Positive)
   - **Given** a Plan whose place, time, or people the user has changed, with nothing sent to the friends yet
   - **When** the user confirms it
   - **Then** a private party is made, and each friend receives an invitation that shows their own way there and that they can accept or decline.
3. **Find no time in common** (Negative)
   - **Given** a user and a friend who share no 15 minutes of free time between 09:00 and 22:00 on a certain day
   - **When** the user asks SNU Now AI to plan a meetup with the friend on that day
   - **Then** it says that they have no time in common and offers no Plan.
4. **Leave on time** (Positive)
   - **Given** a friend who has accepted the invitation and needs to travel to the meeting place
   - **When** it is time for the friend to leave
   - **Then** the friend receives a notification with the place and the travel time.

#### C. Getting campus information in one place

##### US-10 · Look up menus, the shuttle, study spaces, and the way to a place

As an **SNU student**, I want to look up cafeteria menus, the shuttle, study spaces, and the way to a place on one map or by asking SNU Now AI, so that I can decide where to go without checking several services.

1. **Look up a menu** (Positive)
   - **Given** a restaurant that is serving food today
   - **When** the user opens it on the map
   - **Then** the next meal it serves is shown with its prices, and the user can look at the menus posted for the rest of the 7 days starting today.
2. **Ask for the way to a building** (Positive)
   - **Given** a user on campus while the shuttle is running
   - **When** the user asks SNU Now AI how to get to a building
   - **Then** the route is drawn on the map with the time it takes. It includes a shuttle ride only if that is at least 3 minutes faster than walking.
3. **Find a study space closed to the user** (Negative)
   - **Given** a study space that is open only to graduate students, and an undergraduate user
   - **When** the user looks up the study spaces in its building on the map
   - **Then** that space is shown faded, with a note that it is for graduate students.
4. **Reach the end of shuttle hours** (Boundary)
   - **Given** the shuttle's operating hours, weekdays from 08:00 to 21:00
   - **When** a user turns on the shuttle on the map on a weekday just before 21:00, and another does so at 21:00
   - **Then** the first sees the stops, the route, and the buses on the move, and the second is told that the shuttle is not running.

##### US-11 · Book a seat or a group study room at the 관정도서관

As an **SNU student**, I want to find and book a seat or a group study room at the 관정도서관 through SNU Now AI, so that I have a place to study, alone or with friends.

1. **Book a seat** (Positive)
   - **Given** a user logged in to the library within the app, for whom SNU Now AI has suggested a free seat and a time
   - **When** the user confirms the booking
   - **Then** the seat is booked and becomes a Quest for the user alone, and the user is told to confirm it at the library's kiosk within 30 minutes.
2. **Agree on a group study room** (Positive)
   - **Given** a user booking a room with friends in a private party. Each friend is asked to let their registered name and student number be used for this booking, and only one has yet to answer.
   - **When** that friend agrees, and the group is large enough for the room
   - **Then** the booker is notified that the room can now be booked. Nothing is booked until the booker confirms.
3. **Be one person short** (Boundary)
   - **Given** a room for four to six people, and a booker whose two invited friends have both agreed
   - **When** the booker opens the booking
   - **Then** the room cannot be booked, and the booker is told that one more person is needed.
4. **Cancel a booking** (Positive)
   - **Given** a user who has booked a seat or a room
   - **When** the user asks SNU Now AI to cancel it and confirms
   - **Then** the booking is canceled.
5. **Ask for a seat for tomorrow** (Negative)
   - **Given** a user logged in to the library within the app
   - **When** the user asks SNU Now AI for a seat for tomorrow
   - **Then** nothing is booked, and the user is told that seats can be booked only on the day itself.

##### US-12 · Read the guide to campus life for new students (새내기 가이드)

As an **SNU student new to campus**, I want a guide to everyday matters such as student IDs, lost and found, and the health clinic, so that I know what to do and where to go without having to ask around.

1. **Read about a topic** (Positive)
   - **Given** a student admitted this year, for whom the guide is on from the start and its topics are marked on the map
   - **When** the student opens a topic
   - **Then** the guide shows what to do and where, with the available details, such as opening hours, phone numbers, and official websites, and can show the way there.
2. **Add a topic to Quests** (Positive)
   - **Given** a topic that is not among the user's Quests
   - **When** the user adds it
   - **Then** it becomes a Quest for the user alone, with the topic's steps and places filled in and no time set.
3. **Open a topic already added** (Negative)
   - **Given** a topic that the user has already added to their Quests
   - **When** the user opens the topic again
   - **Then** it cannot be added a second time.
4. **Turn the guide off** (Positive)
   - **Given** a user with the guide on and one of its topics among their Quests
   - **When** the user turns the guide off
   - **Then** its topics disappear from the map, and the Quest they added stays.

## 6. Non-functional Requirements

#### A. Performance and accuracy

##### NFR-01 · Live location

1. While a user shares their location, it is updated about every 5 seconds with the app open, and about every 30 seconds with the phone locked (Android only).
2. When friends share their exact locations, each update reaches their maps within 2 seconds.

##### NFR-02 · Response time

1. The map appears within 3 seconds of opening the app.
2. SNU Now AI spends at most 30 seconds on each message.

##### NFR-03 · Accurate and up-to-date information

1. Shuttle positions are collected every 15 seconds during service hours, menus twice a day, and university events every 6 hours.
2. At least 70% of estimated walking times are within 2 minutes of the actual time.

#### B. Privacy and security

##### NFR-04 · Privacy

1. Only a user's latest location is stored, for at most 10 minutes, and no location history is kept.
2. Timetable screenshots and usage data are sent to outside services only with the user's consent.
3. The library login stays on the user's phone.

##### NFR-05 · Security

1. Only SNU Google accounts can sign in, and each account stays signed in on one phone at a time.
2. The database is encrypted at rest.

#### C. Reliability and usability

##### NFR-06 · Reliability

1. When a lost connection returns, the app reconnects and fetches what changed in the meantime.
2. If collecting menus or events fails, the information collected earlier remains available.
3. A party never exceeds its capacity, even when several people try to join at once.

##### NFR-07 · Usability

1. The app runs on Android and iOS, with push notifications on Android only.
2. The app is in Korean and explains why a request was refused.

## 7. User Interface Requirements

Section 7.1 maps the whole app, and section 7.2 follows each flow on real screens. In each figure, a grey line under a screen's title says what the page is for, and the notes under the screen add other actions, limits, and failures.

![Legend](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/legend.png)

### 7.1 Overview

The map shows the screens and the input that opens each one, from sign-in to the five tabs and beyond.

![Map of the app](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.3/overview.png)

These failures apply to all or most screens, and the flows do not repeat them:

1. **Nothing to show:** a list or page that cannot be loaded shows "불러오지 못했어요", and "다시 시도" loads it again. An empty list says so in one line.
2. **Action not carried out:** a short message appears at the bottom for three seconds. It gives the reason if there is one to show, such as "자리가 다 찼어요". Otherwise, it usually asks the user to try again.
3. **Signed out:** when the session ends, the app returns to the sign-in screen. If the account signed in on another phone, a dialog says "다른 기기에서 로그인했어요".
4. **Restart:** if a screen breaks down, the app shows "문제가 생겼어요", and "다시 시도" starts it again.

### 7.2 Screen flows

#### Getting started

##### UI-01 · Get started

The first time the app opens, the user signs in with an SNU Google account, agrees to the terms, and makes a profile. On the map, the app asks once whether to share the user's location, offers the Tour (a short walk through the app on example screens), and then shows three optional setup cards.

![UI-01 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.3/ui-01.png)

#### A. Finding people to do things with

##### UI-02 · Go to a campus event with others (US-01)

Starting from the 행사 tab, the user finds an event, picks one of the parties going to it, and joins or asks to join. Once the party is active, the members who accepted find each other on the map.

![UI-02 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.2/ui-02.png)

##### UI-03 · Recruit people and run a party (US-02)

The user makes a party in the Quest form from the 파티 tab and finds it under 내 파티. As its Leader, the user lets people in, invites friends and can hand the party over. The flow ends when the Leader ends the party.

![UI-03 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.2/ui-03.png)

##### UI-04 · Find or make a party by asking SNU Now AI (US-03)

The user types a request into the SNU Now AI input on the 지도 tab. SNU Now AI lists the parties that fit, and the user joins one, or it proposes a new party that is made only when the user confirms it.

![UI-04 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/ui-04.png)

##### UI-05 · Hear about new events and parties of interest (US-04)

The user stars events in the 행사 tab, chooses interest topics under 관심사, and asks SNU Now AI on the 지도 tab to watch for new events and parties. The flow ends with the list of watched interests and with Notifications, where each match arrives.

![UI-05 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.2/ui-05.png)

#### B. Meeting up with friends

##### UI-06 · Become friends and choose what they see (US-05, US-06)

The user adds friends from "친구 관리" on the 내 정보 tab, by friend ID or with an invite link, and answers requests there or in the friend panel on the 지도 tab. Under "위치 공유" there, the user decides whether to share their location, how much each friend sees, and where it stays hidden.

![UI-06 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.2/ui-06.png)

##### UI-07 · Import a timetable from a screenshot (US-07)

On the 내 정보 tab, the user fills the timetable card by importing a screenshot of their timetable, read by an outside AI service, or by adding classes by hand. The imported timetable is put in use at once, and the user can switch between saved timetables.

![UI-07 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements-5.2/ui-07.png)

##### UI-08 · Use free time between classes with SNU Now AI (US-08)

On the 지도 tab, the user asks SNU Now AI what fits between classes, who is free for a meal, or where to eat. The flow ends with a meal planned for the user alone, or with a private meal party and friends invited.

![UI-08 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/ui-08.png)

##### UI-09 · Plan a meetup and get there on time (US-09)

The user asks to meet a friend from the friend card on the 지도 tab and gets a Plan with a place and a time. Sending it invites the friend, who accepts or declines, and both are told when to leave.

![UI-09 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/ui-09.png)

#### C. Getting campus information in one place

##### UI-10 · Look up menus, the shuttle, study spaces, and the way (US-10)

On the 지도 tab, the user turns on layers for restaurants, study spaces, or the shuttle and taps a mark to see its details. To learn the way to a building, the user asks SNU Now AI and can keep the way on the map.

![UI-10 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/ui-10.png)

##### UI-11 · Book a seat or a group study room at the 관정도서관 (US-11)

The user asks SNU Now AI on the 지도 tab for a seat or a group study room, logs in to the library, and books it. A room needs enough friends who agree to share their details. A seat is confirmed at the library's kiosk.

![UI-11 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/ui-11.png)

##### UI-12 · Read the 새내기 가이드 (US-12)

On the 지도 tab, the user opens the 새내기 가이드, picks a topic, and reads what to do and where. From the topic, the user can find the way there or add the topic as a Quest. The guide can be turned off at any time.

![UI-12 flow](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/requirements/ui-12.png)
