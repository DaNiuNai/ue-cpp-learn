# 4.1 AActor 生命周期详解

上一章讲了 `UObject` 负责反射与 GC，但它只是一个纯内存对象，没法直接放进游戏关卡里。能在 `UWorld` 场景中存在的最小实体是 `AActor`。

这一节重点讲清三件事：**Actor 的空间变换从哪来、它完整的生命周期顺序与各阶段禁区、以及如何控制 Tick 性能与 Transform 移动。**

---

## 1. Actor 的本质：容器，而不是自带位置的物体

新手最常见的直觉误区是“继承了 `AActor` 就自带了位置、旋转和缩放”。真相恰恰相反：**`AActor` 类本身并不存储 Transform 数据，它只是一个承载组件的容器；它的空间位置完全代理自它的 `RootComponent`。**

你可以把 `AActor::GetActorLocation()` 底层理解为：

```cpp
// 引擎内部逻辑简化示意：没有 RootComponent 时，Actor 在场景里根本没有坐标
return RootComponent ? RootComponent->GetComponentLocation() : FVector::ZeroVector;
```

这条设计直接导致一个高频坑：

```cpp
// ❌ 错误：构造函数里什么组件都没创建，RootComponent 为 nullptr
AMyEmptyActor::AMyEmptyActor()
{
    PrimaryActorTick.bCanEverTick = false;
}

void AMyEmptyActor::BeginPlay()
{
    Super::BeginPlay();
    // RootComponent 为空时，SetActorLocation 直接返回 false，静默失效！
    const bool bMoved = SetActorLocation(FVector(500.0f, 0.0f, 100.0f));
}
```

只要这个 Actor 需要出现在场景的某个坐标上，**构造函数里就必须创建一个 `USceneComponent`（或其子类，如碰撞体、网格体）并赋给 `RootComponent`**。

顺带对比一下 `UObject` 与 `AActor` 的职责边界：

| 维度 | 普通 `UObject` | `AActor` |
| :--- | :--- | :--- |
| 放进关卡 (`UWorld`) | 不支持 | 支持（关卡中的 `ULevel` 自动持有引用） |
| 空间变换 (Transform) | 无 | 通过 `RootComponent` 提供 |
| 完整场景生命周期 | 仅构造 / 析构 / GC | `OnConstruction` / `BeginPlay` / `Tick` / `EndPlay` |
| 组件挂载与网络复制 | 无原生支持 | 原生支持 Component 体系与网络复制 |
| 创建方式 | `NewObject<T>(Outer)` | `GetWorld()->SpawnActor<T>(...)`（严禁 `NewObject`） |

---

## 2. Actor 完整生命周期与阶段禁区

写 UE5 C++ 时，绝大多数“空指针崩溃”和“编辑器卡死”都是把逻辑写错了生命周期阶段。一个 Actor 从诞生到释放，走过的完整路径如下：

```text
[模块加载 / 实例化]
CDO / 构造函数 (AMyActor())
        │
        ├── 关卡静态放置并加载 ──→ PostLoad() ──────────┐
        │                                                ▼
        └── 运行时 SpawnActor ──→ PostActorCreated() ─→ OnConstruction(const FTransform&)
                                                         │   (编辑器中拖拽/改属性也会反复触发)
                                                         ▼
                                                 PreInitializeComponents()
                                                         │
                                                         ▼
                                                 PostInitializeComponents()
                                                         │
                                                         ▼
                                                    BeginPlay()   ← 玩法逻辑真正起点（仅一次）
                                                         │
                                                         ▼
                                                 Tick(DeltaTime)  ← 每帧（仅在开启 Tick 时）
                                                         │
                                 ┌───────────────────────┴───────────────────────┐
                                 ▼ Destroy()                                     ▼ 切图 / 退 PIE / 卸载关卡
                     EndPlay(Destroyed) → Destroyed()             EndPlay(LevelTransition / Quit / ...)
                                 │                                               │
                                 └───────────────────────┬───────────────────────┘
                                                         ▼
                                            标记为 Garbage（IsValid() 立刻为 false）
                                                         │
                                                         ▼ 下一次 GC 周期（非下一帧！）
                                                      释放内存
```

