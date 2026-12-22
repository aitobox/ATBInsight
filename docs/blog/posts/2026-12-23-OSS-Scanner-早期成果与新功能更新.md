---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-23
hide:
  - navigation
tags:
  - OSS Scanner
  - Anthropic
  - 开源安全
  - 漏洞修复
  - AI安全
title: "OSS Scanner：早期成果与新功能更新"
---

# OSS Scanner：早期成果与新功能更新

> # OSS Scanner: Early results and updates

*作者：Milad Nasr, Sam Barani, Punit Shah, Nicholas Carlini*

> *Milad Nasr, Sam Barani, Punit Shah, Nicholas Carlini*

### 文章背景与核心概要

开源软件构成了现代互联网的底层基石，但长期以来，开源维护者在面对海量的安全漏洞排查与修复工作时往往分身乏术。为了扭转攻防双方力量不对称的局面，Anthropic 于 2026 年 10 月正式推出了免费且自愿加入的 AI 安全扫描工具 OSS Scanner，旨在利用前沿 AI 模型主动发现开源项目中的安全隐患并生成高质量修复补丁。上线短短数月间，已有 594 个开源项目加入该计划，累计推动维护者成功修复了 21,337 个安全问题，其中高危与严重漏洞的修复效率更是达到了此前人工披露模式的数倍。本文由 Milad Nasr 等研究者撰写，系统复盘了 OSS Scanner 上线以来的修复率、扫描深度、误报率、补丁质量及 API 成本等核心指标，并介绍了 GitHub 安全公告集成与依赖风险告警等全新功能。

---

## 摘要

> ## Summary

今年 10 月，Anthropic 推出了 **OSS Scanner**——一款免费且由项目方自愿选择加入 (Opt-in) 的工具，旨在利用先进的 AI 模型挖掘开源项目中的安全漏洞并提供修复补丁建议。自上线以来，已有 594 个开源项目加入该计划，促使项目维护者累计修复了 21,337 个由扫描器发现的安全问题。本文将详细披露 OSS Scanner 的早期运行成果，涵盖修复率、扫描彻底性、误报 (False Positives) 情况、补丁质量以及 API 成本等维度，同时介绍包括 GitHub 安全公告 (GitHub Security Advisories) 集成与依赖风险告警在内的多项新功能。

> In October, Anthropic released **OSS Scanner**, a free, opt-in tool leveraging advanced AI models to find vulnerabilities in open-source projects and suggest patches. Since its launch, 594 projects have enrolled, leading maintainers to patch 21,337 scanner-reported issues. This post details early results from the OSS Scanner—covering patch rates, scan thoroughness, false positives, patch quality, and API costs—while introducing new features such as GitHub Security Advisories integration and dependency risk alerts.

---

## 引言

> ## Introduction

