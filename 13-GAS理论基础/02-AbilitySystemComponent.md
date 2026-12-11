# 13.2 AbilitySystemComponent (ASC)

`UAbilitySystemComponent`（简称 **ASC**）是 GAS 里的唯一调度中枢：授予技能、激活技能、施加 GE、管理属性集、同步标签、执行客户端预测，全都要通过它完成。

但上手 GAS 的第一个真正难题，并不是记住 ASC 的 API，而是**架构选型和双端初始化时机**——80% 新手遇到的“单机能跑、一开多人客户端技能就失效/属性为空”，根源都在这一节。

---

## 1. 第一道分水岭：ASC 放 `ACharacter` 还是 `APlayerState`？

ASC 本质上是一个 `UActorComponent`，可以挂在任何 `AActor` 上。实战中只有两种主流放法，选择标准非常简单：**角色死亡销毁时，你希望它的技能、属性和长时 Buff 跟着一起消失，还是保留到复活？**

```text
方案 A：挂在 ACharacter 上（适合 AI / 小怪 / 无复活保留需求）
  ACharacter ──┬── UAbilitySystemComponent
               └── UAttributeSet
  OwnerActor = Character    AvatarActor = Character

方案 B：挂在 APlayerState 上（适合多人玩家控制角色）
  APlayerState ──┬── UAbilitySystemComponent   ← 角色死亡销毁时，PlayerState 依然存活
                 └── UAttributeSet
  ACharacter   ──┘（实现接口转发获取 ASC）
  OwnerActor = PlayerState  AvatarActor = Character
```

对比两种方案的真实工程取舍：

| 维度 | 放在 `ACharacter` 上 | 放在 `APlayerState` 上 |
| :--- | :--- | :--- |
| **典型对象** | AI 怪物、NPC、一次性召唤物 | 多人游戏中的玩家角色（MOBA、ARPG、射击） |
| **死亡重生表现** | 角色 `Destroy()` 后 ASC 和所有状态立刻清空 | 角色尸体销毁、重新生成新 Character，等级/已学技能/长效 Buff/冷却全保留 |
| **换壳/变身能力** | 换个 Pawn 就要重新同步整套技能数据 | 只需要把 `AvatarActor` 指向新 Pawn，无缝继承全套 GAS 数据 |
| **Owner / Avatar** | `OwnerActor == AvatarActor == Character` | `OwnerActor == PlayerState`，`AvatarActor == Character` |
| **网络细节** | `ACharacter` 默认网络更新频率高 | **必须手动调高 `PlayerState` 的 `NetUpdateFrequency`（默认仅 1Hz！）** |

> **关键概念：`OwnerActor` vs `AvatarActor`**
> - **`OwnerActor`**：逻辑上“真正持有” ASC 的 Actor（即 ASC 挂在谁身上）。
> - **`AvatarActor`**：世界里“实际干活”的物理化身（用来播蒙太奇、获取发射位置、参与碰撞检测，几乎总是 `ACharacter`）。

### ⚠️ 把 ASC 放 `APlayerState` 时的隐藏大坑：`NetUpdateFrequency`

`APlayerState` 在引擎里的默认网络同步频率极低（大约 **1 秒才同步 1 次**，原本只用来同步玩家名字和击杀数）。如果你把 ASC 和 `AttributeSet` 挂在 `APlayerState` 上却忘了改这个值，客户端的血量变化、Buff 图标和技能状态就会整整卡顿 1 秒！

```cpp
// MyPlayerState.cpp
AMyPlayerState::AMyPlayerState()
{
    // 必须调高网络更新频率，否则客户端属性与 GE 同步延迟高达 1 秒
    // UE 5.5 推荐用 SetNetUpdateFrequency()（UE 5.4 中直接赋值 NetUpdateFrequency = 100.0f; 等效）
    SetNetUpdateFrequency(100.0f);

    AbilitySystemComponent = CreateDefaultSubobject<UAbilitySystemComponent>(TEXT("AbilitySystemComponent"));
    AbilitySystemComponent->SetIsReplicated(true);
    AbilitySystemComponent->SetReplicationMode(EGameplayEffectReplicationMode::Mixed);

    // AttributeSet 作为默认子对象创建时，ASC 会自动扫描并注册同一个 Owner 下的 AttributeSet
    AttributeSet = CreateDefaultSubobject<UMyAttributeSet>(TEXT("AttributeSet"));
}
```

---

## 2. 必须实现的标准接口：`IAbilitySystemInterface`

GAS 内部大量工具函数（例如 `UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(Actor)`、伤害投射物命中目标后查找对方 ASC）都不会写死去 `Cast<AMyCharacter>`，而是统一通过 `IAbilitySystemInterface` 接口获取 ASC。

**规则很简单：无论是持有 ASC 的 `APlayerState`，还是作为化身的 `ACharacter`，都应该实现 `IAbilitySystemInterface`。**

