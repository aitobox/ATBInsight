---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-12-17
hide:
  - navigation
tags:
  - Varnish
  - VMOD
  - 负载均衡
  - C语言
  - 后端开发
title: "编写 Varnish Director：自定义负载均衡器与后端开发指南"
---

# 编写 Varnish Director：自定义负载均衡器与后端开发指南

> # Writing a Director

### 文章背景与核心概要

在高性能 HTTP 缓存服务器 Varnish 中，面对复杂的流量调度和多样化的后端服务需求，内置的常规负载均衡器有时难以满足所有业务场景。实际上，Varnish 具备极强的可扩展性，允许开发者通过 VMOD (Varnish Modules) 编写自定义的 Director (调度器) 与后端节点。在 Varnish 的底层架构里，Backend (后端) 本质上只是 Director 的一种特殊形式，二者共享同一套核心接口。本文将带你深入理解 `struct director` 接口与 Varnish 运行时 (Varnish Run-Time, VRT) API 的工作原理，梳理开发自定义负载均衡器、动态后端、健康探测以及非 HTTP 协议后端的关键步骤。

---

## 摘要

> ## Summary

Varnish 允许开发者利用 VMOD (Varnish Modules) 编写自定义的 Director (调度器) 和后端节点 (Backend)。虽然 Varnish 已经内置了通用的调度器和原生后端实现，但只要实现 `struct director` 接口并结合 Varnish 运行时 (Varnish Run-Time, VRT) API，你就能自由打造定制化的负载均衡器、动态后端，甚至支持全新后端通信协议的扩展组件。

> Varnish allows developers to write custom directors and backends using VMODs (Varnish Modules). While Varnish includes built-in general-purpose directors and native backends, you can create custom load balancers, dynamic backends, and entirely new backend protocols by implementing the `struct director` interface and utilizing the Varnish Run-Time (VRT) API.

---

## 后端与调度器的本质区别

> ## Backends vs Directors

直觉上，人们通常把 Backend 看作具体的服务端节点，把 Director 看作负责分发流量的负载均衡器。然而在 Varnish 的底层实现中，Director 才是一个更为通用的抽象概念，而所谓的 Backend 不过是 Director 的一种具体特例。在 C 语言代码层面，这两者都统一由 `struct director` (即类型别名 `VCL_BACKEND`) 来表示。

> The intuitive classification for a backend is an endpoint, and a director is a load balancer. However, under the hood, a director is a generic concept, and a backend is simply a specific kind of director. In C, both are represented by `struct director` (the `VCL_BACKEND` typedef).

一个 Director 主要由两部分构成：

> A director consists of:

* **类型定义 (`type`)：** 包含一组操作函数，同一类型的所有实例都共用这套操作逻辑。
* **实例属性：** 包含诸如 `vcl_name` 这样的实例标识，以及该类型专属的私有数据。

> * A specific `type` with a set of operations identical for all instances of that type.
> * Instance-specific attributes such as a `vcl_name` and `type`-specific private data.

### 实现步骤

> ### Implementation Steps

实现一个自定义 Director 的核心流程如下：

> To implement a director:

1. 编写接口所需的各类回调函数。
2. 填充 `struct vdi_methods` 结构体，填入你的 Director 类型名称和相应的函数指针 (如果提供了 `healthy` 回调函数，就代表该 Director 具备动态判断自身健康状态的能力)。
3. 在构造函数或初始化例程中，分配并初始化私有配置状态，然后调用 `VRT_AddDirector()`，传入你的 `struct vdi_methods`、状态指针以及用于格式化实例名称的 printf 模板。
4. 实现能够返回 `VCL_BACKEND` 类型的 VMOD 方法或函数。
5. 在析构函数或收尾清理函数中，调用 `VRT_DelDirector()` 注销调度器。
6. 实现 `destroy` 回调函数，确保当所有引用都被释放后，能够妥善清理 Director 占用的私有状态资源。

> 1. Implement the required functions.
> 2. Fill a `struct vdi_methods` with your director type name and function pointers. (The presence of a `healthy` callback indicates the director can dynamically determine its health state).
> 3. In your constructor or initialization routine, allocate and initialize your private configuration state and call `VRT_AddDirector()` with your `struct vdi_methods`, your state pointer, and a printf format for the instance name.
> 4. Implement methods or functions returning `VCL_BACKEND`.
> 5. In your destructor or finalizer, call `VRT_DelDirector()`.
> 6. Implement a `destroy` callback to clean up the director's private state once all references are gone.

*注：虽然普通的 VMOD 函数也能直接返回 Director，但在实际开发中，采用面向对象的方式 (通过对象及其方法) 来管理通常更加自然直观。*

> *Note: While VMOD functions can return directors, using objects and methods is typically more natural.*

---

## 负载均衡型调度器

> ## Load Balancing Directors

负载均衡型 Director 会把承担相同角色的多个后端归为一组，并按照特定策略 (例如轮询或哈希算法) 从中挑选出目标节点。

> Load balancing directors group backends sharing the same role and pick them according to a specific strategy (such as round-robin or hash). 

