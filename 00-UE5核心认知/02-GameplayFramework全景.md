# 0.2 Gameplay Framework 全景：按下 Play 之后发生了什么

新手打开 UE5 模板项目时，最容易被一连串长得很像的类名劝退：`GameInstance`、`GameMode`、`GameState`、`PlayerController`、`PlayerState`、`Pawn`、`Character`、`HUD`……它们到底有什么区别？我写的“血量”“积分”“按键输入”“跨关存档”到底应该放进哪个类？

这一套由 Epic 预先搭好的核心类体系，叫 **Gameplay Framework（玩法框架）**。它不是凭空发明的八股概念，而是把一款游戏里“持久数据、裁判规则、玩家意志、物理肉身、屏幕界面”按生命周期和联机权限拆得清清楚楚的工程骨架。

---

## 1. 按下 Play（`Alt + P`）背后的完整启动链条

在编辑器里点击 **Play**（或双击打开打包后的游戏）时，UE5 会按固定顺序把下面整套骨架组装起来：

```text
[1] 启动游戏进程
     └── 创建全局唯一的 UGameInstance（贯穿整个游戏运行，切换地图也不会销毁）
           │
           ▼
[2] 加载起始地图（.umap）
     └── 创建当前运行中的 UWorld（世界容器，内含主关卡 ULevel 及所有场景 Actor）
           │
           ▼
[3] 读取该地图配置的 AGameModeBase（裁判 / 规则制定者）
     ├── 自动创建 AGameStateBase（向全员公开的战局记分板：倒计时、红蓝比分、波次）
     └── 玩家接入游戏（本地玩家或联机客户端连入）
           │
           ▼
[4] 为玩家分配“意志”与“档案”
     ├── 创建 APlayerController（玩家的大脑与遥控器：接管键鼠输入、管镜头、管 UI）
     └── 创建 APlayerState（该玩家的公开档案：昵称、击杀数、Ping、重生不丢的属性）
           │
           ▼
[5] 生成“物理肉身”并建立控制
     ├── 在关卡的 PlayerStart 位置生成默认 APawn / ACharacter（游戏里的角色实体）
     ├── 调用 PlayerController->Possess(Pawn) ──► 大脑附身到肉身上！
     └── 本地玩家初始化 AHUD / UUserWidget（画出血条、准星等屏幕界面）
           │
           ▼
[6] 依次触发所有对象的 BeginPlay()，进入 0.1 节提到的每帧主循环 Tick！
```

只要把这条链条印在脑子里，以后看到任何 UE5 项目代码，你一眼就能看明白它处于链条的哪一环。

---

## 2. 核心类职责与生命周期速查表

写代码拿不准“这个变量/功能应该塞进哪个类”时，直接对照下面这张表：

| 核心类 | 一句话定位 | 生命周期 | 多人联机下在哪里存在 | 适合放什么代码？ |
| :--- | :--- | :--- | :--- | :--- |
| **`UGameInstance`** | 跨关卡全局管理器 | 进程启动 → 退出游戏（**切关不销毁**） | 各自本地独立存在（不跨网同步） | 跨关卡保留的数据、画质/音量设置、登录态、存档与联网会话入口 |
| **`UWorld` / `ULevel`** | 运行中的游戏世界与地图 | 加载地图 → 切换地图 | 服务器与客户端各自维护一份 | 引擎管理，你主要通过 `GetWorld()` 生成 Actor、做射线检测、设 Timer |
| **`AGameModeBase`** | 裁判与游戏规则 | 随当前关卡（切关重建） | **仅服务器存在**（客户端为 `nullptr`！） | 决定默认角色/控制器类、控制玩家出生与复活、刷怪逻辑、胜负判定 |
| **`AGameStateBase`** | 全局公开战局状态 | 随当前关卡（切关重建） | 服务器 + 所有客户端（同步） | 剩余比赛时间、队伍总分、当前怪物波次、所有在线 `PlayerState` 列表 |
| **`APlayerController`** | 玩家的大脑 / 遥控器 | 随当前关卡（角色死了它还在） | 服务器存全部 PC；客户端**只存自己的 PC** | 键鼠输入全局开关、鼠标光标显示、相机切换、打开/关闭暂停菜单、`Possess` 切换控制体 |
| **`APlayerState`** | 玩家个人公开档案 | 随当前关卡（**角色死亡重生不丢**） | 服务器 + 所有客户端（同步） | 玩家昵称、击杀/死亡数、延迟 Ping、**大型项目玩家 GAS 技能与持久化属性** |
| **`APawn` / `ACharacter`** | 场景里的物理肉身 | 生成 → 死亡销毁 | 服务器 + 视野内客户端（同步） | 3D 模型、碰撞体、移动控制、动画、受击表现、当前肉身专属技能 |
| **`AHUD` / `UUserWidget`** | 2D 屏幕界面 | 随本地 `PlayerController` | 仅客户端本地（Dedicated Server 无） | 血条、准星、小地图、背包/菜单 UI 展示（只做展示，不存核心玩法状态） |

---

## 3. 新手最常搞混的 4 组边界

### 边界 1：为什么把 `PlayerController`（大脑）和 `Pawn`（肉身）拆成两个类？

