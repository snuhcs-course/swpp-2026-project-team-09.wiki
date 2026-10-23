# SNU Now: AI Collaboration Report – Iteration 2

**Iteration 2:** 2026-10-10 ~ 2026-10-23

**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현

**Written by:** 안진영 (draft) | **Contributors:** 김태현, 안진영, 윤유상, 함재현

**Tools used:** Claude Code (Opus 5.5), Claude Design (wireframes)

> **Draft.** So far this page holds 안진영's and 함재현's cases. The other members add their own prompts, AI outputs worth noting and manual edits. The team then reviews everyone's Iteration 2 agent sessions (course [AI Agent Session Exporter](https://github.com/snuhcs-course/session-exporter)) before the findings are final. Full prompts go on the [Prompt Log](Iteration-2-–-Prompt-Log).

## 1. Where AI Was Used

Claude Code (Opus 5.5) wrote the code, tests, specs and tickets in `.scratch/iteration-2/`, PR descriptions and reviews. All 39 commits on `2.0/Main` this iteration carry a `Co-Authored-By: Claude` trailer, and `git grep -l "AI-generated with Claude"` lists the files it changed. The work followed the same skill flow as Iteration 1 (`/grill-me` → `/to-spec` → `/to-tickets` → `/implement` with `/tdd` and `/code-review`; see [Iteration 1, §1](AI-Collaboration-Report-–-Iteration-1#1-where-ai-was-used)). What changed:

- **`/implement-spec`**: one run built every ticket of a spec as a task graph (P04-05, [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82); P09–P11's 16 tickets, [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124)).
- **Plans for quick fixes**: a short plan checked against the code went straight to tickets, with no spec (P20, [#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)).
- **Prompts by `/ask-matt`**: each ticket's `/implement` prompt was written from the earlier tickets' Results (P07, P20).
- **Agent review of teammates' PRs**: a fresh subagent reviewed each PR before a person did, and a `/loop` commented each round and approved and merged only under the rules a member set.

Outside this flow, AI also runs inside the product: the P07 Assistant calls Claude Haiku 5.5 through OpenRouter ([#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87)–[#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106)), and P19 measures it with a benchmark ([#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108)–[#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)). Claude Design kept the wireframes, and wiki pages were drafted by the agent and checked against the code.

**Not used:**

- **API keys:** where the OpenRouter key goes and how much the benchmark may spend were decided by a person.
- **Product decisions:** the wording party / active party / Quest.

## 2. Prompt History

- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] "p19는 우리가 구현한 ai assistant 의 agentic performance를 측정하는 벤치마크를 구현할거야. /grill-me (평가 하네스 계획 첨부)"
- [함재현, 10-17, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)] "/grill-with-docs … 인간의 Prompt로부터 필요한 내용을 파싱하고, 정제된 데이터로 넘기고, 따라서 정확도를 높일 수 있는 툴들을 같이 설계하고 싶어."
- [김태현, 10-17, P04-05] "/grill-with-docs P4+P5 통합: development 브랜치를 과제 CPU 서버 B에 Docker Compose로 자동 배포하는 dev 환경. …"

(Full log: [Iteration 2 – Prompt Log](Iteration-2-–-Prompt-Log))

## 3. What AI Did Well

- **Spec to merged code in about a day (P19):** the P19 spec was grilled and split into 3 tickets. All four PRs, spec and three tickets, merged on 10-21 and 10-22 ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)–[#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)).
- **Independent review caught real bugs before 함재현 saw the code:** the scorer counted an ASK as recalled without its words; the dataset accepted a plain lookup as the expected "ask the other reading"; a sticky header made the OCR read a class 30 minutes late. Each was fixed with a failing test first ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Inspection before fixing (OCR):** the agent listed 28 ways a timetable picture could fail. 18 new tests failed on the old code, and dark mode went from no class read to 13 of 14 ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Spec review that held up in code ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)):** checked against the code, ASK was judged by a trailing "?", a STEP_LIMIT run lost its last tool result, and "학관" matched no place. All 13 review points were applied.
- **Three test specs in one run ([#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124)):** 16 tickets from P09–P11 were built in one `/implement-spec` run: 319 test files renamed by level, three integration tests that could not fail made able to, and end-to-end journeys up to the app on an emulator.

## 4. Hallucinations / Errors

- **"Global Events send no socket signal"** (`main-server/src/global-events/global-events.service.ts:171`): an audit claimed it, and 안진영 passed it on to the team, but the main server does send `global-events-changed`. Caught when the documentation draft was checked against the code again. Cost: one wrong recommendation to the team.
- **"1270 tests before and after"** ([#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)): the real counts were 1260 and 1276. A review subagent caught it, and the PR text was corrected.
- **A wrong review note** ([#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)): it placed `version-rename.tsx` inside `FullScreenPanel`, where it isn't. A correcting comment was posted the same hour.
- **PR against the wrong base** ([#84](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/84)): with no base named, the agent targeted `main`, where the PR was merged. Cost: a revert ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/86)) and a replacement PR ([#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87)).
- **Estimated agent usage recorded as fact** (P07 tickets' `## Comments`): the agent cannot see its usage, so it guessed. P07 recorded about 1.65M tokens; the session logs showed 3.24M. Caught when 함재현 questioned the total. Cost: every record recounted from the logs.
- **A test that expired** ([#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79), `main-server/test/sub-quests.e2e-spec.ts`): an agent-written test hard-coded a Sub Quest ending on 10-13 and expected it not to have ended, so `main-server` CI was red on every branch from 10-14. Caught in [#78](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/78)'s CI; 김태현 had the fix pin the clock in that one test only. Cost: three days of red CI, and the Dev Server deploy was blocked until the fix.

## 5. Prompt Revisions

- **Before** (안진영, 10-22): "fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자" → **After** (10-22): "그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐" + "너무 특정케이스에 대해서 rule based로 하면안될듯?" + "일단 어떻게 고쳐야할지 계획나오면 pr올려". Asking for an inventory and a plan PR first turned one-off fixes into one general mechanism, colours measured from the picture. It also let 함재현 shape the fix before the code: the room floor at 0.5, and the `…` rule ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Before** (함재현, 10-18): "pr 템플릿 맞춰서 pr 올려줘" → **After** (10-18): "커밋까지만 하고 PR은 내가 따로 요청할게. PR을 열게 되면 base는 main이 아니라 2.0/Main이야." Naming the base stopped wrong-base PRs; every later P07 PR targeted `2.0/Main`.
- **Before** (김태현, 10-22): "/grill-with-docs P9, P10, P11 task인 unit, integration, end-to-end test 작업을 시작할거야. …" → **After** (10-22): "일단 그 UI test를 어떻게 할지 먼저 확정을 하자. 꼭 maestro일 필요는 없거든? … 그 부분만 grill을 다시해봐". Narrowing the grill to its one open question settled how the app is tested before the rest; the suites then ran the app on an emulator with Maestro ([#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124)).

## 6. Manual Fixes and Why

안진영 edited no code by hand this iteration. People made these calls instead of the agent:

- **Room-link floor** ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113), 함재현's review): keep a 0.5 confidence floor only for linking rooms. Why: otherwise a misread digit could point to the wrong building.
- **Wording:** the documents' party / active party / Quest wording.
- **P07 Assistant** ([#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80), 함재현): no LangChain or LangGraph; a Proposal card instead of direct writes; friends' locations never go to the model.
- **P19 answers** ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107), 함재현's review): an ambiguous request is answered correctly only with TOOL+ASK; known failures keep the desired answer.
- **P20 phone check** (함재현): run on a local Docker server, so users of the AWS server were unaffected.
- **Dev Server deployment** ([#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82), 김태현): Docker Compose instead of Kubernetes, pulled by a timer on the server itself. Why: the server is an unprivileged LXC, and ssh works only from campus.

## 7. Takeaway for Iteration 3

- Ask for a plan PR and an independent review before every code PR; they caught more than the tests did.
- Treat an agent's audit claims and test counts as hypotheses: re-run or re-read the code before passing them on.
