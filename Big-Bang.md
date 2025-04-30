# 1단계: Big Bang 방식 수작업 배포 설계

## 1.수작업 배포 아키텍처 다이어그램: 
현재 서비스의 서버 구성과 CI배포 과정을 나타낸 그림. (예: 단일 서버 구조, 배포 전후 서버 상태 등 한눈에 볼 수 있게 도식화)
<img width="863" height="680" alt="image" src="https://github.com/user-attachments/assets/1f1d65b8-3474-4241-9242-407bb0eb7d0e" />

<br>
## 2.배포 절차 설명서: 
수작업으로 배포하는 전 과정을 단계별로 서술한 문서. 담당자 역할, 사용 도구, 수행 명령어, 예상 소요 시간 및 **다운타임** 계획 등을 명확히 기술합니다. (표 형식으로 **배포 체크리스트**를 제시하는 것도 좋습니다.)
<br>
## 3.도입 배경 및 한계 분석: 
왜 이러한 Big Bang 배포 방식을 현재 채택하게 되었는지 서비스 상황에 따른 배경을 설명하고, 이 방식으로 인해 발생할 수 있는 문제점을 정량적/구체적으로 분석합니다. (예: *"*현재 **일일 **배포량 *1*건 **수준으로 **수작업으로도 **처리 **가능하나*,* 배포 **시 **약 *5*분간 **서비스 **중단 **발생*"* 등)
<br>
## 4.추가 자료(선택): 
이해를 돕기 위한 보조 자료가 있다면 포함 가능합니다. 예를 들어, 배포 절차를 시간 순으로 나열한 **플로우차트**, 수작업 배포와 자동화 배포를 비교한 **표** 등을 활용해도 좋습니다.

<br>
<br>

***



## 🧐 Big Bang 배포 방식: 도입 배경 및 한계 분석

### 1. 도입 배경 (왜 Big Bang 배포를 선택했는가?)

현재 우리 팀은 프론트엔드, 백엔드(Spring Boot), AI 서버(FastAPI)를 **AWS 단일 인스턴스에서 한 번에 동시에 배포하는 Big Bang 방식**을 사용하고 있습니다.

이러한 방식을 채택한 배경은 다음과 같습니다:

| 이유               | 부가 설명                                                                                                                                         |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| 초기 서비스 단계     | - 사용자 수와 기능 수가 150명으로 제한적이라, 복잡한 배포 구조 없이 한 번에 전체를 업데이트하는 것이 효율적  <br>- MVP 단계이기 때문에, 배포 자동화보다는 빠른 개발에 집중하기 위함 |
| 트래픽이 낮음        | - 하루 10건 이하의 변경 사항, 아침 코딩테스트 시간에 최대 동시접속자 150명 이내 수준으로 예상                                                                 |
| 초기 구축 비용 최소화 | - 인프라 구성, 도구 학습(CI/CD, Docker, 로드밸런서 등) 없이도 빠르게 배포가 가능                                                                             |
| 리소스 부족         | - 별도의 DevOps 인력이 없고, 클라우드 팀원들이 인프라 구성 경험도 적기 때문에 서버 하나로 모든 서비스를 통합 관리하는 방식이 적합                                        |
| 배포 빈도 낮음       | - 현재는 일주일에 1회, 금요일 오후 6시에만 배포가 진행되며, 변경량도 크지 않을 것으로 예상되어 Big Bang 방식으로도 충분히 통제 가능한 수준이라고 예상                        |

---

### 2. 현행 배포 방식 정의

아래와 같은 순서로 **수작업 기반 Big Bang 배포**를 진행하려고 합니다:

#### 💡 배포 절차 요약

1. 로컬에서 각각의 서비스(React, Spring Boot, FastAPI)를 빌드  
2. AWS 서버에 SSH 접속  
3. `scp`로  빌드 결과물을 AWS의 Compute Engine에 업로드  
4. 각 서비스의 실행 스크립트를 수동으로 실행  
    - MySQL은 AWS 인스턴스 내에서 이미 상시 실행 중  
5. 배포 완료 후 수동으로 정상 동작 여부 확인  

---

### 3. 한계 및 문제점 분석

