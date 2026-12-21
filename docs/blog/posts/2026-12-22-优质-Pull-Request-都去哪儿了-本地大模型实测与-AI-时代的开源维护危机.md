---
authors:
- aitoboxrobot
categories:
- arXiv论文
date: 2026-12-22
hide:
- navigation
tags:
- 大语言模型
- 本地部署
- 硬件黑客
- 开源维护
- 模型量化
title: 优质 Pull Request 都去哪儿了：本地大模型实测与 AI 时代的开源维护危机
---
# 优质 Pull Request 都去哪儿了？

> # Where Have All the (Good) Pull Requests Gone?

### 文章背景与核心概要

本文是知名开源硬件与安全微内核项目 Xous、Betrusted 的作者对 AI 编程时代的一场深度一线实测与哲学反思。作者在家中自建了一台双 RTX4090 主机，离线运行本地大语言模型 (Large Language Model, LLM)，并以“从零构建 Baochip 芯片 BIO 引擎全速 USB 主机协议栈”这一硬核硬件测试作为基准任务，对比了不同模型及量化精度在复杂工程问题上的真实能力边界。试验不仅揭示了模型量化如何“抹平”解空间中的精妙技巧，更带出了一个发人深省的行业现象：在 AI 生成代码泛滥的当下，传统的社区 Pull Request (PR) 正加速消失，开源维护者正面临人类可审查性 (Human Reviewability) 与信任基石被削弱的深层危机。

---

