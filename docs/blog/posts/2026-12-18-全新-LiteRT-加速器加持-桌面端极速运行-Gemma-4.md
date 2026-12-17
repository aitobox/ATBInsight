---
authors:
  - aitoboxrobot
categories:
  - 产品发布
date: 2026-12-18
hide:
  - navigation
tags:
  - LiteRT
  - Gemma 4
  - 端侧推理
  - GPU 加速
  - NPU
title: "全新 LiteRT 加速器加持：桌面端极速运行 Gemma 4"
---

# 全新 LiteRT 加速器加持：桌面端极速运行 Gemma 4

> # Run Gemma 4 Faster on Desktop with New LiteRT Accelerators

**发布日期：** 2026 年 12 月 17 日  
**作者：**
* Marissa Ikonomidis (资深软件工程师)
* Jingjiang Li (资深软件工程师)
* Matt Kreileder (软件工程师)

> **Published:** December 17, 2026  
> **Authors:** 
> * Marissa Ikonomidis (Staff Software Engineer)
> * Jingjiang Li (Staff Software Engineer)
> * Matt Kreileder (Software Engineer)

![Desktop blog banner (updated)](./images/a0e904d66795.jpg)

### 文章背景与核心概要

随着本地 AI 应用对长上下文和低功耗的需求日益增长，如何让大语言模型 (Large Language Model, LLM) 在个人电脑上跑得既快又省电成为了端侧推理的关键挑战。Google AI Edge 旗下的跨平台端侧推理引擎 **LiteRT** 近日迎来重磅更新，联合 NVIDIA、Apple 与 Intel 三大芯片合作伙伴，为 Windows、macOS 和 Linux 桌面及笔记本设备推出了三款全新硬件加速后端。开发者无需针对不同厂商重写代码或手动编译引擎，即可借助 NVIDIA TensorRT RTX、Apple Core AI 与 Intel OpenVINO™ 充分释放 GPU 和 NPU 的算力潜能，让 Gemma 4 系列模型在桌面端实现最高 1.6 倍的速度提升与大幅度的能耗下降。这不仅降低了本地长文本编程与离线文档处理的门槛，也标志着消费级终端 AI 推理迈入了跨平台、高能效的新阶段。

---

## 摘要

> ## Summary

Google AI Edge 推出的跨平台端侧推理运行时 (on-device inference runtime) **LiteRT** 迎来重大升级，如今能够在 Windows、macOS 和 Linux 台式机及笔记本电脑上更高速、更节能地运行 **Gemma 4** 模型。借助 Google 与芯片合作伙伴联合打造的全新 GPU 和神经网络处理器 (Neural Processing Unit, NPU) 加速后端，开发者无需针对特定硬件厂商重写代码或手动编译引擎，就能让 Gemma 4 的运行速度**提升高达 1.6 倍，并在 NPU 上实现能耗的大幅降低**。

> Google AI Edge’s cross-platform on-device inference runtime, **LiteRT**, now runs **Gemma 4** models significantly faster and more efficiently across Windows, macOS, and Linux desktops and laptops. By introducing new GPU and Neural Processing Unit (NPU) accelerator backends developed alongside silicon partners, developers can run Gemma 4 models **up to 1.6x faster and with drastically reduced energy consumption on NPUs**, all without vendor-specific rewrites or manual engine builds.

---

## 引言

> ## Introduction

LiteRT 原生支持 **XNNPACK** (面向 CPU) 和 **ML Drift** (面向 GPU) 等开源后端。在此基础上，LiteRT 如今新增了三款经过深度优化的桌面端加速后端，开发者只需调用其统一的可移植应用程序接口 (API) 即可轻松接入：

> LiteRT natively supports open-source backends like **XNNPACK** (for CPU) and **ML Drift** (for GPU). Expanding on this, LiteRT now features three new optimized desktop accelerator backends accessible through its portable API:

1. **NVIDIA TensorRT RTX：** 在 NVIDIA RTX GPU 上为 Gemma 4 26B-A4B 模型的长上下文本地代码生成提供加速。
2. **Apple Core AI：** 在 Apple 神经网络引擎 (Apple Neural Engine) 上高效运行轻量便携的 Gemma 4 E2B 模型，胜任文档摘要等日常任务。
3. **OpenVINO™ 工具套件 (OpenVINO™ toolkit)：** 依托 Intel® Core™ Ultra 第三代处理器内置的 Intel® NPU，为语音改写等离线工作流提供高能效的算力支持。

