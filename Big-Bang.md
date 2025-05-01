# 1단계: Big Bang 방식 수작업 배포 설계

## 1. 수작업 배포 아키텍처 다이어그램: 
서비스는 AWS 단일 EC2 인스턴스에 통합 배포되며 아키텍처는 다음과 같습니다.

<img width="860" height="590" alt="image" src="https://github.com/user-attachments/assets/1f1d65b8-3474-4241-9242-407bb0eb7d0e" />


### 주요 기술 요소 명세

| 항목         | 내용 |
|--------------|------|
| 클라우드     | AWS |
| VPC          | 기본 VPC |
| 인스턴스     | EC2 t3.medium (Ubuntu 22.04) |
| 프론트엔드   | React + Nginx |
| 백엔드       | Spring Boot (Java 21) |
| AI 서버      | FastAPI |
| DB           | MySQL (로컬 설치) |
| 배포 방식    | EC2 인스턴스 접속 -> `git pull`로 코드 받아오기 → 배포 스크립트 실행 |
| 배포 도구    | ssh, git |
| 프로세스 관리 | systemd |
| 빌드 도구    | npm, Gradle, pip |

<hr>
<br>

## 2. 배포 절차 설명서: 

### 1. 배포 절차
**1단계: 사전 점검 (17:00~18:00)**

| 항목 | 담당자 | 체크 |
|------|--------|------|
| 트래픽 적은 시간대인지 확인 | 클라우드 | [ ] |
| 최신 코드인지 확인 | 클라우드 | [ ] |
| .env 같은 환경변수 파일 최신화 확인 | 클라우드 | [ ] |
| 인스턴스 디스크 용량이 충분한지 확인                        | 클라우드 | [ ]        |
| 롤백을 위한 백업 스크립트 및 절차가 준비되었는지 확인         | 클라우드 | [ ]        |
| 헬스체크 API 주소 및 상태 확인 방법이 명확히 정의되어 있는지 확인 | 클라우드 | [ ]        |


**2단계: 프론트엔드 배포 (18:00~18:10)**  
- ec2 접속 -> `git pull origin main`으로 코드 최신화 -> build -> Nginx로 서빙

**3단계: 백엔드 배포 (18:10~18:20)**  
- ec2 접속 → `git pull origin main`으로 코드 최신화 → build -> 실행

**4단계: AI 서버 배포 (18:20~18:30)**  
- ec2 접속 → `git pull origin main`으로 코드 최신화 -> 실행

**5단계: 배포 후 점검 (18:30~19:00)**

| 점검 항목         | 담당자 | 점검 방법                           |
|------------------|--------|------------------------------------|
| 프론트엔드 작동 확인 | noah   | 브라우저에서 주요 페이지 직접 확인 (새로고침 포함) |
| 백엔드 작동 확인     | sophie | `curl`, Postman으로 주요 API 호출 테스트 |
| AI 응답 확인        | evan   | API 호출로 모델 응답 확인 (예: 챗, 추천 등) |
| 로그 확인           | 전체   | `tail -f`, `journalctl -u 서비스명` 등으로 오류 여부 확인 |
| 롤백 여부 확인      | 전체   | 백업본 복구 여부, 롤백 스크립트 정상 작동 확인 |



### 2. 배포 일정

- **배포 시점:** 매주 금요일 18:00  
- **배포 주체:** 각 파트별 담당자가 역할별로 순차적으로 수행  
- **배포 방식:** AWS 단일 인스턴스 내 수작업 배포  



### 3. 담당자 및 역할 분담

| 파트       | 담당자 | 주요 역할 |
|------------|--------|------------------------------------------------------------------|
| 프론트엔드 | sophie   | 프론트엔드 배포 스크립트 작성,  Nginx 설정, 프론트엔드 배포 |
| 백엔드     | evan | 백엔드 배포 스크립트 작성, 의존성 설치, 서버 실행 및 배포 확인 |
| AI         | noah   | AI 배포 스크립트 작성, 모델 및 API 서버 배포 |



