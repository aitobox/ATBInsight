---
authors:
  - aitoboxrobot
categories:
  - 研究解读
date: 2026-12-05
hide:
  - navigation
tags:
  - PyTorch
  - AMP
  - 混合精度训练
title: "GradScaler 内爆之谜：被过滤的 NaN 梯度如何变成 NaN 权重"
---

# GradScaler 内爆之谜：被过滤的 NaN 梯度如何变成 NaN 权重

> # The GradScaler Implosion: How Filtered-Out NaN Gradients Became NaN Weights

### 文章背景与核心概要

在深度学习中，自动混合精度 (Automatic Mixed Precision, AMP) 技术通过使用半精度浮点数 FP16 来大幅加速模型训练并降低显存占用，而 PyTorch 中的 `GradScaler` 正是为此保驾护航的关键组件——它负责缩放梯度以防数值下溢，并在出现 `NaN` 或无穷大梯度时果断跳过更新。然而，本文作者在训练权重绑定模型时却遭遇了一个令人费解的“反直觉”崩溃：明明有 `GradScaler` 拦截异常梯度，模型权重却依然在一夜之间全部变成了 `NaN`。通过深入剖析源码与追踪训练日志，作者揭开了隐藏在浮点数下溢背后的致命连锁反应：当训练持续不稳定时，缩放因子会一路缩水至零；一旦某个幸运的训练步意外算出了正常的有限损失，`GradScaler` 就会在还原梯度时执行“除以零”操作，硬生生造出 `NaN` 更新并瞬间污染全部模型权重。尽管这种崩溃只发生在模型早已严重发散的绝境之中，但它生动揭示了混合精度训练底层机制中一个极易被忽视的边界陷阱。

---

*深入探究 PyTorch 的自动混合精度机制、隐藏在 `GradScaler` 中的边界漏洞，以及逐渐归零的梯度缩放因子如何将原本正常的有限更新变成一场灾难。*

> *An investigative look into PyTorch's Automatic Mixed Precision (AMP), a hidden edge-case in `GradScaler`, and how dying gradient scales can turn finite updates into a disaster.*

---

## 核心摘要

> ## Executive Summary

在使用 PyTorch 的自动混合精度 (Automatic Mixed Precision, AMP) 工具训练一个权重绑定模型 (weight-tied model) 时，作者遇到了一个意想不到的异常现象：尽管大家普遍认为 `GradScaler` 专门负责过滤掉非有限梯度 (non-finite gradients)，但模型权重却突然全部变成了 `NaN` (Not a Number，非数值)。

> While training a weight-tied model using PyTorch's Automatic Mixed Precision (AMP) tools, the author noticed something unexpected: model weights were suddenly becoming `NaN` (Not a Number), despite understanding that `GradScaler` is specifically designed to filter out non-finite gradients.

深入翻阅源码后，一个极其反直觉的失效模式浮出了水面：

> Digging into the source code revealed a counter-intuitive failure mode:

1. 当训练陷入长期不稳定状态时，接连不断出现的 `NaN` 损失会导致 `GradScaler` 反复将缩放因子 ($S$) 减半，直到它发生数值下溢 (underflow) 并彻底归 **零**。
2. 如果此时训练过程恰巧遇到一个损失值完全正常的训练步，在 $S = 0$ 的状态下，`GradScaler` 会在反缩放 (unscaling) 阶段尝试用梯度除以零。
3. 这一操作会从原本“健康”的有限梯度中凭空制造出 `NaN` 更新量，瞬间污染并摧毁所有模型权重。
4. **关键前提：** 虽然从技术原理上看这是浮点数下溢引发的奇特漏洞，但它只会在模型已经出现灾难性发散时才会触发——换句话说，这场训练其实早在一开始就注定失败了。

> 1. When a training run hits prolonged instability, continuous `NaN` losses cause `GradScaler` to repeatedly halve its scaling factor ($S$) until it underflows to **zero**.
> 2. If the training run ever encounters a step with completely finite losses while $S = 0$, `GradScaler` attempts to divide the gradients by zero during the unscaling phase.
> 3. This creates `NaN` updates out of thin air from otherwise "good" gradients, instantly corrupting all model weights.
> 4. **The Catch:** While technically a quirk of floating-point underflow, this only happens when a model is already catastrophically diverging—meaning the training run was likely doomed anyway.

