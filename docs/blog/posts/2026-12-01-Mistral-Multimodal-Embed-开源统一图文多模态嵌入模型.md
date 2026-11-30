---
authors:
  - aitoboxrobot
categories:
  - 产品发布
date: 2026-12-01
hide:
  - navigation
tags:
  - Mistral
  - 多模态
  - Clipstral
  - 嵌入模型
  - 零样本检索
title: "Mistral Multimodal Embed：开源统一图文多模态嵌入模型"
---

# Mistral Multimodal Embed：开源统一图文多模态嵌入模型

> # Introducing Mistral Multimodal Embed

### 文章背景与核心概要

随着多模态大模型的快速演进，在海量跨模态数据 (文本、图像、视频) 中进行高速、高精度的统一检索，已成为现代多模态检索增强生成 (Retrieval-Augmented Generation, RAG) 与各类 AI 智能体 (AI Agent) 系统的核心底座。然而，传统嵌入模型往往难以同时兼顾多模态统一表示、原生分辨率输入以及超长上下文，且跨模态检索往往依赖体量庞大的重型模型。为此，Mistral 正式发布了开源权重模型 Mistral Multimodal Embed (Clipstral)。该模型以精巧的 12 亿 (1.2B) 参数规模，开创性地将图像、视频片段与多达 36 种语言的原生文本无缝映射至同一个共享向量空间，不仅彻底突破了短文本截断与图像固定裁切的限制，更在 37 项基准测试中全面领跑 4B 以下开源多模态模型，以 Apache 2.0 协议开源，为多模态检索与数据处理提供了小而强悍的工业级标杆。

---

**发布时间：** 2026年11月30日  
**作者：** Mistral  
**分类：** 前沿研究  

> **Date:** November 30, 2026  
> **By:** Mistral  
> **Category:** Research  

---

## 核心摘要

> ## Executive Summary

**Mistral Multimodal Embed** (代号 **Clipstral**) 是一款拥有 12 亿参数 (1.2B) 的高性能开源权重多模态嵌入模型，它开创性地将图像、视频与多语言文本统一映射到同一个共享的高维向量空间中。在零样本 (Zero-shot) 图像与视频的检索及分类任务上，它不仅全面超越了许多体量远大于它的模型，更在准确率、推理速度与运行效率之间确立了全新的技术平衡点。

> **Mistral Multimodal Embed** (also known as **Clipstral**) is a powerful 1.2-billion-parameter open-weight multimodal embedding model that unifies images, videos, and multilingual text into a single shared embedding space. It outperforms many larger models in zero-shot image and video retrieval and classification while pushing the boundaries of accuracy, inference speed, and efficiency. 

