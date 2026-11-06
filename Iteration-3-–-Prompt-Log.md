# SNU Now: Iteration 3 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 3](AI-Collaboration-Report-–-Iteration-3).

Prompts sent to Claude Code during Iteration 3 (2026-10-24 ~ 2026-11-06), quoted verbatim, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

## Spec, scoping and working rules

- [김태현, 10-26, P04] (the ultracode run of the P4 and P5 prestudy; cut here) "@"p04-p05-prestudy/brief.md"
  ultracode
  첨부한 brief.md를 끝까지 읽고, 그 브리프가 정의한 P4·P5 사전조사를 해 줘. …

  * 범위는 조사뿐이다. 구현, 커밋, 코드 변경은 하지 않고 저장소 안에는 아무 파일도 쓰지 않는다. 브리프 §0의 규칙(에이전트 행동)을 지키고, §5의 제약(제품 결정과 PM의 전제)에 맞는 안만 낸다.
  * P4와 P5는 별개 작업이므로 보고서를 따로 쓴다. …
  * 에이전트를 나눌 때는 예를 들어 학과 홈페이지 Source 조사, 이동시간 정답 데이터(도보+셔틀), 셔틀 모델링, 수집 AI 모듈, 중복 판별, 메트릭 설계(P4용·P5용)를 서로 다른 에이전트가 맡고, 실현 가능성·일정(11-01, 11-04, 11-05, 11-06)·수업 규칙(브리프 §1.2) 적합성 관점의 검증 에이전트가 결과를 반박해 본 뒤 합친다. 다른 에이전트의 결론은 출처로 확인한다.
  * 사실과 판단을 구분하고 출처를 `[S#]`로 단다. 확인한 날짜를 적는다. 모르면 모른다고 쓴다."
- [김태현, 10-27, P04] (the `/grilling` that started the P04 spec; cut here) "/grilling iteration3의 P4 스펙을 정하려고 해. 너는 나를 grill해서 스펙을 정하고, 마지막에 spec.md를 써. 아래는 내 의도와 지금 상태야.

  \## 나와 이 작업
  …
  - 11-01까지의 범위
    - 두 기능의 구현.
    - base metric: 두 시나리오마다 무엇을 잴지, 그걸 잴 고정 데이터, threshold, 재는 방법을 정해서 P8 freeze 전에 커밋한다.
    - 측정 run과 개선은 11-01 뒤의 일이야(P11 개선, P22 설계 문서로 이어진다).
  …
  \## 정보
  - 코드베이스는 자유롭게 읽고, 필요하면 새로 조사해도 돼. 코드에서 찾을 수 있는 사실은 나에게 묻지 말고 직접 찾아.
  - `p04-p05-prestudy/` 폴더(안의 파일 전부)와 메모리 `p04-p05-prestudy-brief.md`는 열지 마. … 아직 읽지 않은 문서대로 스펙이 정해지는 걸 막고 맥락을 가볍게 두려고, 일부러 너에게 넘기지 않는 거야.
  …
  - grill이 끝나서 내가 "이해가 맞다"고 확인하면 내가 `/to-spec`을 부른다. 그 전에는 spec.md를 쓰지 마."
