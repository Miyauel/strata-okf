---
type: "Source"
id: "SRC-cbf2e9e7-d21b-4cce-99e9-8ffddde25ad4"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · 설계사·지점 역량 분석"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · 배치 에이전트"
---

과제: INI-4ae7b01d-8e45-4915-845d-2b843b60830b

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000507 · 인프라 · 환경 · infra__get_app 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "unit": "learning"}
  받은 답: {"system": "SYS-AIAPP", "unit": "learning", "unit_name": "교육·지식", "env": "stg", "ok": true, "apps": [{"server": "stg-aiapp-01", "name": "교육·지식", "status": "돎", "build": "AIAPP-W004", "version": "82ad699d95df", "previous": "AIAPP-W003", "since": "2026-12-11T15:55", "url": "http://127.0.0.1:5247/u/learning", "health": {"ok": true}, "history": [{"at": "2026-12-11T15:46", "request_id": "REQ-INF-0003", "requester": "개발자", "approval_id": "SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#11", "approved_by": "담당자", "caller": "배치 에이전트", "build": "AIAPP-W003", "result": "배포함"}, {"at": "2026-12-11T15:55", "requ…

#2 CALL-000508 · 시험대 · bench__run_cases 판 1 · 배치 · 오류 · 판정 허용 · 승인 번호 SRC-d0a6274c-5b30-41d6-9dc7-6b4b5984593f#11
  넣은 값: {"unit": "learning", "env": "stg", "command": "python run_tests.py", "requester": "개발자"}
  받은 답: Error executing tool run_cases: 판정 사례를 돌리지 못했다: 시험이 시간 안에 끝나지 않았다

#3 CALL-000509 · 인프라 · 환경 · infra__call_app 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "path": "/", "unit": "learning"}
  받은 답: {"system": "SYS-AIAPP", "unit": "learning", "env": "stg", "url": "http://127.0.0.1:5247/u/learning/", "status": 200, "type": "html", "title": "설계사·지점 역량 분석 · 가상생명", "size": 3341, "html": "<!doctype html>\n<html lang=\"ko\">\n<head>\n <meta charset=\"utf-8\">\n <meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">\n <title>설계사·지점 역량 분석 · 가상생명</title>\n <link rel=\"stylesheet\" href=\"/_ui/gasang.css\">\n <style>.lay{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr);gap:16px;align-items:start}@media (max-width:900px){.lay{grid-template-columns:1fr}}</style>\n</he…
