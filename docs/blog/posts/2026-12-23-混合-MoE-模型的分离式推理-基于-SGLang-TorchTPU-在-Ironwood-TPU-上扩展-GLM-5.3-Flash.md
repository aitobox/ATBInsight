---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-23
hide:
  - navigation
tags:
  - MoE
  - Ironwood TPU
  - SGLang-TorchTPU
  - GLM-5.3-Flash
  - 分离式推理
title: "混合 MoE 模型的分离式推理：基于 SGLang-TorchTPU 在 Ironwood TPU 上扩展 GLM-5.3-Flash"
---

# 混合 MoE 模型的分离式推理：基于 SGLang-TorchTPU 在 Ironwood TPU 上扩展 GLM-5.3-Flash

> # Disaggregated Serving for Hybrid MoE Models: Scaling GLM-5.3-Flash on Ironwood TPU with SGLang-TorchTPU

**发布日期：** 2026 年 12 月 22 日  
**作者：**
- **Linkun Chen** — 机器学习工程师
- **Qinghan Chen** — 技术团队成员 (Member of Technical Staff)，RadixArk
- **Haolin Fu** — 技术团队成员 (Member of Technical Staff)，RadixArk

> **Published:** December 22, 2026  
> **Authors:**
> - **Linkun Chen** — Machine Learning Engineer  
> - **Qinghan Chen** — Member of Technical Staff, RadixArk  
> - **Haolin Fu** — Member of Technical Staff, RadixArk  

### 文章背景与核心概要

随着大模型迈向超长上下文和智能体工作流，传统的混合专家 (Mixture-of-Experts, MoE) 模型推理架构正面临严峻的计算与内存带宽瓶颈。本文深入剖析了 Google 与 RadixArk 团队如何基于 **SGLang-TorchTPU** 在 **Ironwood TPU** 上为 **GLM-5.3-Flash** (320B-A18B) 构建端到端分离式推理方案。通过采用预填充/解码 (Prefill/Decode, P/D) 分离架构、用运行时成本模型替代脆弱的手动调参，以及针对性设计异步 P2P 流水线与内核融合技术，该方案在 1M 上下文智能体编程负载下实现了单芯片最高 **45,481 Token/s** 的吞吐量，相对传统共置部署带来高达 **+15% 至 +62%** 的吞吐提升。同时，文章还量化揭示了多机扩展预填充时的“缓存切分税”现象，为生产级大规模 TPU 部署提供了清晰的架构蓝图。

---

## 内容摘要

> ## Executive Summary

在长上下文场景下部署现代混合专家 (MoE) 架构，需要我们重新思考传统的模型推理配置方案。本文将详细介绍基于 **SGLang-TorchTPU** 在 **Ironwood TPU** 上部署 **GLM-5.3-Flash** (总参数 320B、激活参数 18B：共 45 层，包含 34 个 KDA 线性注意力层、11 个 DSA 全注意力层、42 个 FP8 MoE 层以及多 Token 预测模块) 的端到端工程优化细节。

> Serving modern hybrid Mixture-of-Experts (MoE) architectures with long contexts demands rethinking standard serving configurations. This guide details the end-to-end engineering optimizations for deploying **GLM-5.3-Flash** (320B-A18B: 45 layers, comprising 34 KDA linear attention layers, 11 DSA full attention layers, 42 FP8 MoE layers, and multi-token prediction) on **Ironwood TPU** using **SGLang-TorchTPU**.

### 核心要点

> ### Key Takeaways

- **旗舰级性能表现：** 在 1P2D 配置 (共 12 颗芯片) 下，预填充/解码分离式推理在 p90 交互性 (Interactivity) 为 71.6 的条件下实现了 **45,481 Token/s/芯片** 的吞吐量；在 80–230 交互性区间内，单芯片吞吐量比共置部署的 TP8/EP1 基线高出 **+15% 至 +62%**。
- **内核级启发式优化：** 用运行时成本模型替代了传统的手动调优：
  - 自适应 **4 槽位向量内存 (Vector Memory, VMEM) MoE 环形内核** 相比 `gmm_v2` 实现了 **1.8×–2.0× 的加速**。
  - **基于成本模型定界的有界页表收集 (Bounded Page-Table Gather)** 技术，在 1M 上下文上限下将短上下文 DSA 层的延迟降低了 **4.3×**。
  - 通过缓解 **15–20 ms 的批次变更即时算子风暴 (Eager-Op Storm)**，将首位 Token 延迟 (Time-To-First-Token, TTFT) 降低了 **38%**，并将交互性提升了 **14%**。
- **拓扑结构专用化：**
  - **预填充 (Prefill, P)：** 以 **PP8 (流水线并行，Pipeline Parallelism)** 搭配异步缓冲点对点 (Point-to-Point, P2P) 传输为主导，其未命中缓存时的计算上限比张量并行/专家并行组合 TP8/EP8 高出 3×。
  - **解码 (Decode, D)：** 以 **TP8/EP1** 结合 **8 路解码上下文并行 (Decode Context Parallelism, DCP)** 为主导，从而最大化聚合高带宽内存 (High Bandwidth Memory, HBM) 带宽。
