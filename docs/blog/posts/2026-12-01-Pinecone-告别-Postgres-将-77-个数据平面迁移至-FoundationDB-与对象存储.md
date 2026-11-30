---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-01
hide:
  - navigation
tags:
  - Pinecone
  - FoundationDB
  - Postgres
  - 对象存储
  - 数据平面
  - 架构迁移
title: "Pinecone 告别 Postgres：将 77 个数据平面迁移至 FoundationDB 与对象存储"
---

# Pinecone 告别 Postgres：将 77 个数据平面迁移至 FoundationDB 与对象存储

> # Our data plane doesn't run on Postgres anymore

*如何将 77 个托管版 Postgres 数据库平稳迁移至 FoundationDB 与对象存储*

> *How we moved 77 managed Postgres databases to FoundationDB and object storage*

**作者：** Benny Nazimov  
**日期：** 2026 年 11 月 30 日  
**分类：** 工程架构 (Engineering)  

> **Author:** Benny Nazimov  
> **Date:** November 30, 2026  
> **Category:** Engineering  

### 文章背景与核心概要

随着向量数据库与生成式 AI (Generative AI) 业务的爆发式增长，知名向量数据库厂商 Pinecone 的底层架构面临着极为严苛的扩展性考验。截至 2024 年 8 月，其无服务器 (Serverless) 数据平面横跨 AWS、GCP 和 Azure 三大公有云，运行着多达 77 个托管版 Postgres 数据库，陷入了频繁扩缩容、故障转移以及“事务 ID 回卷”危机等沉重的运维泥潭。为了打破托管云数据库的性能瓶颈与高昂成本，Pinecone 展开了一场历时两年的全面架构蜕变：在不中断线上写入业务的前提下，通过创新的单写渐进迁移策略，将全部海量主体数据迁移至对象存储，并将高频元数据无缝切换至分布式键值存储系统 FoundationDB (FDB)。这一举措不仅将底层基础设施运营成本骤降约 20 倍，彻底消除了跨云运维黑盒，更为现代大规模分布式系统的数据平面架构设计树立了崭新的技术典范。

---

## 核心执行概要

> ## Executive Summary

早在 2024 年 8 月，Pinecone 的无服务器 (Serverless) 向量数据平面还是由分散在 AWS、GCP 和 Azure 上的大约 77 个托管版 Postgres (PG) 数据库提供支持。而到了 2026 年 9 月底，数据平面中的最后一个 Postgres 数据库已被彻底下线销毁。这些数据库原先存储的所有核心数据，都在业务正常写入不断服的情况下，平稳无缝地在线迁移到了对象存储或 FoundationDB (FDB) 中。如今，这项基础设施的日常运维与运营成本足足**降低了约 20 倍**。

> Back in August 2024, Pinecone's serverless vector data plane was powered by roughly 77 managed Postgres (PG) databases spread across AWS, GCP, and Azure. By the end of September 2026, the final Postgres database in the data plane was deleted. Everything those databases previously held was migrated live—without stopping writes—to either object storage or FoundationDB (FDB). Today, the operational cost for this infrastructure is **about 20× less**. 

本文将深入探讨这场重大架构迁移背后的深层技术逻辑、大规模运维托管版 Postgres 时遇到的棘手挑战、选型 FoundationDB 的核心考量、确保线上安全热迁移的严密策略，以及在 Kubernetes 集群中自行托管 FDB 的实战血泪经验。

> This article explores the architectural rationale behind the migration, the challenges of operating managed Postgres at scale, the decision to adopt FoundationDB, strategies for executing live migrations safely, and hard-earned lessons from self-hosting FDB in Kubernetes.

---

## 数据平面究竟在管理和追踪什么

> ## What the Data Plane Keeps Track Of

Pinecone Serverless 架构将向量索引数据以不可变文件 (Immutable Files) 的形式存放在对象存储中。系统接收到的每一次写入操作，都会首先记录到预写日志 (Write-Ahead Log, WAL) 中；随后索引构建器 (Index Builders) 会将 WAL 转换为可供检索的文件；最后查询执行器 (Query Executors) 按需加载对应的文件以响应用户的检索请求。

