---
authors:
  - aitoboxrobot
categories:
  - 产品发布
date: 2026-12-04
hide:
  - navigation
tags:
  - 图神经网络
  - 关系型数据库
  - NVIDIA
title: "NVIDIA 开源 Kumo Engine：直接基于关系型数据库训练图神经网络"
---

# NVIDIA 开源 Kumo Engine：直接基于关系型数据库训练图神经网络

### 文章背景与核心概要
在企业级应用中，数据天然以相互关联的多张表形式存在，但传统机器学习往往需要编写复杂的 SQL 连接与聚合逻辑把数据“拍平”，不仅耗费资源，还会丢失宝贵的结构信息。NVIDIA 开源的 **Kumo Engine** (`kumo-engine 1.2.0`) 彻底绕开了这一繁琐步骤，支持直接在关系型数据库上训练图神经网络 (Graph Neural Network, GNN) 等预测模型。它依托基于 Rust 构建的 **DiskGraph** 核心引擎，将关联数据表以图结构直接存储在本地 NVMe 固态硬盘上，实现高效的时间一致性邻域检索。在实际基准测试中，Kumo Engine 不仅在检索和端到端建模速度上大幅超越 DuckDB，还能在仅 1 TiB 内存的机器上轻松驾驭高达 500 亿节点的超大规模商业图谱。

---

## 概要

> ## Summary

NVIDIA 正式开源了 **Kumo Engine** (`kumo-engine 1.2.0`)。这是一款采用 Apache 2.0 开源协议的加速引擎，专为直接在关系型数据上训练预测模型而设计。该引擎由名为 **DiskGraph** 的 Rust 核心驱动，能够将相互关联的数据表以图 (Graph) 的形式存储在磁盘上，并直接从本地 NVMe 固态硬盘中读取邻域数据，而无需完全依赖内存 (RAM)。这一设计绕过了传统流程中通过连接 (Join) 和聚合 (Aggregate) 操作将多张表“拍平”的资源密集型步骤。基准测试表明，Kumo Engine 在邻域检索速度上优于经过预处理的 DuckDB，相比纯内存运行的 PyG (PyTorch Geometric) 缩短了图神经网络的训练时间，同时具备极强的扩展能力——它成功在仅配备 1 TiB 内存的机器上，处理了索引体积达 2.6 TiB、包含 500 亿个节点的超大规模商业图谱。

> NVIDIA has open-sourced **Kumo Engine** (`kumo-engine 1.2.0`), an Apache 2.0-licensed accelerator designed to train predictive models directly on relational data. Powered by a Rust core named **DiskGraph**, the engine stores linked tables as on-disk graphs and reads neighborhoods directly from local NVMe SSDs instead of relying entirely on RAM. This bypasses the traditional and resource-heavy process of flattening tables via joins and aggregates. Benchmarks show that Kumo Engine outperforms prepared DuckDB in neighborhood retrieval speeds, reduces GNN training times compared to in-memory PyG (PyTorch Geometric), and can handle massive scale—successfully operating on a 50-billion-node commerce graph with a 2.6 TiB index using a machine with only 1 TiB of RAM.

---

## Kumo Engine 解决了什么问题？

> ## What Problem Does Kumo Engine Solve?

企业数据天然存储在相互关联的表中——例如客户表关联订单表，订单表又关联商品表。

> Enterprise data inherently lives in connected tables—customers link to orders, and orders link to products.

传统的机器学习流水线往往迫使工程师编写复杂的 SQL 连接和聚合查询 (例如 *“过去 30 天内的订单”*)，强行将这些关联表拍平成一张宽表，但这会破坏并丢失数据底层丰富的关联结构。

> Classic machine learning pipelines force engineers to flatten these tables by writing complex SQL joins and aggregates (e.g., *“orders in the last 30 days”*), stripping away the rich underlying structure.

图学习 (Graph Learning) 将表中的每一行视作一个节点，将外键视作连接节点的边，从而完整保留了这种关系结构。然而，将图学习推向大规模应用却面临两大挑战：

> Graph learning preserves this relational structure by treating each table row as a node and each foreign key as an edge. However, scaling graph learning is challenging because:

* 单次预测往往需要检索一条记录完整的多跳 (Multi-hop) 邻域信息。
* 数据查询必须保证严格的**时间一致性 (Time-correct)**，以防止在模型训练过程中发生未来数据泄露。

> * A single prediction requires retrieving a record's entire multi-hop neighborhood.
> * Lookups must be strictly **time-correct** to prevent future data leakage during model training.

---

## DiskGraph 是如何工作的？

> ## How Does DiskGraph Work?

Kumo Engine 会在数据导入阶段一次性将关系型数据表转换为图结构。其卓越性能主要得益于以下五项核心架构设计：

> Kumo Engine converts relational tables into a graph once during ingest. Its performance is driven by five core architectural choices:

