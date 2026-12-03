# SNU Now: Iteration 5 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 5](AI-Collaboration-Report-–-Iteration-5).

Prompts sent to Claude Code during Iteration 5 (2026-11-21 ~ 2026-12-04), quoted verbatim or lightly edited, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

> **TODO (윤유상):** add your own entries under the headings below, in date order, in the same form: `- [name, MM-DD, task or PR] (what the prompt was for) "prompt"`.

## Spec, scoping and working rules

- [윤유상, 11-21, Working rule] (one sentence on what a PR changes before it is merged)
  "앞으로 머지하기 직전에 어떤 내용의 PR이 머지되는지 한문장으로 설명하도록 해줘."
- [윤유상, 11-21, Working rule] (a PR that asks for screenshots is not merged until they are there)
  "추가적으로 pr 중에 스크린샷을 요구하는 것은 그것이 채워지기 전까지 머지할 수 없도록 해줘"
- [윤유상, 11-22, Orchestration] (a batch of Assistant feedback handed over; the main session orders, reviews and orchestrates)
  "AI assistant 관련 피드백 전체를 전달해줄게. 내가 알기로는 일부 피드백은 이미 수정한 것으로 알고 있으니 수정했으면 했다고 알려줘.
  
  1. [AI chat으로 관정도서관 예약] - 첨부 이미지 1, 2
  
  • 시간 조절 UI 만들기: ‘관정도서관 7층 노트북존 예약해줘’ → 로그인. 이후에 예약 카드가 나오는데, 시각을 지정할 수 있는 UI가 없음. AI가 그냥 먼저 임의의 시간으로 채워서 카드를 띄우고, 조절하려면 ‘오후 두시부터 여섯시까지 해줘’ 식으로 다시 채팅으로 접근해야 함.
  • 자리선택 GUI 확대 기능 추가: ‘다른 자리 고르기’를 눌렀을 때 뜨는 GUI 창이 확대가 되지 않음. 확대하면서 지금 ‘7..’로 보이는 자리번호도 다 보였으면 좋겠음 → 자리번호가 안보여서 내가 눌러서 바뀐 카드의 자리번호가 내가 누른 자리가 맞는지를 알 수가 없음 + 내가 원하는 자리를 제대로 눌렀는지를 알 수가 없음..
  2. [파티 생성도 지도로 답하게 수정] - 첨부 이미지 3
  
  • ‘내일 안진영이랑 학생회관에서 두시에 만나는 파티’ 프롬프트를 입력했을 때, 지도에서 카드나 뭔가 UI를 띄워서 접근하게 하도록 바꾸기, 지금은 예전처럼 채팅에 카드를 띄워 답함..
  • + 지금 대답을 보면 ‘내일(11/20) 학생회관에서 안진영과 만나는 파티를 찾았지만, 그 시간에 참여할 수 있는 공개 파티는 없었어요.’ 라고 먼저 답함(어색). iter3에서 넣어놨던 ‘파티 생성 요청 시 원래 파티중에 있는지 찾아보고, 있으면 그걸 우선 제안’ 때문에 이런식으로 답하는 것 같은데, 있으면 알려주면서 참여 제안을 해주면 되고 없으면 굳이 없다고 말하는게 아니라 그냥 새 파티 만드는 제안을 해주면 되는 일 아닌가? 고칠 수 있는 문젠지 모르겠음..
  3. [두 가지 이상의 요청을 하면 맨 마지막 카드만 줌] - 첨부 이미지 4
  
  • 16시에 관정 갔다가 19시쯤 저녁 먹으려고 하니 스케줄 짜달라 하면 두 번째 요청만 들어줌. 그리고 내가 16시쯤 220동에서 수업이 끝나서, 관정으로부터 식당을 추천해주는 게 아니라 220동에서 이동하는 걸로 인지를 함.
  4. [ui 개선- 가능하다면 추가 필요 질의를 선택지로] - 첨부 이미지 5
  
  • 파티 게시판이나, 장소(지도 위로 마커 위치시켜서 고르는 버튼), 시간(파티 만들 때처럼 직접 날짜 시간대 굴려서 선택) 등은 사용자가 텍스트를 추가로 입력하지 않게 하고 카드/버튼 조작으로 결정할 수 있게 하면 좋을 것 같음..
  5. [시간표 수업 있을 때 파티 만들어달라 하기] - 첨부 이미지 6
  
  • 수업 있는 시간대 파티 만들어달라 하면 아무 말 없이 @@ 수업. 이렇게만 보여줌. 뭐 어쩌라는 거냐는 질문과 ?? 라는 질문을 이어가도 동일하게 수업만 보여줌. 이해하기 어렵거나 조금 불친절하다 느낄 수 있을 듯..
  6. [ai에게 파티 올린 거 수정 요청] - 첨부 이미지 7, 8, 9
  
  • ai가 현재 코드 상 이미 올린 파티 글을 수정할 수 있는지는 모르겠음. 사용자 입장에선 저렇게 방금 올린 거 수정을 요구할 수는 있을 듯한데, 문제는 ‘새로 올린 게 아닌 같은 카드다‘ 라고 하고서 실제로는 두 개 파티가 올라갔다는 점.
  7. [이해하기 어려운 문구 수정] - 첨부 이미지 10, 11
  
  • 밥 약속 잡고서 파티 만들었을 때 ‘답이 없어도 14:00에 가면 돼요’ 문구가 나옴. 뭔가 수락을 하면 저게 어느정도 이해가 가겠는데 파티를 만들어줄 때 저 말을하니 무슨 말인지 이해하기 어려움.
  • 안진영 • 자리모름의 ‘자리모름’을 이해하기 어려움. 지금 위치를 모른다는 건가? 아니면 전 수업이 없어서?(시간표가 등록되어 있지 않은 것인지 등.) 적어도 ‘자리 모름’보다는 ‘위치 확인 불가’ 정도가 나을 듯. 물론 이것도 약속 시간때 위치를 모른다는 건지, 실시간을 말하는 건지 처음 쓰는 사용자 입장에선 헷갈릴 듯.
  
  
  첨부 이미지 혹은 피드백들은 outdated 되어 있을 수 있으니 참고해줘. 재현은 가능하면 Opus5.5 Extra 하위세션으로 진행하고, 너는 메인 오더와 리뷰 및 피드백 + orchestration을 진행해줘."
