# SNU Now: Iteration 4 – Prompt Log

The full prompt log behind the [AI Collaboration Report – Iteration 4](AI-Collaboration-Report-–-Iteration-4).

Prompts sent to Claude Code during Iteration 4 (2026-11-07 ~ 2026-11-20), quoted verbatim or lightly edited, tagged with author and date, and grouped by purpose. Within each group, entries are in date order.

## Spec, scoping and working rules

- [윤유상, 11-10, Ideation] (the iteration's direction after the professor meeting: the map and the Assistant bound together, answering location-based questions)
  "4.0/Main의 현황을 파악해 둬. 이제부터 교수님의 피드백을 바탕으로 지도와 AI assistant의 화학적 결합, 즉 완전한 위치 기반의 쿼리를 지원하는 AI assistant를 집중적으로 개발해 보려고 해. 현재 구현은 맵과 AI assistant 섹션이 따로따로 노는 물리적 결합에 가깝다면, 이를 화학적 결합으로 바꾸기 위한 첫 번째는 현재 기능을 interactive한 상호작용을 지원하도록(ex. 친구를 표시할 때 줌을 하여 반짝이게 보여주기) migration을 하는 것이야. 그리고 두 번째로는 위치 기반의 쿼리를 확실하게 보여줄 수 있는 새로운 코어 피처를 개발해야 할 것 같아. 예를 들어, 위치를 항상 AI assistant의 context로 제공하여, '배고파', '피곤해' 같은 말도 다음 수업의 시간과 위치를 고려하여 그 사이 동선에서 카페를 들르는 동선 및 시간을 계산해 준다든가 하는 기능 정도만 내가 생각해 보았어. 이 아이디어는 깊게 고민하지 않고, 단순히 브레인스토밍한 것이니까 여기에 매몰될 필요는 없어. (…)"
- [윤유상, 11-10, Ideation] (the professor's point that the agent does too little, made a goal for the core feature)
  "A안보다는 B안이 나은 것 같기는 하지만, UI에 대한 선택도 코어 피처와 무엇에 집중할지를 결정하고 나서야 구상을 할 수 있다고 생각해. 그리고 최초 프롬프트에서 내가 빼먹은 말이 있는데, 교수님과의 면담 내용을 보면 교수님께서 에이전트가 하는 일이 너무 없다고 했었고, 나도 이 부분에 대해서 깊이 공감하여 화학적 결합과 더불어 에이전트가 잘할 수 있는 부분에 대해 깊이 고민하고 이를 잘 나타낼 수 있는 코어 피처와 데모를 내세우고 싶어. 이미 현존하는 유저 스토리를 개선하는 것도 좋고, '배고파'와 같은 새로운 유저 스토리를 제시하는 것도 좋아."
- [윤유상, 11-10, Ideation] (user stories decided by what users need, not by what the code has today)
  "푸시 알림은 유저 스토리에 필요하다면 만들 수 있어. 현재 구현 상태를 기반으로 유저 스토리를 정하려는 것이 아니야. 설령 푸시 알림이 있더라도 바로 볼지, 지연 시간에 대한 플래닝 등 유저 스토리의 weak point가 많다고 느껴서 내가 비판한 거야. 뭐 물어보지도 않았는데, 친구가 뜨는 건 그냥 앱의 철학이라고 생각해. 교수님도 결국 브레인스토밍이라고 본인 말을 다 받아들일 필요는 없다고 하셨어. 앱에 들어갔을 때, 내 (위치를 공유할 정도로 가장 친한) 친구들은 뭐를 하고 있나 궁금할 수도 있긴 하잖아. 앱의 기본 가정은 친구를 친한 친구로만 하기 때문에 엄청 많지 않을 거라는 암묵적인 가정이 들어 있기는 해.
  친구에 대한 위치 공유 세팅은 아직 답변하기 어려워. 우리가 아직 위치 공유 모델에 대한 깊은 고민을 안 해 보고 현재는 단순히 정확한 위치 공유로 되어 있기는 하잖아.
  교수님은 우리 앱에 포텐셜이 높다고 하셨어. 왜냐하면 위치 기반의 에이전트 자체가 거의 없다고 하셨던 걸로 기억해. 위치 기반의 정보가 있을 때 에이전트는 무엇을 더 할 수 있게 되는지를 고민해 보면 멋진 유저 스토리가 나올 수 있을 것 같아. 결국 에이전트의 장점과 위치를 중점으로 생각해보자."
- [윤유상, 11-10, Ideation] (whether the map agent helps students who already know the campus, not only freshmen)
  "나도 브레인스토밍 식으로 툭툭 던지고 있으니까 내 모든 말을 다 수용할 필요는 없다고 앞서 이야기한 것 알지? 너 또한 비판적으로 받아들여줘.
  대표 장면은 그 두 개로 하는 것은 좋은 것 같아.
  추가적으로 드는 생각이 지도 에이전트가 이렇게 정해 주었을 때, 학교를 오래 다닌 사람보다 더 잘하는 게 있는지에 관한 부분이야. 코딩도 처음 하는 사람에게 에이전트는 매우 유용했고, 코딩 고인물들한테는 초반에는 매력적으로 느껴지지 않다가 결국에는 압도적인 생산성 및 능력에 코딩 에이전트가 결국에는 이기게 되었잖아. 우리 지도 에이전트는 새내기에게는 매력적일 수는 있어도 학교 고인물들에게도 매력적일까? 이런 측면에서 행사 같이 다 알 수 없는 분야에 대한 스토리가 있어야 하지 않을까 고민 중이야. 꼭 그렇지 않아도 고인물들에게도 매력적이려나? 밥을 추천할 때 시간이 다 돼서 닫으면 편의점을 추천해 주는 등이 유용하려나? 관정 예약이나 그룹스터디룸 대신 예약은 유용할 수 있을 것 같기는 해.
  조금 두서없이 이야기했는데, 브레인스토밍 단계이니 이해해줘."
- [함재현, 11-12, P06] (the HE findings sorted into UI, server and AI fixes, with 함재현's own additions)
  "(Google Sheets link) 이 시트에 있는 우리 앱의 수정 사항을 정리해. - 미감, 사용감 등 interface 및 ui에 관한 것 - 서버, 데이터 처리나 사용 로직과 관련된 것 - ai feature 개선 사항에 관한 것 이 카테고리로 정리하고 어떻게 수정하면 좋을지까지 네가 제안해봐. 저기 제안 방향이 적혀있다면 그것도 포함하고. ~/desktop/SNU NOW 폴더 안에 'he 개선사항 정리.md'로 정리해서 적어봐."
  "내가 찾은 수정사항도 추가해줘. 우리 앱에 '알림' 창이 있지? 푸쉬나 핸드폰 알림 말고 인 앱에 있는 알림 탭. 거기서 '@@ 파티에서 추방된 경우'나 '@@ 파티가 활성화/비활성화 됨', '파티가 없어짐' 등 알림 얻을 수 있도록. 그거 외에도 토스트로 살짝 떴다가 사라지는 알림 있는지 코드 찾아서 찾아보고 그거 다 알림 탭에 넣으면 좋겠다 싶으면 그것도 다 넣는 쪽으로 수정 방향 추가해줘"
- [함재현, 11-13, P06] (events on the map: only new ones marked, the rest kept as favorites)
  "또 수정사항 있음. 지금은 모든 행사가 map 위에 띄워져 있는 거 같은데, 맞지? 코드로 확인해봐. 이걸 새로 fetching해온 (크롤링) 행사에 대해서만 게임에서 새 퀘스트 뜬 것마냥 느낌표로 표시해주고, 확인하면 없어지는 걸로. 대신 '즐겨찾기 느낌으로 관심 행사'를 행사 카드 또는 맵에 뜬 행사 카드에서 누를 수 있게 해서 그거는 그대로 남겨놓는 방식으로 바꾸고 싶음. …"
  "음 그러면 일단 이번 iter에서는 필터를 달진 못할 것 같네. 새로 크롤링된 건 일단 1일동안 띄우는 걸로 해야할 듯. 근데 지금 map에서 그 장소에서 행사 카드를 띄워주는데, 느낌표를 5개로 띄우면.... 그 장소에 못 띄우는 거 아님?"
  "ㄴㄴ 핀까지 사라지는 걸 의도하긴 함. 물론 그 장소에 다른 확인하지 않은 행사가 있다면 리스트에서 내가 확인한 것만 빠지고 핀은 여전히 있긴 해야겠지."
- [윤유상, 11-13, Working rules] (every answer in a TL;DR form)
  "항상 TLDR 형식으로 답변해줘."
- [윤유상, 11-13, Ideation] (the agent asked to test whether a feature is useful before asking how to build it)
  "근데 닿는 범위를 그리는게 유용한지에 대해 생각을 해봐. 계속 너도 내게 질문을 하기 전에 비판적으로 생각을 하라니까?"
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
- [김태현, 11-14, P04 push] (asked for a one-shot prompt to take over the push work from a teammate's PDF) "@"push-next-steps.ko.pdf"
  /ask-matt 이 pdf에 나온대로 작업을 이어 받아서 시작하려고 해, 이전에 해야하는 작업들은 PR로 이미 머지가 되어 있을거고, 그 위에서 작업을 시작하면 될 것 같아, 새 세션에서 pdf를 던져주고 one shot으로 하려고 하거든? 해당 작업을 시작할 수 있는 프롬프트를 작성해줘. 물어볼게 있으면 물어봐."
- [윤유상, 11-14, Location model] (a 30-minute rule the agent had taken from the professor's example removed)
  "30분 규칙은 교수님 말 예시에서 나온거였네... 빼줘."
- [윤유상, 11-14, Agentic map design] (per-kind notification switches dropped to keep the design on the big picture and the killer feature)
  "알림 종류별 끄기는 너무 디테일이고 큰 그림과는 전혀 상관없어서 빼줬으면해. 큰 그림, 킬러 기능에 집중해줘. 과도한 디테일은 엔지니어링 오버헤드일 뿐이야"
- [윤유상, 11-14, P01 (package A start)] (the working rules for package A: a clean start, the pipeline, Opus subagents, and course-based tests)
  "작업 나누기가 완료되면 바로 하나 시작을 해야 할 것 같아. 구현 시작 전에는 관련 있는 것은 미리 커밋을 해서 PR을 만들어두고, 관련 없는 것들은 다 stash해서 깨끗한 상태에서 시작을 하도록 해. 구현은 mattpocock pipeline과 karpathy guideline을 사용할 것이야. 구현은 subagent opus 5.5를 사용하도록 하고, 작업 리뷰 및 PR 올리기는 너가 직접 하면 돼. 추가적인 리뷰는 subagent opus 5.5를 사용하면 돼. 무엇을 바로 시작하면 되는지 알려줬으면 해. 사람이 해야 하는 작업이 있다면 빠르게 알려줘. 작업을 나누면 무엇무엇이 있고, 당장 무엇부터 시작하는게 좋을까? 내 기대는 사실상 코어 로직은 크게 바뀌지 않고 UI가 바뀌는것이라서 작업 시간이 그렇게 길지 않을 것이라고 기대하는 중이야. 테스트를 만들 때는 수업 자료의 테스트 관련 문서들을 참고하여 완성도 높은 테스트를 만들어주었으면 해."
- [윤유상, 11-14, P02–P05 PRs] (merges wait for a teammate's approval, and approved PRs are merged by the orchestrating session)
  "머지는 PR 승인이 필요하니까 완료되었다고 알려주면 내가 팀원에게 리뷰 요청을 보낼게. Approve 된 것은 너가 잘 orchestrate 해서 머지해도돼."
- [안진영, 11-15, A2] (how the session divides the work between models; lightly edited) "Fable 5.2가 전체 오케스트레이션을 맡고, 서브에이전트는 Opus 5.5 medium을 사용해서 토큰을 적절히 아끼면서 개발해 보자."
- [안진영, 11-15, [#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)] (during the A2 grilling: cutting the statistics out of the scope; lightly edited) "통계는 구현하지 말고, 키 전환 위주로만 구현하자."
- [안진영, 11-15, [#248](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248)] (during the A2 grilling: no new AWS permission for the running server; lightly edited) "Terraform 코드는 건드리지 말고, 우리가 키 목록을 넘겨주는 쪽이 나을 것 같아. 키를 추가할 때만 신경 쓰면 되니까. 특정 기능이 생길 때마다 권한 설정을 바꾸면 나중에 유지보수하기 어려워질 것 같아서."
- [안진영, 11-15, A2] (after the spec merged: several keys of one provider, chosen from a list; lightly edited) "같은 provider 안에서도 키를 여러 개 등록해 두고 드롭다운으로 바꿀 수 있게 하는 것을 기대했어. 그러면 전환이 1분 안에 바로 반영되고."
- [윤유상, 11-15, Orchestration] (the model policy: Fable as the control tower, every side session on Opus 5.5)
  "머지는 바로바로 한다고 가정하면 일요일 오전까지 다 마무리 할 수 있지 않을까? 그리고 하위 세션을 열 때는 Opus 5.5 Extra를 사용하도록 policy를 변경할래? 사용량이 많이 들긴 하네. 앞으로는 최종 컨트롤 타워는 페이블인 너가 맡고 나머지는 Opus 5.5에게 맡기자."
- [윤유상, 11-16, Orchestration] (status briefings fixed to three numbers: the merge queue, unmerged PRs, and PRs not yet opened)
  "현황 알려줘. 앞으로 현황은 머지큐 현황, 머지 안된 PR 개수(우리가 작업한 것만), 그리고 올라오지 않은 PR 개수로 브리핑해줘."
- [함재현, 11-17] (rules for reviewing teammates' PRs: Fix before merge only, approve when clear, never merge; on 11-18 widened to every member)
  "루프 걸자. 김태현이 올리는 pr에 대해 영어로 코멘트 달고, 다시 새 커밋 올라오면 코멘트 달고, 수정됐는지 확인해보고. 백그라운드로 ㄱㄱ. fix before merge랑 suggestion을 따로 둬. suggestion의 경우에 저기서 어떻게 하겠다 또는 수정을 해서 온 경우 네가 판단해보고 이제 고칠 게 없다 판단되면 approve해. merge는 절대 금지."
  "아 수정할게, suggestion 말고 '꼭 고쳐야 하는 것' 즉 fix before merge만 코멘트로 달아놓도록 해줘"
  "모든 멤버에 대해 코멘트 루프 ㄱㄱ 태현 말고도 유상과 진영도 포함. 조건은 같음"
- [김태현, 11-17, P15] (a pipeline for many small clean-up items with two workers) "/ask-matt 일단 이런식으로 md에 기록중이잖아? 이런걸 개선하는 작업을 하려고 하거든? 이것만 할거는 아니고 다른 task들도 있고, 다 무게감은 적지만 지금처럼 단순 뭐 삭제, 뭐 옮기고 이거 뿐만 아니라 살짝 데이터베이스를 건드린다거나 하는 작업이 조금 있을 수도 있어. 이런 작업들을 한번에 처리하려면 어떤 파이프라인을 가지는게 좋아? 작업자가 나 말고도 한명 더 있어, 병렬로 처리하려고 해, 생각중인건 일단 청소거리별로 ticket을 하나씩 만들어서 처리하긴 할건데, 이 ticket이 어디에 종속되느냐, 작업자별로 Pnn 이런식으로 .scratch에 두고 그 안에 각자의 티켓을 만드는게 좋을지 이런거야, 스펙이 있어야만 티켓이 있을 수 있는건 아니지 않아?"
- [김태현, 11-17, P15] (the `/to-tickets` for clean-up items 1 to 5) "@"snu-now-app-cleanup.md"
  /to-tickets  .scratch/iteration-4/P15-app-cleanup/spec.md

  P15 spec의 김태현 항목 1–5를 티켓으로 쓴다. 항목마다 after 와이어프레임은 팀 캔버스(spec의 References 링크) 우측 하단의 'P15. 출시 전 앱 청소' 아래쪽에 그려 두었고 승인했다. 각 항목의 상세는 첨부한 md 파일에 있다.

  쪼개기
  - 항목 하나가 티켓 하나다. 번호는 01–05, 파일은 .scratch/iteration-4/P15-app-cleanup/issues/&lt;NN&gt;-&lt;slug&gt;.md.

  형식 (스킬의 기본 템플릿 대신 spec의 "Tickets" 절을 따른다)
  - 머리: Parent: (이 spec + 출처 "found using snunow/all/26.11.17-2 on 2026-11-17, 팀 캔버스의 해당 before/after 보드"), Status: ready-for-agent, Owner: TaeHyun79, Blocked by:.
  - 본문: 지금 화면에 있는 것 / 바뀌는 것 / 그대로 두는 것 / acceptance criteria 체크리스트. 메모의 "지금 · 고칠 것 · 그대로 둘 것"을 빠짐없이 옮긴다. 메모에 없는 결정을 새로 만들지 않고, 빈 곳이 있으면 나에게 묻는다.
  - 언어는 spec과 같은 영어, 화면 문구는 한국어 그대로 따옴표로 인용한다. 용어는 GLOSSARY.md를 따른다. 파일 경로와 코드 조각은 넣지 않는다.

  코드 확인
  - 쓰기 전에 mobile 코드에서 각 항목의 "지금"이 사실인지 확인한다. 메모와 코드가 다르면 티켓에 쓰지 말고 먼저 알려 준다.
  - 항목 5는 메모의 원인이 추정이다. 티켓에는 추정이라고 밝히고, acceptance criteria는 원인이 아니라 화면에 보이는 결과로 쓴다.

  마무리
  - spec의 "The items" 1–5 줄에 각 티켓 링크를 단다.


  이걸 작성한 다음, 1부터 구현을 할거니까 브랜치는 origin/4.0/Main에서 15-1 구현에 대한 이름으로 브랜치를 따고 거기다가 티켓을 써. 그냥 1 구현 브랜치에 이 티켓 다섯개는 다 들어가도록. PR은 아직 올리지마, 1번 구현까지 하고 올릴거야."
- [김태현, 11-17, P15] (the clean-up's rules for agent usage and before/after screenshots in each PR) "/ask-matt ok, 구현은 다른 세션에서 할거야 구현할 수 있는 프롬프트를 줘. 프롬프트에는 이미 들어가는 내용은 중복으로 안들어가도록 해. 그리고 spec에 agent usage 티켓별로 남겨야 되고, 각 ticket은 구현 후 PR을 올릴때 PR 본문의 적당한 위치에 와이어프레임의 before와 after를 스크린샷해서 올려야 한다는 규칙을 추가해줘."
- [안진영, 11-18, P15] (the four bugs a tester reported, before any fix; lightly edited) "보고된 문제를 하나씩 원인부터 파악한 다음, 어떻게 고칠지 한 줄씩 간결하게 보고해 줘. 괜찮으면 수정마다 티켓을 만들어서 고치고 PR을 올리면 될 것 같아."
- [안진영, 11-18, P15] (the development machine stopped under the test runs; lightly edited) "작업 도중에 WSL이 종료됐어. 부하가 너무 크게 걸린 것 같은데, 원인을 조사하고 다시 발생하지 않도록 조치한 뒤에 재개해 줘."
- [김태현, 11-18, P15] (answers that shaped the invite-link cold-start ticket) "콜드 스타트는 예전에 테스팅 한번에 돌릴때 maestro 테스트 하면서 이미 확인한적 있어, 아마 wiki testing doc에서 확인해보면 같은 내용이 있을거야. 재현은 하지마, 그냥 코드에서 꼼꼼하게 검증해서 고치는걸로 가자. 2번도 수학할게, 고쳐
  ok 3번은 그럼 빼자 일단. 11번은 메인서버 release, 그니까 배포까지가 티켓 내용이야? 머지하고 태그 붙여서 배포 자체는 내가 할게. 고치기만 잘 하면 돼.
  티켓 그냥 하나로 하고 싶어,
  너가 이해한 내용 브리핑 해봐. 승인하면 티켓으로 쓰게"
- [김태현, 11-18, P15] (the `/to-tickets` for the sign-in screen with the wordmark) "@"snu-now-app-icon/"
  /to-tickets 여덟번째, 로그인 화면에서 오른쪽의 캐릭터를 지우고 서울대학교 로고를 가운데로 옮긴 다음, 위에 SNU Now 문구도 앱 아이콘에 사용했던 워드마크로 바꾸고, 태그라인 '관악캠퍼스의 지금'은 없앨거야. 이렇게 고치는 티켓8을 작성해줘.
  마찬가지로 origin/4.0/Main에서 08 브랜치 파서 작성하고, PR은 올리지마, 티켓 쓰고 구현까지 하고 올릴거야. 구현은 다른 세션에서 할거니 티켓까지만 써. 추가 의견이 필요하면 나한테 물어봐"

## Implementation and design

- [김태현, 11-09, A1] (wireframes of the user scenarios answered on the map) "ok 지금 이 아티팩트를 기반으로 구현을 했을때, 우리 사용자 시나리오들 있잖아? (공강에 밥, 공강에 파티(행사), 중복이 있는 파티 추천, 아니면 새로 만들기, 관정도서관 예약, 새내기튜토리얼) 이게 어떤식으로 제공이 될지 snu now 와이어프레임 아티팩트에서 실제 wireframe을 너 나름대로 추가해서 볼 수 있게 만들어줘.
  와이어프레임 만들때 snu now 와이어프레임 아티팩트의 기존 페이지들과 디자인 요소가 맞도록 작업해줘. 그리고 저 시나리오 뿐만이 아니더라도 어떤 질문에 대해 에이전트가 지도에 어떤 요소로 답해준다, 이런걸 보여줘도 돼.

  예를 들면 저 시나리오를 이끌어내는 질문들은 오늘 점심에 재현이랑 밥, 오늘 저녁에 테니스 파티 만들어줘, 이런 것들이잖아? 이런거 말고도 '문화관이 어디야?' 라는 질문에 지도에서 포커스가 문화관으로 이동하며 건물 윤곽선을 하이라이팅 하며 카드가 떠서 '길안내', '파티만들기' 같은 기본적인 카드를 보여준다거나, '셔틀버스 어디에 있지?'라는 질문에 또 지도에서 포커스가 옮겨가며 내 위치에서 가장 가까운 버스정류장으로 오는 버스의 위치를 보여주고 뭐 예상도착시간을 보여준다거나, 이런 질문들에 당연히 대답할 수 있어야 해. 이게 우리가 원하는 에이전트의 방향이니까, 저 기능들을 그대로 옮겨놓은게 아니라, 위치기반질의 에이전트 말이야.

  wireframe을 추가할때 이번 작업에 추가된 페이지들만 구분해서 볼 수 있게 맨 아래줄에 한줄이나 두줄정도로 이어주면 좋겠어. 명심해야 할 것은 지금까지 대화로 만들어진 위치 질의 에이전트 뼈대 이 아티팩트의 내용으로 가능한 것들이라는게 드러나야 해, 와이어프레임 작성후 이게 어떻게 해당 위치 질의 에이전트 뼈대 아티팩트의 내용이랑 이어지는지도 알려줘.

  만드는 도중에 애매하거나 내 답변이 필요한 부분은 물어봐.
  (artifact link)"
- [김태현, 11-10, A1] (the map agent seen from the developer's side: how it would be built) "그냥 추가로 뭘 한다고 생각하지 말고 지금 딱 A,B 그 와이어프레임은 어떻게 보면 프론트쪽에서, 유저쪽에서 구체화를 해서 전달을 한거라면, 실제 개발을 하고 이 작동을 신경써야 하는 관리자, 개발자 입장에서 구체화를 해보자. 만든다면 어떤 식으로 가능하고, 어떤 design을 사용해야 하고 그런거 말이야. 조사해봐도 좋아. 너의 의견을 들려줘"
- [김태현, 11-10, A1] (moving the new wireframes into the team canvas, working like the app) "(artifact link) 여기에 있는 와이어프레임의 내용을 전부 저 원본에 옮기고 싶어. 또 옮길때 지금 원본 링크의 와이어프레임들은 서로 상호작용을 하잖아, 이것도 옮기면서 상호작용이 되고, interactive하게 보여주고 싶어, 버튼을 누르면 실제 앱에서 작동되는 것처럼 말이야. 지도 위 단어장도 일단 옮겨야 하고. 이 화면들은 ai assistant에 원래 입력을 준 후 나오는건데 그거까지는 와이어프레임에서 보여주기 어려우니까, 지금 A안 B안 해서 카드식으로 들어갈 수 있는 것처럼 일단 추가해줬으면 좋겠어. 더 나은 방법이 있다면 그렇게 해도 좋아. 일단 기본적인 버튼들과 화면간 상호작용이 되도록 해서 추가해봐. 추가하는 와이어프레임 화면들은 기존것과 구분해서 맨 아래에 추가하던지 맨 오른쪽에 2열로 추가하던지 너가 알아서 해, 지도 위 단어장도 옮겨야돼. 노란 메모장 페이지는 옮기지 않아도 돼"
- [김태현, 11-10, A1] (the 공강에 밥 screen made interactive: restaurant icons, cards and route animation) "자 이제 좀더 interactive하게 바꿔보자, 첫번째 오늘 점심에 재현이랑 밥 부터. 1. 화면에 기본적으로 일단 식당 세 군데가 떠있잖아, 각각을 사용자가 식당 아이콘을 누르면 밑에 뜨는 카드도 그 식당에 맞게 바뀌어야 해. 2. 지도에는 글을 최대한 줄일거야, 식당 아이콘만 남기고, 자하연식당2층 나 5분.재현 5분 이 카드는 세개 다 삭제해줘. 둘다 10분 안 카드도 삭제해줘. 밑에 카드에 뜨게되는 AI의 답변에 포함될 정보는 지도에서 표시하지 않을거야 3. 필요하면 와이어프레임 화면을 여기에 맞게 추가해도 좋아. 그리고 각 식당 아이콘을 눌렀을때 도보경로가 각 사람의 위치에서 해당 장소까지 한 2초에 걸쳐 그려지는 애니메이션도 추가됐으면 좋겠어 가능하면"
- [김태현, 11-10, A1] (answering on the map before the user asks, at a certain zoom) "지금까지 얘기한거 말고, 새로운 아이디어거든? +) 물어보기 전에 지도로 답해주기
  특정 줌 이상에서, 자주하는 질문들은 물어보지 않아도 바로바로 지도상에서 카드로 띄워주기?
  → (정류장 카드-다음 셔틀 예상도착시간, 식당카드-메뉴, 혼잡도, 행사카드-태그 기반 행사/파티 자동 추천) / 이 내용인데, 이걸 한번 너가 wireframe에 반영하면 어떻게 될지 초안을 interactive하게 적용을 해볼래? main지도 화면에서 확대를 하면 자동으로 몇가지 정해놓은 카드가 뜨도록 일단 wireframe에 만들고 싶어, 정말 필요한 최소한의 정보만 담고 싶어. 한번 만들어봐. 새로운 보드가 생긴다면 내가 만든 A, B 행 오른쪽에 두고. 내 아티팩트가 아니라 원본 아티팩트에 작업하는거야"
- [윤유상, 11-10, Wireframes] (class times in examples taken from times that exist at SNU)
  "수업 시간은 서울대학교 시스템에서 존재하는 시간으로 했으면 해."
- [김태현, 11-14, P04 push] (the `/implement` for push tickets 02, 01, 03 and 04) "/implement push-next-steps.ko.pdf 의 3번, 티켓 02·01·03·04를 이 세션에서 PR을 여는 데까지 진행한다. 규칙은 PDF와 그 PDF가 가리키는 spec·티켓을 따른다. 아래는 PDF에 없는 것만 적었고, 이 프롬프트가 PDF와 어긋나면 PDF를 따른다.

  \## 진행
  - 이 세션은 조율만 한다. 티켓마다 서브에이전트 하나씩 둔다.
  - rebase, force push를 하지 않는다. 4.0/Main을 따라가야 하면 merge한다.
  - PR 본문은 영어로 쓴다.
  - 티켓에 없는 결정은 PR 본문의 "Open questions"에 적고, 막히지 않는 부분은 계속한다.

  \## 티켓 01의 확인 (이 노트북)
  - Xcode가 있으니 iOS prebuild 확인은 직접 한다. Xcode 빌드와 서명은 만드는 사람 몫으로 PR에 적는다.
  - 테스트 푸시가 안 오면 receipt의 에러 코드만 PR에 적는다. EAS·Firebase·GCP 설정은 고치지 않는다.
  - 확인이 끝나면 prebuild와 run이 바꾼 것을 되돌린다(예: mobile/package.json의 ios 스크립트).

  \## 하지 않는 것
  PR 머지, draft를 ready로 바꾸기, 릴리스 태그, 4.0/Main에 직접 push.

  \## 끝나면 보고 (한국어, 짧게)
  - PR 4개의 링크와 각 PR의 테스트 결과.
  - PDF 5번 체크리스트 가운데 티켓 항목의 상태.
  - 하지 못한 확인과 그 이유, 내가 직접 해야 할 일."
- [윤유상, 11-14, Location model] (agents debate the location-sharing model among themselves before proposing it)
  "어떻게 하는 것이 최선인지 에이전트 끼리 논의를 해봐. 나는 개인적으로는 에이전트가 남의 언급으로 인해 자동으로 granularity를 조절한다는 아이디어는 잘 모르겠어. 물론, granularity를 나누는 것 자체는 괜찮다고 생각해."
- [윤유상, 11-14, Agentic map wireframes] (the wireframes of every app flow, close to the real design, as the base for implementation)
  "그러면 이제 와이어프레임으로 넘어가도 되나? 와이어프레임에서의 요구 사함은 모든 기능에 대한 앱 플로우 화면 제시야. 디자인은 실제 앱이 차용할 디자인에 매우 가깝게 해야 하고, 이제부터는 디테일적인 부분들을 잘 챙겨줬으면 해. 결국, 구현은 와이어프레임을 기반으로 할 것이기 때문에 와이어프레임을 아주 잘 만드는 것이 중요해. 메이저 스토리라인 뿐만 아니라 모든 기능들에 대해서 어떻게 되어야 하는지, 그 외 지원하지 않는 프롬프트에 대해서는 어떻게 해야 하는지 다 제시가 되어야해. 나의 피드백을 많이 거치긴 해야 할테니 안진영의 아티팩트에서 가장 및에 구분선을 그어주고, 작업을 시작해줘. 내 피드백이 필요할거니까 너무 내부적으로 에이전트끼리 피드백을 하느라 과도한 시간이 소모되지 않도록 해줘."
- [윤유상, 11-14, Work split] (no mock answers: the app must answer with the real engine and actually work)
  "지금은 가짜 답을 쓸 시점이 아니야. 실제 답을 쓰고 실제로 동작하는 앱을 만들어야해. 가짜 응답을 쓰는 것은 이런 측면에서 별 문제가 아닌가?"
- [함재현, 11-15, [#261](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/261), [#260](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/260), [#264](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/264)] (P06-01, 03 and 04 in three sessions at once; each `/implement` prompt was written by `/ask-matt` from the first message; cut here)
  "/ask-matt 병렬로 구현 가능한 3개의 티켓을 각 세션에서 따로따로 implement하고자 함. 3개 티켓 고르고 각각 프롬프트 짜줘. '각 티켓에 해당하는 브랜치 새로 따기 - 각 티켓 별 유의사항 (이 대화 세션 참고해서) - pr 올리기 (4.0/Main 타겟, pr 템플릿 맞춰서 영어로.) - 리뷰 대기 (코멘트 올라오는 걸 백그라운드로 대기했다가 올라오면 읽고 수정 반영. 어프루브 나올 때까지 루프로 백그라운드)' 형식으로 진행할 거야. 그리고 테스트나 빌드를 포함해서 노트북 자원을 많이 쓰는 백그라운드 작업은 각 세션 당 3개 이하로. 각 세션 당 서브에이전트도 3개 이하로."
  "아니다 무거운 작업은 한 번에 하나 << 이렇게 바꿔줘 셋 다."
  "/implement .scratch/iteration-4/P06-he-revision/issues/01-favorite-events.md 구현을 시작하기 전에 아래 1번(브랜치)부터 해. 티켓, `spec.md`, `he-revision-log.md`, CLAUDE.md, ADR 0007을 먼저 읽어. 테스트 seam은 spec의 Testing Decisions에 합의된 것을 써. … - 범위: 티켓의 완료 조건만. `publishedAt`은 응답에 null로만 싣고 기록하지 않아(티켓 02의 일). …"
  "테스트 그냥 바뀐 것만 돌려 전체 돌리지 말고"
- [함재현, 11-15, [#279](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/279), [#280](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/280), [#285](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/285)] (P06-02, 05 and 06, stacked on approved tickets that had not merged)
  "/ask-matt 이전 프롬프트 형식 따서 3개 프롬프트 전문 따봐. 추가된 지시사항은 '테스트는 바뀐 부분만 돌리기'. 절대 전체 테스트를 다 돌리지 말도록. 어차피 ci 돌잖아? 바뀐 부분만 돌려줘."
- [윤유상, 11-15, A02 (#248)] (the admin-site switch between OpenRouter and the Claude API, with two caching options weighed)
  "https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/248
  PR 248은 내가 별도로 병렬로 요청한 사항이야. 아마 우리가 작업 진행중인 것에는 영향이 없을거야.
  어드민에서 글로벌 밸류를 관리하고 싶어. 어드민에서 스위치를 두어서 open router를 쓸지 아니면 claude api를 쓸지를 자유롭게 관리를 하고 싶었어.
  대략 어드민에서 값을 바꾸면(스위치를 건드리면) db에 작성값이 들어갈 것이야. 캐싱 폴리시에 대해서는 많이는 고민 안해보았는데, 크게 두가지 방법이 있을 것 같아.
  1. 크론을 둔다. db에 작성값을 업데이트하면서 리비전을 올리고 크론이 올라간 리비전을 각 파드가 원래 가지고 있언 인메모리 리비전과 비교하여 리비전이 올랐으면 db에서 다시 값을 로드해서 인메모리 캐시를 업데이트한다.
  2. 인메모리 캐시 대신에 레디스를 둔다.
  
  어떤 것이 더 좋을까?"
- [윤유상, 11-15, A02-01 (#273)] (the settings revision checked every minute, not every five seconds, and pods checking together)
  "5초는 과하고 1분은 어때? 너가 물어보는 것이 정확히 무엇이야? 그리고 파드들이 동시에 리비전 체크를 진행하도록 하면 거의 동시에 하게 되는 것 아닌가?"
- [윤유상, 11-15, #286 (P02-18)] (Friends with the same name: a profile and the department always, not surnames only in a clash)
  "겹칠 때만 성을 붙인다는 발상은 별로 같아. 그리고 2번 민수랑 같이 상황에서도 과를 보여주는 것은 좋은데 과마저 같을 수도 있잖아. 좀 더 근본적으로 사람의 프로필을 들어가서 본다던지 그런 방안이 존재해야 할 것 같아. 작은 글씨로 학과 혹은 학번 까지도 디폴트로 보여주는 것도 괜찮을 것 같기도 한데 다시 고려해봐. 그리고 너무 오래걸리는데 짧게 할 수 있도록 해줘."
- [함재현, 11-16, [#348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348), [#326](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/326)] (P06-07 and 08, with the overlapping migrations raised on the PRs)
  "마이그레이션 겹치는 거에 대한 문제와 토의 방향성을 08pr에 적도록 해놨나? 안 해놨으면 수정해서 프롬프트 전문 줘"
  "261에 코멘트로 남겨봐"
- [함재현, 11-16, [#279](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/279)] (keeping "new" as the last 24 hours for now, and where the switch issue belongs)
  "ㅇㅇ 1번은 나도 원래 관심사 매칭 여부 결정하는 모듈 만들고 하고 싶었는데 일단 시간 상 올리온 지 24시간 안 된 행사로 일단 넣자고 한 거라 1번은 지울 필요 없을 듯. 3번 지우는 건 확인."
  "아 26은 지워도 됨. 15도 고쳐도 되고. 근데 스위치 키면 별표시 행사까지 없어지는 거는 내 쪽 문제가 아니고 거기가 문제 아님? 우리가 할 수 있는 게 있나?"
  "ㅇㅇ 1번에 2-b 하되, 1번의 구현 내용 및 방향도 그쪽 코멘트에 같이 달아줘"
- [윤유상, 11-16, P03-15] (every activity done alone, a meal, study or an event, made a Quest too)
  "혼자하는 모든 것들도 퀘스트화 할 수 있어야해. 예를 들면 혼자 밥 먹는거 혼자 공부하는 거 혼자 행사 가는 것 등. 이 부분 관련해서 패치 진행해줘."
- [김태현, 11-17, P15] (starting the app clean-up from the wireframes, checked on the emulator first) "(artifact link)

  지금부터 '앱 청소'라고 해서 실제 출시를 위해 앱의 사용성 개선, ui 개선, usage fix 등등 자잘한 것들을 할거야, 그러기 위해서 wire frame을 개선하는게 필요해. 해당 wire frame을 먼저 바꾸고, 내가 승인하면 그렇게 바꾸는 스펙을 작성 후, 그렇게 모아진 청소거리들을 한번에 티켓으로 분할하고 고칠거야, 일단 스펙을 쓰는건 나중의 일이고, wire frame을 먼저 한번에 바꾸자. 사실 지금 앱과 와이어프레임이 아주 살짝은 어긋나는 부분이 있거든? 그니까 내가 어떤 부분을 바꾸자고 말을 하면, 일단 애뮬레이터에서 그 부분을 먼저 확인하고, 그 다음 바꾸자는 내 말에 따라 after wireframe을 만들어서 보여주면 돼. 애뮬레이터는 아이폰으로 하든 안드로이드로 하든 너가 접근하고 화면을 읽기 쉬운걸로 해. 일단 애뮬레이터 띄워서 앱 들어가봐"
- [김태현, 11-17, P15] (the first clean-up item, with a running Markdown list for later) "일단 첫번째로, 지금 화면의 내 정보 탭에 위치 공유 스위치와 여기서 위치 공유 보기의 위치 공유 스위치가 중복인지 확인하고(기능적으로) 맞다면 내 정보 탭의 위치 공유 스위치만 남기고 보기 탭을 들어갔을때의 스위치는 지워줘, 그리고 '위치 공유를 허용한 친구.. [경력개발...' 이런 부가 설명도 필요없어.

  질문 있으면 물어보고, 이해했으면 .md파일로 만들어놔봐, 거기 계속 추가하자 Downloads 폴더에 만들어, 추가한다음에 나중에 한번에 와이어프레임까지 구체화 한다음에 적용할게. 한국어로 일단 작성하고, 구체적인 수정 스펙이 아니라 뭘 어떻게 고치는지만 써놓는거야"
- [김태현, 11-17, P15] (before and after wireframes for the five items, the before drawn from the emulator) "지금 올라간 #346 PR에 spec 보면 다섯개 항목이 있잖아, 이거에 대해 각각 before after 와이어프레임을 그려줘, 아마 지금 기존 팀 캔버스 와이어프레임은 프로젝트 초기에 작성한거라 지금 앱 화면이랑 좀 다를 수 있거든? 그니까 before를 지금 와이어프레임 중에 하나를 고르지 말고, 직접 애뮬레이터에서 해당 화면을 확인하고 before로 그린 다음, 그 옆에 after를 요구사항에 맞게 그려. 그릴땐 서브 에이전트를 시키고 Opus 5.5 모델을 사용해. 지금 와이어프레임이 세로로 길텐데, AmKit 이 보드 오른쪽 부터 시작해서 고치는 항목별로 알아볼 수 있게 잘 그려봐. 일단 다섯개에 대해서 그려줘"
- [김태현, 11-17, P15] (the `/implement` for P15-01) "/implement .scratch/iteration-4/P15-app-cleanup/issues/01-one-sharing-switch.md P15 티켓 1을 구현해줘. 먼저 P15의 spec.md 파일을 읽어주고, 코딩 전에 spec에 있는 와이어프레임 링크에서 "P15. 출시 전 앱 청소"쪽에 있는 해당 화면을 참고해서 구현해. 브랜치는 로컬의 4.0/P15-01-one-sharing-switch에서 이어서 작업하면 돼, 범위는 티켓 01만, 구현이 끝나면 4.0/Main으로 PR을 올려줘. 본문은 .github/pull_request_template.md의 TL;DR 형식이야. 구현은 Opus 5.5 서브에이전트를 띄워서 해줘."
- [안진영, 11-18, [#354](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/354)] (P15-51: one ticket for the campus short names and the cached system prompt; the list of names is cut here; lightly edited) "시스템 프롬프트는 용어집 추가와, 캐싱이 효율적으로 되도록 하는 포매팅(내용 변경은 최소화)을 한 티켓으로 묶으면 돼. 그 뒤에 metric 점수가 비슷하게 유지되는지, 실제 API 비용을 보고 캐싱이 이전보다 잘 되는지도 PR에 보고해 줘. 실험은 OpenRouter가 아니라 Anthropic(Claude Console)으로 진행해. 용어집은 앞으로 계속 늘어날 수 있으니 고치기 쉬운 형태로 만들어 줘. 정보는 내가 구어체로 줄 테니, AI agent가 이해하고 활용하기 좋은 형태로 정리해 줘. 정보: 학내 구성원들이 자주 쓰는 줄임말과 은어는 다음과 같다. 학관 → 학생회관, 윗공대 → 300~303동과 그 주변 건물들이 모여 있는, 서울대에서 고도가 가장 높고 정문에서 가장 먼 공대 건물들. …"
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: what reading a timetable image must do, with five screenshots attached; lightly edited) "어떤 형태의 시간표든 왼쪽 축에 적힌 시간을 따라 읽고, 이름이 정확히 같은 과목들을 한 과목으로 묶고, 모든 텍스트를 오류 없이 읽어낼 수 있도록 개선해야 해. 신뢰도 기반 점수는 없애는 쪽을 검토해 줘. 실사용 성능이 기대에 미치지 못했어. 실험을 해 보고 개선이 어렵다면 Haiku 기반으로 전환해. 그 경우 정확한 형식으로 결과가 나오도록 사전지식이나 도구를 조금 만들어서, 아주 단순한 모듈로도 잘 동작하게 해 줘."
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: going to the model-based reader, with a budget and the failures reported most; lightly edited) "그러면 VLM 기반으로 가는 게 맞겠어. 이 작업에서 10달러를 넘지 않는 선에서 다양하게 실험하면서 성공률 100%를 목표로 해 보자. 특히 많이 보고된 실패 사례는, 화·목에 같은 이름으로 열리는 강의를 서로 다른 강의로 잡는 경우와 몇 글자를 잘못 인식하는 경우였어. 시간표 앱마다 형식이 다양하니, 특정 형식에 의존하지 않도록 범용적으로 설계해야 해."
- [안진영, 11-18, [#359](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/359)] (P15-53: the 새내기 튜토리얼 rebuilt from the boards on the team canvas; lightly edited) "텍스트 줄이기부터 하자. 우선 새내기 튜토리얼의 텍스트를 줄이는 거야. 와이어프레임에 새로운 새내기 튜토리얼을 모두 반영해 뒀으니 그대로 구현해 줘. 텍스트가 너무 많아서, 직관적인 디자인과 지도에 띄워 보여 주는 방식 위주로 다시 구성한 거야. 티켓을 하나 만들고 시작하자."
- [안진영, 11-18, [#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358)] (P15-54: the 행사 tab drawn as its board; lightly edited) "티켓을 하나 더 만들어서 행사 탭의 가독성도 높이자. 지금 와이어프레임의 형태에 맞추면 돼. 이것도 티켓을 만든 뒤 구현하자."
- [안진영, 11-18, [#360](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/360)] (P15-57: the 관정 booking; lightly edited) "관정 예약은 다음과 같이 수정하자. 1. 지금은 로그인이 필요한 상황에서 로그인을 마쳐도 여전히 빨간 문구로 로그인이 필요하다고 나오고, 로그인 버튼을 한 번 더 눌러야 로그인 정보가 반영돼. 웹뷰에서 로그인하는 즉시 반영되도록 바꾸자. 2. 와이어프레임에 들어 있는 관정 예약 화면처럼 시간을 막대 형태로 조절할 수 있게 하자. 자리 선택하기 버튼을 누르면 좌석 화면이 뜨고, 이 화면은 확대할 수 있고, 모든 자리에 좌석번호가 표시되고, 자리를 누르면 그 자리만 색이 바뀌며, 그때 선택 버튼이 나타나서 어떤 자리를 눌렀는지 정확히 알 수 있게 하자."
- [안진영, 11-18, [#358](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/358)] (P15-54: one mark for a Favorite Event on every screen; lightly edited) "행사를 저장하는 표시가 화면에 따라 북마크인 곳과 별인 곳이 있는데, 별로 통일하자."
- [김태현, 11-18, P15] (P15-02 to 05 in parallel, one subagent and one PR per ticket) "/implement .scratch/iteration-4/P15-app-cleanup/issues/의 02~05 네개의 티켓을 구현할거야, 브랜치는 origin/4.0/Main에서 각 티켓별로 하나씩 파서 작업하면 돼. 각 티켓마다 각 서브에이전트를 붙여서 작업하는거야. 이외의 규칙과 방식은 1번 티켓을 그대로 따르면 돼. 작업 후 티켓별로 PR을 올리게 될거야."
- [김태현, 11-18, P15] (the new app icon, and a release with the icon alone)
  "@"snu-now-app-icon/"
  여섯번째, 앱 아이콘을 드디어 바꿀거야, 첨부한 디렉토리에 바꿀 아이콘 파일이 있거든? 이걸로 바꿀건데 한번 보고 내가 추가로 알려줘야하거나 결정해야하는게 있으면 말해봐."
  "아이콘만으로 release를 낼거야, 이걸 먼저 내고 다른걸 머지하면 안되는 이유가 있어?
  iOS 아이콘도 동일하게 이 아이콘으로 변경할거야,
  스플래시 모양 저게 뭔소리야?
  와이어프레임은 생략할거야.
  응 같이 넣어.

  티켓 자체는 내가 만들라면 만들고, 일단 어떻게 할건지 정해보자"
- [김태현, 11-18, P15] (the keyboard that does not close on a press outside) "아홉 번째, 기본 메인 지도 화면에서 AI 채팅 입력칸을 누르면 키보드가 뜨잖아? 이 상태에서 메세지를 보내지 않는 이상 키보드가 내려가지 않아. 다른 경우에도 이런 문제가 있는진 모르겠어, 아무튼 입력창을 눌러서 키보드가 띄워졌는데, 그 상태에서 키보드가 아닌 앱의 다른 어느부분이든 누르면 키보드가 내려가도록 했으면 좋겠어, 코드 보고 문제 상황 파악해봐, 파악한 다음 티켓 쓰자"
- [김태현, 11-19, P15] (the tab bar: 식단 in place of "+", with the map in the middle) "이 페이지에서, 최 하단에 지도, 파티, 행사, 내 정보, +가 있는데 +는 이미 있는 파티 만들기 탭으로 넘어가잖아, 차라리 + 버튼을 지우고, 우리의 메인이 되는 지도를 가운데로 옮긴다음에 비는 칸 하나는 첨부한 식단 탭으로 넘어가는 버튼으로 두고 싶거든? 디자인 예시좀 줘봐"
- [윤유상, 11-19, P15-61] (party chat dropped in favour of meeting in front of a place)
  "아예 없애고 어디 앞에서 모이기 같은거를 만들면 안되려나? 채팅 자체 구현은 안하고 싶기는 하네"
- [윤유상, 11-19, Map-first answer design] (a map-first, readable and polished answer screen designed first as an artifact for one scenario)
  "이제 AI assistant 관련 수정사항을 얘기해줄게. 전반적으로 하위의 채팅 UI도 과해서 최대한 맵에서 모든 정보를 표현하는 방법이 좋겠다는 피드백을 받았어. 그러기 위해서는 맵 위의 가시성이 좋아야 할 것 같아. 어떻게 하면 좋을까? 한번 가시성 좋고, 미감적으로 훌륭하게 디자인을 해서 아티팩트로 한가지 시나리오에 대해서만 만들어볼래? 아래에 구분선을 만들고 새로 만들면 좋겠어."

## Testing and verification

- [함재현, 11-12, P07] (the UAT plan from the lecture, the wiki's main user stories and the example sheets; the sheet link is hidden)
  "첨부된 Week 11-1 파일을 열고, slide 40-43의 exercise 슬라이드를 포함한 전후 슬라이드들을 참고해서 해야 하는 일을 파악해. 그 후 우리 프로젝트 원격 깃허브 저장소 wiki의 Req & spec, design documentation, testing documentation 등의 파일들을 뒤져서 우리 조가 지정한 5개의 main user story를 파악해. … 그 후 ~/Downloads/UAT sheet example 들을 열어서 문서 작업에 대한 예시를 참고하고, (Google Sheets link) 여기 양식 폼에 맞춰서 초안을 써봐. 구글 시트에 직접 수정해. * 절대 위키의 문서 내용을 변경시키지 말 것. …"
  "그 방향으로 시트를 고쳐. 그리고, test scenario를 네가 초안으로 낼 거 아냐, 초안으로 낼 때 우리 req&spec, design doc과 코드를 충분히 파악한 후에 어떤 동작이 이루어져야 하는지 그 의도와 명세를 잘 캐치해서 적어봐."
- [김태현, 11-12, P3] (a review of the UAT sheet against the Acceptance Testing lecture) "@"Week11/Week 11-1 Acceptance Testing.pdf"
  [Google 문서 링크]

  이거 리뷰해봐, 사실 관계가 맞는지랑 잘 작성이 되었는지, 첨부한 슬라이드 기준으로"
- [함재현, 11-13, P07] (more UAT flows from what the wiki specifies, not from what the code happens to do; added and changed rows marked)
  "… 3. 메인 질문인데, 5개의 user story에 대해서 지금 10~25개 가량의 테스트 플로우를 넣었잖아, 저거 외에도 user story에 대해 체크해봐야 할 테스트 플로우 추가로 있는지 한 번 더 검토해보셈. 위키에서 우리 앱의 의도 및 스펙 명세를 참고해서. 코드 보고 뭐가 가능한지 보고 찾지 말고. 개발자인 우리들이 위키에서 명세를 적어놓은 걸 바탕으로 ㄱㄱ."
  "ㅇㅇ 15분은 갖다버리셈. a의 7개 경우만 추가하고 추가된 행은 싹다 노란칠 해서 뭐가 추가된 건지 내가 볼 수 있게 표시해봐"
  "그럼 수정된 것도 노란칠을 해야할거아니야 기존 바뀐 행들"
- [함재현, 11-13, P07] (the UAT sheet in English, copied into the team sheet and then checked without edits)
  "(Google Sheets link) 이거 사본 링크인데 한글인 부분 다 영어로 자연스럽게 바꿔줘. 다만 뭐 '민턴 모임' 등 인 앱에서 만들어야 하는 파티나 행사는 한글 그대로 써도 됨."
  "(Google Sheets link) 이 사본 내용을 (Google Sheets link) 여기 시트에 그대로 옮겨줘. 옵션 선택박스나 pos/neg 등의 초이스를 포함해 양식을 깨지 않도록 주의해."
  "(Google Sheets link) (Google Sheets link) 두 시트에 내용 차이 있는지 면밀히 검토하고 확인해봐. 절대 수정하거나 새로 쓰는 행위는 금지."
- [윤유상, 11-14, #220–#222] (app screens attached under Test Results of every PR so far)
  "지금까지의 PR에 대해서 Test results에 앱 화면을 첨부하고 싶어."
- [윤유상, 11-14, Metrics revision] (the metrics redirected to agent evaluation: task success and tool-call trajectory without a human)
  "흠... 내가 생각한 메트릭은 휴먼 개입 없이 agent의 task 성공률, tool call trajectory 등 수업자료에 나와있는 agent evaluation 관련 메트릭을 생각한 거였는데, 그런 측면에서는 이미 충분한거야?"
- [안진영, 11-15, [#300](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/300)] (A02-05: the budget for the baseline runs on both providers; lightly edited) "한도는 10달러로 하자. 넘을 가능성이 없다고 판단되면 따로 묻지 말고 진행해."
- [김태현, 11-15, P9] (what the UAT needs, and the data to prepare for each story) "@"Week11/Week 11-1 Acceptance Testing.pdf" @"team9_iter4_uat.xlsx"
  여기에 UAT에 대한 내용이 있을것 같거든? 우리 스케줄표 iteration4에 보면 P9에 Prepare user acceotance testing 있지, 이걸 하려고 해. 그리고 xlsx 파일은 우리 조의 UAT 문서야, 여기의 setup에 아마 어떤 데이터들이 준비가 되어야 하는지 쓰여 있을거야.

  pdf를 읽고 이 UAT 가 어떤 식으로 진행이 되는건지 아주 간단하게 요약하고, 그 정보를 바탕으로 데이터 준비는 뭐뭐를 하면 되는지 정리해줘. 각 story별로"
- [윤유상, 11-15, Team PR reviews] (the review of every new teammate PR delegated to a side session, checked against our work)
  "내가 작업한 PR이 아닌 새로운 PR이 올라올 때마다 하위세션에게 위임해서 우리의 작업과 잘 align하는지 리뷰할 수 있도록 해줘."
- [김태현, 11-16, P9] (answers on the UAT version, phones and seed data) "Q1. 4.0/Main으로 안할거야, 지금 AWS에 올라가 있는 릴리즈 버전과 동일한 커밋 버전으로 할거야. 그래서 UAT 시트도 수정할 필요 없어.
  Q2. 안드로이드 폰은 두대 뿐이야, ios에 빌드해서 그걸 다른 하나로 사용할거야. 계정을 바꿔가면서 하는건 너무 오버헤드가 커
  Q3. 그렇게 해.
  Q4. 그냥 (a)로 하자.
  Q5. 아니 그냥 따로 건들지 마, UAT를 성공시키는게 목표만은 아니야, 어쩔수 없는건 어ㄷ쩔 수 없는거야. blocked로 할것 같애 만약 안되면
  Q6. 응 그렇게 해. 시간표도 스크립트로 알아서 세팅이 되게 하면 좋겠어. 그냥 시나리오 진행에 필요한 모든 데이터가
  Q7. 저녁으로 해, 그리고 이게 시트랑 어떻게 다른지 가이드 pdf에 남겨줘. 추가로 아마 뭐 저녁시간이 없는 날로 물어보면 그날은 식사가 있는 식당이 없다고 말하는 부분이 있을텐데 지금 데이터상 기숙사는 항상 밥을 제공해서 그게 불가능할거야, 스크립트 실행시 그 데이터도 가려도 돼. AI한테만 가리는게 아니라 당연히 사용자 입장에서 앱에 안보이도록 가려놔야 해
  Q8. 4.0/P09 uat는 왜 쓰는거야? 이건 새로 파겠다는거야? 3.0/P15-he에는 바로 push 해도 돼, 대신 push를 뭘 했고 하겠다는건 알려줘야돼.
  Q9. 응 만들어. 추가로 Q7에서 말한 시간대 수정처럼 현재 계획과 살짝 다르거나 UAT 진행중에 알아둬야 하는 부분도 간단하게 남겨놔줘."
- [윤유상, 11-16, A03-08 (#318)] (three tests with the same kind of risk questioned as flaky, leading to a root fix)
  "같은 종류의 위험이면 flaky 하다는거 아니야? 지금은 운좋게 통과된 것이지 않을까?"
- [안진영, 11-17, A2] (what a chat turn costs: the size of the system prompt; lightly edited) "AI 비서의 시스템 프롬프트는 요청마다 몇 토큰 정도 들어가?"
- [안진영, 11-17, A2] (what the eval's turns would cost in real use; lightly edited) "우리 metric을 한 번 돌리면 모두 몇 turn이 실행돼? Anthropic에서 1~2달러 정도 든 것 같은데, 이를 실사용량으로 환산하면 어느 정도인지 알고 싶어."
- [안진영, 11-17, P15-51] (the question that found the cache was not shared across Users; lightly edited) "서로 다른 사용자의 요청이라도 5분 이내에 들어오면 캐시가 공유돼?"
- [안진영, 11-18, P02] (comparing the built AI screen with the wireframes; lightly edited) "AI 기능의 UI가 와이어프레임에 준비해 둔 것과 많이 다르게 구현됐는데, PR에서 이 차이를 언급한 부분이 있었는지 확인해 줘."
- [안진영, 11-18, [#353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)] (P15-52: before merging without a phone check; lightly edited) "시간표 읽기는 먼저 merge하고, 폰에서는 나중에 확인해서 문제가 있으면 고치는 편이 나을 것 같아. 우선 내가 준 스크린샷 5장은 모두 정확하게 읽어?"
- [함재현, 11-18, P07] (UAT cycle 1: the two testers' comments into a list of fixes) "(Google Sheets link) 우리 프로젝트 앱의 uat cycle 1을 진행한 결과로 tester 2명이 코멘트를 남겼음. tester1, 2 탭을 확인하고 수정해야 하는 부분이나 참고해야 할 코멘트 있으면 정리해봐. ~/desktop/SNU NOW 폴더 안에 uat cycle 1 feedback.md로 정리해서 파일 넣어놔"
- [함재현, 11-18, P13] (what the map-integrated Assistant changes for Iteration 3's AI chat metric, written up as a note)
  "… 그리고 별개로 방금 ai chat metric 관련해서 네가 알려준 '변경된 동작 방식'이랑 이게 평가에 어떤 의미를 주는지 이 내용 ~/Desktop/SNU NOW 폴더에 iter4 metric 관련.md로 정리해서 생성해줘"
- [김태현, 11-18, P17] (feature-test coverage by server, written into the TA meeting slides) "Wiki에 테스팅 다큐먼트에 있는 테스팅 있잖아, 이중에서 feature testing에 server별로 테스트를 커버리지 모드로 돌려서 커버리지 수치 알려줘, line이랑 branch 정도면 될것 같아. 모든 테스팅을 돌리지 마. 내가 말한 것만 돌려. 애매하면 물어보고

  돌리고 나서 결과를 첨부한 링크의 구글 시트에 feature testing 슬라이드 아래쪽에 요약해서 작성해줘."
- [윤유상, 11-18, A03-12] (every CI failure reported as a flaky old test, a broken change, or a wrong new test)
  "flaky test인지(원래 테스트가 잘못되었는지) / 해당 PR에서 잘못 작업했는지 / 해당 PR에서 잘못 추가한 테스트인지 로 리포트해줘. 앞으로도"
- [윤유상, 11-18, Team PR reviews] (one session made the standing reviewer of every teammate PR, re-reviewing each push)
  "해당 세션을 팀원의 PR을 계속 리뷰하는 세션으로 할게. 새로운 PR이 올라오면 우리의 설계와 align 하는지 체크 및 PR 리뷰를 진행해줘. PR 리뷰를 하고 나서도 수정사항이 계속 올라올테니, 수정사항을 감지하면 계속 리뷰를 할 수 있도록 하고 승인하도록 해줘."
- [윤유상, 11-18, Merge rule] (a merge rule: everyone who commented on a PR must approve it first)
  "승인을 받았다 하더라도 다른 사람이 만약 코멘트를 남겼다면 그 사람도 승인을 받아야 머지하도록 전체 Policy를 세팅해줘."

## Build, deployment and infrastructure

- [김태현, 11-15, P9] (which server the UAT runs on) "우리 aws에 연결된 prod 서버가 있고, 학교 서버 A,B가 있는데, 어디다가 하는게 좋아 보여? 사실 prod 서버도 지금은 실제 서비스중이 아니라서 사용하면 안되는건 아니거든, 만약 학교서버에 하면 develop 브랜치에다가 시드데이터 작업해서 할 수 있게 할 것 같고, 프로드는 사실 시드 데이터를 넣는건 괜찮은데 계정 자체를 snu계정을 사용하지 않고 테스트 계정을 사용하게 하면 추가 작업이 필요하고 그런 식일것 같아서"
- [김태현, 11-15, P9] (starting the UAT preparation again on the swpp-a server) "@"team9_iter4_uat.xlsx"
  지금까지 준비한 UAT 준비 말고 아예 다시 준비할거야, prod 서버에 안하고 swpp-a 서버에 하려고 해, 브랜치 이름은 신경쓸 필요 없어, 그냥 task를 잘 할 수만 있으면 되니까 학교 서버에 접근할 수 없는건 맞는데, 내일 수업 전에 아침에 학교에 가서 작업을 끝낼거야, 지금 하려는건 그 외의 작업을 전부 하려 해. 일단 내 생각을 먼저 알려줄게.

  * 지금 그 브랜치를 그대로 사용하면, 푸시를 하면 내가 학교 서버에 접속하지 않더라도 자동으로 pull해서 배포를 해놓으니까 작업을 하는 데는 문제가 없을 것 같다. 대신 직접 서버에서 실행해서 검증을 할 수는 없겠지만.
  * 이전에 만들어놓은 계정 선택하는 로직을 그대로 사용해서 이번 UAT도 A,B,C 이렇게 로그인 계정을 시나리오 별로 미리 나눠놓으면 될 듯 싶음.
  * 어드민에 접속할 수 없는 이슈는 어차피 어드민 자체가 시나리오의 step 사이사이에 직접적인 역할을 하는게 아니라, 데이터를 준비하는거잖아? 수동으로, 그냥 서버에서 스크립트 돌려서 직접 DB에 쿼리 던지면 어드민에 접속할 수 없어도 필요한 데이터를 준비할 수 있다.
  * 각 시나리오 시작 전에 실행할 스크립트를 하나씩 만들어놓고(어차피 UAT는 학교에서 진행), 각 테스트 전에 스크립트 돌려서(얼마 안걸릴듯) 해당 시나리오에 맞는 데이터가 서버에 준비되는 방식으로(이전 시나리오까지 썼던 필요없는 데이터는 지우고) 하면 좋을 것 같다. 그리고 리허설도 고려해서 각 스크립트에 순서 의존성은 없이 돌리면 어떤 상태든 바로 해당 시나리오를 위한 상태로 돌아갈 수 있도록


  이걸 기반으로 조사해서 결과(가능한지, 불가능한 부분이 없는지) 알려주고 이외의 결정사항들이나 그런것들을 알려줌 + 그릴링해줘."
- [윤유상, 11-15, A03-04, A03-05 (#290)] (no second CI run on a commit the merge queue already verified)
  "동일한 해시 커밋에 대해 이미 검증되었으면 두번할 이유는 전혀 없어. 방안 2는 이미 변경된 파일에 대해서만 체크하니까 괜찮지 않을까 싶네. 그런데 어디에서인가 큐에서도 변경된 파일에 대해서만 체크한다는 것을 본 것 같은데 아닌건가?"
- [윤유상, 11-16, Release 26.11.16-1] (the Release and its migrations run by the agent once every planned PR had merged)
  "다 머지되었네. 릴리스랑 마이그레이션이랑 다 자동으로 진행해줘."
- [윤유상, 11-18, A03-11] (basic checks per PR and frequent Releases, as a hundred 20-minute PR runs would stall work)
  "매일 릴리스를 진행하기는 할 거야. PR은 많게는 100개정도가 될텐데 100개당 20분이 걸린다고 하면 작업이 불가능할 것 같아. 그래서 기본적인 테스트만 진행하고 릴리스를 자주 하는 방식으로 하는게 좋을 것 같아."

## Documentation and communication

- [함재현, 11-18, Docs] (the HE revision log in one file, then the usability part of the Testing Documentation in Google Docs, wiki untouched)
  "… 근데 he revision log 각 티켓에서 적힌 거 모아가지고 ~/desktop/SNU NOW 폴더에 he revision log.md로 넣어줘. he에서 나온 어떤 문제점 - 이렇게 고침 형식으로 되어있으면 좋을 듯? 영어로 작성하고, …"
  "아래는 이번 iter4에서 testing documentation에 들어가야 하는 내용을 조교가 공지한 내용이야. 이거랑, 내가 첨부한 testing doc 가이드라인을 참고해서 usability에 대한 개선 사항 (he에서 다루어진)을 (Google Docs link) 이 구글 독스 파일에 반영해. 절대 깃허브 위키는 건들지 마. 추가로 functional and integration testing에 관한 내용이 적혀있나 검토해보고 안 되어있다면 어떤 내용이 적혀야 하는지 알려줘. uat 결과는 나중에 정리하고 수정한 후에 나중에 적을 거야. …"
- [함재현, 11-18, P06] (agent usage for the grilling and the eight tickets) "이 그릴링 세션 + 티켓 8개 해서 agent usage time이랑 token(캐시 읽기 제외) 얼만지 표로 정리좀"
- [함재현, 11-18, Wiki] (the Daily Standup Log, drafted from the sessions, then posted with 함재현's edits on 11-20)
  "내꺼 세션 뒤져가지고 이번 Iteration 4 (11.07 ~ 오늘까지) 어떤 일 했는지 양식 맞춰서 데일리 로그 작성한 후 이 대화 세션에 보여줘. 깃허브 위키 수정은 아직 금지."
  "11-18 수정안까지 포함해서 위키에 올려줘. 그리고 11-19, 11-20에 iphone으로 앱 써보면서 앱 고쳐야 할 것들 체크해봤다는 한 줄 넣어줘. … tomorrow는 iter5 준비하고 ai-map integrated feature qa 및 구현 이걸로 적어줘. 깃허브에 바로 반영시켜봐."
- [김태현, 11-18, Alpha] (a draft of the alpha-test scenarios, looser than the UAT's) "이거 초안 작성해봐, 각 시나리오별로, UAT에 쓴 시나리오랑 then은 데이터가 다 준비된 상태에서 하는 specific하고 객관적인 결과였잖아? 이거는 alpha testing에 적을 시나리오라 스토리 자체는 유지해도 결과나 그런건 좀 추상적으로(?) 적어야 할 것 같거든? 예를 들면 각 테스터는 본인 시간표 일정에 맞게 파티나 식당을 추천받는다. 뭐 이런식으로. 고려해서 작성해줘"
- [윤유상, 11-18, Wiki standups] (nothing written to the Wiki before the draft is approved)
  "내가 승인하기 전까지는 wiki에 작성하지 마."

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
- [김태현, 11-10, A1] (looking for the "one step further" the professor asked for) "지금 원본 와이어프레임 아티팩트에 내 기존 아이디어를 일단 추가해놨거든?
  이것도 뭐 지도위 단어장이라는 개념으로 에이전트가 지도에 표시를 해주는 규칙을 기본적으로 만든거지만, 근본적으로 교수님의 '한발짝 더'를 만족하지는 못했다고 생각해, 플래닝과 관련된 점을 더할 수도 있겠고, 다른 한발짝을 찾아볼 수도 있겠지?
  너가 지금 해줄건 지금 이 '한발짝'으로 어떤것들이 가능할지 찾아주는거야, 플래닝도 좋고, 조사를 통해서 다른 한발짝을 생각해봐도 좋아, 에이전트가 무언가를 한발짝 더 해줘야 한다는거야, 남들이 생각해보지 못한 방향으로. 생각해보고 후보 몇가지를 알려줘. 그리고 그 후보들을 지금 내가 추가한 지도 위 단어장 와이어프레임에 더한다면 어떤식으로 구성이 될지를 알려줘. 원본말고 (artifact link)
  여기에는 직접 와이어프레임을 더해서 설명해도 좋아"
- [함재현, 11-12, Wiki] (the Team Meeting Log: the 11-09 kickoff and the 11-10 ideation meeting, written in the earlier logs' scale and tone)
  "iteration 4 킥오프 미팅 (2026-11-09 실행) 요약해줄게. 이거 깃허브 위키에 적어줘. 내가 적어준 걸 단순히 영어로 옮겨서 적지 말고, iter2, iter3 때 미팅 로그 어떻게 남겨졌나, 어떤 어투로 남겨졌나, 어느 정도 스케일에서 요약이 되었나 (내용의 단위 규모 측면에서) 파악한 후에 내가 밑에 남긴 미팅 요약을 영어로 작성해. 1. 결정 사항 - 이번 이터레이션에서 할 일 : ai-map integrated feature 개발하기, he 결과로 나온 수정 사항들 fix하기, uat 준비/실행/리뷰하기. …"
  "그리고 11-10에 ideation 관련한 팀미팅이 있었음. 의제는 11-09 미팅에서 나온 ai-map integrated feature 방향성을 구체화하는 것. 1. 논의된 것 및 결정사항 - 함재현이 제시한 '똑독한 길찾기'는 시간, 노력의 집중이 다른 곳에 집중되었으면 해서 안 하기로 함. - 김태현, 안진영, 함재현이 제시한 와이어프레임의 Ui 방향성은 좋지만, 서로 겹치는 부분이 많고 구현을 먼저 하게 되면 충돌하는 지점이 클 것 같아 '아티팩트 및 시스템 디자인'을 우선 확정한 다음 구현으로 들어가는 2 step으로 진행하고자 함. … 이 정도인데, 초안을 이 대화 세션에 적어줘봐. 그리고 추가로 내용 보강하거나 내게 묻고 싶은 거 있으면 되물어."
- [윤유상, 11-14, Proposal deck] (the English proposal deck for teammates: why the design fits the professor's asks, conclusion first)
  "(예시 발표 PDF)
  마무리되면 팀원들에게 영어로 위와 같은 포맷으로 html 혹은 pdf를 만들어서 우리 proposal을 할거야. 즉, 우리가 논의한 것들을 정리하고, 이것이 왜 교수님이 원하는 화학적 결함, 위치 기반의 에이전트, 하는 일이 많은 에이전트에 부합을 하는지, 그리고 왜 완성도가 높은지, 왜 테크니컬 뎁스가 있는지를 설득할 수 있어야해. 내가 첨부한 스타일처럼 가독성 좋게 해줘. 이해를 돕기 위해 아티팩트 그림이 필요하면 pdf에 포함시켜줘. 그리고 작업을 어떻게 나누어서 일요일까지 진행할지에 대한 플랜도 넣어놔둬. 전체 슬라이드 구성은 두괄식으로 해줘."
- [함재현, 11-18, Wiki] (the mid-iteration meeting, from rough notes into the log's form; the notes are cut here) "아래 내용 미드 이터레이션 미팅 내용인데 좀 두서없이 막 적었거든? 위키의 이전 이터레이션 미드 미팅 내용이랑 양식 참고해서 초안 이 대화 세션에 남겨봐. 위키는 아직 업데이트 하지 말고 …" → "Decisions에서 2번째 근데 결국 aws production 서버는 우리가 pr 열어뒀던거 합치고 배포해보기 위해서 쓰기로 했고 안 되는 게 있음에도 (http) 학교 서버에서 진행하기로 결정하긴 했었음" → "위키에 올려봐"
- [함재현, 11-18, Slides] (the TA meeting slides drafted from 4.0/Main and the open PRs; decisions left blank for 함재현)
  "(Google Slides link) 이건 이전 ta meeting 발표 자료고(이전 꺼지만 iter4로 이름만 바꿔놓음) 첨부된 거는 이번 ta meeting 때 발표 자료가 가지고 있어야 할 내용들임. draft를 만들어봐. 네가 고려해야 할 점은 이게 iter 4 meeting이라는 점이야. 깃허브 원격 저장소에 반영된 4.0/Main(이터레이션) 및 현재 열려 있는 pr들을 참고해가지고 iter3 버전과는 어떤 것들이 달라졌는지 직접 확인해보고 작성해야함. … 내가 결정해야 하는 부분은 세션 중에 묻지 말고, 구글 문서 발표 자료 저기에다가 공란으로 비워둔 뒤에 이 세션에 결정해야 할 것으로 남겨줘."
  "… 첨부된 파일은 uat feedback인데, uat slide에서 improve할 것을 한 3개 내외의 카테고리로 적어서 이런 부분들을 고쳐야 한다 적어줘. 적기 전에 github에 pr로 올라왔던 것들 중 11.16~ 날짜(uat) 16일 포함 그 이후 pr 중에서 저런 수정사항을 하고 있는 pr이 있는지 찾아보고 그것도 짧게 정리해서 적어봐. …"
  "alpha prep google survey 완성하는 데 어려운 점 : 1. 사용자마다 시간표, 수업 일정이 달라서 유저 시나리오에 대해 공통된 goal을 구체적으로 적기 어려울 것 같다. … 2. uat때와 비슷한데, 그 사이에 앱 동작이 달라지는 게 괜찮은지 궁금하다. 이거 추가해줘"
  "(Google Docs link) 여기에 각 슬라이드 발표 대본 초안 적어봐. 전체 분량은 5분 내외로? 특히 feature testing 슬라이드랑 req/design 두 슬라이드 기술적인 설명을 어느정도 할 수 있도록 만들어줘"
