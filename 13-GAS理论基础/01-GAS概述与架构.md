# 13.1 GAS 概述与架构

写过单机小游戏原型的人，通常觉得技能系统很简单：角色类里加个 `float Health`、`float Mana`、`bool bIsStunned`，再放一个 `FTimerHandle` 算冷却，按键触发 `CastFireball()` 扣蓝放火球，几十行代码搞定。

等到游戏做到第 20 个技能、第 15 个 Buff，再叠上多人联机，这套手写代码就会迅速烂成一团无法维护的浆糊。**GAS（Gameplay Ability System）就是 Epic 在《Paragon》《Fortnite》等大型项目里踩完所有坑之后，沉淀出来的一套工业级技能、属性与状态框架。**

这一节只讲清楚三件事：手工写技能为什么后期必崩、GAS 五大核心组件怎么配合、以及如何在 UE 5.4/5.5+ 项目中正确启用 GAS。

---

## 1. 手写技能系统为什么会失控？

把需求稍微拉近真实项目，就能立刻感受到传统写法的问题：

> 策划提了四个常规需求：
> 1. 角色被“眩晕”时不能放火球，且正在引导的大招要立刻被打断；
> 2. 装备一把“法杖”增加 20% 攻击力，同时吃到“虚弱”光环降低 30% 攻击力，Buff 消失后必须准确还原原始攻击力；
> 3. “寒冰护盾”持续 8 秒，重复施加时刷新时间但不叠加数值；“流血”可以叠加最多 5 层，每秒扣血一次；
> 4. 客户端按下技能键必须立刻播动作（不能等服务器 150ms 回包才反应），如果服务器判定蓝量不够或已被控，客户端要自动回滚。

如果全靠在 `ACharacter` 里手写 `if / else` 和成员字段：

- **布尔值地狱**：`bIsStunned`、`bIsSilenced`、`bIsCasting`、`bIsInvincible` 互相交叉检查，每加一个新状态就要改遍全项目所有技能的入口判断。
- **数值污染**：加减乘除 Buff 叠在一起，直接改 `AttackPower *= 1.2f`，等两个 Buff 以不同顺序结束时，浮点误差加逻辑遗漏，角色面板彻底算歪。
- **网络预测灾难**：自己维护客户端预测、服务器权威裁决、预测失败回滚、表现特效同步，工作量远超游戏玩法本身。

对比两种思路处理同一个“施放火球”逻辑的耦合度差异：

```cpp
// ❌ 传统手写模式：角色类成了大杂烩，每加一个新状态或新 Buff 都要回来改这里
void AOldHero::TryCastFireball()
{
    if (bIsDead || bIsStunned || bIsSilenced || bIsCasting || bFireballInCooldown || Mana < 20.0f)
    {
        return; // 每新增一个“冰冻/变羊/缴械”，全项目 30 个技能函数都要翻出来补条件
    }
    Mana -= 20.0f;
    bFireballInCooldown = true;
    // 还要手写 Timer 恢复冷却、手写 Server RPC 同步校验、手写 Multicast 广播特效、手写预测回滚……
}
```

而在 GAS 里，这些检查全部退化为声明式配置：
- 技能只声明 `ActivationBlockedTags = { State.Dead, State.Debuff.Stun, State.Debuff.Silence }`；
- 消耗和冷却各自配一个 GE 资产，填进技能面板，由 `CommitAbility(Handle, ActorInfo, ActivationInfo)` 自动校验并执行；
- 预测、网络复制、受击特效广播全由 GAS 管线内置兜底。

GAS 的核心思路只有一句话：**把“属性数据、技能行为、数值效果、状态标记、视觉表现”彻底拆成五个解耦模块，由一套内置预测与网络同步的引擎管线统一调度。**

---

## 2. GAS 核心架构全景

GAS 围绕一个中心枢纽（ASC）和五个核心模块运转：

```text
                       ┌───────────────────────────────┐
                       │   GameplayTag（层级标签）      │
                       │  贯穿全系统的状态与规则匹配语言  │
                       └───────────────┬───────────────┘
                                       │ 驱动互斥、打断、免疫、冷却查询
                                       ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   AbilitySystemComponent（ASC，调度中枢）                    │
│        挂载在 Character 或 PlayerState 上，负责注册、复制与预测管线          │
└──────────┬───────────────────────────┬───────────────────────────┬─────────┘
           │ 授予与激活                 │ 施加与聚合                 │ 持有与广播
           ▼                           ▼                           ▼
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│  GameplayAbility    │────▶│   GameplayEffect    │────▶│    AttributeSet     │
│   (GA，技能逻辑)     │ 施加 │   (GE，数值配方)     │ 修改 │   (AS，属性集合)     │
│ 动画/消耗/冷却/判定  │     │ 扣血/加Buff/挂标签   │     │ 血量/蓝量/攻防/元属性 │
└─────────────────────┘     └──────────┬──────────┘     └─────────────────────┘
                                       │ 触发表现（不进逻辑）
                                       ▼
                            ┌─────────────────────┐
                            │    GameplayCue      │
                            │  (GC，粒子/音效/震屏) │
                            └─────────────────────┘
```