> Pinecone serverless stores index data as immutable files in object storage. Every write first lands in a write-ahead log (WAL), index builders convert the WAL into searchable files, and query executors load whatever files are necessary to service user queries. 

在这套体系中，必须依赖一个关键的“簿记层” (Bookkeeping Layer) 来精准追踪以下元数据：
* 哪些文件组合构成了当前的活跃索引；
* 每个命名空间 (Namespace，即索引的一个逻辑分区) 的具体数据存放在何处；
* 当前集群中有哪些工作节点 (Workers) 处于存活状态并随时待命处理查询请求。

> A critical bookkeeping layer is required to track:
> * Which files comprise an active index
> * Where each namespace (an index partition) stores its data
> * Which workers are alive to serve queries

在过去的架构中，这些关键元数据全部保存在 Postgres 关系数据库里。虽然对象存储非常擅长容纳海量的主体数据，但它在处理元数据负载时却显得力不从心：元数据的体积往往极其微小，读取频率极高，而且写入也同样频繁。如果完全依赖纯对象存储来处理元数据，其单次请求的调用延迟与累积的 API 调用账单将会迅速飙升。

> Historically, all of this metadata lived in Postgres. While object storage houses the bulk data, it is poorly suited for metadata workloads: metadata is tiny, read with high frequency, and written just as often, meaning per-request latency and API costs on pure object storage add up rapidly.

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Diagram of one Pinecone cluster in 2024 and 2026..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/086148ad587bf6d6b0e7a030f82eed39e85dbf38-2400x1100.png" width="2400" height="1100"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 1. 我们的集群过去曾包含多达四种托管 Postgres 数据库。如今，海量主体数据存储在对象存储中，高频元数据则由 FDB 全面接管。<br><em>Figure 1. Our clusters had up to four kinds of managed PG databases. Today the bulk data sits in object storage, the metadata in FDB.</em></div>
</div>

---

## 托管版 Postgres 带来的沉重代价与运维黑盒

> ## What Managed Postgres Cost Us

尽管各大云服务商的托管数据库产品凭借开箱即用的自动备份、多副本复制以及自动故障转移，向开发者承诺了“零负担”的运维体验，但在面对高并发、不可预测的突发流量以及极端业务边界情况时，它们并不能成为工程团队的避风港。

> While managed database products promise a hands-free operational experience via built-in backups, replication, and automated failover, they do not shield engineering teams from edge cases under heavy and variable workloads. 

在长达三年的时间里，团队累计提交合并了大约 100 次配置变更，专门用来对这些数据库进行规格扩容、分级升阶或参数调优。而且，不同的公有云环境各自带来了令人头痛的特有运维难题：
* **AlloyDB (GCP)：** 调整实例配置规格时，竟然会直接触发一次主从故障转移；
* **RDS (AWS)：** 一旦达到连接数上限，有时会莫名触发跨可用区 (Cross-zone) 的故障转移；
* **引擎版本强制升级：** 云厂商强制推行的数据库版本升级，往往与团队的日常业务运维节奏严重冲突；更糟糕的是，部分关键升级还因为数据库中积累了太多数据表而直接被卡死报错；
* **非预期意外重启：** 托管数据库偶尔发生毫无征兆的自发重启，频繁导致线上产生微小故障与抖动 (Micro-outages)。

> Over a three-year period, the team merged roughly 100 configuration changes to resize, re-tier, or retune these databases. Each cloud environment presented unique operational headaches:
> * **AlloyDB:** Resizing triggered a failover.
> * **RDS:** Exhausting connection limits occasionally triggered cross-zone failovers.
> * **Engine Upgrades:** Forced upgrades were frequently misaligned with operational needs, while critical upgrades were blocked because databases had accumulated too many tables.
> * **Unplanned Restarts:** Spontaneous database reboots regularly introduced micro-outages.

### 惊心动魄的“事务 ID 回卷”危机

