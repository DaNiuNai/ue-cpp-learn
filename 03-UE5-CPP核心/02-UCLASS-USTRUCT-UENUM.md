# 3.2 UCLASS、USTRUCT 与 UENUM

上一节我们看到 UHT 通过代码生成给 C++ 补齐了运行时反射。告诉 UHT“要为哪些类型生成反射代码”的三个核心入口，就是 **`UCLASS`**、**`USTRUCT`** 和 **`UENUM`**。

新手最容易纠结“这个数据结构该做成 `UCLASS` 还是 `USTRUCT`？”以及“为什么蓝图里死活搜不到我写的枚举？”。这一节把三者的模型差异、高频说明符和真实踩坑一次讲清楚。

---

## 1. 一眼看清三者的本质差异

| 宏 | 命名前缀 | 内存模型 | 是否走 GC | 能否放进 `TArray` 值存储 | 典型定位 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`UCLASS`** | `U` / `A` | 堆分配、引用语义（只能用指针操作） | ✅ 是 | 仅存指针（`TArray<TObjectPtr<UItem>>`） | 有独立生命周期的对象、组件、场景物体、数据资产 |
| **`USTRUCT`** | `F` | **值语义**（栈或连续内存内联存放） | ❌ 否 | ✅ 直接连续存值（`TArray<FItemSlot>`） | 轻量数据包、属性组合、配置表行、网络同步载荷 |
| **`UENUM`** | `E` | 整数值（暴露蓝图时为 `uint8`） | ❌ 否 | ✅ | 有限状态、类型标签、位掩码开关 |

> **选型直觉**：如果一个东西只是“一组字段的打包”（比如伤害参数、背包格子数据、技能消耗），优先用 **`USTRUCT`**——无 GC 开销、内存连续、缓存友好；只有需要多态继承、`UFUNCTION()` 方法、作为独立 `.uasset` 资源资产或放进关卡时，才用 **`UCLASS`**。

---

## 2. `UCLASS`：类级反射与核心说明符

### 2.1 最容易搞混的一对：`Blueprintable` vs `BlueprintType`

这两个说明符名字很像，但管的是**完全不同的两件事**：

- **`Blueprintable`**：允许在编辑器里右键以它为父类**派生蓝图子类**。
- **`BlueprintType`**：允许它作为**蓝图里的变量类型、函数参数或返回值**使用。

```cpp
// 纯 UObject 子类默认既不可被蓝图继承，也不可作为蓝图变量类型；需要按需显式开启
UCLASS(Blueprintable, BlueprintType)
class MYGAME_API UMySkillEffect : public UObject
{
	GENERATED_BODY()
};
```

> **注意继承规则**：`AActor` 本身已经带了 `Blueprintable` 和 `BlueprintType`，且这两个标记会被子类自动继承，所以你继承 `AActor` 写个空的 `UCLASS()` 也能建蓝图子类。但直接继承 `UObject` 或 `UDataAsset` 时，想暴露给蓝图必须自己显式写上。

### 2.2 高频核心说明符速查

| 说明符 | 作用 | 常见用法 |
| :--- | :--- | :--- |
| `Abstract` | 标记为抽象基类，**禁止在编辑器里直接实例化或拖进关卡** | C++ 写好通用基类（如 `ABaseWeapon`），强迫策划只使用具体蓝图子类 |
| `NotBlueprintable` | 显式禁止派生蓝图子类（可覆盖父类的 `Blueprintable`） | 防止策划误派生底层核心系统类 |
| `Config = Game` | 允许该类带 `UPROPERTY(Config)` 的字段从 `DefaultGame.ini` 读写默认值 | 匹配参数、开关配置等无需重编代码即可调整的选项 |
| `HideCategories = (Rendering, Collision)` | 在 Details 面板隐藏指定的引擎自带分组 | 净化策划视角，藏掉用不着的渲染/碰撞杂项 |
| `ClassGroup = (Custom), meta = (BlueprintSpawnableComponent)` | **自定义 `UActorComponent` 必加** | 不加它，你在蓝图的 **Add Component** 列表里根本搜不到这个组件！ |

