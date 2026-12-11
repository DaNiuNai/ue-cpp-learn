# 11.2 Blackboard、AIController 与视觉感知

行为树只是“静态的决策流程图资产”，要让关卡里的怪物真正动起来、看得见玩家、记得住目标，必须把五个零件接在一起：**`ACharacter`（身体）← `AAIController`（大脑）↔ `UBlackboardComponent`（记忆）+ `UAIPerceptionComponent`（感官）+ `NavMesh`（地图）**。

这一节把这套完整链路在 C++ 里从头接通，并拆掉新手 99% 会踩中的两个大坑：`AutoPossessAI` 默认值坑和视觉感知阵营坑。

---

## 1. 模块依赖（`Build.cs`）

AI 相关的头文件分散在 `AIModule`、`GameplayTasks` 和 `NavigationSystem` 三个模块里。因为你的自定义 AIController 头文件需要直接 `#include "AIController.h"`，请把它们加入 `<ProjectName>.Build.cs` 的 `PublicDependencyModuleNames`：

```csharp
// MyGame.Build.cs
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "InputCore",
    "AIModule",          // AAIController、行为树、黑板、AI 感知
    "GameplayTasks",     // 行为树任务底层依赖，不加常在链接阶段报 LNK2019
    "NavigationSystem"   // UNavigationSystemV1 与寻路查询
});
```

---

## 2. AI 架构如何串联？

```text
ACharacter (身体：胶囊体、模型、CharacterMovement)
   │  配置 AIControllerClass + AutoPossessAI
   ▼ 被引擎自动控制（Possess）
AAIController (大脑：仅存在于服务器/单机)
   ├── UBehaviorTreeComponent  ← 执行 BT 资产（由 RunBehaviorTree 自动创建启动）
   ├── UBlackboardComponent    ← 存 Key-Value 记忆（由 RunBehaviorTree 按 BT 绑定的 BB 资产初始化）
   └── UAIPerceptionComponent  ← 听觉/视觉/受击感知，触发回调把目标写进黑板
```

### 身体端（`ACharacter`）必须注意的一个默认值坑

在 `APawn` 基类中，`AutoPossessAI` 的默认值是 **`EAutoPossessAI::PlacedInWorld`**！

- 手动拖进关卡的怪物：正常分配 `AIControllerClass`，正常行动。
- 运行时用 **`GetWorld()->SpawnActor<AEnemyCharacter>(...)`** 刷出来的怪物：**不会生成 AIController，站在原地当木头人！**

因此，敌人角色构造函数中务必明确改掉它：

```cpp
// EnemyCharacter.cpp（构造函数片段）
AEnemyCharacter::AEnemyCharacter()
{
    AIControllerClass = AEnemyAIController::StaticClass();
    // ✅ 无论手动摆在关卡里，还是运行时 SpawnActor 生成，都会自动分配 AIController
    AutoPossessAI = EAutoPossessAI::PlacedInWorldOrSpawned;
}
```

---

## 3. `AAIController` 启动行为树与操作黑板

启动行为树的标准时机是重写 **`OnPossess(APawn* InPawn)`**（而不是 `BeginPlay()`——因为 `BeginPlay` 时控制器未必已经附身到 Pawn，且重新附身新 Pawn 时不会再走 `BeginPlay`）：

```cpp
void AEnemyAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);

    if (IsValid(BehaviorTreeAsset))
    {
        // 自动根据 BT 资产关联的 BlackboardData 创建并初始化 UBlackboardComponent，然后运行树
        RunBehaviorTree(BehaviorTreeAsset);

        // 必须在 RunBehaviorTree 之后才能安全拿到 GetBlackboardComponent()
        if (UBlackboardComponent* BB = GetBlackboardComponent())
        {
            BB->SetValueAsVector(TEXT("HomeLocation"), InPawn->GetActorLocation());
        }
    }
}
```

### C++ 读写 `UBlackboardComponent` 速查