> ### The Transaction ID Wraparound Crisis

引发这一系列结构性隐患的根源，来自早期架构的一个设计决策：**为每一个 Pinecone 索引单独创建一组数据表**。在系统初期用户量尚小时，这种方案完全可行。然而，内部的一套自动化巡检系统为了持续验证系统全生命周期的健康状况，会永无休止地创建新索引进行测试。由于存在一个未被察觉的代码漏洞，这些测试索引在验证完毕后从未被清理，久而久之在数据库中堆积了**数以百万计的空无一物的垃圾数据表**。

> The core structural issue stemmed from an initial design decision: creating database tables *per Pinecone index*. While acceptable initially, internal automated testing checkers created indexes in a continuous loop to validate the system lifecycle. Due to a bug, these test indexes were never cleaned up, leaving behind **millions of empty, garbage tables**.

2024 年 8 月，AWS 发来紧急告警：生产环境中的一个数据库正在逼近 **事务 ID 回卷 (Transaction ID Wraparound)** 的致命红线！在 Postgres 底层设计中，事务 ID 采用 32 位无符号整数记录 (上限约 40 亿个)。为了防止 ID 溢出回卷导致旧事务数据被误认为产生于未来，系统要求每一张表必须在计数器达到一半 (约 20 亿) 之前完成冻结 (Freeze)；一旦突破上限阈值，Postgres 为了保护数据完整性将直接拒绝所有写入请求！为了解除这颗定时炸弹，工程师们不得不手动启动 `VACUUM` 清理进程，日夜不休地连续执行了 40 多个小时。本应用于业务创新的宝贵工程精力，被迫耗费在伺候冷僻的数据库底层机制上。

> In August 2024, AWS warned that a database was approaching **transaction ID wraparound**. Because Postgres tracks transactions using 32 bits (~4 billion IDs), every table must be frozen before the counter hits the halfway mark, otherwise Postgres rejects writes. Resolving this required manual `VACUUM` processes running continuously for over 40 hours. Engineers were forced to spend valuable time babysitting niche database internals.

---

## 渐进式攻坚：步步为营的迁移之路

> ## Migrations, Migrations, Migrations

彻底淘汰 Postgres 的战役并非一蹴而就，而是通过数个精心规划的基础设施专项工程分阶段循序渐进推进的：

> The deprecation of Postgres was executed progressively through dedicated infrastructure initiatives:

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Timeline from August 2024 to September 2026..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/c7a6b9c1b6ed570a818ff93acae24608a3556d61-1640x1000.png" width="1640" height="1000"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 2. 各类数据库按照各自的时间表逐步退役，从 2024 年峰值时期的 77 个逐级递减，直至 2026 年 9 月完全归零。<br><em>Figure 2. Each kind of database left on its own schedule, from a peak of 77 in 2024 to zero in September 2026.</em></div>
</div>

1. **向量目录库 (Vector Directory，2025 年)：** 负责将向量 ID 精确映射到存储文件与物理偏移量的记录系统，伴随着全新的 [Slab 架构](/learn/slab-architecture/) 上线，顺利迁移至对象存储；
2. **WAL 元数据库 (WAL Metadata，2025 年 12 月)：** 充分利用 AWS S3 全新推出的原生条件写入 (Conditional Writes) 能力，将日志元数据直接搬迁至对象存储；
3. **系统与控制数据库 (System and Control Databases，2026 年)：** 支撑超高频读写操作的剩余全部核心业务元数据，全部平滑切换至 FoundationDB。

> 1. **Vector Directory (2025):** The system of record mapping vector IDs to files and offsets migrated to object storage via the [Slab Architecture](/learn/slab-architecture/) rollout.
> 2. **WAL Metadata (December 2025):** Metadata shifted directly to object storage, leveraging native conditional writes introduced to S3.
> 3. **System and Control Databases (2026):** The remaining operational metadata powering high-frequency reads and writes migrated entirely to FoundationDB.

---

## 为何相中 FoundationDB：统一跨云基石

