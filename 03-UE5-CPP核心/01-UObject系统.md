# 3.1 UObject 系统：为什么 UE5 的 C++ 长得不太一样

如果你学过一点标准 C++11，第一次打开 UE5 的 C++ 代码往往会有点懵：满屏的 `UCLASS()`、`UPROPERTY()`、`GENERATED_BODY()`，不让用 `new`，还要把一个根本没见过的 `xxx.generated.h` 塞在 `#include` 最后一行。

这一节只讲清楚一件事：**UE5 为什么要绕这么大弯子搞出 `UObject` 这套体系，以及它和标准 C++ 对象到底有什么本质区别。**

---

## 1. 为什么标准 C++ 不够用？

标准 C++ 编译完成后，几乎把类的结构信息全丢光了——程序在运行时既不知道某个类叫什么名字（RTTI 非常弱），也不知道它里面有哪些成员变量、什么类型、叫什么字段名。

但做游戏引擎时，你绕不开下面几件事：

- **编辑器面板**：把类里的 `float MoveSpeed` 自动画成 Details 面板里的输入框，策划改完数值不用重新编译。
- **垃圾回收（GC）**：游戏场景里成千上万个对象互相引用，引擎必须在运行时扫描对象里所有的指针，才能知道谁还能访问、谁可以回收。
- **序列化与蓝图**：自动把对象存成 `.uasset` 资源或游戏存档，以及让蓝图能直接读写 C++ 字段、调用 C++ 函数。
- **网络同步**：按字段把服务器上的对象状态同步给客户端。

这些全都需要**运行时反射（Reflection）**。标准 C++ 没有，Epic 的做法很直接：**在真正调用 C++ 编译器之前，先跑一个叫 UHT（Unreal Header Tool）的预处理器。**

```text
你的 .h 文件（带 UCLASS / UPROPERTY / UFUNCTION 宏）
        │
        ▼  1. UHT 扫描源码
自动生成 xxx.generated.h + xxx.gen.cpp（塞满反射元数据与胶水代码）
        │
        ▼  2. 交给 MSVC / Clang
正常按标准 C++ 编译链接
```

这就是 UE 反射系统的全部秘密——没有黑魔法，本质就是**靠代码生成补齐 C++ 缺失的反射**，而 `UObject` 就是这套反射与内存管理体系的公共基类。

---

## 2. UObject 管什么，不管什么？

先破一个常见误区：**`UObject` 不是 UE 里所有类的基类。**

UE 内部明确分成两套对象模型：

| 体系 | 代表类型 | 特点 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **`UObject` 体系** | `AActor`、`UActorComponent`、`UDataAsset`、`UGameInstance` | 有反射、受 GC 管理、可进编辑器/蓝图/网络同步，创建开销较高 | 场景物体、组件、资源资产、管理器、技能实例 |
| **普通 C++ / 值类型** | `FVector`、`FString`、`TArray`、`USTRUCT`、Slate 控件 | 不走 GC、可栈分配、内存紧凑、开销极低 | 数学向量、容器、配置结构体、纯算法数据结构 |

> 顺带一提：`USTRUCT` 虽然带了反射（也能在编辑器显示和网络同步），但它**不继承 `UObject`**，依然是普通的 C++ 结构体，按值拷贝、不走 GC。

在 `UObject` 体系内部，日常最常打交道的继承主干如下：

```text
UObject
├── UActorComponent            ← 挂在 Actor 上的逻辑组件（无场景位置）
│   └── USceneComponent        ← 带 Transform（位置/旋转/缩放）的组件
│       └── UPrimitiveComponent ← 可渲染、可碰撞的组件（StaticMesh / SkeletalMesh / 碰撞体）
├── AActor                     ← 能放进关卡（UWorld）的对象
│   ├── APawn                  ← 可被 Controller（玩家或 AI）控制的 Actor
│   │   └── ACharacter         ← 自带胶囊体、骨骼网格、角色移动组件的人形 Pawn
│   └── AGameModeBase          ← 关卡游戏规则（它也是 Actor，仅存在于服务器）
├── UGameInstance              ← 跨关卡存活的全局游戏实例
└── UDataAsset                 ← 纯数据配置资产
```

---

## 3. 一个合法 UObject 子类的硬性规矩

看一个最简的 `UObject` 子类头文件：

```cpp
// MyItemData.h
#pragma once

#include "CoreMinimal.h"
#include "UObject/Object.h"
#include "MyItemData.generated.h"  // 必须是最后一个 #include，UHT 强制校验

UCLASS()
class MYGAME_API UMyItemData : public UObject
{
    GENERATED_BODY()  // 展开 UHT 生成的反射声明、StaticClass() 等胶水代码

public:
    UMyItemData();

    // 只有加了 UPROPERTY()，反射系统、编辑器、序列化和 GC 才会知道它的存在
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Item")
    FString ItemName;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Item")
    int32 MaxStackCount = 1;

    // 只有需要暴露给蓝图、绑定动态委托、或作为 OnRep/RPC 时，才需要加 UFUNCTION()
    UFUNCTION(BlueprintCallable, Category = "Item")
    void ResetItem();
};
```