Claude Mythos Preview 已经证明，AI 模型有能力识别并利用复杂的漏洞利用链。通过 [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program) 和 [OSS Scanner](https://red.anthropic.com/oss-scanner/) 等计划，Anthropic 将这些安全分析能力直接交到防守方手中，帮助他们在恶意攻击者利用这些缺陷之前抢先完成修补。

> Claude Mythos Preview demonstrated that AI models can identify and exploit complex chains of vulnerabilities. Through initiatives like the [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program) and [OSS Scanner](https://red.anthropic.com/oss-scanner/), these capabilities are provided directly to defenders so they can patch flaws before malicious actors exploit them.

---

## 漏洞修复率

> ## Patch Rates

随着 Claude Mythos Preview 于今年 4 月发布，Anthropic 进一步加大了发掘和披露开源软件漏洞的力度。在 4 月至 10 月初期间，一项基于人工流程的协调漏洞披露 (Coordinated Vulnerability Disclosure, CVD) 计划共向开源社区提交了 1,338 个经人工验证的漏洞，其中维护者已修复约 37% (496 个)。

> With the release of Claude Mythos Preview in April, efforts were scaled up to find and disclose open-source software vulnerabilities. Between April and early October, a manual Coordinated Vulnerability Disclosure (CVD) program shared 1,338 validated vulnerabilities, of which maintainers patched roughly 37% (496).

*图表说明：两张面积图展示了 2025 年 11 月至 2026 年 12 月中旬的累计总量。左图为向维护者报告的问题数：4 月 7 日 Mythos Preview 发布时约为 90 个，10 月 8 日 OSS Scanner 上线时约为 4,600 个；在 10 月 15 日发出首批报告后，总数陡增至 90,356 个 (其中 85,077 个来自 OSS Scanner，5,279 个来自 CVD)。右图为根据报告成功修复的问题数：4 月 7 日约为 37 个，10 月 8 日约为 1,210 个，随后攀升至 22,761 个 (其中 21,337 个来自 OSS Scanner，1,424 个来自 CVD)。下方表格列出了严重程度分布估算——已报告 (OSS Scanner)：严重 2%、高危 13%、中危 40%、低危 25%、其他缺陷 21%；已报告 (CVD)：严重 8%、高危 32%、中危 35%、低危 26%；已修复 (OSS Scanner)：严重 3%、高危 18%、中危 43%、低危 21%、其他缺陷 16%；已修复 (CVD)：严重 10%、高危 36%、中危 34%、低危 20%。*

```
[Two area charts of cumulative totals from November 2025 to mid-December 2026. Left, issues reported to maintainers: about 90 when Mythos Preview launched on April 7 and about 4,600 when OSS Scanner launched on October 8. After its first reports were sent on October 15, the total rose steeply to 90,356, of which 85,077 came from OSS Scanner and 5,279 from CVD. Right, issues patched from our reports: about 37 on April 7, about 1,210 on October 8, then 22,761, of which 21,337 came from OSS Scanner and 1,424 from CVD. Tables below give our severity estimates. Reported, OSS Scanner: 2% critical, 13% high, 40% medium, 25% low, 21% other bugs. Reported, CVD: 8% critical, 32% high, 35% medium, 26% low. Patched, OSS Scanner: 3% critical, 18% high, 43% medium, 21% low, 16% other bugs. Patched, CVD: 10% critical, 36% high, 34% medium, 20% low.]
```
![Two area charts of cumulative totals from November 2025 to mid-December 2026. Left, issues reported to maintainers: about 90 when Mythos Preview launched on April 7 and about 4,600 when OSS Scanner launched on October 8. After its first reports were sent on October 15, the total rose steeply to 90,356, of which 85,077 came from OSS Scanner and 5,279 from CVD. Right, issues patched from our reports: about 37 on April 7, about 1,210 on October 8, then 22,761, of which 21,337 came from OSS Scanner and 1,424 from CVD. Tables below give our severity estimates. Reported, OSS Scanner: 2% critical, 13% high, 40% medium, 25% low, 21% other bugs. Reported, CVD: 8% critical, 32% high, 35% medium, 26% low. Patched, OSS Scanner: 3% critical, 18% high, 43% medium, 21% low, 16% other bugs. Patched, CVD: 10% critical, 36% high, 34% medium, 20% low.](./images/35a951fc4f42.png)

在 10 月 OSS Scanner 推出后，开源维护者仅仅用了两周时间，修复的高危和严重级漏洞数量就追平了此前六个月人工报告期内的总和。截至 12 月 15 日，OSS Scanner 已累计发出 85,077 份漏洞报告，总体修复率达到 25% (其中高危及严重漏洞的修复率更是高达 36%)。

> Following the October launch of OSS Scanner, maintainers patched as many high- and critical-severity vulnerabilities within two weeks as they had in the preceding six months of manual reporting. As of December 15, OSS Scanner had dispatched 85,077 reports, resulting in a 25% overall patch rate (and 36% for high/critical severity).

*图表说明：折线图展示了 2026 年 4 月至 12 月中旬报告的累计修复百分比。高危与严重级漏洞：5 月下旬为 28.4%，6 月下旬为 35.4%，8 月初为 29.9%，8 月下旬为 32.3%，9 月下旬为 34.4%，10 月初为 33.9%；10 月 8 日 OSS Scanner 上线后，该比例在 10 月中旬一度回落至约 24%，随后稳步回升至 35.3%。中危与低危级漏洞：对应日期的修复率分别为 10.5%、16.2%、17.8%、21.4%、22.5% 和 23.0%，10 月下旬降至约 12%，随后回升至 24.7%。*

```
[Line chart of the cumulative percentage of reports patched, April to mid-December 2026. High and critical severity: 28.4% in late May, 35.4% in late June, 29.9% in early August, 32.3% in late August, 34.4% in late September, and 33.9% in early October. After OSS Scanner launched on October 8, it fell to about 24% in mid-October, then rose to 35.3%. Medium and low severity: 10.5%, 16.2%, 17.8%, 21.4%, 22.5%, and 23.0% on the same dates, then a fall to about 12% in late October and a rise to 24.7%.]
```
![Line chart of the cumulative percentage of reports patched, April to mid-December 2026. High and critical severity: 28.4% in late May, 35.4% in late June, 29.9% in early August, 32.3% in late August, 34.4% in late September, and 33.9% in early October. After OSS Scanner launched on October 8, it fell to about 24% in mid-October, then rose to 35.3%. Medium and low severity: 10.5%, 16.2%, 17.8%, 21.4%, 22.5%, and 23.0% on the same dates, then a fall to about 12% in late October and a rise to 24.7%.](./images/213e76eec542.png)

在所有已修复的漏洞中，总体修复时间的中位数为 **6.6 天**，而高危和严重级漏洞的修复中位时间更是缩短至 **4.7 天**。

> The median time to fix across all patches stands at **6.6 days** overall, and **4.7 days** for high- and critical-severity findings.

---

## 扫描深度与检出率

> ## Scan Thoroughness

随后对 OSS Scanner 的多次更新迭代，显著提升了它的漏洞检出能力：

> Subsequent updates to OSS Scanner have significantly increased its discovery yield:

*图表说明：图表标题为“OSS Scanner 如今发现的漏洞数量已是上线之初的近两倍”，对比了三个版本在同一份代码上的漏洞检出量。2026 年 9 月底测试的上线版工作流共发现约 370 个漏洞 (1.0 倍)；11 月版工作流发现约 580 个 (1.6 倍)；12 月版工作流则达到约 730 个 (2.0 倍)。误差棒表示多次重复运行间的正负一个标准差，且各组之间互不重叠。*

```
[Chart titled “OSS Scanner now finds nearly twice as many vulnerabilities as it did at launch.” It plots vulnerabilities found on the same code by three versions. The launch workflow, tested in late September 2026, found about 370 (1.0x). The November workflow found about 580 (1.6x). The December workflow found about 730 (2.0x). Error bars show plus or minus one standard deviation between repeated runs, and they don’t overlap.]
```
![Chart titled “OSS Scanner now finds nearly twice as many vulnerabilities as it did at launch.” It plots vulnerabilities found on the same code by three versions. The launch workflow, tested in late September 2026, found about 370 (1.0x). The November workflow found about 580 (1.6x). The December workflow found about 730 (2.0x). Error bars show plus or minus one standard deviation between repeated runs, and they don’t overlap.](./images/6102a6b267d4.png)

---

## 误报控制与严重程度评级准确率

> ## False Positives and Severity Rating Accuracy

外部专业漏洞研究机构对 OSS Scanner 的部分报告样本进行了独立评估。在 12 月的抽样评估中，100 份严重和高危级漏洞报告里有 99 份通过了 CVD 人工验证标准。

> External vulnerability research firms evaluated samples of OSS Scanner reports. In December, 99 out of 100 critical- and high-severity findings met the CVD validation bar.

*图表说明：网格图标题为“专家评审认可 OSS Scanner 的绝大多数严重程度评级”，对比了工具评级与专家评审对 186 项漏洞发现的评级结果。在工具评为“严重”的 15 项中，专家评定 87% 为严重、7% 为高危、7% 为中危；在评为“高危”的 85 项中，专家评定 11% 为严重、74% 为高危、14% 为中危、1% 为低危；在评为“中危”的 47 项中，专家评定 6% 为高危、83% 为中危、11% 为低危；在评为“低危”的 39 项中，专家评定 21% 为中危、79% 为低危。整体来看，双方评级完全一致的比例为 78%，工具评级偏高的占 11%，偏低的占 11% (百分比经过四舍五入)。*

```
[Grid titled “Expert reviewers agreed with most of OSS Scanner’s severity ratings,” comparing our rating with the expert reviewers’ rating for 186 findings. Of 15 we rated critical, reviewers rated 87% critical, 7% high, and 7% medium. Of 85 we rated high, reviewers rated 11% critical, 74% high, 14% medium, and 1% low. Of 47 we rated medium, reviewers rated 6% high, 83% medium, and 11% low. Of 39 we rated low, reviewers rated 21% medium and 79% low. Across all findings, 78% had the same rating, we rated 11% higher, and we rated 11% lower. Percentages are rounded.]
```
![Grid titled “Expert reviewers agreed with most of OSS Scanner’s severity ratings,” comparing our rating with the expert reviewers’ rating for 186 findings. Of 15 we rated critical, reviewers rated 87% critical, 7% high, and 7% medium. Of 85 we rated high, reviewers rated 11% critical, 74% high, 14% medium, and 1% low. Of 47 we rated medium, reviewers rated 6% high, 83% medium, and 11% low. Of 39 we rated low, reviewers rated 21% medium and 79% low. Across all findings, 78% had the same rating, we rated 11% higher, and we rated 11% lower. Percentages are rounded.](./images/740a70916799.png)

在 **78% 的案例中**，OSS Scanner 的评级与人类安全专家完全一致；即便偶尔出现偏差，几乎也仅相差一个等级。

> Ratings matched expert reviewers in **78% of cases**, and when discrepancies occurred, they almost always differed by only a single level.

---

## 补丁质量

> ## Patch Quality

针对每一个检出的漏洞，Claude 都会生成多个备选修复方案，并在交付给项目方之前，交由第二个 AI 智能体 (AI Agent) 进行严格把关。

> Claude generates multiple fixes per finding, which are vetted by a secondary agent before delivery.

*图表说明：柱状图标题为“Claude 编写的补丁更少出错”，展示了三类已合并修复方案的结果对比。直接采用原始建议补丁 (占合并修复的 17%)：85% 未发现任何问题，5% 引入了新 Bug，10% 修复不完整；与建议补丁相似的修改 (占 49%)：77% 未发现问题，14% 引入了新 Bug，11% 修复不完整 (若直接采用未经修改的建议补丁，本可避免其中 44% 的新 Bug 和 11% 的不完整修复)；维护者自行编写的补丁 (占 34%)：62% 未发现问题，22% 引入了新 Bug，22% 修复不完整 (若采用建议补丁，本可避免其中 82% 的新 Bug 和 64% 的不完整修复)。由于部分修复同时存在两类问题，各项百分比之和可能略高于 100%。*

```
[Bar chart titled “Claude-written patches are less error-prone,” showing outcomes for three kinds of merged fixes. Our exact patch (17% of merged fixes): 85% had no issue found, 5% introduced bugs, and 10% were incomplete. Similar to our patch (49%): 77% had no issue found, 14% introduced bugs, and 11% were incomplete; our unedited patch would have avoided 44% of those bugs and 11% of those incomplete fixes. Maintainer-written (34%): 62% had no issue found, 22% introduced bugs, and 22% were incomplete; our unedited patch would have avoided 82% of those bugs and 64% of those incomplete fixes. Bars can add up to a little over 100% because some fixes had both problems.]
```
![Bar chart titled “Claude-written patches are less error-prone,” showing outcomes for three kinds of merged fixes. Our exact patch (17% of merged fixes): 85% had no issue found, 5% introduced bugs, and 10% were incomplete. Similar to our patch (49%): 77% had no issue found, 14% introduced bugs, and 11% were incomplete; our unedited patch would have avoided 44% of those bugs and 11% of those incomplete fixes. Maintainer-written (34%): 62% had no issue found, 22% introduced bugs, and 22% were incomplete; our unedited patch would have avoided 82% of those bugs and 64% of those incomplete fixes. Bars can add up to a little over 100% because some fixes had both problems.](./images/1ed492f7a1ce.png)

统计数据显示，**85% 由 Claude 编写的补丁** 成功解决了问题且未引发任何新故障，而维护者自行编写的补丁这一比例仅为 62%。不仅如此，维护者手写补丁引入新 Bug 的概率大约是 Claude 的四倍 (22% 对比 5%)。

> Metrics show that **85% of Claude-written patches** addressed issues successfully without introducing new ones, compared to 62% of maintainer-written patches. Furthermore, maintainers' patches were roughly four times as likely to introduce new bugs (22% vs. 5%).

---

## 运行成本

> ## Costs

*图表说明：两张图表统计了 827 个任务包 (Packet) 的数据。左图为每个任务包的 API 成本直方图：最常见的区间为 0 至 2,000 美元 (约 165 个任务包)，随后数量逐渐递减，超过 22,000 美元的任务包寥寥无几，仅有一个超过 36,000 美元；中位数为 7,100 美元。右图为每个任务包的 API 成本与报告问题数的散点图：成本随报告问题数量的增加而上升，大多数任务包包含的问题少于 300 个且成本低于 25,000 美元，最大的一个任务包则报告了超过 600 个问题。*

```
[Two charts covering 827 packets. Left, a histogram of API cost per packet: the most common range is $0 to $2,000, with about 165 packets. Counts then taper off, with few packets above $22,000 and one above $36,000. The median is $7,100. Right, a scatter plot of API cost against issues reported in each packet. Cost rises with the number of issues: most packets have fewer than 300 issues and cost less than $25,000, and the largest has more than 600.]
```
![Two charts covering 827 packets. Left, a histogram of API cost per packet: the most common range is $0 to $2,000, with about 165 packets. Counts then taper off, with few packets above $22,000 and one above $36,000. The median is $7,100. Right, a scatter plot of API cost against issues reported in each packet. Cost rises with the number of issues: most packets have fewer than 300 issues and cost less than $25,000, and the largest has more than 600.](./images/d21ae989bfaa.png)

据估算，OSS Scanner 的 API 总调用成本已达到 **870 万美元**，平均每份报告的成本约为 **79 美元** (高危和严重级漏洞的报告平均成本为 550 美元)。这部分费用全部由 Anthropic 旗下的 *Defender Advantage Fund* 基金全额承担。

> The total estimated cost for OSS Scanner API usage has reached **$8.7 million**, averaging roughly **$79 per report** ($550 for high/critical severities). Anthropic covers these costs via the *Defender Advantage Fund*.

---

## 维护者反馈

> ## Maintainer Feedback

开源项目维护者们普遍对扫描结果的准确率给予了高度评价：

> Maintainers generally praised the quality of the findings:

* *“在大约 120 份漏洞报告中，我没有发现哪怕一例模型凭空捏造的幻觉 (Hallucination) 漏洞……”* —— Ulises Gascón (Express TC 与 Lodash TSC 成员)
* *“……100% 都是真实有效的发现，这对于任何大语言模型 (Large Language Model, LLM) 而言都高得令人震惊……”* —— Jordan Harband (`nvm` 维护者)

> * *“Across roughly 120 reports, I did not find a single hallucinated vulnerability...”* — Ulises Gascón (Express TC and Lodash TSC)
> * *“...100% valid findings, which is shockingly high for any LLM...”* — Jordan Harband (`nvm`)

---

## OSS Scanner 最新功能更新

> ## What’s New in OSS Scanner

结合社区反馈，OSS Scanner 现已推出多项全新功能：

> Based on community feedback, several new features are now available:

1. **GitHub 安全公告集成**：项目方可以选择以私密安全公告 (Security Advisories) 的形式直接接收漏洞报告。
2. **依赖风险通知**：针对项目依赖库中出现的重大安全隐患，提供及时的临时专项告警通知。
3. **自定义规范指南**：允许维护者编写自定义配置文件，用来指定报告的排版格式、表述语气以及补丁生成的约束条件。
4. **严重程度阈值过滤**：支持设置最低严重等级门槛，从而有效过滤低风险的干扰信息。
5. **零检出确认通知**：当扫描顺利执行完毕且未发现任何漏洞时，向维护者发送状态确认通知。

> 1. **GitHub Security Advisories Integration:** Opt-in to receive findings as private security advisories.
> 2. **Dependency Risk Notifications:** Ad hoc notifications regarding major security issues in dependencies.
> 3. **Custom Guidelines:** Define custom files for report layout/tone and patch constraints.
> 4. **Severity Cutoffs:** Set minimum severity thresholds to filter out lower-risk noise.
> 5. **No-Finding Notifications:** Receive updates confirming when scans execute successfully with zero findings.

---

## 结语

> ## Conclusion

OSS Scanner 成功打通了自动化漏洞检测与分诊研判之间的桥梁，帮助开源维护者以更快、更可靠的方式修复安全隐患。欢迎有兴趣参与该计划的开源项目维护者前往 [OSS Scanner 官方网站](https://red.anthropic.com/oss-scanner/) 注册加入。

> OSS Scanner bridges automated detection and triage, enabling open-source maintainers to patch vulnerabilities faster and more reliably. Maintainers interested in participating can sign up on the [OSS Scanner website](https://red.anthropic.com/oss-scanner/).

---

## 脚注

> ## Footnotes

1. **01:** 在今年 4 月之前，只有一小部分 Anthropic 员工利用业余时间手动向开源维护者发送了少量漏洞报告。 [↩](#footnote-ref-1)
2. **02:** 我们通过将“公开确认已修复的报告总数”除以“我们提交的报告总数”来计算修复率。我们通过代码提交记录 (Commit) 或版本发布说明 (Release) 中引用的报告 ID，或比对代码变更与报告内容来识别修复情况。 [↩](#footnote-ref-2)
3. **03:** 要达到我们的 CVD 人工验证标准，某项发现必须是一个具备实际安全影响的真实漏洞，此前尚未被公开披露，且不与我们已发送过的报告重复。 [↩](#footnote-ref-3)
4. **04:** 该成本统计包含了仍在处理中的报告以及针对依赖项风险的通知所产生的费用。 [↩](#footnote-ref-4)

> 1. **01:** Before April, a small group of Anthropic employees manually sent a handful of vulnerability reports to maintainers as a side project. [↩](#footnote-ref-1)
> 2. **02:** We calculate patch rate by dividing the total number of publicly fixed reports by the total we reported. We identify fixes through report IDs cited in commits or releases, or by matching code changes to our reports. [↩](#footnote-ref-2)
> 3. **03:** To meet our CVD human validation bar, an issue must be a real vulnerability with security impact, not already publicly reported, and not a duplicate of one we’ve already sent. [↩](#footnote-ref-3)
> 4. **04:** This includes the cost for reports still in progress and notifications about risks in dependencies. [↩](#footnote-ref-4)

*(勘误说明，2026 年 12 月 22 日更新：文中所有漏洞修复时间的中位数已从 6.4 天更正为 6.6 天。)*

> *(Corrected on December 22, 2026: The overall median time to fix vulnerabilities was corrected from 6.4 to 6.6 days.)*