### 4. 예상 소요 시간 및 다운타임

| 작업 항목     | 소요 시간 | 다운타임 | 비고 |
|---------------|-----------|-----------|------|
| 프론트 배포    | 약 1분     | 없음      | 정적 파일 단순 복사 |
| 백엔드 배포    | 약 2~3분     | 있음 (최대 30초) | 프로세스 종료 후 jar 실행 및 헬스체크 포함 |
| AI 서버 배포   | 약 2~3분     | 있음 (최대 1분)  | gunicorn 재시작 및 모델 로딩 포함 |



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
    server_name ktbkoco.com;

    if (-f /var/www/html/MAINTENANCE_MODE) {
        root /var/www/html;
        index maintenance.html;
    }
}
```

### 6. 배포 스크립트

**프론트엔드 배포 스크립트**
```bash

#!/bin/bash

set -e  # 에러 발생 시 즉시 중단

DOMAIN="ktbkoco.com"
APP_DIR="/home/ubuntu/21-iceT-fe"  # React 프로젝트 경로
BUILD_DIR="$APP_DIR/koco/dist"          # React 빌드 결과물 경로
NGINX_HTML_DIR="/var/www/html"      # Nginx가 서빙하는 경로
PROJECT_SUBDIR="koco"

echo "✅ React 프로젝트 디렉토리 이동"
cd $APP_DIR

echo "✅ 기존 빌드 결과 삭제"
rm -rf $BUILD_DIR

echo "✅ 최신 소스 Pull"
git pull origin main

echo "✅ 프로젝트 디렉토리 이동"
cd $APP_DIR/$PROJECT_SUBDIR

echo "✅ React 앱 빌드"
npm run build

