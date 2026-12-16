---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-17
hide:
  - navigation
tags:
  - Varnish
  - 共享内存
  - VSM
  - 容器化
  - 系统架构
title: "VSM 深度解析：Varnish 共享内存日志与统计机制"
---

# VSM 深度解析：Varnish 共享内存日志与统计机制

> # VSM: Shared Memory Logging and Statistics

### 文章背景与核心概要

作为一款主打极致吞吐量的 HTTP 缓存加速引擎，Varnish 在导出运行参数、访问日志和性能统计数据时，并没有选择传统磁盘文件，而是采用了速度更快、开销更低的共享内存 (Shared Memory) 架构。这套名为 Varnish 共享内存 (Varnish Shared Memory, VSM) 的核心机制，通过巧妙的无锁只读设计与“稳定存储”冷却窗口，既保证了多线程写入的一致性，又彻底避免了外部日志采集工具因网络卡顿反过来阻塞主服务。本文将系统剖析 VSM 的底层数据结构、并发同步原理、在 Docker 与 Kubernetes 容器环境中的跨命名空间部署技巧，以及常见 `mlock()` 内存锁定告警的排查与解决方案。

---

## 摘要

> ## Summary

本文全面概述了 **Varnish 共享内存 (Varnish Shared Memory, VSM)** 这一核心机制——Varnish 正是依靠它来高效导出运行参数、日志记录与统计指标的。文中详细介绍了其底层架构、Varnish 如何在不依赖重型读锁的情况下确保线程安全的数据访问、在容器化环境中运行 VSM 的注意事项，以及内存锁定 (`mlock`) 告警的排查方法。

> This document provides an overview of **Varnish Shared Memory (VSM)**, the core mechanism Varnish uses to export parameters, logs, and statistics efficiently. It covers the underlying architecture, how Varnish ensures thread-safe data access without relying on heavy locking mechanisms for readers, considerations for running VSM in containerized environments, and troubleshooting memory locking (`mlock`) warnings.

---

## 简介

> ## Introduction

Varnish 之所以选择共享内存来导出参数、日志和统计数据，是因为它的读写速度远胜于普通文件，系统开销也低得多。

> Varnish uses shared memory to export parameters, logging, and statistics because it is faster and much more efficient than regular files. 

**Varnish 共享内存 (VSM)** 是负责管理整套共享内存文件集合的底层机制。每个共享内存文件内部由多个内存块 (chunk) 组成，每个内存块都通过一个二元组名称 `(class, ident)` 来唯一标识。

> **Varnish Shared Memory (VSM)** is the overall mechanism maintaining sets of shared memory files. Each file consists of a chunk of memory identified by a two-part name: `(class, ident)`.

* **Class (类别)：** 用于指明该内存块中存储的数据类型。常见示例包括：
  * `Arg`：用于建立与 `varnishd` 命令行接口 (CLI) 连接的启动参数。
  * `Stat`：统计计数器 (`VSC`)。
  * `Log`：日志记录 (`VSL`)。
* **Ident (标识符)：** 主要配合统计计数器使用，用于区分动态生成的指标实例 (例如 `SMA.Transient.c_bytes`)。

> * **Class:** Indicates the type of data stored in the chunk. Examples include:
>   * `Arg`: Command-line arguments useful for establishing a CLI connection to `varnishd`.
>   * `Stat`: Statistics counters (`VSC`).
>   * `Log`: Log records (`VSL`).
> * **Ident:** Primarily used with statistics counters to identify dynamic metrics (e.g., `SMA.Transient.c_bytes`).

---

## 共享内存的并发难题

> ## Shared Memory Trickery

虽然共享内存在性能上远超普通文件，但它也带来了独特的并发同步挑战：

> While shared memory offers superior performance compared to regular files, it introduces unique synchronization challenges:

* **普通文件：** 当以“追加 (append)”模式打开文件时，操作系统内核会自动保证新写入的内容不会覆盖已有数据。多个进程或线程可以各自独立地向同一个文件写入，无需额外协调。
* **共享内存：** 操作系统内核对共享内存并不提供这种天然保护。写入方必须自行确保彼此之间不会互相覆盖数据，同时还要保证外部读取方能够安全、稳定地读取这些实时变化的内存内容。

