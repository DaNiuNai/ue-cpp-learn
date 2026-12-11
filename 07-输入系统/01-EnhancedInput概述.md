# 7.1 Enhanced Input 概述：为什么 UE5 废弃了旧输入系统

在 UE4 和早期 UE5 中，处理玩家输入靠的是 Project Settings 里的 `Action Mappings` 和 `Axis Mappings`（旧输入系统）。从 UE 5.1 起，这套系统已被官方正式标记为 **Deprecated（已废弃）**，**Enhanced Input（增强输入系统）**成为 UE5 唯一推荐的标准输入方案。

这一节先讲清旧输入系统到底死在哪里，再理顺 Enhanced Input 的完整数据管线与上下文优先级机制。

---

## 1. 为什么 UE5 强制淘汰旧输入系统？

旧输入系统最大的问题，是把**物理按键**、**输入加工逻辑**和**游戏动作**全揉在了一起。项目稍微复杂一点，就会撞上下面四堵墙：

| 工程需求 | 旧输入系统（Legacy Input） | Enhanced Input |
| :--- | :--- | :--- |
| **操作模式切换**（步行 / 开车 / 菜单） | 没有上下文概念，只能靠一堆 `if (bInVehicle)`、`if (bInMenu)` 到处挡分支 | 多套 `InputMappingContext` 动态叠栈，按优先级自动拦截覆盖 |
| **复合操作**（长按、双击、组合键 Ctrl+C） | 全部手写计时器与状态布尔，逻辑散落在角色代码里 | 内置 `Hold`、`Tap`、`Pulse`、`Chorded Action` 触发器，数据资产直接配 |
| **信号预处理**（摇杆死区、灵敏度、平滑） | 每个项目自己手写死区过滤和轴反转代码 | 内置 `DeadZone`、`Negate`、`Scalar`、`Smooth` 等可链式组合的修饰器 |
| **代码绑定安全性** | 按字符串绑定 `BindAction("Jump", ...)`，拼错字母编译不报错，运行时静默失效 | 绑定强类型资产指针 `UInputAction*`，编译期与引用关系清晰可查 |

一句话概括：**旧系统直接把“物理键”连到“C++ 函数”；Enhanced Input 在中间插入了可热插拔的映射层、数值加工层和触发状态机。**

---

## 2. 核心数据流与四大积木

从玩家按下键盘或推摇杆，到你的 C++ 回调函数被执行，整条管线分为六个阶段：

```text
硬件输入（键盘 / 鼠标 / 手柄 FKey）
        │
        ▼
InputMappingContext (IMC)   ← 按键映射到动作 + 多套上下文按优先级叠栈
        │
        ▼
Modifiers（修饰器管线）      ← 数值变换：死区、取反、轴交换(Swizzle)、缩放、平滑
        │
        ▼
Triggers（触发器状态机）     ← 条件判定：按下、松开、按住、长按(Hold)、连点、组合键
        │
        ▼
InputAction (IA)            ← 语义化的抽象动作资产（定义 ValueType：Bool/1D/2D/3D）
        │
        ▼
UEnhancedInputComponent     ← 通过 BindAction 将 IA + ETriggerEvent 路由到 C++ 回调
```

记住各核心类的职责边界，后面写代码绝不会乱：

1. **`UInputAction`（简称 IA）**：数据资产，只描述“**游戏里有什么动作**”以及“**这个动作产出什么类型的值**”（比如 `IA_Move` 产出 `FVector2D`，`IA_Jump` 产出 `bool`）。它完全不知道自己绑定了什么按键。
2. **`UInputMappingContext`（简称 IMC）**：数据资产，描述“**在某个场景下，哪些物理按键映射到哪些 IA**”，并负责给对应按键挂上专属的 `Modifiers` 和 `Triggers`。
3. **`UEnhancedInputLocalPlayerSubsystem`**：挂载在 `ULocalPlayer` 上的本地玩家子系统，负责在运行时动态**添加、移除和排序**各个 IMC。
4. **`UEnhancedInputComponent`**：`UInputComponent` 的子类，挂载在角色或控制器上，负责把某个 `IA` 的特定触发阶段（`ETriggerEvent`）绑定到 C++ 成员函数。

