---
authors:
- aitoboxrobot
categories:
- arXiv论文
date: 2026-12-10
hide:
- navigation
tags:
- recall-eval
- funes
- AI 智能体
- 智能体记忆
- 基准测试
- Hugging Face
title: 你的智能体记忆能找回答案吗？Hugging Face 推出 recall-eval
---
# 你的智能体记忆能找回答案吗？Hugging Face 推出 recall-eval

> # Can Your Agent's Memory Find the Answer? Introducing recall-eval

*发布日期：2026 年 12 月 9 日*  
*作者：David Corvoysier (`dacorvo`)*  

> *Published: December 9, 2026*  
> *Author: David Corvoysier (`dacorvo`)*

### 文章背景与核心概要

随着编程领域的 AI 智能体 (AI Agent) 越来越多地承担复杂软件工程任务，如何让它们在跨越多个会话时依然“记得住”此前的工作决策与排查结果，成为记忆工具的核心挑战。然而，LongMemEval 等传统记忆评测基准主要基于普通聊天历史构建，无法反映编程智能体会话中充斥大量工具调用和工具返回结果的真实结构。为此，Hugging Face 正式推出了专为编程智能体记忆评测打造的公开基准测试 (Benchmark) 与数据集 `recall-eval`，涵盖英、中、葡三种语言的 676 道精选问题，并配套提供零依赖评分脚本与单命令行基线工具。文章还以开源记忆工具 `funes` `1.14.0` 为例，详细拆解了混合检索、轮次上下文框定、本地交叉编码器重排以及按内容块类型均分候选池等策略是如何显著突破单消息检索上限的。

---

## 内容提要

> ## Executive Summary

编程智能体 (Coding Agent) 常常只有“金鱼般的记忆”——只要切换会话，此前的上下文就会一扫而空，除非给它们配上一套专门的记忆工具。然而，LongMemEval 这类传统基准测试依赖的是常规聊天记录，难以刻画编程智能体会话的真实面貌——在编程场景的会话里，绝大部分篇幅其实都是工具调用与工具返回结果。

> Coding agents often act like goldfish, losing context between sessions unless equipped with specialized memory tools. Traditional benchmarks like LongMemEval rely on standard chat histories, failing to capture the unique structure of coding agent sessions, which are dominated by tool calls and results.

为了填补这一空白，Hugging Face 推出了专门的数据集与评测框架 `recall-eval`，用于衡量各类记忆工具从真实编程智能体交互记录中精准提取答案的能力。本文将全面介绍该数据集的构成、评分方法、基线验证方案，以及开源记忆工具 **funes** 在该基准上的实测表现。

> To bridge this gap, Hugging Face has introduced `recall-eval`, a specialized dataset and evaluation framework designed to measure how effectively memory tools extract answers from real coding-agent transcripts. This article outlines the dataset's composition, scoring methodologies, baseline validations, and performance results using the open-source memory tool, **funes**.

---

## 引言

> ## Introduction