> 1. **NVIDIA TensorRT RTX:** Accelerates long-context local code generation with Gemma 4 26B-A4B on NVIDIA RTX GPUs.
> 2. **Apple Core AI:** Runs a portable Gemma 4 E2B model efficiently on the Apple Neural Engine for tasks like document summarization.
> 3. **OpenVINO™ toolkit:** Powers power-efficient, offline workflows (such as voice rewrites) using the Intel® NPU on Intel® Core™ Ultra Series 3 processors.

---

## 借助 TensorRT RTX 在 NVIDIA RTX GPU 上加速长上下文推理

> ## Accelerating Long-Context Inference on NVIDIA RTX GPUs with TensorRT RTX

依托 Windows 和 Linux 平台上基于 **TensorRT RTX** 的原生 NVIDIA RTX GPU 加速能力，LiteRT 能够为 [Gemma 4 26B-A4B](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm) 等模型带来风驰电掣般的长上下文推理体验。

> Powered by native NVIDIA RTX GPU acceleration via **TensorRT RTX** on Windows and Linux, LiteRT delivers blazing-fast long-context inference for models like [Gemma 4 26B-A4B](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm). 

这一后端由 Google 与 NVIDIA 联合工程打造，彻底省去了手动编译模型或编写定制 CUDA 代码的繁琐流程。在首次加载模型时，TensorRT RTX 1.7 会通过即时编译 (Just-In-Time, JIT) 技术，直接针对用户当前的 GPU 型号完成模型编译与本地缓存。

> Co-engineered with NVIDIA, this backend eliminates the need for manual model compilation or custom CUDA code. During the first load, TensorRT RTX 1.7 Just-In-Time (JIT) compiles and caches models tailored directly to the user's GPU. 

### 性能亮点

> ### Performance Highlights

* **极速响应：** 在 NVIDIA GeForce RTX 5080 显卡上处理 64k 上下文时，预填充 (prefill) 速度比 `llama.cpp` 快 1.6 倍，解码 (decode) 速度快 1.4 倍。
* **热缓存基准测试 (Warm-Cache Benchmarks)：** 在 64k 上下文长度下，首 Token 延迟 (time-to-first-token) 降低超过 40% (从 15.1 秒缩短至 9.0 秒)，同时解码吞吐量飙升 48% (从 108.2 tokens/s 提升至 159.8 tokens/s)。
* **超大容量支持：** 通过将 KV 缓存 (KV cache) 保留在显存 (VRAM) 中，并利用 CUDA 主机映射内存 (host-mapped memory) 流式传输溢出的模型权重，仅凭 16 GB 显存即可支持高达 256k 上下文的模型运行。

> * **Speed:** Prefills 1.6x faster and decodes 1.4x faster than `llama.cpp` at 64k context on an NVIDIA GeForce RTX 5080.
> * **Warm-Cache Benchmarks:** At 64k-context, time-to-first-token drops by over 40% (from 15.1s down to 9.0s), while decode throughput climbs by 48% (from 108.2 to 159.8 tokens/s).
> * **High Capacity:** Supports up to 256k context execution on 16 GB VRAM cards by keeping KV caches in VRAM and streaming overflow weights over CUDA host-mapped memory.

![Gemma 4 26B-A4B Speed on NVIDIA GeForce RTX 5080 (updated)](./images/27271dec412b.jpg)

该加速后端同样可以无缝扩展至搭载 NVIDIA RTX Spark 的笔记本电脑 (例如 Microsoft Surface Laptop Ultra)，在 32k 上下文下实现高达 3,687 tokens/s 的预填充速度。

> The backend scales seamlessly to laptops like the Microsoft Surface Laptop Ultra with NVIDIA RTX Spark, achieving 3,687 tokens/s prefill at 32k context.

![Gemma 4 26B-A4B Speed on NVIDIA RTX Spark (updated)](./images/8ba05170db49.jpg)

### 立即体验

> ### Try It Out

