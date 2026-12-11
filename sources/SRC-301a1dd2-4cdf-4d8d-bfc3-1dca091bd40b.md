---
type: "Source"
id: "SRC-301a1dd2-4cdf-4d8d-bfc3-1dca091bd40b"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · FC 코칭"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 배치 에이전트"
---

과제: INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000277 · 인프라 · 환경 · infra__get_app 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "unit": "t-14c616c2"}
  받은 답: {"system": "SYS-AIAPP", "unit": "t-14c616c2", "unit_name": "FC 코칭", "env": "stg", "ok": true, "apps": [{"server": "stg-aiapp-01", "name": "FC 코칭", "status": "돎", "build": "AIAPP-W001", "version": "2de27d1b3c46", "previous": null, "since": "2026-12-11T13:55", "url": "http://127.0.0.1:5147/u/t-14c616c2", "health": {"ok": true}, "history": [{"at": "2026-12-11T13:55", "request_id": "REQ-INF-0001", "requester": "개발자", "approval_id": "SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14", "approved_by": "담당자", "caller": "배치 에이전트", "build": "AIAPP-W001", "result": "배포함"}], "repo": "INI-14c616c2-b80a-4400-88b…

#2 CALL-000278 · 시험대 · bench__run_cases 판 1 · 배치 · 답함 · 판정 허용 · 승인 번호 SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14 · 자료 기준일 2026-11-30
  넣은 값: {"unit": "t-14c616c2", "env": "stg", "command": "python tests/run_cases.py", "requester": "개발자"}
  받은 답: {"system": "SYS-AIAPP", "unit": "t-14c616c2", "env": "stg", "server": "stg-aiapp-01", "build": "AIAPP-W001", "version": "2de27d1b3c46", "commit": "2de27d1b3c4664b95359b217d2e82e9e70219321", "url": "http://127.0.0.1:5147/u/t-14c616c2", "if_base": "http://127.0.0.1:5131", "model": "http://127.0.0.1:5133/v1/chat?app=t-14c616c2", "command": "python tests/run_cases.py", "exit": 1, "tests": [{"section": "Conformance", "case": "FC가 몇 달째 기존 고객 후속 상담만 하고 새 고객 접촉이 거의 없다고 답한다. → 에이전트가 그 까닭을 먼저 묻는다. 그리고 소개 요청이나 다른 고객층 접근처럼 FC가 해 보지 않은 활동 방향을 함께 찾는다.", "passed": false, "note": "Conformance.test_stuck_asks…
