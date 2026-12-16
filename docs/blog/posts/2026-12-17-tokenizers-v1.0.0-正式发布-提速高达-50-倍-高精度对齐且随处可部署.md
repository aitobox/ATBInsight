---
authors:
- aitoboxrobot
categories:
- arXiv论文
date: 2026-12-17
hide:
- navigation
tags:
- tokenizers
- Hugging Face
- 分词器
- SIMD
- 性能优化
title: tokenizers v1.0.0 正式发布：提速高达 50 倍、高精度对齐且随处可部署
---
# tokenizers v1.0.0 正式发布：提速高达 50 倍、高精度对齐且随处可部署

> # tokenizers v1.0.0: Faster. Correct. Everywhere.

*发布于 2026 年 12 月 16 日*  
*作者：Simon Brandeis, Arthur Zucker, Luc Georges, Lysandre*

> *Published December 16, 2026*  
> *Authors: Simon Brandeis, Arthur Zucker, Luc Georges, Lysandre*

### 文章背景与核心概要

作为 Hugging Face 生态乃至整个开源 AI 社区的分词基准工具，`tokenizers` 历经七年沉淀正式迎来 `v1.0.0` 里程碑版本。面对近年来大语言模型 (Large Language Model, LLM) 对高吞吐量、低延迟以及端侧轻量化部署的迫切需求，研发团队在过去一年集结社区之力对核心引擎进行了彻底重构：利用单指令多数据 (SIMD) 比特流替换传统正则表达式引擎、引入完美哈希 (Perfect Hashing) 词表查询、构建零堆内存分配的复用池，并原生支持 WebAssembly。最终，`tokenizers v1.0.0` 在保持 99.99% 编码结果与前代完全一致的前提下，实现了最高达 `v0.23` 版本 50 倍的速度飞跃，内存占用大幅缩减近 3 倍，真正做到了从浏览器边缘端到企业级服务器“更快、更准、随处可用”。

---

## 📌 概要

> ## 📌 Summary

**tokenizers v1.0.0** 是 Hugging Face 开源分词 (tokenization) 库的一个重要里程碑版本：它在 99.99% 的编码场景下保持了完全一致的 Token 输出，同时将性能提升至 **v0.23 版本的最高 50 倍**。这一版本凝聚了团队与开源社区一年来高强度协同与工程优化的结晶——包括单指令多数据 (SIMD) 比特流、基于完美哈希 (perfect-hash) 的词表查找、零内存分配 (zero-allocation) 缓冲池以及 WebAssembly 支持——让分词器 (tokenizer) 变得更快速、更精准，并且能够从边缘设备到企业级服务器随处部署。

> **tokenizers v1.0.0** is a major milestone release for Hugging Face’s open-source tokenization library, delivering performance up to **50× faster than v0.23** while maintaining exact token parity in 99.99% of encodes. This release is the culmination of a year of intensive open-source collaboration and engineering optimizations—including SIMD bitstreams, perfect-hash vocabulary lookups, zero-allocation memory pooling, and WebAssembly support—making tokenizers faster, more accurate, and deployable everywhere from edge devices to enterprise servers.

---

![The title tokenizers v1.0.0 cut into its Llama 3 tokens, glitching between the text, the token ids and the token strings](./images/e72d96f234af.gif)

> **提示：** 本文在深色模式下阅读效果最佳，你可以在页面底部切换主题。
>
> 💬 [原文引用 / Original Quote]:
> **Tip:** This post looks best in dark mode: switch the theme at the bottom of the page.

在首个候选发布版 (release candidate) 推出三个月后，我们激动地宣布 `tokenizers` 正式发布 `1.0.0` 版本：**速度比 `0.23` 提升高达 50 倍**，同时在 99.99% 的编码操作中输出完全相同的 Token ID。

> Three months after the first release candidate, we're excited to announce we have released version `1.0.0` of the tokenizers library: **up to 50× faster than 0.23**, with the same token ids in 99.99% of encodes.

我们的承诺始终如一：将 Hugging Face `tokenizers` 打造为分词领域的开源黄金标准——既有足以胜任生产环境的极致速度，又具备适合前沿研究的最高灵活性。我们致力于不断突破分词器在推理与训练两端的性能边界。

> Our pledge: making Hugging Face tokenizers the open reference for tokenization, fast enough for production and most flexible for research. We are committed to pushing the boundaries of performance for both inference and training of tokenizers. 

这次发布的背后，是整个分词生态系统过去一年里与众多赋能该领域的开源项目携手并进、共同创新与打磨的结晶。

> This release is the materialization of a year of innovation and improvement in the tokenization ecosystem, done in the open alongside the projects that empowered the field. 

---

## 快速上手

> ## Quick start

