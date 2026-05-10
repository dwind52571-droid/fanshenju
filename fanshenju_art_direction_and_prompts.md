# 《翻身局》美术方向与 UI 出图提示词

这份文档的目标是两件事：

1. 固定《翻身局》的整体美术方向，避免不同图片风格跑偏
2. 给出可以直接喂给 `imageV2` 的分模块提示词，每个提示词只生成一张图

这不是最终定稿，而是首轮探索标准。  
我们后续可以基于生成结果继续收紧风格。

---

## 一、总体美术方向

### 当前推荐主方向

**旧街江湖赌局 + 民俗纸牌器物 + 微霓虹异色**

这套方向的目标是：

- 有中国气质，但不落入常见武侠手游套路
- 有现代审美和商业感，但不做廉价赛博风
- 有年代感和故事感，几年后看也不容易过时

### 关键词

- 木质茶桌
- 河面反光
- 油灯与纸灯笼
- 铜钱、签帖、账册、蜡封、印章
- 墨迹、烟气、潮气、水纹
- 半写实、平面化控制、轻戏剧灯光

### 不要的方向

- 不要三国杀武将风
- 不要纯 Balatro 扑克赌场风
- 不要重赛博荧光夜店风
- 不要廉价手游国风立绘风
- 不要过度写实到像影视概念图

### 推荐视觉气质

- 70% 民俗江湖
- 20% 都市异色
- 10% 神秘命数感

### 参考情绪

- 克制
- 潮湿
- 有烟火味
- 有局中人之间的试探和算计
- 好看但不喧哗

---

## 二、固定风格规则

为了让每张图都像同一个游戏，后续所有出图都尽量遵守这些规则。

### UI 语言规则

正式游戏界面必须使用 `全中文 UI`。

生成概念图时可以允许文字作为占位，但所有界面结构都要为中文排版服务：

- 按钮、标题、角色名、关卡名、奖励名、状态名、结算文案最终全部是中文
- 英文只作为生成阶段的临时占位，不代表最终设计
- 如果模型不能稳定生成中文，请它减少伪文字，保留干净的中文文本占位区
- 后续代码和配置表不得使用英文作为正式玩家可见文案

### 色彩系统

- 主色：茶褐、墨黑、暗红、脏金
- 辅色：河青、灰绿、旧纸黄
- 点缀色：低饱和霓虹青、钝朱红

避免：

- 高饱和紫色主导
- 大面积纯蓝纯粉
- 过亮的白金高光

### 质感系统

- 纸张要有纤维感
- 木头要有旧漆磨损感
- 金属要偏旧铜，不要镜面金
- 光线要像灯火，不像摄影棚

### 造型系统

- UI 边框偏器物感，不偏欧美奇幻
- 图案以印章、签文、账册、窗棂、水波纹为主
- 牌面要简洁清晰，不要过多繁饰

### 镜头系统

- 主界面图优先正视角或轻透视，便于落地成 UI
- 角色图优先半身像到七分身
- Boss 图允许更戏剧化、更压迫

---

## 三、通用负面提示词

每张图都建议追加这一段负面提示词，减少跑偏。

```text
no anime gacha style, no generic wuxia mobile game, no over-saturated cyberpunk, no fantasy armor hero, no futuristic hologram overload, no casino Las Vegas style, no western medieval design, no purple-dominant palette, no chibi, no cute cartoon proportions, no excessive glow bloom, no cluttered composition, no unreadable UI, no low-detail muddy textures
```

---

## 四、首轮 UI 出图顺序建议

建议先按这个顺序出图：

1. 战斗主界面
2. 结算界面
3. 角色选择界面
4. 地图/章节界面
5. 秘宝选择界面
6. 卡牌模板
7. 第一章敌人头像风格
8. 第一章 Boss 演出图

原因是：

- 先看主界面，最快知道方向对不对
- UI 定了，角色和卡牌更容易收风格

---

## 五、提示词模板说明

每条提示词都默认目标：

- 输出 1 张高质量概念图
- 重点看结构、气质、材质和风格一致性
- 不是最终切图，不强求完全可开发，但要明显可落地

你喂给 `imageV2` 时，建议保留英文主体提示，这样通常更稳定。  
中文说明可以保留在前后补充。

