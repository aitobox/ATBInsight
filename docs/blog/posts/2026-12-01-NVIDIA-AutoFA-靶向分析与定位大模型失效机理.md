---
authors:
- aitoboxrobot
categories:
- arXiv论文
date: 2026-12-01
hide:
- navigation
tags:
- NVIDIA
- AutoFA
- 大模型评测
- 故障分析
- 模型对齐
title: NVIDIA AutoFA：靶向分析与定位大模型失效机理
---
# NVIDIA AutoFA：靶向分析与定位大模型失效机理

> # AutoFA: Towards Targeted AI Improvement

**发布时间**：2026 年 11 月 30 日  
**作者团队**：NVIDIA 团队 (Andrea Santilli, Meriem Boubdir, Alexey Gronskiy, Martina G. Vilas, Ferenc Galko, Jakub Słowikowski, Alice Gatti, Michal Zawalski, Dongyang Fan, Seph Mard, Pablo Ribalta, Besmira Nushi)  

> **Published:** November 30, 2026  
> **Authors:** NVIDIA Team (Andrea Santilli, Meriem Boubdir, Alexey Gronskiy, Martina G. Vilas, Ferenc Galko, Jakub Słowikowski, Alice Gatti, Michal Zawalski, Dongyang Fan, Seph Mard, Pablo Ribalta, Besmira Nushi)  

---

### 文章背景与核心概要
在大模型评测中，传统的跑分测试只能冰冷地给出一个“成功”或“失败”的综合准确率数字，却根本无法解释模型究竟“因何出错”。面对视觉图像误读、评测基准固有偏差或逻辑推导抄近道等错综复杂的失效现象，传统人工排查无异于大海捞针，且难以形成系统化的改进方案。为此，NVIDIA 正式开源了自动化故障分析工具包 AutoFA (Automated Failure Analysis)。它创新性地将“自顶向下的分类学诊断”与“自底向上的自主闭环探索”深度融合，不仅能自动归纳已知错误模式，更能自主发现全新的隐蔽故障机理，并生成可复用的 Python 检测器代码。这项突破为大模型与 AI 智能体开辟了一条从“盲目盲测”走向“靶向精修”的高效演进路径，具有深远的工程实践与学术指导价值。

---

## 📌 内容提要

> ## 📌 Summary

单纯的评测得分只能冷冰冰地告诉我们大模型“答错了”，却根本无法解释它到底“怎么错的”以及“为什么会错”。针对这一行业痛点，NVIDIA 正式推出了全新的开源工具包 **AutoFA**。它巧妙结合了“**自顶向下的分类学归纳**” (用于梳理和规整已知的错误类型) 与“**自底向上的故障发现机制**” (利用自主研究循环敏锐捕捉未知的全新故障机理)，能够将原本抽象死板的总体失败统计数据，转化为可以直接指导优化的行动方案。这让开发者能够精准揪出模型的特定软肋——例如受基准测试 (Benchmark) 答题惯性影响的系统偏差，或是模型自行臆造的虚假规则约束——进而实施针对性的补救措施，比如定制专项监督微调 (Fine-tuning) 或重构强化学习的奖励信号。

> Evaluation scores only reveal *that* an AI model failed, but they fail to explain *how* or *why*. NVIDIA’s **AutoFA** is a new open-source toolkit designed to bridge this gap. By combining **top-down taxonomy classification** (to categorize known failure types) with **bottom-up failure discovery** (an autonomous research loop that identifies novel failure mechanisms), AutoFA translates aggregate failure metrics into actionable insights. This enables developers to pinpoint specific flaws—such as benchmark answer biases or self-invented rule constraints—and apply targeted remedies like specialized fine-tuning and improved reward signals.

---

## 评测得分只能说明模型失败了，却无法解释失败的原因

> ## **A score tells you that a model failed, not why**

在传统评测体系中，一个跑分数字至多能反映模型在多大频率上会“翻车”，却无法道破失败背后的来龙去脉与深层机理。在冷冰冰的汇总宏观指标面前，一次失败的表现看起来都毫无二致：无论模型是看漏了图像中的核心细节、钻了评测流程的投机空子，还是因为参考答案本身出错而被冤枉扣分，系统记录的统统只是一个红色的“未通过”。然而在工程实践中，每一种失败所对应的解决方案却大相径庭：有的需要清洗并补充更优质的训练数据，有的需要校正强化学习的奖励函数，有的需要优化评测脚手架 (Harness)，甚至有的需要直接修正基准测试本身的缺陷。

> An evaluation score tells us how often a model fails, but not *how* or *why*. A failed task looks the same in aggregate metrics whether the model misinterpreted an image, exploited a shortcut in the evaluation, or was penalized by an incorrect reference answer. Yet, each failure calls for a different intervention: better training data, a revised reward signal, a change to the evaluation harness, or a correction to the benchmark itself.

