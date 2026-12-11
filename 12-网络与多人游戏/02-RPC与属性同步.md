# 12.2 RPC 与属性同步

UE5 多人游戏里的跨机器通信，归根结底就靠两套机制：**RPC（远程过程调用）** 和 **属性同步（Replication）**。

写多人逻辑最容易犯的错，不是记不住语法，而是**把这两者用反了**，或者踩进 UE 隐藏很深的归属权（Ownership）与 `OnRep` 陷阱。这一节把规则、路由和真实踩坑一次讲透。

---

## 1. 先立一条铁律：RPC 发事件，属性同步管状态

开始写代码前，先记住这个判断标准：

- **属性同步（Replication）**：负责**持续存在的状态**（血量、存活/死亡、当前持有的武器、门是否开着、弹药数）。
- **RPC**：负责**一次性动作或瞬时表现**（客户端发起开火请求、爆炸瞬间的粒子/音效、只弹给某位玩家的伤害飘字）。

为什么不能混用？想想 **中途加入（Late Joiner）** 和 **网络相关性（Net Relevancy）**：

> 假设玩家 A 被击杀时，服务器只发了一个 `MulticastPlayDeath()` RPC 让所有客户端播放倒地动画，而没有把 `bIsDead` 设为同步属性。10 秒后，远处的玩家 B 跑进视野（或刚连入房间）——玩家 B 压根没收到过 10 秒前那个 RPC，在他的屏幕里，早就死掉的 A 还会直挺挺站着。

**凡是“后进视野的玩家也需要知道当前结果”的东西，一律用属性同步；只有“错过了就无所谓”的瞬时事件，才用 Multicast RPC。**

---

## 2. 写同步代码前的两个前提（不满足全都不工作）

### 前提 1：Actor 必须开启复制

如果一个 Actor 没开启复制，它上面的属性同步和 RPC 全是摆设：

```cpp
AMyCombatCharacter::AMyCombatCharacter()
{
    bReplicates = true;  // ACharacter 默认已为 true；自定义 AActor 默认是 false，必须手动打开
}
```

如果是自定义的 `UActorComponent` 需要同步属性或 RPC，在其构造函数里调用：

```cpp
SetIsReplicatedByDefault(true);
```

### 前提 2：理解网络归属权（Ownership）

客户端不是想调哪个 Actor 的 `Server` RPC 就能调的。UE 规定：**客户端只能在“归自己所有（Owned）”的 Actor 上发起 `Server` RPC**。

引擎怎么判断归属？沿着 `Actor->GetOwner()` 一路往上找，看能不能找到该客户端对应的 `APlayerController`（进而关联到它的 `UNetConnection`）：

- 玩家自己的 `APlayerController`：天然归该客户端所有。
- 被该 `PlayerController` 控制的 `APawn` / `ACharacter`：天然归该客户端所有。
- 你手动 `SpawnActor` 后调用 `Weapon->SetOwner(MyCharacter)` 的武器：也归该客户端所有。
- **场景里的公共物体（比如路边的宝箱、门、地板开关）**：默认没有 Owner（`GetOwner() == nullptr`）！

```cpp
// ❌ 经典翻车：在客户端直接对场景里的公共宝箱调 Server RPC
// 宝箱没有归属这个客户端的 Owner，引擎会直接静默丢弃这次调用，服务器根本收不到
ChestActor->ServerOpenChest();

// ✅ 正确做法：通过玩家自己拥有的 Character 或 PlayerController 发给服务器，再由服务器操作宝箱
MyCharacter->ServerInteractWithActor(ChestActor);
```

---

## 3. 三种 RPC 的真实路由规则

先用一张总览图看清 **Owning Client、权威 Server、Other Clients** 三端之间四条通信通道的流向与边界：

![UE5 多人网络通信全景：RPC 路由与单向属性同步](../assets/images/12-network-rpc-routing.svg)

UE5 提供三种 RPC：`Server`、`Client`、`NetMulticast`。它们的行为取决于**谁调用它**以及**归属权**：

