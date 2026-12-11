# 8.1 UMG 基础：Slate 底层、生命周期与布局避坑

UE5 里做游戏界面用的是 **UMG（Unreal Motion Graphics）**。很多有 C++ 经验的新手把 UMG 当成“拖拽画界面的蓝图工具”，一上手就到处套 `CanvasPanel`、把按钮绑定全塞进 `NativeConstruct()`，结果界面反复开关后按钮点一次触发好几次、列表一多帧率骤降。

这一节先讲清 UMG 背后的架构，再把 **`UUserWidget` 最容易踩爆的生命周期坑** 和容器选型原则讲透。

---

## 1. Slate 与 UMG 是什么关系？

UE5 的 UI 体系明确分为两层：

```text
┌───────────────────────────────────────────────────────────┐
│  UMG（UWidget / UUserWidget）                              │
│  · 继承 UObject，受 GC 管理、带反射、支持蓝图与可视化设计器   │
│  · 负责游戏运行时 UI（HUD、背包、菜单、弹窗）                │
├───────────────────────────────────────────────────────────┤
│  Slate（SWidget，如 SButton / STextBlock / SOverlay）      │
│  · 纯 C++ 底层 UI 框架，不继承 UObject，用 TSharedPtr 管理  │
│  · UE 编辑器本身的所有面板、菜单栏全都是直接用 Slate 写的     │
└───────────────────────────────────────────────────────────┘
```

关键结论：**UMG 控件本质上是 Slate 控件的 `UObject` 外壳**。每个 `UWidget` 内部都维护着一个 `TSharedPtr<SWidget>`：

- 当你调用 `CreateWidget()` 时，引擎创建了 `UUserWidget` 这个 `UObject` 和里面的控件树（`WidgetTree`）；
- 当你调用 `AddToViewport()` 时，引擎才真正构建（或重建）底层对应的 Slate 控件树并挂到视口上；
- 当你调用 `RemoveFromParent()` 时，底层 Slate 控件被销毁释放，但**只要 C++ 里还有 `UPROPERTY()` 指针引用这个 `UUserWidget`，它本身依然活在内存里**，下次还能再次 `AddToViewport()`。

理解了这一点，下面的生命周期陷阱立刻豁然开朗。

---

## 2. `UUserWidget` 核心生命周期与最大陷阱

一个 `UUserWidget` 从创建到离场的关键 C++ 虚函数按顺序如下：

```text
CreateWidget<UMyWidget>()
        │
        ▼
NativeOnInitialized()   ← 全生命周期【只调用一次】（WidgetTree 就绪，最适合绑子控件事件）
        │
AddToViewport() ───────────────────────────┐
        │                                  │
        ▼                                  │
NativePreConstruct(bool IsDesignTime)      │ 每次重新 AddToViewport()
        │                                  │ 都会再次经过这一段！
        ▼                                  │
NativeConstruct()       ← 每次进入视口都调用 │
        │                                  │
        ▼                                  │
NativeTick(...)         ← 每帧调用（尽量别用）│
        │                                  │
RemoveFromParent()                         │
        │                                  │
        ▼                                  │
NativeDestruct()        ← 每次离开视口都调用 ┘
```

### 最大陷阱：把子按钮绑定写在 `NativeConstruct()` 里

假设你做了一个背包或暂停菜单，为了省去反复创建的开销，把它缓存为成员变量，打开时 `AddToViewport()`、关闭时 `RemoveFromParent()`：

```cpp
// ❌ 经典深坑：每次 AddToViewport() 都会再执行一次 NativeConstruct()
// 第二次打开菜单时，ResumeButton->OnClicked 被重复 AddDynamic，Development 下直接触发 ensure 报错，
// 且点一次按钮会连续触发多次回调！
void UMyPauseMenu::NativeConstruct()
{
    Super::NativeConstruct();

    if (IsValid(ResumeButton))
    {
        ResumeButton->OnClicked.AddDynamic(this, &UMyPauseMenu::OnResumeClicked);
    }
}

// ✅ 正确做法：内部子控件（Button / Slider / CheckBox）的一次性事件绑定放进 NativeOnInitialized()
void UMyPauseMenu::NativeOnInitialized()
{
    Super::NativeOnInitialized();

    if (IsValid(ResumeButton))
    {
        ResumeButton->OnClicked.AddDynamic(this, &UMyPauseMenu::OnResumeClicked);
    }
}
```

**生命周期分工铁律：**

