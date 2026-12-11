---
type: "Source"
id: "SRC-e3f293d0-e5dd-4dcf-b617-2109c1ebfe27"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · FC 코칭"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 배치 에이전트"
---

과제: INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000324 · 인프라 · 환경 · infra__get_deploy_target 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"kind": "", "uses": ["SYS-ACT", "SYS-AGT"]}
  받은 답: {"system": "SYS-AIAPP", "name": "AI 업무 앱", "kind": "", "why": "새로 만드는 화면 · 에이전트 · API · 배치는 업무 시스템의 WAS 에 얹지 않고 AI 업무 앱 자리에 올린다. 업무 시스템은 IF 로만 부르고, 업무 시스템의 판과 따로 올리고 내린다", "envs": [{"env": "dev", "name": "개발", "deploy": "언제든 (자동 배포)", "servers": [{"server": "dev-aiapp-01", "url": "http://127.0.0.1:5126"}]}, {"env": "stg", "name": "검증", "deploy": "평일 09:00~18:00, 개발 리더 승인", "window": {"days": ["월", "화", "수", "목", "금"], "from": "09:00", "to": "18:00"}, "servers": [{"server": "stg-aiapp-01", "url": "http://127.0.0.1:5147"}]}, {"env": "prd", "name": "운영", "deploy": "화 · 목 22:00~24:00, 변경 승인(CAB) …

#2 CALL-000325 · 업무 IF · biz_if__release_interface 판 1 · 배치 · 답함 · 판정 허용 · 승인 번호 SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-AGT-007", "env": "stg", "reason": "FC 코칭: 인터뷰에서 승인해 만든 IF-AGT-007 를 검증 배포 전에 옮긴다 (커밋 fd01a6d8a6da)", "requester": "개발자"}
  받은 답: {"request_id": "REQ-IF-0017", "kind": "IF 반영", "detail": {"if": "IF-AGT-007", "env": "stg"}, "reason": "FC 코칭: 인터뷰에서 승인해 만든 IF-AGT-007 를 검증 배포 전에 옮긴다 (커밋 fd01a6d8a6da)", "requester": "개발자", "received_at": "2026-12-11T14:24:19", "status": "이미 있음", "note": "이미 검증 환경에 있다", "interface": "IF-AGT-007", "env": "stg"}
