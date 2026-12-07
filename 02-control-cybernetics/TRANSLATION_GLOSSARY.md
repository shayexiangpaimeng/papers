# Translation Glossary — 《控制控制论》v1.78 → English

> 口径：**工程读者优先**（engineering register）。术语严格一一对应，句子拆开，嵌套限定展开。
> 本表是整篇翻译的地基。**正文里每一个术语只能对应本表里的一个英文词**；反过来，一个英文词只能指一个中文术语。
> 用法：翻之前先查表；表里没有的，先加一行再来用；不同意某一行，改这一行，不要去正文里换说法。

---

## 一、核心概念

| 中文 | English | 备注 |
|---|---|---|
| 控制控制论 | Control Cybernetics | 标题固定；正文首次出现后可写 the framework |
| 二阶控制论 | second-order cybernetics | von Foerster 传统 |
| 二阶控制 | second-order control | 指"控制控制律"这个动作 |
| 判据化框架 | criterion-based framework | **不用** formalization，那会把"可执行"这层丢掉 |
| 迭代算子 | iteration operator | 符号 T |
| 收敛判据 | convergence criterion | 复数 convergence criteria |
| 工程收敛 | engineering convergence | 可操作层 |
| 极限收敛 | limit convergence | 理论层 |
| 结局标注 | outcome labeling | 构型标签，不是结论 |
| 判定程序 | decision procedure | 步骤 0–5 那一套。**源文全篇只用「判定程序」（32 处），不要写成「判断程序」** |
| 失效模式 | failure mode | |
| 部署检查清单 | deployment checklist | **这是本文真正的交付物**，头条用词 |
| 适用域 | applicability domain | 不用 scope，避免与 2.5 的检索范围混淆 |
| 本征行为 | eigenbehavior | von Foerster 原词，**不译成 intrinsic behavior** |
| 观测编码 | observational encoding | |
| 标度规则 | scale rule | |

## 二、参数化与标度（原文"口径"）

| 中文 | English | 备注 |
|---|---|---|
| 口径 A | Register A | 连续参数型；**不用 Mode / Convention**，Register 才含"计量方式"义 |
| 口径 B | Register B | 离散规则型 |
| 双口径 | dual-register | |
| 连续参数型 | continuous-parameter | 写全称时用 |
| 离散规则型 | discrete-rule | 写全称时用 |
| 序数标度 | ordinal scale | 0/1/2 |
| max 规则 | max rule | 混合修订取最高级 |
| 条款级修订 | clause-level revision | 记 1 |
| 结构级修订 | structural revision | 记 2 |
| 修订幅度 | revision magnitude | 符号 a_n / δ_j |
| 修订频率 | revision frequency | 符号 f_t |

## 三、触发与事件

| 中文 | English | 备注 |
|---|---|---|
| 触发 | trigger | 动词。名词用 a trigger |
| 内生触发 | endogenous trigger | |
| 触发-门控语义 | trigger-gated semantics | |
| 触发-重置语义 | trigger-reset semantics | |
| 触发阈值 | trigger threshold | τ |
| 持续步数 | persistence steps | N，**不用 consecutive steps**（含冷却语义） |
| 触发事件序列 | trigger-event sequence | 判据的核心输入 |
| 自修正事件 | self-revision event | 类 b |
| 外生修订 | exogenous revision | 类 c，**不构成进入二阶层的证据** |
| 三事件类 | three event classes (a/b/c) | |
| 冷却 | cooldown | |
| 阻断触发 | trigger suppression | 越界值阻断那次触发。**原文「阻滞」0 次，全篇 22 次均为「阻断」**——初版术语表在这里写错了，已改 |

## 四、活跃性与观测

