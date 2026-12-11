# 4.2 Component 组件体系

如果说 `AActor` 是场景里的骨架容器，那 `Component` 就是插在容器上的功能模块。UE5 几乎所有的玩法功能——渲染、碰撞、移动、音效、相机、血量、背包——都是通过组件拼装出来的，而不是靠无限拉长 `AActor` 的继承链。

这一节讲清四件事：**组合优于继承的组件层级、构造期挂载的硬性规矩、运行时动态加组件的必踩坑、以及组件属性为什么必须用 `VisibleAnywhere`。**

---

## 1. 组合优于继承：三大组件层级

假设你要做一扇能掉血、能被破坏的门，又想做一个能掉血、能爆炸的油桶。如果靠继承，你很快会陷入“门和油桶怎么共享血量逻辑”的困境。UE 的解法是**组合**：把血量做成独立的 `UHealthComponent`，门和油桶各自挂一个即可。

UE 的组件按能力分为三个清晰层级：

```text
UObject
└── UActorComponent                 ← 第 1 层：纯逻辑组件（无 Transform，不进场景层级树）
    │                                 例：UProjectileMovementComponent / UCharacterMovementComponent / 自定义 UHealthComponent
    └── USceneComponent             ← 第 2 层：带 Transform，可挂载子组件形成父子层级（不可渲染、无碰撞）
        │                             例：USpringArmComponent / UCameraComponent / UAudioComponent / UChildActorComponent
        └── UPrimitiveComponent     ← 第 3 层：可渲染和/或可碰撞的几何图元组件
                                      例：UStaticMeshComponent / USkeletalMeshComponent / USphereComponent / UBoxComponent / UCapsuleComponent
```

选型时记住两条铁律：

1. **只需要跑逻辑、不关心空间位置**（血量、背包、Buff 管理、移动解算）：继承 `UActorComponent`，不要无故继承 `USceneComponent` 白白增加 Transform 更新开销。
2. **需要有空间位置、或要作为其他组件的父挂点**（炮口定位点、弹簧臂、音源）：用 `USceneComponent`；需要画出来或做碰撞检测才用 `UPrimitiveComponent` 子类。

| 对比维度 | `UActorComponent` | `USceneComponent` | `UPrimitiveComponent` |
| :--- | :--- | :--- | :--- |
| 空间位置 (Transform) | 无 | 有（相对/世界） | 有 |
| 能否作为 `RootComponent` | ❌ 不能 | ✅ 可以 | ✅ 可以 |
| 能否 `SetupAttachment` | ❌ 不需要也不能 | ✅ 可以 | ✅ 可以 |
| 渲染与物理碰撞 | 无 | 无 | ✅ 支持（Mesh/材质/碰撞通道/物理） |

### 自定义组件的两个易错细节

写自定义 `UActorComponent` 子类时，有两个和 `AActor` 不同的地方：

- 想让策划在蓝图编辑器的 `Add Component` 列表里手动添加你的组件，必须在 `UCLASS` 里加 `meta = (BlueprintSpawnableComponent)`。
- 组件的 Tick 不叫 `Tick()`，而是 `TickComponent(...)`，开关叫 `PrimaryComponentTick.bCanEverTick`（不需要每帧更新的逻辑组件同样要关掉）。

```cpp
// HealthComponent.h（关键片段）
UCLASS(ClassGroup = (Custom), meta = (BlueprintSpawnableComponent))
class MYGAME_API UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UHealthComponent();

protected:
    virtual void BeginPlay() override;
    // 如果不需要每帧更新，直接删掉 TickComponent 声明并把 bCanEverTick 设为 false
    virtual void TickComponent(float DeltaTime, ELevelTick TickType,
                               FActorComponentTickFunction* ThisTickFunction) override;
};
```

> 在组件内部获取所属 Actor 用 `AActor* Owner = GetOwner();`，使用前务必用 `IsValid(Owner)` 检查，避免 CDO 或脱管阶段空指针崩溃。

---

## 2. 构造期挂载：`CreateDefaultSubobject` 与 `SetupAttachment`

