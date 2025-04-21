## 1. 아키텍처 구조

```mermaid
flowchart LR
    FE[Frontend - React]
    R[FastAPI Router]
    S[Service Layer]
    MB[Message Broker - Redis Stream / NATS]
    DB[(PostgreSQL)]
    RC[(Redis Cache)]
    GW[LLM Gateway - FastAPI + vLLM]
    IW[Inference Worker - GPU Pod]
    LG[(Prometheus + Grafana)]

    FE -->|HTTP JSON| R
    R  --> S
    S  -->|REST JSON| MB
    S  --> DB
    S  --> RC
    MB --> GW
    GW -->|gRPC / REST| IW
    IW --> LG
```

```
src/
├── main.py                
├── config.py            
├── routers/               
│   └── v1/
│       ├── solution.py           # /api/v1/solution
│       ├── feedback.py           # /api/v1/feedback
│       ├── interview.py          # /api/v1/interview
├── services/             
│   ├── solution.py
│   ├── feedback.py
│   ├── interview.py
├── adapters/              
│   ├── hf_client.py     
│   ├── database.py           
├── schemas/               
│   ├── solution.py
│   ├── feedback.py
│   ├── interview.py
├── core/                 
│   ├── prompt_templates.py
│   ├── logger.py
│   └── error_handler.py
├── models/               
│   ├── llm_loader.py         
│   └── inference.py 
├── workers/               
│   └── tasks.py
├── tests/                 
└── Dockerfile             
```

## 2. 각 모듈의 책임과 기능

| 모듈 경로 | 역할 | 상세 기능 |
|-----------|------|-----------|
| `main.py` | 애플리케이션 부트스트랩 | FastAPI 인스턴스 생성, 환경 설정 로드, `adapters.hf_client.load_model()` 실행 후 `app.state`에 모델 주입, 라우터 마운트 |
| `config.py` | 전역 설정 관리 | Pydantic `BaseSettings` 기반 환경변수 로드(HF 모델 경로·토큰, DB URL, Redis URL 등) |
| `routers/v1/` | API 엔드포인트 정의 | 각 도메인(solution / feedback / interview / cluster / recommendation)의 FastAPI `APIRouter` 선언 및 URL 분배 |
| &nbsp;&nbsp;`routers/v1/solution.py` | 문제 해설 API | `POST /api/v1/solution` 엔드포인트, 요청 검증·서비스 호출 |
| &nbsp;&nbsp;`routers/v1/feedback.py` | 코드 피드백 API | `POST /api/v1/feedback/*` 엔드포인트(세션 시작·질문 응답 등) |
| &nbsp;&nbsp;`routers/v1/interview.py` | 모의 면접 API | 면접 세션 시작·답변·종료 엔드포인트 |
| &nbsp;&nbsp;`routers/v1/cluster.py` | 유저 군집화 API | `POST /api/v1/cluster` |
| &nbsp;&nbsp;`routers/v1/recommendation.py` | 문제 추천 API | `POST /api/v1/recommendation` |
| `services/` | 비즈니스 로직 계층 | 입력 데이터를 가공→프롬프트 생성→모델 호출→후처리까지 핵심 로직 수행 |
| &nbsp;&nbsp;`services/solution.py` | 문제 해설 로직 | 설명/코드/알고리즘 요약 생성 |
| &nbsp;&nbsp;`services/feedback.py` | 코드 피드백 로직 | 정적 분석 + GPT 평가 질문 흐름 관리 |
| &nbsp;&nbsp;`services/interview.py` | 면접 흐름 로직 | 질문 시나리오, 답변 평가, 다음 질문 생성 |
| &nbsp;&nbsp;`services/cluster.py` | 군집화 로직 | 사용자의 풀이 패턴 기반 K‑means 등 실행 |
| &nbsp;&nbsp;`services/recommendation.py` | 추천 로직 | 군집 태그 + 미해결 문제 기반 문제 리스트 산출 |
| `adapters/` | 외부 의존성 래퍼 | DB, 캐시, Hugging Face 모델 등 시스템 경계 모듈화 |
| &nbsp;&nbsp;`adapters/hf_client.py` | LLM 클라이언트 | Qwen 모델·토크나이저 로드, `generate()` 헬퍼, 프롬프트·Sampling 파라미터 캡슐화 |
| &nbsp;&nbsp;`adapters/database.py` | DB 액세스 | SQLModel / SQLAlchemy 세션 생성, CRUD 헬퍼 |
| &nbsp;&nbsp;`adapters/redis_cache.py` | 캐시 레이어 | Redis 연결, 응답 캐싱·TTL 관리 |
| `schemas/` | 요청·응답 스키마 | Pydantic 모델로 API 계약 명세(입력 검증·OpenAPI 생성) |
| `core/prompt_templates.py` | 프롬프트 템플릿 | 해설·피드백·면접 등 기능별 템플릿 문자열과 버전 관리 |
| `core/logger.py` | 로깅 설정 | `logging.config.dictConfig` 설정, JSON 로그 포맷 정의 |
| `core/error_handler.py` | 글로벌 예외 처리 | 커스텀 Exception → FastAPI `HTTPException` 매핑, 에러 응답 통일 |
| `workers/` *(선택)* | 비동기 태스크 | Celery /RQ 워커용 모듈, 장시간 추론·배치 작업 오프로드 |
| `tests/` | 테스트 코드 | pytest 단위/통합 테스트, API 스키마 회귀 테스트 |
| `Dockerfile` | 컨테이너 정의 | Python 3.11 Slim + FastAPI + Transformers 설치, `uvicorn` 실행 스크립트 지정 |


