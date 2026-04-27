---
title: Self-Balancing Mechanics / 自平衡机制
tags: [design, balance, pvp, progression, new-player-experience]
created: 2026-04-24
updated: 2026-04-24
sources:
  - summaries/get-fat-to-splash-review.md
confidence: medium
roblox_specific: true
---

## English

**Definition.** A progression or multiplayer system where the act of getting "stronger" also makes the player *less able to dominate new players* — not by capping power, but by changing *how* strength feels and functions.

### Core Pattern
Instead of:
- Hard level gating (frustrates vets)
- Power caps (flattens progression)
- Matchmaking (engineering-heavy; hard for small Roblox studios)

Use:
- Strength-linked drawbacks that are *diegetic and funny*, not punitive
- Bigger = slower · louder = easier to avoid · richer = bigger target
- The drawback must be *visible* to other players — it's part of the joke, not hidden math

### Example: *Get Fat to Splash*
- Higher weight → higher splash score (reward preserved)
- Higher weight → slower movement + slower load animation (drawback)
- Net effect: new players physically can't be griefed — the whale can barely chase them
- Balance emerges from the core fantasy, not from a balance patch

### Why This Matters on Roblox Specifically
- Roblox games usually lack real matchmaking; lobbies mix skill and level aggressively
- New-player retention collapses when vets run rampant
- A self-balancing core loop solves new-player experience *by design* and lets the dev skip matchmaking engineering altogether
- Works especially well alongside [[visualized-progression]] — the drawback is readable at a glance

### Anti-Patterns to Avoid
- Invisible drawbacks (e.g. a hidden "grief penalty" modifier) — players perceive unfairness, not balance
- Drawbacks that mostly hurt the strong player's fun (e.g. massive reload times) — pushes them to quit or to hunt newbies to compensate
- Balance through damage caps alone — the strong player still dominates movement, space, and social attention

### Related
- [[visualized-progression]] — the drawback must be visible to function socially
- [[counter-intuitive-goals]]
- [[get-fat-to-splash]]

## 中文

**定义。** 一种成长或多人机制：玩家"变强"的同时，会*自然地减弱其碾压新人的能力*——不是靠封顶数值，而是靠改变"强"的玩法形态。

### 核心模式
与其使用：
- 等级门槛（挫伤老玩家）
- 数值封顶（压扁成长）
- 匹配系统（工程量大，对小型 Roblox 工作室门槛高）

不如：
- 与实力绑定的、叙事内且好笑的"代价"，而非惩罚
- 越大越慢 · 越响越易躲 · 越富越显眼
- 代价必须对其他玩家*可见*——它是笑点的一部分，而不是隐藏数学

### 案例：《Get Fat to Splash》
- 体重越大 → 水花越大（奖励保留）
- 体重越大 → 移动越慢、加载动画越慢（代价）
- 净效果：新人物理上不会被骚扰——"鲸鱼"追都追不动
- 平衡性来自核心幻想，而非平衡性补丁

### 为何对 Roblox 特别重要
- Roblox 游戏通常没有真正的匹配系统，新手和老玩家常同场
- 老玩家横行时，新手留存会直接崩塌
- 自平衡循环把"新手体验"做进了机制本身，开发者完全可以跳过匹配系统的工程复杂度
- 与 [[visualized-progression]] 协同极佳——代价一眼可读

### 反面模式
- 隐形代价（如暗藏的"霸凌惩罚"系数）——玩家感知到的是"不公"而非"平衡"
- 主要伤害老玩家乐趣的代价（如巨长的装填时间）——要么逼走老玩家，要么逼他们去欺负新人找补
- 仅靠伤害封顶做平衡——老玩家依然在移动、空间、社交注意力上碾压

### 相关
- [[visualized-progression]]——代价必须可见才能发挥社交作用
- [[counter-intuitive-goals]]
- [[get-fat-to-splash]]
