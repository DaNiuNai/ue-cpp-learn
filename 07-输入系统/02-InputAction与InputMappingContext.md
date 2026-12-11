# 7.2 InputAction 与 InputMappingContext

Enhanced Input 把输入配置拆成了两个独立的数据资产：**`UInputAction`（动作定义）**和 **`UInputMappingContext`（按键映射）**。很多新手在编辑器里配 WASD 时不是左右反了，就是按住跳跃键角色每帧狂跳，根源都在对 `Modifiers` 执行顺序和 `ETriggerEvent` 阶段理解模糊。

这一节把两个资产的核心配置、修饰器管线和触发事件状态机一次讲透。

---

## 1. InputAction 与四种 ValueType

在底部 **Content Drawer（内容浏览器）** 空白处右键 → **`Input → Input Action`** 创建资产，工程惯例以 **`IA_`** 开头（如 `IA_Move`、`IA_Jump`）。

`UInputAction` 最核心的属性是 **`Value Type`**，它决定了 C++ 回调里能从 `FInputActionValue` 取出的数值维度：

| Value Type | C++ 提取方式 | 典型用途 |
| :--- | :--- | :--- |
| **`Digital (bool)`** | `Value.Get<bool>()` | 开关型动作：跳跃、交互、开火、冲刺 |
| **`Axis1D (float)`** | `Value.Get<float>()` | 单轴连续值：油门、刹车、滚轮缩放、扳机键 |
| **`Axis2D (Vector2D)`** | `Value.Get<FVector2D>()` | 双轴平面输入：WASD / 左摇杆移动、鼠标 / 右摇杆视角 |
| **`Axis3D (Vector)`** | `Value.Get<FVector>()` | 三轴空间输入：飞行器/太空船六自由度移动、VR 空间位移 |

在 `UInputAction` 资产底部还能配置全局的 `Triggers` 和 `Modifiers`，但并不是所有加工都该放这里——看清层级划分：

- **按键相关的加工**（比如把 W 键映射到 Y 轴、把 A 键取反、给鼠标单独反转 Y 轴）：放在 **`IMC` 对应按键的 Mapping 条目**上。
- **动作本身的通用加工**（比如手柄与键盘共用的移动死区、全局灵敏度、统一的长按时间）：放在 **`UInputAction`** 上。

> 额外提示：如果某个动作在游戏暂停时依然需要响应（例如按 `Esc` 关闭暂停菜单），必须在对应的 `UInputAction` 资产中勾选 **`Trigger When Paused`**。

`UInputAction` 上几个在实战里高频用到的核心开关：

| 资产属性 | 默认值 | 实战作用 |
| :--- | :---: | :--- |
| **`Value Type`** | `Digital (bool)` | 决定 `FInputActionValue` 的数据维度（Bool / 1D / 2D / 3D） |
| **`Consume Input`** | `true` | 消费按键事件，阻止低优先级 IMC 中同按键的映射继续触发 |
| **`Trigger When Paused`** | `false` | 游戏调用 `SetGamePaused(true)` 后是否依然接收此输入（暂停键必勾！） |
| **`Accumulation Behavior`** | `Take Highest Absolute Value` | 同一个动作同时有多个按键触发时（如同时按 A 和 D，或键盘与手柄），如何合并最终值（双键抵消建议检查或使用 `Cumulative`） |

---

## 2. Modifiers 实战与执行顺序坑

在 **Content Drawer** 空白处右键 → **`Input → Input Mapping Context`** 创建映射上下文，惯例以 **`IMC_`** 开头（如 `IMC_Default`、`IMC_Vehicle`）。

### 编辑器实操：在 `IMC` 面板里配出 WASD

双击打开刚建好的 `IMC_Default`，按以下 3 步完成按键绑定与修饰器挂载：

1. 点击 **`Mappings`** 右侧的 **`+`** 号新增一条映射，在下拉框里选中 **`IA_Move`**。
2. 展开 `IA_Move` 下方的键位列表，连续点右侧 **`+`** 号添加 4 个键位槽并设为 **`D` / `A` / `W` / `S`**（偷懒技巧：点键位下拉框左侧的**小键盘图标**，直接在真实键盘上按一下对应按键即可自动录入，不用手动翻列表）。
3. 分别展开 `A`、`W`、`S` 单个按键下方的 **`Modifiers`**，点 **`+`** 号按顺序添加 **`Swizzle Input Axis Values`** 与 **`Negate`**（具体顺序见下表）。

### 为什么键盘 WASD 必须用 Modifiers？

