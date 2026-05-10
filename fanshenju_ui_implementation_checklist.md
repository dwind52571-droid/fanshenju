# 《翻身局》UI 模块落地清单

这份文档把现有概念图收束成开发前的 UI 模块清单。

重要前提：

- 正式游戏界面必须是全中文 UI
- 概念图中的英文只作为生成阶段占位
- 所有玩家可见文案后续由数据表或程序 UI 动态排版

---

## 当前可用方向稿

### 整体界面

- 战斗主界面：[battle_screen_direction_a_v2.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/battle_screen_direction_a_v2.png)
- 结算界面：[results_screen_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/results_screen_direction_a_v1.png)
- 角色选择界面：[character_select_module_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/character_select_module_direction_a_v1.png)
- 地图/章节界面：[chapter_map_module_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/chapter_map_module_direction_a_v1.png)

### 战斗核心模块

- 顶部敌人信息区：[enemy_info_panel_module_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/enemy_info_panel_module_direction_a_v1.png)
- 逆转池模块：[turnaround_pool_module_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/turnaround_pool_module_direction_a_v1.png)
- 右侧按钮系统：[action_button_system_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/action_button_system_direction_a_v1.png)
- 结算分数模块：[settlement_score_module_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/settlement_score_module_direction_a_v1.png)
- 奖励卡片组件：[reward_card_component_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/ui/reward_card_component_direction_a_v1.png)

### 卡牌系统

- 卡牌系统方向：[card_system_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/cards/card_system_direction_a_v1.png)
- 花色符号系统：[suit_symbol_system_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/cards/suit_symbol_system_direction_a_v1.png)
- 卡牌正面模板：[front_card_template_direction_a_v1.png](/Users/xxd/Desktop/fanshenju-card-game/concepts/cards/front_card_template_direction_a_v1.png)

---

## 开发落地优先级

### P0：低保真原型必须实现

这些先用占位图、纯色块和简单文字完成，不追求最终美术。

- 战斗主界面布局
- 手牌区
- 敌方出牌区
- 我方出牌区
- 顶部敌人信息区
- 左下逆转池
- 右侧操作按钮
- 结算分数弹窗
- 奖励三选一弹窗

目标：

- 验证流程能不能玩
- 验证信息是否读得懂
- 验证出牌、藏牌、忍牌、了结是否顺手

### P1：视觉规范阶段

这些在低保真流程跑通后再替换成更接近概念图的资源。

- 卡牌模板
- 花色图标
- 逆转池状态
- 按钮状态
- 敌人信息面板
- 奖励卡片
- 结算分数模块

目标：

- 让 Demo 看起来像《翻身局》
- 补齐主要交互状态
- 保证中文文本排版稳定

### P2：演出与动效阶段

这些最后做，避免太早被动画细节拖住。

- 手牌选中上浮
- 卡牌飞入出牌区
- 卡牌飞入逆转池
- 敌方出牌落下
- 压牌成功反馈
- 逆转池激活
- 命运牌翻开
- 分数滚动
- 奖励卡 hover / 选中

目标：

- 让“翻身”爽起来
- 让玩家清楚知道每个动作发生了什么

---

## 主要界面拆分

### 1. 角色选择界面

模块：

- 角色列表
- 选中角色大面板
- 角色能力说明
- 初始特性说明
- 风险评分
- 开始入局按钮

必须支持状态：

- 默认
- 悬停
- 选中
- 锁定
- 未解锁

中文文案来源：

- `characters.json`

### 2. 地图/章节界面

模块：

- 章节标题
- 路线节点
- 当前节点标记
- 敌人预览
- 奖励预览
- 玩家状态条
- 前往此地按钮

必须支持节点状态：

- 未探索
- 可前往
- 当前所在
- 已完成
- 锁定
- Boss
- 高风险
- 高收益

中文文案来源：

- `chapters.json`
- `enemies.json`

### 3. 战斗主界面

模块：

- 顶部敌人信息区
- 中央对抗区
- 玩家手牌区
- 逆转池
- 左侧资源栏
- 右侧按钮系统
- 底部提示条

必须支持状态：

- 玩家选择卡牌
- 牌型合法
- 牌型不合法
- 可藏牌
- 逆转池满
- 可了结
- 不可了结
- 敌人行动中

中文文案来源：

- `ui_text.json`
- `enemies.json`
- `cards.json`

### 4. 结算界面

模块：

- 天命点对比
- 翻身池卡牌展示
- 分数拆解
- 敌方阈值对比
- 胜负状态印章
- 奖励三选一

必须支持状态：

- 正中天命
- 接近成功
- 爆点
- 险胜
- 大胜
- 失败
- 爆点失败

中文文案来源：

- `ui_text.json`
- `rewards.json`

---

## 中文 UI 文字规范

### 固定按钮建议

- 角色选择：`开始入局`
- 地图节点：`前往此地`
- 战斗按钮：`出牌`、`忍耐`、`藏牌`、`了结`
- 奖励：`选择奖励`、`重掷`
- 结算：`继续`、`查看详情`

### 数值标签建议

- `威胁值`
- `怒气`
- `倍率`
- `铜钱`
- `天命点`
- `实际点数`
- `场面分`
- `翻身分`
- `角色修正`
- `秘宝修正`
- `最终总分`
- `敌方阈值`

### 状态标签建议

- `正中天命`
- `接近天命`
- `爆点`
- `险胜`
- `大胜`
- `败北`
- `高风险`
- `高收益`
- `已完成`
- `未解锁`

---

## 开发注意点

### 不要把图片里的文字切进 UI

所有文本必须在 Godot 中动态绘制。

原因：

- 中文内容会继续修改
- 文本长度需要自适应
- 后续可能需要本地化或调字号
- AI 图中的文字不可靠

### 卡牌和 UI 必须分层

卡牌至少拆为：

- 背板
- 点数
- 花色
- 中央图形
- 状态层
- 高亮层

### 按钮必须做状态机

按钮至少有：

- 默认
- 悬停
- 按下
- 禁用
- 可用强化
- 风险确认

### 逆转池必须做独立组件

逆转池不是普通卡槽。  
它要独立维护：

- 槽位数
- 当前藏牌
- 风险状态
- 污染状态
- 命运牌揭示入口

---

## 当前结论

UI 大方向已经足够支撑低保真原型。

下一步不需要继续无限出概念图。  
更有价值的是：

- 建立数据表
- 建立 Godot 工程结构
- 先做可玩的低保真战斗循环
- 再逐步替换 UI 组件
