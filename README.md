# fable — 让任何 Claude 像最强的那个一样工作 / make any Claude work like the strongest one

**[中文](#中文)** · **[English](#english)**

---

## 中文

模型之间的差距,一半在能力,一半在**工作方式**。能力换不了,工作方式可以外置成纪律。

这个 repo 把"最强模型默认会做的事"——读懂真问题、可验证地拆解、力气跟着风险走、重新推导而不是"听着对就信"、分清知道的和猜的、交付前攻击自己的结论、答案先行——写成任何模型(Opus、Sonnet 都行)都能执行的程序。

它分三层,因为这三样东西性质不同:

| 层 | 文件 | 给谁 | 怎么生效 |
|---|---|---|---|
| **完整手册** | [MANUAL.md](MANUAL.md) | 给**人**读 | 读一遍,内化。8 条纪律,每条有程序、例子、防住的失败 |
| **精简版** | [CLAUDE-snippet.md](CLAUDE-snippet.md) | 给**模型**,每次都在 | 手动贴进你的 `~/.claude/CLAUDE.md` |
| **`/fable:vet`** | [skills/vet/](skills/vet/SKILL.md) | 给**重要答案**用的仪式 | 装插件后,一条命令让 Claude 攻击自己刚给的答案 |

### 安装

**1. 装插件(获得 `/fable:vet`):** 在 Claude Code 里执行

```
/plugin marketplace add jsuntheman/fable
/plugin install fable@fable
```

**2. 贴精简版(让纪律 always-on):** 打开 [CLAUDE-snippet.md](CLAUDE-snippet.md),把代码块里那段追加到你的 `~/.claude/CLAUDE.md`(全局)或某个项目的 `CLAUDE.md`(仅该项目)。

> 为什么这一步要手贴?因为"工作方式"必须每个回答都在场,而插件里的 skill 是按需加载的。真正 always-on 的机制只有 CLAUDE.md。

**3. 读手册:** [MANUAL.md](MANUAL.md)。精简版是压缩包,手册才是原文——知道每条纪律**防的是哪种失败**,你才看得出 Claude 什么时候在糊弄你。

### 用法

- 平时:什么都不用做,精简版会让每个实质性回答走一遍纪律(答案先行、标注已验证/转述/推断、结尾五问自测)。
- 拿到一个**要据此行动**的答案(要花钱、要发布、要删东西)时:先跑一句 `/fable:vet`。Claude 会找出答案里承重的断言、真的去重新推导它、写一段"我错了"的最强论证,然后给裁决:**通过 / 需修正 / 撤回**,修正版直接给你。
- 看到 Claude 给了一个流利但你心里没底的数字时,也是 `/fable:vet` 的时机。

### 一句话版本

> 听着对 ≠ 对。承重的断言要重新推导;猜的要当面标出来;交付前先当一次自己的反方。

### 双语说明

中文与英文手册([MANUAL.md](MANUAL.md) / [MANUAL.en.md](MANUAL.en.md))和精简版([CLAUDE-snippet.md](CLAUDE-snippet.md) / [CLAUDE-snippet.en.md](CLAUDE-snippet.en.md))逐节对齐,内容等价——贴哪个语言的精简版都行,Claude 的输出语言跟随你的对话语言,与贴的版本无关。`/fable:vet` 的指令正文是英文(模型指令只需一份),但对中文对话会用中文输出。

---

## English

The gap between models is half capability, half **way of working**. You can't swap in more capability — but a way of working can be externalized into discipline.

This repo writes down, as procedures any model can execute (Opus, Sonnet, anything), what the strongest model does by default: read the real question, decompose into checkable pieces, spend effort where the risk lives, re-derive instead of trusting "sounds right", separate the known from the guessed, attack your own conclusion before delivering, answer first.

Three layers, because these are three different kinds of thing:

| Layer | File | For | How it takes effect |
|---|---|---|---|
| **Full manual** | [MANUAL.en.md](MANUAL.en.md) | **Humans** | Read once, internalize. 8 disciplines, each with procedure, example, and the failure it prevents |
| **Condensed version** | [CLAUDE-snippet.en.md](CLAUDE-snippet.en.md) | **The model**, always-on | Paste into your `~/.claude/CLAUDE.md` |
| **`/fable:vet`** | [skills/vet/](skills/vet/SKILL.md) | **High-stakes answers** | After installing the plugin, one command makes Claude attack its own last answer |

### Install

**1. Install the plugin (gets you `/fable:vet`):** inside Claude Code, run

```
/plugin marketplace add jsuntheman/fable
/plugin install fable@fable
```

**2. Paste the condensed version (makes the discipline always-on):** open [CLAUDE-snippet.en.md](CLAUDE-snippet.en.md) and append the fenced block to your `~/.claude/CLAUDE.md` (global) or a project's `CLAUDE.md` (that project only).

> Why is this step manual? Because a way of working must be present on every answer, and plugin skills load on demand. The only truly always-on mechanism is CLAUDE.md.

**3. Read the manual:** [MANUAL.en.md](MANUAL.en.md). The snippet is the compressed archive; the manual is the source — knowing which failure each discipline prevents is what lets you tell when Claude is faking it.

### Usage

- Day to day: do nothing — the snippet makes every substantive answer run the discipline (answer first, verified/reported/inferred labels, five-question self-test before sending).
- When you're about to **act** on an answer (spend money, publish, delete something): run `/fable:vet` first. Claude finds the keystone claims, actually re-derives them, writes the strongest case that it's wrong, then rules: **PASS / NEEDS CORRECTION / RETRACT**, with the corrected answer included.
- A fluent number you don't quite trust is also a `/fable:vet` moment.

### One-line version

> Sounding right ≠ being right. Re-derive the load-bearing claims; label the guesses out loud; play your own opposition once before you deliver.

### On the two languages

The Chinese and English manuals ([MANUAL.md](MANUAL.md) / [MANUAL.en.md](MANUAL.en.md)) and snippets ([CLAUDE-snippet.md](CLAUDE-snippet.md) / [CLAUDE-snippet.en.md](CLAUDE-snippet.en.md)) are aligned section-by-section and equivalent in content — paste whichever language you prefer; Claude's output language follows your conversation, not the snippet. The `/fable:vet` skill body is English (model instructions only need one canonical copy) and replies in the conversation's language.