* **导入时即解析关联：** 利用最小完美哈希 (Minimal Perfect Hashing) 将每个主键映射为紧凑的整数 ID，把外键关联直接转化为一步到位的查找操作，告别高开销的表连接。
* **有界上下文采样：** 网络中的每一跳都只采样数量有限的关联记录，从而有效控制计算开销。
* **最新优先存储：** 针对每种关系按时间倒序存储连接边，这样只需一次简单的二分查找，就能精准定位到预测时刻对应的数据状态。
* **有序读取：** 将大批量读取请求按磁盘物理位置排序，使 I/O 操作能够顺着文件顺序连续读取，大幅提升吞吐效率。
* **超越内存容量限制：** 图文件采用只读和内存映射 (Memory-mapped) 方式访问。操作系统会自动缓存热点数据页，其余冷数据则按需直接从本地 NVMe 固态硬盘流式读取。

> * **Links resolved at ingest:** Minimal perfect hashing maps each primary key to a compact integer ID, turning foreign key links into direct lookups rather than expensive joins.
> * **Bounded context:** Each network hop samples a capped number of related records to control computational overhead.
> * **Newest-first storage:** Links are stored per relationship in reverse chronological order, allowing a simple binary search to pinpoint the exact prediction time.
> * **Ordered reads:** Large batches are sorted by disk position so that I/O operations move sequentially through files.
> * **Larger-than-memory support:** Graph files are read-only and memory-mapped. The operating system caches hot pages while streaming the remainder on demand from local NVMe SSDs.

---

## Kumo Engine 有多快？基准测试结果

> ## How Fast Is Kumo Engine? Benchmarks

### 上下文生成速度

> ### Context Generation

在包含 **500 亿个节点和 1,755 亿条边**的合成商业图谱上进行测试，运行环境为 AWS `i4i.32xlarge` 实例 (配备 128 个 vCPU、1 TiB 内存及条带化 NVMe 阵列)。热启动检索耗时 (单位：秒 / 每百万个种子节点) 如下：

> Tested on a synthetic commerce graph featuring **50 billion nodes and 175.5 billion edges**, running on an AWS `i4i.32xlarge` instance (128 vCPUs, 1 TiB RAM, striped NVMe). Warm retrieval times (in seconds per million seeds):

| 跳数 (Hops) | Kumo Engine | 预处理 DuckDB 2.0.0 | 基于 Parquet 的 DuckDB |
| :--- | :--- | :--- | :--- |
| **2** | 5.3 s | 46.9 s | 103.4 s |
| **3** | 19.9 s | 63.6 s | 148.4 s |
| **4** | 38.9 s | 94.9 s | 208.5 s |

### 训练性能

> ### Training Performance

在单张 A10G GPU 上针对包含 **1.11 亿个节点的引文图谱**进行训练：

> On a **111M-node citation graph** using a single A10G GPU:

* **Kumo Engine：** 训练 15 个 Epoch 仅耗时 **41 分 14 秒** (训练内存占用 17–37 GiB)，测试集准确率达到 **63.26%**。
* **纯内存 PyG：** 耗时 **64 分 13 秒** (内存占用约 166 GiB)，测试集准确率为 **63.93%** (高出 0.67 个百分点)。

> * **Kumo Engine:** Trained 15 epochs in **41 min 14 s** (using 17–37 GiB of training memory). Achieved **63.26%** test accuracy.
> * **In-Memory PyG:** Took **64 min 13 s** (using ~166 GiB of RAM). Achieved **63.93%** test accuracy (0.67 points higher).

### 端到端流水线

> ### End-to-End Pipeline

在 500 亿节点规模的数据集上，从原始 Parquet 文件处理到完成整个模型训练，使用 Kumo 仅需 **5.2 小时**，而手动搭建的 DuckDB 特征工程流水线则需要 **9.9 小时**。

> On the 50B dataset, processing raw Parquet files into a fully trained model took **5.2 hours** with Kumo, compared to **9.9 hours** for a hand-built DuckDB feature pipeline.

---

## 如何使用 Kumo Engine？

> ## How Do You Use Kumo Engine?

整个工作流完全基于 Python 构建。你只需定义好数据表、主键和时间戳列，将它们关联成图，然后用直观的预测查询语句表达你的目标即可：

> The workflow is entirely Python-based. You define your tables, keys, and time columns, link them into a graph, and express your target as a straightforward predictive query:

```sql
PREDICT COUNT(orders.*, 0, 30, days) > 0 FOR EACH users.user_id
```

引擎会自动包办后续所有流程，包括构建带标签的训练表、采样时间上下文、训练内置的时序图神经网络 (Temporal GNN)，以及执行分类、回归、时序预测和推荐等批量预测任务。

> The engine automatically handles building labeled training tables, sampling temporal context, training a built-in temporal GNN, and executing batch predictions for classification, regression, forecasting, and recommendation tasks.

