---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-12-01
hide:
  - navigation
tags:
  - Anthropic
  - Rust
  - Python
  - Messages API
  - 架构迁移
  - 系统性能
title: "Anthropic 核心 Messages API 向 Rust 架构迁移实战"
---

# Anthropic 核心 Messages API 向 Rust 架构迁移实战

> # Migrating our Messages API to Rust

### 文章背景与核心概要
随着生成式 AI 浪潮的席卷，Anthropic 旗下的核心业务入口 Messages API 经历了惊人的 1800 倍流量激增，原本基于 Python 快速搭建的后端服务在 CPU 与内存管理上逐渐触碰到了性能天花板。为了在服务不停机、业务不冻结的前提下完成底层脱胎换骨，团队借助 Claude 智能体将整个 API 架构全量重构为高性能的 Rust 实现。然而，在这场重构战役中，真正的瓶颈早已不是“如何写出代码”，而是在复杂的生产环境中“如何百分之百验证逻辑的正确性”；工程团队通过将生产系统转变为实时“校验器 (Verifier)”，搭建起多层嵌套的自动验证闭环与知识沉淀机制，成功实现了单请求 CPU 消耗骤降约 70%、首字响应延迟削减约 20% 的硬核突破。这一实践不仅展现了 Rust 驱动超大规模 AI 基础设施的巨大威力，也为软件工业界提供了 AI 时代自动化架构迁移的典范样本。

---

## 1. 内容提要

> ## Executive Summary

在软件工程领域，许多复杂难题往往受困于一种被称为“**生成器–校验器差距** (generator–verifier gap) ”的鸿沟：借助类似 Claude 这样的 AI 工具，编写生成一套解决方案已经变得轻而易举；然而，如何在线上真实生产环境中严格验证其正确性，反而成了最核心的工程瓶颈。

> Many engineering problems suffer from a **generator–verifier gap**: while generating a solution with AI (like Claude) has become remarkably easy, verifying its correctness in live production systems remains the primary bottleneck. 

本文将深入拆解 Anthropic 是如何在 API 流量暴增 1800 倍的背景下，将其核心的 [Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) 从 Python 全面迁移至 Rust 的工程全景。面对持续变动的业务逻辑、大模型回复的非确定性以及严苛的用户隐私约束，工程团队别出心裁地将生产环境中的 Messages API 本身打造成了一个实时运行的“真值校验器”。通过搭建自动化验证闭环、提示词检查点 (Prompt Checkpointing) 以及智能体驱动的自动化故障分流机制，团队在无需系统停机、无需冻结新功能开发的前提下，成功上线了全新的高性能 Rust API——不仅**使每个请求的 CPU 占用降低了约 70%**，更将**首个 Token 生成时间 (Time to First Token, TTFT) 的中位数缩短了约 20%**。

> This post details how Anthropic migrated its core [Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) from Python to Rust amidst an 1,800x growth in API traffic. Facing moving targets, nondeterministic model replies, and strict user privacy constraints, the team turned the production Messages API itself into a live verifier. By implementing automated verification loops, prompt checkpointing, and agentic error-triaging, they successfully shipped a high-performance Rust API that **uses ~70% less CPU per request** and **cuts median time to first token by ~20%**—all without taking the service offline or freezing feature development.

---

## 2. 为什么选择重构迁移？

> ## Why Migrate?

Messages API 最初于 2023 年使用 Python 构建，诞生之初仅仅是一个轻量级的“请求转发器”。然而到了 2025 年底，情况发生了翻天覆地的变化——每一个涌入的 API 请求在送达模型之前，都需要经历繁重的数据校验、提示词格式转换、分词处理 (Tokenization) 以及安全审核；与此同时，返回给用户的输出数据流还需要被实时拆解分类为普通文本、思维链 (Thinking) 以及工具调用 (Tool Calls) 等不同构件。

> Built originally in Python in 2023, the Messages API started as a simple "request forwarder." By late 2025, however, every API request required validation, prompt conversion, tokenization, and safety screening, alongside sorting output streams into text, thinking, and tool calls. 

随着 API 访问流量在 2024 年至 2026 年间呈现出指数级爆发，Python 语言运行时在对象创建、内存释放以及任务并发切换时的开销，迅速演变为系统整体横向扩展的严重瓶颈。

> Python's runtime overhead during object creation, memory freeing, and task-switching bottlenecked scaling as traffic grew exponentially through 2024–2026.

![从 2024 年 1 月至 2026 年 10 月各月份日均 API 请求量的柱状图。](./images/2299ce96894e.png)
*_图 1: 我们自身平台上每月日均 API 请求量统计 (包含 Anthropic 自身的使用量)。_*

> *_Figure 1: The monthly average of API requests per day on our own platform, including our own use._*

### 渐进式改写还是推倒重来？

> ### Incremental or All at Once?

