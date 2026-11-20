# SNU Now: AI Collaboration Report – Iteration 4

> **Placeholder (2026-11-20):** this page was made for Iteration 4 and still holds Iteration 3's content below. It is replaced when the Iteration 4 text is ready.

**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현

**Tools used:** Claude Code (Opus 5.5, Fable 5.1), Claude Design (wireframes)

## 1. Where AI Was Used

Claude Code wrote the code, tests, eval sets and their runs, specs and tickets in `.scratch/iteration-3/`, PR descriptions and reviews; 64 of the 77 Iteration 3 commits on `3.0/Main` carry a `Co-Authored-By: Claude` trailer, and `git grep -l "AI-generated with Claude"` lists the files it changed. New this iteration: every AI feature was measured on a frozen eval set before and after its fix, and an agent reviewed each PR before a person did. It also did releases: OTA updates and the Android APK built in CI, and AWS Terraform.

**Not used:**

- **Keys and release tags:** the Anthropic key in Parameter Store, the signing keys and every release tag were set by people with their own commands; the agent never saw a key value ([#207](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/207)).
- **Paid eval runs without approval:** the agent estimated each run's cost, and a person approved it before anything ran (P05 R1, P11, A01).

## 2. Prompt History

- [윤유상, 10-26, P07] "… 그리고 점점 똑똑해지는 agent를 설계하고 싶어. 얘를 들면 학관(학생회관)같은 줄임말을 더 잘 알아듣게 되고, 초성 같은 것도 더 잘 알아듣게 되는 등 …" + "이제 시나리오 4에서 스스로 똑똑해지는 방법에 대해서 조사해줄래? 어떤식으로 하면 깔끔하고 멋진 앱이 돼?"
- [안진영, 10-27, [#156](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/156)] "p06에 대한 계획을짜볼까? … 일종의 새내기 학생의 튜토리얼같은거야. … 재학생만 알수있는 지식들을 줄테니까 기다려. 관정예약은 이전처럼 기능구현하면돼. metric은 어떻게 추가하면좋을까?"
- [함재현, 11-03, P12] "이거랑 p05 안 references 폴더의 검색 개선 단계 md 파일 참고해서 … 두 기능의 구조 및 ai chat assistant의 시스템 프롬프트나 툴 및 툴 참조 구조를 어떻게 바꿔야 할지 검토 및 고안하고 제시해봐."
- [김태현, 11-05, [#199](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/199)] "… 도보 MAE를 계산할때 지금 30쌍 실측 데이터를 보면 5분 이내의 값이 많아서 +-2분으로 하면 이런 것들이 대부분 통과되거든? 그래서 기준을 좀더 strict 하게 min(+-25%오차, +-2분) 이 기준으로 바꿀 생각을 하고 있어 … 기반으로 /grilling 을 시작하자."

(Full log: [Iteration 4 – Prompt Log](Iteration-4-–-Prompt-Log))

Each member reviewed their own sessions with the course's session exporter; sharing them showed the habits that kept results trustworthy: fix the test set and its pass marks before the first run, approve the agent's cost estimate before any paid run, tell the agent what is already decided, and never tune on the cases kept for the final check.

## 3. What AI Did Well

- **Spec to merged code in a day:** P12's spec was opened on 11-05 and its five ticket PRs merged the same day ([#211](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/211)–[#215](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/215)); P03's OTA updates took two days from spec to seven merged PRs ([#127](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/127)–[#133](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/133)).
- **Agent review caught real bugs before a person did:** a pattern check that froze the server for 5.6 s on one input (ReDoS, [#175](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/175)), phone numbers sent out unmasked ([#147](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/147)), and 고려대 문화관 read as a building on Gwanak ([#215](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/215)); each got a failing test first.

## 4. Hallucinations / Errors

- **A release check that expected an old tool's output** ([#191](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/191)): the release script checked the APK's signature by reading an older apksigner's output. The newer build tools print it differently, so the first release on 11-03 shipped the servers but failed at the app. Caught when that job failed; fixed in [#190](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/190) and [#191](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/191). Cost: a second release tag for app 1.0.1.
- **A PR description of code that does not exist** ([#174](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/174), P07): the PR said rows past 10,000 move to a nightly job, but no code does that, and [#173](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/173) and [#174](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/174) gave different numbers from their tickets. Caught in 안진영's review on 11-02. Cost: one more review round.

## 5. Prompt Revisions

- **Before** (안진영, 11-04): "재개해" → **After** (11-04): "재개하기전에 각 에이전트가 하려고 하는일이 뭔지 조사하고 문제될게 없는지 조사해봐" + "3개씩 돌리자. 테스트도 제한하고". Resuming five agents at once had crashed the WSL VM twice; asking for an audit first produced written load rules (at most 3 agents, 2 test workers, one container test at a time), and there was no crash after.
- **Before** (윤유상, 10-28): "2024, 2025, 2026년 논문은 좋은 것이 없나? AI는 트렌드가 중요한데." → **After** (10-28 – 11-01): "내가 기본적으로 기대하는 것은 최소 25, 26년도 논문의 응용이기는 해. … 결과물은 논문을 기반으로 technical depth가 훌륭한 시나리오 4 기능이어야해." Asking only whether recent papers existed got a broad survey; stating the bar, a 2025–26 paper applied to the feature, turned the research into a design: matching rules the model proposes and a replay checks ([#175](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/175)).

## 6. Manual Fixes and Why

No code was hand-edited; people made these calls instead of the agent:

- **One right answer per test case** (P06, 안진영): the agent marked some test cases as having two right answers. 안진영 asked for exactly one, and when a request could mean two things, the right answer is to ask the user back. Why: the AI should behave the same way every time, and a case where two answers both pass cannot show whether a fix worked.
- **Shipping only shuttle times that were measured twice** (P11, [#201](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/201), 김태현 as PM): the app does not use the waiting times worked out from the log, and uses a ride time only when it was recorded on two different days. Why: one day of records is not enough to promise a time to a user.

## 7. Takeaway for Iteration 4

- Fix the clock or put dates far ahead in every test; a test date that passed broke CI in Iterations 2 and 3 ([#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79), [#208](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/208)).
- Measure before and after on a frozen set, and say which numbers were tuned on it.
- Run only as many agents as the machine can carry: write the load rules before a long run.
