# 6.1 BlueprintCallable 与 BlueprintPure

UE5 实战里最忌讳两个极端：一是试图把所有特效、资产路径和关卡脚本全硬写进 C++，二是把复杂算法和核心数值全堆在蓝图蜘蛛网里。

合理的工程分工只有一句话：**C++ 管底层框架、性能热点、复杂规则与网络同步；蓝图管资产装配（模型/特效/音效/动画）、关卡一次性表现和快速迭代。**

这一节讲清“蓝图调用 C++”最核心的两个说明符——`BlueprintCallable` 与 `BlueprintPure`——以及它们背后最容易埋雷的求值机制与参数引脚规则。

---

## 1. `BlueprintCallable` vs `BlueprintPure`：核心区别不在颜色

表面上看，两者在蓝图里的区别很直观：

- **`BlueprintCallable`**：蓝色标题节点，带白色**执行引脚（Exec Pin）**，只有执行流经过它时才运行。
- **`BlueprintPure`**：绿色标题节点，**没有执行引脚**，只要下游节点读取它的输出引脚就会自动求值。

但决定你该用哪一个的，其实是它们在蓝图虚拟机里的**缓存机制差异**：

```text
BlueprintCallable（有局部栈帧缓存）:
  [Exec] → FindNearestEnemy() ──结果写入临时局部变量──┬──→ PrintString (直接读缓存)
                                                    ├──→ GetDistance (直接读缓存)
                                                    └──→ MoveToActor (直接读缓存)
  总调用次数：1 次

BlueprintPure（无任何缓存！）:
  FindNearestEnemy() ──┬──→ PrintString (调第 1 次！)
                       ├──→ GetDistance (调第 2 次！)
                       └──→ MoveToActor (调第 3 次！)
  总调用次数：3 次！每连一个下游执行节点就重算一遍！
```

这是 UE5 蓝图开发里最隐蔽、最常出事故的坑：

1. **性能灾难**：如果你把遍历全图敌人、射线检测、路径查找标成 `BlueprintPure`，策划随手把输出引脚拉了 4 根线去判空、算距离、打日志、设目标，**同一帧内这个重计算函数就会被连跑 4 遍**。
2. **逻辑灾难**：如果你在 `BlueprintPure` 里调了 `FMath::RandRange` 或修改了对象状态（比如顺手扣了 1 发子弹），连 2 根线就会掷出两个完全不同的随机数、或者一下扣掉 2 发子弹！

| 维度 | `BlueprintCallable` | `BlueprintPure` |
| :--- | :--- | :--- |
| 蓝图节点 | 带执行引脚（蓝色） | 无执行引脚（绿色） |
| 输出结果缓存 | **会缓存**，多根连线只算 1 次 | **不缓存**，每个下游执行节点重算 1 次 |
| 能否修改状态 / 产生副作用 | 可以 | **绝对禁止**（应保持幂等、只读） |
| 适用场景 | 执行动作、有随机性、高开销查询 | 轻量只读 Getter、简单公式（如 `GetHealthPercent()`） |

---

## 2. 潜规则：`const` 成员函数默认会变成 Pure！

很多从标准 C++ 转过来的开发者习惯给只读查询函数加 `const`，然后标上 `BlueprintCallable`：

```cpp
UCLASS()
class MYGAME_API UCombatQueryComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    // ⚠️ 注意：UHT 看到 const 成员函数，即使写的是 BlueprintCallable，默认也会在蓝图里变成 Pure 绿节点！
    UFUNCTION(BlueprintCallable, Category = "Combat|Query")
    float GetHealthPercent() const;

    // ✅ 正确技巧：耗时较重的只读查询，想保留 C++ const 语义，又想强制带执行引脚并缓存结果
    // 显式加上 BlueprintPure = false！
    UFUNCTION(BlueprintCallable, BlueprintPure = false, Category = "Combat|Query")
    AActor* FindNearestEnemy(float SearchRadius) const;

    // 正常有副作用的动作函数（注意：不要在 AActor 子类里命名为 TakeDamage(float)，会隐藏基类 AActor::TakeDamage）
    UFUNCTION(BlueprintCallable, Category = "Combat")
    void ApplyCustomDamage(float DamageAmount);
};
```

记住这条规则，以后看到自己明明写了 `BlueprintCallable` 却在蓝图里长成没有执行引脚的绿节点，立刻就能反应过来是末尾 `const` 触发的默认行为——轻量 Getter 顺水推舟直接写 `BlueprintPure` 更直观；高开销 `const` 查询就补上 **`BlueprintPure = false`**。

---

## 3. 参数与引用在蓝图里的引脚规则

C++ 的参数传递方式直接决定了蓝图节点上长出什么引脚：

| C++ 参数写法 | 蓝图引脚方向 | 说明 |
| :--- | :--- | :--- |
| `float Amount` / `AActor* Target` | **输入引脚** | 按值传参 |
| `const FVector& Location` / `const FDamageInfo& Info` | **输入引脚** | 大结构体推荐用 `const T&` 避免拷贝 |
| `float& OutFinalDamage` / `bool& bOutCrit` | **输出引脚** | 非 `const` 引用默认全部变成**输出引脚**！ |
| `UPARAM(ref) TArray<int32>& Scores` | **输入引用引脚** | 强制作为**可原地修改的输入引用**（菱形引脚） |

