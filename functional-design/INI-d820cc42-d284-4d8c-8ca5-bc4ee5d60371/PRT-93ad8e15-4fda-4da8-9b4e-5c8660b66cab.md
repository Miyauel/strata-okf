---
type: "Prototype"
id: "PRT-93ad8e15-4fda-4da8-9b4e-5c8660b66cab"
title: "활동관리 화면"
scenario: "SCN-2604a178-4601-4ba1-906f-571b10257fbd@2"
standard:
- "STD-c68fc370-9486-4703-854c-dcdc66b956e4@1"
confirmed: ""
file: "MK-792d8c30 (「화면」의 html)"
adopted_reason: "계획 카드의 화면 초안 (계획 승인으로 화면 명세가 됨)"
status: "작성 중"
version: 2
---

## 화면

### 아침 활동 목록

- 목적: 설계사가 오늘 일정과 오래 연락하지 못한 고객을 한눈에 본다.
- 보이는 것: 조건 칸: 기준 날짜(오늘), 알림 배지: 오래 연락하지 못한 고객 수, 목록 표(오늘 일정): 일정 시각, 일정 종류, 고객 이름, 목록 표(오래 연락하지 못한 고객): 순위, 고객 이름, 미접촉 구분, 마지막 연락일, 연락하지 않은 날 수, 상세 패널: 고른 이유, 최근 접촉일, 접촉 방법, 접촉 내용 요약
- 동작: 조회, 상세 보기

### 목록 점검

- 목적: 설계사나 담당자가 지난 목록이 맞았는지 나중에 살펴본다.
- 보이는 것: 조건 칸: 날짜, 설계사, 목록 표: 날짜, 순위, 고객 이름, 미접촉 구분, 고른 이유, 상세 패널: 그날 쓴 마지막 연락일과 오늘 약속 여부
- 동작: 조회, 상세 보기

### 계획 카드의 화면 초안 (MK-792d8c30)

- 계획 카드에 띄운 화면 초안. 담당자가 계획을 승인하면 화면 명세가 된다. 개발은 아래 맞출 것(제목 · 칸 · 단추 · 이동)의 글을 그대로 쓰고, 배포 뒤 화면과 견준다
- 제목: 오늘의 업무 준비
- 칸: 시간, 고객번호, 고객, 일정, 마지막 연락일, 지난 날, 구분

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>활동관리 · 가상생명</title>
  <link rel="stylesheet" href="/_ui/gasang.css">
</head>
<body class="gs gs-dev">
  <header class="gs-top">
    <span class="gs-logo">가상생명</span>
    <span class="gs-app">활동관리</span>
    <span class="gs-env">초안 dev</span>
  </header>
  <main class="gs-main">
    <div class="gs-head">
      <div>
        <h1 class="gs-title">오늘의 업무 준비</h1>
        <p class="gs-sub">김가상 설계사 · 오늘 일정과 오래 연락하지 못한 고객 (매일 아침 에이전트가 골라 보여 줌)</p>
      </div>
      <div class="gs-meta"><span>환경 <b>dev</b></span><span>서버 <b>draft</b></span><span>빌드 <b>초안</b></span></div>
    </div>
    <div class="gs-stats">
      <div class="gs-stat"><div class="gs-label">오늘 일정</div><div class="gs-num">3<small>건</small></div><div class="gs-note">본인 일정만</div></div>
      <div class="gs-stat"><div class="gs-label">오래 연락하지 못한 고객</div><div class="gs-num">4<small>명</small></div><div class="gs-note">하루 20명까지</div></div>
    </div>
    <section class="gs-card">
      <h2>오늘 일정 <small>본인 일정</small></h2>
      <div class="gs-scroll">
        <table class="gs-table">
          <thead><tr><th>시간</th><th>고객번호</th><th>고객</th><th>일정</th></tr></thead>
          <tbody>
            <tr><td>10:00</td><td><span class="gs-mono">C0000012</span></td><td>이가상</td><td>보장 점검 상담</td></tr>
            <tr><td>14:00</td><td><span class="gs-mono">C0000027</span></td><td>박가상</td><td>청약 서류 확인</td></tr>
            <tr><td>16:30</td><td><span class="gs-mono">C0000041</span></td><td>최가상</td><td>방문 상담</td></tr>
          </tbody>
        </table>
      </div>
    </section>
    <section class="gs-card">
      <h2>오래 연락하지 못한 고객 <small>마지막 연락 뒤 30일이 지났거나 90일 안에 연락이 없는 고객 · 오늘 약속이 있는 고객은 뺌</small></h2>
      <div class="gs-scroll">
        <table class="gs-table">
          <thead><tr><th>고객번호</th><th>고객</th><th>마지막 연락일</th><th class="num">지난 날</th><th>구분</th></tr></thead>
          <tbody>
            <tr><td><span class="gs-mono">C0000003</span></td><td>정가상</td><td>-</td><td class="num">-</td><td><span class="gs-tag bad">90일 안 연락 없음</span></td></tr>
            <tr><td><span class="gs-mono">C0000018</span></td><td>강가상</td><td>2024-01-15</td><td class="num">74</td><td><span class="gs-tag warn">30일 지남</span></td></tr>
            <tr><td><span class="gs-mono">C0000035</span></td><td>조가상</td><td>2024-02-20</td><td class="num">38</td><td><span class="gs-tag warn">30일 지남</span></td></tr>
            <tr><td><span class="gs-mono">C0000052</span></td><td>윤가상</td><td>2024-02-26</td><td class="num">32</td><td><span class="gs-tag warn">30일 지남</span></td></tr>
          </tbody>
        </table>
      </div>
    </section>
  </main>
  <footer class="gs-foot">가상생명 · 활동관리 · 가상 데이터 (실제 고객 정보가 아니다)</footer>
</body>
</html>
```


## 확인된 것

- 계획 승인 때 화면 명세로 확정된다
