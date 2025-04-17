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
<li>CD를 통해 <strong>헬스 체크 + 롤백 전략 포함된 Blue-Green 배포</strong>를 구성함으로써, <strong>배포 중에도 서비스 중단 없이 안정적인 전환</strong> 가능</li>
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
<li><strong>스테이징</strong> 환경까지는 <strong>자동 배포(Continuous Deployment)</strong> 적용</li>
<li><strong>운영(프로덕션)</strong> 환경은 <strong>승인 후 배포(Continuous Delivery)</strong> 방식 채택</li>
</ul>
<h3><strong>선택한 배포 전략</strong></h3>
<ul>
<li><strong>Blue-Green 배포 전략</strong>
<ul>
<li>기존 서비스 버전(green)을 유지한 상태에서 새로운 버전(blue)을 배포</li>
<li>검증 후 트래픽 스위치를 통해 사용자에게 노출</li>
<li>오류 발생 시 즉시 이전 버전으로 복귀 가능</li>
</ul>
</li>
</ul>
<h3><strong>선택 이유</strong></h3>
<ul>
<li>
<p>현재 우리 서비스는 <strong>코딩테스트 해설집을 제공하는 플랫폼</strong>으로, <strong>매일 오전 9시 30분부터 10시까지</strong>가 <strong>최대 트래픽 시간대</strong>이며, 이 시간 동안 <strong>최대 동시 접속자 수는 약 150명</strong>으로 예상됩니다.</p>
<p>특히 사용자는 짧은 시간 안에 문제 풀이 및 해설 확인을 위해 서비스를 집중적으로 이용하기 때문에, <strong>순간적인 접속 지연이나 서비스 중단이 발생할 경우 사용자 경험에 치명적일 수 있습니다</strong>.</p>
<p>이번 CD 적용은 <strong>MVP 첫 배포를 위한 구성</strong>으로, <strong>서비스 신뢰도 확보와 장애 대응 가능성</strong>을 고려하는 것이 매우 중요합니다.</p>
<p>따라서 <strong>무중단 배포 및 빠른 롤백이 가능한 Blue-Green 배포 전략</strong>은 우리 서비스의 특성과 운영 요구사항에 매우 적합합니다.</p>
<p>또한, <strong>금요일 오후 18시 정기 배포</strong> 이후에는 다음 날까지 사용자 접속이 적은 시간대를 활용하여 <strong>모니터링 및 안정성 확보 시간을 확보</strong>할 수 있어 운영 효율성 측면에서도 유리합니다.</p>
</li>
</ul>
<hr>
<h3>3. CD 파이프라인 설계</h3>
<h3>CD 파이프라인 흐름도</h3>
<p><img src="attachment:3a37678f-d364-4761-9c51-4ed0e316a866:ChatGPT_Image_2025%E1%84%82%E1%85%A7%E1%86%AB_4%E1%84%8B%E1%85%AF%E1%86%AF_17%E1%84%8B%E1%85%B5%E1%86%AF_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_03_41_12.png" alt="ChatGPT Image 2025년 4월 17일 오후 03_41_12.png"></p>
<h3><strong>도구/방식 선택</strong></h3>
<ul>
<li>배포 대상: GCP Compute Engine VM</li>
<li>방식: <strong>GitHub Actions + SSH 배포 + systemd 서비스 재시작</strong></li>
<li>테스트 및 모니터링: Health Check 스크립트 + 디스코드 알림</li>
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
<li>GCP VM 배포 시에도 <code>scp</code>, <code>ssh</code> 액션을 통해 <strong>간단하게 배포 자동화 구현 가능</strong></li>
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
1. 트리거 | main 브랜치에 태그(release-*)가 push되면 CD 시작
2. 아티팩트 다운로드 | CI에서 생성된 빌드 결과물(.jar, React build/, FastAPI/) 다운로드
3. 전송 | GCP VM에 ftp로 업로드
4. Blue 버전 배포 준비 | 새 버전 디렉토리에 배치, systemd 서비스 준비
5. 헬스 체크 | FastAPI와 SpringBoot API /health 호출 결과 확인
6. 트래픽 전환 (Nginx switch) | symlink 변경 또는 Nginx config 스왑 후 reload
7. 모니터링 | 10분간 응답 모니터링 후 문제 없으면 green 버전 제거
8. 실패 시 롤백 | symlink 이전 버전으로 복원 + 서비스 재시작


<h3><strong>롤백 전략</strong></h3>
<ul>
<li>systemd service에 <code>ExecStartPre</code>로 헬스 체크 후 실행</li>
<li>실패 시 디스코드 알림 → 기존 디렉토리로 symlink 복구 → 재시작</li>
</ul>
<hr>
<h3>4. 파이프라인 구성 명세</h3>
<h3>GitHub Actions CD Trigger 조건</h3>
<pre><code class="language-yaml">on:
  push:
    tags:
      - 'release-*'
</code></pre>
<ul>
<li><code>release-</code>로 시작하는 태그(ex. <code>release-v1.0</code>)를 푸시하면 자동으로 CD 파이프라인이 실행돼서 GCP 서버에 배포가 진행</li>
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
    host: ${{ secrets.GCP_HOST }}
    username: ubuntu
    key: ${{ secrets.GCP_SSH_KEY }}
    source: &quot;frontend/build/&quot;
    target: &quot;/home/ubuntu/deployments/react-build/&quot;

- name: Replace Nginx Static Files
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.GCP_HOST }}
    username: ubuntu
    key: ${{ secrets.GCP_SSH_KEY }}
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
    host: ${{ secrets.GCP_HOST }}
    username: ubuntu
    key: ${{ secrets.GCP_SSH_KEY }}
    source: &quot;build/libs/myapp.jar&quot;
    target: &quot;/home/ubuntu/deployments/myapp-blue.jar&quot;

- name: Run Remote Deploy Script
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.GCP_HOST }}
    username: ubuntu
    key: ${{ secrets.GCP_SSH_KEY }}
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
    host: ${{ secrets.GCP_HOST }}
    username: ubuntu
    key: ${{ secrets.GCP_SSH_KEY }}
    source: &quot;fastapi/&quot;
    target: &quot;/home/ubuntu/deployments/fastapi-blue/&quot;

- name: Run FastAPI Deploy Script
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.GCP_HOST }}
    username: ubuntu
    key: ${{ secrets.GCP_SSH_KEY }}
    script: |
      sudo systemctl stop fastapi.service
      sudo rm -rf /opt/fastapi/*
      sudo cp -r /home/ubuntu/deployments/fastapi-blue/* /opt/fastapi/
      sudo systemctl start fastapi.service

</code></pre>
<h3>Health Check 스크립트 (SpringBoot)</h3>
<pre><code class="language-bash">
#!/bin/bash

# 애플리케이션 포트 (기본: 8080)
PORT=8080

# 헬스체크 요청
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
#!/bin/bash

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
<li><code>GCP_HOST</code></li>
<li><code>GCP_SSH_KEY</code></li>
</ul>
</li>
<li>서비스 내부 환경변수는 <code>.env</code> 파일이 아닌 systemd 환경 설정 파일로 관리</li>
</ul>
<!-- notionvc: 9dc8c01a-8f9b-4971-b6f1-d18ab700f3d9 -->