团队最开始尝试走的是渐进式改良路线——仅用 Rust 重写了模型输出的流式解析器，并由 Python 代码来进行调用。这种做法确实带来了 8% 到 10% 的 CPU 消耗降幅，但却引入了极其糟糕的架构复杂性：在一次响应过程中，模型吐出的每一个 Token 竟然需要在 Python 与 Rust 的语言边界之间来回穿梭跨越整整三次！

> Initial performance gains were attempted incrementally—rewriting just the model output parser in Rust and calling it from Python. This yielded an 8% to 10% CPU reduction, but introduced severe architectural complexity: each token crossed the language boundary three times. 

![请求链路架构对比示意图。在 2026 年 3 月的局部重写方案中，Rust 负责接收与解析 Token……而在 2026 年 9 月的全面重写方案中，Python 仅负责交接请求，模型周围的所有其他流程全部由 Rust 闭环处理。](./images/713f9fc7c165.png)
*_图 2: 在渐进式重写架构下，回复中的每个 Token 都会在 Python 与 Rust 之间反复跨越三次。_*

> *_Figure 2: After the incremental rewrite, each token of a reply crossed between Python and Rust three times._*

到了 2026 年 5 月，随着 Claude 编写的代码已经占到 Anthropic 合并总代码量的 80% 以上，对整个系统进行全量推倒重写终于具备了现实可行性。此时，整个工程的核心挑战已经彻底从“如何编写代码”，转移到了“**如何验证代码逻辑的绝对正确**”。

> By May 2026, with Claude writing over 80% of merged Anthropic code, undertaking a full rewrite became tractable. The core challenge shifted entirely from code generation to **verification**.

---

## 3. 我们如何对迁移过程进行严格验证

> ## How We Verified the Migration

### 通用验证方法探讨

> ### General Approaches

在软件世界中，确定程序实现的“正确性”通常有三种主流途径：基于严格数学规则 (例如使用 Lean 等形式化定理证明助手)、基于示例测试用例 (例如 Bun 的全面测试套件)，或者依赖一个运行中的基准系统作为对照真值源 (Oracle)。然而，由于正在生产环境中运转的 Python 版 Messages API 本身就是一个伴随新功能高频上线而不断变化的“移动靶标”，单纯依靠静态的形式化规则或固定的测试用例集，根本无法满足验证需求。

> Correctness is typically established via rules (e.g., formal proof assistants like Lean), examples/tests (like Bun’s test suite), or an active baseline system acting as an oracle. Because the production Python Messages API was a moving target with active feature rollouts, neither static rules nor static test suites sufficed.

![三类向 Claude 智能体提供反馈信号的正确性来源示意图。第一类是规则，例如用于形式化证明的 Lean；第二类是示例用例，例如 Bun 的测试套件；第三类则是既有基准系统，例如我们原本的 Python 后端服务……](./images/74183e4e2d6f.png)
*_图 3: 软件系统中衡量“正确性”的三种常见来源。_*

> *_Figure 3: Three common sources of “correctness.”_*

### 既有测试套件的局限

> ### Tests

我们对系统原有的约 700 个集成测试用例进行了深度审查，结果发现了两大致命漏洞：
1. **测试用例与 Python 具体实现深度耦合**：直接移植而来的测试往往在断言逻辑上打了折扣、被悄悄弱化 (我们在代码复核过程中累计排查出了 100 多个被削弱的测试断言)；
2. **测试覆盖率存在先天盲区**：API 中各种配置项交织形成的组合爆炸 (比如 20 个布尔型开关就能衍生出超过 100 万种排列组合)，使得穷尽所有场景的测试覆盖在工程上根本无法实现。

> We evaluated our existing suite of ~700 integration tests and found two major vulnerabilities:
> 1. **Tests were coupled to the Python implementation:** Ported tests often featured weakened assertions (we audited over 100 weakened assertions during our review).
> 2. **Tests were incomplete:** Combinatorial configuration options (20 binary options = >1 million combinations) make exhaustive test coverage impossible.

### 捕获与生产环境的一致性

> ### Detecting Parity with Production

为了在严守客户数据隐私红线、避免重复向模型计费的前提下，精准实现对生产流量的镜像影子比对 (Shadowing)，我们制定了如下策略：
* 我们让大模型仅**推理生成一次**，然后将完全相同的模型输出分别**重放**给 Python 和 Rust 两个后端；
* 我们在请求的输入与输出链路上按流水线步骤逐步细致比对，而不是生硬地直接对比最终的原始文本。

> To accurately shadow production traffic without violating customer privacy or double-billing limits:
> * We ran the model **once** and **replayed** the identical model output to both Python and Rust backends.
> * We compared input and output stages step-by-step rather than comparing raw text.

