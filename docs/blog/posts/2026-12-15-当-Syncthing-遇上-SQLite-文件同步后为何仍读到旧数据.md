---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-12-15
hide:
  - navigation
tags:
  - Syncthing
  - SQLite
  - POSIX
  - Rust
  - 文件系统
title: "当 Syncthing 遇上 SQLite：文件同步后为何仍读到旧数据"
---

# 当 Syncthing 遇上 SQLite：文件同步后为何仍读到旧数据

> # A Syncthing and SQLite Gotcha

### 文章背景与核心概要

在多设备间使用 Syncthing 同步本地应用数据时，很多人会直接把 SQLite 数据库文件放进同步目录，以此实现无需中心服务器的跨端使用。然而，作者在自研日记应用 Epoch 中却遇到了一个令人困惑的 Bug：明明文件已经同步完成、命令行也能查到最新内容，运行中的服务却依然只能读出旧数据。这并非文件锁冲突，而是由 POSIX 文件系统中 `rename` 系统调用的底层语义导致的“文件描述符悬空”现象。本文将带你拆解这一隐蔽的机制陷阱，看清目录项与底层文件对象是如何各自独立运作的。

---

## 概要

> ## Summary

如果在 Syncthing 同步文件的过程中，应用程序一直保持着打开的 SQLite 数据库连接，就很可能读到过期的数据。这是因为 Syncthing 会通过 POSIX 的 `rename` 系统调用 (system call) 以原子方式替换更新后的文件；一旦替换发生，任何仍持有旧文件描述符 (file descriptor) 的进程都会继续指向那个已经“无家可归”的旧文件对象，而不会自动切换到刚同步过来的新文件。

> Keeping an open SQLite database connection across file synchronizations with Syncthing can cause a running application to read stale data. Because Syncthing replaces updated files atomically using the POSIX `rename` system call, any process holding an open file descriptor continues pointing to the old, orphaned file object rather than the newly synced file.

---

## 背景与环境配置

> ## The Setup

我写了一个名叫 [Epoch](https://github.com/eudoxia0/epoch) 的轻量级日记应用——它是一个基于 Rust 的微型 Web 应用，以 `systemd` 服务的形式在后台运行，并使用 [SQLite](https://sqlite.org/) 作为数据库。平时我经常在台式机和[笔记本电脑](/article/linux-on-the-fujitsu-lifebook-u729)之间来回切换，依靠 [Syncthing](https://syncthing.net/) 来同步两台设备上的文件，其中就包括 Epoch 的数据库。这样一来，我无需搭建中心化的同步服务器，就能在两台电脑上使用这款应用；唯一的权衡是，每次准备编辑前，我都得先确认文件同步已经完成。

> I have a small journal app called [Epoch](https://github.com/eudoxia0/epoch)—a tiny Rust web application that runs as a `systemd` service and uses [SQLite](https://sqlite.org/) as its database. I regularly switch between a desktop and a [laptop](/article/linux-on-the-fujitsu-lifebook-u729), using [Syncthing](https://syncthing.net/) to keep them—including Epoch’s database—in sync. This lets me use the app on both machines without running a central synchronization server, with the tradeoff that I need to make sure syncing finishes before making any edits.

## 诡异的 Bug

> ## The Bug

然而，我很快碰到了一个令人百思不得其解的 Bug。假设我在笔记本电脑上修改了今天的日记，回到家后等 Syncthing 同步完毕，再在台式机上打开今天的日记，刚才新写的内容竟然不见了。

> However, I ran into a puzzling bug. If I edited today’s entry on my laptop, came home, waited for Syncthing to finish, and opened today’s entry on my desktop, the new text would be missing. 

这并非文件锁阻止了同步：我直接用 `sqlite3` 命令行工具打开数据库查看，发现新内容明明就已经躺在里面了。而且只要我重启一下 Epoch 服务，应用立刻就能正常读取到这些新写入的文字。

> It wasn’t a file-locking issue blocking the sync: opening the database directly with the `sqlite3` command-line tool showed that the new text was indeed there. And as soon as I restarted the Epoch server, the app could read the new text as expected.

当时我脑海里对它的运行机制是这样理解的：

> My mental model at the time was:

> [rusqlite](https://github.com/rusqlite/rusqlite) 的 `Connection` 对象指向数据库文件。Syncthing 在底层将文件内容替换掉之后，后续的查询自然就会访问新文件。

> 💬 [原文引用 / Original Quote]:
> The [rusqlite](https://github.com/rusqlite/rusqlite) `Connection` object points to the database file. Syncthing swaps the file’s contents out from under it, and subsequent queries go to the new file.

## 原因剖析：POSIX `rename` 的底层语义

> ## Why It Happens: POSIX `rename` Semantics

事实证明，我忽略了 POSIX 文件系统语义中一个非常关键的细节。在系统中，安全且原子地替换一个文件的标准做法，是调用 [`rename`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/rename.html) 系统调用：

> It turns out there is an important aspect of POSIX filesystem semantics I had overlooked. The standard way to replace a file safely and atomically is with the [`rename`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/rename.html) system call:

```c
int rename(const char *old, const char *new);
```

我原本就知道 Syncthing 采用的就是这种方式。但我当时没意识到的是：如果此时已经有其他进程打开了指向 `new` 的文件描述符，接下来会发生什么？它们能看到新文件内容吗？

> I knew Syncthing uses this approach. What I didn’t realize is what happens when other processes already have open file descriptors pointing to `new`: do they see the new contents? 

答案是不会。这些进程依然会继续读写那个旧的文件*对象*。此时的旧文件其实已经变成了一个“孤儿”——没有任何目录路径再指向它了；只有当所有指向它的文件描述符全部关闭并释放之后，这个旧文件对象才会真正消失、无法被访问。

> No. Those processes continue reading from and writing to the old file *object*. That old file becomes orphaned—no directory path points to it anymore—and only once all open file descriptors to it are released does it become inaccessible.

过去我总习惯用这样的思路去理解文件系统操作：*“系统调用接收一个文件路径，然后交给你一个指向该文件的指针，接下来你就可以直接修改这个文件了。”* 但真实情况是，`rename` 是在目录项 (directory entry) 的层面上起作用的：它只是原子性地更新了“路径名”到“文件对象”之间的映射关系，自始至终根本不会去碰底层的文件对象本身。

> I was used to thinking of filesystem operations in terms of: *"This syscall takes a path and gives you a pointer to the file, which you mutate directly."* In reality, `rename` operates at the level of directory entries: it atomically updates the mapping from pathnames to file objects, without touching the underlying file objects themselves.