* **数据源支持：** 基础包原生支持本地 CSV 和 Parquet 文件。通过安装可选扩展包，还可对接 S3、GCS、Azure Data Lake、BigQuery、Snowflake 和 Databricks 等数据源，并与 MLflow 和 SageMaker 无缝集成。
* **智能体集成：** 项目内置了专门的 [智能体技能 (Agent Skill)](https://github.com/NVIDIA/kumo-engine/tree/main/agent-skills)，用于教会编程智能体如何调用其 API。可通过以下命令安装：

```bash
python -m kumo.engine.skills
```

> * **Data Sources:** The base package supports local CSV and Parquet files. Optional extras enable connectors for S3, GCS, Azure Data Lake, BigQuery, Snowflake, and Databricks, alongside integrations with MLflow and SageMaker.
> * **Agent Integration:** A bundled [agent skill](https://github.com/NVIDIA/kumo-engine/tree/main/agent-skills) is included to teach coding agents the API. Install it using `python -m kumo.engine.skills`.

---

## 方案对比：Kumo Engine vs PyG、GraphStorm 与 DuckDB

> ## Comparison: Kumo Engine vs PyG, GraphStorm, and DuckDB

| 特性维度 | [Kumo Engine](https://github.com/NVIDIA/kumo-engine) | [PyG](https://github.com/pyg-team/pytorch_geometric) | [GraphStorm](https://github.com/awslabs/graphstorm) | [DuckDB](https://github.com/duckdb/duckdb) |
| :--- | :--- | :--- | :--- | :--- |
| **定位类型** | 基于磁盘的采样器 + 内置时序 GNN | 面向 PyTorch 的 GNN 库 | 图机器学习框架 (AWS) | 进程内分析型 SQL 数据库 |
| **开源协议** | Apache 2.0 | MIT | Apache 2.0 | MIT |
| **图存储方式** | NVMe 磁盘上的内存映射 DiskGraph | 纯内存 (RAM) | 纯内存 (RAM) | 原生表 + 排序邻接表 |
| **500 亿节点图，2 跳热检索** | **5.3 s** (每百万种子节点) | 未测试 | 未测试 | 46.9 s (预处理, 2.0.0) |
| **1.11 亿节点图 (15 Epochs)** | **41 分 14 秒** (单张 A10G) | 64 分 13 秒 (单张 A10G) | 14 分钟 (4 台 `g5.48xlarge`) | 不适用 |
| **测试集准确率 (引文图谱)** | 63.26% | **63.93%** | 未公开 | 不适用 |
| **原始数据到训练完模型 (500 亿规模)** | **5.2 小时** | 未测试 | 未测试 | 9.9 小时 (特征工程流水线) |

---

## 核心要点总结

> ## Key Takeaways

* **直接构建关系型 GNN：** Kumo Engine 将相互关联的数据库表直接转换为磁盘上的图结构，彻底省去了拍平数据表的步骤。
* **NVMe 硬件加速：** 基于 Rust 开发的 *DiskGraph* 架构能够直接从本地 NVMe 存储高效流式读取具备时间一致性的邻域数据。
* **兼具速度与规模：** 不仅实现了极快的 2 跳检索速度 (每百万种子节点仅 5.3 秒)，还能在超出物理内存容量的十亿级以上节点数据集上顺利完成训练。
* **超高性价比：** 相比 PyG 训练耗时减少 36%，而模型准确率几乎没有损失 (仅差 0.67 个百分点)。
* **全面开源：** 采用 Apache 2.0 协议开源，可通过 `pip install kumo-engine` 直接安装使用。

> * **Direct Relational GNNs:** Kumo Engine bypasses table flattening by converting linked database tables directly into an on-disk graph.
> * **NVMe Acceleration:** The Rust-based *DiskGraph* architecture streams time-correct neighborhoods efficiently straight from local NVMe storage.
> * **Speed & Scale:** Delivers rapid 2-hop retrieval (5.3s per million seeds) and successfully trains on billion-node datasets that exceed available RAM.
> * **Efficiency:** Reduces training time by 36% compared to PyG, with a negligible drop in accuracy (0.67 points).
> * **Open Source:** Available under the Apache 2.0 license via `pip install kumo-engine`.

---

## 相关资源与链接

> ## Resources & Links

* [GitHub 代码仓库](https://github.com/NVIDIA/kumo-engine)
* [官方文档](https://docs.nvidia.com/sdgm/kumo-engine/get-started-with-kumo-engine/overview)
* [基准测试详情](https://docs.nvidia.com/sdgm/kumo-engine/resources/benchmarks)
* [GPULeaderboard.com Chrome 扩展程序](https://chromewebstore.google.com/detail/gpu-leaderboard-deploy-it/ilgeefmmchkiepflddidhalcdihimfbh) (用于查看部署选项与硬件规格)

> * [GitHub Repository](https://github.com/NVIDIA/kumo-engine)
> * [Official Documentation](https://docs.nvidia.com/sdgm/kumo-engine/get-started-with-kumo-engine/overview)
> * [Benchmark Details](https://docs.nvidia.com/sdgm/kumo-engine/resources/benchmarks)
> * [GPULeaderboard.com Chrome Extension](https://chromewebstore.google.com/detail/gpu-leaderboard-deploy-it/ilgeefmmchkiepflddidhalcdihimfbh) (For deployment options and hardware specs)
