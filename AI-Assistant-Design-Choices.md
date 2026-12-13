# SNU Now: AI Assistant Design Choices

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version: 6.0 ·** **Describes:** commit [a0a76474](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/a0a76474) on main · **Last updated:** 2026-12-13

**Contents**

1. [How It Works Now](#1-how-it-works-now)  
2. [Timeline](#2-timeline)  
3. [What We Chose Not to Build](#3-what-we-chose-not-to-build)  
4. [How We Measure](#4-how-we-measure)  
5. [Known Limits](#5-known-limits)  
6. [Looking Back](#6-looking-back)

**In short:** The Assistant started in October as a chat sheet that answered in cards. By November 16 it answered on the map, and from November 22 the map carried the whole answer. The model fills in the conditions and writes one sentence, and the server computes the plan. On the final commit, the Assistant passed 89.5% of 825 evaluation runs.

The AI Assistant is the input bar on SNU Now's main screen. A student asks in plain Korean about a meal, a friend, a party, an event or a library seat, and the answer appears on the campus map. Quotes from Korean records are translated.

## 1. How It Works Now

**In short:** The model reads, the server computes, and the app draws.

A message goes to `POST /assistant/messages` (Figure 1), the only path where the Assistant calls the model. Context lines tell the model what the screen shows, such as `[Plan on screen]` and `[Tapped]`. The model picks a tool, fills a PlanInput of one kind (meal, meet, events, quests, new-quest or study) and writes one sentence. PlanAnswersService hands the input to the planner for that kind, which computes the times, the routes and the meeting point. The answer comes back as a MapScene: places, routes and flags, each with a role by meaning (pick, candidate, meeting, leave, away and others). The app turns each role into a look. When the user drags the time band or removes a friend, the app sends the changed input to `POST /assistant/answers`. The same planner recomputes it with no model call, and the message is not counted.

For example, "내일 12시에 민수랑 밥" ("lunch with Minsu tomorrow at 12") makes the model find Minsu with resolveFriend and pass the day and time to planMeal. The server picks the restaurant, the time and the Merging Point, the map draws each person's walk there, and one tap turns the Plan into a Quest (a 파티 in the app) with Minsu invited. The [Design Documentation](Design-Documentation) details the turn (3.2.3, Figure 10) and the tools (4.3); this document explains why it looks this way.

![One turn: the app sends POST /assistant/messages with the last 20 messages, location and visible map, what was tapped, the answer on screen and the kinds of answer the app can draw; on the main server a daily count (500 a user a day, 429 when over) leads to the tool loop, one generateText call through the Vercel AI SDK in adapter.ts, where Claude Haiku 5.5 calls 43 tools within 8 model calls, 30 s and 4,000 output tokens per call; resolvers, lookups, planners and presenters (only ids found in this message) feed PlanAnswersService, which computes the Plan as a MapScene by meaning; the map draws routes per person, the meeting flag, the time band and one sentence from the model; dragging the time band or changing a chip goes to POST /assistant/answers, the same planner, with no model and no message counted](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig1-turn.png)

**Figure 1.** One turn. The model fills the conditions, the server plans, the app draws the roles. A correction skips the model.

Four things held from Iteration 2 to the end:

- **One model.** Claude Haiku 5.5<sup>1</sup> on every iteration. Larger models appeared only as ceilings in side experiments.
- **Eight model calls and 30 seconds per message.** Set in #90 and never changed. One step is one model call and may run several tools.
- **One file talks to the AI SDK.** In the Assistant, only `adapter.ts` imports the Vercel AI SDK. Work moved out of it four times (#274, #742, #767, #1045), and the boundary held.
- **Found ids.** Since #101 (Oct 18) the screen shows only ids found in this message: returned by a tool, tapped or @-mentioned, or in the last Proposal. Any other id fails the tool with an error the model reads.

Two choices shape the code around the turn. There is no agent framework (ADR 0005, Iteration 2): frameworks pay off for many agents or long runs that pause and resume, while ours is one agent that answers one message at a time, and the app sends the conversation with each request, so the server keeps no state. A thin library keeps exactly what the model sees in our own code, where we can read and test it; LangGraph, LangChain.js, LangGraph.js and a hand-written loop were rejected. The provider follows an API key chosen on the admin site (ADR 0013, Iteration 4), not one fixed at start-up, one key per provider, or keys stored in the database. Most of each request is the same long prompt and tool list, and calling Anthropic directly lets that part be cached: on the same P19 suite, a turn fell from USD 0.00736 to 0.00113, about 85%, with the same pass rate and speed (#300). Because the provider follows the key, we can switch providers without a new Release.

<sub><sup>1</sup> In Iteration 2 we picked Haiku 5.5 from the models in its price range on our OpenRouter credit. DeepSeek V4 Flash seemed less predictable, as many providers serve it and the steps of one turn could land on different ones. GPT-6 Luna was close in price and features, and Haiku fit the Claude tools the team already worked with.</sub>

## 2. Timeline

**In short:** Seven decisions changed the design (Figure 2). Five of them (②–⑥, marked Chat → Map) form one thread from the chat to the map; ① gave new capabilities one home, and ⑦ tested the result over long conversations.

Each iteration has a short log, and the decision blocks between the logs mark the turns. P-numbers name our planning tickets, and each suite or round is named for the ticket that ran it. Rows are the numbered wireframe screens on the team's design canvas.

![The AI Assistant by iteration, Sep 28 to Dec 13. Code lane: no Assistant in Iteration 1; the chat sheet with 11 tools in Iteration 2; card answers with 24 tools in Iteration 3; the answer frame with 37 tools in Iteration 4; map-first answers with 43 tools in Iteration 5 and Final; branches not merged: 30 calls / 60 s (Oct 21), learning chat input (Nov 15), provider at start-up (Nov 14). Ideas lane: chat sheet (Oct 9), five drafts (Nov 9–10), final rows (Nov 14), map-first rows (Nov 19–22), app (Nov 27), with dashed lines to the PRs that built them. Decisions ① and ② at the Iteration 3 | 4 edge, ③ ④ ⑤ at the Iteration 4 | 5 edge, ⑥ and ⑦ at the Iteration 5 | Final edge; ②–⑥ are marked Chat → Map](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig2-timeline.png)

**Figure 2.** The AI Assistant by iteration: the code lane (screens, tools the model can call, branches that were not merged) above the ideas lane (wireframes), with decisions ①–⑦ at the band edges and dashed lines from each idea to the PR that built it.

### Iteration 1 · until Oct 9

- No Assistant code. The map's input bar, "Ask anything", only said the chat was not ready.

### Iteration 2 · Oct 10 – Oct 23

- ADR 0005 (#80, Oct 17): a module of the main server on the Vercel AI SDK, behind one `adapter.ts`, calling Claude Haiku 5.5 through OpenRouter (Section 1).
- No stored conversation: a Proposal becomes a Quest only when the user taps Create.
- Chat sheet over the map with 11 tools (#87, #97, #101–#104; Oct 18).
- Limits (#90), set low to protect a shared USD 100 model credit and keep the chat from hanging: 50 messages a day, 8 steps, 30 s, 1,000 output tokens. × 30 steps and 60 s, tried on a branch Oct 21, never measured, dropped Oct 23.
- P19 evaluation (#108–#111, Oct 22): 62 cases on the real model, scored by rules with no model judge.

### Iteration 3 · Oct 24 – Nov 6

- Card answers in the chat: restaurants (#142) and booking (#178).
- Three capabilities join the chat as tools: free-time meals, joining or recruiting a party, and the library (관정도서관) (①). Tools 11 → 24.
- clientCapabilities (#179): the app tells the server what it can draw.
- 503s fixed without raising the step or time limit (#164): the first measured runs found a bug, as the server read only the last step's text. Text-less 503s fell from 24 of 300 to 0 on P5 and from 6 of 216 to 0 on P19.
- Output cap 1,000 → 4,000 tokens (#185, Nov 2): the model's reasoning had used up the cap. The 9 runs it cut fell to 0, and cut-off steps from 22 to 0. A reasoning budget was rejected over its 1,024-token minimum.
- Walking times from an offline table (ADR 0010).
- P11 (#204, Nov 5): four prompt changes, one at a time, on the same 40 cases (①).
- × Learning input (#169–#176), closed Nov 15. × The provider chosen at start-up.
- Nov 4: meeting with the professor (②).

#### ① One chat; new capabilities join as tools · Nov 1 · ADR 0009, #141

**What was hard.** Three capabilities arrived in one iteration, and each could have had its own entry point.

**Why.** The app has one input bar, and one request often touches several capabilities. Edits to one shared prompt string collided, and every message should get one set of limits.

**Tried / dropped.** A Feature per capability, which needs a router. A router call in front, which ADR 0009 rejects as "one more model call per message and one more place that can choose wrongly".

**What we decided.** We reversed our own rule. The `feature.ts` header in 2.0 said a later feature is "a new Feature that reuses tools, never more tools on another feature". In 3.0 it says "A new capability of the chat joins it as tools and a prompt fragment (ADR 0009)". Every P19 case runs before and after a change, and none may newly fail.

**What it produced.** Tools grew from 11 to 24, and the same structure carried 43 at the end. P19 stayed between 54 and 61 of 64 in every recorded run, from Nov 1 to its last on Nov 20. P11 showed the limit of prompt work: identical code scored 80.0% and 76.7%, so later fixes went into code (④, ⑤).

#### ② Chat → Map · What we took from the Nov 4 meeting · Nov 4 – Nov 10

By early November the chat could do more, but the answers were still cards in a chat. The thread from the chat to the map starts here.

**What was hard.** Asked for a meal with Minsu and Jieun, the Assistant showed restaurant cards, then a Quest, then a route. On Nov 4 the professor and 윤유상 met. The professor called the map above and the chat below a good starting point, but said the flow felt like the old way simply carried over, and that "the agent does too little".

**Why.** The map and the chat were joined physically, not by the answer, and the agent added no plan of its own.

**Tried / dropped.** We considered starting from the chat alone and kept part of it: the map stayed up but quiet, friends stayed on it, and events were thinned to "!" marks (#279). We dropped agents that negotiate how much each friend shares: with few Friends it would reveal who searched, as the design record (AMD, #219) later noted.

**What we decided.** The Nov 6 review set the rule "how, not what". Over Nov 9–14 the team drew these points from the meeting, and the last two are the core:

- **Identity.** A "location query agent", the professor's idea in 윤유상's words, not a bundle of features.
- **No new questions.** Answer the questions we already had, in a better order.
- **A chemical bond of the map and the agent.** The agent plans who meets where and how each person walks, and the map carries that plan. This became the Merging Point and planMeal.
- **A finer location policy.** Location is shared as much as needed: a Friend sees one of three levels, not on or off (#257).

**What it produced.** A direction but no screen.

### Iteration 4 · Nov 7 – Nov 20

- Drafts on the team canvas (Nov 9–10, ③). The design record and final rows 0–12 (Nov 14).
- planMeal and MapScene (#220), recalculation without the model (#221), PlanAnswersService and one prebuilt Feature per kind of app (#256) (⑤).
- Context lines (#222): the model reads `[Plan on screen]` and `[Tapped]`.
- Answer frame, the only screen from Nov 16 (③).
- Taps on the map work without a mode switch (#284, #303). Friend view as the one path to Friend data (#239); three sharing levels (#257, #263).
- The refuse tool (#271): refusal words come from a server table. A procedure gets text first (#313).
- Provider per answer, read from `llm.key` (ADR 0013, #274, Nov 15).
- Caching measured on P19 (#300, Nov 16; Section 1). Prompt split (#354, Nov 18): the clock line moved out of the cached prefix, so requests a minute apart share the cache.
- Tools 24 → 37.

#### ③ Chat → Map · From many drafts to one design · Nov 9 – Nov 14

The meeting left a direction and no screen. The first try at a screen was to draw many.

**What was hard.** By Nov 10 the canvas held five drafts that drew the same features as different screens. 윤유상 wrote that B seemed better than A, "but the UI choice comes only after deciding the core feature".

**Why.** No result screen had been fixed, so every draft solved a layout and none fixed the answer.

**Tried / dropped.** Figure 3 shows what each draft left: Draft A's folded question bar, Draft B's faces and shared time band, 김태현's map vocabulary (④), only the modeless taps of 함재현's gestures, and 윤유상's "배고파" ("I'm hungry") as planMeal. Two ideas were dropped along the way: zoom cards that answer before anyone asks (김태현), in which the Nov 12 review found the agent would decide nothing, and smart routes, judged far from the core on Nov 10.

![The five drafts of Nov 9–10 as phone wireframes, each with what it became. Draft A: only the question folded into a top pill survived (#225, removed in #479). Draft B: the agent in the map became the answer frame. Map vocabulary: became the roles the server sends. Gestures: only the mode-free tap survived (#284). Hungry: became planMeal, the killer feature](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig3-drafts.png)

**Figure 3.** The five drafts of Nov 9–10 and what each became.

**What we decided.** Stop drawing and fix the result screen. On Nov 14 the design record and the final rows 0–12 replaced the drafts. The claim of novelty moved from one killer feature to "the map-based agent". The design fixed rules that code later enforces: one answer, not a list; corrections without the model; taps without modes; Friend data read through one path; procedures answered in text first; plus one build rule: no fake answers.

**What it produced.** The answer frame, built in three PRs: #225 → #245 → #330.

#### ④ Chat → Map · The map vocabulary becomes the server's contract · Nov 9 → Nov 15

③ chose a frame. The frame still needed a rule for what every answer draws.

**What was hard.** Questions outside the four designed scenes still ended as text and cards, and location was used in only one way.

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig4-vocabulary.png" width="67%" alt="Part of the map vocabulary board: the tools the agent picks (reach, route, what is here, people, time fit, meeting, order) and the traces drawn on the map for each (dotted outlines, lines by person, purple dashes for the shuttle, numbered markers, edge arrows). Below, what each word became in MapScene: Reach dropped (calculated, never drawn); Route, What is here, People, Time fit, Meeting and Order kept as roles; Result list changed to one answer with arrows; Evidence grade dropped for a basis on tap; Walk/shuttle changed to a server choice">

**Figure 4.** Part of the map vocabulary board (김태현's canvas, Nov 9), and what each word became in MapScene.

**Why.** 김태현's skeleton (Nov 9) had proposed a "vocabulary of operations": seven tools, one drawing each. The Nov 12 review judged it off course; on Nov 13 the team adopted it as the basis of every answer, to close those two gaps.

**Tried / dropped.** The board left open whether the model or fixed rules draw, and drawing by the model was dropped. Some words changed on the way (Figure 4): the reach area is computed but not drawn, and building outlines were not built, because the map cannot draw areas.

**What we decided.** Rules draw. The server sends people, places, routes and flags, each with a role by meaning, and writes the words. The app decides colours, camera and label sides. MapScene is a contract the server and the app share.

**What it produced.** A recalculated plan draws exactly like the first answer, and the screen team built against real answers before the features were done. A new word is one more member of a union (#249, #303). On the input side, a server planner per answer kind composes the operations, not the model (⑤).

#### ⑤ Chat → Map · The server computes, the model interprets · Nov 14 – Nov 16 · #220, #221, #256, #330

④ fixed what an answer draws. ⑤ decides who computes it.

**What was hard.** Times, routes and meeting points must be right, and a correction must not need a new message.

![A meal with a friend. Left: chat cards, text and one card per restaurant. Middle: the answer frame (#225), one plan in the frame, one line below. Right: wireframe A2-MealFix, change one input and the server reruns](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig5-cards-vs-map.png)

**Figure 5.** A meal with a friend: chat cards before, the answer frame after (#225); right, the wireframe for fixing one input.

**Why.** The #220 commit records it: "The real model asked for the restaurants' layer after a Plan in most runs, whatever the prompt said". The model's sentence could also be loose: it put both friends at the Merging Point when the plan had only Minsu there.

**Tried / dropped.** A prompt rule telling the model not to open the restaurant layer. The skeleton had let the model compose map operations freely; the build computes fixed plan kinds on the server instead.

**What we decided.** The model fills a PlanInput and writes one sentence. A server planner computes the plan, and the server writes the chips, the lines and the basis. The same planner answers the chat and the buttons (#256), a correction goes to `POST /assistant/answers` without the model (#221), and the chat sheet left the screen (#330; Figure 5).

**What it produced.** A correction costs no model call and no message. The model's habit of calling the layer button was still the largest tool-choice cause on Dec 4 (14 cases). The server had refused it beside a Plan since #220, so users never saw the button; on Dec 4 a rule in the prompt and the tool's description cut the cause to 2.

### Iteration 5 · Nov 21 – Dec 4

- Persona-agent test (Nov 21): five synthetic users, 30 tasks.
- Map-first answers (#387, #397–#479; Nov 21–22); canvas row 19 adopted Nov 22 (⑥).
- Meal rule reversed (#415, #416, #441).
- Several requests in one message (Nov 21–28); numbers for candidates, icons for steps (#741) (⑥).
- Conversation state: what was shown (#390), classes the user leaves out (#689). Tool input repaired (#756, #767); the server writes a sentence when the model writes none (#164, #429).
- The Assistant's screen moved into glass panels (#571) and a dock tab (#798).
- Timetable photo, second version (#1001, #1005).
- Daily cap 50 → 500 messages (#524). Card tools removed from apps that draw answers in the frame (#828).
- The Iteration 5 suite and holdout (#1013, Dec 4; Section 4) and two fix rounds (#1016) (⑦).
- Study places as ranked Plans on the map (planStudy, planStudyGroup).
- Tools 37 → 43.

#### ⑥ Chat → Map · The map carries the answer · Nov 19 – Nov 28

After ⑤ the server computed every answer, but the answer still lived in a card under the map.

**What was hard.** Three signals came within three days. A teammate passed on feedback on Nov 19: "the chat UI below is also too much, so show all information on the map as far as possible". Feedback from one person, with screenshots: "with two or more requests it gives only the last card". The persona-agent test: 7 of 30 tasks were answered in the card alone, with cards of 20 to 29 lines.

**Why.** In that message the refusal's reason sat in text hidden under the drawn answer; separately, the reply had one answer slot, so of two plans the last planner won (#703). And the card retold in text what the map could draw.

**Tried / dropped.** Time at the bottom (row 13, Figure 6) lost to a time bar on top (row 14, #397). The question pill (#451) left the same day (#479): its ✕ closed the answer, and "there is no visible way back". Its list of earlier questions moved under the card's caption. Two-line flags with dishes and prices covered each other, so they became walking-minute tags (#474).

![Left: the same lunch before, in the answer frame with chips, two lines and a time band, and after, redrawn map-first with place and time on the map and walking minutes on the route. Right: a persona-test board; in red, the real test screen where the app answered only the dinner; beside it, the fix with one numbered flag per request](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig6-map-first.png)

**Figure 6.** One lunch answer in the Iteration 4 frame and redrawn map-first in row 13 (left); right, a persona-test board: the real screen beside the numbered-flag fix.

**What we decided.** Three rules, each replacing an old one, after a refactor that changed no behaviour (#700):

- **Answer.** Before: the card carries the answer. After: "The map carries the answer, and the text says only what the map cannot."
- **Meal.** Before: "first ask what the User feels like". After: "The model never asks back about the kind of food, lunch or dinner, or the time", except a time of today that has passed. Kinds of food are chips that filter on the phone (#441); apps that do not draw answers keep the old rule.
- **Reply.** Before: one answer slot. After: one answer per request, keyed by the server (#703), with the server chaining the steps (#385, #710).

**What it produced.** The shipped screen, row 19: the time bar on top, the question as the card's caption, and small walking-minute tags on the map (#474, #479).

#### ⑦ Long conversations: half the forgetting was our scorer · Dec 4 · #1013 → #1016

The thread ends with a check: does a map answer hold over a long conversation?

**What was hard.** The long cell, live conversations of 5 to 8 turns with every turn checked, scored 42.2% (15 cases, three runs each).

**Why.** It looked like the model forgetting earlier conditions. Sorted into three classes, the long cell's 11 failing cases split 1 / 4 / 6: harness, wrong expectation, Assistant. The price was not forgotten; the model wrote it as the string "10000", and the scorer compared it raw. The Assistant's real fault was tool choice, such as calling findDay for a meeting shown earlier.

**Tried / dropped.** A first showOnMap rule that listed answer kinds broke a case that had passed, so round two took the list out.

**What we decided.** For the evaluation: every failure is sorted into one of the three classes first, and "No fix is keyed to a case's words". Cases in the Iteration 5 suite are never edited; corrected twins are added instead. A change to the scorer re-scores the stored runs. For the Assistant: a question about one's own day is drawn with findDay, showOnMap is never called beside an answer already drawn, and a refusal beside an answer takes its words from a server table.

**What it produced.** The long cell rose 42.2 → 71.1% on the same 15 cases, then 82.5% on 19. The whole 236-case suite rose 78.4 → 84.2 → 86.3%. On the final commit, the final evaluation passed 89.5%, and long conversations 86.0% (Figure 7). Scoring stayed with rules and no model judge, as fixed in the P19 spec on Oct 22 (#107) and confirmed at the Nov 4 meeting (②).

![Pass rates of the chat evaluation at four points: the released app 78.4% of all cases and 42.2% of long conversations, fix round one 84.2% and 71.1%, fix round two 86.3% and 82.5%, and the final commit 89.5% and 86.0%, against the 80% threshold](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/figure-07-final.png)

**Figure 7.** Pass rates of the chat evaluation, from the released app through two rounds of fixes to the final commit. Long conversations rose from 42.2% to 86.0%.

### Final · Dec 5 – Dec 13

- Each model run recorded to PostHog behind consent (#1045, Dec 6).
- Beta: all 26 questions from testers were answered, and 10 of 12 survey respondents rated answer accuracy 4 or 5 out of 5.
- Final evaluation on the final commit (Dec 13): 89.5% of 825 runs passed (275 cases, three runs each), and five of six criteria were met. Messages with several requests passed 99.0%, and long conversations 86.0% ([Testing Documentation](Testing-Documentation) 3.10).

## 3. What We Chose Not to Build

**In short:** We built what answers at the moment of asking, and set aside plans that stay alive after that moment.

Checkpoints, a folded Plan B and sharing that ends on arrival were not built; they fall in what the design record set aside, plans that stay alive after they are set. Only a late-arrival report was built, on the server. The two flows of one plan were built (Minsu walks with you, Jieun meets you at the restaurant; #220, #240, #508); the Plan B beside them was not (Figure 8).

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/ai-assistant/fig8-two-flow.png" width="40%" alt="Wireframe C3-TwoFlowPlan: a lunch with 민수 and 지은 on the map. Built: two flows, 민수 walks with me and 지은 meets us at the restaurant (Merging Point, #220). Not built: Plan B, the branch marker at 12:05 if 민수 is not in the lobby">

**Figure 8.** A plan with two flows and a Plan B (김태현's canvas): the two flows were built as the Merging Point (#220); the Plan B was not.

## 4. How We Measure

**In short:** Every score in Section 2 comes from running the real model through the real server against fixed data and a fixed clock, scored by rules instead of another model.

P19 (Oct 22) is a regression suite of 62 cases (64 scored turns) that every change to the Assistant must pass. The harness scores each answer by its action (call a tool, ask back, propose, refuse or chat) and by the tools called and their normalised arguments.

The 40-case free-time suite, P4, has 15 Quest, 15 meal and 10 common cases, each run three times, with targets of 80% overall and 70% per category. Runs of the same prompt differed by a few points (①), so a change that small cannot be told from noise.

For Iteration 5 the team placed 236 cases on a feature × situation grid and kept 30 more as a holdout; both were frozen by hash before any model call (⑦). The Iteration 3 suites were frozen before their first result too, and the few later edits are on record (one P4 case, #864).

## 5. Known Limits

- **Evaluations ran without the cache.** The Iteration 5 suite ran on OpenRouter without caching, at about 167,500 input tokens a turn, so its cost overstates a cached run. The caching savings are evaluation figures.
- **Answer time.** On the final run, the p95 was 8.9 s against a threshold of 8 s, with a median of 4.1 s. Model calls take 95% of an answer's time, so the slow answers are the ones that need four or more calls. Calling independent tools in the same step is the next change.
- **The prompt grows with every capability.** One chat carries 43 tools; at 37 tools the cached prefix was already 43,826 tokens. ADR 0009 named tool choice as the risk to watch, guarded by the rule that no P19 case may newly fail (①), and said a router would be reconsidered if tool choice stayed worse. Tool choice is still the Assistant's main fault class, so the next step is fewer and merged tool calls, as in the answer-time item above.

## 6. Looking Back

Apart from the four things in Section 1, everything moved, and it moved in one direction. Where a prompt rule kept failing, the fix moved it to the server: the joined text of every step (Iteration 3), the planners (⑤), the keyed answers and the chained steps (⑥), the refusal table (⑦). The model kept the part it is good at, reading what the student meant and saying it in one sentence. The screen followed the same path, from a chat that held the answer to a map that carries it, and the measurements held us to it: no change to the answers was published without a scored run, screen changes were checked in each PR, and the final figures say where we fell short as well as where we gained.