对照上面的代码，有四条必须遵守的规矩（以及它们背后的原因）：

1. **类名必须以 `U` 开头**（`AActor` 子类必须以 `A` 开头）：这不是代码风格建议，少了前缀 **UHT 会直接报编译错误**。反射系统靠前缀区分类型家族，并且在蓝图和编辑器 UI 中会自动隐藏前缀（`UMyItemData` 在编辑器里显示为 `MyItemData`）。
2. **`MYGAME_API` 宏**：在 Windows 上展开为 `__declspec(dllexport)` / `__declspec(dllimport)`，让其他模块能链接到这个类。项目里不需要跨模块暴露的内部类可以省去，但通常默认带上。
3. **`GENERATED_BODY()` 放类体最前面**：它会把 UHT 生成的代码注入类中，并且会把其后的默认访问权限置为 `private`（和标准 `class` 一致），所以后面需要显式写 `public:` / `protected:`。
4. **`xxx.generated.h` 必须是最后一个 `#include`**：生成的反射代码依赖前面所有头文件里的类型声明，顺序写错直接编译失败。

> **不要给每个普通函数都乱加 `UFUNCTION()`**：普通内部辅助函数不加 `UFUNCTION()` 完全没问题，还能减少多余的反射代码生成。`UPROPERTY()` 同理——但**只要成员是指向其他 `UObject` 的指针，就必须加 `UPROPERTY()`**（原因见下一节）。

---

## 4. C++11 开发者最容易踩的 3 个坑

以下三个点最容易让有标准 C++ 经验的新手直接翻车。

### 坑 1：不能 `new`、不能栈分配、不能写带参构造函数

```cpp
// ❌ 全部错误
UMyItemData StackItem;                     // 编译报错：UObject 禁止栈上构造
UMyItemData* RawItem = new UMyItemData();  // 危险：绕过了 UE 对象注册与 GC 管理，运行时崩给你看
```

**原因在于 CDO（Class Default Object，类默认对象）机制：**
引擎在启动加载模块时，会自动为每一个 `UClass` 创建一个全局唯一的默认样本对象（CDO），专门用来保存各个成员变量的默认值。以后每次你在运行时创建这个类的实例，UE 都是先从 CDO 拷贝默认属性，再执行初始化。

这直接带来两条推论：
- **不要给 `UObject` 写带业务参数的构造函数**：引擎自动创建 CDO 时只会调默认构造函数，根本不知道怎么给你传业务参数。需要传参初始化时，先创建对象，再调一个普通的 `Init(...)` 函数。
- **构造函数里不要写游戏逻辑**：构造函数在编辑器启动、热重载、生成 CDO 时都会运行，此时根本没有运行中的关卡，`GetWorld()` 可能为空。构造函数里只做默认值赋值和 `CreateDefaultSubobject` 创建默认组件。

**正确的创建方式按类型分为三种：**

```cpp
// ✅ 1. 创建普通 UObject：使用 NewObject<T>(Outer)
// 传入 this 作为 Outer，表示该对象逻辑上归属于当前对象
UMyItemData* Item = NewObject<UMyItemData>(this);
Item->ItemName = TEXT("生命药水");

// ✅ 2. 在 Actor / Component 的构造函数中创建默认子组件
MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));

// ✅ 3. 在关卡中生成 Actor（不能用 NewObject 生成 Actor！）
AMyProjectile* Proj = GetWorld()->SpawnActor<AMyProjectile>(ProjectileClass, SpawnLoc, SpawnRot);
```

---

### 坑 2：`Outer` 不是 GC 保护锁，`UPROPERTY()` 才是

UE 的垃圾回收采用**标记-清除（Mark and Sweep）**算法：

```text
根集（Root Set）：UWorld、UGameInstance、已加载 UPackage、AddToRoot() 对象
        │
        ▼ 沿引擎内部引用（如 UWorld → ULevel → AActor）与 UPROPERTY() 指针链向下扫描
所有能被扫描到的对象 ──→ 标记为“可达”（存活）
扫描不到的对象       ──→ 判定为垃圾（本轮 GC 销毁释放）
```

这里有**两个极高频的误解**：

1. **误解一：“我调用 `NewObject<UMyItemData>(this)` 把当前 Actor 设为 `Outer` 了，Actor 活着它就不会被回收。”**
   **错！** `Outer` 只决定对象的逻辑包路径和向上查找 `GetWorld()` 的上下文链，**`Outer` 本身不构成 GC 强引用**。只要没有任何 `UPROPERTY()`（或引擎引用收集器）指向这个新对象，下一次 GC（默认每隔约 60 秒触发一次）照样把它收走，你的裸指针立刻变成野指针。
