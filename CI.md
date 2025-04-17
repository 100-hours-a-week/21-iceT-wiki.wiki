
<h1>2단계: CI(지속적 통합) 파이프라인 구축 설계</h1>

### 1) **휴먼 에러 감소**

“Koco”는 챗봇, 해설 페이지, 문제 관리 기능이 유기적으로 연결되어 있어 수작업 실수가 전체 서비스 오류로 이어질 수 있습니다.

CI 도입 이전, 배포 10회 중 약 3회(30%)는 테스트 누락 또는 잘못된 파일 업로드로 인해 운영 중 오류가 발생했습니다.

---

### 2) **속도 개선**

기존에는 로컬 빌드 → 테스트 → 배포 준비까지 약 30분 이상 소요되며, 반복 수정 시 평균 1시간 이상의 비효율이 발생했습니다.

GitHub Actions 기반의 자동화 CI 도입 이후, 테스트 및 빌드까지 약 5~10분 이내로 단축되어 평균 작업 시간 70% 감소 효과를 얻었습니다.

---

### 3) **반복 작업 자동화**

매번 수동으로 빌드, 테스트, 파일 전송, 서버 반영까지 동일한 작업을 반복하는 구조였으며, 담당자의 피로도와 실수 가능성이 높았습니다.

CI 적용 이후에는 코드 푸시만으로 자동 빌드·테스트가 수행되어, 개발자 기준 주 10회 이상 반복되던 작업이 완전히 제거되었습니다.

---

### 4) **안전성 및 효율성 확보**

SCP 및 SSH 기반 수동 배포는 실서버 접근 권한이 필요해 보안상 위험 요소가 있었으며, 권한 분쟁과 운영 환경 오염 가능성도 존재했습니다.

CI 파이프라인 도입 이후, 서버 접근 없이 코드 기반으로 자동 실행되며, 실 서버 변경 없이 테스트만으로 사전 검증이 가능해졌습니다.

---

### 5) **협업 향상**

PR마다 일관된 테스트와 품질 검증이 자동 수행되어, 팀원 간 기준 차이 없이 병합 전 코드 품질을 확인할 수 있습니다.

도입 이후 PR당 평균 리뷰 소요 시간이 20분 이상 단축되었고, 테스트 실패율은 약 40%에서 5% 이하로 개선되었습니다.

---

