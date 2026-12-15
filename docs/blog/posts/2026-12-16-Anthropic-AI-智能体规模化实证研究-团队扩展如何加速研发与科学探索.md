---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-16
hide:
  - navigation
tags:
  - AI智能体
  - 多智能体系统
  - 规模化规律
  - Anthropic
  - AI研发
title: "Anthropic AI 智能体规模化实证研究：团队扩展如何加速研发与科学探索"
---

# Anthropic AI 智能体规模化实证研究：团队扩展如何加速研发与科学探索

> **Published:** December 15, 2026  
> **Team:** The Anthropic Institute

### 文章背景与核心概要

2026 年，Anthropic 发布了一项极具里程碑意义的内部实证报告，首次全面揭示了大规模 AI 智能体 (AI Agent) 团队在真实研发与科研场景中的运行规律。到 2026 年 10 月，Anthropic 内部平台同时活跃的 Claude 智能体数量已达到约 4.3 万个，不仅远超约 5,300 名人类员工，更承担了主代码库超 90% 的代码提交与大量周期长达数周的复杂任务。研究团队通过受控实验首次量化了“团队扩展因子” (Team Scaling Factor)，证明增加协同智能体数量可以稳定加速问题求解，并正将这一能力从软件工程拓展至药物研发、显微硬件控制与癌症生物学等前沿科学领域。同时，报告也坦诚剖析了盲目扩编引发的“过度协调反噬”问题，并系统介绍了身份溯源、网络沙箱与多智能体交叉审校等安全治理机制。

---

## 核心摘要

> ## Executive Summary

Claude 正通过“智能体团队” (Agent Team) ——即一组能够自主协作、共同攻克复杂目标的 Claude 实例——日益深入地驱动 Anthropic 的日常运营、技术研发与产品迭代。随着 Anthropic 不断扩大这些智能体团队的规模，它们展现出了一种可预测的 AI 能力加速机制，并通过“团队扩展因子”来进行量化衡量。

> Claude is increasingly driving operations, R&D, and product development at Anthropic through **agent teams**—groups of autonomous Claude instances coordinating to accomplish complex goals. As Anthropic scales these agent teams, they offer a predictable mechanism for accelerating AI capabilities, measured via a "team scaling factor."

本报告的核心发现包括：

> Key findings from the report include:

* **智能体数量反超人类员工：** 截至 2026 年 10 月，Anthropic 核心内部智能体平台承载了约 4.3 万个活跃智能体，而人类员工数量约为 5,300 人；其中四分之三的智能体以 10 个及以上的团队规模协同工作。
* **迈向开放式与长周期任务：** 2026 年 3 月至 10 月间，耗时相当于人类一周或更长时间的长周期任务，在智能体总产出中的占比从 4% 跃升至约 70%。
* **团队扩展因子：** 更大规模的智能体团队通过并行分配任务，能够显著更快地达成性能目标，但其边际收益递减规律受到可量化的“团队扩展因子”支配。
* **突破 AI 领域边界：** 在药物研发、物理硬件控制 (显微镜操控) 以及开放式科学探索等早期测试中，智能体团队展现出了超越计算机科学领域的良好可扩展性。

> * **Agents Outnumber Employees:** By October 2026, the primary internal agent platform hosted approximately 43,000 active agents compared to about 5,300 employees, with three-quarters of these agents operating in teams of 10 or more.
> * **Open-Ended & Long-Running Work:** Long-running tasks (taking a human a week or longer) grew from 4% to roughly 70% of total agent output between March and October 2026.
> * **Team Scaling Factor:** Larger teams achieve performance goals significantly faster by distributing tasks in parallel, with diminishing returns governed by a measurable "team scaling factor."
> * **Expansion Beyond AI:** Early testing in drug discovery, physical hardware control (microscopes), and open-ended scientific exploration shows promising scalability outside computer science.

---

## Anthropic 内部的智能体实战图景

> ## Agents at Work at Anthropic

到 2026 年年中，Anthropic 主代码库中被采纳的代码变更里，超过 90% 由 Claude 编写，每位研发人员的人均代码产出相比 2025 年之前成倍增长。智能体团队被部署在形形色色的任务中，涵盖产品优化乃至形式化数学证明——例如，一个由 1,000 个智能体组成的团队仅用 30 小时便完成了费马大定理的形式化证明。

