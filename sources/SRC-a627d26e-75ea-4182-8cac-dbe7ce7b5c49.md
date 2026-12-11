---
type: "Source"
id: "SRC-a627d26e-75ea-4182-8cac-dbe7ce7b5c49"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 기능적 설계 · 영업활동 관리 지원"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · 기능적 설계 에이전트"
---

과제: INI-bb420b57-5532-44d7-89a5-8115688ea0dd

기능적 설계 에이전트가 기능적 설계 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000537 · 업무 IF · biz_if__list_systems 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"detail": true}
  받은 답: {"systems": [{"id": "SYS-CRM", "name": "고객 정보 시스템", "desc": "고객의 기본 정보와 연락처", "owner": "업무 파트 · 고객 담당", "interfaces": 3, "by_status": {"운영 중": 2, "개발 중": 1}, "interface_list": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "fields": [{"name": "customer_id", "ko": "고객 번호", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name": "gender", "ko": "성별"}, {"name": "mobi…

#2 CALL-000538 · 데이터 · DB · data_db__list_tables 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {}
  받은 답: {"database": "가상생명 업무 DB", "schemas": ["act", "agt", "anl", "cmp", "cns", "con", "crm", "edu", "kms", "mkt", "msg", "nbz", "pay", "per", "pln", "prd", "rct", "uwr"], "tables": [{"id": "crm.customer", "name": "고객", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 1250000, "used_by": ["IF-CRM-001", "IF-CRM-002"], "sample_rows": 200}, {"id": "crm.customer_family", "name": "고객 가족", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 830000, "used_by": [], "sample_rows": 150}, {"id": "crm.customer_contact_pref", "name": "고객 연락 선호", "sy…

#3 CALL-000539 · 업무 IF · biz_if__list_systems 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"detail": true}
  받은 답: {"systems": [{"id": "SYS-CRM", "name": "고객 정보 시스템", "desc": "고객의 기본 정보와 연락처", "owner": "업무 파트 · 고객 담당", "interfaces": 3, "by_status": {"운영 중": 2, "개발 중": 1}, "interface_list": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "fields": [{"name": "customer_id", "ko": "고객 번호", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name": "gender", "ko": "성별"}, {"name": "mobi…

#4 CALL-000540 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "일정 날짜"}
  받은 답: {"query": "일정 날짜", "found": true, "hits": [{"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "sched_date", "field_ko": "일정 날짜", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "score": 4.0}, {"id": "IF-ACT-004", "name": "일정 등록", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "POST", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "sched_date", "field_ko": "일정 날짜", "type": "date", "pii": null, "needs": ["GRP-SALES…

#5 CALL-000541 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "마지막 접촉일"}
  받은 답: {"query": "마지막 접촉일", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "contact_date", "field_ko": "접촉일", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 3.0}, {"id": "IF-ACT-002", "name": "접촉 결과 등록", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "POST", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "contact_date", "field_ko": "접촉일", "type": "date", "pii": null, "needs": ["GR…

#6 CALL-000542 · 업무 IF · biz_if__get_interface 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-003"}
  받은 답: {"interface": {"id": "IF-ACT-003", "system": "SYS-ACT", "name": "설계사 일정 조회", "method": "GET", "path": "/schedules?agent_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "tables": ["act.schedule"], "fields": [{"name": "schedule_id", "ko": "일정 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "sched_date", "ko": "일정 날짜", "type": "date", "aliases": ["약속 날짜", "일정"]}, {"name": "sched_time", "ko": "일정 시각", "type": "text", "aliases": ["약속 시각"]…

#7 CALL-000543 · 업무 IF · biz_if__get_interface 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…

#8 CALL-000544 · 업무 IF · biz_if__get_interface 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-002"}
  받은 답: {"interface": {"id": "IF-CRM-002", "system": "SYS-CRM", "name": "고객 목록 조회 (조건)", "method": "GET", "path": "/crm/customers?agent_id=&birth_month=&region=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["한 번에 500건까지", "개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "tables": ["crm.customer"], "fields": [{"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "customer_name", "ko": "고객 이름", "type": "name", "pii": "이름"}, {"name": "birth_date", "ko": "생년월일", "type": "date", "pii": "생년월일", "aliases": ["생일"]}, {"name": "agent_id", "ko": "담당 설계사 번호",…

#9 CALL-000545 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-SALES-SUP", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-SALES-SUP", "decision": "있음", "checks": [{"group": "GRP-SALES-SUP", "name": "영업 지원 권한", "decision": "있음"}], "notes": []}

#10 CALL-000546 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-PII", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-PII", "decision": "있음", "checks": [{"group": "GRP-PII", "name": "개인정보 취급 승인", "decision": "있음"}], "notes": []}

#11 CALL-000547 · 업무 IF · biz_if__get_interface 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-005"}
  받은 답: {"interface": {"id": "IF-ACT-005", "system": "SYS-ACT", "name": "설계사별 고객 접촉 이력 조회", "method": "GET", "path": "/act/005", "status": "개발 중", "envs": ["dev", "stg"], "needs": ["GRP-SALES-SUP"], "conditions": ["IF 신설 요청으로 만든 IF 다. IF 반영으로 개발 · 검증 환경에 있다", "만든 까닭: IF-ACT-001 은 고객 번호로만 조회되고 접촉 결과(result_cd)를 내주지 않는다. 그래서 설계사별 최근 한 달 접촉 건수 · 마지막 접촉일 · 결과별 집계를 내기 어렵다"], "tables": ["act.activity"], "fields": [{"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "text"}, {"name": "channel", "ko": "접촉 방법",…

#12 CALL-000548 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "설계사 번호"}
  받은 답: {"query": "설계사 번호", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "설계사 번호", "type": "id", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 4.0}, {"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "설계사 번호", "type": "id", "pii": null, "needs": ["GRP-SALES…

#13 CALL-000549 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "일정 시각"}
  받은 답: {"query": "일정 시각", "found": true, "hits": [{"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "sched_time", "field_ko": "일정 시각", "type": "text", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "score": 4.0}, {"id": "IF-ACT-004", "name": "일정 등록", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "POST", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "sched_time", "field_ko": "일정 시각", "type": "text", "pii": null, "needs": ["GRP-SALES…

#14 CALL-000550 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "일정 종류"}
  받은 답: {"query": "일정 종류", "found": true, "hits": [{"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "kind", "field_ko": "일정 종류", "type": "code", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "score": 4.0}, {"id": "IF-ACT-004", "name": "일정 등록", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "POST", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "kind", "field_ko": "일정 종류", "type": "code", "pii": null, "needs": ["GRP-SALES-SUP"], "con…

#15 CALL-000551 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 번호"}
  받은 답: {"query": "고객 번호", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_id", "field_ko": "고객 번호", "type": "id", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 4.0}, {"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_id", "field_ko": "고객 번호", "type": "id", "pii": null, "needs": ["GRP-SA…

#16 CALL-000552 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 이름"}
  받은 답: {"query": "고객 이름", "found": true, "hits": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_name", "field_ko": "고객 이름", "type": "name", "pii": "이름", "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "score": 4.0}, {"id": "IF-CRM-002", "name": "고객 목록 조회 (조건)", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_name", "field_ko": "고객 이름", "type": "…

#17 CALL-000553 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001", "n": 2, "seed": "INI-bb420b57-5532-44d7-89a5-8115688ea0dd"}
  받은 답: {"interface": "IF-ACT-001", "name": "고객 접촉 이력 조회", "method": "GET", "status": "운영 중", "rows": [{"activity_id": "V00000190", "customer_id": "C0000071", "agent_id": "A0002", "contact_date": "2025-01-14", "channel": "문자", "summary": "가상 내용 1"}, {"activity_id": "V00000357", "customer_id": "C0000046", "agent_id": "A0017", "contact_date": "2024-07-15", "channel": "메신저", "summary": "가상 내용 2"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#18 CALL-000554 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-003", "n": 2, "seed": "INI-bb420b57-5532-44d7-89a5-8115688ea0dd"}
  받은 답: {"interface": "IF-ACT-003", "name": "설계사 일정 조회", "method": "GET", "status": "운영 중", "rows": [{"schedule_id": "X000946", "agent_id": "A0008", "customer_id": "C0000149", "sched_date": "2025-08-19", "sched_time": "가상 내용 1", "kind": "교육", "remind": "N"}, {"schedule_id": "X000233", "agent_id": "A0014", "customer_id": "C0000110", "sched_date": "2026-12-12", "sched_time": "가상 내용 2", "kind": "지점 회의", "remind": "Y"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#19 CALL-000555 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-001", "n": 2, "seed": "INI-bb420b57-5532-44d7-89a5-8115688ea0dd"}
  받은 답: {"interface": "IF-CRM-001", "name": "고객 기본 정보 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000024", "customer_name": "가상고객-604", "birth_date": "1965-02-20", "gender": "여", "mobile": "010-****-4551", "region": "부산", "agent_id": "A0019"}, {"customer_id": "C0000152", "customer_name": "가상고객-166", "birth_date": "1998-08-18", "gender": "여", "mobile": "010-****-7770", "region": "인천", "agent_id": "A0016"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}
