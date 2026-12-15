---
authors:
  - aitoboxrobot
categories:
  - 产品发布
date: 2026-12-16
hide:
  - navigation
tags:
  - 表格基础模型
  - 大语言模型
  - 上下文学习
  - NVIDIA
  - 多模态
title: "NVIDIA 发布 Kumo-Labs TLP 模型：为大语言模型引入表格上下文学习能力"
---

# NVIDIA 发布 Kumo-Labs TLP 模型：为大语言模型引入表格上下文学习能力

> # NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs

**发布日期：** 2026 年 12 月 15 日  
**作者：** Vid Kocijan, Abdullah Alchihabi, Aaron Zolnai-Lucas, Myunghwan Kim, Matthias Fey, Joshua Przybylko, Isabel Hulseman, Jure Leskovec (NVIDIA / Stanford InfoLab)  

> **Published:** December 15, 2026  
> **Authors:** Vid Kocijan, Abdullah Alchihabi, Aaron Zolnai-Lucas, Myunghwan Kim, Matthias Fey, Joshua Przybylko, Isabel Hulseman, Jure Leskovec (NVIDIA / Stanford InfoLab)

### 文章背景与核心概要

企业日常运营中的海量核心数据都存储在结构化表格里，但大语言模型直接读取表格时，往往不得不把一行行数据“文本化”铺开，不仅瞬间撑爆上下文窗口，还容易丢失表格结构与业务语义之间的深层关联。为此，NVIDIA 联合 Stanford InfoLab 正式发布并开源了 **Kumo-Labs TLP** (Tabular Language Prediction) 模型，创造性地将结构化表格作为一种原生“多模态”输入，像视觉语言模型处理图像一样，把表格基础模型提取的数据表征直接映射到语言模型的 Token 空间中。凭借这一架构以及基于世界知识结构因果模型 (WorldSCM) 构建的纯合成对齐训练语料，TLP 仅用几个投影 Token 就能高度浓缩原本需要两千多万文本 Token 才能装下的超大规模表格，同时还能无缝融合自然语言列描述与业务规则。在 31 个主流表格基准测试中，Kumo-Labs TLP 在极少样本场景下大幅超越单一模型，并在极限上下文规模下实现了比原生语言模型快 15 倍的推理速度，为金融风控、医疗记录等企业级表格预测任务提供了开箱即用的开源商业化新方案。

---

## 执行摘要

> ## Executive Summary

NVIDIA 正式推出了 **Kumo-Labs 表格语言预测模型** (Tabular Language Prediction, TLP)。这是一款全新的多模态 (Multimodal) 大语言模型 (Large Language Model, LLM)，成功在表格基础模型 (Tabular Foundation Model, TFM) 与 LLM 之间架起了一座桥梁。通过将结构化表格与丰富的文本描述一同作为原生输入模态，TLP 为表格数据解锁了强大的上下文学习 (In-Context Learning, ICL) 能力。该模型完全基于合成数据完成预训练，并依托采用 OpenMDW-1.1 许可证的开源代码库构建，一举攻克了传统 LLM 在处理企业运营数据集时面临的上下文窗口受限与语义推理难题。

> NVIDIA has introduced the **Kumo-Labs Tabular Language Prediction (TLP)** model, a novel multimodal large language model that bridges the gap between tabular foundation models (TFMs) and Large Language Models (LLMs). By treating structured tables as a native input modality alongside rich textual descriptions, TLP unlocks powerful in-context learning for tabular data. Pre-trained exclusively on synthetic data and built upon the open-source library under the OpenMDW-1.1 license, this model solves key context-window and semantic reasoning challenges that traditionally hinder LLMs when processing operational datasets.

---

## 核心亮点 (TL;DR)

> ## Highlights (TL;DR)

