<h2>3단계: CD(지속적 배포) 파이프라인 구축</h2>
<hr>
<h3>1. CD 도입 이유</h3>
<p><strong>1. 배포 속도 및 정확성 향상</strong></p>
<ul>
<li>기존 Koco 서비스에는 로컬 빌드 → SCP 전송 및 SSH 접속 → 수동 재시작 등 여러 단계를 사람이 직접 수행</li>
<li>이 과정에서 <strong>실수 가능성</strong>이 존재하고, 시간이 오래 걸림 (약 30분 소요)</li>
<li>CD 파이프라인을 통해 <strong>배포 과정을 자동화</strong>하면, 클릭 한 번 또는 Git 태그 푸시만으로 <strong>3~5분 내 안정적으로 배포</strong> 가능</li>
<li>또한, 매일 새로운 코테 정답 업데이트,  챗봇, 커뮤니티 기능을 갖춘 본 서비스는 기능 개발을 자주 업데이트할 필요가 있어, 빠르고 신뢰성 있는 자동 배포 체계가 필요하다.</li>
</ul>
<hr>
<p><strong>2. 무중단 서비스 운영</strong></p>
<ul>
<li>서비스는 <strong>매일 오전 9시 30분~10시</strong> 사이가 최대 트래픽 시간대(동시 접속자 약 150명 예상)</li>
<li>정기 배포는 금요일 18시로 설정되어 있지만, <strong>배포 실패 시 복구가 느리면 사용자에게 영향</strong>이 갈 수 있음</li>
<li>CD를 통해 <strong>헬스 체크 + 롤백 전략 포함된 Blue-Green 배포</strong>를 구성함으로써(추후 카나리 배포 적용), <strong>배포 중에도 서비스 중단 없이 안정적인 전환</strong> 가능</li>
</ul>
<hr>
<p><strong>3. 서비스 신뢰도 확보</strong></p>
<ul>
<li>해설 제공 서비스는 정확성과 신뢰가 핵심인데, 배포 오류나 장애가 빈번하면 사용자 신뢰가 급격히 저하됨</li>
<li>자동화된 CD 파이프라인은 <strong>테스트, 헬스 체크, 모니터링까지 포함</strong>하여 배포 이후 안정성을 확보하고, 이상 징후 발생 시 빠르게 대응 가능함</li>
</ul>
<hr>
<p><strong>4. 개발 효율성 향상 및 반복 가능한 배포</strong></p>
<ul>
<li>수동 배포는 담당자가 없으면 실행이 어렵고, 주석/명령 실수로 배포 상태가 달라질 수 있음</li>
<li>CD는 누가 해도 동일한 결과가 나오는 반복 가능한 배포 환경을 제공하여, <strong>팀워크와 생산성 향상</strong>에 기여함</li>
</ul>
<hr>
<p><strong>5. MVP 단계에서의 민첩한 반복 개선을 가능하게 함</strong></p>
<ul>
<li>현재는 MVP 단계로, 기능 개선과 수정이 빈번하게 이뤄짐</li>
<li>CD 파이프라인을 통해 <strong>작은 변경도 빠르게 반영하고 즉시 배포 가능</strong>, 사용자 피드백을 빠르게 반영하는 <strong>애자일한 개발/배포 사이클</strong>을 구축할 수 있음</li>
</ul>
<hr>

<h3>2. CD 적용 범위 및 방식 결정</h3>
<h3><strong>적용 범위</strong></h3>
<ul>
<li><strong>스테이징 환경: 자동 배포(Continuous Deployment) 적용</strong></li>
<li><strong>운영(프로덕션) 환경: 승인 후 배포(Continuous Delivery) 방식 채택</strong></li>
</ul>

