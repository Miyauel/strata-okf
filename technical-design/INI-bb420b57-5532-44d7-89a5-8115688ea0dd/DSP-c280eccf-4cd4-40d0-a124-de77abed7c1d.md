---
type: "Data Spec"
id: "DSP-c280eccf-4cd4-40d0-a124-de77abed7c1d"
based_on:
- "LDM-c67bcaae-bd5b-4151-a44e-9dc211f5ebff@5"
- "KS-b6ba82b4-d5e2-4555-a7d8-8e8f128d7221@5"
standard:
- "STD-70b80b5a-1196-489a-9720-bd2557fb8ddb@1"
status: "확정"
---

## 저장

- 저장하지 않는다. 마지막 접촉일 · 경과 일수 · 연락 못 한 고객 여부 · 연락 기록 없음 표시는 부를 때마다 셈한다.
- 기록: IF 실패, Gateway 차단, 뺀 고객 건수. 고객 이름 같은 개인정보 값은 남기지 않는다.

## 접근

- 설계사 일정: IF-ACT-003 설계사 일정 조회 · GET · 필드 sched_date · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#1, SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#3, SRC-cb1bc70f-43df-4be6-aad8-9af34a121345#6, SRC-93f60038-0612-4a02-a690-dff9bda497da#1, SRC-93f60038-0612-4a02-a690-dff9bda497da#2
- 설계사 번호: IF-ACT-001 고객 접촉 이력 조회 · GET · 필드 agent_id · 조건 한 번에 90일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#12, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#3, SRC-93f60038-0612-4a02-a690-dff9bda497da#3, SRC-93f60038-0612-4a02-a690-dff9bda497da#4
- 일정 날짜: IF-ACT-003 설계사 일정 조회 · GET · 필드 sched_date · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#4, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-93f60038-0612-4a02-a690-dff9bda497da#1, SRC-93f60038-0612-4a02-a690-dff9bda497da#2
- 일정 시각: IF-ACT-003 설계사 일정 조회 · GET · 필드 sched_time · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#13, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-93f60038-0612-4a02-a690-dff9bda497da#1, SRC-93f60038-0612-4a02-a690-dff9bda497da#2
- 일정 종류: IF-ACT-003 설계사 일정 조회 · GET · 필드 kind · 조건 한 번에 31일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#14, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-93f60038-0612-4a02-a690-dff9bda497da#1, SRC-93f60038-0612-4a02-a690-dff9bda497da#2
- 고객 번호: IF-ACT-001 고객 접촉 이력 조회 · GET · 필드 customer_id · 조건 한 번에 90일까지 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#15, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#6, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#7, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#8, SRC-93f60038-0612-4a02-a690-dff9bda497da#3, SRC-93f60038-0612-4a02-a690-dff9bda497da#4
- 고객 이름: IF-CRM-001 고객 기본 정보 조회 · GET · 필드 customer_name · 조건 개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다 · 파트 MCP 조건부 · 개발 환경 가능 · 근거 SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#16, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#8, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#10, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#9, SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49#3, SRC-93f60038-0612-4a02-a690-dff9bda497da#5, SRC-93f60038-0612-4a02-a690-dff9bda497da#6, SRC-93f60038-0612-4a02-a690-dff9bda497da#7

## Context, Memory

- 로그인 세션의 agent_id (받는 방법 미결)
- 오늘 날짜 (서버 기준, YYYY-MM-DD)
- IF-ACT-003: sched_date, sched_time(text), kind(방문 상담 · 전화 약속 · 교육 · 지점 회의), customer_id, agent_id
- IF-CRM-001: customer_name, agent_id (나머지 필드는 버림)
- 지난 일정 조회 기간 (미결, 31일 단위로 나눔)
- 쓰지 않는다. 요청마다 새로 셈한다. 지난 화면이나 다른 설계사 결과를 기억하지 않는다.
