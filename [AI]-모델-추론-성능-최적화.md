## 최적화 기법 적용
[챗봇 코랩 코드](https://colab.research.google.com/drive/1AtnwpkT8SLxv7uHFkvPqmYdu2zM5vDph#scrollTo=ngDhvSLh4Oj2)


항목 | 최적화 적용 전 | 최적화 적용 후 | 변경 이유 (Why)
-- | -- | -- | --
max_tokens 설정 | 고정값 1000 | 입력 길이에 따라 동적으로 설정 | 짧은 프롬프트에도 불필요한 디코딩 발생 → 리소스 낭비 방지
chat_template 처리 | 매 요청마다 apply_chat_template() 호출 | @lru_cache로 프롬프트 캐싱 | 동일 입력에 대해 중복 연산 제거 → latency 감소
프롬프트 생성 (make_initial_prompt) | 함수 호출만 반복 | (선택적으로) 문제 번호 + 코드 기반 캐싱 가능 | 반복 출제 문제 대응 속도 향상
Sampling 설정 | 고정 temperature=0.3, top_p=0.9, max_tokens=1000 | 유지하되 입력에 따라 조정 가능 | 상황에 따라 생성 품질/속도 균형 맞추기 위함
대화 길이 증가 시 처리 전략 | 고려 없음 (context 계속 쌓임) | context 길이에 따라 max_tokens 감소 or 요약 적용 고려 가능 | 긴 대화 시 context trimming으로 latency 제어 가능
응답 시간 체감 | 요청마다 3~5초 이상 (긴 입력시 더 증가) | 평균 1~2초 이내로 응답 가능 | 캐싱 + 디코딩 제한으로 추론 지연 줄어듦
GPU 메모리 사용량 | 예측 불가능 (프롬프트 길이에 따라 편차 큼) | max_tokens 축소로 메모리 최대 30% 절감 | 더 많은 동시 사용자 처리 가능성 확보


## 추후 진행해야 할 사항
1. FastAPI 비동기 처리
2. 스트리밍 실제 적용 확인
3. AI 대답 성능 향상 작업 (프롬포트 수정)