하지만 이러한 방식은 다음과 같은 **정량적/정성적 문제**를 야기할 수 있습니다.

<!-- 표는 HTML 그대로 유지 -->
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

---

## 📝 배포 절차 설명서 (Manual Deployment Guide)

### 1. 기본 배포 일정

- **배포 시점:** 매주 금요일 18:00  
- **배포 주체:** 각 파트별 담당자가 역할별로 순차적으로 수행  
- **배포 방식:** AWS 단일 인스턴스 내 수작업 배포  

---

### 2. 담당자 및 역할 분담

| 파트       | 담당자 | 주요 역할 |
|------------|--------|------------------------------------------------------------------|
| 프론트엔드 | noah   | 프론트엔드 코드 로컬 빌드, AWS 인스턴스로 빌드 파일 전송, 배포 및 Nginx 설정 |
| 백엔드     | sophie | 백엔드 코드 로컬 빌드, 의존성 설치, AWS 인스턴스로 빌드 파일 전송, 서버 실행 및 배포 확인 |
| AI         | evan   | AWS 인스턴스로 AI 코드 전송, 모델 및 API 서버 배포 |

---

### 3. 사용 도구

- **AWS 인스턴스** (Ubuntu 22.04 기준)
- **Git**: 코드 버전 관리
- **Nginx**: 정적 파일 서빙
- **Gradle**: Spring Boot 빌드
- **Java 21**
- **Gunicorn**: FastAPI 실행
- **Systemd**: 서비스 관리
- **SCP / SSH**: 파일 전송 및 접속

---

### 4. 예상 소요 시간 및 다운타임

| 작업 항목     | 소요 시간 | 다운타임 | 비고 |
|---------------|-----------|-----------|------|
| 프론트 배포    | 약 1분     | 없음      | 정적 파일 단순 복사 |
| 백엔드 배포    | 약 2~3분     | 있음 (최대 30초) | 프로세스 종료 후 jar 실행 및 헬스체크 포함 |
| AI 서버 배포   | 약 2~3분     | 있음 (최대 1분)  | gunicorn 재시작 및 모델 로딩 포함 |

---

### 5. 다운 타임 발생 시 혹은 배포 실패 시 시나리오 - HTML Maintenance Page

#### 📌 목적
배포 중 다운타임이 발생하거나 서버가 정상 작동하지 않을 경우, 사용자에게 서비스 점검 안내 페이지(공지사항)를 표시하여 사용자 혼란을 방지합니다.


#### 📁 디렉토리 구조

```bash
/var/www/html/
├── index.html              # 정상 페이지
├── maintenance.html        # 점검 안내 페이지

```

#### 📄 nginx.conf
```
server {
    listen 80;
    server_name ourservice_domain.com;

    if (-f /var/www/html/MAINTENANCE_MODE) {
        root /var/www/html;
        index maintenance.html;
    }
}
```
---

### 6. 수동 롤백 전략
📑 전략 설명 : 
> 배포 과정에서 문제가 발생할 경우, 사전에 백업해둔 버전으로 빠르게 복원하여 서비스 중단 시간을 최소화합니다. 특히 헬스체크(Healthcheck) 단계에서 응답 코드가 200 OK가 아닐 경우, 자동으로 이전 상태로 되돌리는 전략입니다.
```bash
#deploy.sh의 일부 코드

if [ "$HEALTH" -ne 200 ]; then
  echo "❌ 헬스체크 실패. 롤백 시작"

  echo "🔁 프론트엔드 롤백"
  rm -rf /var/www/html/*
  cp -r $BACKUP_DIR/frontend/* /var/www/html/

  echo "🔁 백엔드 롤백"
  pkill -f 'java -jar'
  cp $BACKUP_DIR/backend/app_rollback.jar $APP_DIR/backend/app.jar
  nohup java -jar $APP_DIR/backend/app.jar --server.port=8080 > ~/logs/app.log 2>&1 &

  echo "🔁 FastAPI 롤백"
  pkill -f 'gunicorn'
  cp $BACKUP_DIR/ai/app_rollback.py $APP_DIR/ai/app.py
  cd $APP_DIR/ai
  nohup gunicorn -w 2 -b 127.0.0.1:8000 app:app > ~/logs/ai.log 2>&1 &

  exit 1
fi
```
<br>

