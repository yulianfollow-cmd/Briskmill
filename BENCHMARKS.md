# One-machine test • Larkspur 0.1.0 and Ollama 0.40.25

Median elapsed seconds per 128-token request. Lower is faster. Larkspur first, Ollama second.

| Windows device | Counting | Format logs | Explain an eclipse |
|---|---:|---:|---:|
| Ryzen 5 8600G CPU | 2.365 / 2.427 | 1.759 / 3.195 | 2.375 / 2.388 |
| Radeon 760M Vulkan, 29 layers | 2.629 / 3.009 | 1.011 / 3.208 | 2.655 / 3.019 |
| GTX 960 Vulkan, 5 layers | 2.373 / 2.323 | 3.828 / 5.032 | 2.427 / 2.334 |

The log records are repetitive and favor suffix drafting. Ollama was faster on two GTX workloads. These results apply to one small quantized model on this system. They cannot establish performance for other models or equivalent quality. Outputs matched exactly in 31 of 33 measured pairs. Two prose completions differed. All timed pairs produced 128 tokens.

## Method

Qwen/Qwen2.5-1.5B-Instruct-GGUF, qwen2.5-1.5b-instruct-q4_k_m.gguf, SHA-256 6a1a2eb6d15622bf3c96857206351ba97e1af16c30d7a74ee38970e434e9407e. Context 4096, temperature 0, 6 threads. Native Larkspur engine (llama.cpp b13688 libraries) with prefix reuse and verified drafting on versus Ollama imported from that file with raw=true, stream=false, seed=42 and num_predict=128. Timings cover prefill and generation, comparing the native worker pipe with Ollama's loopback API, excluding the UI. The measurements include different transport overheads. Vulkan enabled for GPU runs, OLLAMA_IGPU_ENABLE=1 for Radeon. One initial request (index 0) excluded per task, then 5 CPU or 3 GPU requests in order. Sequential blocks, no randomization. Small differences can be noise. See trials.csv for individual times. Vulkan1 is Radeon, Vulkan0 is GTX.

Exact prompt construction in Python notation:

```python
tasks = [
    'List the numbers 1 through 500 in order, with a comma after each number.',
    'Convert this log to a numbered list. Keep all text in each record unchanged, one record per line: ' + ' '.join(f'Row {k}: Session active, status green.' for k in range(1,28)),
    'Explain how a solar eclipse occurs and why it is rare. Write a detailed explanation.'
]
prompt = f'<|im_start|>user\n{i}. {task}<|im_end|>\n<|im_start|>assistant\n'
```

These are speed probes. Counting and repetitive formatting do not measure general intelligence. The additional 7B measurements below used the same CPU. Linux performance and long contexts remain untested.

## Additional 7B test

Qwen2.5-7B-Instruct-Q4_K_M.gguf from bartowski, SHA-256 65b8fcd92af6b4fefa935c625d1ac27ea29dcb6ee14589c55a8f115ceaaa1423. Same CPU settings and prompts, 80 output tokens and three timed runs per task after one excluded initial request. Log formatting took 10.001 s in Larkspur and 10.000 s in Ollama. Prose took 6.295 s and 6.169 s respectively. All six measured pairs matched exactly. See [individual results](seven-trials.csv).
