# LLM API Pricing & Cloud GPU Cost Cheatsheet

A practical engineering cheatsheet for estimating real monthly LLM API bills—accounting for **output-to-input token ratios**, **prompt caching**, **long-context pricing cliffs**, **KV-cache VRAM sizing**, and **API vs. cloud GPU break-even**.

> **Interactive Calculators (Free, No Signup Required):**
> - **[LLMCosting — Monthly LLM API & Prompt Caching Calculator](https://llmcosting.com/)** (30+ models across 11 providers: OpenAI, Anthropic, Google, DeepSeek, xAI, Mistral, Qwen, Moonshot, Z.ai, MiniMax, and Groq)
> - **[Side-by-Side Model Comparison](https://llmcosting.com/compare/)**
> - **[Cloud GPU & Break-Even Calculator](https://llmcosting.com/gpu-pricing/)**
> - **[LLM VRAM & KV-Cache Calculator](https://llmcosting.com/vram-calculator/)**

---

## 1. Real Monthly LLM API Cost Formula

Flat `$/1M input tokens` tables routinely underestimate production spend by **2x–4x** because they omit output token multipliers (typically 3x–8x input rates), prompt cache hit rates, and long-context surcharges.

### Baseline Per-Request Formula

```text
effective_input_rate = (1 - h) * base_input_rate + h * cached_input_rate + w * cache_write_rate

cost_per_request = (input_tokens / 1e6) * effective_input_rate
                 + (output_tokens / 1e6) * output_rate

monthly_cost = monthly_requests * avg_turns_per_task * cost_per_request
```

Where:
- `h` = prompt cache hit rate (typically `0.60–0.85` for chat & multi-turn agents with static system prompts/tool schemas)
- `w` = cache write fraction (the fraction of input tokens written to cache on cold misses)
- `output_tokens` = visible completion tokens **plus** hidden reasoning/thinking tokens (billed at output rates)

---

## 2. Four Production Cost Multipliers to Check

| Multiplier | Why It Breaks Simple Spreadsheets | How to Model It |
|---|---|---|
| **Output/Input Ratio** | Output tokens cost 3x–8x more than input tokens; reasoning models emit hidden thinking tokens. | Estimate input and output tokens separately. |
| **Prompt Caching** | Cached prefix reads cost 50%–95% less than uncached input, flipping model rankings. | Include realistic cache hit rate `h` and write frequency `w`. |
| **Long-Context Cliffs** | Crossing thresholds (e.g., 100K / 128K / 200K tokens) can double rates across the *entire* prompt. | Model p50 and p95 prompt sizes separately. |
| **Agent Loops & Retries** | Tool-calling agents run 3–10+ turns per user task, re-sending growing conversation history. | Multiply per-turn cost by average turns per user task. |

Use **[LLMCosting](https://llmcosting.com/)** to plug in your exact monthly request volume, input/output tokens, and cache hit rate across 11 providers (with free CSV export).

---

## 3. Quick VRAM Sizing Formula (Self-Hosting Open-Weight Models)

Before renting cloud GPUs (H100, A100, L40S, RTX 4090), estimate total GPU memory:

```text
total_vram_gb ≈ model_weights_gb + kv_cache_gb + activation_overhead_gb

model_weights_gb ≈ params_in_billions * bytes_per_param
  - FP16 / BF16: ~2.0 bytes/param
  - FP8 / INT8:  ~1.0 bytes/param
  - INT4 / Q4:   ~0.55–0.65 bytes/param (including quantization metadata)
```

For exact per-model KV-cache sizing across concurrency and context lengths, use the **[LLMCosting VRAM Calculator](https://llmcosting.com/vram-calculator/)**.

---

## 4. API vs. Cloud GPU Break-Even Formula

Dedicated GPUs bill by the hour regardless of whether traffic is peaking or idle:

```text
monthly_gpu_cost = num_gpus * hourly_gpu_rate * 730 * redundancy_factor
effective_tokens_per_month = throughput_tok_per_sec * 2,628,000 * avg_utilization
blended_cost_per_1m_tokens = (monthly_gpu_cost / effective_tokens_per_month) * 1,000,000
```

Compare your projected monthly API bill against hourly GPU rental rates at realistic utilization (`20%–60%`) using the **[Cloud GPU & Break-Even Calculator](https://llmcosting.com/gpu-pricing/)**.

---

## License

MIT