- [김태현, 10-27, P04] (answers to the grilling, with the walking table spelled out; cut here) "Q1. (b)로 갈거야, 만약 각 feature들에서 공통으로 원하는 툴이 있다면 이건 같은 툴을 feature들에 복사해서 넣어놓는 식으로 사용하는걸 생각중이야.
  Q2. 상태라벨을 이 task에서 따로 사용하지 않을 예정이야, 에브리타임 앱처럼 서로 등록된(친구요청과 수락으로) 친구간의 시간표는 개인정보로 취급하기보다 서로에게 공개해도 되는 정보로 취급할거야. …

  * 표: 모든 Place 쌍의 도보 시간을 미리 스크립트로 계산해 Place×Place 표 하나로 저장한다. 서버는 요청 때 이 표에서 찾기만 한다. …
  * 거리 외 정보는 고도 차 하나: … 도착지가 더 높을 때만 10 m당 0.5분을 더하고(Tobler 공식 수준), 내려갈 때는 더하지 않는다. 계단은 따로 모델링하지 않는다.
  …
  * 정확도 측정: 표의 정확도는 11-01 뒤에 미리 커밋한 시험용 쌍을 실제로 걸어서 잰다(스톱워치, 걸린 시간·걷는 사람·날짜와 시각만 기록). …
  …
  Q8. 추천대로 하되, 정답 초안은 판정 코드를 볼 수 없는 별도 세션의 에이전트가 규칙문서, 세계, fixture만 보고 풀이과정과 함께 쓸거야. 사람 한명이 검토하고, 메뉴나 board처럼 뜻을 판단하는 라벨은 사람이 정해.
  …
  Q12. "운동만", "면 빼고"는 예시야 조건 해석은 모델이 하고, 조건별 코드나 키워드 목록, 단어별 프롬프트 힌트는 두지 않을거야. …"
- [김태현, 10-27, P04] (answers to the second round of the grilling; cut here) "…
  Q15. #127PR에 관련 내용이 있을 수 있을 것 같애, 이건 아직 구현 전 내용이거든? 스펙이랑 티켓만 있을텐데 이거 읽고 재판단해서 다시 물어봐
  Q16. 행사에는 Place가 없고 좌표만 있을거야. sub quest도 placeID가 null이야. 표를 쓰려면 PlaceLookup으로 좌표를 Place에 이어야 해. (맞는지 확인해)
  …
  Q18. 맞아, 그리고 시간표 없는 친구는 그냥 전체를 빈 시간으로 따지고 해줘. 시간표에 아무 시간표가 들어가있지 않은건 모든 시간을 빈 시간(공강)으로 인식하고 계산하는거야
  …
  Q22. 응, 셔틀 운행 시간에만 이 데이터를 쌓자. 아마 제2공학관이랑 정문에서 비정상적으로 오래 서있을 수도있는데, 일단은 인지만 하고 데이터를 보고 판단하면 되니까 쌓아야돼 …"
- [김태현, 10-28, P04] (reconsidered the shuttle data, and asked whether a grid could replace the Place pairs) "두 가지를 다시 고려하고 싶어

  1. 셔틀을 크롤링해서 보여주는 우리 코드에는 문제가 없는데, 소스쪽인 학교에서 제공해주는 서비스 자체가 실제와 거의 맞지 않아, … 셔틀쪽은 그냥 고정 데이터를 평균적으로 계산해서 직접 채워넣어서 사용하고 평가와 techdepth로는 쓰기 어렵다는 판단이야.
  2. 이거에 대한 조사를 좀 해줬으면 좋겠는데, 지금은 place x place를 하려고 하잖아. 차라리 우리학교 맵 전체 폴리곤을 직사각형 정도로 n by m grid로 나누고 각 그리드의 중앙을 잡은 다음, 그거끼리의 이동시간을 따져서 채워넣는건 어떻게 생각하는지. 오차가 어느정도 날지, 평가 방식과 tech depth를 비슷한 수준으로 보여줄 수 있는 방법이 있을지 조사해줘. …

  1번은 사실 거의 확정인데 한번 판단만 해보고, 2번은 관련해서 조사해서 너의 의견을 전달해줘."
