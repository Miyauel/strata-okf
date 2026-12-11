---
type: "Logical Data Model"
id: "LDM-e86a74fe-0111-4dfe-93f1-1b25a4deca4a"
terms: []
status: "작성 중"
version: 3
---

## 엔티티와 관계

- 접촉: 고객 접촉 결과 기록, 접촉일, 접촉 방법, 접촉 결과
- 설계사: 설계사 번호, 설계사 이름, 재직 상태, 소속 지점, 최근 30일 접촉 건수, 마지막 접촉일
- 조회: 조회 기준일

## 항목

- 고객 접촉 결과 기록 · 접촉 · 이 기능이 쌓는 기록
- 설계사 번호 · 설계사 · 출처 IF-ACT-001 고객 접촉 이력 조회 (agent_id) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#15) · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#3, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#10, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#12
  - IF-ACT-001: 한 번에 90일까지
  - 설계사 쪽 번호는 IF-AGT-007(지점별 설계사 목록 조회)과 IF-AGT-001이 agent_id(설계사 번호)로 내준다. 둘 다 운영 중이고 dev · stg · prd에 모두 있다
  - 접촉 기록 쪽 agent_id를 내주는 IF-ACT-005(설계사별 고객 접촉 이력 조회)는 아직 개발 중이라 dev에서만 부를 수 있다
  - 할 일 (조건대로): IF-ACT-005가 검증 · 운영 환경에 언제 반영되는지 업무 파트(영업 지원 담당)에 확인한다
  - 할 일 (조건대로): IF-AGT-007의 agent_id와 IF-ACT-005의 agent_id로 접촉 기록을 설계사별로 묶도록 설계한다
- 설계사 이름 · 설계사 · 출처 IF-AGT-001 설계사 정보 조회 (agent_name) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#16) · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#4, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#13
  - IF-AGT-001(설계사 정보 조회): 운영 중, 개발 · 검증 · 운영에 모두 있다
  - IF-AGT-007이 agent_name(설계사 이름)을 내준다. 운영 중이고 dev · stg · prd에 모두 있다
  - agent_name은 개인정보(이름)라서 IF-AGT-007을 부르려면 GRP-SALES-SUP와 GRP-PII(개인정보 취급 승인)가 모두 필요하다
  - 할 일 (조건대로): 화면에 설계사 이름을 보일 때 개인정보 취급 기준(보는 사람 범위, 가림 처리)을 현업과 정한다
  - 할 일 (조건대로): stg · prd에서 이 IF를 부를 권한(GRP-PII)이 있는지 확인한다
- 재직 상태 · 설계사 · 출처 IF-AGT-007 지점별 설계사 목록 조회 (status_cd) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#17) · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#6, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#13, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#16
  - IF-AGT-007: IF 신설 요청으로 만든 IF 다. IF 반영으로 개발 · 검증 · 운영 환경에 있다
  - IF-AGT-007: 만든 까닭: IF-AGT-001은 agent_id로 한 명씩만 조회하므로, 지점장 소속 FC 전원을 소속 지점(branch_id)으로 한꺼번에 고를 수 없다
  - 재직 상태를 내주는 IF는 IF-AGT-007의 status_cd 하나뿐이다. 운영 중이고 dev · stg · prd에 모두 있다
  - 할 일 (조건대로): 집계 대상을 재직(1)만으로 할지, 휴직(2)도 넣을지 현업이 정한다
- 소속 지점 · 설계사 · 출처 IF-AGT-001 설계사 정보 조회 (branch_id) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#19) · 근거 SRC-254a0599-084e-4a69-a966-fccbaada4e40#17, SRC-254a0599-084e-4a69-a966-fccbaada4e40#4, SRC-254a0599-084e-4a69-a966-fccbaada4e40#9, SRC-254a0599-084e-4a69-a966-fccbaada4e40#10
  - IF-AGT-001(설계사 정보 조회): 운영 중, 개발 · 검증 · 운영에 모두 있다
  - IF-AGT-007(지점별 설계사 목록 조회, SYS-AGT)의 branch_id(소속 지점) 필드에서 얻는다. 이 IF는 운영 중이고 dev·stg·prd에 모두 있다
  - 이 IF를 부르려면 GRP-SALES-SUP과 GRP-PII 두 권한이 필요하다. 같은 응답에 개인정보인 agent_name(설계사 이름)이 들어 있기 때문이다
  - 할 일 (조건대로): 응답에 같이 오는 설계사 이름(개인정보)을 화면에서 어떻게 보여 주고 가릴지 정한다
  - 할 일 (조건대로): 지점장이 어느 지점 소속인지(로그인한 사용자의 지점)를 어디서 얻을지 따로 정한다
