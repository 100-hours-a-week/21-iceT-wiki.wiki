# 모델 API 설계

## 1. 엔드포인트 목록 및 기능

| 기능 | Method | Endpoint | 설명 |
|------|--------|-----------|------|
| 문제 해설 생성 | `POST` | `/api/v1/solution` | 백준 문제 정보를 받아 언어별 해설 생성 |
| 코드 피드백 시작 | `POST` | `/api/v2/feedback/start` | 사용자 코드 기반 피드백 세션 시작 |
| 코드 피드백 답변 | `POST` | `/api/v2/feedback/answer` | 사용자 질문에 챗봇이 피드백 제공 |
| 면접 질문 시작 | `POST` | `/api/v2/interview/start` | 사용자 코드 기반 면접 세션 시작 |
| 면접 질문 답변 | `POST` | `/api/v2/interview/answer` | 사용자 답변에 챗봇이 피드백 및 추가 질문 제공 |
| 면접 종료 | `POST` | `/api/v2/interview/end` | 면접 세션 종료 및 최종 평가 |
| 유저 군집화 | `POST` | `/api/v3/cluster` | 사용자를 푼 문제 리스트 기반으로 군집화 |
| 추천 문제 제공 | `POST` | `/api/v4/recommendation` | 사용자 군집 및 푼 문제를 기반으로 문제 추천 |

## 2. API 요청/응답 예시

#### `/api/v1/solution`

백준 문제 정보를 바탕으로 언어별 해설 생성

- Request

```json
{
  "problem_number": 1000,
  "title": "A+B",
  "description": "두 정수 A와 B를 입력받은 다음, A+B를 출력하는 문제",
  "input_example": "1 2",
  "output_example": "3",
  "language": "python"
}
```

- Response

```json
{
  "language": "python",
  "problem_check": {
    "problem_description": "A와 B가 주어지고 두 수의 합을 구해야 합니다.",
    "algorithm": "단순한 수 입력 및 합 계산을 하는 구현 문제입니다."
  },
  "problem_solving": "+연산자를 사용해서 해결합니다.",
  "solution_code": "a, b = map(int, input().split())\nprint(a + b)"
}
```

#### `/api/v2/feedback/start`

백준 문제와 코드를 보내 세션 시작, 이후 챗봇이 해당 코드를 바탕으로 피드백 시작

- Request

```json
{
  "user_id": "abc123",
  "problem": {
    "problem_number": 1040,
    "title": "가격표",
    "description": "가격표 중 가장 비싼 물품과 가장 저렴한 물품 찾기",
    "input_example": "2000 3000 5000 1000",
    "output_example": "5000 1000",
  }
  "user_code": "N = int(input())\nname = []\nprice = []\nfor _ in range(N):\nS, P = input().split()..."
}
```

- Response

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",
  "title": "정렬 알고리즘 개선 피드백",
  "message": "사용하신 sorted 함수는 기본적인 정렬에는 적절하지만...",
  "timestamp": "2025-04-16T18:25:00"
}
```


#### `/api/v2/feedback/answer`

유저가 질문하면 챗봇이 답변

- Request

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",
  "content": "이 코드의 시간복잡도는 어떻게 되나요?"
}
```

- Response

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",
  "message": "해당 코드에서 sorted 함수는 Timsort 알고리즘을 기반으로 하며, 평균 시간 복잡도는 O(n log n)입니다.",
  "timestamp": "2025-04-16T19:30:00"
}
```


#### `/api/v2/interview/start`

백준 문제와 코드를 보내 세션 시작, 이후 챗봇이 해당 코드를 바탕으로 면접 시작

- Request

```json
{
  "user_id": "abc123",
  "problem": {
    "problem_number": 1040,
    "title": "가격표",
    "description": "가격표 중 가장 비싼 물품과 가장 저렴한 물품 찾기",
    "input_example": "2000 3000 5000 1000",
    "output_example": "5000 1000",
  }
  "user_code": "N = int(input())\nname = []\nprice = []\nfor _ in range(N):\nS, P = input().split()..."
}
```

- Response

```json
{
  "question_id": 1
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",
  "title": "정렬 문제 모의 면접",
  "question_message": "이 코드의 시간복잡도를 설명해주세요.",
  "timestamp": "2025-04-16T18:25:00"
}
```


#### `/api/v2/interview/answer`

유저가 질문에 답변하면 챗봇이 피드백과 다음 질문 제공

- Request

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",
  "answer_message": "O(1)입니다. 입력값이 고정이기 때문입니다.",
  "question_id": 1
}
```

- Response

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",
  "feedback": {
    "question_id": 1,
    "feedback_message": "정확합니다! 입력 크기에 따라 실행 시간이 변하지 않으므로 O(1)입니다.",
  "next_question": {
    "question_id": 2
    "question_message": "이 코드에서 개선 가능한 부분이 있다면 설명해주세요."
  }
}
```


#### `/api/v2/interview/end`

종료버튼 클릭 시 최종 평가 및 면접 종료

- Request

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456"
}
```

- Response

```json
{
  "session_id": "f4c2a1e0-1234-4567-890a-abcdef123456",  
  "message": "이번 면접 결과를 알려드리겠습니다. 총 평가로는 ..."
}
```


#### `/api/v3/cluster`

사용자 아이디와 푼 문제 번호 리스트를 바탕으로 유저 군집화

- Request

```json
{
  "user_id": "abc123",
  "solved_problems": [1000, 1040, 10866, 11723],
  "language": "python"
}
```

- Response

```json
{
  "user_id": "abc123",
  "cluster_id": 3,
  "cluster_label": "초급 구현 위주 학습자"
}
```

#### `/api/v4/recommendation`

