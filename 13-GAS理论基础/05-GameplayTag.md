# 13.5 GameplayTag

在传统游戏代码里，描述角色状态通常会往 `ACharacter` 里塞一堆布尔值：`bIsStunned`、`bIsFrozen`、`bIsSilenced`、`bIsKnockedDown`、`bIsDead`、`bIsCasting`。每加一个新状态，所有技能的准入条件、净化技能、UI 显示逻辑全得翻出来加一遍 `|| bIsNewState`。

**`FGameplayTag`（玩法标签）用一棵全局点分命名树彻底消灭了布尔值地狱**——它不仅用于 GAS，在 UE5 的 AI、动画、任务、道具系统里也是通用基础设施。

---

## 1. 层级树结构为什么完胜一堆 `bool`？

GameplayTag 本质上是一个带层级语义的轻量级 `FName` 封装，用点号 `.` 分隔父子节点：

```text
State
├── State.Dead
├── State.Buff
│   ├── State.Buff.Haste
│   └── State.Buff.Shield
└── State.Debuff
    ├── State.Debuff.Stun
    ├── State.Debuff.Silence
    └── State.Debuff.Burn
```

层级树带来的最大威力是**按父节点批量匹配**：

- 写一个“净化技能”驱散所有负面状态：不需要枚举 `Stun / Silence / Burn / Slow / Poison`，只要匹配父标签 **`State.Debuff`** 即可。半年后策划新增了 `State.Debuff.Fear`，净化技能**一行代码不用改**，自动生效！
- 写一个“禁止施法”规则：沉默屏蔽 `Ability.Spell`，眩晕屏蔽整个 `Ability`，逻辑天然分层且零耦合。

---

## 2. 商业项目的标签命名空间规范

项目一进入中后期，标签数量很容易膨胀到几百上千个。**最忌讳把所有标签扁平乱塞**，建议建库第一天就定好 8 个顶层命名空间：

| 顶层前缀 | 职责 | 推荐示例 |
| :--- | :--- | :--- |
| **`Ability.*`** | 标识技能类型与归属，用于互斥与打断 | `Ability.Attack.Fireball`、`Ability.Movement.Dash` |
| **`InputTag.*`** | 将 Enhanced Input 按键绑定到技能槽位 | `InputTag.Ability.Fireball`、`InputTag.Ability.Slot1` |
| **`Cooldown.*`** | 冷却 GE 的 `Target Tags`，驱动冷却拦截与 UI | `Cooldown.Ability.Fireball` |
| **`State.*`** | 角色当前持续状态（Buff/Debuff/死亡/霸体） | `State.Dead`、`State.Debuff.Stun`、`State.Buff.Shield` |
| **`Effect.*`** | 标识 GE 本身的性质（用于驱散、免疫匹配） | `Effect.Damage.Fire`、`Effect.Debuff.Control` |
| **`Data.*`** | `SetByCaller` 动态传参的键名 | `Data.Damage`、`Data.HealAmount` |
| **`Event.*`** | 动画通知或业务向 `WaitGameplayEvent` 发送的事件 | `Event.Montage.FireballRelease`、`Event.HitReact` |
| **`GameplayCue.*`** | **引擎强制前缀**，触发粒子/音效/震屏表现 | `GameplayCue.Impact.Fire`、`GameplayCue.Status.Stun` |

---

## 3. 定义标签的两种方式（UE5 推荐 Native Gameplay Tags）

过去新手习惯在编辑器 **Project Settings → Project → GameplayTags** 里手动逐条敲字符串，再在 C++ 里用 `FGameplayTag::RequestGameplayTag(FName("State.Debuff.Stun"))` 查找。这种写法有两个痛点：字符串拼错只能等到运行时报错；换新工程还得手动重新导入配置表。

**UE5 现代工程的标准做法是“C++ 原生标签 + 策划配置表并行”**：

- **C++ 代码会直接引用的核心标签**：用 **Native Gameplay Tags** 宏在 C++ 里声明与定义——编译期防拼写错误、启动时**自动注册进编辑器下拉列表**、无需去 Project Settings 手工录入。
- **纯策划配置扩展的标签**（比如 50 种不同的怪物种类或道具子标签）：通过编辑器 `Project Settings → GameplayTags` 或 `GameplayTagTableList`（DataTable）维护。

### UE5 原生标签标准写法（`NativeGameplayTags.h`）

```cpp
// MyGameplayTags.h
#pragma once

#include "NativeGameplayTags.h"

// 声明跨文件可用的全局标签（注意末尾分号）
// 命名规范：TAG_ 前缀 + 下划线分隔层级，与实际点分名一一对应
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_State_Dead);
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_State_Debuff);
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_State_Debuff_Stun);
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_Ability_Attack_Fireball);
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_Cooldown_Ability_Fireball);
```