> ## Why FoundationDB

推动这一变革的核心驱动力之一是 **BYOC (Bring Your Own Cloud，自带云账号/私有化部署)** 战略的落地——客户希望 Pinecone 直接运行在他们自己的公有云专属环境中。这就迫切需要一个高度统一的元数据存储方案：只要有 Kubernetes 运行的地方，它就能原生无缝运行，而绝不能被动依赖于像 AWS RDS 这样特定云厂商绑定的私有托管服务。

> The push toward **BYOC (Bring Your Own Cloud)**—where Pinecone runs inside customers' cloud environments—forced the need for a unified metadata store that runs natively wherever Kubernetes runs, without relying on proprietary cloud managed services like RDS.

**[FoundationDB](https://www.foundationdb.org/) (FDB)** 是一款开源的分布式键值 (KV) 存储系统，其最大亮点在于支持全局有序键 (Ordered Keys) 以及跨任意键集合的完全可串行化事务 (Fully Serializable Transactions)。它通过独步业界的确定性仿真测试 (Deterministic Simulation) 经受了长期的严苛考验，并且官方配备了非常成熟的 Kubernetes Operator 自动化运维工具。

> **[FoundationDB](https://www.foundationdb.org/)** is an open-source, distributed key-value store featuring ordered keys and fully serializable transactions across arbitrary key sets. It is battle-tested via deterministic simulation and comes equipped with a mature Kubernetes operator.

### 键值存储 vs. 关系型 SQL

> ### Key-Value vs. SQL

从底层负载特性来看，Pinecone 数据平面的访问模式本质上是典型的键值对操作：系统在设计之初就刻意避免了复杂的多表联合查询 (JOIN)，所有的数据检索都纯粹依赖于精确的主键点查或有序键范围扫描 (Key Range Scan)。在这种场景下，如果强行引入复杂的分布式 SQL 数据库，其解析与优化器开销无异于画蛇添足。更妙的是，FDB 天生就非常擅长处理海量命名空间：它能够在后台自动对键区间进行动态切分，并在集群各存储节点之间优雅地调度迁移。

> The Pinecone data plane workload is fundamentally key-value based: joins were intentionally avoided, and lookups rely purely on exact keys or key ranges. Implementing a distributed SQL database would have introduced an unnecessary query engine overhead. Furthermore, FDB natively handles high volumes of namespaces by automatically splitting and migrating key ranges across storage nodes.

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Bar chart of p95 latency for Postgres and FoundationDB..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/2a09b0cb036681af32db59a9eeb22ee5b8868c57-1640x840.png" width="1640" height="840"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 3. 在不同数量的命名空间负载下，Postgres 与 FoundationDB 的 p95 延迟性能测试对比。<br><em>Figure 3. p95 latency test results comparing Postgres and FoundationDB across varying namespace counts.</em></div>
</div>

---

## 从关系数据表到键范围 (Key Ranges) 的建模蜕变

> ## From Tables to Key Ranges

从关系型 SQL 架构转向底层键值存储，意味着二级索引维护的责任从数据库内核转移回了应用程序自身。例如，原本在 Postgres 中一张典型的关系映射表：

> Migrating from SQL to a key-value store shifts responsibility for index management back to the application layer. For example, a relational mapping table:

```sql
CREATE TABLE mappings (
    id         VARCHAR PRIMARY KEY,
    index_id   VARCHAR NOT NULL,
    namespace  VARCHAR NOT NULL,
    status     VARCHAR NOT NULL,
    deleted_at TIMESTAMP,
    ...
);
CREATE UNIQUE INDEX ON mappings (index_id, namespace, deleted_at);
CREATE INDEX ON mappings (index_id, status);
CREATE INDEX ON mappings (id, status);
```

在 FoundationDB 中可以清晰地映射为通过代码显式维护的、在单个强一致原子事务内一次性写入的有序字节区间 (Byte Ranges)：

> Maps cleanly in FoundationDB to explicitly managed, ordered byte ranges written within a single transaction:

```rust
fn write_mapping(trx: &Transaction, m: &Mapping) {
    trx.set(&RECORDS.pack(&;(m.index, m.id)), &m.encode_to_vec());
    trx.set(&BY_NAMESPACE.pack(&;(m.index, &m.namespace, m.deleted_at)), m.id.as_bytes());
    trx.set(&BY_INDEX_STATUS.pack(&;(m.index, m.status, m.id)), b"");
    trx.set(&BY_STATUS.pack(&;(m.status, m.id)), m.index.as_bytes());
    trx.atomic_op(&COUNTS.pack(&m.index), &1i64.to_le_bytes(), MutationType::Add);
}
```

为了确保两套存储实现的行为严密一致，工程团队让 Postgres 和 FoundationDB 的驱动层同时实现完全相同的 Rust Trait (接口契约)，并运行统一的随机基于属性测试 (Randomized Property Test Suite)，从而使可能存在的任何数据漂移 (Data Drift) 无所遁形。

> By enforcing that both Postgres and FoundationDB implementations conformed to the same Rust trait and shared a randomized property test suite, data drift was kept entirely transparent.

---

## 在线热迁移策略：只写一次原则 (You Only Write Once)

> ## Live Migration Strategies: You Only Write Once

虽然“双写模式” (Dual-write) 是分布式系统数据迁移的常见做法，但它会引入臭名昭著的 [双写难题 (Dual-write Problem)](https://www.confluent.io/blog/dual-write-problem/)——跨两个完全独立的异构存储系统实现原子写入在理论上是不可能的，最终必然需要编写极其复杂脆弱的数据对齐与补偿对账程序。

> While dual-write patterns are common, they introduce the [dual-write problem](https://www.confluent.io/blog/dual-write-problem/)—atomic writes across two independent systems are impossible, inevitably requiring complex reconcilers. 

为了规避这一泥潭，Pinecone 制定了一条铁律：**在迁移的任何阶段，单次写入操作绝对只能落入一个数据库中**；与此同时，允许读取操作在目标新库未命中时平滑回退 (Fallback) 查询老数据库。

> Instead, Pinecone enforced a strict rule: **during any migration phase, a write goes to exactly one database**, while reads are permitted to fall back from the target database to the legacy database.

### 清单数据迁移 (可重建数据)

> ### Migrating Manifests (Rebuildable Data)

清单文件 (Manifests) 专门用于追踪某个命名空间下具体由哪些不可变文件组成。由于索引构建器随时可以从 WAL 预写日志中重新生成最新的清单，因此清单数据的迁移采取了稳妥的四步推进法：

> Manifests track the file composition of a namespace. Because index builders can always rebuild the newest manifest from the WAL, manifests were migrated via a four-phase rollout:

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Four phases of the manifest migration..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/26709e8db8dcd1aada8ef8ac1951474fc0ecb72a-1808x1888.png" width="1808" height="1888"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 4. 清单迁移的四个阶段。在任何一个阶段，每一次写入都严格只落入唯一的数据库中。<br><em>Figure 4. Migrating manifests. In every phase, each write lands in exactly one database.</em></div>
</div>

1. **读取回退阶段：** 读请求优先走 FoundationDB，未查到则无缝回退至 Postgres 查询（初期回退率为 100%）；
2. **写流切换阶段：** 将所有新写入流量直接切换写入 FoundationDB；
3. **历史数据回填：** 在后台将 Postgres 中的历史存量数据平滑回填至 FoundationDB；
4. **完全解耦退役：** 确认新库数据齐备后，关闭读取回退机制，安全下线 Postgres。

> 1. Reads fallback from FoundationDB to Postgres (100% fallback initially).
> 2. Writers switch over to FoundationDB.
> 3. Historical data is backfilled from Postgres.
> 4. Fallback reads are disabled as Postgres is decommissioned.

### 权威事实映射数据迁移 (不可丢数据)

> ### Migrating Source of Truth Mappings

对于那些绝对无法通过日志重新推导构建的核心事实映射数据，团队采取了**按索引逐个迁移 (One Index at a Time)** 的精细化隔离策略。他们在 Postgres 中设立了一张专门的状态追踪表来动态路由写入流。在切换单个索引时，只对该索引执行一次极其短暂的写冻结（通常仅耗时不到 3.5 秒），快速将最后阶段的差异数据安全拷贝过去，随即解除冻结并完成该索引的迁移交割。

> For critical internal mappings where data loss cannot be tolerated via rebuilding, migrations were performed **one index at a_time** using a state-tracking table in Postgres to route writes dynamically. A brief write freeze (typically under 3.5 seconds) allowed final sync diffs to be copied safely before concluding the migration for that index.

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Four steps of migrating one index's mappings..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/ce69c69c1c95d6eee12cd1b1e86b6d470ec9875f-1808x1888.png" width="1808" height="1888"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 5. 按索引逐一迁移映射数据。只有在最终复制差异增量变更的几秒钟内，才会对该索引进行短暂的写入限制。<br><em>Figure 5. Migrating mappings, one index at a time. Writes to an index are blocked only while final changes are copied.</em></div>
</div>

---

## 自建自研托管 FoundationDB 的运维实战血泪史

> ## Operational Lessons from Self-Hosting FoundationDB

自行托管运维 FoundationDB 意味着失去了云厂商的售后兜底支持，所有的系统可用性与运维重担完完全全落在了工程团队自己肩上。

> Self-hosting FoundationDB eliminates external support escalation paths, transferring full operational accountability to the engineering team.

### 升级事故：惊心动魄的全量 Pod 被删

> ### The Upgrade Incident

在一次例行的补丁升级过程中，旧版本的 Kubernetes Operator 遇到了一个评估可用区标签 (Zone Labels) 的 Bug。由于缺失了关键的环境变量，导致 Operator 误判集群中所有的存储 Pod 都位于完全相同的故障域中。结果，Operator 居然在各个集群中**同时删除了所有存储 Pod**！

> During a routine patch upgrade, an older version of the Kubernetes operator encountered a bug evaluating zone labels. Because environment variables were missing, all storage pods appeared to reside in the exact same failure domain. The operator deleted **all storage pods simultaneously** across clusters. 

尽管底层的持久化云硬盘 (Persistent Disks) 完整保留了所有数据，但在一个原本就遭遇严重算力容量瓶颈的 GCP 区域中，Kubernetes 无法在短时间内分配出足够的替换节点，最终引发了长达 25 分钟的停机故障。团队迅速将 Operator 升级至 2.27.0 及以上版本，并将 Pod 删除策略调整为严格按进程组逐一串行删除。

> While persistent disks retained the underlying data, one GCP cluster in a region facing severe capacity constraints failed to provision replacement nodes quickly, causing a 25-minute outage. The operator was promptly upgraded to version 2.27.0+, and deletion modes were adjusted to delete process groups sequentially.

### 应对批量写入突增：“巨鲸”与“河马”的挑战

> ### Managing Bulk Writes: Whales and Hippos

在迁移映射数据期间，由于并发度设置得过高，在不到一分钟的时间内就有近 66 万行记录疯狂涌向 FDB。高度集中的键倾斜（内部戏称为“河马”，比大键“巨鲸”更难对付）瞬间压垮了个别存储节点的磁盘 IO，导致队列严重积压，甚至触发了 FDB 自带的安全**“紧急制动刹车”**限流机制 (Ratekeeper 熔断降速)。

> During the mapping migration, running excessive parallelism caused nearly 660,000 rows to hit FDB in under a minute. Clustered keys ("hippos") overwhelmed individual storage server disks, saturating queues and tripping FDB's safety **e-brake** mechanism (ratekeeper throttling). 

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Slack message: so not a whale but a hippopotamus" class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/9a331be5e9b0abebb8c83dc1e3148e4f1f0ab196-668x288.png" width="668" height="288"/>
    </div>
  </div>
</div>

通过精心调小并发控制旋钮，严格平滑每秒的摄入吞吐量，海量数据的批量导入得以顺畅进行，既没有再次触发存储队列积压阈值，也彻底避免了对线上客户请求产生任何干扰。

> Tuning concurrency knobs down to strictly control throughput per second allowed bulk data ingestion to complete smoothly without hitting queue thresholds or impacting customer traffic.

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Two charts of the storage write queue on the busiest storage server..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/7d59e64d651dbbe7bcb374fb8285f887aeb7930e-2400x940.png" width="2400" height="940"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 6. 该集群最繁忙存储节点上的写入队列变化。左图：全并发写入导致瞬间积压；右图：调优并发限制后平稳受控的队列状态。<br><em>Figure 6. The storage write queue on that cluster. Left: everything finishing at once. Right: the same cluster with tuned concurrency knobs.</em></div>
</div>

### 在 FoundationDB 之上跑 SQL (`fdbsql`)

> ### SQL on Top of FoundationDB (`fdbsql`)

为了保留工程师们通过 SQL 语句快速排查数据 (`SELECT * FROM`) 的操作习惯，团队基于 [Apache DataFusion](https://datafusion.apache.org/) 打造了一款只读的 SQL 交互 Shell 工具——`fdbsql`。通过自定义的 Rust 派生宏 (`pc_introspect`) 自动将 Protobuf 定义转换为 Apache Arrow 内存结构，工程师们可以直接使用最熟悉的经典标准 SQL 语法，轻松查询和探查 FDB 中底层的有序键区间。

> To preserve operational familiarity with querying data (`SELECT * FROM`), the team built `fdbsql`—a read-only SQL shell powered by [Apache DataFusion](https://datafusion.apache.org/). By automatically mapping protobuf definitions into Arrow schemas via custom derive macros (`pc_introspect`), engineers can inspect raw FDB key-ranges using standard SQL queries.

```rust
// build.rs
builder = builder.type_attribute(".", "#[derive(::pc_introspect::Introspect)]");
```

---

## 总结与启示

> ## Conclusion

2026 年 9 月 25 日，工程团队正式合并了移除 Postgres 相关代码的 Pull Request，一举删除了约 40,000 行历史代码。截至 9 月底，最后一批控制数据库被彻底销毁。至此，Pinecone 数据平面在 Postgres 上的账单支出彻底归零，而全面接管业务的 FoundationDB 集群成本仅为原托管服务的三分之一左右。

> On September 25, 2026, the team merged the code removal for Postgres, deleting approximately 40,000 lines of code. By the end of September, the final control databases were destroyed. The data plane's Postgres expenses dropped to zero, and the replacement FoundationDB clusters cost roughly a third of the managed services they replaced.

<div class="flex flex-col items-center align-middle md:px-0 mt-7 pb-3">
  <div class="w-full max-w-full">
    <div class="flex flex-col items-center justify-center">
      <img alt="Stacked bar chart of monthly spend on managed Postgres..." class="max-w-full h-auto" src="https://cdn.sanity.io/images/vr8gru94/production/30e5c7f2b305baaec9249459083bdb04bd3b5b83-1640x960.png" width="1640" height="960"/>
    </div>
  </div>
  <div class="w-full text-center text-sm text-text-secondary mt-4">图 7. 跨三大公有云的托管 Postgres 月度支出趋势图（以峰值支出为基准）。<br><em>Figure 7. Monthly spend across all three clouds, relative to peak expenditure.</em></div>
</div>

对于绝大多数现代应用而言，Postgres 和对象存储依然是最优秀的“开箱即用”默认基石；然而，当业务膨胀到极致的超大规模时，通用的传统解法终究无法抵御复杂度的侵袭，必须果断转向针对特定工作负载深度定制的技术架构。而对 Pinecone 的全球分布式数据平面而言，那个真正破局的终极答案就是 FoundationDB。

> Postgres and object storage remain excellent default choices, but extreme operational scale eventually demands opinionated architectural solutions. For Pinecone's data plane, that solution was FoundationDB.