在 Enhanced Input 里，**没有旧输入系统那样的 `Scale = -1.0` 字段**。任何一个普通键盘按键被按下时，产生的原始输入值都是 **X 轴上的标量 `1.0`**，即内部三维向量 `(X=1.0, Y=0.0, Z=0.0)`。

如果我们规定 `IA_Move`（`Axis2D`）的约定为 **`X = 左右（右正左负）`、`Y = 前后（前正后负）`**，那么把 W/S/A/D 四个标量按键合成同一个 2D 向量的标准配法如下：

| 按键 | 目标向量 `(X, Y)` | 所需 Modifiers（按顺序） | 变换过程 |
| :--- | :--- | :--- | :--- |
| **D（右）** | `(+1, 0)` | 无 | `(1, 0) → (+1, 0)` |
| **A（左）** | `(-1, 0)` | `Negate` | `(1, 0) → (-1, 0)` |
| **W（前）** | `(0, +1)` | `Swizzle Input Axis Values`（默认 `YXZ`） | `(1, 0) → (0, +1)` |
| **S（后）** | `(0, -1)` | `Swizzle Input Axis Values`（`YXZ`）→ `Negate` | `(1, 0) → (0, +1) → (0, -1)` |
| **Gamepad Left Thumbstick 2D** | `(X, Y)` | 无（摇杆原生提供 2D 值） | 直接透传 |

### 必须注意的两个执行顺序坑

1. **同一按键的 `Modifiers` 数组是从上到下（索引 `0 → 1 → 2`）严格串行执行的**：
   `Negate` 默认同时勾选了 `X / Y / Z` 三轴，所以 S 键全轴取反时颠倒顺序看不出问题；但一旦你把 `Negate` 改成**只勾选 `Y` 轴**：
   - ✅ **先 `Swizzle (YXZ)` 再 `Negate (仅 Y)`**：`(1, 0) → (0, 1) → (0, -1)`，正确向后走。
   - ❌ **先 `Negate (仅 Y)` 再 `Swizzle (YXZ)`**：原始输入是 `(1, 0)`，对 `0` 取反还是 `0`，Swizzle 后变成 `(0, +1)`，结果按 **S 键反而往前跑**！

2. **跨层级顺序：先跑 IMC 单键 Modifiers，再跑 InputAction 全局 Modifiers**：
   ```text
   单个按键原始值 → [IMC 该按键的 Modifiers] → 多按键累加合并 → [IA 全局 Modifiers] → 进入 Triggers
   ```
   正因为如此，如果你把 `DeadZone`（设为 `Radial` 圆形死区）挂在 `IA_Move` 全局，它会作用在合成后的 2D 向量长度上；而如果你把 `Negate (仅 Y)` 挂在 `IMC_Default` 的 `Mouse XY 2D Axis` 上，它就只翻转鼠标 Y 轴，不会误伤同一动作下绑定的手柄右摇杆。

### 常用内置 Modifiers 速查

| Modifier | 作用 | 常用场景与关键配置 |
| :--- | :--- | :--- |
| **`Swizzle Input Axis Values`** | 按 `Order` 重排轴顺序（默认 `YXZ`，交换 X 和 Y） | 把 1D 键盘按键（W/S）转到 2D 的 Y 轴 |
| **`Negate`** | 按 `bX / bY / bZ` 对指定轴取反 | A/S 反方向移动、翻转鼠标 Y 轴视角 |
| **`Dead Zone`** | 过滤低于 `LowerThreshold` 的微小输入，高于 `UpperThreshold` 钳制到 1 | 手柄摇杆防漂移，推荐 `Type = Radial`（圆形死区），`LowerThreshold = 0.15 ~ 0.2` |
| **`Scalar`** | 将各轴乘以 `Scalar (X, Y, Z)` 向量 | 调整鼠标灵敏度、区分步行与瞄准倍率 |
| **`Smooth`** | 对连续帧的输入做平滑滤波 | 缓和手柄摇杆或键盘突变的视角/转向输入 |

### 同一动作兼顾键鼠与手柄的 Modifier 放置原则

真实游戏往往要同时支持键鼠和手柄，千万不要把**单设备特有的 Modifier** 错挂到 `UInputAction` 全局上：