<h3><strong>선택한 배포 전략</strong></h3>
<ul>
  <li><strong>초기: Blue-Green 배포 전략 적용</strong>
    <ul>
      <li>기존 서비스 버전(Green)을 유지한 상태에서 새로운 버전(Blue)을 별도로 배포</li>
      <li>배포 완료 후 검증을 거쳐 트래픽을 새로운 버전으로 전환</li>
      <li>오류 발생 시 즉시 기존 버전으로 복귀 가능</li>
    </ul>
  </li>
  <br>
  <li><strong>추후: 카나리 배포 전략 도입 예정</strong>
    <ul>
      <li>초기에는 일부 사용자에게만 새로운 버전을 노출하여 안정성을 검증</li>
      <li>점진적으로 전체 사용자로 트래픽을 확장</li>
      <li>장애 발생 시 영향을 최소화하고 빠르게 복구 가능</li>
    </ul>
  </li>
</ul>

<h3>선택 이유</h3>

<p>우리 서비스는 코딩테스트 해설집을 제공하는 플랫폼으로, 매일 오전 9시 30분부터 10시까지가 최대 트래픽 시간대이며, 이때 최대 동시 접속자 수는 약 150명으로 예상됩니다.</p>
<p>사용자는 짧은 시간 안에 문제 풀이 및 해설을 확인하기 때문에, 순간적인 접속 지연이나 서비스 중단은 사용자 경험에 매우 치명적일 수 있습니다.</p>
<p>MVP 초기에는 서비스 신뢰성과 무중단을 최우선으로 해야 하므로, 검증 후 한 번에 전체 트래픽을 전환하는 <strong>Blue-Green 배포</strong>를 적용합니다. 이를 통해 빠른 롤백이 가능하고, 서비스 초기 품질을 안정적으로 관리할 수 있습니다.</p>
<p>서비스가 점차 안정되고 기능 개선 및 버그 수정이 잦아질 경우,</p>
<ul>
  <li>운영 환경의 변경 주기가 짧아지고, 다양한 코드 변경이 누적되면서 단번에 전체 사용자에게 배포할 경우, 예상치 못한 오류나 성능 저하가 전체 사용자에게 즉시 영향을 미칠 위험이 커집니다.</li>
  <li>특히, 모든 사용자가 동시에 새로운 버전을 사용하게 되면, 소수의 이상 징후만으로도 서비스 전체에 장애가 발생할 수 있어, 복구 작업 부담과 장애 리스크가 급격히 증가합니다.</li>
</ul>
<p>따라서 일부 사용자 그룹에만 새 버전을 노출하여 안정성을 검증하고, 문제가 없을 때 점진적으로 배포를 확장하는 <strong>카나리 배포 전략</strong>을 통해 운영 리스크를 최소화할 필요가 있습니다.</p>
<p>또한, 우리 서비스는 매일 새로운 문제와 해설 업데이트가 필요한 구조이기 때문에,</p>
<ul>
  <li>콘텐츠 특성상 사용자에게 매일 새로운 문제를 제공해야 하며,</li>
  <li>이에 따라 문제 데이터, 해설 데이터뿐 아니라 관련 기능(출제 로직, 해설 페이지 렌더링 등) 업데이트도 빈번하게 발생할 가능성이 높습니다.</li>
  <li>결과적으로 배포 주기가 짧아지고, 배포 빈도 또한 점차 증가할 수밖에 없습니다.</li>
</ul>
<p>빈번한 배포 환경에서는, 대규모 일괄 배포 방식보다는 소규모 분산 배포를 통한 리스크 통제가 필수적이기 때문에, <strong>카나리 배포 방식</strong>이 점진적으로 필요하게 됩니다.</p>
<p>마지막으로, 금요일 오후 18시 정기 배포 이후 비교적 사용자 접속이 적은 야간 시간대를 활용하여 모니터링 및 안정성 확보 시간을 가질 수 있어, 운영 효율성 측면에서도 유리합니다.</p>

<hr>
<h3>3. CD 파이프라인 설계</h3>
<h3>CD 파이프라인 흐름도</h3>
<img src="https://github.com/100-hours-a-week/21-iceT-wiki/blob/main/CD%E1%84%8C%E1%85%A5%E1%86%AB%E1%84%8E%E1%85%A6%E1%84%92%E1%85%B3%EB%A6%84.png" alt="대체텍스트">