用最直白的话记住每个模块的职责边界：

| 模块 | 英文全称 | 本质与职责 | 常见误区 |
| :--- | :--- | :--- | :--- |
| **ASC** | `UAbilitySystemComponent` | 角色的 GAS 大脑：管理拥有哪些技能、当前激活了哪些效果、身上挂了哪些标签，以及跨网同步 | 不是所有角色都该把 ASC 放 `ACharacter` 上（见 13.2） |
| **GA** | `UGameplayAbility` | 具体的“动作/技能流程”：检查条件、扣消耗上冷却、播蒙太奇、等待动画事件、生成投射物、结束清理 | 忘记调用 `EndAbility(...)` 会导致技能永久卡死 |
| **GE** | `UGameplayEffect` | 纯数据驱动的“效果配方”：描述要改哪个属性、改多少、持续多久、叠加规则、挂什么标签 | **不要给 GE 写 C++ 子类加业务逻辑**，复杂计算用 MMC / ExecCalc |
| **AS** | `UAttributeSet` | 属性容器：保存 `BaseValue`（基础值）与 `CurrentValue`（Buff 聚合后的当前值），做数值钳位与死亡/受击结算 | 业务代码绝不绕过 GE 直接乱改属性，否则破坏聚合与预测 |
| **Tag** | `FGameplayTag` | 点分树状标签（如 `State.Debuff.Stun`）：替代满屏 `bool` 变量，统一驱动技能互斥、打断、冷却和条件查询 | 别用 `FString` 拼标签，UE5 用原生宏定义 |
| **Cue** | `GameplayCue` | 纯视觉/听觉表现层（粒子、音效、镜头抖动），由 GE 或 ASC 自动同步到各客户端 | 必须以 `GameplayCue.` 开头，严禁在 Cue 里写伤害等核心玩法逻辑 |

### 一次技能释放的完整数据流

以“释放火球术命中敌人”为例，看各模块如何无缝接力：

1. 玩家按下快捷键，ASC 按标签匹配并激活 `UGA_Fireball`（GA）。
2. GA 检查 `ActivationBlockedTags`（确认自己没被 `State.Debuff.Stun` 眩晕），调用 `CommitAbility(Handle, ActorInfo, ActivationInfo)`：
   - 自动检查并施加 **Cost GE**（`Instant` 扣除 `AttributeSet` 里的 `Mana`）；
   - 自动检查并施加 **Cooldown GE**（`Duration` 往自身挂上 `Cooldown.Ability.Fireball` 标签，时间到自动移除）。
3. GA 播放施法蒙太奇，生成火球投射物，并在结束后调用 `EndAbility(Handle, ActorInfo, ActivationInfo, bReplicateEndAbility, bWasCancelled)`。
4. 火球命中敌人后，服务器向敌人的 ASC 施加 **伤害 GE**。
5. 伤害 GE 触发自定义计算，把结果写入敌人 `AttributeSet` 的 `IncomingDamage`（元属性），结算扣血与死亡，同时自动触发 `GameplayCue.Impact.Fire` 在所有客户端播放受击爆炸特效。

整个过程里，火球技能**完全不需要知道**“敌人身上有没有护盾”、“敌人有没有减伤 Buff”、“谁在监听血条 UI”——所有协作全通过 GE、AttributeSet 和 GameplayTag 解耦完成。

---

## 3. 在 UE 5.4/5.5+ 中启用与配置 GAS

GAS 是引擎内置插件，但**新建项目默认未启用**，必须手动完成两步配置。

### 第一步：启用插件

1. 在编辑器顶部菜单点击 **`Edit → Plugins`**。
2. 在顶部搜索框输入 **`Gameplay Abilities`**，勾选启用。
3. 点击窗口右下角弹出的 **`Restart Now`** 按钮重启编辑器，等编辑器重新打开（使 `.uproject` 写入插件配置）后再进行第二步修改 `Build.cs`。

### 第二步：在 `Build.cs` 中添加模块依赖

打开 `Source/<ProjectName>/<ProjectName>.Build.cs`，将 GAS 相关的三个核心模块加入 **`PublicDependencyModuleNames`**：

```csharp
// MyGame.Build.cs
using UnrealBuildTool;

public class MyGame : ModuleRules
{
    public MyGame(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        // 你的 .h 头文件会直接包含 AbilitySystemInterface.h、AttributeSet.h、GameplayTagContainer.h，
        // 因此这三个模块必须放进 PublicDependencyModuleNames，而不是 PrivateDependencyModuleNames
        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
            "EnhancedInput",
            "GameplayAbilities",
            "GameplayTags",
            "GameplayTasks"
        });
    }
}
```

