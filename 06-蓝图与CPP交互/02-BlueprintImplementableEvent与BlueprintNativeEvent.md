# 6.2 ImplementableEvent、NativeEvent 与接口

上一节解决了“蓝图调 C++”，这一节解决反方向的问题：**当 C++ 算完核心逻辑后，如何把扩展权交回给蓝图，以及如何设计一套 C++ 和蓝图都能实现、且互调不翻车的接口（`UINTERFACE`）。**

---

## 1. C++ 回调蓝图的两种方式

```text
BlueprintImplementableEvent ──→ C++ 只定签名（绝不写实现体），蓝图全权实现；蓝图不写则静默空跑
BlueprintNativeEvent        ──→ C++ 写默认实现（Func_Implementation），蓝图可选重写并可调回父类
```

### 1.1 `BlueprintImplementableEvent`：纯表现留白

当你只需要 C++ 在某个时机喊一声“升级了 / 血量危险了”，具体弹什么 UI、播什么粒子完全交给美术/策划在蓝图里自由发挥，用 `BlueprintImplementableEvent`：

```cpp
// MyHero.h 片段
UCLASS(Blueprintable)
class MYGAME_API AMyHero : public ACharacter
{
    GENERATED_BODY()

protected:
    // 只写声明，绝对不能在 .cpp 里写 OnLevelUpVisual 的函数体（UHT 会生成转发代码，手写实现会直接报错）
    UFUNCTION(BlueprintImplementableEvent, Category = "Hero|Events")
    void OnLevelUpVisual(int32 NewLevel);

    // 带返回值时务必小心：如果蓝图没有实现，调用它会直接返回默认零值（这里即 false）！
    UFUNCTION(BlueprintImplementableEvent, Category = "Hero|Events")
    bool CanTriggerSpecialEffect() const;
};
```

C++ 里直接按原函数名调用 `OnLevelUpVisual(CurrentLevel);` 即可。

### 1.2 `BlueprintNativeEvent`：C++ 兜底 + 蓝图按需定制

如果一个行为在 C++ 里应该有默认实现（哪怕策划忘了在蓝图重写也能正常运行），同时又允许蓝图子类覆盖或追加表现，用 `BlueprintNativeEvent`：

```cpp
// CombatBase.h
UCLASS(Blueprintable)
class MYGAME_API ACombatBase : public AActor
{
    GENERATED_BODY()

public:
    // 1. 基类头文件只写原函数声明；UE5 UHT 会在 GENERATED_BODY() 里自动生成 virtual PlayHitReaction_Implementation(...)
    //    不要在同一个基类头文件里重复手写 PlayHitReaction_Implementation 声明！
    UFUNCTION(BlueprintNativeEvent, Category = "Combat")
    void PlayHitReaction(float DamageAmount);
};
```

```cpp
// CombatBase.cpp
void ACombatBase::PlayHitReaction_Implementation(float DamageAmount)
{
    // C++ 默认实现：即使蓝图什么都不写，也能正常运作
    UE_LOG(LogTemp, Log, TEXT("[%s] 触发默认受击反应，伤害：%.1f"), *GetName(), DamageAmount);
}

void ACombatBase::ReceiveHit(float DamageAmount)
{
    // 2. 调用时永远调用原函数名！绝对不要直接调用 PlayHitReaction_Implementation(...)，
    //    否则引擎会绕过反射分发，直接跳过蓝图里的重写逻辑！
    PlayHitReaction(DamageAmount);
}
```

**当 C++ 子类也要重写默认实现时**：在子类 `.h` 里覆盖 `_Implementation`（不要重复写 `UFUNCTION(BlueprintNativeEvent)`）：

```cpp
// BossEnemy.h
UCLASS()
class MYGAME_API ABossEnemy : public ACombatBase
{
    GENERATED_BODY()

public:
    virtual void PlayHitReaction_Implementation(float DamageAmount) override;
};

// BossEnemy.cpp
void ABossEnemy::PlayHitReaction_Implementation(float DamageAmount)
{
    Super::PlayHitReaction_Implementation(DamageAmount); // 保留父类默认行为
    UE_LOG(LogTemp, Log, TEXT("Boss 进入霸体反击逻辑"));
}
```

