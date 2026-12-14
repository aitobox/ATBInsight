---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-12-15
hide:
  - navigation
tags:
  - Linux
  - systemd
  - cgroup
  - 内存管理
  - OOM
title: "“霸凌”真管用：用 systemd slices 管住 Chrome 和 VS Code 的内存狂飙"
---

# “霸凌”真管用：用 systemd slices 管住 Chrome 和 VS Code 的内存狂飙

> # Bullying Works

### 文章背景与核心概要

在 Linux 桌面日常使用中，Chrome 和 VS Code 等重度应用经常“胃口大开”，一旦耗尽可用 RAM 就会引发严重的交换分区抖动 (swap thrashing)，甚至导致整机卡死。本文作者 Xe 分享了一个立竿见影的“硬核管教”技巧——借助 Linux 内核控制组 (control groups) 与 **systemd slices** 机制，为特定应用的 RAM、swap 和 CPU 资源用量划定硬性红线。通过简单的 `.slice` 配置文件、`systemd-run` 包装脚本及 `.desktop` 启动器，就能让系统在进程内存越界时由 OOM (Out-Of-Memory，内存溢出) 杀手精准“点杀”失控程序，从而保住整个操作系统顺畅运行。

---

## 核心摘要

> ## Summary

当 Chrome 或 VS Code 这类内存“吞金兽”把可用 RAM 吃干抹净时，系统往往会陷入严重的交换分区抖动 (swap thrashing)，进而彻底卡死、逼得你只能硬重启——甚至害你在打游戏副本 (raid) 时直接掉线被踢。与其放任这些“资源大户”撒野，不如祭出 Linux 内核的控制组 (control groups) 机制，通过 **systemd slices** 给它们的 RAM、swap 和 CPU 用量套上紧箍咒：要么老老实实守规矩，要么在越界时独自承受 OOM (Out-Of-Memory，内存溢出) 杀手的制裁，而不至于拖垮整个操作系统。

> When memory-heavy applications like Chrome or VS Code consume all available RAM, it can trigger severe swap thrashing, freeze your system, and force a hard reboot—causing issues like getting kicked from game raids. Instead of letting resource-hogging programs run wild, you can use Linux kernel control groups via **systemd slices** to strictly limit their RAM, swap, and CPU usage, forcing them to play fair or face the OOM (Out-Of-Memory) killer instead of your whole operating system.

---

