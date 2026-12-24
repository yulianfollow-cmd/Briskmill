# Briskmill
A free local GGUF runner for Windows and Linux x64. Get the [Windows setup](https://github.com/yulianfollow-cmd/Briskmill/releases/latest/download/Briskmill-Setup.exe) or the [Linux archive](https://github.com/yulianfollow-cmd/Briskmill/releases/latest/download/Briskmill-linux-x64.tar.gz).

[Website](https://briskmill.exuberantmorningglory128.chatgpt.site) · [Prefill and decode results](PREFILL.md) · [Release notes](https://github.com/yulianfollow-cmd/Briskmill/releases/latest)

![Briskmill Studio](desktop.png)

[Engine settings](engine.png) · [Paper theme](paper.png)

## Desktop Studio 0.3.0

On Windows, run the unsigned setup or extract the full ZIP. Double-click **Briskmill Studio.exe**. Keep the studio and runtime folders beside it. Briskmill.exe remains the command-line program. On Ubuntu 24.04 x64 with X11 or XWayland, extract the archive and run **./Briskmill/start.sh**. Install libfontconfig1, libx11-6, libice6, libsm6, libxext6, libgomp1 and libvulkan1 if missing. Studio is an Avalonia desktop application. It communicates with the local runner through process pipes. Vision and reasoning run a separate loopback-only llama.cpp service.

Open Model library to find a trusted GGUF on Hugging Face or open the model folder and copy an existing model there. Refresh and choose Use model. The weight precision is part of your chosen GGUF. A Q4_K_M file is a useful starting point for small systems. Read the model license.

## Engine settings

- For Intel HD or UHD, start with the low-memory profile. It requests six layers, a 2048-token context, 128 prompt batch, 64 microbatch, draft width six and f16 caches. Use Compare CPU / GPU before saving. This profile is experimental. We exercised those settings on AMD and NVIDIA, with no Intel machine available. Older Intel drivers may expose no usable Vulkan device. CPU is always available on supported processors. Leave CPU retry on if the selected GPU fails to load.
- Max context is bounded by trained context, package limits and available memory. Separate decode and prefill threads, batch and microbatch, GPU layers, Flash Attention, KV placement and precision can be changed. The initial f16 KV cache preserves precision. q8_0 is optional and can change outputs. A quantized value cache forces Flash Attention. No 4-bit KV option ships because it failed a simple correctness check.
- Set Alternate prompts to RAM or resident to try alternating long documents. See [measurements and limitations](PREFILL.md). Active-prefix reuse remains on. Unload clears the worker.
- Temperature zero enables optional verified drafting. Above zero use top K, top P, min P and seed. Raw completions remain available in the terminal. Compatibility mode supports its own subset of settings.

## Agent workspace

Open a trusted project folder. In the composer choose **Plan** for read-only work or **Build** for proposed changes. Each task can take eight steps. A local instruction model emits constrained JSON for list, search, read, write, test and done. Give a precise task with filenames. Choose a capable model and raise the reply limit for whole-file edits. Each task starts with its current instruction. Tools are scoped to the selected folder and reject traversal, linked paths and common private filenames. These filters cannot identify every secret. Only select a folder you are comfortable sharing with the local model.

Build shows current and proposed file contents before replacement. Check the entire proposed file. Test choices are Python unittest discovery, Go tests and dotnet test without restore. Each execution requires approval and has a one-minute timeout. Approved tests run with your normal user permissions and may access the network or files outside the workspace. There is no command sandbox. Decline untrusted tests. Keep backups. The app does not automatically commit, upload, or roll back completed edits.

## Windows terminal

From the installation directory, substitute a real GGUF path. On Linux replace `Briskmill.exe` with `./start.sh`. In PowerShell prefix the executable with `.\`.

```bat
Briskmill.exe devices
Briskmill.exe list
Briskmill.exe run --model "D:\models\model.gguf" --prompt "Explain lunar eclipses." --json
Briskmill.exe bench --model "D:\models\model.gguf" --device CPU,Vulkan0 --limit 64
Briskmill.exe pipe --model "D:\models\model.gguf" --device CPU
```

Choose device IDs from `devices` on your machine. For a single run you can pipe UTF-8 text to stdin. Use `--draft=false` for a baseline, `--raw` for unformatted text or `--compat` for supported reasoning models. To analyze a picture use `run --image photo.png --projector mmproj.gguf` with a compatible vision model in the same directory as its projector. Use `run --help` for all options.

**Agent protocol** keeps one local worker loaded. With `pipe`, write one JSON object per line and read one response before sending the next. Close stdin to unload. Prompts are independent unless you supply previous turns in the alternating messages array. Native responses include text, elapsed_seconds and, for nonempty generations, tokens and tokens_per_second. Compatibility mode may include reasoning. Check for an error field before consuming text. Treat model text as untrusted data.

```json
{"prompt":"Name three moons of Jupiter.","limit":50}
{"messages":["What is 2+2?","4","Double that."],"limit":20}
```

`bench` runs a warm-up and three measured repetitions of the same prompt per requested device. Use `--prompt` to test your own workload. It recommends the fastest device whose text matched the first measured output across all repeats. Inspect the individual timings when outputs differ.

### Advanced command line

```bat
Briskmill.exe run --model model.gguf --device CPU --context 4096 --batch 512 --micro 128 --prefill-threads 4 --kv-key f16 --kv-value f16 --flash auto --json --prompt "Describe a watermill"
Briskmill.exe pipe --model model.gguf --cache ram --cache-mb 128
```

Use --cache resident for the experimental spare-KV branch. In JSON output prefill_seconds includes cache handling and first_token_seconds excludes model loading. Desktop settings persist per user. CLI flags are independent.

## Modes

Briskmill text uses our native C++ generation loop over llama.cpp and ggml. It reuses the common prompt prefix and predicts repeated token sequences from the current context. At temperature zero the target model checks a batch of proposals before any proposed text is displayed. A miss rolls back the unused cache entries and shrinks the next proposal. This can help structured edits. It can cost time on unrelated text. Temperature sampling and incompatible cache architectures skip drafting. Raw mode sends the latest input without chat formatting.

Vision & reasoning uses the bundled llama.cpp server on loopback. For images, select a vision model and its matching mmproj, then attach a JPEG or PNG up to 6 MB. Tested with ggml-org/SmolVLM-256M-Instruct-GGUF and its Q8_0 projector. For reasoning text, choose a compatible model such as Qwen3-0.6B, leave the projector empty, and expand Model reasoning when the model returns that field. Increase the reply limit if reasoning consumes the budget.

## Privacy and updates

Inference runs on your computer. Desktop chats and tool traces are held in memory. Settings persist in the local application data folder. Clear chats or close Studio to clear chats. Model searches, file listings and downloads contact Hugging Face and its file hosts. External links open their respective sites. No built-in user accounts or analytics. Downloads are separate from the program. Check [Releases](https://github.com/yulianfollow-cmd/Briskmill/releases) for updates. Report bugs without sharing private prompts, credentials or private project files.

Free proprietary application. The original application source is private. Third-party components keep their own licenses. See LICENSE.txt and the included notices. Model licenses apply separately. AI responses can contain errors.
