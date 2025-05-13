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
| 배포 방식    | EC2 인스턴스 접속 -> `git pull`로 코드 받아오기 → .sh 배포 스크립트 실행 |
| 배포 도구    | ssh, git |
| 프로세스 관리 | systemd |
| 빌드 도구    | npm, Gradle, pip |

<hr>
<br>

## 2. 배포 절차 설명서: 

### 1. 배포 절차
**1단계: 사전 점검**

| 항목 | 담당자 | 체크 |
|------|--------|------|
| 트래픽 적은 시간대인지 확인 | 클라우드 | [ ] |
| 최신 코드인지 확인 | 클라우드 | [ ] |
| .env 같은 환경변수 파일 최신화 확인 | 클라우드 | [ ] |
| 인스턴스 디스크 용량이 충분한지 확인                        | 클라우드 | [ ]        |
| 롤백을 위한 백업 스크립트 및 절차가 준비되었는지 확인         | 클라우드 | [ ]        |
| 헬스체크 API 주소 및 상태 확인 방법이 명확히 정의되어 있는지 확인 | 클라우드 | [ ]        |


**2단계: 프론트엔드 배포**  
- ec2 접속 -> `git pull origin main`으로 코드 최신화 -> build -> Nginx로 서빙

**3단계: 백엔드 배포**  
- ec2 접속 → `git pull origin main`으로 코드 최신화 → build -> 실행

**4단계: AI 서버 배포**  
- ec2 접속 → `git pull origin main`으로 코드 최신화 -> 실행

**5단계: 배포 후 점검**

| 점검 항목         | 담당자 | 점검 방법                           |
|------------------|--------|------------------------------------|
| 프론트엔드 작동 확인 |sophie| 브라우저에서 주요 페이지 직접 확인 (새로고침 포함) |
| 백엔드 작동 확인     |evan| `curl`, `Postman`으로 주요 API 호출 테스트 |
| AI 응답 확인        |noah| API 호출로 모델 응답 확인 (문제 해설 제공) |
| 로그 확인           | 전체   | `tail -f`, `journalctl -u 서비스명` 으로 오류 여부 확인 |
| 롤백 여부 확인      | 전체   | 백업본 복구 여부, 롤백 스크립트 정상 작동 확인 |



### 2. 배포 일정

- **배포 시점:** 개발 주간(sprint 3, 5, 7, 9)에는 금요일, 운영 주간(sprint 4, 6, 8)에는 수요일  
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
| 프론트 배포    | 약 1분     | 있음(최대 30초) | 정적 파일 단순 복사 |
| 백엔드 배포    | 약 2~3분     | 있음 (최대 30초) | 프로세스 종료 후 백업 폴더의 jar 실행 및 헬스체크 포함 |
| AI 서버 배포   | 약 30초     | 있음 (최대 1분)  | gunicorn 재시작 |

### 5. 수동 롤백 전략

> 배포 과정에서 문제가 발생하거나, 헬스체크 등 자동 롤백 로직이 작동하지 않았을 경우, EC2 인스턴스에 별도의 백업 폴더를 생성해 이전 빌드 산출물을 보관하고, 문제가 발생했을 경우 해당 파일을 수동으로 복원한 뒤 명령어를 입력해 롤백을 수행하는 전략으로 대응.


<h3>사전 준비</h3>

항목 | 설명
-- | --
버전 백업 | old_version, new_version으로 나눠 백업 디렉토리 유지
배포 전 백업 | 배포 직전에 /var/www/html, JAR, AI 소스 등 전체 백업
롤백 스크립트 | 프론트/백엔드/AI 각각 수동 복원 가능한 명령어 준비
점검용 HTML | 긴급 공지 띄울 수 있는 점검 페이지 HTML 준비

### 디렉토리 구조

