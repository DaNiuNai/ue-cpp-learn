# 2.1 现代 C++ 核心特性在 UE5 中的实战用法

UE 5.4/5.5 默认已使用 **C++20** 标准编译项目。如果你只停留在老式 C++11 习惯，写 UE 代码会多出大量冗长样板；但反过来，如果照搬标准 C++ 教科书乱用 Lambda 或 `std::move`，又会一脚踩进 UE 的内存与生命周期陷阱。

这一节聚焦最常用的现代 C++ 特性，重点讲清**在 UE5 里怎么用才安全、地道**。

---

## 1. `auto` 与 C++17 结构化绑定

### `auto` 的克制使用原则

UE 官方编码规范并不鼓励满屏写 `auto`（所谓的 Almost Always Auto），因为阅读陌生业务代码时，隐藏真实类型会增加心智负担。推荐的划分标准很直接：

- ✅ **推荐使用 `auto`**：右侧类型已经一目了然（`Cast<T>`、`NewObject<T>`、`CreateDefaultSubobject<T>`），或迭代器/`TPair` 类型名冗长时。
- ❌ **避免使用 `auto`**：函数返回值类型不直观、或数值精度很关键时（如 `float` vs `double`、`int32` vs `int64`）。

```cpp
// ✅ 右侧类型一眼可见，省去重复书写
auto* MyChar = Cast<AMyCharacter>(HitActor);

// ❌ 读代码的人根本看不出 GetPowerScale() 返回的是 int32、float 还是 double
auto Scale = Weapon->GetPowerScale();
```

### 结构化绑定（C++17）遍历 `TMap`

在老写法里遍历 UE 的 `TMap`，需要不停写 `Pair.Key` 和 `Pair.Value`；用 C++17 结构化绑定可以直接解包：

```cpp
TMap<FName, int32> InventoryCounts;
InventoryCounts.Add(TEXT("Potion_HP"), 5);
InventoryCounts.Add(TEXT("Arrow_Iron"), 40);

// ✅ 推荐：加 const auto& 避免每次循环都拷贝键值（特别是 Value 为 FString 或大结构体时）
for (const auto& [ItemId, Count] : InventoryCounts)
{
	UE_LOG(LogTemp, Log, TEXT("道具: %s, 数量: %d"), *ItemId.ToString(), Count);
}

// 如果需要就地修改 Value，去掉 const（仍保留引用 &）
for (auto& [ItemId, Count] : InventoryCounts)
{
	Count *= 2;
}
```

---

## 2. `override`、`final`、`enum class` 与 `nullptr`

这四个关键字看似基础，但在庞大继承树的 UE 引擎里是防低级 Bug 的第一道防线：

- **`override`（重写虚函数必加）**：UE 的生命周期函数（`BeginPlay`、`Tick`、`EndPlay`、`GetLifetimeReplicatedProps` 等）全靠重写虚函数驱动。如果手滑拼错函数名，或者像 `GetLifetimeReplicatedProps(...) const` 这样**漏写末尾的 `const`**，没有 `override` 时编译器不会报错，而是静默当成一个新的无关函数，导致运行时死活不触发。加上 `override` 就能在编译期立刻抓出来。
- **`final`**：标记类不可再被继承（`class FMyHelper final`）或虚函数不可再被子类覆写，既表达架构边界，又方便编译器做去虚化优化。
- **`enum class`（强类型枚举）**：取代污染外层命名空间的传统 C `enum`。如果枚举需要通过 `UENUM(BlueprintType)` 暴露给蓝图，底层类型**必须显式指定为 `: uint8`**（第 3.2 节详述）。
- **`nullptr`**：彻底淘汰 `NULL` 和 `0`，避免整型与指针在函数重载时产生歧义。

```cpp
// ✅ 正确：强类型枚举 + 指定 uint8 底层类型，安全且兼容蓝图
UENUM(BlueprintType)
enum class EWeaponState : uint8
{
	Idle,
	Firing,
	Reloading
};

// ❌ 漏写 override 且漏了 const：悄悄变成了新函数，引擎永远不会调用它
// virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps);

// ✅ 加上 override，签名有任何偏差直接编译报错
virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;
```

---

## 3. Lambda 表达式与 UE 里的致命悬空陷阱

Lambda 在 UE5 里出场率极高：容器排序过滤（`Sort` / `FilterByPredicate`）、定时回调（`FTimerManager`）、异步加载回调、委托绑定等。

**核心分界线只有一条：这个 Lambda 是“当场同步执行完”，还是“留到以后异步执行”？**

### 3.1 同步 Lambda：按引用捕获安全高效

容器算法会在函数返回前立刻跑完 Lambda，因此用 `[&]` 或显式引用捕获既安全又零拷贝：

```cpp
TArray<int32> Scores = { 45, 92, 18, 76 };

// 按降序排序
Scores.Sort([](int32 A, int32 B)
{
	return A > B;
});

const int32 PassLine = 60;
TArray<int32> Passed = Scores.FilterByPredicate([PassLine](int32 Score)
{
	return Score >= PassLine;
});
```

### 3.2 异步 Lambda：捕获 `[&]` 或裸 `[this]` 是崩溃重灾区

当 Lambda 被交给 Timer 定时器、异步资产流加载或外部委托保存起来，准备几秒后才执行时，**绝对禁止按引用捕获局部变量（函数一返回栈帧就销毁了）**，也**不要直接捕获裸指针 `[this]`**。

原因很简单：假设你在某个敌人 Actor 上设了一个 3 秒后触发的定时器，但在第 1 秒这个敌人被打死并调用了 `Destroy()`，随后被 GC 回收。到第 3 秒定时器依然会执行 Lambda，此时里面的 `this` 已经指向一块被释放的非法内存，解引用直接整机崩溃。

