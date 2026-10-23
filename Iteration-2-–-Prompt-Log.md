# SNU Now: Iteration 2 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-–-Iteration-2).

Prompts sent to Claude Code during Iteration 2 (2026-10-10 ~ 2026-10-23), quoted verbatim, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

## Spec, scoping and working rules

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
- [함재현, 10-17, P07] (setting up the spec)
  ".scratch 아래 Iteration-2 디렉토리 만들고 그 안에 P07-Ai-activity-chat 디렉토리 만들어. 거기서 spec 만들고 티켓 쪼갤 거임"
  "/ask-matt 처음 스펙 만들 때 '/'grilling 하면 되나?"
- [함재현, 10-17, P07] (the `/grill-with-docs` that started the P07 spec; cut here) "/grill-with-docs 현재 앱에는 여러 가지 기능들이 있는데, 메뉴/셔틀위치/식당/공부공간(아직 구현안됨) 등을 파악하는 util 기능들과, … 이번 P07에서는 현재 메인 화면 하단 바 바로 위에 있는 검색창을 눌렀을 때 ai와의 챗을 할 수 있는 ui 화면 및 기능을 추가하고자 함. … 궁극적인 목표는 위와 같고, 이 p07에서는 그걸 위한 langchain? langgraph? 이런 툴들과 파티/행사와 같은 특정 task에서 조건이 필요한(예를 들면 파티를 만들 때 비공개로 만들어라, 친구 누구를 태그해라, 관련 행사로 어떤 걸 집어넣어라 등이나 ~~한 파티/행사 찾아줘 등) 부분들에서 인간의 Prompt로부터 필요한 내용을 파싱하고, 정제된 데이터로 넘기고, 따라서 정확도를 높일 수 있는 툴들을 같이 설계하고 싶어."
- [함재현, 10-17, P07] (answers to the grilling, four rounds; cut here)
  "1. ㅇㅇ quest가 맞음. 활성 파티에 관한 내용은 아님. … 3. zod, dto 스키마가 뭔지 모르겠어. 3가지 선택지의 장단점을 알려주고, 거기에서 결정해야 할 추가 질문들이 있으면 내게 질문해. 4. 도구 호출이 안정적인 호스팅 API의 작은 모델이 무슨 소리? 5. b를 의도로 구상했음. … 8. 앱 화면에서는 파티를 만들 때 '관련 행사' 탭이 있고 그거 누르면 행사 리스트가 쫙 뜨는데, 추가로 만들어야 하는 거라고? …"
  "… 13. 오픈라우터로 주고 100$야. 추가 충전은 안 해준다고 함 수업에서 제공해주는 거야. … 18. 결국 ai 기능에 대한 metric을 만들 것이냐는 문제인가? 그거라면 다른 p에서 할 거긴 함 19. ㄴㄴ 아직 두지마. 나중에 하려하면 두는 거는 간단한가?"
  "… 22. assistant, 존댓말 (해요체) 23. 첨부된 사진 확인, wireframe은 claude artifact 링크 (artifact link) 이거인데 작동하는 거 확인할 수 있나? 24. ㅇㅇ 날짜 (오늘이 맞는지 확인, 프롬프트에서 내일 메뉴 물어보면 내일꺼가 있는지 확인 등)나 다른 조건에 대해 맞는 데이터만 참고하고 없으면 없다고 못박는 쪽으로 도구를 잘 쥐어줘. …"
  "… 30. 파티 만들기 같은 기능은 네가 말한 대로 제목, 공개/비공개, Board, 언제, 어디서, 관련 행사, 초대할 친구, 정원 정도를 줄로 보여주어 만들기, 수정할 수 있도록 하고, … 31. b로 하고, 새 대화를 시작하는 버튼을 두면 좋을 듯. 새 대화를 시작하게 되면 그 이전 대화에 대한 정보를 그냥 폐기하는 식을 생각하는데 어때? …"
- [함재현, 10-17, P07] (pushing back on the agent's no-framework decision)
  "일단 할 수 있는 일 : 여기서 행사와 모집 중 quest를 찾는다 이 부분 << quest를 찾는 거 맞는데, 행사를 찾아줘 하면 행사와 관련된 quest를 찾는 게 아니라 내가 원하는 류의 행사가 있는지를 찾는 것도 지원해줘야 된다? … 마지막 질문 두 가지에서 2번이 계속 걸리는데, langchain, langgraph와 같은 프레임워크가 없어도 충분함? 왜 없애자는 결정을 했었는지 복기해서 상세하게 그 근거를 제시하고 설명 및 설득해봐 나를."
  "걸리는 부분 하나 더 있는데, 나중에 구현할 ai 기능들이 이 프레임워크 선택에 발목을 잡지 않을까 하는 문제가 있을 수도 있을 것 같아서. … 3. 친구들 사이의 비대면 파티 확정 … 서로 개인정보 (시간표, 언제는 개인 일정이 있다는 직접 입력한 조건 등) leakage 없이 에이전트끼리 협상해서 약속 스케쥴을 잡아주는 그런 느낌의 기능을 생각하고 있음. … 그리고 가장 중요한 거 이 작업은 프레임워크 결정에 있어 중요한 태스크들임?"
- [함재현, 10-17, P07] "그래 3번 관련된 내용은 p07 스펙 정리 파일에 남겨주고, … 각 기능에 있어 prompt로부터 ai가 쓰기 좋은 정제된 형태의 데이터로 정리하는 tool을 구상하는 걸 정교하고 중요하게 구현하는 claude가 생각할 수 있도록 스펙을 적어줬으면 좋겠음. 그리고 glossary의 meetup 개념은 없앨 예정이고, '파티-비공개-친구 태그' 형식으로 남을 예정임. … P07에선 glossary를 정리하거나 meetup 입구는 파티-비공개로 돌리는 그런 작업을 하지 않을 예정이니 그냥 알고만 있어."
- [함재현, 10-17, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)]
  "/ask-matt 지금 이 상황에서 바로 프롬프트에 별도 추가 말 없이 '/'to-spec만 치면됨?"
  "/to-spec"
  "/to-tickets"
  "일단 pr을 올려줘. p07 스펙 올렸으니까. pr 템플릿은 아마 프로젝트 디렉토리 또는 깃허브에 있을 거야."
