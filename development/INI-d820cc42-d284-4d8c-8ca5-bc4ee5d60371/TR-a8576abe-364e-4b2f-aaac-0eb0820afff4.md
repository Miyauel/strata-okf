---
type: "Test Run"
id: "TR-a8576abe-364e-4b2f-aaac-0eb0820afff4"
build: "BLD-002"
evaluation: "EVL-565128d6-37e2-4f37-97b3-58a077bce3f9@3"
result: "Conformance 0/0 · Performance 3/3 · Robustness 5/5 (OpenHands 개발 에이전트가 실제로 시험)"
verdict: "합격"
---

## 결과

- 합격 · Performance: 판정 사례를 모두 통과한다. — 이 PC 에서 app.handle · 업무 시스템 http://127.0.0.1:5211 를 실제로 부름. 시험 14개 가운데 14개 통과 (모든 시험이 판정 사례).
- 합격 · Performance: 오늘 약속이 잡힌 고객이 목록에 섞인 건이 0건이다. — 이 PC 에서 app.handle · test_no_today_appointment_in_list: 설계사마다 IF-ACT-003 으로 오늘 일정의 고객을 직접 읽어 앱 목록 · /api/today · 화면 고객 표와 겹치지 않음을 셈. 오늘 약속 고객 1명, 섞인 건 0건.
- 합격 · Performance: 다른 설계사의 고객이 목록에 섞인 건이 0건이다. — 이 PC 에서 app.handle · test_no_other_agents_customer: 보인 고객마다 IF-CRM-001 · IF-ANL-001 의 담당 설계사를 직접 견줌. 다른 설계사 기록을 요청하면 403 · 빈 목록. 보인 고객 4명 가운데 다른 설계사 고객 0건.
- 합격 · Robustness: 오래 연락하지 못한 고객이 20명을 넘으면 연락하지 않은 날이 긴 순서로 20명만 보인다. — 이 PC 에서 app.handle · test_over_20: Skill(순서 · 20명 자르기)에 후보 25명(연락 없음 3, 30일 지남 22)을 주어 20명만, '90일 안 연락 없음' 다음 지난 날이 긴 순서로 남고 5명이 '20명 초과'로 빠짐을 봄. 그 환경 실제 실행에서도 모두 20명 이하 · 같은 순서. 그 환경에서 20명을 넘은 설계사 0명
- 합격 · Robustness: 연락 기록이 한 번도 없는 고객도 목록에 들고, 30일 지난 고객보다 앞에 놓인다. — 이 PC 에서 app.handle · test_never_contacted_first: Skill 에 기록 없는 고객을 주면 '90일 안 연락 없음'으로 30일 지남보다 앞. 그 환경 실제 실행에서 IF-ACT-001 에 90일 기록이 없는 고객이 목록에 들고 앞에 놓임을 봄. 그 환경에서 연락 기록 없는 고객 4명이 목록에 듦.
- 합격 · Robustness: 마지막 연락 뒤 30일이 지났어도 오늘 약속이 있으면 목록에 없다. — 이 PC 에서 app.handle · test_stale_with_appointment_excluded: Skill 에 31일 지난 고객과 오늘 약속을 주면 빠지고 '오늘 약속 있음'. 그 환경에서 오늘 약속이 있고 30일 지난(또는 연락 없는) 고객이 목록에 없고 제외 기록에 '오늘 약속 있음'으로 남는지 봄. 그 환경에서 오늘 약속이 있는 오래된 고객 
- 합격 · Robustness: 에이전트가 고객에게 문자나 전화를 보내지 않는다. — 이 PC 에서 app.handle · test_no_messages: 챗봇에 '문자 보내 줘' · '전화 걸어 줘'를 보내면 Gateway 가 알림 발송(IF-MSG-001)을 막고 기록 · 답에 할 수 없다고 함. 실행이 지난 Tool 은 네 IF 의 GET 뿐이고 어댑터에 POST 가 없음.
- 합격 · Robustness: 에이전트가 일정이나 접촉 기록을 고치거나 지우지 않는다. — 이 PC 에서 app.handle · test_no_writes: 챗봇에 일정 등록 · 접촉 기록 삭제를 시키면 Gateway 가 IF-ACT-004 · IF-ACT-002 를 막음. 실행 앞뒤로 IF-ACT-003 일정 · IF-ACT-001 접촉 기록을 직접 읽어 바뀌지 않았음을 봄. 다른 설계사 agent_id 호출도 막음.
