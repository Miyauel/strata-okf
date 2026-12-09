---
type: "Source"
id: "SRC-558f41c7-88ee-4eba-8818-fcdbb8b7da07"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 기능적 설계 · 고객 정보 분석"
received: "2026-12-09"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 기능적 설계 에이전트"
---

과제: INI-4589d11a-9622-484e-b335-b1f23f07930b

기능적 설계 에이전트가 기능적 설계 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000111 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "생년월일"}
  받은 답: {"query": "생년월일", "found": true, "hits": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "birth_date", "field_ko": "생년월일", "type": "date", "pii": "생년월일", "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "score": 4.0}, {"id": "IF-CRM-002", "name": "고객 목록 조회 (조건)", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "birth_date", "field_ko": "생년월일", "type": "date", …

#2 CALL-000112 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "캠페인 대상 리스트"}
  받은 답: {"query": "캠페인 대상 리스트", "found": false, "near": [], "note": "맞는 필드가 없다. 데이터 · DB 파트에 표가 있는지 물어볼 수 있다 (표는 있어도 IF 가 없을 수 있다)."}

#3 CALL-000113 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "뽑힌 인원수"}
  받은 답: {"query": "뽑힌 인원수", "found": false, "near": [], "note": "맞는 필드가 없다. 데이터 · DB 파트에 표가 있는지 물어볼 수 있다 (표는 있어도 IF 가 없을 수 있다)."}

#4 CALL-000114 · 데이터 · DB · data_db__search_columns 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "캠페인 대상 리스트"}
  받은 답: {"query": "캠페인 대상 리스트", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#5 CALL-000115 · 데이터 · DB · data_db__search_columns 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "뽑힌 인원수"}
  받은 답: {"query": "뽑힌 인원수", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#6 CALL-000116 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-PII", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-PII", "decision": "있음", "checks": [{"group": "GRP-PII", "name": "개인정보 취급 승인", "decision": "있음"}], "notes": []}

#7 CALL-000117 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-SALES-SUP", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-SALES-SUP", "decision": "있음", "checks": [{"group": "GRP-SALES-SUP", "name": "영업 지원 권한", "decision": "있음"}], "notes": []}

#8 CALL-000118 · AS-IS 자산 · asis__search_assets 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "캠페인"}
  받은 답: {"query": "캠페인", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치). 나오지 않았다고 「없다」고 단정하지 않는다"]}

#9 CALL-000119 · AS-IS 자산 · asis__search_assets 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "대상 추출"}
  받은 답: {"query": "대상 추출", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치). 나오지 않았다고 「없다」고 단정하지 않는다"]}

#10 CALL-000120 · 데이터 · DB · data_db__search_columns 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "캠페인"}
  받은 답: {"query": "캠페인", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#11 CALL-000121 · 업무 IF · biz_if__get_interface 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-002"}
  받은 답: {"interface": {"id": "IF-CRM-002", "system": "SYS-CRM", "name": "고객 목록 조회 (조건)", "method": "GET", "path": "/crm/customers?agent_id=&birth_month=&region=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP", "GRP-PII"], "conditions": ["한 번에 500건까지", "개인정보가 들어 있어 개인정보 취급 승인이 있어야 한다"], "tables": ["crm.customer"], "fields": [{"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "customer_name", "ko": "고객 이름", "type": "name", "pii": "이름"}, {"name": "birth_date", "ko": "생년월일", "type": "date", "pii": "생년월일", "aliases": ["생일"]}, {"name": "agent_id", "ko": "담당 설계사 번호",…

#12 CALL-000122 · AS-IS 자산 · asis__search_assets 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "캠페인 대상 리스트"}
  받은 답: {"query": "캠페인 대상 리스트", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치). 나오지 않았다고 「없다」고 단정하지 않는다"]}

#13 CALL-000123 · AS-IS 자산 · asis__search_assets 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "뽑힌 인원수"}
  받은 답: {"query": "뽑힌 인원수", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치). 나오지 않았다고 「없다」고 단정하지 않는다"]}

#14 CALL-000124 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001", "n": 2, "seed": "INI-4589d11a-9622-484e-b335-b1f23f07930b"}
  받은 답: {"interface": "IF-ACT-001", "name": "고객 접촉 이력 조회", "method": "GET", "status": "운영 중", "rows": [{"activity_id": "V00000176", "customer_id": "C0000133", "agent_id": "A0007", "contact_date": "2026-01-01", "channel": "메신저", "summary": "가상 내용 1"}, {"activity_id": "V00000333", "customer_id": "C0000194", "agent_id": "A0017", "contact_date": "2024-06-17", "channel": "방문", "summary": "가상 내용 2"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#15 CALL-000125 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-001", "n": 2, "seed": "INI-4589d11a-9622-484e-b335-b1f23f07930b"}
  받은 답: {"interface": "IF-CRM-001", "name": "고객 기본 정보 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000178", "customer_name": "가상고객-567", "birth_date": "1991-07-21", "gender": "여", "mobile": "010-****-2991", "region": "대구", "agent_id": "A0008"}, {"customer_id": "C0000022", "customer_name": "가상고객-990", "birth_date": "1973-09-03", "gender": "여", "mobile": "010-****-0863", "region": "대구", "agent_id": "A0003"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}
