---
title: "Latest"
description: "近期 AI for Chip 工作与项目更新，按原始来源的发布日期或修订日期整理，日期以北京时间计。"
---

- **2026-12-18** · [CVDP-Verified](https://arxiv.org/abs/2612.29579) — 审计 CVDP v1.1.0 的评分逻辑，在 749 项可执行任务中发现 61 项可能让错误实现静默通过，公开检查与修补工具。
- **2026-12-18** · [Post-Synthesis Clock-Constraint Repair](https://arxiv.org/abs/2612.30219) — 用修复轨迹和 STA 反馈训练 Qwen3-8B。在 99 份注入缺陷的 SDC 中，84 份通过约束检查，其中 72 份同时满足规格。
- **2026-12-17** · [PyTorch 2.16](https://pytorch.org/blog/pytorch-2-16-release-blog/) — 预编译时调优并打包 Triton kernel，服务进程可直接加载编译产物，AOTInductor 模型新增 CUDA Graph 回放。
- **2026-12-17** · [FlashInfer 0.7.8](https://github.com/flashinfer-ai/flashinfer/releases/tag/v0.7.8) — 在 Rubin 上试验融合 MSA 块打分与 top-k 选择的索引器及 NVFP4 MoE 后端，并扩展 Hopper 的稀疏 MLA 解码。
- **2026-12-17** · [RTLStrategist](https://arxiv.org/abs/2612.28436) — 训练小模型规划 RTL 工作流，按 EDA 反馈在当前流程内修复代码，或重新规划验证步骤与工具预算。
- **2026-12-16** · [AMS-LayoutBench](https://arxiv.org/abs/2612.24915) — 在 18 个 SKY130 网表上分项评估版图规则和连通性。77 份无失配时通过的版图中，39 份在加入失配后仍通过。
- **2026-12-15** · [MFlashKV](https://github.com/MiniMax-AI/MFlashKV) — 在开放独立 CUDA 缓存管理器 PureLRU 后，新增 AMD HIP 与摩尔线程 MUSA 经 RoCEv2 直接发起 NVMe 读写。
- **2026-12-15** · [Yosys 0.72](https://github.com/YosysHQ/yosys/releases/tag/v0.72) — 新增 `prep -formal` 用于形式验证前的设计展开，支持限制 Verilog 循环展开次数与链接 ABC 时的多线程执行。
