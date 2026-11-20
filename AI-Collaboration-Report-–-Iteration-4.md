# SNU Now: AI Collaboration Report – Iteration 4

**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현

**Version:** 4.0 (Iteration 4) · **Last updated:** 2026-11-20

**Tools used:** Claude Code (Opus 5.5, Fable 5.2), Claude Design (wireframes)

## 1. Where AI Was Used

Claude Code wrote the code, tests, eval sets and their runs, specs and tickets, PR descriptions and reviews; 130 of the 153 Iteration 4 commits on 4.0/Main carry a Co-Authored-By: Claude trailer, and git grep -l "AI-generated with Claude" lists the files it changed. new wireframes were built from boards drawn on the team's Claude Design canvas. Haiku reads a timetable image, P15-52), chosen by measuring variants. the AI's key and provider are switched on the admin site (A2). 윤유상 built the agentic map (P01–P05) with one Fable session directing Opus side sessions, 김태현 the push notifications (P04) and the app clean-up with one subagent per ticket, and 함재현 the fixes from the heuristic evaluation and the UAT (P06, P07).

**Not used:**

- **Keys and release tags:** the AI's keys in Parameter Store and every release tag were set by people with their own commands; the agent never saw a key value, and the running servers got no new AWS permission for the key switch ([#272](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/272)).
- **Paid runs without a budget:** a person set a limit before anything ran, and the agent stopped to ask before passing it: USD 10 for the A2 baseline on both providers (3.71 spent, [#300](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/300)) and USD 10 for the timetable-reading experiments (0.87 spent, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)).

## 2. Prompt History

- \[안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)\] "그럼 vlm base로 가야겠는데? 이 task에서 10달러이상 쓰지않는선에서 다양하게 실험해보면서 성공률 100프로를 향해 가보자, 특히 많이 보고된 failure case가 화목에 같은 이름으로 하는 강의인데 다른 강의로 각각 잡는케이스나 ocr을 몇글자 인식못하는 문제가 많았어. … 각 포맷에 너무 의존적으로 만들지말고 범용적으로 디자인해야해"
- \[윤유상, 11-10, Ideation\] "…지도와 AI assistant의 화학적 결합, 즉 완전한 위치 기반의 쿼리를 지원하는 AI assistant를 집중적으로 개발해 보려고 해. …"
- \[함재현, 11-13, P06\] "…새로 fetching해온 (크롤링) 행사에 대해서만 게임에서 새 퀘스트 뜬 것마냥 느낌표로 표시해주고, 확인하면 없어지는 걸로. …"
- \[김태현, 11-18, P15\] "…02~05 네개의 티켓을 구현할거야, 브랜치는 origin/4.0/Main에서 각 티켓별로 하나씩 파서 작업하면 돼. 각 티켓마다 각 서브에이전트를 붙여서 …"

(Full log: [Iteration 4 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Iteration-4-%E2%80%93-Prompt-Log))

Each member reviewed their own sessions with the course's session exporter; sharing them showed the habits that kept results trustworthy: fix the test set and its pass marks before the first run, approve the agent's cost estimate before any paid run, tell the agent what is already decided, and never tune on the cases kept for the final check.

## 3. What AI Did Well

- **Agent review caught real bugs before a person did:** in the 관정 seat booking, the start time could be set later than the end time and the app would still send that booking; an agent's review found it before the merge ([#360](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/360)).
- **Small tickets in parallel:** 김태현 ran four clean-up tickets at once, one subagent and one PR each ([#349](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/349) to [#352](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/352)), and 함재현 three ([#260](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/260), [#261](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/261), [#264](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/264)).

## 4. Hallucinations / Errors

- **The agent added a fact nobody gave it** ([#354](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/354)): asked for campus short names in the system prompt, the agent wrote 중도 as two buildings, which broke an eval case; the after-run caught it.
- **A rule nobody asked for:** the agent took "30 minutes" from the professor's example and built it into the location model as a rule; 윤유상 caught it in the design and had it removed.

## 5. Prompt Revisions

- **Before** (안진영, 11-18): "ocr 좀 더 발전시켜보고 안되면  vlm으로 바꾸기" → **After** (11-18): the screenshots it had read badly + "10달러이상 쓰지않는선에서 다양하게 실험해보면서 성공률 100프로를 향해 가보자". With failing cases, a budget and a pass mark, the work could start at once.
- **Before** (윤유상, 11-10): the first prompt asked only for "지도와 AI assistant의 화학적 결합" → **After** (11-10): "최초 프롬프트에서 내가 빼먹은 말이 있는데, … 교수님께서 에이전트가 하는 일이 너무 없다고 했었고 …". The design then turned to what the agent itself does, such as answering "배고파".

## 6. Manual Fixes and Why

No code was hand-edited; people made these calls instead of the agent:

- **No new AWS permission for one feature** (A2, 안진영): for the key switch the agent proposed letting the running server read Parameter Store, with a Terraform change. 안진영 refused and  add key manually in aws ssm since a permission added for each feature is hard to maintain
- **No party chat (윤유상,** [**#373**](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/373)**,** [**#374**](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/374)**):** instead of building the chat that the app only mocked, he had it removed, and members are told of a changed step or an arrival. Why: he did not want to build a chat, and those notices cover what members would have said.

## 7. Takeaway for Iteration 5

- Run every test, build and eval under a memory cap, one test file per process: one Jest run took the whole machine down on 11-18.
- Run exactly the lint command CI runs before every push: a narrower local lint left CI red three times ([#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353), [#359](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/359), [#362](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/362)), and a red lint hides the typecheck and the tests.
- Check on a phone before the merge, not after: the P15 items merged with their device checks still open, and integration tests that first run after the merge left 4.0/Main red.
- Tell the agent to disagree: the designs improved after 윤유상 wrote "너 또한 비판적으로 받아들여줘".
