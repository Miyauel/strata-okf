---
type: "Source"
id: "SRC-ada74fd5-42af-4b49-929a-4bb2e2ffa55e"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 기능적 설계 · 활동관리"
received: "2026-12-14"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · 기능적 설계 에이전트"
---

과제: INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371

기능적 설계 에이전트가 기능적 설계 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000678 · 업무 IF · biz_if__list_systems 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"detail": true}
  받은 답: {"systems": [{"id": "SYS-CRM", "name": "고객 정보 시스템", "desc": "고객의 기본 정보와 연락처", "owner": "업무 파트 · 고객 담당", "interfaces": 3, "by_status": {"운영 중": 2, "개발 중": 1}, "interface_list": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "fields": [{"name": "customer_id", "ko": "고객 번호", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name": "gender", "ko": "성별"}, {"name": "mobi…

#2 CALL-000679 · 데이터 · DB · data_db__list_tables 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {}
  받은 답: {"database": "가상생명 업무 DB", "schemas": ["act", "agt", "anl", "cmp", "cns", "con", "crm", "edu", "kms", "mkt", "msg", "nbz", "pay", "per", "pln", "prd", "rct", "uwr"], "tables": [{"id": "crm.customer", "name": "고객", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 1250000, "used_by": ["IF-CRM-001", "IF-CRM-002"], "sample_rows": 200}, {"id": "crm.customer_family", "name": "고객 가족", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 830000, "used_by": [], "sample_rows": 150}, {"id": "crm.customer_contact_pref", "name": "고객 연락 선호", "sy…

#3 CALL-000680 · 업무 IF · biz_if__list_systems 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"detail": true}
  받은 답: {"systems": [{"id": "SYS-CRM", "name": "고객 정보 시스템", "desc": "고객의 기본 정보와 연락처", "owner": "업무 파트 · 고객 담당", "interfaces": 3, "by_status": {"운영 중": 2, "개발 중": 1}, "interface_list": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "fields": [{"name": "customer_id", "ko": "고객 번호", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name": "gender", "ko": "성별"}, {"name": "mobi…

#4 CALL-000681 · 업무 IF · biz_if__search_interfaces 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "설계사 번호"}
  받은 답: {"query": "설계사 번호", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "설계사 번호", "type": "id", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 4.0}, {"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "설계사 번호", "type": "id", "pii": null, "needs": ["GRP-SALES…

#5 CALL-000682 · 업무 IF · biz_if__search_interfaces 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "담당 설계사 번호"}
  받은 답: {"query": "담당 설계사 번호", "found": true, "hits": [{"id": "IF-ANL-001", "name": "가입 예측 점수 조회", "system": "SYS-ANL", "system_name": "고객 분석 마트", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "담당 설계사 번호", "type": "id", "pii": null, "needs": ["GRP-SALES-SUP", "GRP-ANL"], "conditions": ["월 한 번(매월 3일) 전월 말 기준으로 만든 점수라 실시간이 아니다", "한 번에 500건까지", "점수를 왜 그렇게 냈는지는 주지 않는다 (모형이 남기지 않는다)"], "score": 4.0}, {"id": "IF-ANL-004", "name": "고객 이벤트 목록 조회", "system": "SYS-ANL", "system_name": "고객 분석 마트", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd…

#6 CALL-000683 · 업무 IF · biz_if__search_interfaces 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 이름"}
  받은 답: {"query": "고객 이름", "found": true, "hits": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_name", "field_ko": "고객 이름", "type": "name", "pii": "이름", "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "score": 4.0}, {"id": "IF-CRM-002", "name": "고객 목록 조회 (조건)", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_name", "field_ko": "고객 이름", "type": "…

#7 CALL-000684 · 업무 IF · biz_if__search_interfaces 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "마지막 연락일"}
  받은 답: {"query": "마지막 연락일", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "contact_date", "field_ko": "접촉일", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 3.0}]}

#8 CALL-000685 · 업무 IF · biz_if__search_interfaces 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 번호"}
  받은 답: {"query": "고객 번호", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_id", "field_ko": "고객 번호", "type": "id", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 4.0}, {"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "customer_id", "field_ko": "고객 번호", "type": "id", "pii": null, "needs": ["GRP-SA…

#9 CALL-000686 · 업무 IF · biz_if__get_interface 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…

#10 CALL-000687 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-SALES-SUP", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-SALES-SUP", "decision": "있음", "checks": [{"group": "GRP-SALES-SUP", "name": "영업 지원 권한", "decision": "있음"}], "notes": []}

#11 CALL-000688 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-PII", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-PII", "decision": "있음", "checks": [{"group": "GRP-PII", "name": "개인정보 취급 승인", "decision": "있음"}], "notes": []}

#12 CALL-000689 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001", "n": 2, "seed": "INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371"}
  받은 답: {"interface": "IF-ACT-001", "name": "고객 접촉 이력 조회", "method": "GET", "status": "운영 중", "rows": [{"activity_id": "V00000210", "customer_id": "C0000007", "agent_id": "A0014", "contact_date": "2025-08-27", "channel": "문자", "summary": "가상 내용 1"}, {"activity_id": "V00000004", "customer_id": "C0000082", "agent_id": "A0010", "contact_date": "2024-09-13", "channel": "전화", "summary": "가상 내용 2"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#13 CALL-000690 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-003", "n": 2, "seed": "INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371"}
  받은 답: {"interface": "IF-ACT-003", "name": "설계사 일정 조회", "method": "GET", "status": "운영 중", "rows": [{"schedule_id": "X000854", "agent_id": "A0004", "customer_id": "C0000159", "sched_date": "2026-05-15", "sched_time": "가상 내용 1", "kind": "전화 약속", "remind": "N"}, {"schedule_id": "X000095", "agent_id": "A0005", "customer_id": "C0000056", "sched_date": "2026-12-27", "sched_time": "가상 내용 2", "kind": "지점 회의", "remind": "Y"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#14 CALL-000691 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ANL-001", "n": 2, "seed": "INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371"}
  받은 답: {"interface": "IF-ANL-001", "name": "가입 예측 점수 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000050", "base_ym": "가상 내용 1", "join_score": 12, "priority_band": "낮음", "need_type": "자녀 교육", "rejoin_score": 5, "agent_id": "A0013"}, {"customer_id": "C0000135", "base_ym": "가상 내용 2", "join_score": 14, "priority_band": "낮음", "need_type": "목돈 마련", "rejoin_score": 8, "agent_id": "A0004"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#15 CALL-000692 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-001", "n": 2, "seed": "INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371"}
  받은 답: {"interface": "IF-CRM-001", "name": "고객 기본 정보 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000133", "customer_name": "가상고객-853", "birth_date": "1978-02-23", "gender": "여", "mobile": "010-****-9525", "region": "경기", "agent_id": "A0019"}, {"customer_id": "C0000046", "customer_name": "가상고객-187", "birth_date": "1979-07-03", "gender": "여", "mobile": "010-****-3309", "region": "대구", "agent_id": "A0005"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}
