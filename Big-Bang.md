# 1단계: Big Bang 방식 수작업 배포 설계

## 1. 수작업 배포 아키텍처 다이어그램: 
서비스는 AWS 단일 EC2 인스턴스에 통합 배포되며 아키텍처는 다음과 같습니다.

<img width="860" height="590" alt="image" src="https://github.com/user-attachments/assets/1f1d65b8-3474-4241-9242-407bb0eb7d0e" />
<img width="682" alt="image" src="https://github.com/user-attachments/assets/e0e24ed1-151d-4105-9302-ca0b6abf22ef" />

### 주요 기술 요소 명세

| 항목         | 내용 |
|--------------|------|
| 클라우드     | AWS |
| VPC          | 기본 VPC |
| 인스턴스     | EC2 t3.medium (Ubuntu 22.04) |
| 프론트엔드   | React (19.0.0) + Nginx (1.18.0) |
| 백엔드       | Spring Boot (Java 21) |
| DB           | MySQL (로컬 설치, 8.0.42) |
| 배포 방식    | EC2 인스턴스 접속 -> `git clone`으로 코드 받아오기 → .sh 배포 스크립트 실행 |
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
- ec2 접속 -> `git clone`으로 코드 최신화 -> build -> Nginx로 서빙

**3단계: 백엔드 배포**  
- ec2 접속 → `git clone`으로 코드 최신화 → build -> 실행

**4단계: AI 서버 배포**  
- ec2 접속 → `git clone`으로 코드 최신화 -> 실행

**5단계: 배포 후 점검**

| 점검 항목         | 담당자 | 점검 방법                           |
|------------------|--------|------------------------------------|
| 프론트엔드 작동 확인 |sophie| 브라우저에서 주요 페이지 직접 확인 (새로고침 포함) |
| 백엔드 작동 확인     |evan, noah| `Postman`으로 주요 API 호출 테스트 |
| 로그 확인           | 전체   | `tail -f`으로 오류 여부 확인 |
| 롤백 여부 확인      | 전체   | 백업본 복구 여부, 롤백 스크립트 정상 작동 확인 |



### 2. 배포 일정

- **배포 시점:** 개발 주간(sprint 3, 5)에는 금요일, 운영 주간(sprint 4)에는 수요일  
- **배포 주체:** 각 파트별 담당자가 역할별로 순차적으로 수행  
- **배포 방식:** AWS 단일 인스턴스 내 수작업 배포  



### 3. 담당자 및 역할 분담

| 파트       | 담당자 | 주요 역할 |
|------------|--------|------------------------------------------------------------------|
| 프론트엔드 | sophie   | 프론트엔드 배포 스크립트 작성,  Nginx 설정, 프론트엔드 배포 |
| 백엔드     | evan, noah | 백엔드 배포 스크립트 작성, 의존성 설치, 서버 실행 및 배포 확인 |


### 4. 예상 소요 시간 및 다운타임

| 작업 항목     | 소요 시간 | 다운타임 | 비고 |
|---------------|-----------|-----------|------|
| 프론트 배포    | 5.4초     | 있음(1초 미만) | 정적 파일 단순 복사 |
| 백엔드 배포    | 38초     | 있음 (최대 30초) | 프로세스 종료 후 백업 폴더의 jar 실행 및 헬스체크 포함 |

