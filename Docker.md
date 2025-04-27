
# 4단계: Docker 컨테이너화 배포
# Docker 도입 결정 및 범위

## 1. 도입 배경 (왜 Docker를 도입했는가?)
> 우리 서비스는 단일 EC2 인스턴스에서 React(프론트엔드), Spring Boot(백엔드), FastAPI(AI 서비스), MySQL(DB)로 구성되어 있으며, 로컬에서 각각 빌드한 후 scp로 EC2에 전송하는 방식으로 수동 배포를 진행해 왔습니다. 
<br>이후 GitHub Actions 기반의 CI/CD 파이프라인을 도입하며 자동화 수준을 높였지만, 여전히 각 서비스가 동일한 EC2 OS 내에서 실행됨에 따라 환경 충돌, 확장성 부족 등 여러 문제가 존재했습니다.

Docker를 도입하기로 결정한 이유는 아래와 같습니다:


| 이유                   | 부가 설명 |
|------------------------|-----------|
| **환경 불일치 해결**    | - 개발자마다 언어 버전 또는 OS 환경이 달라 생기는 문제, 의존성 충돌 등 발생<br> - Docker 이미지로 통일된 실행 환경을 제공하여 "로컬에선 되는데, 서버에선 안 돼요" 문제 해소 |
| **서비스 간 간섭 방지** | - 모든 구성요소가 동일한 OS 내에서 실행될 경우 의존성 충돌, 포트 충돌 발생 위험<br> - 컨테이너로 격리하여 충돌 없이 독립적 실행 가능 |
| **확장성 부족 해소**   | - 현재는 단일 인스턴스에 서비스가 직접 올라가 있어 수평 확장 어려움<br> - Docker 기반으로 서비스 단위 컨테이너화하여 향후 분산 운영 구조로 전환을 위한 발판 마련 |
| **복구 및 이전 비용 절감** | - Docker 이미지 재배포만으로 인프라 변경 시에도 동일 서비스 재현 가능 |
| **버전 관리 용이**     | - Dockerfile 기반으로 각 버전을 명확하게 태깅 가능<br> - 태깅으로 이전 이미지로 쉽게 롤백 가능 (`release-v2.0.0` -> `release-v1.0.0`) |
| **Blue-Green 배포 구조 전환 용이** | - 컨테이너 단위로 포트를 바꿔가며 트래픽 전환 가능<br> - 실행 중인 인스턴스는 그대로 두고 컨테이너만 교체하여 서비스 전환 간소화 |
| **Terraform 연계 가능성 확보** | - 인프라는 Terraform으로 고정한 채, Docker로 서비스만 유연하게 전환 가능<br> - IaC(Terraform) + 컨테이너 배포 전략의 통합 관리 기반 마련 |

--- 

## 2. 도입 목적
- **환경 격리**  
  프론트엔드(React), 백엔드(Spring Boot), AI 서비스(FastAPI)를 각각 컨테이너로 분리하여 실행  
  → 라이브러리 충돌, Python/Java 환경 의존성 문제 해소  

- **이식성 향상**  
  동일한 Docker 이미지로 개발/운영 환경을 완전 일치시킴  
  → "로컬에선 되는데, 서버에선 안 돼요" 현상 제거  
  → 인스턴스 교체 또는 이전 시에도 서비스 환경 재현이 단순화됨  

- **배포 간편화 및 실패율 감소**  
  빌드 산출물(`.zip`, `.jar`, `/build`)을 직접 전달하는 대신 이미지 단위로 전달  
  → GitHub Actions에서 이미지 빌드 → ECR에 푸시 → EC2에서 Pull & Run  
  → 배포 절차 표준화 및 자동화, 수동 설정 실수 제거


- **확장성 및 유지보수 용이성 확보**  
  컨테이너 단위 관리로 서비스 간 영향도 최소화  
  → 포트 단위로 서비스 전환 가능 (Blue-Green 배포 구조 수립)  
  → Kubernetes, ECS, EKS 등 컨테이너 오케스트레이션 도입 시 바로 전환 가능한 구조  
  → Terraform 기반 인프라에 연동 가능하여 **IaC + 컨테이너** 전략을 완성

- **버전 관리 및 롤백 용이성**  
  Docker 이미지에 태그(`release-v1.0.0`, `latest`)를 부여하여 명확한 버전 관리  
  → 문제가 발생한 경우, 특정 태그 이미지로 빠르게 롤백 가능

