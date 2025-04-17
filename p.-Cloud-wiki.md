<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>
<h2>Big Bang 배포 방식: 도입 배경 및 한계 분석</h2>
<h3>1. 도입 배경 (왜 Big Bang 배포를 선택했는가?)</h3>
<p>현재 우리 팀은 프론트엔드, 백엔드(Spring Boot), AI 서버(FastAPI)를 <strong>단일 GCP 인스턴스에서 한 번에 동시에 배포하는 Big Bang 방식</strong>을 사용하고 있습니다.</p>
<p>이러한 방식을 채택한 배경은 다음과 같습니다:</p>

<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>이유</th>
      <th>부가 설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>초기 서비스 단계</td>
      <td>- 사용자 수와 기능 수가 150명으로 제한적이라, 복잡한 배포 구조 없이 한 번에 전체를 업데이트하는 것이 효율적<br>
          - MVP 단계이기 때문에, 배포 자동화보다는 빠른 개발에 집중하기 위함</td>
    </tr>
    <tr>
      <td>트래픽이 낮음</td>
      <td>- 하루 10건 이하의 변경 사항, 아침 코딩테스트 시간에 최대 동시접속자 150명 이내 수준으로 예상</td>
    </tr>
    <tr>
      <td>초기 구축 비용 최소화</td>
      <td>- 인프라 구성, 도구 학습(CI/CD, Docker, 로드밸런서 등) 없이도 빠르게 배포가 가능</td>
    </tr>
    <tr>
      <td>리소스 부족</td>
      <td>- 별도의 DevOps 인력이 없고, 클라우드 팀원들이 인프라 구성 경험도 적기 때문에 서버 하나로 모든 서비스를 통합 관리하는 방식이 적합</td>
    </tr>
    <tr>
      <td>배포 빈도 낮음</td>
      <td>- 현재는 일주일에 1회, 금요일 오후 6시에만 배포가 진행되며, 변경량도 크지 않을 것으로 예상되어 Big Bang 방식으로도 충분히 통제 가능한 수준이라고 예상</td>
    </tr>
  </tbody>
</table>

<hr>
<h3>2. 현행 배포 방식 정의</h3>
<p>아래와 같은 순서로 <strong>수작업 기반 Big Bang 배포</strong>를 진행하려고 합니다:</p>
<h3>💡 배포 절차 요약</h3>
<ol>
<li>로컬에서 각각의 서비스(React, Spring Boot, FastAPI)를 빌드</li>
<li>GCP 서버에 SSH 접속</li>
<li><code>ftp</code>로  빌드 결과물을 GCP의 Compute Engine에 업로드</li>
<li>각 서비스의 실행 스크립트를 수동으로 실행
<ol>
<li>MySQL은 GCP 인스턴스 내에서 이미 상시 실행 중</li>
</ol>
</li>
<li>배포 완료 후 수동으로 정상 동작 여부 확인</li>
</ol>
<hr>
<h3>3. 한계 및 문제점 분석</h3>
<p>하지만 이러한 방식은 다음과 같은 <strong>정량적/정성적 문제</strong>를 야기할 수 있습니다.</p>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>항목</th>
      <th>문제 설명</th>
      <th>정량적/정성적 분석</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>다운타임 발생</td>
      <td>- 모든 서비스를 동시에 재시작하기 때문에, 배포 중 최대 5분간 전체 서비스가 중단될 수 있다.</td>
      <td>- 배포 시 React, Spring Boot, FastAPI 서버를 모두 재시작해야 하며, 총 소요 시간 평균 5~7분<br><br>- 이 시간 동안 전체 서비스가 일시 중단됨 → 동시 접속자가 150명일 경우, 150명 모두 접속 불가</td>
    </tr>
    <tr>
      <td>배포 실패 시 대응 어려움</td>
      <td>- 문제 발생 시 빠른 롤백이 어렵고, 수작업으로 재배포해야 한다.<br><br>- 모든 변경 사항이 한 번에 반영되기 때문에, 일부 모듈의 문제로 전체 서비스에 영향이 갈 수 있다.</td>
      <td>- 배포 실패 시 전체 서비스를 되돌려야 하며, 자동 롤백 시스템 없음</td>
    </tr>
    <tr>
      <td>트래픽 집중 시 리소스 경쟁</td>
      <td>- 자원 경합 발생</td>
      <td>- GCP n2-standard-2 기준: vCPU 2개, 메모리 8GB<br><br>- Spring Boot와 FastAPI 모두 JVM/Python 런타임 사용 → 메모리 사용량 증가<br><br>- 예상 부하: React 정적 파일 요청 + API 요청 병행 시, CPU 사용률 90% 이상 도달 가능성 → 요청 지연 / DB 응답 지연 발생</td>
    </tr>
    <tr>
      <td>장애 전파 범위</td>
      <td>- 하나의 장애가 전체에 영향</td>
      <td>- 만약 FastAPI에서 메모리 누수 또는 예외 발생 시, 서버 전체 다운 가능<br><br>- 단일 장애 발생 시 전체 기능 중단 (회원가입, 로그인, 검색 등 전부 사용 불가) → MTTR 증가, 사용자 신뢰 저하</td>
    </tr>
    <tr>
      <td>디버깅/장애 대응 시간 증가</td>
      <td>- 로그 혼재 / 영향 범위 파악 어려움</td>
      <td>- 로그 파일이 동일 서버 내에 섞여 존재 → 문제 발생 시 원인 파악까지 평균 10~15분 이상 소요 → 평균 장애 복구 시간(MTTR) 증가</td>
    </tr>
    <tr>
      <td>확장성 제약</td>
      <td>- 모듈 단위 수평 확장 불가</td>
      <td>- 트래픽이 FastAPI에 몰려도 FastAPI만 따로 늘릴 수 없음 → 전체 인스턴스 스펙을 올리는 수직 확장만 가능 → 비용 비효율 (예: n2-standard-2 → n2-standard-4 변경)</td>
    </tr>
    <tr>
      <td>변경 추적 어려움</td>
      <td>- 어떤 버전이 배포됐는지 명확하지 않음</td>
      <td>- 배포 버전 관리 미흡으로, 문제가 생겨도 어떤 코드가 올라갔는지 확인이 어렵고 빠른 롤백 불가</td>
    </tr>
  </tbody>