```cpp
// ❌ 极其危险：2 秒内如果当前 Actor 被销毁并回收，回调执行时访问 this 直接崩溃
FTimerHandle TimerHandle;
GetWorldTimerManager().SetTimer(
	TimerHandle,
	[this]()
	{
		this->Explode();
	},
	2.0f,
	false
);
```

**UE5 中的两种标准安全写法**：

```cpp
// ✅ 写法 1（最推荐）：使用 FTimerDelegate::CreateWeakLambda
// UE 内部会自动对 this 构造弱引用；2 秒后如果 Actor 已销毁或待回收，回调直接安全跳过
FTimerHandle TimerHandle;
GetWorldTimerManager().SetTimer(
	TimerHandle,
	FTimerDelegate::CreateWeakLambda(this, [this]()
	{
		Explode();
	}),
	2.0f,
	false
);

// ✅ 写法 2（通用模式，适用于任何不支持 CreateWeakLambda 的纯回调接口）：显式捕获 TWeakObjectPtr
TWeakObjectPtr<AMyBombActor> WeakThis(this);
GetWorldTimerManager().SetTimer(
	TimerHandle,
	[WeakThis]()
	{
		// Get() 在对象已被销毁或标记待回收时会自动返回 nullptr
		if (AMyBombActor* StrongThis = WeakThis.Get())
		{
			StrongThis->Explode();
		}
	},
	2.0f,
	false
);
```

> `TWeakObjectPtr<T>` 是 UE 专门针对 `UObject` 的弱引用句柄，不阻止 GC 回收目标对象，却能随时安全探知目标是否还活着（第 5 章会完整展开智能指针家族）。

---

## 4. 移动语义：用 `MoveTemp` 替代 `std::move`

学过 C++11 的读者都知道，移动语义可以把临时对象内部的堆内存指针直接“偷”过来，避免像 `FString`、`TArray` 这类容器做昂贵的深拷贝。

但在 UE5 里，**请优先使用 `MoveTemp(Var)` 而不是 `std::move(Var)`**。两者运行时开销完全一致，但 `MoveTemp` 在编译期多做了一层极有价值的防呆检查：

```cpp
TArray<FString> MessageQueue;

FString BuildGreeting()
{
	return TEXT("Welcome to UE5");
}

void PushMessage(const FString& ConstMsg, FString TempMsg)
{
	// ✅ 正确：把 TempMsg 的堆缓冲区直接转移进数组，零深拷贝
	MessageQueue.Add(MoveTemp(TempMsg));
	// 注意：MoveTemp 之后不要再读取 TempMsg 的原有内容

	// ❌ 陷阱对比：对 const 变量调用 std::move 不会报错，但实际上悄悄退化成了深拷贝！
	MessageQueue.Add(std::move(ConstMsg)); // 能编过，但完全没触发移动

	// ✅ MoveTemp 会在编译期直接报错：MoveTemp called on a const object，当场揪出无效优化
	// MessageQueue.Add(MoveTemp(ConstMsg)); // static_assert 编译失败
}
```

同样地，对一个本来就是纯右值的表达式（如 `MoveTemp(BuildGreeting())`）调用 `MoveTemp` 也会编译报错——既防止画蛇添足，又避免破坏编译器的返回值优化（NRVO/RVO）。

> 顺带提醒：`MoveTempIfPossible` 是 `MoveTemp` 的宽松版，仅在写泛型模板代码（不确定模板参数是否可移动）时使用；普通业务代码一律用 `MoveTemp`。

---

## 5. `constexpr` 与 `if constexpr` 简述

### 用 `constexpr` 取代无类型 `#define` 常量

在头文件或类内部定义编译期常量时，用 `constexpr` 替代容易污染全局宏空间的 `#define`：

```cpp
// ❌ 宏没有作用域、不参与类型检查，调试器也看不到符号
#define MAX_INVENTORY_SLOTS 24

// ✅ 类型安全、遵循命名空间/类作用域、编译期求值零开销
constexpr int32 MaxInventorySlots = 24;
constexpr float MaxInteractDistanceCm = 300.0f;
```

### 用 `if constexpr`（C++17）简化模板分支

写泛型工具函数时，传统 `if` 要求两个分支的代码对所有模板类型都能编译通过；`if constexpr` 则会在编译期直接丢弃未命中的分支，无需借助晦涩的 SFINAE 或 `std::enable_if`：

```cpp
template <typename T>
FString DescribeObject(const T* Obj)
{
	if (!Obj)
	{
		return TEXT("Null");
	}

	// 编译期判断 T 是否派生自 UObject；非 UObject 类型编译时不会去检查 GetName() 是否存在
	if constexpr (TIsDerivedFrom<T, UObject>::Value)
	{
		return Obj->GetName();
	}
	else
	{
		return TEXT("Plain C++ Object");
	}
}
```

---

## 自测检查

合上本节，确认你能清楚回答以下 4 个问题：

- [ ] 用 C++17 结构化绑定遍历 `TMap<FName, FString>` 时，为什么应该写 `for (const auto& [Key, Value] : Map)` 而不是 `for (auto [Key, Value] : Map)`？
- [ ] 在 `GetWorldTimerManager().SetTimer` 的异步 Lambda 中直接写 `[this]` 会埋下什么隐患？用 `CreateWeakLambda` 或 `TWeakObjectPtr` 是怎么化解的？
- [ ] UE 为什么要单独造一个 `MoveTemp()` 来替代 `std::move()`？它能在编译期帮你抓出哪两类错误？
- [ ] 重写引擎虚函数时漏写 `override` 可能会导致什么难以察觉的 Bug？