> ❌ **常见配置坑**：不少旧教程把这三个模块放进 `PrivateDependencyModuleNames`。只要你的 `.h` 里写了 `#include "AbilitySystemInterface.h"` 或 `#include "AttributeSet.h"`，其他依赖你当前模块的模块就会因为找不到公开头文件而编译报错。**放 `PublicDependencyModuleNames` 一步到位。**

修改完 `.Build.cs` 后，右键 `.uproject` 选择 **Generate Visual Studio project files**，在 VS2022 中重新编译即可。

---

## 4. 避坑：`UAbilitySystemGlobals` 还需要手动初始化吗？

如果你翻过 2022 年以前的 UE4 / UE 5.0～5.2 教程（包括著名的 GASDocumentation 老版本），大概率见过这样的强制步骤：

```cpp
// ⚠️ UE 5.3+ 已无需手写这段历史遗留代码！
void UMyAssetManager::StartInitialLoading()
{
    Super::StartInitialLoading();
    UAbilitySystemGlobals::Get().InitGlobalData(); // 旧版引擎必须手动调用，否则 TargetData 网络序列化崩溃
}
```

**UE 5.3 起，`GameplayAbilities` 模块在引擎初始化阶段已经自动调用了 `UAbilitySystemGlobals::Get().InitGlobalData()`。**

在 UE 5.4/5.5+ 中：
- **不需要**再为了 GAS 专门继承 `UAssetManager` 并覆写 `StartInitialLoading()`；
- 只有在你需要自定义全局 GAS 配置（比如替换默认的 `FGameplayEffectContext` 子类、自定义全局 `GameplayCueNotifyPaths` 扫描路径）时，才需要在 `DefaultGame.ini` 中配置 `[/Script/GameplayAbilities.AbilitySystemGlobals]`。

---

## 5. C++ 与蓝图在 GAS 里的黄金分工

入门 GAS 时另一个常见困惑是：“到底哪些该写 C++，哪些该在编辑器里配蓝图？”真实商业项目的标准分工非常清晰：

| 层次 | 推荐放 C++ | 推荐放蓝图 / 编辑器资产 |
| :--- | :--- | :--- |
| **ASC & 初始化** | `ACharacter` / `APlayerState` 挂载 ASC、双端 `InitAbilityActorInfo` | 在角色蓝图里配置初始技能数组、初始属性 GE |
| **AttributeSet** | 定义所有属性字段、复制逻辑、`PreAttributeChange` / `PostGameplayEffectExecute` | 策划在 `GE_InitAttributes` 或 `CurveTable` 里配初始值 |
| **GameplayEffect** | 仅写复杂公式用的 **MMC** 和 **ExecCalc** | **所有具体 GE（伤害、消耗、冷却、Buff、Debuff）一律做蓝图资产** |
| **GameplayAbility** | 通用技能基类、复杂连招/投射物/网络同步核心逻辑 | 子类配置蒙太奇、粒子、Cost/Cooldown GE、标签规则与简单演出 |
| **GameplayCue** | 通用静态/持续 Cue 基类（如统一音效衰减逻辑） | 具体每个技能的 Niagara 特效、镜头抖动与音效资产 |

## 6. 什么时候该用 GAS，什么时候别硬上？

GAS 功能强，但前期样板代码（ASC 初始化、AttributeSet 宏与复制、GE 资产配置）确实比直接写 `float Health` 重。判断标准很明确：

- **强烈建议上 GAS**：ARPG、动作游戏、MOBA、英雄射击、Roguelike、卡牌战斗、带复杂 Buff/状态/多人联机的任意项目。
- **没必要硬上 GAS**：纯解谜、视觉小说、只有三两个固定交互且不涉及数值叠加与联机预测的小型单机原型。

第 13 章接下来的 6 节会把每个核心模块的机制与坑讲透并搭起最小骨架；第 14 章则会基于同一套架构从零做出完整的火球术、动态耗蓝冷却、攻防暴击与眩晕打断闭环。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] GAS 的五大核心模块（ASC、GA、GE、AS、GameplayTag）外加 GameplayCue 各自负责什么？为什么不建议在 GE 里写 C++ 业务逻辑？
- [ ] 为什么在 `Build.cs` 里要把 `"GameplayAbilities"`、`"GameplayTags"`、`"GameplayTasks"` 放进 `PublicDependencyModuleNames` 而不是 `PrivateDependencyModuleNames`？
- [ ] 在 UE 5.4/5.5+ 中，是否还需要继承 `UAssetManager` 手动调用 `UAbilitySystemGlobals::Get().InitGlobalData()`？为什么？
- [ ] 如果一个技能要实现“眩晕时禁止释放，释放成功扣除 20 点蓝量并进入 3 秒冷却”，这几件事分别落在 GAS 的哪几个模块里？