每个阶段能干什么、不能干什么，必须划清红线：

| 阶段 | 触发时机 | 应该做什么 | 绝对不能做什么 |
| :--- | :--- | :--- | :--- |
| **构造函数** | 启动建 CDO、热重载、加载资产、生成实例 | 赋属性默认值、`CreateDefaultSubobject` 创建并 `SetupAttachment` 默认组件 | 调 `GetWorld()` 做场景逻辑、查找其他 Actor、绑定动态委托、调 `AttachToComponent` |
| **`OnConstruction`** | 编辑器里每次移动或改 Details 属性、以及运行时 Spawn 完成前 | 根据配置参数更新静态外观（如按数量摆灯、换材质） | 写只该在游戏运行期执行的业务（它在编辑器未点 Play 时就会反复跑！） |
| **`PostInitializeComponents`** | 自身所有组件均已初始化注册完毕，`BeginPlay` 之前 | 读取/配置自己的组件、绑定自身组件事件 | 依赖其他 Actor 已执行过 `BeginPlay` |
| **`BeginPlay`** | 关卡开始运行，或运行时 Spawn 完毕（仅执行一次） | 游戏逻辑起点：拿 `GetWorld()`、设定时器、初始化运行时状态、查找外部引用 | 忘记调 `Super::BeginPlay()`（会导致蓝图 `Event BeginPlay` 不触发、组件未正常启动） |
| **`Tick`** | 开启 Tick 后每帧执行 | 必须逐帧插值/追踪的连续行为 | 放全图搜索（如 `GetAllActorsOfClass`）、高频加载资产、本来能用定时器/事件解决的轮询 |
| **`EndPlay`** | 主动销毁、切图、流式关卡卸载、退出 PIE/游戏 | **统一清理入口**：清定时器、解绑外部委托、保存状态 | 忘记调 `Super::EndPlay(EndPlayReason)` |
| **`Destroyed`** | 仅在 Actor 被主动 `Destroy()` 移除时触发 | 处理“被显式破坏”时的专属逻辑（切图/退出不走这里） | 把必须执行的内存/定时器清理只写在这里（切图时会漏掉！） |

下面给出一个规范的生命周期骨架：

```cpp
// MyLifecycleActor.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MyLifecycleActor.generated.h"

class USceneComponent;

UCLASS()
class MYGAME_API AMyLifecycleActor : public AActor
{
    GENERATED_BODY()

public:
    AMyLifecycleActor();

    virtual void OnConstruction(const FTransform& Transform) override;
    virtual void PostInitializeComponents() override;
    virtual void Tick(float DeltaTime) override;

protected:
    virtual void BeginPlay() override;
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

private:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<USceneComponent> SceneRoot;
};
```

```cpp
// MyLifecycleActor.cpp
#include "MyLifecycleActor.h"
#include "Components/SceneComponent.h"

AMyLifecycleActor::AMyLifecycleActor()
{
    // 明确按需控制 Tick，不要无脑留着向导默认的 true
    PrimaryActorTick.bCanEverTick = false;

    SceneRoot = CreateDefaultSubobject<USceneComponent>(TEXT("SceneRoot"));
    SetRootComponent(SceneRoot);
}

void AMyLifecycleActor::OnConstruction(const FTransform& Transform)
{
    Super::OnConstruction(Transform);
    // 仅放外观装配逻辑；注意编辑期改一次属性就会触发一次
}

void AMyLifecycleActor::PostInitializeComponents()
{
    Super::PostInitializeComponents();
    // 自身所有组件已就绪，但其他 Actor 的 BeginPlay 尚未运行
}

void AMyLifecycleActor::BeginPlay()
{
    Super::BeginPlay();

    if (UWorld* World = GetWorld())
    {
        UE_LOG(LogTemp, Log, TEXT("%s 在世界 %s 中启动"), *GetName(), *World->GetName());
    }
}

void AMyLifecycleActor::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

void AMyLifecycleActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    // 无论 Destroy、切图还是退出 PIE 都会经过这里，最适合做统一收尾
    if (EndPlayReason == EEndPlayReason::Destroyed)
    {
        UE_LOG(LogTemp, Log, TEXT("%s 被主动销毁"), *GetName());
    }

    Super::EndPlay(EndPlayReason);
}
```

