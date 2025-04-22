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

**변경 후**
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