| 中文 | English | 备注 |
|---|---|---|
| 活跃性 | liveness | ⚠️ **陷阱词**：首现处必须括注 `liveness here means "the evaluation mechanism is still actually running and producing content" — not the distributed-systems liveness property`。之后不再重复 |
| 完全活跃 | fully live | 三值之一 |
| 活跃性否定 | liveness negation | 三值之一 |
| 未判定（观测不足） | undecided (insufficient observation) | 三值之一 |
| 评估心跳 | evaluation heartbeat | |
| 心跳存活 | heartbeat alive | |
| 观测窗 | observation window | L |
| 窗口数 | window count | W |
| 误差观测值 | error observation | e_t |
| 误差度量 | error metric | |
| 单标量误差假设 | single-scalar error assumption | |
| 越界 | out-of-range | |
| 模型假设违反 | model-assumption violation | |
| 未观测标注 | not-observed (NA) annotation | 保留 NA 缩写，与数据科学一致 |
| 越界告警标注 | out-of-range (NA_v) annotation | |
| 确认观测态 | confirmed-observation state | 原文写"0"，**不是"零触发"** |
| 盲区 | blind spot | 盲区 1–9 → blind spots B1–B9 |

## 五、符号（一律保留原样，不改成英文词）

`T`（迭代算子）｜`θ`、`Θ`（控制律参数 / 空间）｜`e_t`、`E`（误差 / 值域）｜`τ`、`N`、`K`（阈值 / 持续步 / 越界终止计数）｜`L`、`W`（窗长 / 窗数）｜`m_T`、`m_F`（窗口长度）｜`Φ`（构造）｜`δ_j`、`a_n`（幅度）｜`R_beat`、`R_NA`、`δ_f`（阈值族）｜`NA`、`NA_v`、`NA_r`

> 只把中文术语翻成英文；符号、希腊字母、下标一律不动。这条比看起来重要——符号被"顺手翻译"是这类稿子最常见的隐性失真。

## 六、四个必须守住的限定语

这几句是论文诚实性的承重墙，**译的时候只能加强，不能削弱**。回译检验时逐条核对。

| 中文原文 | 英文定稿 | 不许变成 |
|---|---|---|
| 非本文承诺结论 | not a committed conclusion of this paper | "preliminary result"（把承诺降成程度问题） |
| 检索层面观察，非结构必然性断言 | an observation at the search level — not an assertion of structural necessity | "we found no prior work"（把限定抹掉） |
| 条件性陈述 | conditional statement | "we show that"（把条件陈述变成断言） |
| 判据失效 | criterion invalid / criterion failure | "the system failed"（主客体互换） |

---

## 七、表外高频词（2026-12-07 术语审计补登记）

> 这 11 个词在原文出现 **13–28 次**，但初版术语表漏登记，因此**不受上面的锁定机制覆盖**——它们的英文若有漂移，扫描器抓不到。
> 2026-12 审计时逐一核过英文稿的实际用法，确认一致，现补登记予以锁定。

| 中文 | English | 原文频次 | 备注 |
|---|---|---|---|
| 控制律 | control law | 28 | 定语用 control-law（连字符），如 control-law space |
| 判别力 | discriminating power | 22 | **不用** discriminative / discrimination power |
| 观测步 | observation step | 22 | **不用** observational step |
| 设计者 | designer | 21 | 与 author（论文作者）区分 |
| 豁免期 | exemption period | 20 | 定语用 exemption-period |
| 实例化 | instantiate / instantiation | 17 | |
| 心跳级 | heartbeat grade | 16 | 定语用 heartbeat-grade |
| 必要条件 | necessary condition | 14 | |
| 计数起点 | counting start | 14 | **不用** count start |
| 非收敛 | not converged | 14 | 状态名。形容词"非收敛中间态"用 non-convergent，两者不冲突 |
| 研究议程 | research agenda | 13 | 单称 agenda + 编号（agenda 2） |

---

## 附：三条翻译纪律

1. **嵌套先展开再翻。** 中文一句里能塞五层限定，英文照搬会不可读。拆成短句，限定词前置成独立句，但**一条限定都不能少**——这是信息守恒，不是文风问题。
2. **符号不译，术语不换。** 同一概念全篇只用一个英文词，哪怕重复得难看。
3. **每节译完立刻回译。** 把英文回译成中文，与原文并排比对；差异只允许出现在句序和断句，不允许出现在**限定强度**和**指代对象**上。
