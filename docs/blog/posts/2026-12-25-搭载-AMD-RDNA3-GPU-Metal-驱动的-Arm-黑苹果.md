---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-25
hide:
  - navigation
tags:
  - Hackintosh
  - Arm
  - Metal
  - AMD GPU
  - XNU
title: "搭载 AMD RDNA3 GPU Metal 驱动的 Arm 黑苹果"
---

# 搭载 AMD RDNA3 GPU Metal 驱动的 Arm 黑苹果

> # An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs

### 文章背景与核心概要

随着 Apple 全面转向自研 Arm 芯片，传统基于 x86 架构的“黑苹果 (Hackintosh)”玩法曾一度被认为走到了尽头。然而极客社区并未止步，如今黑苹果正在 Arm 架构上迎来“2.0 时代”的复兴：开发者已经能够把 Apple 的 XNU 内核 (XNU kernel) 直接裸机运行在拥有 128 核 Ampere Altra Max 处理器的 System76 Thelio Astra 工作站以及 Raspberry Pi 5 上。更令人惊叹的是，作者借助氛围编程 (vibecoding) 打造出名为 Windfall 的原生 Arm Metal 显卡驱动，让 AMD 独立显卡 (包含 Polaris 与 RDNA3 架构) 得以在 Arm 黑苹果上发挥强劲算力，不仅能流畅运行 Xcode 编译应用，还在 Metal 计算跑分和大语言模型 (Large Language Model, LLM) 本地推理上叫板 M4 芯片。对于热爱折腾的硬件玩家而言，这无疑是一次突破系统边界的硬核实验。

---

**原文日期：** 2026 年 12 月 24 日

> **Date:** December 24, 2026

## 摘要

> ## Summary

本文探讨了“黑苹果”的复兴之路——而这一次，主战场转移到了 ARM 架构之上。通过将 Apple 的 XNU 内核原生运行在非 Apple 硬件上 (例如配备 128 核 Ampere Altra Max CPU 的 System76 Thelio Astra 工作站，以及 Raspberry Pi 5)，开发者们正在不断突破硬件兼容性的极限。再搭配一款专为 AMD 独立显卡打造的原生 ARM Metal 驱动 **Windfall**，这些机器不仅能原生启动运行 macOS、解锁惊人的处理器核心数，甚至还能为大语言模型和 Xcode 开发任务提供硬件加速——为热爱硬件折腾的极客们开启了一个激动人心的新时代。

> This article explores the revival of the Hackintosh—this time on ARM architecture. By running Apple’s XNU kernel natively on non-Apple hardware like a System76 Thelio Astra (featuring a 128-core Ampere Altra Max CPU) and a Raspberry Pi 5, developers are pushing the boundaries of what is possible. Coupled with a custom-built, native ARM Metal driver for discrete AMD GPUs named **Windfall**, these machines can run macOS natively, achieve incredible core counts, and even accelerate LLMs and Xcode tasks—ushering in an exciting era for hardware tinkering.

---

## 引言

> ## Introduction

