# SNU Now: Iteration 4 – Prompt Log

> **Placeholder (2026-11-20):** this page was made for Iteration 4 and still holds Iteration 3's content below. It is replaced when the Iteration 4 text is ready.

The full prompt log behind the [AI Collaboration Report – Iteration 4](AI-Collaboration-Report-–-Iteration-4).

Prompts sent to Claude Code during Iteration 3 (2026-10-24 ~ 2026-11-06), quoted verbatim, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

## Spec, scoping and working rules

- [윤유상, 10-25, Ideation] (the key features restarted from scratch before the user scenarios, then whether a Quest needs a time and a place)
  "그러면 처음부터 차근차근 생각해보자. 답변은 짧게 하도록 해줘.

  우리 앱의 key feature는 무엇이지?

  * 학교에 대한 정보, 특히나 map과 연계된 정보들을 시각적으로 제시 ex. 학식, 셔틀, 행사
     * 위에다가 추가하여 새내기 전용 패키지, 고인물 전용 패키지 등을 제공
  * 친한 친구와 위치를 공유하여 서로 시간이 빌 때, 같이 점심, 저녁을 먹는 등의 interaction
  * 학교에서 하고 있는 행사에 같이 갈 사람을 모집하거나 행사가 아니더라도 직접 모집글을 올려서 모르는 사람과도 파티를 형성하여 퀘스트를 하기
  * 이것을 전부 AI assistant로 integrate

  이렇게 정리하면 될까?"
  "퀘스트라고 해서 반드시 장소와 시간이 필수적으로 정해져야 하나? 학생증 찾아가기 처럼 시간이 없는 퀘스트(todo 느낌)도 있을 수 있고, 또 뭐가 있을 수 있지? 아무튼 우리 코드에서는 어떻게 되어 있지?"
- [김태현, 10-26, P04] (the ultracode run of the P4 and P5 prestudy) "@"p04-p05-prestudy/brief.md"
  ultracode
  첨부한 brief.md를 끝까지 읽고, 그 브리프가 정의한 P4·P5 사전조사를 해 줘. 브리프 폴더는 저장소 밖에 있고 `.scratch/research/friend-state-inference.md`는 git에 없으니, 이 세션은 저장소 `swpp-2026-project-team-09`의 메인 체크아웃(`2.0/Main`)에서 돌리고 워크트리를 만들지 않는다.

  * 범위는 조사뿐이다. 구현, 커밋, 코드 변경은 하지 않고 저장소 안에는 아무 파일도 쓰지 않는다. 브리프 §0의 규칙(에이전트 행동)을 지키고, §5의 제약(제품 결정과 PM의 전제)에 맞는 안만 낸다.
  * P4와 P5는 별개 작업이므로 보고서를 따로 쓴다.
     * `p04-p05-prestudy/P04-free-time-meals-parties.md`
     * `p04-p05-prestudy/P05-join-or-recruit.md`
  각 보고서는 브리프 §6의 형식을 따르고, §2.4(P4)와 §3.4(P5)의 질문 하나하나에 답하거나 "미확인"으로 표시한다. 두 보고서 사이의 경계는 §2.4 Q9와 §3.4 Q7이 정한다.
  * 조사 순서: (1) 브리프 §4와 `p04-p05-prestudy/codebase-map-2026-10-26.md`의 파일 포인터로 코드베이스 현황을 직접 확인한다(두 문서의 사실도 다시 검증한다). (2) 저장소의 리서치 노트 `.scratch/research/external-sources.md`, `public-building-outlines.md`, `friend-state-inference.md`(비공개, 팀 결정 아님)와 `.scratch/iteration-1/P07-campus-feeds/`, `.scratch/iteration-2/P07-ai-activity-chat/`, `.scratch/iteration-2/P19-ai-metric/`의 스펙과 티켓을 읽는다. (3) 외부: 학부·학과 공식 홈페이지의 게시판 구조(§3.4 Q1의 한도 안에서), 행샤(wafflestudio/hangsha-server, main 브랜치) 저장소, Kakao 도보 API 문서와 약관, 교내 셔틀 운행 정보, 그리고 논문·사례: LLM 구조화 추출의 필드별 정확도 측정, 행사·엔티티 중복 판별(쌍 F1, 2인 라벨링 일치도), 캠퍼스 보행 시간 추정과 경사·계단 보정, 셔틀 정류장 간 소요시간 추정.
  * 에이전트를 나눌 때는 예를 들어 학과 홈페이지 Source 조사, 이동시간 정답 데이터(도보+셔틀), 셔틀 모델링, 수집 AI 모듈, 중복 판별, 메트릭 설계(P4용·P5용)를 서로 다른 에이전트가 맡고, 실현 가능성·일정(11-01, 11-04, 11-05, 11-06)·수업 규칙(브리프 §1.2) 적합성 관점의 검증 에이전트가 결과를 반박해 본 뒤 합친다. 다른 에이전트의 결론은 출처로 확인한다.
  * 사실과 판단을 구분하고 출처를 `[S#]`로 단다. 확인한 날짜를 적는다. 모르면 모른다고 쓴다."
