# SNU Now: Iteration 2 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-–-Iteration-2).

Prompts sent to Claude Code during Iteration 2 (2026-10-10 ~ 2026-10-23), quoted verbatim, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

## Spec, scoping and working rules

- [안진영, 10-18, P13] (a `/grill-me` with a baseline plan and reference screenshots; the plan's table is cut here) "/grill-me 그 와중에 우린 p13 구현을 해보자. p13은 timetable ocr이고 지금 우리 앱에서 시간표올리는곳에서 시간표 사진만 올려도 자동으로 정보를 추출해서 (ocr) 시간표 칸에 적용되고, 앞으로 우리 퀘스트 등에도 반영되도록하는거야. 기본적인 ocr은 일단 on device로 구현해보자. 다음 plan을 baseline으로 삼고 너가 수정하거나 다르게 구현하고싶은 부분이 있다면 그렇게 해도 좋아. 사진은 다음 레퍼런스를 참고해서 만들고, 실제로 돌려보며 정확도도 분석해. 사진 : "C:\Users\andy0808opp\Downloads\KakaoTalk_20261018_010503540_01.zip"

  계획 : 1. 보여준 4장에서 실제로 달라지는 것
  차이 / 예시 (첨부 사진) / 대응
  시간 라벨 형식 / SNUTT: 9…23 (24h) / 에브리타임: 9,10,11,12,1,2…8 (오전·오후 표시 없음) / 라벨 순서로 12h 펼치기 (아래 §2)
  시작 시각·세로 배율 / 9시부터 시작하지만 한 시간당 픽셀 수가 사진마다 다름 / 매 이미지마다 직선 피팅
  열 개수 / 월–금, 또는 월–토(3번째 사진) / 요일 헤더 OCR로 열 위치 결정
  …"

## Implementation and design

- [안진영, 10-22, [#113](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/113)] (three messages in a row; the second and third were added while the agent worked, and turned the fix into an inventory and a plan PR first)
  "자 우리도 fix branch ocr에서 파서 좀 고쳐보자 시간표를 신뢰도 값을 신경쓰지말고 반영해보자 일단. 그거때문에 아예 틀리는 경우가 있는거같아, 아님 할수있는데 거절하는경우도 있는거같아서. 그리고 그전에 일단 inspect해보고 일반적인 시간표 사진줬을때 실패할수있는경우를 찾아보고 고쳐봐"
  "그리고 다크모드는 [Image] 못읽는거같아 너무 특정케이스에 대해서 rule based로 하면안될듯?"
  "그리고 일단 어떻게 고쳐야할지 계획나오면 pr올려"

## Verification, build and environment

_(to be filled by the members)_

## Documentation

_(to be filled by the members)_