* **多模态架构：** 采用 NVIDIA Kumo Tabular (一种 TFM 编码器) 读取表格数据，并将其直接映射到 LLM 的 Token 嵌入空间中。
* **文本增强引导：** 支持接收自然语言编写的数据列描述和任务定义，让领域专业知识能够直接指导模型预测，大幅减少所需的示例行数量。
* **极致的上下文效率：** 能够轻松处理大到无法序列化为纯文本的表格。例如，一张包含 71,000 行的表格若转为纯文本大约需要 2,100 万个 Token，而 TLP 只需几个投影 Token 就能将其高度浓缩。
* **开源发布：** 采用 OpenMDW-1.1 许可证发布，支持商业用途。
  * **模型代码：** [GitHub - NVIDIA/structured-data-models](https://github.com/NVIDIA/structured-data-models)
  * **模型权重：** [Hugging Face - NVIDIA/Kumo-Labs-Tabular-Language-Predictor](https://huggingface.co/nvidia/Kumo-Labs-Tabular-Language-Predictor)

> * **Multimodal Architecture:** Uses NVIDIA Kumo Tabular (a TFM encoder) to ingest tables and maps them directly into an LLM's token embedding space.
> * **Text-Enhanced Guidance:** Accepts natural language column descriptions and task definitions, helping domain-specific knowledge guide predictions and reducing the number of example rows needed.
> * **Context Efficiency:** Handles tables far too large to serialize as text. For instance, a 71,000-row table would take ~21 million text tokens, but TLP condenses it into a handful of projection tokens.
> * **Open-Source Release:** Available under the OpenMDW-1.1 license for commercial use.
>   * **Model Code:** [GitHub - NVIDIA/structured-data-models](https://github.com/NVIDIA/structured-data-models)
>   * **Model Weights:** [Hugging Face - NVIDIA/Kumo-Labs-Tabular-Language-Predictor](https://huggingface.co/nvidia/Kumo-Labs-Tabular-Language-Predictor)

---

## 为什么表格数据能为大语言模型解锁全新能力？

> ## Why Tabular Data Unlocks New Capabilities for LLMs

现实世界中的大量运营数据都存储在表格里，比如支付流水、保险理赔、商品订单以及患者病历。要基于这些数据进行准确预测，往往离不开表格之外的背景知识。举个例子，一名反欺诈分析师在查看某个新商户的 4 笔已标注交易记录时，脑海中其实还掌握着每个字段的具体含义、哪些模式意味着欺诈风险，以及银行上周刚刚调整过哪条风控规则。

> Much of the world's operational data lives in tables: payments, claims, orders, and patient records. Making predictions from this data often depends on knowledge that sits outside the table. For example, a fraud analyst looking at four labeled payments from a new merchant also knows what each field records, which patterns signal fraud, and which rule the bank changed last week.

尽管表格形式的运营数据无处不在，但 LLM 在对大型表格进行推理时却举步维艰。为了把表格喂给 LLM，必须先将每一行数据“文本化”，也就是转换成纯文本格式。这一过程不仅会模糊原有的表格结构，还会迅速耗尽上下文窗口。虽然让 AI 智能体 (AI Agent) 调用数据分析库的方案在单次分析中颇有成效，但面对批量预测任务时却很难扩展。不过，只要给出少量示例，LLM 就已经证明了自己是极其出色的上下文学习者与预测者。借助文本输入，领域专家可以直接把专业知识写进提示词 (Prompt) 中；而在过去，数据科学家必须针对每一个具体场景，费尽周折地把这些经验转化为模型假设或人工特征。

> Despite the abundance of tabular operational data, LLMs struggle to reason over large tables. To ingest tabular data, rows must be “textified,” that is, converted into text format. This process can obscure structure and quickly consume the context window. Agentic approaches that call analysis libraries can be effective, but do not scale well to batched predictions. With a small number of examples, however, LLMs have proven to be strong in-context learners and predictors. Text inputs allow domain experts to express their knowledge directly in prompts. Previously, data scientists would have needed to translate that knowledge into model assumptions or features for each use case. 

另一方面，TFM 正在重塑表格数据科学领域的格局，就像当年 LLM 彻底改变自然语言处理领域一样。当 TFM 能够开箱即用，并在性能上追平甚至超越针对特定任务专门训练的模型时，人们就不再需要从零开始训练模型和设计繁琐的特征工程了。

> Separately, TFMs have changed the landscape of tabular data science, much as LLMs have changed natural language processing. When TFMs match or surpass the performance of task-specific models out of the box, they can reduce the need for training and feature engineering from scratch. 

于是，一个非常自然的问题浮出水面：我们能否把 TFM 与 LLM 的各自优势强强联合起来呢？Kumo-Labs TLP 给出的正是这个问题的答案。

> A natural question arises: Can we combine the advantages of TFMs with those of LLMs? Kumo-Labs TLP answers precisely this question.

---

## Kumo-Labs TLP 的工作原理

> ## How Kumo-Labs TLP Works

受到 LLaVA 等视觉语言模型 (Vision-Language Model, VLM) 的启发，Kumo-Labs TLP 将表格视为 LLM 的一种全新输入模态。具体而言，由 TFM 同时读取带有标签的历史样本行和当前待预测的查询行——在我们公开发布的模型中，TFM 采用的是 NVIDIA KumoTabular 模型，而 LLM 则采用了 NVIDIA Nemotron 3 Nano。随后，一个经过训练的小型投影器 (Projector) 会将 TFM 对查询行提取的表征，直接映射为 LLM Token 嵌入空间中的几个 Token。无论 TFM 实际读取了多少行表格数据，这些映射后的 Token 在 LLM 上下文中占据的长度始终保持不变。这使得 Kumo-Labs TLP 能够从大到无法序列化为文本的表格中学习：在我们的耗时测试中，一张包含 71,000 行的表格若转为纯文本将消耗超过 2,100 万个 Token，这大约是 Nemotron 3 Nano 的 262K Token 上下文窗口的 80 倍，也是本文撰写时最前沿 LLM 上下文窗口的 20 倍。

> Inspired by vision-language models (VLMs) such as LLaVA, Kumo-Labs TLP treats a table as a new input modality for an LLM. A TFM reads the labeled rows together with the query row. Our published model uses the NVIDIA KumoTabular model as the TFM and NVIDIA Nemotron 3 Nano as the LLM. A small, trained projector then maps the TFM's representation of the query into the LLM's token embedding space as a handful of tokens. These tokens take up the same portion of the LLM's context regardless of how many rows the TFM reads. This lets Kumo-Labs TLP learn from tables far too large to serialize: the 71,000-row table in our timing tests would take over 21 million tokens as text, about 80x the 262K-token context window of Nemotron 3 Nano and 20x the context window of frontier LLMs at the time of writing.

提示词的其余部分则由普通的文本构成：

> The rest of the prompt is ordinary text:

* 数据表的整体描述；
* 每一列的名称与说明备注；
* 当前查询行的具体数值；
* 目标类别列表，其中每个类别都对应一个答案字母。

> * the table description;
> * each column's name and notes;
> * the query's values;
> * the list of classes, each mapped to an answer letter.

LLM 只需输出单个字母作为回答，而模型在这些候选字母上的输出概率分布，就直接构成了 TLP 对各个类别的预测概率。

> The LLM answers with a single letter, and its probabilities over those letters become TLP's class probabilities.

![architecture_nvidia_encoder](./images/ff94a30c1b00.png)

在训练阶段，TFM 和 LLM 均采用低秩适配器 (Low-Rank Adapter, LoRA) 进行微调 (Fine-tuning)，而投影器则进行全参数训练。此外，Kumo-Labs TLP 还学习了一组跨表共享的软提示词 (Soft Prompt) Token：在表格描述之后插入 4 个，在每一列信息之后也各自插入 4 个。训练语料库将表格与表描述、研究发现及标注规则配对组合，以此教会模型如何权衡“表格行中的统计证据”与“外部提供的文本信息”，甚至学会在何时应当让文本规则覆盖数据本身的规律。

> During training, both the TFM and the LLM are fine-tuned with low-rank adapters (LoRA), while the projectors are trained in full. Kumo-Labs TLP also learns soft prompt tokens shared across tables: four after the table description and four after each column. The training corpus pairs tables with descriptions, study findings, and labeling rules to teach the model how to weigh evidence from the rows against the supplied text, including when that text should override patterns in the data.

---

## Kumo-Labs TLP 是如何训练的？

> ## How Kumo-Labs TLP was Trained

为了获得最佳效果，必须对 LLM 和 Kumo-Labs TFM 进行联合训练，让二者学会协同工作。通常情况下，LLM 很少接触需要做表格统计分析的训练数据，而 TFM 在训练时接触的数据又往往剥离了语义信息。为了将这两类模型的能力对齐，我们专门构建了一套合成对齐语料库。

> For best results, the LLM and Kumo-Labs TFM need to be trained to work together. LLMs are usually not trained on data that requires statistical analysis of tabular data, while TFMs are trained on data stripped of semantics. To align the two, we create a synthetic alignment corpus.

![training_nvidia](./images/7642401427e8.png)

与 [Kumo Tabular](https://huggingface.co/blog/nvidia/kumo-tabular) 的训练数据类似，这里的表格数据同样采样自一种*结构因果模型* (Structural Causal Model, SCM)。为了注入真实的语义知识，所有表结构 (Schema) 均由 LLM 编写生成，从而确保引入的变量相关性符合现实世界常识。这与随机生成的 SCM (RandomSCM) 截然不同——由于表结构蕴含了丰富的世界知识，由此诞生了我们专属的新型结构因果模型：WorldSCM。

> Just like the training data for [Kumo Tabular](https://huggingface.co/blog/nvidia/kumo-tabular), data is sampled from a *Structural Causal Model (SCM)*. To add semantic knowledge, the schemas are written by an LLM, ensuring that the introduced correlations reflect world knowledge. This differs from randomly generated SCMs (RandomSCM), as the schemas are world-knowledge-aware, giving raise to our custom type of Structural Causal Models: WorldSCM. 

然而，有价值的上下文并不只藏在列名和类别名称里，绝大多数关键知识往往以用户指令、任务说明和背景文档的形式出现。为此，我们利用 LLM 为每一张生成的训练表格都撰写了详尽的配套描述，并通过多种方式确保描述文本的切题性与含金量：例如向 LLM 开放底层 SCM 结构、提供更大规模的数据样本，或者人为在训练数据与测试数据之间制造标注分布偏移 (Labelling Shift)。在所有这些场景中，描述文本都包含了单靠表格本身无法体现的额外信息，从而训练 Kumo-Labs TLP 学会将表格与文本两大信息源融会贯通。

> However, relevant context is not given only in column and category names. Most relevant knowledge appears as user instructions, task descriptions, and context documentation. Using an LLM, we create a rich description to accompany each generated training table. We achieve relevancy of the description in multiple ways: by giving the LLM access to the SCM or access to a larger data sample, or by artificially introducing a labelling shift between train and test data. In all of these cases, the description text contains information not present in the table alone, training the Kumo-Labs TLP model to combine both sources of information.

我们在超过 100 万条合成样本上对模型进行了 10,000 步的训练；这些合成数据也将在近期连同相关代码一并开源发布。

> We train the model for 10,000 steps on over 1 million generated examples, which will be released soon together with the code.

---

## 性能表现

> ## Performance

我们在 31 个数据集上对 Kumo-Labs TLP 及其底层组件 TFM 和 LLM 进行了对比评测。这些数据集均筛选自 TabArena、BeyondArena 与 STRABLE 这三大主流表格基准测试 (Benchmark)，专门用于评估最多 8 个类别的分类任务，且最高支持 8,192 个上下文样本行。针对其中的每一张表格，我们通过智能体自动构建提示词，依据各基准测试公开的原始资料生成文本描述；这些提示词均在未纳入下文实验的独立保留验证集上进行了优化，以确保预测误差最小化。正如下方的图 (a) 和图 (b) 所示，Kumo-Labs TLP 的分类性能实现了“1 + 1 > 2”的跨越；而在图 (c) 中，我们则评测了随着上下文行数的增加，Kumo-Labs TLP 相比原生 LLM 在推理运行耗时上的表现。

> We evaluated Kumo-Labs TLP against its component TFM and LLM on 31 datasets compiled from those tables from the popular tabular benchmarks TabArena, BeyondArena & STRABLE, which are designed for classification on up to 8 classes, and support up to 8192 context rows. For each of these tables, we agentically created prompts to provide text descriptions grounded in published sources from the benchmarks. Prompts were engineered to minimize prediction error on a held-out validation split not included in the experiments below. In plots (a) and (b) below, we show that Kumo-Labs TLP is a better classifier than the sum of its parts. In plot (c), we measure the inference runtime performance of Kumo-Labs TLP over the LLM as context increases.

![overview_top3_panels](./images/5a78adc2bd85.png)

实验结果显示，在上下文行数较少——即已标注样本行稀缺——的情况下，Kumo-Labs TLP 在二分类受试者工作特征曲线下面积 (AUROC，数值越高越好) 指标上同时超越了单一的 TFM 和 LLM，充分展现出文本知识能够有效“弥补”标注样本不足的威力。举个直观的例子：TLP 仅需 2 行上下文样本就能达到的准确率，单独的 TFM 需要 64 到 256 行样本才能追平。总体而言，在小样本上下文区间内，TLP 的 AUROC 相比 TFM 最高提升了 22%，相比 LLM 提升了 12%。

> We observe that at low context row sizes - i.e., small numbers of labelled rows - Kumo-Labs TLP outperforms both the TFM and LLM on binary classification AUROC (higher is better), showcasing the ability for textual knowledge to ‘substitute’ for the lack of labelled examples. To illustrate this, we note that the TFM required 64-256 context rows to match TLP’s performance on just 2 rows. In general, at low context sizes, TLP improves on AUROC vs. the TFM by up to 22%, and on the LLM by 12%.

当上下文行数不断增多时，原生 LLM 会因超出上下文容量而导致性能急剧滑坡，远远落后于 TFM——这正是表格基础模型大显身手的舞台。在此区间内，Kumo-Labs TLP 始终保持领先，或处于与底层 TFM 误差相当的水平，两者的差距随着样本行数的增加而逐渐缩小。我们推测，当样本量足够庞大时，基准数据集自身的统计规律已经足以涵盖我们通过提示词注入的全部先验信息。

> At higher context sizes, the LLM runs out of context and degrades in performance far below the TFM: this is where tabular foundation models shine. Kumo-Labs TLP stays ahead or within error of its component TFM, with the gap narrowing as the row count increases. We surmise that at high context sizes, the statistical patterns in these benchmark datasets encapsulate everything our engineered prompts do.

在多分类数据集上，我们采用负对数似然 (Negative Log-Likelihood，越低越好) 作为评估指标。实验呈现了相似的趋势，唯一的区别在于原生 LLM 在所有上下文规模下的表现均不及 TFM；即便如此，Kumo-Labs TLP 依然对二者保持着显著优势，仅随着上下文样本量的增长逐渐向 TFM 的水平收敛。

> On multiclass classification datasets, we measure negative log-likelihood (lower is better). Here we see a similar story, except that the LLM performance is below the TFM at every context size; nevertheless, Kumo-Labs TLP holds a significant advantage over both, narrowing against the TFM as context size increases.

最后，我们对比了 Kumo-Labs TLP 与其两大组件模型的推理耗时 (越低越好，纵轴采用对数坐标)。由于 TFM 本身就是 Kumo-Labs TLP 架构的子模块，因此 TFM 的耗时构成了严格的性能下界。在样本行数较少时，LLM 的前向传播主导了整体推理耗时；但由于 Kumo-Labs TLP 的提示词长度完全不随表格行数增加而膨胀，其耗时几乎维持在恒定水平，直到样本规模扩大到由 TFM 计算主导时，曲线才逐渐贴近 TFM 的耗时。在原生 LLM 尚能勉强运行的最大上下文规模下，Kumo-Labs TLP 的推理速度比 LLM 快了足足 15 倍。

> Finally, we compare runtimes of Kumo-Labs TLP vs. its components (lower is better, with a log-scale on the y-axis). The TFM runtime is a strict lower bound, since it is a subsection of the Kumo-Labs TLP architecture. At low numbers of rows, the LLM forward-pass dominates inference runtime cost, but since Kumo-Labs TLP’s prompt length does not increase with row count, it stays roughly constant before approaching the TFM’s inference runtime as that starts to dominate at higher context sizes. At the largest context size where the LLM still runs, Kumo-Labs TLP demonstrates 15x faster inference.

---

## 局限性

> ## Limitations

* **任务范围：** Kumo-Labs TLP 目前仅针对分类任务进行过专门训练 (最多支持 10 个目标类别)。
* **文本依赖：** 必须提供高质量的表格描述与列说明文本，才能充分发挥模型的最佳性能。
* **类别覆盖度：** 在训练与核心评测中，TLP 的表格上下文行中均包含每个目标类别至少 1 个示例 (不过针对未见类别的零样本预测研究仍极具前景)。
* **Token 长度限制：** 随表格附带的文本描述依然受限于底层 LLM 的上下文窗口上限 (以 Nemotron 3 Nano 为例，上限为 262k Token)。

> * **Task Scope:** Kumo-Labs TLP is trained exclusively for classification tasks (up to 10 target classes).
> * **Text Dependency:** High-quality text descriptions of the table and columns must be supplied to ensure optimal performance.
> * **Class Representation:** In training and core evaluations, TLP observed at least 1 example of each target class in its tabular context rows (though research into unseen-class prediction remains promising).
> * **Token Constraints:** Accompanying text descriptions remain subject to the underlying LLM's context limit (262k tokens for Nemotron 3 Nano).

---

## 快速上手

> ## Getting Started

Kumo-Labs TLP 通过 NVIDIA 原生 GPU 加速库 `structured-data-models` 运行。该工具库会在首次使用时自动从 Hugging Face 下载模型权重，并全自动包办数据预处理、提示词构造、模型推理以及基准测试等流程。

> Kumo-Labs TLP runs via NVIDIA's GPU-native library, `structured-data-models`. The library downloads the weights from Hugging Face on first use, managing preprocessing, prompt construction, model inference, and benchmarking automatically.

```python
import sdm  # structured-data-models

table = sdm.TableTensor.from_pandas(
    df=df,  # the iris dataset with species in a 'target' column.
    stypes=sdm.infer_stypes(df, overrides={"target": "categorical"}),
    device=device,
)
model = sdm.models.kumo.KumoLabsTLP(device=device)

probs = model(
    x_context=table[:15].drop_columns("target"),
    y_context=table[:15, "target"],
    x_query=table[15:47].drop_columns("target"),
    description="Flower measurements of iris plants",
    column_descriptions={
        "sepal length (cm)": "Length of the sepal in centimeters",
        "sepal width (cm)": "Width of the sepal in centimeters",
        "petal length (cm)": "Length of the petal in centimeters",
        "petal width (cm)": "Width of the petal in centimeters",
        "target": "Iris species",
    }
)
```

---

## 致谢

> ## Acknowledgements

本研究成果由团队与 Stanford InfoLab 的 Vignesh Kothapalli 及 Rishabh Ranjan 合作共同完成，谨向他们在项目中作出的重要贡献致以诚挚谢意。

> This work was co-authored in collaboration with Vignesh Kothapalli and Rishabh Ranjan from Stanford InfoLab. Special thanks are extended to them for their contributions.
