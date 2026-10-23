# SNU Now: AI Collaboration Report – Iteration 2

**Team 9, Bonnie and Claude:** 김태현, 안진영, 윤유상, 함재현

**Tools used:** Claude Code (Opus 5.5, Fable 5.1), Claude Design (wireframes)

## 1. Where AI Was Used

Claude Code wrote the code, tests, specs and tickets in `.scratch/iteration-2/`, PR descriptions and reviews; all 47 Iteration 2 commits on `2.0/Main` carry a `Co-Authored-By: Claude` trailer, and `git grep -l "AI-generated with Claude"` lists the files it changed. The skill flow stayed as in Iteration 1 (`/grill-me` → `/to-spec` → `/to-tickets` → `/implement`; see [Iteration 1, §1](AI-Collaboration-Report-–-Iteration-1#1-where-ai-was-used)). The one exception was small fixes found by using the app on a phone: rather than a full spec, the agent checked each report against the code, wrote a short plan, and split that plan straight into tickets (P20, [#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)). It also did the DevOps work: the Dev Server deployment ([#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82)) and Production on AWS ([#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109), [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)).

**Not used:**

- **AWS account:** the account, its IAM users, the budget alerts and every command against it were handled by people; the agent had no AWS credentials ([#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)).

## 2. Prompt History

- [함재현, 10-17, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)] "/grill-with-docs … 인간의 Prompt로부터 필요한 내용을 파싱하고, 정제된 데이터로 넘기고, 따라서 정확도를 높일 수 있는 툴들을 같이 설계하고 싶어."
- [김태현, 10-17, [#78](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/78)] "/grill-with-docs P4+P5 통합: development 브랜치를 과제 CPU 서버 B에 Docker Compose로 자동 배포하는 dev 환경. …"
- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] "p19는 우리가 구현한 ai assistant 의 agentic performance를 측정하는 벤치마크를 구현할거야. /grill-me (평가 하네스 계획 첨부)"
- [윤유상, 10-21, [#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109)] "/grill-with-docs 현재 서비스를 AWS kubernetes로 올리려고 생각중이야. … Terraform을 이용해서 관리를 할거야. … AWS ECR을 포함한 CI/CD 파이프라인 구축이 목표야."

(Full log: [Iteration 2 – Prompt Log](Iteration-2-–-Prompt-Log))

Each member reviewed their sessions with the course's session exporter; sharing them showed what kept grilling short and stopped over-engineering: state what is settled, grill one open question at a time, and cut what a grill inflates.

## 3. What AI Did Well

- **Spec to merged code in about a day** (P19, the AI chat's benchmark): the spec was grilled, reviewed against the code (13 points, all applied) and split into 3 tickets; all four PRs merged on 10-21 and 10-22 ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)–[#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)).
- **AWS Production in about 8 hours** (A01, [#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109), [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)): the agent wrote the spec, Terraform, Kubernetes manifests and release workflow (89 files), from the first `/grill-with-docs` to a live EKS cluster. Time saved: work estimated at 2–3 days took about 8 hours.
- **Independent review caught real bugs before a teammate's review:** a scorer that counted an ASK without its words, and a sticky header that made the OCR read a class 30 minutes late; each got a failing test first ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).

## 4. Hallucinations / Errors

- **"Global Events send no socket signal"** (`main-server/src/global-events/global-events.service.ts:171`): an audit claimed it and 안진영 passed it on, but the server does send `global-events-changed`. Caught when the documentation draft was checked against the code. Cost: one wrong recommendation to the team.
- **A test that expired** ([#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79), `main-server/test/sub-quests.e2e-spec.ts`): an agent-written test assumed a Sub Quest ending on 10-13 had not ended, so main-server CI went red on every branch from 10-14. Caught in [#78](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/78)'s CI; 김태현 had the fix pin the clock in that test only. Cost: three days of red CI and a blocked Dev Server deploy.

## 5. Prompt Revisions

- **Before** (안진영, 10-22): "fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자" → **After** (10-22): "그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐" + "너무 특정케이스에 대해서 rule based로 하면안될듯?" + "일단 어떻게 고쳐야할지 계획나오면 pr올려". Asking for an inventory first, and opening the PR with only the plan, turned one-off fixes into one general mechanism, colours measured from the picture, so dark mode went from no class read to 13 of 14 ([#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- **Before** (윤유상, 10-22): "NetworkPolicy 까지는 과하다고 생각해 아니면 넣어야 한다고 생각해? …" → **After** (10-22): "그냥 처음부터 제대로 하고 끝내고 싶은 마음이 있는데?" Asking for an opinion got advice to add them after the first Release; stating the goal put a default deny with per-server NetworkPolicies into the first Release ([#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)).

## 6. Manual Fixes and Why

No code was hand-edited; people made these calls instead of the agent:

- **AI chat framework** (P07, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80), 함재현): 함재현 made the agent defend its choice of no LangChain or LangGraph before accepting it (ADR 0005). Why: the choice shapes every later AI feature.
- **AI benchmark answers** (P19, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107), 함재현's review): the agent's spec counted a question alone as right for a request that reads two ways; 함재현 required answering one reading and asking about the other. Why: one right answer makes the prompt fix measurable.
- **Dev Server deployment** ([#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82), 김태현): Docker Compose, pulled by the server on a timer, instead of Kubernetes. Why: the course server is an unprivileged LXC, reachable by ssh only from campus.

## 7. Takeaway for Iteration 3

- Have the plan reviewed before any code, and an independent agent review the code before a teammate does; those reviews caught bugs the tests missed ([#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)).
- Treat an agent's audit claims as hypotheses: re-read the code before passing them on.