> **关于 `EndPlay` 中 `Super::EndPlay` 的顺序**：清理自身状态通常写在 `Super::EndPlay(EndPlayReason)` 之前，确保清理时 Actor 及其组件仍处于可用状态；而 `BeginPlay` 和 `PostInitializeComponents` 则应把 `Super::` 放在最前面，保证父类初始化先完成。

---

## 3. Tick 性能铁律：能关就关，能降频就降频

在 UE 编辑器中通过“新建 C++ 类”向导创建 `AActor` 子类时，模板会自动塞进一句 `PrimaryActorTick.bCanEverTick = true;`。**这是项目后期帧率崩盘的头号元凶**——哪怕 `Tick()` 函数里一行逻辑都没写，成千上万个开启了 Tick 的门、宝箱、装饰物每帧依然会产生大量虚函数调度与缓存抖动开销。

工程上对 Tick 只有三种正确姿势：

```cpp
// 姿势 1：完全不需要每帧更新（绝大多数道具、触发器、静态机关）
// 构造函数关闭后，连 Tick() 函数都可以从头文件和 cpp 中彻底删掉
AMyDoor::AMyDoor()
{
    PrimaryActorTick.bCanEverTick = false;
}

// 姿势 2：需要周期检查但不需要每帧（例如每 0.2 秒查一次环境状态）
AMySensor::AMySensor()
{
    PrimaryActorTick.bCanEverTick = true;
    PrimaryActorTick.TickInterval = 0.2f; // 每 0.2 秒 Tick 一次，DeltaTime 会传入实际累计耗时
}

// 姿势 3：平时休眠，仅在特定状态（如开门动画、锁定目标）下临时开启
AMyElevator::AMyElevator()
{
    PrimaryActorTick.bCanEverTick = true;            // 必须为 true，否则 Tick 函数根本不会注册
    PrimaryActorTick.bStartWithTickEnabled = false;  // 出生时先暂停，零 Tick 消耗
}

void AMyElevator::StartMoving()
{
    SetActorTickEnabled(true);   // 需要时再唤醒
}

void AMyElevator::StopMoving()
{
    SetActorTickEnabled(false);  // 到达后立刻休眠
}
```

> **高频暗坑**：如果构造函数里写了 `PrimaryActorTick.bCanEverTick = false;`，运行期再怎么调用 `SetActorTickEnabled(true)` **都不会生效**！因为 `bCanEverTick == false` 意味着引擎根本没把这个 Actor 的 Tick 函数注册进 Tick 调度表。想动态启停，必须配 `bCanEverTick = true` + `bStartWithTickEnabled = false`。

此外，如果某个 Actor 的 Tick 依赖物理模拟后的最新位置（例如紧贴物理刚体的追踪相机），可以通过 `PrimaryActorTick.TickGroup = TG_PostPhysics;` 调整执行阶段（默认是 `TG_PrePhysics`）。

---

## 4. Transform 常用操作与 Sweep 避坑

在 UE5 里，一个物体在三维空间中的完整姿态叫 **`Transform`（`FTransform`）**，它是三个属性的合体：**Location（位置 `FVector`）+ Rotation（旋转 `FRotator` / 四元数 `FQuat`）+ Scale（缩放 `FVector`）**。

UE5 使用**左手坐标系**，长度单位默认是**厘米（`100.0f = 1 米`）**：

- `X` 轴：前方（`GetActorForwardVector()`）
- `Y` 轴：右方（`GetActorRightVector()`）
- `Z` 轴：上方（`GetActorUpVector()`）
- `FRotator(Pitch, Yaw, Roll)`：Pitch 俯仰（绕 Y）、Yaw 水平转向（绕 Z）、Roll 翻滚（绕 X）

### 常用读取与移动

