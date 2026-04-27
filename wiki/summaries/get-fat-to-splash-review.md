---
title: Get Fat to Splash Review / 《Get Fat to Splash》测评
tags: [casual, physics, progression, counter-intuitive, self-balancing, virality]
created: 2026-04-24
updated: 2026-04-24
sources:
  - raw/articles/Roblox《Get Fat to Splash》测评：魔性物理模拟的流量密码.md
source_lang: zh
confidence: medium
roblox_specific: true
---

## English

Review by 开物社 (Kaiwushe) of *Get Fat to Splash*, a Roblox casual physics game that broke through a "healing/zen"-dominated casual segment with an "eat → get fat → jump → splash" loop.

### Metrics (as of March 2026)
- Total visits: 3.8M+
- Avg CCU 7-day growth: **1443.4%** (exponential ramp)
- Global Roblox rank: #238

### Core Loop
Pick up food → body grows linearly (no satiety, no cap) → jump off platform → physics engine computes splash from mass × fall height → splash converts to coins → unlock taller platforms, more efficient food, more exaggerated skins → bigger splashes. Multiplayer splash competition + shareable "giant fat guy dive" clips drive social virality.

### Key Design Takeaways
1. **Visualize the number.** Growth should grow the collision Hitbox, not a damage counter. A character stuck in a doorway because of too many burgers is funnier and more memorable than "DPS 1,000,000". See [[visualized-progression]].
2. **Counter-intuitive goals outperform wholesome ones in casual.** "Get fat" and "make a mess" lower comprehension cost and break containment faster than "heal/zen" framings. See [[counter-intuitive-goals]].
3. **Self-balancing through clumsiness.** Stronger players don't just dominate — they also move slower, load slower, and look dumber. Power is preserved; griefing is prevented. See [[self-balancing-mechanics]].
4. **Physics feedback > abstract scoring.** Splash size is a legible, satisfying, shareable scoring signal. See [[physics-based-scoring]].

### Synthesis for Roblox Developers
Author's extracted small-team breakout formula: *counter-intuitive goal + visualized physics feedback + social shareability*. Built on raw physics-engine fun rather than complex custom systems — Luau work is minimal beyond mass/splash mapping and economy hookup.

### Related
- Entity: [[get-fat-to-splash]]
- Source: [[kaiwushe]]
- Concepts: [[visualized-progression]], [[counter-intuitive-goals]], [[self-balancing-mechanics]]
- Mechanic: [[physics-based-scoring]]

## 中文

开物社对 Roblox 休闲物理游戏《Get Fat to Splash》的测评。该游戏以"进食→增肥→跳水→炸水花"的闭环，在充斥"治愈系"标签的休闲赛道中破圈。

### 关键数据（截至 2026 年 3 月）
- 总访问量：380 万+
- 7 日平均最高在线人数（Avg CCU）增长率：**1443.4%**（指数级攀升）
- Roblox 全球排名：#238

### 核心循环
拾取食物 → 体重线性增长（无饱腹感、无上限）→ 登高跳水 → 物理引擎根据重量与下落高度计算水花 → 水花兑换金币 → 解锁更高跳台、更高效增肥道具、更夸张外观 → 更大水花。多人同场比水花 + "巨型胖子跳水"短视频分享带动社交传播。

### 核心设计启示
1. **让数值可视化为物理体积。** 成长要膨胀 Hitbox，而不是 DPS 数字。胖到卡门框比"战力 1,000,000"更有记忆点。详见 [[visualized-progression]]。
2. **反常识目标在休闲赛道优于"正能量"目标。** "变胖""搞破坏"降低理解成本，传播速度远高于治愈系。详见 [[counter-intuitive-goals]]。
3. **通过"笨拙"自我平衡。** 强者不只强——他们移动更慢、加载更慢、看起来更蠢。不惩罚变强，但改变变强后的玩法。详见 [[self-balancing-mechanics]]。
4. **物理反馈优于抽象计分。** 水花大小是天然易懂、爽感强、可分享的得分信号。详见 [[physics-based-scoring]]。

### 对 Roblox 开发者的综合启示
作者提炼的小团队破局公式：*反常识目标 + 可视化物理反馈 + 社交传播性*。靠物理引擎原生趣味而非复杂自定义系统——Luau 侧只需处理质量/水花映射与经济挂钩，工程量极低。

### 相关
- 实体：[[get-fat-to-splash]]
- 来源：[[kaiwushe]]
- 概念：[[visualized-progression]]、[[counter-intuitive-goals]]、[[self-balancing-mechanics]]
- 机制：[[physics-based-scoring]]