</table>
<hr>
<br>
<h2>배포 절차 설명서 (Manual Deployment Guide)</h2>
<h3>1. 기본 배포 일정</h3>
<p>
<ul>
  <li><strong>배포 시점:</strong> 매주 금요일 18:00</li>
  <li><strong>배포 주체:</strong> 각 파트별 담당자가 역할별로 순차적으로 수행</li>
  <li><strong>배포 방식:</strong> GCP 단일 인스턴스 내 수작업 배포</li>
</ul>

<hr>

<h3>2. 담당자 및 역할 분담</h3>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr><th>파트</th><th>담당자</th><th>주요 역할</th></tr>
  </thead>
  <tbody>
    <tr><td>프론트엔드</td><td>noah</td><td>로컬 빌드, GCP 인스턴스로 파일 전송, Nginx 재시작</td></tr>
    <tr><td>백엔드</td><td>sophie</td><td>서버 코드 업데이트, 의존성 설치, 서버 프로세스 재시작</td></tr>
    <tr><td>AI</td><td>evan</td><td>모델 업데이트, 추론 서버 점검 및 재시작</td></tr>
  </tbody>
</table>

<hr>

<h3>3. 사용 도구</h3>
<ul>
  <li><strong>GCP 인스턴스</strong> (Ubuntu 22.04 기준)</li>
  <li><strong>Git</strong>: 코드 버전 관리</li>
  <li><strong>Nginx</strong>: 정적 파일 서빙 (프론트)</li>
  <li><strong>Gradle</strong>: 백엔드(Spring Boot) 애플리케이션 빌드 도구</li>
  <li><strong>Java (JDK 21)</strong>: 스프링 부트 애플리케이션 실행 환경</li>
  <li><strong>Gunicorn</strong>: 백엔드 및 AI 서버 실행</li>
  <li><strong>Systemd</strong>: 백엔드 및 AI 서버 프로세스를 서비스로 관리 (시작/중지/재시작)</li>
  <li><strong>ftp / ssh</strong>: 파일 전송 및 원격 접속</li>
</ul>

<hr>

<h3>4. 예상 소요 시간 및 다운타임</h3>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr><th>작업 항목</th><th>소요 시간</th><th>다운타임 발생 여부</th><th>비고</th></tr>
  </thead>
  <tbody>
    <tr><td>프론트 배포</td><td>약 2분</td><td>없음</td><td>정적 파일 교체</td></tr>
    <tr><td>백엔드 배포</td><td>약 5분</td><td>있음 (최대 30초)</td><td>서버 재시작 시</td></tr>
    <tr><td>AI 서버 배포</td><td>약 5분</td><td>있음 (최대 1분)</td><td>모델 교체 및 재시작 시</td></tr>
  </tbody>
</table>

<hr>

<h3>5. 배포 절차</h3>

<h4>1단계: 사전 점검 (17:00~18:00)</h4>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr><th>항목</th><th>담당자</th><th>체크 여부</th></tr>
  </thead>
  <tbody>
    <tr><td>모든 코드가 main 브랜치에 병합되었는가?</td><td>전체</td><td>[ ]</td></tr>
    <tr><td>.env 등 환경 설정은 최신 상태인가?</td><td>백엔드/AI</td><td>[ ]</td></tr>
    <tr><td>에러 로그 확인 및 이슈 클리어</td><td>전체</td><td>[ ]</td></tr>
    <tr><td>사용자 트래픽 적은 시간대인지 확인</td><td>전체</td><td>[ ]</td></tr>
    <tr><td>기존 버전 백업(옵션)</td><td>백엔드/AI</td><td>[ ]</td></tr>
  </tbody>