| RPC 类型 | 发起方是服务器 | 发起方是拥有者客户端 | 发起方是非拥有者客户端 | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| **`Server`** | 服务器本地直接执行 | 发送到**服务器**执行 | **静默丢弃** | 客户端请求开火、交互、释放技能 |
| **`Client`** | 发送到**拥有者客户端**执行（若归 Listen Server 房主则在服务器本地执行；无 Owner 则不执行） | 仅在调用方**本地直接执行**（不跨网） | 仅在调用方**本地直接执行**（不跨网） | 服务器通知特定玩家弹窗、显示伤害飘字 |
| **`NetMulticast`** | **服务器自身 + 所有相关客户端**都执行 | 仅在调用方**本地直接执行**（绝不广播） | 仅在调用方**本地直接执行**（绝不广播） | 枪口火花、受击粒子、爆炸音效 |

注意表里两个新手最容易搞错的细节：

1. **在客户端调用 `Client` RPC 或 `NetMulticast` RPC 并不是“什么都不发生”**，它会在本机像普通函数一样执行一遍，只是不会跨网络发包。
2. **服务器调用 `NetMulticast` 时，服务器自己也会执行 `_Implementation()`！** 如果是 Dedicated Server（无画面独立服务器），记得跳过粒子、音效和 UI 逻辑，避免白白消耗服务器性能。

### `_Implementation` 与 `WithValidation` 的真相

声明 RPC 时，头文件写原函数名，UHT 会自动生成网络转发桩函数；`.cpp` 里需要实现带 `_Implementation` 后缀的真正逻辑。

如果声明里加了 `WithValidation`，还必须额外实现返回 `bool` 的 `_Validate` 函数。**这里有一个极大的误区：**

> **`_Validate()` 返回 `false` 时，UE 不会温和地拒绝请求，而是将其判定为作弊/协议破坏，直接把该客户端踢下线！**

因此，`_Validate()` 和 `_Implementation()` 的校验分工必须分清：

- **`_Validate()`**：只拦“正常客户端代码绝对不可能发出来的非法数据”（例如坐标包含 `NaN`、数组越界、篡改过的非法枚举值）。
- **`_Implementation()`**：做所有正常的业务判断（子弹够不够、冷却好没好、角色死没死、距离够不够）——不满足直接 `return;`，千万不要因为玩家手速快多点了一下开火就把人家踢掉线。

### `Reliable` vs `Unreliable`：别到处乱标 `Reliable`

- **`Reliable`（可靠）**：保证按顺序送达，丢包会自动重传。适合**低频且丢了会破坏游戏流程**的调用（开火请求、拾取物品、触发交互、局末结算）。
- **`Unreliable`（不可靠）**：发出去不管丢不丢包，延迟最低。适合**高频调用**和**纯表现类 Multicast**（枪口火焰、子弹拖尾、脚步声、受击火花）。

> **为什么绝不能滥用 `Reliable`？** UE 每个客户端连接的可靠通道缓冲是有上限的。如果你把每帧调用的 RPC 或高频触发的 `NetMulticast` 特效标成 `Reliable`，网络稍一波动就会塞爆可靠队列，导致引擎**强制断开客户端连接**（Reliable Buffer Overflow）。

> **另外避坑**：不要试图自己写一个 `ServerMoveToLocation` RPC 去调 `SetActorLocation()` 来做角色移动同步。`ACharacter` 自带的 `UCharacterMovementComponent` 已经实现了一整套客户端预测与服务器纠偏机制，自己手写位置 RPC 只会和它冲突（下一节专门讲移动预测）。

---

## 4. 属性同步（Replication）三步走

让一个成员变量自动从服务器同步到客户端，固定三步，缺一不可：

1. Actor 构造函数确保 `bReplicates = true;`。
2. 头文件用 `UPROPERTY(Replicated)` 或 `UPROPERTY(ReplicatedUsing = OnRep_xxx)` 标记变量（`OnRep_xxx` 函数必须加 `UFUNCTION()`，否则绑定静默失效）。
3. `.cpp` 引入 `#include "Net/UnrealNetwork.h"`，重写 `GetLifetimeReplicatedProps`，调用 `Super::GetLifetimeReplicatedProps(OutLifetimeProps);` 后用 `DOREPLIFETIME` 注册。

