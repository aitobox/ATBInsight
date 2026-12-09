---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-10
hide:
  - navigation
tags:
  - 代码审查
  - Claude Code
  - 工程实践
  - 风险分类器
  - 自动化审批
title: "PR 数量每 45 天翻一倍：Anthropic 如何让代码审查跟上脚步"
---

# PR 数量每 45 天翻一倍：Anthropic 如何让代码审查跟上脚步

> # Our PRs doubled every 45 days. Here's how code review kept up.

**作者：** Mohamed Hegazy  
**发布日期：** 2026 年 12 月 8 日  
**阅读时长：** 13 分钟  
**原分类：** Engineering  

> **Author:** Mohamed Hegazy  
> **Published:** Dec 08, 2026  
> **Reading Time:** 13 minutes  
> **Category:** Engineering  

### 文章背景与核心概要

随着 AI 编程工具大幅提升了软件开发速度，工程团队正面临一个全新的瓶颈：代码审查。在 2026 年 6 月至 11 月期间，Anthropic 旗下 Web、桌面端、移动端和命令行界面 (CLI) 代码库的合并变更量呈指数级攀升，拉取请求 (Pull Request, PR) 数量大约每 45 天就翻一倍。面对仅靠人工把关或单纯引入 AI 审查仍无法消除的审批积压，Anthropic 打造了一套以实际线上结果驱动的代码审查流水线，结合确定性的 Claude Approvals 策略系统、风险分类器、每日质量外循环以及自动化合并助手 PR Steward，精准识别哪些变更可以零人工介入直接上线、哪些必须由多人严格审查。最终，Anthropic 在将首次推送至生产环境的中位耗时从 21 小时缩短至 8 小时的同时，还让每千次合并的回滚率从 4.9 降至 1.6，证明了研发效率与系统稳定性完全可以兼得。

---

## 核心摘要

> ## Executive Summary

随着 AI 编程工具持续加速软件开发进程，工程团队普遍遭遇了一个巨大的瓶颈：代码审查。在 2026 年 6 月至 11 月期间，Anthropic 横跨 Web、桌面端、移动端及 CLI 各大代码库的合并变更量呈现出指数级增长，PR 数量大约每 45 天就会翻一番。

> As AI coding tools accelerate software development, engineering teams face a massive bottleneck: code review. Between June and November 2026, the volume of merged changes across Anthropic's web, desktop, mobile, and CLI repositories grew exponentially, with pull requests doubling roughly every 45 days. 

本文详细拆解了 Anthropic 如何在不牺牲系统可靠性与代码质量的前提下，成功扩展其代码审查流水线以应对如此庞大的体量。核心举措包括：

*   **Claude Approvals：** 一套确定性的细粒度策略系统，依据风险分类器而非粗放的“一刀切”规则来自动化完成 PR 审批。
*   **结果驱动的评测体系：** 抛弃主观的代码审查评论，转而基于真实线上故障、代码回滚 (Revert) 和公开 Issue 等实际结果来调优 AI 审查器。
*   **外循环机制 (The Outer Loop)：** 通过每日反馈闭环持续追踪系统运行结果与服务可靠性，动态迭代并优化风险分类器。
*   **PR Steward：** 一款自动化助手，负责处理合并冲突、修复失败测试以及协调跨分支的合并事务。
*   **实证导向的开发者体验：** 将代码从首次推送至生产环境的中位耗时从 21 小时大幅压缩至 8 小时，同时显著降低了代码回滚率。

> This post details how Anthropic scaled its code review pipeline to handle this volume without compromising reliability or quality. Key strategies included:
> *   **Claude Approvals:** A deterministic, fine-grained policy system that automates PR approvals based on risk classifiers rather than blanket rules.
> *   **Outcome-Driven Evaluations:** Tuning AI reviewers against real-world incidents, reverts, and public issues instead of subjective code review comments.
> *   **The Outer Loop:** A daily feedback loop tracking system outcomes and service reliability to continuously refine risk classifiers.
> *   **PR Steward:** An automated assistant handling merge conflicts, failing tests, and coordination across branches.
> *   **Empirical Developer Experience:** Reducing the median time from first push to production from 21 hours down to 8 hours while significantly reducing revert rates.

---

## 今年早些时候，我们遇到了一个棘手难题

