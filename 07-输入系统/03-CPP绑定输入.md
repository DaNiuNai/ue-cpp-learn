# 7.3 C++ 绑定输入

在编辑器里建好 `IA` 和 `IMC` 后，下一步就是在 C++ 中把模块接进来、在合适时机激活上下文，并把输入动作绑定到成员函数。

这一节聚焦真实工程里最常导致**编译不过、绑定静默失效、多人崩溃或卡按键**的关键细节。

---

## 1. Build.cs 模块依赖与头文件规则

Enhanced Input 属于独立模块 `"EnhancedInput"`，必须在 `Source/MyGame/MyGame.Build.cs` 中显式声明依赖。

很多教程会随手把 `"EnhancedInput"` 放进 `PrivateDependencyModuleNames`，然后又在 `.h` 文件里写了 `#include "InputActionValue.h"`——这在跨模块或开启严格依赖检查时直接触发编译报错。

规则只有一条（与所有 UE 模块通用）：**只要你的 `.h` 文件直接 `#include` 了某个模块的头文件，这个模块就必须放进 `PublicDependencyModuleNames`；只有纯 `.cpp` 引用、`.h` 全部用前向声明时，才能放进 `PrivateDependencyModuleNames`。**

```csharp
// Source/MyGame/MyGame.Build.cs
using UnrealBuildTool;

public class MyGame : ModuleRules
{
    public MyGame(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        // ✅ 最稳妥的标准配置（UE5 官方 C++ 模板同款）：
        // .h 中包含 InputActionValue.h 时，EnhancedInput 必须在 Public 依赖里
        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
            "EnhancedInput"
        });
    }
}
```

```cpp
// 两种合法的头文件写法对比：

// ✅ 写法 A（推荐，配合 Build.cs 把 "EnhancedInput" 放 Public）：
// 直接包含值类型头文件，UObject 类用前向声明
#include "InputActionValue.h"
class UInputAction;
class UInputMappingContext;

// ✅ 写法 B（若想把 "EnhancedInput" 放 Private）：
// .h 中绝不能 #include 任何 EnhancedInput 头文件，FInputActionValue 也改为前向声明
struct FInputActionValue;
class UInputAction;
class UInputMappingContext;
// 然后在 .cpp 中再 #include "InputActionValue.h"
```

> 建议直接采用**写法 A + Public 依赖**，省去每次在头文件里漏写前向声明的麻烦；修改完 `.Build.cs` 后记得在 VS/Rider 重新生成项目文件，或在编辑器中触发重新编译。

---

## 2. 在角色类中声明输入资产与回调

C++ 只保存资产指针槽位，具体指向哪个 `IA_` / `IMC_` 资产在角色蓝图子类的 Details 面板中配置，绝不要用 `ConstructorHelpers` 硬编码路径。

```cpp
// MyHeroCharacter.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "InputActionValue.h"
#include "MyHeroCharacter.generated.h"

class UInputAction;
class UInputMappingContext;

UCLASS()
class MYGAME_API AMyHeroCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    // 运行时动态切换操作模式示例（例如进入/离开载具）
    void SetVehicleInputMode(bool bEnableVehicle);

protected:
    // UE 5.5 官方模板推荐的 IMC 注册时机（比 BeginPlay 更适应多人与切 Pawn）
    virtual void NotifyControllerChanged() override;

    // 绑定所有 InputAction 到回调函数
    virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputMappingContext> DefaultMappingContext;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputMappingContext> VehicleMappingContext;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> MoveAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> JumpAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> SprintAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> Skill1Action;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> Skill2Action;

private:
    void OnMove(const FInputActionValue& Value);
    void OnSprintStarted();
    void OnSprintStopped();
    void OnUseSkill(const FInputActionValue& Value, int32 SkillSlotIndex);
};
```

> 注意成员变量全部使用 `TObjectPtr<T>` 并加 `UPROPERTY(EditDefaultsOnly, ...)`；函数参数与局部变量使用裸指针 `T*`。

---

## 3. AddMappingContext 的正确时机与多人安全写法

许多旧教程把 `AddMappingContext` 写在角色的 `BeginPlay()` 里，这在单机能跑通，但一到**多人联机**或**运行时切换控制角色（Possess 新 Pawn）**就会翻车：

- 多人客户端上，角色跑 `BeginPlay()` 时 `Controller` 可能还没通过网络复制过来，`GetController()` 返回 `nullptr`，导致永远没注册上 IMC。
- 运行时玩家从人物切换到载具 Pawn 时，载具早就 `BeginPlay()` 过了，不会再次执行 `BeginPlay()`。

