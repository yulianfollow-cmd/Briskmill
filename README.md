# Larkspur
A free local GGUF runner for Windows and Linux x64. Get the [Windows setup](https://github.com/yulianfollow-cmd/Larkspur/releases/latest/download/Larkspur-Setup.exe) or the [Linux archive](https://github.com/yulianfollow-cmd/Larkspur/releases/latest/download/Larkspur-linux-x64.tar.gz).

[Website and demo](https://larkspur-run.exuberantmorningglory128.chatgpt.site) · [1080p walkthrough](https://github.com/yulianfollow-cmd/Larkspur/releases/download/v0.1.1/Larkspur-demo.mp4) · [Vision short](https://github.com/yulianfollow-cmd/Larkspur/releases/download/v0.1.1/Larkspur-vision-short.mp4) · [Benchmark results](BENCHMARKS.md)

![New chat in charcoal](charcoal.jpg)

<details><summary>Warm light theme</summary>

![New chat in warm light](light.jpg)

</details>

## What's new in 0.1.1

Choose charcoal or warm light from the sidebar. The message box is closer to the start of a new chat, and the reading column stays narrow on large screens. Native chat folds completed model reasoning tags. The engine is the same build used in the [0.1.0 comparison](BENCHMARKS.md). The 7B follow-up was essentially tied on log formatting and favored Ollama on prose.

## First run

- Windows 10/11 x64 • Run the unsigned setup, review the destination and start Larkspur.exe in the folder it opens. A portable zip is available too. Check the release SHA256SUMS before running.
- Linux x86-64 • Target Ubuntu 24.04 or newer with libgomp1, libvulkan1, xdg-utils and current graphics drivers. Run `tar xzf Larkspur-linux-x64.tar.gz`, then `./Larkspur/start.sh` in a terminal.
- Keep the terminal open. If your browser does not launch, use the local address it prints. Keep the private session URL to yourself. Select Model library and search Hugging Face. Open a repository, check the model card and license, then pick a single-file GGUF. Start with Qwen/Qwen2.5-1.5B-Instruct-GGUF and Q4_K_M. Large downloads need disk space and RAM.
- To import a model, copy the file into ~/Larkspur/models and refresh. Override this folder with LARKSPUR_MODELS. Use trusted files only. The catalog checks SHA-256 against the Hugging Face repository metadata. Gated models, split weights and nested repository paths require manual setup.
- CPU is the default. Run settings lists Vulkan devices. Try fewer GPU layers if memory is tight. On Windows, only Larkspur's process tree clears VK_ICD_FILENAMES for device discovery. Unload before closing the terminal. Close the tab to clear chats. Remove the version folder to uninstall. Downloaded models stay in the model folder until you remove them.

## Three modes

Larkspur text uses our native C++ generation loop over llama.cpp and ggml. It reuses the common prompt prefix and predicts repeated token sequences from the current context. At temperature zero the target model checks a batch of proposals before any proposed text is displayed. A miss rolls back the unused cache entries and shrinks the next proposal. This can help structured edits. It can cost time on unrelated text. Temperature sampling and incompatible cache architectures skip drafting. Raw mode sends the latest input without chat formatting.

Vision & reasoning uses the bundled llama.cpp server on loopback. For images, select a vision model and its matching mmproj, then attach a JPEG or PNG up to 6 MB. Tested with ggml-org/SmolVLM-256M-Instruct-GGUF and its Q8_0 projector. For reasoning text, choose a compatible model such as Qwen3-0.6B, leave the projector empty, and expand Model reasoning when the model returns that field. Increase the reply limit if reasoning consumes the budget.

## Privacy and updates

Inference runs on your computer. The local interface keeps conversations in tab memory. The browser may retain history or cache. Model searches, file listings and downloads contact Hugging Face and its file hosts. External links open their respective sites. No built-in user accounts or analytics. Downloads are separate from the program. Check [Releases](https://github.com/yulianfollow-cmd/Larkspur/releases) for updates. Report bugs without sharing private prompts, credentials or local session links.

Free proprietary application. The original application source is private. Third-party components keep their own licenses. See LICENSE.txt and the included notices. Model licenses apply separately. AI responses can contain errors.

## Demo credits

Windows screen capture with scripted prompts and live responses. Audio includes Scott Joplin's [Maple Leaf Rag](https://commons.wikimedia.org/wiki/File:Maple_Leaf_Rag_-_played_by_Scott_Joplin_1916_sample.ogg) from a 1916 piano roll rendered by Major Bloodnok, and [IBM M2 keyboard sounds](https://commons.wikimedia.org/wiki/File:IBM_M2_sound.ogg).