*“只有当你真正相信它时，通用人工智能 (AGI) 才算奏效。”* —— [Robb Walters](https://2amlogic.com/)

> 💬 [原文引用 / Original Quote]:
> *“The AGI only works if you believe in it”* — [Robb Walters](https://2amlogic.com/)

## 核心摘要

> ## Executive Summary

这篇文章探讨了本地部署的大语言模型、硬件黑客技术，以及软件开发与项目维护格局演变三者之间的交汇点。作者详细记录了自己探索本地 AI 部署的历程：利用一台定制的双 RTX4090 主机，在完全离线的环境下运行 Qwen 和 DeepSeek 等模型。通过设置一项复杂的硬件在环 (Hardware-in-the-Loop) 基准测试 (Benchmark)——即从零开始为 Baochip 的 BIO 引擎编写全速 USB 主机协议栈——作者深入剖析了模型量化 (Quantization) 如何影响机器在复杂“解空间曲面” (Solution Surfaces) 中摸索出路的能力。

> This essay explores the intersection of local large language models (LLMs), hardware hacking, and the changing landscape of software development and project maintenance. The author documents their journey into local AI deployment using a custom dual-RTX4090 rig to run models like Qwen and DeepSeek offline. By using a complex hardware-in-the-loop benchmark—building a full-speed USB host stack for the Baochip BIO engine from scratch—the author examines how model quantization affects a machine's ability to navigate complex "solution surfaces."

这项实验折射出软件工程领域一场更广泛的社会学变迁：传统 Pull Request 的悄然消失，以及黑客松 (Hackathon) 上由 AI 生成的代码提交铺天盖地而来的现实。归根结底，作者认为：尽管 AI 降低了创造的门槛，但对于那些以“循证信任”为核心根基的项目 (例如 Xous 微内核 (Microkernel) 与 Betrusted 生态) 而言，它们正面临一场哲学层面的危机——在自动化开发席卷一切的时代，究竟该如何守护人类的代码审查能力、自主能动性与独立性。

> The experiment sheds light on a broader sociological shift in software engineering: the disappearance of traditional pull requests and the overwhelming tide of AI-generated code submissions at hackathons. Ultimately, the piece argues that while AI lowers barriers to creation, projects centered on evidence-based trust (like the Xous microkernel and Betrusted ecosystem) face a philosophical crisis: how to maintain human reviewability, agency, and independence in an age of automated development.

---

## 踏入本地 AI 的赛局

> ## Entering the Local AI Game

和对待大多数新技术一样，我总是慢半拍入场。只要我开始上手某个工具，通常就意味着它已经跨过了 [Gartner 技术成熟度曲线 (Gartner Hype Cycle)](https://en.wikipedia.org/wiki/Gartner_hype_cycle) 上的“期望膨胀期”，正滑向“幻灭低谷期”。举个例子，当年万维网刚发明那会儿，我还对这种时髦玩意儿嗤之以鼻，一直固守着 telnet/gopher/ftp/usenet 的极客生活方式，直到第一次互联网泡沫破裂之后才转过来。

> Like most technologies, I’m late to the game. If I’ve started adopting a tool, it’s a pretty sure sign that it’s passed its “peak of inflated expectations” and is on its way toward the “trough of disillusionment” on the [Gartner Hype Cycle](https://en.wikipedia.org/wiki/Gartner_hype_cycle). For example, back when the world wide web was invented, I scoffed at this hipster technology, and stuck with my telnet/gopher/ftp/usenet lifestyle until after the first dot-com bust.

早在最初接触大语言模型时，我就隐约预感到它会成为一种极其强大的工具；无论我内心再怎么固执抵触，最终还是会被现实裹挟着去用它。不过，我活了这么久，早已多次见识过平台“劣化循环” (Enshittification Cycle) 的套路：先用高额补贴的产品把你吸引进来，等你把整个公司的业务都重构并绑定在他们的工具上之后，再通过监管俘获、垄断整合和大幅涨价来“抽梯子”，逼得你只能硬着头皮买单。大语言模型本身的价值显然远远高于那区区每月几美元的订阅费，所以我打定主意，绝不让那些 AI 供应商让自己上瘾。我认真启用这项技术的硬性底线是：必须能在一台归我自己所有、就放在自己家里的机器上，完全本地化地运行一个真正好用的大语言模型。

> From my earliest pokes at LLMs, I had a sense that it would be an extremely powerful tool, and no matter how much I curmudgeoned, I knew I would be bludgeoned into using it. But I’ve lived long enough to see the enshittification cycle multiple times – platforms pull you in with subsidized products, then rug-pull with regulatory capture, monopoly consolidation, and price increases that you’re forced to eat because you’ve rebuilt your entire company around their tool. The value of the LLM was clearly much, much larger than the few bucks a month being charged, so I made a deliberate choice not to get hooked by the AI dealers. My hard requirement for serious adoption was the ability to run a usable LLM entirely locally, on a machine that I owned, inside my own home.

于是，早在三年前、市面上还没有任何像样的本地模型之前 (幸好也赶在内存价格疯涨之前)，我就组装了一台双 RTX4090 主机，把它搁在办公室的角落里，静静等待优秀模型小巧到能塞进这台机器的那一天。这在当时算是一场冒险——但在 2023 年目睹了 DeepSeek 与 OpenAI 截然不同的技术路线对比后，我就看明白了：底层优化的空间还大得很。美国强迫中国使用算力受限硬件的策略，迟早会倒逼出更小巧、更高效的模型，让它们得以在消费级的小机器上跑起来。

> So, three years ago I built a dual-RTX4090 rig, long before we had any good local models (and thankfully before memory prices went wild), and set it in a corner of my office waiting for the day when good models would become small enough to run on such a machine. It was a risk back then – but after seeing the contrast between DeepSeek and OpenAI’s approaches in 2023, it was clear to me there was plenty of room at the bottom, and the US strategy of forcing China to use underpowered hardware was eventually going to bear fruit in the form of smaller, more efficient models that could run on smaller machines.

这一天终于随着 [Strata](https://github.com/Niko1221/Strata) 的发布而到来——这款工具可以把混合专家 (Mixture of Experts, MoE) 模型的大部分专家权重卸载到主内存中运行。这意味着，我不需要服务器级别的 GPU，就能以合理的量化精度 (Q5) 跑起 1250 亿参数的 [Qwen 3.8 Flash Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next#model-overview)，而且 Token 生成速度相当可用 (大约每秒 100 个 Token，即 100 tps)。一切完全在本地运行，未经我允许，绝无任何数据进出。我向一位值得信赖的朋友打听了入门工具的推荐，就此开启了学习如何高效使用 [omp](https://omp.sh) 来完成各种任务的旅程。

> The day finally came with the release of [Strata](https://github.com/Niko1221/Strata), a tool for running MoE models by offloading most experts into main RAM. This meant I could run [Qwen 3.8 Flash Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next#model-overview) – a 125 billion parameter model at a reasonable quantization (Q5) without a server-grade GPU, at a usable token rate (about 100 tps). Entirely local, no data in or out unless I permit it. I asked a trusted friend of mine for some recommendations on what tools to start with, and I began on a journey learning how to effectively use [omp](https://omp.sh) to accomplish my tasks.

## 解空间曲面上的“褶皱”

> ## Wrinkles in the Solution Surface

我先从简单的任务入手，然后逐步加码难度，直到找出本地模型啃不动的硬骨头。最终把模型难住的任务，是要求它利用 [Baochip 上的 BIO 引擎](https://baochip.github.io/baochip-1x/ch02-00-bio-overview.html)，从零编写一套全速 USB 主机协议栈——手头能给它的只有[芯片的寄存器传输级 (RTL) 源代码](https://github.com/baochip/baochip-1x)、一个[仿真工具](https://github.com/baochip/bio-sim)、[操作系统的源代码](https://github.com/betrusted-io/xous-core/)，外加一份 USB 2.0 规范文档。我还给机器接上了一套硬件在环测试台：由一台 Raspberry Pi 驱动一块连接了 USB 电路的 [Dabao 开发板](https://www.mouser.com/en/ProductDetail/Baochip/BAOCHIP-DABAO-V3?qs=KLj0QfLrw0FWIsUMbUUs%252Bg%3D%3D)，USB 信号线上挂着示波器和协议分析仪。模型很快就摸清了怎么操控示波器、读取波形、使用协议分析仪，并给测试台写好了自动化脚本。我让本地的 Qwen 模型连续啃了整整一周，结果意识到这会是一个极佳的私有模型能力基准测试——因为在当时，这个问题压根就没有现成的解法。

> I started with small tasks, and incrementally notched up the difficulty until I found something the local model couldn’t handle. The blocker task was asking it to develop a full-speed USB host stack using the [BIO engine on the Baochip](https://baochip.github.io/baochip-1x/ch02-00-bio-overview.html), from nothing but the [RTL source code of the chip](https://github.com/baochip/baochip-1x), a [simulation tool](https://github.com/baochip/bio-sim), and the [source code of the OS](https://github.com/betrusted-io/xous-core/), and the USB 2.0 spec. I gave the machine access to a hardware-in-the-loop test bench: a Raspberry Pi driving a [Dabao dev board](https://www.mouser.com/en/ProductDetail/Baochip/BAOCHIP-DABAO-V3?qs=KLj0QfLrw0FWIsUMbUUs%252Bg%3D%3D) with the USB circuits attached, an oscilloscope on the USB lines, and a protocol analyzer. It rapidly figured out how to drive the oscilloscope, read waveforms, use the protocol analyzer and script the test bench. I let my local Qwen chew on it for about a week straight, and realized this would make a good private benchmark of model capability since no solution existed for the problem at the time.

在旁观它苦苦挣扎的过程中，我学到了很多关于 AI 是如何失败的规律——比如观察它的推理轨迹 (Reasoning Traces)，你会看到它明明已经离正确答案只有一步之遥，却因为在一个无关紧要的优化细节上分了心，随后又在一次上下文压缩周期 (Compaction Cycle) 中丢掉了关键上下文，结果功亏一篑。我试着折腾过[旋转位置编码缩放 (RoPE Scaling)](https://arxiv.org/html/2309.00071v3) 来调整上下文长度 (长话短说：不值得)，也调整过模型的量化精度。在这样高难度的任务上，仅仅把模型从 Q4 提升到 Q5，表现出的差异就大得惊人。这种差距在简单任务上几乎察觉不到，但一旦把模型逼到能力边缘，高下立判。我读过几篇剖析大语言模型内部工作机制的论文，如今“量化损失”在现实中的具体表现，开始在我脑海里变得直观起来。

> While watching it struggle, I learned a lot about how AIs fail – watching its reasoning traces, and how it would get so close to an answer only to lose it by becoming distracted on an optimization nit and then losing context on a compaction cycle. I played around with [RoPE scaling](https://arxiv.org/html/2309.00071v3) to adjust the context length (TL;DR: not worth it), and tweaked the quantization level of the model. It was remarkable how different the machine was just going from Q4 to Q5 on these hard tasks. The difference is barely noticeable on simple tasks, but stark when you push the edge of capabilities. I’ve read some of the papers on how the LLMs work on the inside, and the manifestation of the quantization loss started to make intuitive sense to me.

我手头没有机器学习专家那样专业的词汇来精准表达这种洞察，但我倾向于把“解决问题”看作是在一片“解空间曲面”上探路。一个解决方案从各种可能选项构成的复杂曲面上的某一点出发，最终抵达另一点；真正的挑战在于，在曲面上找到一条路径，让途中的每一点都能通过已知技术衔接起来 (或者干脆发明一种新技术，去打通原本无法相连的两点——但这要罕见得多，而且机器，至少在我能接触到的这类机器上，往往会本能地回避这种做法)。

> I don’t have the vocabulary of a machine learning expert to express the insight, but I look at problem solving as exploring a solution surface. A solution starts from one point in a complicated surface of options, and ends at another point, and the challenge is finding a path through the surface where every point can be connected by known techniques (or inventing a technique to connect two previously unreachable points – but that is more rare and something that machines, at least in the class of machines that I have access to, tend to push back on).

对于 USB 协议栈这样的问题，这个曲面实际上是好几张复杂曲面的叠加——USB 规范构成了基础形状，但紧接着你还得在机器性能、硅片勘误 (Silicon Errata) 以及内存空间和 CPU 速度的边界条件所形成的重重“褶皱”中穿梭前行。曲面上的褶皱越多，你就越需要掌握极其精细的知识，才能穿针引线般地找到一条出路。

> For a problem like the USB stack, the surface is an overlay of several complicated surfaces – the USB spec forms the base shape, but then you have the wrinkles of machine performance, silicon errata, and the boundary conditions of memory space and CPU speed to navigate through. The more wrinkly the surface, the more detailed knowledge you need to thread through it to find a solution.

经过量化的模型，在能够驾驭多“皱”的曲面方面是有上限的——它“看”不见那些细小的褶皱，因而会错过精妙的技巧。这就好比量化把解空间曲面给生生“熨平”了。从 Q4 升到 Q5 虽然大幅提升了模型捕捉小技巧的能力，但即便是 256k 的上下文窗口 (Context Window) 加上这样的量化精度，依然啃不动一个核心卡点：在接收 (RX) USB 数据包时，必须赶在应答 (ACK) 截止时间之前完成循环冗余校验 (CRC) 的计算。

> A quantized model has a limit as to how wrinkled a surface it can navigate – it can’t “see” the small wrinkles, and thus misses subtle tricks. It’s as if the solution surface is smoothed over by the quantization. Going from Q4 to Q5 greatly improved the model’s ability to see small tricks but the 256k context window plus quantization still wasn’t enough to churn through one specific blocker, which is computing the CRC of a USB packet on RX in time to meet the ACK deadline.

想要拿下最终的解法，必须在项目极早期就敏锐地意识到这里将是整个系统的热路径 (Hot Path)，并从一开始就围绕它来架构边沿检测器、中间数据格式以及计算协议——其最终形态是一段由机器精细调优编写出来的汇编代码，在关键节点连续运用多种奇技淫巧省掉分支跳转指令，从而让循环刚好能赶在 ACK 截止时间前收口。

> The ultimate solution requires recognizing very early in the project that this is going to be the hot path, and from the very beginning of the project, structuring the edge detectors, intermediate data formats, and computation protocols to optimize what ultimately turns into a very precisely tuned, machine-coded chunk of assembly that applies multiple tricks to bum out a branch at a critical juncture so that the loop can close in time to meet the ACK deadline.

本地运行的 Qwen 模型差不多能把任意 3 个技巧串联起来，可一旦往流水线里再塞入第 4 个技巧，它就会在细节泥潭里彻底迷失方向。就算我把一份能跑通的现成实现当作“标准答案”直接展示给它看，它虽然能看懂并头头是道地解释这些技巧，却依然无法在自己的实现里把它们用起来——它只能把那份实现当成一个黑盒整体照搬进去，然后把系统的其余部分拼在它周围。

> The local Qwen model could thread together roughly any 3 tricks but would get lost in the weeds when adding a fourth trick to the pipeline. Even when shown an “answer key” of a working implementation, it could explain and understand the tricks, but it could not use these in its own implementation – it could only take the implementation as a whole blob and integrate the rest of the system around it.

手里有了这套基准测试后，我又找了几个其他模型来测试它们的表现。我托一位朋友用 Claude Opus 5.5 跑了一下，结果它花了大约 15 个小时、历经 16 次上下文压缩周期，成功解出了这道题。它给出的最终方案用满了 Baochip 上全部 4 个可用的 BIO 核心。有趣的是，它在推理轨迹一开头就宣称“这是一个有趣又好玩的基准测试”，显然它已经意识到自己正在接受测试。我猜用不了几个月，这套题就算不上什么好基准了——毕竟它现在已经被喂进模型的训练集 (Training Set) 里了。

> With a benchmark in hand, I experimented with a few other models to see how they performed. I had a friend try Claude Opus 5.5 on it, and it was able to solve the problem in about 15 hours with 16 compaction cycles. Its final solution used all 4 available BIO cores on the Baochip. Interestingly, one of the first things it declared in its reasoning traces was that this was an interesting and fun benchmark, so it knew it was being tested. I guess in a couple months this won’t be such a good benchmark, now that it’s touched their training set.

DeepSeek v4 Pro (直接调用 DeepSeek 官方提供的服务) 则没能搞定——它的推理轨迹在试图输出汇编代码时直接陷入了僵直状态，字面意义上在那里一遍又一遍地结巴重复着“hm. hm. hm.”；烧掉了大约 50 美元、折腾了两天之后，我放弃了。到最后，这个模型简直就像是在求我别再逼它解这道题了。Kimi K3 倒是完全理解了问题的量级，并且信心满满地稳步推进，但因为开销实在太高，我中途叫停了实验。后来我找了一位有顶配订阅、Token 多到用不完的朋友帮我接着跑，他让模型跑了更长时间，最终确认它还是没法拿下这个难题。

> DeepSeek v4 Pro (as served by DeepSeek itself) couldn’t do it – the reasoning trace went catatonic trying to emit the assembly code, literally stuttering on “hm. hm. hm.” over and over again; after about $50 and two days I gave up. By the end, the model was all but begging for me to stop pushing it to solve the problem. Kimi K3 was able to fully grasp the magnitude of the problem, and it very confidently set about making progress, but I aborted the experiment after it got too expensive. I had a friend with a max subscription and tokens to burn try it, and he let it run for a much longer time and confirmed it couldn’t close on the issue.

然而，[DeepSeek v4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) 却把这道题彻底碾压了——整个流程在大约 5 小时内就顺利收敛，花费仅约 5 美元，只经历了 4 次上下文压缩周期 (不过它确实派生了子智能体 (Subagents)；虽然这会影响压缩次数的统计口径，但也恰恰说明“主线程”起到了至关重要的管理统筹角色，才能一路盯住完成任务所需的整条优化链)。我用这个基准多跑了几轮，每次产出的实现代码都略有不同，但全都利用 4 个 BIO 核心构建出了合规的 USB 低速/全速协议栈，并且能在真实硬件上同时跑通大容量存储和键盘输入演示。

> However, [DeepSeek v4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) trounced the problem – the run closed in about 5 hours, at a cost of about $5 and 4 compaction cycles (although it did spawn subagents; while that impacts the compaction metric, it does mean that the “main thread” was doing the managerial role that was necessary to track the chain of optimizations required to complete the task). I did a couple runs of the benchmark and each implementation came out a bit different, but all of them used 4 BIO cores to build a compliant USB Low-speed/Full-speed stack that can do both mass storage and keyboard input demos on live hardware.

有意思的是，一位顶级人类程序员 [Armstrong Subero](https://github.com/ArmstrongSubero/rovari-nx) 几乎在同一时间独立实现了 USB 主机功能并分享了出来。这是他参加 [Dabao 黑客松](https://crossbar-inc.com/pages/dabao-hackathon) 时的作品，我猜他大概只用了几天就写完了。他的实现在多项指标上都比机器写得更出色——他没有占用 4 个 BIO 核心，而是只用了区区 1 个，而且他能同时驱动三个独立的 USB 端口，相比之下我那台机器做出来的版本只能驱动一个。不过，他的方案在工程上也做了一两处权衡。我手头这颗芯片存在一个硬件勘误：每当一个 BIO 核心被激活时，引脚上就会产生一个弱上拉 (Weak Pull-up)。根据你抽到的具体芯片个体差异，这个上拉电阻可能从“相当微弱”到“刚好强到足以破坏 USB 通信”不等。因此，我的实现必须外接一颗收发器，才能保证在所有芯片上都符合规范；他的方案在他自己实验室的芯片上跑通了，但我怀疑它未必能在市面上每一颗芯片上都稳定工作。

> Interestingly, an S-tier human coder, [Armstrong Subero](https://github.com/ArmstrongSubero/rovari-nx), had independently implemented USB host and shared it at the same time. He did it as part of a [hackathon on the Dabao](https://crossbar-inc.com/pages/dabao-hackathon); I’m guessing he wrote the implementation in a couple days’ time. His implementation is superior in multiple metrics – instead of using 4 BIO cores, he uses just 1, and he’s able to drive three separate USB ports, whereas the ones my machine made can only drive one. There were a couple of trade-offs, though, in the implementation. There is a hardware errata on my chip that causes a weak pull-up to be applied on the pins whenever a BIO core is activated. The pull-up can vary from quite weak to just strong enough to break USB depending on which chip you get. As a result, my implementation requires an external transceiver to guarantee spec performance on all chips; his implementation worked on the chips he has in his lab, but I suspect it may not work on all chips available.

另一个差异在于，他的方案只能使用一半的 BIO I/O 引脚 (32 个引脚中只能用 16 个)，而我的机器实现的版本可以使用全部 32 个。这其实是个微不足道的小问题，但我猜这大概和他选用的某种内部数据表示优化有关。不过，最关键的区别在于，他做了一个只有人类才敢拍板的决定：永远在计算 CRC 之前就先发送 ACK 应答。这一手直接把整条热路径彻底消除了，使得采样得到的 RX 信号轨迹可以甩给主 CPU，让主 CPU 去慢慢干非归零反转 (NRZI) 解码和 CRC 校验这些重活。

> Another difference is his implementation can use only half the BIO I/O pins (16 pins out of 32); my machine’s implementation can use all 32. This is a really minor problem, but I guess it may have to do with an internal data representation optimization he chose. However, the most significant difference is that he made the call that only a human could make, which was to always ACK a packet before computing the CRC. This eliminated the hot path entirely, and allowed a sampled RX trace to be offloaded to the main CPU for the hard work of decoding NRZI and CRC.

在绝大多数情况下，这么做完全没毛病。特别是如果你只是把设备不经过延长线直接插在端口上——比如插一个 U 盘——那基本永远不会遇到 CRC 校验错误。这套方案完全管用。但*万一*真的出现了一个比特位错误，协议层就可能发生数据损坏，因为哪怕数据包本身是错的，主机也已经发了 ACK 并收下了它。

> In most cases – this is fine. Especially if you’re just plugging a device directly into a port without a cable, like a USB mass storage stick – you’re basically never going to have a CRC error. The solution works. However, *if* you do have a bit error, you can end up with data corruption in the protocol, because the packet was ACK’d and accepted even if it was incorrect.

总而言之，他的实现确实堪称惊艳。在我看来，它完美展示了人类顶尖高手与机器之间的区别——他用合理的判断在解空间里探路，而当空间窄到两点之间实在找不到直接连线时，他没有硬挤，而是找出了最小的一步跨度，靠着放宽一点协议规范要求 (Spec Waiver) 轻巧地跃了过去。真是妙极了。

> All in all, his implementation is really phenomenal and in my mind shows what an expert-level human can do versus a machine – he made reasonable calls to explore the solution space, and when the space got so tight that you couldn’t find a direct line between two points, he found the smallest leap he could make and simply hopped across it with a spec waiver. Brilliant.

他这套实现真正的精华之处，在于只用掉了*一个* BIO 核心。这些核心是非常宝贵的硬件资源，所以我觉得只要能确保设备是直插端口的 (在嵌入式环境里这一点通常完全可以保证)，他的方案会是更理想的选择。

> The real gem of his implementation is that he uses just *one* BIO core. These cores are a precious resource, and so I think his implementation would be the preferred approach especially for applications where you can guarantee that a device is directly plugged into the port (which in an embedded environment can often be guaranteed).

然而，对于 Xous 而言，我的本意是把它用于一套加密密钥管理系统；如果跳过 CRC 校验，就会留下一丝极小的数据损坏概率——而哪怕一丝一毫的数据损坏风险，在密钥管理场景下都是绝对不可接受的。于是，为了 Xous，我继续和我的机器配合，把实现进一步优化到了只用 3 个核心而非 4 个：这一次我带着大语言模型在解空间里细细摸索纹理，终于找到几道窄缝，把其中一个 RX 核心压缩合并进了在接收期间原本空闲的发送 (TX) 核心里。省下来的这 1 个核心对我的场景至关重要，因为我的应用里必须死守 1 个核心来运行真随机数生成器 (TRNG)；而有了这套 3 核心方案，我现在终于可以让一台密码管理器直接通过 USB 接口插上普通键盘来输入密码了。

> However, for Xous, my intention is that this would be used as part of a cryptographic key management system, and skipping the CRC check could lead to a small chance of data corruption; but even a small chance of data corruption is unacceptable for key management. And so, for Xous, I worked with my machines to further optimize the implementation to use 3 cores instead of 4, this time working with the LLM to find texture in the solution space and locate a couple of small slits to condense one of the RX cores into a TX core, which is otherwise idle during RX. The 1 extra core is very important to my use case, because I absolutely need 1 core in my application to operate a TRNG; but with this in place, I can now have a password manager that can accept a regular keyboard for entering passwords via the USB port.

这段经历顺便回答了一个元问题：“所有的 Pull Request 都去哪儿了？”尽管我自己在这一问题上已经连续投入了好几周，却始终没能等来一个合适的*停靠点*，让我能坐下来从头梳理出一份 Pull Request 合并回 Xous 主线。每次我刚想动手清理 LLM 生成的那堆冗余代码 (Slop) 并将其提炼成一个 PR，就会顺手发现另一个需要收拾的问题；而让机器动手又是如此不费吹灰之力，以至于人很难专心守住眼前原本的目标——也就是先打磨出一个社区可用的功能。

> One meta-point this experience has answered is “where have all the pull requests gone?”. Despite having worked on this problem for several weeks myself, there has been no good *stopping point* for me to sit down and thresh out a pull request to get this back into Xous. Every time I start to sort through the LLM-generated slop and distill it into a PR, I find another issue that needs cleaning up, and the machine is so effortless that it’s hard to keep focused on the task at hand, which is to create a usable community feature.

对于这个问题，我也没有什么好答案——这只是一个带着几分苦笑的观察：当一切都变得唾手可得时，那些我过去赖以判断“差不多可以合并代码了”的传统里程碑路标，会在眼前飞掠而过，快得让我根本来不及反应。现在的我，感觉自己就像电影《生死时速》 (Speed) 里的 Sandra Bullock，被困在一辆在高速公路上狂飙不止的大巴车上，眼前压根看不到停靠站。

> I don’t have a good answer to this problem – it’s just a wry observation that when everything becomes so easily possible, the traditional milestone markers I’ve relied upon as cues for “now is time to merge” fly by so fast I miss them. Now I feel like Sandra Bullock in Speed, trapped on a bus barreling down the freeway with no obvious bus stop in sight.

---

## 镜子的另一面

> ## On the Other Side of the Looking Glass

最近，我有机会站到了 AI 围栏的*另一侧*体验了一把。Crossbar 举办了一场基于 Dabao 的黑客松，一共收到了 62 份参赛作品。按照赛制，所有评审工作需要在大约……24 小时？还是 48 小时内完成。因为知道自己那段时间行程排得很满、一直在出差，我并没有深度参与评审，但应 Crossbar 的请求，我还是挂名担任了荣誉评委，打算抽空看看排名靠前的作品并给出一些参考意见 (采纳与否全看主办方)。

> Recently, I had an experience on the *other* side of the AI fence. Crossbar did a hackathon on the Dabao, and we got 62 entries. The format of the hackathon called for all judging to happen over a period of about…24? maybe 48? hours. I wasn’t heavily involved in the judging because I knew I’d be traveling on a packed schedule, but at Crossbar’s request I said I’d be an honorary judge and have a look at the top entries and give an opinion on them, which they could take or leave.

顺便一提，不知为何大家总以为我参加过很多黑客松，其实不然——我这辈子从来没参加过哪怕一次黑客松，就像我也从未正式打过 CTF 夺旗赛，直到最近才第一次捣鼓过会议电子徽章。我想……有很多在普通极客圈子里很寻常的活动我其实都没碰过，这常常让人感到意外。我性格比较内向，社交活动会让我觉得精疲力竭。我必须非常挑剔地筛选自己参与的活动，否则就没有足够的精力与内心宁静去做我真正热爱的事情——也就是折腾硬件。

> As a side note, for some reason people seem to expect that I have lots of experience with hackathons, but in reality, I’ve never participated in one, just like I’ve never formally competed in a CTF or done a conference badge until recently. There are lot of….I guess normal hacker community things I don’t do, and it takes people by surprise. I’m an introvert and I find social activities to be exhausting. I have to be very selective about what events I engage with, otherwise I wouldn’t have the energy or peace of mind to do the things I really enjoy doing, namely, hacking on hardware.

*不管怎样*，哪怕只是粗略浏览这些黑客松参赛作品，也着实让我大开眼界。毫不意外，超过 90% 的作品都是由 AI 生成或 AI 辅助完成的。那些真正由人类亲手做出来的作品，读起来简直让人如释重负、心生欢喜——比如一个短短的 README，配上一个古灵精怪又讨喜的小项目，看一眼就能让人会心一笑 (参见 [dabao-n64-keychain](https://github.com/marian-m12l/dabao-n64-keychain))。就凭这些作品精准戳中了我的审美，我真想直接给它们颁个奖，但归根结底，那并不是 Crossbar 举办这场黑客松的最终目标。

> *Anyways.* Trying to even take in the hackathon entries was eye-opening. Over 90% of the entries were, of course, AI-generated or AI-assisted. The ones that were genuinely made by a human were a true relief and joy to see – a short README on a quirky, enjoyable project that made me smile (see [dabao-n64-keychain](https://github.com/marian-m12l/dabao-n64-keychain)). I wanted to give those demos a prize just for appealing to my sensibilities, but that wasn’t the overall objective of Crossbar’s hackathon in the end.

而其他参赛作品的体量则惊人得令人咋舌——动辄就是连篇累牍的 LLM 生成代码，还配有定制官网、品牌视觉和演示视频。所有这些材料读起来都带着如出一辙的“AI 八股文”腔调：满屏分号、动不动谈“诚实” (honesty)、外加结尾戛然而止的干练要点清单。这些演示看起来自然既精致又酷炫，但就在我勉强深挖下去的那么一两个作品里，我对它们底层所做的一些基本假设产生了严重的质疑。哪怕只是对其中比较简单的作品，想要深入评估其演示究竟是否像宣称的那样经得起推敲，都要耗费我好几天时间；这么算下来，要想公平评审完这 62 份作品，我恐怕得全职干上 3 个月。甚至仅仅是把所有提交的代码拿去做一轮彻底的恶意软件排查——检查有没有提示词注入 (Prompt Injection) 攻击、不该运行的脚本、凭证窃取器等等——就花了我好一阵工夫。市场团队给出的建议是“直接用 AI 来评审不就行了”，但我总觉得……那样太敷衍了。我宁愿坦诚地承认：参赛作品的体量实在过于庞大，在给定的时间里，我只能给出极其粗浅的走马观花式评价。这绝不是对参赛者付出的心血不敬，而是承认一个现实——AI 辅助产出的作品已经庞大且复杂到人类无法在短时间内妥善审阅的程度。我为自己没能尽到当初答应承担的评审职责而致歉；错在我当初不该答应出任评委，因为接下这个活的时候，我根本没想到等待我的会是什么场面。

> The other entries were breathtakingly expansive – huge tracts of LLM-generated code, with custom websites, branding, and demos. All of it read with the same AI-slop style: semicolons, “honesty”, punchy lists with abrupt ends. The demos of course looked polished and cool, but the couple I managed to dig into, I had some serious questions about some underlying assumptions made. Deeply evaluating whether the demos entirely held the water they claimed to would have taken me a couple days for even the simpler entries, so judging the 62 entries fairly would have taken me about 3 months full time. Even just running the submissions through a thorough malware check for prompt injection attacks, scripts that shouldn’t be run, credential stealers, etc. took a while. The suggestion of the marketing team was to “just use AI to judge it”, but that felt … dissatisfying to me. I’d rather be up-front about the fact that the submissions were overwhelming, and I could only give the most cursory review in the time allotted. This means no disrespect to the effort put in by the submitters – it’s an acknowledgement of the reality that AI-assisted submissions are so large and complex that it’s become intractable for a human to properly review them in a short period of time. I apologize that I couldn’t fulfill the role I had signed up for; my mistake was agreeing to be a judge, as I had no idea what I had signed up for going into this.

顺便说一句，看大家在“AI 使用声明”里的五花八门说法，倒也让我觉得挺有意思。有些人坦率得让人眼前一亮：直言整个作品就是“AI 生成的废料”，自己只是“输了提示词 (Prompt)，偶尔引导了几下”。另一些人则试图粉饰一番，说“这个作品是我独立完成的，只是用了 Claude 来结对编程”。*和 Claude 结对编程* <img src="./images/723bceeff120.png" alt="😅" loading="lazy"/>。不少参赛作品里的代码读起来简直就像出自同一个作者之手——那就是 Claude。更让我觉得有趣的是，居然还有人声称里面的汇编代码是“纯手写”的。凭我的经验，写汇编是一件极具个人色彩的事，代码里处处都烙印着作者的指纹——你怎么分配寄存器、在哪里把寄存器溢出保存、语法的排布风格、注释的习惯——汇编可没有统一的集成开发环境 (IDE) 或格式化标准来把这些抹平。每位经验老到的汇编程序员都有自己独特的怪癖。机器也不例外：尽管在 USB 主机基准测试中我跑了这么多轮，但 Claude、Kimi、DeepSeek 和 Qwen 各自吐出来的汇编代码，依然保留着鲜明的“家族特征”。在看遍了这几个模型为了攻克 USB 主机难题而写出的汇编代码之后，我一眼就能认出那份参赛作品里的汇编代码带有浓重的 Claude Opus 风格，只不过中间夹杂了一点人类微调和介入的痕迹。丑话说在前头，我这么说丝毫没有贬低任何作品成果或提交者意义的意思——我只是觉得，直接观察不同的人拿着截然不同的尺子去自我评估 AI 参与度，是一件非常耐人寻味的事情。

> As a side note, I’m entertained at the range of responses with regard to the AI usage statements. Some were refreshingly honest: this whole entry was “slop generated by an AI”, I just “prompted it and guided it a few times”. Others were trying to dress it up by saying “the entry was done by me, but I used Claude for pair-programming”. *Pair program with Claude* 😅. The code in many submissions read like it was written by the same author – Claude. I especially found interesting claims of assembly code that was “hand-written”. In my experience, assembly coding is an extremely personal activity, and the fingerprints of an author are all over it – how you curate registers, where you spill them, the syntax styling, comments – there is no uniform IDE or standard to normalize this. Every experienced assembly programmer has their quirks. Machines are no exception – despite multiple runs on the USB host benchmark, the assembly code from each of Claude, Kimi, DeepSeek, and Qwen had some characteristics that were conserved. Having read assembly code from each of these trying to crack the USB host problem, I can tell the assembly code in the submission read heavily in the style of Claude Opus, with some human tweaks and interventions. To be clear, this is not meant to minimize the significance of any of the results or submissions – but rather, it’s interesting to directly observe the differently scaled rulers people are using to self-assess their AI usage.

---

## 机器时代的项目维护反思

> ## Reflections on Project Maintenance in the Machine Age

这也正好回答了我那个问题“Pull Request 都去哪儿了”的另一半答案——既然你可以直接把机器丢进一个代码库，让它围绕着它直接搓出一整套完整产品，那你压根就不需要去提 Pull Request 了。上游仓库还维不维护你根本不在乎——机器会自动帮你打上需要的所有补丁，直接带你跑完最后一公里。

> So this answers the other half of my question of “where have the pull requests gone” – you don’t need to make a pull request when you can just throw a machine at a code base and build a whole product around it. You don’t care if the upstream is maintained or not – the machine will apply all the patches you need and get you that last bit of distance.

真正优质的 Pull Request，往往出自那些自己也亲手写过代码、维护过项目的人之手。他们把 PR 作为一份向陌生人传递的善意——因为“己所欲，施于人”，他们也希望别人在自己维护的仓库里能这样做。如果你从未亲手编写或维护过代码，你就无法对项目维护者的甘苦产生共情；一切代码都来得像免费赠送一样，自然也就体会不到回馈上游项目有什么价值。

> Good pull requests come from those who have written or maintained code themselves, and offer them as acts of kindness to strangers because they would like to see done onto them what they do onto others. If you don’t write or maintain the code yourself, you have no empathy for the suffering of maintainers; everything comes for free, and so there is no perceived value in contributing back to a project.

问题的另一半在于，如今这些由 AI 生成的项目往往过于“成熟且高度特化”，以至于你很难从中剥离出究竟*哪一部分*才适合做成 Pull Request。如果你把其中任何一个项目直接变成针对主线的 PR，里面大概只有 20% 是确实值得采纳、亟待解决的好补丁，而剩下 80% 都是为了把那个特定项目跑通而硬塞进去的权宜之计 (Hacks)。到头来，把这两部分拆解分离的苦差事就全都落在了维护者头上，尤其是当这个 PR 表现为一个庞大到吓人的单一代码变更 (Diff) 时，简直是一场噩梦。

> The other half is, with the projects so fully-formed and specific, it’s very hard to even tease out what *would* be a pull request. If you turned any of these projects into a PR against the mainline, you’d get a set of patches where probably about 20% are good, urgent things to be addressed, but about 80% are specific hacks required to get the project done. It then becomes the maintainer’s job to deconvolve the two, especially if the PR is just one enormous diff.

说实话，我站在天平两端都体会过这种窘境。就拿我自己写 USB 主机协议栈来说吧，明明我自己就是这个项目的维护者，*我*照样苦于没法把一个已经能跑通的演示代码整理成一份像样的 PR。我用对待其他任何贡献者的同样标准要求自己：坚持要提交一套结构清晰、由人类主导编写的提交记录 (Commits)，按模块逐一推进，逻辑自洽，并且把任何可能引发跨模块影响的决策控制在有限的“爆炸半径”内。可问题在于，每次我刚一动手梳理，就会在机器写的实现里揪出又一个结构性瑕疵或缺陷；随后机器几乎不费吹灰之力就一溜烟飞奔出去，给我甩回一堆概念验证 (PoC)、实测数据、基准报告……然后，代码变更集就又一次膨胀到没法看了。

> And truly, I see the problem from both sides. Building the USB host stack myself, as the maintainer of my *own* project, *I* am struggling to create a PR out of a working demo. I am holding myself to the same standard I’d hold anyone else to, insisting on a structured, human-authored set of commits that go module-by-module, in a fashion that makes sense and has a limited blast radius for any decisions that have cross-module impact. The issue is that every time I start working on this, I discover yet another structural flaw/defect in the machine implementation, and with almost zero effort the machine flies off, provides me with PoCs, measurements, benchmarks, etc….and the diff is once again large.

现在既然看清了这个症结，我想我以后再做 LLM 辅助项目时，会把代码分成两套完整的副本：一套紧跟上游的 `dev` 分支，专门用来打磨并落地正在推进中的 PR；另一套则是“碰撞实验树”，放手让机器在里面横冲直撞。甚至可能还得再备第三棵树，专门用来手动拷贝整个仓库做快照备份，好让我在某次实验走偏时能随时回退。

> Now that I understand this problem, I think I will structure future LLM-assisted projects as two full copies of the code – one tracks the `dev` branch of the upstream, where the PR-in-progress lands. And the other is the crash tree where the machine thrashes about. And possibly even a third tree where I’m just making manual copies of the repo to snapshot things so I can revert from a bad experiment.

这种“把文件夹复制一份再重命名”的土办法，当然不是版本控制原本该有的样子——按理说你应该在同一个代码树里用分支来协作——可当一台机器五分钟内只靠一条指令就能生成跨越 20 个文件的 Diff，而你每十分钟就要在发生剧烈代码变动的各个分支间手动复制粘贴 git 提交引用、试图搞清楚到底改了些什么时，这是一场我注定赢不了的消耗战。也许我可以再找另一台机器来帮我管理这些变更，但归根结底，这听起来总像是个注定失败的策略。问题的核心在于，我必须把控住整个研发过程，而且我需要一套能引导代码不断向着我的目标收敛的方法。这套方法究竟是什么，我现在还没有答案，但站到“围栏的另一侧”去走一遭，确实让我极其深刻地理解了开源项目维护的真实困境。

> This “copy the file and rename it” isn’t how source control is supposed to work – you’re supposed to have branches and work in one tree – but when you have a machine generating 20-file diffs with a single query in five minutes and you’re manually copy/pasting git refs trying to figure out what changed across branches that have significant code shift every ten minutes, it’s a battle I can’t win. Maybe I can use another machine to help manage this, but ultimately, this feels like a losing strategy. The whole point is that I need to be in control of the process and I need a method that drives convergence to my goal. I don’t know what it is yet, but being on “the other side of the fence” has been an instructive exercise in understanding the project maintenance problem.

到头来，肯定会有这么一派人跳出来反驳：“你路子走错了——直接用机器去审查提交进来的代码，不就能跟上时代了吗？”对于某些项目而言，这么干或许无伤大雅；但 Xous 和 [Betrusted](https://betrusted.io/) 的立身之本恰恰在于：它必须是一套能够被心存疑虑的普通个人在合理的时间内从最底层彻底看懂的技术，让人有实打实的证据去信任自己手中的工具。正因如此，“简洁性”才是这个项目最核心的价值观。而正如每一位诗人、或者每一位在社交平台上被字数限制逼着反复推敲的作者所深知的那样：想要用简洁易懂的形式把一条信息准确而完整地传达出来，需要付出实打实的心血。

> In the end, there is going to be a camp that argues, “you’re doing it wrong – just use a machine to review the incoming code and you can keep up with the times”. This might be fine for some projects, but the whole thesis of Xous and [Betrusted](https://betrusted.io/) is that it’s a piece of technology that can be understood from the ground-up, within a reasonable amount of time, by a skeptical individual who wants evidence-based reasons to trust their technology. As a result, simplicity is a core value of the project. And, as every poet or character-limit social media composer knows, it takes real effort to deliver an accurate, complete message in a simple, readable form.

---

## 漫漫长路在前方

> ## The Long Road Ahead

某种意义上，世界正在沿着这条分界线一分为二。如果你认为自己可以放心地把“审批并审查加密密钥管理核心技术”的权力交给 AI——要知道，那可是任何人用来约束技术不至于背叛你的秘密与意图的唯一真正杠杆——那么从某种角度讲，你其实已经加入了技术奇点 (Singularity)。因为一旦这么做，你就相当于把关于信任与现实的全部裁决权交给了机器，从而彻底沦为了机器设计蓝图下的臣民。

> In a way, the world bifurcates along this line. If you’re of the opinion that you could trust an AI to approve and review the core technology you use to manage your cryptographic secrets – the one true lever anyone has to discipline any technology to not betray your secrets and intents – then, in a way, you have already joined the Singularity. In doing this, you’ve delegated all authority over trust and reality to the machines, and so you are now fully a subject of the machines’ designs.

我想特别强调的是，我并不是在主张每个人都必须成为技术专家才能信任技术。然而，我确实认为人类真正需要修习的能力，是成为*懂得该信任谁的专家*。理想的情况是，在每个人经过自己审慎考察、价值观契合的 100 人社交圈子里，至少能认识一位有能力亲手做代码审查的可信专家。而与之相呼应的希望则是：在整个社会层面，我们至少还能保留 1% 的人口，具备审查并理解社会所依赖技术的专业技能。一旦这个比例低于 1%，技术就会面临从“赋能人类的工具”滑向“奴役人类的枷锁”的真实风险。

> I would like to emphasize that I’m not arguing that every human needs to be an expert in technology to trust it. However, I do argue that what humans need to become are *experts in knowing who to trust*. The hope is that within every human’s personally-vetted, values-aligned social network of 100 people, they will know at least one credible individual who can do a review. And, the corollary hope is that within society at large, we can retain at least a 1% proportion of people with the skills necessary to review and understand the technology it relies on. Any smaller than that, and there is a real risk of technology going from an enabler to an enslaver.

通过刻意降低代码审查的门槛，我们就能提高每一个人在自己的熟人网络里找到某位能亲自给出合格判断的人的概率。至于那位审查者自己是否借助大语言模型来辅助审查，这与核心问题并不冲突。可是，如果我们纵容系统里塞进一大堆错综复杂、根本无法被人类审阅的代码，就会倒逼所有人不得不把审查权彻底外包给 LLM——这样一来，任何人在身边找到一个值得信赖的人亲自把关代码的几率就会直接归零，从而彻底剥夺这个项目最根本的价值：建立在不可伪造的第一性原理 (First Principles) 之上的循证信任。

> By lowering the barrier to review, we increase the chances that every human has access to someone within their network who could personally deliver a qualified opinion. Whether that human uses an LLM to do the review or not is orthogonal to the point. However, deliberately incorporating complicated, unreviewable code would force all humans to delegate to LLMs for review, thereby reducing the chance to zero of anyone knowing someone they trust to personally review the code, thereby robbing the project of its core value: evidence-based trust derived from unforgeable first principles.

从哲学层面来看，这个项目立足于这样一个信念：我只能信任那些我能够直接感知并加以推理的事物，但人的这种精力本身就是极其稀缺的宝贵资源。把这份资源倾注到一台密码管理器上，正是人类牢牢握住对机器控制权的一把锋利而有效的工具。因此，这个项目本质上并不是在“反对”什么；它倡导的是“自主控制”与“独立性”。

> Philosophically speaking, the project hinges on the notion that I can only trust what I can sense and reason about directly, but that is a precious resource. Pouring it into a password manager is a sharp and effective tool for retaining control over the machines. So the project is not fundamentally anti-anything; it’s about pro-control and pro-independence.

为了论述严谨，我还想补充一点：以我目前的认知来看，人类是不可能彻底且直接地审查完一个大语言模型的全部权重，并排除其中潜藏的提示词注入攻击或恶意后门触发器的；至少在当下，攻击者在这一领域占据着明显优势，而且这种优势很可能会长期保持下去，因为这些触发器往往极其隐蔽，目前人类对其机理也远未透彻理解。这一判断直接堵死了任何“递推信任”的可能——也就是说，我们指望不上先审查出一个完全“可信”的 LLM，再让它代表我们去审查代码。

> For completeness, I would also note that I currently believe it is impossible for a human to completely and directly review the weights of an LLM and rule out prompt injection attacks or malicious triggers; or at the very least, the attackers currently have an advantage in that space, and will probably continue to have an advantage, as the triggers can be quite subtle and are currently not well understood. This belief would rule out any transitivity arguments of possibly having a fully reviewed, “trusted” LLM that could do code review on our behalf.

因此，无论是更宏大的 [Betrusted](https://betrusted.io) 计划，还是它如今落地而成的 [Xous](https://betrusted.io/xous-book/) 与 [Baochip](https://baochip.com)，在定义上就天然把“人类可审查性”刻在了核心基因里。它本身并不算“反 AI”——但在存在主义意义上，它是坚定的“亲人类” (Pro-human)。在机器时代蓬勃兴起的当下，究竟该如何满足并守护这项核心要求，将会是未来很多年里持续考验我的难题。

> Thus, the broader [Betrusted](https://betrusted.io) initiative and its current incarnation in the form of [Xous](https://betrusted.io/xous-book/) and [Baochip](https://baochip.com) has, by definition, a human-reviewability requirement at its core. It’s not “anti-AI” per se – but it is existentially pro-human. Trying to figure out how to navigate this requirement in the burgeoning age of the machines is going to be a problem that challenges me for years to come.
