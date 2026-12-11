# 13.6 AttributeSet (AS)

`UAttributeSet`（简称 **AS**）是角色所有可被 GAS 驱动的数值集合——血量、最大血量、法力、攻击力、护甲、移速、暴击率都住在这里。

它看起来像是一堆 `float`，但因为同时要支持 **Buff 聚合还原、网络预测回滚、数值钳位和集中伤害结算**，`UAttributeSet` 有一套非常严格的编写范式。只要踩错一处（比如忘了 `REPNOTIFY_Always`，或在 `PreAttributeChange` 里写死亡逻辑），联机测试就会出现各种诡异 Bug。

---

## 1. `FGameplayAttributeData`：`BaseValue` 与 `CurrentValue`

AttributeSet 里的每个属性都不是裸 `float`，而是 `FGameplayAttributeData` 结构体。它内部维护两个浮点数：

- **`BaseValue`（基础值）**：角色的“真实底子”。只有 **`Instant` GE** 和 **周期 GE 的每次跳字**才会永久修改它。
- **`CurrentValue`（当前值）**：`BaseValue` 叠加了所有活跃 `Duration` / `Infinite` GE 的 Modifier 聚合后的实时值。外部查询属性（如 UI 读血量、伤害公式读攻击力）默认读的都是 `CurrentValue`。

```text
Health:      通常没有临时 Buff，BaseValue == CurrentValue，扣血靠 Instant GE 改 BaseValue
AttackPower: 基础 100（BaseValue），挂一个 +30% 狂暴 Buff 后 CurrentValue = 130；Buff 消失后 CurrentValue 自动回到 100
```

---

## 2. 标准样板宏与网络复制写法

### 样板宏：`ATTRIBUTE_ACCESSORS`

UE 官方在 `AttributeSet.h` 注释里推荐了一组组合宏，写一次就能给每个属性自动生成 4 个常用方法：

```cpp
// 头文件必须先包含 AbilitySystemComponent.h，因为宏展开内部依赖 UAbilitySystemComponent
#include "AbilitySystemComponent.h"
#include "AttributeSet.h"

#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)
```

给 `Health` 挂上 `ATTRIBUTE_ACCESSORS(UMyAttributeSet, Health)` 后，你立刻拥有：
- `UMyAttributeSet::GetHealthAttribute()`：返回 `FGameplayAttribute` 反射句柄（注册委托、MMC/ExecCalc 捕获属性时用）。
- `GetHealth()`：返回当前 `CurrentValue`。
- `SetHealth(float NewVal)`：直接修改 `BaseValue`（主要用于 `PostGameplayEffectExecute` 钳位或清零元属性）。
- `InitHealth(float NewVal)`：同时初始化 `BaseValue` 与 `CurrentValue`（不触发 Modifier 流程，仅用于初值设置）。

### ⚠️ 为什么复制必须用 `REPNOTIFY_Always`？

看一个标准的属性声明与复制注册：

```cpp
// MyAttributeSet.h（节选）
UPROPERTY(BlueprintReadOnly, ReplicatedUsing = OnRep_Health, Category = "Attributes")
FGameplayAttributeData Health;
ATTRIBUTE_ACCESSORS(UMyAttributeSet, Health)

UFUNCTION()
void OnRep_Health(const FGameplayAttributeData& OldHealth);
```

```cpp
// MyAttributeSet.cpp（节选）
void UMyAttributeSet::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    // 关键：第四个参数必须是 REPNOTIFY_Always，而不是默认的 REPNOTIFY_OnChanged！
    DOREPLIFETIME_CONDITION_NOTIFY(UMyAttributeSet, Health, COND_None, REPNOTIFY_Always);
}

void UMyAttributeSet::OnRep_Health(const FGameplayAttributeData& OldHealth)
{
    // 通知 ASC 属性已由服务器权威同步到达，驱动预测系统校验并触发 AttributeValueChange 委托
    GAMEPLAYATTRIBUTE_REPNOTIFY(UMyAttributeSet, Health, OldHealth);
}
```

**为什么必须写 `REPNOTIFY_Always`？（很多人注释都写反了！）**

回忆第 12.2 节：默认 `REPNOTIFY_OnChanged` 只在“客户端当前值 != 服务器发来的值”时才触发 `OnRep`。但在 GAS 的**客户端预测**场景下，会出现下面这种微妙情况：

> 1. 客户端预测自己释放回血技能，本地把 `Health` 预测改成了 `100`；
> 2. 与此同时，服务器拒绝了这次预测（或判定你同时受了伤），发回的权威值依然是之前的 `80`——而客户端本地预测层以为上次同步基准就是 `80`，或者经过一轮预测调整后新旧快照恰好重合；
> 3. 如果用 `REPNOTIFY_OnChanged`，UE 发现“服务器发来的值和上次记录的同步快照没变”，**直接跳过 `OnRep_Health`**，导致 `GAMEPLAYATTRIBUTE_REPNOTIFY` 没机会执行，客户端的预测值无法正确纠偏或通知 UI 刷新！

