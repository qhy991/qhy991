<img src="assets/profile-header.svg" width="100%" alt="Haiyan Qin — 从智能模型到芯片：Agent、GPU Kernel 与硬件系统研究" />

# 你好，我是 Haiyan Qin

**AI 基础设施研究者 · ApxInf 核心开发者 · MiniCPM 全球大使（S2）· 北京航空航天大学博士研究生**

[个人网站](https://qhy991.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=zzmYq9QAAAAJ&hl=en) · [联系我](mailto:haiyanq@buaa.edu.cn)

**简体中文** · [English](README.md)

[中文简历 · PDF](https://qhy991.github.io/cv/zh/CV.pdf) · [English CV · PDF](https://qhy991.github.io/cv/en/CV.pdf)

[![所有公开仓库获得的 Star 总数](assets/total-stars.svg)](https://github.com/qhy991?tab=repositories)

统计我名下所有公开仓库，包括 Fork 与已归档项目，每日更新。

我是 **[ApxInf](https://github.com/infinigence/ApxInf) 核心开发者**。ApxInf 是 Infinigence AI 开源的具身智能边缘推理引擎。

我研究如何让 **AI Agent 生成并优化可执行的系统与硬件**，连接模型、GPU Kernel、编译器与电路设计。目前在北京航空航天大学攻读集成电路方向博士学位（2023 至今）。

- **AI + EDA** — RTL 生成、多模态电路理解与多 Agent 设计。
- **AI 系统** — GPU Kernel 生成与优化、编译器协同优化、可复现评测。
- **端侧推理** — Apple Silicon 与移动端部署：Metal / ANE Kernel、低位权重量化，以及能在手机上直接跑起模型的 App。
- **AI 硬件** — 存内计算、FPGA 部署与电路优化。

> **当前重点：** 把专家的 Kernel 优化方法转化为可执行工作流——即 [EvoInf-EvoEngine](https://github.com/infinigence/EvoInf-EvoEngine)：由 Coding Agent 剖析整个推理引擎，每次只验证一项改动，只有通过独立验证的改动才会被合入。

## 代表成果

- 曾助力 Infinigence AI 获得 [SOL-ExecBench 双榜第一](https://research.nvidia.com/benchmarks/sol-execbench/leaderboard)。
- 参与 GLM-5.3 推理优化，达到 **630 tokens/s**。

**荣誉** · [MiniCPM](https://github.com/OpenBMB/MiniCPM) 全球大使（S2）——面壁智能端侧模型家族的全球大使之一。

## 代表项目

从可运行的工具，到支撑研究的论文与系统资料。

| 项目 | 可以在这里找到什么 |
| :-- | :-- |
| **[ApxInf](https://github.com/infinigence/ApxInf)** | 核心开发者。基于 Rust 的具身智能边缘推理引擎——PI0.5、PI0-FAST、GR00T、SmolVLA、Qwen3-VL 可部署在 Jetson/DriveOS Thor 与 Orin，并具备原生 Apple Silicon 文本推理路径。 |
| **[EvoInf-EvoEngine](https://github.com/infinigence/EvoInf-EvoEngine)** | 让 Coding Agent 为单一「模型 × 设备 × 负载」优化一个最小而完整的推理引擎。论文以 EngineTailor 之名发表（[DAI '26](https://arxiv.org/abs/2611.37129)）。 |
| **[Awesome-Kernel-Workflows](https://github.com/qhy991/Awesome-Kernel-Workflows)** | 将专家级 Kernel 优化方法封装为可运行的 Agent 工作流。 |
| **[Awesome-LLM-Kernel-Agent](https://github.com/qhy991/Awesome-LLM-Kernel-Agent)** | LLM 驱动 Kernel 生成与优化的论文、系统和评测资料。 |
| **[Awesome-LLM-Circuit-Agent](https://github.com/qhy991/Awesome-LLM-Circuit-Agent)** | LLM 驱动 RTL 与模拟电路生成的学术工作。 |
| **[Awesome-MegaKernel](https://github.com/qhy991/Awesome-MegaKernel)** | 整模型 Kernel、常驻运行时与深度融合的 LLM 系统。 |
| **[gpu-infra](https://github.com/qhy991/gpu-infra)** | 面向 Agent 的 Kernel 评测、GPU 调度与实验依据管理。 |

<details>
<summary><b>更多工具与硬件项目</b></summary>

- [**agent-gpu-broker**](https://github.com/qhy991/agent-gpu-broker) — 单机 GPU 队列，支持共享、独占与原子多卡调度。
- [**ROCm-KernelWiki-Q**](https://github.com/qhy991/ROCm-KernelWiki-Q) — 面向 AMD ROCm / CDNA 的 Kernel 优化知识图谱。
- [**Digital-CIM**](https://github.com/qhy991/Digital-CIM) — Verilog 实现的数字存内计算设计。
- [**Scientific-Figure-Design**](https://github.com/qhy991/Scientific-Figure-Design) — 论文级科研配图工具。

</details>

## 端侧与 Apple Silicon

让模型跑在它真正部署的那台设备上——Metal / ANE Kernel、低位权重，以及端侧 App。

| 项目 | 可以在这里找到什么 |
| :-- | :-- |
| **[MetalInfer](https://github.com/qhy991/metalinfer)** | 面向 Apple Silicon GPU（Metal）与 ANE 的高性能推理算子库——FlashInfer/CUTLASS 式的独立 Kernel，带正确性门与成对的 GPU 时间戳凭证。 |
| **[Apxel](https://github.com/qhy991/apxel-ios)** | 基于 [ApxInf Metal](https://github.com/qhy991/apxinf-metal) 的 iPhone 助手：对话、语音、转写与文本分类，离线运行在自己的手机上。 |
| **[apxinf-metal](https://github.com/qhy991/apxinf-metal)** | 承载 Metal 后端的 ApxInf 分支——Apxel 与 MetalInfer 所依赖的端侧运行时。 |
| **[vllm-metal](https://github.com/qhy991/vllm-metal)** | 面向 Apple Silicon 的 vLLM 社区硬件插件。 |
| **[Awesome-On-Device-Inference](https://github.com/qhy991/Awesome-On-Device-Inference)** | 端侧与移动端 LLM 推理的论文、引擎与硬件刻画——GPU+NPU 异构协同、存储墙与低位 Kernel。 |

## 代表研究

**[EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129)** · DAI 2026 · [代码](https://github.com/infinigence/EvoInf-EvoEngine)<br>
为每个「模型 × 设备 × 负载」目标构建最小而完整的推理引擎，再由 Manager 与 Worker Agent 在独立验收门后优化它。在 Jetson AGX Orin 上，严格 BF16 的 PI0.5 产品把端到端动作时延相比 PhyAI 降低 43.0%（190.3 vs 333.9 ms）。

**[CircuitWeave](https://arxiv.org/abs/2607.23523)** · arXiv 预印本，2026<br>
面向可执行多模态 RTL 生成的拓扑—行为对齐，将电路图与自然语言规格连接起来。

**[ReasoningV](https://arxiv.org/abs/2504.14560)** · ICAIS 2025 · [代码](https://github.com/BUAA-CLab/ReasoningV)<br>
通过自适应混合推理提升 Verilog 代码生成效率。

**[CircuitMind](https://arxiv.org/abs/2504.14625)** · arXiv 预印本，2025 · [代码](https://github.com/BUAA-CLab/CircuitMind)<br>
探索多 Agent 协作与群体智能在电路生成中的应用。

<details>
<summary><b>更多论文 · DAC、存内计算与 FPGA</b></summary>

| 年份 | 会议 / 期刊 | 论文 | 链接 |
| :-- | :-- | :-- | :-- |
| 2026 | IEEE NVMSA 2026 | 面向多核存内计算系统的硬件感知神经网络部署：编译器视角 | [会议日程](https://nvmsa2026.github.io/) |
| 2025 | **DAC 2025** | 面向电路设计的多 Agent 良率分析 | [DBLP](https://researchr.org/publication/QinKZKX25) |
| 2025 | **DAC 2025** | 精度感知的贝叶斯良率优化 | [北航学术门户](https://research.buaa.edu.cn/zh/publications/accuracy-is-not-always-we-need-precision-aware-bayesian-yield-opt/) |
| 2025 | **DAC 2025** | 基于 Crossbar 的多核 CIM 系统权重映射与资源调度 | [DAC 官方日程](https://62dac.conference-program.com/presentation/?id=RESEARCH1718&sess=sess133) |
| 2025 | Integrated Circuits and Systems | 基于高阻 SOT 器件的存内计算宏，面向边缘 AI 推理 | [DOI](https://doi.org/10.23919/ICS.2025.3567939) |
| 2023 | IEEE AICAS 2023 | 面向嵌入式 FPGA 部署的微小神经网络搜索 | [IEEE Xplore](https://ieeexplore.ieee.org/document/10168571/) · [DBLP](https://researchr.org/publication/QinZBK23) |

</details>

[完整论文列表](https://qhy991.github.io/publications.html) · [Google Scholar](https://scholar.google.com/citations?user=zzmYq9QAAAAJ&hl=en)

## 常用技术

**Kernel 与系统** · `CUDA` `Triton` `C++` `Rust` `Python` `ROCm` `Linux`<br>
**模型与编译** · `PyTorch` `SGLang` `llama.cpp` `TVM`<br>
**端侧推理** · `Metal` `MSL` `MLX` `ANE` `Swift`<br>
**硬件设计** · `Verilog` `FPGA` `Computing-in-Memory`

---

欢迎交流 **Kernel 优化、AI 系统、端侧推理与智能硬件设计**。<br>
[haiyanq@buaa.edu.cn](mailto:haiyanq@buaa.edu.cn) · [研究笔记](https://qhy991.github.io/blog.html)
