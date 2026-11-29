---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-11-30
hide:
  - navigation
tags:
  - WebAssembly
  - WebCodecs
  - 4K UHD
  - 蓝光播放
  - 硬件解码
title: "Laserweb：在浏览器中直接解码与播放 4K UHD 蓝光光盘"
---

# Laserweb：在浏览器中直接解码与播放 4K UHD 蓝光光盘

> # Laserweb: Decoding and Playing 4K UHD Blu-ray Discs in Your Browser

### 文章背景与核心概要
如今的现代网页浏览器已经演进为一个近乎全能的操作系统，而 Laserweb 项目则将这一底层能力推向了令人惊叹的极致——直接在浏览器标签页中驱动实体光驱，流畅解码播放 4K UHD 蓝光与 DVD 光盘。该项目巧妙融合了 WebAssembly (Wasm) 、WebCodecs 以及 WebSockets 技术，在无需对视频流进行二次重编码的情况下，直接调取设备底层 GPU 算力实现硬件加速解码。作者通过在本地运行轻量守护进程透传 SCSI 驱动指令，不仅让现代 PC 能够原盘直出，甚至连发布近 9 年的老旧安卓平板都能焕发新生、流畅播放超高清画面。这项概念验证项目不仅展现了现代 Web 标准的惊人潜力，更为推动数字版权法案中争取消费者合法使用权提供了极具说服力的技术实证。

---

## 核心摘要

> ## Summary

**Laserweb** 是一个实验性的概念验证项目，它充分利用了包括 WebAssembly (Wasm) 、WebCodecs 和 WebSockets 在内的现代 Web 技术，无需进行二次转码，就能在网页浏览器中直接依靠硬件加速解码并播放 DVD、标准蓝光 (Blu-ray) 以及 4K UHD 蓝光光盘。通过在本地运行一个负责转发光驱 SCSI 指令的守护进程，Laserweb 让 Windows、Linux、Android、iOS 以及 ChromeOS 等各类现代设备与老旧设备都能获得高质量的实体介质播放体验。

> **Laserweb** is an experimental proof-of-concept project that leverages modern web technologies—including WebAssembly, WebCodecs, and WebSockets—to decode and play DVDs, standard Blu-rays, and 4K UHD Blu-rays directly inside a web browser with hardware acceleration and no re-encoding. Operated via a local daemon that forwards SCSI commands from an optical drive, Laserweb brings high-quality physical media playback to modern and legacy devices alike, spanning platforms like Windows, Linux, Android, iOS, and ChromeOS.

---

## 项目引言

> ## Introduction

大语言模型 (Large Language Model, LLM) 是一项奇妙的技术，它能让我把那些听起来有些傻气、实现起来极为复杂，但在技术上完全可行的狂想，变成一个个略显离谱却能真正跑通的概念验证 (Proof of Concept, PoC) 原型。

> LLMs are a wonderful technology that lets me turn dumb, difficult, but technically possible ideas into dumb but functional proofs of concept.