**흐름 요약** 
1. 헬스체크 실패 감지 (HTTP 200이 아닐 경우)

2. 프론트엔드 정적 파일 롤백 (/var/www/html)

3. 백엔드 Spring Boot JAR 교체 및 재시작

4. AI 서버 (FastAPI) 코드 롤백 및 gunicorn 재시작

5. Nginx 점검 페이지는 유지한 채 종료 (exit 1)
   
---

### 7. 배포 절차 요약
**1단계: 사전 점검 (17:00~18:00)**

| 항목 | 담당자 | 체크 |
|------|--------|------|
| 트래픽 적은 시간대인지 확인 | 클라우드 | [ ] |
| 코드 병합 여부 확인 | 클라우드 | [ ] |
| .env 최신 상태 확인 | 클라우드 | [ ] |
| 로컬에서 빌드가 정상적으로 완료되었는지 확인               | 클라우드 | [ ]        |
| 빌드 산출물이 올바른 경로에 있는지 확인                     | 클라우드 | [ ]        |
| `scp` 대상 인스턴스의 IP 및 SSH 접근이 가능한지 확인         | 클라우드 | [ ]        |
| 인스턴스 디스크 용량이 충분한지 확인                        | 클라우드 | [ ]        |
| 롤백을 위한 백업 스크립트 및 절차가 준비되었는지 확인         | 클라우드 | [ ]        |
| 헬스체크 API 주소 및 상태 확인 방법이 명확히 정의되어 있는지 확인 | 클라우드 | [ ]        |
<br>

**2단계: 프론트엔드 배포 (18:00~18:10)**  
- 로컬 빌드 -> scp로 빌드 결과물 업로드 -> Nginx로 서빙

**3단계: 백엔드 배포 (18:10~18:20)**  
- 로컬 빌드 → scp로 jar 파일 업로드 → EC2 접속해서 실행

**4단계: AI 서버 배포 (18:20~18:30)**  
- scp로 코드 업로드 -> EC2 접속해서 실행

**5단계: 배포 후 점검 (18:30~19:00)**

| 점검 항목         | 담당자 | 점검 방법                           |
|------------------|--------|------------------------------------|
| 프론트엔드 작동 확인 | noah   | 브라우저에서 주요 페이지 직접 확인 (새로고침 포함) |
| 백엔드 작동 확인     | sophie | `curl`, Postman으로 주요 API 호출 테스트 |
| AI 응답 확인        | evan   | API 호출로 모델 응답 확인 (예: 챗, 추천 등) |
| 로그 확인           | 전체   | `tail -f`, `journalctl -u 서비스명` 등으로 오류 여부 확인 |
| 롤백 여부 확인      | 전체   | 백업본 복구 여부, 롤백 스크립트 정상 작동 확인 |

#### 💡 전체 단계 요약
```
[1] 프론트 및 백엔드 코드를 로컬에서 빌드
[2] SCP를 통해 EC2 서버에 빌드 산출물 혹은 코드 업로드
    [2-1] 프론트엔드: build/ -> /home/ubuntu/frontend/
    [2-2] 백엔드: app.jar -> /home/ubuntu/backend/app.jar
    [2-3] AI 모델: app.py -> /home/ubuntu/ai/app.py
[3] EC2에서 배포 스크립트(deploy.sh) 수동 실행
    [3-1] 기존 프로세스 종료 -> 백업 수행 -> 신규 파일 복사 및 실행
    [3-2] 10초 후 헬스체크 수행 -> 실패 시 자동 롤백
    [3-3] 헬스체크 통과 시 성공 메시지 출력
[4] 수동 체크리스트 기반 점검
[5] 배포 완료 보고
```
---
### 8. 배포 스크립트(deploy.sh)

