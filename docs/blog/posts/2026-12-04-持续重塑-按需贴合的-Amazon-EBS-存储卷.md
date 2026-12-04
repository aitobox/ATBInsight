---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-04
hide:
  - navigation
tags:
  - AWS
  - EBS
  - 分布式存储
title: "持续重塑：按需贴合的 Amazon EBS 存储卷"
---

# 持续重塑：按需贴合的 Amazon EBS 存储卷

> # Continuous Reinvention: Volumes That Fit
>
> **Date:** December 03, 2026  
> **Author:** Marc Olson  
> **Read Time:** ~12 minutes (2,936 words)

### 文章背景与核心概要

在云计算领域，块存储的容量规划长期面临两难困境：按未来增长预期超额分配容量会造成大量闲置浪费，而手动缩容又极易导致数据丢失，原因在于传统块设备无法感知文件系统内部的删除操作。在本文中，AWS 工程师 Marc Olson 回顾了过去十年里团队为解决规模化扩展、数据耐久性和延迟瓶颈而打造的多项底层技术，包括去中心化元数据数据库 Physalia、数据分片、智能放置引擎以及 Block Express 架构。这些原本各自独立演进的系统最终水到渠成地汇聚在一起，催生了 **Amazon EBS 自适应卷 (Adaptive Volumes)**。借助操作系统下发的 `TRIM` 等空间回收指令，自适应卷能够实现存储空间的动态伸缩，让用户只需为实际写入的数据字节付费。

---

## 📊 核心摘要

> ## 📊 Executive Summary

多年来，云架构师在配置块存储时一直面临一个令人头疼的两难选择：为了应对未来的业务增长而超额分配存储卷容量，意味着要为大量空置未用的空间买单；而如果尝试缩小存储卷，又会面临极高的数据丢失风险。之所以会这样，是因为传统的块设备对文件系统的上层活动“一无所知”，无法区分哪些是仍在使用的活跃数据，哪些是已经被删除的文件。

> For years, cloud architects faced a frustrating dilemma when provisioning block storage: over-sizing volumes for expected growth meant paying for empty, unused gigabytes, while shrinking volumes carried a high risk of data loss. Because traditional block devices are blind to filesystem activity, they cannot distinguish between active data and deleted files.

在这篇文章中，Marc Olson 解释了过去十年里在 Amazon Web Services (AWS) 内部为解决各种看似互不相关的规模化挑战所做的努力，如何出人意料地汇聚到一起，最终造就了 **Amazon EBS Adaptive Volumes (自适应卷)**。通过将去中心化元数据数据库、自动化数据分片、高速放置引擎、Block Express 架构以及先进的块空间回收 (TRIM) 技术融为一体，AWS 彻底消除了人工调整存储卷大小的必要。有了 Adaptive Volumes，只要用户的操作系统支持并发送 `TRIM` 指令，他们就只需为自己实际写入的字节付费。

> In this post, Marc Olson explains how a decade of solving unrelated scaling challenges at Amazon Web Services (AWS) unexpectedly converged to create **Amazon EBS Adaptive Volumes**. By uniting decentralized metadata databases, automated data partitioning, high-speed placement engines, the Block Express architecture, and advanced block-trimming techniques, AWS has eliminated the need to manually right-size volumes. With Adaptive Volumes, customers only pay for the bytes they actually write, provided their operating system supports and issues `TRIM` commands.

---

## 🏗️ AWS EBS 规模的演进之路

> ## 🏗️ The Evolution of AWS EBS Scale

软件系统的演进往往源于现实需求的倒逼。当系统规模呈数量级暴涨时，最初的设计选择不可避免地会变得过时。2011 年 Marc Olson 加入弹性块存储 (Elastic Block Store, EBS) 团队时，EBS 在全球范围内管理的存储总量大约只有 60 PB (petabytes)。而如今，EBS 大约每周就会处理如此体量的数据，每天承载超过 **313 万亿次 I/O 操作** 和 **52 EB (exabytes)** 的客户数据。