- **多机扩展的挑战：** 将预填充扩展到单主机之外 (2P) 时，由于 RadixCache 缓存重复以及跨实例路由效率损失，会产生约 **~20% 的缓存切分税 (Cache-Split Tax)**，这使得水平扩展独立的单主机 PP8 实例在性能上严格优于统一的多主机引擎 (PP16 或 PP8×TP2)。

> - **Headline Performance:** Disaggregated Prefill/Decode (P/D) serving delivers **45,481 tokens/s/chip at 71.6 p90 interactivity** in a 1P2D configuration (12 chips), achieving **+15% to +62% higher throughput per chip** compared to colocated TP8/EP1 baselines across the 80–230 interactivity window.
> - **Kernel-Level Heuristics:** Manual tuning was replaced with runtime cost models:
>   - An adaptive **4-slot VMEM MoE ring kernel** achieved a **1.8×–2.0× speedup** over `gmm_v2`.
>   - A **cost-model-sized bounded page-table gather** yielded a **4.3× latency reduction** on short-context DSA layers at a 1M context limit.
>   - Mitigating a **15–20 ms batch-change eager-op storm** reduced Time-To-First-Token (TTFT) by **38%** and increased interactivity by **14%**.
> - **Topology Specialization:** 
>   - **Prefill (P):** Dominated by **PP8 (Pipeline Parallelism)** with asynchronous buffered point-to-point (P2P) transfers, offering 3× higher uncached compute ceilings than TP8/EP8.
>   - **Decode (D):** Dominated by **TP8/EP1** combined with **8-way Decode Context Parallelism (DCP)** to maximize aggregate HBM bandwidth.
> - **Multi-Host Scaling Challenges:** Scaling prefill beyond a single host (2P) incurs a **~20% cache-split tax** caused by RadixCache duplication and cross-instance routing inefficiencies, making horizontal independent single-host PP8 instances strictly superior to unified multi-host engines (PP16 or PP8×TP2).

---

![Header Image](./images/a5f256090028.jpg)

---

## 1. 基准测试概览与核心成果

> ## 1. Benchmark Overview & Headline Results

在长达 1 小时的稳态基准测试中，我们评估了 1M 上下文的智能体编程工作负载 (开启投机解码 (Speculative Decoding)，理论前缀缓存命中率约为 97%)。结果显示，在 Ironwood TPU 上，分离式推理方案展现出显著优于共置部署的实力。

> Across 1-hour steady-state benchmarks evaluating a 1M-context agentic coding workload (~97% theoretical prefix cache hit rate with speculative decoding enabled), disaggregated serving demonstrates clear advantages over colocated deployments on Ironwood TPU.

<img alt="image1" class="regular-image" src="https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/image1_HEMU6kI.original.png">

*图 1: 在 1 小时稳态运行测试中，不同分离式 P/D 拓扑布局与共置 TP8/EP1 参考基线在单芯片吞吐量与 p90 交互性上的对比。*

> *Figure 1: Throughput per chip vs. p90 interactivity across disaggregated P/D layouts and colocated TP8/EP1 reference on 1-hour steady-state runs.*

在全部 11 个被评估的工作点上，分离式 P/D 布局建立起了占据绝对优势的帕累托前沿 (Pareto Frontier)。

> Across 11 evaluated operating points, disaggregated P/D layouts establish a dominant Pareto frontier.

<img alt="image5" class="regular-image" src="./images/1dfacdbfc4f0.png"/>

*图 2: 跨越五种拓扑结构的全部 11 个 1 小时分离式 P/D 工作点，按布局与并发度 (conc) 标注，虚线表示帕累托前沿。*

> *Figure 2: All 11 evaluated 1-hour disaggregated P/D operating points across five topologies, labeled by layout and concurrency (conc), with the dashed Pareto frontier.*

---

## 2. GLM-5.3-Flash 架构映射

> ## 2. GLM-5.3-Flash Architecture Mapping

GLM-5.3-Flash 将线性注意力机制与深度稀疏全注意力、路由 MoE 层以及多 Token 预测 (Multi-Token Prediction, MTP) 融为一体。

> GLM-5.3-Flash combines linear attention mechanisms with deep sparse full attention, routed MoE layers, and Multi-Token Prediction (MTP).

<video autoplay="" loop="" muted="" playsinline="" poster="https://storage.googleapis.com/gweb-developer-goog-blog-assets/original_videos/wagtailvideo-qfrcy03a_thumb.jpg">
<source src="https://storage.googleapis.com/gweb-developer-goog-blog-assets/original_videos/ce82b80a-74b2-4d0f-8d37-1defe688ed6e.mp4" type="video/mp4"/>
</video>

*图 3: GLM-5.3-Flash (320B-A18B) 解码器架构 (共 45 层：34 个 KDA 线性注意力层 + 11 个 MLA/DSA 稀疏注意力层；3 个稠密层 + 42 个 FP8 MoE 层，包含从 288 个路由专家中选 Top-8 + 1 个共享专家、4 流 mHC 残差混合以及 MTP 投机预测头) 到 TPU 推理优化的映射关系。*

> *Figure 3: GLM-5.3-Flash (320B-A18B) decoder architecture (45 layers: 34 KDA linear + 11 MLA/DSA sparse; 3 dense + 42 FP8 MoE layers with top-8 of 288 routed experts + 1 shared expert, 4-stream mHC residual mixing, and MTP speculative head) mapped to TPU serving optimizations.*