> * **Regular Files:** When opening a file in “append” mode, the operating system guarantees that writes will not overwrite existing data. Multiple processes or threads can write to the same file independently without coordination.
> * **Shared Memory:** The kernel provides no such guarantees for shared memory. Writers must ensure they do not overwrite each other while simultaneously making data access safe and possible for readers.

### 并发控制与锁机制

> ### Concurrency and Locking

* **`varnishd` 工作进程内部：** 使用互斥锁 (Mutex) 来确保内存分配、日志条目写入以及统计计数器更新的一致性。
* **对于读取方 (例如 `varnishncsa`)：** 为了防止缓慢的网络操作 (例如一条卡住的 SSH 连接) 反过来阻塞核心内容分发服务，读取方被严格设计为只读模式，完全不使用任何会影响 `varnishd` 进程运行的锁。
* **稳定存储 (Stable Storage)：** VSM 借鉴了“稳定存储”的设计理念，确保读取方在任何时刻看到的都是合法一致的数据视图。当某条数据被移除时 (例如某个后端节点从配置中被下线)，系统会预留一段“冷却期”，让读取方有充足的时间察觉这一变更。

> * **Inside `varnishd` (worker process):** Mutexes guarantee consistency across allocations, log entries, and statistics counters.
> * **For Readers (e.g., `varnishncsa`):** To prevent slow network operations (like a stalled SSH connection) from blocking content delivery, readers are strictly read-only and do not use locks that affect the `varnishd` process. 
> * **Stable Storage:** VSM relies on "stable storage" concepts to maintain a consistently valid view for readers at all times. When data is removed (such as a backend being taken out of the configuration), a "cooling off" period gives readers a chance to discover the change.

---

## Varnish 的工程实现之道

> ## The Varnish Way

1. **初始化：** 当 `varnishd` 启动时，它会打开经过锁定的共享内存文件；如果需要在同一个工作目录下运行多个 Varnish 实例，官方建议通过不同的 `-n` 参数加以区分。
2. **子进程隔离：** 每个子进程都拥有自己独立的共享内存文件，因为工作进程重启本身就标志着运行状态的全新切换。
3. **废弃旧文件：** 在条件允许的情况下，旧的共享内存文件会通过将 `alloc_seq` 字段置零的方式被标记为“已废弃”，所有 VSM 读取方都应当持续监控该字段的状态变化。
4. **链表结构与相对偏移量：** 共享内存文件内部的各个内存块组织成一个链表，每当链表结构发生变化，`alloc_seq` 就会随之更新。元数据和链表指针均采用相对于内存映射 VSM 文件起始地址的偏移量来表示，这意味着它无需被映射到固定的内存地址也能正常工作。
5. **内存分配与回收：**
   * 新分配的内存块无论实际处于文件中的哪个物理位置，都会被统一追加到链表末尾。
   * 被释放的内存块会从链表中移除，其长度字段被清零，同时更新 `alloc_seq`。但该块内存会保持原样且在 **60 秒**内不会被重新复用，以便订阅者有充分的时间感知这次释放操作。

> 1. **Initialization:** When `varnishd` starts, it opens locked shared memory files and advises using different `-n` arguments if multiple instances are run in the same working directory.
> 2. **Child Processes:** Each child process uses its own shared memory files, as a worker process restart marks a clean break in operations.
> 3. **Abandoning Old Files:** Where possible, old shared memory files are marked as abandoned by setting the `alloc_seq` field to zero. All VSM readers should monitor this field.
> 4. **Linked Lists and Offsets:** Chunks inside the shared memory file form a linked list. Whenever the list changes, `alloc_seq` is updated. Metadata and linked lists use offsets relative to the start address of the memory-mapped VSM file, meaning it does not need to be mapped at any particular fixed address.
> 5. **Allocation and Deallocation:** 
>    * New chunks are appended to the list regardless of their physical location in the file.
>    * Freed chunks are removed from the linked list, their length is set to zero, and `alloc_seq` is updated. They remain untouched and un-reused for **60 seconds** to allow subscribers time to notice the deallocation.

**API 参考：** 头文件 `<vapi/vsm.h>` 提供了用于访问 VSM 文件的官方支持接口。

> 💬 [原文引用 / Original Quote]:
> **API Reference:** The include file `<vapi/vsm.h>` provides the supported API for accessing VSM files.

---

## VSM 与容器化环境

> ## VSM and Containers

