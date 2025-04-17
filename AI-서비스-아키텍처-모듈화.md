## 1. 아키텍처 구조
```
app/
├── main.py
├── api/
│   └── v1/
│       ├── endpoints/
│       │   ├── solution_router.py
│       │   ├── feedback_router.py
│       │   ├── interview_router.py
│       │   ├── cluster_router.py
│       │   └── recommendation_router.py
│       └── controllers/
│           ├── solution_controller.py
│           ├── feedback_controller.py
│           ├── interview_controller.py
│           ├── cluster_controller.py
│           └── recommendation_controller.py
├── services/
│   ├── solution_service.py
│   ├── feedback_service.py
│   ├── interview_service.py
│   ├── cluster_service.py
│   └── recommendation_service.py
├── orchestrators/
│   ├── solution_orchestrator.py
│   ├── feedback_orchestrator.py
│   └── interview_orchestrator.py
├── model_servers/
│   ├── gpt_model.py
│   ├── exaone_model.py
│   └── analysis_model.py
├── core/
│   ├── prompt_templates/
│   │   ├── solution_prompt.py
│   │   ├── feedback_prompt.py
│   │   └── interview_prompt.py
│   ├── session.py
│   ├── database.py
│   └── cache.py
├── schemas/
│   ├── solution_schema.py
│   ├── feedback_schema.py
│   ├── interview_schema.py
│   ├── cluster_schema.py
│   └── recommendation_schema.py
└── utils/
    ├── code_validator.py
    ├── logger.py
    └── error_handler.py
```

## 2. 각 모듈의 책임과 기능
| 모듈 경로 | 역할 | 상세 기능 |
|-----------|------|-----------|
| `api/v1/endpoints/` | API 엔드포인트 정의 | FastAPI 라우팅 정의, 요청 URL 분배 |
| `api/v1/controllers/` | 요청 검증 및 서비스 연결 | 입력값 검증, Pydantic 스키마 사용, service 호출 |
| `services/` | 비즈니스 로직 처리 | 문제 해설, 코드 피드백, 면접 흐름, 군집화, 추천 문제 생성 등 핵심 로직 처리 |
| `orchestrators/` | 모델 추론 흐름 조정 | 프롬프트 구성, 모델 선택, 세션 상태 확인, 전/후처리 |
| `model_servers/` | LLM 호출 캡슐화 | GPT-4, Exaone 등 실제 모델에 대한 API 연동 추상화 |
| `core/prompt_templates/` | 프롬프트 템플릿 정의 | 기능별 프롬프트 구조 정의 및 버전 관리 (해설, 피드백, 면접 등) |
| `core/session.py` | 세션 상태 관리 | 피드백/면접 흐름 중 질문, 응답, 타이밍 등 대화 상태 유지 |
| `core/database.py` | DB 연동 | 사용자 정보, 풀이 이력, 세션 기록 등 저장 및 조회 기능 |
| `core/cache.py` | 캐시 유틸 | Redis 등을 활용한 GPT 응답 캐싱, 임시 결과 저장 |
| `schemas/` | 요청/응답 모델 정의 | 모든 API 입력/출력 구조 정의 (Pydantic 기반) |
| `utils/code_validator.py` | 코드 분석 도우미 | 정적 코드 분석, 문법 오류 사전 검증 등 |
| `utils/logger.py` | 로깅 처리 | 시스템 이벤트, 추론 결과, 에러 로그 출력 |
| `utils/error_handler.py` | 에러 처리 유틸 | 공통 예외 처리 및 HTTP 예외 응답 통일 |


## 3. 모듈 간 인터페이스 설계 내용
#### 기본 통신 방식

| 구간 | 방식 | 설명 |
|------|------|------|
| `Client ↔ FastAPI Router` | HTTP REST API (JSON) | 프론트엔드와 FastAPI는 REST 방식으로 통신 |
| `Router ↔ Controller` | 함수 호출 | 요청 객체를 컨트롤러 함수로 전달 |
| `Controller ↔ Service` | 함수 호출 | 검증된 요청 데이터를 서비스 로직으로 전달 |
| `Service ↔ Orchestrator` | 함수 호출 | 도메인 흐름 내에서 모델 호출과 전후처리 수행 |
| `Orchestrator ↔ Model Server` | 함수 호출 or 외부 API | GPT/Exaone 등은 내부 함수 혹은 외부 API 호출 |
| `Orchestrator ↔ Cache/DB` | Redis/SQL 함수 호출 | 결과 캐시 저장, 세션 관리 등 |

