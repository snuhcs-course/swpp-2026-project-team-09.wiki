# SNU Now: AI Collaboration Report – Iteration 2

**Iteration 2:** 2026-10-10 ~ 2026-10-23

**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현

**Written by:** 안진영 (draft) | **Contributors:** 김태현, 안진영, 윤유상, 함재현

**Tools used:** Claude Code (Opus 5.5), Claude Design (wireframes)

> **Draft.** So far this page holds 안진영's and 함재현's cases. The other members add their own prompts, AI outputs worth noting and manual edits. The team then reviews everyone's Iteration 2 agent sessions (course [AI Agent Session Exporter](https://github.com/snuhcs-course/session-exporter)) before the findings are final. Full prompts go on the [Prompt Log](Iteration-2-–-Prompt-Log).

## 1. Where AI Was Used

Every task below went through the same skill flow as in Iteration 1: `/grill-me` → spec → `/to-tickets` → `/implement` (with `/tdd` and `/code-review`). A fresh subagent reviewed each PR before a person did.

- **P06 party UI** (안진영): the party tab, form, room and quest list against the wireframes, with phone-side mock parts and an API spec for the server ([#89](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/89), [#93](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/93), [#95](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/95), [#100](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/100)).
- **P07 AI Assistant chat** (함재현): a spec and 9 tickets: an `assistant` module in main-server calling tools through the Vercel AI SDK and OpenRouter, the chat sheet, result cards and a Proposal card that opens the party form ([#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80), [#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87)–[#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106)).
- **P13 timetable OCR** (안진영): on-device ML Kit reading of a timetable screenshot, accuracy measured on four reference screenshots ([#94](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/94), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/98), [#99](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/99)). The follow-up fix covers dark mode and drops ML Kit's confidence ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **P19 AI benchmark** (안진영): a spec and 3 tickets, then a runner, a scorer and 62 cases for the AI assistant ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107), [#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)).
- **P20 usage fixes** (함재현): problems found while using the app on a phone, turned into a plan, 6 tickets and 6 PRs ([#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116), [#118](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/118)–[#122](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/122), [#125](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/125)).
- **Timetable grid to 22:00** ([#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)).
- **Reviews of 함재현's P20 PRs** (#116, #118–#122, #125).
- **Wiki pages:** Testing Documentation, and Requirements and Specifications 2.0 and Design Documentation 2.0, both checked against the code.

**Not used:**

- **API keys:** where the OpenRouter key goes and how much the benchmark may spend were decided by a person.
- **Product decisions:** the wording party / active party / Quest.

## 2. Prompt History

- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] "p19는 우리가 구현한 ai assistant 의 agentic performance를 측정하는 벤치마크를 구현할거야. /grill-me (평가 하네스 계획 첨부)"
- [함재현, 10-17, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)] "/grill-with-docs … 인간의 Prompt로부터 필요한 내용을 파싱하고, 정제된 데이터로 넘기고, 따라서 정확도를 높일 수 있는 툴들을 같이 설계하고 싶어."

(Full log: [Iteration 2 – Prompt Log](Iteration-2-–-Prompt-Log))

## 3. What AI Did Well

- **Spec to merged code in about a day (P19):** the P19 spec was grilled and split into 3 tickets. All four PRs, spec and three tickets, merged on 10-21 and 10-22 ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)–[#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)).
- **Independent review caught real bugs before 함재현 saw the code:** the scorer counted an ASK as recalled without its words; the dataset accepted a plain lookup as the expected "ask the other reading"; a sticky header made the OCR read a class 30 minutes late. Each was fixed with a failing test first ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Inspection before fixing (OCR):** the agent listed 28 ways a timetable picture could fail. 18 new tests failed on the old code, and dark mode went from no class read to 13 of 14 ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Spec review that held up in code ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)):** checked against the code, ASK was judged by a trailing "?", a STEP_LIMIT run lost its last tool result, and "학관" matched no place. All 13 review points were applied.

## 4. Hallucinations / Errors

- **"Global Events send no socket signal"** (`main-server/src/global-events/global-events.service.ts:171`): an audit claimed it, and 안진영 passed it on to the team, but the main server does send `global-events-changed`. Caught when the documentation draft was checked against the code again. Cost: one wrong recommendation to the team.
- **"1270 tests before and after"** ([#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)): the real counts were 1260 and 1276. A review subagent caught it, and the PR text was corrected.
- **A wrong review note** ([#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)): it placed `version-rename.tsx` inside `FullScreenPanel`, where it isn't. A correcting comment was posted the same hour.
- **PR against the wrong base** ([#84](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/84)): with no base named, the agent targeted `main`, where the PR was merged. Cost: a revert ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/86)) and a replacement PR ([#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87)).
- **Estimated agent usage recorded as fact** (P07 tickets' `## Comments`): the agent cannot see its usage, so it guessed. P07 recorded about 1.65M tokens; the session logs showed 3.24M. Caught when 함재현 questioned the total. Cost: every record recounted from the logs.

## 5. Prompt Revisions

- **Before** (안진영, 10-22): "fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자" → **After** (10-22): "그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐" + "너무 특정케이스에 대해서 rule based로 하면안될듯?" + "일단 어떻게 고쳐야할지 계획나오면 pr올려". Asking for an inventory and a plan PR first turned one-off fixes into one general mechanism, colours measured from the picture. It also let 함재현 shape the fix before the code: the room floor at 0.5, and the `…` rule ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Before** (함재현, 10-18): "pr 템플릿 맞춰서 pr 올려줘" → **After** (10-18): "커밋까지만 하고 PR은 내가 따로 요청할게. PR을 열게 되면 base는 main이 아니라 2.0/Main이야." Naming the base stopped wrong-base PRs; every later P07 PR targeted `2.0/Main`.

## 6. Manual Fixes and Why

안진영 edited no code by hand this iteration. People made these calls instead of the agent:

- **Room-link floor** ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113), 함재현's review): keep a 0.5 confidence floor only for linking rooms. Why: otherwise a misread digit could point to the wrong building.
- **Wording:** the documents' party / active party / Quest wording.
- **P07 Assistant** ([#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80), 함재현): no LangChain or LangGraph; a Proposal card instead of direct writes; friends' locations never go to the model.
- **P19 answers** ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107), 함재현's review): an ambiguous request is answered correctly only with TOOL+ASK; known failures keep the desired answer.
- **P20 phone check** (함재현): run on a local Docker server, so users of the AWS server were unaffected.

## 7. Takeaway for Iteration 3

- Ask for a plan PR and an independent review before every code PR; they caught more than the tests did.
- Treat an agent's audit claims and test counts as hypotheses: re-run or re-read the code before passing them on.
