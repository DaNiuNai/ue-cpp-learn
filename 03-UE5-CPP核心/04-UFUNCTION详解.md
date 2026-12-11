# 3.4 UFUNCTION 详解：蓝图暴露、引用参数陷阱与调试命令

普通 C++ 成员函数不需要写 `UFUNCTION()`——不加它反而编译更快、反射元数据更干净。只有当函数需要接入以下机制之一时，才需要贴 `UFUNCTION()`：

- 暴露给蓝图调用或覆写
- 绑定动态委托（如物理碰撞 `OnComponentBeginOverlap`、按钮点击 `OnClicked`）
- 作为属性同步的 `OnRep` 回调或网络 RPC
- 注册为编辑器 Details 面板按钮（`CallInEditor`）或控制台命令（`Exec`）

这一节讲透面向蓝图的四大说明符、最容易翻车的引用参数引脚规则，以及极大提升研发效率的调试说明符。

---

## 1. 面向蓝图的四大核心说明符速览

第 6 章会深入讲蓝图与 C++ 的混合架构，这里先把四个高频说明符的职责和 C++ 写法分清：

| 说明符 | C++ 要不要写实现？ | 蓝图里能做什么？ | 典型用途 |
| :--- | :--- | :--- | :--- |
| **`BlueprintCallable`** | ✅ 在 `.cpp` 写正常实现 | 带白色执行引脚（Exec）调用 | 修改状态或执行动作（扣血、添加物品、开火） |
| **`BlueprintPure`** | ✅ 在 `.cpp` 写正常实现 | **无执行引脚**的绿色纯函数节点 | 轻量无副作用只读查询（`GetHealthPercent()`） |
| **`BlueprintImplementableEvent`** | ❌ **只写声明，禁止写函数体** | 由蓝图实现事件节点 | C++ 触发时机、交给蓝图播音效/UI 动画 |
| **`BlueprintNativeEvent`** | ✅ 在 `.cpp` 实现 `FuncName_Implementation` | 可选覆写，不覆写则走 C++ 默认实现 | 有通用 C++ 逻辑、允许特定蓝图子类定制 |

```cpp
// MyCharacter.h（核心片段）
UCLASS()
class MYGAME_API AMyCharacter : public ACharacter
{
	GENERATED_BODY()

public:
	// 1. 蓝图可调用：修改对象状态
	UFUNCTION(BlueprintCallable, Category = "Combat")
	void Heal(float Amount);

	// 2. 蓝图纯函数：无执行引脚，切忌放耗时逻辑或修改状态
	UFUNCTION(BlueprintPure, Category = "Combat")
	float GetHealthPercent() const;

	// 3. 纯蓝图实现：C++ 绝不能写函数体，且不需要加 virtual
	UFUNCTION(BlueprintImplementableEvent, Category = "Combat")
	void OnHealedVisual(float ActualHealed);

	// 4. C++ 提供默认实现 + 允许蓝图覆写
	UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Combat")
	void OnInteract(AActor* InstigatorActor);
	virtual void OnInteract_Implementation(AActor* InstigatorActor);
};
```

对应 `.cpp` 中实现 `BlueprintNativeEvent` 时，**函数名必须带 `_Implementation` 后缀**（调用方仍直接调用 `OnInteract(...)`，引擎生成的分发桩会自动决定跑蓝图覆写还是 C++ 默认逻辑）：

```cpp
// MyCharacter.cpp
void AMyCharacter::OnInteract_Implementation(AActor* InstigatorActor)
{
	UE_LOG(LogTemp, Log, TEXT("%s 触发了默认交互逻辑"), *GetNameSafe(InstigatorActor));
}
```

> **隐蔽高频坑：绑定动态委托忘了加 `UFUNCTION()`**
> 在 UE 中给组件绑定碰撞回调（如 `BoxComp->OnComponentBeginOverlap.AddDynamic(this, &AMyActor::HandleOverlap)`）或按钮事件（`Button->OnClicked.AddDynamic(...)`）时，底层依赖反射按函数名查找回调。如果 `HandleOverlap` 漏写了 `UFUNCTION()`，代码往往**能编译通过，但运行期回调完全静默不触发**（只会在 Output Log 留一行不起眼的警告）。记住：**凡是传给 `AddDynamic` 的成员函数，必须贴上 `UFUNCTION()`！**

> **`BlueprintPure` 的隐蔽性能陷阱**：蓝图里的纯函数节点**不会缓存返回值**！如果你把一个 `BlueprintPure` 节点的输出同时连到后面 3 个节点，每次下游节点求值时这个 C++ 函数都会被重新调用一遍（一共跑 3 次）。如果里面藏了射线检测、全图遍历或随机数生成，既掉帧又会出现“同一帧读到 3 个不同随机数”的离谱 Bug。**只要有副作用或开销不小，哪怕只是查询函数也应标 `BlueprintCallable`（或把复杂计算结果缓存起来）。**

---

## 2. 蓝图暴露头号踩坑：非 `const` 引用参数会变成输出引脚！

标准 C++ 程序员非常习惯写 `void UpgradeItem(FItemData& Item)` 来按引用原地修改入参。但在 UE 的 `UFUNCTION(BlueprintCallable)` 中，UHT 对参数类型的引脚映射规则非常反直觉：