---

## 问题所在：有限的更新，无限的崩塌

> ## The Problem: Finite Updates, Infinite Failure

在探索 [logit lens](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens) 的研究过程中，作者尝试训练一个权重绑定模型，结果发现这类模型出了名地“娇气”。只要超参数设置稍微偏差一点，损失值就会迅速飙升进无穷大的深渊。然而，当作者检查一次失败训练的最终检查点 (checkpoint) 时，却惊愕地发现**模型权重本身**竟然全都变成了 `NaN`。

> While training a weight-tied model as part of an exploration into the [logit lens](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens), these models proved notoriously finicky. Get your hyperparameters slightly wrong, and they quickly head into infinite loss territory. However, inspecting the final checkpoint of a failed run revealed that **the weights themselves** had all become `NaN`.

既然当时已经开启了 AMP，`GradScaler` 按理说应该把所有非有限梯度过滤掉才对。哪怕某一步的损失值算出了 `NaN`，对应的梯度也绝不该被更新到权重上；能够放行通过的理应只有正常的有限梯度。可为什么对有限权重进行有限更新，最终却把权重变成了非有限的 `NaN` 呢？

> Since AMP was active, the `GradScaler` should have filtered out non-finite gradients. Even if the loss yielded a `NaN`, those gradients should never have been applied to the weights; only finite gradients would pass through. How could finite updates to finite weights make them non-finite?

为了追查问题的根源，作者引入了一套自定义日志记录机制，在每一个全局步数 (global step) 自动记录模型中每个具名参数的 L2 范数 (L2 norm)：

> To track down the issue, a custom logging mechanism was introduced to capture the L2 norm for each named parameter in the model at every global step:

```python
if log_model_norms and rank == 0:
    with torch.no_grad():
        norms = {name: p.norm().item() for name, p in model.named_parameters()}
        with open(run_dir / "model-norms.jsonl", "a") as f:
            json.dump(
                {"global_step": global_step, "norms": norms},
                f
            )
            f.write("\n")
```

持续运行训练直到模型发散，监控曲线揭示出了一条完全出乎意料的轨迹：

> Running the training until divergence revealed an unexpected trajectory:

![模型参数的 L2 范数先是趋于稳定，随后在全局第 17,186 步瞬间全部翻转为 NaN](./images/e09d7b1b8c84.png)

参数范数并没有像通常那样逐渐失控膨胀，而是先增长、随后趋于稳定，紧接着却**在某一个单步内同时全部切换成了 `NaN`** (发生于全局第 17,186 步)。要弄明白这究竟是怎么一回事，我们必须掀开引擎盖，深入 PyTorch 的 `GradScaler` 内部一探究竟。

> Rather than blowing up gradually, the norms grew, stabilized, and then **all switched over to `NaN` simultaneously in a single step** (global step 17,186). To understand how this happened, we have to look under the hood of PyTorch's `GradScaler`.

---

## `GradScaler` 是如何工作的

> ## How the `GradScaler` Works

为了高效地使用 PyTorch 的自动混合精度功能，标准的训练步骤通常会利用自动类型转换 (autocasting) 和梯度缩放来进行封装：

> To use PyTorch's Automatic Mixed Precision (AMP) effectively, standard training steps are wrapped using autocasting and scaling:

```python
scaler = torch.amp.GradScaler()

# Inside the training loop:
with torch.amp.autocast(device_type=device.type, dtype=torch.float16):
    logits = model(inputs)
    loss = torch.nn.functional.cross_entropy(
        logits.flatten(0, 1), targets.flatten()
    )

scaler.scale(loss).backward()
scaler.step(optimizer)
scaler.update()
```

### FP16 与 FP32 的精度鸿沟

> ### The Precision Mismatch of FP16 vs FP32

这背后的底层挑战在于，FP16 (16-bit floating point，16 位浮点数) 的动态范围远小于 FP32 (32 位浮点数)：

> The underlying challenge is that FP16 (16-bit floating point) has a much smaller dynamic range than FP32:

* **FP16 范围：** $-65,504$ 到 $+65,504$ (最小正规数：$\approx 6.1 \times 10^{-5}$)
* **FP32 范围：** $\pm 3.4 \times 10^{38}$ (最小正规数：$\approx 1.2 \times 10^{-38}$)