- [함재현, 10-17, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)] (decisions on 안진영's review of the spec) "그대로 받아들일 것, 일부만 동의까진 오케이 그대로 진행시켜. 결정이 필요한 것 관련해서 1. p07-05, 06, 08은 그 뒤에 두도록 할게. 2. 그래 제한 두도록 하자. 미루지 않을게. 3. 동의함. 4. ㅇㅇ 하면서 그렇게 할 수 있게 클로드가 인지만 할 수 있게 티켓에 적어놔. 이 부분들 반영해서 티켓 수정하고, pr#80에 새로운 커밋으로 올려봐"
- [안진영, 10-17, [#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)] (the `/grill-me` that started the P06 spec for Iteration 2) "이제 iteration2 의 p6 Improve meetup and party quest UI를 해야해. 혹시 스펙과 그동안의 코드변경점, 지난 pr과 merge를 다 확인했니? 코드 상태를 이해했다면 p6에 대한 스펙을 만들어보자. 이는 지금 구현되어있지 않은 party (이제 meetup은 없고 party 공개/비공개만 있음) /grill-me write a spec for p6"
- [안진영, 10-17, [#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)] (answers to the P06 grilling, over six messages; the first answer was sent twice, and this is the complete one)
  "1. 밋업 생성 입구가 지금 두 곳 있는데 그걸 파티-비공개 란 + 친구 이미 태그된 상태 창 만들어지게 돌리고 밋업은 없애면 될듯. 즉, 기존 밋업을 비공개 파티가 이어받는 것임.
  2. 1번 답 참고.
  3. 파티 탭과 지금 구현자체를 와이어프레임에 맞춰야함
  4. 와이어프레임에 있는 https://claude.ai/artifact/136sh65V4Trkv5KBM78Vgr 거만 일단 맞춰봐 확인해보고 필요하다고 보이는 기능을 다시 추려줘 임의로 추가하거나 빼지말고
  5. 시트는 그대로. 저 스케줄표에 너무 연연할필요는 없음.

  내 질문 : 1. 퀘스트도 구현해야함. 지금 코드가 혹시 퀘스트의 경우 backend와 integrate되어있나? 2. 지금 party기능은 구현된것이 뭐가 있음? 그리고 backend와 연결까지 완성된 기능은 뭐가있지?"
  "1. 지금 와이어프레임 보면 meetup자체가 없지않나?"
  "1. mock으로 구현하고 마지막 티켓에 api필요한거 정리해줘.
  2. 질문이해를 못했음.
  3. 활성화가 정확히 뭐지? 위치공유말하는거면 그건 누구나 키코 끌 수 있게 하자.
  4. 이미 있는 meetup 데이터는 그냥 지우면 되는거아냐? 데모 시드를 다시 만드는일을 유상이한테 왜 부탁해?
  5.넣어"
  "그래 너가 권한대로 하자. 그릴링 남았니?"
  "1. a로 해
  2.지금 서버에 맞춰. 그냥 1~8명으로 해 그럼.
  3. 맞아"
  "지우는거 일단 주석처리해둬 아예 지우지말고. 오케이 이렇게 스펙을 작성해보렴"
- [안진영, 10-17, [#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)]
  "/to-tickets make tickets for p06"
  "그대로 진행해 하고 pr넣어봐"
- [안진영, 10-17, [#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)] (after 함재현's review of the P06 spec, accepting the agent's recommendations; lightly edited) "권장대로 고치고 리뷰에 답글 달아 줘."
- [함재현, 10-18] (rules for reviewing 안진영's PRs; the second message, 13 minutes later, allowed merging)
  "내가 따로 요청하기 전까지 백그라운드에서 돌다가 안진영이 올리는 pr 생기면 그거 자동으로 읽고 지금과 같은 방식으로 코멘트 남겨. 그리고 그 코멘트를 읽은 상대방이 새로 커밋하면 또 남기고. 머지하는 데 큰 무리가 없다 싶으면 더 이상 남기지 말고, approve나 merge는 절대 직접 하지 마. comment의 경우 'mock data가 나중에 real data로 백엔드 서버랑 연결됐을 때 처리되는 구조'라면 그 부분에 대해서는 클레임 하지 마."
  "수정할게. COmment 와 상대 수정 커밋 오가다가 merge에 문제 없으면 그냥 APPROve 및 머지 해줘. 다시 말하지만 안진영이 올린 pr만이야"
- [함재현, 10-18] (after noticing the loop posted no suggestions) "리뷰하고 코멘트는 계속 달고 있는 거지? 최근에 안 달고 있길래" → "제안 사항은 달지 않는 건가" → "앞으로는 제안도 달아줘. 마찬가지로 mock 관련 문제면 달지 말고"
- [안진영, 10-18, P13] (a `/grill-me` with a baseline plan and reference screenshots; the plan's table is cut here) "/grill-me 그 와중에 우린 p13 구현을 해보자. p13은 timetable ocr이고 지금 우리 앱에서 시간표올리는곳에서 시간표 사진만 올려도 자동으로 정보를 추출해서 (ocr) 시간표 칸에 적용되고, 앞으로 우리 퀘스트 등에도 반영되도록하는거야. 기본적인 ocr은 일단 on device로 구현해보자. 다음 plan을 baseline으로 삼고 너가 수정하거나 다르게 구현하고싶은 부분이 있다면 그렇게 해도 좋아. 사진은 다음 레퍼런스를 참고해서 만들고, 실제로 돌려보며 정확도도 분석해. 사진 : "C:\Users\andy0808opp\Downloads\KakaoTalk_20261018_010503540_01.zip"

  계획 : 1. 보여준 4장에서 실제로 달라지는 것
  차이 / 예시 (첨부 사진) / 대응
  시간 라벨 형식 / SNUTT: 9…23 (24h) / 에브리타임: 9,10,11,12,1,2…8 (오전·오후 표시 없음) / 라벨 순서로 12h 펼치기 (아래 §2)
  시작 시각·세로 배율 / 9시부터 시작하지만 한 시간당 픽셀 수가 사진마다 다름 / 매 이미지마다 직선 피팅
  열 개수 / 월–금, 또는 월–토(3번째 사진) / 요일 헤더 OCR로 열 위치 결정
  …"
- [안진영, 10-18, [#88](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/88)] (answers to the P13 grilling, then `/to-tickets`)
  "언급안한 질문은 추천대로 진행.
  3. 일단 내가 준 4장의 사진에서만 제대로 됬는지 확인해. 이후에 iter 3때 본격적으로 데이터 많이 만들어서 정확도 실험해볼거니까. 합성사진은 아직 만들지마.
  4. b . 그냥 사진 올리는 순간 새롭게 시간표 만드는거야. 대신 드롭다운으로 구현해서 시간표 여러버전으로 저장할수있게 해두고, 새로운 시간표가 생성되고 이전건 저장되는거지. 와이어프레임 동작을 참고해. (방금수정함)"
  "6. 일단 a처럼 하되 만약 ocr이 제대로 안되거나 짤려서 302 - ... 이런식으로 되든 아예 표시가 안되있는 스케줄도 있어서 신뢰도가 낮은 녀석들은 아예 매칭안시켜두는 파이프라인도 추가해.
  8. p06-1때 서버부분을 어떤부분을 만들었지? 우리 항상 backend에서 만들어줘야할게 있으면 그냥 document로 남겨줘 필요한 api의 명세를 자세하게 해서. 그냥 한번에 전달하게"
  "13은 a로 하고 스펙 작성해."
  "불확실한 강의에는 확인 필요가 아니라 그냥 불확실한 정보를 넣지말아버려. 아 그리고 너가 말한대로 서버에는 시간표 한개만 올리고 나머지를 로컬에서 보관하면 지금 api도 추가할거없는거아냐? 그럼 추가로 명세할게없는데"
  "잘린이름은 그대로 잘린대로 넣으면돼. /to-tickets make tickets for p13 and pull request"
- [함재현, 10-20] (whether quick fixes need a spec)
  "/ask-matt usage fix같은 task의 경우 한 번에 모아서 스펙 만들고 티켓을 생성하기보단, 그때그때 급한 수정사항을 반영해야 하는 경우가 많음. 만약 이런 경우 '스펙 작성- 티켓 생성' -> 수정사항 생기면 '스펙 변경 - 추가 티켓 생성' 등의 흐름으로 가는 게 매트포콕 스킬 의도상 타당함? 아니면 그냥 스펙 없이 각각의 태스크를 티켓으로만 정리해서 그때그때 티켓을 만드는 일도 가능? …"
  "/ask-matt 그러면 triage 명령어는 티켓을 생성하는 게 아님? 티켓의 포맷을 따른 형식의 파일(acceptance criteria 및 agent hours, token usage 기록 등)이 있으면 하는데"
- [함재현, 10-21] (an AI chat improvement plan, later moved to Iteration 3)
  "p07의 구현 내용을 바탕으로 현재 ai-chat 실행 흐름 구조를 파악해. 그리고 주어진 파일은 수정할 방향이야. 파일 내용을 바탕으로 소수의 티켓을 만들어서 각각 구현하게 할 거야. 파일을 읽어보고, 3개 이하의 티켓으로 쪼갤 만한지 검토해봐. 또한 파일 내용에서 제안하고 싶은 수정 사항이 있다면 제시해."
  "프롬프트 입력하기 전에 3-5 방식과 이전 방식 비교해서 나한테 설명해주고, arxiv 인용은 안 해도 되게 plan을 바꿔."
  "난 2) 바꾼 3-5 (구조화 입력): 해석은 LLM, 계산은 서버가 나눠 맡습니다. 이거로 가고 싶은데? 그리고 '다음주'의 표현은 월이 시작, 일이 마지막인 기준으로 계산하고 (즉 일요일에 다음주 화요일이라 하면 모레), 대신 네가 말한 대로 대답에 대답을 명시해서 사람이 확인할 수 있게 할 거야. 이거 바탕으로 plan 고쳐줘"
- [안진영, 10-21, P19] (asked before the P19 grilling) "우리 ai assistant 가 llm 호출하고 턴 제한 걸리는 그 로직이 프론트에 있음 백엔드에 있음?"
- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] (the `/grill-me` that started the P19 spec; the pasted plan is cut here)
  "p19는 우리가 구현한 ai assistant 의 agentic performance를 측정하는 벤치마크를 구현할거야. /grill-me

  [pasted: 평가 하네스 만들기 (P19 evaluation harness plan), ~135 lines]"
- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] (answers to the P19 grilling)
  "언급하지 않은 문항은 추천대로 진행해.
  5. 키는 그냥 우리 key를쓸거야. 지금쓰고있는 key.
  6. 일관성은 전체 문항에 대해서 3번씩 돌리진 말고, 전반적으로는 instruction following, 제대로 tool call하는지 이런거 위주로 보고 특정 셋(5개정도)에 대해서 3번정도 돌려서 반복 강건성을 확인하는식으로 하자.
  9. 너가 말해준 예시에선 "다시 물어보기" 가 정답인거고, 가령 할수없는걸 요구하면 거절하는게 정답인거지. 당연히 이런것들도 testcase에 들어가야해.
  11. 분업은 신경쓰지마"
  "15. ai chat improvement가 뭐지? 내가 준 스펙에있는내용인가?
  19. 그 설계 자체는 괜찮은데 너무 다양한 경우의 수로 분화할 수 있는 decision tree면 멀티턴에서 채점하기 곤란할수도있겠네, 이런 경우가 있을까? 우리 지금 구현된 ai assistant 코드를 잘 보고 생각한 뒤 답해.
  20. prompt injection/보안이슈는 따로 다룰거야. 넣지말고, agentic performance만 체크하는 벤치마크면 돼. 개수는 50개정도만 하고 하나의 티켓에서 문항구성 티켓을 넣고 거기서 50여개의 테스트케이스를 한번의 pr로 전부 리뷰하도록 해줘.
  22. 일반적인 이런 ai assistant는 어떻게 쓰는게 좋지? research에서 공유된 연구같은게 있나? 찾아보고 알려줘 이건"
  "ai chat improvement 는 "C:\Users\andy0808opp\Downloads\ai chat improvement.md" 여기서 확인할 수 있어. 다만 이는 차후에 업데이트할 방향이라 확인은 하되 지금 ai assistant 구현된것에 맞추어서 metric을 만들면돼. 만약 ai chat improvement 방향대로 했을때 우리 metric을 완전히 바꿔야한다면 알려줘. 나중에 ai chat improvement로 바꿔도 minor revision만 하면 우리 metric그대로 쓸수있어야해"
  "19는 내가 질문을 제대로 이해못했어 예시를 들어서 설명해줘. 기본 temperature가 몇이지? 난 0.1근처를 생각하긴했는데"
  "전부 추천대로 하고 스펙 작성해."
- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] (`/to-tickets`, then splitting the tickets into runner, scorer and dataset)
  "/to-tickets p-19"
  "7번은 우리가 알아서 실험해볼테니까 다만 우리가 run eval 커맨드할때 temperature같은 hyperparmeter 다르게 넣어서 실험편하게 할수있도록만 구현해야함만 명시해. 2번도 빼 일단. 근데 생각해보니까 실행기, 채점기, 채점 데이터셋 이런식으로 티켓 나누는게 낫지않아?"
  "응 pr 올려"
- [안진영, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] (agreeing to split the P19 tickets into runner, scorer and dataset, and to keep temperature as an option of the harness only) "그렇게 해보자"
- [윤유상, 10-21, A01] (the `/grill-with-docs` that started the A01 spec, and the answers to its first six questions)
  "/grill-with-docs 현재 서비스를 AWS kubernetes로 올리려고 생각중이야. 4명이서 할거고, 두명만 200달러만치의 자금이 존재해. Terraform을 이용해서 관리를 할거야. 그 외에도 lens라던가 kubectx, kubectl 등 해야 할 작업이 있을 것이라고 생각이 들어. 함께 정리를 해서 AWS 배포 CI/CD를 구축해보자. AWS ECR을 포함한 CI/CD 파이프라인 구축이 목표야."
  "Q1. AWS는 하나의 서버만 올리고 싶어.(Dev/Prod 구분 없이). 학교 서버는 그대로 두어도 돼. AWS에 올리는 것을 PROD처럼 생각하자. commit tag 기반으로 할거야.

  Q2.  AWS 신규 계정 크레딧(가입 시 $100, 활동 보상으로 최대 $100 추가)이 맞아. 그 뒤에는 카드로 결제할 생각은 하고 있어.

  Q3. 나중에 깃헙 레포 어드민 권한을 받을 서야. (a)로 하자.

  Q4. (a)

  Q5. (a)

  Q6. 우선은 초대 링크 기능은 drop할거야. 그러면 어떻게 해야하지?"
- [윤유상, 10-21, A01] (answers on availability zones, the database and the load balancer)
  "Q7 (a) 그런데 AZ를 세곳까지 나눠야 하나 고민이 되기는 해."
  "1번으로 하면 될 것 같아. 그러면 우리는 subnet 두 개를 사용하는 것으로 생각하면 되나? Q8부터 순차적으로 질의하고 답변을 진행하자."
  "(a) RDS를 사용할건데, 배포 때 스냅샷을 찍는 등 오버 엔지니어링 및 대학교 수업 수준에서 과도한 것은 넣고 싶지 않아."
  "ALB가 최신 아닌가? 쓰고 싶어. 그리고 AWS를 사용하면 Caddy는 제거할 것으로 기대하고 있어."
- [윤유상, 10-21, A01] (answers on Release tags, cost, and access to the admin site; then the ADR and the spec)
  "tag 형식은 snunow 랑 날짜랑 해당 날짜에서 몇번째 배포인지 등을 적절히 조합하는 식으로 하고 싶어."
  "snunow-26.11.10-1 이런식으로 할까? 일반적으로 회사에서 어떤식으로 하지?"
  "근데 redis 비용은 고려하고 있니?"
  "아예 사이트 접근 자체를 특정 사람만으로 한정하고 싶어. 가능해?"
  "(b)를 하고 싶어. 너무 번거롭지 않았으면 좋겠어. 그런데 어떤 계정만 통과시킬지는 어떻게 알지? CloudFlare 같은 것을 도입해야 하나?"
  "Q15. 나랑 김태현이 같이 하는 것으로 할거야. 김태현의 계정이 A 계정이 될거야.

  그런데 Cognito 관문을 세워도 어떻게 api.snunow.com으로 admin API를 호출할 수 있다는거지? 이거는 못 막아?"
  "노드는 t4g.small로 바꾸고, 궁금한 것은 현재는 AZ를 1개만 하고 나중에 2개로 확장하는 것이 간단한 작업인지 알고 싶어."
  "t4g.small을 반영한 정리로 확정할게. ADR 0006과 spec을 작성해줘."
- [김태현, 10-22, P09–P11] (started the P09–P11 grilling with the three testing lectures and the Testing Documentation guideline) "@"Week6/Week 6-2. Testing (Part 1) v1.1.pdf" @"Week7/Week 7-1. Testing (Part II).pdf" @"Week8/Week 8-1. Testing (Part III).pdf" @"Week7/4 - Testing Documentation Guidelines.pdf"
  /grill-with-docs  P9, P10, P11 task인 unit, integration, end-to-end test 작업을 시작할거야. 첨부한 Testing 1,2,3 pdf 파일은 교수님이 강의하신 수업 자료이고, testing document guideline pdf는 이번 iteration2가 끝날때 Wiki에 작성해야 하는 testing document에 대한 가이드라인이야.
  우리 코드베이스에 어느정도 testing 코드들이 이미 구현이 되어있는데, 이것들은 사실 .md 파일에 써 있는대로 AI가 알아서 만들어준거고, 이 자료들을 통해서 이번 task들을 통해 제대로 testing 파트를 구축하려고 해. 첨부한 자료들의 평가 기준에 부합하도록 작업을 하는게 목표야. grill을 하기전에 먼저 지금 로컬의 git 상태를 origin과 동일하게 맞춰놓고, 현 상태를 파악한 다음 시작해줘. 세개의 task들이 다른 task지만 큰 틀을 맞추기 위해서 같이 grill하는거고 작업 자체는 task 하나씩, 제일 먼저 unit test부터 시작할 예정이야."
- [김태현, 10-22, P09–P11] (pushback during the grilling: the existing tests were written by the same agents that wrote the code) "Q2. 그냥 새로 작성하는게 오히려 더 낫지 않나라는 생각을 했었거든, 기존 테스트들은 각 에이전트가 코드를 구현하면서 같이 쓴 테스트잖아. 그럼 애초에 이것들이 만들어질 때 coupled oracle이 있던거 아니야? (a)의 방향성이 더 나은 이유가 있어? 구체적으로 알려줘봐"
- [김태현, 10-22, P09–P11] (paused the grilling to settle the UI test approach first) "일단 그 UI test를 어떻게 할지 먼저 확정을 하자. 꼭 maestro일 필요는 없거든? 일단 지금 방식에서 개선이 이루어져야 하는건 맞는거지? 그 부분만 grill을 다시해봐"
- [김태현, 10-22, P09–P11] (cut the parts that the grilling had inflated) "너가 제안한 지금 단계에 필요 없는데 들어간 것에서, branch protection rule에 관한건 다른 사람이 수정할 거니 놔두고, 나머지는 전부 너가 제안한 대로 가자. 미뤘다고 어디 기록할 필요는 없고, 필요없다고 판단한 지금 항목들 다 빼자."
- [김태현, 10-22, P09–P11] "/to-tickets .scratch/iteration-2/P09-unit-tests/spec.md .scratch/iteration-2/P10-integration-tests/spec.md .scratch/iteration-2/P11-e2e-tests/spec.md

  to-tickets이 끝나면 커밋은 spec과 같은 브랜치에 커밋하고, PR도 2.0/Main으로 올려줘. rename은 (b)로 하자. 담당자는 정하지 않아도 돼,"
- [함재현, 10-22, P20] (the AI chat plan was put off to Iteration 3) "다음 이터레이션때 고칠게. plan.md는 그냥 내 snunow 폴더에 넣어놓고, p20-usage-fixes 디렉토리는 남겨놔."
- [함재현, 10-22, [#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)] (P20 as fixes from using the app; the 9 items are cut here)
  "p20 브랜치를 2.0/Main에서 새로 파. 그리고 P20-usage-fixes는 스펙을 작성하기보단 간단한 plan을 정리하고 그걸 바탕으로 티켓을 만든 후 implement 할 거야. 수정사항은 내가 다음 프롬프트부터 알려줄게"
  "아래는 수정해야 할 사항들이야. 각각의 수정사항들을 읽어보고, 현재 코드 상으로 실제로 있는 문제인지 확인한 후 각각 어떤 파일을 봐야하는지 검토해. 내가 말한 수정사항을 영어로 정리해 plan.md 파일을 p20 디렉토리 아래 생성해. 만약 애매하거나 헷갈리면 나한테 물어봐. 그런 후 ticket의 단위로 자르기 위해서 어떤 태스크들이 묶여 한 번에 작업하면 좋을지 판단하여 그것까지 plan.md에 작성해.
  1. ai chat 화면에서 가끔씩 스크롤이 멈춰서 x를 눌렀다 창을 다시 켜야 하는 경우가 있음. 원인 파악해봐
  2. 메인 지도화면에서 친구 버튼 눌러서 사이드 바 열면 전체, 공강, 위치 꺼짐 등의 status 분류 버튼이 있는데 그거 안드로이드에서는 바로 위의 검색 박스랑 딱붙어있음. …
  3. 같은 장소의 겹친 마커를 누를 수가 없음. … 비단 행사, 파티뿐 아니라 지도 위 장소에 마커로 뜰 수 있는 모든 경우들을 검토해야함.
  4. 현재 파티 탭 들어가면 찾기-모집중인파티에 현재 공개 파티들이 뜨는데, 그거 카드 클릭해도 아무런 인터렉션이 없음. …
  5. … 입력창이 있는 많은 곳들이 그러니 전수조사하고 입력창 화면도 키보드 올라오는 거 위로 올라가게 변경해야함.
  6. ai matching (행사 탭에서 진행할 수 있는) 관련된 부분들을 삭제해야함. …
  7. 내 정보-참여중인 파티 누르면 부드럽게 화면이 바뀌는 게 아닌 … 그냥 화면이 change됨. …
  8. '뒤로가기' 안드로이드 버튼이나 앱 화면 안의 뒤로가기 버튼을 누르지 않고도 내 휴대폰 화면 왼쪽 옆모서리에서부터 스와이프를 하게 되면 뒤로가기가 되도록 해줘
  9. 그리고 파티 탭에서 찾기-내파티-초대 이거를 스와이프로 옮겨다닐 수 있게 해줘. … 세부적인 수치는 구현하는 llm이 판단해야 할 듯."
- [함재현, 10-22, P20] (answer to the agent's question on how far to remove AI matching) "item 6 - ai matching 삭제는 완전히 hold. plan에 작성하지도 말 것."
- [함재현, 10-22, [#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)]
  "/ask-matt 지금 대화랑 plan 바탕으로 ticket짜고 싶음. 그리고 다른 p들의 티켓의 포맷처럼 what to build, acceptance criteria, agent usage 및 토큰 기록 등을 동일하게 기록 (더 있다면 다른 것도 양식 맞게)하도록 하게 하고 싶음."
  (the `/to-tickets` prompt below was written by `/ask-matt` and pasted) "/to-tickets .scratch/iteration-2/P20-usage-fixes/plan.md — break it into the 6 tickets in its Tickets table. Write them in the same format as .scratch/iteration-2/P07-ai-activity-chat/issues/09-chat-input-on-device.md: … `## Acceptance criteria` with checkboxes, including a Tests item and a "checked on an Android phone" item; and an empty `## Comments` … Do not mention AI matching."
  "06에서 지도 아닌 다른 탭에서 스와이프하면 지도로 가도록 하고 싶은데"
  "이거 pr 올려줘. 2.0/Main 타겟이고, pr 템플릿 맞춰서 pr 올려."
- [함재현, 10-22, [#116](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/116)] (after 안진영's review, which had already merged the PR)
  "올라온 코멘트 읽어보고 나에게 내용 요약해준 후 검토해봐."
  "이 Pr이 p20을 유지해야함. 나머지는 수정 수용할게. 근데 상대 쪽에서 그냥 머지시켜버렸는데, 상관없나?"
  "아 올리지마"
  "첫 티켓 구현 브랜치에 같이 넣자."
- [함재현, 10-22, P20] "/ask-matt 앞으로 티켓 6까지 할 동안 아마 이전 내용이 머지되는 일은 없을 거임. 그거 감안해서 브랜치를 어떻게 파면 좋을지(dependency가 있다면 머지 안 된 브랜치 기준으로 따서 수정 있으면 리베이스 하는 그런 느낌으로) 지정해주고, 티켓 3 프롬프트 짜줘. 그리고 이번에는 다 끝내면 pr 템플릿 맞춰서 2.0/Main 타겟으로 올리는 것까지 하라해."
- [안진영, 10-22, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] (after 함재현's review of the P19 spec) "둘 다 추천대로 가자. 그럼 수정한뒤에 pr수정해"
- [윤유상, 10-22, [#109](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/109)] (the spec PR; the agent had opened it without the repository's PR template, and then started the implementation session by itself)
  "admin site에 health랑 ready를 따로 만들어야 하지 않나? sign-in을 대체로 사용한다는 것은 이상하고 정확한 목정성에 맞게 사용하고 싶어. 그리고 궁금한게 lens 등은 무료야? 앞으로 어떻게 관리를 해야해?"
  "어차피 한번에 구현되었으면 하는데, 그냥 하나의 티켓으로 가능하려나? 아니면 일단 쪼개고 결정해?"
  "승인되었어. 내가 직접 머지할게. 그런데 PR template이 왜 우리의 레포지토리 template을 안따르지? 왜 그랬어?"
  "PR 109 본문을 레포지토리 템플릿을 따른 초안으로 바꿔줘."
  "CI가 오래걸리고 있어. approve를 받았으니 미리 구현을 시작하고 추후 리베이스 하자. 어떻게 새 세션에서 시작하면 돼?"
  "마음대로 시작하면 어떡해. Ultracode 쓰고 싶은데"
- [함재현, 10-23, P20] (merging stacked PRs)
  "이거 어떤 티켓은 한 티켓 위에서 브랜치 따서 했잖아, 그런 경우 pr 머지하게 되면 그냥 별 다른 할 거 없이 머지만 시켜도 괜찮음?"
  "브랜치가 관리가 깔끔해서 스쿼시 머지를 택한 거면, force push를 해야함?"
  "아 그러면 force push는 안 하는 걸로."

## Implementation and design

- [함재현, 10-17, [#84](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/84)] (P07-01; the resource rule was repeated in every later `/implement`)
  "p07 spec branch 원격은 지웟고, 2.0/Main에서 새로 p07-01로 브랜치 파줘. 거기서 첫 번째 티켓 구현할거임"
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/01-skeleton-chat-sheet-menus-and-small-talk.md 에이전트를 여러 개 돌리거나 테스트를 백그라운드에서 여러 개를 동시에 돌릴 때 cpu, ram 등 이 기기의 resource 사용량이 지나치게 올라가지 않도록 할 것. 동시에 작업하는 것은 3개 이하로 둬."
- [안진영, 10-17, [#83](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/83), [#89](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/89), [#85](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/85)] (planning P06 tickets in parallel)
  "머지되면 동시에 할수있는 티켓들에 대해 생각해보자 먼저. 어떤순서로 동시에 작업하면좋을까?"
  "1단계 01, 02, 07 동시에 시작해"
- [김태현, 10-18, [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82)] (applied review items 1–3 on #82 with a subagent in the same session) "ok 그냥 여기서 서브에이전트로 바로 돌리자, 모델은 이 세션의 모델을 상속하면 되고, 말한것처럼 1-3을 하면 되고, PR 본문도 고쳐야 하면 고치고, 푸시까지 하면 돼."
- [함재현, 10-18, [#84](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/84)]
  "acceptance criteria에 체크된 게 없는데 왜그래"
  "(artifact link) 이게 아티팩트인데 한 번 확인해볼래? 그룹 스터디룸 같은 공부 공간 확인은 아직 안 되어 있음."
  "프레임은 "메인 입력창 하나가 계속 남아 있고 시트가 그 뒤에 열리는" 방식이고, 지금은 "시트 안에 입력창이 따로 있는" 방식이에요. … << 이거 너가 말한대로 ㄱㄱ 프레임대로 맞추고, 파티 찾기 색은 파티 색으로 ㄱㄱ"
- [함재현, 10-18, [#84](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/84)] (no base branch named; the PR went to `main`, was merged there and reverted by [#86](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/86), then reopened as [#87](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/87))
  "pr 템플릿 맞춰서 pr 올려줘"
  "pr #84 연 거에 달린 코멘트 읽고 요약, 분석해줘"
  "ㅇㅇ 머지 전에 할 일이랑 제안도 제안 마지막 거 빼고 수정해가지고 다시 pr 커밋 갱신해줘. 그리고 02에 넘겨야 하는 일 있으면 02 티켓에 명시해주고"
- [함재현, 10-18, [#90](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/90)] (from here on, each ticket's `/implement` prompt was written by `/ask-matt` from the request on the first line, then pasted; cut here)
  "/ask-matt p07-02 구현하고자 함. 07-01때 implement로 요구했던 요구사항 포함해서 프롬프트 짜줘"
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/02-conversation-kept-and-failures.md 에이전트를 여러 개 돌리거나 … 동시에 작업하는 것은 3개 이하로 둬. 테스트를 돌릴 때도 jest는 --maxWorkers=3, vitest는 --maxWorkers=3 이하로 제한해. … 마무리할 때: - 티켓의 acceptance criteria 체크박스를 실제로 충족한 것만 체크하고, "## Comments"에 Result와 "### Agent usage (날짜)"를 남겨. - 커밋까지만 하고 PR은 내가 따로 요청할게. PR을 열게 되면 base는 main이 아니라 2.0/Main이야."
  "문제 없으면 pr 열어줘. pr 템플릿 확인해서 열어줘"
- [함재현, 10-18, [#97](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/97)]
  "굿. 지금 07-02 메인에 머지하기 전에 07-03 병렬로 구현해도 괜찮음?"
  "/ask-matt 브랜치 2.0/Main 기준으로 03꺼 따고 스위치한다음 구현하고자 함. 프롬프트 짜줘 아까 적은 유의사항 (동시 작업 등) 똑같이 반영해서"
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/03-shuttle-and-map-buttons.md … 서버 테스트와 앱 테스트도 동시에 돌리지 말고 하나씩 돌려. … - 01과 02가 이미 만든 것 위에 이어서 만들고, 같은 기능을 두 번 만들지 마. …"
  "07-03 pr 열어줘. 템플릿에 맞춰서 열고 2.0/Main을 타겟으로 열어야돼"
- [함재현, 10-18, [#101](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/101)]
  "/ask-matt pr#97 머지됨. 07-04를 2.0/Main 위에 파서 구현 시작할 건데 유의사항 적어서 프롬프트 짜줘"
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/04-finding-global-events-as-cards.md … - 03이 만든 presenter 구조를 넓혀서 써. 카드용 구조를 따로 만들지 마: … - "이번 메시지에서 tool이 돌려준 id만 허용"하는 guard는 이 실행별 context에 둬. 05(Quest 카드)와 07(resolver)도 같은 guard를 쓰니, 한 곳에 공통으로 만들어. …"
  "pr 템플릿에 맞춰 올리고, 백그라운드로 코멘트 기다리다가 코멘트 달리면 읽고 머지 전에 수정해야 할 것 판단해서 반영해"
- [함재현, 10-18, [#102](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/102)]
  "/ask-matt 머지 됐음. 2.0/main에서 다시 브랜치 파서 07-05 작업 할거니까 프롬프트 짜줘. 그 전에, p07-05,06,08인가가 p06 task에 dependent하다 했었는데 그거 되어있는지 확인하고 알려줘. 다 완료된 거면 implement를 위한 프롬프트 내줘"
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/05-finding-recruiting-quests-as-board-cards.md … - 04가 05를 위해 공통으로 만든 것을 그대로 써. 새로 만들지 마: …"
  "2.0/Main 타겟으로 pr 템플릿 맞춰서 pr 열어줘. 그리고 백그라운드로 코멘트 달리는 거 달릴 때까지 기다렷다가 fix before merge 사항들 검토하고 고쳐서 다시 커밋 올려"
- [함재현, 10-18, [#103](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/103)]
  "/ask-matt p07-06 프롬프트 짜줘. 브랜치 새로 파야함. 이번에는 완료하면 2.0/Main에 타겟으로 pr 직접 올리고, 코멘트가 올라올 때까지 백그라운드에 돌다가 코멘트 올라오면 수정사항 고치고 커밋하는 것까지 요청할게."
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/06-quest-proposal-card-and-making.md … - presenter가 reply에 넣는 것은 ToolContext.presented에 모여. … Proposal은 "reply에 최대 한 개"이고 "party form이 채우는 모양"이어야 해. …"
- [함재현, 10-18, [#104](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/104)]
  "/ask-matt P07-07도 마찬가지로 implement- pr-코멘트 달리면 수정하도록 프롬프트 짜줘"
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/07-resolvers-friends-places-global-events.md … - 기존 서비스를 써: … resolveFriend는 친구의 이름과 id만 돌려주고 위치는 절대 넣지 마. 다른 사람이 쓴 텍스트(행사 제목 등)는 othersText로 감싸. …"
- [함재현, 10-18, [#105](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/105)]
  "/ask-matt 08번째 티켓 프롬프트 짜줘."
  "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/08-proposal-edit-opens-filled-party-form.md … - 이번 티켓은 앱만 바뀌는 게 기본이야. 서버를 바꿔야 할 것 같으면 먼저 나한테 물어봐. … 라우트에 id만 넘기고 앱이 다시 조회하는 방식은 서버에 Proposal이 저장되지 않으니 안 돼. …"
- [안진영, 10-18, P06] "재현이 형이 알아서 고치겠대. 우리는 p06-1 merge됬으니까 다음단계 해보자 뭐해야하지?"
- [안진영, 10-18, [#85](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/85)] (fixing our PR after its review) "응 85 수정부터 진행해"
- [안진영, 10-18, [#88](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/88), [#89](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/89)] (fixing our PRs after their review) "지금도 pr88 89 바로 merge안되고 코멘트 있잖아? 이거 반영해서 수정하고 다시 올려야할거같아"
- [안진영, 10-18, [#96](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/96)] "서버 api그래서 뭐ㅓ필요한데? 저번에 스펙짤땐 더 필요한거 없다메"
- [안진영, 10-18, P06 / P13] (accepting the order the agent proposed for running the tickets; the numbered list is the agent's own wording, pasted back) "1. 02 정리를 마치고 PR을 올립니다.
  2. #88 리뷰를 기다리는 동안 P13-01과 P13-03을 시작합니다.
  3. 02가 머지되면 **P06 2단계(03·04·05·06)**를 시작합니다.
  이 순서대로 진행시켜."
- [안진영, 10-18, P06 / P13] (lightly edited) "하나가 끝나면 다음 작업을 정해서 바로 시작해 줘. P06과 P13은 오늘 안에 끝내야 해."
- [함재현, 10-19, [#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106)] (P07-09: bugs found on the phone; find the cause first, no code)
  "p07에서 ai chat 화면 창 만든 티켓 찾아봐.
  - 현재 메인 화면에서 하단 바 위 대화 상자가 아무것도 안 해도 위아래로 미친듯이 흔들림
  - 또한 상자를 눌러 키보드가 위로 올라오면 상자는 키보드 뒤에 가려짐. 상자가 키보드 위로 올라올 수 있도록 만들어야함.
  - 키보드를 내릴 수 있는 수단이 없음. 키보드 위 그냥 겉 화면 누르면 키보드가 내려가게 하거나 하는 식이 필요해보임
  이 작업들 해야하는데, 이거에 책임이 있는 티켓을 찾아보고, 그 티켓을 구현한 세션을 참고해서, 어느 부분을 고쳐야 할지 찾아. 찾은 결과를 보고하고 나에게 보고해. 구현은 하지마."
  "/ask-matt 이 경우 만들어놓은 티켓에 이 정보 전달하고 다시 implement 하는 게 나음?"
  "작성해줘"
- [함재현, 10-19, [#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106)] (a question typed after `/implement` by mistake; the agent started the ticket and was stopped)
  "/implement 세션 중에 직접 폰으로 확인해 주셔야 해요. < 이게 무슨 소리임? 다 해놓고 그냥 빌드해서 써보면 되는 거 아님?"
  "야 바로 방금 작성된 거 뭐 있음? 그러면 취소해 그리고 세션 중에 직접 폰으로 확인해 주셔야 해요. < 이게 무슨 소리임? 다 해놓고 그냥 빌드해서 써보면 되는 거 아님?"
- [함재현, 10-19, [#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106)] (written by `/ask-matt` from "프롬프트 짜줘"; cut here) "/implement .scratch/iteration-2/P07-ai-activity-chat/issues/09-chat-input-on-device.md … - 흔들림은 티켓에 "/diagnosing-bugs로 폰에서 먼저 확인"이라고 적혀 있지만 그 단계는 건너뛰어. 대신 원인이 무엇이든 루프가 생길 수 없는 구조로 고쳐: … - 키보드 높이 훅은 온보딩의 useKeyboardShown(src/screens/onboarding/reveal.tsx)을 일반화해서 src/hooks/로 옮기는 걸 먼저 검토해. 새 라이브러리(react-native-keyboard-controller 등)는 설치하지 마. … - 나는 다 끝난 뒤에 직접 빌드해서 폰으로 확인할 거야. 세션 중에 폰 확인을 요청하지 마. …"
- [함재현, 10-22, [#118](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/118)] (P20-01)
  "/ask-matt 티켓 1번 구현할 건데 프롬프트 짜줘. 백그라운드 작업 3개 이하, 서브 에이전트 3개 이하 (cpu 및 램 리소스 사용 때문에)로 돌리고자 함. 그리고 효율적인 작업을 위해 어떤 파일을 봐라, 어떤 파일은 중복으로 보지 마라 등 프롬프트에 넣을 거 있으면 이 대화 세션 참고해서 짜줘."
  "/implement .scratch/iteration-2/P20-usage-fixes/issues/01-chip-room-and-find-card-opens-post.md ## Setup (already done, don't redo) … - Do NOT push, open a PR, or comment on GitHub without asking me first. Commit locally only. ## Resource limits (this Mac has ~8 GB RAM; memory is the bottleneck) - At most 3 subagents and at most 3 background tasks alive at any time. … - Run at most ONE heavy command at a time … - Mobile jest: always `--maxWorkers=2` … ## What's already established (don't re-investigate) …"
  "한국어로 말해줘. 그리고 완료된 거면 Pr 템플릿 맞춰서 pr 열어"
  "아 그 전에, pr 118 연 거에 달린 코멘트 확인하고 수정사항 있으면 고쳐"
- [함재현, 10-22, [#119](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/119)] (P20-02)
  "/ask-matt 티켓 2번은 1번 머지 여부랑 관계 없이 작업할 수 있나? 만약 그렇다면 이번에도 프롬프트 짜줘"
  "일단 02 브랜치 아까 네가 말한 대로 해서 파보자. 그다음 저거 프롬프트 넣고 새 세션에서 구현 시작하게"
  "/implement .scratch/iteration-2/P20-usage-fixes/issues/02-inputs-rise-above-keyboard.md ## Setup (already done, don't redo) … - Homebrew's default `node` is broken on this Mac (missing libsimdjson). Prefix every pnpm/node command with `export PATH=/opt/homebrew/opt/node@24/bin:$PATH &&` … ## What's already established (don't re-investigate) …"
  "pr 템플릿 맞춰서 2.0/Main 타켓으로 올려줘. 그리고 핸드폰 체크는 모든 티켓 다 구현하고 한 번에 할 계획임"
  "올라간 pr#119 코멘트에 중요한 수정사항이 있는 것 같으니 요약해주고, 네가 직접 검토해서 받아들일 부분 수정 후 커밋해. 만약 내 의견이 필요한 부분 있으면 퀴즈로 줘"
- [함재현, 10-22, [#120](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/120)] (P20-03, written by `/ask-matt`; cut here)
  "/implement .scratch/iteration-2/P20-usage-fixes/issues/03-ai-chat-keeps-scrolling.md ## Setup (do this first) - `git fetch origin`, then create `2.0/P20-03` from `origin/2.0/Main` and work there. - Ticket 03 says "Blocked by: 02". 02 is done as PR #119 (`2.0/P20-02`, not merged). It did NOT touch the AI input, the chat or `useKeyboardHeight`. … Don't base on 02, and don't touch its files. …"
  "제안 사항 다 수용하고, 선택 사항은 필요 없으면 그냥 빼줘"
- [함재현, 10-22, [#121](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/121)] (P20-04)
  "/ask-matt 이번에도 티켓 4에 대해 브랜치 설정, 구현 후 pr 타겟 2.0/Main 타겟 올리기까지 포함해서 프롬프트 짜줘"
  "/implement .scratch/iteration-2/P20-usage-fixes/issues/04-one-marker-per-place.md ## Setup (do this first) … ## Resource limits … ## No phone during this ticket - I'll check every P20 ticket on the Android phone o…"
  "1번 mock 그대로 두고 폰 확인은 실제 데이터로 할게. 그리고 1~4는 앱 쓰는 입장에서 어떻게 바뀐다는 건지 좀 더 간단하게 설명해줄 수 있나"
- [함재현, 10-22, [#122](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/122)] (P20-05: the prompt for 04 ran about 6,500 characters; this one was cut down after the second message)
  "/ask-matt 동일한 방식으로 티켓 05도 프롬프트 짜줘"
  "근데 프롬프트 너무 긴 거 아니냐? 다 필요한 내용인가? 검토해봐 이전 1~4 티켓에서 필요했던 내용을 그대로 쓰고 있는 건 아닌지"
  "/implement .scratch/iteration-2/P20-usage-fixes/issues/05-my-parties-screen.md … ## Before building Plan item 6 already decides the screen. Tell me in a few lines, in Korean, how you'll reuse the 내 파티 list from `mine-tab.tsx` without a second copy, and which existing tests change. Wait for my OK. ## Phone I'll check on the Android phone after ticket 06, against the Dev Server's real data. Don't change mock data. … ## Ship PR against `2.0/Main`. … Don't merge or touch other PRs. Give me the link, in Korean."
- [함재현, 10-22, [#125](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/125)] (P20-06, stacked on 05)
  "/ask-matt 비슷하게 6번 티켓도 프롬프트 짜줘. 브랜치 파는 것부터 pr 올리는 것까지."
  "/implement .scratch/iteration-2/P20-usage-fixes/issues/06-swipe-back-and-party-tab-swipe.md ## Setup - `git fetch origin`, then branch `2.0/P20-06` from `origin/2.0/P20-05` (PR #122). It stacks on 05 because both edit `app/(signed-in)/_layout.tsx` … - `@react-navigation/stack` is not installed. Don't add it or any other dependency, and don't change `mobile/app.json`, without asking me first. … ## Ship Record agent usage under `## Comments`, counted from this session's transcript … Sum `usage` per message id. …"
  "모두 승인, 확인이 필요한 공식 배너는 a로 진행."
- [안진영, 10-22, [#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)] (the P19 tickets) "다음거 구현하자 /implement"
- [안진영, 10-22, [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)] (three messages in a row; the second and third were added while the agent worked, and turned the fix into an inventory and a plan PR first)
  "자 우리도 fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자 일단. 그거때문에 아예 틀리는 경우가 있는거같아, 아님 할수있는데 거절하는경우도 있는거같아서. 그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐"
  "그리고 다크모드는 [Image] 못읽는거같아 너무 특정케이스에 대해서 rule based로 하면안될듯?"
  "그리고 일단 어떻게 고쳐야할지 계획나오면 pr올려"
- [안진영, 10-22, [#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)] (sent between the OCR messages above, and split into its own PR) "그리고 지금은 시간표 탭이 17시 까지밖에 없는데 그걸 22시까지 늘려주고 시간별 그리드도 좀 더 잘보이게 해줘. 내가 준 시간표 이미지파일을 참고하되 우리 디자인 규칙, 스타일에 맞게 다시 설계해줘"
- [안진영, 10-22, P19] "티켓근데 세개 동시에 돌릴수있는거아님?"
- [안진영, 10-22, [#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108)] (the constraint that kept the runner from calling the real model) "일단근데 혹시 만약에 무언가 malfunction이 있어서 우리 open router api 돈 다써버리고 이러면 좀 불안하긴 한데 어떻게 하지? 일단 돌리지말아볼래?"
- [김태현, 10-23, P09–P11] (an idea for later, not a task) "근데 이건 그냥 추가적인 얘기인데(작업을 하자는건 아니야), 지금 naming 한 파일들. 코드베이스에서 보기에 좀 안이쁘거든? 너무 그냥 규칙 없이 나열이라 해야하나, 뭔가 디렉토리를 test 종류별로 나눠서 담아주거나 깔끔하게 정리하는 방법이 있으려나?"
- [함재현, 10-23, [#125](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/125)] (after 안진영's review: the left-edge strip took taps)
  "p20-06 새로 올라운 코멘트 읽어보고 뭐가 문제라는 건지 말해봐"
  "… 이거 좀 더 자세히 설명좀, 그리고 테스트해보게 도커랑 메트로 다시 띄워주고 내가 뭐 해보면될지 하나하나 말해봐"
  "맨 왼쪽 클릭하는 거 아니면 다 클릭 되긴함. 즉 겹쳐서 안 눌리는 부분도 있긴 한데 클릭을 못 하게 되는 버튼이 생긴 건 아닌 것 같은데? 만약 저 방식으로 고치게 되면 어떻게 되는 건데?"
  "고쳐줘"
  "되던 건 다 되고 스크롤도 맨 왼쪽에서 되는 것 같은데 터치들은 거의 안 되는 것 같은데?"
  "오 잘 되는 것 같은데, 네가 한 번 더 해볼래?"
- [안진영, 10-23, [#126](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/126)] (removing AI matching)
  "match server 코드를 확인해봐. 이거 ai매칭이 빠지는거지 아는사람들끼리 party 매칭하는건 여전히 match server에서 하고있는거아니야?"
  "그럼 삭제하고, doc에서 설명에서도 삭제해"
- [안진영, 10-23, [#126](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/126)] (after the agent listed the open decisions on removing AI matching) "Ai matching 삭제 pr 일단 내려"

## Testing and verification

- [김태현, 10-17, P03] (set the goal of P03 against the Testing Documentation guideline) "@"Week7/4 - Testing Documentation Guidelines.pdf"
  이건 우리가 작성해야 하는 testing document의 가이드라인이야, 내가 P3에서 하려는 task는 위에 보낸 두 강의자료를 참고하고, 이 가이드라인이 요구하는 흐름에 맞게 우리 프로젝트를 이끌어나가도록 하는게 목표야, 그러기 위해서 지금 우리 코드베이스의 test관련 요소들이 지금 어떤 상태인지, 어떻게 바뀌어야 하는지를 알아야 해. 이 세션에서 대화를 통해 내가 P3의 스펙을 만들고 티켓화해서 작업을 시작하기 전에 해야 할것들, 알아야할 것들을 명확히 하려고 해. 나를 그릴링해도 좋아. 일단 개요를 한번 잡아봐"
- [김태현, 10-17, [#79](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/79)] (asked for a review only, before any change) "근데 날짜 하드코딩된거 수정한거, 저렇게 수정하는게 맞는 방식이야? 전체 테스트 코드에 영향 안주게 가능하면 날짜 변경은 test case specific 하게 했으면 좋겠네. 그냥 리뷰만 한번 해봐 일단"
- [함재현, 10-17, [#80](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/80)] "ci 하나 실패하고 하나 도는 중인데 나머지 하나 다 돌고 나면 왜 실패했는지 확인해봐"
- [함재현, 10-17, [#81](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/81)] (reviewing 안진영's P06 spec)
  "깃허브에 올라온 pr#81 리뷰해줘. 변경 사항이 뭔지, 유의깊게 봐야 하는 지점, 반드시 테스트해봐야 할 것 등등 있으면 ㄱㄱ"
  "머지 전에 고쳐야 할 것, 논의할 점만 해서 영어로 적어 리뷰 코멘트로 올려줘"
  "pr#81 수정 커밋이 올라왔는데 비슷한 방식으로 리뷰해봐"
- [함재현, 10-18, [#83](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/83)]
  "Pr #83 리뷰해줘"
  "meetup을 파티-비공개로 생성하는 탭으로 연결할 건데 그러면 괜찮음?"
  "아 그건 상관없어 이전에 깔은 거는. 아직 테스트 단계라 신경 안 써도 됨"
  "그럼 friendid 이거랑 agent usage, 서버 쪽 리뷰, 반드시 테스트해볼 것(그 중에 테스트 단계라 이전꺼가 어떻게 되는지 이런 거는 제외하고) 정도 영어로 정리해서 짧게 코멘트 달아줘"
- [함재현, 10-18, [#85](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/85)] "85 리뷰좀" → "남겨줘 논의할 점은 suggestion으로 해서 남겨주고" → "85 리뷰에 대한 수정사항 올라왔는데 리뷰해보고 머지할만한지 판단해줘"
- [함재현, 10-18, [#86](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/86)] "#86은 혹시 왜 test가 실패한지 알 수 있을까"
- [함재현, 10-18, [#88](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/88)] "pr #88 리뷰해줘. 요약하고, 수정사항 짚어줘" → "수정사항 2번에서 두 폰에서 동시에 로그인이 안 돼도 그렇다는 거임?" → "수정사항 및 논의할 점 (suggestion) 다 반영해서 영어로 코멘트 올려줘"
- [함재현, 10-18, [#89](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/89)] "pr #89 리뷰해줘. 요약해주고, 수정사항 위주로 정리해봐" → "mock data를 나중에 리얼 데이터로 연결해주는 작업 따로 한다고 생각하면 빼도 괜찮은 코멘트들 있음? 문제 안 될 것들" → "그럼 그거만 남겨줘 영어로"
- [함재현, 10-18] (the `/loop` that the agent started from the two rule messages in "Spec, scoping and working rules"; cut here) "/loop Watch AhnJinYoung's open PRs on snuhcs-course/swpp-2026-project-team-09 (base 2.0/Main), review them, and approve+merge them once mergeable. … Follow memory pr-review-style: never raise anything that goes away once a mocked part is replaced by real backend data, and do not flag old-APK or old-data compatibility (testing stage). … Never approve, comment on or merge PRs by anyone else. …"
- [안진영, 10-19, APK] (a bug found on the phone) "너가 준 apk빌드파일로 안드로이드에 설치해서 돌리는데 맨처음 로딩화면 90%에서 멈춰있음"
- [안진영, 10-19, P13] (OCR on iPhone, reported by 함재현)
  "ocr근데 ios에서 지금 동작안해?"
  "애초에 우리가 48/50이라고 한건 뭐로 한거임? 제대로 돌긴한거야? 아예 폰에선 안되는거같은데"
  "근데 ml kit가 안드로이드랑 ios랑 한번에 구현이 됨? 어쨌든 에뮬이면 안드로이드일거고 안드로이드는 내일 확인해볼거긴한데"
  "아니 빌드는 된거같은데 재현이형말로는 ios에서 안된다고 해서"
  "시간표를 찾지 못했어요가 뜬데. 근데 ios는 왜 신뢰도값이없어"
- [윤유상, 10-20] (the state of testing against the course's testing lecture and guideline)
  "Lecture의 testing 관련 lecture와 4 - Testing Documentation Guidelines 를 바탕으로 현재까지 구현된 testing에 대해서 현황을 평가해주고, 무엇을 더 해야 하는지 브리핑해줘. 표로 브리핑하면 좋을듯"
  "그래서 우리도 실제 에뮬레이터 기반의 integration test와 e2e test가 존재하는거지?"
  "에뮬레이터 단계를 좀 만들어야 하지 않을까 싶긴 한데 안그래?"
  "왜 iteration 3에서 해야해? 2에서 해야 할 거 같은데?"
  "일정표보다는 강의자료가 더 중요해. 남은 시간은 너무 걱정하지 않아도 돼"
  "Tutorial 07 Testing을 보면은 CI에 UI test도 넣어두었나?"
  "그래서 우리 앱에서는 어떤 툴을 써야해?"
- [함재현, 10-21, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] (reviewing 안진영's P19 benchmark spec)
  "pr#107은 ai metric 평가 하네스 스펙을 적은 pr이야. 내용 읽어보고, 어떤 내용인지 요약해주고, 어떤 문제점 및 유의사항이 있을지 내게 알려줘. 특히 벤치마크 케이스에 대한 이야기가 있다면 내게 반드시 말하고 의견을 물어야 할 부분을 나에게 물어봐."
  "유의사항 모두 타당함. 전부 코멘트로 남기자. 특히 3, 4, 5번은 중요해보이니 강조해줘. 벤치마크 케이스 결정이 필요한 부분 1. (a)로 가고, 나중에 개선하면 좋을 듯. 2. 의도 모호 케이스는 tool+ask로. 즉 모호하다면, llm이 한 가지 선택지를 일단 대답으로 내놓고, 되물으며 다른 선택지에 대한 것도 되묻는 식으로 하는 걸 케이스 정답으로 애초에 설정하길 원함. 3. 알려진 실패라면 실패가 테스트 성공인 거지? … 4. 2번이랑 비슷한 맥락. 모호 케이스는 tool + ask를 정답으로 처리하고자 함. 즉 이 맥락에서는 19시를 내놓되 되묻기쪽을 하고 싶은데? 5. 어 추가하자. 여러 개 요청해서 툴 콜을 각 케이스에 필요하게 다양하게 하는 케이스도 반드시 필요할 듯. … 6. 답변 길이, 문구같은 건 로그 파일로 남겨서 참고할 수만 있게 하면 좋을 것 같은데? 키 분리나 상한은 그냥 그거 pr 올린 쪽에서 알아서 하라 하고, 논문을 근거로 넣자. 그리고 또한 p20의 plan.md를 첨부해주고, 읽으라 해. … 이 내용들 코멘트로 영어로 올려줘"
  "1, 2는 수정을 했으면 좋겠고, 3~6은 자율에 맡기되 이번에 반영하지 않을 거면 검토해보고 타당한 말이라 생각되면 앞으로의 방향에 반영할 수 있도록 티켓이나 별도 파일로 남겨달라고 하자. 이거 바탕으로 코멘트 작성해"
- [김태현, 10-22, P09–P11] (implemented all 16 test tickets in one run) "/implement-spec .scratch/iteration-2/P09-unit-tests/spec.md .scratch/iteration-2/P10-integration-tests/spec.md .scratch/iteration-2/P11-e2e-tests/spec.md

  - 세 spec의 티켓 16개를 하나의 task graph로 본다. Blocked by에 P09/P10/P11을 넘나드는 의존이 있다. P09-11(공식 측정)은 ready-for-human이라 이번 실행에서 뺀다.
  - integration branch는 2.0/P09-11-tests로 한다. #123이 2.0/Main에 merge돼 있으면 2.0/Main에서, 아니면 2.0/P09-11-spec에서 딴다.
  - PR은 2.0/Main으로 가는 draft 하나로 올리고, 본문은 .github/pull_request_template.md의 TL;DR 템플릿으로 쓴다. ready로 바꾸기 전에 2.0/Main을 merge하고, 그사이 들어온 테스트 파일(P20 PR 등) 중 옛 이름인 것은 ADR 0007 규칙대로 rename한다.
  - 시작하기 전에 Maestro CLI 2.11.0 설치와 Playwright Chromium 설치(P11-02가 고정한 playwright 버전으로)를 허락한다. JDK 17은 /opt/homebrew/opt/openjdk@17을 쓴다. 에뮬레이터 Medium_Phone(API 36 arm64)은 P11-03을 시작할 때 부팅한다.
  - implementer subagent는 karpathy-guidelines 스킬을 먼저 읽고 tdd로 구현한다. 티켓을 끝내면 그 티켓의 ## Comments에 Agent usage를 기록한다.
  - implementer는 동시에 최대 3개까지 돌린다. mobile Jest 전체 실행, flow-tests 스택, Gradle 빌드와 에뮬레이터는 서로 겹치지 않게 한다. flow-tests 스택은 한 번에 하나만 띄운다(Compose project 이름이 같다). 부하 때문에 timeout이 나면 2개로 줄인다.
  - 개발 중에는 테스트 파일 단위로 돌리고, 패키지 전체 테스트는 티켓 끝에 한 번만 돌린다."
- [함재현, 10-22, [#107](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/107)] "변경사항 커밋 및 코멘트 리뷰해줘. 요약 및 유의사항" → "또 커밋 올라왓는데 재리뷰 ㄱㄱ" → "ci 통과하면 어프루브 남기고, 머지해"
- [함재현, 10-22, [#108](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/108), [#110](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/110), [#111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111)] (the P19 benchmark PRs)
  "안진영이 올린 pr들 지금 오픈되어 있는거 하나씩 리뷰좀, 요약 및 유의사항으로. 내가 읽고 검토하거나 결정해야 할 부분 있으면 집어서 강조해줘"
  "108은 dev branch 상태 빼고는 딱히 크게 머지를 막는 부분 없는 거지? 그건 어차피 막 쓰는 브랜치라 아무렇게 푸쉬해도 ㄱㅊ긴함. 걸리는 거 없으면 108은 어프루브 후 머지. 111도 커버리지나 그런 거 문제 없으면 어프루브, 머지하고 110의 결정사항은 제안대로 반영해서 코멘트 각각 올려"
  "이어서 리뷰하고 괜찮으면 승인/머지"
- [함재현, 10-22, [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)] (the OCR fix plan)
  "Pr#113 안진영이 올린 거 리뷰해봐. 내용 요약하고 유의사항 검토해. 그리고 내가 결정해야 하는 부분 있으면 말해줘"
  "결정사항 1. b 2. 괜찮음 3. 그건 개발하는 쪽에 맡길게. 이 결정사항이랑 네가 남긴 유의사항 가지고 코멘트 올려줘"
- [함재현, 10-22, [#115](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/115)] "pr 115 확인, 리뷰, 괜찮으면 코멘트 달고 머지하고 유의사항 있으면 코멘트로 달아. 그리고 나한테 내용 요약좀."
- [함재현, 10-22] (the review loop reworked into rounds)
  "지금 열려 있는 안진영의 pr 최신화된 부분들 각각 리뷰하고 각각 코멘트 남겨."
  "다시 백그라운드로 작업을 돌리자. 백그라운드로 기다리고 있다가 안진영의 pr이 올라옴 - 읽고 코멘트 영어로 남김 - 거기서 다시 코멘트 수정해서 커밋함 - 다시 리뷰 이런 식. suggestion과 fix before merge를 구분하고, suggestion만 있는 경우에도 상대방의 검토를 부탁한다고 적고 아직 머지는 하지 마. suggestion 중에서 해결이 됐거나, 상대방이 어떻게 하겠다 논의를 해서 납득이 된 경우엔 패스. 마이너한 이슈만 남았다 생각되면 그때 approve, merge 후 해당 브랜치 delete 하면됨."
- [윤유상, 10-22, [#123](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/123)] (reviewing 김태현's spec and tickets for P09–P11)
  "2.0/P09-11-spec PR을 리뷰해줄래?"
  "꼭 고칠 것에 대한 설명을 해줘"
  "그리고 해당 PR은 그냥 티켓화일 뿐인데, 티켓 문서 작성이 잘못된거야?"
- [김태현, 10-23, P09–P11] (the official measurement; the results stayed out of the repo and went to the Testing Documentation writer) "응 공식측정을 티켓대로 전부 돌리고, 결과는 어디 다른 곳에 쓰지 말고 내가 직접 testing doc을 쓰는 사람에게 전달해줄 수 있도록 가이드라인에 그대로 사용할 수 있는 데이터들을 .md로 정리해서 이 세션에 파일로 보내줘."
- [함재현, 10-23, P20] (checking all six P20 tickets on the phone at once)
  "이제 p20 구현은 다 되었으니 폰으로 확인할 일만 남았음. 이거 빌드 다시 해야됨? 티켓이랑 구현된 것들 파악해서 알려줘. 아마 다시 해야할 건데, 뭐하면 되는지 알려주셈"
  "확인용 브랜치는 일단 작업해줘 로컬에서만. 그리고 이거 aws 서버 쓰는 앱으로 테스트해볼 수 있는 거임? 아니면 내 도커로 올려야돼?"
  "음 근데 aws로 하면 지금 앱을 쓰고 있는 사람들도 다 그 버전이 달라지는 거 아닌가"
  "그럼 안드로이드 폰에서 쓴다 치고 도커로 해보자. usb 연결해야됨? 내가 해야하는거 알려줘"
  "1234 다 네가 진행해봐 폰은 연결해놨음"
  (answer to the agent's question on ticket 03) "사실 그 부분은 ios 다른 팀원 폰에서만 일어났던 거라, 추후에 다시 판단할 수 있을 것 같음. 이건 보류로 남겨놔"
  "싹다 잘 됨. 티켓에 정리해줘. 도커랑 메트로 다 끄고, env도 다시 정리해"
- [함재현, 10-23, P20] "지금 수정 작업도 다 token usage, agent hour에 반영해. 그리고 ci 실패한 거 하나 있는데 확인해봐." → "p20 모든 코드들 머지해도 되는 수준임? 머지하진 말고 대답만."
- [윤유상, 10-23, [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124)] (reviewing 김태현's test PR)
  "2.0/P09-11-tests PR 리뷰를 해줘."
  "major 2개와 minor 4개로 PR #124 Request changes 리뷰 초안을 써서 먼저 보여줘. 올리는 건 확인 후에."
  "초안 그대로 PR #124에 Request changes 리뷰로 올려줘."
- [윤유상, 10-23, [#123](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/123), [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124)] (merging the spec first and asking for the rest on the test PR)
  "2.0/P09-11-spec PR은 미리 머지를 해도 될 것 같아?"
  "아 PR 본문이라 너가 이해한 PR 본문 + 변경된 파일 내용을 함께 말한거였어. 머지를 하고 124에서 다듬으면 될까 아니면 123에서 수정할 부분이 있을까?"
  "#124에 남길 코멘트 초안을 먼저 보여줘. 충돌 해결 방법과 다듬을 4가지를 넣어줘."
  "초안 그대로 #124에 코멘트로 올려줘."
- [윤유상, 10-23, [#124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124)] (the last check before the merge)
  "작업자가 다 반영했다고 하는데, 체크해서 이제 머지 준비를 해볼래?"
  "너가 직접 수정해줘."
- [윤유상, 10-23, 2.0/Main] "머지 완료했어. 이제 2.0/Main이 우리 강의자료의 Testing 파트랑 Tutorial 7 Testing, 그리고 test document guideline에 부합하는지 리뷰해주고 부족한 부분이 있다면 간략하게 요약해줘."

## Build, deployment and infrastructure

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
- [함재현, 10-17, P07] "모델 뭘로 하는 거 추천함? 오픈라우터에서 지원하는 것 중에 검색을 통해 어떤 모델이 왜 좋을지 웹 탐색을 통해 근거를 찾아보고 알려줘. 그리고 라우터 free key 있는데 이거 .env에 넣는 란 아직 안 만들어진 거 아님? 그렇다면 만들어줘." → "ㅇㅋ haiku 오케이. 다른 모델 쓰려면 그때그때 env 파일 바꿔야함?"
- [김태현, 10-18, P04-05] (a read-only check: nothing may change or be left behind) "1단계를 해달라 하면 너 그냥 혼자 확인해볼 수 있어? 대신 작업이 끝났을때 지금 상태에서 아무것도 바뀌면 안되고, 아무것도 생겨있으면 안돼. PR같은게 올라가는건 당연히 아니겠고 ㅇㅇ"
- [함재현, 10-18, P07] (first build on an iPhone)
  "이거 빌드해서 써보고 싶은데 2.0/Main에서 dev 브랜치 새로 따가지고 거기서 빌드해보자. ios로 써볼 건데 필요한 거 뭐 있음? 케이블 연결이라든가 도커 키는 거라든가 알려주셈"
  "브랜치를 새로 파고 1, 2, 3, 4 다 시도해봐. 직접 해야하는 것 중에 xcode에서 해야하는 저건 뭐임?"
  "ㅇㅇ 됐음 서버 띄우고 설치해줘"
  "어 그러면 꺼줘 근데 다른 ip로 하면 이 30분짜리 빌드를 다시 해야한다고?"
- [윤유상, 10-18, [#82](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/82)] (reviewing 김태현's Dev Server deployment PR)
  "먼저 82에 대해 다시 리뷰해줄래? 내가 추가 코멘트를 깃헙에 달아놨어."
  "deploy 관련인데 ci에 넣는 것이 올바른게 맞는거지? 나는 cd라고 생각을 했는데. 그리고 수정해야 할 사항들에 대해서는 간단히 브리핑해줘."
  "각각의 변경사항에 대해서도 간단히 코드 스니펫으로 보여줘. 글만으로는 잘 이해가 안가."
  "주석을 추가하는 것 뿐인데 왜 고치는게 좋다는거야? 주석이 하는 일은 없잖아."
  "있으면 좋긴 하지만, 오버 엔지니어링 스러운 것들은 제거 해줘. 그러면 1, 2번 사항만 남나?"
  "리뷰 반영된 것 같은데 체크하고 내가 approve 해도 될지 알려줄래?"
- [김태현, 10-19, P04-05] (rebuilt the apps once the server was ready) "서버는 준비 다 끝났고 앱 빌드만 다시 해줘. ios 내 핸드폰 연결해놨으니까 이거 먼저 빌드해주고, 그다음에 apk도 빌드해서 폴더, github release 해줘"
- [함재현, 10-19, [#106](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/106)] "ai chat 인터페이스 관련해서 수정한 거 있는데 다시 빌드해야하는지 확인해보고, 도커 켜서 앱 쓸 수 있게 띄워줘"
- [김태현, 10-21, AWS] (the start of the move to AWS) "우리 서버를 AWS free tier 로 옮기려고 하거든? 일단 뭐 고쳐야하는건 제외하고 AWS 서비스를 써본적이 없어서 뭘 골라야 할지 모르는데 우리 스펙에 맞게 뭘 해야하는지 조사해서 알려줘."
- [함재현, 10-21] (Dev Server only, pushed to `development` without a PR)
  "지금 ai chat 툴 콜 8step 제한 있잖아, 그거 30스텝으로 바꾸고 싶음. dev 브랜치 따로 파서 그 부분만 고쳐줘"
  "30초 제한도 한 1분으로 늘리면 괜찮나?"
  "ㅇㅇ 바꾸고, 원격 저장소의 'development' 브랜치에 pr 없이 푸쉬해. 다른 브랜치에 하면 안된다?"
  "몇 step 하는지, 무슨 툴 불렀는지, 시간 얼마 걸렷는지 정도만 서버 로그에 찍게 하는 거 복잡함?"
  "지금은 저번 대화때 한 improvement 파일과는 무관하게 그냥 지금 당장 필요한 거라 딱 저정도만 해서 서버 터미널 로그에 찍히게 해줘"
  "dev server에서 볼 거고 development에 피알없이 푸쉬해줘"
- [함재현, 10-21] "배포된지 확인할 수 있음? 확인 가능하면 백그라운드 돌다가 완료되면 말해주셈"
- [윤유상, 10-21, P04-05] (whether the Dev Server should pull CI-built images; ended with keeping builds on the server, because the images would have had to be public)
  "/grill-me 서버 배포와 관련하여 리뷰 과정에서 이미지를 사용하면 더 적절하다고 생각이 들었는데, 관련해서 너도 한번 리뷰 해볼래?"
  "Q3는 (b), flow-tests가 테스트한 이미지를 development에서만 올리는 방식으로 할게요."
  "결국 하려는게 해당 이미지를 공개화하는거지? 그러면 아무나 우리 이미지를 가져다가 쓸 수 있게 되는거야?"
  "애매하네. 딱히 공개하고 싶은 마음은 없기는 해. 그러면 어떻게 해야하지?"
  "그냥 현재 방식을 유지하자 그러면. 해당 서버 배포 작업은 언제 작업이 끝났고, 언제 머지되었지?"
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (the implementation run for A01) "/implement-spec .scratch/iteration-2/A01-aws-production/spec.md ultracode

  - 통합 브랜치는 2.0/A01-aws-production으로 하고, 2.0/aws-production-spec(57925e5)에서 만들어줘.
  - 문서 PR #109는 승인됐지만 아직 머지 전이야. 내가 머지했다고 말하면 git fetch origin && git rebase --onto origin/2.0/Main 57925e5 2.0/A01-aws-production으로 리베이스하고, 그 브랜치만 --force-with-lease로 push해줘.
  - 구현 PR은 내가 요청할 때만 열어줘. 본문은 .github/pull_request_template.md의 제목들을 채우고, PR 제목 끝에 (A01)을 붙여줘.
  - 이 환경에는 AWS 자격증명이 없어. 실제 계정을 대상으로 aws, terraform plan/apply, kubectl 명령은 절대 실행하지 마. 티켓 03의 사람 단계와 티켓 08에 이르면 멈추고, 사람이 해야 할 일을 알려줘.
  - terraform fmt와 validate는 로컬에 설치된 Terraform(1.16.6)으로 돌려줘.
  - 커밋 제목 끝에는 (A01)을 붙여줘."
- [윤유상, 10-22, A01] "한가지 궁금한게 있는데, main db랑 match db를 반드시 분리하는 것이 좋은가? 한 db에 테이블만 다르게 쓰면 안되나?"
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (the agent had no AWS credentials, so the account, Terraform and cluster steps were run by hand, one command at a time)
  "IAM은 AdministratorAccess로 다 받았어. 뭐부터 해야 하는지 설명해줘."
  "너가 자동으로 해줄 수 없어?"
  "그냥 내가 할게. 뭐해야 하는지 차근차근 알려줘."
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (Release tags per server)
  "우선 내가 잊은게 있는데, 우리 태그도 snunow/YY.MM.DD-N으로 하고 싶어. 우리도 같은 ref면 진행중인 배포를 취소하자. 추가적으로 우리는 MSA 패턴의 서버라서 우리도 서버별로 배포를 하고 싶어. 태그를 snunow-main, snunow-worker 이런식으로 구분해야 하나 싶어."
  "작업을 빠르게 할 수는 없을까? 어려운 일을 시킨 것 같지는 않아서"
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (how the servers reach the database)
  "그런데 DB 연결을 할 때, 그냥 main-server만 다 되게 하거나 그러면 안되나? ACL이나 security group 같은 것으로 . 현재 세팅이 정성적이고 권장되는건가?"
  "NetworkPolicy 까지는 과하다고 생각해 아니면 넣어야 한다고 생각해? 우리는 가장 정성적인 방법으로 서버를 세팅하고 싶어."
  "그냥 처음부터 제대로 하고 끝내고 싶은 마음이 있는데?"
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (which values belong in SSM Parameter Store)
  "그런데 현재 이미 DB에 등록했다매. 그런데 왜 SSM parameter로 넣어야 하는 것이고, 이게 ssm parameter의 성격에 맞는 값이야?"
  "그런데 worker token 이런게 필요한가? 그냥 각각의 pod들끼리 ACL security group을 강제하면 되는 것 아닌가."
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (reviewing the 88-file PR before asking for a review)
  "88개의 파일 변경으로 조금 많은게 파일 변경에 대한 구성이 어떻게 되는지 좀 알아볼래?"
  "release.sh는 필요한거야? test들은?"
  "우리도 helm 차트에 환경별 values를 사용하면 안되는거야?"
- [윤유상, 10-22, [#114](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/114)] (mobile CI time)
  "현재 mobile CI가 너무 오래걸리는데 한번 체크해줄래? 시간을 줄일 수 있는 방법이 있나?"
  "1, 2번은 좋아 보이는데, 3번은 서버가 변경되더라도 문제가 될 수 있는 부분이 있을 것 같아."
  "테스트 해본거야?"
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (checking the first Release on a phone, and the PR's Test Results)
  "혹시 최신 빌드가 이미 해당 서버 주소를 패티한 APK인지 체크해줄래?"
  "다 잘 됐네. do today에 적혀있는 것은 이미 다 했어. 그리고 PR test results를 내가 보내준 사진을(lens, 모바일 화면) 추가해줘"
- [윤유상, 10-22, [#112](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/112)] (whether the cluster's nodes are big enough)
  "그리고 현재 node의 메모리 상태를 좀 점검해줄래? 확실히 좀 작은 것을 쓰니까 빠듯 한 것 같긴 한데 좀 계산을 해주고, 당분간 4명이서는 이것을 계속 활용할 수 있을지 알려줘"
  "학교에서 제공한 CPU랑 비교를 한번 해줘. 너가 직접 명령어를 날려도 돼. 그리고 간단하게 답변해줘"

## Documentation and communication

- [함재현, 10-17, P07] "… 아 그리고 내가 맨 처음에 한 grill-with-docs의 내용부터 지금 대화를 포함한 문답 형식의 스펙 구체화 과정을 desktop/snunow 폴더에 'iter2-p07 스펙'이라는 이름의 md 파일로 요약해서 넣어줘. to-spec으로 구현하기 전까지 앞으로의 대화도 포함."
- [함재현, 10-17, P07] "아 ㅇㅋ. 그 이번 p07 스펙에 대해 tldr : 대충 이 p07이 뭐하는지 (어떤 기능에 대한 ai chat을 지원하는지, 그거를 위해 코드상 end-to-end로 뭘 설계하는지, ui는 만드는지 등등) 프레임워크(랭그래프, 랭체인 등 안 쓰는 이유? 나중에 쓰게 되면 어떻게 하면 될지) 관련 내용 간략하게 요약해서 이 대화에 남겨줘" → "이 내용 md로 정리해서 snunow에 새로운 파일 (p07요약 등 이름 자유롭게 알아서 ㄱㄱ)로 넣어줘"
- [함재현, 10-19] "p06, 07, 13에서, 사용자 입장에서 앱 기능이 추가된 걸 요약해봐. iter1 브랜치 버전과 비교해보고, spec 및 티켓을 읽어서 사용자가 어떤 기능을 써볼 수 있는지 말해"
- [함재현, 10-20, Wiki] (the Daily Standup Log)
  "(Daily Standup Meeting Log 링크) 지금 이 프로젝트 디렉토리에서 나눈 세션들을 참고해서, KST 기준 날짜를 구분하여 '함재현'이 iteration 2 날짜에서 한 일을 적어줘. iteration 1에서 작성된 daily log 작성 길이, 문장 어투, 내용 등을 참고해서 적어줘. issue는 필수가 아니고 tomorrow는 대충 그 날 한 일을 바탕으로 다음에 이어질 태스크를 적으면 됨. 만약 작업한 세션이 없는 날짜는 작성하지 말고, 내게 그 날짜가 언제인지만 알려줘."
  "일단 깃허브에 다 직접 적어줘. 수정은 내가 직접 함. iteration 1 내용은 건들면 안 됨."
  "10/12가 mid-iteration meeting은 아니고, 그냥 앞으로의 방향성에 대해 논의하는 간단한 미팅이라, 그냥 meeting이나 회의 정도로 적어줘. 10/10, 10/11에도 만약 그렇게 적혀잇으면 바꿔주고"
- [김태현, 10-22, Email] (a draft inquiry to the IT center about reserving library seats from the app) "우리 서비스에 한가지 기능을 추가하고 싶은데, 이게 가능하려면 서울대학교 정보화본부에 문의 메일을 작성해야 할 것 같아. 다음 사항들 고려 후 정보화본부에 넣을 수 있는 메일의 초안을 작성해줘.

  1. 관정도서관의 열람실, 그룹스터디룸 등 예약이 필요한 시스템을 우리 앱에서 통합해서 사용할 수 있게 하고 싶음
  2. 관련 API(자리정보, 예약, 반납/연장 등)라던가, 우리 코드 베이스, 그리고 정보화본부의 정책 등을 사전 조사 후 메일을 작성할 것
  3. 우리가 생각하고 있는 기능이 전부 가능하지는 않더라도 혹시 관련해서 도움 받을 수 있는 방안이 있는지 물어보는 뉘앙스를 줄 것
  4. 우리 팀원들 나머지 3명도 진행상황을 알 수 있도록 참조로 넣을것
  5. 우리 앱에서 해당 기능을 어떻게 이용할 수 있게 되는지 넣을 것. (현재 도서관 앱이 있는데 그걸 말고 우리 앱을 써야하는 차별점) 예를 들면 우리는 AI chat 기능으로 자연어로 바로 도서관 자리중 맘에 드는 자리, 시간만큼, 바로 예약할 수 있게 될거고, 그룹스터디룸의 경우도 AI가 학번을 모아서 예약하는 시간을 단축시키고 편의성을 증진할 수 있는게 일단 내가 떠오르는 우리 앱의 차별점이야"
- [김태현, 10-22, Email] (checked where the AI got the address from) "학술정보 시스템 운영은 메일 어디서 가져온건지 소스 알려줘, 그리고 왜 참조에 넣어 받는 사람에 넣으면 안돼?"
- [함재현, 10-22, [#122](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/122)] (agent usage counted from the session log instead of estimated)
  "왜 에이전트 사용량이 추정치야?"
  "새 pr 말고 pr 커밋만 ㄱㄱ 2번으로 다시 계산해"
- [함재현, 10-23, [#119](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/119)–[#125](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/125)] "야 그 전에, p20-02~06은 pr 템플릿이 안 맞잖아. p20-01이 템플릿에 맞는 pr이야. 02~06도 pr 본문 저 템플릿에 맞춰. .github/ 폴더에 템플릿 있으니까 본문 다 고쳐. 5개 다."
- [함재현, 10-23, Wiki] "10/21, 22, 23에 내가 한 일들 정리해봐 저 양식대로. 깃허브에 올리진 말고 나에게만 정리해줘봐" → "근데 10/22에 p20 fix scope 정하고 티켓 짠 것도 있지 않나"
- [함재현, 10-23, Wiki] (gathering this page's own entries from the sessions; nothing was posted until reviewed) "프로젝트 깃허브 위키에 있는 prompt log 문서 양식 확인해보고, 안진영이 이미 쓴 예시들 양식 읽어봐. 그러고 각각의 카테고리에 대해 내 세션에서 찾을 만한 프롬프트들 다 뒤져봐. '생략'이나 '...' 등이 필요하면 적당히 넣어서 분량 조절하고.

  깃허브에 올리지 말고, 나에게 (카테고리) - (내 프롬프트) 이런 식으로 뭐 넣으면 좋을지 검토해서 말해"

## Planning, meetings and presentations

- [함재현, 10-10] (looking for an Iteration 2 AI feature)
  "ai feature를 좀 더 발전시킨다면 어떤 쪽이 가능할까? 추천, 매칭 이쪽 말고 좀 평가 metric이 뚜렷한 것 중에 추천해줘봐"
  "저 세 개 말고도 novelty나 tech depth를 노릴 수 있는 신선한 아이디어를 생각해봐. 어느 방향이든 엉뚱해도 괜찮으니 많이 생각해봐. 앞으로 ai chat을 두어 약간 assistant를 둘 생각이 있는데 여기서도 발전시켜볼 수 있을 듯. 그렇다고 꼭 chat에서 의견 내지 말고 여러 방면으로 검토해봐"
- [함재현, 10-12] (answer to the agent's question on what Iteration 2 should be judged on) "ai feature + test documentation (고로 추천이나 매칭과 같은 metric이 애매한, 사람의 주관이 들어가는 요소는 그렇게까지 좋진 않음)"
- [함재현, 10-12]
  "iter2-방향성 정리 파일에서 '말 한 줄로 quest 만들기' 이 부분을 확장해보면 어떨까 싶은데, quest 뿐만 아니라 파티 일정 수정, 내가 원하는 파티 양상을 sorting하고 신청까지 넣는 그런 작업들을 백엔드 상으로 처리하는 게 가능한가 ai가? 만약 그렇다면 자체 모델을 만들어야함? 아니면 기존 llm을 api로 받아서 해도 됨?"
  "그럼 stt랑 llm 호출 과정에서 정확도를 높이기 위해 우리가 하네스를 준비하고, 그 결과로 정확도 및 안전성(프롬프트 인젝션)이 높아지는 걸 메트릭으로 삼아 목표를 세울 수 있으ㅕㄹ나?"
- [함재현, 10-12] "지금까지 대화한 거 말고 새로운 기능에서 ai feature 쪽을 확장해보고 싶은데, '친구와의 offline network를 촉진한다'는 단순한 모토를 ai를 통해 제공할 신선한 기능 없을까?"
  "음 근데 이러면 약속 생성이 카톡이나 dm같은 외부 데이터에 의존하는 문제가 있는 거 아닌가? 직접 대화를 첨부해야만 이루어질 수 있는 서비스 아닌가"
- [함재현, 10-12] (a write-up for the team meeting on direction)
  "결론 섹션으로는 말고, "약속을 잡아주는 캠퍼스 assistant" 라는 종합적인 이름으로 '중간 생각 정리'라는 탭으로 정리 ㄱㄱ 이미 적어놓은 두 개 섹션 ("언제 밥 한번 먹자", '말로 quest와 party 다루기)을 잘 integration하고, test를 어떻게 구성할지, 그리고 잘 동작한다에 대한 Metric은 어떻게 세워야 할지를 분석해서 작성해줘."
  "중간정리 이 파트만 따로 iter2-중간정리 발표.md로 써줘"
- [함재현, 10-18, P07] "p07에서 ai-chat이 사용자 입력을 받고 처리하는 과정을 다이어그램으로 그려줘. 지금 모든 기능이 되어있진 않은데, 지금까지 된 거 바탕으로 보여줘봐" → "너무 못생겻는데, 블락과 화살표를 좀 보기 편하게 수정해줘봐"
- [김태현, 10-19, Slides] (review of the architecture slide) "[Google 문서 링크]

  이거 architecture 슬라이드 리뷰해봐, 사실 관계가 맞는지, 개선할 부분이 있는지"
- [김태현, 10-19, Slides] (the slide 5 changes, written by hand) "slide 5: architecture
  Postgres 를 main-server 밖으로 빼고, 두개의 DB(main, match) 표시, min, match server 각각에서 Postgres로의 화살표 추가
  External에 Google sign-in 말고도 카카오도보 API랑 snuco, snudorm, vet, [www.snu.ac.kr](https://www.snu.ac.kr), 셔틀은 busin.co.kr  소스들 추가
  Redis의 역할에 live positions 추가

  이정도로 5번 슬라이드 수정하는 방향은 어때? 다시 리뷰해봐"
- [함재현, 10-19, P07] (comparing P07 with papers, and the diagrams)
  "우선 탐색을 통해서 제공된 md 파일 내의 관련 연구 논문의 주된 내용과 핵심 agent 구조를 파악해. 그 다음 md 파일의 본문을 읽고 난 다음, 현재 p07에서 구현된 프롬프트-llm전달-toolcall-동작 처리 과정과 비교하면서 어떤 부분이 미흡하고, 어떻게 고쳐야 성능 및 정확도가 잘 나올 수 있을지 검토한 후 설명해."
  "일단 개선 사항은 접어두고, 이 사진의 다이어그램이 현재 파티 만들기 ai chat 기능의 스키마랑 같은지 말해줘"
  "그러면 저거랑 동일한 느낌의 다이어그램으로 다른 점 바꿔서 수정해줘"
  "이거는 전체 기능에 대한 다이어그램인데 이것도 검토해봐 잘 그려진 건지"
- [함재현, 10-20] (notes for Iteration 3, no code)
  "구현하지 말고, snu-now에 ai chat improvement.md로 정리해줘. 툴 호출 요약 정보를 직후 대화에서 참고하는 것 (수십토큰), 그리고 방금 말한 툴 이름 및 결과 종류를 로그에서 볼 수 있게 하는 것 (디버그 선택 옵션까지)"
  "몇 세트나 만들어야 함? 약간 애매모호한 질문 (ex. 내일 학관에서 점심 이라고 말하면 누구랑 약속을 잡아달란 걸 수도 있고, 아니면 내일 학관 메뉴가 궁금한 걸 수도 있는데, 이 경우 반드시 재물음을 하고 멀티턴으로 이어지게 하는 걸 의도)들까지 하면 경우의 수 엄청 많을 것 같은데. …"
  "오케이 방금 대화랑, 그 이전 대화에서의 구성 5가지까지 포함해서 평가 하네스 만들기.md로 정리해서 snunow 디렉토리에 생성해. 그리고 아래는 ai chat improvement.md에 더 추가할 내용이야. - 일단 모호한 질문의 경우 b. 메뉴를 보여주고 약속도 잡을까요? 덧붙이기처럼 애매할 경우에(애매하다는 말 자체가 애매하긴 하지만) 추가 되묻기까지 오는 식으로 됐으면 좋겠음. … - getMenus가 날짜 받게 하고, '내일, 모레' 등의 그냥 딱 하루에 대한 날짜 하나만 들어오면 그 날 한 개, 날짜가 범위로 들어오면 from to를 다 채워서 다 넘기도록 하자. …"
- [김태현, 10-21, Slides] (slide 6: what Iteration 2 changes in the documents) "템플릿 문구가 이번주 req&spec, design documents 업데이트를 나열하라는건데 우리가 해당 문서 업데이트는 아직 없거든? 그니까 iter2 에 이런걸 구현했고 이런 내용으로 업데이트가 될 것 같다, 이런식으로 갈 것 같아, 내 말은 4. 맨 아래 한 줄 이게 없어도 된다는거야, 나머지 1,2,3은 좋아 그대로 작성해줘. 설계 같은 경우 간단히 도식화를 이용해서 추가해도 좋아. 지금 코드베이스 참고해서 사실이 맞는지 확인하면서 작업해"
- [함재현, 10-21] "우선 네가 짚은 문제점/문서상의 수정 사항들 ~/snunow/ai chat 방향성/ai chat improvement.md 파일(내가 첨부해준 파일과 완전히 동일)에 수정해서 반영해"
