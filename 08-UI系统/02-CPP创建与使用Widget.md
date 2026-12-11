# 8.2 C++ 创建与使用 Widget

在 UE5 实战里，几乎没有人用纯 C++ 代码去手拼几十个按钮的坐标和样式，也很少把复杂的游戏 UI 逻辑全塞进蓝图连线。业界通行的是**混合协作黄金模式**：

- **C++ 基类（继承 `UUserWidget`）**：声明需要操控的控件指针、定义对外接口和交互逻辑。
- **Widget Blueprint（继承该 C++ 基类）**：纯做视觉排版、字体颜色、锚点布局与动画时间轴，图表里几乎不写节点。

这一节打通从 `Build.cs` 配置、`BindWidget` 绑定、多人安全创建显示到输入模式切换的完整链路。

---

## 1. Build.cs 模块依赖配置

打开 `Source/MyGame/MyGame.Build.cs`，添加 `"UMG"` 模块。只要在代码中用到 `FSlateColor`、`FSlateBrush` 或输入模式相关底层类型，也需引入 `"Slate"` 与 `"SlateCore"`：

```csharp
// Source/MyGame/MyGame.Build.cs
using UnrealBuildTool;

public class MyGame : ModuleRules
{
    public MyGame(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        // .h 文件需要继承 UUserWidget（来自 UMG 模块），因此 "UMG" 放入 Public
        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
            "UMG"
        });

        // 仅在 .cpp 中使用的底层 Slate 类型放在 Private（若 .h 直接 include 了 Slate 头文件则移到 Public）
        PrivateDependencyModuleNames.AddRange(new string[]
        {
            "Slate",
            "SlateCore"
        });
    }
}
```

---

## 2. `BindWidget` 三剑客：让 C++ 精准接管蓝图控件

在 C++ 基类中，用 `meta` 元数据把蓝图设计器里摆放的控件和动画自动注入到 C++ 指针中。`.h` 文件里对子控件类尽量用**前向声明**，把具体控件头文件放到 `.cpp` 里包含，避免头文件膨胀：

```cpp
// MyHUDWidget.h
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "MyHUDWidget.generated.h"

class UProgressBar;
class UTextBlock;
class UWidgetAnimation;

UCLASS()
class MYGAME_API UMyHUDWidget : public UUserWidget
{
    GENERATED_BODY()

public:
    void SetHealthDisplay(float CurrentHealth, float MaxHealth);
    void PlayDamageFlash();

protected:
    // 1. 强制绑定：蓝图子类中必须存在完全同名、同类型的控件，否则蓝图编译直接报错
    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UProgressBar> HealthBar;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UTextBlock> HealthText;

    // 2. 可选绑定：允许某些变体蓝图不放这个控件，但 C++ 访问前必须 IsValid() 判空
    UPROPERTY(meta = (BindWidgetOptional))
    TObjectPtr<UTextBlock> SubTitleText;

    // 3. 动画绑定：必须加 Transient！否则蓝图编译直接报错
    UPROPERTY(Transient, meta = (BindWidgetAnim))
    TObjectPtr<UWidgetAnimation> DamageFlashAnim;

    // 若动画非必需，可用 BindWidgetAnimOptional（同样必须加 Transient）
    UPROPERTY(Transient, meta = (BindWidgetAnimOptional))
    TObjectPtr<UWidgetAnimation> LowHealthLoopAnim;
};
```

```cpp
// MyHUDWidget.cpp
#include "MyHUDWidget.h"
#include "Animation/WidgetAnimation.h"
#include "Components/ProgressBar.h"
#include "Components/TextBlock.h"

void UMyHUDWidget::SetHealthDisplay(float CurrentHealth, float MaxHealth)
{
    const float SafeMax = FMath::Max(MaxHealth, 1.0f);
    const float Percent = FMath::Clamp(CurrentHealth / SafeMax, 0.0f, 1.0f);

    if (IsValid(HealthBar))
    {
        HealthBar->SetPercent(Percent);
    }

    if (IsValid(HealthText))
    {
        HealthText->SetText(FText::Format(
            FText::FromString(TEXT("{0} / {1}")),
            FText::AsNumber(FMath::RoundToInt(CurrentHealth)),
            FText::AsNumber(FMath::RoundToInt(SafeMax))
        ));
    }

    if (IsValid(SubTitleText))
    {
        SubTitleText->SetText(Percent < 0.25f
            ? FText::FromString(TEXT("生命危急"))
            : FText::GetEmpty());
    }
}

void UMyHUDWidget::PlayDamageFlash()
{
    if (IsValid(DamageFlashAnim))
    {
        PlayAnimation(DamageFlashAnim, 0.0f, 1, EUMGSequencePlayMode::Forward, 1.0f);
    }
}
```

