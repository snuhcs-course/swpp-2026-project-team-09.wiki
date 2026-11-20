# SNU Now: Iteration 4 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 4](AI-Collaboration-Report-–-Iteration-4).

Prompts sent to Claude Code during Iteration 4 (2026-11-07 ~ 2026-11-20), quoted verbatim or lightly edited, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

> **TODO (윤유상, 김태현, 함재현):** this page holds 안진영's entries so far. Add your own under the same headings, in the same form: `- [name, MM-DD, task or PR] (what the prompt was for) "prompt"`.

## Spec, scoping and working rules

- [안진영, 11-14, A2] (before planning A2: what Iteration 3's move to the Claude Console had shown; lightly edited) "지난 Iteration 3에서 OpenRouter를 Claude Console로 바꿨을 때, 동작에 차이가 없다는 것을 확인했었나? 그때 실험 결과가 어떻게 나왔는지 정리해 줘."
- [안진영, 11-14, A2] (closing the Iteration 3 pull requests and starting again from a teammate's plan; the pasted plan is cut here; lightly edited) "그 작업은 close하고, 조금 더 다듬은 계획으로 Iteration 4에서 새로 구현해야 할 것 같아. 스케줄표에는 없지만 대략적인 계획은 다음과 같아. … 브랜치는 어떻게 관리하면 좋을까?"
- [안진영, 11-15, A2] (how the session divides the work between models; lightly edited) "Fable 5.2가 전체 오케스트레이션을 맡고, 서브에이전트는 Opus 5.5 medium을 사용해서 토큰을 적절히 아끼면서 개발해 보자."
- [안진영, 11-15, [#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)] (during the A2 grilling: cutting the statistics out of the scope; lightly edited) "통계는 구현하지 말고, 키 전환 위주로만 구현하자."
- [안진영, 11-15, [#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)] (during the A2 grilling: no new AWS permission for the running server; lightly edited) "Terraform 코드는 건드리지 말고, 우리가 키 목록을 넘겨주는 쪽이 나을 것 같아. 키를 추가할 때만 신경 쓰면 되니까. 특정 기능이 생길 때마다 권한 설정을 바꾸면 나중에 유지보수하기 어려워질 것 같아서."
- [안진영, 11-15, A2] (after the spec merged: several keys of one provider, chosen from a list; lightly edited) "같은 provider 안에서도 키를 여러 개 등록해 두고 드롭다운으로 바꿀 수 있게 하는 것을 기대했어. 그러면 전환이 1분 안에 바로 반영되고."
- [안진영, 11-18, P15] (the four bugs a tester reported, before any fix; lightly edited) "보고된 문제를 하나씩 원인부터 파악한 다음, 어떻게 고칠지 한 줄씩 간결하게 보고해 줘. 괜찮으면 수정마다 티켓을 만들어서 고치고 PR을 올리면 될 것 같아."
- [안진영, 11-18, P15] (the development machine stopped under the test runs; lightly edited) "작업 도중에 WSL이 종료됐어. 부하가 너무 크게 걸린 것 같은데, 원인을 조사하고 다시 발생하지 않도록 조치한 뒤에 재개해 줘."

## Building features

- [안진영, 11-18, [#354](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/354)] (P15-51: one ticket for the campus short names and the cached system prompt; the list of names is cut here; lightly edited) "시스템 프롬프트는 용어집 추가와, 캐싱이 효율적으로 되도록 하는 포매팅(내용 변경은 최소화)을 한 티켓으로 묶으면 돼. 그 뒤에 metric 점수가 비슷하게 유지되는지, 실제 API 비용을 보고 캐싱이 이전보다 잘 되는지도 PR에 보고해 줘. 실험은 OpenRouter가 아니라 Anthropic(Claude Console)으로 진행해. 용어집은 앞으로 계속 늘어날 수 있으니 고치기 쉬운 형태로 만들어 줘. 정보는 내가 구어체로 줄 테니, AI agent가 이해하고 활용하기 좋은 형태로 정리해 줘. 정보: 학내 구성원들이 자주 쓰는 줄임말과 은어는 다음과 같다. 학관 → 학생회관, 윗공대 → 300~303동과 그 주변 건물들이 모여 있는, 서울대에서 고도가 가장 높고 정문에서 가장 먼 공대 건물들. …"
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: what reading a timetable image must do, with five screenshots attached; lightly edited) "어떤 형태의 시간표든 왼쪽 축에 적힌 시간을 따라 읽고, 이름이 정확히 같은 과목들을 한 과목으로 묶고, 모든 텍스트를 오류 없이 읽어낼 수 있도록 개선해야 해. 신뢰도 기반 점수는 없애는 쪽을 검토해 줘. 실사용 성능이 기대에 미치지 못했어. 실험을 해 보고 개선이 어렵다면 Haiku 기반으로 전환해. 그 경우 정확한 형식으로 결과가 나오도록 사전지식이나 도구를 조금 만들어서, 아주 단순한 모듈로도 잘 동작하게 해 줘."
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: going to the model-based reader, with a budget and the failures reported most; lightly edited) "그러면 VLM 기반으로 가는 게 맞겠어. 이 작업에서 10달러를 넘지 않는 선에서 다양하게 실험하면서 성공률 100%를 목표로 해 보자. 특히 많이 보고된 실패 사례는, 화·목에 같은 이름으로 열리는 강의를 서로 다른 강의로 잡는 경우와 몇 글자를 잘못 인식하는 경우였어. 시간표 앱마다 형식이 다양하니, 특정 형식에 의존하지 않도록 범용적으로 설계해야 해."
- [안진영, 11-18, [#359](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/359)] (P15-53: the 새내기 튜토리얼 rebuilt from the boards on the team canvas; lightly edited) "텍스트 줄이기부터 하자. 우선 새내기 튜토리얼의 텍스트를 줄이는 거야. 와이어프레임에 새로운 새내기 튜토리얼을 모두 반영해 뒀으니 그대로 구현해 줘. 텍스트가 너무 많아서, 직관적인 디자인과 지도에 띄워 보여 주는 방식 위주로 다시 구성한 거야. 티켓을 하나 만들고 시작하자."
- [안진영, 11-18, [#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358)] (P15-54: the 행사 tab drawn as its board; lightly edited) "티켓을 하나 더 만들어서 행사 탭의 가독성도 높이자. 지금 와이어프레임의 형태에 맞추면 돼. 이것도 티켓을 만든 뒤 구현하자."
- [안진영, 11-18, [#360](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/360)] (P15-57: the 관정 booking; lightly edited) "관정 예약은 다음과 같이 수정하자. 1. 지금은 로그인이 필요한 상황에서 로그인을 마쳐도 여전히 빨간 문구로 로그인이 필요하다고 나오고, 로그인 버튼을 한 번 더 눌러야 로그인 정보가 반영돼. 웹뷰에서 로그인하는 즉시 반영되도록 바꾸자. 2. 와이어프레임에 들어 있는 관정 예약 화면처럼 시간을 막대 형태로 조절할 수 있게 하자. 자리 선택하기 버튼을 누르면 좌석 화면이 뜨고, 이 화면은 확대할 수 있고, 모든 자리에 좌석번호가 표시되고, 자리를 누르면 그 자리만 색이 바뀌며, 그때 선택 버튼이 나타나서 어떤 자리를 눌렀는지 정확히 알 수 있게 하자."
- [안진영, 11-18, [#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358)] (P15-54: one mark for a Favorite Event on every screen; lightly edited) "행사를 저장하는 표시가 화면에 따라 북마크인 곳과 별인 곳이 있는데, 별로 통일하자."

## Evaluation, cost and checking the work

- [안진영, 11-15, [#300](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/300)] (A02-05: the budget for the baseline runs on both providers; lightly edited) "한도는 10달러로 하자. 넘을 가능성이 없다고 판단되면 따로 묻지 말고 진행해."
- [안진영, 11-17, A2] (what a chat turn costs: the size of the system prompt; lightly edited) "AI 비서의 시스템 프롬프트는 요청마다 몇 토큰 정도 들어가?"
- [안진영, 11-17, A2] (what the eval's turns would cost in real use; lightly edited) "우리 metric을 한 번 돌리면 모두 몇 turn이 실행돼? Anthropic에서 1~2달러 정도 든 것 같은데, 이를 실사용량으로 환산하면 어느 정도인지 알고 싶어."
- [안진영, 11-17, P15-51] (the question that found the cache was not shared across Users; lightly edited) "서로 다른 사용자의 요청이라도 5분 이내에 들어오면 캐시가 공유돼?"
- [안진영, 11-18, P02] (comparing the built AI screen with the wireframes; lightly edited) "AI 기능의 UI가 와이어프레임에 준비해 둔 것과 많이 다르게 구현됐는데, PR에서 이 차이를 언급한 부분이 있었는지 확인해 줘."
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: before merging without a phone check; lightly edited) "시간표 읽기는 먼저 merge하고, 폰에서는 나중에 확인해서 문제가 있으면 고치는 편이 나을 것 같아. 우선 내가 준 스크린샷 5장은 모두 정확하게 읽어?"