---

#### 요청/응답 데이터 포맷

- 모든 외부 API는 `application/json` 기반
- 내부 모듈 간 데이터는 Pydantic 모델 (`schemas/`) 사용

#### 예시: 문제 해설 요청

**1) Router → Controller**

```python
@router.post("/solution")
def create_solution(request: SolutionRequest):
    return solution_controller.handle_solution(request)
```

**2) Controller → Service**

```python
def handle_solution(request: SolutionRequest):
    return solution_service.generate_solution(request)
```

**3) Service → Orchestrator**

```python
def generate_solution(request):
    return solution_orchestrator.run_solution_flow(request)
```

**4) Orchestrator → Model Server**

```python
def run_solution_flow(request):
    prompt = build_solution_prompt(request)
    result = gpt_model.call(prompt)
    return parse_solution(result)
```

---

#### 세션 기반 인터페이스 (피드백/면접)

- `session_id`를 기준으로 대화 흐름 유지
- `core/session.py`에서 상태 저장/로드
- 예: 피드백 진행 중 질문 응답은 다음처럼 처리

```python
feedback_orchestrator.continue_feedback(session_id, user_input)
→ 이전 질문 ID, 사용자 응답, 현재 상태를 세션에서 로드
→ 모델 호출 → 피드백 및 다음 질문 생성
```

---

#### 프롬프트 템플릿 구조

- `core/prompt_templates/*.py` 내 함수에서 **프롬프트 동적 생성**
- `orchestrator`는 prompt와 model 호출을 분리하여 유지

```python
from core.prompt_templates.solution_prompt import build_prompt

prompt = build_prompt(problem_data)
response = gpt_model.call(prompt)
```

---

#### 인터페이스 표 정리

| 연결 모듈 | 방식 | 요청 데이터 | 응답 데이터 |
|-----------|------|-------------|-------------|
| Client → Router | HTTP JSON | `SolutionRequest`, `FeedbackStartRequest` 등 | `SolutionResponse`, `FeedbackResponse` 등 |
| Router → Controller | 함수 | Pydantic 객체 | dict 또는 Response 객체 |
| Controller → Service | 함수 | 유효성 검증된 객체 | 도메인 처리 결과 |
| Service → Orchestrator | 함수 | 문제 정보, 코드, 세션 ID 등 | 추론 결과 or 세션 응답 |
| Orchestrator → Model | 내부 함수 or 외부 API | 완성된 Prompt 문자열 | GPT 응답 텍스트 or JSON |
| Orchestrator → Cache | Redis | key/value 저장 및 조회 | 캐시된 응답 or None |
| Orchestrator → DB | SQLAlchemy or ORM | 세션, 피드백 기록 저장 | 저장 결과 (commit 등) |


## 4. 모듈화로 기대되는 효과
| 항목 | 기대 효과 |
|------|-----------|
| **기능 단위 책임 분리** | 한 기능 수정 시 다른 기능에 영향 없음 |
| **개발 병렬화 가능** | 해설, 피드백, 면접 기능을 각각 분담 가능 |
| **모델 교체 유연성** | GPT → Exaone, DeepSeek 등 변경 시 model_server만 수정 |
| **프롬프트 버전 관리** | 템플릿을 core에서 관리하여 실험/A-B 테스트 용이 |
| **테스트/디버깅 편리** | controller, service, orchestrator 각각 단위 테스트 가능 |
| **비용 최적화 가능** | 캐시 및 경량화 모델 연동으로 GPT 호출 비용 절감 |
| **배포 분리 용이** | 모델 서버만 별도 GPU 서버로 빼는 구조로 확장 가능 |


## 5. 팀 서비스 시나리오에 부합하는 근거
#### 시나리오 1: GPT 모델 교체
- `solution_orchestrator.py`에서 `gpt_model.py` 대신 `exaone_model.py` 사용 설정만 변경
- 다른 모듈은 전혀 영향받지 않음

#### 시나리오 2: 피드백 로직 개선
- 질문/답변 방식이 변경되더라도 `feedback_orchestrator.py` 또는 프롬프트만 수정하면 됨

#### 시나리오 3: 면접 세션 중 branching 흐름 도입
- `interview_orchestrator.py` 내 세션 상태 기반 분기 처리만 추가

#### 시나리오 4: 유저 군집화 알고리즘 교체
- `cluster_service.py`만 교체하고, 추천 흐름은 그대로 유지