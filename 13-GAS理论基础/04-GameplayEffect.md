# 13.4 GameplayEffect (GE)

在 GAS 里，**任何对角色属性或状态的修改，都应该通过 `UGameplayEffect`（简称 GE）来完成**——扣血、回蓝、进入冷却、吃药、加攻击力 Buff、中毒持续掉血、挂眩晕 Debuff，全都是一个个 GE。

最关键的设计思想：**GE 是纯数据驱动的“效果配方”**。在真实工程里，99% 的 GE 只需要在编辑器里建一个继承 `UGameplayEffect` 的蓝图资产填数值和组件，**不要为具体业务去写 `UGameplayEffect` 的 C++ 子类**。需要写 C++ 自定义公式时，使用配套的 MMC 或 ExecCalc（第 14 章详解）。

---

## 1. 三种持续策略与本质区别（核心中的核心）

创建 GE 后，第一个要配的字段就是 `Duration Policy`。它不仅决定“持续多久”，还直接决定**修改的是属性的 `BaseValue` 还是 `CurrentValue`**——搞混这一点，Buff 消失后数值就会彻底错乱！

| 持续策略 | 持续时间 | 修改哪个值？ | 效果结束后的行为 | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| **`Instant`（瞬时）** | 瞬间生效，不留驻 ASC | **永久修改 `BaseValue`**（同时同步更新 `CurrentValue`） | 不可撤销 | 直接扣血、消耗法力、喝血瓶回血、初始化属性 |
| **`Duration`（限时）** | 固定或动态时长（如 5 秒） | **只修改 `CurrentValue`（Aggregator 聚合层）** | 到期移除后，**自动无损还原** | 攻击力 +20% 持续 10 秒、技能冷却、眩晕 2 秒 |
| **`Infinite`（无限）** | 永不过期，需手动移除 | **只修改 `CurrentValue`（Aggregator 聚合层）** | 移除句柄后，**自动无损还原** | 装备武器加成、被动光环、站在毒圈内的减速 |
| **带 `Period > 0` 的 Duration / Infinite** | 按周期重复触发（如每 1 秒） | 每次周期跳字按 `Instant` 规则**永久修改 `BaseValue`** | 周期结束停止跳字，**已扣除/回复的血量保留** | 中毒 DOT、流血、持续回血 HOT |

用一张数据流图看清为什么 Buff 不会互相污染：

```text
角色基础攻击力 BaseValue = 100
   ├── 挂上 Duration GE_EquipSword（+20 Additive）
   ├── 挂上 Duration GE_RageBuff  （×1.5 Multiplicative）
   └── Aggregator 实时聚合计算 CurrentValue = (100 + 20) × 1.5 = 180
          │
          ▼ 10 秒后 GE_RageBuff 到期移除（无论移除顺序如何）
       Aggregator 重新聚合 CurrentValue = (100 + 20) = 120   ← BaseValue 始终干干净净是 100！
```

> ❌ **新手典型踩坑**：给一个 `Instant` GE 配了 `Target Tags`（想给目标挂个“眩晕”标签）。**无效！** `Instant` GE 生效完立刻销毁，绝不会在 ASC 上停留，因此它赋予的 `Target Tags` 根本不会留存。**凡是要给目标挂持续状态标签（冷却、眩晕、沉默），必须用 `Duration` 或 `Infinite`！**

### 周期效果（Periodic GE）的两个关键配置

做“中毒每秒扣 10 血，持续 5 秒”时，把 `Duration Policy` 设为 `Has Duration`（`5.0`），再把 **`Period`** 设为 `1.0`。另外两个配套选项很实用：

- **`Execute Periodic Effect on Application`**：默认 `true`。勾选时，刚挂上毒的 `0.0s` 立刻跳第 1 下伤害，随后第 1、2、3、4、5 秒各跳一次；若希望等满 1 秒才开始掉血，取消勾选即可。
- **`Periodic Inhibition Policy`**：当 GE 因标签条件（`OngoingTagRequirements`）暂时被抑制时，恢复后是立刻补跳一次还是重新计时。

记住前面表里的规则：只要 `Period > 0`，每次周期跳字都按 **`Instant`** 结算，**直接修改 `BaseValue` 且会触发 `AttributeSet::PostGameplayEffectExecute`**，因此毒效结束后掉过的血不会凭空涨回去。

---

## 2. Modifier 运算规则与 Magnitude 来源

GE 通过 `Modifiers` 数组声明要改哪些属性，每个 Modifier 包含三要素：**目标属性（Attribute）**、**运算方式（Modifier Op）** 和 **数值来源（Modifier Magnitude）**。