> Software systems evolve out of necessity. As scale increases by orders of magnitude, initial design choices inevitably become obsolete. When Marc Olson joined the Elastic Block Store (EBS) team in 2011, it managed roughly 60 petabytes (PB) of storage worldwide. Today, EBS processes that amount of data in about a week, driving over **313 trillion I/O operations** and **52 exabytes (EB)** of customer data daily.

### 缩容难题

> ### The Shrinkage Problem

客户经常会问：*“我什么时候才能缩小我的存储卷？”*  
而过去得到的回答总是令人失望：*“如果强行缩小存储卷，你的数据很可能会丢失。”*

> Customers frequently asked: *"When can I shrink my volume?"* 
> The historical answer was a disappointing: *"If I shrink your volume, you’ll probably lose data."*

随着时间推移，文件系统中的数据会逐渐变得碎片化。文件不断地被写入、删除和修改，数据块也随之零散地分布在磁盘各处。由于块设备层看不到文件系统层面的元数据，它根本无法安全地判断哪些物理块里还存着有效数据。

> Filesystems fragment data over time. Files are written, deleted, and modified, scattering pieces across the disk. Because the block device layer lacks visibility into filesystem-level metadata, it cannot safely determine which physical blocks remain active.

![Blocks](./images/volumes-that-fit.png)

---

## 🧱 意料之外的拼图：支撑自适应卷的四大基石

> ## 🧱 Unplanned Building Blocks for Adaptive Volumes

AWS 并不是从第一天起就立项要打造 Adaptive Volumes 的。相反，这项能力是过去十年间为了解决截然不同的客户痛点而研发的四大基础系统水到渠成、最终合流的成果：

> AWS did not set out to build Adaptive Volumes from day one. Instead, the capability emerged as the culmination of four foundational systems engineered over the preceding decade to solve entirely different customer pain points:

1. **Physalia (分布式数据库)：** 最初是为了突破单区域扩展限制和单数据库可用性瓶颈而构建的。Physalia 创造了一种全新的架构，让每一个独立的存储卷都拥有自己专属的数据库，从而确保极高的可靠性与可用性。
2. **数据分片 (降低 MTTR)：** 为了在支持超大容量存储卷的同时不牺牲数据持久性，EBS 将存储卷切分为多个分片，分散存放在数千台存储服务器上。通过拆解数据恢复操作来降低平均修复时间 (Mean Time to Repair, MTTR)，一旦某台服务器发生故障，系统只需复制受影响的小分片，而无需搬运整个数 TB 大小的存储卷。
3. **高级放置系统：** 随着可用区规模不断扩大，为了克服物理网络延迟的限制，AWS 构建了动态放置引擎。它能持续监测集群各处的负载“热度”，并根据计算实例的挂载位置动态迁移数据，以持续优化读写性能。
4. **Block Express 架构：** 为了充分释放现代高速固态硬盘 (SSD) 的性能潜力，AWS 重写了数据平面和地址间接寻址层。这一架构将逻辑卷地址与物理存储彻底解耦，为“未写入数据的逻辑地址不占用任何物理存储介质”奠定了底层基础。

> 1. **Physalia (Distributed Databases):** Originally built to overcome regional scaling limits and single-database availability bottlenecks, Physalia created an architecture where every single volume has its own dedicated database, ensuring high trust and availability.
> 2. **Data Partitioning (Lowering MTTR):** To support massive volume sizes without sacrificing durability, EBS split volumes into partitions spread across thousands of storage servers. By breaking down recovery operations (reducing Mean Time to Repair, or MTTR), server failures only require copying small partitions rather than entire multi-terabyte volumes.
> 3. **Advanced Placement Systems:** To combat physical latency limits across growing availability zones, AWS built dynamic placement engines that continuously monitor fleet "heat" and migrate data to optimize performance based on instance attachment locations.
> 4. **Block Express Architecture:** To fully leverage modern, high-speed SSDs, AWS rewrote the data plane and indirection layers. This decoupled logical volume addresses from physical storage, laying the groundwork for unwritten addresses to consume zero physical media.

---

## 🗑️ 弥合鸿沟：从文件删除到 TRIM 回收