```bash
/var/www/old_version/     # 이전 정적 파일 (Frontend)
/var/www/new_version/     # 신규 정적 파일
/app/backend/app_rollback.jar  # 이전 백엔드 JAR
/app/ai/app_rollback.py        # 이전 AI 서버 코드

```

---

### 수동 롤백 명령어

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

### 6. 다운 타임 발생 시 혹은 배포 실패 시 시나리오 - HTML Maintenance Page


#### 디렉토리 구조

```bash
/var/www/html/
├── index.html              # 정상 페이지
├── maintenance.html        # 점검 안내 페이지

```

#### nginx.conf
```
location / { 
     if (-f \$document_root/MAINTENANCE_MODE) {
            return 302 /maintenance.html; 
     } 
     try_files \$uri \$uri/ /index.html; 
}
```

### 7. 배포 스크립트

**Nginx 환경 설정 스크립트**
```bash

#!/bin/bash

set -e  # 에러 발생 시 
DOMAIN="ktbkoco.com"
EMAIL="kimmin4051@naver.com"  # 인증서 발급 이메일 (필수)
NGINX_HTML_DIR="/var/www/html"
MYAPP_CONF="/etc/nginx/sites-available/koco-app.conf"

echo "✅  Nginx 자동 시작 설정 및 시작"
sudo systemctl enable nginx
sudo systemctl start nginx

echo "✅  Nginx 가상서버 디렉토리 생성"
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled

echo "✅  초기 HTTP 설정 (Certbot용) 작성"
sudo tee "$MYAPP_CONF" > /dev/null <<EOF
server {
    listen 80;
    server_name $DOMAIN www.$DOMAIN;

    location / {
        root $NGINX_HTML_DIR;
        index index.html;
        try_files \$uri \$uri/ /index.html;
    }
}
EOF

echo "✅  심볼릭 링크 생성"
sudo ln -sf "$MYAPP_CONF" /etc/nginx/sites-enabled/koco-app.conf

echo "✅  Nginx 문법 테스트 및 reload"
sudo nginx -t
sudo systemctl reload nginx

echo "✅  Certbot 설치 및 HTTPS 인증서 발급"
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx --redirect -d $DOMAIN -d www.$DOMAIN --non-interactive --agree-tos -m $EMAIL

echo "✅  HTTPS 리디렉션 및 API 프록시 포함 설정 덮어쓰기"
sudo tee "$MYAPP_CONF" > /dev/null <<EOF
server {
    listen 80;
    server_name $DOMAIN www.$DOMAIN;

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name $DOMAIN www.$DOMAIN;

    ssl_certificate /etc/letsencrypt/live/$DOMAIN/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/$DOMAIN/privkey.pem;

    root $NGINX_HTML_DIR;
    index index.html;

    #www → non-www 리디렉션
    if (\$host = www.$DOMAIN) {
        return 301 https://$DOMAIN\$request_uri;
    }

    location / { 
		    if (-f \$document_root/MAINTENANCE_MODE) { 
			    return 302 /maintenance.html; 
        } 
        try_files \$uri \$uri/ /index.html; 
    }
  
    location = /maintenance.html {
        root $NGINX_HTML_DIR;
    }

    # FastAPI 요청
    location /api/ai/v1 {
        proxy_pass http://localhost:8000;
        proxy_set_header Host \$http_host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
    }

    # Spring Boot 요청
    location /api/backend/v1 {
        proxy_pass http://localhost:8080;
        proxy_set_header Host \$http_host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
    }
}
EOF

echo "✅  Nginx 문법 재확인 및 reload"
sudo nginx -t
sudo systemctl reload nginx

echo "🎉  완료: https://$DOMAIN 및 https://www.$DOMAIN 에서 서비스 작동 중"

```