### 聚合运算顺序

当多个 Duration/Infinite GE 同时作用在同一个属性上时，GAS 的 Aggregator 按以下固定公式聚合（和施加先后顺序无关，天然消除顺序误差）：

$$\text{CurrentValue} = \frac{(\text{BaseValue} + \sum \text{Add}) \times \text{Product}(\text{Multiply})}{\text{Product}(\text{Divide})}$$

- 若存在 **`Override`** 类型 Modifier，则直接覆盖最终结果（最后施加的 Override 生效，如“定身时强制移速 = 0”）。
- 注意 UE 里的 `Multiply` 和 `Divide` 系数：**想实现“攻击力 +20%”的乘法增益，系数填 `1.2`（或使用 Bias），填 `0.2` 会变成乘以 0.2（降为 20%）！**

### 四种 Magnitude（数值）来源

| 来源类型 | 特点 | 适用场景 |
| :--- | :--- | :--- |
| **`Scalable Float`** | 固定数值，或关联一张 `UCurveTable` 按 GE Level 查表缩放 | 固定扣 20 蓝、随技能等级成长的冷却时间 |
| **`Attribute Based`** | 引用施法者或目标的某个属性，按 `Coefficient × (Attr + PreAdd) + PostAdd` 线性换算 | “回复目标最大生命值 15% 的血量” |
| **`Custom Calculation Class` (MMC)** | 绑定自定义 C++ `UGameplayModMagnitudeCalculation` 类 | 需同时读取多个属性/等级/标签计算单个标量（如动态耗蓝、动态冷却） |
| **`SetByCaller`** | 在 C++ 生成 Spec 时按 `GameplayTag` 动态塞入数值 | 伤害数值由武器/技能动态传入，避免为每种伤害值建 50 个重复 GE 资产 |

`SetByCaller` 是实战中复用 GE 资产的头号神器：

```cpp
// 只需要 1 个通用的 GE_Damage 资产，具体伤害值在代码里按 Tag 注入
FGameplayEffectContextHandle Context = SourceASC->MakeEffectContext();
Context.AddSourceObject(this);

FGameplayEffectSpecHandle SpecHandle = SourceASC->MakeOutgoingSpec(DamageEffectClass, AbilityLevel, Context);
if (SpecHandle.IsValid())
{
    // 将伤害数值绑定到 TAG_Data_Damage 标签上；GE 内部的 Modifier 或 ExecCalc 再按同一标签取出
    SpecHandle.Data->SetSetByCallerMagnitude(TAG_Data_Damage, BaseDamage);
    SourceASC->ApplyGameplayEffectSpecToTarget(*SpecHandle.Data.Get(), TargetASC);
}
```

---

## 3. 运行时三件套：`Context`、`Spec` 与 `ActiveHandle`

在 C++ 里施加和管理 GE 时，会频繁见到三个结构体句柄。搞清它们的分工，写代码就不会晕：

```text
UGameplayEffect（蓝图资产 / CDO，静态配方，绝不修改它本身）
        │  搭配 FGameplayEffectContextHandle（记录“谁施法、用什么武器、命中点在哪”）
        ▼  ASC->MakeOutgoingSpec(GEClass, Level, Context)
FGameplayEffectSpecHandle（本次施加的实例化账单：含等级、快照属性、SetByCaller 数值）
        │  ASC->ApplyGameplayEffectSpecToTarget(*SpecHandle.Data.Get(), TargetASC)
        ▼
FActiveGameplayEffectHandle（仅 Duration/Infinite 有效：留驻目标 ASC 上的票据，用于提前移除）
```

以“进入毒圈/穿上装备挂 `Infinite` GE，离开/脱装备时精准移除”为例：

```cpp
// 施加 Infinite GE 并保存返回的句柄（例如挂在装备对象或光环触发器上）
FActiveGameplayEffectHandle ActiveEquipHandle;

void ApplyEquipmentBuff(UAbilitySystemComponent* TargetASC, TSubclassOf<UGameplayEffect> BuffClass, UObject* SourceWeapon)
{
    if (!IsValid(TargetASC) || !BuffClass)
    {
        return;
    }

    FGameplayEffectContextHandle Context = TargetASC->MakeEffectContext();
    Context.AddSourceObject(SourceWeapon);

    const FGameplayEffectSpecHandle SpecHandle = TargetASC->MakeOutgoingSpec(BuffClass, /*Level=*/1.0f, Context);
    if (SpecHandle.IsValid())
    {
        ActiveEquipHandle = TargetASC->ApplyGameplayEffectSpecToSelf(*SpecHandle.Data.Get());
    }
}

// 脱下装备时按句柄精确移除，Aggregator 自动还原角色原始属性
void RemoveEquipmentBuff(UAbilitySystemComponent* TargetASC)
{
    if (IsValid(TargetASC) && ActiveEquipHandle.IsValid())
    {
        // 第二个参数 StacksToRemove = -1 表示移除全部层数；传 1 则只移除 1 层
        TargetASC->RemoveActiveGameplayEffect(ActiveEquipHandle, /*StacksToRemove=*/-1);
        ActiveEquipHandle.Invalidate();
    }
}
```