</table>

<h4>2단계: 프론트엔드 배포 (18:00~18:10)</h4>
<p>- 로컬에서 빌드 후 서버 업로드 및 Nginx 재시작</p>

<h4>3단계: 백엔드 배포 (18:10~18:20)</h4>
<p>- 백엔드 코드 Pull, 의존성 설치, 프로세스 재시작</p>

<h4>4단계: AI 서버 배포 (18:20~18:30)</h4>
<p>- 모델 파일 교체, 서버 재시작 및 테스트</p>

<h4>5단계: 배포 후 점검 (18:30~19:00)</h4>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr><th>점검 항목</th><th>담당자</th><th>방법</th></tr>
  </thead>
  <tbody>
    <tr><td>프론트 화면 정상 작동 여부</td><td>noah</td><td>직접 접속 확인 (브라우저)</td></tr>
    <tr><td>주요 API 응답 확인</td><td>sophie</td><td>Postman / curl 등</td></tr>
    <tr><td>AI 추론 응답 확인</td><td>evan</td><td>테스트 요청 전송</td></tr>
    <tr><td>에러 로그 확인</td><td>전체</td><td><code>journalctl</code>, <code>tail -f</code></td></tr>
    <tr><td>장애 발생 시 롤백 여부 확인</td><td>전체</td><td>이전 태그 or 코드로 복원</td></tr>
  </tbody>
</table>

<hr>

<h3>6. 배포 체크리스트</h3>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr><th>단계</th><th>항목</th><th>완료 여부</th><th>담당자</th><th>비고</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>코드 머지 완료</td><td>[ ]</td><td>전체</td><td>main 브랜치 기준</td></tr>
    <tr><td>2</td><td>프론트 빌드 및 업로드</td><td>[ ]</td><td>noah</td><td>Nginx 재시작 포함</td></tr>
    <tr><td>3</td><td>백엔드 코드 pull 및 서버 재시작</td><td>[ ]</td><td>sophie</td><td>의존성 설치 포함</td></tr>
    <tr><td>4</td><td>AI 모델 업데이트 및 서버 재시작</td><td>[ ]</td><td>evan</td><td>모델 로딩 확인</td></tr>
    <tr><td>5</td><td>기능 확인 (전체 서비스)</td><td>[ ]</td><td>전체</td><td>직접 접속 확인</td></tr>
    <tr><td>6</td><td>에러 로그 및 다운타임 모니터링</td><td>[ ]</td><td>전체</td><td>최소 30분 관찰</td></tr>
  </tbody>
</table>
<hr>
<br>

<h2>구성도 및 기술 명세</h2>

<h3>1. 구성도</h3>
<p>
  Google Cloud Platform(GCP)의 <strong>Compute Engine 단일 인스턴스</strong>에 모든 서비스를 통합 배포하는 구조로 운영되고 있으며, 다음과 같은 흐름으로 동작합니다:
</p>
<ol>
  <li>클라우드 담당자들은 로컬(Local) 환경에서 각각의 서비스를 빌드합니다.</li>
  <li>빌드 결과물(React 정적 파일, Spring Boot JAR, FastAPI 앱, 모델 파일 등)을 <strong>FTP를 통해 GCP 인스턴스로 전송</strong>합니다.</li>
  <li>
    GCP 내 단일 <strong>Compute Engine 인스턴스</strong>에 다음 서비스가 함께 구동됩니다:
    <ul>
      <li>React (정적 파일, Nginx로 제공)</li>
      <li>Spring Boot (Java 21, systemd로 관리)</li>
      <li>FastAPI (Gunicorn으로 실행, systemd 관리)</li>
      <li>MySQL (서버 내 DB, systemctl로 관리)</li>
    </ul>
  </li>
  <li>배포 이후 개발자가 SSH로 접속하여 각 서비스를 <strong>수동으로 재시작</strong>하거나 상태를 점검합니다.</li>
</ol>
<p><em>※ 전체 서비스는 10.160.0.0/24 VPC 내에 위치한 하나의 Compute Engine에서 동작합니다.</em></p>
<br>
<img width="863" height="680" alt="image" src="https://github.com/user-attachments/assets/f896a94c-d90a-4e17-856f-5490dcdf613c" />

<hr>