---

## 3. 内核优化：运行时启发式调度与 XLA 融合

> ## 3. Kernel Optimizations: Runtime Heuristics & XLA Fusion

为了避免在面对多变的批次大小 (Batch Size) 和上下文长度时进行脆弱的手动调参，我们实现了动态的运行时成本启发式调度，并对关键算子进行了融合优化。

> Instead of brittle manual tuning across varying batch sizes and context lengths, we implemented dynamic runtime cost heuristics and fused critical operations.

### 自适应 VMEM 预算的融合 MoE 环形内核

> ### Fused MoE Ring Kernel with Adaptive VMEM Budgeting

在 EP1 配置下，解码步骤需要访问大量不同的专家，但每个专家分配到的行数极少。标准的分组通用矩阵乘法 (`gmm_v2`) 会为中间投影结果产生频繁的 HBM 往返读写开销。

> Under EP1, decode steps access numerous distinct experts with minimal row allocations. Standard grouped GEMM (`gmm_v2`) incurs heavy HBM round-trips for intermediate projections.

我们设计的 **融合 Pallas MoE 环形内核 (Fused Pallas MoE Ring Kernel)** 通过一个 4 槽位 VMEM 直接内存访问 (Direct Memory Access, DMA) 环形缓冲区异步预取接下来的 3 个 FP8 专家权重，同时对当前活跃专家执行计算，并直接在片上以 FP32 精度累加加权激活值。

> Our **fused Pallas MoE ring kernel** pre-fetches 3 upcoming FP8 experts asynchronously across a 4-slot Vector Memory (VMEM) Direct Memory Access (DMA) ring while computing the active expert and accumulating weighted activations directly on-chip in FP32.

<img alt="image14" class="regular-image" src="./images/a45be97bb4ac.png"/>

*图 4: EP1 下融合 MoE 环形内核的 4 槽位 VMEM DMA 流水线。三个专家从 HBM 异步预取，同时活跃槽位进行计算并将加权输出直接累加至片上 f32 acc [T, H]。*

> *Figure 4: Fused MoE ring kernel 4-slot VMEM DMA pipeline at EP1. Three experts prefetch asynchronously from HBM while the active slot computes and accumulates weighted outputs directly into on-chip f32 acc [T, H].*

这一设计相比 `gmm_v2` 带来了 **1.8× 至 2.0× 的加速** (在 64 个 Token 时耗时从 454 μs 降至 240 μs；在 256 个 Token 时从 623 μs 降至 330 μs)。

> This delivers a **1.8× to 2.0× speedup** over `gmm_v2` (dropping 454 μs → 240 μs at 64 tokens; 623 μs → 330 μs at 256 tokens).

为了确保在更高专家并行度 (EP) 下更大的专家分块 (Tile) 尺寸不会撑爆片上内存，运行时 VMEM 启发式模块会根据 **38.4 MiB** (Ironwood 64 MiB VMEM 容量的 75%) 的上限来评估分块内存占用：

