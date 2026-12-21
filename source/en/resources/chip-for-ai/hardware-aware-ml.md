---
title: "Hardware-aware ML"
description: "Model precision, attention mechanisms, and algorithms designed around hardware constraints."
---

## Models and Algorithms

- [Analog LLM Survival](https://github.com/AntonioFariaIPCA/analog-llm-survival) (2026-12-05, backfill) — Studies retraining-free AIMC inference across seven 0.8B–9B models and 1,509 simulated chips spanning five memory technologies, measuring read-noise thresholds and quantization tolerance with released configurations and GSM8K evaluation code. [Paper](https://arxiv.org/abs/2612.13774)
- [BitNet / bitnet.cpp](https://github.com/microsoft/BitNet) — Incorporates low-bit representations such as ternary weights into model training and provides CPU/GPU inference kernels, connecting model precision choices with execution hardware. [System Paper](https://arxiv.org/abs/2502.11880)
- [FlashAttention](https://github.com/Dao-AILab/flash-attention) — Designs exact attention around GPU memory hierarchies and data movement, illustrating joint optimization of algorithms, kernels, and hardware.
- [Insights into DeepSeek-V3](https://arxiv.org/abs/2505.09343) (2025) — Examines how MLA, MoE, FP8, and network topology shape large-model training and inference requirements for compute, memory, and communication hardware.
- [MFlashKV](https://github.com/MiniMax-AI/MFlashKV) (2026) — Co-designs MSA2 block selection two layers ahead with asynchronous SSD prefetch, supporting CUDA, Ascend and local NVMe. Added the standalone PureLRU CUDA cache manager on December 14 and GPU-initiated NVMe I/O over RoCEv2 for AMD HIP and Moore Threads MUSA on December 15. [Release announcement](https://www.minimax.io/blog/mflashkv-open)
- [NADPE](https://arxiv.org/abs/2612.26952) (2026) — Emulates MMA accumulation bit by bit in vLLM to isolate inference differences between native Hopper and Blackwell execution with the same model and MX quantization. [Code](https://github.com/IDSLab-SKKU/NADPE)
- [Native Sparse Attention](https://arxiv.org/abs/2502.11089) (2025) — Co-designs trainable sparse attention with hardware arithmetic intensity and access patterns, combining token compression, selection, and local windows.
- [TAME](https://arxiv.org/abs/2612.18973) (2026) — Fits scale and bias corrections for approximate GEMMs using a small calibration set and regularized closed-form regression, compensating integer approximate-multiplier errors without updating model weights while evaluating transformer accuracy and systolic-array costs.
- [Ternix](https://arxiv.org/abs/2611.36480) (2026) — Distills ternary connections and shared scales online from Qwen3.5-9B, combining compact weight encoding, table-lookup compute, and parallel scheduling for CPU inference with separate quality and x86/Arm speed evaluations.