- **以 `IA_Look`（视角）为例**：
  - ✅ 在 `IMC_Default` 的 `Mouse XY 2D-Axis` 条目下挂 `Negate (仅 Y)`（翻转鼠标上下方向）和适合鼠标的 `Scalar`。
  - ✅ 在 `IMC_Default` 的 `Gamepad Right Thumbstick 2D-Axis` 条目下挂 `Dead Zone (Radial, LowerThreshold = 0.15)` 和适合摇杆转速的 `Scalar`（还可配合 `Delta Time` 乘以帧间隔，避免高帧率下摇杆转得更快）。
  - ❌ 如果把 `Negate (仅 Y)` 错挂到 `IA_Look` 全局资产上，鼠标上下对了，结果手柄右摇杆上下全反了；如果把 `Dead Zone (0.2)` 错挂到 `IA_Look` 全局，微动鼠标瞄准时准星会一顿一顿吞掉微小位移。

---

## 3. Triggers（触发器）实战

`Modifiers` 负责加工**值**，`Triggers` 负责判定**何时触发**。同样地，如果 IMC 某条映射配置了 `Triggers`，会覆盖 `UInputAction` 上的默认配置。

| Trigger | 触发行为 | 典型用途 |
| :--- | :--- | :--- |
| **`Down`** | 按住期间**每一帧**都产出 `Triggered`（**注意：未添加任何 Trigger 时，引擎默认就是隐式 `Down`**） | 移动、持续开火、加速 |
| **`Pressed`** | 按下超过阈值那一帧产出**一次** `Triggered` | 单次跳跃、轻攻击、打开菜单 |
| **`Released`** | 按下期间保持 `Ongoing`，松手那一帧产出一次 `Triggered` | 蓄力释放、弓箭离弦 |
| **`Hold`** | 按住期间每帧发 `Ongoing`，持续达到 `HoldTimeThreshold`（如 0.5s）后发 `Triggered`；提前松手发 `Canceled` | 长按拾取、长按处决（勾选 `bIsOneShot` 可限制只触发一次） |
| **`Tap`** | 按下进入 `Ongoing`，在 `TapReleaseTimeThreshold` 内松手则发 `Triggered`，超时发 `Canceled` | 区分短按与长按 |
| **`Chorded Action`** | 必须同时按住指定的另一个 `UInputAction`（Chord Action），当前键才触发 | 组合键（如 `Ctrl + C`、`LB + A`） |
| **`Pulse`** | 按住后按 `Interval` 秒周期性发 `Triggered`（可配 `bTriggerOnStart`、`TriggerLimit`） | 按住定时连发、菜单长按滚动 |

### 组合键（`Chorded Action`）与同键区分“短按/长按”

**场景 1：实现 `Left Ctrl + C` 组合键**（无需手写 `bIsCtrlDown` 状态布尔）
1. 新建 `IA_ChordCtrl`（`Digital (bool)`），在 `IMC` 中映射到 `Left Control`。
2. 新建 `IA_Copy`（`Digital (bool)`），在 `IMC` 中映射到 `C` 键，并在 `C` 键的 `Triggers` 中添加 **`Chorded Action`**，把 `Chord Action` 指向 `IA_ChordCtrl`（再配一个 `Pressed` 避免按住每帧重复触发）。
3. C++ 只需绑定 `IA_Copy` 的 `ETriggerEvent::Triggered`，只有按住 `Ctrl` 再按 `C` 时才会回调。

**场景 2：同一个 `R` 键，短按换弹、长按 0.5 秒检查弹匣**
新手最常犯的错误，是给“换弹”配 `Pressed`（或直接绑 `Started`）、给“检查弹匣”配 `Hold (0.5s)`——结果每次想长按时，刚按下去第 1 帧就立刻触发了换弹！

- ❌ **错误配法**：`IA_Reload` 用 `Pressed` + `IA_InspectAmmo` 用 `Hold(0.5s)` → 按下瞬间必定先误触发换弹。
- ✅ **正确配法**：
  - `IA_Reload` 配 **`Tap`**（`TapReleaseTimeThreshold = 0.25s`），C++ 绑 `Triggered`：只有快速按下并在 0.25 秒内松手才换弹。
  - `IA_InspectAmmo` 配 **`Hold`**（`HoldTimeThreshold = 0.5s`，勾选 `bIsOneShot`），C++ 绑 `Triggered`：按住超过 0.5 秒只触发检查弹匣，且 `IA_Reload` 因超时会自动走 `Canceled` 绝不误触。
  - （UE 5.4/5.5 还内置了 `Combo` Trigger，可直接在资产里串联多步按键序列，如搓招 `下 → 前 → 拳`。）

---

## 4. `ETriggerEvent` 五大阶段与高频大坑

