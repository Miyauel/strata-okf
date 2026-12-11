---
type: "Source"
id: "SRC-e53c16be-4efe-4e9f-a3b9-d3aa03782dea"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · FC 코칭"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 배치 에이전트"
---

과제: INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000334 · 인프라 · 환경 · infra__request_deploy 판 4 · 배치 · 답함 · 판정 허용 · 승인 번호 SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14 · 자료 기준일 2026-11-30
  넣은 값: {"system_id": "SYS-AIAPP", "env": "stg", "artifact": "work:INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e@fd01a6d8a6da", "reason": "FC 코칭: 개발 시험 합격 (커밋 fd01a6d8a6da), 검증에서 판정 사례를 돌린다 (담당자가 인터뷰에서 승인한 계획 SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14)", "requester": "개발자", "unit": "t-14c616c2", "unit_name": "FC 코칭"}
  받은 답: {"request_id": "REQ-INF-0002", "kind": "배포", "detail": {"system": "SYS-AIAPP", "env": "stg", "artifact": "AIAPP-W002", "unit": "t-14c616c2"}, "reason": "FC 코칭: 개발 시험 합격 (커밋 fd01a6d8a6da), 검증에서 판정 사례를 돌린다 (담당자가 인터뷰에서 승인한 계획 SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14)", "requester": "개발자", "received_at": "2026-12-11T14:30:31", "status": "배포함", "note": "빌드를 받아 띄우고 건강 확인까지 마쳤다 (가상 인프라). AIAPP-W002 의 알릴 것: 가상 CI: 개발 서버 dev-app-01 작업 자리의 INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e 커밋 fd01a6d8a6da", "env": "stg", "system": "SYS-AIAPP", "unit": "t-14c616c2", "unit_name": "FC 코칭", "build": "AIAPP-W002",…
