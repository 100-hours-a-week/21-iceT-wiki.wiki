<h1>1. 개요</h1>
<p><strong>Koco 프로젝트</strong>는 챗봇, 해설 페이지, 문제 관리 기능이 유기적으로 연결된 구조입니다.</p>
<p>개발 및 배포 과정에서 발생할 수 있는 <strong>휴먼 에러</strong>, <strong>속도 저하</strong>, <strong>협업 비효율성</strong> 문제를 해결하고자 <strong>CI(지속적 통합) 파이프라인</strong>을 구축했습니다.</p>
<hr>
<h1>2. 도입 배경</h1>
<h2>(1) 휴먼 에러 감소</h2>
<ul>
<li>수작업 실수로 인한 서비스 장애 위험 존재</li>
<li>CI 도입 이전: 배포 10회 중 3회(30%) 오류 발생</li>
<li>자동화된 테스트 및 빌드를 슬랙 알림을 통해 휴먼 에러를 직접 확인 할 수 있도록</li>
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

## (4) GitHub Actions의 장점

- 별도 서버 필요 없음
- GitHub에 push/pull_request 등 이벤트 트리거 연동 쉬움
- YAML로 간결하게 작성
- Actions 마켓플레이스 덕분에 다양한 액션 재사용 가능
- 소규모/개인/스타트업에 최적

---

## (5) Jenkins의 장점

- 어떤 저장소(GitHub, GitLab, Bitbucket 등)도 자유롭게 연동 가능
- 빌드, 배포, 테스트를 자유자재로 조합 가능
- 플러그인, Groovy 스크립트로 커스터마이징 무제한 가능
- 자체 인프라라서 보안, 권한 제어 가능


우리가 직접 할 때 (Jenkins) | GitHub Actions 쓸 때
-- | --
서버를 사고(EC2), OS를 설치하고, Jenkins를 설치하고, 서버를 모니터링하고 | GitHub에 코드 올리면 바로 알아서 가상 서버가 생김
장애 나면 직접 서버 복구해야 함 | 알아서 새 서버에 재시작
디스크 공간, CPU 관리 필요 | GitHub가 알아서 서버 상태 관리


