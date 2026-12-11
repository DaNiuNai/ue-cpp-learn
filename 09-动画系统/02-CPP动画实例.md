# 9.2 C++ 动画实例：多线程安全更新与 Fast Path 基类

打开很多新手的动画蓝图，EventGraph 里往往挂着一长串连线：每帧 `TryGetPawnOwner → Cast to BP_MyHero → GetCharacterMovement → GetVelocity → VectorLengthXY`。在单人测试里看不出异样，一旦场景里出现几十个 NPC 或联机玩家，这套跑在游戏线程上的蓝图 VM 节点立刻成为帧率杀手。

商业 UE5 项目的标准做法，是给动画蓝图写一个 **C++ 父类 `UAnimInstance`**——**初始化时缓存指针、游戏线程极简快照、工作线程并行推导、AnimGraph 全程 Fast Path 直读**。

---

## 1. `UAnimInstance` 生命周期与多线程分工

UE5 把 C++ `UAnimInstance` 的核心生命周期拆成三个虚函数，各自运行在不同阶段与线程上：

```text
初始化阶段（游戏线程，仅执行一次）
  NativeInitializeAnimation()
    └── 缓存 OwningCharacter 和 MovementComponent 指针（必须判空！）

每帧更新第 1 步（游戏线程）
  NativeUpdateAnimation(float DeltaSeconds)
    └── 仅做轻量的原始数据拷贝（把 Velocity / Acceleration / ActorRotation / bIsFalling 抄成值成员）

每帧更新第 2 步（动画工作线程，多角色并行运行！）
  NativeThreadSafeUpdateAnimation(float DeltaSeconds)
    └── 只读取上一步拷贝好的纯值数据，计算 GroundSpeed / MoveDirection / bShouldMove 等派生参数
```

### 两条绝对不能碰的红线

1. **红线一：`NativeInitializeAnimation()` 里绝不能用 `CastChecked`！**
   当你在编辑器里双击打开动画蓝图预览角色时，场景里根本没有真实的 Pawn，`TryGetPawnOwner()` 会直接返回 `nullptr`。所有涉及 `TryGetPawnOwner()` 的地方必须用 `IsValid()` 安全判空。
2. **红线二：`NativeThreadSafeUpdateAnimation()` 运行在工作线程，严禁访问非线程安全 API！**
   ```cpp
   // ❌ 严禁在 NativeThreadSafeUpdateAnimation 里执行以下操作（多线程数据竞争直接随机崩溃）：
   // - 访问 GetWorld()、做射线检测、生成或销毁 Actor
   // - 修改 Character / Component 属性、读取正被游戏线程改写的动态容器
   // - 触发 UI 刷新或蓝图外部事件

   // ✅ 正确做法：所有跨对象读取集中在 NativeUpdateAnimation（游戏线程）拷贝为纯值类型成员，
   // NativeThreadSafeUpdateAnimation 只做纯数学计算与状态推导
   ```

---

## 2. 完整 C++ 动画实例模板

下面是一个可直接用于第三人称角色的标准 `UHeroAnimInstance`：

### 头文件：`HeroAnimInstance.h`