```cpp
// MyPlayerState.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/PlayerState.h"
#include "AbilitySystemInterface.h"
#include "MyPlayerState.generated.h"

class UAbilitySystemComponent;
class UMyAttributeSet;

UCLASS()
class MYGAME_API AMyPlayerState : public APlayerState, public IAbilitySystemInterface
{
    GENERATED_BODY()

public:
    AMyPlayerState();

    // IAbilitySystemInterface 接口：让 GAS 与外部系统以统一方式拿到 ASC
    virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override { return AbilitySystemComponent; }

    UMyAttributeSet* GetAttributeSet() const { return AttributeSet; }

protected:
    UPROPERTY(VisibleAnywhere, Category = "GAS")
    TObjectPtr<UAbilitySystemComponent> AbilitySystemComponent;

    UPROPERTY()
    TObjectPtr<UMyAttributeSet> AttributeSet;
};
```

在 `ACharacter` 上同样继承 `IAbilitySystemInterface`，实现里直接返回从 `PlayerState` 缓存好的 `AbilitySystemComponent`（或在缓存为空时从 `GetPlayerState<AMyPlayerState>()` 取）。这样无论别人对 Character 还是对 PlayerState 调用 `GetAbilitySystemComponent()`，都能拿到同一个 ASC。

---

## 3. 头号踩坑点：`InitAbilityActorInfo` 的双端初始化时机

创建好 ASC 并开启复制之后，**必须同时在服务器和客户端调用 `ASC->InitAbilityActorInfo(OwnerActor, AvatarActor)`**，把逻辑拥有者和物理化身绑定起来。

为什么这里最容易翻车？因为在多人联机里，**`BeginPlay()` 跑的时候，`Controller` 和 `PlayerState` 往往还没有同步到客户端！** 如果你在 `BeginPlay()` 里写初始化，单机一切正常，一开两台客户端测试就彻底失效。

不同方案下，唯一正确的双端调用时机如下表：

| ASC 位置 | 服务器端调用时机 | 客户端调用时机 | 说明 |
| :--- | :--- | :--- | :--- |
| **挂在 `APlayerState` 上（玩家角色）** | `ACharacter::PossessedBy(AController* NewController)` | `ACharacter::OnRep_PlayerState()` | 服务器在被 Controller 附身时 `PlayerState` 已就绪；客户端在 `PlayerState` 复制到达时触发 `OnRep_PlayerState` |
| **挂在 `ACharacter` 上（玩家角色）** | `ACharacter::PossessedBy(AController* NewController)` | `APlayerController::AcknowledgePossession(APawn* P)` | 客户端需要等 PC 确认附身后，Owner 关系才完整 |
| **挂在 `ACharacter` 上（AI / 小怪）** | `ACharacter::BeginPlay()` | `ACharacter::BeginPlay()` | AI 不涉及玩家 Controller 附身，双端直接 `InitAbilityActorInfo(this, this)` |

看最常用、也最容易写错的 **PlayerState 方案** 标准写法：

```cpp
// MyCharacter.cpp

// 1. 服务器端（含 Listen Server 房主）：Controller 附身到角色时调用
void AMyCharacter::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);

    InitAbilityActorInfo();

    // 授予初始技能只在服务器端执行一次（技能列表会自动复制到拥有者客户端）
    if (HasAuthority())
    {
        GiveDefaultAbilities();
    }
}

// 2. 客户端：当 PlayerState 从服务器复制过来并绑定到角色时自动触发
void AMyCharacter::OnRep_PlayerState()
{
    Super::OnRep_PlayerState();

    InitAbilityActorInfo();
}

void AMyCharacter::InitAbilityActorInfo()
{
    AMyPlayerState* MyPS = GetPlayerState<AMyPlayerState>();
    if (!IsValid(MyPS))
    {
        return;
    }

    AbilitySystemComponent = MyPS->GetAbilitySystemComponent();
    AttributeSet = MyPS->GetAttributeSet();

    if (IsValid(AbilitySystemComponent))
    {
        // 核心：OwnerActor 传 PlayerState，AvatarActor 传 Character 自身
        AbilitySystemComponent->InitAbilityActorInfo(MyPS, this);
    }
}
```

对照常见错误：

```cpp
// ❌ 错误 1：放在 BeginPlay() 里初始化 PlayerState 方案
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();
    // 客户端执行 BeginPlay 时 GetPlayerState() 极大概率还是 nullptr，导致客户端 ASC 永远没初始化！
    InitAbilityActorInfo();
}

// ❌ 错误 2：客户端也去 GiveAbility
void AMyCharacter::OnRep_PlayerState()
{
    Super::OnRep_PlayerState();
    InitAbilityActorInfo();
    GiveDefaultAbilities(); // 错误！GiveAbility 必须只在服务器调用（HasAuthority()）
}
```

> **注意一个边界细节**：对于其他玩家视野里的 `SimulatedProxy`（第三方客户端看到的别人角色），`OnRep_PlayerState()` 同样会被触发，从而保证所有客户端都能把对应角色的 `AvatarActor` 关联正确，动画与 GameplayCue 才能正常播放。

---