改成 **`REPNOTIFY_Always`** 后，只要服务器同步了该属性的数据包，客户端**无论本地值是否看似相等，都会强制触发 `OnRep` 并调用 `GAMEPLAYATTRIBUTE_REPNOTIFY`**，保证 GAS 预测回滚与 UI 监听 100% 一致。

---

## 3. 三大回调的黄金边界：`PreAttributeChange`、`PostAttributeChange` 与 `PostGameplayEffectExecute`

`UAttributeSet` 有三个最常用的回调虚函数，**90% 的 AttributeSet Bug 都源于把逻辑放错了位置**：

| 回调虚函数 | 触发时机 | 能修改什么 | 应该做什么 / 绝不该做什么 |
| :--- | :--- | :--- | :--- |
| **`PreAttributeChange(Attribute, NewValue)`** | 任何修改 **`CurrentValue`** 之前（含 Instant、Duration、Infinite 聚合重算、直接 Setter） | 修改传入的 `float& NewValue` 引用 | ✅ **只做纯粹的数值钳位**（`NewValue = FMath::Clamp(...)`）<br>❌ **严禁**在这里判死亡、播动画、触发事件！ |
| **`PostAttributeChange(Attribute, OldValue, NewValue)`** | 任何修改 **`CurrentValue`** 之后（包括 Duration/Infinite Buff 生效和到期还原） | 同步外部引擎组件状态 | ✅ 将 `MoveSpeed` 同步到 `UCharacterMovementComponent::MaxWalkSpeed`；`MaxHealth` 变化时按需钳位 `Health` |
| **`PostGameplayEffectExecute(Data)`** | **仅在 `Instant` GE 或周期 GE 的周期结算**修改完 `BaseValue` 之后触发（Duration/Infinite 挂 Buff 时**不触发**） | 调用 `SetHealth(...)` 写回真实 `BaseValue`；读取 `Data.EffectSpec` / `Data.Target` | ✅ 做最终 `BaseValue` 钳位、消费 `IncomingDamage` 元属性、判死亡、通知受击/击杀统计 |

> **关键细节（极易忽略）**：`PreAttributeChange` 只钳位本次计算出的 `CurrentValue`，**它并不会去修改底层已经算完的 `BaseValue` 或 Modifier 本身！**
> 举例：角色满血 `100`，吃了一个 `+50` 的 Instant 治疗 GE。虽然 `PreAttributeChange` 把 `CurrentValue` 钳在了 `100`，但如果不紧接着在 `PostGameplayEffectExecute` 里 `SetHealth(FMath::Clamp(GetHealth(), 0.0f, GetMaxHealth()))`，那么底层的 `BaseValue` 其实已经涨到了 `150`——下次被砍 `30` 血时，角色血量会从 `150 - 30 = 120` 钳回 `100`，出现“莫名其妙免伤”的经典 Bug！

**正确配合方式**：
1. 在 `PreAttributeChange` 中钳位 `NewValue`（让聚合层 `CurrentValue` 实时合法）；
2. 在 `PostGameplayEffectExecute` 中再对 `BaseValue` 做一次 `SetHealth(FMath::Clamp(...))`，并在此处理扣血、死亡等真正业务事件；
3. 当 **`MaxHealth` 降低**（比如脱下加最大生命值的铠甲）时，在 `PostAttributeChange` 中钳位 `Health` 防止当前血量超过新上限：

```cpp
void UMyAttributeSet::PostAttributeChange(const FGameplayAttribute& Attribute, float OldValue, float NewValue)
{
    Super::PostAttributeChange(Attribute, OldValue, NewValue);

    // 脱装备导致 MaxHealth 下降时，把当前 Health 同步压回新上限以内
    if (Attribute == GetMaxHealthAttribute() && GetHealth() > NewValue)
    {
        SetHealth(NewValue);
    }
}
```

*(注：UE5 还提供 `PreAttributeBaseChange(Attribute, NewValue)` 专门在改 `BaseValue` 前钳位，但结算伤害与触发死亡仍应统一放在 `PostGameplayEffectExecute` 中，因为只有这里拿得到完整的 `FGameplayEffectModCallbackData` 上下文。)*

---

## 4. Meta Attribute（元属性）模式：战斗系统的标准答案

很多初学者写伤害 GE 时，会直接让 GE 去减目标的 `Health`。一旦加上“护盾优先抵扣伤害”“护甲减伤”“无敌帧免伤”“击杀者加经验”“给攻击者飘伤害数字”，直接减 `Health` 立刻捉襟见肘。

