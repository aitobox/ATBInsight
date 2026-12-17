---
authors:
- aitoboxrobot
categories:
- arXiv论文
date: 2026-12-18
hide:
- navigation
tags:
- SmolSwarm
- 多智能体
- 自我蒸馏
- 微调
title: SmolSwarm：通过自我蒸馏学会协作
---
# SmolSwarm：通过自我蒸馏学会协作

> # SmolSwarm: Learning to Collaborate Through Self-Distillation

*发布于 2026 年 12 月 17 日*  
**作者：** Loubna Ben Allal, Lewis Tunstall, Edward Beeching, Carlos Miguel Patiño, Amine Dirhoussi, Leandro von Werra

> *Published December 17, 2026*  
> **Authors:** Loubna Ben Allal, Lewis Tunstall, Edward Beeching, Carlos Miguel Patiño, Amine Dirhoussi, Leandro von Werra

### 文章背景与核心概要

当多个 AI 智能体 (AI Agent) 组成团队并行攻克复杂任务时，它们往往要么各自埋头苦干、互不理睬，要么盲目跟风附和，导致 Token 消耗量迅速失控。为了解决这一难题，研究团队推出了开源训练方案 **SmolSwarm**，通过自我蒸馏 (Self-Distillation) 的方式，教会开放权重 (Open-weight) 小模型如何利用共享留言板高效沟通与协作。研究人员先通过精心设计的提示词 (Prompt) 引导 Qwen3.5-9B 像“学习小组”一样交流与交叉验证，再筛选出高质量的协作执行轨迹 (Trajectory) 对模型本身进行监督微调 (Supervised Fine-Tuning, SFT)。实验表明，经过训练的 4 智能体团队不仅在竞赛数学基准测试 (Benchmark) 上超越了 16 个基础模型智能体的表现、将输出 Token 消耗骤降 4.8 倍，还揭示了一个反直觉的发现：单纯用个人解题数据微调会让模型变得更擅长单干，反而拖垮团队协作。

---

## 摘要

> ## Summary

在智能体蜂群 (Agent Swarm) 中，多个模型会朝着共同的目标并行工作，但 Token 的消耗量往往会迅速失控。**SmolSwarm** 提出了一套简洁的开源训练方案，利用自我蒸馏的方法，教会开放权重模型如何通过共享留言板展开高效协作。通过对 *Qwen3.5-9B* 在成功的多智能体协作轨迹上进行微调 (Fine-tuning)，SmolSwarm 大幅提升了 Token 利用效率、加快了任务执行速度，并增强了小型模型团队的性能扩展能力——仅需消耗一小部分 Token，就能追平规模大得多的智能体蜂群。

> In agent swarms, multiple models work in parallel toward a shared goal, but token consumption can quickly spiral out of control. **SmolSwarm** introduces a simple, open-source training recipe to teach open-weight models how to collaborate effectively via a message board using a self-distillation approach. By fine-tuning *Qwen3.5-9B* on successful multi-agent collaborative trajectories, SmolSwarm drastically improves token efficiency, speeds up execution time, and enhances the performance scaling of smaller model teams—matching larger swarms while consuming a fraction of the tokens.

---

## 目录

> ## Contents