2. **误解二：“加了 `UPROPERTY()` 的指针就在根集里。”**
   不准确。`UPROPERTY()` 不是根集，它是 GC 标记阶段顺着往下爬的**边（引用链）**。如果对象 A 本身已经不可达了，A 里面带 `UPROPERTY()` 指向的 B 也会和 A 一起被回收。

```cpp
UCLASS()
class MYGAME_API AMyHero : public ACharacter
{
    GENERATED_BODY()

private:
    // ✅ 正确：UPROPERTY() 让 GC 能追踪到这个引用
    // UE5 推荐在成员变量中使用 TObjectPtr<T> 替代裸指针（编辑器下支持按需加载与访问追踪，打包后基本零开销）
    UPROPERTY()
    TObjectPtr<UMyItemData> EquippedItem;

    // ❌ 错误：没有 UPROPERTY()！GC 根本看不到它，几十秒后对象被回收，再次访问直接崩溃
    UMyItemData* DangerousItem = nullptr;
};
```

> **指针书写约定**：UE5 中，**类的 `UPROPERTY()` 成员变量**推荐使用 `TObjectPtr<T>`；**函数参数和局部变量**依然写标准裸指针 `T*`（如 `void Equip(UMyItemData* NewItem)`）。

---

### 坑 3：判空别只用 `!= nullptr`，销毁别乱调 `delete`

在标准 C++ 里，你 `delete Ptr; Ptr = nullptr;` 后指针立刻为空。但 UE 里销毁一个 Actor（调 `Actor->Destroy()`）或标记对象废弃（调 `Obj->MarkAsGarbage()`）时，**内存不会当场释放**，而是先把对象打上“待回收（Garbage）”标记，等到下一次 GC 才真正清理并把引用它的 `UPROPERTY()` 指针自动置空。

在这段空窗期里，指针**不是 `nullptr`**，但对象逻辑上已经死了！

```cpp
// ❌ 不安全：对象可能刚调过 Destroy()，指针还没置空，但已经处于待回收状态
if (TargetActor != nullptr)
{
    TargetActor->TakeDamage(...);
}

// ❌ 危险且多余：如果 TargetActor 本身是 nullptr，解引用直接空指针崩溃
if (TargetActor->IsValidLowLevel()) { ... }

// ✅ 正确：同时检查非空 + 未被标记为待回收（UE5 业务代码判空的唯一标准做法）
if (IsValid(TargetActor))
{
    TargetActor->DoSomething();
}
```

同样，**普通 `UObject` 不要手动销毁**：

- 绝不能写 `delete Obj;`（破坏 GC 内存管理，直接崩溃）。
- 不要在业务代码里直接调用 `Obj->ConditionalBeginDestroy()`（引擎内部生命周期流程，手调容易引发状态错乱）。
- **正确做法**：直接把持有它的 `UPROPERTY()` 指针设为 `nullptr`（或从 `TArray` 中移除），断掉所有强引用，让 GC 在合适时机自动清理即可。如果确实希望它立刻在逻辑上失效（让所有 `IsValid()` 返回 `false`），调用 `Obj->MarkAsGarbage()`。

---

## 5. UObject 生命周期与操作速查

| 场景 | 正确做法 | 说明 |
| :--- | :--- | :--- |
| 创建普通 `UObject` | `NewObject<UMyObj>(Outer)` | 记得立刻存进 `UPROPERTY()` 成员，否则会被 GC |
| 创建默认组件 | `CreateDefaultSubobject<UMyComp>(TEXT("Name"))` | 仅限 Actor/Component 构造函数中使用 |
| 生成场景 `AActor` | `GetWorld()->SpawnActor<AMyActor>(...)` | 关卡会自动持有该 Actor 的引用 |
| 长期持有 `UObject` | `UPROPERTY() TObjectPtr<UMyObj> Ptr;` | 保证 GC 可达 |
| 判空校验 | `IsValid(Ptr)` | 同时检查非空与非待回收状态 |
| 销毁 `AActor` | `Actor->Destroy()` | 从关卡移除并等待 GC 回收 |
| 销毁组件 | `Comp->DestroyComponent()` | 注销组件并等待 GC 回收 |
| 销毁普通 `UObject` | 断掉所有 `UPROPERTY()` 引用（设 `nullptr`） | 必要时配合 `MarkAsGarbage()` 使其立即逻辑失效 |

---

## 自测检查

合上页面，确认你能用自己的话说清下面 4 个问题：

- [ ] UHT 是干什么的？为什么 `xxx.generated.h` 必须放在所有 `#include` 的最后？
- [ ] 什么是 CDO？为什么不要给 `UObject` 写带业务参数的构造函数，也不要在构造函数里调用 `GetWorld()` 做场景逻辑？
- [ ] 为什么调用了 `NewObject<UMyItemData>(this)` 之后，不把返回值存进 `UPROPERTY()` 依然会触发野指针崩溃？
- [ ] 为什么对 `UObject` 指针判空必须用 `IsValid(Ptr)` 而不是 `Ptr != nullptr`？