<h3>2. 주요 기술 요소 명세</h3>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>항목</th>
      <th>내용</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>클라우드 플랫폼</strong></td><td>Google Cloud Platform (GCP)</td></tr>
    <tr><td><strong>네트워크</strong></td><td>VPC 10.160.0.0/24, 외부 접속용 퍼블릭 IP 사용</td></tr>
    <tr><td><strong>서버 인스턴스</strong></td><td>Compute Engine (Ubuntu 22.04, n2-standard-2)</td></tr>
    <tr><td><strong>웹 프론트엔드</strong></td><td>React (정적 파일, Nginx로 서빙)</td></tr>
    <tr><td><strong>백엔드 서비스</strong></td><td>Spring Boot (JAR 파일 실행, Java 21, Gradle)</td></tr>
    <tr><td><strong>AI 서버</strong></td><td>FastAPI + Gunicorn</td></tr>
    <tr><td><strong>데이터베이스</strong></td><td>MySQL (서버 내부 설치, 로컬 접근)</td></tr>
    <tr><td><strong>배포 방식</strong></td><td>로컬 빌드 → FTP 전송 → GCP 인스턴스 배치 → SSH 접속 후 수동 재시작</td></tr>
    <tr><td><strong>배포 도구</strong></td><td>FTP 클라이언트 (FileZilla, CLI <code>ftp</code> 등), SSH (CLI 또는 VSCode Remote)</td></tr>
    <tr><td><strong>프로세스 관리</strong></td><td><code>systemd</code>를 통한 백엔드 및 AI 서버 제어 (<code>systemctl start/stop/restart</code>)</td></tr>
    <tr><td><strong>배포 시기</strong></td><td>매주 금요일 18:00, 수동 운영</td></tr>
    <tr><td><strong>빌드 도구</strong></td><td>Gradle (Spring Boot), npm (React), pip (FastAPI)</td></tr>
    <tr>
      <td><strong>관련 명령어</strong></td>
      <td>
        <ul>
          <li><code>scp</code> 또는 <code>ftp</code>로 파일 전송</li>
          <li><code>sudo systemctl restart spring.service</code></li>
          <li><code>sudo systemctl restart fastapi.service</code></li>
          <li><code>sudo systemctl status nginx</code></li>
          <li><code>sudo tail -f /var/log/syslog</code></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<hr>

<h3>3. GCP 사용 이유</h3>

<strong>GCP vs AWS 시간당 비용 비교</strong>

<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>플랫폼</th>
      <th>인스턴스</th>
      <th>vCPU</th>
      <th>RAM</th>
      <th>시간당 요금 (USD)</th>
      <th>비고</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>GCP</strong></td>
      <td><code>n2-standard-2</code></td>
      <td>2</td>
      <td>8GB</td>
      <td><strong>$0.124718 / 1 hour</strong></td>
      <td><strong>신규 고객을 위한 $300의 무료 크레딧 제공</strong></td>
    </tr>
    <tr>
      <td><strong>AWS</strong></td>
      <td><code>t3.large</code></td>
      <td>2</td>
      <td>8GB</td>
      <td><strong>$0.104 / 1 hour</strong></td>
      <td></td>
    </tr>
  </tbody>
</table>

<p><strong>신규 사용자에게 $300 크레딧 제공</strong></p>
<p>→ MVP 개발 단계에서는 GCP를 사용하는 것이 <strong>비용 부담 없이 충분히 테스트 및 개발이 가능하다고 판단</strong></p>

<h3>💡 한 달 기준 예상 비용 (24시간 × 30일 운영 시)</h3>

<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>플랫폼</th>
      <th>인스턴스</th>
      <th>시간당 요금 (USD)</th>
      <th>월간 요금 (USD)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>GCP</strong></td>
      <td><code>n2-standard-2</code></td>
      <td>$0.124718</td>
      <td><strong>$89.80</strong></td>
    </tr>
    <tr>
      <td><strong>AWS</strong></td>
      <td><code>t3.large</code></td>
      <td>$0.104</td>
      <td><strong>$74.88</strong></td>
    </tr>
  </tbody>
</table>

<blockquote>
  ⮕ GCP가 AWS보다 시간당 요금은 높지만, 신규 사용자에게 제공되는 $300 크레딧을 활용하면<br>
  초기 3개월 동안 실질적으로 <strong>비용 부담 없이 테스트 및 개발</strong>이 가능
</blockquote>

<hr>

<h3>4. 배포 전/후 상태 요약</h3>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>단계</th>
      <th>상태</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>배포 전</strong></td><td>로컬에서 모든 서비스 빌드, 빌드 아티팩트 생성</td></tr>
    <tr><td><strong>전송 중</strong></td><td>FTP로 산출물을 GCP 서버에 업로드</td></tr>
    <tr><td><strong>배포 후</strong></td><td>각 서비스 수동 재시작 (<code>systemctl</code>, Nginx reload 등) 후 동작 상태 점검</td></tr>
  </tbody>
</table>
<hr>
<br>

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