<h3>CD 전체 흐름 설명</h3>
<p>
이번 CD(Continuous Delivery/Deployment) 파이프라인은 스테이징 자동화 배포 → 운영 배포 승인 → Blue-Green 또는 카나리 배포 → QA 및 모니터링 → 최종 확정까지 체계적으로 관리하는 구조로 설계되었습니다.<br><br>
특히, Blue-Green 배포와 카나리 배포를 적용하든, 수동 배포를 진행하든 관계없이, <strong>Slack 알림 발송, 운영 QA 점검, 초기 집중 모니터링 등의 운영 흐름은 동일하게 필수 절차로 포함</strong>되어야 합니다. 수동 배포 환경에서도 이러한 운영 프로세스를 엄격히 준수하여 서비스 안정성과 배포 신뢰성을 확보합니다.
</p>

<h3>1. 기본 CI/CD 초기 단계</h3>
<ul>
  <li>Push release tag</li>
  <li>Build artifact</li>
  <li>스테이징 자동 배포</li>
  <li>스테이징 자동화 테스트</li>
</ul>

<h3>2. 스테이징 테스트 결과에 따른 분기</h3>
<ul>
  <li>성공 시: 운영 배포 승인 요청, 운영 배포 승인</li>
  <li>실패 시: 배포 차단 및 Slack 알림</li>
</ul>

<h3>3. 운영 배포 진행</h3>
<h4>Blue-Green 배포 흐름</h4>
<ul>
  <li>Blue 버전 배포</li>
  <li>Health Check 성공 시 트래픽 전환 (Green → Blue)</li>
  <li>배포 완료 후 QA 검증 및 초기 집중 모니터링</li>
  <li>이상 발생 시 Green으로 롤백</li>
</ul>

<h4>카나리 배포 흐름 (추후 적용)</h4>
<ul>
  <li>5~10% 카나리 배포</li>
  <li>모니터링 후 점진적 트래픽 확장 (10%→30%→70%→100%)</li>
  <li>이상 발생 시 카나리 롤백</li>
</ul>

<h3>4. 긴급 상황 대응</h3>
<ul>
  <li>Health Check 실패 시 배포 중단 및 롤백</li>
  <li>초기 모니터링 중 이상 발생 시 긴급 롤백 또는 핫픽스</li>
</ul>

<h3>주요 알림 포인트 (Slack)</h3>
<ul>
  <li>스테이징 테스트 실패 시 알림</li>
  <li>운영 배포 승인 요청 알림</li>
  <li>배포 시작, 완료, 이상 발생, 롤백 등 상태별 알림</li>
</ul>

<h3>요약</h3>
<table border="1">
  <thead>
    <tr>
      <th>단계</th>
      <th>Blue-Green</th>
      <th>카나리 배포</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>초기 배포 방식</td>
      <td>전체 트래픽 한 번에 전환</td>
      <td>소수 트래픽부터 점진적 전환</td>
    </tr>
    <tr>
      <td>장애 대응</td>
      <td>Green으로 전체 복귀</td>
      <td>카나리 트래픽만 롤백</td>
    </tr>
    <tr>
      <td>리스크 관리</td>
      <td>빠른 롤백 가능</td>
      <td>점진적 확장으로 리스크 최소화</td>
    </tr>
    <tr>
      <td>적용 시점</td>
      <td>MVP 배포 이후 적용</td>
      <td>서비스 고도화 이후 적용</td>
    </tr>
  </tbody>
</table>
<p><strong>키워드:</strong> 스테이징 자동화 → 운영 승인 → Blue-Green/카나리 배포 → QA → 모니터링 → 확정 or 롤백 대응</p>
<br>
<hr>
<h3>Slack 알림 흐름</h3>
<ul>
  <li>스테이징 자동화 테스트 실패 시: Slack 알림 발송</li>
  <li>스테이징 테스트 성공 시: 운영 배포 승인 요청 Slack 알림</li>
  <li>운영 배포 시작 시: Slack 알림 발송</li>
  <li>운영 배포 성공 시: Slack 알림 발송</li>
  <li>헬스체크 실패/긴급 롤백 발생 시: 긴급 롤백 Slack 알림</li>
  <li>최종 QA 완료 후 배포 확정: Slack 알림 발송</li>
</ul>

<h3>GitHub Actions - Slack 발송 스크립트</h3>