**프론트엔드 배포 스크립트**
```bash


#!/bin/bash

set -e  # 에러 발생 시 즉시 중단

# 1. 환경 변수 설정 및 셋팅
DOMAIN="ktbkoco.com"
APP_DIR="/home/ubuntu/21-iceT-fe"
BUILD_DIR="$APP_DIR/koco/dist"
NGINX_HTML_DIR="/var/www/html"
PROJECT_SUBDIR="koco"
MAINTENANCE_MARKER="$NGINX_HTML_DIR/MAINTENANCE_MODE"
DATE=$(date +%Y-%m-%d_%H:%M:%S)
BACKUP_DIR="/home/ubuntu/frontend-backup/$DATE"
LOG_FILE="/home/ubuntu/Log/front-deploy.log"

{
  echo "[FRONTEND 0] Git 저장소 클론 시작"
  git clone -b dev --single-branch "https://github.com/100-hours-a-week/21-iceT-fe.git" "$APP_DIR"

  echo "[FRONTEND 0-1] 프로젝트 디렉토리 이동"
  cd "$APP_DIR/koco"

  echo "[FRONTEND 0-2] npm ci 실행"
  npm ci

  echo "[FRONTEND 0-3] .env 파일 생성"
  cat <<EOF | sudo tee "$APP_DIR/koco/.env" > /dev/null
VITE_IS_QA=prod
VITE_API_BASE_URL=https://ktbkoco.com/
VITE_REDIRECT_URL=https://ktbkoco.com/oauth/kakao/callback
EOF

  echo "[FRONTEND 0-4] .env 파일 권한 설정"
  sudo chown ubuntu:ubuntu "$APP_DIR/koco/.env"
  sudo chmod 644 "$APP_DIR/koco/.env"
} | sudo tee -a "$LOG_FILE"

# 2. Slack 메시지 전송 함수
send_slack_message() {
  local message="$1"
  curl -s -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"$message\"}" "$SLACK_WEBHOOK_URL"
}

# 3. 수동 배포 진행
{
  echo "[FRONTEND 1] 점검 모드 ON"
  sudo touch $MAINTENANCE_MARKER
  sudo systemctl reload nginx

  echo "[FRONTEND 2] springboot, fastapi 종료"
  pkill -f uvicorn || true
  pkill -f java || true

  echo "[FRONTEND 3] React 프로젝트 디렉토리 이동"
  cd $APP_DIR

  echo "[FRONTEND 4] 기존 빌드 삭제"
  rm -rf $BUILD_DIR

  echo "[FRONTEND 5] 프로젝트 하위 디렉토리 이동"
  cd $APP_DIR/$PROJECT_SUBDIR

  echo "[FRONTEND 6] React 앱 빌드"
  npm run build
  if [ $? -ne 0 ]; then
    echo "[Error] React 빌드 실패"
    send_slack_message ":x: [FRONTEND 배포] React 빌드 실패. 로그 확인 필요."
    exit 1
  fi

  echo "[FRONTEND 7] 백업 디렉토리 생성: $BACKUP_DIR"
  sudo mkdir -p "$BACKUP_DIR"
  sudo cp -a "$BUILD_DIR/." "$BACKUP_DIR/"
  
  echo "[FRONTEND 8] 빌드 결과물 Nginx로 복사"
  # 점검 모드와 안내 페이지를 보호하며 삭제
  sudo find $NGINX_HTML_DIR -type f ! -name 'MAINTENANCE_MODE' ! -name 'maintenance.html' -delete
  # 빌드 결과 복사
  sudo cp -a $BUILD_DIR/. $NGINX_HTML_DIR/

  # 클론 폴더 삭제
  rm -rf "$APP_DIR"

  echo "[Success] React 배포 완료: https://$DOMAIN"
  send_slack_message ":white_check_mark: [FRONTEND 배포] React 앱 배포 완료! ($DATE)"

} | sudo tee -a "$LOG_FILE"
exit 0
                       
```
---

