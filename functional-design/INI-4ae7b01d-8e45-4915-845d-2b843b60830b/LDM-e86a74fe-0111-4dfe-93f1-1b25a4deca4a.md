---
type: "Logical Data Model"
id: "LDM-e86a74fe-0111-4dfe-93f1-1b25a4deca4a"
terms: []
status: "작성 중"
version: 1
---

## 엔티티와 관계

- 지점: 조회할 지점
- 설계사: 설계사 번호, 설계사 이름, 소속 지점, 재직 상태, 최근 한 달 접촉 건수, 마지막 접촉일
- 접촉: 고객 접촉 결과 기록, 접촉일, 접촉 방법, 접촉 결과
- 조회: 화면 연 날, 집계 기간

## 항목

- 조회할 지점 · 지점 · 화면에서 사람이 넣음
- 설계사 번호 · 설계사 · 출처 IF-ACT-001 고객 접촉 이력 조회 (agent_id) · 파트 MCP 조건부 · 인터뷰에서 정할 데이터 (담당자가 정하면 다시 설계) · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#3, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#10, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#12
  - IF-ACT-001: 한 번에 90일까지
  - 설계사 쪽 번호는 IF-AGT-007(지점별 설계사 목록 조회)과 IF-AGT-001이 agent_id(설계사 번호)로 내준다. 둘 다 운영 중이고 dev · stg · prd에 모두 있다
  - 접촉 기록 쪽 agent_id를 내주는 IF-ACT-005(설계사별 고객 접촉 이력 조회)는 아직 개발 중이라 dev에서만 부를 수 있다
- 설계사 이름 · 설계사 · 출처 IF-AGT-001 설계사 정보 조회 (agent_name) · 파트 MCP 조건부 · 인터뷰에서 정할 데이터 (담당자가 정하면 다시 설계) · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#4, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#13
  - IF-AGT-001(설계사 정보 조회): 운영 중, 개발 · 검증 · 운영에 모두 있다
  - IF-AGT-007이 agent_name(설계사 이름)을 내준다. 운영 중이고 dev · stg · prd에 모두 있다
  - agent_name은 개인정보(이름)라서 IF-AGT-007을 부르려면 GRP-SALES-SUP와 GRP-PII(개인정보 취급 승인)가 모두 필요하다
- 소속 지점 · 설계사 · 출처 IF-AGT-001 설계사 정보 조회 (branch_id) · 파트 MCP 가능 · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#5, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#12, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#13
- 재직 상태 · 설계사 · 출처 IF-AGT-007 지점별 설계사 목록 조회 (status_cd) · 파트 MCP 조건부 · 인터뷰에서 정할 데이터 (담당자가 정하면 다시 설계) · 근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#6, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#11, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#13, SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#16
  - IF-AGT-007: IF 신설 요청으로 만든 IF 다. IF 반영으로 개발 · 검증 · 운영 환경에 있다
  - IF-AGT-007: 만든 까닭: IF-AGT-001은 agent_id로 한 명씩만 조회하므로, 지점장 소속 FC 전원을 소속 지점(branch_id)으로 한꺼번에 고를 수 없다
  - 재직 상태를 내주는 IF는 IF-AGT-007의 status_cd 하나뿐이다. 운영 중이고 dev · stg · prd에 모두 있다
- 고객 접촉 결과 기록 · 접촉 · 이 기능이 쌓는 기록
- 접촉일 · 접촉 · 이 기능이 쌓는 기록
- 접촉 방법 · 접촉 · 이 기능이 쌓는 기록
- 접촉 결과 · 접촉 · 이 기능이 쌓는 기록
- 화면 연 날 · 조회 · 이 기능이 만듦
- 집계 기간 · 조회 · 계산 (화면 연 날)
- 최근 한 달 접촉 건수 · 설계사 · 계산 (접촉일, 집계 기간, 설계사 번호)
- 마지막 접촉일 · 설계사 · 계산 (접촉일, 설계사 번호)

### 가져와 본 데이터 (업무 IF 파트 MCP, 가상)

- IF-ACT-001 고객 접촉 이력 조회: [{"activity_id": "V00000330", "customer_id": "C0000142", "agent_id": "A0016", "contact_date": "2025-02-01", "channel": "전화", "summary": "가상 내용 1"}, {"activity_id": "V00000104", "customer_id": "C0000147", "agent_id": "A0012", "contact_date": "2024-12-10", "channel": "메신저", "summary": "가상 내용 2"}] (근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#19)
- IF-AGT-001 설계사 정보 조회: [{"agent_id": "A0007", "agent_name": "가상설계사-649", "branch_id": "B-03", "grade": "일반"}, {"agent_id": "A0006", "agent_name": "가상설계사-662", "branch_id": "B-03", "grade": "명예"}] (근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#20)
- IF-AGT-007 지점별 설계사 목록 조회: [{"agent_id": "A0018", "agent_name": "가상설계사-230", "branch_id": "가상 내용 1", "grade": "가", "status_cd": "가상 내용 1"}, {"agent_id": "A0010", "agent_name": "가상설계사-534", "branch_id": "가상 내용 2", "grade": "가", "status_cd": "가상 내용 2"}] (근거 SRC-3fb3c0da-6908-4c5a-9b2c-a4ca64427851#21)
