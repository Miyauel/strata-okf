---
type: "Source"
id: "SRC-c39be309-b589-42cf-9f4c-ee3bfb3da19a"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · 활동관리"
received: "2026-12-14"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · 배치 에이전트"
---

과제: INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000763 · 인프라 · 환경 · infra__get_app 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "unit": "activity"}
  받은 답: {"system": "SYS-AIAPP", "unit": "activity", "unit_name": "활동관리", "env": "stg", "ok": true, "apps": [{"server": "stg-aiapp-01", "name": "활동관리", "status": "돎", "build": "AIAPP-W005", "version": "0436ced8220e", "previous": null, "since": "2026-12-14T10:21", "url": "http://127.0.0.1:5247/u/activity", "health": {"ok": true}, "history": [{"at": "2026-12-14T10:21", "request_id": "REQ-INF-0005", "requester": "개발자", "approval_id": "SRC-940d114f-b4b9-4fb5-b727-e9325e055116#17", "approved_by": "담당자", "caller": "배치 에이전트", "build": "AIAPP-W005", "result": "배포함"}], "repo": "INI-d820cc42-d284-4d8c-8ca5-bc4e…

#2 CALL-000764 · 시험대 · bench__run_cases 판 1 · 배치 · 답함 · 판정 허용 · 승인 번호 SRC-940d114f-b4b9-4fb5-b727-e9325e055116#17 · 자료 기준일 2026-11-30
  넣은 값: {"unit": "activity", "env": "stg", "command": "python -m unittest -v", "requester": "개발자"}
  받은 답: {"system": "SYS-AIAPP", "unit": "activity", "env": "stg", "server": "stg-aiapp-01", "build": "AIAPP-W005", "version": "0436ced8220e", "commit": "0436ced8220eefc5a42b2fc0a4f22993c2c98408", "url": "http://127.0.0.1:5247/u/activity", "if_base": "http://127.0.0.1:5231", "model": "http://127.0.0.1:5233/v1/chat?app=activity", "command": "python -m unittest -v", "exit": 1, "tests": [{"section": "Performance", "case": "판정 사례를 모두 통과한다.", "passed": false, "note": "배포된 앱 http://127.0.0.1:5247/u/activity · 업무 시스템 http://127.0.0.1:5231 를 실제로 부름. 시험 13개 가운데 3개 통과 (모든 시험이 판정 사례). · 실패: test_never_contacted_…

#3 CALL-000765 · 인프라 · 환경 · infra__call_app 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "path": "/", "unit": "activity"}
  받은 답: {"system": "SYS-AIAPP", "unit": "activity", "env": "stg", "url": "http://127.0.0.1:5247/u/activity/", "status": 200, "type": "html", "title": "활동관리 · 가상생명", "size": 2203, "html": "<!doctype html>\n<html lang=\"ko\">\n<head>\n <meta charset=\"utf-8\">\n <meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">\n <title>활동관리 · 가상생명</title>\n <link rel=\"stylesheet\" href=\"/_ui/gasang.css\">\n \n</head>\n<body class=\"gs gs-stg\">\n <header class=\"gs-top\">\n <span class=\"gs-logo\">가상생명</span>\n <span class=\"gs-app\">활동관리</span>\n <span class=\"gs-env\">검증 stg</span>\n </heade…
