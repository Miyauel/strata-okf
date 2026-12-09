---
type: "Source"
id: "SRC-abdb86c0-afb7-4dad-93a0-076c4413d64a"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 기능적 설계 · 접촉 활동 지원"
received: "2026-12-09"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · 기능적 설계 에이전트"
---

과제: INI-2e7d0c35-e4e3-4e49-a79b-95a9fbc99102

기능적 설계 에이전트가 기능적 설계 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000082 · 업무 IF · biz_if__list_systems 판 2 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"detail": true}
  받은 답: {"systems": [{"id": "SYS-CRM", "name": "고객 정보 시스템", "desc": "고객의 기본 정보와 연락처", "owner": "업무 파트 · 고객 담당", "interfaces": 3, "by_status": {"운영 중": 2, "개발 중": 1}, "interface_list": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "fields": [{"name": "customer_id", "ko": "고객 번호", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name": "gender", "ko": "성별"}, {"name": "mobi…

#2 CALL-000083 · 데이터 · DB · data_db__list_tables 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {}
  받은 답: {"database": "가상생명 업무 DB", "schemas": ["act", "agt", "anl", "cmp", "cns", "con", "crm", "edu", "kms", "mkt", "msg", "per", "pln", "prd", "uwr"], "tables": [{"id": "crm.customer", "name": "고객", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 1250000, "used_by": ["IF-CRM-001", "IF-CRM-002"], "sample_rows": 200}, {"id": "crm.customer_family", "name": "고객 가족", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 830000, "used_by": [], "sample_rows": 150}, {"id": "crm.customer_contact_pref", "name": "고객 연락 선호", "system": "SYS-CRM", "en…

#3 CALL-000084 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001", "n": 2, "seed": "INI-2e7d0c35-e4e3-4e49-a79b-95a9fbc99102"}
  받은 답: {"interface": "IF-ACT-001", "name": "고객 접촉 이력 조회", "method": "GET", "status": "운영 중", "rows": [{"activity_id": "V00000211", "customer_id": "C0000135", "agent_id": "A0019", "contact_date": "2025-05-06", "channel": "전화", "summary": "가상 내용 1"}, {"activity_id": "V00000257", "customer_id": "C0000131", "agent_id": "A0019", "contact_date": "2026-08-11", "channel": "전화", "summary": "가상 내용 2"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#4 CALL-000085 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CNS-001", "n": 2, "seed": "INI-2e7d0c35-e4e3-4e49-a79b-95a9fbc99102"}
  받은 답: {"interface": "IF-CNS-001", "name": "마케팅 수신 동의 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000149", "marketing_agree": "N", "channels": "문자", "agreed_at": "2026-01-24", "expires_at": "2027-03-20"}, {"customer_id": "C0000169", "marketing_agree": "N", "channels": "문자", "agreed_at": "2024-04-03", "expires_at": "2027-01-19"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#5 CALL-000086 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-001", "n": 2, "seed": "INI-2e7d0c35-e4e3-4e49-a79b-95a9fbc99102"}
  받은 답: {"interface": "IF-CRM-001", "name": "고객 기본 정보 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000172", "customer_name": "가상고객-549", "birth_date": "1995-08-13", "gender": "여", "mobile": "010-****-0568", "region": "서울", "agent_id": "A0002"}, {"customer_id": "C0000035", "customer_name": "가상고객-411", "birth_date": "1961-07-24", "gender": "여", "mobile": "010-****-9447", "region": "광주", "agent_id": "A0007"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}
