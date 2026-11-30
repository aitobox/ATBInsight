---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-01
hide:
  - navigation
tags:
  - Google Cloud
  - TPU
  - Ironwood
  - DeepSeek-V3
  - MoE
  - 分布式训练
title: "Google TPU7x Ironwood 八千卡规模训练 DeepSeek-V3 基准实测"
---

# Google TPU7x Ironwood 八千卡规模训练 DeepSeek-V3 基准实测

> # Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips

**发布时间：** 2026 年 11 月 30 日  
**作者团队：** Ran Ran, Vaibhav Singh, Matt Davidow, Nuojin Cheng, Shuning Jin, Suraj Kolla, Zhengxian He, Daniel Mandragona, Shuwen Fang  

> **Published:** Nov. 30, 2026  
> **Authors:** Ran Ran, Vaibhav Singh, Matt Davidow, Nuojin Cheng, Shuning Jin, Suraj Kolla, Zhengxian He, Daniel Mandragona, Shuwen Fang  

### 文章背景与核心概要
超大规模混合专家模型 (Mixture of Experts, MoE) 虽具备极佳的计算容量与推理经济性，但在进行万卡级分布式预训练时，会对底层集群的浮点算力、显存带宽以及芯片间互联通信带来极其严峻的综合挑战。本篇实测报告由 Google Cloud 团队发布，系统评测了其第七代定制 TPU 芯片 Ironwood (TPU7x) 在预训练 6,710 亿参数的 DeepSeek-V3 业界开源标杆模型时的卓越性能。研究团队依托 MaxText 与 JAX 软件栈，在单 Pod 的高速芯片间互联 (Inter-Chip Interconnect, ICI) 域内成功将训练节点扩展至 8,192 颗芯片，并在短短一周内通过算子内核升级、全链路 FP8 量化、Token 分块与显存重计算等协同优化，实现了最高达 1.82 倍的单芯片吞吐量跃升。这一工作不仅验证了新一代 TPU 架构面对超大规模稀疏 MoE 负载的顶尖扩展效能，也为开源 AI 社区提供了切实可行的万卡分布式训练与参数调优范本。

---

## 核心速览与执行摘要

> ## Executive Summary

本篇实测案例系统评测了 **DeepSeek-V3 671B** 大模型在 Google Cloud 第七代 TPU 架构 —— **Ironwood (TPU7x)** 上的预训练性能。在保持模型结构、训练数据集、全局批大小 (Global Batch Size) 以及目标验证集困惑度损失严格固定的科学对比条件下，工程团队深入评估了计算芯片规模从 2,048 卡逐步扩展至 8,192 卡时的端到端训练耗时与扩展指标。

> This case study benchmarks the pre-training performance of the **DeepSeek-V3 671B** model on **Ironwood (TPU7x)**, Google Cloud's seventh-generation TPU. By holding the model, dataset, global batch size, and target validation loss fixed, the engineering team evaluated time-to-train metrics scaling from 2,048 up to 8,192 chips. 

核心成果与突破亮点包括：

> Key achievements include:

* 在单一芯片间互联 (Inter-Chip Interconnect, ICI) 域内的 **8,192 颗芯片集群上，仅用 1.70 分钟** 便完成了 DeepSeek-V3 的收敛阶段训练测试；
* 在 2,048 卡规模下，取得了高达 **56%** 的有效模型算力利用率 (Effective Model FLOPs Utilization, EMFU)；
* 依托梯度累加机制，在 512 卡至 2,048 卡的扩展过程中展现出接近 **100% 的线性收敛扩展效率**；
* 仅凭一周针对性的全流程优化 (FSDP + EP 路线)，在各个芯片规模下均实现了 **1.56 至 1.82 倍** 的单芯片吞吐量飞跃。

> * Successfully training DeepSeek-V3 in **1.70 minutes on 8,192 chips** within a single Inter-Chip Interconnect (ICI) domain.
> * Achieving an effective model FLOPs utilization (**EMFU**) of **56%** at 2,048 chips.
> * Demonstrating near **100% convergence scaling efficiency** from 512 to 2,048 chips using gradient accumulation.
> * Raising throughput per chip by **1.56–1.82×** across all scales within a single week of targeted optimizations (FSDP + EP track).

---

![Ironwood header banner](./images/414ff08f7741.jpg)

## 概述