GAS 工业界标准解法是引入 **Meta Attribute（元属性）**，最典型的就是 **`IncomingDamage`（待结算伤害）**：

- **本质**：它也是 `AttributeSet` 里的一个 `FGameplayAttributeData`，但它是**临时的“中转信箱”**，**不开启网络复制**（只在服务器计算完立刻清零）。
- **数据流**：

```text
各种伤害来源（火球 / 普攻 / 流血 DOT / 坠落伤害）
        │  全部只往目标的 IncomingDamage 做 Additive（正数累加）
        ▼
PostGameplayEffectExecute() 统一拦截 Data.EvaluatedData.Attribute == GetIncomingDamageAttribute()
        │
        ├─ 1. 取出 LocalDamage = GetIncomingDamage()，立刻 SetIncomingDamage(0.0f) 清空信箱
        ├─ 2. 若有护盾，先扣 Shield，剩余伤害再扣 Health
        ├─ 3. SetHealth(FMath::Clamp(GetHealth() - RemainingDamage, 0.0f, GetMaxHealth()))
        ├─ 4. 派发受击事件 / 给施法者发伤害飘字（从 Data.EffectSpec.GetContext() 拿攻击者）
        └─ 5. 若 Health <= 0.0f，触发死亡流程
```

看一段极简、完整的元属性结算实现：

```cpp
// MyAttributeSet.cpp
#include "MyAttributeSet.h"
#include "GameplayEffectExtension.h" // FGameplayEffectModCallbackData 所在头文件

void UMyAttributeSet::PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue)
{
    Super::PreAttributeChange(Attribute, NewValue);

    // 只做纯粹的数值范围钳位，绝不在此触发游戏事件或死亡逻辑
    if (Attribute == GetHealthAttribute())
    {
        NewValue = FMath::Clamp(NewValue, 0.0f, GetMaxHealth());
    }
    else if (Attribute == GetManaAttribute())
    {
        NewValue = FMath::Clamp(NewValue, 0.0f, GetMaxMana());
    }
}

void UMyAttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
{
    Super::PostGameplayEffectExecute(Data);

    // 1. 拦截元属性 IncomingDamage：集中结算伤害（仅服务器运行，元属性不复制）
    if (Data.EvaluatedData.Attribute == GetIncomingDamageAttribute())
    {
        const float LocalDamage = GetIncomingDamage();
        SetIncomingDamage(0.0f); // 取出后立刻清零，避免影响下次结算

        if (LocalDamage > 0.0f)
        {
            const float NewHealth = FMath::Clamp(GetHealth() - LocalDamage, 0.0f, GetMaxHealth());
            SetHealth(NewHealth);

            // 可以通过 Data.EffectSpec.GetContext().GetEffectCauser() 拿到攻击来源
            if (NewHealth <= 0.0f)
            {
                // 通知 AvatarActor 处理死亡（第 14 章完整接入）
                UE_LOG(LogTemp, Log, TEXT("角色生命值归零，触发死亡结算"));
            }
        }
    }
    // 2. 直接修改 Health（如治疗 GE）时，再次钳位 BaseValue 防止溢出
    else if (Data.EvaluatedData.Attribute == GetHealthAttribute())
    {
        SetHealth(FMath::Clamp(GetHealth(), 0.0f, GetMaxHealth()));
    }
    else if (Data.EvaluatedData.Attribute == GetManaAttribute())
    {
        SetMana(FMath::Clamp(GetMana(), 0.0f, GetMaxMana()));
    }
}
```

Meta Attribute 最大的好处是**单一收口**：不管全游戏有多少种伤害技能和地形陷阱，最终都会汇聚到 `PostGameplayEffectExecute` 这十几行代码里统一走护盾、扣血、受击反馈和死亡判定，绝不漏算，也天然避免“客户端直接算扣血”的外挂隐患。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] `FGameplayAttributeData` 里的 `BaseValue` 和 `CurrentValue` 有什么区别？分别由哪类 GE 修改？
- [ ] 为什么 AttributeSet 注册网络复制时必须使用 `DOREPLIFETIME_CONDITION_NOTIFY(..., REPNOTIFY_Always)` 而不是默认的 `REPNOTIFY_OnChanged`？
- [ ] 只在 `PreAttributeChange` 里对 `Health` 做 `Clamp`，不在 `PostGameplayEffectExecute` 里再 `SetHealth(Clamp(...))`，会导致什么经典 Bug？为什么死亡逻辑不能写在 `PreAttributeChange` 里？
- [ ] 什么是 Meta Attribute（元属性）？为什么 `IncomingDamage` 不应该开启网络复制？
