# 13.3 GameplayAbility (GA)

`UGameplayAbility`（简称 **GA**）代表角色能执行的某项具体能力——不只是“火球术”“大招”，普通攻击、翻滚、冲刺、开箱交互、格挡、甚至死亡反应，在 GAS 项目里都可以做成 GA。

GA 并不是一个普普通通的成员函数，而是一个**带完整生命周期、标签互斥、网络预测和异步任务管理的状态机对象**。理解它的生命周期、实例化策略和 `UAbilityTask` 模型，才能写出不卡死、不串状态、不漏清理的技能代码。

---

## 1. GA 完整生命周期与正确函数签名

一次技能从尝试激活到结束，严格走下面这条主链：

```text
ASC->TryActivateAbility(...)
        │
        ▼
CanActivateAbility(...)   ──→ 检查标签限制、Cost、Cooldown（不满足直接中止）
        │ 通过
        ▼
ActivateAbility(...)      ──→ 技能正式进入激活态（挂上 ActivationOwnedTags）
        │
        ▼
CommitAbility(...)        ──→ 原子化再次校验并真正扣除 Cost + 施加 Cooldown
        │ 失败则立刻 EndAbility(...)
        ▼
执行业务逻辑 / 启动 UAbilityTask（播蒙太奇、等事件、等延迟）
        │
        ▼  正常结束 或 被外部 CancelAbility 打断
EndAbility(...)           ──→ 清理 ActivationOwnedTags、销毁活跃 AbilityTask、释放激活态
```

### ⚠️ 新手两大必踩死坑

1. **严禁手写无参的 `CommitAbility()` / `EndAbility()`**：在 C++ 中（蓝图节点隐藏了这些上下文参数），它们的完整签名都必须显式传入句柄与激活信息：
   - `CommitAbility(Handle, ActorInfo, ActivationInfo)`
   - `EndAbility(Handle, ActorInfo, ActivationInfo, bReplicateEndAbility, bWasCancelled)`
2. **忘记调 `EndAbility(...)` 会导致技能永久卡死**：只要没调 `EndAbility`，ASC 就认为这个技能一直在运行中——`ActivationOwnedTags` 永远不卸、冷却不按预期衔接、下次再按技能键直接被拦截无法重放！**每条提前 `return` 的失败分支，都必须先调 `EndAbility` 再返回。**

### 标准 C++ GA 骨架代码

```cpp
// GA_Dash.h
#pragma once

#include "CoreMinimal.h"
#include "Abilities/GameplayAbility.h"
#include "GA_Dash.generated.h"

UCLASS()
class MYGAME_API UGA_Dash : public UGameplayAbility
{
    GENERATED_BODY()

public:
    UGA_Dash();

    virtual bool CanActivateAbility(
        const FGameplayAbilitySpecHandle Handle,
        const FGameplayAbilityActorInfo* ActorInfo,
        const FGameplayTagContainer* SourceTags = nullptr,
        const FGameplayTagContainer* TargetTags = nullptr,
        OUT FGameplayTagContainer* OptionalRelevantTags = nullptr) const override;

    virtual void ActivateAbility(
        const FGameplayAbilitySpecHandle Handle,
        const FGameplayAbilityActorInfo* ActorInfo,
        const FGameplayAbilityActivationInfo ActivationInfo,
        const FGameplayEventData* TriggerEventData) override;

    virtual void EndAbility(
        const FGameplayAbilitySpecHandle Handle,
        const FGameplayAbilityActorInfo* ActorInfo,
        const FGameplayAbilityActivationInfo ActivationInfo,
        bool bReplicateEndAbility,
        bool bWasCancelled) override;

protected:
    UPROPERTY(EditDefaultsOnly, Category = "Dash")
    float DashImpulse = 1200.0f;
};
```