刚转 UE 的开发者常疑惑：“把键盘输入全写在角色类里不行吗，干嘛多一个 `PlayerController`？”

想三个真实场景就秒懂：
- **上载具 / 切无人机**：玩家原本操控步兵 `ACharacter`，按 E 坐进坦克 `ATankPawn`。拆开后，`PlayerController` 根本不用换，只需要 `UnPossess` 步兵再 `Possess` 坦克，输入瞬间无缝切过去；
- **角色死亡切观战**：肉身 `ACharacter` 死掉被 `Destroy()` 了，但 `PlayerController` 还活着，依然能控制观战视角、按按键弹出复活菜单；
- **AI 复用同一套肉身**：同一只 `AGoblinCharacter`，挂上 `AAIController` 就是电脑敌人，如果某天做个“附身怪物”技能，直接让 `APlayerController` 去 `Possess` 它，立刻就能由玩家手操！

### 边界 2：`APawn` 和 `ACharacter` 怎么选？

`ACharacter` 继承自 `APawn`，帮你预装了三样人形角色标配：**竖直胶囊体碰撞（`UCapsuleComponent`）、骨骼网格体（`USkeletalMeshComponent`）和自带网络预测的角色移动组件（`UCharacterMovementComponent`，支持走、跑、跳、蹲、爬坡、游泳）**。

- 做人形主角、人形敌人：直接继承 **`ACharacter`**，省掉几千行移动和联机纠偏代码。
- 做汽车、飞机、炮台、滚动球体：直接继承 **`APawn`**（硬用 `ACharacter` 的竖直胶囊体反而碍手碍脚）。

### 边界 3：`AGameModeBase` 为什么客户端访问不到？

为了防作弊，UE 在架构层面规定 `AGameModeBase` **只存在于权威端（单机本机或多人服务器）**。如果在多人客户端代码里写：

```cpp
// ❌ 联机客户端上 GetAuthGameMode() 必然返回 nullptr！不判空直接崩溃
AGameModeBase* GM = GetWorld()->GetAuthGameMode();
```

需要让客户端看到的全局数据（比如“现在是第 3 波”“距离结束还剩 45 秒”），必须放在 **`AGameStateBase`** 里同步，绝不能放在 `GameMode` 里。

### 边界 4：不要把所有杂项都往 `GameInstance` 和 `GameMode` 里塞

如果一个项目把存档管理、音频管理、弹幕对象池、成就统计全塞进 `UGameInstance` 里，很快就会养出一个几千行的“上帝类”。现代 UE5 提供了专门的解耦利器——**`USubsystem`**（如 `UGameInstanceSubsystem`、`UWorldSubsystem`、`ULocalPlayerSubsystem`），引擎会自动按对应对象的生命周期创建和销毁它们。先记住这个名字，第 16.1 节会重点展开实战用法。

---

## 4. 在编辑器里哪里配置这套骨架？

装好 UE5 打开第三人称模板项目后，不用写一行代码，按 **Play** 就会自动在场景里出生一个能跑能跳的角色——秘密就藏在两处配置里：

1. **全局默认配置**：顶部菜单 **`Edit → Project Settings → Project → Maps & Modes`**
   - `Default Maps`：指定编辑器启动和游戏打包后默认加载哪张地图（`.umap`）。
   - `Default GameMode`：指定全项目默认的 `GameMode`，展开它下面的 `Selected GameMode` 就能看到它配好的 `Default Pawn Class`、`Player Controller Class`、`HUD Class`、`Game State Class`、`Player State Class`。
2. **单关覆盖配置**：编辑器右侧 **`Window → World Settings → GameMode → GameMode Override`**
   - 用来覆盖当前这一张地图的规则。例如主菜单关卡（`L_MainMenu`）覆盖为 `GM_MainMenu`（不需要出生角色，只弹 UI），战斗关卡（`L_Arena`）使用 `GM_Combat`。

> **排查小技巧**：如果以后按 Play 发现“没出生角色，镜头卡在半空”或者“键盘按什么都没反应”，90% 都是 `World Settings → GameMode Override` 没选对，或者对应的 `GameMode` 里 `Default Pawn Class` 为空、场景里忘了放 `PlayerStart`。

---

## 自测检查

确认遇到下面 4 个真实需求时，你能立刻答出该放进 Gameplay Framework 的哪个类，就可以自信进入第 1 章装环境、写代码了：

- [ ] 玩家在主菜单调好了背景音乐音量和画面分辨率，切进战斗关卡后设置不能丢失——这些数据应该放哪？
- [ ] 多人竞技模式下，玩家角色死了 5 秒后原地复活，但本局的“击杀数 / 助攻数”必须保留且全员都能在计分板看到——应该存放在 `ACharacter` 还是 `APlayerState`？
- [ ] 玩家按 `E` 从步行角色切换驾驶一辆坦克，这个过程中 `APlayerController` 会被销毁重建吗？引擎是通过哪个函数把控制权转给坦克的？
- [ ] 为什么多人游戏里，客户端执行 `GetWorld()->GetAuthGameMode()` 永远返回 `nullptr`？应该去哪个类里读取当前比赛剩余时间？