- [김태현, 10-31, P04] (the `/to-tickets` for P04, with the five tickets laid out in advance; cut here) "/to-tickets .scratch/iteration-3/P04-free-time-meals-parties/spec.md

  … spec은 최종이야. 정해진 내용을 다시 묻거나 고치지 마. spec에서 모순을 찾으면 고치지 말고 나에게 알려 줘.
  …
  \## 지켜야 할 것

  - **공강은 chat에 합친다.** 라우터도 별도 Feature도 없어. 새 도구 5개는 자기 모듈에 두고 chat의 도구 목록에 이름만 올려. …
  - **셔틀 수집은 Dev Server에서만** 해. AWS Production에는 영향이 없어야 해.
  - **오버엔지니어링은 하지 않는다.** spec에 없는 장치, 명령, 테스트는 더하지 마. 특히 같은 판정을 여러 번 테스트하지 말고, spec의 Testing Decisions를 티켓별로 나눠 넣어.
  - **사람이 하는 일은 그 항목에 표시해 줘:** 수집기 설치(학교망), 라벨 검토와 TA 상의, 실제 모델 실행 전 비용 확인, 수집 뒤 CSV 가져오기.
  …
  - **누락 확인.** 다 쓰고 나서 spec의 Implementation Decisions, Testing Decisions, Evaluation plan, Documentation의 항목 하나하나가 어느 티켓의 acceptance criteria에 들어갔는지 대조해. 빠진 게 있으면 알려 줘."
- [김태현, 11-03, P15] (the `/to-tickets` for HE preparation, with the APK deadline first) "/to-tickets .scratch/iteration-3/P15-he-preparation/spec.md
  - HE 워크트리 .claude/worktrees/he (브랜치 3.0/P15-he)에서 작업하고, 티켓은 같은 폴더의 issues/NN-&lt;slug&gt;.md로 써 줘. 메인 체크아웃에는 아무것도 쓰지 마.
  - 순서: APK에 들어가는 앱 변경 티켓이 APK 빌드 티켓보다 먼저 오게 해 줘. APK 제출 마감은 오늘 23:59이고, 서버 쪽은 HE 전까지 고칠 수 있어.
  - 원격에 영향을 주는 단계(origin push, swpp-b에서 키 복사, swpp-a 서버 작업)는 해당 티켓 안에 내 확인을 받고 하는 단계로 적어 줘.
  - 스펙에 없는 변경, 3.0/Main에 없는 기능, P07을 대신하는 것은 넣지 마.
  - 형식: 기존 티켓처럼 영어로, 각 티켓에 Status: ready-for-agent. 다 쓰면 커밋하지 말고 먼저 보여 줘."
- [김태현, 11-05, P11] (started the P11 grilling with a stricter walking criterion, before any improvement run) "작업 자체는 grilling을 통해서 할거야, 일단 30쌍 도보 데이터, 13쌍 도보데이터, 셔틀 실측 데이터는 너가 확인할 수 있는거고, 프로젝트 평가 기준에 맞게 일단 eval을 한번 돌린 결과를 저장해놓고 개선 후에 다시 보여줄 수 있도록 계획을 짜야 할거야. 하나 고민중인건 도보 MAE를 계산할때 지금 30쌍 실측 데이터를 보면 5분 이내의 값이 많아서 +-2분으로 하면 이런 것들이 대부분 통과되거든? 그래서 기준을 좀더 strict 하게 min(+-25%오차, +-2분) 이 기준으로 바꿀 생각을 하고 있어,아직 평가 전이니 바꿔서 커밋하고 돌려도 될것 같고, 평가를 했다면(기록이 남아버렸다면) 그냥 이런 이유때문에 기준을 더 strict하게 바꾸고 재측정했다. 이런식으로 이어나가도 될 것 같아. 일단 내가 전달해줄 건 여기까지고, 기반으로 /grilling 을 시작하자. 목표는 그릴링 후 to-spec으로 스펙을 작성할 수 있게 하는거야"

## Implementation and design