| 虚函数 | 调用次数 | 正确用途 |
| :--- | :--- | :--- |
| **`NativeOnInitialized()`** | 整个对象存活期**仅一次** | 绑定内部子控件事件（`OnClicked` / `OnValueChanged`）、初始化不会变化的缓存数据 |
| **`NativePreConstruct(bool IsDesignTime)`** | 编辑器设计器刷新 + 每次 `AddToViewport()` | 按配置刷新文字/颜色/尺寸，实现在设计器里所见即所得（用 `IsDesignTime` 跳过游戏逻辑） |
| **`NativeConstruct()`** | **每次 `AddToViewport()` 都调用** | 播放入场动画、订阅外部动态对象（如当前 Pawn/Component）的委托、重置临时状态 |
| **`NativeDestruct()`** | **每次 `RemoveFromParent()` 都调用** | 与 `NativeConstruct()` 成对清理：解绑外部对象委托、清除定时器句柄 |
| **`NativeTick(...)`** | 显示期间每帧调用 | **尽量不要重写**。UI 刷新应由数据变化事件驱动（见 8.3 节），不要每帧空转 |

> 补充：如果一定要在 `NativeConstruct()` 中做某次绑定，必须用 `AddUniqueDynamic` 或在 `NativeDestruct()` 里配对调用 `RemoveDynamic` / `RemoveAll(this)`。

### `NativePreConstruct` 的正确用法：设计器实时预览防崩

如果你写了一个带标题的自定义按钮基类，希望美术在 UMG 设计器里改完 `ButtonLabel` 属性后**不用运行游戏就能立刻看到效果**，就把样式刷新写在 `NativePreConstruct(bool IsDesignTime)` 里：

```cpp
void UMyLabeledButton::NativePreConstruct(bool IsDesignTime)
{
    Super::NativePreConstruct(IsDesignTime);

    // 视觉样式刷新：编辑期与运行期都安全执行
    if (IsValid(LabelText))
    {
        LabelText->SetText(ButtonLabel);
    }

    // ✅ 关键防线：编辑期没有运行中的 PlayerController / GameInstance，涉及游戏世界逻辑必须跳过
    if (IsDesignTime)
    {
        return;
    }

    // 仅运行期执行的预备逻辑...
}
```

---

## 3. 布局容器、分辨率适配与性能避坑

### 不要无脑万物套 `CanvasPanel`

在编辑器里，用来可视化拖拽排版 UI 的资产叫 **Widget Blueprint（控件蓝图，工程惯例以 `WBP_` 开头）**，它本质上就是 `UUserWidget` 的蓝图子类。新手打开控件蓝图最常犯的布局毛病，是**每个子 Widget、每个按钮组外面都套一层 `CanvasPanel`**。

- `CanvasPanel` 是自由画布容器，每次布局都要为所有子项解算锚点（Anchors）与偏移量，布局计算成本高于其他容器。
- UE5 新建 Widget Blueprint 时默认已经**不再自动放置根 `CanvasPanel`**，就是为了引导开发者按需选择更轻量的容器。

常用容器选型速查：

| 容器 | 职责与适用场景 |
| :--- | :--- |
| **`CanvasPanel`** | 全屏 HUD 顶层定位（左上血条、右上小地图、右下弹药），借助锚点贴边自适应；**不要在局部小控件里层层嵌套** |
| **`Overlay`** | 多元素层叠（血条底图 + 进度条 + 血量文字、图标 + 冷却遮罩），开销远低于 `CanvasPanel` |
| **`HorizontalBox` / `VerticalBox`** | 水平/垂直线性排布（菜单按钮列、技能图标栏），配合 `Spacer` 留白与 `Fill`/`Auto` 尺寸规则 |
| **`SizeBox`** | 强制约束单个子控件的宽/高（如固定图标为 `64×64`、限制弹窗最大宽度） |
| **`Border`** | 给单个子控件加背景图/纯色底框和统一内边距（`Padding`） |
| **`ScrollBox`** | 少量内容滚动（规则说明、设置项列表）；条目成百上千时改用 `UListView`（见 8.3 节） |

### 锚点（Anchors）与可见性（`ESlateVisibility`）

**Anchor（锚点）** 决定屏幕分辨率或宽高比改变（例如从 1080p 变成 4K 或 21:9 超宽屏）时，UI 控件跟着屏幕哪个角落贴边自适应。在 `CanvasPanel` 中放置 HUD 元素后，**选中该控件 → 右侧 `Details` 面板 → `Slot (Canvas Panel Slot) → Anchors`**，直接点开九宫格预设按需求选以下两类即可：
- **单点锚点**（四角/中心）：子控件保持固定像素尺寸，紧贴屏幕对应角落（如小地图贴右上角，记得把 `Alignment` 设为 `(1.0, 0.0)` 让控件向右对齐不跑出屏幕）。
- **拉伸锚点**（横向/纵向/全屏）：子控件四边距离屏幕边缘保持固定边距，随窗口宽高自动拉伸。