<h4>Slack Webhook 설정</h4>
<ul>
  <li>Slack Incoming Webhook을 생성하여 GitHub Secrets에 <code>SLACK_WEBHOOK_URL</code>로 저장</li>
</ul>

<h4>Slack 발송 스크립트 (curl 이용)</h4>

<h5>스테이징 자동화 테스트 실패 시 알림</h5>
<pre><code>- name: Slack 알림 - 스테이징 테스트 실패
  if: failure()
  run: |
    curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"⚠️ [스테이징 테스트 실패] - 배포가 차단되었습니다."}' \
    ${{ secrets.SLACK_WEBHOOK_URL }}
</code></pre>

<h5>스테이징 자동화 테스트 성공 시 운영 배포 승인 요청 알림</h5>
<pre><code>- name: Slack 알림 - 운영 배포 승인 요청
  if: success()
  run: |
    curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"🚀 [스테이징 테스트 성공] 운영 배포 승인 요청을 해주세요."}' \
    ${{ secrets.SLACK_WEBHOOK_URL }}
</code></pre>

<h5>운영 배포 시작 알림</h5>
<pre><code>- name: Slack 알림 - 운영 배포 시작
  run: |
    curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"🚀 [운영 배포 시작] 배포를 시작합니다."}' \
    ${{ secrets.SLACK_WEBHOOK_URL }}
</code></pre>

<h5>운영 배포 성공 알림</h5>
<pre><code>- name: Slack 알림 - 운영 배포 완료
  run: |
    curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"🎉 [운영 배포 완료] QA를 시작해주세요."}' \
    ${{ secrets.SLACK_WEBHOOK_URL }}
</code></pre>

<h5>헬스체크 실패 및 긴급 롤백 알림</h5>
<pre><code>- name: Slack 알림 - 헬스체크 실패 및 롤백
  if: failure()
  run: |
    curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"🔥 [운영 헬스체크 실패] 긴급 롤백을 수행합니다!"}' \
    ${{ secrets.SLACK_WEBHOOK_URL }}
</code></pre>

<h5>최종 QA 완료 후 배포 확정 알림</h5>
<pre><code>- name: Slack 알림 - 최종 배포 확정
  run: |
    curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"✅ [운영 배포 확정] 서비스가 정상 운영 중입니다."}' \
    ${{ secrets.SLACK_WEBHOOK_URL }}
</code></pre>

<h3>Slack 알림 키워드 정리</h3>
<ul>
  <li>⚠️ 경고 (테스트 실패)</li>
  <li>🚀 시작 (배포 시작)</li>
  <li>🎉 성공 (배포 완료)</li>
  <li>🔥 긴급 (롤백)</li>
  <li>✅ 최종 완료 (QA 확정)</li>
</ul>
<hr>
<h3>QA 체크리스트 템플릿</h3>
<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th>항목 번호</th>
      <th>체크 항목</th>
      <th>확인 여부</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>메인 페이지 정상 접속 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>2</td>
      <td>로그인/회원가입 정상 작동 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>3</td>
      <td>오늘의 문제 리스트 정상 표시 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>4</td>
      <td>문제 상세 페이지 정상 조회 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>5</td>
      <td>해설 페이지 정상 조회 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>6</td>
      <td>주요 버튼(제출, 해설 확인 등) 정상 동작 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>7</td>
      <td>에러 페이지(404, 500) 발생 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>8</td>
      <td>응답 속도 지연 여부 확인 (API 호출)</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>9</td>
      <td>배포 후 신규 에러 로그 유입 여부</td>
      <td>✅ / ❌</td>
    </tr>
    <tr>
      <td>10</td>
      <td>기타 이상 현상 발생 여부</td>
      <td>✅ / ❌</td>
    </tr>
  </tbody>