- [김태현, 10-28, P04] (many matching parties: show five, and narrow the rest by asking) "이건 추가적인 내용인데, 파티나 행사의 경우 소스가 늘어나면 시간이 되는 가짓수는 정말 많이 늘어날 거잖아, 이 경우에 대해 생각해놓은게 있나? 예를들어 5가지 정도는 그냥 보여주지만, 그보다 많을 경우 카드 제안이 아니라 카드 안에서도 스크롤할 수 있게 한다든가, 기본적으로 다섯개를 보여주지만 사용자에게 전체 가능한 개수를 알려준 후 원하는 조건을 말해주면 좀더 줄여주겠다는 문구를 안내한다던지 같은 것들, 이 경우라면 줄여줄땐 일단 다른 알고리즘이나 규칙 없이 그냥 AI가 받은 것들 안에서 스스로 걸러내서 대답하게 하고싶긴 한데."
- [김태현, 10-28, P04] (a 파티 만들기 button on the 공강에 밥 card, passed on to the spec session) "응 위 내용을 전달해줘. 그리고 추가로 공강에 밥 보드에 파티 만들기 버튼이 생겼으면 좋겠네, 누르면 바로 파티를 만드는 보드로 넘어가고, 기본 값들은 전부 채워지고(제목은 알아서, 장소는 당연히 식당 있는 장소, 초대할 친구도 채워져 있고, 시간은 그냥 셋다 비는 시간이 있으니 추천대로 채워지도록 할게, 필요하면 사용자가 수정할테니까) 필요하면 사용자가 수정해서 바로 만들기버튼만 누르면 그것들로 친구들에게도 자동으로 초대가 가도록. 이것도 본 세션에 전달해줘"
- [김태현, 10-31, P04] (the `/implement-spec` for the five P04 tickets, one branch and one PR per ticket; cut here) "/implement-spec .scratch/iteration-3/P04-free-time-meals-parties/spec.md

  Iteration 3 P4(공강 파티, 공강에 밥)의 티켓 5개를 이 세션 하나로 구현해 줘. …

  **통합 브랜치는 만들지 마.** …
  - 01, 02, 03은 동시에 시작해. 04는 01과 03의 PR이 열린 뒤에, 05는 04의 PR이 열린 뒤에 시작해.
  - 04와 05의 PR에는 앞선 티켓의 변경이 같이 보여. 그래서 draft로 열고, 본문 맨 위에 먼저 머지할 PR과 이 티켓만의 diff를 보는 compare 링크를 적어.
  …
  티켓 03의 라벨 초안은 네가 따로 띄운 새 서브에이전트가 써. 규칙 문서, 세계, fixture, 케이스의 질문만 읽게 하고, 초안을 쓴 모델과 날짜를 기록해.

  \## 하지 않는 것
  …
  - 실제 모델을 부르는 실행은 하지 마. baseline, 회귀 3번, P4 suite 3번은 사람이 비용을 확인한 뒤에 돌려.
  - Dev Server와 AWS Production에는 접속하지 마. 수집기 설치는 사람이 해. …"
- [김태현, 11-05, P11] (the `/implement` for the seven P11 tickets; cut here) "/implement .scratch/iteration-3/P11-free-time-meals-parties-improve/spec.md 의 티켓 01–07 (issues/)

  먼저 Skill tool로 `karpathy-guidelines`를 불러서 작업 내내 따라. …
  - 동결된 평가(케이스, 라벨, world, travel fixture, holdout, 임계값, 회귀 규칙, 셔틀 metric과 cleaning rule)는 건드리지 마.
  - 티켓과 실제가 안 맞으면(예: 01이 기록된 11-02 숫자를 재현하지 못함, derive가 R1에서 멈춤) 숫자나 규칙을 맞추려 고치지 말고 그 갈래만 멈춘 뒤 원인을 적고 나머지를 계속해.
  …
  - D: 티켓 04–06. X(브랜치를 딸 때의 3.0/Main tip)에서 딴 한 브랜치. 개선 후 세트가 끝날 때까지 3.0/Main merge 금지, 끝나면 merge하고 PR.
  …
  - 실제 모델 실행: 매번 명령, 커밋, 설정, 예상 비용을 스펙과 남은 예산에 맞춰 확인한 뒤 묻지 않고 진행해. …
    - 총 USD 10을 넘게 될 실행만 멈추고 나한테 물어봐. …"


## Testing and verification