<h3>GitHub Actions를 CI 도구로 선택한 이유</h3>
<ol>
<li>
<p><strong>GitHub 저장소를 그대로 활용 가능</strong></p>
<p>Koco 프로젝트는 GitHub 기반으로 코드 버전 관리를 하고 있기 때문에, 별도의 외부 연동 없이 GitHub Actions를 통해 CI 파이프라인을 바로 구성할 수 있습니다.</p>
</li>
<li>
<p><strong>가볍고 빠른 초기 설정</strong></p>
<p>Jenkins처럼 별도 서버를 띄우지 않아도 되고, 복잡한 인프라 없이 <code>.github/workflows/*.yml</code> 파일만으로 충분히 자동화를 구현할 수 있습니다.</p>
<p>덕분에 <strong>단일 EC2 기반 경량 서비스</strong>에 적합합니다.</p>
</li>
<li>
<p><strong>비용 효율</strong></p>
<p>GitHub Actions는 public 저장소에 대해 <strong>완전 무료</strong>이며, private 저장소도 월 2,000분(무료 러너 시간) 범위 내에서 충분히 운영 가능합니다. private repo를 사용한다고 가정해도, 기본 러너 성능(2-core, 7GB RAM)은 현재 워크로드에 무리 없이 사용 가능하다고 판단했습니다.</p>
<p>소규모 개발팀, 개인 프로젝트, 교육용 서비스에는 과금 걱정 없이 안정적으로 사용할 수 있기에 5분 정도의 ci 속도를 가정해 하루 10번의 커밋도 충분히 감당가능하다고 판단해 프로젝트에 사용했습니다.</p>
</li>
<li>
<p><strong>생태계와 문서, 예제 풍부</strong></p>
<p>GitHub Actions는 GitHub 사용자라면 가장 많이 접하는 기본 CI 도구이기 때문에,</p>
<p>국내외 실사용 예제와 템플릿이 많고, Troubleshooting 자료도 풍부해 팀원 간 학습 비용이 낮습니다.</p>
</li>
</ol>
<hr>
<h3>SVN이 있는데도 GitHub를 선택한 이유</h3>
<ol>
<li>
<p><strong>koco는 기능 단위 개발·병합이 많은 프로젝트</strong>입니다.</p>
<p>GitHub는 분산형 버전 관리 시스템(DVCS)인 Git을 기반으로 하며, 브랜치를 자유롭게 만들고 병합할 수 있어 기능 단위 개발 전략(Git Flow)에 최적화되어 있습니다.</p>
</li>
<li>
<p>SVN은 중앙집중형 모델(CVCS)로, 브랜치 생성과 병합이 무겁고 충돌 위험이 높으며, 협업·기능 분리·PR 리뷰 프로세스 구현이 어렵습니다.</p>
<p>그에 비해 GitHub는 브랜치별 테스트, PR 리뷰, 이슈 연동 등 협업에 최적화된 도구들을 제공합니다.</p>
</li>
<li>
<p><strong>koco는 기능 브랜치 → dev → main 순의 브랜치 전략</strong>을 사용하고 있으며,</p>
<p>GitHub 플랫폼을 통해 PR 기반 리뷰와 병합이 가능하기 때문에, SVN보다 GitHub가 훨씬 더 자연스러운 선택입니다.</p>
</li>
</ol>
<hr>
<h3>다른 CI 도구를 사용하지 않은 이유</h3>

도구 | 장점 | 단점 | 우리 서비스와 맞지 않는 이유
-- | -- | -- | --
Jenkins | 오픈소스, 확장성 높음 | 설치·운영 인프라 필요, 러닝 커브 큼 | 단일 EC2에서 Jenkins 띄우는 건 오히려 과한 구조
Travis CI | GitHub 연동 쉬움 | 요금제 제한, 느린 빌드 속도, 불안정 | 무료 플랜으로는 장기 운영 어려움
CircleCI | 빠른 빌드 속도, 병렬 처리 | Docker 기반 설정 최적화, 복잡한 YAML | React/Spring/FastAPI가 폴더로 분리된 구조에 비해 구성 복잡도 증가
GitLab CI | 자체 Runner 가능, GitLab 통합 | GitHub와 연동 어려움 | GitLab을 사용하지 않기 때문에 도입 비용이 큼
Bitbucket Pipelines | Bitbucket 연동 가능 | 기능 제약, 설정 유연성 부족 | GitHub 플랫폼을 기반으로 하기 때문에 사용 불가


<!-- notionvc: 114e17a4-a3e3-4a72-a2b1-9fd10a28928e -->

<h3>브랜치 전략 및 트리거 정책</h3>

브랜치 | 트리거 조건 | 수행 작업
-- | -- | --
feature/* | PR 생성 시 | Lint, Unit Test
develop | Push or PR 생성 시 | Lint, Unit Test, Integration Test
main | Merge or Push 시 | Lint, 모든 테스트, Build, Artifact 저장


## 파이프라인 주요 흐름

1. **Checkout**: GitHub 저장소 코드 가져오기
2. **정적 분석(Lint)**:
    - FE: Prettier
    - BE: Checkstyle
    - AI: flake8
3. **단위 테스트(Unit Test)**:
    - FE: Jest
    - BE: JUnit5
    - AI: pytest
4. **(선택) 통합 테스트(Integration Test)**:
    - FE: Cypress (옵션)
    - BE: Spring 환경 통합
    - AI: pytest (API 통합 테스트)
5. **커버리지 측정 목표** (선택):
    - FE, BE, AI 모두 80% 이상 권장
6. **결과 활용**:
    - 빌드 성공/실패 여부 GitHub Checks로 확인
    - 실패 시 Slack이나 Email로 알림 가능 (옵션 설정)
    - README에 빌드 상태 배지 표시

---

## `.github/workflows/ci.yml` 주요 구조

```yaml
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
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Set up Java
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      # Install dependencies
      - name: Install Frontend dependencies
        working-directory: ./frontend
        run: npm ci

      - name: Install Backend dependencies
        working-directory: ./backend
        run: ./gradlew dependencies

      - name: Install AI server dependencies
        working-directory: ./ai-server
        run: pip install -r requirements.txt

      # Lint
      - name: Run Frontend Lint (Prettier)
        working-directory: ./frontend
        run: npm run format:check

      - name: Run Backend Lint (Checkstyle)
        working-directory: ./backend
        run: ./gradlew checkstyleMain checkstyleTest

      - name: Run AI server Lint (flake8)
        working-directory: ./ai-server
        run: flake8 app

      # Test
      - name: Run Frontend Unit Test (Jest)
        working-directory: ./frontend
        run: npm run test:unit

      - name: Run Backend Unit Test (JUnit5)
        working-directory: ./backend
        run: ./gradlew test

      - name: Run AI server Unit Test (pytest)
        working-directory: ./ai-server
        run: pytest tests/unit

      # Optional: E2E Test
      - name: Run Frontend E2E Test (Cypress)
        if: success()
        working-directory: ./frontend
        run: npm run test:e2e

      - name: Run AI server Integration Test (pytest requests)
        working-directory: ./ai-server
        run: pytest tests/integration

```
## CI 파이프라인 흐름도

<img width="441" alt="image" src="https://github.com/user-attachments/assets/c118f998-ae1c-4f36-aa29-be95065fca4d" />

---

## 빌드 성공 조건

- 모든 **Lint**가 통과해야 함
- 모든 **Unit Test**가 통과해야 함
- 통합 테스트(E2E)는 선택사항이지만, 실패 시 주의 필요
- 테스트 커버리지(80% 이상)가 만족되지 않으면 알림 설정 가능

---

## CI 결과 활용 방안

- GitHub Actions에서 빌드/테스트 결과를 PR에 자동 코멘트
- 실패할 경우 Slack Webhook, Email 등을 통해 담당자에게 즉시 알림 가능
- **[README.md](http://readme.md/)** 파일에 빌드 상태 배지를 표시하여 외부에서도 품질 상태를 확인할 수 있음