```cpp
// HeroAnimInstance.h
#pragma once

#include "CoreMinimal.h"
#include "Animation/AnimInstance.h"
#include "HeroAnimInstance.generated.h"

class ACharacter;
class UCharacterMovementComponent;

UCLASS()
class MYGAME_API UHeroAnimInstance : public UAnimInstance
{
    GENERATED_BODY()

public:
    virtual void NativeInitializeAnimation() override;
    virtual void NativeUpdateAnimation(float DeltaSeconds) override;
    virtual void NativeThreadSafeUpdateAnimation(float DeltaSeconds) override;

protected:
    // --- 缓存的拥有者引用（Transient：运行时引用不序列化）---
    UPROPERTY(Transient)
    TObjectPtr<ACharacter> OwningCharacter;

    UPROPERTY(Transient)
    TObjectPtr<UCharacterMovementComponent> MovementComp;

    // --- 暴露给 AnimGraph Fast Path 直接读取的动画参数 ---
    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    float GroundSpeed = 0.0f;

    // 速度方向相对于角色朝向的水平夹角（-180° ~ +180°：0=前，+90=右，-90=左，±180=后）
    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    float MoveDirection = 0.0f;

    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    float VerticalSpeed = 0.0f;

    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    bool bIsFalling = false;

    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    bool bIsCrouching = false;

    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    bool bIsAccelerating = false;

    // 供状态机 Idle <-> Move 过渡规则直接绑定（命中 Fast Path）
    UPROPERTY(BlueprintReadOnly, Category = "Anim|Locomotion")
    bool bShouldMove = false;

private:
    // --- 游戏线程采集的原始快照（仅供工作线程只读计算）---
    FVector CachedVelocity = FVector::ZeroVector;
    FVector CachedAcceleration = FVector::ZeroVector;
    FRotator CachedActorRotation = FRotator::ZeroRotator;
    bool bHasValidOwnerData = false;
};
```

### 源文件：`HeroAnimInstance.cpp`

```cpp
// HeroAnimInstance.cpp
#include "HeroAnimInstance.h"
#include "GameFramework/Character.h"
#include "GameFramework/CharacterMovementComponent.h"

void UHeroAnimInstance::NativeInitializeAnimation()
{
    Super::NativeInitializeAnimation();

    OwningCharacter = Cast<ACharacter>(TryGetPawnOwner());
    if (IsValid(OwningCharacter))
    {
        MovementComp = OwningCharacter->GetCharacterMovement();
    }
}

void UHeroAnimInstance::NativeUpdateAnimation(float DeltaSeconds)
{
    Super::NativeUpdateAnimation(DeltaSeconds);

    // 兜底：若初始化时 Pawn 尚未就绪，延迟补缓存一次
    if (!IsValid(OwningCharacter))
    {
        OwningCharacter = Cast<ACharacter>(TryGetPawnOwner());
        MovementComp = IsValid(OwningCharacter) ? OwningCharacter->GetCharacterMovement() : nullptr;
    }

    if (!IsValid(OwningCharacter) || !IsValid(MovementComp))
    {
        bHasValidOwnerData = false;
        return;
    }

    // 游戏线程仅做轻量的只读数据快照，不做复杂计算
    CachedVelocity = OwningCharacter->GetVelocity();
    CachedAcceleration = MovementComp->GetCurrentAcceleration();
    CachedActorRotation = OwningCharacter->GetActorRotation();
    bIsFalling = MovementComp->IsFalling();
    bIsCrouching = MovementComp->IsCrouching();
    bHasValidOwnerData = true;
}

void UHeroAnimInstance::NativeThreadSafeUpdateAnimation(float DeltaSeconds)
{
    Super::NativeThreadSafeUpdateAnimation(DeltaSeconds);

    if (!bHasValidOwnerData)
    {
        return;
    }

    // 1. 水平速度必须用 Size2D()，避免起跳/坠落的 Z 轴速度污染跑动混合空间
    GroundSpeed = CachedVelocity.Size2D();
    VerticalSpeed = CachedVelocity.Z;

    // 2. 是否存在主动移动输入 + 是否应当进入移动状态（排除原地滑行抖动）
    bIsAccelerating = CachedAcceleration.SizeSquared2D() > KINDA_SMALL_NUMBER;
    bShouldMove = (GroundSpeed > 3.0f) && bIsAccelerating;

    // 3. 纯数学计算相对移动方向（-180° ~ +180°），零额外模块依赖且完全线程安全
    if (GroundSpeed > 3.0f)
    {
        // 把世界速度转换到角色本地坐标系：LocalVel.X 为前方分量，LocalVel.Y 为右方分量
        const FVector LocalVelocity = CachedActorRotation.UnrotateVector(CachedVelocity);
        MoveDirection = FMath::RadiansToDegrees(FMath::Atan2(LocalVelocity.Y, LocalVelocity.X));
    }
    else
    {
        MoveDirection = 0.0f;
    }
}
```

