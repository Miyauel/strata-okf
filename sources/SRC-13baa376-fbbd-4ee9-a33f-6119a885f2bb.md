---
type: "Source"
id: "SRC-13baa376-fbbd-4ee9-a33f-6119a885f2bb"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 개발 · FC 코칭"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 개발 에이전트"
---

과제: INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e

개발 에이전트가 개발 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000259 · 업무 IF · biz_if__sample_call 판 1 · 개발 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001", "n": 2, "seed": "INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e"}
  받은 답: {"interface": "IF-ACT-001", "name": "고객 접촉 이력 조회", "method": "GET", "status": "운영 중", "rows": [{"activity_id": "V00000053", "customer_id": "C0000087", "agent_id": "A0001", "contact_date": "2025-04-01", "channel": "문자", "summary": "가상 내용 1"}, {"activity_id": "V00000186", "customer_id": "C0000005", "agent_id": "A0002", "contact_date": "2024-03-25", "channel": "방문", "summary": "가상 내용 2"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#2 CALL-000260 · 업무 IF · biz_if__sample_call 판 1 · 개발 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-AGT-001", "n": 2, "seed": "INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e"}
  받은 답: {"interface": "IF-AGT-001", "name": "설계사 정보 조회", "method": "GET", "status": "운영 중", "rows": [{"agent_id": "A0005", "agent_name": "가상설계사-208", "branch_id": "B-02", "grade": "우수"}, {"agent_id": "A0019", "agent_name": "가상설계사-137", "branch_id": "B-02", "grade": "우수"}], "notes": ["가상 데이터다. 실제 고객 · 설계사가 아니다."]}

#3 CALL-000261 · 업무 IF · biz_if__sample_call 판 1 · 개발 · 오류 · 판정 허용
  넣은 값: {"if_id": "IF-AGT-007", "n": 2, "seed": "INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e"}
  받은 답: Error executing tool sample_call: 없는 IF: 'IF-AGT-007'. 가까운 것: IF-AGT-006, IF-AGT-005, IF-AGT-004

#4 CALL-000262 · 인프라 · 환경 · infra__list_environments 판 4 · 개발 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {}
  받은 답: {"environments": [{"id": "dev", "name": "개발", "zone": "개발망", "data": "개발용 가상 데이터", "who": "개발자, 개발 에이전트, 설계 에이전트", "deploy": "언제든 (자동 배포)", "notes": ["동의 관리 시스템(SYS-CNS)은 개발 환경이 없다"], "servers": 6, "ai": {"url": "http://127.0.0.1:5113/v1/chat", "how": "POST {system: 지시, messages: [{role: user | assistant, content: 글}], max_tokens} → {text, model, live, usage}. 키 없이 부른다 (관문이 쥔다). 배포된 앱은 cfg[\"model\"] 로 이 주소를 받는다. live 가 false 면 흉내 모델이 답한 것"}, "workspace": {"server": "dev-app-01", "path": "D:\\workspace\\동양\\05_검토_인터뷰에이전트\\strata\\partmcp\\var\\world\\dev\\work", "repos": ["INI-14c616c2-b80a-4…

#5 CALL-000263 · 업무 IF · biz_if__get_interface 판 2 · 개발 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-ACT-001"}
  받은 답: {"interface": {"id": "IF-ACT-001", "system": "SYS-ACT", "name": "고객 접촉 이력 조회", "method": "GET", "path": "/activities?customer_id=&from=&to=", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": ["한 번에 90일까지"], "tables": ["act.activity"], "fields": [{"name": "activity_id", "ko": "접촉 번호", "type": "id"}, {"name": "customer_id", "ko": "고객 번호", "type": "id"}, {"name": "agent_id", "ko": "설계사 번호", "type": "id"}, {"name": "contact_date", "ko": "접촉일", "type": "date", "aliases": ["최근 접촉일", "연락일", "마지막 연락", "방문일"]}, {"name": "channel", "ko": "접촉 방법", "type": "code"…

#6 CALL-000264 · 업무 IF · biz_if__get_interface 판 2 · 개발 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-AGT-001"}
  받은 답: {"interface": {"id": "IF-AGT-001", "system": "SYS-AGT", "name": "설계사 정보 조회", "method": "GET", "path": "/agents/{agent_id}", "status": "운영 중", "envs": ["dev", "stg", "prd"], "needs": ["GRP-SALES-SUP"], "conditions": [], "tables": ["agt.agent"], "fields": [{"name": "agent_id", "ko": "설계사 번호", "type": "id", "aliases": ["설계사"]}, {"name": "agent_name", "ko": "설계사 이름", "type": "name", "pii": "이름"}, {"name": "branch_id", "ko": "소속 지점", "type": "code", "values": ["B-01", "B-02", "B-03"], "aliases": ["지점"]}, {"name": "grade", "ko": "설계사 등급", "type": "code", "values": ["일반", "우수", "명예"]}], "system_name…

#7 CALL-000265 · 업무 IF · biz_if__get_interface 판 2 · 개발 · 오류 · 판정 허용
  넣은 값: {"if_id": "IF-AGT-007"}
  받은 답: Error executing tool get_interface: 없는 IF: 'IF-AGT-007'. 가까운 것: IF-AGT-006, IF-AGT-005, IF-AGT-004