### 三种绑定的严格规则与常见报错

| 元数据 | 蓝图缺少同名资产时 | 核心注意事项 |
| :--- | :--- | :--- |
| **`meta = (BindWidget)`** | **蓝图编译直接报错** | 强契约：大小写必须完全一致、类型必须兼容（如 `UProgressBar` 对 `ProgressBar`） |
| **`meta = (BindWidgetOptional)`** | 编译通过，运行时为 `nullptr` | C++ 使用前必须 `IsValid()` 判空 |
| **`Transient, meta = (BindWidgetAnim)`** | **蓝图编译直接报错** | **漏掉 `Transient` 也会直接编译报错**（动画绑定指针由运行时注入，禁止被序列化） |

### 编辑器实操：创建 C++ 驱动 Widget Blueprint 的必做 5 步

1. **创建资产并指定 C++ 父类**：在 **Content Drawer** 空白处右键 → **`User Interface → Widget Blueprint`**，弹窗里直接搜索你写好的 C++ `UUserWidget` 子类（如 `MyHUDWidget`）作为父类创建 `WBP_MyHUD`；如果之前已用默认 `UserWidget` 建好，打开后点右上角 **`Graph` → 顶部工具栏 `Class Settings` → 右侧 `Parent Class`** 切换为你的 C++ 基类。
2. **分清右上角两个核心视图**：**`Designer`**（所见即所得的拖放排版界面）与 **`Graph`**（蓝图事件逻辑界面），日常调排版与绑定控件全在 `Designer` 里完成。
3. **拖入控件并精确重命名**：从左侧 **`Palette`** 面板拖入 `Progress Bar` / `Text`（对应 C++ `UTextBlock`） / `Button` 到画布，然后在左下 **`Hierarchy`** 面板选中它，按 `F2` **重命名为与 C++ `BindWidget` 变量名一字不差的名字**（如 `HealthBar`、`HealthText`），并顺手核对右侧 `Details` 顶部 **`Is Variable`** 勾选状态（`BindWidget` 依赖它暴露给变量绑定）。
4. **绑定 UI 动画（如用到 `BindWidgetAnim`）**：点左下角 **`Animations`** 面板（若界面上看不到，从顶部菜单 **`Window → Animations`** 打开）→ 点 **`+ Animation`** 新建动画并命名为与 C++ 一致（如 `DamageFlashAnim`）→ 选中该动画，在右侧 **`Timeline`** 点 `+ Track` 选中目标控件并添加属性轨道（如 `Render Opacity`）打关键帧。
5. **编译验收并保存**：点击左上角 **`Compile`**——出现**绿色对勾**代表所有 `BindWidget` / `BindWidgetAnim` 全部匹配成功；若报**红错**，通常是控件名拼写差一个字母、控件类型不匹配或漏写 `Transient`。确认绿勾后点 **`Save`**。

---

## 3. 创建、显示与多人安全检查

UI 只属于坐在屏幕前的本地玩家，标准位置是在自定义 **`APlayerController`**（或 `AHUD`）中创建并管理。

```cpp
// MyPlayerController.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/PlayerController.h"
#include "MyPlayerController.generated.h"

class UMyHUDWidget;

UCLASS()
class MYGAME_API AMyPlayerController : public APlayerController
{
    GENERATED_BODY()

protected:
    virtual void BeginPlay() override;

    // 在控制器蓝图子类中指定 WBP_MyHUD（绝不要传 UMyHUDWidget::StaticClass()，C++ 基类里没有任何排版控件！）
    UPROPERTY(EditDefaultsOnly, Category = "UI")
    TSubclassOf<UMyHUDWidget> HUDWidgetClass;

    // 必须加 UPROPERTY() 持有引用，防止 Widget 暂时离开视口时被 GC 回收
    UPROPERTY()
    TObjectPtr<UMyHUDWidget> HUDWidget;
};
```