```cpp
// MyGameplayTags.cpp
#include "MyGameplayTags.h"

// 注意：第二个参数是普通窄字符串字面量 "..."，不要包 TEXT()
UE_DEFINE_GAMEPLAY_TAG(TAG_State_Dead, "State.Dead");
UE_DEFINE_GAMEPLAY_TAG(TAG_State_Debuff, "State.Debuff");
UE_DEFINE_GAMEPLAY_TAG_COMMENT(TAG_State_Debuff_Stun, "State.Debuff.Stun", "眩晕：禁止移动与主动技能");
UE_DEFINE_GAMEPLAY_TAG(TAG_Ability_Attack_Fireball, "Ability.Attack.Fireball");
UE_DEFINE_GAMEPLAY_TAG(TAG_Cooldown_Ability_Fireball, "Cooldown.Ability.Fireball");
```

编译重启编辑器后，在任何蓝图或 GE 面板的标签选择器里，这几个标签都会自动出现（且带有只读锁标记，防止被误删）。在 C++ 里可以直接当作 `FGameplayTag` 使用：

```cpp
// ✅ 编译期检查，零拼写风险，零运行时查表开销
const bool bIsStunned = ASC->HasMatchingGameplayTag(TAG_State_Debuff_Stun);

// ❌ 旧式字符串查表：拼错一个字母（如 "State.Debuf.Stun"）编译全绿，运行时永远返回 false！
const FGameplayTag BadTag = FGameplayTag::RequestGameplayTag(FName("State.Debuf.Stun"));
```

---

## 4. `FGameplayTagContainer` 核心 API：`HasTag` vs `HasTagExact`

多个标签存放在 `FGameplayTagContainer` 中。查询容器时，**最容易踩坑的是混淆“层级匹配”和“精确匹配”**。

假设角色身上当前容器 `OwnedTags` 里只包含一个标签：`State.Debuff.Stun`。看下面各查询结果的区别：

| 调用方式 | 匹配语义 | `OwnedTags` 仅含 `State.Debuff.Stun` 时的结果 |
| :--- | :--- | :--- |
| `OwnedTags.HasTag(TAG_State_Debuff)` | **层级匹配**（含自身或任意子标签即为 `true`） | **`true`**（因为 `Stun` 是 `Debuff` 的子节点） |
| `OwnedTags.HasTagExact(TAG_State_Debuff)` | **精确匹配**（必须完全同名才为 `true`） | **`false`**（容器里并没有裸标签 `State.Debuff`） |
| `OwnedTags.HasTagExact(TAG_State_Debuff_Stun)` | 精确匹配 | **`true`** |
| `OwnedTags.HasAny(CheckContainer)` | 只要命中 `CheckContainer` 中**任意一个**（层级匹配） | 存在匹配项即 `true` |
| `OwnedTags.HasAll(CheckContainer)` | 必须**同时满足** `CheckContainer` 中的全部标签（层级匹配） | 全部命中才 `true` |

> 对应地，还有 `HasAnyExact(...)` 和 `HasAllExact(...)` 用于批量精确匹配。
> **空容器陷阱**：`OwnedTags.HasAll(EmptyContainer)` 会返回 **`true`**（空条件默认全部满足），而 `OwnedTags.HasAny(EmptyContainer)` 返回 **`false`**！写通用配置判断前务必先检查 `!CheckContainer.IsEmpty()`。

### 容器的增删与筛选速查

```cpp
FGameplayTagContainer ActiveTags;
ActiveTags.AddTag(TAG_State_Debuff_Stun);
ActiveTags.AddTag(TAG_Ability_Attack_Fireball);

// 筛选出所有属于 State.Debuff 层级的标签（结果只包含 State.Debuff.Stun）
const FGameplayTagContainer DebuffFilter(TAG_State_Debuff);
const FGameplayTagContainer OnlyDebuffs = ActiveTags.Filter(DebuffFilter);

// 精确筛选：FilterExact 只保留完全同名标签，不会匹配子节点
const FGameplayTagContainer ExactResult = ActiveTags.FilterExact(DebuffFilter); // 结果为空

// 批量合并与移除
ActiveTags.AppendTags(OtherTags);
ActiveTags.RemoveTags(OnlyDebuffs);
```

### 复杂布尔逻辑：`FGameplayTagQuery`

当你需要表达“(有 A 且有 B) 或 (没有 C)”这类复合条件（类似编辑器里常见的“包含全部 / 包含任意 / 均不包含”组合），使用 `FGameplayTagQuery`：

