# 모델 API 설계

### why
백준 문제 해설 및 코드 피드백 기능을 포함한 AI 서비스를 개발하고 있으며, 이를 위해 외부에서 AI 모델을 안정적으로 호출할 수 있는 인터페이스가 필요함

잘 정의된 모델 API는 문제 해설/코드 피드백 기능을 FastAPI 백엔드와 프론트엔드/외부 클라이언트가 효율적으로 연동할 수 있도록 하며, 모델 로직과 서비스 로직을 분리하여 유지보수성과 확장성을 높임

API 명세 없이 GPT 모델을 직접 호출하거나 내재하면 서비스 코드에 모델 호출/후처리 로직이 얽히고, 문제 유형별 응답 형식 관리나 다국어 대응 등이 어려움

따라서 표준화된 API를 먼저 설계하는 것은 향후 확장성과 협업을 위해 필수적임

---

### 문제 해설

엔드포인트 : `POST /generate/explanation`

용도 : 문제 번호, 설명, 예제 입출력을 입력받아 해설 생성 및 반환

요청 본문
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
응답 예시 성공 (200 OK)
```json
{
  "language": "python",
  "solution_code": "a, b = map(int, input().split())\nprint(a + b)",
  "algorithm": "단순한 수 입력 및 합 계산",
  "data_structure": "없음"
}
```
실패 (400 Bad Request)
```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "입력 형식이 잘못되었습니다. problem_number는 필수입니다.",
    "hint": "필수 필드 누락 여부를 확인하세요."
  }
}
```

실패 (500 Bad Request)
```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "모델 추론 중 오류가 발생했습니다.",
    "hint": "서버 로그를 확인하거나 모델 상태를 점검하세요."
  }
}
```

### 코드 피드백

엔드포인트 : `POST /generate/feedback`

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "모델 추론 중 오류가 발생했습니다.",
    "hint": "서버 로그를 확인하거나 모델 상태를 점검하세요."
  },
  "data": null
}
```


# 모델 추론 성능 최적화

### why

초기 통합된 모델은 기능을 만족하더라도, 추론(latency) 지연이나 과도한 자원 소모로 실제 서비스에 부담을 줄 수 있다. 

초기에 OpenAI GPT API를 통해 빠르게 기능 구현 및 테스트를 해도, 실제 사용자가 늘어나고 트래픽이 증가하면 응답 지연, API비용, 보안 문제 등이 생긴다.

따라서 비용이 낮고, 속도가 예측 가능하며, 보안도 내부에서 통제할 수 있는 구조를 만들기 위해 로컬 모델을 사용한 후 안정적이고 효율적인 최적화 기법을 적용해야 한다.

