<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>
<h2>Big Bang 배포 방식: 도입 배경 및 한계 분석</h2>
<h3>1. 도입 배경 (왜 Big Bang 배포를 선택했는가?)</h3>
<p>현재 우리 팀은 프론트엔드, 백엔드(Spring Boot), AI 서버(FastAPI)를 <strong>AWS 단일 인스턴스에서 한 번에 동시에 배포하는 Big Bang 방식</strong>을 사용하고 있습니다.</p>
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
<li>AWS 서버에 SSH 접속</li>
<li><code>scp</code>로  빌드 결과물을 AWS의 Compute Engine에 업로드</li>
<li>각 서비스의 실행 스크립트를 수동으로 실행
<ol>
<li>MySQL은 AWS 인스턴스 내에서 이미 상시 실행 중</li>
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
      <td>- AWS <code>t3.medium</code> 기준: vCPU 2개, 메모리 4GB<br><br>- Spring Boot와 FastAPI 모두 JVM/Python 런타임 사용 → 메모리 사용량 증가<br><br>- 예상 부하: React 정적 파일 요청 + API 요청 병행 시, CPU 사용률 90% 이상 도달 가능성 → 요청 지연 / DB 응답 지연 발생</td>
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
      <td>- 트래픽이 FastAPI에 몰려도 FastAPI만 따로 늘릴 수 없음 → 전체 인스턴스 스펙을 올리는 수직 확장만 가능 → 비용 비효율 (예: t3.medium → t3.large 변경)</td>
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
  <li><strong>배포 방식:</strong> AWS 단일 인스턴스 내 수작업 배포</li>
</ul>

<hr>

<h3>2. 담당자 및 역할 분담</h3>
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr><th>파트</th><th>담당자</th><th>주요 역할</th></tr>
  </thead>
  <tbody>
    <tr><td>프론트엔드</td><td>noah</td><td>프론트엔드 코드 로컬 빌드, AWS 인스턴스로 빌드 파일 전송, 배포 및 Nginx 설정</td></tr>
    <tr><td>백엔드</td><td>sophie</td><td>백엔드 코드 로컬 빌드, 의존성 설치, AWS 인스턴스로 빌드 파일 전송, 서버 실행 및 배포 확인</td></tr>
    <tr><td>AI</td><td>evan</td><td>AI 코드 로컬 빌드, AWS 인스턴스로 빌드 파일 전송, 모델 및 API 서버 배포</td></tr>
  </tbody>
</table>

<hr>

<h3>3. 사용 도구</h3>
<ul>
  <li><strong>AWS 인스턴스</strong> (Ubuntu 22.04 기준)</li>
  <li><strong>Git</strong>: 코드 버전 관리</li>
  <li><strong>Nginx</strong>: 정적 파일 서빙 (프론트)</li>
  <li><strong>Gradle</strong>: 백엔드(Spring Boot) 애플리케이션 빌드 도구</li>
  <li><strong>Java (JDK 21)</strong>: 스프링 부트 애플리케이션 실행 환경</li>
  <li><strong>Gunicorn</strong>: 백엔드 및 AI 서버 실행</li>
  <li><strong>Systemd</strong>: 백엔드 및 AI 서버 프로세스를 서비스로 관리 (시작/중지/재시작)</li>
  <li><strong>scp / ssh</strong>: 파일 전송 및 원격 접속</li>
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
    <tr><td>사용자 트래픽 적은 시간대인지 확인</td><td>클라우드</td><td>[ ]</td></tr>
    <tr><td>모든 코드가 main 브랜치에 병합되었는가?</td><td>클라우드</td><td>[ ]</td></tr>
    <tr><td>.env 등 환경 설정은 최신 상태인가?</td><td>클라우드</td><td>[ ]</td></tr>
    <tr><td>에러 로그 확인 및 이슈 클리어</td><td>클라우드</td><td>[ ]</td></tr>
    <tr><td>기존 버전 백업(옵션)</td><td>클라우드</td><td>[ ]</td></tr>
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
    <tr><td>AI 응답 확인</td><td>evan</td><td>테스트 요청 전송</td></tr>
    <tr><td>에러 로그 확인</td><td>전체</td><td><code>journalctl</code>, <code>tail -f</code></td></tr>
    <tr><td>장애 발생 시 롤백 여부 확인</td><td>전체</td><td>이전 태그 or 백업본으로 복원</td></tr>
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
    <tr><td>3</td><td>백엔드 코드 빌드 및 서버 재시작</td><td>[ ]</td><td>sophie</td><td>의존성 설치 포함</td></tr>
    <tr><td>4</td><td>AI 코드 빌드 및 서버 재시작</td><td>[ ]</td><td>evan</td><td>모델 로딩 확인</td></tr>
    <tr><td>5</td><td>기능 확인 (전체 서비스)</td><td>[ ]</td><td>전체</td><td>직접 접속 확인</td></tr>
    <tr><td>6</td><td>에러 로그 및 다운타임 모니터링</td><td>[ ]</td><td>전체</td><td>최소 30분 관찰</td></tr>
  </tbody>
