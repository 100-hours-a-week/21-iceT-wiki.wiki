### **1. 개요**

**Koco 프로젝트**는 개발 및 배포 과정에서 발생할 수 있는 **휴먼 에러**, **속도 저하**, **협업 비효율성** 문제를 해결하고자 **CI(지속적 통합) 파이프라인**을 구축했습니다.

이 문서는 CI를 도입한 배경, 도구 선택 이유, 구성 방식, 실사용 방법까지 정리합니다.

**파이프라인 흐름도**
![image](https://github.com/user-attachments/assets/5b42c981-162a-422b-9bb8-1722fc058afc)

---

### **2. 도입 배경**

**(1) 휴먼 에러 감소**

- 수작업 실수로 인한 서비스 장애 위험 존재
- CI 도입 이전: 배포 10회 중 3회(30%) 오류 발생
- 자동화된 테스트 및 빌드를 슬랙 알림을 통해 휴먼 에러를 직접 확인 할 수 있도록 함

**(2) 속도 개선**

- 기존: (프론트, 백엔드, ai) 로컬 빌드 → 테스트 → 배포 준비까지 약 30분 이상 소요
- 반복 수정 시 1시간 이상 낭비
- CI 도입 이후: 테스트 및 빌드 5~10분 이내 완료
- 평균 작업 시간 70% 감소, 개발 생산성 향상

**(3) 반복 작업 자동화**

- 기존: Git pull 이후 수동 빌드 및 테스트 반복
- CI 적용 이후: 코드 Push만으로 자동 빌드 및 테스트 수행
- 주 10회 이상 반복되던 수동 작업 완전 제거

**(4) 안전성 및 효율성 확보**

- 기존: Git Clone 기반 수작업 배포로 보안 및 운영 위험 존재
- CI 도입 이후: 서버 접근 없이 코드 기반 검증, 보안성 및 효율성 향상

**(5) 협업 향상**

- PR 생성 시 일관된 테스트 및 품질 검증 자동화
- PR당 리뷰 시간 20분 이상 단축
- 테스트 실패율 40% → 5% 이하로 개선

따라서, 이러한 문제들을 해결하고자 저희는 CI(지속적 통합)를 도입하였습니다.

### 자동화로 CI가 하게되는 일

| 단계 | 설명 |
| --- | --- |
| **코드 통합** | 여러 개발자가 작성한 코드를 **하나의 브랜치에 자주 병합** |
| **자동 빌드** | 코드가 병합되면 자동으로 빌드(컴파일 등)를 수행 |
| **자동 테스트** | 빌드가 완료되면 테스트 코드(Unit Test, Lint 등)를 자동으로 수행 |
| **피드백 제공** | 빌드/테스트 결과를 **개발자에게 즉시 알림(GitHub Checks, Slack 등)** |

---

### **3. CI 도구 선택**

**(1) GitHub Actions를 선택한 이유**

- **GitHub 저장소 연동 최적화**: `.github/workflows/*.yml` 설정만으로 바로 사용 가능
- **가볍고 빠른 초기 설정**: Jenkins처럼 별도 서버 필요 없음
- **비용 효율**: Public 저장소 무료, Private 저장소도 월 2,000분 무료
- **500mb / 2000분(월) 무료 사용량 기준으로 5분의 ci 속도를 가정. 하루에 10회씩 커밋 테스트를 실행해도 여유로우므로, 초기 프로젝트 진행 중 크레딧이 모자라지 않을 것으로 추산.**
- **풍부한 생태계와 문서**: 다양한 예제와 템플릿 제공

**(2) 다른 CI 도구를 사용하지 않은 이유**

| **도구** | **장점** | **단점** | **부적합 이유** |
| --- | --- | --- | --- |
| Jenkins | 오픈소스, 유연성 | 설치·운영 부담 큼 | 단일 EC2에 Jenkins는 과함 |
| Travis CI | GitHub 연동 쉬움 | 느린 속도, 요금제 제약 | 무료 플랜 운영 불가 |
| CircleCI | 빠른 빌드 | 복잡한 YAML 구조 | 과복잡 |
| GitLab CI | GitLab 통합 | GitHub 연동 불편 | 부적합 |
| Bitbucket Pipelines | Bitbucket 최적화 | 기능 제한 | GitHub 사용 중 |

[CI/CD 도구 예시: Jenkins와 GitHub Actions 비교](https://velog.io/@ouk/CICD-%EB%8F%84%EA%B5%AC%EC%98%88-Jenkins-GitHub-Actions%EC%9D%98-%EB%B9%84%EA%B5%90%EC%99%80-%EC%84%A0%ED%83%9D-%EA%B8%B0%EC%A4%80%EC%9D%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)

---

### **4. 파이프라인 구성**

**(1) 브랜치 운영 흐름**

| 브랜치 | 목적 | 특징 |
| --- | --- | --- |
| `feature/*` | 기능 개발 | Lint/Unit Test 자동 수행, 빠른 기능 완성 |
| `develop` | 통합 테스트 | 여러 feature 병합 후 통합 테스트 수행 |
| `main` | 운영 배포 | 최종 빌드 수행, 품질 검증 완료 코드만 병합 |
| `hotfix/*` | 긴급 수정 | 운영 중 버그 수정 및 병합 후 재반영 |

**(2) CI 파이프라인 흐름**

| 단계 | 목적 | 설명 | 도구 및 언어 |
| --- | --- | --- | --- |
| **코드 통합 (Checkout)** | 최신 코드 자동 수신 | GitHub에 Push 혹은 PR이 발생하면 CI가 해당 브랜치의 코드를 자동으로 가져옴 | `actions/checkout` |
| **의존성 설치 / 자동 빌드** | 실행 환경 준비 + 코드 빌드 | `package.json`, `pom.xml`, `requirements.txt`에서 의존성 설치 후 빌드 수행 프론트: 번들링<br> 백엔드: 컴파일<br> AI: 모델 로딩 및 테스트 환경 구성 | Node: `npm ci`,<br> Java: `./gradlew build`, <br>Python: `pip install -r` |
| **정적 분석 (Lint)** | 코드 스타일 일관성 유지 | 문법 오류, 스타일 오류 등 자동 분석. 사전 룰을 통과하지 못하면 PR 거부 | FE: Prettier <br>BE: Checkstyle <br>AI: flake8 |
| **단위 테스트 (Unit Test)** | 기능 단위 정확성 검증 | 함수, 클래스 등 최소 단위가 독립적으로 올바르게 작동하는지 자동 검증 | FE: Jest <br>BE: JUnit5 <br>AI: pytest |
| **통합 테스트 (Integration Test)** | 서비스 연동 확인 | 여러 컴포넌트가 실제처럼 통합되어 동작하는지 테스트 | FE: Cypress <br>BE: Spring 환경 <br>AI: FastAPI |
| **테스트 커버리지 측정** | 테스트 범위 확인 | 전체 코드 중 테스트가 적용된 비율 측정. 80% 이상 권장 | `coverage`, <br>`pytest-cov`, <br>`jacoco` |
| **결과 확인 및 알림** | 실시간 피드백 제공 | Slack으로 알림 전송. 실패 시 빠른 대응 가능 |  Slack Webhook |

**(3) `.github/workflows/ci.yml` 주요 구조**

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
    # 1. 저장소 Checkout
    - name: Checkout repository
      uses: actions/checkout@v3

    # 2. Node.js (Frontend)
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '20'

    - name: Install frontend deps
      run: |
        cd frontend
        npm ci

    - name: Lint frontend
      run: |
        cd frontend
        npm run lint

    - name: Test frontend
      run: |
        cd frontend
        npm test -- --watchAll=false

    # 3. Java (Backend)
    - name: Set up Java
      uses: actions/setup-java@v3
      with:
        distribution: 'temurin'
        java-version: '17'

    - name: Build backend and run tests
      run: |
        cd backend
        ./gradlew clean check

    # 4. Python (AI)
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.10'

    - name: Install AI dependencies
      run: |
        cd ai
        pip install -r requirements.txt

    - name: Lint AI (flake8)
      run: |
        cd ai
        flake8 .

    - name: Test AI (pytest)
      run: |
        cd ai
        pytest

    # 5. Slack 알림
    - name: Notify to Slack
      if: always()
      uses: rtCamp/action-slack-notify@v2
      env:
        SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
        SLACK_USERNAME: GitHub Actions
        SLACK_ICON_EMOJI: ":rocket:"
        SLACK_MESSAGE: |
          *[CI 결과]* `${{ github.repository }}`
          • 브랜치: `${{ github.ref_name }}`
          • 상태: `${{ job.status }}`
          • 커밋: `${{ github.event.head_commit.message }}`

```
---

### 5. **테스트 커버리지 목표**

- **커버리지 기준**: `80% 이상` 권장
- 사용 도구 예시:
    - Frontend: `Jest + coverage`
    - Backend: `Jacoco`
    - AI: `pytest-cov`
- Slack 메시지나 PR 코멘트에 커버리지 요약 포함

---

### 6. **빌드 성공 조건**

| 항목 | 조건 |
| --- | --- |
| 린트 | 모든 서비스에서 통과 |
| 테스트 | 모든 서비스에서 실패 없이 통과 |
| 커버리지 | 선택적 기준 만족 (권장 80% 이상) |
| 슬랙 알림 | 성공/실패 여부 무관하게 항상 전송 |
| 종료 | 실패 시 단계 중단 및 상태코드 반환 |