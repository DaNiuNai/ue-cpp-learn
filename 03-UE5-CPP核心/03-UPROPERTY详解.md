# 3.3 UPROPERTY 详解：编辑面板、封装与元数据

`UPROPERTY()` 是 UE5 C++ 中使用频率最高的宏。给成员变量贴上它，相当于同时向引擎声明四件事：**GC 引用追踪、编辑器 Details 面板控制、蓝图读写权限、以及序列化与网络同步规则**。

新手在 `UPROPERTY` 上最常踩的坑只有两个：把 `EditAnywhere` 错贴到组件指针上，以及为了暴露给蓝图把所有私有变量全改成 `public`。这一节把全部核心规则一次理透。

---

## 1. 彻底搞懂 6 格编辑可见性矩阵

决定一个属性在编辑器里“能不能看到、在哪儿能改”，靠的是下面这 6 个**互相排斥**的说明符（同一属性里**只能选一个**）：

| 权限 \ 作用范围 | `Anywhere`<br>（蓝图默认值 + 关卡实例） | `DefaultsOnly`<br>（仅蓝图 Class Defaults） | `InstanceOnly`<br>（仅关卡里的具体实例） |
| :--- | :--- | :--- | :--- |
| **`Edit*`**（允许修改属性本身） | `EditAnywhere` | `EditDefaultsOnly` | `EditInstanceOnly` |
| **`Visible*`**（属性本身锁定只读） | `VisibleAnywhere` | `VisibleDefaultsOnly` | `VisibleInstanceOnly` |

### 关键设计区分：`DefaultsOnly` vs `InstanceOnly`

别图省事给所有变量无脑贴 `EditAnywhere`，合理划分能帮策划少犯错：

- **`EditDefaultsOnly`**：全类共享的模板配置（如怪物的“基础最大血量”、武器的“弹匣容量”），只应该在蓝图类默认值里统一配，放进关卡的单个实例不该随便改。
- **`EditInstanceOnly`**：专属于关卡里某一个摆放实例的数据（如“这扇门关联的机关开关 Actor”、“这个巡逻兵的专属路径点”），在类默认值里根本不存在场景引用，只应在关卡实例面板里选。
- **`EditAnywhere`**：两处都经常需要调整的通用参数（如信标旋转速度、初始开关状态）。

### 最高频真坑：组件指针必须用 `Visible*`，绝不用 `Edit*`！

很多新手看到 `VisibleAnywhere` 以为是“完全不能改”，于是顺手给组件指针写了 `EditAnywhere`——**这是 UE5 里最经典的误用之一**。

原因在于 `Edit` 和 `Visible` 管控的对象是**这个成员变量本身**：

- **对普通数值或资源槽**（`float Speed`、`TObjectPtr<UAnimMontage> Montage`）：你想改数值、或在下拉框里换一个动画资产，所以用 **`Edit*`**。
- **对构造函数 `CreateDefaultSubobject` 创建的默认子组件指针**（`TObjectPtr<UStaticMeshComponent> MeshComp`）：
  - **`VisibleAnywhere`**：锁住**指针本身**（禁止用户在面板里把指向组件对象的指针替换成别的东西或置空），同时**完整展开该组件内部的所有属性**（你依然可以自由在面板里给它换 Static Mesh、改材质、调碰撞！）。
  - **`EditAnywhere`**：开放修改**指针本身**的权限，结果 Details 面板里会冒出一个对象下拉框让你去替换指针，既容易手滑把构造好的组件清成 `None`，又经常引发组件详情折叠异常。

```cpp
// ✅ 正确：构造函数创建的默认子组件指针用 VisibleAnywhere
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
TObjectPtr<UStaticMeshComponent> MeshComp;

// ❌ 错误：千万别对默认子组件指针写 EditAnywhere！
UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Components")
TObjectPtr<UStaticMeshComponent> WrongMeshComp;

// ✅ 正确：等待策划在面板下拉框里“挑选资产”的外部资源引用，才应该用 EditDefaultsOnly / EditAnywhere
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Assets")
TObjectPtr<UAnimMontage> AttackMontage;
```

---

## 2. 蓝图读写权限与 C++ 封装

编辑器可见性（`Edit*` / `Visible*`）管的是 **Details 面板**；蓝图图表里能不能连出 **Get / Set 节点**，则由另一对互斥说明符控制：

- **`BlueprintReadWrite`**：蓝图可读可写（同时有 Get 和 Set 节点）。
- **`BlueprintReadOnly`**：蓝图只读（只有 Get 节点，修改必须走 C++ 提供的安全函数）。

### 保持 `private` 封装：`meta = (AllowPrivateAccess = "true")`

如果你在 `private:` 区块直接写 `UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)`，UHT 会直接报编译错误：不允许把私有成员暴露给蓝图。

**不要为了过编译就把所有成员全丢进 `public:`！** 正确的工程做法是保持成员变量在 `private:`，并加上 `meta = (AllowPrivateAccess = "true")`：

```cpp
UCLASS()
class MYGAME_API AMyHero : public ACharacter
{
	GENERATED_BODY()

private:
	// ✅ C++ 层面保持 private 封装（外部 C++ 类必须走接口访问），同时允许蓝图子类配置与读取
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Stats", meta = (AllowPrivateAccess = "true"))
	float MaxHealth = 100.0f;

	// 组件指针同样常用 private + AllowPrivateAccess 组合
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
	TObjectPtr<UStaticMeshComponent> ShieldMesh;
};
```