</table>
<hr>
<h3>담당자 지정</h3>
<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th>항목</th>
      <th>역할 설명</th>
      <th>담당자</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>배포 승인자</td>
      <td>최종 배포 승인</td>
      <td>evan.kim</td>
    </tr>
    <tr>
      <td>모니터링 담당자</td>
      <td>배포 직후 시스템 상태 모니터링</td>
      <td>noah.hwang, sophie.kim</td>
    </tr>
    <tr>
      <td>롤백 담당자</td>
      <td>장애 발생 시 즉시 롤백</td>
      <td>evan.kim, noah.hwang</td>
    </tr>
    <tr>
      <td>긴급 핫픽스 담당자</td>
      <td>빠른 수정 및 재배포 담당</td>
      <td>noah.hwang</td>
    </tr>
    <tr>
      <td>사용자 문의 대응 담당자 (CS)</td>
      <td>사용자 문제 대응</td>
      <td>sophie.kim</td>
    </tr>
    <tr>
      <td>리포트 정리 담당자</td>
      <td>배포/QA 결과 기록 및 공유</td>
      <td>sophie.kim</td>
    </tr>
    <tr>
      <td>Slack 알림 담당자</td>
      <td>배포 완료 등 알림 발송</td>
      <td>evan.kim</td>
    </tr>
    <tr>
      <td>QA 체크리스트 작성자</td>
      <td>운영 QA 체크리스트 작성 및 점검</td>
      <td>noah.hwang</td>
    </tr>
  </tbody>
</table>
<hr>
<h3><strong>도구/방식 선택</strong></h3>
<ul>
<li>배포 대상: AWS EC2 인스턴스 (Ubuntu, Amazon Linux2 등 예상)</li>
<li>방식: <strong>GitHub Actions + SSH 배포 + systemd 서비스 재시작</strong></li>
<li>테스트 및 모니터링: Health Check 스크립트 + Slack 알림</li>
</ul>
<h3>GitHub Actions를 CD 도구로 선택한 이유</h3>
<p><strong>1. CI와 CD를 하나의 플랫폼에서 통합 관리 가능</strong></p>
<ul>
<li>이미 <strong>CI 파이프라인을 GitHub Actions로 구성</strong>하고 있기 때문에, 별도의 도구 없이 <strong>CD까지 GitHub Actions 내에서 이어서 구성 가능</strong></li>
<li>빌드, 테스트, 배포까지 <strong>전체 DevOps 흐름을 하나의 워크플로우 파일로 관리</strong> 가능</li>
</ul>
<hr>
<p><strong>2. GitHub 저장소 이벤트 기반 자동화에 최적화</strong></p>
<ul>
<li><code>release-*</code> 태그 푸시 등 GitHub 내 이벤트(trigger)에 매우 쉽게 연동 가능</li>
<li><code>push</code>, <code>pull_request</code>, <code>tag</code>, <code>schedule</code> 등 다양한 조건에 따른 배포 자동화 구성이 간단</li>
</ul>
<hr>
<p><strong>3. 학습 및 유지보수가 간단함</strong></p>
<ul>
<li>다른 CD 도구(Jenkins, ArgoCD 등)에 비해 <strong>설정이 직관적</strong>이고, <code>YAML</code> 기반으로 쉽게 이해 가능</li>
<li>작은 팀이나 MVP 단계에서 <strong>도입 장벽이 낮고</strong>, 유지보수가 쉬움</li>
</ul>
<hr>
<p><strong>4. 외부 도구 설치 없이 바로 실행 가능</strong></p>
<ul>
<li>GitHub Actions는 GitHub 환경 내에서 바로 실행되므로, <strong>Jenkins처럼 별도 서버 구성 없이도 운영 가능</strong></li>
<li>AWS EC2배포 시에도 <code>scp</code>, <code>ssh</code> 액션을 통해 <strong>간단하게 배포 자동화 구현 가능</strong></li>
</ul>
<hr>
<p><strong>5. 비용 효율성과 GitHub 연동성</strong></p>
<ul>
<li>GitHub Actions는 개인 또는 소규모 프로젝트에 대해 <strong>무료 요금제로도 충분히 사용 가능</strong></li>
<li>GitHub와의 <strong>시크릿 관리, 버전 컨트롤, PR 연동 등 통합성이 뛰어남</strong></li>
</ul>
<h3><strong>CD 흐름 단계</strong></h3>

