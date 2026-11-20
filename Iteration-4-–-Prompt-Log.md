# SNU Now: Iteration 4 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 4](AI-Collaboration-Report-–-Iteration-4).

Prompts sent to Claude Code during Iteration 4 (2026-11-07 ~ 2026-11-20), quoted verbatim or lightly edited, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

> **TODO (윤유상, 김태현):** this page holds 안진영's and 함재현's entries so far. Add your own under the same headings, in the same form: `- [name, MM-DD, task or PR] (what the prompt was for) "prompt"`.

## Spec, scoping and working rules

- [함재현, 11-12, P06] (the HE findings sorted into UI, server and AI fixes, with 함재현's own additions)
  "(Google Sheets link) 이 시트에 있는 우리 앱의 수정 사항을 정리해. - 미감, 사용감 등 interface 및 ui에 관한 것 - 서버, 데이터 처리나 사용 로직과 관련된 것 - ai feature 개선 사항에 관한 것 이 카테고리로 정리하고 어떻게 수정하면 좋을지까지 네가 제안해봐. 저기 제안 방향이 적혀있다면 그것도 포함하고. ~/desktop/SNU NOW 폴더 안에 'he 개선사항 정리.md'로 정리해서 적어봐."
  "내가 찾은 수정사항도 추가해줘. 우리 앱에 '알림' 창이 있지? 푸쉬나 핸드폰 알림 말고 인 앱에 있는 알림 탭. 거기서 '@@ 파티에서 추방된 경우'나 '@@ 파티가 활성화/비활성화 됨', '파티가 없어짐' 등 알림 얻을 수 있도록. 그거 외에도 토스트로 살짝 떴다가 사라지는 알림 있는지 코드 찾아서 찾아보고 그거 다 알림 탭에 넣으면 좋겠다 싶으면 그것도 다 넣는 쪽으로 수정 방향 추가해줘"
- [함재현, 11-13, P06] (events on the map: only new ones marked, the rest kept as favorites)
  "또 수정사항 있음. 지금은 모든 행사가 map 위에 띄워져 있는 거 같은데, 맞지? 코드로 확인해봐. 이걸 새로 fetching해온 (크롤링) 행사에 대해서만 게임에서 새 퀘스트 뜬 것마냥 느낌표로 표시해주고, 확인하면 없어지는 걸로. 대신 '즐겨찾기 느낌으로 관심 행사'를 행사 카드 또는 맵에 뜬 행사 카드에서 누를 수 있게 해서 그거는 그대로 남겨놓는 방식으로 바꾸고 싶음. …"
  "음 그러면 일단 이번 iter에서는 필터를 달진 못할 것 같네. 새로 크롤링된 건 일단 1일동안 띄우는 걸로 해야할 듯. 근데 지금 map에서 그 장소에서 행사 카드를 띄워주는데, 느낌표를 5개로 띄우면.... 그 장소에 못 띄우는 거 아님?"
  "ㄴㄴ 핀까지 사라지는 걸 의도하긴 함. 물론 그 장소에 다른 확인하지 않은 행사가 있다면 리스트에서 내가 확인한 것만 빠지고 핀은 여전히 있긴 해야겠지."
- [안진영, 11-14, A2] (before planning A2: what Iteration 3's move to the Claude Console had shown; lightly edited) "지난 Iteration 3에서 OpenRouter를 Claude Console로 바꿨을 때, 동작에 차이가 없다는 것을 확인했었나? 그때 실험 결과가 어떻게 나왔는지 정리해 줘."
- [안진영, 11-14, A2] (closing the Iteration 3 pull requests and starting again from a teammate's plan; the pasted plan is cut here; lightly edited) "그 작업은 close하고, 조금 더 다듬은 계획으로 Iteration 4에서 새로 구현해야 할 것 같아. 스케줄표에는 없지만 대략적인 계획은 다음과 같아. … 브랜치는 어떻게 관리하면 좋을까?"
- [함재현, 11-14, P06] (what to fix and what to hold; AI items held until the new answer design)
  "ai-assistant 관련된 것들은 다 보류. 왜냐면 다른 task에서 답변 양상을 아예 바꾸는 일을 하고 있어서 그 뒤에 판단해봐야 할 듯?"
  "1, 모든 태스크가 p06으로 he 정리는 거기로 다 몰려있음. 그거로 하면 됨. 그리고 5절은 내가 보류할 거 알려줄게. 5-2-1, 5-2-3, 5-2-5, 5-2-6, 5-2-7, 5-2-8. 보류 5-3-1에서는 '오늘의 발자국'은 없애기. 친구 패널의 상태는 실제 상태 반영되게 하고, 도보 4분은 워킹 테이블로 값 계산하는 걸로. 나머지는 냅둬. 5-3-3, 5-4전체 보류 …"
- [함재현, 11-14, [#232](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/232)] (the `/grill-with-docs` on the HE revision, written by `/ask-matt`, then answers to its rounds; cut here)
  "/grill-with-docs .scratch/iteration-4/P06-he-revision/references/he-improvements.md 를 읽어. "결정 기록", "확인된 사실", [결정] 표시는 다시 묻지 마. 보류와 D 패키지로 넘긴 항목은 범위 밖이야. 열린 결정만 그릴링하되 순서는 5-3-2 → UAT 전 나머지(5-1 감시 토스트, 2-1+2-2, 5-3-1+5-2-4) → UAT 뒤(2-3, 2-4, 1-1, 1-3, 1-4, 5-2-2). UAT 전 항목은 짧게 확인만. 끝나면 /to-spec, /to-tickets로 P06 폴더에 spec.md와 issues/를 만들 거야."
  "… 2. 지도에서 카드 확인 + 어디서든 별 누르면 확인. 행사탭이나 채팅의 이벤트 아이템으로 확인해도 안 내려가는 걸로 … 8. (a)를 염두에 두되, 그냥 마무리해서 pr을 일단 올리고 팀 내부에서 머지는 협의해서 결정할 수 있는 상태정도를 목표로. 9. 다 해야지"
  "… 그냥 내가 하고자 하는 건 원래 지금 코드 상으로도 행사가 지도에 뜨잖아 둥그란 남색 마크로. 근데 그 중에서 새로 나온 24시간 안 지난 행사랑, 즐겨찾기 한 행사, 오늘 하는 행사 이렇게만 남기고 지우고 싶다는 거라니까? 그 중에 새로 나온 것만 마크에 느낌표 달아주고"
  "… 2. ㅇㅇ 좋은데, 보낸 신청 목록에서 각 행은 파티 모집글의 제목이 뜨게 해주고, 그리고 그 행 누르면 파티 모집글로 바로 이어지도록 만들어. … 4. ㅇㅇ C가 친구 상태 그거 고치고 있으면 a로 하고 왜 그렇게 했는지 팀원이 리뷰할 때 볼 수 있도록 적어주길 바람. …"
  "… 6. ㅇㅇ 리더는 전에 내보낸 멤버 표시를 붙이고, 내 입장에서도 '아니 이거 승인제 아니고 바로 참여 파티인데 왜 승인을 받아야 하지' 헷갈리지 않도록 내보내진 파티라 승인을 받아야 한다는 걸 인식할 수 있도록 최대한 간단하게 해줘. 7. 8개 그대로 하자 그래"
- [함재현, 11-14, [#232](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/232)] (a revision log of which HE finding got which fix, then the spec, the tickets and the PR)
  "ㄴㄴ 내가 쓸 수도 있을 듯한데... 한 파일에 어떤 h에 대해 어떤 조치를 취했는지 볼 수 있게 적어놓을 순 없나"
  "/to-spec"
  "/to-tickets"
  "굿 이제 pr 올리자 p06에 대한 스펙 및 티켓이라고. .github의 템플릿 확인하고 4.0/Main 타겟으로 해서 영어로 pr 올려. assignee는 나로 지정."
  "… 2. 일단 구현 자체를 준비만 해놓고, 그걸 머지하고 배포할지 말지는 우리가 나중에 결정할거라 그냥 구현만 하면 될 듯? 3. a로 ㄱㄱ"
- [안진영, 11-15, A2] (how the session divides the work between models; lightly edited) "Fable 5.2가 전체 오케스트레이션을 맡고, 서브에이전트는 Opus 5.5 medium을 사용해서 토큰을 적절히 아끼면서 개발해 보자."
- [안진영, 11-15, [#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)] (during the A2 grilling: cutting the statistics out of the scope; lightly edited) "통계는 구현하지 말고, 키 전환 위주로만 구현하자."
- [안진영, 11-15, [#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)] (during the A2 grilling: no new AWS permission for the running server; lightly edited) "Terraform 코드는 건드리지 말고, 우리가 키 목록을 넘겨주는 쪽이 나을 것 같아. 키를 추가할 때만 신경 쓰면 되니까. 특정 기능이 생길 때마다 권한 설정을 바꾸면 나중에 유지보수하기 어려워질 것 같아서."
- [안진영, 11-15, A2] (after the spec merged: several keys of one provider, chosen from a list; lightly edited) "같은 provider 안에서도 키를 여러 개 등록해 두고 드롭다운으로 바꿀 수 있게 하는 것을 기대했어. 그러면 전환이 1분 안에 바로 반영되고."
- [함재현, 11-17] (rules for reviewing teammates' PRs: Fix before merge only, approve when clear, never merge; on 11-18 widened to every member)
  "루프 걸자. 김태현이 올리는 pr에 대해 영어로 코멘트 달고, 다시 새 커밋 올라오면 코멘트 달고, 수정됐는지 확인해보고. 백그라운드로 ㄱㄱ. fix before merge랑 suggestion을 따로 둬. suggestion의 경우에 저기서 어떻게 하겠다 또는 수정을 해서 온 경우 네가 판단해보고 이제 고칠 게 없다 판단되면 approve해. merge는 절대 금지."
  "아 수정할게, suggestion 말고 '꼭 고쳐야 하는 것' 즉 fix before merge만 코멘트로 달아놓도록 해줘"
  "모든 멤버에 대해 코멘트 루프 ㄱㄱ 태현 말고도 유상과 진영도 포함. 조건은 같음"
- [안진영, 11-18, P15] (the four bugs a tester reported, before any fix; lightly edited) "보고된 문제를 하나씩 원인부터 파악한 다음, 어떻게 고칠지 한 줄씩 간결하게 보고해 줘. 괜찮으면 수정마다 티켓을 만들어서 고치고 PR을 올리면 될 것 같아."
- [안진영, 11-18, P15] (the development machine stopped under the test runs; lightly edited) "작업 도중에 WSL이 종료됐어. 부하가 너무 크게 걸린 것 같은데, 원인을 조사하고 다시 발생하지 않도록 조치한 뒤에 재개해 줘."

## Implementation and design

- [함재현, 11-15, [#261](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/261), [#260](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/260), [#264](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/264)] (P06-01, 03 and 04 in three sessions at once; each `/implement` prompt was written by `/ask-matt` from the first message; cut here)
  "/ask-matt 병렬로 구현 가능한 3개의 티켓을 각 세션에서 따로따로 implement하고자 함. 3개 티켓 고르고 각각 프롬프트 짜줘. '각 티켓에 해당하는 브랜치 새로 따기 - 각 티켓 별 유의사항 (이 대화 세션 참고해서) - pr 올리기 (4.0/Main 타겟, pr 템플릿 맞춰서 영어로.) - 리뷰 대기 (코멘트 올라오는 걸 백그라운드로 대기했다가 올라오면 읽고 수정 반영. 어프루브 나올 때까지 루프로 백그라운드)' 형식으로 진행할 거야. 그리고 테스트나 빌드를 포함해서 노트북 자원을 많이 쓰는 백그라운드 작업은 각 세션 당 3개 이하로. 각 세션 당 서브에이전트도 3개 이하로."
  "아니다 무거운 작업은 한 번에 하나 << 이렇게 바꿔줘 셋 다."
  "/implement .scratch/iteration-4/P06-he-revision/issues/01-favorite-events.md 구현을 시작하기 전에 아래 1번(브랜치)부터 해. 티켓, `spec.md`, `he-revision-log.md`, CLAUDE.md, ADR 0007을 먼저 읽어. 테스트 seam은 spec의 Testing Decisions에 합의된 것을 써. … - 범위: 티켓의 완료 조건만. `publishedAt`은 응답에 null로만 싣고 기록하지 않아(티켓 02의 일). …"
  "테스트 그냥 바뀐 것만 돌려 전체 돌리지 말고"
- [함재현, 11-15, [#279](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/279), [#280](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/280), [#285](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/285)] (P06-02, 05 and 06, stacked on approved tickets that had not merged)
  "/ask-matt 이전 프롬프트 형식 따서 3개 프롬프트 전문 따봐. 추가된 지시사항은 '테스트는 바뀐 부분만 돌리기'. 절대 전체 테스트를 다 돌리지 말도록. 어차피 ci 돌잖아? 바뀐 부분만 돌려줘."
- [함재현, 11-16, [#348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348), [#326](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/326)] (P06-07 and 08, with the overlapping migrations raised on the PRs)
  "마이그레이션 겹치는 거에 대한 문제와 토의 방향성을 08pr에 적도록 해놨나? 안 해놨으면 수정해서 프롬프트 전문 줘"
  "261에 코멘트로 남겨봐"
- [함재현, 11-16, [#279](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/279)] (keeping "new" as the last 24 hours for now, and where the switch issue belongs)
  "ㅇㅇ 1번은 나도 원래 관심사 매칭 여부 결정하는 모듈 만들고 하고 싶었는데 일단 시간 상 올리온 지 24시간 안 된 행사로 일단 넣자고 한 거라 1번은 지울 필요 없을 듯. 3번 지우는 건 확인."
  "아 26은 지워도 됨. 15도 고쳐도 되고. 근데 스위치 키면 별표시 행사까지 없어지는 거는 내 쪽 문제가 아니고 거기가 문제 아님? 우리가 할 수 있는 게 있나?"
  "ㅇㅇ 1번에 2-b 하되, 1번의 구현 내용 및 방향도 그쪽 코멘트에 같이 달아줘"
- [안진영, 11-18, [#354](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/354)] (P15-51: one ticket for the campus short names and the cached system prompt; the list of names is cut here; lightly edited) "시스템 프롬프트는 용어집 추가와, 캐싱이 효율적으로 되도록 하는 포매팅(내용 변경은 최소화)을 한 티켓으로 묶으면 돼. 그 뒤에 metric 점수가 비슷하게 유지되는지, 실제 API 비용을 보고 캐싱이 이전보다 잘 되는지도 PR에 보고해 줘. 실험은 OpenRouter가 아니라 Anthropic(Claude Console)으로 진행해. 용어집은 앞으로 계속 늘어날 수 있으니 고치기 쉬운 형태로 만들어 줘. 정보는 내가 구어체로 줄 테니, AI agent가 이해하고 활용하기 좋은 형태로 정리해 줘. 정보: 학내 구성원들이 자주 쓰는 줄임말과 은어는 다음과 같다. 학관 → 학생회관, 윗공대 → 300~303동과 그 주변 건물들이 모여 있는, 서울대에서 고도가 가장 높고 정문에서 가장 먼 공대 건물들. …"
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: what reading a timetable image must do, with five screenshots attached; lightly edited) "어떤 형태의 시간표든 왼쪽 축에 적힌 시간을 따라 읽고, 이름이 정확히 같은 과목들을 한 과목으로 묶고, 모든 텍스트를 오류 없이 읽어낼 수 있도록 개선해야 해. 신뢰도 기반 점수는 없애는 쪽을 검토해 줘. 실사용 성능이 기대에 미치지 못했어. 실험을 해 보고 개선이 어렵다면 Haiku 기반으로 전환해. 그 경우 정확한 형식으로 결과가 나오도록 사전지식이나 도구를 조금 만들어서, 아주 단순한 모듈로도 잘 동작하게 해 줘."
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: going to the model-based reader, with a budget and the failures reported most; lightly edited) "그러면 VLM 기반으로 가는 게 맞겠어. 이 작업에서 10달러를 넘지 않는 선에서 다양하게 실험하면서 성공률 100%를 목표로 해 보자. 특히 많이 보고된 실패 사례는, 화·목에 같은 이름으로 열리는 강의를 서로 다른 강의로 잡는 경우와 몇 글자를 잘못 인식하는 경우였어. 시간표 앱마다 형식이 다양하니, 특정 형식에 의존하지 않도록 범용적으로 설계해야 해."
- [안진영, 11-18, [#359](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/359)] (P15-53: the 새내기 튜토리얼 rebuilt from the boards on the team canvas; lightly edited) "텍스트 줄이기부터 하자. 우선 새내기 튜토리얼의 텍스트를 줄이는 거야. 와이어프레임에 새로운 새내기 튜토리얼을 모두 반영해 뒀으니 그대로 구현해 줘. 텍스트가 너무 많아서, 직관적인 디자인과 지도에 띄워 보여 주는 방식 위주로 다시 구성한 거야. 티켓을 하나 만들고 시작하자."
- [안진영, 11-18, [#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358)] (P15-54: the 행사 tab drawn as its board; lightly edited) "티켓을 하나 더 만들어서 행사 탭의 가독성도 높이자. 지금 와이어프레임의 형태에 맞추면 돼. 이것도 티켓을 만든 뒤 구현하자."
- [안진영, 11-18, [#360](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/360)] (P15-57: the 관정 booking; lightly edited) "관정 예약은 다음과 같이 수정하자. 1. 지금은 로그인이 필요한 상황에서 로그인을 마쳐도 여전히 빨간 문구로 로그인이 필요하다고 나오고, 로그인 버튼을 한 번 더 눌러야 로그인 정보가 반영돼. 웹뷰에서 로그인하는 즉시 반영되도록 바꾸자. 2. 와이어프레임에 들어 있는 관정 예약 화면처럼 시간을 막대 형태로 조절할 수 있게 하자. 자리 선택하기 버튼을 누르면 좌석 화면이 뜨고, 이 화면은 확대할 수 있고, 모든 자리에 좌석번호가 표시되고, 자리를 누르면 그 자리만 색이 바뀌며, 그때 선택 버튼이 나타나서 어떤 자리를 눌렀는지 정확히 알 수 있게 하자."
- [안진영, 11-18, [#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358)] (P15-54: one mark for a Favorite Event on every screen; lightly edited) "행사를 저장하는 표시가 화면에 따라 북마크인 곳과 별인 곳이 있는데, 별로 통일하자."

## Testing and verification

- [함재현, 11-12, P07] (the UAT plan from the lecture, the wiki's main user stories and the example sheets; the sheet link is hidden)
  "첨부된 Week 11-1 파일을 열고, slide 40-43의 exercise 슬라이드를 포함한 전후 슬라이드들을 참고해서 해야 하는 일을 파악해. 그 후 우리 프로젝트 원격 깃허브 저장소 wiki의 Req & spec, design documentation, testing documentation 등의 파일들을 뒤져서 우리 조가 지정한 5개의 main user story를 파악해. … 그 후 ~/Downloads/UAT sheet example 들을 열어서 문서 작업에 대한 예시를 참고하고, (Google Sheets link) 여기 양식 폼에 맞춰서 초안을 써봐. 구글 시트에 직접 수정해. * 절대 위키의 문서 내용을 변경시키지 말 것. …"
  "그 방향으로 시트를 고쳐. 그리고, test scenario를 네가 초안으로 낼 거 아냐, 초안으로 낼 때 우리 req&spec, design doc과 코드를 충분히 파악한 후에 어떤 동작이 이루어져야 하는지 그 의도와 명세를 잘 캐치해서 적어봐."
- [함재현, 11-13, P07] (more UAT flows from what the wiki specifies, not from what the code happens to do; added and changed rows marked)
  "… 3. 메인 질문인데, 5개의 user story에 대해서 지금 10~25개 가량의 테스트 플로우를 넣었잖아, 저거 외에도 user story에 대해 체크해봐야 할 테스트 플로우 추가로 있는지 한 번 더 검토해보셈. 위키에서 우리 앱의 의도 및 스펙 명세를 참고해서. 코드 보고 뭐가 가능한지 보고 찾지 말고. 개발자인 우리들이 위키에서 명세를 적어놓은 걸 바탕으로 ㄱㄱ."
  "ㅇㅇ 15분은 갖다버리셈. a의 7개 경우만 추가하고 추가된 행은 싹다 노란칠 해서 뭐가 추가된 건지 내가 볼 수 있게 표시해봐"
  "그럼 수정된 것도 노란칠을 해야할거아니야 기존 바뀐 행들"
- [함재현, 11-13, P07] (the UAT sheet in English, copied into the team sheet and then checked without edits)
  "(Google Sheets link) 이거 사본 링크인데 한글인 부분 다 영어로 자연스럽게 바꿔줘. 다만 뭐 '민턴 모임' 등 인 앱에서 만들어야 하는 파티나 행사는 한글 그대로 써도 됨."
  "(Google Sheets link) 이 사본 내용을 (Google Sheets link) 여기 시트에 그대로 옮겨줘. 옵션 선택박스나 pos/neg 등의 초이스를 포함해 양식을 깨지 않도록 주의해."
  "(Google Sheets link) (Google Sheets link) 두 시트에 내용 차이 있는지 면밀히 검토하고 확인해봐. 절대 수정하거나 새로 쓰는 행위는 금지."
- [안진영, 11-15, [#300](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/300)] (A02-05: the budget for the baseline runs on both providers; lightly edited) "한도는 10달러로 하자. 넘을 가능성이 없다고 판단되면 따로 묻지 말고 진행해."
- [안진영, 11-17, A2] (what a chat turn costs: the size of the system prompt; lightly edited) "AI 비서의 시스템 프롬프트는 요청마다 몇 토큰 정도 들어가?"
- [안진영, 11-17, A2] (what the eval's turns would cost in real use; lightly edited) "우리 metric을 한 번 돌리면 모두 몇 turn이 실행돼? Anthropic에서 1~2달러 정도 든 것 같은데, 이를 실사용량으로 환산하면 어느 정도인지 알고 싶어."
- [안진영, 11-17, P15-51] (the question that found the cache was not shared across Users; lightly edited) "서로 다른 사용자의 요청이라도 5분 이내에 들어오면 캐시가 공유돼?"
- [안진영, 11-18, P02] (comparing the built AI screen with the wireframes; lightly edited) "AI 기능의 UI가 와이어프레임에 준비해 둔 것과 많이 다르게 구현됐는데, PR에서 이 차이를 언급한 부분이 있었는지 확인해 줘."
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: before merging without a phone check; lightly edited) "시간표 읽기는 먼저 merge하고, 폰에서는 나중에 확인해서 문제가 있으면 고치는 편이 나을 것 같아. 우선 내가 준 스크린샷 5장은 모두 정확하게 읽어?"
- [함재현, 11-18, P07] (UAT cycle 1: the two testers' comments into a list of fixes) "(Google Sheets link) 우리 프로젝트 앱의 uat cycle 1을 진행한 결과로 tester 2명이 코멘트를 남겼음. tester1, 2 탭을 확인하고 수정해야 하는 부분이나 참고해야 할 코멘트 있으면 정리해봐. ~/desktop/SNU NOW 폴더 안에 uat cycle 1 feedback.md로 정리해서 파일 넣어놔"
- [함재현, 11-18, P13] (what the map-integrated Assistant changes for Iteration 3's AI chat metric, written up as a note)
  "… 그리고 별개로 방금 ai chat metric 관련해서 네가 알려준 '변경된 동작 방식'이랑 이게 평가에 어떤 의미를 주는지 이 내용 ~/Desktop/SNU NOW 폴더에 iter4 metric 관련.md로 정리해서 생성해줘"

## Build, deployment and infrastructure


## Documentation and communication

- [함재현, 11-18, Docs] (the HE revision log in one file, then the usability part of the Testing Documentation in Google Docs, wiki untouched)
  "… 근데 he revision log 각 티켓에서 적힌 거 모아가지고 ~/desktop/SNU NOW 폴더에 he revision log.md로 넣어줘. he에서 나온 어떤 문제점 - 이렇게 고침 형식으로 되어있으면 좋을 듯? 영어로 작성하고, …"
  "아래는 이번 iter4에서 testing documentation에 들어가야 하는 내용을 조교가 공지한 내용이야. 이거랑, 내가 첨부한 testing doc 가이드라인을 참고해서 usability에 대한 개선 사항 (he에서 다루어진)을 (Google Docs link) 이 구글 독스 파일에 반영해. 절대 깃허브 위키는 건들지 마. 추가로 functional and integration testing에 관한 내용이 적혀있나 검토해보고 안 되어있다면 어떤 내용이 적혀야 하는지 알려줘. uat 결과는 나중에 정리하고 수정한 후에 나중에 적을 거야. …"
- [함재현, 11-18, P06] (agent usage for the grilling and the eight tickets) "이 그릴링 세션 + 티켓 8개 해서 agent usage time이랑 token(캐시 읽기 제외) 얼만지 표로 정리좀"
- [함재현, 11-18, Wiki] (the Daily Standup Log, drafted from the sessions, then posted with 함재현's edits on 11-20)
  "내꺼 세션 뒤져가지고 이번 Iteration 4 (11.07 ~ 오늘까지) 어떤 일 했는지 양식 맞춰서 데일리 로그 작성한 후 이 대화 세션에 보여줘. 깃허브 위키 수정은 아직 금지."
  "11-18 수정안까지 포함해서 위키에 올려줘. 그리고 11-19, 11-20에 iphone으로 앱 써보면서 앱 고쳐야 할 것들 체크해봤다는 한 줄 넣어줘. … tomorrow는 iter5 준비하고 ai-map integrated feature qa 및 구현 이걸로 적어줘. 깃허브에 바로 반영시켜봐."

## Planning, meetings and presentations

- [함재현, 11-08, Ideation] (AI–map integration ideas from services already out there and from the app's own data; no code, no pushes) "우리 앱 프로젝트에 새로운 아이디어가 필요함. 아이디어의 개요는 'ai agent와 map의 integration'이야. … - 웹 서칭 에이전트를 두어 현재 시중에 나와있는 서비스 중에서 ai agent가 지도 차원에서 기능하는 것들을 탐색해. 단순히 '지도의 맛집을 ai가 찾아 추천해준다' 이런 단순한 것 말고, 조금 더 graphic 적으로 지도에 보여줄 수 있는 기능들이 있나 찾아봐. … - 다른 에이전트를 두어 현재 우리 앱에서 구현되어 있는 기능들, 특히 ai assistant가 할 수 있는 툴들을 파악해. … - 에이전트들이 탐색한 결과들, 그리고 종합된 아이디어들을 ~/Desktop/SNU NOW 폴더 아래에 'ai 지도 인티그레이션.md'로 정리해. - 코드 수정이나 깃허브에 올리는 등의 행위는 …"
- [함재현, 11-09, Ideation] (asking from the map: a long press, two points or an area, and question chips shown on the map)
  "나는 '오늘 남은 퀘스트' 요약해줘서 지도에 띄워주면 어떨까 싶음. … 어때보임? ai assistant가 없어도 가능한 일이려나? 만약 저기서 한 스텝 더 나간다면 어떤 아이디어를 생각해볼 수 있을지 제시해봐"
  "md 파일의 24번. 여기 뭐야? 이거 좀 더 아이디에이션해서 몇 단계 더 나아가보자. - 우선 다른 조원들이 'ai 질의 결과를 지도에 띄워주기'로 접근한 거와 반대로 '지도에서부터 ai 질의를 이끌어낸다'는 점이 독특함 …"
  "일단 '무엇으로 가리키나'에서 place하나 꾹 누르기 / 두 점 (출발과 도착) / 영역 (동그라미) 정도 지원하고, 그렇게 사용자가 동작하고 나면 예시 질문 몇 가지 칩이나 카드로 띄워주는 느낌으로 가면 좋겠다. 누르면 대화창이 나오는 게 아니라 그냥 지도위에서 바로 띄워주는 그런 느낌으로? 물을 수 있는 거는 파티/행사/주변식당/주변공부공간/주변셔틀 및 다음 셔틀 언제 오는지 정도? …"
- [함재현, 11-09, Schedule] (the Iteration 4 tasks in the schedule sheet, drafted in the session before any edit)
  "- Update requirements and specifications (v4.0) - Update design documentation (v4.0) 이거 두 개 하나로 합쳐서 (iter3처럼) 행 추가해주고 - Review UAT feedback - Prepare UAT 추가하고 write uat plan 이건 필요한가? … 다 P로 추가하고, 행 사이 어디에 넣으면 좋을지 판단해서 번호 잘 정렬되게 정리해. … iter3 제외 다른 곳은 절대 건들지 마. metric이나 시간 계산하는 셀도 함수 깨지지 않게 주의해."
  "스케줄표 수정하고자 함. - 새로 추가, a가 아닌 p 작업으로. Uat prepare 문서 - 함재현 (2시간, documentation) (11/12까지) p6을 아래 2개 태스크로 쪼갤 거야. … 바로 구글시트에 수정하지 말고, 내게 초안을 이 대화 세션에서 보여줘봐"
  "아 추가. 11/10자로 ai map integration에 대한 아이디에이션으로 team meeting 한 거 pm으로, additional task로 넣어줘."
- [함재현, 11-12, Wiki] (the Team Meeting Log: the 11-09 kickoff and the 11-10 ideation meeting, written in the earlier logs' scale and tone)
  "iteration 4 킥오프 미팅 (2026-11-09 실행) 요약해줄게. 이거 깃허브 위키에 적어줘. 내가 적어준 걸 단순히 영어로 옮겨서 적지 말고, iter2, iter3 때 미팅 로그 어떻게 남겨졌나, 어떤 어투로 남겨졌나, 어느 정도 스케일에서 요약이 되었나 (내용의 단위 규모 측면에서) 파악한 후에 내가 밑에 남긴 미팅 요약을 영어로 작성해. 1. 결정 사항 - 이번 이터레이션에서 할 일 : ai-map integrated feature 개발하기, he 결과로 나온 수정 사항들 fix하기, uat 준비/실행/리뷰하기. …"
  "그리고 11-10에 ideation 관련한 팀미팅이 있었음. 의제는 11-09 미팅에서 나온 ai-map integrated feature 방향성을 구체화하는 것. 1. 논의된 것 및 결정사항 - 함재현이 제시한 '똑독한 길찾기'는 시간, 노력의 집중이 다른 곳에 집중되었으면 해서 안 하기로 함. - 김태현, 안진영, 함재현이 제시한 와이어프레임의 Ui 방향성은 좋지만, 서로 겹치는 부분이 많고 구현을 먼저 하게 되면 충돌하는 지점이 클 것 같아 '아티팩트 및 시스템 디자인'을 우선 확정한 다음 구현으로 들어가는 2 step으로 진행하고자 함. … 이 정도인데, 초안을 이 대화 세션에 적어줘봐. 그리고 추가로 내용 보강하거나 내게 묻고 싶은 거 있으면 되물어."
- [함재현, 11-18, Wiki] (the mid-iteration meeting, from rough notes into the log's form; the notes are cut here) "아래 내용 미드 이터레이션 미팅 내용인데 좀 두서없이 막 적었거든? 위키의 이전 이터레이션 미드 미팅 내용이랑 양식 참고해서 초안 이 대화 세션에 남겨봐. 위키는 아직 업데이트 하지 말고 …" → "Decisions에서 2번째 근데 결국 aws production 서버는 우리가 pr 열어뒀던거 합치고 배포해보기 위해서 쓰기로 했고 안 되는 게 있음에도 (http) 학교 서버에서 진행하기로 결정하긴 했었음" → "위키에 올려봐"
- [함재현, 11-18, Slides] (the TA meeting slides drafted from 4.0/Main and the open PRs; decisions left blank for 함재현)
  "(Google Slides link) 이건 이전 ta meeting 발표 자료고(이전 꺼지만 iter4로 이름만 바꿔놓음) 첨부된 거는 이번 ta meeting 때 발표 자료가 가지고 있어야 할 내용들임. draft를 만들어봐. 네가 고려해야 할 점은 이게 iter 4 meeting이라는 점이야. 깃허브 원격 저장소에 반영된 4.0/Main(이터레이션) 및 현재 열려 있는 pr들을 참고해가지고 iter3 버전과는 어떤 것들이 달라졌는지 직접 확인해보고 작성해야함. … 내가 결정해야 하는 부분은 세션 중에 묻지 말고, 구글 문서 발표 자료 저기에다가 공란으로 비워둔 뒤에 이 세션에 결정해야 할 것으로 남겨줘."
  "… 첨부된 파일은 uat feedback인데, uat slide에서 improve할 것을 한 3개 내외의 카테고리로 적어서 이런 부분들을 고쳐야 한다 적어줘. 적기 전에 github에 pr로 올라왔던 것들 중 11.16~ 날짜(uat) 16일 포함 그 이후 pr 중에서 저런 수정사항을 하고 있는 pr이 있는지 찾아보고 그것도 짧게 정리해서 적어봐. …"
  "alpha prep google survey 완성하는 데 어려운 점 : 1. 사용자마다 시간표, 수업 일정이 달라서 유저 시나리오에 대해 공통된 goal을 구체적으로 적기 어려울 것 같다. … 2. uat때와 비슷한데, 그 사이에 앱 동작이 달라지는 게 괜찮은지 궁금하다. 이거 추가해줘"
  "(Google Docs link) 여기에 각 슬라이드 발표 대본 초안 적어봐. 전체 분량은 5분 내외로? 특히 feature testing 슬라이드랑 req/design 두 슬라이드 기술적인 설명을 어느정도 할 수 있도록 만들어줘"
