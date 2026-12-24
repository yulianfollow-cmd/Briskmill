Archived results for version 0.2.0. [Desktop 0.3.0 prefill results](PREFILL.md)

# Briskmill 0.2.0 vs Ollama 0.40.25

Median generation speed in tokens per second. Higher is faster. The final column gives median elapsed seconds for Briskmill / Ollama, including prompt processing. Matches count byte-identical answers between Briskmill and Ollama. See [per-run results and output digests](throughput.csv).

| Device and model | Task | Briskmill | Ollama | Draft off | Matches | Seconds |
|---|---|---:|---:|---:|---:|---:|
| Radeon 760M · 1.5B | writing | 45.2 | 46.8 | 46.6 | 3/3 | 2.889 / 2.830 |
| Radeon 760M · 1.5B | logs | 228.6 | 46.1 | 46.0 | 3/3 | 0.853 / 3.121 |
| Radeon 760M · 1.5B | series | 246.3 | 46.1 | 46.2 | 3/3 | 0.562 / 2.874 |
| Radeon 760M · 1.5B | code | 45.0 | 46.3 | 46.4 | 3/3 | 2.885 / 2.861 |
| 8600G CPU · 1.5B | writing | 55.2 | 54.0 | — | 2/3 | 2.400 / 2.462 |
| 8600G CPU · 1.5B | logs | 139.0 | 54.2 | — | 3/3 | 1.796 / 3.358 |
| 8600G CPU · 1.5B | series | 136.6 | 55.9 | — | 3/3 | 1.042 / 2.392 |
| 8600G CPU · 1.5B | code | 56.4 | 56.6 | — | 3/3 | 2.355 / 2.361 |
| GTX 960 · 1.5B | writing | 31.8 | 54.1 | — | 2/3 | 4.109 / 2.496 |
| GTX 960 · 1.5B | logs | 66.1 | 53.5 | — | 3/3 | 5.578 / 5.099 |
| GTX 960 · 1.5B | series | 78.4 | 55.4 | — | 3/3 | 1.715 / 2.429 |
| GTX 960 · 1.5B | code | 32.7 | 56.5 | — | 3/3 | 3.982 / 2.375 |
| 8600G CPU · 7B | writing | 13.4 | 13.1 | — | 3/3 | 6.331 / 6.566 |
| 8600G CPU · 7B | logs | 15.9 | 13.1 | — | 3/3 | 9.073 / 10.116 |
| Radeon 760M · 7B | writing | 12.1 | 12.6 | — | 2/3 | 6.794 / 6.673 |
| Radeon 760M · 7B | logs | 13.8 | 12.5 | — | 3/3 | 7.100 / 7.962 |

45 of 48 timed pairs produced byte-identical text. This is a consistency check on the listed prompts. It is not a general accuracy assessment.

## What changed

The new engine tries to find a pattern across three recent records and projects changing decimal fields. For repeated language it uses a matching suffix. The loaded model verifies the guesses in a batch at temperature zero. The proposal size can grow to 32 tokens on a fully offloaded GPU. A rejected proposal rolls back the unused cache. No smaller model, extra quantization, layer skipping or prompt rewriting is involved.

The 1.5B Radeon test with drafting disabled used the same Briskmill worker and Vulkan backend. All 12 timed answers matched that control. Counting and repetitive logs are deliberately favorable workloads. On ordinary writing and code the Radeon gains disappeared. The partially offloaded GTX 960 was slower than the CPU for writing and code. Try CPU first on small dedicated GPUs. This single-machine speed test cannot establish equal quality or predict Intel graphics performance.

## Reproduction

Windows x64, Ryzen 5 8600G, 6 CPU threads, 4096 context. Radeon 760M used all 29 layers, GTX 960 used 5 of 29, CPU used zero. GPU tests used Vulkan on both sides. The 7B trials used CPU and Radeon with the same layer settings as the smaller model. Each row has one excluded warm-up then three sequential requests, numbered 1 through 3. Runs used a warm model with prefix caching. Test order, shared RAM, clock speeds and other desktop activity can affect results. Linux has a separate functional smoke test.

- Qwen/Qwen2.5-1.5B-Instruct-GGUF Q4_K_M, 128 tokens, SHA-256 6a1a2eb6d15622bf3c96857206351ba97e1af16c30d7a74ee38970e434e9407e
- bartowski/Qwen2.5-7B-Instruct-GGUF Q4_K_M, 80 tokens, SHA-256 65b8fcd92af6b4fefa935c625d1ac27ea29dcb6ee14589c55a8f115ceaaa1423

Both used greedy decoding and the same GGUF for each size. Briskmill used the native worker with llama.cpp b13688. It divides emitted tokens by the time from the last prompt decode submission through the final decode, including draft verification, rollback, streaming and any pending GPU work. Ollama used raw local /api/generate with stream false, seed 42, num_gpu as above and eval_count × 1e9 / eval_duration. Each engine reports its own decode interval, so timing boundaries differ. Elapsed measurements use the same external clock, worker pipe versus local HTTP. They exclude loading, UI and user input.

Raw prompt template in Python notation

```python
prompt = f'<|im_start|>user\n{i}. {task}<|im_end|>\n<|im_start|>assistant\n'
```

**writing** — Explain how a solar eclipse occurs and why it is rare. Write a detailed explanation.

**logs** — Convert this log to a numbered list. Keep all text in each record unchanged, one record per line: Row 1: Session active, status green. Row 2: Session active, status green. Row 3: Session active, status green. Row 4: Session active, status green. Row 5: Session active, status green. Row 6: Session active, status green. Row 7: Session active, status green. Row 8: Session active, status green. Row 9: Session active, status green. Row 10: Session active, status green. Row 11: Session active, status green. Row 12: Session active, status green. Row 13: Session active, status green. Row 14: Session active, status green. Row 15: Session active, status green. Row 16: Session active, status green. Row 17: Session active, status green. Row 18: Session active, status green. Row 19: Session active, status green. Row 20: Session active, status green. Row 21: Session active, status green. Row 22: Session active, status green. Row 23: Session active, status green. Row 24: Session active, status green. Row 25: Session active, status green. Row 26: Session active, status green. Row 27: Session active, status green.

**series** — List the numbers 1 through 500 in order, with a comma after each number.

**code** — Write a Python function for merging overlapping intervals. Include tests and explain the time complexity.
