# Briskmill
A free local GGUF runner for Windows and Linux x64. Get the [Windows setup](https://github.com/yulianfollow-cmd/Briskmill/releases/latest/download/Briskmill-Setup.exe) or the [Linux archive](https://github.com/yulianfollow-cmd/Briskmill/releases/latest/download/Briskmill-linux-x64.tar.gz).

[Site and walkthrough](https://briskmill.exuberantmorningglory128.chatgpt.site) · [Tokens per second against Ollama](BENCHMARKS.md) · [Raw trials](throughput.csv)

![Briskmill in charcoal](charcoal.jpg)

[See the paper theme](light.jpg) · [Watch the Windows demo](https://github.com/yulianfollow-cmd/Briskmill/releases/download/v0.2.0/Briskmill-demo.mp4) · [Watch the vision test](https://github.com/yulianfollow-cmd/Briskmill/releases/download/v0.2.0/Briskmill-vision-short.mp4)

## Chat or terminal

Version 0.2.0 adds a command line, persistent JSON Lines for agents, and batched verification of changing number sequences. Use **Run settings → Test generation speed** to compare writing or number generation on the current device and CPU. The fastest device can depend on the task. This build uses Vulkan on compatible GPUs, including integrated devices. We tested AMD Radeon 760M and NVIDIA GTX 960 on Windows. Intel graphics have not been tested. Try CPU if your driver does not list a compatible device.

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

## First run

- Windows 10/11 x64 • Run the unsigned setup, review the destination and start Briskmill.exe in the folder it opens. A portable zip is available too. Check the release SHA256SUMS before running.
- Linux x86-64 • Target Ubuntu 24.04 or newer with libgomp1, libvulkan1, xdg-utils and current graphics drivers. Run `tar xzf Briskmill-linux-x64.tar.gz`, then `./Briskmill/start.sh` in a terminal.
- Keep the terminal open. If your browser does not launch, use the local address it prints. Keep the private session URL to yourself. Select Model library and search Hugging Face. Open a repository, check the model card and license, then pick a single-file GGUF. Start with Qwen/Qwen2.5-1.5B-Instruct-GGUF and Q4_K_M. Large downloads need disk space and RAM.
- To import a model, use the path shown in Model library → Local model folder and refresh. New installs use ~/Briskmill/models. An existing Larkspur model folder is reused when no new folder exists. Override this folder with BRISKMILL_MODELS. Use trusted files only. The catalog checks SHA-256 against the Hugging Face repository metadata. Gated models, split weights and nested repository paths require manual setup.
- CPU is the default. Run settings lists Vulkan devices. Try fewer GPU layers if memory is tight. On Windows, only Briskmill's process tree clears VK_ICD_FILENAMES for device discovery. Unload before closing the terminal. Close the tab to clear chats. Remove the version folder to uninstall. Downloaded models stay in the model folder until you remove them.

## Modes

Briskmill text uses our native C++ generation loop over llama.cpp and ggml. It reuses the common prompt prefix and predicts repeated token sequences from the current context. At temperature zero the target model checks a batch of proposals before any proposed text is displayed. A miss rolls back the unused cache entries and shrinks the next proposal. This can help structured edits. It can cost time on unrelated text. Temperature sampling and incompatible cache architectures skip drafting. Raw mode sends the latest input without chat formatting.

Vision & reasoning uses the bundled llama.cpp server on loopback. For images, select a vision model and its matching mmproj, then attach a JPEG or PNG up to 6 MB. Tested with ggml-org/SmolVLM-256M-Instruct-GGUF and its Q8_0 projector. For reasoning text, choose a compatible model such as Qwen3-0.6B, leave the projector empty, and expand Model reasoning when the model returns that field. Increase the reply limit if reasoning consumes the budget.

## Privacy and updates

Inference runs on your computer. The local interface keeps conversations in tab memory. The browser may retain history or cache. Model searches, file listings and downloads contact Hugging Face and its file hosts. External links open their respective sites. No built-in user accounts or analytics. Downloads are separate from the program. Check [Releases](https://github.com/yulianfollow-cmd/Briskmill/releases) for updates. Report bugs without sharing private prompts, credentials or local session links.

Free proprietary application. The original application source is private. Third-party components keep their own licenses. See LICENSE.txt and the included notices. Model licenses apply separately. AI responses can contain errors.