[CI/CD 도구 예시: Jenkins와 GitHub Actions 비교](https://velog.io/@ouk/CICD-%EB%8F%84%EA%B5%AC%EC%98%88-Jenkins-GitHub-Actions%EC%9D%98-%EB%B9%84%EA%B5%90%EC%99%80-%EC%84%A0%ED%83%9D-%EA%B8%B0%EC%A4%80%EC%9D%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)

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
- 기능별 브랜치, develop에서 뻗어 나와서 기능 개발<br>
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

### 흐름 예시
- `develop` 브랜치에서 `feature/login` 브랜치를 만든다.
- 로그인 기능을 개발하고 `develop`에 PR(Pull Request)로 합친다.
- 여러 기능(feature)이 모인 `develop` 브랜치에서 통합 테스트를 한다.
- 테스트 통과 후 `main`에 PR을 만들어 최종 배포한다.
- 운영 중 문제가 생기면 `hotfix/fix-login-bug` 브랜치를 만들어 긴급 수정 후 바로 `main`에 병합한다.

<h2>(2) 주요 파이프라인 흐름</h2>
<ol>
<li><strong>Checkout</strong>: 저장소 코드 가져오기</li>
<li><strong>정적 분석(Lint)</strong>
<ul>
<li>FE: Prettier</li>
<li>BE: Checkstyle</li>
<li>AI: flake8</li>
<li>린트 검사란? 코드 스타일을 자동으로 검사해서, 보기 좋고 규칙에 맞게 쓰였는지 체크하는 것</li>
</ul>
</li>
<li><strong>단위 테스트(Unit Test)</strong>
<ul>
<li>FE: Jest</li>
<li>BE: JUnit5</li>
<li>AI: pytest</li>
<li> 단위 테스트란? 하나의 기능(또는 하나의 함수)을 독립적으로 잘 동작하는지 검증하는 테스트 </li>
</ul>
</li>
<li><strong>통합 테스트(선택 사항)</strong>
<ul>
<li>FE: Cypress/ 웹사이트를 실제 브라우저처럼 자동 조작하면서 전체 플로우가 잘 되는지 테스트</li>
<li>BE: Spring 환경 통합 테스트/ Spring 서버를 띄운 상태에서 API가 잘 작동하는지 테스트</li>
<li>AI: FastAPI 통합 테스트/ FastAPI 서버를 띄우고, API들이 문제 없이 작동하는지 검증</li>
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
<img width="1420" alt="image" src="https://github.com/user-attachments/assets/fd8517a2-0483-4a89-a0f2-633ad033a1e6" />
<h2>(5) 빌드 성공 조건</h2>
<ul>
<li>모든 Lint 통과</li>
<li>모든 Unit Test 통과</li>
<li>(선택) 통합 테스트 성공</li>
<li>테스트 커버리지 80% 이상 달성 권장</li>
</ul>

<h1>5. CI 결과 활용 방안</h1>

<h2>(1) GitHub Actions 결과 확인</h2>
<ul>
<li>
<p>PR(Pull Request)이나 Push가 발생하면 GitHub Actions가 자동으로 실행됩니다.</p>
</li>
<li>
<p>Actions 결과는 GitHub 저장소의 <strong>Actions 탭</strong>이나,</p>
<p><strong>PR 화면 &gt; Checks 탭</strong>에서 바로 확인할 수 있습니다.</p>
</li>
</ul>

위치 | 확인할 수 있는 정보
-- | --
Actions 탭 | 전체 Workflow 실행 결과(성공/실패)
PR 화면 | 해당 PR에 연결된 Lint, Unit Test, Integration Test 결과


<p><strong>→ 실패한 경우 실패한 스텝, 에러 로그까지 바로 확인할 수 있어 빠른 디버깅 가능.</strong></p>
<hr>
<h2>(2) Discord 알림 연동</h2>
<blockquote>
<p>빌드 성공/실패 결과를 Discord 채널로 자동 알림 보내기</p>
</blockquote>
<h3>연동 방법</h3>
<ol>
<li>
<p>Discord에서 Webhook URL을 생성합니다.</p>
<p>(설정 &gt; 통합 &gt; Webhook 생성)</p>
</li>
<li>
<p>GitHub Actions Workflow에 Webhook 알림 추가합니다.</p>
</li>
</ol>
<h3>간단한 예시 (yml 추가 부분)</h3>
<pre><code class="language-yaml">
- name: Discord Notification
  if: failure() || success()
  uses: Ilshidur/action-discord@master
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    message: 'CI 빌드 결과: ${{ job.status }} (브랜치: ${{ github.ref }})'

</code></pre>
<ul>
<li><code>secrets.DISCORD_WEBHOOK</code>는 GitHub Secrets에 Webhook URL을 저장해서 관리합니다.</li>
<li>빌드 성공/실패 여부에 따라 Discord 채널에 자동 메시지 전송됩니다.</li>
</ul>
<p><strong>→ CI 실패나 성공을 팀원 전체가 실시간으로 빠르게 인지할 수 있습니다.</strong></p>
<hr>
<h2>(3) 빌드 배지 표시 (<a href="http://README.md">README.md</a>)</h2>
<blockquote>
<p>CI 빌드 상태를 프로젝트 대표 화면(README)에 시각적으로 표시</p>
</blockquote>
<h3>배지 코드 예시 (README.md에 추가)</h3>
<pre><code class="language-markdown">
![CI](&lt;https://github.com/your-org/your-repo/actions/workflows/ci.yml/badge.svg&gt;)

</code></pre>
<ul>
<li>your-org: GitHub 조직명 또는 사용자명</li>
<li>your-repo: GitHub 저장소명</li>
<li>ci.yml: 사용 중인 GitHub Actions 워크플로 파일명</li>
</ul>
<h3>효과</h3>
<ul>
<li>빌드가 통과하면 초록색 배지</li>
<li>빌드가 실패하면 빨간색 배지</li>
<li>누구나 저장소 첫 화면에서 프로젝트 상태를 바로 확인할 수 있음</li>
</ul>