- [核心发现](#核心发现)
- [从个体推理走向集体推理](#从个体推理走向集体推理)
- [如何评估协作效果](#如何评估协作效果)
  - [Token 效率与延迟](#token-效率与延迟)
  - [协作动态](#协作动态)
  - [基准测试](#基准测试)
- [用提示词引导小模型学会协作](#用提示词引导小模型学会协作)
  - [从单兵作战到学习小组](#从单兵作战到学习小组)
  - [鼓励独立验证](#鼓励独立验证)
  - [从提示词走向训练](#从提示词走向训练)
- [从成功的协作中学习](#从成功的协作中学习)
  - [生成蜂群执行轨迹](#生成蜂群执行轨迹)
  - [什么才是好队友？](#什么才是好队友)
  - [自我蒸馏](#自我蒸馏)
- [实验结果](#实验结果)
  - [自我蒸馏让蜂群更高效](#自我蒸馏让蜂群更高效)
  - [小规模训练，大规模蜂群](#小规模训练大规模蜂群)
  - [协作何时更划算？](#协作何时更划算)
  - [解题高手未必是好队友](#解题高手未必是好队友)
- [下一步计划](#下一步计划)

> - [Our Key Findings](#our-key-findings)
> - [From Individual to Collective Reasoning](#from-individual-to-collective-reasoning)
> - [Evaluating Collaboration](#evaluating-collaboration)
>   - [Token Efficiency and Latency](#token-efficiency-and-latency)
>   - [Collaboration Dynamics](#collaboration-dynamics)
>   - [Benchmarks](#benchmarks)
> - [Prompting Smol Models to Collaborate](#prompting-smol-models-to-collaborate)
>   - [From Solo Agents to Study Groups](#from-solo-agents-to-study-groups)
>   - [Encouraging Independent Verification](#encouraging-independent-verification)
>   - [From Prompting to Training](#from-prompting-to-training)
> - [Learning from Successful Collaborations](#learning-from-successful-collaborations)
>   - [Generating Swarm Trajectories](#generating-swarm-trajectories)
>   - [What Makes a Good Teammate?](#what-makes-a-good-teammate)
>   - [Self-Distillation](#self-distillation)
> - [Results](#results)
>   - [Self-Distillation Makes Swarms More Efficient](#self-distillation-makes-swarms-more-efficient)
>   - [Train Small, Swarm Big](#train-small-swarm-big)
>   - [When Does Collaboration Pay Off?](#when-does-collaboration-pay-off)
>   - [Better Problem-Solvers Aren't Necessarily Better Teammates](#better-problem-solvers-arent-necessarily-better-teammates)
> - [What's Next?](#whats-next)

---

我们展示了如何通过一套简单的训练配方，将开放模型打造成高效协作的“好队友”——仅消耗极少一部分 Token，就能媲美规模庞大得多的智能体蜂群。

> 💬 [原文引用 / Original Quote]:
> *"We show how a simple training recipe can turn open models into effective teammates, matching the performance of larger swarms with a fraction of the tokens."*

在智能体蜂群中，多个 AI 智能体朝着同一个目标并行推进，各自探索不同的思路，并在彼此发现的基础上继续深入。虽然这种方式能让蜂群更快地攻克复杂难题，但消耗的 Token 数量也会像滚雪球一样迅速膨胀。举个例子，为了打造出能在日常对话中比肩 SmolLM-360M 的纯 Python 聊天机器人 [PyBot](https://huggingface.co/spaces/HuggingFaceSwarms/scaling-swarms)，1,000 个智能体足足消耗了将近 5,000 亿个 Token。这实在是一个惊人的数字！在如此庞大的规模下，Token 效率成了一个绕不开的核心问题：**我们通过增加智能体数量堆出来的效果，究竟有多少可以通过训练它们学会更高效地协作来直接实现？**

> In an agent swarm, multiple agents work towards a common goal in parallel, exploring different approaches and building on each other's findings. While this allows swarms to tackle complex problems faster, the number of tokens consumed can quickly add up. For example, it took 1,000 agents nearly half a trillion tokens to build [PyBot](https://huggingface.co/spaces/HuggingFaceSwarms/scaling-swarms), a pure Python chatbot that rivaled SmolLM-360M on everyday conversations. That's a lot of tokens! At this scale, token efficiency becomes a critical question. **How much of what we achieve by scaling the number of agents could we achieve by training them to collaborate more effectively?**

为了探究这个问题，我们开发了 **SmolSwarm**——一套专门用于训练智能体通过留言板展开协作的简洁开源方案。我们让 Qwen3.5-9B 从自己过往成功协作的案例中学习，即采用一种简单的自我蒸馏形式进行微调，随后在两项数学基准测试上，对最多由 16 个智能体组成的蜂群进行了系统评估。

> To investigate this question, we developed **SmolSwarm**, a simple, open recipe for training agents to collaborate via a message board. We fine-tuned Qwen3.5-9B on examples of its own successful collaborations, a simple form of self-distillation, and evaluated the resulting model in swarms of up to 16 agents on two math benchmarks.

### 核心发现

> ### Our Key Findings

* **自我蒸馏让小规模蜂群的 Token 利用率大幅提高。** 一支由 4 个后训练 (Post-training) 智能体组成的团队，在准确率上已经能与 16 个基础模型智能体组成的团队打成平手，而消耗的 Token 却少得多。
* **小团队训练也能撬动大蜂群。** 尽管全程只在 4 人小队中训练，但自我蒸馏带来的收益在扩展到 16 个智能体时依然稳健存在。在最难的 AoPS 竞赛题上，经过训练的模型与基础模型之间的差距甚至拉大到了 11.2 个百分点。
* **协作同时优化了准确率与延迟 (Latency) 的权衡。** 在相同 Token 预算下，4 个协同工作的智能体不仅表现优于单兵作战的智能体，而且在两个基准测试上的推导延迟 (Derived Latency) 都实现了超过 2.4 倍的加速。
* **解题高手未必是好队友。** 只用个体独立解题的方案去微调模型，虽然能提高单打独斗的准确率，却会拉低整个团队的成绩；而基于协作轨迹的训练则能让个人能力和团队表现双双提升。

> * **Self-distillation makes smaller swarms more token-efficient.** A team of four post-trained agents achieves comparable accuracy to a team of sixteen base-model agents while consuming substantially fewer tokens.
> * **You can train small and swarm big.** Despite training exclusively on teams of four, the benefits of self-distillation persist as we scale to sixteen agents. On the hardest AoPS problems, the gap between the trained and base models grows to 11.2 percentage points.
> * **Collaboration improves the accuracy–latency trade-off.** Four collaborating agents outperform a single agent given the same token budget while achieving more than a 2.4× speedup in derived latency on both benchmarks.
> * **Better problem-solvers aren't necessarily better teammates.** Fine-tuning on individual solutions improves solo accuracy but reduces team performance. Training on collaborative trajectories improves both.

为了让其他研究者也能轻松训练自己的智能体蜂群，我们将 SmolSwarm 背后的整套配方全盘开源，其中包括：

> To make it easy for others to train their own swarms, we're open-sourcing the full recipe behind SmolSwarm, including:

* [**SmolSwarm-9B**](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B)：基于 Qwen3.5-9B 进行自我蒸馏、专为多智能体协作优化的模型。
* [**训练数据集**](https://huggingface.co/collections/HuggingFaceSwarms/smolswarm)：收录了从成功蜂群协作中精心筛选出的执行轨迹。
* [**训练与评估代码**](https://github.com/huggingface/smol-swarm)：涵盖从数据生成、过滤筛选到后训练与效果评估的完整流程。
* [**Pi Swarm**](https://github.com/huggingface/pi-swarm)：一款 Pi 扩展工具，让你能够直接在终端里运行属于自己的智能体蜂群。

> * [**SmolSwarm-9B**](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B), our self-distilled version of Qwen3.5-9B optimised for multi-agent collaboration.
> * [**Training datasets**](https://huggingface.co/collections/HuggingFaceSwarms/smolswarm), including curated trajectories from successful swarm collaborations.
> * [**Training and evaluation code**](https://github.com/huggingface/smol-swarm), covering the full recipe from data generation and filtering to post-training and evaluation.
> * [**Pi Swarm**](https://github.com/huggingface/pi-swarm), a Pi extension for running your own agent swarms directly from the terminal.

尽管我们在数学任务上验证了这套配方，但它本身并不局限于数学领域。原则上，只要任务允许智能体之间相互配合，并且最终解答可以被客观验证，这套方法就能派上用场。**那么，究竟该如何亲手训练一个自己的智能体蜂群呢？**

> Although we tested this recipe on mathematics, there's nothing inherently mathematical about it. In principle, it applies to any task where agents can collaborate and their solutions can be verified. **So how do you train a swarm of your own?**

---

## 从个体推理走向集体推理

> ## From Individual to Collective Reasoning

面对一道棘手的难题时，想要投入更多推理算力 (Inference Compute) 来换取更好的结果，通常有几种不同的路径：我们可以让单个智能体思考得更久；也可以独立采样多份解答，再通过多数投票 (Majority Vote) 选出最终答案；或者让多个智能体聚在一起并肩作战，彼此分享各自的新发现。

> When faced with a difficult problem, there are several ways to spend additional inference compute. We can let a single agent think for longer, sample multiple independent solutions and take a majority vote, or allow multiple agents to work together and share their findings.

最后一种思路尤其有吸引力，因为智能体在并行推进的同时，还能实时借鉴同伴的阶段性成果。不过，这也带来了新的难题：每个智能体必须自己拿捏该分享什么内容、在什么时候发言，以及如何把队友提供的信息融入自己的推理中。

> The latter approach is particularly appealing because agents can benefit from each other's discoveries while working in parallel. It also introduces a new challenge: agents need to decide what to communicate, when to communicate it, and how to incorporate information from their teammates.

为了看看这在实际运行中是什么模样，不妨让我们跟着一支由 4 个 Qwen3.5-9B 智能体组成的小队，看看它们是如何攻克一道数学题的。我们使用了为 PyBot 开发的同一套开源框架 [Legion](https://github.com/huggingface/legion) 来运行蜂群。每个智能体都会拿到相同的题目、一个专属的沙箱化 Python 环境，以及一个共享留言板的访问权限。**团队里没有任何层级之分，也没有预先分配好的分工。** 每个智能体完全自主决定如何切入问题、向队友汇报哪些进展，以及是否要根据学到的新线索修正自己的答案。

> To see what this looks like in practice, let's follow a team of four Qwen3.5-9B agents as they tackle a math problem. We run our swarms using [Legion](https://github.com/huggingface/legion), the same open-source framework we developed for PyBot. Each agent receives the same problem, its own sandboxed Python environment and access to a shared message board. **There is no hierarchy or predefined division of labour.** Agents decide for themselves how to approach the problem, what to share with their teammates and whether to revise their answers based on what they learn.

然而，如今的开放模型在训练时大多是按“单兵作战”的独立智能体来培养的。这种团队协作能力究竟有多大概率能开箱即用、自然涌现？比起单纯让一个智能体多思考一会儿，集体协作真的能更划算地花掉这笔推理算力吗？近期诸如 [Avalon-M1](https://www.gr.inc/releases/avalon-m1) 和 [s³](https://scalingswarms.com/) 等研究已经表明，借助带有集体奖励机制的强化学习 (Reinforcement Learning, RL)，智能体确实可以学会相互配合。而我们更好奇的是：如果换成一种简单得多的方法——**直接让模型向自己过往成功的协作案例学习**——究竟能走多远？

> But today's open models are predominantly trained as solo agents. How often does this kind of collaboration emerge out of the box? And how do we know whether it's a better use of inference compute than letting a single agent think for longer? Recent work such as [Avalon-M1](https://www.gr.inc/releases/avalon-m1) and [s³](https://scalingswarms.com/) has shown that agents can learn to coordinate through reinforcement learning with collective rewards. We were curious how far we could get with a much simpler approach: **learning from the model's own successful collaborations.**

在深入介绍训练配方之前，我们先确立一套衡量标准，看看协作到底划不划算。

> Before diving into the training recipe, let's first establish how to measure whether collaboration actually pays off.

---

## 如何评估协作效果

> ## Evaluating Collaboration

评估智能体蜂群的一大难点，在于把“协作本身带来的收益”和“单纯多花算力堆出来的收益”剥离开来。毕竟，即便 4 个智能体全程一句话都不说、各干各的，它们也依然获得了 4 次尝试解题的机会。

> The challenge in evaluating a swarm is disentangling the benefits of collaboration from those of simply spending more inference compute. After all, four agents working independently get four chances to solve a problem, even if they never exchange a single message.

借鉴 [Recursive Collective Intelligence](https://arxiv.org/abs/2611.32606) 和 [Avalon-M1](https://www.gr.inc/releases/avalon-m1) 的评估思路，我们从准确率、Token 效率和延迟三个维度，对比了三种消耗推理预算的策略：延长单智能体推理、独立多次采样，以及协作式推理。

> Following [Recursive Collective Intelligence](https://arxiv.org/abs/2611.32606) and [Avalon-M1](https://www.gr.inc/releases/avalon-m1), we compare three strategies for spending an inference budget (extended reasoning, independent sampling and collaborative reasoning) along three dimensions: accuracy, token efficiency and latency.

| 实验组别 | 指标名称 | 算力预算 | 衡量含义 |
| :--- | :--- | :--- | :--- |
| 单个智能体 | **Solo** | 1 个智能体 | 单个智能体独立解题的平均准确率 |
| 单个智能体 | **Serial solo** | 整个团队预算 (串行) | 在单次运行中为 1 个智能体分配等同于整个团队总和的 Token 预算 |
| k 个独立智能体 | **Vote@k** | 整个团队预算 (并行) | 对 k 次互不沟通的独立运行结果进行多数投票 |
| 蜂群 (k 名队友) | **Team@k** | 整个团队预算 (并行) | k 个智能体在共享留言板上协作解题的平均准确率 |

> | Group | Metric | Budget | What it measures |
> | :--- | :--- | :--- | :--- |
| Single agent | **Solo** | 1 agent | Mean accuracy of one agent working alone |
> | Single agent | **Serial solo** | Full team (sequential) | One agent given the team's combined token budget in one run |
> | k independent agents | **Vote@k** | Full team (parallel) | Majority vote across k non-communicating runs |
> | Swarm (k teammates) | **Team@k** | Full team (parallel) | Mean accuracy of k agents collaborating on the shared board |

我们的核心指标是 **Team@k**，即规模为 *k* 的团队中所有个体智能体的平均准确率。每个智能体都会提交自己最终的答案，中间不经过多数投票，也没有任何外部筛选器替它们挑答案。这样一来，我们就能直接检验智能体是否真的通过与队友互动，变成了更厉害的解题者。

> Our primary metric is **Team@k**, the average accuracy of the individual agents in a team of size *k*. Each agent submits its own final answer, with no majority vote or external selector. This allows us to measure whether agents become better problem-solvers through interaction with their teammates.

### Token 效率与延迟

> ### Token Efficiency and Latency

两种推理策略即便消耗了完全相同的 Token 数量，最终得出答案的耗时也可能天差地别。比如，4 个智能体并行各自生成 10,000 个 Token，理论上可以比 1 个智能体串行生成 40,000 个 Token 快上 4 倍。

> Two strategies can consume the same number of tokens but take very different amounts of time to arrive at an answer. For example, four agents generating 10,000 tokens each in parallel could, in principle, finish four times faster than a single agent generating 40,000 tokens sequentially.

正如上面这个例子所示，并行计算到底能提速多少，取决于有多少工作可以真正独立开展。如果某个智能体必须停下来等队友的阶段性结果，就会产生串行依赖，从而拖慢整体的加速比。因此，我们同时追踪两个互补的推理效率指标：

> As the example above illustrates, the speedup from parallelism depends on how much of the work can be performed independently. An agent that needs to wait for a teammate's result introduces a sequential dependency, reducing the potential speedup. We therefore track two complementary measures of inference efficiency:

* **总输出 Token 数 (Total output tokens)：** 统计所有智能体在整个任务过程中生成的全部 Token 之和，包括用于发消息沟通的 Token。在构建等 Token 预算的对比基线时，我们也会为单个智能体或多个独立智能体分配完全相同的输出 Token 总预算。
* **推导延迟 (Derived latency)：** 参考 [Avalon-M1](https://arxiv.org/html/2611.32539v1#A3.SS2) 的做法，我们以固定的推理速度——每秒 15,000 个预填充 (Prefill) Token 和每秒 50 个解码 (Decode) Token——对每次蜂群的执行过程进行回放，并保留工具调用 (Tool Call) 实测耗费的时间。每个智能体都拥有自己独立的时钟，只要没有收到队友的消息，时钟就独自向前推进。整个蜂群的延迟由所有智能体中最长的一条依赖工作链条决定。

> * **Total output tokens.** We sum the tokens generated by all agents over the course of a task, including those used for communication. For our token-matched baselines, we allocate the same aggregate output token budget to a single agent or multiple independent agents.
> * **Derived latency.** Following [Avalon-M1](https://arxiv.org/html/2611.32539v1#A3.SS2), we replay each swarm's execution at fixed inference speeds of 15,000 prefill and 50 decode tokens per second, retaining the measured execution time of tool calls. Each agent has its own clock, which advances independently until it receives a message from a teammate. The swarm's latency is given by the longest chain of dependent work across all agents.

这种测量方式让我们能够排除服务器负载波动和请求排队等外部干扰，公平地对比不同推理策略的真实表现。

> This allows us to compare inference strategies independently of fluctuations in serving load and request queuing.

### 协作动态

> ### Collaboration Dynamics

光看准确率，我们很难知道智能体之间究竟是怎么配合的。一个蜂群答对了题目，既可能是因为成员们接力借鉴了彼此的发现，也可能是因为大家各自闷头独立把同一道题做出来了。

> Accuracy alone tells us little about how agents work together. A swarm might arrive at the correct answer because its members build on each other's discoveries, or because they independently solve the same problem in silence.

为了看清协作行为在训练过程中是如何萌发并演变的，我们在共享留言板上重点监测了以下几项行为指标：

> To better understand how collaboration emerges and evolves during training, we track several behaviours on the shared message board:

* **团队消息数 (Messages per team)：** 智能体之间发消息沟通的频率有多高？
* **沉默智能体占比 (Silent agents)：** 从始至终一条消息都没发过的智能体占多大比例？
* **沉默团队占比 (Silent teams)：** 整支队伍直到任务结束都没有任何成员发过哪怕一条消息的团队占多少？
* **回复率 (Reply rate)：** 当队友在留言板上提到某个智能体时，它有多大概率会做出回应？
* **协调通信占比 (Coordination share)：** 在所有的工具调用中，专门用于和队友沟通交流的调用占了多少比例？

> * **Messages per team.** How frequently do agents communicate?
> * **Silent agents.** What fraction of agents never post a message?
> * **Silent teams.** What fraction of teams complete a task without a single agent posting a message?
> * **Reply rate.** How often do agents respond when a teammate mentions them?
> * **Coordination share.** What fraction of all tool calls are devoted to communicating with teammates?

即便整体的准确率变化不大，这些过程性指标也能帮我们清晰捕捉到提示词调整和模型训练究竟如何改变了蜂群的行为模式。

> These metrics give us a way to study how prompting and training change the behaviour of a swarm, even when its overall accuracy remains similar.

### 基准测试

> ### Benchmarks

我们将实验场景聚焦在竞赛数学上——这类题目不仅难度高、答案易于客观校验，而且生成训练轨迹的成本相对较低。我们在以下两个基准测试上展开评估：

> We focus on competition mathematics, where problems are challenging, answers are readily verifiable, and the cost of generating training trajectories is relatively low. We evaluate on two benchmarks:

* **AoPS Bench：** 从 Nemotron-SFT-Math-v4 数据集的 Art of Problem Solving (AoPS) 子集中留出的 400 道竞赛数学测试题。
* **SmallMath：** 来自 MathArena、跨越 6 个难度等级的 600 道数学题，专门用来检验模型在训练分布之外的泛化能力。

> * **AoPS Bench.** 400 held-out competition math problems from the Art of Problem Solving subset of Nemotron-SFT-Math-v4.
> * **SmallMath.** 600 problems from MathArena spanning six difficulty levels, which we use to measure generalisation beyond the training distribution.

---

## 用提示词引导小模型学会协作

> ## Prompting Smol Models to Collaborate

我们最初搭建智能体蜂群的尝试，结果却让人有些扫兴。我们把 4 个 Qwen3.5-9B 副本接入同一个共享留言板，让它们联手攻克一道难题，然后静静观察。结果在超过一半的运行中，没有任何一个智能体发过一条消息。

> Our first attempt at building a swarm was rather anticlimactic. We gave four copies of Qwen3.5-9B a shared message board, asked them to solve a problem together, and waited. In over half of the runs, no agent posted a single message.

这很像语言模型在指令微调 (Instruction Tuning) 兴起之前的早期阶段——我们猜测，只要用心打磨提示词，或许就能在很大程度上激发出我们期待的协作行为。因此，在正式动手训练模型之前，我们先试着回答一个更简单的问题：**单靠调整提示词，究竟能走多远？**

> Much like the early days of language models before instruction tuning, we suspected that careful prompting could go a long way towards eliciting the behaviours we wanted. So before embarking on training, we set out to answer a simpler question: **how far can we get with prompting alone?**

### 从单兵作战到学习小组

> ### From Solo Agents to Study Groups

我们首先把智能体蜂群设定为一个“学习小组”，鼓励大家在提交最终答案之前，多分享中间推导过程、互相检查解题步骤，并解决彼此之间的分歧。

> We started by framing the swarm as a study group, encouraging agents to share intermediate results, cross-check each other's work and resolve disagreements before submitting their answers.

这一简单的改动立竿见影：沟通次数大幅增加，团队准确率也明显跑赢了互不交流的独立多数投票。不过，问题依然存在——大约仍有一半的智能体保持沉默，而另一部分智能体则太容易顺从队友的结论，连自己验算一遍都省了。

> This simple change substantially increased communication and pushed team accuracy well ahead of independent majority voting. However, roughly half of the agents still remained silent, while others were all too willing to agree with their teammates without independently verifying their claims.

### 鼓励独立验证

> ### Encouraging Independent Verification

为了修正这两种坏习惯，我们进一步优化了智能体指令中的两个核心部分：团队共享提示词 (`team.md`) 以及智能体在完成任务前暂停时收到的唤醒提示词 (`loop.prompt`)。

> To address these failure modes, we refined two components of the agent's instructions: the shared team prompt (`team.md`) and the wake-up prompt (`loop.prompt`) that agents receive when they pause before finishing a task.

我们重点强化了三种协作习惯：

> We focused on three behaviours:

* **尽早分享：** 在一头扎进冗长繁琐的计算之前，先把初步思路发到留言板上。
* **独立验证：** 在赞同队友的结论之前，换一种不同的方法亲自验算一遍。
* **拒绝盲从：** 除非队友指出了实打实的具体错误，否则坚持自己独立推导出的答案。

> * **Share early.** Communicate an initial approach before diving into lengthy calculations.
> * **Verify independently.** Check a teammate's claim using a different method before agreeing.
> * **Avoid blind agreement.** Stick with your own answer unless a teammate identifies a concrete error.

经过这两轮提示词迭代，沉默智能体的比例从 84% 骤降至 37%，被点名提及后的回复率更是翻了三倍。在 AoPS Bench 上，Team@4 的准确率飙升了 12.6 个百分点，一举超越了独立多数投票以及同等 Token 预算的串行推理。

> Over the course of these two iterations, the proportion of silent agents fell from 84% to 37%, while the fraction of mentions receiving a reply tripled. Team@4 accuracy on AoPS Bench improved by 12.6 percentage points, surpassing both independent majority voting and token-matched serial reasoning.

在后续所有的蜂群实验中 (包括针对基础模型的对比实验)，我们都统一采用了这套最终版提示词。

> We use this final prompt for all subsequent swarm experiments, including those with the base model.

### 从提示词走向训练

> ### From Prompting to Training

提示词工程 (Prompt Engineering) 给了我们一件格外宝贵的武器：它能直接用我们想要提升的这个模型，生成大量“成功协作”的实战范例。**那么，我们能不能把这些好习惯“蒸馏”回模型自身呢？**

> Prompt engineering gave us something particularly useful: a way to generate examples of successful collaboration using the very model we wanted to improve. **Could we distil these behaviours back into the model itself?**

---

## 从成功的协作中学习

> ## Learning from Successful Collaborations

有了一套能稳定触发协作的提示词后，我们就凑齐了一套简洁自我蒸馏配方的全部原料：让模型组队跑起来，收集产生的执行轨迹，然后挑选出成功协作的范例去微调模型自己。

> With a prompt that reliably elicits collaboration, we now have all the ingredients for a simple self-distillation recipe. We run the model in teams, collect the resulting trajectories, and fine-tune it on examples of successful collaboration.

真正棘手的地方，在于决定“哪些轨迹值得留下来”。毕竟，某个智能体完全有可能从头到尾不和队友说一句话就做对了题，或者直接从留言板上抄来一个正确答案。这两种行为对于教会模型如何团队配合，几乎毫无益处。

> The tricky part is deciding which trajectories to keep. After all, an agent can arrive at the correct answer without ever interacting with its teammates, or simply copy a correct answer from the message board. Neither behaviour is particularly useful for teaching a model to collaborate.

### 生成蜂群执行轨迹

> ### Generating Swarm Trajectories

我们从 NVIDIA 的 Nemotron-SFT-Math-v4 数据集中挑选了 Art of Problem Solving (AoPS) 竞赛数学子集作为题库。在剔除重复题目、缺图或表述含糊的题目，并预留出评估测试集后，最终剩下了 4,703 道训练题。

> We start with competition math problems from the Art of Problem Solving (AoPS) subset of NVIDIA's Nemotron-SFT-Math-v4 dataset. After removing duplicates, problems with missing figures or ambiguous wording, and setting aside our evaluation set, we're left with 4,703 training problems.

针对每一道题，我们都用上一节打磨好的提示词启动一个由 4 个 Qwen3.5-9B 智能体组成的蜂群。每次解题最多能从 4 个智能体各自的视角收获 4 条训练轨迹，最终我们一共收集到了 18,098 条执行轨迹。

> For each problem, we launch a swarm of four Qwen3.5-9B agents using the prompts developed in the previous section. Each swarm produces up to four training trajectories, one from the perspective of each agent, giving us a total of 18,098 trajectories.

### 什么才是好队友？

> ### What Makes a Good Teammate?

我们沿着三个维度对这批轨迹进行了严格筛选：

> We filter these trajectories along three axes:

* **答案正确性：** 无论是智能体个体还是它所在的整个团队，最终都必须得出正确答案。
* **轨迹质量：** 剔除包含损坏的工具调用、陷入死循环、空洞附和或未经核实就随意改答案的轨迹，同时过滤掉超出模型上下文窗口 (Context Window) 长度限制的样本。
* **协作行为：** 智能体必须在留言板上公开发布自己的答案，而且整个蜂群中至少出现过一次队友间的实质性互动——例如直接回复、点名提及，或者在查看留言板后修正了自己的解答。

> * **Correctness.** Both the individual agent and its team must arrive at the correct answer.
> * **Trajectory quality.** We discard trajectories containing broken tool calls, repetitive loops, empty agreements or unverified changes of answer, as well as those exceeding the model's context window.
> * **Collaboration.** The agent must share its answer on the message board, and the swarm must exhibit at least one interaction between teammates, such as a direct reply, a mention or an answer revision after reading the board.

有趣的是，仅仅“要求智能体必须分享自己的答案”这一条规则，就筛掉了大约三分之一的正确轨迹——哪怕换上了改进后的提示词，依然有不少智能体更习惯闷声单干。

> Interestingly, requiring agents to share their answers alone eliminates roughly a third of the correct trajectories. Even with our improved prompts, many agents still prefer to solve problems in silence.

经过层层筛选，我们最终得到了 **FineSwarms-Math** 数据集，共包含 4,119 条高质量轨迹，覆盖 1,953 道不重复的题目，总计 1.024 亿个 Token。

> This leaves us with **FineSwarms-Math**, a dataset of 4,119 trajectories covering 1,953 unique problems and 102.4 million tokens.

### 自我蒸馏

> ### Self-Distillation

随后，我们利用 [TRL](https://github.com/huggingface/trl) 框架在这些精选轨迹上对 Qwen3.5-9B 进行微调。每条训练样本都只记录单个智能体视角的交互过程；在计算损失函数时，我们只对这个智能体自己生成的内容计算损失，而将工具返回结果和队友发来的消息全部掩码屏蔽 (Mask out) 掉。

> We then fine-tune Qwen3.5-9B on these trajectories using [TRL](https://github.com/huggingface/trl). Each training example captures the interaction from a single agent's perspective. We compute the loss only on that agent's own responses, masking out tool outputs and messages from its teammates.

这一设计细节至关重要。我们的目标是让模型学会如何消化并回应队友传来的信息，同时把队友的发言视作外部环境的一部分，而不是去模仿队友的语气或输出。主要训练超参数如下表所示：

> This distinction is important. We want the model to learn how to respond to information shared by its teammates, while treating their contributions as part of its environment. The main hyperparameters are shown below:

| 训练参数 | 数值 |
| :--- | :--- |
| 基础模型 | Qwen3.5-9B |
| 训练方法 | 全参数监督微调 (Full-parameter SFT) |
| 训练轨迹数量 | 4,119 |
| 总 Token 数 | 102.4M |
| 参与损失计算的 Token 数 | 52.6M |
| 学习率 | 1 × 10⁻⁵ |
| 学习率调度器 | 余弦退火 (Cosine) |
| 有效批次大小 | 32 |
| 训练轮数 (Epochs) | 3 |
| 上下文长度 | 131,072 |
| 硬件配置 | 1 × NVIDIA B300 |
| 训练耗时 | 约 13 小时 |

> | Training parameter | Value |
> | :--- | :--- |
| Base model | Qwen3.5-9B |
> | Training method | Full-parameter SFT |
> | Training trajectories | 4,119 |
> | Total tokens | 102.4M |
| Tokens contributing to the loss | 52.6M |
> | Learning rate | 1 × 10⁻⁵ |
> | Learning rate schedule | Cosine |
> | Effective batch size | 32 |
> | Epochs | 3 |
> | Context length | 131,072 |
> | Hardware | 1 × NVIDIA B300 |
> | Training time | ~13 hours |

---

## 实验结果

> ## Results

仅仅在这 4,119 条自我生成的协作轨迹上训练一番，究竟能带来多大的改变？我们在两项竞赛数学基准测试上，从智能体数量和推理预算的分配方式两个角度，全面对比了 SmolSwarm-9B 与其基础模型 Qwen3.5-9B 的表现。

> How much of a difference does training on 4,119 self-generated trajectories make? We evaluated SmolSwarm-9B and its base model, Qwen3.5-9B, across two competition math benchmarks, varying both the number of agents and how they spend their inference budget.

### 自我蒸馏让蜂群更高效

> ### Self-Distillation Makes Swarms More Efficient

让我们回到文章开头提出的那个核心问题：通过增加智能体数量堆出来的效果，究竟有多少可以通过训练它们更高效地协作来直接实现？

> Let's return to the question we posed at the beginning of this article. How much of what we achieve by scaling the number of agents can we achieve by training them to collaborate more effectively?

在 AoPS Bench 上，4 个 SmolSwarm-9B 智能体取得了 76.0% 的准确率，平均每道题仅消耗 75,600 个输出 Token；相比之下，16 个基础模型智能体虽然每题狂耗约 360,000 个输出 Token，准确率却只有 74.6%——SmolSwarm-9B 不仅反超了对手，还将输出 Token 消耗整整削减了 4.8 倍。

> On AoPS Bench, four SmolSwarm-9B agents achieve 76.0% accuracy using an average of 75,600 output tokens per problem, outperforming sixteen base-model agents (74.6%) that consume approximately 360,000 output tokens, a 4.8× reduction in output tokens.

不仅如此，自我蒸馏带来的红利还成功跨越了训练数据的分布边界。尽管训练全程只用到了 AoPS 题库，SmolSwarm-9B 依然将 SmallMath 上的 Team@4 准确率从 80.5% 提升到了 85.2%，而且推导延迟几乎没有任何增加。

> The benefits of self-distillation also extend beyond the training distribution. Despite training exclusively on AoPS problems, SmolSwarm-9B improves Team@4 accuracy on SmallMath from 80.5% to 85.2%, with virtually no change in derived latency.

### 小规模训练，大规模蜂群

> ### Train Small, Swarm Big

我们的全部训练轨迹都是在 4 个智能体的小队配置下生成的。那么，如果在推理阶段把蜂群的规模继续放大，效果会怎么样呢？

> All of our training trajectories were generated with teams of four agents. What happens when we increase the size of the swarm at inference time?

令人鼓舞的是，当我们将团队规模扩大到 8 个乃至 16 个智能体时，自我蒸馏的优势不仅没有衰减，反而继续保持。在 AoPS Bench 上，SmolSwarm-9B 的准确率随着团队扩容稳步攀升，在 16 个智能体的配置下突破了 82%。

> Encouragingly, the benefits of self-distillation persist as we scale to teams of eight and sixteen agents. On AoPS Bench, SmolSwarm-9B continues to improve with team size, reaching over 82% accuracy with sixteen agents.

不过，平均分背后还隐藏着一个更有意思的规律。为了看清性能提升究竟来自哪里，我们按题目难度拆解了模型的表现。

> But these aggregate scores hide an interesting pattern. To see where the gains are coming from, we break down performance by problem difficulty.

在简单题上，两个模型都能很快逼近满分。但到了难题上，随着我们不断增加智能体数量，两者之间的差距越拉越大：4 个智能体时，SmolSwarm-9B 领先基础模型 7.8 个百分点；扩展到 16 个智能体时，这一领先优势扩大到了 **11.2 个百分点**。

> On easy problems, both models quickly approach perfect accuracy. On hard problems, however, the gap between them widens as we add more agents. With four agents, SmolSwarm-9B outperforms the base model by 7.8 percentage points. With sixteen agents, this gap grows to **11.2 percentage points**.

尽管模型只在 AoPS 题目上训练过，我们在 SmallMath 上也观察到了如出一辙的趋势：在最简单的三个难度等级上，两个模型都接近全对；而在最难的三个等级上，自我蒸馏让 8 智能体蜂群的准确率一口气提升了 7 到 13 个百分点。

> We observe a similar pattern on SmallMath, despite training exclusively on AoPS problems. While both models achieve near-perfect accuracy on the three easiest levels, self-distillation improves the accuracy of eight-agent swarms by 7–13 percentage points on the three hardest levels.

综合这些结果可以看出，**训练智能体学会协作，能够显著放大推理时扩展 (Inference-time Scaling) 的回报**——尤其是在啃硬骨头的时候。

> Taken together, these results suggest that **training agents to collaborate can improve the returns to inference-time scaling**, particularly on challenging problems.

### 协作何时更划算？

> ### When Does Collaboration Pay Off?

前面我们对比了不同规模的蜂群。但如果总 Token 预算完全相同，我们究竟是该让单个智能体自己多想一会儿，还是多采样几个独立答案，抑或是让它们组队协作呢？

> So far, we've compared swarms of different sizes. But given the same token budget, would we be better off letting a single agent think for longer or sampling several independent solutions?

在两个基准测试上，能够互相沟通的协作团队始终稳稳压过“4 次独立尝试 + 多数投票”的策略；同时，它们也击败了拿着整个团队等额 Token 预算的“单兵串行推理”，而耗费的时间还不到后者的一半。

> Across both benchmarks, communicating teams consistently outperform majority voting over four independent attempts. They also outperform a single agent given the entire team's token budget, while taking less than half the time to arrive at an answer.

具体来看，在 AoPS Bench 上，4 个协作中的 SmolSwarm-9B 智能体拿到了 76% 的准确率，而等预算的单兵串行推理只有 65%；在 SmallMath 上，两者的成绩分别是 85.2% 和 80.3%。

> On AoPS Bench, four collaborating SmolSwarm-9B agents achieve 76% accuracy compared with 65% for token-matched serial reasoning. On SmallMath, the corresponding figures are 85.2% and 80.3%.

换句话说，学会协作让我们同时鱼与熊掌兼得——既提高了准确率，又压低了延迟。

> In other words, collaboration allows us to improve accuracy and reduce latency simultaneously.

### 解题高手未必是好队友

> ### Better Problem-Solvers Aren't Necessarily Better Teammates

针对上述出色成绩，还有一种看似合理的替代解释：我们用数千条成功的数学解题轨迹微调了模型，会不会只是单纯训出了一个“数学能力更强”的模型？如果我们改用智能体单打独斗生成的解题过程来训练，蜂群的表现是否也能同样水涨船高？

> There's a possible alternative explanation for these results. By fine-tuning on thousands of successful math trajectories, we may simply have trained a better math model. Would we see similar improvements in swarm performance if we trained on solutions generated by individual agents?

为了验证这个猜想，我们用与 SmolSwarm-9B 完全相同的训练配方和题库，训练了第二个对比模型 **Solo-SFT**。这一次，我们为每道题独立生成 4 份各自为战的解答，并套用完全相同的正确性与质量过滤规则。

> To find out, we trained a second model, **Solo-SFT**, using the same training recipe and pool of problems as SmolSwarm-9B. This time, we generated four independent solutions per problem and applied the same correctness and quality filters.

最终得到的数据集包含 8,059 条轨迹、6,600 万个参与监督训练的 Token——算下来，Solo-SFT 吃进去的训练 Token 量反而比 SmolSwarm-9B 多出大约 25%。

> The resulting dataset contained 8,059 trajectories and 66 million supervised tokens, giving Solo-SFT roughly 25% more training tokens than SmolSwarm-9B.

然而实验结果却令人大跌眼镜：虽然 Solo-SFT 确实把单兵作战的准确率从 50.5% 提高到了 54.2%，但它在 4 人团队中的协作准确率却**从 69.8% 暴跌到了 60.6%**。

> The results were surprising. While Solo-SFT improved individual accuracy from 50.5% to 54.2%, its performance in a team of four **fell from 69.8% to 60.6%**.

翻看留言板记录，我们立刻找到了原因所在：将近 80% 的 Solo-SFT 智能体从头到尾一条消息也没发过，超过一半的团队直到交卷都未曾有过任何交流。

> Looking at the message board gives us a clue as to why. Nearly 80% of Solo-SFT agents never posted a message, and over half of all teams completed their task without exchanging a single message.

| 评估指标 | Qwen3.5-9B | Solo-SFT | SmolSwarm-9B |
| :--- | :--- | :--- | :--- |
| 单兵准确率 (Solo accuracy) | 50.5% | 54.2% | **58.0%** |
| 团队准确率 (Team@4 accuracy) | 69.8% | 60.6% | **76.0%** |
| 沉默智能体占比 ↓ | 37.2% | 79.1% | **14.8%** |
| 沉默团队占比 ↓ | 11.0% | 57.6% | **5.3%** |
| 团队平均消息数 | 6.2 | 1.6 | **8.8** |

> | Metric | Qwen3.5-9B | Solo-SFT | SmolSwarm-9B |
> | :--- | :--- | :--- | :--- |
| Solo accuracy | 50.5% | 54.2% | **58.0%** |
> | Team@4 accuracy | 69.8% | 60.6% | **76.0%** |
> | Silent agents ↓ | 37.2% | 79.1% | **14.8%** |
> | Silent teams ↓ | 11.0% | 57.6% | **5.3%** |
> | Messages per team | 6.2 | 1.6 | **8.8** |

事实证明，用个人解题数据做微调，反而会强化智能体闭门造车、孤军奋战的惯性；而用协作轨迹来训练，不仅让团队配合更默契，连单兵解题实力也一并变得更强。

> Fine-tuning on individual solutions appears to reinforce the tendency of agents to work in isolation. Training on collaborative trajectories, on the other hand, improves both individual and collective performance.

---

## 下一步计划

> ## What's Next?

到目前为止，我们是通过给智能体看“成功团队合作”的示范样本，来教会它们协作的。那么，如果我们更进一步，直接根据团队的整体表现来给予奖励，还能把协作上限推到多高？

> So far, we've taught agents to collaborate by showing them examples of successful teamwork. How much further can we push things by rewarding them directly for the performance of their team?

我们已经开始借助强化学习来探索这个方向。参照 [s³](https://scalingswarms.com/) 的思路，我们以 SmolSwarm-9B 作为初始策略，采用 GRPO 算法训练 4 智能体团队——每位成员都会拿到相同的奖励，奖励值取决于整个团队的平均准确率。这就激励智能体即便在自己已经算出答案之后，依然愿意伸出援手去帮队友共同成功。

> We've started exploring this question using reinforcement learning (RL). Following [s³](https://scalingswarms.com/), we initialise our policy with SmolSwarm-9B and train teams of four agents using GRPO, with each agent receiving the same reward based on the team's average accuracy. This gives agents an incentive to help their teammates succeed, even when they've already solved the problem themselves.

在最初 20 步平均奖励迎来一波上涨之后，训练曲线逐渐趋于平缓，账面进展似乎陷入了停滞。但有意思的是，当我们把一个早期检查点 (Checkpoint) 放到下游基准测试上评估时，却看到了不一样的景象：

> After an initial increase in average reward in the first 20 steps, the training curve is rather flat and progress has stalled. However, when we evaluate an early checkpoint on our downstream benchmarks, a more interesting picture emerges.

我们在两个基准测试上都观察到了团队准确率的进一步提升，同时沉默智能体变得更少，留言板上的互动参与度也更高了。

> We see improvements in team accuracy on both benchmarks, alongside fewer silent agents and greater participation on the message board.

这些还只是初步结果，如何高效地规模化开展多智能体强化学习，我们仍在持续探索之中。敬请期待后续进展！

> These are preliminary results, and we're still exploring how to scale multi-agent RL effectively. Stay tuned!

---