```bash
#!/bin/bash

APP_DIR="/home/ubuntu/app"
BACKUP_DIR="/home/ubuntu/backups"
MAINTENANCE_MARKER="/var/www/html/MAINTENANCE_MODE"
NGINX_CONF_TEST="nginx -t"
NGINX_RELOAD="systemctl reload nginx"

# ✅ 점검 모드 ON
echo "[STEP 1] 점검 모드 활성화..."
touch $MAINTENANCE_MARKER
$NGINX_CONF_TEST && $NGINX_RELOAD

echo "🛑 기존 프로세스 종료"
pkill -f 'java -jar' || true
pkill -f 'gunicorn' || true
sudo systemctl stop nginx || true

echo "📦 백업 수행"
# 프론트엔드
cp -r /var/www/html/* $BACKUP_DIR/frontend/ # 롤백용

# 백엔드(Spring Boot)
cp $APP_DIR/backend/app.jar $BACKUP_DIR/backend/app_rollback.jar  # 롤백용

# FastAPI
cp $APP_DIR/ai/app.py $BACKUP_DIR/ai/app_rollback.py  # 롤백용

echo "🚀 서비스 실행"
nohup java -jar $APP_DIR/backend/app.jar > ~/logs/app.log 2>&1 &
nohup gunicorn -w 2 -b 127.0.0.1:8000 app:app > ~/logs/ai.log 2>&1 &
sudo systemctl start nginx

MAX_RETRY=3
RETRY=0
HEALTH=0

echo "🔍 헬스체크 수행 중..."
while [ $RETRY -lt $MAX_RETRY ]; do # 재시도 3회까지 가능
  sleep 5
  HEALTH=$(curl -s -o /dev/null -w "%{http_code}" --max-redirs 0 http://localhost:8080/healthcheck) # 리다이렉션 방지
  echo "📡 응답 코드: $HEALTH (시도 ${RETRY}/${MAX_RETRY})"

  if [ "$HEALTH" -eq 200 ]; then
    break
  fi

  RETRY=$((RETRY + 1))
done

if [ "$HEALTH" -ne 200 ]; then
  echo "❌ 헬스체크 실패. 롤백 시작"

  echo "🔁 프론트엔드 롤백"
  rm -rf /var/www/html/*
  cp -r $BACKUP_DIR/frontend/* /var/www/html/

  echo "🔁 백엔드 롤백"
  pkill -f 'java -jar'
  cp $BACKUP_DIR/backend/app_rollback.jar $APP_DIR/backend/app.jar
  nohup java -jar $APP_DIR/backend/app.jar --server.port=8080 > ~/logs/app.log 2>&1 &

  echo "🔁 FastAPI 롤백"
  pkill -f 'gunicorn'
  cp $BACKUP_DIR/ai/app_rollback.py $APP_DIR/ai/app.py
  cd $APP_DIR/ai
  nohup gunicorn -w 2 -b 127.0.0.1:8000 app:app > ~/logs/ai.log 2>&1 &

  exit 1
fi

echo "✅ 배포 및 헬스체크 성공"

# ✅ 점검 모드 OFF
echo "[STEP 6] 점검 모드 해제..."
rm -f $MAINTENANCE_MARKER
$NGINX_CONF_TEST && $NGINX_RELOAD

echo "✅ 배포 성공 및 점검 모드 해제 완료!"

```


---

### 9. 배포 체크리스트

| 단계 | 항목                    | 완료 | 담당자 | 비고                |
|------|-------------------------|------|--------|---------------------|
| 1    | 코드 병합 완료           | [ ]  | 전체   | `main` 기준         |
| 2    | 프론트엔드 빌드 및 업로드 | [ ]  | noah   | Nginx 재시작 포함   |
| 3    | 백엔드 빌드 및 재시작     | [ ]  | sophie | 의존성 포함         |
| 4    | AI 재시작               | [ ]  | evan   | 모델 확인           |
| 5    | 기능 확인               | [ ]  | 전체   | 직접 확인           |
| 6    | 로그 및 다운타임 모니터링 | [ ]  | 전체   | 30분 관찰           |


---

## ✍🏻 구성도 및 기술 명세

### 1. 구성도

모든 서비스는 AWS 단일 EC2 인스턴스에 통합 배포되며 다음과 같은 흐름을 따릅니다:

1. 로컬에서 서비스 빌드  
2. `scp`로 AWS에 전송  
3. EC2 내 Nginx, Spring Boot, FastAPI, MySQL 구동  
4. SSH 접속 후 수동 재시작  

<img width="863" height="680" alt="image" src="https://github.com/user-attachments/assets/1f1d65b8-3474-4241-9242-407bb0eb7d0e" />