**UE 5.5 官方模板的推荐做法**是重写 `APawn::NotifyControllerChanged()`——无论是单机开局、客户端网络同步就绪，还是运行期切换控制权，引擎都会自动回调它：

```cpp
// MyHeroCharacter.cpp
#include "MyHeroCharacter.h"
#include "EnhancedInputComponent.h"
#include "EnhancedInputSubsystems.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "GameFramework/PlayerController.h"

void AMyHeroCharacter::NotifyControllerChanged()
{
    Super::NotifyControllerChanged();

    // 多人安全校验：必须先确认是本地玩家控制器，Dedicated Server 与其他客户端模拟代理不注册输入
    APlayerController* PC = Cast<APlayerController>(GetController());
    if (!IsValid(PC) || !PC->IsLocalController())
    {
        return;
    }

    if (UEnhancedInputLocalPlayerSubsystem* Subsystem =
            ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PC->GetLocalPlayer()))
    {
        if (IsValid(DefaultMappingContext))
        {
            // Priority = 0 作为基础步行上下文
            Subsystem->AddMappingContext(DefaultMappingContext, 0);
        }
    }
}
```

> **什么时候放在 `APlayerController::BeginPlay()` 更好？**
> 如果你的游戏里有跨 Pawn 始终生效的全局快捷键（如 `Esc` 暂停、`M` 地图、`Tab` 记分板），把对应的全局 IMC 放在自定义 `APlayerController::BeginPlay()`（同样检查 `IsLocalController()`）中注册更干净；角色专属操作放在角色自身的 `NotifyControllerChanged()` 中（若角色被取消控制，可在 `UnPossessed()` 或检测到旧控制器时清理角色专属 IMC）。

---

## 4. SetupPlayerInputComponent 与 BindAction 实战

重写 `SetupPlayerInputComponent` 时有一个极容易漏掉的低级错误：**忘了调用父类实现**。

```cpp
// ❌ 错误：漏调 Super::，父类的输入设置（或插件注入的基础绑定）会被静默吞掉
void AMyHeroCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    UEnhancedInputComponent* EnhancedInput = CastChecked<UEnhancedInputComponent>(PlayerInputComponent);
    ...
}
```

下面是包含常规绑定、无参回调、Payload 透传以及 `Canceled` 兜底的标准实现：

```cpp
void AMyHeroCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    UEnhancedInputComponent* EnhancedInput = Cast<UEnhancedInputComponent>(PlayerInputComponent);
    if (!IsValid(EnhancedInput))
    {
        UE_LOG(LogTemp, Error, TEXT("未启用 EnhancedInputComponent，请检查 Project Settings -> Input"));
        return;
    }

    // 1. 持续输入：带 FInputActionValue 参数，绑定 Triggered
    if (IsValid(MoveAction))
    {
        EnhancedInput->BindAction(MoveAction, ETriggerEvent::Triggered, this, &AMyHeroCharacter::OnMove);
    }

    // 2. 无参成员函数：直接复用 ACharacter::Jump / StopJumping（Bool 类动作不需要读取值时可省去参数）
    if (IsValid(JumpAction))
    {
        EnhancedInput->BindAction(JumpAction, ETriggerEvent::Started, this, &ACharacter::Jump);
        EnhancedInput->BindAction(JumpAction, ETriggerEvent::Completed, this, &ACharacter::StopJumping);
    }

    // 3. 按住型状态：必须同时绑定 Completed 和 Canceled！
    // 防止玩家按住 Shift 时打开菜单或切换 IMC，收不到松手事件导致“永久卡冲刺”
    if (IsValid(SprintAction))
    {
        EnhancedInput->BindAction(SprintAction, ETriggerEvent::Started, this, &AMyHeroCharacter::OnSprintStarted);
        EnhancedInput->BindAction(SprintAction, ETriggerEvent::Completed, this, &AMyHeroCharacter::OnSprintStopped);
        EnhancedInput->BindAction(SprintAction, ETriggerEvent::Canceled, this, &AMyHeroCharacter::OnSprintStopped);
    }

    // 4. Payload 透传技巧：多个同类按键复用同一个回调函数，在 BindAction 末尾追加自定义参数
    if (IsValid(Skill1Action))
    {
        EnhancedInput->BindAction(Skill1Action, ETriggerEvent::Started, this, &AMyHeroCharacter::OnUseSkill, 0);
    }
    if (IsValid(Skill2Action))
    {
        EnhancedInput->BindAction(Skill2Action, ETriggerEvent::Started, this, &AMyHeroCharacter::OnUseSkill, 1);
    }
}
```

