# 杂交编程 (Hybrid Programming)

![Build](https://img.shields.io/badge/build-0%2F12%20compilers%20approve-red)
![Tests](https://img.shields.io/badge/tests-0%20run%20%C2%B7%200%20failed-brightgreen)
![Vibes](https://img.shields.io/badge/vibes-100%25-blueviolet)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

> **十二个扩展名。七行代码。零个编译器愿意认领。**
> **正经一秒：** 这是一个玩笑项目，不是能运行的语言、编译器或 Hello World。请勿用于生产环境——它连“环境”都进不去。

### 这是什么离谱东西？

这是一段只有 **7 行**（其中 1 行还是空行）的 Hello World，却同时挂着 **12 个扩展名**：

`.c` · `.cpp` · `.cs` · `.go` · `.rs` · `.php` · `.bat` · `.vbs` · `.ts` · `.py` · `.java` · `.js`

它用 Python 的 `from ... import` 去请 C 的 `<stdio.h>`，用 C++ 的 `using ... as` 给一个不存在的 `std::sys` 改名，用 Go/Rust 风格的 `func main() -> int` 当入口，用近似 JavaScript/PHP 的 `.echo()` 打招呼，最后让 VBScript 的 `WScript.Quit(0)` 负责体面退场。

这不是一门新语言，这是一场语法事故。

Git 看了直摇头，语法高亮器看了连夜辞职。十二个生态的编译器看完后纷纷表示：**“代码我认识，但这不是我的孩子。”**

### 核心特性

- **真正的跨语言**：横跨 12 种语言，成功跨越 0 种。
- **极致启动速度**：0 ms 启动，因为根本启动不了。
- **内存安全**：没有分配内存，就没有内存泄漏。
- **线程安全**：没有线程，就没有数据竞争。
- **强类型**：类型强到编译器拒绝与它交流。
- **高度可移植**：在 Windows、Linux、macOS 上表现完全一致——都不能运行。
- **零冗余依赖**：不需要安装任何能编译它的工具链，因为不存在。
- **沉浸式开发体验**：IDE 每保存一次，就在 12 种语言的报错之间反复横跳。
- **极简代码风格**：七行封神，一行都不想再加。
- **文档驱动开发**：代码跑不起来没关系，README 会出手。

### 代码鉴赏

```js
from <stdio.h> import {cstdio};
using std::sys as System;

func main() -> int {
	System.console.echo("Hello, World!");
	WScript.Quit(0);
}
```

没错，就这些。不要往下翻找 `src/` 了，这个项目没有 `src/`，整个项目本身就是 `src/`。

### 技术栈（争议中）

| 被借用的语言 | 犯罪证据 | 编译器反应 |
| --- | --- | --- |
| Python / C / JavaScript | `from <stdio.h> import {cstdio};` | “你礼貌吗？” |
| C++ / Python / Java | `using std::sys as System;` | “`std::sys` 是哪位？” |
| Go / Rust | `func main() -> int` | “这几个字我都认识，连起来就不认识了。” |
| Java / JavaScript / PHP / Batch | `System.console.echo("Hello, World!");` | “至少有 `Hello, World`” |
| VBScript | `WScript.Quit(0);` | “终于有人记得我……等等，为什么是这里？” |
| C、C#、TypeScript 等 | 主要贡献了扩展名 | 已读不回 |

### 快速开始

```bash
git clone https://github.com/cmdplayer/Hybrid-Programming.git
cd Hybrid-Programming
```

然后：

1. 用你最爱的 IDE 打开源代码。
2. 欣赏语法高亮在十二种语言之间反复横跳。
3. 任选一个编译器，按 Enter。
4. 被拒绝后换一个编译器，重复此步骤，直到集齐 12 种不同的错误提示。
5. 回到这里，给项目点个 Star。

**环境要求：** 一个 IDE、一颗大心脏，以及 12 套装了但完全帮不上忙的工具链（可选）。

### 预期输出

```text
Hello, World!
```

以上结果需在脑内运行。如果你真的在终端看到了这行字，请先确认自己打开的是不是别的项目。

### 路线图

```
[√] 用 12 个扩展名把文件名撑到比代码还长
[√] 实现跨语言 Hello World（口头承诺版）
[√] 让语法高亮器陷入身份认同危机
[×] 找到第一个愿意编译它的编译器
[×] 让 GitHub Linguist 承认“全是违建”是一种语言
[×] 在不删任何一行的前提下通过 Code Review
[×] 成为编程语言设计课的反面教材
[×] 收到第一个 Issue：“为什么跑不了？”
```

### 参与贡献

- 欢迎提交新的扩展名，越离谱越好；建议 PR 标题至少混用三种语言。
- 欢迎精简代码，但不许删到 0 行，那样就真成空白仓库了。
- 严谨的代码审查会增加无谓的专业感，建议不要。
- **禁止提交能编译的版本**，那会破坏项目的核心定位。
- 提 Issue 时请附上编译器崩溃/沉默/叹气时的截图。

### 常见问题

**Q：这是什么语言写的？**
A：是。

**Q：能编译吗？**
A：能。在另一个平行宇宙里已经通过 CI 了。这个宇宙还在装依赖。

**Q：为什么有 12 个扩展名？**
A：本来想凑 13 个，第 13 个语言说不想参与。

**Q：有测试吗？**
A：有，12 个编译器都成功拒绝了它。测试通过率取决于你把什么算作通过。

**Q：它有什么优点？**
A：在一行代码里同时得罪了最多生态，社交效率极高。

**Q：为什么叫“杂交编程”？**
A：因为已经找不到更礼貌的说法了。命名事故的完整过程不可考。

**Q：这个项目能用于生产环境吗？**
A：不能。生产环境也不敢让它靠近。

### 开源协议

玩笑和 README 随便引用。至于源代码的正式开源协议——**还没选**。公开前记得补一份 `LICENSE`；没有许可证的公开仓库，严格来说还算不上真正的开源项目哦。

### 致谢

感谢 C、C++、C#、Go、Rust、PHP、Batch、VBScript、TypeScript、Python、Java、JavaScript 的编译器们一致拒绝本项目的语法；虽然拒绝的理由各不相同，但态度都很一致。

感谢 IDE 没有当场崩溃。

特别感谢正在读这段文字的你：**你浪费的两分钟，是本项目创下过的最长连续运行时间。**