在 C++ 里调用 `BindAction(Action, ETriggerEvent::xxx, ...)` 时，你需要明确订阅哪个生命周期事件。五个核心阶段的区别如下：

| 事件 | 触发时机 | 典型用途 |
| :--- | :--- | :--- |
| **`Started`** | 输入从无到有、开始进入触发评估的**第一帧（仅一次）** | 单次按下响应（跳跃起跳、切换蹲伏、开始蓄力 UI） |
| **`Ongoing`** | 触发器正在累积条件、**尚未满足**时每帧触发 | `Hold` 长按进度条填充、`Tap` 等待松手期间 |
| **`Triggered`** | 触发条件**已满足**时触发（是否每帧重复取决于 Trigger 类型！） | 持续移动/视角；或配合 `Hold`/`Pressed`/`Tap` 执行最终动作 |
| **`Canceled`** | 条件未达成时中途打断（如 `Hold` 未按满就松手、或按住期间 IMC 被移除） | 重置蓄力条、防止切菜单导致“卡冲刺” |
| **`Completed`** | 本次触发流程正常结束（通常为松开按键，或单次触发收尾） | `StopJumping()`、松开 Shift 结束冲刺 |

对比两种最常见的时间轴，一眼看清区别：

```text
场景 A：无 Trigger（默认隐式 Down），玩家按住按键 4 帧后松开
帧序列:    [按下]   [按住]   [按住]   [按住]   [松开]
Started:     ●
Triggered:   ●        ●        ●        ●      ← 按住期间每一帧都在发！
Completed:                                       ●

场景 B：配置 Hold Trigger（阈值 0.5s）
情况1（按满0.5s）：[按下] ── 0.1s..0.4s ── [满0.5s] ── [松开]
                   Started   Ongoing(每帧)   Triggered    Completed
情况2（0.2s松手）：[按下] ── 0.1s ── [松开]
                   Started   Ongoing  Canceled          ← 不会触发 Triggered！
```

### 新手必踩大坑：把单次动作错绑到 `Triggered`

很多人建完 `IA_Jump` 或 `IA_Attack`，没在资产里加 `Pressed` Trigger，然后在 C++ 里顺手写成：

```cpp
// ❌ 危险：IA_Attack 没有配 Pressed Trigger（默认隐式 Down）
// 玩家按住鼠标左键不放，OnAttack 会每一帧都执行一次（60 FPS 就是每秒砍 60 刀！）
EnhancedInput->BindAction(IA_Attack, ETriggerEvent::Triggered, this, &AMyCharacter::OnAttack);

// ✅ 方案一（最直观）：单次按下直接绑 Started，不管 IA 有没有配 Trigger 都只触发一次
EnhancedInput->BindAction(IA_Attack, ETriggerEvent::Started, this, &AMyCharacter::OnAttack);

// ✅ 方案二（配合高级 Trigger）：IA_HeavyAttack 配了 Hold(0.5s) + bIsOneShot=true
// 此时必须绑 Triggered（如果绑 Started，刚按下去 0 秒就触发了，根本不会等 0.5 秒！）
EnhancedInput->BindAction(IA_HeavyAttack, ETriggerEvent::Triggered, this, &AMyCharacter::OnHeavyAttack);
```

记住这条铁律：**普通瞬发按键（跳、砍、交互）直接绑 `Started`；持续输入（移动、视角）绑 `Triggered`；带判定条件的 Trigger（`Hold` / `Tap` / `Chorded Action`）绑 `Triggered`（蓄力进度绑 `Ongoing`，中断清理绑 `Canceled`）。**

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] 把 WASD 四个 1D 键盘按键映射到一个 `Axis2D` 的 `IA_Move` 时，为什么 W 需要 `Swizzle Input Axis Values (YXZ)`，而 S 需要 `Swizzle` + `Negate`？如果 `Negate` 只勾选了 `Y` 且排在 `Swizzle` 之前会发生什么？
- [ ] 在没有任何 Trigger 配置的默认状态下，按住按键 1 秒钟，`ETriggerEvent::Started` 和 `ETriggerEvent::Triggered` 分别会触发多少次？
- [ ] 给一个动作配置了 `Hold (0.5s)` 触发器，如果玩家只按住 0.2 秒就松开，会依次触发哪几个 `ETriggerEvent`？如果 C++ 错误地绑定了 `Started` 会出现什么现象？
- [ ] 如何不写一行计时器或状态布尔代码，在 Enhanced Input 中配置出 `Ctrl + C` 组合键？
