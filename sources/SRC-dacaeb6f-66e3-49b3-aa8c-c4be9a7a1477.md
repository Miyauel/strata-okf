---
type: "Source"
id: "SRC-dacaeb6f-66e3-49b3-aa8c-c4be9a7a1477"
class: "MCP 확인 기록"
title: "MCP 확인 기록 · 배치 · FC 코칭"
received: "2026-12-11"
from: "MCP 관리 서버 http://127.0.0.1:5100/mcp · 배치 에이전트"
---

과제: INI-14c616c2-b80a-4400-88b9-9a0f3bd9c07e

배치 에이전트가 배치 단계에서 MCP 관리 서버를 거쳐 파트에 물은 것과 받은 답 (부른 것마다 한 대목). 설계 문서는 「자료 ID#번호」로 가리킨다.

## 본문

#1 CALL-000337 · 업무 IF · biz_if__release_interface 판 1 · 배치 · 답함 · 판정 허용 · 승인 번호 SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14 · 자료 기준일 2026-11-30
  넣은 값: {"if_id": "IF-AGT-007", "env": "prd", "reason": "FC 코칭: 인터뷰에서 승인해 만든 IF-AGT-007 를 운영 배포 전에 옮긴다 (커밋 fd01a6d8a6da)", "requester": "배치 담당"}
  받은 답: {"request_id": "REQ-IF-0022", "kind": "IF 반영", "detail": {"if": "IF-AGT-007", "env": "prd"}, "reason": "FC 코칭: 인터뷰에서 승인해 만든 IF-AGT-007 를 운영 배포 전에 옮긴다 (커밋 fd01a6d8a6da)", "requester": "배치 담당", "received_at": "2026-12-11T14:30:34", "status": "더함", "note": "운영 환경의 업무 시스템이 이 IF 를 답한다 (운영 주소는 알려 주지 않는다)", "added": {"added_id": "ADD-IF-0003", "approval_id": "SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14", "approved_by": "담당자", "request_id": "REQ-IF-0022", "at": "2026-12-11T14:30:34", "note": "더함 (SRC-daa5a9ef-39e3-42e5-b849-4f3e425d3144#14, 담당자 승인)"}, "interface": {"id": "IF-AGT-007", "name": "지점별 설계…
