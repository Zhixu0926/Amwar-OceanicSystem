# Amwar 远洋系统 (Amwar Oceanic System)

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-blue?style=flat-square)
![Towny](https://img.shields.io/badge/Depend-Towny-green?style=flat-square)
![Slimefun](https://img.shields.io/badge/Depend-Slimefun-orange?style=flat-square)
![License](https://img.shields.io/badge/License-GPL--3.0%20or%20MIT-lightgrey?style=flat-square)

**Amwar 远洋系统** 是一个专为 Minecraft 服务器设计的大型综合性海洋玩法插件。本插件深度融合了 **Towny（城镇系统）** 与 **Slimefun（粘液科技）**，引入了拟真的船只调度、海上跑商、委托运输、战舰组装以及深度定制的海战系统，旨在为玩家提供沉浸式的远洋经济与军事体验。

## 📌 核心特性 (Features)

### 1. 远洋经济系统 (Oceanic Economy)
*   **海上跑商**：接取短/中/远程跑商任务，需支付押金。交付后退还押金并获取高额报酬。支持城主设置税务。
*   **远洋委托**：玩家可发布物资运输委托。接单者需装船并在船坞核心将物资“打包”成带有 `运输中` NBT 标签的潜影盒。到达目的地船坞交付后，委托方打开获取物资。
*   **失败惩罚**：运输途中船沉或玩家死亡，押金将作为补偿转移给委托方。

### 2. 拟真船只系统 (Vessel System)
*   **物理载体**：所有船只以“箱子”为实体载体，放置水面召唤，蹲下右键回收至背包。
*   **耐久与油耗**：船只拥有血量与油量（煤炭驱动），随时间消耗燃料。
*   **超大号存储容器**：回收后船体转为一个手持箱子，保留剩余物品并提供记录。
*   **多类型船只**：
    *   *客轮*（小型 5人 / 中型 10人 / 重型 15人）：速度快，载人为主。
    *   *货轮*（轻型 5箱位 / 重型 10箱位）：载货量大，油耗高。

### 3. 战列舰与海战系统 (Naval Combat)
*   **战列舰组装**：分为轻型冲锋艇、轻型战列舰、重型战列舰，拥有不同的载人量、血量和耐久。
*   **炮台系统**：在船坞核心配置炮台。玩家右键炮台设置位成为炮手，准星即瞄准方向，右键开炮（5秒CD），需消耗船舱内的炮弹。
*   **战斗限制**：非战争期间伤害极低（限制为1）；海战期间禁止回收船只，防止残血规避。
*   **击杀播报**：击沉敌舰全服播报 `[船坞名]XX号舰船 击沉了 [船坞名]XX号舰船`。

### 4. 载具制造系统 (Crafting)
*   基于铁砧的**零件加工台**（热机、高爆火药、不锈钢）。
*   基于工作台的**组装台**（复合装甲板、各类发动机、炮弹、炮台等）。
*   与 **Slimefun** 深度联动（如大马士革钢的产出）。

### 5. 船坞系统 (Shipyard Hub)
*   城镇必须拥有“船坞”才能接入远洋玩法。船坞核心是接取任务、配置炮台、打包/交付物资、维修船只的核心枢纽。

---

## 🛠️ 开发者指南 (Developer Guide)

本项目采用面向对象与模块化设计，建议代码结构如下：

```text
com.amwar.oceanic
├── AmwarOceanic.java          # 主类
├── api/                       # 对外开放的 API 接口 (供其他插件调用)
├── managers/                  # 核心管理器
│   ├── VesselManager.java     # 船只召唤、回收、持久化
│   ├── CombatManager.java     # 海战状态、高光、播报
│   ├── EconomyManager.java    # 跑商、委托数据与 NBT 处理
│   └── CraftingManager.java   # 自定义配方注册
├── objects/                   # 实体类
│   ├── Vessel.java            # 船只抽象类 (船体、燃料、血量)
│   ├── VesselType.java        # 客轮/货轮/战列舰枚举
│   └── Cannon.java            # 炮台对象
├── commands/                  # 玩家与管理员指令
├── listeners/                 # 事件监听 (玩家交互、船体受损、死亡处理)
└── utils/                     # 工具类 (NBT 处理、CD 管理、ItemBuilder)