**백엔드 배포 스크립트**
```bash

#!/bin/bash

# ----------------------------------------
# Koko 백엔드 수동 배포 스크립트 (성공/실패 모두 Slack 알림)
# ----------------------------------------

APP_DIR="/home/ubuntu/21-iceT-be"
BRANCH="dev"
LOG_FILE="/home/ubuntu/Log/back-deploy.log"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/home/ubuntu/backend-backup/$DATE"
STEP_STDOUT_LOG="/tmp/koco_stdout.log"
STEP_STDERR_LOG="/tmp/koco_stderr.log"

# Slack 메시지 함수
send_slack_message() {
  local message="$1"
  curl -s -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"$message\"}" "$SLACK_WEBHOOK_URL"
}

# 오류 발생 시 정리
cleanup_on_error() {
  echo "[Cleanup] 오류 발생 → 디렉토리 삭제: $APP_DIR" | tee -a "$LOG_FILE"
  rm -rf "$APP_DIR"
}
trap cleanup_on_error ERR

# 단계 실행 함수 (성공/실패 모두 Slack 알림)
run_step_with_slack() {
  local step_name="$1"
  local command="$2"

  echo "[Step] $step_name 시작" | tee -a "$LOG_FILE"
  bash -c "$command" > "$STEP_STDOUT_LOG" 2> "$STEP_STDERR_LOG"
  local status=$?

  cat "$STEP_STDOUT_LOG" >> "$LOG_FILE"
  cat "$STEP_STDERR_LOG" >> "$LOG_FILE"

  if [ $status -ne 0 ]; then
    local err_log=$(tail -n 30 "$STEP_STDERR_LOG" | sed 's/"/\\"/g')
    send_slack_message "❌ *[Koko 배포] $step_name 실패*\n\`\`\`\n$err_log\n\`\`\`"
    exit 1
  else
    send_slack_message "✅ [Koko 배포] $step_name 완료"
  fi
  rm -f "$STEP_STDOUT_LOG" "$STEP_STDERR_LOG"
}

# 1. Git 클론
run_step_with_slack "Git 클론" \
  "git clone -b \"$BRANCH\" --single-branch https://github.com/100-hours-a-week/21-iceT-be.git \"$APP_DIR\""

# 2. application.properties 설정
echo "[Step] application.properties 생성" | tee -a "$LOG_FILE"
cat <<EOF > "$APP_DIR/Koco/src/main/resources/application.properties"
spring.application.name=Koco
spring.datasource.url=jdbc:mysql://localhost:3306/koco
spring.datasource.username=username
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.database=mysql


spring.profiles.active=prod

cloud.aws.credentials.access-key=[]
cloud.aws.credentials.secret-key=[]

AWS_S3_ACCESS_KEY=[]
AWS_S3_SECRET_KEY=[]
AWS_REGION_STATIC=ap-northeast-2

cloud.aws.region.static=ap-northeast-2
cloud.aws.s3.bucket=[]
cloud.aws.stack.auto=false

spring.servlet.multipart.enabled=true
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB


KAKAO_ADMIN_KEY=[]
KAKAO_CLIENT_ID=[]
KAKAO_CLIENT_SECRET=[]
KAKAO_REDIRECT_URI=[]


JWT_SECRET=[]


EOF
send_slack_message "✅ [Koko 배포] application.properties 설정 완료"

# 3. 디렉토리 이동
run_step_with_slack "디렉토리 이동" "cd \"$APP_DIR/Koco\""

# 4. 빌드
run_step_with_slack "Gradle 빌드" "./gradlew clean build -x test"

# 5. JAR 추출
JAR_NAME=$(basename "$(ls -t build/libs/*.jar | grep -v 'plain' | head -n 1)")
if [ -z "$JAR_NAME" ]; then
  send_slack_message "❌ [Koko 배포] JAR 파일 추출 실패"
  exit 1
fi
send_slack_message "✅ [Koko 배포] JAR 파일 추출 성공: $JAR_NAME"

# 6. Spring Boot 실행
echo "[Step] Spring Boot 실행" | tee -a "$LOG_FILE"
nohup java -jar "build/libs/$JAR_NAME" > "$STEP_STDOUT_LOG" 2> "$STEP_STDERR_LOG" &
APP_PID=$!
sleep 5

if ps -p $APP_PID > /dev/null; then
  send_slack_message "🚀 [Koko 배포] Spring Boot 실행 성공 (PID: $APP_PID)"
else
  ERR_LOG=$(tail -n 30 "$STEP_STDERR_LOG" | sed 's/"/\\"/g')
  send_slack_message "❌ *[Koko 배포] Spring Boot 실행 실패*\n\`\`\`\n$ERR_LOG\n\`\`\`"
  exit 1
fi

# 7. JAR 백업
mkdir -p "$BACKUP_DIR"
cp "build/libs/$JAR_NAME" "$BACKUP_DIR"
send_slack_message "📦 [Koko 배포] JAR 백업 완료 → $BACKUP_DIR"

# 8. 클론 디렉토리 삭제
rm -rf "$APP_DIR"
send_slack_message "🧹 [Koko 배포] 디렉토리 정리 완료"

# 9. 최종 성공 메시지
send_slack_message ":white_check_mark: [Koko 배포] 백엔드 전체 배포 완료 ✅"
echo "[Success] 배포 완료" | tee -a "$LOG_FILE"
exit 0

```
---

