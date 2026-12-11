---
type: "Logical Data Model"
id: "LDM-c67bcaae-bd5b-4151-a44e-9dc211f5ebff"
terms: []
status: "작성 중"
version: 6
---

## 엔티티와 관계

- 설계사: 설계사 번호
- 일정: 설계사 일정, 일정 날짜, 일정 시각, 일정 종류
- 고객: 고객 번호, 고객 이름, 고객 목록, 마지막 접촉일, 마지막 접촉 후 지난 날수, 연락 기록 없음 표시, 연락 못 한 고객 목록

## 항목

- 설계사 번호 · 설계사 · 출처 IF-ACT-001 고객 접촉 이력 조회 (agent_id) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#12) · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#12, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#3
  - IF-ACT-001: 한 번에 90일까지
  - IF-ACT-003(설계사 일정 조회)은 운영 중이고 dev · stg · prd 모두에 있습니다. 필드 agent_id(설계사 번호)가 있고, agent_id 를 조회 조건으로 넣어 본인 일정만 고를 수 있습니다.
  - 이 IF 를 부르려면 GRP-SALES-SUP 권한이 필요합니다. 개발 에이전트는 dev 에서 이 권한이 있다고 확인됐습니다.
  - 할 일 (조건대로): 로그인한 설계사의 agent_id 를 어디서 받을지(로그인 정보와 어떻게 이을지) 정해야 합니다.
- 설계사 일정 · 일정 · 출처 IF-ACT-003 설계사 일정 조회 (sched_date) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#2) · 근거 SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#1, SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#3, SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#6
  - IF-ACT-003: 한 번에 31일까지
  - IF-ACT-003(설계사 일정 조회, SYS-ACT)이 일정 날짜 · 일정 시각 · 일정 종류 · 고객 번호를 내주며 운영 중이고 dev · stg · prd에 모두 있다
  - 부르는 데 권한 그룹 GRP-SALES-SUP이 필요하다
  - 할 일 (조건대로): 개발 에이전트에게 GRP-SALES-SUP 권한이 있는지 확인하고, 없으면 dev 권한을 신청할지 정한다
  - 할 일 (조건대로): 아침 화면에서 from · to를 오늘 날짜로 주고 agent_id별로 부르는 방식을 정한다
- 일정 날짜 · 일정 · 출처 IF-ACT-003 설계사 일정 조회 (sched_date) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#12) · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#4, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9
  - IF-ACT-003: 한 번에 31일까지
  - IF-ACT-003 의 필드 sched_date(일정 날짜, date)로 일정을 내줍니다. 운영 중이고 dev · stg · prd 모두에 있습니다.
  - GRP-SALES-SUP 권한이 필요합니다(개발 에이전트에게 있음).
  - 할 일 (조건대로): 지난 고객 일정을 며칠 전까지 보여 줄지 정해야 합니다. 31일을 넘으면 나눠 부르는 방식을 설계에 넣어야 합니다.
- 일정 시각 · 일정 · 출처 IF-ACT-003 설계사 일정 조회 (sched_time) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#12) · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#13, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9
  - IF-ACT-003: 한 번에 31일까지
  - IF-ACT-003 의 필드 sched_time(일정 시각)으로 내줍니다. 형은 date/time 이 아니라 text 입니다. 운영 중이고 dev · stg · prd 모두에 있습니다.
  - GRP-SALES-SUP 권한이 필요하고, 한 번에 31일까지만 조회됩니다.
  - 할 일 (조건대로): sched_time 이 text 라서, 시간순으로 줄 세우려면 값의 꼴(예: HH:MM)을 샘플로 확인해야 합니다.
- 일정 종류 · 일정 · 출처 IF-ACT-003 설계사 일정 조회 (kind) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#12) · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#14, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9
  - IF-ACT-003: 한 번에 31일까지
  - IF-ACT-003 의 필드 kind(일정 종류, 코드)로 내줍니다. 값은 방문 상담 · 전화 약속 · 교육 · 지점 회의 넷입니다.
  - GRP-SALES-SUP 권한이 필요하고, 한 번에 31일까지만 조회됩니다.
  - 할 일 (조건대로): 교육 · 지점 회의처럼 고객이 없는 일정을 화면에서 어떻게 보여 줄지 정해야 합니다.
- 고객 번호 · 고객 · 출처 IF-ACT-001 고객 접촉 이력 조회 (customer_id) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#12) · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#15, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#7, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#8
  - IF-ACT-001: 한 번에 90일까지
  - IF-ACT-003 의 필드 customer_id(고객 번호)로 일정을 고객별로 묶을 수 있습니다. 운영 중이고 dev · stg · prd 모두에 있습니다.
  - GRP-SALES-SUP 권한이 필요하고, 한 번에 31일까지만 조회됩니다.