> * **FP16 range:** $-65,504$ to $+65,504$ (smallest normal number: $\approx 6.1 \times 10^{-5}$)
> * **FP32 range:** $\pm 3.4 \times 10^{38}$ (smallest normal number: $\approx 1.2 \times 10^{-38}$)

正是由于这种动态范围的不匹配，FP16 中的微小数值很容易发生下溢而归零，而较大数值则会发生上溢 (overflow) 并变成无穷大。

> Because of this mismatch, small values in FP16 can underflow to zero, and large values can overflow to infinity. 

### 梯度缩放的运转机制

> ### Gradient Scaling Mechanics

为了防止反向传播过程中在 FP16 精度下发生梯度下溢，`GradScaler` 会在计算梯度之前，先将损失乘以一个缩放因子 $S$：

> To prevent backward pass underflows in FP16, `GradScaler` multiplies the loss by a scaling factor $S$ before computing gradients:

$$\mathcal{L}' = S \cdot \mathcal{L}$$

当我们针对权重 $w$ 计算缩放后的梯度 $g'$ 时，得到的结果就是：

> When we calculate the scaled gradient $g'$ with respect to a weight $w$:

$$g' = \frac{\partial}{\partial w}(S \cdot \mathcal{L}) = S \cdot \frac{\partial \mathcal{L}}{\partial w} = S \cdot g$$