- [김태현, 11-22, Orchestration] (starting the orchestrator on the app-fixes PDF, asking only the open decisions and an OK before each spec PR and merge; P10) "snu-now-app-fixes/snu-now-app-fixes-orchestration.pdf 를 처음부터 끝까지 읽어. 너는 이 문서의 오케스트레이터야. 0장 순서대로 진행하고, 나한테는 3장의 "남은 결정"만 물어봐(05번 목업 포함). 같은 폴더의 items.md와 screens/에 원문과 스크린샷 원본이 있어. spec PR을 열기 전과 각 PR을 머지하기 전에는 내 OK를 받아."
- [김태현, 11-23, Design] (the `/to-spec` for posting the main server's warnings and errors to Slack, with the human steps kept apart; A2) "/to-spec 기준은 server-logging-guide.ko (1).pdf다(작성자와 합의한 확정안). 사실은 이 세션에서 검증한 결과를 따른다.
  - 먼저 origin/5.0/Main에서 worktree를 만들어 들어간다(브랜치 5.0/A02-server-error-alerts). 지금 체크아웃은 4.0 브랜치라 .scratch/iteration-5가 없다.
  - spec 위치는 .scratch/iteration-5/A02-server-error-alerts/spec.md. 저장소 관례대로 영어로 쓴다.
  - 범위: main 서버의 warn·error → Fluent Bit(logging 네임스페이스, terraform helm_release) → 비공개 채널 #team9-main-server-error(만들어 둠). socket과 worker server도 슬랙 채널은 만들어 뒀다. 나머지 두 서버도 최종 목표이긴 하니, 두 서버(socket,worker)의 확장성도 염두에 두고 작업한다.
  - 사람이 할 일(슬랙 웹훅, Secret, terraform apply, Production 확인)은 사람 몫으로 구분한다. terraform apply는 계정 주인이 한다.

  PR은 아직 올리지 않는다."
- [김태현, 11-23, Orchestration] (the `/to-tickets` for A02: agent tickets for PR A and PR B, human tickets for the webhook and `terraform apply`; A2) "/to-tickets .scratch/iteration-5/A02-server-error-alerts/spec.md 를 티켓으로 나눠 줘.
  - worktree .claude/worktrees/A02-server-error-alerts 안에서, issues/NN-&lt;slug&gt;.md 로 만든다. 저장소 관례대로 영어로 쓰고, 각 티켓에 Status와 Blocked by 줄을 넣는다.
  - 구현 티켓은 ready-for-agent로 둔다. 범위는 PR A(LOG_FORMAT·로그 규칙, 시험 API, Log test 페이지)와 PR B(파이프라인과 bats 테스트, terraform·README)다. 티켓마다 어느 PR에 들어가는지 적는다.
  - spec의 People's steps는 ready-for-human 티켓으로 둔다. 슬랙 웹훅, 진짜 웹훅으로 로컬 실행, 팀 공지, PR A 머지와 Release, 계정 주인의 plan과 순서대로 apply, Production 확인이다. 웹훅 URL은 어디에도 적지 않는다고 각 티켓에 쓴다.
  - socket·worker 연결은 티켓으로 만들지 않는다(Out of Scope).
  -

   작업이 다 끝나면 5.0/Main으로의 PR을 연다."
- [안진영, 11-23, UAT cycle 2] (UAT cycle 2 run on the school server with fake accounts; the agent reads the scenario sheet and builds commands that set or roll back each situation; lightly edited)
  "거기 혹시 a서버는 코드를 어떻게 받아왔어? 어디 버전으로 하고 있어? 저번 uat cycle 1 때 a서버를 이용해서 가짜 계정으로 uat를 진행했는데 비슷하게 b서버에다가 만들어서 이번 uat를 진행하려고 해. uat 시나리오는 다음 시트를 정독해. [link] 보면 우리(개발진)가 중간중간 개입해서 앱 내 데이터나 상황을 바꿔줘야 하는 상황이 있을 수도 있어. 꼼꼼하게 읽어보고 있다면 알려주고, 어떤 커맨드나 명령어를 쏴주면 해당 상황으로 바로바로 바꾸거나 롤백할 수 있도록 구현하면 돼. … 또 질문 있니?"
- [안진영, 11-23, Catching an error] (the UAT build must run the frozen version's code; only the test config and fake data may change; lightly edited)
  "아니 근데 코드가 22-12에서 달라지면 uat를 하는 의미가 없잖아. 그러니까 22-12의 동작 코드는 문제가 없는데 너가 넣은 테스트 config나 가짜 데이터의 디테일을 잘못 넣었단 거지?"
- [안진영, 11-23, P08] (telemetry planned through a long conversation before any spec; the agent explains the paths with our project as the example; a side reference is cut here; lightly edited)
  "우리 텔레메트리를 이제 어떻게 짤지에 대해 고민을 해봐야 해. 내가 telemetry를 잘 몰라서 일단 너랑 아주 구체적으로 어떻게 할지 계획을 많은 대화를 하며 짜 가야 할 듯하다. … 일단 내가 이해한 바로는 텔레메트리는 유저 행동 추적 + 기능 제대로 작동하는지에 대한 여부 + 크래시 수집 정도 기능을 구축해서 우리가 모니터링하고 유지보수에 반영하도록 하는 시스템인 것 같아. 근데 이때 어떤 경로를 통해 유저 행동을 추적하도록 구현하는 거지? 그리고 크래시 수집은 어떤 식으로 하는 거야? 우리 프로젝트를 예시로 설명해"
- [안진영, 11-23, P08] (no fixed tool: whatever fits our DevOps and framework best; lightly edited)
  "근데 꼭 firebase일 필요 없어. 우리 devops와 프레임워크에 가장 적합한 형태로 개발하는 게 좋아."
- [윤유상, 11-24, Orchestration] (the prompt that starts a main orchestration session after an account switch: read the hand-over file, report the state, then delegate)
  "이 세션은 SNU Now 작업의 메인(오케스트레이션) 세션이야. 계정을 바꿔서 이전 세션들은 읽기만 되고 이어 쓸 수 없어.
  
  먼저 아래 인계 파일과 프로젝트 메모리(MEMORY.md)를 읽고, 열린 PR을 GitHub에서 확인한 뒤 현황을 세 숫자로 알려줘. 이전 세션의 대화 기록(jsonl)은 읽지 마. 인계 파일과 티켓 파일로 충분해.
  
  (인계 파일의 경로)/HANDOVER-2026-11-23.md
  
  그다음 순서대로 해줘.
  1. PR 526, 528이 승인됐으면 머지 줄에 넣고 릴리스.
  2. 인계 파일의 "The next task he named"(카드를 내릴 때 모든 답이 부드럽게)와 "A fault he found"(301동 메뉴를 물었는데 지도에 302동이 남는 문제)를 하위 세션에 맡겨줘.
  3. 폰 미리보기 세션을 새로 시작해줘. 지금 도는 것은 이전 세션이 남긴 프로세스야.
  
  메모리에 있는지는 모르겠는데, 하위 세션은 Opus 5.5 Extra effort로 진행해줘."
- [윤유상, 11-24, Orchestration] (side sessions were started at another setting than instructed)
  "그런데 내가 하위세션은 Opus 5.5 Extra effort로 하라고 하지 않았나? 다 Medium이네. 그리고 UI 디자인은 Fable 세션인 너가 직접 해주거나 하위세션을 Fable Medium으로 변경했으면 해."
- [윤유상, 11-24, Orchestration] (asking whether the main session reviews what its side sessions produce)
  "메인 세션인 너는 하위세션의 작업물을 전혀 리뷰 안하나?"
- [윤유상, 11-24, Working rule] (request and response logs as evidence in a PR before it is queued)
  "Test results에 예상되는 요청 응답 로깅과 에러 케이스 로깅을 json 형식으로 달도록 하게 해줘. 그것을 보고 내가 머지 큐에 넣을지 말지 결정할게."
- [안진영, 11-24, P08] (Sentry and PostHog as the base: only visit counts first, built to grow, crash collection included; plan, then a spec to approve; lightly edited)
  "그럼 일단 sentry + posthog를 베이스로 계획을 짜볼래? 일단 유저 행동 추적은 일단 접속 횟수 정도만 넣어두고 점차 다양한 지표를 추가할 예정이야. 확장성 고려해서 짜야 하고, 크래시 수집은 넣어야 할 것 같은데 계획을 짠 다음 명세를 줘서 승인받으면 진행하려고 해. 일단 계획을 짜볼까? 더 질문 있니?"
- [안진영, 11-24, P08] (a teammate's feedback narrows the scope to crash reports first; the ticket number checked against the remote; the guide PDF path is cut; lightly edited)
  "일단 다음과 같은 피드백이 왔으니 크래시 수집 위주로 구현해보자. 그리고 일단 넘버는 p8로 하고, 혹시 remote repo에 p8이 겹치는 건 아닌지만 확인해봐. 스케줄표 sheet는 고칠 거라 신경 안 써도 돼. 피드백: PostHog도 좋은 것 같은데 서버 관련 작업도 같이 생각해야 할 것 같아서 crash report부터 빠르게 ㄱㄱ …"
- [안진영, 11-24, Working rule] (the agent may post to Slack only in the channel named; the professor shares the workspace; lightly edited)
  "근데 slack에는 일단 공용 공간이 있고 내가 정해준 채널에만 쓸 수 있도록 해야 해. 교수님이 있는 공간도 있으니까 실수해서 다른 채널에 절대 무언가를 쓰면 안 돼."
- [윤유상, 11-25, Orchestration] (a side session started on a UI change the person had not reviewed is stopped)
  "UI 개선안은 너가 직접 proposal을 해서 나에게 검사를 맡고 진행해야지. 작업 세션 시작한 것은 중단해줘."
- [윤유상, 11-25, Prompt revision] (too many pictures in one page; and a test for every fault found, as a standing rule)
  "아티팩트를 보고 있는데 너무 사진도 많고 정보도 많네. 무엇을 봐야 하는거야? 그리고 알고 있겠지만, 에러가 발생한 부분에 대해서는 테스트 케이스를 만들도록 해줘. (글로벌하게)
  
  개인적인 생각으로는 시간카드의 최대 확장이 하단 카드의 중간 높이를 넘지 못하도록 설계하여 안겹치도록 하는 것이 좋을 것 같은데 그렇게 설계된건가?
  
  설계의 핵심적인 부분들만 정리해서 안들을 쉽게 비교할 수 있도록 정리해줘."
- [함재현, 11-25, Design] (the in-app Tour grilled with practice screens kept on the phone, so no one else sees the made-up 파티, and 샤샤 as the guide; [#551](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/551); cut here)
  "/grill-with-docs 온보딩 직후 진행하는 'add a simple in-app tutorial'(P09). 앱 사용법을 안내하는 것으로, 기존 GLOSSARY의 새내기 튜토리얼(캠퍼스 생활)과의 관계부터 정하자. 방식 후보: 코치마크, NPC 가이드, 가짜 계정 NPC와 파티 맺어보기."
  "q1. b가 큰 이유임. 직접적으로 과목에서 요구하는 시연 결과물로 필요한 건 아닌데, 과목 내에서 다른 조 유저 테스팅을 했을 때 우리 앱이 뭐하는 앱인지, 무슨 기능을 사용할 수 있는지 잘 모르는 경우가 많은 듯하여 안내용으로. … 난 c로 전용 화면들을 두는 걸 생각했는데... 왜냐면 npc나 튜토리얼만을 위한 파티 및 데이터를 넣어놓으면 일반 유저들도 보게 되잖아. …"
  "q26. 음 정정할게. 툴툴대는 건 아니고, 무심하지만 뭔가 챙겨주는 스타일 느낌으로... 비꼬는 건 당연히 안되고, 반말로 '이건 뭐뭐야. 이렇게 할 수 있어.' 이런 느낌? …"
- [함재현, 11-25, Design] (the spec PR made to stress the two design decisions; [#551](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/551))
  "일단 이 스펙이랑 티켓들 pr 올려줘. 영어로, 5.0/Main 타겟으로, .github 폴더의 템플릿 맞춰가지고. 그리고 특히나 '가짜 practice 화면을 둔다는 점'이나, '폰에만 저장되는 데이터'로 클라이언트에서 처리한다는 설계 구조 결정한 거 좀 강조해서 써줘. 샤샤 캐릭터 스크린샷도 pr에 첨부해주고. …"
- [함재현, 11-25, Design] (the UI and usability polish from 함재현's wireframe canvas, which does not match the app screen for screen, grilled before any code; [#560](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/560); the canvas link is hidden)
  "앱 ui 변경 작업을 해야함. A03 태스크고 ui 수정과 Usability 개선(ui 측면) 느낌으로 영어로 태스크명 정하면 될 듯. 정확히 어떤 걸 어떻게 고치겠다 이거는 내가 아티팩트 주면서 얘기를 하긴 할 건데, 아티팩트가 지금 앱 동작 화면과 완전히 align되는 건 아님. … 네가 에뮬레이터를 띄우든 뭐하든 해서 '지금 앱 화면' - '내 아티팩트의 내가 말한 변경사항을 적용했을 때에 예상되는 우리 앱 화면'을 아티팩트 참고해서 네가 생성할 수 있음? 어려운가?"
  "ㅇㅋ A04로 가자. 아티팩트 줄게 (artifact link) 이거 아티팩트고 첨부된 게 내가 이번에 수정한 것들이야. … 감안해서 읽고 조회해보고 그릴링 먼저 진행해볼까?"
- [함재현, 11-25, Verification] (only the "before" screens captured from the emulator; the "after" goes into each PR and is judged there; [#560](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/560))
  "… q4 1,2,4,5가 매우 중요하고 특히 5가 메인임. 물론 ai feature는 지금도 계속 작동 방식을 바꾸고 있고 아티팩트랑 다른 점도 많아서, 앞으로 구현될 화면 구성도 비슷한 방식으로 이루어질 수 있도록 다른 티켓에 인계는 잘 되어야 할 듯. Q5 a로 가자. 근데 구현 전에 에뮬로 전-후 비교해놓고 검토하기보단, 에뮬로 '전'만 일단 남겨놓은 다음에, … pr에 구현된 사진을 또 올리고 머지 전 수정할지 말지 고민해보는 쪽으로 가야 할 듯?"
- [함재현, 11-25, Working rule] (no local test runs, one heavy job and one emulator at a time across the ticket sessions)
  "/ask-matt ㅇㅋ 굿 01 티켓에 대해 프롬프트 짜줘. 01 브랜치 새로 따고, 유의사항 정리해서 적어봐. 그리고 무거운 작업은 한 번에 하나만. 서브 에이전트는 3개 이하. … 그리고 테스트는 돌리지 마. lint정도? 아주 짧고 간단한 것만 돌리고 나머지는 깃허브 ci에 맡기는 걸로. … 빌드하고 있을 땐 다른 티켓에서 알아서 리소스 쓰는 작업은 잠깐 멈추고, 에뮬은 반드시 한 번에 한 티켓만 돌릴 수 있도록. 세션을 각기 다른 곳에서 쓸거라.."
- [김태현, 11-25, Working rule] (standing rules for the P06 tickets: open the PR, watch review comments with auto-fix, never merge; P10) "맞아, 그대로 08 티켓 써주고, 완성되면 implement 까지 해서 PR열어줘. / 마찬가지로 리뷰 코멘트 남는건 감시하면서 auto fix 키고, 머지는 하지마. 애뮬레이터에서 확인하는 절차도 필요 없어. 나머진 이전까지 한 것과 동일하게 해, 이 규칙(/이후에 쓴 내용)은 기억해놔."
- [윤유상, 11-26, Prompt revision] (a checklist page of prompts and answer screens kept up to date)
  "혹시 따로 아니팩트를 만들어서 밥 관련 프롬프트 체크리스트와 응답 화면을 기록해줄 수 있나? 앞으로도 밥 관련 수정 요청하면 알아서 기록해뒀으면 해서. 프롬프트를 기록하는게 주 목적이고, 응답 화면 사진은 outdated 되어도 돼."
- [윤유상, 11-26, Orchestration] (several agents asked for their views before a decision)
  "음... 그렇구나? 기억이 안나긴 하네. 어떻게 할까? 좀 여러 에이전트의 생각을 듣고 싶어."
- [김태현, 11-26, Working rule] (a new rule: every PR body carries before and after images, uploaded through Claude in Chrome; P10) "응 전에 해왔던 대로 티켓 작업하고, 작성하면 구현세션에 넘겨서 구현하고 draft로 올리고 해당 버전으로 빌드해서 앱 실행해줘.

  그리고 규칙으로 추가하고 싶은거 하나는, PR 올릴때 앞으로는 본문에 before after 이미지를 같이 올리고 싶거든? 해당 작업으로 어떤게 어떻게 바뀌었는지, 깃허브 본문에 너가 직접 접근해서 이미지 올리려면 아마 chrome 확장프로그램 claude를 사용하면 가능할거라고 생각해. 가능하면 그거까지 하도록 해줘. 이미지가 굳이 필요없고 이미지로 설명할 수 없는 PR이면 이미지를 꼭 넣어야 하는건 아니야"
- [안진영, 11-26, P08] (answers to the telemetry grilling, one line per question; leaving one design point to 윤유상's spec review; lightly edited)
  "1. p8에 이어서. 2. 다로 하고, 너가 말한 예시만 반영해. 3. 이거에 관해서 유상이랑 얘기했었는데 유상이는 계속 async하게 수집하다가 특정 주기마다 push하고, 나중에 정확도 분석 따로 하고 이랬던 것 같은데 이게 (나)랑 비슷한 거 아닌가? 일단 근데 이건 스펙 올리고 유상이한테 리뷰를 받아보는 게 좋을 듯. 4. 나 8. ios도 있음 9. 베타는 아직 안 하고 있어서 신경 쓸 필요는 없는데, 그래도 그냥 ota로 하자"
- [안진영, 11-26, P08] (events collected on both app and server so lost requests show up; consent taken once at first launch with no off switch; lightly edited)
  "16. 근데 이게 api 응답률 같은 것도 수집해야 하니까 다 양방향에서 수집하는 게 낫지 않나? 예를 들어 폰에서 ai 채팅 기능을 썼는데 (앱 수집 기록) 서버에 안 닿았던가 서버가 response를 못 하면 서버에는 안 찍힐 거고 이를 바탕으로 응답률 같은 걸 확인할 수 있잖아. 대시보드에는 일단 메인으로 띄울 건 너가 표로 정리한 것처럼 해당 task를 close하는 놈 기준으로 적는 게 맞는데, 비교를 위해서라도 전부 양방향에서 수집해야 할 듯. 17. 이런 이슈에 일일이 대응할 수 없으니까 그냥 스위치 없애고 맨 처음에 앱 띄우면 동의받잖아? 거기서 동의받고 대신 유저가 못 끄게 하자."
- [안진영, 11-26, Orchestration] (code written locally while the spec waits for review, then branched and opened as PRs; lightly edited)
  "일단 유상이 리뷰 올 때까지 로컬에서 코드 작업해보자. 그리고 이상 없이 머지해주면 그냥 그대로 코드 구현해놓은 대로 브랜치 판 다음 바로 적용해서 pr 올리면 되고 수정사항 있으면 로컬에서 코드 수정해서 pr 올리면 될 듯"
- [윤유상, 11-27, Prompt revision] (one reported fault: survey every place of the same kind and fix them together)
  "내가 문제를 리포트하면 항상 저것뿐만 아니라 다른 곳도 문제 있는지 조사해서 한번에 수정할 수 있도록 해."
- [윤유상, 11-27, Working rule] (a capability is one shared feature for every answer kind, kept as a standing rule)
  "잘 되는 것 같아. 그런데 휴강 관련 등 같은 나는 기능들이 한 시나리오에만 한정되지 않고 글로벌하게 적용할 수 있는 공용 기능이었으면 좋겠어. 이전부터 좀 공용 콤포넌트를 안쓰고 식당에서만 가능하게 한다는 등 좋지 않은 디자인 패턴으로 구현하고 있던데, 이 부분 주의해줘. (메모리에 작성)"
- [윤유상, 11-27, Orchestration] (a proposal not yet decided had been passed to a side session)
  "그리고 아직 확정이 안났는데 세션에 전하면 어떡해"
- [윤유상, 11-27, Prompt revision] (proposals drawn to look like the real app screen)
  "그리고 UI 제안서를 작성할 때는 좀 더 진짜 우리 앱 화면 같이 해주면 안되나? 지금은 너무 대충 해둔 것 같아서."
- [함재현, 11-27, Catching an error] (agents asked to find what users of 파티 and 행사 cannot know, from one example; [#692](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/692))
  "또 작업 하나 시킬게. 지금 우리 앱 코드 상으로 사용자가 사용하기 어렵거나 알기 어려운 정보 체크해봐. 로직 상 말하는 거야. 발견된 예시 하나 들어줄게. 파티에서 장소를 '301동' 이런 식으로 id 있는 곳으로 잘 지정한 게 아니라 '지도에서 정한 위치' 뭐 이런 식으로 지도에서 애매하게 핀 위치시켜서 정하면, 사용자는 그 위치가 어딘지 알 수가 없거든? 그런 것처럼 사용자들이 알 수 없는 코너 케이스 상황들을 검토해봐. 에이전트 여러 개 돌려서 조사시켜도 좋음. 우선 가장 중요한 건 '파티', '행사' 관련된 로직들임."
- [함재현, 11-27, Design] (the findings sorted with 함재현 by cost and risk before any ticket; [#692](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/692); cut here) "음 일단 고쳐야 할 점이나 질문 사항 나랑 대화하면서 조율해보자. 당장 구현하란 게 아님. 고치는 게 어렵냐의 여부는 코드를 얼마나 써야 하는지, 다른 컴포넌트나 서버나 데이터가 꼬일 여지가 있는지, 그리고 구현 시간이나 테스트가 오래 걸리는지 등을 종합적으로 고려해서 판단해. …"
- [함재현, 11-27, Working rule] (screenshots uploaded through the browser extension, so they survive a closed PR) "아 그리고 각 세션 프롬프트에서 스크린샷이 필요하면 반드시 크롬 익스텐션으로 올려서 closed 되어도 안 깨지도록 올리라는 내용 추가해서 전문 다시 써줘"
- [윤유상, 11-28, Orchestration] (a scouting session that prepares the next area locally, without merging)
  "참고로 행사 / 파티 관련해서도 너가 미리 이렇게 개선되었으면 좋겠다는 부분들 혹은 UI들을 나보다 먼저 개척해 나가서 내가 굳이 지적하지 않더라도 이미 고쳐져있게끔 해도 좋을 것 같아. 너가 선발대 역할을 하여 미리 길을 닦아놓으면 좋겠다는 뜻이야. 다만 선발대 역할을 할 때는 행사  파티 관련해서는 PR을 머지하지는 말고 로컬로만 작업해둬. (…)"
- [윤유상, 11-28, Orchestration] (a building session paired with a strict reviewing agent, working on their own)
  "최대한 자율적으로 빡센 피드백을 해주는 에이전트와 같이 내가 밥, 공부 관련해서 해왔던 작업들을 자율적으로 진행해서 나에게 꽤나 완성도 높은 결과물을 보여줬으면 좋겠어. 어느 하위세션에서 진행중이지? 그리고 병렬로 작업이 많이 필요하면 세션 더 늘려도 돼."
- [윤유상, 11-28, Orchestration] (the model for side sessions, and briefs that carry pictures and artifacts)
  "그리고 앞으로 하위세션은 Opus 5.5 High로 작업하도록 하고, 너가 대신 아티팩트라던가 사진, 그림 등을 잘 전달해서 잘 지시하도록 해줘.
  
  친구 탭에서 한글로 치면 이미지처럼 제대로 검색이 안되는 문제가 있어. 검색 창 관련은 공용화 해서 이런 문제가 없도록 해줘."
- [함재현, 11-28, Design] (알림: a survey of every kind and where it leads, then one set of tickets: open the room, count the unread, group by day, swipe to delete; [#747](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/747))
  "'인 앱 알림'이 일단 종 누르면 뭐가 뜨긴 하는데, 들어가기 전에 종에 빨간 1 (새 알림 숫자)이 안 뜸. 이거 고쳐야됨 그리고 인 앱 알림으로 오는 모든 알림들 종류를 전수 조사하고, 그거 알림 누르면 어떤 화면으로 이동되는지 코드 상으로 정확히 파악해봐. 위에 고쳐야 한다는 거 지금 고치지 말고 한 번에 티켓 쓸거임"
  "일단 파티장 인도받음, 파티 신청 수락되었을 때, 멤버가 일정을 바꿈, 멤버가 도착함/늦음, 친구가 내 계획 초대를 수락함/거절함 이것들 파티 카드가 지도 위 파티 카드로 이동하는데, 그거 말고 내 파티방 (일정이랑 조원들, 활성화 있는 그 창)으로 이동할 수 있도록 바꿔야됨. 그리고 읽지 않은 알림 서버에 저장하게 해주고, 인 앱 종 모양에 안 읽은 거 숫자 띄워줘. … 각 알림 행을 오른쪽에서 왼쪽으로 스와이프하면 스와이프 되면서 오른쪽 빈 공간에 빨간색 배경에 흰 테두리의 쓰레기통 모양 나오게 해서 알림 지울 수 있게 하고 싶음. 이 내용 티켓으로 만들고 스펙도 필요하면 고쳐가지고 pr 올려볼까? p06의 태스크로"
- [함재현, 11-28, Design] (the AI in the bottom bar's middle and a 오늘 tab with the User's 관정 bookings, from a second canvas; [#793](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/793); cut here) "a04의 새 태스크로 넣고 싶은 변화 짚어줄게. (artifact link) 이 아티팩트를 들어가서 내용을 읽어봐. 주된 내용은 중간 버튼 모양 및 로직 (다른 탭에서는 지도로, 지도에서는 ai 관련 창 하단 검색창 및 진행중인 대화, 수락 여부 등등의 창을 올리고 내려주는 것) 바꾸는 거랑, 하단 바의 구성 순서 바꾸기, 4번째 버튼을 '오늘'로 두고 '오늘' 탭 정리된 정보 보여주게 만들기. … 추가로 ai가 관정 도서관 예약할 수 있잖아? 그거 예약 정보를 끌어와서 예약 정보 칸으로 구성 가능한가 코드상? …"
- [안진영, 11-28, P06] (the first minor-revision request: where the ticket belongs, checked against the schedule sheet and the PR numbering first; lightly edited)
  "이제부턴 본격적으로 minor revision 위주로 할 거야. 일단 가장 먼저 온 요구사항은 … 이렇게 요구사항 받았어. 일단 p를 뭐에서 파면 좋을까? 우리 스케줄표 참고하고 pr 올라온 넘버링도 확인하고 어디서 티켓 파서 고치면 좋을지 먼저 생각해보자"
- [안진영, 11-28, P06] (the follow-up goes under P06; first check the wireframe already shows the last three days of UI fixes; the wireframe link is hidden; lightly edited)
  "아 그럼 p6에 붙이자. 첫 수정사항인 새내기 튜토리얼에 대해 ui 개선(나머지 최신화된 ui 컴포넌트와 통일감 유지) 요청이 들어왔어. 몇몇 새내기 튜토리얼은 삭제하고. 이제 먼저 와이어프레임을 다듬고 나서 너한테 레퍼런스를 주려고 하는데 일단 지금 우리 5.0Main에 최근 3일 정도간 반영된 ui fixes들이 [link] 이 와이어프레임 메인화면에 반영되어 있는지 확인해봐"
- [윤유상, 11-29, Prompt revision] (every proposal as a drawn page, not as text)
  "항상 제안할 때는 아티팩트로 그림으로 보여줘. 글은 눈에 안들어오고 직관적이지 않아. (…)"
- [윤유상, 11-29, Orchestration] (a focus queue for what is being finished now, kept short)
  "최대한 빠르게 집중 큐가 쌓이지 않도록 잘 조율해줘. (…)"
- [함재현, 11-29, Working rule] (a PR waits for fyoon46's approval even when two have approved) "ㅇㅇ 두 명이 승인했어도 Fyoon46의 승인은 지켜봐"
- [김태현, 11-29, Design] (the `/to-spec` for A05 한마디, with the migration's limits and the alpha-test deadline; [#804](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/804)) "/to-spec A05 한마디(Holder Note)

  - "A05 한마디: 결정 정리"대로 쓰고, 새로 결정하지 말 것. 확인할 것 두 가지는 추천대로 확정.
  - 작업 위치: origin/5.0/Main을 fetch해서 새 worktree .claude/worktrees/a05-holder-note, 브랜치 5.0/A05-holder-note. 지금 checkout은 건드리지 말 것.
  - 스펙: .scratch/iteration-5/A05-holder-note/spec.md, 영어. 상태는 스킬 기본값 대신 needs-triage, 담당 TaeHyun79.
  - 시안: ③과 "파티원에게만 보여요"를 빼고 ⑦은 알림 줄만 남겨 캔버스를 고치고, 같은 이미지를 references/에 넣어 스펙에서 링크. ②가 확정안, ①은 비교용.
  - GLOSSARY.md에 Holder Note 항목 추가.
  - 테스트 이음새는 기존 두 곳만: main-server의 HTTP 통합 테스트, 앱의 파티 상세·알림 통합 테스트. 쓰기 전에 ADR 0007을 읽고, 로그 가림은 기존 로그 테스트에 추가.
  - migration 제한(배포 후 이전 Release로 못 되돌림, 서버 먼저 앱 나중)과 알파 11/30 전 Release 목표, 못 맞추면 12/4까지를 적을 것.
  - 파일마다 origin/5.0/Main 코드로 사실을 다시 확인할 것. 틀린 결정이 나오면 고치지 말고 나에게 물을 것.
  - 로컬 커밋까지만. push, PR, 티켓, 구현은 하지 말 것. 끝나면 스펙 요약과 이미지를 보여줄 것."
- [김태현, 11-29, Orchestration] (the `/to-tickets` for A05 and a docs-only draft PR, with a Korean note for the team chat; [#804](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/804)) "/to-tickets A05 스펙대로 01 서버 저장, 02 파티 상세 화면, 03 알림 세 장

  - 같은 worktree와 브랜치(5.0/A05-holder-note)에, 영어로. 상태는 needs-triage, 담당 TaeHyun79. 새로 결정하지 말 것.
  - 이어서 push하고 5.0/Main으로 문서만 담은 draft PR을 열 것. 담는 것은 스펙, 티켓 3장, GLOSSARY, 시안 이미지뿐이고 코드는 없어야 함.
  - PR 본문은 영어로 . 시안 이미지가 본문에서 바로 보이게 하고(chrome extension으로 claude를 사용하면 가능), 팀원이 판단할 것을 적을 것: 무엇을 왜 추가하는지, migration 1개와 그 제한(배포 후 이전 Release로 못 되돌림), 범위 밖, 구현은 동의 후 PR 하나로, 알파(11/30) 전 Release 목표.
  - 팀 채팅에 붙여 넣을 짧은 한국어 소개글(PR 링크, 의견을 구하는 질문, 오늘 아침까지 답 요청)을 나에게 줄 것. 직접 보내지는 말 것.
  - ready 전환, 리뷰 요청, merge, 구현은 하지 말 것."
- [안진영, 11-29, Working rule] (my own PRs approved with no requested change go into the merge queue; the review bot also covers others' PRs; lightly edited)
  "그리고 pr 리뷰에서 요구사항 없이 그냥 approve되면 너가 머지 큐에 넣어버려. 다른 사람들 리뷰봇도 켜두고"
- [안진영, 11-29, Working rule] (correction: never merge teammates' PRs)
  "아 다른사람들 pr은 절대 너가 머지시키지마. 오직 내 pr만 얘기한거야"
- [안진영, 11-29, Working rule] (narrowing it further: only a clean approval with nothing asked)
  "그것도 이상없고 따로 요구하는것도 없는 pr을 approve해줬을때만이야"
- [안진영, 11-29, Orchestration] (the review bot moved into a subagent to keep the main session clean; lightly edited)
  "리뷰봇은 그냥 서브에이전트 띄워서 해. 이 메인 세션 더럽히지 말고"
- [윤유상, 11-30, Orchestration] (the main session relays side sessions’ requests for phone pictures at once)
  "휴대폰 사진이 필요한 것이 있다면 바로바로 답변할 수 있도록 하위세션과 잘 이야기해줘."
- [윤유상, 11-30, Working rule] (parallel work is the default, without being asked each time)
  "작업은 최대한 병렬로 해서 최소한의 작업시간이 걸리도록 해줘. 내가 말을 해줘야 그때 병렬로 하지 말고. (…)"
- [윤유상, 11-30, Prompt revision] (proposals built on the real screens)
  "현재 새내기 가이드를 디자인 설계를 하고 마무리하고 싶어. 새내기 가이드의 위치는 어디에 두는 것이 가장 좋고, 새내기 가이드의 화면 구성은 어떻게 하는 것이 좋을까? 항상 실제화면에 기반한 아티팩트로 제안서를 작성해줘."
- [윤유상, 12-01, Prompt revision] (check in every answer whether a phone picture is needed)
  "앞으로 사진 요청은 매 답변마다 체크를 해야 할 듯. 너가 나에게 요청을 안해서 PR이 쌓이고, 나도 너가 어디까지 했는지를 파악하기 어려웠어"
- [윤유상, 12-01, Prompt revision] (much shorter answers)
  "답은 지금보다 훨씬 짧게 해줘. 대화하듯이"
- [윤유상, 12-01, Orchestration] (one side session per topic that the person can talk to directly, with the main session kept informed)
  "그리고 새내기 가이드 세션 하나, 지도 위의 점들 세션 하나, AI 채팅 관련 세션 하나, 잡 일 세션 하나 따로따로 지정해서 내가 직접 걔네들하고 이야기할 수 있게 해줄래? 너랑만 대화하니까 병목이 큰 것 같아. 다만 하위 세션에서 일어나는 일들을 너도 어느정도 알고 있어야해. 다만 메인으로 다루는 것은 현재 세션에서 계속하고."
- [윤유상, 12-02, Prompt revision] (every answer says what the person has to do now)
  "항상 답변에 내가 지금 뭐를 해야 하는지 알려줘."
- [윤유상, 12-02, Prompt revision] (the short-answer rule in memory had not been followed)
  "TL;DR로 짧게 말하라고 메모리에 안적혀있나? 2번은 조금 더 큼이라는게 코드가 더러워진다는 건가? 그냥 지금처럼 유지해도 돼."
- [안진영, 12-02, Orchestration] (side work goes to subagents; back to what the beta testing plan needs from telemetry; lightly edited)
  "그런 건 서브에이전트에서 하고 메인 세션 오염시키지 마. 다시 돌아와서 베타테스팅 플랜을 보고 더 구축해야 하는 텔레메트리 (예: 모르는 사람끼리도 파티로 얼만큼 만나는지, 친구들끼리만 파티를 만들지는 않는지 등등) 뭐 있는지 정리해봐"
- [안진영, 12-02, P08] (the new events go in as an update PR to the earlier telemetry spec, reviewed before any code; lightly edited)
  "이제 이거대로 저번 텔레메트리 task에다가 후속 pr을 update pr로 해서 올려볼래? 스펙 검사받고 구현하게"
- [윤유상, 12-03, Orchestration] (preparing a hand-over: prompts, artifacts, work in progress, the focus queue and the backlog)
  "(…) 계정 바꿔서 인수인계를 해야 할 것 같아. 프롬프트, 아티팩트, 진행중이던 것, 집중중이던 것, 백로그 등등 다 완벽히 인수인계 할 수 있도록 준비해봐"
- [윤유상, 12-03, Orchestration] (the next main session takes over from the hand-over file and reports the state)
  "SNU Now 메인 오케스트레이터를 이어받아. 먼저 (인계 파일의 경로)/HANDOVER-2026-12-03.md 를 끝까지 읽고, 같은 폴더의 stop-2026-12-03-*.md, design-decisions.md, backlog.md 를 읽어. 그다음 #991 머지 여부와 #990 상태, 폰 미리보기 상태를 직접 확인해서 현황 표 하나와 "지금 하실 일"로 답해. 문서의 "Hard limits"와 "PR rules"는 그대로 지켜."
- [윤유상, 12-03, Prompt revision] (options are chosen from drawings)
  "일단 그려줘. 모든 안들에 대한 선택은 그림을 보고 할거야. 앞으로도 계속."
- [윤유상, 12-03, Prompt revision] (critique your own drawing before showing it)
  "하단에 가로로 세개 버튼은 너무 못생겼잖아. 스스로 피드백을 하라고"
- [윤유상, 12-03, Orchestration] (a second track, the metrics, run beside the UI work)
  "병렬로 UI와 관련없는 작업을 진행해보자. 강의자료 폴더 위치와 우리의 깃헙 위키 문서 알고 있지? 우리는 메트릭도 신경을 써야해서 이 부분을 병렬로 진행하려고 해. 메트릭을 보강하고 싶어. 우리의 메트릭은 주로 AI 채팅이긴 할텐데 이거는 추후 구현하면서 그때 진행할거야. AI 채팅 제외 우리가 현재 제시중인 메트릭이 무엇이고, 무엇이 빠졌는지, 무엇을 더 보강하면 되는지 알려줘. 메트릭 관련에 대한 정석적인 것은 강의자료를 토대로 하면 돼."
- [윤유상, 12-03, Prompt revision] (a design growing too complex is cut back)
  "점점 너무 복잡해지는 것 같은데? simple is the best인 것을 잊지 마."
- [윤유상, 12-03, Orchestration] (the lectures’ rules for evaluating AI features applied to every AI metric)
  "아 참고로 AI가 개입되는 메트릭의 경우 강의자료에서 어떻게 하라고 또 제시가 되어 있을거야. 이것을 기반으로 기존에 진행하던 것도 더 정교한 메트릭이 될 수 있도록 지시해줘. 예를 들면 pass^k, pass@k 이런것이 있을 수 있고, 뭔가 AI 관련해서 되게 다양한 것이 소개된 것으로 기억해. (…)"
- [안진영, 12-03, Eval dataset] (a full grid of timetable seeds is too many; friends' timetables cannot be mixed by seed; lightly edited)
  "그걸 표로 정리해줘. 지금 준 세 가지 시드 모든 case로 다 하면 내 10개 시간표에 대해서 80개를 돌려야 되는데 이건 좀 말이 안 되고 그리고 친구들한테 받은 임의의 10장 정도도 추가할 건데 이건 시드별 섞이 안 되니까"
- [안진영, 12-03, Eval dataset] (random timetables redrawn: sorted by app, by department rather than college, using this year's department list; lightly edited)
  "난수만 다시 뽑아볼까? 그리고 정렬은 에브리타임인지 snutt인지 둘 다인지 여부로 해줘. 표로 정리해줘. 난수는 내림차순, 단과대 단위가 아니라 학과 단위로 해줘. 현재 2026 서울대 학과는 너가 직접 찾아보고 반영해"

## Implementation and design

- [윤유상, 11-21, Design] (meal answers shown on the map at once)
  "밥과 관련된 것은 바로 지도 위로 보여줬으면 해. 그리고 한식, 일식, 중식을 묻는 것이 지금 프로그래밍 되어 있는 것으로 아는데, 이 중간 과정도 되게 답답한 것 같기는 해. 일단 지도 위에 띄우고 한식, 일식, 중식 중에 뭐를 묻는지 하단의 텍스트로 따로 띄우는 것이 좋지 않겠어? 한번 아티팩트를 디자인해볼래?
  
  그리고 현재 새 채팅 띄우기 UI가 여전히 불편하고 채팅에서 벗어나서 메인 UI로 가는 것이 잘 작동 안하는 것 같아."
- [윤유상, 11-22, Design] (the AI’s single opinion questioned; several candidates asked for)
  "현재 결정해야 하는 것이 UI 개선안인가? 좀 여러 후보를 보여주면 안돼? 결국 너의 의견은 모든 것을 지도 뒤에 표시 하지 않고, 하단의 텍스트를 써야 한다는건가? 그러면 지도 기반의 에이전트라는 우리 앱의 정체성을 가장 잘 보여줄 수 있는 것, 즉 지도를 가장 잘 사용하는 UI 혹은 기능은 뭐야?"
- [김태현, 11-25, Design] (ticket 09: the lines under the last row of 내 정보's cards, checked on the connected phone; P10) "지금 폰 연결되어 있거든? 아홉번째 작업 하려고 해, 지금 화면 보면,
  관심사 아래 line, 탭 안내 다시 보기 밑에 line, 관정도서관 로그인 밑에 line 있잖아. 이거 해당 블록이 거기서 끝나는데 그 line들이 있을 이유가 없거든? 무슨 말인지 알겠어? 이거 삭제하려고 해, 화면 확인하고 삭제한 화면 그려서 나한테 보내줘봐, 그렇게 하면 되는지 체크해줄게"
- [윤유상, 11-26, Design] (the model’s answer is not silently changed)
  "다른 식당을 골랐을 경우에는 그대로 두고 싶어. 모델이 답변한 것을 의도적으로 바꾸는건 이상한 것 같아.
  
  목록에서 누르면 자세히 보기를 둔다면 어떤 그림일지 보여줄래?
  
  지도 표시 정보와 관련해서는 셔틀이라는 말을 빼는 것은 추천하지만, 다른 번호의 시간을 빼는 것은 다른 것의 시간을 바로 알 수 없는 단점이 있어 유지시키고 싶어. 즉, A안에서 셔틀 단어만 뺀게 되는거지. 출발 꼬리표와 하차 꼬리표는 통일을 했으면 하는데 무엇이 좋을까?"
- [함재현, 11-26, Design] (Liquid Glass blur on iOS and a denser panel on Android, tuned by eye on both; [#571](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/571))
  "어 그렇게 가자.. 안드로이드는 조금 진하게 가고, ios는 블러 처리해..."
  "js만 받으면 되면 로컬에서 머지해보고 빌드하면 안 느린 거 아님? 일단 ios 그렇게 구현해봐 근데 리퀴드 글래스 api 이거 그냥 자체는 ㅈㄴ투명하지 않나? 불투명도 조절해서 내가 아티팩트에 올려준 정도의 탁함을 구사할 수 있는 건가?"
  "ios 0, 안드 80 (추가 확인 필요 없음)으로 가자"
- [함재현, 11-26, Catching an error] (two findings from UAT cycle 1 that had never been fixed; [#586](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/586); the feedback is pasted and cut here) "빠르게 하나 티켓 만들고 구현해볼까? ui관련은 아닌데 usability 관련된 로직임. [가득 찬 파티 목록에서 지우기]-UAT1 피드백인데 고친적 없다해서 적음 … << 이거 수정사항 지금 반영되었는지 확인해보고 [신청한 파티에 참여 신청 버튼이 있음] 파티를 이미 신청했는데 해당 파티의 참여 신청 버튼이 아직 활성화 되어있음 (모집 중인 파티 탭에서) 이거 신청 취소 버튼으로 만들고 버튼 디자인은 '초대' - '신청 취소' 버튼과 동일하게. 크기는 지금과 같게 만들어야 할 듯함. (사진 1, 2 참고)"
- [김태현, 11-26, Design] (the 파티 찾기 redesign, item by item: filters like 행사's, fixed while scrolling; P10) "너가 써준 개선안들을 내가 하나씩 보면서 수정 방향을 얘기해주면, 너가 거기에 맞춰서 이미지들을 그리면서 제안해줘. 먼저 1. 파티 &gt; 찾기부터 보자.

  * 개선안의 전체/식사/진로/취미/공연 이거 필터링하는 버튼 있잖아, 이거 지금 폰에서 행사탭 들어가보면 전체/오늘/이번주/파티모집중 이거 필터링하는거랑 UI가 다르거든? 행사쪽이랑 맞춰줘.그리고 카드 상단쪽에 '모집 중인 파티' 이거 글씨 부분 삭제해줘. 그리고 행사 탭도 아래로 스크롤했을때 전체/오늘 .. 이거는 스크롤에 같이 딸려 올라가지 않고 위치가 고정이거든? 파티의 버튼도 이런식으로 구성이 되어야 해.
  * 1/1명, 1/2명 이거 옆에 아이콘 있잖아, 이 아이콘은 필요없어, 기존처럼 글씨만 남겨줘."
- [김태현, 11-26, Design] (찾기 without 관심 없음 and 참여 신청 on the cards, the 모집글 sliding up as a sheet; P10) "B안으로 하자.
  그냥 찾기 탭에서 관심 없음 버튼과, 참여신청 버튼을 없애버리는건 어떻게 생각해? 그리고 그 파티를 눌렀을때 파티모집글로 넘어가잖아? 이게 지금 새로운 탭 자체로 넘어가는데, 지금 폰 화면 띄워놓은거 행사눌렀을때 밑에서 위로 올라온 본문이거든? 이렇게 모집글이 올라오게 두고 싶어, 그리고 관심없음/참여신청 버튼도 여기다가 만들고. 위에 결정한것들이랑 지금 말한거 고려해서 다시 그려서 덮어쓰고 설명해줘봐"
- [윤유상, 11-27, Design] (the AI’s merged card design rejected)
  "나는 시간 카드에 합쳐서 하는 것은 반대야. 너무 UI가 빽빽해 보이고 별로야. 지금처럼 구분되는 것이 더 좋아 보여. 다만 구분되는 경우에 시간 카드를 위로 올릴 경우 UI가 이상해지기는 할거야. 유튜브처럼 차라리 위로 올리는게 아니라 옆도 고려해볼만한 것 같고(근데 위가 더 자연스럽긴 해), 아니면 위로 올렸을 때 저렇게 화살표처럼 되도록 해도 될 것 같고. 아무튼 조금 더 신경써서 UI 디자인을 해봐"
- [윤유상, 11-27, Refactoring] (a read-only survey of what to refactor, before the next feature area)
  "만약에 장기적으로 더 빠른 개발을 위해서 리팩토링이 필요한 부분이 있다 싶으면 진행하는게 어떨까 싶어서. 읽기 전용 구조 점검을 진행해줘. 공부와 여러 요청까지 마무리되면 행사 파티 관련 작업을 진행할건데, 많은 부분이 공용화 되어서 시간이 많이 안걸리더라도 쉽게 개선되었으면 하는 바람이 있어. 예를 들면 여러 요청에서 행사 파티 관련도 처리하는 등. 내 말이 무슨 말인지 알겠지?"
- [윤유상, 11-27, Refactoring] (refactoring items kept in mind and done together with a related request)
  "그러면 리팩토링 대상들에 대해 너가 인지를 하고 있고, 내가 작업 요청을 할 때, 너가 판단하기에 리팩토링과 함께 하면 좋을 것 같으면 그렇게 하겠다는거야?"
- [함재현, 11-27, Orchestration] (fourteen tickets split into sessions that do not touch the same files, stacked where one waits on another; [#699](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/699)–[#721](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/721)) "음 일단 그러면 '충돌이 없는 것' 묶어가지고 몇 개 세션에서 각각 몇 개의 티켓씩 구현할 것인지 계획 적고 디펜던시가 있는 티켓은 머지가 바로 되지 않을 걸 염두에 둬서 그 브랜치 위에서 따서 구현하는 그런 식으로 계획 세워봐"
- [함재현, 11-27, Orchestration] (one prompt per session: open a ticket's PR, then build the next while it waits for review) "티켓 Status 전부 ready-for-agent로 바꿔줘 그리고 이거 세션에서 4개 티켓 한다 하면 꼭 저렇게 4번 나눠서 쳐야됨? 그냥 한 프롬프트로 20 올리고, 기다리기 시작하면 브랜치 새로 파서 다음 티켓 그때 구현하고, 뭐 기다릴 필요 없으면 브랜치 새로 파서 또 변경점 구현하고 pr 올리고 이런 ㄴ식으로 하면 안 되나"
- [김태현, 11-27, Refactoring] (관련 행사 고르기 as one list, and removing the code that guessed 진로 / 이벤트 / 축제; P10) "탭 없애버리고 하나의 목록으로 그냥 두자. 혹시 지금 임시방편으로 둔 진로/이벤트/축제로 나누는 규칙이 있다고 했잖아, 이 코드 자체도 없애버리는거에 대해서는 어떻게 생각해? 다른 앱의 동작에 영향을 안주지 않아? 쓸모도 없어보이고, 파티는 어차피 사용자가 게시판을 정하고, 태그 달리는게 정확하지도 않은데 심지어 쓰는 곳도 거의 없잖아"
- [김태현, 11-27, Design] (내 파티's cards: a 비공개 tag in the board's place, and other ways to mark a 파티 the User leads; P10) "* 공개 범위와 게시판을 한 태그에 같이 쓰는거, 이거 그냥 공개 범위는 공개인 경우 게시판이 필수니 게시판 태그를 두면 되고, 비공개인 경우 게시판이 없을테니 대신 '비공개' 라는 태그를 같은 형식으로 두는 걸로 가자
  * 내가 방장인 파티는 식별되도록 하는데, UI가 마음에 안들어, 태그를 두는 식으로 한다면 왕관 아이콘만 두고 싶고, 사실 그거 말고 다른 방법이 없을까 싶네? 다른 시안을 몇개 더 만들어줘.
  * 장소 줄 오른쪽 지도 버튼도, 아이디어는 좋거든? 누르면 지도에서 보여주는, 근데 이것도 왕관이랑 마찬가지로 다른 식으로 둘 수 없나? 시안 몇개 고민해봐. 어떻게 보여줄지는 아직이야, 일단 보여주는 경로만 정해보자
  * 오늘, 내일, 활성화 중, ... 이런 묶음과 묶음 사이 간격(시안에서는 테스트파티 아래쪽거랑 '내일' 글씨 사이의 간격이 조금 멀어보이는데, 이거 조금만 줄여줘"
- [김태현, 11-27, Design] (파티 만들기 with its settings edited in place rather than in sheets; P10) "8 파티 만들기 추가 의견 알려줄게

  * 언제, 어디서, 관련 행사 이 문구들은 삭제해줘.
  * 모집자 정보 오른쪽에 '방금' 이 문구는 뭐지? 필요 없어보이는데 삭제하고 싶어
  * 밑에 파티 설정: 인원/공개 범위/태그 정도는 팝업이 올라오는거까진 아니어도 in space로 처리할 수 있는 UI를 넣었으면 좋겠네, 친구 초대는 팝업이 올라와도 괜찮을 것 같은데. in place로 UI 넣는 시안 가져와줘, 근데 기존처럼 하지말고. 내가 말해준 느낌은 지켜야돼."
- [김태현, 11-27, Design] (every sheet slides down on close: a tap on the handle or above, or a swipe from the top of its scroll; P10) "그리고 하나 더 하자,

  * 지금까지 만들어둔 시스템 곳곳에, 팝업창이 뜨는게 있지? 파티 찾기에서 파티 카드를 누른다거나, 행사 팝업을 띄워줄때라든가, 뭐 만들기창에서도 팝업이 뜨는 경우가 몇가지 있는데, 지금 이 팝업창들이 올라올때 부드럽게 올라오고(이건 아마 지금 적용이 되어있는듯), 내려갈때 부드럽게 내려가게 하려고 하거든?(지금은 툭 없어짐)

  내려갈때 동작은, 일단 당연히 부드럽게 내려가야해 없어지는게 아니라. 팝업창 올라온거 제일 위에 가로로 생긴 바를 터치하면 내려가도록 + 그 위 빈공간을 터치해도 내려가도록 + (*)그냥 팝업창 뜬 곳의 어디든지부터 시작해서 아래로 스와이프하면 내려가도록. 대신 (*) 이거는 팝업창에 스크롤하는 부분이 있어서 해당 스크롤이 최상단이 아니면 내려가면 안돼, 또 최상단이 아닐때 스와이프를 시작해서 최상단에 도달했더라도, 시작한 지점이 최상단이 아니라면 내려가면 안돼.


  아마 비슷한 동작을 해주는게 AI assistant에 질문하고 답변 팝업이 올라왔을때 쪽 코드에 비슷한 부분이 있을거거든? 이걸 참고해봐. 이건 따로 이미지 만들지 않고 그냥 시작할거거든? 제대로 이해했는지 브리핑해봐"
- [윤유상, 11-28, Design] (an option that breaks the shared list rejected)
  "A는 이상한데. 결국에는 우리가 원하던 공용 모듈화를 또 깨는거잖아. 나는 공용 목록을 그대로 쓰고 싶어. 그렇다면 단계 번호를 바꾸던가 좀 다른 안들이 필요해보이네. 예를 들어 선택하지 않은 것은 식당 아이콘, 책 아이콘을 쓴다던지. 물론 순서를 나타낼 수 있다면 좋긴 하겠지만"
- [윤유상, 11-28, Refactoring] (one shared drag handle and scroll behaviour for every card)
  "행사 탭에서 행사를 눌렀을 때인데, 우리가 AI 채팅에서 사용하던 바 밑에 가로줄을 두어서 끌어당길 수 있는 구역 표시가 안되어 있고, 스크롤로 카드가 안내려져. 이 부분은 공용 리팩토링해서 글로벌하게 적용될 수 있도록 해줘. (…)"
- [함재현, 11-28, Design] (the Quest list on glass like the friend panel, tried on Android first; [#759](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/759)) "a04-06인가 그 친구 사이드바 투명도 적용한 거 동일하게 퀘스트 탭 (메인에서 퀘스트 전체 보기 눌렀을 때 나오는 창)도 투명도 동일하게 적용하고 싶음" → "지도 위 전체 화면 유리로 해보고 에뮬 띄워서 안드로이드가 안 된다 하면 그때 다시 물어봐" → "85% 정도로 하고 아이폰은 어차피 리퀴드 글래스 api 그거 되니까 냅두면 되나?"
- [함재현, 11-28, Design] (a Quest with no time set listed last under 시간 미정, on the map's list too; [#764](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/764))
  "'시간 미정'인 파티/행사 … 가 지도 위에는 지금 뜨긴 하지? 근데 메인 화면의 '퀘스트'에는 안 뜨잖아. 아마 '시간이 없는 것은 퀘스트가 아니다'라고 해서 안 뜨는 걸로 기억하는데, 이거 퀘스트 창 맨 하단에 '시간 미정'으로 해서 퀘스트로 뜰 수 있게 만들고 싶음. 뭐뭐 고쳐야하는지 요약해봐"
  "지도 목록에도 넣고, 시간 미정끼리는 만든 순으로 해줘 …" → "A로 ㄱㄱ 그리고 티켓 기존과 같은 양식으로 작성하고, 작업 공통 규칙이랑 그런 거 지키면서 구현하고 pr 올려"
- [함재현, 11-28, Design] (the collection's AI switches and the 비교과 collector switched on the admin site; [#786](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/786))
  "어드민에서 켜고 끌 수 있게 만들어줘"
  "p06 아래로 넣고 비교과 수집 스위치도 같이 구현해서 티켓 다른 티켓과 동일한 형식으로 해가지고 완료한 후 pr 올려."
- [함재현, 11-28, Orchestration] (six tickets in one session, ticket after ticket, under the rules the other sessions shared; [#798](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/798)–[#812](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/812)) "/ask-matt 구현할 때 반영하자. 이제 저 모든 티켓 한 세션에서 구현하게 프롬프트 짜줘. 하나 구현시키고 pr 올리고 브랜치 옮기고 구현하고 pr 올리고 이런 식. 유의사항 잘 써주고 특히 a04, p06 관련된 공통 규칙 rules 이거 다른 세션에서 사용했었는데 그거 확인해서 이 다른 세션도 공통 규칙 따르도록 해봐. 매트포콕 스킬로 {slash}implement {파일 경로}로 시작하는 프롬프트 짜줘"
- [김태현, 11-28, Design] (the place sheet of 파티 만들기: the keyboard bug, and three equal ways to pick a place with one add button; P10) "또 예를 들어 35 이런식으로 누르고 목록에서 35동을 골랐을때 팝업이 닫히고 건물 입력이 들어가는데 키보드가 닫히지 않는 버그가 있어, 키보드 내려가야돼. 그리고 지금 동작이 목록에서 누르면 바로 들어가잖아. 이것도 사용하는 입장에서 헷갈리거든? 어떤걸 선택했는지(건물, 지도에서 골라서 지도에서 고른 위치, 아니면 이름으로만 쓰기)는 팝업창에서 확인을 하고, 거기서 뭐 장소 추가라던가 확인 버튼을 눌러야 이제 본 화면으로 돌아가면서 추가되는 식으로 가게 바꿔줘. 지도에서 고르는 것도 (건물, 지도에서 골라서 지도에서 고른 위치, 아니면 이름으로만 쓰기) 이 세가지와 동일 선상에 있는건데 지금 뭔가 메인 버튼처럼 나와있네? 저 선택지가 세가지(맞지?) 라는 부분이 UI로 인식되게 개선안 다시 가져와줘. + 추가하는 최종 버튼도 따로 두고"
- [안진영, 11-28, Design] (study the newest 파티, 행사 and AI chat screens, then redraw every 새내기 튜토리얼 screen in that pattern at the bottom of the wireframe; lightly edited)
  "그럼 일단 remote에서 최신 파티, 행사, ai 채팅 시 나오는 ui를 확인해보고 비슷한 패턴이 뭔지 이해하고, 그 다음에 우리 와이어프레임에 11-28 붙여서 맨 아래쪽에 화면으로 띄워서 시각화해주면 될 것 같아. 일단 새내기 튜토리얼에 나올 수 있는 화면들 전부 지금 ui 디자인 패턴에 맞춰서 리팩토링해줘"
- [안진영, 11-28, Design] (the redraw lost the key point: the guide floats over the map; only colour and separation follow the new style; lightly edited)
  "수정해야 해. 일단 이전처럼 **지도 위에 뜬다**는 게 중요함. 주요 내용들은 전부 지도 위에서 뜨고, 다만 색감(지금은 좀 비비드함, 원래 우리 톤(행사탭 톤)으로 가야 됨), 구분감 등만 지금 디자인 통일감에 맞춰서 다시 디자인해봐"
- [안진영, 11-28, Design] (map markers hard to see: three options that keep the design consistent, shown as pictures in the session without an emulator build; lightly edited)
  "이것도 좀 더 구분감 있게 바꿔야 할 듯? 지도에서 집중해서 보지 않으면 행사나 파티가 잘 안 보임. 어떻게 해야 잘 보일까? 디자인 통일성을 해치지 않으면서 가독성을 높이는 옵션 3가지를 가져와. 그중에서 고를게. 이 세션에 메인페이지 스크린샷(에뮬레이터 빌드하지 말고)으로 사진으로 가져와"
- [안진영, 11-28, Catching an error] (the agent changed the wrong thing: only the dots on the map were meant; lightly edited)
  "오해한 것 같은데 가운데 있는 지도에 표시된 저 점을 말한 거야. 다른 디자인 컴포넌트는 바꾸지 마."
- [안진영, 11-28, Design] (section separation as soft as the 파티 만들기 form, not heavier; new options; lightly edited)
  "저 b같이 섹션 구분감 있으면 좋을 것 같은데 지금은 구분감이 과해. 혹시 우리 파티 만들기 탭에서 제목과 본문, 공개/비공개 등을 나누는 구분감 정도로 좀 자연스럽게, 그러나 가독성 좋고 포맷팅 잘되게 다시 option들을 만들어줘"
- [안진영, 11-28, Design] (a copy icon beside the code instead of a button, one line removed, option B rendered; lightly edited)
  "복사는 저 버튼을 두지 말고 일반적으로 쓰는 복사 이모지(겹쳐진 직사각형 두 개)를 저 코드 옆에 배치하도록 하고, '친구 id를 ~~' 이 문구 삭제하고 B안으로 가자. 이 조건대로 렌더링해줘"
- [윤유상, 11-29, Refactoring] (a text field fault fixed in the shared part so it holds everywhere)
  "text 칸에서 커서를 대면 텍스트 압쪽 마진이 사라져버리는데, 이 부분 수정해줘. text input은 공용화 리팩토링과 함께 진행하여 다른 곳에도 이런 것이 없도록 해줘."
- [윤유상, 11-29, Design] (no extra exception rules)
  "너무 예외처리를 두려고 하지마. 한 줄을 넘으면 "함재현 외 3명과 함께" 이 부분은 좋긴 한데, 남은 사람 목록을 볼 수 있는 방법이 있나? 그리고 5번은 굳이 싶기는 하네. 아티팩트로 최종 덥뎃해줘."
- [함재현, 11-29, Design] (the lowered AI slides away with the bar, and the map's credit line follows it down; [#807](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/807), [#812](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/812))
  "안드로이드는 확인 안되는데 아이폰의 경우 중앙 지도 버튼 누르면 하단바가 없어졌다 생겼다 하는데 이거 아래로 스르륵 위로 스스륵 하면서 미끄러지듯이 사라지고 올라오는 거 안됨?"
  "아 이거 미끄러지면서 내려가는 건 좋은데, 하단 검색 창이랑 '이어서', '내일 저녁 수락 0/1' 등등 같이 올라오면 openstreetmap 국토 지리 정보원, kakao 이 글자 줄이 올라간 채로 있거든? 이거 중앙 버튼 눌러서 하단으로 창들 내려갈 때 저 Openstreet 및 문구들 하단바 바로 위까지 같이 내려오도록 만들어줘"
- [김태현, 11-29, Orchestration] (the `/implement` for A05 tickets 01 to 04 in one draft PR, with subagents, TDD and a phone build to check; [#819](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/819)) "/implement A05 한마디(Holder Note): 티켓 01–04를 draft PR 하나로

  시작 전
  - origin/5.0/Main을 fetch해서 새 worktree .claude/worktrees/a05-implementation, 브랜치 5.0/A05-01-04-holder-note에서 작업. 메인 checkout과 다른 worktree는 건드리지 말 것.

  구현
  티켓들을 기본적으로 서브에이전트들을 각각 두고 구현하게 하고, blocked가 없으면 티켓들은 서브에이전트 병렬로 돌려도 돼. 테스트는 전체 jest가 아니라 구현 내용에 관련되고 영향이 있는 부분만 돌리도록 하고, 일단 draft로 올리고 PR 본문에 claude chrome 확장 사용해서 사진 넣어야돼. 구현 완료되면 폰에 해당 구현 브랜치로 OTA 끄고 실제 prod에 붙는 버전 빌드하고 설치해서 내가 폰으로 확인할 수 있게 해줘. 내가 폰으로 확인하고 ok 라고 하면 draft open 하고 리뷰 받으면 돼.
  - 순서 01 → 02 → 03 → 04, 티켓마다 커밋 하나. 리뷰 수정은 뒤에 새 커밋으로. rebase, amend, force push 금지.
  - /tdd로, 스펙에 정한 기존 이음새에서만. 새 이음새, 새 의존성, 범위 밖 기능, 주변 리팩터링 금지. 목표는 단순한 구현.
  - 네이티브 fingerprint에 드는 파일(mobile/app.json, app.config.ts 설정, google-services.json, plugins, mobile/.gitignore, 네이티브 의존성)은 손대지 말 것."
- [안진영, 11-29, P08] (consent joined to the first-launch privacy screen, with plain wording, drawn before building; lightly edited)
  "'보낼게요' '안 보낼래요' 대신 '사용기록을 앱 개선에 이용해요' [확인] [X] 이렇게 하자. 한번 이 페이지랑 팝업만 와이어프레임 이 세션에 띄워볼래?"
- [안진영, 11-29, P08] (no popup for existing Users; the confirm button on the right; a follow-up PR; lightly edited)
  "그래 그렇게 하고, 기존 사용자에게 뜨는 팝업은 필요 없음. 다만 확인 x 이 버튼은 확인이 오른쪽에 가도록만 배치해. 디자인 마음에 드니까 적용해서 후속 pr 올려"
- [안진영, 11-29, Design] (before restyling a faint marker, list every case that uses that tone; lightly edited)
  "다 그냥 잘 보이게 바꿔야 할 것 같은데, 다만 저 톤으로 보여질 경우가 뭐가 있는지 일단 전부 정리해봐"
- [안진영, 11-29, Catching an error] (asking whether marker transparency was ever part of the plan, since only friend markers show it; lightly edited)
  "아니 근데 마커 투명도도 원래 하기로 했던 거임? 정작 앱 쓸 때 친구 마커 말곤 투명도 적용된 걸 본 적이 없어서"
- [안진영, 11-29, P06] (four changes to the 새내기 튜토리얼; the last one shown as a screenshot for approval first; lightly edited)
  "새내기 튜토리얼 수정사항 반영해. 1. 마커 위에 이모지 빼기 2. 튜토리얼 현황 상단으로 올리기(튜토리얼 뭐할지 고르는 탭) 3. 무언가 완료 누르면 그 다음 튜토리얼로 넘어가지 말고 튜토리얼 탭 닫고 지도 다시 보이게 하기. 4. 튜토리얼 끝나도 그냥 진행도 같은 거 띄우지 말고 다만 마이페이지에서 새내기 튜토리얼 보기 탭으로 다시 정보는 확인할 수 있도록 해줘. 이건 스크린샷으로 먼저 허락받고 시작해"
- [안진영, 11-29, Design] (a scope cut: no completion at all; the tutorial becomes information only; lightly edited)
  "아니 그냥 아예 완료 여부를 빼자. 그냥 정보 제공 정도 선으로만 하면 될 것 같아 새내기 튜토리얼은. 새로운 와이어프레임 줘봐 새내기 튜토리얼 관련 전부"
- [안진영, 11-29, Design] (renamed from 튜토리얼 to 새내기 가이드; lightly edited)
  "새내기 가이드로 바꾸자. 튜토리얼 빼고"
- [윤유상, 11-30, Design] (reuse the part already built instead of a new interface)
  "엥 왜 새로운 인터페이스를 짜? 같이 버튼에서 우리가 이미 만들어놓은거 쓰면 되잖아. 하단 채팅에는 간단하게 텍스트만 두어도 돼."
- [윤유상, 11-30, Refactoring] (one shared map mark: sizes, tails, emphasis and clustering)
  "(…) 다음으로 진행하고 싶은 것은 지도 위의 표시되는 것들에 대한 공용화야. 현재 너무 크기도 제각각이고, 모양(꼬리 유무)도 제각각이야. 강조 효과도 제각각이야. 클러스터링도 제각각일 것 같아.
  
  이를 공용화할 수 있도록 디자인을 해줘."
- [윤유상, 12-01, Design] (an exception rule proposed by the AI rejected)
  "인사뿐인 대화는 당연히 남겨야지. 불필요한 예외 규칙을 두고 싶지 않아. 원하는 것은 간단하고 직관적이고 일관적인 규칙이야. 제안서를 다시 작성해줘. 마지막 질문을 제목으로 하는 것은 찬성이야. 이전 질문이라는 텍스트도 존재하네? 이거는 왜 있는거지? 다시 아티팩트를 정리해줘. (…)"
- [윤유상, 12-02, Design] (a direction approved only when its screen is drawn well)
  "그러면 받은 요청은 항상 전체 탭이든 위치 꺼짐을 누르든 상단에 있는거야? 그리고 UI는 제대로 좀 제시해줘. 방향성은 맞는데 UI가 별로이면 내가 승인을 못해"
- [윤유상, 12-02, Design] (the wording chosen by the person)
  "나는 파티 모집하기가 더 마음에 드는데? 만드는건 퀘스트이고 파티는 같이 할 사람 '모집'이지 만드는게 아니잖아."
- [윤유상, 12-03, Refactoring] (making and editing a Quest become one form)
  "퀘스트 만들기와 퀘스트 수정은 완전히 동일해도 되지 않아? 어디는 연필이 있고 어디는 연필이 없고. 그럴 필요 없잖아. 일정도 마찬가지로 옆에 날짜 빼야 하고. 두 화면은 공용화 해도 되지 않아? (…)"
- [윤유상, 12-03, Design] (a metric the AI had dropped is put back)
  "셔틀과 길찾기는 나름 중요한 축이라서 필요한데?"
- [안진영, 12-04, Catching an error] (most timetable misses are classrooms: on Everytime the room text is left-aligned and cut off, yet should still be read; how does the AI read it now; lightly edited)
  "이건 왜 틀린 거지? 그리고 띄어쓰기 이 정도는 괜찮긴 한데. 그거 빼면 거의 대부분 강의실을 못 찾는 케이스인데, snutt랑 다르게 에브리타임은 왼쪽 정렬로 강의실이 나와 있고 끝부분이 잘릴 때가 있는데 그래도 (무선랜제공) 이게 잘리고 텍스트가 보이면 잘 읽어와야 하는데. 지금 ai가 강의실을 읽는 방법이 어떻게 되지"
- [안진영, 12-04, [#1007](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1007)] (the room fix goes to a PR for the reading's owner to review; lightly edited)
  "이거 고쳐서 PR 내고 윤유상 리뷰받자 그럼"
- [안진영, 12-04, [#1007](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1007)] (the PR must say why the change is needed; lightly edited)
  "왜 이걸 해야 하는지를 PR에 명시해"

## Testing and verification

- [윤유상, 11-21, Verification] (a persona-based usage test of the whole app, as in the lecture)
  "(…) 너가 전반적으로 앱을 사용해보면서 잘 평가를 해볼래? 강의자료에 persona 기반 ai usage test처럼 한번 해봐봐. (…)"
- [윤유상, 11-21, Catching an error] (the AI’s wireframe contradicted a decision already made)
  "근데 지금 이거는 시간 바가 아래에 둔 설계 아닌가?"
- [윤유상, 11-22, Catching an error] (a feature reported as done did not work on the phone)
  "이제 한식, 양식 분류는 적용된건가? 내 앱애서는 안된거 같은데 체크해볼래"
- [함재현, 11-22, Verification] (UAT cycle 2 written from the wiki's specification and the fixed user stories, not from what the code does; the sheet link is hidden; cut here) "(Google Sheets link) 이 문서는 우리 팀이 uat cycle 2를 준비하기 위해 적어야 하는 시나리오 및 테스트 케이스 문서야. … - **가장 중요한 것** 11.22-6 릴리즈 버전 기준에서 필요한 유저 테스트들을 user story맥락에 맞게 작성해야 함. - 또 중요한 것은 '코드를 보고서' 코드처럼 작동하도록 테스트 케이스를 작성하면 안 됨. 기본적인 거는 wiki의 req&spec 및 시트의 user story (확정)를 보고서 우리 앱이 제공해야 할 기능에 대한 스펙/명세를 가지고 테스트 케이스를 작성해야 함. 물론 '뭘 했을 때 어떤 화면이 나와야 한다'라는 요소는 당연히 코드를 바탕으로 작성해야 함. - user story 자체는 확정, 건들지 말 것. …"
- [함재현, 11-22, Verification] (the session fitted to 45 minutes, testers on their own phones, and no split tracks)
  "팀이 만든 깨끗한 계정으로. tester 및 조력자 (uat에 필요한 다른 핸드폰) 모두 팀이 만든 가짜 페르소나로 할 거임. 아 그 전에, 근데 테스터를 2명 또는 3명으로 해서 각각 핸드폰으로 각자 해볼 수 있도록 할 수 있나? …"
  "uat의 세션 시간은 15:30 ~ 17:00이야 러프하게. 아마 15:45쯤 시작해서 한 시간 정도 한다고 생각하면 될 것 같은데 (45분 제한은 있음)? 그리고 -12의 새 기능 중에 user story flow상 자연스럽게 추가되어야 할 거라면 추가해도 괜찮아"
  "ㄴㄴ 트랙을 나눌 순 없어 적어도 좀 따라하기 쉽고 빠른 쪽으로 시나리오를 수정하든가 압축하든가 해야할 듯"
- [함재현, 11-22, Verification] (the TA's feedback on cycle 1 applied, with test accounts on the school server and no sign-in test; the feedback is cut here)
  "cycle 1이랑 비교해서 축소된 부분, 추가된 부분 알려주고 아래는 cycle 1 문서에 대해 ta가 피드백을 준 것임. …"
  "시간 그냥 45붕ㄴ안에 빨리 하면 되잖아 계정이랑 기기 : b서버에 가짜 계정으로 넣고 그거 쓰게할거임 로그인 기능은 테스트 x. 1-5 반영해봐"
- [함재현, 11-22, Verification] (a step-by-step guide for testers from another team, with the helpers' parts on a second tab; the sheet link is hidden) "(Google Sheets link) 이거 uat test cases인데, a(테스터 3명)이 다른 조에서 올 거라, 이 앱의 기능이 뭐 있는지랑 그런 걸 자세하게 알지는 못해. 그래서 저걸 온전히 따라가려면 아주 친절한 설명과 가이드라인이 필요할 듯함. '테스터들이 해야하는 행동, 그리고 결과에서 봐야하는 것'을 아주 명료하고 눈에 잘 보이게 각 risk # 흐름마다 정리하는 아티팩트를 만들어. … 그리고 동시에 아티팩트의 다른 탭에서 b, d의 역할도 risk #의 몇 번 테스트케이스에서 어떤 작업을 해줘야하는지 비슷하게 명료한 방식으로 정리해. …"
- [윤유상, 11-23, Verification] (merge only after it passes on the person’s phone)
  "많이 개선된 것 같아.
  다만, 메인 UI로 돌아가기 위한 버튼이 상단의 시간바에 위치하고 있는 것이 어색해.
  더불어서 첨부 이미지처럼의 상태에 도달해야 아래로 땅겨서 메인 UI로 돌아갈 수 있고, 첨부 이미지2의 상태에서는 그게 안되는 것 같아.
  그리고 새 질문을 누르기 위해서는 이전 질문에서 가장 하단으로 스크롤 해야 하는 것이 불편해.
  지금 세션을 제외하고 다 기록을 삭제하는 기능이 있었으면 좋겠어.
  이때, 우려되는 부분은 지금 세션과 같은 세션이면서 이전 질문들이 어떻게 처리되는지야.
  그리고 이어서 말하기가 두줄이 되면서 말들고 초대 보내기 버튼과 다시 높이가 안맞게 되었어. 저 버튼을 아예 다른 곳으로 옮겨야 할까?
  
  위 피드백을 반영해서 작업하고 내가 핸드폰에서 테스트 한 뒤에 통과되면 머지하고 진행하는 것으로 하자."
- [윤유상, 11-23, Catching an error] (the plan started from the wrong place)
  "문제가 하나 있네. 나 시간표 상으로는 나는 1교시를 마친 상태인데, 계획의 출발 장소를 여전히 내 1교시 강의장소로 생각하고 있어. 내 현재 위치를 기반으로 해야지. 그리고 만약에 내가 1교시를 안가서 내 현재 위치가 잡히지 않는다면 그 뒷교시만 따지는 식으로 해야 하지 않나?
  
  그리고 X버튼과 새 대화 시계열 회색의 높이가 일치하는게 놓을 것 같아.
  
  여전히 채팅을 올렸다가 내릴 때, 순간적으로 텍스트를 다시 그려야 해서 이질감이 느껴져.
  
  운영 시간 묻기는 잘 뜨는데, 현재 저녁은? 이라고 되물으니 텍스트로는 잘 답변하는데 지도에는 여전히 "지금 영업중 14:00까지"라고 뜨네.
  
  일련의 테스트 과정은 복사 붙여넣기 할 수 있도록 스니펫으로 준비해줘."
- [안진영, 11-23, Verification] (the agent sets up the server and every end-to-end piece; the person verifies; lightly edited)
  "ssh로 하는 건 왜 못 하지? 너가 해 그것도. 검증은 내가 할 테니까 넌 일단 e2e로 전부 만들어놔."
- [윤유상, 11-24, Catching an error] (a proposal drew an answer screen that differs from the real one)
  "UI 제안서를 리뷰하는 중인데, 가운데 선을 추가하는 이유는 혹시 뭐야? 그리고 하단의 채팅 카드는 화면의 가로 전체를 채우고, 상단의 시간바 카드는 일부만 가로 전체를 채우지 않게 하는 것은 유지하고 싶어.
  
  그리고 항생회관에서 302동 어떻게 가 관련은 실제로 답변이 저렇게 오지는 않기는 해.
  
  제안서 내부에서도 디자인이 뒤죽박죽인데, 디자인의 일관성과 실제 동작에 기인하도록 해줘. 필요하다면 답변에 대한 실제 동작 화면을 캡쳐해서 보내줄게. 혹은 너가 에뮬레이터로 캡쳐해서 보는 것도 좋아."
- [함재현, 11-24, Verification] (the beta readiness form drafted from the user stories for 30 to 50 testers, then carried into the beta testing plan on 11-25; the Drive link is hidden; cut here)
  "(Google Drive link) 여기다가 google docs 만들어서 beta readiness form 문서 초안 작성해봐. 적혀있는 대로 지표마다 계산식이랑 수집방법, 데이터 출처, 개인정보 동의 보호책 등 필요한 거 맞게 들어가도록 하고, 특히 우리 user story를 req & spec에서 파악한 다음 우리 앱의 핵심 user flow를 파악해서 어떤 기능들에 대한 텔레메트리들이 필요한지 파악한 후에 초안 만들어봐"
  "1. 9명보단 훨씬 더 모을 것 같은데, 네가 가정하지 말고 대충 30~50명 이상은 모은다 생각하고 다시 수치랑 계산 방식 설정해봐. 2. ㅇㅇ 넣고 수치도 지금 기준으로 계산식 넣을 만한 거는 (… 다른 앱에서 이것만큼은 이런 수치와 계산식으로 기본적으로 한다 등을 웹 서칭으로 알아보고) 보완해서 넣어봐 3. … posthog를 사용하는 거에 대한 걸 리뷰어에게 맡긴다는 식으로 가보자"
  "어라, 25일까지 내야하는 베타 Readiness form 문서는 제출할 필요는 없어졌다함. 대신에 25일날 ta meeting에서 베타 테스팅 플랜에 대해서 얘기해볼 거라 하니 … 우선 beta readiness 여기서 내가 결정하고 수정하라 지시해서 업데이트된 내용을 beta testing plan 문서에도 적용시켜줘"
- [함재현, 11-24, Catching an error] (activating a 파티 is weak evidence that people met) "… 그리고 m11에서 실제로 만남 << 의 근거로 파티를 활성화해봤다 이거는 너무 근거가 빈약하지 않나? 그냥 뭔지 궁금해서 활성화 켜보는 경우도 많을 것 같고 만났지만 활성화는 안 킨 경우도 많을 것 같은데"
- [김태현, 11-24, Verification] (coverage for the TA meeting: measure only what can be run locally; P5) "이거 지금 기준으로 고치고 싶은데, 수치로 직접 잴 수 있는건 로컬에서 그냥 coverage 정도만 재서 포함하고 싶거든? 나머진 적당한 것들로 채우고, 괜찮을까?"
- [김태현, 11-24, Verification] (rerunning only the failed tests, in case the load slowed them; P5) "실패한거 혹시 부하때문에 느려져서 일수도 있으니까, 다 끝나면 실패한것들만 한번 다시 돌려봐. (전체 말고 반드시 실패한것만 골라서 돌려)"
- [윤유상, 11-25, Catching an error] (the build did not follow the agreed design)
  "같이 관련해서 피드백 먼저 할게. 한줄에 한명씩 하는 것으로 설계했구나?
  
  * 한줄로 한다면 사람 이름 및 학과도 같이 보여주는게 좋을 것 같아.
  * 예를 들어, 김태현을 선택하고 완료를 누른 뒤, 다시 같이 버튼을 누르면 김태현의 시간바가 보이는데, 같이를 누를 때는 내 시간바도 마찬가지로 아무의 시간바가 안떴으면 하기도 하네. 뭔가 우리의 설계안을 보고 구현한 인상이 아닌 것 같은데 한번 체크해줄래?
  * 그리고 원래 시간바가 확장 안된 상태에서 같이 완료를 누르면 확장된 상태로 남게 되네?
  * 그리고 현재 목록에서 한 식당을 선택한 화면으로 들어가면 높게가 안되네?"
- [윤유상, 11-26, Verification] (the person takes phone captures himself while awake)
  "여깄어. 웬만하면 내가 하는 것이 더 빠르니까 내가 깨어있는 동안에는 적극적으로 요청해줘."
- [윤유상, 11-26, Catching an error] (what the walking-time comparison is measured against)
  "토블러가 뭐야? 그리고 kakao api의 결과와 지금 비교를 하는건가? kakao api는 느린 걸음 기준이라 안맞는게 맞잖아."
- [윤유상, 11-26, Verification] (corner cases checked one by one on the phone)
  "* 2번으로 고르라고 하니까 해당 것을 선택하면서 그것만 목록에 뜨고 1번이 되네.
  * 10, 11, 12는 잘 돼. 12는 내가 추후 추가할 식당이 있으니 거기서 다시 확인해보면 좋을 듯. 해당 식당은 항상 돈까스가 있어.
  * 가격 관련은 잘 안되는 것 같아.
  * 14는 잘 돼.
  * 15도 잘 돼. 2층이라고 추가 답변한 경우 어떻게 되는지는 체크 못했어.
  * 16은 아직은 잘 안되네. 우선 이거는 백로그에 넣어둬.
  * 17은 잘 안되는 듯?
  * 마지막으로 기록을 보니 내가 자하연 관련 물어본게 안뜨네? 이게 같은 세션에서 이어서 한 대화는 따로따로 기록이 안되는건가?"
- [안진영, 11-26, Verification] (checked on the phone and in Slack, so the crash-report ticket is closed; lightly edited)
  "폰에서 확인했어. slack에 올라오는 것도 확인했고 닫으면 될 듯 해당 티켓"
- [윤유상, 11-27, Catching an error] (a branch was built where the shared UI should have been used)
  "근데 공부할 자리도 같이 버튼이 있어야 하는 것 아닌가? 왜 이게 분기가 되어서 공통 UI를 안쓰고 이러헥 됐냐? 그리고 그룹스터디룸도 지금 고려되고 있는거야?"
- [윤유상, 11-27, Verification] (the phone still showed the old UI)
  "630 확인하려고 하는데 예전 UI 같은데? 내 핸드폰 봐봐. 그리고 공부공간 에서 쓰는 책 아이콘으로 전반적으로 통일됐으면 해. 프롬프트 공부할 자리 버튼에는 예전 아이콘이야."
- [김태현, 11-28, Verification] (whether the interests on the phone's onboarding really bring matching 행사 and 파티 notices; P10) "지금 연결한 안드로이드 폰에서 띄운 화면 보면, 무엇에 관심이 있는지 묻잖아, 고른 것과 맞는 행사와 모집이 뜨면 알려 준다는데 이게 지금 작동해? 작동한다면 어떤식으로 작동하는지, 잘 되는지를 평가해봐. 스크린샷 하나 보여주고"
- [윤유상, 11-29, Catching an error] (fix the root cause, not the symptom)
  "뿌리부터 고칠 수 있었으면 해. 그정도로 어려운 작업은 아니잖아. 내 생각에는 30분이면 되겠는데?"
- [함재현, 11-29, Verification] (the beta testing plan checked against the TA's telemetry notice and the code; the Docs link is hidden; cut here) "(Google Docs link) 주어진 링크의 베타 테스팅 플랜을, 첨부파일들과 내가 아래에 적을 ta의 코멘트를 바탕으로 평가해. 특히 텔레메트리 등 코드로 파악할 수 있는 부분은 우리 저장소, 프로젝트 디렉토리 전반의 코드를 바탕으로 해서 첨언할 거 있는지 검토해봐. …"
- [함재현, 11-29, Design] (how to tell in the beta whether the AI's answers are of use, beyond the offline metric) "ai quality eval 방법에 대해서 좀 더 논의하고 싶은데, 지금은 오프라인에서 메트릭을 통해서 어떤 기준을 만족한다 정도로만 적혀있잖아, 그런데 실제 베타 테스팅에서 이 ai가 실제로 쓸모 있게 쓰인다, 답변의 품질이 괜찮다 등을 확인하려면 어떻게 eval할 수 있을까? 아주 간단한 예시를 들면 ai가 내준 관정 예약이나 파티 초안 그런거를 수용한 비율 (실제 카드로 내주는 동작의 경우에는) 정도를 생각해볼 수 있을 것 같은데 …"
- [함재현, 11-29, Design] (the AI usage target lowered to 50% with a supporting ratio, and missed classes counted two ways in the plan)
  "… "한 번 이상 질문"을 주 지표로 두고, "질문한 날 ÷ 활성인 날"을 보조로 두는 게 자연스럽습니다. << 이거 그냥 그대로 쓸 건데, 50%로 목표 낮추고, "질문한 날 / 활성인 날"을 보조로 두려고 함 그거 반영해서 수정좀 한글 영어 페이지 둘 다"
  "음 그러면 앱이 스스로 아는 누락, 사용자 행동으로 드러나는 누락 (이건 물론 상한이라는 것까지 표시해서) 문서에 추가하자. … 작업하고서 수정 전 후 diff로 비교할 수 있게 ide에 띄워줘봐."
- [김태현, 11-29, Verification] (whether the AI evaluation sets from 11-20 still fit the app after answers moved onto the map; P11) "지금 이미 기존에 세팅되어있던 평가셋이나 11월 20일 결과가 표기된것들은,  지금 사실 저때보다 많은 feature들이 구현되고 AI 답변도 지도 위로 옮겨가게 바뀌었잖아, 이 지표들이 현재 코드와 동작 기준에서도 유효하게 잘 적용할 수 있는거야?"
- [안진영, 11-29, Catching an error] (the dashboard showed two active Users where four teammates used the app daily; lightly edited)
  "근데 텔레메트리 좀 이상한 게 활성 사용자가 4명 찍혀야 할 텐데 우리 팀원들이 활발하게 계속 접속했거든 매일 한 번씩은. 왜 2명밖에 안 찍혔지?"
- [윤유상, 11-30, Verification] (checked on the phone before the PR)
  "새내기 가이드는 일단 진행하여 내 핸드폰으로 확인해본 후에 PR 올리고 머지할 수 있도록 하자. (…)"
- [윤유상, 11-30, Catching an error] (the answer broke its own numbering rule)
  "질의 결과는 이렇게 떠. 번호가 2번이 이미 있으면 카드에는 2번을 넣을 필요가 없어. 식당과 공부할 자리와 똑같은 규칙이야. 일관성을 유지해. 그리고 카드를 눌렀을 때 뭔가가 뜨는데 저런게 필요한가? 식당, 공부할 자리에는 그런거 없지 않았나?"
- [김태현, 11-30, Verification] (three events and about fifteen 파티 as seed data for testers to play with in the alpha test; P12) "곧 알파테스트를 할건데, 파티와 행사 같은 것들은 미리 좀 예시로 많이 만들어두려고 하거든? 계정은 김태현, 함재현 둘이 파티를 열어놓을거고, specific한 시나리오나 상황을 위함은 아니고 그냥 테스터 입장에서 여러가지 상황을 보고 테스트하며 상호작용 할수 있도록 하려고 해, 날짜는 뭐 오늘 네시 이후~ 목요일 정도까지 자유롭게 행사랑 파티를 각각 여러 설정으로 열어놓고 싶어. 제목, 본문, 날짜/시간, 파티나 행사, 모집자, 태그하는 행사, ... 등등을 신경써서 행사 세가지 정도랑 파티는 15개정도 예시로 만들어줘, 내가 그대로 보고 우리 앱에 넣을 수 있게"
- [김태현, 11-30, Verification] (a 관정 booking shown in 오늘's schedule but missing from its 예약 row; P14) "이거 오늘 탭인데, 관정도서관 예약을 했거든? 그래서 위에 일정에 뜨잖아, 근데 아래 예약 란에 안떠. 원인을 분석해봐."
- [윤유상, 12-01, Catching an error] (the AI had misread the question)
  "아 내가 걱정한 것은 이미 일정에 넣었는데 다시 옛답으로 돌아가서 일정에 넣기를 누르면 어떻게 동작하는지였어. 너는 내가 무엇을 걱정하는 것으로 착각한거지?"
- [윤유상, 12-02, Catching an error] (a change reported as applied was not)
  "적용 안된 것 같은데? 항상 제시하기 전에 체크해줘."
- [윤유상, 12-03, Catching an error] (changes nobody asked for)
  "파티 활성화 아이콘은 안어울린다고 생각해서 바꾼건가? 그리고 파티 설명은 왜 빠졌지? 왕관 위치도 달라지고. 이런식으로 제안서를 작성하면 정확히 무엇을 바꾸겠다는건지 내가 파악하기 어려워. 내가 원하지 않은 것도 다 바꾸겠다는 뜻인건지 알 길이 없어."
- [윤유상, 12-03, Catching an error] (the AI said an API was unavailable; the product already used it)
  "https://devtalk.kakao.com/t/api-4/150764
  
  된대잖아."
- [안진영, 12-03, Eval dataset] (the uploaded timetable shots checked, the wrong ones found, all renamed; the folder link is hidden; lightly edited)
  "[link] 여기 다 찍었는데 42장이 나온 것 같아. 한번 확인해보고 뭐가 잘못 들어간 건지 확인하고 전부 이름 다시 renaming해줘. 참고로 s는 전부 그냥 내 시간표로 했어. 약간 순서가 다를 순 있는데 s가 커버하려고 하는 건 저 스크린샷들로 다 커버될 테니까 s 넘버링 잘 붙여서 해주고, r들도 다 확인해봐"
- [안진영, 12-03, Verification] (every answer label shown next to its image in an artifact; only problems reported, then a PR replacing the metric dataset; lightly edited)
  "이 세션에서 보면 보기 힘드니까 아티팩트 만들어서 각 사진에 대응되는 정답 쭉 보여줘. 이상 있는 거만 알려주고 아니면 다 승인한 뒤에 metric 데이터셋 이 40장으로 교체하는 pr을 올리자"
- [안진영, 12-03, Verification] (whether the old labels scored grouping one course across days; lightly edited)
  "기존의 정답 라벨이랑 비교하면, 기존에 메트릭 돌릴 때는 예를 들면 수학을 한 과목으로 묶는 것까지가 평가로 들어갔었나? 예를 들면 첫 사진에서 월 수에 있는 수학이 같은 과목이긴 하잖아"
- [안진영, 12-03, Catching an error] (label review: one end time fixed, two odd images kept as they are; lightly edited)
  "s04-에브리타임은 끝나는 시간이 45분이야. 그 거시경제랑 선형대수 있는 거. s03은 간혹 snutt에서 저렇게 하단 블록이 생기는 경우가 있는데 저 아래로 시간표 없으니까 저대로 가면 됨. s07 에브리타임에서 컴퓨터 프로그래밍은 잘못 찍힌 것 같긴 한데 다시 찍기 그러니까 그냥 지금처럼 가자. 나머지는 너가 사진 보고 제대로 했네. s04 하나만 수정하고 이제 pr 올려보자. 어디로 넘버 내면 되지?"
- [안진영, 12-03, Verification] (the benchmark run while the dataset PR is in review; lightly edited)
  "이제 저거 리뷰받는 동안 우리 벤치마크 돌려서 결과 얼마나 나오는지 확인해보자"
- [안진영, 12-03, Verification] (each image's output and answer compared side by side in an artifact; lightly edited)
  "이거 일단 아티팩트로 각 사진별 output이랑 정답까지 비교할 수 있게 해줘"

## Build, deployment and infrastructure

- [김태현, 11-22, Verification] (whether a location-based service report needs a business registration; [#423](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/423)) "그 위치정보를 서버로 보낸다고 하면, 위치기반서비스사업 신고필증을 받아야 된다고 했잖아? 이거 하려면 반드시 사업자 등록을 해야돼? 혹시 이과정에 필요한 서류랑 기간같은거 알 수 있으면 조사해서 알려줘."
- [함재현, 11-23, Verification] (the UAT branch's server and its test accounts checked before the session) "지금 uat branch 원격에 올라간 거 있지? 그거 릴리즈 하고있지? swpp-a 서버 사용하는 거 맞는지 확인해보고 안에 가짜 계정들 (테스트를 위한) 데이터들 있는지 확인할 수 있으면 확인해봐. 내가 말한 것들 다 말해줘"
- [김태현, 11-23, Catching an error] (a second fact-check: Fluent Bit as a DaemonSet against the server posting to Slack itself; A2) "한번 더 사실 관계 따져봐, fluent bit daemon set을 release로 올리는 방식이 불가능한건지, main-server가 슬랙에 직접 보낸다는게 뭔지, /eli5:eli5 그림으로 살짝 설명해봐줘도 될것 같아"
- [김태현, 11-23, Orchestration] (running A02 from an orchestrator session that also leads the human tickets in order; A2) "이거 이제 머지 됐거든? 작업을 시작하려고 하는데, 일단 PR은 스펙대로 A,B두개로 올릴 생각이고,(일단 구현은, 문서는 어떨지 모르겠네 추가 PR이 필요할지) 구현은 새 세션에서 시작하면 되겠지? 새로운 세션을 orchestrator로 두고, 구현은 각각 서브에이전트를 두면서 작업하고 있어, 지금 이 프로젝트 그룹에 있는 orchestrator 세션과 비슷하게 작업하는거지. 하면서 사람이 해야하는 ticket도 orchestrator가 관리하고 나한테 어떻게 진행하면 되는지 방법을 알려주면서, 완료하면 확인하고, 그 다음 작업도 순서대로 진행해주는 식으로 말이야. 어떻게 진행하면 될까? 이렇게 하는 방식이 좋겠지?"
- [안진영, 11-23, UAT cycle 2] (the UAT server on server A, safe to roll back; a UAT-only APK built by GitHub Actions with no effect on prod, since the laptop's power was unstable; lightly edited)
  "그래 그 정도 커맨드만 만들면 될 것 같네. 그럼 이제 어떻게 할 건지 계획 알려줘. 서버는 a에다 구현하면 될 것 같아. 어차피 잘못돼도 이전 커밋으로 돌리면 되잖아? db도 mock 데이터니까 상관없을 것 같고 할 수 있는 건 재활용하면 될 것 같아. 그리고 apk도 uat용으로 준비해야 하는데, 이건 혹시 github action으로 uat용 release를 하나 만들 수 있나? prod나 다른 거에 일절 영향이 안 가는 선에서. 이 컴에서 지금 전력 공급이 불안정한데 빌드해버리면 죽을 것 같아서."
- [안진영, 11-23, UAT cycle 2] (after the UAT APK, the repo's main CD must stay untouched; lightly edited)
  "그리고 이번 uat용 apk 만들고 나면 다신 이 레포의 main cd에 영향이 없었으면 좋겠는데 그게 가능할까?"
- [안진영, 11-23, UAT cycle 2] (SSH works only on campus, so the UAT code reaches the server through the branch it fetches each minute; lightly edited)
  "아 근데 이게 ssh는 교내망에서만 접근이 되고 일반적인 망에선 포트 접근만 된대. 대신 지금 a 서버가 p15-he를 매분 fetch해오니까, 우리 이번 uat cycle2 코드를 그 브랜치에 push해서 적용시켜야 할 듯?"
- [안진영, 11-23, UAT cycle 2] (the UAT APK in the repo's Releases, kept away from OTA updates; lightly edited)
  "근데 그냥 우리 레포 releases에 올려두면 안 되나? 근데 이제 ota의 영향은 안 받게."
- [안진영, 11-23, UAT cycle 2] (how the person runs setup and account resets without the agent; lightly edited)
  "Setup이랑 각 계정 리셋은 이 로컬에서만 할 수 있는 거임? 만약 너 없이 내가 하려면 어떻게 하면 됨?"
- [안진영, 11-25, P08] (a missing setting: does Slack still get the issues; answer only; lightly edited)
  "sentry의 client secret을 안 넣었는데 이럼 우리 채널에 글이 안 올라와? 난 푸시 알림만 안 뜨는 줄 알았는데 그럼 이슈나 크래시가 생긴 걸 어떻게 알아 우리가? 일단 질문에만 대답해"
- [안진영, 11-29, Working rule] (memory use may rise, as long as WSL is not killed by OOM; lightly edited)
  "메모리 여유 가져도 돼. 그냥 oom으로 wsl 죽지 않게만"

## Documentation and communication

- [안진영, 11-26, Working rule] (reports in Korean; lightly edited)
  "한글로 보고해"
- [안진영, 11-27, P08] (dashboard labels the person could not understand; the agent then renamed them through the API; lightly edited)
  "다섯 행동, 하루 횟수 (마무리하는 쪽) 이런 거 알아듣기 힘든데 무슨 뜻이야? 알려주면 내가 대시보드에서 고칠게"
- [김태현, 11-29, Design] (metrics that fit an APK link left open, and a first telemetry plan from PostHog and the code; P11) "응 그렇게 두 사본 5.2에 반영해줘, 그리고 베타 목표의 지표랑 성공 기준 말이야, 우리가 apk 링크를 계속 열어둘거니까 어느정도 이에 맞게 지표랑 성공기준을 좀 바꿔야될 것 같거든? 아무래도 기간 중 마지막 즈음에 참여한 사용자는 탭/핵심 기능 접근률이라던지, 뭐 다른곳에서도 절대적인 시간이 부족하니 신뢰할만한 데이터로 포함시키기 어렵잖아? 이거 감안해서 너가 생각해서 해당 부분들 다시 써주고,

  텔레메트리랑 계측 계획도 일단 초안 써줘. [PostHog 대시보드 링크] 여기 링크에 posthog 대시보드가 있고, 지금 코드랑 깃허브 관련 PR 기록에서 뭘 수집하는지 파악할 수 있으면 조사 후에 쓰면 될것 같아. posthog에 우리가 원하는 지표를 추가할 수도 있는걸로 알고 있거든? 많이 추가하는건 바라지 않지만 아무튼 추가해서 가능한거라면 초안에 포함해도 돼."
- [김태현, 11-29, Verification] (the Beta Testing Plan put on the wiki, the same as the Google Doc to the letter; P11) "[Google 문서 링크]

  이 문서, 우리 Github Wiki에 게시해야 하거든? 적당한 위치에 문서 만들어서 이 내용 그대로 글자 단위로 동일하게 넣어줘. 표 형식도 맞춰서 넣어주고, 넣은 후에 깨지는 부분 없는지, 누락된 부분 없는지도 한번 점검해줘. 푸시까지 하면 돼"
- [안진영, 11-29, P08] (how a teammate adds an event, written as a short prompt their agent can follow, with an example; lightly edited)
  "팀원한테 프롬프트로 제공해주게 형식화해서 정리해줘. 예시를 들어서 이런 상황에서 대충 이런 식으로 구현하면 된다 이렇게. 팀원의 에이전트가 잘 알아들을 수 있도록 설명. 너무 장황하게 할 필요는 없음"
- [김태현, 12-01, Design] (whether the document needs a glossary, where, and how its terms are written; P15) "이거 지금 정하고 가자. 첫번째는 용어집이 있어야 하는가? 두번째는 용어집의 위치는 어디여야 하는가? 용어집을 둔다면, 이 문서에서 해당 용어들을 쓸 때 표기를 어떻게 해야 하는가? 에 대해, 지금 문서 상황을 전혀 고려하지 않은 상태로 너의 의견을 말해줘."
- [김태현, 12-02, Prompt revision] (section 7 without tables: each screen's notes drawn on its wireframe; P15) "난 이 표가 필요한가 싶거든? 아래쪽 내용들도 전부 마찬가지지만, 이렇게 표를 만든다기보다, 각 와이어프레임 앞에 지금처럼 두 문장 내외의 설명 후에, 가이드라인의 요소들은 전부 와이어프레임 안에서 표시가 됐으면 좋겠어, 지금 각 화면 아래에 설명을 쓰기도 하잖아. 이걸 최대한 활용해서(너무 길어져서 못생겨지지 않는 선에서) 가이드라인의 요소를 모두 달성하도록 해(사실 UI로도 충분히 보이면 줄글이 필요없잖아, 이것도 판단해).
  표는 일단 전부 삭제하고. 이렇게 작성을 한 다음에 검증했을 때 그래도 가이드라인의 요소를 만족하기에 조금 부족한 면이 있다고 생각하면 그때 문장으로 설명하는 것을 고려해서 조금만 부연설명은 하도록 해. 이 작업을 지금 7절 전반적으로 한번에 적용하자. 처음 다시 작성할때처럼 오케스트레이터한테 이 사항을 전달하고 오케스트레이터가 알아서 하위 세션과 서브에이전트들을 사용해서 작업하도록 해줘. 처음부터 영어로 쓰듯이 작성하는거 잊지 말고"
- [김태현, 12-02, Verification] (the Requirements and Specifications synced to the wiki, images checked, pushed; P15) "이거 이제 Wiki랑 싱크 맞춰줘. 이미지 잘 들어가고 깨지지 않았는지 확인해야돼. 푸시도 하고"
- [함재현, 12-03, Design] (the Design Documentation checked against the code and made much shorter, English first and Korean after; the Docs link is hidden)
  "(Google Docs link) 해야 할 것 : 주어진 링크의 docs 내용을 읽어볼 것. 그 다음 현재 iter5에서 진행된 코드 변경점 및 결정 사항들을 pr, adr, 코드 전반 필요한 부분을 읽으면서 문서의 각 절에 있는 design 설계들이 어떻게 업데이트 되었는지 파악한다. docs의 내용에 대해 진위를 파악하고, 잘못된 부분을 찾아 짚어주며, iter5에서 업데이트 된 사항들을 각 절에 알맞게 추가한다. 이때 첨부된 design doc 가이드라인을 참고하도록 한다. 궁극적인 목표는, 필요한 부분만 남겨 design documentation 문서를 경량화하고 보기 좋은 깔끔한 문서로 두는 것이다. 깃허브 wiki의 문서들은 절대 건들지 말아라."
  "진행하고 before after 각 절마다 (n.n 번호대) 간략하게 어떤 부분을 어떻게 축약했는지 마크다운으로 데스크탑/스누나우 폴더 거기에다가 정리해서 넣어줘. 그리고 영어 문서를 먼저 자연스럽게 맥락에 맞는 문장으로 잘 고치고, 그 다음에 한글 버전을 다시 번역하든 고치는 식으로 진행해."
- [함재현, 12-03, Catching an error] (an independent review's points kept only after a second fact check, and only what must change) "이거 다른 세션에서 독립적으로 리뷰한 건데 (수정 자체를 리뷰한 것 아니고, 가이드 라인 및 사실관계 리뷰) 읽어보고 '꼭 고쳐야 하는 것' 정리해봐. 만약 '이러해서 고쳐야한다'라는 항목에 공감한다면 그 전에 사실 관계를 한 번 더 크로스체크해. 그리고 '없앴다가 다시 저거 보고 만드는' 바보같은 행위 하지 말고, 꼭 지키고 반영해야 하는 것만 이 대화에 정리해봐. 다시 말하지만 내 최종 목적은 최대한 경량화 하는 것. …"
- [안진영, 12-04, Documentation] (this page: the prompt log drafted, with rough wording polished, before anything goes to the wiki; lightly edited)
  "[link] 이제 iteration5 prompt log 작성해볼 건데 비속어나 너무 casual한 표현은 조금만 다듬어서 프롬프트 로그 작성해볼 거야. 바로 위키로 올리지 말고 어떻게 올릴지 초안 뽑아봐"

## Planning, meetings and presentations

- [안진영, 11-23, UAT cycle 2] (each UAT scenario summed up in one table line, with what the server side must do; a laptop battery request is cut here; lightly edited)
  "22-12로 하기로 했어. dev server는 필요 없어서 일단 이번 uat에선 써도 될 것 같아. … 일단 우리 uat cycle 2를 각 시나리오마다 한 줄 요약해줘. 표로 뭐 하는지 우리가 혹시 서버에서 조작해줘야 하는 게 있는지 등등"
- [안진영, 11-23, P08] (what the lecture material says about telemetry, before planning; the file path is cut; lightly edited)
  "이제 우리는 telemetry를 만들어야 해. 일단 강의자료에서 telemetry 관련해서 어떤 기능들을 소개하는지 파악하고 정리해줘. …"
- [김태현, 11-25, Design] (a slide with the Slack alerts from Sentry and Fluent Bit; P5) "9,10 적당한 슬라이드, 위치에, 우리 지금 슬랙에 sentry(app crash)랑 Fluent Bit인가? 구현해서 슬랙에 전달되게 해놨잖아, 이 슬랙 테스트 알림 오는거 스크린샷해서 하나 보여주고 싶거든? 첨부한 스크린샷 같은거 넣고 싶어, 그냥 슬라이드 하나 추가해서 이런식으로 만들어져 있다, 를 보여줘도 될거같거든? 알아서 추가해봐"
- [안진영, 11-26, P08] (the schedule sheet checked for the telemetry task number and for PRs filed under a clashing number; lightly edited)
  "자 이제 우리 스케줄표 확인해봐. telemetry 관련 task가 있을 텐데 p 몇이니? 그리고 혹시 겹치는 p넘버가 잘못 pr로 올라간 케이스가 있는지도 확인해봐"
- [안진영, 12-01, P08] (the beta testing plan read against the telemetry: what else to collect; lightly edited)
  "베타테스팅 플랜을 자세히 보고 우리 텔레메트리를 봐봐. 수집해야 할 것이 더 필요하지 않아?"
- [안진영, 12-02, P08] (every new event the agent judges needed, in one table; lightly edited)
  "표로 그럼 새롭게 추가할 텔레메트리 너 판단하에 필요하다고 생각되는 거 전부 표로 정리해줘"
- [안진영, 12-03, Eval dataset] (a teammate's question on timetable seeds explained, since the timetable metric had only nine images; lightly edited)
  "시간표 시드는 몇 개 정도로 할까? snutt / everytime x thema x screenshot / 이미지 저장. 축이 많아지면 감당 가능하기 어려운 숫자가 될 수도 있을 것 같아서. 그리고 현재는 시드를 어떻게 정한 거지? 라는데 이거 무슨 뜻일까? 지금 시간표 관련 metric이 9장밖에 없어서 추가하는 걸 고려 중인데"