> To ensure that larger expert tile sizes under higher Expert Parallelism (EP) do not overflow on-chip memory, a runtime VMEM heuristic evaluates tile footprints against an upper limit of **38.4 MiB** (75% of Ironwood's 64 MiB VMEM):

<img alt="image7" class="regular-image" src="./images/5bd81ccfb167.png"/>

- 在 **EP1** ($H=4096, F=256$) 下，4 槽位环形缓冲区占用 12.56 MiB，最多可容纳约 ~496 个 Token。
- 在 **EP8** ($F=2048$) 下，4 个槽位需要 97.0 MiB (已超出硬件容量)。启发式模块会自动选择环形深度：EP1/EP2 采用 4 个槽位，EP4 采用 2–3 个槽位，EP8 采用 2 个槽位。

> - At **EP1** ($H=4096, F=256$), a 4-slot ring uses 12.56 MiB, accommodating up to ~496 tokens.
> - At **EP8** ($F=2048$), 4 slots require 97.0 MiB (exceeding hardware capacity). The heuristic automatically selects ring depths: 4 slots for EP1/EP2, 2–3 for EP4, and 2 for EP8.

---

### 有界页表收集 (`gather_page_ids`)

> ### Bounded Page-Table Gather (`gather_page_ids`)

在 DSA 层中，查询 (Query) Token 通过以 128 页为增量 (匹配 TPU 向量寄存器通道数) 扫描逻辑页表来访问物理缓存页。当评估较短的提示词 (Prompt) 时，如果仍扫描全部 64 个分块 (对应 1M 上下文)，会带来极其严重的额外开销。

> In DSA layers, query tokens access physical cache pages by scanning logical page tables in 128-page increments (matching TPU vector register lanes). Scanning all 64 chunks (for 1M context) during shorter prompt evaluation creates severe overhead.

<img alt="image15" class="regular-image" src="./images/4a9facd7c1d6.png"/>

*图 5: 1M 上下文下的有界页表遍历 (共 64 个分块，每块 128 页 = 16K Token)。对于一个 150K Token 的请求 (已使用 c = 10 个分块)，有界参数 G = 9 在 2 次迭代 (18 个分块) 后即停止，而无需扫描全部 64 个分块。*

> *Figure 5: Bounded page-table walk at 1M context (64 chunks of 128 pages = 16K tokens each). For a 150K-token request (c = 10 used chunks), bounded G = 9 stops after 2 iterations (18 chunks) instead of scanning all 64.*

该内核利用按因子 $G$ 展开的 $n$ 次循环迭代，将扫描范围限制在活跃分块内：

> The kernel bounds scans to active chunks using $n$ loop iterations unrolled by factor $G$:

<img alt="image16" class="regular-image" src="./images/21b2b72aafa9.png"/>

在追踪编译期 (Trace Time)，运行时会最小化一个周期级解析成本模型：

> At trace time, the runtime minimizes an analytical cycle-level cost model:

<img alt="image2" class="regular-image" src="./images/9b1d8c5d73d7.png"/>

- $F(C) = 1030 + 10 \cdot C$ (DMA 延迟下限；直接从 VMEM 读取时为常数)
- $u \approx 75 \text{ cycles/chunk}$ (执行单元上的 16 通道收集操作)
- $o \approx 100 \text{ cycles/iter}$ (循环分支开销)
- $\text{fixed} \approx 330 \text{ cycles}$

> - $F(C) = 1030 + 10 \cdot C$ (DMA latency floor; constant when read directly from VMEM)
> - $u \approx 75 \text{ cycles/chunk}$ (16-lane gathers on the execution unit)
> - $o \approx 100 \text{ cycles/iter}$ (loop branching overhead)
> - $\text{fixed} \approx 330 \text{ cycles}$

<img alt="image12" class="regular-image" src="./images/7dbea2c5ceed.png"/>

*图 6: 1M 上下文 (C = 64) 下单次调用 `gather_page_ids` 的延迟，对比了朴素展开、有界 G = 1 以及成本模型定界的有界 G = 9 的周期级成本模型预测曲线 (实线) 与实测 TPU 延迟 (圆点)。*

> *Figure 6: Per-call gather_page_ids latency at 1M context (C = 64) comparing the cycle-level cost model (lines) against measured TPU latency (dots) for naive unrolled, bounded G = 1, and cost-model bounded G = 9.*

在 1M 上下文上限条件下，该优化为短上下文 DSA 收集操作实现了 **4.3× 的加速** (每层耗时从 2.13 ms 降至 0.49 ms)。

> This optimization achieves a **4.3× speedup** (2.13 ms down to 0.49 ms per layer) for short-context DSA gathers at 1M limits.

---

### 针对性的 XLA 与 Pallas 算子融合

> ### Targeted XLA & Pallas Fusions

- **预填充：面向 KDA 门控的分解对角 GEMM：** 线性注意力消耗了分块预填充约 33% 的算力。用分解对角 GEMM 和 Hillis-Steele 前缀和替代稠密三角掩码后，未命中缓存的预填充吞吐量提升了 **+8.1%** (从 43.0K 提升至 46.5K Token/s)，端到端吞吐量提升了 **+2.5%**，且没有增加任何额外的 HBM 开销。
- **解码：缓解批次变更即时算子风暴：** 此前，每当有新请求到达或完成退出时，都会注入一个 **15.7 至 20.4 ms 的空闲气泡 (Idle Bubble)**，占解码空闲总时间的约 60%。

> - **Prefill: Factored Diagonal GEMM for KDA Gates:** Linear attention consumes ~33% of chunked prefill compute. Substituting dense triangular masking with a factored diagonal GEMM and Hillis-Steele cumulative sum increased uncached prefill throughput by **+8.1%** (43.0K to 46.5K tok/s) and end-to-end throughput by **+2.5%** with zero additional HBM overhead.
> - **Decode: Mitigating Batch-Change Eager-Op Storms:** Request arrival or retirement previously injected a **15.7 to 20.4 ms idle bubble**, accounting for ~60% of decode idle time.

<img alt="image17" class="regular-image" src="./images/2080e0662c7f.png"/>

*图 7: 在 CPU 上镜像槽位元数据、共享单一池级页表缓存，并将批次变更更新融合进预热编译算子中，从而保持深度为 1 的主机-设备执行重叠。*

> *Figure 7: Mirroring slot metadata on CPU, sharing a single pool-level page-table cache, and fusing batch-change updates into pre-warmed compiled ops preserve depth-1 host-device overlap.*

通过消除主机与设备间的往返通信以及冗余的槽位更新操作，我们将 **p50 和 p90 TTFT 降低了约 ~38%**，**吞吐量提升了 +4.3%**，并将 **交互性提高了 +14%** (1P2D 配置，并发度 112)。

> Eliminating host-to-device round-trips and redundant slot updates lowered **p50 and p90 TTFT by ~38%**, increased **throughput by +4.3%**, and boosted **interactivity by +14%** (1P2D at concurrency 112).

---

## 4. 预填充优化：单机 PP8 为何胜出

> ## 4. Prefill Optimization: The Case for Single-Host PP8

在单台主机包含 4 颗 Ironwood TPU 芯片 (8 个 TensorCore) 的预填充场景中，当总预填充需求超过 300K Token/s 时，**流水线并行 (PP8，每个阶段采用 TP1/EP1)** 的性能大幅超越张量并行/专家并行组合方案。

> For single-host prefill across 4 Ironwood TPU chips (8 TensorCores), **Pipeline Parallelism (PP8 with TP1/EP1 per stage)** vastly outperforms Tensor/Expert Parallelism setups when aggregate prefill demand exceeds 300K tok/s.

<img alt="Table 1" class="regular-image" src="./images/c2faa50f6fa2.png"/>

PP8 绕开了跨核心的 TP 全归约 (All-Reduce) 通信与专家路由开销。在高缓存命中率的智能体场景 (96.5% 缓存命中) 下，PP8 提供了 48K 未命中缓存 Token/s 的计算上限，而 TP8/EP8 仅为 16K，这使得 PP8 能够在低于 50% 的利用率下轻松运行。中间的混合配置 (PP4×TP2、PP2×TP4) 则会因集合通信开销损失 23% 至 50% 的吞吐量。

> PP8 bypasses cross-core TP all-reduces and expert routing overhead. In high-hit-rate agentic regimes (96.5% cache hit), PP8 provides a 48K uncached tok/s compute ceiling compared to 16K for TP8/EP8, running comfortably under 50% utilization. Intermediate hybrid configurations (PP4×TP2, PP2×TP4) lose 23% to 50% throughput due to collective overhead.

### 异步缓冲 P2P 交接

> ### Asynchronous Buffered P2P Hand-off

默认的锁步集合通信会迫使所有流水线阶段等待最慢的那一层 (例如双 DSA 层)。通过用 **异步缓冲点对点 (P2P) 传输** 替换同步屏障，我们成功将各个阶段解耦。

> Default lockstep collective communications force stages to wait for the slowest layer (e.g., dual DSA layers). Replacing synchronous barriers with **asynchronous buffered point-to-point (P2P) transfers** decoupled the stages.

<img alt="image4" class="regular-image" src="./images/3365f0319265.png"/>

*图 8: 异步缓冲 P2P 交接消除了每轮全局流水线同步屏障，提升了原始预填充计算性能与尾部 TTFT 表现。*

> *Figure 8: Asynchronous buffered P2P hand-off eliminates per-round global pipeline barriers, improving raw prefill compute and tail TTFT.*

这一改动使原始未命中缓存的预填充吞吐量提升了 **+4.1% 至 +7.4%**，并将 **p90 TTFT 削减了约 ~14%** (代价是每个 Rank 消耗 1.56 GB HBM)。将异步深度从 1 增加到 4 后，吞吐量进一步提升了 **+1.9%**，**p90 TTFT 降低了 −8.6%**。

> This increased raw uncached prefill by **+4.1% to +7.4%** and cut **p90 TTFT by ~14%** (costing 1.56 GB/rank HBM). Increasing async depth from 1 to 4 added another **+1.9% throughput** and reduced **p90 TTFT by −8.6%**.

### 预填充架构调优经验

> ### Architectural Tuning Lessons for Prefill

| 技术方案 | 实验结果 | 最终结论 |
| :--- | :--- | :--- |
| **层分布切分 (Layer Partitioning)** | 将均匀分配 (6,6,6,6,6,5,5,5) 改为非均匀分配 (7,5,7,5...) 导致 TTFT 恶化高达 +34%，或使 KV 池减少 20.4%。 | **保留均衡分布** |
| **分块大小 (Chunk Sizing)** | 将分块大小从 4096 增加到 8192 Token 导致 Logits 内存溢出 (OOM) 或严重的内存抖动 (吞吐量下降 −44%)。 | **保留 4096 分块大小** |
| **直写式 HiCache (Write-Through HiCache)** | 将 400 个 HBM KDA 槽位与主机内存 (RAM) 直写结合，将预填充容量扩展至 545K–603K Token/s。 | **已采纳** |
| **引导握手 (Bootstrap Handshake)** | 解码主机主动广播就绪信号而非等待贯穿流水线传输，消除了 500+ ms 的停顿。 | **已采纳** |

| Technique | Result | Verdict |
| :--- | :--- | :--- |
| **Layer Partitioning** | Changing uniform (6,6,6,6,6,5,5,5) to unbalanced (7,5,7,5...) degraded TTFT by up to +34% or reduced KV pool by 20.4%. | **Retain balanced distribution** |
| **Chunk Sizing** | Increasing chunk size from 4096 to 8192 tokens resulted in logits OOM or severe RAM thrashing (−44% throughput). | **Retain 4096 chunk size** |
| **Write-Through HiCache** | 400 HBM KDA slots paired with host RAM write-through scaled prefill capacity to 545K–603K tok/s. | **Adopted** |
| **Bootstrap Handshake** | Decode hosts broadcasting ready signals eagerly rather than waiting through pipeline traversal cut 500+ ms stalls. | **Adopted** |

---

## 5. 解码优化：TP8/EP1 结合 8 路 DCP

> ## 5. Decode Optimization: TP8/EP1 with 8-Way DCP

解码阶段的延迟严重受限于内存带宽 (在批次大小低于 96 时，74% 到 80% 的时间受限于权重读取)。通过 **TP8** 将模型参数分布到全部 8 个核心上，可为每个用户会话提供 8× 的聚合 HBM 带宽。

> Decode latency is heavily bound by memory bandwidth (74% to 80% weight-read bounded below batch 96). Distributing model parameters across all 8 cores via **TP8** yields 8× aggregate HBM bandwidth per user session.

### 为何注意力数据并行在智能体场景中会失效

> ### Why Attention-DP Fails in Agentic Regimes

屋顶线解析模型 (Analytical Roofline Model) 表明，通过数据并行 (Data Parallelism, DP，例如 DP4×TP2 或 DP8) 复制注意力层参数，会引入巨大的权重读取开销 (每步每核增加 +3.73 至 +8.70 GiB)。只有当每个工作节点的活跃批次大小超过 **$B \approx 96\text{ 至 }128$ 个请求** 时，这笔开销才能被摊薄。

> Analytical roofline models indicate that replicating attention parameters via Data Parallelism (e.g., DP4×TP2 or DP8) adds significant weight-read overhead (+3.73 to +8.70 GiB/core every step). This cost can only be amortized if the active batch size exceeds **$B \approx 96\text{ to }128$ requests per worker**.

<img alt="image13" class="regular-image" src="./images/d5064c5855ed.png"/>

*图 9: 解析估算的单个 Token 解码步耗时与每个 4 芯片工作节点实时批次大小的关系。在 1M 上下文智能体场景中，实际的实时批次大小 (B = 2 至 29) 远低于 DP4xTP2 反超 TP8/EP1 所需的 B ≈ 96–128 交叉点。*

> *Figure 9: Analytical 1-token decode step time vs. live batch size per 4-chip worker. Actual 1M-context agentic live batch sizes (B = 2 to 29) sit far below the B ≈ 96–128 crossover where DP4xTP2 overtakes TP8/EP1.*

由于智能体工作流有大量时间花在等待工具执行、用户思考时间以及预填充传输上，实时的解码批次大小始终维持在 **$B = 2$ 到 $B = 29$** 之间，这使得注意力数据并行 (Attention-DP) 无法达到摊销平衡点。

> Because agentic workflows spend substantial time waiting for tool executions, user think time, and prefill transfers, live decode batch sizes remain between **$B = 2$ and $B = 29$**, preventing attention-DP from reaching amortization parity.

### 解码布局指南

> ### Decode Layout Guidelines

- **8 路解码上下文并行 (DCP)：** 必须对 MLA KV 缓存和索引键 (Index Keys) 进行完全分片。从 DCP8 退回到无 DCP 会导致每个 Rank 的 KV 数据传输量暴增 8×，从而使吞吐量下降 **−8.7%**，p90 交互性暴跌 **−37%**。
- **选择 EP1 而非更高的 EP：** EP1 避免了跨 Rank 的专家负载不均衡问题，同时在小批次下吞吐量追平 EP2/EP4，并比 EP8 高出 +17%。
- **多机解码 (TP16)：** 由于集合通信延迟更低，单主机 TP8 工作节点的性能优于跨主机分布式的 TP16 配置。

> - **8-Way Decode Context Parallelism (DCP):** Full sharding of MLA KV caches and index keys is required. Dropping from DCP8 to no-DCP degrades throughput by **−8.7%** and p90 interactivity by **−37%** due to 8× higher per-rank KV data transfers.
> - **EP1 Over Higher EP:** EP1 avoids cross-rank expert imbalances while matching EP2/EP4 throughput and outperforming EP8 by +17% at small batch counts.
> - **Multi-Host Decode (TP16):** Single-host TP8 workers outperform distributed multi-host TP16 configurations due to lower collective latency.

---

## 6. P/D 配比调优：容量匹配模型

> ## 6. P/D Ratio Tuning: Capacity Matching Model

集群规模的规划可以简化为在给定的交互性目标下，将 **1 台预填充主机的固定输出上限** 与 **1 台解码主机的吞吐量** 进行匹配：

> Sizing the cluster simplifies to matching the **fixed output ceiling of 1 Prefill host** to the **throughput of 1 Decode host** at a given interactivity target:

$$\text{Optimal Decode Hosts per Prefill Host} = \frac{\text{1P Capacity Ceiling}}{\text{1D Output at Interactivity Target}}$$

<img alt="image8" class="regular-image" src="./images/bf482138cd5e.png"/>

<img alt="image3" class="regular-image" src="./images/e7a0449586ba.png"/>

*图 10: 将 1P 的供给能力 (~545K–603K Token/s) 与不同交互性区间内单台解码主机的需求相匹配，即可确定最优的 P/D 配比。*

> *Figure 10: Matching 1P supply (~545K–603K tok/s) to per-host decode demand across interactivity regimes determines the optimal P/D ratio.*

### 容量匹配指南

> ### Capacity-Matching Guidelines

<img alt="Table 4" class="regular-image" src="./images/1dfc6ddf5f19.png"/>

- **1P1D：** 由于单个解码工作节点过早饱和 (约 ~333K Token/s)，预填充引擎约有 ~40% 的算力处于闲置状态。
- **1P4D：** 会使单台预填充主机过载，导致预填充请求排队积压。
- **2P5D (1:2.5 配比)：** 为中高交互性区间提供了均衡的配置 (在 159.3 交互性下达到 33.3K Token/s/芯片)。

> - **1P1D:** Prefill engine stays ~40% underutilized because a single decode worker saturates early (~333K tok/s).
> - **1P4D:** Overloads the single prefill host, leading to prefill request queueing.
> - **2P5D (1:2.5 ratio):** Provides a balanced configuration for mid-to-high interactivity regimes (33.3K tok/s/chip at 159.3 interactivity).

---

## 7. 超越单机扩展预填充：2P 场景的挑战

> ## 7. Scaling Prefill Beyond One Host: The 2P Challenge

<img alt="image9" class="regular-image" src="./images/bc4dd56aeb4f.png"/>

*图 11: 在 1M 上下文智能体推理场景下，评估的三种双主机 (8 芯片) 预填充架构之间的权衡对比。*

> *Figure 11: Trade-offs across the three 2-host (8-chip) prefill architectures evaluated on 1M-context agentic serving.*

在长上下文智能体工作负载下，将预填充从 4 颗芯片 (1P) 扩展到 8 颗芯片 (2P) 会暴露出严峻的分布式系统挑战。我们评估了三种架构方案：

> Scaling prefill from 4 chips (1P) to 8 chips (2P) under long-context agentic workloads exposes significant distributed systems challenges. We evaluated three architectural approaches:

### 路径 1：独立副本 (2×PP8) 与“缓存切分税”

> ### Path 1: Independent Replicas (2×PP8) & The Cache-Split Tax

在路由层后部署两台独立的 PP8 主机，在 69.0 交互性下可达到 **44,302 Token/s/芯片**，仍低于 1P2D 的 45,481 Token/s/芯片基线。

> Deploying two independent PP8 hosts behind a routing layer reaches **44,302 tok/s/chip at 69.0 interactivity**, remaining below 1P2D's 45,481 tok/s/chip baseline.

<img alt="image6" class="regular-image" src="./images/e437a6fe6440.png"/>

*图 12: 四种 2P3D 路由策略下每台预填充主机的吞吐量表现，对比 1P 上限 (546K–603K Token/s) 与 2P3D 盈亏平衡阈值 (~460K/P)。*

> *Figure 12: Per-prefill-host throughput across four 2P3D routing arms compared against the 1P ceiling (546K–603K tok/s) and the 2P3D breakeven threshold (~460K/P).*

将流量分发到两个相互独立的 RadixCache 会引入结构性的 **~20% 缓存切分税 (Cache-Split Tax)**：
- 将共享的系统提示词 (System Prompts) 和前缀历史记录拆分到两个独立缓存中，会使命中率下降约 ~1%，进而转化为 **未命中缓存的预填充计算量增加 15% 至 20%**。
- 路由算法层面的修补 (如最小负载路由、会话粘性) 虽然能平衡队列负载，却无法挽回物理内存池互不连通所带来的缓存局部性损失。

> Distributing traffic across two discrete RadixCaches introduces a structural **~20% cache-split tax**:
> - Splitting shared system prompts and prefix histories across two independent caches drops hit rates by ~1%, translating to a **15% to 20% increase in uncached prefill compute**.
> - Algorithmic routing fixes (min-load, session stickiness) balance queues but cannot recover the cache locality penalty of disjoint physical memory pools.

---

### 路径 2：单实例双主机 PP16 (1×PP16)

> ### Path 2: Single-Instance 2-Host PP16 (1×PP16)

尽管统一的 16 阶段流水线在合成基准测试中将原始计算速度翻倍 (达到 116K 未命中缓存 Token/s)，但在真实世界的 P/D 吞吐量测试中却骤降至 **22,023 Token/s/芯片** (比 2×PP8 慢了 1.78×)：

1. **流水线不均衡停顿：** 在长上下文执行期间，包含全注意力的层会阻塞那些仅包含线性注意力的流水线阶段。
2. **传输死锁：** 一旦某个阶段遇到网络背压，跨主机的 KV 传输就会阻塞整个统一流水线。
3. **KV 池碎片化：** 硬件张量内存限制将单个 PP16 实例的容量限制在 32M HBM Token (命中率仅为 42.8%，而 2×PP8 可达 76.5%)，导致频繁触发主机 RAM 交换。

> While a unified 16-stage pipeline doubles raw compute speed on synthetic benchmarks (116K uncached tok/s), real-world P/D throughput dropped to **22,023 tok/s/chip** (1.78× slower than 2×PP8):
> 
> 1. **Pipeline Imbalance Stalls:** Layers with full attention stall stages containing only linear attention during long-context execution.
> 2. **Transfer Deadlocks:** Inter-host KV transfers block the unified pipeline if any stage encounters network backpressure.
> 3. **KV Pool Fragmentation:** Hardware tensor limits restrict a single PP16 instance to 32M HBM tokens (42.8% hit rate vs. 76.5% on 2×PP8), driving excessive host RAM swapping.

---

### 路径 3：单实例双主机 PP8×TP2 (1×PP8×TP2)

> ### Path 3: Single-Instance 2-Host PP8×TP2 (1×PP8×TP2)

跨两台主机将 PP8 与 TP2 结合以维持 8 个流水线阶段，结果吞吐量仅为 **18,280 Token/s/芯片 (相比 2×PP8 下降了 −53.4%)**：

> Combining PP8 with TP2 across two hosts to maintain 8 pipeline stages yielded **18,280 tok/s/chip (−53.4% vs. 2×PP8)**:

<img alt="Table 2" class="regular-image" src="./images/33ec334b0161.png"/>

跨主机 TP2 集合通信 (每步 90 次全归约) 与并发的跨主机 KV 传输在芯片间互连 (Inter-Chip Interconnect, ICI) 上直接发生带宽争抢，导致批次延迟从 63.7 ms 翻倍至 134.9 ms。

> Cross-host TP2 collectives (90 all-reduces per step) contend directly with concurrent inter-host KV transfers over the Inter-Chip Interconnect (ICI), doubling batch latency from 63.7 ms to 134.9 ms.

**架构结论：** 使用 **独立的单主机 PP8 预填充实例 (2×PP8)** 进行水平扩展，在性能上以 **1.78× 至 2.15×** 的优势压倒性地胜过统一的跨主机纵向扩展方案 (1×PP16、1×PP8×TP2)。

> 💬 [原文引用 / Original Quote]:
> **Architectural Verdict:** Horizontal scaling using **independent single-host PP8 prefill instances (2×PP8)** decisively outperforms unified cross-host scale-up alternatives (1×PP16, 1×PP8×TP2) by **1.78× to 2.15×**.

---

## 8. 生产环境配置方案与未来方向

> ## 8. Production Recipes & Future Directions

对于在 Ironwood TPU 上进行 GLM-5.3-Flash 的生产环境部署，我们建议将 **单主机 PP8 预填充节点** 与 **单主机 TP8/EP1 解码节点** 配对使用，并按照容量匹配模型的比例进行水平扩展。

> For production deployments of GLM-5.3-Flash on Ironwood TPU, we recommend pairing **single-host PP8 prefill** nodes with **single-host TP8/EP1 decode** nodes, scaling out horizontally using capacity-matched ratios.

<img alt="Table 3" class="regular-image" src="./images/8f78e5b9bec4.png"/>

### 高优先级优化目标

> ### High-Priority Optimization Targets

1. **解码内核融合：** 融合 MLA 投影、归一化层并让 TP8 集合通信与计算重叠，以降低每输出 Token 延迟 (Time-Per-Output-Token, TPOT)。
2. **分布式前缀缓存结构：** 设计跨主机的 RadixCache 共享层，以挽回多 P 架构下约 ~20% 的缓存切分税。
3. **分层 KV 卸载：** 探索由加速器驱动的 NVMe/闪存卸载机制 (类似于 MFlashKV)，在不使主机 RAM 总线饱和的前提下扩展单节点上下文存储容量。
4. **突破 HBM 张量限制：** 解决运行时编译器中单张量 16 GiB 的内存分配限制，从而支持统一的大规模跨主机内存分配。

> 1. **Decode Kernel Fusion:** Fusing MLA projections, normalization layers, and overlapping TP8 collectives to reduce Time-Per-Output-Token (TPOT).
> 2. **Distributed Prefix Cache Fabric:** Designing cross-host RadixCache sharing layers to recover the ~20% multi-P cache-split tax.
> 3. **Tiered KV Offloading:** Exploring accelerator-driven NVMe/flash offloading mechanisms (similar to MFlashKV) to expand single-node context storage without host-RAM bus saturation.
> 4. **HBM Tensor Limits:** Addressing the 16 GiB per-tensor memory allocation limit in the runtime compiler to permit unified large-footprint multi-host allocations.

---

### 致谢

> ### Acknowledgments

*我们感谢 [z.ai](http://z.ai/) 团队开源了 GLM-5.3-Flash 模型。我们同时感谢 Google 与 RadixArk 团队中促成此次部署的所有贡献者：*

> *We thank the [z.ai](http://z.ai/) team for open-sourcing the GLM-5.3-Flash model. We also thank the contributors across Google and RadixArk who enabled this deployment:*

Brian Seung, Celeste Zeng, Chris Chan, Gang Ji, Haolin Fu, Haowen Ning, Harut Movsisyan, Hung-Ming Hsu, Jiries Kaileh, Joey Wang, Jun Niu, Lihao Ran, Linkun Chen, Peng Xu, Qinghan Chen, Richard Liu, Stephen Chen, Wei-Yu Lin, Yijia Jin, Youchuan Hu.

---

### 相关资源

> ### Related Resources

- **将决策模型与 A2UI 结合使用 (Using decision models with A2UI)**  
  ![Using decision models with A2UI](./images/0b90f73457e2.png)  
  *2026 年 12 月 21 日 · 移动端 (Mobile)、Web、教程 (Tutorials)*

- **实践中的自我演化 AI：六种新兴企业级模式 (Self-evolving AI in practice: Six emerging enterprise patterns)**  
  ![Self evolving AI in practice: Six emerging enterprise patterns](./images/a85266b089ea.png)  
  *2026 年 12 月 18 日 · AI、云计算 (Cloud)、案例研究 (Case Studies)*

> - **Using decision models with A2UI**  
>   *Dec 21, 2026 · Mobile, Web, Tutorials*
>
> - **Self-evolving AI in practice: Six emerging enterprise patterns**  
>   *Dec 18, 2026 · AI, Cloud, Case Studies*
