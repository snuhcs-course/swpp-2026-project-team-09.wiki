# SNU Now: Iteration 2 – Prompt Log

The full prompt log behind the AI Collaboration Report for Iteration 2.

Prompts sent to Claude Code during Iteration 2 (2026-10-10 ~ 2026-10-23), quoted verbatim, tagged with author and date, and grouped by purpose. Within each group, entries are in date order, and follow-ups in the same session are joined with →. Square brackets in Korean mark pasted text, attachments, and local paths left out of the quote. Each member adds the prompts from their own sessions.

## Direction and AI depth

- [윤유상, 10-10] (re-running the direction research after the TA's Iteration 1 feedback) "다시 조사를 진행해도 좋아. Opus 5.5로 조사를 진행해줘. 추가적으로 우리 앱에 필요한 것은 TA가 피드백한 대로 메인 피처, 메인 user story 및 이에 대한 AI 활용도야. 즉, 우리에게 필요한 것은 차별성이 있는 아이디어 및 테크니컬한 AI leverage야.

  [TA 추가 피드백 붙여넣음] 위는 추가적인 TA 의견이야.

  [팀원 아이디어 붙여넣음: 시간표와 위치로 친구의 status를 계산해 보여 주자는 제안] 위는 팀원의 아이디어야.

  수집한 행사 사이트 데이터가 내가 생각한 것보다 좀 더 좁아보이는데, 이메일로 오는 여러 행사, 세미나 등의 정보를 ai로 긁어서 제시할 수 있으면 좋겠다?

  이거는 내 생각. 나는 결국 마비노기 모바일 혹은 게임에서만 하는 퀘스트 개념을 현실로 끌고온게 재미있다고 생각했는데, 테크니컬 뎁스는 좀 부족하다고 느껴지나봐.

  https://github.com/snuhcs-course 2023, 2025, 2026(현재 iteration1 종료되어 Wiki 초안인 상태)년의 팀들은 테크니컬 뎁스를 어떤식으로 풀이하려고 했는지도 생각해보면 좋을 것 같아. 결국, 다른 팀들 중에 테크니컬 뎁스에 대해 좋은 평가를 받은 부분들은 다 computer vision 기반 ai 사용인데, 그러면 주제가 다 image 쪽일 수밖에 없는데, 이건 조금 불합리하다고 느껴지거든. 우리 주제와는 먼 것들이라 우리 주제에서도 명백한 테크니컬 뎁스를 보여줄 수 있는 좋은 아이디어가 필요해.

  추가적으로 우리가 구현하기로 확정한 AI chatting에서 일일이 텍스트를 치는 것보다 가끔 클로드 코드 너가 입력창에 회색으로 내가 입력할 프롬프트를 예측하여 탭하면 채워지고, 깃헙 코파일럿이 내가 작성할 코드를 회색으로 예측하여 탭하면 채워지는 그런 것이 난 늘 있으면 참 좋겠다 생각했는데, Jev나 그런걸로 이런것을 해결할 좋은 방안이 있나? 예전에 코딩할 때 늘 탭치면 채워지는 것이 참 좋다고 생각했는데, 막상 글 쓸때는 그런 도구가 많이 없다고 느껴진단 말이지. 있다면 조사해서 벤치마킹하면 좋을 것 같다고 생각이 들어.

  그 외에도 여러 앱들, 해커톤 작품들, 투자를 받는 앱들 등등을 살펴보면서 어떤 테크니컬 뎁스를 추가할 수 있는지에 대한 아이디어를 많이 떠올려줬으면 해. 결국, 우리가 원하는 것은 또 다른 기능이 아니라 우리의 메인 user stories의 흐름에 포함되는 기능이야. 잘 조사해줘. AI 트렌드를 바탕으로 적용해볼 수 있겠다 싶은 것도 좋고."
- [윤유상, 10-10] "우리의 주 스토리 두개는 친구와 만나기 / 캠퍼스에 있는 행사를 쉽게 발견하여 퀘스트화하여 같이 갈 사람 파티 모으기 이렇게 두개인 것 같아. 우선은 두개를 모두 주 스토리로 남겨두고 싶어. 그렇기 때문에 이메일 행사가 주스토리 밖이라고 하기에는 어려워. 다른 16팀은 어떤 주제로 하고 있는지, 어떤 테크니컬 뎁스와 어디에 AI를 사용하는지도 간단하게 브리핑 받고 싶어. Jev는 당연히 AI 기능으로 인정되지. 그래서 내가 프롬프트로 언급한 아이디어 말고 너가 새롭게 조사한 아이디어가 있을까? 꼭 우리 주제와 관련없더라도 높은 평가를 받은 앱에서 어떤식으로 AI를 사용하고, 어떤 접근을 했는지도 도움이 될 것 같아."
- [윤유상, 10-10] "결국 다른 팀들도 대부분 멀티모달을 사용하려고 한다는 측변 자체만으로도 LLM만을 사용하려는 우리(혹은 + Jev)보다 더 높은 평가를 받을 수 있는 것 아닌가? 그래서 우리 두개의 스토리의 플로우에 포함시킬 수 있느 좋은 아이디어나, 좋은 작품들에서 참고할 좋은 아이디어가 무엇인지 조금 정리해줘." → "카톡이나 링크도 앱 안에서 integrate가 가능한거야? 시간표 스크린샷으로 공강계산은 별로 같아. 딱봐도 단순하잖아." → "AI 채팅에서 고스트 텍스트나 어떤 형태로든 빠르게 채팅할 수 있는 요소는 반드시 추가하고 싶어. 앞으로의 AI 사용 + 테크니컬 뎁스 아이디어 표에는 반드시 포함해줬으면 좋겠어. 다시 아이디어 표를 정리해줘."
- [윤유상, 10-12] "그렇네. 그런데 클로드에 존재하는 회색 제안도 온디바이스 모델이 아니지 않나? 아니면 좀 deterministic 한건가? 이 부분 관련해서 조금 더 조사를 해줬으면 좋겠어." → "\"탭한 단어 두세 개가 문장이 됨\" 이런식으로 하는게 우리 앱에 도움이 될 거 같은데? 서울대학교의 특수성이랑 우리 앱이 제공하는 기능들 위주로 할 수 있을듯해서." → "그래서 AI 채팅과 회색 텍스트는 서버에서 해야 할 것 같아 아니면 온디바이스에서 해야 할 것 같아?"
- [윤유상, 10-12] "친구의 상태와 관한 아이디어는 뭐가 없을까?"
- [윤유상, 10-19] "우리의 ai chatting에서 vector db 등의 technical depth를 추가할 수 있는 부분이 있을까?" → "vector db를 붙여야 한다면 그 목적은 어떻게 되지?"
- [윤유상, 10-21] "서울대학교 관정도서관을 우리 앱의 AI 채팅을 통해서 예약할 수 있는 방법이 있을까? 클로드 computer in use처럼 웹을 임베드해서 유저가 로그인까지만 해주면 어떻게 안될까?" → (10-22) "대신 로그인 하는 것은 안되는 거 이해하는데, 내부 API는 어차피 호출 못하지 않나? 그리고 AI가 사용자 대신 클릭해서 예약을 끝내는 것은 왜 안돼?"

## Testing

- [윤유상, 10-20] "Lecture의 testing 관련 lecture와 4 - Testing Documentation Guidelines 를 바탕으로 현재까지 구현된 testing에 대해서 현황을 평가해주고, 무엇을 더 해야 하는지 브리핑해줘. 표로 브리핑하면 좋을듯" → "에뮬레이터 단계를 좀 만들어야 하지 않을까 싶긴 한데 안그래?" → "왜 iteration 3에서 해야해? 2에서 해야 할 거 같은데?" → "일정표보다는 강의자료가 더 중요해. 남은 시간은 너무 걱정하지 않아도 돼" → "Tutorial 07 Testing을 보면은 CI에 UI test도 넣어두었나?"
- [윤유상, 10-22] (mobile CI time) "현재 mobile CI가 너무 오래걸리는데 한번 체크해줄래? 시간을 줄일 수 있는 방법이 있나?" → "1, 2번은 좋아 보이는데, 3번은 서버가 변경되더라도 문제가 될 수 있는 부분이 있을 것 같아." → "테스트 해본거야?"

## Code review

- [윤유상, 10-18] (reviewing the Dev Server deployment PR #82) "먼저 82에 대해 다시 리뷰해줄래? 내가 추가 코멘트를 깃헙에 달아놨어." → "deploy 관련인데 ci에 넣는 것이 올바른게 맞는거지? 나는 cd라고 생각을 했는데. 그리고 수정해야 할 사항들에 대해서는 간단히 브리핑해줘." → "각각의 변경사항에 대해서도 간단히 코드 스니펫으로 보여줘. 글만으로는 잘 이해가 안가." → "주석을 추가하는 것 뿐인데 왜 고치는게 좋다는거야? 주석이 하는 일은 없잖아." → "있으면 좋긴 하지만, 오버 엔지니어링 스러운 것들은 제거 해줘. 그러면 1, 2번 사항만 남나?" → "리뷰 반영된 것 같은데 체크하고 내가 approve 해도 될지 알려줄래?"
- [윤유상, 10-21] (a race the flow tests found right after matching) "의도된 것은 아닌지 재검토 후에 짧게 문제상황과 고치려는 코드를 설명해줘." → "변경을 했을 때, API가 과도하게 기다린다거나 그런 문제점은 없어?"
- [윤유상, 10-21] (moving the main server's remaining `new Date()` reads to `CLOCK`; the second prompt was sent unfinished) "기존 브랜치 force push gㅏ자. 그런데 지금 너가 하려는 수정은 테스트 코드가 아니라 실제 서비스 코드에 CLOCK을 사용하는거야? 왜?" → "CLOCK의 장점이 뭐야? 나는 typescript 개발을 할 때, new Date" → "그런데 지금 서비스 코드에 CLOCK을 넣는단고 한거 아니었어?" → "그러니까 저게 좀 마음에 안드는데"

## Deployment and infrastructure

- [윤유상, 10-17] (on the course's server setup) "[수업 서버 안내 스프레드시트 첨부] 해당 설계가 최선인가? 나는 이전에 회사에서 일할 때, aws kubernetes, github action 기반 ci/cd를 했었는데, 그럴 환경이 안 되는 건가?"
- [윤유상, 10-21] (whether the Dev Server should pull CI-built images; ended with keeping builds on the server, because the images would have had to be public) "/grill-me 서버 배포와 관련하여 리뷰 과정에서 이미지를 사용하면 더 적절하다고 생각이 들었는데, 관련해서 너도 한번 리뷰 해볼래?" → "결국 하려는게 해당 이미지를 공개화하는거지? 그러면 아무나 우리 이미지를 가져다가 쓸 수 있게 되는거야?" → "애매하네. 딱히 공개하고 싶은 마음은 없기는 해. 그러면 어떻게 해야하지?" → "그냥 현재 방식을 유지하자 그러면. 해당 서버 배포 작업은 언제 작업이 끝났고, 언제 머지되었지?"
- [윤유상, 10-21] (grilling the AWS Production design, A01) "/grill-with-docs 현재 서비스를 AWS kubernetes로 올리려고 생각중이야. 4명이서 할거고, 두명만 200달러만치의 자금이 존재해. Terraform을 이용해서 관리를 할거야. 그 외에도 lens라던가 kubectx, kubectl 등 해야 할 작업이 있을 것이라고 생각이 들어. 함께 정리를 해서 AWS 배포 CI/CD를 구축해보자. AWS ECR을 포함한 CI/CD 파이프라인 구축이 목표야." → "Q1. AWS는 하나의 서버만 올리고 싶어.(Dev/Prod 구분 없이). 학교 서버는 그대로 두어도 돼. AWS에 올리는 것을 PROD처럼 생각하자. commit tag 기반으로 할거야.

  Q2.  AWS 신규 계정 크레딧(가입 시 $100, 활동 보상으로 최대 $100 추가)이 맞아. 그 뒤에는 카드로 결제할 생각은 하고 있어.

  Q3. 나중에 깃헙 레포 어드민 권한을 받을 서야. (a)로 하자.

  Q4. (a)

  Q5. (a)

  Q6. 우선은 초대 링크 기능은 drop할거야. 그러면 어떻게 해야하지?" → "(a) RDS를 사용할건데, 배포 때 스냅샷을 찍는 등 오버 엔지니어링 및 대학교 수업 수준에서 과도한 것은 넣고 싶지 않아." → "ALB가 최신 아닌가? 쓰고 싶어. 그리고 AWS를 사용하면 Caddy는 제거할 것으로 기대하고 있어."
- [윤유상, 10-22] (closing the same grilling) "아예 사이트 접근 자체를 특정 사람만으로 한정하고 싶어. 가능해?" → "(b)를 하고 싶어. 너무 번거롭지 않았으면 좋겠어. 그런데 어떤 계정만 통과시킬지는 어떻게 알지? CloudFlare 같은 것을 도입해야 하나?" → "노드는 t4g.small로 바꾸고, 궁금한 것은 현재는 AZ를 1개만 하고 나중에 2개로 확장하는 것이 간단한 작업인지 알고 싶어." → "t4g.small을 반영한 정리로 확정할게. ADR 0006과 spec을 작성해줘." → "admin site에 health랑 ready를 따로 만들어야 하지 않나? sign-in을 대체로 사용한다는 것은 이상하고 정확한 목정성에 맞게 사용하고 싶어. 그리고 궁금한게 lens 등은 무료야? 앞으로 어떻게 관리를 해야해?" → "어차피 한번에 구현되었으면 하는데, 그냥 하나의 티켓으로 가능하려나? 아니면 일단 쪼개고 결정해?"
- [윤유상, 10-22] (after the spec PR #109 was approved) "승인되었어. 내가 직접 머지할게. 그런데 PR template이 왜 우리의 레포지토리 template을 안따르지? 왜 그랬어?" → "CI가 오래걸리고 있어. approve를 받았으니 미리 구현을 시작하고 추후 리베이스 하자. 어떻게 새 세션에서 시작하면 돼?" → (the agent had started the implementation session by itself) "마음대로 시작하면 어떡해. Ultracode 쓰고 싶은데"
- [윤유상, 10-22] (the implementation run, PR #112) "/implement-spec .scratch/iteration-2/A01-aws-production/spec.md ultracode

  - 통합 브랜치는 2.0/A01-aws-production으로 하고, 2.0/aws-production-spec(57925e5)에서 만들어줘.
  - 문서 PR #109는 승인됐지만 아직 머지 전이야. 내가 머지했다고 말하면 git fetch origin && git rebase --onto origin/2.0/Main 57925e5 2.0/A01-aws-production으로 리베이스하고, 그 브랜치만 --force-with-lease로 push해줘.
  - 구현 PR은 내가 요청할 때만 열어줘. 본문은 .github/pull_request_template.md의 제목들을 채우고, PR 제목 끝에 (A01)을 붙여줘.
  - 이 환경에는 AWS 자격증명이 없어. 실제 계정을 대상으로 aws, terraform plan/apply, kubectl 명령은 절대 실행하지 마. 티켓 03의 사람 단계와 티켓 08에 이르면 멈추고, 사람이 해야 할 일을 알려줘.
  - terraform fmt와 validate는 로컬에 설치된 Terraform(1.16.6)으로 돌려줘.
  - 커밋 제목 끝에는 (A01)을 붙여줘."
- [윤유상, 10-22] "한가지 궁금한게 있는데, main db랑 match db를 반드시 분리하는 것이 좋은가? 한 db에 테이블만 다르게 쓰면 안되나?"
- [윤유상, 10-22] "우선 내가 잊은게 있는데, 우리 태그도 snunow/YY.MM.DD-N으로 하고 싶어. 우리도 같은 ref면 진행중인 배포를 취소하자. 추가적으로 우리는 MSA 패턴의 서버라서 우리도 서버별로 배포를 하고 싶어. 태그를 snunow-main, snunow-worker 이런식으로 구분해야 하나 싶어." → "작업을 빠르게 할 수는 없을까? 어려운 일을 시킨 것 같지는 않아서"
- [윤유상, 10-22] (setting up the database on the cluster) "그런데 DB 연결을 할 때, 그냥 main-server만 다 되게 하거나 그러면 안되나? ACL이나 security group 같은 것으로 . 현재 세팅이 정성적이고 권장되는건가?" → "NetworkPolicy 까지는 과하다고 생각해 아니면 넣어야 한다고 생각해? 우리는 가장 정성적인 방법으로 서버를 세팅하고 싶어." → "그냥 처음부터 제대로 하고 끝내고 싶은 마음이 있는데?"
- [윤유상, 10-22] "그런데 현재 이미 DB에 등록했다매. 그런데 왜 SSM parameter로 넣어야 하는 것이고, 이게 ssm parameter의 성격에 맞는 값이야?" → "그런데 worker token 이런게 필요한가? 그냥 각각의 pod들끼리 ACL security group을 강제하면 되는 것 아닌가."
- [윤유상, 10-22] (comparing the change with a server deployed at a former company) "궁금한게 \"[전 회사 worker-server의 로컬 경로]\"랑 어떤 차이가 있는거야? 왜 [같은 경로]에는 없는 변경사항들이 존재하는거야? Dockerfile 등등" → "우리도 helm 차트에 환경별 values를 사용하면 안되는거야?"
- [윤유상, 10-22] "그리고 현재 node의 메모리 상태를 좀 점검해줄래? 확실히 좀 작은 것을 쓰니까 빠듯 한 것 같긴 한데 좀 계산을 해주고, 당분간 4명이서는 이것을 계속 활용할 수 있을지 알려줘"

## Documentation

- [윤유상, 10-22] "session exporter 관련해서 한번 알아봐줄래? github에 iteration2 prompt log 문서도 올려줘"
