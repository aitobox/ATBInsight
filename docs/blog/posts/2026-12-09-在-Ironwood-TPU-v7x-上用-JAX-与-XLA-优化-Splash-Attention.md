---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-09
hide:
  - navigation
tags:
  - JAX
  - XLA
  - Splash Attention
  - TPU v7x
  - Ironwood
  - 编译器协同设计
title: "在 Ironwood (TPU v7x) 上用 JAX 与 XLA 优化 Splash Attention"
---

# 在 Ironwood (TPU v7x) 上用 JAX 与 XLA 优化 Splash Attention

> # Optimizing Splash Attention with JAX and XLA on Ironwood (TPU v7x)

**发布时间：** 2026 年 12 月 8 日  
**作者团队：**  
* Ignacio Cano (主任软件工程师)
* Farzin Houshmand (高级软件工程师)
* Kumud Bhandari (高级软件工程师)
* Emma Sevastian (主任软件工程师)
* Karthik S. Murthy (主任软件工程师)
* Amit Sabne (资深主任软件工程师)

> **Published:** Dec. 8, 2026  
> **Authors:** 
> * Ignacio Cano (Staff Software Engineer)
> * Farzin Houshmand (Senior Software Engineer)
> * Kumud Bhandari (Senior Software Engineer)
> * Emma Sevastian (Staff Software Engineer)
> * Karthik S. Murthy (Staff Software Engineer)
> * Amit Sabne (Senior Staff Software Engineer)

### 文章背景与核心概要

在现代 AI 加速器上榨干注意力机制的算力潜能，往往意味着要在“底层定制算子内核的极致性能”与“高层软件代码的可移植性”之间艰难权衡。Google 工程团队在第七代芯片 Ironwood (TPU v7x) 上开展了一项极具启发性的编译器协同设计实战：他们完全摒弃手工编写的底层内核，直接基于标准 JAX 原语实现稀疏 FlashAttention——即 Splash Attention，并结合 XLA 编译器的布局约束、算子融合与多级缓存控制旋钮进行五轮深度调优。最终，纯 JAX 实现不仅在 128 头多头注意力工作负载上从最初的 0.36 倍性能反超定制内核达到 1.10 倍，更在涵盖不同序列长度与批大小的 20 项基准测试中拿下了 1.15 倍的几何平均加速比。这项工作有力证明，高可读性、可自动微分的纯 Python/JAX 代码配合精准的编译器指令，同样能够跑出媲美甚至超越专家手写内核的顶尖硬件效率。

---

## 核心摘要

> ## Executive Summary

在现代 AI 加速器上扩展注意力机制的计算规模时，工程师往往需要在“底层硬件特化”与“软件可移植性”之间寻找平衡。为了在 Google Cloud TPU 上压榨出峰值利用率，高度特化的算子内核 (例如基于 Pallas 编写的内核) 能够对底层资源进行直接且精细的控制——包括显式管理存储层级 (如高带宽内存 HBM 到片上向量内存 VMEM 的数据块搬运与暂存区分配)、分块大小选择、指令调度以及异步直接内存访问 (Direct Memory Access, DMA) 流水线。然而，随着各种注意力变体层出不穷 (例如非对称注意力头维度、分组查询注意力、滑动窗口或块稀疏掩码、Logit 软截断，以及多变的批大小与序列长度组合)，编写并持续维护这些底层特化内核不仅极度依赖领域专家知识，还会带来高昂的工程维护成本。

> Scaling attention on modern AI accelerators often involves balancing low-level hardware specialization with software portability. To achieve peak utilization on Google Cloud TPUs, highly specialized kernels (such as those written in Pallas) offer direct, fine-grained control over explicit memory hierarchy management (HBM-to-VMEM block transfers and scratchpad allocation), tile size selection, instruction scheduling, and asynchronous DMA pipelining. However, writing and maintaining low-level specialized kernels requires significant domain expertise and ongoing engineering effort as attention variants proliferate (e.g., asymmetric head dimensions, Grouped Query Attention, sliding-window or block-sparse masks, logit soft capping, and varied batch/sequence regimes).

