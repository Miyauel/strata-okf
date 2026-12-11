---
type: "Prototype"
id: "PRT-af3c19cf-34d9-4b3f-bb28-cc9a43f34b96"
title: "영업활동 관리 지원 화면"
scenario: "SCN-db1e4d98-e3aa-4e0d-a435-06b33f74b77d@3"
standard:
- "STD-c68fc370-9486-4703-854c-dcdc66b956e4@1"
confirmed: "2026-12-11"
file: "MK-17174f68 (「화면」의 html)"
adopted_reason: "담당자가 계획과 함께 승인한 화면 초안"
status: "작성 중"
version: 3
---

## 화면

### 아침 업무 화면

- 목적: 로그인한 설계사에게 오늘 일정과 한동안 연락하지 못한 고객을 한눈에 보여 준다.
- 보이는 것: 알림 배지: 한동안 연락하지 못한 고객 수, 목록 표(오늘 일정): 일정 시각, 일정 종류, 고객 이름, 목록 표(한동안 연락하지 못한 고객): 고객 이름, 마지막 접촉일, 경과 일수, 연락 기록 없음 표시, 상세 패널: 고른 고객의 지난 고객 일정 목록(일정 날짜, 일정 종류)
- 동작: 조회, 줄 선택(오른쪽 상세 열기)

### 승인한 화면 초안 (MK-17174f68)

- 담당자가 계획과 함께 승인한 화면 명세. 개발은 아래 맞출 것(제목 · 칸 · 단추 · 이동)의 글을 그대로 쓰고, 배포 뒤 화면과 견준다
- 제목: 오늘의 영업 아침 화면
- 칸: 시간, 고객번호, 고객 이름, 일정 내용, 마지막 접촉일, 지난 날수, 상태

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>영업활동 관리 지원 · 가상생명</title>
  <link rel="stylesheet" href="/_ui/gasang.css">
</head>
<body class="gs gs-dev">
  <header class="gs-top">
    <span class="gs-logo">가상생명</span>
    <span class="gs-app">영업활동 관리 지원</span>
    <span class="gs-env">초안 dev</span>
  </header>
  <main class="gs-main">
    <div class="gs-head">
      <div>
        <h1 class="gs-title">오늘의 영업 아침 화면</h1>
        <p class="gs-sub">설계사 김가상 님의 오늘 일정과 마지막 접촉일에서 30일이 지난 고객입니다. 이 화면은 보여 주기만 하며 연락하거나 일정을 바꾸지 않습니다.</p>
      </div>
      <div class="gs-meta"><span>환경 <b>초안</b></span><span>서버 <b>draft-01</b></span><span>빌드 <b>0.1.0</b></span></div>
    </div>
    <div class="gs-stats">
      <div class="gs-stat"><div class="gs-label">오늘 일정</div><div class="gs-num">4<small>건</small></div><div class="gs-note">설계사 일정 기준</div></div>
      <div class="gs-stat"><div class="gs-label">한동안 연락하지 못한 고객</div><div class="gs-num">5<small>명</small></div><div class="gs-note">마지막 접촉일에서 30일 지남</div></div>
    </div>
    <section class="gs-card">
      <h2>오늘 일정 <small>설계사 일정</small></h2>
      <div class="gs-scroll">
        <table class="gs-table">
          <thead><tr><th>시간</th><th>고객번호</th><th>고객 이름</th><th>일정 내용</th></tr></thead>
          <tbody>
            <tr><td>09:30</td><td><span class="gs-mono">C0000001</span></td><td>김가상</td><td>보장 분석 상담</td></tr>
            <tr><td>11:00</td><td><span class="gs-mono">C0000004</span></td><td>이가상</td><td>가입설계 설명</td></tr>
            <tr><td>14:00</td><td><span class="gs-mono">C0000007</span></td><td>박가상</td><td>청약 서류 확인</td></tr>
            <tr><td>16:30</td><td><span class="gs-mono">C0000012</span></td><td>최가상</td><td>만기 안내 상담</td></tr>
          </tbody>
        </table>
      </div>
    </section>
    <section class="gs-card">
      <h2>한동안 연락하지 못한 고객 <small>고객별 마지막 접촉 기록 · 30일 지난 고객</small></h2>
      <div class="gs-scroll">
        <table class="gs-table">
          <thead><tr><th>고객번호</th><th>고객 이름</th><th>마지막 접촉일</th><th class="num">지난 날수</th><th>상태</th></tr></thead>
          <tbody>
            <tr><td><span class="gs-mono">C0000021</span></td><td>정가상</td><td>2024-01-05</td><td class="num">92</td><td><span class="gs-tag bad">90일 넘음</span></td></tr>
            <tr><td><span class="gs-mono">C0000018</span></td><td>강가상</td><td>2024-02-10</td><td class="num">56</td><td><span class="gs-tag warn">30일 넘음</span></td></tr>
            <tr><td><span class="gs-mono">C0000015</span></td><td>조가상</td><td>2024-02-20</td><td class="num">46</td><td><span class="gs-tag warn">30일 넘음</span></td></tr>
            <tr><td><span class="gs-mono">C0000009</span></td><td>윤가상</td><td>2024-02-28</td><td class="num">38</td><td><span class="gs-tag warn">30일 넘음</span></td></tr>
            <tr><td><span class="gs-mono">C0000003</span></td><td>장가상</td><td>2024-03-04</td><td class="num">33</td><td><span class="gs-tag warn">30일 넘음</span></td></tr>
          </tbody>
        </table>
      </div>
    </section>
  </main>
  <footer class="gs-foot">가상생명 · 영업활동 관리 지원 · 가상 데이터 (실제 고객 정보가 아니다)</footer>
</body>
</html>
```


## 확인된 것

- 2026-12-11 16:30 담당자: 계획 승인과 함께 화면 초안 MK-17174f68 을 승인함 (공통 화면 꼴 · 가상 데이터)
