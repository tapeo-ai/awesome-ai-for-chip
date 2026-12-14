<h1 align="center"><img src="assets/awesome-ai-for-chip-logo.png" width="40" height="40" align="absmiddle" alt="AI for Chip logo"> Awesome AI for Chip</h1>

<p align="center"><strong>中文</strong> · <a href="README.en.md">English</a></p>

![AI for Chip 资源架构：模型、agents 与 harness、设计执行、评测、数据环境及芯片与基础设施协同设计](assets/ai-for-chip-architecture.png)

<!-- intro:start -->

我们会持续把 Awesome AI for Chip 建设成**最全面的 AI for Chip 资讯与资源入口**，持续整理论文、开源项目、数据集、评测、工具产品和技术文章，帮助不同背景的读者**快速建立认知**：了解关键问题与技术路线，找到入门材料和可复现的项目，跟进研究与产业进展。

## 从哪里开始

| 背景 / 需求 | 建议先看 | 后续阅读 |
| --- | --- | --- |
| 刚接触芯片设计，想了解设计流程和常用软件 | [EDA 101](docs/resources/eda/eda-101.mdx)：设计环节、软件界面与主要产物 | 按兴趣选择 [Guide](#guide) 中的路线 |
| 熟悉 LLM，想做 RTL 生成、领域 post-training 或评测 | [LLMs for EDA: A Survey](https://arxiv.org/abs/2501.09655)：任务分类、模型适配、数据与评测 | [AI Model](#ai-model)：VerilogEval → CodeV-R1 |
| 有 RTL / EDA 基础，想开发设计 agent | [The Dawn of Agentic EDA](https://arxiv.org/abs/2512.23189)：agent 架构、工具调用与设计反馈 | [AI EDA](#ai-eda)：OpenROAD 流程 → 接入 coding agent |
| 有电路基础，想做模拟电路设计与自动化 | [JKU Analog Circuit Design](https://iic-jku.github.io/analog-circuit-design/aicd.html)：电路设计、仿真与尺寸优化 | [Analog / Mixed-Signal](#analog--mixed-signal)：ngspice 批量仿真与参数搜索 |
| 有 ML 或体系结构基础，想研究模型与加速器协同设计 | [MIT 6.5940](https://hanlab.mit.edu/courses/2026-fall-65940)：高效模型与硬件部署 | [Chip for AI](#chip-for-ai)：Timeloop / Accelergy → Gemmini |

<!-- intro:end -->

<!-- website-link:start -->

**[在线文档](https://tapeo-ai.github.io/awesome-ai-for-chip/)** · [Guide](#guide)

<!-- website-link:end -->

<sub>更新于 2026 年 12 月 14 日。</sub>

## Latest

<!-- latest:start -->

- **2026-12-11** · [CheckmateRTL](https://arxiv.org/abs/2612.17179) — 将隐藏网表突变用于 testbench 后训练，同时学习激励与功能检查，公开模型、数据及开源工具评测。
- **2026-12-11** · [HAB / Alloy](https://arxiv.org/abs/2612.16421v2) — 先诊断模型的硬件知识，再以经执行验证的原语与运行时契约支持 kernel 生成，比较静态文档与交互查询。
- **2026-12-10** · [Synopsys Sentaurus II](https://news.synopsys.com/2026-12-10-Synopsys-Announces-Next-Generation-TCAD-Platform-to-Advance-Semiconductor-R-D-and-Manufacturing) — 将 TCAD、Ansys 多物理场、代理模型和 Autopilot 工作流接入 Python 平台；已早期开放，首批通用能力计划 2027 年初提供。
- **2026-12-10** · [FlashInfer 0.7.7](https://github.com/flashinfer-ai/flashinfer/releases/tag/v0.7.7) — 将 batch-invariant 模式扩展到 FP8/NVFP4 KV、CUDA Graph、稀疏 MLA 和块缩放 MoE，完善 Blackwell/Rubin 推理路径。
- **2026-12-10** · [MFlashKV](https://github.com/MiniMax-AI/MFlashKV) — 12 月 7 日宣布开放与 MSA2 协同的 SSD KV 读写引擎，支持 CUDA 与 Ascend 950；10 日新增 GPU 直接访问本地 NVMe。
- **2026-12-10** · [OptiLean](https://arxiv.org/abs/2612.16515) — 让 agent 同时提出实现与 Lean 证明，通过固定规格和层次契约验收计算阵列功能及最坏完成时间界。
- **2026-12-09** · [GENIE](https://arxiv.org/abs/2612.15051) — 固定 Coyote v2 shell 接口，连接规格澄清、RTL/HLS 迭代和 Alveo U55C 板上验收。
- **2026-12-08** · [Cognichip × Macnica](https://www.cognichip.ai/news/macnica-signs-exclusive-distribution-agreement-in-japan-with-cognichip-brings-aci-enterprise-to-japan) — ACI Enterprise 开始在日本提供销售、日语技术支持、PoC 和部署选型服务，属于既有产品的区域开放。

<!-- latest:end -->

## 目录

- [Guide](#guide)
- AI Model
  - [Data](docs/resources/ai-model/data.mdx)
  - [Benchmark](docs/resources/ai-model/benchmark.mdx)
  - [Training](docs/resources/ai-model/training.mdx)
  - [Harbor 环境示例](env/examples/fw_c14_overcomplete_banks_v1/README.md)
- EDA
  - [EDA 101](docs/resources/eda/eda-101.mdx)
  - [Open Source](docs/resources/eda/open-source.mdx)
  - [Closed Source](docs/resources/eda/closed-source.mdx)
  - [AI EDA](docs/resources/eda/ai-eda.mdx)
  - [EDA Optimization](docs/resources/eda/optimization.mdx)
- Chip for AI
  - [Hardware-aware ML](docs/resources/chip-for-ai/hardware-aware-ml.mdx)
  - [DSE (Design Space Exploration)](docs/resources/chip-for-ai/dse.mdx)
  - [DSA (Domain-specific Architecture)](docs/resources/chip-for-ai/dsa.mdx)
  - [Kernel Optimization](docs/resources/chip-for-ai/kernel-optimization.mdx)
- [Surveys & Articles](docs/resources/articles.mdx)

## Guide

<!-- guide:start -->

### AI Model

适合熟悉 LLM、想研究 RTL 生成、领域 post-training 或评测的读者。

1. [LLMs for EDA: A Survey](https://arxiv.org/abs/2501.09655) — 介绍了 EDA 任务，模型，数据与评测等。可以快速了解LLM和EDA领域在做的关键方向
2. [VerilogEval](https://github.com/NVlabs/verilog-eval) — 按 README 的 `spec-to-rtl` 流程，了解从spec、Verilog 到仿真结果的评测流程。
3. [CodeV-R1](https://github.com/IPRC-DIP/CodeV-R1) — 从一个具体的 Verilog post-training 项目，了解`sft/` 的训练配置，最后看 `verl/` 的 RL 流程与 testbench reward；对照公开数据，理解推理蒸馏和仿真反馈分别如何进入训练。

如果还不能读简单 RTL，先做 [HDLBits](https://hdlbits.01xz.net/wiki/Main_Page) 的组合逻辑、时序逻辑题，再读 [cocotb First Steps](https://docs.cocotb.org/en/stable/first_steps.html)，用 Python testbench 理解时钟、复位、断言和波形。继续研究时，按问题查 [Data](docs/resources/ai-model/data.mdx)、[Benchmark](docs/resources/ai-model/benchmark.mdx) 和 [Training](docs/resources/ai-model/training.mdx)。

### AI EDA

适合已有 RTL / EDA 基础、准备开发设计 agent 或自动优化流程的读者。

1. [The Dawn of Agentic EDA](https://arxiv.org/abs/2512.23189) — 建议先读第 2 节的 agent 架构，再选第 3 节 RTL / Verification 或第 4 节 Physical Design。
2. [OpenROAD Flow Scripts Tutorial](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html) — 用 Ibex / SKY130 示例了解完整的 RTL-to-GDS 流程。
3. [OpenROAD — Running Claude Code in Docker](https://openroad-flow-scripts.readthedocs.io/en/latest/user/ClaudeCode.html) — 在带有 EDA 工具的容器里接入 coding agent，了解 agent 如何访问工程、执行构建和测试。

做综合优化，接着看 [Yosys Synthesis Starter](https://yosyshq.readthedocs.io/projects/yosys/en/latest/getting_started/example_synth.html)，逐步观察 FIFO 如何从 RTL 变成网表；做验证，接着看 [SymbiYosys Getting Started](https://symbiyosys.readthedocs.io/en/latest/quickstart.html)，学习断言、有界检查、证明与反例。具体项目见 [AI EDA](docs/resources/eda/ai-eda.mdx) 和 [EDA Optimization](docs/resources/eda/optimization.mdx)。

#### Analog / Mixed-Signal

有电路基础、希望搭建模拟电路设计与优化环境的读者，可以直接沿 [JKU Analog Circuit Design](https://iic-jku.github.io/analog-circuit-design/aicd.html) 学习：第 1、2 章准备 Xschem、ngspice 和开放 PDK，第 3 章学习 gm/ID 尺寸设计，再进入第 8 章的 OTA 仿真、PVT 与 Monte Carlo 分析。课程配有电路文件与 Python notebook。

要把仿真接到参数搜索或 agent 中，再读 [ngspice Control Language Tutorial](https://ngspice.sourceforge.io/ngspice-control-language-tutorial.html) 的循环仿真、修改器件参数和数据导出部分。

### Chip for AI

适合有机器学习或计算机体系结构基础、想研究模型与加速器协同设计的读者。

1. [MIT 6.5940 — TinyML and Efficient AI Computing](https://hanlab.mit.edu/courses/2026-fall-65940) — 适合建立 Hardware-aware ML 的基础。
2. [Timeloop / Accelergy v4](https://timeloop.csail.mit.edu/v4) 与[配套练习](https://github.com/Accelergy-Project/timeloop-accelergy-exercises) — 适合学习 DSE，而不必先实现一套 RTL 加速器。

想进一步理解真实加速器的硬件与软件配合，读 [Gemmini Quick Start](https://github.com/ucb-bar/gemmini#quick-start)：从仿真器中的矩阵乘法示例开始，再读 Architecture 中的脉动阵列、Scratchpad、Accumulator 和数据流。后续按兴趣进入 [Hardware-aware ML](docs/resources/chip-for-ai/hardware-aware-ml.mdx)、[DSE](docs/resources/chip-for-ai/dse.mdx)、[DSA](docs/resources/chip-for-ai/dsa.mdx) 或 [Kernel Optimization](docs/resources/chip-for-ai/kernel-optimization.mdx)。

<!-- guide:end -->

## Contributors

感谢每一位参与维护的朋友。欢迎补充新工作、修正链接和描述，或贡献可执行环境。

[![Contributors](https://contrib.rocks/image?repo=tapeo-ai/awesome-ai-for-chip&max=100)](https://github.com/tapeo-ai/awesome-ai-for-chip/graphs/contributors)

<!-- community:start -->

## 交流与联系

欢迎 **Star / 分享 / 提 PR**。可以通过 [Pull requests](https://github.com/tapeo-ai/awesome-ai-for-chip/pulls) 补充工作、修正内容，或通过 [Issues](https://github.com/tapeo-ai/awesome-ai-for-chip/issues) 提出建议。

- 邮箱：[dengjiaji@foxnmail.com](mailto:dengjiaji@foxnmail.com)
- 个人 GitHub：[Dengjiaji](https://github.com/Dengjiaji)
- 微信：`dengjiajicarl`，添加时请备注「机构 + 姓名 + 来意」。

<!-- community:end -->