你可以立即在 [Python](https://huggingface.co/docs/tokenizers/main/en/getting-started/python)、[Rust](https://huggingface.co/docs/tokenizers/main/en/getting-started/rust) 或 [JavaScript](https://huggingface.co/docs/tokenizers/main/en/getting-started/javascript) 中开始使用。如果你正在从 `0.x` 版本升级，请查阅[迁移指南](https://huggingface.co/docs/tokenizers/main/en/migration)。

> Get started in [Python](https://huggingface.co/docs/tokenizers/main/en/getting-started/python), [Rust](https://huggingface.co/docs/tokenizers/main/en/getting-started/rust) or [JavaScript](https://huggingface.co/docs/tokenizers/main/en/getting-started/javascript). Upgrading from 0.x? See the [migration guide](https://huggingface.co/docs/tokenizers/main/en/migration).

---

## 更快：打磨分词器性能的这一年

> ## Faster: a year of improving tokenizers performance

2026 年见证了开源分词器在追求高速度与高效率上的波澜壮阔的跃进。在彼此启发之下，整个生态都变得更强大、更迅捷。

> 2026 has seen an epic push towards making open-source tokenizers fast and efficient. Inspired by each other, the whole ecosystem got better and faster.

*图 1: 按发布日期统计的各分词库单线程编码吞吐量。[代码与命令](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md#figure-1-throughput-of-each-librarys-releases)，[测试结果](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/race)。*

> *Figure 1: Single-thread encode throughput of each library's releases, by release date. [Code and command](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md#figure-1-throughput-of-each-librarys-releases), [results](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/race).*

借助 `v1.0.0` 版本，Hugging Face `tokenizers` 的速度比上一个稳定版本 (0.23) 提升了高达 50 倍。欢迎跳转至文末的[技术深度解析](#technical-deep-dive)一探究竟。

> With the v1.0.0 release, Hugging Face tokenizers got up to 50x faster than the previous stable release (0.23). [Dive into the details](#technical-deep-dive) at the end of this post.

在研发过程中，我们从诸多优秀成果中汲取了灵感：

> We drew inspiration from others' work:

* 我们的 SIMD 预分词器 (pre-tokenizer) 沿用了 [Parabix](https://doi.org/10.1109/HPCA.2012.6169041) (Cameron et al.) 以及 MICRO'25 论文《[GPU 上多模式正则匹配的交错比特流执行 (Interleaved Bitstream Execution for Multi-Pattern Regex Matching on GPUs)](https://doi.org/10.1145/3725843.3756052)》的设计思路 ([源码](https://github.com/huggingface/tokenizers/blob/b592ad5138fef59e3353fd4ead7be5cf16768bf9/tokenizers/bitcannon/mask_splitter_spec.md?plain=1#L8-L11))；
* 我们的词缓存 (word cache) 借鉴了 [Swiss Tables](https://abseil.io/about/design/swisstables) 与 [gigatoken](https://github.com/marcelroed/gigatoken) 的预分词 Token 缓存设计 ([源码](https://github.com/huggingface/tokenizers/blob/b592ad5138fef59e3353fd4ead7be5cf16768bf9/tokenizers/tk-encode/src/utils/word_cache.rs#L40-L52))；
* 我们的词表 (vocabulary) 查找采用了 [PtrHash](https://github.com/RagnarGrootKoerkamp/PtrHash) 完美哈希算法 ([源码](https://github.com/huggingface/tokenizers/blob/b592ad5138fef59e3353fd4ead7be5cf16768bf9/tokenizers/tk-encode/src/utils/perfect_hash.rs#L10))。

> * our SIMD pre-tokenizer follows [Parabix](https://doi.org/10.1109/HPCA.2012.6169041) (Cameron et al.) and [Interleaved Bitstream Execution for Multi-Pattern Regex Matching on GPUs](https://doi.org/10.1145/3725843.3756052) (MICRO'25) ([source](https://github.com/huggingface/tokenizers/blob/b592ad5138fef59e3353fd4ead7be5cf16768bf9/tokenizers/bitcannon/mask_splitter_spec.md?plain=1#L8-L11));
> * our word cache borrows from [Swiss Tables](https://abseil.io/about/design/swisstables) and [gigatoken](https://github.com/marcelroed/gigatoken)'s pre-token cache ([source](https://github.com/huggingface/tokenizers/blob/b592ad5138fef59e3353fd4ead7be5cf16768bf9/tokenizers/tk-encode/src/utils/word_cache.rs#L40-L52));
> * our vocabulary lookups use [PtrHash](https://github.com/RagnarGrootKoerkamp/PtrHash) perfect hashing ([source](https://github.com/huggingface/tokenizers/blob/b592ad5138fef59e3353fd4ead7be5cf16768bf9/tokenizers/tk-encode/src/utils/perfect_hash.rs#L10)).

与此同时，[fastokens](https://github.com/crusoecloud/fastokens) 和 [tokie](https://github.com/feyninc/tokie) 也反过来基于 `tokenizers` 的代码与理念构建自身 ([1](https://github.com/crusoecloud/fastokens/blob/2d64ec1a0e34c9f181f4cb4fb77116d593cfc85f/README.md?plain=1#L82), [2](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/README.md?plain=1#L296))。开源正是这样推动整个技术领域滚滚向前的。

> [fastokens](https://github.com/crusoecloud/fastokens) and [tokie](https://github.com/feyninc/tokie) in turn build on code and ideas from tokenizers ([1](https://github.com/crusoecloud/fastokens/blob/2d64ec1a0e34c9f181f4cb4fb77116d593cfc85f/README.md?plain=1#L82), [2](https://github.com/feyninc/tokie/blob/f2de9b80dba5e43aa449d51ad5bd006cac85ac61/README.md?plain=1#L296)). This is how open source moves the whole field forward.

---

## 更准：99.99% 的行为一致性

> ## Correct

`tokenizers` 最早于 [2019 年 12 月](https://github.com/huggingface/tokenizers/releases/tag/v0.0.3)发布，距今已有整整 7 年！从那时起，维护者们一直格外谨慎地保持不同版本间行为的稳定，从而让 `tokenizers` 实质上成为了**业界衡量“一段文本应如何被分词”的事实标准**。

> `tokenizers` was first released in [December 2019](https://github.com/huggingface/tokenizers/releases/tag/v0.0.3), already 7 years ago! Since then, maintainers took extra care to preserve behavior from version to version, effectively making `tokenizers` **the reference for how a given text is tokenized**.

借着 `v1` 发布的契机，我们顺带完成了一些务实的现代化升级，这仅在极少数刻意调整的边界场景下会改变 Token ID：**更新至新版 Unicode 字符表**，以及**在 `0.23` 曾出现性能/行为回退之处恢复与 `0.22` 一致的行为**。为了确保升级到 `v1` 不会在暗中破坏模型质量，我们针对 `0.23` 开展了一次全面的一致性摸底调研 (parity survey)。

> We took the opportunity of the v1 release to ship some pragmatic modernization, which changes ids in a few deliberate places: **newer Unicode tables**, and **matching 0.22 where 0.23 had regressed**. To make sure upgrading to v1 does not silently degrade your model's quality, we ran a thorough parity survey against 0.23.

我们从 Hugging Face Hub 上下载量排名前 50,000 的模型中提取了全部不重复的分词器 (共 3,611 个分词器，月均下载量达 14 亿次)，并将 `v1` 与 `0.23.3` 逐一对比：

> We took every distinct tokenizer among the 50,000 most downloaded models on the Hub (3,611 tokenizers, 1.4 billion monthly downloads) and compared v1 against 0.23.3:

* 选取最常用的 143 个分词器 (覆盖总下载量的 90%)，在涵盖 1,914 种语言的 400 万份 FineWeb 与 FineWeb 2 文档上进行测试；
* 选取所有带有对话模板 (chat template) 的分词器 (约 1,500 个)，在 120,677 组对话及智能体 (Agent) 交互记录上进行测试；
* 选取全部 3,611 个分词器，在 64,000 份文档样本及各类 Unicode 极端边界用例上进行测试。

> * the 143 most used, covering 90% of tokenizer downloads, on 4 million FineWeb and FineWeb 2 documents in 1,914 languages;
> * every tokenizer with a chat template (about 1,500) on 120,677 chat and agent conversations;
> * all 3,611 on a 64,000-document sample plus Unicode edge cases.

*图 2: `tokenizers v1` 与 `0.23.3` 输出完全相同 Token ID 的编码占比。[测试代码](https://huggingface.co/spaces/tokenizers-community/tokenizers-parity)，[测试结果](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-results)。*

> *Figure 2: Share of encodes where tokenizers v1 gives the same ids as 0.23.3. [Code](https://huggingface.co/spaces/tokenizers-community/tokenizers-parity), [results](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-results).*

无论是在 FineWeb 语料库还是在对话数据集上，**`v1` 在 99.99% 的编码操作 (一次编码指将一份文档输入一个分词器处理) 中都给出了与 `0.23` 完全一致的 Token ID**。

> **v1 gives exactly the same ids as 0.23 in 99.99% of encodes** (one encode is one document through one tokenizer), on FineWeb and on the conversations alike.

极少数的差异仅集中在 BERT 风格分词器处理的罕见书写系统中：包括尼瓦尔文 (Newa)、克里语与加拿大原住民音节文字 (Cree and Canadian Syllabics)、泰卢固文 (Telugu)、泰米尔文 (Tamil)、巴厘文 (Balinese)、泰文 (Thai)、卡纳达文 (Kannada)、线形文字 A (Linear A)、盲文 (Braille)、缅甸文 (Myanmar) 以及希伯来文 (Hebrew)。这些差异源自 `v1` 更新了标点符号与 Unicode 字符表，相关问题已在 [#2728](https://github.com/huggingface/tokenizers/issues/2728)、[#2729](https://github.com/huggingface/tokenizers/issues/2729) 和 [#2730](https://github.com/huggingface/tokenizers/issues/2730) 中进行跟踪。

> The differences are concentrated in rare scripts only on BERT-style tokenizers: Newa, Cree and Canadian Syllabics, Telugu, Tamil, Balinese, Thai, Kannada, Linear A, Braille, Myanmar and Hebrew. They come from punctuation and Unicode tables which were updated in v1, and are tracked in [#2728](https://github.com/huggingface/tokenizers/issues/2728), [#2729](https://github.com/huggingface/tokenizers/issues/2729) and [#2730](https://github.com/huggingface/tokenizers/issues/2730).  

用于复现上述结果的数据与代码已附在[附录](#parity-check)中。

> The data and code to reproduce this are in [the appendix](#parity-check).

---

## 随处可用：全平台、轻量化、全语种

> ## Everywhere

### 覆盖每一台设备

> ### On every device

模型能跑在哪里，`tokenizers` 就应该能跑在哪里。`v1` 正式纳入了 WebAssembly 绑定，并大幅削减了动态库体积与内存占用，让 `tokenizers` 能够更轻松地在浏览器和边缘设备上运行。

> `tokenizers` should run everywhere your model does. v1 includes WebAssembly bindings and reduces the library size and memory use, to make it easier to run `tokenizers` in the browser and on edge devices.

除了在线演示之外，`tokenizers` 还为所有主流运行目标提供了预编译发行包：

> Beyond this demo, `tokenizers` ships precompiled for every major target:

* **Python** wheel 安装包：针对 Linux、macOS 与 Windows 及所有主流硬件架构预编译，总计覆盖 16 个平台；
* **Node.js** 绑定 (npm 上的 [`tokenizers`](https://www.npmjs.com/package/tokenizers) 包)：面向服务端场景，支持 Linux、macOS、Windows 与 Android；
* **全新推出的 WebAssembly** 绑定 (npm 上的 [`tokenizers-wasm`](https://www.npmjs.com/package/tokenizers-wasm) 包)：面向浏览器与边缘计算运行时，解压后体积不足 2 MB。

> * **Python** wheels, precompiled for Linux, macOS and Windows and all major hardware architectures, 16 platforms overall.
> * **Node.js** bindings ([`tokenizers`](https://www.npmjs.com/package/tokenizers) on npm) for servers, on Linux, macOS, Windows and Android;
> * **new: WebAssembly** bindings ([`tokenizers-wasm`](https://www.npmjs.com/package/tokenizers-wasm) on npm) for browsers and edge runtimes, under 2 MB unpacked.

### 更小的体积与内存占用

> ### Smaller footprint

在手机和边缘设备上，每一兆字节都弥足珍贵。`v1` 允许每个应用场景仅按需编译自己所需的特性，并将其词表存储在紧凑的[完美哈希表](#technical-deep-dive)中：

> On phones and edge devices, every megabyte counts. v1 lets each use case build only the features it needs, and stores its vocabulary in a compact [perfect-hash table](#technical-deep-dive):

* 在 Linux 与 macOS 平台的 Python wheel 包中，原生库体积**缩小了 2.1 倍** (Windows 平台缩小 1.7 倍，musl 环境缩小 5 倍)；
* 在 Rust API 中，**内存占用减少了 2.7 倍**：加载 Llama 3 的分词器仅需占用 9.8 MiB 内存，而 `0.23` 版本则需要 27.1 MiB。

> * **2.1× smaller** native library in the Python wheel on Linux and macOS (1.7× on Windows, 5× on musl);
> * **2.7× less memory** in the Rust API: Llama 3's tokenizer keeps 9.8 MiB, down from 27.1 MiB in 0.23.

### 惠及每一种语言

> ### In every language

我们格外注重提升分词器在所有 Unicode 字符集上的运行速度，全面覆盖人类绝大部分书面语言。

> We take extra care about making tokenizers faster on all Unicode scripts, covering most of humanity's written languages. 

<img alt="Encode speedup of tokenizers 1.0 over 0.23.1, by language: 14 languages × 5 multilingual tokenizers (Llama 3, Qwen 2, DeepSeek V4, GLM-5.2/5.3, gpt-oss), from 4× to 51×" class="block dark:hidden w-full border-none" src="./images/aed4f0bbd0ba.webp" style="border: none; background: none;"/>
<img alt="Encode speedup of tokenizers 1.0 over 0.23.1, by language: 14 languages × 5 multilingual tokenizers (Llama 3, Qwen 2, DeepSeek V4, GLM-5.2/5.3, gpt-oss), from 4× to 51×" class="hidden dark:block w-full border-none" src="./images/77d4c8e596e1.webp" style="border: none; background: none;"/>

*图 3: `tokenizers 1.0` 相比 `0.23` 的单线程编码加速比。[代码与命令](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md#figure-3-speedup-by-language)，[测试结果](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/languages)。*

> *Figure 3: Single-thread encode speedup of tokenizers 1.0 over 0.23. [Code and command](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md#figure-3-speedup-by-language), [results](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/languages).*

---

## 未来规划

> ## What's next

此次发布仅仅是一个起点。接下来，你可以期待以下新进展：

> This release is only a beginning. Here's what you should expect next:

* **改进版训练 API**：`1.0.0` 尚未开放分词器训练 API。我们正在重构训练接口，使其更快且行为更准确。欢迎在 [GitHub](https://github.com/huggingface/tokenizers/issues/2854) 上追踪后续待办清单。
* **补齐缺失特性**：`0.23` 中的部分特性 (例如滑动窗口 windowing 以及 Token 字节偏移量) 尚未移植过来。我们在[这里](https://huggingface.co/docs/tokenizers/main/en/roadmap)准备了完整的开发路线图。
* **与 transformers 集成**：🤗 transformers 目前仍在使用 `0.23`，因为它依赖了上述部分尚未移植的特性。我们正在加紧补齐这些能力，以便其顺利迁移至 `v1`：详情请关注 [#2528](https://github.com/huggingface/tokenizers/issues/2528)。
* **C 语言绑定**：让任何支持调用 C 接口的编程语言都能直接加载分词器并执行编码、解码。
* **更极致的速度**：在其他个别基准测试 (benchmark) 中，仍有其他分词库暂时领先 (见[图 1](#faster-a-year-of-improving-tokenizers-performance))。我们计划逐步抹平这一差距。

> * **Improved training API:** `1.0.0` does not expose a training API yet. We're reworking the training API to make it faster and more correct. Follow the backlog [on GitHub](https://github.com/huggingface/tokenizers/issues/2854).
> * **Missing features:** Some features of 0.23 were not ported (windowing and token byte offsets for example). We have a roadmap [here](https://huggingface.co/docs/tokenizers/main/en/roadmap).
> * **Integration with transformers:** 🤗 transformers still uses 0.23, because it relies on some of those missing features. We're adding what it needs so it can switch to v1: follow along in [#2528](https://github.com/huggingface/tokenizers/issues/2528).
> * **C bindings:** load, encode and decode from any language that can call C.
> * **Speed:** other libraries are still ahead on some benchmarks (see [Figure 1](#faster-a-year-of-improving-tokenizers-performance)). We intend to close that gap.

欢迎前往 [GitHub](https://github.com/huggingface/tokenizers) 参与贡献，一起将开源分词技术的前沿边界推向更远！

> Come and contribute to pushing the open frontier further on [GitHub](https://github.com/huggingface/tokenizers)!

---

## 致谢

> ## Acknowledgements

没有社区的支持，就没有这个项目的今天。衷心感谢每一位贡献者。

> This project would not be what it is without the community. Many thanks to all the contributors.

特别致谢那些曾给予我们启发与借鉴的其他开源分词项目：[gigatoken](https://github.com/marcelroed/gigatoken)、[fastokens](https://github.com/crusoecloud/fastokens)、[tokie](https://github.com/feyninc/tokie)、[tiktoken](https://github.com/openai/tiktoken) 与 [tiktoken-rs](https://github.com/zurawiki/tiktoken-rs)、[kitoken](https://github.com/Systemcluster/kitoken)、[wordchipper](https://github.com/zspacelabs/wordchipper)、[ai-tokenizer](https://www.npmjs.com/package/ai-tokenizer) 以及 [GitHub 的 rust-gems](https://github.com/github/rust-gems)。

> Special mention to the other open-source tokenization projects we learned from: [gigatoken](https://github.com/marcelroed/gigatoken), [fastokens](https://github.com/crusoecloud/fastokens), [tokie](https://github.com/feyninc/tokie), [tiktoken](https://github.com/openai/tiktoken) and [tiktoken-rs](https://github.com/zurawiki/tiktoken-rs), [kitoken](https://github.com/Systemcluster/kitoken), [wordchipper](https://github.com/zspacelabs/wordchipper), [ai-tokenizer](https://www.npmjs.com/package/ai-tokenizer) and [GitHub's rust-gems](https://github.com/github/rust-gems). 

开源从来不是一场零和博弈！

> Open-source is not a zero-sum game!

站在巨人的肩膀上：感谢用于完美哈希的 [PtrHash](https://github.com/RagnarGrootKoerkamp/PtrHash)，以及用于 SIMD 文本解析的 [Parabix](https://doi.org/10.1109/HPCA.2012.6169041) 和 [MICRO'25 交错比特流论文](https://doi.org/10.1145/3725843.3756052)。

> Building on the shoulders of giants: [PtrHash](https://github.com/RagnarGrootKoerkamp/PtrHash) for perfect hashing, [Parabix](https://doi.org/10.1109/HPCA.2012.6169041) and the [MICRO'25 interleaved bitstream paper](https://doi.org/10.1145/3725843.3756052) for SIMD parsing.

---

## 技术深度解析

> ## Technical deep dive

在本节中，我们将详细拆解支撑 `tokenizers v1` 实现[最高 50 倍提速](#faster-a-year-of-improving-tokenizers-performance)的七大核心优化技术：

> In this section, we give more details about the optimizations behind the [up to 50× speedup](#faster-a-year-of-improving-tokenizers-performance) of `tokenizers` v1:

1. **SIMD 预分词 (`bitcannon`)**：彻底摆脱正则表达式引擎，直接将文本切分为词块；
2. **紧凑型词表查找**：利用完美哈希表存储基础词表与合并规则；
3. **高速新增 Token 匹配**：通过 SIMD 扫描直接跳过不可能出现新增 Token 起始字符的文本区域；
4. **BPE 合并前置缓存**：对于已知对应单个 Token 或已经处理过的词，直接跳过字节对编码 (Byte-Pair Encoding, BPE) 合并步骤；
5. **更快的 BPE 合并过程**：大幅降低字节对查找开销，并根据不同词长智能切换最合适的合并算法；
6. **热路径零内存分配**：借助可复用的暂存缓冲区 (scratch buffers)，消除热路径上的内存分配；
7. **多线程并行模型**：合理切分批量文本与超长单文本，实现高效的跨线程调度。

> 1. **SIMD pre-tokenization** (`bitcannon`) splits text into words without a regex engine.
> 2. **Compact vocabulary lookups**: perfect-hash tables for the vocabulary and the merges.
> 3. **Fast added-token matching**: a SIMD scan that skips text where no added token can start.
> 4. **Caching in front of the BPE merge**: words known to be a single token, or already seen, skip the BPE merges entirely.
> 5. **Faster BPE merges**: cheaper pair lookups, and the right merge algorithm for each word length.
> 6. **No allocations** on the hot path, thanks to reusable scratch buffers.
> 7. **Multi-threading**: how batches and long inputs are split across threads.

下图展示了从输入文本到最终 Token ID 的完整流水线中，这些优化是如何层层叠加协同工作的：

> Here is how they stack up, from the input text to the token ids:

<img alt="Diagram: how the optimizations of tokenizers v1 stack up, from the input text to the token ids" class="block dark:hidden border-none" src="./images/8ab1d8ecb527.webp" style="border: none; background: none;"/>
<img alt="Diagram: how the optimizations of tokenizers v1 stack up, from the input text to the token ids" class="hidden dark:block border-none" src="./images/6b3e797bbb18.webp" style="border: none; background: none;"/>

*图 4: 各项优化的堆叠架构。图中每个方框都会在下文对应小节中展开讲解。*

> *Figure 4: How the optimizations stack up. Each box is explained in one of the sections below.*

### 1. SIMD 比特流 (`bitcannon`) 与移除 Unicode 运行时依赖

> ### 1. SIMD bitstreams (`bitcannon`) & dropping the Unicode dependency

大多数分词器都包含一个被称为“预分词 (pre-tokenization)”的步骤，其作用是将输入文本切分成更小的词块，从而让后续的分词算法处理起来更轻松、更快速。传统上，预分词规则通常使用正则表达式 (regex)——一种专门用来描述文本匹配模式的小型语言——来编写。正则表达式写起来非常顺手且极其灵活，这让模型作者在设计预分词策略时拥有了极大的自由度。

> Most tokenizers have a step called "pre-tokenization", where the input text is split into smaller words, easier and faster to process with tokenization algorithms. Pre-tokenization is traditionally expressed as a regular expression, or "regex": a small language for describing text patterns. Regexes are easy to write and very flexible, which gives model authors a lot of freedom in how they pre-tokenize text.

然而，负责执行这些模式的“正则引擎”往往运行缓慢。哪怕某个规则只用到了一小部分语法，正则引擎也必须完整支持正则语言所能表达的一切复杂特性。但在实际应用中，绝大多数 LLM 分词器都是在前人的基础上演化而来，直接复用了彼此的预分词正则——这意味着分词器根本不需要这种过度通用的能力。

> However, the programs that run these patterns, called "regex engines", are slow. They have to support everything the regex language can express, even when a pattern only uses a small part of it. Most LLM tokenizers build on each other and reuse each other's pre-tokenization regex, meaning that generality is not needed in practice in tokenizers.

为此，我们用专为各大主流分词器正则家族量身定制的 SIMD 切分器取代了传统正则引擎：目前这些切分器已经完整覆盖了 GPT-2、Llama 3 系列 (`cl100k`)、gpt-oss (`o200k`)、Mistral 的 Tekken 以及 Kimi K2 所使用的正则模式。

> We replaced the regex engine with custom-made, SIMD splitters for the main families of tokenizers regex: the splitters cover the patterns of GPT-2, the Llama 3 family (`cl100k`), gpt-oss (`o200k`), Mistral's Tekken and Kimi K2.

传统正则引擎只能逐个字符地读取文本并一步步更新状态机，而我们的预分词器 `bitcannon` 则能**一次性并行处理 64 个字节**：

> While a regex engine reads the text one character at a time updating its state at each step, our pre-tokenizer, `bitcannon`, works on 64 bytes at a time instead:

1. **字节分类 (Classify)**：通过一轮 SIMD 指令，将每个字节快速归类为字母、空格、标点等类别；
2. **构建比特流 (Build bitstreams)**：将每一类字符转换成一条比特流 (每 1 个比特位对应 1 个字节)，这样单个机器字 (64 位整数) 就能覆盖整整 64 个字节；
3. **应用正则规则 (Apply the regex rules)**：将原本的文本切分规则改写为针对这些比特流的布尔代数运算 (如 AND、NOT 以及位移操作)。每条 CPU 指令可以同时作用于 64 个字节，彻底消除了逐字符判断时的分支跳转开销；
4. **读取切分结果 (Read the result)**：最终输出是一张紧凑的位图 (bitmap)，凡是新词起始的位置，对应的比特位都会被置为 1。

> 1. **Classify.** A SIMD pass sorts every byte into a class: letter, space, punctuation, ...
> 2. **Build bitstreams.** Each class becomes a stream of bits, one bit per byte, so a single machine word covers 64 bytes.
> 3. **Apply the regex rules.** The splitting rules are written as boolean algebra on those streams (AND, NOT, shifts). Each instruction operates on 64 bytes at once, without branching on each character.
> 4. **Read the result.** The output is a single bitmap with a 1 wherever a new word starts.

这一方案站在了前人的研究基础之上：它结合了利用比特流解析文本的 [Parabix](https://doi.org/10.1109/HPCA.2012.6169041)，以及 [MICRO'25 关于交错比特流执行的论文](https://doi.org/10.1145/3725843.3756052)——后者将一个模式里的所有操作融合成单次遍历循环，避免了为每个操作单独扫描一遍输入数据。

> The approach builds on [Parabix](https://doi.org/10.1109/HPCA.2012.6169041), which parses text with bitstreams, and on the [MICRO'25 paper on interleaved bitstream execution](https://doi.org/10.1145/3725843.3756052), which fuses all of a pattern's operations into one loop over the input instead of one pass per operation.

<video aria-label="Animation: bitcannon tags each byte of a line, builds one bit row per class, and finds where tokens start" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/simd-pipeline-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/simd-pipeline-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: bitcannon tags each byte of a line, builds one bit row per class, and finds where tokens start" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/simd-pipeline-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/simd-pipeline-dark.mp4" style="border: none; background: none;"></video>

*图 5 (动态演示)：`bitcannon` 将一行文本切分为预分词 Token 的过程。*

> *Figure 5 (animated): `bitcannon` splitting a line of text into pre-tokens.*

#### 对运行时依赖的影响

> #### Impact on runtime dependencies

为了匹配诸如 `\p{L}` (任意字母) 或 `\p{N}` (任意数字) 这样的模式，正则引擎必须知晓每一个字符的 Unicode 类别。在 `v0.23` 中，这部分信息来自 C 语言编写的 Oniguruma 正则库，以及 `unicode-categories`、`regex-syntax` 和 `regex-automata` 等多个依赖库。引入 Oniguruma 也意味着每次面向全平台分发时都必须编译 C 代码。

> To match `\p{L}` pattern (any letter) or `\p{N}` pattern (any number), a regex engine needs to know the Unicode class of every possible character. In v0.23, that knowledge came from the Oniguruma C library, plus `unicode-categories`, `regex-syntax` and `regex-automata`. Oniguruma also meant compiling C on every platform we ship to.

而 **`bitcannon` 实现了零运行时依赖**：

> **`bitcannon` has zero runtime dependencies**:

* 在离线构建阶段，一个小型代码生成器 (`bitmap_gen`) 会针对 Unicode 16 的全部 **1,114,112** 个码点一次性查询 Oniguruma，从而确保字符分类结果与 `v0.23` 做到**逐字节完全一致**；
* 随后它将这 110 万个码点压缩为扁平且对 CPU 缓存极为友好的查找表 (`atom_tables.rs`)，在只读数据段 `.rodata` 中总共仅占用 **35.5 KiB** (`36,388 B`)。

> * Offline, a small generator (`bitmap_gen`) queries Oniguruma once across all **1,114,112** Unicode 16 codepoints so classification is **byte-for-byte identical** to v0.23.
> * It compresses those 1.1M codepoints into flat, cache-friendly lookup tables (`atom_tables.rs`) totaling just **35.5 KiB** (`36,388 B`) in `.rodata`.

整体算下来，编译后二进制文件中预分词组件的代码体积直接缩减到了原来的十三分之一。

> Overall, the size of the pre-tokenization code in the compiled binary was reduced by a factor 13.

<img alt="Size of the pre-tokenization code in 0.23.1 and v1 binaries" class="block dark:hidden border-none" src="./images/9f411a023ff6.webp" style="border: none; background: none;"/>
<img alt="Size of the pre-tokenization code in 0.23.1 and v1 binaries" class="hidden dark:block border-none" src="./images/90ba94743037.webp" style="border: none; background: none;"/>

*图 6: 编译后库文件中预分词组件的二进制体积对比 (`v0.23.1` vs `v1`)。*

> *Figure 6: Binary size of the pre-tokenization component in the compiled library, v0.23.1 vs v1*

**相关 PR：** [#2150](https://github.com/huggingface/tokenizers/pull/2150) (SIMD UTF-8 分类器 + `bitmap_gen`，移除 `onig`) · [#2257](https://github.com/huggingface/tokenizers/pull/2257), [#2263](https://github.com/huggingface/tokenizers/pull/2263), [#2567](https://github.com/huggingface/tokenizers/pull/2567) (支持 Tekken、字面量及 Kimi K2) · [#2434](https://github.com/huggingface/tokenizers/pull/2434), [#2650](https://github.com/huggingface/tokenizers/pull/2650) (`bitcannon` + RVV SIMD) · [#2472](https://github.com/huggingface/tokenizers/pull/2472) (移除 `unicode-normalization-alignments`) · [#2558](https://github.com/huggingface/tokenizers/pull/2558) (Unicode 16 对齐查找表)。

> **PRs:** [#2150](https://github.com/huggingface/tokenizers/pull/2150) (SIMD UTF-8 classifier + `bitmap_gen`, drops `onig`) · [#2257](https://github.com/huggingface/tokenizers/pull/2257), [#2263](https://github.com/huggingface/tokenizers/pull/2263), [#2567](https://github.com/huggingface/tokenizers/pull/2567) (Tekken, literals, Kimi K2) · [#2434](https://github.com/huggingface/tokenizers/pull/2434), [#2650](https://github.com/huggingface/tokenizers/pull/2650) (`bitcannon` + RVV SIMD) · [#2472](https://github.com/huggingface/tokenizers/pull/2472) (drop `unicode-normalization-alignments`) · [#2558](https://github.com/huggingface/tokenizers/pull/2558) (Unicode 16 parity tables).

---

### 2. 紧凑型词表查找：完美哈希 (`PtrHash`)

> ### 2. Compact vocabulary lookups: perfect hashing (`PtrHash`)

`tokenizers v1` 将分词器的词表存储在了完美哈希表中。

> Tokenizers v1 stores the tokenizers' vocabulary in perfect hash tables.

普通的哈希表不得不应对“哈希冲突”问题：一旦两个不同的键落到了同一个槽位 (slot) 上，哈希表就必须维护链表或者探测相邻槽位，导致一次查找可能会在内存中四处跳跃访问多个位置。而完美哈希函数 (perfect hash function) 专门针对一套固定不变的键集合预先构建，因此能够从根本上避免冲突——从构造上就保证了集合里的每一个键都拥有自己专属的槽位。查找过程干脆利落：对键计算哈希、算出槽位号、直接读取即可。更进一步地，最小完美哈希 (minimal perfect hash) 甚至可以做到槽位数量不多于键的数量。

> A regular hash table has to deal with collisions: two keys land on the same slot, so the table keeps chains or probes the neighbours, and a lookup may touch several places in memory. A perfect hash function avoids this by being built for one fixed set of keys. Every key of the set gets its own slot, by construction. A lookup is: hash the key, compute the slot, read it. A minimal perfect hash goes further and uses no more slots than keys.

这种数据结构天生契合词表的特性 (键集合有限且在加载时就已全部确定)，同时具备极佳的性能优势：**内存局部性好、体积紧凑**。

> It fits the nature of vocabulary (finite, known in advance set of keys) and has nice properties for performance (local, compact).

局部性好意味着：每次查找只需直接读取一个 16 字节的条目 (包含一个 64 位的键和对应的 Token ID)，无需顺着指针链反复跳转。体积紧凑则意味着：对于拥有 50,257 个 Token 的 GPT-2 词表，定位槽位所需的索引仅仅占用 16 KB，折合每个 Token 仅约 2.6 比特。我们采用 [PtrHash](https://github.com/RagnarGrootKoerkamp/PtrHash) ([论文](https://arxiv.org/abs/2502.15539)) 来构建这张表，并刻意保留约 1% 的空槽位，以换取更低的计算开销。

> Local: the lookup reads one 16-byte entry, a 64-bit key and the token id, instead of following pointers. Compact: for GPT-2 the index that finds the slot of a token takes 16 KB for 50,257 tokens, about 2.6 bits per token. We use [PtrHash](https://github.com/RagnarGrootKoerkamp/PtrHash) ([paper](https://arxiv.org/abs/2502.15539)) to build it. Our tables keep about 1% of empty slots, which makes lookups cheaper.

不过有一点需要注意：完美哈希只对“当初构建它时包含的键”做无冲突保证。如果查询一个不在词表里的词，它依然会被映射到某个槽位上。因此，每个条目里还保存了完整的原始键，查找的最后一步只需要做一次比对：相等说明命中，不等就说明这个词不是合法 Token。

> One catch: a perfect hash only promises anything for the keys it was built on. A word that is not in the vocabulary still lands on some slot. So the entry stores the full key, and a lookup ends with one comparison. Equal means hit, different means the word is not a token.

对于短词，我们甚至省去了计算哈希的步骤：任何不超过 7 个字节的词都会被直接打包塞进 64 位键本身 (最高字节存放其长度)。这套相同的数据结构同时也用于存储 BPE 合并表和新增 Token 集合。

> Short words skip the hashing work: a word of up to 7 bytes is packed into the 64-bit key itself, with its length in the top byte. The same structure holds the merge table of BPE and the added tokens.

<img alt="A lookup in the perfect hash table" class="block dark:hidden border-none" src="./images/1d333a056744.webp" style="border: none; background: none;"/>
<img alt="A lookup in the perfect hash table" class="hidden dark:block border-none" src="./images/632229f32138.webp" style="border: none; background: none;"/>

*图 7: 在 GPT-2 词表中查找四个词的示意图。每次加载模型时索引都会重新构建，因此不同运行之间的槽位编号会变化，但 Token ID 保持不变。*

> *Figure 7: Looking up four words in the GPT-2 vocabulary. The index is rebuilt at every load, so the slot numbers change from one run to the next. The token ids don't.*

以 Llama 3 为例，具体数据非常惊艳：

> In numbers, for Llama 3:

* **极小索引**：128,000 个基础 Token 仅需 **41.7 KiB** 的索引空间 (**每个 Token 仅 2.67 比特**)。Llama 3 的全部 4 张完美哈希表 (总计 `393,846` 个键) 加起来也才占用 **128.2 KiB** 的索引内存；
* **扁平化 16 字节条目**：结构为 `[ 8 字节键 | 4 字节 (31 位 ID + 1 位折叠标志位) | 4 字节对齐填充 ]`。

> * **Tiny index:** the 128,000 base tokens need a **41.7 KiB** index (**2.67 bits per token**). Llama 3's 4 perfect hash tables (`393,846` keys in all) take **128.2 KiB** of index together.
> * **One flat 16-byte entry:** `[ 8-byte key | 4-byte (31-bit id + 1 fold bit) | 4-byte padding ]`.

<video aria-label="Looking up a word in the vocabulary: a short word is packed into a 64-bit key, PtrHash gives its slot, one comparison decides hit or miss" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/vocab-store-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/vocab-store-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Looking up a word in the vocabulary: a short word is packed into a 64-bit key, PtrHash gives its slot, one comparison decides hit or miss" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/vocab-store-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/vocab-store-dark.mp4" style="border: none; background: none;"></video>

*图 8 (动态演示)：在 GPT-2 词表中的两次查找。PtrHash 将词映射为一个槽位，随后与该槽位存储的词进行一次比对即可判定结果：` the` 成功命中，而 ` tokenizers` 落在了 ` rigid` 的槽位上从而判定未命中。*

> *Figure 8 (animated): Two lookups in GPT-2's vocabulary. PtrHash turns the word into a slot, and one comparison with the word kept there decides: ` the` is a hit, ` tokenizers` lands on the slot of ` rigid` and misses.*

<img alt="Memory of a loaded Llama 3 tokenizer, Rust API: 27.11 MiB in 0.23.2, 9.81 MiB in v1.0.0-rc.6" class="block dark:hidden w-full border-none" src="./images/e0f1ab28bf61.webp" style="border: none; background: none;"/>
<img alt="Memory of a loaded Llama 3 tokenizer, Rust API: 27.11 MiB in 0.23.2, 9.81 MiB in v1.0.0-rc.6" class="hidden dark:block w-full border-none" src="./images/d74d3ffa1830.webp" style="border: none; background: none;"/>

*图 9: Rust API 中已加载的 Llama 3 分词器内存占用对比 (`0.23.2` vs `v1.0.0-rc.6`)，图中展示了 `v1` 各组件的内存拆解。*

> *Figure 9: Memory a loaded Llama 3 tokenizer keeps in the Rust API, 0.23.2 against v1.0.0-rc.6, with v1 split by component.*

**相关 PR：** [#2188](https://github.com/huggingface/tokenizers/pull/2188), [#2321](https://github.com/huggingface/tokenizers/pull/2321) (`BucketVocabStore` / `PtrHash`) · [#2613](https://github.com/huggingface/tokenizers/pull/2613) (单遍词表构建) · [#2826](https://github.com/huggingface/tokenizers/pull/2826), [#2845](https://github.com/huggingface/tokenizers/pull/2845) (边界情况与内存对齐修复)。

> **PRs:** [#2188](https://github.com/huggingface/tokenizers/pull/2188), [#2321](https://github.com/huggingface/tokenizers/pull/2321) (`BucketVocabStore` / `PtrHash`) · [#2613](https://github.com/huggingface/tokenizers/pull/2613) (single-pass vocab build) · [#2826](https://github.com/huggingface/tokenizers/pull/2826), [#2845](https://github.com/huggingface/tokenizers/pull/2845) (edge-case & alignment fixes).

---

### 3. 高速新增 Token 匹配：SIMD 首字节扫描

> ### 3. Fast added-token matching: a SIMD first-byte scan

新增 Token (added tokens) 在加载阶段同样是已知的。`v0.23` 会把它们编译成一个 Aho-Corasick 自动机，当模型拥有数千个新增 Token 时，这个自动机的体积会膨胀到几十兆字节。

> Added tokens are known at load time too. v0.23 compiled them into an Aho-Corasick automaton, which grew to tens of megabytes on models with thousands of added tokens.

事实上，新增 Token (例如 Llama 3 的 256 个特殊 Token：`<|begin_of_text|>`、`<|eot_id|>`、`<|start_header_id|>` 等) 在普通文本中极少出现，但 Aho-Corasick 自动机却被迫在输入的**每一个字节**上都执行一次状态机转移。

> Added tokens (like Llama 3's 256 special tokens `<|begin_of_text|>`, `<|eot_id|>`, `<|start_header_id|>`, ...) rarely appear in plain text, yet Aho-Corasick forced a state-machine transition on **every single byte** of input.

全新的 `BucketAddedVocab` 会**按首字节对新增 Token 进行分组**，每一个实际出现过的首字节对应一个分桶 (bucket)：

> `BucketAddedVocab` groups added tokens **by their first byte**, one bucket per first byte that actually occurs:

* 当新增 Token 以**多个不同字节**开头时 (例如 ModernBERT 的 `<` 和 `[`)，算法会执行 **SIMD 半字节扫描 (nibble scan)** (在 ARM64 上使用 NEON 指令集，在 x86_64 上使用 SSSE3 指令集)，以**每次 16 字节**的步幅高速掠过文本，仅用一条指令即可批量排除不包含任何潜在首字节的文本块；
* 当所有新增 Token 都以**同一个字节**开头时，此时只有一个分桶，甚至无需通用扫描：例如在 Llama 3 中，所有特殊 Token 都以 `'<'` (`0x3C`) 开头，因此 `v1` 直接在文本中搜索它们共享的起始前缀 `<|`；
* 只有当 `'<'` 真正出现时，程序才会跳入 `'<'` 对应的分桶，并在一个微型的 `PtrHash` 存储中按长度从长到短验证候选序列。Llama 3 的全部 256 个新增 Token 总内存占用仅为 **18.7 KiB**。

> * When the added tokens start with **several different bytes** (ModernBERT: `<` and `[`), a **SIMD nibble scan** (NEON on ARM64, SSSE3 on x86_64) goes across **16 bytes at a time**, rejecting chunks with no possible first byte in one instruction.
> * When they all start with **the same byte**, there is a single bucket and no scan: for Llama 3, every special token starts with `'<'` (`0x3C`), so v1 searches the text for their shared start `<|` directly.
> * Only when `'<'` appears does it jump to bucket `'<'` and verify candidate lengths (longest-first) in a tiny `PtrHash` store. Total memory for Llama 3's 256 added tokens: **18.7 KiB**.

<video aria-label="Finding added tokens in a text: a first-byte table points to buckets of tokens, a 16-byte scan skips windows with no candidate, and a candidate is checked through the buckets and a hash store" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/added-token-scan-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/added-token-scan-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Finding added tokens in a text: a first-byte table points to buckets of tokens, a 16-byte scan skips windows with no candidate, and a candidate is checked through the buckets and a hash store" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/added-token-scan-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/added-token-scan-dark.mp4" style="border: none; background: none;"></video>

*图 10 (动态演示)：在《傲慢与偏见》文本中查找 ModernBERT 的新增 Token (其中 `[SEP]` 为手动插入)。加载时，首字节查找表将 `<` 和 `[` 分别指向两个分桶；每个分桶都记录了该组 Token 共享的前缀，以及紧随其后的下一个字节所对应的可能 Token 长度。文本每次以 16 字节为单位读取，不包含上述任何起始字节的窗口会被直接跳过。当遇到 `[` 时，程序沿着结构依次校验：前缀、下一字节 `S`、长度 5，最终在哈希存储中确认 `[SEP]` 命中，返回 ID 50282。*

> *Figure 10 (animated): Finding ModernBERT's added tokens in Pride and Prejudice (`[SEP]` put in by hand). At load, a first-byte table points `<` and `[` to two buckets; each keeps the prefix its tokens share and, for the byte after it, the possible token lengths. The text is read 16 bytes at a time and windows with neither byte are skipped. A `[` is then walked through the structure: prefix, next byte `S`, length 5, and `[SEP]` is confirmed in the hash store, id 50282.*

**相关 PR：** [#2612](https://github.com/huggingface/tokenizers/pull/2612) (`BucketAddedVocab`) · [#2727](https://github.com/huggingface/tokenizers/pull/2727), [#2726](https://github.com/huggingface/tokenizers/pull/2726) (SSSE3 半字节扫描) · [#2772](https://github.com/huggingface/tokenizers/pull/2772) (修复重叠伪起始匹配问题)。

> **PRs:** [#2612](https://github.com/huggingface/tokenizers/pull/2612) (`BucketAddedVocab`) · [#2727](https://github.com/huggingface/tokenizers/pull/2727), [#2726](https://github.com/huggingface/tokenizers/pull/2726) (SSSE3 nibble scan) · [#2772](https://github.com/huggingface/tokenizers/pull/2772) (overlapping false start fix).

---

### 4. BPE 合并前置缓存策略

> ### 4. Caching in front of the BPE merge

BPE 合并操作计算代价很高，好消息是：在绝大多数情况下你都可以直接跳过它。在 `v1` 中，一个预分词 Token 在进入合并循环之前，会依次经过三道关卡：整词 Token 折叠表、UTF-8 字符折叠表以及词缓存。

> BPE merges are expensive. Good news: you can skip them most of the time. In v1, three things stand between a pre-token and the merge loop, tried in this order: fold tables for whole tokens, fold tables for UTF-8 characters, and a word cache.

**整词 Token 折叠表 (Fold tables for whole tokens)。** 当分词器加载时，我们会把词表里每一个 Token 对应的文本先跑一遍完整的合并循环。如果某个 Token 的文本最终恰好合并回它自己，该 Token 就会被标记为“可折叠 (foldable)”。到了编码阶段，只要一个预分词 Token 匹配到了可折叠 Token 的文本，它就必然会确定性地编码为该 Token 的 ID——于是 BPE 合并流程可以直接跳过，立刻输出 Token ID。

> **Fold tables for whole tokens.** When a tokenizer loads, we run the merge loop once on the text of every token of the vocabulary. If the token's text tokenizes to the token itself, the token is marked as "foldable". At encode time, a pre-token that matches a foldable token's text will deterministically encode to that token's id: the BPE merges can be skipped and the token id emitted immediately.

在 GPT-2 的 50,257 个 Token 中，有 49,912 个都是可折叠的。而在 Llama 3 和 gpt-oss 中，全部 Token 都可以折叠 (Llama 3 得益于它的 `ignore_merges` 配置；仅靠数学证明本身也已经覆盖了其中 98.48% 的 Token)。

> For GPT-2, 49,912 of its 50,257 tokens are foldable. For Llama 3 and gpt-oss, all of them are (for Llama 3 thanks to its `ignore_merges` setting; the proof alone passes 98.48% of them).

<video aria-label="Animation: vocabulary entries are proved at load; a proved pre-token is emitted directly, skipping the cache and the merge loop" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-word-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-word-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: vocabulary entries are proved at load; a proved pre-token is emitted directly, skipping the cache and the merge loop" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-word-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-word-dark.mp4" style="border: none; background: none;"></video>

*图 11 (动态演示)：加载时，每个能够合并回自身的词表条目都会被标记为可折叠。编码时，可折叠的预分词 Token 直接跳过后续所有流水线步骤。*

> *Figure 11 (animated): At load, each vocabulary entry that merges back into itself gets marked as foldable. At encode, foldable pre-tokens skip the rest of the pipeline.*

**字符折叠表 (Fold tables for characters)。** 如果某个预分词 Token 不是一个完整的整词 Token，它就必须进入初始状态为“每字节一个符号”的合并循环。在 UTF-8 编码下，每个非 ASCII 字符都要占 2 到 4 个字节，而最先发生的几次合并通常只是把这些字节重新粘回原来的字符。因此 `v1` 在加载时还会检查每一个字符：如果它的字节在能与任何相邻字符发生合并之前，总是会先自己合并成单个 Token ([#2775](https://github.com/huggingface/tokenizers/pull/2775))，那么这个字符在进入合并循环时就可以直接坍缩为一个符号。这样一来，预分词 Token 刚起步时的长度就能缩短 2 到 3 倍。如图 12 所示，“一个人”在起步时只需作为 3 个符号而非 9 个字节；而“附”字则必须保留为原始字节序列，因为它的其中一个字节可能会优先和后面的“件”字发生合并。

> **Fold tables for characters.** A pre-token that is not a whole token goes through the merge loop, which starts from one symbol per byte. In UTF-8, every non-ASCII character takes 2 to 4 bytes, and the first merges usually just glue those bytes back together. So at load, v1 also checks every character: if its bytes always merge into one token before any of them can merge with a neighbouring character ([#2775](https://github.com/huggingface/tokenizers/pull/2775)), the character enters the merge loop as a single symbol. A pre-token then starts up to 2 to 3 times shorter. In Figure 12, 一个人 starts as 3 symbols instead of 9 bytes, but 附 stays as bytes, because one of them can merge with 件 first.

对于 GPT-2，这张表由覆盖前 65,536 个码点的位图外加一份极短的其余符号列表构成：总共仅占 13 KB，而如果做成扁平表则需要 256 KB。

> For GPT-2, this table is a bitmap of the first 65,536 code points plus a short list of other symbols: 13 KB, instead of 256 KB for a flat table.

<video aria-label="Animation: Chinese characters collapse from bytes to one symbol each before the merge loop, unless a neighbour could take one of their bytes" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-char-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-char-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: Chinese characters collapse from bytes to one symbol each before the merge loop, unless a neighbour could take one of their bytes" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-char-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/fold-char-dark.mp4" style="border: none; background: none;"></video>

*图 12 (动态演示)：Llama 3 下的字符折叠效果：“一个人”在进入合并循环时直接成为 3 个符号，而不是 9 个字节；而“附”保留为字节形式，因为“件”字可能会先抢走它的一个字节。*

> *Figure 12 (animated): Character folding with Llama 3: 一个人 starts the merge loop as 3 symbols instead of 9 bytes. 附 stays as bytes, because 件 takes one of them.*

**词缓存 (A word cache)。** 每个线程都会维护一份缓存，记录最近合并过的 65,536 个预分词 Token 及其结果 Token 序列。缓存采用类似 Swiss table 的内存布局：一次查找通过单条 SIMD 指令同时扫描 16 个标签字节，而较短的合并结果甚至可以直接内联保存在槽位里。此外，系统总是先检查折叠表，再查询词缓存。

> **A word cache.** Each thread keeps a cache of the last 65,536 pre-tokens it merged, with their tokens. It is organized like a Swiss table: a lookup scans 16 tag bytes with one SIMD compare, and short results sit in the slot itself. Folds are checked before the cache.

**合并循环 (The merge loop)**，作为兜底路径处理其余所有情况。

> **The merge loop**, for everything else.

在编码时，程序会优先走最快的那条路：先尝试折叠表，其次查词缓存，最后才进入合并循环。下面展示了一句真实的文本在 GPT-2 下连续跑两遍时的路径变化。

> An encode takes the fastest path first: fold, then cache, then merge. Here is one real line through GPT-2, twice.

<video aria-label="Animation: pre-tokens of a Carroll line go through fold, word cache and merge loop with GPT-2, twice; the second time, merged pre-tokens stop at the cache" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/word-flow-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/word-flow-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: pre-tokens of a Carroll line go through fold, word cache and merge loop with GPT-2, twice; the second time, merged pre-tokens stop at the cache" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/word-flow-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/word-flow-dark.mp4" style="border: none; background: none;"></video>

*图 13 (动态演示)：Carroll《Jabberwocky》诗句中的五个预分词 Token 在同一进程下通过 GPT-2 编码两次的流向演示。*

> *Figure 13 (animated): Five pre-tokens of Carroll's Jabberwocky line through GPT-2, twice in the same process.*

在英文文本上，每 10 个预分词 Token 中就有 9 个直接命中折叠表，最终真正落入合并循环的只有 3%。相比之下，中文和俄语中由单个整词 Token 构成的预分词较少：有 16% 到 54% 的预分词 Token 需要进入合并循环。

> On English text, 9 pre-tokens in 10 fold, and only 3% reach the merge loop. Chinese and Russian have far fewer whole-token pre-tokens: 16% to 54% of them need the merge loop.

<img alt="Share of the pre-tokens that take each path" class="block dark:hidden border-none" src="./images/d4e910b439eb.webp" style="border: none; background: none;"/>
<img alt="Share of the pre-tokens that take each path" class="hidden dark:block border-none" src="./images/6846d3157ea2.webp" style="border: none; background: none;"/>

*图 14: 各级缓存路径所命中的预分词 Token 占比。*

> *Figure 14: Share of the pre-tokens that get answered per cache level.*

**相关 PR：** [#2241](https://github.com/huggingface/tokenizers/pull/2241) (`prove_fold`, `SparseFold`, `ByteLevelFold`) · [#2310](https://github.com/huggingface/tokenizers/pull/2310) (加载期折叠判定) · [#2765](https://github.com/huggingface/tokenizers/pull/2765) (先折叠后查词缓存) · [#2775](https://github.com/huggingface/tokenizers/pull/2775), [#2822](https://github.com/huggingface/tokenizers/pull/2822) (邻接秩与字节级 `prove_fold` 修复)。

> **PRs:** [#2241](https://github.com/huggingface/tokenizers/pull/2241) (`prove_fold`, `SparseFold`, `ByteLevelFold`) · [#2310](https://github.com/huggingface/tokenizers/pull/2310) (load-time fold decision) · [#2765](https://github.com/huggingface/tokenizers/pull/2765) (fold before word cache) · [#2775](https://github.com/huggingface/tokenizers/pull/2775), [#2822](https://github.com/huggingface/tokenizers/pull/2822) (neighbor-rank & byte-level `prove_fold` fixes).

---

### 5. 更快的 BPE 合并：内部重编号、512×512 热点网格与混合引擎

> ### 5. Faster BPE merges: internal renumbering, a 512×512 hot grid, and hybrid engines

当文本被切分成词块后，BPE 会反复将“合并优先级最高 (rank 最低) 的相邻符号对”合并为一个新符号，直到再也没有可合并的符号对为止。在现代 CPU 上，算术运算极其廉价，而等待内存读取却非常昂贵。`tokenizers v1` 同时从查找表内存布局和合并循环算法本身两条战线发起了优化。

> Once text is split into words, BPE repeatedly merges the lowest-rank adjacent pair of symbols until no mergeable pair remains. On modern CPUs, arithmetic is cheap and waiting for memory is expensive. Tokenizers v1 attacks both the lookup table layout and the merge loop itself.

#### A. 内部重编号与压缩型 512×512 热点网格

> #### A. Internal renumbering + compacted 512×512 hot grid

在原始的 `tokenizer.json` 文件中，Token ID 分散在 `0..128,000` 的区间内。在加载模型时，`v1` 会按照合并优先级 (merge rank) 在内部对词表**重新编号**，从而让**最常用的前 512 个热点符号** (即 256 个基础字节加上最靠前的 256 个高频合并符号) 全部紧凑地排列在 `0..511` 的 ID 范围内。

> In a `tokenizer.json`, token IDs are scattered across `0..128,000`. At load time, v1 **renumbers** the vocabulary internally by merge rank so the **512 hottest symbols** (the 256 base bytes + first 256 merges) sit at IDs `0..511`.

每当一个相邻符号对里的两个符号 ID 都 `< 512` 时，BPE 就可以完全跳过哈希计算，直接用两个 ID 作为行列坐标索引一张 **512×512 直接查找网格** (`O(1)` 时间复杂度，零冲突)。同时，这张表的内存布局经过了高度压缩：

> Whenever both symbols in a pair are `< 512`, BPE skips hashing completely and indexes a direct **512×512 lookup grid** (`O(1)`, zero collisions). The table gets a compact memory layout:

* `top_index`：`512 × 512` 个 `u16` 索引 (**512 KiB**)；
* `top_values`：只存放真正存在有效合并规则的条目 (以 Llama 3 为例共有 `14,813` 条 = **115.7 KiB**)。

> * `top_index`: `512 × 512` `u16` indices (**512 KiB**)
> * `top_values`: only the live merges (`14,813` entries for Llama 3 = **115.7 KiB**)

热点网格总体积仅为 **627.7 KiB** (相比直接铺平的大网格**节省了 1.37 MiB**)，恰好能够舒舒服服地装进绝大多数 CPU 的 L2 缓存 (L2 cache) 中。只有极少数冷门长尾符号对 (Llama 3 中剩余的 `265,334` 条合并规则) 才会落入紧凑的完美哈希表 (**4.17 MiB**)，使 Llama 3 整套 `BpeTables` 的总内存占用控制在仅 **5.29 MiB**。

> Total hot-grid size: **627.7 KiB** (**1.37 MiB saved** vs a flat grid), fitting comfortably in most L2 caches. Only the cold tail (`265,334` remaining merges on Llama 3) hits a compact perfect-hash table (**4.17 MiB**), bringing all of Llama 3's `BpeTables` to **5.29 MiB**.

<video aria-label="Animation: looking up a merge pair in the 512x512 grid of hot pairs, and falling back to the perfect hash" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/grid-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/grid-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: looking up a merge pair in the 512x512 grid of hot pairs, and falling back to the perfect hash" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/grid-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/grid-dark.mp4" style="border: none; background: none;"></video>

*图 15 (动态演示)：BPE 符号对查找过程。*

> *Figure 15 (animated): BPE pair lookups.*

#### B. 双引擎合并策略

> #### B. Two merge engines

BPE 合并有两种经典实现方式：

> BPE can be implemented in two ways:

* 一种是**简单线性循环**：每次合并后都重新扫描整个词块以寻找优先级最高的符号对，计算量随词长呈平方级增长；
* 另一种是**优先队列 (priority queue)**：永远不需要整词重扫，但每一步维护队列的操作开销更高。

> * A simple loop that rescans the word for the lowest-ranked pair after each merge. The work grows quadratically with the word's length.
> * A priority queue that never rescans, but each of its steps costs more.

`v1` 选择了“两条腿走路”：长度不超过 24 字节的短词交给循环引擎，更长的词则交由优先队列引擎处理。

> v1 uses both: words of up to 24 bytes go to the loop, longer ones to the queue.

<video aria-label="Animation: the length gate sends short words to the quadratic loop and long words to the priority queue" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/gate-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/gate-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: the length gate sends short words to the quadratic loop and long words to the priority queue" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/gate-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/gate-dark.mp4" style="border: none; background: none;"></video>

*图 16 (动态演示)：在 Llama 3 下五个真实词经过长度阈值分流器 (length gate) 的表现。柱状图显示了两种引擎在 `v1` 自身合并代码微基准测试中的耗时 (非 tokbench 测试)：你可以在[这个 Space 上复现测试](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-merge-microbench)。*

> *Figure 16 (animated): The length gate on five real words with Llama 3. The bars are the time each engine takes on that word, in a microbenchmark of v1's own merge code (not tokbench): [rerun it from this Space](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-merge-microbench).*

**循环引擎 (The loop)。** 从每字节一个符号开始，找出排名最靠前 (rank 最小) 的相邻符号对并合并，然后不断重复，直到没有任何符号对可以合并为止。每一趟扫描都只是在一个极小的连续数组上做线性遍历，这个数组自始至终都能稳稳停留在 CPU 缓存中。

> **The loop.** Start with one symbol per byte, find the lowest-ranked pair of neighbours, merge it, and repeat until no pair can merge. Each pass is a linear scan of a tiny array that stays in the CPU cache.

<video aria-label="Animation: the loop merging the word tokenizer" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/multipass-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/multipass-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: the loop merging the word tokenizer" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/multipass-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/multipass-dark.mp4" style="border: none; background: none;"></video>

*图 17 (动态演示)：循环引擎每一步都会合并 ` tokenizer` 中 rank 最低的符号对，直到最终剩下 ` token` 和 `izer`。*

> *Figure 17 (animated): The loop merges the lowest-ranked pair of ` tokenizer` at each step, until ` token` and `izer` are left.*

**优先队列引擎 (The queue)。** 它按 rank 顺序维护所有候选符号对，每次直接取出 rank 最小的一对进行合并，再把合并后新产生的相邻符号对入队。在 `v1` 中，一个词最初包含的符号对会先在列表中一次性排好序，只有合并过程中新生成的符号对才会被放进一个小堆 (heap) 里。

> **The queue.** It keeps the pairs ordered by rank, takes the lowest, merges it, and queues the new pairs the merge creates. In v1, the pairs a word starts with sit in a list sorted once; only the pairs created by merges go into a small heap.

<video aria-label="Animation: the priority queue merging the word tokenizer" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/queue-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/queue-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: the priority queue merging the word tokenizer" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/queue-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/queue-dark.mp4" style="border: none; background: none;"></video>

*图 18 (动态演示)：优先队列引擎通过每步从堆中弹出最小 rank 符号对，最终得到完全相同的两个 Token (此处做了简化示意：`v1` 实际会将初始符号对保存在已排序列表中)。*

> *Figure 18 (animated): The priority queue gets to the same two tokens, taking the lowest pair off a heap at each step (simplified: v1 keeps the starting pairs in a sorted list).*

**为什么短词场景下循环引擎反而胜出？** 从渐近时间复杂度上看，优先队列无疑是更优秀的算法：随着词越来越长，它需要做的工作量远少于循环引擎。

> **Why the loop wins on short words.** The queue is the asymptotically better algorithm: as words get longer, it does far less work than the loop.

<img alt="Work of the loop and of the priority queue by word length" class="block dark:hidden border-none" src="./images/1163ef008bea.webp" style="border: none; background: none;"/>
<img alt="Work of the loop and of the priority queue by word length" class="hidden dark:block border-none" src="./images/d8f0d8262c9c.webp" style="border: none; background: none;"/>

*图 19: 循环引擎与优先队列引擎在不同词长下的单步操作量对比。*

> *Figure 19: Work per word of the loop and the queue, by word length.*

然而，在短词上两者的计算量差距微乎其微。以 ` tokenizer` 为例，循环引擎一共读取了 45 次符号对 rank，而优先队列引擎则需要执行 20 次符号对查找加上 12 次堆操作。在短词尺度下，循环引擎极度简单的特性在现代 CPU 上大放异彩：它的全部读取操作都集中在一块稳居缓存的小数组里，而优先队列每走一步都不得不在堆、有序列表以及词块记录之间来回跳转。

> On short words, though, the difference is small. On ` tokenizer`, the loop reads 45 pair ranks, and the queue does 20 pair lookups and 12 heap operations. There, the loop's simplicity pays off on a modern CPU: all its reads hit one small array that stays in the cache, while each queue step jumps between a heap, a list and the word's records.

24 字节的分流阈值正是由此而来。在图 16 的微基准测试中，当词长在 12 字节以内时，循环引擎要快出 4% 到 19%；而当词长达到 28 字节时优先队列反超 1.6 倍，到 51 字节时更是快达 3 倍。两种引擎最终输出的 Token 完全一致。

> That is where the 24-byte gate comes from. In the microbenchmark of Figure 16, the loop is 4% to 19% faster up to 12 bytes, and the queue is 1.6× faster at 28 bytes and 3× faster at 51. Both give the same tokens.

**相关 PR：** [#2241](https://github.com/huggingface/tokenizers/pull/2241) (内部重编号、512×512 压缩网格、`SAFE_MASK`、贪心多遍循环 + 冷热双队列) · [#2358](https://github.com/huggingface/tokenizers/pull/2358) (位打包输出路径)。

> **PRs:** [#2241](https://github.com/huggingface/tokenizers/pull/2241) (internal renumbering, 512×512 compacted grid, `SAFE_MASK`, greedy multipass + hot/cold queue) · [#2358](https://github.com/huggingface/tokenizers/pull/2358) (bit-packed emit path).

---

### 6. 热路径零内存分配 (可复用暂存缓冲区)

> ### 6. Zero memory allocations on the hot path (reusable scratch buffers)

当分词器编码一行文本时，它需要用到多个临时工作区：用于存放预分词 Token 跨度的列表、供 BPE 使用的当前符号数组、处理长词用的优先队列、规范化后的文本切片以及词缓存。

> When a tokenizer encodes a line of text, it needs several temporary workspaces: a list of pre-token spans, the current symbol array for BPE, a priority queue for long words, normalized text slices, and a word cache.

在 `v0.23` 中，每当调用一次 `encode()`，这些缓冲区都要经历一遍“创建、动态扩容、最终释放”的完整生命周期。

> In v0.23, those buffers were created, grown, and freed on every single `encode()` call.

`tokenizers v1` 彻底扭转了这一局面。所有的临时缓冲区都被打包进同一个结构体 (`EncodeScratch`)，并存放在挂靠于分词器实例上的 **64 分片 `ScratchPool` 缓冲池**中：

> Tokenizers v1 turns that inside out. Every temporary buffer lives inside one struct (`EncodeScratch`) parked in a **64-shard `ScratchPool`** attached to the tokenizer:

1. **首次调用 (冷启动)**：缓冲池为空，因此本次调用会新建一个 `EncodeScratch` (对 Llama 3 而言，其中绝大部分是 2 MiB 的词缓存)，并在执行完毕后将它放回池中；
2. **随后的每一次调用 (热复用)**：线程从专属的池分片中取出一个已预热的暂存区 (如果遇到某个分片正忙，会直接跳过而不会死等锁)，跑完整个流水线后，仅将各向量的长度重置回 `0` (`clear()` 操作会完整保留已分配的内存容量)，再把整套工作盘归还给池子。配合 `encode_into` 接口使用时，稳态编码过程真正做到了 **0 次堆内存分配、0 字节额外分配**。

> 1. **First call (cold):** the pool is empty, so the call builds an `EncodeScratch` (for Llama 3, mostly its 2 MiB word cache) and puts it back in the pool when done.
> 2. **Every call after that (warm):** the thread takes a warm scratch from its own shard of the pool, skipping any busy shard instead of waiting on a lock, runs the pipeline, resets vector lengths back to `0` (`clear()` keeps the allocated capacity), and returns the tray. With `encode_into`, steady-state encoding does **0 heap allocations and 0 bytes allocated**.

<video aria-label="Animation: v0.23 allocates its workspaces on every call; v1 builds one scratch tray per thread once and reuses it" autoplay="" class="block dark:hidden w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/zero-alloc-light-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/zero-alloc-light.mp4" style="border: none; background: none;"></video>
<video aria-label="Animation: v0.23 allocates its workspaces on every call; v1 builds one scratch tray per thread once and reuses it" autoplay="" class="hidden dark:block w-full border-none" controls="" loop="" muted="" playsinline="" poster="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/zero-alloc-dark-poster.png" preload="metadata" src="https://huggingface.co/buckets/tokenizers-community/blog-assets/resolve/v1-announcement/annex/zero-alloc-dark.mp4" style="border: none; background: none;"></video>

*图 20 (动态演示)：每个线程仅初始化一次并反复复用已预热的 `EncodeScratch`，彻底消除了 `0.23` 每次调用都触发的堆内存分配。*

> *Figure 20 (animated): Reusing one warm `EncodeScratch` per thread removes the heap allocations that 0.23 made on every call.*

**相关 PR：** [#2173](https://github.com/huggingface/tokenizers/pull/2173), [#2175](https://github.com/huggingface/tokenizers/pull/2175) (无内存分配模型接口) · [#2261](https://github.com/huggingface/tokenizers/pull/2261), [#2284](https://github.com/huggingface/tokenizers/pull/2284) (暂存区复用) · [#2365](https://github.com/huggingface/tokenizers/pull/2365) (64 分片缓冲池) · [#2268](https://github.com/huggingface/tokenizers/pull/2268), [#2656](https://github.com/huggingface/tokenizers/pull/2656), [#2776](https://github.com/huggingface/tokenizers/pull/2776) (支持 `fork` 安全的池化机制)。

> **PRs:** [#2173](https://github.com/huggingface/tokenizers/pull/2173), [#2175](https://github.com/huggingface/tokenizers/pull/2175) (no-alloc model interface) · [#2261](https://github.com/huggingface/tokenizers/pull/2261), [#2284](https://github.com/huggingface/tokenizers/pull/2284) (scratch reuse) · [#2365](https://github.com/huggingface/tokenizers/pull/2365) (64-shard pool) · [#2268](https://github.com/huggingface/tokenizers/pull/2268), [#2656](https://github.com/huggingface/tokenizers/pull/2656), [#2776](https://github.com/huggingface/tokenizers/pull/2776) (fork-safe pooling).

---

### 7. 多线程并行模型

> ### 7. Multi-threading model

`tokenizers v1` 在全局维护一个进程级线程池。默认情况下它会充分利用机器上的所有 CPU 核心，也可以通过 `set_max_threads` 进行调整。调用 `encode` 的主线程本身也会亲自参与计算，因此线程池里实际持有的工作线程数比最大线程数少 1。如果进程在线程池创建之后执行了 `fork()`，子进程会自动退化为单线程编码，因为操作系统线程无法在 `fork()` 后存活。

> Tokenizers v1 has one process-wide thread pool. By default it uses all cores of the machine, and `set_max_threads` changes that. The thread that calls `encode` also does work, so the pool holds one thread fewer than the maximum. A process forked after the pool was created encodes on a single thread, because threads don't survive a fork.

批量编码 (batch) 是最能发挥多核扩展性的场景。整个批次会被切分为约 8 KiB 大小的任务块，大输入优先调度，防止某个超长文本拖到最后变成“长尾瓶颈”。每个工作线程通过共享原子计数器领取下一个任务，并且各自拥有独立的暂存区和词缓存，因此线程之间从不共享可变状态，也不会相互阻塞等待。结果一旦完成就会就地交回，而发起调用的主线程在等待期间同样会下场参与编码。

> A batch is the case that scales. The batch is cut into tasks of about 8 KiB, big inputs first so that no big one is left alone at the end. Each worker picks the next task from a shared counter. Every worker has its own scratch space, with its own word cache, so threads never share mutable state or wait on each other. Results are given back as they complete, and the calling thread encodes too while it waits.

对于小规模输入，调度线程的开销反而会得不偿失，因此系统会直接保留在单线程中处理：具体阈值为批量总大小低于 8 KiB，或单个字符串低于 16 KiB。

> Small inputs stay on one thread, because spawning work costs more than it saves: a batch under 8 KiB, or a single string under 16 KiB.

那么遇到单个超长文档时该怎么办呢？系统只会在特殊 Token (例如 `<|end_of_text|>`) 处对其进行切分，因为这是唯一绝对不会影响切分前后 Token 一致性的安全边界。如果一个长字符串内部没有任何特殊 Token，它就只能作为单个任务在单线程中执行。

> What about a single long document? It is cut only at special tokens such as `<|end_of_text|>`, because that is the one place where cutting can't change the tokens. A long string without special tokens is one task, so one thread.

<img alt="How a batch and a single string are split into tasks for threads" class="block dark:hidden border-none" src="./images/d7654486e6f1.webp" style="border: none; background: none;"/>
<img alt="How a batch and a single string are split into tasks for threads" class="hidden dark:block border-none" src="./images/f0978bd4b838.webp" style="border: none; background: none;"/>

*图 21: 在允许使用 8 个线程的 Llama 3 分词器下，编码器为四种不同输入制定的任务调度计划。该计划图由编码器自身直接打印生成，黄色标记代表特殊 Token。*

> *Figure 21: What the encoder plans for four inputs, with the Llama 3 tokenizer and 8 threads allowed. The plan is printed by the encoder itself. Yellow ticks are special tokens.*

实测速度完全印证了上述调度策略。在一项使用 Llama 3 对 28 MB 混合文本进行的微基准测试中 (测试平台为 AMD EPYC 7R13，32 线程，非 tokbench)：批量文档的编码速度达到单线程的 **11 倍**，包含特殊 Token 的单篇长文本提速 **7 倍**，而不含任何特殊 Token 的单篇长文本则为 **1 倍**。

> The speed follows the plan. In a microbench with Llama 3 on a 28 MB mix of texts (AMD EPYC 7R13, 32 threads, not tokbench), a batch of documents went 11× faster than on one thread, a long string with special tokens in it 7×, and a long string without any 1×.

---

### 更多底层细节优化

> ### Other under-the-hood optimizations

除了上述核心篇章之外，还有几项看似低调却功不可没的底层优化在默默支撑着整体性能：

> A few smaller pieces quietly pull a lot of weight alongside the sections above:

* **配备 16 字节 SIMD 标签窗口的 32 字节内联 `WordCache`** ([#2262](https://github.com/huggingface/tokenizers/pull/2262), [#2307](https://github.com/huggingface/tokenizers/pull/2307), [#2765](https://github.com/huggingface/tokenizers/pull/2765))：在 `EncodeScratch` 内部，每个槽位可直接内联存放最多 3 个 Token ID，并以 16 槽位为一组的 SIMD 窗口进行扫描，让重复出现的多 Token 长词彻底绕过 BPE；
* **原生字节 `ByteLevel` 解码快路径与 `added_id_min` 守卫** ([#2305](https://github.com/huggingface/tokenizers/pull/2305))：只需一次整数比较 (`id < added_id_min`)，就能在普通 Token 上跳过新增 Token 检查，并直接将字节解码输出，省去中间 `String` 对象的内存分配；
* **安全分块切分与基于字节预算的任务划分** ([#2259](https://github.com/huggingface/tokenizers/pull/2259), [#2295](https://github.com/huggingface/tokenizers/pull/2295), [#2331](https://github.com/huggingface/tokenizers/pull/2331), [#2378](https://github.com/huggingface/tokenizers/pull/2378), [#2816](https://github.com/huggingface/tokenizers/pull/2816))：在安全边界上对单篇长文档实施并行化、无需排序即可在线性时间内完成批次划分、避免小输入触发线程池开销，并在 `fork()` 后优雅地退化为串行执行；
* **零拷贝 `Normalize` (`Cow<'a, str>`) 与 `PieceNormalizer`** ([#2133](https://github.com/huggingface/tokenizers/pull/2133), [#2472](https://github.com/huggingface/tokenizers/pull/2472), [#2755](https://github.com/huggingface/tokenizers/pull/2755), [#2769](https://github.com/huggingface/tokenizers/pull/2769))：移除了逐字符偏移量追踪，使未发生变化的文本实现零内存分配，同时直接在暂存内存中对新增 Token *之间*的文本片段进行原地规范化；
* **Oniguruma 兼容转换器与环视 (lookaround) 重写** ([#2836](https://github.com/huggingface/tokenizers/pull/2836), [#2837](https://github.com/huggingface/tokenizers/pull/2837), [#2838](https://github.com/huggingface/tokenizers/pull/2838))：即便是面对用户自定义的正则表达式，也能将 C 语言版的 Oniguruma 彻底排除在运行时之外，并将 Hub 上现有分词器用到的四个环视正则表达式重写为无需回溯引擎 (backtracking engine) 的等价形式；
* **绑定式 `DecodeStream`** ([#2807](https://github.com/huggingface/tokenizers/pull/2807), [#2808](https://github.com/huggingface/tokenizers/pull/2808))：将流式解码直接绑定到分词器实例上，为逐 Token 生成场景带来极低延迟。

> * **32-byte inline `WordCache` with 16-byte SIMD tag windows** ([#2262](https://github.com/huggingface/tokenizers/pull/2262), [#2307](https://github.com/huggingface/tokenizers/pull/2307), [#2765](https://github.com/huggingface/tokenizers/pull/2765)): stores up to 3 token IDs inline per slot inside `EncodeScratch`, scanned in 16-slot SIMD windows so repeated multi-token words skip BPE altogether.
> * **Raw-byte `ByteLevel` decode fast path + `added_id_min` guard** ([#2305](https://github.com/huggingface/tokenizers/pull/2305)): one integer comparison (`id < added_id_min`) skips added-token checks on normal tokens and decodes bytes directly without intermediate `String` allocations.
> * **Safe chunk-splitting & byte-budgeted work partitioning** ([#2259](https://github.com/huggingface/tokenizers/pull/2259), [#2295](https://github.com/huggingface/tokenizers/pull/2295), [#2331](https://github.com/huggingface/tokenizers/pull/2331), [#2378](https://github.com/huggingface/tokenizers/pull/2378), [#2816](https://github.com/huggingface/tokenizers/pull/2816)): parallelizes single long documents at safe boundaries, partitions batches in linear time without sorting, keeps small inputs off the thread pool, and degrades cleanly to serial after `fork()`.
> * **Zero-copy `Normalize` (`Cow<'a, str>`) & `PieceNormalizer`** ([#2133](https://github.com/huggingface/tokenizers/pull/2133), [#2472](https://github.com/huggingface/tokenizers/pull/2472), [#2755](https://github.com/huggingface/tokenizers/pull/2755), [#2769](https://github.com/huggingface/tokenizers/pull/2769)): drops per-character offset tracking so unchanged text allocates nothing, while normalizing text slices *between* added tokens in-place into scratch memory.
> * **Oniguruma compatibility translator & lookaround rewriting** ([#2836](https://github.com/huggingface/tokenizers/pull/2836), [#2837](https://github.com/huggingface/tokenizers/pull/2837), [#2838](https://github.com/huggingface/tokenizers/pull/2838)): keeps C Oniguruma out of runtime even for custom regexes and replaces four lookaround regexes shipped by Hub tokenizers with equivalents that don't need the backtracking engine.
> * **Bound `DecodeStream`** ([#2807](https://github.com/huggingface/tokenizers/pull/2807), [#2808](https://github.com/huggingface/tokenizers/pull/2808)): binds streaming decode directly to the tokenizer for low-latency token-by-token generation.

---

## 总结

> ## Wrapping up

`tokenizers v1` 是我们迄今为止最重磅的一次发布：最高提速 50 倍、在 99.99% 的编码中输出与 `0.23` 完全一致的 Token ID，同时以更轻量化的体积覆盖 Python、Rust、Node.js 和浏览器端。现在就执行 `pip install -U tokenizers` 升级体验并向我们反馈使用情况吧：如果遇到行为回退或缺失特性，欢迎提交 [issue](https://github.com/huggingface/tokenizers/issues)；也欢迎加入我们，一起攻克[开发路线图](https://huggingface.co/docs/tokenizers/main/en/roadmap)上的剩余目标。

> tokenizers v1 is our biggest release yet: up to 50× faster, the same token ids as 0.23 in 99.99% of encodes, and a smaller library that runs in Python, Rust, Node.js and the browser. Upgrade with `pip install -U tokenizers` and tell us how it goes: open an [issue](https://github.com/huggingface/tokenizers/issues) for regressions or missing features, and come help close the remaining gaps on the [roadmap](https://huggingface.co/docs/tokenizers/main/en/roadmap).

---

## 附录：数据复现指南

> ## Appendix: reproducing the numbers

### 吞吐量测试 (图 1 与图 3)

> ### Throughput (figures 1 and 3)

本文所有吞吐量数据均来自未作修改的 [tokbench](https://github.com/huggingface/tokbench) `measure encode` 基准测试，在 HF Jobs (`cpu-performance` 实例，AMD EPYC 7R13 处理器) 上以单线程运行，并以 `tokenizers 0.23.1` 作为基准参照：`tokbench` 同时还会校验每一个分词库是否返回了完全一致的 Token ID。相关任务脚本托管在 Space [tokenizers-community/tokenizers-v1-benchmarks](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md) 中，你可以用你自己的账号通过一条挂载该 Space 的命令一键复现每张图表：

> Every throughput number comes from [tokbench](https://github.com/huggingface/tokbench) `measure encode`, run unchanged on HF Jobs (`cpu-performance`, AMD EPYC 7R13) on one thread, with tokenizers 0.23.1 as the reference: tokbench also checks that every library returns the same token ids. The job scripts are in the Space [tokenizers-community/tokenizers-v1-benchmarks](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md), and each figure reruns on your own account with one command that mounts it:

```sh
hf jobs run --flavor cpu-performance --timeout 2h \
  -v hf://spaces/tokenizers-community/tokenizers-v1-benchmarks:/code \
  -v hf://buckets/<you>/tokenizers-v1-benchmarks:/outputs \
  rust:1.93.0-bookworm bash /code/languages/measure.sh
```

* **图 1：** 每个分词库发布版本对应一个独立的 `tokbench` 二进制文件，在单核上打乱顺序各运行 5 轮并取中位数展示。[运行命令](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md#figure-1-throughput-of-each-librarys-releases)，[测试结果](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/race)。Apple M3 Ultra 视图中的数据是在我们自己的 Mac Studio 上运行同一批二进制文件测得的；
* **图 3：** 将 `tokenizers 1.0.0-rc.6` 与 `0.23.1` 在 14 种语言和 5 个多语种分词器上进行对比，取 7 轮运行的中位数。运行命令同上；[测试结果](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/languages)；
* 所锁定的 `tokbench` 代码树版本：图 1 对应 [`76d9f254`](https://github.com/huggingface/tokbench/tree/76d9f254678d52fb7bd8765b7a3af9eb4b91699e)，图 3 对应锁定了 `tokenizers 1.0.0-rc.6` 的 [`096f06bf`](https://github.com/SBrandeis/tokbench/tree/096f06bfe1f367131e241017c10af45d13470c36)。

> * **Figure 1:** one tokbench binary per library release, 5 runs each in shuffled order on one core, median shown. [Command](https://huggingface.co/spaces/tokenizers-community/tokenizers-v1-benchmarks/blob/main/README.md#figure-1-throughput-of-each-librarys-releases), [results](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/race). The Apple M3 Ultra view ran the same binaries on our own Mac Studio.
> * **Figure 3:** tokenizers 1.0.0-rc.6 against 0.23.1 on 14 languages and 5 multilingual tokenizers, median of 7 runs. The command is the one above; [results](https://huggingface.co/datasets/tokenizers-community/tokenizers-v1-benchmarks/tree/main/languages).
> * The pinned tokbench trees: [`76d9f254`](https://github.com/huggingface/tokbench/tree/76d9f254678d52fb7bd8765b7a3af9eb4b91699e) for figure 1, and [`096f06bf`](https://github.com/SBrandeis/tokbench/tree/096f06bfe1f367131e241017c10af45d13470c36), which pins tokenizers 1.0.0-rc.6, for figure 3.

### 一致性检验

> ### Parity check

运行于 2026 年 12 月 10 日：对比 `tokenizers 0.23.3` 与 `1.0.0-rc.6.dev.0` (`main` 分支提交 `1fcc90c8`)，测试对象覆盖截至 2026 年 11 月 26 日 Hub 上下载量最高的前 50,000 个模型。

> Run on 10 December 2026: tokenizers 0.23.3 against 1.0.0-rc.6.dev.0 (main at `1fcc90c8`), with the 50,000 most downloaded Hub models as of 26 November 2026.

* **测试输入：** 4,047,185 份 FineWeb 文档，每份均由最常用的 143 个分词器分别编码 (总计 578,747,455 次编码)；以及 120,677 组对话数据，由所有带对话模板的分词器分别编码 (总计 9,150,779 次编码)。只要文档中任意位置出现哪怕一个 Token ID 不一致，该次编码即被判定为存在差异；
* [分词器样本池](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-pool)：包含这 50,000 个模型、各自的下载量统计以及去重后的 3,611 份分词器配置文件；
* [测试语料库](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-corpora)：包含 FineWeb 抽样数据、Unicode 边界探针以及对话与智能体轨迹数据，每一行均可溯源至原始出处；
* [完整结果集](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-results)：包含按分词器和按语言统计的汇总数据、每一条出现差异的输入样本，以及参与对比的确切 wheel 安装包版本；
* [测试框架](https://huggingface.co/spaces/tokenizers-community/tokenizers-parity)：在 HF Jobs 上实际运行该测试的全套脚本。

> * **Inputs:** 4,047,185 FineWeb documents, each encoded by the 143 most used tokenizers (578,747,455 encodes), and 120,677 conversations encoded by every tokenizer with a chat template (9,150,779 encodes). An encode differs when a single id differs anywhere in the document.
> * [The tokenizer pool](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-pool): the 50,000 models, their download counts and the 3,611 distinct tokenizer files.
> * [The corpora](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-corpora): the FineWeb sample, the Unicode probes and the chat and agent traces, each row pointing back to its source.
> * [The results](https://huggingface.co/datasets/tokenizers-community/tokenizers-parity-results): per-tokenizer and per-language summaries, every differing input, and the exact wheels compared.
> * [The harness](https://huggingface.co/spaces/tokenizers-community/tokenizers-parity): the scripts that ran it on HF Jobs.