| 操作 | API 写法 | 注意事项 |
| :--- | :--- | :--- |
| 写 Object | `BB->SetValueAsObject(TEXT("TargetActor"), Target)` | 编辑器中该 Key 的 `Base Class` 需设为 `Actor` 或对应父类 |
| 写 Vector / Bool / Float | `BB->SetValueAsVector(...)` / `SetValueAsBool(...)` / `SetValueAsFloat(...)` | 键名区分大小写，必须与 Blackboard 资产一致 |
| 读 Object | `Cast<AActor>(BB->GetValueAsObject(TEXT("TargetActor")))` | 返回 `UObject*`，需 `Cast` 并用 `IsValid()` 校验 |
| 清空键值 | `BB->ClearValue(TEXT("TargetActor"))` | 触发监听该键的 `Blackboard` Decorator（如 `Is Set` 变假） |
| 校验 Key 是否存在 | `BB->GetKeyID(KeyName) != FBlackboard::InvalidKey` | `IsValidKey()` 接收的是 `FBlackboard::FKey`（数字 ID），不是 `FName` |

> 在 `UBlackboardComponent` 中，传了不存在的 Key 名并不会让编辑器直接 Assert 崩溃，而是会静默失败并返回默认值（`nullptr`/`false`/`0`），排查起来非常隐蔽——因此下一节在自定义 Task/Service 中我们会改用 `FBlackboardKeySelector` 彻底杜绝硬编码键名。

### 编辑器实操：创建 Blackboard、Behavior Tree 与联调

1. **创建黑板（`Blackboard`）**：在 **Content Drawer** 空白处右键 → **`Artificial Intelligence → Blackboard`**；双击打开后点左上角 **`New Key`** 添加 `Object` / `Vector` / `Bool` 键。**避坑必改**：选 `Object` 键（如 `TargetActor`）时，务必在右侧展开 **`Key Type → Base Class`** 改成 **`Actor`**！否则行为树的 `Move To` 和 C++ `FBlackboardKeySelector` 都过滤不到这个键。
2. **创建行为树（`Behavior Tree`）**：Content Drawer 右键 → **`Artificial Intelligence → Behavior Tree`**，双击打开后在右侧 Details 面板确认 **`Blackboard Asset`** 已选上刚建好的黑板。
3. **节点连线与挂条件/服务**：从顶部 **`Root`** 节点底边往下拖拽，松手选择 `Selector` / `Sequence` 或你的自定义 `Task`；需要挂条件或定时服务时，直接**右键对应 Composite（`Selector`/`Sequence`）节点 → `Add Decorator...` / `Add Service...`**。
4. **运行时实时透视 AI 状态**：点 Play 运行后，把准星对准 AI 并按键盘 **`'`（单引号 / 撇号键）** 打开 **Gameplay Debugger**，按小键盘 **`0`～`4`** 可随时开关 NavMesh / AI / 行为树与黑板值 / 感知视野（绿/红扇形与标记）调试视图。

---

## 4. `UAIPerceptionComponent` 视觉感知实战

比起在 `Tick` 里自己写夹角点乘 + 射线检测判断“能不能看到玩家”，UE 原生的 `UAIPerceptionComponent` 支持视觉、听觉、受击感知，并且内置了高效的分帧检测和视线遮挡检查。

### 头号新手踩坑：`DetectionByAffiliation` 阵营过滤！

无数新手配完 `UAISenseConfig_Sight`、把视野半径调成 5000cm，玩家贴脸跳舞，AI 依然视而不见。原因 99% 是这一行没写：

```cpp
// ❌ 踩坑：只设了半径和视角，没管 DetectionByAffiliation
// UE 默认把所有未实现 IGenericTeamAgentInterface 的 Actor（包括你的玩家和怪物）全归类为 Neutral（中立）！
// 而 bDetectNeutrals 默认是 false → AI 把所有中立生物当空气，谁也看不见！

// ✅ 必须显式打开 bDetectNeutrals（在实现完整阵营接口前，建议把需要的阵营全勾上）
SightConfig->DetectionByAffiliation.bDetectEnemies = true;
SightConfig->DetectionByAffiliation.bDetectNeutrals = true;
SightConfig->DetectionByAffiliation.bDetectFriendlies = false;
```

