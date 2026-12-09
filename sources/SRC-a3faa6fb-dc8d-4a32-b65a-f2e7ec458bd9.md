---
type: "Source"
id: "SRC-a3faa6fb-dc8d-4a32-b65a-f2e7ec458bd9"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 요건 · 접촉 활동 지원"
received: "2026-12-09"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · Strata (담당자와의 대화)"
---

과제: INI-2e7d0c35-e4e3-4e49-a79b-95a9fbc99102

Strata (담당자와의 대화)가 요건 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000087 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "마케팅 수신 동의 만료일"}
  받은 답: {"query": "마케팅 수신 동의 만료일", "found": true, "hits": [{"id": "IF-CNS-001", "name": "마케팅 수신 동의 조회", "system": "SYS-CNS", "system_name": "동의 관리 시스템", "method": "GET", "status": "운영 중", "envs": ["stg", "prd"], "field": "expires_at", "field_ko": "동의 만료일", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["동의 관리 시스템에는 개발 환경이 없어 검증 환경부터 부를 수 있다"], "score": 3.0}]}

#2 CALL-000088 · 데이터 · DB · data_db__search_columns 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "마케팅 수신 동의 만료일"}
  받은 답: {"query": "마케팅 수신 동의 만료일", "found": true, "hits": [{"table": "cns.consent", "table_name": "마케팅 수신 동의", "column": "expires_dt", "column_ko": "동의 만료일", "type": "date", "pii": null, "code": null, "envs": ["stg", "prd"], "status": "운영 중", "used_by": ["IF-CNS-001"], "table_has_if": true, "score": 3.0}]}

#3 CALL-000089 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CNS-001"}
  받은 답: {"interface": {"id": "IF-CNS-001", "system": "SYS-CNS", "name": "마케팅 수신 동의 조회", "method": "GET", "path": "/consents/{customer_id}", "status": "운영 중", "envs": ["stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["동의 관리 시스템에는 개발 환경이 없어 검증 환경부터 부를 수 있다"], "tables": ["cns.consent"], "fields": [{"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "marketing_agree", "ko": "마케팅 수신 동의", "type": "bool", "aliases": ["수신 동의", "광고 동의", "동의 여부", "마케팅 동의"]}, {"name": "channels", "ko": "동의 채널", "type": "code", "values": ["문자", "전화", "이메일"], "aliases": ["수신 채널"]}, {"name": "agreed_at", "ko": …
