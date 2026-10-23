# SNU Now: AI Collaboration Report – Iteration 2

**Iteration 2:** 2026-10-10 ~ 2026-10-23
**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현
**Written by:** 안진영 (draft) | **Contributors:** 김태현, 안진영, 윤유상, 함재현
**Tools used:** Claude Code (Opus 5.5), Claude Design (wireframes)

> **Draft.** So far this page holds only 안진영's cases. The other members add their own prompts, AI outputs worth noting and manual edits. The team then reviews everyone's Iteration 2 agent sessions (course [AI Agent Session Exporter](https://github.com/snuhcs-course/session-exporter)) before the findings are final. Full prompts go on the [Prompt Log](Iteration-2-–-Prompt-Log).

## 1. Where AI Was Used

Every task below went through the same skill flow as in Iteration 1: `/grill-me` → spec → `/to-tickets` → `/implement` (with `/tdd` and `/code-review`). A fresh subagent reviewed each PR before a person did.

- **P06 party UI** (안진영): the party tab, form, room and quest list against the wireframes, with phone-side mock parts and an API spec for the server ([#89](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/89), [#93](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/93), [#95](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/95), [#100](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/100)).
- **P13 timetable OCR** (안진영): on-device ML Kit reading of a timetable screenshot, accuracy measured on four reference screenshots ([#94](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/94), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/98), [#99](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/99)). The follow-up fix covers dark mode and drops ML Kit's confidence ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **P19 AI benchmark** (안진영): a spec and 3 tickets, then a runner, a scorer and 62 cases for the AI assistant ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107), [#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)).
- **Timetable grid to 22:00** ([#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)).
- **Reviews of 함재현's P20 PRs** (#116, #118–#122, #125).
- **Wiki pages:** Testing Documentation, and Requirements and Specifications 2.0 and Design Documentation 2.0, both checked against the code.

**Not used:**
- **API keys:** where the OpenRouter key goes and how much the benchmark may spend were decided by a person.
- **Merges:** approving and merging teammates' PRs.
- **Product decisions:** deleting AI matching, and the wording party / active party / Quest.

## 2. Prompt History

Prompts that drove the skills, quoted verbatim (dates in KST):

- [안진영, 10-17, P06 spec] "이제 iteration2 의 p6 Improve meetup and party quest UI를 해야해. 혹시 스펙과 그동안의 코드변경점, 지난 pr과 merge를 다 확인했니? 코드 상태를 이해했다면 p6에 대한 스펙을 만들어보자. … /grill-me write a spec for p6"
- [안진영, 10-17, P06] "/to-tickets make tickets for p06"
- [안진영, 10-18, P13] "/grill-me 그 와중에 우린 p13 구현을 해보자. p13은 timetable ocr이고 지금 우리 앱에서 시간표올리는곳에서 시간표 사진만 올려도 자동으로 정보를 추출해서 (ocr) 시간표 칸에 적용되고, 앞으로 우리 퀘스트 등에도 반영되도록하는거야. 기본적인 ocr은 일단 on device로 구현해보자. 다음 plan을 baseline으로 삼고 너가 수정하거나 다르게 구현하고싶은 부분이 있다면 그렇게 해도 좋아. … 실제로 돌려보며 정확도도 분석해."
- [안진영, 10-18, P13] "잘린이름은 그대로 잘린대로 넣으면돼. /to-tickets make tickets for p13 and pull request"
- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] "p19는 우리가 구현한 ai assistant 의 agentic performance를 측정하는 벤치마크를 구현할거야. /grill-me (평가 하네스 계획 첨부)"
- [안진영, 10-21, P19] "/to-tickets p-19"
- [안진영, 10-22, [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)] "다음거 구현하자 /implement"
- [안진영, 10-22, Wiki] "… 우리 가장 최근 remote repo 코드 기준으로 내용이 안맞는 부분을 전부 가져와준뒤 나를 그릴링해줘"

## 3. What AI Did Well

- **Spec to merged code in about a day (P19).** The P19 spec was grilled and split into 3 tickets. All four PRs, spec and three tickets, merged on 10-21 and 10-22 ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)–[#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)).
- **Independent review caught real bugs before 함재현 saw the code.** Before review, the scorer counted an ASK as recalled without its words. The dataset accepted a plain lookup as the expected "ask the other reading". A sticky header made the OCR read a class 30 minutes late. Each was fixed with a failing test first ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Inspection before fixing (OCR).** The agent listed 28 ways a timetable picture could fail. 18 new tests failed on the old code, and dark mode went from no class read to 13 of 14 ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).

## 4. Hallucinations / Errors

- **"Global Events send no socket signal".** An audit claimed it, and I passed it on to the team. The main server does send `global-events-changed` (`main-server/src/global-events/global-events.service.ts:171`). It was caught when the documentation draft was checked against the code again. Cost: one wrong recommendation to the team.
- **"1270 tests before and after".** This was in [#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)'s description; the real counts were 1260 and 1276. A review subagent caught it, and the PR text was corrected.
- **A review note on [#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)** placed `version-rename.tsx` inside `FullScreenPanel`. It isn't there; a correcting comment was posted the same hour.

## 5. Prompt Revisions

- **Before:** "fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자"
- **After:** "그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐" + "너무 특정케이스에 대해서 rule based로 하면안될듯?" + "일단 어떻게 고쳐야할지 계획나오면 pr올려"
- **Why it worked:** asking for an inventory and a plan PR first turned one-off fixes into one general mechanism, colours measured from the picture. It also let 함재현 shape the fix before the code: the room floor at 0.5, and the `…` rule ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).

## 6. Manual Fixes and Why

- **Code:** no code was edited by hand by 안진영 this iteration.
- **Decisions people made:**
  - keep a 0.5 confidence floor only for linking rooms, so a misread digit can't point to the wrong building ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113), 함재현's review);
  - delete AI matching instead of renaming it;
  - set the documents' party / active party / Quest wording.

## 7. Takeaway for Iteration 3

- Ask for a plan PR and an independent review before every code PR; they caught more than the tests did.
- Treat an agent's audit claims and test counts as hypotheses: re-run or re-read the code before passing them on.
