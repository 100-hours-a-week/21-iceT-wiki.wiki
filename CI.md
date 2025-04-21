<h1>2단계: CI(지속적 통합) 파이프라인 구축 설계</h1>
<h2>1) 휴먼 에러 감소</h2>
<p>&quot;Koco&quot;는 챗봇, 해설 페이지, 문제 관리 기능이 유기적으로 연결된 구조입니다.</p>
<p><strong>수작업 실수</strong>가 전체 서비스 오류로 이어질 수 있는 리스크가 존재했습니다.</p>
<ul>
<li>CI 도입 이전: 배포 10회 중 약 3회(30%) 테스트 누락/잘못된 파일 업로드로 오류 발생</li>
<li>자동화된 테스트 및 빌드를 통해 <strong>휴먼 에러를 근본적으로 차단</strong>할 수 있게 되었습니다.</li>
</ul>
<hr>
<h2>2) 속도 개선</h2>
<p>기존에는 로컬 빌드 → 테스트 → 배포 준비까지 <strong>약 30분 이상 소요</strong>되었고,</p>
<p>반복 수정 시 <strong>1시간 이상 낭비</strong>되는 경우도 많았습니다.</p>
<ul>
<li>GitHub Actions 기반 CI 도입 이후, <strong>테스트 및 빌드 5~10분 이내 완료</strong></li>
<li>평균 작업 시간이 <strong>70% 감소</strong>하여 개발 생산성이 대폭 향상되었습니다.</li>
</ul>
<hr>
<h2>3) 반복 작업 자동화</h2>
<p>이전에는 개발자가 직접:</p>
<ul>
<li>로컬 빌드</li>
<li>수동 테스트</li>
<li>서버 파일 전송</li>
<li>서버 수동 재시작</li>
</ul>
<p>을 반복해야 했습니다.</p>
<ul>
<li>CI 적용 이후에는 <strong>코드 Push만으로 자동 빌드·테스트가 수행</strong></li>
<li>주 10회 이상 반복되던 <strong>수동 작업을 완전히 제거</strong>했습니다.</li>
</ul>
<hr>
<h2>4) 안전성 및 효율성 확보</h2>
<p>기존에는 SCP/SSH 기반 수작업 배포로 인해:</p>
<ul>
<li>실서버 접근 권한 노출</li>
<li>운영 환경 오염 위험</li>
<li>권한 충돌</li>
</ul>
<p>등의 문제가 있었습니다.</p>
<ul>
<li>CI 파이프라인 도입 이후, <strong>서버 접근 없이 코드 기반 자동 검증</strong> 가능</li>
<li>보안성과 효율성 모두 향상되었습니다.</li>
</ul>
<hr>
<h2>5) 협업 향상</h2>
<p>PR 생성 시 <strong>일관된 테스트와 품질 검증이 자동 수행</strong>되어:</p>
<ul>
<li>팀원 간 코드 품질 기준 차이 해소</li>
<li>PR당 평균 리뷰 시간 <strong>20분 이상 단축</strong></li>
<li>테스트 실패율 <strong>약 40% → 5% 이하</strong>로 개선</li>
</ul>
<hr>
<h1>GitHub Actions를 CI 도구로 선택한 이유</h1>
<ol>
<li><strong>GitHub 저장소 연동 최적화</strong>
<ul>
<li>별도 연동 없이 바로 <code>.github/workflows/*.yml</code> 설정만으로 자동화 가능</li>
</ul>
</li>
<li><strong>가볍고 빠른 초기 설정</strong>
<ul>
<li>Jenkins처럼 별도 서버 필요 없이 단일 EC2에서도 손쉽게 운영 가능</li>
</ul>
</li>
<li><strong>비용 효율</strong>
<ul>
<li>public 저장소 무료 / private 저장소도 월 2,000분 무료</li>
<li>소규모 프로젝트에서는 추가 비용 없이 운영 가능</li>
</ul>
</li>
<li><strong>풍부한 생태계와 문서</strong>
<ul>
<li>예제, 템플릿, Troubleshooting 자료가 풍부하여 학습 비용 낮음</li>
</ul>
</li>
</ol>
<hr>
<h1>SVN이 있는데도 GitHub를 선택한 이유</h1>
<ul>
<li><strong>Koco는 기능 단위 개발·병합이 많은 프로젝트</strong>입니다.</li>
<li>GitHub(Git)는 분산형 버전 관리로 기능 브랜치 기반 개발에 최적화되어 있습니다.</li>
<li>SVN은 브랜치 생성·병합이 무겁고 협업 효율이 낮기 때문에 부적합했습니다.</li>
<li>우리는 <strong>기능 브랜치 → develop → main</strong> 순으로 자연스러운 브랜치 전략을 구성했습니다.</li>
</ul>
<hr>
<h1>다른 CI 도구를 사용하지 않은 이유</h1>

도구 | 장점 | 단점 | 부적합 이유
-- | -- | -- | --
Jenkins | 오픈소스, 유연성 | 설치, 운영 부담 큼 | 단일 EC2에 Jenkins는 과함
Travis CI | GitHub 연동 쉬움 | 느린 속도, 요금제 제약 | 무료 플랜 운영 불가
CircleCI | 빠른 빌드 | 복잡한 YAML 구조 | 서비스 구조에 비해 과복잡
GitLab CI | GitLab 통합 | GitHub 연동 불편 | GitHub 기반 프로젝트라 부적합
Bitbucket Pipelines | Bitbucket 최적화 | 기능 제한 | GitHub 사용 중이라 부적합


<h3>브랜치 운영 흐름</h3>
<ol>
<li><code>feature/*</code>: 기능 개발 → PR 생성 시 Lint 및 Unit Test</li>
<li><code>develop</code>: 통합 테스트 → Integration Test까지 수행</li>
<li><code>main</code>: 운영 반영 → 모든 테스트, 빌드 후 최종 릴리즈</li>
<li>필요 시 <code>hotfix/*</code> 브랜치로 긴급 수정 후 <code>main</code>에 병합</li>
</ol>
<blockquote>
<p>PR 승인 요건: 모든 Lint와 Test가 통과해야 머지 가능</p>
</blockquote>
<hr>
<h1>파이프라인 주요 흐름</h1>
<ol>
<li><strong>Checkout</strong>: 저장소 코드 가져오기</li>
<li><strong>정적 분석(Lint)</strong>:
<ul>
<li>FE: Prettier</li>
<li>BE: Checkstyle</li>
<li>AI: flake8</li>
</ul>
</li>
<li><strong>단위 테스트(Unit Test)</strong>:
<ul>
<li>FE: Jest</li>
<li>BE: JUnit5</li>
<li>AI: pytest</li>
</ul>
</li>
<li><strong>통합 테스트(Integration Test) - 선택사항</strong>:
<ul>
<li>FE: Cypress</li>
<li>BE: Spring 환경 통합 테스트</li>
<li>AI: FastAPI 통합 테스트</li>
</ul>
</li>
<li><strong>커버리지 목표</strong>:
<ul>
<li>전체 테스트 커버리지 80% 이상 권장</li>
</ul>
</li>
<li><strong>결과 활용</strong>:
<ul>
<li>GitHub Checks로 결과 확인</li>
<li>실패 시 Slack/Email 알림 가능</li>
<li>README에 빌드 배지 표시</li>
</ul>
</li>
</ol>
<hr>
<h1><code>.github/workflows/ci.yml</code> 주요 구조</h1>
<pre><code class="language-yaml">yaml
복사편집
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
<hr>
<h1>CI 파이프라인 흐름도</h1>
<img width="441" alt="image" src="https://github.com/user-attachments/assets/c118f998-ae1c-4f36-aa29-be95065fca4d" />
<hr>
<h1>빌드 성공 조건</h1>
<ul>
<li>모든 Lint 통과</li>
<li>모든 Unit Test 통과</li>
<li>(선택) 통합 테스트 성공</li>
<li>커버리지 80% 이상 권장</li>
</ul>
<hr>
<h1>CI 결과 활용 방안</h1>
<ul>
<li>GitHub PR에 자동 코멘트</li>
<li>실패 시 Slack/Email 알림 발송 (옵션)</li>
<li>README.md에 빌드 상태 배지 자동 표시</li>
</ul>
<!-- notionvc: ec94906e-339f-455e-8555-60781607f5bc -->