当我在推进 [Optical Endgame](https://opticalendgame.jayd.ml/) 项目 (向美国国会图书馆提交申请，呼吁允许绕过实体光盘的数字版权管理 DRM 限制) 时，我突然意识到：如今的现代网页浏览器，其实早已具备了在浏览器内部解码并播放 DVD、蓝光和 4K UHD 蓝光光盘所需的全部核心能力：

> It occurred to me when I was working on [Optical Endgame](https://opticalendgame.jayd.ml/) (my petitions to the Library of Congress to allow circumventing DRM on optical media) that a web browser should have everything it needs to decode and play DVD, Blu-ray, and 4K UHD Blu-ray in the browser:

* **WebAssembly**：允许我们直接复用现有的 `libbluray` 和 `libdvdread` 开源库，从而解析光盘文件系统并发送底层 SCSI 指令；
* **WebSockets**：为光驱与浏览器之间构建了一条双向数据通信隧道；
* **WebCodecs**：支持利用硬件加速能力，直接流畅解码 1080p 及 4K 规格的 H.264 与 H.265 (HEVC) 视频流；
* 对于其他浏览器原生不支持的编码格式，我们完全可以将 FFmpeg 编译为 Wasm 模块来进行软件解码兜底；
* 我们只需精心设计一套数据缓冲与音视频流同步逻辑，就能确保画面与声音严丝合缝、完全同步。

> * **WebAssembly** allows you to use existing `libbluray` and `libdvdread` to parse the disc’s filesystem and issue SCSI commands.
> * **Websockets** allow you to have a bidirectional tunnel for data.
> * **WebCodecs** allow you to decode 1080p/4K H.264 and H.265 with hardware acceleration.
> * We can just compile ffmpeg to wasm for other codecs that don’t work.
> * We just need a bunch of careful buffering and stream synchronization logic to make sure audio and video stay in sync.

借助一个本地后台守护进程 (Daemon) ，浏览器不仅能与之建立连接，还能把 SCSI 指令直接透传给实体光驱。这意味着浏览器能够远程接管并驱动物理光驱，在完全无需重编码的情况下，为你带来原汁原味的高画质与极致流畅的呈现效果。正因这一切都直接运行在浏览器内部，只要设备配备了支持硬件加速解码的现代浏览器，就能立刻原盘直出播放大片！

> With the help of a daemon that the browser connects to and forwards SCSI commands to the drive, the web browser can operate the optical drive remotely, giving you a maximum quality, efficient presentation in your browser with no re-encoding. And since it just runs in a browser, any relatively up-to-date browser on a device with hardware-accelerated decoding can now play a movie.

隆重登场：Laserweb！

> Presenting: Laserweb!

![Laserweb dvd style logo](./images/777a0627982e.png)

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/M2-owak_3Cs?si=nNpBS4iraaPap_m9" frameborder="0" allowfullscreen="" sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"></iframe>

当你只是在浏览器里新建了一个标签页，耳边却随即传来实体光驱电机加速旋转、磁头咔哒寻道的机械声，这种奇妙的体验令人忍俊不禁。用最前沿的现代 Web 技术，去操控一个仿佛属于上世纪古老米黄色台式机时代的光盘驱动器，这种时空交错的反差萌简直妙不可言。

> There is something deeply amusing about opening a browser tab and hearing an optical disc drive spin up and start seeking. The anachronism is delicious to be using this modern webtech to drive a disc drive like we’re in the beige PC era.

Laserweb 已经在以下格式介质上完成了实测：
* DVD
* 1080p 分辨率的 H.264 蓝光光盘
* 4K UHD 超高清蓝光光盘

> Laserweb has been tested with:
> * DVD
> * H.264 Blu-ray at 1080p
> * 4K UHD Blu-ray

测试覆盖的平台与设备包括：
* Chrome 与 Firefox 浏览器 (请注意，在 Linux 平台下可能需要进行额外折腾才能开启 H.265 硬件解码支持)
* Linux, Windows 10, ChromeOS, MacOS 系统
* 一台发布已近 9 年、运行 Android 系统的三星 Galaxy Tab S3 平板
* 搭载 iOS 27 的 iPhone 12 (注：原文版本号或为幽默夸张)
* 运行最新 LineageOS 的 Moto G (2021) 手机

> On:
> * Chrome and Firefox (note that on Linux, you may have to do hackery to enable H.265 decoding)
> * Linux, Windows 10, ChromeOS, MacOS
> * A 9-year-old Galaxy Tab S3 running Android
> * iPhone 12 on iOS 27
> * Moto G 2021 running the latest LineageOS

令人惊叹的是，为了让 `libbluray` 和 `libdvdread` 能够在浏览器中通过网络远程运作，实际上所需改动的代码极其微小，这充分印证了这些底层库本身的架构设计是何等优雅。事实上，对它们进行的大部分代码修补，反而是在剥离对 `libdvdcss` 和 `libaacs` 解密库的支持 (详见后文说明) 。

> I was impressed with how few changes `libbluray` and `libdvdread` needed to work in a browser remotely over a network. That points to excellent library design. Most of the patching that had to be done to them was actually to remove support for `libdvdcss` and `libaacs` (see below).

---

## 顺带倡议：支持 Optical Endgame 行动

> ## Quick Plug: Optical Endgame

制作这个项目的初衷，其实是为我向美国版权局 (Copyright Office) 提交请愿材料提供实证依据，旨在为广大消费者争取合法绕过光盘数字版权管理 (DRM) 的权利。材料提交的截止日期仅剩大约一周，我现在迫切需要征集更多真实用户的声音，希望大家能提交反馈，陈述 DRM 技术是如何阻碍消费者对自己花钱买来的实体介质进行合法、合理使用的。

> This was created to serve as evidence for my filings with the Copyright Office advocating for consumers to be able to bypass disc DRM. The filing deadline is in about a week, and what I’m missing now are people willing to submit a comment describing how DRM is blocking reasonable and lawful use of media they paid for.

> 💬 [原文引用 / Original Quote]:
> **如果您符合以下任何一种情况，请尽快通过邮件联系我：`opticalendgame@jayd.ml`！**
>
> **If any of the following applies to you, please reach out to me at `opticalendgame@jayd.ml`! ASAP**

* 你是否曾经在 PC 电脑上通过 CyberLink PowerDVD 或 Corel WinDVD UHD BD 播放过超高清 (UHD) 4K 蓝光光盘？
* 你手头是否有不借助 VLC 就无法在电脑或移动设备上播放的光盘 (例如在 ChromeOS, SteamOS, Linux, MacOS, Android, iOS, iPadOS 上) ？
* 你是否拥有正在逐渐损坏失效的光盘 (例如《怪奇物语 / Stranger Things》套装) ，迫切需要制作个人数字备份？
* 你是否曾购买过附带数字兑换码的光盘，结果发现兑换码无法使用或后续被发行方强行注销 (例如 Funimation 的事件) ？
* 你是否拥有一台早已停产的 PC 光驱 (如内置 4K UHD 蓝光光驱、DVD 光驱或 HD-DVD 光驱) ，想赶在光盘盘片老化降解前完成影片备份？
* 你是否购买过含有敏感成人镜头、并希望通过 Clearplay 或 Vidangel 等工具进行适龄过滤播放的电影？
* 你是否收藏了已进入或即将进入公有领域的电影光盘，并希望对其进行合法拷贝？
* 你是否需要从 4K UHD 蓝光光盘中提取一小段视频片段用于二创内容 (如视频杂谈、纪录片、YouTube 视频) ？

> * Did you ever play Ultra High Definition (UHD) 4K Blu-rays on PC via CyberLink PowerDVD or Corel WinDVD UHD BD?
> * Do you own discs that you can’t play on your computer without VLC - like on ChromeOS, SteamOS, Linux, Mac OS, Android, iOS, iPad OS?
> * Do you have discs that are actively failing (like Stranger Things box sets) where you need to make a personal backup?
> * Did you buy a disc with a digital movie code that didn’t work or was later revoked (like what Funimation did)?
> * Do you own a PC disc drive that is out of production - like a PC 4K UHD Blu-ray drive, DVD drive, or HD-DVD drive and want to back up your movies before they start to degrade?
> * Do you have movies with explicit content that you’d like to filter - like using Clearplay or Vidangel?
> * Do you own a movie on disc that is in the public domain or about to enter the public domain you’d like to copy?
> * Do you need a short clip from a 4K UHD Blu-ray to make content (video essay, documentary, YouTube video)?

---

## 技术内幕与实战洞察

> ## Technical Insights

### 编解码器支持与兼容性挑战

> ### Codecs

在实现过程中，WebCodecs 暴露出大量极其隐蔽的 Bug 以及各设备的专属怪癖——可怜的 LLM 助理不得不耗费数小时逐一排查适配各种 Android 设备上的平台级奇异行为，才最终实现了流畅播放。不过令人欣喜的是，那台古董级的 Android 平板本身竟然带有硬件级 HEVC (H.265) 解码器，成功在它那块出色的 OLED 屏幕上完美播放了 4K 光盘！

> There were a ton of subtle bugs around WebCodecs and device-specific quirks—the poor LLM had to spend hours figuring out all of the platform-specific oddities on these Android devices to get smooth playback. But the ancient Android tablet has an HEVC decoder in hardware and can play 4K discs on its beautiful OLED display!

对于 DVD 介质，由于现代浏览器本身并未内置 MPEG-2 视频解码器，因此其视频画面必须完全由软件解码承担；此外，绝大多数光盘音频编码同样全面依赖软解。本着整活探索的心态，我也顺手塞进去了 H.264 和 H.265 的纯软件解码器。在 Chromebook 上 (虽然硬件本身支持 H.265，但 ChromeOS 并没有向网页端开放该接口) ，基于 Wasm 的纯软解帧率惨不忍睹地跌到了约 0.3 FPS，场面堪称滑稽；不过，只要你的机器配置足够强劲，纯软件实现的 H.264 解码器居然还真的能勉强流畅跑起来。

> DVD needs video decoded in software, since browsers don’t ship codecs for MPEG-2, and audio codecs need software decoding across the board. I also did include software H.264 and H.265 decoders for the lulz. On the Chromebook (which has H.265 in hardware but ChromeOS doesn’t expose it), the software WASM decoder gets about 0.3 FPS—hilarious. The software H.264 decoder actually kind of works on a swanky enough machine.

AI 助手还声称自己在 Chrome 的 WebCodecs 执行链路中抓到了两个底层的 Bug，不得不专门编写规避逻辑进行绕行，这很可能也是 Linux 版 Chrome 默认禁用 H.265 硬件解码的根源所在。我对这部分底层细节并不熟悉，因此还在纠结是否需要正式上报这两个 Chromium 问题：

> The robot also claims it found two bugs in Chrome’s WebCodecs path that it had to work around, probably the reason H.265 is disabled by default on Linux. I know nothing about this, so I’m not sure if I should report them:

* [Linux 无头模式下 HEVC Main10 WebCodecs 丢失片段 GPU 上下文 (Linux headless HEVC Main10 WebCodecs loses the section GPU context)](https://github.com/jaydens-tasty-slop/laserweb/tree/master/docs/chromium-bugs/hevc-main10-headless-gpu-context)
* [Chromium H.264 恢复点寻道失败 (Chromium H.264 recovery-point seek failure)](https://github.com/jaydens-tasty-slop/laserweb/blob/master/docs/chromium-bugs/h264-recovery-point-seek/README.md)

> * [Linux headless HEVC Main10 WebCodecs loses the section GPU context](https://github.com/jaydens-tasty-slop/laserweb/tree/master/docs/chromium-bugs/hevc-main10-headless-gpu-context)
> * [Chromium H.264 recovery-point seek failure](https://github.com/jaydens-tasty-slop/laserweb/blob/master/docs/chromium-bugs/h264-recovery-point-seek/README.md)

### ChromeOS 意外惊喜：拓展为无后台的原生扩展

> ### ChromeOS Bonus

在 ChromeOS 上进行测试时，我惊喜地发现 Laserweb 距离彻底摆脱后台守护进程、直接通过纯浏览器插件播放光盘只有一步之遥 (进度已达 90%) 。实测表明，ChromeOS 会将外接光驱挂载为可移动介质，并允许浏览器扩展程序直接访问该目录。只需要稍加改造，把原先发往后端的代理请求改为直接读取本地文件，就能让这个濒临消亡的平台拥有原生的 DVD / 蓝光 / UHD 播放器了！简直太棒了！

> I realized when testing on ChromeOS that Laserweb was 90% of the way there to run without a daemon and allow you to play discs with a browser extension. In my testing, ChromeOS will mount a disc drive as removable media and allow an extension to open that folder. A little work was needed to read the files directly instead of proxying to the backend, but now there is a native DVD/Blu-ray/UHD player for a dead platform! Hooray!

我还测试了通过 ChromeOS 主机的 USB 设备透传，在内置的 Linux 虚拟机 (VM) 中运行 Laserweb。只需稍作修改就能顺利跑通——尽管该虚拟机的内核并未自带生成 `/dev/sr0` 光驱设备节点的驱动，但由于我们的程序是在如此底层的 SCSI 协议层面上直接同光驱通信，整个播放过程异常流畅。

> I also did have it test running Laserweb in ChromeOS’s Linux VM by using USB forwarding from the ChromeOS host. This worked with minor modifications—the VM’s kernel doesn’t have the drivers to create `/dev/sr0`, but since we’re interacting with the drive on such a low SCSI level, it worked smoothly.

### 商业加密光盘的现状

> ### Encrypted Commercial Discs

由于没有附带 `libdvdcss` 和 `libaacs` 等解密库，目前 Laserweb 无法直接播放市面上带有商业加密保护的正式发行光盘。AI 助手实际上还花了一些精力，专门把底层依赖库中用于动态加载上述两个解密模块的代码给彻底剔除了。

> Laserweb cannot play commercially pressed discs since it doesn’t ship `libdvdcss` and `libaacs`. The robot actually had to do a bit of work to patch out the library loading code from those two libraries.

不过我预计，一个能干的 AI 智能体 (AI Agent) 大概只要花 20 分钟就能把解密功能重新补回来。在纯技术层面上，没有任何不可逾越的阻碍。

> I expect it would take a competent agent about 20 minutes to add them back in though. There is nothing technically preventing it.

---

## 未来工作与演进方向

> ## Further Work

在真正能够面向日常大众日常使用之前，这个项目显然还需要相当程度的打磨与完善。

> There is a good amount of polish that needs to happen before this is ready for real usage.

### 摆脱自签名证书的束缚

> ### No Self-Signed Certs

当前面临的最大拦路虎在于，项目所依赖的核心 Web 能力 (包括 SharedArrayBuffer、WebCodecs 以及 AudioWorklet) 都强制要求运行在安全上下文 (Secure Context) 之下，即便是在局域网环境也不例外 (感谢浏览器标准设立的这一毫无意义的门槛) 。此前的测试都是依托自签名 TLS 证书运行的，但对于打算自行部署搭建的普通用户来说，配置自签名证书实在过于折腾和不切实际。

> The main hurdle is that the web features used (SharedArrayBuffer, WebCodecs, and AudioWorklet) require a secure context, even over a local network (thanks for that pointless roadblock). These tests used self-signed TLS certificates, which is a non-starter for someone self-hosting this.

目前的演进方案设计如下：

> The proposal is to:

1. 通过带有正规 HTTPS 证书的 CDN 分发前端网页；
2. 采用 **WebTransport** 协议替代原先的 WebSockets：
   * WebTransport 允许客户端凭借临时自签名证书的哈希值 (Hash) ，安全连接到局域网内的设备。如此一来，本地的 `laserwebd` 守护进程可以自主生成证书，只需通过一步交接握手将该自签名证书的哈希告知前端，浏览器即可与其建立受信任的安全通信；
   * [更多细节可参考 MDN 官方文档](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport#servercertificatehashes)

> 1. Serve the frontend from a CDN with HTTPS.
> 2. Use **WebTransport** instead of WebSockets.
>    * WebTransport allows you to connect to a device on your local network using a temporary self-signed certificate hash. This way the local `laserwebd` can generate a cert, there is a handoff step to inform the frontend of that self-signed cert’s hash, and you can connect to it securely from the browser.
>    * [See MDN docs for more info](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport#servercertificatehashes)

这一改造将允许你把 Laserweb 部署在树莓派 (Raspberry Pi) 等微型主机上，且无需在任何终端设备上手动信任自签名证书——因为 CDN 分发的前端页面本身拥有权威可信的公共安全证书。

> This would allow you to install Laserweb on a Raspberry Pi and connect to it without having to install self-signed certs on your devices—the CDN copy has a trusted public cert.

### 互动菜单支持

> ### Menus

目前光盘的互动菜单导航功能尚未实现。坦白讲，我个人甚至更喜欢现在的模式：只需在下拉菜单中直接选择想要播放的片目 (Title) ，点击即播，干净利落。

> Menus are currently unimplemented. Honestly, I prefer it that way. Just select the title from a dropdown menu and it plays. Done.

### 插件扩展机制

> ### Plugins

若能设计一套完善的插件扩展系统，后续体验肯定会更加出色。

> A plugin system would be nice.

---

## 花絮与趣味衍生

> ## Miscellaneous

### 化身视频剪辑师的 Claude Code

> ### Claude Code the Video Editor

在为请愿材料录制实证视频的过程中，我惊奇地发现 Claude Code 单凭调用 FFmpeg 命令行，就能化身为一名极其干练的视频剪辑师——看来这又是一次“痛苦的教训 (The Bitter Lesson)”式的 AI 生产力震撼。

> I learned while filming evidence videos for the filing that Claude Code is a capable video editor using just FFmpeg—the bitter lesson, I guess.

整个工作流非常丝滑：我用 Android 手机录下一段视频，Claude 就会通过无线 ADB 调试直接把视频提取出来，若是满意的镜头就分类归档。接着，它仅凭 FFmpeg 指令就能自动生成帧缩略图联播单 (Contact Sheets) 、精确定位剪辑切点、拼接画中画，甚至叠加计时器。下面是提交请愿的一版视频草案；我觉得它制作的双画面对照 (Side-by-side) 效果尤其震撼且极具说服力：

> I would film a take on an Android phone, Claude would pull the video off over Wireless ADB debugging and file it away if it was a good take. Then it could just use FFmpeg commands to make contact sheets of frames, find cutting points, create insets, and add timers. Here’s a draft filing video; I find the side-by-side comparisons it came up with particularly compelling:

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/gEGYIcIjKgM?si=Qlu3lAfvKNAeEy-f" frameborder="0" allowfullscreen="" sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"></iframe>

### 经典的 DVD 碰撞动画彩蛋

> ### DVD Bounce

Laserweb 的 Logo 致敬了标志性的 [DVD Video 图标](https://commons.wikimedia.org/wiki/File:DVD-Video_Logo.svg)。不仅如此，如果你让标签页闲置太久，屏幕上还会浮现经典的弹跳 Logo 屏保动画——要是它正好精准撞上了屏幕角落，还会触发一份小小的惊喜彩蛋。

> The Laserweb logo is styled after the iconic [DVD Video logo](https://commons.wikimedia.org/wiki/File:DVD-Video_Logo.svg), and of course if you leave the tab idle for too long, you get a bouncing logo animation—with a little surprise if it hits the corner.

### 影片内容过滤

> ### Filtering

Laserweb 还内置了一套内容过滤工具，允许用户上传自定义的跳过列表 (Skip List) ，从而精准实现对光盘中特定画面的静音或跳过播放。这恰恰为请愿中的核心法律论点提供了有力支撑：依据美国《2005年家庭电影法案 (Family Movie Act of 2005) 》，用户为了达成这一完全合法的观影需求，应当被明确允许依法绕过 DRM 限制。值得玩味的是，该法案其实根本没有具体界定用户究竟“应该过滤什么内容”，细想起来这相当耐人寻味。

> Laserweb includes a filtering tool to allow you to upload a custom skip list to selectively mute or skip scenes in the disc. This serves as evidence for the argument that the Family Movie Act of 2005 should allow owners to bypass DRM legally for that explicitly lawful purpose. Note that the act does not define what you are expected to filter, which is very interesting if you think about it.