- [김태현, 11-01, P04] (asked whether the metric could show improvement and technical depth at all) "이거 metric 자체를 좀 평가리뷰해봐, 이것들로 개선과 technical depth를 보여줄만 한지. 기록을 남기고 하는과정에서 실제로 의미가 있는 과정일지"
- [김태현, 11-01, P04] (an artifact with start and stop buttons for the 30 test walks) "도보 측정하는거, 아티팩트로 만들어서 뭐 출발할때랑 도착할때 버튼 눌러주면 알아서 기록 남도록 해줄 수 있나? 30쌍, 내가 일일이 보고 타이핑해서 기록 남기지 않고"
- [김태현, 11-01, P04] (the label review as an artifact, with the world's parties shown)
  "응 수정한다는건 전부 반영해주고, 라벨 검토는 총 40개인가? 7개 포함해서 전부다 아티팩트로 만들어서 보내줘봐, 너가 매긴 결과까지 포함해서 검토할게, 그게 더 정확하지?"
  "지금 아티팩트에 내가 판단하기에 정보가 부족하지 않아? 일단 이 세계에서 각 파티들에 대한 정보도 필요한걱 ㅏㅌ은데, 어떻게 생각해. 그래야 내가 이게 정답인지 틀린지를 알지"
- [김태현, 11-01, P04] (a review of #160 that checked whether the scoring code changed) "이제 #160 동일하게 PR 설명하고 리뷰해줘. 베이스 맞춰야 되면 맞추고, 그리고 특별히 혹시 160 구현 내용이 채점코드를 바꾸는지 알려줘. 메트릭 비교때문에."
- [김태현, 11-04, P04] (the ±2-minute walking criterion passed almost every short walk)
  "근데 +- 2분안이라고 하는데, 이거 실측값중에 애초에 걸리는 시간이 5분 이내인것도 많지 않아? 기억상 2~3분 데이터도 많은걸로 아는데, 그럼 걔네는 합격 범주가 15분 걸리고 이런 쌍에 비교해서 거의 무조건 합격하는 쪽 아니야?"
  "상대오차로 수정하고 싶은데, 아직 평가를 돌리진 않았잖아, 그니까 개선 테스트를 돌리진 않았잖아? 실측하고 그걸로 비교하기만 한거지, 이거 적용해도 문제 없지 않나?"
- [김태현, 11-05, P11] (measured at the branch point and after the change, apart from other AI work) "그 다른 ai를 건드리는 것들이랑 섞여서 평가 기준이 달라지지 않도록 평가는 브랜치를 판 시점, 그리고 개선을 한 시점 이렇게 하는거 맞지?"

## Build, deployment and infrastructure

- [김태현, 11-03, P15] (a separate HE branch that touches no other branch or server) "지금 열린 PR이 P07 내용이거든? 이건 일단 제외하고 지금 3.0/Main에서 HE용 브랜치 따서 작업 시작하자, HE 브랜치에서만 작업할거고, 기존에 사용하고 있는 브랜치들이나 서버에는 아무 영향도 안줄거야 이번 작업으로, 나중에 P07이 리뷰 후에 머지되면 추후에 Main에서 HE로 한번더 머지해서 기능들 구현한거 가져올 수도 있고, 아니면 그냥  이상태로 HE 진행할거야, HE에는 P07 없어도 평가에 무리가 없을거라고 생각돼서.
  그럼 이제 계획 브리핑해봐"

- [김태현, 11-03, P15] (the `/implement-spec` for the HE branch, with no PRs; cut here) "/implement-spec .scratch/iteration-3/P15-he-preparation/spec.md 과 같은 폴더의 issues/01~07
  - … 통합 브랜치는 이미 있는 3.0/P15-he야. 새로 만들지 말고, 메인 체크아웃과 다른 브랜치는 건드리지 마.
  - PR 없음: 티켓마다 subagent가 .claude/worktrees/he-&lt;NN&gt; 워크트리의 자기 브랜치에서 구현하고, 3.0/P15-he에 머지해서 커밋을 쌓아. rebase와 force push는 하지 마.
  - 순서: APK 마감이 오늘 23:59라서 01과 02를 먼저 동시에 진행하고, … APK가 마감에 늦을 것 같으면 바로 알려 줘.
  - 내 확인: 04와 06의 'Steps that wait for the PM's word'(origin push, swpp-a bootstrap, swpp-b 키 복사, 첫 배포와 수집, he-seed 실행)는 subagent에게 맡기지 말고 메인 세션에서 하나씩 나한테 묻고 진행해. 키 값은 절대 출력하지 마. …"
- [김태현, 11-03, P04] (stopped the shuttle collector and pulled its logs before leaving the campus network) "@"SWPP/"
  이제 19시 넘었으니 끊어줘, 수집기도 아예 멈추고, 기록된 셔틀관련 로그 파일들 전부 가져와서 내 로컬에 저장해, 첨부한 폴더 경로에 폴더 하나 만들어서 거기에 데이터 담아줘, 크기가 너무 크면 압축해주고."

## Documentation and communication

- [김태현, 11-06, Docs] (the update rules for the Requirements and Specifications) "일단 지금 문서의 상태를 확인했어, 지금 문서는 iteration2 종료 시점에 업데이트한 상태 그대로고, 내가 하려는건 이 문서를 업데이트 하는거야. 업데이트 조건은 다음과 같아.

  1. 현재 시점 기준으로 업데이트함 (기능 추가, 이후 계획, 현재 구현 상태 등등), 새롭게 생긴 유저시나리오가 있을 수도 있고, iter2땐 안되지만 지금은 되는 것 등등이 반영이 되어야 함
  2. 당연히 drop하거나 지금 코드 베이스에 없는 설명이 들어가있다면 삭제가 되어야 함.
  3. 모든 문서의 설명과 글도 현재 시점 기준으로 업데이트를 함
  4. 구조 자체는 바꾸지 않음 (섹션, 큰 틀)

  이 조건에 맞게 업데이트를 해줘. … 하다가 헷갈리거나 내 판단/허락이 필요하다고 생각되는 부분은 우선적으로 나한테 물어보고 작업해."


## Planning, meetings and presentations

- [김태현, 10-26, Schedule] (split P4 and P5 into one Assistant task per user scenario) "우리 스케줄에 좀 변경을 줄거야, 어떻게 할건지 말해줄게.
  P4와 P5를 합친다음에 더 세분화할거야, user scenario별로 구현할 AI feature를 구체화했거든, 그 단위로 task를 나눌거야.
  A. 공강에 밥 + 공강에 파티
  B. 갈수 있는 행사에 있으면 합류 + 없으면 모집 (중복 판단)
  C. 새내기 패키지 + 관정 예약
  D. 쓸수록 똑똑해지는 입력
  이렇게인데, 전부 AI assistant에 관련된 task이고 구현 방법과 내용은 따로 구체화를 할거라서 너가 신경쓰지 않아도 돼. …"
- [김태현, 11-02, P15] (started HE preparation with a first plan; the course notice is cut here) "@"Week10/Week 10. HE Template.xlsx"
  P15 HE 준비를 하려고 해, …
  1. HE용 서버는 지금 받은 서버중에 안쓰고 있는 swpp-a 학교 서버를 사용한다. 지금 아무것도 안올라가 있는데, HE 용으로 브랜치를 3.0/Main에서 파고 데모데이터나 HE 전용 테스트 계정 등을 넣는 작업을 해서, 해당 브랜치를 swpp-a 서버에 올려 HE에 사용한다.
  …
  3. … 기본적으로 파티들은 데모데이터로 만들생각이다. 셔틀과 행사는 수집이 잘 작동하기에 그대로 사용하고, 파티와 친구, 각 친구들의 가짜 시간표, 데모 테스트 계정들의 시간표까지는 가짜로 채워넣을 생각이다.
  4. … 이게 아닌 테스트 계정을 사용해야 하는데, 그럼 우리 앱의 기존 로직을 살짝 틀어서 우회하거나 해당 브랜치에서만 로그인 시스템을 좀 바꾼다거나 해야할 것 같은데 이거에 대해서는 논의가 필요하다.

  여기까지 내용 기반으로 /grill-with-docs 해줘. 목표는 작업을 시작하기 위해 나와 너의 이해관계를 맞추고 스펙을 구체화, 확정하는거야."
