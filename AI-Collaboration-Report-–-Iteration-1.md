# SNU Now: AI Collaboration Report – Iteration 1

**Team 9, Bonnie and Claude:** 2022-11694 김태현 · 2022-15804 안진영 · 2022-14175 윤유상 · 2022-11314 함재현

**Period:** 2026-09-28 ~ 2026-10-11 · **Tools used:** Claude Code (Claude Fable 5.1, Claude Opus 5.5), Claude Design (wireframes)

## 1. 🤖 Where AI Was Used

All code was written with Claude Code: all 67 squash-merged PR commits on `1.0/Main` carry a `Co-Authored-By: Claude` trailer. Every piece of work went through one process, built from three of Matt Pocock's agent skills (mattpocock/skills, in `.claude/skills/`):

1. **`/wayfinder`** maps a large chunk of work as decision tickets and grills the team on each until the route is clear. Run once at the start.
2. **`/to-spec`** turns the settled conversation into one spec per task (`.scratch/iteration-1/P<NN>/spec.md`).
3. **`/to-tickets` and `/implement`** split a spec into tickets with blocking edges, then implement each as one branch and one PR.

Outside this flow, the wireframes and the design system were made in Claude Design and ported to code in P06-01 (#50).

**Not used:** keys, OAuth clients, `.env`; the shuttle route line and 26 building–outline links, checked on a map (#29, #31).

## 2. 💬 Prompt History

- [안진영, 10-05] design rework: "로그인페이지는 다시 만들어야할거같아. 1. 서울대를 눌렀을때 google 로 로그인하는 내가 준 [Image #5] 사진처럼 떠야하고 눌러서 로그인했을때 도메인이@snu.ac.kr 인지 확인하고 아니면 저 로그인 실패했단 문구가 뜨도록 해야해. …"
- [윤유상, 09-28] ticket implementation: "/implement .scratch/iteration-1/P04-repo-setup/issues/13-mobile-app-placeholder.md … 개발 서버를 띄운 뒤 Android 에뮬레이터에서 placeholder 화면이 보이는지 확인해줘. …"
- [김태현, 09-28] documentation: "… iter1의 kickoff meeting은 (slack 파일 링크) 이게 미팅로그거든? 이거 기반으로 채워봐. 주의할 점은 미팅로그지 자세한 스펙 설명, 등등.. 불필요한 데이터는 다 버려도 돼 …"
- [함재현, 10-08] prompt design via /ask-matt: "/ask-matt p27에 있는 모든 티켓 한 번의 프롬프트로 구현시키고 싶고, 각 티켓에서 what to build를 확인한 후에 '그럼 지금은 어떻게 되어있는지'를 코드 상으로 클로드가 확인한 다음에 아 이걸 what to build 내용으로 바꾸면 되겠구나 생각하도록 만들고 싶음. …"

(Full log: [Iteration 1 – Prompt Log](Iteration-1-–-Prompt-Log))

## 3. ✅ What AI Did Well

- **Unfamiliar stacks, finished code:** most of the stack was new to the team, yet four servers (#2–#8) and both native Kakao map modules (#56, #64) shipped within two weeks.
- **Test volume:** 1,198 main-server tests in 87 files (#43), with concurrency cases named per PR.
- **Research:** five primary-source notes in `.scratch/research/`; #24's finding that the shuttle feed reports stops only reshaped P07/P15.

## 4. ⚠️ Hallucinations / Errors

- **Wrong facts in research** (#24, `external-sources.md`): three false claims (Co-op terms, `.header .date`, Google's test-user cap) and ~25 wrong citations. 윤유상 re-fetched every page; #17, merged before review, was rolled back.
- **Hermes lacks `toSorted`** (`plain-map.tsx:50`): Expo Go crashed; Jest on Node could not catch it. The polyfill (#64) then loaded after the mocks and crashed the app at start again (#66).
- **UI from a dead wireframe style** (#50): the middle nav button came from an unused `plusStyle`; touch targets overlapped while every Jest test passed. Caught by review and coordinate taps.
- **Acting without checking:** installed skills declared "not registered" without reading `~/.claude/skills/`; extra DB columns nobody asked for; research subagents with no stated model or scope ran an hour into the usage limit.

## 5. 🔁 Prompt Revisions

- **Before** (안진영, 10-04): "p06 1번 티켓 구현해줘. 이미 정해둔 디자인시스템이 (artifact link)" → **After** (10-05): "P06 1번 티켓. 닫은 PR #34의 디자인 시스템 코드를 가져와서 시작해. 새 티켓에 맞게 안 쓰는 컴포넌트는 빼고 빠진 건 추가하고, 웹 스크린샷을 찍어서 디자인 시스템 미리보기와 비교해서 고쳐." The first run outgrew its scope and was rolled back (#33, #34); the second named the starting code, what to drop, and a check.
- **Before** (윤유상, 10-06): "각 커밋은 빌드와 테스트가 통과해야 한다" → **After**: "subagent를 통해서 앱을 실제로 에뮬레이터로 띄워서 QA 해보도록 해줘." With "tests pass" as the only bar the agent never launched the app; naming the means and the actor produced the QA behind #73.

## 6. ✋ Manual Fixes and Why

No code was edited by hand. Instead, people stepped in, most notably on the items below, and had the agent rewrite the code.

- **Table schemas:** every schema was reviewed by a person. Why: the agent added fields on its own judgement, and a schema is the hardest thing to change later.
- **Session design (P04-07):** after two agent research notes, the team chose one app session per User and a `sessions` table read on every request. Why: signing the old phone out automatically is a product rule that affects every User, so the team had to accept it rather than let the research decide.

## 7. 📌 Takeaway for Iteration 2

- Put the verification means in the prompt: "run it on the emulator", not "tests pass".
- Spec against real data before implementing; the P07-01 and P06 restarts each cost a day.