단계 | 설명
-- | --
트리거 | main 브랜치에 태그(release-*)가 push되면 CD 시작
아티팩트 다운로드 | CI에서 생성된 빌드 결과물(.jar, React build/, FastAPI/) 다운로드
전송 | AWS EC2에 ftp로 업로드
신규 버전 배포 준비 | 새 버전 디렉토리에 배치, systemd 서비스 준비
헬스 체크 | FastAPI와 SpringBoot API /health 호출 결과 확인
트래픽 전환 (Nginx switch) | symlink 변경 또는 Nginx config 스왑 후 reload
모니터링 | 10분간 응답 모니터링 후 문제 없으면 green 버전 제거
실패 시 롤백 | symlink 이전 버전으로 복원 + 서비스 재시작


<h3><strong>롤백 전략</strong></h3>
<ul>
<li>systemd service에 <code>ExecStartPre</code>로 헬스 체크 후 실행</li>
<li>실패 시 디스코드 알림 → 기존 디렉토리로 symlink 복구 → 재시작</li>
</ul>
<hr>

<h2>수동 롤백 전략</h2>
<h3>목적</h3>
<p>배포 과정에서 문제가 발생하거나, 헬스체크 등 자동 롤백 로직이 작동하지 않았을 경우, <strong>운영자가 수동으로 이전 버전으로 복구</strong>할 수 있는 명확한 절차를 마련해 서비스 장애 시간을 최소화합니다.</p>
<hr>
<h3>사전 준비</h3>

항목 | 설명
-- | --
버전 백업 | old_version, new_version으로 나눠 백업 디렉토리 유지
배포 전 백업 | 배포 직전에 /var/www/html, JAR, AI 소스 등 전체 백업
롤백 스크립트 | 프론트/백엔드/AI 각각 수동 복원 가능한 명령어 준비
점검용 HTML | 긴급 공지 띄울 수 있는 점검 페이지 HTML 준비

### 🛠 디렉토리 구조 예시

```bash
/var/www/old_version/     # 이전 정적 파일 (Frontend)
/var/www/new_version/     # 신규 정적 파일
/app/backend/app_rollback.jar  # 이전 백엔드 JAR
/app/ai/app_rollback.py        # 이전 AI 서버 코드

```

---

### 🔧 수동 롤백 명령어 예시

```bash
# 1. 프론트엔드 롤백
sudo rm -rf /var/www/html/*
sudo cp -r /var/www/old_version/* /var/www/html/

# 2. 백엔드 롤백
pkill -f 'java -jar'
cp /app/backend/app_rollback.jar /app/backend/app.jar
nohup java -jar /app/backend/app.jar --server.port=8080 > ~/logs/app.log 2>&1 &

# 3. AI 서버 롤백
pkill -f 'gunicorn'
cp /app/ai/app_rollback.py /app/ai/app.py
cd /app/ai
nohup gunicorn -w 2 -b 127.0.0.1:8000 app:app > ~/logs/ai.log 2>&1 &

```

<h3>4. 파이프라인 구성 명세</h3>
<h3>GitHub Actions CD Trigger 조건</h3>
<pre><code class="language-yaml">on:
  push:
    tags:
      - 'release-*'
</code></pre>
<ul>
<li><code>release-</code>로 시작하는 태그(ex. <code>release-v1.0</code>)를 푸시하면 자동으로 CD 파이프라인이 실행돼서 AWS 서버에 배포가 진행</li>
</ul>
<h3>CD 스크립트 (React)</h3>
<pre><code class="language-yaml">
- name: Download React Build Artifact
  uses: actions/download-artifact@v3
  with:
    name: react-build

- name: Deploy React via SSH
  uses: appleboy/scp-action@v0.1.1
  with:
    host: ${{ secrets.AWS_HOST }}
    username: ubuntu
    key: ${{ secrets.AWS_SSH_KEY }}
    source: &quot;frontend/build/&quot;
    target: &quot;/home/ubuntu/deployments/react-build/&quot;

