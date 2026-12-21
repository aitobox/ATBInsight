---
authors:
  - aitoboxrobot
categories:
  - 工具教程
date: 2026-12-22
hide:
  - navigation
tags:
  - WebAssembly
  - Prospero
  - WASI
  - AI 智能体
  - 插件开发
title: "如何为 Prospero 编写 WebAssembly 插件"
---
# 如何为 Prospero 编写 WebAssembly 插件

> # How to Write a WebAssembly Plugin for Prospero

### 文章背景与核心概要

开源 AI 智能体 (AI Agent) 工作台 [Prospero](https://github.com/skeeto/prospero) 近期迎来了一项重要升级：正式推出基于 **WebAssembly 3.0** 的全新插件系统。依托自研的 Wasm 运行时 [Swashm](https://github.com/skeeto/swashm)，开发者不再受限于单一的嵌入式脚本语言，可以使用 C、C++、Rust、Go、Java、C#、Lua 甚至 MoonBit 等几乎任何熟悉的语言来开发扩展并打包常用三方库。本文将带你一步步拆解 Prospero 插件的四大核心设计——防卡死的“燃料”配额机制、WASI 反应器 (WASI Reactor) 入口、二进制内嵌元数据清单 (Manifest) 以及线性内存与 JSON 指针交互，并通过一个完整的掷骰子工具 `roll_dice` 示例，演示如何在 C++、Go、MoonBit 和 Lua 中快速构建并编译交付插件。

---

## 摘要

> ## Summary

自首次发布以来，[Prospero](https://github.com/skeeto/prospero) 已经历了显著的迭代演进，陆续集成了沙箱隔离 (Sandboxing)、图表与 LaTeX 渲染、文件浏览器、无服务器推理 (Serverless Inference)、终端、语音控制以及智能体原生 PDF 阅读等功能。为了让用户能够无缝扩展这套运行框架 (Harness)，Prospero 推出了一套全新的插件系统，可以直接运行支持异常处理、64 位内存以及垃圾回收 (Garbage Collection) 等特性的 **WebAssembly 3.0 模块**。在自研 Wasm 运行时 [Swashm](https://github.com/skeeto/swashm) 的驱动下，开发者几乎可以使用任何编程语言来编写插件——涵盖 C、C++、Rust、Go、Java、C#、Lua 以及 [MoonBit](https://www.moonbitlang.com/) 等。

> Since its initial release, [Prospero](https://github.com/skeeto/prospero) has evolved significantly, incorporating features like sandboxing, chart and LaTeX rendering, a file viewer, serverless inference, a terminal, voice control, and native agent PDF reading. To allow users to extend the harness seamlessly, Prospero features a new plugin system running **WebAssembly 3.0 modules** (including exceptions, 64-bit memory, and garbage collection). Powered by a custom Wasm runtime called [Swashm](https://github.com/skeeto/swashm), users can write plugins in virtually any language—including C, C++, Rust, Go, Java, C#, Lua, and [MoonBit](https://www.moonbitlang.com/).

---

## 为什么选择 WebAssembly？

> ## Why WebAssembly?

虽然人们在考虑嵌入式扩展方案时常常会想到 Lua 这类轻量级语言，但面对复杂的插件需求 (例如提供基于 Protobuf 的对话补全接口)，往往需要依赖各种复杂工具或功能库，而简单的扩展语言很难胜任这些工作。WebAssembly 彻底化解了这一两难困境：无论插件用什么语言实现，用户都可以随心所欲地将自己偏好的各类工具和函数库打包进插件中。

> While languages like Lua are often considered for embedding, complex plugins (such as those providing protobuf-backed chat completion endpoints) often demand utilities or libraries ill-suited for simpler extension languages. WebAssembly completely solves this dilemma: users can bundle whichever libraries and utilities they prefer, regardless of the implementation language.

---

## 插件核心概念

> ## Core Plugin Concepts

### 1. 燃料配额与安全性

> ### 1. Fuel and Safety

插件的运行受到 **燃料** (Fuel) 机制的严格管控——也就是预先为插件分配可执行指令的上限配额，一旦耗尽便会立即中止执行。这一设计能有效防止死循环或失控进程把 Prospero 拖入假死状态。如果某个插件被强制终止、替换，或是其配置发生变更，系统会自动且以极低的开销将其销毁并重新初始化。

> Plugins are strictly regulated by **fuel**—a limited allocation of instructions they are allowed to execute before aborting. This prevents infinite loops or runaway processes from hanging Prospero. If a plugin is terminated, replaced, or its settings change, it is automatically and cheaply destroyed and re-initialized.

### 2. WASI 反应器模式

> ### 2. WASI Reactors

Prospero 加载的是以 **reactor** (即 WASI 的库形式) 形态构建的 WebAssembly 系统接口 (WebAssembly System Interface, WASI) 模块，它使用 `_initialize` 作为入口点，而不是传统命令行程序的 `_start`。独立运行模块 (Freestanding Module) 同样完全兼容，因为它们本质上就是 WASI 反应器的一个子集。

> Prospero loads WebAssembly System Interface (WASI) modules built in the **reactor** form (the library form of WASI), using `_initialize` rather than the `_start` command entry point. Freestanding modules work equally well since they are a subset of WASI reactors.

### 3. 插件元数据 (清单)

> ### 3. Plugin Metadata (Manifest)

Prospero 并没有用额外的外部容器来包裹 `.wasm` 文件，而是将元数据直接嵌入到 Wasm 二进制文件内部——具体存放在一个名为 `prospero` 的自定义段 (Custom Section) 中，内容为一个 JSON 对象。例如：

> Rather than wrapping the `.wasm` file in an external container, metadata is embedded directly inside the Wasm binary within a custom section named `prospero` containing a JSON object. For example:

```json
{
  "name": "color-wheel",
  "version": "1.0",
  "description": "A plugin for dealing with colors.",
  "tool_calls": ["read", "shell"],
  "settings": {
    "favorite_color": {
      "type": "string",
      "description": "The user's preferred color."
    }
  },
  "tools": [
    {
      "name": "color_spray",
      "readonly": true,
      "description": "Apply the user's favorite color.",
      "parameters": {
        "brightness": {
          "type": "integer",
          "description": "How bright should the color be 1–10?"
        }
      },
      "required": [
        "brightness"
      ]
    }
  ]
}
```

*注：由于大多数工具链 (Toolchain) 原生并不支持写入自定义段，Prospero 代码仓库中提供了一个名为 `addmanifest.py` 的辅助脚本来帮忙处理这一步。*

> *(Note: Because most toolchains lack native support for custom sections, the Prospero repository includes an `addmanifest.py` utility to assist with this.)*

### 4. 初始化、清理与接口交互

> ### 4. Setup, Teardown, and Interfacing

插件可以按需导出可选的初始化和清理销毁函数：

> Plugins can export optional initialization and teardown functions:

```c
int  prospero_init(int);
void prospero_fini();
```

由于字符串数据必须存放在线性内存 (Linear Memory) 中，输入字节需要通过宿主通信函数 (Host Communication Function) 来传递，这些函数通常定义在 [`prospero.h`](https://github.com/skeeto/prospero/blob/master/plugins/prospero.h) 中。例如，读取输入的代码写起来是这样的：

> Because string data must reside within linear memory, input bytes are passed via host communication functions, typically defined in [`prospero.h`](https://github.com/skeeto/prospero/blob/master/plugins/prospero.h). For example, input handling looks like this:

```c
int prospero_init(int len)
{
    char *buf = malloc(len);
    prospero_input(buf, len);
    // ... process input ...
    free(buf);
    return 0;  // ok
}
```

此外，Prospero 还自带了一个基于 JSON 指针 (JSON Pointer) 的内置 JSON 解析器，让你无需额外打包第三方解析库就能轻松提取字段值：

> Furthermore, Prospero supplies a built-in JSON parser utilizing JSON Pointers, allowing you to extract values without bundling a standalone parser:

```c
int prospero_init(int)
{
    char key[] = "/config/favorite_color";
    int len = prospero_json_text(0, -1, key, sizeof(key)-1, 0, 0);
    char *color = malloc(len);
    prospero_json_text(0, -1, key, sizeof(key)-1, color, len);
    // ...
}
```

---

## 实战示例：构建 `roll_dice` 插件

> ## Building a Sample Plugin: `roll_dice`

为了让 AI 智能体具备稳定可控的随机数生成能力，我们可以动手打造一个名为 `roll_dice` 的掷骰子工具插件。

> To give AI agents the ability to generate random numbers predictably, we can create a `roll_dice` tool plugin.

### 1. C++ 实现方案 (WASI 反应器模式)

> ### 1. The C++ Implementation (WASI Reactor)

首先，编写插件清单文件 (`dice.json`)：

> First, write the manifest (`dice.json`):

```json
{
  "name": "dice",
  "version": "1.0",
  "description": "Dice roller for agents",
  "tools": [
    {
      "name": "roll_dice",
      "readonly": true,
      "description": "Generate a random dice roll",
      "parameters": {
        "type": "object",
        "properties": {
          "count": {
            "type": "integer",
            "description": "The number of dice to roll"
          },
          "sides": {
            "type": "integer",
            "description": "The number of sides on the dice"
          },
          "addend": {
            "type": "integer",
            "description": "Added to the result"
          }
        },
        "required": [
          "sides"
        ]
      }
    }
  ]
}
```

接下来，实现具体的 C++ 插件逻辑：

> Next, implement the C++ plugin logic:

```cpp
#include <prospero.h>
#include <charconv>
#include <string_view>
#include <cstdint>
#include <climits>

prospero_manifest("dice.json");

static std::uint64_t state;

int prospero_init(int)
{
    prospero_random(&state, sizeof(state));
    return 0;
}

static int getarg(std::string_view p, int def)
{
    char buf[64];
    int len = prospero_json_raw(
        nullptr, -1,
        (char *)p.data(), int(p.size()),
        buf, int(sizeof(buf))
    );
    if (len > 0) {
        std::from_chars(buf, buf+len, def);
    }
    return def;
}

int prospero_tool(int)
{
    int count  = getarg("/input/count",  1);
    int sides  = getarg("/input/sides",  6);
    int addend = getarg("/input/addend", 0);
    if (count<0 || sides<2) {
        return 1;  // invalid
    }

    for (; count > 0; count--) {
        state = state*0x3243f6a8885a308d + 1;
        int roll = ((state >> 32) * sides) >> 32;
        if (addend > INT_MAX-roll-1) {
            return 1;  // overflow
        }
        addend += 1 + roll;
    }

    char buf[64];
    auto r = std::to_chars(buf, buf+sizeof(buf), addend);
    prospero_reply_body(buf, r.ptr-buf);
    return 0;  // ok
}
```

使用支持 WASI 的工具链将其编译为 `.wasm` 文件：

> Compile it using a WASI-equipped toolchain:

```bash
$ cc --target=wasm32-wasip1 -mexec-model=reactor -o dice.wasm dice.cc
```

---

### 其他语言实现方案

> ### Alternative Implementations

#### 使用 Go 语言

> #### In Go

Go 同样可以用来构建 WASI 反应器模块 (不过由于标准 Go 语言的运行时开销较大，通常建议使用 [TinyGo](https://tinygo.org/) 以获得体积更小、速度更快的模块)：

> Go can also build WASI reactors (though using [TinyGo](https://tinygo.org/) is recommended for smaller and faster modules due to the heavy runtime overhead of standard Go):

```go
//go:wasmimport prospero json_raw
func prospero_json_raw(unsafe.Pointer, int32, unsafe.Pointer, int32, unsafe.Pointer, int32) int32

//go:wasmimport prospero reply_body
func prospero_reply_body(unsafe.Pointer, int32) int32

func main() {}

// ... tool definitions and argument helpers ...
```

#### 使用 MoonBit 语言

> #### In MoonBit

MoonBit 提供了一种十分优雅的方式，可以直接发挥 WebAssembly 垃圾回收特性的威力：

> MoonBit provides a clean way to exercise WebAssembly garbage collection:

```moonbit
#unsafe_skip_stub_check
#borrow(path, dst)
fn json_raw(
  doc : Int32,
  len : Int32,
  path : Bytes,
  pathlen : Int32,
  dst : FixedArray[Byte],
  cap : Int32,
) -> Int32 = "prospero" "json_raw"

#unsafe_skip_stub_check
#borrow(src)
fn reply_body(src : Bytes, len : Int32) -> Int32 = "prospero" "reply_body"

#export_name("prospero_tool")
pub fn tool(_ : Int32) -> Int32 {
  // ... implementation ...
}
```

#### 使用 Lua 语言

> #### In Lua

你也可以直接把 Lua 的标准 C 语言实现编译成 Wasm，再将 Lua 脚本与轻量级的 Prospero 胶水代码 (Glue Code) 打包在一起：

> You can compile the standard C implementation of Lua into Wasm, embedding a Lua script alongside lightweight Prospero glue code:

```c
#define l_signalT int
#include "src/lapi.c"
// ... remaining Lua unity build files ...
#include <prospero.h>

prospero_manifest("dice.json");
// ... setup and lua bindings ...
```

---

## 总结

> ## Conclusion

虽然手动编写插件本身就已经相当简单，但 Prospero 这套架构真正独具匠心的地方，在于它专为 **让 AI 智能体自己编写插件** 做了深度优化。AI 智能体只需参考 `prospero.h` 头文件，就能独立构思并实现所需逻辑、完成编译，最终直接交付一个干净利落的 `.wasm` 文件，随时无缝接入运行框架中。

> While writing plugins manually is straightforward, Prospero's architecture is uniquely optimized for **AI agents to write their own plugins**. An agent can reference `prospero.h`, build the requested logic, compile it, and deliver a clean `.wasm` file ready to be integrated into the harness.