---

## 六、提示词 01：战斗主界面概念图

### 用途

验证游戏主战斗场景的总体气质、信息布局和牌桌氛围。

### 提示词

```text
UI concept art for a premium indie Chinese-themed roguelite card game called "Fanshenju". Main battle screen, landscape PC game interface, centered around an old teahouse gambling table mixed with subtle neon-river ambience. The world is not ancient fantasy, not pure cyberpunk, but a timeless atmospheric blend of jianghu folklore, folk gambling culture, and moody urban night reflections.

Layout must clearly show:
- top area enemy portrait panel with enemy title, threat value, and current played cards
- center stage card table where played cards and versus actions happen
- bottom area player's hand cards in a readable fan layout
- lower side area for "turnaround pool" / destiny pool with 1 to 3 stored cards
- side resource panel for anger, multiplier, coins, and status
- clear action buttons for play, endure, stash, settle

Visual style:
- semi-realistic 2D game UI concept
- refined graphic design sense
- old wood, worn brass, paper slips, seals, ink traces, faint smoke, lantern light, water reflections
- restrained palette of tea brown, ink black, muted red, tarnished gold, river green
- readable, elegant, premium, moody, dramatic but not cluttered
- subtle Chinese ornamental motifs from ledgers, window lattice, stamp seals, ripple patterns
- interface should feel shippable for a stylish indie PC card game

camera straight-on, composition balanced, excellent information hierarchy, sharp readable UI blocks, tasteful lighting, atmospheric, cohesive art direction
```

### 合格标准

- 一眼能看出这是卡牌战斗主界面
- 看起来不是三国杀换皮，也不是普通扑克桌
- 牌桌、翻身池、敌人区、操作区都清楚
- 整体有高级感，不土、不花、不乱

---

## 七、提示词 02：关卡结算界面概念图

### 用途

验证翻命运牌和总成绩对比的结算演出是否有仪式感。

### 提示词

```text
Refined second-pass end-of-battle results screen concept for a premium indie Chinese-themed roguelite card game called "Fanshenju". Landscape PC game interface. Keep the same art direction as the approved battle screen direction: old-street jianghu gambling world, folk card artifacts, subtle neon-river ambience, restrained, atmospheric, timeless, semi-realistic 2D UI concept.

This screen should feel ready for real game implementation, not just poster art. The focus is the dramatic reveal of the destiny card and a readable score breakdown after a risky battle.

Important correction goals:
- prioritize readability and real UI hierarchy
- reduce fake decorative text density
- leave clean title areas for later typography replacement
- make the destiny reveal the emotional centerpiece
- make score comparison easy to scan in under two seconds

Required layout:
- center: dramatic destiny reveal area with one revealed destiny card and the stored turnaround cards nearby
- upper or center panel: target destiny point versus actual total result
- side or lower panel: clear score breakdown for board score, turnaround score, character bonus, relic bonus, final total
- visible outcome state area: perfect hit, close success, or bust
- bottom area: three reward choices or next-step reward modules
- subtle back/continue button area

Visual style:
- worn wood, aged brass, textured paper, stamp seals, ledger fragments, ink marks, soft smoke, lantern glow, river-night reflections
- restrained palette: tea brown, ink black, muted cinnabar, tarnished gold, river green
- elegant premium indie interface, practical and atmospheric
- dramatic but controlled lighting, no loud casino celebration

The image must feel like a results screen that could actually ship in a game. Strong hierarchy, clear spacing, a focused reveal moment, modular panels, production-friendly layout, consistent worldbuilding.

Do not rely on generated Chinese text accuracy. Use clean text placeholder areas instead of dense fake writing.

no anime gacha style, no generic wuxia mobile game, no over-saturated cyberpunk, no fantasy armor hero, no futuristic hologram overload, no casino Las Vegas style, no western medieval design, no purple-dominant palette, no chibi, no cute cartoon proportions, no excessive glow bloom, no cluttered composition, no unreadable UI, no low-detail muddy textures
```

### 合格标准

- 能感受到“最后翻牌”的悬念
- 分数构成清楚，不是一团花哨特效
- 奖励区存在感明确

---