编程智能体就像健忘的金鱼，而记忆工具正是帮它们在不同会话之间保持工作连贯性的关键。为了打磨我们自己研发的记忆工具 [funes](https://huggingface.co/blog/funes)，我们急需一把靠谱的评测标尺。

> Coding agents are goldfish, and memory tools keep them consistent between sessions. To improve our own, [funes](https://huggingface.co/blog/funes), we needed a benchmark.

[LongMemEval](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) 并不适合这一场景：它脱胎于日常聊天记录，而编程智能体的会话记录里几乎满屏都是工具调用和工具返回结果。

> [LongMemEval](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) was not a good fit: it is built from chat histories, while a coding agent's sessions are mostly tool calls and tool results.

于是，我们构建了 [`huggingface/recall-eval`](https://huggingface.co/datasets/huggingface/recall-eval)——一个专门用来检验记忆工具在真实编程智能体轨迹记录中查找答案能力的评测数据集。该数据集以标准的 Parquet 格式提供 [会话轨迹 (Session Traces)](https://huggingface.co/docs/hub/en/session-traces-format)，附带消息级别的标准答案 (Ground Truth)、零依赖评分器，以及一个 [开箱即用的基线记忆工具](#validating-recall-eval-with-a-one-command-baseline)，方便任何开发者随时评测自己的记忆方案。

> So we built [`huggingface/recall-eval`](https://huggingface.co/datasets/huggingface/recall-eval), a dataset for measuring how well memory tools find answers in real coding-agent transcripts. The dataset includes standard [session traces](https://huggingface.co/docs/hub/en/session-traces-format) in Parquet, message-level ground truth, a zero-dependency scorer and a [baseline memory tool](#validating-recall-eval-with-a-one-command-baseline), so anyone can evaluate their own solution.

---

## 涵盖三种语言的六组编程智能体与对话记录数据集

> ## Six Sets of Coding-Agent and Chat Transcripts in Three Languages

`recall-eval` 数据集一共收录了 676 道问题，横跨英语、中文和葡萄牙语的六个子集：

> The `recall-eval` dataset holds 676 questions across six sets in English, Chinese and Portuguese:

| 子集名称 | 问题数量 | 会话数 | 消息数 | 会话内容说明 |
| :--- | :--- | ---: | ---: | :--- |
| `funes-memory` | 240 (英文) | 139 | 38,703 | 开发 [funes](https://github.com/huggingface/funes) 的真实过程：包含 94 次 Claude Code、38 次 Codex 与 7 次 pi 会话 |
| `thomasmustier-pi-sessions` | 100 (英文) | 715 | 161,068 | 一名开发者跨 16 个项目使用 [pi](https://github.com/badlogic/pi-mono) 的交互记录 |
| `swe-chat` (中文) | 100 (中文) | 635 | 104,646 | 527 次 SWE-chat 会话 (涵盖 Claude Code、OpenCode、Cursor、Codex) 与 108 次 pi-web 会话 |
| `swe-chat` (葡萄牙语) | 36 (葡萄牙语) | 153 | 39,414 | SWE-chat 会话 (涵盖 Claude Code、Gemini CLI) |
| `sharegpt` (英文) | 100 (英文) | 2,000 | 6,738 | 与模型开展的纯编程对话，不包含工具调用 |
| `sharegpt` (中文) | 100 (中文) | 2,000 | 6,738 | 同一批 2,000 段编程对话及 100 道问题的中文对应版本 |

其中四组数据直接取材于 Hugging Face Hub 上公开发布的真实编程智能体运行记录：

* [`huggingface/funes-memory`](https://huggingface.co/datasets/huggingface/funes-memory)
* 16 个 [`thomasmustier/*-sessions`](https://huggingface.co/thomasmustier) 数据集
* [`SALT-NLP/SWE-chat`](https://huggingface.co/datasets/SALT-NLP/SWE-chat) ([Baumann et al., 2026](https://arxiv.org/abs/2604.20779))
* [`woxQAQ/pi-web`](https://huggingface.co/datasets/woxQAQ/pi-web)

> Four of the sets come from real coding-agent transcripts published on the Hub:
> * [`huggingface/funes-memory`](https://huggingface.co/datasets/huggingface/funes-memory)
> * The 16 [`thomasmustier/*-sessions`](https://huggingface.co/thomasmustier) datasets
> * [`SALT-NLP/SWE-chat`](https://huggingface.co/datasets/SALT-NLP/SWE-chat) ([Baumann et al., 2026](https://arxiv.org/abs/2604.20779))
> * [`woxQAQ/pi-web`](https://huggingface.co/datasets/woxQAQ/pi-web)

另外两组 `sharegpt` 子集则来源于 [`shareAI/ShareGPT-Chinese-English-90k`](https://huggingface.co/datasets/shareAI/ShareGPT-Chinese-English-90k)。由于它们不含任何工具调用，且将同一组对话以中英文双语成对呈现，因此正好作为纯粹的常规聊天对照组。

> The two `sharegpt` sets come from [`shareAI/ShareGPT-Chinese-English-90k`](https://huggingface.co/datasets/shareAI/ShareGPT-Chinese-English-90k). Because they contain no tool calls and pair the same chats across two languages, they act as a clean chat control.

`funes-memory`、`sharegpt` 和 `swe-chat` 的轨迹数据直接以 Parquet 文件形式存放在代码仓库中，并采用 Hub 的会话轨迹模式 (`messages`、`tools`、`trace`、`harness`、`sent_at` 以及元数据)。而 `pi-web` 和 `thomasmustier` 的会话则直接读取 Hub 为其源仓库自动生成的 Parquet 转换文件，并在每个子集的 `sessions*.jsonl` 文件中通过版本修订号精确锁定。

> The traces for `funes-memory`, `sharegpt` and `swe-chat` ship directly in the repository as Parquet files in the Hub's session-trace schema (`messages`, `tools`, `trace`, `harness`, `sent_at` and metadata). The `pi-web` and `thomasmustier` sessions are read straight from the Parquet conversions the Hub generates on their source repositories, pinned by revision in each set's `sessions*.jsonl` file.

---

## 不会“泄题”的问题设计

> ## Questions That Don't Give Away the Answer

每道问题都会针对过往工作中的某一件具体事项发问。在编程智能体数据集里，每道题的 `kind` 字段属于以下三类之一：

* `decision`：用户曾明确敲定的某项决策
* `investigation`：用户曾要求智能体排查或调研的事项
* `verdict`：某次测试、构建或基准评测的最终结论

> Each question asks about one thing from past work. On the coding-agent sets, its `kind` is one of:
> * `decision`: a choice the user stated
> * `investigation`: something the user asked the agent to check
> * `verdict`: the outcome of a test, build or benchmark

下面是 `thomasmustier-pi-sessions/questions.jsonl` 文件中的第一条数据示例：

> Here is the first entry in `thomasmustier-pi-sessions/questions.jsonl`:

```json
{
  "id": "t001",
  "kind": "investigation",
  "question": "Once reasoning traces became clickable, what did the defensiveness and verbosity review of pine-of-glass PR #108 call its biggest remaining problem?",
  "gold": [
    {"session_id": "01a07c52-130c-769d-bafe-dae209dd616d", "message": 341}
  ],
  "quote": "Reviewed revision `801c841`. There are still useful cuts; the biggest remaining issue is test realism, not comments. No changes made. ### Findings 1. **The streaming test updates an already-completed call.** `tests/contract/pi-traceline-click.test.ts:118–122` creates `b` with a final result, then su"
}
```

在这条记录中，`gold` 指向第 341 条消息——虽然这条消息里藏着正确答案，但它本身却只字未提 `pine-of-glass`、`PR #108`、`clickable`、`defensiveness` 或 `verbosity` 这些关键词。这些上下文信息实际上出现在会话更早的位置，与答案之间隔着整整 16 条工具调用和工具返回消息。

> `gold` points to message 341, which holds the answer but never mentions `pine-of-glass`, `PR #108`, `clickable`, `defensiveness` or `verbosity`. They sit earlier in the session, 16 tool-call and tool-result messages before it.

为了防止问题与答案文本出现逐字重合，所有问题在措辞上都严格遵循以下规则：

* 提问口吻模拟几周后人们自然回溯的场景，并明确点出所指对象。
* 题干中绝不夹带任何答案线索。
* 题干与包含答案的消息之间，不允许出现连续 4 个英文单词 (或 6 个汉字) 的重叠片段。

> Every question follows wording rules that keep it from matching its answer word for word:
> * It is worded the way someone would ask weeks later, and names its subject.
> * It carries none of the answer.
> * It shares no run of four words (six Chinese characters) with the message containing the answer.

同一个答案在后续过程中往往会被再次提及——比如出现在阶段总结、提交信息 (Commit Message) 或后续会话里。`gold` 字段也会一并列出这些重述位置，只要检索结果命中其中任意一处，即视为成功找回。

> An answer is often repeated later, in a summary, a commit message or a follow-up session. `gold` lists these restatements too, and finding any of them counts.

---

## 如何在 recall-eval 上评测你的记忆工具

> ## How to Score Your Memory Tool on recall-eval

在任一子集上评测一款记忆工具只需四个步骤：

> Evaluating a memory tool on a set takes four steps:

1. **导入数据 (Ingest)**：严格按照该子集 `sessions*.jsonl` 文件中列出的会话记录完成数据导入。
2. **原样提问 (Ask)**：使用该子集对应的语言，逐字原样地对每道问题发起一次查询。
3. **映射与记录 (Map)**：将每次返回的命中结果精确映射回它所展示的原始消息，并按每题一行写入 JSONL 文件，同时记录完整回复的字符长度：

> 1. **Ingest** the exact transcripts listed in the set's `sessions*.jsonl` file.
> 2. **Ask** each question once, verbatim, in the set's language.
> 3. **Map** each returned hit to the messages it actually shows, and write one JSON line per question with the full reply length in characters:

```json
{"id": "t001", "hits": [[{"session_id": "…", "message": 41}], [{"session_id": "…", "message": 7}, {"session_id": "…", "message": 8}]], "chars": 9120}
```

4. **运行评分 (Score)**：使用仅依赖 Python 标准库的 `score.py` 脚本计算得分：

> 4. **Score** the file with `score.py`, which uses only Python's standard library:

```bash
python3 score.py thomasmustier-pi-sessions/questions.jsonl hits.jsonl
```

例如，使用该子集上 [公开发布的 funes 1.14.0 命中结果](https://huggingface.co/datasets/dacorvo/funes-recall-eval/blob/d99cfdd6afd87bc28d1eaa56e3c777de70739188/results/thomasmustier-pi-sessions/steps/1.14.0/recall.jsonl) 运行评分脚本，会输出如下结果：

> For example, scoring the [published funes 1.14.0 hits for this set](https://huggingface.co/datasets/dacorvo/funes-recall-eval/blob/d99cfdd6afd87bc28d1eaa56e3c777de70739188/results/thomasmustier-pi-sessions/steps/1.14.0/recall.jsonl) gives:

```text
thomasmustier-pi-sessions/questions.jsonl: 100 questions, scored on their first 8 hits. 0 got no hits.

                   hit@1 hit@5 found@8     MRR  questions
all                   38    79      87   0.543        100
  decision            12    17      19   0.646         21
  investigation       22    57      63   0.496         73
  verdict              4     5       5   0.750          6

reply size: median 15,656 chars
```

只要前 8 条命中结果中有一条展示了 `gold` 所列出的消息，就判定该答案已找回 (`found@8`)。除了 `found@8` 之外，评分器还会一并报告 `hit@1`、`hit@5`、平均倒数排名 (Mean Reciprocal Rank, MRR)，以及**回复长度中位数**。之所以要在召回率旁边同时盯紧回复长度，是为了防止某些工具耍滑头——如果不限制长度，工具只要把整段会话记录一股脑塞进智能体上下文，就能轻松把 `found@8` 刷得很高。

> An answer counts as found when one of the first 8 hits shows a message listed in `gold` (`found@8`). The scorer also reports `hit@1`, `hit@5` and `MRR`, alongside the **median reply size**. Without reply size next to recall, a tool could inflate `found@8` simply by dumping whole transcripts into the agent's context.

---

## 一键运行基线模型，验证 recall-eval 的有效性

> ## Validating recall-eval with a One-Command Baseline

为了检验数据集与 `score.py` 的可靠性，`recall-eval` 在 `baseline.py` 中内置了一个极简记忆工具。它返回的每条命中都只包含单条消息，其得分正好作为后续对比的基准线：

* **BM25**：借助 SQLite 的全文索引执行关键词检索，保留得分最高的前 8 条消息
* **重排 (Reranked)**：先用 BM25 召回前 30 条消息，再交由交叉编码器 (Cross-encoder) [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3) 进行重排，最终保留前 8 条

> To validate the dataset and `score.py`, `recall-eval` ships a simple memory tool in `baseline.py`. Each hit it returns is a single message, and its scores give you a baseline to compare against:
> * **BM25:** keyword search with SQLite's full-text index, keeping the top 8 messages
> * **Reranked:** BM25's top 30 messages, reranked by the [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3) cross-encoder, keeping the top 8

只需一条命令，就能在全部六个子集上跑完这两种方法并输出评分：

> One command runs both on all six sets and scores them:

```bash
uv run baseline.py
```

<figure class="image text-center">
<img alt="Horizontal chart of the recall-eval baseline across all six sets: on sharegpt chat, BM25 and cross-encoder reranking reach 96 percent found@8 against a 97 percent top-30 ceiling, while on coding-agent transcripts BM25's top 30 contains no message with the answer for 19 to 33 percent of questions." class="mx-auto" src="./images/28a95a6dc6cd.svg" width="95%"/>
<figcaption style="text-align: center;">
<em>六个子集上的单消息 BM25 与交叉编码器重排表现对比。</em><br/>
<em>Single-message BM25 and cross-encoder reranking across the six sets.</em>
</figcaption>
</figure>

结果一出，`sharegpt` 普通聊天数据集和编程智能体记录立刻分道扬镳：

* 在 `sharegpt` 上，几乎每道题的答案都落在了 BM25 召回的前 30 条消息里，经过重排后基本都能稳稳进入前 8。
* 但在编程智能体记录上，有 19% 到 33% 的问题压根没进入 BM25 的前 30 名，导致后续的重排器 (Reranker) 连看都看不到正确答案。

> The `sharegpt` chats and the coding-agent transcripts split right away:
> * On `sharegpt`, BM25's top 30 holds the answer for almost every question, and reranking brings it into the top 8.
> * On coding-agent transcripts, BM25's top 30 misses the answer for 19% to 33% of the questions, so the reranker never sees it.

使用 `uv run baseline.py --rerankers` 更换其他交叉编码器虽然能改善排序表现，却依然无法挽回第一阶段就漏掉的那些答案。在 [数据集卡片](https://huggingface.co/datasets/huggingface/recall-eval) 列出的五款开源重排器中：

* [`Qwen3-Reranker-0.6B`](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) 与 `bge-reranker-v2-m3` 在六个子集上的综合平均排名最佳。
* [`gte-reranker-modernbert-base`](https://huggingface.co/Alibaba-NLP/gte-reranker-modernbert-base) 则在 `funes-memory` 上拔得头筹。

> Swapping in other cross-encoders with `uv run baseline.py --rerankers` improves the ranking, but cannot recover those. Of the five open rerankers in the [dataset card](https://huggingface.co/datasets/huggingface/recall-eval):
> * [`Qwen3-Reranker-0.6B`](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) and `bge-reranker-v2-m3` rank best on average across the six sets.
> * [`gte-reranker-modernbert-base`](https://huggingface.co/Alibaba-NLP/gte-reranker-modernbert-base) ranks best on `funes-memory`.

<figure class="image text-center">
<img alt="Horizontal chart of five open cross-encoder rerankers on funes-memory, from 23M to 600M parameters: BM25 reaches 47 percent found@8 and the rerankers 54 to 58 percent against a 67 percent top-30 ceiling, with the best MRR (0.398) for gte-reranker-modernbert-base, the reranker funes uses." class="mx-auto" src="./images/c9792814ad32.svg" width="95%"/>
<figcaption style="text-align: center;">
<em>在 <code>funes-memory</code> 子集上，五款开源交叉编码器对 BM25 前 30 条消息的重排表现。</em><br/>
<em>Five open cross-encoders reranking BM25's top 30 messages on <code>funes-memory</code>.</em>
</figcaption>
</figure>

---

## funes 在 recall-eval 上的实测成绩

> ## Scoring funes on recall-eval

[funes](https://github.com/huggingface/funes) 是我们专为编程智能体打造的开源记忆工具：它会将交互记录在本地索引进一个 Lance 数据集中，并为智能体提供一个 `recall` 工具，用于返回带有精确来源溯源 (Provenance) 的原始文本片段。尽管 `funes` 在本地运行的正是那款轻量级的 `gte-reranker-modernbert-base` 重排器 (而非参数量更大的多语言重排模型)，但借助混合检索与轮次上下文框定 (Exchange Framing) 两大策略，它的 `found@8` 得分依然远远突破了单消息检索的理论上限。

> [funes](https://github.com/huggingface/funes) is the open-source memory tool we built for coding agents: it indexes transcripts locally into a Lance dataset and gives your agents a `recall` tool that returns verbatim passages with exact provenance. Even though funes runs that same compact `gte-reranker-modernbert-base` reranker locally (rather than a larger multilingual one), hybrid search and exchange framing push `found@8` well past the single-message ceiling.

需要事先说明的是，`funes` 正是基于这套数据集完成调优的，因此它在本次评测中多少算是在“主场作战”。所有评测运行记录与脚本均已开源在 [`dacorvo/funes-recall-eval`](https://huggingface.co/datasets/dacorvo/funes-recall-eval)。下面来看看 [`funes 1.14.0`](https://github.com/huggingface/funes/releases/tag/v1.14.0) 在全部六个子集上的表现：

> Fair warning: funes was tuned on this dataset, so it is playing at home here. All the runs and scripts are open in [`dacorvo/funes-recall-eval`](https://huggingface.co/datasets/dacorvo/funes-recall-eval). Here is how [`funes 1.14.0`](https://github.com/huggingface/funes/releases/tag/v1.14.0) does across the six sets:

<figure class="image text-center">
<img alt="Comparison of BM25, reranked BM25, and funes 1.14.0 across all six sets on found@8, MRR, and median reply size: funes reaches 82 to 92 percent found@8 on the four coding-agent sets and 98 to 99 percent on sharegpt." class="mx-auto" src="./images/922a3dbe0793.svg" width="95%"/>
<figcaption style="text-align: center;">
<em>默认配置下的 <code>funes 1.14.0</code> (从 30 个候选结果中重排选出 8 条命中) 与单消息基线方案的全面对比。</em><br/>
<em><code>funes 1.14.0</code> at its default settings (8 hits reranked from 30 candidates) compared with the single-message baseline.</em>
</figcaption>
</figure>

为了看清每项机制各自贡献了多少收益，我们还在每个子集的同一套混合索引上分别关闭了重排器或分类型配额策略，并对 `funes 1.14.0` 重新评分，统计了仅靠轮次上下文框定才能召回的答案数量：

> To see what each piece contributes, we also scored `funes 1.14.0` with the reranker or the pool shares turned off, against the same hybrid index on each set, and counted the answers that only the exchange framing shows:

<figure class="image text-center">
<img alt="Three-panel chart of funes 1.14.0 across all six sets: surrounding exchange turns add 15 to 30 percentage points of found@8 on coding-agent transcripts versus at most 1 point on sharegpt, the cross-encoder reranker raises hit@1 on five of six sets (from 26 to 48 percent on funes-memory and from 18 to 49 percent on English sharegpt), and equal block-type pool shares add 4 to 6 points of found@8 on funes-memory and thomasmustier-pi-sessions." class="mx-auto" src="./images/8dfc64ac79d0.svg" width="95%"/>
<figcaption style="text-align: center;">
<em>轮次上下文框定、交叉编码器重排以及按内容块类型均分候选池分别为 <code>funes 1.14.0</code> 带来的性能增益。</em><br/>
<em>What exchange framing, cross-encoder reranking and block-type pool shares each add on <code>funes 1.14.0</code>.</em>
</figcaption>
</figure>

* **语义与关键词混合检索 (Hybrid Search)**：`funes` 并不对整条消息直接跑 BM25，而是先将每个内容块切片，再把语义检索 (Semantic Search，默认使用 [`bge-small-en-v1.5`](https://huggingface.co/BAAI/bge-small-en-v1.5)，开启 `--multilingual` 参数时切换为 [`multilingual-e5-small`](https://huggingface.co/intfloat/multilingual-e5-small)) 与 BM25 融合，共同填满 30 个候选名额。这样一来，即便答案换了种说法也能被捞出来：哪怕关闭重排器，仅靠混合检索配合轮次上下文框定，`funes` 在四组编程智能体数据集上的 `found@8` 就已经达到了 71% 至 86%。
* **轮次上下文框定**：很多时候，检索命中的是做出某项决策前的讨论或排查过程，而真正包含答案的那条消息可能只是用户一句简短的拍板 (例如“就用第二个方案”)，或者是一段收尾总结。通过把开启本轮对话的用户提示词 (Prompt)、助手的收尾回复以及下一条提示词一并附带返回，`funes` 在编程智能体数据集上的 `found@8` 获得了大幅跃升 (而在 `sharegpt` 上几乎没有变化)，同时依然把回复长度中位数控制在合理范围内。
* **本地交叉编码器重排**：当混合检索填满 30 个候选名额后，在本地使用 `gte-reranker-modernbert-base` 进行重排，能够让所有六个子集的 `found@8` 全面提升，并在其中五个子集上显著拉高 `hit@1`。
* **按内容块类型均分候选池配额**：如果所有内容块都在同一个候选池里同台竞争，大段的 `tool_result` (工具返回结果) 往往会在重排运行前就把关键对话挤出去。如果改为针对四种内容块类型 (`text`、`thinking`、`tool_use` 和 `tool_result`) 分别跑一次混合检索，并让它们在候选池中平分名额，就能有效提升 `funes-memory` 和 `thomasmustier-pi-sessions` 的 `found@8` 成绩，同时对 `swe-chat` 几乎没有负面影响，对纯文本的 `sharegpt` 更是零影响。

> * **Hybrid semantic and keyword search:** Instead of running BM25 on whole messages, funes chunks each block and fuses semantic search ([`bge-small-en-v1.5`](https://huggingface.co/BAAI/bge-small-en-v1.5), or [`multilingual-e5-small`](https://huggingface.co/intfloat/multilingual-e5-small) when `--multilingual` is set) with BM25 to fill its 30-candidate pool. That brings in passages that use different words for the same concepts: even with the reranker turned off, funes (with exchange framing) already reaches 71% to 86% `found@8` on the four coding-agent sets.
> * **Exchange framing:** Search may match the discussion or checks leading up to a decision, while the message containing the answer is a short user reply ("go with the second option") or a closing summary. Attaching the prompt that opened the exchange, the assistant's closing message, and the next prompt raises `found@8` sharply on the coding-agent sets (but barely on `sharegpt`), while keeping the median reply size in check.
> * **Local cross-encoder reranking:** Once hybrid search has filled the 30-candidate pool, reranking it locally with `gte-reranker-modernbert-base` lifts `found@8` on every set and raises `hit@1` on five of the six sets.
> * **Equal pool shares per block type:** When every block competes in a single pool, `tool_result` chunks crowd out dialogue before the reranker runs. Running the hybrid search once per block type (`text`, `thinking`, `tool_use` and `tool_result`) and giving each an equal share of the pool raises `found@8` on `funes-memory` and `thomasmustier-pi-sessions`, with negligible change on `swe-chat` and zero change on text-only `sharegpt`.

---

## 用 recall-eval 测测你的记忆工具，或亲自体验 funes

> ## Try recall-eval on Your Memory Tool, or Try funes

如果你正在为编程智能体开发记忆工具，不妨克隆 [`huggingface/recall-eval`](https://huggingface.co/datasets/huggingface/recall-eval) 仓库，将你的工具指向它的会话列表，然后用 `score.py` 跑一遍真实得分。

> If you are building a memory tool for coding agents, clone [`huggingface/recall-eval`](https://huggingface.co/datasets/huggingface/recall-eval), point your tool at its session lists and run `score.py` on your hits.

如果你希望自己的编程智能体能够跨会话、跨设备记住过往工作，`funes` 是一个开箱即用的本地单文件二进制程序——无需注册账号，也无需配置 API 密钥，并且支持按需将记忆同步到你自己的私有 Hugging Face 数据集中。自 `v1.14.0` 版本起，它除了支持 macOS 和 Linux 外，也已原生支持 Windows，同时继 **Claude Code**、**Codex**、**pi** 和 **Hermes** 之后，现已正式接入 **Google Antigravity** (`funes add agy`)。

> If you want your own coding agents to recall past work across sessions and machines, `funes` is a single local binary with no account or API key required, and optional sync to a private Hugging Face dataset you own. As of `v1.14.0`, it runs natively on Windows alongside macOS and Linux, and **Google Antigravity** (`funes add agy`) joins **Claude Code**, **Codex**, **pi** and **Hermes**.

在 macOS 和 Linux 上安装：

> On macOS and Linux:

```bash
curl -fsSL https://huggingface.co/buckets/huggingface/funes/resolve/install.sh | sh
```

在 Windows (PowerShell) 上安装：

> On Windows (PowerShell):

```powershell
irm "https://huggingface.co/buckets/huggingface/funes/resolve/install.ps1" | iex
```

随后将其接入你的智能体即可开始使用：

> Then wire it into your agent:

```bash
funes add claude
```