[![1차 배포 영상](https://img.youtube.com/vi/q8iSHhwk-K4/0.jpg)](https://youtu.be/q8iSHhwk-K4)


### 5. 수동 롤백 전략

> 배포 과정에서 문제가 발생하거나, 헬스체크 등 자동 롤백 로직이 작동하지 않았을 경우, EC2 인스턴스에 별도의 백업 폴더를 생성해 이전 빌드 산출물을 보관하고, 문제가 발생했을 경우 해당 파일을 수동으로 복원한 뒤 명령어를 입력해 롤백을 수행하는 전략으로 대응.


<h3>사전 준비</h3>

항목 | 설명
-- | --
버전 백업 | `20250512_143045`처럼 디렉토리명을 시간으로 하여 백업 디렉토리 유지
롤백 스크립트 | 프론트/백엔드 각각 수동 복원 가능한 명령어 준비
점검용 HTML | 긴급 공지 띄울 수 있는 점검 페이지 maintenance.html 준비

### 디렉토리 구조

```bash
/home/ubuntu/frontend-backup/ # 신규 정적 파일
/home/ubuntu/backend-backup/  # 신규 백엔드 JAR

```

---

### 수동 롤백 명령어

```bash
# 1. 프론트엔드 롤백
sudo rm -rf /var/www/html/*
sudo cp -r /home/ubuntu/frontend-backup/20250512_143045 /var/www/html/

# 2. 백엔드 롤백
pkill -f 'java -jar'
cp /home/ubuntu/backend-backup/20250512_143045 /home/ubuntu/21-iceT-be/Koco/build/libs/.jar
nohup java -jar /home/ubuntu/21-iceT-be/Koco/build/libs/.jar --server.port=8080 > /home/ubuntu/Log/back-deploy.log 2>&1 &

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

set -e  # 에러 발생 시 즉시 중단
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
SLACK_WEBHOOK_URL="..."

{
  echo "[FRONTEND 0] Git 저장소 클론 시작"
  git clone -b dev --single-branch "https://github.com/100-hours-a-week/21-iceT-fe.git" "$APP_DIR"

  echo "[FRONTEND 0-1] 프로젝트 디렉토리 이동"
  cd "$APP_DIR/koco"

  echo "[FRONTEND 0-2] npm ci 실행"
  npm ci

  echo "[FRONTEND 0-3] .env 파일 생성"
  cat <<EOF | sudo tee "$APP_DIR/koco/.env" > /dev/null
VITE_API_BASE_URL=https://ktbkoco.com/
VITE_REDIRECT_URL=https://ktbkoco.com/oauth/kakao/callback
VITE_KAKAO_CLIENT_ID=...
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

APP_DIR="/home/ubuntu/21-iceT-be"
BRANCH="dev"
LOG_FILE="/home/ubuntu/Log/back-deploy.log"
SLACK_WEBHOOK_URL="..."
DATE=$(date +%Y%m%d_%H%M%S)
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

# 실행 함수 (성공/실패 모두 Slack 알림)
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
    send_slack_message "*[Koko 배포] $step_name 실패*\n\`\`\`\n$err_log\n\`\`\`"
    exit 1
  else
    send_slack_message "[Koko 배포] $step_name 완료"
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
send_slack_message "[Koko 배포] application.properties 설정 완료"

# 3. 디렉토리 이동
run_step_with_slack "디렉토리 이동" "cd \"$APP_DIR/Koco\""

# 4. 빌드
run_step_with_slack "Gradle 빌드" "./gradlew clean build -x test"

# 5. JAR 추출
JAR_NAME=$(basename "$(ls -t build/libs/*.jar | grep -v 'plain' | head -n 1)")
if [ -z "$JAR_NAME" ]; then
  send_slack_message "[Koko 배포] JAR 파일 추출 실패"
  exit 1
fi
send_slack_message "[Koko 배포] JAR 파일 추출 성공: $JAR_NAME"

# 6. Spring Boot 실행
echo "[Step] Spring Boot 실행" | tee -a "$LOG_FILE"
nohup java -jar "build/libs/$JAR_NAME" > "$STEP_STDOUT_LOG" 2> "$STEP_STDERR_LOG" &
APP_PID=$!
sleep 5

if ps -p $APP_PID > /dev/null; then
  send_slack_message "[Koko 배포] Spring Boot 실행 성공 (PID: $APP_PID)"
else
  ERR_LOG=$(tail -n 30 "$STEP_STDERR_LOG" | sed 's/"/\\"/g')
  send_slack_message "*[Koko 배포] Spring Boot 실행 실패*\n\`\`\`\n$ERR_LOG\n\`\`\`"
  exit 1
fi

# 7. JAR 백업
mkdir -p "$BACKUP_DIR"
cp "build/libs/$JAR_NAME" "$BACKUP_DIR"
send_slack_message "[Koko 배포] JAR 백업 완료 → $BACKUP_DIR"

# 8. 클론 디렉토리 삭제
rm -rf "$APP_DIR"
send_slack_message "[Koko 배포] 디렉토리 정리 완료"

# 9. 최종 성공 메시지
send_slack_message ":white_check_mark: [Koko 배포] 백엔드 전체 배포 완료"
echo "[Success] 배포 완료" | tee -a "$LOG_FILE"
exit 0

```

**ai 배포 스크립트**
```bash

#!/bin/bash

set -e

#변수 정의
PROJECT_DIR="/home/ubuntu/21-iceT-ai"
BACKUP_BASE="/home/ubuntu/ai-backup"
BACKUP_DIR="$BACKUPBASE/$(date +%Y%m%d%H%M%S)"
GIT_REPO="https://github.com/100-hours-a-week/21-iceT-ai.git"
ENV_FILE="/home/ubuntu/.env"
REQUIREMENTS_FILE="$PROJECT_DIR/src/requirements.txt"
VENV_ACTIVATE="$HOME/venv/bin/activate"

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
    echo "⚠️ requirements.txt 파일이 없습니다: $REQUIREMENTS_FILE"
fi

echo "✅ 배포 완료"
```

---

<br>

### 배포 체크리스트

| 단계 | 항목                    | 완료 | 담당자 | 비고                |
|------|-------------------------|------|--------|---------------------|
| 1    | 서버 인프라 준비           | [ ]  | 전체   | AWS EC2, 온프레미스 DB 실행 상태 확인         |
| 1    | 서버 OS 업데이트 | [ ]  | 전체   | - `sudo apt update && sudo apt upgrade -y`<br>- 보안 패치 및 시스템 최신화   |
| 1    | 필수 패키지 설치     | [ ]  | 전체 | Git, Node.js, Nginx, Python 등 서비스 구성에 필요한 기본 패키지 설치         |
| 2    | Route 53 도메인 구입 및 관리   | [ ]  | sophie | 도메인 등록 시 Hosted Zone 자동 생성                                |
| 2    | A 레코드 등록 (도메인 → IP 매핑) | [ ]  | sophie | 타입: A / 값: EC2 퍼블릭 IP                                          |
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

<hr>