**FastAPI 배포 스크립트**
```bash

#!/bin/bash

set -e

#변수 정의
PROJECT_DIR="/home/ubuntu/21-iceT-ai"
BACKUP_BASE="/home/ubuntu/ai-backup"
BACKUP_DIR="$BACKUPBASE/$(date +%Y%m%d%H%M%S)"
LOG_FILE="$HOME/Log/ai-deploy.log"
GIT_REPO="https://github.com/100-hours-a-week/21-iceT-ai.git"
ENV_FILE="/home/ubuntu/.env"
REQUIREMENTS_FILE="$PROJECT_DIR/src/requirements.txt"
VENV_ACTIVATE="$HOME/venv/bin/activate"

#로그 디렉토리 생성 및 로그 리다이렉션 설정
#mkdir -p "$(dirname "$LOG_FILE")"
exec > >(tee -a "$LOG_FILE") 2>&1

echo "=== AI 서버 배포 시작 ==="

#기존 프로젝트 백업
if [ -d "$PROJECT_DIR" ]; then
    mkdir -p "$BACKUP_BASE"
    cp -r "$PROJECT_DIR" "$BACKUP_DIR"
    echo "📦  기존 프로젝트 백업 완료: $BACKUP_DIR"
    rm -rf "$PROJECT_DIR"
fi

#Git clone
git clone "$GIT_REPO" "$PROJECT_DIR"
echo "📥  Git clone 완료"

#.env 복사
if [ -f "$ENV_FILE" ]; then
    cp "$ENV_FILE" "$PROJECT_DIR/.env"
    echo "🔐  .env 복사 완료"
else
    echo "⚠️  /home/ubuntu/.env 파일이 존재하지 않습니다."
fi

#가상환경 활성화
if [ -f "$VENV_ACTIVATE" ]; then
    source "$VENV_ACTIVATE"
    echo "✅  가상환경 활성화됨"
else
    echo "❌  가상환경이 존재하지 않습니다: $VENV_ACTIVATE"
    exit 1
fi

#패키지 설치
if [ -f "$REQUIREMENTS_FILE" ]; then
    pip install -r "$REQUIREMENTS_FILE"
    echo "📦  requirements.txt 설치 완료"
else
    echo "⚠️  requirements.txt 파일이 없습니다: $REQUIREMENTS_FILE"
fi

echo "✅  배포 완료: 로그는 $LOG_FILE 참조"
                                                                                                                                                    58,1          Bot
```



<br>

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

<hr>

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

