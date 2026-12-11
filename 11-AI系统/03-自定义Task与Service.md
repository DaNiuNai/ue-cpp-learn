# 11.3 自定义 Task、Service 与节点实例陷阱

UE 内置的 `Move To` 和 `Wait` 能解决基础寻路，但具体到业务——比如“在 NavMesh 上找个可达的巡逻点”“蓄力 1.5 秒释放技能”“每隔 0.25 秒检查目标是否在攻击范围内”——就必须用 C++ 编写自定义的 **`UBTTaskNode`** 和 **`UBTService`**。

写自定义行为树节点有两个让 C++ 新手几乎必踩的深坑：**异步任务忘记调用 `FinishLatentTask` 导致行为树永久卡死**，以及**所有 AI 默认共享同一个节点实例导致成员变量互相污染**。这一节一次把它们彻底解决。

---

## 1. 极高频严重踩坑：行为树节点默认是全局共享的！

**先记死这条规则**：在 UE5 中，`UBTTaskNode`、`UBTService`、`UBTDecorator` 的 **`bCreateNodeInstance` 默认为 `false`**。

这意味着，如果关卡里有 20 只哥布林都在跑 `BT_Goblin` 这棵行为树，引擎**不会**为每只哥布林创建 20 个 `UBTTask_ChargeSkill` 对象——**所有 20 只哥布林共用内存里同一个节点对象**！

```cpp
// ❌ 灾难写法：在默认共享的 UBTTaskNode 中用普通成员变量保存每个 AI 独有的运行时状态！
UCLASS()
class UBTTask_BadWait : public UBTTaskNode
{
    GENERATED_BODY()

private:
    float ElapsedTime = 0.0f;           // 20 只怪同时 ++ElapsedTime，互相踩爆！
    TObjectPtr<AActor> CachedTarget;    // 怪 A 刚存完目标，怪 B 进来立刻覆盖掉！
};
```

> **什么时候可以用普通成员变量？** 只有那些**只读配置参数**（例如 `UPROPERTY(EditAnywhere) float ChargeDuration = 1.5f;` 或 `FBlackboardKeySelector`）可以放成员变量，因为它们对所有使用该节点的 AI 是一样的。

### 两种正规解法

#### 解法 1（官方推荐，零额外 UObject 开销）：`NodeMemory`

行为树组件（`UBehaviorTreeComponent`）会为每个 AI 维护一块连续的原始字节缓冲（`uint8* NodeMemory`），按节点声明的大小自动切片分配给每只 AI 独立使用。

只需两步：
1. 定义一个**普通 C++ 结构体**（**不需要也不应该加 `USTRUCT()`**；里面只放纯值类型或 `TWeakObjectPtr<T>`，**绝不能放需要 GC 追踪的 `UObject*` 强引用**，因为 GC 扫描不到裸字节块）；
2. 重写 `GetInstanceMemorySize()` 返回 `sizeof(FMyMemory)`，在 `ExecuteTask` / `TickTask` 里用 `CastInstanceNodeMemory<FMyMemory>(NodeMemory)` 取出当前这只 AI 专属的那份数据。

> **必记细节**：`NodeMemory` 会在同一个 AI 多次进入该节点时反复复用，**不会在每次 `ExecuteTask` 自动清零**，所以必须在 `ExecuteTask` 开头显式初始化所有字段！

#### 解法 2（简单场景 / 需绑定动态委托时）：开启独立实例化

如果你必须在节点里给某个外部事件做 `AddDynamic(this, ...)`（需要每个 AI 有独立 `this` 指针），或者逻辑复杂不方便放 POD 结构体，可以在构造函数中设置：

```cpp
UBTTask_PlaySkill::UBTTask_PlaySkill()
{
    bCreateNodeInstance = true;  // 引擎为每个运行的 AI 单独 NewObject 一份节点实例
}
```

代价是每只 AI 都会多分配一个 UObject（增加少量内存与 GC 开销），低频或少量 AI 完全无压力，大集群刷怪则优先选 `NodeMemory`。

---

## 2. 告别硬编码：`FBlackboardKeySelector`

在上一节里我们用 `TEXT("TargetActor")` 读写黑板，一旦策划在 Blackboard 资产里把键改名为 `EnemyActor`，C++ 代码不会报错，但游戏里 AI 会悄无声息地失效。

在自定义 Task 和 Service 中，**永远使用 `FBlackboardKeySelector`**，让策划在行为树节点的 Details 面板里用下拉菜单选择黑板键：

1. 头文件中声明 `UPROPERTY(EditAnywhere, Category = "Blackboard") FBlackboardKeySelector TargetActorKey;`。
2. 构造函数里添加类型过滤器（下拉菜单只显示对应类型的键，杜绝选错类型）：
   - `AddObjectFilter(this, GET_MEMBER_NAME_CHECKED(ClassName, KeyVar), AActor::StaticClass());`
   - `AddVectorFilter(this, GET_MEMBER_NAME_CHECKED(ClassName, KeyVar));`
   - `AddBoolFilter(this, GET_MEMBER_NAME_CHECKED(ClassName, KeyVar));`
   - `AddFloatFilter(...)` / `AddIntFilter(...)`