![System76 Thelio Astra Arm Ampere Altra Max Workstation running macOS](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/thelio-astra-macos-hackintosh-hero.jpg")

这就是一台 Mac。

> This is a Mac. 

好吧……严格来说，它其实是一台搭载 Ampere Altra Max 128 核 CPU 的 Thelio Astra 工作站……但它确实在[原生启动运行 macOS 27](https://github.com/geerlingguy/macos-on-ampere)。这简直就是我梦寐以求的 Mac Pro：基于支持 UEFI 的 arm64 架构，拥有 128 颗 CPU 核心 (而且 CPU 还是可插槽更换的！)、8 条 DDR4 内存插槽、NVMe 扩展接口、双路 25 Gbps SFP28 以太网卡，以及多达 128 条 PCIe 通道。

> Well... it's actually a Thelio Astra running an Ampere Altra Max 128-core CPU... but it's [booting macOS 27 natively](https://github.com/geerlingguy/macos-on-ampere). It's the Mac Pro I always wanted: arm64 with UEFI, 128 CPU cores (with a socketed CPU!), 8x DDR4 RAM slots, NVMe expansion, dual 25 Gbps SFP28 Ethernet, and 128 lanes of PCIe.

在最近发布的一期 YouTube 视频里，我展示了这台工作站*以及一台 Raspberry Pi 5* 如何同时启动 macOS，并借助自研的 Metal 驱动程序驱动多款 AMD 独立显卡——甚至连 Raspberry Pi 5 自带的 VideoCore VII GPU 也用上了 Metal 加速！

> In a recent YouTube video, I demonstrated both this workstation *and a Raspberry Pi 5* booting macOS with custom Metal drivers for a variety of discrete AMD GPUs—as well as Metal for the Pi's own VideoCore VII GPU!

实测显示，在运行 Llama 3.2 3B 这类较小规模的大语言模型时，给 Raspberry Pi 接上一张 AMD RX 580 显卡，其 Token 生成速度就已经超越了基础款 M4 Mac mini；而插在 Thelio Astra 工作站上的 AMD RX 6700 XT，在 [Metal 计算基准测试中更是力压 M4 Pro](https://browser.geekbench.com/v7/gpu/compare/536071?baseline=534638)：

> An AMD RX 580 on the Pi beats the base model M4 Mac mini in token generation on smaller LLMs like Llama 3.2 3B. And an AMD RX 6700 XT in the Thelio Astra [beats an M4 Pro in Metal compute](https://browser.geekbench.com/v7/gpu/compare/536071?baseline=534638):

![System76 Thelio Astra Metal GPU Compute score with RX 6700 XT](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/thelio-astra-rx-6700-xt-metal-compute.jpeg")

自从在 Level 2 Jeff 频道发了一条预告片后，我就一直与 [Pectin](https://github.com/Cosmo/pectin) 和 [Project Malum](https://github.com/Cam396/ProjectMalum) 两个项目的维护者紧密合作。如今，我们已经成功跑通了 Xcode 和 iPhone 模拟器，唤醒了 Thelio Astra 上 128 个 CPU 核心中的 126 个，让 NVMe 固态硬盘跑出了 200k 每秒输入输出操作次数 (IOPS) 的性能，还让 Raspberry Pi 的 GPU 支持了双屏 120 Hz 输出——甚至连 *Rosetta* 转译器也多少能用起来了。

> Since posting a teaser on Level 2 Jeff, I've been working with the maintainers of [Pectin](https://github.com/Cosmo/pectin) and [Project Malum](https://github.com/Cam396/ProjectMalum) to get Xcode and the iPhone simulator working, 126 of 128 CPU cores on the Astra, 200k IOPS on an NVMe SSD, 120 Hz dual-display support on the Pi's GPU—even *Rosetta* works (somewhat).

当然，这套系统的流畅度还比不上 Apple 自家原装硬件，但如果你喜欢折腾，那么“黑苹果 2.0 (Arm 版)”算是真正到来了：没有任何 Apple Silicon 芯片，却能让 Apple 的 XNU 内核直接在 Arm 硬件上裸机 (bare metal) 运行。

> It's not as smooth as Apple's own hardware, but if you like tinkering, Hackintosh 2.0 (Arm edition) is finally here: Apple's XNU kernel running bare metal on Arm systems without Apple Silicon.

不过前提条件和限制也不少：这些折腾全都不受 Apple 官方支持，你必须关闭[系统完整性保护 (System Integrity Protection, SIP)](https://support.apple.com/guide/security/system-integrity-protection-secb7ea06b49/web)，而且像 Apple TV、信息 (Messages) 和 Apple Music 这类应用目前也统统无法运行——至少*目前*还不行。

> There are plenty of caveats: none of this is supported by Apple, you have to turn off [SIP](https://support.apple.com/guide/security/system-integrity-protection-secb7ea06b49/web), and you won't get things like Apple TV, Messages, or Apple Music running—at least, not *yet*.

---

## 实际体验到底怎么样？

> ## How Well Does It Work?

macOS 的大部分界面交互*确实*挺丝滑的。不过受限于 Raspberry Pi 5 和 Thelio Astra 所采用的 Arm 核心单核性能偏弱，整体响应速度远不如 Apple Silicon 那样“跟手”。大多数应用程序启动都比较慢——程序坞 (Dock) 上图标跳动的次数多得让我想起早年的 OS X 时代，当年 Steve Jobs 在发布会上还专门调侃过[启动 Internet Explorer 时图标要跳多少下](https://youtu.be/6KJZLiic2F8?t=3564)。

> Much of the macOS UI *is* pretty smooth. But due to the anemic Arm cores used on the Pi 5 and Thelio Astra, it's not as 'snappy' as Apple Silicon. Most apps launch slowly—the number of bounces reminds me of the early OS X days, when Steve Jobs would talk about [how many bounces it took to launch Internet Explorer](https://youtu.be/6KJZLiic2F8?t=3564).

另外，超频也能给 Raspberry Pi 带来明显的性能提升。我自己的所有测试都是在默认频率下完成的，不过前面提到的 Pectin 演示视频，则是把 Raspberry Pi 的 CPU 和 GPU 都超频到*高得多*的频率后录制的。

> Also, the Pi gets a boost with overclocks. My own testing was all done stock, but the Pectin demo above was recorded on a Pi running at a *much* higher CPU/GPU overclock.

但并不是所有内容都能享受到 GPU 加速。我们在 Safari 浏览器的 Metal 加速上踩了不少坑，导致部分界面渲染仍然只能由 CPU 硬扛，一遇到这种情况就会卡顿。系统自带的天气 (Weather) 应用尤其吃资源，不过我们[正在稳步推进适配工作](https://github.com/Cosmo/pectin/pull/47)，以支持渲染雨雪等各种炫酷的动态天气特效。

> Not everything is accelerated, though. We've run into bugs with Safari's Metal acceleration, so some parts of the UI still hit the CPU. When that happens, it's sluggish. The included Weather app is especially heavy, though [we're making progress](https://github.com/Cosmo/pectin/pull/47) supporting all the fancy features like rendering precipitation.

![Janky desktop on macOS with ghosting windows](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/macos-janky-desktop-windows-ghosting.jpg")

我在早期做 GPU 测试时，经常会遇到上面截图里的“鬼畜”画面：背景窗口出现“残影 (ghosting)”、窗口边角变黑，或者部分玻璃拟态 (Glass UI) 特效变得半透明异常。好在把报错信息和日志直接丢给 Claude 后，这些问题很快就迎刃而解了。

> A lot of the GPU testing I did resulted in screens like the above, where background windows were 'ghosting', corners of windows turned black, or bits of Glass UI effects would turn translucent. But throwing the errors and logs at Claude made short work of it.

![Xcode compiling an app on the Thelio Astra](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/xcode-compiling-app-macos-thelio-astra.jpg")

花了一周时间修掉几百个渲染 Bug 之后，现在几乎所有应用都能完美运行了——尽管仍有少数界面还没吃上 Metal 加速。我已经能够顺畅地在 Xcode 里编译构建我自己的 [BetterSystemSettings](https://github.com/geerlingguy/BetterSystemSettings) 应用，全程毫无障碍。

> After a week debugging a few hundred rendering issues, almost every app works flawlessly, even if a few still don't get Metal speedups. I was able to build my [BetterSystemSettings](https://github.com/geerlingguy/BetterSystemSettings) app in Xcode without issue.

---

## 在 Mac 上塞进 128 个 CPU 核心？

> ## 128 CPU Cores on a Mac?

我还想试试看，能不能彻底榨干这台 Thelio Astra 的全部 128 颗 CPU 核心和 512 GB DDR4 ECC 纠错内存。

> I also wanted to see if I could take advantage of all the Thelio Astra's 128 CPU cores and 512 GB of DDR4 ECC RAM.

单论核心数量，128 核可是远远甩开了只有 36 核的 [M5 Ultra](https://www.apple.com/mac-studio/)。但很快我发现，Apple 在系统里设了一道延续多年的[硬编码限制 (hardcoded limit)](https://github.com/apple-oss-distributions/xnu/blob/xnu-12377.121.6/osfmk/arm/cpu_data_internal.h#L64)，把最大核心数死死卡在了 64 核；想要突破这层天花板，就必须对 XNU 内核动点“小手术”。

> The CPU cores, at least, are far beyond the number of cores (36) in the [M5 Ultra](https://www.apple.com/mac-studio/). But I found out Apple has a [hardcoded limit](https://github.com/apple-oss-distributions/xnu/blob/xnu-12377.121.6/osfmk/arm/cpu_data_internal.h#L64) of 64 cores that's been there for years, and getting beyond that limit required a little XNU kernel hacking.

![126 Cores on a Mac on the Thelio Astra in Activity Monitor](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/126-core-thelio-astra-macos-activity-monitor.jpg")

在运行我的 [top500 HPL 基准测试](https://github.com/geerlingguy/top500-benchmark)时，这 126 个核心在 CPU 双精度浮点 (FP64) 算力上跑出了 [1.6 Teraflops 的成绩](https://github.com/geerlingguy/top500-benchmark/issues/104)，这与我在 [Linux 下跑满 128 核的结果](https://github.com/geerlingguy/top500-benchmark/issues/44)几乎不相上下。作为对比，我去年测过的一台单路 M3 Ultra 最高跑到过 1.3 Tflops (详见[去年的测试记录](https://github.com/geerlingguy/top500-benchmark/issues/89))，不过我还没测过 M5 Ultra 机型，所以还不确定究竟哪台 Mac 才是真正的 CPU FP64 性能王者……有趣的是，无论是 Linux 还是 [Windows on Arm](https://www.jeffgeerling.com/blog/2025/system76-built-fastest-windows-arm-pc/)，面对 100 多个 CPU 核心都泰然处之，偏偏 macOS 非得让你改内核才肯认账！

> 126 cores achieved [1.6 Teraflops on the CPU](https://github.com/geerlingguy/top500-benchmark/issues/104) (FP64) running my [top500 HPL benchmark](https://github.com/geerlingguy/top500-benchmark). That's on par with what I get on all [128 cores in Linux](https://github.com/geerlingguy/top500-benchmark/issues/44). A single M3 Ultra I [tested last year](https://github.com/geerlingguy/top500-benchmark/issues/89) got up to 1.3 Tflops, but I haven't measured an M5 Ultra machine, so I'm not sure what Mac would hold the record for fastest FP64 performance on its CPU... It's funny how neither Linux nor [Windows on Arm](https://www.jeffgeerling.com/blog/2025/system76-built-fastest-windows-arm-pc/) are bothered by 100+ CPU cores, but the Mac requires some kernel hacking!

---

## CPU 基准测试

> ## CPU Benchmarks

我跑了一系列基准测试来摸清这套系统的底细。单看每个 CPU 核心的表现确实不算亮眼 (只比 Raspberry Pi 5 上的 A76 核心略快一点)，但在高度并行的工作负载下，64 到 126 颗 Neoverse N1 核心不仅能轻松碾压所有中低端 Apple Silicon 型号，甚至能与 32 到 36 颗最顶尖的 Apple Silicon 核心打得难解难分。

> I ran a variety of benchmarks to get a feel for the system. Individual CPU cores are not that impressive (only slightly faster than a Pi 5's A76 cores), but for highly parallel workloads, 64-126 Neoverse N1 cores best all the lower-end Apple Silicon SKUs, and are neck and neck with 32-36 of the fastest Apple Silicon cores.

---

## GPU 基准测试

> ## GPU Benchmarks

CPU 只是开胃菜，用 Ampere 硬件玩黑苹果真正令人兴奋的地方，在于那块 ASRock Rack 主板把足足 128 条 PCIe Gen 4 通道毫无保留地全部开放给了我。

> The CPU is one thing, but the more fun part of running Ampere hardware for a Hackintosh is access to 128 lanes of PCIe Gen 4, on an ASRock Rack motherboard that exposes it all to me.

Thunderbolt 5 在视频输出上虽然能达到 120 Gbps，但它的 PCIe 隧道传输上限仅有区区 64 Gbps (相当于 PCIe Gen 4 x4)。而 Thelio Astra 主板上的每一条 PCIe Gen 4 x16 插槽带宽都高达 **252 Gbps**。这意味着无论你花大价钱买多高端的外接显卡坞 (eGPU dock)，带宽都*远不能*与之相提并论。诚然，M 系列芯片采用片上统一内存，内置 GPU 本身不需要走 PCIe 总线；但中低端 Apple Silicon 的内存带宽，跟如今新款独立显卡配备的 GDDR6 和 GDDR7 显存 (VRAM) 相比，还是差了一大截。

> Thunderbolt 5 only hits 120 Gbps for displays—PCIe tunneling maxes out at just 64 Gbps (PCIe Gen 4 x4). But the PCIe Gen 4 x16 slots on the Thelio Astra each hit **252 Gbps**. That means no matter how expensive your eGPU dock is, you won't get *nearly* the same bandwidth. M-series chips, of course, have on-chip memory, so their built-in GPUs don't need that bus. But lower-end Apple Silicon memory speed is a far cry from modern GDDR6 and GDDR7 VRAM on newer discrete GPUs.

如今我终于有了一台带标准 PCIe 插槽的 Arm 工作站，为了在 Arm 版 macOS 上释放 AMD 独立显卡的威力，我通过氛围编程写出了一套原生 Arm Metal 驱动，并给它取名为 [Windfall](https://github.com/geerlingguy/windfall)。

> To harness the power of discrete AMD GPUs on macOS on Arm, now that I finally have a workstation with PCIe slots, I vibecoded a native Arm Metal driver for AMD GPUs, and named it [Windfall](https://github.com/geerlingguy/windfall).

Windfall 既可以搭配 Pectin 使用，也能兼容 Project Malum；至少在理论上，它能支持所有 Polaris 架构的 AMD 显卡。

> Windfall works with either Pectin or Project Malum, and adds support for any Polaris-class card, at least in theory.

![Geekbench 7 Metal Benchmarks](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/benchmarks/geekbench-7-metal.png")

Geekbench 作为一款基准测试工具虽然有其局限性，但它经常能揪出 GPU 驱动里的潜在 Bug，以及 Arm 架构上像 NEON 这类加速单元的故障。这一次也不例外——仅仅修复了几个 Metal 驱动的 Bug，跑分成绩就直接飙升了一个数量级！

> Geekbench has its flaws as a benchmarking tool, but it often uncovers bugs in GPU drivers and faults in accelerators like NEON on Arm. And this time was no exception—fixing just a few Metal driver bugs increased the score by an order of magnitude!

从数据中可以看到，同一张显卡插在 Raspberry Pi 上的表现要比在 Thelio Astra 上稍逊一筹，罪魁祸首正是 PCIe 带宽。对于那些需要频繁跨总线拷贝数据的测试项目，Raspberry Pi 只有单条 PCIe Gen 3 x1 通道 (8 GT/s)，完全跟不上 Thelio Astra 的 PCIe Gen 4 x16 (16 GT/s) 通道。

> As you can see, the same GPU performs a bit worse on the Pi than the Astra, and that comes down to PCIe bandwidth. The Pi's single PCIe Gen 3 x1 lane (8 GT/s) can't keep up with the Astra's PCIe Gen 4 x16 (16 GT/s) for tests that require copies across the bus.

目前我已经为部分 RDNA3 架构的 AMD GPU 添加了支持，接下来还会测试带宽更高的 RDNA4 显卡。因此我预计在不久的将来，这套方案在原生 Metal 算力上至少能逼近 M3 Ultra 的水准。

> I've already added support for some RDNA3-generation AMD GPUs, and will be testing RDNA4 GPUs with even higher bandwidth, so I expect to compete at least closer to the M3 Ultra at some point, in terms of raw Metal performance.

而且哪怕只是这些老款 AMD 显卡，凭借其充裕的显存带宽，也足以让大语言模型的推理性能大幅跃升：

> And even on these older AMD GPUs, their memory bandwidth drastically increases LLM performance:

我用 `llama-bench` 测试了好几款模型，其中包括刚刚发布的 Qwen4 35B A3B 混合专家 (Mixture of Experts, MoE) 模型。测试结果清楚地表明，影响推理速度的远不止 GPU 算力和显存本身——一旦模型太大、无法*全部*塞进显卡显存时，Raspberry Pi 捉襟见肘的 PCIe 总线带宽就会拖垮某些模型布局的性能。

> I ran a number of models with `llama-bench`, including the just-released Qwen4 35B A3B MoE model. The results show how more than just raw GPU/VRAM performance matters; on the Pi, its starved PCIe bus cripples certain LLM layouts when you can't fit *everything* in the GPU's own VRAM.

让我感到惊喜的是，llama.cpp 几乎不费吹灰之力就在这套驱动上跑通了。相比之下，我花在排查界面渲染 Bug 上的时间，比调试计算加速那几处小改动要多出*太多*。

> I was surprised to have llama.cpp working so easily with this driver. UI rendering bugs took *much* more time to resolve than the few tweaks I had to make for accelerated compute.

---

## 远程访问

> ## Remote Access

![Remote access IP KVM setup with switches and Fingerbot for Raspberry Pi eGPU and macOS testing](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/remote-access-setup-macos-raspberry-pi-egpu-dock.jpg")

我一直致力于优化硬件测试环境的远程访问体验，而这一次我终于把整套方案做到了极致。如上图所示，整套装备包括：

> I've always tried optimizing my hardware testing setups for easier remote access, and this time I finally took it all the way. Pictured above:

1. Raspberry Pi 5 (搭配一块 [HackerGadgets M.2 HAT](https://hackergadgets.com/products/nvme-hat-2242) 扩展板和一根 [M.2 转 Oculink 信号中继线](https://amzn.to/47yPrwP))
2. [GLiNet Comet KVM](https://link.amazon/B08lPgpMD) 远程控制终端
3. [JetKVM](https://jetkvm.com/jetkvm) IP KVM 设备
4. [GLiNet Fingerbot](https://link.amazon/B0hai2kiM) 机械手指开关 (用来远程按压 [Minisforum DEG1 外接显卡坞](https://link.amazon/B0hHoG7Xu) 的电源按钮)
5. [ThirdReality Zigbee 智能插座](https://link.amazon/B09qSoz8U) (用于功耗监测与远程断电重启)
6. [Raspberry Pi Debug Probe](https://www.raspberrypi.com/products/debug-probe/) 调试探针

> 1. Raspberry Pi 5 (with a [HackerGadgets M.2 HAT](https://hackergadgets.com/products/nvme-hat-2242), and an [M.2 to Oculink redriver](https://amzn.to/47yPrwP))
> 2. [GLiNet Comet KVM](https://link.amazon/B08lPgpMD)
> 3. [JetKVM](https://jetkvm.com/jetkvm)
> 4. [GLiNet Fingerbot](https://link.amazon/B0hai2kiM) (to push the [Minisforum DEG1 eGPU dock](https://link.amazon/B0hHoG7Xu)'s power button)
> 5. [ThirdReality Zigbee Smart Outlets](https://link.amazon/B09qSoz8U) (for power monitoring and remote power control)
> 6. [Raspberry Pi Debug Probe](https://www.raspberrypi.com/products/debug-probe/)

虽然还有一两处小遗憾，但凭借这套组合拳，无论我在世界哪个角落，几乎都能从 Raspberry Pi 或显卡出现的*任何*死机故障中远程恢复。

> There are a couple of things still lacking, but with this setup I can recover from almost *any* failure scenario on the Pi or GPU from anywhere.

相比之下，Thelio Astra 工作站要省心很多，因为它自带独立于主系统运行的服务器级基板管理控制器 (Baseboard Management Controller, BMC)；不过借助上面这套外置装备，我几乎可以为任何待测硬件复刻出同样的远程管理能力。

> The Thelio Astra is a lot easier owing to its built-in server BMC (Baseboard Management Controller), which runs independent of the rest of the system, but I can replicate almost all that functionality with the gear above for almost any hardware under test.

![Claude Code remote controlling a JetKVM with MCP for macOS on Pi](src="/blog/2026/thelio-astra-hackintosh-with-amd-gpu/claude-code-control-jetkvm-mcp-pi-macos.jpg")

另一个*极其*实用的功能是 JetKVM [内置的模型上下文协议 (Model Context Protocol, MCP) 服务器](https://jetkvm.com/agents)。我可以直接把它接入各类 AI 工具链中，让 AI 能够精细地查看甚至接管所连接的测试主机，连 JetKVM 自身的管理也能一并交给 AI 处理！

> The other *extremely* useful feature was JetKVM's [built-in MCP server](https://jetkvm.com/agents). I could connect it directly to AI harnesses, allowing them fine-grained control over viewing or controlling the attached system, or even managing the JetKVM itself!

---

## 总结：这么折腾到底有什么用？

> ## Conclusion: Is It Useful?

常有人问我：为什么要折腾这个？把 macOS 装在 Raspberry Pi 上，或者攒一台黑苹果工作站，到底有什么实际用途？

> I'm often asked: why do this? What use is there for macOS on a Pi, or a Hackintosh workstation?

对我来说，这满足了一种技术探索欲：让硬件按照厂商从未设想过的方式运转起来，再看看自己究竟能从中压榨出多少性能。尤其是看到老旧硬件因此焕发新生时，那种成就感就更棒了！

> It scratches an itch for me: getting hardware working in ways it was never intended, and then seeing how much performance I can squeeze out of it. Even better when it's older hardware that might get new life!

而从更务实的角度看，我认为这套玩法在以下两个场景下颇具实用价值：

> More practically, there are two use cases where I think this setup could be useful:

1. **硬件隔离的 macOS 持续集成 (Continuous Integration, CI)：** 我大部分测试用的都是一块 8GB 版本的 Raspberry Pi 5 (现在卖 175 美元，我当年 80 美元入手的！)。如果只是用来当一个轻量级 CI 构建节点或应用打包机，跟二手 M1 Mac mini 相比它其实并不差。速度固然慢一些，但开发流水线并不总是唯速度论。
2. **在 Mac 上体验 126 颗 Arm 核心与 128 条 PCIe 通道** (真希望 Apple 还能像过去那样造出可扩展性拉满的 Mac Pro……)。

> 1. **Hardware-isolated macOS CI:** I did most of my testing with a $175 8GB Pi 5 (bought when they were $80!). For a tiny CI runner or app builder, that's not bad compared to a used M1 Mac mini. It's obviously slower, but speed isn't always everything.
> 2. **Experimenting with 126 Arm cores and 128 lanes of PCIe on a Mac** (I wish Apple still made Mac Pros like they used to...).

诚然，在这些机器上跑 Linux 既省事又可能更高效。但平心而论，macOS 的界面打磨精致度确实胜过我用过的任何一款 Linux 发行版。我并不指望会有大批人照着我的路子去攒一台这样的黑苹果，但看到黑苹果以 Arm 的姿态重归视野，依然让我欣喜不已。

> Running Linux on these machines is easier and probably more efficient. But macOS does have more UI polish than any Linux distro I've used. I don't think a ton of people will build a Hackintosh like mine, but I still take joy in the return of the Hackintosh—this time on Arm.

---

## 相关资源

> ## Resources

* **Pectin：** [https://github.com/Cosmo/pectin](https://github.com/Cosmo/pectin)
* **Project Malum：** [https://github.com/Cam396/ProjectMalum](https://github.com/Cam396/ProjectMalum)
* **Windfall (AMD Metal 驱动)：** [https://github.com/geerlingguy/windfall](https://github.com/geerlingguy/windfall)
* **macOS on Ampere：** [https://github.com/geerlingguy/macos-on-ampere](https://github.com/geerlingguy/macos-on-ampere)

> * **Pectin:** [https://github.com/Cosmo/pectin](https://github.com/Cosmo/pectin)
> * **Project Malum:** [https://github.com/Cam396/ProjectMalum](https://github.com/Cam396/ProjectMalum)
> * **Windfall (AMD Metal Driver):** [https://github.com/geerlingguy/windfall](https://github.com/geerlingguy/windfall)
> * **macOS on Ampere:** [https://github.com/geerlingguy/macos-on-ampere](https://github.com/geerlingguy/macos-on-ampere)
