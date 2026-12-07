---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-08
hide:
  - navigation
tags:
  - CPLD
  - 逆向工程
  - Altera
  - 大语言模型
  - GPL
title: "廉价 Altera USB Blaster 山寨版终极追查：它们的 CPLD 比特流究竟从何而来？"
---

# 廉价 Altera USB Blaster 山寨版终极追查：它们的 CPLD 比特流究竟从何而来？

> # Final cheap Altera USB Blaster clones follow-up: where did their CPLD bitstream come from?

### 文章背景与核心概要

市面上的廉价 Altera USB Blaster 调试器山寨版大多在 Windows 下能凑合运行，但一插上 Linux 就会“罢工”。原作者几年前曾通过重写固件和修复开源项目 `ixo-jtag` 中的一处微小 Bug 让它们在 Linux 下恢复正常，并一度怀疑这些山寨厂商的原厂固件直接照搬了开源代码——只是苦于反编译专有硬件比特流的工程量过于浩大而作罢。如今，作者借助 Claude Code (Claude Fable 5.1) 搭配 Quartus II，在极短时间内逆向测绘出了 Altera EPM3064A 芯片完整的 30,682 个熔丝位，并成功将两款山寨设备的出厂比特流“反编译”为精确一致的硬件源码。调查结果实锤了两家厂商几乎一比特不差地复用了采用 GPL 协议的开源设计，同时也引发了关于开源协议合规性与 AI 代码训练版权边界的深层思考。

---

> **事前声明：** 本文记录了我如何借助大语言模型 (Large Language Model, LLM) 快速攻克一项极其繁琐的逆向工程 (Reverse Engineering) 任务——即便以我平时的折腾标准来看，若全靠人工完成也实在太过疯狂；在此过程中，我还顺藤摸瓜发现了两起疑似违反 GPL (GNU General Public License) 开源协议的案例。如果你对包含 AI 辅助过程的内容不感兴趣，我完全理解并尊重，特此在开篇明示，以免耽误你的宝贵时间。

> 💬 [原文引用 / Original Quote]:
> **Up-front disclosure:** This post discusses how I used an LLM to quickly slice through an extremely tedious reverse engineering project that would have otherwise been way too crazy to work on (even by my standards), and in the process discovered what I believe are two GPL violations. If you don’t enjoy reading about things performed with AI, I completely respect that and wanted to be clear about it from the start so you don’t waste your time.

---

## 核心摘要

> ## Summary

