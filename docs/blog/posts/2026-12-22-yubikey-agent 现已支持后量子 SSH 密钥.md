---
authors:
  - aitoboxrobot
categories:
  - 产品发布
date: 2026-12-22
hide:
  - navigation
tags:
  - yubikey-agent
  - YubiKey
  - 后量子密码
  - SSH
  - 硬件安全密钥
title: "yubikey-agent 现已支持后量子 SSH 密钥"
---

# yubikey-agent 现已支持后量子 SSH 密钥

> # yubikey-agent, Now with Post-Quantum SSH Keys

### 文章背景与核心概要

随着量子计算技术的不断演进，传统的 256 位椭圆曲线加密体系正面临长期安全性的挑战，整个安全行业也正在加速向后量子密码体系迁移。然而，在硬件安全密钥与服务端系统版本碎片化的当下，如何在两者之间找到既安全又顺滑的过渡方案一直是个难题。近日发布的 **yubikey-agent v0.2.0** 给出了一套务实的答案：它不仅为现有的 YubiKey 4/5 以及即将登场的 YubiKey 6 带来了后量子安全外壳协议 (SSH) 密钥支持，还通过精巧的混合密钥协议和自动化硬件仿真测试框架，帮开发者轻松应对复杂的算法切换。无论你使用的是最新款硬件还是老旧设备，这套更新都能在不牺牲物理按键确认安全性的前提下，为远程服务器登录构建起面向未来的防御屏障。

---

## 摘要

> ## Summary

最新发布的 **yubikey-agent v0.2.0** 正式为现有的 YubiKey 4/5 以及即将推出的 YubiKey 6 硬件带来了后量子 (Post-Quantum) 安全外壳协议 (SSH) 密钥支持。随着安全行业逐步告别传统的 256 位椭圆曲线 (elliptic curves) 算法，这次更新能够针对不同服务器环境生成一套量身定制的密钥组合，帮助用户从容应对复杂的算法选型难题。此外，新版本还在个人身份验证 (Personal Identity Verification, PIV) 小程序 (applet) 上引入了混合密钥 (hybrid keys) 机制，构建了基于底层应用协议数据单元 (Application Protocol Data Unit, APDU) 的可靠自动化测试框架，并对用户体验 (UX) 与并发性能进行了多项关键优化。

> The release of **yubikey-agent v0.2.0** introduces support for post-quantum SSH keys on both current (YubiKey 4/5) and upcoming (YubiKey 6) hardware. As the security landscape shifts away from 256-bit elliptic curves, this update helps users navigate complex algorithm choices by generating a tailored set of keys for different servers. It also introduces hybrid keys on PIV applets, robust automated testing via low-level APDUs, and several key UX and concurrency improvements.

---

## 快速上手

> ## Getting Started