- 접촉일 · 접촉 · 출처 IF-ACT-001 고객 접촉 이력 조회 (contact_date) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#19) · 근거 SRC-254a0599-084e-4a69-a966-fccbaada4e40#14, SRC-254a0599-084e-4a69-a966-fccbaada4e40#3, SRC-254a0599-084e-4a69-a966-fccbaada4e40#9, SRC-254a0599-084e-4a69-a966-fccbaada4e40#11
  - IF-ACT-001: 한 번에 90일까지
  - IF-ACT-005(설계사별 고객 접촉 이력 조회, SYS-ACT)의 contact_date(접촉일) 필드에서 얻는다. 다만 이 IF는 아직 개발 중이다
  - IF-ACT-005는 개발(dev) 환경에만 있다. 검증(stg)과 운영(prd)에는 아직 없다
  - 할 일 (조건대로): IF-ACT-005를 검증·운영 환경에 언제 올리는지 업무 파트(영업 지원 담당)에 확인한다. 우리 기능의 일정과 맞춰야 한다
  - 할 일 (조건대로): contact_date가 text로 오므로 어떤 날짜 형식으로 오는지 확인한다
- 접촉 방법 · 접촉 · 출처 IF-ACT-001 고객 접촉 이력 조회 (channel) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#19) · 근거 SRC-254a0599-084e-4a69-a966-fccbaada4e40#15, SRC-254a0599-084e-4a69-a966-fccbaada4e40#3, SRC-254a0599-084e-4a69-a966-fccbaada4e40#9, SRC-254a0599-084e-4a69-a966-fccbaada4e40#11
  - IF-ACT-001: 한 번에 90일까지
  - IF-ACT-005의 channel(접촉 방법) 필드에서 얻는다. 이 IF는 개발 중이고 dev 환경에만 있다
  - 원래 칸 act.activity.channel_cd는 CHANNEL 코드 무리의 char(1) 코드다. IF 필드의 형은 text라서 코드로 오는지 뜻으로 오는지 아직 모른다
  - 할 일 (조건대로): IF-ACT-005를 검증·운영 환경에 언제 올리는지 확인한다
  - 할 일 (조건대로): channel이 코드값으로 오는지 뜻으로 오는지 확인한다. 코드값이면 상세 패널에 보여 줄 때 CHANNEL 코드표로 바꿔야 한다
- 접촉 결과 · 접촉 · 출처 IF-ACT-002 접촉 결과 등록 (result) · 파트 MCP 조건부 · 대화에서 정함 (조건대로, 담당자, SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#19) · 근거 SRC-254a0599-084e-4a69-a966-fccbaada4e40#16, SRC-254a0599-084e-4a69-a966-fccbaada4e40#3, SRC-254a0599-084e-4a69-a966-fccbaada4e40#9, SRC-254a0599-084e-4a69-a966-fccbaada4e40#11
  - IF-ACT-002: 쓰기 IF 다
  - IF-ACT-005의 result(접촉 결과) 필드에서 얻는다. 이 IF는 개발 중이고 dev 환경에만 있다
  - IF-ACT-005는 기존 IF-ACT-001이 result_cd를 내주지 않아서 새로 만든 IF다
  - 할 일 (조건대로): IF-ACT-005를 검증·운영 환경에 언제 올리는지 확인한다
  - 할 일 (조건대로): result가 코드값으로 오는지 확인한다. 코드값이면 CONTACT_RESULT 코드표로 바꿔서 보여 준다
- 조회 기준일 · 조회 · 이 기능이 만듦
- 최근 30일 접촉 건수 · 설계사 · 계산 (접촉일, 설계사 번호, 조회 기준일)
- 마지막 접촉일 · 설계사 · 계산 (접촉일, 설계사 번호)

### 가져와 본 데이터 (업무 IF 파트 MCP, 가상)

- IF-ACT-001 고객 접촉 이력 조회: [{"activity_id": "V00000330", "customer_id": "C0000142", "agent_id": "A0016", "contact_date": "2025-02-01", "channel": "전화", "summary": "가상 내용 1"}, {"activity_id": "V00000104", "customer_id": "C0000147", "agent_id": "A0012", "contact_date": "2024-12-10", "channel": "메신저", "summary": "가상 내용 2"}] (근거 SRC-9a2d2160-708f-4d2a-b36a-fd70fde35622#9)
- IF-ACT-002 접촉 결과 등록: [{"customer_id": "C0000040", "agent_id": "A0011", "contact_date": "2026-11-10", "channel": "문자", "result": "부재"}, {"customer_id": "C0000057", "agent_id": "A0015", "contact_date": "2025-07-22", "channel": "문자", "result": "거절"}] (근거 SRC-9a2d2160-708f-4d2a-b36a-fd70fde35622#10)
- IF-AGT-001 설계사 정보 조회: [{"agent_id": "A0007", "agent_name": "가상설계사-649", "branch_id": "B-03", "grade": "일반"}, {"agent_id": "A0006", "agent_name": "가상설계사-662", "branch_id": "B-03", "grade": "명예"}] (근거 SRC-9a2d2160-708f-4d2a-b36a-fd70fde35622#11)
- IF-AGT-007 지점별 설계사 목록 조회: [{"agent_id": "A0018", "agent_name": "가상설계사-230", "branch_id": "가상 내용 1", "grade": "가", "status_cd": "가상 내용 1"}, {"agent_id": "A0010", "agent_name": "가상설계사-534", "branch_id": "가상 내용 2", "grade": "가", "status_cd": "가상 내용 2"}] (근거 SRC-9a2d2160-708f-4d2a-b36a-fd70fde35622#12)
