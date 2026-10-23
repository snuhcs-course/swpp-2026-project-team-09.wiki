# SNU Now: Iteration 2 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-–-Iteration-2).

Prompts sent to Claude Code during Iteration 2 (2026-10-10 ~ 2026-10-23), quoted verbatim, tagged with author and date, and grouped by purpose and then by task. Within each task, entries are in date order.

## Spec, scoping and working rules

**P04-05 Dev Server**

- [김태현, 10-17, P04-05] (attached the server guide and the schedule, and started P4 and P5 together) "@"server/swpp_server_안내.xlsx"
  [Google 문서 링크]

  P4랑 P5인 서버 배포부터 먼저 해보려고 해, 첨부한 파일은 우리가 서버를 올릴 CPU서버이고 서버 접속 설정은 다 해놔서 ssh swpp-a / b로 바로 접속할 수 있는 형태야.

  우선 하려고 하는건
  Develop 브랜치 푸시되면 tag 없이 배포되도록 하는거 먼저(Tag는 나중에 develop 서버랑 prod 서버 같이 띄울 때 도입하는걸로) 이고, 아마 우리 코드베이스가 지금 현재 서버 상황과 맞지 않는 부분이 있을거라 수정이 필요할 수도 있어, P4랑 P5가 같이 해도 되는 task라고 판단되면 그냥 통합해서 진행할 생각이기도 해 (사실 둘이 차이점을 잘 모르겠어)

  서버에 올리는 방식은 지금은 docker 기반인데 on-premise로 kebernetes 기반으로 바꿀 생각이야. 일단 문서와 서버, 코드 베이스 상태를 보고 개요를 써보고 작업에 앞서 간단한 판단들, 알아둬야 할 것들을 알려줘.

  혹시 학교 IP때문에 외부에서 deploy하는게 문제라면 우리 팀원 중에 학교 연구실에 데스크탑이 있는데 이 컴퓨터는 학교 IP로 연결되어 있어서 이 컴퓨터를 거쳐서 deploy하는 방식도 가능해."