## 八、提示词 03：角色选择界面概念图

### 用途

验证角色系统的呈现方式和人物气质是否统一。

### 提示词

```text
Refined second-pass character selection screen concept for a premium indie Chinese-themed roguelite card game called "Fanshenju". Landscape PC interface. Keep the same art direction as the battle screen direction: old-street jianghu gambling world, folk card artifacts, subtle neon-river ambience, restrained, moody, elegant, timeless.

This screen should feel like selecting a dangerous table-side identity, not recruiting fantasy heroes. It must look like a real game screen with clear modular layout and readable character differentiation.

Important correction goals:
- stronger production-friendly UI hierarchy
- less fake text, more clean label areas
- stronger distinction between the six character archetypes
- keep portraits grounded as jianghu specialists, not martial champions
- preserve premium atmosphere without visual clutter

Required layout:
- one large featured character panel in the center or left-center
- five smaller selectable character panels arranged clearly around or below
- each character panel has space for title, short playstyle tag, and one signature mechanic icon
- a starter details panel showing a concise role summary and passive ability area
- a clear confirm / begin run button
- optional small background environment hinting at the hidden gambling world

Character archetype direction:
- a risk-taking loner
- a calculating strategist
- a swift drifter
- a merchant operator
- a hidden restrained figure
- a fate-reading mystic

Visual style:
- semi-realistic painted portraits
- characters are occupation-based jianghu figures and secret card-table specialists
- subtle mix of traditional silhouettes and modern tailoring
- paper dossiers, brass clips, seal marks, ledger motifs, ink textures
- restrained palette: tea brown, ink black, muted red, tarnished gold, river green
- premium indie UI, practical, atmospheric, not gacha, not heroic war roster

The image must feel implementable as a real selection screen. Strong spacing, modular character cards, clean portrait anchoring, obvious selected state, elegant but functional.

Do not rely on generated Chinese text accuracy. Use structured title and text placeholder areas instead of dense fake writing.

no anime gacha style, no generic wuxia mobile game, no over-saturated cyberpunk, no fantasy armor hero, no futuristic hologram overload, no casino Las Vegas style, no western medieval design, no purple-dominant palette, no chibi, no cute cartoon proportions, no excessive glow bloom, no cluttered composition, no unreadable UI, no low-detail muddy textures
```

### 合格标准

- 人物像“局中人”，不是“武将”
- 选人界面看起来是独立卡牌游戏，不像抽卡手游
- 每个角色有明确气质差别

---

## 九、提示词 04：地图/章节界面概念图

### 用途

验证剧情模式推进的章节和节点地图风格。

### 提示词

```text
Chapter map screen concept art for a narrative roguelite card game set in a Chinese jianghu gambling world. Landscape PC interface. The map should feel like a journey through hidden gambling circles: old street teahouses, river boats, luxury gambling halls, and a final high terrace of fate.

Show:
- a branching route map with 3 visible nodes in the current chapter
- chapter title panel
- current player token or marker
- preview of upcoming enemy encounter types and rewards
- atmospheric background integrated with the map, as if the route is drawn on a ledger, a contract scroll, or over a city-night river chart

Style:
- elegant map design, premium indie game UI
- paper, ink, brass, seal stamps, wood textures, river ripple motifs
- restrained dramatic lighting
- the map should feel tactile and mysterious, halfway between a contract document and a secret route plan
- not fantasy overworld, not cartoon board game
```

### 合格标准

- 有“跑图感”，但不俗套
- 章节主题能被背景和节点气质带出来
- 像秘密路线图，不像普通大地图

---

## 十、提示词 05：秘宝选择界面概念图

### 用途

验证 Roguelite 奖励三选一界面的仪式感和收藏感。

### 提示词

```text
Reward selection screen concept art for a premium indie roguelite card game inspired by Chinese folk gambling culture. Landscape PC interface. The scene should show three mysterious relic choices placed on an old table after a tense victory.

Must include:
- three distinct relic cards or relic objects as the focus
- each relic has a title plaque and short mechanical summary area
- a subtle lingering sense of smoke, lamp light, stamped paper slips, and used playing cards
- optional small coin total and run status in a corner

Art direction:
- tactile relic presentation, each item feels collectible and rule-bending
- antique brass, carved wood, talisman paper, jade token, lacquered tags, ledger seals
- elegant, moody, premium, restrained
- not loot explosion, not fantasy treasure chest, not bright gacha celebration

composition clean, centered, ceremonial, desirable, highly readable
```

