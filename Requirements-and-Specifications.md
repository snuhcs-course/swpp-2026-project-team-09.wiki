# SNU Now: Requirements and Specifications

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version: 6.0 ·** **Describes:** commit a67c9817 on main · **Last updated:** 2026-12-13

**Contents**

1. [Document Revision History](#1-document-revision-history)  
2. [Project Abstract](#2-project-abstract)  
3. [Customer](#3-customer)  
4. [Competitive Landscape](#4-competitive-landscape)  
5. [Functional Requirements](#5-functional-requirements)  
6. [Non-functional Requirements](#6-non-functional-requirements)  
7. [User Interface Requirements](#7-user-interface-requirements)

## 1. Document Revision History

| Version | Date | Key changes |
| ----- | ----- | ----- |
| 0.1 | 2026-09-28 | Initial draft, written before implementation. |
| 1.0 | 2026-10-09 | Rewritten to match the Iteration 1 prototype. **Added:** friends by friend ID or Invite Link, onboarding, and consent. **Changed:** recruiting for a party is separated from sharing location in an active party. |
| 2.0 | 2026-10-22 | **Added:** the SNU Now AI assistant, a timetable read from a screenshot, and party steps and invitations. **Changed:** a private party replaces the meetup between friends. |
| 3.0 | 2026-11-06 | **Added:** parties and meals in free time with SNU Now AI, a guide for new students, library seat booking, notifications, and the study space layer. |
| 4.0 | 2026-11-20 | **Added:** SNU Now AI answers drawn on the map with Plans and invitations, push notifications, starred events and watched interests, a location-sharing level for each friend, Private Zones, and a tour of the tabs. **Changed:** timetable screenshots are read by the server's AI. **Retired:** the chat sheet, AI 매칭, and 파티 채팅. |
| 5.0 | 2026-12-01 | **Changed:** the abstract, customer, and competitive landscape sections. |
| 5.1 | 2026-12-02 | **Added:** usage data, sent only with the user's consent. **Changed:** the guide for new students gives information only. The requirements are rewritten as 12 user stories, seven non-functional requirements, and 12 screen flows. |
| 5.2 | 2026-12-04 | **Changed:** the terms, user stories, and screen flows follow the current app. Watched interests use 22 interest topics, and users can answer friend requests on the map. |
| 5.3 | 2026-12-12 | **Added:** the Tour on example screens, and a short tour of each tab. **Changed:** the screen flows follow the current app. A new user is asked once whether to share their location. |
| 6.0 | 2026-12-13 | **Added:** a summary at the start of each main section, a story map with priorities, the Tour as US-13, the reason for each non-functional requirement, and a target for the quality of SNU Now AI's answers. **Changed:** the abstract, the customer section, the overview of the screens, and the acceptance scenarios, which follow the current app. |

## 2. Project Abstract

SNU Now is a map-based AI agent for social life on campus, built for students on Seoul National University's Gwanak campus. Meeting people on campus takes more work than it should: it is hard to tell when and where friends are free, to gather campus information scattered across many apps, and to find company for an event. SNU Now puts friends, timetables, and campus data on one map and adds SNU Now AI, an agent that answers on that map. A student asks in their own words, such as "Where can I have lunch with a friend before my 14:00 class?", and SNU Now AI finds a time when both are free, picks a restaurant that is serving, and draws each person's way there. The same map shows friends who choose to share their location, the shuttle, study spaces, and campus events. Parties let students gather for an event, a meal, or a hobby, with friends or with new people, and share their exact locations while they meet. SNU Now AI can also find a party to join or set up a new one, book a seat at the 관정도서관, and watch for new events on topics the student cares about. New students get a guide to everyday campus matters.

## 3. Customer

SNU Now serves students on Seoul National University's Gwanak campus, a large campus where classes, meals, and friends are often a long walk apart. All students need campus information, and many want company for meals and events. The stories follow four customer types.

* **New students**, who do not yet know where things are: the 새내기 가이드, the map, and directions from SNU Now AI (US-10, US-12, US-13).  
* **Students between classes** who want to use a gap well: free time, menus, study spaces, and library seats (US-08, US-10, US-11).  
* **Friends who meet often and want to skip** the back-and-forth over when and where: location sharing by choice, plans drawn on the map, and invitations (US-05 to US-09).  
* **Students looking for company** for an event, a meal, or a hobby: parties to browse and parties found by SNU Now AI (US-01 to US-04).

Sign-in is limited to SNU Google accounts, so every party member belongs to the university. The app is in Korean, the language of most of its customers. English for exchange students is left as a later extension.

## 4. Competitive Landscape

Each existing service covers one part of campus life. SNU Now is the only one that combines them on one map and answers questions about them with a map-based AI agent.

The highlighted row is offered in full by SNU Now alone.

| Feature | 카카오맵 | SNUTT | 행샤 | 서울대캠퍼스 맵 | 식샤 | 서울대학교 앱 | 에브리타임 | SNU Now |
| ----- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Campus map | O | X | X | O | X | X | X | **O** |
| Friends' location sharing | O | X | X | X | X | X | X | **O** |
| Class timetable | X | O | O | X | X | X | O | **O** |
| Campus events | X | X | O | △ | X | X | X | **O** |
| Restaurant menus | X | X | X | X | O | O | X | **O** |
| Real-time shuttle location | X | X | X | X | X | O | X | **O** |
| Recruiting people to meet | X | X | X | X | X | X | O | **O** |
| AI agent | O | X | X | X | X | O | X | **O** |
| **Map-based AI agent** | △ | X | X | X | X | X | X | **O** |

△ marks partial support. 서울대 캠퍼스 맵 has an events section, but nothing is posted there. The AI in 카카오맵 recommends places to one user and can show them on a map, but it does not plan with friends.

Planning with friends on the map is what sets SNU Now AI, a map-based AI agent, apart. It starts from where the user and their friends are, weighs timetables, menus, the shuttle, and events together, and draws the places and routes on the map. Ask for "lunch with a friend," and it finds a time when everyone is free, picks a restaurant, and maps each person's way there.

SNU Now also helps people actually meet. Users can invite friends or recruit new people, settle on a time and place, and share their locations as they meet up.

The need is current: in December 2026, Meta was reported to be preparing IRL (In Real Life), an app for finding local events and making plans with friends offline. SNU Now pursues the same goal on one campus, with an AI agent that plans on the map.

## 5. Functional Requirements

**In short:** SNU Now has 13 user stories in four groups, which follow the needs of the customer types in Section 3. The five UAT stories, fixed in Iteration 3, are the Must stories, and six stories are answered by SNU Now AI.

### 5.1 Terms

The following terms are used throughout the rest of this document.

| Term | On screen | Meaning |
| ----- | ----- | ----- |
| Quest | 퀘스트 | Something a user sets out to do, such as a class, a meal, or an event. A Quest is done alone or together as a party, and each user marks their own as done. |
| Party | 파티 | A Quest that users do together, with friends or with people recruited on a Board. Its Leader is the member in charge. |
| Open / approval / private party | 공개 (바로 참여) / 공개 (승인 후 참여) / 비공개 | How a party admits people: an open party lets anyone join right away, an approval party needs its Leader's approval, and a private party is by invitation only. |
| Board | 게시판 | One of the four lists where open and approval parties look for members: 식사 (meals), 진로 (careers), 취미 (hobbies), and 공연 (performances). |
| Step | 일정 | One part of a Quest, such as attending an event or going to a café afterward. |
| Active party | 활성 파티 | A party whose members are sharing their exact locations right now. One member activates it, and the others join by accepting. |
| Sharing level | 시간표만 / 지금 있는 건물 / 정확한 위치 | How much of a user's location a friend can see: only their timetable, the building they are in, or their exact location. Each side chooses a level, and the lower of the two applies to both. |
| Watched interest | 관심사 | A topic the user wants to hear about: one of 22 interest topics (관심 주제), or anything the user asked SNU Now AI to watch for. The user is notified when a matching event or party appears. |
| Plan | 계획 | What SNU Now AI works out and draws on the map for a meetup: a time, a place, and each person's route. |
| Tour | 앱 둘러보기 | A walk through the app on example screens, offered after the profile is made. Nothing done in it reaches anyone else. |

### 5.2 The stories at a glance

Figure 1 groups the stories and marks their priority. A **Must** story is one the app cannot ship without. The five UAT stories cover the two promises of the abstract (finding company and meeting friends) and include asking SNU Now AI as the quick way to both. A **Should** story extends a Must story or saves a step, and the app still works without it.

Every story assumes a user signed in with an SNU Google account. Each story's acceptance criteria are scenarios in Given-When-Then form, marked **Positive** (the expected path), **Negative** (a refusal, a failure, or no result), or **Boundary** (behavior at a limit).

![Figure 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-01.png)

**Figure 1.** The 13 user stories by group, showing each story's priority, UAT number, and screen flow.

### 5.3 Finding people to do things with

These four stories serve students looking for company. US-01 and US-02 are the manual paths through the 행사 and 파티 tabs. US-03 does the same by asking SNU Now AI, and US-04 brings new events and parties to the student.

##### US-01 · Go to a campus event with others (UAT-1)

As an **SNU student**, I want to find a campus event, join a party going to it, and see my companions when we meet, so that I do not go alone and we can find each other.

1. **Find an event and the parties going to it** (Positive)  
   * **Given** an event published for a certain day or week, with parties going to it  
   * **When** the user looks through the events for that day or week  
   * **Then** the user finds the event with its time and place, and sees the parties going to it and how many places are taken in each.  
2. **Join a party** (Positive)  
   * **Given** an event with an open party and an approval party, both with open places  
   * **When** the user joins the open party, or asks to join the approval party  
   * **Then** the user joins the open party at once but must wait for the Leader, the member in charge, to accept the request to join the approval party.  
3. **Meet up in an active party** (Positive)  
   * **Given** A and B are members of the same party, and both have turned location sharing on  
   * **When** B activates the party, and A then accepts  
   * **Then** A shares nothing until accepting, and from then on A and B see each other's positions on the map, whether or not they are friends.  
4. **Start a second party for the same event** (Negative)  
   * **Given** the user is already in a party with others for an event  
   * **When** the user tries to open another party for it  
   * **Then** the app makes no second party and takes the user to their current party.  
5. **Look for an event that is over** (Negative)  
   * **Given** an event that has been canceled or has ended  
   * **When** the user looks for it  
   * **Then** it is no longer offered anywhere in the app.

##### US-02 · Recruit people and run a party (UAT-2)

As an **SNU student**, I want to post a party, decide who joins it, and end it when it is no longer needed, so that I find people to do something with.

1. **Post a party on a Board** (Positive)  
   * **Given** A wants to find people for an activity  
   * **When** A posts an open or approval party  
   * **Then** the party appears on its Board for other users, and among A's own parties.  
2. **Make a private party** (Positive)  
   * **Given** A wants to do something with certain friends only  
   * **When** A makes a private party and invites them  
   * **Then** the party appears on no Board, and only the friends A invited are asked to join.  
3. **Let people in** (Positive)  
   * **Given** A has posted an approval party and an open party, both with open places  
   * **When** B asks to join the approval party, or joins the open party  
   * **Then** B becomes a member of the approval party only after A accepts the request, and every member then sees B in the party. B becomes a member of the open party at once.  
4. **Fill the last place** (Boundary)  
   * **Given** a party with one place left  
   * **When** someone takes that place, and another user then tries to join  
   * **Then** the second user is refused and told that the party is full, and the party never has more members than its capacity.  
5. **Remove a member** (Positive)  
   * **Given** B is a member of a party that A leads  
   * **When** A removes B  
   * **Then** B is removed from the party and notified.  
6. **Leave as the Leader** (Negative)  
   * **Given** the user is the Leader of a party  
   * **When** the user tries to leave without ending the party or handing the role over to another member  
   * **Then** the party is never left without a Leader: the user ends it, or the role passes to another member first.  
7. **End a party** (Positive)  
   * **Given** A is the Leader of a party that is on a Board and has other members  
   * **When** A ends the party  
   * **Then** it disappears from the Board and from every member's parties, and the members are told.

##### US-03 · Find or make a party by asking SNU Now AI (UAT-4)

As an **SNU student**, I want to tell SNU Now AI in my own words what I want to do, and have it find the events and parties that fit, offer a party I could join before a new one, and set up a new one only when I confirm it, so that I need not search every list and form myself.

1. **Ask for events and parties that fit** (Positive)  
   * **Given** events and parties that fit what the user wants, and others that do not fit  
   * **When** the user asks SNU Now AI for events or parties with conditions, such as an activity, a time, places left, or being near a building  
   * **Then** it presents the events and parties that meet every condition and none that break one. From each, the user can see its details and join it or ask to join it, as from its Board.  
2. **Ask when there is nothing to join** (Negative)  
   * **Given** parties the user cannot join, because they are private, full, past their time, or ones the user is in or has asked to join, and events that are unpublished or canceled  
   * **When** the user asks for something they would otherwise match  
   * **Then** SNU Now AI presents none of them and, when nothing else fits, says so plainly.  
3. **Be offered existing parties first** (Positive)  
   * **Given** parties the user could join for an activity near a certain time  
   * **When** the user asks SNU Now AI to recruit people for that activity at that time  
   * **Then** it presents those parties first, and joins none of them for the user.  
4. **Set up a new party** (Positive)  
   * **Given** no existing party fits, or the user wants a new one  
   * **When** the user tells SNU Now AI about the party they want  
   * **Then** it shows a party on the map, filled in from the user's words and completed with what they left out, such as a time everyone can make. The user can ask for changes, and nothing is made until the user confirms it.  
5. **Leave out the activity and the day** (Negative)  
   * **Given** the user wants to find or set up a party  
   * **When** the user makes a request that names neither the activity nor the day  
   * **Then** SNU Now AI asks for what is missing instead of guessing.  
6. **Name someone who is not a friend** (Negative)  
   * **Given** a person who is not the user's friend  
   * **When** the user asks SNU Now AI for a party with that person  
   * **Then** nobody who is not the user's friend is invited.

##### US-04 · Hear about new events and parties of interest

As an **SNU student**, I want to keep the events I like on my map and be notified of new events and parties on topics I choose, so that I neither miss them nor have to keep checking.

1. **Star an event** (Positive)  
   * **Given** an event the user is interested in  
   * **When** the user stars it  
   * **Then** it stays on the user's map until it ends or is canceled, and the user can show only their starred events.  
2. **Watch for new events and parties** (Positive)  
   * **Given** the user has told SNU Now AI in their own words what to watch for, and SNU Now AI has saved it as a watched interest matched to the nearest interest topics  
   * **When** an event on that topic is published, or an open or approval party on it is posted, even if it is worded differently  
   * **Then** the user is notified, and the event or party is marked on the map.  
3. **Add a 41st watched interest** (Boundary)  
   * **Given** the user already has 40 watched interests, chosen topics included  
   * **When** the user asks SNU Now AI to watch for another  
   * **Then** it is not added, and the user is told to remove one first.  
4. **Ask to watch for something else** (Negative)  
   * **Given** the user wants to know when a library seat becomes free  
   * **When** the user asks SNU Now AI to watch for one  
   * **Then** nothing is added, and the user is told that only events and parties can be watched for.

### 5.4 Meeting up with friends

These five stories serve friends who want to meet. US-05 and US-06 decide what friends can see of each other, US-07 tells SNU Now when the user is busy, and US-08 and US-09 use all of this to set up meals and meetups.

##### US-05 · Become friends and share location by choice (UAT-3)

As an **SNU student**, I want to add a friend with their agreement and share my location with them only when and where I choose, so that we can find each other on campus and my location is never shared against my decision.

1. **Become friends** (Positive)  
   * **Given** A and B, who are not friends  
   * **When** A sends B a friend request using B's friend ID, or a one-time Invite Link  
   * **Then** they become friends only if B accepts.  
2. **Open a used Invite Link** (Negative)  
   * **Given** an Invite Link that has already been used  
   * **When** someone opens it  
   * **Then** it is refused, and they are told why.  
3. **Stay unseen until sharing is on** (Negative)  
   * **Given** a user who has friends but has not turned location sharing on  
   * **When** the user and their friends open the map  
   * **Then** the friends see nothing of the user, and the map still works for the user.  
4. **See each other on the map** (Positive)  
   * **Given** A and B, who are friends, are on campus, and allow each other their exact location  
   * **When** both have turned location sharing on  
   * **Then** each sees the other's position on the map, and it follows them as they walk.  
5. **Stop sharing** (Positive)  
   * **Given** A and B, who see each other on the map  
   * **When** A turns location sharing off, either for everyone or for B alone  
   * **Then** A disappears from B's map at once.  
6. **Walk off campus** (Boundary)  
   * **Given** A, on campus and visible on B's map  
   * **When** A crosses the edge of the campus  
   * **Then** A disappears from B's map. A is told that sharing stops off campus, but B is not told why A disappeared.

##### US-06 · Choose how much each friend sees

As an **SNU student**, I want to set a sharing level for each friend and mark places where I stay hidden, so that I share only as much as I am comfortable with.

1. **Choose a sharing level for a friend** (Positive)  
   * **Given** A and B, who are friends, share their exact locations, and are in no active party together  
   * **When** A lowers the sharing level for B to the building  
   * **Then** each sees only which building the other is in, even though B still allows the exact location.  
2. **Stay hidden in a Private Zone** (Negative)  
   * **Given** a user who is sharing their location and has drawn a Private Zone around a place on the campus map  
   * **When** the user enters the zone  
   * **Then** their position disappears from everyone else's maps, including those of friends at the exact-location level and fellow members of an active party.  
3. **Reach the limit of Private Zones** (Boundary)  
   * **Given** a user with four Private Zones  
   * **When** the user draws and saves a fifth  
   * **Then** it is saved, and the user cannot add a sixth until one of the five is deleted.

##### US-07 · Import a timetable from a screenshot

As an **SNU student**, I want to turn a screenshot of my timetable into one SNU Now can use, so that it knows when I am busy and where my classes are without manual entry.

1. **Import a screenshot** (Positive)  
   * **Given** a user who has agreed to send screenshots to an outside AI service  
   * **When** the user picks a screenshot of their timetable  
   * **Then** the classes found become a new timetable that takes effect right away. Each room number that matches a campus building is linked to that building.  
2. **Import a picture without a timetable** (Negative)  
   * **Given** a picture in which no timetable can be found  
   * **When** the user tries to import it  
   * **Then** they are told that no timetable was found, and nothing is saved.  
3. **Import more than 15 classes** (Boundary)  
   * **Given** a screenshot from which 18 classes can be read  
   * **When** the user imports it  
   * **Then** the first 15 classes by day and time are kept, and the user is told that 15 of the 18 were added.  
4. **Switch timetables** (Positive)  
   * **Given** a user with two saved timetables  
   * **When** the user switches to another one  
   * **Then** it becomes the timetable SNU Now uses, and the user can add, edit, or delete its classes by hand.

##### US-08 · Use free time between classes with SNU Now AI (UAT-5)

As an **SNU student**, I want SNU Now AI to tell me what I can do in a gap between my classes and which friends are free for a meal, and to set up the meal, so that I do not have to compare timetables and walking times myself.

1. **Find something to do between classes** (Positive)  
   * **Given** A, who has a gap between two of today's classes  
   * **When** A asks SNU Now AI what they can do in the gap  
   * **Then** it states the gap and shows only the parties and events A can reach and still make the next class on time, or attend for at least 30 minutes. For each, A can see how long it takes to get there and how long A can stay.  
2. **Leave out parties A cannot use** (Negative)  
   * **Given** parties during the gap that are full, have no known place, or are ones A has already joined or asked to join  
   * **When** A asks SNU Now AI what they can do in the gap  
   * **Then** none of these parties is presented. If there is nothing else A can use, it says so and presents nothing.  
3. **Ask who is free for a meal** (Boundary)  
   * **Given** one friend who shares exactly 15 minutes of A's free time at lunch or dinner, the least that counts, and another who is busy  
   * **When** A asks who is free for it  
   * **Then** SNU Now AI names the first friend but not the second.  
4. **Ask about a friend's classes** (Negative)  
   * **Given** a busy friend  
   * **When** A asks SNU Now AI directly which classes the friend has, in which rooms, or why the friend is busy  
   * **Then** it reveals neither the course nor the room, only that the friend is in class and until when.  
5. **Find a place to eat together** (Positive)  
   * **Given** a friend who is free for the same meal as A  
   * **When** A asks to eat with that friend  
   * **Then** SNU Now AI presents restaurants serving that meal where both can eat for at least 15 minutes, with each person's travel time.  
6. **Set up the meal** (Positive)  
   * **Given** A has chosen one of these restaurants  
   * **When** A confirms it  
   * **Then** a private meal party is made at that restaurant and time, and the friend is invited. Until A confirms, nothing is made.  
7. **Find no meal possible** (Negative)  
   * **Given** no free time shared with the friend, no menu that day, or no restaurant that leaves time to eat  
   * **When** A asks to eat with the friend  
   * **Then** SNU Now AI says so plainly and presents no restaurants.

##### US-09 · Plan a meetup on the map and get there on time

As an **SNU student**, I want SNU Now AI to work out when and where my friends and I can meet and tell us when to leave, so that we meet on time without going back and forth over the details.

1. **Get a Plan for a meetup** (Positive)  
   * **Given** a user and friends who have free time in common today or within the next seven days  
   * **When** the user asks SNU Now AI to plan a meetup with them  
   * **Then** it offers up to five Plans, each with a place and a time that fit everyone's timetable and give them at least 15 minutes together. The map shows the place and each person's way there.  
2. **Change the Plan and invite friends** (Positive)  
   * **Given** a Plan whose place, time, or people the user has changed, with nothing sent to the friends yet  
   * **When** the user confirms it  
   * **Then** SNU Now makes a private party, and each friend receives an invitation with their own way there, which they can accept or decline.  
3. **Find no time in common** (Negative)  
   * **Given** a user and a friend who do not share 15 minutes of free time between 09:00 and 22:00 on a certain day  
   * **When** the user asks SNU Now AI to plan a meetup with the friend on that day  
   * **Then** it says that they have no time in common, or no place where they can be together for 15 minutes, and offers no Plan.  
4. **Leave on time** (Positive)  
   * **Given** a friend who has accepted the invitation and needs to travel to the meeting place  
   * **When** it is time for the friend to leave  
   * **Then** the friend receives a notification with the place and the travel time.

### 5.5 Getting campus information in one place

These three stories serve every student deciding where to go next. They are answered on the map or by SNU Now AI, with no party or friend needed.

##### US-10 · Look up menus, the shuttle, study spaces, and the way to a place

As an **SNU student**, I want to look up restaurant menus, the shuttle, study spaces, and directions on one map or by asking SNU Now AI, so that I can decide where to go without checking several services.

1. **Look up a menu** (Positive)  
   * **Given** a restaurant that is serving food today  
   * **When** the user opens it on the map and taps 메뉴 보기  
   * **Then** the next meal it serves is shown with its prices, and the user can look at the menus posted for the seven days starting today.  
2. **Ask for the way to a building** (Positive)  
   * **Given** a user on campus while the shuttle is running  
   * **When** the user asks SNU Now AI how to get to a building  
   * **Then** the map shows the route and its travel time. It includes a shuttle ride only if that is at least 3 minutes faster than walking.  
3. **Find a study space the user may not use** (Negative)  
   * **Given** a study space that is open only to one college's students or to graduate students, and a user who is not one of them  
   * **When** the user looks up the study spaces in that building on the map  
   * **Then** that space is shown faded, and tapping it shows who may use it, such as "경영대학 학생만 사용할 수 있어요".  
4. **Reach the end of shuttle hours** (Boundary)  
   * **Given** the shuttle's operating hours, weekdays from 08:00 to 21:00  
   * **When** a user turns on the shuttle layer on the map on a weekday just before 21:00, and another does so at 21:00  
   * **Then** the first sees the stops, the route, and the moving buses, and the second is told that the shuttle is not running.

##### US-11 · Book a seat or a group study room at the 관정도서관

As an **SNU student**, I want to find and book a seat or a group study room at the 관정도서관 through SNU Now AI, so that I have a place to study, alone or with friends.

1. **Book a seat** (Positive)  
   * **Given** a user signed in to the library within the app, for whom SNU Now AI has suggested a free seat and a time  
   * **When** the user confirms the booking  
   * **Then** the seat is booked and becomes a Quest for the user alone, and the user is told to confirm it at the library's kiosk within 30 minutes of the seat's start time.  
2. **Agree on a group study room** (Positive)  
   * **Given** a user booking a room with friends in a private party, where each friend is asked to let their registered name and student number be used for this booking, and one friend has yet to answer  
   * **When** that friend agrees, and the group is large enough for the room  
   * **Then** the booker is notified that the room can now be booked. Nothing is booked until the booker confirms.  
3. **Be one person short** (Boundary)  
   * **Given** a room for four to six people, and a booker who invited three friends, two of whom have agreed  
   * **When** the booker opens the booking  
   * **Then** the room cannot be booked, and the booker is told that one more person is needed.  
4. **Cancel a booking** (Positive)  
   * **Given** a user who has booked a seat or a room  
   * **When** the user asks SNU Now AI to cancel it and confirms  
   * **Then** the booking is canceled.  
5. **Ask for a seat for tomorrow** (Negative)  
   * **Given** a user signed in to the library within the app  
   * **When** the user asks SNU Now AI for a seat for tomorrow  
   * **Then** nothing is booked, and the user is told that seats can be booked only on the day itself.

##### US-12 · Read the guide to campus life for new students (새내기 가이드)

As an **SNU student new to campus**, I want a guide to everyday matters such as student IDs, lost and found, and the health clinic, so that I know what to do and where to go without having to ask around.

1. **Read about a topic** (Positive)  
   * **Given** a student admitted this year or an exchange student, who has the guide turned on from the start, shown as a 새내기 가이드 button on the map  
   * **When** the student opens a topic  
   * **Then** the guide shows what to do and where, with the available details, such as opening hours, phone numbers, and official websites, and can show the way there.  
2. **Add a topic to Quests** (Positive)  
   * **Given** a topic that is not among the user's Quests  
   * **When** the user adds it  
   * **Then** it becomes a Quest for the user alone, with the topic's steps and places filled in and no time set.  
3. **Open a topic already added** (Negative)  
   * **Given** a topic that the user has already added to their Quests  
   * **When** the user opens the topic again  
   * **Then** it cannot be added a second time.  
4. **Turn the guide off** (Positive)  
   * **Given** a user with the guide on and one of its topics among their Quests  
   * **When** the user turns the guide off  
   * **Then** the guide disappears from the map, and the Quest the user added stays.

### 5.6 Getting started

This story covers the first minutes in the app, before the stories above are used.

##### US-13 · Learn the app with the Tour

As a **new user**, I want to try the main features on example screens before I use them for real, so that I learn the app without accidentally sending anything to anyone.

1. **Take the Tour after making a profile** (Positive)  
   * **Given** a user who has just made their profile  
   * **When** the user starts the Tour  
   * **Then** it goes through four chapters (the map, asking SNU Now AI, Quests, and parties) in 14 steps on example screens, and nothing done in it reaches anyone else.  
2. **Skip the Tour** (Negative)  
   * **Given** the Tour on the screen  
   * **When** the user taps "건너뛰기"  
   * **Then** the Tour ends, and nothing from it is kept.  
3. **See it again** (Positive)  
   * **Given** a user who has finished or skipped the Tour  
   * **When** the user opens "앱 둘러보기" on 내 정보  
   * **Then** the user can replay the whole Tour or the short tour of one tab.

## 6. Non-functional Requirements

**In short:** Seven non-functional requirements say how fast, accurate, private, dependable, and usable SNU Now must be. Each one below gives its targets and why they matter.

### 6.1 Performance and accuracy

Locations, answers, and campus data must arrive quickly and be accurate.

##### NFR-01 · Live location

1. While a user shares their location, it is updated about every 5 seconds with the app open, and about every 30 seconds with the phone locked (Android only).  
2. When friends share their exact locations, each update reaches the other's map within 2 seconds.

**Why:** friends walking to meet each other need a dot that keeps up with them. At walking pace, 5 seconds is about 7 meters, and updating every 30 seconds with the phone locked saves battery.

##### NFR-02 · Response time

1. The map appears within 3 seconds of opening the app.  
2. SNU Now AI answers each message within 20 seconds.  
3. The main server answers 99% of requests within 500 ms.

**Why:** a student often asks between classes with a few minutes to spare, and a slow answer goes unused.

##### NFR-03 · Accurate and up-to-date information

1. Shuttle positions are collected every 15 seconds during service hours, menus twice a day, and campus events at least once every 6 hours.  
2. At least 70% of estimated walking times are within 2 minutes of the actual time.  
3. In the controlled evaluation on a fixed set of questions, SNU Now AI passes at least 80% of the cases for plans, search, lookups, and booking.

**Why:** a Plan tells each person when to leave, so it is only as good as its walking times and its shuttle data. A student who gets a wrong answer stops asking.

### 6.2 Privacy and security

SNU Now keeps as little location data as it can and admits only members of the university.

##### NFR-04 · Privacy

1. Only a user's latest location is stored, for at most 10 minutes, and no location history is kept.  
2. Timetable screenshots and usage data are sent to outside services only with the user's consent.  
3. The library login stays on the user's phone.

**Why:** a student's position is personal, and the beta showed the concern is real: 5 of 9 respondents who limited location sharing were uneasy about being located.

##### NFR-05 · Security

1. Only SNU Google accounts can sign in to the app, and each account stays signed in on one phone at a time.  
2. The Production database is encrypted at rest.

**Why:** a party may include strangers who see each other's exact positions, so everyone must belong to the university. One phone per account keeps a user's location from being followed on a second device.

### 6.3 Reliability and usability

The app keeps working through lost connections and failed collection, and it must be easy for students to use.

##### NFR-06 · Reliability

1. When a lost connection returns, the app reconnects and loads the current state again.  
2. If collecting menus or events fails, the information collected earlier remains available.  
3. A party never exceeds its capacity, even when several people try to join at once.  
4. Fewer than 1% of sessions end in an ANR (Application Not Responding), when the app freezes until Android offers to close it.

**Why:** students check menus and the shuttle at fixed times of day, and a party that admits more people than its capacity upsets what the Leader arranged.

##### NFR-07 · Usability

1. The app runs on Android phones. The same code also builds for iOS, but the iOS app is not released yet.  
2. The app is in Korean and explains why a request was refused.  
3. Testers rate its usability at 68 or above on the System Usability Scale (SUS), where 68 is the usual average.

**Why:** the customers are SNU students, who read Korean and use both platforms, so one code base serves both.

## 7. User Interface Requirements

**In short:** Twelve screen flows show the 13 user stories on the app's real screens, with the input that leads from one screen to the next and what happens when an input fails. The overview maps the whole app, and the flows follow the stories in order. Every flow uses the notation below.

![Legend](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-02.png)

These failures apply to all or most screens, and the flows do not repeat them:

* **Nothing to show:** a list or page that cannot be loaded shows "불러오지 못했어요", and "다시 시도" loads it again. An empty list says so in one line.  
* **Action not carried out:** a short message appears at the bottom for 3 seconds. It gives the reason if there is one to show, such as "자리가 다 찼어요". Otherwise, it usually asks the user to try again.  
* **Signed out:** when the session ends, the app returns to the sign-in screen. If the same account has signed in on another phone, a dialog says "다른 기기에서 로그인했어요".  
* **Restart:** if a screen breaks down, the app shows "문제가 생겼어요", and "다시 시도" starts it again.  
* **Update needed:** when a newer version of the app is out, a dialog says "업데이트가 필요합니다", and "업데이트 하기" opens the download.

### 7.1 Overview

Figure 2 maps the screens and the input that opens each one, from sign-in to the five tabs and beyond. Each box names the flow in which the screen appears.

![Figure 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-03.png)

**Figure 2.** The app's screens and the input that opens each one, with the screen flow in which each appears.

### 7.2 Getting started

##### UI-01 · Get started (US-13)

The first time the app opens, the user signs in with an SNU Google account, agrees to the terms, and makes a profile. On the map, the app asks once whether to share the user's location, offers the Tour, and then shows three optional setup cards.

![UI-01 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-04.png)

![UI-01 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-05.png)

### 7.3 Finding people to do things with

##### UI-02 · Go to a campus event with others (US-01)

Starting from the 행사 tab, the user finds an event, picks one of the parties going to it, and joins or asks to join. Once the party is active, the members who accepted find each other on the map.

![UI-02 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-06.png)

![UI-02 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-07.png)

##### UI-03 · Recruit people and run a party (US-02)

The user makes a party in the Quest form from the 파티 tab and finds it under 내 파티. As its Leader, the user lets people in, invites friends, and can hand the party over. The flow ends when the Leader ends the party.

![UI-03 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-08.png)

![UI-03 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-09.png)

##### UI-04 · Find or make a party by asking SNU Now AI (US-03)

The user types a request into the SNU Now AI input on the 지도 tab. SNU Now AI lists the parties that fit, and the user joins one. Otherwise, SNU Now AI proposes a new party, which is made only when the user confirms it.

![UI-04 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-10.png)

![UI-04 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-11.png)

##### UI-05 · Hear about new events and parties of interest (US-04)

The user stars events on the 행사 tab, chooses interest topics under 관심사, and asks SNU Now AI on the 지도 tab to watch for new events and parties. The flow ends with the list of watched interests and with the 알림 (notifications) screen, where each match arrives.

![UI-05 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-12.png)

![UI-05 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-13.png)

### 7.4 Meeting up with friends

##### UI-06 · Become friends and choose what they see (US-05, US-06)

The user adds friends from "친구 관리" on the 내 정보 tab, by friend ID or with an Invite Link, and answers requests there or in the friend panel on the 지도 tab. Under "위치 공유" on the 내 정보 tab, the user decides whether to share their location, how much each friend sees, and where it stays hidden.

![UI-06 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-14.png)

![UI-06 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-15.png)

![UI-06 screen flow, part 3](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-16.png)

##### UI-07 · Import a timetable from a screenshot (US-07)

On the 내 정보 tab, the user fills the timetable card by importing a screenshot of their timetable (read by an outside AI service) or by adding classes by hand. The imported timetable is used at once, and the user can switch between saved timetables.

![UI-07 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-17.png)

![UI-07 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-18.png)

##### UI-08 · Use free time between classes with SNU Now AI (US-08)

On the 지도 tab, the user asks SNU Now AI what fits between classes, who is free for a meal, or where to eat. The flow ends with a meal planned for the user alone, or with a private meal party with friends invited.

![UI-08 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-19.png)

![UI-08 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-20.png)

##### UI-09 · Plan a meetup and get there on time (US-09)

From the friend card on the 지도 tab, the user asks to meet a friend and gets a Plan with a place and a time. Sending it invites the friend, who accepts or declines, and both are told when to leave.

![UI-09 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-21.png)

![UI-09 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-22.png)

### 7.5 Getting campus information in one place

##### UI-10 · Look up menus, the shuttle, study spaces, and the way (US-10)

On the 지도 tab, the user turns on layers for restaurants, study spaces, or the shuttle and taps a mark to see its details. To learn the way to a building, the user asks SNU Now AI and can keep the route on the map.

![UI-10 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-23.png)

![UI-10 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-24.png)

##### UI-11 · Book a seat or a group study room at the 관정도서관 (US-11)

The user asks SNU Now AI on the 지도 tab for a seat or a group study room, signs in to the library, and books it. A room needs enough friends who agree to share their details. A seat is confirmed at the library's kiosk.

![UI-11 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-25.png)

##### UI-12 · Read the 새내기 가이드 (US-12)

On the 지도 tab, the user opens the 새내기 가이드, picks a topic, and reads what to do and where. From the topic, the user can find the way there or add the topic as a Quest. The guide can be turned off at any time.

![UI-12 screen flow, part 1](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-26.png)

![UI-12 screen flow, part 2](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/requirements/figure-27.png)