> ## Overview

超大规模混合专家模型 (Mixture of Experts, MoE) 在训练过程中会全方位考验计算系统的软硬件潜能：从浮点算力、显存带宽到芯片间互联通信网络无一幸免。为了系统评测 [Ironwood (TPU7x)](https://docs.cloud.google.com/tpu/docs/tpu7x) 在应对此类顶尖高压负载时的硬件表现，Google Cloud 团队选取了开源权重的业界标杆模型 DeepSeek-V3 671B 进行预训练性能基准测试。作为融合了多头潜在注意力 (Multi-Head Latent Attention, MLA)、256 个细粒度路由专家以及多 Token 预测 (Multi-Token Prediction, MTP) 机制的顶尖模型，DeepSeek-V3 极为真实地反映了当今超大 MoE 架构对底层硬件计算与通信能力的综合诉求。

> Large Mixture-of-Experts (MoE) models stress every part of a training system: compute, memory, and interconnect. To evaluate how [Ironwood (TPU7x)](https://docs.cloud.google.com/tpu/docs/tpu7x) handles this class of workload, we benchmarked DeepSeek-V3 671B pre-training. As an open-weight, industry-standard model combining multi-head latent attention (MLA), 256 fine-grained routed experts, and multi-token prediction (MTP), DeepSeek-V3 reflects the architectural demands of today's large-scale MoEs. 

在硬件底座规格方面，每颗 Ironwood 芯片可提供高达 4,614 TFLOP/s 的 FP8 计算吞吐量，并配备了总带宽高达 7.38 TB/s 的 192 GiB 高带宽内存 (High Bandwidth Memory, HBM)；而在整机集群维度，单个 Pod 能够借助高速芯片间互联 (ICI) 将多达 9,216 颗芯片紧密协同互联在一起。

> Each Ironwood chip delivers 4,614 TFLOP/s of FP8 compute and 192 GiB of HBM at 7.38 TB/s, and a single pod connects up to 9,216 chips over the inter-chip interconnect (ICI). 

本文将深入拆解团队如何在数周时间内，基于 MaxText 与 JAX 软件栈在 Google Cloud TPU 集群上成功扩展并调优 6,710 亿参数的 MoE 模型，重点探讨其间遭遇的特定瓶颈、采取的核心优化方案，以及对未来超大规模 AI 训练系统架构设计的关键启示。

> This post details how we scaled and optimized a 671B-parameter MoE model with MaxText and JAX on Google Cloud TPUs in a matter of weeks, highlighting specific bottlenecks, optimizations, and core takeaways for large-scale training architectures.

---

## 性能实测结果

> ## Results

在所有芯片规模的基准测试中，我们均统一采用了由 16,384 条序列、每条序列长度为 4,096 Token 组成的全局批次 (Global Batch)，并在验证集对数困惑度 (Log Perplexity) 首次下降至或低于 3.6 时停止训练，以此作为统一的评测终点。

> We trained with a global batch of 16,384 sequences of 4,096 tokens at every scale, stopping at the first evaluation at or below a log perplexity of 3.6. 

* **2,048 颗芯片：** 单卡吞吐从约 2,057 跃升至 3,736 tokens/s/chip (提升幅度达 82%)，有效模型算力利用率 (EMFU) 达到 42.8%；
* **4,096 颗芯片：** 单卡吞吐从约 1,971 提升至 3,084 tokens/s/chip (提升幅度达 56%)，EMFU 达到 34.9%；
* **8,192 颗芯片：** 单卡吞吐从约 1,568 提升至 2,501 tokens/s/chip (提升幅度达 60%)，EMFU 达到 28.9%。

> * **2,048 chips:** ~2,057 → 3,736 tokens/s/chip (+82%), with an EMFU of 42.8%
> * **4,096 chips:** ~1,971 → 3,084 tokens/s/chip (+56%), with an EMFU of 34.9%
> * **8,192 chips:** ~1,568 → 2,501 tokens/s/chip (+60%), with an EMFU of 28.9%

![image6 (7)](./images/9bfb595b2ca8.png)

**图 1：** Ironwood 集群在 2,048 卡、4,096 卡与 8,192 卡规模下，FSDP + EP 优化路线各阶段的单芯片吞吐量变化。

> **Figure 1.** Throughput per chip of the FSDP + EP track on Ironwood at 2,048, 4,096, and 8,192 chips.

---

## 分布式扩展架构设计

> ## Scaling Architecture

### FSDP + EP 混合并行配方

> ### FSDP + EP Recipe

单个 Ironwood Pod 集群通过 3D 环形拓扑 (3D Torus) 将多达 9,216 颗芯片紧密连接，每颗芯片拥有高达 1.2 TB/s 的双向 ICI 通信带宽。在构建设备网格 (Device Mesh) 时，团队巧妙划分了两个核心并行维度：

> An Ironwood pod connects up to 9,216 chips in a 3D torus with 1.2 TB/s of bidirectional ICI bandwidth per chip. Our device mesh utilizes two core axes:

1. **完全分片数据并行 (Fully Sharded Data Parallelism, FSDP)：** 跨越整个芯片切片 (Slice)，最大化显存切分与参数共享效率；
2. **专家并行 (Expert Parallelism, EP)：** 采用适度且克制的切分维度，既能防止专家前向矩阵乘计算陷入 HBM 显存带宽受限瓶颈，又大幅削减了冗余的权重传输通信流量。

> 1. **Fully Sharded Data Parallelism (FSDP):** Spans the entire slice.
> 2. **Expert Parallelism (EP):** Modest sharding that prevents expert matmuls from becoming HBM-bound and cuts redundant weight transfer traffic.

```
表 1: 各芯片规模下的最优并行配置方案
```
```
Table 1: Optimal Configurations Across Scales
```
![Table 1 updated](./images/b206d6c954a3.png)

* **注意力层 (Attention)：** 在激活值处理中将 EP 轴视作数据并行维度，注意力权重仅切分在较小的 EP 轴上，并在 FSDP 轴上进行多副本复制；
* **MoE 专家层：** 将全部 256 个路由专家切分至 EP 轴上，采用全收集 (All-Gather) 与归约发散 (Reduce-Scatter) 算子组合代替高通信开销的全交换 (All-to-All)；
* **验证评测阶段：** 在模型验证测试时，临时将 EP 轴转换为上下文并行 (Context Parallelism)，以从容处理验证集切分的长序列计算。

> * **Attention:** EP acts as data parallelism for activations. Attention weights are sharded exclusively across the smaller EP axis and replicated across FSDP.
> * **MoE Layers:** The 256 routed experts are split across the EP axis, using all-gather and reduce-scatter operations instead of all-to-all.
> * **Evaluation:** The EP axis temporarily acts as context parallelism to handle sequence-splitting across validation sets.

---

## 强扩展性分析

> ## Strong Scaling

![image2 (6)](./images/3c806114b049.png)

**图 2：** 在不同单设备批大小 (PBS) 下，集群芯片数量与端到端训练总耗时的强扩展关系。

> **Figure 2.** End-to-end time vs. chip count at each Per-Device Batch Size (PBS).

在扩展至 2,048 颗芯片时，训练耗时呈现出几乎完美的线性扩展趋势。当集群规模突破 2,048 卡后，由于梯度累加步数已降至极限无法进一步减少，必须相应调整单设备批大小 (Per-Device Batch Size, PBS —— 在 4,096 卡时下调至 2，在 8,192 卡时进一步下调至 1)。

> Up to 2,048 chips, scaling is nearly linear. Past 2,048 chips, gradient accumulation cannot be reduced further, requiring adjustments to PBS (dropping to 2 at 4,096 chips and 1 at 8,192 chips).

```
表 2: 各集群规模下的扩展效率评测
```
```
Table 2: Scaling Efficiencies
```
![Table 2 updated](./images/91a6a9213f99.png)

---

## 核心优化策略

> ## Optimization Strategies

我们的整套系统优化链路全面涵盖了底层算子内核升级、全链路 FP8 量化、Token 分块处理以及定制化显存管理等多个关键维度。

> Our optimization pipeline spanned kernel improvements, FP8 quantization, chunking, and custom memory management.

### 1. 算子内核深度优化

> ### 1. Kernel Optimization

* **GMM v2 分组矩阵乘：** 以第二代分组矩阵乘法 (GMM v2) 内核彻底取代传统的 Ragged-Dot 内核，消除了定长包围盒填充 (Padding) 造成的计算浪费，将端到端训练吞吐直接拉升了约 10%；
* **Splash Attention 高效注意力：** 引入对角子块跳过机制 (`sa_qk_diag_skip`)，将因果掩码的无效计算损耗锐减至 11%；同时对以 EOS 标记分隔的打包输入序列跳过段标识 (`sa_ignore_segment_ids`) 冗余处理；
* **不规则排序 (Ragged Sort)：** 在 MaxText 中深度集成了定制化的 Ragged Gather 与 Gather-Reduce 算子内核，确保通信中仅传输被精确路由到本地专家的活跃 Token。

> * **GMM v2:** Replaced ragged-dot kernels with grouped matrix multiplications (GMM v2) to remove bounding-box padding inefficiencies, boosting end-to-end throughput by ~10%.
> * **Splash Attention:** Applied diagonal sub-tile skipping (`sa_qk_diag_skip`) to cut causal mask evaluation waste to 11%, and skipped segment IDs (`sa_ignore_segment_ids`) for EOS-separated packing streams.
> * **Ragged Sort:** Integrated custom ragged gather and gather-reduce kernels into MaxText to move only active tokens routed to local experts.

![image7 (5)](./images/adafb7a47047.png)

**图 3：** 前向传播中不规则排序 (Ragged Sort) 与反排序恢复的数据流架构。

> **Figure 3.** Forward-pass ragged sort and unsort architectures.

### 2. 全链路 FP8 低精度量化

> ### 2. FP8 Quantization

在 512 颗芯片的训练测试中，全面引入 FP8 量化带来了惊人的 **31% 单步耗时缩减**。深入剖析这一增益发现，其中约 68% 的收益归功于集合通信的量化传输（例如权重视图与 Token 的低精度 All-Gather 通信），其余部分则源自 TPU 硬件矩阵乘法单元天然的原生加速。

> FP8 delivered a massive **31% step-time reduction** on 512 chips. Approximately 68% of this gain came from quantized collectives (such as quantized weight/token all-gathers), while native hardware matrix unit performance contributed the remainder.

![image8 (6)](./images/2705dfe114ae.png)

**图 4：** 各项 FP8 量化功能带来的单步耗时累积缩减百分比。

> **Figure 4.** Cumulative step-time savings by FP8 feature.

![image4 (7)](./images/08b341df35f1.png)

**图 5：** 路由 MoE 层内部的 FP8 数据流拓扑架构。

> **Figure 5.** FP8 data flow architecture within a routed MoE layer.

```
表 3: FP8 低精度量化系统配置
```
```
Table 3: FP8 Quantization Setup
```
![Table 3 updated](./images/ca4dfaefd598.png)

### 3. Token 分块与无丢弃回退保护

> ### 3. Chunking & Dropless Fallbacks

* **Token 分块处理：** 沿序列维度对 Token 进行分块 (`num_moe_token_chunks`)，促使 XLA 编译器能够高效将跨卡 Token 通信与专家层本地矩阵计算进行深度流水线重叠；
* **无丢弃回退保护 (Dropless Fallback)：** 利用缓冲区系数 (`ragged_buffer_factor`) 精准规划显存容量，既规避了按极端最差情况分配显存带来的严重浪费，又能通过平滑的回退模式 (`moe_dropless_fallback`) 坚决保证训练过程中零 Token 丢弃。

> * **Token Chunking:** Splitting tokens into chunks along sequences (`num_moe_token_chunks`) allows XLA to overlap token communication with expert compute.
> * **Dropless Fallback:** Sizing buffers using `ragged_buffer_factor` avoids worst-case memory allocations while guaranteeing zero dropped tokens via graceful fallback modes (`moe_dropless_fallback`).

```
表 4: 关键配置参数一览
```
```
Table 4: Configuration Parameters
```
![Table 4 updated](./images/f8eabdbe41d5.png)

### 4. 定制化激活重计算与集群预热

> ### 4. Custom Rematerialization & Warm-up

* **显存重计算 (Rematerialization)：** 制定定制化策略 (`remat_policy: custom`)，有选择性地将解码器层输入、MLA 投影以及路由索引映射保留在 HBM 显存中，在计算与显存开销之间达成黄金平衡；
* **环境预热与冷启动消除：** 针对集群硬件拓扑重新分片 TFDS 数据集（做到每卡对应独立文件），并对训练与验证程序提前完成 AOT 预编译，彻底消除了大规模分布式训练的冷启动延迟损耗。

> * **Rematerialization:** Custom policies (`remat_policy: custom`) selectively retain decoder layer inputs, MLA projections, and routing maps in HBM.
> * **Warm-up:** Resharded TFDS datasets to match device topologies (one file per device) and pre-compiled train/eval programs to eliminate cold-start overheads.

---

## 核心经验与工程启示

> ## Key Lessons & Takeaways

1. **并行切分与集群规模精准匹配：** 在高带宽互联域内充分发挥 FSDP 的大规模分片优势，配合适度且克制的 EP 专家并行，确保专家层计算始终处于算力密集而非显存带宽瓶颈区间；
2. **集合通信全面量化：** 在底层矩阵计算与集合通信原语（All-Gather / Reduce-Scatter）中全方位深度挖掘 FP8 潜力，将互联通信带宽的吞吐效能压榨到极致；
3. **巧用梯度累加维持高单设备批次：** 在条件允许时尽量保持较大的单设备批大小 (PBS)，以充沛的算力负载完全掩盖通信开销；
4. **兼顾无丢弃路由与显存经济性：** 借助自适应容错回退机制，在动态 Token 路由分配与显存开销预算之间建立高弹性平衡。

> 1. **Match Sharding to Scale:** Pair heavy FSDP across high-bandwidth domains with modest EP to keep expert calculations compute-bound.
> 2. **Quantize Collectives:** Leverage FP8 for both compute operations and communication primitives (all-gathers/reduce-scatters) to maximize bandwidth utilization.
> 3. **Maximize PBS via Gradient Accumulation:** Retain higher per-device batch sizes wherever possible to ensure workloads outpace communication overheads.
> 4. **Implement Dropless Routing Efficiently:** Balance memory allocation profiles dynamically with adaptive fallbacks.

---

## 开源复现指南

> ## Reproduce It Yourself

本实测针对 2,048 卡、4,096 卡与 8,192 卡规模 Ironwood 集群的全套配置脚本与基准评测代码，均已在 MaxText 官方代码仓库中完全开源开放：  
📂 [benchmarks/deepseek3_671b_tpu7x](https://github.com/AI-Hypercomputer/maxtext/tree/32eb86f05e50557f844c18433c9bcf44a47cf8ce/benchmarks/deepseek3_671b_tpu7x)

> The configurations and benchmarking scripts for 2K, 4K, and 8K Ironwood chips are openly available in the MaxText repository:  
> 📂 [benchmarks/deepseek3_671b_tpu7x](https://github.com/AI-Hypercomputer/maxtext/tree/32eb86f05e50557f844c18433c9bcf44a47cf8ce/benchmarks/deepseek3_671b_tpu7x)

### 致谢名单

> ### Acknowledgements

*Ran Ran, Matt Davidow, Nuojin Cheng, Shuning Jin, Suraj Kolla, Zhengxian He, Daniel Mandragona, Shuwen Fang, Snehal Verma, Amanda Tomlinson, Burkay Donderici, Kevin Wang, Jesse Lu, Caitlin Stanton, Mohamed Omar, Vipul Aneja, Cory Kleinheksel, Xiongfei Wei, Ani Udipi, Vaibhav Singh, Jet Jiang, Andi Gavrilescu, Durlabh Malik, Deepak Patil, Carlos Araya.*

> *Ran Ran, Matt Davidow, Nuojin Cheng, Shuning Jin, Suraj Kolla, Zhengxian He, Daniel Mandragona, Shuwen Fang, Snehal Verma, Amanda Tomlinson, Burkay Donderici, Kevin Wang, Jesse Lu, Caitlin Stanton, Mohamed Omar, Vipul Aneja, Cory Kleinheksel, Xiongfei Wei, Ani Udipi, Vaibhav Singh, Jet Jiang, Andi Gavrilescu, Durlabh Malik, Deepak Patil, Carlos Araya.*

---

*发布分类：**人工智能, 云计算, 案例研究, 最佳实践, 模型优化, 混合专家模型 (MoE), 基准测试, JAX, MaxText, Ironwood, 分布式训练, DeepSeek, TPU, FP8***

> *Posted in: **AI, Cloud, Case Studies, Best Practices, Model Optimization, Mixture of Experts, Benchmarking, JAX, MaxText, Ironwood, Distributed Training, DeepSeek, TPU, FP8***