### 关于 `GetLifetimeReplicatedProps` 的常见误解

这个函数是引擎为某个 **`UClass` 构建复制布局（`FRepLayout`）时采集规则用的**，不是每次变量修改时都会运行。

- ❌ **不要**在 `GetLifetimeReplicatedProps` 里写运行期动态分支（比如 `if (bInCombat) DOREPLIFETIME(...)`），这样写不起作用。
- ✅ 如果确实要在运行期动态开关某个属性的复制，应将其注册为 `COND_Custom`，再重写 `PreReplication(IRepChangedPropertyTracker& ChangedPropertyTracker)`，在里面调用 `DOREPLIFETIME_ACTIVE_OVERRIDE(AMyClass, MyProp, bShouldReplicate)`。

### 常用复制条件（`DOREPLIFETIME_CONDITION`）

并非所有属性都要发给全图玩家，按需加条件能省掉大量带宽：

| 复制条件 | 同步对象 | 典型用途 |
| :--- | :--- | :--- |
| `COND_None` | 所有相关客户端（`DOREPLIFETIME` 默认行为） | 血量、存活状态、当前装备的外观 |
| `COND_OwnerOnly` | 仅拥有者客户端 | 弹药数、背包详情、个人任务进度（顺带防透视外挂） |
| `COND_SkipOwner` | 除拥有者以外的所有相关客户端 | 拥有者本地已预测/已知、只需同步给旁观者的外观参数 |
| `COND_SimulatedOnly` | 仅 `SimulatedProxy`（第三方视角看到的别人） | 类似 `SkipOwner`，常用于第三人称同步动画状态 |
| `COND_InitialOnly` | 仅在 Actor 初次进入客户端视野时同步一次 | 出生后永不改变的初始配置（如角色职业 ID） |
| `COND_Custom` | 由 `PreReplication` 中的 `DOREPLIFETIME_ACTIVE_OVERRIDE` 动态控制 | 特殊按需同步场景 |

---

## 5. C++ `OnRep` 必须知道的 3 个实战真相

当客户端收到服务器同步过来的新值时，会自动触发 `ReplicatedUsing` 指定的 `OnRep` 回调。但在 C++ 里用它，有三个坑新手几乎必踩：

### 真相 1：C++ 的 `OnRep` 在服务器上不会自动调用！

这点和蓝图的 `RepNotify` **完全不同**：在蓝图里改一个 `RepNotify` 变量，服务器和客户端都会触发 `OnRep`；但在 **C++ 里，服务器修改属性绝对不会自动触发 `OnRep`**！

- **Dedicated Server（独立服务器）**：通常不画 UI 也不播特效，不触发正好。
- **Listen Server（监听服务器，即房主既是服务器又是玩家）**：如果你只在 `OnRep_Health` 里刷新血条 UI，房主自己掉血后血条根本不动！

**标准解法**：在服务器改完属性后，如果当前不是独立服务器（`GetNetMode() != NM_DedicatedServer`），手动补调一次 `OnRep_Health(OldHealth)`。

### 真相 2：`OnRep` 支持带一个“旧值”参数

很多人为了知道“这次是掉血还是回血”，会自己多存一个 `LastHealth` 变量。其实 UE 的 `OnRep` 原生支持接收一个参数——**同步前的旧值**（参数类型需与属性一致，结构体可用 `const FMyStruct&`）：

```cpp
// 收到同步时，Health 已经被引擎写成新值，OldHealth 是更新前的值
UFUNCTION()
void OnRep_Health(float OldHealth);
```

> ❌ **千万别在 `OnRep` 成员函数里写 `static bool bFirstTime = true;` 来判断是不是初次同步！** C++ 的函数内 `static` 变量是**所有角色实例共享、且在编辑器多次 PIE 运行之间不重置**的。正确做法是用类成员变量记录状态，或直接对比 `OldHealth`。

