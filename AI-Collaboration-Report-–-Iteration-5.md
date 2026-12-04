# SNU Now: AI Collaboration Report – Iteration 5

**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현

**Version:** 5.0 (Iteration 5, 2026-11-21 ~ 2026-12-04) · **Last updated:** 2026-12-04

**Tools used:** Claude Code (Fable 5.2, Opus 5.5), Claude in Chrome

## 1. Where AI Was Used

Claude Code wrote the code, tests, eval sets, specs, and PRs: every Iteration 5 commit on 5.0/Main carries a Co-Authored-By: Claude trailer (git grep -l "AI-generated with Claude" lists the files). We tried **main orchestration**: 윤유상 talked to one main Fable session, which drew each decision over the real app screen, handed tickets to Opus work sessions, reviewed their reports, and released. Its tools: a hand-over file at each account switch (11-24, 12-03), a building session paired with a strict reviewing agent, a scouting session that prepared the next area without merging, and from 12-01 one session per topic that 윤유상 could also talk to directly. Subagents read widely (200 posts, lecture slides). Each member ran a smaller version: 김태현 an orchestrator for P10, 안진영 a review subagent ([#828](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/828)–[#833](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/833)), and 함재현 parallel sessions on stacked branches ([#699](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/699)–[#721](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/721)).

**Not used:**

- **Criteria:** people decided what counts as an event, how titles read, and "simple is the best" ([#1003](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1003)).
- **Phone checks and merges:** people tried screen changes on a phone; no PR was merged without a person's approval.

## 2. Prompt History

- [윤유상, 11-22, Orchestration] "재현은 가능하면 Opus5.5 Extra 하위세션으로 진행하고, 너는 메인 오더와 리뷰 및 피드백 + orchestration을 진행해줘."
- [김태현, 11-27, [#649](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/649)] "탭 없애버리고 하나의 목록으로 그냥 두자. … 진로/이벤트/축제로 나누는 규칙이 있다고 했잖아, 이 코드 자체도 없애버리는거에 대해서는 어떻게 생각해?"
- [안진영, 11-24, P08, lightly edited in the log] "그럼 일단 sentry + posthog를 베이스로 계획을 짜볼래? …"
- [함재현, 11-27, [#699](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/699)–[#721](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/721)] "'충돌이 없는 것' 묶어가지고 몇 개 세션에서 … 구현할 것인지 …"

(Full log: [Iteration 5 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Iteration-5-%E2%80%93-Prompt-Log))

## 3. What AI Did Well

- **Two tracks at once:** on 12-03, five UI Releases ([#997](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/997)–[#1001](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1001)) shipped while a metrics track built an evaluation set in one evening: 200 random posts with agent labels and a three-step scorer ([SET-C.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/5.0/Main/main-server/eval/collection/SET-C.md), [#1002](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1002)).
- **A persona test that set the order of work:** on 11-21 the agent used the app as five personas on 30 tasks, as in the lecture; 13 fixes were merged that day ([#388](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/388)–[#412](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/412)).
- **Refactoring alongside requests:** a read-only survey on 11-27 left a backlog that later fixes folded in, so one map mark ([#909](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/909)) and one text box ([#814](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/814)) serve every screen.

## 4. Hallucinations / Errors

- **An API called unavailable** (윤유상, 12-03): the agent said Kakao's walking directions were closed to us; our server had used them since [#28](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/28). Caught when 윤유상 pasted a Kakao forum post ("된대잖아"); cost: a person's own search to correct the agent.
- **Explaining without looking** (윤유상, 12-03): the main session said a 파티's event schedule was editable, but a screenshot showed it locked ([use-form-state.ts L294](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/5.0/Main/mobile/src/screens/party/form/use-form-state.ts#L294)).
- **Weak evidence read as fact** (함재현, 11-24): the beta draft counted turning on a 파티's activation as a meeting, though people do that out of curiosity. Cost: the metric was redefined as a survey question ([Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Beta-Testing-Plan)).

## 5. Prompt Revisions

- **Before** (함재현, 11-27): one prompt per ticket → **After**: "그냥 한 프롬프트로 20 올리고, 기다리기 시작하면 … 다음 티켓 …". No session sat idle while its PR waited for review: fourteen tickets in about 12 hours.
- **Before** (김태현, 12-02): design notes in tables → **After**: "표는 일단 전부 삭제하고. … 와이어프레임 안에서 표시가 됐으면 좋겠어". A screen that already shows a rule needs no table to repeat it.
- **Before** (윤유상, 11-27): "…진짜 우리 앱 화면 같이 해주면 안되나?" → **After** (11-30): "항상 실제화면에 기반한 아티팩트로 제안서를 작성해줘." Options then came as drawings over real screens.

## 6. Manual Fixes and Why

Every Iteration 5 commit was made with the agent, so there is no hand-made fix to list. Instead, people overruled these proposals:

- **Plain 찾기 cards** (김태현, [#621](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/621)): 관심 없음 and 참여 신청 left the cards for the 모집글 sheet.
- **The 새내기 가이드 informs only** (안진영, [#817](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/817)): completion was dropped rather than reworked.
- **No exception rules** (윤유상, [#968](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/968)): a greeting-only chat is kept too; simple rules are easier to trust.
- **A metric put back** (윤유상, 12-03): the agent dropped shuttle and route times; they returned as "나름 중요한 축".

## 7. Takeaway for the Beta and the Poster

- **Decisions by people, build and check by AI:** AI builds fast but errs when it speaks without checking the screen or the code.
- **Evidence first:** a file line, a screenshot, or an eval run behind every number on the poster.
- **Fixed sets:** the persona test and set C told us what to fix; the beta should reuse them.