为了还原出真实的梯度 $g$，缩放器会在优化器执行更新前的那一刻，将梯度再除以 $S$ (即 $g = g' / S$)。

> To recover the true gradient $g$, the scaler divides the gradients by $S$ right before the optimizer step ($g = g' / S$). 

* **如果检测到非有限梯度：** `scaler.step(optimizer)` 会彻底跳过本次优化器更新，随后 `scaler.update()` 会将 $S$ 乘以一个退避系数 (`backoff_factor=0.5`)，从而调低缩放倍数。
* **如果所有梯度都正常：** 在连续成功运行一定步数 (`growth_interval=2000`) 之后，缩放器会将 $S$ 乘以增长系数 (`growth_factor=2.0`)，积极向上试探更高的数值精度上限。

> * **If non-finite gradients are found:** `scaler.step(optimizer)` skips the optimizer step entirely, and `scaler.update()` multiplies $S$ by a backoff factor (`backoff_factor=0.5`) to lower the scale.
> * **If gradients are clean:** After a set number of successful steps (`growth_interval=2000`), the scaler increases $S$ (`growth_factor=2.0`) to aggressively test for higher precision limits.

尽管这套机制能够成功拦截上溢问题 (通常表现为梯度中出现 `NaN` 或 `inf`)，但它对下溢却几乎“视而不见”——因为在数值计算看来，零本身完全是一个合法的梯度值。

> While this mechanism successfully catches overflows (manifested as `NaN` or `inf` gradients), it treats underflows as "invisible" because zeros are technically valid gradient values.

---

## `GradScaler` 的失效模式

> ## The `GradScaler` Failure Mode

那么，如果缩放因子 $S$ 一路降到彻底变成 **零**，会发生什么呢？

> What happens if the scale $S$ drops low enough to become **zero**?

当 $S = 0$ (或者小到其倒数在计算时直接溢出为无穷大) 时，缩放器在执行反缩放步骤时会将梯度乘以 `inv_scale`。由于 `NaN` 检查是在除法计算*之前*进行的，正常的有限梯度一旦遇上为零或无穷大的缩放状态，就会直接算出 `NaN` 更新量。随后，缩放器便会将这批新鲜出炉的 `NaN` 更新直接送入优化器，把所有权重彻底毁掉。

> If $S = 0$ (or becomes so small that its reciprocal evaluates to infinity), the scaler executes its unscaling step by multiplying gradients by `inv_scale`. Because the `NaN` check evaluates *before* the division, a finite gradient combined with a zero/infinite scale yields a `NaN` update. The scaler then passes these freshly minted `NaN` updates directly to the optimizer, trashing the weights.

通过测试可以清楚地看到，这套机制在这种极端情况下有多么脆弱：

> Through testing, it becomes clear how vulnerable this is:

* 如果从默认缩放因子 (例如 `4096.0`) 出发，只要连续出现一系列触发 `NaN` 的训练步，缩放因子就会不断减半，大约只需 **162 步** 就会彻底下溢为 `0`。
* 更糟糕的是，在 PyTorch 中求该缩放因子的倒数，仅仅 **140 步** 后就会直接撞上 `torch.inf` (无穷大)。
* 而且这些出错的步数甚至不需要连续出现；只要它们发生的频率高于 `growth_interval` 能够“自愈”恢复的速度，缩放器就会陷入一条致命的死亡螺旋。

> * Starting with a default scale (e.g., `4096.0`), a prolonged series of `NaN`-inducing steps will halve the scale repeatedly until it underflows to `0` after roughly **162 steps**.
> * Even worse, taking the reciprocal in PyTorch hits `torch.inf` after only **140 steps**.
> * These bad steps do not even need to be consecutive; as long as they happen faster than the `growth_interval` can heal them, the scaler enters a fatal downward spiral.

---

## 复盘故障现场

> ## Diagnosing the Run

回到我们最初的那次训练，把缩放因子的变化曲线画出来，崩溃发生的精确瞬间立刻一目了然：

> Returning to our training run, plotting the scaling factor reveals the exact moment of collapse:

![缩放因子在第 15,000 步之后不久发生断崖式崩塌](./images/41d40c395650.png)

将故障发生的时间窗口局部放大来看：

> Zooming in on the failure window:

![缩放因子在第 15,000 步之后发生崩塌的局部放大视图：第 15,300 步至第 15,600 步](./images/e7f0ff7abadc.png)

* **第 15,369 步：** 模型进入永久性的异常状态，每一个微批次 (microbatch) 都会算出 `NaN` 损失。
* **第 15,509 步** (140 步之后)：缩放因子跌至极低水平，计算其倒数时直接变成了无穷大。
* **第 15,531 步** (162 步之后)：缩放因子彻底下溢为零。
* **第 17,186 步：** 纯属巧合之下，这一步终于算出了一组完全有限的正常损失值。缩放器毫无察觉地将它们乘以零缩放因子，接着在反缩放时执行了“除以零”操作，硬生生造出 `NaN` 梯度并送去更新模型——瞬间覆盖并摧毁了全部权重。

> * **Step 15,369:** The model entered a permanent state where every microbatch produced a `NaN` loss.
> * **Step 15,509 (140 steps later):** The scale fell low enough that computing the reciprocal resulted in infinity.
> * **Step 15,531 (162 steps later):** The scale underflowed entirely to zero.
> * **Step 17,186:** By pure chance, a step finally produced completely finite losses. The scaler blindly multiplied them by a scale of zero, unscaled via division-by-zero, generated `NaN` gradients, and applied them to the model—overwriting all weights instantly.

---

## 结语：这重要吗？

> ## Conclusion: Does It Matter?

正如 PyTorch 核心开发者 `ptrblck` 所指出的那样：“如果你的模型开始输出 NaN 值，那这次训练通常就已经彻底坏掉了，我也不知道模型还能否以某种方式从这种状态中恢复过来。”

> As noted by PyTorch core developer `ptrblck`:
>
> 💬 [原文引用 / Original Quote]:
> *"If your model outputs NaN values, the training is generally broken and I don’t know if the model can somehow recover from it."*

虽然发现这一行为揭示了 `GradScaler` 中一个耐人寻味的边界情况，但归根结底，它只是某个更深层次问题的下游表象：**模型在这之前其实早已发散了**。

> While discovering this behavior reveals an intriguing edge case in `GradScaler`, it is ultimately a downstream symptom of a deeper issue: **the model had already diverged**. 

无论你的模型是因为损失爆炸、超参数配置失误，还是权重绑定带来的不稳定性而失败，只要训练开始持续产生 `NaN` 损失，这次训练就已经“回天乏术”了。缩放器最后那记“除以零”的操作，不过是给垂死的模型来了一个痛快的了断。不过，搞清楚为什么一次故障会以“原本完好无损的有限梯度突然变成 `NaN` 权重”这种诡异形式爆发出来，依然能为我们调试混合精度架构提供极其宝贵的洞察。

> Whether your model fails because of exploding losses, hyperparameter misconfigurations, or weight-tying instability, a run that produces constant `NaN` losses is already dead. The scaler's final division-by-zero act is merely putting the model out of its misery. However, understanding *why* the failure manifests as pristine finite gradients suddenly turning into `NaN` weights provides invaluable insight when debugging mixed-precision architectures.
