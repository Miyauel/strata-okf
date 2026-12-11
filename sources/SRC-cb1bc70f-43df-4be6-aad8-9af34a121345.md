---
type: "Source"
id: "SRC-cb1bc70f-43df-4be6-aad8-9af34a121345"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 요건 · 영업활동 관리 지원"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · Strata (담당자와의 대화)"
---

과제: INI-bb420b57-5532-44d7-89a5-8115688ea0dd

Strata (담당자와의 대화)가 요건 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000512 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "설계사 일정"}
  받은 답: {"query": "설계사 일정", "found": true, "hits": [{"id": "IF-ACT-003", "name": "설계사 일정 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "sched_date", "field_ko": "일정 날짜", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "score": 2.9}]}

#2 CALL-000513 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객별 마지막 접촉 기록"}
  받은 답: {"query": "고객별 마지막 접촉 기록", "found": false, "near": [], "note": "맞는 필드가 없다. 데이터 · DB 파트에 표가 있는지 물어볼 수 있다 (표는 있어도 IF 가 없을 수 있다)."}

#3 CALL-000514 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-003"}
  받은 답: {"interface": {"id": "IF-ACT-003", "system": "SYS-ACT", "name": "설계사 일정 조회", "method": "GET", "path": "/schedules?agent_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 31일까지"], "tables": ["act.schedule"], "fields": [{"name": "schedule_id", "ko": "일정 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "sched_date", "ko": "일정 날짜", "type": "date", "aliases": ["약속 날짜", "일정"]}, {"name": "sched_time", "ko": "일정 시각", "type": "text", "aliases": ["약속 시각"]…

#4 CALL-000515 · 데이터 · DB · data_db__search_columns 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객별 마지막 접촉 기록"}
  받은 답: {"query": "고객별 마지막 접촉 기록", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#5 CALL-000516 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "접촉 이력"}
  받은 답: {"query": "접촉 이력", "found": false, "near": [], "note": "맞는 필드가 없다. 데이터 · DB 파트에 표가 있는지 물어볼 수 있다 (표는 있어도 IF 가 없을 수 있다)."}

#6 CALL-000517 · 데이터 · DB · data_db__list_tables 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"schema": "act"}
  받은 답: {"database": "가상생명 업무 DB", "schemas": ["act", "agt", "anl", "cmp", "cns", "con", "crm", "edu", "kms", "mkt", "msg", "nbz", "pay", "per", "pln", "prd", "rct", "uwr"], "tables": [{"id": "act.activity", "name": "고객 접촉 이력", "system": "SYS-ACT", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 15600000, "used_by": ["IF-ACT-001", "IF-ACT-002"], "sample_rows": 400}, {"id": "act.schedule", "name": "설계사 일정", "system": "SYS-ACT", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 2300000, "used_by": ["IF-ACT-003", "IF-ACT-004"], "sample_rows": 200}, {"id": "act.daily_report", "nam…

#7 CALL-000518 · 데이터 · DB · data_db__search_columns 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "접촉 일자"}
  받은 답: {"query": "접촉 일자", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#8 CALL-000519 · AS-IS 자산 · asis__search_assets 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "접촉"}
  받은 답: {"query": "접촉", "found": true, "hits": [{"kind": "프로그램", "id": "ACTO120", "name": "접촉 결과 등록 서비스", "system": "SYS-ACT", "score": 1.5, "lines_with_keyword": 2}, {"kind": "명세", "id": "SPEC-PORTAL", "name": "영업 포털 화면 안내서 (시스템 사용법 · 메뉴)", "program": "", "score": 0.0, "lines_with_keyword": 1}], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "PAYB010", "name": "보험료 입금 반영 배치", "why": "수납 시스템을 맡은 회사가 아직 넘겨주지 않았다"}, {"id": "NBZB400", "name": "해피콜 결과 모으기 배치", "why": "해피콜을 맡은 …

#9 CALL-000520 · 데이터 · DB · data_db__describe_table 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"table": "act.activity"}
  받은 답: {"table": {"id": "act.activity", "name": "고객 접촉 이력", "system": "SYS-ACT", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 15600000, "refresh": "실시간", "used_by": ["IF-ACT-001", "IF-ACT-002"], "rows_stg": 400, "columns": [{"name": "activity_id", "ko": "접촉 번호", "type": "varchar(9)", "key": true}, {"name": "customer_id", "ko": "고객 번호", "type": "varchar(8)"}, {"name": "agent_id", "ko": "설계사 번호", "type": "varchar(5)"}, {"name": "contact_dt", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "방문일"]}, {"name": "channel_cd", "ko": "접촉 방법", "type": "char(1)", "code": "CHANNEL", "al…

#10 CALL-000521 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…

#11 CALL-000522 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-002"}
  받은 답: {"interface": {"id": "IF-ACT-002", "system": "SYS-ACT", "name": "접촉 결과 등록", "method": "POST", "path": "/activities", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["쓰기 IF 다"], "tables": ["act.activity"], "fields": [{"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date"}, {"name": "channel", "ko": "접촉 방법", "type": "code", "values": ["전화", "문자", "방문", "메신저"]}, {"name": "result", "ko": "접촉 결과", "type": "code", "values": ["통화함", "부재", "거절", "다음에"], "…

#12 CALL-000523 · 업무 IF · biz_if__about 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {}
  받은 답: {"part": "biz_if", "name": "업무 IF", "gist": "계약·고객 API", "owner": "업무 파트", "tools": [{"name": "about", "title": "파트 안내", "behavior": "읽기"}, {"name": "list_systems", "title": "시스템 목록", "behavior": "읽기"}, {"name": "search_interfaces", "title": "데이터로 IF 찾기", "behavior": "읽기"}, {"name": "get_interface", "title": "IF 하나 보기", "behavior": "읽기"}, {"name": "sample_call", "title": "IF 불러 보기", "behavior": "읽기"}, {"name": "register_interface", "title": "IF 신설 요청", "behavior": "쓰기"}, {"name": "release_interface", "title": "IF 반영 요청", "behavior": "쓰기"}]}

#13 CALL-000524 · AS-IS 자산 · asis__search_assets 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "고객별 마지막 접촉 기록"}
  받은 답: {"query": "고객별 마지막 접촉 기록", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "PAYB010", "name": "보험료 입금 반영 배치", "why": "수납 시스템을 맡은 회사가 아직 넘겨주지 않았다"}, {"id": "NBZB400", "name": "해피콜 결과 모으기 배치", "why": "해피콜을 맡은 바깥 업체의 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "ANLM010", "name": "가입 예측 모형 학습 코드", "why": "모형을 만든 분석 업체가 가져가 넘겨받지 못했다 (점수만 분석 마트에 남는다)"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치, PAYB010 보험료 입금 반영 배치, NBZB40…