### 完整的 `AEnemyAIController` 实现（行为树 + 视觉感知写黑板）

```cpp
// EnemyAIController.h
#pragma once

#include "CoreMinimal.h"
#include "AIController.h"
#include "Perception/AIPerceptionTypes.h"  // FAIStimulus 完整定义，用作 UFUNCTION 参数必须包含
#include "EnemyAIController.generated.h"

class UBehaviorTree;
class UAIPerceptionComponent;
class UAISenseConfig_Sight;

UCLASS()
class MYGAME_API AEnemyAIController : public AAIController
{
    GENERATED_BODY()

public:
    AEnemyAIController();

protected:
    virtual void BeginPlay() override;
    virtual void OnPossess(APawn* InPawn) override;

    UPROPERTY(EditDefaultsOnly, Category = "AI")
    TObjectPtr<UBehaviorTree> BehaviorTreeAsset;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "AI|Perception")
    TObjectPtr<UAIPerceptionComponent> AIPerceptionComp;

    UPROPERTY()
    TObjectPtr<UAISenseConfig_Sight> SightConfig;

    UFUNCTION()
    void HandleTargetPerceptionUpdated(AActor* Actor, FAIStimulus Stimulus);
};
```

```cpp
// EnemyAIController.cpp
#include "EnemyAIController.h"
#include "BehaviorTree/BehaviorTree.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "Perception/AIPerceptionComponent.h"
#include "Perception/AISenseConfig_Sight.h"
#include "Perception/AISense_Sight.h"
#include "GameFramework/Character.h"

AEnemyAIController::AEnemyAIController()
{
    AIPerceptionComp = CreateDefaultSubobject<UAIPerceptionComponent>(TEXT("AIPerceptionComp"));
    // 注册给基类 AAIController，让 Gameplay Debugger 等引擎工具能识别到这个感知组件
    SetPerceptionComponent(*AIPerceptionComp);

    SightConfig = CreateDefaultSubobject<UAISenseConfig_Sight>(TEXT("SightConfig"));
    SightConfig->SightRadius = 1500.0f;                 // 15 米内能发现目标
    SightConfig->LoseSightRadius = 2000.0f;             // 超过 20 米才丢失（比发现半径大，防止边界反复横跳）
    SightConfig->PeripheralVisionAngleDegrees = 65.0f;  // 单侧半角 65°（总视野扇形 130°）
    SightConfig->SetMaxAge(5.0f);                       // 刺激信息最长保留 5 秒

    // 关键：未配置 IGenericTeamAgentInterface 时玩家属于 Neutral，不开启此项什么都看不见
    SightConfig->DetectionByAffiliation.bDetectEnemies = true;
    SightConfig->DetectionByAffiliation.bDetectNeutrals = true;
    SightConfig->DetectionByAffiliation.bDetectFriendlies = false;

    AIPerceptionComp->ConfigureSense(*SightConfig);
    AIPerceptionComp->SetDominantSense(UAISense_Sight::StaticClass());
}

void AEnemyAIController::BeginPlay()
{
    Super::BeginPlay();

    // 在 BeginPlay 绑定动态委托，避免蓝图 CDO 序列化脏数据
    if (IsValid(AIPerceptionComp))
    {
        AIPerceptionComp->OnTargetPerceptionUpdated.AddDynamic(
            this, &AEnemyAIController::HandleTargetPerceptionUpdated);
    }
}

void AEnemyAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);

    if (IsValid(BehaviorTreeAsset))
    {
        RunBehaviorTree(BehaviorTreeAsset);

        if (UBlackboardComponent* BB = GetBlackboardComponent())
        {
            BB->SetValueAsVector(TEXT("HomeLocation"), InPawn->GetActorLocation());
        }
    }
}

void AEnemyAIController::HandleTargetPerceptionUpdated(AActor* Actor, FAIStimulus Stimulus)
{
    UBlackboardComponent* BB = GetBlackboardComponent();
    if (!IsValid(BB) || !IsValid(Actor))
    {
        return;
    }

    // 只追踪玩家控制的 Pawn，避免怪物把其他怪物当成敌人
    APawn* SensedPawn = Cast<APawn>(Actor);
    if (!IsValid(SensedPawn) || !SensedPawn->IsPlayerControlled())
    {
        return;
    }

    if (Stimulus.WasSuccessfullySensed())
    {
        BB->SetValueAsObject(TEXT("TargetActor"), SensedPawn);
        BB->SetValueAsVector(TEXT("LastKnownLocation"), Stimulus.StimulusLocation);
    }
    else
    {
        // 视野丢失：记录最后目击点并清空目标，触发行为树 Decorator 中断追击
        BB->SetValueAsVector(TEXT("LastKnownLocation"), Stimulus.StimulusLocation);
        BB->ClearValue(TEXT("TargetActor"));
    }
}
```