Clipstral 原生支持图像与视频的原始分辨率输入、任意长度的长文本上下文，以及多达 36 种不同的自然语言。目前，该模型的模型权重、推理代码以及完整技术报告均已在 [Hugging Face](https://huggingface.co/mistralai/Mistral-Multimodal-Embed) 平台上以宽松的 Apache 2.0 许可证正式开源。

> Clipstral handles native-resolution inputs, arbitrarily long text contexts, and 36 languages natively. Model weights, inference code, and the technical report are available on [Hugging Face](https://huggingface.co/mistralai/Mistral-Multimodal-Embed) under the Apache 2.0 license.

---

## 项目概览

> ## Overview

今天，我们正式发布开源权重模型 Mistral Multimodal Embed (Clipstral)。该模型能够将图像、视频以及多语言文本编码进同一个共享的向量嵌入空间。在仅仅 1.2B 的参数量下，它在所有 4B 参数规模以下的开源多模态模型中，展现出了最顶尖的图像与视频检索性能。

> Today, we're releasing Mistral Multimodal Embed (Clipstral), an open-weight model that embeds images, videos, and multilingual text into one shared embedding space. At 1.2B parameters, it delivers the strongest image and video retrieval performance among open-weight multimodal models with up to 4B parameters.

Clipstral 能够以原始分辨率与原生纵横比直接处理图像及视频片段，并支持任意长度的多语言文本输入。它显著拓宽了模型在精度、参数规模以及推理延迟 (Latency) 之间的帕累托前沿 (Pareto Frontier)。

> Clipstral processes images and video clips at their native resolution and aspect ratio, as well as multilingual text of any length. It pushes the Pareto frontier of accuracy versus model size and latency. 

* **模型权重与代码：** [Hugging Face (Apache 2.0)](https://huggingface.co/mistralai/Mistral-Multimodal-Embed)
* **技术报告：** [AlphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)

> * **Model Weights & Code:** [Hugging Face (Apache 2.0)](https://huggingface.co/mistralai/Mistral-Multimodal-Embed)
> * **Technical Report:** [AlphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b)

![Mistral Multimodal Embed 概念示意图](./images/mistral_embed_concept.webp)

---

## 多模态嵌入的技术魅力

> ## Multimodal Embeddings

将图像、视频和文本统一映射到同一个共享空间中，可以让海量多媒体资产库变得极易检索。用户的搜索查询既可以是一张图片、一段截取的视频剪辑，也可以是一句自然的描述性语句。在此架构下，跨模态搜索、内容分类和重复项去重，都可以直接简化为共享向量空间中快速的最近邻查找 (Nearest-Neighbor Lookup)。

> Embedding images, videos, and text in a shared space makes large media collections searchable. A search query can be an image, a video snippet, or a descriptive sentence. Search, classification, and deduplication all reduce to a fast nearest-neighbor lookup in the shared embedding space.

![Clipstral 典型应用场景](./images/mistral_embed_use_cases.webp)

现实世界中的多媒体数据往往千差万别、极为杂乱，而 Clipstral 能以极高的精确度从容应对：

> Real-world collections are messy, and Clipstral handles them with high precision:

* 支持极其广泛的分辨率与宽高比，且完全不会牺牲识别精度；
* 可自由接收任意长度的文本输入 (涵盖从单单词到完整长段落)；
* 原生具备多语言处理能力与视频理解能力，有效弥补了绝大多数传统开源编码器的短板。

> * Supports wide-ranging resolutions and aspect ratios without dropping accuracy.
> * Accepts text of any length (from single words to paragraphs).
> * Provides native multilingual and video capabilities missing from most conventional open encoders.

---

## 基准评测结果

> ## Benchmark Results

在统一的评测协议下，我们将 Clipstral 与 14 款主流开源权重编码器在 37 项基准测试 (Benchmark) 上进行了全面比对，覆盖图像检索、图像分类、视频检索以及视频分类等各个核心任务维度。

> We compared Clipstral with 14 open-weight encoders across 37 benchmarks covering image retrieval, image classification, video retrieval, and video classification under a unified protocol.

Clipstral 的参数总量为 **12.4 亿 (1.24B)**，其中包括一个 4.09 亿参数的视觉 Transformer (Vision Transformer, ViT)、一个 5000 万参数的时空视频编码器，以及一个 7.83 亿参数的文本编码器。在目前的开源模型领域，在同时兼顾图像与视频检索、分类的多项指标上，没有任何参数规模更小的模型能够取得比 Clipstral 更优异的得分。

> Clipstral contains **1.24B parameters** (a 409M vision transformer, a 50M spatio-temporal video encoder, and a 783M text encoder). No smaller open model scores higher on both image and video retrieval and classification.

---

## 专为真实复杂数据场景打造

> ## Built for Real Collections

### 1. 超长上下文支持

> ### 1. Long Context

绝大多数检索模型通常会在 32 到 77 个 Token 处将输入文本生硬截断，而 Clipstral **完全没有固定的长度限制**，能够轻松自如地处理详尽的产品说明书、事故调查报告以及长篇场景描述等复杂文本。

> While most retrieval models truncate text at 32–77 tokens, Clipstral has **no fixed limit**, easily processing product sheets, incident reports, and long scene descriptions.

### 2. 强大的多语言检索能力

> ### 2. Multilingual Retrieval

在涵盖 36 种语言的 XM3600 基准测试中，Clipstral 斩获了 **59.7 R@1** 的卓越成绩，击败了所有参数在 4B 以下的同类模型。更令人瞩目的是，它在非英语语言上的表现完全能够与其英语准确率相媲美 (59.7 对比 57.8)；相比之下，许多以英语为中心的传统模型在切换到其他语种时，其 R@1 准确率往往断崖式暴跌至 15 以下。

> On the XM3600 benchmark across 36 languages, Clipstral achieves **59.7 R@1**, outperforming every model up to 4B parameters. Its performance in non-English languages matches its English accuracy (59.7 vs. 57.8), whereas many English-centric models drop below 15 R@1 in other languages.

### 3. 任意分辨率自适应

> ### 3. Any Resolution

Clipstral 能够以图像的原始尺寸与纵横比直接进行读取，无论图片分辨率处于 224 像素还是 1036 像素，均能保持始终如一的优异表现。

> Clipstral reads each image at its native size and aspect ratio, maintaining consistent performance from 224 px to 1036 px.

### 4. 极致的极速推理

> ### 4. Fast Inference

在单张 NVIDIA H200 GPU 上、采用 `bfloat16` 精度并开启 `torch.compile` 针对 448 像素输入进行评测时，Clipstral 在各项任务组中均呈现出了速度与精度之间的最优权衡。

> Evaluated on a single NVIDIA H200 GPU in `bfloat16` with `torch.compile` at 448 px, Clipstral delivers optimal trade-offs between speed and accuracy across all task groups.

---

## 核心技术突破

> ## Technical Contributions

1. **原生分辨率视觉编码器 (Native-Resolution Vision Encoder)**：采用配备 2D 旋转位置编码 (Rotary Position Embedding, RoPE) 的视觉 Transformer (ViT)，支持任意输入图像尺寸与宽高比，并通过最大池化 (Max-pooling) 将图像 Patch Token 聚合为统一的向量嵌入；
2. **时空视频编码器 (Spatio-Temporal Video Encoder)**：视频各帧首先经由 ViT 进行编码，随后送入一个配备 3D 旋转位置编码的轻量级 4 层 Transformer 中，实现时空维度的联合注意力建模 (Joint Space-Time Attention)；
3. **长上下文多语言文本塔 (Long-Context, Multilingual Text Tower)**：基于自回归因果 Transformer (Causal Transformer) 构建，搭载包含 13.1 万个 Token 的超大多语言分词器 (Tokenizer)，彻底打破了固定上下文长度的束缚；
4. **两阶段对比学习训练 (Two-Stage Contrastive Training)**：首先通过图文对比学习完成初始化预训练，随后引入视频对齐阶段，最后进行多模态联合微调。

> 1. **Native-Resolution Vision Encoder:** A Vision Transformer (ViT) with 2D rotary position embeddings processing any image size/aspect ratio, max-pooling patch tokens into a unified embedding.
> 2. **Spatio-Temporal Video Encoder:** Frames are encoded via the ViT, then processed by a lightweight 4-layer transformer with 3D rotary embeddings for joint space-time attention.
> 3. **Long-Context, Multilingual Text Tower:** Powered by a causal transformer with a 131k-entry multilingual tokenizer and no fixed context restriction.
> 4. **Two-Stage Contrastive Training:** Initialized with image-text contrastive learning, followed by a video alignment stage and final joint fine-tuning.

![Clipstral 模型架构与多模态对齐流程](./images/mistral_embed_architecture.webp)

---

## 基于 Clipstral 的应用开发场景

> ## What You Can Build With It

* **文搜视频与文搜图片 (Text-to-Video & Text-to-Image Search)**：支持直接使用多语言自然语言查询，在长达数小时的视频素材库或数以百万计的图片库中秒级检索目标画面；
* **以图搜图与视觉检索 (Visual Search)**：利用某件物体的参考照片，即可在庞大的媒体库中迅速定位完全一致或高度相似的目标实体；
* **零样本分类与内容监控 (Zero-Shot Classification & Monitoring)**：无需耗费精力训练专用分类器，就能根据动态定义的文本类别将输入的多媒体流自动路由归类，或及时检测并标记异常内容；
* **海量数据集提纯 (Dataset Curation)**：精准剔除低质量或图文无关的噪声配对，快速检出近似重复的数据，或从庞大数据池中挖掘罕见的长尾概念样本。

> * **Text-to-Video & Text-to-Image Search:** Search hours of video footage or millions of photos using natural language queries in multiple languages.
> * **Visual Search:** Use a photo of an object to find identical or similar instances across media libraries.
> * **Zero-Shot Classification & Monitoring:** Route incoming media to dynamically defined text categories or flag anomalies without training custom classifiers.
> * **Dataset Curation:** Filter noisy image-text pairs, find near-duplicates, or mine massive pools for rare concepts.

---

## 模型部署与定制微调

> ## Deployment & Customization

* **通过 Mistral Forge 轻松微调**：针对垂直领域 (如特定工业产品、瑕疵缺陷检测、企业专有资产或专业术语库) 对 Clipstral 进行深度适配；
* **私有化本地部署 (On-Premise Deployment)**：得益于其出色的计算效率，仅需单张 NVIDIA H100 或 H200 GPU 即可高效运行，能够直接部署在企业私有云 (VPC) 内，全方位确保数据隐私与安全。

> * **Fine-Tuning with Mistral Forge:** Adapt Clipstral to your specific domain (products, defects, enterprise assets, or specialized vocabulary).
> * **On-Premise Deployment:** Because it runs efficiently on a single NVIDIA H100 or H200 GPU, Clipstral can be deployed locally within your VPC to ensure data privacy.

### 模型技术规格概览

> ### Model Specifications Summary

| 特性 (Feature) | 规格参数 (Specification) |
| :--- | :--- |
| **模型类型 (Type)** | 图像-视频-文本双编码器 (对比学习嵌入模型) |
| **参数量 (Parameters)** | 12.4 亿 / 1.24B (视觉编码器：4.09 亿，视频编码器：5000 万，文本编码器：7.83 亿) |
| **嵌入维度 (Embedding Size)** | 1024 |
| **输入支持 (Inputs)** | 原始分辨率与宽高比的图像；视频片段 (16 帧)；任意长度的多语言文本 |
| **核心任务 (Primary Tasks)** | 跨模态检索、零样本分类、数据去重、数据集提纯 |
| **部署方式 (Deployment)** | 开源权重，支持企业本地私有化或 VPC 部署 |
| **开源协议 (License)** | Apache 2.0 |

> | Feature | Specification |
> | :--- | :--- |
> | **Type** | Image–video–text dual encoder (contrastive embedding model) |
> | **Parameters** | 1.24B (Vision: 409M, Video Encoder: 50M, Text: 783M) |
> | **Embedding Size** | 1024 |
> | **Inputs** | Images at native resolution/aspect ratio; video clips (16 frames); arbitrary-length multilingual text |
> | **Primary Tasks** | Cross-modal retrieval, zero-shot classification, deduplication, dataset curation |
> | **Deployment** | Open weights, available for on-premise or VPC setups |
> | **License** | Apache 2.0 |