* 通过实现 `resolve` 函数来定义后端节点的选取逻辑。请求会沿着 Director 链条逐层向下解析，直到抵达“叶子节点” (即不再包含 `resolve` 函数、直接负责发起实际后端请求的末端 Director) 为止。
* 负载均衡型 Director 需要使用 `VRT_Assign_Backend()` 来引用其他 Director，同时**必须**实现对应的 `release` 回调函数，以确保这些引用能够在合适的时机被正确释放。

> * Implement the `resolve` function to dictate how backends are chosen. Directors are traversed until a "leaf director" (which lacks a `resolve` function and makes the actual backend request) is reached.
> * Load balancing directors use `VRT_Assign_Backend()` to reference other directors and *must* implement a `release` callback to release those references properly.

---

## 静态调度器

> ## Static Directors

如果某些 Director 的生命周期确定与 VCL 完全一致 (也就是说，在 VCL 进入冷态即 `cold` 状态之前它们绝不会被销毁)，那么可以直接调用 `VRT_StaticDirector()`，从而省去引用计数带来的额外性能开销。

> Directors guaranteed to have a lifetime matching the VCL (i.e., they are not destroyed before the VCL goes cold) can call `VRT_StaticDirector()` to bypass reference counting overhead.

---

## 动态后端

> ## Dynamic Backends

如果你希望在不重新加载 VCL 配置的情况下，按需动态添加或移除基于 TCP 或 Unix 域套接字 (Unix Domain Socket, UDS) 的 HTTP/1 后端，就可以充分利用动态后端机制。

> If you need to add and remove HTTP/1 over TCP or UDS backends on-demand without reloading your VCL, you can leverage dynamic backends. 

* VCL 编译器会将配置中的后端声明转换为 `struct vrt_backend` 结构体；随后，Varnish 会在加载 VCL 时调用 `VRT_new_backend` (或 `VRT_new_backend_clustered`) 来创建实例。
* 动态后端默认绑定于所属 VCL 的生命周期，但你也可以随时调用 `VRT_delete_backend` 显式将其删除。
* 底层通过引用计数机制来管理未被引用的后端实例的销毁过程。
* 动态后端只能在 VCL 处于温热态 (warm) 时创建。如果你需要在独立后台线程中动态创建后端，就必须订阅相关的 VCL 生命周期事件。

> * The VCL compiler translates backend declarations into a `struct vrt_backend`. Varnish then calls `VRT_new_backend` (or `VRT_new_backend_clustered`) during VCL load.
> * Dynamic backends are bound to their VCL's lifespan but can be explicitly deleted anytime using `VRT_delete_backend`.
> * Reference counting manages the destruction of unreferenced backends.
> * Dynamic backends can only be created when the VCL is warm. If created via independent threads, you must subscribe to VCL events.

---

## 健康检查探测

> ## Health Probes

VCL 程序可以通过调用 `BOOL healthy(BACKEND be)` 来实时查询某个 Director 的健康状况。

> VCL programs can query a director's health using `BOOL healthy(BACKEND be)`. 

* Director 可以通过实现 `healthy` 函数来主动上报自身健康状态；如果未实现该函数，系统会默认它始终处于健康状态。
* 对于负载均衡型 Director 而言，通常只要其下属的后端节点中至少有一个处于健康状态，整个调度器就被视为健康。
* 对于动态后端，你只需在 `struct vrt_backend` 中指定 `probe` 字段，Varnish 就会自动接管并运行整套健康探测基础设施。

> * A director reports its health via the `healthy` function; otherwise, it is always considered healthy.
> * For load balancing directors, health typically means having at least one healthy underlying backend.
> * For dynamic backends, you assign the `probe` field in the `struct vrt_backend`, and Varnish manages the probing infrastructure automatically.

---

## 自定义协议后端

> ## Custom Backends

如果你想让 Varnish 使用除 TCP 或 UDS 上的 HTTP/1 之外的其他协议 (比如 UDP 或完全自定义的私有协议) 与上游通信，就必须从头实现一个自定义后端。

> If you want Varnish to communicate over protocols other than HTTP/1 over TCP or UDS (such as UDP or a custom protocol), you must implement a custom backend.

* **日志记录：** 在实现 `gethdrs` 方法时，请使用 `VSL*` 系列函数 (定义在 `cache/cache.h` 中) 将响应状态码、协议类型和请求头等信息记录到日志中，方便后续调试排查。
* **数据结构：** 为了直接复用原生后端的语义而不必编写重复代码，建议使用 `VRT_BACKEND_FIELDS` 和 `VRT_BACKEND_PROBE_FIELDS` 宏来定义字段，并借助 `VRT_BACKEND_HANDLE` 与 `VRT_BACKEND_PROBE_HANDLE` 宏来自动完成数据拷贝工作。

> * **Logging:** When implementing the `gethdrs` method, use the `VSL*` family of functions (found in `cache/cache.h`) to log response codes, protocols, and headers for debugging.
> * **Data Structures:** To mirror native backend semantics without duplicating code, use the macros `VRT_BACKEND_FIELDS` and `VRT_BACKEND_PROBE_FIELDS`. Data copying can be automated using `VRT_BACKEND_HANDLE` and `VRT_BACKEND_PROBE_HANDLE`.