### 真相 3：单向覆盖 + 仅值变化时同步

属性同步永远是 **Server → Client 单向的**：

- 客户端本地修改 `Replicated` 变量既不会同步给服务器，也不会“死循环”，只会在服务器下一次同步过来时被无情覆盖。
- UE 通过对比上次同步的快照，**只有值真正发生变化时**才会发包并触发客户端 `OnRep`。

---

## 6. 完整实战示例：开火、扣血与多端表现

下面用一个完整的角色片段把 `Server` RPC、`Client` RPC、`NetMulticast`、`DOREPLIFETIME_CONDITION`、带旧值的 `OnRep` 以及 Listen Server 兼容串在一起：

```cpp
// MyCombatCharacter.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "MyCombatCharacter.generated.h"

UCLASS()
class MYGAME_API AMyCombatCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AMyCombatCharacter();

    // 绑定到开火按键（仅本地玩家触发）
    void TryFire(const FVector& AimTarget);

    // 仅由服务器调用：对角色造成伤害
    void ApplyDamageOnServer(float Damage, bool bIsCritical);

protected:
    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

    // 血量：所有相关客户端都需要看到（头顶血条/死亡状态）
    UPROPERTY(ReplicatedUsing = OnRep_Health)
    float Health = 100.0f;

    // 弹药：仅拥有者客户端需要知道（节省带宽并防止他人读取）
    UPROPERTY(ReplicatedUsing = OnRep_Ammo)
    int32 Ammo = 30;

    UPROPERTY(EditDefaultsOnly, Category = "Combat")
    float MaxHealth = 100.0f;

    // OnRep 必须加 UFUNCTION()，可选接收更新前的旧值
    UFUNCTION()
    void OnRep_Health(float OldHealth);

    UFUNCTION()
    void OnRep_Ammo(int32 OldAmmo);

    // 客户端请求开火：低频关键操作用 Reliable；加 WithValidation 过滤畸形坐标
    UFUNCTION(Server, Reliable, WithValidation)
    void ServerFireAt(FVector TargetLocation);

    // 服务器私发给受害者拥有者的伤害飘字
    UFUNCTION(Client, Reliable)
    void ClientShowDamagePopup(float Damage, bool bIsCritical);

    // 枪口火花是瞬时纯表现，必须用 Unreliable，避免塞爆可靠队列
    UFUNCTION(NetMulticast, Unreliable)
    void MulticastPlayMuzzleFlash();
};
```