作为另一种极具吸引力的替代路线，将无内核、符合惯用范式的原生 JAX 写法与针对性的编译器协同设计 (Compiler Codesign) 相结合，既能带来极高的开发生产力，又能交出极具竞争力的性能答卷。通过直接使用标准的 [JAX 原语](https://docs.jax.dev/en/latest/601/jax-primitives.html) (`jnp.einsum`、`lax.fori_loop`、`lax.dynamic_slice`) 来描述 Splash (Sparse Flash，稀疏 FlashAttention) 注意力计算，开发者可以借助一系列声明式控制手段来引导编译器的降级 (Lowering) 与调度过程，例如显式张量内存布局约束 (`with_layout_constraint`)、用户引导的算子融合边界 (`must_fuse_call`)、异步 VMEM 缓冲深度 (`buffering_level`)，以及计算窗口或分块尺寸 (`output_window_bounds, kernel_window_bounds`)。

> As an alternative, a non-kernel, idiomatic JAX approach combined with targeted compiler codesign offers high productivity while delivering competitive performance. By expressing Splash (Sparse Flash) Attention directly in standard [JAX primitives](https://docs.jax.dev/en/latest/601/jax-primitives.html) (`jnp.einsum`, `lax.fori_loop`, `lax.dynamic_slice`), developers can guide compiler lowering and scheduling using declarative controls, such as explicit tensor layout constraints (`with_layout_constraint`), user guided fusion boundaries (`must_fuse_call`), asynchronous VMEM buffering levels (`buffering_level`), and windows or tiles (`output_window_bounds, kernel_window_bounds`).

本文将完整复盘我们在 Ironwood (TPU v7x) 上利用 JAX 和 XLA 优化 Splash Attention 的实战历程。起初，我们在 TPU v7x (Ironwood) 的 128 头多头注意力 (Multi-Head Attention, MHA) 配置上，将无内核的 JAX 实现与业内已知最强的定制 Splash Attention 内核进行对比基准测试。虽然最初的原型性能大幅落后，仅为定制内核的 0.36 倍，但经过多轮编译器协同设计与循环结构重构，我们的运行时间成功反超定制内核，达到其 1.10 倍的速度 (2,691 µs 对比 2,954 µs)。尽管定制内核依然是榨取底层硬件性能久经考验的优秀方案，无内核 JAX 也展现出了作为高生产力替代方案的强大实力。随后，我们将视野从单一形状扩展到包含 20 个配置的完整基准测试集，定位并消除了长序列场景下的性能瓶颈，最终在定制内核基线之上取得了 1.15 倍的几何平均加速比。

> This post walks through our optimization journey of Splash Attention using JAX and XLA on Ironwood (TPU v7x). We began by benchmarking a non-kernel JAX implementation against the best-known specialized Splash Attention kernel on a 128-head MHA configuration on TPU v7x (Ironwood). While initial prototypes lagged significantly at 0.36x of the custom kernel’s performance, iterative compiler co-design and loop restructurings boosted runtime to 1.10x faster than the custom kernel (2,691 µs vs. 2,954 µs). While custom kernels are an excellent, battle-tested solution for extracting low-level hardware performance, non-kernel JAX serves as a compelling, high-productivity alternative. Moving beyond a single shape to a broader suite of 20 benchmark configurations, we identified and eliminated bottlenecks on longer sequences, ultimately reaching a 1.15x geometric mean speedup over the custom kernel baseline.

---

## 1. 技术背景：Splash Attention 原理解析

> ## 1. Background: (Splash) Attention

标准的自注意力机制会在长度为 $S$ 的序列上计算查询张量 (Query, Q) 与键张量 (Key, K) 之间的两两内积，其计算复杂度和显存开销均随序列长度呈平方级增长 ($O(S^2)$)。如果在高带宽内存 (High Bandwidth Memory, HBM) 中直接将完整的 $S \times S$ 注意力得分矩阵物化落盘，就会造成极其严重的内存带宽与容量瓶颈。

> Standard self attention computes pairwise dot products between Query (Q) and Key (K) tensors across sequence length $S$, scaling quadratically in both compute and memory ($O(S^2)$). Materializing the full $S \times S$ attention score matrix in High Bandwidth Memory (HBM) creates a severe memory bandwidth and capacity bottleneck.

**FlashAttention** 巧妙地化解了这一难题：它将 Q、K 和值张量 (Value, V) 切分为能够装入片上静态随机存取存储器 SRAM (在 TPU 上即 VMEM) 的小分块 (Tile)，并在各个分块之间持续维护动态更新的 Softmax 统计量，从而彻底省去了把中间得分矩阵写回 HBM 的步骤。**Splash Attention** (Sparse Flash Attention) 则在此分块框架的基础上更进一步，充分利用结构化块稀疏性 (例如自回归因果掩码或文档边界分段掩码) 来削减无效计算：

> **FlashAttention** resolves this by partitioning Q, K, and Value (V) tensors into tiles that fit inside on chip SRAM (VMEM on TPU) and maintaining running softmax statistics across blocks without writing intermediate score matrices to HBM. **Splash Attention** (Sparse Flash Attention) extends this tiled formulation to exploit structured block sparsity, such as causal autoregressive masks or document boundary segment masks:

* **块稀疏分块 (Block Sparse Tiling)：** 将长度分别为 $S_q$ 和 $S_{kv}$ 的序列切分为形状为 $B_q \times B_{kv}$ 的微块 (例如 1024 × 1024 或 2048 × 2048)。通过一个块级谓词函数判断第 $(i, j)$ 个块中是否包含任何有效的注意力权重。对于被完全遮蔽的区域 (例如在因果掩码下满足 $j \cdot B_{kv} \ge (i + 1) \cdot B_q$ 的严格上三角块)，系统会直接跳过，不予计算。
* **在线 Softmax 递推 (Online Softmax Recurrence)：** 对于每一个激活的查询块 $i$ 和键值块 $j$，算法先计算未缩放的注意力得分 $S_{ij} = Q_i K_j^T$，随后按顺序更新三个运行状态张量：

> * **Block Sparse Tiling:** Sequences of length $S_q$ and $S_{kv}$ are partitioned into microblocks of shape $B_q \times B_{kv}$ (for example, 1024 × 1024 or 2048 × 2048). A block level predicate evaluates whether block $(i, j)$ contains any active attention weights. Blocks that are completely masked out (such as strictly upper triangular regions where $j \cdot B_{kv} \ge (i + 1) \cdot B_q$ under a causal mask) are skipped entirely.
> * **Online Softmax Recurrence:** For each active query block $i$ and key value block $j$, the algorithm computes unscaled attention logits $S_{ij} = Q_i K_j^T$ and updates three running state tensors:

### 滑动行最大值

> ### _Running Row Maximum:_

![Screenshot 2026-12-03 at 3.11.30 PM](./images/d877c4c9a9fc.png)

### 未归一化指数权重与局部行和

> ### _Unnormalized Exponential Weights & Local Row Sum:_

![Screenshot 2026-12-03 at 3.11.40 PM](./images/32b16220916e.png)

### 归一化系数重缩放与部分输出累加

> ### _Rescaled Normalizer & Partial Output Accumulation:_

在累加当前块的贡献之前，无论是当前累计的归一化因子 $\ell_i^{\text{old}}$，还是此前已经累加好的部分输出 $O_i^{\text{old}}$，都需要乘以重缩放系数 $\exp(m_i^{\text{old}} - m_i^{\text{new}})$，以对齐更新后的行最大值 $m_i^{\text{new}}$：

> Both the running normalizer $\ell_i^{\text{old}}$ and the previously accumulated partial output $O_i^{\text{old}}$ are rescaled by $\exp(m_i^{\text{old}} - m_i^{\text{new}})$ to account for the updated row maximum $m_i^{\text{new}}$ before accumulating the current block's contribution:

![Screenshot 2026-12-03 at 3.11.48 PM](./images/3b6f33c52a26.png)

当查询块 $i$ 对应的所有有效键值块 $j$ 都处理完毕后，只需将最终累加的输出除以最终的滑动行和即可完成归一化：

> Once all active key-value blocks $j$ for query block $i$ have been processed, the accumulated output is normalized by the final running row sum:

![Screenshot 2026-12-03 at 3.11.56 PM](./images/52637fce5e45.png)

---

## 2. Ironwood (TPU v7x) 上的工作负载优化历程

> ## 2. Workload Optimization Journey on Ironwood (TPU v7x)

我们的优化战役聚焦于单颗 Ironwood 芯片上的 Splash 前向注意力 (Splash Forward Attention) 计算。我们特意挑选了一个带有因果掩码 (Causal Mask) 的 MHA 配置 (`batch_size=1`, `q_seq_len=4096`, `kv_seq_len=4096`, `block_q=1024`, `block_kv=1024`) 来对 XLA 的降级流水线进行极限压力测试：该配置拥有 128 个查询头和键值头 (`num_q_heads=128, num_kv_heads=128`)，且采用非对称头维度 (`qk_head_dim=192, v_head_dim=128`)，这些维度恰好低于矩阵乘法单元 (Matrix Multiply Unit, MXU) 原生的 256×256 硬件分块边界，因此会对内存布局转换、作用域受限的 VMEM 分块调度以及内存带宽造成巨大的压力。

> We launched our optimization campaign focusing on Splash Forward Attention on Ironwood on a single chip. We chose a Multi-Head Attention (MHA) configuration with a causal mask (`batch_size=1`, `q_seq_len=4096`, `kv_seq_len=4096`, `block_q=1024`, `block_kv=1024`) designed to stress-test XLA's lowering pipeline: with 128 query and KV heads (`num_q_heads=128, num_kv_heads=128`) and asymmetric dimensions (`qk_head_dim=192, v_head_dim=128`) falling below the native 256×256 MXU tile boundaries, it creates pressure on layout transformations, scoped VMEM tiling, and memory bandwidth.

下面，我们将依次拆解五轮迭代优化策略，看看它们如何将最初的 JAX 实现从定制内核性能的 **0.36 倍** 一路推进到 **1.10 倍**。

> Below we describe the five iterative optimizations that took our initial JAX implementation from **0.36x** to **1.10x** of the custom kernel.

![Screenshot 2026-12-08 at 9.36.13 AM](./images/3173c27972a2.png)

*Ironwood (TPU v7x) 上 MHA 配置的加速比演进趋势：相对速度 (定制内核耗时 / JAX 耗时，数值越高越好；1.00x 虚线代表与定制内核性能打平)。*

> *MHA Config Speedup Progression on Ironwood (TPU v7x): Relative Speed (Custom Kernel Time / JAX Time, higher is better; 1.00x dashed line marks parity).*

### 第一步：将 `dynamic_slice` 下沉至内层循环 (0.36x -> 0.72x)

> ### Step 1: Sinking dynamic_slice into the Inner Loop (0.36x -> 0.72x)

在 Splash Attention 的循环逻辑中，我们在每一步 $(i, j)$ 上调用 [`jax.lax.dynamic_slice_in_dim`](https://docs.jax.dev/en/latest/_autosummary/jax.lax.dynamic_slice_in_dim.html)，从 HBM 中的完整序列张量里截取当前活跃的查询块 $Q_i$ (位于偏移量 `i * block_q`，长度为 `block_q`) 以及键值块 $K_j, V_j$ (位于偏移量 `j * block_kv`，长度为 `block_kv`)。在理想情况下，一个 `dynamic-slice` 操作在额外内存拷贝开销方面应该是完全“零成本”的：XLA 应当能够直接把切片操作融合进下游消费该数据的矩阵乘法中，让硬件 DMA 引擎只需调整 HBM 读取起始地址，便能把目标数据块一步到位地搬运进 VMEM。

> In our Splash Attention loop, we use [`jax.lax.dynamic_slice_in_dim`](https://docs.jax.dev/en/latest/_autosummary/jax.lax.dynamic_slice_in_dim.html) at each step $(i, j)$ to fetch the active query block $Q_i$ (of length `block_q` at offset `i * block_q`) and key-value blocks $K_j, V_j$ (of length `block_kv` at offset `j * block_kv`) from the full-sequence tensors in HBM. Ideally, a `dynamic-slice` should be completely "free" in terms of extra memory copies: XLA should fuse the slice directly into the consumer matrix multiplication so the hardware DMA engine simply adjusts its starting HBM read address to fetch only the required block straight into VMEM.

然而，在最初的无内核 JAX 实现中，总运行时间高达 `8,196 us`，而定制内核仅需 `2,954 us` (**0.36 倍**性能比)：

> However, in our initial non-kernel JAX implementation, runtime was `8,196 us` compared to `2,954 us` for the custom kernel (**0.36x** ratio):

* **第一性原理诊断：** 通过检查 [Xprof](https://github.com/openxla/xprof) 硬件性能追踪报告，我们发现了海量的内存流量与大量独立执行的拷贝操作。由于对 $K_j$ 和 $V_j$ 的 `jax.lax.dynamic_slice_in_dim` 调用放在了外层循环中，而对 $Q_i$ 的切片又位于内层注意力计算函数之外 (该函数还被条件掩码检查所包裹)，XLA 无法跨越循环边界和条件分支边界将这些切片融合进下游的 `jnp.einsum` 张量缩并中。结果，XLA 只好把动态切片当作独立算子来执行——先从 HBM 读取每个分块，分配一块新内存将切片后的中间张量写回 HBM，紧接着矩阵乘法再从 HBM 重新读取一遍；与此同时，严苛的入口参数布局约束还诱发了额外的全张量布局拷贝。
* **工程修复与成效：** 通过编译器协同设计，我们改进了 XLA，放宽了入口参数布局约束的传播方式；同时在 JAX 代码侧，我们将 `dynamic_slice_in_dim` 指令直接下沉到 `compute_attention_block` 内部，紧贴着 `jnp.einsum` 缩并操作之前执行。算法实现与编译器两端的双管齐下，让 XLA 成功将动态切片的地址计算直接融合进了矩阵乘法的输入操作数中——把切片彻底转化为从 HBM 到 VMEM 的零拷贝窗口化 DMA 读取，既无需物化中间张量，也消除了冗余的布局拷贝。运行时间一举从 `8,196 us` 锐减至 **`4,090 us`**，实现了 **2.00 倍的加速**，使相对性能比从 **0.36x 翻倍提升至 0.72x**。

> * **First Principles Diagnosis:** Inspecting the [Xprof](https://github.com/openxla/xprof) hardware trace revealed massive memory traffic and standalone copy operations. Because the `jax.lax.dynamic_slice_in_dim` calls for $K_j$ and $V_j$ were placed in the outer loop and $Q_i$ was sliced outside the inner attention compute function (which was guarded by a conditional mask check), XLA could not fuse the slices into the consumer `jnp.einsum` contractions across loop and conditional boundaries. Instead, XLA executed the dynamic slices as standalone operations—reading each tile from HBM and materializing a newly allocated sliced intermediate tensor back to HBM before the matmul read it again—while strict entry parameter layout constraints triggered additional full-tensor layout copies.
> * **Engineering Fix & Impact:** Through compiler co-design, we improved XLA to relax how entry parameter layout constraints are propagated, while sinking the `dynamic_slice_in_dim` instructions in JAX directly into `compute_attention_block` immediately preceding the `jnp.einsum` contractions. Together, these implementation and compiler improvements enabled XLA to fuse the dynamic slice addressing directly into the producer operands of the matrix multiplications—turning the slices into zero-copy windowed DMA reads from HBM into VMEM without materializing intermediate tensors or inserting redundant layout copies. Runtime dropped from `8,196 us` to **`4,090 us`**, a **2.00x speedup** that doubled our performance ratio from **0.36x to 0.72x**.

```python
def outer_loop_body(j, carried):
  output, l, m = carried
  # BEFORE: Slicing K and V outside the inner loop forced HBM materialization
  # k_j_slice = jax.lax.dynamic_slice_in_dim(k, j * block_kv, block_kv, axis=-2)
  # v_j_slice = jax.lax.dynamic_slice_in_dim(v, j * block_kv, block_kv, axis=-2)


  def inner_loop_body(i, carried_inner):
    output, l, m = carried_inner
    # BEFORE: Slicing Q outside compute_attention_block prevented fusion
    # q_slice = jax.lax.dynamic_slice_in_dim(q, i * block_q, block_q, axis=-2)


    def compute_attention_block(output, l, m):
      ...
      # AFTER: Sink dynamic slices directly before the einsum so XLA fuses them
      k_j_slice = jax.lax.dynamic_slice_in_dim(k, j * block_kv, block_kv, axis=-2)
      v_j_slice = jax.lax.dynamic_slice_in_dim(v, j * block_kv, block_kv, axis=-2)
      q_slice = jax.lax.dynamic_slice_in_dim(q, i * block_q, block_q, axis=-2)


      s_i_j_dup = jnp.einsum(
          "bxhqc,bxkc->bxhqk", q_slice, k_j_slice, preferred_element_type=data_type
      )
      ...
```

### 第二步：通过声明式布局约束消除跨通道单元 (XLU) 洗牌 (0.72x -> 0.83x)

> ### Step 2: Eliminating Cross Lane Unit (XLU) Shuffling via Declarative Layout Constraints (0.72x -> 0.83x)

在 XLA 中，张量的**形状 (Shape)** 定义了其逻辑维度 (例如 `[rows, cols]`)，而[**布局 (Layout)**](https://openxla.org/xla/shapes#layout) 则通过维度排列顺序 (在 XLA 中称为 `minor_to_major`，在 JAX 的 `Layout` API 中称为 `major_to_minor`) 来指定这些逻辑元素在线性物理内存中的排布次序。**最内层维度 (most-minor)** 的元素在物理内存中是连续存放的，而**最外层维度 (most-major)** 则具有最大的内存步长。以一个形状为 `[2, 3]` 的二维矩阵为例：

> In XLA, a tensor's **shape** defines its logical dimensions (e.g., `[rows, cols]`), while its [**layout**](https://openxla.org/xla/shapes#layout) specifies how those logical elements are ordered in linear physical memory via a dimension ordering (`minor_to_major` in XLA, or `major_to_minor` in JAX's `Layout` API). The **most-minor** dimension is the one whose elements are laid out contiguously in memory, while the **most-major** dimension has the largest stride. For example, for a 2D matrix of shape `[2, 3]`:

* **行优先 (`major_to_minor=(0, 1)`)：** 第 1 维 (列) 是最内层维度，因此同一行内的元素在内存中连续排布：`[a00, a01, a02, a10, a11, a12]`。
* **列优先 (`major_to_minor=(1, 0)`)：** 第 `0` 维 (行) 是最内层维度，因此同一列内的元素在内存中连续排布：`[a00, a10, a01, a11, a02, a12]`。

> * **Row-major (`major_to_minor=(0, 1)`):** Dimension 1 (columns) is most-minor, so elements within the same row are contiguous in memory: `[a00, a01, a02, a10, a11, a12]`.
> * **Column-major (`major_to_minor=(1, 0)`):** Dimension `0` (rows) is most-minor, so elements within the same column are contiguous in memory: `[a00, a10, a01, a11, a02, a12]`.

在 TPU 上，物理布局直接决定了张量维度如何映射到二维向量寄存器 (`8 个子通道 sublanes × 128 个通道 lanes`，其中最内层维度横跨 128 个通道，次内层维度横跨 8 个子通道) 以及如何送入 256×256 的 MXU。一旦前后两个操作对于“哪个维度处于最内层”意见不一，编译器就不得不插入跨通道转置操作——这类操作由跨通道单元 (Cross Lane Unit, XLU) 执行，往往会演变成严重的性能瓶颈。

> On TPUs, physical layout directly dictates how tensor dimensions map onto 2D vector registers (`8 sublanes × 128 lanes`, where the most-minor dimension maps across the 128 lanes and the second-most-minor maps across the 8 sublanes) and into the 256×256 Matrix Multiply Unit (MXU). When two operations disagree on which dimension is most-minor, the compiler must insert cross-lane transposes, which execute on the Cross Lane Unit (XLU) and can become a major bottleneck.

对 `4,090 us` 版本的性能剖析，精准定位出了内层循环里的一个关键瓶颈：

> Profiling the `4,090 us` implementation exposed a key bottleneck inside the inner loop:

* **$P_{ij} \times V_j$ 中的跨通道洗牌：** XLA 针对 TPU MXU 上的矩阵乘法降级准备了多种截然不同的代码生成策略，其中一些策略比另一些更加高效。编译器会根据输入和输出张量中究竟是哪一类逻辑维度 (批维度、缩并维度还是非缩并特征维度) 占据最内层物理维度，来挑选对应的策略。在默认张量布局下，$P_{ij} \times V_j$ 缩并输出的 5 维张量 (`bxhqc`，各维度依次为 `[batch, kv_heads, q_groups, block_q, head_dim]`) 将头维度 (`c`，第 4 轴) 而非查询维度 (`q`，第 3 轴) 放在了最内层物理位置。这直接诱使 XLA 选了一条需要在每个分块上通过 **XLU** 执行跨通道数据转置的低效降级路径。检查 Xprof 追踪记录也证实了该缩并步骤期间 XLU 的利用率居高不下。
* **工程修复与成效：** 我们在 JAX 中为 $P_{ij} \times V_j$ 的输出加上了一行声明式布局约束 (`major_to_minor=(0, 1, 2, 4, 3)`，将第 3 轴和第 4 轴对调，使 `q` 成为最内层维度)：

> * **Cross Lane Shuffling in $P_{ij} \times V_j$:** XLA has several distinct code-generation strategies for lowering matrix multiplications onto the TPU MXU—some more optimal than others—selected based on which logical dimensions (batch, contracting, or non-contracting features) occupy the most-minor physical dimensions of the input and output tensors. Under default tensor layouts, the 5D output of the $P_{ij} \times V_j$ contraction (`bxhqc`, with dimensions `[batch, kv_heads, q_groups, block_q, head_dim]`) had its head dimension (`c`, axis 4) rather than its query dimension (`q`, axis 3) in the most-minor physical position. This caused XLA to pick a lowering strategy that transposed data across lanes via the **XLU** on every tile. Inspecting the Xprof trace confirmed heavy XLU utilization during this contraction.
> * **Engineering Fix & Impact:** We applied a single declarative layout constraint in JAX (`major_to_minor=(0, 1, 2, 4, 3)`, swapping axes 3 and 4 so `q` is most-minor) to the $P_{ij} \times V_j$ output:

```python
from jax.experimental import layout
DLL = layout.Layout


# Contract attention probabilities with Value block
pv = jnp.einsum(
    "bxhqk,bxkc->bxhqc",
    p_i_j,
    v_j_slice,
    preferred_element_type=data_type,
)
# Align the output physical dimension ordering (placing `q` most-minor) so XLA
# selects a direct matmul lowering strategy that avoids XLU transposes
pv = layout.with_layout_constraint(
    pv, DLL(major_to_minor=(0, 1, 2, 4, 3))
)
```

强制指定 `major_to_minor=(0, 1, 2, 4, 3)` 恰好契合了 XLA 直接 (无转置) 矩阵乘法代码生成策略所期望的布局，从而在 Xprof 中大幅压低了 XLU 占用率，将延迟从 `4,090 us` 削减至 **`3,565 us`** (**1.15 倍加速**，与定制内核的性能比提升至 **0.83x**)。

> Forcing `major_to_minor=(0, 1, 2, 4, 3)` matched the layout expected by XLA's direct (transpose-free) matmul code-generation strategy, significantly reducing XLU usage in Xprof and cutting latency from `4,090 us` to **`3,565 us`** (**1.15x speedup**, bringing the ratio vs. the custom kernel to **0.83x**).

### 用户引导的算子融合 (`must_fuse_call`)、窗口 (分块) 与缓冲深度

> ### User-Guided Fusions (`must_fuse_call`), Windows (Tiles), and Buffering Levels

在标准 JAX 语义中，其实并不存在显式的“算子融合 (Fusion)”概念；算子融合是 XLA 在编译期间自动完成的，它将一组能够直接在片上协同执行的操作打包在一起，避免把中间结果反复写回 HBM。不过，我们最近通过 [`@must_fuse_call`](https://docs.jax.dev/en/latest/jax.experimental.xla_metadata.html#jax.experimental.xla_metadata.must_fuse_call) 注解引入了**用户引导的算子融合**机制，让开发者能够显式指示 XLA 将特定一组指令融合在一起，并针对该融合区域配置底层降级参数。

> In standard JAX, there is no explicit concept of a "fusion"; fusions are formed automatically by XLA during compilation to group operations that execute together on chip without writing intermediate results back to HBM. However, we recently introduced **user-guided fusions** via [`@must_fuse_call`](https://docs.jax.dev/en/latest/jax.experimental.xla_metadata.html#jax.experimental.xla_metadata.must_fuse_call) annotations, allowing developers to explicitly instruct XLA to fuse a specific group of instructions together and configure low-level lowering parameters on that fused region.

一旦形成算子融合，XLA 在片上 SRAM (VMEM) 中分阶段调度执行的过程主要由两个核心参数掌控：

> Once a fusion is formed, two key parameters govern how XLA stages and schedules its execution in on-chip SRAM (VMEM):

* **窗口 / 分块尺寸 (Windows / Tile Sizes)：** 由于完整的输入和输出张量无法一次性全部塞进 VMEM，XLA 会把一个融合算子的**输入和输出张量**切分成更小的 VMEM 分块——在 XLA 术语中称为**窗口 (Windows)**——然后循环遍历这些窗口，每次仅从 HBM 向 VMEM 搬运一个窗口的张量数据，交由 MXU 和向量处理单元 (Vector Processing Unit, VPU) 执行。对于一个融合后的矩阵乘法，其分块空间共有两个自由度：只要我们指定了**矩阵乘法输出**的分块尺寸 (`output_window_bounds`) 和**权重 (右操作数 RHS)** 的分块尺寸 (`kernel_window_bounds`)，**激活值 (左操作数 LHS)** 所需的分块尺寸也就随之唯一确定了。
* **缓冲深度 (`buffering_level`)：** 当 XLA 连续遍历融合算子的各个窗口时，它会利用异步 DMA 传输，在 TensorCore 计算当前窗口的同时，提前把后续窗口从 HBM 预取到 VMEM 中。`buffering_level` 控制着为每个操作数分配多少个轮转使用的 VMEM 暂存缓冲区 (例如双缓冲、三缓冲乃至五缓冲)，从而将 HBM 内存传输延迟隐藏在计算耗时背后。

> * **Windows (Tile Sizes):** Because full inputs and output tensors do not fit in VMEM all at once, XLA partitions a fusion's **inputs and output tensors** into smaller VMEM tiles—referred to in XLA as **windows**—and loops over them, transferring one window of tensor data at a time from HBM to VMEM for execution on the MXU and VPU. For a fused matrix multiplication, the tiling space has two degrees of freedom: once we specify the tile size for the **matmul output** (`output_window_bounds`) and the tile size for the **weights (RHS)** operand (`kernel_window_bounds`), the required tile size for the **activations (LHS)** operand is uniquely determined.
> * **Buffering Levels (`buffering_level`):** As XLA loops over consecutive windows of a fusion, it uses asynchronous DMA transfers to prefetch upcoming windows from HBM into VMEM while the TensorCore computes on the current window. The `buffering_level` controls how many rotating VMEM staging buffers are allocated per operand (e.g., double buffering vs. triple or quintuple buffering) to hide HBM memory transfer latency behind compute.

虽然 XLA 的代价模型利用了先进的启发式算法为每个融合块挑选默认窗口尺寸和缓冲深度，但在面对复杂的注意力张量形状时，这些启发式策略有时难免失灵。在 `@must_fuse_call` 中将 `buffering_level` 和窗口边界作为可调旋钮开放出来，直接解锁了接下来的两步关键优化。

> While XLA's cost model uses advanced heuristics to select default window sizes and buffering levels for every fusion, those heuristics can sometimes fall short on complex attention shapes. Exposing both `buffering_level` and window bounds as configuration knobs on `@must_fuse_call` unlocked the next two optimization steps.

### 第三步：异步 VMEM 多重缓冲 (0.83x -> 0.86x)

> ### Step 3: Asynchronous VMEM Multi Buffering (0.83x -> 0.86x)

即便在第二步中采用了更优的矩阵乘法降级策略，Xprof 追踪结果仍显示 TensorCore 在连续循环窗口切换时，会被 HBM 到 VMEM 的 DMA 传输拖慢而出现停顿。

> Even with optimal matmul lowering from Step 2, Xprof traces showed the TensorCore stalling on HBM-to-VMEM DMA transfers between consecutive loop windows.

* **工程修复与成效：** 借助 `@must_fuse_call`，我们将算子融合的缓冲深度提高到 `buffering_level=3` (三缓冲)，指示 XLA 为每个操作数分配三个轮转 VMEM 暂存缓冲区，让窗口 $w + 1$ 和 $w + 2$ 的异步 DMA 预取与窗口 $w$ 上的 MXU 计算充分重叠。在我们调优的目标配置上，延迟从 `3,565 us` 进一步降至 **`3,424 us`** (对比定制内核的 `2,954 us`，性能比达到 **0.86x**)。

> * **Engineering Fix & Impact:** Using `@must_fuse_call`, we increased the fusion buffering depth to `buffering_level=3` (triple buffering), instructing XLA to allocate three rotating VMEM staging buffers per operand and overlap asynchronous DMA prefetches for windows $w + 1$ and $w + 2$ with MXU execution on window $w$. Latency on the configuration we tuned for dropped from `3,565 us` to **`3,424 us`** (**0.86x** ratio vs. the custom kernel at `2,954 us`).

### 第四步：调优融合窗口与分块尺寸 (0.86x -> 0.91x)

> ### Step 4: Tuning Fusion Windows / Tiles (0.86x -> 0.91x)

接下来，我们用 `@must_fuse_call` 将注意力计算块中的各个逻辑阶段分别包裹起来，并对融合后的缩并算子遍历搜索候选的 `output_window_bounds` 与 `kernel_window_bounds` 组合，寻找比 XLA 默认代价模型更能平衡 VMEM 占用率与 MXU 利用率的分块尺寸。

> Next, we wrapped each logical phase of the attention block in `@must_fuse_call` and swept candidate `output_window_bounds` and `kernel_window_bounds` across the fused contractions to find tile sizes that better balanced VMEM occupancy and MXU utilization than XLA's default cost-model choices.

* **工程修复与成效：** 将表现最佳的窗口边界配置应用到这个三融合块 (3-fusion) 实现后，JAX 的运行时间从 `3,424 us` 缩短至 **`3,263 us`** (定制内核为 `2,954 us`)，性能比攀升至 **0.91x** (**累计实现 2.51 倍加速**)。

> * **Engineering Fix & Impact:** Applying the best-performing window bounds to the 3-fusion implementation reduced JAX runtime from `3,424 us` to **`3,263 us`** vs. `2,954 us` for the custom kernel, reaching **0.91x** (**2.51x cumulative speedup**).

### 第五步：算法重构与融合精简 (0.91x -> 1.10x)

> ### Step 5: Algorithmic & Fusion Refinements (0.91x -> 1.10x)

达到 `0.91x` 时，这套三融合块实现中仅存的最大开销在于 $Q_i K_j^T$ 缩并被重复计算了一次：为了避免在“求行最大值归约”和“指数运算”之间把完整的 `[B, H_kv, G, block_q, block_kv]` 注意力得分矩阵 $S_{ij}$ 物化写回 HBM，代码实际上将 $Q_i K_j^T$ 算了**两遍**——第一遍在首个融合块里用来算出 $m_{ij} = \max_k(S_{ij})$，第二遍则在下一个融合块里重新算出 $S_{ij}$ 以计算 $P_{ij} = \exp(S_{ij} - m_{ij})$。

> At `0.91x`, the main remaining overhead in our 3-fusion implementation was a duplicated $Q_i K_j^T$ contraction: to avoid materializing the full `[B, H_kv, G, block_q, block_kv]` attention score matrix $S_{ij}$ in HBM between the row-maximum reduction and the exponential, the implementation computed $Q_i K_j^T$ **twice**—once in the first fusion to compute $m_{ij} = \max_k(S_{ij})$, and a second time in the next fusion to compute $P_{ij} = \exp(S_{ij} - m_{ij})$.

为了填平最后这一段差距并反超定制内核，我们围绕算法结构展开了多轮迭代探索，在 TPU 硬件上实测基准性能，并结合 Xprof 追踪逐帧分析。得益于整个实现是用标准高层 JAX 编写的，我们能够极为敏捷地尝试各种非平凡的数学变换与融合结构调整：

> To close the remaining gap and push our implementation past the custom kernel, we iteratively explored algorithmic restructurings, benchmarked them on TPU hardware, and inspected Xprof traces. Because the implementation is written in standard high-level JAX, we could rapidly iterate on non-trivial mathematical and fusion transformations:

* **消除重复的 $Q_i K_j^T$ 矩阵乘 (单遍扫描 QK)：** 我们不再傻等当前块的精确行最大值 $m_{ij}$ 出炉后才做指数运算，而是重构了 Softmax 递推公式——改用分块前已知的参考值先对 Logits 进行缩放 (并辅以快速数值回退保护机制防止溢出)，同时将滑动重缩放操作重新调度到融合块外部执行。这一巧妙改动将原本两个独立的 $Q_i K_j^T$ 融合块合并为**单个融合通道**，一次性协同算出概率矩阵 $P_{ij}$、行最大值 $m_{ij}$ 和行和 $\ell_{ij}$。
* **因果对角线特化路径 (Causal Diagonal Specialization)：** 将严格位于因果掩码对角线下方的分块拆分成一条无掩码快速通道，从而省去了在完全无需遮蔽的数据块上做多余的掩码切片和逐元素掩码乘法。
* **更深度的多重缓冲 (`buffering_level=5`)：** 把轻量级的标量重缩放因子提到 $P_{ij} \times V_j$ 融合块外部之后，显著缓解了融合块内部的 VMEM 生命周期寄存器压力，进而解锁了五重异步 DMA 缓冲 (`buffering_level=5`)。

> * **Eliminating the Duplicate $Q_i K_j^T$ Matmul (Single-Pass QK):** Instead of waiting for the current block's exact row maximum $m_{ij}$ before exponentiating, we restructured the softmax recurrence to scale logits relative to a pre-block reference value (with a fast numerical fallback guard) and reschedule the running rescaling outside the fusion. This collapsed the two $Q_i K_j^T$ fusions into a **single fused pass** that computes the probabilities $P_{ij}$, row maximum $m_{ij}$, and row sum $\ell_{ij}$ together.
> * **Causal Diagonal Specialization:** Splitting blocks strictly below the causal diagonal into an unmasked fast path avoided unnecessary mask slicing and element-wise masking on fully unmasked blocks.
> * **Deeper Multi-Buffering (`buffering_level=5`):** Hoisting lightweight scalar rescaling factors outside the $P_{ij} \times V_j$ fusion reduced VMEM live-range pressure inside the fusion, unlocking quintuple asynchronous DMA buffering (`buffering_level=5`).

上述算法重构与融合精简的组合拳，将目标配置下无内核 JAX 实现的运行时间从 `3,263 us` 一举压低到 **`2,691 us`** (对比定制内核的 `2,954 us`)，不仅突破了 `0.91x` 的瓶颈，更实现了**相对定制内核 1.10 倍的反超加速** (相较初始的无内核 JAX 基线，累计加速高达 **3.05 倍**)。

> Together, these algorithmic and fusion improvements cut non-kernel JAX runtime on the configuration we tuned for from `3,263 us` down to **`2,691 us`** vs. `2,954 us` for the custom kernel, boosting our `0.91x` into a **1.10x speedup over the custom kernel** (a **3.05x cumulative speedup** over our initial non-kernel JAX baseline).

目前，这些优化成果中的许多改进已经合入上游开源项目 [MaxText](https://github.com/AI-Hypercomputer/maxtext)。

> Many of these optimizations have been upstreamed to [MaxText](https://github.com/AI-Hypercomputer/maxtext).

---

## 3. 跨配置泛化能力验证：扩展至 20 项注意力基准测试

> ## 3. Generalizing Across Configurations: Scaling to 20 Attention Benchmarks

在单个锚点配置上取得优异成绩后，一个很自然的问题随之浮现：**这套 JAX + XLA 协同设计方案在更广泛的批大小、注意力头数、头维度以及序列长度组合下，泛化能力究竟如何？**

> Optimizing our implementation for a single anchor configuration raised a natural question: **how well does this JAX + XLA codesign approach generalize across a broader range of batch sizes, head counts, head dimensions, and sequence lengths?**

为了找到答案，我们在 **Ironwood (TPU v7x)** 上针对**采用因果掩码的 20 项基准测试配置**开展了全面评测。测试矩阵覆盖批大小 $b \in \{1, 2, 4, 8, 16, 32, 512\}$、序列长度 $s \in \{512, 1024 \text{ (1k)}, 2048 \text{ (2k)}, 4096 \text{ (4k)}, 8192 \text{ (8k)}, 16384 \text{ (16k)}\}$、查询/键值头数 $h \in \{8, 16, 32\}$ (同时涵盖多头注意力 MHA 与分组查询注意力 (Grouped Query Attention, GQA)，后者采用 `h32_kv8` 配置，即 `q_heads=32`, `kv_heads=8`) 以及头维度 $d \in \{64, 128, 192, 256\}$。

> To find out, we evaluated our implementation across **20 benchmark configurations using causal masks** on **Ironwood (TPU v7x)**, spanning batch sizes $b \in \{1, 2, 4, 8, 16, 32, 512\}$, sequence lengths $s \in \{512, 1024 \text{ (1k)}, 2048 \text{ (2k)}, 4096 \text{ (4k)}, 8192 \text{ (8k)}, 16384 \text{ (16k)}\}$, query/KV head counts $h \in \{8, 16, 32\}$ (both Multi-Head Attention and Grouped Query Attention with `h32_kv8`, i.e., `q_heads=32`, `kv_heads=8`), and head dimensions $d \in \{64, 128, 192, 256\}$.

在这套完整的 20 项基准测试集 (下方图表按批大小递增顺序排列) 中，JAX 实现展现出了出色的泛化性能：在短序列和中等序列长度上取得了最高 **2.43 倍**的加速；即使开箱即用不做额外参数调优，也能达到定制内核基线 **0.98 倍的几何平均**性能；而在调优缓冲深度和窗口尺寸旋钮之后，更是拿下了超越定制内核基线 **1.15 倍的几何平均加速比**。下图展示了 Ironwood (TPU v7x) 上全部 20 个配置及总体几何平均的相对性能 (`定制内核耗时 / JAX 耗时`，`> 1.00x` 即表示 JAX 延迟更低)：

> Across this full 20-benchmark suite (ordered below by increasing batch size), the JAX implementation generalized well, achieving up to **2.43x** speedup on short/medium sequence lengths, a **0.98x geometric mean** out-of-the-box, and a **1.15x geometric mean speedup** with tuned knobs (buffering levels and windows) relative to the custom kernel baseline. The chart below plots the relative performance (`Custom Kernel Time / JAX Time`, where `> 1.00x` indicates lower latency for JAX) across all 20 configurations and the overall geometric mean on Ironwood (TPU v7x):

![Screenshot 2026-12-03 at 3.22.05 PM](./images/45dd1c58e64b.png)

*Ironwood (TPU v7x) 实测结果：全部 20 项基准测试配置下的加速比 (`定制内核耗时 / JAX 耗时`，数值越高越好；其中 $b$=batch，$s$=seq_len，$h$=heads，$d$=head_dim)。*

> *Ironwood (TPU v7x) Results: Speedup Ratio (Custom Kernel Time / JAX Time, higher is better) across all 20 Benchmark Configurations ($b$=batch, $s$=seq_len, $h$=heads, $d$=head_dim).*

---

## 总结

> ## Conclusion

我们在 Ironwood (TPU v7x) 上优化 Splash Attention 的实践表明，符合惯用范式的高层 JAX 代码搭配针对性的 XLA 编译器协同设计，是构建高性能 TPU 工作负载的一条极具说服力的技术路径。尽管在需要对存储层级和硬件调度进行精细手工控制时，底层定制内核依然是强大且历经实战检验的利器，但我们完全可以直接依托标准的 JAX 原语释放出极为可观的硬件性能。

> Our Splash Attention journey on Ironwood (TPU v7x) shows that idiomatic, high-level JAX paired with targeted XLA compiler co-design is a compelling path for writing high-performance TPU workloads. While custom low-level kernels remain a powerful, battle-tested approach when fine-grained, manual control over memory hierarchies and hardware scheduling is needed, we can also unlock substantial performance directly from standard JAX primitives.

将开箱即用的强大 XLA 编译器启发式策略与声明式控制旋钮 (`with_layout_constraint`、`must_fuse_call`、`buffering_level` 和 `window_bounds`) 的灵活性结合起来，为开发者在 TPU 编程时提供了丰富多样的调优空间。借助这种编译器协同设计范式，我们能够在 Ironwood (TPU v7x) 上轻松泛化至各类不同的注意力形状，用整洁、易维护且可微分的 Python 代码，跑出媲美甚至在诸多场景下超越定制底层内核的卓越性能。

> Combining strong out-of-the-box XLA compiler heuristics with the flexibility to pass in declarative knobs (`with_layout_constraint`, `must_fuse_call`, `buffering_level`, and `window_bounds`) gives developers a rich spectrum of options when programming TPUs. With this compiler co-design approach, we can achieve comparable—and in many cases even better—performance than custom low-level kernels, while keeping workloads in clean, maintainable, differentiable Python code that generalizes seamlessly across diverse attention shapes on Ironwood (TPU v7x).