## 4. 三种网络复制模式：`EGameplayEffectReplicationMode`

ASC 的 `SetReplicationMode(...)` 决定了哪些数据会通过网络同步给客户端，直接影响**带宽占用**和**预测是否正常**：

| 模式 | GE 列表同步 | GameplayTag 同步 | GameplayCue 同步 | 适用对象 |
| :--- | :--- | :--- | :--- | :--- |
| **`Full`** | 同步给**所有**客户端 | 同步给所有客户端 | 同步给所有客户端 | **单机游戏**（联机慎用，带宽开销大） |
| **`Mixed`** | **仅同步给拥有者客户端**（Owning Client） | 同步给所有客户端 | 同步给所有客户端 | **多人游戏中的玩家控制角色**（首选） |
| **`Minimal`** | **完全不复制 GE** | 同步给所有客户端 | 同步给所有客户端 | **多人游戏中的 AI / 小怪 / 野外 Boss**（极大节省带宽） |

理解这三个模式背后的精妙设计：

1. **为什么玩家角色选 `Mixed`？**
   玩家自己需要看到自己身上的 Buff 剩余时间、技能冷却倒计时（这些依赖 GE 列表），而其他玩家不需要知道你每个冷却还剩几秒，只需要看到你头上有没有晕眩特效（`GameplayCue`）以及你有没有带 `State.Debuff.Stun` 状态标签（`GameplayTag`）。
2. **使用 `Mixed` 模式的硬性前提**：
   **`OwnerActor` 的 `Owner`（即 `OwnerActor->GetOwner()`）必须是该玩家的 `APlayerController`！**
   - 如果 ASC 挂在 **`APlayerState`** 上：`APlayerState` 的 `Owner` 默认就是对应的 `APlayerController`，**天然满足**。
   - 如果 ASC 挂在 **`ACharacter`** 上：被 `PlayerController` 附身时，`Character` 的 `Owner` 也会设为 `PlayerController`，同样满足。
   - 如果你自己建了一个独立的 `AActor` 当 `OwnerActor`，却忘了 `SetOwner(PlayerController)`，`Mixed` 模式下客户端将完全收不到任何 GE！
3. **为什么 AI 小怪强烈推荐 `Minimal`？**
   副本里同时刷出 50 只小怪，每只挂 3 个 Buff。如果开 `Full`，服务器要把 150 个 GE 结构实时同步给每个客户端。改成 `Minimal` 后，GE 完全留在服务器计算，客户端照样能收到血量（来自 `AttributeSet` 复制）、状态标签（用于显示头顶眩晕图标）和 `GameplayCue`（受击/中毒特效），带宽直降一个数量级。

---

## 5. ASC 日常高频操作速查

后续章节会展开每个模块，这里先把 ASC 最常用的入口方法按职责列出来，方便建立全局印象：

```cpp
// 1. 授予技能（仅限服务器调用！）
FGameplayAbilitySpec Spec(FireballAbilityClass, /*Level=*/1, /*InputID=*/INDEX_NONE, this);
FGameplayAbilitySpecHandle SpecHandle = ASC->GiveAbility(Spec);

// 2. 按句柄或按标签激活技能（可由本地客户端发起预测，或由服务器直接激活）
ASC->TryActivateAbility(SpecHandle);
ASC->TryActivateAbilitiesByTag(FGameplayTagContainer(TAG_Ability_Fireball));

// 3. 施加 GameplayEffect（通常在服务器执行）
FGameplayEffectContextHandle Context = ASC->MakeEffectContext();
Context.AddSourceObject(this);
FGameplayEffectSpecHandle EffectSpec = ASC->MakeOutgoingSpec(DamageEffectClass, /*Level=*/1.0f, Context);
if (EffectSpec.IsValid())
{
    ASC->ApplyGameplayEffectSpecToTarget(*EffectSpec.Data.Get(), TargetASC);
}

// 4. 监听属性变化（用于解耦 UI，双端均适用）
ASC->GetGameplayAttributeValueChangeDelegate(UMyAttributeSet::GetHealthAttribute())
    .AddUObject(this, &AMyHUDController::OnHealthChanged);

// 5. 查询当前状态标签
const bool bIsStunned = ASC->HasMatchingGameplayTag(TAG_State_Stun);
```

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] 什么时候应该把 ASC 和 AttributeSet 放在 `ACharacter` 上？什么时候必须放在 `APlayerState` 上？`OwnerActor` 和 `AvatarActor` 分别指谁？
- [ ] 把 ASC 挂在 `APlayerState` 上时，为什么必须调高 `APlayerState` 的 `NetUpdateFrequency`？
- [ ] ASC 放在 `APlayerState` 上时，为什么不能在 `ACharacter::BeginPlay()` 里调用 `InitAbilityActorInfo`？服务器和客户端各自的正确调用点是什么？
- [ ] 多人游戏里，玩家角色为什么选 `Mixed` 复制模式，而 AI 小怪应该选 `Minimal`？使用 `Mixed` 模式对 `OwnerActor` 的网络归属有什么硬性要求？