> ## 🗑️ Bridging the Gap: From Deletion to TRIM

SSD 底层直接管理着原始的 NAND 闪存，虽然可以按单个“页”进行写入，但在擦除时必须以整个“块”为单位批量擦除。为了维持高性能，SSD 固件会通过垃圾回收机制来清理失效的数据页——如果操作系统能明确告知 SSD 哪些逻辑块地址 (Logical Block Addresses, LBAs) 已经不再包含有效数据，这一清理过程的效率将会大幅提升。

> SSDs manage raw NAND flash where individual pages can be written, but whole blocks must be erased in bulk. To maintain performance, SSD firmware uses garbage collection to clean up stale pages—a process heavily optimized when operating systems explicitly signal which logical block addresses (LBAs) no longer contain valid data.

* **底层机制：** 这一信号在不同协议中有不同叫法，比如 `TRIM` (Linux)、`UNMAP` (SCSI) 或 `Deallocate` (NVMe)，它允许文件系统在删除文件时主动通知底层存储设备。
* **保证指令顺序：** 由于 `TRIM` 操作在行为上类似写入操作，跨服务器的指令执行顺序至关重要。AWS 的 Nitro 硬件卡负责编排这些操作，确保指令在分布式分片之间始终保持正确的先后顺序。
* **快照一致性：** EBS 还必须解决 `TRIM` 删除整块数据分片时引发的复杂边界问题。如果没有妥善处理 (例如引入“墓碑 (tombstone)”数据块标记)，当用户从快照恢复存储卷时，已经被删除的数据可能会意外“复活”。AWS 在全球范围内落地了这些保护机制，并将快照存储空间的节省红利推广到了所有存储卷类型。

> * **The Mechanism:** Known variously as `TRIM` (Linux), `UNMAP` (SCSI), or `Deallocate` (NVMe), this signal allows filesystems to inform storage devices when files are deleted.
> * **Preserving Order:** Because `TRIM` operations act like writes, cross-server ordering is vital. The Nitro card orchestrates these operations to ensure commands remain properly sequenced across distributed partitions.
> * **Snapshot Consistency:** EBS had to solve complex edge cases where a `TRIM` removed entire data chunks. Without proper handling (such as introduction of "tombstone" chunks), restoring a volume from a snapshot might inadvertently resurrect deleted data. AWS implemented these protections globally, extending snapshot savings to all volume types.

---

## 🚀 给架构师与开发者的关键启示

> ## 🚀 Key Takeaways for Builders

* **告别手动容量调优：** 有了 EBS Adaptive Volumes，你不再需要费心预测未来的容量增长，也不必为空置空间付费。存储容量会根据实际活跃使用量动态收缩和扩展。
* **开启 `TRIM` 的前提条件：** 为了让操作系统能够识别并利用 TRIM 支持，现有的存储卷需要重新挂载到各自对应的 EC2 实例上。
* **应用层面的注意事项：** 虽然 `TRIM` 能处理标准的文件系统删除操作，但像数据库这类会预先分配超大单体文件的应用，仅仅删除表内部的几行记录并不会自动向底层释放存储空间。
* **自动化容量管理：** 不同于传统的存储区域网络 (Storage Area Network, SAN) 配置模式——管理员必须手动紧盯并清理空闲存储池，EBS 会在幕后全自动管理数据放置、指令排序以及底层的物理容量调度。

> * **No More Manual Right-Sizing:** With EBS Adaptive Volumes, you no longer need to predict future growth or pay for empty space. Storage dynamically contracts and expands based on active usage.
> * **The `TRIM` Prerequisite:** For the operating system to recognize and leverage TRIM support, existing volumes must be reattached to their respective EC2 instances. 
> * **Application-Level Caveats:** While `TRIM` handles standard filesystem deletions, applications like databases that preallocate large, monolithic files will not automatically release space simply by deleting internal rows.
> * **Automated Capacity Management:** Unlike traditional Storage Area Network (SAN) provisioning models where administrators must manually police free pools, EBS automatically manages placement, ordering, and underlying physical capacity behind the scenes.