- [안진영, 10-26, P03] (asked for an explanation and a plan before the OTA spec; the attached guide is from another project; lightly edited) "일단 OTA를 구현하고 싶어. 이제 백엔드 서버뿐만 아니라 어떤 코드든 merge되면 내 앱이 지금 코드가 최신인지 확인하고, 아니면 서버나 remote에서 코드를 받아와서 자동 업데이트가 되도록 구현하는 거야. 일단 설명과 계획을 짜 줘. … 지금은 merge할 때 tag를 달아 주면 GitHub Actions에서 이미지를 빌드해서 AWS 서버로 보내 준다고 하는데, 그 과정도 확인해 줘."
- [안진영, 10-26, [#127](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/127)] (the `/grill-me` that started the P03 spec) "… 이거에 따르면 iter3의 P3이야. 이제 /grill-me P3의 spec을 만들어 보자."
- [안진영, 10-26, [#127](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/127)] (during the P03 grilling: a JavaScript-only change needs no new build; lightly edited) "우리가 JS만 바꿀 때는 새로운 release가 안 나와도 되는 거 아냐? 빌드는 오래 걸리니 굳이 할 필요 없고, iOS는 불가능하기도 하고. 그러면 원래 convention은 JS 코드만 바뀔 때 버전을 올리지 않는 거야?"
- [안진영, 10-26, P06] (the 관정 booking as a user scenario, in the form of the team's other scenarios; the two pasted examples are cut here; lightly edited) "관정도서관 예약 관련한 거 기억나지? 이걸 우리 앱에 넣는다면(유저가 웹뷰에서 로그인해 주면 그 뒤엔 agent가 알아서 관정 자리를 예약해 주는 거. token 같은 건 tool로만 접근하게 해서 권한을 엄격하게 막아 보안 이슈는 없앨 예정) 유저 시나리오가 어떻게 나올까? 주어진 예시를 보고 내 것도 써 줘. …"
- [윤유상, 10-26, P07] (the origin of scenario 4: an Assistant that learns campus short forms and 초성, then the research behind it; cut here)
  "… 그리고 점점 똑똑해지는 agent를 설계하고 싶어. 얘를 들면 학관(학생회관)같은 줄임말을 더 잘 알아듣게 되고, 초성 같은 것도 더 잘 알아듣게 되는 등 …"
  "평가 실행 자체는 기능에 직접적이지는 않고 기능을 평가하는 거구나. 구조화 시간 입력은 기록만 해두고 추후 좀 고민을 해보자. 이제 시나리오 4에서 스스로 똑똑해지는 방법에 대해서 조사해줄래? 어떤식으로 하면 깔끔하고 멋진 앱이 돼?"
- [김태현, 10-27, P04] (the `/grilling` that started the P04 spec) "/grilling iteration3의 P4 스펙을 정하려고 해. 너는 나를 grill해서 스펙을 정하고, 마지막에 spec.md를 써. 아래는 내 의도와 지금 상태야.

  \## 나와 이 작업
  - 나는 팀 PM이고, 스케줄 시트의 Iteration 3 P4 담당이야. P4 행: "meals and parties in free time, implement + metric", 기한 11-01.
  - P4는 아래 두 시나리오야. 둘 다 구현해. 둘은 서로 독립적이고 우선순위 차이도 없어. 다만 둘이 함께 쓸 도구나 기능이 분명히 있을 테니, 그건 공통으로 만들어.
  - 11-01까지의 범위
    - 두 기능의 구현.
    - base metric: 두 시나리오마다 무엇을 잴지, 그걸 잴 고정 데이터, threshold, 재는 방법을 정해서 P8 freeze 전에 커밋한다.
    - 측정 run과 개선은 11-01 뒤의 일이야(P11 개선, P22 설계 문서로 이어진다).
  - 시간 예산은 신경 쓰지 마.

  \## 시나리오 (내 초안, 그대로 옮김)
  아래 글은 내 초안이야. 문장 하나하나를 반박하고 고쳐도 돼.

  핵심 시나리오. 공강 파티(행사)
  "오늘 멀티코어컴퓨팅이랑 현대암호학개론 사이에 갈 수 있는 파티 있어?" 라고 물으면 내 시간표에서 그 사이의 빈 시간을 찾는다. 모집 중인 파티와 행사중에서 지금 강의실에서 걸어서나 셔틀을 이용해서 시작 전에 도착하고, 끝나고 다음 수업에 늦지 않을 수 있는 파티(행사)를 보여준다. 답에는 파티마다 이동시간을 보여주고, "운동만" 같은 추가 조건을 말하면 그 조건으로 좁힌다. 카드에서 바로 참여(or 참여신청)을 할 수 있다.

  * AI assistant: 질문을 해석하고, 조건을 채워 검색 도구를 부른다. 걸러진 결과는 이유와 함께 설명한다.
  * 계산: 내 시간표와 속한 파티를 기준으로 빈 시간을 만든다. 이동시간과 파티 시간을 고려해 참여할 수 있는지 판정한다. 강의실, 강의명, 좌표는 모델에 가지 않고 판정 결과만 간다.
  * 이동 시간 표: Kakao 도보 API는 하루 1000건이라 파티마다 부르면 쿼터를 다 쓴다. 서버에 Place x Place 이동시간 정적 표를 두고 요청마다 조회한다.
  * 평가: 시간표와 파티를 고정한 질문 세트로, 추천한 카드 집합이 정답 집합과 맞는지 잰다. 정답은 같은 시간표, 파티, 이동 시간 표로 따로 계산한다. (이동 시간 표 자체의 정확도는 실제로 걸어 본 경로와 따로 비교한다.)
  * Technical depth: 판정 자체는 단순, 도보와 셔틀을 합친 이동시간 표의 정확도

  핵심 시나리오 1. 공강에 밥
  "오늘 점심에 누구 돼?"라고 부탁하면 내 시간표의 점심 공강을 찾고, 상태를 공유한 친구 중 그 시간에 공강인 친구를 보여주며 지도에서 그 친구들이 밝게 표시된다. "민수랑 지은이랑 밥"이라고 이어 말하면 셋의 공강이 겹치는 시간을 보여주고, 그때 열린 식당을 지도와 함께 카드로 보여준다. 카드에는 오늘 메뉴와 사람별 도보 시간이 있고, 가장 멀리 걷는 사람이 짧은 순으로 정렬된다. "면 빼고"처럼 말하면 그 메뉴가 있는 식당만 남는다. 리더가 시간과 식당을 골라 점심 퀘스트를 만들고 친구를 초대한다. 수락한 친구들이 파티가 되고, 만날 때 파티를 활성화해 지도에서 서로를 찾는다.

  * AI assistant: 질문 해석, 메뉴 조건으로 식당 좁히기, 조회 결과를 문장으로, 시간·식당·초대할 친구를 채운 퀘스트 제안. 만들기와 초대는 사용자가 누른다.
  * 계산: 상태와 교집합, 시간대별 메뉴, 사람별 도보 시간(구역 간 도보 시간을 미리 계산한 표). 좌표는 모델에 가지 않는다.
  * 친구 상태: 수업 중, 공강, 오늘 수업 끝, 방해금지. 시간표가 아니라 상태만 공유한다.
  * 평가: 고정 질문 세트로 비는 친구 목록, 겹치는 시간, 메뉴 좁히기 결과, 제안의 필드가 정답과 맞는지 잰다.

  \## 다시 열지 않는 것
  - P4는 Assistant 기능이다.
  - 11-01 P8 freeze: 평가에 쓰는 세트와 threshold는 어떤 결과보다 먼저 커밋한다.
  - 11-01 뒤에 P11(평가 결과로 개선)과 P22(Assistant 설계 문서)로 이어진다.

  \## 정보
  - 코드베이스는 자유롭게 읽고, 필요하면 새로 조사해도 돼. 코드에서 찾을 수 있는 사실은 나에게 묻지 말고 직접 찾아.
  - `p04-p05-prestudy/` 폴더(안의 파일 전부)와 메모리 `p04-p05-prestudy-brief.md`는 열지 마. 사전 조사 문서는 내가 갖고 있어. 아직 읽지 않은 문서대로 스펙이 정해지는 걸 막고 맥락을 가볍게 두려고, 일부러 너에게 넘기지 않는 거야.
  - 코드 밖 사실(외부 API 약관, 쿼터, 셔틀 운행, 실측 데이터 같은 것)이 결정에 필요하면 물어봐. 내가 그 문서에서 찾아 답해 줄게.

  \## P5와의 관계
  - P5("갈 수 있는 행사가 있으면 합류, 없으면 모집", 함재현 담당)는 P4와 맞닿을 수 있어(Quest 후보 거르기, eval 세계, 공통 도구).
  - P5의 진행이나 일정은 신경 쓰지 말고 P4를 정해. P5와 맞닿는 결정이 나오면 그 자리에서 짚어만 줘. 함재현과 공유하고 같이 정하는 건 내가 해.

  \## 자리와 결과물
  - 브랜치: `origin/3.0/Main`에서 딴 `3.0/P04-spec`.
  - 결과물: `.scratch/iteration-3/P04-free-time-meals-parties/spec.md` 한 장. 티켓은 다음 세션에서 만든다.
  - grill이 끝나서 내가 "이해가 맞다"고 확인하면 내가 `/to-spec`을 부른다. 그 전에는 spec.md를 쓰지 마.
  - 형식: to-spec의 템플릿을 따르되, 첫 줄 제목, `Status:` 줄, 문체는 기존 spec과 같게 맞춘다. 쓰기 전에 `.scratch/iteration-3/P03-ota-updates/spec.md`와 `.scratch/iteration-2/` 아래 spec 한두 개를 읽어 맞춰.
  - grill 대화는 한국어로 하고, spec.md는 영어로 써. GLOSSARY.md의 용어를 그대로 써."
- [김태현, 10-27, P04] (answers to the grilling, with the walking table spelled out) "Q1. (b)로 갈거야, 만약 각 feature들에서 공통으로 원하는 툴이 있다면 이건 같은 툴을 feature들에 복사해서 넣어놓는 식으로 사용하는걸 생각중이야.
  Q2. 상태라벨을 이 task에서 따로 사용하지 않을 예정이야, 에브리타임 앱처럼 서로 등록된(친구요청과 수락으로) 친구간의 시간표는 개인정보로 취급하기보다 서로에게 공개해도 되는 정보로 취급할거야. 이걸 기반으로 할 생각이야.
  Q3. 위에서 말한 것처럼 시간표와 공강(비는시간) 정도는 친구 사이에는 공개정보 취급이야. 따로 스위치나 on/off를 두지 않을거야.
  Q4. 나머진 추천대로 하는데, 끝 시간이 없는 sub quest는 시작 후 30분까지를 기본으로 봐줘
  Q5. (A)를 가볍게 갈거야

  * 표: 모든 Place 쌍의 도보 시간을 미리 스크립트로 계산해 Place×Place 표 하나로 저장한다. 서버는 요청 때 이 표에서 찾기만 한다. 두 시나리오가 같은 표를 쓰고, 점심 쪽 "구역 간 표"는 없앤다.
  * 거리: OSM 보행로 그래프의 경로 거리를 쓴다. Place는 건물 중심점 하나뿐이라, 그 점을 40 m 안의 모든 보행로에 잇는다(문이 여러 개라고 본다). 우회 계수는 쓰지 않는다.
  * 거리 외 정보는 고도 차 하나: Place마다 위성 고도(SRTM 30 m) 값 하나를 seed에 넣는다. 도착지가 더 높을 때만 10 m당 0.5분을 더하고(Tobler 공식 수준), 내려갈 때는 더하지 않는다. 계단은 따로 모델링하지 않는다.
  * 걸음 속도와 상수: 걸음 속도와 오르막 계수는 문헌 기본값으로 시작하고, 11-01 전에 걸어서 보정하지 않는다.
  * 기준선: 직선거리×1.2 + 60 m. 상수는 측정 전에 정해서 커밋한다.
  * Kakao: `/walking-route`는 지금처럼 길 그리기에만 쓰고, 표 계산에는 쓰지 않는다.
  * 출처 표시: 기존 "지도 데이터 출처" 화면과 README의 OSM 항목에 도보 시간을 더한다. 표 파일에는 다른 OSM seed 파일처럼 ODbL 고지를 넣는다.
  * 역할: 이 표는 서버가 질문에 답할 때 읽는 운영 데이터이고, 정답이 아니다. AI 평가는 따로 freeze한 fixture를 쓴다(Q8).
  * 정확도 측정: 표의 정확도는 11-01 뒤에 미리 커밋한 시험용 쌍을 실제로 걸어서 잰다(스톱워치, 걸린 시간·걷는 사람·날짜와 시각만 기록). 시험용 쌍은 도보 15분 이하가 대부분이고, 공대 언덕(301/302) 쌍과 관악사 쌍을 반드시 넣으며, 15분 넘는 쌍도 몇 개 넣는다. 보정용 쌍은 15분 이하에서 따로 고른다. 두 목록 모두 가능하다면(커버리지가 우선) 걷는 사슬로 이어서 짠다. 한 쌍의 도착지가 다음 쌍의 출발지가 되도록. 표와 2분 넘게 차이 나는 쌍에는 간 길을 한 줄 적는다. Kakao 값과는 비교하지 않는다.


  Q6. (A)로 갈건데, 우선 이동 시간에 시간대별 최악 대기가 아니라 평균 대기로 하고 싶어.
  Q7. (B), 두 시나리오를 feature 하나로 할거라 평가 계획도 하나로 할거야. 범주는 공강 파티, 공강에 밥, 공통(되묻기, 거절, 시간표 없음 등) 으로 나눠서 시나리오별 점수가 따로 보이도록 할거야. P4 고정 세계는 하나로 하고, P19의 세계와 62개 케이스는 안건드려, 케이스마다 시각(now)를 정할 수 있게 하네스에 추가하고, threshold를 범주별로도 둘지는 그쪽 라운드에서 정할게.
  Q8. 추천대로 하되, 정답 초안은 판정 코드를 볼 수 없는 별도 세션의 에이전트가 규칙문서, 세계, fixture만 보고 풀이과정과 함께 쓸거야. 사람 한명이 검토하고, 메뉴나 board처럼 뜻을 판단하는 라벨은 사람이 정해.
  Q9. 시작 3분전 말고 1분전으로, 다음 수업 1분전 도착으로, 나머진 추천대로.
  Q10. 행사는 참여한다는 개념이 앱에 없을텐데? 그리고 굳이 그 행사에 가기 위해서 우리앱에서 뭔가를 만들고 가야하진 않잖아, 가능하다는 사실만 확인하고 갈 수 있는거니까, 따로 뭘 안해도 될거같은데.
  Q11. (c)
  Q12. "운동만", "면 빼고"는 예시야 조건 해석은 모델이 하고, 조건별 코드나 키워드 목록, 단어별 프롬프트 힌트는 두지 않을거야. 초안의 "면 뺴고처럼 말하면 그 메뉴가 있는 식당만 남는다"는 잘못 쓴 문장이고, "면 말고 먹을 게 있는 식당만 남는다"가 맞아, 평가 라벨 기준은 추천대로
  Q13. "강의명은 모델에 안 간다"는 근거가 없어서 뺄거야, 도구가 물은 날의 내 수업(id, 이름, 시작, 끝)을 모델에 주고 모델이 골라 id로 판정할거야. 강의실/건물/좌표와 친구의 수업은 보내지 않아, 안내문구는 필요없어, 나머지는 추천대로 해


  근데 좀 추가적으로 고려해야될 사항이 지금 공강, 이라는건 시간표의 빈 시간대 전부를 말하는거야. 이 말을 하는 이유는 시나리오에서 두 수업 사이에 시간대에 파티나 밥을 찾을거면 뒤에 있는 시간표의 이동시간을 고려해야하지만, 만약 빈 일정의 뒤쪽에 시간표가 따로 안채워져 있으면 뒤쪽 이동시간은 아예 고려를 안해도 된다는거야. 만약 시간표를 채울때 학교 건물에서 하는 시간표가 아니라 기타 교외에서(과외, 알바 등) 일정이 있는 예외 케이스도 고민을 해야할 것 같아 판단해보고 필요하다면 이것도 질문해. (이거 자체의 예외를 판단하고 개선하는게 teceh depth를 보여줄 수 있으려나)"
- [김태현, 10-27, P04] (answers to the second round of the grilling) "Q14. (a) 고민중이긴 한데 일단 이렇게
  Q15. #127PR에 관련 내용이 있을 수 있을 것 같애, 이건 아직 구현 전 내용이거든? 스펙이랑 티켓만 있을텐데 이거 읽고 재판단해서 다시 물어봐
  Q16. 행사에는 Place가 없고 좌표만 있을거야. sub quest도 placeID가 null이야. 표를 쓰려면 PlaceLookup으로 좌표를 Place에 이어야 해. (맞는지 확인해)
  Q17. (b)
  Q18. 맞아, 그리고 시간표 없는 친구는 그냥 전체를 빈 시간으로 따지고 해줘. 시간표에 아무 시간표가 들어가있지 않은건 모든 시간을 빈 시간(공강)으로 인식하고 계산하는거야
  Q19. 실제 운영 시간은 모든 식당을 합치면 점심 11:00-14:30, 저녁 17:00-19:30이야. 그리고 휴무 셀도 "열림"으로 잡혀. 운영시간 줄과 … 휴무 줄은 kind note로 저장됩니다. 그래서 휴무만 있는 셀도 "그 끼니에 줄이 있음"이 됩니다. "열림"을 kind dish 줄이 있음으로 정의해야 합니다. getMenus는 kind를 버리고 글자만 넘기므로, 모델도 운영시간 줄을 메뉴처럼 받습니다.
  Q20. (A)
  Q21. 응
  Q22. 응, 셔틀 운행 시간에만 이 데이터를 쌓자. 아마 제2공학관이랑 정문에서 비정상적으로 오래 서있을 수도있는데, 일단은 인지만 하고 데이터를 보고 판단하면 되니까 쌓아야돼
  Q23. (A) 내가 하는게 아니라 그냥 계산만 하는건가?
  Q24. 걸음속도가 너무 빨라, 1.1m/s로 하자. 응 셔틀 정류장도 노드로 넣어
  Q25. ㅇㅋ
  Q26.그렇게 만들어
  Q27. 밝게하고 강조하는건 out of scope야, (b)로 하자.
  Q28. 응 그렇게 해
  Q29. 그때 가서 알아서 준비할게.
  Q30. 응
  Q31. 응
  Q32. 맞아 그대로 하는거야."
- [안진영, 10-27, [#156](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/156)] (before the P06 grilling: what the freshman package is; cut here; lightly edited) "P06에 대한 계획을 짜 볼까? 그릴링하기 전에 패키지에 대해 알려 주자면, 일종의 새내기 학생의 튜토리얼 같은 거야. 이 새내기 패키지를 해결하면서 학교에 대해 알아 가는 거지. 그래서 검색해도 잘 안 나오는, 재학생만 알 수 있는 지식들을 줄 테니까 기다려. 관정 예약은 이전처럼 기능을 구현하면 돼. metric은 어떻게 추가하면 좋을까? … 일단 P06의 방향은 이해했니?"
- [김태현, 10-28, P04] (reconsidered the shuttle data, and asked whether a grid could replace the Place pairs) "두 가지를 다시 고려하고 싶어

  1. 셔틀을 크롤링해서 보여주는 우리 코드에는 문제가 없는데, 소스쪽인 학교에서 제공해주는 서비스 자체가 실제와 거의 맞지 않아, 실제 운행중인 셔틀이 그 근처 어떤 정류장에도 보이거나 움직이지 않는다거나, 한 정류장에 고정된채로 움직이지 않는 셔틀이 꽤 보여. 그래서 지금 코드 기반으로 셔틀에 대한 데이터를 뽑아서 분석하고 개선하는건 신뢰를 하지 못할것 같아. 셔틀쪽은 그냥 고정 데이터를 평균적으로 계산해서 직접 채워넣어서 사용하고 평가와 techdepth로는 쓰기 어렵다는 판단이야.
  2. 이거에 대한 조사를 좀 해줬으면 좋겠는데, 지금은 place x place를 하려고 하잖아. 차라리 우리학교 맵 전체 폴리곤을 직사각형 정도로 n by m grid로 나누고 각 그리드의 중앙을 잡은 다음, 그거끼리의 이동시간을 따져서 채워넣는건 어떻게 생각하는지. 오차가 어느정도 날지, 평가 방식과 tech depth를 비슷한 수준으로 보여줄 수 있는 방법이 있을지 조사해줘. 이렇게 하면 현재 방법보다 좀 단순해질거라고 생각하거든? 한 그리드 안에서의 이동은 길어도 1분 이내일거라 생각하기 때문에 건물끼리 하는 것과 비교해 훨씬 단순하지만 오차가 크지 않을 것 같아, 오차가 있다면 오히려 개선하는 방법을 생각해서 기록할 수도 있을 것 같고.


  1번은 사실 거의 확정인데 한번 판단만 해보고, 2번은 관련해서 조사해서 너의 의견을 전달해줘."
- [안진영, 10-28, [#132](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/132), [#133](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/133)] (the Android build moved into CI and grilled into a new ticket; three messages; lightly edited)
  "그럼 Expo에서 말고 GitHub Actions로 빌드하고 release에 남겨 두는 방식은 안 되나?"
  "좋은 것 같아. 그럼 그거 그릴링해서 티켓 추가하고, 바로 implement까지 하고 PR 올려 보자."
  "6. 그런데 네이티브가 바뀌었는데 version을 안 올리면 CI에서 fail하도록 걸어 두지 않음?"
- [윤유상, 10-28, P07] (every P07 ticket implemented with Opus subagents, on branches with no PRs yet)
  "전체를 다 구현 진행해줘. Subagent는 Opus 5.5를 사용해줘."
  "PR은 아직은 생성하지 말고 브랜치만 나눠둬."
- [함재현, 10-29, P05] (what P05 has to do, then its scope for Iteration 3, set before the grilling)
  "흠... 일단 ㅇㅋ p5에서 pm 또는 저거 구현하는 개발자가 결정해야 할 것들 정리해줄래? 그 전에 p5에서 해야 하는 태스크들도 한 번에 정리 좀 해주고."
  "일단 이번 이터3에서 할 일을 정리해보자.

  - 행사 소스 크롤링 1곳 더 늘리기 (서울대학교 비교과 사이트)
  - 크롤링된 행사에서 실제 서버로 앱에서 안 띄우고 draft로만 남는 것들(ex 시간이 애매함) ai로 판정하고 통과시킬 수 있는 기능 만들기 (그 과정에서 서버에는 '이건 ai로 판정해서 넣은 것'이라는 걸 따로 볼 수 있었으면 좋겠음. 당연히 앱에는 그 정보는 안 들어가고)
  - 크롤링된 행사들 중 중복되어 게시된 행사가 있는지까지 ai가 판정하고 중복 없애기.
  - 메트릭 마련

  정도가 될 것 같은데, 더 있는지 확인해봐. …"
  "우선 '있으면 합류, 없으면 만들기' 이거 이번 이터레이션때 할거임. 내가 깜빡한 거야. 그리고 도구 입력에 서버가 시각으로도 거르게 하도록 만드는 걸로 하면 좋을 듯. …"
  "… 아 그리고 크롤링할 소스 중에 '서울대학교 경력개발센터'의 채용정보 이쪽이나 '서울대학교 학생처'의 행사 글들은 크롤링 할만한지 조사해봐. 우리 행사 db 양식과 맞는가? sso 로그인 없이 가능한가? 크롤링이 막혀있진 않은가? 는 반드시 검토해보고 그 외에도 찜찜한 유의사항까지 같이 말해봐"
- [함재현, 10-30, [#134](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/134)] (the `/grill-with-docs` on P05, then answers to its rounds; cut here)
  "/ask-matt 이 파일들이랑 이 세션에서 나눈 이번 iteration 3에서 할 일에 대한 대화를 바탕으로 스펙을 작성하고자 함. 어떻게 하면 좋을지 알려줘. 그릴 윗 독스 이거 하면 되려나"
  "/grill-with-docs"
  "1. (a) ㄱㄱ … 4. 구현에 시간이 오래걸리는 그런 거 아미녀 b로 ㄱㄱ 그리고 막 잘못해서 날짜 포맷을 착각해서 정규식으로 보내는 그런 오류 가능성이 있으면 b는 곤란할 것 같은데? … 7. i 그렇게 ㄱㄱ / ii  저녁은 17-22로. 점심은 11-16으로, 아침은 7-11로. … 덧붙일 요소 답변하자면 4명 모집해줘 하면 나 포함 4명이면 되니까 남은 자리가 아니고 총 인원수가 나 포함 4명인 파티여야겠지? …"
  "… 4. 근데 ~~한 파티 찾아줘 또는 모집해줘-이미 있는지 확인하고 찾아줌 단계라 하면 이미 시작하지 않은 파티를 찾아줘야 할 것 같은데. 즉 sub-quest는 검색 조건에서 비교할 일 없이 그냥 맨 처음 sub-quest? 즉 quest의 시작 일정 시간으로만 비교해서 보여주는 게 맞을 듯함. …"
  "… 4. 떼어 내기라 하면 '동일하지 않은데 ai가 중복으로 고려해서 하나로 합쳐버린 경우'를 얘기하는 건가? 그럼 되돌릴 수 있도록 만들어. …"
  "아니, 다시 시도는 1회만. 즉 collection 때 한 번 시도하고, 그 다음에 한 번 시도. 1. draft에서 한 번 실패해서 다시 시도할 때에도 원래 있었다면 거기에 붙여야지. 나머지는 그렇게 해 …"
- [김태현, 10-31, P04] (the `/to-tickets` for P04, with the five tickets laid out in advance) "/to-tickets .scratch/iteration-3/P04-free-time-meals-parties/spec.md

  Iteration 3 P4(공강 파티, 공강에 밥)의 spec을 티켓으로 나눠 줘. 이 spec은 다른 세션에서 grill과 `/to-spec`으로 만들었고, 그 뒤 내가 고쳐서 확정했어. 그 세션의 맥락은 아래 파일에 남겨 뒀으니, 같은 세션에서 이어서 하는 것처럼 해 줘. 대화는 한국어로 하고, 티켓은 영어로 GLOSSARY 용어를 써서 써.

  spec은 최종이야. 정해진 내용을 다시 묻거나 고치지 마. spec에서 모순을 찾으면 고치지 말고 나에게 알려 줘.

  \## 먼저 읽을 것 (이 순서로)

  1. `.scratch/iteration-3/P04-free-time-meals-parties/spec.md`: 기준 문서야. 아래 자료와 다르면 spec이 이긴다.
  2. `p04-analysis-2026-10-29/grill-decisions.md`: grill의 Q1–Q64 결정과 근거야. 티켓에 "왜"가 필요할 때만 봐. 10-29 기준이라, 라우터·별도 Feature·10단계에 관한 항목은 spec으로 대체됐어.
  3. `p04-analysis-2026-10-29/code-map.md`: 기존 코드 위치를 file:line으로 정리한 메모야. 위치를 찾을 때만 써. 거기 적힌 FIX는 따르지 마.
  4. 형식 참고: `.scratch/iteration-3/P03-ota-updates/issues/`의 티켓 하나와 `.scratch/iteration-2/P07-ai-activity-chat/issues/`의 티켓 하나.
  5. 맞닿는 작업. 둘 다 아직 `3.0/Main`에 없어.
     - P05(PR #134, 함재현): `origin/3.0/P05-spec`의 `.scratch/iteration-3/P05-join-or-recruit/`에서 `spec-chat.md`, `issues/02-chat-metrics-c0.md`, `issues/02b-chat-large-world.md`를 `git show`로 읽어.
     - P07(윤유상): `origin/3.0/P07-05-replay-metric`의 `.scratch/iteration-3/P07-input-that-learns/spec.md`.
  6. 필요할 때만:
     - 와이어프레임 (artifact link): AI 채팅의 공강 파티와 공강에 밥 ①②③ 보드야. Artifact 도구로 읽어.
     - `p04-analysis-2026-10-29/README.md`: 분석 결과 정리야.
     - `p04-analysis-2026-10-29/shuttle-cleaning-rules/RULES.md`와 `final/derive.py`: 셔틀 정리 규칙의 참고 구현이야. Python이고, 거기 적힌 수집기 계약의 raw x/y는 spec에서 빠졌어.
     - `p04-analysis-2026-10-29/grid-study/osm-geom.json`과 `data/dem.json`: 이미 받아 둔 Overpass 데이터(기준 2026-10-28T08:30Z)와 SRTM 값이야. 도보 표의 고정 입력으로 쓸 수 있어.

  `p04-p05-prestudy/`와 메모리 `p04-p05-prestudy-brief.md`는 열지 마.

  \## 묶음: 큰 단위로 5개

  quiz 단계에서 이 묶음을 기본안으로 한 번 보여 줘. 바꿀 이유가 있으면 그때 제안하고, 내가 승인하면 파일로 써. 번호는 막는 티켓부터 매긴 순서야.

  | # | 티켓 | 담는 것 | Blocked by |
  |---|---|---|---|
  | 1 | 이동 시간 | 도보 표 생성 명령(그래프, 연결 규칙, 고도, 민감도 모드), Place×Place와 정류장 seed, `travel()`과 주입 지점, 셔틀 안내문 값과 `shuttle-timing.json` 읽기, 걸어서 잴 30쌍과 보정 쌍과 걷기 방법 freeze(쌍마다 표 값과 기준선 값을 함께), ADR 0010 전체, OSM·SRTM 출처 표기(README, 지도 데이터 출처 화면) | 없음 |
  | 2 | 셔틀 로그 | Dev 수집기와 systemd unit, set 로그, `pnpm shuttle:derive`·`pnpm shuttle:score`, 정리 규칙 R1–R12. 마지막 항목은 수집 뒤의 일로 표시: CSV 커밋, `shuttle-timing.json` 생성, 점수 기록 | 없음 |
  | 3 | P4 eval 세트 | 하네스 변경(케이스별 `now`, `world`, `restaurant` 카드 종류, `text.absent`, normaliser), P4 케이스 디렉터리, 세계, 이동 시간 fixture, 규칙 문서, 40 케이스, 별도 세션의 라벨 초안과 사람 검토, threshold, 기존 `eval/cases` 기준 실행 3번 | 없음 |
  | 4 | 공강 파티 | 공강 도구 모듈, chat 프롬프트에 붙는 공강 규칙 조각, `getMyDay`, `findFreeTimeEvents`, 실행 뒤 단계(이동 시간 상자와 시작 순 정렬), 카드 필드와 앱의 상자, `data_collection: deny`, ADR 0009와 `feature.ts` 주석, GLOSSARY, eval 세계 위의 판정 suite 중 공강 파티 쪽, spec이 따로 적은 해당 integration test | 1, 3 |
  | 5 | 공강에 밥 | 식당→Place seed와 `placeId`(앱의 식당 레이어와 메뉴 패널), 열린 식당 규칙과 ADR 0011, `findFreeFriends`, `findMealRestaurants`, `showRestaurants`, 식당 카드, 파티 만들기, 식당 카드를 받는 history DTO, 규칙 조각의 식사 쪽 내용, 판정 suite 중 밥 쪽, 해당 integration test, 기존 `eval/cases` 변경 후 실행 3번과 기준 실행 비교 | 4 |

  묶은 이유:
  - eval 세트(#3)를 구현보다 앞에 뒀어. 판정 테스트가 eval 세계와 라벨 위에서 돌고, 구현이 늦어져도 freeze가 밀리면 안 되기 때문이야. #4와 #5가 실제로 기다리는 것은 #3의 세계, fixture, 라벨이야. 그 부분이 커밋되면 사람 검토와 기준 실행이 남아 있어도 시작할 수 있어.
  - `travel()`은 #1에 뒀어. #4가 그 주입 지점을 쓰기 때문이야.
  - ADR, GLOSSARY, 출처 표기는 따로 떼지 않고, 그 결정을 구현하는 티켓에 넣었어.

  \## 지켜야 할 것

  - **공강은 chat에 합친다.** 라우터도 별도 Feature도 없어. 새 도구 5개는 자기 모듈에 두고 chat의 도구 목록에 이름만 올려. 규칙은 chat 프롬프트에 덧붙는 별도 상수야. 기존 도구 6개는 고치지 않아. 단계 한도는 8 그대로야.
  - **셔틀 수집은 Dev Server에서만** 해. AWS Production에는 영향이 없어야 해.
  - **앱은 JavaScript만 바꿔.** CLAUDE.md의 "The app's native files"에 적힌 파일은 건드리지 마.
  - **오버엔지니어링은 하지 않는다.** spec에 없는 장치, 명령, 테스트는 더하지 마. 특히 같은 판정을 여러 번 테스트하지 말고, spec의 Testing Decisions를 티켓별로 나눠 넣어.
  - **사람이 하는 일은 그 항목에 표시해 줘:** 수집기 설치(학교망), 라벨 검토와 TA 상의, 실제 모델 실행 전 비용 확인, 수집 뒤 CSV 가져오기.
  - **티켓 형식.**
    - `.scratch/iteration-3/P04-free-time-meals-parties/issues/NN-slug.md`에 써.
    - P03 티켓 형식을 따라: `# NN: 제목`, `Parent: [P04 spec](../spec.md)`, `Status: ready-for-agent`, `Blocked by: …`, `## What to build`, `## Acceptance criteria`.
    - 파일 경로와 코드 조각은 넣지 마.
  - **누락 확인.** 다 쓰고 나서 spec의 Implementation Decisions, Testing Decisions, Evaluation plan, Documentation의 항목 하나하나가 어느 티켓의 acceptance criteria에 들어갔는지 대조해. 빠진 게 있으면 알려 줘.
  - **브랜치는 `3.0/P04-spec`이야.**


  ticket들 작성이 끝나면 스펙과 티켓까지 작업을 묶어서 target은 3.0/Main으로 PR을 열어줘. 머지는 하지 말고"
- [함재현, 10-31, [#134](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/134)] (two specs, the tickets, and the spec PR without the reference notes; the `/to-tickets` prompt was written by the agent from "프롬프트 짜줘봐 그냥 투티켓만 달랑 해도됨?")
  "/to-spec 스펙 두 개: A 수집(비교과·Judgement·같은 행사 판별·관리자 화면), B 채팅(검색 조건·있으면 합류). 메트릭은 각 스펙 첫 티켓. 참고 문서는 .scratch/iteration-3/P05-join-or-recruit/references/. grill에서 정한 결정이 계획 md와 다르면 grill을 따름"
  "/to-tickets spec-collection.md와 spec-chat.md 둘 다. 티켓은 .scratch/iteration-3/P05-join-or-recruit/issues/ 하나에 번호 이어서.
  - 01, 02는 메트릭(C0): 수집 A·B, 채팅 C·D의 고정 세트와 threshold 커밋. 다른 티켓을 막지 않음. 기한 11-01.
  - 채팅 R0 실행은 채팅 기능 티켓보다 먼저(blocking). …
  - 티켓 하나는 에이전트 한 세션에 끝날 크기로."
  "야 티켓이 너무 많은데? 12개 이하로는 힘든가"
  "아니다 그냥 12개인 채로 파일 쓰자. ㄱㄱ"
  "일단 지금 스펙/티켓 상태로 pr을 하나 올리고 싶어. 타겟은 3.0/Main이고, 프로젝트 .github 디렉토리의 pr 템플릿을 참고하도록 해. 그리고 지금 p05-join-or-recruit폴더의 References 폴더 저거는 안 올리고 싶은데. 그렇다고 gitignore를 또 수정하는 건 더 싫음. 꼭 같이 올려야 할 이유가 있나? …"
- [함재현, 10-31] (rules for reviewing teammates' PRs: 김태현's only and comments only, then on 11-01 안진영's too, with approval allowed and merging never; the agent wrote the `/loop` prompt from these messages)
  "pr loop 돌리자. 이번에는 '김태현'이 올리는 pr만. 백그라운드에서 대기하다가 새로 올라오거나 기존 pr에 커밋 올라와서 리뷰해야 하면 코멘트로 fix before merge, suggestion으로 코멘트 올려. 지금 올라온 것부터 포함."
  "/loop TaeHyun79(김태현)가 올린 열린 PR만 감시한다. 지금 열려 있는 PR(#135 포함)부터 대상이다. … 구성은 "Fix before merge" 먼저, 그다음 "Suggestions (non-blocking)"이고 짧게 쓴다. approve와 merge는 하지 않는다. 새 커밋이나 새 PR이 없으면 코멘트하지 않는다. …"
  "안진영의 pr도 같이 감시하고 동일하게 리뷰 올려. suggestion과 fix before merge 작성하고, suggestion에 대한 의견이 합의가 되거나 진짜 사소한거다 싶으면 그냥 어프루브해. 머지는 하지 말고. 이 변경사항은 김태현의 pr에도 적용."
  "pr 코멘트는 싹 다 영어로 달아. 그리고 한글로 단 거 있던데 영어로 수정해"
- [안진영, 11-01, [#156](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/156)] (answers to the P06 grilling: who sees the tutorial, and how the library session is kept away from the model; cut here; lightly edited) "언급하지 않은 건 추천대로 진행.
  …
  4. 새내기 패키지는 새내기, 교환학생 등 우리 학교의 구체적인 생활에 대해 모르는 사람들을 위한 튜토리얼이야. 그래서 가장 최근 학번(올해로 따지면 26학번)이면 메인 화면 하단에 작게 '새내기 튜토리얼 시작하기' 버튼이 있고, … 최신 학번이 아니면 마이페이지에 '새내기 튜토리얼 진행하기' 버튼이 있어서 그걸 누르면 메인 화면에 그 버튼이 활성화되는 식. …
  6. 우리 서버에 유저 인증 정보를 캐싱해 두는 건 정책상 문제가 될 수 있어. 관정 예약·조회를 요구하면 웹뷰로 로그인 창을 띄워 주고, 거기서 일회성으로 fetch해야 할 것 같아. … 그리고 절대 AI를 비롯해 다른 것들이 해당 인증 내용을 볼 수 없게 tool을 이용해 bound를 잘 걸어 놔야 해. 내가 생각한 건, 인증 정보로 API를 쏠 때 AI를 비롯한 외부에서는 전부 변수명으로만 부르고 key를 handling하는 건 전부 tool이 하도록 하는 것. 이렇게 짤 거니? 아니면 더 좋은 방법이 있나?
  7. 관정에서 여러 명이 파티를 맺은 다음 예약하는 건 그룹스터디룸이야. 열람실(7층, 8층)은 전부 개개인이 예약하는 거라 파티가 필요 없고. …"
- [안진영, 11-01, [#156](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/156)] (the 관정 spaces in scope, a seat map in the chat, and the first tutorial quests; cut here; lightly edited) "7. 그룹스터디룸 등 나머지 예약에 필요한 정보는, 저번처럼 네가 로그인 웹을 띄워 주면 네가 browse해 보면서 API 요청 방식을 다 알아 올 수 없나? 다만 이번 P06에서는 관정도서관 예약만 구현할 거고, 관정관에서도 2층 그룹스터디룸, 4층 그룹스터디룸, 6층 관정 미디어플렉스, 7층 열람실, 8층 열람실만 구현하고 나머지는 todo로 남겨 놓도록 해. AI assistant가 구현 안 된 곳의 예약을 부탁받으면 아직 미구현이라고 유저에게 전달하도록 구현해야 해. …
  추가: 유저가 '지금 관정 7층 좌석 현황을 보고 싶어'라고 하면 준 화면 같은 걸 채팅 화면에 작게 띄우는 것도 구현 가능할까? … 불가능하다면 내가 사진을 전부 줄 테니까, 지금 예약 현황을 바탕으로 예약 가능한 부분만 색이 켜지도록 구현하고 싶어.
  …
  15. 확인이 되는 건 확인을 해 보되, 확인이 안 되는데 유저가 완료 버튼을 누른다면 확인이 안 됐다는 문구가 뜨고, 다시 시도 / 완료하기 버튼이 있어서 유저가 그냥 끝낼 수 있도록 구현.
  …
  1. 행정관 셔틀 이용하기 … 2. 관정도서관 예약 … 3. 서울대 보건진료소 이용 … 4. 서울대 미술관/파워플랜트 관람하기 …"
- [안진영, 11-01, [#156](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/156)] (the tutorial as quests the User picks, not a fixed order; lightly edited) "새내기 패키지는 좀 수정해야 해. 순차적으로 퀘스트를 하는 게 아니라, 와이어프레임처럼 '새내기 튜토리얼 1/?'이 떠 있고 궁금한 퀘스트를 골라 시작할 수 있도록 구현해야 해. 즉 관정 예약에 관심이 없으면 다음 걸로 넘기고, 보건진료소가 떴는데 어떻게 하는지 궁금하면 퀘스트를 시작하는 식으로. 그리고 튜토리얼 추가: 학생증 발급받기. …"
- [안진영, 11-01, [#156](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/156)] (tickets split for parallel work; two messages)
  "spec 나오면 ticket까지 만들고 PR 넣자."
  "다만 ticket 만들 때 되도록 병렬화하기 좋게 업무를 분담해."
- [안진영, 11-02, A01] (asked whether moving from OpenRouter to the Anthropic API could change the AI's behaviour, before the A01 grilling; lightly edited) "우리 지금 OpenRouter 기반이잖아. 그런데 이걸 Claude Console로 바꾸려 하는데, https://platform.claude.com/docs/ko/build-with-claude/prompt-caching 이 사이트를 참고해서, 만약 바꾼다면 우리 AI 동작 자체가 바뀔 가능성이 있는지 조사해 줘. 특히 OpenRouter 같은 데서 platform level system prompt가 있어서 Claude Console로 바꾸면 prompt 자체가 바뀔 수 있다거나, 이런 비슷한 문제들에 대해서."
- [안진영, 11-02, [#186](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/186)] (prompt caching in the A01 cost estimate, and an experiment on the caching modes; two messages; lightly edited)
  "그런데 12번에서는 프롬프트 캐싱을 고려한 거야? OpenRouter는 캐싱이 고려되지 않은 가격인데, 이제 옮기면 eval은 매번 거의 똑같으니까 캐싱이 아주 잘될 거잖아."
  "캐싱 방식에 따른 비용 차이도 실험하도록 해 줘."
- [김태현, 11-03, P15] (the `/to-tickets` for HE preparation, with the APK deadline first) "/to-tickets .scratch/iteration-3/P15-he-preparation/spec.md
  - HE 워크트리 .claude/worktrees/he (브랜치 3.0/P15-he)에서 작업하고, 티켓은 같은 폴더의 issues/NN-&lt;slug&gt;.md로 써 줘. 메인 체크아웃에는 아무것도 쓰지 마.
  - 순서: APK에 들어가는 앱 변경 티켓이 APK 빌드 티켓보다 먼저 오게 해 줘. APK 제출 마감은 오늘 23:59이고, 서버 쪽은 HE 전까지 고칠 수 있어.
  - 원격에 영향을 주는 단계(origin push, swpp-b에서 키 복사, swpp-a 서버 작업)는 해당 티켓 안에 내 확인을 받고 하는 단계로 적어 줘.
  - 스펙에 없는 변경, 3.0/Main에 없는 기능, P07을 대신하는 것은 넣지 마.
  - 형식: 기존 티켓처럼 영어로, 각 티켓에 Status: ready-for-agent. 다 쓰면 커밋하지 말고 먼저 보여 줘."
- [함재현, 11-03, P12] (an AI redesign from P05's results, read from the code first) "이거랑 p05 안 references 폴더의 검색 개선 단계 md 파일 참고해서
  1. ai chat의 동작에 관한 테스트 c, d와
  2. ai 이용해서 행사 발행한 거 draft 발행하고 (장소나 시간 달아서) 중복 해소하는 테스트 a, b 성능 올리기 위해서
  두 기능의 구조 및 ai chat assistant의 시스템 프롬프트나 툴 및 툴 참조 구조(c,d에 해당)를 어떻게 바꿔야 할지 검토 및 고안하고 제시해봐.

  새 로컬 브랜치 파가지고 3.0/Main을 원격 저장소에서 최신으로 업데이트 한 후 현재 두 기능에서 사용된 아키텍처를 코드를 읽고 정리한 다음에 방향성을 고안해봐."
- [안진영, 11-04, [#192](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/192)] (the scope of P13 beyond fixing the failed eval cases; cut here; lightly edited) "metric에서 틀리는 케이스를 보고 그걸 고치는 건 일부분이야. P13에서 할 건
  0. 새내기 패키지 시나리오 추가,
  1. metric 결과를 보고 관정 예약 기능 관련 정확도 올리기,
  2. 지금 관정도서관 좌석 GUI에서 좌석 번호가 안 뜨는데, 좌석 번호도 뜨게 해 주기. …
  3. 지금 '메뉴' 버튼을 '공부공간'으로 바꾸고(와이어프레임 참고) 지도에 띄우는 기능 추가하기,
  4. 관정 외 다른 시설 예약은 지금 구현할 게 아니므로 AI assistant 예약 기능 계획을 todo로 문서화해 두되, 지금은 해당 시설에 맞는 링크를 걸어 주도록 구현. …"
- [안진영, 11-04, [#192](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/192)] (research before deciding the new quests and the study spaces; two messages; lightly edited)
  "1. (나) 후보를 뽑아 줘. 다만 인터넷의 다양한 커뮤니티에서 조사해서 잘 모를 법한 걸로 많이 찾아 줘. 참고로 서울대는 '동아리 박람회'가 아니라 '동아리 소개제'야. 대략 30개 정도 뽑아 봐."
  "7. 이것도 인터넷에서 샅샅이 뒤져서 서울대 내 공용 공부 공간을 전부 찾은 다음 정리해 줘. 내가 피드백해 줄게. 8. 이건 7번 리서치 결과에 따라 관정만 띄울 수도, 나머지도 띄울 수 있으면 띄울 수도 있어."
- [안진영, 11-04, [#192](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/192)] (rules for the 공부공간 layer after the research; lightly edited) "실시간 좌석은 관정관만 넣고, 기숙사와 카페는 빼고(이건 식당으로 들어가야 함. 나중에 개선할 때 넣을 예정). 특정 학생 전용인 경우 마이페이지에서 정보를 읽고, 해당 사항이 없어서 제한되는 경우에도 공부공간에 띄우긴 하는데 투명도가 있는 회색으로 띄워서 존재 여부만 확인할 수 있도록 해 줘. 마이페이지에 정보가 없으면 전부 제한되는 거고. 클릭하면 '??만 사용할 수 있어요'라고 띄우고, 핀 하나로 묶고."
- [안진영, 11-04, [#192](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/192)] (the spec and tickets in one PR, with the tickets built to run in parallel) "spec 써서 티켓까지 만들고 PR 올려. 티켓은 되도록 병렬화해서 구현하기 좋게 만들고, 되도록 6개 이내로 만들도록."
- [김태현, 11-05, P11] (started the P11 grilling with a stricter walking criterion, before any improvement run) "작업 자체는 grilling을 통해서 할거야, 일단 30쌍 도보 데이터, 13쌍 도보데이터, 셔틀 실측 데이터는 너가 확인할 수 있는거고, 프로젝트 평가 기준에 맞게 일단 eval을 한번 돌린 결과를 저장해놓고 개선 후에 다시 보여줄 수 있도록 계획을 짜야 할거야. 하나 고민중인건 도보 MAE를 계산할때 지금 30쌍 실측 데이터를 보면 5분 이내의 값이 많아서 +-2분으로 하면 이런 것들이 대부분 통과되거든? 그래서 기준을 좀더 strict 하게 min(+-25%오차, +-2분) 이 기준으로 바꿀 생각을 하고 있어,아직 평가 전이니 바꿔서 커밋하고 돌려도 될것 같고, 평가를 했다면(기록이 남아버렸다면) 그냥 이런 이유때문에 기준을 더 strict하게 바꾸고 재측정했다. 이런식으로 이어나가도 될 것 같아. 일단 내가 전달해줄 건 여기까지고, 기반으로 /grilling 을 시작하자. 목표는 그릴링 후 to-spec으로 스펙을 작성할 수 있게 하는거야"
- [함재현, 11-05, P12] (P12's scope chosen from work units, set to the middle size)
  "음 할 거를 작업 단위로 나눠보자. 구현은 아니고, 계획 단계에서 작업 단위를 해서 뭐 뭐 뭐 하겠습니다 이렇게 제시해봐. 제시한 거 가지고 내가 이번 이터레이션에서 끝낼 수 있을 것 같은 범위만큼만 작업 잡게."
  "… 2. 시흥이나 연건이면 보통 연건캠퍼스라 붙어 있음. 또는 서울대학교병원이면 연건임. 나머지 안 붙어있으면 다 관악으로 보면 될 듯. 물론 외부 체육관 이런 걸 71동 체육관으로 읽으면 곤란. 4. 예시로? 얼마나 다르면? 한 쪽엔 시작시간만 있고 한 쪽엔 시작-끝이 다 있는 그런 정도면 발행하고 싶은데. …"
  "(가') 중간으로 가자"
- [함재현, 11-05, [#206](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/206)] (the P12 grilling; measure once, after every ticket)
  "/grill-with-docs 현재 세션에서 대화 나눈 p05의 improve task인 p12의 범위를 '중간' (이전 대화 참고)으로 하려고 함. 남은 질문 및 추가 질문 해줘봐 나한테"
  "1. (가) 2. (가) 3. (가)를 하되, 이번에는 '모든 개선'을 마친 후, 즉 모든 티켓 마무리하고 마지막 결과만 다시 재서 비교하는 걸로. 그리고 p11이 중간에 머지되는 것도 문제지? 4. 3에서 대답한 대로, 모든 개선을 마친 후 테스트. 그러고서 '각 개선 요소가 미치는 영향'을 되는 대로 에이전트가 분석하는 걸로. 애초에 개선 방향을 잡을 때 이 테케가 통과할 것이라 생각하고 잡는 그런 것들 있잖아? … 7. 새용어 안 만들기 …"
  "요약 세부 빠지지 않게 파일로 남기고, 압축, adr 및 내용 읽고 스펙 만들기까지 다 승인. 진행해 한 번에"
- [함재현, 11-05, [#206](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/206)] (at most six tickets, cut for parallel sessions; the `/to-tickets` prompt was written by `/ask-matt`)
  "/ask-matt 구현 우선순위를 지키되, 티켓은 최소화해서 약 5~6개 이하로, 그리고 티켓 별 디펜던시가 많지 않게 병렬로 돌리고 싶음. 그거 감안해서 프롬프트 짜ㅜ저봐"
  "/to-tickets .scratch/iteration-3/P12-improve-ai-join-or-recruit/spec.md 조건: - 티켓은 6개 이하. 스펙의 우선순위(AB-1 → CD-1 → CD-2 → AB-3 → AB-4 → CD-3 → CD-4 → AB-2)를 티켓 번호 순서로 지킨다. - 병렬 실행이 목표라 blocking edge는 최소로. … - 06은 HITL이다. … run마다 비용 승인을 받는다. - 티켓마다 구현 전에 "겨냥한 케이스와 예상 결과"를 적는다 …"
  "답글 영어로 달아. 그리고 통합 브랜치... 말고 pr 하나씩 올릴 거임. 내가 말한 병렬 실행은 각 티켓을 다른 세션에서 동시에 돌린다는 말이었음. 그거까지 반영해서 pr 수정해줘. …"
  "… 그리고 #170에 아까 그 내용 왜 내가 그렇게 하려는지 이유 포함해서 코멘트 남겨놔. 활동이 네 게시판(식사·진로·취미·공연) 중 하나에 분명히 맞으면 AI가 고릅니다. 애매하면 묻습니다. 시각은 #170대로 항상 묻습니다. 이대로 ㄱㄱ"

## Implementation and design

- [김태현, 10-28, P04] (many matching parties: show five, and narrow the rest by asking) "이건 추가적인 내용인데, 파티나 행사의 경우 소스가 늘어나면 시간이 되는 가짓수는 정말 많이 늘어날 거잖아, 이 경우에 대해 생각해놓은게 있나? 예를들어 5가지 정도는 그냥 보여주지만, 그보다 많을 경우 카드 제안이 아니라 카드 안에서도 스크롤할 수 있게 한다든가, 기본적으로 다섯개를 보여주지만 사용자에게 전체 가능한 개수를 알려준 후 원하는 조건을 말해주면 좀더 줄여주겠다는 문구를 안내한다던지 같은 것들, 이 경우라면 줄여줄땐 일단 다른 알고리즘이나 규칙 없이 그냥 AI가 받은 것들 안에서 스스로 걸러내서 대답하게 하고싶긴 한데."
- [김태현, 10-28, P04] (a 파티 만들기 button on the 공강에 밥 card, passed on to the spec session) "응 위 내용을 전달해줘. 그리고 추가로 공강에 밥 보드에 파티 만들기 버튼이 생겼으면 좋겠네, 누르면 바로 파티를 만드는 보드로 넘어가고, 기본 값들은 전부 채워지고(제목은 알아서, 장소는 당연히 식당 있는 장소, 초대할 친구도 채워져 있고, 시간은 그냥 셋다 비는 시간이 있으니 추천대로 채워지도록 할게, 필요하면 사용자가 수정할테니까) 필요하면 사용자가 수정해서 바로 만들기버튼만 누르면 그것들로 친구들에게도 자동으로 초대가 가도록. 이것도 본 세션에 전달해줘"
- [윤유상, 10-28 – 11-01, P07] (asking for recent papers behind scenario 4 until the bar was a 2025–26 paper, which led to the reflector-induced rules and the ghost-text research)
  "2024, 2025, 2026년 논문은 좋은 것이 없나? AI는 트렌드가 중요한데."
  "내가 기본적으로 기대하는 것은 최소 25, 26년도 논문의 응용이기는 해. 왜냐하면 적어도 이정도는 최신 논문이어야 최신 agentic llm을 잘 반영할 수 있을 것 같다는 생각이 들어. 결과물은 논문을 기반으로 technical depth가 훌륭한 시나리오 4 기능이어야해."
  "1안으로 해줘. 그리고 내 생각에 ghost text 관련해서 최근 논문 잘 찾아보면 좀 있을 것 같은데. 왜냐하면 클로드에서도 지원하고 최근에는 codex에서도 지원하는 걸로 보면 좀 트렌드인 것 같아. 잘 조사해줘봐."
- [김태현, 10-31, P04] (the `/implement-spec` for the five P04 tickets, one branch and one PR per ticket) "/implement-spec .scratch/iteration-3/P04-free-time-meals-parties/spec.md

  Iteration 3 P4(공강 파티, 공강에 밥)의 티켓 5개를 이 세션 하나로 구현해 줘. 티켓은 `.scratch/iteration-3/P04-free-time-meals-parties/issues/`에 있어. 대화는 한국어로 하고, 코드, 커밋, PR은 영어로 GLOSSARY 용어를 써서 써.

  \## 시작 전 확인

  - PR #135가 `3.0/Main`에 머지됐는지 확인해. 안 됐으면 아무것도 시작하지 말고 멈춰서 알려 줘.
  - Docker가 떠 있는지 확인해. 안 떠 있으면 integration test를 못 돌리니까 멈춰서 알려 줘.

  \## 브랜치와 PR

  **통합 브랜치는 만들지 마.** `/implement-spec`의 3, 5, 7, 8단계는 아래 방식으로 대체해. 구현 서브에이전트를 worktree에서 돌리는 나머지 방식은 그대로야.

  | 티켓 | 브랜치 | 시작점 | PR |
  |---|---|---|---|
  | 01 | `3.0/P04-01-travel-times` | `origin/3.0/Main` | 일반 |
  | 02 | `3.0/P04-02-shuttle-log` | `origin/3.0/Main` | 일반 |
  | 03 | `3.0/P04-03-p4-eval-set` | `origin/3.0/Main` | 일반 |
  | 04 | `3.0/P04-04-free-time-parties` | 01과 03 브랜치를 합친 merge 커밋 | draft |
  | 05 | `3.0/P04-05-free-time-meals` | 04 브랜치의 끝 | draft |

  - PR은 티켓마다 하나씩 열고, target은 모두 `3.0/Main`이야. 머지는 하지 마.
  - 01, 02, 03은 동시에 시작해. 04는 01과 03의 PR이 열린 뒤에, 05는 04의 PR이 열린 뒤에 시작해.
  - 04의 시작점을 만들 때 충돌이 나면 네가 직접 풀어.
  - 04와 05의 PR에는 앞선 티켓의 변경이 같이 보여. 그래서 draft로 열고, 본문 맨 위에 먼저 머지할 PR과 이 티켓만의 diff를 보는 compare 링크를 적어.

  \## 티켓 하나의 순서

  1. 구현 서브에이전트가 자기 worktree에서 자기 브랜치로 작업해. 시작점이 표와 같은지 먼저 확인하고, 다르면 그 위로 맞춰.
  2. worktree의 프로젝트 폴더마다 `pnpm install --frozen-lockfile`을 직접 돌려. 메인 체크아웃의 `node_modules`를 심볼릭 링크로 쓰지 마.
  3. `karpathy-guidelines` 스킬을 먼저 불러서 구현과 리뷰 수정 내내 따라. 그다음 `tdd` 스킬로 구현해. 테스트를 쓰기 전에 `docs/adr/0007-test-levels-by-what-a-test-starts.md`를 읽어. main-server 테스트가 무더기로 실패하면 `pnpm exec prisma generate`부터 돌려.
  4. 티켓의 시작점을 기준으로 `code-review`를 돌리고, 나온 문제를 고쳐.
  5. acceptance criteria를 체크하고 `Status`를 바꿔. 남은 항목이 없으면 `done`, **Person** 항목이나 수집 뒤 항목이 남으면 `ready-for-human`이야.
  6. CLAUDE.md의 Usage reporting대로 `### Agent usage`를 적어.
  7. 푸시하고 `pr` 스킬로 PR을 열어. 제목 끝에는 `(P04-NN)`을 붙여. CI가 실패하면 고쳐.

  티켓 03의 라벨 초안은 네가 따로 띄운 새 서브에이전트가 써. 규칙 문서, 세계, fixture, 케이스의 질문만 읽게 하고, 초안을 쓴 모델과 날짜를 기록해.

  \## 하지 않는 것

  - **Person** 항목과 수집 뒤 항목은 하지 말고 체크도 하지 마.
  - 실제 모델을 부르는 실행은 하지 마. baseline, 회귀 3번, P4 suite 3번은 사람이 비용을 확인한 뒤에 돌려.
  - Dev Server와 AWS Production에는 접속하지 마. 수집기 설치는 사람이 해.
  - `3.0/fix-reply-text-across-steps`는 다른 사람의 브랜치라 건드리지 마. 티켓 03의 그 항목은 열어 둬.
  - P05와 P07의 티켓, 브랜치, PR은 건드리지 마. `3.0/Main`에 없는 P07 코드는 가져오지 말고, P07의 Korea time helper가 없으면 `3.0/Main`에 있는 코드로 구현한 뒤 PR에 적어.
  - 앱은 JavaScript만 바꿔. CLAUDE.md의 "The app's native files"에 적힌 파일은 건드리지 마.
  - 티켓에 없는 장치, 명령, 테스트는 더하지 마.
  - `p04-p05-prestudy/`와 메모리 `p04-p05-prestudy-brief.md`는 열지 마.

  \## 정해진 것

  - spec은 최종이야. 고치지 마. 티켓 03의 PM decisions 4건은 spec과 다를 때 우선해.
  - PR #135 리뷰는 PM이 이미 정리했어. PM decisions에 들어간 것만 반영하고, 나머지 지적은 다시 열지 마. 친구 건물 추정은 그대로 두고, TA 논의는 없어.
  - 문서끼리 어긋나는 곳을 찾으면 티켓을 따라. 코드에서 정할 수 있는 건 네가 정하고 PR에 적어. 그런 일로 멈추지 마.

  \## 참고 자료 (필요할 때만)

  - `p04-analysis-2026-10-29/grid-study/osm-geom.json`, `grid-study/data/dem.json`: 도보 표의 고정 입력으로 쓸 Overpass와 SRTM 값이야.
  - `p04-analysis-2026-10-29/shuttle-cleaning-rules/`: 셔틀 정리 규칙의 Python 참고 구현이야. spec과 다르면 spec이 이겨.
  - 와이어프레임 (artifact link): AI 채팅의 공강 파티와 공강에 밥 ①②③ 보드야. Artifact 도구로 읽어.

  \## 끝나면

  worktree를 정리하고 표 하나로 보고해 줘. 티켓마다 PR 링크, draft 여부, CI 결과, 남은 Person 항목, 네가 정한 것을 적어."
- [함재현, 10-31, [#136](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/136)] (P05-01; from here on each ticket's `/implement` prompt was written by `/ask-matt` from the request on the first line, then pasted; cut here)
  "/ask-matt 이제 t01부터 구현하고자 하는데 프롬프트 짜줘. 로컬에 새로 브랜치를 따서 3.0/Main 꺼 받아와야함. 서브 에이전트를 둬서 작업의 효율성을 올리되 3개 이하로 쓰도록 제한하고, 백그라운드 작업도 무거운 거(테스트 돌리거나, 빌드를 진행하는 등)는 3개 이하로 두도록. 그리고 완료 후 3.0/Main 타겟으로 .github에 있는 pr 양식 참고해서 pr 올리도록 해줘."
  "/implement .scratch/iteration-3/P05-join-or-recruit/issues/01-collection-metrics-c0.md … - 평가 A·B의 정답은 사람이 직접 달아. 네가 정답을 채우지 마. … - 사람이 해야 하는 일(내 라벨, 두 번째 라벨러 15건·30쌍, TA 메시지)에 닿으면 멈추고 무엇을 어떤 파일에 하면 되는지 알려 줘. … - 세트 크기, threshold처럼 메트릭 문서에 값이 없거나 스펙과 어긋나는 게 있으면 추측하지 말고 물어봐. …"
  "ta 문의가 왜 필요한지 모르겠는데 그냥 빼버려"
- [안진영, 11-01, [#179](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/179)] (a line the Assistant adds after a 관정 booking; lightly edited) "관정 예약에서는 '사용을 다 했으면 꼭 반납 처리를 해 주세요! 저한테 말해 주셔도 되고 키오스크를 이용해 반납하셔도 돼요!'라고 설명해 줘. 반납 처리를 안 하면 안 됐던 것 같거든."
- [함재현, 11-01, [#144](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/144)–[#147](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/147)] (P05-04 and P05-05 run side by side; every PR assigned to 함재현 from here on)
  "/ask-matt 04티켓을 위한 프롬프트 짜줘. 08a보다 프로덕션 먼저 내보내면 안 된다는 유의사항이랑 내 프롬프트 요구사항들 참고해서 새로 써줘. 브랜치 따는 것부터 pr까지. 프롬프트 너무 길어지지 않게 적당히 잘라낼 거랑 압축할 거 압축해. 05 티켓을 위한 프롬프트도 짜줘. 마찬가지로 브랜치 따기, 유의사항, pr 요청까지. 아 그리고 둘 다 pr 올릴 때 assignees 나(jaehyun0320)로 지정해야됨 이제부터 쭉. 동시에 돌릴 건데 병렬로 진행해도 문제 없지?"
  "comment 참고해서 수정해야 할 사항 있으면 수정해. 그런 후 백그라운드로 대기하다가 다시 코멘트 들어오면 다시 코멘트 보고 검토/수정반영. 오케이? 그러고 어프루브 뜨면 멈춰."
  "음 그럼 네 추천의 '비율부터 재고, 설정 추가를 한다'라는 내용을 이후 티켓 내용에 반영해줘. 걔가 나중에 읽고 아 설정 추가를 해야겠구나 생각할 수 있게."
- [함재현, 11-01, [#148](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/148)–[#150](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/150)] (three tickets at once) "/ask-matt 동시에 3개 돌릴 거야. 06, 07, 08a에 대한 프롬프트를 각각 짜줘. 모두 '브랜치 파기 - 유의사항들 - pr 올리기 (본문 및 추후 코멘트 모두 영어) - 백그라운드로 돌며 코멘트 달리면 검토 및 수정반영 반복, 어프루브 나오거나 30분동안 코멘트 없으면 백그라운드 멈추기.' 할거임. 동시에 3개 돌린다는 거 염두에 두고 그랬을 경우 서로 충돌하거나 추가로 생각해야 할 사항 잇으면 그것도 프롬프트에 적어줘"
- [함재현, 11-01, [#164](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/164)] (the empty-answer fix, done 윤유상's way instead of the ticket's)
  "윤유상 쪽 구현으로 하게 되면, 티켓의 어떤 부분을 고쳐야 하고 r0a의 결과 분석에는 어떤 영향이 있는지 설명해봐"
  "어 나도 윤유상쪽 방식이 나은 듯. 티켓 고치고 구현 및 테스트 부탁해"
- [윤유상, 11-01, P07] (grey text inside the input rather than three candidate chips)
  "그러면 인터페이스를 입력창을 위에 두는게 좋으려나 고민이네. 그런데 후보 3개를 보여주는 것보다는 그냥 claude code와 codex가 쓰는 방식 입력창 안 회색 글자가 더 마음에 드는데. 아니면 그냥 구글처럼 하는 것도 좋은데 후보를 보여주는 것은 좀 유저 experience가 안좋을듯?"
- [함재현, 11-02, [#184](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/184)] (P05-12, and holding back #179 until the bundled run)
  "/ask-matt ㅇㅋ 제안 받아들인다는 가정 하에 티켓 12 프롬프트 짜보자. 브랜치 - 유의사항 - pr 올리기 및 리뷰 대기. 프롬프트 짜줘"
  "… 프롬프트 규칙 바뀌는 거면 r0a 기준과 비교 축이 달라져서 안돼. …"
  "ㅇㅇ 179는 머지하지 말라고 하고, 이유를 코멘트에 적어. 그리고 문구 넣자. 바로 proposal로 넘어갈 수 있도록 저 경우엔."
  "우선 저 위험한 pr에 대해 resolve conversation? 이거 merge 막는 요소 아닌가 그걸로 내꺼 테스트 돌릴 때까지 머지하면 안 된다고 올려줘. …"
- [안진영, 11-04, [#195](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/195), [#196](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/196), [#193](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/193)] (three changes found by using the app, added to P13; lightly edited) "P13에 추가로 수정 사항.
  1. AI assistant의 답변에 markdown이 적용되지 않아서, 예를 들면 **bold**에서 '*'가 그대로 노출되고 굵게 되지 않음. 이거 수정해야 하고,
  2. 새내기 패키지에서 위치 보기를 하면 지도가 확대되기만 하고 정확히 어딘지 안 찍어 주는데, 레퍼런스처럼 위치를 찍어 주고, 해당 시설의 정보가 확인되는 곳이라면(대부분의 건물. 확인이 안 되는 예: 행정관 셔틀 정류장) 누르면 정보도 볼 수 있게 해 줘.
  3. AI에게 모호하게 관정 예약을 부탁했을 때 텍스트로 구구절절 추가 정보를 요청하지 말고, 원하는 시간과 가능한 옵션(구역, 자리 종류 등)을 버튼으로 띄워서 눌러 선택할 수 있게 하자. …"
- [윤유상, 11-04, Ideation] (after the professor meeting: no guessing about strangers, and map plus Assistant as the core)
  "다만 불특정 사람으로 추측은 안돼. 한 사람이 친구이지도 않은 사람들의 정보를 사용하게 되는 느낌이고 이 앱을 모두가 사용하지는 않을거 아니야."
  "결국 우리가 내세우려고 하는 것은 지도 + AI assistant인 것에 대해서는 교수님과 더불어 모두가 동의하는 것 같은데, 더 좋은 것이 있을까? 테크니컬 뎁스도 조금 같이 고려하면 좋을 것 같아."
- [김태현, 11-05, P11] (the `/implement` for the seven P11 tickets) "/implement .scratch/iteration-3/P11-free-time-meals-parties-improve/spec.md 의 티켓 01–07 (issues/)

  먼저 Skill tool로 `karpathy-guidelines`를 불러서 작업 내내 따라. 대화는 한국어, 파일·커밋·PR은 영어로.

  \## 읽을 것과 지킬 것
  - 스펙, 티켓 7개, `evidence/01-walking-criterion-revision.md`, P04 ticket 06의 "Rules for P11", `main-server/eval/p4/record.md`, main-server README의 "Benchmark", "Shuttle times from the Dev log", "Seed data" 절. 메모리의 p11-grilling-decisions도.
  - CLAUDE.md 규칙: 소스 파일의 AI-generated 박스(오늘 날짜, 모델, `gh api user --jq .login`), ADR 0007 테스트 수준, 티켓을 끝낼 때마다 그 티켓의 `## Comments`에 Agent usage(subagent 포함, 시간은 추정).
  - 스펙·티켓에 없는 결정은 만들지 마. 스펙과 티켓은 체크박스와 Comments 말고는 고치지 마.
  - 동결된 평가(케이스, 라벨, world, travel fixture, holdout, 임계값, 회귀 규칙, 셔틀 metric과 cleaning rule)는 건드리지 마.
  - 티켓과 실제가 안 맞으면(예: 01이 기록된 11-02 숫자를 재현하지 못함, derive가 R1에서 멈춤) 숫자나 규칙을 맞추려 고치지 말고 그 갈래만 멈춘 뒤 원인을 적고 나머지를 계속해.

  \## 브랜치와 PR (squash merge만, 머지는 내가 함)
  - 먼저 `git fetch`. 메인 체크아웃은 지금 이미 머지된 `3.0/P11-spec`에 있으니, 모든 브랜치는 origin/3.0/Main에서 따. 이름은 `3.0/P11-NN-&lt;slug&gt;`.
  - 커밋은 항상 새 커밋으로. force push, rebase, 푸시한 커밋 고치기 금지. 3.0/Main 반영은 merge로.
  - 기본 PR 단위. 의존성이나 테스트를 보고 바꿔도 되지만, 바꾸면 이유를 PR 본문에 적어:
    - A: 티켓 01, base 3.0/Main.
    - B: 티켓 02. 01 브랜치 위에 쌓고 base는 3.0/Main인 draft. 본문에 "Stacked on #A; after #A merges, 3.0/Main is merged in and this becomes ready"를 적어.
    - C: 티켓 03, base 3.0/Main.
    - D: 티켓 04–06. X(브랜치를 딸 때의 3.0/Main tip)에서 딴 한 브랜치. 개선 후 세트가 끝날 때까지 3.0/Main merge 금지, 끝나면 merge하고 PR.
    - E: 티켓 07. 02·03·06 브랜치 tip을 merge한 브랜치 위에서 시작하는 draft. "after B, C and D merge, 3.0/Main is merged in and this becomes ready"를 적어.
  - PR 제목은 저장소 관례(`feat:`/`test:`/`docs:` … `(P11-NN)`), 본문은 `.github`의 TL;DR 템플릿.
  - 각 PR은 올리기 전에 /code-review를 돌리고, 나온 문제를 고친 뒤에 올려.
  - 올린 뒤에는 CI를 확인하고, 실패하면 새 커밋으로 고쳐.

  \## 실행 환경과 순서
  - 챗 갈래(04→05→06)는 네가 메인 체크아웃에서 직접 해. 실제 모델 실행은 내 `main-server/.env`로 하고, Docker가 떠 있어야 해. eval이 도는 동안에는 메인 체크아웃의 브랜치를 바꾸지 마.
  - 도보(01→02)와 셔틀(03)은 각자 git worktree에서 구현 subagent에게 맡겨. worktree에서는 `main-server/node_modules`를 메인 체크아웃 것에 심볼릭 링크하고, `pnpm run`/`pnpm install` 대신 `node_modules/.bin/…`과 `node`를 직접 써(메모리 no-pnpm-run-in-symlinked-worktree). 테스트가 이상하게 실패하면 prisma generate부터(메모리 stale-prisma-client).
  - 순서:
    1. 04 브랜치를 따고 X를 기록한 뒤, 개선 전 세트를 백그라운드로 시작해.
    2. 그동안 01과 03 subagent를 띄워.
    3. 02는 01이 끝나면, 05와 06은 04 다음 차례대로, 07은 02·03·06이 끝나면 시작해.
  - 셔틀 원본은 `shuttle-log-2026-11-02_03/`(4개 파일). gzip해서 README가 말하는 `eval/shuttle-days/`에 넣어.
  - 실제 모델 실행: 매번 명령, 커밋, 설정, 예상 비용을 스펙과 남은 예산에 맞춰 확인한 뒤 묻지 않고 진행해.
    - `--model anthropic/claude-haiku-5.5`를 붙여(.env에 ASSISTANT_MODEL이 없음).
    - P4와 holdout은 기본값 4,000 tokens, P19는 `--max-output-tokens 1000`.
    - 매번 `--budget`과 `--yes`를 붙여.
    - 총 USD 10을 넘게 될 실행만 멈추고 나한테 물어봐.

  \## 끝나면
  한국어로 보고해:
  - PR 목록과 머지 순서
  - 갈래별 개선 전·후 숫자: 도보는 두 기준과 채택 여부, 셔틀은 MAE와 기준선, 챗은 임계값·layer·holdout·회귀
  - 쓴 비용
  - 멈췄거나 못 한 것"
- [안진영, 11-05, [#205](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/205)] (the tutorial's place pin removed by a tap on the map, kept while panning; lightly edited) "P13 수정 사항. 빨간 핀은 확대되고 해당 지점을 강조해 주는 역할이야. 맵을 이리저리 둘러보는 건 괜찮지만, 지도를 터치해서 새내기 튜토리얼의 정보 보기 상태에서 벗어나면 빨간 핀을 없애 줘야 함."
- [안진영, 11-05, [#210](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/210), [#207](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/207)] (A01 built ahead of P07 on its own branches; lightly edited) "일단 A1을 브랜치를 파서 구현해 놓고, 나중에 P07이 머지되면 rebase한 다음 merge하면 안 되나? 기다리는 것보다 먼저 구현해 두는 게 나을 것 같아서."
- [함재현, 11-05, [#211](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/211)–[#213](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/213)] (P12-01 to 03 in three sessions; the prompts were cut to half and checked again before they ran)
  "/ask-matt 이제 저거 ci 다 돌면 머지하고 티켓 작업 시작할건데, 티켓 01~06을 각각의 세션에서 돌릴 거임. 근데 병렬로 돌릴 수 있는 티켓들은 동시에 여러 세션으로 돌리고자 함. 병렬로 돌릴 수 있는 것들 알려줘. 3개 동시 - 3개 동시 이정도로 2번 나눌 수 있으면 좋을 듯?"
  "/ask-matt 일단 1, 2, 3번 프롬프트 각각 짜줘. '각각 브랜치 따기' - 유의사항 - pr 올리기(영어로, 3.0/Main 타겟) - 리뷰 대기 형식으로. 유의사항에는 단순히 백그라운드 무거운 작업 덜하기 이런 것뿐 아니라 각각의 티켓에서 참조해야 하는 파일 순서나 중복으로 읽으면 안 되는 것들 뭐 그런 거 포함이야. p05 티켓들 구현한 세션의 첫 프롬프트 확인해보고 양식 대충 파악해서 1,2,3번 티켓에 대한 프롬프트도 꼼꼼하게 짜줘."
  "음 꼼꼼히 적으라고는 했지만 너무 과해. 절반 수준으로 줄여봐 다. 그리고 x 태그 달고 테스트는 언제 돌리는 거지?"
  "근데 네가 적어놓은 티켓 프롬프트에 12-x가 있으니 수정해야 하지 않을까 그러면? … 그리고 2,3 프롬프트에 '세션 1과 같다'는 알아서 클로드가 다른 세션 중 세션 1이 뭔지 알 수가 있음? 그리고 티켓 3 프롬프트에 통합 테스트나 컨테이너 얘기가 나오는데 테스트 돌릴 게 없는데 도커가 필요함? 꼼꼼히 검토하고 다 네가 다시 읽어보고 생각해봐"

## Testing and verification

- [함재현, 10-30, P05] (what the metrics measure, and what each run must record)
  "메트릭 뭐에 대한 거 평가해야 하는지 검토해보고, 각각의 기능에 대해서 어떤 요소를 어떻게 평가해야하는지 작성해봐. 그리고 그게 새로운 test나 ci 추가에도 연결되는지 알려줘"
  "음 근데 조건에 맞는 행사/파티를 찾아주는지에 대한 test도 필요하지 않나 예를 들면 '공연'가는 파티 찾아줘라 했을 때 오타 난 건 잡는지, 콘서트라 적힌 것도 잡는지, 전부 다 찾는지 등등 뭐 그런거? p19의 ai metric에 어느 정도 되어 있나? 한 번 찾아보고 알려줘"
  "방금 네 답변이랑 직전 답변, 즉 메트릭에 관한 내용을 새롭게 md로 작성해줘. 그리고 결과와 성능에 대한 테스트인 만큼, '어느 시점에, 어떤 커밋 버전으로 돌린 건가?' 등 '이걸 이렇게 바꿨더니, 이렇게 좋아졌다'로 연결하기 위해 기록해야 할 유의사항들까지 정리해서 아까랑 같은 디렉토리 (snunow)에 넣어주고 말해"
- [함재현, 10-31, [#134](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/134)] (the large world of ticket 02b)
  "그리고 우리 프로젝트 조한테 메트릭이 굉장히 중요하거든? 특히 '우리 앱의 ai chat assistant가 ~~한 조건의 파티 찾아줘 했을 때 올바르게, 조건에 해당하는 모든 파티를 다 찾아내는가' 등의 성능 테스트는 매우 중요함. 그래서 말인데 02번 티켓에서는 어느 정도 검증을 목표로 두고 잇는 건지 말해줘봐"
  "근데 성능을 제대로 판별하려면 우리가 실제로 서버에 수백~천단위의 파티를 만들어놓고 돌려서 확인해봐야 하는 거 아님? 테스트로 확인해볼 수가 있나"
  "일단 '부담을 줄이는 방법'을 우리도 적용하도록 티켓이나 스펙 수정이 이 필요하다면 수정해봐. 그거까지 하고서 리뷰어 코멘트 답글 남겨봐"
- [함재현, 10-31, [#136](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/136)] (the human labels as an artifact instead of YAML)
  "이거 아티팩트로 문제로 만들어서 어떻게 못하냐? 일일이 yaml 파일 수정하기 빡센데 링크 두 개 주고 주관식+객관식으로 답 채우면 너가 아티팩트 읽고 파일 채우는 방식으로 어려움?"
  "됐음. 나머지는 다 수정했어. 그리고 second 라벨러 꺼도 동일한 양식으로 아티팩트로 만들어서 주면 완성해서 얘기해줄게. …"
  "합의 결과 다 추천대로 ㄱㄱ. 두번째 라벨러는 '김태현'인데 깃허브 프로젝트에 있으니 아이디 찾아봐. 내가 알기론 TaeHyun79임."
- [김태현, 11-01, P04] (asked whether the metric could show improvement and technical depth at all) "이거 metric 자체를 좀 평가리뷰해봐, 이것들로 개선과 technical depth를 보여줄만 한지. 기록을 남기고 하는과정에서 실제로 의미가 있는 과정일지"
- [김태현, 11-01, P04] (an artifact with start and stop buttons for the 30 test walks) "도보 측정하는거, 아티팩트로 만들어서 뭐 출발할때랑 도착할때 버튼 눌러주면 알아서 기록 남도록 해줄 수 있나? 30쌍, 내가 일일이 보고 타이핑해서 기록 남기지 않고"
- [김태현, 11-01, P04] (the label review as an artifact, with the world's parties shown)
  "응 수정한다는건 전부 반영해주고, 라벨 검토는 총 40개인가? 7개 포함해서 전부다 아티팩트로 만들어서 보내줘봐, 너가 매긴 결과까지 포함해서 검토할게, 그게 더 정확하지?"
  "지금 아티팩트에 내가 판단하기에 정보가 부족하지 않아? 일단 이 세계에서 각 파티들에 대한 정보도 필요한걱 ㅏㅌ은데, 어떻게 생각해. 그래야 내가 이게 정답인지 틀린지를 알지"
- [김태현, 11-01, P04] (a review of #160 that checked whether the scoring code changed) "이제 #160 동일하게 PR 설명하고 리뷰해줘. 베이스 맞춰야 되면 맞추고, 그리고 특별히 혹시 160 구현 내용이 채점코드를 바꾸는지 알려줘. 메트릭 비교때문에."
- [함재현, 11-01, [#152](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/152)] (words people really post: food, games, and answers past the 20-card cap)
  "단순 오타 말고 약간 인간이 사용하는 맥락을 이용하는 예시는 없나? 예를 들어 에그타르트 먹으러 가실 분, 두쫀쿠 사러 가실 분 이라 하면 '디저트'라는 키워드에 잡히는 것처럼"
  "응 음식 상위어랑 취미도 몇 개 넣었으면 좋겠는데, 예를 들면 '롤 5대5하실 분 구함' 또는 '증바람 5인 너만 오면 고' 등등? 이건 게임 검색했을 때 나와야겠지? 더 많은 좋은 예시를 웹 검색을 통해 생각해보고 나에게 제시해봐. 바로 넣지 말고. …"
  "1. 전부 2. 커피 마시는 모임도 그냥 디저트에 넣어. 커피만 먹으러갈지 가서 뭘 더 살지 모르니까. 그리고 정답이 20장을 넘겨서 다 못 고르는 그런 예시도 내가 grilling할 때 원했던 건데, 이런 것도 테스트 하고 잇는 건가? 즉 운동 파티 구해줘 하면 하위어까지 해서 20개 넘기는데 20개 제한 때문에 20개만 내놓으면 누락되는 거니 그만큼 감점이 있어야 하니까. …"
- [함재현, 11-01, [#185](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/185)] (one bundled run after 10, 11 and 12 instead of one run each, held on 11-02 until the network was stable)
  "ㅇㅇ 합친 글의 반복 문제 프롬프트 고치자 티켓 11이나 12에서. 그리고 reasoning 한도 문제 저거... 지금 테스트 돌리는 게 구현 늦어지는 것의 레전드 병목이거든? 솔직히 지금 10, 11, 12 한 번씩 테스트 갈기는 것도 못마땅해. 10, 11, 12랑 reasoning한도나 프롬프트 고치는 거 등등 적당히 묶어서 안되냐? 테스트 돈도 문제고 시간도 문제인데"
  "ㅇㅇ 전부 묶음으로 가자. …"
  "일단 도커 restart했음. 뒤에 --case 저거도 승인. 실행 전에 질문 있는데, 추론을 4000한도까지 올리면 openrouter key를 얼마나 더 쓰게 되는 거지? …"
  "음 그러면 이따 도착해서 네트워크 안정된 상태에서 내가 승인할 테니 지금은 아무것도 하지 마."
- [안진영, 11-02, [#177](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/177)] (the P6 eval set: one right answer per case, and an ask when a request is ambiguous; lightly edited) "'둘 다 정답'은 지양해야 해. 혹시 남은 49개 중에도 둘 다 정답인 케이스가 있니? 되도록 에이전트 자체가 deterministic해야 해. 물론 그건 나중에 P11 이후 improve 파트에서 할 거지만. 그리고 웬만한 애매한 건 되묻기를 하는 게 정석이야."
- [안진영, 11-02, [#177](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/177)] (labels that stay right as the date moves, and tutorial answers that look beyond the tutorial; cut here; lightly edited) "거절에서 '일요일 2시 4층 6인실' 같은 metric은 날짜가 지나면서 일요일이 3일 안으로 들어올 수도 있으니, 이렇게 하지 말고 '4일 뒤' 같은 식으로 바꿔. 그리고 그룹스터디룸은 먼저 파티 초대를 보내고 승인이 나야 예약하는 거 아니야? 그리고 튜토리얼 관련 라벨은 그런 식으로 하는 게 아니야. 이건 정보 제공이 목적이므로 '튜토리얼에 없다'가 아니라 뭐든 다 찾아서 알려 줘야 해. … 학교 시설을 물어볼 때는 일단 앱 내 정보를 찾아보고 답변하고, 그래도 없으면 확인되지 않는다고 하면 돼."
- [안진영, 11-02, [#177](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/177)] (two more cases for 관정 seat booking; lightly edited) "그리고 '관정 열람실 아무 자리나 예약해 줘'라는 요청에 시간을 물어보는 케이스 하나, '아무 자리나 지금부터 두 시간 예약해 줘'라고 했을 때 예약해 주는 케이스 하나, 이렇게 두 개 넣자."
- [함재현, 11-02, P05] (the failures of A–D read from the runs' own records, not from the session) "다시, 실험 a, b와 c, d에서 ai가 못한 점을 요약하고, 원인을 분석해서 어떤 방향으로 수정하면 좋을지 md파일로 정리해봐. ~/desktop/snunow 폴더에 넣어줘. 그냥 추측 및 이 대화 세션에서 찾아 넣지 말고, 다시 각 실험을 돌린 pr들로 들어가서 결과 분석 파일을 읽고 분석해서 꼼꼼히 남겨."
- [김태현, 11-04, P04] (the ±2-minute walking criterion passed almost every short walk)
  "근데 +- 2분안이라고 하는데, 이거 실측값중에 애초에 걸리는 시간이 5분 이내인것도 많지 않아? 기억상 2~3분 데이터도 많은걸로 아는데, 그럼 걔네는 합격 범주가 15분 걸리고 이런 쌍에 비교해서 거의 무조건 합격하는 쪽 아니야?"
  "상대오차로 수정하고 싶은데, 아직 평가를 돌리진 않았잖아, 그니까 개선 테스트를 돌리진 않았잖아? 실측하고 그걸로 비교하기만 한거지, 이거 적용해도 문제 없지 않나?"
- [김태현, 11-05, P11] (measured at the branch point and after the change, apart from other AI work) "그 다른 ai를 건드리는 것들이랑 섞여서 평가 기준이 달라지지 않도록 평가는 브랜치를 판 시점, 그리고 개선을 한 시점 이렇게 하는거 맞지?"
- [함재현, 11-05, [#216](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/216)] (P12-06, the before and after sets, written by `/ask-matt` and cut here; on 11-06 a failed case turned out to be a wrong human label)
  ".scratch/iteration-3/P12-improve-ai-join-or-recruit/issues/06-before-and-after-measurement.md 이 티켓은 구현이 아니라 측정이야. … 바뀐 계획 (스펙보다 이게 우선이야) - 티켓 PR은 개선 후 측정을 기다리지 않고 승인되는 대로 머지돼. - 개선 후 측정은 3.0/Main이 아니라, p12-x 위에 아래 고정 커밋만 merge한 브랜치에서 해: …"
  "미술관이 맞는듯. 휴먼(나)이 라벨링을 잘못한 것 같아."

## Build, deployment and infrastructure

- [함재현, 10-28, P03] (an iOS Production build for 안진영's OTA check, after 안진영's request) "일단 지금 3.0/Main 기준으로 업데이트 하고 내 로컬에 새 브랜치 임시로 파봐. 그렇게 해서 최신 코드 받아오고 1번, 2번, 3번 사항 네가 다 확인해보고 수정할 수 있는 거 수정한 다음에야 내가 반드시 해야할 수밖에 없는 것만 남겨서 알려줘" → "빌드 중이면 컴퓨터 사용에 무리 안 가게 백그라운드 동작을 3개 이하로 돌려"
- [함재현, 11-01, [#144](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/144)] (switches that keep the new collector and Judgements off in Production until 08a) "ㅇㅇ 스위치 넣자. 05는 지금 없다했나? 없으면 넣고 그것까지 티켓이랑 프롬프트에 반영해야 하면 반영하고."
- [김태현, 11-03, P15] (a separate HE branch that touches no other branch or server) "지금 열린 PR이 P07 내용이거든? 이건 일단 제외하고 지금 3.0/Main에서 HE용 브랜치 따서 작업 시작하자, HE 브랜치에서만 작업할거고, 기존에 사용하고 있는 브랜치들이나 서버에는 아무 영향도 안줄거야 이번 작업으로, 나중에 P07이 리뷰 후에 머지되면 추후에 Main에서 HE로 한번더 머지해서 기능들 구현한거 가져올 수도 있고, 아니면 그냥  이상태로 HE 진행할거야, HE에는 P07 없어도 평가에 무리가 없을거라고 생각돼서.
  그럼 이제 계획 브리핑해봐"
- [김태현, 11-03, P15] (the `/implement-spec` for the HE branch, with no PRs) "/implement-spec .scratch/iteration-3/P15-he-preparation/spec.md 과 같은 폴더의 issues/01~07
  - 작업 위치: HE 워크트리 .claude/worktrees/he. 통합 브랜치는 이미 있는 3.0/P15-he야. 새로 만들지 말고, 메인 체크아웃과 다른 브랜치는 건드리지 마.
  - PR 없음: 티켓마다 subagent가 .claude/worktrees/he-&lt;NN&gt; 워크트리의 자기 브랜치에서 구현하고, 3.0/P15-he에 머지해서 커밋을 쌓아. rebase와 force push는 하지 마.
  - 순서: APK 마감이 오늘 23:59라서 01과 02를 먼저 동시에 진행하고, 둘 다 머지되면 바로 05. 03과 04는 01 다음, 06은 03·04·05 다음. 07은 HE가 끝나고 내가 말할 때까지 하지 마. APK가 마감에 늦을 것 같으면 바로 알려 줘.
  - 내 확인: 04와 06의 'Steps that wait for the PM's word'(origin push, swpp-a bootstrap, swpp-b 키 복사, 첫 배포와 수집, he-seed 실행)는 subagent에게 맡기지 말고 메인 세션에서 하나씩 나한테 묻고 진행해. 키 값은 절대 출력하지 마.
  - 금지: 스펙과 티켓에 없는 변경, 3.0/Main에 없는 기능, P07을 대신하는 것. 네이티브 파일(app.json, app.config 설정, plugins)도 건드리지 마.
  - 규칙: 테스트 이름은 ADR 0007을 따라. 바꾼 소스 파일에는 AI-generated 박스 행(그날 날짜, 모델, TaeHyun79)을 달아. 티켓을 끝내면 기준을 체크하고 Status: done으로 바꾸고, ## Comments에 만든 것과 에이전트 사용량을 적어.
  - 환경: 워크트리마다 손대는 패키지에서 pnpm install --frozen-lockfile을 해. node_modules를 심볼릭 링크로 걸지 마. main-server는 테스트 전에 prisma generate를 돌려. APK는 JDK 17로 빌드하고, APK와 ZIP은 레포 밖에 두고 경로를 알려 줘.
  - 마무리: 다 끝나면 0e08f83 기준으로 /code-review를 돌려서 지적된 것을 고치고, 결과와 남은 일(07 등)을 정리해서 보고해."
- [김태현, 11-03, P04] (stopped the shuttle collector and pulled its logs before leaving the campus network) "@"SWPP/"
  이제 19시 넘었으니 끊어줘, 수집기도 아예 멈추고, 기록된 셔틀관련 로그 파일들 전부 가져와서 내 로컬에 저장해, 첨부한 폴더 경로에 폴더 하나 만들어서 거기에 데이터 담아줘, 크기가 너무 크면 압축해주고."
- [안진영, 11-04, P13] (the WSL VM crashed twice when five agents resumed at once; an audit first, then limits on agents and tests; two messages; lightly edited)
  "재개하기 전에 각 에이전트가 하려고 하는 일이 뭔지, 문제될 게 없는지 조사해 봐. 재개하라고 하자마자 WSL 자체가 죽어 버린 게 지금 두 번째야. 이걸 해결한 다음 재개하자."
  "3개씩 돌리자. 테스트도 제한하고 재시작해."
- [윤유상, 11-06, P23] (the DevOps documentation with an AWS architecture diagram, then its own Wiki page)
  "이제 DevOps Documentation을 만들어줘. AWS로 우리가 작업한 내역들을 정리해주면 돼. availability를 위해 어떤 structure를 선택하고, 각 구성요소가 어떻고 등등. 서버 아키텍처를 그림으로 그릴 때는 aws component 이미지로 깔끔하게 만들어줘."
  "WIKI에도 별도 페이지를 만들어서 올려줘. Wiki home 표에는 Supplementary 라고 적어도 돼."

## Documentation and communication

- [함재현, 11-01, P05] (every PR body and comment in English, closed PRs included)
  "아 그 전에, Pr 및 comment 다 영어로 수정해."
  "나 (함재현)가 올린 p05 관련 closed된 pr들 및 그 pr들의 코멘트에서 한글로 작성된 부분들 다 영어로 수정해줘. 닫힌 pr도 수정 가능하지? 본문 및 코멘트는."
  "최근 3일간 '김태현'이 올린 pr에 내가 단 코멘트들 closed까지 다 조사해가지고 한글로 된 부분 영어로 수정해줘"
- [함재현, 11-02, Wiki] (P05's runs written into the wiki's Testing Documentation from the PRs' own records; on 11-06 the Google Docs copy brought up to the wiki and updated with P12)
  "내가 깃허브에 올린 p05 관련 pr을 다 검토하고, 그 중에 테스트가 진행된 pr을 참고해서 테스트가 어느 시점에서 어떤 변화를 준 다음에 테스트를 진행했는지 너 혼자 정리해봐. a, b랑 c, d에서 어떤 식으로 진전에 대한 테스트가 이루어졌는지 p05에 대해서 요약한 걸 p05 : 아래에 적어. … 그리고 지금 본문도 r0p 돌리고 정리한 걸로 알고 있는데, r2, r3은 위에서 pr을 검토해보면 알겠지만 취소되었으니 그것도 수정하고 r0p, r0a, r1가 어떻게 결과가 달라졌는지, 그 이유는 어떤 것 때문에 생긴 것으로 추정되는지 pr과 pr에서 기록한 문서들을 참고해서 적어봐. …"
  "(Google Docs 링크) 이거 우리 조 google docs iter3 testing documentation인데 wiki에 있는 버전이 ahead거든? 위키에 있는 test doc의 내용을 google docs에 써줘."
  "이제 testing doc 내용을 p12에서 이루어진 발전 기록을 바탕으로 수정해야해. - p12의 01~06 티켓에 대한 pr 및 변경된 파일들을 읽어. - 특히 p06에서 수정 전-후에 대한 테스트를 진행했고 이를 기록한 파일들이 있을 거야. - 읽고 난 후 기존의 p05에서 정리한 양식이나 흐름을 참고해가지고 정합성 있게 문서를 수정해줘. 위키의 testing doc은 수정하지 마. google docs만 수정해. …"
- [김태현, 11-06, Docs] (the update rules for the Requirements and Specifications) "일단 지금 문서의 상태를 확인했어, 지금 문서는 iteration2 종료 시점에 업데이트한 상태 그대로고, 내가 하려는건 이 문서를 업데이트 하는거야. 업데이트 조건은 다음과 같아.

  1. 현재 시점 기준으로 업데이트함 (기능 추가, 이후 계획, 현재 구현 상태 등등), 새롭게 생긴 유저시나리오가 있을 수도 있고, iter2땐 안되지만 지금은 되는 것 등등이 반영이 되어야 함
  2. 당연히 drop하거나 지금 코드 베이스에 없는 설명이 들어가있다면 삭제가 되어야 함.
  3. 모든 문서의 설명과 글도 현재 시점 기준으로 업데이트를 함
  4. 구조 자체는 바꾸지 않음 (섹션, 큰 틀)

  이 조건에 맞게 업데이트를 해줘. wireframe 이미지를 넣는 부분은 할 수 있으면 이미지도 넣는데 그게 불가능하면 빈 자리로 놔둬도 돼, 대신 내가 채울 수 있도록 자리는 만들어놔야 해. 하다가 헷갈리거나 내 판단/허락이 필요하다고 생각되는 부분은 우선적으로 나한테 물어보고 작업해."
- [안진영, 11-06, Docs] (the Iteration 3 AI Collaboration Report, drafted from the repository; lightly edited) "이 문서가 지금 iteration 2에 맞춰져 있는데 iteration 3의 내용으로 써 줘. 문체와 글의 형식을 iter2 때의 글과 맞추고, 읽기 좋고 간결하게 작성해 보자. prompt log는 동료들이 작성할 테니 남겨 두되, 우리 GitHub repo의 모든 정보(PR, 이전 commit의 수정 내용 등)를 수합해서 문서를 채워 봐."
- [함재현, 11-06, Docs] (the Requirements and Specifications and the Design Documentation checked against the code, edits left to people)
  "(Google Docs 링크) 이거 이번 iter3 req & spec인데, 첨부한 req & spec guideline을 참고해서 다시 검토해봐. 수정은 네 자의로 하지 말고. 그리고 내용 중에 굵직한 '기능 별 아키텍처'나 어떤 구조 설계와 관련된 부분은 깃허브의 3.0/Main 최신 기준으로 코드를 읽어보고 해당되는 부분을 찾아서 그 구조랑 사실 관계가 맞는지 진위까지 판정해. 즉 네가 할 일은 내용이 잘 적혀 있는지, 그리고 글의 구성 자체가 주어진 spec guideline에 잘 맞는지 판단하는 거야."
  "네가 짚어준 내용을 카테고리화해서 '뭐가 누락되거나 잘못됐다' 하고 그 아래에 어떻게 고칠지 before -> after 형식으로 md파일로 ~/desktop/SNUNOW에 정리해봐. 당연히 네가 말한 근거도 같이 정리해야함. 구글 독스는 바로 건들지 말고. …"
- [윤유상, 11-06, P19] (the HE summary in the team's Google Doc before the Wiki, then a shorter issues table; the Doc link is left out)
  "Wiki에 반영하기 전에 먼저 … 여기에 포맷에 맞춰서 작업을 해줘."
  "근데 표가 너무 가독성이 안좋기는 해서 개선을 하긴 해야 할 것 같아. 현재 코드를 제거해도 괜찮지 않을까?"

## Planning, meetings and presentations

- [함재현, 10-24, Ideation] (Iteration 3's AI direction beyond the campus-tips idea already on the table, then user stories first, then 밥약; cut here)
  "우리 프로젝트의 ai 기능의 방향성에 대해 어떻게 확장해야 할지 고민 중이야. … 하지만 이것은 하나의 예시일 뿐이야. 이 스토리 및 기능은 이미 이야기가 나온 것이니 더 발전시키거나 생각해볼 필요는 없어. 나는 저 기능을 제외하고 다른 쪽으로 우리 ai 기능이 어떤 역할을 할 수 있을지 의견을 찾아보고 싶어. … 그래서, 네가 해야할 일은 1. 웹 검색을 통해 ai chat assistant를 둔 앱들이 많이들 지원하는 기능들을 카테고리로 묶는다. … 2. 탐색을 바탕으로 정리된 기능들을 검토하고, 우리 앱에서는 어떤 방향으로 ai를 발전시킬 만한지 아이디어를 적용해서 나에게 제시한다. 정도야."
  "다시 ideation을 해보자. 이번에는 기능에서부터 시작하기보단 user story를 먼저 생각해보자. 웹 서칭을 통해 새내기 대학생, 3~4학년 대학생, 교환학생 등이 겪는 문제점이나 질문사항 등을 정리해봐. 2020년 이후 정보로만 탐색해서 수집하고, 그걸 바탕으로 각각의 집단에 대해 어떤 기능이나 역할이 필요한지 생각해서 연장시켜봐"
  "밥약 관련된 거 좋은 것 같은데, 가볍게 과 선후배끼리 이어주고 질문도 ai가 어느 정도 제안/요약/전달하는 역할로 두면 좋을 듯함. … 그리고 밥약을 촉진하는 앱이 시중에 있는지도 검토해보고 그 결과까지 md파일에 작성해봐"
  "음 ㅇㅋ '선우밥', '스꾸친', '이화여대 밥약' 등의 대학생 밥약 서비스 플랫폼을 검토해보고, … 기능-앱 가로 세로 그래프 그려서 ox로 지원 기능 표시해."
- [함재현, 10-24, Ideation] (a number that shows a 밥약 match works, a short intro for the team, and on 10-25 a question to the TA about keeping a narrowed matching feature; cut here)
  "음 일단 팀원들의 좋은 평가를 받은 의견이야 밥약 쪽을 발전시켜보면 좋을 듯. 근데 이게 Testing 및 evaluation 과정이 있어야 하거든? 즉 '어떤 기준이 이 기능의 잘 되는 조건인가'에 대한 테스트가 수치적으로 들어가야함. … 즉 밥약을 매칭해준다고 했을 때 얘네가 정말 케미가 좋은 조합이라는 걸 숫자로 증명할 수 있는 메트릭이 있을까 이게"
  "ㅇㅋ 일단 그러면 '매칭의 유사성 성능 척도를 수치로 측정하는 방법'에 대한 논의를 지금껏 했잖아, 그 내용을 전부 정리해서 desktop/snunow 폴더 아래 '매칭 메트릭 정리.md' 생성해서 정리해줘. …"
  "그 다음에 팀원에게 이 방식을 소개해주기 위한 10문장 내외의 방식 소개를 쉽고 친절하게 (모두가 알 수 있게) 적어줘봐. 그리고 한계점도 적어봐. …"
  "음 이번에는 ta에게 질문을 남겨야하거든? iteration 1 미팅 때 매칭은 메트릭이 모호하고 뭐가 잘 되는 건지 파악하기 어려워서 피하는 걸 추천한다고는 했어. 근데 내가 물어보고 싶은 건 '매칭 쪽을 뺄까 하다가 좋은 유저 스토리/시나리오가 있어 스코프를 줄여 진행해볼 생각이 있다. … 이걸 ta에게 보낼 수 있도록 내용 및 문장 정리해봐"
  "근데 조금 수정할 거 있는데, 우리는 단순히 후배의 니즈에 맞는 선배를 매칭해주기보다는 그냥 서로 윈윈인 관계가 되었으면 하거든? … 검토해보고 알려줘. 그 후 내가 대답 듣고 저 글에 대해 수정도 지시할게"
  "아 그 다른 기능의 평가를 네가 조금 잘못 알아들은 것 같은데, 매칭 시스템 말고 ai assistant 이런 거에서 유틸기능 제공하고 그런 기능들에 대해서는 메트릭도 객관적이고 성능도 숫자로 표현하기 괜찮은 상황이다. 매칭은 근데 좀 애매하긴 한데 이렇게 시도해볼 생각이다 이런 맥락이었음"
- [윤유상, 10-24, Ideation] (the night before the kickoff: user scenarios and the Assistant's depth; cut here)
  "내일 Iteration 3 미팅을 하게 될 것이고, 가장 주요하게 user scenario 구체화와 technical depth - agent 쪽으로 좀더 아이디에이션을 해당 세션에서 진행하려고 해. … 첫 번째는 AI assistant 관련 scenario 및 technical depth이고, 두 번째는 행사나 모집글 관련 scenario 및 technical depth야."
- [함재현, 10-25, Slides] (a 1:30 script for a teammate presenting the Assistant's structure) "이거 슬라이드 6,7번이 우리 ai chat assistant의 구조 다이어그램 관련된 내용이야. 나는 구조 (vercel ai sdk, tool 주고 시스템 프롬프트에 대충 어떤 내용 있고 그런 거)를 대략적으로는 알고 있는데 나 말고 구현하지 않은 다른 팀원이 발표 때 말을 해야하니 저 두 슬라이드에 대한 내용을 **1분 30초** 분량 정도로 설명할 수 있도록 대본을 짜줘봐."
- [김태현, 10-26, Schedule] (split P4 and P5 into one Assistant task per user scenario) "우리 스케줄에 좀 변경을 줄거야, 어떻게 할건지 말해줄게.
  P4와 P5를 합친다음에 더 세분화할거야, user scenario별로 구현할 AI feature를 구체화했거든, 그 단위로 task를 나눌거야.
  A. 공강에 밥 + 공강에 파티
  B. 갈수 있는 행사에 있으면 합류 + 없으면 모집 (중복 판단)
  C. 새내기 패키지 + 관정 예약
  D. 쓸수록 똑똑해지는 입력
  이렇게인데, 전부 AI assistant에 관련된 task이고 구현 방법과 내용은 따로 구체화를 할거라서 너가 신경쓰지 않아도 돼. 그냥 이런것들을 구현하는 task로 스케줄표의 P4와 P5를 수정한다, 만 알고 있으면 돼, 그리고 지금 P18 document는 위 task를 사람당 하나 맡을거라 네명 다 worker로 고쳐놓을거야"
- [김태현, 11-02, P15] (started HE preparation with a first plan and the course notice) "@"Week10/Week 10. HE Template.xlsx"
  P15 HE 준비를 하려고 해, 일단

  Heuristic Evaluation 안내
  11월 4일 수업 시간에 Heuristic Evaluation(HE)을 진행합니다.
  각 팀은 평가자 4~5명에게 usability heuristics에 따라 앱을 평가받게 됩니다. HE 템플릿도 함께 공유드리니 참고하여 앱을 개선해 주세요
  원활한 평가를 위해 아래 사항을 준비해 주세요!

  * APK 제출 및 설치: 기기에 설치하여 실행할 수 있는 APK 파일을 ZIP 형식으로 압축해 11월 3일 23:59까지 eTL에 제출해 주세요. 팀별로 배부된 기기에는 제출한 APK 파일로 앱을 설치하고, 정상적으로 실행되는지 미리 확인해 주세요.
  * 평가 환경 준비: 팀별로 노트북 2대를 준비해 주세요. 평가자들이 앱의 컨셉과 주요 사용 흐름을 확인할 수 있도록 더미 데이터와 필요한 테스트 계정도 준비해 주세요. 서버가 필요한 앱은 평가 시간 동안 서버를 실행해 두고, 평가용 기기에서 정상적으로 접속되는지 미리 확인해 주세요.

  ---
  이게 기본 정보고 첨부한 xlsx 파일이 참고하라는 HE 템플릿이야. 일단 내가 생각중인 기본적이 내용은 다음과 같아

  1. HE용 서버는 지금 받은 서버중에 안쓰고 있는 swpp-a 학교 서버를 사용한다. 지금 아무것도 안올라가 있는데, HE 용으로 브랜치를 3.0/Main에서 파고 데모데이터나 HE 전용 테스트 계정 등을 넣는 작업을 해서, 해당 브랜치를 swpp-a 서버에 올려 HE에 사용한다.
  2. 시점은 일단 지금 열려있는 PR들이 모두 들어간 3.0/Main에서 가져온다.
  3. 일단 HE에서 보여줘야하는 것에 따라 데모데이터를 어디까지 가져올지, 어디까지 실제 데이터를 사용할지를 정해야 하는데, 기본적으로 파티들은 데모데이터로 만들생각이다. 셔틀과 행사는 수집이 잘 작동하기에 그대로 사용하고, 파티와 친구, 각 친구들의 가짜 시간표, 데모 테스트 계정들의 시간표까지는 가짜로 채워넣을 생각이다.
  4. 시간표나 기타 데모데이터를 제공해줘야하기 때문에 다들 snu 계정을 가지고는 있지만 이게 아닌 테스트 계정을 사용해야 하는데, 그럼 우리 앱의 기존 로직을 살짝 틀어서 우회하거나 해당 브랜치에서만 로그인 시스템을 좀 바꾼다거나 해야할 것 같은데 이거에 대해서는 논의가 필요하다.


  여기까지 내용 기반으로 /grill-with-docs 해줘. 목표는 작업을 시작하기 위해 나와 너의 이해관계를 맞추고 스펙을 구체화, 확정하는거야."
- [함재현, 11-04, Slides] (the TA meeting slides checked against the PRs and the sessions) "이거 ta meeting에서 발표할 자료인데, 전체 읽어보고 확인이 필요한 부분 검토해서 확인해봐. 즉 깃허브에 직접 pr이나 코드 구조 필요하면 확인해서 매 슬라이드마다 잘못된 부분 없는지 확인해. 그리고 특히 p05 파트의 경우 내가 구현한 만큼 내 대화 세션에도 관련 내용이 많이 남아있을 수 있으니 참고할 수 있다면 참고해도 좋음. 특히 테스트 관련해서 뭐가 실패했고, 몇 개 통과했고 그런 수치 맞는지 꼼꼼히 확인해봐."
