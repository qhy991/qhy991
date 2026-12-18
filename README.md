<img src="assets/profile-header.svg" width="100%" alt="Haiyan Qin — From intelligent models to silicon: agents, GPU kernels, and hardware" />

# Hi, I'm Haiyan Qin

**AI Infrastructure Researcher · ApxInf Core Developer · MiniCPM Ambassador (Season 2) · Ph.D. Student, Beihang University**

[Website](https://qhy991.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=zzmYq9QAAAAJ&hl=en) · [Get in touch](mailto:haiyanq@buaa.edu.cn)

**English** · [简体中文](README.zh-CN.md)

[English CV · PDF](https://qhy991.github.io/cv/en/CV.pdf) · [中文简历 · PDF](https://qhy991.github.io/cv/zh/CV.pdf)

[![Total stars across my public repositories](assets/total-stars.svg)](https://github.com/qhy991?tab=repositories)

Stars across my public repositories, including forks and archived projects. Refreshed daily.

I am a **core developer of [ApxInf](https://github.com/infinigence/ApxInf)**, Infinigence AI's open-source inference engine for embodied edge AI.

I build **AI agents that generate and optimize executable systems and hardware**, connecting models, GPU kernels, compilers, and circuit design. I'm pursuing a Ph.D. in Integrated Circuit Engineering at Beihang University (2023–present).

- **AI + EDA** — RTL generation, multimodal circuit understanding, and multi-agent design.
- **AI systems** — GPU kernel generation and optimization, compiler co-design, and reproducible evaluation.
- **On-device inference** — Apple silicon and mobile deployment: Metal and ANE kernels, low-bit weights, and apps that run a model on a phone.
- **AI hardware** — Computing-in-memory, FPGA deployment, and circuit optimization.

> **Currently:** Turning expert kernel-optimization methods into executable workflows — now as [EvoInf-EvoEngine](https://github.com/infinigence/EvoInf-EvoEngine), where coding agents profile a whole engine, test one change at a time, and ship only what an independent verifier accepts.

## Selected achievements

- Helped Infinigence AI achieve first place on two [SOL-ExecBench leaderboards](https://research.nvidia.com/benchmarks/sol-execbench/leaderboard).
- Contributed to GLM-5.3 inference optimization, reaching **630 tokens/s**.

**Recognition** · [MiniCPM](https://github.com/OpenBMB/MiniCPM) Ambassador (Season 2) — a global ambassador for ModelBest's on-device model family.

## Selected projects

Tools to build with, and research collections to build on.

| Project | What you'll find |
| :-- | :-- |
| **[ApxInf](https://github.com/infinigence/ApxInf)** | Core developer. A Rust inference engine for embodied edge AI — PI0.5, PI0-FAST, GR00T, SmolVLA and Qwen3-VL on Jetson/DriveOS Thor and Orin, plus a native Apple silicon text path. |
| **[EvoInf-EvoEngine](https://github.com/infinigence/EvoInf-EvoEngine)** | Coding agents optimize a minimal-but-complete inference engine for one model, device and workload. Published as EngineTailor ([DAI '26](https://arxiv.org/abs/2611.37129)). |
| **[Awesome-Kernel-Workflows](https://github.com/qhy991/Awesome-Kernel-Workflows)** | Expert kernel-optimization methods packaged as runnable agent workflows. |
| **[Awesome-LLM-Kernel-Agent](https://github.com/qhy991/Awesome-LLM-Kernel-Agent)** | Papers, systems, and evaluation resources for LLM-driven kernel generation and optimization. |
| **[Awesome-LLM-Circuit-Agent](https://github.com/qhy991/Awesome-LLM-Circuit-Agent)** | Research on LLM-based RTL and analog circuit generation. |
| **[Awesome-MegaKernel](https://github.com/qhy991/Awesome-MegaKernel)** | Whole-model kernels, persistent runtimes, and deeply fused LLM systems. |
| **[gpu-infra](https://github.com/qhy991/gpu-infra)** | Kernel evaluation, GPU scheduling, and experiment evidence for agent workflows. |

<details>
<summary><b>More tools &amp; hardware projects</b></summary>

- [**agent-gpu-broker**](https://github.com/qhy991/agent-gpu-broker) — Single-host GPU queues with shared, exclusive, and atomic multi-GPU scheduling.
- [**ROCm-KernelWiki-Q**](https://github.com/qhy991/ROCm-KernelWiki-Q) — Kernel-optimization knowledge graph for AMD ROCm / CDNA.
- [**Digital-CIM**](https://github.com/qhy991/Digital-CIM) — Digital computing-in-memory design in Verilog.
- [**Scientific-Figure-Design**](https://github.com/qhy991/Scientific-Figure-Design) — Tools for publication-quality scientific figures.

</details>

## On-device & Apple Silicon

Running a model on the device it ships in — Metal and ANE kernels, low-bit weights, and apps.

| Project | What you'll find |
| :-- | :-- |
| **[MetalInfer](https://github.com/qhy991/metalinfer)** | High-performance inference kernels for Apple silicon GPU (Metal) and ANE — FlashInfer/CUTLASS-style standalone kernels with correctness gates and paired GPU-timestamp receipts. |
| **[Apxel](https://github.com/qhy991/apxel-ios)** | An iPhone assistant built on [ApxInf Metal](https://github.com/qhy991/apxinf-metal): chat, speech, transcription and text classification, running offline on your own phone. |
| **[apxinf-metal](https://github.com/qhy991/apxinf-metal)** | The ApxInf fork carrying the Metal backend — the on-device runtime Apxel and MetalInfer build on. |
| **[vllm-metal](https://github.com/qhy991/vllm-metal)** | Community-maintained hardware plugin for vLLM on Apple silicon. |
| **[Awesome-On-Device-Inference](https://github.com/qhy991/Awesome-On-Device-Inference)** | Papers, engines and hardware characterization for on-device and mobile LLM inference — GPU+NPU co-execution, the memory wall, low-bit kernels. |

## Selected research

**[EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129)** · DAI 2026 · [Code](https://github.com/infinigence/EvoInf-EvoEngine)<br>
Each model-device-workload target gets a minimal but complete engine, and manager and worker agents optimize it behind an independent acceptance gate. On Jetson AGX Orin, the strict-BF16 PI0.5 product cut end-to-end action latency 43.0% versus PhyAI (190.3 vs 333.9 ms).

**[CircuitWeave](https://arxiv.org/abs/2607.23523)** · arXiv preprint, 2026<br>
Topology-behavior alignment for executable multimodal RTL generation, connecting schematics with natural-language specifications.

**[ReasoningV](https://arxiv.org/abs/2504.14560)** · ICAIS 2025 · [Code](https://github.com/BUAA-CLab/ReasoningV)<br>
Efficient Verilog code generation with an adaptive hybrid reasoning model.

**[CircuitMind](https://arxiv.org/abs/2504.14625)** · arXiv preprint, 2025 · [Code](https://github.com/BUAA-CLab/CircuitMind)<br>
Multi-agent collaboration and collective intelligence for circuit generation.

<details>
<summary><b>More publications · DAC, computing-in-memory &amp; FPGA</b></summary>

| Year | Venue | Paper | Links |
| :-- | :-- | :-- | :-- |
| 2026 | IEEE NVMSA 2026 | Hardware-Aware Neural Network Deployment on Multi-Core In-Memory Computing Systems: A Compiler Perspective | [Conference program](https://nvmsa2026.github.io/) |
| 2025 | **DAC 2025** | Multi-Agent Yield Analysis for Circuit Design | [DBLP](https://researchr.org/publication/QinKZKX25) |
| 2025 | **DAC 2025** | Accuracy Is Not Always We Need: Precision-Aware Bayesian Yield Optimization | [Beihang](https://research.buaa.edu.cn/zh/publications/accuracy-is-not-always-we-need-precision-aware-bayesian-yield-opt/) |
| 2025 | **DAC 2025** | Efficient Weight Mapping and Resource Scheduling on Crossbar-based Multi-core CIM Systems | [DAC program](https://62dac.conference-program.com/presentation/?id=RESEARCH1718&sess=sess133) |
| 2025 | Integrated Circuits and Systems | A High-Resistance SOT Device Based Computing-in-Memory Macro for AI Edge Inference | [DOI](https://doi.org/10.23919/ICS.2025.3567939) |
| 2023 | IEEE AICAS 2023 | Searching Tiny Neural Networks for Deployment on Embedded FPGA | [IEEE Xplore](https://ieeexplore.ieee.org/document/10168571/) · [DBLP](https://researchr.org/publication/QinZBK23) |

</details>

[Full publication list](https://qhy991.github.io/publications.html) · [Google Scholar](https://scholar.google.com/citations?user=zzmYq9QAAAAJ&hl=en)

## Working stack

**Kernels & systems** · `CUDA` `Triton` `C++` `Rust` `Python` `ROCm` `Linux`<br>
**Models & compilers** · `PyTorch` `SGLang` `llama.cpp` `TVM`<br>
**On-device** · `Metal` `MSL` `MLX` `ANE` `Swift`<br>
**Hardware** · `Verilog` `FPGA` `Computing-in-Memory`

---

Open to research collaborations across **kernel optimization, AI systems, on-device inference, and hardware design**.<br>
[haiyanq@buaa.edu.cn](mailto:haiyanq@buaa.edu.cn) · [Research notes](https://qhy991.github.io/blog.html)