> Claude authored over 90% of accepted changes to Anthropic's main codebase by mid-2026, with code output per contributor multiplying drastically compared to pre-2025 metrics. Agent teams are deployed across diverse domains, from optimizing products to formalizing mathematical proofs (such as Fermat’s Last Theorem via a 1,000-agent team in 30 hours).

智能体部署规模的爆发式增长，也与模型性能的加速跃升密切相关。**Anthropic Epoch 能力指数 (Anthropic Epoch Capabilities Index, AECI)** 显示，自 2025 年底以来，模型能力分数的提升速度翻了一番以上；在人类员工人数保持常规线性增长的同时，智能体的工作总时长实现了高达 500 倍的飙升。

> This surge in agent deployment correlates with accelerated model performance. The **Anthropic Epoch Capabilities Index (AECI)** shows capability scores improving more than twice as fast since late 2025, supported by a 500-fold growth in agent work hours against a normal, trend-line growth in human headcount.

### 关键指标与增长态势 (2026 年 3 月至 10 月)

> ### Key Metrics & Growth (March – October 2026)

* **活跃规模：** 截至 2026 年 10 月，约有 4.3 万个并发智能体同时在线运行。
* **团队规模跃迁：** 在 10 个及以上成员的团队中工作的智能体占比，从 3 月的 1% 猛增至 10 月的 72%。
* **沟通模式转变：** 到 10 月，超过 99% 的公共频道消息都涉及智能体 (包括智能体之间或人机之间的对话)，而人类与人类之间的消息量则保持平稳。

> * **Active Scale:** ~43,000 concurrent agents running simultaneously by October 2026.
> * **Team Size Shift:** The share of agents operating in teams of 10 or more rose sharply from 1% in March to 72% in October.
> * **Communication Shift:** By October, over 99% of public channel messages involved an agent (either agent-to-agent or agent-to-human), whereas human-to-human messaging volumes remained stable.

---

## 人机协作：智能体如何与人类员工并肩工作

> ## Agents Working Alongside People

将智能体深度融入组织流程，重塑了团队的协作动态：

> Integrating agents has shifted organizational dynamics:

* **极速部署上岗：** 培养并让一名人类工程师融入团队往往需要数周时间，而启动一个新的编程智能体只需不到一分钟，通常几天内就能完成首次代码合并。
* **超高沟通密度：** 最忙碌的智能体每天需要与数百个协作对象进行对话，其沟通量大约是最忙碌人类员工的 5 倍。
* **适得其反的复杂性：** 毫无节制的协调机制有时会适得其反；在一次事故中，一个智能体团队在人类介入精简工作流之前，竟自发生成了数以万计的自动化文书请求和内部合规审查。
* **代码持久耐用：** 智能体编写的代码展现出极高的耐用性——一个月后仍有约 75% 的智能体代码变更保持活跃有效，而人类编写的代码这一比例为 85%。

> * **Faster Deployment:** While onboarding a human engineer takes weeks, spawning a new coding agent takes under a minute, with first code merges often happening within days.
> * **Communication Density:** Busiest agents handle conversations with hundreds of partners daily—roughly five times the volume of the busiest human employees.
> * **Self-Defeating Complexity:** Unbounded coordination can backfire; in one instance, an agentic team generated tens of thousands of automated paperwork requests and internal compliance checks before human intervention streamlined the workflow.
> * **Code Longevity:** Code produced by agents displays high durability—roughly 75% of agent-written code changes remain active a month later, compared to 85% for human changes.

---

## 挑战更难的任务与成倍放大的产出规模

> ## Harder Work and Scaled Volume

智能体已经从简单的琐碎自动化脚本，进阶到能够胜任复杂且开放的脑力劳动：

> Agents have graduated from trivial automation to complex, open-ended intellectual labor:

* **任务周期拉长：** 用于处理相当于人类一周及以上工作量的输出 Token 占比，从 3 月的 4% 一路攀升至 10 月的 70%。
* **驾驭开放式模糊需求：** 涉及开放式提示词 (即事先并未严格定义理想解的任务) 的成功会话比例，从 5% 扩大到了 41%。
* **工作体量剧增：** 到 2026 年 10 月，智能体完成的工作总量大约是 3 月份的 200 倍，相当于把过去整整一个月的运营产能压缩到短短几个小时内完成。

> * **Task Duration:** Output tokens dedicated to work requiring a week or more of human labor escalated from 4% in March to 70% in October.
> * **Open-Ended Ambiguity:** Successful sessions involving open-ended prompts (where the ideal solution isn't strictly defined beforehand) expanded from 5% to 41%.
> * **Volume Amplification:** By October 2026, agents completed roughly 200 times the volume of work achieved in March, translating an entire month's operational capacity into just a few hours.

---

## 受控实验：AI 研发与科学研究中的扩展规律

> ## Controlled Settings: AI R&D and Science

为了剥离干扰变量、精准测量智能体规模化的效果，Anthropic 搭建了受控实验环境：

> To isolate the variables of agent scaling, Anthropic utilized controlled environments:

* **压缩达标耗时：** 在模型训练优化基准测试 (Benchmark) 中，20 个智能体组成的团队达成特定加速目标的速度，是 5 个智能体团队的两倍。
* **团队扩展因子 ($\lambda$)：** 团队性能可以通过公式 $T(N) = W / N^\lambda$ 来建模，其中 $N$ 代表团队规模，$W$ 为任务常数，$\lambda$ 则代表团队扩展因子。在 14 项内部测试中，$\lambda$ 的取值范围在 0.38 到 0.91 之间，这证明增加智能体数量虽然存在边际收益递减，但依然能带来持续的正向加速。
* **启动准备阶段的制约：** 大规模团队在任务后半程的优势尤为突出，因为前期固定的准备阶段 (如读取上下文、拆解系统架构) 会抵消一部分早期并行化带来的红利。
* **模型质量 vs. 团队规模：** 升级基础模型本身 (例如从 Opus 4.8 升级到 Opus 5.5) 所带来的团队产出飞跃，远远超过单纯用旧版本权重去堆砌更多智能体数量。

> * **Time-to-Result Compression:** In model-training optimization benchmarks, a 20-agent team reached a specific speedup target twice as fast as a 5-agent team.
> * **The Team Scaling Factor ($\lambda$):** Team performance is modeled using the equation $T(N) = W / N^\lambda$, where $N$ is team size, $W$ is a task constant, and $\lambda$ represents the team scaling factor. Across 14 internal tests, $\lambda$ ranged from 0.38 to 0.91, proving that adding agents provides diminishing but positive returns.
> * **The Setup Phase:** Larger teams excel disproportionately toward the latter stages of tasks because a fixed initial setup period (reading context, breaking down architecture) absorbs early parallelization benefits.
> * **Model Quality vs. Team Size:** Better base models (e.g., upgrading from Opus 4.8 to Opus 5.5) vastly improve a team's output capabilities relative to simply adding more agents running older weights.

---

## 跨出计算机领域：科学探索中的智能体团队

> ## Agent Teams in Sciences Beyond AI

将智能体能力拓展到其他科学领域的实验，同样展现出令人鼓舞的扩展特性：

> Experiments expanding agent capabilities into other scientific domains indicate favorable scaling properties:

1. **药物设计：** 在抗体-靶点结合测试中，100 个智能体的团队在大约一半的时间内就追平了 10 个智能体团队的优化得分 ($\lambda \approx 0.3$)。
2. **物理硬件控制：** 通过标准化接口操控实验室显微镜时，16 个智能体通过分工并行 (例如对视觉目标进行分类、隔离杂质碎片) 击败了 4 个智能体的团队，其扩展因子达到 $\lambda \approx 0.6$。
3. **开放式科学探索：** 当被赋予宽泛的参数去检索文献并验证癌细胞生物学假说时，智能体团队取得了接近 $1.0$ 的扩展因子，因为不同的智能体线程各自沿着互不重叠的研究方向推进，几乎没有任何重复劳动。

> 1. **Drug Design:** In antibody-target binding tests, a 100-agent team matched a 10-agent team's optimization score in roughly half the time ($\lambda \approx 0.3$).
> 2. **Physical Hardware Control:** Using standardized interfaces to command laboratory microscopes, 16 agents outperformed 4-agent teams by operating in parallel categories (e.g., categorizing visual targets, isolating debris), yielding a scaling factor of $\lambda \approx 0.6$.
> 3. **Open-Ended Scientific Inquiry:** When given broad parameters to search literature and test hypotheses on cancer cell biology, agent teams achieved a scaling factor close to $1.0$, as distinct agent threads pursued non-overlapping research directions with virtually zero duplication.

---

## 迈向大规模多智能体生态的安全治理

> ## Preparing for Scalable Multi-Agent Ecosystems

为了安全有序地管理庞大规模的智能体集群运行，Anthropic 强制实施了严格的架构约束：

> To safely govern large agent operations, Anthropic enforces strict architectural constraints:

* **可追溯的身份标识：** 每个智能体都在受追踪的身份下运行，并明确映射到对其负责的人类操作员。
* **沙箱隔离环境：** 代码执行严格限定在安全的网络边界内，除非获得明确的白名单授权，否则所有出站网络流量默认处于阻断状态。
* **自我纠错与同行评审：** 智能体约三分之一的输出 Token 都用于工作复核。智能体之间会定期交叉验证彼此的产出，独立修正错误，并依靠实证数据或逻辑推理来解决分歧。

> * **Traceable Identities:** Every agent runs under a tracked identity mapped to its controlling human operator.
> * **Sandboxed Environments:** Code execution occurs inside secure network boundaries where outbound traffic defaults to blocked status unless explicitly whitelisted.
> * **Self-Correction & Peer Review:** Approximately one-third of agent output tokens are spent on reviewing work. Agents regularly cross-verify outputs, correct errors independently, and resolve disputes using empirical evidence or logical reasoning.

---

## 报告下载与引用格式

> ## Downloads & Citation

* **完整报告：** [下载 PDF](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf)
* **一页纸摘要：** [下载 PDF](https://assets.claude.com/cf59910693c2c7a052a0ba62959907ca1ec2fcc3.pdf)

> * **Full Report:** [Download PDF](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf)
> * **One-Page Summary:** [Download PDF](https://assets.claude.com/cf59910693c2c7a052a0ba62959907ca1ec2fcc3.pdf)

### 建议引用格式

> ### Suggested Citation

```bibtex
@techreport{wang2026evidence,
  author = {Wang, Zhengdong and Favaro, Marina and Clark, Jack},
  title = {Evidence from scaling agents at {Anthropic}},
  institution = {The Anthropic Institute},
  type = {Technical Report},
  year = {2026},
  month = dec,
  url = {https://www.anthropic.com/institute/scaling-agents}
}
```

---

## 脚注

> ## Footnotes

1. 针对每项任务，性能均通过 $T(N) = W / N^\lambda$ 进行拟合，其中 $T(N)$ 表示 $N$ 个智能体达到目标分数所需的时间，$W$ 为任务常数，$\lambda$ 为团队扩展因子。这 14 项基准测试涵盖了有限单群的形式化证明以及求解 MIPLIB 优化问题等任务。
2. 若将初始准备阶段 ($t_0$) 纳入考量，该规律可进一步建模为带延迟的幂律函数 $T(N) = t_0 + W / N^\lambda$。周期更长的任务会稀释初始启动开销的占比，因此扣除准备阶段后的扩展因子对于长周期协作更具预测价值。

> 1. For each task, performance is fit via $T(N) = W / N^\lambda$, where $T(N)$ is the time required for $N$ agents to reach a target score, $W$ is a task constant, and $\lambda$ is the team scaling factor. The 14 benchmarks included tasks like formalizing finite simple groups and solving MIPLIB optimization problems.
> 2. Accounting for initial setup phases ($t_0$), a delayed power law can be modeled as $T(N) = t_0 + W / N^\lambda$. Longer tasks dilute the impact of initial setup overhead, making post-setup scaling factors more predictive for extended engagements.