构建“错误分类学 (Failure Taxonomy)”体系在一定程度上缓解了这个问题，它试图将五花八门的错误分门别类地归纳进统一的错误类别中。然而，这种预先设定的静态分类往往会掩盖深层的本质差异——属于同一个标签下的错误，背后的触发机理可能完全不同，因而需要截然不同的修复策略。不仅如此，随着大模型的持续迭代演化，预设的分类树往往很难捕捉到那些前所未见的新型失效模式；如果缺少人类专家持之以恒的跟进与维护，这套分类系统很快就会过时失效，难以提供真正具备指导意义的行动依据。

> Failure taxonomies help bridge this gap by organizing failures into a shared set of error categories. However, predefined categories often obscure distinct underlying mechanisms that require different fixes. Furthermore, as models evolve, taxonomies struggle to capture unknown novel failure modes, making it difficult to maintain a comprehensive and actionable taxonomy without continuous human oversight.

在这篇技术博客中，我们将分享 NVIDIA 面对这一严峻挑战时的探索与应对思路：正式推出开源故障分析工具包 [AutoFA (Automated Failure Analysis: a new open-source toolkit for failure analysis)](https://github.com/NVIDIA/AutoFA)。我们希望摆脱传统粗放的汇总跑分与僵化的静态分类，引领模型评测迈向一套更加系统化、深层次理解模型“如何失败与因何失败”的全新范式。

> In this short blog post, we show how we are approaching this challenge at NVIDIA with [AutoFA: a new open-source toolkit for failure analysis](https://github.com/NVIDIA/AutoFA), designed to move beyond aggregate scores and static taxonomies toward a more systematic understanding of how and why models fail.

---

## 什么是失效模式 (Failure Mode)？

> ## **What is a failure mode?**

所谓的“失效模式 (Failure Mode)”，是指被评测系统在各种推导轨迹乃至跨基准测试中反复出现的系统性失败规律。它刻画的是某种共通的行为习惯、表面症状或底层机理，而不是某一次偶然的答错，更不是基准测试中宽泛粗略的功能分类。为了让大家有更直观的感受，我们来看两个典型案例：一个是模型解答图表问题，另一个是编程智能体 (Coding Agent)。

> A failure mode is a recurring pattern in how an evaluated system fails across trajectories and, sometimes, across benchmarks. It captures a shared behavior, symptom, or mechanism, not a single bad answer or benchmark category. Two examples here make this concrete: a model answering chart questions, and a coding agent.

### 案例 1：迎合基准测试的“出题惯性”

> ### **Example 1: answering what the benchmark "usually wants"**

**具体发生了什么？** CharXiv 是一个专门针对科学论文图表进行问答评测的基准测试。在这个任务中，受检模型需要指出哪条曲线始终处于其他曲线之上。实际上，模型在视觉读取层面完全正确：它在推理轨迹 (Trace) 中明确写道，蓝线中途超越了黄线，因此没有任何一条线自始至终处于最上方。然而在随后的推导中，它却擅自判定基准测试的问题“*通常总是期望有一个具体线条作为答案*”，于是在连续三次尝试中都硬选了黄线。这暴露出模型在面对真正“无解”或没有正确答案的问题时，完全缺乏主动放弃或如实回答“无”的弃权机制 (Abstain)。

> **What happened?** CharXiv asks questions about charts from scientific papers. Here, the model under inspection must name the line that stays above the others. It reads the chart correctly: blue overtakes yellow, so no line stays on top, and it says so in the trace. Then, it reasons that benchmark questions *usually expect a line*, and names the yellow one, in all three attempts, demonstrating inability to abstain when there is truly no correct answer to the problem.

![fig1](./images/8ad7bb715beb.png)

*图 1: CharXiv 评测案例，模型为 Nemotron 3.5 Super VL。引言内容提取自模型的真实思维推理过程。*

> *Figure 1. CharXiv, Nemotron 3.5 Super VL. Quotes are from the model's reasoning.*

**失效模式剖析**：*当客观事实证据无法得出确切结论时，模型会偷偷借用基准测试答题惯例中的先验偏见来作答*。例如盲目坚信“凡是题目必有答案，必定在已有标签中对应一个正确项”，或是暗自认定“第一个选项往往是对的”。

> **The failure mode.** *When the evidence gives no clean answer, the model substitutes an assumed bias from answer conventions in benchmarks*: e.g. every question should have an answer among the labels that is correct, the first option is usually the right answer.

**实际破坏力**：在 BabyVision 评测中，这一失效模式能够解释 26% 的错误；在 CharXiv 中占到了 21%；在 ChartQA Pro 中也占到了 12%。

> **Its impact.** It explains 26% of BabyVision failures, 21% on CharXiv and 12% on ChartQA Pro.

**针对性改进方案**：模型的视觉感知能力完全没有问题，但它在先前的训练中被潜移默化地灌输了“图表问题绝对必有解”的思维定势。我们推测这是因为图表问答的训练语料中极少出现“无”或“无法确定”之类的样本。因此，补充那些答案包含“无”或“无法推断”的数据，训练模型掌握适时放弃并如实拒答的能力，才能从源头上精准根治这种顽疾；盲目灌入更多常规图表数据则无济于事。

> **What can be improved?** The model “sees” fine, but it has learned that chart questions always have an answer. We suspect because chart-QA training data rarely says "none" or "cannot tell". Data whose answers include "none", "cannot tell" teaching the model how to abstain can target the habit more directly. More chart data of the usual kind would not.

### 案例 2：凭空臆造任务从未要求的规则

> ### **Example 2: inventing a rule the task never stated**

**具体发生了什么？** DeepSWE 基准测试要求编程智能体在真实的开源代码仓库中实现特定的功能需求。在该任务中，GLM-5.3 被要求为某种脚本语言实现修改字符串中单个字符的功能。读取操作 `s[-1]` 可以正常返回最后一个字符。然而，智能体却擅自主观臆断：负数下标在赋值/写入操作中是严格禁止的，并将这一认知机械地照搬自数组规则 (步骤 1)。在这一脑补假设的驱使下，它甚至主动删除了自己此前编写的正确测试用例 (步骤 3)，最终在评测系统的隐藏测试中恰恰挂在了这个用例上。

> **What happened?** DeepSWE gives coding agents feature requests in real repositories. Here, GLM-5.3 is instructed to let a scripting language change one character of a string. Reading s[-1] returns the last character. However, the agent makes an assumption that negative positions are forbidden for assignment/writing, copying this rule from arrays (Step 1). Based on this assumption, it then deletes its own test (Step 3), and fails the hidden test on exactly that test case.

![fig2](./images/f58a03443c31.png)

*图 2: DeepSWE v1.1 评测案例，智能体为 GLM-5.3。引文摘录自智能体的内部推理轨迹。*

> *Figure 2. DeepSWE v1.1, GLM-5.3. Quotes are from the agent's reasoning.*

**失效模式剖析**：当任务规范 (Specification) 存在表述留白或未明确界定时，智能体会自行脑补出一套更加严苛的规则，这些规则往往东拼西凑自周边的代码片段或已有常识；更严重的是，智能体会顽固捍卫这一凭空捏造的假设，甚至对反面证据与自己亲自编写的测试视而不见。

> **The failure mode.** When the specification is not present, the agent fills the gap with a stricter rule of its own, often borrowed from nearby code or knowledge, and defends it against contrary evidence, even its own tests.

**实际破坏力**：在 DeepSWE 基准评测中，这种现象是导致智能体折戟的头号或二号元凶。在 GLM-5.3 的 35 次失败中有 9 次由其导致；Kimi K3 的 47 次失败中有 10 次；Qwen 3.8 的 48 次失败中同样占了 10 次。令人惊异的是，Kimi K3 在同一个任务中竟然凭空捏造出了完全相同的虚假规则。

> **Its impact.** It is the first or second most common cause of failure on DeepSWE for GLM-5.3 (9 of 35 failures), Kimi K3 (10 of 47) and Qwen 3.8 (10 of 48). Kimi K3 invented exactly the same rule on the same task.

**针对性改进方案**：智能体其实曾两次触碰到了正确答案——无论是在字符串读取行为的实现中，还是在它自己写的初版测试里，但它最终却通过一通自我说服亲手毁掉了正确答案。因此，训练策略应当刻意引入带有模糊规范的任务，利用隐藏测试奖励智能体与现有代码规范保持一致的行为；同时在强化学习 (Reinforcement Learning, RL) 机制中，应当严厉惩罚无正当理由删除失败测试的行为，降低甚至清零其探索奖励。

> **What can be improved?** The agent had the right answer twice, in the read behavior and in its own test, and talked itself out of it. Training tasks with deliberate specification gaps, whose hidden tests reward consistency with existing code. Deleting a failing test should also require a justification and earn little or no RL reward.

---

## 怎样才算一个优秀的“失效模式”定义？

> ## **What makes a good failure mode definition?**

* **能够合理解释相当比例的失败案例**：例如前文提到的“答题惯性偏差”，单凭这一项就能合理解释 CharXiv 基准中 21% 的失败原因。
* **定义严谨清晰且无歧义**：人类评审专家在判断该错误是否发生时能够达成高度共识，且该模式与其他失效模式之间边界分明、互不重叠。
* **能够直接启发后续改进思路**：正如上面两个案例所展示的那样，一旦定位到失效模式，开发者立刻就能获得明确的优化抓手。

> * **It explains a meaningful share of failures.** Answer convention biases explain 21% of CharXiv failures.  
> * **Its definition is unambiguous.** Reviewers agree when it happened, and it does not overlap other modes.  
> * **It suggests ideas on what to do next,** as both examples show.

接下来，我们将详细阐述如何围绕这三个核心维度进行系统评估与量化测算。不过在此之前，让我们先来揭开 AutoFA 的底层工作原理。

> Next, we describe how we evaluate and estimate through these axes. But first, let’s understand how AutoFA works.

### AutoFA 是如何运转的

> ### **How AutoFA works**

AutoFA 通过两副互为补充的“分析透镜”来全方位审视评测运行轨迹。

> AutoFA analyzes evaluation runs through two complementary lenses.

**自顶向下的分类学归纳 (Top-down taxonomy classification)** 覆盖了已知存在的各类常见失效模式。系统内置的智能体评判员 (Agentic Judge) 会对照一套既定的分类学标准，为每一次失败尝试分配一个根本原因，并明确划定责任主体：到底是大模型本身、评测脚手架，还是任务定义及其判题器 (Grader) 出了问题。每一次归因裁定都严格立足于事实依据：评判员会摘录推导轨迹中的关键事件以及判题器的输出作为佐证；当现有证据不足以支撑结论时保持克制弃权；并能敏锐标记出超出既有分类学范畴的异常案例。随后，二次复审通道会重新校验每一次裁决，进而决定是予以确认、修正还是推翻撤回。我们以 Scale AI 在论文《[模型还是脚手架？面向智能体失效定位的交互中心分类学 (Model or Harness? An Interaction-Centric Taxonomy for Localizing Agent Failures)](https://arxiv.org/abs/2607.28802)》中提出的分类法与规范定义作为起步基石，并在跨模型与跨基准的自底向上迭代挖掘中，持续将捕获的新型失效模式融入这套分类学框架（后文我们将对此展开详述）。

> **Top-down taxonomy classification** covers already known failure modes. An agentic judge gives each failed attempt one primary cause from a fixed taxonomy and names who is at fault: the model, the harness, or the task and its grader. Each classification is grounded in evidence: the judge cites supporting trace events and grader outputs, abstains when the evidence is insufficient, and flags failures that fall outside the existing taxonomy. A second review pass validates each classification and can confirm, revise, or withdraw it. We adopted the taxonomy and definitions introduced in Scale AI's [Model or Harness? An Interaction-Centric Taxonomy for Localizing Agent Failures](https://arxiv.org/abs/2607.28802) as a starting point and and progressively expanded the taxonomy with new failure modes uncovered through iterative bottom-up analysis across models and benchmarks, as we illustrate later in this post.

**自底向上的故障发现机制 (Bottom-up failure discovery)** 则专门负责探寻那些未知的“隐形雷区”——即分类学尚未命名的全新失效模式，这些问题往往高度特定于某款模型或某个特定基准。该机制依托一个全自动的研究闭环运行：一个专门的代码编写智能体深入剖析运行轨迹，提出关于周期性失败机理的假设，并将其编写落地为可复用的 Python 检测器代码（通常结合基于大语言模型的分类器实现）。随后系统对这些检测器进行全面性能评测（详见后文评测方法），并根据结果反哺、迭代修正最初的假设。最终，只有那些能够稳定可靠识别人为假设的失效机理、且能够合理解释足够多失败案例的高质量检测器，才会被采纳并沉淀至最终的诊断报告中。

> **Bottom-up failure discovery** finds the unknown unknowns i.e., failure modes the taxonomy does not name yet, often specific to one model or benchmark. It operates through an auto research loop in which a coding agent analyzes traces, hypothesizes recurring failure mechanisms, and implements them as reusable Python detectors, often leveraging an LLM-based classifier. Detectors are evaluated (see evaluation below), and hypotheses are iteratively refined based on the results. Only detectors that reliably identify the intended failure mode and explain a meaningful share of observed failures are included in the final report.

![fig3](./images/499bdf464232.png)

*图 3: AutoFA 解析评测运行轨迹的完整流程架构。*

> *Figure 3. How AutoFA analyzes evaluation runs.*

这两副透镜相辅相成，互为补充。分类学为每一次失败分配唯一确定的标签，且能够层层回溯至模型最早期那次致命的、导致其彻底无法翻盘的关键错误，因此所有分类的占比总和严格等于 100%，能够跨越不同模型和基准测试进行直观横向对比。与此相对，自底向上的探索机制则产出模块化、可复现的代码检测器，这些检测器不仅能作用于失败用例，还能对成功用例进行回扫检测；系统围绕覆盖率 (Coverage)、精确率 (Precision) 与贴合度 (Adherence，即被标记案例是否真的体现了该假设机理) 三大维度对其展开严密评估。更重要的是，正因为这些检测器是以可执行代码的形式固化下来的，同样的检查规则可以直接在后续模型迭代训练出的新检查点 (Checkpoints) 上反复运行，从而让研发团队实现对特定失效模式的长期纵向追踪与防回退监控。

> The two lenses produce complementary results. The taxonomy gives every failure exactly one label, traced back to the earliest error the model never recovers from, so the shares add up to 100% and compare directly across models and benchmarks. Bottom-up discovery, by contrast, produces reusable failure detectors that operate on both successful and failed attempts and are evaluated along three dimensions: coverage, precision, and adherence (whether flagged attempts actually exhibit the hypothesized failure mechanism). Because detectors are implemented as executable code, the same checks can be rerun on subsequent model checkpoints, enabling systematic tracking of failure modes over time.

### 两大透镜的相互校验与印证

> ### **The two lenses check each other**

我们首先在四个视觉基准测试上运行了 Scale AI 的分类学体系：包括考察多模态视觉推理的 BabyVision，以及三个图表理解基准 ChartMuseum、CharXiv 和 ChartQA Pro。这套分类给出了相当稳定一致的诊断全景：感知观察层面的问题占据首位，平均有 55% 的失败始于对图像的误读 (图 4)。与此同时，它还揪出了基准测试与判题器自身存在的潜在瑕疵：有 8% 的失败实质上是由于任务设计不当或判题器判定有误造成的。

> We first ran Scale AI's taxonomy on four visual benchmarks: BabyVision, which tests visual reasoning, and three chart benchmarks, ChartMuseum, CharXiv and ChartQA Pro. It gives a consistent map: perception observation issues come first, with 55% of failures on average starting from a misread image (Figure 4). It also identifies potential issues with the benchmarks and graders: 8% are task or grader defects.

![fig4](./images/a4f87549132f.png)

*图 4: 依据 Scale AI 分类法归因得出的各基准测试主要失败根因分布。*

> *Figure 4. Primary cause of failure according to Scale AI's taxonomy, by benchmark.*

Scale AI 的分类法为了实现跨模型与跨基准的通用可比性，在设计上刻意采用了较为宏观宽泛的划分。例如在 BabyVision 基准上，仅仅“观察失败 (Observation failure)”这一个粗颗粒度类别就狂揽了 89% 的错误。尽管这个结果明确指出了模型存在视觉理解偏差，但对于究竟是何种具体机制触发的误判、后续该如何针对性修复，却几乎无法提供有效信息。而自底向上的探索机制则通过深度下钻推理轨迹、敏锐归纳重复出现的故障机制、并将其封装为可检验的检测器，提供了粒度更细、更具可操作性的诊断视图。在 BabyVision 上，它成功解构出了几种各不相同的具象感知失效模式：无中生有地脑补图像中并不存在的空间布局或物理结构 (例如 `invented_grid_structure`)、错误估算数量与尺寸维度 (例如 `overestimates_cube_stack_heights`)，以及凭空幻视 (Hallucination) 物体或其特定属性。

> Scale AI's taxonomy is intentionally broad, enabling consistent comparisons across models and benchmarks. On BabyVision, a single category, Observation failure, accounts for 89% of failures. While this tells us that the model misinterprets visual information, it reveals little about the underlying mechanisms or how to address them. Bottom-up discovery provides a more fine-grained, actionable view by analyzing traces, identifying recurring failure mechanisms, and operationalizing them as testable detectors. On BabyVision, it uncovered several distinct perceptual failure modes: hallucinating spatial layouts or structures absent from the image (e.g., `invented_grid_structure`), misestimating quantities and dimensions (e.g., `overestimates_cube_stack_heights`), and hallucinating objects or their attributes.

这种自底向上的探索方式还成功捕捉到了前文案例 1 中描述的失效模式——模型过度依赖基准测试答题惯性的假设偏见 (`answer_convention_overrides_evidence`)。最初的粗粒度分类法固然是一个极佳的切入点，但它在 CharXiv 上把绝大多数错误粗暴地归拢到了“观察失败”这一箩筐里 (占比高达 58%)。而 AutoFA 的自动发现机制则进一步给出了极具针对性的改进建议：模型的优化应当精准定向于扩充包含拒答、以“无”为答案的训练样本，或者大量引入针对布局细节、数值量化与物体组合关系的 `<问题, 答案>` 对。

> This type of bottom-up discovery also identified the failure mode described in Example 1, the model over relying on an assumed bias from answer conventions in benchmarks (`answer_convention_overrides_evidence`). While the initial taxonomy was a good starting point, it put most observation failures into one bucket for CharXiv (58%). Auto discovery instead informs that model improvement can specifically start from additional training data that teaches the model how to abstain and answer with none, or bringing <question, answer> pairs that ask for layout detail, quantification, and object composition.

### 持续动态演进的分类学体系

> ### **A taxonomy that keeps evolving**

紧接着，我们将这些探索成果固化为系统性、持久化的全新失效模式。AutoFA 的分类学第 1 版总共扩充了 13 种新模式：其中 5 种专门精准定义了模型在视觉上究竟看错了什么 (包括空间布局或结构、物体或属性、数量或对应关系、文本内容、视觉联想关联)，6 种细分了推理层面的逻辑缺陷，还有 2 种揭示了判题系统的内在缺陷 (参考答案本身有误、或者合法的等价答案被判题器误杀)。

> We then turned these findings into new and persistent failure modes. AutoFA's taxonomy version 1 adds 13: five that name what was misread (layout or structure, object or attribute, quantity or relation, text, visual association), six that split reasoning failures, and two grader faults (incorrect reference, valid equivalent answer rejected).

面对同一批失败案例 (图 5)，第 1 版分类学成功将 BabyVision 中原先一团模糊的“观察错误”宏观大类 (原占 89%) 拆解为极其具体清晰的微观机理：空间布局与结构误读占 43%、物体或属性识别错误占 31%、数量关系误估占 11%。与此形成鲜明对照的是，CharXiv 最为致命的失效模式主要集中在数量关系层面的认知障碍 (占 38%)，这意味着二者在后续模型优化路径上的优先级应当截然不同。此外，更精细的分类体系还直接揭示了基准测试本身的硬伤：在 CharXiv 的失败案例中，竟有整整 11% 的错误并非模型能力不济，而是由于评测数据集自身的参考答案有误所造成的！

> On the same set of failures (Figure 5), version 1 decomposes BabyVision’s broad observation error category (89%) into more specific failure modes: misinterpretation of layout or structure (43%), objects or attributes (31%), and quantities (11%). In contrast, CharXiv’s most prevalent failure mode involves quantities (38%), suggesting a different remediation priority. The fine-grained taxonomy also reveals flaws in the benchmark itself: 11% of CharXiv’s failures are attributable to incorrect reference answers rather than model errors.

![fig5](./images/fffb8dcbb67f.png)

*图 5: 针对 Nemotron 3.5 Super VL 的同一组评测失败用例，分别使用 Scale AI 原始分类法 (优化前) 与 AutoFA 第 1 版分类法 (优化后) 的标注对比。*

> *Figure 5. The same failed attempts by Nemotron 3.5 Super VL, labeled with Scale AI's taxonomy (before) and AutoFA's version 1 (after).*

如果您在自己的评测实践中，也发现了这套分类学尚未覆盖的新型失效模式？欢迎提交 [GitHub issue](https://github.com/NVIDIA/AutoFA/issues/new?template=failure_mode_proposal.yml)，附上详细描述与典型复现轨迹！

> Seen a failure mode the taxonomy misses in your evals? Open a [GitHub issue](https://github.com/NVIDIA/AutoFA/issues/new?template=failure_mode_proposal.yml) with a description and example traces.

---

## 我们如何评估 AutoFA 的有效性

> ## **How we evaluate AutoFA**

我们以基准测试本身的通过/失败判定作为基准真值 (Ground Truth)，围绕三大关键指标对每一个失效模式检测器进行量化打分：

> We score every failure mode detector on three measures, using the benchmark's own pass/fail outcome as ground truth:

* **精确率 (Precision)**：被检测器标记的案例中实际发生失败的比例；该指标统一定标缩放至 30% 的基础失败率，以确保不同失败率的基准测试之间能够实现公平横向对比。
* **覆盖率 (Coverage)**：该检测器成功标记出的失败案例占总失败案例的比例。
* **贴合度 (Adherence)**：在抽样样本中由大模型评判员进行复核时，被标记案例真正符合所宣称失效机理的比例。

> * **Precision:** the share of flagged attempts that failed, rescaled to a 30% failure rate so benchmarks with different failure rates compare fairly.  
> * **Coverage:** the share of failed attempts the detector flags.  
> * **Adherence:** the share of flagged attempts that show the claimed behavior, checked by an LLM judge on a sample.

我们将 AutoFA 与一个初始基准线进行了严密对比——该基准线是一个单次直出 (One-pass) 的编程智能体，在相同的评估标准、分类器和评判员配置下，直接针对同一批失败案例一次性生成检测器。实验表明，AutoFA 挖掘出了 31 个被评为“优秀 (Good)”的高价值失效模式，而基准线仅产出 1 个 (图 6，左图)；在贴合度表现上，AutoFA 的归因主张在复审中达到了 78% 至 90% 的契合率，大幅领先基准线的 60% 至 69% (图 6，右图)。贴合度这一指标至关重要，因为如果一个检测器虽然精准圈出了出错的样本，却给出了牛头不对马嘴的错误归因解释，必然会误导工程团队走向南辕北辙的修复死胡同，也会因为失效描述与真实推理轨迹严重脱节而给一线开发者带来巨大困扰。

> We compare AutoFA with a starting baseline, a coding agent that writes detectors for the same failures in one pass, with the same criteria, classifier and judge. AutoFA found 31 Good failure modes to one (Figure 6, Left), and its claims adhered to 78 to 90% of reviewed matches against 60 to 69% (Figure 6, Right). Adherence is crucial because a detector that catches the right attempts with the wrong explanation sends a team after the wrong fix or may create confusion amongst practitioners when the failure mode description does not match the trajectory trace. 

![fig6](./images/b7b83eeacd2e.png)

*图 6: AutoFA 与单次直出智能体基线在 Nemotron 3.5 Super VL 的同一批 4,110 个失败样本上的对比。左图：被评为“优秀 (Good)”的失效模式数量；右图：在抽样校验中大模型评判员确认符合所宣称机理的匹配比例。*

> *Figure 6. AutoFA and a one-pass agent baseline on the same 4,110 failed attempts by Nemotron 3.5 Super VL. Left: failure modes graded Good. Right: sampled matches where an LLM judge found the claimed behavior.*

两者的精确率指标旗鼓相当 (均在 0.75 至 0.97 之间)。但在三项核心指标的几何平均数综合对比中，AutoFA 在每一个基准测试上都实现了全面领跑：在 BabyVision 上达到 0.91 对比 0.61；在 ChartQA Pro 上也取得了 0.63 对比 0.59 的优势——在后者中，由于基准任务本身存在的瑕疵，从模型侧构建的任何检测器上限都受到了压制。

> Precision is similar for both (0.75 to 0.97). On the geometric mean of the three measures, AutoFA leads on every benchmark, from 0.91 against 0.61 on BabyVision to 0.63 against 0.59 on ChartQA Pro, where task defects cap any model-side detector. 

除了在各个基准上单独运行评估外，我们还将这四个基准测试聚合在一起，对同一批 4,110 个失败样本进行了单次混合联合测试。在几何平均综合分上，两者打成了平手 (均为 0.75)，但深层原因却大相径庭。基准线凭借 5 个覆盖面极其宽泛的粗糙检测器捕捉到了更多失败 (覆盖率 63% 对比 53%)，而 AutoFA 的检测器在人工复审中则经受住了严苛考验 (贴合度高达 0.88 对比 0.75)，并且产出了 7 个评级为“优秀”的失效模式，而基准线此项得分为 0。这场表面上的平局掩盖了本质的分水岭：基准线所圈出的错误样本中，有整整四分之一根本不符合它所宣称的检测机理！

> Besides one run per benchmark, we also ran each method once on all four benchmarks pooled together: a single combined run over the same 4,110 failed attempts. There the two tie on the geometric mean (0.75), but for different reasons. The baseline’s five broad detectors catch more failures (63% against 53%), while AutoFA’s hold up better on review (adherence 0.88 against 0.75) and include 7 Good failure modes to none. The tie hides the difference that matters: a quarter of what the baseline flags is not what its detectors claim

---

## 为团队深度协同而生

> ## **Built for collaboration**

本文展示的失效模式仅仅源自少数几个模型与评测基准。我们深知，当业界团队在评估其他大模型、脚手架与评测任务时，必然会邂逅许多我们尚未窥见的全新机理。因此，AutoFA 在底层架构上就秉持了“站在前人肩膀上”的协同理念，让每一次分析探索都能无缝衔接前序成果，无论最初是由谁发起的。

> The failure modes in this post come from a handful of models and benchmarks. Every team evaluating other models, harnesses and benchmarks will find mechanisms we haven't seen. AutoFA is designed so that each analysis builds on the last one, whoever ran it.

* **跨运行周期无缝复用检测器**：检测器在本质上就是一段 Python 源码，因此其生命力远远超出了发现它的单次评测任务。您可以在命令行终端 (CLI) 菜单中通过“从代码库继续 (Continue from Library)”或传入特定运行编号 (Run ID)，直接继承并复用过往的检测器，从而在新训练出的模型检查点上迅速检验某个失效模式是否已被攻克。随着社区反馈不断汇聚，我们计划维护一个针对特定场景的开源检测器库，例如一个能够一举捕获 CharXiv 超过半数失败案例的图表误读检测器。
* **团队协同定夺修复策略**：只有当负责训练数据、奖励模型或评测环境的工程师们共同审视事实证据时，失效模式才能真正转化为生产力。您可以通过执行“`autofa serve`”在本地启动可视化报告服务，将评测轨迹作为在线工作文档共享发布，并为团队成员留下具有针对性的改进批注。
* **共同繁荣分类学知识库**：AutoFA 的第 1 版分类学正是自底向上自动探索的产物。如果您在实际评测中发现了当前分类学遗漏的盲区，欢迎前往 GitHub 提交 [failure-mode-proposal issue](https://github.com/NVIDIA/AutoFA/issues/new?template=failure_mode_proposal.yml)，附带详细问题描述与典型样本轨迹，以便我们将其纳入下一版官方分类树。

> * **Reuse detectors across runs.** Detectors are code, so they outlive the run that found them. Start a new analysis from earlier detectors with “Continue from Library” in the CLI menu, or by passing a run ID, and check whether a failure mode is gone on the next checkpoint. As feedback comes in, we plan to keep an open library of specialized detectors, such as one for CharXiv misreads that catches over half of that benchmark's failures.  
> * **Decide the fix together.** A failure mode becomes useful once the people who own the data, the reward or the harness look at the evidence. Host reports with “`autofa serve`”, publish runs as working documents, and leave notes for teammates on what to act on.  
> * **Grow the taxonomy.** Version 1 came from bottom-up discovery. If your evals show a failure mode it misses, open a [GitHub failure-mode-proposal issue](https://github.com/NVIDIA/AutoFA/issues/new?template=failure_mode_proposal.yml) with a description and example traces so it can be considered for the next version.

想要亲自上手体验？只需克隆代码仓库 [github.com/NVIDIA/AutoFA](http://github.com/NVIDIA/AutoFA)，在 Claude Code 或 Codex 中打开它，让智能体阅读其中的 AGENTS.md 文件，即可立即开启对您评测数据的深度诊断。

> To try it, clone [github.com/NVIDIA/AutoFA](http://github.com/NVIDIA/AutoFA), open it in Claude Code or Codex, and ask the agent to read AGENTS.md and analyze your runs.  

![fig7-autofa-home-menu](./images/6887f9de18f9.png)

*图 7: AutoFA 的命令行主界面交互菜单。*

> *Figure 7. AutoFA's home menu.*

---

## 未来演进路线图

> ## **Roadmap**

[这只是 AutoFA 的首次正式亮相](https://github.com/NVIDIA/AutoFA)，我们未来还有许多雄心勃勃的规划正在推进。我们的演进路线包括：

> [This is the first release of AutoFA](https://github.com/NVIDIA/AutoFA), and there is much more we want to build. Our roadmap includes:

* **数据与强化学习归因 (Data and RL attribution)**：建立起失效模式与诱发该模式的底层训练数据及奖励信号之间的精准映射关联，从而使我们能够设计并验证高度靶向的干预方案（正如前文案例 1 与案例 2 中所展示的对策）。
* **面向评测脚手架的专项失效检测 (Harness-specific failure detection)**：持续扩大对评测脚手架自身所引发错误的覆盖面，例如执行被过早意外终止、或在长上下文压缩 (Context Compaction) 过程中发生关键信息丢失等工程问题。
* **能力维度的深度失效归因 (Capability-level failure analysis)**：将失效模式映射归纳至具体的核心能力维度上，以解答类似“在浏览器与网络交互任务中，最主要的失败机理是什么？”这样的深层课题。
* **社区驱动的分类学扩充生态 (Community-driven taxonomy expansion)**：建立端到端的开源贡献与准入机制，让广大开发者与研究者不仅能够提议和验证新型失效模式，还能将经过实践检验的复用检测器无缝集成至官方分类树中。
* **发布公开模型失效分析报告 (Open failure analysis reports)**：定期向更广泛的开源研究社区公开针对主流开源大模型的系统性深度故障分析报告。

> * **Data and RL attribution:** Connecting failure modes to the training data and reward signals that contribute to them, enabling us to design and validate targeted interventions like those suggested in Examples 1 and 2.  
> * **Harness-specific failure detection:** Expanding our coverage of failures originating from the harness, such as premature execution termination or information loss during context compaction.  
> * **Capability-level failure analysis:** Mapping failure modes to specific capabilities to answer questions such as: What are the predominant failure mechanisms in browser and web tasks?  
> * **Community-driven taxonomy expansion:** Establishing an end-to-end contribution workflow that enables the community to propose, validate, and integrate new failure modes into the taxonomy alongside their reusable detectors.  
> * **Open failure analysis reports:** Sharing systematic failure analyses of open models with the broader research community.

基准测试仍将继续为我们量化大模型的整体性能水位。而 AutoFA 的终极使命，则是以足够精细透彻的颗粒度，全面揭示模型失败背后的机理，为下一次训练与数据构建指明清晰的方向。

> Benchmarks will continue to tell us how well models perform. AutoFA's goal is to explain why they fail, at a level of granularity that informs what to train next.

---

*由衷感谢所有富有耐心向我们反馈意见并参与早期试点体验的用户：Pascal Berard, Grzegorz Chlebus, Ricardo Da Silveira Cabral, Alessio Devoto, Ellie Evans, Zoe Faul, Paul Furgale, Harshil Kotamreddy, Frederic Lafrance, Gosia Lazuka, Linda Liu, Giulio Lovisotto, Elisa Martinez Abad, James Nolan, Jesse Oliver, Aalhad Patankar, Krzysztof Pawelec, Wahidur Rahman, Riccardo Roveri 以及 Velen Wu！*

> *Thank you to all the early users who had the patience to send feedback and pilot with us: Pascal Berard, Grzegorz Chlebus, Ricardo Da Silveira Cabral, Alessio Devoto, Ellie Evans, Zoe Faul, Paul Furgale, Harshil Kotamreddy, Frederic Lafrance, Gosia Lazuka, Linda Liu, Giulio Lovisotto, Elisa Martinez Abad, James Nolan, Jesse Oliver, Aalhad Patankar, Krzysztof Pawelec, Wahidur Rahman, Riccardo Roveri, and Velen Wu!*