---

## 3. 도입 범위
Docker를 도입하여 서비스 구성 요소를 다음과 같이 분리된 컨테이너로 관리하고자 합니다:

- React 프론트엔드 → Nginx 기반의 정적 파일 서빙 컨테이너

- Spring Boot 백엔드 → JDK 기반 애플리케이션 컨테이너

- FastAPI(AI) → Python 기반 애플리케이션 컨테이너(GCP의 GPU 인스턴스에서 컨테이너화)

- AI Model → 컨테이너화하지 않고 GCP의 GPU 인스턴스에 직접 배포하여 운영

- MySQL 데이터베이스 → 컨테이너로 관리하지 않고, AWS RDS 사용
  
---

## 4. 도입 시 예상되는 변화

- **배포 효율성 향상**: 이미지 빌드 및 푸시 후 간단한 pull & run으로 배포 자동화

- **테스트 환경 통일**: 동일한 Docker 이미지로 QA 테스트 및 로컬 테스트 가능

- **버전 관리 명확화**: 각 서비스별 Dockerfile 및 이미지 태그를 통해 릴리즈 관리 용이

- **장기적으로 오케스트레이션 가능성 확보**: Docker Compose 및 추후 Kubernetes와의 연계 시 용이


### Docker 도입 후 CI/CD 순서
1. **GitHub Actions에서 코드 푸시 감지**
   - 브랜치 푸시 또는 PR 병합 발생 시 워크플로우 트리거

2. **코드 빌드 (Dockerfile)**
   - Spring Boot는 `./gradlew build`를 수행하여 `.jar` 생성
   - React는 `npm run build`를 수행하여 `build` 폴더 생성

3. **Docker 이미지 빌드**
   
   - `docker build -t my-app:release-v1.0.0 .`

        -> 서비스별로 이미지 각각 빌드 (프론트, 백엔드등)

4. **이미지 레지스트리에 푸시(ECR)**
   
   - `docker push my-app:release-v1.0.0`

        → DockerHub에 푸시

5. **AWS CodeDeploy를 통해 EC2에 배포** 
   - CodeDeploy가 이미지가 푸시된 것을 감지하고 EC2 인스턴스에 배포 수행
   - AppSpec 파일(appspec.yml)을 통해 컨테이너 pull, stop, run 단계 자동화

---

# 📝 컨테이너 배포 전략
## 1. Docker 도입 전략 설명서

### 🎯 빌드 방식
서비스별로 독립된 Dockerfile을 작성하여 GitHub Actions에서 이미지 빌드 자동화

- **React**: 정적 파일 빌드 후 Nginx에 포함

- **Spring Boot**: JAR 파일을 포함한 OpenJDK 기반 이미지
  
- **FastAPI**: Python 환경 기반으로 `requirements.txt` 설치 후 Uvicorn 실행 이미지

---

### 🏷️ 이미지 태깅 전략
- `latest`
  - 개발 환경에서 유용
  - 항상 최신 버전을 가리킴
  - 가장 최근에 빌드된 이미지
- `v1.0.0`
  - 명시적 버전 관리
  - 프로덕션 환경에서 유용
<!-- - `git commit hash`
  - 소스 코드와 직접 연결
  - 정확한 버전 추적 가능
  - 특정 커밋 버전과 이미지를 연결해 정확한 버전 추적이 가능 -->

📌 최종 선택: 운영 환경은 `v1.0.0` 태그 기반 배포, 개발 환경은 `latest` 활용

---

### 🗃️ 이미지 저장소
- ECR 사용

---

### ↔️ 컨테이너 간 연동 방식

- 모든 컨테이너는 동일한 브릿지 네트워크 (`app-network`) 상에 존재합니다.  
- 컨테이너 간 통신은 서비스 이름(DNS 이름처럼 작동)으로 가능하며, 별도 IP 설정 없이 접근할 수 있습니다.  
- **내부 포트**는 컨테이너 간 통신용이며, **외부 포트는 보안 그룹 또는 프록시(Nginx 등)로 제한**됩니다.  
- 예를 들어, React 앱에서 `http://spring:8080`으로 Spring Boot에 접근할 수 있습니다.


#### 예시: `docker-compose.yml` 내 컨테이너 연동