- **背景回顾：** 此前，来自 Waveshare 和某家 AliExpress 通用卖家的廉价复杂可编程逻辑器件 (CPLD) 版 Altera USB Blaster 山寨设备，暴露出了与未打补丁的开源 `ixo-jtag` CPLD 设计完全相同的 Linux 兼容性 Bug。
- **研究方法：** 借助 Claude Code (Claude Fable 5.1) 与 Quartus II 13.0sp1 工具，我测绘出了 Altera EPM3064A 的比特流 (Bitstream) 熔丝映射表 (Fuse Map)，并通过迭代反推的方式，“反编译” (Decompile) 了这两款山寨设备的原厂 CPLD 比特流。
- **核心发现：** 两款商业产品的比特流在全部 30,682 个熔丝 (Fuse) 位上，都与采用 GPL 协议的 `ixo-jtag` 项目中 `jtag_logic.vhd` 设计完全一致，仅存在几处不影响实际功能的微小改动 (如重新映射引脚、调换枚举 (Enum) 状态顺序或增加一个未布线的反相引脚输出，以及将未使用的引脚设为三态 (Tri-state) 输入)。
- **影响与后续工作：** 这些发现印证了我最初针对 Linux 的 Bug 修复方案完全正确，指出了山寨厂商极可能存在违反 GPL 协议的行为，同时也引发了关于 AI 模型训练与开源许可证边界的更深层探讨，并催生了一个涵盖[整个 Altera MAX 3000 与 MAX 7000 系列熔丝映射表](https://github.com/dougg3/max-cpld-fusemap)的文档项目。

> - **Background:** Previously, cheap CPLD-based Altera USB Blaster clones (from Waveshare and a generic AliExpress seller) exhibited the exact same Linux compatibility bug as an unpatched open-source `ixo-jtag` CPLD design.
> - **Methodology:** Using Claude Code (Claude Fable 5.1) alongside Quartus II 13.0sp1, I mapped out the Altera EPM3064A bitstream fuse map and iteratively worked backward to "decompile" the stock CPLD bitstreams from both clones.
> - **Findings:** Both commercial bitstreams are fuse-for-fuse identical (all 30,682 fuses) to the GPL-licensed `ixo-jtag` `jtag_logic.vhd` design with only minor, functionally irrelevant modifications (remapped pins, a swapped enum state order or an unrouted inverted pin output, and tri-stated unused pins).
> - **Implications & Further Work:** These findings confirm my original Linux bug fix, point to likely GPL violations by the clone vendors, raise broader questions about AI training and open-source licensing, and led to a broader project documenting [fuse maps for the entire Altera MAX 3000 and MAX 7000 family](https://github.com/dougg3/max-cpld-fusemap).

[![](./images/9e6f836232bd.jpg)](https://www.downtowndougbrown.com/wp-content/uploads/2026/09/img_5637.jpeg)

---

## 研究背景：Linux 兼容性之谜

> ## Background: The Linux Compatibility Mystery

几年前，我曾写过几篇文章介绍如何修复存在缺陷的 Altera USB Blaster 山寨版 ([第一部分](https://www.downtowndougbrown.com/2024/06/fixing-a-knockoff-altera-usb-blaster-that-never-worked/)，[第二部分](https://www.downtowndougbrown.com/2024/07/fixing-more-cheap-altera-usb-blaster-clones-cpld-adventures/))。长话短说，当时我测试过的所有山寨设备都存在严重问题：

> A couple of years ago, I wrote some posts about fixing flawed Altera USB Blaster clones ([part 1](https://www.downtowndougbrown.com/2024/06/fixing-a-knockoff-altera-usb-blaster-that-never-worked/), [part 2](https://www.downtowndougbrown.com/2024/07/fixing-more-cheap-altera-usb-blaster-clones-cpld-adventures/)). In short, all of the devices I looked at had significant problems:

- **基于 CH552G 的山寨版：** 完全是个残次品，根本没法工作——更“精彩”的是，它还会直接把 Windows 搞到蓝屏。后来我为它移植了新的固件 (Firmware)，并顺手修掉了一个 Bug，才让它恢复正常。
- **基于 CPLD 的山寨版：** 情况稍微好一些。它们在 Windows 下运行还算正常，但在 Linux 下却彻底水土不服。我找到了[一套针对 CPLD 版 USB Blaster 的开源设计](https://github.com/svn2github/ixo-usb-jtag/tree/master/usb_jtag/trunk/device/cpld)，将其适配到我买来的几款山寨板上，又修复了其中的一个隐蔽 Bug，结果它们在 Linux 下立刻就跑得非常稳了。

> - **CH552G-based clone:** Completely broken and didn’t work at all—even better, it caused Windows to blue-screen. I fixed this by porting new firmware to it and fixing a bug in the process.
> - **CPLD-based clones:** A little better. They worked okay in Windows, but they did not like Linux at all. I found [someone’s open-source design for a CPLD-based USB Blaster](https://github.com/svn2github/ixo-usb-jtag/tree/master/usb_jtag/trunk/device/cpld), adapted it for the clones I bought, fixed a subtle bug in it, and then they all worked great in Linux.

当时，把这些山寨版 USB Blaster 全部修好让我非常开心，但有一件事却一直让我感到好奇且略有遗憾。在我最初把那套现成的开源 CPLD 设计跑起来时，它表现出的症状竟和那些问题设备的原厂比特流一模一样：在 Windows 下能正常使用，一到 Linux 下就失效。直到我加入了“将 `TDO` 和 `ASDO` 的回读 (Readback) 延迟一个时钟周期 (Clock Cycle)”的补丁之后，它们才得以在 Linux 中顺畅工作。

> At the time, I was very happy with getting all of these USB Blaster clones fully working, but one thing left me a little curious and not fully satisfied. When I first got the existing open-source CPLD design up and running, it exhibited the exact same symptom the problematic devices had with their stock bitstreams: it worked okay in Windows, but not in Linux. It only worked correctly in Linux after I added my bug fix for delaying the readback of `TDO` and `ASDO` by a clock cycle.

在第二篇文章中，我曾指出这种高度相似恐怕并非巧合，但当时苦于拿不出确凿证据：

> In part 2, I pointed out that this similarity was likely not a coincidence, but I couldn’t prove it:

> 顺便一提，这让我怀疑这家来自 AliExpress 的通用版下载器，里面运行的很可能就是同一套开源 CPLD 设计。另一套独立从头编写的设计刚好撞上同一个 Bug 的概率能有多大呢？我曾试着去验证这个猜测，但始终没能生成与我从原厂固件中读出的数据完全一致的比特流，因此当时无法盖棺定论。

> 💬 [原文引用 / Original Quote]:
> By the way, this left me suspicious that this generic blaster from AliExpress may have been running this exact same open-source CPLD design. What are the chances that some other independent design has the same bug? I played around to try to validate that guess, but I was never able to generate a bitstream identical to my readout of the original firmware, so I can’t say for certain.

我还曾提到，理论上其实可以通过逆向分析原厂 CPLD 比特流来彻底解开这个谜团，但为此投入的时间和精力实在划不来：

> I also mentioned that it would theoretically be possible to reverse-engineer the original CPLD bitstreams to answer the question for real, but that it would just not be worth the time or effort involved:

> 我很快就排除了逆向原厂比特流的想法。这工程量实在太耗时间了。如果是生死攸关的关头，且我有无穷无尽的时间，我大概也能硬着头皮啃下来。但仅仅为了我的业余实验折腾一番，这无疑是巨大的精力浪费。

> 💬 [原文引用 / Original Quote]:
> I pretty quickly ruled out the possibility of reversing the original bitstreams. It would have taken way too long. In a life or death situation, I probably could have done it if I had infinite time. For the purposes of my experimentation, though, it would have been a huge waste of effort.

最近，我一直在琢磨以前那些因为“不切实际”而半途而废的项目，突然意识到这个未竟的收尾工作简直是为大语言模型量身定制的绝佳场景：它需要极其枯燥繁琐、耗时长久的反复试错，全靠手搓我绝对不会去碰；但同时它的结果又是可以严格验证的，因此我完全不用担心模型产生幻觉 (Hallucination) 的风险——我知道这件事在原理上绝对可行，只是人工操作太折磨人罢了。于是，这就有了本文的故事：我是如何用 Claude Code 查明 Waveshare 和廉价 AliExpress 山寨板那份“在 Linux 下失灵的原厂 CPLD 比特流”的真实身世的。

> Recently, I’ve been thinking a lot about things like this that I never finished due to being impractical, and realized the final step here would be an excellent application for an LLM: a really annoying and time-consuming iterative process that I never would have attempted, which has verifiable results so I don’t need to worry about hallucination—something that I know is possible, but far too tedious to do by hand. So yes, this is the story of how I used Claude Code to figure out the origin of the Waveshare and cheap AliExpress stock CPLD bitstreams that didn’t work in Linux.

---

## 用大语言模型逆向解析 EPM3064A 比特流

> ## Reverse Engineering the EPM3064A Bitstream with an LLM

一开始，我让 Claude Fable 5.1 借助 Quartus II 13.0sp1 去摸清 Altera EPM3064A 芯片的熔丝映射表，然后再利用这张映射表，尝试将 Waveshare 和 AliExpress 的原厂比特流还原为硬件描述语言 (HDL) 代码。下面是我当时给它的提示词 (Prompt)：

> To start out, I asked Claude Fable 5.1 to use Quartus II 13.0sp1 to figure out a fuse map for the Altera EPM3064A, and then use the fuse map to try to turn the original Waveshare and AliExpress bitstreams back into HDL code. Here was my prompt:

> 在这个文件夹里，我放了两份从 CPLD 中回读出的文件，芯片型号都是 EPM3064A。
>
> 要弄清楚这两块 CPLD 芯片里到底跑着什么逻辑，需要做些什么？我记得 EPM3064A 比特流的具体文件格式至今还没有人逆向出来过，对吧？我的 `~/altera/13.0sp1` 目录下装好了 Quartus II 13.0sp1 Web 版，所以理论上你可以建一个工程，通过反复微调设计来比对并确定 CPLD 镜像中各个比特位的具体含义。
>
> 这事儿应该是行得通的。一旦我们摸清了每个比特位的意义，下一步就应该能把它重新还原成某种等价的 VHDL 或 Verilog 代码，使其编译出的比特流与原文件完全一致 (当然，那些因编译日期或其他环境变量而变化的部分除外)。如果需要我额外安装什么辅助工具，尽管告诉我。目前可以先集中精力分析其中一个文件，但我把两个文件都提供给你，方便你在理解格式时多拿几个样本做参照。

> 💬 [原文引用 / Original Quote]:
> In this folder I have a couple of readbacks from CPLDs, both EPM3064A.
>
> What would it take to figure out what these CPLDs actually do? I don’t think the actual file format of EPM3064A bitstreams has been reversed yet, has it? I have Quartus II 13.0sp1 web edition installed in `~/altera/13.0sp1`, so you could in theory create a project and change the design iteratively to determine the meaning of various bits in the CPLD image.
>
> This should be possible to do. Once we know what each bit means, it should be possible through a second pass to actually turn it back into some kind of equivalent VHDL or Verilog that results in an identical bitstream (except of course for any pieces of it that might change due to date or other environment variables). Let me know if you need me to install anything else to assist with this. Maybe focus on just one of these files for now, but I am giving you both files in case you need multiple examples for understanding.

起初，Claude 推进这项任务简直如热刀切黄油般顺滑。它自动构造了一大批测试设计并喂给 Quartus 编译，然后仔细比对输出比特流的变化。这和我脑海里设想的思路完全一致——如果把我锁在地下室里逼着我手工破译，我也会用同样的笨办法——但 Claude 干得既飞快又毫不费力。它不仅梳理出了所有熔丝位的具体含义，还找出了哪些熔丝位似乎完全不受 Quartus 设计改动的影响。我让它反复复核自己的分析结果，并对照 MAX 3000A 的数据手册 (Datasheet) 进行交叉核验。它甚至发现了一个 Quartus 编译结果与官方数据手册似乎互相矛盾的细节，不过这个问题太过冷门硬核，这里就不展开细说了。

> Claude absolutely cut through this task like butter at first. It ran a boatload of formulated designs through Quartus and looked at how the bitstream changed. It was the same general idea I had in my head for how I would figure it out if I was chained into a basement and forced to decode it by hand, but it did it all so fast and painlessly. It mapped out what all the fuses meant, and which ones didn’t seem to be controllable at all by changes in Quartus. I had it review its own work several times and fact-check itself against the MAX 3000A datasheet. It even found one detail that Quartus and the datasheet appear to disagree on, which is way too specific to really go into depth about here.

没过多久，它就识别出这个设计中包含一个 4 位状态机 (State Machine) 以及一条支持三态控制的 8 位数据总线 (Data Bus)。它甚至推断出这很可能是用来实现 USB Blaster 的固件——不过其中有个文件名就叫 `GenericBlasterReadback.pof`，或许文件名本身就给了它不少提示。再说了，Claude 大概早就拿我以前的博客文章做过训练，所以另一个名为 `WaveshareReadback.pof` 的文件很可能也成了它的上下文线索。

> Before long, it recognized that the designs contain a 4-bit state machine and an 8-bit data bus with tristate capabilities. It even figured out that they were likely for a USB Blaster—although one of the files was called `GenericBlasterReadback.pof`, so maybe that gave it an idea of what it was. Heck, Claude has probably been trained on my past posts too, so the other file named `WaveshareReadback.pof` was likely a context clue as well.

然而，在第一轮尝试中，它并没能还原出能够生成 100% 完全一致比特流的源代码。没错，AI 并非十全十美。它写出了一份自认为逻辑等价的设计，但生成的比特流与原版相比仍有 90 个熔丝位存在差异 (总共 30,682 个熔丝位)。而且，它吐出来的那段 Verilog 代码简直**丑得不忍直视**——可读性为零，里面充斥着一堆杂乱无章、命名糟糕的底层硬件原语 (Primitives) 例化。这多少让人有点失望，但也在意料之中；想要把它整理成人类可读的常规逻辑，估计还得再多迭代几轮才行。至于生成一模一样的比特流这个目标，我连那两款山寨产品当年究竟是用哪个版本的 Quartus 编译出来的都不知道，所以用我手头的版本能否达成这个目标，本来也存在一定的未知数。

> On the first attempt, however, it was not able to figure out source code that would result in a 100% identical bitstream. Yes, AI is not perfect. It created a design that it deemed to be equivalent logic, but the bitstream differed by 90 fuses (out of 30,682 total). Also, the Verilog it came up with was **ugly**—it wasn’t readable at all, instantiating a bunch of unorganized primitives with terrible names. This was a little disappointing, though not necessarily unexpected; it probably would have needed more passes to turn it back into typical human-readable logic. As for the goal of an identical bitstream, I didn’t even know what version of Quartus the other products had been built with, so there was a chance that the achievement I was hoping for would be impossible using my particular version.

---

## 破解出分毫不差的精确源码

> ## Cracking the Exact Source Code

不过，我很快又想到了一个新点子。我把 Claude 引导到了[我放着 CPLD 修复补丁的 GitHub 仓库](https://github.com/dougg3/altera-blaster-clone-cpld-firmware)：

> I had another idea, though. I pointed Claude toward [my GitHub repo with the CPLD bug fix](https://github.com/dougg3/altera-blaster-clone-cpld-firmware):

> 供你参考，这里补充一点我让你调查这些文件的背景信息。我此前借用了别人开源项目里的代码，把那套设计移植到了这两块一模一样的开发板上，目的是修复我认为它们共同存在的一个 Bug——正是这个 Bug 导致它们无法在 Linux 下的 quartus programmer 中正常工作。
>
> `~/Downloads/altera-blaster-clone-cpld-firmware`

> 💬 [原文引用 / Original Quote]:
> For reference, here is some background info on why I’m asking you to look into all of this. I borrowed code from someone’s project to port their design over to these same boards to fix what I believe is a bug in both of these that prevents them from working correctly with quartus programmer on Linux.
>
> `~/Downloads/altera-blaster-clone-cpld-firmware`

这条线索仿佛成了打开宝库的钥匙。之后我确实又督促了它几次，让它继续深挖细节，而它最终敏锐地察觉到：源码文件中各个条目的排列顺序竟然也会影响编译输出。经过足够多轮的迭代与测试，它成功生成了在每一个熔丝位上都 100% 一致的比特流。我也终于得以一窥 Waveshare 和那家 AliExpress 通用卖家当初烧录进问题 USB Blaster 里的精确逻辑。换句话说，它成功地把这两份 CPLD 设计彻底“反编译”了出来。

> This seemed to be the key that unlocked everything. I did have to prod it a few more times to keep looking deeper, but it eventually figured out that the ordering of items in the source file mattered. With enough iteration and testing, it was able to create 100%-fuse-identical bitstreams so I could finally see the exact logic that Waveshare and the generic AliExpress seller had originally programmed onto the problematic USB Blasters. In other words, it successfully “decompiled” both CPLD designs.

---

## 调查结果：对 `ixo-jtag` 的微调痕迹

> ## Findings: Minor Tweaks to `ixo-jtag`

最终的结果并不出人意料。这两份设计几乎可以确定都源自最早的 [ixo-jtag 项目](https://ixo-jtag.sourceforge.net/)。以下是它们与原版 `ixo-jtag` 设计之间的全部具体差异：

> The result was not surprising. Both designs are almost definitely derived from the original [ixo-jtag project](https://ixo-jtag.sourceforge.net/). Here are the exact differences from the `ixo-jtag` design:

- **Waveshare 版本**
  - 修改了引脚 (Pin) 映射，以匹配自家的印刷电路板 (PCB) 走线设计。
  - 在 `states` 枚举中调换了 `output_enable` 和 `set_WR_low` 两个状态的顺序。实际逻辑依然完全相同，仅仅是状态列表里的先后次序换了一下。
  - 在 `.qsf` 配置文件中，将所有未使用的引脚设为三态输入。
- **AliExpress 通用版本**
  - 修改了引脚映射，以匹配自家的 PCB 走线设计。
  - 将 `B_OE` 信号做了一个反相副本并引出到了 CPLD 的 21 号引脚上，但这个引脚在 PCB 上压根没有连接到任何地方。

> - **Waveshare**
>   - Pin mappings were changed to match their PCB design.
>   - The `output_enable` and `set_WR_low` states were swapped in the `states` enum. The logic is still exactly the same; they were just reordered in the state list.
>   - Unused pins are set as tri-stated inputs in the `.qsf` file.
> - **Generic AliExpress**
>   - Pin mappings were changed to match their PCB design.
>   - There’s an inverted copy of `B_OE` brought out to pin 21 on the CPLD, which isn’t routed anywhere on the PCB.

仅此而已。只要在原版 `jtag_logic.vhd` 文件和配套的 `.qsf` 配置文件上做这点微不足道的修改 (重新映射引脚，外加增删改 2 到 3 行代码)，我现在就能用 Quartus II 13.0sp1 直接编译出全部 30,682 个熔丝位与两款山寨 USB Blaster 出厂固件一模一样的比特流。

> That’s it. With those small tweaks to the original `jtag_logic.vhd` file and a matching `.qsf` file (pin remapping plus 2–3 lines added or changed), I can now use Quartus II 13.0sp1 to generate bitstreams that have all 30,682 fuses identical to what originally shipped on both USB Blaster clones.

这说明了什么？首先，我当年针对这两款设备给出的修复方案 100% 切中了要害，现在我拿到了铁证。未使用的引脚是设为三态还是保持驱动并无影响，状态枚举的顺序也不会改变任何实际功能。至于多出来的那个反相 `B_OE` 副本更是毫无意义，因为它在 PCB 上压根没接向任何地方。那么问题来了，他们为什么要费心思加上这些无关痛痒的小改动呢——难道只是为了故意让生成的比特流看起来“有一点不一样”？一上来就做恶意揣测或许有失公允，但这确实十分可疑。

> What does this tell me? First of all, my fix was 100% correct for both of these devices, and now I have proof. Whether the unused pins are tri-stated or driven doesn’t matter, and the ordering of the state enum also doesn’t functionally matter. The extra inverted copy of `B_OE` is pointless because it isn’t brought out to anywhere else on the PCB. Why did they add these small tweaks anyway—just to make the bitstream come out a little different? It’s probably not fair for me to immediately assume malicious intent, but it’s suspicious.

---

## 深层影响：潜在的 GPL 侵权与 AI 时代的悖论

> ## Implications: Potential GPL Violations and AI Irony

这件事告诉我的另一层事实是：除非 Waveshare 和那家 AliExpress 通用卖家与 `ixo-jtag` 设计的原作者私下达成过某种授权协议，否则我倾向于认为他们构成了对 GPL 协议的侵犯。我实在难以相信，这些厂商能靠独立从头研发，写出结构如此雷同、甚至连 Linux 兼容性 Bug 都分毫不差的代码。虽然不能完全排除双方签有商业授权的可能，但我对此深表怀疑。原版 `jtag_logic.vhd` 文件采用的是 GPL 2.0 或更高版本协议。如果我的判断没错，那么我在收到这些硬件设备时，本应同时收到一份许可证副本，并且理应有权向厂商索取该 CPLD 比特流对应的源代码。

> The other thing this tells me is that unless Waveshare and the generic AliExpress seller have some kind of agreement in place with the original developer of the `ixo-jtag` design, I lean toward believing they violated the GPL. I find it hard to believe that these vendors ended up with that close of a design—with the exact same Linux compatibility bug—by implementing it independently from scratch. While there is a possibility that an agreement was made, I really doubt it. The original `jtag_logic.vhd` file is licensed as GPL 2.0 or newer. If I’m correct, I probably should have received a copy of the license when I received my devices, and I should have been able to request the source code for the CPLD bitstream.

我也并非对这背后的讽刺之处视而不见：为了挖出这个侵权结论，我所依赖的底层逆向工程工具恰恰是一个大语言模型——而它本身就因大量抓取开源代码进行训练而备受争议。“以错制错”显然不能把错变成对，但能够借助它为这几款山寨 USB Blaster 的设计谜案画上最终的句号，依然是一件颇有意思的事。

> I’m not blind to the realization that there’s some irony in all of this: I used an LLM—which was controversially trained on a bunch of open-source code itself—to do the underlying reverse engineering work that led to this determination. Two wrongs certainly don’t make a right, but it was still interesting to be able to reach an ultimate conclusion about the design of these USB Blaster clones.

另一个我反复追问自己的问题是：如果我今天让 Claude 从零开始设计一个基于 CPLD 的 USB Blaster，而它本身在训练时吞下了大量现成的开源仓库，那我该如何确定它最终吐出来的代码究竟适用什么开源许可证？这个大语言模型大概率读过 GPL 代码。这对我拿到手的最终代码版权意味着什么？这类问题有朝一日会走上法庭接受司法检验吗？又或者，随着 AI 在各行各业的全面普及，我们是否已经跨过了那个再也回不去的临界点？

> The other question I keep asking myself is: if I ask Claude to design a CPLD-based USB Blaster from scratch, and it has been trained on a bunch of existing repos, how can I be sure about the licensing of the code it spits out? The LLM was likely trained on GPL code. What does that mean about the license of the final code it gives me? Is this ever going to be tested in court? Are we past the point of no return at this point with how much AI is being adopted everywhere?

---

## 延伸探索与开源资源

> ## Further Work & Resources

在这次获得的 MAX 3000A 熔丝映射表基础上，我又更进一步，将其扩展成了一个断断续续持续了数月的研究项目，最终整理发布了[涵盖 Altera MAX 3000 与 MAX 7000 全系列 CPLD 的熔丝映射表文档](https://github.com/dougg3/max-cpld-fusemap)。希望这份资料能为其他研究者今后的逆向工程提供有价值的参考。另外，如果你还没注意到，我还专门建了一个[存放 Linux 版 `jtagd` 修复补丁的 GitHub 仓库](https://github.com/dougg3/altera-jtagd-linux-fixes)，用于解决我在研究过程中撞上的几个恼人的 Altera 官方软件 Bug。

> I took the resulting MAX 3000A fuse map a step further and turned it into a months-long (off and on) research project culminating in the documentation of [fuse maps for the entire Altera MAX 3000 and MAX 7000 family of CPLDs](https://github.com/dougg3/max-cpld-fusemap). Hopefully this will be a useful reference for other people and their future reverse engineering efforts. Also, if you missed it, I now have [a GitHub repository with some Linux `jtagd` fixes](https://github.com/dougg3/altera-jtagd-linux-fixes) for annoying Altera bugs that I encountered during my research.