以常见的第三人称角色为例，先直观看看 `RootComponent`（根胶囊体）、`USkeletalMeshComponent`（骨骼网格）、`USpringArmComponent` + `UCameraComponent`（弹簧臂相机）以及武器枪口 `Socket`（插槽）在 3D 空间里的嵌套关系：

![ACharacter 组件层级与 Socket（插槽）立体示意](../assets/images/04-character-components-socket.webp)

大多数固定挂在 Actor 上的默认组件都在构造函数中创建并拼装层级：

```cpp
// TurretActor.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TurretActor.generated.h"

class USceneComponent;
class UStaticMeshComponent;
class USphereComponent;
class URotatingMovementComponent;

UCLASS()
class MYGAME_API ATurretActor : public AActor
{
    GENERATED_BODY()

public:
    ATurretActor();

private:
    // 注意：组件指针一律用 VisibleAnywhere + BlueprintReadOnly（原因见第 4 节）
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UStaticMeshComponent> BaseMesh;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UStaticMeshComponent> HeadMesh;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<USceneComponent> MuzzlePoint;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<USphereComponent> DetectionSphere;

    // 纯逻辑组件，同样用 CreateDefaultSubobject 创建，但不需要挂到场景树上
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<URotatingMovementComponent> RotatingComp;
};
```

```cpp
// TurretActor.cpp
#include "TurretActor.h"
#include "Components/SceneComponent.h"
#include "Components/StaticMeshComponent.h"
#include "Components/SphereComponent.h"
#include "GameFramework/RotatingMovementComponent.h"

ATurretActor::ATurretActor()
{
    PrimaryActorTick.bCanEverTick = false;

    // 1. 创建根组件并设为 RootComponent
    BaseMesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("BaseMesh"));
    SetRootComponent(BaseMesh);

    // 2. 创建子组件，并用 SetupAttachment 建立父子层级（支持传入插槽名 SocketName）
    HeadMesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("HeadMesh"));
    HeadMesh->SetupAttachment(BaseMesh);
    HeadMesh->SetRelativeLocation(FVector(0.0f, 0.0f, 80.0f));

    // 可选第二个参数：挂到静态网格体/骨骼网格体的 Socket 上；若该 Socket 不存在则退回组件原点
    MuzzlePoint = CreateDefaultSubobject<USceneComponent>(TEXT("MuzzlePoint"));
    MuzzlePoint->SetupAttachment(HeadMesh, TEXT("MuzzleSocket"));

    DetectionSphere = CreateDefaultSubobject<USphereComponent>(TEXT("DetectionSphere"));
    DetectionSphere->SetupAttachment(BaseMesh);
    DetectionSphere->SetSphereRadius(600.0f);

    // 3. 纯 UActorComponent 不调用 SetupAttachment
    RotatingComp = CreateDefaultSubobject<URotatingMovementComponent>(TEXT("RotatingComp"));
}
```

> **什么是 `Socket`（插槽），在哪里新建？**
> Socket 是钉在静态网格体或骨骼网格体资产上的**命名挂点**（自带相对位置与朝向，如枪口、角色右手、炮管前端），让代码或组件按名字直接吸附，无需硬算偏移坐标。新建步骤：在 Content Drawer 中**双击打开静态网格体（Static Mesh）资产** → 顶部菜单 **`Window → Socket Manager`** → 点击 **`Create Socket`** 并命名为 `MuzzleSocket` → 在 3D 视口中把它拖到炮口尖端（红轴 `+X` 对准开火方向）→ 按 `Ctrl + S` 保存资产（若是骨骼网格体，则在左侧 `Skeleton Tree` 右键目标骨骼选 **`Add Socket`**）。

### 构造期挂载的 3 条硬规矩