### 合格标准

- 三选一奖励很诱人
- 物件感强，有“秘宝”味道
- 没有俗气的开箱页感

---

## 十一、提示词 06：卡牌模板概念图

### 用途

验证基础牌面设计是否清晰、耐看、易读。

### 提示词

```text
Playing card template concept art for a stylish Chinese-themed roguelite card game. Show a small set of card faces and card backs designed for readability and personality. The system uses familiar poker ranks but with a unique world flavor.

Requirements:
- clear rank and suit readability first
- suits reimagined through subtle thematic motifs: hearts as human bonds, spades as blades, diamonds as wealth, clubs as schemes, jokers as fate
- card fronts should be elegant, minimal, premium, and game-readable
- card backs should feel mysterious, tied to contracts, seals, river ripples, and hidden gambling circles
- include a few sample cards laid out on a wooden table

Visual style:
- not ornate to the point of unreadability
- restrained decorative details
- textured paper, stamp motifs, old print feel, subtle metallic accents
- premium indie graphic design, semi-flat with light material realism
```

### 合格标准

- 点数和花色一眼能认
- 牌背有记忆点
- 不要繁到影响出牌阅读

---

## 十二、提示词 07：第一章敌人头像风格图

### 用途

验证第一章普通敌人的角色风格。

### 提示词

```text
Character portrait concept sheet for enemies from the first chapter of a Chinese roguelite card game set in hidden teahouse gambling circles. Show three bust portraits side by side: a rumor-listening storyteller broker, an abacus accountant, and a lantern-lit teahouse proprietor.

They should feel like dangerous table-side specialists, not warriors:
- clever, observant, socially powerful
- expressive faces, occupation-based silhouettes
- rich material details in cloth, accessories, paper tags, abacus beads, lantern glow

Style:
- semi-realistic painted portrait art
- moody teahouse lighting
- muted brown, red, brass, and ink tones
- subtle modern art-direction polish, not old TV costume drama, not anime
- premium indie card game character design, memorable and grounded
```

### 合格标准

- 三人一眼能区分职业和性格
- 有“牌桌对手”的压迫感
- 没有变成传统古装剧角色照

---

## 十三、提示词 08：第一章 Boss 演出图

### 用途

验证章 Boss 是否有足够的压迫感和辨识度。

### 提示词

```text
Boss key art for "Night Lamp Proprietor", the first chapter boss of a stylish Chinese roguelite card game about turning the tables in secret gambling duels. Half-body to three-quarter portrait, cinematic but still suitable for game UI integration.

Character concept:
- the true controller of an old teahouse card den
- reads people through lamp light and hesitation
- elegant, calm, dangerous, never physically imposing in a brute-force way

Visual direction:
- warm lantern glow against deep shadow
- wood, brass, old paper, ledger motifs, hanging curtains, smoke haze
- subtle unsettling detail that implies he manipulates outcomes and fate
- premium semi-realistic painted concept art
- dramatic but restrained, not fantasy supervillain, not martial arts poster
```

### 合格标准

- 有 Boss 气质
- 靠神态和控场感压人，不靠夸张武力
- 和第一章普通敌人在同一世界观里，但明显更高一层

---

## 十四、首轮验收清单

你把图生成出来后，我建议我们按这 8 条去看：

1. `是否像同一个游戏`
2. `是否过于像手游国风`
3. `是否过于像 Balatro 或普通扑克桌`
4. `主信息是否足够清楚`
5. `配色是否稳定`
6. `材质是否统一`
7. `人物是否像局中人而不是武将`
8. `是否有长期不过时的可能`

---

## 十五、我对当前风格的判断

当前最值得尝试的不是“大而炫”，而是：

**克制、潮湿、带器物感、带牌桌权谋气。**

如果我们把这一点守住，《翻身局》会更像一款真正有辨识度的独立卡牌游戏，而不是某种熟悉类型的换皮。
