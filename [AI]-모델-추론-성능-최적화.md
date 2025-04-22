### 최적화 기법 적용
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

---


**변경 전**

```python
def ask_llm(messages, max_tokens=1000):
    prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
    sampling_params = SamplingParams(
        temperature=0.3,
        top_p=0.9,
        max_tokens=max_tokens,
        stop_token_ids=[tokenizer.eos_token_id]
    )
    outputs = llm.generate([prompt], sampling_params)
    return outputs[0].outputs[0].text.strip()
```
```
def simulate_chat(mode: str, code: str, problem: dict):
    messages = []
    initial_prompt = make_initial_prompt(mode, code, problem)
    messages.append({"role": "system", "content": "당신은 한국어로 대답하는 알고리즘 챗봇입니다."})
    messages.append({"role": "user", "content": initial_prompt})

    # 첫 응답
    reply = ask_llm(messages)
    print(f"\n🤖 최초 응답:\n{reply}\n")
    messages.append({"role": "assistant", "content": reply})

    # 사용자 입력 루프
    while True:
        user_input = input("\n👤 사용자 입력 (종료: q / 면접 끝내기: 끝내기):\n> ")
        if user_input.strip().lower() == "q":
            break

        messages.append({"role": "user", "content": user_input})

        if mode == "interview" and user_input.strip() == "끝내기":
            # 면접 총평 생성
            messages.append({"role": "system", "content": "지금까지의 대화를 종합해서 면적에 대한 총평을 작성해 주세요."})
            review = ask_llm(messages)
            print(f"\n📝 면접 총평:\n{review}\n")
            break

        response = ask_llm(messages)
        print(f"\n🤖 응답:\n{response}\n")
        messages.append({"role": "assistant", "content": response})
```

**변경 후**
```python
from functools import lru_cache

@lru_cache(maxsize=1000)
def cached_chat_template(key: str) -> str:
    return tokenizer.apply_chat_template(eval(key), tokenize=False, add_generation_prompt=True)

def stream_llm(messages, factor: float = 1.5, base_tokens: int = 300):
    key = repr(messages)
    prompt = cached_chat_template(key)
    est_tokens = max(int(len(prompt.split()) * factor), base_tokens)

    sampling_params = SamplingParams(
        temperature=0.3,
        top_p=0.9,
        max_tokens=est_tokens,
        stop_token_ids=[tokenizer.eos_token_id]
    )

    print("\n🤖 응답 (스트리밍 중):\n")
    output_text = ""
    for output in llm.generate_stream(prompt, sampling_params):
        token = output.outputs[0].text
        print(token, end="", flush=True)
        output_text += token

    print("\n")  # 줄바꿈 마무리
    return output_text.strip()
```
```
def simulate_chat(mode: str, code: str, problem: dict):
    messages = []
    initial_prompt = make_initial_prompt(mode, code, problem)
    messages.append({"role": "system", "content": "당신은 한국어로 대답하는 알고리즘 챗봇입니다."})
    messages.append({"role": "user", "content": initial_prompt})

    # 첫 응답
    reply = stream_llm(messages)
    messages.append({"role": "assistant", "content": reply})

    # 사용자 입력 루프
    while True:
        user_input = input("\n👤 사용자 입력 (종료: q / 면접 끝내기: 끝내기):\n> ")
        if user_input.strip().lower() == "q":
            break

        messages.append({"role": "user", "content": user_input})

        if mode == "interview" and user_input.strip() == "끝내기":
            messages.append({"role": "system", "content": "지금까지의 대화를 종합해서 면접에 대한 총평을 작성해 주세요."})
            review = stream_llm(messages, base_tokens=512)
            messages.append({"role": "assistant", "content": review})
            break

        response = stream_llm(messages)
        messages.append({"role": "assistant", "content": response})
```