- 고객 이름 · 고객 · 출처 IF-CRM-001 고객 기본 정보 조회 (customer_name) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#12) · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#16, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#8, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#10, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#3
  - IF-CRM-001: 개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다
  - IF-CRM-002(고객 목록 조회, 조건)의 필드 customer_name(고객 이름)으로 내줍니다. 운영 중이고 dev · stg · prd 모두에 있으며, agent_id 로 담당 고객을 고를 수 있습니다.
  - 개인정보(이름)라서 GRP-SALES-SUP 와 GRP-PII(개인정보 취급 승인)가 모두 필요합니다. 개발 에이전트는 dev 에서 둘 다 있다고 확인됐습니다.
  - 할 일 (조건대로): 화면에 고객 이름을 보여 주는 것이 개인정보 취급 기준에 맞는지 현업 · 개인정보 담당이 확인해야 합니다.
  - 할 일 (조건대로): 담당 고객이 500건을 넘는 설계사가 있는지 확인해야 합니다.
- 고객 목록 · 고객 · 출처 IF-CRM-001 고객 기본 정보 조회 (customer_id) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-1e4429f9-2651-4734-8465-0e235b5d3c06#17) · 근거 SRC-78506e27-ca36-41a0-a05c-f30377455c6b#1, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#2, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#3, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#4, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#5
  - IF-CRM-001: 개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다
  - IF-CRM-002(고객 목록 조회 (조건), SYS-CRM, GET /crm/customers?agent_id=&birth_month=&region=)가 고객 목록을 준다. 운영 중이고 dev · stg · prd 에 모두 있다
  - IF-CRM-002 는 agent_id(담당 설계사 번호)로 걸러 고객 번호 · 고객 이름 · 생년월일 · 담당 설계사 번호를 준다. 그래서 담당 설계사 번호를 넣으면 그 설계사의 고객 목록을 받는다
  - 할 일 (조건대로): 「담당 설계사 번호 대신 고객 목록」이 무슨 뜻인지 현업에 확인한다. 설계사 번호로 그 설계사의 고객 목록을 받으려는 것인지, 설계사 번호 없이 다른 조건(생일 월 · 지역)으로 목록을 받으려는 것인지 묻는다
  - 할 일 (조건대로): 개인정보 취급 승인을 받는다 (고객 이름 · 생년월일 포함)
  - 할 일 (조건대로): 개발 에이전트에게 GRP-SALES-SUP · GRP-PII 권한이 있는지 확인한다 (이번 조사에서는 확인하지 못했다). 없으면 권한 신청을 한다
- 마지막 접촉일 · 고객 · 계산 (일정 날짜, 고객 번호)
- 마지막 접촉 후 지난 날수 · 고객 · 계산 (마지막 접촉일)
- 연락 기록 없음 표시 · 고객 · 이 기능이 만듦
- 연락 못 한 고객 목록 · 고객 · 이 기능이 만듦

### 가져와 본 데이터 (업무 IF 파트 MCP, 가상)

- IF-ACT-001 고객 접촉 이력 조회: [{"activity_id": "V00000190", "customer_id": "C0000071", "agent_id": "A0002", "contact_date": "2025-01-14", "channel": "문자", "summary": "가상 내용 1"}, {"activity_id": "V00000357", "customer_id": "C0000046", "agent_id": "A0017", "contact_date": "2024-07-15", "channel": "메신저", "summary": "가상 내용 2"}] (근거 SRC-f5846cdf-93b9-431c-8ab8-f7d894be67d6#7)
- IF-ACT-003 설계사 일정 조회: [{"schedule_id": "X000946", "agent_id": "A0008", "customer_id": "C0000149", "sched_date": "2025-08-19", "sched_time": "가상 내용 1", "kind": "교육", "remind": "N"}, {"schedule_id": "X000233", "agent_id": "A0014", "customer_id": "C0000110", "sched_date": "2026-12-12", "sched_time": "가상 내용 2", "kind": "지점 회의", "remind": "Y"}] (근거 SRC-f5846cdf-93b9-431c-8ab8-f7d894be67d6#8)
- IF-CRM-001 고객 기본 정보 조회: [{"customer_id": "C0000024", "customer_name": "가상고객-604", "birth_date": "1965-02-20", "gender": "여", "mobile": "010-****-4551", "region": "부산", "agent_id": "A0019"}, {"customer_id": "C0000152", "customer_name": "가상고객-166", "birth_date": "1998-08-18", "gender": "여", "mobile": "010-****-7770", "region": "인천", "agent_id": "A0016"}] (근거 SRC-f5846cdf-93b9-431c-8ab8-f7d894be67d6#9)
