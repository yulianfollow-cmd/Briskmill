# Switching between two long prompts

Briskmill 0.3.0 • Windows • Ryzen 5 8600G • integrated Radeon 760M

This measures switching between two previously visited documents. In a single conversation the existing engine already reuses its current prefix. New documents still need a full prefill.

| Device | Cache | Prefill ms ↓ | Decode tok/s ↑ | Total s ↓ |
|---|---|---:|---:|---:|
| 760M | Active only | 943 | 47.1 | 1.960 |
| 760M | Resident | 54 | 45.7 | 1.105 |
| 760M | RAM | 58 | 46.6 | 1.091 |
| 760M | Stock llama-server | 50 | 41.9 | 1.205 |
| CPU | Active only | 2546 | 51.8 | 3.473 |
| CPU | Resident | 92 | 52.7 | 1.003 |
| CPU | RAM | 113 | 47.4 | 1.130 |
| CPU | Stock llama-server | 96 | 47.3 | 1.112 |

Stock llama-server also has a prompt cache. It achieved the fastest Radeon prefill here. The large improvement is relative to Briskmill keeping only one active prefix. Resident retains an alternate branch by sharing ownership of unused KV cells on the selected backend. No additional context allocation is requested. It evicts the branch if the reply would crowd it out. RAM snapshots are bounded by a byte budget, with temporary memory needed during swaps. Standard dense models only. Both alternatives are opt-in. Flash Attention was enabled in every run.

## How to interpret the numbers

One excluded pair of warm-ups, then six alternating requests per row. Each prompt contained 899 or 900 tokens. Active only reused three tokens. Returning to an earlier document with the additional caches required about 19 new prompt tokens. Each request generated 48 tokens. Medians use separate intervals. Briskmill times prefill from prefix lookup through synchronized prompt evaluation. First-token timing excludes model load, chat templating and tokenization. Stock uses the timings reported by the completion endpoint. The last column uses a common external clock and includes input processing and generation via a native pipe for Briskmill and local HTTP for stock. Different transports, cache policies and repeated trials on the same PC limit comparisons.

Qwen2.5-1.5B-Instruct Q4_K_M, 6 threads, 4096 context, f16 KV, 512 batch and microbatch, temperature zero. Briskmill uses the same llama.cpp b13688 libraries as the stock server. Stock used a single slot with cache_prompt enabled, default RAM cache and no additional draft model. The AMD runs used Vulkan1 and 99 requested offload layers. CPU used zero. See [native measurements](prefix.csv), [stock CPU](stockCPU.csv) and [stock Radeon](stockVulkan1.csv).

## Output checks

Against stock, RAM matched 6/6 generated texts on each device. Resident matched 3/6 on Radeon and 1/6 on CPU. Outputs can vary with batch shape and numerical rounding. These tests do not establish quality equivalence. In a separate one-word recall probe, the small model often returned the project name instead of the requested label even with caching off. All three Briskmill modes agreed on each trial for a given device. Only 3 of 6 timed prompts per device and mode were answered correctly. Prefer a stronger instruction model for project work and always review results.

## Exact prompt generator

```python
def prompt(i):
    tag = "Alpine" if i % 2 == 0 else "Coastal"
    return (f"<|im_start|>user\n{tag} field notes\n"
        + "".join(f"Plot {j}: {tag} sensor measured {11+j%8} degrees. The research team checked the instrument.\n" for j in range(44))
        + f"Query {i}: Summarize the observations and explain possible patterns in detail.<|im_end|>\n<|im_start|>assistant\n")
```

Use i from 0 to 7. Exclude 0 and 1. Earlier Ollama measurements in BENCHMARKS.md belong to 0.2.0.