---

## 3. 上下文优先级栈：解决状态冲突的核心武器

实际游戏里，同一个按键在不同状态下含义完全不同。比如 `Space` 键在步行时是“跳跃”，上车后是“手刹”，打开暂停菜单后可能是“确认”。

`UEnhancedInputLocalPlayerSubsystem` 用一个**带优先级的上下文栈**解决这类冲突（**优先级数值越大，优先级越高**）：

```text
优先级从高到低评估：
┌────────────────────────────────────────────────────────┐
│ Priority = 2  │ IMC_UI      │ Esc→关闭菜单, W/S→切选项  │  ← 最高优先级，先拦截匹配键
├───────────────┼─────────────┼──────────────────────────┤
│ Priority = 1  │ IMC_Vehicle │ W/S→油门刹车, Space→手刹  │  ← 覆盖步行里的 W/S 与 Space
├───────────────┼─────────────┼──────────────────────────┤
│ Priority = 0  │ IMC_Default │ WASD→移动, Space→跳跃, M→地图 │ ← 底层常驻基础操作
└───────────────┴─────────────┴──────────────────────────┘
```

评估规则非常直观：

- 引擎从高优先级到低优先级遍历已激活的 IMC。
- 当高优先级 IMC 里的某个映射消耗了某个按键（例如 `IMC_Vehicle` 绑定了 `Space`，且 `UInputAction` 默认勾选了 **`Consume Input`**），低优先级 `IMC_Default` 中同样绑定了 `Space` 的跳跃动作就不会被触发。
- 如果极少数场景确实需要**同一个按键同时触发两套动作**，只需在对应 `UInputAction` 资产中取消勾选 `Consume Input`，事件就会继续向低优先级传递。
- 如果高优先级 IMC **没有**绑定 `M` 键，按键事件会自然穿透到低优先级的 `IMC_Default`，依然可以打开地图。
- 下车时只需一行 `RemoveMappingContext(IMC_Vehicle)`，不用改任何 `if/else`，步行操作立刻恢复。

### 为什么上下文装在 `ULocalPlayerSubsystem` 上？

注意管理 IMC 的类全名是 **`UEnhancedInputLocalPlayerSubsystem`**，它挂载在 **`ULocalPlayer`**（本地玩家）上，而不是 `AActor` 或 `UWorld` 上：

- **切换控制角色（Pawn）不丢输入系统**：玩家从步兵切到坦克、再切到无人机，本地玩家始终是同一个 `ULocalPlayer`，只需增删 IMC 即可切换键位。
- **天然支持本地分屏多人**：双人分屏时有两个 `ULocalPlayer`，玩家 1 打开背包叠加 `IMC_UI` 时，完全不会影响玩家 2 继续在画面另一半跑跳。
- **Dedicated Server（独立服务器）不存在 `ULocalPlayer`**：输入只在客户端/监听服务器本地玩家侧采集，因此在多人代码里访问它之前必须先确认 `PC->IsLocalController()`（7.3 节给出标准模板）。

> **注意**：IMC 覆盖是**按物理按键维度**生效的。如果你想在打开 UI 时彻底阻断游戏按键，除了叠加高优先级 IMC，还应配合 `APlayerController::SetInputMode` 切换输入模式（第 8 章详述）。

---

## 4. 新旧 C++ 绑定风格速览

直观感受一下两者在代码层面的区别（完整工程配置见 7.3 节）：