```cpp
// ❌ 坑 1：在构造函数里调用 AttachToComponent
// 构造期组件尚未注册进 UWorld，且可能处于 CDO 构造阶段，AttachToComponent 会触发警告甚至状态错乱
HeadMesh->AttachToComponent(BaseMesh, FAttachmentTransformRules::KeepRelativeTransform);

// ✅ 正确：构造期一律用 SetupAttachment；只有游戏运行期（BeginPlay 及以后）才用 AttachToComponent
HeadMesh->SetupAttachment(BaseMesh);

// ❌ 坑 2：同一个 Actor 内两个 CreateDefaultSubobject 传了相同的 FName
MeshA = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh"));
MeshB = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh")); // 同名冲突直接触发断言/崩溃！

// ❌ 坑 3：在构造函数之外（如 BeginPlay）调用 CreateDefaultSubobject
// CreateDefaultSubobject 仅允许在构造期使用，运行时调用直接触发 check 断言崩溃！
```

---

## 3. 运行时动态创建组件（极高频踩坑）

如果一个组件不是出生就有的（例如角色拾取装备后动态挂一个护盾网格、Boss 进入二阶段长出额外炮管），不能用 `CreateDefaultSubobject`，必须用 `NewObject<T>(this)`。

**但只调 `NewObject` 绝对不够！新手 90% 都会漏掉 `RegisterComponent()`：**

```cpp
// ❌ 经典翻车：只 NewObject 却忘记 RegisterComponent()
// 结果：对象确实创建了，但在场景里完全看不见、没有物理碰撞、不执行 BeginPlay 也不执行 TickComponent！
void ATurretActor::AddShieldWrong(UStaticMesh* ShieldMeshAsset)
{
    UStaticMeshComponent* Shield = NewObject<UStaticMeshComponent>(this);
    Shield->SetStaticMesh(ShieldMeshAsset);
    // 缺少 RegisterComponent() 和 AttachToComponent()，组件只是游离在内存里的半成品
}
```

**运行时动态创建组件的完整正确步骤**：

```cpp
// ✅ 正确：NewObject → 配置 → RegisterComponent → (若为 SceneComponent) AttachToComponent
UStaticMeshComponent* ATurretActor::AttachDynamicShield(UStaticMesh* ShieldMeshAsset)
{
    if (!IsValid(ShieldMeshAsset))
    {
        return nullptr;
    }

    // 1. 以当前 Actor 为 Outer 动态创建组件
    UStaticMeshComponent* ShieldComp = NewObject<UStaticMeshComponent>(this);
    if (!IsValid(ShieldComp))
    {
        return nullptr;
    }

    // 2. 配置基础属性
    ShieldComp->SetStaticMesh(ShieldMeshAsset);
    ShieldComp->SetCollisionEnabled(ECollisionEnabled::NoCollision);

    // 3. 必须注册到世界！这会创建渲染/物理状态、注册 Tick、把组件加入 Actor 的 OwnedComponents，
    //    并在 Actor 已经 BeginPlay 的情况下补调该组件的 BeginPlay()
    ShieldComp->RegisterComponent();

    // 4. 若是 USceneComponent 子类，挂到指定父组件或插槽上（运行期用 AttachToComponent，别用 SetupAttachment）
    ShieldComp->AttachToComponent(
        BaseMesh,
        FAttachmentTransformRules::SnapToTargetNotIncludingScale,
        TEXT("ShieldSocket")
    );

    // 若后续业务代码需要直接访问，记得存进类里带 UPROPERTY() 的 TObjectPtr 成员
    DynamicShieldMesh = ShieldComp;
    return ShieldComp;
}
```

关于 `FAttachmentTransformRules` 四个常用预设：

- `KeepRelativeTransform`：把当前坐标当作相对偏移保持不变。
- `KeepWorldTransform`：挂上去后尽量保持原来的世界位置不变（引擎自动反算相对偏移）。
- `SnapToTargetNotIncludingScale`：吸附到父组件/插槽的位置与旋转，但保留自己的缩放（装备挂点最常用）。
- `SnapToTargetIncludingScale`：位置、旋转、缩放全部对齐父挂点。

运行时不再需要该动态组件时，调用 `ShieldComp->DestroyComponent();`（会注销渲染/物理状态并标记待回收），**严禁 `delete`**。

