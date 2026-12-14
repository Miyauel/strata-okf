---
type: "Source"
id: "SRC-bd3d831a-4cc8-4a1a-9be1-916f4fb2d7f3"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · 활동관리"
received: "2026-12-14"
from: "MCP 관리 서버 http://127.0.0.1:5200/mcp · 배치 에이전트"
---

과제: INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000794 · 인프라 · 환경 · infra__get_deploy_target 판 2 · 배치 · 답함 · 판정 허용 · 자료 기준일 2026-11-30
  넣은 값: {"kind": "", "uses": ["SYS-CRM", "SYS-ACT", "SYS-ANL"]}
  받은 답: {"system": "SYS-AIAPP", "name": "AI 업무 앱", "kind": "", "why": "새로 만드는 화면 · 에이전트 · API · 배치는 업무 시스템의 WAS 에 얹지 않고 AI 업무 앱 자리에 올린다. 업무 시스템은 IF 로만 부르고, 업무 시스템의 판과 따로 올리고 내린다", "envs": [{"env": "dev", "name": "개발", "deploy": "언제든 (자동 배포)", "servers": [{"server": "dev-aiapp-01", "url": "http://127.0.0.1:5226"}]}, {"env": "stg", "name": "검증", "deploy": "평일 09:00~18:00, 개발 리더 승인", "window": {"days": ["월", "화", "수", "목", "금"], "from": "09:00", "to": "18:00"}, "servers": [{"server": "stg-aiapp-01", "url": "http://127.0.0.1:5247"}]}, {"env": "prd", "name": "운영", "deploy": "화 · 목 22:00~24:00, 변경 승인(CAB) …

#2 CALL-000795 · 인프라 · 환경 · infra__request_deploy 판 4 · 배치 · 답함 · 판정 허용 · 승인 번호 SRC-940d114f-b4b9-4fb5-b727-e9325e055116#17 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "artifact": "work:INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371@5b5199ff6600", "reason": "활동관리: 개발 시험 합격 (커밋 5b5199ff6600), 검증에서 판정 사례를 돌린다 (담당자가 인터뷰에서 승인한 계획 SRC-940d114f-b4b9-4fb5-b727-e9325e055116#17)", "requester": "개발자", "unit": "activity", "unit_name": "활동관리"}
  받은 답: {"request_id": "REQ-INF-0006", "kind": "배포", "detail": {"system": "SYS-AIAPP", "env": "stg", "artifact": "AIAPP-W006", "unit": "activity"}, "reason": "활동관리: 개발 시험 합격 (커밋 5b5199ff6600), 검증에서 판정 사례를 돌린다 (담당자가 인터뷰에서 승인한 계획 SRC-940d114f-b4b9-4fb5-b727-e9325e055116#17)", "requester": "개발자", "received_at": "2026-12-14T10:30:24", "status": "배포함", "note": "빌드를 받아 띄우고 건강 확인까지 마쳤다 (가상 인프라). AIAPP-W006 의 알릴 것: 가상 CI: 개발 서버 dev-app-01 작업 자리의 INI-d820cc42-d284-4d8c-8ca5-bc4ee5d60371 커밋 5b5199ff6600", "env": "stg", "system": "SYS-AIAPP", "unit": "activity", "unit_name": "활동관리", "build": "AIAPP-W006", "vers…