- [김태현, 10-17, P04-05] (the /grill-with-docs that started the P04-05 spec; cut here) "/grill-with-docs P4+P5 통합: development 브랜치를 과제 CPU 서버 B에 Docker Compose로 자동 배포하는 dev 환경.

  목표: development에 푸시하면 서버 B(ssh swpp-b, http://swpp26t09.[server-ip].sslip.io)가 스스로 당겨와서 main/socket/worker/match 서버와 Postgres, Redis를 띄우고, 폰의 앱이 그 주소로 동작한다. 스펙은 .scratch/iteration-2/P04-05-<slug>/spec.md 로 갈 예정이고, 티켓화와 구현은 내가 거의 손대지 않고 리뷰만 할 수 있을 만큼 자세해야 한다.

  이미 결정된 것 (다시 묻지 말 것):
  - Compose로 간다. Kubernetes는 서버가 unprivileged LXC(Incus)여서 지금은 불가, 나중에 전환 가능한 구조만 유지.
  - 서버 측 pull 배포: systemd timer가 git fetch로 development 팁을 확인, 바뀌면 docker compose up -d --build. GitHub Actions나 연구실 PC 경유는 쓰지 않는다.
  - 이미지는 당분간 서버에서 빌드. GHCR과 tag 배포(서버 A = prod)는 나중.
  - 서버 B에만 development. 서버 A는 비워 둔다.
  - 외부에는 80번 HTTP만 열려 있고 호스트는 swpp26t09.[server-ip].sslip.io 하나뿐이므로 리버스 프록시 한 대가 /socket.io/를 socket-server로, 나머지를 main-server로 보낸다.
  - admin 사이트는 이번 배포에서 제외 (https가 없어 Google 로그인 불가).
  - compose.yaml은 노트북용으로 그대로 두고 배포용 오버라이드 파일을 더한다.
  - 비밀값(.env)은 서버에 수동으로 한 번 놓고 git에는 넣지 않는다.

  조사된 사실 (이 세션 컨텍스트에 있음): 서버는 Ubuntu 24.04 LXC, 8코어/16GiB/40GB, sudo 가능, Docker 미설치, 아웃바운드 github/ghcr/apt 열림, ssh는 학교 IP에서만, A와 B는 사양과 설정이 같고 서로 직접 연결은 막혀 있음, 인그레스 120초 타임아웃, 웹소켓 통과 여부 미확인, NTP 비활성, development 브랜치 보호 규칙 없음.

  아직 정해야 하는 것 (여기를 grill 해줘):
  - 프록시 선택 (nginx vs Caddy)과 설정 파일의 위치
  - 레포 클론과 .env의 서버 내 위치 (/srv/team vs 홈), 팀원 누구나 재배포할 수 있는 구조
  - polling 주기, CI 통과를 조건으로 걸지 여부, 동시 실행 방지
  - Postgres 비밀번호와 데이터 볼륨, 마이그레이션 실패 시 롤백 방식
  - 배포 성공/실패를 어떻게 알리고 어디서 로그를 보나
  - 헬스체크와 배포 후 스모크 테스트 범위, 웹소켓 120초 문제 검증 방법
  …"
- [김태현, 10-17, P04-05] (pushback during the grilling: the design should not just fit the servers we were given) "이건 추가적인건데 지금 우리가 너무 주어진 환경에 맞추려고 하는 걸 수도 있어, MSA를 지향하거든? 뭐 그래도 판단이 그대로라면 그대로 가자 일단은"
- [김태현, 10-17, P04-05] (turned the grilling into the spec) "/to-spec 지금까지의 grilling 결과를 스펙으로. 경로는 .scratch/iteration-2/P04-05-dev-deploy/spec.md, Status: ready-for-agent.

  - 제목은 "P04-05: Deploy development to the Dev Server". 시트의 P4 "Connect backend to the server"(윤유상)와 P5 "Deploy to dev environment"(김태현)를 한 스펙으로 묶는다는 것을 Problem Statement에 적어줘.
  - 용어는 GLOSSARY.md의 Dev Server, Demo Data, Demo Account를 쓰고, ADR 0003(pull 배포)과 0004(Compose, k8s 아님)를 전제로 삼아 반복 설명하지 말고 참조해줘.
  - 테스트 seam 제안은 두 개로 생각하고 있어: (1) deploy.sh의 판정 로직을 bats로 — ref 비교, check-runs JSON → 진행/대기/건너뜀, 재시도 카운트, 덤프 7개 보관, 상태 JSON 내용; (2) compose.deploy.yaml + Caddyfile을 `docker compose config`와 로컬 기동으로 — /socket.io/·/deploy-status·/apk/·나머지 라우팅, demo-menus 미실행, 호스트 포트 80만 노출. 이 둘이 맞는지 먼저 확인하고 스펙을 써줘.
  - Implementation Decisions에는 1~3라운드에서 정한 것과 내가 "제가 정한 세부"로 말한 것(상태 경로, APK 디렉터리, 타이머 시각, 로그 회전, prune, reset --hard + clean -fdx, CI 조건은 서버 job만)을 빠짐없이 넣어줘. 파일 경로와 코드는 템플릿 규칙대로 빼고.
  - Out of Scope: 서버 A, 다른 브랜치나 ref 변경, 2.0/Main, admin 사이트, prod 태그(v*), GHCR, https, Slack/GitHub status 알림, Dev Server에 대한 flow-tests(P11). Further Notes에 "나중" 목록으로 다시 적어줘.
  - 운영 단계(bootstrap 실행, 비밀값 채우기, 첫 배포, APK 빌드와 scp, WebSocket 120초 검증)는 PR 머지 후 development에서 수행하는 운영 티켓이 된다는 것을 Further Notes에 적어줘. /to-tickets가 코드 티켓과 분리하도록.
  - 레포 규칙: 새 소스 파일(sh, yaml, Caddyfile, bats)마다 AI-generated 박스 주석, 티켓 완료 시 ## Comments에 Agent usage 기록. 스펙에 한 줄씩 언급해줘."
- [김태현, 10-17, P04-05] (asked for the /to-tickets prompt to be rewritten so that the session only makes tickets and does not implement them) "지금 이 세션에선 구현까지 시키지 않을거잖아, to ticket만 하는 프롬프트를 다시 작성해줘."

**P07 AI chat**

- [함재현, 10-17, P07] (the /grill-with-docs that started the P07 spec; cut here) "/grill-with-docs 현재 앱에는 여러 가지 기능들이 있는데, 메뉴/셔틀위치/식당/공부공간(아직 구현안됨) 등을 파악하는 util 기능들과, … 이번 P07에서는 현재 메인 화면 하단 바 바로 위에 있는 검색창을 눌렀을 때 ai와의 챗을 할 수 있는 ui 화면 및 기능을 추가하고자 함. … 이 p07에서는 그걸 위한 langchain, langgraph, 이런 툴들과 … 인간의 Prompt로부터 필요한 내용을 파싱하고, 정제된 데이터로 넘기고, 따라서 정확도를 높일 수 있는 툴들을 같이 설계하고 싶어."
- [함재현, 10-17, P07] (working rule added to every /implement that followed) "… 에이전트를 여러 개 돌리거나 테스트를 백그라운드에서 여러 개를 동시에 돌릴 때 cpu, ram 등 이 기기의 resource 사용량이 지나치게 올라가지 않도록 할 것. 동시에 작업하는 것은 3개 이하로 둬."

**P13 Timetable OCR**

- [안진영, 10-18, P13] (a `/grill-me` with a baseline plan and reference screenshots; the plan's table is cut here) "/grill-me 그 와중에 우린 p13 구현을 해보자. p13은 timetable ocr이고 지금 우리 앱에서 시간표올리는곳에서 시간표 사진만 올려도 자동으로 정보를 추출해서 (ocr) 시간표 칸에 적용되고, 앞으로 우리 퀘스트 등에도 반영되도록하는거야. 기본적인 ocr은 일단 on device로 구현해보자. 다음 plan을 baseline으로 삼고 너가 수정하거나 다르게 구현하고싶은 부분이 있다면 그렇게 해도 좋아. 사진은 다음 레퍼런스를 참고해서 만들고, 실제로 돌려보며 정확도도 분석해. 사진 : "C:\Users\andy0808opp\Downloads\KakaoTalk_20261018_010503540_01.zip"

  계획 : 1. 보여준 4장에서 실제로 달라지는 것
  차이 / 예시 (첨부 사진) / 대응
  시간 라벨 형식 / SNUTT: 9…23 (24h) / 에브리타임: 9,10,11,12,1,2…8 (오전·오후 표시 없음) / 라벨 순서로 12h 펼치기 (아래 §2)
  시작 시각·세로 배율 / 9시부터 시작하지만 한 시간당 픽셀 수가 사진마다 다름 / 매 이미지마다 직선 피팅
  열 개수 / 월–금, 또는 월–토(3번째 사진) / 요일 헤더 OCR로 열 위치 결정
  …"

**P09–P11 Tests**

- [김태현, 10-22, P09–P11] (started the P09–P11 grilling with the three testing lectures and the Testing Documentation guideline) "@"Week6/Week 6-2. Testing (Part 1) v1.1.pdf" @"Week7/Week 7-1. Testing (Part II).pdf" @"Week8/Week 8-1. Testing (Part III).pdf" @"Week7/4 - Testing Documentation Guidelines.pdf"
  /grill-with-docs  P9, P10, P11 task인 unit, integration, end-to-end test 작업을 시작할거야. 첨부한 Testing 1,2,3 pdf 파일은 교수님이 강의하신 수업 자료이고, testing document guideline pdf는 이번 iteration2가 끝날때 Wiki에 작성해야 하는 testing document에 대한 가이드라인이야.
  우리 코드베이스에 어느정도 testing 코드들이 이미 구현이 되어있는데, 이것들은 사실 .md 파일에 써 있는대로 AI가 알아서 만들어준거고, 이 자료들을 통해서 이번 task들을 통해 제대로 testing 파트를 구축하려고 해. 첨부한 자료들의 평가 기준에 부합하도록 작업을 하는게 목표야. grill을 하기전에 먼저 지금 로컬의 git 상태를 origin과 동일하게 맞춰놓고, 현 상태를 파악한 다음 시작해줘. 세개의 task들이 다른 task지만 큰 틀을 맞추기 위해서 같이 grill하는거고 작업 자체는 task 하나씩, 제일 먼저 unit test부터 시작할 예정이야."
- [김태현, 10-22, P09–P11] (pushback during the grilling: the existing tests were written by the same agents that wrote the code) "Q2. 그냥 새로 작성하는게 오히려 더 낫지 않나라는 생각을 했었거든, 기존 테스트들은 각 에이전트가 코드를 구현하면서 같이 쓴 테스트잖아. 그럼 애초에 이것들이 만들어질 때 coupled oracle이 있던거 아니야? (a)의 방향성이 더 나은 이유가 있어? 구체적으로 알려줘봐"
- [김태현, 10-22, P09–P11] (paused the grilling to settle the UI test approach first) "일단 그 UI test를 어떻게 할지 먼저 확정을 하자. 꼭 maestro일 필요는 없거든? 일단 지금 방식에서 개선이 이루어져야 하는건 맞는거지? 그 부분만 grill을 다시해봐"
- [김태현, 10-22, P09–P11] (cut the parts that the grilling had inflated) "너가 제안한 지금 단계에 필요 없는데 들어간 것에서, branch protection rule에 관한건 다른 사람이 수정할 거니 놔두고, 나머지는 전부 너가 제안한 대로 가자. 미뤘다고 어디 기록할 필요는 없고, 필요없다고 판단한 지금 항목들 다 빼자."
- [김태현, 10-22, P09–P11] "/to-tickets .scratch/iteration-2/P09-unit-tests/spec.md .scratch/iteration-2/P10-integration-tests/spec.md .scratch/iteration-2/P11-e2e-tests/spec.md

  to-tickets이 끝나면 커밋은 spec과 같은 브랜치에 커밋하고, PR도 2.0/Main으로 올려줘. rename은 (b)로 하자. 담당자는 정하지 않아도 돼,"

## Implementation and design

**P04-05 Dev Server**

- [김태현, 10-18, [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82)] (applied review items 1–3 on #82 with a subagent in the same session) "ok 그냥 여기서 서브에이전트로 바로 돌리자, 모델은 이 세션의 모델을 상속하면 되고, 말한것처럼 1-3을 하면 되고, PR 본문도 고쳐야 하면 고치고, 푸시까지 하면 돼."

**P07 AI chat**

- [함재현, 10-19, [#106]] "… 흔들림은 티켓에 "/diagnosing-bugs로 폰에서 먼저 확인"이라고 적혀 있지만 그 단계는 건너뛰어. 대신 원인이 무엇이든 루프가 생길 수 없는 구조로 고쳐: … 새 라이브러리(react-native-keyboard-controller 등)는 설치하지 마. … 나는 다 끝난 뒤에 직접 빌드해서 폰으로 확인할 거야. 세션 중에 폰 확인을 요청하지 마."

**P13 Timetable OCR**

- [안진영, 10-22, [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)] (three messages in a row; the second and third were added while the agent worked, and turned the fix into an inventory and a plan PR first)
  "자 우리도 fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자 일단. 그거때문에 아예 틀리는 경우가 있는거같아, 아님 할수있는데 거절하는경우도 있는거같아서. 그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐"
  "그리고 다크모드는 [Image] 못읽는거같아 너무 특정케이스에 대해서 rule based로 하면안될듯?"
  "그리고 일단 어떻게 고쳐야할지 계획나오면 pr올려"

**P09–P11 Tests**

- [김태현, 10-23, P09–P11] (an idea for later, not a task) "근데 이건 그냥 추가적인 얘기인데(작업을 하자는건 아니야), 지금 naming 한 파일들. 코드베이스에서 보기에 좀 안이쁘거든? 너무 그냥 규칙 없이 나열이라 해야하나, 뭔가 디렉토리를 test 종류별로 나눠서 담아주거나 깔끔하게 정리하는 방법이 있으려나?"

## Testing and verification

**P03 Build and test workflow**

- [김태현, 10-17, P03] (set the goal of P03 against the Testing Documentation guideline) "@"Week7/4 - Testing Documentation Guidelines.pdf"
  이건 우리가 작성해야 하는 testing document의 가이드라인이야, 내가 P3에서 하려는 task는 위에 보낸 두 강의자료를 참고하고, 이 가이드라인이 요구하는 흐름에 맞게 우리 프로젝트를 이끌어나가도록 하는게 목표야, 그러기 위해서 지금 우리 코드베이스의 test관련 요소들이 지금 어떤 상태인지, 어떻게 바뀌어야 하는지를 알아야 해. 이 세션에서 대화를 통해 내가 P3의 스펙을 만들고 티켓화해서 작업을 시작하기 전에 해야 할것들, 알아야할 것들을 명확히 하려고 해. 나를 그릴링해도 좋아. 일단 개요를 한번 잡아봐"

**Sub Quest test fix**

- [김태현, 10-17, [#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79)] (asked for a review only, before any change) "근데 날짜 하드코딩된거 수정한거, 저렇게 수정하는게 맞는 방식이야? 전체 테스트 코드에 영향 안주게 가능하면 날짜 변경은 test case specific 하게 했으면 좋겠네. 그냥 리뷰만 한번 해봐 일단"

**P09–P11 Tests**

- [김태현, 10-22, P09–P11] (implemented all 16 test tickets in one run) "/implement-spec .scratch/iteration-2/P09-unit-tests/spec.md .scratch/iteration-2/P10-integration-tests/spec.md .scratch/iteration-2/P11-e2e-tests/spec.md

  - 세 spec의 티켓 16개를 하나의 task graph로 본다. Blocked by에 P09/P10/P11을 넘나드는 의존이 있다. P09-11(공식 측정)은 ready-for-human이라 이번 실행에서 뺀다.
  - integration branch는 2.0/P09-11-tests로 한다. #123이 2.0/Main에 merge돼 있으면 2.0/Main에서, 아니면 2.0/P09-11-spec에서 딴다.
  - PR은 2.0/Main으로 가는 draft 하나로 올리고, 본문은 .github/pull_request_template.md의 TL;DR 템플릿으로 쓴다. ready로 바꾸기 전에 2.0/Main을 merge하고, 그사이 들어온 테스트 파일(P20 PR 등) 중 옛 이름인 것은 ADR 0007 규칙대로 rename한다.
  - 시작하기 전에 Maestro CLI 2.11.0 설치와 Playwright Chromium 설치(P11-02가 고정한 playwright 버전으로)를 허락한다. JDK 17은 /opt/homebrew/opt/openjdk@17을 쓴다. 에뮬레이터 Medium_Phone(API 36 arm64)은 P11-03을 시작할 때 부팅한다.
  - implementer subagent는 karpathy-guidelines 스킬을 먼저 읽고 tdd로 구현한다. 티켓을 끝내면 그 티켓의 ## Comments에 Agent usage를 기록한다.
  - implementer는 동시에 최대 3개까지 돌린다. mobile Jest 전체 실행, flow-tests 스택, Gradle 빌드와 에뮬레이터는 서로 겹치지 않게 한다. flow-tests 스택은 한 번에 하나만 띄운다(Compose project 이름이 같다). 부하 때문에 timeout이 나면 2개로 줄인다.
  - 개발 중에는 테스트 파일 단위로 돌리고, 패키지 전체 테스트는 티켓 끝에 한 번만 돌린다."
- [김태현, 10-23, P09–P11] (the official measurement; the results stayed out of the repo and went to the Testing Documentation writer) "응 공식측정을 티켓대로 전부 돌리고, 결과는 어디 다른 곳에 쓰지 말고 내가 직접 testing doc을 쓰는 사람에게 전달해줄 수 있도록 가이드라인에 그대로 사용할 수 있는 데이터들을 .md로 정리해서 이 세션에 파일로 보내줘."

**P20 Usage fixes**

- [함재현, 10-23, P20] (checking all six P20 tickets on the phone at once; the last message came after the fix for #125's review, which made presses at the left edge work over an open panel or sheet)
  "이제 p20 구현은 다 되었으니 폰으로 확인할 일만 남았음. 이거 빌드 다시 해야됨? …"
  "그럼 안드로이드 폰에서 쓴다 치고 도커로 해보자. usb 연결해야됨? 내가 해야하는거 알려줘"
  "싹다 잘 됨. 티켓에 정리해줘. 도커랑 메트로 다 끄고, env도 다시 정리해"
  …
  "오 잘 되는 것 같은데, 네가 한 번 더 해볼래?"

## Build, deployment and infrastructure

**P04-05 Dev Server**

- [김태현, 10-17, P04-05] (the question that led to pull-based deployment) "이거 지금 학교 IP로 밖에 접근이 안되잖아, 학교에 가지 않고도 작업을 이어갈 수 있으려면 어느단계까지 해야하지? 한번 배포 세팅해놓고 github 메인 브랜치에 새로 커밋이 업데이트되면 자동으로 pull해서 version change가 자동으로 서버에서 이루어지도록 할 수 있나? 우리가 수동으로 직접 접속해서 안댕겨줘도"
- [김태현, 10-17, [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82)] (implemented tickets 01–05 in one run; cut here) "/implement-spec .scratch/iteration-2/P04-05-dev-deploy/spec.md

  목표: 이 스펙의 코드 티켓 01~05를 한 번에 전부 구현해 통합 브랜치 하나와 2.0/Main으로 가는 PR 하나로 끝낸다. 중간에 나에게 질문하지 말고 스펙과 티켓 안에서 판단해 진행하고, 가정한 것은 PR 본문에 적어라.

  시작 전 준비:
  - `git fetch origin`. 통합 브랜치 `2.0/P04-05-dev-deploy`를 `origin/2.0/P04-05-spec`에서 만든다. 스펙과 티켓 파일이 거기 있다(PR #78, 아직 2.0/Main에 머지 전).
  - `brew install bats-core shellcheck` (둘 다 없음). flow-tests에는 Docker Desktop이 필요하다. 떠 있지 않으면 `open -a Docker`로 띄우고 준비될 때까지 기다린다.

  범위:
  - 티켓 01~05만. 06~08은 ready-for-human이라 건드리지 않고, 서버에 ssh하지 않는다.
  - Blocked by를 지켜라: 02는 01 뒤, 05는 02·03·04 뒤. 03과 04는 병렬이고 각 티켓의 "Shared contract" 블록이 서로를 맞추는 계약이다. 계약과 스펙이 어긋나 보이면 티켓의 계약을 따르고 PR 본문에 적어라.
  - flow-tests는 Compose 프로젝트 이름이 하나라서 두 워크트리에서 동시에 돌리면 충돌한다. 01→02는 직렬이고, 그 밖에 flow-tests를 돌릴 때는 한 번에 한 곳에서만. event 플로우("two students matched for an event...")는 알려진 경합으로 가끔 실패한다. 그 테스트만 실패하면 한 번 재실행하고, 두 번째도 실패할 때만 문제로 다룬다.

  구현 서브에이전트마다:
  - 세션의 모델과 effort를 상속한다. 더 싼 모델이나 낮은 effort를 지정하지 않는다.
  …"
- [김태현, 10-17, P04-05] (deploying to the server before the merge) "1. 고쳐줘
  2. 이건 내가 알아서 할게
  3. 이제 직접 서버에 올려서 빌드시켜서 확인해보고싶은데, 머지를 당장 기다리고 싶진 않거든? 학교 IP안에서만 접근해야하는데 지금 시간이 별로 안남았기도 하고, 어차피 별 상관 없을 것 같아서. 가능한지 판단해봐"
- [김태현, 10-17, P04-05] (putting the APK on a GitHub release, with a check before posting) "ok 기존에 윤유상이 올린 pre-release랑 비슷한 방식으로 올려줘. 올리기 전에 어떻게 올리겠다고 확인한번만 받아"
- [김태현, 10-17, P04-05] (teammates outside the campus could not reach the server) "지금 서버에 접속이 안되거든? 학교에서 학교와이파이로 앱 로그인까진 됐는데, 뿌린 apk를 다운받은 외부에 있던 팀원들은 접속이 안돼, 80번 포트는 열려있고 우리 구현도 그렇게 되도록 만든거 아니야? 혹시 우리쪽에서 문제가 있는지 찾아볼 수 있나?"
- [김태현, 10-18, P04-05] (a read-only check: nothing may change or be left behind) "1단계를 해달라 하면 너 그냥 혼자 확인해볼 수 있어? 대신 작업이 끝났을때 지금 상태에서 아무것도 바뀌면 안되고, 아무것도 생겨있으면 안돼. PR같은게 올라가는건 당연히 아니겠고 ㅇㅇ"
- [김태현, 10-19, P04-05] (rebuilt the apps once the server was ready) "서버는 준비 다 끝났고 앱 빌드만 다시 해줘. ios 내 핸드폰 연결해놨으니까 이거 먼저 빌드해주고, 그다음에 apk도 빌드해서 폴더, github release 해줘"

**AWS**

- [김태현, 10-21, AWS] (the start of the move to AWS) "우리 서버를 AWS free tier 로 옮기려고 하거든? 일단 뭐 고쳐야하는건 제외하고 AWS 서비스를 써본적이 없어서 뭘 골라야 할지 모르는데 우리 스펙에 맞게 뭘 해야하는지 조사해서 알려줘."

## Documentation and communication

**Library reservation inquiry**

- [김태현, 10-22, Email] (a draft inquiry to the IT center about reserving library seats from the app) "우리 서비스에 한가지 기능을 추가하고 싶은데, 이게 가능하려면 서울대학교 정보화본부에 문의 메일을 작성해야 할 것 같아. 다음 사항들 고려 후 정보화본부에 넣을 수 있는 메일의 초안을 작성해줘.

  1. 관정도서관의 열람실, 그룹스터디룸 등 예약이 필요한 시스템을 우리 앱에서 통합해서 사용할 수 있게 하고 싶음
  2. 관련 API(자리정보, 예약, 반납/연장 등)라던가, 우리 코드 베이스, 그리고 정보화본부의 정책 등을 사전 조사 후 메일을 작성할 것
  3. 우리가 생각하고 있는 기능이 전부 가능하지는 않더라도 혹시 관련해서 도움 받을 수 있는 방안이 있는지 물어보는 뉘앙스를 줄 것
  4. 우리 팀원들 나머지 3명도 진행상황을 알 수 있도록 참조로 넣을것
  5. 우리 앱에서 해당 기능을 어떻게 이용할 수 있게 되는지 넣을 것. (현재 도서관 앱이 있는데 그걸 말고 우리 앱을 써야하는 차별점) 예를 들면 우리는 AI chat 기능으로 자연어로 바로 도서관 자리중 맘에 드는 자리, 시간만큼, 바로 예약할 수 있게 될거고, 그룹스터디룸의 경우도 AI가 학번을 모아서 예약하는 시간을 단축시키고 편의성을 증진할 수 있는게 일단 내가 떠오르는 우리 앱의 차별점이야"
- [김태현, 10-22, Email] (checked where the AI got the address from) "학술정보 시스템 운영은 메일 어디서 가져온건지 소스 알려줘, 그리고 왜 참조에 넣어 받는 사람에 넣으면 안돼?"

**Wiki**

- [함재현, 10-23, Wiki] (gathering this page's own entries from the sessions; nothing was posted until reviewed) "프로젝트 깃허브 위키에 있는 prompt log 문서 양식 확인해보고, 안진영이 이미 쓴 예시들 양식 읽어봐. 그러고 각각의 카테고리에 대해 내 세션에서 찾을 만한 프롬프트들 다 뒤져봐. '생략'이나 '...' 등이 필요하면 적당히 넣어서 분량 조절하고. 깃허브에 올리지 말고, 나에게 (카테고리) - (내 프롬프트) 이런 식으로 뭐 넣으면 좋을지 검토해서 말해"

## Planning, meetings and presentations

**Midterm presentation**

- [김태현, 10-19, Slides] (review of the architecture slide) "[Google 문서 링크]

  이거 architecture 슬라이드 리뷰해봐, 사실 관계가 맞는지, 개선할 부분이 있는지"
- [김태현, 10-19, Slides] (the slide 5 changes, written by hand) "slide 5: architecture
  Postgres 를 main-server 밖으로 빼고, 두개의 DB(main, match) 표시, min, match server 각각에서 Postgres로의 화살표 추가
  External에 Google sign-in 말고도 카카오도보 API랑 snuco, snudorm, vet, [www.snu.ac.kr](https://www.snu.ac.kr), 셔틀은 busin.co.kr  소스들 추가
  Redis의 역할에 live positions 추가

  이정도로 5번 슬라이드 수정하는 방향은 어때? 다시 리뷰해봐"
- [김태현, 10-21, Slides] (slide 6: what Iteration 2 changes in the documents) "템플릿 문구가 이번주 req&spec, design documents 업데이트를 나열하라는건데 우리가 해당 문서 업데이트는 아직 없거든? 그니까 iter2 에 이런걸 구현했고 이런 내용으로 업데이트가 될 것 같다, 이런식으로 갈 것 같아, 내 말은 4. 맨 아래 한 줄 이게 없어도 된다는거야, 나머지 1,2,3은 좋아 그대로 작성해줘. 설계 같은 경우 간단히 도식화를 이용해서 추가해도 좋아. 지금 코드베이스 참고해서 사실이 맞는지 확인하면서 작업해"