```cpp
// MyCombatCharacter.cpp
#include "MyCombatCharacter.h"
#include "Net/UnrealNetwork.h"  // DOREPLIFETIME 系列宏所在头文件

AMyCombatCharacter::AMyCombatCharacter()
{
    bReplicates = true;
}

void AMyCombatCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    DOREPLIFETIME(AMyCombatCharacter, Health);
    DOREPLIFETIME_CONDITION(AMyCombatCharacter, Ammo, COND_OwnerOnly);
}

void AMyCombatCharacter::TryFire(const FVector& AimTarget)
{
    if (!IsLocallyControlled())
    {
        return;
    }

    // 客户端先做一层本地前置过滤，没子弹就别浪费网络包（服务器仍会再次权威校验）
    if (Ammo <= 0)
    {
        return;
    }

    ServerFireAt(AimTarget);
}

bool AMyCombatCharacter::ServerFireAt_Validate(FVector TargetLocation)
{
    // 只拦截正常客户端不可能发出的畸形数据；返回 false 会直接断开该客户端
    return !TargetLocation.ContainsNaN();
}

void AMyCombatCharacter::ServerFireAt_Implementation(FVector TargetLocation)
{
    // 正常业务校验放在 _Implementation，不满足直接 return，不能踢掉玩家
    if (Ammo <= 0 || Health <= 0.0f)
    {
        return;
    }

    const int32 OldAmmo = Ammo;
    Ammo--;

    // Listen Server 上 C++ 不会自动触发 OnRep，房主本地需手动补调刷新 UI
    if (GetNetMode() != NM_DedicatedServer)
    {
        OnRep_Ammo(OldAmmo);
    }

    // 广播瞬时枪口火花（服务器本身也会跑，内部跳过 Dedicated Server）
    MulticastPlayMuzzleFlash();

    // 此处由服务器执行射线检测与命中判定，命中目标后调用目标的 ApplyDamageOnServer(...)
}

void AMyCombatCharacter::ApplyDamageOnServer(float Damage, bool bIsCritical)
{
    if (!HasAuthority() || Damage <= 0.0f || Health <= 0.0f)
    {
        return;
    }

    const float OldHealth = Health;
    Health = FMath::Clamp(Health - Damage, 0.0f, MaxHealth);

    if (GetNetMode() != NM_DedicatedServer)
    {
        OnRep_Health(OldHealth);
    }

    // 仅通知被击中角色的拥有者客户端显示受击飘字
    ClientShowDamagePopup(Damage, bIsCritical);
}

void AMyCombatCharacter::OnRep_Health(float OldHealth)
{
    // 借助 OldHealth 直接区分掉血与回血
    if (Health < OldHealth)
    {
        UE_LOG(LogTemp, Log, TEXT("受到 %.1f 点伤害，当前血量：%.1f"), OldHealth - Health, Health);
    }

    if (Health <= 0.0f)
    {
        // 死亡是持续状态，由同步过来的 Health<=0 驱动（新进视野的玩家也能看到倒地状态）
        UE_LOG(LogTemp, Log, TEXT("角色已死亡，切换倒地表现"));
    }
}

void AMyCombatCharacter::OnRep_Ammo(int32 OldAmmo)
{
    UE_LOG(LogTemp, Log, TEXT("弹药变化：%d -> %d，刷新本地 HUD"), OldAmmo, Ammo);
}

void AMyCombatCharacter::ClientShowDamagePopup_Implementation(float Damage, bool bIsCritical)
{
    UE_LOG(LogTemp, Log, TEXT("本地飘字：%.1f%s"), Damage, bIsCritical ? TEXT(" (暴击)") : TEXT(""));
}

void AMyCombatCharacter::MulticastPlayMuzzleFlash_Implementation()
{
    // Dedicated Server 不需要播放粒子和音效
    if (GetNetMode() == NM_DedicatedServer)
    {
        return;
    }

    UE_LOG(LogTemp, Log, TEXT("播放枪口火花与开火音效"));
}
```

---

## 7. 决策速查表

遇到同步需求拿不准时，直接查这张表：

| 你要同步什么？ | 推荐机制 | 关键配置 |
| :--- | :--- | :--- |
| 血量、护甲、存活状态、当前装备 | 属性同步 | `UPROPERTY(ReplicatedUsing = OnRep_xxx)` + `DOREPLIFETIME` |
| 弹药、背包、个人冷却等隐私状态 | 条件属性同步 | `DOREPLIFETIME_CONDITION(..., COND_OwnerOnly)` |
| 玩家按键请求开火、交互、买装备 | `Server, Reliable` | 必须从玩家拥有的 Actor（Character/PC）发起 |
| 服务器给单个玩家弹提示/伤害飘字 | `Client, Reliable` | 仅发给拥有者客户端 |
| 爆炸粒子、枪口火花、受击音效 | `NetMulticast, Unreliable` | 内部跳过 Dedicated Server，别标 `Reliable` |

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] 为什么角色死亡状态应该用同步属性（如 `Health <= 0` 或 `bIsDead`）驱动，而不能只靠一次 `NetMulticast` 播放死亡动画？
- [ ] 客户端直接调用场景中一个公共宝箱的 `ServerOpen()` 为什么没反应？正确架构是什么？
- [ ] `ServerFire_Validate()` 返回 `false` 会发生什么？“判断弹药够不够”应该写在 `_Validate()` 还是 `_Implementation()`？
- [ ] 为什么在 Listen Server 里测试时，客户端血条正常更新，但房主自己的血条死活不动？怎么修？
