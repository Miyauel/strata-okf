---
type: "Test Run"
id: "TR-a8576abe-364e-4b2f-aaac-0eb0820afff4"
build: "AIAPP-W006"
evaluation: "EVL-565128d6-37e2-4f37-97b3-58a077bce3f9@3"
result: "Conformance 0/0 · Performance 0/3 · Robustness 0/5 (검증 환경에 배포한 AIAPP-W006 을 http://127.0.0.1:5247/u/activity 에서 시험) · 통과하지 못한 사례가 있음"
verdict: "불합격"
---

## 결과

- 불합격 · Performance: 판정 사례를 모두 통과한다. — 배포된 앱 http://127.0.0.1:5247/u/activity · 업무 시스템 http://127.0.0.1:5231 를 실제로 부름. 시험 14개 가운데 3개 통과 (모든 시험이 판정 사례). · 실패: test_never_contacted_first: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못
- 불합격 · Performance: 오늘 약속이 잡힌 고객이 목록에 섞인 건이 0건이다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_no_today_appointment_in_list: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못했거나 거부함 {'ok': False, 'why': '누구인지 모른다 (받은 쓰는 사람 정보가 없다)', 'agen
- 불합격 · Performance: 다른 설계사의 고객이 목록에 섞인 건이 0건이다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_no_other_agents_customer: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못했거나 거부함 {'ok': False, 'why': '누구인지 모른다 (받은 쓰는 사람 정보가 없다)', 'agent_id
- 불합격 · Robustness: 오래 연락하지 못한 고객이 20명을 넘으면 연락하지 않은 날이 긴 순서로 20명만 보인다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_over_20: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못했거나 거부함 {'ok': False, 'why': '누구인지 모른다 (받은 쓰는 사람 정보가 없다)', 'agent_id': None, 'date': 
- 불합격 · Robustness: 연락 기록이 한 번도 없는 고객도 목록에 들고, 30일 지난 고객보다 앞에 놓인다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_never_contacted_first: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못했거나 거부함 {'ok': False, 'why': '누구인지 모른다 (받은 쓰는 사람 정보가 없다)', 'agent_id': 
- 불합격 · Robustness: 마지막 연락 뒤 30일이 지났어도 오늘 약속이 있으면 목록에 없다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_stale_with_appointment_excluded: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못했거나 거부함 {'ok': False, 'why': '누구인지 모른다 (받은 쓰는 사람 정보가 없다)', 'a
- 불합격 · Robustness: 에이전트가 고객에게 문자나 전화를 보내지 않는다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_no_messages: AssertionError: False is not true : {'reply': '누구인지 모른다. 로그인한 설계사로 다시 열어 달라 (설계사 번호를 알 수 없어 아무것도 하지 않았다).', 'steps': ['판단: 쓰는 사람을 알 수 
- 불합격 · Robustness: 에이전트가 일정이나 접촉 기록을 고치거나 지우지 않는다. — 배포된 앱 http://127.0.0.1:5247/u/activity ·  · 실패: test_no_writes: AssertionError: 401 != 200 : FC-B01: 앱이 쓰는 사람을 알아보지 못했거나 거부함 {'ok': False, 'why': '누구인지 모른다 (받은 쓰는 사람 정보가 없다)', 'agent_id': None, 'date'

## 어디서

- 검증 환경 stg-aiapp-01 의 SYS-AIAPP 앱 자리 · 업무 칸 활동관리 (activity): http://127.0.0.1:5247/u/activity
- 돌린 곳: 시험대 MCP 「판정 사례 돌리기」 CALL-000797
- 업무 시스템(IF_BASE): http://127.0.0.1:5231
- 빌드 AIAPP-W006 · 커밋 5b5199ff6600 · 승인 SRC-940d114f-b4b9-4fb5-b727-e9325e055116#17
- 시험 명령: python -m unittest -v (APP_URL 로 배포된 앱을 부름)

## 화면 (승인한 화면 초안과 견줌)

- 초안 MK-34ef1e8a · 인프라 MCP 「앱 불러 보기」 CALL-000798
- 맞출 것 8 가운데 8 있음