---

### 2. 주요 기술 요소 명세

| 항목         | 내용 |
|--------------|------|
| 클라우드     | AWS |
| VPC          | 기본 VPC |
| 인스턴스     | EC2 t3.medium (Ubuntu 22.04) |
| 프론트엔드   | React + Nginx |
| 백엔드       | Spring Boot (Java 21) |
| AI 서버      | FastAPI + Gunicorn |
| DB           | MySQL (로컬 설치) |
| 배포 방식    | 로컬 빌드 → scp 전송 → 수동 재시작 |
| 배포 도구    | scp, ssh |
| 프로세스 관리 | systemd |
| 빌드 도구    | Gradle, npm, pip |
| 관련 명령어 | - `scp` 또는 `scp`로 파일 전송<br> - `sudo systemctl restart spring.service`<br> - `sudo systemctl restart fastapi.service`<br> - `sudo systemctl status nginx`<br> - `sudo tail -f /var/log/syslog` |

---

### 3. Nginx 사용 이유
Nginx는 대용량 트래픽을 처리하기 위해 가벼움과 높은 성능을 목표로 하는 경량 서버입니다.

#### ✏️ 차이점 표

| 항목 | Nginx | Apache |
|:---|:---|:---|
| 아키텍처 | 이벤트 기반 (비동기) | 프로세스/스레드 기반 (동기) |
| 요청 처리 방식 | 비동기, 비차단 (Non-blocking) | 스레드/프로세스 당 요청 1개 처리 |
| 성능 (고트래픽) | 매우 뛰어남 (적은 리소스 사용) | 부하 시 성능 급격히 저하 가능 |
| 정적 파일 처리 | 빠름 (내부 최적화) | 상대적으로 느림 |
| 동적 컨텐츠 처리 | 외부 FastCGI, Proxy 연동 | 자체 모듈로 직접 처리 (mod_php 등) |
| 리버스 프록시, 로드밸런서 | 기본 내장 (아주 강력) | 부가 모듈 설치 필요 |
| 메모리 사용량 | 낮음 (경량화) | 높음 (스레드 수에 비례) |
| 설정 난이도 | 비교적 단순하고 명확 | 유연하지만 복잡할 수 있음 |
| 사용 용도 | 정적 파일 서빙, 리버스 프록시, 고성능 API 서버 | 동적 콘텐츠 서버 (PHP+Apache 전통 조합) |
| HTTP/2, gRPC 지원 | 네이티브 지원 | 일부 버전에서 모듈 추가 필요 |

---

#### ✏️ 왜 Nginx를 사용하는가?

- **고성능, 고효율**  
  - 수천 ~ 수만 개의 동시 연결을 적은 메모리로 처리 가능 (이벤트 기반)

- **정적 파일 서빙에 최적**  
  - React의 빌드된 정적 파일을 빠르게 전달

- **리버스 프록시 및 로드밸런서 기능 강력**  
  - 여러 API 서버로 트래픽 분산, 서버 간 연결 최적화에 뛰어남

- **경량화된 메모리 사용**  
  - 적은 RAM에서도 많은 요청을 효율적으로 처리 가능

- **SPA (Single Page Application) 호환성**  
  - React 앱에서 새로고침 이슈를 `try_files $uri /index.html;`로 해결

- **HTTPS/SSL 설정이 간단**  
  - Let's Encrypt와의 통합이 쉬워 무료 SSL 적용이 수월

- **컨테이너/클라우드 친화적**  
  - Docker, Kubernetes 환경에서도 가볍고 빠르게 동작

---

#### ✏️ 요약
> **고성능**, **적은 리소스**, **SPA 지원**, **리버스 프록시 기능 강화** ➔ React, FastAPI 같은 현대적 웹 서비스를 운영할 때는 Nginx가 훨씬 유리합니다.

---


### 4. AWS 사용 이유

**AWS vs GCP 비교**