```cpp
// GA_Dash.cpp
#include "GA_Dash.h"
#include "GameFramework/Character.h"
#include "GameFramework/CharacterMovementComponent.h"

UGA_Dash::UGA_Dash()
{
    // 绝大多数主动技能的标准默认组合
    InstancingPolicy = EGameplayAbilityInstancingPolicy::InstancedPerActor;
    NetExecutionPolicy = EGameplayAbilityNetExecutionPolicy::LocalPredicted;
}

bool UGA_Dash::CanActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayTagContainer* SourceTags,
    const FGameplayTagContainer* TargetTags,
    OUT FGameplayTagContainer* OptionalRelevantTags) const
{
    if (!Super::CanActivateAbility(Handle, ActorInfo, SourceTags, TargetTags, OptionalRelevantTags))
    {
        return false;
    }

    // 额外的前置条件：必须在地面才能冲刺
    const ACharacter* Character = Cast<ACharacter>(ActorInfo->AvatarActor.Get());
    return IsValid(Character) && !Character->GetCharacterMovement()->IsFalling();
}

void UGA_Dash::ActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData)
{
    // 如果蓝图子类实现了蓝图逻辑，需调 Super；纯 C++ 覆盖时不要盲目调 Super::ActivateAbility（父类默认实现会尝试走蓝图事件）
    if (!CommitAbility(Handle, ActorInfo, ActivationInfo))
    {
        // ❌ 绝不能直接 return！提交失败（如服务器发现蓝量不足）必须立刻 EndAbility
        EndAbility(Handle, ActorInfo, ActivationInfo, /*bReplicateEndAbility=*/true, /*bWasCancelled=*/true);
        return;
    }

    ACharacter* Character = Cast<ACharacter>(ActorInfo->AvatarActor.Get());
    if (IsValid(Character))
    {
        const FVector LaunchDir = Character->GetActorForwardVector();
        Character->LaunchCharacter(LaunchDir * DashImpulse, true, false);
    }

    // 瞬发逻辑执行完毕，立刻结束技能；若是异步技能（播蒙太奇等），则在 AbilityTask 回调里结束
    EndAbility(Handle, ActorInfo, ActivationInfo, /*bReplicateEndAbility=*/true, /*bWasCancelled=*/false);
}

void UGA_Dash::EndAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    bool bReplicateEndAbility,
    bool bWasCancelled)
{
    // 清理本技能特有的临时状态（如关闭无敌帧碰撞通道），最后必须调用 Super
    Super::EndAbility(Handle, ActorInfo, ActivationInfo, bReplicateEndAbility, bWasCancelled);
}
```

> **提示**：在已实例化的 GA 内部异步回调里（没有参数列表传入 `Handle / ActorInfo / ActivationInfo`），可以直接使用基类缓存好的成员变量：
> `EndAbility(CurrentSpecHandle, CurrentActorInfo, CurrentActivationInfo, true, false);`

---

## 2. 实例化策略：`EGameplayAbilityInstancingPolicy`

当角色获得一个 GA 时，引擎要决定要不要为它 `NewObject` 创建实例对象：

| 策略 | 对象创建时机 | 能否存成员变量 / 用 AbilityTask | 结论 |
| :--- | :--- | :--- | :--- |
| **`InstancedPerActor`** | `GiveAbility` 时为该角色创建 **1 个实例**，反复复用 | ✅ 可以（最常用） | **95% 技能的默认首选**：安全存状态、支持 AbilityTask、不会反复触发 GC |
| **`InstancedPerExecution`** | **每次激活**都新建一个实例，结束时等待 GC | ✅ 可以，且同一技能可并行多次激活 | 仅用于需要“同一个技能同时重叠运行多份”的特殊场景（如连发独立追踪弹幕） |
| **`NonInstanced`** | 不创建实例，直接跑在 CDO 上 | ❌ 不能存状态、不能绑动态委托、不能用 AbilityTask | **UE5 已逐步弃用（UE 5.5 正式标为 Deprecated）**，新项目一律不要使用 |

