---
title: Physics-Based Scoring / 物理计分
tags: [mechanic, physics, feedback, scoring, luau]
created: 2026-04-24
updated: 2026-04-24
sources:
  - summaries/get-fat-to-splash-review.md
confidence: medium
roblox_specific: true
---

## English

**Definition.** A scoring mechanic where the score is derived from a physics-engine outcome (splash radius, tower height, stack count, launch distance, crash impulse) rather than from a button press, timing, or stat comparison.

### Why It Works
- The scoring signal is *diegetic* — you watch the result happen and the number is a label on what you just saw
- Players learn the rules from the world, not from a tooltip
- The output is naturally video-friendly: "look at this splash" beats "look at my 847 DPS"

### Implementation Notes (Roblox / Luau)
- Use Roblox's built-in physics for the causal part (mass, drag, forces) — don't reimplement a simulator
- Compute score from observable outputs: `mass * fallHeight` for splash, apex `y` for launches, displacement for crashes. Keep the formula legible so players can reason about it
- Cap or apply diminishing returns on the upper end; raw physics outputs are unbounded and can drift into unfun territory (instant-win one-shots)
- Replicate the score event authoritatively on the server; clients can feel the physics but must not dictate the score
- Visual spectacle *is* the feedback — invest in particles, slow-mo, and a camera zoom on the moment of scoring

### Variations
- **Splash** — mass × fall height (see [[get-fat-to-splash]])
- **Stack** — tower height or part count until collapse
- **Launch** — apex height or distance after a ramp/catapult
- **Crash** — momentum × destruction count

### Watch-outs
- Server-side authoritative physics (setting network ownership to server) adds latency — usually the wrong call for splash-style scoring; let the server *audit* the event instead
- Exploit surface: anything computed client-side in Luau can be spoofed. Validate score inputs (mass, height) against server-known state
- Edge cases: `nil` physics states (player resetting mid-fall, teleports, ragdolls) — make sure score events guard against them

### Related
- [[visualized-progression]] — scoring scales as the player's mass/size grows
- [[counter-intuitive-goals]] — scoring is often tied to "doing the absurd thing"
- [[get-fat-to-splash]]

## 中文

**定义。** 得分直接由物理引擎结果产生（水花半径、塔高、堆叠数、弹射距离、撞击冲量）的计分机制，而非按键成功、时序或数值比较。

### 为何有效
- 计分信号是*叙事内*的——你眼睁睁看着结果发生，数字只是给刚看到的画面贴的标签
- 玩家从世界本身学会规则，而不是从 tooltip
- 产出天然适配短视频："看这水花"远胜"看我 847 DPS"

### 实现要点（Roblox / Luau）
- 因果部分直接用 Roblox 内置物理（mass、drag、forces），不要自己重新模拟
- 用可观察量来算分：水花用 `mass * fallHeight`，弹射用最高点 `y`，撞击用位移等。公式要易懂，让玩家能反推
- 设上限或递减收益；原生物理输出没有上界，容易漂移到"一击必杀没意思"的区间
- 计分事件以服务器为权威复制；客户端可以感受物理，但不能决定得分
- 视觉奇观本身*就是*反馈——投资粒子、慢动作、得分瞬间的镜头推近

### 常见变体
- **水花（Splash）**——质量 × 下落高度（见 [[get-fat-to-splash]]）
- **堆叠（Stack）**——倒塌前的塔高或零件数
- **弹射（Launch）**——斜坡/弹射器后的最高点或距离
- **撞击（Crash）**——动量 × 破坏数量

### 注意事项
- 服务器权威物理（把 network ownership 设给服务器）会带来延迟——对水花类计分通常是错解，让服务器*审计*事件即可
- 作弊面：客户端 Luau 计算的一切都可被伪造。用服务器已知的状态校验得分输入（mass、height）
- 边界：`nil` 物理状态（玩家中途重置、传送、ragdoll）——计分事件要对这些做保护

### 相关
- [[visualized-progression]]——随玩家质量/体型成长而放大计分
- [[counter-intuitive-goals]]——计分常与"做荒诞的事"绑定
- [[get-fat-to-splash]]
