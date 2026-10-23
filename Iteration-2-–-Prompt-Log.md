# SNU Now: Iteration 2 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-–-Iteration-2).

Prompts sent to Claude Code during Iteration 2 (2026-10-10 ~ 2026-10-23), quoted verbatim, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

## Spec, scoping and working rules

- [함재현, 10-17, P07] (the /grill-with-docs that started the P07 spec; cut here) "/grill-with-docs 현재 앱에는 여러 가지 기능들이 있는데, 메뉴/셔틀위치/식당/공부공간(아직 구현안됨) 등을 파악하는 util 기능들과, … 이번 P07에서는 현재 메인 화면 하단 바 바로 위에 있는 검색창을 눌렀을 때 ai와의 챗을 할 수 있는 ui 화면 및 기능을 추가하고자 함. … 이 p07에서는 그걸 위한 langchain, langgraph, 이런 툴들과 … 인간의 Prompt로부터 필요한 내용을 파싱하고, 정제된 데이터로 넘기고, 따라서 정확도를 높일 수 있는 툴들을 같이 설계하고 싶어."
- [함재현, 10-17, P07] (working rule added to every /implement that followed) "… 에이전트를 여러 개 돌리거나 테스트를 백그라운드에서 여러 개를 동시에 돌릴 때 cpu, ram 등 이 기기의 resource 사용량이 지나치게 올라가지 않도록 할 것. 동시에 작업하는 것은 3개 이하로 둬."
- [안진영, 10-18, P13] (a `/grill-me` with a baseline plan and reference screenshots; the plan's table is cut here) "/grill-me 그 와중에 우린 p13 구현을 해보자. p13은 timetable ocr이고 지금 우리 앱에서 시간표올리는곳에서 시간표 사진만 올려도 자동으로 정보를 추출해서 (ocr) 시간표 칸에 적용되고, 앞으로 우리 퀘스트 등에도 반영되도록하는거야. 기본적인 ocr은 일단 on device로 구현해보자. 다음 plan을 baseline으로 삼고 너가 수정하거나 다르게 구현하고싶은 부분이 있다면 그렇게 해도 좋아. 사진은 다음 레퍼런스를 참고해서 만들고, 실제로 돌려보며 정확도도 분석해. 사진 : "C:\Users\andy0808opp\Downloads\KakaoTalk_20261018_010503540_01.zip"

  계획 : 1. 보여준 4장에서 실제로 달라지는 것
  차이 / 예시 (첨부 사진) / 대응
  시간 라벨 형식 / SNUTT: 9…23 (24h) / 에브리타임: 9,10,11,12,1,2…8 (오전·오후 표시 없음) / 라벨 순서로 12h 펼치기 (아래 §2)
  시작 시각·세로 배율 / 9시부터 시작하지만 한 시간당 픽셀 수가 사진마다 다름 / 매 이미지마다 직선 피팅
  열 개수 / 월–금, 또는 월–토(3번째 사진) / 요일 헤더 OCR로 열 위치 결정
  …"


## Implementation and design

- [함재현, 10-19, [#106]] "… 흔들림은 티켓에 "/diagnosing-bugs로 폰에서 먼저 확인"이라고 적혀 있지만 그 단계는 건너뛰어. 대신 원인이 무엇이든 루프가 생길 수 없는 구조로 고쳐: … 새 라이브러리(react-native-keyboard-controller 등)는 설치하지 마. … 나는 다 끝난 뒤에 직접 빌드해서 폰으로 확인할 거야. 세션 중에 폰 확인을 요청하지 마."
- [안진영, 10-22, [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)] (three messages in a row; the second and third were added while the agent worked, and turned the fix into an inventory and a plan PR first)
  "자 우리도 fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자 일단. 그거때문에 아예 틀리는 경우가 있는거같아, 아님 할수있는데 거절하는경우도 있는거같아서. 그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐"
  "그리고 다크모드는 [Image] 못읽는거같아 너무 특정케이스에 대해서 rule based로 하면안될듯?"
  "그리고 일단 어떻게 고쳐야할지 계획나오면 pr올려"

## Verification, build and environment

- [함재현, 10-23, P20] (checking all six P20 tickets on the phone at once; the last message came after the fix for #125's review, which made presses at the left edge work over an open panel or sheet)
  "이제 p20 구현은 다 되었으니 폰으로 확인할 일만 남았음. 이거 빌드 다시 해야됨? …"
  "그럼 안드로이드 폰에서 쓴다 치고 도커로 해보자. usb 연결해야됨? 내가 해야하는거 알려줘"
  "싹다 잘 됨. 티켓에 정리해줘. 도커랑 메트로 다 끄고, env도 다시 정리해"
  …
  "오 잘 되는 것 같은데, 네가 한 번 더 해볼래?"

## Documentation

- [함재현, 10-23, Wiki] (gathering this page's own entries from the sessions; nothing was posted until reviewed) "프로젝트 깃허브 위키에 있는 prompt log 문서 양식 확인해보고, 안진영이 이미 쓴 예시들 양식 읽어봐. 그러고 각각의 카테고리에 대해 내 세션에서 찾을 만한 프롬프트들 다 뒤져봐. '생략'이나 '...' 등이 필요하면 적당히 넣어서 분량 조절하고. 깃허브에 올리지 말고, 나에게 (카테고리) - (내 프롬프트) 이런 식으로 뭐 넣으면 좋을지 검토해서 말해"