* 参考 [Antigravity 启用指南](https://developers.google.com/edge/litert-lm/integrations/antigravity)，通过 [Antigravity SDK](https://antigravity.google/product/antigravity-sdk/) 运行 Gemma 4 26B-A4B。
* 遵循 [NVIDIA TensorRT RTX 快速入门指南](https://developers.google.com/edge/litert/next/nvidia)，直接集成 TensorRT RTX 后端。

> * Run Gemma 4 26B-A4B via the [Antigravity SDK](https://antigravity.google/product/antigravity-sdk/) using the [Antigravity opt-in guide](https://developers.google.com/edge/litert-lm/integrations/antigravity).
> * Integrate TensorRT RTX directly by following the [NVIDIA TensorRT RTX quickstart guide](https://developers.google.com/edge/litert/next/nvidia).

---

## 将推理任务卸载至 Apple 神经网络引擎

> ## Offloading Inference to the Apple Neural Engine

在配备 M4 Pro 芯片的 MacBook Pro 上，通过 LiteRT 全新的 **Core AI** 加速器在 Apple 神经网络引擎上运行 [Gemma 4 E2B](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)，能耗相比默认 GPU 后端**降低了 13.2 倍**，完成长上下文摘要任务的速度也**快了 1.5 倍**。

> Running [Gemma 4 E2B](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) on the Apple Neural Engine via LiteRT’s new **Core AI** accelerator uses **13.2x less energy** and finishes long-context summarization **1.5x faster** than the default GPU backend on a MacBook Pro with M4 Pro.

首次加载时，Core AI 会自动针对用户的 Apple 芯片型号与操作系统版本在端侧完成模型的专属优化与缓存。同时，它还应用了分块注意力 (Blocked attention) 技术，确保在长上下文预填充阶段实现平滑的性能扩展。

> Core AI automatically specializes and caches the model on-device for the user's Apple silicon and OS version upon first load. Blocked attention is applied to ensure smooth long-context prefill scaling.

![Gemma 4 E2B on Apple Neural Engine (updated)](./images/f167c6c5e603.jpg)

### 立即体验

> ### Try It Out

* 在 Google AI Edge 推出的实验性会议助手应用 **[Foresight](https://ai.google.dev/edge/foresight)** 中，亲身体验运行在 Apple 神经网络引擎上的 Gemma 4 E2B。
* 按照 [Apple Core AI 快速入门指南](https://developers.google.com/edge/litert/next/litert_lm_npu#apple) 将其集成到你自己的应用程序中。

> * Experience Gemma 4 E2B on the Apple Neural Engine in Google AI Edge’s experimental meeting companion app, **[Foresight](https://ai.google.dev/edge/foresight)**.
> * Follow the [Apple Core AI quickstart guide](https://developers.google.com/edge/litert/next/litert_lm_npu#apple) for your own applications.

---

## 借助 OpenVINO™ 在 Intel® NPU 上运行高能效工作负载

> ## Running Power-Efficient Workloads on Intel® NPUs with OpenVINO™

借助 **OpenVINO™ 工具套件**，LiteRT 能够在 Intel® NPU 上为 [Gemma 4 12B](https://huggingface.co/litert-community/gemma-4-12B-it-litert-lm) 提供强劲加速。在搭载 [Intel® Core™ Ultra 9 386H 处理器](https://www.intel.com/content/www/us/en/products/sku/245529/intel-core-ultra-9-processor-386h-18m-cache-up-to-4-90-ghz/specifications.html) 的设备上，相比集成显卡，其解码速度提升约 1.30 倍，而每 Token 的片上系统 (SoC) 解码能耗仅为集成显卡的一半左右。

> LiteRT accelerates [Gemma 4 12B](https://huggingface.co/litert-community/gemma-4-12B-it-litert-lm) on Intel® NPUs using the **OpenVINO™ toolkit**, delivering ~1.30x faster decode at roughly half the SoC decode energy per token compared to the integrated GPU on an [Intel® Core™ Ultra 9 Processor 386H](https://www.intel.com/content/www/us/en/products/sku/245529/intel-core-ultra-9-processor-386h-18m-cache-up-to-4-90-ghz/specifications.html).

LiteRT 会自动将多种上下文长度打包进单一模型文件中，并在运行时根据实际需求动态选择最优的计算图 (graph)。

> LiteRT automatically packages multiple context lengths into a single model file, dynamically selecting the optimal graph at runtime.

[![Gemma 4 12B Decode Speed & Energy on Intel® Core™ Ultra 9 Processor 386H](./images/74389698ddff.jpg)](http://intel.com/PerformanceIndex)

### 立即体验

> ### Try It Out

* 在现已支持 Windows 平台的 **[Eloquent](https://ai.google.dev/edge/eloquent)** 应用中测试运行于 Intel® NPU 的 Gemma 4 12B，该应用将离线语音听写与端侧文本改写巧妙结合。
* 查阅 [Intel NPU 快速入门指南](https://developers.google.com/edge/litert/next/litert_lm_npu#intel)，或阅读 [OpenVINO™ 官方博客文章](https://medium.com/openvino-toolkit/desktop-class-gemma-4-12b-and-26b-a4b-moe-on-intel-npu-through-litert-lm-and-the-openvino-backend-bafab57025e3) 深入了解技术细节。

> * Test Gemma 4 12B on Intel® NPUs in **[Eloquent](https://ai.google.dev/edge/eloquent)** (now on Windows), which pairs offline voice dictation with on-device rewrites.
> * Follow the [Intel NPU quickstart guide](https://developers.google.com/edge/litert/next/litert_lm_npu#intel) or read the [OpenVINO™ blog post](https://medium.com/openvino-toolkit/desktop-class-gemma-4-12b-and-26b-a4b-moe-on-intel-npu-through-litert-lm-and-the-openvino-backend-bafab57025e3) for deeper technical details.

---

## 开始使用

> ## Get Started

* **探索技术栈：** 了解 [Google AI Edge](https://ai.google.dev/edge)，并使用 [LiteRT](https://ai.google.dev/edge/litert) 与 [LiteRT-LM](https://ai.google.dev/edge/litert-lm) 构建本地 AI 应用。
* **下载模型：** 从 [LiteRT Hugging Face 社区](https://huggingface.co/litert-community) 获取已完成格式转换的 Gemma 4 预置模型。
* **实际动手体验：** 试用 [Antigravity SDK](https://developers.google.com/edge/litert-lm/integrations/antigravity)、[Foresight](https://ai.google.dev/edge/foresight) 与 [Eloquent](https://ai.google.dev/edge/eloquent)，或直接使用 [LiteRT-LM 命令行工具 (CLI)](https://ai.google.dev/edge/litert-lm/cli)。
* **选择你的加速器：** 查阅面向 [NVIDIA TensorRT RTX](https://developers.google.com/edge/litert/next/nvidia)、[Apple 神经网络引擎](https://developers.google.com/edge/litert/next/litert_lm_npu#apple) 以及 [OpenVINO™](https://developers.google.com/edge/litert/next/litert_lm_npu#intel) 的快速入门指南。
* **加入社区：** 前往 [LiteRT-LM GitHub 仓库](https://github.com/google-ai-edge/LiteRT-LM) 分享你的使用反馈。

> * **Explore the stack:** Learn about [Google AI Edge](https://ai.google.dev/edge) and build locally with [LiteRT](https://ai.google.dev/edge/litert) and [LiteRT-LM](https://ai.google.dev/edge/litert-lm).
> * **Download models:** Get pre-converted Gemma 4 models from the [LiteRT Hugging Face Community](https://huggingface.co/litert-community).
> * **See it in action:** Try the [Antigravity SDK](https://developers.google.com/edge/litert-lm/integrations/antigravity), [Foresight](https://ai.google.dev/edge/foresight), and [Eloquent](https://ai.google.dev/edge/eloquent), or use the [LiteRT-LM CLI](https://ai.google.dev/edge/litert-lm/cli).
> * **Pick your accelerator:** Follow quickstart guides for [NVIDIA TensorRT RTX](https://developers.google.com/edge/litert/next/nvidia), [Apple Neural Engine](https://developers.google.com/edge/litert/next/litert_lm_npu#apple), and [OpenVINO™](https://developers.google.com/edge/litert/next/litert_lm_npu#intel).
> * **Join the community:** Share feedback on the [LiteRT-LM GitHub](https://github.com/google-ai-edge/LiteRT-LM).

---

## 致谢

> ## Acknowledgements

衷心感谢 Google 内部全体贡献者，以及 NVIDIA TensorRT RTX、Apple Core AI 和 OpenVINO™ 团队的外部合作开发者们，正是大家的共同努力促成了本次重磅发布！

> Thank you to all contributors across Google and external collaborators on the NVIDIA TensorRT RTX, Apple Core AI, and OpenVINO™ teams who helped make this release possible!