---

## 3. 面板分组与高频 `meta` 元数据

写好 `Category` 和 `meta`，能让策划的调参体验好上十倍，也能把大量非法数值直接挡在编辑器门外：

```cpp
// 用 "|" 创建二级分组：在 Details 面板中显示为 Combat -> Movement
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat|Movement",
	meta = (ClampMin = "0.0", ClampMax = "2000.0", UIMin = "100.0", UIMax = "1200.0"))
float SprintSpeed = 600.0f;

UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat|Respawn")
bool bCanRespawn = false;

// 只有勾选 bCanRespawn 时 RespawnDelay 才可编辑；加 EditConditionHides 则未勾选时直接隐藏
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat|Respawn",
	meta = (EditCondition = "bCanRespawn", EditConditionHides, ClampMin = "0.5"))
float RespawnDelay = 3.0f;

// AdvancedDisplay：把平时很少改动的调试/微调项折叠到该分组底部的“展开箭头”里，保持面板清爽
UPROPERTY(EditDefaultsOnly, AdvancedDisplay, Category = "Combat|Movement")
float NetworkSmoothingFactor = 0.15f;
```

重点区分两组常用元数据：

- **`ClampMin / ClampMax` vs `UIMin / UIMax`**：`Clamp*` 是**硬限制**，手工输入超出边界的值也会被强制截断；`UI*` 仅控制鼠标拖动滑块的舒适区间，允许策划手动键入超大数值做测试。
- **`EditCondition` + `EditConditionHides`**：支持直接写布尔变量名，甚至支持简单表达式（如 `EditCondition = "bCanRespawn && MaxLives > 0"`）。配合 `EditConditionHides` 可以让无效参数彻底消失，防止误配置。
- **悬停说明**：写在 `UPROPERTY()` 正上方的单行/多行 C++ 注释会被 UHT 自动提取成编辑器里的鼠标悬停提示（ToolTip），无需再重复写 `meta = (ToolTip = "...")`。

---

## 4. 序列化与持久化控制：`Transient`、`SaveGame`、`Config`

默认情况下，所有带 `UPROPERTY()` 的字段在保存 `.uasset` 或关卡时都会被序列化进磁盘。以下三个说明符用来精确控制持久化行为：

| 说明符 | 作用 | 典型场景 |
| :--- | :--- | :--- |
| **`Transient`** | **禁止序列化到磁盘**，加载时始终重置为初始值（但依然受 GC 追踪） | 运行期临时缓存、动态创建的子对象引用、仅在 Play 期间有意义的查找表 |
| **`SaveGame`** | 打上存档标记，供 `FArchive`（开启 `ArIsSaveGame = true`）过滤导出 | 玩家血量、背包数据、任务进度等需要写入本地存档文件的字段 |
| **`Config`** | 配合 `UCLASS(Config = Game)` 从 `.ini` 文件读写默认值 | 全局开关、调试超时、运营期希望通过改 `.ini` 调整的参数 |

```cpp
// 既需要 UPROPERTY() 保住 GC 引用，又不想把运行期临时缓存写进关卡文件，就用 Transient
UPROPERTY(Transient)
TMap<FName, TObjectPtr<UObject>> RuntimeCache;

// 仅标记玩家需要落盘保存的状态
UPROPERTY(SaveGame, VisibleInstanceOnly, BlueprintReadOnly, Category = "Player")
int32 CurrentGold = 0;
```

以 `Config` 为例：当你在 `UCLASS(Config = Game)` 的 `AMyGameSession` 里声明了 `UPROPERTY(Config) int32 MaxPlayers = 8;` 后，只需在项目的 `Config/DefaultGame.ini` 中写上对应节名（格式为 `[/Script/模块名.去掉前缀的类名]`），无需重编代码即可覆盖默认值：

```ini
[/Script/MyGame.MyGameSession]
MaxPlayers=16
```

---

## 5. 日常高频 `UPROPERTY` 组合速查

写代码时拿不准怎么拼说明符，直接对照这张表：

| 业务场景 | 推荐组合 |
| :--- | :--- |
| 构造函数创建的默认组件 | `UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")` |
| 策划在蓝图里配置的资产引用 / 数值模板 | `UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Config")` |
| 关卡里每个实例单独绑定的目标物体 | `UPROPERTY(EditInstanceOnly, BlueprintReadOnly, Category = "Level")` |
| 运行期仅用于防 GC、不暴露给面板与蓝图的指针 | `UPROPERTY(Transient)`（或直接 `UPROPERTY()`） |
| 私有封装但允许蓝图读取的配置项 | `UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "...", meta = (AllowPrivateAccess = "true"))` |

---

## 自测检查

确认以下 4 个问题都能准确回答，再进入下一节：

- [ ] 为什么 `CreateDefaultSubobject` 创建的组件指针应该标 `VisibleAnywhere` 而不是 `EditAnywhere`？两者在编辑器面板上有什么本质区别？
- [ ] `EditDefaultsOnly` 和 `EditInstanceOnly` 分别适用于什么数据？为什么不应该把所有属性全写成 `EditAnywhere`？
- [ ] 为什么把 `UPROPERTY(BlueprintReadOnly)` 放进 `private:` 区块会报错？如何既保持 C++ 私有封装又让蓝图能访问？
- [ ] 如果你有一个运行期动态填充的 `TMap<FName, TObjectPtr<UObject>>` 缓存，为什么既要加 `UPROPERTY()` 又建议加上 `Transient`？