> ## Earlier this year, we had a problem

当时我们提交 PR 的速度远远超过了团队消化审批的速度，大量代码变更积压在队列中。

> We were opening PRs faster than we could clear them. Changes were piling up.

**图 A：** 2026 年 6 月 1 日至 11 月 15 日期间每周的合并变更数量。在短短 23 周内，Web、桌面端、移动端及 CLI 代码库的每周合并变更量增长了 12 倍以上。

> **FIG A:** Merged changes per week, June 1 to November 15, 2026. Merged changes grew more than 12x in 23 weeks across web, desktop, mobile, and CLI repositories.

为了应对这一挑战，大家逐渐摸索出了两种截然不同的应对模式：

* **部分团队开始互相“闭眼盖章”放行变更。** 我们在 Slack 上甚至出现了专门的“盖章频道”，工程师们把自己的 PR 链接丢进去，彼此快速点击通过以解除阻塞。
* **另一些团队则死守严格审查的底线。** 结果就是积压了长达数周的待审 PR，这种做法同样难以为继。

> We saw people develop one of two patterns to address this challenge:
> * **Some teams started stamping changes for each other.** We had stamp channels on Slack, where people would post their PRs and unblock each other.
> * **Other teams held the line on review**. They had weeks of backlog, and it wasn't sustainable.

这绝非 Anthropic 独有的困扰。我们的许多客户即使已经部署了 AI 代码审查工具，也同样撞上了这堵墙。

> This is not a problem unique to Anthropic. Our customers have been running into it, even with AI code review in place.

