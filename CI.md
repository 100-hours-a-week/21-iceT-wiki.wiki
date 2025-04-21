<h1>1. 개요</h1>
<p><strong>Koco 프로젝트</strong>는 챗봇, 해설 페이지, 문제 관리 기능이 유기적으로 연결된 구조입니다.</p>
<p>개발 및 배포 과정에서 발생할 수 있는 <strong>휴먼 에러</strong>, <strong>속도 저하</strong>, <strong>협업 비효율성</strong> 문제를 해결하고자 <strong>CI(지속적 통합) 파이프라인</strong>을 구축했습니다.</p>
<hr>
<h1>2. 도입 배경</h1>
<h2>(1) 휴먼 에러 감소</h2>
<ul>
<li>수작업 실수로 인한 서비스 장애 위험 존재</li>
<li>CI 도입 이전: 배포 10회 중 3회(30%) 오류 발생</li>
<li>자동화된 테스트 및 빌드를 통해 휴먼 에러 근본 차단</li>
</ul>
<h2>(2) 속도 개선</h2>
<ul>
<li>기존: 로컬 빌드 → 테스트 → 배포 준비까지 약 30분 이상 소요</li>
<li>반복 수정 시 1시간 이상 낭비</li>
<li>CI 도입 이후: 테스트 및 빌드 5~10분 이내 완료</li>
<li>평균 작업 시간 70% 감소, 개발 생산성 향상</li>
</ul>
<h2>(3) 반복 작업 자동화</h2>
<ul>
<li>기존: 로컬 빌드, 수동 테스트, 서버 파일 전송 및 재시작 반복</li>
<li>CI 적용 이후: 코드 Push만으로 자동 빌드 및 테스트 수행</li>
<li>주 10회 이상 반복되던 수동 작업 완전 제거</li>
</ul>
<h2>(4) 안전성 및 효율성 확보</h2>
<ul>
<li>기존: SCP/SSH 기반 수작업 배포로 보안 및 운영 위험 존재</li>
<li>CI 도입 이후: 서버 접근 없이 코드 기반 검증, 보안성 및 효율성 향상</li>
</ul>
<h2>(5) 협업 향상</h2>
<ul>
<li>PR 생성 시 일관된 테스트 및 품질 검증 자동화</li>
<li>PR당 리뷰 시간 20분 이상 단축</li>
<li>테스트 실패율 40% → 5% 이하로 개선</li>
</ul>
<hr>
<h1>3. CI 도구 선택</h1>
<h2>(1) GitHub Actions를 선택한 이유</h2>
<ul>
<li><strong>GitHub 저장소 연동 최적화</strong>: <code>.github/workflows/*.yml</code> 설정만으로 바로 사용 가능</li>
<li><strong>가볍고 빠른 초기 설정</strong>: Jenkins처럼 별도 서버 필요 없음</li>
<li><strong>비용 효율</strong>: Public 저장소 무료, Private 저장소도 월 2,000분 무료</li>
<li><strong>500mb / 2000분(월) 무료 사용량 기준으로 5분의 ci 속도를 가정. 하루에 10회씩 커밋 테스트를 실행해도 여유로우므로, 초기 프로젝트 진행 중 크레딧이 모자라지 않을 것으로 추산.</li>
<li><strong>풍부한 생태계와 문서</strong>: 다양한 예제와 템플릿 제공</li>

</ul>
<h2>(2) SVN 대신 GitHub를 선택한 이유</h2>
<ul>
<li>Koco는 기능 단위 개발·병합이 많은 프로젝트</li>
<li>Git은 분산형 버전 관리로 기능 브랜치 개발에 최적화</li>
<li>SVN은 브랜치 생성·병합이 무겁고 협업 효율이 낮아 부적합</li>
<li><strong>브랜치 전략</strong>: <code>feature/*</code> → <code>develop</code> → <code>main</code></li>
</ul>
<h2>(3) 다른 CI 도구를 사용하지 않은 이유</h2>

도구 | 장점 | 단점 | 부적합 이유
-- | -- | -- | --
Jenkins | 오픈소스, 유연성 | 설치·운영 부담 큼 | 단일 EC2에 Jenkins는 과함
Travis CI | GitHub 연동 쉬움 | 느린 속도, 요금제 제약 | 무료 플랜 운영 불가
CircleCI | 빠른 빌드 | 복잡한 YAML 구조 | 과복잡
GitLab CI | GitLab 통합 | GitHub 연동 불편 | 부적합
Bitbucket Pipelines | Bitbucket 최적화 | 기능 제한 | GitHub 사용 중


<hr>
<h1>4. 파이프라인 구성</h1>

<h2>(1) 브랜치 운영 흐름</h2>

<table>
<thead>
<tr>
<th>브랜치</th>
<th>목적</th>
<th>특징</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>feature/*</code></td>
<td>빠른 개발 속도 중시</td>
<td>
- 기능 개발 집중<br>
- Lint 및 Unit Test 생략 가능<br>
- 빠른 피드백과 기능 완성 목표
</td>
</tr>
<tr>
<td><code>develop</code></td>
<td>통합 시나리오 검증</td>
<td>
- 여러 feature 병합 후 통합 테스트<br>
- 시나리오 기반 테스트 및 버그 수정<br>
- Release 대상 검증
</td>
</tr>
<tr>
<td><code>main</code></td>
<td>빌드 및 아티팩트 생성</td>
<td>
- 운영 반영용 브랜치<br>
- 최종 빌드 및 결과물(아티팩트) 생성<br>
- 테스트 통과 및 품질 검증 완료 코드만 병합
</td>
</tr>
</tbody>
</table>
<ul>
  <li><code>feature/*</code>: 기능 개발
    <ul>
      <li>기능 단위로 <code>feature/기능명</code> 브랜치 생성</li>
      <li>PR 생성 시 Lint 및 Unit Test 자동 수행</li>
      <li><strong>PR 승인 요건</strong>:
        <ul>
          <li>모든 Lint 통과</li>
          <li>모든 Unit Test 통과</li>
          <li>리뷰어 1명 이상 승인</li>
        </ul>
      </li>
    </ul>
  </li>
<br>
  <li><code>develop</code>: 통합 테스트
    <ul>
      <li>여러 <code>feature/*</code> 브랜치를 병합하여 통합 테스트 진행</li>
      <li><strong>Integration Test 수행</strong>:
        <ul>
          <li>FE: Cypress</li>
          <li>BE: Spring 환경 통합 테스트</li>
          <li>AI: FastAPI 통합 테스트</li>
        </ul>
      </li>
      <li>통합 테스트 실패 시 운영 반영 금지 및 수정 후 재검증</li>
    </ul>
  </li>
<br>
  <li><code>main</code>: 운영 반영 (최종 릴리즈)
    <ul>
      <li><code>develop</code> 브랜치로부터 Release PR 생성</li>
      <li>최종 빌드 및 전체 테스트 (Lint + Unit Test + Integration Test) 수행</li>
      <li><strong>운영 반영 요건</strong>:
        <ul>
          <li>모든 Lint, Unit Test, Integration Test 통과</li>
          <li>테스트 커버리지 80% 이상 권장</li>
        </ul>
      </li>
    </ul>
  </li>
<br>
  <li><code>hotfix/*</code>: 긴급 수정
    <ul>
      <li><code>main</code> 브랜치로부터 <code>hotfix/이슈명</code> 브랜치 생성</li>
      <li>수정 완료 후 <code>main</code> 브랜치에 PR 병합 및 운영 반영</li>
      <li>운영 반영 후 <code>develop</code> 브랜치로도 merge-back 수행</li>
      <li><strong>긴급 수정 요건</strong>:
        <ul>
          <li>Lint 통과 및 핵심 Unit Test 성공 필수</li>
          <li>가능 시 간단한 Integration Test 수행 권장</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>

<h2>(2) 주요 파이프라인 흐름</h2>
<ol>
<li><strong>Checkout</strong>: 저장소 코드 가져오기</li>
<li><strong>정적 분석(Lint)</strong>
<ul>
<li>FE: Prettier</li>
<li>BE: Checkstyle</li>
<li>AI: flake8</li>
</ul>
</li>
<li><strong>단위 테스트(Unit Test)</strong>
<ul>
<li>FE: Jest</li>
<li>BE: JUnit5</li>
<li>AI: pytest</li>
</ul>
</li>
<li><strong>통합 테스트(선택 사항)</strong>
<ul>
<li>FE: Cypress</li>
<li>BE: Spring 환경 통합 테스트</li>
<li>AI: FastAPI 통합 테스트</li>
</ul>
</li>
<li><strong>테스트 커버리지 목표</strong>: 80% 이상 권장</li>
<li><strong>결과 활용</strong>: GitHub Checks 확인 및 알림 전송</li>
</ol>
<h2>(3) <code>.github/workflows/ci.yml</code> 주요 구조</h2>
<pre><code class="language-yaml">

name: CI Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'
      - uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      # Install dependencies and run Lint/Test per service...

</code></pre>
<h2>(4) 파이프라인 흐름도</h2>
<p>(이미지 참고)</p>
<img width="441" alt="image" src="https://github.com/user-attachments/assets/c118f998-ae1c-4f36-aa29-be95065fca4d" />
<h2>(5) 빌드 성공 조건</h2>
<ul>
<li>모든 Lint 통과</li>
<li>모든 Unit Test 통과</li>
<li>(선택) 통합 테스트 성공</li>
<li>테스트 커버리지 80% 이상 달성 권장</li>
</ul>
<hr>
<h1>5. CI 결과 활용 방안</h1>
<ul>
<li>GitHub PR에 자동 코멘트 생성</li>
<li>실패 시 Slack/Email 알림 발송 (옵션)</li>
<li>README.md에 빌드 상태 배지 자동 표시</li>
</ul>