```cpp
// ❌ 旧输入系统（已废弃）：Action 与 Axis 分裂、字符串硬编码、回调签名不统一
void AOldCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);
    PlayerInputComponent->BindAction("Jump", IE_Pressed, this, &ACharacter::Jump);
    PlayerInputComponent->BindAxis("MoveForward", this, &AOldCharacter::MoveForward);
}

// ✅ Enhanced Input：统一 BindAction、资产指针强类型、统一 FInputActionValue 参数
void ANewCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    if (UEnhancedInputComponent* EnhancedInput = Cast<UEnhancedInputComponent>(PlayerInputComponent))
    {
        EnhancedInput->BindAction(IA_Move, ETriggerEvent::Triggered, this, &ANewCharacter::OnMove);
        EnhancedInput->BindAction(IA_Jump, ETriggerEvent::Started, this, &ACharacter::Jump);
        EnhancedInput->BindAction(IA_Jump, ETriggerEvent::Completed, this, &ACharacter::StopJumping);
    }
}
```

---

## 5. 项目配置确认（避免“绑了但完全没反应”）

UE 5.4/5.5 新建的官方模板项目默认已经配置好 Enhanced Input；但如果你是从空白项目起步，或者从旧版本升级，动工前必须核对以下两处：

1. **确认插件已开启**：
   菜单栏 `Edit → Plugins`，搜索 `Enhanced Input`，确认其处于勾选启用状态（UE 5.1+ 默认开启）。
2. **确认默认输入类已切换**：
   菜单栏 `Edit → Project Settings → Engine → Input`，展开 `Default Classes`：
   - `Default Player Input Class` 必须为 **`EnhancedPlayerInput`**
   - `Default Input Component Class` 必须为 **`EnhancedInputComponent`**

> **高频坑**：如果忘记把 `Default Input Component Class` 改为 `EnhancedInputComponent`，运行到 `Cast<UEnhancedInputComponent>(PlayerInputComponent)` 时会直接返回 `nullptr`（若用了 `CastChecked` 则当场崩溃）。

### 初次接入“按键毫无反应”快速排查表

很多新手写完代码一进游戏按遍键盘没反应，95% 落在下面四个原因里：

| 现象 | 最常见原因 | 排查方向 |
| :--- | :--- | :--- |
| `Cast<UEnhancedInputComponent>` 返回 `nullptr` | 项目默认输入组件仍是旧版 `UInputComponent` | 检查 `Project Settings → Input → Default Classes` |
| 组件转型成功，但按任何键都不进回调 | 忘记调用 `Subsystem->AddMappingContext(...)`，或 `IMC` 指针在蓝图里留空 | PIE 中按 `` ` `` 输入 `showdebug enhancedinput`，查看顶部有没有列出你的 IMC |
| IMC 已激活，单个动作不触发 | 对应的 `IA_` 资产指针在蓝图 Details 面板中未赋值，或该键被更高优先级 IMC 拦截 | 核对蓝图 `Input` 分类槽位，检查是否有更高优先级的 IMC 绑定了同一键 |
| 单机正常，一开多人（Listen / Dedicated Server）客户端不动或崩溃 | 在 `BeginPlay()` 过早取 `Controller`（尚未同步），或没判 `IsLocalController()` | 改在 `NotifyControllerChanged()` 中校验 `IsLocalController()` 后再注册 IMC（见 7.3 节） |

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] `UInputAction` 和 `UInputMappingContext` 的职责边界是什么？为什么不把按键直接写在 `UInputAction` 里？
- [ ] 从物理按键按下到 C++ 回调执行，数据依次经过哪几个环节？`Modifiers` 和 `Triggers` 谁先执行？
- [ ] 当同时激活 `IMC_Default (Priority = 0)` 和 `IMC_Vehicle (Priority = 1)` 时，两个上下文都绑定了 `Space` 键，最终谁会响应？只在 `IMC_Default` 中绑定的 `M` 键还能触发吗？
- [ ] 如果 `Cast<UEnhancedInputComponent>(PlayerInputComponent)` 返回了 `nullptr`，最可能漏掉了哪项项目设置？