---

## 4. 为什么组件成员用 `VisibleAnywhere`，而不是 `EditAnywhere`？

翻看任何 UE 引擎源码（比如 `ACharacter` 里的 `Mesh`、`CapsuleComponent`），你会发现所有组件成员的 `UPROPERTY` 几乎清一色写的是 `VisibleAnywhere`：

```cpp
// ✅ 正确：组件指针本身不可替换，但点开它后内部所有属性（模型、材质、半径、碰撞）均可自由编辑
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
TObjectPtr<UStaticMeshComponent> BaseMesh;

// ❌ 错误：把组件指针标成 EditAnywhere
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Components")
TObjectPtr<UStaticMeshComponent> BadMesh;
```

区别在于 **`UPROPERTY` 修饰的是指针变量本身，而不是指针指向对象内部的属性**：

- 写成 `EditAnywhere` 时，细节面板会把 `BadMesh` 这个指针槽暴露成可修改状态，容易在蓝图或实例中误把指针改空、触发序列化覆盖异常；配 `BlueprintReadWrite` 更可能让蓝图逻辑随手把组件指针 `Set` 成 `None`，导致 C++ 后续空指针崩溃。
- 写成 `VisibleAnywhere` + `BlueprintReadOnly` 时，指针本身锁定为只读（始终指向构造期建好的那个子组件），同时编辑器依然完全开放该组件内部的全部 `EditAnywhere` 属性（比如选静态网格体、换材质、调缩放和碰撞预设）。

> **速记口诀**：指向**子组件**的指针用 `VisibleAnywhere`；指向**外部资产**（如 `TObjectPtr<UStaticMesh>`、`TObjectPtr<USoundBase>`）或普通数值变量，才用 `EditAnywhere` / `EditDefaultsOnly`。

---

## 5. 运行时查找组件的正确方式

当你需要从外部某个 `AActor*` 上拿组件（比如子弹命中敌人后找敌人的血量组件），使用模板化的 `FindComponentByClass<T>()`（`GetComponentByClass<T>()` 在 UE5 中与之等价）：

```cpp
void ApplyDamageToActor(AActor* TargetActor, float Damage)
{
    if (!IsValid(TargetActor))
    {
        return;
    }

    // 查找第一个匹配的组件（包括子类），找不到返回 nullptr
    if (UHealthComponent* HealthComp = TargetActor->FindComponentByClass<UHealthComponent>())
    {
        HealthComp->ApplyDamage(Damage);
    }

    // 需要获取同类全部组件时，用 GetComponents<T>(OutArray)
    TArray<UStaticMeshComponent*> AllMeshes;
    TargetActor->GetComponents<UStaticMeshComponent>(AllMeshes);
}
```

- 按标签区分同类多个组件时，给组件加 `ComponentTags.Add(TEXT("WeakPoint"))`，再用 `FindComponentsByTag(UStaticMeshComponent::StaticClass(), TEXT("WeakPoint"))` 查找（注意：**UE5 的 `AActor` 没有 `FindComponentByName` 这个 API**）。
- **性能提醒**：`FindComponentByClass` 会遍历 Actor 的组件列表，偶尔在碰撞命中时调用完全没问题，但不要在 `Tick` 里每帧反复查——提前缓存组件指针。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] `UActorComponent`、`USceneComponent`、`UPrimitiveComponent` 三者在能力与开销上有什么区别？写一个纯血量计算组件应该继承哪一个？
- [ ] 为什么在构造函数里只能调用 `SetupAttachment()`，而不能调用 `AttachToComponent()`？
- [ ] 在 `BeginPlay` 或运行期用 `NewObject<UStaticMeshComponent>(this)` 动态创建一个网格组件时，漏掉 `RegisterComponent()` 会导致什么现象？
- [ ] 为什么指向默认子组件的 `UPROPERTY` 成员应该写 `VisibleAnywhere` 而不是 `EditAnywhere`？如果标成 `VisibleAnywhere`，策划还能在编辑器里给它换模型和材质吗？