---

## 4. Stacking（堆叠系统）

当同一个 GE 被重复施加到同一目标时（比如多次触发“流血”或刷新“护盾”），在 GE 的 **`Stacking`** 分组中配置：

- **Stacking Type（堆叠归属）**：
  - `None`：不堆叠，每次施加都是互相独立的实例（各自计时、各自生效）。
  - `Aggregate by Target`：按**受击目标**合并层数——不管 3 个不同队友谁给 Boss 上了“破甲”，Boss 身上总共最多叠 `Stack Limit Count` 层。
  - `Aggregate by Source`：按**施法者**分开计算——A 玩家和 B 玩家各自给 Boss 叠独立的 5 层流血。
- **Stack Duration Refresh Policy**：新叠一层时是否刷新持续时间（`Refresh on Successful Application` / `Never Refresh`）。
- **Stack Expiration Policy**：时间到期后是一次性清空所有层数（`Clear Entire Stack`），还是只掉 1 层并重新计时（`Remove Single Stack and Refresh Duration`）。

---

## 5. ⚠️ UE 5.3 / 5.4 / 5.5+ 重大变更：`GameplayEffectComponents`

如果你在看网上早年的 GAS 教程，会频繁看到这样的操作指引：
> “打开 GE 蓝图，找到 `Tags` 分组，把冷却标签填到 `Inheritable Owned Tags Container` 里……”

**在 UE 5.4 / 5.5+ 里打开 GE 编辑器，你根本找不到这个字段！**

从 UE 5.3 起，Epic 对 `UGameplayEffect` 做了彻底的组件化重构——把原本臃肿堆砌在 GE 基类里的各种标签、条件、免疫、驱散字段全部拆成了可插拔的 **`GameplayEffectComponents`**。

### 新旧配置对照表（UE 5.4/5.5+ 编辑器实际路径）

在 GE 蓝图的 **Details** 面板找到 **`Components`** 数组，点击 `+` 号按需添加对应组件：

| 你想实现的效果 | 旧版字段（UE 5.2 及以前，已弃用） | UE 5.4 / 5.5+ 正确添加的 Component |
| :--- | :--- | :--- |
| 给 GE 自身打标签（识别 GE 类型） | `InheritableGameplayEffectTags` | **`Asset Tags`**（`UAssetTagsGameplayEffectComponent`） |
| **GE 生效期间给目标挂状态/冷却标签** | `InheritableOwnedTagsContainer` | **`Target Tags`**（`UTargetTagsGameplayEffectComponent`） |
| 限制 GE 的施加/持续/移除标签条件 | `Application/Ongoing/Removal TagRequirements` | **`Target Tag Requirements`**（`UTargetTagRequirementsGameplayEffectComponent`） |
| 驱散/净化目标身上已有的其他 GE | `RemoveGameplayEffectsWithTags` | **`Remove Other Gameplay Effects`**（`URemoveOtherGameplayEffectComponent`） |
| 让目标免疫某些标签的 GE | `GrantedApplicationImmunityTags` | **`Immunity`**（`UImmunityGameplayEffectComponent`） |
| GE 持续期间临时阻止某些技能激活 | 需曲线靠 Tag 绕行 | **`Block Abilities with Tags`**（`UBlockAbilityTagsGameplayEffectComponent`） |
| GE 持续期间临时授予目标某个技能 | `GrantedAbilities` | **`Abilities`**（`UAbilitiesGameplayEffectComponent`） |

> **实战小技巧**：添加 **`Target Tags Gameplay Effect Component`** 后，展开 **`Add to Target`** 可以看到 `Added`、`Removed`、`CombinedTags` 三个框——把要赋予目标的状态/冷却标签填进 **`Added`** 即可（`CombinedTags` 是引擎自动汇总父类和子类的只读预览）。

---

