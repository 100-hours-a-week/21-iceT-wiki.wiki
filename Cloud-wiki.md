
<h1>🌎 Cloud Wiki</h1>
<p><strong>이 위키는 프로젝트의 클라우드 인프라, CI/CD, IaC, 보안 및 운영 관련 전반적인 내용을 체계적으로 문서화한 공간입니다.</strong></p>
<p>각 섹션은 실제 인프라 구성 및 운영 시 참고할 수 있도록 다이어그램, 주요 도구, 정책 등을 포함하고 있습니다.</p>

<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/Big-Bang">1. BigBang</a><h3>
<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/CI">2. CI</a><h3>
<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/CD_rewrite">3. CD</a><h3>
<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/Docker">4. Docker</a><h3>
<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/Kubeadm">5. Kubeadm</a><h3>
<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/Kubernetes-(EKS)">6. Kubernetes</a><h3>

<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%8F%84%EC%9E%85-%EA%B7%BC%EA%B1%B0">6. 도입근거</a><h3>

<hr>
<h2>📍 1. BigBang (인프라 설계 및 환경 구축)</h2>
<ul>
<li><strong>클라우드 플랫폼</strong>: AWS (Amazon Web Services) 기반
<ul>
<li>높은 시장 점유율(1위), 글로벌 리전 최다</li>
<li>범용성과 확장성 측면에서 가장 적합</li>
</ul>
</li>
<li><strong>주요 서비스</strong>
<ul>
<li>EC2 (인스턴스)</li>
<li>S3 (스토리지)</li>
<li>IAM (권한 관리)</li>
</ul>
</li>
<li><strong>인스턴스 타입 선정</strong>
<ul>
<li>T3, T3a, T4g 계열 비교 후 최종 <strong>T3 인스턴스</strong> 선택
<ul>
<li>T4g (ARM 기반) 성능·비용 효율 우수했으나, 일부 라이브러리 호환성 문제 고려</li>
<li>x86 기반 T3가 현재 시스템과의 호환성 및 안정성 측면에서 최적</li>
</ul>
</li>
</ul>
</li>
<li><strong>초기 인프라 구축 전략</strong>
<ul>
<li>단일 EC2 인스턴스에 서버 통합 구성</li>
<li>점진적으로 분리 및 확장 가능한 구조 설계</li>
</ul>
</li>
</ul>
<hr>
<h2>🔧 2. CI (지속적 통합)</h2>
<ul>
<li><strong>도구</strong>: GitHub Actions</li>
<li><strong>목표</strong>
<ul>
<li>자동화된 빌드, 테스트, 품질 검증</li>
<li>휴먼 에러 차단 및 개발 생산성 향상</li>
</ul>
</li>
<li><strong>CI 파이프라인 구성</strong>
<ol>
<li>Checkout</li>
<li>정적 분석 (Lint)</li>
<li>단위 테스트 (Unit Test)</li>
<li>(선택) 통합 테스트 (Integration Test)</li>
<li>커버리지 80% 이상 권장</li>
</ol>
</li>
<li><strong>브랜치 전략</strong>
<ul>
<li><code>feature/*</code> → <code>develop</code> → <code>main</code></li>
<li>긴급 수정 시 <code>hotfix/*</code> 활용</li>
</ul>
</li>
<li><strong>결과 활용</strong>
<ul>
<li>GitHub PR 자동 코멘트</li>
<li>실패 시 Slack/Email 알림</li>
<li><a href="http://readme.md/">README.md</a> 빌드 상태 배지 표시</li>
</ul>
</li>
</ul>
<hr>
<h2>🚀 3. CD (지속적 배포)</h2>
<ul>
<li><strong>현재 상태</strong>: 수동 배포 기반</li>
<li><strong>향후 계획</strong>
<ul>
<li>GitHub Actions 워크플로우 확장</li>
<li>자동화된 서버 배포 스크립트 적용</li>
<li>무중단 배포(Blue/Green, Rolling Update) 전략 검토</li>
</ul>
</li>
<li><strong>보안 정책</strong>
<ul>
<li>SSH 키 관리 강화</li>
<li>서버 접근 최소화 (Bastion Host 도입 예정)</li>
<li>환경별 구성 파일 분리 관리 (.env)</li>
</ul>
</li>
</ul>
<hr>
<h1>AWS vs GCP vs Azure 비교</h1>

항목 | AWS | GCP | Azure
-- | -- | -- | --
시장 점유율 | 1등 | 3등 | 2등
글로벌 리전 | 가장 많음 | 적지만 빠르게 확장 중 | 많음
강점 | 인프라 최강, 서비스 다양성 | Kubernetes, 데이터 분석, 머신러닝 | 기업 시스템 통합, 하이브리드
단점 | 비용, 복잡한 세팅 | 대형 엔터프라이즈 운영 경험 부족 | UI 불편, 제품 간 일관성 부족
추천 대상 | 대규모 서비스, 스타트업 성장기 | 스타트업 초기, 데이터 분석 | 대기업, 금융, 공공기관


<blockquote>
<p>AWS는 범용성, 안정성, 글로벌 인프라 측면에서 가장 적합하다고 판단하여 최종 선택하였습니다.</p>
</blockquote>


# 담당자 배치

단계 | 담당자 | 주요 역할 | 비고
-- | -- | -- | --
사전 준비 | 클라우드 담당자 + 전체 | - 코드 병합 확인<br>- 환경 변수 최신화<br>- 서버 상태 점검<br>- 백업 생성 | 배포 시작 전 1시간 동안 준비
프론트엔드 배포 | noah (FE) | - 로컬 빌드(npm run build)<br>- scp로 서버 업로드<br>- Nginx 리로드<br>- 브라우저로 정상 동작 확인 | 다운타임 없음 (정적 파일 교체)
백엔드 배포 | sophie (BE) | - 로컬 빌드(./gradlew build)<br>- scp로 서버 업로드<br>- SpringBoot 서비스 중단 → 교체 → 재시작<br>- /health API 헬스 체크<br>- 주요 API 테스트 | 약 30초 다운타임 예상
AI 서버 배포 | evan (AI) | - FastAPI 코드 준비<br>- 모델 및 소스 업로드<br>- FastAPI 서비스 중단 → 교체 → 재시작<br>- /health API 헬스 체크<br>- AI API 테스트 | 약 1분 다운타임 예상
전체 통합 점검 | 전체 | - 주요 기능 직접 점검(회원가입, 로그인, 검색 등)<br>- 통합 API 정상 호출 여부 확인 | 10분간 집중 점검
로그 모니터링 및 롤백 준비 | 클라우드 담당자 | - 시스템 로그, 서비스 로그 실시간 확인 (tail, journalctl)<br>- 문제 발생 시 롤백 절차 준비 (symlink 복구) | 30분간 집중 관찰


<h3><a href="https://github.com/100-hours-a-week/21-iceT-wiki/wiki/클라우드-WHY%3F-문서">0. 클라우드 WHY 위키</a><h3>