> **为什么普通玩家不用额外加组件就能被看到？**
> UE 的视觉感知系统默认开启 `bAutoRegisterAllPawnsAsSources = true`，所有 `APawn`（含 `ACharacter`）都会自动向视觉系统注册为刺激源。如果你想让一个非 Pawn 的普通 Actor（如响铃、诱饵箱）也能被感知到，给它挂一个 `UAIPerceptionStimuliSourceComponent` 并注册对应 Sense 即可。

---

## 5. NavMesh 导航网格配置

有了行为树和目标坐标，行为树里的 `Move To` 节点仍然可能一步不动、瞬间返回 `Failed`——最常见的原因是场景里**没铺导航网格（NavMesh）**。先用一张 3D 白模关卡图看清绿色 `NavMesh`、障碍物安全边距、AI 双层视觉感知扇形（`SightRadius` / `LoseSightRadius`）与绕障寻路路径之间的关系：

![UE5 AI 空间示意：NavMesh 导航网格与视觉感知（AI Perception）](../assets/images/11-ai-navmesh-perception.webp)

编辑器配置只需 3 步：

1. 点击视口上方工具栏的 **`+`（Quickly Add to the Project）→ `Volumes → NavMeshBoundsVolume`**，拖进关卡。
2. 选中体积框后按 **`R`** 键切换到缩放模式，拉大盒子使其**完全包裹地面和障碍物**（需要平移可按 `W` 键）。
3. 在 3D 视口中按下键盘 **`P`** 键，地面亮起**绿色区域**即代表 AI 可以正常寻路行走（障碍物周围会自动挖空；再按一次 **`P`** 可隐藏显示）。

> **排查技巧**：如果按 `P` 键没看到绿色，检查：① Volume 的 Z 轴高度是否完全包裹了地面（不要只贴在地面上方）；② 地面静态网格是否有碰撞；③ 如果关卡有可移动的门或动态障碍物，在 **Edit → Project Settings → Engine → Navigation Mesh → Runtime → Runtime Generation** 改为 `Dynamic`（动态实时重建，否则默认静态烘焙不会响应物体移动）。

---

## 自测检查

合上页面，确认你能准确回答下面 4 个问题：

- [ ] 为什么手动拖进关卡的怪物能正常运行行为树，但用 `SpawnActor` 动态生成的怪物却站在原地不动？怎么修？
- [ ] 在 `AAIController` 里，为什么推荐在 `OnPossess()` 而不是 `BeginPlay()` 调用 `RunBehaviorTree()`？
- [ ] 配置完 `UAISenseConfig_Sight` 后，玩家就站在 AI 正前方，为什么 `OnTargetPerceptionUpdated` 一次也不触发？
- [ ] `Move To` 节点在行为树里瞬间返回 `Failed`，在编辑器视口按哪个快捷键可以立刻排查导航网格是否覆盖成功？