## 6. `GameplayCue`：把特效和音效从逻辑里剥离出来

伤害、中毒、回血这些逻辑归 GE 管，而**伴随它们出现的爆炸粒子、受击音效、屏幕抖动、头顶眩晕转圈特效**，交给 **`GameplayCue`（简称 GC）**。

核心规则只有三条：

1. **命名硬性铁律**：所有 GameplayCue 标签**必须以 `GameplayCue.` 开头**（例如 `GameplayCue.Impact.Fire`、`GameplayCue.Buff.Stun`），否则 GAS 的 Cue 管理器直接忽略，不会触发！
2. **两类资产对应两种生命周期**：
   - **`UGameplayCueNotify_Static`**（对应 `Execute`）：一次性瞬发表现（火球爆炸火花、受击音效），不生成 Actor，开销极低。适合挂在 `Instant` GE 或 `Periodic` GE 的周期触发上，也可直接由代码调 `ASC->ExecuteGameplayCue(...)`。
   - **`AGameplayCueNotify_Actor`**（对应 `OnActive` / `WhileActive` / `OnRemove`）：持续存在的可视化对象（人物周身燃烧特效、头顶眩晕星星），GE 挂上时自动生成，GE 移除时自动销毁。适合挂在 `Duration` / `Infinite` GE 上。
3. **自动跨网同步且省带宽**：服务器只管把 GE 施加给目标（或在 GE 的 `Display → Gameplay Cues` 里填好 Cue 标签），GAS 会自动走极轻量的 Cue 同步通道通知所有相关客户端播放表现，Dedicated Server 默认跳过视觉渲染；**严禁在 GameplayCue 里写扣血、加状态等核心游戏逻辑**（Cue 可能因为网络丢包或相关性裁剪被跳过）。

---

## 7. 编辑器实操：从零创建与配置一个 GE 蓝图（UE 5.4/5.5+）

首次在编辑器里新建 `GameplayEffect` 时，新手最容易发懵——**打开后既没有 3D 视口，也没有 EventGraph 节点画布，只有右侧一片空白的 `Class Defaults`（Details）面板**。别慌，这正是 GE“纯数据配方”的正常形态，按下面 4 步填写即可：

1. **创建 GE 蓝图资产**：在 Content Drawer 目标目录右键 → **`Blueprint Class`** → 展开下方折叠的 **`All Classes`** 搜索 **`GameplayEffect`**（它不在常用父类列表里）→ 点击 `Select` 创建蓝图（如 `GE_Fireball_Cooldown`）。
2. **设置持续策略**：双击打开后，在右侧 Details 面板找到 **`Duration → Duration Policy`**，按需选择 `Instant`、`Has Duration` 或 `Infinite`（选 `Has Duration` 时在紧下方的 `Duration Magnitude` 填写秒数）。
3. **配置属性修改**：展开 **`Gameplay Effect → Modifiers`** 点击 **`+`** 号新增修改器，依次选定目标 **`Attribute`**、运算方式 **`Modifier Op`**（如 `Add`、`Multiply`、`Override`）以及 **`Modifier Magnitude`**。
4. **挂标签与加表现（UE 5.4/5.5+ 新版路径）**：
   - **给目标挂冷却/状态标签**：往下拉找到 **`Components`** 数组点击 **`+`** 号 → 选择 **`Target Tags Gameplay Effect Component`** → 展开 **`Add to Target`** → 在 **`Added`** 中选入目标 Tag（如 `Cooldown.Ability.Fireball` 或 `State.Debuff.Stun`）。
   - **附带受击粒子或音效**：展开 **`Display → Gameplay Cues`** 点击 **`+`** 号，在 `Gameplay Cue Tags` 中选入 `GameplayCue.xxx` 标签。

---

## 自测检查

确认你能清楚回答下面 4 个问题，再进入下一节：

- [ ] `Instant` GE 和 `Duration` / `Infinite` GE 对属性修改的本质区别是什么？为什么带 `Period > 0` 的 `Duration` 中毒效果结束后，掉的血不会涨回去？
- [ ] 为什么给一个 `Instant` GE 添加 `Target Tags` 组件给目标挂眩晕标签不会生效？
- [ ] 在 UE 5.4/5.5+ 编辑器里配置一个冷却 GE，找不到老教程里的 `InheritableOwnedTagsContainer` 怎么办？应该添加哪个 Component？
- [ ] `UGameplayCueNotify_Static` 和 `AGameplayCueNotify_Actor` 分别适合什么类型的表现？为什么不能把扣血逻辑放进 GameplayCue 里？