```cpp
// 自定义逻辑组件的标准 UCLASS 写法
UCLASS(ClassGroup = (Combat), meta = (BlueprintSpawnableComponent))
class MYGAME_API UHealthComponent : public UActorComponent
{
	GENERATED_BODY()
};

// 抽象基类 + 从 DefaultGame.ini 读取配置 + 隐藏无关面板分组
UCLASS(Abstract, Config = Game, HideCategories = (Rendering, Input))
class MYGAME_API ABaseInteractiveActor : public AActor
{
	GENERATED_BODY()
};
```

---

## 3. `USTRUCT`：值语义与 GC 追踪边界

`USTRUCT` 让普通 C++ 结构体也能接入 UE 反射系统（显示在 Details 面板、在蓝图里 Break/Make、参与存档和网络同步），同时保留纯 C++ 值类型的高性能。

```cpp
USTRUCT(BlueprintType)
struct MYGAME_API FWeaponConfig
{
	GENERATED_BODY()

	// 强烈建议给所有字段提供类内默认值，避免栈上构造出未初始化的随机垃圾值
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Weapon")
	FName WeaponId = NAME_None;

	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Weapon")
	float BaseDamage = 25.0f;

	// USTRUCT 内部也可以持有 UObject 指针，但必须加 UPROPERTY() 配合外层 GC 追踪
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Weapon")
	TObjectPtr<UStaticMesh> MeshAsset = nullptr;
};
```

**两条关于 `USTRUCT` 的硬性限制**：
1. 不能继承 `UObject`，也不能在里面写 `UFUNCTION()`（可以写普通 C++ 成员函数供 C++ 调用）。它可以单继承另一个 `USTRUCT`（最常见的是继承 `FTableRowBase` 用于 DataTable 数据表）。
2. **`USTRUCT` 本身不走 GC，它内部的 `UPROPERTY()` 指针只有在“整条外层引用链都加了 `UPROPERTY()`”时才受 GC 保护！**

看清这条引用链，避免掉进最隐蔽的野指针坑：

```text
✅ 受 GC 保护：
  UObject 子类 ──(UPROPERTY)──▶ FWeaponConfig ──(UPROPERTY)──▶ TObjectPtr<UStaticMesh>

❌ 不受 GC 保护（外层断链！）：
  UObject 子类 ──(漏了 UPROPERTY)──▶ FWeaponConfig ──(UPROPERTY)──▶ TObjectPtr<UStaticMesh>
```

```cpp
UCLASS()
class MYGAME_API AMyWeaponManager : public AActor
{
	GENERATED_BODY()

private:
	// ✅ 正确：外层数组有 UPROPERTY()，GC 会穿透进每个 FWeaponConfig 保护其中的 MeshAsset
	UPROPERTY()
	TArray<FWeaponConfig> SafeConfigs;

	// ❌ 危险：外层成员没加 UPROPERTY()，GC 根本看不见里面的 FWeaponConfig，MeshAsset 会被悄悄回收！
	TArray<FWeaponConfig> UnsafeConfigs;
};
```

### 3.1 `USTRUCT` 配合 DataTable 策划配表

游戏里大量静态数值表（怪物属性表、道具表、技能表）都用 `UDataTable` 管理。只要让你的 `USTRUCT` 继承 **`FTableRowBase`**（需 `#include "Engine/DataTable.h"`），策划就能在编辑器里新建 DataTable 资产，甚至直接导入 CSV / JSON 表格：

```cpp
#include "Engine/DataTable.h"

USTRUCT(BlueprintType)
struct MYGAME_API FEnemyStatsRow : public FTableRowBase
{
	GENERATED_BODY()

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Stats")
	FText EnemyName;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Stats", meta = (ClampMin = "1.0"))
	float MaxHealth = 100.0f;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Stats", meta = (ClampMin = "0.0"))
	float MoveSpeed = 400.0f;
};
```