## 3. 모듈 간 인터페이스 설계 (단일 FastAPI + 로컬 Qwen 7B 모델 구조)

### 3‑1. 기본 통신 흐름

| 구간 | 방식 | 설명 |
|------|------|------|
| **Client ↔ FastAPI Router** | HTTP REST (JSON) | 프론트엔드와 `/api/v1/*` 엔드포인트 간 통신 |
| **Router ↔ Service** | 함수 호출 | 라우터에서 Pydantic 모델 검증 후 서비스 함수 호출 |
| **Service ↔ HF Client** | 함수 호출 | `adapters.hf_client.generate(prompt)` 로 모델 추론 |
| **Service ↔ Cache / DB** | 함수 호출 | `adapters.redis_cache` · `adapters.database` 로 결과 캐시·세션 관리 |
| **Service ↔ Prompt Templates** | 함수 호출 | `core.prompt_templates` 에서 프롬프트 빌드 |

---

### 3‑2. 요청/응답 데이터

- 외부 ↔ 서버: `application/json`  
- 내부 모듈: Pydantic 객체 (`schemas/`)

---

### 3‑3. 예시 — 문제 해설 플로우

```python
# routers/v1/solution.py
@router.post("/solution", response_model=SolutionResponse)
async def create_solution(req: SolutionRequest):
    return await solution_service.generate_solution(req)
```

```python
# services/solution.py
from adapters.hf_client import generate
from core.prompt_templates import build_solution_prompt
from adapters.redis_cache import get_or_set

async def generate_solution(req: SolutionRequest):
    prompt = build_solution_prompt(req)
    # 캐시 조회 → 미스면 모델 추론
    output = await get_or_set(
        key=f"solution:{req.problem_number}:{req.language}",
        ttl=86400,
        loader=lambda: generate(prompt, max_tokens=1024)
    )
    return parse_solution(output)
```

---

### 3‑4. 세션 기반 인터페이스 (피드백 / 면접)

| 단계 | 처리 모듈 | 핵심 로직 |
|------|-----------|-----------|
| 세션 시작 | `feedback_service.start_session()` | 세션 UUID 발급 → Redis `HMSET` |
| 질문/답변 | `feedback_service.continue_session()` | 이전 상태 로드 → 모델 호출 → 새로운 질문 / 피드백 생성 |
| 종료 | `interview_service.end_session()` | 세션 결과 요약 → DB persist |

---

### 3‑5. 인터페이스 표

| 연결 모듈 | 호출 방식 | 입력 | 출력 |
|-----------|-----------|------|------|
| **Client → Router** | HTTP/JSON | `SolutionRequest` 등 | `SolutionResponse` 등 |
| **Router → Service** | Python 함수 | Pydantic 객체 | Pydantic 또는 dict |
| **Service → HF Client** | Python 함수 | Prompt str, Sampling params | LLM 응답 텍스트 |
| **Service → Redis** | Python 함수 | key/value | 캐시 hit 또는 miss |
| **Service → DB** | SQLAlchemy or SQLModel | ORM 객체 | commit 결과 |

---

## 4. 모듈화 기대 효과 (단일 서버 기준)

| 항목 | 기대 효과 |
|------|-----------|
| **레이어 최소화** | 불필요한 Controller/Orchestrator 제거로 복잡도 감소 |
| **테스트 간소화** | Router → Service 단위 테스트만 작성하면 핵심 로직 검증 가능 |
| **성능 최적화** | LLM 추론과 API I/O를 한 프로세스로 처리 → IPC 오버헤드 없음 |
| **모델 교체 유연성** | `adapters.hf_client`만 수정하면 Qwen ↔ Exaone 등 교체 가능 |
| **비용 절감** | Redis 캐시 / 경량 Sampling 파라미터로 GPU 토큰 비용 절감 |
| **단일 배포** | Docker 이미지 하나, `uvicorn --workers 1` 로 GPU 충돌 방지 |

---

## 5. 팀 시나리오 적합성 근거

| 시나리오 | 적용 지점 | 영향 범위 |
|----------|-----------|-----------|
| **A. 모델 교체 (Exaone → Qwen)** | `adapters/hf_client.py` | Service, Router는 무변경 |
| **B. 피드백 로직 개선** | `services/feedback.py`, `prompt_templates` | 세션 및 DB 무변경 |
| **C. 면접 branching 도입** | `services/interview.py` | Router, HF Client 무변경 |
| **D. 군집화 알고리즘 교체** | `services/cluster.py` | 추천 서비스는 그대로 유지 |

> 이로써 **단일 FastAPI 서버** 안에서 MSA 설계 원칙(관심사 분리)과 유연한 확장성, 비용 효율성을 동시에 확보할 수 있습니다.