echo "✅ Nginx 경로로 빌드 결과 복사"
sudo rm -rf $NGINX_HTML_DIR/*
sudo cp -r $BUILD_DIR/* $NGINX_HTML_DIR/

echo "✅ Nginx 서버 리로드"
sudo systemctl reload nginx

echo "🎉 배포 완료! React 앱이 http://$DOMAIN 에서 서비스 중"
```
---

**백엔드 배포 스크립트**
```bash



```
---

**FastAPI 배포 스크립트**
```bash



```

<hr>
<br>

## 3.도입 배경 및 한계 분석: 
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



### 2. 한계 및 문제점 분석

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



### 3. AWS 사용 이유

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


### 4. T3 사용 이유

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



### 5. 예상 비용 (24시간*30일)

| 항목 | 비용 |
|------|------|
| **기본 vpc** | 기본 vpc 자체는 무료, 다른 aws 서비스, 데이터 전송, 추가 기능에 대한 요금 발생 | 
| **t3.medium** | $37.96 (시간당 $0.052) |
| **S3 standard** | $0.025/GB |
| **Route53** | $0.50/월(호스팅존) + $0.40/백만 쿼리(DNS 조회 쿼리) |

<hr>
<br>

## 4.추가 자료(선택): 
이해를 돕기 위한 보조 자료가 있다면 포함 가능합니다. 예를 들어, 배포 절차를 시간 순으로 나열한 **플로우차트**, 수작업 배포와 자동화 배포를 비교한 **표** 등을 활용해도 좋습니다.

### 블루 그린 배포 방식

📑 부가 설명 : 
> 블루 그린 배포는 두 개의 환경(블루, 그린)을 운영하며 점진적으로 트래픽을 전환하는 방식입니다. 이 프로젝트에서는 프론트엔드, 백엔드, AI 서버 순으로 각 구성 요소에 대해 헬스체크를 진행하고, 이상이 없는 서비스부터 순차적으로 그린 환경으로 전환합니다. 모든 구성 요소가 그린 환경으로 안전하게 이동한 후에야 최종적으로 트래픽을 완전히 전환합니다. 
트래픽 전환 후에도 블루 환경은 즉시 제거하지 않고, 하루 정도 인스턴스를 중지한 채로 유지하여 문제가 발생할 경우 빠르게 롤백할 수 있는 여지를 마련합니다. 이로써 배포 안정성을 높이고 예기치 못한 장애에 대비할 수 있습니다.

**블루 그린 배포 스크립트(백엔드)**
```bash
#!/bin/bash

# ----------------------------------------
# Koko 서비스 수동 블루그린 배포 스크립트 (Green 서버에서 실행)
# 
# 주요 기능:
# - Git에서 소스코드 클론 → 빌드 → JAR 실행
# - 헬스체크 성공 시 Route53 도메인 스위칭
# - 빌드 실패/헬스체크 실패 시 Slack 알림
# - 헬스체크 실패 시 자동 롤백
# - 기존 Blue 서버 IP는 Route53에서 자동 조회
# ----------------------------------------

# 1. 기본 환경 변수 설정
REPO_URL="https://github.com/your-org/your-repo.git"    # Git 저장소 URL (배포할 프로젝트)
APP_DIR="/home/ec2-user/koko-app"                       # 소스코드를 클론할 디렉터리
BRANCH="main"                                           # 배포할 Git 브랜치
JAR_NAME="koko-app.jar"                                 # 최종 실행할 Spring Boot JAR 파일명
HEALTH_CHECK_URL="http://localhost:8080/health"         # 서버 기동 후 헬스 체크할 엔드포인트
LOG_FILE="/home/ec2-user/deploy.log"                    # 배포 과정을 기록할 로그 파일
DOMAIN_NAME="koko.com"                                  # 운영 도메인명
HOSTED_ZONE_ID="Z1234567890ABCDEF"                      # AWS Route53 Hosted Zone ID
SLACK_WEBHOOK_URL="https://hooks.slack.com/services/xxx/yyy/zzz"  # Slack 알림 Webhook URL

# 2. 현재 운영 중인 Blue 서버 IP를 Route53에서 실시간 조회
echo "[Step] 기존 운영중인 Blue 서버 IP 조회" | tee -a $LOG_FILE
OLD_BLUE_IP=$(aws route53 list-resource-record-sets \
  --hosted-zone-id $HOSTED_ZONE_ID \
  --query "ResourceRecordSets[?Name == '$DOMAIN_NAME.'].[ResourceRecords[0].Value]" \
  --output text)
# → 현재 도메인(A 레코드)이 가리키는 IP를 가져와서 OLD_BLUE_IP에 저장

echo "[Info] 현재 Blue 서버 IP: $OLD_BLUE_IP" | tee -a $LOG_FILE

# Slack 메시지를 보내는 함수 정의
function send_slack_message() {
  local message="$1"
  curl -X POST -H 'Content-type: application/json' --data "{\"text\":\"$message\"}" $SLACK_WEBHOOK_URL
}

# 3. Git 저장소를 클론 (소스코드 가져오기)
echo "[Step] Git 저장소 클론 시작" | tee -a $LOG_FILE
git clone --branch $BRANCH $REPO_URL $APP_DIR
if [ $? -ne 0 ]; then
  echo "[Error] Git 클론 실패" | tee -a $LOG_FILE
  send_slack_message ":x: [Koko 배포] Git 클론 실패"
  exit 1
fi

# 4. 클론한 프로젝트 디렉토리로 이동
cd $APP_DIR

# 5. Spring Boot 프로젝트 빌드 (테스트 코드는 제외)
echo "[Step] 프로젝트 빌드 시작" | tee -a $LOG_FILE
./gradlew clean build -x test
if [ $? -ne 0 ]; then
  echo "[Error] 빌드 실패" | tee -a $LOG_FILE
  send_slack_message ":x: [Koko 배포] 빌드 실패"
  exit 1
fi

# 6. 빌드 결과물(JAR 파일)을 복사하여 실행 준비
echo "[Step] 빌드 결과 복사" | tee -a $LOG_FILE
cp build/libs/*.jar /home/ec2-user/$JAR_NAME

# 7. 새 JAR 애플리케이션 실행 (백그라운드로)
echo "[Step] 새 버전 애플리케이션 실행" | tee -a $LOG_FILE
nohup java -jar /home/ec2-user/$JAR_NAME > /home/ec2-user/app.log 2>&1 &
# → nohup: 터미널 세션과 무관하게 백그라운드 실행
# → 표준 출력과 에러를 app.log 파일에 기록

# 8. 서버가 완전히 기동될 시간을 벌기 위해 대기
echo "[Step] 애플리케이션 기동 대기 (10초)" | tee -a $LOG_FILE
sleep 10

# 9. 헬스 체크 (서버 정상 기동 확인)
echo "[Step] 헬스 체크 시작" | tee -a $LOG_FILE
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" $HEALTH_CHECK_URL)

# 헬스 체크 실패 처리
if [ "$HTTP_CODE" != "200" ]; then
  echo "[Error] 헬스체크 실패 (HTTP $HTTP_CODE)" | tee -a $LOG_FILE
  send_slack_message ":x: [Koko 배포] 헬스체크 실패 - 롤백 진행"

  # 롤백 작업 시작
  echo "[Rollback] Route53을 기존 Blue 서버 IP로 복원합니다." | tee -a $LOG_FILE

  # 롤백용 Route53 업데이트 파일 생성
  cat > rollback-change-record.json <<EOF
{
  "Comment": "Rollback to Blue server",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "$DOMAIN_NAME",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [
          {
            "Value": "$OLD_BLUE_IP"
          }
        ]
      }
    }
  ]
}
EOF

  # Route53 레코드 롤백 실행
  aws route53 change-resource-record-sets \
    --hosted-zone-id $HOSTED_ZONE_ID \
    --change-batch file://rollback-change-record.json

  # 롤백 성공/실패 여부 체크
  if [ $? -eq 0 ]; then
    echo "[Rollback Success] Route53 복구 완료" | tee -a $LOG_FILE
    send_slack_message ":white_check_mark: [Koko 배포] 헬스체크 실패 → Route53 롤백 성공"
  else
    echo "[Rollback Fail] Route53 복구 실패" | tee -a $LOG_FILE
    send_slack_message ":x: [Koko 배포] 헬스체크 실패 → Route53 롤백 실패"
  fi

  # 롤백 작업 후 임시 파일 삭제
  rm -f rollback-change-record.json

  # 스크립트 종료
  exit 1
fi

# 헬스체크 통과
echo "[Success] 헬스체크 성공 (HTTP 200)" | tee -a $LOG_FILE

# 10. Route53 도메인 스위칭 (Blue → Green)
echo "[Step] Route53 A 레코드 업데이트" | tee -a $LOG_FILE

# 현재 Green 서버 퍼블릭 IP 조회
PUBLIC_IP=$(curl -s http://checkip.amazonaws.com)

# Green 서버 IP로 스위칭할 Route53 업데이트 파일 생성
cat > change-record.json <<EOF
{
  "Comment": "Switch to Green server",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "$DOMAIN_NAME",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [
          {
            "Value": "$PUBLIC_IP"
          }
        ]
      }
    }
  ]
}
EOF

# Route53 레코드 업데이트 실행
aws route53 change-resource-record-sets \
  --hosted-zone-id $HOSTED_ZONE_ID \
  --change-batch file://change-record.json

# 업데이트 결과 확인
if [ $? -eq 0 ]; then
  echo "[Success] Route53 레코드 업데이트 완료" | tee -a $LOG_FILE
  send_slack_message ":white_check_mark: [Koko 배포] 배포 완료 - $DOMAIN_NAME -> $PUBLIC_IP"
else
  echo "[Error] Route53 레코드 업데이트 실패" | tee -a $LOG_FILE
  send_slack_message ":x: [Koko 배포] Route53 레코드 업데이트 실패"
  exit 1
fi

# 11. 배포 후 임시 파일 삭제
echo "[Step] 임시 파일 삭제" | tee -a $LOG_FILE
rm -f change-record.json

# 12. 배포 최종 완료
echo "=== Koko BlueGreen 배포 완료 ===" | tee -a $LOG_FILE

```


### 수동 롤백 전략
📑 전략 설명 : 
> 배포 과정에서 문제가 발생할 경우, 사전에 백업해둔 버전으로 빠르게 복원하여 서비스 중단 시간을 최소화합니다. 특히 헬스체크(Healthcheck) 단계에서 응답 코드가 200 OK가 아닐 경우, 자동으로 이전 상태로 되돌리는 전략입니다.
```bash
#backend-bloud-green.sh의 일부 

# 9. 헬스 체크 (서버 정상 기동 확인)
echo "[Step] 헬스 체크 시작" | tee -a $LOG_FILE
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" $HEALTH_CHECK_URL)

# 헬스 체크 실패 처리
if [ "$HTTP_CODE" != "200" ]; then
  echo "[Error] 헬스체크 실패 (HTTP $HTTP_CODE)" | tee -a $LOG_FILE
  send_slack_message ":x: [Koko 배포] 헬스체크 실패 - 롤백 진행"

  # 롤백 작업 시작
  echo "[Rollback] Route53을 기존 Blue 서버 IP로 복원합니다." | tee -a $LOG_FILE

  # 롤백용 Route53 업데이트 파일 생성
  cat > rollback-change-record.json <<EOF
{
  "Comment": "Rollback to Blue server",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "$DOMAIN_NAME",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [
          {
            "Value": "$OLD_BLUE_IP"
          }
        ]
      }
    }
  ]
}
EOF

  # Route53 레코드 롤백 실행
  aws route53 change-resource-record-sets \
    --hosted-zone-id $HOSTED_ZONE_ID \
    --change-batch file://rollback-change-record.json

  # 롤백 성공/실패 여부 체크
  if [ $? -eq 0 ]; then
    echo "[Rollback Success] Route53 복구 완료" | tee -a $LOG_FILE
    send_slack_message ":white_check_mark: [Koko 배포] 헬스체크 실패 → Route53 롤백 성공"
  else
    echo "[Rollback Fail] Route53 복구 실패" | tee -a $LOG_FILE
    send_slack_message ":x: [Koko 배포] 헬스체크 실패 → Route53 롤백 실패"
  fi

  # 롤백 작업 후 임시 파일 삭제
  rm -f rollback-change-record.json

  # 스크립트 종료
  exit 1
fi

# 헬스체크 통과
echo "[Success] 헬스체크 성공 (HTTP 200)" | tee -a $LOG_FILE
```
<br>

**전체 롤백 흐름 요약** 
1. 헬스체크 실패 감지 (HTTP 200이 아닐 경우)

2. 프론트엔드 정적 파일 롤백 (/var/www/html)

3. 백엔드 Spring Boot JAR 교체 및 재시작

4. AI 서버 (FastAPI) 코드 롤백 및 gunicorn 재시작

5. Nginx 점검 페이지는 유지한 채 종료 (exit 1)



### 배포 체크리스트

| 단계 | 항목                    | 완료 | 담당자 | 비고                |
|------|-------------------------|------|--------|---------------------|
| 1    | 서버 인프라 준비           | [ ]  | 전체   | AWS EC2(풀스택), 온프레미스 DB 서버 준비 및 네트워크 연결 확인         |
| 1    | 서버 OS 업데이트 | [ ]  | 전체   | - `sudo apt update && sudo apt upgrade -y`<br>- 보안 패치 및 시스템 최신화   |
| 1    | 필수 패키지 설치     | [ ]  | 전체 | Git, Node.js, Nginx, Python 등 서비스 구성에 필요한 기본 패키지 설치         |
| 2    | Route 53 도메인 구입 및 관리   | [ ]  | noah | 도메인 등록 시 Hosted Zone 자동 생성                                |
| 2    | A 레코드 등록 (도메인 → IP 매핑) | [ ]  | noah | 타입: A / 값: EC2 퍼블릭 IP                                          |
| 2    | Nginx 설치 및 리버스 프록시 설정 | [ ]  | sophie | `/etc/nginx/sites-available/default` 수정하여 리버스 프록시 설정     |
| 2    | Certbot 설치                   | [ ]  | sophie | `sudo apt install certbot python3-certbot-nginx -y`                 |
| 2    | SSL 인증서 발급                | [ ]  | sophie | `sudo certbot --nginx -d ktbkoco.com -d www.ktbkoco.com`                  |
| 2    | SSL 인증서 자동 갱신 설정      | [ ]  | sophie | `crontab`에 certbot 자동 갱신 명령 등록                             |
| 3    | 소스 코드 git clone          | [ ]  | 전체 | 서버에 각 레포지토리 clone 후 프론트/백엔드/AI 브랜치 최신 상태로 유지 |
| 3    | .env 환경변수 파일 작성      | [ ]  | 전체     | 민감 정보 포함, `.gitignore` 등록 필수                              |
| 3    | 패키지 설치 및 실행 확인     | [ ]  | 전체     | Python 가상환경(vnv) 활성화, `requirements.txt` 기반 설치 및 실행   |
| 3    | 배포 스크립트 작동 확인      | [ ]  | 전체     | `deploy.sh` 실행으로 배포 자동화 확인                               |
| 3    | DB 백업 파일 준비            | [ ]  | 전체 | `mysqldump` 사용, `db_backup.sql` 등으로 저장                        |
| 3    | 코드 백업 파일 생성          | [ ]  | 전체     | `tar -czvf app_backup_$(date).tar.gz ./app_directory/`               |
| 3    | .env 백업                    | [ ]  | 전체     | `/home/ubuntu/backup/`에 암호화된 상태로 저장                        |
| 3    | 백업 위치 이중화             | [ ]  | 전체 | 서버 외에도 S3 등 외부 스토리지에 이중 백업                         |
| 4    | React 빌드 및 Nginx 서빙     | [ ]  | sophie | `npm run build` 후 Nginx 루트 경로(`/var/www/html`)에 배포           |
| 4    | FastAPI 서버 실행            | [ ]  | noah    | `uvicorn main:app --host 0.0.0.0 --port 8000`                         |
| 4    | Spring Boot 서버 실행        | [ ]  | evan | `./gradlew build` → `java -jar build/libs/app.jar`                    |
| 4    | API 정상 작동 검증           | [ ]  | 전체     | Postman 또는 curl로 로그인, 회원가입, 조회 등 주요 API 확인          |
| 5    | MySQL 설치                      | [ ]  | noah   | 온프레미스 서버에 설치, API 서버와 연결 확인                        |
| 5    | DB 백업 스크립트 작성           | [ ]  | 전체   | `mysqldump` 기반 자동 백업 스크립트 작성                            |
| 5    | DB 복구 테스트                  | [ ]  | 전체   | 백업 → 별도 인스턴스에 복구 → 무결성 확인                          |
| 5    | 애플리케이션 복구 테스트        | [ ]  | 전체       | git pull + .env로 신규 서버에 재배포 및 정상 동작 확인             |
| 5    | 모니터링 복구 테스트            | [ ]  | 전체   | Prometheus, Grafana 재설치 후 설정 복원 및 정상 시각화 확인        |
| 6    | Prometheus 설치                 | [ ]  | 전체   | 서버 및 애플리케이션 메트릭 수집, `node_exporter` 포함               |
| 6    | Grafana 설치                    | [ ]  | 전체   | Prometheus 연동, 시스템 리소스 및 API 응답 시간 대시보드 구성       |
| 6    | Loki + Fluent Bit 설치          | [ ]  | 전체   | Fluent Bit으로 로그 수집 → Loki에 저장 → Grafana에서 조회 가능     |
| 6    | AlertManager 설치 및 설정       | [ ]  | 전체   | CPU 90% 초과 등 임계치 알림 설정, Slack 연동                         |