</table>
<hr>
<br>

<h2>구성도 및 기술 명세</h2>

<h3>1. 구성도</h3>
<p>
  Amazon Web service(AWS)의 <strong>단일 인스턴스</strong>에서 모든 서비스를 통합 배포하는 구조로 운영되고 있으며, 다음과 같은 흐름으로 동작합니다:
</p>
<ol>
  <li>클라우드 담당자들은 로컬(Local) 환경에서 각각의 서비스를 빌드합니다.</li>
  <li>빌드 결과물(React 정적 파일, Spring Boot JAR, FastAPI 앱, 모델 파일 등)을 <strong>scp를 통해 AWS 인스턴스로 전송</strong>합니다.</li>
  <li>
    AWS 내 단일 <strong>EC2 인스턴스</strong>에서 우리의 서비스가 구동됩니다:
    <ul>
      <li>React (정적 파일, Nginx로 제공)</li>
      <li>Spring Boot (Java 21, systemd로 관리)</li>
      <li>FastAPI (Gunicorn으로 실행, systemd 관리)</li>
      <li>MySQL (서버 내 DB, systemctl로 관리)</li>
    </ul>
  </li>
  <li>배포 이후 개발자가 SSH로 접속하여 각 서비스를 <strong>수동으로 재시작</strong>하거나 상태를 점검합니다.</li>
</ol>
<p><em>※ 전체 서비스는 10.160.0.0/24 VPC 내에 위치한 하나의 EC2 인스턴스에서 동작합니다.</em></p>
<br>
<img width="863" height="680" alt="image" src="https://github.com/user-attachments/assets/44244ea6-36b9-4b48-b431-847e132508d0" />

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
    <tr><td><strong>클라우드 플랫폼</strong></td><td>Amazon Web services (AWS)</td></tr>
    <tr><td><strong>네트워크</strong></td><td>VPC 10.160.0.0/24, 외부 접속용 퍼블릭 IP 사용</td></tr>
    <tr><td><strong>서버 인스턴스</strong></td><td>EC2 (Ubuntu 22.04, t3.medium)</td></tr>
    <tr><td><strong>웹 프론트엔드</strong></td><td>React (정적 파일, Nginx로 서빙)</td></tr>
    <tr><td><strong>백엔드 서비스</strong></td><td>Spring Boot (JAR 파일 실행, Java 21, Gradle)</td></tr>
    <tr><td><strong>AI 서버</strong></td><td>FastAPI + Gunicorn</td></tr>
    <tr><td><strong>데이터베이스</strong></td><td>MySQL (서버 내부 설치, 로컬 접근)</td></tr>
    <tr><td><strong>배포 방식</strong></td><td>로컬 빌드 → scp 전송 → AWS 인스턴스 배치 → SSH 접속 후 수동 재시작</td></tr>
    <tr><td><strong>배포 도구</strong></td><td>scp 클라이언트 (FileZilla, CLI <code>scp</code> 등), SSH (CLI 또는 VSCode Remote)</td></tr>
    <tr><td><strong>프로세스 관리</strong></td><td><code>systemd</code>를 통한 백엔드 및 AI 서버 제어 (<code>systemctl start/stop/restart</code>)</td></tr>
    <tr><td><strong>배포 시기</strong></td><td>매주 금요일 18:00, 수동 운영</td></tr>
    <tr><td><strong>빌드 도구</strong></td><td>Gradle (Spring Boot), npm (React), pip (FastAPI)</td></tr>
    <tr>
      <td><strong>관련 명령어</strong></td>
      <td>
        <ul>
          <li><code>scp</code> 또는 <code>scp</code>로 파일 전송</li>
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