**记住一条工程铁律：如果选 `InstancedPerActor`，每次 `ActivateAbility` 开头或 `EndAbility` 结尾，务必把上次释放留下的成员状态（比如 `HitCount = 0;`）重置干净！** 因为同一个对象实例会被反复激活。

---

## 3. 网络执行策略：`EGameplayAbilityNetExecutionPolicy`

多人游戏里，决定技能从哪一端启动、怎么跨网同步，全靠 `NetExecutionPolicy`：

| 策略 | 执行流程 | 适用场景 |
| :--- | :--- | :--- |
| **`LocalPredicted`** | **客户端立刻本地预测激活**（零延迟播动画/位移），同时发包给服务器校验执行；若服务器拒绝则自动回滚 | **绝大多数玩家主动技能**（普攻、闪避、火球、跳跃） |
| **`ServerOnly`** | 仅在服务器运行，客户端完全不跑 GA 逻辑（靠属性同步与 GameplayCue 看结果） | 死亡结算、AI 怪物技能、纯服务端机制（如定时刷怪/发奖励） |
| **`ServerInitiated`** | 必须由服务器先触发，再通知拥有者客户端同步跑一遍 | 由服务器事件驱动的被动反击、强制受击僵直技能 |
| **`LocalOnly`** | 仅在客户端本地执行，完全不通知服务器 | 纯本地客户端操作（开 UI 菜单、切换视角镜头） |

> 在 `LocalPredicted` 模式下，同一个 `ActivateAbility()` 函数**会在客户端和服务器各跑一遍**。因此涉及**生成权威投射物、施加正式伤害 GE、扣减权威背包物品**等逻辑，必须用 `HasAuthority(&ActivationInfo)`（或 `K2_HasAuthority()`）包起来只在服务器执行；而播放蒙太奇则两端都跑，保证手感零延迟。

---

## 4. 用标签驱动技能规则（零硬编码互斥）

GA 面板的 **Tags** 分组里内置了一整套基于 `GameplayTag` 的声明式规则，不用写一行 `if` 就能搞定复杂技能交互：

| 标签容器 | 作用 | 典型例子 |
| :--- | :--- | :--- |
| **Asset Tags**（UE 5.4 名为 `AbilityTags`） | 给当前技能打身份标签（描述“我是谁”） | `Ability.Attack.Fireball` |
| `CancelAbilitiesWithTag` | 本技能激活时，**立即强制取消**身上正在运行的带这些标签的技能 | 翻滚激活时取消 `Ability.Attack`（后摇取消） |
| `BlockAbilitiesWithTag` | 本技能运行期间，**禁止激活**带这些标签的技能 | 施法期间阻止 `Ability.Movement.Sprint` |
| `ActivationOwnedTags` | 本技能运行期间，**自动挂到自身 ASC 上**，技能结束自动移除 | 引导大招时挂 `State.Channeling` |
| `ActivationRequiredTags` | 自身 ASC **必须拥有**这些标签才能激活 | 处决技能要求 `State.Combat.InRange` |
| `ActivationBlockedTags` | 自身 ASC **只要有任一**此类标签，就禁止激活 | 所有主动技能屏蔽 `State.Debuff.Stun`、`State.Dead` |

> **UE 5.4 vs UE 5.5 字段变更提示**：在 UE 5.4 C++ 里直接写 `AbilityTags.AddTag(...)`；从 **UE 5.5 开始，`AbilityTags` 被标记弃用**，C++ 构造函数里请改为调用 `SetAssetTags(FGameplayTagContainer(TAG_Ability_Fireball))`，在蓝图 Details 面板中名称也同步显示为 **Asset Tags**。

---

## 5. `UAbilityTask`：为什么 GA 里不要用普通 `FTimerManager`？

几乎所有动作游戏技能都不是一帧结束的：按了技能键 → 播前摇动画 0.3 秒 → 动画抬手瞬间发火球 → 播完后摇 0.4 秒 → 技能结束。