```cpp
void AMyMover::MoveForward(float DeltaTime)
{
    const FVector CurrentLoc = GetActorLocation();
    const FRotator CurrentRot = GetActorRotation();
    const FVector ForwardDir = GetActorForwardVector();

    // 乘以 DeltaTime 保证 30fps 与 120fps 下每秒移动距离一致（这里为 300 cm/s）
    const FVector TargetLoc = CurrentLoc + ForwardDir * 300.0f * DeltaTime;

    // bSweep = true 时会在移动路径上做碰撞扫掠，撞墙即停并把碰撞信息写入 OutHit
    FHitResult OutHit;
    SetActorLocation(TargetLoc, /*bSweep=*/true, &OutHit, ETeleportType::None);

    if (OutHit.bBlockingHit)
    {
        UE_LOG(LogTemp, Log, TEXT("移动被 %s 阻挡"), *GetNameSafe(OutHit.GetActor()));
    }
}
```

### `AddActorLocalOffset` vs `AddActorWorldOffset`（世界坐标系 vs 局部坐标系）

这两个偏移函数非常容易混用，本质区别在于**参考坐标系不同**：

- **World Space（世界坐标系）**：以整个关卡固定不变的原点 `(0, 0, 0)` 和全局 X/Y/Z 轴为基准，不管物体怎么转身，世界 `+X` 永远指向同一个方向。
- **Local / Relative Space（局部 / 相对坐标系）**：以 Actor 自身当前朝向（或某个组件的父组件原点）为基准，物体转了 90°，它自己的局部 `+X`（前方）也会跟着转 90°。

> **编辑器直观验证**：在关卡视口选中任意物体后，点击视口右上角工具栏的**地球 / 立方体坐标轴切换按钮**（快捷键 **`Ctrl + ~`**），就可以在 World（世界坐标轴）和 Local（局部坐标轴）之间来回切换，旋转物体后再看红绿蓝三根箭头方向的变化一目了然。

```cpp
// 沿 Actor 自身朝向（局部空间）前进 50cm：Actor 转向哪，就往哪走
AddActorLocalOffset(FVector(50.0f, 0.0f, 0.0f), true);

// 沿世界坐标 X 轴正方向移动 50cm：无论 Actor 面向哪里，都硬往世界 +X 走
AddActorWorldOffset(FVector(50.0f, 0.0f, 0.0f), true);
```

### Transform 常见真坑正反对比

```cpp
// ❌ 坑 1：改了 GetActorRotation() 返回的临时副本，却没有写回
FRotator Rot = GetActorRotation();
Rot.Yaw += 45.0f; // GetActorRotation() 按值返回，改局部变量不会影响 Actor

// ✅ 正确：写回 SetActorRotation 或直接用 AddActorLocalRotation / AddActorWorldRotation
Rot.Yaw += 45.0f;
SetActorRotation(Rot);

// ❌ 坑 2：以为 SetActorLocation(..., true) 的 Sweep 会检测所有子组件的碰撞
// 事实：UE 的 Sweep 移动只检测 RootComponent 自身的碰撞体！
// 如果 RootComponent 是一个无碰撞的空 USceneComponent，即使子 Mesh 开了 BlockAll，bSweep 也会直接穿墙！

// ✅ 正确：需要 Sweep 阻挡的 Actor（如子弹、移动平台），必须把碰撞体（如 USphereComponent / UBoxComponent）直接设为 RootComponent
```

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] 如果一个自定义的 `AActor` 在构造函数里没有创建任何组件，调用 `SetActorLocation()` 会发生什么？为什么？
- [ ] `PostInitializeComponents()` 和 `BeginPlay()` 的执行顺序与适用场景有什么区别？为什么资源清理应该写在 `EndPlay()` 而不是只写在 `Destroyed()` 里？
- [ ] 为什么在构造函数中把 `PrimaryActorTick.bCanEverTick` 设为 `false` 后，运行期调用 `SetActorTickEnabled(true)` 依然不会触发 Tick？想实现“默认不 Tick、需要时再开启”应该怎么写？
- [ ] 当你给 `SetActorLocation(..., true, &OutHit)` 开启 Sweep 碰撞检测时，如果 `RootComponent` 是一个空 `USceneComponent` 而碰撞盒挂在它下面作为子组件，移动时能挡住墙吗？为什么？
