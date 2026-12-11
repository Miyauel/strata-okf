---
type: "Source"
id: "SRC-2bfd054e-3107-4ae3-9dac-12cca4de343e"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 요건 · 설계사·지점 역량 분석"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · Strata (담당자와의 대화)"
---

과제: INI-4ae7b01d-8e45-4915-845d-2b843b60830b

Strata (담당자와의 대화)가 요건 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000345 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "설계사별 고객 접촉 기록"}
  받은 답: {"query": "설계사별 고객 접촉 기록", "found": false, "near": [], "note": "맞는 필드가 없다. 데이터 · DB 파트에 표가 있는지 물어볼 수 있다 (표는 있어도 IF 가 없을 수 있다)."}

#2 CALL-000346 · 데이터 · DB · data_db__search_columns 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "고객 접촉 기록"}
  받은 답: {"query": "고객 접촉 기록", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#3 CALL-000347 · 업무 IF · biz_if__search_interfaces 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "접촉일"}
  받은 답: {"query": "접촉일", "found": true, "hits": [{"id": "IF-ACT-001", "name": "고객 접촉 이력 조회", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "GET", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "contact_date", "field_ko": "접촉일", "type": "date", "pii": null, "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "score": 4.0}, {"id": "IF-ACT-002", "name": "접촉 결과 등록", "system": "SYS-ACT", "system_name": "영업 활동 이력 시스템", "method": "POST", "status": "운영 중", "envs": ["dev", "stg", "prd"], "field": "contact_date", "field_ko": "접촉일", "type": "date", "pii": null, "needs": ["GRP-SA…

#4 CALL-000348 · 데이터 · DB · data_db__search_columns 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "상담 이력"}
  받은 답: {"query": "상담 이력", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#5 CALL-000349 · AS-IS 자산 · asis__search_assets 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "접촉"}
  받은 답: {"query": "접촉", "found": true, "hits": [{"kind": "프로그램", "id": "ACTO120", "name": "접촉 결과 등록 서비스", "system": "SYS-ACT", "score": 1.5, "lines_with_keyword": 2}, {"kind": "명세", "id": "SPEC-PORTAL", "name": "영업 포털 화면 안내서 (시스템 사용법 · 메뉴)", "program": "", "score": 0.0, "lines_with_keyword": 1}], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "PAYB010", "name": "보험료 입금 반영 배치", "why": "수납 시스템을 맡은 회사가 아직 넘겨주지 않았다"}, {"id": "NBZB400", "name": "해피콜 결과 모으기 배치", "why": "해피콜을 맡은 …

#6 CALL-000350 · 업무 IF · biz_if__get_interface 판 2 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…

#7 CALL-000351 · 데이터 · DB · data_db__describe_table 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"table": "act.activity"}
  받은 답: {"table": {"id": "act.activity", "name": "고객 접촉 이력", "system": "SYS-ACT", "envs": ["dev", "stg", "prd"], "status": "운영 중", "rows_prd": 15600000, "refresh": "실시간", "used_by": ["IF-ACT-001", "IF-ACT-002"], "rows_stg": 400, "columns": [{"name": "activity_id", "ko": "접촉 번호", "type": "varchar(9)", "key": true}, {"name": "customer_id", "ko": "고객 번호", "type": "varchar(8)"}, {"name": "agent_id", "ko": "설계사 번호", "type": "varchar(5)"}, {"name": "contact_dt", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "방문일"]}, {"name": "channel_cd", "ko": "접촉 방법", "type": "char(1)", "code": "CHANNEL", "al…

#8 CALL-000352 · 데이터 · DB · data_db__search_columns 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"data_name": "설계사별 고객 접촉 기록"}
  받은 답: {"query": "설계사별 고객 접촉 기록", "found": false, "near": [], "note": "맞는 칸이 없다. 업무 DB 에 없는 데이터일 수 있다."}

#9 CALL-000353 · AS-IS 자산 · asis__search_assets 판 1 · 요건 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"keyword": "설계사별 고객 접촉 기록"}
  받은 답: {"query": "설계사별 고객 접촉 기록", "found": false, "hits": [], "not_received": [{"id": "CRMB010", "name": "고객 정보 동기화 배치", "why": "넘겨줄 회사와 아직 맞추는 중"}, {"id": "AGTB020", "name": "설계사 정보 받기 배치", "why": "인사 시스템 쪽 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "PAYB010", "name": "보험료 입금 반영 배치", "why": "수납 시스템을 맡은 회사가 아직 넘겨주지 않았다"}, {"id": "NBZB400", "name": "해피콜 결과 모으기 배치", "why": "해피콜을 맡은 바깥 업체의 프로그램이라 넘겨받을지 정하지 않았다"}, {"id": "ANLM010", "name": "가입 예측 모형 학습 코드", "why": "모형을 만든 분석 업체가 가져가 넘겨받지 못했다 (점수만 분석 마트에 남는다)"}], "notes": ["아직 넘겨받지 못한 프로그램이 있다 (CRMB010 고객 정보 동기화 배치, AGTB020 설계사 정보 받기 배치, PAYB010 보험료 입금 반영 배치, NBZB40…