```yaml
version: '3.8'

services:
  react:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    networks:
      - app-network
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    depends_on:
      - spring
      - fastapi

  spring:
    build:
      context: ./backend
      dockerfile: Dockerfile
    networks:
      - app-network
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=local
      - DB_HOST=db
      - DB_PORT=3306
      - DB_USERNAME=root
      - DB_PASSWORD=secret
    depends_on:
      - db

  fastapi:
    build:
      context: ./ai
      dockerfile: Dockerfile
    networks:
      - app-network
    ports:
      - "8000:8000"

networks:
  app-network:

```
---

### 🖥️ 호스트 머신 자원 할당 전략
**현 상황**<br>

> 현재 EC2 인스턴스는 t3.medium (2 vCPU, 4GB RAM) 스펙으로, React + Spring Boot을 단일 머신에서 React와 Spring Boot를 컨테이너로 운영할 예정입니다. <br> Docker는 기본적으로 컨테이너에 리소스 제한을 두지 않기 때문에, 각 컨테이너가 과도하게 자원을 점유하지 않도록 명시적으로 CPU/메모리 제한을 설정해야 합니다.

<br>

**📄 호스트 머신 자원 할당표**

| 서비스         | 특성                 | 예상 리소스                      | 제한 예시                         |
|----------------|----------------------|----------------------------------|-----------------------------------|
| React (Nginx)  | 정적 파일 서빙, 경량 | CPU: 매우 낮음<br>RAM: 낮음     | `cpus: 0.4`, `memory: 256M`       |
| Spring Boot    | 메인 API 서버        | CPU: 중간~높음<br>RAM: 높음     | `cpus: 1.6`, `memory: 3072M`      |

> ※ 모든 리소스를 합쳐도 **2 vCPU, 4GB 이내**로 구성해야 함

총합: **2.0 vCPU**, **3328MB RAM** 사용 (여유분 **768MB 확보**)

---

### 🧑‍💻 개발 환경 vs 운영 환경에서의 컨테이너 활용 차이

| 항목             | 개발 환경                                | 운영 환경                                                     |
|------------------|--------------------------------------------|----------------------------------------------------------------|
| **사용 도구**     | `docker-compose` 중심                    | `docker run`, GitHub Actions 자동 배포                         |
| **설정 파일**     | `.env` 파일로 환경 변수 관리              | 환경 변수 직접 주입 또는 AWS Secrets Manager 연동                  |
| **DB 사용**       | EC2에 MySQL 설치하여 사용     | 독립된 RDS로 운영                    |
| **빌드/실행 방식** | `docker-compose up --build`로 전체 실행 | GitHub Actions에서 Docker 이미지 빌드 & EC2로 배포             |
| **로그 확인**     | `docker-compose logs` 또는 `docker logs` | 로그 파일 수집 (`~/logs/*.log`), 또는 모니터링 도구 연동       |                            |


#### 🛠 개발 환경에서의 Docker Compose 구성 예시
```yaml
version: "3.8"
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    volumes:
      - ./frontend:/app
    environment:
      - NODE_ENV=development

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=dev

  ai:
    build: ./ai
    ports:
      - "8000:8000"
```

#### 🎯 운영 환경에서는
- GitHub Actions → Docker 이미지 빌드 → ECR 푸시

- EC2에서 `docker pull` + `docker run`으로 운영

- 리소스 제한 (`--memory`, `--cpus`) 설정 필수

- `.env` 대신 운영 변수는 `EC2 환경 변수`, `AWS Secrets Manager`, `.tfvars` 등으로 분리

----

# 📝 시스템 구성도 및 기술 명세
## 1. 컨테이너 구조 다이어그램

Docker 도입 후 서비스는 다음과 같은 구조로 구성됩니다.  
각 환경은 동일한 구성 요소로 이루어져 있으며, **Dev 환경**은 테스트 및 검증용, **Prod 환경**은 실제 서비스 사용자 대상입니다.

<img width="924" alt="docker_architecture" src="https://github.com/user-attachments/assets/6055b11c-22ec-4d16-985a-d4eac2682e66" />

---

### 🧱 공통 구성 요소 (Dev / Prod)

