## 1. 아키텍처 구조

```mermaid
flowchart LR
    FE[Frontend – React]
    SP[Backend – Spring Boot]
    API[AI Server – FastAPI + vLLM]
    DB[(PostgreSQL)]
    RC[(Redis Cache)]

    FE -->|HTTP JSON| SP
    SP -->|HTTP JSON| API
    API -->|ORM / SQL| DB
    API -->|GET/SETEX| RC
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
│   ├── redis_cache.py         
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
| `routers/v1/` | API 엔드포인트 정의 | 각 도메인(solution / feedback / interview)의 FastAPI `APIRouter` 선언 및 URL 분배 |
| &nbsp;&nbsp;`routers/v1/solution.py` | 문제 해설 API | `POST /api/v1/solution` 엔드포인트, 요청 검증·서비스 호출 |
| &nbsp;&nbsp;`routers/v1/feedback.py` | 코드 피드백 API | `POST /api/v1/feedback/*` 엔드포인트(세션 시작·질문 응답 등) |
| &nbsp;&nbsp;`routers/v1/interview.py` | 모의 면접 API | 면접 세션 시작·답변·종료 엔드포인트 |
| `services/` | 비즈니스 로직 계층 | 입력 데이터를 가공→프롬프트 생성→모델 호출→후처리까지 핵심 로직 수행 |
| &nbsp;&nbsp;`services/solution.py` | 문제 해설 로직 | 설명/코드/알고리즘 요약 생성 |
| &nbsp;&nbsp;`services/feedback.py` | 코드 피드백 로직 | 정적 분석 + 평가 질문 흐름 관리 |
| &nbsp;&nbsp;`services/interview.py` | 면접 흐름 로직 | 질문 시나리오, 다음 질문 생성, 답변 평가 |
| `adapters/` | 외부 의존성 래퍼 | DB, 캐시, Hugging Face 모델 등 시스템 경계 모듈화 |
| &nbsp;&nbsp;`adapters/hf_client.py` | LLM 클라이언트 | Qwen 모델·토크나이저 로드, `generate()` 헬퍼, 프롬프트·Sampling 파라미터 캡슐화 |
| &nbsp;&nbsp;`adapters/redis_cache.py` | 캐시 레이어 | Redis 연결, 응답 캐싱·TTL 관리 |
| `schemas/` | 요청·응답 스키마 | Pydantic 모델로 API 계약 명세(입력 검증·OpenAPI 생성) |
| `core/prompt_templates.py` | 프롬프트 템플릿 | 해설·피드백·면접 등 기능별 템플릿 문자열과 버전 관리 |
| `core/logger.py` | 로깅 설정 | `logging.config.dictConfig` 설정, JSON 로그 포맷 정의 |
| `core/error_handler.py` | 글로벌 예외 처리 | 커스텀 Exception → FastAPI `HTTPException` 매핑, 에러 응답 통일 |
| `models/llm_loader.py` | **vLLM 엔진 초기화**         | `engine = AsyncLLM(model=..., gpu_memory=...)` 싱글턴으로 인스턴스 유지 |
| `models/inference.py`  | **게이트웨이 ↔ 워커 인터페이스** | `async generate(prompt, params)` – 게이트웨이에서 워커로 추론 요청 전달 |
| `workers/` | 비동기 태스크 | Celery /RQ 워커용 모듈, 장시간 추론·배치 작업 오프로드 |
| `tests/` | 테스트 코드 | pytest 단위/통합 테스트, API 스키마 회귀 테스트 |
| `Dockerfile` | 컨테이너 정의 | Python 3.11 Slim + FastAPI + Transformers 설치, `uvicorn` 실행 스크립트 지정 |


## 3. 모듈 간 인터페이스 설계 (단일 FastAPI + 로컬 Qwen 7B 모델 구조)

### 3‑1. 기본 통신 흐름

| 구간 | 방식 | 설명 |
|------|------|------|
| **Client ↔ FastAPI Router** | HTTP REST (JSON) | 프론트엔드와 `/api/v1/*` 엔드포인트 간 통신 |
| **Router ↔ Service** | Python 함수 호출 | Pydantic 모델 검증 후 서비스 로직 함수 호출 |
| **Service ↔ LLM Inference** | Python 함수 호출 | `models.inference.generate(prompt)` 통해 vLLM 추론 수행 |
| **Service ↔ Prompt Templates** | Python 함수 호출 | `core.prompt_templates.build_*()` 함수로 프롬프트 생성 |
| **Service ↔ Cache | Python 함수 호출 | `adapters.redis_cache`를 통해 결과 캐싱 또는 세션 저장 |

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
from models.inference import generate
from core.prompt_templates import build_solution_prompt
from adapters.redis_cache import get_or_set

async def generate_solution(req: SolutionRequest):
    prompt = build_solution_prompt(req)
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
| 세션 시작 | `feedback_service.start_session()` | 세션 UUID 발급 → Redis `HSET` |
| 질문/답변 | `feedback_service.continue_session()` | 이전 상태 로드 → 프롬프트 생성 → 모델 추론 질문 → 생성 |
| 종료 | `interview_service.end_session()` | 세션 결과 요약 → DB persist |

---

### 3‑5. 인터페이스 표

| 연결 모듈 | 호출 방식 | 입력 | 출력 |
|-----------|-----------|------|------|
| **Client → Router** | HTTP/JSON | `SolutionRequest`, `FeedbackRequest` 등 | `SolutionResponse` 등 |
| **Router → Service** | Python 함수 | Pydantic 객체 | dict 또는 Pydantic |
| **Service → LLM Inference** | Python 함수 | Prompt 문자열, 샘플링 옵션 | 모델 응답 텍스트 |
| **Service → Redis** | Python 함수 | 키/값 기반 | 캐시 결과 or miss |
| **Service → DB** | ORM 함수 호출 | SQLModel 객체 | 커밋 결과 |

---

## 4. 모듈화 기대 효과 (단일 서버 기준)

| 항목 | 기대 효과 |
|------|-----------|
| **레이어 최소화** | Controller/Orchestrator 제거 → 단순하고 직관적인 구조 |
| **테스트 간소화** | Router → Service만 테스트하면 로직 검증 가능 |
| **성능 최적화** | API와 추론을 한 프로세스에서 처리 → 오버헤드 최소화 |
| **모델 교체 유연성** | `models/llm_loader.py`와 `models/inference.py`만 변경하면 다른 모델로 쉽게 교체 |
| **비용 절감** | Redis TTL 캐시로 중복 요청 방지 → 토큰 비용 절감 |
| **단일 배포** | FastAPI + 모델을 Docker 하나로 묶음 → 배포 편리, GPU 충돌 없음 (`--workers 1` 고정) |

---

## 5. 팀 시나리오 적합성 근거

| 시나리오 | 적용 지점 | 영향 범위 |
|----------|-----------|-----------|
| **A. 모델 교체 (Exaone → Qwen)** | `llm_loader.py` + `inference.py` | 나머지 서비스 및 API는 무변경 |
| **B. 피드백 로직 개선** | `services/feedback.py`, `prompt_templates` | 세션 스키마·DB 무변경 |
| **C. 면접 branching 도입** | `services/interview.py` | Router나 모델 호출부는 그대로 |

> 이로써 **단일 FastAPI 서버** 안에서 MSA 설계 원칙(관심사 분리)과 유연한 확장성, 비용 효율성을 동시에 확보할 수 있음.