<img alt="Cadey is coffee" width="64" height="64" src="./images/2c7b46067805.png" loading="lazy"/> [Cadey](https://xeiaso.net/characters#cadey)

你有没有遇到过这种抓狂的瞬间？你**真的**没有遇到过吗？

> Has this ever happened to you? Has this **ever** happened to you?

我承认这多少有点自作自受，但这也让我忍不住琢磨：有没有什么简单的法子，能好好“霸凌”一下 Chrome 和 VS Code，别让它们把整整 128Gi 的 RAM 像喝水一样吞个精光——搞得好像这么大内存不值 CA$5000 似的。绝望之下，我在 Bluesky 和 Mastodon 上发了条动态，试图触发“[XKCD 386 效应](https://xkcd.com/386/)” (网上有人发表暴论，引得大神忍不住下场科普指正)：

> I realize this is fairly self-inflicted, but it's made me wonder if there's an easy way to bully Chrome and VS Code into not drinking up all the RAM like 128Gi of it isn't CA$5000. Out of desperation, I tried to summon the [XKCD 386 effect](https://xkcd.com/386/) by posting to Bluesky/Mastodon:

“为什么 KDE 这么拉胯，连给 Chrome 设个硬性内存上限都做不到？” —— Xe ([@xeiaso.net](https://bsky.app/profile/did:plc:e5nncb3dr5thdkjir5cfaqfe?ref_src=embed))，2026 年 12 月 7 日 14:26

> 💬 [原文引用 / Original Quote]:
> why is KDE so shit that you can't set a hard ram limit on chrome
> 
> — Xe ([@xeiaso.net](https://bsky.app/profile/did:plc:e5nncb3dr5thdkjir5cfaqfe?ref_src=embed)) December 7, 2026 at 2:26 PM

对着虚空呐喊并没有等来回复。好在答案其实早就摆在眼前——它就是 [systemd slices](https://www.freedesktop.org/software/systemd/man/latest/systemd.slice.html)。它能让你借助内核控制组 (kernel control groups) 的威力，用硬手段“逼”着这些进程老老实实守规矩。

> That cry to the void didn't work. Turns out there is an answer, and it is [systemd slices](https://www.freedesktop.org/software/systemd/man/latest/systemd.slice.html). They let you use the power of kernel control groups to bully processes into playing fair by force.

<img alt="Numa is smug" width="64" height="64" src="./images/30833dd6d425.png" loading="lazy"/> [Numa](https://xeiaso.net/characters#numa)

把那个“书呆子”进程塞进墙角，就像在学校里把它关进储物柜一样，让它休想挣脱出来、召唤出巴哈姆特 (Bahamut) 之类的离谱玩意儿。

> Shove that nerd into its corner like you're shoving it into a locker so it can't break free and summon Bahamut or something ridiculous like that.

---

## 什么是 systemd slices？

> ## What are systemd slices?

Slice 是服务 (services，例如 `sshd` / `httpd`) 或作用域 (scopes，即由 systemd 管理的手动启动程序) 的父级对象。一个 slice 可以配置几个非常实用的参数，用来严格约束资源用量：

> Slices are parent objects for services (e.g., `sshd`/`httpd`) or scopes (manually started programs managed by systemd). A slice can set a few useful parameters that help constrain resource usage:

*   进程组可使用的内存上限 (`MemoryMax`)
*   进程组可使用的 swap 空间上限 (`MemorySwapMax`)
*   进程组可占用的 CPU 配额 (`CPUQuota`)
*   限制进程组仅能运行在哪些 CPU 核心上 (`AllowedCPUs`)

> *   The amount of memory a process group can use (`MemoryMax`)
> *   The amount of swap a process group can use (`MemorySwapMax`)
> *   The amount of CPU a process group can use (`CPUQuota`)
> *   Which CPU cores a process group can use (`AllowedCPUs`)

如果你使用的是 KDE 或 GNOME 桌面环境，其实你启动的每一个应用在不知不觉间就已经被放进各自独立的 slice 里了：

> If you're using KDE or GNOME, every app you launch has already been constrained to its own slice without you even knowing:

```bash
$ cat /proc/self/cgroup
0::/user.slice/user-1000.slice/user@1000.service/app.slice/app-ghostty-surface-transient-135679.scope
```

---

## 配置资源限制

> ## Setting Up Resource Limits

如果你想把 VS Code 死死限制在最多只能使用 16Gi 的 RAM、最多绑定 12 个 CPU 核心，同时彻底禁用 swap 以免陷入无休止的交换抖动，可以这样写配置：

> If you want to limit VS Code to only using 16Gi of RAM at most, pin it to up to 12 CPU cores, and disallow swapping to prevent infinite swap thrashing:

```ini
# ~/.config/systemd/user/app-vscodelimit.slice
[Slice]
MemoryHigh=14G
MemoryMax=16G
MemorySwapMax=0
CPUQuota=1200%
AllowedCPUs=1,2,3,4,5,6,7,8,9,10,11,12
```

### 安装与启用

> ### Installation

1. 将上述 `.slice` 文件放入 `~/.config/systemd/user/app-vscodelimit.slice`。
2. 重新加载你的用户级 systemd 守护进程 (daemon)：

> 1. Drop the `.slice` file into `~/.config/systemd/user/app-vscodelimit.slice`.
> 2. Reload your user systemd daemon:

```bash
systemctl --user daemon-reload
```

---

## 为 KDE 创建包装启动脚本

> ## Creating Wrapper Scripts for KDE

要在 KDE 这类桌面环境中应用这些资源限制，你需要编写一个包装脚本 (wrapper script)，通过 [`systemd-run`](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html) 将应用程序进程放到指定的 slice 中启动：

> To use these limits in environments like KDE, you need a wrapper script that starts the app process in the correct slice using [`systemd-run`](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html):

```sh
#!/bin/sh
# ~/.local/bin/launch-memory-limited

set -euo pipefail

case "$1" in
  /usr/bin/google-chrome-stable) slice=chromelimit; id=com.google.Chrome ;;
  /usr/share/code/code) slice=vscodelimit; id=com.microsoft.VSCode ;;
  *) exit 2 ;;
esac

exec /usr/bin/systemd-run --user --scope --quiet --collect --slice="app-$slice.slice" --unit="app-$id-$$.scope" -- "$@"
```

接下来，创建一个自定义的 `.desktop` 启动器来调用这个包装脚本：

> Next, create a custom `.desktop` launcher that calls this wrapper script:

```ini
# ~/.local/share/applications/com.microsoft.VSCode.desktop
[Desktop Entry]
Name=Visual Studio Code
Comment=Code Editing. Redefined.
GenericName=Text Editor
Exec=/home/xe/.local/bin/launch-memory-limited /usr/share/code/code %F
Icon=vscode
Type=Application
StartupNotify=false
StartupWMClass=com.microsoft.VSCode
Categories=TextEditor;Development;IDE;
MimeType=application/x-code-workspace;
Actions=new-empty-window;
Keywords=vscode;

[Desktop Action new-empty-window]
Name=New Empty Window
Name[cs]=Nové prázdné okno
Name[de]=Neues leeres Fenster
Name[es]=Nueva ventana vacía
Name[fr]=Nouvelle fenêtre vide
Name[it]=Nuova finestra vuota
Name[ja]=新しい空のウィンドウ
Name[ko]=새 빈 창
Name[ru]=Новое пустое окно
Name[zh_CN]=新建空窗口
Name[zh_TW]=開新空視窗
Exec=/home/xe/.local/bin/launch-memory-limited /usr/share/code/code --new-window %F
Icon=vscode
```

把这个 `.desktop` 启动器图标拖到你的任务栏 (superbar) 上。大功告成！现在，你已经成功把 Chrome 或 VS Code “治得服服帖帖”，让它们老老实实只用你分配的那点 RAM 了。

> Drag that `.desktop` launcher to your superbar. Once done, *voilà!* You have successfully bullied Chrome or VS Code into only using the RAM you've allocated.

一旦这些进程越过红线、超出了内存配额，Linux 内核就会立刻察觉并派出 OOM 杀手果断出手。这意味着，当你正在副本里激战 Boss 时，失控的浏览器或编辑器再也不会拖垮整台电脑——它们只会被干脆利落地直接“清理”，好让你毫无阻滞地继续战斗。

> If processes end up exceeding their limits, the kernel notices and steps in with the OOM killer. This means your runaway browser or editor won't drag your whole system down while you're fighting raid bosses—they'll simply get terminated cleanly so you can press on.

---

> 💬 [原文引用 / Original Quote]:
> [![image or embed](https://bsky.app/profile/did:plc:e5nncb3dr5thdkjir5cfaqfe/post/3n44uvyts6c2n?ref_src=embed)](https://bsky.app/profile/did:plc:e5nncb3dr5thdkjir5cfaqfe/post/3n44uvyts6c2n?ref_src=embed)
> 
> — Xe ([@xeiaso.net](https://bsky.app/profile/did:plc:e5nncb3dr5thdkjir5cfaqfe?ref_src=embed)) December 7, 2026 at 10:12 PM