### 3.1 多输出引脚 vs 结构体返回

当一个函数需要同时吐出 2～3 个结果时，直接在参数列表里写非 `const` 引用（UE 规范习惯用 `Out` 前缀，布尔用 `bOut`）：

```cpp
// 蓝图节点会同时出现输入引脚 RawDamage，以及两个输出引脚 OutFinalDamage、bOutIsCritical
// 注意：此处若内部含暴击随机计算，加上 BlueprintPure = false 防止连多根线时重复摇随机数
UFUNCTION(BlueprintCallable, BlueprintPure = false, Category = "Combat")
void EvaluateDamage(float RawDamage, float& OutFinalDamage, bool& bOutIsCritical) const;
```

> 如果输出字段超过 3～4 个，引脚会铺满半个屏幕，改用 `USTRUCT(BlueprintType)` 打包成一个结构体返回更整洁。

### 3.2 `UPARAM(ref)`：让 C++ 原地修改蓝图变量

假设你想写一个辅助函数，直接在蓝图传进来的数组上原地过滤或排序。如果不加修饰，`TArray<int32>& InOutScores` 会变成一个**输出引脚**，根本没法从左边连进去。加上 `UPARAM(ref)` 即可把它钉在左侧输入端并允许 C++ 原地修改：

```cpp
// 蓝图左侧出现菱形引用输入引脚，必须连接一个蓝图变量，C++ 内部修改会直接反映到该变量上
UFUNCTION(BlueprintCallable, Category = "Utilities")
static void SortScoresDescending(UPARAM(ref) TArray<int32>& Scores);
```

### 3.3 `ExpandEnumAsExecs`：多出口执行分支节点

如果一个函数有“成功 / 蓝量不足 / 冷却中”等几种结果，常规写法是返回一个枚举，让蓝图再拖一个 `Switch on Enum`。用 `meta = (ExpandEnumAsExecs = "OutResult")` 可以直接把枚举展开成多个白色执行出口，蓝图连线清爽得多：

```cpp
UENUM(BlueprintType)
enum class EAbilityCastResult : uint8
{
    Success,
    NotEnoughMana,
    OnCooldown
};

UCLASS()
class MYGAME_API UAbilityCastComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    // 蓝图节点右侧会直接展开 Success / NotEnoughMana / OnCooldown 三个执行引脚
    UFUNCTION(BlueprintCallable, Category = "Abilities", meta = (ExpandEnumAsExecs = "OutResult"))
    void TryCastAbility(FName AbilityId, EAbilityCastResult& OutResult);
};
```

```cpp
void UAbilityCastComponent::TryCastAbility(FName AbilityId, EAbilityCastResult& OutResult)
{
    if (bIsOnCooldown)
    {
        OutResult = EAbilityCastResult::OnCooldown;
        return;
    }

    if (CurrentMana < RequiredMana)
    {
        OutResult = EAbilityCastResult::NotEnoughMana;
        return;
    }

    CurrentMana -= RequiredMana;
    OutResult = EAbilityCastResult::Success;
}
```

---

## 4. 四个最实用的 `meta` 元数据

不需要背几十个冷门标签，日常开发用好这四个就够了：

```cpp
// 1. DisplayName / Keywords：优化中文/英文搜索体验
UFUNCTION(BlueprintCallable, Category = "Combat", meta = (DisplayName = "造成自定义伤害", Keywords = "Hurt Hit"))
void ApplyCustomDamage(float DamageAmount);

// 2. AutoCreateRefTerm：让 const 引用参数在蓝图里可不连线、自动用默认值
UFUNCTION(BlueprintCallable, Category = "Combat", meta = (AutoCreateRefTerm = "DamageTags"))
void ApplyTaggedDamage(float Amount, const TArray<FName>& DamageTags);

// 3. WorldContext：写 static 蓝图函数库（UBlueprintFunctionLibrary）需要拿 UWorld* 时必加
// 蓝图里会自动隐藏该引脚并传入当前上下文对象
UFUNCTION(BlueprintCallable, Category = "Utilities", meta = (WorldContext = "WorldContextObject"))
static float GetWorldElapsedSeconds(const UObject* WorldContextObject);
```

```cpp
float UMyBlueprintLibrary::GetWorldElapsedSeconds(const UObject* WorldContextObject)
{
    if (UWorld* World = GEngine ? GEngine->GetWorldFromContextObject(WorldContextObject, EGetWorldErrorMode::LogAndReturnNull) : nullptr)
    {
        return World->GetTimeSeconds();
    }
    return 0.0f;
}
```

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] 为什么把带有 `FMath::RandRange` 或全图遍历查找的函数标成 `BlueprintPure` 会引发严重的逻辑或性能 Bug？它和 `BlueprintCallable` 在返回值缓存上有什么本质区别？
- [ ] 在 C++ 类里写了 `UFUNCTION(BlueprintCallable) AActor* FindTarget() const;`，为什么编译后它在蓝图里没有白色执行引脚？如何在保留 `const` 的前提下强制给它加上执行引脚？
- [ ] C++ 函数的非 `const` 引用参数（如 `int32& Value`）默认在蓝图里是什么方向的引脚？如果想让它变成可原地修改的输入引脚，需要加什么宏？
- [ ] `meta = (ExpandEnumAsExecs = "OutResult")` 能给蓝图使用体验带来什么改进？