**在蓝图子类中保留 C++ 默认逻辑**：在蓝图里添加该事件/函数的重写节点后，右键点击节点选择 **`Add Call to Parent Function`**，编辑器会生成一个棕橙色的 `Parent: PlayHitReaction` 节点；把它连进执行流，就能“先跑 C++ 默认实现，再追加蓝图粒子/镜头震动”。

---

## 2. 蓝图里的两种形态：Event 节点 vs Function 重写

很多新手声明完 `BlueprintImplementableEvent` 或 `BlueprintNativeEvent` 后，在蓝图事件图表右键怎么也搜不到它——原因通常在于**函数签名决定它在蓝图里的形态**：

| 函数签名特征 | 蓝图中的呈现形式 | 蓝图里怎么添加 | 是否支持 `Delay` 等异步节点 |
| :--- | :--- | :--- | :--- |
| 返回 `void` 且**没有**非 `const` 引用输出参数 | **Event 节点**（事件图表红色节点） | 在 Event Graph 右键搜索 `Event <函数名>` | ✅ 支持 |
| **有返回值**，或带有非 `const` 引用输出参数 | **Function 重写**（独立函数图表） | 左侧 `My Blueprint → Functions` 栏点击 `Override` 下拉选择 | ❌ 不支持 |

再对照一下两个说明符的选型差异：

| 对比维度 | `BlueprintImplementableEvent` | `BlueprintNativeEvent` |
| :--- | :--- | :--- |
| C++ 默认实现 | ❌ 禁止写函数体 | ✅ 必须实现 `FuncName_Implementation` |
| 蓝图未重写时行为 | 静默空跑（返回值返回零值） | 执行 C++ 的 `_Implementation` |
| 蓝图能否调回父类 | ❌ 不能 | ✅ 右键 `Add Call to Parent Function` |
| 典型用途 | 纯通知、纯美术表现钩子 | 有保底玩法逻辑且允许蓝图覆写的扩展点 |

---

## 3. UE 接口避坑指南：`UINTERFACE` + `IInterface`

当玩家按交互键 `E` 时，面前可能是门、宝箱、NPC、掉落物或治疗祭坛——它们继承自完全不同的类，不能靠 `Cast<ADoor>` / `Cast<AChest>` 写一长串 `if-else`。这就是接口存在的意义。

### 3.1 为什么 UE 接口必须写“一对类”？

UE 反射系统只能识别 `UObject` 派生类，但 C++ 不能多重继承两个 `UObject`。Epic 的解法是拆成一对搭档：

- **`UInteractableInterface : public UInterface`**：空壳类，专门供 UHT 生成反射元数据、让蓝图 `Class Settings → Implemented Interfaces` 能搜到它。
- **`IInteractableInterface`**：真正的接口类（**不继承 `UObject`，也不要继承 `IInterface`**），所有接口方法都写在这里。

```cpp
// InteractableInterface.h
#pragma once

#include "CoreMinimal.h"
#include "UObject/Interface.h"
#include "InteractableInterface.generated.h"

// 反射壳：MinimalAPI 导出反射元数据，Blueprintable 允许纯蓝图类实现此接口
UINTERFACE(MinimalAPI, Blueprintable)
class UInteractableInterface : public UInterface
{
    GENERATED_BODY()
};

// 真实接口类：同时标 BlueprintNativeEvent + BlueprintCallable，让 C++ 和蓝图都能实现也能调用
class MYGAME_API IInteractableInterface
{
    GENERATED_BODY()

public:
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Interaction")
    void Interact(AActor* Interactor);

    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Interaction")
    FText GetInteractPrompt() const;
};
```

C++ 类实现该接口时，采用多重继承并重写 `_Implementation`：

```cpp
// InteractiveDoor.h 片段
UCLASS()
class MYGAME_API AInteractiveDoor : public AActor, public IInteractableInterface
{
    GENERATED_BODY()

public:
    virtual void Interact_Implementation(AActor* Interactor) override;
    virtual FText GetInteractPrompt_Implementation() const override;
};
```

**纯蓝图类如何添加并实现这个 C++ 接口？**（精确面板路径）：

