---
type: "Data Spec"
id: "DSP-c280eccf-4cd4-40d0-a124-de77abed7c1d"
based_on:
- "LDM-c67bcaae-bd5b-4151-a44e-9dc211f5ebff@6"
- "KS-b6ba82b4-d5e2-4555-a7d8-8e8f128d7221@6"
standard:
- "STD-70b80b5a-1196-489a-9720-bd2557fb8ddb@1"
status: "확정"
---

## 저장

- 이 기능은 업무 데이터를 따로 저장하지 않습니다. 결과는 요청마다 새로 셈합니다.
- IF 오류와 걸러 낸 줄에 대한 운영 기록만 남깁니다. 개인정보는 넣지 않습니다.
- 미결: 되돌아볼 기간 N 일(31일을 넘으면 나눠 부름)
- 미결: '30일이 지난'의 경계(지난 날수가 30 초과인지 30 이상인지)
- 미결: 교육과 지점 회의 일정을 접촉으로 셀지와 화면에 어떻게 보여 줄지
- 미결: sched_time 값의 꼴 샘플 확인
- 미결: 세션과 agent_id 를 잇는 방식
- 미결: 고객 이름을 화면에 보여 주는 것에 대한 개인정보 담당 확인
- 미결: 500건을 넘는 담당 고객이 있는 설계사가 있는지 확인

## 접근

- 설계사 번호: IF-ACT-001 고객 접촉 이력 조회 · GET · 필드 agent_id · 조건 한 번에 90일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#12, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#3, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#1, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#2
- 설계사 일정: IF-ACT-003 설계사 일정 조회 · GET · 필드 sched_date · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#1, SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#3, SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#6, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#3, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#4
- 일정 날짜: IF-ACT-003 설계사 일정 조회 · GET · 필드 sched_date · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#4, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#3, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#4
- 일정 시각: IF-ACT-003 설계사 일정 조회 · GET · 필드 sched_time · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#13, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#3, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#4
- 일정 종류: IF-ACT-003 설계사 일정 조회 · GET · 필드 kind · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#14, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#3, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#4
- 고객 번호: IF-ACT-001 고객 접촉 이력 조회 · GET · 필드 customer_id · 조건 한 번에 90일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#15, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#7, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#8, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#1, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#2
- 고객 이름: IF-CRM-001 고객 기본 정보 조회 · GET · 필드 customer_name · 조건 개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#16, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#8, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#10, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#3, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#5, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#6, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#7
- 고객 목록: IF-CRM-001 고객 기본 정보 조회 · GET · 필드 customer_id · 조건 개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-78506e27-ca36-41a0-a05c-f30377455c6b#1, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#2, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#3, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#4, SRC-78506e27-ca36-41a0-a05c-f30377455c6b#5, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#5, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#6, SRC-88c04532-4477-44a5-8744-3c74d97a3bd6#7

## Context, Memory

- 세션의 설계사 번호
- 오늘 날짜(YYYY-MM-DD)
- 되돌아볼 기간 N 일
- 오늘 일정 줄(시각, 고객번호, 일정 종류)
- 담당 고객별 지난 고객 일정
- 담당 고객 번호와 이름
- 세션 사이에 기억을 두지 않습니다. 고객 정보와 일정을 다음 요청까지 들고 있지 않습니다.