![请求链路流程示意图。输入链路负责接受或拒绝请求、解析设置并组装提示词……](./images/fbbb7feb0bcc.png)
*_图 5: Messages API 的输入与输出处理链路。实心圆点代表我们在 Python 与 Rust 比对过程中发现的具体差异点；空心圆点则代表团队必须全力规避的系统性风险。_*

> *_Figure 5: The Messages API’s input and output paths. Filled dots are examples of differences we found between Python and Rust. The hollow dot is a risk we had to prevent._*

起初，两套系统的数据完全一致率非常低 (2026 年 4 月初仅为约 24%)，这主要是由微小的格式细节差异引起的 (例如 JSON 序列化中 Emoji 表情符号的转义规则差异)。但随着自动化缺陷修复闭环的快速运转，一致率呈现稳步攀升态势，最终达到了 99.6%。

> Matching rates started low (~24% in April) due to minor formatting discrepancies (e.g., JSON emoji escape sequences), but climbed steadily to 99.6% as automated bug-fixing loops cleared mismatches.

![从 4 月下旬到 8 月输入匹配比例的折线图。起初为 24%，在 5 月初降至 6.5%，随后随着修复补丁的推行迅速飙升……](https://assets.claude.com/7de2a8325622d82fedbce7ef4ff369b2e27c3042.png?w=2560&q=70&fm=webp&fit=max)
*_图 6: 在我们比对的请求样本中，Rust 的输入处理结果与 Python 保持完全吻合的比例走势。_*

> *_Figure 6: How often Rust’s input matched Python’s on the requests we compared._*

为了全力捍卫用户数据安全，我们在排查日志时绝不直接窥探用户的具体文本内容，而是仅记录差异项的“**形态结构** (Shape) ”与元数据特征：
* **检查点机制 (Checkpointing)**：在处理流水线的各个阶段埋设检查点，精准定位代码行为最初产生分歧的具体步骤；
* **数字指纹标记 (Fingerprinting)**：将具体的差异字节偏移位置、提示词分段索引以及长度增量等特征，映射并绑定到背后特定的代码缺陷上。

> To protect user data, we recorded only the **shape** and structural metadata of differences rather than reading user text:
> * **Checkpointing:** Tracing where code divergence first occurred across pipeline steps.
> * **Fingerprinting:** Associating specific mismatch positions, prompt segment indices, and length deltas with distinct underlying bugs.

```plaintext
step:        build prompt     ← where in the code
piece:       2                ← where in the prompt
first diff:  byte 17          ← fingerprint
python:      190 bytes        ← fingerprint
rust:        190 bytes        ← fingerprint
```

---

## 4. 多层嵌套的验证闭环

> ## Verification Loops

为了高效消化和处理成千上万条差异对比日志，我们设计了一套多层嵌套的递进式验证闭环架构：

> To efficiently process thousands of mismatch logs, we designed a nested multi-tier verification loop architecture:

![三层嵌套闭环结构图。内层闭环验证单次修改是否消除了差异；外层闭环验证线上生产环境中的差异是否已彻底消失；记忆闭环则探究此类问题为何频繁发生……](./images/c410940618bc.png)
*_图 10: 验证闭环架构。工程师或智能体提交的代码修改首先在沙箱中受检，随后在镜像生产流量中验证，最后人类工程师的纠偏指令会被沉淀为规范准则。_*

> *_Figure 10: Verification loops. An edit is checked in a sandbox, and then on shadowed live traffic. People’s corrections become rules._*

### 1. 内层闭环 (沙箱与本地快速验证)

> ### 1. Inner Loop (Sandbox & Local Verification)

AI 智能体运行在同时加载了 Python 和 Rust 两套代码库的安全云端沙箱中。借助耗时不到一秒的高速本地输入/输出检查工具 (该过程完全无需调用昂贵耗时的大模型推理)，智能体能够迅速检验假设、复现缺陷、编写修复 Rust 代码，并自动生成针对性的防回归测试用例。

> Agents operate within secure cloud sandboxes equipped with both codebases. Using fast local input/output checks that run in under a second (without hitting live models), agents test hypotheses, recreate bugs, modify Rust code, and generate regression tests.

![高亮突出内层闭环的流程图。智能体根据数字指纹推测出错原因，并构造能够触发该缺陷的请求或回复……](./images/3bd29e883161.png)
*_图 11: 内层验证闭环流程图。_*

> *_Figure 11: Inner loop._*

### 2. 外层闭环 (生产流量影子镜像验证)

> ### 2. Outer Loop (Production Shadowing)

经过人工或系统审核批准的 Pull Request (PR) 会被合并部署至预发与生产环境。随后，来自真实世界的镜像影子流量会为系统源源不断注入校验数据，以遥测指标明确核实此前记录的特征指纹是否已在线上生产环境中彻底销声匿迹。

> Approved pull requests merge into preproduction staging and live environments. Shadowed traffic feeds real-world validation data back into the system to confirm whether a fingerprint has completely disappeared from production telemetry.

![高亮突出外层闭环的流程图。工程师对 PR 进行审查确认，代码合并后依次发布至测试环境与生产环境……](./images/21bf77f8b146.png)
*_图 13: 外层验证闭环流程图。_*

> *_Figure 13: Outer loop._*

### 3. 记忆闭环 (组织经验的规则化沉淀)

> ### 3. Memory Loop (Organizational Learning)

人类工程师的反馈意见、PR 评审批注以及对方案的驳回原因，都会被自动归纳沉淀为持久化的记忆结构 (例如项目根目录下的 `CLAUDE.md` 行为准则与静态代码检查规范 Lint)，有效杜绝智能体在未来的工作中重蹈覆辙，并将系统性知识在多智能体团队中规模化传递。

> Human feedback, PR review comments, and engineering rejections are codified into persistent memory structures (such as `CLAUDE.md` guidelines and permanent unit lints), preventing agents from repeating past mistakes and scaling systemic knowledge across the multi-agent team.

![高亮突出记忆闭环的流程图。重复出现的失误会触发工程师介入纠正……随后演化为所有新接入智能体必须优先阅读的准则……](./images/d46fd3425949.png)
*_图 14: 记忆闭环流程图。_*

> *_Figure 14: Memory loop._*

---

## 5. 未来展望与工程经验沉淀

> ## Looking Ahead & Lessons Learned

Claude 从根本上颠覆了大规模代码迁移重构的实施范式——它将整个工程的核心约束，从过去的“*编写生成代码*”彻底转移为了“*验证逻辑的正确性*”。

> Claude has fundamentally transformed how large-scale code migrations are executed—shifting the primary constraint from *generating code* to *verifying correctness*. 

![从 Python 迁移至 Rust 的三张核心性能对比图表。单请求 CPU 占用下降了约 70%，内存占用下降超过 80%……](./images/3f08dddf531c.png)
*_图 15: 随着线上流量逐步从 Python (灰色) 切换至 Rust (蓝色)，单请求消耗的 CPU、内存以及首字生成时间 (TTFT) 中位数的明显改善。_*

> *_Figure 15: CPU and memory used per request, and median time to first token, as requests moved from Python (gray) to Rust (blue)._*

### 核心启示

> ### Key Takeaways

1. **验证机制已成为全新的核心瓶颈**：只要搭建了坚固可靠的验证闭环，软件工程中的雄心壮志便能以极高的安全性加速落地；
2. **精心设计多维度的校验信号**：当传统的单元/集成测试套件捉襟见肘时，不妨把真正在跑的生产系统打造成结构化的对照源；
3. **构建多层嵌套的验证网络**：将秒级响应的本地沙箱、基于生产镜像的影子流量与持久化记忆规则紧密串联，全方位保障智能体作业的安全性；
4. **保持闭环极简且高度可扩展**：将宝贵的人工精力完全收敛聚焦于“定义何谓正确”和进行高维技术决策，把海量的具体执行细节完全放心交给自主智能体。

> 1. **Verification is the new bottleneck:** Ambition in software engineering is now safely scalable as long as reliable verification loops are present.
> 2. **Carefully design verification signals:** When standard test suites are insufficient, transform live production infrastructure into a structured oracle.
> 3. **Build multi-tier loops:** Combine rapid local sandboxes with production shadowing and persistent memory structures to automate agent workflows safely.
> 4. **Keep loops simple and scalable:** Focus human oversight exclusively on defining "correctness" and handling high-level judgment calls, leaving execution entirely up to autonomous agents.

![2026 年 4 月 6 日至 9 月 7 日期间，每两周合并到代码库的修改量柱状图。合并次数从最初的不足 100 次飙升至 6 月下旬的近 1000 次……](./images/147e26370503.png)
*_图 16: 从 2026 年 4 月开始，直到 9 月全量公网流量完全切换至 Rust 期间，API 的 Rust 代码库每双周合并的修改提交量统计。_*

> *_Figure 16: Changes merged to our API's Rust code in each two-week period, from April until public traffic moved to Rust in September 2026._*

---

## 6. 作者与鸣谢

> ## Authors & Acknowledgements

* **文章作者**：Lance Martin, Jake Eaton, Arvin Aminpour, Emma Webb, Bharat Mediratta 与 Ravi Trivedi
* **编辑指导**：Caitlin Love

> * **Written by:** Lance Martin, Jake Eaton, Arvin Aminpour, Emma Webb, Bharat Mediratta, and Ravi Trivedi  
> * **Editorial Guidance:** Caitlin Love  

欲了解更多系统技术细节，欢迎查阅官方 [Messages API 开发文档](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)。

> Refer to the official [Messages API Documentation](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) for further details.