很多 C++ 新手习惯在 GA 里直接写 `GetWorld()->GetTimerManager().SetTimer(...)` 或者给动画蒙太奇手动绑 delegate。**这在 GAS 里是个隐藏定时炸弹：**

```cpp
// ❌ 危险做法：在 GA 里直接用普通 Timer
GetWorld()->GetTimerManager().SetTimer(TimerHandle, this, &UGA_Fireball::SpawnFireball, 0.3f, false);
// 隐患：如果在 0.1 秒时角色被敌方眩晕，GAS 自动 Cancel 了这个 GA 并执行 EndAbility；
// 但如果你忘了在 EndAbility 里手动 ClearTimer，0.2 秒后 Timer 依然会触发，晕在地上照样吐出火球！
```

**GAS 的标准解法是 `UAbilityTask`（异步技能任务）。**

`UAbilityTask` 与所属 GA 的生命周期强绑定：**一旦 GA 结束或被中途打断（`EndAbility`），ASC 会自动终止并销毁该 GA 创建的所有活跃 `UAbilityTask`，所有未触发的回调立刻作废，绝不会产生“幽灵回调”。**

日常实战最常用的几个内置 `UAbilityTask`：

| 内置 Task 类 | 用途 | 关键委托 |
| :--- | :--- | :--- |
| `UAbilityTask_PlayMontageAndWait` | 播放骨骼蒙太奇并等待结束/打断 | `OnCompleted`、`OnBlendOut`、`OnInterrupted`、`OnCancelled` |
| `UAbilityTask_WaitGameplayEvent` | 监听 ASC 收到的指定 `GameplayEvent`（常由动画通知触发） | `EventReceived(FGameplayEventData Payload)` |
| `UAbilityTask_WaitDelay` | 安全的可取消延时（替代 `FTimerManager`） | `OnFinish` |
| `UAbilityTask_WaitInputRelease` | 监听按键松开（用于蓄力技能） | `OnRelease(float TimeHeld)` |

在 C++ 里使用 `UAbilityTask` 记住固定三步，**第三步 `ReadyForActivation()` 千万别漏**：

```cpp
#include "Abilities/Tasks/AbilityTask_PlayMontageAndWait.h"

// 1. 通过静态工厂函数创建 Task（不要自己 NewObject）
UAbilityTask_PlayMontageAndWait* MontageTask =
    UAbilityTask_PlayMontageAndWait::CreatePlayMontageAndWaitProxy(
        this, NAME_None, CastMontage);

// 2. 绑定动态委托（回调函数必须加 UFUNCTION()）
MontageTask->OnCompleted.AddDynamic(this, &UGA_Fireball::OnMontageFinished);
MontageTask->OnInterrupted.AddDynamic(this, &UGA_Fireball::OnMontageCancelled);
MontageTask->OnCancelled.AddDynamic(this, &UGA_Fireball::OnMontageCancelled);

// 3. 必须调用 ReadyForActivation()，否则 Task 永远不会启动！
MontageTask->ReadyForActivation();
```

完整结合 `PlayMontageAndWait` + `WaitGameplayEvent` 实现火球术的落地代码，我们会在第 14.2 节逐行搭建。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] `ActivateAbility` 里调用 `CommitAbility(Handle, ActorInfo, ActivationInfo)` 返回 `false` 时，如果直接 `return` 会发生什么严重后果？正确做法是什么？
- [ ] `InstancedPerActor` 和 `InstancedPerExecution` 有什么区别？为什么 UE5 不再推荐使用 `NonInstanced`？使用 `InstancedPerActor` 时成员变量需要注意什么？
- [ ] 在 `LocalPredicted` 网络执行策略下，`ActivateAbility` 会在哪几端执行？哪些逻辑必须用 `HasAuthority(&ActivationInfo)` 保护起来？
- [ ] 为什么在 GA 中应该用 `UAbilityTask`（如 `WaitDelay`、`PlayMontageAndWait`）而不是 `FTimerManager`？创建完 `UAbilityTask` 并绑定委托后，最容易遗忘的一行调用是什么？