| C++ 参数签名 | 蓝图节点上的引脚位置与形态 | 用途 |
| :--- | :--- | :--- |
| `int32 Amount`（按值） | 左侧普通输入引脚 | 基础标量输入 |
| `const FString& Name`（`const` 引用） | **左侧普通输入引脚**（C++ 零拷贝） | 字符串、结构体、容器作为只读输入 |
| `int32& OutResult`（**非 `const` 引用**） | **右侧输出引脚！** | 实现多返回值（如返回 `bool` 同时带出查找到的数据） |
| `UPARAM(ref) FItemData& TargetItem` | **左侧菱形按引用输入引脚** | 明确希望蓝图把一个变量按引用传进来就地修改 |

看正反代码就彻底明白了：

```cpp
// ❌ 踩坑：你想让蓝图传一个数组进来原地排序，
//    结果没加 UPARAM(ref)，Scores 在蓝图节点上直接跑到右边变成了输出引脚，连线都连不进去！
UFUNCTION(BlueprintCallable, Category = "Math")
void SortScoresWrong(TArray<int32>& Scores);

// ✅ 正确 1：显式加上 UPARAM(ref)，它才会出现在左侧成为菱形按引用输入引脚
UFUNCTION(BlueprintCallable, Category = "Math")
void SortScoresInPlace(UPARAM(ref) TArray<int32>& Scores);

// ✅ 正确 2：利用非 const 引用充当右侧输出引脚，优雅返回“是否成功 + 多个结果”
UFUNCTION(BlueprintCallable, Category = "Inventory")
bool TryBuyItem(FName ItemId, int32 Quantity, int32& OutTotalCost, FText& OutFailureReason);
```

> 养成好习惯：打算当输出引脚的非 `const` 引用参数统一以 **`Out`** 开头命名（如 `OutTotalCost`），一眼就能和普通输入参数区分开。

---

## 3. 提效利器：`CallInEditor` 与 `Exec`

### 3.1 `CallInEditor`：在 Details 面板一键生成调试按钮

给无参（且通常返回 `void`）的函数加上 `CallInEditor`，UE 会在关卡选中该 Actor 后的 Details 面板里直接生成一个可点击按钮——**不需要点击 Play 运行游戏就能当场触发 C++ 代码**，非常适合做关卡辅助工具（如一键对齐网格、随机刷装饰物、预览测试数据）：

```cpp
UFUNCTION(CallInEditor, Category = "Beacon|Debug")
void ResetToOrigin();
```

### 3.2 `Exec`：注册游戏内控制台命令

加上 `Exec` 的函数，可以在游戏运行时按 `` ` ``（波浪键）打开控制台，直接敲函数名加空格分隔参数执行（例如输入 `GrantGold 500`）：

```cpp
// 例如声明在自定义的 AMyPlayerController 或 UCheatManager 子类中
UFUNCTION(Exec)
void GrantGold(int32 Amount);
```

> **经典踩坑：`Exec` 不是写在任意类里都能生效的！**
> UE 控制台命令路由只会沿着固定链路派发，常规有效承载类主要包括：**`APlayerController`、`UCheatManager`、`APawn`、`AHUD`、`AGameModeBase`、`UGameInstance`**。如果你把 `UFUNCTION(Exec)` 随便写在一个场景里的普通 `AActor` 上，在控制台敲命令会直接提示 `Command not recognized`。
> 工程最佳实践是把调试/作弊命令统一放进 `UCheatManager` 子类或 `APlayerController` 中（且 `UCheatManager` 在 Shipping 打包时默认不会启用，天然防外挂泄露）。

---

## 4. 常用 `meta` 元数据打磨蓝图体验

以下元数据能让 C++ 暴露出去的蓝图节点用起来像引擎原生节点一样顺手：

```cpp
// DisplayName：自定义蓝图节点标题
// Keywords：增加蓝图右键搜索关键词（搜 "hp"、"recover" 都能找到这个节点）
// AutoCreateRefTerm：允许蓝图调用方不连 OptionalTags 引脚，引擎自动构造空数组占位
UFUNCTION(BlueprintCallable, Category = "Combat",
	meta = (DisplayName = "恢复生命值", Keywords = "hp heal recover", AutoCreateRefTerm = "OptionalTags"))
float RestoreHealth(float Amount, const TArray<FName>& OptionalTags);

// CompactNodeTitle：类似数学运算符的紧凑小节点显示
UFUNCTION(BlueprintPure, Category = "Math", meta = (CompactNodeTitle = "%"))
static float CalculatePercent(float Current, float Max);
```

> 提醒：如果某个类专门提供纯静态蓝图函数库供全局调用，应继承 **`UBlueprintFunctionLibrary`**，并将函数声明为 `static` + `UFUNCTION(BlueprintCallable / BlueprintPure)`。

---

## 自测检查

确认以下 4 个问题都能准确回答，再进入下一节：

- [ ] 为什么不能在 `BlueprintPure` 函数里执行耗时射线检测或生成随机数？蓝图多次连线时它会发生什么？
- [ ] 在 `UFUNCTION(BlueprintCallable)` 中，参数 `const FString& A`、`FString& B` 和 `UPARAM(ref) FString& C` 在蓝图节点上分别会变成什么引脚？
- [ ] `BlueprintImplementableEvent` 和 `BlueprintNativeEvent` 在 C++ 里的实现方式有什么区别？
- [ ] 你在一个普通路灯 `AActor` 里写了 `UFUNCTION(Exec) void ToggleLight();`，为什么运行游戏后在控制台输入 `ToggleLight` 毫无反应？应该移到哪些类里？