<h3>3. AWS 사용 이유</h3>

<strong>AWS vs GCP 비교</strong>

<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>항목</th>
      <th>AWS</th>
      <th>GCP</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>시장 점유율</td>
      <td>글로벌 1위, 가장 많은 사용 기업 보유</td>
      <td>3위, 빠르게 성장 중</td>
    </tr>
    <tr>
      <td>글로벌 인프라</td>
      <td>리전 및 가용 영역 최다 → 멀티 리전/멀티 AZ 구성 용이</td>
      <td>리전 수는 적지만, 지속적으로 신규 리전 확장 중</td>
    </tr>
    <tr>
      <td>강점</td>
      <td>안정성 높은 EC2, 다양한 서비스 조합, 서드파티 연동 쉬움</td>
      <td>BigQuery, Vertex AI 등 <strong>데이터 및 AI 분석 서비스</strong>에 강점</td>
    </tr>
    <tr>
      <td>비용 정책</td>
      <td>스팟 인스턴스, 세이빙 플랜 등 <strong>장기 운영에 유리한 절감 옵션</strong> 다양</td>
      <td>초반 비용 저렴, 지속적 할인 정책으로 <strong>스타트업에 유리한 가격 경쟁력</strong> 보유</td>
    </tr>
    <tr>
      <td>개발 편의성</td>
      <td>설정은 복잡하지만 성숙한 생태계, 레퍼런스 풍부</td>
      <td>GCP 콘솔 UI 직관적, Firebase·Colab 등 <strong>개발자 친화적 툴</strong> 강력</td>
    </tr>
    <tr>
      <td>추천 시나리오</td>
      <td><strong>대규모 트래픽</strong>, 복잡한 마이크로서비스, 하이브리드/멀티 클라우드 전략</td>
      <td><strong>데이터 분석</strong>, 머신러닝 모델 학습/배포, 빠른 MVP 구축</td>
    </tr>
    <tr>
      <td>우리 서비스 관점</td>
      <td>React, Spring Boot, FastAPI, MySQL 등 서비스 핵심 구성 → <strong>안정적 서비스 운영 기반 마련</strong></td>
      <td>추후 AI 기능 도입 시, GPU 서버를 GCP에 구성하여 <strong>AI 연산을 효율적으로 분리 운영</strong></td>
    </tr>
  </tbody>
</table>

<div>
  <h4>📝 부가 설명</h4>
  <p>
    현재 <strong>MVP 단계</strong>에서는 빠른 개발과 안정적인 서비스 구성을 위해 
    <strong>AWS를 메인 인프라</strong>로 채택하여 프론트엔드, 백엔드, AI 서버 및 DB를 통합 구성합니다.
  </p>
  <p>
    추후 AI 기능이 고도화되어 <strong>GPU 자원</strong>이 필요해질 경우, 
    <strong>GCP의 AI 특화 서비스</strong>와 <strong>GCP의 신규 회원 크레딧</strong>을 활용하여 
    <strong>AI 서버만 별도로 구성</strong>할 계획입니다.
  </p>
  <p>
    이를 통해 각 클라우드의 장점을 극대화하는 <strong>멀티 클라우드 전략</strong>을 실현할 수 있습니다.
  </p>
</div>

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
    <tr><td><strong>전송 중</strong></td><td>scp로 산출물을 AWS 서버에 업로드</td></tr>
    <tr><td><strong>배포 후</strong></td><td>각 서비스 수동 재시작 (<code>systemctl</code>, Nginx reload 등) 후 동작 상태 점검</td></tr>
  </tbody>
</table>
<hr>
<br>