隐藏/显示控件时，`ESlateVisibility` 的 5 个枚举极容易选错：

| `ESlateVisibility` | 是否渲染 | 是否拦截鼠标点击 | 典型用途 |
| :--- | :---: | :---: | :--- |
| **`Visible`** | ✅ | ✅ | 可点击的按钮、弹窗遮罩层 |
| **`SelfHitTestInvisible`** | ✅ | 自身❌，子控件✅ | **全屏 HUD 根容器必选**（背景透明区不挡玩家鼠标点击场景，里面的按钮照常可点） |
| **`HitTestInvisible`** | ✅ | 自身和子控件全❌ | 纯展示控件（血条、准星、伤害飘字），减少 Slate 命中测试开销 |
| **`Hidden`** | ❌ | ❌ | 隐藏但**保留原有布局占位空间**（不让旁边的元素位移） |
| **`Collapsed`** | ❌ | ❌ | 彻底隐藏且**不占布局空间、跳过布局计算**（关闭/隐藏菜单的首选） |

### DPI 缩放与屏幕比例适配

很多新手疑惑：“我在编辑器里画了一个宽 `300px` 的血条，放到 4K 显示器上会不会缩成芝麻大小？”答案是**不会**——UE5 默认启用了 **DPI 缩放规则**（`Edit → Project Settings → Engine → User Interface → DPI Scaling`）：

- 默认规则为 **`Shortest Side`**，曲线基准为 `1080 → 1.0`：在 1080p 屏幕下缩放系数是 `1.0`；到了 2160p（4K）屏幕自动按 `2.0` 放大，到了 720p 窗口自动按 `0.667` 缩小。
- 因此，**统一按 `1920×1080` 作为设计参考分辨率**，再给边角控件选好 `CanvasPanel` 锚点，就能同时覆盖 720p、1080p、2K、4K 以及 21:9 带鱼屏。

### 大型界面的拆分与渲染缓存意识

- **按功能拆分成独立子 `UserWidget`**：不要把血条、小地图、任务栏、聊天框全堆进同一个 `WBP_MainHUD` 里。拆成 `WBP_HealthBar`、`WBP_MiniMap` 等独立子 Widget，既方便多人并行协作，也便于按模块复用。
- **静态复杂区域用 `InvalidationBox`**：对于内容极少变化但元素极多的静态面板（例如复杂装饰边框、固定属性说明页），套一层 `InvalidationBox` 可以缓存其 Slate 顶点几何，跳过每帧重绘计算；**但频繁变动的元素（如每帧跳动的倒计时）不要放进 `InvalidationBox`**，否则反复失效重建反而更慢。

---

## 4. 顺带一提：UE5 的 `CommonUI` 插件是什么？

在官方 Lyra 示例和商业跨平台项目里，你常会听到 **`CommonUI`**（`Edit → Plugins` 内置官方插件）。它不是用来取代 UMG 的，而是**建在 UMG 之上的生产级扩展框架**，主要解决原生 UMG 在多端开发时的三个痛点：

1. **键鼠与手柄无缝切换**：一套按钮样式与提示图标，检测到手柄输入自动把 `[E]` 换成 Xbox `X` / PS `□`。
2. **界面焦点路由栈**：用 `UCommonActivatableWidget` 和容器栈自动管理弹窗入栈/出栈时的输入焦点和返回键行为。
3. **统一样式资产**：用 `UCommonButtonStyle`、`UCommonTextStyle` 全局复用字体和按钮皮肤，避免美术改一个字号要翻遍 50 个蓝图。

**学习路线建议**：先用本章的原生 UMG 把 `UUserWidget` 生命周期、`BindWidget` 和事件驱动吃透；以后做主机/PC 双端正式项目时，迁移到 `CommonUI` 会非常顺滑。

---

## 自测检查

合上页面，确认你能清楚回答下面 4 个问题：

- [ ] UMG 和 Slate 是什么关系？调用 `RemoveFromParent()` 后，C++ 里用 `UPROPERTY()` 保存的 `UUserWidget` 指针会立刻失效吗？
- [ ] `NativeOnInitialized()` 和 `NativeConstruct()` 的核心区别是什么？把 `Button->OnClicked.AddDynamic` 写在 `NativeConstruct()` 里在什么场景下会出 Bug？
- [ ] 为什么 UE5 不建议在每个子 Widget 里都套一层 `CanvasPanel`？给一个“图标 + 数字角标”的小格子做排版，应该优先用什么容器？
- [ ] 全屏 HUD 的根容器应该设为 `Visible` 还是 `SelfHitTestInvisible`？关闭一个复用中的暂停菜单，设为 `Hidden` 和 `Collapsed` 有什么区别？
