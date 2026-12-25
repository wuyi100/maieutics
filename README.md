免责声明：请以实际为标准，因为开发者无法完全处理掉 AI 幻觉。

# 精神助产术（maieutics / Socratic Midwifery）

> 用连续多轮、带确认的提问，把用户的想法和 AI 的理解对齐，先形成蓝图，再动手执行。

声明：下面的项目内容非开发者撰写，可能出现与实际情况不符的状况，请以实际为标准，具体功能经供参考（实际上是对AI幻觉没招了）。

- 仓库：https://github.com/wuyi100/maieutics
- 中文名：**精神助产术**
- 兼容名称：精神催产术、苏格拉底式精神助产术
- 英文名：**Maieutics** / **Socratic Midwifery**
- 当前版本：v0.2（基础文档持续完善）
- 适用平台：通用 Skill，优先适配 DeepSeek Harness、Claude Code、豆包
- 反馈：GitHub Issues（https://github.com/wuyi100/maieutics/issues）QQ邮箱：2632441682@qq.com
- 许可证：[maieutics（精神助产术）非商业许可 v1.0](LICENSE)（可修改，须注明修改处；禁止未经授权商用）

## 这是什么

一套用于 AI 对话的需求对齐方法：先通过多轮问答把不确定的地方问清楚，每轮复述确认，再把确认结果写进方案文档；等用户确认蓝图后，再让 AI 开始执行。

## 适用场景

- 只有粗略想法，需要先问清楚再出方案。
- 有灵感或新点子，想进一步梳理。
- 学习时想“深度学习”、了解事情运行的原理，可以通过不断提问把问题问透。
- 说出关键词、AI 识别到正在做项目并确认后进入，或手动调用。

## 名称与来源

- 中文名“精神助产术”取自古希腊苏格拉底的典故：苏格拉底在城邦里找人提问、反驳、再提问，反复对话；别人说他是最智慧的人，他却否认。
- 柏拉图在《泰阿泰德篇》中把苏格拉底的提问方法比作“助产术”，帮对方把自己心里的想法“生出来”。
- 英文标准说法：**Socratic Midwifery**；学术名称：**Maieutics**。

> **⚠️ 注意事项**
>
> 开发者习惯使用**语音输入**（手机端语音识别）提高效率，并采用**手机与电脑连接**的方式开发；键盘打字效率不足、使用起来不够方便。文档和提问尽量详细精确。

## 要解决的问题

- AI 幻觉：用户说的话，AI 可能理解成另一个意思；AI 的底层逻辑是在“猜”。
- 单轮对话容易理解错；多轮提问与确认能提高一致性。
- 换窗口或上下文压缩会丢掉之前的对齐信息，幻觉又会回来。
- 目标：动手前先对齐“用户想象中的东西”和“AI 的理解”，减少返工，提高效率。

## 基本用法

- 默认每轮 **5–8 个问题**，带选项与建议项；用户可以自行调整节奏或补充信息。
- 每轮：复述已确认内容 → 列出问题 → 用户回答 → 把新结论写回方案文档，并更新待确认清单。
- 结束条件：待确认清单没有阻塞项，且用户明确说“可以了”，才进入方案确认或执行。
- 触发方式：说出关键词、手动调用直接进入；AI 识别到用户正在做项目时，先确认是否使用本 Skill，确认后再进入。
- 文档存档与 Git 提交节奏：由 AI 根据用户自己的习惯和当前项目约定判断；每版方案保留独立记录，建议一版一提交。

## 安装与使用

### 通用方式（推荐：让 AI 帮你装）

复制下面这段话，发给能访问本地文件或终端的 AI：

```text
请帮我安装这个 Skill：https://github.com/wuyi100/maieutics
下载仓库，把整个文件夹放到你当前平台的 skills 目录下，文件夹名用 maieutics；
确认能读到 SKILL.md，安装完成后告诉我怎么调用，并测试说“精神助产术”能不能触发。
```

### DeepSeek Harness

把下面这段直接发给 DeepSeek Harness：

```text
请把 https://github.com/wuyi100/maieutics 安装为我的 Skill：
下载仓库到你的 skills 目录下，文件夹名用 maieutics，读取 SKILL.md；
如果当前版本有专门的导入入口，就按实际入口导入。完成后告诉我如何调用。
```

### Claude Code