사용자 아이디와 푼 문제 번호 리스트, 유저가 속한 군집을 바탕으로 문제 추천

- Request

```json
{
  "user_id": "abc123",
  "cluster_label": "초급 구현 위주 학습자"
  "solved_problems": [1000, 1040, 10866, 11723]
}
```

- Response

```json
{
  "user_id": "abc123",
  "recommended_problems": [
    {
      "problem_number": 1920,
      "title": "수 찾기",
      "tier": "Silver IV"
    },
    {
      "problem_number": 11724,
      "title": "연결 요소의 개수",
      "tier": "Silver II"
    }
  ]
}
```


### 공통 에러 응답 예시

- 400 Bad Request

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력 형식이 잘못되었습니다. problem_number는 필수입니다.",
    "hint": "필수 필드 누락 여부를 확인하세요."
  }
}
```

- 500 Internal Server Error

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "모델 추론 중 오류가 발생했습니다.",
    "hint": "서버 로그를 확인하거나 모델 상태를 점검하세요."
  }
}
```

## 3. 입력/출력 스키마

### POST /api/v1/solution

#### Request Body

| 필드             | 타입   |
|------------------|--------|
| problem_number   | int    |
| title            | string |
| description      | string |
| input_example    | string |
| output_example   | string |
| language         | string |

#### Success Response (200)

| 필드                         | 타입    |
|------------------------------|---------|
| language                     | string  |
| problem_check                | object  |
| ⎿ problem_description        | string  |
| ⎿ algorithm                  | string  |
| problem_solving              | string  |
| solution_code                | string  |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v2/feedback/start

#### Request Body

| 필드              | 타입    |
|-------------------|---------|
| user_id           | string  |
| problem           | object  |
| ⎿ problem_number  | int     |
| ⎿ title           | string  |
| ⎿ description     | string  |
| ⎿ input_example   | string  |
| ⎿ output_example  | string  |
| user_code         | string  |

#### Success Response (200)

| 필드       | 타입               |
|------------|--------------------|
| session_id | string             |
| title      | string             |
| message    | string             |
| timestamp  | string (ISO 8601)  |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v2/feedback/answer

#### Request Body

| 필드        | 타입   |
|-------------|--------|
| session_id  | string |
| content     | string |

#### Success Response (200)

| 필드        | 타입               |
|-------------|--------------------|
| session_id  | string             |
| message     | string             |
| timestamp   | string (ISO 8601)  |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v2/interview/start

#### Request Body

| 필드              | 타입    |
|-------------------|---------|
| user_id           | string  |
| problem           | object  |
| ⎿ problem_number  | int     |
| ⎿ title           | string  |
| ⎿ description     | string  |
| ⎿ input_example   | string  |
| ⎿ output_example  | string  |
| user_code         | string  |

#### Success Response (200)

| 필드              | 타입               |
|-------------------|--------------------|
| question_id       | int                |
| session_id        | string             |
| title             | string             |
| question_message  | string             |
| timestamp         | string (ISO 8601)  |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v2/interview/answer

#### Request Body

| 필드           | 타입   |
|----------------|--------|
| session_id     | string |
| answer_message | string |
| question_id    | int    |

#### Success Response (200)

| 필드            | 타입               |
|-----------------|--------------------|
| session_id      | string             |
| feedback        | object             |
| ⎿ question_id   | int                |
| ⎿ feedback_message | string          |
| next_question (optional) | object    |
| ⎿ question_id   | int                |
| ⎿ question_message | string          |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v2/interview/end

#### Request Body

| 필드        | 타입   |
|-------------|--------|
| session_id  | string |

#### Success Response (200)

| 필드        | 타입   |
|-------------|--------|
| session_id  | string |
| message     | string |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v3/cluster

#### Request Body

| 필드             | 타입          |
|------------------|---------------|
| user_id          | string        |
| solved_problems  | List[int]     |
| language (optional) | string     |

#### Success Response (200)

| 필드           | 타입    |
|----------------|---------|
| user_id        | string  |
| cluster_id     | int     |
| cluster_label  | string  |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |

---

### POST /api/v4/recommendation

#### Request Body

| 필드             | 타입          |
|------------------|---------------|
| user_id          | string        |
| cluster_label    | string        |
| solved_problems  | List[int]     |

#### Success Response (200)

| 필드                  | 타입                       |
|-----------------------|----------------------------|
| user_id               | string                     |
| recommended_problems  | List[RecommendedProblem]   |
| ⎿ problem_number      | int                        |
| ⎿ title               | string                     |
| ⎿ tier                | string                     |

#### Error Response (400 / 500)

| 필드      | 타입               |
|-----------|--------------------|
| error     | object             |
| ⎿ code    | string             |
| ⎿ message | string             |
| ⎿ hint    | string (optional)  |



## 4. 서비스 구조에서의 역할 및 연동 관계

```
(Client)
   │
   ▼
[FastAPI Endpoint] ──> [Controller] ──> [Service Logic]
                                      │
                                      ├─> Solution Generation
                                      ├─> Feedback Generation
                                      ├─> Interview Questions
                                      ├─> User Clustering
                                      └─> Problem Recommendation

                      ↕               ↕
                 [core/model]    [core/database]
```

### 공통 데이터 흐름

- 사용자가 문제 정보, 코드 등을 입력
- Controller가 요청 수신 후 Service Logic으로 전달
- Service Logic이 AI 모델을 호출하여 결과 생성
- 결과를 Controller가 JSON 응답으로 반환

### 공통 에러 응답

| Status | message                  | data 예시 |
|--------|--------------------------|-----------|
| 400    | "invalid_request"         | null      |
| 500    | "internal_server_error"  | null      |

