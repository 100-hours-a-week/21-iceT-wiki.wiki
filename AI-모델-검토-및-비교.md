# DeepSeek‑Coder 7B vs Qwen 2.5‑Coder 7B vs EXAONE‑Deep 7.8B  

| 항목 | **DeepSeek‑Coder 7B Instruct v1.5** | **Qwen 2.5‑Coder 7B Instruct** | **EXAONE‑Deep 7.8B** |
|------|-------------------------------------|--------------------------------|----------------------|
| **출시** | 2023 Nov (DeepSeek) | 2024 Dec (Alibaba) | 2025 Mar (LG AI 연구원) |
| **라이선스** | MIT‑style + 상업 허용 | Apache‑2.0 | **NC (비영리 전용)** |
| **파라미터** | 6.7 B | 7.6 B | 7.8 B |
| **코드 특화** | 87 % 코드 전용 학습 | 전용 코드 GPT + 자연어 | 일반 + 수학 + 코드 혼합 |
| **맥스 컨텍스트** | 4 K | **128 K** | 32 K |
| **Human‑Eval (pass@1)** | 64.1 % | 88.4 % | 55 % |
| **LiveCodeBench (pass@1)** | – | **63.9 %** | 55 % |
| **FP16 VRAM (@24 GB GPU)** | **12 GB** (13 GB peak) | 14 GB | 15–16 GB |
| **4‑bit AWQ/GPTQ** | 3–5 GB VRAM | 5–6 GB | 6–7 GB |
| **평균 추론 속도** | 80 tok/s (BF16) / **120 tok/s (AWQ)** | 45 tok/s (GPTQ‑4bit) | 65 tok/s (BF16) |
| **장점** | • 최고 Human‑Eval<br>• VRAM 여유 12 GB<br>• 상업 사용 OK | • 128 K 창 → 문제+코드 한꺼번에 투입 가능<br>• 한글 Q&A 강점 | • 한국어 reasoning 최강<br>• 수학·알고리즘 해설 우수 |
| **단점** | – 긴 입력(>16 K) 한계 | – 약간 높은 VRAM 요구 | – **상업 이용 불가**<br>– Human‑Eval 열세 |

---

## 모델별 핵심 요약

### 1. DeepSeek‑Coder 7B Instruct
- 2 T 토큰 중 **87 % 코드**로 학습, Human‑Eval 상위권  
- FP16 추론 ≈ 12 GB, 4‑bit AWQ 시 3 GB 이하  
- 16 K 컨텍스트 + 빠른 토큰 속도 → **24 GB GPU 싱글 카드 서비스에 최적**  
- MIT‑style 라이선스 + 상업 허용

### 2. Qwen 2.5‑Coder 7B Instruct
- 128 K 맥스 컨텍스트 → 문제 지문·예시·코드를 한 번에 제공 가능  
- LiveCodeBench 63.9 % 수준, 한글 프롬프트 품질 양호  
- FP16 14 GB (Int4 ≈ 5.5 GB) — 24 GB 환경에서도 여유  
- Apache‑2.0 라이선스

<img width="518" alt="스크린샷 2025-04-18 오후 1 49 36" src="https://github.com/user-attachments/assets/d6ea866b-7721-4c8a-a925-972ada2dfb62" />

### 3. EXAONE‑Deep 7.8 B
- 한국어·수학·코드 혼합 학습, 알고리즘 해설 표현력 강점  
- FP16 15 GB, Int4 6 GB — 메모리는 허용 범위  
- **비영리‑전용 라이선스** → 공개 교육/연구용에 적합, 상업 서비스엔 부적합

---

## 목적에 따른 가이드

| 목적 | 추천 모델 | 이유 |
|------|-----------|------|
| **상업 MVP → 자체 호스팅** | **DeepSeek‑Coder 7B** | 성능·속도·VRAM 균형 우수, 라이선스 자유 |
| **긴 지문/코드 한 번에 처리** | Qwen 2.5‑Coder 7B | 128 K 맥스 컨텍스트 |

> AWQ 4‑bit 로 양자화 후 `vllm --quantization awq` 를 쓰면,  
> 24 GB RTX 4090 한 장에서도 **100 tok/s 이상** 응답 가능하며 메모리 < 6 GB.

---

## 추론 최적화 아이디어

| 병목 | 최적화 기법 | 기대 효과 |
|------|------------|-----------|
| GPU VRAM 압박 | 4‑bit AWQ/GPTQ 양자화 | VRAM ↓ 60 %, 속도 ↑ 10–20 % |
| 토큰 프리필 지연 | **vLLM** + Flash‑Attention‑2 | 배치 처리로 QPS ↑ 2–3× |
| 반복 프롬프트 전송 | **Prompt 캐싱 / KV 캐싱** | 동일 문제 재질문 시 latency ↓ 80 % |
| 정적 메타데이터 | **문제 정보 RAG 캐시** | IO 지연 제거, 컨텍스트 토큰 절감 |

---

