---
type: "Source"
id: "SRC-3f5921c4-7cf8-409a-bb1c-2bea8ef14b5f"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 요건 · 접촉 활동 지원"
received: "2026-12-09"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · Strata (담당자와의 대화)"
---

과제: INI-2e7d0c35-e4e3-4e49-a79b-95a9fbc99102

Strata (담당자와의 대화)가 요건 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000054 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 생일"}
  받은 답: {"query": "고객 생일", "found": true, "hits": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "birth_date", "field_ko": "생년월일", "type": "date", "pii": "생년월일", "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "score": 3.0}, {"id": "IF-CRM-002", "name": "고객 목록 조회 (조건)", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "birth_date", "field_ko": "생년월일", "type": "date",…

#2 CALL-000055 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객별 담당 설계사"}
  받은 답: {"query": "고객별 담당 설계사", "found": true, "hits": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "담당 설계사 번호", "type": "id", "pii": null, "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "score": 3.12}, {"id": "IF-AGT-001", "name": "설계사 정보 조회", "system": "SYS-AGT", "system_name": "영업 조직 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "agent_id", "field_ko": "설계사 번호", "type": "id", …

#3 CALL-000056 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-002"}
  받은 답: {"interface": {"id": "IF-CRM-002", "system": "SYS-CRM", "name": "고객 목록 조회 (조건)", "method": "GET", "path": "/crm/customers?agent_id=&birth_month=&region=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["한 번에 500건까지", "개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "tables": ["crm.customer"], "fields": [{"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "customer_name", "ko": "고객 이름", "type": "name", "pii": "이름"}, {"name": "birth_date", "ko": "생년월일", "type": "date", "pii": "생년월일", "aliases": ["생일"]}, {"name": "agent_id", "ko": "담당 설계사 번호",…

#4 CALL-000057 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-001"}
  받은 답: {"interface": {"id": "IF-CRM-001", "system": "SYS-CRM", "name": "고객 기본 정보 조회", "method": "GET", "path": "/crm/customers/{customer_id}", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "tables": ["crm.customer"], "fields": [{"name": "customer_id", "ko": "고객 번호", "type": "id", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "type": "name", "pii": "이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "type": "date", "pii": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name…
