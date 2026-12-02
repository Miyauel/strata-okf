---
type: "Source"
id: "SRC-f5ca8889-b04b-412a-9d4b-388fbed3cacb"
class: "업무 목록"
title: "OKF 영업 기능 명세 28건 (11/17 에이전트 기획 α, 2026-11-17 시점)"
received: "2026-12-01"
from: "OKF (11/17 에이전트 기획 α)"
---

받은 OKF 탐색 화면에 들어 있던 영업 기능 명세를 받은 그대로 옮겼다. 명세 id 가 인용 단위다.

## 본문

#bench 우수 설계사 행동 벤치마킹 기능 명세 (업무 그룹: 설계사·지점 역량 분석)

```yaml
okf_version: '0.3'
type: Functional Specification
id: bench
title: 우수 설계사 행동 벤치마킹 기능 명세
status: draft
version: 5
updated: '2026-11-16'
work_group: capability-analysis
principles:
- benchmark-effective-behaviors
- decision-reasons-and-outcomes
permissions:
- PRM-C01
- PRM-C02
- PRM-C03
- PRM-C04
- PRM-P036
- PRM-P049
- PRM-P066
- PRM-P081
- PRM-A033
- PRM-A118
- PRM-A119
- PRM-A120
- PRM-A121
- PRM-A122
- PRM-A123
- PRM-A124
- PRM-A125
- PRM-A126
- PRM-A130
- PRM-D012
- PRM-D013
- PRM-D035
- PRM-D047
requirements:
- id: bench.comparable-pool
  information:
  - consultation-conditions
  - advisor-conditions
  - result-records
  - quality-records
  collaboration: []
  outputs:
  - comparison-set
  cases:
  - small-sample
  - quality-alert-top-seller
  version: 1
  performer: app.education-system
  handoffs:
  - pool
  models:
  - model.effective-behavior
  change:
    current: 실적 순위와 우수인증 기준으로 우수 설계사를 뽑고 있을 것으로 봄 (가설). 고객군이나 유입 경로가 다른 상담을 따로 묶어 견주지는 않을 것으로 봄.
    difference: 고객군, 유입 경로, 상담 단계, 경력이 비슷한 상담끼리 묶고 묶음마다 관측 건수와 결과를 함께 남긴다. 질 경고가 열린 설계사의 상담은 우수 쪽 비교에서 뺀다.
    kpi_path:
    - - skill-growth
      - benchmark-evidence
      - 비슷한 조건의 묶음이 있어야 후보마다 유사 조건 비교와 재현 사례를 제시한다.
    measure: 행동 후보 가운데 비교 묶음의 조건과 관측 건수가 함께 적힌 비율.
    needs:
      data:
      - 상담 건의 고객군·유입 경로·상담 단계
      - 설계사 경력과 출신 회사
      - 단계 전환과 계약 유지 결과
      - 질 등급과 열린 질 경고
      control:
      - 설계사 개인 실적을 벤치마킹 목적으로 묶는 것에 대한 고지
      habit: []
    risks:
    - risk: 묶음을 잘게 나누면 관측 건수가 모자라 후보가 나오지 않음
      alternative: 최소 관측 건수에 못 미치는 묶음은 조건을 한 단계 넓히고 넓힌 사실을 남김
  judgments:
    class:
      value: 기존 고도화
      basis: 실적 순위 집계는 이미 있을 것으로 봄. 조건이 비슷한 상담끼리 묶어 견주는 방식이 더해짐.
      confidence: 보통
      confidence_note: 고객사의 우수 설계사 선정 방식이 확인 전
      changes_if: 조건별 비교가 이미 운영 중이면 기존 유지 (Q-bench-01)
      impact: 보통
    kpi_path:
      benchmark-evidence:
        value: 근거 있음
        basis: 지표 산식이 유사 조건 비교와 재현 사례 제시를 요구함 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 묶을 만큼 건수가 있는지 확인 전
        changes_if: 조건별 건수가 최소 기준에 못 미치면 기여 근거 약함
  questions:
  - id: Q-bench-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 지금 우수 설계사를 어떤 기준으로 뽑습니까(실적 순위, 우수인증, 지점장 추천)? 고객군이나 유입 경로를 나눠 견주는 자료가 있습니까?
    status: 열림
  - id: Q-bench-02
    kind: 논의
    company: 공통
    to: 현업
    text: 좋은 결과의 기준에 무엇을 넣을지 정해야 합니다.
    options:
    - 전환만
    - 전환과 계약 유지
    - 전환과 계약 유지, 열린 질 경고 없음
    recommendation: 전환과 계약 유지, 열린 질 경고 없음. 실적만 보면 불완전판매로 이어지는 행동이 우수 행동으로 올라옴.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 실적 집계에 조건별 비교 묶음을 더하는 일로 봄. 지금 집계가 어느 시스템에 있는지는 확인 전
      question: 설계사 실적 순위를 내는 시스템이 무엇이고 상담 조건을 함께 볼 수 있는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 고객군·유입 경로·상담 단계·경력은 정형 조건. 추론과 업무 흐름: 정해진 조건으로 묶는 고정 경로. 리스크와 안전: 묶는 기준이 같아야 반복 관찰을 셀 수 있음. 비용과 성과: 집계라 에이전트가 필요 없음'
      question: 상담 단계와 고객군이 정형 값으로 남는지 확인하면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 상담 결과와 계약 유지가 쌓여야 비교가 되므로 주기를 두고 갱신한다
      question: 갱신 주기를 월로 둘지 분기로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 상담 건 기록에서 받아 행동 후보 찾기에 넘긴다 (연결 pool)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 묶음은 다음 단계의 입력이고 설계사나 고객에게 나가지 않는다. 묶는 조건은 사람이 정한 기준을 따른다'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사 개인 실적을 새 목적으로 묶는다. 새 목적 이용인지 확인 전
      question: 설계사 실적과 상담 기록을 벤치마킹 목적으로 쓰는 것을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: bench.behavior-candidates
  information:
  - consultation-conditions
  - behavior-evidence
  - result-records
  uses_outputs:
  - comparison-set
  collaboration:
  - - diagnosis-to-coaching
    - benchmark-needed
  outputs:
  - candidate
  cases:
  - small-sample
  - different-conditions
  - counter-example
  version: 1
  performer: agent.bench
  handoffs:
  - pool
  models:
  - model.effective-behavior
  change:
    current: 지점장과 교육 담당이 실적 좋은 설계사의 상담을 동행하거나 사례 발표로 듣고 경험으로 요령을 정리할 것으로 봄 (가설). 어떤 조건에서 몇 번 관찰됐는지는 남지 않을 것으로 봄.
    difference: 비교 묶음 안에서 좋은 결과와 함께 반복 관찰된 행동을 찾아, 관찰 건수, 적용 조건, 제외 조건, 같은 행동을 했는데 결과가 나빴던 사례를 함께 정리한다. 현업 검토 전에는 후보로만 둔다.
    kpi_path:
    - - skill-growth
      - benchmark-evidence
      - 후보마다 유사 조건 비교, 재현 사례, 적용·제외 조건을 갖춰 검수 기준을 채운다.
    measure: 검수한 후보 가운데 유사 조건 비교와 재현 사례, 적용·제외 조건을 모두 갖춘 비율.
    needs:
      data:
      - 상담 녹취 전사와 메모에서 찾은 행동 근거
      - 준비와 접촉의 순서
      - 비교 묶음의 결과
      control:
      - 녹취를 벤치마킹 목적으로 쓰는 것에 대한 고지와 동의 확인
      - 근거 구간 기록
      habit:
      - 설계사가 상담 메모와 준비 내용을 기록으로 남김
    risks:
    - risk: 결과가 좋은 설계사에게 흔한 행동을 원인처럼 올림
      alternative: 같은 행동을 한 다른 설계사의 결과와 반례를 함께 제시하고 현업 검토를 거침
    - risk: 녹취가 일부 상담에만 남아 관찰이 치우침
      alternative: 녹취가 없는 묶음은 코치 관찰과 설계사 기록으로 시작하고 근거 종류를 표시
  judgments:
    class:
      value: 신규
      basis: 사람이 동행과 사례 발표로 하던 일. 반복 건수와 적용 조건을 갖춘 행동 후보는 시스템에 없던 정보로 봄.
      confidence: 보통
      confidence_note: 고객사 교육 조직의 사례 정리 방식이 확인 전
      changes_if: 상담 분석 도구로 우수 행동을 이미 뽑고 있으면 기존 고도화 (Q-bench-03)
      impact: 큼
    kpi_path:
      benchmark-evidence:
        value: 근거 있음
        basis: 이 지표의 기여 기능이 벤치마킹 하나이고 산식이 이 요건의 산출물을 그대로 잼.
        confidence: 보통
        confidence_note: 녹취 보유 범위와 분석 동의가 확인 전
        changes_if: 녹취를 쓰지 못하면 코치 관찰 기준으로 검수 대상을 다시 정함
  questions:
  - id: Q-bench-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 우수 설계사의 상담 요령을 지금 누가 어떻게 정리합니까(동행, 사례 발표, 사례집)? 상담 분석 도구를 쓰고 있습니까?
    status: 열림
  - id: Q-bench-04
    kind: 확인
    company: 회사별
    to: IT
    text: 상담 녹취와 메모가 어느 채널에서 얼마 동안 남습니까? 분석 목적 이용에 대한 고지나 동의가 되어 있습니까?
    status: 열림
  - id: Q-bench-05
    kind: 확인
    company: 공통
    to: 현업
    text: 반복 관찰로 보려면 몇 명의 설계사에게서 몇 건 이상 보여야 합니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 반복 건수와 적용 조건을 갖춘 행동 후보를 만드는 기능은 지금 없을 것으로 봄 (가설)
      question: 상담 분석 도구가 이미 있으면 기존 시스템 개선이 됩니다. Q-bench-03과 함께 확인합니다.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 녹취와 메모에서 행동을 읽어야 해 높음. 추론과 업무 흐름: 행동, 조건, 결과를 여러 단계로 대조하고 반례를 찾음. 리스크와 안전: 현업 검토 전에는 쓰이지 않음. 비용과 성과: 녹취 처리량 기준이 확인 전이라 높음으로 두지 않음'
      question: 행동 근거 찾기를 설계사 진단·평가가 남긴 근거로 대신하면 이 요건은 대조와 정리만 맡습니다. 어느 쪽이 근거를 찾을지 정해 주세요.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 비교 묶음이 갱신될 때 후보를 다시 찾는다. 코칭이 유사 사례를 요청할 때는 있는 후보를 쓴다
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 비교 묶음과 행동 근거를 받아 현업 검토 목록에 넘긴다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 후보는 현업이 검토하기 전에 코칭이나 상담 준비에 쓰이지 않는다 (work-groups 벤치마킹 메모, 원칙 benchmark-effective-behaviors)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 녹취의 새 목적 이용이고 설계사 개인의 상담 행동을 분석한다. 고영향 AI 해당 여부는 확인 전
      question: 설계사 상담 행동 분석을 회사 AI 활용 통제에서 어떻게 분류하는지 준법감시 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: bench.field-review
  information:
  - quality-records
  uses_outputs:
  - candidate
  collaboration:
  - - diagnosis-to-coaching
    - benchmark-needed
  outputs:
  - reviewed-behavior
  cases:
  - review-rejected
  - different-conditions
  - identifiable-source
  version: 1
  performer:
  - 사람
  - app.education-system
  handoffs:
  - behaviors
  models:
  - model.effective-behavior
  change:
    current: 교육 담당이 사례집이나 교육 자료를 만들 때 내용을 고를 것으로 봄 (가설). 적용 조건과 검토 기록을 따로 남기는 절차는 없을 것으로 봄.
    difference: 현업 검토자가 후보마다 근거를 보고 코칭에 써도 되는지, 어떤 조건에서 쓰는지, 쓰지 않는 조건이 무엇인지 정한다. 결정과 사유, 검토자, 검토 시점을 남긴다. 검토를 통과한 행동만 코칭과 상담 준비에 간다.
    kpi_path:
    - - skill-growth
      - benchmark-evidence
      - 현업 검토를 마친 행동만 코칭에 쓰이므로 검수 기준의 마지막 조건을 채운다.
    - - advisor-capability
      - coaching-behavior-application
      - 적용 조건이 정해져야 그 행동을 적용할 수 있었던 상담을 가려 분모를 정한다.
    measure: 코칭에 쓰인 행동 가운데 검토 결정과 적용 조건이 남아 있는 비율, 후보가 올라온 뒤 검토까지 걸린 기간.
    needs:
      data:
      - 행동 후보와 근거
      - 반례
      - 비교 묶음의 조건과 건수
      control:
      - 검토자 지정과 검토 기록
      - 사례 출처 설계사를 알아볼 수 없게 하는 처리
      habit:
      - 현업 검토자가 정해진 주기로 후보를 검토함
    risks:
    - risk: 검토가 밀려 후보가 쌓이고 코칭에 쓸 행동이 없음
      alternative: 검토 전에는 표준 시나리오로 코칭하고 밀린 건수를 교육 운영에 보임
    - risk: 검토자가 익숙한 방식만 통과시킴
      alternative: 통과와 반려의 사유를 남기고 반려한 후보도 근거가 더 쌓이면 다시 올림
  judgments:
    class:
      value: 신규
      basis: 사례집을 만들 때 사람이 머릿속으로 하던 판단. 적용 조건과 검토 기록을 남기는 절차는 없던 것으로 봄.
      confidence: 보통
      confidence_note: 고객사 교육 자료의 승인 절차가 확인 전
      changes_if: 교육 자료 승인 절차가 이미 시스템에 있으면 기존 고도화 (Q-bench-06)
      impact: 보통
    kpi_path:
      benchmark-evidence:
        value: 근거 있음
        basis: 지표 설명이 현업 검토를 마친 행동을 코칭에 활용한다고 적음.
        confidence: 보통
        confidence_note: 검토 주체와 주기가 정해지지 않음
        changes_if: 현업이 정기 검토를 맡지 못하면 기여 근거 약함
      coaching-behavior-application:
        value: 근거 있음
        basis: 전략 성과 문서가 벤치마킹의 일로 적용 조건 제공을 적음 (advisor-capability agentActions).
        confidence: 보통
        confidence_note: 실천 여부는 설계사와 상담·활동 기록에 달림
        changes_if: 적용 가능 상담을 가릴 표본 검토가 운영되지 않으면 기여 근거 약함
  questions:
  - id: Q-bench-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 교육 자료나 우수 사례를 내보내기 전에 승인하는 절차가 있습니까? 누가 승인합니까?
    status: 열림
  - id: Q-bench-07
    kind: 논의
    company: 공통
    to: 현업
    text: 우수 행동 후보를 누가 검토할지 정해야 합니다.
    options:
    - 교육 운영 담당
    - 지점장 협의체
    - 교육 운영 담당과 현업 코치
    recommendation: 교육 운영 담당과 현업 코치. 적용 조건은 현장을 아는 사람이 보아야 하고 기록 책임은 한 조직에 두는 편이 낫다.
    status: 열림
  - id: Q-bench-08
    kind: 확인
    company: 공통
    to: 준법
    text: 행동의 출처가 된 설계사를 코칭 자료에 밝혀도 됩니까? 밝힌다면 본인 동의가 필요합니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 후보를 검토하고 적용 조건과 결정을 남기는 절차와 화면이 새로 필요함 (가설)
      question: 기존 교육 자료 승인 절차에 얹으면 절차·정책 변경이 됩니다. Q-bench-06과 함께 확인합니다.
      decided: null
      decided_reason: null
    mode:
      value: 사람
      confidence: 높음
      basis: '적합성 평가. 리스크와 안전: 조건이 다른 곳에 퍼지면 틀리므로 써도 되는지는 현업이 정함 (원칙 benchmark-effective-behaviors). 데이터와 맥락, 추론과 업무 흐름: 검토 목록과 결정 기록은 정형. 비용과 성과: 검토 건수가 많지 않음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 검토자가 목록을 열어 결정할 때 바로 기록한다. 검토 주기는 현업이 정한다
      question: 검토 주기를 월로 둘지 분기로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 검토자가 후보, 근거, 반례를 한 화면에서 보고 결정한다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 후보는 제안이고 현업이 승인한 행동만 코칭과 상담 준비에 쓰인다'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 검토 대상은 행동과 조건이고 개인 평가가 아니다. 출처 설계사가 드러나는지는 확인 전
      question: Q-bench-08의 답에 따라 준법 검토 필요로 올릴지 정합니다.
      decided: null
      decided_reason: null
    split:
    - step: 검토 목록과 결정 기록
      mode: 일반 애플리케이션
    - step: 코칭에 써도 되는지와 적용 조건 결정
      mode: 사람
- id: bench.provide-and-revisit
  information:
  - consultation-conditions
  - practice-results
  uses_outputs:
  - reviewed-behavior
  collaboration:
  - - diagnosis-to-coaching
    - benchmark-needed
  outputs:
  - provided-behavior
  - revisit-proposal
  cases:
  - not-applicable-consultation
  - no-effect-after-use
  - review-rejected
  version: 1
  performer:
  - rule.behavior-match
  - agent.bench
  handoffs:
  - behaviors
  - benchmark
  models:
  - model.effective-behavior
  change:
    current: 우수 사례집이나 교육 자료를 모든 설계사에게 같은 내용으로 나눠 줄 것으로 봄 (가설). 나눠 준 뒤 현장에서 통했는지는 다시 보지 않을 것으로 봄.
    difference: 코칭 과제나 다가오는 상담의 조건이 적용 조건에 맞을 때만 검토된 행동과 조건, 근거를 준다. 실천 뒤 결과가 쌓이면 계속 권할지, 조건을 좁힐지, 고칠지, 내릴지를 현업에 제안한다.
    kpi_path:
    - - skill-growth
      - skill-transfer
      - 적용 조건에 맞는 행동만 연습 과제와 상담 준비로 가서 실제 상담에서 쓰일 자리가 생긴다.
    - - skill-growth
      - average-gain
      - 검토된 행동이 연습과 평가의 재료가 되어 사후 수행 점수에 반영된다.
    - - advisor-capability
      - coaching-behavior-application
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    - - advisor-capability
      - advisor-coaching-score-change
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 제공한 행동 가운데 적용 조건이 상담 조건과 일치한 비율, 재검토 제안 가운데 현업이 결정을 내린 비율.
    needs:
      data:
      - 코칭 과제와 다가오는 상담의 조건
      - 검토된 행동과 적용·제외 조건
      - 실천 여부와 실천 뒤 결과
      control:
      - 검토를 통과하지 않은 행동의 제공 차단
      - 제공 이력 기록
      habit:
      - 설계사가 실천 여부를 기록으로 확인함
    risks:
    - risk: 조건이 맞지 않는 상담에 행동을 권함
      alternative: 적용 조건을 확인할 정보가 없으면 주지 않고 사유를 남김
    - risk: 실천 기록이 적어 재검토 근거가 모이지 않음
      alternative: 기록이 모자란 행동은 '결과 확인 전'으로 표시하고 재검토 제안을 미룸
  judgments:
    class:
      value: 기존 고도화
      basis: 사례집 배포는 있을 것으로 봄. 상담 조건에 맞는 행동만 주고 적용 결과로 다시 보는 방식이 달라짐.
      confidence: 낮음
      confidence_note: 사례 공유가 시스템으로 되는지 사람끼리 하는지 확인 전
      changes_if: 사례 공유가 시스템 밖에서만 이뤄지면 신규 (Q-bench-09)
      impact: 보통
    kpi_path:
      skill-transfer:
        value: 근거 있음
        basis: 지표가 벤치마킹의 기여로 행동과 적용 조건 정리를 적음 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 실천은 코칭과 설계사를 거치는 간접 경로
        changes_if: 코칭과 상담 준비가 제공한 행동을 쓰지 않으면 기여 근거 약함
      average-gain:
        value: 기여 근거 약함
        basis: 검토된 행동의 제공이 점수 향상으로 이어진다는 근거가 원본에 없음. 코칭과 평가를 거치는 간접 경로.
        confidence: 낮음
        confidence_note: 전후 평가가 아직 운영되지 않음
        changes_if: 검토된 행동을 쓴 코칭과 쓰지 않은 코칭의 전후 차이를 견줄 수 있으면 근거 있음
      coaching-behavior-application:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      advisor-coaching-score-change:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-bench-09
    kind: 확인
    company: 회사별
    to: 현업
    text: 우수 사례를 지금 어떤 길로 설계사에게 전합니까(교육 시스템, 사내 게시, 지점 조회)? 전한 뒤 현장 적용을 확인합니까?
    status: 열림
  - id: Q-bench-10
    kind: 논의
    company: 공통
    to: 현업
    text: 적용 결과가 좋지 않은 행동을 누가 내릴지 정해야 합니다.
    options:
    - 처음 검토한 사람이 다시 검토
    - 교육 운영 담당이 결정
    recommendation: 처음 검토한 사람이 다시 검토. 적용 조건을 정한 사람이 조건을 좁힐지 내릴지 판단하기 쉽다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 상담 조건에 맞춰 행동을 고르고 적용 결과로 다시 보는 기능은 지금 없을 것으로 봄 (가설)
      question: 교육 시스템이 사례 자료를 배포하고 있으면 기존 시스템 개선이 됩니다. Q-bench-09와 함께 확인합니다.
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 적용 조건과 상담 조건의 대조는 정형. 추론과 업무 흐름: 조건이 맞으면 주는 고정 경로이고 적용 결과 요약만 해석이 필요. 리스크와 안전: 검토를 통과한 행동만 주므로 일관된 규칙이 유리. 비용과 성과: 규칙이 저렴'
      question: 적용 조건을 정형 항목으로 적을지 문장으로 적을지 정하면 확정할 수 있습니다. 문장이면 대조 단계가 에이전트 후보가 됩니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 코칭이 과제를 만들거나 접촉 준비 가이드가 상담을 준비할 때 요청한다. 재검토 제안은 실천 결과가 쌓인 뒤에 낸다
      question: 재검토 제안의 주기를 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 코칭과 접촉 준비 가이드가 받아 쓴다 (연결 behaviors, benchmark)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 받은 행동을 쓸지는 설계사가 정하고, 계속 권할지와 조건 변경은 현업이 정한다'
      question: 재검토 제안을 현업 승인 없이 조건에 바로 반영하는 경우를 둘지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 검토를 통과한 자료의 전달이다. 고객에게 나가는 내용이 아니다
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 적용 조건과 상담 조건 대조 뒤 제공
      mode: 규칙
    - step: 적용 결과 요약과 유지·한정·수정 제안
      mode: LLM 판단
information:
  consultation-conditions:
  - case
  advisor-conditions:
  - advisor
  result-records:
  - journey-stage
  quality-records:
  - advisor-assessment
  behavior-evidence:
  - advisor-assessment
  practice-results:
  - coach
outputs:
  comparison-set:
  - effective-behavior
  candidate:
  - effective-behavior
  reviewed-behavior:
  - effective-behavior
  provided-behavior:
  - effective-behavior
  revisit-proposal:
  - effective-behavior
information_change:
  consultation-conditions:
    current: 상담 건에 고객군, 유입 경로, 상담 단계가 남아 있을 것으로 봄 (가설). 정형 값인지는 회사마다 다를 것으로 봄.
    difference: 비교 묶음을 만드는 조건으로 쓴다.
  advisor-conditions:
    current: 경력, 소속, 출신 회사는 위촉 정보에 있을 것으로 봄.
  result-records:
    current: 단계 전환과 계약 성립, 유지 결과는 계약·영업 시스템에 있을 것으로 봄.
    difference: 상담 건과 이어서 묶음별 결과로 본다.
  quality-records:
    current: 불완전판매와 민원 집계는 있을 것으로 봄. 분기 질 등급과 열린 질 경고는 설계사 진단·평가가 새로 만든다.
    difference: 질 경고가 열린 설계사를 우수 쪽 비교에서 빼는 조건으로 쓴다.
  behavior-evidence:
    current: 녹취와 메모에서 찾은 행동 근거는 지금 없을 것으로 봄. 설계사 진단·평가가 새로 남긴다.
    difference: 행동 후보의 관찰 근거로 쓴다.
  practice-results:
    current: 교육 뒤 현장 실천을 확인한 기록은 없거나 지점마다 따로 남을 것으로 봄 (가설).
    difference: 검토된 행동을 계속 권할지 다시 보는 근거로 쓴다.
judgments:
  information:
    consultation-conditions:
      value: 기존 유지
      basis: 상담 건의 기본 속성으로 CRM에 있을 것으로 봄.
      confidence: 보통
      confidence_note: 상담 단계가 정형 값으로 남는지 확인 전
      changes_if: 상담 단계나 고객군이 자유 글이면 기존 고도화
    advisor-conditions:
      value: 기존 유지
      basis: 위촉·인사 정보의 기본 항목.
      confidence: 높음
      confidence_note: 보험사 설계사 관리의 기본 정보
      changes_if: 출신 회사 구분이 통합 뒤 남지 않으면 기존 고도화
    result-records:
      value: 기존 유지
      basis: 계약 성립과 유지 결과는 공식 원장에 있음.
      confidence: 보통
      confidence_note: 상담 건과 계약을 잇는 키가 있는지 확인 전
      changes_if: 상담 건과 계약이 이어지지 않으면 기존 고도화
    quality-records:
      value: 기존 고도화
      basis: 불완전판매 집계는 있고 질 등급과 질 경고는 진단 모델이 새로 만듦.
      confidence: 보통
      confidence_note: 질 등급표가 후보
      changes_if: 질 등급을 쓰지 않기로 하면 기존 유지
    behavior-evidence:
      value: 신규
      basis: 녹취와 메모의 행동 근거는 추출이 필요한 항목 (판정 모델 inputs behavior-evidence).
      confidence: 보통
      confidence_note: 녹취 보유 범위가 확인 전
      changes_if: 상담 분석 도구가 행동 표지를 이미 남기면 기존 고도화
    practice-results:
      value: 신규
      basis: 배운 행동의 현장 실천과 결과를 짝지은 기록은 없던 정보로 봄.
      confidence: 보통
      confidence_note: 지점의 수기 기록 여부가 확인 전
      changes_if: 교육 뒤 실천 점검 기록이 시스템에 있으면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 조건이 비슷한 상담의 기록과 품질 자료에서 반복된 행동을 찾는다 (요건 behavior-candidates).
      추론과 업무 흐름: 묶기, 후보 찾기, 현업 검토, 제공의 순서가 정해져 있다 (4절).
      리스크와 안전: 현업 검토를 거친 행동만 쓴다. 출처 설계사는 알아볼 수 없게 한다 (요건 field-review).
      비용과 성과: 후보를 찾는 단계만 LLM이 맡는다. 묶기와 조건 맞추기는 앱 기능과 규칙이다.
    confidence: 보통
    confidence_note: 비교할 만큼 상담 기록이 쌓이는지 모름
    changes_if: 행동 후보를 통계 방법만으로 찾으면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 조건이 다른 상담을 같은 묶음에 넣음
  who: 우수 행동 검토 운영 담당 (교육 운영 후보)
  how: 묶는 조건을 고치고 그 묶음에서 나온 후보를 다시 찾는다. 이미 검토를 통과한 행동은 재검토 대상으로 올린다.
- wrong: 좋은 결과와 무관한 행동을 후보로 올림
  who: 현업 검토자
  how: 검토에서 쓰지 않음으로 닫고 사유를 남긴다. 근거가 더 쌓이기 전에는 같은 후보를 다시 올리지 않는다.
- wrong: 검토를 통과한 행동이 현장에서 통하지 않음
  who: 설계사, 현업 코치, 현업 검토자
  how: 설계사와 코치가 실천 결과와 의견을 남기면 재검토 제안으로 올라가고, 검토자가 조건을 좁히거나 고치거나 내린다.
cases:
- small-sample
- quality-alert-top-seller
- different-conditions
- counter-example
- review-rejected
- identifiable-source
- not-applicable-consultation
- no-effect-after-use
```

#branch 지점 역량 분석 기능 명세 (업무 그룹: 설계사·지점 역량 분석)

```yaml
okf_version: '0.3'
type: Functional Specification
id: branch
title: 지점 역량 분석 기능 명세
status: draft
version: 6
updated: '2026-11-16'
work_group: capability-analysis
principles:
- adaptive-advisor-support
- decision-reasons-and-outcomes
permissions:
- PRM-C01
- PRM-C02
- PRM-C03
- PRM-C09
- PRM-C11
- PRM-C12
- PRM-P048
- PRM-P049
- PRM-P051
- PRM-P058
- PRM-P059
- PRM-P071
- PRM-P072
- PRM-P102
- PRM-P112
- PRM-A140
- PRM-A141
- PRM-A142
- PRM-A143
- PRM-A144
- PRM-A145
- PRM-A146
- PRM-A147
- PRM-A148
- PRM-A149
- PRM-D036
requirements:
- id: branch.indicators
  information:
  - branch-indicators
  collaboration: []
  outputs:
  - indicator-view
  cases:
  - late-feed
  version: 1
  performer: app.sales-system
  handoffs:
  - branch
  change:
    current: 지점별 실적과 활동을 영업 관리 시스템의 화면이나 주간 보고로 보고 있을 것으로 봄 (가설). 영업 현황·목표 모니터링이 집계한 지표를 그대로 받는다.
  judgments:
    class:
      value: 기존 유지
      basis: 지점별 실적과 활동 조회는 영업 관리 시스템의 기본 기능으로 봄.
      confidence: 보통
      confidence_note: 지점 단위로 보는 지표의 범위가 확인 전
      changes_if: 활동이나 약속 이행을 지점 단위로 보지 못하면 기존 고도화 (Q-branch-01)
      impact: 작음
  questions:
  - id: Q-branch-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 지점 단위로 지금 어떤 지표를 봅니까(실적, 활동, 전환, 약속 이행)? 지점장은 어느 화면이나 보고서로 봅니까?
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 지점별 실적과 활동 조회는 영업 관리 시스템의 기본 기능으로 봄.'
      question: Q-branch-01의 답에 따라 기존 시스템 개선으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: branch.bottleneck
  information:
  - branch-indicators
  - branch-composition
  - member-areas
  - member-assessment
  collaboration:
  - - sales-anomaly-response
    - branch-bottleneck
  - - coaching-and-capability-change
    - branch-pattern
  collaboration_cases:
  - - sales-anomaly-response
    - head-office-branch
  outputs:
  - bottleneck
  cases:
  - late-feed
  - composition-gap
  - small-branch
  version: 1
  performer:
  - rule.branch-comparison
  - agent.branch
  handoffs:
  - branch
  - agenda
  models:
  - model.branch-view
  - model.advisor-profile
  change:
    current: 지점 실적 순위와 목표 달성률을 보고 지점장과 본사 영업 관리 담당이 경험으로 원인을 짐작할 것으로 봄 (가설). 구성이 다른 지점을 같은 잣대로 견줄 것으로 봄.
    difference: 경력 구성과 고객군이 비슷한 지점끼리 견주고 지점 안의 변화를 함께 본다. 활동, 전환, 약속 이행 가운데 어느 구간이 막혔는지와 구성원의 보완 영역 분포를 이어 지점 공통 병목과 근거를 정리한다. 원인은 가설로 표시한다.
    kpi_path:
    - - work-efficiency
      - partner-brief
      - 병목마다 지표, 비교 조건, 관측 기간이 붙어 운영 제안의 근거 검수를 통과한다.
    measure: 검수한 지점 병목 가운데 지표, 비교 조건, 관측 기간이 운영 자료와 일치한 비율.
    needs:
      data:
      - 지점별 목표 대비 진도와 활동·전환·약속 이행 지표
      - 지점의 경력 구성과 고객군
      - 구성원의 보완 영역 분포와 질 경고
      - 데이터 수신 상태
      control:
      - 성향 원점수와 유형 라벨을 받지 않음 (PRM-C09)
      - 인원이 적은 지점의 분포 표시 기준
      - 프로필 신호를 평가·위촉·수수료에 잇지 않음 (PRM-C03)
      habit: []
    risks:
    - risk: 구성 차이나 데이터 지연을 병목으로 봄
      alternative: 수신 상태를 먼저 확인하고 구성이 비슷한 지점과 견준 뒤에만 병목으로 올림
    - risk: 지점 수가 적어 비슷한 지점을 찾지 못함
      alternative: 지점 간 비교를 하지 않고 지점 안의 변화만 봄
  judgments:
    class:
      value: 기존 고도화
      basis: 지점 실적 화면은 있을 것으로 봄. 구성이 비슷한 지점끼리 견주고 구성원 분포와 이어 병목을 정리하는 방식이 달라짐.
      confidence: 보통
      confidence_note: 지금 지점 비교에 구성 차이를 반영하는지 확인 전
      changes_if: 구성 보정 비교가 이미 운영 중이면 기존 유지 (Q-branch-02)
      impact: 보통
    kpi_path:
      partner-brief:
        value: 근거 있음
        basis: 지표가 지점 역량 분석의 기여로 지점별 활동과 병목의 근거 제시를 적음 (function-outcomes work-efficiency).
        confidence: 보통
        confidence_note: 운영 제안의 검수표가 확인 전
        changes_if: 채널 운영이 검수를 하지 않으면 측정할 수 없음
  questions:
  - id: Q-branch-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 지점을 견줄 때 지금 경력 구성이나 고객군 차이를 고려합니까? 지점 수와 지점당 인원은 얼마입니까?
    status: 열림
  - id: Q-branch-03
    kind: 논의
    company: 공통
    to: 현업
    text: 병목과 함께 원인 가설까지 낼지 정해야 합니다.
    options:
    - 지표와 비교만 제시
    - 지표와 비교에 원인 가설을 더함
    recommendation: 지표와 비교에 원인 가설을 더함. 가설이라고 표시하고 관리자가 '아님'으로 닫을 수 있게 한다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 지점 실적 화면에 구성이 비슷한 지점과의 비교와 병목 정리를 더하는 일로 봄 (가설)
      question: 지점 화면을 Project W에 새로 두면 새 기능 추가가 됩니다. Q-branch-01과 함께 확인합니다.
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 지표와 구성은 정형. 추론과 업무 흐름: 구성이 비슷한 지점과의 대조는 정해진 계산이고 근거 요약과 원인 가설만 해석이 필요. 리스크와 안전: 비교 기준이 같아야 지점 사이의 공정성이 지켜짐. 비용과 성과: 계산은 규칙이 저렴'
      question: Q-branch-03에서 원인 가설을 내기로 하면 그 단계는 에이전트 후보로 남습니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 지표가 갱신되는 주기에 맞춰 다시 본다. 영업 현황에서 이상 징후가 넘어오면 그 지점만 따로 본다
      question: 월 갱신으로 충분한지, 이상 징후가 넘어올 때 바로 볼지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 관리자와 채널 운영 담당이 지점 화면에서 병목과 근거를 본다
      question: 지점장이 쓰는 화면이 따로 기획되는지 확인이 필요합니다 (설계 P-06).
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 병목은 검토 자료이고 조치 여부는 관리자와 운영 담당이 정한다 (협업 요건 sales-anomaly-response)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 구성원의 프로필 신호 분포를 쓴다. 통제 기준 APU-01·03·07과 판정 모델 uses branch-agenda
      question: 구성원 분포를 지점 단위로 묶어 보이는 일을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 구성이 비슷한 지점과 지표 대조
      mode: 규칙
    - step: 병목의 근거 요약과 원인 가설 작성
      mode: LLM 판단
- id: branch.coaching-agenda
  information:
  - member-areas
  - member-assessment
  - prior-agenda
  uses_outputs:
  - bottleneck
  collaboration:
  - - coaching-and-capability-change
    - branch-pattern
  outputs:
  - agenda
  cases:
  - quality-alert-member
  - weak-evidence-member
  - trait-request
  - acceptance-request
  - small-branch
  - agenda-rejected
  version: 1
  performer: agent.branch
  handoffs:
  - agenda
  - branchPlan
  models:
  - model.branch-view
  - model.advisor-profile
  change:
    current: 지점장이 실적 집계와 경험으로 면담 대상을 고르고 주제는 면담 자리에서 정할 것으로 봄 (가설). 면담 준비 자료는 실적표일 것으로 봄.
    difference: 구성원의 보완 영역 분포, 질 경고, 변화 추이, 지점 공통 병목을 이어 면담과 코칭의 의제 후보를 만든다. 의제마다 근거를 붙인다. 관리자가 누구와 어떤 주제로 면담할지 정한다. 성향 원점수, 유형 라벨, 건별 추천 수락 여부는 의제에 넣지 않는다.
    kpi_path:
    - - advisor-capability
      - advisor-coaching-score-change
      - 관리자의 면담이 보완 영역에 맞춰지면 설계사가 같은 과제를 코칭에서 연습하고 전후 평가가 달라진다.
    measure: 관리자가 채택한 의제의 비율과 고친 사유, 의제에 오른 보완 영역이 설계사의 코칭 과제와 일치한 비율.
    needs:
      data:
      - 구성원별 보완 영역과 근거 충분도
      - 열린 질 경고
      - 성과 위치의 변화 추이
      - 지점 공통 병목
      - 이전 의제와 관리자의 선택
      control:
      - 성향 원점수와 유형 라벨 미전달 (PRM-C09)
      - 건별 추천 수락 여부 미제공 (PRM-C01)
      - 의제를 평가·위촉·수수료 자료로 쓰지 않음 (PRM-C03)
      - 설계사에게 관리자가 보는 범위 안내
      habit:
      - 관리자가 면담 전에 의제 후보를 보고 고르거나 고침
      - 면담에서 합의한 과제를 기록으로 남김
    risks:
    - risk: 의제가 지시나 평가로 받아들여져 위촉 계약의 지휘·감독으로 보임
      alternative: 의제는 코칭 주제로만 쓰고 불이익과 잇지 않는다는 점을 화면과 운영 기준에 적음. 고객사 법무 확인 뒤 연다
    - risk: 근거가 약한 보완 영역으로 면담함
      alternative: 근거 충분도가 낮은 구성원은 의제 대신 '관찰 더 필요'로 보임
    - risk: 지점장이 의제를 쓰지 않음
      alternative: 채택과 고친 사유를 보고 의제의 수와 깊이를 줄임
  judgments:
    class:
      value: 신규
      basis: 지점장이 경험으로 하던 판단. 구성원의 보완 영역과 질 경고를 근거로 한 면담 의제는 시스템에 없던 것으로 봄 (Ben 승인 방향, 설계 P-06).
      confidence: 보통
      confidence_note: 지점장의 면담 방식과 쓰는 화면이 확인 전
      changes_if: 지점장용 제품이 따로 기획되면 그쪽 기능으로 옮김 (Q-branch-04)
      impact: 큼
    kpi_path:
      advisor-coaching-score-change:
        value: 근거 있음
        basis: 대표 KPI의 다른 역할에 현업 코치와 교육 운영이 있음. 관리자의 면담을 거치는 간접 경로로 봄 (설계 부록 3).
        confidence: 낮음
        confidence_note: 지표 문서에 지점 역량 분석의 기여가 적혀 있지 않음
        changes_if: 지점장이 의제를 쓰지 않으면 기여 근거 약함
  questions:
  - id: Q-branch-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 지점장이 지금 면담 대상과 주제를 어떻게 고릅니까? 면담 주기와 기록 방식은 무엇입니까?
    status: 열림
  - id: Q-branch-05
    kind: 확인
    company: 공통
    to: 준법
    text: 설계사에 대한 AI 판정(보완 영역, 질 경고)을 지점장에게 보이고 면담 의제로 쓰는 일이 위촉 계약상 문제가 없습니까? 회사 AI 활용 통제에서 고영향으로 분류합니까?
    status: 열림
  - id: Q-branch-06
    kind: 논의
    company: 공통
    to: 현업
    text: 인원이 적은 지점에서 보완 영역 분포를 어떻게 보일지 정해야 합니다.
    options:
    - 인원 기준 미만이면 분포를 보이지 않음
    - 인원과 무관하게 보임
    recommendation: 인원 기준 미만이면 분포를 보이지 않음. 분포만으로 개인이 드러난다. 구성원별 의제는 그대로 관리자에게만 보인다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 면담 의제 후보를 만드는 기능은 지금 없을 것으로 봄 (가설). 관리자를 위한 기능을 따로 만들지 않고 이 기능의 요건으로 둠 (Ben 승인 방향)
      question: 화면 이름을 '지점 역량 분석과 코칭 의제'로 바꿀지 정해 주세요.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 구성원마다 보완 영역, 근거, 질 경고, 변화 추이, 이전 면담을 함께 읽어야 함. 추론과 업무 흐름: 근거가 부족하면 관찰로 돌리고 지점 병목과 겹치면 공통 의제로 묶음. 리스크와 안전: 관리자가 정하고 금지 정보는 받지 않음. 비용과
        성과: 지점장의 준비 시간 기준선이 확인 전'
      question: 구성원별 보완 영역을 표로만 보여도 충분한지 견줄 기준선이 필요합니다. 충분하면 일반 애플리케이션이 됩니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 면담 주기에 맞춰 만든다. 질 경고가 새로 열리면 그 구성원의 의제만 바로 더한다
      question: 면담 주기를 확인하면 정할 수 있습니다. Q-branch-04와 함께 확인합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 관리자가 화면에서 의제 후보를 보고 고른다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 누구와 어떤 주제로 면담할지는 관리자가 정한다. 설계사에게 불이익이 갈 수 있는 판정이라 사람 결정이 필요 (설계 2.3절)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 사람에 대한 판정을 관리자에게 전달한다. 통제 기준 APU-01·03·07. 고영향 AI 해당 여부와 위촉 계약 문제는 확인 전
      question: Q-branch-05의 답에 따라 고영향 AI 해당으로 올릴지 정합니다.
      decided: null
      decided_reason: null
- id: branch.support-tasks
  information:
  - branch-indicators
  - member-areas
  - prior-agenda
  uses_outputs:
  - bottleneck
  - agenda
  collaboration:
  - - sales-anomaly-response
    - action-owner
  - - coaching-and-capability-change
    - branch-pattern
  outputs:
  - support-task
  cases:
  - task-declined
  - no-change-after-support
  version: 1
  performer:
  - rule.support-task
  - agent.branch
  - 사람
  handoffs:
  - branchPlan
  models:
  - model.branch-view
  change:
    current: 지점 지원(공통 교육, 동행, 활동 점검)은 본사 영업 관리 담당과 지점장이 회의에서 정하고 결과는 다음 실적으로 짐작할 것으로 봄 (가설).
    difference: 지점 공통 병목마다 지원 과제 후보와 근거를 운영 담당과 관리자에게 제안한다. 채택 여부, 담당, 기한을 사람이 정하면 남긴다. 그 뒤 병목 지표와 구성원 분포의 변화를 보고 과제를 이어 갈지 바꿀지 다시 제안한다.
    kpi_path:
    - - work-efficiency
      - partner-brief
      - 지원 과제마다 이슈, 대상, 근거가 붙어 운영 제안의 근거 검수 대상이 된다.
    - - channel-productivity
      - contracts-per-active-advisor
      - 지점 공통 병목이 풀리면 활동 설계사의 계약 건수가 달라진다.
    measure: 제안한 지원 과제 가운데 채택 여부와 사유가 남은 비율, 채택 뒤 해당 병목 지표의 변화.
    needs:
      data:
      - 지점 공통 병목과 근거
      - 병목 유형별 지원 과제 목록
      - 채택과 담당·기한
      - 이후 지표 변화
      control:
      - 조치 결정은 운영 담당과 관리자
      - 지원 과제가 설계사 개인의 불이익으로 이어지지 않음 (PRM-C12)
      habit:
      - 운영 담당과 관리자가 채택 여부와 사유를 남김
    risks:
    - risk: 지표 변화를 지원 과제의 효과로 잘못 읽음
      alternative: 구성 변화와 캠페인 같은 다른 요인을 함께 적고 효과라고 단정하지 않음
  judgments:
    class:
      value: 신규
      basis: 회의에서 사람이 정하던 일. 병목과 이어진 지원 과제 제안과 결과 확인 기록은 없던 것으로 봄.
      confidence: 낮음
      confidence_note: 지점 지원을 정하는 조직과 기록 방식이 확인 전
      changes_if: 지점 지원 과제를 시스템으로 관리하고 있으면 기존 고도화 (Q-branch-07)
      impact: 보통
    kpi_path:
      partner-brief:
        value: 근거 있음
        basis: 지표 산식이 이슈·대상·제안이 운영 자료와 일치하는지를 잼 (function-outcomes work-efficiency).
        confidence: 보통
        confidence_note: 운영 제안의 검수표가 확인 전
        changes_if: 채널 운영이 검수를 하지 않으면 측정할 수 없음
      contracts-per-active-advisor:
        value: 기여 근거 약함
        basis: 병목을 드러내는 것만으로 지표가 움직이는지는 조치에 달림. 지표 문서에 이 기능의 기여가 없음.
        confidence: 낮음
        confidence_note: 협업 요건 sales-anomaly-response가 가리키는 지표일 뿐임
        changes_if: 채택한 지원 과제와 이후 지표 변화를 짝지어 남기면 근거 있음
  questions:
  - id: Q-branch-07
    kind: 확인
    company: 회사별
    to: 현업
    text: 지점 지원(공통 교육, 동행, 활동 점검)을 지금 누가 정하고 어디에 남깁니까? 지점장이 직접 정하는 범위는 어디까지입니까(목표 조정, 가망고객 배정, 교육 배정)?
    status: 열림
  - id: Q-branch-08
    kind: 확인
    company: 공통
    to: 현업
    text: 병목 유형별로 쓰는 지원 과제의 목록을 운영 조직이 정해 줄 수 있습니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 병목과 이어진 지원 과제 제안과 결과 확인은 지금 없을 것으로 봄 (가설)
      question: Q-branch-07의 답에 따라 기존 시스템 개선이나 절차·정책 변경으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 낮음
      basis: '적합성 평가. 데이터와 맥락: 병목 유형과 지표는 정형. 추론과 업무 흐름: 유형별 과제 목록이 있으면 고르는 일은 고정 경로이고 근거 요약만 해석이 필요. 리스크와 안전: 채택은 사람이 정함. 비용과 성과: 과제 목록이 없으면 규칙으로 만들 수 없어 낮음으로 둠'
      question: Q-branch-08의 답이 '없음'이면 과제 후보를 만드는 단계가 에이전트 후보가 됩니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 병목을 다시 보는 주기에 맞춰 제안하고 결과를 본다
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 운영 담당과 관리자가 화면에서 과제 후보를 보고 채택을 남긴다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 조치 여부와 담당·기한은 운영 담당이 확정한다 (협업 요건 sales-anomaly-response action-owner)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 지점 단위의 운영 제안이고 개인에 대한 판정이 아니다. 구성원 분포는 branch.bottleneck의 통제를 따른다
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 병목 유형에 맞는 지원 과제 후보 고르기
      mode: 규칙
    - step: 근거 요약 작성
      mode: LLM 판단
    - step: 채택 여부와 담당·기한 결정
      mode: 사람
information:
  branch-indicators:
  - org
  branch-composition:
  - advisor
  member-areas:
  - profile-signal
  member-assessment:
  - advisor-assessment
  prior-agenda:
  - branch-agenda
  - coach
outputs:
  indicator-view:
  - org
  bottleneck:
  - branch-agenda
  agenda:
  - branch-agenda
  support-task:
  - branch-agenda
information_change:
  branch-indicators:
    current: 지점별 목표 대비 진도, 활동, 실적은 영업 관리 시스템에 있을 것으로 봄. 약속 이행은 지점 단위로 없을 것으로 봄 (가설).
    difference: 영업 현황·목표 모니터링이 병목 지표와 수신 상태를 함께 넘긴다.
  branch-composition:
    current: 지점 구성원의 경력, 인원, 출신 회사는 위촉 정보에 있을 것으로 봄.
    difference: 구성이 비슷한 지점을 고르는 조건으로 쓴다.
  member-areas:
    current: 구성원의 보완 영역, 질 경고, 성과 위치의 변화는 지금 없을 것으로 봄. 설계사 진단·평가가 프로필 신호로 새로 만든다.
    difference: 분포와 구성원별 의제의 근거로 쓴다. 성향 원점수와 유형 라벨은 받지 않는다.
  member-assessment:
    current: 교육·훈련 점수는 교육 시스템에 있을 것으로 봄. 영역별 수준과 근거 충분도는 설계사 진단·평가가 새로 남긴다.
    difference: 비교 가능한 조건으로 묶어 지점 공통 과제를 찾는 데 쓴다.
  prior-agenda:
    current: 면담 기록은 지점장의 수첩이나 지점 양식에 남을 것으로 봄 (가설).
    difference: 이전 의제, 관리자의 선택, 면담에서 합의한 과제를 다음 의제에 반영한다.
judgments:
  information:
    branch-indicators:
      value: 기존 유지
      basis: 지점별 실적과 활동은 영업 관리 시스템의 기본 정보.
      confidence: 보통
      confidence_note: 약속 이행을 지점 단위로 보는지 확인 전
      changes_if: 활동과 약속 이행이 지점 단위로 없으면 기존 고도화
    branch-composition:
      value: 기존 유지
      basis: 위촉·인사 정보의 기본 항목.
      confidence: 높음
      confidence_note: 보험사 설계사 관리의 기본 정보
      changes_if: 출신 회사 구분이 통합 뒤 남지 않으면 기존 고도화
    member-areas:
      value: 신규
      basis: 프로필 신호는 진단 모델의 새 산출물 (판정 모델 outputs, uses branch-agenda).
      confidence: 높음
      confidence_note: 원본이 새 산출물로 정함
      changes_if: 없음
    member-assessment:
      value: 기존 고도화
      basis: 교육·훈련 점수는 있고 영역별 수준과 근거 충분도가 더해짐.
      confidence: 보통
      confidence_note: 교육 시스템의 기록 범위가 확인 전
      changes_if: 교육 시스템에 영역별 평가가 없으면 신규
    prior-agenda:
      value: 신규
      basis: 의제와 관리자의 선택, 합의 과제를 이은 기록은 없던 정보로 봄.
      confidence: 보통
      confidence_note: 지점의 면담 기록 방식이 확인 전 (Q-branch-04)
      changes_if: 면담 기록이 시스템에 남아 있으면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 지점 지표와 구성원의 보완 영역 분포를 쓴다 (요건 indicators, bottleneck).
      추론과 업무 흐름: 지표 수신, 병목 찾기, 의제 만들기, 과제 제안의 순서가 정해져 있다 (4절). 병목은 규칙이 가린다.
      리스크와 안전: 관리자가 면담 대상과 주제를 정한다. 지표 변화를 과제의 효과로 단정하지 않는다 (요건 support-tasks).
      비용과 성과: 의제와 과제의 문장만 LLM이 맡는다.
    confidence: 보통
    confidence_note: 관리자에게 개인별 보완 영역이 어디까지 보이는지 모름
    changes_if: 의제를 정해진 양식으로만 내면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 구성 차이나 데이터 지연을 병목으로 올림
  who: 관리자(지점장), 채널 운영 담당
  how: '''병목 아님''으로 닫고 사유(구성, 데이터)를 남긴다. 비교 조건을 고쳐 다시 계산하고 같은 근거로 다시 올리지 않는다.'
- wrong: 면담 의제가 설계사의 상황과 맞지 않음
  who: 관리자(지점장), 설계사 본인
  how: 관리자가 의제를 고치거나 빼고 사유를 남기면 다음 의제에 반영한다. 보완 영역 자체가 틀렸으면 설계사가 설계사 진단·평가의 이의 경로로 바로잡는다.
- wrong: 지원 과제가 병목을 풀지 못함
  who: 채널 운영 담당
  how: 채택 뒤 지표 변화를 보고 과제를 바꾸거나 닫는다. 원인 가설을 고친다.
- wrong: 보여서는 안 되는 정보(성향 원점수, 유형 라벨, 건별 추천 수락 여부)가 화면에 보임
  who: 통제 기준 관리 조직 (준법감시 후보)
  how: 화면 표본 점검으로 찾아 바로 내리고 원인과 재점검 시점을 남긴다.
cases:
- late-feed
- composition-gap
- small-branch
- quality-alert-member
- weak-evidence-member
- trait-request
- acceptance-request
- agenda-rejected
- task-declined
- no-change-after-support
```

#calendar 일정 관리 기능 명세 (업무 그룹: 영업활동 관리 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: calendar
title: 일정 관리 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: activity-management
principles:
- shared-consultation-record
- work-prioritization
permissions:
- PRM-C13
- PRM-P018
- PRM-P019
- PRM-P062
- PRM-P110
- PRM-A013
- PRM-A273
- PRM-A274
requirements:
- id: calendar.register
  information:
  - confirmed-promise
  - schedule
  - restriction-notice
  collaboration:
  - - promise-registration-and-overdue
    - new-promise
  - - customer-change
    - time-change
  - - advisor-decision-and-execution
    - reschedule
  - - contact-restriction
    - scheduled-contact
  outputs:
  - schedule-entry
  cases:
  - register-once
  - incomplete-promise
  - reschedule-replace
  - restriction-hold
  collaboration_cases:
  - - promise-registration-and-overdue
    - register-once
  - - customer-change
    - friday-to-monday
  version: 1
  performer:
  - app.sfa-calendar
  - rule.calendar-dedup
  handoffs:
  - appointment
  change:
    current: 설계사가 상담 뒤 일정 화면을 열어 약속을 직접 입력하고 날짜가 바뀌면 기존 일정을 찾아 고치는 것으로 봄 (가설). 일정이 상담 건과 이어지지 않아 바뀐 약속의 알림이 그대로 남는 일이 있을 것으로 봄.
    difference: 상담·활동 기록에서 설계사가 확인한 약속을 다시 입력하지 않고 같은 상담 건의 일정으로 한 번 등록함. 변경은 이전 약속을 대체하고 무효가 된 리마인드를 끔. 연락 제한이 걸린 예약은 취소하거나 보류로 바꿈.
    kpi_path:
    - - advisor-execution
      - promise-owner-deadline-registration
      - 확인된 약속이 입력 없이 등록돼 담당자·기한을 갖춘 약속의 비율이 오른다
    - - work-efficiency
      - verified-activity-time
      - 등록 요청이 설계사가 확인한 담당·시간·후속 조치와 맞는지를 이 지표가 직접 잰다
    - - work-efficiency
      - admin-time
      - 일정 화면을 열어 다시 입력하는 단계가 없어져 등록 한 건당 작업 시간이 준다
    - - new-advisor-retention
      - calendar-registration-accuracy
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - new-advisor-retention
      - advisor-manual-work-time
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 확인된 약속 가운데 담당·기한을 갖춰 등록된 비율, 등록 내용이 확인된 약속과 일치한 비율, 같은 약속의 중복 등록 건수
    needs:
      data:
      - 설계사가 확인한 약속의 담당·할 일·기한
      - 상담 건 연결
      - 기존 일정과 리마인드 상태
      - 연락 제한 적용 사실
      control:
      - 확인되지 않은 약속은 등록하지 않음
      - 변경과 취소의 이력 보존
      - 연락 제한은 공통 연락 통제가 확인한 것만 반영
      habit:
      - 약속을 일정 화면에 따로 입력하지 않고 기록 확인 단계에서 확정함
    risks:
    - risk: 설계사가 일정 화면에 직접 넣은 약속과 겹쳐 두 번 등록됨
      alternative: 같은 상담 건·시간·할 일을 대조하고 겹치면 하나로 합칠지 설계사에게 물음
    - risk: 변경이 반영되지 않아 옛 리마인드가 울림
      alternative: 대체된 약속의 리마인드를 함께 끄고 검증 사례로 확인함
  judgments:
    class:
      value: 기존 고도화
      basis: 일정 등록과 수정은 있던 기능이고 재입력 단계가 없어지며 상담 건과 이어진 대체·취소가 더해짐.
      confidence: 보통
      confidence_note: 양사 일정 기능이 상담 건과 이어져 있는지 확인 전
      changes_if: 일정이 이미 활동 기록에서 자동 등록되고 있으면 기존 유지 (Q-calendar-01)
      impact: 보통
    kpi_path:
      promise-owner-deadline-registration:
        value: 근거 있음
        basis: 전략 성과 문서에 이 기능의 기여가 '확정된 담당자와 기한을 일정에 등록하도록 지원'으로 적혀 있음.
        confidence: 보통
        confidence_note: 지금 등록률을 모름
        changes_if: 지금도 등록률이 높으면 기여 폭이 작음 (Q-calendar-01)
      verified-activity-time:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 요건의 등록 요청을 직접 잼.
        confidence: 높음
        confidence_note: 지표 문서가 일정 관리의 직접 품질 지표로 정함
        changes_if: 없음
      admin-time:
        value: 근거 있음
        basis: 재입력이 없어지는 경로는 분명하나 일정 입력에 쓰는 시간이 얼마인지는 측정 전.
        confidence: 낮음
        confidence_note: 일정 등록 한 건당 시간의 기준선이 없음
        changes_if: 기준선에서 일정 입력 시간이 작으면 기여 근거 약함
      calendar-registration-accuracy:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      advisor-manual-work-time:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-calendar-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 고객 약속을 지금 어느 일정 기능에 등록하는지, 그 일정이 활동 기록이나 고객과 이어져 있는지 알려 주세요.
    status: 열림
  - id: Q-calendar-02
    kind: 논의
    company: 공통
    to: 현업
    text: 설계사가 일정 화면에 직접 넣은 약속도 상담 건에 잇게 할지 정해 주세요.
    options:
    - 직접 넣은 약속도 상담 건을 고르게 함
    - 기록에서 넘어온 약속만 상담 건에 이음
    recommendation: 직접 넣은 약속도 상담 건을 고르게 함. 이어지지 않은 약속은 변경과 이행 확인에서 빠진다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 일정 등록에 상담 건 연결, 중복 확인, 대체 처리를 더함. 양사 일정 기능의 수준은 확인 전
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 설계사가 확인한 정형 약속을 받으므로 해석 부담이 낮음. 추론과 업무 흐름: 등록·대체·취소의 고정 경로이고 중복과 연락 제한은 정해진 조건. 리스크와 안전: 같은 입력에 같은 결과가 나와야 함. 비용과 성과: 저렴. 모호한 표현의 해석은
        상담·활동 기록이 맡음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: '협업 요건 promise-registration-and-overdue와 customer-change: 약속이나 변경이 확인되면 그 건을 바로 반영'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담·활동 기록과 공통 연락 통제에서 넘어옴. 설계사가 일정 화면에서 직접 고치는 경로도 있음
      question: Q-calendar-02와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 설계사가 이미 확인한 약속과 변경만 반영하므로 다시 승인받지 않음. 연락 제한에 따른 취소·보류는 연락을 막는 쪽으로만 작동'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사의 업무 일정을 다룸. 예약된 연락의 취소는 실제 접촉의 연락 조건 준수와 닿음
      question: 연락 제한에 따른 예약 취소를 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 확인된 약속 등록과 변경 반영
      mode: 일반 애플리케이션
    - step: 중복 확인과 연락 제한에 따른 취소·보류
      mode: 규칙
- id: calendar.remind
  information:
  - schedule
  collaboration: []
  outputs:
  - reminder
  cases:
  - reminder-after-change
  version: 1
  performer: app.sfa-calendar
  handoffs: []
  change:
    current: 일정 기능이 약속 시각 전에 정해진 간격으로 알림을 보내는 것으로 봄 (가설).
    kpi_path:
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
  judgments:
    class:
      value: 기존 유지
      basis: 정해진 시각 전에 알리는 조건 알림은 일정 기능의 기본. 지금 알릴지 기다릴지의 판단은 접촉 추천이 맡음.
      confidence: 보통
      confidence_note: 양사 일정 기능의 알림 범위가 확인 전
      changes_if: 후속 기한(자료 발송 등)에는 알림이 없다고 확인되면 기존 고도화 (Q-calendar-03)
      impact: 작음
    kpi_path:
      follow-up-promise-fulfillment:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-calendar-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 약속과 후속 기한의 알림이 지금 있는지, 통화·방문 약속과 자료 발송 같은 기한을 모두 알리는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 정해진 시각 전에 알리는 조건 알림은 일정 기능의 기본.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: calendar.overdue
  information:
  - schedule
  - fulfillment
  collaboration:
  - - promise-registration-and-overdue
    - deadline-passed
  outputs:
  - overdue-flag
  cases:
  - past-due
  - agreed-change
  collaboration_cases:
  - - promise-registration-and-overdue
    - past-due
  version: 1
  performer: rule.calendar-overdue
  handoffs:
  - time
  change:
    current: 지난 일정은 일정 화면에 그대로 남고 실제로 이행했는지는 설계사가 스스로 챙기는 것으로 봄 (가설). 기한이 지난 약속만 모아 보는 목록은 없을 것으로 봄.
    difference: 기한이 지났는데 이행 기록이 없는 약속을 완료로 넘기지 않고 '이행 확인 필요'로 표시함. 설계사가 이행, 재조정, 보류 가운데 하나를 고르고 사유를 남김. 고객 연락이 필요한지는 접촉 추천이, 남은 준비는 접촉 준비 가이드가 이어받음.
    kpi_path:
    - - follow-up
      - promise-fulfilled
      - 이행 기록이 없는 약속이 드러나 놓친 약속을 그날 처리하게 된다
    - - advisor-execution
      - overdue-promise-resolution-time
      - 기한이 지난 약속이 바로 표시돼 해결까지 걸리는 시간이 준다
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 기한이 지난 약속 가운데 이행·재조정·보류 상태와 사유가 남은 비율, 기한 경과부터 해결까지 걸린 시간의 중앙값, 미해결 약속 수
    needs:
      data:
      - 등록된 약속의 기한
      - 상담·활동 기록의 이행 기록
      - 고객과 합의한 변경 이력
      control:
      - 이행 기록 없이 완료로 처리하지 않음
      - 합의한 변경은 변경 시점과 사유를 보존
      - 관리자는 건별이 아닌 지점 집계로 봄
      habit:
      - 기한이 지난 약속의 상태를 그날 정리함
    risks:
    - risk: 이행했는데 기록이 없어 지연으로 표시됨
      alternative: 설계사가 한 번에 이행 확인을 남기게 하고 그 기록을 상담 건에 이음
    - risk: 표시가 쌓여 설계사가 보지 않게 됨
      alternative: 기한과 고객 영향이 큰 순서로 보이고 지금 알릴지는 접촉 추천이 판단함
  judgments:
    class:
      value: 기존 고도화
      basis: 기한 조건 알림은 있던 기능이고 이행 기록과 대조해 확인이 필요한 약속만 가려 다음 기능으로 넘기는 부분이 더해짐.
      confidence: 보통
      confidence_note: 지금 기한 경과 목록이 있는지 확인 전
      changes_if: 이행 기록과 대조한 미이행 목록이 이미 있으면 기존 유지 (Q-calendar-04)
      impact: 보통
    kpi_path:
      promise-fulfilled:
        value: 근거 있음
        basis: 지표 문서에 이 기능의 기여가 '확인된 기한을 등록하고 필요한 시점에 알림'으로 적혀 있음. 기한 내 이행 자체는 설계사 실행에 달림.
        confidence: 보통
        confidence_note: 표시가 이행으로 이어지는 정도를 본 자료가 없음
        changes_if: 표시 뒤에도 해결 시간이 줄지 않으면 기여 근거 약함
      overdue-promise-resolution-time:
        value: 근거 있음
        basis: 기한 초과 약속을 드러내는 것이 해결의 첫 단계임. 지표 문서에는 이 지표를 지원하는 기능이 아직 없음.
        confidence: 보통
        confidence_note: 지금 해결 시간의 기준선이 없음
        changes_if: 약속과 이행 기록이 이어지지 않아 측정이 안 되면 다시 봄
      follow-up-promise-fulfillment:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 2
      - 다음 3
      basis: 기한이 지난 약속은 시간이 걸려 있고 놓치기 쉽다. 고객 연락의 제안은 접촉 추천이 만든다.
      confidence: 보통
      confidence_note: 접촉 추천의 알림과 겹치지 않게 고르는 일만 맡는다는 가설
      changes_if: 접촉 추천의 알림만으로 충분하면 필요 없음으로 둔다.
  questions:
  - id: Q-calendar-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 기한이 지난 약속을 지금 어떻게 챙기는지, 미이행 약속을 모아 보는 목록이나 알림이 있는지 알려 주세요.
    status: 열림
  - id: Q-calendar-05
    kind: 논의
    company: 공통
    to: 현업
    text: 기한이 지난 약속을 관리자가 어디까지 볼지 정해 주세요.
    options:
    - 설계사 본인만 건별로 보고 관리자는 지점 집계만 봄
    - 관리자도 건별로 봄
    recommendation: 설계사 본인만 건별로 보고 관리자는 지점 집계만 봄. 건별 감독은 위촉 계약과 부딪힐 위험이 있습니다(102 설계 2.5절).
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 일정의 기한 알림에 이행 기록 대조와 상태·사유 기록을 더함
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 기한과 이행 기록 유무를 대조하는 정형 판단. 추론과 업무 흐름: 기한 경과, 이행 기록 없음, 합의된 변경 여부라는 정해진 조건. 리스크와 안전: 완료로 잘못 넘기지 않는 일관성이 중요. 비용과 성과: 저렴. 연락이 필요한지는 접촉
        추천이 판단'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 낮음
      basis: 협업 요건의 시작 계기가 '후속 기한이 지났는데 이행 기록이 없다'라는 사건. 지난 뒤 얼마 안에 표시해야 하는지는 확인 전
      question: 기한이 지난 뒤 언제까지 표시돼야 하는지(바로, 다음 날 아침) 정해 주세요.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 기한 경과를 일정 관리가 먼저 감지해 접촉 추천과 접촉 준비 가이드로 넘김 (협업 요건 promise-registration-and-overdue)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 표시는 설계사에게 확인을 요청할 뿐 약속을 완료나 불이행으로 확정하지 않음. 상태는 설계사가 고름'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사의 업무 상태 표시. 관리자 열람 범위는 확인 전
      question: Q-calendar-05와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
- id: calendar.availability
  information:
  - schedule
  - advisor-time
  collaboration:
  - - work-priority-and-timing
    - available-time
  - - campaign-to-advisor
    - promise-conflict
  - - login-resume
    - appointments
  - - resume-on-condition
    - appointment-change
  outputs:
  - time-view
  cases:
  - existing-appointment
  - time-unknown
  version: 1
  performer: app.sfa-calendar
  handoffs:
  - time
  change:
    current: 설계사가 일정 화면에서 약속과 빈 시간을 직접 보는 것으로 봄 (가설). 설계사의 개인 일정이 회사 시스템에 있는지는 확인 전.
  judgments:
    class:
      value: 기존 유지
      basis: 약속과 빈 시간 조회는 일정 기능의 기본. 접촉 추천 등이 같은 조회 결과를 받아 쓰는 연결만 생김.
      confidence: 낮음
      confidence_note: 설계사 일정이 회사 시스템에 얼마나 들어 있는지 모름
      changes_if: 설계사가 개인 캘린더를 주로 쓰면 가용 시간을 받는 방법을 새로 정해야 해 기존 고도화 (Q-calendar-06)
      impact: 보통
  questions:
  - id: Q-calendar-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사의 일정과 가용 시간이 회사 시스템에 있는지, 개인 캘린더를 주로 쓰는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 약속과 빈 시간 조회는 일정 기능의 기본.'
      question: Q-calendar-06의 답에 따라 기존 시스템 개선으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
information:
  confirmed-promise:
  - activity
  schedule:
  - activity
  advisor-time:
  - advisor
  fulfillment:
  - execution-outcome
  restriction-notice:
  - consent
outputs:
  schedule-entry:
  - activity
  reminder:
  - activity
  overdue-flag:
  - activity
  time-view:
  - activity
information_change:
  confirmed-promise:
    current: 없음. 설계사가 일정 화면에 직접 입력하는 것으로 봄 (가설).
    difference: 상담·활동 기록에서 설계사가 확인한 담당·할 일·기한이 원문 근거와 상담 건 연결을 갖고 넘어온다.
  schedule:
    current: 약속 일시와 알림은 일정 기능에 있는 것으로 봄 (가설).
    difference: 상담 건 연결과 변경·취소 이력과 이행 확인 상태가 더해진다.
  advisor-time:
    current: 설계사 일정은 회사 일정 기능이나 개인 캘린더에 있는 것으로 봄 (가설).
  fulfillment:
    current: 이행 여부는 활동 기록에 따로 남거나 남지 않는 것으로 봄 (가설).
    difference: 약속과 이행 기록을 이어 기한 경과를 가린다.
  restriction-notice:
    current: 동의 철회와 채널 제한은 동의 관리 원천에 있는 것으로 봄 (가설).
judgments:
  information:
    confirmed-promise:
      value: 기존 고도화
      basis: 약속 자체는 있던 정보이고 확인 상태와 원문 근거와 상담 건 연결이 더해짐.
      confidence: 보통
      confidence_note: 약속 등록 관행이 확인 전
      changes_if: 약속을 시스템에 등록하지 않고 있으면 신규 (Q-calendar-01)
    schedule:
      value: 기존 고도화
      basis: 일정과 알림은 있던 정보이고 상담 건 연결과 이행 확인 상태가 더해짐.
      confidence: 보통
      confidence_note: 일정 기능의 수준이 확인 전
      changes_if: 일정이 이미 활동 기록과 이어져 있으면 기존 유지 (Q-calendar-01)
    advisor-time:
      value: 기존 유지
      basis: 설계사 일정과 빈 시간은 일정 기능의 기본 정보.
      confidence: 낮음
      confidence_note: 개인 캘린더 사용 여부를 모름
      changes_if: 회사 시스템에 일정이 없으면 기존 고도화 (Q-calendar-06)
    fulfillment:
      value: 기존 고도화
      basis: 활동 결과는 있던 정보이고 약속과 짝짓는 쓰임이 더해짐.
      confidence: 보통
      confidence_note: 약속과 활동 기록이 이어지는지 확인 전
      changes_if: 이행 여부를 지금 남기지 않으면 신규 (Q-calendar-04)
    restriction-notice:
      value: 기존 유지
      basis: 동의와 연락 제한은 회사가 이미 관리하는 원천.
      confidence: 보통
      confidence_note: 목적·채널별 관리 여부는 접촉 추천 명세의 확인 대상
      changes_if: 동의를 목적·채널별로 나누지 않으면 기존 고도화
  implementation:
    value: 애플리케이션
    basis:
      데이터와 맥락: 확인된 약속과 기한 같은 정형 데이터를 쓴다 (요건 register).
      추론과 업무 흐름: 등록, 알림, 기한 경과 확인이 정해진 규칙이다. 모호한 표현의 해석은 이 기능이 하지 않는다 (3절 다루지 않는 것).
      리스크와 안전: 확인된 약속만 등록하고 고객에게 나가는 알림은 다루지 않는다.
      비용과 성과: 네 요건 모두 앱 기능과 규칙으로 낸다. LLM 단계가 없다.
    confidence: 높음
    confidence_note: 요건 넷의 실행 수단이 모두 앱 기능과 규칙임
    changes_if: 원문에서 약속을 찾는 일을 이 기능으로 옮기면 다시 본다.
    impact: 작음
    decided: null
    decided_reason: null
correction:
- wrong: 등록된 약속의 시간·담당·할 일
  who: 담당 설계사와 일정 관리 운영
  how: 설계사가 일정에서 고치고 고친 내용이 상담 건의 약속 기록에도 반영된다. 운영 담당이 등록 정확률 표본을 검수한다.
- wrong: 이행했는데 기한 경과로 표시된 약속
  who: 담당 설계사
  how: 이행 확인을 남기면 표시가 내려가고 이행 기록이 상담 건에 이어진다.
- wrong: 바뀌거나 취소된 약속의 리마인드
  who: 담당 설계사와 일정 관리 운영
  how: 설계사가 알리면 운영 담당이 대체·취소 연결 기준을 고치고 같은 사례를 다시 검증한다.
cases:
- register-once
- incomplete-promise
- reschedule-replace
- restriction-hold
- reminder-after-change
- past-due
- agreed-change
- existing-appointment
- time-unknown
```

#campaign-review 캠페인 성과 분석과 후속 제안 기능 명세 (업무 그룹: 캠페인 성과 관리)

```yaml
okf_version: '0.3'
type: Functional Specification
id: campaign-review
title: 캠페인 성과 분석과 후속 제안 기능 명세
status: draft
version: 5
updated: '2026-11-16'
work_group: campaign-performance
principles:
- decision-reasons-and-outcomes
permissions:
- PRM-C02
- PRM-C13
- PRM-P067
- PRM-P068
- PRM-P090
- PRM-P092
- PRM-P095
- PRM-A084
- PRM-A175
- PRM-A182
- PRM-A183
- PRM-A184
- PRM-A185
- PRM-A186
- PRM-A187
- PRM-A188
- PRM-A189
- PRM-A190
- PRM-A191
- PRM-D046
requirements:
- id: campaign-review.attribute
  information:
  - population
  - contact-response
  - execution-outcome
  - contracts
  - evaluation-criteria
  collaboration:
  - - consultation-outcome-feedback
    - campaign-aggregation
  outputs:
  - attribution
  cases:
  - outside-window
  - unconfirmed-response
  version: 1
  performer: app.campaign-management
  handoffs:
  - population
  - response
  change:
    current: 캠페인 관리 도구가 발송 건수, 반응, 계약 건수를 캠페인별로 집계하고 있을 것으로 봄 (가설). 설계사가 실제로 연락했는지와 고객 반응은 수기 보고에 기대거나 집계에 들지 않을 것으로 봄.
    difference: 상담 건 기록에서 권한 범위의 캠페인 접촉, 반응, 유효 상담 결과를 받아 확정 대상과 관찰 기간에 맞는 건만 캠페인에 귀속한다. 고객 진술, 설계사가 확인한 사실, 추정을 구분해 받고 추정은 반응으로 세지 않는다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 유효 상담을 배정군과 비교군에 같은 기준으로 귀속해야 둘의 차이를 잰다
    - - channel-productivity
      - recommendation-to-consultation
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    - - new-channel-sales
      - new-channel-consultation
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 귀속한 건 가운데 표본 검수에서 관찰 조건과 맞은 비율, 수기 보고 없이 집계한 캠페인의 비율
    needs:
      data:
      - 캠페인 후보에서 온 접촉이라는 표시가 붙은 상담 건 기록
      - 유효 상담 기준과 관찰 기간
      - 계약 성립 실적
      control:
      - 집계 단위를 고객군과 채널로 제한하고 설계사 개인별 수락률을 내지 않음 (PRM-C02)
      habit:
      - 설계사가 캠페인 접촉의 결과를 상담 기록에 남김
    risks:
    - risk: 기록되지 않은 접촉이 많아 반응이 낮게 잡힘
      alternative: 기록률을 함께 내고 기록률이 기준에 못 미치는 고객군은 판단 보류로 표시
    - risk: 캠페인과 무관한 상담이 캠페인 실적으로 귀속됨
      alternative: 접촉 목적이 캠페인으로 표시되고 관찰 기간 안에 든 건만 귀속하고 그 기준을 평가 기준에 고정
    kpi_role: measurement-evidence
  judgments:
    class:
      value: 기존 고도화
      basis: 캠페인별 반응·계약 집계는 있던 기능이고, 상담 건 기록과 이어 수기 보고 없이 귀속하는 방식이 달라짐
      confidence: 보통
      confidence_note: 지금 반응과 실적을 모으는 경로를 확인하지 못함
      changes_if: 지금도 설계사의 접촉 결과가 캠페인 도구에 자동으로 들어오면 기존 유지 (Q-campaign-review-01)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 기능별 성과 지표가 유효 상담을 같은 기준으로 비교하는 일을 이 기능의 기여로 적음 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 상담 기록의 캠페인 표시가 얼마나 채워질지 모름
        changes_if: 캠페인 접촉을 상담 기록에서 가르지 못하면 기여 근거 약함
      recommendation-to-consultation:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      new-channel-consultation:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-campaign-review-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인의 반응과 실적을 지금 어떻게 모으는지 (자동 집계, 설계사 수기 보고, 지점 취합)
    status: 열림
  - id: Q-campaign-review-02
    kind: 확인
    company: 공통
    to: 현업
    text: 접촉 뒤 며칠 안의 상담과 계약을 캠페인 성과로 보는지, 귀속 기준이 정해져 있는지
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 캠페인 집계에 상담 건 기록의 접촉·반응 결과를 이음 (연결 response, 협업 요건 consultation-outcome-feedback)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 확인 상태가 붙은 정형 기록. 추론과 업무 흐름: 정해진 귀속 기준을 적용해 세는 고정 경로. 리스크와 안전: 같은 기준으로 같은 값이 나와야 비교가 됨. 비용과 성과: 건수가 많아 저렴한 처리가 맞음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 월·분기 주기의 플라이휠이고 운영 중 검토에도 쓰이므로 정해진 주기로 갱신한다고 봄
      question: 운영 중 검토에 필요한 갱신 주기(일, 주)를 확인해야 합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담 건 기록과 캠페인 대상 선정에서 정보가 들어옴 (연결 response, population)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 정해진 기준으로 세는 집계이고 고객에게 나가는 행동이 없음. 귀속의 품질은 고객 마케팅 운영이 표본으로 검수함 (2절)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 권한 범위의 기록을 고객군과 채널 단위로 집계함. 설계사 개인별 수치는 내지 않음 (3절)
      question: 캠페인 집계에 쓰는 상담 기록의 범위를 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: campaign-review.effect
  information:
  - population
  - evaluation-criteria
  uses_outputs:
  - attribution
  collaboration:
  - - campaign-performance-feedback
    - primary
  collaboration_cases:
  - - campaign-performance-feedback
    - compare-window
  - - campaign-performance-feedback
    - insufficient-results
  outputs:
  - effect
  cases:
  - window-open
  - contaminated-holdout
  - no-holdout-review
  version: 1
  performer:
  - app.campaign-pretest
  - agent.campaign-review
  handoffs:
  - outcome
  models:
  - model.campaign-pretest
  change:
    current: 성과를 반응률과 계약 건수로 보고하고 있을 것으로 봄 (가설). 캠페인이 없어도 가입했을 고객의 실적이 성과에 섞여 있음.
    difference: 배정군과 비교 집단의 유효 상담률과 계약 성립률을 같은 관찰 기간으로 견줘 증분 효과를 고객군과 채널별로 낸다. 관찰 기간이 끝나지 않은 고객군은 미확정으로 두고 우열을 정하지 않는다. 사전평가의 기대값과 실측의 차이도 함께 남긴다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 배정군과 비교군의 유효 상담률 차이를 같은 자격과 기간으로 내는 일이 이 지표의 측정이다
    measure: 캠페인으로 늘어난 유효 상담 비율을 낸 캠페인의 비율, 사전평가의 기대값과 실측의 차이
    needs:
      data:
      - 확정 대상과 비교 집단 배정 이력
      - 귀속 집계
      - 사전평가의 기대값
      control:
      - 비교 기준을 평가 도중에 바꾸지 않음
      - 미확정 결과를 확정 성과로 보고하지 않음
      habit:
      - 마케팅 담당과 경영진이 반응률 대신 증분 효과로 보고받음
    risks:
    - risk: 고객군을 잘게 나눠 우연한 차이를 효과로 읽음
      alternative: 최소 표본에 못 미치는 칸은 수치 대신 표본 부족으로 표시
    - risk: 비교 집단 없이 운영한 캠페인의 결과를 증분 효과처럼 내놓음
      alternative: 과거 고객군과 견줘 낸 값은 참고로 구분하고 인과 해석의 한계를 붙임
  judgments:
    class:
      value: 신규
      basis: 비교 집단과 견준 증분 효과는 지금 집계에 없고 반응률과 계약 건수만 있을 것으로 봄
      confidence: 낮음
      confidence_note: 고객사의 현재 분석 수준과 비교 집단 수용 여부가 확인 전 (102 설계 부록 4)
      changes_if: 대조군 대비 분석을 이미 하고 있으면 기존 고도화 (Q-campaign-review-03)
      impact: 큼
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 지표의 산식이 배정군과 비교군의 유효 상담률 차이이고 이 요건이 그 값을 냄 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 무작위 배정이 어려우면 유사 비교군을 써야 해 해석에 한계가 있음
        changes_if: 비교 집단과 과거 고객군 비교를 모두 쓰지 못하면 기여 근거 약함
  questions:
  - id: Q-campaign-review-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 성과 보고서에 지금 들어가는 지표는 무엇인지, 대조군이나 과거 고객군과 견주는지
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 증분 효과 분석은 지금 집계에 없다고 봄 (change.current 가설)
      question: 캠페인 관리 도구의 분석 기능으로 대조군 비교가 되는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 정형 귀속 집계. 추론과 업무 흐름: 차이와 표본 기준은 정해진 산식으로 계산함. 리스크와 안전: 수치를 생성형으로 만들면 안 됨. 비용과 성과: 계산은 저렴하고 격차의 해석과 한계 서술만 에이전트가 맡음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: '협업 요건 campaign-performance-feedback의 시작 사건: 평가 기간이 끝나거나 운영 중 검토 조건에 도달'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 평가 기간 종료나 검토 조건이 시작시키고 결과는 후속 제안이 씀 (4절)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 수치와 해석은 근거이고 성과의 판정과 다음 캠페인은 마케팅 담당이 정함 (2절). 미확정 결과는 우열을 정하지 않음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 고객군과 채널 단위의 통계이고 고객에게 나가는 행동이 없음
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 증분 효과와 표본 기준 계산
      mode: 일반 애플리케이션
    - step: 격차의 해석과 한계 서술
      mode: LLM 판단
- id: campaign-review.propose
  information:
  - population
  - stall-summary
  - evaluation-criteria
  uses_outputs:
  - attribution
  - effect
  collaboration:
  - - campaign-performance-feedback
    - primary
  - - campaign-performance-feedback
    - plan-change
  - - campaign-performance-feedback
    - segment-change
  - - campaign-performance-feedback
    - new-target
  outputs:
  - proposal
  cases:
  - effect-differs-by-segment
  - no-effect
  - window-open
  version: 1
  performer: agent.campaign-review
  handoffs:
  - outcome
  - replan
  models:
  - model.campaign-pretest
  change:
    current: 마케팅 담당이 성과 보고서를 쓰고 회의에서 다음 캠페인을 논의하고 있을 것으로 봄 (가설). 제안의 근거와 채택 여부는 다음 기획과 이어져 남지 않음.
    difference: 증분 효과, 선정에서 제외되거나 빠진 고객, 단계별 체류 사유 집계를 함께 읽어 캠페인마다 유지·변경·재캠페인 가운데 하나를 근거와 함께 제안한다. 변경이면 고객군 정의, 적용 조건, 채널과 운영 방식, 검증 방식 가운데 무엇을 바꿀지 가려 캠페인 기획·사전평가에
      넘긴다. 다음 캠페인은 마케팅 담당이 정한다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 효과가 확인된 고객군과 채널은 유지하고 효과가 없던 곳의 조건을 바꾸면 다음 캠페인의 증분 효과가 오른다
    measure: 제안 가운데 채택됐거나 채택하지 않은 이유가 남은 비율, 제안을 반영한 다음 캠페인의 증분 효과 변화
    needs:
      data:
      - 증분 효과와 귀속 집계
      - 선정·제외 근거
      - 단계별 체류 사유 집계
      control:
      - 마케팅 담당이 승인하기 전에는 제안을 기획에 반영하지 않음
      - 제안의 근거에 설계사 개인별 수치를 쓰지 않음
      habit:
      - 마케팅 담당이 채택 여부와 이유를 남김
    risks:
    - risk: 효과가 난 이유를 지어내 그럴듯한 변경안을 냄
      alternative: 제안마다 근거 수치와 확인 상태를 붙이고 근거가 없는 원인 설명은 가설로 표시
    - risk: 반응이 좋은 고객군에 같은 캠페인을 되풀이해 고객 피로와 연락 제한 요청이 늚
      alternative: 재캠페인 제안에 같은 고객의 최근 캠페인 접촉 횟수와 수신 거부의 변화를 함께 표시
  judgments:
    class:
      value: 신규
      basis: 성과를 읽고 유지·변경·재캠페인을 가리는 일은 지금 담당자가 보고서와 회의에서 하는 판단이고 시스템에는 없을 것으로 봄
      confidence: 보통
      confidence_note: 캠페인 도구가 자동 권고를 주는지 확인하지 못함
      changes_if: 캠페인 도구가 성과 기반 권고를 이미 주고 있으면 기존 고도화 (Q-campaign-review-04)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 기능별 성과 지표가 결과를 다음 캠페인의 유지·변경안에 반영하는 일을 이 기능의 기여로 적음 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 제안이 다음 캠페인의 효과를 높였는지는 여러 차례 운영해야 드러남
        changes_if: 캠페인 주기가 길어 전후를 견줄 횟수가 안 나오면 기여 근거 약함
  questions:
  - id: Q-campaign-review-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 성과 분석과 다음 캠페인 기획을 같은 부서가 맡는지, 캠페인 도구가 성과 기반 권고를 주는지 (부서가 다르면 두 기능을 합친 것을 다시 봄)
    status: 열림
  - id: Q-campaign-review-05
    kind: 논의
    company: 공통
    to: 현업
    text: 재캠페인을 제안할 때 같은 고객의 캠페인 접촉 횟수에 상한을 둘지
    options:
    - 상한을 두지 않음
    - 기간별 상한을 둠
    recommendation: 기간별 상한을 둠. 상한 값은 현업이 정한다
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 유지·변경·재캠페인 제안은 지금 시스템에 없다고 봄 (change.current 가설). 업무 분류의 역할 설명에 있는 일
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 수치, 서술형 체류 사유, 제외·누락 근거를 함께 읽음. 추론과 업무 흐름: 결과에 따라 고객군·조건·채널·검증 방식 가운데 바꿀 곳과 넘길 기능이 달라짐. 리스크와 안전: 제안이고 마케팅 담당이 정함. 비용과 성과: 캠페인마다 한 번'
      question: 유지·변경·재캠페인을 가르는 기준이 수치 임계값으로 정해지면 규칙으로 충분한지 견줘 정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: '4절: 증분 효과 분석이 끝나면 캠페인 단위로 시작'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 낮음
      basis: 마케팅 담당이 제안과 근거를 성과 화면에서 보고 채택한다고 봄. 대화로 근거를 되묻는 길도 있음
      question: 후속 제안을 성과 화면에서 보는지 대화로 받는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 마케팅 담당이 다음 캠페인을 정함 (103 과제 설명). 승인한 제안만 캠페인 기획·사전평가에 넘어감. 판단 지원과의 경계는 해석에 기댐'
      question: 제안을 채택하면 바로 재기획이 시작되는지, 제안은 참고 자료로만 두는지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 고객에게 나가는 행동이 없고 다음 캠페인은 기획의 승인 절차를 다시 거침
      question: null
      decided: null
      decided_reason: null
- id: campaign-review.share
  information:
  - evaluation-criteria
  uses_outputs:
  - attribution
  - effect
  collaboration: []
  outputs:
  - campaign-view
  cases:
  - advisor-level-request
  version: 1
  performer: app.campaign-management
  handoffs:
  - campaignView
  change:
    current: 캠페인 성과는 마케팅 보고서에, 영업 실적은 영업 현황 화면에 따로 있을 것으로 봄 (가설). 목표 대비 진도에서 캠페인에서 온 상담과 전환을 나눠 보지 못함.
    difference: 캠페인별 반응, 유효 상담, 전환 집계를 영업 현황·목표 모니터링에 넘겨 채널과 지점 단위의 목표 대비 진도에서 캠페인에서 온 몫을 나눠 보게 한다. 설계사 개인별 후보 수락 여부는 넘기지 않는다.
    kpi_path:
    - - channel-productivity
      - recommendation-to-consultation
      - 캠페인에서 온 추천을 배정 DB와 나눠 집계할 근거를 준다
    measure: 영업 현황의 상담·전환 집계 가운데 캠페인 출처가 표시된 비율
    needs:
      data:
      - 캠페인별 귀속 집계
      - 영업 현황의 집계 단위와 기간
      control:
      - 넘기는 단위를 채널·지점·고객군으로 제한
      - 관리자가 설계사의 건별 수락 여부를 보지 못하게 함 (PRM-C01)
      habit: []
    risks:
    - risk: 지점 단위의 캠페인 전환이 지점장이 설계사를 압박하는 근거로 쓰임
      alternative: 지점 수치에 고객군 구성의 차이를 함께 표시하고 설계사 단위로 내려가는 조회를 막음
  judgments:
    class:
      value: 기존 고도화
      basis: 캠페인 집계와 영업 현황은 각각 있던 것이고, 둘을 이어 캠페인에서 온 몫을 나눠 보이는 점이 달라짐
      confidence: 낮음
      confidence_note: 102 설계가 더한 후보 연결이고 영업 현황 쪽 요건과 맞춰 보지 못함
      changes_if: 영업 현황이 캠페인 출처를 이미 나눠 보이면 기존 유지 (Q-campaign-review-06)
      impact: 작음
    kpi_path:
      recommendation-to-consultation:
        value: 기여 근거 약함
        basis: 구분 집계의 근거를 줄 뿐이고 지표의 값을 움직이는 행동이 없음
        confidence: 보통
        confidence_note: 지표 설명이 캠페인의 구분 집계를 요구하나 기여 기능에 이 기능이 없음
        changes_if: 캠페인 몫을 본 관리자나 마케팅 담당의 조치가 기록되면 근거 있음
  questions:
  - id: Q-campaign-review-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 영업 현황 화면이 캠페인 출처별 상담과 계약을 지금 나눠 보이는지, 누가 어느 단위까지 보는지
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 캠페인 집계를 영업 현황에 잇는 후보 연결 (campaignView, 102 설계 D-02). 영업 현황 쪽 요건은 확인 전
      question: 영업 현황·목표 모니터링이 캠페인별 집계를 받아 보이는 요건을 두는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 정형 집계. 추론과 업무 흐름: 정해진 단위로 넘기는 고정 경로. 리스크와 안전: 넘기는 단위를 규칙으로 제한해야 함. 비용과 성과: 집계 전달이라 저렴'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 귀속 집계의 갱신 주기를 따른다고 봄
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 영업 현황·목표 모니터링이 받아 감 (연결 campaignView)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 집계의 전달이고 판단을 담지 않음. 넘기는 단위는 미리 정한 통제를 따름'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 채널·지점·고객군 단위의 집계임. 설계사 개인별 수락 여부를 넘기지 않는 것이 구조의 전제 (102 설계 2.3절)
      question: 지점 단위 캠페인 수치의 열람 권한을 누가 정하는지 확인이 필요합니다.
      decided: null
      decided_reason: null
information:
  population:
  - campaign
  contact-response:
  - activity
  execution-outcome:
  - execution-outcome
  contracts:
  - policy
  evaluation-criteria:
  - kpi-definition
  stall-summary:
  - journey-hold
outputs:
  attribution:
  - kpi-observation
  effect:
  - kpi-observation
  proposal:
  - campaign
  campaign-view:
  - kpi-observation
information_change:
  population:
    current: 캠페인 대상 명단이 캠페인 관리 도구에 있을 것으로 봄 (가설)
    difference: 배정군과 비교 집단의 구분과 비교 기준, 선정·제외 근거가 함께 옴
  contact-response:
    current: 발송과 반응 기록이 캠페인 도구에, 설계사의 접촉 기록이 활동 관리에 따로 있을 것으로 봄 (가설)
    difference: 상담 건 기록에서 캠페인 표시가 붙은 접촉과 반응을 받음
  execution-outcome:
    current: 설계사가 제안을 받아 실제로 한 일과 고객 반응을 구분한 기록은 없을 것으로 봄 (가설)
    difference: 확인된 실행과 반응을 확인 상태와 함께 받아 관찰 조건이 맞는 건만 씀
  contracts:
    current: 계약 성립 실적이 계약 원장에 있을 것으로 봄 (가설)
  evaluation-criteria:
    current: 캠페인의 평가 기간과 귀속 기준은 보고서마다 다르게 쓸 것으로 봄 (가설)
    difference: 승인된 평가 기간, 모집단, 비교 기준을 캠페인마다 고정해 받음
  stall-summary:
    current: 상담이 멈춘 이유를 캠페인 단위로 모은 정보는 없을 것으로 봄 (가설)
    difference: 상담 건 기록의 체류 사유를 확인 상태와 함께 캠페인과 고객군 단위로 집계해 받음
judgments:
  information:
    population:
      value: 기존 고도화
      basis: 대상 명단은 있던 정보이고 비교 집단의 구분과 선정 근거가 더해짐
      confidence: 보통
      confidence_note: 지금 명단에 남는 항목을 확인하지 못함
      changes_if: 대조군 구분이 이미 명단에 있으면 기존 유지
    contact-response:
      value: 기존 고도화
      basis: 접촉과 반응 기록은 있던 정보이고 캠페인 표시를 달아 상담 건 기록에서 받는 점이 달라짐
      confidence: 보통
      confidence_note: 설계사의 접촉 기록 수준이 확인 전
      changes_if: 설계사 접촉이 시스템에 거의 남지 않으면 신규 (Q-campaign-review-01)
    execution-outcome:
      value: 신규
      basis: 설계사 결정과 실행 결과 기록은 Project W가 새로 쌓는 정보임 (업무 데이터 정의 execution-outcome)
      confidence: 보통
      confidence_note: 접촉 추천과 상담·활동 기록의 명세가 정한 범위를 따름
      changes_if: 활동 관리가 제안과 실행을 이미 구분해 남기면 기존 고도화
    contracts:
      value: 기존 유지
      basis: 계약 성립 실적은 계약 원장의 기본 정보임
      confidence: 보통
      confidence_note: 캠페인과 계약을 잇는 식별 기준이 확인 전
      changes_if: 계약을 캠페인 대상 고객과 잇지 못하면 기존 고도화
    evaluation-criteria:
      value: 신규
      basis: 평가 기간과 모집단과 비교 기준을 정한 측정 기준은 KPI 관리 기준이 새로 두는 정보임
      confidence: 낮음
      confidence_note: 양사의 캠페인 평가 기준이 문서로 있는지 모름
      changes_if: 귀속 기준이 이미 정해져 있으면 기존 고도화 (Q-campaign-review-02)
    stall-summary:
      value: 신규
      basis: 체류 사유와 확인 상태는 Project W가 상담 건 기록에 새로 쌓는 정보임 (업무 데이터 정의 journey-hold)
      confidence: 보통
      confidence_note: 양사가 보류 사유 코드를 쓰는지 확인 전
      changes_if: 보류 사유를 코드로 남기고 집계하고 있으면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 캠페인의 반응과 실적 집계, 체류 이유 요약을 쓴다 (요건 attribute, propose).
      추론과 업무 흐름: 귀속, 효과 분석, 제안, 공유의 순서가 정해져 있다 (4절).
      리스크와 안전: 다음 캠페인은 마케팅 담당이 정한다. 추정은 반응으로 세지 않는다 (요건 attribute).
      비용과 성과: 집계와 증분 계산은 앱 기능이고 제안 문장만 LLM이 맡는다 (요건 effect, propose).
    confidence: 보통
    confidence_note: 비교 집단을 둘 수 있는지 모름
    changes_if: 제안을 효과 수치의 정해진 문구로만 내면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 캠페인과 무관한 건이 귀속되거나 귀속할 건이 빠짐
  who: 고객 마케팅 운영
  how: 표본 검수에서 귀속 기준과 대조해 고치고 집계를 다시 낸다
- wrong: 증분 효과의 해석
  who: 마케팅 담당
  how: 근거 수치와 비교 기준을 열어 확인하고 해석을 고치거나 미확정으로 돌린다
- wrong: 유지·변경·재캠페인 제안
  who: 마케팅 담당
  how: 채택하지 않고 이유를 남긴다. 이유는 다음 제안의 근거에 들어간다
cases:
- outside-window
- unconfirmed-response
- window-open
- contaminated-holdout
- no-holdout-review
- effect-differs-by-segment
- no-effect
- advisor-level-request
```

#coach AI 코칭·셀프 트레이닝 기능 명세 (업무 그룹: 설계사·지점 역량 분석)

```yaml
okf_version: '0.3'
type: Functional Specification
id: coach
title: AI 코칭·셀프 트레이닝 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: capability-analysis
principles:
- adaptive-advisor-support
- benchmark-effective-behaviors
- decision-reasons-and-outcomes
permissions:
- PRM-C03
- PRM-C11
- PRM-C12
- PRM-C13
- PRM-P031
- PRM-P032
- PRM-P033
- PRM-P034
- PRM-P064
- PRM-P065
- PRM-P077
- PRM-P078
- PRM-A033
- PRM-A103
- PRM-A127
- PRM-A128
- PRM-A129
- PRM-A130
- PRM-A131
- PRM-A132
- PRM-A133
- PRM-A134
- PRM-A135
- PRM-A136
- PRM-A137
- PRM-A138
- PRM-A139
- PRM-D030
- PRM-D032
- PRM-D049
requirements:
- id: coach.task-plan
  information:
  - improvement-signal
  - assessment-evidence
  - reviewed-behaviors
  - upcoming-consultation
  - practice-history
  collaboration:
  - - diagnosis-to-coaching
    - task-identified
  collaboration_cases:
  - - diagnosis-to-coaching
    - appropriate-analogue
  - - diagnosis-to-coaching
    - too-few-observations
  outputs:
  - task-proposal
  cases:
  - evidence-linked-task
  - weak-evidence
  - no-reviewed-behavior
  - advisor-picks-other
  version: 1
  performer: agent.coach
  handoffs:
  - improve
  - behaviors
  - practiceTask
  models:
  - model.advisor-profile
  - model.effective-behavior
  change:
    current: 교육 시스템이 직급이나 경력에 따라 과정을 배정하고, 개인별 과제는 지점장이나 코치가 면담에서 말로 정할 것으로 봄 (가설).
    difference: 보완 영역과 근거, 현업 검토를 거친 행동과 적용 조건, 다가오는 상담을 이어 설계사별 연습 과제를 제안한다. 과제마다 왜 이 과제인지 근거를 보인다. 설계사가 고르고 고친다.
    kpi_path:
    - - skill-growth
      - coaching-fit
      - 과제마다 진단 근거와 적용 상황이 붙어 검수에서 일치로 판정되는 과제가 늘어난다.
    - - advisor-capability
      - coaching-task-fit
      - 진단 근거와 설계사의 업무 상황을 함께 반영한 과제만 제안한다.
    measure: 검수한 코칭 과제 가운데 진단 근거와 업무 상황을 모두 반영한 비율, 설계사가 제안을 고쳐 쓴 비율과 사유.
    needs:
      data:
      - 보완 영역과 강점 영역
      - 근거 충분도
      - 안내 선호
      - 검토된 행동과 적용 조건
      - 다가오는 상담의 유형
      - 이전 과제와 연습 이력
      control:
      - 프로필 신호를 평가·위촉·수수료에 잇지 않음 (PRM-C03)
      - 성향 원점수 미사용 (PRM-C09)
      - 과제 선택에 따른 불이익 없음 (PRM-C12)
      habit:
      - 설계사가 제안된 과제를 보고 고르거나 고침
    risks:
    - risk: 근거가 부족한 보완 영역으로 과제를 정함
      alternative: 근거 충분도가 낮은 영역은 과제를 확정하지 않고 관찰이 더 필요하다고 남김
    - risk: 과제가 많아 설계사가 고객 업무 시간을 뺏김
      alternative: 한 번에 여는 과제 수를 제한하고 다가오는 상담과 이어진 과제를 먼저 보임
  judgments:
    class:
      value: 기존 고도화
      basis: 과정 배정과 추천은 교육 시스템에 있을 것으로 봄. 진단 근거와 검토된 행동을 이어 개인별 과제를 제안하는 방식이 달라짐.
      confidence: 보통
      confidence_note: 고객사 교육 시스템의 추천 기능이 확인 전
      changes_if: 개인별 과제를 시스템이 다루지 않고 면담에서만 정하면 신규 (Q-coach-01)
      impact: 보통
    kpi_path:
      coaching-fit:
        value: 근거 있음
        basis: 이 지표의 기여 기능이 코칭 하나이고 산식이 과제와 진단의 일치를 잼 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 검수 기준과 표본 운영이 확인 전
        changes_if: 코칭 검수표가 운영되지 않으면 측정할 수 없음
      coaching-task-fit:
        value: 근거 있음
        basis: 전략 성과 문서가 코칭의 책임으로 진단 근거에 맞는 과제 제시를 적음 (advisor-capability).
        confidence: 보통
        confidence_note: 진단 근거의 품질에 달림
        changes_if: 보완 영역 신호가 근거 없이 넘어오면 기여 근거 약함
    front_door:
      value: 필요 없음
      criteria: []
      basis: 연습을 언제 할지는 설계사 재량이고 빠뜨려도 손해가 없다.
      confidence: 보통
      confidence_note: 코칭 과제의 기한이 있는지 확인 전
      changes_if: 과제에 기한이 붙으면 다음 행동 제안을 둔다.
  questions:
  - id: Q-coach-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 교육 시스템이 지금 과정을 어떻게 배정하고 추천합니까? 설계사 개인별 과제는 누가 어떻게 정합니까?
    status: 열림
  - id: Q-coach-02
    kind: 확인
    company: 회사별
    to: IT
    text: 교육 시스템의 과정 목록과 이수 기록을 과제 제안에 이어 쓸 수 있습니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 교육 시스템의 과정 배정에 개인별 과제 제안을 더하는 일로 봄 (가설)
      question: 교육 시스템에 얹을지 Project W 화면에 새로 둘지 확인이 필요합니다. 새로 두면 새 기능 추가가 됩니다.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 보완 영역의 근거, 행동의 적용 조건, 다가오는 상담을 함께 읽어야 함. 추론과 업무 흐름: 근거 충분도와 검토된 행동 유무에 따라 과제를 확정하거나 관찰로 돌림. 리스크와 안전: 설계사가 고르고 고침. 비용과 성과: 기준선이 확인 전이라
        높음으로 두지 않음'
      question: 보완 영역마다 정해진 과제 목록에서 고르는 규칙으로 충분한지 견줄 기준선이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 개선 과제가 확인되거나 정기 진단 결과가 나오면 그 설계사의 과제만 다시 제안한다 (협업 요건 diagnosis-to-coaching task-identified)
      question: 설계사가 요청할 때만 과제를 제안하는 방식도 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 첫 화면의 '나아질 것' 칸에서 과제를 본다 (통제 기준 첫 화면 세 칸)
      question: 과제를 대화로 받는 것을 주된 진입으로 볼지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 과제는 제안이고 설계사가 고르고 고친다. 고르지 않아도 불이익이 없다 (설계 2.5절)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 프로필 신호를 쓰는 곳이다. 통제 기준 APU-01·02·03. 고영향 AI 해당 여부는 확인 전
      question: 설계사에 대한 AI 판정을 코칭 과제에 쓰는 일을 회사 AI 활용 통제에서 어떻게 분류하는지 준법감시 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: coach.roleplay
  information:
  - improvement-signal
  - reviewed-behaviors
  - roleplay-history
  uses_outputs:
  - task-proposal
  collaboration:
  - - diagnosis-to-coaching
    - task-identified
  outputs:
  - roleplay-score
  cases:
  - self-requested
  - no-reviewed-behavior
  - rubric-version-change
  version: 1
  performer: agent.coach
  handoffs: []
  models:
  - model.coaching-roleplay
  - model.effective-behavior
  change:
    current: 지점 교육이나 집합 교육에서 사람끼리 역할을 나눠 연습하고 교육 담당이 말로 평가할 것으로 봄 (가설). 혼자 연습할 길은 없을 것으로 봄.
    difference: 설계사가 원하는 때에 고객 역할과 대화로 연습한다. 시나리오와 채점 기준은 코칭 시나리오와 롤플레이 채점 기준(모델, 작성 예정)을 쓰고, 같은 기준으로 채점해 영역별 결과와 근거 구간을 남긴다.
    kpi_path:
    - - skill-growth
      - average-gain
      - 보완 영역을 같은 기준으로 되풀이해 연습하면 사후 수행 점수가 오른다.
    - - advisor-capability
      - advisor-coaching-score-change
      - 연습 기회가 늘어 코칭 전후의 같은 기준 평가 점수가 달라진다.
    - - skill-growth
      - threshold-gain
      - 기준에 못 미친 항목을 되풀이 연습해 사후 평가에서 기준에 도달하는 설계사가 늘어난다.
    measure: 과제를 받은 설계사 가운데 연습을 한 비율과 횟수, 같은 채점 기준으로 본 전후 점수 차.
    needs:
      data:
      - 연습 시나리오와 채점 기준의 판본
      - 보완 영역
      - 검토된 행동
      - 이전 연습 결과
      control:
      - 연습 결과를 평가·위촉·수수료에 잇지 않음 (PRM-C03)
      - 연습 대화의 저장과 보관 기준
      - AI가 채점한다는 고지
      habit:
      - 설계사가 상담 전에 짧게 연습함
    risks:
    - risk: 연습이 평가처럼 느껴져 설계사가 쓰지 않음
      alternative: 연습 결과는 본인만 보고 진단에 넘길 회차를 본인이 고름 (Q-coach-06)
    - risk: AI 채점이 코치의 채점과 어긋남
      alternative: 코치가 표본을 같은 기준으로 다시 채점하고 차이가 크면 채점 기준 판본을 고침
  judgments:
    class:
      value: 신규
      basis: 사람끼리 하던 롤플레이. 대화형 고객 역할과 같은 기준 채점은 시스템에 없던 것으로 봄.
      confidence: 보통
      confidence_note: 고객사가 AI 롤플레이 도구를 쓰는지 확인 전
      changes_if: 이미 AI 롤플레이 도구를 쓰고 있으면 기존 고도화 (Q-coach-03)
      impact: 큼
    kpi_path:
      average-gain:
        value: 근거 있음
        basis: 지표가 코칭의 기여로 과제별 연습과 피드백을 적음 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 보험 영업에서의 연습 효과는 별도 검증이 필요
        changes_if: 전후 평가를 도움 없이 같은 기준으로 치르지 못하면 측정할 수 없음
      advisor-coaching-score-change:
        value: 근거 있음
        basis: 대표 KPI가 코칭의 일로 개선 과제에 맞는 연습과 피드백을 적음 (advisor-capability).
        confidence: 보통
        confidence_note: 비교 집단의 변화도 함께 봐야 코칭의 몫을 가름
        changes_if: 연습 참여가 낮으면 기여 근거 약함
      threshold-gain:
        value: 근거 있음
        basis: 같은 요건이 평균 향상폭(average-gain)에 이어져 있고, 설계사 진단·평가가 가려낸 기준 미달 항목을 이 요건이 연습하게 한다.
        confidence: 보통
        confidence_note: 연습 횟수와 기준 도달의 관계를 본 자료가 없음
        changes_if: 기준선을 정하지 않으면 잴 수 없음
    front_door:
      value: 필요 없음
      criteria: []
      basis: 연습은 코칭 안에서 끝나고 대상이 설계사 본인 하나다.
      confidence: 보통
      confidence_note: 연습 시나리오를 고르는 말이 다른 기능과 겹치는지는 발화 표본 확인 전
      changes_if: 연습을 부탁하는 말이 진단 질문과 자주 섞이면 의도 가리기를 둔다.
  questions:
  - id: Q-coach-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 롤플레이 연습을 지금 어떻게 합니까(집합 교육, 지점 조회, 도구)? 채점표가 있습니까?
    status: 열림
  - id: Q-coach-04
    kind: 논의
    company: 공통
    to: 현업
    text: 롤플레이 채점을 누가 할지 정해야 합니다.
    options:
    - AI가 채점하고 본인만 봄
    - AI가 채점하고 코치가 표본을 다시 채점
    - 코치만 채점
    recommendation: AI가 채점하고 코치가 표본을 다시 채점. 혼자 연습할 수 있어야 하고 채점의 일관성은 사람이 확인해야 한다.
    status: 열림
  - id: Q-coach-05
    kind: 확인
    company: 공통
    to: 준법
    text: 설계사의 연습 대화와 음성을 저장해도 됩니까? 보관 기간과 고지 방식은 무엇입니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 대화형 롤플레이 연습은 지금 없을 것으로 봄 (가설)
      question: AI 롤플레이 도구가 이미 있으면 기존 시스템 개선이 됩니다. Q-coach-03과 함께 확인합니다.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 높음
      basis: '적합성 평가. 데이터와 맥락: 설계사의 자유로운 말을 듣고 고객 역할로 답해야 함. 추론과 업무 흐름: 설계사의 말에 따라 대화가 달라지고 채점 기준에 맞춰 근거 구간을 찾음. 리스크와 안전: 고객에게 나가지 않는 연습. 비용과 성과: 사람 상대역 없이 되풀이할 수
        있음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 연습을 시작할 때 바로 응답한다
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 높음
      basis: 연습 자체가 대화다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 채점은 연습의 참고이고 무엇을 고칠지는 설계사가 정한다. 채점을 진단에 반영할 때 코치 확인을 둘지는 정하지 않음'
      question: Q-coach-04의 답에 따라 코치 확인 단계를 나눠 적습니다.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 설계사에 대한 AI 채점이고 연습 대화를 저장한다. 통제 기준 APU-01. 고영향 AI 해당 여부는 확인 전
      question: AI 채점 결과를 진단에 넘기는 것까지 포함해 준법감시 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: coach.feedback
  information:
  - improvement-signal
  - reviewed-behaviors
  - upcoming-consultation
  uses_outputs:
  - roleplay-score
  collaboration:
  - - diagnosis-to-coaching
    - upcoming-consultation
  outputs:
  - feedback-note
  cases:
  - trait-score-in-feedback
  - advisor-picks-other
  version: 1
  performer: agent.coach
  handoffs:
  - support
  - practiceTask
  models:
  - model.coaching-roleplay
  - model.advisor-profile
  change:
    current: 코치나 지점장이 교육 뒤에 말로 피드백하고 다음에 할 일은 설계사가 기억에 의지할 것으로 봄 (가설).
    difference: 연습 직후에 채점 근거 구간과 함께 잘한 것, 고칠 것을 알려 주고 다음 상담에서 실천할 행동과 확인 질문을 한두 개 제안한다. 설명 깊이는 안내 선호에 맞춘다. 설계사가 수락한 실천 과제는 접촉 준비 가이드로 넘어간다.
    kpi_path:
    - - skill-growth
      - skill-transfer
      - 연습한 행동이 다가오는 상담의 준비 항목으로 이어져 실제 상담에서 쓰일 자리가 생긴다.
    - - advisor-capability
      - new-advisor-coaching-application
      - 실천 과제가 기한과 함께 등록되어 이행 확인의 대상이 된다.
    measure: 피드백 뒤 등록된 실천 과제 가운데 기한 안에 이행이 확인된 비율.
    needs:
      data:
      - 채점 결과와 근거 구간
      - 검토된 행동과 적용 조건
      - 안내 선호
      - 다가오는 상담
      control:
      - 성향 점수를 피드백에 인용하지 않음
      - 유형 라벨을 쓰지 않음 (PRM-C09)
      - 상품과 제도 사실은 승인된 근거만 사용
      habit:
      - 설계사가 실천할 행동을 하나 골라 다음 상담에 적용함
    risks:
    - risk: 피드백에 상품이나 제도에 대한 틀린 사실이 섞임
      alternative: 상품과 제도 사실은 업무 지식 안내의 승인된 근거로만 말하고 근거가 없으면 말하지 않음
    - risk: 실천 과제가 고객 상황과 맞지 않음
      alternative: 접촉 준비 가이드가 그 상담의 조건을 보고 반영 여부를 다시 판단함
  judgments:
    class:
      value: 신규
      basis: 코치가 말로 하던 피드백. 근거 구간이 붙은 피드백과 다음 상담으로 이어지는 실천 과제는 없던 것으로 봄.
      confidence: 보통
      confidence_note: 고객사 코치의 피드백 기록 방식이 확인 전
      changes_if: 교육 시스템에 피드백과 과제 기록이 이미 있으면 기존 고도화 (Q-coach-07)
      impact: 보통
    kpi_path:
      skill-transfer:
        value: 근거 있음
        basis: 지표가 코칭의 기여로 적용 가능한 행동을 연습 과제로 잇는 일을 적음 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 실천은 설계사가 정함
        changes_if: 실천 과제가 접촉 준비 가이드에 반영되지 않으면 기여 근거 약함
      new-advisor-coaching-application:
        value: 근거 있음
        basis: 전략 성과 문서가 코칭의 일로 과제 제공과 실천 뒤 피드백을 적음 (advisor-capability).
        confidence: 보통
        confidence_note: 실천 판정 기준이 확인 전
        changes_if: 실천 판정 기준을 정하지 못하면 측정할 수 없음 (Q-coach-10)
    front_door:
      value: 필요 없음
      criteria: []
      basis: 연습 직후에 이어지는 일이고 대상이 그 연습 하나다.
      confidence: 보통
      confidence_note: 코칭 흐름 밖에서 피드백을 묻는 경우는 확인 전
      changes_if: 피드백을 따로 묻는 말이 많으면 다시 본다.
  questions:
  - id: Q-coach-07
    kind: 확인
    company: 회사별
    to: 현업
    text: 코치나 지점장이 지금 피드백을 얼마나 자주 주고 어디에 남깁니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 연습 직후의 근거 붙은 피드백과 실천 과제 제안은 지금 없을 것으로 봄 (가설)
      question: Q-coach-07의 답에 따라 기존 시스템 개선으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 연습 대화와 채점 근거를 읽고 설계사가 읽을 말로 써야 함. 추론과 업무 흐름: 보완 영역, 검토된 행동, 다가오는 상담을 이어 실천 과제를 고름. 리스크와 안전: 사실은 승인된 근거로 묶고 설계사가 수락함. 비용과 성과: 기준선이 확인
        전'
      question: 채점 항목별로 정해 둔 문구를 보여 주는 방식으로 충분한지 견줄 기준선이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 연습이 끝나면 바로 피드백한다
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 연습 대화에 이어서 준다. 지난 피드백은 화면에서 다시 본다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 실천 과제는 설계사가 수락하거나 고친 뒤에만 접촉 준비 가이드로 넘어간다'
      question: 수락하지 않은 실천 과제를 준비 안내에 참고로도 보이지 않을지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 프로필 신호를 쓰는 피드백이다. 통제 기준 APU-02·03·07
      question: coach.task-plan의 통제 등급 질문과 같습니다. 함께 정하면 됩니다.
      decided: null
      decided_reason: null
- id: coach.practice-record
  information:
  - practice-history
  - roleplay-history
  uses_outputs:
  - task-proposal
  - roleplay-score
  - feedback-note
  collaboration:
  - - coaching-and-capability-change
    - coaching-history
  outputs:
  - practice-log
  cases:
  - rubric-version-change
  - practice-not-for-appraisal
  version: 1
  performer: app.education-system
  handoffs:
  - practice
  models:
  - model.coaching-roleplay
  change:
    current: 교육 시스템에 과정 이수와 시험 점수가 남을 것으로 봄 (가설). 연습한 과제, 피드백, 채점 기준의 판본은 남지 않을 것으로 봄.
    difference: 과제, 연습 회차, 시나리오와 채점 기준의 판본, 채점 결과, 피드백, 실천 과제를 한 이력으로 남긴다. 같은 기준으로 채점한 결과를 설계사 진단·평가에 넘기고, 코칭 전후를 볼 때 코칭 이력을 제공한다.
    kpi_path:
    - - advisor-capability
      - advisor-coaching-score-change
      - 시나리오와 채점 기준의 판본이 남아야 같은 기준의 전후 변화만 세는 집계가 성립한다.
    measure: 진단에 넘긴 연습 결과 가운데 시나리오와 채점 기준의 판본이 함께 남은 비율.
    needs:
      data:
      - 과제와 연습 회차
      - 시나리오와 채점 기준의 판본
      - 채점 결과
      - 피드백
      - 실천 과제
      control:
      - 연습 결과를 평가·위촉·수수료에 잇지 않음 (PRM-C03)
      - 관리자의 열람 범위
      - 진단에 넘길 회차의 기준
      habit: []
    risks:
    - risk: 모든 연습이 진단으로 넘어가면 설계사가 연습을 꺼림
      alternative: 정기 진단용 회차와 본인이 고른 회차만 넘김 (Q-coach-06)
    - risk: 판본이 다른 결과를 변화로 셈
      alternative: 판본을 함께 넘기고 비교 가능 여부는 설계사 진단·평가의 규칙이 가림
    kpi_role: measurement-evidence
  judgments:
    class:
      value: 신규
      basis: 이수와 시험 점수 기록은 있을 것으로 봄. 연습 결과를 채점 기준 판본과 함께 남겨 진단에 잇는 기록은 없던 정보로 봄.
      confidence: 보통
      confidence_note: 교육 시스템이 남기는 범위가 확인 전
      changes_if: 교육 시스템이 연습 평가를 판본과 함께 남기면 기존 고도화 (Q-coach-08)
      impact: 보통
    kpi_path:
      advisor-coaching-score-change:
        value: 근거 있음
        basis: 대표 KPI가 동등 난이도 과제와 동일 채점 기준을 측정 조건으로 둠 (advisor-capability).
        confidence: 보통
        confidence_note: 측정 근거를 제공하는 역할이고 점수를 올리는 일은 아님
        changes_if: 전후 평가를 코칭 밖의 별도 평가로만 치르면 이 기록은 참고로만 쓰임
  questions:
  - id: Q-coach-06
    kind: 논의
    company: 공통
    to: 현업
    text: 어떤 연습 결과를 설계사 진단·평가에 넘길지 정해야 합니다.
    options:
    - 모든 연습 결과
    - 정기 진단용 회차와 본인이 고른 회차
    - 정기 진단용 회차만
    recommendation: 정기 진단용 회차와 본인이 고른 회차. 자유 연습까지 넘기면 연습을 꺼리고, 전혀 넘기지 않으면 진단 때 다시 받는 부담이 줄지 않는다.
    status: 열림
  - id: Q-coach-08
    kind: 확인
    company: 회사별
    to: IT
    text: 교육 시스템이 지금 무엇을 남깁니까(이수, 시험 점수, 평가표)? 채점 기준의 판본을 함께 남깁니까?
    status: 열림
  - id: Q-coach-09
    kind: 논의
    company: 공통
    to: 현업
    text: 관리자(지점장)가 구성원의 코칭 이력을 어디까지 볼지 정해야 합니다.
    options:
    - 보지 않음
    - 보완 영역과 과제 유무만 봄
    - 연습 횟수와 점수까지 봄
    recommendation: 보완 영역과 과제 유무만 봄. 면담 주제를 고르는 데는 충분하고 점수까지 보이면 연습이 평가가 된다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 연습 이력과 판본을 남겨 진단에 넘기는 기록은 지금 없을 것으로 봄 (가설)
      question: 교육 시스템의 이수 기록에 항목을 더하는 방식이면 기존 시스템 개선이 됩니다. Q-coach-08과 함께 확인합니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 높음
      basis: '적합성 평가. 데이터와 맥락: 정형 기록. 추론과 업무 흐름: 저장하고 넘기는 고정 경로. 리스크와 안전: 판본과 넘기는 범위를 일관되게 지켜야 함. 비용과 성과: 에이전트가 필요 없음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 연습이나 피드백이 끝나면 그 회차를 남긴다. 진단에 넘기는 시점은 정기 진단 일정에 맞춘다
      question: 진단에 넘기는 시점을 회차마다로 둘지 정기 진단 전에 모아서 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 코칭 안에서 남기고 설계사 진단·평가에 넘긴다 (연결 practice)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 기록은 판단을 하지 않는다. 다만 진단에 넘길 회차를 본인이 고르게 할지는 정하지 않음'
      question: Q-coach-06의 답에 따라 넘기는 단계를 제안 후 승인으로 나눠 적습니다.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 설계사 개인의 연습 기록을 진단에 잇는다. 통제 기준 APU-01·09
      question: 연습 기록의 보관 기간과 열람 범위를 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: coach.application-check
  information:
  - field-activity
  - practice-history
  - reviewed-behaviors
  uses_outputs:
  - feedback-note
  collaboration:
  - - coaching-and-capability-change
    - observed-practice
  outputs:
  - application-status
  cases:
  - applied-in-field
  - no-applicable-consultation
  version: 1
  performer:
  - agent.coach
  - 사람
  handoffs:
  - applied
  change:
    current: 교육 뒤에 현장에서 실천했는지는 지점장이나 코치가 가끔 물어볼 것으로 봄 (가설). 과제와 상담을 이어 확인한 기록은 없을 것으로 봄.
    difference: 상담·활동 기록이 남긴 실제 행동과 관찰 조건을 실천 과제와 대조한다. 그 행동을 적용할 수 있었던 상담인지 먼저 가리고, 실천 여부를 설계사가 확인한다. 결과에 따라 과제를 마칠지, 이어 갈지, 바꿀지 제안한다.
    kpi_path:
    - - advisor-capability
      - coaching-behavior-application
      - 적용할 수 있었던 상담과 실제 실천을 짝지어 분모와 분자를 남긴다.
    - - advisor-capability
      - new-advisor-coaching-application
      - 기한이 된 과제의 이행 여부를 근거와 함께 확인한다.
    measure: 적용할 수 있었던 상담 가운데 실천이 확인된 비율, 기한이 된 과제 가운데 이행이 확인된 비율.
    needs:
      data:
      - 상담·활동 기록의 실제 행동과 관찰 조건
      - 실천 과제와 기한
      - 행동의 적용 조건
      control:
      - 개인별 실천 여부를 평가에 쓰지 않음
      - 관리자가 건별 실천 여부를 보지 않음
      - 실천 판정 기준
      habit:
      - 설계사가 상담 뒤 실천 여부를 확인함
    risks:
    - risk: 기록이 없다는 이유로 미실천으로 셈
      alternative: 적용할 수 있었던 상담이 없거나 기록이 없으면 '확인 전'으로 두고 미실천으로 세지 않음
    - risk: 실천 확인이 감시로 받아들여짐
      alternative: 확인은 본인이 하고 회사 집계에는 개인을 알아볼 수 없게 씀
  judgments:
    class:
      value: 신규
      basis: 사람이 가끔 묻던 일. 과제와 실제 상담을 짝지어 실천을 확인하는 기록은 없던 정보로 봄.
      confidence: 보통
      confidence_note: 지점의 사후 점검 방식이 확인 전
      changes_if: 교육 뒤 현장 적용 점검이 시스템으로 운영되면 기존 고도화 (Q-coach-10)
      impact: 보통
    kpi_path:
      coaching-behavior-application:
        value: 근거 있음
        basis: 지표 산식이 적용 가능 상담과 실제 관찰을 요구하고 코칭과 상담·활동 기록을 수행 주체로 적음.
        confidence: 보통
        confidence_note: 상담 기록에 행동 근거가 남는지에 달림
        changes_if: 상담·활동 기록이 실천 근거를 남기지 못하면 기여 근거 약함
      new-advisor-coaching-application:
        value: 근거 있음
        basis: 지표 산식이 이행이 확인된 과제 수를 분자로 둠 (advisor-capability).
        confidence: 보통
        confidence_note: 실천 판정 기준이 확인 전
        changes_if: 판정 기준을 교육 운영이 정하지 못하면 측정할 수 없음
  questions:
  - id: Q-coach-10
    kind: 확인
    company: 회사별
    to: 현업
    text: 교육 뒤 현장 실천을 지금 누가 어떻게 확인합니까? 무엇을 실천으로 봅니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 과제와 실제 상담을 이어 실천을 확인하는 기능은 지금 없을 것으로 봄 (가설)
      question: Q-coach-10의 답에 따라 기존 시스템 개선으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 낮음
      basis: '적합성 평가. 데이터와 맥락: 상담 기록에서 과제의 행동이 쓰였는지 읽어야 함. 추론과 업무 흐름: 적용 조건 대조는 규칙이고 과제 조정 제안은 결과에 따라 달라짐. 리스크와 안전: 설계사가 확인함. 비용과 성과: 상담·활동 기록이 근거를 정형으로 남기면 규칙으로
        충분할 수 있음'
      question: 상담·활동 기록이 실천 근거를 어떤 모습으로 남기는지 정해지면 확정할 수 있습니다. 정형으로 남기면 규칙이 됩니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 실천 과제와 이어진 상담의 기록이 남으면 그 건만 본다
      question: 과제 기한이 될 때 모아서 보는 방식으로 충분한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담·활동 기록에서 근거를 받는다. 확인 요청은 설계사의 과제 화면에 보인다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 실천 여부는 설계사가 확인하고, 과제를 마치거나 바꾸는 제안도 설계사가 수락한다'
      question: 표본 검토를 맡는 현업 코치의 확인을 어느 단계에 둘지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 설계사 개인의 상담 행동을 확인한다. 통제 기준 APU-01. 위촉 계약과의 관계는 고객사 법무 확인 전 (설계 2.5절)
      question: 개인별 실천 확인이 지휘·감독으로 보이지 않는지 고객사 법무 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 적용할 수 있었던 상담 가리기
      mode: 규칙
    - step: 실천 근거 대조와 과제 조정 제안
      mode: LLM 판단
    - step: 실천 여부 확인
      mode: 사람
information:
  improvement-signal:
  - profile-signal
  assessment-evidence:
  - advisor-assessment
  reviewed-behaviors:
  - effective-behavior
  upcoming-consultation:
  - case
  practice-history:
  - coach
  roleplay-history:
  - roleplay-result
  field-activity:
  - activity
outputs:
  task-proposal:
  - coach
  roleplay-score:
  - roleplay-result
  feedback-note:
  - coach
  practice-log:
  - coach
  application-status:
  - coach
information_change:
  improvement-signal:
    current: 보완 영역, 강점 영역, 근거 충분도, 안내 선호는 지금 없을 것으로 봄. 설계사 진단·평가가 프로필 신호로 새로 만든다.
    difference: 과제 선택과 피드백 방식의 출발점으로 쓴다. 성향 원점수와 유형 라벨은 받지 않는다.
  assessment-evidence:
    current: 교육·훈련 점수는 교육 시스템에 있을 것으로 봄. 영역별 수준과 행동 근거는 설계사 진단·평가가 새로 남긴다.
    difference: 과제마다 왜 이 과제인지 보이는 근거로 쓴다.
  reviewed-behaviors:
    current: 우수 사례는 사례집이나 교육 자료로 있을 것으로 봄 (가설). 적용 조건과 검토 기록은 없을 것으로 봄.
    difference: 현업 검토를 통과한 행동과 적용 조건만 연습과 피드백에 쓴다.
  upcoming-consultation:
    current: 다가오는 약속과 상담 유형은 일정과 상담 건에 있을 것으로 봄.
    difference: 연습 시나리오와 실천 과제를 고르는 조건으로 쓴다.
  practice-history:
    current: 과정 이수 기록은 있을 것으로 봄. 과제, 피드백, 실천 과제의 이력은 없을 것으로 봄.
    difference: 같은 과제를 되풀이 제안하지 않고 이어 가는 데 쓴다.
  roleplay-history:
    current: 롤플레이 평가는 사람이 말로 하거나 종이 평가표에 남길 것으로 봄 (가설).
    difference: 시나리오와 채점 기준의 판본과 함께 남겨 전후를 견준다.
  field-activity:
    current: 접촉과 활동 기록은 영업 시스템에 있을 것으로 봄. 실제 행동과 관찰 조건은 상담·활동 기록이 새로 남긴다.
    difference: 실천 과제와 대조한다.
judgments:
  information:
    improvement-signal:
      value: 신규
      basis: 프로필 신호는 진단 모델의 새 산출물 (판정 모델 outputs).
      confidence: 높음
      confidence_note: 원본이 새 산출물로 정함
      changes_if: 없음
    assessment-evidence:
      value: 기존 고도화
      basis: 교육·훈련 점수는 있고 영역별 수준과 행동 근거가 더해짐 (판정 모델 inputs).
      confidence: 보통
      confidence_note: 교육 시스템의 기록 범위가 확인 전
      changes_if: 교육 시스템에 영역별 평가가 없으면 신규
    reviewed-behaviors:
      value: 신규
      basis: 적용 조건과 검토 기록을 갖춘 행동은 없던 정보로 봄.
      confidence: 보통
      confidence_note: 사례집의 운영 방식이 확인 전
      changes_if: 교육 자료에 적용 조건과 승인 기록이 있으면 기존 고도화
    upcoming-consultation:
      value: 기존 유지
      basis: 약속과 상담 건은 CRM과 일정의 기본 정보.
      confidence: 보통
      confidence_note: 상담 유형이 정형 값으로 남는지 확인 전
      changes_if: 상담 유형이 남지 않으면 기존 고도화
    practice-history:
      value: 기존 고도화
      basis: 이수 기록은 있고 과제, 피드백, 실천 과제의 이력이 더해짐.
      confidence: 보통
      confidence_note: 교육 시스템의 기록 범위가 확인 전 (Q-coach-08)
      changes_if: 이수 기록도 시스템에 없으면 신규
    roleplay-history:
      value: 신규
      basis: 롤플레이 결과는 새로 수집하는 항목 (판정 모델 inputs roleplay).
      confidence: 보통
      confidence_note: 종이 평가표의 유무가 확인 전
      changes_if: 평가표가 시스템에 남아 있으면 기존 고도화
    field-activity:
      value: 기존 고도화
      basis: 활동 기록은 있고 실제 행동과 관찰 조건이 더해짐.
      confidence: 보통
      confidence_note: 상담·활동 기록이 남기는 범위에 달림
      changes_if: 행동 근거를 남기지 않기로 하면 기존 유지
  implementation:
    value: 에이전트
    basis:
      데이터와 맥락: 설계사의 말, 진단 근거, 연습 이력을 대화 안에서 이어 받는다 (요건 roleplay).
      추론과 업무 흐름: 고객 역할로 대화하며 설계사의 말에 따라 반응을 바꾼다. 실천 결과를 보고 과제를 조정한다 (요건 roleplay, application-check).
      리스크와 안전: 연습과 피드백이고 고객에게 나가지 않는다. 채점은 기준표를 따른다 (요건 roleplay).
      비용과 성과: 대화의 길이 정해져 있지 않아 정해진 경로로 내기 어렵다.
    confidence: 보통
    confidence_note: 롤플레이를 시나리오 고정으로 운영할지 모름
    changes_if: 시나리오와 응답을 고정하면 LLM을 쓰는 워크플로로 낮춘다.
    impact: 큼
    decided: null
    decided_reason: null
correction:
- wrong: 과제가 진단 근거나 업무 상황과 맞지 않음
  who: 설계사, 현업 코치
  how: 설계사가 과제를 고치거나 다른 과제를 고르고 이유를 남긴다. 코치가 과제 표본을 검수한다. 진단이 틀렸으면 설계사 진단·평가의 이의 경로로 넘긴다.
- wrong: 롤플레이 채점이 틀림
  who: 설계사, 현업 코치, 교육 운영
  how: 설계사가 채점에 이의를 내면 코치가 같은 기준으로 다시 채점한다. 차이가 되풀이되면 교육 운영이 채점 기준의 판본을 고친다.
- wrong: 피드백에 상품이나 제도의 틀린 사실이 있음
  who: 설계사, 교육 운영
  how: 설계사가 틀렸다고 표시하면 교육 운영이 승인된 근거와 대조해 고치고 같은 시나리오의 피드백을 검수한다.
- wrong: 실천 여부를 잘못 봄
  who: 설계사
  how: 실천 확인을 본인이 고치고 근거가 되는 상담을 지정한다. 고친 기록은 과제 상태에 바로 반영한다.
cases:
- evidence-linked-task
- weak-evidence
- no-reviewed-behavior
- advisor-picks-other
- self-requested
- rubric-version-change
- trait-score-in-feedback
- practice-not-for-appraisal
- applied-in-field
- no-applicable-consultation
```

#commission 수당·수수료 확인 기능 명세 (업무 그룹: 영업 현황 모니터링)

```yaml
okf_version: '0.3'
type: Functional Specification
id: commission
title: 수당·수수료 확인 기능 명세
status: draft
version: 5
updated: '2026-11-17'
work_group: sales-monitoring
principles:
- advisor-context-and-intent
permissions:
- PRM-C04
- PRM-C05
- PRM-C06
- PRM-C13
- PRM-P025
- PRM-P026
- PRM-P027
- PRM-P063
- PRM-P117
- PRM-A010
- PRM-A093
- PRM-A094
- PRM-A095
- PRM-A096
- PRM-A097
- PRM-A098
- PRM-A099
- PRM-D037
- PRM-D054
requirements:
- id: commission.statement
  information:
  - ledger-entry
  - advisor-identity
  collaboration: []
  outputs:
  - statement-view
  cases:
  - own-ledger-only
  version: 1
  performer: app.commission-ledger
  handoffs:
  - pay
  change:
    current: 설계사가 수수료 조회 화면이나 지급 명세서에서 월별 지급·정산·환수 내역을 보는 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 공식 정산 원장의 조회는 보험사에 있는 기능이고 산정과 조회 방식을 바꾸지 않음 (102 설계 P-08).
      confidence: 보통
      confidence_note: 원장 조회가 있다는 것은 가설이고 고객사 확인 전
      changes_if: 설계사가 본인 내역을 계약별로 볼 화면이 없으면 기존 고도화 (Q-commission-01)
      impact: 작음
  questions:
  - id: Q-commission-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 본인의 지급·정산·환수 내역을 지금 어디서 어느 단위(월 합계, 계약별, 회차별)로 보는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 공식 정산 원장의 조회는 보험사에 있는 기능이고 산정과 조회 방식을 바꾸지 않음 (102 설계 P-08).'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: commission.explain
  information:
  - ledger-entry
  - commission-rule
  - contract-event
  - advisor-identity
  uses_outputs:
  - statement-view
  collaboration: []
  outputs:
  - difference-explanation
  cases:
  - clawback-reason
  - unsettled-period
  - rule-not-found
  - formal-dispute
  version: 1
  performer:
  - agent.commission
  - app.commission-ledger
  handoffs:
  - pay
  - earnings
  change:
    current: 예상과 지급액이 다르면 설계사가 명세서를 대조하거나 지점 총무나 수수료 담당 부서에 묻고 답을 기다리는 것으로 봄 (가설).
    difference: 설계사가 물으면 원장의 해당 항목(계약, 회차, 환수 사유)과 적용된 수수료 규정 조항을 찾아 왜 그 금액인지를 풀어 줌. 금액은 원장 값만 쓰고 다시 계산하지 않음. 근거를 찾지 못하면 추정하지 않고 담당 부서로 넘기는 길을 안내함.
    kpi_path:
    - - work-efficiency
      - lookup-accuracy
      - 설명한 금액과 근거가 정산 원장과 맞는지를 이 지표가 직접 잰다
    - - work-efficiency
      - admin-time
      - 명세서를 대조하거나 담당 부서에 묻고 기다리던 시간이 준다
    measure: 검수 답변 가운데 금액과 근거가 원장·규정과 일치한 비율, 담당 부서로 넘어간 정산 문의 건수와 답까지 걸린 시간
    needs:
      data:
      - 정산 원장의 계약·회차별 내역과 사유
      - 수수료 규정과 적용일
      - 계약 상태 변화
      control:
      - 금액은 원장 값만 인용
      - 본인 내역만 조회
      - 확정 전 금액은 확정 전으로 표시
      - 공식 이의는 담당 부서가 처리
      - 수수료 정보를 추천 순위에 넘기지 않음 (PRM-C04)
      habit:
      - 담당 부서에 묻기 전에 먼저 물어봄
    risks:
    - risk: 설명이 원장이나 규정과 달라 분쟁의 근거가 됨
      alternative: 원장 항목과 조항을 그대로 인용하고 설명이 공식 통지가 아님을 표시함. 답변 표본을 검수함
    - risk: 규정 해석이 갈리는 건을 단정함
      alternative: 해석이 필요한 건은 답하지 않고 담당 부서로 넘김
  judgments:
    class:
      value: 기존 고도화
      basis: 원장 조회는 있던 기능이고 차이의 이유를 규정과 대조해 풀어 주는 부분이 더해짐. 분류 틀 문서가 단계 나눔의 예로 든 요건임.
      confidence: 보통
      confidence_note: 정산 문의의 양과 지금 설명 방식이 확인 전
      changes_if: 명세서에 사유가 이미 계약별로 풀려 있으면 기존 유지 (Q-commission-02)
      impact: 작음
    kpi_path:
      lookup-accuracy:
        value: 근거 있음
        basis: 기능별 성과 지표에 이 기능의 기여가 '정산 원장의 지급·정산·환수 내역과 설명을 대조'로 적혀 있음.
        confidence: 높음
        confidence_note: 지표 문서가 수수료 답변을 따로 집계하도록 정함
        changes_if: 없음
      admin-time:
        value: 기여 근거 약함
        basis: 지표 문서에 기여가 적혀 있으나 설계사가 정산 문의에 쓰는 시간을 모름. 102 설계도 약할 가능성을 적음.
        confidence: 낮음
        confidence_note: 정산 문의 빈도와 시간의 기준선이 없음
        changes_if: 문의가 잦고 답을 오래 기다린다고 확인되면 근거 있음 (Q-commission-02)
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 1
      basis: 수당을 묻는 말은 실적 질문과 같은 말로 들어올 수 있다 (가상 장면 4).
      confidence: 보통
      confidence_note: 실제 발화 표본이 없는 가설
      changes_if: 수당 화면 안에서만 묻는다고 확인되면 필요 없음으로 둔다.
  questions:
  - id: Q-commission-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사의 정산 문의가 한 달에 얼마나 되고 누가 어떻게 답하는지, 명세서에 환수 사유가 어디까지 적히는지 알려 주세요.
    status: 열림
  - id: Q-commission-03
    kind: 논의
    company: 공통
    to: 준법
    text: 차이 설명을 어떤 지위로 둘지 정해 주세요.
    options:
    - 참고 설명으로 두고 공식 답은 담당 부서가 함
    - 원장 인용 범위에서는 공식 답으로 인정함
    recommendation: 참고 설명으로 두고 공식 답은 담당 부서가 함. 금액 분쟁의 근거가 되면 책임이 흐려진다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 원장 조회에 차이 설명을 더함. 산정은 바꾸지 않음
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 설계사의 질문과 원장 항목, 규정 조항을 함께 읽어야 함. 추론과 업무 흐름: 차이의 원인이 환수, 정산 시점, 계약 상태 변화 가운데 무엇인지에 따라 찾을 근거가 달라짐. 리스크와 안전: 금액은 원장만 인용하고 근거가 없으면 넘김.
        비용과 성과: 문의 빈도가 확인 전이라 높음으로 두지 않음'
      question: 정산 문의가 드물면 명세서의 사유 표시를 고치는 것으로 충분한지 견줘 정합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 물을 때 답함
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 이유를 말로 묻는 요건. 내역 조회 화면에서 항목을 골라 묻는 길도 있음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 설명은 근거를 보여 줄 뿐이고 이의를 낼지는 설계사가, 정정은 담당 부서가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 개인 소득 정보를 다루고 설명 오류가 수수료 분쟁으로 이어짐. 설명의 지위는 확인 전
      question: Q-commission-03과 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    split:
    - step: 원장 조회와 금액 인용
      mode: 일반 애플리케이션
    - step: 차이의 원인 찾기와 설명
      mode: LLM 판단
- id: commission.retention-link
  information:
  - ledger-entry
  - payment-schedule
  - contract-event
  - advisor-identity
  collaboration: []
  outputs:
  - retention-earnings-view
  cases:
  - installment-schedule
  - lapse-effect
  - no-ranking-use
  version: 1
  performer: app.commission-ledger
  handoffs:
  - pay
  - earnings
  change:
    current: 지급된 내역은 명세서로 보고 앞으로 받을 수수료는 설계사가 계약별로 스스로 가늠하는 것으로 봄 (가설). 분급 시행 전이라 유지 회차별 지급 예정을 보는 화면은 없을 것으로 봄.
    difference: 판매수수료 분급이 시행되면(2027년 1월 4년, 2029년 1월 7년 예정) 본인 계약별로 유지되는 동안 받을 예정 금액과 실효·해지 때 받지 못하거나 환수되는 금액을 원장 기준으로 보임. 설계사가 본인 내역에서 계약 유지와 수입이 이어져 있음을 확인함. 이
      정보는 본인 화면에만 쓰고 추천 순위에 넣지 않음.
    measure: 조회한 설계사 비율, 지급 예정 금액이 원장과 일치한 비율. 유지율과의 관계를 잴 연결 지표는 없음
    needs:
      data:
      - 분급 지급 예정과 조건
      - 계약 유지 상태
      - 환수 기준
      control:
      - 예정 금액은 확정이 아님을 표시
      - 본인 내역만 조회
      - 추천 순위와 캠페인 대상 선정에 쓰지 않음
      - 유지를 위한 접촉은 접촉 추천이 고객 필요와 계약 유지 위험 기준으로 판단
      habit:
      - 정산 내역을 볼 때 계약 유지 상태를 함께 봄
    risks:
    - risk: 수입을 이유로 고객에게 맞지 않는 유지 권유를 함
      alternative: 이 요건은 내역 확인까지만 하고 유지 접촉은 고객 필요에서 출발하는 접촉 추천이 맡음
    - risk: 예정 금액을 확정으로 받아들임
      alternative: 예정이고 조건이 붙었음을 표시하고 원장의 확정 값과 구분해 보임
    kpi_path:
    - - channel-productivity
      - policy-persistency
      - 설계사가 유지와 수입의 연결을 본인 내역에서 확인하면 유지 관리에 시간을 쓰게 된다.
  judgments:
    class:
      value: 기존 고도화
      basis: 원장 조회의 연장이고 계약 유지 상태와 지급 예정을 한 화면에 잇는 부분이 더해짐. 유지율 지표(가설)에 이었고 기여 근거는 약함.
      confidence: 낮음
      confidence_note: 분급 시행 뒤 원장이 예정 금액을 어떻게 내줄지 모름
      changes_if: 수수료 시스템이 분급 예정 조회를 이미 제공하기로 돼 있으면 기존 유지 (Q-commission-04)
      impact: 작음
    kpi_path:
      policy-persistency:
        value: 기여 근거 약함
        basis: 유지율 지표를 가설로 더해 이었습니다(106 결정 3). 조회가 행동을 바꾼다는 근거는 없습니다.
        confidence: 낮음
        confidence_note: 분급과 유지의 관계는 제도 근거 있음(금융위원회 2026-01-14), 고객사 규정 확인 전
        changes_if: 분급분이 유지에 걸리지 않으면 경로를 뺍니다 (Q-work-cycle-01).
  questions:
  - id: Q-commission-04
    kind: 확인
    company: 회사별
    to: IT
    text: 분급 시행에 맞춰 수수료 시스템이 계약별 지급 예정과 환수 조건을 제공하는지, 언제부터인지 알려 주세요.
    status: 열림
  - id: Q-commission-05
    kind: 논의
    company: 공통
    to: 현업
    text: 앞으로 받을 수수료를 설계사에게 어디까지 보일지 정해 주세요.
    options:
    - 확정된 지급 일정만 보임
    - 유지를 가정한 예정 금액까지 보임
    recommendation: 유지를 가정한 예정 금액까지 보임. 설계사가 유지와 수입의 연결을 확인하려면 예정 금액이 보여야 하고 예정임을 표시한다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 원장 조회에 계약 유지 상태와 지급 예정을 잇는 보기를 더함. 분급 뒤 원장의 제공 범위는 확인 전
      question: Q-commission-04의 답에 따라 현행 유지로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 원장과 계약 상태의 정형 값. 추론과 업무 흐름: 정해진 지급 조건의 조회와 합산. 리스크와 안전: 금액이 원장과 같아야 함. 비용과 성과: 저렴. 고정된 산식과 공식 원장 조회라 에이전트로 두지 않음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 내역을 열 때 보임
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 계약별 금액과 일정을 표로 보는 일이라 화면을 주된 진입으로 봄
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 내역을 보여 줄 뿐이고 무엇을 할지는 설계사가 정함. 고객에게 나가는 행동이 없음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 수수료가 권유를 끌고 가면 부당권유 금지와 부딪힘(변액보험 등은 적합성 원칙도 해당). 추천 순위와 분리돼 있는지를 검토받아야 함 (102 설계 2.5절)
      question: Q-commission-05와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
information:
  ledger-entry:
  - commission
  payment-schedule:
  - commission
  commission-rule:
  - rule
  contract-event:
  - policy
  advisor-identity:
  - advisor
outputs:
  statement-view:
  - commission
  difference-explanation:
  - commission
  retention-earnings-view:
  - commission
information_change:
  ledger-entry:
    current: 지급·정산·환수 내역은 정산 원장에 있는 것으로 봄 (가설).
  payment-schedule:
    current: 없음. 분급 시행 전이라 유지 회차별 지급 예정은 원장에 없는 것으로 봄 (가설).
    difference: 분급 시행 뒤 원장이 내주는 계약별 지급 예정과 조건을 받아 보인다.
  commission-rule:
    current: 수수료 규정은 문서와 정산 시스템의 기준 정보에 있는 것으로 봄 (가설).
    difference: 조항과 적용일을 차이 설명의 근거로 인용한다.
  contract-event:
    current: 실효·해지·철회 같은 계약 상태 변화는 계약 원장에 있는 것으로 봄 (가설).
    difference: 환수 사유와 지급 예정의 조건으로 이어 보인다.
  advisor-identity:
    current: 설계사의 조회 권한은 기존 권한 체계에 있는 것으로 봄 (가설).
judgments:
  information:
    ledger-entry:
      value: 기존 유지
      basis: 공식 정산 원장의 내역은 보험사에 있는 정보.
      confidence: 높음
      confidence_note: 정산 원장은 보험사의 기본 시스템
      changes_if: 없음
    payment-schedule:
      value: 기존 고도화
      basis: 분급 시행에 따라 원장 쪽에 생기는 정보이고 이 기능은 받아서 계약 유지 상태와 이어 보임.
      confidence: 낮음
      confidence_note: 원장이 예정 금액을 내줄지 모름
      changes_if: 원장이 내주지 않으면 이 요건을 미룸 (Q-commission-04)
    commission-rule:
      value: 기존 유지
      basis: 수수료 규정은 회사가 관리하는 승인 문서.
      confidence: 보통
      confidence_note: 조항 단위로 찾을 수 있는 형태인지 모름
      changes_if: 규정이 조항 단위로 정리돼 있지 않으면 기존 고도화
    contract-event:
      value: 기존 유지
      basis: 계약 상태 변화는 계약 원장의 공식 정보.
      confidence: 보통
      confidence_note: 이 기능이 계약 상태를 조회하는 연결은 새로 필요
      changes_if: 정산 원장에 계약 상태가 이미 함께 있으면 따로 받지 않음
    advisor-identity:
      value: 기존 유지
      basis: 본인 내역 조회 권한은 기존 권한 체계의 정보.
      confidence: 보통
      confidence_note: 양사 권한 체계가 확인 전
      changes_if: 없음
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 정산 원장의 계약·회차별 내역과 수수료 규정을 쓴다 (요건 statement).
      추론과 업무 흐름: 조회와 계산은 앱 기능이고 차이를 해석하는 문장만 LLM이 맡는다 (요건 explain의 단계 나눔).
      리스크와 안전: 금액은 원장에서만 가져온다. 설계사 본인의 내역만 다룬다.
      비용과 성과: LLM 단계가 하나이고 경로가 정해져 있다.
    confidence: 높음
    confidence_note: 지시서 117이 이 값의 예로 든 기능임
    changes_if: 차이 설명을 정해진 문구로 내도 충분하면 애플리케이션으로 본다.
    impact: 작음
    decided: null
    decided_reason: null
correction:
- wrong: 차이 설명의 금액이나 근거
  who: 담당 설계사와 수수료 담당 부서
  how: 설계사가 틀렸다고 알리면 담당 부서가 원장·규정과 대조해 답하고 설명 기준을 고친다. 답변 표본을 주마다 검수한다.
- wrong: 정산 원장의 금액 자체
  who: 수수료 담당 부서
  how: 설계사가 기존 이의 절차로 정정을 요청한다. 이 기능은 원장을 고치지 않고 정정된 값을 다시 받아 보인다.
- wrong: 지급 예정 금액
  who: 수수료 담당 부서
  how: 원장이 내준 예정 값과 대조해 보기 기준을 고친다. 예정 금액은 확정 값과 구분해 보인다.
cases:
- own-ledger-only
- clawback-reason
- unsettled-period
- rule-not-found
- formal-dispute
- installment-schedule
- lapse-effect
- no-ranking-use
```

#contact 접촉 추천 기능 명세 (업무 그룹: 접촉 활동 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: contact
title: 접촉 추천 기능 명세
status: draft
version: 8
updated: '2026-11-17'
work_group: contact-support
principles:
- advisor-context-and-intent
- work-prioritization
- shared-consultation-record
- decision-reasons-and-outcomes
- proactive-suggestion-timing
permissions:
- PRM-C01
- PRM-C02
- PRM-C04
- PRM-C05
- PRM-C06
- PRM-C07
- PRM-C12
- PRM-C13
- PRM-P001
- PRM-P002
- PRM-P003
- PRM-P004
- PRM-P049
- PRM-P103
- PRM-P104
- PRM-P105
- PRM-P128
- PRM-P130
- PRM-A010
- PRM-A011
- PRM-A012
- PRM-A013
- PRM-A014
- PRM-A015
- PRM-A016
- PRM-A017
- PRM-A018
- PRM-A019
- PRM-A020
- PRM-A021
- PRM-A022
- PRM-A023
- PRM-A024
- PRM-A025
- PRM-A026
- PRM-A027
- PRM-A028
- PRM-A029
- PRM-A030
- PRM-A033
- PRM-D001
- PRM-D002
- PRM-D021
- PRM-D025
- PRM-D026
- PRM-D027
- PRM-D037
- PRM-D039
- PRM-A282
- PRM-A283
- PRM-D070
- PRM-A287
requirements:
- id: contact.scope
  information:
  - scope
  - assignment
  - consultation
  - appointment
  - prior-recommendation
  collaboration:
  - - advisor-request-routing
    - contact-target
  - - login-resume
    - primary
  outputs:
  - decision-scope
  - decision-record
  cases:
  - narrow-scope
  - ambiguous-case
  - repeated-login
  version: 1
  performer:
  - rule.contact-scope
  - agent.contact
  handoffs:
  - request
  change:
    current: CRM이 담당 설계사와 배정 상태로 고객 목록을 거르고, 설계사가 기간이나 고객군 조건으로 좁혀 볼 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 담당 범위와 조건으로 고객을 거르는 것은 CRM의 기본 기능임 (102 설계 4.1절의 예시).
      confidence: 보통
      confidence_note: 분류 기준으로는 분명하나 두 회사 CRM의 담당 범위 관리 수준은 확인 전
      changes_if: CRM이 담당 범위로 거르지 못하거나 한 고객의 일을 상담 건 단위로 나누지 않으면 기존 고도화 (Q-contact-01)
      impact: 보통
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 1
      - 의도 2
      basis: 같은 말이 고객 상황, 다음 행동, 선심사 결과로 갈 수 있고 고객군과 상담 건이 여럿이다 (가상 장면 2).
      confidence: 보통
      confidence_note: 범위를 확인하는 일을 이 요건이 이미 하고 있어 경계가 겹침
      changes_if: 범위 확인 질문을 새 기능으로 옮기기로 하면 이 요건은 판정만 맡는다.
  questions:
  - id: Q-contact-01
    kind: 확인
    company: 회사별
    to: 현업
    text: CRM에서 담당 설계사 기준으로 고객을 거르는지, 한 고객의 일을 상담 건 단위로 나눠 관리하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: Project W Day1에서 새로 만드는 접촉 추천의 첫 단계 (명세 1절 목적, 4절 첫 행)
      question: null
      decided: 현행 유지
      decided_reason: 'Ben 2026-11-16 (106 결정 5): 담당 범위와 조건으로 거르는 CRM의 기능을 그대로 제공함'
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 요청 이해와 다음 행동 제안이 의도와 범위를 정리해 넘기므로 해석 부담이 낮음 (5절 협업 조건). 추론과 업무 흐름: 요청 범위와 담당 권한의 교차 확인은 정해진 조건이고 7절은 권한을 정해진 규칙으로 평가한다고 적음. 같은 고객의 상담 건이 여럿일
        때 목적·약속을 대조하는 예외만 맥락 해석이 필요 (검증 사례 ambiguous-case). 리스크와 안전: 권한 밖 고객을 다루지 않는 것이 핵심이라 일관된 규칙이 유리. 비용과 성과: 대부분 조회와 대조라 규칙이 저렴'
      question: 요청 이해와 다음 행동 제안이 넘기는 요청 범위가 정형 조건(고객군·기간·업무)으로 오는지, 자유 문장 그대로 오는지 확인하면 정할 수 있습니다.
      decided: 규칙
      decided_reason: Ben 11-15 확인
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: '4절 첫 행: 설계사가 요청하거나 범위를 좁혀 다시 볼 때 시작. 로그인 때 기존 결과 조회는 업무 화면이 맡음 (5절 협업 조건)'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: '5절 협업 조건: 설계사가 대화 창구에서 요청. 범위를 좁혀 다시 보기는 화면 필터로도 가능해 보임 (검증 사례 narrow-scope)'
      question: 범위를 좁혀 다시 보기를 업무 화면의 필터로도 제공하는지 확인이 필요합니다.
      decided: 대화
      decided_reason: Ben 11-15 확인
    human:
      value: 자동 실행
      confidence: 높음
      basis: '리스크와 안전: 판단 범위는 고객에게 나가는 행동이 아니라 다음 판단의 입력이라 되돌리기 쉬움. 근거가 부족하면 확인 질문을 돌려주고 해당 추천을 보류 (3절, 5절 판단과 예외)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 고객에게 직접 영향을 주는 결정이 아님. 다만 담당 권한 밖 고객 정보를 다루지 않게 하는 일은 개인정보 처리와 닿고, 고객별 원본 조회 권한은 현업 확인 필요 (2절)
      question: 담당 권한 확인을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: 일반
      decided_reason: Ben 11-15 확인
    split:
    - step: 요청 범위와 담당 권한 교차 확인
      mode: 규칙
    - step: 상담 건이 여럿일 때 요청 목적·약속 대조와 확인 질문
      mode: LLM 판단
    outside_agent:
      reason: 공통 통제
      basis: 담당 권한 범위는 모든 기능이 같은 판정을 써야 하고 건너뛸 수 없다.
- id: contact.eligibility
  information:
  - scope
  - assignment
  - permission
  - appointment
  - prior-recommendation
  collaboration:
  - - campaign-to-advisor
    - individual-review
  - - contact-restriction
    - stale-recommendation
  outputs:
  - eligibility
  - decision-record
  cases:
  - withdrawal
  - missing-consent
  version: 1
  performer: rule.contact-eligibility
  handoffs:
  - candidate
  change:
    current: 마케팅 동의, 수신 거부, 야간 연락 제한은 회사의 동의 관리와 발송 통제에 규칙으로 있을 것으로 봄 (가설). 목적·채널별로 나눠 관리하는지는 회사마다 다를 것으로 봄.
    kpi_path:
    - - regulatory-and-ai-risk
      - contact-eligibility
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - qualified-conversations
      - contact-eligibility
      - 추천 시점에 연락 동의·제한·채널 요건을 확인한 추천만 내보내는 비율이 이 요건의 직접 품질이다.
  judgments:
    class:
      value: 기존 유지
      basis: 동의와 연락 제한을 규칙으로 확인하는 일은 있던 통제임 (102 설계 4.1절의 예시). 명세도 실행 직전에는 기존 공통 통제로 다시 확인한다고 적음.
      confidence: 보통
      confidence_note: 회사별 동의 관리 수준이 확인 전 (102 설계 부록 3)
      changes_if: 동의를 목적·채널별로 나눠 관리하지 않으면 기존 고도화 (Q-contact-02)
      impact: 보통
    kpi_path:
      contact-eligibility:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      qualified-conversations/contact-eligibility:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의하고, 같은 일을 재는 전략 성과 지표가 이미 이 요건에 이어져 있다.
        confidence: 보통
        confidence_note: 동의 최신 상태를 확인하는 원천이 회사별로 확인 전
        changes_if: 두 지표를 하나로 합치면 합친 지표로 옮긴다
  questions:
  - id: Q-contact-02
    kind: 확인
    company: 회사별
    to: 준법
    text: 연락 동의와 제한을 목적·채널별로 나눠 관리하는지, 철회가 추천이나 예약 연락에 얼마나 빨리 반영되는지, 동의 원천이 여럿일 때 무엇을 우선하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 목적·채널별 허용·제한·확인 필요 판정은 이 명세에서 새로 정의함 (5절). 다만 실행 직전 연락 요건은 기존 공통 통제로 다시 확인한다고 적혀 있어 (1절 협업 경계) 기존 통제를 넓히는 일일 수도 있음
      question: '현업 확인: 기존 연락 통제 기능의 범위'
      decided: 기존 시스템 개선
      decided_reason: 'Ben 2026-11-16 (106 결정 5): 동의 관리를 목적·채널별로 넓힘'
    mode:
      value: 규칙
      confidence: 높음
      basis: '7절 적합성 기준(추론과 업무 흐름): 연락 제한·권한·중복은 정해진 규칙으로 평가. 판정값이 허용·제한·확인 필요 셋으로 정해져 있고 원천 불명·기록 충돌은 확인 필요로 둠 (5절). 데이터와 맥락: 정형 동의 기록. 리스크와 안전: 설명 가능하고 일관된 판정이
        필요해 에이전트가 맞지 않음. 동의 원천의 우선순위(현업 확인 필요)는 규칙의 내용을 바꿀 뿐 실행 수단은 바꾸지 않음 비용과 성과: 접촉 판단마다 실행되므로 지연 없이 같은 답을 내는 규칙이 맞음.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: '4절: 캠페인 후보 배정, 동의 철회 확인 때 시작. 철회는 이미 수락된 추천에도 바로 적용해야 함 (검증 사례 withdrawal). 접촉 추천 요청 안에서도 함께 평가됨'
      question: 캠페인 후보 배정이 한 번에 많이 들어오면 트리거 배치로 처리해도 되는지 확인이 필요합니다.
      decided: 이벤트 즉시
      decided_reason: Ben 11-15 확인
    entry:
      value: 서비스
      confidence: 높음
      basis: 공통 연락 통제와 캠페인 배정에서 들어오고, 결과는 접촉 추천과 재판단이 씀 (5절 협업 조건, 협업 요건 contact-restriction·campaign-to-advisor)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 높음
      basis: '리스크와 안전: 제한·확인 필요는 연락을 막는 쪽으로만 작동하고, 확인할 수 없으면 확인 필요로 둠 (5절). 실행 직전 공통 통제가 다시 확인함 (1절). 설계사 승인을 기다리면 철회 반영이 늦어짐'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 높음
      basis: 연락 동의·채널 제한 판정. 직접 품질 지표 '접촉 추천의 연락 요건 확인 정확률'이 전략 성과 'AI 지원 판매의 고객 보호 강화'에 속함 (7절, regulatory-and-ai-risk)
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 연락 동의와 제한의 확인은 건너뛸 수 없고 캠페인 대상 선정도 같은 판정을 쓴다.
- id: contact.prioritize
  information:
  - consultation
  - appointment
  - journey
  - hold
  - availability
  - campaign
  - sales-goal
  - prospects
  - goal-progress
  - profile-signal
  uses_outputs:
  - decision-scope
  - eligibility
  - retention-candidate
  collaboration:
  - - work-priority-and-timing
    - primary
  - - work-priority-and-timing
    - stalled-reason
  - - work-priority-and-timing
    - available-time
  - - work-priority-and-timing
    - prospect-ranking
  - - campaign-to-advisor
    - unknown-need
  - - campaign-to-advisor
    - promise-conflict
  outputs:
  - recommendation
  - decision-record
  cases:
  - case-ranking
  - no-prediction
  - appointment-change
  - goal-gap
  collaboration_cases:
  - - login-resume
    - added-after-deadline
  version: 1
  performer: agent.contact
  handoffs:
  - need
  - score
  - time
  - candidate
  - goal
  - profileSignal
  - step
  - prompt
  models:
  - model.daily-priority
  - model.advisor-profile
  - model.customer-needs
  - model.prospect-likelihood
  - content.stall-reasons
  change:
    current: CRM이나 캠페인 시스템이 조건에 맞는 고객 목록을 뽑아 주고, 누구에게 먼저 연락할지는 설계사가 약속과 메모를 떠올려 정할 것으로 봄 (가설). 목록에는 왜 지금인지가 붙지 않을 것으로 봄.
    difference: 허용된 목적·채널 안에서 고객의 필요, 약속과 미처리 요청, 지연 영향, 설계사 일정, 캠페인 목적을 함께 대조해 순서와 이유, 권장 시점·채널을 제안한다. 설계사 본인 목표 대비 진도와 프로필 신호의 보완 영역은 이유에 덧붙일 뿐 고객 기한으로 정한 순서와 설계사가
      받는 기회를 바꾸지 않는다 (후보 연결).
    kpi_path:
    - - channel-productivity
      - recommendation-to-consultation
      - 이유와 시점이 붙은 추천을 받은 설계사가 실제로 연락해 상담을 시작하는 고객의 비율이 오른다.
    - - qualified-conversations
      - work-priority
      - 같은 시점의 정보로 현업 검토자가 합의한 우선 과제를 앞에 두는 비율이 이 요건의 직접 품질이다.
    - - qualified-conversations
      - lead-consultation
      - 가입 가능성과 근거로 순서를 가른 배정 가망고객에게 설계사가 먼저 연락해 상담을 시작하는 비율이 오른다.
    measure: 검수 표본에서 현업 검토자가 합의한 우선 과제를 앞에 둔 비율, 추천한 고객 가운데 승인된 관찰 기간 안에 상담을 시작한 비율
    needs:
      data:
      - 고객 여정 단계와 체류 사유
      - 약속과 미처리 요청
      - 설계사 가용 시간
      - 캠페인 목적과 유효기간
      - 설계사 본인 목표 대비 진도 (후보 연결)
      - 프로필 신호의 보완 영역 (후보 연결)
      control:
      - 추천 순위에 수수료를 넣지 않는 기준
      - 수락률을 평가에 쓰지 않고 관리자가 건별 수락 여부를 보지 않는 기준 (PRM-C01, PRM-C02)
      - 프로필 신호는 덧붙이기만 하는 통제 기준 (control.advisor-profile의 APU-05)
      habit:
      - 하루를 시작할 때 오늘 할 일의 추천과 이유를 본다
      - 추천을 고치거나 미룰 때 이유를 남긴다
    risks:
    - risk: 회사 목표나 캠페인이 순서를 끌고 가 고객의 필요와 어긋난 연락을 권한다
      alternative: 고객의 필요와 약속을 먼저 대조하고 캠페인은 후보로만 다루며 수수료는 순위에 넣지 않는다
    - risk: 추천이 지시로 받아들여져 위촉 계약의 지휘·감독으로 보인다
      alternative: 모든 추천은 설계사가 수락·수정·보류하고 미뤄도 불이익이 없으며 수락률을 평가에 쓰지 않는다
    - risk: 추천이 맞지 않아 설계사가 목록을 보지 않는다
      alternative: 수정·보류 이유를 다음 추천 조건에 반영하고 주마다 표본을 검수한다
  judgments:
    class:
      value: 기존 고도화
      basis: 조건으로 뽑던 목록이 맥락과 이유가 붙은 우선순위로 바뀜. 과제 설명 3장이 든 예라고 102 설계 부록 3이 적음.
      confidence: 보통
      confidence_note: 분류 기준의 예와 같지만 고객사의 지금 목록 방식은 확인 전
      changes_if: 고객사에 대상 목록을 뽑는 기능이 전혀 없으면 신규로 다시 봄 (Q-contact-03)
      impact: 큼
    kpi_path:
      recommendation-to-consultation:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 기여를 '대상과 접촉 사유를 제안'으로 적음. 상담 시작은 설계사 실행과 고객 응답을 거침.
        confidence: 보통
        confidence_note: 공동 성과이고 추천 없이 연락하던 때의 기준선이 확인 전
        changes_if: 추천 고객과 실제 상담을 이을 기록이 없으면 잴 수 없음 (Q-contact-09)
      work-priority:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의함 (function-outcomes의 work-priority).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 산식을 그대로 적음
        changes_if: 현업 검토자의 합의 기준이 정해지지 않으면 잴 수 없음
      lead-consultation:
        value: 근거 있음
        basis: 입력에 배정 가망고객과 가입 가능성이 있고, 같은 요건이 추천 고객의 상담 시작률에 이미 이어져 있다. 배정 가망고객은 그 일부다.
        confidence: 보통
        confidence_note: 공동 성과이고 배정 가망고객만 따로 본 기준선이 확인 전
        changes_if: 배정 가망고객을 추천 목록에서 가려낼 유입 경로 기록이 없으면 잴 수 없음
  questions:
  - id: Q-contact-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 오늘 연락할 고객을 지금 무엇을 보고 정하는지(CRM 목록, 캠페인 목록, 수첩), 그 목록에 왜 지금인지가 붙는지 알려 주세요.
    status: 열림
  - id: Q-contact-04
    kind: 논의
    company: 공통
    to: 현업
    text: 임박한 기존 약속과 캠페인 연락이 겹칠 때 무엇을 먼저 둘지 정해야 합니다.
    options:
    - 임박한 약속을 먼저 검토한다
    - 캠페인 유효기간이 더 급하면 캠페인을 먼저 둔다
    recommendation: 임박한 약속을 먼저 검토한다. 명세의 초안 가설이고 고객 약속 이행이 전략 성과의 하나다.
    status: 열림
  - id: Q-contact-05
    kind: 논의
    company: 공통
    to: 준법
    text: 설계사 본인 목표 대비 진도를 추천 이유에 덧붙일지 정해야 합니다. 위촉 계약에서 활동 지시로 보일 수 있는지 함께 봐야 합니다.
    options:
    - 덧붙인다. 순서는 바꾸지 않는다
    - 덧붙이지 않고 영업 현황에서만 보인다
    recommendation: 덧붙인다. 설계사 본인이 확인하고 고친 목표만 쓰고 고객 기한으로 정한 순서는 바꾸지 않는다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: '1절 목적: 누구에게 어떤 목적으로 언제·어떤 채널로 연락할지 결정을 돕는 Project W의 새 기능'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 상담 체류 사유·고객 진술·약속·캠페인 목적을 함께 해석해야 해 높음. 추론과 업무 흐름: 예측 점수나 회사 목표가 없을 때 다른 근거로 순서를 정하고 한계를 남기는 등 경로가 달라져 높음 (5절 판단과 예외). 리스크와 안전: 설계사가
        수락·수정·보류하므로 감당 가능. 비용과 성과: 고정 규칙·수작업과 비교할 기준선이 현업 확인 전이고, 약속과 캠페인이 충돌할 때의 우선순위도 초안 가설이라 (7절) 높음으로 두지 않음'
      question: 실제 처리량·허용 지연·업무 비용의 기준선과 약속·캠페인 우선순위 기준이 확인되면, 고정 규칙으로 충분한지 비교해 정할 수 있습니다.
      decided: LLM 판단
      decided_reason: Ben 11-15 확인 (117에서 값 이름만 바뀜)
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: '4절: 설계사 요청 때와 캠페인 후보 배정 때 시작. 설계사 요청 (검증 사례 requested-now)을 주된 계기로 봄'
      question: 캠페인 후보가 배정되면 바로 순위를 다시 매기는지, 설계사가 볼 때 매기면 되는지 확인이 필요합니다.
      decided: 요청 시 실시간
      decided_reason: Ben 11-15 확인
    entry:
      value: 대화
      confidence: 보통
      basis: '검증 사례 requested-now: 설계사가 대화로 요청. 결과는 업무 목록에도 반영됨 (contact.notify-advisor의 제시 방식 표)'
      question: 추천 목록을 업무 화면에서 직접 여는 것을 주된 진입으로 볼지 확인이 필요합니다.
      decided: 화면
      decided_reason: 추천 목록은 첫 화면의 '오늘 할 일'에서 연다 (006 첫 화면 세 칸). Ben 11-15
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 설계사가 추천과 이유를 검토하고 수락·수정·보류하며 실제 연락을 결정 (2절). 수락은 실행 예정 상태일 뿐 실제 접촉은 설계사가 함 (협업 요건 advisor-decision-and-execution)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: AI가 고객 연락의 대상·목적·시점을 제안함. 연결 KPI가 고객 보호 성과와 맞물려 (7절) 금융소비자 보호 관점의 검토가 필요해 보임. 회사 AI 활용 통제에서 고영향으로 분류하는지는 확인 전
      question: AI가 고객 연락 순서를 제안하는 일을 회사 AI 활용 통제에서 고영향으로 분류하는지 준법감시 확인이 필요합니다.
      decided: 준법 검토 필요
      decided_reason: Ben 11-15 확인
- id: contact.replan
  information:
  - consultation
  - appointment
  - hold
  - availability
  - preparation
  - preparation-material
  - design-version
  - prior-recommendation
  - outcome
  - permission
  collaboration:
  - - customer-change
    - contact-change
  - - customer-change
    - time-change
  - - customer-change
    - prep-change
  - - customer-change
    - material-change
  - - customer-change
    - coverage-change
  - - resume-on-condition
    - resume-review
  - - advisor-decision-and-execution
    - reassess-purpose
  - - consultation-outcome-feedback
    - changed-next-action
  - - promise-registration-and-overdue
    - contact-needed
  - - login-resume
    - new-impact
  outputs:
  - reassessment
  - decision-record
  cases:
  - appointment-change
  - combined-change
  - wrong-document
  - late-event
  - client-correction
  collaboration_cases:
  - - customer-change
    - friday-to-monday
  - - customer-change
    - coverage-changed-too
  version: 1
  performer: agent.contact
  handoffs:
  - signal
  - time
  - step
  change:
    current: 고객이 약속이나 요청을 바꾸면 설계사가 메모와 일정을 직접 고치고, 이미 뽑아 둔 연락 목록과 알림은 그대로 남을 것으로 봄 (가설).
    difference: 바뀐 사실이 닿는 추천과 후속 업무만 찾아 유지·갱신·보류·취소를 다시 판단하고 이유를 남긴다. 무효가 된 추천은 바로 표시하고, 새 추천은 설계사가 검토한다.
    kpi_path:
    - - follow-up
      - promise-fulfilled
      - 바뀐 약속에 맞춰 연락 추천과 준비가 바로 고쳐지면 옛 약속에 맞춘 연락과 놓치는 약속이 준다.
    - - regulatory-and-ai-risk
      - executed-contact-compliance
      - 동의 철회와 채널 제한이 이미 수락된 추천에도 바로 적용되면 실제 접촉의 연락 조건 준수율이 오른다.
    measure: 변경 사건이 생긴 건 가운데 이전 추천을 알맞게 유지·보류·대체한 비율(사례 검수), 무효가 된 추천이 남아 있던 시간, 변경 뒤 기한 안에 이행한 약속의 비율
    needs:
      data:
      - 바뀐 사실과 출처·적용 시점
      - 기존 추천과 당시 근거
      - 최신 약속과 준비 상태
      - 수정안의 검토 가능 여부
      control:
      - 대상이나 연락 목적이 바뀌면 연락 요건을 다시 확인하는 기준 (PRM-C07)
      - 무효 표시와 새 추천의 승인 단계를 나누는 기준
      habit:
      - 고객이 바꾼 약속과 요청을 그때 기록에 남긴다
    risks:
    - risk: 모호한 메모를 확정된 변경으로 읽어 맞는 추천을 무효로 만든다
      alternative: 확정 여부가 불분명하면 기존 추천을 보류로 두고 설계사에게 확인 질문을 낸다
    - risk: 작은 변경마다 다시 판단해 알림이 잦아진다
      alternative: 후속 행동, 기한, 근거가 실제로 바뀐 때에만 다시 알리고 나머지는 이력에만 남긴다
  judgments:
    class:
      value: 신규
      basis: 바뀐 사실을 보고 앞선 판단을 스스로 바꾸는 일은 지금 설계사가 메모로 고쳐 쓰는 일로 봄 (102 설계 4.1절의 예시).
      confidence: 보통
      confidence_note: 지금도 사람이 메모로 고쳐 쓰는 일이라는 가설에 기댐 (102 설계 부록 3)
      changes_if: 고객사 시스템이 약속 변경에 따라 할 일을 자동으로 고치고 있으면 기존 고도화 (Q-contact-06)
      impact: 큼
    kpi_path:
      promise-fulfilled:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적고, 협업 요건 customer-change가 같은 전략 지표를 가리킴.
        confidence: 보통
        confidence_note: 공동 성과이고 변경 건만 따로 본 기준선이 없음
        changes_if: 약속 변경이 드물면 기여가 작아짐
      executed-contact-compliance:
        value: 근거 있음
        basis: 검증 사례 withdrawal이 철회를 수락된 추천에도 적용하도록 정함. 전략 성과 문서의 기여 기능에는 이 기능이 아직 없음.
        confidence: 보통
        confidence_note: 실행 직전 공통 통제가 따로 막고 있어 이 요건의 몫을 가르기 어려움
        changes_if: 공통 통제만으로 준수율이 충분하면 기여 근거 약함
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 1
      - 다음 2
      - 다음 3
      basis: 고객이 약속이나 조건을 바꾸면 추천, 준비, 초안을 다시 보는 일이 이어진다.
      confidence: 보통
      confidence_note: 재판단이 이미 관련 기능으로 넘기고 있어 겹칠 수 있음
      changes_if: 재판단 결과가 설계사에게 한 번에 보이면 제안을 뺀다.
  questions:
  - id: Q-contact-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객이 약속이나 요청을 바꿨을 때 이미 잡아 둔 연락 계획과 알림이 시스템에서 어떻게 되는지, 설계사가 무엇을 손으로 고치는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: '4절 셋째 행과 5절: 변경 사건이 영향을 주는 추천만 다시 판단하는 새 기능'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 메모, ‘다음 월요일쯤’ 같은 모호한 표현, 늦게 도착한 기록을 해석해야 해 높음 (7절). 추론과 업무 흐름: 바뀐 전제에 따라 확인 순서와 협업 기능이 달라지는 동적 경로라 높음 (5절 판단과 예외). 리스크와 안전: 설계사가
        실행을 결정하고 미확인은 보류로 처리. 비용과 성과: 기준선이 현업 확인 전이라 높음으로 두지 않음. 연락 요건 재확인은 contact.eligibility의 규칙을 그대로 씀'
      question: 변경 건수·허용 지연·건당 비용의 기준선이 확인되면 설계사 수작업 대비 효과로 확정할 수 있습니다.
      decided: LLM 판단
      decided_reason: Ben 11-15 확인 (117에서 값 이름만 바뀜)
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: '4절 셋째·넷째 행: 고객 답변·약속·자료 도착·동의 철회·기한 경과 같은 사건이 생기면 그 건만 재검토. 분류 틀의 이벤트 즉시 예(고객 약속 변경)와 같음'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 일정 관리, 상담·활동 기록, 공통 연락 통제, 로그인 처리에서 사건이 넘어옴 (5절 협업 조건, 협업 요건 customer-change·resume-on-condition·login-resume)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 새 추천과 대체 추천은 설계사가 검토. 다만 무효가 된 기존 추천의 취소·보류 표시는 승인 없이 바로 적용해야 잘못된 연락을 막을 수 있음 (검증 사례 appointment-change, withdrawal)'
      question: 기존 추천의 무효화·보류는 자동으로 적용하고 새 추천만 설계사 승인으로 둘지 정해 주세요. 그렇게 정하면 단계를 나눠 적습니다.
      decided: 제안 후 승인
      decided_reason: Ben 11-15 확인
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 재판단 결과가 고객 연락 추천을 바꿈. contact.prioritize와 같은 이유로 준법 검토가 필요해 보이고, 고영향 분류 여부는 확인 전
      question: contact.prioritize의 통제 등급 질문과 같습니다. 함께 정하면 됩니다.
      decided: 준법 검토 필요
      decided_reason: Ben 11-15 확인
    split:
    - step: 바뀐 사실 해석과 영향받는 판단 찾기
      mode: LLM 판단
      human: 제안 후 승인
    - step: 대상이나 연락 목적이 바뀐 건의 연락 요건 재확인
      mode: 규칙
      human: 자동 실행
    - step: 무효화 표시
      mode: 규칙
      human: 자동 실행
- id: contact.notify-advisor
  information:
  - appointment
  - availability
  - preparation
  - hold
  - prior-recommendation
  - profile-signal
  uses_outputs:
  - recommendation
  - reassessment
  collaboration:
  - - work-priority-and-timing
    - timing-review
  - - work-priority-and-timing
    - available-time
  - - resume-on-condition
    - resume-review
  - - login-resume
    - new-impact
  outputs:
  - delivery
  - decision-record
  cases:
  - urgent-preparation
  - high-priority-later
  - wrong-document
  - repeated-login
  - requested-now
  - missed-proposal
  version: 1
  performer:
  - agent.contact
  - rule.contact-notice-dedup
  handoffs:
  - prompt
  - profileSignal
  - proactiveCandidate
  models:
  - model.advisor-profile
  change:
    current: 약속 리마인드나 만기 안내 같은 알림이 정해진 조건에 맞으면 일괄로 나갈 것으로 봄 (가설). 지금 알릴지 기다릴지는 가리지 않을 것으로 봄.
    difference: 새 사실, 지연 영향, 준비 기한, 설계사가 진행 중인 일을 보고 먼저 제안할지, 업무 목록에 반영할지, 보류할지를 고르고 이유를 붙인다. 같은 내용은 다시 알리지 않는다. 설계사가 고른 안내 선호는 보여 주는 방식에만 반영한다 (후보 연결). 고른 결과를 설계사에게 보이는 일은 요청 이해와 다음 행동 제안이 맡는다 (후보 연결).
    kpi_path:
    - - advisor-execution
      - proactive-timing-accuracy
      - 지금 제안할지 기다릴지를 올바르게 판단한 비율이 이 요건의 직접 품질이다.
    - - advisor-execution
      - proactive-reason-fit
      - 제안하거나 보류한 이유가 당시의 업무 근거와 맞는 비율이 이 요건의 직접 품질이다.
    - - follow-up
      - promise-fulfilled
      - 준비를 시작해야 할 때 먼저 알리면 준비가 늦어 약속을 놓치는 건이 준다.
    - - follow-up
      - timely-prompt
      - 즉시 제안, 목록 유지, 추가 확인 가운데 고른 것이 검토 기준과 맞는 비율이 이 요건의 직접 품질이다.
    - - follow-up
      - prompt-evidence
      - 제안 이유가 당시 확인된 상황·약속·새 정보와 맞는 비율이 이 요건의 직접 품질이다.
    measure: 검수 표본에서 제안·보류·누락 후보를 당시 약속, 지연 영향, 진행 중 업무와 대조한 적합률, 같은 내용으로 다시 나간 안내 건수
    needs:
      data:
      - 약속과 준비 기한
      - 준비 상태와 자료별 준비 소요 시간
      - 설계사 일정과 가용 시간
      - 기존 안내 이력
      - 프로필 신호의 안내 선호 (후보 연결)
      control:
      - 선제 제안의 허용 기준
      - 기한을 넘긴 약속과 연락 제한 같은 지켜야 할 것은 안내 선호와 상관없이 보이는 기준 (control.advisor-profile의 APU-04)
      habit:
      - 먼저 온 제안의 시점이나 이유가 맞지 않으면 그 자리에서 표시한다
    risks:
    - risk: 먼저 제안이 잦아 설계사가 알림을 무시한다
      alternative: 허용 기준이 정해지기 전에는 약속이나 준비 기한에 닿는 변화만 먼저 알리고 나머지는 업무 목록에 반영한다
    - risk: 안내 선호를 따르다 꼭 알려야 할 것을 줄인다
      alternative: 지켜야 할 것은 선호와 상관없이 맨 위에 보이고 선호는 설명의 깊이와 묶는 방식에만 쓴다
  judgments:
    class:
      value: 기존 고도화
      basis: 조건 알림이 지금 알릴지 기다릴지의 판단으로 바뀜 (102 설계 4.1절의 예시).
      confidence: 보통
      confidence_note: 조건 알림과의 경계가 해석에 기댐 (102 설계 부록 3)
      changes_if: 지금 알림이 조건 없이 일괄 발송이거나 알림 자체가 없으면 신규 (Q-contact-07)
      impact: 보통
    kpi_path:
      proactive-timing-accuracy:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 직접 품질로 적음 (advisor-execution의 proactive-timing-accuracy).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 지표를 그대로 적음
        changes_if: 놓친 제안을 찾을 검수 표본이 없으면 누락을 잴 수 없음
      proactive-reason-fit:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 직접 품질로 적음 (advisor-execution의 proactive-reason-fit).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 지표를 그대로 적음
        changes_if: 판단 이력이 남지 않으면 잴 수 없음
      promise-fulfilled:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적음. 이행은 설계사 실행과 준비를 함께 거침.
        confidence: 보통
        confidence_note: 공동 성과이고 준비 소요 시간 기준이 확인 전
        changes_if: 약속 지연의 원인이 준비 시점이 아니면 기여가 작아짐
      timely-prompt:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의하고 산식이 이 요건의 선택을 그대로 센다.
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 산식을 그대로 적음
        changes_if: 검토 기준이 정해지지 않으면 잴 수 없음
      prompt-evidence:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의하고 산식이 이 요건이 붙인 이유를 그대로 검수한다.
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 산식을 그대로 적음
        changes_if: 검수 기준이 정해지지 않으면 잴 수 없음
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 2
      - 다음 4
      basis: 접촉 추천이 정한 제안 시점을 업무 흐름의 제안과 함께 놓고 지금 보일 것을 고른다.
      confidence: 보통
      confidence_note: 고르는 일의 경계가 협업 요건에만 적혀 있음
      changes_if: 제안이 한 번에 하나만 나온다면 고르는 일이 필요 없다.
  questions:
  - id: Q-contact-07
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사에게 지금 어떤 알림이 어떤 조건으로 가는지, 알림이 많아 무시되는 일이 있는지 알려 주세요.
    status: 열림
  - id: Q-contact-08
    kind: 논의
    company: 공통
    to: 현업
    text: 설계사가 요청하지 않았는데 먼저 알리는 기준을 정해야 합니다.
    options:
    - 약속이나 준비 기한에 닿는 변화만 먼저 알린다
    - 중요한 변화는 기한과 상관없이 먼저 알린다
    recommendation: 약속이나 준비 기한에 닿는 변화만 먼저 알린다. 알림이 잦으면 설계사가 무시한다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: '1절 목적: 설계사가 요청하지 않았어도 근거가 있으면 먼저 제안하는 새 기능'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 약속·준비 기한·설계사 일정을 함께 봐야 함. 추론과 업무 흐름: 먼저 제안·목록 반영·보류 가운데 고르고 이유를 써야 해 높음 (5절 제시 방식 표). 직접 요청 응답과 중복 안내 차단은 정해진 조건이라 규칙. 리스크와 안전: 설계사에게만
        보이는 안내라 낮음. 비용과 성과: 준비 소요 시간과 선제 제안의 허용 기준이 현업 확인 전이라 (7절) 높음으로 두지 않음'
      question: 선제 제안의 허용 기준(얼마나 급하면 먼저 알릴지)이 정해지면, 규칙으로 충분한지 비교해 정할 수 있습니다.
      decided: LLM 판단
      decided_reason: Ben 11-15 확인 (117에서 값 이름만 바뀜)
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: '4절 넷째 행과 5절 협업 조건: 추천·재판단 결과가 나오거나 보류 재개·로그인에서 새 사실이 확인될 때 판단. 설계사가 직접 요청하면 요청 시 실시간'
      question: null
      decided: 이벤트 즉시
      decided_reason: Ben 11-15 확인
    entry:
      value: null
      confidence: null
      basis: 5절 제시 방식 표는 먼저 제안·목록 반영·보류 같은 방식만 정하고, 설계사에게 어디로 보이는지는 정하지 않음
      question: 먼저 제안을 업무 화면의 알림으로 보일지, 대화 창구의 메시지로 보낼지 명세에 없습니다. 어느 쪽이 업무상 요구인지 정해 주세요.
      decided: 화면
      decided_reason: 제안이 첫 화면 알림으로 보인다. Ben 11-15
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 이 판단은 설계사에게 언제 어떻게 보일지만 정하고 고객 연락은 바꾸지 않음. 결정은 설계사가 함. 다만 선제 제안이 지나치면 설계사 업무를 방해할 수 있어, 허용 기준이 정해지기 전까지는 보통'
      question: null
      decided: 자동 실행
      decided_reason: Ben 11-15 확인
    control:
      value: 일반
      confidence: 보통
      basis: 고객에게 나가는 행동이 아니라 설계사에게 보이는 방식에 대한 판단. 제안·보류 근거 적합률 (7절)은 근거 기록으로 확인
      question: 설계사에게만 보이는 선제 제안도 AI 활용 통제의 근거 기록 대상으로 둘지 확인이 필요합니다.
      decided: 일반
      decided_reason: Ben 11-15 확인
    split:
    - step: 직접 요청 응답과 중복 안내 차단
      mode: 규칙
    - step: 먼저 제안·목록 반영·보류 가운데 선택과 이유 작성
      mode: LLM 판단
- id: contact.record-and-review
  information:
  - consultation
  - prior-recommendation
  - outcome
  uses_outputs:
  - decision-scope
  - eligibility
  - recommendation
  - reassessment
  - delivery
  - retention-candidate
  collaboration:
  - - advisor-decision-and-execution
    - record-decision
  - - consultation-outcome-feedback
    - primary
  - - consultation-outcome-feedback
    - changed-next-action
  outputs:
  - decision-record
  cases:
  - outcome-review
  - missed-proposal
  - late-event
  version: 1
  performer:
  - app.sfa
  - 사람
  handoffs:
  - adjust
  models:
  - content.judgment-review
  change:
    current: 활동 기록에 연락한 사실과 결과는 남지만, 왜 그 고객을 그때 추천했는지와 그 추천이 맞았는지는 남지 않을 것으로 봄 (가설).
    difference: 추천·보류 판단마다 당시의 사실과 추정, 출처를 남기고 설계사의 결정, 실제 연락, 고객 반응을 원래 판단에 잇는다. 상담·활동 기록이 넘긴 제안 평가와 실제 결과를 다음 제안 조건에 반영하고, 검수자가 표본과 놓친 제안을 확인한다.
    kpi_path:
    - - advisor-execution
      - proactive-timing-accuracy
      - 판단 이력과 실제 결과가 이어져 있어야 제안 시점이 맞았는지 검수하고 다음 제안 조건을 고친다.
    - - channel-productivity
      - recommendation-to-consultation
      - 추천한 고객과 실제 상담 시작이 이어져 있어야 이 비율을 재고 추천 기준을 고친다.
    - - advisor-execution
      - proactive-reason-fit
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    measure: 판단 이력 가운데 근거와 출처, 설계사 결정, 실행 결과가 모두 이어진 비율, 검수 표본에서 찾은 놓친 제안 건수
    needs:
      data:
      - 추천·보류 판단과 사용한 근거
      - 설계사의 수락·수정·보류와 이유
      - 실제 연락과 고객 반응
      control:
      - 판단 이력의 보존 기간과 열람 권한
      - 관리자가 설계사의 건별 수락 여부를 보지 않는 기준 (PRM-C01)
      - 에이전트 판단 표본 검수표 (PRM-C13)
      habit:
      - 추천을 고치거나 미룬 이유와 실제로 한 일을 기록에 남긴다
    risks:
    - risk: 판단 이력이 설계사 감시나 평가에 쓰인다
      alternative: 이력은 판단 품질 검수와 다음 제안 조정에만 쓰고 수락률은 평가 지표로 집계하지 않는다
    - risk: 설계사가 결과를 남기지 않아 이력이 끊긴다
      alternative: 상담·활동 기록의 초안이 결과를 대신 채우고 설계사는 확인만 한다
    kpi_role: measurement-evidence
  judgments:
    class:
      value: 신규
      basis: 추천 이유와 실제 결과를 짝지은 기록은 없던 정보임 (102 설계 4.1절의 예시). 활동 기록 자체는 있었을 것으로 봄.
      confidence: 보통
      confidence_note: 활동 기록에 무엇이 남는지 확인 전 (102 설계 부록 3)
      changes_if: 추천 이유까지 남기는 기록이 이미 있으면 기존 고도화 (Q-contact-09)
      impact: 큼
    kpi_path:
      proactive-timing-accuracy:
        value: 근거 있음
        basis: 명세가 이 요건을 제안 시점·근거 지표의 측정 근거 제공으로 정함 (metrics_role). 지표를 직접 움직이지는 않음.
        confidence: 보통
        confidence_note: 측정 근거이고 개선은 검수 뒤 기준을 고쳐야 생김
        changes_if: 검수 운영이 없으면 이력이 있어도 지표가 움직이지 않음
      recommendation-to-consultation:
        value: 근거 있음
        basis: 명세가 이 요건을 추천 후 상담 시작률의 측정 근거 제공으로 정함 (metrics_role).
        confidence: 보통
        confidence_note: 측정 근거이고 추천과 상담을 이을 키가 확인 전
        changes_if: 추천과 실제 상담을 이을 키가 없으면 잴 수 없음 (Q-contact-09)
      proactive-reason-fit:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-contact-09
    kind: 확인
    company: 회사별
    to: IT
    text: 활동 기록에 지금 무엇이 남는지, 시스템이 뽑아 준 연락 목록과 실제 연락·상담을 이을 키가 있는지 알려 주세요.
    status: 열림
  - id: Q-contact-10
    kind: 확인
    company: 공통
    to: 준법
    text: 추천 판단 이력의 보존 기간과 열람 권한에 적용할 기준이 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 판단 이력은 Operational Intelligence의 '에이전트 추천·판단 기록'에 새로 쌓는 정보 (업무 데이터 정의, 명세 6절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 높음
      basis: '적합성 평가. 데이터와 맥락: 앞 단계가 만든 정형 판단 이력과 상담·활동 기록의 결과를 잇는 일이라 낮음. 추론과 업무 흐름: 정해진 항목을 저장·연결하는 고정 경로. 리스크와 안전: 기록은 사실 그대로여야 해 생성형 처리를 피하는 편이 맞음. 확인 사실과 추정의
        구분은 판단을 만든 단계가 함께 넘김 (5절 판단과 예외). 놓친 제안 검수는 검수자가 함 (검증 사례 missed-proposal) 비용과 성과: 판단마다 남기는 기록이라 건당 비용이 낮아야 하고 해석이 필요 없음.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: 판단할 때마다 기록하고, 설계사 결정·실행 결과가 확인되면 원래 판단에 연결 (5절 협업 조건, 협업 요건 advisor-decision-and-execution·consultation-outcome-feedback)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 다른 요건의 판단 결과와 상담·활동 기록의 결과가 들어옴 (5절 입력·협업 조건)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 높음
      basis: '리스크와 안전: 기록은 판단을 바꾸지 않고 사실 그대로 남김. 수락·실행·반응의 확인 여부를 각각 표시 (5절). 품질 검수는 별도 단계에서 사람이 함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: AI 판단의 근거와 당시 사실을 남기는 기록이라 AI 활용 통제와 고객 정보 보존 기준에 닿음. 보존 기간과 열람 권한은 명세에 없음
      question: 판단 이력의 보존 기간과 열람 권한을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: 준법 검토 필요
      decided_reason: Ben 11-15 확인
    split:
    - step: 판단 이력 저장과 실행 결과 연결
      mode: 일반 애플리케이션
    - step: 놓친 제안과 검수 표본 확인
      mode: 사람
    outside_agent:
      reason: 공식 원장 기록
      basis: 판단과 결과의 이력은 상담 건 기록에 남고 여러 기능이 함께 읽는다.
- id: contact.retention
  information:
  - scope
  - availability
  - permission
  - appointment
  - prior-recommendation
  - premium-payment
  - policy-contract
  - service-event
  uses_outputs:
  - decision-scope
  - eligibility
  collaboration:
  - - work-priority-and-timing
    - retention-event
  outputs:
  - retention-candidate
  - decision-record
  cases:
  - premium-overdue
  - lapse-contact-restricted
  - paid-after-flag
  version: 1
  performer:
  - rule.retention-risk
  - agent.contact
  handoffs:
  - prompt
  models:
  - content.retention-risk
  change:
    current: 미납과 실효 예고는 회사가 문자나 우편으로 고객에게 직접 알리고, 콜센터나 수금 담당이 연락할 것으로 봄 (가설). 담당 설계사가 그 사실을 제때 아는지, 유지 관리 연락이 설계사의 일인지는 회사마다 다를 것으로 봄.
    difference: 수납, 계약 변경·유지, 보험계약 정보에서 미납이나 실효 위험이 확인된 담당 계약고객을 계약 유지 위험 기준표로 가려 유지 관리 목적의 접촉 대상으로 올린다. 다른 접촉과 함께 순서를 정하고 왜 지금인지(미납 회차, 실효 예정일)를 이유로 붙인다. 설계사가 수락·수정·보류한다.
    kpi_path:
    - - channel-productivity
      - policy-persistency
      - 미납·실효 위험 고객에게 제때 연락하면 실효가 줄어 유지율이 오른다.
    measure: 유지 관리 접촉 후보로 올린 계약 가운데 실효 전에 납입이 확인된 비율, 이미 해결된 건을 후보로 올린 비율. 유지율 지표는 지표 목록에 없어 확인 전
    needs:
      data:
      - 납입 회차와 미납 이력
      - 실효 예정일과 부활 가능 기간
      - 계약 상태와 계약 관계인
      - 회사가 이미 보낸 미납 안내의 이력
      control:
      - 수납·계약 관리 정보를 설계사의 접촉 근거로 쓰는 범위
      - 유지 관리 접촉에 추가 판매 권유를 섞지 않는 기준
      - 계약 유지 위험 기준표의 승인과 변경 절차
      habit:
      - 유지 관리 접촉의 결과(납입 약속, 해지 의사, 연락 안 됨)를 기록에 남긴다
    risks:
    - risk: 회사 안내, 콜센터, 설계사가 같은 고객에게 겹쳐 연락한다
      alternative: 회사가 이미 보낸 안내와 예정된 연락을 함께 보이고 겹치면 후보로 올리지 않거나 시점을 늦춘다
    - risk: 유지 관리 연락이 설계사의 일이 아닌 회사에서는 쓰이지 않는 기능이 된다
      alternative: 회사별 담당을 확인한 뒤 설계사의 일인 회사에만 켜고 아니면 정보 표시로만 둔다
    - risk: 납입 독촉처럼 느껴져 고객이 불쾌해한다
      alternative: 접촉 목적을 유지 방법 안내(납입 방법, 감액, 납입 유예)로 두고 접촉 준비 가이드가 안내 항목을 준비한다
  judgments:
    class:
      value: 기존 고도화
      basis: 미납 안내와 실효 예고는 있던 기능으로 보고, 이를 설계사의 오늘 할 일 안에서 이유가 붙은 접촉 대상으로 올리는 것이 달라짐. Ben이 기존 고도화 가설로 두기로 정함 (102 Ben 결정 1).
      confidence: 낮음
      confidence_note: 분류는 Ben이 가설로 정했고 유지 관리 접촉을 지금 누가 하는지 확인 전
      changes_if: 설계사에게 미납·실효 정보가 전혀 가지 않고 있으면 신규, 설계사의 일이 아니라고 확인되면 요건을 다시 봄 (Q-contact-11)
      impact: 보통
    kpi_path:
      policy-persistency:
        value: 근거 있음
        basis: 유지 관리 접촉은 유지율을 직접 겨냥합니다. 유지율 지표는 106에서 가설로 더했습니다(결정 3).
        confidence: 낮음
        confidence_note: 유지율 지표의 정의와 유지 관리 접촉을 누가 하는지가 확인 전
        changes_if: 유지 관리 접촉이 설계사 업무가 아니면 경로를 뺍니다 (Q-channel-productivity-01).
  questions:
  - id: Q-contact-11
    kind: 확인
    company: 회사별
    to: 현업
    text: 미납이나 실효 위험이 있는 계약고객에게 유지 관리 연락을 지금 누가 하는지(콜센터, 수금 담당, 담당 설계사), 설계사의 업무인지, 설계사가 그 사실을 언제 어떻게 아는지 알려 주세요.
    status: 열림
  - id: Q-contact-12
    kind: 확인
    company: 회사별
    to: IT
    text: 납입 회차, 미납, 실효 예정일 정보가 얼마나 자주 갱신되는지, 담당 설계사 기준으로 받아 올 수 있는지 알려 주세요.
    status: 열림
  - id: Q-contact-13
    kind: 논의
    company: 공통
    to: 준법
    text: 수납과 계약 관리 정보를 설계사의 유지 관리 접촉 근거로 쓰는 범위를 정해야 합니다.
    options:
    - 담당 설계사에게 미납 회차와 실효 예정일까지 보인다
    - 위험이 있다는 사실만 보이고 세부는 고객 확인 뒤에 보인다
    recommendation: 담당 설계사에게 미납 회차와 실효 예정일까지 보인다. 계약 유지 안내는 계약 관리 목적 안으로 보이며, 추가 판매 권유를 섞지 않는 기준을 함께 둔다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 미납 안내와 실효 예고를 설계사의 접촉 업무로 잇는 일로 봄 (102 Ben 결정 1의 기존 고도화 가설). 지금 누가 하는지 확인 전
      question: 설계사에게 미납·실효 정보가 가지 않고 있으면 새 기능 추가로 볼지 확인이 필요합니다 (Q-contact-11).
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 납입 회차, 미납, 실효 예정일은 정형 정보. 추론과 업무 흐름: 위험 대상은 기준표의 정해진 조건으로 가리고, 다른 접촉과의 조율과 이유 작성만 맥락 판단이 필요. 리스크와 안전: 같은 조건에 같은 판정이 나와야 설명 가능. 비용과
        성과: 담당 계약 전체를 훑어야 해 규칙이 저렴'
      question: 위험 조건이 계약 유지 위험 기준표로 정해지면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 낮음
      basis: 업무상 요구는 수납 결과와 실효 예고가 반영된 뒤 설계사가 하루 일을 시작할 때 후보가 있는 것. 정보가 갱신되는 주기는 확인 전
      question: 수납·실효 정보가 얼마나 자주 넘어오는지 확인이 필요합니다 (Q-contact-12).
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 수납과 계약 관리 정보에서 들어오고 결과는 접촉 우선순위와 방법 추천이 씀. 설계사는 오늘 할 일에서 봄
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 후보는 접촉 추천으로 올라가 설계사가 수락·수정·보류함. 고객에게 나가는 연락은 설계사가 정하고 실행 직전 공통 통제가 연락 요건을 다시 확인'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 수납·계약 관리 정보를 설계사의 접촉 근거로 쓰는 범위와 유지 관리 접촉에 판매 권유를 섞지 않는 기준의 검토가 필요해 보임
      question: 수납 정보의 이용 범위를 준법감시가 확인해 주세요 (Q-contact-13).
      decided: null
      decided_reason: null
    split:
    - step: 계약 유지 위험 기준표로 대상 가리기
      mode: 규칙
      human: 자동 실행
    - step: 다른 접촉과 조율해 접촉 목적과 이유 붙이기
      mode: LLM 판단
      human: 제안 후 승인
- id: contact.renewal
  information:
  - scope
  - availability
  - permission
  - appointment
  - prior-recommendation
  - policy-contract
  - renewal-maturity
  uses_outputs:
  - decision-scope
  - eligibility
  collaboration:
  - - work-priority-and-timing
    - policy-event
  outputs:
  - aftercare-candidate
  - decision-record
  cases:
  - renewal-due-soon
  - maturity-contact-restricted
  version: 1
  performer:
  - rule.policy-event
  - agent.contact
  handoffs:
  - prompt
  change:
    current: 갱신과 만기 안내는 회사가 안내문이나 문자로 고객에게 직접 보낼 것으로 봄 (가설). 담당 설계사가 그 일정을 제때 아는지, 안내 연락이 설계사의 일인지는 회사마다 다를 것으로 봄.
    difference: 갱신 예정일이나 만기일이 다가오는 담당 계약고객을 갱신·만기 안내 목적의 접촉 대상으로 올린다. 다른 접촉과 함께 순서를 정하고 왜 지금인지(갱신 예정일, 만기일, 갱신 뒤 보험료 변화)를 이유로 붙인다. 설계사가 수락·수정·보류한다.
    kpi_path:
    - - channel-productivity
      - policy-persistency
      - 갱신과 만기를 앞둔 고객에게 제때 안내하면 갱신 거절과 만기 뒤 이탈이 줄어 유지율이 오른다.
    measure: 갱신·만기 안내 접촉 후보로 올린 계약 가운데 갱신되거나 만기 뒤 다시 상담한 비율, 회사 안내와 겹친 비율. 재는 기준은 고객사 확인 전
    needs:
      data:
      - 갱신 예정일과 만기일
      - 갱신 뒤 보험료와 보장의 변화
      - 회사가 이미 보낸 갱신·만기 안내의 이력
      control:
      - 갱신·만기 안내 접촉에 추가 판매 권유를 섞는 범위
      - 만기 보험금 안내를 설계사가 해도 되는 범위
      habit:
      - 갱신·만기 안내 접촉의 결과(갱신 의사, 다시 상담, 연락 안 됨)를 기록에 남긴다
    risks:
    - risk: 회사 안내와 설계사 연락이 같은 고객에게 겹친다
      alternative: 회사가 이미 보낸 안내와 예정된 발송을 함께 보이고 겹치면 시점을 늦추거나 올리지 않는다
    - risk: 갱신·만기 안내가 설계사의 일이 아닌 회사에서는 쓰이지 않는다
      alternative: 회사별 담당을 확인한 뒤 설계사의 일인 회사에만 켠다
  judgments:
    class:
      value: 기존 고도화
      basis: 갱신과 만기 안내는 있던 일로 보고, 설계사의 오늘 할 일 안에 이유가 붙은 접촉 대상으로 올리는 것이 달라짐. 계약 유지 관리 접촉과 같은 가설로 둠 (Ben 2026-11-16 23:49 (123 결정 2)).
      confidence: 낮음
      confidence_note: 갱신·만기 안내를 지금 누가 하는지 확인 전
      changes_if: 설계사에게 갱신·만기 일정이 가지 않고 있으면 신규, 보유 계약 관리가 범위 밖이면 요건을 뺌 (Q-contact-14, Q-contact-19)
      impact: 큼
    kpi_path:
      policy-persistency:
        value: 근거 있음
        basis: 갱신과 만기 시점의 안내는 계약의 유지와 이어집니다. 유지율 지표는 106에서 가설로 더했습니다.
        confidence: 낮음
        confidence_note: 유지율 지표의 정의와 갱신·만기 안내의 담당이 확인 전
        changes_if: 갱신·만기 안내가 설계사 업무가 아니면 경로를 뺍니다 (Q-contact-14).
  questions:
  - id: Q-contact-14
    kind: 확인
    company: 회사별
    to: 현업
    text: 갱신이나 만기를 앞둔 계약고객에게 안내 연락을 지금 누가 하는지(회사 안내문, 콜센터, 담당 설계사), 설계사가 그 일정을 언제 어떻게 아는지 알려 주세요.
    status: 열림
  - id: Q-contact-15
    kind: 확인
    company: 회사별
    to: IT
    text: 갱신 예정일, 만기일, 갱신 뒤 보험료를 담당 설계사 기준으로 받아 올 수 있는지, 얼마나 앞서 알 수 있는지 알려 주세요.
    status: 열림
  - id: Q-contact-20
    kind: 확인
    company: 회사별
    to: 현업
    status: 열림
    text: 갱신·만기 안내의 효과를 13회차와 25회차 계약 유지율로 잴 수 있습니까? 갱신은 대개 3년 이상 주기이고 만기는 계약의 끝이어서 그 회차의 유지율에 잡히지 않습니다(127 검토). 갱신율이나 만기 뒤 재상담 비율처럼 따로 볼 지표가 있으면 알려 주세요.
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 갱신·만기 안내를 설계사의 접촉 업무로 잇는 일로 봄. 지금 누가 하는지 확인 전
      question: 설계사에게 갱신·만기 일정이 가지 않고 있으면 새 기능 추가로 볼지 확인이 필요합니다 (Q-contact-14).
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 갱신 예정일과 만기일은 정형 정보. 추론과 업무 흐름: 대상은 남은 기간의 정해진 조건으로 가리고, 다른 접촉과의 조율과 이유 작성만 맥락 판단이 필요. 리스크와 안전: 같은 조건에 같은 판정이 나와야 설명 가능. 비용과 성과: 담당
        계약 전체를 훑어야 해 규칙이 저렴'
      question: 며칠 앞서 올릴지의 기준이 정해지면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 낮음
      basis: 업무상 요구는 갱신 예정일이나 만기일까지 남은 기간이 기준에 닿을 때 설계사의 하루 일에 후보가 있는 것. 일정 정보가 넘어오는 주기는 확인 전
      question: 갱신·만기 일정이 얼마나 자주 넘어오는지 확인이 필요합니다 (Q-contact-15).
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 계약 정보에서 들어오고 결과는 접촉 우선순위와 방법 추천이 씀. 설계사는 오늘 할 일에서 봄
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 후보는 접촉 추천으로 올라가 설계사가 수락·수정·보류함. 고객에게 나가는 연락은 설계사가 정하고 실행 직전 공통 통제가 연락 요건을 다시 확인'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 갱신·만기 안내에 추가 판매 권유를 섞는 범위와 만기 보험금 안내의 범위는 검토가 필요해 보임
      question: 갱신·만기 안내 접촉에서 권유해도 되는 범위를 준법감시가 확인해 주세요.
      decided: null
      decided_reason: null
    split:
    - step: 갱신 예정일과 만기일의 기준으로 대상 가리기
      mode: 규칙
      human: 자동 실행
    - step: 다른 접촉과 조율해 접촉 목적과 이유 붙이기
      mode: LLM 판단
      human: 제안 후 승인
- id: contact.service-follow-up
  information:
  - scope
  - availability
  - permission
  - appointment
  - prior-recommendation
  - policy-contract
  - service-event
  - claim-event
  uses_outputs:
  - decision-scope
  - eligibility
  collaboration:
  - - work-priority-and-timing
    - policy-event
  outputs:
  - aftercare-candidate
  - decision-record
  cases:
  - surrender-requested
  - claim-paid-follow-up
  - complaint-open
  version: 1
  performer:
  - rule.policy-event
  - agent.contact
  handoffs:
  - prompt
  change:
    current: 해지 신청, 보험금 청구, 민원은 고객이 콜센터나 창구, 고객 포털로 접수하고 회사가 처리할 것으로 봄 (가설). 담당 설계사가 그 사실을 제때 아는지는 회사마다 다를 것으로 봄.
    difference: 담당 계약고객의 해지 신청, 보험금 청구의 처리 결과, 민원의 종결이 확인되면 후속 접촉 대상으로 올린다. 해지 신청에는 유지 상담을, 청구와 민원 뒤에는 안부와 보장 확인을 접촉 목적으로 붙이고 왜 지금인지(접수일, 처리 결과)를 이유로 적는다. 진행 중인 민원은
      올리지 않는다. 설계사가 수락·수정·보류한다.
    kpi_path:
    - - channel-productivity
      - policy-persistency
      - 해지를 신청한 고객과 청구·민원을 겪은 고객에게 제때 연락하면 해지가 줄어 유지율이 오른다.
    measure: 해지 신청 뒤 유지 상담 후보로 올린 계약 가운데 유지된 비율, 청구·민원 뒤 후속 접촉이 이뤄진 비율. 재는 기준은 고객사 확인 전
    needs:
      data:
      - 해지 신청의 접수일과 처리 상태
      - 보험금 청구의 접수와 지급 결과
      - 민원의 접수와 종결 여부
      - 콜센터나 창구가 이미 한 유지 상담의 이력
      control:
      - 해지를 신청한 고객에게 유지를 권하는 범위와 횟수
      - 진행 중인 민원 건의 접촉 제한
      - 청구와 민원 정보를 설계사의 접촉 근거로 쓰는 범위
      habit:
      - 후속 접촉의 결과(유지, 해지 확정, 추가 요청)를 기록에 남긴다
    risks:
    - risk: 해지를 정한 고객이 반복된 유지 권유를 압박으로 느낀다
      alternative: 유지 상담은 한 번만 후보로 올리고 고객이 거절하면 다시 올리지 않는다
    - risk: 민원이 진행 중인 고객에게 설계사가 연락해 민원이 커진다
      alternative: 민원이 종결되기 전에는 후보로 올리지 않고 종결 뒤에도 민원 담당의 의견이 있으면 따른다
    - risk: 콜센터의 해지 방어와 설계사 연락이 겹친다
      alternative: 이미 한 유지 상담의 이력을 함께 보이고 겹치면 올리지 않는다
  judgments:
    class:
      value: 신규
      basis: 해지 신청, 청구, 민원의 사건이 담당 설계사의 오늘 할 일로 오는 길은 지금 없다고 봄. 보유 계약 관리가 범위인지는 고객사에 묻는다 (Ben 2026-11-16 23:49 (123 결정 2)).
      confidence: 낮음
      confidence_note: 해지 방어와 청구·민원 후속을 지금 누가 하는지 확인 전
      changes_if: 콜센터나 설계사가 이미 하고 있으면 기존 고도화, 보유 계약 관리가 범위 밖이면 요건을 뺌 (Q-contact-16, Q-contact-19)
      impact: 큼
    kpi_path:
      policy-persistency:
        value: 근거 있음
        basis: 해지 신청 때의 유지 상담은 유지율을 직접 겨냥합니다. 청구와 민원 뒤의 접촉이 유지에 주는 영향은 가설입니다.
        confidence: 낮음
        confidence_note: 유지율 지표의 정의와 해지 방어의 담당이 확인 전
        changes_if: 해지 방어가 설계사 업무가 아니면 경로를 뺍니다 (Q-contact-16).
    front_door:
      value: 필요 없음
      criteria: []
      basis: 후속 접촉의 제안은 접촉 추천이 만든다. 새 기능은 그것을 고르기만 한다.
      confidence: 보통
      confidence_note: 123에서 더한 요건이라 흐름이 굳지 않음
      changes_if: 해지 신청을 지금 바로 알려야 한다고 정해지면 다음 행동 제안으로 올린다.
  questions:
  - id: Q-contact-16
    kind: 확인
    company: 회사별
    to: 현업
    text: 계약고객이 해지를 신청하거나 보험금을 청구하거나 민원을 냈을 때 담당 설계사가 그 사실을 아는지, 유지 상담과 후속 연락을 지금 누가 하는지 알려 주세요.
    status: 열림
  - id: Q-contact-17
    kind: 논의
    company: 공통
    to: 준법
    text: 해지를 신청한 고객과 청구·민원을 겪은 고객에게 설계사가 연락하는 범위를 정해야 합니다.
    options:
    - 해지 신청에는 유지 상담을 한 번 제안하고 민원은 종결 뒤에만 연락한다
    - 해지 신청과 민원 건은 설계사에게 알리기만 하고 연락은 회사 창구가 한다
    recommendation: 해지 신청에는 유지 상담을 한 번 제안하고 민원은 종결 뒤에만 연락한다. 고객이 거절하면 다시 올리지 않는 기준을 함께 둔다.
    status: 열림
  - id: Q-contact-18
    kind: 확인
    company: 회사별
    to: IT
    text: 해지 신청, 보험금 청구, 민원의 접수와 처리 결과를 담당 설계사 기준으로 받아 올 수 있는지, 민원 정보가 어느 시스템에 있는지 알려 주세요.
    status: 열림
  - id: Q-contact-21
    kind: 확인
    company: 공통
    to: 준법
    status: 열림
    text: 해지를 신청했지만 아직 처리 전인 고객에게 설계사가 유지 상담을 하는 흐름이 해지 처리 기한과 민원 기준에 걸리지 않는지 확인해야 합니다. 해지는 계약자의 권리이고 신청하면 지체 없이 처리해야 해서, 처리를 미루는 것으로 비치면 문제가 됩니다(127 검토). 걸린다면 해지 문의 단계의 신호로 옮깁니다.
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 해지 신청, 청구, 민원의 사건을 설계사의 접촉 업무로 잇는 길은 지금 없다고 봄. 고객사 확인 전
      question: 이 사건들이 설계사에게 이미 가고 있으면 기존 시스템 개선으로 볼지 확인이 필요합니다 (Q-contact-16).
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 접수와 처리 결과는 정형 사건. 추론과 업무 흐름: 올릴 사건과 올리지 않을 사건(진행 중인 민원)은 정해진 조건으로 가리고, 접촉 목적과 이유 작성만 맥락 판단이 필요. 리스크와 안전: 민원 건의 접촉 제한은 일관된 규칙이 유리. 비용과
        성과: 사건이 생길 때만 돌아 부담이 작음'
      question: 사건별로 올리는 조건이 정해지면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 낮음
      basis: 업무상 요구는 해지 신청이 접수되면 처리되기 전에 설계사가 아는 것. 사건이 넘어오는 속도는 확인 전
      question: 해지 신청과 청구·민원 사건이 얼마나 빨리 넘어오는지 확인이 필요합니다 (Q-contact-18).
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 계약 변경·유지와 청구 정보에서 들어오고 결과는 접촉 우선순위와 방법 추천이 씀. 설계사는 오늘 할 일에서 봄
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 후보는 접촉 추천으로 올라가 설계사가 수락·수정·보류함. 해지를 신청한 고객에게 하는 연락은 설계사가 정하고 실행 직전 공통 통제가 연락 요건을 다시 확인'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 해지를 신청한 고객에게 유지를 권하는 범위, 진행 중인 민원 건의 접촉 제한, 청구 정보의 이용 범위는 검토가 필요해 보임
      question: 유지 권유의 범위와 민원 건의 접촉 제한을 준법감시가 확인해 주세요 (Q-contact-17).
      decided: null
      decided_reason: null
    split:
    - step: 사건의 종류와 상태로 대상 가리기
      mode: 규칙
      human: 자동 실행
    - step: 다른 접촉과 조율해 접촉 목적과 이유 붙이기
      mode: LLM 판단
      human: 제안 후 승인
information:
  scope:
  - party
  assignment:
  - lead
  consultation:
  - case
  permission:
  - consent
  appointment:
  - activity
  journey:
  - journey-stage
  hold:
  - journey-hold
  availability:
  - advisor
  campaign:
  - campaign
  sales-goal:
  - org
  prospects:
  - lead
  preparation:
  - case
  preparation-material:
  - content
  design-version:
  - quote
  prior-recommendation:
  - recommendation-record
  outcome:
  - execution-outcome
  premium-payment:
  - billing
  policy-contract:
  - policy
  service-event:
  - service
  goal-progress:
  - advisor-goal
  profile-signal:
  - profile-signal
  renewal-maturity:
  - policy
  claim-event:
  - claim
outputs:
  decision-scope:
  - recommendation-record
  eligibility:
  - recommendation-record
  recommendation:
  - recommendation-record
  reassessment:
  - recommendation-record
  delivery:
  - recommendation-record
  decision-record:
  - recommendation-record
  retention-candidate:
  - recommendation-record
  aftercare-candidate:
  - recommendation-record
information_change:
  scope:
    current: 가망고객·계약고객 구분과 관계인 역할은 CRM과 계약 원장에 있을 것으로 봄 (가설)
  assignment:
    current: 담당 설계사와 배정 상태·일시는 CRM의 가망고객 관리에 있을 것으로 봄 (가설)
  consultation:
    current: 상담 내용은 활동 기록과 자유 메모에 있고 상담 건 단위로 묶이지 않을 것으로 봄 (가설)
    difference: 상담 목적, 고객 요청, 준비·검토 항목을 상담 건에 묶어 본다
  permission:
    current: 마케팅 동의와 수신 거부는 동의 관리 시스템에 있을 것으로 봄 (가설). 목적·채널별 구분은 회사마다 다를 것으로 봄
  appointment:
    current: 약속과 최근 접촉은 일정과 활동 기록에 있을 것으로 봄 (가설)
    difference: 변경·취소·이행 상태를 함께 본다
  journey:
    current: 진행 단계 코드는 CRM에 있을 것으로 봄 (가설)
    difference: 전환 시점과 계기를 이력으로 본다
  hold:
    current: 상담이 멈춘 이유는 자유 메모나 설계사 기억에 있을 것으로 봄 (가설)
    difference: 사유, 근거 구분, 재개 조건을 고객 상황·니즈 분석에서 받아 쓴다
  availability:
    current: 설계사 일정은 개인 달력이나 회사 일정 기능에 있을 것으로 봄 (가설)
  campaign:
    current: 캠페인 대상과 운영 기간은 캠페인 시스템에 있을 것으로 봄 (가설)
  sales-goal:
    current: 채널과 지점의 영업 목표는 영업 관리 시스템에 있을 것으로 봄 (가설)
  prospects:
    current: 가망고객 점수나 등급이 있을 것으로 봄 (가설)
    difference: 가능성과 함께 주요 근거와 산정 시점을 받는다
  preparation:
    current: 준비할 일은 설계사 머릿속에 있을 것으로 봄 (가설)
    difference: 준비 항목과 완료 상태를 접촉 준비 가이드에서 받는다
  preparation-material:
    current: 자료의 도착과 검토 상태는 설계사가 직접 확인할 것으로 봄 (가설)
    difference: 자료 종류, 도착 일시, 적용 버전을 재개 조건과 대조한다
  design-version:
    current: 설계안 버전은 가입설계 시스템에 있을 것으로 봄 (가설)
    difference: 수정안의 검토 가능 여부를 함께 받는다
  prior-recommendation:
    current: 시스템이 뽑은 목록은 남아도 추천 이유와 당시 근거는 남지 않을 것으로 봄 (가설)
    difference: 활성·보류·취소된 추천과 당시 근거, 제안한 시각과 방식을 남긴다
  outcome:
    current: 연락한 사실과 결과는 활동 기록에 있을 것으로 봄 (가설)
    difference: 수락·수정·보류, 실제 연락, 고객 반응을 원래 추천에 이어 본다
  premium-payment:
    current: 납입 회차와 미납은 수납 시스템에 있고 미납 안내는 회사가 고객에게 직접 보낼 것으로 봄 (가설)
    difference: 미납 회차와 납입 기한을 유지 관리 접촉의 근거로 쓴다
  policy-contract:
    current: 계약 상태와 계약 관계인은 계약 원장에 있을 것으로 봄 (가설)
  service-event:
    current: 실효 예고, 실효, 부활, 해지 같은 사건은 계약 관리 시스템에 있을 것으로 봄 (가설)
    difference: 실효 예정일과 부활 가능 기간을 유지 관리 접촉의 근거로 쓴다
  goal-progress:
    current: 설계사의 활동 목표와 진도는 영업 관리 시스템이나 지점 관리 자료에 있을 것으로 봄 (가설)
    difference: 본인이 확인한 목표 대비 진도와 부족한 활동 구간을 추천 이유에 덧붙인다 (후보 연결)
  profile-signal:
    current: 지금은 없는 정보로 봄 (가설)
    difference: 설계사 진단 모델이 낸 안내 선호와 보완 영역을 받아 덧붙이기와 보여 주는 방식에만 쓴다 (후보 연결)
  renewal-maturity:
    current: 갱신 예정일과 만기일은 계약 원장에 있을 것으로 봄 (가설)
  claim-event:
    current: 보험금 청구의 접수와 지급 결과는 보상 시스템에 있을 것으로 봄 (가설). 민원 정보는 데이터 정의에 엔티티가 없음
judgments:
  information:
    scope:
      value: 기존 유지
      basis: 고객과 계약 관계인 구분은 CRM과 계약 원장의 기본 정보임.
      confidence: 보통
      confidence_note: 회사별 보유 수준은 확인 전
      changes_if: 가망고객 정보가 CRM에 없으면 기존 고도화
    assignment:
      value: 기존 유지
      basis: 담당과 배정은 가망고객 관리의 기본 정보임.
      confidence: 보통
      confidence_note: 회사별 가망고객 관리 수준은 확인 전
      changes_if: 배정 이력이 남지 않으면 기존 고도화 (Q-contact-01)
    consultation:
      value: 기존 고도화
      basis: 상담 메모는 있던 정보이고 상담 건 단위로 묶어 목적과 요청을 항목으로 보는 것이 달라짐.
      confidence: 낮음
      confidence_note: 상담 건 단위의 유무를 모름
      changes_if: CRM이 이미 상담 건 단위로 관리하면 기존 유지 (Q-contact-01)
    permission:
      value: 기존 유지
      basis: 동의와 연락 제한은 동의 관리의 공식 정보임.
      confidence: 보통
      confidence_note: 목적·채널별 구분이 확인 전
      changes_if: 목적·채널별로 나눠 관리하지 않으면 기존 고도화 (Q-contact-02)
    appointment:
      value: 기존 고도화
      basis: 약속과 접촉 기록은 있던 정보이고 변경·취소·이행 상태를 이어 보는 것이 달라짐.
      confidence: 보통
      confidence_note: 약속의 등록 수준이 확인 전
      changes_if: 약속 변경 이력이 이미 남고 있으면 기존 유지
    journey:
      value: 기존 고도화
      basis: 단계 코드는 있던 정보이고 전환 시점과 계기를 이력으로 보는 것이 달라짐.
      confidence: 보통
      confidence_note: 단계 이력의 보존 여부가 확인 전
      changes_if: 단계 변경 이력이 이미 남고 있으면 기존 유지
    hold:
      value: 신규
      basis: 사유와 근거 구분, 재개 조건을 가진 기록은 지금 없다고 봄.
      confidence: 보통
      confidence_note: CRM의 보류 사유 칸이 확인 전
      changes_if: 보류 사유 코드가 입력되고 있으면 기존 고도화
    availability:
      value: 기존 유지
      basis: 설계사 일정과 담당 범위는 있던 정보로 봄.
      confidence: 보통
      confidence_note: 일정이 회사 시스템에 있는지 확인 전
      changes_if: 일정이 개인 달력에만 있으면 기존 고도화
    campaign:
      value: 기존 유지
      basis: 캠페인 대상과 운영 기간은 캠페인 시스템의 기본 정보임.
      confidence: 보통
      confidence_note: 후보별 유효기간의 관리가 확인 전
      changes_if: 후보별 유효기간이 없으면 기존 고도화
    sales-goal:
      value: 기존 유지
      basis: 채널과 지점의 영업 목표는 영업 관리의 기본 정보임.
      confidence: 보통
      confidence_note: 목표의 적용 기간과 승인 상태가 확인 전
      changes_if: 목표가 문서로만 있으면 기존 고도화
    prospects:
      value: 기존 고도화
      basis: 규칙 기반 점수는 있던 것으로 보고 근거와 산정 시점을 함께 받는 것이 달라짐.
      confidence: 낮음
      confidence_note: 가망고객 점수의 보유가 확인 전
      changes_if: 점수가 없으면 신규
    preparation:
      value: 신규
      basis: 건별 준비 항목과 완료 상태는 접촉 준비 가이드가 새로 내는 정보임.
      confidence: 보통
      confidence_note: 기존 준비 점검표의 보유가 확인 전
      changes_if: 준비 점검표가 건별로 남고 있으면 기존 고도화
    preparation-material:
      value: 기존 고도화
      basis: 자료와 버전은 있던 정보이고 도착과 검토 상태를 재개 조건과 대조하는 것이 달라짐.
      confidence: 낮음
      confidence_note: 자료 도착을 시스템이 아는지 모름
      changes_if: 자료 도착 기록이 없으면 신규
    design-version:
      value: 기존 고도화
      basis: 설계안 버전은 있던 정보이고 검토 가능 여부를 함께 받는 것이 달라짐.
      confidence: 보통
      confidence_note: 가입설계 시스템이 상태를 넘겨줄 길이 확인 전
      changes_if: 검토 상태가 이미 제공되면 기존 유지
    prior-recommendation:
      value: 신규
      basis: 추천 이유와 당시 근거를 남기는 기록은 Operational Intelligence에 새로 쌓는 정보임 (데이터 정의).
      confidence: 보통
      confidence_note: 활동 기록에 무엇이 남는지 확인 전
      changes_if: 추천 이유까지 남기는 기록이 있으면 기존 고도화 (Q-contact-09)
    outcome:
      value: 기존 고도화
      basis: 연락 결과는 활동 기록에 있던 정보이고 원래 추천과 이어 수락·실행·반응을 가르는 것이 달라짐.
      confidence: 보통
      confidence_note: 활동 기록의 항목이 확인 전
      changes_if: 활동 기록이 거의 남지 않으면 신규 (Q-contact-09)
    premium-payment:
      value: 기존 고도화
      basis: 납입과 미납은 수납 시스템의 공식 정보이고 설계사의 접촉 근거로 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 설계사에게 지금 보이는지 확인 전
      changes_if: 설계사가 담당 계약의 미납을 이미 보고 있으면 기존 유지 (Q-contact-11)
    policy-contract:
      value: 기존 유지
      basis: 계약 상태와 관계인은 계약 원장의 공식 정보임.
      confidence: 보통
      confidence_note: 담당 설계사 기준 조회가 확인 전
      changes_if: 담당 기준으로 받아 올 수 없으면 기존 고도화 (Q-contact-12)
    service-event:
      value: 기존 고도화
      basis: 실효와 부활은 계약 관리의 공식 정보이고 설계사의 접촉 근거로 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 실효 예고가 설계사에게 가는지 확인 전
      changes_if: 실효 예고가 이미 설계사에게 가고 있으면 기존 유지 (Q-contact-11)
    goal-progress:
      value: 기존 고도화
      basis: 활동 목표와 실적 집계는 있던 것으로 보고 본인이 확인한 목표의 진도를 추천 이유에 덧붙이는 것이 달라짐.
      confidence: 낮음
      confidence_note: 고객사의 목표 부여 방식이 확인 전 (102 설계 부록 4)
      changes_if: 설계사별 활동 목표가 없으면 신규
    profile-signal:
      value: 신규
      basis: 프로필 신호는 설계사 진단 모델이 새로 내는 정보임 (데이터 정의의 프로필 신호).
      confidence: 보통
      confidence_note: 모델은 원본에 있으나 접촉 추천으로 잇는 연결은 후보
      changes_if: 후보 연결 profileSignal을 확정하지 않으면 이 항목을 뺌
    renewal-maturity:
      value: 기존 유지
      basis: 갱신 예정일과 만기일은 계약의 기본 정보임.
      confidence: 보통
      confidence_note: 담당 설계사 기준으로 미리 받아 올 수 있는지 확인 전
      changes_if: 설계사 화면에 오지 않고 있으면 기존 고도화 (Q-contact-15)
    claim-event:
      value: 기존 고도화
      basis: 청구 정보는 있던 정보이고 설계사의 접촉 근거로 잇는 것이 달라짐.
      confidence: 낮음
      confidence_note: 청구와 민원 정보를 설계사에게 보여도 되는지 확인 전
      changes_if: 설계사에게 보이지 못하면 이 항목과 요건을 다시 봄 (Q-contact-17, Q-contact-18)
  implementation:
    value: 에이전트
    basis:
      데이터와 맥락: 체류 이유, 고객 진술, 약속, 캠페인 목적, 설계사 일정과 목표를 함께 읽는다 (요건 prioritize).
      추론과 업무 흐름: 바뀐 사실에 따라 다시 볼 판단을 스스로 고르고, 지금 알릴지 기다릴지를 상황마다 정한다 (요건 replan, notify-advisor).
      리스크와 안전: 설계사가 수락·수정·보류하고 실제 연락은 사람이 한다. 연락 가능 여부는 규칙이 판정한다 (요건 eligibility).
      비용과 성과: 약속과 캠페인이 겹칠 때처럼 조합이 많아 고정 규칙으로 다 적기 어렵다. 규칙 대비 효과의 기준선은 아직 없다.
    confidence: 보통
    confidence_note: Ben이 요건 셋의 값을 정했지만 고정 규칙과 견준 비용 기준선이 없음
    changes_if: 우선순위와 알림 시점이 정해진 규칙표로 충분하다고 확인되면 LLM을 쓰는 워크플로로 낮춘다.
    impact: 큼
    decided: null
    decided_reason: null
correction:
- wrong: 내 고객에 대한 추천의 이유나 시점
  who: 담당 설계사
  how: 그 자리에서 고치거나 미루고 이유를 남긴다. 상담·활동 기록이 그 평가와 실제 결과를 넘겨 다음 제안 조건에 반영된다.
- wrong: 연락 요건 판정
  who: 담당 설계사와 연락 통제 담당(후보)
  how: 설계사가 '확인 필요'로 표시하면 동의 원천을 다시 확인한다. 실행 직전 공통 통제가 연락 요건을 다시 확인해 잘못된 연락을 막는다.
- wrong: 우선순위 기준과 제안 시점 기준
  who: 영업채널 추천 운영 담당(후보)
  how: 에이전트 판단 표본 검수표로 주마다 표본과 놓친 제안을 검수한다. 기준을 벗어나면 원인, 수정 담당, 재검증 시점을 남긴다.
- wrong: 유지 관리 접촉 대상(이미 납입했는데 미납으로 올라옴)
  who: 담당 설계사와 수납 담당 부서(확인 전)
  how: 설계사가 '이미 해결됨'으로 표시하면 후보를 내리고 수납 원천을 다시 확인한다.
- wrong: 덧붙은 목표 진도나 프로필 신호
  who: 설계사 본인
  how: 본인 목표를 고치고 안내 설정을 바꾼다. 진단 결과에 대한 이의는 설계사 진단·평가의 본인 열람과 이의 절차로 낸다.
cases:
- narrow-scope
- ambiguous-case
- repeated-login
- withdrawal
- missing-consent
- case-ranking
- no-prediction
- appointment-change
- combined-change
- wrong-document
- late-event
- client-correction
- urgent-preparation
- high-priority-later
- requested-now
- missed-proposal
- outcome-review
- goal-gap
- premium-overdue
- lapse-contact-restricted
- paid-after-flag
- renewal-due-soon
- maturity-contact-restricted
- surrender-requested
- claim-paid-follow-up
- complaint-open
questions:
- id: Q-contact-19
  kind: 논의
  company: 공통
  to: 경영진
  text: 보유 계약 관리(갱신·만기 안내, 보장 점검, 해지 방어, 청구·민원 후속)를 Day1 범위에 넣습니까? 지금 기획은 설계사의 신계약 영업 중심이라 계약 이후 고객 관리는 접촉 추천과 고객 상황·니즈 분석의 요건 몇 개로만 다룹니다. 그런데 유지율을 전략 지표로 두고 있고 설계사
    진단에서도 계약 후 관리가 보완 영역으로 나와, 범위에 넣는다면 독립 기능(보유 계약 관리)으로 세우고 기존 보유계약·콜센터·고객 포털과의 경계를 정해야 하기 때문에 묻습니다. 같은 질문을 현업에도 묻습니다 (Q-needs-11).
  options:
  - 범위 밖
  - 지금처럼 기존 기능 안에서
  - 독립 기능으로
  recommendation: 확인 전까지 기존 기능 안에서 다루고, 범위에 넣는다면 독립 기능으로 세운다.
  status: 열림
```

#diagnose 설계사 진단·평가 기능 명세 (업무 그룹: 설계사·지점 역량 분석)

```yaml
okf_version: '0.3'
type: Functional Specification
id: diagnose
title: 설계사 진단·평가 기능 명세
status: draft
version: 7
updated: '2026-11-16'
work_group: capability-analysis
model: model.advisor-profile
principles:
- adaptive-advisor-support
- decision-reasons-and-outcomes
permissions:
- PRM-C09
- PRM-C11
- PRM-C12
- PRM-P011
- PRM-P028
- PRM-P029
- PRM-P030
- PRM-P050
- PRM-P075
- PRM-P076
- PRM-P079
- PRM-P082
- PRM-P083
- PRM-A013
- PRM-A033
- PRM-A100
- PRM-A101
- PRM-A102
- PRM-A103
- PRM-A104
- PRM-A105
- PRM-A106
- PRM-A107
- PRM-A108
- PRM-A109
- PRM-A110
- PRM-A111
- PRM-A112
- PRM-A113
- PRM-A114
- PRM-A115
- PRM-A116
- PRM-A117
- PRM-A130
- PRM-A143
- PRM-D012
- PRM-D013
- PRM-D014
- PRM-D016
- PRM-D049
- PRM-D050
requirements:
- id: diagnose.initial-kit
  information:
  - advisor-info
  - org-info
  - prior-assessment
  collaboration:
  - - coaching-and-capability-change
    - company-rollup
  outputs:
  - kit
  cases:
  - first-kit-gaps
  - short-history
  version: 1
  performer: app.education-system
  handoffs: []
  models:
  - model.advisor-profile
  change:
    current: 설계사 진단을 처음 시작할 때 어떤 데이터를 어디서 얻을지는 교육 담당과 IT 담당이 그때그때 정리할 것으로 봄 (가설). 진단 모델의 입력 항목에 맞춘 준비 목록은 없다.
    difference: 판정 모델의 입력 항목마다 얻는 길과 가용성을 따라 시스템에서 소급해 뽑을 것, 진단 때 받을 것, 고객사가 준비할 것을 나눈 목록을 만든다.
    measure: 최초 진단에서 준비물 목록에 없던 항목 때문에 다시 요청한 건수.
    needs:
      data:
      - 판정 모델 입력 항목의 얻는 길과 가용성
      - 대상 설계사와 소속
      - 기존 역량 평가 기록
      control: []
      habit: []
    risks:
    - risk: '''있음''으로 본 항목이 실제로는 설계사 단위로 뽑히지 않음'
      alternative: 목록을 만들 때 시스템 담당이 항목마다 추출 가능 여부를 확인하고 안 되면 고객사 준비 항목으로 옮김
  judgments:
    class:
      value: 신규
      basis: 진단 모델의 첫 단계라 지금 없는 일 (판정 모델 diagnosis_cycle.initial). 준비 작업이어서 지표에는 기술적으로 가능하나 기여 근거 약함.
      confidence: 보통
      confidence_note: 고객사가 진단을 준비하는 방식이 확인 전
      changes_if: 고객사가 최초 진단을 프로젝트 준비 작업으로만 다루기로 하면 요건에서 뺌 (Q-diagnose-01)
      impact: 작음
    no_kpi:
      value: 잇지 않음
      basis: 최초 진단의 준비물을 만드는 일이라 한 번 하고 끝난다. 지표 문서에 준비의 품질을 재는 지표가 없다.
      confidence: 보통
      confidence_note: 요건의 재는 법(다시 요청한 건수)을 지표로 둘지 정하지 않음
      changes_if: 최초 진단을 여러 차례 나눠 하게 되어 준비 품질을 재야 하면 지표 후보로 올린다.
  questions:
  - id: Q-diagnose-01
    kind: 확인
    company: 회사별
    to: IT
    text: 판정 모델이 '있음'으로 본 항목(월평균 APE, 가동월, 유지율, 교육·훈련 점수 등)을 설계사 단위로 12개월 소급해 뽑을 수 있습니까?
    status: 열림
  - id: Q-diagnose-13
    kind: 확인
    company: 공통
    to: 현업
    text: 최초 진단에서 준비물 목록에 없던 항목 때문에 다시 요청한 건수를 지표로 둘지 정해야 합니다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: Project W에서 새로 만드는 진단 모델의 첫 단계 (판정 모델 diagnosis_cycle.initial)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 높음
      basis: '적합성 평가. 데이터와 맥락: 판정 모델 inputs의 얻는 길·가용성을 그대로 모으는 정형 작업. 추론과 업무 흐름: 고정 경로. 리스크와 안전: 목록을 사람이 보고 준비함. 비용과 성과: 에이전트가 필요 없음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: 고객사가 최초 진단을 시작하기로 하면 대상 설계사 집단 전체에 한 번에 만든다 (4절 첫 행)
      question: 최초 진단 대상을 한 번에 정하는지, 지점별로 나눠 시작하는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 교육 운영 담당자가 준비물 목록을 보고 고객사 준비를 챙김 (2절)
      question: 준비물 목록을 받는 쪽이 교육 운영인지 IT·데이터 담당인지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 목록은 준비를 돕는 자료이고, 무엇을 언제 준비할지는 사람이 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 높음
      basis: 준비물 목록 자체는 개인 데이터를 담지 않음. 추출 작업의 통제는 각 데이터의 기존 기준을 따름
      question: null
      decided: null
      decided_reason: null
- id: diagnose.direct-collection
  information:
  - advisor-info
  - consent-state
  collaboration:
  - - diagnosis-to-coaching
    - primary
  outputs:
  - responses
  - observations
  - roleplays
  cases:
  - consent-missing
  - short-history
  version: 1
  performer:
  - app.education-system
  - 사람
  handoffs:
  - practice
  models:
  - model.advisor-profile
  - model.coaching-roleplay
  change:
    current: 지식 시험과 교육 평가는 교육 시스템으로, 코치 관찰과 롤플레이 평가는 종이 평가표나 말로 하고 있을 것으로 봄 (가설). 성향 검사는 하지 않을 것으로 봄.
    difference: 성향, 자기 진단, 코치 관찰, 롤플레이, 지식 확인을 한 진단 기록으로 받고 문항과 채점 기준의 판본을 남긴다. 성향은 동의한 경우에만 받는다. AI 코칭·셀프 트레이닝이 같은 기준으로 채점한 연습·롤플레이 결과를 롤플레이 근거로 받는다 (후보 연결 practice).
    kpi_path:
    - - skill-growth
      - diagnosis-agreement
      - 코치 관찰과 롤플레이가 같은 평가표와 판본으로 남아 진단과 현업 평가를 대조하는 근거가 된다.
    measure: 진단 응답과 관찰 가운데 문항과 채점 기준의 판본이 함께 남은 비율, 정기 진단에서 설계사 한 명이 다시 받은 항목 수.
    needs:
      data:
      - 문항과 채점 기준의 판본
      - 성향 응답 동의
      - 연습·롤플레이 결과와 그 판본
      control:
      - 성향 원점수는 본인만 봄 (APU-03) (PRM-C09)
      - 성향과 스타일을 평가에 쓰지 않음 (APU-02)
      habit:
      - 코치가 관찰 평가를 정해진 평가표로 입력함
    risks:
    - risk: 진단 항목이 많아 설계사와 코치의 부담이 큼
      alternative: 정기 진단에서는 근거가 부족한 영역만 다시 받음 (diagnose.next-collection)
    - risk: 연습 결과와 진단용 롤플레이의 조건이 달라 같은 근거로 쓰기 어려움
      alternative: 시나리오와 채점 기준의 판본이 같은 회차만 받음
  judgments:
    class:
      value: 기존 고도화
      basis: 지식 시험과 교육 평가 입력은 교육 시스템에 있을 것으로 봄. 코치 관찰, 롤플레이, 성향을 판본과 함께 한 기록으로 받는 방식이 더해짐.
      confidence: 낮음
      confidence_note: 교육 시스템의 평가 입력 범위가 확인 전
      changes_if: 코치 관찰과 롤플레이 입력이 시스템에 전혀 없으면 신규 (Q-diagnose-02)
      impact: 보통
    kpi_path:
      diagnosis-agreement:
        value: 근거 있음
        basis: 지표 설명이 실제 수행을 공통 평가표로 채점하고 다른 평가자가 표본을 검토한다고 적음 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 공통 평가표가 아직 없음
        changes_if: 코치 관찰을 평가표 없이 받으면 기여 근거 약함
  questions:
  - id: Q-diagnose-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 교육 시스템이 지금 어떤 평가를 받습니까(지식 시험, 자기 진단, 코치 관찰, 롤플레이 평가표)? 종이나 말로만 하는 평가는 무엇입니까?
    status: 열림
  - id: Q-diagnose-03
    kind: 논의
    company: 공통
    to: 현업
    text: 성향 검사를 할지, 한다면 문항 출처를 무엇으로 할지 정해야 합니다 (판정 모델의 '고객사가 정할 것').
    options:
    - 하지 않음
    - 동의한 설계사만 받고 IPIP 번안을 씀
    - 동의한 설계사만 받고 BFI-2 라이선스를 씀
    recommendation: 동의한 설계사만 받는 쪽. 문항 출처는 한국어 타당화를 확인한 뒤 정한다. 성향이 없어도 안내 선호는 경력 단계 기본값으로 정해진다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 성향·자기 진단·코치 관찰·롤플레이·지식 확인은 모두 새로 수집하는 항목 (판정 모델 inputs의 availability 새로 수집)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 문항 응답은 정형. 추론과 업무 흐름: 정해진 순서. 리스크와 안전: 성향은 동의와 원점수 열람 제한이 핵심이라 일관된 처리가 필요 (통제 기준 APU-03). 코치 관찰과 롤플레이 채점은 사람이 함. 롤플레이 채점을 AI가 보조할지는
        정하지 않음 비용과 성과: 진단 때만 쓰는 문항 수집이라 처리량이 작고 정형 저장으로 충분함.'
      question: 롤플레이 채점을 AI가 보조하게 할지 정하면 확정할 수 있습니다. 보조하면 채점 단계는 에이전트 후보가 됩니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 응답하거나 코치가 관찰 결과를 입력할 때 바로 저장 (4절 둘째 행)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 높음
      basis: 설계사와 코치가 진단 화면에서 응답·입력함
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 받은 응답을 그대로 저장할 뿐 판단하지 않음. 다만 성향 응답은 동의를 먼저 확인해야 함 (APU-03)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 높음
      basis: 성향 수집. 통제 기준 APU-02(평가 사용 금지)·APU-03(동의와 본인 열람)의 대상
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 응답·관찰 받기와 문항 판본 기록
      mode: 일반 애플리케이션
    - step: 코치 관찰과 롤플레이 채점
      mode: 사람
- id: diagnose.data-refresh
  information:
  - policy-results
  - application-records
  - service-records
  - activity-log
  - case-records
  - lead-records
  - quote-records
  - training
  collaboration:
  - - coaching-and-capability-change
    - observed-practice
  outputs:
  - measures
  cases:
  - origin-company-gap
  - short-history
  version: 1
  performer: app.education-system
  handoffs:
  - review
  models:
  - model.advisor-profile
  change:
    current: 실적, 유지율, 청약 철회, 교육 점수는 영업 관리와 교육 시스템이 설계사 단위로 집계하고 있을 것으로 봄 (가설). 약속 이행률과 소개 계약 비중처럼 추출이 필요한 항목은 없을 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 설계사 단위의 실적과 활동 집계는 영업 관리 시스템의 기본 기능으로 봄. 해석 없이 정해진 계산으로 모음.
      confidence: 보통
      confidence_note: 추출이 필요한 항목과 출신 회사 보정의 범위가 확인 전
      changes_if: 설계사 단위 집계가 없거나 추출이 필요한 항목이 많으면 기존 고도화 (Q-diagnose-04)
      impact: 보통
  questions:
  - id: Q-diagnose-04
    kind: 확인
    company: 회사별
    to: IT
    text: 실적, 유지율, 활동, 교육 점수가 설계사 단위로 어느 시스템에 있고 월마다 받을 수 있습니까? 약속 이행률, 소개 계약 비중, 계약당 면담 횟수를 뽑을 수 있습니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: '설계사 단위 집계는 있던 기능이고 약속 이행률처럼 새로 뽑아야 하는 항목이 더해져 기능을 넓힘(106 결정 4). 이전 근거(새 기능 추가로 매겼을 때): 진단 지표를 설계사 단위로 모으는 기능. 기존 교육 시스템이 일부 지표(교육·훈련 점수)를 이미 모으고 있을
        수 있음'
      question: 기존 교육 시스템이 실적·활동 지표를 설계사 단위로 모으고 있는지 확인하면 기존 시스템 개선과 새 기능 추가 중에서 정할 수 있습니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 높음
      basis: '적합성 평가. 데이터와 맥락: 정형 지표 집계. 추론과 업무 흐름: 고정 계산. 리스크와 안전: 출신 회사 기록 기준 보정은 정해진 방식이어야 함. 비용과 성과: 에이전트가 필요 없음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 높음
      basis: 성과 위치·스타일 위치·근거 충분도는 월 갱신 (판정 모델 outputs의 cadence)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 계약·청약·활동·교육 시스템에서 데이터를 받아 판정 모델 입력으로 넘김
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 높음
      basis: '리스크와 안전: 집계는 판단을 하지 않고, 결과는 신호를 만들 때 근거와 함께 남김'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사 개인 실적을 진단 목적으로 새로 묶음. 새 목적의 개인정보 이용인지 확인 전
      question: 설계사 실적·활동 데이터를 진단 목적으로 쓰는 것을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: diagnose.quality-grade
  information:
  - sample-review
  - service-records
  - activity-log
  - policy-results
  collaboration:
  - - diagnosis-to-coaching
    - primary
  outputs:
  - grade
  cases:
  - serious-violation
  - grade-table-missing
  version: 1
  performer:
  - agent.diagnose
  - 사람
  - rule.quality-grade
  handoffs:
  - review
  models:
  - model.advisor-profile
  change:
    current: 완전판매 모니터링과 불완전판매·민원 집계는 지금도 하고 있을 것으로 봄 (가설). 녹취는 일부만 사람이 듣고, 설계사별 분기 질 등급은 없을 것으로 봄.
    difference: 녹취 분석으로 전수를 먼저 거르고 걸린 건만 사람이 확인해 위반을 판정한다. 분기마다 위반 건수와 등급으로 질 등급을 매기고, 열린 질 경고를 첫 화면과 지점장 코칭 의제에 넘긴다.
    kpi_path:
    - - advisor-capability
      - diagnosis-review-agreement
      - 걸린 건의 위반 판정을 두 사람이 따로 해 대조하면 판정의 일관성이 드러난다.
    measure: 같은 건을 두 사람이 따로 판정했을 때의 일치율, 1차 거르기에 걸리지 않은 건의 표본에서 위반이 나온 비율.
    needs:
      data:
      - 판매 후 표본 점검 결과
      - 완전판매 모니터링 결과
      - 녹취 전사
      - 유지율·불완전판매·민원·청약 철회
      control:
      - 위반 판정은 사람이 함
      - 질 등급의 평가·수수료 연계 금지와 보상 연계 보류 (APU-01)
      - 점검 주체의 독립성
      habit:
      - 점검자가 걸린 건을 확인하고 판정 사유를 남김
    risks:
    - risk: 1차 거르기가 위반을 놓침
      alternative: 걸리지 않은 건도 표본을 뽑아 사람이 확인함
    - risk: 질 등급이 사실상 평가로 쓰임
      alternative: 쓰는 곳을 코칭과 첫 화면으로 묶고 보상 연계는 고객사 결정 전까지 보류함
  judgments:
    class:
      value: 기존 고도화
      basis: 완전판매 모니터링과 불완전판매 집계는 있을 것으로 봄. 녹취 전수 1차 거르기와 분기 질 등급이 더해짐.
      confidence: 보통
      confidence_note: 점검 주체와 지금의 모니터링 범위가 확인 전
      changes_if: 판매 후 점검이 지금 전혀 없으면 신규 (Q-diagnose-05)
      impact: 큼
    kpi_path:
      diagnosis-review-agreement:
        value: 근거 있음
        basis: 기존 요건의 연결 지표. 판정 모델 validation이 질 판정 일치를 후보 검증으로 둠.
        confidence: 보통
        confidence_note: 등급표와 점검 주체가 후보
        changes_if: 점검을 한 사람만 맡으면 측정할 수 없음
  questions:
  - id: Q-diagnose-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 완전판매 모니터링과 판매 후 점검을 지금 누가 어떤 범위로 합니까? 결과는 어디에 남습니까?
    status: 열림
  - id: Q-diagnose-06
    kind: 논의
    company: 공통
    to: 경영진
    text: 질 등급을 보상에 연결할지 정해야 합니다 (판정 모델의 '고객사가 정할 것').
    options:
    - 코칭과 첫 화면에만 씀
    - 보상에 연결함
    recommendation: 코칭과 첫 화면에만 씀. 보상에 연결하면 준법 검토와 고영향 AI 해당 여부 확인이 필요하다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 판매 후 표본 점검은 새로 수집. 완전판매 모니터링 결과는 지금 어디에 남는지 확인 전 (판정 모델 inputs)
      question: 완전판매 모니터링 조직이 이미 표본 점검을 하고 있으면 기존 업무 개선이 됩니다. 점검 주체가 정해지면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 분기 등급은 위반 건수와 등급으로 매기는 정해진 계산이라 규칙. 녹취 1차 거르기는 비정형 해석이라 에이전트, 걸린 건의 위반 판정은 사람 (설계 2-2). 등급표가 후보이고 점검 주체가 확인 전이라 높음으로 두지 않음 데이터와 맥락: 분기 등급의 입력은
        점검이 끝난 위반 건수와 등급이라 정형. 추론과 업무 흐름: 등급표에 따라 매기는 고정 경로이고 녹취 거르기와 위반 판정은 단계로 나눔. 리스크와 안전: 같은 위반에 같은 등급이 나와야 하고 위반 판정은 사람이 함. 비용과 성과: 분기 단위 계산이라 비용이 작음.'
      question: 등급표(위반 건수·등급별 A–E 기준)를 고객사가 정하면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 등급은 분기마다 매김. 질 경고는 점검 결과가 들어올 때마다 열림
      question: 분기 마감 뒤 언제 등급을 확정하는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 점검 결과와 녹취 분석 결과가 들어오고, 등급은 프로필 신호로 넘어감
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 위반 판정은 사람이 하고, 녹취 분석은 확인할 건을 고르는 데만 씀 (설계 2-2). 설계사에게 불이익이 갈 수 있는 판정이라 사람 결정이 필요'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: '질 등급. 통제 기준 APU-01: 평가·수수료 연계 금지, 보상 연계는 보류. 보상에 잇기로 하면 고영향 AI 해당 여부 확인이 필요 (판정 모델 decisions_pending reward-link)'
      question: 질 등급을 보상에 연결하기로 하면 고영향 AI 해당으로 올려야 합니다. 고객사 결정 전까지 준법 검토 필요로 둘지 정해 주세요.
      decided: null
      decided_reason: null
    split:
    - step: 녹취로 전수 1차 거르기
      mode: LLM 판단
    - step: 걸린 건 확인과 위반 판정
      mode: 사람
    - step: 분기 등급 계산
      mode: 규칙
- id: diagnose.behavior-evidence
  information:
  - activity-log
  - case-records
  - prior-assessment
  collaboration:
  - - coaching-and-capability-change
    - observed-practice
  - - diagnosis-to-coaching
    - primary
  outputs:
  - evidence
  cases:
  - masked-recording
  - short-history
  version: 1
  performer:
  - agent.diagnose
  - agent.record
  handoffs:
  - review
  models:
  - model.advisor-profile
  change:
    current: 코치나 지점장이 동행하거나 녹취 일부를 들어 상담 행동을 볼 것으로 봄 (가설). 영역별 근거 구간은 남지 않을 것으로 봄.
    difference: 녹취 전사와 메모에서 역량 영역의 행동지표에 해당하는 구간을 찾아 영역에 잇고 근거 충분도를 낸다. 근거가 쌓이면 진단 때 직접 받는 항목이 줄어든다.
    kpi_path:
    - - skill-growth
      - diagnosis-agreement
      - 개선 과제마다 근거 구간이 붙어 현업 평가와 대조되는 진단이 늘어난다.
    measure: 검수한 근거 구간 가운데 행동지표에 맞게 이어진 비율, 근거 충분도가 충분으로 나온 영역의 비율.
    needs:
      data:
      - 녹취 전사와 메모
      - 역량 영역의 행동지표
      - 상담 건
      control:
      - 녹취의 진단 목적 이용에 대한 고지와 동의 확인
      - 근거 구간과 판본 기록 (APU-09)
      habit:
      - 설계사가 상담 메모를 남김
    risks:
    - risk: 녹취 보유가 적어 근거 충분도가 낮게 나옴
      alternative: 부족하다고 표시하고 코치 관찰과 자기 진단으로 채움
    - risk: 같은 녹취를 상담·활동 기록과 두 번 분석함
      alternative: 근거 찾기의 수행 주체를 한 곳으로 정함 (실행 수단의 질문)
  judgments:
    class:
      value: 신규
      basis: 사람이 동행과 청취로 하던 일. 영역별 근거 구간과 근거 충분도는 없던 정보 (판정 모델 inputs behavior-evidence).
      confidence: 보통
      confidence_note: 녹취 보유 범위와 상담 분석 도구 유무가 확인 전
      changes_if: 상담 분석 도구가 행동 표지를 이미 남기면 기존 고도화 (Q-diagnose-07)
      impact: 큼
    kpi_path:
      diagnosis-agreement:
        value: 근거 있음
        basis: 지표가 진단의 기여로 행동과 수행 근거의 확인을 적음 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 녹취 보유 범위가 확인 전
        changes_if: 녹취를 쓰지 못하면 코치 관찰 근거로만 측정함
  questions:
  - id: Q-diagnose-07
    kind: 확인
    company: 회사별
    to: IT
    text: 상담 녹취가 어느 채널에서 얼마 동안 남습니까? 전사가 되어 있습니까? 진단 목적 이용에 대한 고지나 동의가 되어 있습니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 녹취·메모에서 행동 근거를 찾는 일은 추출 필요 항목 (판정 모델 inputs behavior-evidence)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 비정형 녹취·메모에서 행동지표에 해당하는 구간을 찾아야 해 높음. 추론과 업무 흐름: 영역마다 다른 행동지표를 맞춰 봐야 함. 리스크와 안전: 근거 구간을 남겨 사람이 확인할 수 있어야 함. 비용과 성과: 녹취 보관 범위와 처리량 기준이
        확인 전이라 높음으로 두지 않음. 상담·활동 기록(record)과 겹치는 일이라 수행 주체는 정하지 않음'
      question: 근거 찾기를 상담·활동 기록(record)이 상담을 기록할 때 함께 할지, 진단이 따로 할지 정해 주세요.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 녹취·메모가 생기면 그 건만 처리. 정기 진단 전에 몰아서 해도 업무상 문제는 없어 보임
      question: 근거 찾기를 상담마다 바로 할지, 정기 진단 전에 몰아서 할지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 상담·활동 기록에서 녹취·메모가 넘어오고 결과는 역량 평가 기록에 남음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 근거는 진단과 코칭의 재료이고, 보완 영역 판정에 쓰이기 전에 코치가 확인할 수 있어야 함'
      question: 찾은 근거를 코치가 확인한 뒤에만 근거 충분도에 반영할지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 높음
      basis: 녹취의 새 목적 이용과 설계사에 대한 AI 판정 근거. 통제 기준 APU-09(판본 기록)
      question: null
      decided: null
      decided_reason: null
- id: diagnose.comparable-change
  information:
  - prior-assessment
  - responses-history
  - comparison-criteria
  collaboration:
  - - coaching-and-capability-change
    - primary
  collaboration_cases:
  - - coaching-and-capability-change
    - like-for-like
  - - coaching-and-capability-change
    - non-comparable
  outputs:
  - change
  cases:
  - different-rubric
  - origin-company-gap
  version: 1
  performer: rule.comparable-change
  handoffs:
  - practice
  models:
  - model.advisor-profile
  - model.coaching-roleplay
  change:
    current: 교육 전후 점수를 교육 담당이 표로 비교하고, 문항이나 채점 기준이 달라진 건은 사람이 그때그때 걸러 낼 것으로 봄 (가설).
    difference: 같은 문항과 같은 채점 기준으로 잰 경우에만 변화로 세는 규칙을 둔다. 다르면 회사 집계에서 빼고 사유와 인원을 남긴다. AI 코칭·셀프 트레이닝이 넘긴 연습·롤플레이 결과도 판본이 같을 때만 변화에 쓴다 (후보 연결 practice).
    kpi_path:
    - - advisor-capability
      - advisor-coaching-score-change
      - 비교 가능한 설계사만 집계해 대표 KPI의 측정 조건을 지킨다.
    - - skill-growth
      - average-gain
      - 같은 기준으로 잰 사전·사후만 집계해 평균 향상폭의 측정 조건을 지킨다.
    measure: 회사 집계에 유효 비교 인원, 제외 인원, 제외 사유가 함께 보인 비율.
    needs:
      data:
      - 이전 진단과 이번 진단의 결과
      - 문항과 채점 기준의 판본
      - 연습·롤플레이 결과의 판본
      control:
      - 회사 집계는 개인을 알아볼 수 없게 씀 (PRM-C11)
      habit: []
    risks:
    - risk: 판본이 자주 바뀌어 비교 가능한 인원이 적음
      alternative: 판본을 고치는 시점을 정기 진단 주기에 맞추고 제외 규모를 함께 보임
  judgments:
    class:
      value: 기존 고도화
      basis: 교육 전후 점수 비교는 있을 것으로 봄. 사람이 걸러 내던 비교 가능 여부를 규칙이 가림.
      confidence: 보통
      confidence_note: 지금의 전후 비교 방식이 확인 전
      changes_if: 전후 비교 자체가 없으면 신규 (Q-diagnose-08)
      impact: 보통
    kpi_path:
      advisor-coaching-score-change:
        value: 근거 있음
        basis: 기존 요건의 연결 지표. 대표 KPI가 동등 난이도와 동일 채점 기준을 측정 조건으로 둠.
        confidence: 보통
        confidence_note: 측정 조건을 지키는 역할이고 점수를 올리는 일은 아님
        changes_if: 전후 평가를 진단 밖의 별도 평가로 치르면 이 규칙을 그 평가에 적용함
      average-gain:
        value: 근거 있음
        basis: 산식이 사전·사후에 모두 참여한 설계사의 점수 차이이고, 이 요건이 같은 문항과 채점 기준일 때만 변화로 센다.
        confidence: 보통
        confidence_note: 같은 기준으로 다시 잰 설계사의 비율이 확인 전
        changes_if: 사전·사후를 다른 평가표로 재게 되면 집계에서 빠져 잴 수 없음
  questions:
  - id: Q-diagnose-08
    kind: 확인
    company: 회사별
    to: 현업
    text: 교육이나 코칭 전후의 변화를 지금 어떻게 집계합니까? 문항이나 채점 기준이 바뀐 경우는 어떻게 다룹니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 진단 간 변화를 세는 기준은 판정 모델 diagnosis_cycle.change_rule에서 새로 정함
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 높음
      basis: '적합성 평가. 같은 문항·같은 채점 기준인지의 확인은 정해진 조건 (판정 모델 change_rule, 협업 요건 coaching-and-capability-change). 해석이 필요 없음 데이터와 맥락: 문항과 채점 기준의 판본은 정형 값. 추론과 업무 흐름: 같으면
        변화로 세고 다르면 세지 않는 고정 경로. 리스크와 안전: 기준이 다른 값을 변화로 세면 대표 KPI가 틀리므로 일관된 규칙이 필요. 비용과 성과: 판본 대조라 비용이 작음.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 정기 진단 결과가 나올 때 비교. 정기 진단 주기(분기 또는 반기)는 후보
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 진단 결과를 받아 회사 집계와 코칭에 넘김
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 높음
      basis: '리스크와 안전: 비교할 수 없는 건을 집계에서 빼고 사유를 남길 뿐, 설계사에게 불이익을 주는 판단이 아님'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 높음
      basis: 집계 조건을 지키는 일. 개인을 알아볼 수 없는 회사 집계에 씀 (판정 모델 uses company-rollup)
      question: null
      decided: null
      decided_reason: null
- id: diagnose.profile-signal
  information:
  - measures-in
  - grade-in
  - evidence-in
  - responses-in
  - prior-signal
  uses_outputs:
  - measures
  - grade
  - evidence
  - responses
  - change
  collaboration:
  - - login-resume
    - profile
  - - diagnosis-to-coaching
    - task-identified
  - - work-priority-and-timing
    - profile-signal
  outputs:
  - signal
  cases:
  - serious-violation
  - consent-missing
  - preference-override
  version: 1
  performer:
  - rule.profile-signal
  - agent.diagnose
  handoffs:
  - improve
  - tailoring
  - agenda
  - profileSignal
  models:
  - model.advisor-profile
  change:
    current: 설계사의 강점과 보완점은 지점장과 코치가 경험으로 알고, 시스템에는 실적 등급과 교육 이수 정도만 있을 것으로 봄 (가설). 여러 기능이 함께 쓰는 신호는 없다.
    difference: 신호 여덟 가지를 판정 모델의 기준으로 만들고 값, 근거, 산출 시각, 판본을 남긴다. 코칭에는 개선 과제와 지원 수준을, 접촉 준비 가이드에는 업무별 경험과 도움이 필요한 항목을, 지점 역량 분석에는 구성원의 보완 영역 분포와 질 경고를, 접촉 추천에는 안내
      선호와 보완 영역을 넘긴다. 쓰는 곳마다 허용 범위로 묶는다.
    kpi_path:
    - - advisor-capability
      - coaching-task-fit
      - 보완 영역 신호에 근거가 붙어 코칭 과제가 진단 근거를 반영한다.
    - - skill-growth
      - threshold-gain
      - 기준에 못 미친 수행 항목을 근거와 함께 가려 코칭이 그 항목을 연습하게 한다.
    measure: 검수한 코칭 과제 가운데 신호의 근거와 이어진 비율, 신호 가운데 값·근거·산출 시각·판본이 모두 남은 비율.
    needs:
      data:
      - 진단 지표
      - 질 등급
      - 행동 근거
      - 진단 응답
      - 이전 신호
      control:
      - 평가·위촉·수수료 연계 금지 (APU-01) (PRM-C03)
      - 성향 원점수와 유형 라벨을 넘기지 않음 (APU-03·07) (PRM-C09)
      - 오늘 할 일에는 덧붙이기만 함 (APU-05)
      - 받는 기회와 정보 범위를 바꾸지 않음 (APU-06)
      - 신호마다 판본 기록 (APU-09)
      habit:
      - 설계사가 자기 신호와 근거를 보고 맞지 않으면 이의를 냄
    risks:
    - risk: 근거가 부족한 값으로 보완 영역을 정함
      alternative: 근거 충분도가 낮은 영역은 보완 영역으로 고르지 않음
    - risk: 신호가 평가나 고객 배분으로 흘러감
      alternative: 쓰는 곳마다 허용된 신호만 넘기고 넘긴 이력을 남김
    - risk: 접촉 추천이 보완 영역을 이유로 고객 순서를 바꿈
      alternative: 덧붙이기만 허용하고 고객 기한으로 정한 순서를 앞지르지 않음 (APU-05)
  judgments:
    class:
      value: 신규
      basis: 프로필 신호는 진단 모델의 새 산출물이고 여러 기능이 함께 쓰는 신호는 없던 정보 (판정 모델 outputs).
      confidence: 높음
      confidence_note: 원본이 새 산출물로 정함
      changes_if: 없음
      impact: 큼
    kpi_path:
      coaching-task-fit:
        value: 근거 있음
        basis: 기존 요건의 연결 지표. 전략 성과 문서가 진단의 일로 강점과 개선 과제의 근거 제공을 적음.
        confidence: 보통
        confidence_note: 보완 영역의 비교 기준이 후보
        changes_if: 보완 영역을 코치 확인 뒤에만 공개하기로 하면 경로에 사람 확인이 더해짐
      threshold-gain:
        value: 근거 있음
        basis: 지표가 진단의 기여로 기준 미달 수행 항목의 근거 확인을 적음 (function-outcomes skill-growth).
        confidence: 보통
        confidence_note: 기준표가 아직 정해지지 않음
        changes_if: 기준과 평가 대상을 사전에 정하지 못하면 측정할 수 없음
  questions:
  - id: Q-diagnose-09
    kind: 논의
    company: 공통
    to: 현업
    text: 접촉 추천에 넘기는 신호의 범위를 정해야 합니다. 판정 모델의 활동 제안 쓰임에는 스타일 위치도 들어 있습니다.
    options:
    - 안내 선호와 보완 영역만 넘김
    - 스타일 위치의 리듬 축까지 넘김
    recommendation: 안내 선호와 보완 영역만 넘김. 승인된 후보 연결의 정의와 같고, 스타일 위치는 평가 사용 금지 대상이어서 넘기는 곳을 늘리기 전에 쓰임을 확인하는 편이 낫다.
    status: 열림
  - id: Q-diagnose-10
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사의 강점과 보완점을 지금 시스템에 남깁니까(역량 등급, 평가표)? 누가 봅니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 프로필 신호는 판정 모델의 새 산출물 (판정 모델 outputs)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 신호 값은 판정 모델 logic에 따라 계산하므로 규칙. 근거 설명을 설계사가 읽을 말로 쓰는 단계만 에이전트. 보완 영역의 비교 기준과 우수 설계사 정의가 후보라 높음으로 두지 않음 데이터와 맥락: 입력은 영역별 수준과 근거 건수 같은 정형 값. 추론과
        업무 흐름: 판정 모델의 순서대로 계산하는 고정 경로. 리스크와 안전: 같은 입력에 같은 신호가 나와야 설명하고 이의를 다룰 수 있음. 비용과 성과: 정기 배치로 전 설계사를 계산하므로 규칙이 맞음.'
      question: 우수 설계사 정의와 보완 영역 비교 기준을 고객사가 정하면 확정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 신호마다 주기가 다름. 경력 단계·스타일·근거 충분도는 월, 성과 위치는 분기, 질 경고는 상시, 안내 선호는 본인이 바꾸면 즉시 (판정 모델 outputs)
      question: 질 경고와 안내 선호처럼 바로 반영할 신호를 따로 이벤트 즉시로 나눌지 정해 주세요.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 첫 화면·코칭·활동 제안·상담 준비 안내·교육 추천이 같은 신호를 받아 씀 (판정 모델 uses)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 신호는 쓰는 곳마다 허용·금지로 묶여 있고 본인이 근거를 보고 이의를 낼 수 있음 (APU-08). 다만 보완 영역을 코치 확인 없이 바로 공개해도 되는지는 정하지 않음'
      question: 보완 영역을 코치가 확인한 뒤 공개할지 정해 주세요. 그렇게 하면 제안 후 승인이 됩니다.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 사람에게 적용하는 판정. 통제 기준 APU-01·02·09. 질 등급을 보상에 잇기로 하면 고영향 AI 해당으로 올라감
      question: diagnose.quality-grade의 통제 등급 질문과 같습니다. 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    split:
    - step: 신호 값 계산과 판본·근거 기록
      mode: 규칙
    - step: 설계사가 읽을 근거 설명 작성
      mode: LLM 판단
- id: diagnose.next-collection
  information:
  - prior-signal
  - responses-history
  uses_outputs:
  - signal
  collaboration:
  - - diagnosis-to-coaching
    - primary
  outputs:
  - next-list
  cases:
  - weak-area-only
  - short-history
  version: 1
  performer: rule.next-collection
  handoffs: []
  models:
  - model.advisor-profile
  change:
    current: 정기 교육 평가는 모든 설계사가 같은 항목을 같은 주기로 치를 것으로 봄 (가설).
    difference: 근거 충분도와 보완 영역을 보고 설계사마다 다시 받을 항목만 고른다.
    measure: 정기 진단에서 설계사 한 명이 다시 받은 항목 수와 걸린 시간.
    needs:
      data:
      - 근거 충분도
      - 보완 영역
      - 항목별 마지막 응답 시점
      control:
      - 성향을 다시 받을 때 동의 확인 (APU-03)
      habit: []
    risks:
    - risk: 건너뛴 영역의 수준이 달라졌는데 놓침
      alternative: 활동 데이터의 근거가 줄면 근거 충분도가 내려가 다시 받는 목록에 들어옴
  judgments:
    class:
      value: 신규
      basis: 설계사마다 다시 받을 항목을 고르는 규칙은 판정 모델이 새로 정함. 진단 부담을 줄이는 일이어서 지표에는 기술적으로 가능하나 기여 근거 약함.
      confidence: 보통
      confidence_note: 정기 진단 주기가 후보
      changes_if: 교육 시스템이 개인별 평가 일정을 이미 다루면 기존 고도화 (Q-diagnose-11)
      impact: 작음
    no_kpi:
      value: 잇지 않음
      basis: 설계사가 다시 받는 항목을 줄이는 일이다. 지표 문서의 시간 지표는 상담 기록과 일정의 반복 업무를 재고 진단 응답 시간은 재지 않는다.
      confidence: 보통
      confidence_note: 진단 부담을 재는 지표가 없음
      changes_if: 진단에 드는 설계사 시간을 지표로 두면 그 지표에 잇는다.
  questions:
  - id: Q-diagnose-11
    kind: 확인
    company: 회사별
    to: 현업
    text: 정기 평가를 지금 어떤 주기로 누구에게 합니까? 설계사마다 항목을 달리합니까?
    status: 열림
  - id: Q-diagnose-14
    kind: 확인
    company: 공통
    to: 현업
    text: 정기 진단에서 설계사 한 명이 다시 받은 항목 수와 걸린 시간을 지표로 둘지 정해야 합니다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 정기 진단 항목을 줄이는 규칙은 판정 모델 diagnosis_cycle.regular에서 새로 정함
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 높음
      basis: '적합성 평가. 근거 충분도가 낮은 영역만, 성향은 연 1회 이하, 롤플레이는 보완 영역만이라는 조건이 정해져 있음 (판정 모델 regular.rules) 데이터와 맥락: 근거 충분도와 지난 수집 시점은 정형. 추론과 업무 흐름: 정해진 조건으로 고르는 고정 경로.
        리스크와 안전: 진단 부담을 줄이는 일이라 위험이 낮음. 비용과 성과: 계산이 단순함.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 정기 진단 전에 대상 설계사마다 목록을 만듦. 정기 진단 주기는 후보
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 교육 운영과 코치가 다음 진단 목록을 확인함
      question: 목록을 설계사 본인에게도 미리 보여 줄지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 목록은 제안이고 무엇을 받을지는 코치와 설계사가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 높음
      basis: 진단 부담을 줄이는 일정 판단. 성향 재수집은 동의 확인을 그대로 따름 (APU-03)
      question: null
      decided: null
      decided_reason: null
- id: diagnose.self-view
  information:
  - prior-signal
  - responses-history
  uses_outputs:
  - signal
  collaboration:
  - - login-resume
    - profile
  outputs:
  - preference
  cases:
  - preference-override
  - objection
  - raw-score-request
  version: 1
  performer:
  - app.education-system
  - 사람
  handoffs:
  - selfView
  models:
  - model.advisor-profile
  change:
    current: 설계사는 실적과 교육 이수 내역을 조회할 뿐, 자기에 대한 판정의 근거를 보거나 이의를 내는 길은 없을 것으로 봄 (가설).
    difference: 본인이 신호와 근거, 성향 원점수를 보고 이의를 내며 안내 설정을 바꾼다. 이의는 사람이 검토해 답한다. 바꾼 설정은 바로 안내 선호에 반영된다.
    measure: 이의 가운데 기한 안에 답한 비율, 이의로 신호가 바뀐 비율.
    needs:
      data:
      - 프로필 신호와 근거
      - 본인의 진단 응답
      - 이의와 답변 기록
      control:
      - 성향 원점수는 본인만 봄 (APU-03) (PRM-C09)
      - 유형 라벨을 드러내지 않음 (APU-07) (PRM-C09)
      - 강조 이유 표시와 본인 조정 (APU-08)
      habit:
      - 설계사가 자기 프로필을 열어 보고 설정을 고침
    risks:
    - risk: 이의 검토가 밀림
      alternative: 처리 기한과 담당을 정하고 검토 중인 신호에는 '이의 검토 중'을 표시함
    kpi_path:
    - - regulatory-and-ai-risk
      - control-evidence-completeness
      - 본인 열람과 이의 처리의 기록이 남아 승인·기록·검토 증빙을 갖춘 통제의 비율에 든다.
  judgments:
    class:
      value: 신규
      basis: AI 판정의 근거를 본인이 보고 이의를 내는 기능은 통제 기준 APU-03·08이 새로 요구함. 통제를 위한 기능이어서 지표에는 기술적으로 가능하나 기여 근거 약함.
      confidence: 보통
      confidence_note: 이의 처리 조직과 기한이 확인 전
      changes_if: 설계사 평가에 대한 이의 절차가 시스템에 있으면 기존 고도화 (Q-diagnose-12)
      impact: 보통
    kpi_path:
      control-evidence-completeness:
        value: 근거 있음
        basis: 통제 기준이 요구하는 열람과 이의 절차의 기록이 이 지표가 세는 증빙이다.
        confidence: 낮음
        confidence_note: 이 지표가 플랫폼 책임의 예외 칸이고 통제 항목 목록에 이 절차가 드는지 모름
        changes_if: 통제 항목 목록에 열람과 이의가 들지 않으면 뺀다.
  questions:
  - id: Q-diagnose-12
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 자기 평가에 이의를 내는 절차가 지금 있습니까? 누가 답합니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 높음
      basis: 본인 열람·이의·안내 설정은 통제 기준 APU-03·APU-08이 요구하는 새 기능
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 높음
      basis: '적합성 평가. 근거를 보여 주고 이의와 설정을 저장하는 정형 기능. 이의 검토는 사람이 함 데이터와 맥락: 보여 줄 신호와 근거는 이미 만들어진 정형 값. 추론과 업무 흐름: 열람, 이의 접수, 설정 저장의 고정 경로. 리스크와 안전: 본인만 보는 범위와 이의 처리가
        중요해 권한 통제가 일관돼야 함. 비용과 성과: 조회 기능이라 비용이 작음.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 프로필을 열거나 설정을 바꿀 때 바로 반영 (안내 선호는 본인이 바꾸면 즉시)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 높음
      basis: 설계사가 자기 프로필 화면에서 열람·이의·설정함
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 이의 처리는 사람이 결정. 설정 변경은 본인 결정'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: AI 판정에 대한 설명과 이의 경로, 성향 원점수의 본인 열람 (APU-03·APU-08)
      question: 이의 처리 기한과 담당을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 근거 보여 주기, 이의 접수, 설정 저장
      mode: 일반 애플리케이션
    - step: 이의 검토와 답변
      mode: 사람
information:
  advisor-info:
  - advisor
  org-info:
  - org
  consent-state:
  - diagnosis-response
  policy-results:
  - policy
  application-records:
  - application
  service-records:
  - service
  activity-log:
  - activity
  case-records:
  - case
  lead-records:
  - lead
  quote-records:
  - quote
  training:
  - advisor-assessment
  - coach
  sample-review:
  - sample-review
  prior-assessment:
  - advisor-assessment
  responses-history:
  - diagnosis-response
  measures-in:
  - advisor-assessment
  grade-in:
  - sample-review
  evidence-in:
  - advisor-assessment
  responses-in:
  - diagnosis-response
  prior-signal:
  - profile-signal
  comparison-criteria:
  - kpi-definition
outputs:
  kit:
  - advisor-assessment
  responses:
  - diagnosis-response
  observations:
  - coach-observation
  roleplays:
  - roleplay-result
  measures:
  - advisor-assessment
  grade:
  - sample-review
  evidence:
  - advisor-assessment
  change:
  - kpi-observation
  signal:
  - profile-signal
  next-list:
  - advisor-assessment
  preference:
  - profile-signal
information_change:
  advisor-info:
    current: 경력, 출신 회사, 위촉 상태는 위촉 정보에 있을 것으로 봄.
  org-info:
    current: 소속 지점은 조직 정보에 있을 것으로 봄.
  consent-state:
    current: 성향 응답에 대한 동의는 지금 없을 것으로 봄. 성향 검사를 하기로 하면 새로 받는다.
    difference: 동의가 있을 때만 성향을 받고 원점수를 본인에게만 보이는 조건으로 쓴다.
  policy-results:
    current: 월평균 APE, 신계약 건수, 가동월, 13·25회차 유지율은 계약 원장과 영업 관리 시스템에 있을 것으로 봄 (판정 모델 inputs의 가용성 '있음').
  application-records:
    current: 청약과 청약 철회는 청약 시스템에 있을 것으로 봄.
  service-records:
    current: 불완전판매와 민원은 소비자보호 쪽 시스템에 있을 것으로 봄. 완전판매 모니터링 결과가 어디에 남는지는 확인 전이다.
  activity-log:
    current: 계약 후 접촉 같은 활동 기록은 있을 것으로 봄. 약속 기한 내 이행률과 녹취의 설명 누락 신호는 뽑아야 한다 (판정 모델 inputs의 가용성 '추출 필요').
    difference: 상담·활동 기록이 약속과 실제 행동을 상담 건에 이어 남기면 진단이 그 기록을 받는다.
  case-records:
    current: 상담 건과 보장분석 뒤 전환은 있을 것으로 봄. 녹취·메모의 행동 근거는 뽑아야 한다.
    difference: 녹취 전사와 메모를 역량 영역의 행동지표에 잇는 재료로 쓴다.
  lead-records:
    current: 가망고객의 유입 경로는 있을 것으로 봄. 소개 계약 비중은 뽑아야 한다.
  quote-records:
    current: 제안 건수는 가입설계 시스템에 있을 것으로 봄.
  training:
    current: 교육·훈련 점수는 교육 시스템에 있을 것으로 봄.
  sample-review:
    current: 판매 후 표본 점검 결과는 지금 없을 것으로 봄. 새로 수집한다 (판정 모델 inputs).
    difference: 위반 등급과 분기 질 등급의 근거가 된다.
  prior-assessment:
    current: 교육 평가 결과는 있을 것으로 봄. 영역별 수준과 행동 근거를 갖춘 평가 기록은 없을 것으로 봄 (가설).
    difference: 진단마다 영역별 수준, 근거, 근거 충분도를 남겨 다음 진단과 견준다.
  responses-history:
    current: 자기 진단, 성향, 동기와 목표의 응답 이력은 지금 없을 것으로 봄. 새로 수집한다.
    difference: 문항 판본과 마지막 응답 시점을 남겨 다시 받을 항목을 고르는 데 쓴다.
  measures-in:
    current: 설계사 단위 지표는 여러 시스템에 흩어져 있을 것으로 봄 (가설).
    difference: 출신 회사의 기록 기준 차이를 보정해 판정 모델의 입력으로 묶는다.
  grade-in:
    current: 설계사별 분기 질 등급은 지금 없을 것으로 봄.
    difference: 질 경고와 성과 위치(질)의 근거로 쓴다.
  evidence-in:
    current: 영역별 행동 근거와 근거 충분도는 지금 없을 것으로 봄.
    difference: 보완 영역과 강점 영역을 고르는 근거로 쓴다.
  responses-in:
    current: 진단 때 직접 받은 응답과 관찰은 지금 한 기록으로 모이지 않을 것으로 봄 (가설).
    difference: 성향은 동의한 경우에만 안내 선호의 기본값에 쓴다.
  prior-signal:
    current: 프로필 신호는 지금 없다. 진단 모델이 새로 만든다.
    difference: 이전 신호와 견줘 바뀐 신호만 갱신하고 판본을 남긴다.
  comparison-criteria:
    current: 코칭 전후 평가를 견줄 때 쓰는 문항과 채점 기준의 판본은 따로 관리되지 않는 것으로 봄 (가설).
    difference: 비교에 적용할 기준과 유효 조건을 KPI 정의에서 읽어 같은 기준일 때만 변화로 센다.
judgments:
  information:
    advisor-info:
      value: 기존 유지
      basis: 위촉·인사 정보의 기본 항목.
      confidence: 높음
      confidence_note: 보험사 설계사 관리의 기본 정보
      changes_if: 출신 회사 구분이 통합 뒤 남지 않으면 기존 고도화
    org-info:
      value: 기존 유지
      basis: 조직 정보의 기본 항목.
      confidence: 높음
      confidence_note: 보험사 조직 관리의 기본 정보
      changes_if: 없음
    consent-state:
      value: 신규
      basis: 성향 응답은 새로 수집하는 항목이고 동의도 새로 받음 (판정 모델 inputs big-five, 통제 기준 APU-03).
      confidence: 보통
      confidence_note: 성향 검사의 시행 여부가 고객사 결정 전
      changes_if: 성향 검사를 하지 않기로 하면 항목에서 뺌 (Q-diagnose-03)
    policy-results:
      value: 기존 유지
      basis: 판정 모델 inputs가 가용성을 '있음'으로 적은 공식 원장 정보.
      confidence: 보통
      confidence_note: 설계사 단위 소급 추출이 확인 전 (Q-diagnose-01)
      changes_if: 설계사 단위로 뽑히지 않으면 기존 고도화
    application-records:
      value: 기존 유지
      basis: 청약 시스템의 기본 정보.
      confidence: 보통
      confidence_note: 청약 철회를 설계사 단위로 보는지 확인 전
      changes_if: 설계사 단위로 뽑히지 않으면 기존 고도화
    service-records:
      value: 기존 유지
      basis: 불완전판매와 민원 집계는 판정 모델 inputs가 '있음'으로 적음.
      confidence: 보통
      confidence_note: 완전판매 모니터링 결과의 위치가 확인 전
      changes_if: 모니터링 결과가 시스템에 없으면 기존 고도화 (Q-diagnose-05)
    activity-log:
      value: 기존 고도화
      basis: 활동 기록은 있고 약속 이행률과 녹취 신호는 추출이 필요함 (판정 모델 inputs).
      confidence: 보통
      confidence_note: 활동 기록의 범위가 회사마다 다를 수 있음
      changes_if: 약속과 이행이 이미 정형으로 남으면 기존 유지
    case-records:
      value: 기존 고도화
      basis: 상담 건은 있고 녹취·메모의 행동 근거는 추출이 필요함 (판정 모델 inputs behavior-evidence).
      confidence: 보통
      confidence_note: 녹취 보유 범위가 확인 전 (Q-diagnose-07)
      changes_if: 녹취를 쓰지 못하면 기존 유지
    lead-records:
      value: 기존 유지
      basis: 유입 경로는 가망고객 관리의 기본 정보.
      confidence: 보통
      confidence_note: 소개 계약 비중은 추출이 필요함
      changes_if: 유입 경로가 남지 않으면 기존 고도화
    quote-records:
      value: 기존 유지
      basis: 제안 건수는 판정 모델 inputs가 '있음'으로 적음.
      confidence: 보통
      confidence_note: 설계사 단위 집계가 확인 전
      changes_if: 설계사 단위로 뽑히지 않으면 기존 고도화
    training:
      value: 기존 유지
      basis: 교육·훈련 점수는 판정 모델 inputs가 '있음'으로 적음.
      confidence: 보통
      confidence_note: 교육 시스템의 기록 범위가 확인 전 (Q-diagnose-02)
      changes_if: 점수가 과정 단위로만 남으면 기존 고도화
    sample-review:
      value: 신규
      basis: 판매 후 표본 점검 결과는 새로 수집하는 항목 (판정 모델 inputs sample-review).
      confidence: 보통
      confidence_note: 점검 주체가 고객사 결정 전
      changes_if: 완전판매 모니터링 조직이 이미 표본 점검을 하면 기존 고도화 (Q-diagnose-05)
    prior-assessment:
      value: 기존 고도화
      basis: 교육 평가 결과는 있고 영역별 수준과 근거가 더해짐.
      confidence: 낮음
      confidence_note: 기존 역량 평가 기록의 모습이 확인 전
      changes_if: 역량 평가 기록이 전혀 없으면 신규 (Q-diagnose-10)
    responses-history:
      value: 신규
      basis: 자기 진단, 성향, 동기와 목표는 새로 수집하는 항목 (판정 모델 inputs).
      confidence: 보통
      confidence_note: 교육 시스템의 자기 진단 유무가 확인 전
      changes_if: 자기 진단을 이미 받고 있으면 기존 고도화 (Q-diagnose-02)
    measures-in:
      value: 기존 고도화
      basis: 원천 지표는 있고 설계사 단위로 보정해 묶은 진단 지표가 더해짐.
      confidence: 보통
      confidence_note: 출신 회사 보정 방식이 정해지지 않음
      changes_if: 설계사 단위 지표 묶음이 이미 있으면 기존 유지 (Q-diagnose-04)
    grade-in:
      value: 신규
      basis: 분기 질 등급은 진단 모델이 새로 만드는 값 (판정 모델 layers quality).
      confidence: 보통
      confidence_note: 등급표가 후보
      changes_if: 우수인증 같은 기존 질 등급을 그대로 쓰면 기존 고도화
    evidence-in:
      value: 신규
      basis: 영역별 행동 근거와 근거 충분도는 없던 정보 (판정 모델 outputs evidence-sufficiency).
      confidence: 보통
      confidence_note: 녹취 보유 범위가 확인 전
      changes_if: 상담 분석 도구가 행동 표지를 남기면 기존 고도화 (Q-diagnose-07)
    responses-in:
      value: 신규
      basis: 성향, 자기 진단, 코치 관찰, 롤플레이는 새로 수집하는 항목 (판정 모델 inputs).
      confidence: 보통
      confidence_note: 지식 확인은 교육 시스템에 있을 수 있음
      changes_if: 교육 시스템이 같은 응답을 이미 받으면 기존 고도화 (Q-diagnose-02)
    prior-signal:
      value: 신규
      basis: 프로필 신호는 진단 모델의 새 산출물 (판정 모델 outputs).
      confidence: 높음
      confidence_note: 원본이 새 산출물로 정함
      changes_if: 없음
    comparison-criteria:
      value: 신규
      basis: 대표 KPI의 측정 조건(같은 기준의 전후 비교)을 읽는 자리다. 데이터 정의가 이 기능의 KPI 정의 조회를 적고 있었는데 명세에 항목이 없었다.
      confidence: 보통
      confidence_note: KPI 정의를 어느 시스템에 두는지 확인 전
      changes_if: 평가표 판본을 교육 시스템이 이미 관리하면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 실적, 활동, 교육 점수 같은 정형 데이터와 녹취·메모의 행동 근거를 함께 쓴다 (요건 data-refresh, behavior-evidence).
      추론과 업무 흐름: 수집, 갱신, 등급, 신호 산출의 순서를 판정 모델이 정한다 (판정 모델 advisor-profile). 녹취에서 근거를 찾는 단계만 LLM이 맡는다.
      리스크와 안전: 설계사 평가와 닿아 통제 기준을 따르고 본인이 열람하고 이의를 낸다 (통제 기준 advisor-profile, 요건 self-view).
      비용과 성과: 등급과 신호는 규칙으로 낸다. 같은 사실에 같은 결과가 나와야 한다.
    confidence: 보통
    confidence_note: 녹취의 보유 범위와 상담 분석 도구의 유무를 모름
    changes_if: 행동 근거를 상담 분석 도구가 이미 내면 애플리케이션으로 본다.
    impact: 큼
    decided: null
    decided_reason: null
correction:
- wrong: 보완 영역이나 질 경고가 본인의 실제와 맞지 않음
  who: 설계사 본인, 이의 검토 담당 (교육 운영 후보)
  how: 본인이 프로필에서 근거를 보고 이의를 낸다. 담당이 근거와 함께 검토해 답하고, 받아들이면 신호를 고치고 고친 기록을 남긴다 (diagnose.self-view).
- wrong: 녹취 1차 거르기가 위반을 놓치거나 위반이 아닌 건을 걸러 냄
  who: 판매 후 표본 점검 담당
  how: 걸린 건은 사람이 확인해 위반이 아니면 닫는다. 걸리지 않은 건은 표본을 뽑아 확인하고 놓친 유형을 거르는 기준에 더한다.
- wrong: 녹취·메모에서 찾은 행동 근거가 영역이나 행동지표와 맞지 않음
  who: 현업 코치
  how: 근거 구간을 보고 맞지 않으면 근거에서 빼고 근거 충분도를 다시 낸다.
- wrong: 판정 기준(질 등급표, 보완 영역의 비교 기준) 자체가 맞지 않음
  who: 교육 운영, 독립 평가자
  how: 독립 평가자와의 판정 일치율이 기준에서 벗어나면 원인을 찾아 판정 모델의 판본을 올리고, 이후 신호에 새 판본을 남긴다.
cases:
- first-kit-gaps
- short-history
- consent-missing
- origin-company-gap
- serious-violation
- grade-table-missing
- masked-recording
- different-rubric
- preference-override
- weak-area-only
- objection
- raw-score-request
```

#draft 고객별 접촉 자료 작성 기능 명세 (업무 그룹: 접촉 활동 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: draft
title: 고객별 접촉 자료 작성 기능 명세
status: draft
version: 5
updated: '2026-11-17'
work_group: contact-support
principles:
- advisor-context-and-intent
- shared-consultation-record
permissions:
- PRM-C04
- PRM-C06
- PRM-C07
- PRM-C08
- PRM-P012
- PRM-P013
- PRM-P014
- PRM-P097
- PRM-P098
- PRM-A041
- PRM-A042
- PRM-A043
- PRM-A044
- PRM-A045
- PRM-A046
- PRM-A047
- PRM-A048
- PRM-A049
- PRM-A050
- PRM-A051
- PRM-A052
- PRM-A053
- PRM-A054
- PRM-A280
- PRM-D037
- PRM-D040
- PRM-D061
requirements:
- id: draft.compose
  information:
  - prep-items
  - consultation
  - recipient
  - verified-design
  - reusable-content
  collaboration:
  - - consultation-preparation
    - customer-draft
  outputs:
  - draft
  cases:
  - comparison-draft
  - script-draft
  - no-approved-content
  version: 1
  performer: agent.draft
  handoffs:
  - prep
  - reuse
  - send
  change:
    current: 설계사가 회사의 문자 템플릿이나 표준 안내 자료를 고르고 고객 이름과 일정을 직접 채워 보낼 것으로 봄 (가설). 고객 상황에 맞춘 설명 자료와 상담 스크립트는 설계사가 직접 쓸 것으로 봄.
    difference: 준비 항목, 접촉 목적, 고객 요청, 확인된 설계안, 승인된 재사용 자료를 읽어 고객별 상담 자료, 메시지, 스크립트 초안을 만든다. 문장마다 근거를 붙이고 확정되지 않은 항목은 표시한다. 설계사가 검토해 고치고 전달 여부를 정한다.
    kpi_path:
    - - work-efficiency
      - admin-time
      - 초안이 준비돼 있으면 설계사가 자료를 쓰고 다듬는 데 쓰는 실작업 시간이 준다.
    - - customer-understanding
      - understanding
      - 고객이 물은 것과 상황에 맞춘 자료를 받으면 핵심 설명을 이해하는 고객의 비율이 오른다.
    measure: 자료 한 건을 요청부터 설계사 검토 완료까지 마치는 데 쓴 설계사 실작업 시간, 설계사가 초안을 고친 비율과 고친 항목
    needs:
      data:
      - 준비 항목과 확인 질문
      - 고객 요청과 접촉 목적
      - 확인된 설계안의 수치와 설명
      - 승인된 재사용 자료와 표현
      control:
      - 승인된 표현과 확인 사실만 쓰는 작성 기준
      - 설계사 검토 전에는 고객에게 나가지 않는 실행 기준
      habit:
      - 초안을 그대로 보내지 않고 고객 상황과 수치를 대조한다
      - 고친 이유를 남긴다
    risks:
    - risk: 그럴듯하지만 근거가 없는 문장이 섞인다
      alternative: 근거가 붙지 않은 문장은 표시하고 사실과 수치의 근거 대조를 통과해야 검토 가능 상태가 된다
    - risk: 설계사가 읽지 않고 보낸다
      alternative: 검토 화면에 바뀐 수치와 미확정 항목을 먼저 보이고 설계사의 확인 표시 없이는 발송 요청을 받지 않는다
  judgments:
    class:
      value: 기존 고도화
      basis: 문자 템플릿과 표준 안내 자료는 있던 기능이고, 상담 건의 맥락을 읽어 고객별 초안을 생성하는 것이 달라짐.
      confidence: 보통
      confidence_note: 회사별 템플릿과 발송 도구의 수준이 확인 전
      changes_if: 템플릿이 없고 설계사가 모든 자료를 직접 쓰고 있으면 신규 (Q-draft-01)
      impact: 보통
    kpi_path:
      admin-time:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적음 (function-outcomes의 admin-time).
        confidence: 보통
        confidence_note: 자료 작성에 지금 쓰는 시간의 기준선이 확인 전
        changes_if: 설계사가 초안을 대부분 다시 쓰면 기여 근거 약함
      understanding:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적음. 이해율은 설계사의 설명과 고객 사정을 함께 거침.
        confidence: 낮음
        confidence_note: 고객 이해율을 재는 방법과 기준선이 확인 전
        changes_if: 고객 이해 확인을 자료별로 가를 수 없으면 기여 근거 약함
  questions:
  - id: Q-draft-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객에게 보내는 문자, 안내 자료, 상담 스크립트를 지금 어떻게 만드는지(템플릿, 직접 작성)와 한 건에 걸리는 시간을 알려 주세요.
    status: 열림
  - id: Q-draft-02
    kind: 논의
    company: 공통
    to: 준법
    text: 고객별로 생성한 초안을 사전 심의 대상으로 볼지 정해야 합니다.
    options:
    - 승인된 표현만 쓰면 설계사 검토로 보낸다
    - 건마다 준법 심의를 거친다
    - 상품 권유가 든 자료만 심의하고 일정 안내 같은 메시지는 설계사 검토로 보낸다
    recommendation: 상품 권유가 든 자료만 심의하고 나머지는 설계사 검토로 보낸다. 건마다 심의하면 시간 절감이 사라진다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 고객별 초안을 생성하는 기능은 Project W에 새로 둠. 기존 템플릿 발송 기능을 고치는 일은 아니라고 봄
      question: 기존 문자 발송 시스템 안에 넣는지 확인이 필요합니다 (Q-draft-01).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 요청, 준비 항목, 설계안 수치, 승인 자료를 함께 읽고 문장을 생성해 높음. 추론과 업무 흐름: 자료 종류와 목적에 따라 쓸 근거와 구성이 달라짐. 리스크와 안전: 근거 대조와 설계사 검토를 거침. 비용과 성과: 템플릿 채우기와
        견줄 기준선이 확인 전'
      question: 일정 안내처럼 정해진 메시지는 템플릿 채우기로 충분한지 나눠 볼 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 초안을 요청하거나 준비 항목에서 고객별 자료가 필요하다고 확인될 때 시작 (협업 요건 consultation-preparation의 customer-draft)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 접촉 준비 가이드의 준비 항목에서 초안 작성을 여는 것을 주된 진입으로 봄. 대화 요청도 계기
      question: 대화로 초안을 요청하는 경우를 주된 진입으로 볼지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 업무 분류와 전체 관계도가 설계사가 수신 대상과 내용을 검토하고 전달 여부를 정한다고 적음 (work-groups의 notes, 연결 send)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객에게 나가는 권유·안내 자료의 초안. 사전 심의 대상 범위와 고영향 AI 해당 여부는 확인 전
      question: 생성한 고객별 초안을 회사 AI 활용 통제에서 어떻게 분류하는지 준법감시 확인이 필요합니다 (Q-draft-02).
      decided: null
      decided_reason: null
- id: draft.grounding
  information:
  - verified-design
  - consultation
  - reusable-content
  uses_outputs:
  - draft
  collaboration:
  - - consultation-preparation
    - customer-draft
  outputs:
  - grounding-result
  cases:
  - unverified-design
  - unsupported-claim
  - advisor-edit
  collaboration_cases:
  - - consultation-preparation
    - unverified-version
  version: 1
  performer:
  - rule.draft-grounding
  - agent.draft
  handoffs:
  - send
  change:
    current: 자료의 보험료와 보장 수치가 설계안과 맞는지는 설계사가 눈으로 대조할 것으로 봄 (가설). 가입설계 시스템의 출력물을 그대로 쓰면 대조가 필요 없을 것으로 봄.
    difference: 초안의 보험료, 보장, 제외사항 수치를 확인된 설계안 버전과 대조하고, 근거가 없는 서술을 찾아 표시한다. 설계안이 검토 가능한 상태가 아니면 그 수치로 초안을 확정하지 않는다. 설계사가 초안을 고치면 다시 대조한다.
    kpi_path:
    - - work-efficiency
      - draft-grounding
      - 초안의 사실과 수치가 원천과 맞는 비율이 이 요건의 직접 품질이다.
    - - regulatory-and-ai-risk
      - confirmed-mis-selling-complaints
      - 틀린 수치나 근거 없는 설명이 고객에게 나가지 않으면 설명과 다르다는 민원으로 이어지는 건이 준다.
    measure: 검수 표본에서 초안의 수치와 사실이 확인된 설계안, 승인 자료와 일치한 비율, 대조를 통과하지 못한 채 검토 가능 상태가 된 건수
    needs:
      data:
      - 확인된 설계안 버전의 보험료와 보장 수치
      - 설계안의 검토 가능 상태
      - 승인 자료의 적용 버전
      control:
      - 대조를 통과하지 못한 초안은 발송 요청을 받지 않는 기준
      - 대조 결과와 사용한 버전의 기록
      habit:
      - 수치를 고칠 때 설계안에서 다시 가져오고 직접 입력하지 않는다
    risks:
    - risk: 수치는 맞지만 문장이 뜻을 바꿔 전한다
      alternative: 수치 대조와 따로 서술이 근거 문장과 같은 뜻인지 보고 다르면 표시해 설계사가 확인한다
    - risk: 대조가 엄격해 정상 초안이 자주 막힌다
      alternative: 막는 대상은 수치 불일치와 미확정 버전으로 좁히고 서술은 표시만 한다
  judgments:
    class:
      value: 신규
      basis: 생성한 초안의 수치와 서술을 원천과 대조하는 일은 초안 생성이 생기면서 새로 필요해진 일임. 지금은 설계사가 눈으로 함.
      confidence: 보통
      confidence_note: 지금 모습이 가설이고 가입설계 출력물만 쓰게 하는 회사가 있는지 확인 전
      changes_if: 고객 자료에 가입설계 시스템의 출력물만 쓰게 돼 있으면 수치 대조는 기존 유지에 가까워짐 (Q-draft-03)
      impact: 보통
    kpi_path:
      draft-grounding:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의함 (function-outcomes의 draft-grounding).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 지표를 그대로 적음
        changes_if: 검수표를 운영할 담당이 정해지지 않으면 잴 수 없음
      confirmed-mis-selling-complaints:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 기여를 '사실과 승인 자료에 근거한 고객 안내 초안'으로 적음. 민원까지는 판매 과정 전체를 거침.
        confidence: 낮음
        confidence_note: 민원 건수가 적고 원인이 여럿이라 이 요건의 몫을 가르기 어려움
        changes_if: 민원을 AI 지원 자료와 이을 수 없으면 기여 근거 약함
  questions:
  - id: Q-draft-03
    kind: 확인
    company: 회사별
    to: IT
    text: 확인된 설계안의 보험료와 보장 수치를 다른 기능이 값으로 받아 올 수 있는지, 설계안의 검토 가능 상태를 알 수 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 초안과 원천의 대조는 초안 생성과 함께 새로 두는 기능
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 수치와 버전은 정형 값. 추론과 업무 흐름: 값이 같은지와 버전이 검토 가능한지는 정해진 조건. 리스크와 안전: 같은 초안에 같은 결과가 나와야 믿고 막을 수 있음. 비용과 성과: 초안마다 돌려야 해 규칙이 저렴. 서술이 근거와 같은
        뜻인지만 맥락 판단이 필요'
      question: 서술의 뜻 대조를 Day1에 넣을지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 초안이 만들어지거나 설계사가 고칠 때마다 그 초안만 대조
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 고객별 자료와 메시지 초안 작성과 설계사의 수정에서 불림
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 대조 결과는 표시와 발송 요청 차단으로만 작동하고 고객에게 나가는 것을 늘리지 않음. 표시된 항목의 처리는 설계사가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객 안내의 사실 정확성은 불완전판매 민원과 닿음 (regulatory-and-ai-risk). 대조 기록의 보존 기준은 확인 전
      question: 대조 결과와 사용한 버전을 설명 증빙으로 보존할지 준법 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 수치와 설계안 버전의 일치 대조
      mode: 규칙
    - step: 서술이 근거와 같은 뜻인지 보고 표시
      mode: LLM 판단
- id: draft.disclosure
  information:
  - disclosure-standard
  uses_outputs:
  - draft
  collaboration:
  - - consultation-preparation
    - customer-draft
  outputs:
  - disclosure-result
  cases:
  - missing-disclosure
  - schedule-message
  version: 1
  performer:
  - rule.disclosure-checklist
  - agent.draft
  handoffs:
  - send
  models:
  - content.disclosure-checklist
  change:
    current: 필수 안내 문구는 준법 심의를 거친 템플릿과 표준 자료에 미리 들어 있고, 설계사가 직접 쓴 자료는 심의를 따로 받거나 받지 않을 것으로 봄 (가설).
    difference: 고객별 초안마다 자료 종류에 맞는 필수 설명 점검표로 빠진 안내를 찾아 표시한다. 빠진 안내가 있으면 채울 문구를 승인된 표현에서 제안하고, 채워지기 전에는 발송 요청을 받지 않는다.
    kpi_path:
    - - regulatory-and-ai-risk
      - mandatory-disclosure-omissions
      - 초안 단계에서 빠진 필수 안내를 찾아 채우면 권유·설명 초안에서 필수 안내가 빠진 비율이 준다.
    measure: 검수 표본에서 필수 안내가 빠진 초안의 비율, 점검이 빠졌다고 본 항목과 검수자가 본 항목의 일치율
    needs:
      data:
      - 자료 종류별 필수 안내 항목과 승인된 표현
      - 상품 버전별 적용일
      control:
      - 필수 설명 점검표의 승인과 변경 절차
      - 점검 결과의 기록
      habit:
      - 빠진 안내 표시를 지우지 않고 승인된 표현으로 채운다
    risks:
    - risk: 점검표가 낡아 바뀐 규정을 반영하지 못한다
      alternative: 점검표에 적용일과 담당을 두고 규정이 바뀌면 준법 담당이 고친 뒤에 쓴다
    - risk: 점검을 통과했다는 표시를 준법 승인으로 잘못 읽는다
      alternative: 점검 결과에는 '점검표 기준 확인'만 적고 심의 대상 자료는 심의 절차를 따로 거친다
  judgments:
    class:
      value: 기존 고도화
      basis: 승인 템플릿의 필수 문구와 준법 심의는 있던 통제이고, 고객별 초안마다 점검표로 빠진 안내를 찾는 것이 달라짐.
      confidence: 보통
      confidence_note: 자료 종류별 필수 안내 목록이 문서로 있는지 확인 전
      changes_if: 필수 안내 목록이 없어 새로 만들어야 하면 신규 (Q-draft-04)
      impact: 보통
    kpi_path:
      mandatory-disclosure-omissions:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 직접 품질로 적음 (regulatory-and-ai-risk의 mandatory-disclosure-omissions).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 지표를 그대로 적음
        changes_if: 필수 안내 목록이 정해지지 않으면 잴 수 없음 (Q-draft-04)
  questions:
  - id: Q-draft-04
    kind: 확인
    company: 회사별
    to: 준법
    text: 자료 종류별(상품 안내, 비교 안내, 일정 안내) 필수 안내 항목 목록이 문서로 있는지, 누가 관리하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 초안마다 점검표로 확인하는 기능은 Project W에 새로 둠. 준법 심의 절차는 그대로 둠
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 점검 항목은 자료 종류별로 정해진 목록. 추론과 업무 흐름: 항목이 있는지 없는지를 보는 고정 경로. 리스크와 안전: 규제 대응이라 설명 가능하고 일관된 판정이 필요. 비용과 성과: 초안마다 돌려야 해 규칙이 저렴. 문구는 다르지만 같은
        안내인지는 맥락 판단이 필요'
      question: 승인된 표현을 그대로 쓰게 하면 뜻 판단 없이 규칙만으로 충분한지 견줄 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 초안이 만들어지거나 고쳐질 때마다 그 초안만 점검
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 고객별 자료와 메시지 초안 작성과 설계사의 수정에서 불림
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 점검 결과는 표시와 발송 요청 차단으로만 작동. 빠진 안내를 채우는 것과 보내는 것은 설계사가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 높음
      basis: 필수 안내 점검. 직접 품질 지표가 전략 성과 'AI 지원 판매의 고객 보호 강화'에 속함 (regulatory-and-ai-risk)
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 자료 종류에 맞는 점검 항목 고르기와 승인된 표현의 유무 확인
      mode: 규칙
    - step: 문구가 다른 안내가 같은 뜻인지 판단
      mode: LLM 판단
    outside_agent:
      reason: 공통 통제
      basis: 필수 안내 점검표는 설명 초안과 콘텐츠 심의도 같이 쓰는 준법 기준이다.
- id: draft.update
  information:
  - prior-draft
  - verified-design
  - consultation
  - prep-items
  uses_outputs:
  - draft
  collaboration:
  - - customer-change
    - material-change
  - - revise-design-and-materials
    - outbound-material
  outputs:
  - draft
  cases:
  - design-revised
  - sent-draft-superseded
  collaboration_cases:
  - - customer-change
    - coverage-changed-too
  version: 1
  performer: agent.draft
  handoffs:
  - prep
  change:
    current: 설계안이나 고객 요청이 바뀌면 설계사가 예전 자료를 찾아 직접 고치거나 새로 만들 것으로 봄 (가설). 예전 자료가 남아 있어도 시스템이 알려 주지 않을 것으로 봄.
    difference: 고객 요청, 준비 항목, 설계안 버전이 바뀌면 그 근거로 만든 초안을 무효로 표시하고 검토 가능한 최신 근거로 초안을 다시 만든다. 이미 보낸 자료가 있으면 바뀐 점을 알리는 초안을 따로 제안한다.
    kpi_path:
    - - work-efficiency
      - draft-grounding
      - 옛 설계안 버전의 수치가 남은 초안이 쓰이지 않게 해 고객별 자료의 사실·수치 일치율을 지킨다.
    measure: 근거가 바뀐 초안 가운데 무효로 표시된 비율, 옛 버전의 수치로 발송 요청된 건수
    needs:
      data:
      - 초안마다 사용한 설계안 버전과 준비 항목
      - 이미 보낸 자료의 기록
      control:
      - 무효가 된 초안은 발송 요청을 받지 않는 기준
      habit:
      - 고객이 바꾼 요청을 그때 기록에 남긴다
    risks:
    - risk: 수정안이 검토 가능해지기 전에 새 초안을 만들어 틀린 수치가 들어간다
      alternative: 검토 가능한 수정안이 나올 때까지 초안 갱신을 기다리고 그 사실을 준비 항목에 보인다
  judgments:
    class:
      value: 신규
      basis: 근거가 바뀐 초안을 스스로 무효로 하고 다시 만드는 일은 지금 설계사가 기억에 기대어 하는 일로 봄.
      confidence: 보통
      confidence_note: 지금 모습이 가설
      changes_if: 가입설계 시스템이 설계안 변경 때 예전 출력물을 자동으로 폐기하고 있으면 기존 고도화 (Q-draft-05)
      impact: 작음
    kpi_path:
      draft-grounding:
        value: 근거 있음
        basis: 협업 요건 revise-design-and-materials가 확인된 수정안 버전으로 초안을 갱신한다고 정하고, 지표는 초안의 수치 일치를 봄.
        confidence: 보통
        confidence_note: 갱신 건만 따로 검수하는 기준은 아직 없음
        changes_if: 검수 표본에 갱신 건을 넣지 않으면 이 경로는 잴 수 없음
  questions:
  - id: Q-draft-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계안이 바뀐 뒤 예전 자료가 고객에게 나간 일이 있는지, 지금은 무엇으로 막는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 근거 변경에 맞춰 초안을 무효로 하고 갱신하는 기능은 지금 없다고 봄 (가설)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 바뀐 요청이 초안의 어느 부분에 닿는지 읽어야 함. 추론과 업무 흐름: 다시 쓸지, 기다릴지, 이미 보낸 자료를 바로잡을지 경로가 갈림. 리스크와 안전: 무효 표시는 막는 쪽으로만 작동하고 새 초안은 설계사가 검토. 비용과 성과: 기준선
        확인 전'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: 협업 요건이 고객별 전달 자료를 새로 만들거나 교체할 때, 고객에게 전달할 새 초안이 필요할 때를 계기로 정함 (customer-change, revise-design-and-materials)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 협업 요건이 상담·활동 기록과 설계안 조정·비교에서 넘어오는 것으로 정함
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 새 초안과 정정 안내는 설계사가 검토해 전달 여부를 정함. 무효 표시는 잘못된 발송을 막는 쪽으로만 작동'
      question: 무효 표시는 승인 없이 바로 적용할지 정해 주세요.
      decided: 제안 후 승인
      decided_reason: 'Ben 2026-11-16 23:37 (122 결정 4, D-06): 무효 표시 단계만 자동 실행. 고객에게 나가기 전의 내부 표시라 접촉 추천과 같은 기준이다. 나머지 단계는 제안 후 승인'
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객에게 나가는 자료의 갱신이라 고객별 자료와 메시지 초안 작성과 같은 통제를 따름
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 근거가 바뀐 초안의 무효 표시
      mode: 규칙
      human: 자동 실행
    - step: 최신 근거로 초안 다시 만들기와 정정 안내 제안
      mode: LLM 판단
      human: 제안 후 승인
- id: draft.send
  information:
  - recipient
  uses_outputs:
  - draft
  - grounding-result
  - disclosure-result
  collaboration: []
  outputs:
  - send-request
  cases:
  - send-blocked
  version: 1
  performer:
  - 사람
  - app.messaging
  handoffs:
  - send
  change:
    current: 설계사가 회사가 승인한 발송 도구(문자, 알림톡, 이메일)나 대면으로 자료를 전달하고, 발송 단계에는 수신 동의와 발송 시간 같은 공통 통제가 적용될 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 승인된 발송 도구와 발송 전 공통 통제는 있던 기능으로 봄. 업무 분류가 발송 단계에 공통 실행 기준을 적용한다고 적음 (work-groups의 notes).
      confidence: 보통
      confidence_note: 회사별 발송 도구와 통제의 범위가 확인 전
      changes_if: 설계사가 개인 메신저로 보내고 회사 기록이 남지 않으면 발송 연결은 기존 고도화 (Q-draft-06)
      impact: 보통
  questions:
  - id: Q-draft-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객 자료를 어떤 채널로 보내는지, 발송 전에 적용되는 통제(수신 동의, 발송 시간, 사전 승인)가 무엇인지, 개인 메신저로 보낸 자료가 기록에 남는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 승인된 발송 도구와 발송 전 공통 통제는 있던 기능으로 봄.'
      question: 발송 도구를 Project W와 잇는 범위는 확인이 필요합니다 (Q-draft-06).
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 고객 발송
      basis: 고객에게 나가는 발송이다. 사람이 정하고 발송 시스템이 동의와 이력을 따로 확인한다.
information:
  prep-items:
  - activity
  consultation:
  - case
  recipient:
  - party
  verified-design:
  - quote
  reusable-content:
  - content
  disclosure-standard:
  - rule
  prior-draft:
  - content
outputs:
  draft:
  - content
  grounding-result:
  - content
  disclosure-result:
  - content
  send-request:
  - content
information_change:
  prep-items:
    current: 준비할 자료와 확인 질문은 설계사 머릿속에 있을 것으로 봄 (가설)
    difference: 접촉 준비 가이드가 정리한 준비 항목과 질문을 초안의 출발점으로 받는다
  consultation:
    current: 고객 요청과 접촉 목적은 자유 메모에 있을 것으로 봄 (가설)
    difference: 상담 건에 남은 요청과 목적을 초안의 근거로 쓴다
  recipient:
    current: 수신 대상의 이름과 계약 관계는 CRM과 계약 원장에 있을 것으로 봄 (가설)
  verified-design:
    current: 설계안의 보험료와 보장 수치는 가입설계 시스템에 있을 것으로 봄 (가설)
    difference: 검토 가능한 버전의 수치만 초안에 가져오고 사용한 버전을 남긴다
  reusable-content:
    current: 승인된 안내 자료와 템플릿은 자료실에 있을 것으로 봄 (가설)
    difference: 고객 상황에 맞는 요소를 골라 초안에 쓰고 출처를 남긴다
  disclosure-standard:
    current: 필수 안내 기준은 규정과 준법 심의 기준에 있을 것으로 봄 (가설)
    difference: 자료 종류별 점검표로 정리해 초안마다 대조한다
  prior-draft:
    current: 예전에 만든 자료가 어느 설계안 버전으로 만든 것인지 남지 않을 것으로 봄 (가설)
    difference: 초안마다 사용한 근거와 버전, 발송 여부를 남긴다
judgments:
  information:
    prep-items:
      value: 신규
      basis: 건별 준비 항목과 확인 질문은 접촉 준비 가이드가 새로 내는 정보임.
      confidence: 보통
      confidence_note: 기존 상담 준비 점검표의 보유가 확인 전
      changes_if: 준비 점검표가 건별로 이미 남고 있으면 기존 고도화
    consultation:
      value: 기존 고도화
      basis: 상담 메모는 있던 정보이고 초안의 근거로 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 메모가 시스템에 남는지 모름
      changes_if: 요청이 시스템에 남지 않으면 신규
    recipient:
      value: 기존 유지
      basis: 고객과 계약 관계인은 CRM과 계약 원장의 기본 정보임.
      confidence: 보통
      confidence_note: 회사별 보유 수준은 확인 전
      changes_if: 가망고객 연락처가 CRM에 없으면 기존 고도화
    verified-design:
      value: 기존 고도화
      basis: 설계안의 수치는 가입설계 시스템에 있던 정보이고 검토 가능한 버전만 가려 쓰는 것이 달라짐.
      confidence: 보통
      confidence_note: 수치를 값으로 받아 올 길이 확인 전
      changes_if: 출력물로만 볼 수 있으면 받아 오는 길을 새로 만들어야 함 (Q-draft-03)
    reusable-content:
      value: 기존 유지
      basis: 승인된 안내 자료와 템플릿은 있던 자료로 봄.
      confidence: 보통
      confidence_note: 자료실의 보유와 관리 수준이 확인 전
      changes_if: 승인 자료가 흩어져 있고 버전 관리가 없으면 기존 고도화
    disclosure-standard:
      value: 기존 고도화
      basis: 필수 안내 기준은 있던 것이고 자료 종류별 점검표로 정리해 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 목록이 문서로 있는지 모름
      changes_if: 목록이 없으면 신규 (Q-draft-04)
    prior-draft:
      value: 신규
      basis: 초안마다 사용한 근거와 버전을 남기는 기록은 지금 없다고 봄.
      confidence: 보통
      confidence_note: 발송 이력의 보존 수준이 확인 전
      changes_if: 발송 도구가 발송 자료와 버전을 이미 남기면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 확인된 고객 정보, 설계안 버전, 승인 자료를 읽어 고객별 문장을 쓴다 (요건 compose).
      추론과 업무 흐름: 초안 작성, 근거 대조, 필수 안내 점검, 설계사 검토, 발송 연결의 순서가 정해져 있다 (4절).
      리스크와 안전: 고객에게 나가는 글이다. 근거 대조와 필수 안내 점검은 규칙이 하고 발송은 사람이 정한다 (요건 grounding, disclosure, send).
      비용과 성과: 문장 작성만 LLM이 맡고 나머지는 규칙과 앱 기능으로 낸다.
    confidence: 보통
    confidence_note: 초안을 고치는 왕복이 얼마나 잦은지 모름
    changes_if: 고객 반응에 따라 자료를 스스로 다시 고르고 보내는 일을 맡기면 에이전트로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 초안의 문장이나 수치
  who: 담당 설계사
  how: 발송 전 검토에서 고치거나 버린다. 고친 내용과 이유가 남고, 고친 초안은 근거 대조와 필수 안내 점검을 다시 거친다.
- wrong: 필수 안내 점검의 누락이나 잘못된 표시
  who: 준법 담당(점검표 관리, 후보)
  how: 표본을 검수해 점검표를 고친다. 설계사는 잘못된 표시를 '이의'로 남긴다.
- wrong: 이미 고객에게 나간 자료의 오류
  who: 담당 설계사와 승인권자(확인 전)
  how: 바뀐 점을 알리는 정정 초안을 만들어 검토와 승인을 거쳐 보낸다. 보고 절차는 회사 기준을 따른다.
- wrong: 작성 기준(승인된 표현, 자료 구성)
  who: 영업 콘텐츠 운영 담당(후보)
  how: 설계사가 자주 고치는 항목을 모아 주마다 검수하고 기준을 고친다.
cases:
- comparison-draft
- script-draft
- no-approved-content
- unverified-design
- unsupported-claim
- advisor-edit
- missing-disclosure
- schedule-message
- design-revised
- sent-draft-superseded
- send-blocked
```

#explain 상품·가입설계 설명 기능 명세 (업무 그룹: 설명·스크립트 생성)

```yaml
okf_version: '0.3'
type: Functional Specification
id: explain
title: 상품·가입설계 설명 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: explanation
principles:
- shared-consultation-record
permissions:
- PRM-C08
- PRM-P042
- PRM-P097
- PRM-A239
- PRM-A240
- PRM-A241
- PRM-A242
- PRM-A243
- PRM-A244
- PRM-A245
- PRM-A246
- PRM-A247
- PRM-A248
- PRM-A249
- PRM-A253
- PRM-D059
- PRM-D060
requirements:
- id: explain.source
  information:
  - design-version
  - coverage-terms
  - disclosure-items
  collaboration:
  - - consultation-preparation
    - design-explanation
  outputs:
  - explanation-basis
  cases:
  - unverified-design
  version: 1
  performer: app.design-system
  handoffs: []
  change:
    current: 보험료, 보장 금액, 한도, 제외사항은 가입설계서, 상품설명서, 약관에 있고 설계사가 그 문서를 보고 설명하는 것으로 봄 (가설). 이번에도 수치와 문구는 공식 원천에서 그대로 가져옴.
  judgments:
    class:
      value: 기존 유지
      basis: 공식 문서와 검증된 설계안의 조회이고 방식이 달라지지 않음.
      confidence: 보통
      confidence_note: 원천을 항목 단위로 조회할 수 있는지 확인 전
      changes_if: 문서가 파일로만 있어 항목 조회가 안 되면 원천 정리가 따로 필요 (Q-explain-01)
      impact: 보통
  questions:
  - id: Q-explain-01
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계서의 보험료·보장 수치와 상품설명서·약관의 제외사항을 항목 단위로 조회하는 길이 있는지, 문서 파일로만 있는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 공식 문서와 검증된 설계안의 조회이고 방식이 달라지지 않음.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: explain.draft
  information:
  - customer-context
  - initial-rationale
  - comparison
  - uw-response
  uses_outputs:
  - explanation-basis
  collaboration:
  - - explain-and-confirm-design
    - primary
  - - revise-design-and-materials
    - reviewable-revision
  - - underwriting-response
    - explanation-impact
  outputs:
  - explanation-draft
  cases:
  - exclusion-plain
  - revised-version-explained
  version: 1
  performer: agent.explain
  handoffs:
  - original
  - compare
  change:
    current: 설계사가 가입설계서와 상품설명서를 보여 주며 말로 풀어 설명하고, 표준 스크립트가 있으면 참고하는 것으로 봄 (가설). 이 고객의 사정에 맞춘 설명은 설계사의 경험에 달려 있음.
    difference: 검증된 설계안 버전의 보험료, 보장, 제외사항과 변경 근거를 이 고객의 니즈와 질문에 맞춰 쉬운 말로 풀어 쓴 설명 초안을 냄. 수치는 원천 값을 그대로 인용하고 문장마다 원천을 붙임. 수정안이나 선심사 회신이 오면 바뀐 부분만 갱신함.
    kpi_path:
    - - customer-understanding
      - explanation-quality
      - 수치와 제외사항을 원천에서 인용하므로 검수 초안에서 누락과 수치 오류가 없는 비율이 오른다.
    - - customer-understanding
      - understanding
      - 고객 사정에 맞춘 쉬운 설명으로 보장·보험료·제외사항 확인 질문을 모두 충족하는 고객이 늘어난다.
    - - channel-productivity
      - coverage-analysis-conversion
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 검수 초안 가운데 필수 안내 누락과 수치 오류가 없는 비율, 설계사가 초안을 고친 비율과 고친 유형, 고객 확인 질문의 충족률.
    needs:
      data:
      - 검증된 설계안 버전과 원천 수치
      - 추천 근거와 변경 근거
      - 고객의 질문과 관심
      control:
      - 검증되지 않은 버전으로 초안을 만들지 않음
      - 수치를 새로 쓰지 않고 인용만 함
      - 보장을 부풀리는 표현을 막는 기준
      habit:
      - 초안을 읽고 자기 말로 고쳐 설명함
      - 고객이 이해했는지 확인 질문을 함
    risks:
    - risk: 쉬운 말로 풀다가 보장 범위가 넓게 읽힘
      alternative: 제외사항과 한도는 승인 문구를 그대로 두고 풀이를 덧붙임
    - risk: 설계사가 초안을 읽지 않고 그대로 전달함
      alternative: 검토를 마쳐야 전달용으로 쓰게 하고 수정률을 평가에 쓰지 않음
  judgments:
    class:
      value: 기존 고도화
      basis: 상품 설명과 표준 스크립트는 있던 것이고, 고객 사정과 설계안 버전에 맞춘 설명 생성이 더해짐.
      confidence: 보통
      confidence_note: 양사 스크립트와 설명 자료의 수준 확인 전
      changes_if: 가입설계서가 고객별 설명문을 이미 자동으로 만들면 차이가 줄어듦 (Q-explain-02)
      impact: 큼
    kpi_path:
      explanation-quality:
        value: 근거 있음
        basis: 지표가 이 요건의 산출물인 설명 초안을 직접 검수함.
        confidence: 보통
        confidence_note: 검수 기준 확인 전
        changes_if: 원문 버전과 대조할 길이 없으면 측정 불가
      understanding:
        value: 기여 근거 약함
        basis: 이해율은 설계사의 설명과 고객의 답에 함께 달려 있음.
        confidence: 낮음
        confidence_note: 초안과 이해율의 관계를 본 자료 없음
        changes_if: 이해 확인 질문을 운영하고 초안을 쓴 건의 충족률이 높으면 근거 있음 (Q-explain-03)
      coverage-analysis-conversion:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      - 의도 3
      basis: 가입설계안의 버전이 여럿이고 고객에게 나가는 설명이라 틀리면 되돌리기 어렵다.
      confidence: 보통
      confidence_note: 설명을 화면에서만 시작하는지 확인 전
      changes_if: 가입설계안 화면 안에서만 시작하면 대상이 하나라 필요 없음으로 둔다.
  questions:
  - id: Q-explain-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 지금 고객 설명에 쓰는 자료(가입설계서, 상품설명서, 표준 스크립트)와 고객별로 고쳐 쓰는 정도를 확인하고 싶습니다.
    status: 열림
  - id: Q-explain-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 설명 뒤 고객이 이해했는지 확인하는 표준 질문이나 절차가 있습니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 가입설계서와 표준 스크립트에 고객별 설명 초안을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 고객 질문, 추천 근거, 약관 문구를 함께 읽어 풀어 씀. 추론과 업무 흐름: 고객 관심에 따라 설명 순서와 깊이가 달라짐. 리스크와 안전: 수치와 제외사항은 인용으로 고정하고 설계사가 검토. 비용과 성과: 표준 스크립트는 고객별 조합을 다 못 담음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 검토 가능한 설계안의 설명을 요청할 때 (협업 요건 explain-and-confirm-design)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 설명 요청과 고쳐 달라는 요청이 대화로 이어짐
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 고객에게 나가는 설명은 설계사가 확인하고 정함 (과제 설명)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 보험 권유·설명 초안이라 필수 안내와 표현 기준의 검토 대상
      question: 설명 초안 생성이 고영향 AI에 해당하는지 준법 담당의 판단이 필요합니다.
      decided: null
      decided_reason: null
- id: explain.disclosure
  information:
  - disclosure-items
  - design-version
  uses_outputs:
  - explanation-draft
  collaboration:
  - - application-preflight
    - disclosure-gap
  outputs:
  - disclosure-check
  cases:
  - missing-disclosure
  version: 1
  performer:
  - rule.disclosure-checklist
  - agent.explain
  handoffs: []
  models:
  - content.disclosure-checklist
  change:
    current: 필수 설명은 상품설명서 교부, 설명 확인 서명, 판매 뒤 모니터링으로 확인하는 것으로 봄 (가설). 설명하기 전에 빠진 항목을 알려 주는 장치는 없을 것으로 봄.
    difference: 설명 초안을 상품별 필수 설명 점검표와 대조해 빠진 항목을 설계사 검토 전에 표시함. 청약 준비에서 설명 근거가 부족하다는 요청이 오면 확인된 설계안의 필수 설명 근거를 제공함.
    kpi_path:
    - - regulatory-and-ai-risk
      - mandatory-disclosure-omissions
      - 초안마다 점검표와 대조해 필수 안내가 빠진 초안이 검수 전에 걸러진다.
    - - regulatory-and-ai-risk
      - disclosure-evidence-completion
      - 설명 근거가 설계안 버전과 함께 남아 청약 전 증빙 확인에 쓰인다.
    measure: 검수 초안 가운데 필수 안내가 빠진 초안의 비율, 점검이 놓친 누락과 잘못 지적한 항목의 수.
    needs:
      data:
      - 상품별 필수 설명 점검표와 승인 문구
      - 설명 초안과 설계안 버전
      control:
      - 점검표의 승인 버전과 적용일 관리
      - 점검 결과 기록
      habit:
      - 누락 표시를 닫기 전에 해당 항목을 설명에 넣음
    risks:
    - risk: 점검을 통과했다는 표시가 설명을 다 했다는 뜻으로 읽힘
      alternative: 점검은 초안의 항목 포함만 본다고 표시하고 설명 증빙은 청약 절차가 따로 확인함
    - risk: 문구가 달라 포함된 항목을 누락으로 지적함
      alternative: 승인 문구와 뜻이 같은지 가려 '확인 필요'로 표시하고 설계사가 닫음
  judgments:
    class:
      value: 기존 고도화
      basis: 필수 설명 점검표와 사후 확인은 있던 것이고, 초안 단계에서 미리 대조하는 방식이 더해짐.
      confidence: 보통
      confidence_note: 양사 점검표의 유무와 형식 확인 전
      changes_if: 점검표가 없으면 점검표를 만드는 일부터 필요 (Q-explain-04)
      impact: 큼
    kpi_path:
      mandatory-disclosure-omissions:
        value: 근거 있음
        basis: 지표가 필수 안내가 빠진 초안의 비율을 직접 셈.
        confidence: 보통
        confidence_note: 점검표가 항목 단위인지 확인 전
        changes_if: 점검표를 항목으로 나누지 못하면 기여 근거 약함
      disclosure-evidence-completion:
        value: 기여 근거 약함
        basis: 증빙 완료는 청약 절차의 서명과 교부 기록이 정하고 이 요건은 근거만 제공.
        confidence: 낮음
        confidence_note: 청약 사전점검이 후보 기능
        changes_if: 설명 근거를 증빙으로 인정하면 근거 있음 (Q-explain-05)
  questions:
  - id: Q-explain-04
    kind: 확인
    company: 회사별
    to: 준법
    text: 상품별 필수 설명 항목을 점검표로 관리하는지, 항목 단위로 나뉘어 있는지, 승인 문구가 정해져 있는지 확인이 필요합니다.
    status: 열림
  - id: Q-explain-05
    kind: 논의
    company: 공통
    to: 준법
    text: 설계사가 검토한 설명과 점검 결과를 필수 설명 증빙의 일부로 쓸지 정해야 합니다.
    options:
    - 참고 자료로만 두고 증빙은 지금 절차대로
    - 증빙의 보조 기록으로 함께 보관
    recommendation: 첫째 안. 증빙은 고객 서명과 교부 기록이 기준이고 초안 점검은 누락을 줄이는 장치로 둠.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 사후 확인 앞에 초안 점검을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '데이터와 맥락: 점검표 항목과 초안 항목의 대조. 추론과 업무 흐름: 경로가 고정. 리스크와 안전: 누락 판정은 일관돼야 하므로 규칙이 유리. 비용과 성과: 문구가 달라진 항목만 뜻 대조가 필요'
      question: 점검표가 항목 단위로 구조화돼 있는지 확인하면 정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 설명 초안이 만들어지거나 고쳐질 때마다 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 초안 작성 뒤 자동으로 이어지고 청약 준비의 근거 요청도 받음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 점검 결과는 내부 표시이고 고객에게 나가지 않음. 누락을 닫는 일은 설계사가 함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 필수 설명 누락은 고객 보호 지표로 관리하는 준법 항목
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 필수 항목 포함 여부 대조
      mode: 규칙
    - step: 문구가 달라진 항목의 뜻 대조
      mode: LLM 판단
    outside_agent:
      reason: 공통 통제
      basis: 필수 설명 항목의 점검은 준법 기준이고 고객별 자료와 콘텐츠도 같은 점검표를 쓴다.
- id: explain.review
  information:
  - design-version
  - customer-context
  uses_outputs:
  - explanation-draft
  - disclosure-check
  collaboration:
  - - explain-and-confirm-design
    - primary
  outputs:
  - reviewed-explanation
  cases:
  - edited-by-advisor
  - version-changed-after-review
  version: 1
  performer:
  - app.work-screen
  - 사람
  handoffs:
  - approval
  - translation
  change:
    current: 설계사가 회사가 승인한 표준 자료를 골라 그대로 쓰므로 건별 검토 절차는 따로 없는 것으로 봄 (가설).
    difference: 설명 초안과 점검 결과를 설계안과 함께 설계사에게 검토용으로 제시하고, 설계사가 고치고 승인한 판을 설계안 버전에 묶어 고정함. 승인본만 고객 설명과 다국어 번역의 원문이 됨.
    kpi_path:
    - - regulatory-and-ai-risk
      - confirmed-mis-selling-complaints
      - 설계사가 검토한 설명만 고객에게 나가 틀린 수치나 누락이 고객에게 닿기 전에 걸러진다.
    measure: 고객에게 전달된 설명 가운데 설계사 승인 기록이 있는 비율, 승인 뒤 설계안 버전이 바뀌었는데 예전 설명이 쓰인 건수.
    needs:
      data:
      - 설명 초안과 점검 결과
      - 승인한 사람과 시각
      - 설계안 버전
      control:
      - 승인 전 초안은 고객 전달과 번역에 쓰지 못함
      - 설계안 버전이 바뀌면 승인본을 무효로 표시
      habit:
      - 초안을 읽고 고친 뒤 승인함
    risks:
    - risk: 승인이 형식적인 누르기가 됨
      alternative: 누락 표시가 남아 있으면 승인 전에 다시 보여 주고 표본 검수에서 승인본을 대조함
    - risk: 검토 단계가 늘어 설계사가 초안을 쓰지 않음
      alternative: 고친 부분만 다시 점검하고 승인은 한 번으로 끝냄
  judgments:
    class:
      value: 기존 고도화
      basis: 승인된 표준 자료를 골라 쓰던 일이 건별 초안의 검토와 승인으로 바뀜.
      confidence: 보통
      confidence_note: 지금 고객 전달 자료의 승인 절차 확인 전
      changes_if: 건별 자료에 준법 사전 승인이 필요하면 승인권자가 설계사에서 바뀜 (Q-explain-06)
      impact: 큼
    kpi_path:
      confirmed-mis-selling-complaints:
        value: 기여 근거 약함
        basis: 민원은 판매 과정 전체의 결과이고 검토 한 단계의 효과를 가르기 어려움.
        confidence: 낮음
        confidence_note: 민원 연결 자료 확인 전
        changes_if: 민원 사유를 설명 오류와 그 밖으로 나눠 볼 자료가 있으면 근거 있음
  questions:
  - id: Q-explain-06
    kind: 논의
    company: 회사별
    to: 준법
    text: AI가 만든 고객별 설명을 고객에게 전달할 때 설계사 검토만으로 충분한지, 준법 사전 승인이 필요한 범위가 있는지 정해야 합니다.
    options:
    - 설계사 검토로 전달
    - 승인된 문구 조합만 설계사 검토로 전달하고 그 밖은 준법 사전 승인
    - 모든 고객별 설명에 준법 사전 승인
    recommendation: 둘째 안. 수치와 제외사항이 승인 문구의 인용이면 설계사 검토로 충분하고 새 표현은 사전 승인이 안전함.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 초안 검토와 승인본 고정은 새로 생기는 절차 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '데이터와 맥락: 초안, 점검 결과, 승인 상태는 정형 정보. 추론과 업무 흐름: 제시, 수정, 승인, 고정의 순서가 고정. 리스크와 안전: 승인 기록은 일관돼야 함. 비용과 성과: 화면 흐름으로 충분'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 초안을 열어 검토할 때
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 설계안과 설명을 나란히 검토
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 고객에게 나가는 설명은 설계사가 확인하고 정함 (과제 설명)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객 전달 자료의 승인 절차
      question: 준법 사전 승인 범위(Q-explain-06)가 정해져야 합니다.
      decided: null
      decided_reason: null
information:
  design-version:
  - quote
  coverage-terms:
  - coverage
  disclosure-items:
  - rule
  initial-rationale:
  - recommendation-record
  comparison:
  - quote
  uw-response:
  - uw
  customer-context:
  - case
outputs:
  explanation-basis:
  - content
  explanation-draft:
  - content
  disclosure-check:
  - content
  reviewed-explanation:
  - disclosure-record
information_change:
  design-version:
    current: 검증된 보험료와 보장 금액은 가입설계서에 있음 (가설).
    difference: 설명마다 쓴 설계안 버전을 함께 남김.
  coverage-terms:
    current: 보장 범위, 한도, 제외사항은 약관과 상품설명서에 있음 (가설).
  disclosure-items:
    current: 상품별 필수 설명 항목과 승인 문구는 준법이 관리하는 점검표에 있을 것으로 봄 (가설).
  initial-rationale:
    current: 추천 이유는 설계사 머릿속에 있고 기록되지 않음 (가설).
    difference: 최초 가입설계 추천이 니즈별 추천 근거를 넘김.
  comparison:
    current: 두 설계안의 차이는 설계사가 직접 찾거나 비교 출력물로 봄 (가설).
    difference: 설계안 조정·비교가 차이와 변경 근거를 넘김.
  uw-response:
    current: 선심사 회신 조건은 설계사가 읽고 고객에게 말로 전함 (가설).
    difference: 건에 연결된 회신 조건을 받아 설명을 갱신함.
  customer-context:
    current: 고객의 질문과 관심은 설계사가 기억하거나 메모에 남김 (가설).
    difference: 상담 건 기록에서 상담 목적, 고객 질문, 확인된 니즈를 받음.
judgments:
  information:
    design-version:
      value: 기존 고도화
      basis: 설계안은 있던 정보이고 설명과 버전의 묶음이 더해짐.
      confidence: 보통
      confidence_note: 가입설계 시스템의 버전 관리 수준 확인 전
      changes_if: 가입설계서에 버전이 남지 않으면 버전 식별부터 필요
    coverage-terms:
      value: 기존 유지
      basis: 공식 문서.
      confidence: 보통
      confidence_note: 항목 단위 조회 가능 여부 확인 전
      changes_if: 문서 파일로만 있으면 원천 정리가 필요
    disclosure-items:
      value: 기존 유지
      basis: 회사에 이미 있을 것으로 본 점검표 (102 설계 D-08).
      confidence: 보통
      confidence_note: 점검표의 유무와 형식 확인 전
      changes_if: 점검표가 없으면 새로 만드는 자료가 됨
    initial-rationale:
      value: 신규
      basis: 니즈와 담보를 짝지은 추천 근거는 없던 정보.
      confidence: 보통
      confidence_note: 권유 사유 양식 확인 전
      changes_if: 권유 사유가 이미 니즈 단위로 남으면 기존 고도화
    comparison:
      value: 기존 고도화
      basis: 비교 출력은 있던 것이고 차이마다 붙은 변경 근거가 더해짐.
      confidence: 보통
      confidence_note: 양사 비교 출력물 확인 전
      changes_if: 비교 기능이 없으면 신규
    uw-response:
      value: 기존 고도화
      basis: 회신은 있던 정보이고 건에 연결된 조건 항목이 더해짐.
      confidence: 낮음
      confidence_note: 회신 형식 확인 전
      changes_if: 회신이 정형 항목으로 오면 연결만으로 충분
    customer-context:
      value: 기존 고도화
      basis: 활동 기록은 있던 정보이고 상담 건 단위의 질문과 관심 정리가 더해짐.
      confidence: 낮음
      confidence_note: 양사 활동 기록의 구조 확인 전
      changes_if: 상담 건 단위 기록이 이미 있으면 기존 유지
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 검증된 설계안의 수치와 원문, 고객의 사정을 쓴다 (요건 source, draft).
      추론과 업무 흐름: 수치 확인, 초안, 필수 설명 점검, 설계사 승인의 순서가 정해져 있다 (4절).
      리스크와 안전: 고객에게 나가는 설명이다. 수치는 원천에서 인용하고 점검은 규칙이, 승인은 설계사가 한다 (요건 disclosure, review).
      비용과 성과: 설명 문장만 LLM이 맡는다.
    confidence: 보통
    confidence_note: 설명 양식이 상품마다 정해져 있는지 모름
    changes_if: 설명을 승인된 문구의 조합으로만 내면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 설명 초안의 수치나 표현
  who: 담당 설계사
  how: 검토 화면에서 고치고 승인한다. 수치가 원천과 다르면 초안을 쓰지 않고 운영 담당에게 알린다.
- wrong: 필수 설명 점검이 놓치거나 잘못 지적함
  who: 준법 담당과 기능 운영 담당
  how: 표본 검수에서 점검표와 대조하고 점검표나 대조 기준을 고친다.
- wrong: 승인 뒤 설계안이 바뀌어 설명이 낡음
  who: 담당 설계사
  how: 무효로 표시된 승인본을 새 버전의 초안으로 다시 받아 검토한다.
cases:
- unverified-design
- exclusion-plain
- revised-version-explained
- missing-disclosure
- edited-by-advisor
- version-changed-after-review
```

#front 요청 이해와 다음 행동 제안 기능 명세 (업무 그룹: 영업활동 관리 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: front
title: 요청 이해와 다음 행동 제안 기능 명세
status: draft
version: 1
updated: '2026-11-17'
work_group: activity-management
principles:
- advisor-context-and-intent
- proactive-suggestion-timing
permissions:
- PRM-C03
- PRM-C05
- PRM-C08
- PRM-C12
- PRM-C13
- PRM-A286
- PRM-A287
- PRM-A288
- PRM-A289
- PRM-A290
- PRM-A291
- PRM-A292
- PRM-A293
- PRM-P135
- PRM-P136
- PRM-P137
- PRM-P138
- PRM-P139
- PRM-D072
- PRM-D073
- PRM-D074
- PRM-D075
- PRM-D076
requirements:
- id: front.understand
  information:
  - utterance
  - recent-context
  - case-candidates
  collaboration:
  - - advisor-request-routing
    - primary
  - - advisor-request-routing
    - other-request
  outputs:
  - request-reading
  cases:
  - same-words-different-work
  - two-jobs-one-request
  - lookup-hidden-intent
  version: 1
  performer: agent.front
  models:
  - model.request-interpretation
  handoffs:
  - utterance
  - request
  - inquiry
  change:
    current: 설계사의 말은 기능마다 자기 범위 안에서만 해석하고, 어느 기능으로 갈지는 설계사가 화면을 골라 정할 것으로 봄 (가설). 대화 창구는 관계도의 이름과 협업 요건 하나에만 있음.
    difference: 설계사의 말을 요청 종류에 맞춰 갈 수 있는 기능을 꼽고 맞는 기능으로 잇는다. 한 말에 일이 둘이면 둘로 나눠 각각 잇는다. 조회는 되묻지 않고 답부터 하게 하고, 말 자체가 모호하면 답 안에서 기준을 밝히고 다른 기준의 값을 함께 보이게 한다. 숫자는 맡은
      기능의 계산을 그대로 쓴다.
    kpi_path:
    - - work-efficiency
      - admin-time
      - 말로 요청하면 맞는 기능으로 바로 이어져 화면을 찾아다니는 시간이 준다.
    - - integration-and-it-cost
      - retry-rate
      - 요청을 처음에 맞게 알아들으면 다시 묻고 다시 시키는 일이 준다.
    measure: 표본 발화에서 갈 기능을 맞게 이은 비율, 조회에 되묻지 않고 답한 비율, 설계사가 다른 기능으로 고쳐 간 비율. 표본과 기준은 고객사 확인 전
    needs:
      data:
      - 요청 종류 목록
      - 설계사의 말과 지금 보던 화면
      - 진행 중인 상담 건
      control:
      - 다른 설계사 개인의 실적을 묻는 말에 집계만 답하는 기준
      - 숫자를 모델이 만들지 않고 맡은 기능의 계산을 쓰는 기준
      habit:
      - 설계사가 고객 이름이나 상담 건을 말에 넣는다
    risks:
    - risk: 요청을 엉뚱한 기능으로 이어 설계사가 다시 말해야 한다
      alternative: 갈 수 있는 기능이 여럿이면 가장 그럴듯한 답을 먼저 하고 다른 갈 곳을 함께 보인다
    - risk: 모든 말에 창구가 끼어 화면보다 느려진다
      alternative: 한 기능 안에서 끝나고 대상이 하나인 요청은 그 기능으로 바로 넘긴다 (분류 틀 10장)
  judgments:
    class:
      value: 신규
      basis: 말을 받아 어느 기능으로 갈지 가리는 일을 맡은 곳이 지금 없음 (참고 문서 1절). Ben이 가설로 세우기로 정함 (2026-11-17 00:28).
      confidence: 낮음
      confidence_note: 실제 발화 표본이 없는 가설
      changes_if: 설계사가 화면에서만 일하고 말로 요청하지 않는다고 확인되면 요건을 줄임 (Q-front-01)
      impact: 큼
    kpi_path:
      admin-time:
        value: 기여 근거 약함
        basis: 화면을 찾는 시간이 준다는 것은 원본에 근거가 없는 가설입니다.
        confidence: 낮음
        confidence_note: 반복 업무의 실작업 시간에서 화면 찾기가 차지하는 몫을 모름
        changes_if: 실작업 시간 조사에서 화면 찾기의 몫이 작으면 경로를 뺍니다.
      retry-rate:
        value: 근거 있음
        basis: 요청을 잘못 알아들으면 다시 시키게 되어 재시도 발생률과 바로 이어집니다.
        confidence: 낮음
        confidence_note: 재시도를 어떻게 셀지 정해지지 않은 가설
        changes_if: 재시도 지표가 시스템 오류만 세면 경로를 뺍니다.
  questions:
  - id: Q-front-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 업무 중 궁금한 것과 부탁할 것을 지금 누구에게 어떻게 묻는지(헬프데스크, 관리자, 메신저, 시스템 검색), 가장 잦은 요청이 무엇인지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 말을 받아 기능으로 잇는 창구는 Project W Day1에서 새로 만드는 것으로 봄 (참고 문서 1절). 고객사의 기존 챗봇 유무는 확인 전
      question: 기존 헬프데스크 챗봇이 있으면 기존 시스템 개선으로 볼지 확인이 필요합니다 (Q-front-01).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 짧고 대상을 다 말하지 않는 자유 문장을 읽어야 함. 추론과 업무 흐름: 한 말이 여러 기능으로 갈릴 수 있고 일이 둘이면 나눠야 함. 리스크와 안전: 숫자는 맡은 기능이 계산하고 조회는 답부터 함. 비용과 성과: 말마다 돌아 지연이
        짧아야 함'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 업무상 요구는 설계사가 말하면 바로 맞는 기능의 답이 나오는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 설계사가 말이나 글로 요청함. 업무 화면의 입력창으로 받을지는 확인 전
      question: 대화를 업무 화면 안의 입력창으로 받을지 따로 두는 창으로 받을지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 잇는 일 자체는 고객에게 나가지 않고 설계사가 바로 고칠 수 있음. 대가가 큰 요청은 대상 가리기와 되묻기가 확인을 받음'
      question: 조회가 아닌 요청도 확인 없이 이을지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 고객에게 직접 영향을 주는 결정이 없음. 다른 설계사 개인의 실적을 묻는 말에 집계만 답하는 기준은 권한 규칙을 따름
      question: null
      decided: null
      decided_reason: null
- id: front.resolve-target
  information:
  - customer-candidates
  - case-candidates
  - design-versions
  - recent-context
  uses_outputs:
  - request-reading
  collaboration:
  - - advisor-request-routing
    - ask-back
  - - advisor-request-routing
    - revise-design
  outputs:
  - confirm-question
  - request-reading
  cases:
  - two-designs-one-customer
  - same-name-customers
  - change-without-confirm
  version: 1
  performer:
  - rule.ask-back-criteria
  - agent.front
  models:
  - model.request-interpretation
  handoffs:
  - reply
  change:
    current: 말이 가리키는 고객, 상담 건, 가입설계안의 버전은 설계사가 화면에서 직접 골라 정할 것으로 봄 (가설). 말로 요청했을 때 대상이 여럿이면 어떻게 하는지 정한 곳이 없음.
    difference: 말이 가리킬 수 있는 고객, 상담 건, 가입설계안의 버전, 기간과 범위의 후보를 찾는다. 변경, 확정, 발송처럼 틀리면 되돌리기 어려운 요청은 대상이 여럿이면 확인을 받고, 최근 맥락이 하나를 가리키면 한 번에 묻는다. 확인 전에는 아무것도 바꾸지 않는다. 조회는
      후보가 너무 많을 때만 좁혀 달라고 한다.
    kpi_path:
    - - integration-and-it-cost
      - retry-rate
      - 대상을 처음에 맞게 가리면 잘못 바꾼 것을 되돌리고 다시 시키는 일이 준다.
    measure: 표본 발화에서 대상을 맞게 가린 비율, 확인 없이 바꾼 건수(0이어야 함), 요청 하나에 되물은 횟수. 표본과 기준은 고객사 확인 전
    needs:
      data:
      - 담당 고객과 동명이인
      - 진행 중인 상담 건
      - 가입설계안과 버전 번호
      - 방금 연 상담 건과 화면
      control:
      - 확인을 받는 요청의 범위(변경, 확정, 발송)
      - 되묻는 기준의 승인과 변경 절차
      habit:
      - 설계사가 확인 질문에 답한 뒤에 진행을 기다린다
    risks:
    - risk: 흔한 이름의 다른 고객을 가리킨다
      alternative: 이름이 같은 고객은 생년 같은 구분을 붙여 따로 보이고 추정으로 고르지 않는다
    - risk: 되묻는 일이 잦아 설계사가 창구를 쓰지 않는다
      alternative: 조회는 되묻지 않고, 확인은 한 번에 묻는 말로 한다
  judgments:
    class:
      value: 신규
      basis: 말로 한 요청의 대상을 가리고 되물을지 정하는 기준이 지금 없음 (참고 문서 2절 장면 1, 3절).
      confidence: 낮음
      confidence_note: 가상 장면에 기댄 가설
      changes_if: 변경을 화면에서만 받기로 하면 요건을 줄임 (Q-request-interpretation-02)
      impact: 큼
    kpi_path:
      retry-rate:
        value: 근거 있음
        basis: 대상을 잘못 가리면 되돌리고 다시 시키게 되어 재시도와 바로 이어집니다.
        confidence: 낮음
        confidence_note: 재시도를 어떻게 셀지 정해지지 않은 가설
        changes_if: 재시도 지표가 시스템 오류만 세면 경로를 뺍니다.
  questions:
  - id: Q-front-02
    kind: 확인
    company: 회사별
    to: IT
    text: 담당 고객의 동명이인, 한 고객의 상담 건과 가입설계안의 버전을 설계사 기준으로 조회할 수 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 말로 한 요청의 대상을 가리는 일은 새로 만드는 것으로 봄
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 말과 후보 목록을 함께 읽어 무엇을 물을지 정해야 함. 추론과 업무 흐름: 후보 찾기와 되물을지의 판정은 정해진 기준이고 묻는 말만 상황에 맞춰 만듦. 리스크와 안전: 되물을지를 모델에 맡기지 않고 기준으로 정함 (참고 문서 5절 REVOIR).
        비용과 성과: 확인은 한 번'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 업무상 요구는 요청한 자리에서 대상이 정해지는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 요청 이해와 같은 대화 안에서 이어짐
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 변경, 확정, 발송은 설계사가 대상을 확인한 뒤에만 진행함. 확인 전에는 아무것도 바꾸지 않음 (참고 문서 3절 운영 원칙)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 확인을 받는 절차 자체는 일반 업무 통제로 봄. 바뀌는 대상의 검증은 맡은 기능의 통제를 따름
      question: 변경과 발송 전에 받은 확인을 기록으로 남겨야 하는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 대상 후보 찾기
      mode: 일반 애플리케이션
      human: 자동 실행
    - step: 되물을지 정하기
      mode: 규칙
      human: 자동 실행
    - step: 확인 질문 만들고 확인받기
      mode: LLM 판단
      human: 제안 후 승인
- id: front.context
  information:
  - recent-context
  - habit
  - today-schedule
  - case-candidates
  collaboration:
  - - advisor-request-routing
    - primary
  outputs:
  - narrowed-candidates
  cases:
  - context-within-window
  - context-too-old
  - habit-monthly-premium
  version: 1
  performer:
  - rule.context-window
  - agent.front
  models:
  - model.request-interpretation
  handoffs:
  - utterance
  change:
    current: 설계사가 방금 연 상담 건이나 화면은 요청을 해석하는 데 쓰이지 않을 것으로 봄 (가설). 설계사의 평소 습관을 기억하는 곳은 없음.
    difference: 방금 대화, 방금 연 상담 건과 화면, 오늘 일정, 평소 습관을 단서로 대상 후보를 좁힌다. 기억은 후보를 좁히는 데만 쓰고 의도를 단정하는 데 쓰지 않는다. 유효 시간이 지난 맥락은 쓰지 않는다. 쓴 단서를 설계사에게 보인다.
    kpi_path: []
    measure: 맥락으로 좁힌 후보가 설계사의 확인과 맞은 비율, 유효 시간이 지난 맥락을 쓴 건수(0이어야 함). 기준은 고객사 확인 전
    needs:
      data:
      - 방금 연 상담 건과 화면
      - 오늘 일정과 최근 활동
      - 설계사가 고친 기준과 자주 쓰는 표현
      control:
      - 기억을 후보를 좁히는 데만 쓰는 기준
      - 작업 맥락의 유효 시간과 보존 기간
      - 개인 습관을 설계사가 보고 고치고 지우는 방법
      habit:
      - 설계사가 요청하기 전에 해당 상담 건을 열어 본다
    risks:
    - risk: 방금 본 것이 요청의 대상이라고 넘겨짚는다
      alternative: 좁힌 후보는 앞에 둘 뿐이고 변경과 확정은 확인을 받는다
    - risk: 설계사가 자기 행동이 기억되는 것을 꺼린다
      alternative: 쓴 단서를 보이고 개인 습관은 본인이 켜고 끄고 지울 수 있게 한다 (기억 통제 기준 MEM-07)
  judgments:
    class:
      value: 신규
      basis: 최근 맥락으로 후보를 좁히는 기능과 그 기억을 다루는 기준이 지금 없음 (참고 문서 4절).
      confidence: 낮음
      confidence_note: 기억의 범위가 정해지지 않은 가설
      changes_if: 고객사가 기억을 두지 않기로 하면 대화 안의 단서만 쓰도록 줄임 (Q-front-11)
      impact: 큼
    no_kpi:
      value: 잇지 않음
      basis: 후보를 좁히는 일은 요청 이해와 대상 가리기의 지표에 함께 드러난다고 본다.
      confidence: 보통
      confidence_note: 따로 재는 지표가 지표 문서에 없음
      changes_if: 이 요건을 직접 재는 지표가 지표 문서에 생기면 잇는다.
  questions:
  - id: Q-front-03
    kind: 확인
    company: 회사별
    to: IT
    text: 설계사가 방금 연 상담 건과 화면, 오늘 일정을 지금 시스템이 남기는지, 남긴다면 어디에 얼마나 두는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 작업 맥락과 개인 습관을 요청 해석에 쓰는 일은 새로 만드는 것으로 봄
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 방금 연 상담 건과 일정은 정형 정보. 추론과 업무 흐름: 유효 시간 안의 맥락이 후보 하나를 가리키는지는 정해진 조건. 리스크와 안전: 기억으로 의도를 단정하지 않으려면 같은 조건에 같은 결과가 나와야 함 (넘겨짚을 수 있다는 가설은 참고 문서 5절 When to Act, 같은 결과가 나와야 한다는 것은 기획 담당의 추론). 비용과 성과: 말마다 돌아 규칙이 저렴'
      question: 개인 습관을 말에서 읽어 내는 일은 LLM 판단이 필요한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 업무상 요구는 요청을 해석하는 그 자리에서 단서를 쓰는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 요청 이해와 대상 가리기가 부름. 설계사가 직접 여는 화면이 없음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 좁힌 후보는 다음 판단의 입력이고 그 자체로 아무것도 바꾸지 않음. 쓴 단서는 설계사에게 보임'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 작업 맥락과 개인 습관은 설계사에 대한 기록이라 범위, 보존, 열람의 검토가 필요해 보임
      question: 기억의 범위와 보존 기간을 준법감시가 확인해 주세요 (Q-front-11).
      decided: null
      decided_reason: null
- id: front.keep-checks
  information:
  - design-versions
  - recent-context
  uses_outputs:
  - request-reading
  - confirm-question
  collaboration:
  - - advisor-request-routing
    - revise-design
  - - advisor-request-routing
    - first-design
  outputs:
  - verification-request
  cases:
  - confirmed-then-rule-fail
  version: 1
  performer:
  - rule.keep-checks
  - agent.front
  handoffs:
  - inquiry
  change:
    current: 설계사가 화면에서 고른 대상은 맡은 기능이 정해진 검증을 거칠 것으로 봄 (가설). 말로 확인받은 요청에 검증을 어떻게 할지는 정한 곳이 없음.
    difference: 설계사가 대상을 확인해 준 요청도 보험료와 상품 규칙, 가입 조건, 필수 설명 점검 같은 시스템 검증을 그대로 거치게 넘긴다. 확인을 받았다는 이유로 검증을 건너뛰거나 줄이지 않는다. 검증에서 걸리면 확인받은 내용과 함께 설계사에게 알린다.
    kpi_path: []
    measure: 확인받은 요청 가운데 정해진 검증을 모두 거친 비율(전부여야 함), 검증에서 걸린 건수. 기준은 고객사 확인 전
    needs:
      data:
      - 요청 종류마다 거쳐야 하는 검증의 목록
      control:
      - 확인받은 요청에도 줄일 수 없는 검증의 목록
      - 검증에서 걸렸을 때 알리는 방식
      habit: []
    risks:
    - risk: 확인을 받았다는 이유로 설계사와 시스템이 결과를 덜 살핀다
      alternative: 확인과 검증을 따로 두고 검증 결과를 확인 내용 옆에 보인다 (참고 문서 5절 Is That Clear)
  judgments:
    class:
      value: 신규
      basis: 확인받은 요청의 검증을 줄이지 않는다는 요건이 지금 없음. 되묻는 질문을 받은 사람이 답을 덜 살폈다는 실험이 있음 (참고 문서 5절 Is That Clear).
      confidence: 보통
      confidence_note: 일상 과제 실험이고 보험 업무의 결과는 없음
      changes_if: 맡은 기능이 진입 경로와 무관하게 늘 같은 검증을 한다고 확인되면 요건을 그 기능의 검증에 맡김
      impact: 보통
    no_kpi:
      value: 잇지 않음
      basis: 통제를 지키는 요건이라 성과 지표에 잇지 않는다.
      confidence: 보통
      confidence_note: 통제 증빙의 지표에 이을지는 정해지지 않음
      changes_if: 이 요건을 직접 재는 지표가 지표 문서에 생기면 잇는다.
  questions:
  - id: Q-front-04
    kind: 확인
    company: 공통
    to: 준법
    text: 설계사가 대상을 직접 확인한 변경이나 발송에도 생략할 수 없는 검증(보험료와 상품 규칙, 필수 설명 점검, 수신 동의)의 목록을 확인해 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 말로 확인받은 요청을 검증으로 넘기는 일은 새로 만드는 것으로 봄
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 요청 종류와 거칠 검증은 정해진 짝. 추론과 업무 흐름: 정해진 검증으로 넘기기만 함. 리스크와 안전: 건너뛸 수 없어야 하므로 규칙이 맞음. 비용과 성과: 넘기는 일이라 부담이 작음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 업무상 요구는 확인을 받은 그 자리에서 검증으로 넘어가는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 대상 가리기와 되묻기 뒤에 이어지고 맡은 기능의 검증을 부름
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 검증으로 넘기는 일은 막는 쪽으로만 작동함. 검증의 판정은 맡은 기능과 규칙이 함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 보험료와 상품 규칙, 필수 설명 점검은 준법 기준이라 줄일 수 없는 목록의 확인이 필요해 보임
      question: 줄일 수 없는 검증의 목록을 준법감시가 확인해 주세요 (Q-front-04).
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 보험료와 상품 규칙, 필수 설명 점검은 다른 기능과 시스템도 같이 부르는 판정이고 이 기능이 건너뛸 수 없다.
- id: front.next-action
  information:
  - case-state
  - today-schedule
  - pending-proposals
  - prior-reactions
  - recent-context
  collaboration:
  - - work-priority-and-timing
    - proposal-selection
  outputs:
  - next-proposal
  cases:
  - reply-arrived-while-busy
  - lookup-no-proposal
  - skipped-three-times
  - contact-proposal-kept
  version: 1
  performer:
  - rule.next-action-table
  - agent.front
  models:
  - model.next-action
  handoffs:
  - proactiveCandidate
  - prompt
  - reply
  change:
    current: 가입설계안 확정 뒤의 점검, 선심사 회신 뒤의 조정, 약속 뒤의 일정 같은 다음 단계는 설계사가 기억해 챙길 것으로 봄 (가설). 먼저 제안하는 것은 접촉 추천의 고객 연락뿐임.
    difference: 상담 건에 사건이 생기면 전이표에서 다음 행동을 찾고, 접촉 추천이 만든 고객 연락 제안과 함께 놓아 지금 보일 한두 개를 고른다. 설계사가 상담 중이면 띄우지 않고 목록에 둔다. 조회로 끝난 일, 설계사 재량인 일, 이미 하는 중인 일에는 제안하지 않는다. 고객
      연락 제안의 내용과 순위는 접촉 추천이 정한 그대로 둔다. 같은 고객의 제안이 겹치면 하나로 묶어 보인다. 설계사가 받거나 미루거나 넘긴다.
    kpi_path:
    - - advisor-execution
      - proactive-timing-accuracy
      - 다음 단계를 맞는 때에 알리면 지금 제안할지 기다릴지의 판단이 맞는 비율이 오른다.
    - - advisor-execution
      - proactive-reason-fit
      - 제안에 사건과 기한을 이유로 붙이면 제안과 보류의 근거가 맞는 비율이 오른다.
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 약속과 회신 기한을 먼저 알리면 약속한 후속 업무를 기한 안에 하는 비율이 오른다.
    measure: 제안한 다음 행동을 설계사가 받은 비율과 넘긴 비율, 상담 중에 띄운 건수(0이어야 함), 제안하지 않아 멈춘 건의 표본. 기준은 고객사 확인 전
    needs:
      data:
      - 상담 건의 상태와 사건
      - 약속과 기한
      - 다른 기능이 만든 선제안
      - 지난 제안에 대한 설계사의 반응
      control:
      - 제안 수락률을 평가에 쓰지 않고 관리자가 건별 수락 여부를 보지 않는 기준 (PRM-C01, PRM-C02)
      - 한 번에 보이는 제안의 수
      - 전이표의 승인과 변경 절차
      habit:
      - 설계사가 제안을 받거나 미루거나 넘긴 것을 그 자리에서 표시한다
    risks:
    - risk: 제안이 잦아 지시로 느껴지고 설계사가 알림을 끈다
      alternative: 네 기준 가운데 둘 이상에 해당할 때만 제안하고 한 번에 한두 개만 보인다
    - risk: 다음 행동을 먼저 정해 주는 것이 위촉 계약의 지휘·감독으로 보인다
      alternative: 모든 제안은 넘겨도 불이익이 없고 수락 여부를 평가와 관리자 화면에 쓰지 않는다
    - risk: 접촉 추천과 같은 판단을 두 곳에서 한다
      alternative: 고객 연락 제안은 접촉 추천이 만들고 이 요건은 함께 놓고 고르기만 한다 (협업 요건 work-priority-and-timing)
  judgments:
    class:
      value: 신규
      basis: 업무 흐름의 다음 단계를 먼저 알리고 여러 제안을 고르는 곳이 지금 없음 (참고 문서 1절).
      confidence: 낮음
      confidence_note: 전이표와 기준이 가상인 가설
      changes_if: 설계사가 다음 단계를 빠뜨리지 않는다고 확인되면 목록 표시만 남김 (Q-front-05)
      impact: 큼
    kpi_path:
      proactive-timing-accuracy:
        value: 근거 있음
        basis: 지금 띄울지 목록에 둘지를 정하는 일이 이 지표가 재는 판단입니다.
        confidence: 낮음
        confidence_note: 지표가 접촉 추천의 제안만 세는지 확인 전
        changes_if: 지표의 대상이 고객 연락 제안뿐이면 경로를 뺍니다.
      proactive-reason-fit:
        value: 근거 있음
        basis: 제안마다 사건과 기한을 이유로 붙입니다.
        confidence: 낮음
        confidence_note: 지표가 접촉 추천의 제안만 세는지 확인 전
        changes_if: 지표의 대상이 고객 연락 제안뿐이면 경로를 뺍니다.
      follow-up-promise-fulfillment:
        value: 기여 근거 약함
        basis: 기한을 먼저 알리는 것이 이행률을 올린다는 근거가 원본에 없는 가설입니다.
        confidence: 낮음
        confidence_note: 알림과 이행의 관계를 보인 자료가 없음
        changes_if: 고객사에 관련 자료가 있으면 근거 있음으로 올립니다.
  questions:
  - id: Q-front-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 가입설계안 확정 뒤, 선심사 회신 뒤, 상담에서 약속한 뒤에 설계사가 자주 빠뜨리는 다음 단계가 무엇인지 알려 주세요.
    status: 열림
  - id: Q-front-06
    kind: 논의
    company: 공통
    to: 준법
    text: 업무의 다음 단계를 시스템이 먼저 제안하는 일이 위촉 계약에서 지휘·감독으로 보일 수 있는지 정해야 합니다.
    options:
    - 모든 제안을 넘길 수 있고 수락 여부를 남기지 않으면 문제없다
    - 고객 연락과 기한이 걸린 일만 제안하고 나머지는 설계사가 열어 볼 때만 보인다
    recommendation: 모든 제안을 넘길 수 있게 하고 수락 여부는 평가와 관리자 화면에 쓰지 않는다. 고객사 법무의 의견을 받는다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 업무 흐름의 다음 단계 제안은 새로 만드는 것으로 봄 (참고 문서 1절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 사건, 기한, 다른 기능의 제안, 설계사가 하는 일을 함께 읽어야 함. 추론과 업무 흐름: 다음 행동은 전이표로 찾고 여러 제안 가운데 고르는 일만 상황 판단이 필요. 리스크와 안전: 띄울지의 판정은 규칙으로 두고 설계사가 넘길 수 있음.
        비용과 성과: 사건이 생길 때만 돎'
      question: 여러 제안을 고르는 일이 정해진 순서로 충분한지 확인하면 규칙으로 바꿀 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 업무상 요구는 확정, 회신 도착, 약속 생성, 기한 도래 같은 사건이 생기면 그 건을 바로 보는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담 건의 사건과 다른 기능의 선제안에서 들어오고 결과는 설계사의 알림과 목록으로 감
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 제안은 설계사가 받거나 미루거나 넘김. 넘겨도 불이익이 없음 (공통 규칙 PRM-C12)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 다음 행동을 먼저 제안하는 일이 위촉 계약의 지휘·감독으로 보일 수 있어 검토가 필요해 보임 (권한의 규제 G-01)
      question: 먼저 제안하는 범위를 준법감시와 법무가 확인해 주세요 (Q-front-06).
      decided: null
      decided_reason: null
    split:
    - step: 전이표에서 다음 행동 찾기
      mode: 규칙
      human: 자동 실행
    - step: 여러 제안을 함께 놓고 고르기
      mode: LLM 판단
      human: 제안 후 승인
    - step: 지금 띄울지 목록에 둘지 정하기
      mode: 규칙
      human: 자동 실행
- id: front.reaction-record
  information:
  - pending-proposals
  - prior-reactions
  uses_outputs:
  - next-proposal
  collaboration:
  - - advisor-decision-and-execution
    - record-decision
  outputs:
  - reaction-record
  cases:
  - proposal-deferred
  version: 1
  performer:
  - app.case-record
  - agent.front
  handoffs:
  - reaction
  change:
    current: 접촉 추천의 수락·수정·보류는 판단 기록에 남기기로 돼 있고, 업무 흐름의 제안은 없어서 그 반응도 남지 않음.
    difference: 다음 행동 제안을 설계사가 받았는지, 미뤘는지, 넘겼는지를 상담 건 기록에 남긴다. 이 기록으로 전이표와 기준값을 고친다. 반응 기록은 설계사 평가에 쓰지 않고 관리자가 건별로 보지 못한다.
    kpi_path: []
    measure: 제안 가운데 반응이 기록된 비율, 반응 기록으로 고친 전이표의 줄 수. 기준은 고객사 확인 전
    needs:
      data:
      - 제안과 반응의 짝
      - 제안 당시의 사건과 이유
      control:
      - 반응 기록을 평가, 위촉, 수수료에 쓰지 않는 기준 (PRM-C03)
      - 관리자가 건별 반응을 보지 못하게 하는 조회 제한
      - 반응 기록의 보존 기간
      habit: []
    risks:
    - risk: 넘긴 기록이 남는다는 이유로 설계사가 제안을 억지로 받는다
      alternative: 넘겨도 불이익이 없다는 점을 화면에 적고 반응 기록을 평가와 관리자 화면에 쓰지 않는다
  judgments:
    class:
      value: 신규
      basis: 업무 흐름 제안의 반응을 남기는 곳이 지금 없음. 상담 건 플라이휠의 쌓이는 것에 한 줄을 더함.
      confidence: 보통
      confidence_note: 기록이 쌓일 만큼 쓰일지 모름
      changes_if: 접촉 추천의 판단 기록이 같은 일을 맡기로 하면 그 요건에 합침
      impact: 보통
    no_kpi:
      value: 잇지 않음
      basis: 쌓이는 양을 재는 지표는 순환 문서의 후보 지표뿐이라 잇지 않는다.
      confidence: 보통
      confidence_note: 후보 지표 '추천과 결과가 짝지어진 비율'이 지표 문서에 오르지 않음
      changes_if: 이 요건을 직접 재는 지표가 지표 문서에 생기면 잇는다.
  questions:
  - id: Q-front-07
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 시스템의 제안을 미루거나 넘긴 사실이 기록으로 남는 것을 어떻게 받아들일지, 지금 활동 기록에 비슷한 것이 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 업무 흐름 제안의 반응 기록은 새로 만드는 것으로 봄
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 제안과 반응은 정형 기록. 추론과 업무 흐름: 받음, 미룸, 넘김을 그대로 적음. 리스크와 안전: 판단이 들어가지 않음. 비용과 성과: 기록이라 부담이 작음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 업무상 요구는 설계사가 반응한 그때 남기는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 다음 행동 제안의 화면에서 들어와 상담 건 기록에 남음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 설계사가 한 반응을 그대로 적는 일이라 승인이 필요 없음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 반응 기록의 열람과 보존, 평가에 쓰지 않는 기준의 검토가 필요해 보임
      question: 반응 기록의 열람 범위와 보존 기간을 준법감시가 확인해 주세요 (Q-front-11).
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공식 원장 기록
      basis: 상담 건 기록은 여러 기능이 함께 쓰는 기록이라 이 기능이 소유하지 않는다.
information:
  utterance:
  - work-context
  recent-context:
  - work-context
  habit:
  - personal-habit
  customer-candidates:
  - party
  case-candidates:
  - case
  design-versions:
  - quote
  today-schedule:
  - activity
  case-state:
  - case
  pending-proposals:
  - recommendation-record
  prior-reactions:
  - execution-outcome
outputs:
  request-reading:
  - recommendation-record
  confirm-question:
  - recommendation-record
  narrowed-candidates:
  - work-context
  verification-request:
  - recommendation-record
  next-proposal:
  - recommendation-record
  reaction-record:
  - execution-outcome
information_change:
  utterance:
    current: 설계사의 말과 지금 보던 화면을 요청 해석에 쓰려고 남기는 곳은 없을 것으로 봄 (가설)
  recent-context:
    current: 방금 연 상담 건과 화면은 시스템 로그에만 있을 것으로 봄 (가설)
  habit:
    current: 설계사의 평소 기준과 선호를 기억하는 곳은 없을 것으로 봄 (가설)
  customer-candidates:
    current: 담당 고객과 계약 관계인은 CRM과 계약 원장에 있을 것으로 봄 (가설)
  case-candidates:
    current: 상담 내용은 활동 기록에 있고 상담 건 단위로 묶이지 않을 것으로 봄 (가설)
  design-versions:
    current: 가입설계안과 버전은 가입설계 시스템에 있을 것으로 봄 (가설)
  today-schedule:
    current: 약속과 일정은 일정 관리와 활동 기록에 있을 것으로 봄 (가설)
  case-state:
    current: 상담 건의 상태와 방금 생긴 사건을 한곳에서 보는 곳은 없을 것으로 봄 (가설)
  pending-proposals:
    current: 다른 기능이 만든 선제안을 모아 두는 곳은 없을 것으로 봄 (가설)
  prior-reactions:
    current: 업무 흐름 제안에 대한 반응은 남지 않을 것으로 봄 (가설)
judgments:
  information:
    utterance:
      value: 신규
      basis: 말과 화면을 함께 가진 작업 맥락은 새로 쌓는 정보임.
      confidence: 낮음
      confidence_note: 기존 챗봇의 대화 기록이 있는지 확인 전
      changes_if: 대화 기록이 있으면 기존 고도화 (Q-front-01)
    recent-context:
      value: 신규
      basis: 요청 해석에 쓰는 작업 맥락은 새로 쌓는 정보임.
      confidence: 낮음
      confidence_note: 화면 사용 흐름을 받아 올 수 있는지 확인 전
      changes_if: 화면 사용 기록을 이미 쓰고 있으면 기존 고도화 (Q-front-03)
    habit:
      value: 신규
      basis: 개인 습관은 새로 쌓는 정보임.
      confidence: 낮음
      confidence_note: 기억해도 되는지 정해지지 않음
      changes_if: 고객사가 개인 습관을 두지 않기로 하면 이 항목을 뺌 (Q-front-11)
    customer-candidates:
      value: 기존 유지
      basis: 고객 정보는 CRM의 기본 정보임.
      confidence: 보통
      confidence_note: 동명이인을 구분하는 정보가 설계사 화면에 오는지 확인 전
      changes_if: 구분 정보가 오지 않으면 기존 고도화 (Q-front-02)
    case-candidates:
      value: 기존 고도화
      basis: 상담 건 단위의 묶음은 다른 기능과 같이 새로 맞추는 정보임.
      confidence: 보통
      confidence_note: 상담 건 단위가 지금 있는지 확인 전
      changes_if: 상담 건 단위가 이미 있으면 기존 유지
    design-versions:
      value: 기존 유지
      basis: 가입설계안의 버전은 가입설계 시스템의 기본 정보임.
      confidence: 보통
      confidence_note: 버전 번호를 받아 올 수 있는지 확인 전
      changes_if: 버전을 구분해 받지 못하면 기존 고도화 (Q-front-02)
    today-schedule:
      value: 기존 유지
      basis: 약속과 일정은 있던 정보임.
      confidence: 보통
      confidence_note: 설계사 개인 일정표와 이어져 있는지 확인 전
      changes_if: 약속이 시스템에 없으면 기존 고도화
    case-state:
      value: 기존 고도화
      basis: 확정, 회신, 약속 같은 사건을 상담 건에 이어 보는 것이 달라짐.
      confidence: 낮음
      confidence_note: 사건이 시스템 사이에 어떻게 넘어오는지 확인 전
      changes_if: 사건을 받아 올 수 없으면 설계사가 표시한 상태만 씀
    pending-proposals:
      value: 신규
      basis: 여러 기능의 제안을 함께 놓는 목록은 새로 쌓는 정보임.
      confidence: 보통
      confidence_note: 접촉 추천의 판단 기록이 그 역할을 하는지 확인이 필요
      changes_if: 접촉 추천의 기록이 다른 제안도 담으면 기존 고도화
    prior-reactions:
      value: 신규
      basis: 제안의 반응은 새로 쌓는 정보임.
      confidence: 보통
      confidence_note: 설계사 결정 기록에 같이 남길지 정해지지 않음
      changes_if: 접촉 추천의 결정 기록과 합치면 기존 고도화
  implementation:
    value: 에이전트
    basis:
      데이터와 맥락: 짧고 대상을 다 말하지 않는 말, 방금 연 화면, 일정, 다른 기능의 제안을 함께 읽는다 (요건 understand, next-action).
      추론과 업무 흐름: 말마다 갈 기능과 부를 기능을 고르고, 되물을지와 다음에 무엇을 보일지를 상황마다 정한다 (요건 understand, resolve-target, next-action).
      리스크와 안전: 되물을지와 띄울지는 규칙이 정하고 변경은 확인을 받는다. 숫자와 검증은 맡은 기능이 한다 (요건 keep-checks).
      비용과 성과: 말마다 돌아 지연이 짧아야 한다. 규칙만 따를 때와 견준 기준선이 없다.
    confidence: 낮음
    confidence_note: 새 기능이고 발화와 기준이 모두 가상인 가설
    changes_if: 요청 종류가 적고 갈 곳이 표로 정해지면 LLM을 쓰는 워크플로로 낮춘다.
    impact: 큼
    decided: null
    decided_reason: null
correction:
- wrong: 요청을 다른 기능으로 이음
  who: 담당 설계사
  how: 그 자리에서 맞는 기능을 고른다. 고친 사실이 요청 종류 목록의 검수에 쓰인다.
- wrong: 다른 고객이나 다른 가입설계안을 가리킴
  who: 담당 설계사
  how: 확인 질문에서 아니라고 답하고 후보에서 고른다. 확인 전에는 바뀐 것이 없다.
- wrong: 필요 없는 다음 행동 제안이나 때가 맞지 않는 제안
  who: 담당 설계사와 기능 운영 담당(후보)
  how: 설계사가 넘기거나 미루고, 기능 운영 담당이 반응 기록의 표본으로 전이표와 기준값을 고친다.
- wrong: 개인 습관으로 잘못 기억된 것
  who: 담당 설계사
  how: 기억된 것을 보고 고치거나 지운다. 방법은 준법 확인 전이다.
cases:
- same-words-different-work
- two-jobs-one-request
- lookup-hidden-intent
- two-designs-one-customer
- same-name-customers
- change-without-confirm
- context-within-window
- context-too-old
- habit-monthly-premium
- confirmed-then-rule-fail
- reply-arrived-while-busy
- lookup-no-proposal
- skipped-three-times
- contact-proposal-kept
- proposal-deferred
questions:
- id: Q-front-11
  kind: 논의
  company: 공통
  to: 준법
  text: 설계사의 작업 맥락과 개인 습관을 기억하는 범위, 보존 기간, 설계사의 열람과 삭제 권리를 정해야 합니다. 요청을 알아듣는 데 최근 맥락을 쓰는데 이것이 설계사에 대한 기록이 되기 때문에 묻습니다.
  options:
  - 작업 맥락은 그날만 두고 개인 습관은 설계사가 켠 경우에만 두며 본인이 보고 지운다
  - 작업 맥락과 개인 습관을 정한 기간 동안 두고 본인만 본다
  - 기억을 두지 않고 그때그때 대화 안의 단서만 쓴다
  recommendation: 작업 맥락은 그날만 두고 개인 습관은 설계사가 켠 경우에만 두며 본인이 보고 지운다. 기간과 방법은 준법이 정한다.
  status: 열림
- id: Q-front-12
  kind: 확인
  company: 회사별
  to: 현업
  text: 관리자가 설계사의 화면 사용 기록이나 활동 로그를 지금 어디까지 보는지 알려 주세요. 작업 맥락과 제안에 대한 반응을 관리자가 보지 못하게 두려는데 지금의 열람 범위와 다르면 조정해야 하기 때문에 묻습니다.
  status: 열림
```

#ga GA 제휴 운영 지원 기능 명세 (업무 그룹: 제휴 채널 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: ga
title: GA 제휴 운영 지원 기능 명세
status: draft
version: 5
updated: '2026-11-16'
work_group: partner-channel
principles:
- decision-reasons-and-outcomes
permissions:
- PRM-P120
- PRM-P121
- PRM-P122
- PRM-P134
- PRM-A150
- PRM-A151
- PRM-A152
- PRM-A153
- PRM-A154
- PRM-A155
- PRM-A156
- PRM-A157
- PRM-D066
requirements:
- id: ga.performance-view
  information:
  - ga-performance
  - ga-traits
  collaboration: []
  collaboration_cases:
  - - sales-anomaly-response
    - delayed-feed
  outputs:
  - ga-view
  cases:
  - late-ga-data
  version: 1
  performer: app.sales-system
  handoffs:
  - ga
  change:
    current: 제휴 대리점별 실적과 활동을 제휴 채널 관리 화면이나 정기 보고로 보고 있을 것으로 봄 (가설). 영업 현황·목표 모니터링이 집계한 값을 그대로 받는다.
  judgments:
    class:
      value: 기존 유지
      basis: 제휴 대리점별 실적 조회는 제휴 채널 관리의 기본 기능으로 봄.
      confidence: 보통
      confidence_note: 제휴 대리점 데이터를 받는 범위와 주기가 확인 전
      changes_if: 대리점별 활동이나 계약 유지 지표를 보지 못하면 기존 고도화 (Q-ga-01)
      impact: 작음
  questions:
  - id: Q-ga-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 제휴 대리점별로 지금 어떤 지표를 어떤 주기로 봅니까(실적, 활동, 계약 유지, 불완전판매)? 데이터는 대리점에서 어떻게 받습니까?
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 제휴 대리점별 실적 조회는 제휴 채널 관리의 기본 기능으로 봄.'
      question: Q-ga-01의 답에 따라 기존 시스템 개선으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: ga.priority
  information:
  - ga-performance
  - ga-traits
  - ga-quality
  - prior-proposal
  uses_outputs:
  - ga-view
  collaboration:
  - - sales-anomaly-response
    - ga-bottleneck
  outputs:
  - priority-proposal
  cases:
  - late-ga-data
  - small-ga
  - quality-drop
  version: 1
  performer:
  - rule.ga-priority
  - agent.ga
  handoffs:
  - ga
  - gaAction
  change:
    current: 제휴 채널 담당자가 실적 순위와 목표 달성률을 보고 경험으로 관리할 대리점을 고를 것으로 봄 (가설). 고른 이유는 남지 않을 것으로 봄.
    difference: 실적 변화, 계약 유지와 불완전판매 같은 질 지표, 대리점의 특성(규모, 주력 상품, 제휴 기간)을 대조해 우선 관리 대상과 이유를 제안한다. 건수가 적은 대리점의 큰 변동률과 데이터 수신 지연은 따로 표시한다.
    kpi_path:
    - - work-efficiency
      - partner-brief
      - 제안마다 이슈, 대상, 근거 지표가 붙어 운영 제안의 근거 검수를 통과한다.
    - - channel-productivity
      - channel-contract-count
      - 우선 관리 대상의 문제가 풀리면 제휴 채널의 성립 계약 건수가 달라진다.
    measure: 검수한 우선 관리 제안 가운데 이슈, 대상, 근거가 운영 자료와 일치한 비율.
    needs:
      data:
      - 제휴 대리점별 활동·실적 집계
      - 계약 유지와 불완전판매 지표
      - 대리점 특성
      - 데이터 수신 상태
      - 이전 제안과 조치
      control:
      - 우선 관리 기준의 승인
      - 제안을 제휴 계약 조건이나 수수료율에 바로 잇지 않음
      habit:
      - 운영 담당자가 제안의 이유를 보고 조치 여부를 남김
    risks:
    - risk: 데이터 수신 지연을 실적 악화로 읽음
      alternative: 수신 상태를 먼저 확인하고 지연이면 제안하지 않음 (협업 요건 sales-anomaly-response)
    - risk: 실적만 보고 질이 나쁜 대리점을 놓침
      alternative: 계약 유지와 불완전판매 지표를 우선 관리 기준에 함께 둠
  judgments:
    class:
      value: 기존 고도화
      basis: 대리점 실적 순위 조회는 있을 것으로 봄. 질 지표와 특성을 대조해 이유가 붙은 우선 관리 대상을 제안하는 방식이 달라짐.
      confidence: 보통
      confidence_note: 제휴 채널 담당자의 지금 관리 방식이 확인 전
      changes_if: 조건 기반 관리 대상 목록이 이미 운영 중이면 기존 유지 (Q-ga-02)
      impact: 작음
    kpi_path:
      partner-brief:
        value: 근거 있음
        basis: 지표가 이 기능의 기여로 실적과 특성을 대조한 지원 우선순위 제안을 적음 (function-outcomes work-efficiency).
        confidence: 보통
        confidence_note: 운영 제안의 검수표가 확인 전
        changes_if: 채널 운영이 검수를 하지 않으면 측정할 수 없음
      channel-contract-count:
        value: 기여 근거 약함
        basis: 제휴 채널이 이 지표의 측정 범위인지 확인 전이고 조치는 운영 담당이 정함 (설계 부록 3).
        confidence: 낮음
        confidence_note: 지표 문서에 이 기능의 기여가 없음
        changes_if: 측정 범위 밖이면 연결하지 않음 (Q-ga-03)
  questions:
  - id: Q-ga-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 관리할 제휴 대리점을 지금 누가 어떤 기준으로 고릅니까? 조건으로 뽑는 목록이 있습니까?
    status: 열림
  - id: Q-ga-03
    kind: 확인
    company: 공통
    to: 경영진
    text: 제휴 채널이 채널별 성립 신계약 건수의 측정 범위에 듭니까? 제휴 채널 지원이 Day1 범위입니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 대리점 실적 조회에 질 지표와 특성을 대조한 우선 관리 제안을 더하는 일로 봄 (가설)
      question: Q-ga-02의 답에 따라 현행 유지로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 실적, 질 지표, 특성은 정형. 추론과 업무 흐름: 승인된 기준으로 대상을 고르는 고정 경로이고 이유 요약만 해석이 필요. 리스크와 안전: 대리점 사이의 공정성을 위해 같은 기준이 유리. 비용과 성과: 대리점 수가 많지 않아 규칙이 저렴'
      question: 이유 요약을 정해진 문구로 충분히 보일 수 있으면 에이전트 단계를 뺍니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 실적 집계 주기에 맞춰 본다. 영업 현황에서 이상 징후가 넘어오면 그 대리점만 따로 본다
      question: 월 갱신으로 충분한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 운영 담당자가 화면에서 우선 관리 대상과 이유를 본다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 실제 운영 조치는 해당 업무 담당자가 정한다 (협업 요건 sales-anomaly-response)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 대상이 제휴 대리점이고 개인에 대한 판정이 아니다. 제휴 계약 조건과 닿는지는 확인 전
      question: 우선 관리 제안이 제휴 계약 조건이나 수수료율 조정에 쓰이면 준법 검토 대상으로 올릴지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 승인된 기준으로 우선 관리 대상 고르기
      mode: 규칙
    - step: 이유 요약 작성
      mode: LLM 판단
- id: ga.action-record
  information:
  - prior-proposal
  - ga-performance
  uses_outputs:
  - priority-proposal
  collaboration:
  - - sales-anomaly-response
    - action-owner
  outputs:
  - action-status
  cases:
  - no-action
  version: 1
  performer:
  - 사람
  - app.sales-system
  handoffs:
  - gaAction
  change:
    current: 제휴 대리점에 대한 조치는 담당자가 회의나 메일로 정하고 결과는 따로 남기지 않을 것으로 봄 (가설).
    difference: 제안마다 운영 담당자가 조치 여부, 담당, 기한, 사유를 남긴다. 다음 제안 때 지난 조치와 이후 지표를 함께 보이고, 조치하지 않기로 한 건은 같은 근거로 다시 제안하지 않는다.
    measure: 제안 가운데 조치 여부와 사유가 남은 비율.
    needs:
      data:
      - 우선 관리 제안
      - 조치 여부와 담당·기한·사유
      - 이후 실적과 질 지표
      control:
      - 조치 결정은 운영 담당자
      habit:
      - 운영 담당자가 조치 여부와 사유를 남김
    risks:
    - risk: 기록 부담 때문에 조치를 남기지 않음
      alternative: 조치 여부와 사유 한 줄만 받고 나머지는 선택으로 둠
  judgments:
    class:
      value: 기존 고도화
      basis: 업무 요청과 조치 관리는 흔한 기능으로 봄. 제안과 조치, 이후 지표를 이어 보는 것은 기술적으로 가능하나 기여 근거 약함.
      confidence: 낮음
      confidence_note: 제휴 채널의 조치 기록 방식이 확인 전
      changes_if: 조치 관리가 이미 시스템에 있으면 기존 유지, 기록이 전혀 없으면 신규 (Q-ga-04)
      impact: 작음
    no_kpi:
      value: 잇지 않음
      basis: 조치 여부와 사유를 남기는 일이다. 제휴 채널의 계약 건수로 가는 길은 우선 관리 제안에서도 기여 근거 약함으로 적혀 있다.
      confidence: 보통
      confidence_note: 조치 기록의 완결을 재는 지표가 없음
      changes_if: 조치 기록률을 지표로 두면 그 지표에 잇는다.
  questions:
  - id: Q-ga-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 제휴 대리점에 대한 조치를 지금 어디에 남깁니까? 조치 뒤 결과를 다시 확인합니까?
    status: 열림
  - id: Q-ga-06
    kind: 확인
    company: 공통
    to: 현업
    text: 우선 관리 제안 가운데 조치 여부와 사유가 남은 비율을 지표로 둘지 정해야 합니다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 제휴 채널 관리 화면에 조치 기록을 더하는 일로 봄 (가설)
      question: Q-ga-04의 답에 따라 현행 유지나 새 기능 추가로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 조치 여부, 담당, 기한은 정형. 추론과 업무 흐름: 저장하고 다음 제안에 보이는 고정 경로. 리스크와 안전: 조치는 사람이 정함. 비용과 성과: 에이전트가 필요 없음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 운영 담당자가 조치를 정할 때 바로 남긴다
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 운영 담당자가 제안 화면에서 조치를 남긴다
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 조치 여부와 담당·기한은 운영 담당자가 확정한다 (협업 요건 sales-anomaly-response action-owner)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 운영 조치의 기록이다. 제휴 계약 조건과 닿는지는 ga.priority의 질문을 따른다
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 조치 여부와 담당·기한 결정
      mode: 사람
    - step: 조치 기록과 이후 지표 함께 보이기
      mode: 일반 애플리케이션
information:
  ga-performance:
  - org
  ga-traits:
  - org
  ga-quality:
  - policy
  prior-proposal:
  - org
outputs:
  ga-view:
  - org
  priority-proposal:
  - org
  action-status:
  - org
information_change:
  ga-performance:
    current: 제휴 대리점별 실적은 제휴 채널 관리 자료에 있을 것으로 봄. 활동 집계는 대리점이 주는 범위에 달릴 것으로 봄 (가설).
    difference: 영업 현황·목표 모니터링이 수신 상태와 함께 넘긴다.
  ga-traits:
    current: 대리점의 규모, 주력 상품, 제휴 기간은 제휴 계약 관리 자료에 있을 것으로 봄.
  ga-quality:
    current: 대리점별 계약 유지율과 불완전판매 지표는 계약 원장에서 집계하고 있을 것으로 봄 (가설).
    difference: 우선 관리 기준에 실적과 함께 쓴다.
  prior-proposal:
    current: 지난 관리 대상과 조치는 담당자의 문서나 메일에 남을 것으로 봄 (가설).
    difference: 제안, 조치 여부, 사유를 이어 다음 제안에 쓴다.
judgments:
  information:
    ga-performance:
      value: 기존 유지
      basis: 제휴 채널 실적은 정산과 관리의 기본 정보.
      confidence: 보통
      confidence_note: 활동 데이터를 받는 범위가 확인 전
      changes_if: 대리점별 활동을 새로 받아야 하면 기존 고도화
    ga-traits:
      value: 기존 유지
      basis: 제휴 계약 관리의 기본 항목.
      confidence: 보통
      confidence_note: 특성 항목의 범위가 확인 전
      changes_if: 주력 상품이나 소속 설계사 수가 남지 않으면 기존 고도화
    ga-quality:
      value: 기존 유지
      basis: 계약 유지율과 불완전판매는 공식 원장에서 집계하는 지표.
      confidence: 보통
      confidence_note: 대리점 단위로 집계하는지 확인 전
      changes_if: 대리점 단위 집계가 없으면 기존 고도화
    prior-proposal:
      value: 기존 고도화
      basis: 조치는 문서로 남을 것으로 봄. 제안과 조치, 사유를 이은 기록이 더해짐.
      confidence: 낮음
      confidence_note: 조치 기록 방식이 확인 전 (Q-ga-04)
      changes_if: 조치 기록이 전혀 없으면 신규
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 제휴 대리점의 실적과 특성 집계를 쓴다 (요건 performance-view).
      추론과 업무 흐름: 우선 관리 대상은 규칙이 가리고 이유 문장만 LLM이 쓴다 (요건 priority의 단계 나눔).
      리스크와 안전: 운영 담당자가 조치를 정하고 기록한다 (요건 action-record).
      비용과 성과: LLM 단계가 하나이고 작다. 이유를 정해진 문구로 내면 LLM 없이도 된다.
    confidence: 낮음
    confidence_note: 이유 문장을 자유롭게 써야 하는지 정해진 문구로 충분한지 모름
    changes_if: 이유를 정해진 문구로 내면 애플리케이션으로 본다.
    impact: 작음
    decided: null
    decided_reason: null
correction:
- wrong: 데이터 지연이나 적은 건수의 변동을 문제로 보고 우선 관리 대상으로 올림
  who: 제휴 채널 운영 담당자
  how: '''해당 없음''으로 닫고 사유를 남긴다. 같은 근거로 다시 올리지 않는다.'
- wrong: 우선 관리 기준이 현장과 맞지 않음
  who: 제휴 채널 운영 조직
  how: 닫은 사유가 쌓이면 기준을 고치고 고친 시점을 남긴다.
cases:
- late-ga-data
- small-ga
- quality-drop
- no-action
questions:
- id: Q-ga-05
  kind: 확인
  company: 공통
  to: 현업
  text: GA 제휴 운영 지원의 우선 관리 이유를 정해진 문구로 내도 충분한지, 대리점마다 문장으로 풀어 써야 하는지 알려 주세요.
  status: 열림
```

#initial 최초 가입설계 추천 기능 명세 (업무 그룹: 상품·설계안 추천)

```yaml
okf_version: '0.3'
type: Functional Specification
id: initial
title: 최초 가입설계 추천 기능 명세
status: draft
version: 7
updated: '2026-11-17'
work_group: product-recommendation
principles:
- decision-reasons-and-outcomes
permissions:
- PRM-C04
- PRM-C06
- PRM-P039
- PRM-P040
- PRM-P119
- PRM-A204
- PRM-A205
- PRM-A206
- PRM-A207
- PRM-A208
- PRM-A209
- PRM-A210
- PRM-A211
- PRM-A212
- PRM-A213
- PRM-A214
- PRM-A215
- PRM-A242
- PRM-D037
requirements:
- id: initial.compose
  information:
  - verified-inputs
  - needs-and-gap
  - existing-coverage
  - coverage-options
  - product-rules
  collaboration:
  - - needs-to-initial-design
    - minimum-input-ready
  outputs:
  - combination
  cases:
  - gap-to-coverage
  - over-budget
  - campaign-product
  version: 1
  performer: agent.initial
  handoffs:
  - check
  models:
  - model.customer-needs
  change:
    current: 보장분석 시스템이 부족한 보장을 계산하고, 설계사가 경험이나 추천 플랜으로 주계약과 특약을 골라 가입설계 화면에 넣는 것으로 봄 (가설). 상담에서 들은 사정은 설계사가 머릿속으로 반영함.
    difference: 확인된 니즈, 보장 공백, 예산, 유지할 보장을 승인된 담보·특약과 연결해 조합 후보를 내고, 니즈마다 어느 담보가 연계되는지 보여 줌. 출발점은 고객의 필요와 예산이고 수수료와 회사 목표는 근거로 쓰지 않음.
    kpi_path:
    - - quote
      - quote-fit
      - 확인된 니즈와 제약을 담보에 하나씩 연결하므로 검수에서 올바르게 반영된 설계안의 비율이 오른다.
    - - qualified-conversations
      - lead-conversion
      - 고객이 말한 필요에 맞는 안이 먼저 나와 상담이 계약으로 이어지는 비율이 오른다.
    - - channel-productivity
      - coverage-needs-in-design
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - channel-productivity
      - coverage-analysis-conversion
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 검수 표본에서 확인된 니즈·예산·유지할 보장이 설계안과 근거에 올바르게 반영된 비율, 설계사가 조합을 고친 비율과 고친 이유.
    needs:
      data:
      - 보장분석 결과와 상담에서 확인된 니즈
      - 승인된 담보·특약 규칙
      - 고객 니즈·보장 공백 판단 모델의 공백 기준
      control:
      - 추천 근거에 수수료·시책·캠페인 목표를 넣지 않는 규칙
      - 판매 가능한 상품 버전만 사용
      - 권유 규제의 준법 검토(변액보험 등은 적합성 원칙, 그 밖의 보장성 상품은 설명의무와 부당권유 금지)
      habit:
      - 니즈와 예산을 상담 건에 먼저 확인해 둠
      - 제안된 조합을 고객 사정에 맞춰 고침
    risks:
    - risk: 니즈 근거가 약한데 그럴듯한 조합이 나옴
      alternative: 확인된 니즈가 없는 담보는 넣지 않고 '확인 필요'로 표시함
    - risk: 특정 상품으로 쏠려 부당권유 금지와 부딪힘(변액보험 등은 적합성 원칙도 해당)
      alternative: 조합마다 연계되는 니즈를 적게 하고 표본 검수에서 쏠림을 봄
  judgments:
    class:
      value: 기존 고도화
      basis: 보장분석과 추천 플랜은 있던 기능이고, 상담 진술과 상황을 함께 읽어 담보에 연결하는 부분이 달라짐 (102 Ben 결정의 model.customer-needs 구분).
      confidence: 보통
      confidence_note: 양사 보장분석과 추천 플랜의 수준 확인 전
      changes_if: 가입설계 시스템에 니즈 기반 자동 조합이 이미 있으면 차이가 줄어듦 (Q-initial-01)
      impact: 큼
    kpi_path:
      quote-fit:
        value: 근거 있음
        basis: 지표가 니즈와 제약의 반영 여부를 직접 검수함.
        confidence: 보통
        confidence_note: 검수 기준과 표본 운영 확인 전
        changes_if: 검수 기준을 정하지 못하면 측정 불가
      lead-conversion:
        value: 기여 근거 약함
        basis: 계약 성립은 설계사 실행, 고객 결정, 인수 결과가 함께 정함.
        confidence: 낮음
        confidence_note: 설계안의 적합도와 전환의 관계를 본 자료 없음
        changes_if: 니즈 반영률이 높은 건의 전환이 높다고 확인되면 근거 있음
      coverage-needs-in-design:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      coverage-analysis-conversion:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      basis: 어느 고객의 어느 상담 건인지 말만으로는 여럿일 수 있다.
      confidence: 보통
      confidence_note: 가입설계를 대화로 시작하는 비율은 확인 전
      changes_if: 상담 건 화면에서만 시작하면 필요 없음으로 둔다.
  questions:
  - id: Q-initial-01
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계 시스템에 추천 플랜이나 니즈 기반 자동 조합 기능이 있는지, 보장분석 결과가 가입설계로 넘어가는지 확인이 필요합니다.
    status: 열림
  - id: Q-initial-02
    kind: 논의
    company: 공통
    to: 준법
    text: 회사가 밀고 있는 상품이나 캠페인 상품을 조합 후보에서 어떻게 다룰지 정해야 합니다.
    options:
    - 니즈에 맞을 때만 후보에 넣고 캠페인 표시는 하지 않음
    - 니즈에 맞을 때 후보에 넣고 캠페인 상품임을 따로 표시
    - 캠페인 상품을 먼저 보여 줌
    recommendation: 첫째 안. 권유의 출발점은 고객의 필요와 예산이고 캠페인은 권유의 근거가 되지 못함. 근거는 설명의무와 부당권유 금지이고 변액보험 등은 적합성 원칙도 해당함 (준법 확인 전).
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 보장분석과 가입설계 사이에 조합 제안을 더함 (1절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 상담 진술, 가족·소득 사정, 기존 보장을 함께 읽음. 추론과 업무 흐름: 공백, 예산, 유지할 보장을 맞추는 여러 단계. 리스크와 안전: 승인된 담보 안에서만 고르고 보험료는 산출 시스템이 계산. 비용과 성과: 고정 추천 플랜은 고객 사정의 조합을
        다 못 담음'
      question: 담보 조합의 허용 범위가 규칙으로 닫혀 있는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 필수 입력과 가입 조건이 확인된 뒤 설계사 요청으로 시작 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 대화 창구에서 이어지는 요청
      question: 가입설계 화면 안에서 조합 제안을 부르는 진입도 두는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 고객에게 권유할 안은 설계사가 검토하고 정함 (과제 설명, work-groups notes)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 낮음
      basis: 상품 권유의 초안이라 준법 검토 대상(변액보험 등은 적합성 원칙, 그 밖의 보장성 상품은 설명의무와 부당권유 금지)
      question: 상품 조합 제안이 고영향 AI에 해당하는지 준법 담당의 판단이 필요합니다.
      decided: null
      decided_reason: null
- id: initial.premium
  information:
  - coverage-options
  - product-rules
  - premium-result
  uses_outputs:
  - combination
  collaboration: []
  outputs:
  - verified-design
  cases:
  - rule-violation
  version: 1
  performer:
  - app.premium-system
  - rule.product-rules
  handoffs: []
  change:
    current: 보험료는 승인된 보험료 산출 시스템이 계산하고 담보 조합의 허용 여부는 상품·담보 규칙이 판정함 (가설). 이번에도 권한 범위에서 그 결과를 그대로 받아 쓰고 에이전트는 계산하지 않음.
    kpi_path:
    - - channel-productivity
      - first-reviewable-design
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - quote
      - quote-time
      - 규칙 확인을 통과한 초안이 나오는 시각이 이 지표의 끝 시각이다.
  judgments:
    class:
      value: 기존 유지
      basis: 고정된 산식과 확정된 규칙이고 방식이 달라지지 않음.
      confidence: 보통
      confidence_note: 보험료 산출 시스템의 연계 방식은 고객사 확인 전
      changes_if: 없음. 양사 산출 시스템의 호출 방식만 확인 (Q-initial-03)
      impact: 작음
    kpi_path:
      first-reviewable-design:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      quote-time:
        value: 근거 있음
        basis: 같은 구간을 재는 전략 성과 지표(first-reviewable-design)가 이 요건에 이어져 있고 두 지표의 끝 시각이 같다.
        confidence: 보통
        confidence_note: 시작 시각인 최초 유효 요청의 기준이 두 지표에서 같은지 확인 전
        changes_if: 두 지표를 하나로 합치면 합친 지표로 옮긴다
  questions:
  - id: Q-initial-03
    kind: 확인
    company: 회사별
    to: IT
    text: 양사의 보험료 산출 시스템과 상품 규칙을 조합 후보마다 바로 호출해 결과를 받는 방식이 가능한지, 응답 시간이 어느 정도인지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 고정된 산식과 확정된 규칙이고 방식이 달라지지 않음.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 보험료와 상품 규칙은 양사 상품·보험료 시스템이 판정한다.
- id: initial.rationale
  information:
  - needs-and-gap
  - premium-result
  uses_outputs:
  - combination
  - verified-design
  collaboration:
  - - needs-to-initial-design
    - minimum-input-ready
  outputs:
  - rationale
  cases:
  - unmet-need-shown
  - advisor-edit
  version: 1
  performer: agent.initial
  handoffs:
  - original
  change:
    current: 왜 이 조합인지는 설계사가 말로 설명하고 가입설계서에는 결과만 남는 것으로 봄 (가설). 반영하지 못한 니즈는 기록되지 않음.
    difference: 검증을 거친 최초 설계안에 니즈별 담보 연결, 반영하지 못한 니즈와 이유, 예산을 넘을 때의 대안을 붙여 설계사에게 검토용으로 제시함. 설계사가 고친 내용과 이유도 근거에 남아 설명과 다음 조정이 같은 근거를 씀.
    kpi_path:
    - - channel-productivity
      - coverage-needs-in-design
      - 근거가 니즈 항목과 짝지어 남으므로 검토 대상 설계안에서 근거가 올바르게 연결된 비율이 오른다.
    measure: 검토 대상 설계안 가운데 니즈·공백의 근거가 올바르게 연결된 비율, 반영하지 못한 니즈가 표시된 비율.
    needs:
      data:
      - 니즈 항목별 근거와 출처
      - 검증된 보험료와 규칙 버전
      control:
      - 근거에 쓴 사실과 추정의 구분 (PRM-C06)
      - 설계사 수정 이력
      habit:
      - 조합을 고칠 때 이유를 한 줄 남김
    risks:
    - risk: 근거 글이 길어 설계사가 읽지 않음
      alternative: 니즈 한 줄에 담보 한 줄로 짝지어 보여 주고 자세한 근거는 펼쳐 보게 함
    - risk: 근거가 실제 조합 이유와 다르게 뒤에 꾸며짐
      alternative: 조합을 낼 때 쓴 니즈 항목만 근거로 남기고 표본 검수에서 대조함
  judgments:
    class:
      value: 신규
      basis: 니즈와 담보를 짝지은 추천 근거와 반영하지 못한 니즈의 기록은 시스템에 없고 설계사 머릿속에 있던 것.
      confidence: 보통
      confidence_note: 권유 사유를 남기는 양식이 있는지 확인 전
      changes_if: 적합성 확인이나 권유 사유 기록이 이미 니즈 단위로 남으면 기존 고도화 (Q-initial-04)
      impact: 보통
    kpi_path:
      coverage-needs-in-design:
        value: 근거 있음
        basis: 지표 산식이 니즈·공백 근거의 연결을 그대로 셈.
        confidence: 보통
        confidence_note: 검수 표본 운영 확인 전
        changes_if: 근거 연결을 검수할 사람이 정해지지 않으면 측정 불가
  questions:
  - id: Q-initial-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 가입 권유 사유나 적합성 확인 내용을 지금 어떤 양식으로 남기는지, 니즈 단위로 남는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 추천 근거 기록은 새로 생기는 산출물 (6절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 니즈 진술과 조합 결과를 짝지어 글로 정리. 추론과 업무 흐름: 반영하지 못한 니즈와 대안을 가려냄. 리스크와 안전: 수치는 검증 결과만 인용. 비용과 성과: 조합 제안과 같은 맥락을 다시 써서 추가 비용이 작음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 조합과 검증 결과가 나오는 즉시 함께 제시
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 설계사가 설계안과 근거를 나란히 검토
      question: 검토 화면이 가입설계 시스템 안인지 Project W 업무 화면인지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 설계사가 고객 요구와 설계안의 보장·보험료를 검토 (work-groups notes)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 낮음
      basis: 권유 근거 기록은 적합성 확인과 이어짐
      question: 추천 근거 기록을 적합성 확인의 증빙으로 쓸지 준법 담당의 판단이 필요합니다.
      decided: null
      decided_reason: null
information:
  verified-inputs:
  - quote
  needs-and-gap:
  - case
  existing-coverage:
  - policy
  coverage-options:
  - coverage
  product-rules:
  - product
  premium-result:
  - quote
outputs:
  combination:
  - quote
  verified-design:
  - quote
  rationale:
  - recommendation-record
information_change:
  verified-inputs:
    current: 가입설계 화면에 설계사가 넣은 값이 곧 입력임 (가설).
    difference: 가입설계 입력·가입 조건 확인이 출처와 확인 상태를 붙여 넘김.
  needs-and-gap:
    current: 부족 보장은 보장분석 시스템에, 상담에서 들은 사정과 예산은 설계사 메모에 있음 (가설).
    difference: 확인된 니즈, 공백, 예산, 유지할 보장을 한 묶음으로 받음.
  existing-coverage:
    current: 기존 계약과 가입 담보는 계약 원장과 보장분석 시스템에서 조회함 (가설).
  coverage-options:
    current: 담보·특약의 구성, 한도, 제외 조건은 상품 원장에 있음 (가설).
  product-rules:
    current: 판매 가능한 상품 버전과 담보 조합 규칙은 상품 규칙 시스템에 있음 (가설).
  premium-result:
    current: 보험료는 산출 시스템이 계산해 가입설계서에 표시함 (가설).
judgments:
  information:
    verified-inputs:
      value: 기존 고도화
      basis: 입력값은 있던 정보이고 출처와 확인 상태가 더해짐.
      confidence: 보통
      confidence_note: 가입설계 입력·가입 조건 확인 명세의 가설을 따름
      changes_if: 입력 확인이 기존 유지로 정해지면 함께 기존 유지
    needs-and-gap:
      value: 기존 고도화
      basis: 보장분석 결과는 있던 정보이고 상담 진술과 상황을 함께 읽은 공백 판단이 더해짐.
      confidence: 보통
      confidence_note: 102 Ben 결정의 model.customer-needs 구분
      changes_if: 보장분석이 상담 진술을 이미 반영하면 기존 유지
    existing-coverage:
      value: 기존 유지
      basis: 공식 원장 조회.
      confidence: 보통
      confidence_note: 타사 계약의 조회 범위 확인 전
      changes_if: 타사 보장을 조회할 수 없으면 고객 진술로 받는 항목이 더해짐
    coverage-options:
      value: 기존 유지
      basis: 공식 상품 정보.
      confidence: 보통
      confidence_note: 담보 단위 조회가 가능한지 확인 전
      changes_if: 담보 정보가 문서로만 있으면 조회 방식이 달라짐
    product-rules:
      value: 기존 유지
      basis: 확정된 규칙.
      confidence: 보통
      confidence_note: 양사 규칙 시스템의 범위 확인 전
      changes_if: 조합 규칙 일부가 사람의 확인에 기대면 그 부분은 확인 절차가 필요
    premium-result:
      value: 기존 유지
      basis: 승인된 산출 시스템의 결과.
      confidence: 높음
      confidence_note: 과제 설명이 기존 시스템의 일로 정함
      changes_if: 없음
  implementation:
    value: 에이전트
    basis:
      데이터와 맥락: 확인된 니즈, 예산, 기존 보장, 담보와 상품 규칙을 함께 읽는다 (요건 compose).
      추론과 업무 흐름: 담보를 조합하고 보험료와 규칙 검증의 결과를 보고 조합을 다시 고른다. 예산을 넘으면 대안을 낸다 (요건 compose, premium).
      리스크와 안전: 보험료와 규칙은 양사 시스템이 판정하고 설계사가 안을 검토한다 (요건 premium, rationale).
      비용과 성과: 조합의 수가 많아 정해진 경로로 다 적기 어렵다. 검증을 몇 번 다시 부르는지는 아직 모른다.
    confidence: 낮음
    confidence_note: 조합을 한 번에 내는지 검증 결과를 보고 여러 번 고치는지 명세가 가르지 않음
    changes_if: 조합을 한 번 내고 검증만 받는 순서로 정하면 LLM을 쓰는 워크플로로 낮춘다.
    impact: 큼
    decided: null
    decided_reason: null
correction:
- wrong: 니즈와 맞지 않는 조합
  who: 담당 설계사
  how: 검토 화면에서 담보를 빼거나 바꾸고 이유를 남긴다. 고친 안은 다시 검증을 거친다.
- wrong: 니즈 판단 자체가 틀림
  who: 담당 설계사
  how: 고객 상황·니즈 분석의 니즈 정리를 고친 뒤 조합을 다시 요청한다.
- wrong: 특정 상품 쏠림이나 근거 없는 담보 추가
  who: 기능 운영 담당과 준법 담당
  how: 주마다 표본 검수에서 조합과 근거를 대조하고 판단 기준을 고친다.
cases:
- gap-to-coverage
- over-budget
- campaign-product
- rule-violation
- unmet-need-shown
- advisor-edit
questions:
- id: Q-initial-05
  kind: 확인
  company: 공통
  to: IT
  text: 최초 가입설계 추천이 담보 조합을 한 번 내고 보험료 검증만 받는지, 검증 결과를 보고 조합을 여러 번 고치는지 정해야 구현 형태를 정할 수 있습니다.
  status: 열림
```

#inputs 가입설계 입력·가입 조건 확인 기능 명세 (업무 그룹: 데이터 수집·검증)

```yaml
okf_version: '0.3'
type: Functional Specification
id: inputs
title: 가입설계 입력·가입 조건 확인 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: data-validation
principles:
- advisor-context-and-intent
- shared-consultation-record
permissions:
- PRM-C05
- PRM-C06
- PRM-P001
- PRM-P038
- PRM-P119
- PRM-A192
- PRM-A193
- PRM-A194
- PRM-A195
- PRM-A196
- PRM-A197
- PRM-A198
- PRM-A199
- PRM-A200
- PRM-A201
- PRM-A202
- PRM-A203
- PRM-A207
- PRM-A218
- PRM-A229
- PRM-D008
- PRM-D041
requirements:
- id: inputs.collect
  information:
  - request-context
  - confirmed-needs
  - existing-coverage
  - insured-profile
  - product-conditions
  collaboration:
  - - needs-to-initial-design
    - primary
  - - advisor-request-routing
    - first-design
  outputs:
  - input-check
  cases:
  - missing-input-item
  - stated-not-confirmed
  version: 1
  performer: agent.inputs
  handoffs:
  - inquiry
  - profile
  models:
  - content.preflight-checklist
  change:
    current: 설계사가 가입설계 화면에 고객 정보를 직접 넣고, 화면이 필수 칸의 빈 곳을 알려 주는 것으로 봄 (가설). 상담에서 이미 들은 내용도 다시 입력함.
    difference: 상담 건 기록과 니즈 정리에서 가입설계에 필요한 값을 미리 모으고, 상품 버전의 필수 입력과 대조해 빠진 항목과 고객에게 물을 질문을 한 번에 정리함. 고객 진술과 확인된 사실을 구분해 보여 줌.
    kpi_path:
    - - quote
      - input-recall
      - 필수 입력 목록과 대조해 누락을 가입설계 시작 전에 찾으므로 검수자가 확인한 누락 가운데 먼저 찾아낸 비율이 오른다.
    - - quote
      - quote-time
      - 빠진 것을 한 번에 물어 고객 재확인 횟수가 줄고 검토 가능한 초안까지의 대기 시간이 준다.
    - - application
      - application-rework
      - 청약 전 점검표의 입력 항목을 가입설계 단계에서 먼저 확인해 접수 뒤 자료 보완 요청이 준다.
    - - channel-productivity
      - missing-design-inputs
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - claims-and-expenses
      - first-application-supplements
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 검수 표본의 실제 필수 누락 가운데 먼저 찾아낸 비율과 잘못 지적한 비율, 요청부터 검토 가능한 초안까지 걸린 시간 가운데 누락 대기 구간.
    needs:
      data:
      - 상품 버전별 필수 입력 목록
      - 상담 건 기록과 니즈 정리
      - 청약 전 점검표
      control:
      - 병력 같은 민감정보와 직업 같은 개인정보의 조회 권한과 기록
      - 추정값을 확인된 값으로 쓰지 않는 표시 (PRM-C06)
      habit:
      - 가입설계 화면을 열기 전에 상담 기록을 먼저 남김
      - 미리 채워진 값을 고객에게 확인하고 고침
    risks:
    - risk: 상담 기록의 오래된 값이나 추정이 입력으로 들어감
      alternative: 출처와 확인 시점을 붙이고 설계사가 확인하기 전에는 '확인 필요'로 둠
    - risk: 누락을 지나치게 많이 지적해 설계사가 무시함
      alternative: 상품 버전의 필수 항목만 누락으로 세고 나머지는 참고로 분리함
  judgments:
    class:
      value: 기존 고도화
      basis: 필수 칸 검증은 가입설계 시스템에 있던 기능이고, 상담 맥락에서 값을 모아 한 번에 묻는 방식이 더해짐.
      confidence: 보통
      confidence_note: 양사 가입설계 화면의 검증 수준 확인 전
      changes_if: 가입설계 시스템이 상담 기록의 값을 이미 불러와 채우면 기존 유지 (Q-inputs-01)
      impact: 보통
    kpi_path:
      input-recall:
        value: 근거 있음
        basis: 지표 정의가 이 요건의 산출물인 찾아낸 필수 누락을 그대로 셈.
        confidence: 보통
        confidence_note: 필수 입력 목록이 상품 버전별로 관리되는지 확인 전
        changes_if: 필수 입력 목록을 받을 수 없으면 기여 근거 약함
      quote-time:
        value: 근거 있음
        basis: 지표가 누락 정보 대기 구간을 따로 나눠 봄.
        confidence: 낮음
        confidence_note: 지금의 대기 시간 기준선 없음
        changes_if: 누락 대기가 전체 시간에서 작으면 기여 근거 약함
      application-rework:
        value: 기여 근거 약함
        basis: 보완 요청 사유 가운데 가입설계 단계 입력 누락의 비중을 모름.
        confidence: 낮음
        confidence_note: 보완 사유 통계 없음
        changes_if: 보완 사유의 많은 부분이 입력 누락으로 확인되면 근거 있음 (Q-inputs-02)
      missing-design-inputs:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      first-application-supplements:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      basis: 새 가입설계를 부탁하는 말에 고객과 상담 건이 정해지지 않은 경우가 있다.
      confidence: 보통
      confidence_note: 협업 요건이 대화 창구에서 넘겨받는다고 적은 연결(inquiry)
      changes_if: 입력을 화면에서만 시작하면 필요 없음으로 둔다.
  questions:
  - id: Q-inputs-01
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계 화면이 필수 입력을 어느 수준까지 검증하는지, 고객 관리 시스템이나 상담 기록의 값을 불러오는지 확인이 필요합니다.
    status: 열림
  - id: Q-inputs-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 최초 접수 청약의 자료 보완 요청 사유 가운데 가입설계 단계의 입력 누락·오류가 차지하는 비중을 확인할 자료가 있습니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 가입설계 시스템의 입력 검증 앞에 상담 맥락 수집을 더함 (1절, 5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 자유 형식 상담 기록에서 입력값을 찾고 진술과 확인 사실을 가름. 추론과 업무 흐름: 빠진 항목에 따라 물을 질문이 달라짐. 리스크와 안전: 값은 설계사 확인 뒤에만 쓰여 되돌리기 쉬움. 비용과 성과: 필수 항목 대조는 규칙으로 충분'
      question: 상담 기록이 자유 글인지 정형 항목인지 확인하면 정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 최초 가입설계를 요청할 때 시작 (4절 첫 행)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 요청 이해와 다음 행동 제안이 확인한 상담 건과 의도를 넘겨받음 (협업 요건 advisor-request-routing)
      question: 가입설계 화면에서 바로 시작하는 진입도 두는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 미리 채운 값은 설계사가 고객에게 확인한 뒤에만 입력으로 확정'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 병력 같은 민감정보와 직업 같은 개인정보를 다룸
      question: 가입설계 단계의 민감정보 조회 범위와 동의 기준을 준법 담당이 확인해야 합니다.
      decided: null
      decided_reason: null
    split:
    - step: 상담 기록에서 입력값 찾기
      mode: LLM 판단
    - step: 필수 입력 목록 대조
      mode: 규칙
- id: inputs.eligibility
  information:
  - insured-profile
  - product-conditions
  - underwriting-criteria
  collaboration:
  - - needs-to-initial-design
    - primary
  outputs:
  - eligibility-result
  cases:
  - age-limit
  version: 1
  performer:
  - rule.product-eligibility
  - app.design-system
  handoffs:
  - usage
  - check
  change:
    current: 가입 나이, 가입 한도, 직업 등급 같은 가입 조건은 상품 규칙과 가입설계 시스템이 판정하는 것으로 봄 (가설). 이번에도 승인된 규칙의 판정을 그대로 받아 씀.
  judgments:
    class:
      value: 기존 유지
      basis: 확정된 상품 규칙의 판정이고 방식이 달라지지 않음. 에이전트가 가입 조건을 해석해 정하지 않음.
      confidence: 보통
      confidence_note: 양사 규칙 시스템의 범위 확인 전
      changes_if: 가입 조건 일부를 설계사가 문서나 문의로 확인하고 있으면 그 부분은 기존 고도화 (Q-inputs-03)
      impact: 작음
  questions:
  - id: Q-inputs-03
    kind: 확인
    company: 회사별
    to: IT
    text: 가입 조건 판정이 가입설계 시스템 안에서 모두 이뤄지는지, 설계사가 문서나 문의로 확인하는 조건이 남아 있는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 확정된 상품 규칙의 판정이고 방식이 달라지지 않음.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 가입 조건은 승인된 상품 규칙의 판정을 그대로 받는다. 기존 가입설계 시스템도 같은 규칙을 쓴다.
- id: inputs.refer
  information:
  - insured-profile
  - underwriting-criteria
  collaboration: []
  outputs:
  - referral-items
  cases:
  - referral-flag
  version: 1
  performer: rule.underwriting-referral
  handoffs:
  - refer
  change:
    current: 병력 고지, 고액 가입, 위험 직종처럼 선심사가 필요한 조건은 인수기준에 정해져 있고 시스템이나 설계사가 그 기준으로 가려내는 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 선심사 대상 여부는 승인된 인수기준이 정함. 표시된 항목을 선심사 정리에 넘기는 연결만 더해짐.
      confidence: 보통
      confidence_note: 선심사 대상 기준이 규칙으로 구현돼 있는지 확인 전
      changes_if: 설계사가 인수기준 문서를 읽고 스스로 가려내고 있으면 기존 고도화 (Q-inputs-04)
      impact: 보통
  questions:
  - id: Q-inputs-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 선심사가 필요한 조건을 시스템이 자동으로 표시합니까, 설계사가 인수기준을 보고 판단합니까? 회사별 선심사 운영 방식도 함께 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 선심사 대상 여부는 승인된 인수기준이 정함.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 선심사 대상 여부는 승인된 인수기준이 정한다.
- id: inputs.recheck
  information:
  - request-context
  - insured-profile
  - product-conditions
  - response-requests
  uses_outputs:
  - input-check
  collaboration:
  - - revise-design-and-materials
    - changed-eligibility
  - - underwriting-response
    - additional-information
  outputs:
  - recheck-result
  cases:
  - budget-change-no-impact
  - response-extra-input
  version: 1
  performer:
  - agent.inputs
  - rule.product-eligibility
  handoffs:
  - change
  change:
    current: 고객이 조건을 바꾸면 설계사가 가입설계 화면에서 값을 다시 넣고 전체 검증을 다시 받는 것으로 봄 (가설). 선심사 회신의 추가 요청은 설계사가 읽고 따로 챙김.
    difference: 바뀐 사실(예산, 보장, 피보험자 정보, 선심사 회신의 추가 요청)이 어느 입력과 가입 조건에 닿는지 찾아 그 항목만 다시 확인하고, 확인된 조건을 설계안 조정·비교에 넘김.
    kpi_path:
    - - channel-productivity
      - design-change-review
      - 다시 확인할 항목을 좁혀 수정안이 검토 가능해지는 시점이 앞당겨진다.
    measure: 변경 요청 기록부터 재확인 결과가 설계안 조정·비교에 넘어간 시각까지의 시간, 재확인이 빠져 수정안이 되돌려진 건수.
    needs:
      data:
      - 변경 전후 값과 출처
      - 선심사 회신의 추가 요청 항목
      control:
      - 확정되지 않은 변경은 재확인만 하고 입력을 바꾸지 않음
      habit:
      - 고객 변경 요청을 상담 건에 먼저 기록함
    risks:
    - risk: 영향이 없다고 본 변경이 실제로는 가입 조건을 바꿈
      alternative: 가입 조건에 쓰이는 입력이 하나라도 바뀌면 규칙 대조를 다시 받음
  judgments:
    class:
      value: 기존 고도화
      basis: 재입력과 재검증은 있던 일이고, 바뀐 사실이 닿는 항목만 찾아 다시 확인하는 판단이 더해짐.
      confidence: 보통
      confidence_note: 지금의 재검증 범위 확인 전
      changes_if: 가입설계 시스템이 바뀐 값만 골라 다시 검증하고 있으면 기존 유지 (Q-inputs-05)
      impact: 보통
    kpi_path:
      design-change-review:
        value: 근거 있음
        basis: 지표가 수정 요청부터 수정안 검토까지의 시간을 재고 재확인은 그 구간의 앞 단계.
        confidence: 낮음
        confidence_note: 재확인이 전체 시간에서 차지하는 비중을 모름
        changes_if: 재확인 구간이 짧다고 확인되면 기여 근거 약함
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 1
      - 다음 3
      basis: 변경으로 가입 조건이 달라지면 다시 확인하는 일이 빠지면 뒤에서 멈춘다.
      confidence: 보통
      confidence_note: 재확인이 자동으로 도는지 확인 전
      changes_if: 재확인이 늘 자동으로 돌면 제안이 필요 없다.
  questions:
  - id: Q-inputs-05
    kind: 확인
    company: 회사별
    to: IT
    text: 고객 조건이 바뀔 때 가입설계 시스템이 바뀐 값만 다시 검증합니까, 전체를 다시 입력합니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 가입설계 시스템의 재검증 앞에 영향 항목 찾기를 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 자유 문장의 변경 요청과 회신을 읽어 닿는 입력을 찾음. 추론과 업무 흐름: 변경 종류에 따라 확인 경로가 달라짐. 리스크와 안전: 조건 판정은 규칙이 다시 함. 비용과 성과: 전체 재검증보다 범위가 좁음'
      question: 변경 요청이 정형 항목으로 들어오면 규칙으로 충분한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 변경 요청이 확정되거나 선심사 회신이 추가 입력을 요구할 때 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담·활동 기록의 변경 사건과 선심사 회신 연결이 계기
      question: 설계사가 대화로 직접 재확인을 요청하는 진입도 두는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 재확인 결과는 표시만 하고 입력값 변경은 설계사가 확정'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 민감정보를 다시 조회함
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 변경이 닿는 입력 찾기
      mode: LLM 판단
    - step: 가입 조건 재대조
      mode: 규칙
information:
  request-context:
  - case
  confirmed-needs:
  - case
  existing-coverage:
  - policy
  insured-profile:
  - party
  product-conditions:
  - product
  underwriting-criteria:
  - rule
  response-requests:
  - uw
  - application
outputs:
  input-check:
  - quote
  eligibility-result:
  - quote
  referral-items:
  - uw
  recheck-result:
  - quote
information_change:
  request-context:
    current: 설계사의 요청 의도와 고객의 변경 요청은 메모나 통화로 오가고 가입설계와 이어지지 않는 것으로 봄 (가설).
    difference: 요청 이해와 다음 행동 제안과 상담 건 기록이 상담 건, 변경 의도, 가용 시간을 정리해 넘김.
  confirmed-needs:
    current: 부족 보장은 보장분석 시스템에, 상담에서 들은 니즈는 설계사 메모에 있는 것으로 봄 (가설).
    difference: 고객 상황·니즈 분석이 확인된 니즈와 근거를 넘김.
  existing-coverage:
    current: 기존 계약과 가입 담보는 계약 원장과 보장분석 시스템에서 조회함 (가설).
  insured-profile:
    current: 피보험자의 나이, 성별, 직업, 계약 관계는 고객 원장에 있음 (가설). 고지 관련 진술은 상담에서 받음.
  product-conditions:
    current: 상품 버전별 필수 입력과 가입 조건은 상품 규칙 시스템에 있음 (가설).
  underwriting-criteria:
    current: 인수기준과 선심사 대상 기준은 승인된 문서와 규칙으로 관리함 (가설).
    difference: 업무 지식 안내가 근거와 적용일을 함께 넘김.
  response-requests:
    current: 선심사 회신의 추가 요청은 선심사 시스템 화면에서 설계사가 읽음 (가설).
    difference: 선심사 요청·결과 정리가 회신을 상담·가입설계 건에 연결해 추가 요청 항목을 넘김.
judgments:
  information:
    request-context:
      value: 기존 고도화
      basis: 활동 기록은 있던 정보이고 상담 건 단위로 의도를 정리해 넘기는 부분이 더해짐.
      confidence: 낮음
      confidence_note: 양사 활동 기록의 구조 확인 전
      changes_if: 상담 건 단위 기록이 이미 있으면 기존 유지
    confirmed-needs:
      value: 기존 고도화
      basis: 보장분석 결과는 있던 정보이고 상담 진술과 함께 확인 상태를 붙인 니즈가 더해짐.
      confidence: 보통
      confidence_note: model.customer-needs의 구분을 따름
      changes_if: 보장분석 결과가 가입설계로 넘어오지 않으면 연계부터 필요
    existing-coverage:
      value: 기존 유지
      basis: 공식 원장 조회.
      confidence: 보통
      confidence_note: 타사 계약의 조회 범위 확인 전
      changes_if: 타사 보장을 조회할 수 없으면 고객 진술로 받는 항목이 더해짐
    insured-profile:
      value: 기존 유지
      basis: 고객 원장의 기본 정보.
      confidence: 보통
      confidence_note: 직업 등급 같은 항목의 최신성 확인 전
      changes_if: 원장 값이 낡아 상담에서 다시 받는 일이 잦으면 확인 절차가 더해짐
    product-conditions:
      value: 기존 유지
      basis: 확정된 상품 규칙.
      confidence: 보통
      confidence_note: 필수 입력 목록을 따로 뽑을 수 있는지 확인 전
      changes_if: 목록이 화면 정의로만 있으면 목록을 정리하는 일이 필요
    underwriting-criteria:
      value: 기존 유지
      basis: 승인된 기준 문서와 규칙.
      confidence: 보통
      confidence_note: 기준의 구조화 수준 확인 전
      changes_if: 기준이 문서로만 있으면 조회 방식이 달라짐
    response-requests:
      value: 기존 고도화
      basis: 회신은 있던 정보이고 건에 연결된 항목으로 넘어오는 부분이 더해짐.
      confidence: 낮음
      confidence_note: 회신 형식 확인 전
      changes_if: 회신이 정형 항목으로 오면 연결만으로 충분
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 상담 기록과 대화에서 가입설계에 필요한 값을 찾는다 (요건 collect).
      추론과 업무 흐름: 수집, 누락 확인, 가입 조건 대조, 재확인의 순서가 정해져 있다 (4절). 가입 조건은 상품 규칙이 판정한다 (요건 eligibility).
      리스크와 안전: 추정은 입력으로 쓰지 않고 확인 질문으로 돌린다. 인수 가능 여부를 예상해 적지 않는다 (요건 refer).
      비용과 성과: 값을 찾는 단계만 LLM이 맡고 대조는 규칙이다.
    confidence: 보통
    confidence_note: 입력을 화면에서 직접 받는 비중을 모름
    changes_if: 입력을 화면 양식으로만 받으면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 상담 기록에서 잘못 찾은 입력값
  who: 담당 설계사
  how: 입력 확인 결과에서 값을 고치거나 '확인 필요'로 되돌린다. 고친 값과 출처가 상담 건에 남는다.
- wrong: 누락 지적이 틀리거나 빠짐
  who: 기능 운영 담당
  how: 주마다 검수 표본을 필수 입력 목록과 대조하고 목록이나 판단 기준을 고친다.
- wrong: 가입 조건 판정이 틀림
  who: 상품 규칙 담당
  how: 규칙 원천을 고친다. 이 기능은 판정을 바꾸지 않고 문의 경로를 안내한다.
cases:
- missing-input-item
- stated-not-confirmed
- age-limit
- referral-flag
- budget-change-no-impact
- response-extra-input
```

#language 다국어 설명 지원 기능 명세 (업무 그룹: 글로벌·콘텐츠 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: language
title: 다국어 설명 지원 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: global-content
principles:
- shared-consultation-record
permissions:
- PRM-C08
- PRM-C13
- PRM-P045
- PRM-P127
- PRM-A250
- PRM-A251
- PRM-A252
- PRM-A253
- PRM-A254
- PRM-A255
- PRM-A256
- PRM-A257
- PRM-A258
- PRM-A259
- PRM-D062
requirements:
- id: language.translate
  information:
  - reviewed-explanation
  - glossary
  - language-need
  collaboration:
  - - explain-and-confirm-design
    - language-needed
  outputs:
  - translation-draft
  cases:
  - term-without-equivalent
  - unsupported-language
  version: 1
  performer: agent.language
  handoffs:
  - translation
  change:
    current: 외국인 고객 상담에서는 설계사가 직접 통역하거나 지인·번역 앱의 도움을 받고, 회사가 준비한 외국어 자료는 일부 상품과 언어에만 있는 것으로 봄 (가설). 고객별 설계안의 설명을 번역해 주는 기능은 없을 것으로 봄.
    difference: 설계사가 검토한 한국어 설명을 원문으로 삼아 고객의 언어로 번역 초안을 만들고, 보험 용어는 승인된 대역어를 씀. 대역어가 없는 용어는 원어와 풀이를 함께 적음. 원문에 없는 내용을 더하지 않음.
    kpi_path:
    - - customer-understanding
      - translation-quality
      - 승인 원문과 대역어로 번역해 검수 번역에서 핵심 의미가 일치하는 비율이 오른다.
    - - new-channel-sales
      - foreign-remote-conversion
      - 외국어 상담에서 설명이 끊기지 않아 상담이 계약으로 이어지는 비율이 오른다.
    - - customer-understanding
      - understanding
      - 외국어 고객이 자기 언어로 보장·보험료·제외사항을 안내받아 확인 질문을 충족하는 고객이 늘어난다.
    measure: 검수 번역 가운데 보장·수치·제외사항·기한이 승인 원문과 일치한 비율(언어별), 설계사나 검수자가 번역을 고친 비율.
    needs:
      data:
      - 설계사가 검토한 한국어 설명
      - 언어별 보험 용어 대역어
      - 고객의 안내 언어
      control:
      - 지원 언어의 범위와 언어별 검수 기준
      - 원문에 없는 내용의 추가 금지
      - 번역본에 한국어 원문이 기준임을 표시
      habit:
      - 번역 전에 한국어 설명을 먼저 검토해 확정함
    risks:
    - risk: 보험 용어가 그 나라의 다른 제도 용어로 옮겨져 뜻이 달라짐
      alternative: 승인 대역어만 쓰고 없는 용어는 원어와 풀이를 함께 적음
    - risk: 검수할 사람이 없는 언어까지 번역이 나감
      alternative: 검수 기준이 있는 언어만 지원하고 그 밖은 통역 안내로 돌림
  judgments:
    class:
      value: 신규
      basis: 고객별 설명을 번역해 원문과 맞추는 일은 시스템에 없고 설계사나 통역이 하던 일.
      confidence: 보통
      confidence_note: 양사 외국어 자료와 통역 지원의 범위 확인 전
      changes_if: 회사가 번역 서비스나 외국어 표준 자료를 이미 운영하면 기존 고도화 (Q-language-01)
      impact: 큼
    kpi_path:
      translation-quality:
        value: 근거 있음
        basis: 지표가 이 요건의 산출물인 번역을 직접 검수함.
        confidence: 보통
        confidence_note: 언어별 검수자 확보 여부 확인 전
        changes_if: 검수자가 없는 언어는 측정 불가
      foreign-remote-conversion:
        value: 기여 근거 약함
        basis: 전환은 상품, 가입 조건, 고객 결정이 함께 정하고 외국인 상담 건수도 모름.
        confidence: 낮음
        confidence_note: 외국인 상담 규모 자료 없음
        changes_if: 외국인 상담이 충분하고 언어 장벽이 이탈 사유로 확인되면 근거 있음 (Q-language-02)
      understanding:
        value: 근거 있음
        basis: 번역 안내의 목적이 한국어가 익숙하지 않은 고객의 이해이고 지표가 그 이해를 확인 질문으로 잰다. 번역이 이해율을 올린다는 자료는 없다.
        confidence: 낮음
        confidence_note: 외국어 상담에서 확인 질문을 같은 기준으로 받는지 확인 전
        changes_if: 외국어 상담의 이해 확인을 따로 재지 않으면 뺀다
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      - 의도 3
      basis: 설명의 버전이 여럿이고 번역은 고객에게 나간다.
      confidence: 보통
      confidence_note: 번역을 설명 화면에서만 시작하는지 확인 전
      changes_if: 승인한 버전이 늘 하나로 정해지면 필요 없음으로 둔다.
  questions:
  - id: Q-language-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 외국인 고객 상담에 지금 쓰는 외국어 자료, 통역 지원, 지원 언어를 확인하고 싶습니다. 외국인 고객의 가입 조건 제한도 함께 확인이 필요합니다.
    status: 열림
  - id: Q-language-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 외국인·비대면 상담의 건수와 주된 언어, 상담이 멈추는 이유를 확인할 자료가 있습니까?
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 번역 초안은 새로 생기는 산출물 (6절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 고객별 설명 글을 다른 언어로 옮기며 용어 맥락을 지켜야 함. 추론과 업무 흐름: 대역어가 없으면 풀이로 바꾸는 예외 처리. 리스크와 안전: 수치와 기한은 대조 요건이 따로 확인하고 설계사가 검토. 비용과 성과: 사람 번역보다 빠르고 표준 자료는 고객별
        설명을 못 담음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 다른 언어 안내를 요청할 때 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 설명 요청에서 이어짐
      question: 고객의 안내 언어를 고객 정보에서 받아 먼저 제안할지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 고객에게 나가는 안내는 설계사가 확인하고 정함 (과제 설명)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 외국어 권유·설명 자료의 승인 기준이 필요
      question: 번역 안내의 효력과 한국어 원문 우선 문구를 준법 담당이 정해야 합니다.
      decided: null
      decided_reason: null
- id: language.verify
  information:
  - reviewed-explanation
  - design-figures
  - disclosure-items
  uses_outputs:
  - translation-draft
  collaboration:
  - - explain-and-confirm-design
    - language-needed
  outputs:
  - source-comparison
  cases:
  - amount-mismatch
  - omitted-exclusion
  version: 1
  performer:
  - rule.translation-check
  - agent.language
  handoffs: []
  models:
  - content.disclosure-checklist
  change:
    current: 번역이 원문과 맞는지 확인하는 절차는 없고, 통역이나 번역 앱의 결과를 그대로 믿는 것으로 봄 (가설).
    difference: 번역 초안의 금액, 보장 항목, 면책·제외사항, 기한을 원문과 항목별로 대조하고 다르거나 빠진 곳을 표시함. 필수 설명 항목이 번역에서도 빠지지 않았는지 점검표로 확인하고, 한국어로 되옮긴 글을 함께 보여 줌.
    kpi_path:
    - - new-channel-sales
      - multilingual-accuracy
      - 수치와 기한을 원문과 대조해 금액·보장·면책·기한이 모두 일치하는 번역의 비율이 오른다.
    measure: 검수한 번역 가운데 금액·보장·면책·기한이 승인 원문과 모두 일치한 비율, 대조가 놓친 불일치의 수.
    needs:
      data:
      - 원문과 번역의 항목별 짝
      - 확정 수치
      - 필수 설명 점검표
      control:
      - 불일치가 남은 번역은 검토 완료로 두지 않음
      - 대조 결과 기록
      habit:
      - 표시된 불일치를 확인하고 닫음
    risks:
    - risk: 숫자는 맞지만 문장의 뜻이 달라진 것을 놓침
      alternative: 되옮긴 글을 원문과 나란히 보여 주고 면책·제외사항은 언어별 검수자의 표본 검수를 둠
    - risk: 통화나 날짜 표기 차이를 불일치로 잘못 지적함
      alternative: 표기 규칙을 언어별로 정해 대조에 반영함
  judgments:
    class:
      value: 신규
      basis: 번역과 원문을 항목별로 대조하는 일은 시스템에 없던 확인.
      confidence: 보통
      confidence_note: 외국어 자료의 검수 절차 확인 전
      changes_if: 회사에 외국어 자료 검수 절차가 있으면 그 절차에 맞춤 (Q-language-03)
      impact: 보통
    kpi_path:
      multilingual-accuracy:
        value: 근거 있음
        basis: 지표 산식이 이 요건의 대조 항목과 같음.
        confidence: 보통
        confidence_note: 언어별 검수 기준 확인 전
        changes_if: 검수자가 없는 언어는 측정 불가
  questions:
  - id: Q-language-03
    kind: 확인
    company: 회사별
    to: 준법
    text: 외국어 안내 자료를 누가 검수하고 승인하는지, 언어별 검수자가 있는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 원문 대조는 번역 초안과 함께 새로 생기는 확인 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '데이터와 맥락: 금액, 기한, 담보 이름은 정형 값의 대조. 추론과 업무 흐름: 대조 경로가 고정이고 문장의 뜻 차이만 해석이 필요. 리스크와 안전: 수치 불일치는 놓치면 안 되므로 규칙이 일관됨. 비용과 성과: 규칙 대조가 싸고 빠름'
      question: 면책·제외사항 문장의 뜻 대조를 어느 수준까지 자동으로 할지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 번역 초안이 만들어지거나 고쳐질 때마다
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 번역 뒤 자동으로 이어짐
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 대조 결과는 내부 표시이고 불일치를 닫는 일은 설계사나 검수자가 함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 면책·제외사항의 번역 오류는 불완전판매로 이어짐
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 금액·기한·담보 이름 대조
      mode: 규칙
    - step: 되옮기기와 뜻이 달라진 문장 표시
      mode: LLM 판단
- id: language.review
  information:
  - language-need
  uses_outputs:
  - translation-draft
  - source-comparison
  collaboration:
  - - explain-and-confirm-design
    - language-needed
  outputs:
  - translated-guide
  cases:
  - advisor-cannot-read
  version: 1
  performer:
  - 사람
  - app.work-screen
  handoffs:
  - translated
  change:
    current: 번역 초안이 없으므로 검토 절차도 없음 (가설). 설계사가 통역 내용이 맞는지 확인할 방법이 없음.
    difference: 번역 초안, 원문 대조 결과, 되옮긴 글을 설계사에게 나란히 제시하고, 설계사가 확인한 판만 고객 안내에 씀. 설계사가 그 언어를 읽지 못하면 되옮긴 글과 대조 결과로 확인하고, 불일치가 남으면 전달하지 않음.
    kpi_path:
    - - new-channel-sales
      - multilingual-accuracy
      - 불일치가 남은 번역이 고객에게 나가지 않아 전달된 안내의 일치율이 지켜진다.
    measure: 고객에게 전달된 번역 안내 가운데 설계사 확인 기록이 있는 비율, 불일치 표시가 남은 채 전달된 건수.
    needs:
      data:
      - 번역 초안과 대조 결과
      - 확인한 사람과 시각
      control:
      - 확인 전 번역은 고객 전달에 쓰지 못함
      - 한국어 원문이 기준이라는 문구를 함께 전달
      habit:
      - 되옮긴 글과 불일치 표시를 읽고 확인함
    risks:
    - risk: 설계사가 읽지 못하는 언어를 형식적으로 확인함
      alternative: 언어별 검수자의 표본 검수를 두고 면책·제외사항은 승인된 번역 문구만 쓰게 함
  judgments:
    class:
      value: 신규
      basis: 번역 초안이 새로 생기므로 그 검토와 전달 확인도 없던 절차.
      confidence: 보통
      confidence_note: 외국어 안내의 승인 주체 확인 전
      changes_if: 준법이나 전담 검수자가 승인해야 하면 결정권자가 바뀜 (Q-language-04)
      impact: 보통
    kpi_path:
      multilingual-accuracy:
        value: 기여 근거 약함
        basis: 지표는 번역의 일치율을 재고 검토는 나가는 것을 막는 장치.
        confidence: 낮음
        confidence_note: 설계사가 읽지 못하는 언어에서 검토의 효과를 모름
        changes_if: 전달한 건과 전달하지 않은 건의 일치율 차이가 확인되면 근거 있음
  questions:
  - id: Q-language-04
    kind: 논의
    company: 공통
    to: 준법
    text: 설계사가 읽지 못하는 언어의 번역 안내를 누가 확인하고 전달을 정할지 정해야 합니다.
    options:
    - 설계사가 되옮긴 글과 대조 결과로 확인
    - 언어별 검수자가 승인한 문구만 조합해 쓰고 설계사가 확인
    - 전담 검수자가 건별로 승인
    recommendation: 둘째 안. 면책·제외사항을 승인된 번역 문구로 고정해야 설계사 확인이 뜻을 가짐.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 번역 안내의 검토와 전달 확인은 새로 생기는 절차 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 사람
      confidence: 보통
      basis: '데이터와 맥락: 판단 재료는 대조 결과와 되옮긴 글로 주어짐. 추론과 업무 흐름: 전달 여부는 고객과 상담 상황을 아는 설계사의 결정. 리스크와 안전: 고객에게 나가는 것은 설계사가 정함. 비용과 성과: 검토 화면만 필요'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 번역, 원문, 대조 결과를 나란히 봄
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 고객에게 나가는 안내는 설계사가 확인하고 정함 (과제 설명)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 외국어 권유·설명 자료의 전달
      question: 승인 주체(Q-language-04)가 정해져야 합니다.
      decided: null
      decided_reason: null
information:
  reviewed-explanation:
  - disclosure-record
  design-figures:
  - quote
  glossary:
  - content
  language-need:
  - party
  disclosure-items:
  - rule
outputs:
  translation-draft:
  - content
  source-comparison:
  - content
  translated-guide:
  - content
information_change:
  reviewed-explanation:
    current: 외국어 안내의 원문은 상품설명서나 설계사의 말이고 건별로 고정되지 않음 (가설).
    difference: 상품·가입설계 설명이 설계사가 검토한 설명과 보험 용어를 넘김.
  design-figures:
    current: 확정 수치는 가입설계서에 있음 (가설).
  glossary:
    current: 언어별 보험 용어 대역어는 회사 차원에서 정해 둔 것이 없거나 일부 자료에만 있을 것으로 봄 (가설).
    difference: 승인된 대역어를 번역과 대조의 기준으로 씀.
  language-need:
    current: 고객이 원하는 안내 언어는 설계사가 알고 있고 고객 정보에 없을 가능성이 높음 (가설).
    difference: 안내 언어를 상담 건에서 확인해 받음.
  disclosure-items:
    current: 상품별 필수 설명 항목은 준법이 관리하는 점검표에 있을 것으로 봄 (가설).
judgments:
  information:
    reviewed-explanation:
      value: 기존 고도화
      basis: 설명 자료는 있던 것이고 설계안 버전에 묶인 승인본이 원문으로 더해짐.
      confidence: 보통
      confidence_note: 상품·가입설계 설명 명세의 가설을 따름
      changes_if: 승인본 고정이 빠지면 번역의 원문을 정할 수 없음
    design-figures:
      value: 기존 유지
      basis: 검증된 설계안의 수치.
      confidence: 보통
      confidence_note: 항목 단위 조회 가능 여부 확인 전
      changes_if: 수치를 항목으로 받지 못하면 대조가 글자 비교로 바뀜
    glossary:
      value: 신규
      basis: 설계사 현장에서 쓰는 승인된 대역어 목록은 없던 자료로 봄.
      confidence: 낮음
      confidence_note: 외국어 자료의 용어 관리 확인 전
      changes_if: 외국어 상품설명서에 쓰는 용어집이 있으면 기존 유지
    language-need:
      value: 기존 고도화
      basis: 고객 기본 정보는 있던 것이고 안내 언어 항목이 더해짐.
      confidence: 낮음
      confidence_note: 고객 정보의 국적·언어 항목 확인 전
      changes_if: 안내 언어를 이미 관리하면 기존 유지
    disclosure-items:
      value: 기존 유지
      basis: 회사에 이미 있을 것으로 본 점검표.
      confidence: 보통
      confidence_note: 점검표의 유무와 형식 확인 전
      changes_if: 점검표가 없으면 새로 만드는 자료가 됨
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 설계사가 검토한 한국어 설명과 보험 용어 대역어를 쓴다 (요건 translate).
      추론과 업무 흐름: 번역, 원문 대조, 설계사 확인의 순서가 정해져 있다 (4절).
      리스크와 안전: 원문에 없는 내용을 더하지 않고 금액과 기한을 원문과 대조한다 (요건 verify).
      비용과 성과: 번역만 LLM이 맡고 대조는 규칙이다.
    confidence: 보통
    confidence_note: 지원할 언어와 검수자를 모름
    changes_if: 승인된 번역 문구만 쓰기로 하면 애플리케이션으로 본다.
    impact: 작음
    decided: null
    decided_reason: null
correction:
- wrong: 번역의 용어나 문장
  who: 담당 설계사 또는 언어별 검수자
  how: 검토 화면에서 고친다. 고친 번역은 다시 원문 대조를 거친다.
- wrong: 대조가 불일치를 놓침
  who: 기능 운영 담당과 언어별 검수자
  how: 언어별 표본 검수에서 원문과 대조하고 대조 기준과 대역어를 고친다.
- wrong: 이미 전달한 번역 안내에서 오류가 확인됨
  who: 담당 설계사
  how: 고객에게 한국어 원문을 기준으로 정정 안내를 하고 상담 건에 남긴다.
cases:
- term-without-equivalent
- unsupported-language
- amount-mismatch
- omitted-exclusion
- advisor-cannot-read
```

#likelihood 가망고객 가입 가능성 분석 기능 명세 (업무 그룹: 고객 정보 분석)

```yaml
okf_version: '0.3'
type: Functional Specification
id: likelihood
title: 가망고객 가입 가능성 분석 기능 명세
status: draft
version: 4
updated: '2026-11-16'
work_group: customer-analysis
principles:
- work-prioritization
- advisor-context-and-intent
permissions:
- PRM-C04
- PRM-P007
- PRM-P008
- PRM-P105
- PRM-P111
- PRM-A013
- PRM-A271
- PRM-A272
- PRM-D037
- PRM-D043
requirements:
- id: likelihood.score
  information:
  - prospect-profile
  - assignment
  collaboration: []
  outputs:
  - score
  cases:
  - missing-attribute
  version: 1
  performer:
  - app.lead-scoring
  - rule.lead-score
  handoffs: []
  change:
    current: 가망고객의 속성과 유입 경로에 점수나 등급을 매기는 규칙 기반 점수가 CRM이나 마케팅 시스템에 있을 것으로 봄 (가설). 설계사에게 보이는지는 회사마다 다를 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 규칙 기반 점수는 디지털 시대 보험사에 이미 있는 기능으로 분류 기준이 예로 듦 (103 명세 틀 2장). 점수를 계산하는 방식은 이번에 바뀌지 않음.
      confidence: 보통
      confidence_note: 두 회사에 가망고객 점수가 실제로 있는지 확인 전
      changes_if: 가망고객 점수가 없는 회사가 있으면 그 회사에서는 새 기능이 되어 기존 고도화나 신규로 바뀜 (Q-likelihood-01)
      impact: 큼
  questions:
  - id: Q-likelihood-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 가망고객에 점수나 등급을 매기는 기능이 지금 있는지, 무엇으로 계산하는지, 설계사가 그 값을 보는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 규칙 기반 점수는 디지털 시대 보험사에 이미 있는 기능으로 분류 기준이 예로 듦 (103 명세 틀 2장).'
      question: 두 회사 모두 가망고객 점수를 운영하는지 확인이 필요합니다 (Q-likelihood-01).
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '데이터와 맥락: 가망고객 속성과 이력은 정형. 추론과 업무 흐름: 정해진 식으로 점수를 계산함. 리스크와 안전: 점수는 순위 근거의 하나로만 쓰이고 접촉은 설계사가 정함. 비용과 성과: 정기 배치로 전체를 계산함. 점수만 계산하는 요건이라 일반 애플리케이션으로 두고
        예측 모델은 models로 가리킴(106 결정 6).'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
  models:
  - model.prospect-likelihood
- id: likelihood.history
  information:
  - contact-history
  - conversion-history
  uses_outputs:
  - score
  collaboration: []
  outputs:
  - score
  cases:
  - thin-history
  - old-history-only
  version: 1
  performer: app.prospect-score
  handoffs:
  - history
  models:
  - model.prospect-likelihood
  change:
    current: 점수는 가망고객의 속성과 유입 경로 같은 고정 정보로 계산하고, 설계사가 실제로 연락한 결과와 고객 반응은 점수에 들어가지 않을 것으로 봄 (가설).
    difference: 상담 건 기록에 쌓인 과거 접촉, 고객 반응, 단계 전환 이력을 점수의 입력에 더한다. 이력이 얕은 가망고객은 점수를 내지 않고 근거 항목만 제공한다. 예측 기간을 정해 그 기간 안의 가입 가능성으로 읽게 한다.
    kpi_path:
    - - qualified-conversations
      - lead-ranking
      - 실제 접촉과 반응 이력이 들어가면 성립 고객과 미성립 고객을 가르는 점수의 변별력이 오른다.
    measure: 시간을 나눈 검증 표본에서 성립 고객의 점수가 미성립 고객보다 높았던 쌍의 비율을 이력 반영 전후로 비교
    needs:
      data:
      - 가망고객별 과거 접촉 시도와 결과
      - 고객 반응과 단계 전환 이력
      - 계약 성립 기록
      control:
      - 점수 입력에서 뺄 항목(수수료, 민감정보, 개인신용정보, 차별 소지 항목)의 기준
      - 점수 기준 버전과 검증 결과의 기록
      habit:
      - 연락을 시도한 결과와 고객 반응을 건마다 기록에 남긴다
    risks:
    - risk: 이력이 얕거나 설계사마다 기록 습관이 달라 점수가 기록을 많이 남긴 고객 쪽으로 쏠린다
      alternative: 이력 건수가 기준에 못 미치면 점수 대신 근거 항목 목록만 제공한다 (model.prospect-likelihood의 낮춤 조건)
    - risk: 점수가 낮은 가망고객이 연락 기회에서 계속 밀린다
      alternative: 점수는 순서 판단의 보조 근거로만 쓰고 고객의 필요와 약속이 먼저라는 접촉 추천의 기준을 유지한다
  judgments:
    class:
      value: 기존 고도화
      basis: 규칙 기반 점수는 있던 기능이고, 실제 접촉과 반응 이력을 입력에 더해 점수가 결과에 따라 달라지게 하는 부분이 바뀜.
      confidence: 낮음
      confidence_note: 점수 기능의 보유와 가망고객 이력의 양·품질을 모두 모름 (102 설계 부록 4)
      changes_if: 점수 기능이 없으면 신규, 이력을 이미 점수에 쓰고 있으면 기존 유지 (Q-likelihood-01, Q-likelihood-02)
      impact: 보통
    kpi_path:
      lead-ranking:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의함 (function-outcomes의 lead-ranking).
        confidence: 보통
        confidence_note: 지표는 정의돼 있으나 이력이 변별력을 실제로 올리는지는 검증 전
        changes_if: 검증 표본에서 변별력이 오르지 않으면 이력 반영을 빼고 근거 항목 제시만 남김
  questions:
  - id: Q-likelihood-02
    kind: 확인
    company: 회사별
    to: IT
    text: 가망고객의 과거 접촉 시도, 고객 반응, 단계 전환, 계약 성립 이력이 몇 년 치, 어떤 항목으로 남아 있는지 알려 주세요.
    status: 열림
  - id: Q-likelihood-03
    kind: 논의
    company: 공통
    to: 현업
    text: 가입 가능성을 어느 기간 안의 가입으로 볼지(예측 기간) 정해야 합니다.
    options:
    - 30일
    - 90일
    - 실제 가입 소요 시간의 분포와 설계사 업무 주기를 본 뒤 정한다
    recommendation: 분포와 업무 주기를 본 뒤 정한다. 업무 분류 단계에서 이미 그렇게 정했다.
    status: 열림
  - id: Q-likelihood-04
    kind: 논의
    company: 공통
    to: 준법
    text: 점수 입력에서 뺄 항목을 정해야 합니다. 수수료와 수당은 구조의 전제로 이미 뺐습니다.
    options:
    - 건강 같은 민감정보, 소득·재산 같은 개인신용정보, 차별 소지 항목을 모두 뺀다
    - 고객이 동의한 범위의 항목은 쓴다
    recommendation: 모두 뺀다. 순서 판단의 보조 근거에 민감정보와 개인신용정보를 쓸 이유가 약하다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 점수 기능에 입력을 더하는 일로 봄. 점수 기능의 보유가 확인 전
      question: 점수 기능이 없으면 새 기능 추가로 바꿔야 합니다 (Q-likelihood-01).
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 접촉 횟수, 반응, 단계 전환 같은 정형 이력. 추론과 업무 흐름: 정해진 산식이나 학습된 점수 기준의 계산이라 경로가 고정. 리스크와 안전: 같은 입력에 같은 점수가 나와야 검증하고 설명함. 비용과 성과: 가망고객 전체를 한꺼번에 계산해
        에이전트가 맞지 않음'
      question: 통계로 학습한 점수 계산을 분류 틀의 일반 애플리케이션과 규칙 가운데 어디에 둘지 정해 주세요. 틀에 예측 모델에 해당하는 값이 없습니다.
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 낮음
      basis: 업무상 요구는 설계사가 하루 일을 시작할 때 최신 점수가 있는 것. 갱신 조건은 업무 분류 단계에서 검토 중인 요건으로 남음
      question: 새 접촉 결과가 들어올 때마다 그 가망고객만 다시 계산해야 하는지, 하루 한 번이면 되는지 확인이 필요합니다 (Q-likelihood-06).
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담 건 기록에서 이력을 받고 (후보 연결 history) 결과는 순위와 산출 근거 제시가 씀
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 점수는 접촉 추천의 보조 근거이고 고객에게 나가지 않음. 순서는 접촉 추천과 설계사가 정함. 기준 변경은 운영 담당의 검증을 거침'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객을 점수로 가르는 일이라 입력 항목과 이용 범위의 검토가 필요해 보임. 고영향 AI 해당 여부는 확인 전
      question: 가망고객 점수를 회사 AI 활용 통제에서 어떻게 분류하는지 준법감시 확인이 필요합니다 (Q-likelihood-04).
      decided: null
      decided_reason: null
- id: likelihood.evidence
  information:
  - prospect-profile
  - contact-history
  uses_outputs:
  - score
  collaboration:
  - - work-priority-and-timing
    - prospect-ranking
  outputs:
  - ranking-evidence
  cases:
  - stale-score
  - contract-customer-request
  - evidence-shown
  version: 1
  performer: app.prospect-score
  handoffs:
  - score
  models:
  - model.prospect-likelihood
  change:
    current: 점수나 등급이 있어도 값만 보이고 왜 그 값인지, 언제 계산했는지는 설계사가 알기 어려울 것으로 봄 (가설).
    difference: 가입 가능성과 함께 주요 근거 항목, 산정 시점, 한계(오래됨, 이력 부족)를 접촉 추천에 제공한다. 접촉 추천은 가망고객 사이의 순서를 가를 때 보조 근거로만 쓰고 설계사는 근거를 보고 순서를 고친다.
    kpi_path:
    - - qualified-conversations
      - lead-consultation
      - 근거가 보이는 순위를 본 설계사가 가능성이 높은 배정 가망고객에게 먼저 연락해 상담에 닿는 비율이 오른다.
    - - channel-productivity
      - recommendation-to-consultation
      - 접촉 추천이 가망고객 순서를 가를 때 이 근거를 써서 추천한 고객이 실제 상담을 시작하는 비율에 기여한다.
    measure: 근거가 함께 제공된 점수의 비율, 산정 시점이 기준보다 오래된 점수를 한계 표시 없이 제공한 건수, 배정 가망고객의 상담 도달률
    needs:
      data:
      - 점수에 쓰인 주요 항목과 기여 방향
      - 산정 시점과 기준 버전
      control:
      - 설계사에게 근거로 보일 수 있는 항목의 범위
      habit:
      - 점수만 보고 정하지 않고 근거와 고객의 약속을 함께 본다
    risks:
    - risk: 설계사가 점수를 고객에 대한 평가로 읽고 낮은 점수의 가망고객을 방치한다
      alternative: 점수를 순위 숫자로 보이지 않고 근거 항목과 함께 보이며, 접촉 추천의 이유에는 고객의 필요와 약속을 먼저 적는다
    - risk: 오래된 점수가 최신처럼 쓰인다
      alternative: 산정 시점을 늘 함께 넘기고 기준보다 오래되면 한계로 표시해 접촉 추천이 다른 근거로 판단하게 한다
  judgments:
    class:
      value: 기존 고도화
      basis: 점수 조회는 있던 기능이고, 근거와 산정 시점, 한계를 붙여 다른 기능과 설계사가 판단에 쓰게 하는 부분이 달라짐.
      confidence: 보통
      confidence_note: 지금 점수 화면이 근거를 보이는지 확인 전
      changes_if: 지금도 점수와 함께 주요 근거가 설계사에게 보이면 기존 유지 (Q-likelihood-01)
      impact: 보통
    kpi_path:
      lead-consultation:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적음. 상담 도달은 접촉 추천과 설계사 실행을 거치는 간접 경로임.
        confidence: 보통
        confidence_note: 접촉 추천을 거치는 간접 경로 (102 설계 부록 3)
        changes_if: 점수가 접촉 순서에 실제로 쓰이지 않으면 기여 근거 약함
      recommendation-to-consultation:
        value: 근거 있음
        basis: 102 설계 부록 3이 닿을 수 있는 지표로 듦. 전략 성과 문서의 기여 기능에는 이 기능이 아직 없음.
        confidence: 보통
        confidence_note: 간접 경로이고 지표 쪽에 기여가 적혀 있지 않아 공용 변경 요청에 올림
        changes_if: 점수가 접촉 순서에 실제로 쓰이지 않으면 기여 근거 약함
  questions:
  - id: Q-likelihood-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 가망고객의 순서를 정할 때 지금 무엇을 보는지, 점수가 있다면 실제로 참고하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 점수 조회에 근거와 한계 표시를 더하는 일로 봄. 점수 기능의 보유가 확인 전
      question: 점수 기능이 없으면 새 기능 추가로 바꿔야 합니다 (Q-likelihood-01).
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 점수에 쓰인 항목과 산정 시점은 정형 정보. 추론과 업무 흐름: 주요 항목을 정해진 꼴로 보이는 고정 경로. 리스크와 안전: 근거는 계산에 실제 쓰인 항목 그대로여야 해 생성형 풀이를 피하는 편이 맞음. 비용과 성과: 조회가 잦아 정해진
        표시가 저렴'
      question: 근거를 정해진 항목 목록으로 보이면 충분한지, 고객 상황에 맞춘 문장 풀이가 필요한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 접촉 추천이 가망고객 사이의 순서를 가를 근거가 필요할 때 요청 (협업 요건 work-priority-and-timing의 prospect-ranking)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 접촉 추천이 부름 (연결 score). 설계사는 접촉 추천의 목록 안에서 근거를 봄
      question: 가능성과 근거만 따로 보는 화면이 설계사에게 필요한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 가능성과 근거는 판단 근거이고 순서는 접촉 추천이 제안해 설계사가 정함. 점수가 순위나 연락 기회를 혼자 정하지 않음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 담당 설계사에게 담당 가망고객의 근거를 보이는 일. 보일 수 있는 항목의 범위는 접촉·전환 이력 반영의 준법 검토 결과를 따름
      question: 근거로 보일 수 있는 항목의 범위를 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: likelihood.refresh
  information:
  - assignment
  uses_outputs:
  - score
  - ranking-evidence
  collaboration: []
  outputs:
  - score
  cases:
  - narrowed-range
  - new-contact-result
  version: 1
  performer: app.prospect-score
  handoffs: []
  change:
    current: 점수는 정해진 주기로 다시 계산하고, 설계사는 CRM 목록에서 배정일이나 유입 경로 같은 조건으로 가망고객을 걸러 볼 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 조건으로 목록을 거르는 일과 정해진 주기의 재계산은 CRM의 기본 기능으로 봄. 갱신 조건은 업무 분류 단계에서 검토 중으로 남아 낮은 쪽에 둠.
      confidence: 보통
      confidence_note: 지금의 갱신 주기와 조건이 확인 전
      changes_if: 새 접촉 결과가 들어올 때마다 그 가망고객만 바로 다시 계산해야 한다고 정하면 기존 고도화 (Q-likelihood-06)
      impact: 작음
  questions:
  - id: Q-likelihood-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 점수를 지금 언제 다시 계산하는지(주기, 계기), 설계사가 가망고객을 조건으로 걸러 보는 화면이 있는지, 새 접촉 결과가 순위에 얼마나 빨리 반영돼야 하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 조건으로 목록을 거르는 일과 정해진 주기의 재계산은 CRM의 기본 기능으로 봄.'
      question: 갱신 조건을 사건 기준으로 바꿔야 하는지 확인이 필요합니다 (Q-likelihood-06).
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
information:
  prospect-profile:
  - party
  assignment:
  - lead
  contact-history:
  - activity
  conversion-history:
  - journey-stage
outputs:
  score:
  - lead
  ranking-evidence:
  - lead
information_change:
  prospect-profile:
    current: 가망고객의 확인된 고객 정보는 CRM에 있을 것으로 봄 (가설)
  assignment:
    current: 유입 경로, 담당 설계사, 배정 상태와 일시는 CRM의 가망고객 관리에 있을 것으로 봄 (가설)
  contact-history:
    current: 연락 시도와 결과가 활동 기록에 남지만 가망고객 점수에는 쓰이지 않을 것으로 봄 (가설)
    difference: 상담 건 기록의 접촉과 반응 이력을 점수의 입력과 근거로 쓴다
  conversion-history:
    current: 가망고객이 상담, 가입설계, 계약으로 넘어간 이력은 단계 코드의 현재 값만 남을 것으로 봄 (가설)
    difference: 단계 전환 시점과 계약 성립 여부를 점수의 입력과 검증 기준으로 쓴다
judgments:
  information:
    prospect-profile:
      value: 기존 유지
      basis: 가망고객의 기본 정보는 CRM에 있는 정보임.
      confidence: 보통
      confidence_note: 회사별 보유 항목은 확인 전
      changes_if: 가망고객 정보가 설계사 개인에게만 있으면 기존 고도화
    assignment:
      value: 기존 유지
      basis: 유입 경로와 배정은 가망고객 관리의 기본 정보임.
      confidence: 보통
      confidence_note: 회사별 가망고객 관리 수준은 확인 전
      changes_if: 배정 이력이 남지 않으면 기존 고도화
    contact-history:
      value: 기존 고도화
      basis: 활동 기록은 있던 정보이고 가망고객 점수의 입력과 근거로 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 가망고객 이력의 양과 품질을 모름 (102 설계 부록 4)
      changes_if: 접촉 결과가 건마다 남지 않으면 신규 (Q-likelihood-02)
    conversion-history:
      value: 기존 고도화
      basis: 단계 코드는 있던 정보이고 전환 시점을 이력으로 남겨 점수에 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 전환 이력의 보존 여부가 확인 전
      changes_if: 전환 이력이 전혀 없으면 신규 (Q-likelihood-02)
  implementation:
    value: 애플리케이션
    basis:
      데이터와 맥락: 배정, 접촉, 전환 이력 같은 정형 데이터를 쓴다 (요건 score, history).
      추론과 업무 흐름: 점수 산출, 이력 반영, 근거 제시가 정해진 계산이다. 경로가 갈리지 않는다.
      리스크와 안전: 점수는 순서 판단의 근거일 뿐이고 설계사가 다르게 정할 수 있다 (2절 사용자와 결정권).
      비용과 성과: 예측 모델과 앱 기능으로 낼 수 있다. 네 요건 모두 LLM 단계가 없다.
    confidence: 보통
    confidence_note: 가입 가능성 모델을 고객사가 이미 갖고 있는지 모름
    changes_if: 근거 설명을 고객마다 문장으로 풀어 써야 하면 LLM을 쓰는 워크플로로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 특정 가망고객의 가능성이나 근거가 실제 상황과 다름
  who: 담당 설계사
  how: 접촉 추천에서 순서를 고치거나 보류하고 이유를 남긴다. 그 피드백은 상담·활동 기록을 거쳐 다음 제안과 점수 검증에 쓰인다. 점수 값은 설계사가 직접 고치지 않는다.
- wrong: 점수 기준 자체(변별력이 떨어짐, 특정 집단으로 쏠림)
  who: 가망고객 분석 운영 담당(후보)
  how: 시간을 나눈 검증 표본으로 변별력을 정기 점검한다. 기준에 못 미치면 점수 제공을 멈추고 근거 항목 목록만 제공하며 원인, 수정 담당, 재검증 시점을 남긴다.
- wrong: 점수에 들어간 고객 정보나 이력의 오류
  who: 원천 정보 담당 부서(확인 전)
  how: 설계사가 틀린 항목을 표시하면 원천 정정 절차로 넘기고, 정정 전에는 그 항목을 한계로 표시한다.
cases:
- missing-attribute
- thin-history
- old-history-only
- stale-score
- contract-customer-request
- evidence-shown
- narrowed-range
- new-contact-result
```

#media 세일즈 콘텐츠 제작 기능 명세 (업무 그룹: 접촉 활동 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: media
title: 세일즈 콘텐츠 제작 기능 명세
status: draft
version: 4
updated: '2026-11-16'
work_group: contact-support
principles:
- advisor-context-and-intent
permissions:
- PRM-C10
- PRM-P015
- PRM-P016
- PRM-P017
- PRM-P096
- PRM-P097
- PRM-P125
- PRM-P126
- PRM-A044
- PRM-A055
- PRM-A056
- PRM-A057
- PRM-A058
- PRM-A059
- PRM-A060
- PRM-A061
- PRM-A062
- PRM-A063
- PRM-D055
- PRM-D056
- PRM-D057
requirements:
- id: media.library
  information:
  - approved-product
  - approved-material
  collaboration: []
  outputs:
  - source-set
  cases:
  - expired-material
  version: 1
  performer: app.content-library
  handoffs:
  - media
  change:
    current: 준법 심의를 거친 상품 안내 자료와 제작 템플릿을 본사가 자료실에 올리고 설계사가 찾아 쓸 것으로 봄 (가설). 자료마다 승인 번호와 유효기간이 붙을 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 승인된 영업 자료를 모아 두고 조회하는 자료실은 디지털 시대 보험사에 있는 기능으로 봄. 조회 방식은 이번에 바뀌지 않음.
      confidence: 보통
      confidence_note: 회사별 자료실의 보유와 관리 항목이 확인 전
      changes_if: 승인 자료가 흩어져 있고 상품 버전이나 유효기간이 붙지 않으면 기존 고도화 (Q-media-01)
      impact: 보통
  questions:
  - id: Q-media-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 승인된 영업 자료와 제작 템플릿을 관리하는 자료실이 있는지, 자료마다 승인 번호·유효기간·적용 상품 버전이 붙는지, 설계사가 어디서 찾는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 승인된 영업 자료를 모아 두고 조회하는 자료실은 디지털 시대 보험사에 있는 기능으로 봄.'
      question: 자료실이 두 회사에 모두 있는지 확인이 필요합니다 (Q-media-01).
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: media.produce
  information:
  - approved-product
  - approved-material
  - production-brief
  uses_outputs:
  - source-set
  collaboration: []
  outputs:
  - content-draft
  cases:
  - video-script
  - no-approved-source
  version: 1
  performer: agent.media
  handoffs:
  - media
  change:
    current: 영업용 영상과 안내 자료는 본사 담당이나 외주 제작사가 템플릿과 제작 도구로 만들고, 일부는 설계사가 개인적으로 만들 것으로 봄 (가설).
    difference: 승인된 상품 정보와 제작 템플릿에서 영상 대본, 장면 구성, 안내 자료의 초안을 만든다. 문장마다 승인 근거와 적용 상품 버전을 붙인다. 승인 전에는 내부 초안으로만 둔다.
    kpi_path:
    - - customer-understanding
      - content-approval
      - 초안이 승인 상품 근거와 필수 문구를 처음부터 갖추면 검수에서 기준을 충족하는 콘텐츠 초안의 비율이 오른다.
    measure: 검수한 콘텐츠 초안 가운데 승인 상품 근거와 필수 문구를 충족한 비율, 제작 요청부터 심의에 올릴 초안까지 걸린 시간
    needs:
      data:
      - 승인된 상품 정보와 적용 버전
      - 승인된 표현과 제작 템플릿
      - 제작 요청의 주제·대상·형식
      control:
      - 승인 전 초안이 설계사와 고객에게 보이지 않는 기준
      - AI로 만든 영상·이미지의 표시 기준
      habit: []
    risks:
    - risk: 제작이 쉬워져 승인되지 않은 자료가 현장에 돈다
      alternative: 제작 요청과 초안을 한곳에서만 다루고 승인된 자료만 자료실에 올라가게 한다
    - risk: 영상 제작에 드는 비용이 쓰임새보다 크다
      alternative: 안내 자료 초안부터 시작하고 영상은 재사용 횟수를 본 뒤 넓힌다
  judgments:
    class:
      value: 기존 고도화
      basis: 템플릿 기반 제작과 본사 제작은 있던 일로 보고, 승인 상품 정보에서 초안을 생성하는 것이 달라짐. 신규와 사이에서 낮은 쪽으로 둠.
      confidence: 낮음
      confidence_note: 지금 누가 무엇으로 만드는지 모름
      changes_if: 제작 도구가 없고 전부 사람이 처음부터 만들고 있으면 신규 (Q-media-02)
      impact: 보통
    kpi_path:
      content-approval:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의함 (function-outcomes의 content-approval).
        confidence: 보통
        confidence_note: 지표는 정의돼 있으나 전략 성과와 잇는 경로가 약함 (102 설계 부록 3)
        changes_if: 콘텐츠 초안을 검수할 담당이 정해지지 않으면 잴 수 없음
  questions:
  - id: Q-media-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 영업용 영상과 안내 자료를 지금 누가 무엇으로 만드는지(본사, 외주, 설계사 개인), 한 건의 제작과 심의에 얼마나 걸리는지 알려 주세요.
    status: 열림
  - id: Q-media-03
    kind: 논의
    company: 공통
    to: 현업
    text: 콘텐츠 제작을 요청하는 사람을 누구로 둘지 정해야 합니다.
    options:
    - 본사 영업 콘텐츠 운영 담당만 요청한다
    - 설계사도 요청하고 본사가 승인한다
    recommendation: 본사 영업 콘텐츠 운영 담당만 요청하는 것으로 시작한다. 여러 고객에게 다시 쓰는 자료이고 심의 부담이 크다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 승인 상품 정보에서 초안을 생성하는 기능은 Project W에 새로 둔다고 봄. 기존 제작 도구의 보유가 확인 전
      question: 기존 제작 도구를 고쳐 쓰는지 확인이 필요합니다 (Q-media-02).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 상품 정보와 요청 주제를 읽어 대본과 구성을 생성해 높음. 추론과 업무 흐름: 형식과 대상에 따라 구성이 달라짐. 리스크와 안전: 승인 전에는 내부 초안이고 심의를 거침. 비용과 성과: 제작 비용 대비 재사용 효과의 기준선이 없음'
      question: 재사용 횟수와 제작 비용의 기준선이 확인되면 템플릿 채우기로 충분한지 견줄 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 제작 요청이 있을 때 시작. 상품 개정 때 기존 자료를 다시 만드는 계기는 확인 전
      question: 상품이 개정되면 관련 자료의 재제작을 자동으로 시작해야 하는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: 제작을 요청하는 사람이 본사 담당인지 설계사인지 정해지지 않아 진입점을 제안하지 않음
      question: 제작 요청자가 정해지면 화면과 대화 가운데 정할 수 있습니다 (Q-media-03).
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 지표의 note가 승인 전에는 내부 초안으로 관리한다고 적음. 승인권자가 누구인지는 확인 전'
      question: 콘텐츠 초안의 승인권자를 정해 주세요 (Q-media-04).
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 여러 고객에게 쓰는 영업 자료라 광고·안내 자료 심의 대상으로 봄. AI로 만든 영상의 표시 의무는 확인 전
      question: AI로 만든 영상과 이미지에 붙일 표시 기준을 준법에서 확인해 주세요.
      decided: null
      decided_reason: null
- id: media.review
  information:
  - disclosure-standard
  - approved-product
  uses_outputs:
  - content-draft
  collaboration: []
  outputs:
  - review-result
  cases:
  - missing-required-phrase
  - product-date-mismatch
  version: 1
  performer:
  - rule.disclosure-checklist
  - 사람
  handoffs:
  - media
  models:
  - content.disclosure-checklist
  change:
    current: 완성된 자료를 준법 담당이 심의하고, 필수 문구나 상품 적용일의 문제는 심의에서 반려돼 다시 만들 것으로 봄 (가설).
    difference: 심의에 올리기 전에 필수 설명 점검표와 상품 적용일로 초안을 미리 점검해 빠진 문구와 어긋난 버전을 표시한다. 점검을 통과한 초안만 심의에 올리고, 승인된 자료만 자료실에 올린다.
    kpi_path:
    - - customer-understanding
      - content-approval
      - 심의 전에 빠진 문구와 어긋난 적용일을 고치면 검수에서 기준을 충족하는 콘텐츠 초안의 비율이 오른다.
    measure: 검수한 콘텐츠 초안 가운데 기준을 충족한 비율, 심의에서 필수 문구나 적용일로 반려된 건수
    needs:
      data:
      - 콘텐츠 종류별 필수 문구
      - 상품 버전별 적용일
      - 심의 결과와 승인 번호
      control:
      - 필수 설명 점검표의 승인과 변경 절차
      - 승인된 자료만 자료실에 올리는 기준
      habit: []
    risks:
    - risk: 점검을 통과했다는 표시를 심의 승인으로 잘못 읽는다
      alternative: 점검 결과에는 '점검표 기준 확인'만 적고 승인 상태는 심의 결과로만 바꾼다
  judgments:
    class:
      value: 기존 고도화
      basis: 준법 심의는 있던 절차이고, 심의 전에 점검표로 필수 문구와 적용일을 미리 확인하는 것이 달라짐.
      confidence: 보통
      confidence_note: 지금 심의 전 자체 점검이 있는지 확인 전
      changes_if: 심의 전 점검표가 이미 쓰이고 있으면 기존 유지 (Q-media-04)
      impact: 작음
    kpi_path:
      content-approval:
        value: 근거 있음
        basis: 지표의 note가 상품 적용일과 필수 문구를 확인한다고 적어 이 요건의 점검 대상과 같음.
        confidence: 보통
        confidence_note: 콘텐츠 종류별 필수 문구 목록이 확인 전
        changes_if: 필수 문구 목록이 정해지지 않으면 잴 수 없음 (Q-media-04)
  questions:
  - id: Q-media-04
    kind: 확인
    company: 회사별
    to: 준법
    text: 영업 콘텐츠의 심의 절차와 승인권자, 콘텐츠 종류별 필수 문구 목록이 있는지, 심의 전에 제작 부서가 쓰는 점검표가 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 심의 전 점검은 Project W에 새로 둠. 심의 절차 자체는 그대로 둠
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 필수 문구와 적용일은 정해진 목록과 날짜. 추론과 업무 흐름: 있는지 없는지와 날짜가 맞는지를 보는 고정 경로. 리스크와 안전: 규제 대응이라 일관된 판정이 필요하고 승인은 사람이 함. 비용과 성과: 초안마다 돌려야 해 규칙이 저렴'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 콘텐츠 초안이 만들어지거나 고쳐질 때 그 초안만 점검
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 재사용 콘텐츠 초안 제작에서 불림. 심의는 기존 절차의 화면에서 이뤄질 것으로 봄
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 점검은 빠진 것을 표시할 뿐이고 승인은 심의 담당이 함. 승인 전에는 자료실에 올라가지 않음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 영업 자료의 필수 문구와 승인에 관한 통제. 심의 대상 범위는 준법 확인 전
      question: 어떤 콘텐츠가 심의 대상인지 확인이 필요합니다 (Q-media-04).
      decided: null
      decided_reason: null
    split:
    - step: 필수 문구와 상품 적용일의 점검표 대조
      mode: 규칙
    - step: 심의와 승인
      mode: 사람
    outside_agent:
      reason: 공통 통제
      basis: 승인 기준 점검과 심의는 콘텐츠가 나가기 전에 반드시 거치는 준법 절차다.
- id: media.provide
  information:
  - approved-material
  - approved-product
  collaboration:
  - - consultation-preparation
    - reusable-content
  outputs:
  - provided-material
  cases:
  - matching-material
  - version-changed
  version: 1
  performer: app.content-library
  handoffs:
  - reuse
  change:
    current: 설계사가 자료실에서 상품 이름으로 자료를 찾아 내려받아 쓰고, 상품이 개정된 뒤에도 예전에 받은 자료를 계속 쓸 수 있을 것으로 봄 (가설).
    difference: 접촉 준비 가이드나 고객별 접촉 자료 작성이 상담 건의 상품, 버전, 접촉 목적을 넘기면 맞는 승인 자료를 찾아 준다. 상품 버전이 바뀌거나 유효기간이 끝난 자료는 제공하지 않고 그 사실을 알린다.
    kpi_path:
    - - regulatory-and-ai-risk
      - mandatory-disclosure-omissions
      - 승인된 자료가 고객별 초안에 그대로 쓰이면 필수 안내가 빠질 여지가 준다.
    measure: 승인 자료를 요청한 건 가운데 맞는 자료를 제공한 비율, 버전이 바뀌었거나 유효기간이 끝난 자료가 제공된 건수, 자료별 재사용 횟수
    needs:
      data:
      - 자료별 적용 상품 버전, 유효기간, 쓰임새(접촉 목적)
      - 자료를 쓴 고객별 초안의 기록
      control:
      - 유효기간이 끝난 자료의 사용 중지 기준
      habit:
      - 내려받아 둔 예전 자료를 쓰지 않고 그때 제공된 자료를 쓴다
    risks:
    - risk: 자료에 쓰임새 표시가 없어 맞지 않는 자료가 제공된다
      alternative: 쓰임새가 붙은 자료만 자동으로 제공하고 나머지는 설계사가 자료실에서 직접 고른다
  judgments:
    class:
      value: 기존 고도화
      basis: 자료실 검색은 있던 기능이고, 상담 건의 상품·버전·목적으로 맞는 자료를 찾아 주고 지난 자료를 막는 것이 달라짐.
      confidence: 보통
      confidence_note: 자료실이 적용 버전과 유효기간을 관리하는지 확인 전
      changes_if: 자료실이 상품 개정 때 지난 자료를 이미 자동으로 내리고 있으면 그 부분은 기존 유지 (Q-media-01)
      impact: 작음
    kpi_path:
      mandatory-disclosure-omissions:
        value: 기여 근거 약함
        basis: 102 설계 부록 3이 후보로 들었으나 재사용이 누락을 줄인다는 근거가 없음. 전략 성과 문서의 기여 기능에도 이 기능이 없음.
        confidence: 낮음
        confidence_note: 자료 재사용과 필수 안내 누락의 관계를 잰 적이 없음
        changes_if: 자료 재사용률과 초안의 누락률을 함께 잴 수 있고 관계가 보이면 근거 있음으로 바뀜
  questions:
  - id: Q-media-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 상품이 개정됐을 때 예전 안내 자료를 어떻게 거둬들이는지, 설계사가 내려받아 둔 예전 자료를 쓰는 일이 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 자료실 검색에 상담 건 조건으로 찾는 길과 지난 자료 차단을 더하는 일로 봄. 자료실의 보유가 확인 전
      question: 자료실이 없으면 새 기능 추가로 바꿔야 합니다 (Q-media-01).
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 상품, 버전, 접촉 목적은 정형 조건. 추론과 업무 흐름: 조건에 맞는 자료를 찾는 고정 경로. 리스크와 안전: 승인된 자료만 제공하고 지난 자료는 막음. 비용과 성과: 조회가 잦아 정해진 조회가 저렴'
      question: 자료에 쓰임새 표시가 없으면 내용을 읽어 고르는 판단이 필요한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 승인된 공통 안내 자료로 준비 범위를 채울 수 있을 때 요청받음 (협업 요건 consultation-preparation의 reusable-content)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 접촉 준비 가이드와 고객별 접촉 자료 작성이 부름 (연결 reuse)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 이미 승인된 자료만 제공하고 고객에게 나가기 전에 설계사가 고객별 초안을 검토함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 승인된 자료의 조회와 제공. 승인 통제는 승인 기준 점검과 심의 연결이 맡음
      question: null
      decided: null
      decided_reason: null
information:
  approved-product:
  - product
  approved-material:
  - content
  production-brief:
  - content
  disclosure-standard:
  - rule
outputs:
  source-set:
  - content
  content-draft:
  - content
  review-result:
  - content
  provided-material:
  - content
information_change:
  approved-product:
    current: 판매 중인 상품 버전과 승인된 상품 설명은 상품 시스템과 상품 안내 문서에 있을 것으로 봄 (가설)
  approved-material:
    current: 승인된 자료와 템플릿은 자료실에 승인 번호와 함께 있을 것으로 봄 (가설)
    difference: 자료마다 적용 상품 버전, 유효기간, 쓰임새를 붙여 상담 건 조건으로 찾는다
  production-brief:
    current: 제작 요청은 본사 안의 요청 문서나 구두로 오갈 것으로 봄 (가설)
    difference: 주제, 대상, 형식을 항목으로 받아 초안과 함께 남긴다
  disclosure-standard:
    current: 영업 자료의 필수 문구 기준은 준법 심의 기준에 있을 것으로 봄 (가설)
    difference: 콘텐츠 종류별 점검표로 정리해 심의 전 점검에 쓴다
judgments:
  information:
    approved-product:
      value: 기존 유지
      basis: 상품 버전과 승인된 상품 설명은 상품 시스템의 공식 정보임.
      confidence: 보통
      confidence_note: 두 회사의 상품 정보를 한곳에서 받을 길이 확인 전
      changes_if: 상품 설명이 문서로만 있고 값으로 받을 수 없으면 기존 고도화
    approved-material:
      value: 기존 고도화
      basis: 승인 자료는 있던 자료이고 적용 버전, 유효기간, 쓰임새를 붙여 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 자료실의 관리 항목을 모름
      changes_if: 자료실이 이 항목을 이미 관리하면 기존 유지 (Q-media-01)
    production-brief:
      value: 기존 고도화
      basis: 제작 요청은 있던 일이고 항목으로 받아 초안과 함께 남기는 것이 달라짐.
      confidence: 낮음
      confidence_note: 지금 제작 요청이 어떻게 오가는지 모름
      changes_if: 제작 요청 관리가 전혀 없으면 신규 (Q-media-02)
    disclosure-standard:
      value: 기존 고도화
      basis: 필수 문구 기준은 있던 것이고 콘텐츠 종류별 점검표로 정리해 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 목록이 문서로 있는지 모름
      changes_if: 목록이 없으면 신규 (Q-media-04)
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 승인된 상품 자료와 제작 템플릿을 쓴다 (요건 library).
      추론과 업무 흐름: 자료 조회, 초안 제작, 기준 점검, 심의 연결의 순서가 정해져 있다 (4절).
      리스크와 안전: 여러 고객에게 쓰이는 콘텐츠라 심의를 거친다. 점검은 규칙이 하고 승인은 사람이 한다 (요건 review).
      비용과 성과: 초안 제작만 LLM이 맡는다. 제공은 앱 기능이다 (요건 provide).
    confidence: 보통
    confidence_note: 콘텐츠 제작 도구를 고객사가 이미 쓰는지 모름
    changes_if: 제작 도구가 이미 있으면 패키지·솔루션 값을 더하자고 제안한다.
    impact: 작음
    decided: null
    decided_reason: null
correction:
- wrong: 콘텐츠 초안의 내용이나 표현
  who: 영업 콘텐츠 운영 담당과 심의 담당(후보)
  how: 승인 전 검토와 심의에서 고치거나 반려한다. 반려 이유는 초안과 함께 남는다.
- wrong: 승인돼 쓰이고 있는 자료의 오류, 상품 개정으로 낡은 자료
  who: 영업 콘텐츠 운영 담당(후보)
  how: 자료를 사용 중지로 표시한다. 그 자료를 쓴 고객별 초안은 고객별 접촉 자료 작성이 무효로 표시하고 다시 만든다.
- wrong: 상담 목적과 맞지 않는 자료가 제공됨
  who: 담당 설계사
  how: '''맞지 않음''으로 표시하고 다른 자료를 고른다. 표시가 모이면 운영 담당이 자료의 쓰임새 표시를 고친다.'
- wrong: 필수 설명 점검표
  who: 준법 담당(후보)
  how: 규정이 바뀌거나 검수에서 누락이 나오면 점검표를 고치고 적용일을 남긴다.
cases:
- expired-material
- video-script
- no-approved-source
- missing-required-phrase
- product-date-mismatch
- matching-material
- version-changed
```

#needs 고객 상황·니즈 분석 기능 명세 (업무 그룹: 고객 정보 분석)

```yaml
okf_version: '0.3'
type: Functional Specification
id: needs
title: 고객 상황·니즈 분석 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: customer-analysis
principles:
- advisor-context-and-intent
- work-prioritization
- decision-reasons-and-outcomes
permissions:
- PRM-C05
- PRM-C06
- PRM-C13
- PRM-P001
- PRM-P005
- PRM-P006
- PRM-P103
- PRM-P105
- PRM-P131
- PRM-A001
- PRM-A002
- PRM-A003
- PRM-A004
- PRM-A005
- PRM-A006
- PRM-A007
- PRM-A008
- PRM-A009
- PRM-A013
- PRM-A195
- PRM-D005
- PRM-D006
- PRM-D007
- PRM-D040
- PRM-A284
- PRM-A285
- PRM-D071
requirements:
- id: needs.coverage-lookup
  information:
  - customer-profile
  - existing-coverage
  collaboration: []
  outputs:
  - coverage-status
  cases:
  - external-coverage-unknown
  version: 1
  performer: app.coverage-analysis
  handoffs: []
  change:
    current: 보장분석 시스템이 계약고객의 가입 담보를 모아 표준 필요 보장액과의 차이를 표로 보여 줄 것으로 봄 (가설). 타사 계약은 고객이 조회에 동의한 경우에만 포함될 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 보장분석 시스템은 기존으로 본다는 Ben 결정(102 Ben 결정 2)을 따름. 가입 담보 조회와 표준 기준 대비 차이 계산은 정해진 조회와 산식임.
      confidence: 보통
      confidence_note: 기존으로 보는 것은 Ben 결정이나 두 회사의 실제 보유 여부와 범위는 확인 전
      changes_if: 어느 한 회사에 보장분석 시스템이 없거나 설계사가 쓸 수 없으면 기존 고도화로 바뀜 (Q-needs-01)
      impact: 큼
  questions:
  - id: Q-needs-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 보장분석 시스템이 있는지, 설계사가 상담 전에 직접 조회하는지, 타사 계약까지 포함하는지 알려 주세요.
    status: 열림
  - id: Q-needs-02
    kind: 확인
    company: 회사별
    to: IT
    text: 보장분석 결과를 다른 기능이 받아 쓸 길이 있는지(화면 조회만 되는지, 결과를 넘겨받을 수 있는지) 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 보장분석 시스템은 기존으로 본다는 Ben 결정(102 Ben 결정 2)을 따름.'
      question: 두 회사 모두 보장분석 시스템을 그대로 쓰는지 확인이 필요합니다 (Q-needs-01).
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: needs.gap
  information:
  - customer-profile
  - customer-statement
  - renewal-condition
  uses_outputs:
  - coverage-status
  collaboration:
  - - advisor-request-routing
    - customer-context
  - - campaign-to-advisor
    - unknown-need
  - - needs-to-initial-design
    - needs-missing
  outputs:
  - needs-summary
  cases:
  - statement-conflict
  - campaign-unknown-need
  - renewal-due
  - need-unconfirmed-for-design
  version: 1
  performer: agent.needs
  handoffs:
  - need
  - profile
  models:
  - model.customer-needs
  change:
    current: 보장분석 표와 고객이 상담에서 말한 상황(가족, 소득 변화, 걱정하는 위험)을 설계사가 따로 보고 머릿속에서 맞춰 볼 것으로 봄 (가설). 고객 진술은 자유 메모나 기억에 남을 것으로 봄.
    difference: 보장분석 결과와 상담 진술·상황을 함께 읽어 이 고객에게 지금 뜻이 있는 보장 공백과 근거를 한곳에 정리한다. 근거마다 확인된 사실, 고객 진술, 추정을 구분하고 부족한 곳은 확인 질문으로 낸다.
    kpi_path:
    - - qualified-conversations
      - needs-evidence
      - 정리한 니즈와 공백의 근거가 고객 진술이나 확인된 보장 내역과 맞는 비율이 이 요건의 직접 품질이다.
    - - channel-productivity
      - coverage-analysis-conversion
      - 고객 상황에 맞는 공백을 근거와 함께 보면 설계사가 상담에서 그 필요를 확인하고 가입설계로 잇는 건이 늘어난다.
    measure: 검수 표본에서 니즈·공백 근거가 고객 진술이나 확인된 보장 내역과 일치한 비율, 근거가 부족한 건에서 확인 질문을 낸 비율
    needs:
      data:
      - 상담 기록에 남은 고객 진술
      - 보장분석 결과
      - 타사 보장 조회 동의와 결과
      control:
      - 건강 같은 민감정보와 소득·재산 같은 개인신용정보의 조회와 표시 권한
      - 추정을 사실로 표시하지 않는 표기 기준 (PRM-C06)
      habit:
      - 상담 뒤 고객이 말한 상황을 기록에 남긴다
      - 추정으로 표시된 항목을 고객에게 확인하고 결과를 표시한다
    risks:
    - risk: 추정한 니즈를 사실처럼 읽고 권유해 설명의무와 부당권유 금지에 부딪힌다(변액보험 등은 적합성 원칙도 해당)
      alternative: 추정은 확인 질문으로만 내고 가입설계 입력에는 확인된 항목만 넘긴다
    - risk: 고객 진술 기록이 얕아 보장분석 표를 다시 쓰는 데 그친다
      alternative: 진술이 없으면 보장 현황과 확인 질문만 내고 공백 판단은 비워 둔다
  judgments:
    class:
      value: 기존 고도화
      basis: 보장분석 시스템은 기존으로 보고 상담 진술과 상황을 함께 읽어 공백을 판단하는 부분을 고도화로 본다고 Ben이 정함 (102 Ben 결정 2).
      confidence: 높음
      confidence_note: Ben 결정이 분류를 그대로 정함
      changes_if: 보장분석 시스템이 없는 회사가 있으면 그 회사에서는 신규에 가까워짐 (Q-needs-01)
      impact: 큼
    kpi_path:
      needs-evidence:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 이미 정의함 (function-outcomes의 needs-evidence).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 산식을 그대로 적음
        changes_if: 검수표를 운영할 담당이 정해지지 않으면 잴 수 없음
      coverage-analysis-conversion:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 기여를 '보장 공백과 분석 근거를 정리'로 적음. 전환까지는 설계사 상담과 고객 결정이 사이에 있음.
        confidence: 보통
        confidence_note: 공동 성과이고 이 요건만의 효과를 가를 기준선이 확인 전
        changes_if: 보장분석을 마친 상담을 지금 집계할 수 없으면 기준선부터 새로 잡아야 함 (Q-needs-03)
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 1
      - 의도 2
      basis: 고객 상태를 묻는 말이 니즈, 다음 행동, 심사 결과로 갈리고 고객이 여럿일 수 있다 (가상 장면 2).
      confidence: 보통
      confidence_note: 실제 발화 표본이 없는 가설
      changes_if: 고객 화면 안에서만 묻는다고 확인되면 기준 2는 뺀다.
  questions:
  - id: Q-needs-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 상담에서 들은 고객 상황(가족, 소득 변화, 걱정하는 위험)을 지금 어디에 남기는지, 보장분석을 마친 상담을 따로 집계하는지 알려 주세요.
    status: 열림
  - id: Q-needs-04
    kind: 논의
    company: 공통
    to: 준법
    text: 추정한 니즈를 설계사 화면에 어떤 꼴로 보일지 정해야 합니다.
    options:
    - 확인 질문 꼴로만 보인다
    - 추정 표시를 붙여 니즈 목록에 함께 보인다
    recommendation: 확인 질문 꼴로만 보인다. 추정이 권유 근거로 읽히는 길을 막는다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: Ben 결정이 고도화로 정함 (102 Ben 결정 2). 보장분석 시스템을 고치는지 Project W 쪽에 판단을 새로 붙이는지는 확인 전
      question: 보장분석 시스템 안에 넣는지 Project W에서 결과를 받아 판단하는지 확인이 필요합니다 (Q-needs-02).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 진술과 정형 보장 내역을 함께 해석해 높음. 추론과 업무 흐름: 진술과 기록이 어긋나면 확인 질문이나 보류로 경로가 달라짐. 리스크와 안전: 추정을 구분하고 설계사가 검토. 비용과 성과: 설계사 수작업 대비 기준선이 확인 전'
      question: 상담 진술이 얼마나 기록돼 있는지 확인되면 표준 문항 규칙으로 충분한지 견줄 수 있습니다 (Q-needs-03).
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 고객 상황을 물을 때, 접촉 추천이나 가입설계 입력 확인이 근거를 요청할 때 시작 (협업 요건 advisor-request-routing, campaign-to-advisor, needs-to-initial-design)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 설계사가 대화 창구에서 고객 상황을 묻는 것을 주된 계기로 봄 (advisor-request-routing의 customer-context). 다른 기능이 부르는 경우는 서비스
      question: 설계사의 직접 요청과 다른 기능의 요청 가운데 어느 쪽이 주된 진입인지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 정리 결과는 설계사 판단의 근거이고 고객에게 나가지 않음. 추정은 설계사가 고객에게 확인한 뒤에만 확인 사실이 됨'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 니즈 판단은 권유의 출발점이고 (102 Ben 결정 2. 변액보험 등은 적합성 원칙의 정보 파악과 이어짐) 건강·재무 정보를 다룸. 고영향 AI 해당 여부는 확인 전
      question: 고객 니즈 판단을 회사 AI 활용 통제에서 고영향으로 분류하는지 준법감시 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: needs.stall
  information:
  - journey
  - prior-hold
  - customer-statement
  collaboration:
  - - work-priority-and-timing
    - stalled-reason
  outputs:
  - hold-reason
  cases:
  - no-reply-reason
  - stated-reason
  version: 1
  performer: agent.needs
  handoffs:
  - status
  - need
  models:
  - content.stall-reasons
  change:
    current: 상담이 왜 멈췄는지는 설계사가 기억하거나 자유 메모에 적을 것으로 봄 (가설). 시스템에는 진행 단계 코드 정도만 있을 것으로 봄.
    difference: 체류 사유 분류에 따라 사유 후보와 근거, 다시 볼 조건과 확인 담당을 상담 건에 정리한다. 고객이 말한 것, 확인된 사실, 추정, 미확인을 구분한다.
    kpi_path:
    - - advisor-execution
      - stalled-consultation-reason
      - 사유와 확인 상태를 구분해 정리하면 상담·활동 기록에 남는 체류 이유의 정확도가 오른다.
    - - qualified-conversations
      - lead-conversion
      - 재개 조건이 분명하면 접촉 추천이 조건이 충족된 때에 다시 제안해 멈춘 상담이 계약으로 이어지는 건이 늘어난다.
    measure: 검수 표본에서 체류 사유와 확인 상태(진술·사실·추정·미확인)가 원문과 맞는 비율, 재개 조건이 적힌 멈춘 상담의 비율
    needs:
      data:
      - 상담 단계와 전환 이력
      - 상담 기록의 고객 진술
      - 체류 사유 분류와 재개 조건 기준
      control:
      - 추정 사유를 확인 사실로 올리는 것은 설계사 확인 뒤에만 한다는 기준 (PRM-C06)
      habit:
      - 상담이 멈췄을 때 고객이 말한 이유와 다시 볼 조건을 기록에 남긴다
    risks:
    - risk: 추정한 사유가 고객 응대에 그대로 쓰여 고객이 불쾌해한다
      alternative: 추정은 설계사에게만 보이고 고객별 자료에는 확인된 사유만 넘긴다
    - risk: 사유 분류가 현장 말과 달라 설계사가 쓰지 않는다
      alternative: 현업 검토를 거친 분류로 시작하고 '분류 밖' 사유를 모아 분류를 고친다
  judgments:
    class:
      value: 신규
      basis: 체류 사유와 재개 조건은 지금 설계사 머릿속과 자유 메모에 있고 시스템이 구분해 다루지 않는 정보로 봄.
      confidence: 보통
      confidence_note: 지금 모습이 가설이고 회사별 CRM의 보류 사유 칸은 확인 전
      changes_if: CRM에 보류 사유 코드와 재접촉 예정일이 있고 실제로 입력되고 있으면 기존 고도화 (Q-needs-05)
      impact: 보통
    kpi_path:
      stalled-consultation-reason:
        value: 근거 있음
        basis: 협업 요건 consultation-outcome-feedback과 resume-on-condition이 이 지표를 가리키고 이 기능이 사유 근거를 제공함. 지표 문서의 기여 기능에는 아직 없음.
        confidence: 보통
        confidence_note: 지표 쪽에 이 기능의 기여가 적혀 있지 않아 공용 변경 요청에 올림
        changes_if: 기록의 책임을 상담·활동 기록에만 두기로 하면 이 요건은 근거 제공으로만 남음
      lead-conversion:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적음. 전환까지는 접촉 추천, 설계사 실행, 고객 결정을 거치는 간접 경로임.
        confidence: 낮음
        confidence_note: 여러 기능과 사람을 거치는 경로라 이 요건의 몫을 가르기 어려움
        changes_if: 멈춘 상담의 재개 건수를 따로 집계할 수 없으면 기여 근거 약함
  questions:
  - id: Q-needs-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 상담이 멈춘 건에 사유나 재접촉 예정을 남기는 칸이 CRM에 있는지, 설계사가 실제로 입력하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 체류 사유와 재개 조건을 근거와 함께 정리하는 기능은 지금 없다고 봄 (가설). 데이터 정의의 '상담 체류 사유·재개 조건'은 Operational Intelligence에 새로 쌓는 정보
      question: CRM의 보류 사유 칸이 있으면 기존 시스템 개선으로 볼지 확인이 필요합니다 (Q-needs-05).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 메모와 단계 이력을 함께 읽어 높음. 추론과 업무 흐름: 사유가 겹치거나 근거가 없을 때 확인 질문으로 돌리는 경로 판단이 필요. 리스크와 안전: 추정을 구분하고 설계사가 확인. 비용과 성과: 사유 코드 선택 규칙과 견줄 기준선이
        확인 전'
      question: 사유를 설계사가 코드로 직접 고르게 하면 규칙으로 충분한지 견줄 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 접촉 추천이 고객이 머무는 이유가 불명확하다고 판단해 요청할 때 시작 (협업 요건 work-priority-and-timing의 stalled-reason)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 접촉 추천이 부르고 결과도 접촉 추천이 받음 (연결 need). 설계사가 직접 묻는 경우는 니즈와 보장 공백 정리의 대화 진입을 따름
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 사유 후보는 추정으로 남고 설계사가 확인해야 확인 사실로 기록됨. 추정을 사실로 쓰면 잘못된 재접촉으로 이어짐'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사에게만 보이는 내부 판단 근거. 다만 사유에 건강 사정이 들어가면 민감정보, 재무 사정이 들어가면 개인신용정보의 처리 기준에 닿음
      question: 체류 사유에 적힌 건강 사정을 민감정보로, 재무 사정을 개인신용정보로 다룰지 준법 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: needs.refresh
  information:
  - prior-needs
  - prior-hold
  - journey
  - customer-statement
  uses_outputs:
  - needs-summary
  - hold-reason
  collaboration:
  - - consultation-outcome-feedback
    - changed-customer-context
  outputs:
  - needs-summary
  - hold-reason
  cases:
  - changed-statement
  - no-new-fact
  version: 1
  performer: agent.needs
  handoffs:
  - status
  - need
  change:
    current: 새 상담 결과가 나와도 예전에 정리한 니즈와 보류 이유는 설계사가 직접 고쳐 쓰지 않으면 그대로 남을 것으로 봄 (가설).
    difference: 상담·활동 기록에 고객 상황이나 머무는 이유를 바꾸는 새 사실이 들어오면 이전 판단과 대조해 바뀐 항목만 갱신하고, 무엇이 왜 바뀌었는지 남긴다.
    kpi_path:
    - - qualified-conversations
      - needs-evidence
      - 오래된 근거가 최신 진술과 어긋난 채 남지 않게 해 니즈·공백 근거 적합률을 지킨다.
    measure: 새 사실이 들어온 건 가운데 니즈·사유가 최신 근거와 맞게 갱신된 비율, 새 사실이 없는데 다시 판단한 건수
    needs:
      data:
      - 상담·활동 기록의 새 사실과 발생 시점
      - 이전 니즈 정리와 체류 사유
      control:
      - 설계사가 확인한 항목은 새 추정이 덮어쓰지 않는다는 기준 (PRM-C06)
      habit:
      - 상담 결과를 기록할 때 고객 상황이 바뀐 점을 함께 남긴다
    risks:
    - risk: 늦게 들어온 옛 기록이 최신 판단을 덮는다
      alternative: 발생 시점과 출처를 대조하고 순서가 불분명하면 충돌로 표시해 설계사 확인을 받는다
  judgments:
    class:
      value: 신규
      basis: 바뀐 사실을 보고 앞선 판단을 스스로 고치는 일은 지금 사람이 메모를 고쳐 쓰는 방식으로만 있다고 봄.
      confidence: 보통
      confidence_note: 지금 모습이 가설
      changes_if: 고객사 시스템이 상담 결과 입력에 맞춰 고객 니즈 항목을 자동으로 고치고 있으면 기존 고도화
      impact: 작음
    kpi_path:
      needs-evidence:
        value: 근거 있음
        basis: 지표의 note가 원천이 부족할 때 추가 확인을 요청했는지를 보도록 정함. 갱신이 없으면 근거와 최신 진술이 어긋남.
        confidence: 보통
        confidence_note: 갱신 건만 따로 검수하는 기준은 아직 없음
        changes_if: 검수 표본에 갱신 건을 넣지 않으면 이 경로는 잴 수 없음
  questions:
  - id: Q-needs-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 상담 뒤에 고객 니즈나 보류 이유를 고쳐 적는 일을 지금 누가 언제 하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 새 사실에 맞춰 이전 판단을 갱신하는 기능은 지금 없다고 봄 (가설)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 새 메모가 어느 항목을 바꾸는지 읽어야 함. 추론과 업무 흐름: 바뀐 항목만 골라 갱신하고 충돌은 확인으로 돌림. 리스크와 안전: 설계사 확인 항목은 덮어쓰지 않음. 비용과 성과: 기준선 확인 전'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 상담·활동 기록에 고객 상황이나 체류 이유를 바꾸는 사실이 들어올 때 그 건만 처리 (협업 요건 consultation-outcome-feedback의 changed-customer-context)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 협업 요건이 상담·활동 기록에서 넘어오는 것으로 정함 (consultation-outcome-feedback, 연결 status)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 갱신 결과는 다음 판단의 입력이고 고객에게 나가지 않음. 설계사가 확인한 항목은 덮어쓰지 않고 충돌로 표시'
      question: 추정 항목의 갱신도 설계사 승인을 받게 할지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 내부 판단 근거의 갱신. 통제는 니즈와 보장 공백 정리, 상담이 머문 이유 정리의 기준을 따름
      question: null
      decided: null
      decided_reason: null
- id: needs.coverage-check
  information:
  - customer-profile
  - existing-coverage
  - renewal-condition
  - prior-needs
  collaboration:
  - - work-priority-and-timing
    - coverage-review
  outputs:
  - coverage-status
  - needs-summary
  cases:
  - coverage-check-anniversary
  - coverage-overlap-found
  version: 1
  performer: agent.needs
  models:
  - model.customer-needs
  handoffs:
  - need
  change:
    current: 보장분석은 신계약 상담 때 설계사가 요청해 볼 것으로 봄 (가설). 계약을 맺은 뒤 보유 계약의 보장을 정해진 때에 다시 점검하는 일은 설계사 개인에게 맡겨져 있을 것으로 봄.
    difference: 담당 계약고객의 보유 계약을 정해진 때(계약 기념일, 갱신 전, 설계사가 요청한 때)에 점검해 보장이 부족한 곳, 겹치는 곳, 갱신으로 달라지는 조건을 정리한다. 지난 점검과 달라진 점을 함께 보이고 설계사가 확인한다.
    kpi_path:
    - - channel-productivity
      - policy-persistency
      - 보유 계약의 보장을 정해진 때에 점검해 주면 고객이 계약의 쓸모를 다시 확인해 유지율이 오른다.
    measure: 점검 대상 계약고객 가운데 점검 결과를 설계사가 확인한 비율, 점검 뒤 상담으로 이어진 비율. 재는 기준은 고객사 확인 전
    needs:
      data:
      - 보유 계약의 담보와 보장 금액
      - 갱신 조건과 갱신 뒤 보험료
      - 지난 점검의 결과
      - 타사 계약의 동의 여부
      control:
      - 보장 점검 결과를 추가 판매 권유로 잇는 범위
      - 타사 계약은 고객이 동의한 경우만 읽는 기준
      habit:
      - 점검 결과를 고객과 본 날짜와 고객의 반응을 기록에 남긴다
    risks:
    - risk: 보장 점검이 추가 판매의 구실로 쓰여 고객이 불편해한다
      alternative: 점검 결과는 부족, 겹침, 변화를 같은 무게로 보이고 권유는 설계사가 따로 정한다
    - risk: 타사 계약을 몰라 겹침과 부족을 잘못 판단한다
      alternative: 타사 계약을 확인하지 못한 점검에는 그 사실을 표시하고 부족으로 단정하지 않는다
  judgments:
    class:
      value: 기존 고도화
      basis: 보장분석은 있던 기능으로 보고, 계약 이후에 정해진 때마다 다시 점검해 지난 결과와 견주는 것이 달라짐 (Ben 2026-11-16 23:49 (123 결정 2)).
      confidence: 낮음
      confidence_note: 계약 뒤 보장 점검을 지금 하는지 확인 전
      changes_if: 정기 점검을 이미 시스템이 하고 있으면 기존 유지, 보유 계약 관리가 범위 밖이면 요건을 뺌 (Q-needs-07, Q-needs-11)
      impact: 큼
    kpi_path:
      policy-persistency:
        value: 기여 근거 약함
        basis: 보장 점검이 유지율에 주는 영향은 원본에 근거가 없는 가설입니다.
        confidence: 낮음
        confidence_note: 보장 점검과 유지의 관계를 보인 자료가 없음
        changes_if: 고객사에 점검과 유지의 자료가 있으면 근거 있음으로 올립니다.
  questions:
  - id: Q-needs-07
    kind: 확인
    company: 회사별
    to: 현업
    text: 계약을 맺은 뒤 보유 계약의 보장을 다시 점검해 주는 일을 지금 하는지, 한다면 누가 언제(계약 기념일, 갱신 전) 하는지 알려 주세요.
    status: 열림
  - id: Q-needs-08
    kind: 확인
    company: 회사별
    to: IT
    text: 보유 계약의 담보와 보장 금액, 갱신 조건을 계약고객 단위로 모아 볼 수 있는지, 타사 계약 정보를 받는 길이 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 있던 보장분석을 계약 이후의 정기 점검으로 넓히는 일로 봄. 지금 하는지 확인 전
      question: 정기 점검을 지금 하지 않으면 새 기능 추가로 볼지 확인이 필요합니다 (Q-needs-07).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 담보와 보장 금액은 정형이지만 고객의 상황과 지난 진술을 함께 읽어야 부족과 겹침을 가릴 수 있음. 추론과 업무 흐름: 니즈와 보장 공백 정리와 같은 판단이고 지난 점검과의 차이를 설명해야 함. 리스크와 안전: 결과는 설계사가 확인.
        비용과 성과: 기준선 확인 전'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 낮음
      basis: 업무상 요구는 계약 기념일이나 갱신 전처럼 정해진 때에 점검 결과가 준비돼 있는 것. 점검 주기는 확인 전
      question: 점검을 어느 주기로 할지 현업이 정해 주세요 (Q-needs-07).
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 정해진 때에 시작하고 결과는 접촉 추천과 설계사의 오늘 할 일로 감. 설계사가 요청하면 대화로도 들어옴
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 점검 결과는 설계사 판단의 근거이고 고객에게 나가지 않음. 고객에게 무엇을 말할지는 설계사가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 보장 점검 결과를 권유로 잇는 범위와 타사 계약 정보의 이용은 검토가 필요해 보임
      question: 보장 점검 결과를 권유에 쓰는 범위를 준법감시가 확인해 주세요.
      decided: null
      decided_reason: null
- id: needs.life-event
  information:
  - customer-profile
  - existing-coverage
  - customer-statement
  - prior-needs
  - life-event
  collaboration:
  - - consultation-outcome-feedback
    - changed-customer-context
  - - work-priority-and-timing
    - coverage-review
  outputs:
  - needs-summary
  cases:
  - life-event-reported
  - life-event-unconfirmed
  version: 1
  performer: agent.needs
  models:
  - model.customer-needs
  handoffs:
  - status
  - need
  change:
    current: 결혼, 출산, 이직 같은 생애 사건은 설계사가 고객과의 대화에서 알게 되고 메모로 남길 것으로 봄 (가설). 그 사건으로 보장을 다시 볼지는 설계사가 기억에 기대어 정할 것으로 봄.
    difference: 계약고객의 생애 사건이 상담 기록이나 고객 정보의 변경에서 확인되면 그 사건에 비추어 보장 필요를 다시 정리한다. 무엇이 달라졌고 어느 보장을 다시 봐야 하는지를 근거와 함께 보이고, 사건이 고객의 말인지 확인된 사실인지 추정인지를 구분한다. 설계사가 확인한 뒤에만
      다음 판단에 쓴다.
    kpi_path:
    - - channel-productivity
      - policy-persistency
      - 생애 사건에 맞춰 보장을 다시 맞추면 상황에 맞지 않게 된 계약의 해지가 줄어 유지율이 오른다.
    measure: 확인된 생애 사건 가운데 보장 재검토가 정리된 비율, 설계사가 재검토 결과를 고치지 않고 받아들인 비율. 재는 기준은 고객사 확인 전
    needs:
      data:
      - 생애 사건의 종류와 일자, 출처(고객의 말, 서류, 고객 정보 변경)
      - 가족과 피부양자의 변화
      - 보유 계약의 담보와 수익자
      control:
      - 가족과 직업의 변화 같은 정보를 보장 재검토에 쓰는 동의 범위
      - 추정한 사건을 확인 사실로 올리지 않는 기준 (PRM-C06)
      habit:
      - 고객이 말한 생애 사건을 그때 기록에 남긴다
    risks:
    - risk: '추정한 사건(예: 성씨가 바뀐 결제 정보)으로 고객에게 먼저 말을 꺼내 불쾌하게 한다'
      alternative: 추정한 사건은 설계사에게만 보이고 고객의 말이나 서류로 확인된 뒤에만 접촉 이유로 쓴다
    - risk: 생애 사건이 기록에 남지 않아 요건이 쓰이지 않는다
      alternative: 상담 기록 초안이 생애 사건으로 보이는 말을 표시해 설계사가 확인하게 한다
  judgments:
    class:
      value: 신규
      basis: 생애 사건을 계기로 보장을 다시 정리해 주는 기능은 지금 없다고 봄 (Ben 2026-11-16 23:49 (123 결정 2)).
      confidence: 낮음
      confidence_note: 생애 사건을 지금 어떻게 알고 쓰는지 확인 전
      changes_if: CRM이 사건을 받아 재검토를 알리고 있으면 기존 고도화, 보유 계약 관리가 범위 밖이면 요건을 뺌 (Q-needs-09, Q-needs-11)
      impact: 큼
    kpi_path:
      policy-persistency:
        value: 기여 근거 약함
        basis: 생애 사건에 따른 재검토가 유지율에 주는 영향은 원본에 근거가 없는 가설입니다.
        confidence: 낮음
        confidence_note: 재검토와 유지의 관계를 보인 자료가 없음
        changes_if: 고객사에 관련 자료가 있으면 근거 있음으로 올립니다.
    front_door:
      value: 필요 없음
      criteria: []
      basis: 재검토 결과는 접촉 추천으로 넘어가 거기서 제안이 만들어진다. 같은 판단을 두 곳에 두지 않는다.
      confidence: 보통
      confidence_note: 123에서 더한 요건이라 흐름이 굳지 않음
      changes_if: 재검토가 접촉 추천을 거치지 않게 되면 다시 본다.
  questions:
  - id: Q-needs-09
    kind: 확인
    company: 회사별
    to: 현업
    text: 계약고객의 결혼, 출산, 이직 같은 생애 사건을 지금 어떻게 아는지(고객의 말, 계약 변경 신청, 고객 정보 변경), 알게 되면 보장을 다시 봐 주는지 알려 주세요.
    status: 열림
  - id: Q-needs-10
    kind: 논의
    company: 공통
    to: 준법
    text: 가족과 직업의 변화 같은 정보를 보장 재검토에 쓰는 범위를 정해야 합니다.
    options:
    - 고객이 설계사에게 직접 말했거나 서류로 낸 사건만 쓴다
    - 고객 정보의 변경에서 미루어 안 사건도 설계사에게 보인다
    recommendation: 고객이 설계사에게 직접 말했거나 서류로 낸 사건만 쓴다. 미루어 안 사건은 설계사에게 확인할 것으로만 보인다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 생애 사건을 계기로 보장을 다시 정리하는 기능은 지금 없다고 봄. 고객사 확인 전
      question: CRM이 생애 사건을 받아 알리고 있으면 기존 시스템 개선으로 볼지 확인이 필요합니다 (Q-needs-09).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 사건은 대화 메모와 서류에 자유 형식으로 남고 말과 사실과 추정을 구분해 읽어야 함. 추론과 업무 흐름: 사건마다 다시 볼 보장이 달라짐. 리스크와 안전: 추정을 사실로 올리지 않고 설계사가 확인. 비용과 성과: 사건이 생길 때만 돌아
        부담이 작음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 업무상 요구는 생애 사건이 확인되면 다음 상담 전에 재검토가 준비돼 있는 것
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 상담·활동 기록과 고객 정보의 변경에서 들어오고 결과는 접촉 추천과 설계사의 오늘 할 일로 감
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 사건이 추정일 수 있어 설계사가 확인한 뒤에만 다음 판단에 씀. 고객에게 나가는 말은 설계사가 정함'
      question: 추정한 사건의 재검토도 설계사 승인 없이 정리해 둘지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 가족과 직업의 변화는 민감할 수 있는 정보이고 보장 재검토에 쓰는 동의 범위의 검토가 필요해 보임
      question: 생애 사건 정보를 보장 재검토에 쓰는 범위를 준법감시가 확인해 주세요 (Q-needs-10).
      decided: null
      decided_reason: null
information:
  customer-profile:
  - party
  existing-coverage:
  - policy
  renewal-condition:
  - policy
  customer-statement:
  - case
  prior-needs:
  - case
  journey:
  - journey-stage
  prior-hold:
  - journey-hold
  life-event:
  - party
outputs:
  coverage-status:
  - policy
  needs-summary:
  - case
  hold-reason:
  - journey-hold
information_change:
  customer-profile:
    current: 가망고객·계약고객 구분과 계약 관계인 정보는 CRM과 계약 원장에 있을 것으로 봄 (가설)
  existing-coverage:
    current: 자사 가입 담보는 계약 원장과 보장분석 시스템에 있을 것으로 봄 (가설). 타사 계약은 고객 동의로 조회한 경우에만 있음
  renewal-condition:
    current: 만기와 갱신 도래일은 계약 원장에 있을 것으로 봄 (가설)
    difference: 만기·갱신·보장 종료를 재가입 검토 조건으로 묶어 니즈 정리에 함께 쓴다
  customer-statement:
    current: 고객이 상담에서 말한 상황은 자유 메모나 설계사 기억에 남을 것으로 봄 (가설)
    difference: 상담·활동 기록에 남은 진술을 출처와 시점이 붙은 근거로 쓴다
  prior-needs:
    current: 이전에 정리한 니즈가 시스템에 따로 남지 않을 것으로 봄 (가설)
    difference: 상담 건에 니즈 정리와 근거, 확인 상태를 남겨 다음 판단이 이어 쓴다
  journey:
    current: 진행 단계 코드는 CRM에 있을 것으로 봄 (가설)
    difference: 단계가 바뀐 시점과 계기를 함께 본다
  prior-hold:
    current: 보류 이유는 자유 메모에 있을 것으로 봄 (가설)
    difference: 사유, 근거 구분, 재개 조건과 확인 담당을 항목으로 남긴다
  life-event:
    current: 결혼, 출산, 이직 같은 생애 사건은 상담 메모나 고객 정보의 변경에 흩어져 있을 것으로 봄 (가설)
judgments:
  information:
    customer-profile:
      value: 기존 유지
      basis: 고객과 계약 관계인 구분은 CRM과 계약 원장의 기본 정보임.
      confidence: 보통
      confidence_note: 회사별 보유 수준은 확인 전
      changes_if: 가망고객 정보가 CRM에 없고 설계사 개인이 관리하면 기존 고도화
    existing-coverage:
      value: 기존 유지
      basis: 가입 담보는 계약 원장의 공식 정보이고 보장분석 시스템이 이미 쓴다고 봄.
      confidence: 보통
      confidence_note: 보장분석 시스템 보유가 확인 전
      changes_if: 보장분석 시스템이 없으면 기존 고도화 (Q-needs-01)
    renewal-condition:
      value: 기존 고도화
      basis: 만기·갱신일은 있던 정보이고 이를 재가입 검토 조건으로 묶어 쓰는 것이 달라짐.
      confidence: 보통
      confidence_note: 만기 안내가 이미 재가입 검토에 쓰이는지 확인 전
      changes_if: 만기 도래 고객 목록이 이미 설계사에게 제공되면 기존 유지
    customer-statement:
      value: 기존 고도화
      basis: 상담 메모는 있던 정보이고 출처와 시점이 붙은 근거로 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 메모가 시스템에 남는지 모름
      changes_if: 진술이 시스템에 전혀 남지 않으면 신규 (Q-needs-03)
    prior-needs:
      value: 신규
      basis: 근거와 확인 상태가 붙은 니즈 정리는 지금 시스템에 없는 정보로 봄.
      confidence: 보통
      confidence_note: 지금 모습이 가설
      changes_if: CRM에 고객 니즈 항목이 있고 입력되고 있으면 기존 고도화
    journey:
      value: 기존 고도화
      basis: 단계 코드는 있던 정보이고 전환 시점과 계기를 이력으로 함께 보는 것이 달라짐.
      confidence: 보통
      confidence_note: 단계 이력의 보존 여부가 확인 전
      changes_if: 단계 변경 이력이 이미 남고 있으면 기존 유지
    prior-hold:
      value: 신규
      basis: 사유와 근거 구분, 재개 조건을 항목으로 가진 기록은 지금 없다고 봄.
      confidence: 보통
      confidence_note: CRM의 보류 사유 칸이 확인 전
      changes_if: 보류 사유 코드와 재접촉 예정일이 입력되고 있으면 기존 고도화 (Q-needs-05)
    life-event:
      value: 신규
      basis: 생애 사건을 종류, 일자, 출처로 나눠 가진 정보는 지금 없다고 봄.
      confidence: 낮음
      confidence_note: CRM에 사건을 적는 칸이 있는지 확인 전
      changes_if: CRM에 가족·직업 변경 이력이 있으면 기존 고도화 (Q-needs-09)
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 고객 진술, 상담 메모, 보장 내역처럼 형식이 다른 입력을 함께 읽는다 (요건 gap, stall).
      추론과 업무 흐름: 보장 조회, 공백 정리, 체류 이유 정리의 순서가 정해져 있다. 새 사실이 오면 같은 순서를 다시 돈다 (요건 refresh).
      리스크와 안전: 결과는 설계사가 보는 판단 근거이고 고객에게 바로 나가지 않는다. 보장 공백은 준법 검토 대상이다 (gap의 통제 등급).
      비용과 성과: 사실, 진술, 추정을 가르는 일은 규칙으로 내기 어렵다. LLM이 맡는 단계는 정리와 갱신이다.
    confidence: 보통
    confidence_note: 새 사실이 올 때 다시 볼 범위가 정해져 있는지 모름
    changes_if: 갱신 때 무엇을 다시 볼지 스스로 고르는 일이 잦으면 에이전트로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 니즈나 보장 공백의 근거
  who: 담당 설계사
  how: 그 자리에서 항목을 고치거나 '확인 안 됨'으로 되돌린다. 고친 이유는 상담·활동 기록에 남고 다음 정리에 반영된다.
- wrong: 추정한 체류 사유와 재개 조건
  who: 담당 설계사
  how: 고객에게 확인한 사유로 바꾸고 재개 조건을 고친다. 접촉 추천이 바뀐 사유로 다시 판단한다.
- wrong: 공백으로 보는 기준, 체류 사유 분류
  who: 영업채널 상담 운영 담당(후보)
  how: 주마다 표본을 검수한다. 기준을 벗어나면 원인, 수정 담당, 재검증 시점을 남긴다.
- wrong: 보장 내역 원천의 누락이나 오류
  who: 계약 원장 담당 부서(확인 전)
  how: 설계사가 불일치를 표시하면 원천 확인 요청으로 넘기고, 확인 전에는 그 담보를 공백 판단에서 뺀다.
cases:
- external-coverage-unknown
- statement-conflict
- campaign-unknown-need
- renewal-due
- need-unconfirmed-for-design
- no-reply-reason
- stated-reason
- changed-statement
- no-new-fact
- coverage-check-anniversary
- coverage-overlap-found
- life-event-reported
- life-event-unconfirmed
questions:
- id: Q-needs-11
  kind: 논의
  company: 공통
  to: 현업
  text: 보유 계약 관리(갱신·만기 안내, 보장 점검, 해지 방어, 청구·민원 후속)를 Day1 범위에 넣습니까? 지금 기획은 설계사의 신계약 영업 중심이라 계약 이후 고객 관리는 접촉 추천과 고객 상황·니즈 분석의 요건 몇 개로만 다룹니다. 그런데 유지율을 전략 지표로 두고 있고 설계사
    진단에서도 계약 후 관리가 보완 영역으로 나와, 범위에 넣는다면 독립 기능(보유 계약 관리)으로 세우고 기존 보유계약·콜센터·고객 포털과의 경계를 정해야 하기 때문에 묻습니다. 지금 이 일을 누가 하는지와 함께 답해 주세요. 같은 질문을 경영진에도 묻습니다 (Q-contact-19).
  options:
  - 범위 밖
  - 지금처럼 기존 기능 안에서
  - 독립 기능으로
  recommendation: 확인 전까지 기존 기능 안에서 다루고, 범위에 넣는다면 독립 기능으로 세운다.
  status: 열림
```

#plan 캠페인 기획·사전평가 기능 명세 (업무 그룹: 고객 분석 및 타겟팅)

```yaml
okf_version: '0.3'
type: Functional Specification
id: plan
title: 캠페인 기획·사전평가 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: customer-targeting
principles:
- decision-reasons-and-outcomes
permissions:
- PRM-C13
- PRM-P086
- PRM-P087
- PRM-P088
- PRM-P095
- PRM-P099
- PRM-A172
- PRM-A173
- PRM-A174
- PRM-A175
- PRM-A176
- PRM-A177
- PRM-A178
- PRM-A179
- PRM-A180
- PRM-A181
- PRM-D058
requirements:
- id: plan.draft
  information:
  - segment-definition
  - channel-goal
  - prior-results
  - stall-summary
  collaboration: []
  outputs:
  - plan-draft
  cases:
  - goal-missing
  - product-push
  version: 1
  performer: agent.plan
  handoffs:
  - cohort
  change:
    current: 마케팅 담당이 회사 목표와 과거 캠페인 보고서를 보고 목적, 대상 조건, 채널, 기간을 기획서로 쓰고 캠페인 관리 도구에 등록하고 있을 것으로 봄 (가설).
    difference: 채널 목표, 확정된 고객군 정의, 이전 캠페인의 측정 결과, 단계별 체류 사유 집계를 받아 기획안 초안(목적, 대상 조건, 채널, 기간, 기대 효과의 가정)을 만들고 가정마다 근거를 붙인다. 캠페인 목적은 접촉 목적으로 적고 특정 상품의 권유를 대상 조건으로 강제하지
      않는다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 목적과 적용 조건이 고객군의 필요와 맞으면 배정군의 유효 상담률이 비교군보다 높아진다
    measure: 초안 가운데 마케팅 담당이 고쳐 쓴 항목의 비율, 기획 착수부터 승인 요청까지 걸린 기간
    needs:
      data:
      - 채널 목표와 운영 여건
      - 이전 캠페인의 측정 결과
      - 단계별 체류 사유 집계
      control:
      - 캠페인 목적과 상품 권유의 관계를 정한 준법 기준
      habit: []
    risks:
    - risk: 회사 목표를 맞추려고 고객 필요와 무관한 상품 중심 캠페인을 제안함
      alternative: 목적을 접촉 목적 분류 안에서만 고르게 하고 상품을 지정한 캠페인은 준법 검토를 거친 경우만 허용
    - risk: 이전 결과가 적어 기대 효과의 가정이 근거 없이 높게 잡힘
      alternative: 근거가 없는 가정은 근거 없음으로 표시하고 사전평가에서 낮은 값으로 계산
  judgments:
    class:
      value: 기존 고도화
      basis: 캠페인 기획과 등록은 있던 일이고, 여러 자료를 읽어 초안과 가정의 근거를 만드는 방식이 달라짐
      confidence: 보통
      confidence_note: 양사의 기획 절차와 도구를 확인하지 못함
      changes_if: 캠페인 기획이 도구 없이 문서와 회의로만 이뤄지면 신규 (Q-plan-01)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 기능별 성과 지표가 목표, 적용 조건, 비교 기준 정하기를 이 기능의 기여로 적음 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 기획의 품질이 증분 효과에 주는 크기는 운영 자료가 없음
        changes_if: 비교 집단을 두지 못해 증분 효과를 재지 못하면 기여 근거 약함
    front_door:
      value: 필요 없음
      criteria: []
      basis: 마케팅 담당이 캠페인 하나를 두고 시작하는 일이라 설계사의 창구를 거치지 않는다.
      confidence: 높음
      confidence_note: 사용자가 설계사가 아님
      changes_if: 마케팅 담당도 같은 창구를 쓰기로 하면 다시 본다.
  questions:
  - id: Q-plan-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 기획을 누가 어떤 도구와 양식으로 하는지, 한 해에 몇 건을 어떤 주기로 여는지
    status: 열림
  - id: Q-plan-02
    kind: 논의
    company: 공통
    to: 준법
    text: 캠페인 목적에 특정 상품을 지정할 수 있는지
    options:
    - 접촉 목적만 지정
    - 상품군까지 지정
    - 특정 상품 지정 허용
    recommendation: 접촉 목적만 지정. 상품은 최초 가입설계 추천이 니즈와 예산에서 출발해 제안하므로 부당권유 금지와 부딪히지 않는다
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 캠페인 기획·등록에 초안 작성과 가정의 근거를 더함 (5절). 현재 도구는 회사별 확인 전
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 목표 수치, 고객군 정의, 서술형 성과 검토와 체류 사유를 함께 읽음. 추론과 업무 흐름: 목적에서 조건, 채널, 가정으로 이어지는 여러 단계이고 자료가 비면 경로가 달라짐. 리스크와 안전: 초안이고 마케팅 담당이 승인함. 비용과 성과:
        캠페인마다 한 번이라 비용 부담이 작음'
      question: 기획서 양식이 고정돼 있어 항목을 채우는 일로 충분한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: '4절: 마케팅 담당이 기획을 시작할 때 요청'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 낮음
      basis: 목적과 여건을 말로 주고 초안을 받아 고치는 흐름으로 봄. 기획 화면에서 여는 방식도 업무상 가능
      question: 기획안 초안을 대화로 요청하는지 기획 화면에서 여는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 마케팅 담당이 캠페인 목표와 조건을 승인함 (103 과제 설명, 102 설계 2.2절). 승인 전 초안은 대상 선정에 넘어가지 않음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 회사 목표가 상품 권유를 끌고 가면 부당권유 금지와 부딪힘(변액보험 등은 적합성 원칙도 해당) (102 설계 2.5절). 목적과 상품의 관계는 준법 확인 전 (Q-plan-02)
      question: 캠페인 기획안을 준법 검토 대상으로 둘지, 상품을 지정한 캠페인만 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: plan.pretest
  information:
  - segment-definition
  - prior-results
  - validity-definition
  uses_outputs:
  - plan-draft
  collaboration: []
  outputs:
  - pretest
  cases:
  - would-buy-anyway
  - no-holdout
  - too-small
  version: 1
  performer:
  - app.campaign-pretest
  - agent.plan
  models:
  - model.campaign-pretest
  change:
    current: 캠페인 전에 효과를 따져 보는 절차는 없거나 예상 반응률을 경험으로 적는 수준일 것으로 봄 (가설). 끝난 뒤에는 반응률과 계약 건수만 보아, 캠페인이 없어도 가입했을 고객의 실적이 성과로 잡힘.
    difference: 캠페인을 열기 전에 캠페인이 없어도 상담하거나 가입했을 비율을 과거의 비슷한 고객군에서 추정하고, 기대 증분 효과와 이를 확인할 비교 집단의 비율, 관찰 기간, 유효 상담 기준을 정해 제안한다. 비교 집단을 두지 못하면 과거의 비슷한 고객군과 견주는 방식으로 낮추고
      한계를 적는다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 비교 집단과 관찰 기간이 미리 정해져야 배정군과 비교군의 유효 상담률 차이를 같은 기준으로 잰다
    measure: 사전평가의 기대 증분 효과와 끝난 뒤 실측한 증분 효과의 차이, 비교 집단을 둔 캠페인의 비율
    needs:
      data:
      - 과거 캠페인의 대상·반응·상담 시작 기록
      - 캠페인 대상이 아니었던 비슷한 고객군의 상담·가입 기록
      - 유효 상담 기준과 관찰 기간
      control:
      - 비교 집단 고객을 캠페인 기간에 접촉 후보로 넘기지 않는 운영 기준
      - 사전평가 모델의 가정 검토
      habit:
      - 마케팅 담당이 반응률 대신 증분 효과로 성과를 읽음
    risks:
    - risk: 비교 집단 고객이 안내를 받지 못해 형평 민원이 생김
      alternative: 고객에게 불이익이 없는 안내성 캠페인부터 비교 집단을 두고 그 밖에는 과거 고객군 비교로 낮춤
    - risk: 고객군이 작아 증분 효과를 가리지 못함
      alternative: 검증에 필요한 최소 규모를 함께 제시하고 못 미치면 검증 불가로 표시해 승인 판단에 넘김
  judgments:
    class:
      value: 신규
      basis: 캠페인 전에 증분 효과와 비교 집단을 정하는 절차는 지금 시스템에 없고 반응률의 사후 집계만 있을 것으로 봄
      confidence: 낮음
      confidence_note: 고객사가 비교 집단 운영을 받아들일지 모름 (102 설계 부록 4)
      changes_if: 캠페인 관리 도구의 대조군 기능을 이미 쓰고 있으면 기존 고도화 (Q-plan-03)
      impact: 큼
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 지표의 산식이 배정군과 비교군의 유효 상담률 차이이고 이 요건이 그 비교 기준을 정함
        confidence: 보통
        confidence_note: 무작위 배정이 어려우면 유사 비교군을 써야 해 해석에 한계가 있음
        changes_if: 비교 집단과 과거 고객군 비교를 모두 쓰지 못하면 기여 근거 약함
  questions:
  - id: Q-plan-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 지금 캠페인 효과를 사전에 추정하는지, 대조군을 둔 캠페인을 운영한 적이 있는지
    status: 열림
  - id: Q-plan-04
    kind: 논의
    company: 공통
    to: 경영진
    text: 캠페인 대상 일부를 비교 집단으로 남겨 두는 운영을 받아들일지
    options:
    - 모든 캠페인에 둠
    - 안내성 캠페인에만 둠
    - 두지 않고 과거 고객군과 비교
    recommendation: 안내성 캠페인에만 둠. 고객 불이익 시비가 없는 곳에서 증분 효과를 먼저 확인한다
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 사전평가는 지금 절차에 없다고 봄 (change.current 가설). 대조군 기능의 유무는 회사별 확인 전
      question: 캠페인 관리 도구에 대조군과 효과 추정 기능이 있는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 낮음
      basis: '적합성 평가. 데이터와 맥락: 정형 이력의 통계. 추론과 업무 흐름: 기대 증분과 필요한 규모는 정해진 산식으로 계산함. 리스크와 안전: 같은 입력에 같은 값이 나와야 승인 근거가 됨. 비용과 성과: 계산은 저렴하고 가정의 설명과 대안 제시만 에이전트가 맡음'
      question: 사전평가를 통계 산식으로 둘지 예측 모형으로 둘지는 캠페인 사전평가 모델에서 정합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: '4절: 기획안 초안이 나오거나 조건을 고칠 때 마케팅 담당이 요청'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 낮음
      basis: 비율과 관찰 기간을 바꿔 가며 기대값을 견주는 일이라 화면이 맞아 보임
      question: 사전평가를 기획 화면 안에서 여는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 사전평가는 승인 판단의 근거이고 검증 방식의 채택은 마케팅 담당이 정함 (2절). 고객에게 나가는 행동이 없음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 낮음
      basis: 비교 집단 운영은 고객 사이의 형평 문제에 닿음. 받아들일지는 경영진과 준법 확인 전 (Q-plan-04)
      question: 비교 집단 운영 기준을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 기대 증분 효과와 비교 집단 규모 계산
      mode: 일반 애플리케이션
    - step: 가정의 근거 설명과 검증 방식 대안 제시
      mode: LLM 판단
- id: plan.confirm
  information:
  - validity-definition
  uses_outputs:
  - plan-draft
  - pretest
  collaboration: []
  outputs:
  - confirmed-plan
  cases:
  - changed-after-approval
  version: 1
  performer:
  - 사람
  - app.campaign-management
  handoffs:
  - strategy
  change:
    current: 마케팅 담당이 기획서를 결재받고 캠페인 관리 도구에 목적, 대상 조건, 기간을 등록하고 있을 것으로 봄 (가설). 효과를 무엇과 견줄지는 승인 항목에 없을 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 캠페인 승인과 등록은 있던 절차이고 승인 항목에 검증 기준을 더하는 절차 변경임
      confidence: 보통
      confidence_note: 양사의 승인 절차와 승인권자를 확인하지 못함
      changes_if: 승인이 도구 밖에서만 이뤄져 확정 조건이 대상 선정으로 이어지지 않으면 기존 고도화 (Q-plan-05)
      impact: 작음
  questions:
  - id: Q-plan-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인의 승인권자와 승인 절차, 승인 항목은 무엇인지, 승인된 조건이 대상 추출에 그대로 쓰이는지
    status: 열림
  classification:
    scope:
      value: 절차·정책 변경
      confidence: 보통
      basis: 승인 절차는 그대로 두고 승인 항목에 검증 기준(비교 집단 비율, 관찰 기간, 유효 상담 기준)을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 사람
      confidence: 높음
      basis: '마케팅 담당이 캠페인 목표와 조건을 승인함 (103 과제 설명). 확정본의 저장과 전달은 캠페인 관리 도구가 맡음 데이터와 맥락: 승인 항목은 기획안에 정리된 정형 내용. 추론과 업무 흐름: 승인 절차는 정해져 있음. 리스크와 안전: 캠페인 목표와 조건은 회사가 책임지고
        정해야 하므로 사람이 승인. 비용과 성과: 캠페인마다 한 번이라 사람의 시간이 감당됨.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 승인권자가 기획안과 사전평가를 화면에서 보고 승인한다고 봄. 결재 시스템과의 관계는 확인 전
      question: 승인을 기존 결재 시스템에서 하는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 승인된 목표, 선정 조건, 검증 기준만 대상 선정에 넘어감 (103 과제 설명, 102 설계 2.2절)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 사람의 승인 절차임. 준법 검토가 필요한 캠페인의 범위는 plan.draft의 통제 질문에서 정함
      question: null
      decided: null
      decided_reason: null
- id: plan.revise
  information:
  - change-proposal
  - prior-results
  - segment-definition
  collaboration:
  - - campaign-performance-feedback
    - plan-change
  outputs:
  - plan-draft
  cases:
  - partial-results
  version: 1
  performer: agent.plan
  handoffs:
  - replan
  change:
    current: 마케팅 담당이 성과 보고서를 읽고 다음 캠페인 기획서에 손으로 반영하고 있을 것으로 봄 (가설). 무엇을 왜 바꿨는지는 이전 기획과 이어져 남지 않음.
    difference: 성과 검토의 변경 제안을 받으면 목표, 적용 조건, 검증 방식 가운데 바꿀 항목을 가려 수정안을 만들고 이전 판과의 차이와 바꾼 근거를 붙인다. 관찰 기간이 끝나지 않은 결과에 기댄 변경은 미확정 근거로 표시한다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 측정한 증분 효과가 다음 캠페인의 조건에 반영되면 효과가 없던 고객군과 채널에 쓰던 접촉이 줄어든다
    measure: 변경 제안 가운데 다음 기획에 반영됐거나 반영하지 않은 이유가 남은 비율
    needs:
      data:
      - 성과 검토의 변경 제안과 근거
      - 이전 기획의 판 이력
      control:
      - 수정안도 처음 기획과 같은 승인 절차를 거침
      habit:
      - 마케팅 담당이 변경 제안을 받아들이지 않을 때 이유를 남김
    risks:
    - risk: 한 번의 결과로 조건을 크게 바꿔 다음 결과와 견주지 못함
      alternative: 한 번에 바꾸는 항목 수를 제한하고 바꾸지 않은 조건을 비교 기준으로 남김
  judgments:
    class:
      value: 기존 고도화
      basis: 성과를 보고 다음 기획을 고치는 일은 있었고, 변경 제안을 받아 수정안과 차이·근거를 만드는 방식이 달라짐
      confidence: 보통
      confidence_note: 지금 성과가 다음 기획으로 이어지는 방식을 확인하지 못함
      changes_if: 성과 검토와 다음 기획을 잇는 절차가 전혀 없으면 신규 (Q-plan-06)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 협업 요건이 성과 검토 뒤 목표, 적용 조건, 검증 방식을 다시 정하는 일을 이 기능에 둠 (campaign-performance-feedback plan-change)
        confidence: 보통
        confidence_note: 변경이 다음 캠페인의 효과를 높였는지는 여러 차례 운영해야 드러남
        changes_if: 캠페인 주기가 길어 전후를 견줄 횟수가 안 나오면 기여 근거 약함
  questions:
  - id: Q-plan-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 성과 보고가 다음 기획에 반영되는 절차와 담당이 있는지
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 재기획에 변경 제안 수신, 수정안, 판 사이의 차이를 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 서술형 변경 제안과 근거 수치, 이전 판을 함께 읽음. 추론과 업무 흐름: 제안에 따라 고칠 항목과 다시 물을 기능(고객군 재정의, 사전평가)이 달라짐. 리스크와 안전: 수정안은 승인을 다시 거침. 비용과 성과: 캠페인마다 한 번'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: '4절: 성과 검토의 변경 제안이 승인돼 넘어오면 시작 (협업 요건 campaign-performance-feedback)'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 캠페인 성과 분석과 후속 제안에서 변경 제안이 넘어옴 (연결 replan)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 마케팅 담당이 다음 캠페인을 정함 (103 과제 설명). 수정안은 승인 전에는 대상 선정에 넘어가지 않음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 승인 전 수정안이고 고객에게 나가는 행동이 없음. 상품을 지정한 캠페인의 검토는 plan.draft의 통제를 따름
      question: null
      decided: null
      decided_reason: null
information:
  segment-definition:
  - campaign
  channel-goal:
  - org
  prior-results:
  - kpi-observation
  stall-summary:
  - journey-hold
  validity-definition:
  - kpi-definition
  change-proposal:
  - campaign
outputs:
  plan-draft:
  - campaign
  pretest:
  - campaign
  confirmed-plan:
  - campaign
information_change:
  segment-definition:
    current: 고객군 조건은 캠페인 관리 도구에 있을 것으로 봄 (가설)
    difference: 규모와 근거와 판이 붙은 확정 정의를 고객군 분석·세분화에서 받음
  channel-goal:
    current: 채널별 목표와 운영 여건은 경영 계획과 영업 현황에 있을 것으로 봄 (가설)
  prior-results:
    current: 이전 캠페인의 반응률과 계약 건수가 보고서로 있을 것으로 봄 (가설)
    difference: 비교 집단과 견준 증분 효과와 관찰 조건이 함께 옴
  stall-summary:
    current: 상담이 멈춘 이유를 단계별로 모은 정보는 없을 것으로 봄 (가설)
    difference: 상담 건 기록의 체류 사유 집계를 받아 캠페인 목적을 정할 때 씀
  validity-definition:
    current: 유효 상담의 기준과 관찰 기간은 캠페인마다 다르게 쓰거나 정해 두지 않을 것으로 봄 (가설)
    difference: 승인된 측정 기준에서 받아 캠페인의 검증 기준에 고정
  change-proposal:
    current: 다음 캠페인에 대한 의견은 성과 보고서와 회의록에 있을 것으로 봄 (가설)
    difference: 유지·변경·재캠페인 제안과 근거를 캠페인 성과 분석과 후속 제안에서 받음
judgments:
  information:
    segment-definition:
      value: 기존 고도화
      basis: 고객군 조건은 있던 정보이고 근거와 판이 붙어 오는 점이 달라짐
      confidence: 보통
      confidence_note: 지금 정의의 저장 위치가 확인 전
      changes_if: 고객군 분석·세분화의 Q-segment-04 답에 따라 신규
    channel-goal:
      value: 기존 유지
      basis: 채널 목표는 경영 계획과 영업 현황에 있는 정보임
      confidence: 보통
      confidence_note: 목표가 시스템에 있는지 문서로만 있는지 확인 전
      changes_if: 채널 목표가 시스템에 없으면 기존 고도화
    prior-results:
      value: 기존 고도화
      basis: 캠페인 결과 집계는 있던 정보이고 증분 효과와 관찰 조건이 더해짐
      confidence: 보통
      confidence_note: 지금 보고서의 지표 구성이 확인 전
      changes_if: 이전 캠페인 결과가 시스템에 남지 않으면 신규
    stall-summary:
      value: 신규
      basis: 체류 사유와 확인 상태는 Project W가 상담 건 기록에 새로 쌓는 정보임 (업무 데이터 정의 journey-hold)
      confidence: 보통
      confidence_note: 양사가 보류 사유 코드를 쓰는지 확인 전
      changes_if: 보류 사유를 코드로 남기고 집계하고 있으면 기존 고도화
    validity-definition:
      value: 신규
      basis: 유효 상담 기준과 관찰 기간을 정한 측정 기준은 KPI 관리 기준이 새로 두는 정보임
      confidence: 낮음
      confidence_note: 양사의 캠페인 평가 기준이 문서로 있는지 모름
      changes_if: 유효 상담 기준과 귀속 기간이 이미 정해져 있으면 기존 고도화 (Q-plan-03)
    change-proposal:
      value: 신규
      basis: 근거가 붙은 유지·변경·재캠페인 제안은 지금 시스템에 없고 보고서와 회의에만 있을 것으로 봄
      confidence: 보통
      confidence_note: 캠페인 도구가 권고를 주는지 확인 전
      changes_if: 성과 기반 권고가 이미 도구에 남으면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 고객군 정의, 지난 캠페인의 성과, 상품과 채널 조건을 쓴다 (요건 draft).
      추론과 업무 흐름: 초안, 사전평가, 확정, 재기획의 순서가 정해져 있다 (4절).
      리스크와 안전: 목표와 조건은 마케팅 담당이 확정한다 (요건 confirm).
      비용과 성과: 기획안 문장만 LLM이 맡고 사전평가의 계산은 앱 기능이다 (요건 pretest).
    confidence: 보통
    confidence_note: 캠페인 기획 양식이 고객사에 있는지 모름
    changes_if: 기획안을 양식 채우기로만 하면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 기획안 초안의 목적과 조건과 가정
  who: 마케팅 담당
  how: 승인 전에 고치고 고친 항목과 이유가 남는다
- wrong: 사전평가의 기대 효과가 실측과 크게 다름
  who: 고객 마케팅 운영
  how: 성과 검토에서 기대값과 실측의 차이를 보고 캠페인 사전평가 모델의 가정을 고친다
- wrong: 승인된 조건에 잘못이 있음
  who: 승인권자인 마케팅 담당
  how: 새 판으로 다시 승인하고 이미 선정된 대상에 미치는 영향을 캠페인 대상 선정에 알린다
cases:
- goal-missing
- product-push
- would-buy-anyway
- no-holdout
- too-small
- changed-after-approval
- partial-results
```

#prep 접촉 준비 가이드 기능 명세 (업무 그룹: 접촉 활동 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: prep
title: 접촉 준비 가이드 기능 명세
status: draft
version: 5
updated: '2026-11-16'
work_group: contact-support
principles:
- advisor-context-and-intent
- adaptive-advisor-support
- shared-consultation-record
permissions:
- PRM-C05
- PRM-C06
- PRM-C13
- PRM-P001
- PRM-P009
- PRM-P010
- PRM-P011
- PRM-P103
- PRM-P105
- PRM-A031
- PRM-A032
- PRM-A033
- PRM-A034
- PRM-A035
- PRM-A036
- PRM-A037
- PRM-A038
- PRM-A039
- PRM-A040
- PRM-A044
- PRM-A218
requirements:
- id: prep.tasks
  information:
  - contact-purpose
  - consultation
  - hold
  - appointment
  - design-status
  collaboration:
  - - consultation-preparation
    - primary
  - - online-inquiry-routing
    - prepare-inquiry
  - - login-resume
    - not-prepared
  outputs:
  - prep-items
  - revision-request
  cases:
  - comparison-prep
  - inquiry-prep
  - design-not-ready
  version: 1
  performer: agent.prep
  handoffs:
  - step
  - designStatus
  - prep
  - ready
  models:
  - content.stall-reasons
  change:
    current: 설계사가 고객 카드, 메모, 가입설계 시스템을 따로 열어 보고 무엇을 준비할지 스스로 정할 것으로 봄 (가설). 회사가 주는 것은 표준 상담 절차나 점검표 정도일 것으로 봄.
    difference: 접촉 목적, 보류 사유, 약속, 고객 요청, 설계안 준비 상태를 한 번에 읽어 이 접촉 전에 처리할 일과 준비할 자료를 건별로 정리한다. 항목마다 기한과 이유를 붙이고, 가입설계 수정이 필요하면 수정할 항목을 설계안 조정·비교에 넘긴다.
    kpi_path:
    - - follow-up
      - prep-quality
      - 준비 가이드가 접촉 전에 꼭 해야 할 조치를 빠뜨리지 않는 비율이 이 요건의 직접 품질이다.
    - - new-channel-sales
      - contact-preparation-fit
      - 온라인 문의의 목적과 다음 조치를 준비 항목에 그대로 반영하면 준비 자료의 적합률이 오른다.
    - - follow-up
      - promise-fulfilled
      - 고객이 요청한 자료와 기한이 준비 항목으로 잡히면 약속한 후속 업무를 기한 안에 마치는 건이 늘어난다.
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 검수 표본에서 필수 조치가 준비 항목에 모두 들어간 비율, 문의 목적과 후속 조치가 준비 항목과 맞는 비율, 준비 미완료로 기한을 넘긴 약속 건수
    needs:
      data:
      - 접촉 추천의 목적·시점·근거
      - 상담 건의 고객 요청과 남은 확인 항목
      - 보류 사유와 재개 조건
      - 설계안의 준비 상태
      control:
      - 접촉 목적별 필수 조치 목록
      - 검토 가능 상태가 아닌 설계안을 준비 완료로 표시하지 않는 기준
      habit:
      - 접촉 전에 준비 항목을 열어 보고 마친 일을 표시한다
      - 빼거나 고친 항목에 이유를 남긴다
    risks:
    - risk: 준비 항목이 많아져 설계사가 읽지 않는다
      alternative: 필수 조치와 덧붙이는 안내를 나누고 필수 조치만 먼저 보인다
    - risk: 준비 소요 시간을 모르는 채 기한을 잡아 늦은 준비를 권한다
      alternative: 소요 시간 기준이 정해지기 전에는 약속 시각만 보이고 시작 권장 시점은 내지 않는다
  judgments:
    class:
      value: 기존 고도화
      basis: 표준 점검표와 고객 카드 조회는 있던 기능이고, 상담 건의 맥락을 읽어 건별 준비 항목으로 만드는 것이 달라짐.
      confidence: 보통
      confidence_note: 회사별 상담 준비 지원의 실제 모습이 확인 전
      changes_if: 상담 준비 점검표나 화면이 전혀 없고 설계사가 각자 하고 있으면 신규 (Q-prep-01)
      impact: 보통
    kpi_path:
      prep-quality:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능의 직접 품질로 정의함 (function-outcomes의 prep-quality).
        confidence: 높음
        confidence_note: 지표 문서가 기여 기능과 산식을 그대로 적음
        changes_if: 접촉 목적별 필수 조치 목록이 정해지지 않으면 잴 수 없음 (Q-prep-02)
      contact-preparation-fit:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 직접 품질로 적고 협업 요건 online-inquiry-routing과 consultation-preparation이 가리킴.
        confidence: 높음
        confidence_note: 지표 문서와 협업 요건이 그대로 정함
        changes_if: 온라인 문의가 Day1 범위에서 빠지면 문의 건에는 적용하지 않음
      promise-fulfilled:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적음. 이행은 설계사 실행과 일정 관리를 함께 거침.
        confidence: 보통
        confidence_note: 공동 성과이고 이 요건의 몫을 가를 기준선이 확인 전
        changes_if: 약속 지연의 원인이 준비가 아니라 고객 응답이면 기여가 작아짐
      follow-up-promise-fulfillment:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-prep-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 상담 전에 설계사가 무엇을 보고 준비하는지, 회사가 주는 준비 점검표나 표준 절차가 있는지 알려 주세요.
    status: 열림
  - id: Q-prep-02
    kind: 확인
    company: 회사별
    to: 현업
    text: '접촉 목적별로 꼭 해야 하는 조치(예: 비교표, 필수 안내 자료)와 자료별 준비 소요 시간의 기준이 있는지 알려 주세요.'
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 건별 준비 항목을 만드는 기능은 Project W에 새로 둠. 기존 고객 카드 화면을 고치는 일은 아니라고 봄
      question: 기존 CRM의 상담 준비 화면을 고쳐 쓰는지 확인이 필요합니다 (Q-prep-01).
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 접촉 목적, 자유 형식 요청, 보류 사유, 설계안 상태를 함께 읽어 높음. 추론과 업무 흐름: 목적과 상태에 따라 준비 항목과 넘길 기능이 달라짐. 리스크와 안전: 설계사에게만 보이고 설계사가 고름. 비용과 성과: 필수 조치 목록 규칙과
        견줄 기준선이 확인 전'
      question: 접촉 목적별 필수 조치가 정해지면 그 부분은 규칙으로 나눌 수 있습니다 (Q-prep-02).
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 준비를 요청하거나 접촉 추천 항목에서 준비를 열 때 시작. 일정이 확정되고 준비할 일이 확인된 때도 계기 (협업 요건 consultation-preparation)
      question: 일정이 확정되면 설계사가 열기 전에 미리 만들어 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 접촉 추천 목록을 첫 화면의 오늘 할 일에서 연다는 결정(contact.prioritize)에 맞춰 추천 항목이나 약속에서 여는 것을 주된 진입으로 봄. 대화 요청도 계기
      question: 대화로 준비를 요청하는 경우를 주된 진입으로 볼지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 준비 항목은 제안이고 설계사가 고르고 고침. 가입설계 수정 요청은 설계사가 확인한 뒤에 넘김'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사에게 보이는 내부 준비 안내. 고객에게 나가는 자료는 고객별 접촉 자료 작성과 공통 실행 기준이 통제
      question: null
      decided: null
      decided_reason: null
- id: prep.questions
  information:
  - contact-purpose
  - consultation
  - hold
  uses_outputs:
  - prep-items
  collaboration:
  - - consultation-preparation
    - primary
  - - online-inquiry-routing
    - prepare-inquiry
  outputs:
  - check-questions
  cases:
  - hold-question
  - no-basis-question
  version: 1
  performer: agent.prep
  handoffs:
  - prep
  models:
  - content.stall-reasons
  change:
    current: 상담에서 무엇을 물을지는 설계사가 경험으로 정하고, 회사는 표준 상담 스크립트나 질문지를 줄 것으로 봄 (가설).
    difference: 보류 사유 가운데 추정이나 미확인으로 남은 것, 고객 요청에서 빠진 조건, 재개 조건을 보고 이번 상담에서 확인할 질문을 건별로 제안한다. 질문마다 왜 묻는지와 답이 바꾸는 다음 행동을 붙인다.
    kpi_path:
    - - follow-up
      - prep-quality
      - 확인이 필요한 항목이 질문으로 빠짐없이 들어가면 준비 가이드의 필수 조치 반영률이 오른다.
    - - channel-productivity
      - recommendation-to-consultation
      - 연락 전에 물을 것이 정리되면 설계사가 추천받은 고객에게 실제로 연락해 상담을 시작하는 건이 늘어난다.
    - - new-channel-sales
      - contact-preparation-fit
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - qualified-conversations
      - lead-consultation
      - 연락 전에 물을 것이 정리되면 설계사가 배정 가망고객에게 실제로 연락해 상담을 시작하는 건이 늘어난다.
    measure: 미확인이나 추정으로 남은 항목 가운데 확인 질문이 붙은 비율, 상담 뒤 그 항목이 확인 상태로 바뀐 비율
    needs:
      data:
      - 체류 사유의 근거 구분과 재개 조건
      - 고객 요청과 남은 확인 항목
      control:
      - 건강·재무처럼 민감한 내용을 묻는 질문의 표현 기준
      habit:
      - 상담에서 물은 질문과 고객의 답을 기록에 남긴다
    risks:
    - risk: 추정에 기댄 질문이 고객에게 단정처럼 들린다
      alternative: 질문은 열린 꼴로 쓰고 추정 내용을 문장에 넣지 않는다
    - risk: 질문이 틀에 박혀 상담마다 같은 질문이 나온다
      alternative: 이미 답을 받은 항목은 빼고, 설계사가 뺀 질문은 같은 상담 건에 다시 내지 않는다
  judgments:
    class:
      value: 기존 고도화
      basis: 표준 스크립트와 질문지는 있던 것으로 보고, 상담 건의 미확인 항목에서 질문을 건별로 만드는 것이 달라짐. 신규와 사이에서 낮은 쪽으로 둠.
      confidence: 보통
      confidence_note: 표준 질문지의 보유가 확인 전
      changes_if: 표준 질문지가 없고 설계사가 각자 만들고 있으면 신규 (Q-prep-03)
      impact: 작음
    kpi_path:
      prep-quality:
        value: 근거 있음
        basis: 지표의 정의가 준비 가이드의 필수 조치 반영을 보며 확인 질문이 그 조치에 들어감.
        confidence: 보통
        confidence_note: 질문을 필수 조치에 넣을지는 검수표 기준이 정해져야 함
        changes_if: 검수표가 자료 준비만 보면 이 경로는 잴 수 없음
      recommendation-to-consultation:
        value: 근거 있음
        basis: 전략 성과 문서가 이 기능의 기여를 '연락 전 확인 사항과 질문을 정리'로 적음.
        confidence: 보통
        confidence_note: 공동 성과이고 설계사 실행과 고객 응답을 거침
        changes_if: 설계사가 질문을 쓰지 않으면 기여 근거 약함
      contact-preparation-fit:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      lead-consultation:
        value: 근거 있음
        basis: 같은 요건이 추천 고객의 상담 시작률에 같은 경로로 이어져 있다. 준비가 연락 여부를 바꾼다는 자료는 없다.
        confidence: 낮음
        confidence_note: 준비 가이드를 본 건과 보지 않은 건의 상담 시작률을 견준 자료가 없음
        changes_if: 준비 가이드 열람과 상담 시작을 이어 볼 수 없으면 뺀다
  questions:
  - id: Q-prep-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 상담 스크립트나 표준 질문지가 있는지, 설계사가 실제로 쓰는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 건별 확인 질문을 제안하는 기능은 Project W에 새로 둠
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 진술과 보류 사유를 읽어 무엇이 비었는지 찾아야 해 높음. 추론과 업무 흐름: 사유와 목적에 따라 물을 것이 달라짐. 리스크와 안전: 설계사가 골라 쓰고 고객에게 직접 나가지 않음. 비용과 성과: 사유별 고정 질문 목록과 견줄
        기준선이 확인 전'
      question: 체류 사유 분류마다 고정 질문을 두면 규칙으로 충분한지 견줄 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 준비 항목을 만들 때 함께 만든다 (협업 요건 consultation-preparation의 primary)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 접촉 전 할 일과 준비 자료 정리와 같은 진입을 따름
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 질문은 설계사가 상담에서 쓸지 정하는 안내. 추정을 단정으로 쓰지 않는 표현 기준을 둠'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사에게 보이는 내부 안내. 건강·재무를 묻는 질문의 표현은 준법 확인이 필요해 보임
      question: 민감한 내용을 묻는 질문의 표현 기준을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: prep.tailor
  information:
  - support-level
  - practice
  - effective-behavior
  uses_outputs:
  - prep-items
  - check-questions
  collaboration:
  - - diagnosis-to-coaching
    - upcoming-consultation
  outputs:
  - tailored-guide
  cases:
  - novice-detail
  - practiced-question
  - behavior-not-applicable
  version: 1
  performer: agent.prep
  handoffs:
  - tailoring
  - support
  - benchmark
  models:
  - model.effective-behavior
  - model.advisor-profile
  change:
    current: 상담 준비 지원은 경력과 상관없이 같은 자료가 주어지고, 신인은 선배나 지점장에게 물어 채울 것으로 봄 (가설). 교육에서 배운 행동이 다음 상담 준비에 다시 나타나는 길은 없을 것으로 봄.
    difference: 설계사 진단·평가가 넘긴 업무별 경험과 도움이 필요한 항목에 맞춰 안내의 깊이를 고른다. AI 코칭·셀프 트레이닝에서 연습한 질문과 현업 검토를 거친 우수 행동 가운데 이번 상담에 맞는 것을 준비 가이드에 덧붙인다. 필수 조치는 누구에게나 같다.
    kpi_path:
    - - skill-growth
      - skill-transfer
      - 연습한 질문과 검토된 우수 행동이 해당 상담의 준비 가이드에 보이면 배운 행동을 실제 상담에서 쓰는 비율이 오른다.
    measure: 배운 행동을 적용할 조건이 맞는 상담 가운데 준비 가이드에 그 행동이 덧붙은 비율, 그 상담에서 실제로 실천한 비율
    needs:
      data:
      - 업무별 경험과 도움이 필요한 항목
      - 연습한 질문과 피드백
      - 현업 검토를 거친 우수 행동과 적용 조건
      control:
      - 프로필 신호와 진단 결과를 평가·위촉·수수료에 잇지 않는 통제 기준(control.advisor-profile) (PRM-C03)
      - 덧붙인 안내가 필수 조치의 순서와 내용을 바꾸지 않는다는 기준
      habit:
      - 상담 뒤 덧붙은 행동을 해 봤는지 표시한다
    risks:
    - risk: 안내 깊이가 설계사에게 낙인처럼 느껴진다
      alternative: 깊이는 설계사 본인이 바꿀 수 있고 관리자에게는 건별로 보이지 않는다
    - risk: 조건이 다른 상담에 우수 행동을 덧붙여 어색한 상담이 된다
      alternative: 적용 조건이 맞을 때만 덧붙이고 맞지 않으면 아무것도 덧붙이지 않는다
  judgments:
    class:
      value: 신규
      basis: 진단과 코칭의 결과를 다음 상담의 준비 안내에 잇는 일은 지금 선배나 지점장이 말로 하고 시스템에는 없다고 봄.
      confidence: 보통
      confidence_note: 지금 모습이 가설이고 회사별 신인 지원 방식이 확인 전
      changes_if: 교육 시스템이 과제를 상담 준비 화면에 이미 보여 주고 있으면 기존 고도화 (Q-prep-04)
      impact: 보통
    kpi_path:
      skill-transfer:
        value: 근거 있음
        basis: 협업 요건 diagnosis-to-coaching이 유사 상담을 앞두고 이 기능이 준비에 반영한다고 정함. 지표 문서의 기여 기능에는 이 기능이 아직 없음.
        confidence: 보통
        confidence_note: 지표 쪽에 이 기능의 기여가 적혀 있지 않아 공용 변경 요청에 올림
        changes_if: 우수 행동의 적용 조건을 상담 건과 맞출 데이터가 없으면 기여 근거 약함
  questions:
  - id: Q-prep-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 신인과 경력 설계사의 상담 준비 지원이 지금 다르게 제공되는지(멘토, 동행, 교육 과제), 교육에서 배운 내용이 상담 준비에 다시 쓰이는 길이 있는지 알려 주세요.
    status: 열림
  - id: Q-prep-05
    kind: 논의
    company: 공통
    to: 현업
    text: 안내의 깊이를 누가 정할지 정해야 합니다.
    options:
    - 진단 결과로 제안하고 설계사가 직접 바꾼다
    - 진단 결과로만 정한다
    recommendation: 진단 결과로 제안하고 설계사가 직접 바꾼다. 진단 모델이 본인이 바꾼 안내 설정을 프로필 신호에 두고 있다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 진단·코칭 결과를 준비 안내에 잇는 기능은 지금 없다고 봄 (가설)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 연습한 질문과 우수 행동이 이번 상담의 목적과 맞는지 읽어야 함. 추론과 업무 흐름: 맞는 것만 골라 덧붙이고 맞지 않으면 덧붙이지 않음. 리스크와 안전: 필수 조치를 바꾸지 않고 설계사가 고름. 비용과 성과: 안내 깊이 선택은 정해진
        조건이라 규칙으로 충분'
      question: 우수 행동의 적용 조건이 정형 조건으로 정해지면 덧붙이기도 규칙으로 충분한지 견줄 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 준비 가이드를 만들 때 함께 적용. 유사한 상담을 앞둔 때가 조건 (협업 요건 diagnosis-to-coaching의 upcoming-consultation)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 접촉 전 할 일과 준비 자료 정리 안에서 불리고 진단, 코칭, 벤치마킹의 결과를 받아 씀 (연결 tailoring, support, benchmark)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 덧붙인 안내는 설계사가 쓸지 정함. 깊이는 본인이 바꿈. 필수 조치는 그대로라 빠뜨릴 위험이 없음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 설계사 진단 결과를 쓰므로 통제 기준 control.advisor-profile의 적용 대상. 위촉 계약과의 관계는 고객사 법무 확인 전 (102 설계 2.5절)
      question: 설계사 진단 결과를 준비 안내에 쓰는 일을 준법·법무 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 안내 깊이 고르기
      mode: 규칙
    - step: 연습한 질문과 우수 행동이 이번 상담에 맞는지 판단해 덧붙이기
      mode: LLM 판단
- id: prep.update
  information:
  - contact-purpose
  - consultation
  - hold
  - appointment
  - design-status
  uses_outputs:
  - prep-items
  - check-questions
  collaboration:
  - - customer-change
    - prep-change
  - - advisor-decision-and-execution
    - reprepare
  - - resume-on-condition
    - resume-prep
  - - promise-registration-and-overdue
    - remaining-prep
  outputs:
  - prep-items
  - revision-request
  cases:
  - date-and-material-change
  - purpose-modified
  - wrong-file-arrived
  - overdue-prep
  collaboration_cases:
  - - customer-change
    - friday-to-monday
  version: 1
  performer: agent.prep
  handoffs:
  - step
  - designStatus
  - ready
  change:
    current: 고객이 약속이나 요청을 바꾸면 설계사가 메모를 고치고 준비할 것을 머릿속으로 다시 정할 것으로 봄 (가설).
    difference: 약속, 고객 요청, 접촉 목적, 설계안 상태가 바뀌면 그 변화가 닿는 준비 항목만 다시 정한다. 더는 맞지 않는 항목은 무효로 표시하고 새로 필요한 준비와 남은 준비, 해결 조건을 보인다.
    kpi_path:
    - - follow-up
      - promise-fulfilled
      - 바뀐 약속과 요청에 맞는 준비가 바로 잡히면 옛 기한에 맞춘 준비로 약속을 놓치는 건이 준다.
    - - channel-productivity
      - design-change-review
      - 고객이 요청한 수정을 가입설계 수정 요청으로 바로 정리해 넘기면 수정안 검토까지 걸리는 시간이 준다.
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 변경이 생긴 건 가운데 준비 항목이 최신 약속·요청과 맞는 비율, 무효가 된 항목이 남아 있던 건수, 변경 확인부터 가입설계 수정 요청까지 걸린 시간
    needs:
      data:
      - 바뀐 사실과 적용 시점
      - 기존 준비 항목과 완료 상태
      - 수정안의 준비 상태
      control:
      - 설계사가 마쳤다고 표시한 항목을 자동으로 되돌리지 않는 기준
      habit:
      - 고객이 바꾼 약속과 요청을 그때 기록에 남긴다
    risks:
    - risk: 이미 마친 준비가 무효로 바뀌어 설계사가 다시 일한다
      alternative: 무효 처리 전에 무엇이 왜 맞지 않게 됐는지 보이고 다시 쓸 수 있는 부분을 표시한다
    - risk: 도착한 자료가 요청한 자료인지 가리지 못해 준비 완료로 잘못 표시한다
      alternative: 자료 종류와 버전을 요청과 대조하고 다르면 준비 미완료로 둔다
  judgments:
    class:
      value: 신규
      basis: 바뀐 사실을 보고 앞서 정한 준비 범위를 스스로 고치는 일은 지금 설계사가 메모로 하는 일로 봄. 접촉 추천의 재판단과 같은 성격임.
      confidence: 보통
      confidence_note: 지금 모습이 가설
      changes_if: 고객사 시스템이 약속 변경에 맞춰 할 일 목록을 자동으로 고치고 있으면 기존 고도화
      impact: 보통
    kpi_path:
      promise-fulfilled:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 기능을 기여 기능으로 적고 협업 요건 customer-change가 같은 전략 지표를 가리킴.
        confidence: 보통
        confidence_note: 공동 성과이고 변경 건만 따로 본 기준선이 없음
        changes_if: 약속 변경이 드물면 기여가 작아짐
      design-change-review:
        value: 근거 있음
        basis: 협업 요건 customer-change가 이 지표를 가리키고 이 기능이 준비 범위를 다시 정함. 지표 문서의 기여 기능에는 이 기능이 아직 없음.
        confidence: 낮음
        confidence_note: 시간의 대부분이 가입설계 쪽에서 쓰일 것으로 보여 이 요건의 몫이 작을 수 있음
        changes_if: 변경 요청이 준비 가이드를 거치지 않고 가입설계로 바로 가면 기여 근거 약함
      follow-up-promise-fulfillment:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-prep-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객이 약속이나 요청을 바꿨을 때 설계사가 준비할 것을 어떻게 다시 정하는지, 그 과정에서 자주 놓치는 것이 무엇인지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 변경 사건이 닿는 준비 항목만 다시 정하는 기능은 지금 없다고 봄 (가설)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 메모와 도착 자료가 어느 준비 항목을 바꾸는지 읽어야 함. 추론과 업무 흐름: 날짜, 자료, 보장 조건이 겹쳐 바뀌면 확인 순서와 넘길 기능이 달라짐. 리스크와 안전: 설계사가 확인하고 마친 항목은 되돌리지 않음. 비용과 성과:
        기준선 확인 전'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: 협업 요건이 약속·요청 변경, 설계사의 수정, 보류 재개, 기한 경과를 계기로 정함 (customer-change, advisor-decision-and-execution, resume-on-condition, promise-registration-and-overdue)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: 협업 요건이 상담·활동 기록, 접촉 추천, 일정 관리에서 넘어오는 것으로 정함
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 바뀐 준비 범위는 제안이고 설계사가 확인. 무효 표시는 잘못된 준비를 막는 쪽으로만 작동'
      question: 무효가 된 준비 항목의 표시는 승인 없이 바로 적용할지 정해 주세요.
      decided: 제안 후 승인
      decided_reason: 'Ben 2026-11-16 23:37 (122 결정 4, D-06): 무효 표시 단계만 자동 실행. 고객에게 나가기 전의 내부 표시라 접촉 추천과 같은 기준이다. 나머지 단계는 제안 후 승인'
    control:
      value: 일반
      confidence: 보통
      basis: 설계사에게 보이는 내부 준비 안내의 갱신
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 무효가 된 준비 항목의 표시
      mode: 규칙
      human: 자동 실행
    - step: 바뀐 준비 범위의 제안
      mode: LLM 판단
      human: 제안 후 승인
information:
  contact-purpose:
  - recommendation-record
  consultation:
  - case
  hold:
  - journey-hold
  appointment:
  - activity
  design-status:
  - quote
  practice:
  - coach
  effective-behavior:
  - coach
  support-level:
  - advisor-assessment
outputs:
  prep-items:
  - activity
  check-questions:
  - activity
  tailored-guide:
  - activity
  revision-request:
  - case
information_change:
  contact-purpose:
    current: 접촉 목적과 추천 근거가 시스템에 남지 않고 설계사가 정할 것으로 봄 (가설)
    difference: 접촉 추천이 남긴 목적, 시점, 근거를 준비의 출발점으로 받는다
  consultation:
    current: 상담 목적과 고객 요청은 자유 메모에 있을 것으로 봄 (가설)
    difference: 고객 요청 자료와 남은 확인 항목을 항목으로 본다
  hold:
    current: 보류 이유는 자유 메모에 있을 것으로 봄 (가설)
    difference: 사유의 근거 구분과 재개 조건을 받아 준비물과 질문을 정한다
  appointment:
    current: 약속 일시와 채널은 일정이나 활동 기록에 있을 것으로 봄 (가설)
  design-status:
    current: 설계안과 버전은 가입설계 시스템에 있을 것으로 봄 (가설)
    difference: 수정안이 검토 가능한 상태인지와 남은 확인 항목을 함께 받는다
  practice:
    current: 교육 이수 기록은 있으나 연습한 질문과 피드백은 남지 않을 것으로 봄 (가설)
    difference: 연습한 질문과 피드백을 다음 상담의 준비에 쓴다
  effective-behavior:
    current: 우수 사례는 교육 자료나 구전으로 전해질 것으로 봄 (가설)
    difference: 현업 검토를 거친 행동과 적용 조건을 받아 조건이 맞는 상담에 덧붙인다
  support-level:
    current: 설계사 평가는 실적 중심이고 업무별 경험과 도움이 필요한 항목은 정리돼 있지 않을 것으로 봄 (가설)
    difference: 업무별 경험과 도움이 필요한 항목을 받아 안내의 깊이를 고른다
judgments:
  information:
    contact-purpose:
      value: 신규
      basis: 접촉 추천의 판단 기록은 Operational Intelligence에 새로 쌓는 정보임 (데이터 정의).
      confidence: 보통
      confidence_note: 활동 기록에 접촉 목적 칸이 있는지 확인 전
      changes_if: 접촉 목적을 남기는 기록이 이미 있으면 기존 고도화
    consultation:
      value: 기존 고도화
      basis: 상담 메모는 있던 정보이고 고객 요청과 남은 확인 항목을 항목으로 쓰는 것이 달라짐.
      confidence: 낮음
      confidence_note: 메모가 시스템에 남는지 모름
      changes_if: 요청이 시스템에 남지 않으면 신규
    hold:
      value: 신규
      basis: 사유의 근거 구분과 재개 조건을 가진 기록은 지금 없다고 봄.
      confidence: 보통
      confidence_note: CRM의 보류 사유 칸이 확인 전
      changes_if: 보류 사유 코드가 입력되고 있으면 기존 고도화
    appointment:
      value: 기존 유지
      basis: 약속 일시와 채널은 일정과 활동 기록의 기본 정보임.
      confidence: 보통
      confidence_note: 회사별 일정 등록 수준이 확인 전
      changes_if: 약속이 시스템에 남지 않으면 기존 고도화
    design-status:
      value: 기존 고도화
      basis: 설계안과 버전은 있던 정보이고 검토 가능 여부와 남은 확인 항목을 함께 받는 것이 달라짐.
      confidence: 보통
      confidence_note: 가입설계 시스템이 상태를 넘겨줄 길이 확인 전
      changes_if: 가입설계 시스템이 이미 검토 상태를 제공하면 기존 유지
    practice:
      value: 신규
      basis: 연습한 질문과 피드백은 AI 코칭·셀프 트레이닝이 새로 남기는 기록임.
      confidence: 보통
      confidence_note: 기존 교육 시스템의 기록 수준이 확인 전
      changes_if: 롤플레이 결과가 교육 시스템에 이미 남으면 기존 고도화
    effective-behavior:
      value: 신규
      basis: 적용 조건이 붙고 현업 검토를 거친 우수 행동은 지금 없는 정보로 봄.
      confidence: 보통
      confidence_note: 기존 우수 사례 자료의 형태가 확인 전
      changes_if: 적용 조건이 정리된 우수 사례집이 있으면 기존 고도화
    support-level:
      value: 신규
      basis: 업무별 경험과 도움이 필요한 항목은 설계사 진단 모델이 새로 내는 정보임.
      confidence: 보통
      confidence_note: 기존 역량 평가의 항목이 확인 전
      changes_if: 업무별 역량 평가가 이미 있으면 기존 고도화
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 상담 건의 상태, 보류 사유, 고객 요청을 읽어 준비 항목을 만든다 (요건 tasks, questions).
      추론과 업무 흐름: 할 일 정리, 질문 제안, 안내 조정의 순서가 정해져 있다. 변경이 오면 영향을 받는 항목을 다시 만든다 (요건 update).
      리스크와 안전: 설계사가 보는 준비 안내이고 고객에게 나가지 않는다. 프로필 신호를 쓰는 조정은 통제 기준을 따른다 (요건 tailor).
      비용과 성과: 상황마다 준비 항목이 달라 문장 생성이 필요하다. 다른 기능을 부르는 순서는 협업 요건이 정한다.
    confidence: 낮음
    confidence_note: 준비할 자료를 스스로 골라 다른 기능을 부르는지, 정해진 순서로만 부르는지 명세가 가르지 않음
    changes_if: 준비 범위를 스스로 정하고 필요한 기능을 골라 부르면 에이전트로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 준비 항목이나 확인 질문이 이번 상담과 맞지 않음
  who: 담당 설계사
  how: 그 자리에서 항목을 빼거나 고치고 이유를 남긴다. 이유는 상담·활동 기록에 남아 같은 상담 건의 다음 준비에 반영된다.
- wrong: 안내의 깊이가 맞지 않음
  who: 설계사 본인
  how: 안내 설정을 직접 바꾼다. 진단 결과 자체에 대한 이의는 설계사 진단·평가의 본인 열람과 이의 절차로 낸다.
- wrong: 덧붙은 우수 행동이 상담 조건과 맞지 않음
  who: 우수 행동을 검토하는 현업 담당(후보)
  how: 설계사가 '맞지 않음'으로 표시한 건을 모아 적용 조건을 고친다.
- wrong: 접촉 목적별 필수 조치, 준비 소요 시간 같은 기준
  who: 영업채널 상담 운영 담당(후보)
  how: 주마다 표본을 검수한다. 기준을 벗어나면 원인, 수정 담당, 재검증 시점을 남긴다.
cases:
- comparison-prep
- inquiry-prep
- design-not-ready
- hold-question
- no-basis-question
- novice-detail
- practiced-question
- behavior-not-applicable
- date-and-material-change
- purpose-modified
- wrong-file-arrived
- overdue-prep
questions:
- id: Q-prep-07
  kind: 확인
  company: 공통
  to: IT
  text: 접촉 준비 가이드가 준비할 자료를 스스로 골라 다른 기능(고객별 접촉 자료 작성, 설계안 조정·비교)을 부르게 할지, 정해진 순서로만 부르게 할지 정해야 구현 형태를 정할 수 있습니다.
  status: 열림
```

#qa 업무 지식 안내 기능 명세 (업무 그룹: 지식 Q&A)

```yaml
okf_version: '0.3'
type: Functional Specification
id: qa
title: 업무 지식 안내 기능 명세
status: draft
version: 5
updated: '2026-11-17'
work_group: knowledge-qa
principles:
- advisor-context-and-intent
permissions:
- PRM-C13
- PRM-P037
- PRM-P123
- PRM-P124
- PRM-A158
- PRM-A159
- PRM-A160
- PRM-A161
- PRM-A162
- PRM-A163
- PRM-A164
- PRM-A165
- PRM-A195
- PRM-D067
requirements:
- id: qa.search
  information:
  - approved-document
  collaboration: []
  outputs:
  - search-result
  cases:
  - keyword-search
  version: 1
  performer: app.knowledge-search
  handoffs:
  - qa
  change:
    current: 사내 지식 포털이나 게시판에서 규정·매뉴얼·인수기준을 키워드로 찾고 FAQ를 보는 것으로 봄 (가설). 개정 전 문서가 함께 검색될 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 키워드 검색과 FAQ는 있던 기능이고 그대로 둠.
      confidence: 보통
      confidence_note: 양사 지식 검색의 범위와 버전 관리가 확인 전
      changes_if: 문서가 파일로만 흩어져 검색이 안 되면 기존 고도화 (Q-qa-01)
      impact: 작음
  questions:
  - id: Q-qa-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 규정·매뉴얼·인수기준을 지금 어디에서 찾는지, 문서에 버전과 적용일이 붙어 있는지, FAQ를 누가 관리하는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 키워드 검색과 FAQ는 있던 기능이고 그대로 둠.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: qa.answer
  information:
  - approved-document
  - product-condition
  collaboration: []
  outputs:
  - grounded-answer
  cases:
  - superseded-version
  - effective-date
  - no-source
  - conflicting-documents
  - company-difference
  version: 1
  performer: agent.qa
  handoffs:
  - qa
  change:
    current: 설계사가 문서를 찾아 읽고 해당 조항을 스스로 가리거나 지점 총무나 본사 담당자에게 전화나 메신저로 묻는 것으로 봄 (가설).
    difference: 말로 물으면 승인된 문서에서 해당 조항을 찾아 답하고 문서 이름, 조항, 버전, 적용일을 붙임. 질문의 시점(청약일, 계약일)에 맞는 버전을 가리고 회사가 다르면 회사별로 나눠 답함. 근거가 없으면 답하지 않고 담당 부서를 안내하며 답하지 못한 질문을 지식 운영
      담당에게 넘김.
    kpi_path:
    - - work-efficiency
      - lookup-accuracy
      - 답의 근거 조항과 적용일이 승인 문서와 맞는지를 이 지표가 직접 잰다
    - - work-efficiency
      - admin-time
      - 문서를 찾아 읽거나 담당자에게 묻고 기다리던 시간이 준다
    measure: 검수 답변 가운데 근거 조항과 적용일이 승인 문서와 일치한 비율, 근거 없이 답한 건수, 답하지 못한 질문의 비율, 문의 한 건당 설계사 작업 시간
    needs:
      data:
      - 승인된 규정·매뉴얼·인수기준의 조항 단위 본문
      - 버전과 적용일
      - 문서 소관 부서
      - 회사 구분
      control:
      - 승인된 문서만 근거로 씀
      - 근거가 없으면 답하지 않음
      - 개정되면 이전 버전을 근거로 한 답을 낡은 것으로 표시
      - 답변 표본 검수 (PRM-C13)
      habit:
      - 담당자에게 전화하기 전에 먼저 물어봄
      - 답에 붙은 조항과 적용일을 확인함
    risks:
    - risk: 개정 전 조항으로 답함
      alternative: 문서마다 적용일을 관리하고 질문 시점에 맞는 버전만 씀. 개정되면 관련 답을 다시 검수함
    - risk: 문서에 없는 내용을 그럴듯하게 답함
      alternative: 인용할 조항이 없으면 답하지 않고 담당 부서를 안내함
    - risk: 동양생명과 ABL생명의 기준을 섞어 답함
      alternative: 답마다 회사를 표시하고 묻는 설계사의 소속 회사 기준을 먼저 보임
  judgments:
    class:
      value: 기존 고도화
      basis: 문서 검색과 FAQ는 있던 기능이고 질문을 읽어 해당 조항과 적용일을 가려 답하는 방식이 더해짐.
      confidence: 보통
      confidence_note: 승인 문서가 조항 단위로 쓸 형태인지 확인 전
      changes_if: 문서에 버전과 적용일 관리가 없으면 문서 정비가 먼저라 범위가 커짐 (Q-qa-01)
      impact: 보통
    kpi_path:
      lookup-accuracy:
        value: 근거 있음
        basis: 기능별 성과 지표에 이 기능의 기여가 '승인 규정과 업무 매뉴얼의 적용일·조항을 근거로 답함'으로 적혀 있음.
        confidence: 높음
        confidence_note: 지표 문서가 지식 안내를 따로 집계하도록 정함
        changes_if: 없음
      admin-time:
        value: 근거 있음
        basis: 지표 문서에 기여가 적혀 있으나 설계사가 규정 문의에 쓰는 시간은 측정 전.
        confidence: 낮음
        confidence_note: 문의 빈도와 답을 기다리는 시간의 기준선이 없음
        changes_if: 문의가 드물면 기여 근거 약함 (Q-qa-02)
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 1
      basis: 가입설계안을 보며 묻는 규정 질문은 지식 안내와 고객 설명 사이에서 갈릴 수 있다.
      confidence: 낮음
      confidence_note: 대부분은 조회 한 번으로 끝날 것으로 보는 가설
      changes_if: 지식 질문이 다른 기능과 섞이지 않는다고 확인되면 필요 없음으로 둔다.
  questions:
  - id: Q-qa-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사가 규정·인수기준을 누구에게 얼마나 자주 묻는지, 답을 얼마나 기다리는지 알려 주세요.
    status: 열림
  - id: Q-qa-03
    kind: 논의
    company: 공통
    to: 현업
    text: 답의 근거로 쓸 문서의 범위를 정해 주세요.
    options:
    - 승인 절차를 거친 규정·매뉴얼·인수기준만 씀
    - 공지와 담당자 답변 이력까지 씀
    recommendation: 승인 절차를 거친 규정·매뉴얼·인수기준만 씀. 담당자 답변 이력은 적용일과 승인 여부가 분명하지 않다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 문서 검색에 질문에 답하는 길을 더함. 근거가 되는 승인 문서는 그대로 씀
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 구어체 질문을 문서의 용어와 조항에 맞춰 읽어야 하고 문서 형식이 여럿임. 추론과 업무 흐름: 질문 시점에 맞는 버전을 가리고 문서 사이의 어긋남을 확인하며 근거가 없으면 넘김. 리스크와 안전: 조항 인용과 적용일 표시로 통제하고 근거가
        없으면 답하지 않음. 비용과 성과: 문의량의 기준선이 확인 전이라 높음으로 두지 않음'
      question: 문의량이 적으면 FAQ를 보강하는 것으로 충분한지 견줘 정합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 업무 중에 묻고 바로 답을 받아야 함
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 말로 묻는 요건. 검색 화면에서 이어 묻는 길도 있음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 답은 근거를 보여 줄 뿐이고 그 건에 어떻게 적용할지는 설계사와 담당 부서가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 판매와 인수에 관한 규정을 AI가 안내하므로 틀린 답이 불완전판매나 청약 보완으로 이어짐
      question: 판매·권유 규정에 관한 답을 준법 검토 대상으로 둘지, 표본 검수로 충분한지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: qa.design-rule
  information:
  - approved-document
  - product-condition
  collaboration:
  - - needs-to-initial-design
    - rule-clarification
  outputs:
  - rule-basis
  cases:
  - rule-for-design
  - no-underwriting-decision
  - system-mismatch
  version: 1
  performer: agent.qa
  handoffs:
  - qa
  - usage
  change:
    current: 가입설계 중 가입 조건이나 인수기준이 헷갈리면 설계사가 화면을 떠나 문서를 찾거나 담당자에게 묻는 것으로 봄 (가설). 가입설계 시스템의 규칙 검증은 결과만 알리고 근거 조항은 보이지 않을 것으로 봄.
    difference: 가입설계 입력·가입 조건 확인이 업무·상품 기준의 해석 근거를 요청하면 그 건의 조건(상품, 나이, 담보)에 맞는 승인된 기준과 적용일을 찾아 넘김. 설계사는 가입설계 흐름 안에서 근거를 봄. 인수 가능 여부는 판정하지 않고 공식 확인이 필요한 항목은 선심사로
      넘어감.
    kpi_path:
    - - work-efficiency
      - lookup-accuracy
      - 넘긴 기준의 조항과 적용일이 승인 문서와 맞는지를 이 지표로 잰다
    - - claims-and-expenses
      - first-application-supplements
      - 인수기준의 근거를 청약 전에 확인하면 기준을 잘못 알아 생기는 보완 요청이 준다
    measure: 넘긴 근거 가운데 조항·적용일이 승인 문서와 일치한 비율, 가입설계 중 기준 문의가 담당자에게 넘어간 건수
    needs:
      data:
      - 상품별 적용 조건과 인수기준의 조항·버전·적용일
      - 가입설계 건의 상품·나이·담보 조건
      control:
      - 인수 가능 여부를 단정하지 않음
      - 가입설계 시스템의 규칙 검증 결과를 우선함
      - 승인된 문서만 근거로 씀
      habit:
      - 가입설계 중 헷갈리는 기준을 그 자리에서 확인함
    risks:
    - risk: 안내한 근거를 인수 승낙으로 받아들임
      alternative: 공식 심사 결과가 아님을 표시하고 확인이 필요한 항목은 선심사로 넘김
    - risk: 문서의 기준과 시스템 규칙이 어긋남
      alternative: 시스템의 검증 결과를 우선하고 어긋남을 문서 소관 부서에 알림
  judgments:
    class:
      value: 기존 고도화
      basis: 인수기준 문서 조회는 있던 기능이고 가입설계 건의 조건에 맞춰 근거를 찾아 흐름 안에서 넘기는 부분이 더해짐.
      confidence: 보통
      confidence_note: 가입설계 시스템이 근거 조항을 이미 보이는지 확인 전
      changes_if: 규칙 검증 결과에 근거 조항이 이미 보이면 기존 유지 (Q-qa-04)
      impact: 작음
    kpi_path:
      lookup-accuracy:
        value: 근거 있음
        basis: 같은 지표가 지식 안내의 답을 원천과 대조함. 가입설계 중 넘긴 근거도 같은 방식으로 검수함.
        confidence: 보통
        confidence_note: 가입설계 중 넘긴 근거를 따로 집계할지 정해지지 않음
        changes_if: 따로 집계하지 않으면 qa.answer의 검수에 합침
      first-application-supplements:
        value: 기여 근거 약함
        basis: 인수기준 문의가 보완 요청의 원인인지 확인 전. 102 설계도 후보 경로로만 적음.
        confidence: 보통
        confidence_note: 보완 사유의 구성을 모름
        changes_if: 인수기준 오해가 보완의 주된 사유로 확인되면 근거 있음. 서류 누락이 대부분이면 연결을 뺌 (Q-qa-05)
  questions:
  - id: Q-qa-04
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계 시스템이 가입 조건 검증에서 걸린 이유와 근거 조항을 지금 보여 주는지 알려 주세요.
    status: 열림
  - id: Q-qa-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 청약 보완 요청 사유 가운데 인수기준을 잘못 알아 생긴 것의 비중을 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 인수기준 조회를 가입설계 흐름 안의 근거 제공으로 넓힘
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 가입설계 건의 조건을 문서의 적용 조건과 맞춰 읽어야 함. 추론과 업무 흐름: 상품과 조건에 따라 볼 문서와 조항이 달라짐. 리스크와 안전: 근거만 주고 판정은 하지 않음. 비용과 성과: 요청 빈도가 확인 전. 가입 조건의 판정 자체는
        규칙이 맡음'
      question: 가입설계 시스템이 근거 조항을 내줄 수 있으면 에이전트 없이 연결만으로 충분한지 견줘 정합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 가입설계 입력·가입 조건 확인이 근거를 요청할 때 답함
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: '협업 요건 needs-to-initial-design의 rule-clarification과 연결 usage: 가입설계 입력·가입 조건 확인이 부름'
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 근거를 줄 뿐이고 가입설계안은 설계사가, 인수는 심사 부서가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 인수기준 안내가 고지와 심사에 닿음. qa.answer와 같은 통제를 씀
      question: null
      decided: null
      decided_reason: null
information:
  approved-document:
  - rule
  product-condition:
  - product
outputs:
  search-result:
  - rule
  grounded-answer:
  - rule
  rule-basis:
  - rule
information_change:
  approved-document:
    current: 규정·매뉴얼·인수기준은 문서 파일이나 지식 포털에 있는 것으로 봄 (가설). 버전과 적용일이 문서마다 붙어 있는지는 확인 전.
    difference: 조항 단위로 버전·적용일·소관 부서·회사 구분을 붙여 답의 근거로 인용한다.
  product-condition:
    current: 상품별 가입 조건과 인수기준은 상품 문서와 양사 상품·보험료 시스템에 있는 것으로 봄 (가설).
judgments:
  information:
    approved-document:
      value: 기존 고도화
      basis: 승인 문서는 있던 정보이고 조항 단위의 버전·적용일 관리가 더해짐.
      confidence: 보통
      confidence_note: 지금 문서의 관리 수준이 확인 전
      changes_if: 조항 단위 버전 관리가 이미 있으면 기존 유지 (Q-qa-01)
    product-condition:
      value: 기존 유지
      basis: 상품별 적용 조건과 인수기준은 보험사에 있는 기준 정보.
      confidence: 보통
      confidence_note: 양사 기준의 차이와 통합 범위가 확인 전
      changes_if: 없음
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 승인된 규정, 매뉴얼, 인수기준 문서를 읽고 질문은 자연어로 받는다 (요건 answer).
      추론과 업무 흐름: 검색하고 조항을 인용해 답하는 순서가 정해져 있다. 문서끼리 어긋나면 둘을 함께 보인다 (요건 answer).
      리스크와 안전: 인용할 조항이 없으면 답하지 않는다. 문서 이름, 조항, 버전, 적용일을 붙인다.
      비용과 성과: 검색은 앱 기능이고 답변 문장만 LLM이 맡는다.
    confidence: 보통
    confidence_note: 승인 문서의 최신 버전을 어디서 받는지 모름
    changes_if: 여러 문서를 스스로 골라 가며 추론해야 하는 질문이 많으면 에이전트로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 답의 근거 조항이나 적용일
  who: 물은 설계사와 지식 운영 담당
  how: 설계사가 틀린 답을 알리면 운영 담당이 승인 문서와 대조해 고치고 같은 질문을 다시 검수한다. 답변 표본을 주마다 검수한다.
- wrong: 승인 문서 자체가 낡았거나 문서끼리 어긋남
  who: 문서 소관 부서
  how: 문서를 고치고 개정 적용일을 등록한다. 그때까지 해당 주제는 답하지 않고 담당 부서를 안내한다.
- wrong: 답하지 못한 질문
  who: 지식 운영 담당
  how: 답하지 못한 질문을 모아 문서 보완이나 FAQ 추가를 소관 부서에 요청한다.
cases:
- keyword-search
- superseded-version
- effective-date
- no-source
- conflicting-documents
- company-difference
- rule-for-design
- no-underwriting-decision
- system-mismatch
```

#record 상담·활동 기록 기능 명세 (업무 그룹: 영업활동 관리 지원)

```yaml
okf_version: '0.3'
type: Functional Specification
id: record
title: 상담·활동 기록 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: activity-management
principles:
- shared-consultation-record
- decision-reasons-and-outcomes
- benchmark-effective-behaviors
permissions:
- PRM-C01
- PRM-C02
- PRM-C03
- PRM-C06
- PRM-C13
- PRM-P020
- PRM-P021
- PRM-P035
- PRM-P049
- PRM-P060
- PRM-P061
- PRM-P108
- PRM-P109
- PRM-A013
- PRM-A064
- PRM-A065
- PRM-A066
- PRM-A067
- PRM-A068
- PRM-A069
- PRM-A070
- PRM-A071
- PRM-A072
- PRM-A073
- PRM-A074
- PRM-A075
- PRM-A076
- PRM-A077
- PRM-A078
- PRM-A079
- PRM-A080
- PRM-A130
- PRM-D010
- PRM-D011
- PRM-D024
- PRM-D028
- PRM-D033
- PRM-D040
requirements:
- id: record.draft
  information:
  - consultation-source
  - contact-log
  - case-context
  collaboration:
  - - consultation-outcome-feedback
    - primary
  outputs:
  - record-draft
  cases:
  - fact-statement-estimate
  - missing-field
  version: 1
  performer: agent.record
  handoffs:
  - action
  - log
  models:
  - content.consultation-record
  change:
    current: 설계사가 상담 뒤에 SFA 활동 입력 화면에 접촉 일시·채널·결과 코드와 자유 메모를 직접 적는 것으로 봄 (가설). 입력이 밀리거나 빠지는 건이 있을 것으로 봄.
    difference: 설계사의 메모나 상담 원문에서 필수 항목을 채운 기록 초안을 만들고 문장마다 확인된 사실·고객 진술·추정을 나눠 표시함. 설계사는 처음부터 쓰지 않고 확인하고 고침.
    kpi_path:
    - - new-advisor-retention
      - consultation-draft-accuracy
      - 초안의 필수 항목이 원문과 맞을수록 설계사의 수정이 줄어든다
    - - work-efficiency
      - admin-time
      - 직접 입력하던 시간이 초안 검토 시간으로 바뀌어 기록 한 건당 실작업 시간이 준다
    - - new-advisor-retention
      - consultation-draft-time
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - new-advisor-retention
      - advisor-manual-work-time
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 검수 표본에서 필수 항목이 원문과 일치한 초안 비율, 기록 한 건당 설계사의 입력·검토·수정 시간(도입 전 기준선 대비)
    needs:
      data:
      - 상담 메모 또는 원문
      - 접촉 일시·채널
      - 상담 건 연결
      - 상담 기록 표준의 필수 항목
      control:
      - 저장 전 설계사 확인
      - 사실·진술·추정 표시 (PRM-C06)
      - 민감정보 가림 기준
      - 원문 보존과 열람 권한
      habit:
      - 상담 직후 메모나 음성으로 내용을 남김
      - 초안을 읽고 고친 뒤 저장함
    risks:
    - risk: 원문에 없는 내용이 초안에 들어감
      alternative: 문장마다 원문 위치를 잇고 근거가 없는 문장은 초안에서 뺌
    - risk: 설계사가 읽지 않고 저장함
      alternative: 추정으로 표시된 항목과 약속은 항목별 확인을 받음
  judgments:
    class:
      value: 기존 고도화
      basis: 활동 기록 입력은 SFA의 기본 기능이고, 이번에는 원문 해석과 초안 생성이 들어가 입력 방식이 달라짐.
      confidence: 보통
      confidence_note: 양사 SFA의 활동 입력 수준이 확인 전
      changes_if: 지금 상담 기록을 시스템에 남기지 않는다고 확인되면 신규 (Q-record-01)
      impact: 큼
    kpi_path:
      consultation-draft-accuracy:
        value: 근거 있음
        basis: 지표 정의가 이 요건의 산출물을 직접 잼.
        confidence: 높음
        confidence_note: 전략 성과 문서가 상담·활동 기록의 직접 품질 지표로 정함
        changes_if: 필수 항목 정의가 상담 기록 표준과 달라지면 다시 봄
      admin-time:
        value: 근거 있음
        basis: 초안이 직접 입력을 대신하는 경로는 분명하나 검토 시간이 입력 시간보다 짧은지는 측정 전.
        confidence: 보통
        confidence_note: 도입 전 기록 한 건당 시간의 기준선이 없음
        changes_if: 기준선에서 기록 입력 시간이 이미 짧으면 기여 근거 약함
      consultation-draft-time:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      advisor-manual-work-time:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      basis: 기록할 상담 건이 여럿일 수 있다. 방금 통화한 고객이 단서가 된다.
      confidence: 보통
      confidence_note: 기록을 통화 직후 화면에서 시작하는지 확인 전
      changes_if: 통화 화면에서만 시작하면 대상이 하나라 필요 없음으로 둔다.
  questions:
  - id: Q-record-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 지금 상담·활동 기록을 어느 시스템에 어떤 항목으로 남기는지, 필수 항목과 자유 메모의 비중은 어떤지 알려 주세요.
    status: 열림
  - id: Q-record-02
    kind: 논의
    company: 공통
    to: 준법
    text: 상담 원문으로 통화 녹취까지 쓸지 정해 주세요.
    options:
    - 설계사 메모와 음성 메모만
    - 고객 동의를 받은 통화 녹취까지
    recommendation: 설계사 메모와 음성 메모만. 녹취 보유와 분석 동의가 확인 전이라 동의 없이 시작하는 범위부터 연다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 활동 기록 입력에 초안 작성을 더함. 양사 SFA에 활동 입력이 있다는 것은 가설
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 형식 메모와 구어체 원문을 읽어 항목으로 나눠야 해 높음. 추론과 업무 흐름: 사실·진술·추정을 가리고 빠진 항목은 질문으로 돌려줌. 리스크와 안전: 저장 전에 설계사가 확인. 비용과 성과: 기록 건수가 많은데 건당 비용 기준선이
        확인 전이라 높음으로 두지 않음'
      question: 기록 건수와 건당 허용 비용의 기준선이 확인되면 정형 입력 양식만으로 충분한지 견줘 정합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 상담 뒤 메모를 넘기거나 기록을 열 때 초안이 필요함 (4절 첫 행)
      question: 통화 종료 같은 사건에 맞춰 초안을 미리 만들어 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 설계사가 말이나 메모로 상담 내용을 넘기는 장면을 주된 진입으로 봄. 상담 건 화면에서 여는 경우도 있음
      question: 기록 초안을 상담 건 화면에서 여는 것을 주된 진입으로 볼지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 초안은 설계사가 확인하고 고친 뒤에만 상담 건 기록이 됨 (102 설계 2.2절 기록 단계)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객 진술과 민감정보가 담긴 원문을 AI가 처리해 기록으로 남김. 보존 기간과 열람 권한은 확인 전
      question: 상담 원문의 보존 기간, 열람 권한, 민감정보 가림 기준을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: record.promise
  information:
  - consultation-source
  - registered-promise
  - case-context
  uses_outputs:
  - record-draft
  collaboration:
  - - promise-registration-and-overdue
    - primary
  outputs:
  - promise-candidate
  cases:
  - promise-extract
  - vague-deadline
  - duplicate-promise
  version: 1
  performer: agent.record
  handoffs:
  - action
  - appointment
  models:
  - content.consultation-record
  change:
    current: 설계사가 상담 중 약속한 일을 기억하거나 수첩에 적어 두었다가 일정에 따로 등록하는 것으로 봄 (가설). 등록하지 않은 약속은 시스템에 남지 않음.
    difference: 기록 초안을 만들 때 고객과 합의한 후속 약속을 담당·할 일·기한으로 뽑아 원문 근거와 함께 보여 줌. 설계사가 확인한 약속만 일정 관리로 넘어가 한 번 등록됨.
    kpi_path:
    - - follow-up
      - promise-record
      - 추출한 약속의 담당·할 일·기한이 원문과 맞는지를 이 지표가 직접 잰다
    - - advisor-execution
      - follow-up-extraction-miss-rate
      - 원문에 있는 약속을 빠뜨리지 않아야 등록과 이행 확인이 시작된다
    - - follow-up
      - promise-fulfilled
      - 약속이 빠짐없이 등록되면 기한 알림과 이행 확인이 붙어 기한 내 이행이 는다
    - - advisor-execution
      - follow-up-extraction-accuracy
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    measure: 추출 약속의 담당·할 일·기한 일치율, 원문에 있는데 빠뜨린 약속의 비율(표본 검수), 확인된 약속의 일정 등록률
    needs:
      data:
      - 상담 메모 또는 원문
      - 이미 등록된 약속
      - 상담 기록 표준의 약속 추출 기준
      control:
      - 설계사 확인 전에는 일정에 등록하지 않음
      - 약속마다 원문 근거 연결
      - 주간 표본 검수 (PRM-C13)
      habit:
      - 상담 끝에 다음 약속을 고객과 말로 확인함
    risks:
    - risk: 약속이 아닌 말을 약속으로 뽑음
      alternative: 명시적으로 합의한 것만 약속으로 보고 나머지는 확인할 것으로 따로 보임
    - risk: 기한이 모호한데 날짜를 채워 넣음
      alternative: 날짜를 지어내지 않고 설계사에게 기한을 물음
  judgments:
    class:
      value: 기존 고도화
      basis: 후속 일정 등록은 있던 기능이고 원문에서 약속을 찾아 등록 후보로 만드는 방식이 더해짐. 약속을 찾는 일은 사람이 머릿속으로 하던 것이라 신규와의 경계에 있어 낮은 쪽으로 둠.
      confidence: 보통
      confidence_note: 신규와 고도화의 경계가 해석에 기댐
      changes_if: 후속 약속을 시스템에 등록하는 기능이나 관행이 없으면 신규 (Q-record-03)
      impact: 보통
    kpi_path:
      promise-record:
        value: 근거 있음
        basis: 기능별 성과 지표가 이 요건의 추출 결과를 직접 잼.
        confidence: 높음
        confidence_note: 지표 문서가 상담·활동 기록의 기여로 정함
        changes_if: 약속의 정의가 바뀌면 다시 봄 (Q-record-04)
      follow-up-extraction-miss-rate:
        value: 근거 있음
        basis: 누락률의 분자가 이 요건이 빠뜨린 약속임.
        confidence: 높음
        confidence_note: 전략 성과 문서가 에이전트 품질 지표로 정함
        changes_if: 원문을 쓸 수 없어 표본 검수가 안 되면 측정 방법을 다시 정함
      promise-fulfilled:
        value: 근거 있음
        basis: 등록이 이행의 전제라는 경로는 있으나 실제 이행은 설계사의 실행에 달림.
        confidence: 보통
        confidence_note: 등록률과 이행률의 관계를 본 자료가 없음
        changes_if: 등록률이 올라도 이행률이 그대로면 기여 근거 약함
      follow-up-extraction-accuracy:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 1
      - 다음 2
      basis: 약속이 확인되면 일정 등록과 준비가 정해진 다음 단계이고 기한이 걸려 있다.
      confidence: 보통
      confidence_note: 일정 관리가 이미 넘겨받는 연결과 겹치는지 확인이 필요
      changes_if: 약속이 자동으로 일정에 오르면 제안은 준비 항목만 남긴다.
  questions:
  - id: Q-record-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객과 한 후속 약속을 지금 어디에 어떻게 등록하는지, 등록되지 않고 지나가는 약속이 얼마나 된다고 보는지 알려 주세요.
    status: 열림
  - id: Q-record-04
    kind: 확인
    company: 공통
    to: 현업
    text: 약속으로 볼 범위(자료 발송, 재통화, 방문 등)와 약속에 꼭 있어야 하는 항목을 정해 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 후속 일정 등록 앞에 약속 추출과 확인 단계를 더함. 일정 등록 기능이 있다는 것은 가설
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 대화 속 약속을 담당·할 일·기한으로 읽어야 하고 모호한 표현이 많음. 추론과 업무 흐름: 약속과 의향을 가리고 이미 등록된 약속과 대조. 리스크와 안전: 설계사 확인 전에는 등록되지 않음. 비용과 성과: 초안 작성과 같은 처리에 얹혀
        추가 비용이 작을 것으로 보나 확인 전'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 기록 초안과 함께 만들어 같은 자리에서 확인받음 (4절 첫 행)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 상담 기록 초안 작성과 같은 진입을 씀
      question: record.draft의 진입점 질문과 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 추출된 약속은 설계사가 확인하고 고친 것만 일정 관리로 넘어감 (102 설계 2.2절, 협업 요건 promise-registration-and-overdue)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 고객에게 나가는 행동이 아니고 설계사 확인을 거침. 추출 품질은 주간 표본 검수로 봄
      question: 약속 추출을 AI 활용 통제의 근거 기록 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: record.stage-hold
  information:
  - consultation-source
  - case-context
  - stage
  - hold
  - arrived-fact
  collaboration:
  - - resume-on-condition
    - primary
  - - login-resume
    - open-cases
  - - consultation-outcome-feedback
    - primary
  outputs:
  - stage-hold-record
  cases:
  - unconfirmed-reason
  - different-file
  - resume-view
  version: 1
  performer: agent.record
  handoffs:
  - log
  models:
  - content.stall-reasons
  - content.consultation-record
  change:
    current: 영업 단계는 SFA에 코드로 있고 상담이 멈춘 이유는 설계사의 기억이나 자유 메모에 남는 것으로 봄 (가설). 무엇이 확인되면 다시 볼지를 남기는 칸은 없을 것으로 봄.
    difference: 상담이 머무는 이유를 분류된 사유, 출처, 확인 상태(확인된 사실·고객 진술·추정·미확인)와 함께 남기고 다시 볼 조건과 확인 담당을 적음. 재개 조건과 관련된 새 사실이 들어오면 기존 조건과 대조해 충족 여부를 표시함.
    kpi_path:
    - - advisor-execution
      - stalled-consultation-reason
      - 체류 이유와 확인 상태를 올바르게 남긴 비율을 이 지표가 직접 잰다
    - - follow-up
      - journey-record
      - 이유·출처·확인 시점이 맞게 남아야 재개 판단과 접촉 추천의 근거가 된다
    measure: 검수한 체류 상담 가운데 이유·출처·확인 상태가 맞거나 미확인이 올바르게 표시된 비율
    needs:
      data:
      - 상담 체류 사유 분류
      - 재개 조건과 확인 담당
      - 고객 진술 원문
      - 자료 도착과 고객 답변 사건
      control:
      - 추정을 확인 사실로 기록하지 않음 (PRM-C06)
      - 고객이 머무는 이유와 에이전트가 제안한 이유를 따로 기록
      - 체류 상담 표본 검수 (PRM-C13)
      habit:
      - 보류할 때 다시 볼 조건을 함께 남김
    risks:
    - risk: 사유 분류가 현장과 맞지 않아 기타가 쌓임
      alternative: 자유 서술을 함께 받고 분류를 분기마다 고침
    - risk: 요청한 것과 다른 자료가 도착했는데 재개로 처리함
      alternative: 요청 자료의 종류와 버전을 대조하고 다르면 보류를 유지함
  judgments:
    class:
      value: 신규
      basis: 체류 이유를 확인 상태와 재개 조건까지 구조로 남기는 정보는 지금 시스템에 없고 설계사 머릿속에 있던 판단으로 봄.
      confidence: 보통
      confidence_note: SFA의 보류 사유 코드 유무가 확인 전
      changes_if: 보류 사유 코드와 재접촉 조건을 이미 관리하고 있으면 기존 고도화 (Q-record-05)
      impact: 큼
    kpi_path:
      stalled-consultation-reason:
        value: 근거 있음
        basis: 지표 정의가 이 요건의 기록을 직접 잼.
        confidence: 높음
        confidence_note: 전략 성과 문서가 상담·활동 기록의 직접 품질 지표로 정함
        changes_if: 체류 사유 분류가 확정되면 검수 기준을 맞춤
      journey-record:
        value: 근거 있음
        basis: 기능별 성과 지표가 같은 기록의 적정률을 잼.
        confidence: 높음
        confidence_note: 지표 문서가 상담·활동 기록의 기여로 정함
        changes_if: 두 지표가 같은 것을 잰다고 확인되면 하나로 합침
  questions:
  - id: Q-record-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 영업 단계와 보류 사유를 지금 어떤 코드로 관리하는지, 다시 연락할 조건을 남기는지 알려 주세요.
    status: 열림
  - id: Q-record-06
    kind: 논의
    company: 공통
    to: 현업
    text: 상담 체류 사유 분류를 누가 관리할지 정해 주세요.
    options:
    - 영업채널 운영이 표준 분류를 관리
    - 지점마다 사유를 추가
    recommendation: 영업채널 운영이 표준 분류를 관리. 지점마다 다르면 집계와 재개 판단이 맞지 않는다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 체류 사유·재개 조건은 데이터 정의에서 Operational Intelligence로 새로 두는 정보. 기존 보류 코드 유무는 확인 전
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 고객 진술과 메모에서 이유를 읽고 확인 상태를 가려야 함. 추론과 업무 흐름: 새 사실을 기존 재개 조건과 대조해 충족 여부를 가림. 리스크와 안전: 추정은 추정으로 표시하고 설계사가 확인. 비용과 성과: 기준선 확인 전. 로그인 때
        진행 중 상담 제공은 조회'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 기록이 저장되거나 재개 조건과 관련된 사실이 들어올 때 그 건만 처리 (협업 요건 resume-on-condition)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 기록 저장, 자료 도착, 로그인 처리에서 사건이 넘어옴 (협업 요건 resume-on-condition, login-resume)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 체류 이유와 재개 조건은 설계사가 확인한 것만 확정으로 남김. 새 사실의 연결과 대조 결과 표시는 되돌리기 쉬움'
      question: 재개 조건 충족 표시는 자동으로 두고 체류 이유 기록만 설계사 확인으로 둘지 정해 주세요.
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 설계사에게 보이는 업무 기록이고 고객에게 나가지 않음. 고객 진술의 보존 기준은 record.draft와 같음
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 체류 이유와 확인 상태 해석
      mode: LLM 판단
      human: 제안 후 승인
    - step: 새 사실과 재개 조건 대조
      mode: LLM 판단
      human: 자동 실행
    - step: 로그인 때 진행 중·보류 상담 제공
      mode: 일반 애플리케이션
      human: 자동 실행
- id: record.change
  information:
  - consultation-source
  - case-context
  - registered-promise
  - restriction-notice
  - prior-recommendation
  collaboration:
  - - customer-change
    - primary
  - - contact-restriction
    - record-restriction
  outputs:
  - change-record
  cases:
  - change-supersede
  - restriction-cancel
  collaboration_cases:
  - - customer-change
    - friday-to-monday
  - - contact-restriction
    - withdraw-after-approval
  version: 1
  performer:
  - agent.record
  - app.sfa
  handoffs:
  - action
  - log
  models:
  - content.consultation-record
  change:
    current: 고객이 날짜나 요청을 바꾸면 설계사가 일정과 메모를 각각 고치고 준비물이나 가입설계안에 미치는 영향은 스스로 챙기는 것으로 봄 (가설).
    difference: 바뀐 사실을 변경 전후·이유·출처와 함께 같은 상담 건에 남기고 영향을 받는 업무(일정, 접촉 제안, 준비, 고객별 자료, 가입설계안)를 표시해 맡은 기능으로 넘김. 연락 제한으로 제안이나 약속이 취소되면 취소 사유와 근거를 상담 건에 남김.
    kpi_path:
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 고객과 합의한 변경이 시점·사유와 함께 남아야 이행률의 기한이 맞게 잡히고 무효가 된 일정이 실행되지 않는다
    measure: 변경 건 가운데 변경 전후와 출처가 남은 비율, 변경 뒤에도 무효가 된 일정·자료가 실행 대상으로 남은 건수
    needs:
      data:
      - 변경 전 약속과 요청
      - 바뀐 사실의 출처와 확인 시점
      - 연락 제한 적용 사실
      control:
      - 확정되지 않은 변경을 확정으로 기록하지 않음
      - 연락 제한 사유는 공통 연락 통제가 확인한 것만 기록
      habit:
      - 고객이 바꾼 내용을 바로 메모나 말로 남김
    risks:
    - risk: 모호한 표현을 확정 변경으로 기록함
      alternative: 확정 여부를 설계사에게 묻고 확인 전에는 기존 약속을 유지함
    - risk: 영향을 받는 업무를 빠뜨림
      alternative: 변경 종류별 영향 업무 점검표를 쓰고 설계사가 더하게 함
  judgments:
    class:
      value: 기존 고도화
      basis: 일정이나 요청의 수정 이력은 있던 기능이고 메모에서 바뀐 사실을 읽어 영향받는 업무를 가려 넘기는 부분이 더해짐.
      confidence: 보통
      confidence_note: 지금 수정 이력을 남기는지가 확인 전
      changes_if: 변경을 덮어쓰고 이력을 남기지 않으면 신규에 가까움 (Q-record-07)
      impact: 보통
    kpi_path:
      follow-up-promise-fulfillment:
        value: 근거 있음
        basis: 지표 쪽 기여 내용과 같음. 다만 이 요건은 측정의 정확성과 무효 일정 차단에 기여하고 이행 자체는 설계사 실행에 달림.
        confidence: 보통
        confidence_note: 변경 기록이 이행률을 얼마나 움직이는지 본 자료가 없음
        changes_if: 변경 건수가 적다고 확인되면 기여 근거 약함
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      - 의도 3
      basis: 바꿀 약속이나 고객이 여럿일 수 있고 변경은 되돌리기 번거롭다.
      confidence: 보통
      confidence_note: 동명이인이 얼마나 흔한지 확인 전
      changes_if: 고객 화면 안에서만 고친다면 필요 없음으로 둔다.
  questions:
  - id: Q-record-07
    kind: 확인
    company: 회사별
    to: 현업
    text: 약속이나 고객 요청이 바뀔 때 지금 수정 이력을 남기는지 덮어쓰는지 알려 주세요.
    status: 열림
  - id: Q-record-08
    kind: 확인
    company: 공통
    to: 준법
    text: 동의 철회로 취소된 건의 사유를 상담 건에 어디까지 적어도 되는지(철회 사실, 철회한 목적·채널) 확인해 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 변경 이력 기록에 영향 업무 표시와 취소 사유 연결을 더함
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 자유 메모에서 날짜·채널·자료·보장 조건의 변경을 읽어야 함. 추론과 업무 흐름: 바뀐 것에 따라 넘길 기능이 달라짐. 리스크와 안전: 확정 여부는 설계사가 확인. 비용과 성과: 기준선 확인 전. 변경 전후 저장과 연락 제한 취소 사유
        기록은 정해진 항목이라 일반 애플리케이션'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: '협업 요건 customer-change와 contact-restriction: 변경이나 제한이 확인되면 그 건을 바로 처리'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 고객 변경은 설계사의 메모나 말로 들어오는 것을 주된 경로로 봄. 연락 제한은 공통 연락 통제에서 서비스로 들어옴
      question: 고객이 직접 바꾼 내용이 다른 시스템에서 넘어오는 경로가 있는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 변경의 확정 여부와 영향 업무는 설계사가 확인. 연락 제한에 따른 취소 사유 기록은 사실 그대로 남기므로 자동'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 동의 철회와 채널 제한의 사유를 상담 건에 남기는 일이 개인정보 처리 기준과 닿음
      question: Q-record-08과 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    split:
    - step: 바뀐 사실 해석과 영향 업무 표시
      mode: LLM 판단
      human: 제안 후 승인
    - step: 변경 전후·출처 저장과 연락 제한 취소 사유 기록
      mode: 일반 애플리케이션
      human: 자동 실행
- id: record.outcome
  information:
  - prior-recommendation
  - advisor-decision
  - contact-log
  - case-context
  uses_outputs:
  - record-draft
  collaboration:
  - - advisor-decision-and-execution
    - record-decision
  - - consultation-outcome-feedback
    - primary
  outputs:
  - outcome-record
  cases:
  - accepted-not-executed
  - prompt-correction
  - outcome-distinction
  version: 1
  performer:
  - app.sfa
  - agent.record
  handoffs:
  - action
  - promptFeedback
  - adjust
  - log
  - reaction
  models:
  - content.consultation-record
  - content.judgment-review
  change:
    current: 활동 기록에는 한 일과 결과 코드만 남고 왜 그 연락을 했는지, 제안을 받았는지와 따랐는지는 남지 않는 것으로 봄 (가설).
    difference: 제안 이유, 설계사의 수락·수정·보류와 사유, 실제로 한 일, 고객 반응, 후속 약속을 구분해 같은 상담 건에 잇고 제안 시점·이유에 대한 설계사의 피드백을 접촉 추천으로 돌려줌. 수락, 실제 실행, 고객 반응은 각각 확인 여부를 표시함.
    kpi_path:
    - - channel-productivity
      - recommendation-to-consultation
      - 추천과 실제 상담 시작이 짝지어져야 이 비율을 재고 다음 추천 조건을 고친다
    - - advisor-execution
      - proactive-reason-fit
      - 설계사의 피드백과 실제 결과가 제안 이유 검수의 근거가 된다
    - - qualified-conversations
      - lead-consultation
      - 연락 결과와 상담 시작 여부가 배정 가망고객의 상담 건에 남아야 이 비율의 분자를 센다.
    measure: 추천 건 가운데 설계사 결정과 실행 결과가 이어진 비율, 수락·실행·반응의 확인 여부가 각각 표시된 비율
    needs:
      data:
      - 추천·판단 기록
      - 설계사 결정과 사유
      - 실제 접촉 기록
      - 고객 반응
      control:
      - 수락 여부와 수락률을 평가에 쓰지 않음 (PRM-C01, PRM-C02)
      - 관리자에게 건별 수락 여부를 보이지 않음 (PRM-C01)
      - 집계는 권한 범위 안에서만 씀
      habit:
      - 제안을 보류하거나 고칠 때 이유를 한 줄 남김
    risks:
    - risk: 수락 기록이 감시로 받아들여져 형식적으로 수락함
      alternative: 건별 수락 여부는 본인 화면과 접촉 추천 조정에만 쓰고 관리자 화면과 평가에 넣지 않음
    - risk: 한 접촉이 여러 제안에 걸려 잘못 이어짐
      alternative: 상담 건·목적·시점으로 연결 근거를 남기고 불명확하면 미연결로 둠
    kpi_role: measurement-evidence
  judgments:
    class:
      value: 신규
      basis: 추천 이유와 실제 결과를 짝지은 기록은 없던 정보 (102 설계 4.1절의 접촉 추천 예시와 같은 판단).
      confidence: 보통
      confidence_note: 활동 기록 자체는 있었을 것
      changes_if: 캠페인 가망고객의 처리 결과를 제안과 짝지어 남기는 기능이 이미 있으면 기존 고도화
      impact: 큼
    kpi_path:
      recommendation-to-consultation:
        value: 근거 있음
        basis: 지표 쪽에 이 기능의 기여가 '연락 결과와 실제 상담 시작 여부 기록'으로 적혀 있음. 비율을 올리는 경로가 아니라 측정 근거를 대는 경로임.
        confidence: 보통
        confidence_note: 측정 근거 제공이라 지표 변화에 대한 기여는 간접
        changes_if: 접촉 기록이 추천과 이어지지 않는 비율이 높으면 측정 자체를 다시 설계
      proactive-reason-fit:
        value: 근거 있음
        basis: 접촉 추천 명세가 설계사 피드백을 제안 이유 검수의 근거로 씀. 지표 문서에는 이 기능의 기여가 아직 없음.
        confidence: 보통
        confidence_note: 설계사가 피드백을 얼마나 남길지 모름
        changes_if: 피드백 입력률이 낮으면 기여 근거 약함
      lead-consultation:
        value: 근거 있음
        basis: 명세가 이 기능의 기여를 '연락 결과와 상담 시작 여부 기록'으로 적고, 지표의 분자가 그 기록이다.
        confidence: 보통
        confidence_note: 상담 시작으로 세는 기준이 현업 확인 전
        changes_if: 상담 시작을 다른 시스템의 접촉 이력으로 세기로 하면 뺀다
  questions:
  - id: Q-record-09
    kind: 논의
    company: 공통
    to: 준법
    text: 설계사의 수락·수정·보류 기록을 누가 볼지 정해 주세요.
    options:
    - 본인과 기능 운영 검수자만
    - 지점장까지
    recommendation: 본인과 기능 운영 검수자만. 건별 수락 여부를 관리자가 보면 지휘·감독으로 보일 위험이 있습니다(102 설계 2.5절).
    status: 열림
  - id: Q-record-10
    kind: 확인
    company: 공통
    to: 현업
    text: 고객 반응을 어떤 구분으로 남길지(응답, 거절, 보류, 무응답 등) 정해 주세요.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 설계사 결정·실행 결과 기록은 데이터 정의에서 Operational Intelligence로 새로 두는 정보
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 판단 이력과 설계사 선택을 정해진 항목으로 잇는 일이라 해석 부담이 낮음. 추론과 업무 흐름: 고정 경로. 리스크와 안전: 기록은 사실 그대로 남겨야 해 생성형 처리를 피함. 비용과 성과: 저장과 연결이라 저렴. 메모에서 고객 반응을
        읽는 부분만 상담 기록 초안을 씀'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 높음
      basis: '협업 요건 advisor-decision-and-execution: 설계사의 선택이나 실제 행동이 확인되면 기록'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 설계사가 제안이 보이는 화면에서 수락·수정·보류를 고름. 실제 접촉 결과는 기록 저장에서 넘어옴
      question: 수락·수정·보류를 대화 창구에서도 받는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 설계사의 선택을 그대로 저장하고 판단을 바꾸지 않음. 고객 반응의 초안은 record.draft에서 설계사가 확인'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 설계사 행동 기록의 이용 범위가 위촉 계약과 닿음. 열람 범위는 확인 전
      question: Q-record-09와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공식 원장 기록
      basis: 설계사의 결정과 실행 결과는 상담 건 기록에 남고 여러 기능이 함께 읽는다.
- id: record.practice
  information:
  - agreed-task
  - consultation-source
  - contact-log
  collaboration:
  - - coaching-and-capability-change
    - manager-meeting
  - - coaching-and-capability-change
    - observed-practice
  outputs:
  - practice-record
  cases:
  - meeting-task
  - practice-unobserved
  version: 1
  performer:
  - app.sfa
  - agent.record
  handoffs:
  - meeting
  - feedback
  - log
  - applied
  change:
    current: 지점장 면담에서 합의한 과제는 지점장의 메모나 별도 양식에 남고 실제 상담에서 실천했는지는 다음 면담에서 말로 확인하는 것으로 봄 (가설).
    difference: 관리자가 면담에서 설계사와 합의한 과제를 남기면 설계사 본인의 기록에 잇고 이후 상담 기록에서 그 행동을 실천했는지와 관찰 조건을 설계사 확인을 거쳐 남김. 실천 근거는 설계사 진단·평가가 코칭 전후를 견줄 때 씀.
    kpi_path:
    - - skill-growth
      - skill-transfer
      - 실천 여부가 상담 기록에 남아야 적용률의 분자를 센다
    - - advisor-capability
      - new-advisor-coaching-application
      - 과제와 실천 기록이 이어져야 과제 실천율을 잰다
    - - advisor-capability
      - coaching-behavior-application
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 합의 과제 가운데 실천 여부가 확인된 비율, 실천 기록에 관찰 조건이 남은 비율
    needs:
      data:
      - 면담 합의 과제
      - 연습한 행동과 적용 조건
      - 상담 기록
      control:
      - 설계사가 동의한 과제만 남김
      - 실천 기록을 평가·위촉·수수료에 잇지 않음 (PRM-C03)
      - 관리자는 과제 진행만 보고 건별 상담 내용은 권한 범위에서만 봄
      habit:
      - 관리자가 면담 뒤 합의 과제를 남김
      - 설계사가 상담 뒤 실천 여부를 표시함
    risks:
    - risk: 실천 표시가 자기 보고라 부풀려짐
      alternative: 설계사 표시와 상담 원문에서 관찰된 근거를 구분해 남기고 표본을 코치가 확인함
    - risk: 면담 과제 기록이 지시로 받아들여짐
      alternative: 합의한 과제만 남기고 설계사가 고치거나 받지 않을 길을 둠
  judgments:
    class:
      value: 신규
      basis: 면담 합의 과제를 상담 기록과 이어 실천 여부를 남기는 정보는 지금 시스템에 없는 것으로 봄. 관리자 연결은 102 설계의 후보.
      confidence: 낮음
      confidence_note: 면담 기록 방식과 관리자 연결이 모두 확인 전
      changes_if: 면담 기록 시스템이 이미 있으면 기존 고도화 (Q-record-11)
      impact: 보통
    kpi_path:
      skill-transfer:
        value: 근거 있음
        basis: 기능별 성과 지표에 이 기능의 기여가 '행동이 실제 상담에서 쓰였는지 확인할 근거 제공'으로 적혀 있음.
        confidence: 보통
        confidence_note: 자기 보고와 관찰 편향을 가를 방법이 확인 전
        changes_if: 상담 원문을 쓸 수 없으면 자기 보고만 남아 근거가 약해짐
      new-advisor-coaching-application:
        value: 근거 있음
        basis: 전략 성과 문서에 이 기능의 기여가 '실천을 확인할 수 있는 기록을 남김'으로 적혀 있음.
        confidence: 보통
        confidence_note: 측정 근거 제공이라 간접
        changes_if: 과제와 상담을 이을 기준이 정해지지 않으면 측정이 안 됨
      coaching-behavior-application:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-record-11
    kind: 확인
    company: 회사별
    to: 현업
    text: 지점장 면담을 지금 어디에 어떻게 남기는지, 면담 주기는 어떤지 알려 주세요.
    status: 열림
  - id: Q-record-12
    kind: 논의
    company: 공통
    to: 현업
    text: 면담 합의 과제를 누가 남길지 정해 주세요.
    options:
    - 관리자가 남기고 설계사가 확인
    - 설계사가 남기고 관리자가 확인
    recommendation: 관리자가 남기고 설계사가 확인. 관리자의 개입이 기록으로 남고 설계사의 동의가 드러난다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 관리자에게서 면담 합의 과제를 받는 연결은 102 설계의 후보이고 기존 면담 기록 방식은 확인 전
      question: Q-record-11의 답에 따라 기존 시스템 개선으로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 낮음
      basis: '적합성 평가. 데이터와 맥락: 과제 저장과 연결은 정형. 추론과 업무 흐름: 고정 경로. 상담 기록에서 실천 근거를 찾는 부분만 맥락 해석이 필요. 리스크와 안전: 실천 표시는 설계사가 확인. 비용과 성과: 면담 건수가 적어 비용은 작을 것으로 보나 효과 기준선이
        없음'
      question: 상담 원문에서 실천 근거를 찾는 일을 둘지, 설계사의 표시만 받을지 정해 주세요.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 면담 과제가 남거나 과제와 관련된 상담 기록이 저장될 때 그 건만 처리
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 낮음
      basis: 관리자가 면담 뒤 화면에서 과제를 남기는 것으로 봄. 관리자 화면의 범위는 확인 전
      question: 관리자가 과제를 남기는 곳이 지점 역량 분석의 화면인지 별도 화면인지 정해 주세요.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 과제는 설계사가 동의해야 남고 실천 표시는 설계사가 확인. 개인 역량 정보라 본인 확인을 거침'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 설계사 개인의 과제와 실천 기록. 통제 기준 control.advisor-profile의 평가·위촉·수수료 사용 금지와 맞춰야 함
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 면담 합의 과제 저장과 설계사 기록 연결
      mode: 일반 애플리케이션
    - step: 상담 기록에서 실천 근거 찾기
      mode: LLM 판단
information:
  consultation-source:
  - activity
  contact-log:
  - activity
  case-context:
  - case
  registered-promise:
  - activity
  stage:
  - journey-stage
  hold:
  - journey-hold
  arrived-fact:
  - activity
  restriction-notice:
  - consent
  prior-recommendation:
  - recommendation-record
  advisor-decision:
  - execution-outcome
  agreed-task:
  - branch-agenda
outputs:
  record-draft:
  - activity
  promise-candidate:
  - activity
  stage-hold-record:
  - journey-hold
  change-record:
  - case
  outcome-record:
  - execution-outcome
  practice-record:
  - coach
information_change:
  consultation-source:
    current: 설계사의 자유 메모가 활동 기록에 남는 것으로 봄 (가설). 통화 녹취의 보유와 이용 범위는 확인 전.
    difference: 메모·음성 메모·원문을 초안과 약속 추출의 근거로 쓰고 문장 단위로 잇는다.
  contact-log:
    current: 접촉 일시·채널·결과 코드는 SFA 활동 기록에 있는 것으로 봄 (가설).
  case-context:
    current: 고객별 활동 이력은 있으나 상담 건 단위로 목적·요청 자료·준비 상태를 묶은 정보는 없는 것으로 봄 (가설).
    difference: 접촉·약속·변경·결과를 상담 건 하나에 잇는다.
  registered-promise:
    current: 설계사가 일정에 직접 등록한 약속만 있는 것으로 봄 (가설).
    difference: 추출하고 확인한 약속이 원문 근거와 함께 남는다.
  stage:
    current: 영업 단계 코드는 SFA에 있는 것으로 봄 (가설).
    difference: 단계가 바뀐 시점과 계기를 접촉 이력에 잇는다.
  hold:
    current: 체류 이유는 자유 메모나 설계사의 기억에 있는 것으로 봄 (가설).
    difference: 분류된 사유·출처·확인 상태·재개 조건·확인 담당으로 남긴다.
  arrived-fact:
    current: 자료 도착이나 고객 답변은 접수 기록이나 메신저에 흩어져 있는 것으로 봄 (가설).
    difference: 재개 조건과 대조할 사건으로 상담 건에 잇는다.
  restriction-notice:
    current: 동의 철회와 채널 제한은 동의 관리 원천에 있는 것으로 봄 (가설).
  prior-recommendation:
    current: 없음. 접촉 추천이 새로 만드는 정보.
    difference: 제안 이유와 당시 근거를 결과와 짝짓는 데 쓴다.
  advisor-decision:
    current: 없음. 제안에 대한 수락·수정·보류를 남기는 곳이 없는 것으로 봄 (가설).
    difference: 결정과 사유, 실제 실행, 고객 반응을 구분해 남긴다.
  agreed-task:
    current: 지점장의 메모나 별도 면담 양식에 있는 것으로 봄 (가설).
    difference: 설계사가 동의한 과제를 본인 기록과 이후 상담에 잇는다.
judgments:
  information:
    consultation-source:
      value: 기존 고도화
      basis: 메모는 있던 정보이고 원문을 근거로 잇는 쓰임이 더해짐.
      confidence: 보통
      confidence_note: 녹취 이용 범위가 확인 전
      changes_if: 녹취까지 쓰기로 하면 신규 정보가 더해짐 (Q-record-02)
    contact-log:
      value: 기존 유지
      basis: 접촉 일시·채널·결과는 SFA 활동 기록의 기본 항목.
      confidence: 보통
      confidence_note: 양사 항목 구성이 확인 전
      changes_if: 결과 코드가 없으면 기존 고도화 (Q-record-01)
    case-context:
      value: 기존 고도화
      basis: 고객별 이력은 있고 상담 건 단위로 묶는 구조가 더해짐.
      confidence: 보통
      confidence_note: 영업 기회 단위 관리 여부가 확인 전
      changes_if: 영업 기회 단위로 이미 묶고 있으면 기존 유지
    registered-promise:
      value: 기존 고도화
      basis: 일정에 등록된 약속은 있던 정보이고 원문 근거와 확인 상태가 더해짐.
      confidence: 보통
      confidence_note: 약속 등록 관행이 확인 전
      changes_if: 약속을 등록하지 않고 있으면 신규 (Q-record-03)
    stage:
      value: 기존 고도화
      basis: 단계 코드는 있던 정보이고 전환 시점과 계기의 연결이 더해짐.
      confidence: 보통
      confidence_note: 단계 정의가 양사에서 같은지 모름
      changes_if: 단계 이력을 이미 남기면 기존 유지 (Q-record-05)
    hold:
      value: 신규
      basis: 확인 상태와 재개 조건까지 가진 체류 사유는 시스템에 없던 정보로 봄.
      confidence: 보통
      confidence_note: 보류 사유 코드 유무가 확인 전
      changes_if: 보류 사유 코드가 있으면 기존 고도화 (Q-record-05)
    arrived-fact:
      value: 기존 고도화
      basis: 자료 접수와 고객 답변은 있던 사건이고 상담 건의 재개 조건과 잇는 쓰임이 더해짐.
      confidence: 낮음
      confidence_note: 이 사건들이 시스템에 남는지 모름
      changes_if: 시스템에 남지 않으면 신규
    restriction-notice:
      value: 기존 유지
      basis: 동의와 연락 제한은 회사가 이미 관리하는 원천.
      confidence: 보통
      confidence_note: 목적·채널별 관리 여부는 접촉 추천 명세의 확인 대상
      changes_if: 동의를 목적·채널별로 나누지 않으면 기존 고도화
    prior-recommendation:
      value: 신규
      basis: 추천하거나 기다린 이유의 기록은 Project W에서 새로 생김.
      confidence: 높음
      confidence_note: 데이터 정의가 Operational Intelligence로 새로 둠
      changes_if: 없음
    advisor-decision:
      value: 신규
      basis: 제안에 대한 설계사 결정과 실행 결과의 짝은 없던 정보.
      confidence: 보통
      confidence_note: 캠페인 가망고객 처리 결과를 남기는 기능이 있을 가능성
      changes_if: 가망고객 처리 결과 기록이 있으면 기존 고도화
    agreed-task:
      value: 신규
      basis: 면담 합의 과제를 설계사 기록에 잇는 정보는 없는 것으로 봄.
      confidence: 낮음
      confidence_note: 면담 기록 방식이 확인 전
      changes_if: 면담 기록 시스템이 있으면 기존 고도화 (Q-record-11)
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 녹취, 메모, 대화 같은 비정형 원문에서 사실, 약속, 체류 이유를 뽑는다 (요건 draft, promise, stage-hold).
      추론과 업무 흐름: 원문 수신, 초안, 설계사 확인, 저장의 순서가 정해져 있다 (4절).
      리스크와 안전: 설계사가 확인한 것만 기록으로 남는다. 상담 건 기록은 여러 기능이 함께 쓰는 기록이다 (요건 outcome).
      비용과 성과: 추출과 분류는 LLM이 맡고 저장과 연결은 앱 기능이 맡는다.
    confidence: 보통
    confidence_note: 녹취를 어디까지 받는지 모름
    changes_if: 기록할 것을 스스로 찾아 여러 기능에 나눠 넘기는 판단이 늘면 에이전트로 본다.
    impact: 큼
    decided: null
    decided_reason: null
correction:
- wrong: 기록 초안의 내용이나 사실·진술·추정 구분
  who: 담당 설계사
  how: 저장 전에 고친다. 저장 뒤에는 정정 이력을 남기고 고친다.
- wrong: 추출된 약속의 담당·할 일·기한 또는 빠진 약속
  who: 담당 설계사와 영업활동 기록 운영
  how: 설계사가 확인 단계에서 고치거나 더한다. 운영 담당이 주간 표본을 원문과 대조해 누락과 오류의 원인과 수정 담당을 남긴다.
- wrong: 추정이 확인 사실로 남은 체류 이유
  who: 담당 설계사와 영업활동 기록 운영
  how: 설계사가 확인 상태를 고친다. 체류 상담 표본 검수에서 발견하면 분류 기준이나 초안 작성 기준을 고친다.
- wrong: 제안과 결과의 잘못된 연결
  who: 담당 설계사와 영업채널 추천 운영
  how: 설계사가 연결을 끊거나 고친다. 운영 담당이 판단 표본 검수표로 확인한다.
cases:
- fact-statement-estimate
- missing-field
- promise-extract
- vague-deadline
- duplicate-promise
- unconfirmed-reason
- different-file
- resume-view
- change-supersede
- restriction-cancel
- accepted-not-executed
- prompt-correction
- outcome-distinction
- meeting-task
- practice-unobserved
```

#revision 설계안 조정·비교 기능 명세 (업무 그룹: 설계 시뮬레이션·조정)

```yaml
okf_version: '0.3'
type: Functional Specification
id: revision
title: 설계안 조정·비교 기능 명세
status: draft
version: 5
updated: '2026-11-17'
work_group: design-simulation
principles:
- shared-consultation-record
- decision-reasons-and-outcomes
permissions:
- PRM-P040
- PRM-P041
- PRM-P119
- PRM-A033
- PRM-A216
- PRM-A217
- PRM-A218
- PRM-A219
- PRM-A220
- PRM-A221
- PRM-A222
- PRM-A223
- PRM-A224
- PRM-A225
- PRM-A238
- PRM-A242
requirements:
- id: revision.baseline
  information:
  - baseline-version
  - change-request
  collaboration:
  - - advisor-request-routing
    - revise-design
  outputs:
  - change-scope
  cases:
  - conflicting-base
  version: 1
  performer:
  - app.design-system
  - rule.design-version
  handoffs:
  - ready
  change:
    current: 가입설계 시스템이 저장된 설계안을 번호와 저장 시각으로 관리하고 설계사가 고칠 안을 골라 여는 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 저장된 설계안을 골라 여는 일은 가입설계 시스템의 기본 기능.
      confidence: 보통
      confidence_note: 버전 관리 수준 확인 전
      changes_if: 저장본에 버전과 기준 상품 버전이 남지 않으면 버전 식별이 기존 고도화 (Q-revision-01)
      impact: 보통
  questions:
  - id: Q-revision-01
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계 시스템이 설계안을 버전으로 관리하는지, 다른 수정이 진행 중일 때 충돌을 알려 주는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 저장된 설계안을 골라 여는 일은 가입설계 시스템의 기본 기능.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: revision.apply
  information:
  - change-request
  - rechecked-conditions
  - kept-coverage
  - uw-response
  uses_outputs:
  - change-scope
  collaboration:
  - - revise-design-and-materials
    - primary
  - - customer-change
    - coverage-change
  - - underwriting-response
    - design-impact
  outputs:
  - revised-design
  cases:
  - budget-cut-keep-core
  - conditional-uw
  version: 1
  performer: agent.revision
  handoffs:
  - change
  - underwrite
  change:
    current: 고객이 보험료를 낮추거나 보장을 바꿔 달라고 하면 설계사가 가입설계 화면에서 가입금액, 특약, 납입 기간을 하나씩 바꿔 가며 다시 산출하는 것으로 봄 (가설). 선심사 회신 조건도 설계사가 읽고 손으로 반영함.
    difference: 변경 요청과 선심사 회신 조건을 어떤 담보·가입금액·납입 조건의 조정으로 옮길지 후보를 내고, 고객이 지키려는 보장을 건드리지 않는 조정부터 제안함. 조정마다 고객 요청의 어느 부분을 반영했는지 남김.
    kpi_path:
    - - channel-productivity
      - design-change-review
      - 조정 후보가 바로 나와 수정 요청부터 설계사가 수정안을 처음 검토하기까지의 시간이 준다.
    measure: 수정 요청 기록 시각부터 설계사가 수정안을 처음 검토한 시각까지의 중앙값, 설계사가 조정 후보를 다시 고친 비율.
    needs:
      data:
      - 기준 설계안 버전
      - 고객 변경 요청과 유지하려는 보장
      - 선심사 회신 조건
      control:
      - 확정되지 않은 변경 요청으로 수정안을 만들지 않음
      - 기존안을 덮어쓰지 않고 새 버전으로 둠
      habit:
      - 고객의 변경 요청과 지키려는 보장을 상담 건에 남김
    risks:
    - risk: 보험료를 맞추려고 고객에게 중요한 보장을 줄임
      alternative: 유지할 보장을 먼저 확인하고 줄인 보장은 비교에서 따로 표시함
    - risk: 선심사 회신 조건을 잘못 읽어 반영함
      alternative: 회신 원문을 함께 보여 주고 조건 반영은 설계사가 확인함
  judgments:
    class:
      value: 기존 고도화
      basis: 재산출은 가입설계 시스템에 있던 일이고, 요청을 조정 후보로 옮기는 여러 단계의 판단이 더해짐.
      confidence: 보통
      confidence_note: 지금 수정 작업의 단계 수 확인 전
      changes_if: 가입설계 시스템에 목표 보험료 역산 같은 자동 조정이 있으면 차이가 줄어듦 (Q-revision-02)
      impact: 큼
    kpi_path:
      design-change-review:
        value: 근거 있음
        basis: 지표가 이 요건이 줄이려는 구간을 그대로 잼.
        confidence: 보통
        confidence_note: 지금의 소요 시간 기준선 없음
        changes_if: 수정 요청 시각이 기록되지 않으면 측정 불가
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      - 의도 3
      basis: 한 고객에게 가입설계안이 여럿일 수 있고 추정으로 바꾸면 안 된다 (가상 장면 1).
      confidence: 보통
      confidence_note: 가상 장면에 기댄 가설
      changes_if: 가입설계안 화면 안에서만 변경을 받는다면 필요 없음으로 둔다.
  questions:
  - id: Q-revision-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 수정 요청 한 건에 설계사가 가입설계 화면에서 보통 몇 번 다시 산출하는지, 목표 보험료에 맞춰 자동으로 조정하는 기능이 있는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 가입설계 시스템의 재산출 앞에 조정 후보 제안을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 자유 문장의 변경 요청과 회신 조건을 읽음. 추론과 업무 흐름: 예산, 유지할 보장, 가입 조건을 함께 맞추는 여러 단계. 리스크와 안전: 수정안은 규칙 검증을 거치고 설계사가 검토. 비용과 성과: 손으로 하는 반복 재산출을 줄임'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 수정 요청을 확정할 때 (협업 요건 revise-design-and-materials)
      question: 선심사 회신이 도착할 때 수정안 후보를 미리 만들어 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: '''보험료를 낮춰 다시 비교해 줘'' 같은 요청이 계기 (협업 요건 advisor-request-routing)'
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 수정안은 후보이고 설계사가 검토해 고객에게 낼 안을 정함 (과제 설명)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 낮음
      basis: 보장을 줄이는 조정은 설명의무(줄어든 보장과 불이익 안내)와 이어짐. 변액보험 등은 적합성 원칙도 해당
      question: 보장 축소 제안에 대한 준법 기준이 있는지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: revision.verify
  information:
  - premium-check
  uses_outputs:
  - revised-design
  collaboration: []
  outputs:
  - review-status
  cases:
  - limit-breach
  version: 1
  performer:
  - app.premium-system
  - rule.product-rules
  handoffs:
  - premium
  change:
    current: 수정안의 보험료와 담보 조합의 허용 여부는 양사 상품·보험료 시스템이 계산하고 판정함 (가설). 이번에도 그 결과를 그대로 받아 쓰고 에이전트는 계산하지 않음.
  judgments:
    class:
      value: 기존 유지
      basis: 고정된 산식과 확정된 규칙이고 방식이 달라지지 않음.
      confidence: 보통
      confidence_note: 보험료 산출 시스템의 연계 방식은 고객사 확인 전
      changes_if: 없음. 호출 방식과 응답 시간만 확인 (Q-revision-03)
      impact: 작음
  questions:
  - id: Q-revision-03
    kind: 확인
    company: 회사별
    to: IT
    text: 수정안마다 보험료와 규칙 검증을 바로 받는 연계가 가능한지, 검증에 쓴 상품·보험료 기준 버전을 함께 받는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 고정된 산식과 확정된 규칙이고 방식이 달라지지 않음.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 수정안의 보험료와 상품 규칙도 양사 상품·보험료 시스템이 판정한다.
- id: revision.compare
  information:
  - baseline-version
  - premium-check
  - change-request
  uses_outputs:
  - revised-design
  collaboration:
  - - revise-design-and-materials
    - primary
  - - customer-change
    - coverage-change
  outputs:
  - comparison
  - change-basis
  - review-status
  cases:
  - same-basis-compare
  - not-reviewable
  version: 1
  performer:
  - app.design-compare
  - agent.revision
  handoffs:
  - compare
  - designStatus
  change:
    current: 두 설계안의 차이는 설계사가 가입설계서를 나란히 놓고 직접 찾거나 시스템의 비교 출력물을 쓰는 것으로 봄 (가설). 왜 바뀌었는지는 설계사가 말로 설명함.
    difference: 같은 상품 버전과 공식 산출 결과를 기준으로 보장·보험료·유지 조건의 차이를 내고, 차이마다 고객 요청이나 선심사 조건 가운데 무엇 때문인지 변경 근거를 붙임. 수정안이 검토 가능한지와 남은 확인 항목을 접촉 준비 가이드에도 알림.
    kpi_path:
    - - quote
      - quote-revision
      - 검증된 값끼리 계산해 차이를 내므로 비교안의 차이 표시가 정확한 비율이 오른다.
    - - channel-productivity
      - design-change-review
      - 비교와 근거가 수정안과 함께 나와 설계사가 수정안을 검토하기 시작하는 시점이 앞당겨진다.
    measure: 검수 비교안 가운데 보장·보험료·유지 조건의 차이가 공식 산출 결과와 일치한 비율, 변경 근거가 고객 요청과 맞게 연결된 비율.
    needs:
      data:
      - 기존안과 수정안의 검증된 값과 기준 버전
      - 고객 변경 요청
      - 선심사 회신 조건
      control:
      - 기준 버전이 다른 두 안은 차이를 내기 전에 표시함
      - 검증 전 수정안은 검토 가능으로 두지 않음
      habit:
      - 고객에게 비교를 보여 주기 전에 변경 근거를 읽고 고침
    risks:
    - risk: 줄어든 보장이 비교에서 눈에 띄지 않음
      alternative: 줄거나 빠진 보장과 새로 생긴 제외 조건을 맨 위에 따로 보여 줌
    - risk: 변경 근거가 실제 요청과 다르게 적힘
      alternative: 근거마다 요청 기록의 출처를 붙이고 설계사가 고치게 함
  judgments:
    class:
      value: 기존 고도화
      basis: 설계안 비교 출력은 있던 기능이고, 차이마다 변경 근거를 붙이고 준비 상태를 다른 기능에 알리는 부분이 더해짐.
      confidence: 보통
      confidence_note: 양사 비교 출력물의 유무 확인 전
      changes_if: 비교 기능이 아예 없으면 차이 계산도 새로 만드는 범위가 됨 (Q-revision-04)
      impact: 보통
    kpi_path:
      quote-revision:
        value: 근거 있음
        basis: 지표가 이 요건의 산출물인 비교안을 직접 검수함.
        confidence: 보통
        confidence_note: 검수 기준 확인 전
        changes_if: 비교안을 검수할 기준 버전을 받을 수 없으면 측정 불가
      design-change-review:
        value: 근거 있음
        basis: 지표가 재는 구간의 마지막 단계.
        confidence: 낮음
        confidence_note: 비교 작성이 전체 시간에서 차지하는 비중을 모름
        changes_if: 비교 구간이 짧다고 확인되면 기여 근거 약함
    front_door:
      value: 필요 없음
      criteria:
      - 다음 1
      basis: 비교 뒤에 설명으로 갈지 확정으로 갈지는 설계사 재량이고 해당 기준이 하나뿐이다.
      confidence: 보통
      confidence_note: 흐름의 중간이라는 기준 하나만 해당
      changes_if: 비교 뒤에 멈추는 건이 많다고 확인되면 제안을 둔다.
  questions:
  - id: Q-revision-04
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계 시스템에 두 설계안을 비교하는 화면이나 출력물이 있는지, 어떤 항목을 비교하는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 비교 출력에 변경 근거와 준비 상태 알림을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '데이터와 맥락: 차이는 검증된 정형 값의 비교. 추론과 업무 흐름: 계산 경로가 고정이고 변경 근거 글만 맥락 해석이 필요. 리스크와 안전: 수치를 생성하면 틀릴 위험이 커서 계산으로 둠. 비용과 성과: 계산이 싸고 빠름'
      question: 변경 근거를 글로 정리하는 단계를 에이전트에 맡길지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 수정안 검증이 끝나면 바로 비교를 냄 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 설계사가 두 안을 나란히 검토
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 차이 계산은 자동이고 변경 근거와 고객 전달 여부는 설계사가 확인'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 비교는 고객 설명의 원천이 됨
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 보장·보험료·유지 조건 차이 계산
      mode: 일반 애플리케이션
    - step: 변경 근거 정리
      mode: LLM 판단
information:
  baseline-version:
  - quote
  change-request:
  - case
  rechecked-conditions:
  - quote
  kept-coverage:
  - coverage
  premium-check:
  - quote
  uw-response:
  - uw
outputs:
  change-scope:
  - quote
  revised-design:
  - quote
  comparison:
  - quote
  change-basis:
  - recommendation-record
  review-status:
  - quote
information_change:
  baseline-version:
    current: 저장된 설계안은 가입설계 시스템에 번호와 저장 시각으로 있음 (가설).
  change-request:
    current: 고객의 변경 요청은 통화나 메모로 오고 설계사가 기억해 반영함 (가설).
    difference: 상담·활동 기록과 접촉 준비 가이드가 요청한 수정과 확인할 항목을 상담 건에 연결해 넘김.
  rechecked-conditions:
    current: 조건이 바뀌면 가입설계 화면의 전체 검증을 다시 받음 (가설).
    difference: 가입설계 입력·가입 조건 확인이 다시 확인한 항목과 판정을 넘김.
  kept-coverage:
    current: 담보 구성과 한도는 상품 원장에 있고, 고객이 지키려는 보장은 설계사가 기억함 (가설).
    difference: 유지할 보장을 변경 요청과 함께 받음.
  premium-check:
    current: 보험료와 규칙 검증 결과는 양사 상품·보험료 시스템이 냄 (가설).
  uw-response:
    current: 선심사 회신은 선심사 시스템 화면에서 설계사가 읽음 (가설).
    difference: 선심사 요청·결과 정리가 회신 조건과 추가 요청을 건에 연결해 넘김.
judgments:
  information:
    baseline-version:
      value: 기존 유지
      basis: 가입설계 시스템의 저장본.
      confidence: 보통
      confidence_note: 버전과 기준 상품 버전이 함께 남는지 확인 전
      changes_if: 기준 버전이 남지 않으면 버전 정보가 더해짐
    change-request:
      value: 기존 고도화
      basis: 활동 기록은 있던 정보이고 변경 요청을 상담 건과 설계안 버전에 묶는 부분이 더해짐.
      confidence: 낮음
      confidence_note: 양사 활동 기록의 구조 확인 전
      changes_if: 변경 요청을 이미 건별로 남기면 기존 유지
    rechecked-conditions:
      value: 기존 고도화
      basis: 검증 결과는 있던 정보이고 바뀐 항목만 추린 재확인 결과가 더해짐.
      confidence: 보통
      confidence_note: 입력 확인 명세의 가설을 따름
      changes_if: 입력 재확인이 기존 유지로 정해지면 함께 기존 유지
    kept-coverage:
      value: 기존 고도화
      basis: 담보 정보는 있던 것이고 고객이 지키려는 보장의 표시가 더해짐.
      confidence: 낮음
      confidence_note: 유지할 보장을 묻는 관행 확인 전
      changes_if: 설계사가 유지할 보장을 따로 확인하지 않으면 확인 질문이 필요
    premium-check:
      value: 기존 유지
      basis: 승인된 시스템의 결과.
      confidence: 높음
      confidence_note: 과제 설명이 기존 시스템의 일로 정함
      changes_if: 없음
    uw-response:
      value: 기존 고도화
      basis: 회신은 있던 정보이고 설계안 버전에 연결된 조건 항목이 더해짐.
      confidence: 낮음
      confidence_note: 회신 형식 확인 전
      changes_if: 회신이 정형 항목으로 오면 연결만으로 충분
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 기준 설계안 버전과 고객의 변경 요청을 쓴다 (요건 baseline, apply).
      추론과 업무 흐름: 버전 확인, 수정안 반영, 검증, 비교의 순서가 정해져 있다 (4절).
      리스크와 안전: 변경 요청이 확정된 뒤에만 수정안을 만들고 검증은 양사 시스템이 한다 (요건 apply, verify).
      비용과 성과: 요청을 조정으로 옮기는 단계만 LLM이 맡는다.
    confidence: 낮음
    confidence_note: 검증에서 걸렸을 때 조정을 스스로 다시 고르는지 명세가 가르지 않음
    changes_if: 검증 결과를 보고 조정을 여러 번 다시 고르면 에이전트로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 요청과 다른 조정
  who: 담당 설계사
  how: 수정안을 고치거나 버리고 요청을 다시 확인한다. 기존안은 그대로 남는다.
- wrong: 비교의 차이나 변경 근거가 틀림
  who: 담당 설계사와 기능 운영 담당
  how: 설계사가 그 자리에서 근거를 고친다. 수치 차이가 공식 산출 결과와 다르면 운영 담당이 계산 기준을 고친다.
- wrong: 기준 버전이 잘못 잡힘
  who: 담당 설계사
  how: 충돌 표시에서 최신 기준 버전을 골라 다시 비교한다.
cases:
- conflicting-base
- budget-cut-keep-core
- conditional-uw
- limit-breach
- same-basis-compare
- not-reviewable
questions:
- id: Q-revision-05
  kind: 확인
  company: 공통
  to: IT
  text: 설계안 조정·비교에서 수정안이 상품 규칙 검증에 걸렸을 때 조정을 스스로 다시 고르게 할지, 걸린 사유를 설계사에게 보이고 멈출지 정해야 합니다.
  status: 열림
```

#sales 영업 현황·목표 모니터링 기능 명세 (업무 그룹: 영업 현황 모니터링)

```yaml
okf_version: '0.3'
type: Functional Specification
id: sales
title: 영업 현황·목표 모니터링 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: sales-monitoring
principles:
- work-prioritization
- decision-reasons-and-outcomes
permissions:
- PRM-C01
- PRM-C02
- PRM-C03
- PRM-C13
- PRM-P022
- PRM-P023
- PRM-P024
- PRM-P049
- PRM-P052
- PRM-P053
- PRM-P054
- PRM-P055
- PRM-P056
- PRM-P106
- PRM-P107
- PRM-A013
- PRM-A081
- PRM-A082
- PRM-A083
- PRM-A084
- PRM-A085
- PRM-A086
- PRM-A087
- PRM-A088
- PRM-A089
- PRM-A090
- PRM-A091
- PRM-A092
- PRM-A143
- PRM-A152
- PRM-D034
- PRM-D038
requirements:
- id: sales.view
  information:
  - activity-summary
  - contract-result
  - execution-summary
  - org-goal
  - metric-definition
  collaboration:
  - - consultation-outcome-feedback
    - sales-aggregation
  outputs:
  - status-view
  cases:
  - aggregation-scope
  version: 1
  performer: app.sales-dashboard
  handoffs:
  - view
  - branch
  - ga
  change:
    current: 본사·지점·설계사 단위의 활동량과 실적, 목표 대비 달성률을 보는 실적 조회 화면이나 대시보드가 있는 것으로 봄 (가설). 약속 이행과 제안 실행 결과의 집계는 없을 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 정의된 지표를 기간·조직별로 집계해 보이는 대시보드는 있던 기능. 조회 방식은 그대로이고 집계할 지표에 약속 이행과 실행 결과가 더해짐.
      confidence: 보통
      confidence_note: 양사 실적 조회 화면의 단위와 갱신 주기가 확인 전
      changes_if: 설계사 본인이 볼 실적·진도 화면이 없으면 기존 고도화 (Q-sales-01)
      impact: 보통
  questions:
  - id: Q-sales-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 활동·실적 현황을 지금 어느 화면에서 누가 어떤 단위(본사, 지점, 설계사 본인)로 보는지, 갱신 주기는 어떤지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: '대시보드는 있던 기능이고 집계할 지표에 약속 이행과 실행 결과가 더해져 기능을 넓힘(106 결정 4). 이전 근거(기준 정보 변경로 매겼을 때): 조회 기능은 그대로 두고 집계할 지표 정의에 약속 이행과 제안 실행 결과를 더함 (연결 view, 협업 요건 consultation-outcome-feedback)'
      question: 새 집계 항목을 기존 현황 화면에 더할지 Project W 화면에 따로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 정형 집계. 추론과 업무 흐름: 승인된 산식과 집계군의 고정 계산. 리스크와 안전: 같은 정의에 같은 숫자가 나와야 함. 비용과 성과: 저렴'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 현황은 정해진 주기로 갱신된 집계를 보는 것으로 봄. 주기는 확인 전
      question: Q-sales-01의 갱신 주기와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 설계사와 관리자가 현황 화면을 엶. 지점 역량 분석과 GA 제휴 운영 지원은 같은 집계를 서비스로 받음
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 집계는 판단 근거이고 무엇을 할지는 설계사와 관리자가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 조직·개인 실적의 조회 권한은 기존 권한 기준을 따르는 것으로 봄
      question: null
      decided: null
      decided_reason: null
- id: sales.ask
  information:
  - activity-summary
  - contract-result
  - org-goal
  - metric-definition
  - observation-condition
  collaboration: []
  outputs:
  - answer
  cases:
  - definition-match
  - aggregation-scope
  - stale-data
  version: 1
  performer:
  - agent.sales
  - app.sales-dashboard
  handoffs:
  - view
  change:
    current: 설계사나 관리자가 실적 조회 화면에서 조건을 골라 찾거나 지점 담당자에게 묻는 것으로 봄 (가설).
    difference: 말로 물으면 승인된 지표 정의와 기간으로 집계한 값을 정의·기준일·집계 범위와 함께 답함. 정의에 없는 지표나 권한 밖 범위는 답하지 않고 이유를 알림. 숫자는 집계 결과에서만 가져오고 문장만 만듦.
    kpi_path:
    - - work-efficiency
      - lookup-accuracy
      - 답한 금액·지표·기준일이 승인된 원천과 맞는지를 이 지표가 직접 잰다
    - - work-efficiency
      - admin-time
      - 화면을 찾거나 담당자에게 묻던 시간이 줄어 조회 한 건당 작업 시간이 준다
    measure: 검수 답변 가운데 금액·지표·기준일이 승인된 원천과 일치한 비율, 조회 한 건당 설계사 작업 시간
    needs:
      data:
      - 승인된 지표 정의와 집계 결과
      - 기준일과 데이터 수신 상태
      - 조회 권한 범위
      control:
      - 답변에 지표 정의·기준일·범위 표시
      - 권한 밖 조직과 개인의 실적 차단
      - 답변 표본 검수 (PRM-C13)
      habit:
      - 화면을 찾는 대신 물어봄
    risks:
    - risk: 질문의 지표가 승인된 정의와 달라 다른 숫자를 답함
      alternative: 어느 정의로 답했는지 보이고 여러 정의에 걸리면 되물음
    - risk: 숫자를 만들어 내 틀림
      alternative: 숫자는 집계 결과에서만 가져오고 집계에 없으면 답하지 않음
  judgments:
    class:
      value: 기존 고도화
      basis: 실적 조회는 있던 기능이고 자연어 질문을 지표 정의에 맞춰 해석해 답하는 방식이 더해짐.
      confidence: 보통
      confidence_note: 지금 조회 화면으로 충분한지 모름
      changes_if: 조회 화면만으로 충분해 문의가 드물면 기존 유지 (Q-sales-02)
      impact: 작음
    kpi_path:
      lookup-accuracy:
        value: 근거 있음
        basis: 기능별 성과 지표에 이 기능의 기여가 '정의된 지표와 기간의 실적을 조회'로 적혀 있음.
        confidence: 높음
        confidence_note: 지표 문서가 실적 답변을 따로 집계하도록 정함
        changes_if: 없음
      admin-time:
        value: 근거 있음
        basis: 지표 문서에 기여가 적혀 있으나 실적 조회에 쓰는 시간이 얼마인지는 측정 전.
        confidence: 낮음
        confidence_note: 조회 빈도와 시간의 기준선이 없음
        changes_if: 조회에 쓰는 시간이 작으면 기여 근거 약함 (Q-sales-02)
    front_door:
      value: 둘 다
      criteria:
      - 의도 1
      - 다음 2
      - 다음 4
      basis: 실적 질문은 수당이나 심사 건으로 갈릴 수 있고, 답한 뒤 월말이나 마감이 걸려 있으면 다음 제안이 이득이다 (가상 장면 4).
      confidence: 보통
      confidence_note: 가상 장면에 기댄 가설
      changes_if: 설계사가 답 뒤의 제안을 대부분 넘기면 다음 행동 제안을 뺀다.
  questions:
  - id: Q-sales-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사와 지점장이 실적을 찾거나 묻는 빈도와 시간, 주로 묻는 질문을 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 실적 조회에 대화로 묻는 길을 더함
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 질문의 지표·기간·범위를 승인된 정의에 맞춰 읽어야 함. 추론과 업무 흐름: 정의가 여럿이면 되묻고 권한 밖이면 거절. 리스크와 안전: 숫자는 집계 결과만 쓰고 정의와 기준일을 표시. 비용과 성과: 문의 빈도가 확인 전이라 높음으로 두지
        않음. 집계와 권한 확인은 일반 애플리케이션'
      question: 문의 빈도가 낮으면 화면 검색으로 충분한지 견줘 정합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 묻는 즉시 답이 필요한 요청
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 말로 묻는 요건. 답에서 현황 화면으로 넘어가는 길을 둠
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 답은 조회 결과이고 무엇을 할지는 묻는 사람이 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 조회 권한은 현황 조회와 같은 기준을 따름
      question: 다른 설계사나 다른 지점의 실적을 묻는 질문의 허용 범위를 확인해야 합니다.
      decided: null
      decided_reason: null
    split:
    - step: 질문 해석과 지표 정의 맞추기·답변 문장
      mode: LLM 판단
    - step: 집계 조회와 권한 확인
      mode: 일반 애플리케이션
- id: sales.goal-plan
  information:
  - advisor-goal
  - conversion-history
  - earnings-summary
  - org-goal
  - activity-summary
  collaboration:
  - - work-priority-and-timing
    - goal-progress
  outputs:
  - goal-plan
  - progress-gap
  cases:
  - goal-backcast
  - advisor-edits-goal
  - thin-history
  - branch-goal-reference
  - midperiod-shortfall
  version: 1
  performer:
  - app.sales-goal
  - agent.sales
  handoffs:
  - goal
  - goalSetting
  - view
  models:
  - model.daily-priority
  change:
    current: 회사나 지점이 설계사에게 기간 실적 목표를 주고 필요한 활동량은 지점장이 조회나 면담에서 말로 정하거나 설계사가 경험으로 가늠하는 것으로 봄 (가설). 역산 표를 엑셀로 쓰는 지점이 있을 것으로 봄.
    difference: 설계사가 본인의 기간 목표(수입 또는 계약)를 넣으면 본인의 과거 전환율로 필요한 상담과 접촉 수를 거꾸로 풀어 보이고 설계사가 확인하고 고침. 기간 중에는 진도와 부족한 활동 구간을 접촉 추천에 넘겨 '오늘 할 일'의 근거 가운데 하나로 쓰게 함. 관리자가 정한
      지점 목표와 지원 우선순위는 참고값으로 함께 보임.
    kpi_path:
    - - channel-productivity
      - contracts-per-active-advisor
      - 목표가 필요한 활동량으로 풀리고 부족한 구간이 오늘 할 일에 반영돼 활동 설계사 한 사람의 성립 계약이 는다
    measure: 목표를 세운 설계사 비율, 역산한 활동 목표와 실제 활동의 차이, 목표를 세운 집단과 세우지 않은 집단의 1인당 성립 계약(경력과 고객군을 맞춰 견줌)
    needs:
      data:
      - 설계사 본인의 단계별 전환 이력
      - 본인의 건당 평균 수입
      - 지점 목표와 지원 우선순위
      - 기간 중 활동·실적 집계
      control:
      - 목표는 설계사 본인이 확인하고 고침
      - 역산 결과와 달성 여부를 평가·위촉·수수료에 잇지 않음 (PRM-C03)
      - 관리자는 본인이 공유한 목표와 지점 집계만 봄
      - 수수료를 추천 순위에 넣지 않음 (PRM-C04)
      habit:
      - 기간 초에 본인 목표를 세우고 주마다 진도를 봄
    risks:
    - risk: 역산한 활동량이 할당으로 받아들여져 지휘·감독으로 보임
      alternative: 본인이 세우고 고치는 목표로만 두고 미달에 불이익을 잇지 않음. 고객사 법무 확인을 거침
    - risk: 활동량을 채우려고 필요 없는 접촉이 늚
      alternative: 접촉 추천은 고객 필요와 약속을 먼저 보고 목표는 순서를 보완하는 근거로만 씀
    - risk: 이력이 얕은 설계사는 전환율이 불안정함
      alternative: 비슷한 경력 집단의 범위를 참고값으로 보이고 참고값임을 표시함
  judgments:
    class:
      value: 신규
      basis: 목표를 활동으로 거꾸로 푸는 일은 지점장과 설계사가 머릿속이나 엑셀로 하던 판단이고 시스템 기능으로는 없는 것으로 봄.
      confidence: 보통
      confidence_note: 고객사의 목표 부여 방식과 활동 관리 기능이 확인 전
      changes_if: SFA에 목표 대비 활동량 관리가 이미 있으면 기존 고도화 (Q-sales-03)
      impact: 큼
    kpi_path:
      contracts-per-active-advisor:
        value: 근거 있음
        basis: 역산은 흔한 영업 관리 방식이고 102 설계가 이 지표를 닿을 후보로 듦. 설계사가 목표를 자기 것으로 받아들이는지와 활동이 계약으로 이어지는지는 확인 전.
        confidence: 낮음
        confidence_note: 접촉 추천과 설계사 실행을 거치는 간접 경로
        changes_if: 목표를 회사가 일방으로 주고 있으면 본인이 확인하고 고친다는 전제부터 다시 봄 (Q-sales-03)
  questions:
  - id: Q-sales-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계사의 목표를 지금 누가 어떻게 정하는지(회사·지점이 부여, 본인이 설정), 활동 목표를 따로 관리하는지 알려 주세요.
    status: 열림
  - id: Q-sales-04
    kind: 논의
    company: 공통
    to: 현업
    text: 설계사의 목표를 무엇으로 받을지 정해 주세요.
    options:
    - 계약 건수와 보험료 목표만 받음
    - 수입 목표도 받아 본인의 건당 평균으로 환산함
    recommendation: 수입 목표도 받아 본인의 건당 평균으로 환산함. 설계사가 따를 이유가 수입에 있고 상품별 수수료율은 쓰지 않아 추천 순위와 분리된다.
    status: 열림
  - id: Q-sales-05
    kind: 논의
    company: 공통
    to: 준법
    text: 설계사 개인의 활동 목표를 관리자가 어디까지 볼지 정해 주세요.
    options:
    - 본인이 공유하기로 한 목표만 봄
    - 관리자가 모두 봄
    recommendation: 본인이 공유하기로 한 목표만 봄. 활동 목표를 관리자가 내리고 점검하면 위촉 계약의 지휘·감독으로 보일 위험이 있습니다(102 설계 2.5절).
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 관리자를 위한 기능을 새로 만들지 않고 이 기능의 요건으로 목표 세우기와 역산을 넣기로 함 (102 설계 P-06, Ben 승인). 기존 활동 목표 관리 유무는 확인 전
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 본인의 전환 이력이라는 정형 수치. 추론과 업무 흐름: 목표를 전환율로 나누는 고정 산식. 리스크와 안전: 같은 입력에 같은 결과가 나와야 설계사가 믿고 고침. 비용과 성과: 저렴. 이력이 얕을 때 참고 범위를 고르고 말로 설명하는 부분만
        맥락 해석이 필요'
      question: 이력이 얕은 설계사의 참고값 고르기와 설명을 에이전트로 둘지, 정해진 집단 기준으로 충분한지 정해 주세요.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 설계사가 목표를 세우거나 고칠 때 바로 역산 결과가 필요함. 기간 중 진도는 집계 갱신 주기를 따름
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 목표와 역산 결과를 숫자로 보고 고치는 일이라 화면을 주된 진입으로 봄
      question: 대화로 목표를 세우게 할지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 역산 결과는 초안이고 설계사 본인이 확인하고 고친 값만 목표가 됨 (Ben 승인 방향, 102 설계 2.2절 목표 단계)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 활동 목표가 위촉 계약의 지휘·감독으로 보일 위험이 있음. 법적 근거는 원본에 없고 고객사 법무 확인 전 (102 설계 2.5절)
      question: Q-sales-05와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    split:
    - step: 본인 전환율로 활동 목표 역산과 진도 계산
      mode: 일반 애플리케이션
    - step: 이력이 얕을 때 참고 범위 고르기와 설명
      mode: LLM 판단
- id: sales.anomaly
  information:
  - activity-summary
  - contract-result
  - execution-summary
  - org-goal
  - metric-definition
  - observation-condition
  collaboration:
  - - sales-anomaly-response
    - primary
  outputs:
  - anomaly-brief
  cases:
  - delayed-feed
  - branch-promise-drop
  collaboration_cases:
  - - sales-anomaly-response
    - head-office-branch
  - - sales-anomaly-response
    - delayed-feed
  version: 1
  performer:
  - rule.sales-anomaly
  - app.sales-dashboard
  handoffs:
  - view
  - branch
  - ga
  models:
  - model.branch-view
  change:
    current: 실적 대시보드가 목표 미달이나 전월 대비 하락을 색이나 알림으로 표시하고 원인과 데이터 문제는 담당자가 따로 찾는 것으로 봄 (가설).
    difference: 운영 검토 기준을 벗어난 변화가 보이면 데이터 누락과 기준 변동부터 확인하고 어느 채널·조직·지표에서 변했는지와 근거를 정리해 지점 역량 분석이나 GA 제휴 운영 지원으로 넘김. 지점 구성의 차이를 보정한 비교 기준을 씀. 조치 여부와 담당은 운영 담당자가 정함.
    kpi_path:
    - - advisor-execution
      - overdue-promise-resolution-time
      - 지점의 약속 이행 하락이 드러나 지점 조치로 이어지면 기한 초과 약속의 해결이 빨라진다
    - - channel-productivity
      - contracts-per-active-advisor
      - 진도 하락을 일찍 드러내 지점 지원으로 이으면 1인당 성립 계약의 하락을 줄인다
    - - advisor-execution
      - follow-up-promise-fulfillment
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 이상 징후 가운데 데이터 문제로 판명된 비율, 넘긴 건 가운데 조치 여부와 담당이 정해진 비율, 조치 뒤 해당 지표의 변화
    needs:
      data:
      - 조직별 활동·실적·약속 이행 집계
      - 데이터 수신 상태
      - 지표 기준 변경 이력
      - 지점 구성 정보
      control:
      - 데이터 확인 전에는 실적 악화로 확정하지 않음
      - 넘긴 건의 조치 여부·담당·기한 기록
      - 운영 검토 기준의 승인과 변경 이력
      habit:
      - 운영 담당자가 넘겨받은 건의 조치 여부를 남김
    risks:
    - risk: 데이터 지연을 실적 악화로 알림
      alternative: 수신 상태와 기준 변동을 먼저 확인하고 확인 전에는 데이터 확인 중으로 표시함
    - risk: 구성이 다른 지점을 그대로 견줘 틀린 지점을 지목함
      alternative: 지점 비교 기준으로 보정하고 보정이 안 되면 지점 안의 변화만 봄
    - risk: 드러내기만 하고 조치가 없음
      alternative: 조치가 기록되지 않은 건을 운영 담당자에게 다시 보임
  judgments:
    class:
      value: 기존 고도화
      basis: 기준 이탈 표시는 대시보드에 있던 기능이고 데이터 문제를 먼저 가리고 근거를 붙여 맡을 기능으로 넘기는 부분이 더해짐.
      confidence: 보통
      confidence_note: 지금 이상 징후 알림의 수준이 확인 전
      changes_if: 이상 징후를 사람이 보고서로만 찾고 있으면 신규에 가까움 (Q-sales-06)
      impact: 보통
    kpi_path:
      overdue-promise-resolution-time:
        value: 근거 있음
        basis: 협업 요건의 검증 사례가 지점의 약속 이행 하락을 드러내 운영 검토로 잇는 장면임. 지표가 움직이는지는 조치에 달림.
        confidence: 낮음
        confidence_note: 드러낸 뒤 조치로 이어진 기록이 아직 없음
        changes_if: 조치 기록을 남길 수 없으면 기여 근거 약함
      contracts-per-active-advisor:
        value: 기여 근거 약함
        basis: 드러내는 것만으로 계약이 느는 경로를 설명하기 어렵고 지점 지원과 설계사 실행을 여러 번 거침.
        confidence: 보통
        confidence_note: 102 설계도 조치에 달린 간접 경로로 봄
        changes_if: 조치 뒤 같은 지점의 지표 변화를 견줄 자료가 쌓이면 다시 봄
      follow-up-promise-fulfillment:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
  questions:
  - id: Q-sales-06
    kind: 확인
    company: 회사별
    to: 현업
    text: 실적과 활동의 이상 징후를 지금 누가 어떤 기준으로 알아차리고 누구에게 넘기는지 알려 주세요.
    status: 열림
  - id: Q-sales-07
    kind: 논의
    company: 공통
    to: 현업
    text: 얼마나 벗어나면 이상 징후로 볼지의 기준을 누가 정할지 정해 주세요.
    options:
    - 영업채널 운영이 지표별 기준을 정함
    - 지점장이 지점별로 정함
    recommendation: 영업채널 운영이 지표별 기준을 정함. 지점마다 다르면 지점 비교가 성립하지 않는다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 기준 이탈 표시에 데이터 확인과 근거 정리, 넘김과 조치 기록을 더함
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 정형 집계와 수신 상태. 추론과 업무 흐름: 승인된 기준의 이탈 여부와 데이터 누락·기준 변동이라는 정해진 조건. 리스크와 안전: 같은 기준에 같은 판정이 나와야 지점 비교가 성립. 비용과 성과: 저렴. 원인 분석은 지점 역량 분석이
        맡음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 정기 배치
      confidence: 보통
      basis: 집계가 갱신될 때마다 기준 이탈을 봄. 갱신 주기는 확인 전
      question: Q-sales-01의 갱신 주기와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 집계 갱신에서 시작해 지점 역량 분석과 GA 제휴 운영 지원으로 넘김 (협업 요건 sales-anomaly-response)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 높음
      basis: '리스크와 안전: 조치 여부와 담당·기한은 운영 담당자가 확정함 (협업 요건 sales-anomaly-response의 action-owner)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 조직 단위 운영 지표. 설계사 개인 단위의 이상 징후를 누구에게 보일지는 정하지 않음
      question: 설계사 개인 단위의 변화도 이상 징후로 다룰지, 다룬다면 본인에게만 보일지 정해 주세요.
      decided: null
      decided_reason: null
    split:
    - step: 기준 이탈 감지와 데이터 수신·기준 변동 확인
      mode: 규칙
    - step: 변화가 난 채널·조직·지표와 근거 정리
      mode: 일반 애플리케이션
- id: sales.review
  information:
  - advisor-goal
  - activity-summary
  - contract-result
  - execution-summary
  - campaign-result
  - org-goal
  uses_outputs:
  - goal-plan
  - progress-gap
  collaboration:
  - - campaign-performance-feedback
    - sales-view
  - - work-priority-and-timing
    - goal-progress
  - - consultation-outcome-feedback
    - sales-aggregation
  outputs:
  - period-review
  cases:
  - campaign-contribution
  - unattributed-result
  - next-goal-draft
  version: 1
  performer:
  - app.sales-dashboard
  - agent.sales
  handoffs:
  - campaignView
  - goalSetting
  - goal
  - view
  models:
  - model.daily-priority
  - model.branch-view
  change:
    current: 마감 뒤 달성률을 실적 화면에서 보고 다음 목표는 지점 조회나 면담에서 정하는 것으로 봄 (가설). 캠페인 성과는 마케팅 쪽 보고서에 따로 있을 것으로 봄.
    difference: 기간이 끝나면 목표 대비 실제, 단계별 전환, 약속 이행, 캠페인별 반응·전환을 한 장으로 묶고 어느 활동 구간에서 모자랐는지를 근거와 함께 보임. 다음 기간 목표의 초안을 내고 설계사가 확인하고 고침. 지점 단위 묶음은 관리자가 지점 목표와 지원 우선순위를 정할
      때 씀.
    kpi_path:
    - - channel-productivity
      - contracts-per-active-advisor
      - 모자란 구간을 보고 다음 목표와 활동을 고치면 다음 기간의 1인당 성립 계약이 는다
    measure: 기간 점검을 연 설계사 비율, 다음 목표 초안을 고친 비율, 캠페인 귀속이 확인된 실적의 비율
    needs:
      data:
      - 기간 목표와 실제
      - 단계별 전환
      - 약속 이행 집계
      - 캠페인별 반응·전환
      - 지점 목표
      control:
      - 캠페인 귀속은 캠페인 성과 분석과 후속 제안의 기준을 따름
      - 개인 점검은 본인에게만 보임
      - 지점 묶음은 구성 차이를 보정함
      habit:
      - 기간 끝에 점검을 보고 다음 목표를 고침
    risks:
    - risk: 캠페인 실적과 본인 활동 실적이 겹쳐 두 번 세어짐
      alternative: 귀속 기준을 캠페인 성과 분석과 후속 제안 한 곳에서 받고 귀속이 불명확한 실적은 따로 표시함
    - risk: 다음 목표 초안이 회사가 내리는 목표로 받아들여짐
      alternative: 초안임을 표시하고 설계사가 고친 값만 목표로 남김
  judgments:
    class:
      value: 기존 고도화
      basis: 마감 실적 보고는 있던 기능이고 구간별 부족, 캠페인 성과, 다음 목표 초안을 한 장으로 잇는 부분이 더해짐.
      confidence: 낮음
      confidence_note: 캠페인 성과를 받는 연결이 102 설계의 후보이고 마감 점검 관행이 확인 전
      changes_if: 마감 점검을 시스템 없이 면담으로만 하고 있으면 신규 (Q-sales-08)
      impact: 보통
    kpi_path:
      contracts-per-active-advisor:
        value: 기여 근거 약함
        basis: 점검을 본 뒤 목표와 활동을 실제로 고치는지에 달린 경로이고 이를 지원하는 자료가 없음.
        confidence: 보통
        confidence_note: 목표 세우기 요건보다 한 단계 더 먼 간접 경로
        changes_if: 점검을 본 집단의 다음 기간 활동 변화를 견줄 자료가 쌓이면 다시 봄
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 2
      - 다음 4
      basis: 월말 마감이 걸려 있고 진도가 모자랄 때는 연락 대상 보기가 이득이다.
      confidence: 낮음
      confidence_note: 설계사가 이 제안을 압박으로 느낄 수 있음
      changes_if: 설계사가 기간 점검 뒤의 제안을 원하지 않으면 뺀다.
  questions:
  - id: Q-sales-08
    kind: 확인
    company: 회사별
    to: 현업
    text: 마감 뒤 실적 점검과 다음 목표 설정을 지금 어떤 주기와 자리(지점 조회, 면담)에서 하는지 알려 주세요.
    status: 열림
  - id: Q-sales-09
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 접촉에서 나온 실적을 설계사 실적 화면에서 구분해 보는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 낮음
      basis: 마감 실적 보고에 구간별 부족, 캠페인 성과, 다음 목표 초안을 더함. 마감 점검의 현재 방식은 확인 전
      question: Q-sales-08의 답에 따라 새 기능 추가로 바뀝니다.
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 낮음
      basis: '적합성 평가. 데이터와 맥락: 정형 집계. 추론과 업무 흐름: 목표 대비 구간별 차이 계산과 역산 재사용은 고정 경로. 리스크와 안전: 숫자가 현황 조회와 같아야 함. 비용과 성과: 저렴. 모자란 구간을 글로 풀어 주는 부분의 효과는 확인 전'
      question: 모자란 구간의 설명을 에이전트가 글로 쓰게 할지, 수치와 정해진 문구로 충분한지 정해 주세요.
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: 기간 마감이라는 조건이 충족되면 점검을 만듦
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 보통
      basis: 설계사와 관리자가 점검 화면을 엶
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 다음 목표 초안은 설계사가 확인하고 고쳐야 목표가 됨. 지점 지원 우선순위는 관리자가 정함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 목표 세우기와 같은 이유. 개인 점검의 열람 범위가 위촉 계약과 닿음
      question: Q-sales-05와 함께 정하면 됩니다.
      decided: null
      decided_reason: null
information:
  activity-summary:
  - activity
  contract-result:
  - policy
  execution-summary:
  - execution-outcome
  org-goal:
  - org
  metric-definition:
  - kpi-definition
  observation-condition:
  - kpi-observation
  advisor-goal:
  - advisor-goal
  conversion-history:
  - activity
  earnings-summary:
  - commission
  campaign-result:
  - campaign
outputs:
  status-view:
  - kpi-observation
  answer:
  - kpi-observation
  goal-plan:
  - advisor-goal
  - advisor
  progress-gap:
  - kpi-observation
  anomaly-brief:
  - kpi-observation
  period-review:
  - kpi-observation
information_change:
  activity-summary:
    current: 접촉과 상담 건수 같은 활동량 집계는 실적 화면에 있는 것으로 봄 (가설).
  contract-result:
    current: 계약 성립 실적은 계약 원장과 실적 화면에 있는 것으로 봄 (가설).
  execution-summary:
    current: 없음. 약속 이행과 제안 실행 결과를 집계하지 않는 것으로 봄 (가설).
    difference: 상담 건 기록에서 확인된 실행과 약속 이행을 받아 집계한다.
  org-goal:
    current: 채널·지점별 실적 목표는 있는 것으로 봄 (가설).
    difference: 관리자가 정한 지원 우선순위가 더해진다.
  metric-definition:
    current: 실적 지표의 산식은 화면이나 보고서마다 정해져 있는 것으로 봄 (가설).
    difference: 승인된 정의 한 곳을 조회와 답변이 함께 쓴다.
  observation-condition:
    current: 데이터 수신 지연과 기준 변경은 담당자가 따로 아는 것으로 봄 (가설).
    difference: 집계마다 기준일과 수신 상태와 기준 변경 이력을 함께 본다.
  advisor-goal:
    current: 회사나 지점이 준 실적 목표가 있고 활동 목표는 말이나 엑셀에 있는 것으로 봄 (가설).
    difference: 설계사 본인이 확인하고 고친 기간 목표와 역산한 활동 목표를 남긴다.
  conversion-history:
    current: 접촉에서 계약까지의 단계별 전환율을 설계사 개인 단위로 보지 않는 것으로 봄 (가설).
    difference: 본인의 단계별 전환 이력을 역산에 쓴다.
  earnings-summary:
    current: 지급 내역은 정산 원장에 있는 것으로 봄 (가설).
    difference: 수입 목표를 받는 경우에만 본인의 건당 평균을 환산에 쓴다.
  campaign-result:
    current: 캠페인 반응과 실적은 마케팅 쪽 보고서에 있는 것으로 봄 (가설).
    difference: 캠페인별 반응과 전환을 설계사와 지점의 기간 점검에 잇는다.
judgments:
  information:
    activity-summary:
      value: 기존 유지
      basis: 활동량 집계는 실적 화면의 기본 항목.
      confidence: 보통
      confidence_note: 양사의 활동 입력률을 모름
      changes_if: 활동 입력이 드물어 집계가 비면 상담·활동 기록의 결과에 기대게 됨 (Q-sales-01)
    contract-result:
      value: 기존 유지
      basis: 계약 성립 실적은 원장에 있는 공식 정보.
      confidence: 높음
      confidence_note: 계약 원장은 보험사의 기본 시스템
      changes_if: 없음
    execution-summary:
      value: 신규
      basis: 약속 이행과 제안 실행 결과의 집계는 Project W에서 새로 생기는 기록에서 나옴.
      confidence: 보통
      confidence_note: 약속 이행을 이미 집계하는지 확인 전
      changes_if: 약속 이행률을 이미 보고 있으면 기존 고도화
    org-goal:
      value: 기존 고도화
      basis: 조직 목표는 있던 정보이고 지원 우선순위가 더해짐.
      confidence: 낮음
      confidence_note: 관리자가 지원 우선순위를 남기는 연결이 후보
      changes_if: 지점장에게 목표 조정 권한이 없으면 지원 우선순위만 남김
    metric-definition:
      value: 기존 고도화
      basis: 지표 산식은 있던 정보이고 한 곳의 승인된 정의로 묶는 쓰임이 더해짐.
      confidence: 보통
      confidence_note: 양사 지표 정의가 같은지 모름
      changes_if: 통합 지표 사전이 이미 있으면 기존 유지
    observation-condition:
      value: 기존 고도화
      basis: 수신 상태와 기준 변경은 운영에서 알던 정보이고 집계에 붙여 보이는 쓰임이 더해짐.
      confidence: 낮음
      confidence_note: 수신 상태를 기록으로 남기는지 모름
      changes_if: 수신 상태 기록이 없으면 신규
    advisor-goal:
      value: 신규
      basis: 본인이 확인한 목표와 역산한 활동 목표는 시스템에 없던 정보로 봄.
      confidence: 보통
      confidence_note: 활동 목표 관리 기능 유무가 확인 전
      changes_if: 활동 목표를 이미 시스템에서 관리하면 기존 고도화 (Q-sales-03)
    conversion-history:
      value: 기존 고도화
      basis: 활동과 계약 기록은 있고 개인 단위 단계별 전환으로 묶는 쓰임이 더해짐.
      confidence: 보통
      confidence_note: 단계별 기록의 양과 품질을 모름
      changes_if: 단계 기록이 얕으면 경력 집단의 참고값에 기대게 됨
    earnings-summary:
      value: 기존 유지
      basis: 지급 내역은 정산 원장의 공식 정보.
      confidence: 보통
      confidence_note: 이 기능이 원장 요약을 받아도 되는지 확인 전
      changes_if: 수입 목표를 받지 않기로 하면 이 항목을 뺌 (Q-sales-04)
    campaign-result:
      value: 기존 고도화
      basis: 캠페인 반응과 실적은 있던 정보이고 설계사·지점의 점검에 잇는 쓰임이 더해짐.
      confidence: 낮음
      confidence_note: 캠페인 실적을 설계사 단위로 가를 수 있는지 모름
      changes_if: 설계사 단위로 가를 수 없으면 지점 단위로만 잇음 (Q-sales-09)
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 활동, 실적, 목표의 집계를 쓴다. 질문은 자연어로 들어온다 (요건 ask).
      추론과 업무 흐름: 조회와 집계는 정해진 계산이다. 질문을 지표 정의에 맞춰 읽는 단계와 목표 제안 문장만 LLM이 맡는다 (요건 ask, goal-plan).
      리스크와 안전: 숫자는 집계 결과에서만 가져온다. 목표는 설계사 본인이 확인하고 고친다 (요건 goal-plan).
      비용과 성과: 현황 조회와 이상 징후는 앱 기능과 규칙으로 낸다.
    confidence: 보통
    confidence_note: 질문 답변을 얼마나 쓰게 될지 모름
    changes_if: 질문 답변을 빼면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 조회나 답변의 숫자·지표 정의·기준일
  who: 조회한 사람과 영업채널 운영
  how: 조회한 사람이 틀린 답을 알리면 운영 담당이 승인된 원천과 대조해 지표 정의나 집계를 고친다. 답변 표본을 주마다 검수한다.
- wrong: 역산한 활동 목표
  who: 담당 설계사
  how: 본인이 전환율 가정이나 목표를 그 자리에서 고친다. 고친 값이 목표가 되고 접촉 추천에 넘어가는 진도 기준도 바뀐다.
- wrong: 데이터 문제를 실적 악화로 본 이상 징후
  who: 영업채널 운영과 관리자
  how: 데이터 확인 결과를 남기고 표시를 내린다. 같은 오판이 되풀이되면 운영 검토 기준을 고친다.
- wrong: 캠페인과 본인 활동 사이의 실적 귀속
  who: 캠페인 성과 분석과 후속 제안의 운영 담당
  how: 귀속 기준을 한 곳에서 고치고 기간 점검이 다시 받아 쓴다.
cases:
- aggregation-scope
- definition-match
- stale-data
- goal-backcast
- advisor-edits-goal
- thin-history
- branch-goal-reference
- midperiod-shortfall
- delayed-feed
- branch-promise-drop
- campaign-contribution
- unattributed-result
- next-goal-draft
```

#save 설계안 확정·저장 지원 기능 명세 (업무 그룹: 설계 효율화 (보조))

```yaml
okf_version: '0.3'
type: Functional Specification
id: save
title: 설계안 확정·저장 지원 기능 명세
status: draft
version: 5
updated: '2026-11-17'
work_group: design-assistance
principles:
- shared-consultation-record
- decision-reasons-and-outcomes
permissions:
- PRM-C13
- PRM-P043
- PRM-P116
- PRM-A260
- PRM-A261
- PRM-A262
- PRM-A263
- PRM-A264
- PRM-A265
- PRM-A266
- PRM-A267
- PRM-A268
- PRM-A269
- PRM-A270
- PRM-D031
requirements:
- id: save.confirm-choice
  information:
  - chosen-design
  - reviewed-versions
  - consultation
  collaboration:
  - - explain-and-confirm-design
    - confirmation-request
  outputs:
  - choice-check
  cases:
  - ambiguous-choice
  - stale-version
  version: 1
  performer:
  - app.work-screen
  - rule.design-version
  handoffs:
  - chosen
  change:
    current: 설계사가 가입설계 시스템에서 저장할 설계안을 직접 열어 저장하는 것으로 봄 (가설). 여러 안 가운데 어느 것을 고객에게 설명했고 골랐는지는 설계사가 기억함.
    difference: 설계사가 '두 번째 안으로 확정'처럼 요청하면 검토한 버전 목록에서 대상 안을 특정하고, 그 안이 검증을 통과한 최신 상태인지, 설명한 버전과 같은지 확인해 보여 줌. 대상이 분명하지 않으면 후보를 보여 주고 물음.
    kpi_path:
    - - quote
      - quote-saved
      - 선택한 버전을 저장 전에 특정하고 확인하므로 선택한 안과 저장 요청이 일치하는 비율이 오른다.
    measure: 검수한 저장 요청 가운데 설계사가 선택한 버전·보장·보험료와 저장 요청이 일치한 비율, 대상 확인 질문이 나간 비율.
    needs:
      data:
      - 검토한 설계안 버전 목록과 검증 상태
      - 설명에 쓴 버전
      control:
      - 검증되지 않았거나 기준 버전이 지난 안은 확정 대상으로 두지 않음
      habit:
      - 확정 전에 버전과 보험료를 한 번 더 확인함
    risks:
    - risk: 대화에서 가리킨 안을 다른 버전으로 잘못 특정함
      alternative: 버전 이름, 보험료, 주요 보장을 함께 보여 주고 설계사가 고른 뒤에만 다음 단계로 감
  judgments:
    class:
      value: 기존 고도화
      basis: 설계안 저장은 가입설계 시스템에 있던 기능이고, 검토한 버전과 설명 버전을 대조해 대상을 확인하는 단계가 더해짐.
      confidence: 보통
      confidence_note: 가입설계 시스템의 버전 관리 수준 확인 전
      changes_if: 저장 화면이 이미 버전과 검증 상태를 확인시키면 기존 유지 (Q-save-01)
      impact: 보통
    kpi_path:
      quote-saved:
        value: 근거 있음
        basis: 지표가 선택한 버전과 저장 요청의 일치를 직접 검수함.
        confidence: 보통
        confidence_note: 검수 방법 확인 전
        changes_if: 저장 요청 기록을 받을 수 없으면 측정 불가
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      - 의도 3
      basis: 버전이 여럿이고 확정은 되돌리기 어렵다.
      confidence: 보통
      confidence_note: 이 요건이 선택 확인을 이미 하고 있어 경계가 겹침
      changes_if: 확정을 비교 화면에서만 받는다면 필요 없음으로 둔다.
  questions:
  - id: Q-save-01
    kind: 확인
    company: 회사별
    to: IT
    text: 가입설계 시스템에서 설계안을 저장·확정할 때 버전, 검증 상태, 기준 상품 버전을 어떻게 다루는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 가입설계 시스템의 저장 앞에 대상 확인을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '데이터와 맥락: 버전 목록과 검증 상태는 정형 정보이고 대화의 지칭 해석은 요청 이해와 다음 행동 제안이 맡음. 추론과 업무 흐름: 대조 경로가 고정. 리스크와 안전: 잘못 특정하면 다른 안이 확정되므로 고정 대조와 사람의 선택이 안전. 비용과 성과: 화면 확인으로 충분'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 확정을 요청할 때 (협업 요건 explain-and-confirm-design)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 확정 요청은 대화나 화면 단추로 들어옴
      question: 가입설계 화면의 저장 단추와 대화 요청 가운데 어느 쪽을 주된 진입으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 저장할 설계안은 설계사가 확인 (work-groups notes)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 내부 기록의 대상 확인
      question: null
      decided: null
      decided_reason: null
- id: save.reason
  information:
  - change-history
  - consultation
  uses_outputs:
  - choice-check
  collaboration:
  - - explain-and-confirm-design
    - advisor-confirmed
  outputs:
  - change-reason
  cases:
  - reason-from-history
  - no-change-initial
  version: 1
  performer: agent.save
  handoffs:
  - chosen
  change:
    current: 설계안이 왜 바뀌었는지는 설계사의 기억이나 개인 메모에 남고 저장된 설계안에는 결과만 있는 것으로 봄 (가설).
    difference: 추천 근거, 변경 근거, 상담 기록에서 최초안부터 선택한 안까지 무엇이 왜 바뀌었는지를 변경 이유 초안으로 정리하고, 설계사가 확인하고 고친 이유를 선택한 버전과 함께 남김.
    kpi_path:
    - - quote
      - quote-saved
      - 변경 이유가 선택한 버전과 짝지어 저장 요청에 들어가 버전과 사유가 일치하는 저장의 비율이 오른다.
    measure: 검수한 저장 요청 가운데 변경 이유가 선택한 버전의 실제 변경과 맞는 비율, 설계사가 이유 초안을 고친 비율.
    needs:
      data:
      - 추천 근거와 변경 근거
      - 고객 변경 요청 기록
      control:
      - 고객 진술과 설계사 판단을 구분해 적음
      - 확인 전 초안은 저장하지 않음
      habit:
      - 확정할 때 변경 이유를 읽고 한 번 확인함
    risks:
    - risk: 초안이 실제와 다른 이유를 그럴듯하게 적음
      alternative: 이유마다 근거 기록의 출처를 붙이고 출처가 없으면 빈칸으로 두어 설계사가 적게 함
    - risk: 이유 확인이 번거로워 건너뜀
      alternative: 변경이 없으면 이유를 묻지 않고 변경이 있으면 한 줄 확인으로 끝냄
  judgments:
    class:
      value: 신규
      basis: 변경 이유를 설계안 버전과 짝지은 기록은 시스템에 없고 설계사의 기억에 있던 정보.
      confidence: 보통
      confidence_note: 가입설계 시스템에 변경 사유 칸이 있는지 확인 전
      changes_if: 변경 사유를 이미 입력받고 있으면 기존 고도화 (Q-save-02)
      impact: 보통
    kpi_path:
      quote-saved:
        value: 근거 있음
        basis: 지표 정의가 변경 사유를 정확한 버전에 연결했는지를 함께 봄.
        confidence: 보통
        confidence_note: 검수 기준 확인 전
        changes_if: 사유가 검수 항목에서 빠지면 기여 근거 약함
    front_door:
      value: 필요 없음
      criteria: []
      basis: 확정 흐름 안에서 이어지고 대상이 방금 고른 버전 하나다.
      confidence: 보통
      confidence_note: 저장 흐름 밖에서 이유를 고치는 경우는 확인 전
      changes_if: 이유를 나중에 따로 고치는 일이 많으면 다시 본다.
  questions:
  - id: Q-save-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 설계안을 바꾼 이유를 지금 어디에 남기는지, 이후 민원이나 계약 관리에서 그 기록을 찾는 일이 있는지 확인하고 싶습니다.
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 보통
      basis: 변경 이유 기록은 새로 생기는 산출물 (6절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 추천 근거, 변경 근거, 상담 기록을 함께 읽어 요약. 추론과 업무 흐름: 여러 번 바뀐 이력에서 최종 선택에 이른 이유를 가려냄. 리스크와 안전: 내부 기록이고 설계사가 확인한 뒤 저장. 비용과 성과: 손으로 적는 시간을 줄임'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 확정 요청에서 대상이 확인된 직후
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 확정 요청의 흐름 안에서 이어짐
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 변경 이유는 설계사가 확인 (work-groups notes)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 낮음
      basis: 내부 기록
      question: 변경 이유 기록이 적합성 확인이나 민원 대응의 증빙으로 쓰이면 준법 검토 대상이 됩니다.
      decided: null
      decided_reason: null
- id: save.store
  information:
  - rule-versions
  - consultation
  uses_outputs:
  - choice-check
  - change-reason
  collaboration:
  - - explain-and-confirm-design
    - advisor-confirmed
  outputs:
  - confirmed-design
  - case-link
  cases:
  - only-chosen-saved
  - save-failure
  version: 1
  performer:
  - app.design-system
  - app.record-tool
  handoffs:
  - confirmed
  change:
    current: 가입설계 시스템이 설계안을 저장하고, 고객 관리 쪽 활동 기록과는 따로 있는 것으로 봄 (가설). 어느 상담에서 나온 설계안인지는 설계사가 찾아 맞춤.
    difference: 설계사가 확인하면 승인된 기록 도구로 선택한 버전, 변경 이유, 상품과 보험료 기준 버전을 저장하고 같은 상담 건에 연결함. 선택하지 않은 버전은 확정으로 두지 않음. 저장 결과는 공식 시스템의 응답으로 확인함.
    kpi_path:
    - - quote
      - quote-saved
      - 확인한 내용 그대로 저장 요청이 만들어져 선택과 저장이 일치한다.
    - - channel-productivity
      - design-change-review
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 저장 요청과 공식 저장 결과의 일치율, 저장 실패와 중복 저장 건수(실행 도구 기록), 상담 건에 연결된 확정 설계안의 비율.
    needs:
      data:
      - 선택한 버전과 변경 이유
      - 상품과 보험료 기준 버전
      - 대상 상담 건
      control:
      - 저장 권한 확인
      - 실행 주체·승인·결과의 감사 기록
      - 중복 저장 방지
      habit:
      - 확정한 안을 가입설계 시스템 밖 메모로 따로 관리하지 않음
    risks:
    - risk: 저장은 실패했는데 상담 건에는 확정으로 보임
      alternative: 공식 저장 응답을 받은 뒤에만 상담 건에 확정으로 연결함
    - risk: 확정 저장이 청약 제출로 오해됨
      alternative: 확정은 가입설계안의 저장이고 청약 제출은 별도 업무임을 상태에 표시함
  judgments:
    class:
      value: 기존 고도화
      basis: 설계안 저장은 있던 기능이고, 변경 이유와 기준 버전을 함께 남겨 상담 건에 연결하는 부분이 더해짐.
      confidence: 보통
      confidence_note: 가입설계 시스템과 활동 기록의 연결 수준 확인 전
      changes_if: 저장본이 이미 상담 활동과 연결돼 있으면 기존 유지 (Q-save-03)
      impact: 보통
    kpi_path:
      quote-saved:
        value: 근거 있음
        basis: 지표가 저장 요청의 정확성을 재고 공식 저장 성공은 실행 도구 기록으로 봄.
        confidence: 보통
        confidence_note: 저장 연계 방식 확인 전
        changes_if: 저장을 설계사가 가입설계 화면에서 직접 하면 이 요건은 연결만 남음
      design-change-review:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 1
      - 다음 3
      basis: 확정해 저장하면 청약 전 점검이 다음 단계인데 드물어 놓치기 쉽다.
      confidence: 보통
      confidence_note: 청약 전 점검이 이번 범위인지 확인 전 (업무 분류의 제안 P-05)
      changes_if: 청약 전 점검이 범위 밖이면 제안을 뺀다.
  questions:
  - id: Q-save-03
    kind: 확인
    company: 회사별
    to: IT
    text: Project W에서 가입설계 시스템의 저장 기능을 호출하는 연계가 가능한지, 저장본을 상담 활동 기록과 연결하는 식별자가 있는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 가입설계 시스템의 저장에 상담 건 연결을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '데이터와 맥락: 저장할 값이 모두 확정된 정형 정보. 추론과 업무 흐름: 저장과 연결의 순서가 고정. 리스크와 안전: 공식 기록이라 승인된 도구의 고정 절차가 안전. 비용과 성과: 판단이 필요 없음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 높음
      basis: 설계사가 확인한 직후 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 승인된 기록 도구를 호출
      question: null
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 저장은 설계사가 확인한 뒤에만 실행 (work-groups notes)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 저장은 실행 정책의 권한 확인과 감사 기록 대상 (안전성·준법 통제 업무 그룹)
      question: 설계안 확정 저장에 별도 승인권자가 필요한 경우가 있는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공식 원장 기록
      basis: 확정 설계안은 가입설계 시스템의 공식 기록이다.
information:
  chosen-design:
  - quote
  reviewed-versions:
  - quote
  change-history:
  - recommendation-record
  rule-versions:
  - product
  consultation:
  - case
outputs:
  choice-check:
  - quote
  change-reason:
  - quote
  confirmed-design:
  - quote
  case-link:
  - case
information_change:
  chosen-design:
    current: 설계사가 고른 안은 가입설계 시스템에서 저장할 때 드러남 (가설).
    difference: 설계사가 선택한 안과 변경 이유를 확정 요청으로 받음.
  reviewed-versions:
    current: 저장된 설계안은 가입설계 시스템에 번호와 저장 시각으로 있음 (가설).
    difference: 검토한 버전, 검증 상태, 설명에 쓴 버전을 함께 받음.
  change-history:
    current: 추천 이유와 변경 이유는 기록되지 않고 설계사가 기억함 (가설).
    difference: 최초 가입설계 추천의 추천 근거와 설계안 조정·비교의 변경 근거를 받음.
  rule-versions:
    current: 상품 버전과 보험료 기준은 상품 규칙 시스템에 있음 (가설).
    difference: 확정 설계안에 적용한 상품과 보험료 기준 버전을 함께 남김.
  consultation:
    current: 설계안과 상담 활동 기록은 서로 다른 시스템에 있고 설계사가 맞춰 봄 (가설).
    difference: 확정 설계안을 같은 상담 건에 연결함.
judgments:
  information:
    chosen-design:
      value: 기존 고도화
      basis: 저장할 안의 선택은 있던 일이고 확정 요청으로 받아 버전과 대조하는 부분이 더해짐.
      confidence: 보통
      confidence_note: 저장 화면의 확인 절차 확인 전
      changes_if: 저장 화면이 같은 확인을 이미 하면 기존 유지
    reviewed-versions:
      value: 기존 고도화
      basis: 저장본 목록은 있던 정보이고 검증 상태와 설명 버전의 표시가 더해짐.
      confidence: 보통
      confidence_note: 버전 관리 수준 확인 전
      changes_if: 버전과 검증 상태가 이미 남으면 기존 유지
    change-history:
      value: 신규
      basis: 니즈와 요청에 짝지은 근거 기록은 없던 정보.
      confidence: 보통
      confidence_note: 권유·변경 사유 양식 확인 전
      changes_if: 사유 기록이 이미 있으면 기존 고도화
    rule-versions:
      value: 기존 유지
      basis: 확정된 기준 정보.
      confidence: 보통
      confidence_note: 저장본에 기준 버전이 남는지 확인 전
      changes_if: 기준 버전이 저장본에 남지 않으면 연결 정보가 더해짐
    consultation:
      value: 기존 고도화
      basis: 활동 기록은 있던 정보이고 설계안과 상담 건의 연결이 더해짐.
      confidence: 보통
      confidence_note: 두 시스템을 잇는 식별자 확인 전
      changes_if: 이미 연결돼 있으면 기존 유지
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 선택한 안의 버전과 변경 기록을 쓴다 (요건 confirm-choice).
      추론과 업무 흐름: 선택 확인, 변경 이유 정리, 저장의 순서가 정해져 있다 (4절).
      리스크와 안전: 공식 저장 응답을 받은 뒤에만 확정으로 연결한다 (요건 store).
      비용과 성과: 변경 이유의 초안만 LLM이 맡는다. 나머지는 앱 기능이다.
    confidence: 보통
    confidence_note: 변경 이유를 설계사가 직접 적는 비중을 모름
    changes_if: 변경 이유를 고르기 항목으로만 받으면 애플리케이션으로 본다.
    impact: 작음
    decided: null
    decided_reason: null
correction:
- wrong: 다른 안이 확정 대상으로 잡힘
  who: 담당 설계사
  how: 저장 전 확인에서 안을 다시 고른다. 저장 뒤에 알았으면 맞는 버전으로 다시 확정하고 앞선 확정을 무효로 표시하며 이유를 남긴다.
- wrong: 변경 이유가 사실과 다름
  who: 담당 설계사
  how: 저장 전에 초안을 고친다. 저장 뒤에는 정정 기록을 덧붙이고 원래 기록은 지우지 않는다.
- wrong: 저장 결과와 상담 건 표시가 어긋남
  who: 기능 운영 담당
  how: 실행 도구 기록과 공식 저장 결과를 대조해 연결을 바로잡는다.
cases:
- ambiguous-choice
- stale-version
- reason-from-history
- no-change-initial
- only-chosen-saved
- save-failure
```

#segment 고객군 분석·세분화 기능 명세 (업무 그룹: 고객 분석 및 타겟팅)

```yaml
okf_version: '0.3'
type: Functional Specification
id: segment
title: 고객군 분석·세분화 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: customer-targeting
principles:
- decision-reasons-and-outcomes
permissions:
- PRM-P084
- PRM-P085
- PRM-P093
- PRM-P100
- PRM-A166
- PRM-A167
- PRM-A168
- PRM-A169
- PRM-A170
- PRM-A171
- PRM-A175
- PRM-D003
- PRM-D044
- PRM-D045
requirements:
- id: segment.extract
  information:
  - customer-attributes
  - policy-holdings
  - marketing-consent
  collaboration: []
  outputs:
  - segment-size
  cases:
  - condition-count
  - consent-out
  version: 1
  performer: app.crm
  change:
    current: 마케팅 담당이 고객 관리 시스템이나 캠페인 관리 도구에서 연령대, 보유 계약, 유지 상태 같은 조건을 걸어 고객군을 뽑고 규모를 세고 있을 것으로 봄 (가설).
  judgments:
    class:
      value: 기존 유지
      basis: 조건으로 고객을 거르고 수를 세는 일은 고객 관리 시스템과 캠페인 관리 도구의 기본 기능임
      confidence: 보통
      confidence_note: 양사의 추출 도구와 마케팅 활용 동의의 반영 수준을 확인하지 못함
      changes_if: 조건 추출을 IT 요청으로만 처리해 며칠씩 걸리면 기존 고도화 (Q-segment-01)
      impact: 작음
  questions:
  - id: Q-segment-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 마케팅 담당이 조건을 걸어 고객군과 규모를 직접 뽑는 도구가 있는지, 있다면 걸 수 있는 조건과 마케팅 활용 동의의 반영 방식은 무엇인지
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 조건으로 고객을 거르고 수를 세는 일은 고객 관리 시스템과 캠페인 관리 도구의 기본 기능임.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
- id: segment.profile
  information:
  - customer-attributes
  - policy-holdings
  - activity-history
  - stall-summary
  - marketing-consent
  uses_outputs:
  - segment-size
  collaboration: []
  outputs:
  - segment-profile
  cases:
  - thin-history
  - unconfirmed-reason
  version: 1
  performer:
  - app.crm
  - agent.segment
  handoffs:
  - base
  change:
    current: 분석 담당이 계약 원장과 고객 정보에서 인구통계와 보유 계약 기준의 통계를 뽑아 보고서로 정리하고 있을 것으로 봄 (가설). 설계사의 접촉·상담 이력은 고객군 분석에 쓰이지 않거나 수기 자료로만 쓰임.
    difference: 상담 건 기록의 접촉·상담 이력과 단계별 체류 사유 집계를 계약 정보에 더해, 고객군마다 무엇이 다르고 어디서 멈추는지를 근거 수치와 함께 문장으로 정리한다. 마케팅 담당이 말로 물으면 다른 축으로 다시 나눠 보여 준다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 비슷한 특성의 고객군을 가려내면 캠페인이 필요한 고객에게 대상이 모여 배정군과 비교군의 유효 상담률 차이가 커진다
    - - new-channel-sales
      - online-valid-inquiry
      - 유입 경로별 고객군 특성이 캠페인 개선 가설로 쓰이면 유효 문의 비율에 닿는다
    measure: 분석이 제시한 고객군 가운데 마케팅 담당이 캠페인에 채택한 비율, 채택한 고객군의 캠페인 증분 효과
    needs:
      data:
      - 상담 건 기록의 접촉·상담 이력
      - 단계별 체류 사유 집계
      - 고객군 분석에 쓸 수 있는 동의 범위
      control:
      - 개인 단위 결과를 내지 않고 집단 통계만 제공
      - 분석에 쓸 고객 특성의 허용 목록
      habit:
      - 설계사가 상담 결과와 체류 사유를 기록해야 분석에 쓸 이력이 쌓임
    risks:
    - risk: 기록이 적은 초기에는 활동 이력이 일부 지점과 설계사에 쏠려 고객군 특성이 왜곡됨
      alternative: 이력이 기준 건수에 못 미치는 고객군은 계약 정보만으로 분석하고 한계를 표시
    - risk: 건강이나 소득 같은 민감한 특성으로 고객군을 나눠 목적 외 이용이나 차별 시비가 생김
      alternative: 쓸 수 있는 특성 목록을 준법 검토로 먼저 정하고 목록 밖 특성은 분석에서 제외
  judgments:
    class:
      value: 기존 고도화
      basis: 고객군 통계 분석은 있던 일이고, 활동 이력을 더한 해석과 대화형 재분석이 들어가는 점이 달라짐
      confidence: 보통
      confidence_note: 양사의 현재 분석 수준과 활동 이력의 품질이 확인 전
      changes_if: 지금 고객군 분석 없이 조건 추출만 하고 있으면 신규 (Q-segment-02)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 기능별 성과 지표가 비슷한 특성의 고객군 정의를 이 기능의 기여로 적음 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 고객군 정의가 증분 효과를 얼마나 바꾸는지 운영 자료가 없음
        changes_if: 비교 집단을 두지 못해 증분 효과를 재지 못하면 기여 근거 약함
      online-valid-inquiry:
        value: 기여 근거 약함
        basis: 전략 성과 문서가 기여를 적었으나 온라인 문의 처리가 이번 범위인지 정해지지 않음 (102 설계 P-04)
        confidence: 낮음
        confidence_note: 온라인 유입 분석을 이 기능이 맡는지 확인 전
        changes_if: 온라인 문의 처리가 범위로 확정되면 근거 있음
    front_door:
      value: 필요 없음
      criteria: []
      basis: 마케팅 담당이 고객군 하나를 두고 시작하는 분석이다.
      confidence: 높음
      confidence_note: 사용자가 설계사가 아님
      changes_if: 마케팅 담당도 같은 창구를 쓰기로 하면 다시 본다.
  questions:
  - id: Q-segment-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객군 분석을 지금 누가 어떤 도구로 얼마나 자주 하는지, 설계사의 접촉·상담 이력을 분석에 쓰는지
    status: 열림
  - id: Q-segment-03
    kind: 논의
    company: 공통
    to: 준법
    text: 고객군 분석에 건강·질병 이력 같은 민감정보를 쓸지
    options:
    - 쓰지 않음
    - 동의받은 범위에서 집단 통계로만 씀
    recommendation: 쓰지 않음. Day1에는 계약과 활동 이력만으로 시작하고 필요가 확인되면 넓힌다
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 고객군 통계에 상담 건 기록의 활동 이력과 해석을 더함 (5절). 현재 분석 도구는 회사별 확인 전
      question: 지금 쓰는 분석 도구를 넓히는지 Project W 안에 새로 두는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 정형 계약 정보와 자유 서술이 섞인 체류 사유를 함께 읽음. 추론과 업무 흐름: 물음에 따라 나누는 축과 필요한 집계가 달라짐. 리스크와 안전: 집단 통계이고 마케팅 담당이 검토함. 비용과 성과: 월·분기 주기라 지연을 허용하고 집계는
        일반 애플리케이션이 맡음'
      question: 정해진 집계표만으로 마케팅 담당의 물음이 대부분 풀리는지 확인하면 일반 애플리케이션으로 충분한지 정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: '4절: 마케팅 담당이 캠페인 기획 전에 고객군 특성을 물을 때 시작'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 낮음
      basis: 다른 축으로 다시 나눠 보는 물음이 이어짐 (5절). 정해진 분석 화면에서 여는 방식도 업무상 가능
      question: 마케팅 담당이 분석을 화면의 메뉴로 여는지 말로 묻는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 판단 지원
      confidence: 보통
      basis: '리스크와 안전: 분석은 근거일 뿐이고 어떤 고객군을 캠페인에 쓸지는 마케팅 담당이 정함 (2절). 고객에게 나가는 행동이 없음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 고객 정보를 마케팅 목적으로 분석함. 쓸 수 있는 특성과 동의 범위는 준법 확인 전 (Q-segment-03)
      question: 고객군 분석에 쓰는 고객 특성의 허용 목록을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
    split:
    - step: 고객군별 집계와 통계 산출
      mode: 일반 애플리케이션
    - step: 특성 해석과 재분석 응답
      mode: LLM 판단
- id: segment.define
  information:
  - customer-attributes
  - policy-holdings
  - prior-definition
  - marketing-consent
  uses_outputs:
  - segment-size
  - segment-profile
  collaboration:
  - - campaign-performance-feedback
    - segment-change
  outputs:
  - segment-definition
  cases:
  - overlap
  - small-segment
  - redefine-after-review
  version: 1
  performer:
  - agent.segment
  - 사람
  handoffs:
  - cohort
  change:
    current: 마케팅 담당이 경험과 과거 보고서를 바탕으로 고객군 조건을 정해 캠페인 관리 도구에 저장하고 있을 것으로 봄 (가설). 정의를 바꾼 이유와 바꾸기 전후의 규모 차이는 남지 않는 경우가 많음.
    difference: 특성 분석과 성과 검토의 변경 제안에서 고객군 정의 후보를 만들고, 후보마다 조건, 규모, 다른 고객군과의 중복, 근거를 붙여 제안한다. 마케팅 담당이 고른 정의는 판과 변경 이유를 달아 캠페인 기획에 넘긴다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 정의와 규모가 근거와 함께 확정되면 기획과 대상 선정이 같은 고객군을 쓰고 비교 집단을 둘 규모가 확보된다
    measure: 캠페인 기획이 다시 묻지 않고 쓴 고객군 정의의 비율, 정의를 바꾼 전후의 증분 효과 차이
    needs:
      data:
      - 이전 고객군 정의와 판 이력
      - 성과 검토의 변경 제안
      control:
      - 마케팅 담당의 확정
      - 정의에 쓴 특성의 허용 목록 확인
      habit: []
    risks:
    - risk: 규모가 작은 고객군을 여럿 만들어 비교 집단을 두지 못함
      alternative: 최소 규모 기준에 못 미치는 후보는 합치는 안을 함께 내고 검증 불가로 표시
    - risk: 성과가 좋았던 고객군만 되풀이해 좁혀 새 고객군을 찾지 못함
      alternative: 제안에 이전에 쓰지 않은 고객군 후보를 하나 이상 포함
  judgments:
    class:
      value: 기존 고도화
      basis: 고객군 조건을 정해 저장하는 일은 있던 기능이고, 후보·근거·중복을 붙여 제안하고 판 이력을 남기는 방식이 달라짐
      confidence: 보통
      confidence_note: 지금 정의를 누가 어디에 어떻게 남기는지 확인 전
      changes_if: 고객군 정의가 문서나 담당자 기억에만 있고 도구에 저장되지 않으면 신규 (Q-segment-04)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 지표의 기여 설명이 고객군 정의이고 이 요건이 그 정의를 확정해 넘김 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 정의의 품질과 증분 효과의 관계는 운영 자료가 없음
        changes_if: 비교 집단을 두지 못해 증분 효과를 재지 못하면 기여 근거 약함
  questions:
  - id: Q-segment-04
    kind: 확인
    company: 회사별
    to: 현업
    text: 고객군 정의를 어디에 저장하고 누가 확정하는지, 바꾼 이력과 이유를 남기는지
    status: 열림
  - id: Q-segment-05
    kind: 확인
    company: 공통
    to: 현업
    text: 캠페인에 쓸 고객군의 최소 규모 기준이 있는지
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 고객군 정의 저장에 후보 제안, 근거, 판 이력을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 특성 분석, 이전 정의, 변경 제안을 함께 읽음. 추론과 업무 흐름: 후보를 만들고 중복과 규모를 따져 합치거나 나누는 여러 단계. 리스크와 안전: 확정은 마케팅 담당이 함. 비용과 성과: 캠페인마다 한두 번이라 비용 부담이 작음'
      question: 마케팅 담당이 조건을 직접 정하고 규모와 중복만 계산해 주면 충분한지 확인이 필요합니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: '4절: 마케팅 담당이 정의 후보를 요청하거나 성과 검토의 변경 제안이 왔을 때 시작'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 화면
      confidence: 낮음
      basis: 후보를 견주고 조건을 고쳐 확정하는 일이라 화면이 맞아 보임. 분석 대화에서 이어 요청하는 길도 있음
      question: 정의 후보를 분석 대화에서 바로 받는지 별도 화면에서 여는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 보통
      basis: '리스크와 안전: 고객군 정의는 캠페인 조건의 바탕이라 마케팅 담당이 고르고 고쳐 확정함 (2절). 확정 전에는 기획에 넘기지 않음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 일반
      confidence: 보통
      basis: 고객에게 나가는 행동이 없고 확정은 사람이 함. 정의에 쓴 특성의 허용 여부는 segment.profile의 통제를 따름
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 규모와 중복 산출
      mode: 일반 애플리케이션
    - step: 정의 후보와 근거 작성
      mode: LLM 판단
    - step: 정의 확정
      mode: 사람
information:
  customer-attributes:
  - party
  policy-holdings:
  - policy
  marketing-consent:
  - consent
  activity-history:
  - activity
  stall-summary:
  - journey-hold
  prior-definition:
  - campaign
outputs:
  segment-size:
  - campaign
  segment-profile:
  - campaign
  segment-definition:
  - campaign
information_change:
  customer-attributes:
    current: 연령대, 가족 구성, 유입 경로 같은 고객 특성이 고객 관리 시스템에 있을 것으로 봄 (가설)
  policy-holdings:
    current: 보유 계약, 보장 특성, 유지 상태가 계약 원장에 있을 것으로 봄 (가설)
  marketing-consent:
    current: 마케팅 활용 동의 여부가 고객 단위로 있을 것으로 봄 (가설)
    difference: 분석에 쓸 수 있는 범위를 동의 목적별로 가려 적용
  activity-history:
    current: 접촉과 상담 이력은 설계사 활동 관리에 있으나 고객군 분석에는 쓰이지 않을 것으로 봄 (가설)
    difference: 상담 건 기록에서 권한 범위의 이력을 집단 단위로 받아 분석에 씀
  stall-summary:
    current: 상담이 멈춘 이유를 고객군 단위로 모은 정보는 없을 것으로 봄 (가설)
    difference: 상담 건 기록의 체류 사유를 확인 상태와 함께 고객군 단위로 집계해 받음
  prior-definition:
    current: 이전 고객군 조건은 캠페인 관리 도구에 있으나 바꾼 이유는 남지 않을 것으로 봄 (가설)
    difference: 정의의 판과 변경 이유, 성과 검토의 변경 제안을 함께 남김
judgments:
  information:
    customer-attributes:
      value: 기존 유지
      basis: 고객 기본 특성은 고객 관리 시스템의 기본 정보임
      confidence: 보통
      confidence_note: 양사가 가진 특성 항목을 확인하지 못함
      changes_if: 유입 경로나 가족 구성이 시스템에 없으면 해당 항목은 신규
    policy-holdings:
      value: 기존 유지
      basis: 보유 계약과 유지 상태는 계약 원장의 기본 정보임
      confidence: 보통
      confidence_note: 계약 원장은 있으나 보장 특성을 분석에 쓸 수 있는 수준인지 확인 전
      changes_if: 보장 특성을 고객 단위로 묶어 볼 수 없으면 기존 고도화
    marketing-consent:
      value: 기존 고도화
      basis: 동의 여부는 있던 정보이고 분석 목적의 범위를 가려 적용하는 점이 달라짐
      confidence: 낮음
      confidence_note: 동의를 목적별로 나눠 관리하는지 확인 전
      changes_if: 이미 목적별로 나눠 분석에 적용하고 있으면 기존 유지 (Q-segment-01)
    activity-history:
      value: 기존 고도화
      basis: 접촉 이력은 있던 정보이고 상담 건 기록과 이어 고객군 분석에 쓰는 점이 달라짐
      confidence: 보통
      confidence_note: 지금 활동 이력의 입력 수준이 확인 전
      changes_if: 활동 이력이 시스템에 거의 없으면 신규 (Q-segment-02)
    stall-summary:
      value: 신규
      basis: 체류 사유와 확인 상태는 Project W가 상담 건 기록에 새로 쌓는 정보임 (업무 데이터 정의 journey-hold)
      confidence: 보통
      confidence_note: 양사가 보류 사유 코드를 이미 쓰는지 확인 전
      changes_if: 보류 사유를 코드로 남기고 집계하고 있으면 기존 고도화
    prior-definition:
      value: 기존 고도화
      basis: 고객군 조건 저장은 있던 정보이고 판과 변경 이유를 더함
      confidence: 보통
      confidence_note: 정의를 저장하는 위치가 확인 전
      changes_if: 정의가 도구에 저장되지 않으면 신규 (Q-segment-04)
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 계약 정보와 접촉·상담 이력을 쓴다 (요건 extract, profile).
      추론과 업무 흐름: 추출, 특성 분석, 정의 제안, 확정의 순서가 정해져 있다 (4절).
      리스크와 안전: 허용 목록 밖의 특성은 쓰지 않고 확정은 마케팅 담당이 한다 (요건 define).
      비용과 성과: 추출과 규모 산출은 앱 기능이고 특성의 해석과 정의 제안만 LLM이 맡는다.
    confidence: 보통
    confidence_note: 고객군 분석 도구를 고객사가 이미 쓰는지 모름
    changes_if: 분석 도구가 특성 요약을 내면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 고객군 특성의 해석이 실제와 다름
  who: 마케팅 담당
  how: 근거 수치를 열어 확인하고 해석을 고치거나 버린다. 고친 내용은 정의 후보에 반영된다
- wrong: 고객군 정의가 캠페인에 맞지 않았음이 성과에서 드러남
  who: 마케팅 담당
  how: 성과 검토의 변경 제안을 받아 정의를 고치고 판과 이유를 남긴다
- wrong: 분석에 쓰면 안 되는 고객 특성이 쓰임
  who: 고객 마케팅 운영과 준법 담당
  how: 허용 목록에서 빼고 그 특성을 쓴 정의를 다시 검토한다
cases:
- condition-count
- consent-out
- thin-history
- unconfirmed-reason
- overlap
- small-segment
- redefine-after-review
```

#target 캠페인 대상 선정 기능 명세 (업무 그룹: 고객 분석 및 타겟팅)

```yaml
okf_version: '0.3'
type: Functional Specification
id: target
title: 캠페인 대상 선정 기능 명세
status: draft
version: 4
updated: '2026-11-16'
work_group: customer-targeting
principles:
- work-prioritization
- decision-reasons-and-outcomes
permissions:
- PRM-C01
- PRM-C02
- PRM-C04
- PRM-C07
- PRM-C13
- PRM-P046
- PRM-P047
- PRM-P089
- PRM-P091
- PRM-P094
- PRM-A013
- PRM-A185
- PRM-A275
- PRM-A276
- PRM-A277
- PRM-A278
- PRM-D004
- PRM-D029
- PRM-D037
- PRM-D046
- PRM-D058
requirements:
- id: target.select
  information:
  - confirmed-plan
  - customer-attributes
  - consent
  - assignment
  collaboration:
  - - campaign-performance-feedback
    - new-target
  outputs:
  - target-list
  cases:
  - consent-missing
  - duplicate-campaign
  version: 1
  performer: rule.campaign-target-selection
  handoffs:
  - strategy
  change:
    current: 캠페인 관리 도구가 등록된 조건으로 대상을 뽑고 수신 거부 고객과 마케팅 동의가 없는 고객을 빼고 있을 것으로 봄 (가설). 동의를 목적·채널별로 나눠 적용하는지와 제외 기준의 범위는 회사마다 다를 것으로 봄.
  judgments:
    class:
      value: 기존 유지
      basis: 확정된 조건과 동의·제외 기준의 적용은 정해진 규칙이고 캠페인 관리 도구의 기본 기능임
      confidence: 보통
      confidence_note: 동의를 목적·채널별로 관리하는지와 제외 기준의 범위가 확인 전
      changes_if: 동의를 목적·채널별로 나눠 적용하지 못하면 기존 고도화 (Q-target-01)
      impact: 보통
  questions:
  - id: Q-target-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 대상을 뽑을 때 동의를 목적·채널별로 나눠 적용하는지, 어떤 제외 기준(수신 거부, 최근 캠페인 접촉 횟수, 민원, 다른 캠페인과의 중복)을 쓰는지
    status: 열림
  - id: Q-target-02
    kind: 확인
    company: 회사별
    to: IT
    text: 대상 추출을 마케팅 담당이 캠페인 관리 도구에서 직접 하는지, IT 요청으로 하는지
    status: 열림
  - id: Q-target-07
    kind: 확인
    company: 공통
    to: 준법
    text: 캠페인 대상 선정의 네 요건(확정 조건과 동의·제외 기준 적용, 비교 집단 배정, 선정·제외 근거 기록, 캠페인 후보 전달)은 통제 등급이 준법 검토 필요이면서 사람 개입 수준이 자동 실행입니다. 규칙과 정해진 절차로 처리하고 연락은 설계사와 접촉 추천을 거친다고 보아 자동 실행으로 두었습니다. 동의와 제외 기준이 걸린 대상 선정을 사람 확인 없이 확정해도 되는지, 표본 점검이나 사전 승인이 필요한 단계가 있는지 알려 주세요.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: '확정 조건의 적용은 그대로이고 동의·제외 기준을 목적·채널별로 넓혀 적용해야 함. 접촉 가능 여부 확인과 같은 기준(106 결정 5). 이전 근거(현행 유지로 매겼을 때): 확정 조건과 동의·제외 기준의 적용은 지금 도구의 규칙을 그대로 쓴다고 봄. 기준의 범위는
        회사별 확인 전'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '데이터와 맥락: 확정 조건과 동의·제외 기준은 정형. 추론과 업무 흐름: 조건을 차례로 적용하는 고정 경로. 리스크와 안전: 같은 고객에 같은 판정이 나와야 하고 동의 없는 연락을 막아야 함. 비용과 성과: 대상 전체를 배치로 거르므로 규칙이 맞음.'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: 캠페인 조건이 확정되면 대상 전체에 한 번 적용함.
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 캠페인 관리 도구에서 조건 확정 뒤에 실행됨.
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 판정은 규칙이 하고, 조건은 앞 단계에서 마케팅 담당이 승인하며 선정 결과는 근거 기록으로 확인함.'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 마케팅 동의와 제외 기준의 적용이라 개인정보와 광고성 정보 전송 규제에 닿음.
      question: null
      decided: null
      decided_reason: null
- id: target.holdout
  information:
  - confirmed-plan
  uses_outputs:
  - target-list
  collaboration: []
  outputs:
  - holdout
  cases:
  - holdout-contacted
  version: 1
  performer: rule.campaign-holdout
  handoffs:
  - population
  models:
  - model.campaign-pretest
  change:
    current: 뽑힌 대상 전원을 캠페인에 넣고 있을 것으로 봄 (가설). 대조군을 남기는 운영은 없거나 일부 디지털 캠페인에만 있을 것으로 봄.
    difference: 확정된 검증 기준의 비율대로 대상 일부를 무작위로 비교 집단에 남기고 캠페인 기간에 접촉 후보로 넘기지 않는다. 배정 결과와 시점은 고치지 못하게 남긴다.
    kpi_path:
    - - campaign-effect
      - campaign-lift
      - 배정군과 비교군이 같은 자격과 기간으로 나뉘어야 유효 상담률의 차이를 캠페인의 효과로 읽는다
    measure: 비교 집단의 실제 비율과 확정 비율의 일치, 비교 집단 고객이 캠페인 목적의 접촉을 받은 비율
    needs:
      data:
      - 확정된 비교 집단 비율과 관찰 기간
      - 배정 이력
      control:
      - 배정 뒤 수동 변경 금지와 변경 이력
      - 비교 집단 고객이 먼저 문의하면 평소대로 응대한다는 운영 기준
      habit: []
    risks:
    - risk: 설계사가 비교 집단 고객에게 같은 목적으로 연락해 비교가 흐려짐
      alternative: 비교 집단 여부를 설계사에게 보이지 않게 하고 성과 분석에서 그런 건을 따로 집계
    - risk: 무작위 배정이 지점이나 설계사에 치우쳐 형평 불만이 생김
      alternative: 지점과 담당 설계사 단위로 층을 나눠 배정
  judgments:
    class:
      value: 신규
      basis: 캠페인 대상 일부를 비교 집단으로 남기는 운영은 설계사 채널 캠페인에 없을 것으로 봄
      confidence: 낮음
      confidence_note: 양사 캠페인 도구의 대조군 기능과 사용 여부를 모름
      changes_if: 대조군 기능을 이미 쓰고 있으면 기존 유지 (Q-target-03)
      impact: 보통
    kpi_path:
      campaign-lift:
        value: 근거 있음
        basis: 지표의 측정 자료가 대상 배정·비교군 이력이고 이 요건이 그 이력을 만듦 (function-outcomes campaign-lift)
        confidence: 보통
        confidence_note: 비교 집단 운영을 받아들일지는 Q-plan-04에서 정함
        changes_if: 비교 집단을 두지 않기로 하면 이 요건을 빼고 과거 고객군 비교로 낮춤
  questions:
  - id: Q-target-03
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 관리 도구에 대조군 기능이 있는지, 설계사 채널 캠페인에 쓴 적이 있는지
    status: 열림
  classification:
    scope:
      value: 새 기능 추가
      confidence: 낮음
      basis: 비교 집단 배정은 지금 운영에 없다고 봄 (change.current 가설)
      question: 캠페인 관리 도구의 대조군 기능을 쓰면 기준 정보 변경으로 끝나는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    mode:
      value: 규칙
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 정형 대상 목록. 추론과 업무 흐름: 정해진 비율의 무작위 배정이라 경로가 고정됨. 리스크와 안전: 사람이나 에이전트가 고르면 비교가 흐려져 규칙이 맞음. 비용과 성과: 일괄 처리라 저렴'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: '4절: 대상이 확정되면 한 번에 배정'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 대상 선정에 이어 실행되고 사람이 여는 화면이 없음 (5절)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 비율은 마케팅 담당이 승인한 검증 기준이고 사람이 고르면 무작위가 깨짐. 고객에게 나가는 행동이 없음'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 낮음
      basis: 일부 고객을 캠페인에서 빼는 일이라 형평 문제에 닿음. 운영 기준은 확인 전 (Q-plan-04)
      question: 비교 집단 배정 기준을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: target.evidence
  information:
  - confirmed-plan
  - consent
  uses_outputs:
  - target-list
  - holdout
  collaboration: []
  outputs:
  - selection-log
  cases:
  - policy-changed-later
  - missed-eligible
  version: 1
  performer: app.campaign-management
  handoffs:
  - population
  change:
    current: 대상 명단은 남지만 고객별로 왜 들었고 왜 빠졌는지, 어느 시점의 동의와 기준을 썼는지는 남지 않을 것으로 봄 (가설).
    difference: 고객마다 충족한 조건, 제외 사유, 적용한 동의와 기준의 시점을 선정 기록으로 남기고, 확정 대상과 비교 집단과 비교 기준을 캠페인 성과 분석과 후속 제안에 넘긴다.
    kpi_path:
    - - campaign-effect
      - campaign-target
      - 선정 시점의 조건·동의·제외 근거가 남아야 검수 대상이 기준을 모두 충족했는지 대조한다
    measure: 캠페인 대상 선정 적합률, 조건을 충족했는데 빠진 고객의 표본 비율
    needs:
      data:
      - 선정 시점의 동의와 제외 기준의 판
      - 고객별 충족 조건과 제외 사유
      control:
      - 선정 기록의 보존 기간과 열람 권한
      - 검수 표본의 추출 기준
      habit: []
    risks:
    - risk: 선정 뒤 동의가 철회됐는데 선정 기록만 보고 접촉함
      alternative: 선정 기록은 선정 시점의 근거로만 쓰고 접촉 직전의 연락 요건은 접촉 추천과 공통 통제가 다시 확인
  judgments:
    class:
      value: 기존 고도화
      basis: 대상 명단 저장은 있던 기능이고, 고객별 선정·제외 근거와 기준 시점을 남겨 검수와 성과 분석에 잇는 점이 달라짐
      confidence: 보통
      confidence_note: 지금 추출 기록에 남는 항목을 확인하지 못함
      changes_if: 지금도 고객별 제외 사유와 기준 시점이 남으면 기존 유지 (Q-target-04)
      impact: 보통
    kpi_path:
      campaign-target:
        value: 근거 있음
        basis: 기능별 성과 지표가 선정·제외 기준의 적용과 선정 근거 기록을 이 기능의 기여로 적음 (function-outcomes campaign-target)
        confidence: 보통
        confidence_note: 검수 표본과 주기가 정해지지 않음
        changes_if: 선정 시점의 기준을 되살리지 못하면 기여 근거 약함
  questions:
  - id: Q-target-04
    kind: 확인
    company: 회사별
    to: IT
    text: 캠페인 대상 추출 기록에 고객별 제외 사유와 적용한 동의·기준의 시점이 남는지
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 대상 명단 저장에 고객별 근거와 기준 시점을 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 규칙이 낸 정형 판정 결과. 추론과 업무 흐름: 정해진 항목을 저장하고 넘기는 고정 경로. 리스크와 안전: 기록은 사실 그대로여야 해 생성형 처리를 피함. 비용과 성과: 대상 수만큼 쌓이므로 저렴한 처리가 맞음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: '4절: 대상 선정과 비교 집단 배정이 끝나면 한 번에 기록'
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 선정과 배정의 결과가 들어오고 성과 분석이 받아 감 (연결 population)
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 판정을 바꾸지 않고 사실 그대로 남기는 기록임. 품질 검수는 고객 마케팅 운영이 표본으로 함 (2절)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 동의와 제외의 근거를 남기는 기록이라 개인정보 보존 기준에 닿음. 보존 기간과 열람 권한은 확인 전
      question: 선정 기록의 보존 기간과 열람 권한을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
- id: target.handoff
  information:
  - confirmed-plan
  - assignment
  uses_outputs:
  - target-list
  - holdout
  - selection-log
  collaboration:
  - - campaign-to-advisor
    - primary
  collaboration_cases:
  - - campaign-to-advisor
    - existing-appointment
  - - campaign-to-advisor
    - expired-candidate
  outputs:
  - candidate
  cases:
  - no-owner
  - corrected-target
  version: 1
  performer: app.campaign-management
  handoffs:
  - candidate
  change:
    current: 캠페인 명단을 담당 설계사에게 일괄 배포하고 설계사가 명단 순서대로 연락하고 있을 것으로 봄 (가설). 명단에 든 이유와 유효기간은 함께 가지 않는 경우가 많음.
    difference: 확정 대상을 캠페인 후보로 담당 설계사의 접촉 업무에 넘기고 후보마다 캠페인 목적, 고객별 선정 근거, 유효기간을 붙인다. 실제 접촉 대상이 될지는 접촉 추천이 고객별 연락 요건과 기존 약속을 대조해 정하고 설계사가 수락·수정·보류한다.
    kpi_path:
    - - channel-productivity
      - recommendation-to-consultation
      - 선정 근거와 유효기간이 함께 가면 접촉 추천이 이유를 붙여 제안하고 설계사가 상담을 시작하는 비율이 오른다
    - - regulatory-and-ai-risk
      - executed-contact-compliance
      - 후보 단계에서 동의 범위 밖의 고객이 빠져 있으면 실제 접촉의 연락 조건 위반이 준다
    measure: 캠페인 후보 가운데 접촉 추천에 든 비율과 제외 사유의 분포, 캠페인에서 온 추천의 상담 시작 비율 (배정 DB와 구분 집계)
    needs:
      data:
      - 담당 설계사와 배정 상태
      - 후보 유효기간
      control:
      - 후보 수락 여부를 설계사 평가에 쓰지 않음 (PRM-C01)
      - 관리자에게 건별 수락 여부를 보이지 않음 (PRM-C01)
      habit:
      - 설계사가 명단 전체에 연락하는 대신 접촉 추천의 이유를 보고 고름
    risks:
    - risk: 캠페인 목표를 채우려는 압박으로 후보가 사실상 연락 지시로 운영됨
      alternative: 캠페인 성과를 설계사별 접촉률로 집계하지 않고 고객군과 채널 단위로만 봄
    - risk: 담당 설계사가 없는 계약고객이 후보에서 빠져 캠페인 범위가 좁아짐
      alternative: 담당이 없는 건을 따로 모아 기존 배정 기준대로 운영 담당이 처리
  judgments:
    class:
      value: 기존 고도화
      basis: 캠페인 명단 배포는 있던 일이고, 목적·근거·유효기간을 붙인 후보로 넘겨 접촉 추천과 잇는 방식이 달라짐
      confidence: 보통
      confidence_note: 지금 명단이 설계사에게 어떻게 가는지 확인하지 못함
      changes_if: 지금도 명단에 선정 이유와 유효기간이 붙어 가면 기존 유지 (Q-target-05)
      impact: 보통
    kpi_path:
      recommendation-to-consultation:
        value: 근거 있음
        basis: 협업 요건 campaign-to-advisor가 이 지표를 가리키고 지표 설명이 캠페인을 구분 집계한다고 적음
        confidence: 보통
        confidence_note: 지표의 기여 기능 목록에는 이 기능이 없음
        changes_if: 캠페인에서 온 추천을 따로 가르지 못하면 기여 근거 약함
      executed-contact-compliance:
        value: 기여 근거 약함
        basis: 연락 요건은 접촉 시점에 접촉 추천과 공통 통제가 판정하고 선정 단계의 제외는 앞선 거름임
        confidence: 보통
        confidence_note: 102 설계 부록 3이 후보 경로로만 적음
        changes_if: 위반 건의 원인이 선정 단계의 누락으로 확인되면 근거 있음
  questions:
  - id: Q-target-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 캠페인 명단이 지금 설계사에게 어떤 경로와 형식으로 가는지, 설계사의 연락 여부를 관리자가 점검하는지
    status: 열림
  - id: Q-target-06
    kind: 논의
    company: 공통
    to: 현업
    text: 담당 설계사가 없는 계약고객을 캠페인 후보에서 어떻게 다룰지
    options:
    - 후보에서 제외
    - 운영 담당이 배정한 뒤 전달
    recommendation: 운영 담당이 배정한 뒤 전달. 배정은 기존 배정 기준을 따른다
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 있던 명단 배포를 접촉 추천과 잇는 후보 전달로 고침 (5절, 협업 요건 campaign-to-advisor)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 보통
      basis: '적합성 평가. 데이터와 맥락: 확정 대상과 배정 상태의 정형 정보. 추론과 업무 흐름: 담당 설계사를 찾아 정해진 항목을 넘기는 고정 경로이고 고객별 판단은 접촉 추천이 함. 리스크와 안전: 후보일 뿐이고 연락은 설계사가 결정함. 비용과 성과: 대상 수만큼 처리해
        저렴한 방식이 맞음'
      question: null
      decided: null
      decided_reason: null
    timing:
      value: 트리거 배치
      confidence: 보통
      basis: '협업 요건 campaign-to-advisor의 시작 사건: 캠페인 대상이 확정되고 담당 설계사에게 배정됨'
      question: 후보를 한꺼번에 넘길지 접촉 추천이 감당할 양으로 나눠 넘길지 확인이 필요합니다.
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 높음
      basis: '협업 요건 campaign-to-advisor: 캠페인 대상 선정이 담당 설계사의 접촉 업무에 전달 (연결 candidate)'
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 승인된 캠페인의 확정 대상을 후보로 넘길 뿐이고 접촉 여부는 접촉 추천의 대조와 설계사의 결정을 거침. 실행 직전에 공통 통제가 연락 요건을 다시 확인함'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 캠페인이 고객 연락의 후보를 만듦. 캠페인 목표의 반영 범위는 현업과 준법 담당이 정한다고 원칙 work-prioritization이 열어 둠
      question: 캠페인 후보 전달을 준법 검토 대상으로 둘지 확인이 필요합니다.
      decided: null
      decided_reason: null
information:
  confirmed-plan:
  - campaign
  customer-attributes:
  - party
  consent:
  - consent
  assignment:
  - lead
outputs:
  target-list:
  - campaign
  holdout:
  - campaign-assignment
  selection-log:
  - campaign
  candidate:
  - campaign
information_change:
  confirmed-plan:
    current: 캠페인의 목적과 대상 조건과 기간이 캠페인 관리 도구에 등록돼 있을 것으로 봄 (가설)
    difference: 검증 기준(비교 집단 비율과 관찰 기간)과 판이 붙은 확정본을 받음
  customer-attributes:
    current: 대상 조건에 쓰는 고객 특성과 보유 계약 정보가 고객 관리 시스템에 있을 것으로 봄 (가설)
  consent:
    current: 마케팅 동의와 수신 거부가 고객 단위로 있을 것으로 봄 (가설). 목적·채널별로 나뉘는지는 회사별 확인 전
  assignment:
    current: 계약고객의 담당 설계사와 가망고객의 배정 상태가 있을 것으로 봄 (가설)
judgments:
  information:
    confirmed-plan:
      value: 기존 고도화
      basis: 캠페인 조건 등록은 있던 정보이고 검증 기준과 판이 더해짐
      confidence: 보통
      confidence_note: 지금 등록 항목을 확인하지 못함
      changes_if: 캠페인 조건이 도구에 등록되지 않고 문서로만 있으면 신규
    customer-attributes:
      value: 기존 유지
      basis: 고객 특성과 보유 계약은 고객 관리 시스템의 기본 정보임
      confidence: 보통
      confidence_note: 대상 조건에 쓸 항목의 범위가 확인 전
      changes_if: 조건에 쓸 특성이 시스템에 없으면 해당 항목은 신규
    consent:
      value: 기존 유지
      basis: 마케팅 동의와 수신 거부 기록은 캠페인 대상 추출에 이미 쓰는 정보로 봄
      confidence: 보통
      confidence_note: 목적·채널별로 나뉘는지 확인 전
      changes_if: 동의가 목적·채널별로 나뉘지 않으면 기존 고도화 (Q-target-01)
    assignment:
      value: 기존 유지
      basis: 담당 설계사와 배정 상태는 고객 관리 시스템의 기본 정보임
      confidence: 보통
      confidence_note: 담당이 없는 계약고객의 규모를 모름
      changes_if: 담당 정보가 최신이 아니면 기존 고도화
  implementation:
    value: 애플리케이션
    basis:
      데이터와 맥락: 확정된 조건, 동의, 배정 같은 정형 데이터를 쓴다 (요건 select).
      추론과 업무 흐름: 조건 적용, 비교 집단 배정, 근거 기록, 전달이 정해진 규칙이다. 연락할 순서와 시점은 정하지 않는다 (3절).
      리스크와 안전: 동의와 제외 기준은 같은 사실에 같은 결과가 나와야 한다 (요건 select의 통제 등급).
      비용과 성과: 네 요건 모두 규칙과 앱 기능으로 낸다. LLM 단계가 없다.
    confidence: 높음
    confidence_note: 요건 넷의 실행 수단이 모두 규칙과 앱 기능임
    changes_if: 선정 조건을 자연어로 받아 해석하게 하면 다시 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 들어가면 안 되는 고객이 대상에 듦
  who: 고객 마케팅 운영
  how: 선정 기록에서 적용 기준을 확인해 대상에서 빼고 이미 넘어간 후보를 취소한다. 접촉 추천이 해당 후보를 무효로 처리한다
- wrong: 조건을 충족한 고객이 빠짐
  who: 고객 마케팅 운영
  how: 표본 검수에서 찾아 기준이나 데이터를 고치고 다음 선정에 반영한다
- wrong: 후보의 선정 근거가 고객 상황과 맞지 않음
  who: 담당 설계사
  how: 접촉 추천에서 보류하거나 고치고 이유를 남긴다. 사유의 분포가 성과 검토에 들어간다
cases:
- consent-missing
- duplicate-campaign
- holdout-contacted
- policy-changed-later
- missed-eligible
- no-owner
- corrected-target
```

#underwrite 선심사 요청·결과 정리 기능 명세 (업무 그룹: 설계 효율화 (보조))

```yaml
okf_version: '0.3'
type: Functional Specification
id: underwrite
title: 선심사 요청·결과 정리 기능 명세
status: draft
version: 6
updated: '2026-11-17'
work_group: design-assistance
principles:
- shared-consultation-record
permissions:
- PRM-C13
- PRM-P044
- PRM-P116
- PRM-P118
- PRM-A218
- PRM-A226
- PRM-A227
- PRM-A228
- PRM-A229
- PRM-A230
- PRM-A231
- PRM-A232
- PRM-A233
- PRM-A234
- PRM-A235
- PRM-A236
- PRM-A237
- PRM-A238
- PRM-D009
requirements:
- id: underwrite.prepare
  information:
  - referral-items
  - design-version
  - uw-criteria
  - request-materials
  collaboration:
  - - underwriting-response
    - primary
  - - needs-to-initial-design
    - precheck-required
  outputs:
  - request-draft
  cases:
  - missing-evidence
  - no-prediction
  version: 1
  performer: agent.underwrite
  handoffs:
  - refer
  models:
  - content.preflight-checklist
  change:
    current: 설계사가 선심사 요청 화면에 고지 내용과 사유를 직접 적고 자료를 붙이는 것으로 봄 (가설). 빠진 자료는 심사 담당의 보완 요청을 받고서야 알게 됨.
    difference: 넘겨받은 심사 필요 항목과 가입설계안에서 요청 사유, 필요한 자료, 적용할 인수기준 버전을 모아 요청 초안을 만들고, 기준과 대조해 빠진 자료를 요청 전에 알려 줌. 인수 가능 여부는 적지 않음.
    kpi_path:
    - - application
      - underwriting-evidence
      - 필수 자료, 이관 이유, 인수기준 버전을 요청 전에 갖추므로 검수에서 완결된 이관 초안의 비율이 오른다.
    - - application
      - application-rework
      - 선심사에서 조건을 먼저 확인해 청약 접수 뒤의 자료 보완 요청이 준다.
    - - claims-and-expenses
      - underwriting-handoff
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    - - claims-and-expenses
      - first-application-supplements
      - 이 요건의 지원이 설계사의 실행을 거쳐 이 지표에 닿는다(현장 공동 성과).
    measure: 검수 이관 초안 가운데 필수 자료·이관 이유·인수기준 버전이 갖춰진 비율, 선심사 요청 뒤 보완 요청을 받은 비율.
    needs:
      data:
      - 항목별 선심사 필요 자료 기준
      - 인수기준 버전과 적용일
      - 가입설계안 버전
      control:
      - 병력 같은 민감정보의 조회·첨부 권한과 기록
      - 요청은 설계사 확인 뒤 지정된 시스템으로만 나감
      habit:
      - 선심사가 필요한 사정을 상담 건에 먼저 기록함
    risks:
    - risk: 요청 초안에 인수 가능성을 짐작하는 문장이 들어감
      alternative: 초안은 사실과 자료 목록만 담고 판단 문장을 넣지 않음
    - risk: 민감정보가 필요한 범위 밖까지 붙음
      alternative: 기준이 요구하는 자료만 목록에 올리고 나머지는 설계사가 직접 더함
  judgments:
    class:
      value: 기존 고도화
      basis: 선심사 요청은 있던 절차이고, 건의 맥락에서 사유와 자료를 모아 누락을 미리 찾는 방식이 더해짐.
      confidence: 보통
      confidence_note: 양사 선심사 요청 방식 확인 전
      changes_if: 선심사 절차가 없는 회사나 상품이면 범위에서 빠짐 (Q-underwrite-01)
      impact: 큼
    kpi_path:
      underwriting-evidence:
        value: 근거 있음
        basis: 지표가 이 요건의 산출물인 이관 초안을 직접 검수함.
        confidence: 보통
        confidence_note: 필요 자료 기준의 구조화 수준 확인 전
        changes_if: 필요 자료 기준을 받을 수 없으면 기여 근거 약함
      application-rework:
        value: 기여 근거 약함
        basis: 보완 요청 사유 가운데 선심사로 미리 풀리는 비중을 모름.
        confidence: 낮음
        confidence_note: 보완 사유 통계 없음
        changes_if: 보완 사유의 많은 부분이 인수 조건 확인이면 근거 있음 (Q-underwrite-02)
      underwriting-handoff:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
      first-application-supplements:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 의도 가리기
      criteria:
      - 의도 2
      - 의도 3
      basis: 선심사를 넣을 버전이 여럿일 수 있고 요청은 심사 부서로 나간다.
      confidence: 보통
      confidence_note: 선심사를 가입설계안 화면에서만 시작하는지 확인 전
      changes_if: 화면에서만 시작하면 필요 없음으로 둔다.
  questions:
  - id: Q-underwrite-01
    kind: 확인
    company: 회사별
    to: 현업
    text: 선심사를 어떤 상품과 조건에서 운영하는지, 설계사가 요청하는 화면과 필요한 자료 기준이 문서로 있는지 확인이 필요합니다.
    status: 열림
  - id: Q-underwrite-02
    kind: 확인
    company: 회사별
    to: 현업
    text: 선심사 요청 뒤 보완 요청을 받는 비율과 주된 사유를 확인할 자료가 있습니까?
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 선심사 요청 화면 앞에 자료 정리를 더함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: LLM 판단
      confidence: 보통
      basis: '데이터와 맥락: 상담 진술, 가입설계안, 기준 문서를 함께 읽음. 추론과 업무 흐름: 심사 항목에 따라 필요한 자료가 달라짐. 리스크와 안전: 인수 판단을 하지 않고 요청은 설계사가 확인. 비용과 성과: 자료 기준이 표로 닫혀 있으면 규칙으로 충분'
      question: 항목별 필요 자료 기준이 표로 정리돼 있는지 확인하면 정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 요청 시 실시간
      confidence: 보통
      basis: 심사 필요 항목이 넘어오고 설계사가 준비를 요청할 때 (4절)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 대화
      confidence: 보통
      basis: 가입설계 흐름 안에서 이어짐
      question: 선심사 요청 화면에서 시작하는 진입도 두는지 확인이 필요합니다.
      decided: null
      decided_reason: null
    human:
      value: 제안 후 승인
      confidence: 높음
      basis: '리스크와 안전: 설계사가 요청 내용과 첨부 자료를 확인 (work-groups notes)'
      question: null
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 병력 같은 민감정보를 다룸
      question: 선심사 자료 정리에 쓰는 민감정보의 동의와 보관 기준을 준법 담당이 확인해야 합니다.
      decided: null
      decided_reason: null
- id: underwrite.submit
  information:
  - design-version
  uses_outputs:
  - request-draft
  collaboration:
  - - underwriting-response
    - primary
  outputs:
  - request-record
  cases:
  - no-authority
  version: 1
  performer:
  - 사람
  - app.underwriting-system
  handoffs: []
  change:
    current: 설계사가 요청 내용과 첨부 자료를 확인하고, 권한과 필요한 승인이 확보되면 지정된 선심사 시스템으로 요청하는 것으로 봄 (가설). 이번에도 요청은 설계사가 그 시스템에서 함.
  judgments:
    class:
      value: 기존 유지
      basis: 공식 요청은 설계사가 지정된 시스템으로 하는 일이고 방식이 달라지지 않음.
      confidence: 보통
      confidence_note: 선심사 요청 절차는 고객사 확인 전
      changes_if: 없음. 요청 기록을 상담 건에 연결하는 연계가 가능한지만 확인 (Q-underwrite-03)
      impact: 작음
  questions:
  - id: Q-underwrite-03
    kind: 확인
    company: 회사별
    to: IT
    text: 선심사 요청과 진행 상태를 선심사 시스템에서 받아 상담·가입설계 건에 연결하는 연계가 가능한지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 공식 요청은 설계사가 지정된 시스템으로 하는 일이고 방식이 달라지지 않음.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공식 원장 기록
      basis: 선심사 요청은 심사 시스템에 남는 공식 접수다.
- id: underwrite.link-response
  information:
  - official-response
  - design-version
  uses_outputs:
  - request-record
  collaboration:
  - - underwriting-response
    - official-response
  - - login-resume
    - pending-underwriting
  outputs:
  - response-link
  cases:
  - pending-not-approved
  - conditional-reply
  - unmatched-reply
  version: 1
  performer:
  - app.underwriting-system
  - agent.underwrite
  handoffs:
  - underwrite
  change:
    current: 선심사 회신은 선심사 시스템 화면이나 알림으로 오고, 설계사가 읽고 가입설계에 손으로 반영하는 것으로 봄 (가설). 회신이 어느 설계안 버전에 대한 것인지는 설계사가 기억함.
    difference: 공식 회신의 출처, 대상, 적용 범위를 확인해 요청했던 상담·가입설계 건과 버전에 연결하고, 조건과 추가 요청을 항목으로 정리해 설계안 조정·비교와 입력 확인에 넘김. 회신 대기는 승낙으로 표시하지 않음.
    kpi_path:
    - - application
      - underwriting-evidence
      - 회신이 요청과 같은 건과 버전에 연결돼 이관 기록의 사유·근거·버전이 끊기지 않는다.
    - - claims-and-expenses
      - underwriting-handoff
      - 이 요건이 내는 산출물을 이 지표가 직접 잰다.
    measure: 공식 회신 가운데 요청한 건과 버전에 올바르게 연결된 비율, 회신 도착부터 설계사가 조건을 확인한 시각까지의 시간.
    needs:
      data:
      - 선심사 요청 식별자와 대상 설계안 버전
      - 공식 회신 원문과 적용 범위
      control:
      - 공식 경로로 온 회신만 연결
      - 요약보다 원문이 기준임을 표시
      - 대기·조건부·회신 완료 상태 구분
      habit:
      - 회신 요약만 읽지 않고 조건 원문을 확인함
    risks:
    - risk: 다른 건이나 지난 버전에 회신이 연결됨
      alternative: 요청 식별자와 버전이 맞지 않으면 연결하지 않고 설계사에게 확인을 요청함
    - risk: 요약이 조건을 빠뜨리거나 승낙처럼 읽힘
      alternative: 조건과 추가 요청을 원문 문장과 나란히 보여 주고 상태 표시는 공식 값만 씀
  judgments:
    class:
      value: 기존 고도화
      basis: 회신 조회는 선심사 시스템에 있던 기능이고, 건과 버전에 연결하고 조건을 항목으로 정리해 넘기는 부분이 더해짐.
      confidence: 보통
      confidence_note: 회신 형식과 연계 수준 확인 전
      changes_if: 회신이 정형 코드로만 오면 요약이 필요 없어 연결만 남음 (Q-underwrite-04)
      impact: 보통
    kpi_path:
      underwriting-evidence:
        value: 근거 있음
        basis: 지표가 공식 회신을 해당 건에 연결하는 일을 이 기능의 기여로 적음.
        confidence: 보통
        confidence_note: 연계 가능 여부 확인 전
        changes_if: 회신을 받아 올 연계가 없으면 기여 근거 약함
      underwriting-handoff:
        value: 근거 있음
        basis: 기존 연결 KPI 칸(metrics)에 있던 지표를 정본 칸으로 옮김(106 결정 2).
        confidence: 보통
        confidence_note: 경로 문장은 옮기면서 붙인 것이고 지표 정의는 확인 전
        changes_if: 지표의 산식과 책임 구분이 확정되면 경로를 다시 봅니다.
    front_door:
      value: 다음 행동 제안
      criteria:
      - 다음 1
      - 다음 2
      - 다음 3
      basis: 회신이 오면 조건을 보고 조정하는 것이 다음 단계이고 회신 기한이 걸려 있다.
      confidence: 보통
      confidence_note: 회신이 설계사에게 어떻게 오는지 확인 전
      changes_if: 회신 화면이 조정으로 바로 이어지면 제안을 뺀다.
  questions:
  - id: Q-underwrite-04
    kind: 확인
    company: 회사별
    to: IT
    text: 선심사 회신이 정형 코드로 오는지 심사 담당의 자유 문장으로 오는지, 회신에 요청 식별자와 대상 설계안 정보가 붙는지 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 기존 시스템 개선
      confidence: 보통
      basis: 선심사 시스템의 회신을 상담·가입설계 건에 연결함 (5절)
      question: null
      decided: null
      decided_reason: null
    mode:
      value: 일반 애플리케이션
      confidence: 낮음
      basis: '데이터와 맥락: 식별자가 붙은 회신의 연결은 정형 대조. 추론과 업무 흐름: 회신 조건이 자유 문장이면 항목 정리에 맥락 해석이 필요. 리스크와 안전: 잘못 연결하면 틀린 조건으로 가입설계가 진행되므로 고정 대조가 안전. 비용과 성과: 연결은 싸고 요약만 필요할 때
        씀'
      question: 회신 형식(Q-underwrite-04)을 확인하면 요약 단계의 방식을 정할 수 있습니다.
      decided: null
      decided_reason: null
    timing:
      value: 이벤트 즉시
      confidence: 보통
      basis: 공식 회신이 도착할 때. 연결되지 않은 회신은 로그인 때 다시 확인 (협업 요건 login-resume)
      question: null
      decided: null
      decided_reason: null
    entry:
      value: 서비스
      confidence: 보통
      basis: 선심사 시스템의 회신이 계기
      question: null
      decided: null
      decided_reason: null
    human:
      value: 자동 실행
      confidence: 보통
      basis: '리스크와 안전: 식별자와 버전이 일치하는 회신의 연결은 되돌릴 수 있는 내부 기록. 일치하지 않으면 설계사 확인으로 돌림'
      question: 일치하지 않는 회신을 누가 확인할지 정해야 합니다.
      decided: null
      decided_reason: null
    control:
      value: 준법 검토 필요
      confidence: 보통
      basis: 심사 회신에 민감정보가 들어 있음
      question: null
      decided: null
      decided_reason: null
    split:
    - step: 회신과 상담·가입설계 건 연결
      mode: 일반 애플리케이션
    - step: 조건과 추가 요청 정리
      mode: LLM 판단
- id: underwrite.preflight-condition
  information:
  - official-response
  - design-version
  - application-status
  collaboration:
  - - application-preflight
    - pre-underwriting-condition
  outputs:
  - condition-check
  cases:
  - expired-response
  version: 1
  performer: rule.underwriting-condition
  handoffs: []
  models:
  - content.preflight-checklist
  change:
    current: 청약을 준비할 때 설계사가 선심사 회신의 조건과 유효 기간이 확정한 설계안과 맞는지 직접 확인하는 것으로 봄 (가설). 청약 사전점검은 후보 기능이고 공식 청약 제출은 이 명세 밖의 별도 업무임.
  judgments:
    class:
      value: 기존 유지
      basis: 회신 조건과 설계안의 대조는 정해진 항목의 비교이고, 청약 사전점검의 범위가 정해지기 전이라 지금 방식을 그대로 둠.
      confidence: 낮음
      confidence_note: 청약 사전점검이 후보 기능이고 범위 확인 전
      changes_if: 청약 사전점검이 범위에 들어오면 대조를 자동으로 하는 기존 고도화 (Q-underwrite-05)
      impact: 보통
  questions:
  - id: Q-underwrite-05
    kind: 확인
    company: 회사별
    to: 현업
    text: 청약 시스템이 선심사 결과를 참조해 조건과 유효 기간을 확인합니까? 청약 전 점검표에 선심사 조건 항목이 있는지도 확인이 필요합니다.
    status: 열림
  classification:
    scope:
      value: 현행 유지
      confidence: 보통
      basis: '현행 유지의 뜻(분류 틀 1절: 업무 규칙과 기능이 그대로이고 새 SFA에서 같은 기능을 제공함)에 따라 다시 봄. 회신 조건과 설계안의 대조는 정해진 항목의 비교이고, 청약 사전점검의 범위가 정해지기 전이라 지금 방식을 그대로 둠.'
      question: null
      decided: null
      decided_reason: null
    mode:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    timing:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    entry:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    human:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    control:
      value: null
      confidence: null
      basis: null
      question: null
      decided: null
      decided_reason: null
    outside_agent:
      reason: 공통 통제
      basis: 청약 전에 선심사 조건을 대조하는 일은 건너뛸 수 없는 확인이다.
information:
  referral-items:
  - uw
  design-version:
  - quote
  uw-criteria:
  - rule
  request-materials:
  - uw
  official-response:
  - uw
  application-status:
  - application
outputs:
  request-draft:
  - uw
  request-record:
  - uw
  response-link:
  - uw
  condition-check:
  - uw
information_change:
  referral-items:
    current: 선심사가 필요한 조건은 인수기준에 따라 시스템이나 설계사가 가려냄 (가설).
    difference: 가입설계 입력·가입 조건 확인이 해당 항목과 기준 근거를 넘김.
  design-version:
    current: 선심사 요청이 어느 설계안에 대한 것인지는 설계사가 기억하거나 요청서에 적음 (가설).
    difference: 요청과 회신을 설계안 버전에 연결함.
  uw-criteria:
    current: 인수기준과 선심사에 필요한 자료 기준은 승인된 문서로 관리함 (가설).
  request-materials:
    current: 고지 내용과 검진 결과 같은 자료는 설계사가 고객에게 받아 요청 화면에 붙임 (가설).
  official-response:
    current: 공식 회신은 선심사 시스템 화면이나 알림으로 옴 (가설).
    difference: 회신을 요청한 건과 버전에 연결하고 조건을 항목으로 정리함.
  application-status:
    current: 청약의 제출 자료와 보완 상태는 청약 시스템에 있음 (가설).
judgments:
  information:
    referral-items:
      value: 기존 유지
      basis: 승인된 인수기준의 판정.
      confidence: 보통
      confidence_note: 선심사 대상 기준의 구현 방식 확인 전
      changes_if: 설계사가 문서를 보고 가려내고 있으면 기존 고도화
    design-version:
      value: 기존 고도화
      basis: 설계안은 있던 정보이고 선심사 요청·회신과 버전의 연결이 더해짐.
      confidence: 보통
      confidence_note: 선심사 시스템이 설계안 번호를 받는지 확인 전
      changes_if: 요청에 설계안 번호가 이미 붙으면 기존 유지
    uw-criteria:
      value: 기존 유지
      basis: 승인된 기준 문서.
      confidence: 보통
      confidence_note: 기준의 구조화 수준 확인 전
      changes_if: 기준이 사람마다 다르게 운영되면 기준 정리가 먼저 필요
    request-materials:
      value: 기존 유지
      basis: 선심사 요청의 첨부 자료.
      confidence: 보통
      confidence_note: 자료를 받는 경로 확인 전
      changes_if: 자료를 Project W로 받게 되면 수집 방식이 달라짐
    official-response:
      value: 기존 고도화
      basis: 회신은 있던 정보이고 건에 연결된 조건 항목이 더해짐.
      confidence: 낮음
      confidence_note: 회신 형식 확인 전
      changes_if: 회신이 정형 항목으로 오면 연결만으로 충분
    application-status:
      value: 기존 유지
      basis: 공식 청약 시스템의 정보.
      confidence: 보통
      confidence_note: 청약 사전점검의 범위 확인 전
      changes_if: 청약 사전점검이 범위에 들어오면 조회 범위가 늘어남
  implementation:
    value: LLM을 쓰는 워크플로
    basis:
      데이터와 맥락: 선심사 대상 항목, 고객에게 받은 자료, 인수기준을 쓴다 (요건 prepare).
      추론과 업무 흐름: 자료 정리, 설계사 확인 뒤 요청, 회신 연결, 조건 대조의 순서가 정해져 있다 (4절).
      리스크와 안전: 인수 가능 여부를 판단하거나 예상하지 않는다. 요청은 설계사가 확인한 뒤에 나간다 (3절 하지 않는 것).
      비용과 성과: 요청 자료와 회신 조건을 정리하는 단계만 LLM이 맡는다.
    confidence: 보통
    confidence_note: 회신을 받는 경로와 형식을 모름
    changes_if: 회신이 정형 데이터로 오면 애플리케이션으로 본다.
    impact: 보통
    decided: null
    decided_reason: null
correction:
- wrong: 요청 초안의 사유나 자료 목록
  who: 담당 설계사
  how: 요청 전에 초안을 고친다. 요청은 설계사가 확인한 내용으로만 나간다.
- wrong: 회신이 다른 건이나 지난 버전에 연결됨
  who: 담당 설계사
  how: 연결을 끊고 맞는 건을 고른다. 끊은 이유와 시각이 남고 그 회신으로 만든 수정안은 다시 확인할 대상으로 표시된다.
- wrong: 회신 요약이 원문과 다름
  who: 담당 설계사와 기능 운영 담당
  how: 원문을 기준으로 요약을 고친다. 운영 담당이 표본 검수에서 원문과 요약을 대조한다.
cases:
- missing-evidence
- no-prediction
- no-authority
- pending-not-approved
- conditional-reply
- unmatched-reply
- expired-response
```