1. 打开目标蓝图（如纯蓝图 Actor `BP_LootChest`），点击顶部工具栏的 **`Class Settings`**。
2. 在右侧 **Details** 面板找到 **`Interfaces → Implemented Interfaces`**，点击 **`Add`**，搜索并选择 **`InteractableInterface`**。
3. 点击左上角 **`Compile`**（必须编译一次，接口方法才会刷新进左侧列表）。
4. 展开左侧 **`My Blueprint → Interfaces`** 栏，可以看到刚接入的接口方法：
   - 无返回值的方法（如 `Interact`）：右键选择 **`Implement Event`**（或直接双击），编辑器会在 Event Graph 自动生成红色的 `Event Interact` 节点；
   - 有返回值的方法（如 `GetInteractPrompt`）：右键选择 **`Implement Function`**（或直接双击），会打开独立的函数图表供你填写返回值。

### 3.2 头号大坑：为什么 `Cast<IInteractableInterface>(Actor)` 会返回 `nullptr`？

这是几乎所有 UE C++ 初学者都会踩一次的血坑：

- 如果 `TargetActor` 是上面那样用 C++ 多重继承 `public IInteractableInterface` 写的类，`Cast<IInteractableInterface>(TargetActor)` 可以转成功。
- **但如果策划新建了一个纯蓝图 Actor（比如 `BP_LootChest`），并在蓝图编辑器 `Class Settings → Implemented Interfaces` 里添加了 `InteractableInterface`**：它在 C++ 内存布局里**根本没有继承 `IInteractableInterface`**！此时 **`Cast<IInteractableInterface>(TargetActor)` 永远返回 `nullptr`！**
- 而且即便 `Cast` 成功了，对 `BlueprintNativeEvent` 接口方法直接写 `InterfacePtr->Interact(...)` 也会在运行期直接触发引擎断言崩溃！

### 3.3 唯一正确的 C++/蓝图全兼容调用姿势

无论目标是在 C++ 里实现的接口，还是在纯蓝图里实现的接口，C++ 调用方**永远只用下面这两步**：

```cpp
// ❌ 错误：面对纯蓝图实现接口的 Actor 会直接返回 nullptr，且无法安全调 BlueprintNativeEvent
if (IInteractableInterface* Interactable = Cast<IInteractableInterface>(TargetActor))
{
    Interactable->Interact(this); // 危险！运行时触发断言崩溃
}

// ✅ 唯一正确做法：用 U 类判实现 + 用 I::Execute_函数名 静态方法调用
void TryInteract(AActor* TargetActor, AActor* Interactor)
{
    if (!IsValid(TargetActor))
    {
        return;
    }

    // 1. 判断是否实现接口：模板参数必须是 U 开头的反射壳类！
    //    （等价蓝图友好写法：UKismetSystemLibrary::DoesImplementInterface(TargetActor, UInteractableInterface::StaticClass())）
    if (TargetActor->Implements<UInteractableInterface>())
    {
        // 2. 调用接口方法：用 I 开头的接口类 ::Execute_<原函数名>(目标对象, 原参数...)
        const FText Prompt = IInteractableInterface::Execute_GetInteractPrompt(TargetActor);
        UE_LOG(LogTemp, Log, TEXT("执行交互：%s"), *Prompt.ToString());

        IInteractableInterface::Execute_Interact(TargetActor, Interactor);
    }
}
```

> **速记口诀**：判实现用 **`U` 类**（`Target->Implements<UMyInterface>()`），真调用用 **`I` 类 + `Execute_`**（`IMyInterface::Execute_Foo(Target, Args...)`）。养成习惯，以后永远不会出现“C++ 物体能交互、纯蓝图物体按烂 E 键没反应”的灵异 Bug。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] `BlueprintNativeEvent` 的默认实现函数为什么必须加 `_Implementation` 后缀，而 C++ 触发它时为什么又必须调用不带后缀的原函数名？
- [ ] 为什么一个返回 `bool` 的 `BlueprintImplementableEvent` 在蓝图事件图表右键搜不到 Event 节点？应该去哪里重写它？
- [ ] 为什么在 UE 中声明一个可被蓝图使用的接口必须写 `UMyInterface` 和 `IMyInterface` 两个类？
- [ ] 为什么对一个在蓝图里实现了 `InteractableInterface` 的 Actor 调用 `Cast<IInteractableInterface>(Actor)` 会返回 `nullptr`？唯一兼容 C++ 与蓝图双端的判断与调用写法是什么？