在终端执行（macOS / Linux）：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/wuyi100/maieutics.git ~/.claude/skills/maieutics
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
git clone https://github.com/wuyi100/maieutics.git "$env:USERPROFILE\.claude\skills\maieutics"
```

装好后，在 Claude Code 里直接说“用精神助产术帮我……”即可；也可以让 Claude Code 自行执行安装。

### 豆包

复制下面这段话发给豆包：

```text
请帮我添加这个 Skill：https://github.com/wuyi100/maieutics
下载并读取 SKILL.md，按你当前客户端支持的方式导入为技能；
完成后告诉我怎么在对话里调用，并测试说“精神助产术”能不能触发。
```

### 与个人 AI 档案搭配

本 Skill 可与开发者的个人 AI 使用档案配套使用；可能会更方便，也可能会更麻烦，按个人需求选择是否一起用。

## 依赖与上下文

- 对上下文容量要求较大，**建议把上下文窗口开到最大**。
- 以单窗口长对话为主；长对话中通过关键词提取/压缩，把关键结论补充进文档。
- 关键结论写进方案文档；换窗或上下文压缩前先重读文档。
- 开发者建议：每控制一定长度，通过 Git 向 GitHub 仓库提交一次，保留阶段成果，避免上下文过长或压缩后再次出现 AI 幻觉。

## 注意事项

- 默认把所有不确定的问题问清楚，这样能降低 AI 幻觉。
- 追求效率时，可以抓重点，只问关键、重要、阻塞性的事项；其他不确定项留在待确认清单里，不当作已确认。
- 关键事实需要核验，并在正文中标注来源链接和文件路径；尽量参考官方文献；不清楚的内容继续询问，不自行猜测。

## 仓库结构

```text
/
├─ SKILL.md                 # 触发方式、规则、流程入口
├─ README.md                # 项目介绍与使用入口
├─ LICENSE                  # maieutics 非商业许可 v1.0
├─ docs/
│  ├─ 使用手册.md            # 详细步骤与示例
│  ├─ 灵感与背景.md          # 问题成因、苏格拉底故事与参考来源
│  ├─ 注意事项.md            # 依赖、边界、效率规则、语音输入习惯
│  └─ 方案/                  # 历史版本 v0.1.0–v0.1.5 与当前 v0.2（见版本对照）
├─ templates/
│  └─ 案例记录模板.md
└─ cases/
   ├─ 简知.md               # 全流程案例
   ├─ 精神助产术.md          # 本 Skill 自身开发过程
   └─ assets/               # 案例截图
      ├─ maieutics-01-unresolved.png
      └─ maieutics-02-round2.png
```

## 文档入口

- [SKILL.md](SKILL.md)：Skill 入口与执行规则
- [使用手册](docs/使用手册.md)
- [灵感与背景](docs/灵感与背景.md)
- [注意事项](docs/注意事项.md)
- [当前方案 v0.2](docs/方案/精神助产术_方案_v0.2.md)
- [版本对照](docs/方案/版本对照.md)
- [案例记录模板](templates/案例记录模板.md)
- [案例：简知](cases/简知.md)
- [案例：精神助产术 Skill 开发过程](cases/精神助产术.md)

## 参考来源

- Stanford Encyclopedia of Philosophy, *Plato on Knowledge in the Theaetetus*：https://plato.stanford.edu/entries/plato-theaetetus
- Plato, *Theaetetus*, trans. David Horan（Platonic Foundation）：https://www.platonicfoundation.org/translation/theaetetus/

## English Overview

**Maieutics (Socratic Midwifery)** is a dialogue-first skill for aligning a rough idea or learning goal with an AI before execution. Instead of giving a full solution immediately, the AI asks 5–8 focused questions per round, each with options and a recommended answer, restates what has been confirmed, and records decisions in a Markdown plan. The process continues until there are no blocking unknowns and the user explicitly confirms; only then does the AI execute. It is designed to reduce AI hallucination caused by guessing and lost context, and includes notes on context management, fact-checking, and source citations.

- Repository: https://github.com/wuyi100/maieutics
- Chinese names: 精神助产术（兼容：精神催产术、苏格拉底式精神助产术）
- License: maieutics Non-Commercial License v1.0 (modification allowed with attribution; commercial use requires written permission)

## 许可证

本仓库采用《maieutics（精神助产术）非商业许可 v1.0》，参考自简知仓库的非商业许可。允许免费获取、阅读、复制、修改，用于学习、研究、测试与个人非商业使用；对外分发须注明原作品名称、来源与修改处；禁止未经授权的商业使用。详见 [LICENSE](LICENSE)。

## 免责声明

本仓库为个人整理的 AI 对话方法说明，不提供任何医疗、法律或商业建议。内容经 AI 辅助整理，可能出现与实际情况不符的状况，请以实际为准；欢迎通过 Issues 反馈。