- name: Replace Nginx Static Files
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.AWS_HOST }}
    username: ubuntu
    key: ${{ secrets.AWS_SSH_KEY }}
    script: |
      sudo rm -rf /var/www/html/*
      sudo cp -r /home/ubuntu/deployments/react-build/* /var/www/html/
      sudo systemctl reload nginx
</code></pre>
<h3>CD 스크립트 (SpringBoot)</h3>
<pre><code class="language-yaml">- name: Download Build Artifact
  uses: actions/download-artifact@v3
  with:
    name: springboot-jar

- name: Deploy via SSH
  uses: appleboy/scp-action@v0.1.1
  with:
    host: ${{ secrets.AWS_HOST }}
    username: ubuntu
    key: ${{ secrets.AWS_SSH_KEY }}
    source: &quot;build/libs/myapp.jar&quot;
    target: &quot;/home/ubuntu/deployments/myapp-blue.jar&quot;

- name: Run Remote Deploy Script
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.AWS_HOST }}
    username: ubuntu
    key: ${{ secrets.AWS_SSH_KEY }}
    script: |
      sudo systemctl stop spring.service
      sudo cp /home/ubuntu/deployments/myapp-blue.jar /opt/myapp/app.jar
      sudo systemctl start spring.service
</code></pre>
<h3>CD 스크립트 (FastAPI)</h3>
<pre><code class="language-yaml">- name: Download FastAPI Artifact
  uses: actions/download-artifact@v3
  with:
    name: fastapi-src

- name: Deploy FastAPI via SSH
  uses: appleboy/scp-action@v0.1.1
  with:
    host: ${{ secrets.AWS_HOST }}
    username: ubuntu
    key: ${{ secrets.AWS_SSH_KEY }}
    source: &quot;fastapi/&quot;
    target: &quot;/home/ubuntu/deployments/fastapi-blue/&quot;

- name: Run FastAPI Deploy Script
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.AWS_HOST }}
    username: ubuntu
    key: ${{ secrets.AWS_SSH_KEY }}
    script: |
      sudo systemctl stop fastapi.service
      sudo rm -rf /opt/fastapi/*
      sudo cp -r /home/ubuntu/deployments/fastapi-blue/* /opt/fastapi/
      sudo systemctl start fastapi.service

</code></pre>
<h3>Health Check 스크립트 (SpringBoot)</h3>
<pre><code class="language-bash">

// 애플리케이션 포트 (기본: 8080)
PORT=8080

// 헬스체크 요청
RESPONSE=$(curl -s -o /dev/null -w &quot;%{http_code}&quot; &quot;$URL&quot;)

if [ &quot;$RESPONSE&quot; -eq 200 ]; then
  echo &quot;✅ Spring Boot 애플리케이션이 정상적으로 실행 중입니다.&quot;
  exit 0
else
  echo &quot;❌ 헬스체크 실패: 상태 코드 $RESPONSE&quot;
  exit 1
fi

</code></pre>
<h3>Health Check 스크립트 (FastAPI)</h3>
<pre><code class="language-bash">

PORT=8000
ENDPOINT=&quot;/health&quot;
URL=&quot;&lt;http://localhost&gt;:$PORT$ENDPOINT&quot;

RESPONSE=$(curl -s -o /dev/null -w &quot;%{http_code}&quot; &quot;$URL&quot;)

if [ &quot;$RESPONSE&quot; -eq 200 ]; then
  echo &quot;✅ FastAPI 헬스체크 성공 (HTTP 200)&quot;
  exit 0
else
  echo &quot;❌ FastAPI 헬스체크 실패: 상태 코드 $RESPONSE&quot;
  exit 1
fi

</code></pre>
<h3>Nginx 트래픽 전환 (Blue-Green)</h3>
<pre><code class="language-bash"># 심볼릭 링크 교체 방식
ln -sfn /var/www/app-blue /var/www/html
sudo systemctl reload nginx
</code></pre>
<h3>📌 보안 및 시크릿 관리</h3>
<ul>
<li>GitHub Secrets 사용:
<ul>
<li><code>AWS_HOST</code></li>
<li><code>AWS_SSH_KEY</code></li>
</ul>
</li>
<li>서비스 내부 환경변수는 <code>.env</code> 파일이 아닌 systemd 환경 설정 파일로 관리</li>
</ul>
<!-- notionvc: 9dc8c01a-8f9b-4971-b6f1-d18ab700f3d9 -->