| 구성 요소         | 설명 |
|------------------|------|
| **VPC/Subnet**   | 퍼블릭 및 프라이빗 서브넷으로 분리 구성 (AZ 분산) |
| **EC2 (Auto Scaling Group)** | 프론트엔드, 백엔드, FastAPI 앱이 Docker 컨테이너 형태로 배포 |
| **MySQL (AWS RDS)** | 컨테이너화 없이 AWS의 RDS를 사용해 프라이빗 서브넷에서 접근 |
| **Docker + GitHub Actions** | 빌드 및 ECR 이미지 푸시는 GitHub Actions를 통해 수행 |
| **AWS CodeDeploy** | 배포는 CodeDeploy가 담당하며, EC2 인스턴스에서 이미지 pull & 실행 |
| **OpenVPN** | 외부 접근 시 보안 연결 용도 |
| **ALB + Route53** | ALB를 통해 트래픽 분산, Route53으로 사용자 도메인 연결 처리 |

---

### 🔁 환경별 차이

| 환경 구분 | 목적 | 접근 대상 | 특징 |
|-----------|------|-----------|------|
| **Dev**   | 개발 및 테스트 | 개발자 | 실제 운영과 동일한 구조에서 테스트 수행 |
| **Prod**  | 실 서비스 운영 | 최종 사용자 | 실 트래픽 대응, 고가용성 구성 및 보안 강화 |

---

### 🔍 서비스 내 컨테이너 역할

| 컨테이너 | 기능 |
|----------|------|
| **React (Nginx)** | 정적 파일 서빙 |
| **Spring Boot** | 사용자 인증, 비즈니스 로직 |
| **FastAPI** | AI 모델 추론 및 API 처리 |

---

### ☁️ 외부 연동

- **Docker 이미지 저장소**: AWS ECR
- **CI**: GitHub Actions  
- **CD**: AWS CodeDeploy  
- **AI 서비스**: GCP Cloud GPU 인스턴스와 연결, FastAPI는 GCP에서 직접 호스팅


>이 구조는 **환경 일관성, 확장성, 보안성**을 고려하여 설계되었으며, CI/CD 자동화와 클라우드 자원 활용을 통해 서비스 배포 속도와 안정성을 확보했습니다.


---

## 2. 🐳 Docker 기반 서비스 기술 명세

### 1. React (Static SPA)

- **베이스 이미지**: `node:18-alpine`, `nginx:stable-alpine`  
- **컨테이너 수**: 8개 (Prod용, Dev용 4개, AZ 당 2개)  
- **역할**: React 앱을 빌드하여 Nginx로 정적 파일 서빙  
- **포트**: Host 3000 → Container 80  
- **환경변수 예시**: `REACT_APP_API_URL=http://localhost:8080` 등

---

##### 📦 Dockerfile (frontend/Dockerfile)

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM nginx:stable-alpine

COPY nginx.conf /etc/nginx/nginx.conf

COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

```

--- 

### 2. Spring Boot

- **베이스 이미지**: `openjdk:17`, `gradle:8.5-jdk17-alpine`  
- **컨테이너 수**: 8개 (Prod용, Dev용 4개, AZ 당 2개) 
- **역할**: 사용자 인증, 데이터 처리 등 비즈니스 로직 수행  
- **포트**: Host 8080 → Container 8080  
- **환경변수 예시**: `SPRING_PROFILES_ACTIVE=prod`, `DB_HOST=root` 등

---

#### 📦 Dockerfile (backend/Dockerfile)

```dockerfile
FROM gradle:8.5-jdk17-alpine AS build

WORKDIR /app

COPY build.gradle.kts settings.gradle.kts ./
COPY gradle ./gradle
RUN gradle build --no-daemon || return 0

COPY . .
RUN gradle clean build --no-daemon

FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

### 3. FastAPI (AI 서비스)

- **베이스 이미지**: `python:3.13-slim`  
- **컨테이너 수**: 4개 (GCP Compute Engine당 2개씩)
- **역할**: 모델 추론 및 AI API 제공  
- **포트**: Host 8000 → Container 8000  
- **환경변수 예시**: `MODEL_PATH=/app/model`, `ENV=prod` 등

---

#### 📦 Dockerfile (ai/Dockerfile)

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000


CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```
---



### 참고자료
[아키텍쳐 개선](https://velog.io/@prayme/%EC%82%AC%EC%9D%B4%EB%93%9C-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%84%A0%EA%B8%B0)