3. 若直接继承 `UBTTaskNode` 或 `UBTService`（而非带单键的 `UBTTask_BlackboardBase`），重写 `InitializeFromAsset(UBehaviorTree& Asset)` 调用 `KeyVar.ResolveSelectedKey(*BBAsset)` 完成键 ID 解析。

---

## 3. 自定义 `UBTTaskNode`：同步任务与异步任务

`ExecuteTask` 的返回值是 `EBTNodeResult::Type`（命名空间枚举，不是 `enum class`）：

- `EBTNodeResult::Succeeded` / `Failed`：当帧结束，行为树立即流转下一个节点。
- `EBTNodeResult::InProgress`：任务挂起持续运行（如蓄力、等待动画、移动）。
  - 如果需要每帧推进进度，构造函数里设 **`bNotifyTick = true;`** 并重写 `TickTask`。
  - **任务完成时必须调用 `FinishLatentTask(OwnerComp, EBTNodeResult::Succeeded)`（或 `Failed`）**！漏调这一句，行为树会永远僵死在这个节点上。（注意：纯 C++ 基类 `UBTTaskNode` 用的是 `FinishLatentTask`，不要和蓝图基类 `UBTTask_BlueprintBase` 的 `FinishExecute` 搞混。）
  - 如果该异步任务可能被高优先级 Decorator 打断，重写 `AbortTask(...)` 清理现场（停止蒙太奇/特效）并返回 `EBTNodeResult::Aborted`。

下面用一个带蓄力计时的自定义异步 Task，同时演示 **`NodeMemory` + `bNotifyTick` + `FinishLatentTask` + `AbortTask` + `FBlackboardKeySelector`**：

```cpp
// BTTask_ChargeAttack.h
#pragma once

#include "CoreMinimal.h"
#include "BehaviorTree/BTTaskNode.h"
#include "BTTask_ChargeAttack.generated.h"

// 每个 AI 独立的运行时内存块（纯 C++ 结构体，不加 USTRUCT，禁止放 UObject 裸强引用）
struct FBTChargeAttackMemory
{
    float RemainingTime = 0.0f;
};

UCLASS()
class MYGAME_API UBTTask_ChargeAttack : public UBTTaskNode
{
    GENERATED_BODY()

public:
    UBTTask_ChargeAttack();

    virtual uint16 GetInstanceMemorySize() const override { return sizeof(FBTChargeAttackMemory); }
    virtual void InitializeFromAsset(UBehaviorTree& Asset) override;

    virtual EBTNodeResult::Type ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) override;
    virtual void TickTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds) override;
    virtual EBTNodeResult::Type AbortTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) override;

protected:
    // 只读配置参数，所有 AI 共享安全
    UPROPERTY(EditAnywhere, Category = "Attack", meta = (ClampMin = "0.1"))
    float ChargeDuration = 1.2f;

    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector TargetActorKey;
};
```

```cpp
// BTTask_ChargeAttack.cpp
#include "BTTask_ChargeAttack.h"
#include "AIController.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "BehaviorTree/BlackboardData.h"

UBTTask_ChargeAttack::UBTTask_ChargeAttack()
{
    NodeName = TEXT("蓄力攻击");
    bNotifyTick = true;  // 必须开启，TickTask 才会被调用

    TargetActorKey.AddObjectFilter(
        this,
        GET_MEMBER_NAME_CHECKED(UBTTask_ChargeAttack, TargetActorKey),
        AActor::StaticClass());
}

void UBTTask_ChargeAttack::InitializeFromAsset(UBehaviorTree& Asset)
{
    Super::InitializeFromAsset(Asset);

    if (const UBlackboardData* BBAsset = GetBlackboardAsset())
    {
        TargetActorKey.ResolveSelectedKey(*BBAsset);
    }
}

EBTNodeResult::Type UBTTask_ChargeAttack::ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
    const UBlackboardComponent* BB = OwnerComp.GetBlackboardComponent();
    AActor* Target = BB ? Cast<AActor>(BB->GetValueAsObject(TargetActorKey.SelectedKeyName)) : nullptr;
    if (!IsValid(Target))
    {
        return EBTNodeResult::Failed;
    }

    // 每次进入都必须手动初始化 NodeMemory（内存会被同一 AI 反复复用）
    FBTChargeAttackMemory* Memory = CastInstanceNodeMemory<FBTChargeAttackMemory>(NodeMemory);
    Memory->RemainingTime = ChargeDuration;

    UE_LOG(LogTemp, Log, TEXT("开始蓄力 %.1f 秒，目标：%s"), ChargeDuration, *Target->GetName());
    return EBTNodeResult::InProgress;
}

void UBTTask_ChargeAttack::TickTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds)
{
    FBTChargeAttackMemory* Memory = CastInstanceNodeMemory<FBTChargeAttackMemory>(NodeMemory);
    Memory->RemainingTime -= DeltaSeconds;

    if (Memory->RemainingTime <= 0.0f)
    {
        UE_LOG(LogTemp, Log, TEXT("蓄力完成，挥刀结算伤害！"));
        // 关键：异步任务结束必须通知行为树，否则永久卡死在此节点
        FinishLatentTask(OwnerComp, EBTNodeResult::Succeeded);
    }
}

EBTNodeResult::Type UBTTask_ChargeAttack::AbortTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
    // 高优先级分支打断蓄力时在此清理（例如停止蓄力粒子或动画蒙太奇）
    UE_LOG(LogTemp, Log, TEXT("蓄力被高优先级分支打断"));
    return EBTNodeResult::Aborted;
}
```

