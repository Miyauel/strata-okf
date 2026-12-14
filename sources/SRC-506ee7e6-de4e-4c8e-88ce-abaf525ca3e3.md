---
type: "Source"
id: "SRC-506ee7e6-de4e-4c8e-88ce-abaf525ca3e3"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 요건 · 활동관리"
received: "2026-12-14"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · Strata (담당자와의 대화)"
---

과제: INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371

Strata (담당자와의 대화)가 요건 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000671 · 업무 IF · biz_if__search_interfaces 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "오늘 일정"}
  받은 답: {"query": "오늘 일정", "found": true, "hits": [{"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "sched_date", "field_ko": "일정 날짜", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "score": 3.0}]}

#2 CALL-000672 · 업무 IF · biz_if__search_interfaces 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 접촉 이력"}
  받은 답: {"query": "고객 접촉 이력", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "", "field_ko": "", "type": "", "pii": false, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 2.9, "match": "IF 이름", "fields": ["접촉 번호", "고객 번호", "설계사 번호", "접촉일", "접촉 방법", "접촉 내용 요약"]}, {"id": "IF-ACT-005", "name": "설계사별 고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "개발 중", "envs": ["dev", "stg"], "added": {"added_…

#3 CALL-000673 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-003"}
  받은 답: {"interface": {"id": "IF-ACT-003", "system": "SYS-ACT", "name": "설계사 일정 조회", "method": "GET", "path": "/schedules?agent_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "tables": ["act.schedule"], "fields": [{"name": "schedule_id", "ko": "일정 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "sched_date", "ko": "일정 날짜", "type": "date", "aliases": ["약속 날짜", "일정"]}, {"name": "sched_time", "ko": "일정 시각", "type": "text", "aliases": ["약속 시각"]…

#4 CALL-000674 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…