一项 [针对 655 家企业的哈佛研究](https://fion.ac/jellyfish.pdf) 发现，引入编程智能体 (Coding Agents) 确实让 PR 数量大幅增长，但从提交到获得批准的平均耗时反而拉长了——而这些受访企业中，已有 79% 采用了 AI 代码审查工具。

> A [Harvard study of 655 firms](https://fion.ac/jellyfish.pdf) found that coding agents raised the number of pull requests while the time from submission to approval went up. And 79% of those firms had already adopted AI code review tools.

以我的经验来看，仅仅在流程中加一个 AI 审查员是远远不够的。只要每一次变更最终仍需人类点头批准，人的精力上限就会一直是整个流程的瓶颈。当时 Claude Code 和 Claude 系列应用的 PR 数量大约每 45 天翻一倍。照这样的增速，任何依赖人工逐一过目的方案都注定跟不上节奏。

> In my experience, adding an AI reviewer alone is not enough. If a person still has to approve every change, people are still the limit. PRs for Claude Code and the Claude apps were doubling roughly every 45 days. At that rate, any approach that relies on humans looking at everything will not keep up.

今年 10 月，我们分享了 [Claude Code 团队如何做代码审查](/blog/solving-code-review-at-anthropic/) 的经验。而本文将续写下一个篇章：我们如何判断哪些变更才真正需要人工介入，哪些探索行之有效，又有哪些尝试走了弯路。

> In October, we shared [how the Claude Code team does code review](/blog/solving-code-review-at-anthropic/). This is the next chapter: how we decide which changes need a human, what worked, and what did not.

---

## 让 PR 审批变得可精细调控

> ## Making PR approval tunable

我们要解决的第一件事，就是让 PR 审批策略能够自动且灵活地受控。靠人工去盯每一处改动既不现实，但如果彻底取消人工监督，又会给系统可靠性、产品质量、用户体验和运行性能带来巨大隐患。

> The first thing we wanted was a way to control the PR approval policy automatically. Having humans look at every change was not sustainable, but eliminating human oversight entirely posed risks to reliability, product quality, user satisfaction, and performance.

此前，我们已经搭建了一堆 GitHub 工作流和自动化机器人，各自负责检查 PR 的不同维度。然而，这些脚本和机器人之间错综复杂的交互逻辑，不仅让一线工程师很难搞清楚当前 PR 的真实状态，也让核心的开发者体验 (Developer Experience, DevEx) 团队难以定位到底哪里出了问题。

> We had previously built a collection of GitHub workflows and bots, each looking at a different aspect of the PR. However, their interactions made it difficult for engineers to track status and for central DevEx teams to identify areas needing attention.

于是，我们最终打造出了如今已进入公测阶段的 [Claude Approvals](https://claude.com/product/claude-ship)。它是一套确定性系统，能够对每一项代码变更执行预设的一系列检查，并明确界定究竟应该由谁来审批。

> What we ended up creating became [Claude Approvals](https://claude.com/product/claude-ship) (now in beta). It is a deterministic system that runs a set of checks on every change and defines who should approve it. 

我们不再粗暴地把某些文件一概划为“敏感文件”，而是构建了多种分类器来精准识别具体的变更类型，并在此基础上套用细粒度的审批策略。同时，我们还简化了重新审批的流程：Claude Approvals 能够判断一次后续修改是否实质性地改变了 PR 的意图或影响范围；只要增量迭代仍在原有范围内，就无需打扰工程师反复重新点击审批。

> Instead of treating files as broadly "sensitive," we built classifiers to detect specific types of changes and applied granular approval policies on top. We also streamlined the reapproval process: Claude Approvals detects whether the intent or shape of a PR has changed enough to warrant a fresh review, freeing engineers from repeatedly approving incremental iterations that stay within scope.

---

## 从实际结果出发，识别真正安全的变更

> ## Identifying safe changes by looking at outcomes

为了识别哪些代码变更是安全的，我们最开始尝试去分析历史代码审查评论。但事实证明这条路走不通，因为人工评论往往带有很强的主观性，标准前后不一，很难用于系统化的量化评估。

> To identify safe changes, we initially looked at code review comments. That did not turn out to be useful because comments are subjective, inconsistent, and hard to evaluate systematically.

于是，我们掉转方向，把目光聚焦到拥有“单一事实来源”的客观结果上：

* **线上故障 (Incidents)：** 每一场影响用户的生产事故，都会被精确回溯到引发问题的那次代码变更。
* **公开 Issue：** 在 GitHub 上热度飙升或收到大量用户反馈表情的缺陷报告。
* **代码回滚：** 全部的回滚记录，无一遗漏。
* **前向修复 (Fix-forwards)：** 专门用于修补我们之前引入的回归缺陷的代码变更。
* **应用专属信号：** 以 Claude Code CLI 为例，每一次被特定变更阻塞的金丝雀发布 (Canary) 晋级失败记录。

> Instead, we looked at outcomes with a single source of truth:
> * **Incidents:** Every incident that impacted users, tracked down to the changes that caused it.
> * **Public issues:** Trending GitHub issues or those receiving multiple user reactions.
> * **Reverts:** All of them.
> * **Fix-forwards:** Changes that fixed regressions we had introduced.
> * **App-specific signals:** For the Claude Code CLI, every failed canary promotion blocked by specific changes.

借助这套真实结果数据集，我们构建了专门的评测集 (Evals)，用来检验整个审查流水线是否真正拦截住了该抓的问题。

> Using this dataset, we built evals to test whether our pipeline caught the right issues.

---

## 让代码审查的“绿灯”真正有分量

> ## Getting code review to where green means something

手里有了评测集之后，我们开始对 [Code Review](https://claude.com/product/code-review) 进行针对性优化，目标是让 PR 上的“绿灯”真正意味着代码大概率没有 Bug。到今年 9 月，Code Review 已经在评测集中成功捕获了接近 80% 的真实线上故障。

> With our eval set in hand, we optimized [Code Review](https://claude.com/product/code-review) so that a green signal on a PR indicated a high probability of being bug-free. By September, Code Review was catching close to 80% of real incidents in our eval.

与此同时，我们还将重心放在减少审查来回轮次和缩短代码合入时间上。

> We also focused on reducing the number of review rounds and time to land.

**图 B：** 2026 年 7 月 6 日至 11 月 8 日期间，按周统计的每个已合并 PR 审查轮次的第 95 百分位数，以及从发起 PR 到合并的中位小时数。

> **FIG B:** 95th percentile of review rounds per merged PR, and median hours from opening a PR to merging it, by week (July 6 to November 8, 2026).

我们持续打磨团队的编码规范，帮助 Claude 从一开始就尽量把代码写对；同时优化审查器策略，让它输出更少、但更具可操作性的修改建议。如今，Code Review 默认会跳过草稿状态的 PR，更关注共性模式而非对每一处同类问题逐个唠叨，自动忽略无关紧要的代码风格微瑕，也不会在后续轮次中把已经关闭的旧问题重新翻出来。

> We refined coding standards to help Claude get it right the first time and optimized the reviewer to give fewer, more actionable comments. Code Review skips drafts by default, focuses on patterns rather than every single instance, ignores minor style nits, and avoids reopening closed findings in later rounds.

---

## 判断哪些变更需要人工审查

> ## Deciding what needs human review

**图 C：** 2026 年 6 月 29 日至 11 月 8 日期间 Web 与桌面端、移动端及 CLI 代码库的数据统计。仅需一名及以下人工审批的已合并 PR 占比从约 62% 跃升至 95% 以上。

> **FIG C:** Web and desktop, mobile and CLI repos, June 29 to November 8, 2026. Share of merged PRs with one human or fewer rose from ~62% to over 95%.

我们构建了一组专门评估风险等级与影响范围的分类器。最初我们尝试了一套复杂的多维决策树，结果虽然召回率不错，但准确率很差，把大量完全安全的变更也误报成了高风险问题。

> We built a set of classifiers to identify risk and scope of impact. Our first attempt—a complex multi-vector decision tree—had good recall but poor precision, flagging too many safe changes as issues.

后来我们发现，一个更简洁的方案反而效果最好：直接向模型描述清楚我们的系统上下文、核心风险区域以及高代价故障路径，让模型通过分类器来判断这项变更究竟需不需要人类介入。

> A simpler solution worked best: describing our system context, risk areas, and high-cost failure paths to a model via a classifier to determine if human input was needed.

据此，我们将所有代码变更划分为两个风险层级：

1. **较低风险：** 依赖自动化检查信号。只要自动化检查亮起绿灯，这项变更只需一位人类开发者参与确认即可合入 (通常就是给 Claude 下达开发指令的那位工程师)。
2. **较高风险：** 必须经过两名人类开发者把关。

> We split changes into two tiers:
> 1. **Lower risk:** Relies on automated signals. If green, the change goes in with one human in the loop (typically the person who instructed Claude).
> 2. **Higher risk:** Requires two humans in the loop.

### 从一人审批到零人工介入

> ### From one to zero

尽管有些高风险领域是系统固有的 (例如计费系统、用户数据、安全机制、密钥凭证与合规模块)，但绝大多数日常代码变更并不会触及这些核心地带。针对低风险路径，我们启用了“零人工审批”自动部署，*但前提是为其配套了严密可靠的监控告警机制*。

> While some risk areas are inherent (billing, user data, security, credentials, and compliance), the vast majority of changes do not touch these parts. For low-risk paths, we enabled zero-human-approval deployments *while pairing them with robust monitoring alarms*. 

而在某些环节，如果系统发现某个看似普通的改动风险意外偏高，这往往反过来暴露了底层架构的缺陷 (比如 Claude Code CLI 过去过于复杂的启动序列)。随后我们顺藤摸瓜重构了这些代码，把风险隔离进更小、更独立的模块中。

> Where risk was unexpectedly high, it exposed architectural flaws (such as complex startup sequences in the Claude Code CLI) that we subsequently refactored to isolate risk into smaller components.

到今年 11 月初，**我们 96% 的代码变更**只需要一名或更少的人工审批即可合并，其中大约**三分之一的变更更是完全不需要任何人工审查**。

> By early November, **96% of our changes** went in with one human or fewer, and about **a third went in with no human review at all**.

---

## 外循环机制：确保代码质量不滑坡

> ## The outer loop: Checking that quality holds

**图 D：** 外循环机制示意图，展示了合并后的真实运行结果如何反哺每日数据复盘、评测基准校验以及分类器更新。

> **FIG D:** The outer loop diagram illustrating how post-merge outcomes feed daily data reviews, eval baselines, and classifier updates.

为了确保放开自动化审批后代码质量不会出现滑坡，我们建立了一套外循环保障机制：

1. **每日复盘：** 每天系统分析线上故障、Bug、回滚记录、服务稳定性指标以及被拦截的金丝雀发布。
2. **基准线校验：** 运行评测集，检查各项关键指标是否偏离了预期基准线 (Baseline)。
3. **分类器迭代：** 根据复盘发现的新问题及时更新风险分类器，确保未来再遇到类似变更时能够触发恰当的审查级别。

> To ensure quality didn't degrade, we built an outer loop:
> 1. **Daily Review:** We analyze incidents, bugs, reverts, reliability, and blocked canaries.
> 2. **Baseline Verification:** Evals check if metrics deviate from expectations.
> 3. **Classifier Updates:** Classifiers are updated based on findings to ensure future similar changes receive proper review.

**图 E：** 尽管每月的合并变更总量从 13,362 次一路飙升至 100,788 次，但每千次合并变更的回滚次数却从 **6 月的 4.9 次一路下降至 10 月的 1.6 次**。

> **FIG E:** Reverts per 1,000 merged changes fell from **4.9 in June to 1.6 in October**, even while monthly merged changes scaled from 13,362 to 100,788.

在同一时期，Claude 对话服务的 API 可用性也从 99.76% 提升至 99.988%，有力地证明了研发速度的跃升并未以牺牲系统稳定性为代价。

> Over the same period, API availability for Claude chat improved from 99.76% to 99.988%, proving that velocity did not compromise stability.

---

## 让各团队自主编写审批策略

> ## Letting teams write their own policies

跨部门通用的风险分类规则，很难原封不动地适配形态各异的产品线 (例如命令行工具、桌面端应用、API 接口以及后端服务等)。

> Cross-cutting risk classification does not work universally across different products (e.g., CLIs, desktop apps, APIs, backend services). 

因此，我们转向了“稳健的默认顶层策略 + 项目与团队级自定义覆盖”的混合架构。各团队可以围绕以下四个维度编写专属的自定义分类器：

* **风险 (Risk)：** 错误变更可能造成的潜在影响范围。
* **架构 (Architecture)：** 必须严格守护的系统核心不变量。
* **决策 (Decisions)：** PR 中必须交由人工权衡判断的关键要素。
* **紧急破窗机制 (Break glass)：** 在紧急线上故障响应期间适度放宽审批限制，优先保障快速止血。

> We moved to a model featuring a robust default top-level policy alongside project- and team-specific overrides. Teams can build custom classifiers for:
> * **Risk:** Potential impact of incorrect changes.
> * **Architecture:** System invariants to maintain.
> * **Decisions:** PR elements requiring human judgment.
> * **Break glass:** Relaxed rules during active incident response.

---

## 从审批通过到顺利合并

> ## From approval to merge

拿到 PR 审批只是万里长征走完了一半。为了打通代码从审批到生产环境上线的“最后一公里”，让整个流程彻底告别人工盯梢，我们开发了 [PR Steward](https://claude.com/docs/en/pr-steward) (目前处于公测阶段)。

> Getting a PR approved is only half the battle. To streamline the path to production without human babysitting, we built [PR Steward](https://claude.com/docs/en/pr-steward) (in beta). 

PR Steward 能够自动解决合并冲突与失败的测试用例，并在主干 `main` 分支出现构建异常时主动协调——先耐心等待主干修复，再自动更新下游分支——从而确保在大规模并发提交下依然能够平稳完成发布。

> PR Steward automatically handles merge conflicts and failing tests, coordinates around broken `main` branches by waiting for fixes before updating downstream branches, and ensures smooth releases at scale.

---

## 将开发者体验当作实证工程问题来攻克

> ## Focusing on developer experience as an empirical problem

我们把开发者体验当作一个依赖持续度量指标与严密护栏机制的实证工程问题来对待，最终让产品发布节奏实现了质的飞跃。

> By treating developer experience as an empirical problem built on continuous metrics and rigorous guardrails, we drastically accelerated our release velocity.

| 耗时中位数 (Median time) | 约三个月前 | 11 月初 |
| :--- | :--- | :--- |
| **等待审批** | 5 小时 | 2 小时 |
| **合并至生产环境** | 11 小时 | 4 小时 |
| **首次推送至生产环境** | 21 小时 | 8 小时 |

如今，工程师们终于从繁琐的流程琐事中彻底解放出来——再也不用四处求人审批、苦苦守着修复补丁，或者干等着测试队列翻绿。相反，他们可以把全部精力投入到攻克核心技术难题、把关系统架构约束，以及进行真正高价值的代码审查上。

> Engineers are now freed from administrative friction—no more begging for reviews, babysitting fixes, or waiting idly for tests to turn green. Instead, they focus entirely on core problem-solving, architectural constraints, and high-value code review.