如果你手头有一枚 YubiKey，平时工作又分身乏术，同时还需要登录各种 SSH 服务器，那么操作非常简单：只需先 [安装 yubikey-agent v0.2.0](https://github.com/FiloSottile/yubikey-agent#installation)，然后运行 (或重新运行) 以下命令：

> If you have a YubiKey, limited time, and SSH servers to access, you can simply [install yubikey-agent v0.2.0](https://github.com/FiloSottile/yubikey-agent#installation), (re-)run:

```bash
yubikey-agent -setup
```

接着按照屏幕提示完成配置即可。[^1]

> And follow the on-screen instructions.[^1]

---

## 告别“一招鲜”的通用密钥时代

> ## No More One-Size-Fits-All

在过去，`yubikey-agent` 只需生成一把标准的 NIST P-256 密钥就算大功告成。但放到今天，我们已经不再拥有单一、普适的默认 SSH 密钥类型了——尤其是当你希望充分发挥硬件密钥 (hardware keys) 的安全优势时。[^2]

> Previously, `yubikey-agent` generated a single NIST P-256 key and considered the job done. Today, there is no longer an obvious, universal SSH key type—especially if you want to utilize hardware keys.[^2] 

目前 OpenSSH 唯一正式支持的后量子密钥类型是 `ssh-mldsa44-ed25519` (于 2026 年 10 月在 OpenSSH 10.6 中首次引入)。然而，硬件层面对 Ed25519 算法的 PIV 小程序支持仅限于 2024 年 5 月发布的 YubiKey 5.7 及更高版本。与此同时，OpenSSH 也引入了 `ssh-mldsa87-p384`，不过它要普及到更新节奏较慢的各类系统发行版 (distributions) 还需要一段时间。[^3] 尽管 `ssh-mldsa87-p384` 密钥体积较大且运算偏慢，但其中的椭圆曲线部分在各类硬件上拥有极佳的兼容性，因此能充当通往后量子时代的短期过渡桥梁。

> The only post-quantum key type currently supported by OpenSSH is `ssh-mldsa44-ed25519` (introduced in OpenSSH 10.6, October 2026). However, Ed25519 hardware support is limited to YubiKey 5.7 (May 2024) and later via the PIV applet. Meanwhile, OpenSSH has also introduced `ssh-mldsa87-p384`, though it will take time to reach slower-moving distributions.[^3] Its keys are large and slow, but the elliptic curve component enjoys broad hardware support and offers a brief bridge to the future.

### 按硬件版本定制密钥策略

> ### Tailored Key Strategies by Hardware

为了应对这种软硬件生态碎片化的局面，用户需要生成一组精简的密钥集合，并为每台目标服务器挑选其所支持的最高安全级别选项：

> To handle this fragmentation, users must generate a small set of keys and select the most secure option supported by each specific server:

* **针对 YubiKey 5.7 及以上版本：**
  1. 一把 `ssh-mldsa87-p384` 密钥 (其中 P-384 部分存储在硬件中)
  2. 一把 `ssh-mldsa44-ed25519` 密钥 (其中 Ed25519 部分存储在硬件中)
  3. 一把 `ecdsa-sha2-nistp384` 密钥 (完全存储在硬件中)
* **针对 YubiKey 6 (Beta 测试版)：**[^4]
  1. 一把 `ssh-mldsa44-ed25519` 密钥 (其中 ML-DSA-44 部分存储在硬件中)
  2. 一把 `ecdsa-sha2-nistp384` 密钥 (完全存储在硬件中)
* **针对更早期的 YubiKey：** 仅支持 `ssh-mldsa87-p384` 和 `ecdsa-sha2-nistp384`。

> * **For YubiKey 5.7+:**
>   1. An `ssh-mldsa87-p384` key (P-384 part in hardware)
>   2. An `ssh-mldsa44-ed25519` key (Ed25519 part in hardware)
>   3. An `ecdsa-sha2-nistp384` key (in hardware)
> * **For YubiKey 6 (Beta):**[^4]
>   1. An `ssh-mldsa44-ed25519` key (ML-DSA-44 part in hardware)
>   2. An `ecdsa-sha2-nistp384` key (in hardware)
> * **For Older YubiKeys:** Limited to `ssh-mldsa87-p384` and `ecdsa-sha2-nistp384`.

> ⚠️ **重要安全提示：** 请勿将*所有*密钥都部署到同一台服务器上。身份认证的安全性遵循“木桶效应”，取决于其中最薄弱的一环；如果你的 `authorized_keys` 中仍然保留着较旧的 Ed25519 公钥，那么即使旁边配了高安全性的后量子密钥，也无法提供任何额外的安全防护。

> 💬 [原文引用 / Original Quote]:
> ⚠️ **Important Security Note:** Do not put *all* keys on the same server. Authentication is only as strong as its weakest option; if an older Ed25519 public key remains in your `authorized_keys`, having a high-security post-quantum key alongside it offers no additional protection.

`yubikey-agent` 会自动向 SSH 客户端提供所有可用密钥，[^5] 从而确保无论服务器如何配置都能顺畅登录。如需了解如何安全地测试新密钥类型，请查阅[测试文档](https://github.com/FiloSottile/yubikey-agent#trying-or-choosing-a-specific-key-for-a-server)。

> `yubikey-agent` will automatically offer all keys to SSH,[^5] ensuring seamless logins regardless of server configuration. For guidance on testing new key types safely, check the [testing documentation](https://github.com/FiloSottile/yubikey-agent#trying-or-choosing-a-specific-key-for-a-server).

---

## PIV 小程序上的混合密钥

> ## Hybrid Keys on PIV Applets

尽管混合密钥并非长期身份认证的理想终局方案，但在椭圆曲线算法依然可靠的当前阶段，它提供了一条切实可行的过渡路径，将硬件安全特性与后量子算法有机结合起来。

> While hybrid keys are not ideal for long-term authentication, they provide a practical bridge to combine hardware security with post-quantum algorithms while elliptic curves remain viable. 

硬件安全机制能够强制实施用户确认 (user assent) 机制——即“轻触一次硬件，授权一次登录”，从而防止攻击者在攻破一台主机后，毫无阻碍地横向访问与之相连的所有服务器。通过将混合密钥中较弱的那一半保存在硬件中，而将更强壮的后量子那一半作为常规密钥存储在软件侧，攻击者就必须*同时*攻破你的电脑，*并且*成功破解那个较弱的传统算法，才能得手。

> Hardware security enforces user assent (one touch, one login), preventing an attacker from compromising a machine and effortlessly accessing every connected server. By storing the weaker half of a hybrid key in hardware and the stronger post-quantum half as a regular secret, an attacker would need to *both* compromise the computer *and* crack the weak algorithm.

为了在传统上仅围绕单一“密钥/证书对”设计的 PIV 小程序上实现混合密钥，社区引入了一套全新的规范草案：

> To implement hybrid keys on PIV applets (which are traditionally designed around a single key/certificate pair), a new draft specification has been introduced:

1. **[c2sp.org/piv-data](https://github.com/C2SP/C2SP/pull/402/changes#diff-5d7fd2537dd4364650d7cd024aa4b30579e6905eabd9151ee1b3dcf18c936f2f)：** 利用 PIV Token 上受 PIN 码保护的数据对象 (通常用于存放指纹、人脸图像等生物识别数据) 来存储一把加密密钥，进而安全地封装各个插槽 (slot) 对应的常规数据对象。
2. **[c2sp.org/piv-hybrid](https://github.com/C2SP/C2SP/pull/402/changes#diff-21a7baacc8ce85b7c9cefd6b6f1ae553d674b5ae51698c16be7ccba9ce584a85)：** 将混合密钥中由软件托管的那一半私钥存入上述封装对象内部，同时将对应的公钥写入 X.509 证书扩展 (X.509 certificate extension) 字段中。

> 1. **[c2sp.org/piv-data](https://github.com/C2SP/C2SP/pull/402/changes#diff-5d7fd2537dd4364650d7cd024aa4b30579e6905eabd9151ee1b3dcf18c936f2f):** Uses a PIN-protected object on a PIV token (normally reserved for fingerprints, facial images, etc.) to store an encryption key that securely seals per-slot regular objects.
> 2. **[c2sp.org/piv-hybrid](https://github.com/C2SP/C2SP/pull/402/changes#diff-21a7baacc8ce85b7c9cefd6b6f1ae553d674b5ae51698c16be7ccba9ce584a85):** Stores the software-backed private half of the hybrid key inside the sealed object, while placing the public key in an X.509 certificate extension.

---

## 健壮的自动化测试框架

> ## Robust Testing Framework

测试高度依赖物理硬件的软件向来颇具挑战。v0.2.0 版本引入了一套精密的内部测试框架，在底层 APDU 协议层实现了一个高保真的**虚拟 YubiKey (fake YubiKey)**，从而彻底攻克了这一难题。

> Testing software that relies heavily on physical hardware can be challenging. Version 0.2.0 solves this by introducing a sophisticated internal testing framework featuring a low-level APDU-layer **fake YubiKey**. 

这套测试套件 (test harness) 会同时在真实硬件和软件模拟器 (software emulator) 上并行跑测，确保两者返回完全一致的响应，并能够安全地复现不同固件 (firmware) 版本以及各类历史遗留缺陷。

> The test harness runs side-by-side on both real hardware and the software emulator to ensure identical responses, emulating various firmware versions and historical bugs safely. 

![Three YubiKeys, variously labeled, plugged into a USB hub](./images/632d03e0b1a0.jpg)

---

## v0.2.0 的其他实用改进

> ## Other Goodies in v0.2.0

* **多 YubiKey 并行支持：** 现在你可以同时插入并使用多枚 YubiKey。
* **共享连接机制：** 后台代理改用短暂的共享连接模式，让 `ykman` 和 `age-plugin-yubikey` 等并发工具能够无缝协同运行。
* **Linux 体验优化：** 改进了 PIN 码处理逻辑，简化了与 `age-plugin-yubikey` 的集成流程，并支持为 `pinentry` 自动检测 `$DISPLAY` 环境变量。
* **固件缺陷规避：** 针对 5.4.3 以前版本 YubiKey 固件中曾存在的数据丢失高危缺陷，内置了相应的规避方案。

> * **Multi-YubiKey Support:** You can now use multiple YubiKeys simultaneously.
> * **Shared Connections:** The agent uses brief shared connections, allowing concurrent tools like `ykman` and `age-plugin-yubikey` to run seamlessly.
> * **Improved Linux UX:** Better PIN handling, streamlined integration with `age-plugin-yubikey`, and automatic detection of `$DISPLAY` for `pinentry`.
> * **Bug Mitigations:** Workarounds for critical pre-5.4.3 YubiKey firmware bugs that previously risked data loss.

---

## 水下风光

> ## The View from Underwater

在紧锣密鼓推进后量子功能开发的间隙，作者还抽空去进行了一次水肺潜水：

> Between post-quantum implementation sprints, there was time for a quick scuba dive:

![Underwater picture of a moray eel just swimming around against a coral reef.](./images/90c8d3b1a28b.jpg)

---

## 脚注

> ## Footnotes

[^1]: 我怀疑阻碍 yubikey-agent 进一步普及的最大原因，其实是根本没人会专门写一篇长篇技术博客来介绍如何用它配置 YubiKey——毕竟整个教程加起来也就三行字。

> [^1]: I suspect the biggest limit to yubikey-agent’s success is that no one ever writes a long, technical blog post about how to set up a YubiKey with it, because it would be three lines.

[^2]: 有一段时间，OpenSSH 原生的 FIDO2 支持曾是使用硬件 SSH 密钥最便捷的方案，我自己对 yubikey-agent 的兴趣也一度有所降温。但如今我们必须告别 P-256/Ed25519 并向后量子 (PQ) 演进，yubikey-agent 再次成为了配合 SSH 使用 YubiKey 最简单、最安全的方式。这也算件值得高兴的事吧？

> [^2]: For a while, native FIDO2 support in OpenSSH has been the most convenient way to use hardware SSH keys, and my interest in yubikey-agent had waned. Now that we need to move away from P-256/Ed25519 and to PQ, yubikey-agent is again the easiest, most secure way to use YubiKeys with SSH. Yay, I guess?

[^3]: 欢迎来问我对这种发行版分发模式在 2026/2027 年是否还行得通的看法！

> [^3]: Ask me about whether I think this distribution model is/will be tenable in 2026/2027!

[^4]: 利益相关声明：Yubico 免费向我寄送了几枚 Beta 测试版的后量子密码 (Post-Quantum Cryptography, PQC) YubiKey 用于测试。

> [^4]: Full disclosure: Yubico sent me a few beta PQC YubiKeys to test for free.

[^5]: 令人头疼的是，`ssh-copy-id` 偏偏会做我们最不希望它做的事：把代理提供的每一把密钥全都上传到服务器。真希望有哪位热心开发者能做一个新版 `ssh-copy-id`，只上传服务器所支持的最安全的那一把密钥。

> [^5]: Annoyingly, `ssh-copy-id` will do exactly what we don’t want: it will upload every key offered by the agent. Someone who is not me should make an `ssh-copy-id` version that uploads the most secure key supported by a server.