---

## 4. 自定义 `UBTService`：按间隔刷新黑板数据

Service 继承自 `UBTService`，重写 **`TickNode`**，在所挂载的分支激活时每隔 `Interval` 秒自动执行一次。

下面是一个检查目标是否在攻击范围内并写回 Bool 黑板键的 Service：

```cpp
// BTService_CheckAttackRange.h
#pragma once

#include "CoreMinimal.h"
#include "BehaviorTree/BTService.h"
#include "BTService_CheckAttackRange.generated.h"

UCLASS()
class MYGAME_API UBTService_CheckAttackRange : public UBTService
{
    GENERATED_BODY()

public:
    UBTService_CheckAttackRange();

    virtual void InitializeFromAsset(UBehaviorTree& Asset) override;

protected:
    virtual void TickNode(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds) override;

    UPROPERTY(EditAnywhere, Category = "Combat")
    float AttackRange = 220.0f;

    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector TargetActorKey;

    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector InAttackRangeKey;
};
```

```cpp
// BTService_CheckAttackRange.cpp
#include "BTService_CheckAttackRange.h"
#include "AIController.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "BehaviorTree/BlackboardData.h"

UBTService_CheckAttackRange::UBTService_CheckAttackRange()
{
    NodeName = TEXT("检测攻击范围");
    Interval = 0.25f;         // 每 0.25 秒检查一次，比每帧 Tick 省大量 CPU
    RandomDeviation = 0.05f;  // 加随机抖动，避免 50 只怪在同一帧集中计算造成卡顿

    TargetActorKey.AddObjectFilter(
        this, GET_MEMBER_NAME_CHECKED(UBTService_CheckAttackRange, TargetActorKey), AActor::StaticClass());
    InAttackRangeKey.AddBoolFilter(
        this, GET_MEMBER_NAME_CHECKED(UBTService_CheckAttackRange, InAttackRangeKey));
}

void UBTService_CheckAttackRange::InitializeFromAsset(UBehaviorTree& Asset)
{
    Super::InitializeFromAsset(Asset);

    if (const UBlackboardData* BBAsset = GetBlackboardAsset())
    {
        TargetActorKey.ResolveSelectedKey(*BBAsset);
        InAttackRangeKey.ResolveSelectedKey(*BBAsset);
    }
}

void UBTService_CheckAttackRange::TickNode(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds)
{
    Super::TickNode(OwnerComp, NodeMemory, DeltaSeconds);

    UBlackboardComponent* BB = OwnerComp.GetBlackboardComponent();
    AAIController* AICon = OwnerComp.GetAIOwner();
    APawn* ControlledPawn = AICon ? AICon->GetPawn() : nullptr;
    if (!IsValid(BB) || !IsValid(ControlledPawn))
    {
        return;
    }

    const AActor* Target = Cast<AActor>(BB->GetValueAsObject(TargetActorKey.SelectedKeyName));
    if (!IsValid(Target))
    {
        BB->SetValueAsBool(InAttackRangeKey.SelectedKeyName, false);
        return;
    }

    // 用 DistSquared 避开开方运算
    const float DistSq = FVector::DistSquared(ControlledPawn->GetActorLocation(), Target->GetActorLocation());
    const bool bInRange = DistSq <= FMath::Square(AttackRange);
    BB->SetValueAsBool(InAttackRangeKey.SelectedKeyName, bInRange);
}
```

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] 为什么不能直接在 `UBTTaskNode` 里用普通成员变量保存每个 AI 各自的倒计时或中间状态？写出两种正规解决方案及适用场景。
- [ ] `NodeMemory` 结构体为什么不能加 `USTRUCT()`，也不能在里面存放需要 GC 管理的 `UObject*` 强引用？每次进入 `ExecuteTask` 时还需要注意什么？
- [ ] 当 `ExecuteTask` 返回 `EBTNodeResult::InProgress` 时，如果漏掉 `FinishLatentTask(...)` 或漏设 `bNotifyTick = true`，分别会发生什么？
- [ ] 为什么推荐用 `FBlackboardKeySelector` 配合 `AddObjectFilter` / `AddVectorFilter`，而不是在代码里直接写 `TEXT("TargetActor")`？