> 顺带说明：`bShouldMove = (GroundSpeed > 3.0f) && bIsAccelerating;` 是 UE5 官方第三人称模板（`ABP_Manny`）使用的经典判定条件——当玩家松开方向键后即使还有一点惯性滑步速度，也会立刻从跑动切回待机，起停手感干脆利落。

---

## 3. 计算方向角的另一种写法：`UKismetAnimationLibrary`

除了上面的 `UnrotateVector + Atan2` 纯数学写法，UE 也提供了现成工具函数 `UKismetAnimationLibrary::CalculateDirection(Velocity, BaseRotation)`。如果你更习惯调用它，**别忘了它位于 `AnimGraphRuntime` 模块**（而非 `Engine` 模块），不加依赖直接链接报错：

```csharp
// MyGame.Build.cs（仅在 .cpp 中使用，放 PrivateDependencyModuleNames 即可）
PrivateDependencyModuleNames.AddRange(new string[]
{
    "AnimGraphRuntime"
});
```

```cpp
// HeroAnimInstance.cpp
#include "KismetAnimationLibrary.h"

// 在 NativeThreadSafeUpdateAnimation 中调用（纯数学函数，线程安全）
MoveDirection = UKismetAnimationLibrary::CalculateDirection(CachedVelocity, CachedActorRotation);
```

两种方案产出的角度完全一致（0° 前、+90° 右、-90° 左、±180° 后），**纯数学写法少一个模块依赖，而 `UKismetAnimationLibrary` 还附带 `K2_TwoBoneIK` 等其他动画工具**，按需选择即可。

---

## 4. 读取动画曲线与绑定动画蓝图

### 在 C++ 中读取动画曲线（Animation Curves）

如果美术在动画序列里埋了曲线（例如用于控制脚步 IK 权重或材质发光强度），可在 `UAnimInstance` 中直接用 `GetCurveValue` 读取：

```cpp
// 返回当前帧该曲线混合后的浮点值；若当前播的动画不含该曲线则返回 0.0f
const float LeftFootLockAlpha = GetCurveValue(FName(TEXT("FootLock_L")));
```

### 将现有/新建动画蓝图挂到 C++ 父类

1. **新建**：Content Browser 右键 → `Animation → Animation Blueprint`，选择目标 `Skeleton`（UE 5.4/5.5 新建后默认继承 `UAnimInstance`，接着执行第 2 步换父类）。
2. **更换父类（Reparent）**：打开动画蓝图 → 点击顶部工具栏 **`Class Settings`** → 右侧 Details 面板 `Class Options → Parent Class` 选择 **`HeroAnimInstance`** → 编译保存。
3. **验证 Fast Path**：切回 `AnimGraph`，在左侧 `My Blueprint` 勾选 `Show Inherited Variables`，把 `GroundSpeed`、`bShouldMove`、`bIsFalling` 直接拖给混合空间和过渡规则，确认节点右上角出现 **⚡ 闪电图标**。

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] 为什么在 `NativeInitializeAnimation()` 里调用 `TryGetPawnOwner()` 后绝不能用 `CastChecked`，必须用 `IsValid()` 判空？
- [ ] `NativeUpdateAnimation` 和 `NativeThreadSafeUpdateAnimation` 分别在哪个线程运行？两者的代码应该怎样拆分才符合多线程安全规范？
- [ ] 计算跑动混合空间的水平速度时，为什么要用 `Velocity.Size2D()` 而不是 `Velocity.Size()`？
- [ ] 如果在 `.cpp` 里调用 `UKismetAnimationLibrary::CalculateDirection` 出现无法打开头文件或链接错误，通常漏掉了哪个 `Build.cs` 模块依赖？