---

## 4. `UENUM`：强类型枚举与位掩码

### 4.1 暴露给蓝图的硬性铁律：必须 `: uint8`

现代 UE5 C++ 统一使用强类型 `enum class`。只要你写了 `UENUM(BlueprintType)`，底层类型**必须显式指定为 `: uint8`**（蓝图只认单字节无符号枚举，最多 256 个枚举值，范围 `0～255`）。

```cpp
// ❌ 编译报错：UHT 拒绝把未指定 uint8 或指定为 int32 的枚举暴露给蓝图
// UENUM(BlueprintType)
// enum class EWrongState { Idle, Moving };

// ✅ 正确：强类型 enum class + 显式 : uint8 + UMETA 友好显示名
UENUM(BlueprintType)
enum class EItemRarity : uint8
{
	Common    UMETA(DisplayName = "普通"),
	Rare      UMETA(DisplayName = "精良"),
	Epic      UMETA(DisplayName = "史诗"),
	Legendary UMETA(DisplayName = "传说"),

	// 仅用于 C++ 计数的哨兵值，用 Hidden 防止策划在下拉菜单里误选
	Max       UMETA(Hidden)
};
```

### 4.2 位掩码（Bitflags）实战写法

当一个对象可以同时具备多种布尔属性（例如一件道具同时“可堆叠 + 可交易 + 可丢弃”）时，用位掩码枚举比声明一堆 `bool` 紧凑得多，还能在 Details 面板里渲染成多选复选框：

```cpp
UENUM(BlueprintType, meta = (Bitflags, UseEnumValuesAsMaskValuesInEditor = "true"))
enum class EItemFlags : uint8
{
	None      = 0      UMETA(Hidden),
	Stackable = 1 << 0 UMETA(DisplayName = "可堆叠"),
	Tradable  = 1 << 1 UMETA(DisplayName = "可交易"),
	Droppable = 1 << 2 UMETA(DisplayName = "可丢弃")
};
// 自动生成按位运算符（|、&、~ 等），供 C++ 代码直接使用
ENUM_CLASS_FLAGS(EItemFlags);
```

在类里将其暴露为编辑器多选框时，存储字段写 **`int32`** 并指定完整路径的 `BitmaskEnum`（UE 5.1+ 要求使用 `"/Script/模块名.枚举名"`，省略路径会触发 UHT 警告）：

```cpp
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Item",
	meta = (Bitmask, BitmaskEnum = "/Script/MyGame.EItemFlags"))
int32 ItemFlagMask = 0;
```

在 C++ 中判断位标志非常直观：

```cpp
const EItemFlags Flags = static_cast<EItemFlags>(ItemFlagMask);
if (EnumHasAnyFlags(Flags, EItemFlags::Tradable))
{
	// 允许进入交易行
}
```

---

## 自测检查

确认以下 4 个问题都能准确回答，再进入下一节：

- [ ] 为什么自定义 `UActorComponent` 如果只写一个空的 `UCLASS()`，在蓝图编辑器的 Add Component 列表里会搜不到它？该补什么说明符？
- [ ] `Blueprintable` 和 `BlueprintType` 各自控制什么权限？为什么继承 `AActor` 时不写它们也能建蓝图子类，而直接继承 `UObject` 时却不行？
- [ ] 为什么 `FWeaponConfig` 里的 `TObjectPtr<UStaticMesh>` 明明加了 `UPROPERTY()`，但把它存进一个没加 `UPROPERTY()` 的 `TArray<FWeaponConfig>` 里时，贴图/模型依然可能变成野指针？
- [ ] `UENUM(BlueprintType)` 的底层类型为什么必须是 `uint8`？在 UE 5.4/5.5+ 中配置 `BitmaskEnum` 时为什么要写 `"/Script/模块名.枚举名"`？