Varnish 共享内存模型能够很好地融入单一职责的容器架构中：

> The Varnish Shared Memory model integrates well into single-purpose containers:

* 只要将 Varnish 的工作目录以只读方式挂载共享，VSM 读取方就可以与宿主机上的 `varnishd` 实例并排运行在各自独立的容器中。
* **进程命名空间：** 在 Linux 环境下，如果 `varnishd` 与 VSM 读取方共享同一个进程命名空间 (PID Namespace)，读取方就可以依赖 `varnishd` 公布的进程号 (PID) 来确认管理进程和缓存进程是否依然存活。
* **跨命名空间部署：** 当以数据卷 (Volume) 形式在不同容器之间共享 Varnish 工作目录时，跨命名空间的 PID 将不再具有对应意义。为了绕过基于 PID 的存活检查，必须在 VSM 读取方的环境变量中设置 `VSM_NOPID`。

> * By sharing the Varnish working directory read-only, VSM readers can run in separate containers alongside `varnishd` instances on the same host.
> * **Process Namespaces:** On Linux, if `varnishd` and VSM readers share the same process namespace, readers rely on the PID advertised by `varnishd` to verify that manager and cache processes are alive.
> * **Cross-Namespace Setups:** When exposing the Varnish working directory as a volume across different containers, PIDs are no longer relevant across namespaces. To bypass PID-based liveness checks, the variable `VSM_NOPID` must be present in the environment of the VSM readers.

---

## 告警排查：`mlock()` 锁定 VSM 失败

> ## Warning: `mlock()` of VSM Failed

为了发挥最佳性能，所有 VSM 数据都必须始终驻留在物理内存 (RAM) 中。在启动阶段，Varnish 会尝试将全部 VSM 区域锁定到内存里。如果系统对 `RLIMIT_MEMLOCK` 的限制设置得过于严格，该操作就会失败，并在标准错误输出或系统日志 (syslog) 中打印如下告警：

> For optimal performance, all VSM must reside in RAM at all times. At startup, Varnish attempts to lock all VSM into memory. If `RLIMIT_MEMLOCK` is configured too strictly, this operation fails, and a warning is logged to standard error or syslog:

```text
Info: Child (814693) said Warning: mlock() of VSM failed: Cannot allocate memory (12)
Info: Child (814693) said Info: max locked memory (soft): 1048576 bytes
Info: Child (814693) said Info: max locked memory (hard): 1048576 bytes
```

如果你的系统配置已经确保虚拟内存绝不会被换出到磁盘 (paging)，通常可以忽略这条告警。不过，官方推荐的最佳实践依然是将 `RLIMIT_MEMLOCK` 设为 `unlimited` (无限制)，具体用法可参考 Shell 内置命令 `ulimit` 以及系统手册 `getrlimit(2)`。

> If your system configuration ensures virtual memory is never paged, this warning can generally be ignored. However, the recommended best practice is to set `RLIMIT_MEMLOCK` to `unlimited` (refer to the `ulimit` shell builtin and `getrlimit(2)` for details).

### 容器环境与内存锁定配置

> ### Containers and Memory Locking

在容器化环境中，往往需要显式调整配置来提高 `RLIMIT_MEMLOCK` 的上限：

> Containerized environments often require explicit configuration to raise `RLIMIT_MEMLOCK`:

* **Docker：** 在命令行启动参数中添加 `--ulimit=memlock=-1`。
* **Kubernetes：** 由于 Kubernetes 原生并不支持直接设置某些资源上限控制，你可以在容器的 `securityContext` 中添加 `CAP_IPC_LOCK` 权能 (Capability)，以此消除 `mlock()` 告警：

> * **Docker:** Use the `--ulimit=memlock=-1` command-line argument.
> * **Kubernetes:** Since Kubernetes natively lacks support for setting certain resource controls, you can add `CAP_IPC_LOCK` to the container’s `securityContext` to resolve `mlock()` warnings:

```yaml
securityContext:
  capabilities:
    add:
      - IPC_LOCK
```

**注意：** 添加这项权能所带来的额外安全风险微乎其微，尤其是在宿主机本身未配置交换空间 (Swap)、不会将内存换出到磁盘的情况下。

> 💬 [原文引用 / Original Quote]:
> **Note:** Adding this capability introduces minimal additional risk, especially if the host system does not page memory due to a lack of configured swap space.