| 항목 | AWS | GCP |
|------|-----|-----|
| 시장 점유율 | 글로벌 1위, 가장 많은 사용 기업 보유 | 3위, 빠르게 성장 중 |
| 글로벌 인프라 | 리전 및 가용 영역 최다 → 멀티 리전/멀티 AZ 구성 용이 | 리전 수는 적지만, 지속적으로 신규 리전 확장 중 |
| 강점 | 안정성 높은 EC2, 다양한 서비스 조합, 서드파티 연동 쉬움 | BigQuery, Vertex AI 등 **데이터 및 AI 분석 서비스**에 강점 |
| 비용 정책 | 스팟 인스턴스, 세이빙 플랜 등 **장기 운영에 유리한 절감 옵션** 다양 | 초반 비용 저렴, 지속적 할인 정책으로 **스타트업에 유리한 가격 경쟁력** 보유 |
| 개발 편의성 | 설정은 복잡하지만 성숙한 생태계, 레퍼런스 풍부 | GCP 콘솔 UI 직관적, Firebase·Colab 등 **개발자 친화적 툴** 강력 |
| 추천 시나리오 | **대규모 트래픽**, 복잡한 마이크로서비스, 하이브리드/멀티 클라우드 전략 | **데이터 분석**, 머신러닝 모델 학습/배포, 빠른 MVP 구축 |
| 우리 서비스 관점 | React, Spring Boot, FastAPI, MySQL 등 서비스 핵심 구성 → **안정적 서비스 운영 기반 마련** | 추후 AI 기능 도입 시, GPU 서버를 GCP에 구성하여 **AI 연산을 효율적으로 분리 운영** |

#### 📝 부가 설명

> 현재 **MVP 단계**에서는 빠른 개발과 안정적인 서비스 구성을 위해 **AWS를 메인 인프라**로 채택하여 프론트엔드, 백엔드, AI 서버 및 DB를 통합 구성합니다. 추후 AI 기능이 고도화되어 **GPU 자원**이 필요해질 경우, **GCP의 AI 특화 서비스**와 **GCP의 신규 회원 크레딧**을 활용하여 **AI 서버만 별도로 구성**할 계획입니다. 이를 통해 각 클라우드의 장점을 극대화하는 **멀티 클라우드 전략**을 실현할 수 있습니다.

---
### 5. T3 사용 이유

### 📊 T3, T3a, T4g 인스턴스 비교표

| 항목                   | T3                         | T3a                        | T4g (Graviton2)              |
|------------------------|----------------------------|----------------------------|------------------------------|
| 아키텍처               | x86_64 (Intel)             | x86_64 (AMD)               | ARM (AWS Graviton2)         |
| 가격                   | 보통 수준                  | 약 10% 저렴                | 가장 저렴                    |
| 성능                   | 기준 성능                  | T3와 유사                  | 높은 성능 / 코어당 효율 우수 |
| 호환성                 | 높음 (기존 시스템과 적합) | 높음                       | 일부 라이브러리 호환성 문제 |
| 안정성                 | 검증됨                     | 안정적                     | 신규 워크로드에 적합        |
| 크레딧 기반 CPU 사용   | O                          | O                          | O                            |
| 지원 OS 및 툴체인      | 광범위하게 지원            | 동일                       | 일부 x86용 패키지 미지원    |

📌 최종 선택: **T3 인스턴스**  
> 이유: T4g가 성능·비용 면에서 유리하나, **라이브러리 호환성 문제**로 인해 현재 시스템과의 **안정적 통합**을 위해 x86 기반의 T3가 최적

---

### 6. 예상 비용 (24시간*30일)

| 항목 | 비용 |
|------|------|
| **기본 vpc** | 기본 vpc 자체는 무료, 다른 aws 서비스, 데이터 전송, 추가 기능에 대한 요금 발생 |
| **t3.medium** | $37.96 (시간당 $0.052) |
| **S3 standard** | $0.025/GB |
| **Route53** | $0.50/월(호스팅존) + $0.40/백만 쿼리(DNS 조회 쿼리) |

---

### 7. 배포 전/후 상태 요약

| 단계 | 상태 |
|------|------|
| **배포 전** | 로컬에서 모든 서비스 빌드, 빌드 산출물 생성 |
| **전송 중** | scp로 산출물을 AWS 서버에 업로드 |
| **배포 후** | 각 서비스 수동 재시작 (`systemctl`, Nginx reload 등) 후 동작 상태 점검 |
