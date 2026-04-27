---
title: Visualized Progression / 可视化成长
tags: [progression, design, physics, game-feel]
created: 2026-04-24
updated: 2026-04-24
sources:
  - summaries/get-fat-to-splash-review.md
confidence: medium
roblox_specific: true
---

## English

**Definition.** A progression system where numerical growth is expressed as a visible, spatial, or physical change in the world — most directly, via the character's collision volume (Hitbox) — rather than (or in addition to) a stat readout.

### Why It Matters
Casual and simulator players parse visuals far faster than stat tables. Most simulators chase "number inflation" (damage 100 → 100M); past a few zeros this reads as abstract noise. Converting the same growth curve into *body size*, *limb reach*, *vehicle length*, or *environmental footprint* produces:
- Immediate, diegetic feedback — no UI required
- Memorable emergent moments ("I got stuck in the doorway")
- Shareable screenshots/clips with zero extra UX work

### Roblox Application
- Scale the `HumanoidRootPart` / character Model with level or resource progress.
- Scale vehicle or tool meshes on upgrade.
- Let the growing Hitbox interact with level geometry (blocked doorways, breakable props, altered jump arcs) — the friction *is* the joke.
- Reward visible state, not hidden state. The upgrade that *makes you 2× bigger* sells better than the one that adds +2% efficiency.

### Watch-outs
- Streaming & network: very large character volumes can strain replication and physics simulation — test with many CCU.
- Camera & occlusion: oversized characters blow out normal Roblox camera behavior; plan zoom-out rules.
- Animation rigging: a massively scaled R15/R6 rig may need custom `Motor6D` tuning or it will look broken.

### Examples
- [[get-fat-to-splash]] — body volume scales linearly with food eaten; Hitbox routinely blocks doors and platforms.
- Simulator-genre Roblox games that enlarge a pet, vehicle, or weapon silhouette on upgrade (broad pattern).

### Related
- [[counter-intuitive-goals]] — absurd shapes pair naturally with absurd goals
- [[self-balancing-mechanics]] — a growing Hitbox is the mechanism that "punishes" strength in a readable way
- [[physics-based-scoring]]

## 中文

**定义。** 一种将数值成长转换为可见、空间化、物理化变化（最直接的方式就是角色的碰撞体积/Hitbox）的成长系统，而不是（或不仅仅是）靠数值面板呈现。

### 为何重要
休闲和模拟类玩家"看图"远快于"看表"。大多数模拟器追求数值膨胀（伤害从 100 到 1 亿），过几个零玩家就麻木了，数字成了抽象噪声。把同一条成长曲线转化为*体型*、*肢体长度*、*载具长度*、*场景占地*，可以获得：
- 即时、叙事内的反馈，无需 UI
- 可记忆的涌现时刻（"我被卡在门框里了"）
- 天然可分享的截图/短视频素材

### Roblox 中的应用
- 用等级/资源进度驱动 `HumanoidRootPart` / 角色 Model 的缩放
- 载具、道具 mesh 随升级而放大
- 让膨胀的 Hitbox 与场景真实碰撞（挡住门、撞碎道具、改变跳跃弧线）——摩擦本身就是笑点
- 奖励"可见状态"而非隐藏状态。"让你变大 2 倍"的升级远比"+2% 效率"更好卖。

### 注意事项
- 流传输与网络：过大的角色体积会压力化复制与物理模拟——多 CCU 下要压测
- 相机与遮挡：超大角色会打破 Roblox 默认相机行为，需要定制缩放规则
- 动画绑定：极度缩放的 R15/R6 骨架可能需要自定义 `Motor6D` 调优，否则容易穿模

### 案例
- [[get-fat-to-splash]]——体型随进食线性增长，Hitbox 经常卡住门/跳台
- 宠物/载具/武器轮廓随升级放大的 Roblox 模拟器（广泛模式）

### 相关
- [[counter-intuitive-goals]]——荒诞体型天然配合荒诞目标
- [[self-balancing-mechanics]]——膨胀 Hitbox 就是"惩罚强者"的可视化机制
- [[physics-based-scoring]]