```cpp
// 例：判定“角色处于存活状态，且身上带有任意 Debuff”
FGameplayTagQuery Query = FGameplayTagQuery::BuildQuery(
    FGameplayTagQueryExpression()
        .AllExprMatch()
        .AddExpr(FGameplayTagQueryExpression().NoTagsMatch().AddTag(TAG_State_Dead))
        .AddExpr(FGameplayTagQueryExpression().AnyTagsMatch().AddTag(TAG_State_Debuff))
);

const bool bCanCleanse = OwnedTags.MatchesQuery(Query);
```

日常开发里，`FGameplayTagQuery` 经常直接作为 `UPROPERTY(EditDefaultsOnly)` 暴露给策划，在编辑器弹窗里可视化勾选逻辑组合，C++ 只需一行 `OwnedTags.MatchesQuery(ConditionQuery)`。

---

## 5. ASC 上的标签引用计数与 Loose Tag 陷阱

### 机制一：引用计数（Tag Count）防互相覆盖

设想一个经典问题：敌人 A 对你放了 3 秒眩晕，1 秒后敌人 B 又对你放了 3 秒眩晕。第 3 秒时敌人 A 的眩晕到期了——你应该立刻解除眩晕吗？**当然不该！敌人 B 的眩晕还有 1 秒。**

如果是手写 `bool bIsStunned`，A 到期执行 `bIsStunned = false;` 直接就把 B 的控制给冲掉了。

ASC 内部用 **`Tag → int32 Count` 计数表**管理所有标签：
- 敌人 A 施加眩晕 GE：`State.Debuff.Stun` 计数 `0 → 1`（触发“标签新增”事件）；
- 敌人 B 施加眩晕 GE：`State.Debuff.Stun` 计数 `1 → 2`；
- 敌人 A 眩晕到期：计数 `2 → 1`（依然 > 0，保持眩晕）；
- 敌人 B 眩晕到期：计数 `1 → 0`（真正移除，触发“标签移除”事件）。

你可以用 `ASC->RegisterGameplayTagEvent(TAG_State_Debuff_Stun, EGameplayTagEventType::NewOrRemoved)` 订阅“计数在 0 与非 0 之间切换”的事件（比如显示/隐藏眩晕 UI 图标），或者用 `AnyCountChange` 监听每次层数变化。

### 机制二：⚠️ Loose Tag 默认不会跨网络同步！

除了通过 GE 的 `Target Tags` 组件给 ASC 挂标签，ASC 还提供了直接改标签的快捷函数 `AddLooseGameplayTag` / `RemoveLooseGameplayTag`。**这是多人游戏里极高频的翻车点：**

```cpp
// ❌ 常见翻车：服务器直接调 AddLooseGameplayTag 想让客户端也知道角色晕了
if (HasAuthority())
{
    TargetASC->AddLooseGameplayTag(TAG_State_Debuff_Stun);
    // 结果：仅服务器本机计数 +1！普通 Loose Tag 完全不跨网复制，客户端一无所知！
}

// ✅ 正确做法 1（推荐）：通过 Duration / Infinite GE 的 Target Tags 组件赋予标签
// GE 自动负责网络复制、预测、持续时间到期移除以及引用计数管理
SourceASC->ApplyGameplayEffectSpecToTarget(*StunSpec.Data.Get(), TargetASC);

// ✅ 正确做法 2（特殊非 GE 状态）：如果确实不需要 GE，UE 5.3+ 可显式使用带复制的版本
if (HasAuthority())
{
    TargetASC->AddReplicatedLooseGameplayTag(TAG_State_Dead);
}
```

> **使用准则**：
> - 涉及技能、Buff/Debuff、冷却的状态标签：**一律走 GE 的 `Target Tags` 组件**。
> - `AddLooseGameplayTag`：只适合纯本机本地状态（比如客户端临时本地 UI 标记），或者双端都在同一确定性回调里对称增删的场景。
> - `AddReplicatedLooseGameplayTag`：仅用于与 GE 无关、由服务器权威切换的长期标志（例如剧情阶段标志），且必须严格成对调用 `RemoveReplicatedLooseGameplayTag`。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] 为什么 UE5 推荐用 `UE_DECLARE_GAMEPLAY_TAG_EXTERN` / `UE_DEFINE_GAMEPLAY_TAG` 定义核心标签，而不是到处写 `FGameplayTag::RequestGameplayTag(FName("..."))`？
- [ ] 当容器里只包含 `State.Debuff.Stun` 时，`HasTag(TAG_State_Debuff)` 和 `HasTagExact(TAG_State_Debuff)` 分别返回什么？空容器调用 `HasAll` 和 `HasAny` 的返回值有何区别？
- [ ] 两个敌人先后对同一个玩家施加眩晕，先施加的眩晕结束时为什么不会错误解除后施加的眩晕？ASC 底层靠什么机制保证这一点？
- [ ] 在服务器上调用 `ASC->AddLooseGameplayTag(TAG_State_Debuff_Stun)` 后，客户端为什么检测不到这个标签？正确应该怎么做？