### 动态切换操作模式与回调实现

```cpp
void AMyHeroCharacter::SetVehicleInputMode(bool bEnableVehicle)
{
    APlayerController* PC = Cast<APlayerController>(GetController());
    if (!IsValid(PC) || !PC->IsLocalController())
    {
        return;
    }

    UEnhancedInputLocalPlayerSubsystem* Subsystem =
        ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PC->GetLocalPlayer());
    if (!IsValid(Subsystem) || !IsValid(VehicleMappingContext))
    {
        return;
    }

    if (bEnableVehicle)
    {
        // Priority = 1 高于步行(0)，自动接管冲突按键
        Subsystem->AddMappingContext(VehicleMappingContext, 1);
    }
    else
    {
        Subsystem->RemoveMappingContext(VehicleMappingContext);
    }
}

void AMyHeroCharacter::OnMove(const FInputActionValue& Value)
{
    const FVector2D MoveAxis = Value.Get<FVector2D>();
    if (!IsValid(GetController()) || MoveAxis.IsNearlyZero())
    {
        return;
    }

    // 只取控制器 Yaw，忽略 Pitch/Roll，避免抬头低头时角色试图向天上或地下移动
    const FRotator YawRot(0.0f, GetController()->GetControlRotation().Yaw, 0.0f);
    const FVector ForwardDir = FRotationMatrix(YawRot).GetUnitAxis(EAxis::X);
    const FVector RightDir = FRotationMatrix(YawRot).GetUnitAxis(EAxis::Y);

    AddMovementInput(ForwardDir, MoveAxis.Y);
    AddMovementInput(RightDir, MoveAxis.X);
}

void AMyHeroCharacter::OnSprintStarted()
{
    if (UCharacterMovementComponent* MoveComp = GetCharacterMovement())
    {
        MoveComp->MaxWalkSpeed = 900.0f;
    }
}

void AMyHeroCharacter::OnSprintStopped()
{
    if (UCharacterMovementComponent* MoveComp = GetCharacterMovement())
    {
        MoveComp->MaxWalkSpeed = 500.0f;
    }
}

void AMyHeroCharacter::OnUseSkill(const FInputActionValue& Value, int32 SkillSlotIndex)
{
    UE_LOG(LogTemp, Log, TEXT("触发技能槽位：%d"), SkillSlotIndex);
}
```

> **提示**：`BindAction` 并不要求回调函数标 `UFUNCTION()`，普通 C++ 成员函数即可直接通过成员函数指针绑定；而且它还支持直接接收 `const FInputActionInstance&` 参数，用来读取动作已持续按住的时间（`GetElapsedTime()`）或触发器状态。

---

## 5. `FInputActionValue` 取值速查

| `UInputAction` 的 ValueType | 正确提取方法 | 说明 |
| :--- | :--- | :--- |
| `Digital (bool)` | `Value.Get<bool>()` | `true` / `false` |
| `Axis1D (float)` | `Value.Get<float>()` | 标量浮点 |
| `Axis2D (Vector2D)` | `Value.Get<FVector2D>()` | `X` 左右，`Y` 前后/上下 |
| `Axis3D (Vector)` | `Value.Get<FVector>()` | 3D 向量 |

> 如果回调根本不需要读取值（如纯瞬发跳跃或冲刺起止），回调函数可以直接写成无参形式 `void OnSprintStarted()`，`BindAction` 会自动匹配无参重载。

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] 如果在角色 `.h` 文件里写了 `#include "InputActionValue.h"`，`"EnhancedInput"` 应该放在 `Build.cs` 的 `PublicDependencyModuleNames` 还是 `PrivateDependencyModuleNames`？什么情况下可以放到 Private？
- [ ] 为什么 UE 5.5 官方模板推荐在 `NotifyControllerChanged()` 里调用 `AddMappingContext`，而不是只写在 `BeginPlay()`？多人游戏里调用前需要做哪两步安全判断？
- [ ] 冲刺这类“按住生效、松开恢复”的操作，为什么除了 `Started` 和 `Completed` 外，强烈建议同时绑定 `Canceled`？
- [ ] 如果有 4 个技能按键（1/2/3/4），如何只写一个 C++ 回调函数 `OnUseSkill`，通过 `BindAction` 把槽位索引区分开？
