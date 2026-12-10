---
type: "Source"
id: "SRC-aedc2c4e-ac85-4df9-8f85-7174a80b08dd"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 기능적 설계 · 고객 정보 분석"
received: "2026-12-10"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 기능적 설계 에이전트"
---

과제: INI-4589d11a-9622-484e-b335-b1f23f07930b

기능적 설계 에이전트가 기능적 설계 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000014 · 업무 IF · biz_if__list_systems 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"detail": true}
  받은 답: {"systems": [{"id": "SYS-CRM", "name": "고객 정보 시스템", "desc": "고객의 기본 정보와 연락처", "owner": "업무 파트 · 고객 담당", "interfaces": 3, "by_status": {"운영 중": 2, "개발 중": 1}, "interface_list": [{"id": "IF-CRM-001", "name": "고객 기본 정보 조회", "system": "SYS-CRM", "system_name": "고객 정보 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "fields": [{"name": "customer_id", "ko": "고객 번호", "aliases": ["고객 ID", "고객"]}, {"name": "customer_name", "ko": "고객 이름", "aliases": ["고객명", "이름"]}, {"name": "birth_date", "ko": "생년월일", "aliases": ["생일", "출생일", "나이"]}, {"name": "gender", "ko": "성별"}, {"name": "mobi…

#2 CALL-000015 · 데이터 · DB · data_db__list_tables 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {}
  받은 답: {"database": "가상생명 업무 DB", "schemas": ["act", "agt", "anl", "cmp", "cns", "con", "crm", "edu", "kms", "mkt", "msg", "per", "pln", "prd", "uwr"], "tables": [{"id": "crm.customer", "name": "고객", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 1250000, "used_by": ["IF-CRM-001", "IF-CRM-002"], "sample_rows": 200}, {"id": "crm.customer_family", "name": "고객 가족", "system": "SYS-CRM", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 830000, "used_by": [], "sample_rows": 150}, {"id": "crm.customer_contact_pref", "name": "고객 연락 선호", "system": "SYS-CRM", "en…

#3 CALL-000016 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "연락일"}
  받은 답: {"query": "연락일", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "contact_date", "field_ko": "접촉일", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 4.0}]}

#4 CALL-000017 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "캠페인 대상 리스트"}
  받은 답: {"query": "캠페인 대상 리스트", "found": false, "near": [], "note": "맞는 필드가 없다. 데이터 · DB 파트에 표가 있는지 물어볼 수 있다 (표는 있어도 IF 가 없을 수 있다)."}

#5 CALL-000018 · 업무 IF · biz_if__search_interfaces 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "대상 고객 수"}
  받은 답: {"query": "대상 고객 수", "found": true, "hits": [{"id": "IF-MKT-001", "name": "캠페인 목록 조회", "system": "SYS-MKT", "system_name": "캠페인 관리 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "target_count", "field_ko": "대상 고객 수", "type": "number", "pii": null, "needs": ["GRP-INTRA"], "conditions": ["캠페인 만들기 · 바꾸기는 화면에서만 한다 (쓰는 IF 가 없다)"], "score": 4.0}]}

#6 CALL-000019 · 데이터 · DB · data_db__search_columns 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "캠페인 대상 리스트"}
  받은 답: {"query": "캠페인 대상 리스트", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#7 CALL-000020 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-SALES-SUP", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-SALES-SUP", "decision": "있음", "checks": [{"group": "GRP-SALES-SUP", "name": "영업 지원 권한", "decision": "있음"}], "notes": []}

#8 CALL-000021 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-INTRA", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-INTRA", "decision": "있음", "checks": [{"group": "GRP-INTRA", "name": "사내 누구나", "decision": "있음"}], "notes": []}

#9 CALL-000022 · 데이터 · DB · data_db__search_columns 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "캠페인 대상 고객"}
  받은 답: {"query": "캠페인 대상 고객", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#10 CALL-000023 · AS-IS 자산 · asis__search_assets 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "캠페인 대상"}
  받은 답: {"query": "캠페인 대상", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "ANLM010", "name": "가입 예측 모형 학습 코드", "why": "모형을 만든 분석 업체가 가져가 넘겨받지 못했다 (점수만 분석 마트에 남는다)"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치, ANLM010 가입 예측 모형 학습 코드). 나오지 않았다고 「없다」고 단정하지 않는다"]}

#11 CALL-000024 · 업무 IF · biz_if__get_interface 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…

#12 CALL-000025 · 업무 IF · biz_if__get_interface 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-MKT-001"}
  받은 답: {"interface": {"id": "IF-MKT-001", "system": "SYS-MKT", "name": "캠페인 목록 조회", "method": "GET", "path": "/mkt/campaigns?status=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-INTRA"], "conditions": ["캠페인 만들기 · 바꾸기는 화면에서만 한다 (쓰는 IF 가 없다)"], "tables": ["mkt.campaign"], "fields": [{"name": "campaign_id", "ko": "캠페인 번호", "type": "id", "aliases": ["캠페인"]}, {"name": "campaign_name", "ko": "캠페인 이름", "type": "text"}, {"name": "purpose", "ko": "캠페인 목적", "type": "code", "values": ["재가입", "추가 가입", "유지", "휴면 깨우기"]}, {"name": "status", "ko": "캠페인 상태", "type": "code", "values": ["계획", "진행 …

#13 CALL-000026 · 데이터 · DB · data_db__list_tables 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"schema": "mkt"}
  받은 답: {"database": "가상생명 업무 DB", "schemas": ["act", "agt", "anl", "cmp", "cns", "con", "crm", "edu", "kms", "mkt", "msg", "per", "pln", "prd", "uwr"], "tables": [{"id": "mkt.campaign", "name": "캠페인", "system": "SYS-MKT", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 140, "used_by": ["IF-MKT-001"], "sample_rows": 6}, {"id": "mkt.campaign_target", "name": "캠페인 대상", "system": "SYS-MKT", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 380000, "used_by": ["IF-MKT-002", "IF-MKT-003"], "sample_rows": 300}, {"id": "mkt.campaign_result", "name": "캠페인 반응", "system": "SYS-MKT", "en…

#14 CALL-000027 · 업무 IF · biz_if__get_interface 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-MKT-002"}
  받은 답: {"interface": {"id": "IF-MKT-002", "system": "SYS-MKT", "name": "캠페인 대상 등록", "method": "POST", "path": "/mkt/targets", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-MKT"], "conditions": ["쓰기 IF 다", "수신 동의를 이 IF 가 보지 않는다. 부르는 쪽이 동의 관리(IF-CNS-001)로 먼저 걸러야 한다"], "tables": ["mkt.campaign_target"], "fields": [{"name": "campaign_id", "ko": "캠페인 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "channel", "ko": "캠페인 접촉 채널", "type": "code", "values": ["전화", "문자", "방문", "메신저"]}], "system_name": "캠페인 관리 시스템", "system_owner": "업무 파트 · 마케팅 담당"}, "endpoin…

#15 CALL-000028 · 업무 IF · biz_if__get_interface 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-MKT-003"}
  받은 답: {"interface": {"id": "IF-MKT-003", "system": "SYS-MKT", "name": "캠페인 대상 조회", "method": "GET", "path": "/mkt/targets?campaign_id=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-MKT"], "conditions": ["한 번에 500건까지"], "tables": ["mkt.campaign_target"], "fields": [{"name": "campaign_id", "ko": "캠페인 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "channel", "ko": "캠페인 접촉 채널", "type": "code", "values": ["전화", "문자", "방문", "메신저"]}, {"name": "picked_by", "ko": "대상 고른 방법", "type": "code", "values": ["규칙", "손으로", "분석 마트"], "aliases": ["타겟 선정 방법"]}], "…

#16 CALL-000029 · 인프라 · 환경 · infra__check_access 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"subject": "개발 에이전트", "resource": "GRP-MKT", "env": "dev"}
  받은 답: {"subject": "개발 에이전트", "kind": "에이전트", "env": "dev", "resource": "GRP-MKT", "decision": "신청 필요", "checks": [{"group": "GRP-MKT", "name": "캠페인 운영 권한", "decision": "신청 필요", "approver": "마케팅 팀장", "lead_days": 2, "requires": [], "notes": []}], "notes": []}

#17 CALL-000030 · AS-IS 자산 · asis__search_assets 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "캠페인 대상 리스트"}
  받은 답: {"query": "캠페인 대상 리스트", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "ANLM010", "name": "가입 예측 모형 학습 코드", "why": "모형을 만든 분석 업체가 가져가 넘겨받지 못했다 (점수만 분석 마트에 남는다)"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치, ANLM010 가입 예측 모형 학습 코드). 나오지 않았다고 「없다」고 단정하지 않는다"]}

#18 CALL-000031 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001", "n": 2, "seed": "INI-4589d11a-9622-484e-b335-b1f23f07930b"}
  받은 답: {"interface": "IF-ACT-001", "name": "고객 접촉 이력 조회", "method": "GET", "status": "운영 중", "rows": [{"activity_id": "V00000176", "customer_id": "C0000133", "agent_id": "A0007", "contact_date": "2026-01-01", "channel": "메신저", "summary": "가상 내용 1"}, {"activity_id": "V00000333", "customer_id": "C0000194", "agent_id": "A0017", "contact_date": "2024-06-17", "channel": "방문", "summary": "가상 내용 2"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#19 CALL-000032 · 업무 IF · biz_if__sample_call 판 1 · 기능적 설계 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-CRM-001", "n": 2, "seed": "INI-4589d11a-9622-484e-b335-b1f23f07930b"}
  받은 답: {"interface": "IF-CRM-001", "name": "고객 기본 정보 조회", "method": "GET", "status": "운영 중", "rows": [{"customer_id": "C0000178", "customer_name": "가상고객-567", "birth_date": "1991-07-21", "gender": "여", "mobile": "010-****-2991", "region": "대구", "agent_id": "A0008"}, {"customer_id": "C0000022", "customer_name": "가상고객-990", "birth_date": "1973-09-03", "gender": "여", "mobile": "010-****-0863", "region": "대구", "agent_id": "A0003"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}