```cpp
// MyPlayerController.cpp
#include "MyPlayerController.h"
#include "MyHUDWidget.h"

void AMyPlayerController::BeginPlay()
{
    Super::BeginPlay();

    // ✅ 铁律：只在本地玩家控制器上创建 UI！
    // Dedicated Server 没有屏幕，远程联机中服务器也持有每个客户端的 PlayerController 实例，不加这句会白建或报错
    if (!IsLocalController())
    {
        return;
    }

    if (HUDWidgetClass)
    {
        HUDWidget = CreateWidget<UMyHUDWidget>(this, HUDWidgetClass);
        if (IsValid(HUDWidget))
        {
            // ZOrder 越大显示越靠上（例如 HUD=0，背包=10，暂停菜单=50，全局弹窗=100）
            HUDWidget->AddToViewport(0);
        }
    }
}
```

### 高频踩坑对照

```cpp
// ❌ 坑 1：传了 C++ 基类 StaticClass()，没有蓝图 WidgetTree，所有 BindWidget 指针全为空
HUDWidget = CreateWidget<UMyHUDWidget>(this, UMyHUDWidget::StaticClass());

// ❌ 坑 2：高频开关的背包/菜单每次都重新 CreateWidget + RemoveFromParent，既浪费开销又容易触发重复绑定问题
// ✅ 正确做法：初次打开时 CreateWidget + AddToViewport，后续开关优先用 SetVisibility 切换：
MenuWidget->SetVisibility(ESlateVisibility::Collapsed);            // 隐藏（跳过布局与渲染）
MenuWidget->SetVisibility(ESlateVisibility::SelfHitTestInvisible); // 重新显示
```

---

## 4. 输入模式切换与鼠标控制

打开菜单或背包时，除了显示 Widget，还必须配合 `APlayerController::SetInputMode` 和 `SetShowMouseCursor` 切换鼠标与按键归属：

| 模式结构体 | 行为特点 | 典型用途 |
| :--- | :--- | :--- |
| **`FInputModeGameOnly`** | 所有键盘/鼠标移动全归游戏视角和角色，鼠标锁定并隐藏 | 正常游玩状态 |
| **`FInputModeUIOnly`** | 鼠标和键盘事件完全交由 Slate UI 处理，**阻断普通游戏输入** | 主菜单标题界面、强制弹窗 |
| **`FInputModeGameAndUI`** | 鼠标可点击 UI 按钮，**未消费的按键仍可传给游戏/Enhanced Input** | 暂停菜单、背包、小地图标点（玩家可再次按 `Esc`/`Tab` 关闭） |

```cpp
void AMyPlayerController::ApplyGameInputMode()
{
    FInputModeGameOnly InputMode;
    SetInputMode(InputMode);
    SetShowMouseCursor(false);
}

void AMyPlayerController::ApplyMenuInputMode(UUserWidget* FocusWidget)
{
    FInputModeGameAndUI InputMode;
    if (IsValid(FocusWidget))
    {
        InputMode.SetWidgetToFocus(FocusWidget->TakeWidget());
    }
    InputMode.SetLockMouseToViewportBehavior(EMouseLockMode::DoNotLock);
    // 防止在窗口内点击空白处拖动时鼠标光标突然消失
    InputMode.SetHideCursorDuringCapture(false);

    SetInputMode(InputMode);
    SetShowMouseCursor(true);
}
```

> **经典踩坑提醒**：如果你在打开暂停菜单时用了 `FInputModeUIOnly`，玩家再按键盘上的 `Esc` 键时，Enhanced Input 的 `IA_Pause` **根本收不到消息**（因为全被 UI 截断了），结果玩家按 `Esc` 关不掉菜单！需要二次按快捷键关闭的菜单，要么用 `FInputModeGameAndUI`，要么在暂停菜单 Widget 里重写 `NativeOnKeyDown` 手动响应 `EKeys::Escape`。

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] `BindWidget`、`BindWidgetOptional` 和 `BindWidgetAnim` 分别有什么编译约束？为什么 `BindWidgetAnim` 必须同时加 `Transient`？
- [ ] 为什么创建带 `BindWidget` 的 Widget 时必须传入蓝图类（`TSubclassOf<UMyHUDWidget>`），而不能直接传 `UMyHUDWidget::StaticClass()`？
- [ ] 在 `APlayerController::BeginPlay()` 里创建 HUD 时，为什么要先判断 `IsLocalController()`？不判断在多人或 Dedicated Server 下会发生什么？
- [ ] 打开暂停菜单后，为什么使用 `FInputModeUIOnly` 可能导致玩家再按 `Esc` 无法关闭菜单？`FInputModeGameAndUI` 是怎么解决这个问题的？
