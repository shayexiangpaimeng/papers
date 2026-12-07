# 3 Formal Framework — Part 4 (§3.3.2, block 1: engineering convergence, parameters, discriminating power)

> 口径：工程读者优先。符号与编号保留；术语按 `TRANSLATION_GLOSSARY.md`。
> §3.3.2 分三块落笔：**本文件＝工程收敛 + 参数 + 判别力**；极限收敛见 part5，判定程序见 part6。

---

## 3.3.2 Convergence criterion and decision procedure

### A. Engineering convergence (the operational layer)

Operability here is confined to two things: counting the trigger sequence, and annotating observation states. Core signals are in §3.2 / §3.3.1.

**Precondition:** the system has entered the second-order layer. Definition and handling are in steps 1/2.

**Decision condition.** All of the following:

- no endogenous trigger within **W consecutive valid observation windows** (valid window defined in step 3; "all observation states are confirmed-`0`" is a corollary of that definition, not an independent condition);
- **liveness holds** — fully live, including heartbeat-grade holds;
- **the precondition is met**.

For output rules and annotation variants, see step 4. If the condition is not satisfied, handle per steps 2–4 (output mapping in steps 2/4). Where b/c discrimination is not deployed, classify conservatively as **c** (for the resulting blind spot see limitation 7 in §3.6).

**The annotation mechanism. Three annotations; none of them changes the decision.**

- **liveness provisional** — attached when a heartbeat-grade "holds (provisional)" passes. This is the weakest liveness evidence.
- **off-model signal** — attached when any window after the counting start carries `NA_v` (limitation 8).
- **exemption-period support** — attached to windows that passed at heartbeat grade.

**The precise meaning of "consecutive".**

*Consecutive valid observation windows.* Unobserved windows (`NA`) are **removed** from the sequence. Windows with undetermined liveness are removed equivalently (handling in step 3), and their duration is added to the unobserved duration and handled under `R_NA` — the conservative direction.

**Convergence-capability constraint.** Parameters must satisfy `R_NA > W·L` (a checked item; see step 0). When they do, the convergence-capability condition — "unobserved duration within each `R_NA` period < `R_NA − W·L`" — has a **positive tolerance**. The blind-spot rate check is in step 3.

**Signal semantics and output semantics.** See the decision condition above, and the observation-state distinction in §3.2.

### B. Input parameters

| Parameter | Meaning | Status |
|---|---|---|
| `L` | observation window length | required |
| `W` | number of windows | required |
| `P` | correction period (a **correction-period assumption**; used for the `W·L ≥ P` check and reserved for b/c deployment) | required |
| `R_NA` | blind-spot retention cap; **default `2·W·L`** | required |
| `R_beat` | heartbeat exemption threshold, in units of heartbeat period, accumulated independently (see the unit anchor below) | required |
| `(τ, N)` | trigger parameters | required |
| `K` | out-of-range threshold | required |
| `δ_f` | observation-quality warning frequency threshold — a **conventional parameter, warning reference only** | optional |

A missing required parameter triggers the missing-parameter branch of step 0.

**`R_beat` unit anchor.** The unit is the mean of the most recent `n_beat` heartbeat periods before the gap (`n_beat` = deployment constant 3). With no history, fall back to the deployment default. The rhythm baseline is defined by (ii); for how the circular dependency is resolved, see §3.3.1.

**`R_beat` counting rule.** Accumulate from entering the exemption period. Any heartbeat resumption **resets** the count. Leaving the exemption period — a trigger occurs, or the element returns to the regular baseline — clears the count; re-entry starts it over. This accumulation is **independent** of `R_NA`, which counts from the most recent convergence-counting start and resets after a convergence output.

**Setup rules.** The observation-step-to-time conversion rate **must be defined explicitly at deployment**; this paper presets nothing. `W·L ≥ P` (a unified time base; `P` comes from prior or historical observation).

**Parameter-consistency check.** Checked items and output semantics are in step 0. Failure outputs **"configuration error"**.

### C. Discriminating power depends on the designer's parameters

Say this plainly, because it is the weakest point of anything deployed from this paper.

The discriminating power of engineering convergence **depends on the designer's good faith in choosing parameters**. `(τ, N)` are chosen by the designer. An `N` that is too large, or a `τ` close to the error ceiling, manufactures "no trigger" **from the parameter side**. This framework guards only against the system changing its own parameters (limitation 3 in §3.6). It does **not** guard against the designer's parameter choice.

Deployment recommendation: `W·L ≥ c·(2N)` — `c` a deployment constant, recommended `≥ 2`. (Excluding coincidences needs only `c ≥ 1`; `c ≥ 2` adds no further decision guarantee. Excluding hidden trigger points needs `c ≥ W`; see below.)

**Why the recommendation works.** Trigger semantics are deterministic (§3.2). A persistently above-threshold system triggers at `t = N + k·2N` (`k ≥ 0`). Any consecutive observation segment of length `≥ 2N` therefore **must** contain a trigger point. So at `W·L ≥ 2N`, a persistently above-threshold system (with no out-of-range steps) **cannot** pass the W-window decision under continuous observation with no NA holes. This is a **deterministic exclusion, not a probabilistic reduction**.

**Hole penetration (a limitation, stated).** When `NA` windows are removed, the remaining valid windows are **not contiguous in time**. When the blind-spot budget (default `W·L`) exceeds the cost of hiding a trigger point, the budget suffices to hide **all** trigger points. (`NA` window removal makes the effective observation non-contiguous; at equality the blind-spot rate is exceeded exactly — measurement below.) Mitigation — distributed blind-spot constraints, randomised spot-checking — is a deployment design matter. This is the same family as limitation 4: **genuine observation defects can penetrate the criterion, and the paper says so.**

**Hidden-point accounting.**

- **Whole-window register.** Unobserved duration inside the procedure is counted in whole windows: any NA step in a window voids that window and adds its full length to unobserved duration. Gap-level accounting is a theoretical comparison only.
- **Cost per hidden point** = the full length of the window containing the trigger point. Under the defaults (`W = 3`, `L = 10`), if the number of hidden windows is `≥ W` **and** they fall within one `R_NA` assessment period, the whole-window cost `W·L` exactly exceeds the blind-spot rate limit — penetration is caught.
- **When it is not caught.** If the number of hidden windows is `< W`, or they are dispersed across periods, the cost is `L`-scale and stays below the tolerance `R_NA − W·L`; the blind-spot rate check does not fire and penetration succeeds.

**Object-switching statement.** Penetration holds for **sparse-trigger systems** (some windows contain no trigger point) and for **`L < 2N` persistently above-threshold systems** (trigger points spread across 2–3 windows). Counter-example: `N = 13`, `L = 10` — triggers at `t = 13` and `t = 39` fall in windows 2 and 4; hiding 2 windows costs 20 `<` tolerance 30, and the output is engineering convergence.

For `L ≥ 2N` persistently above-threshold systems, every window contains a trigger-completion point (pigeonhole). Hiding a point then requires voiding **all** valid windows, so either the blind-spot rate is exceeded or an `R_NA` reset fires — necessarily. **The pigeonhole exclusion argument still holds under observation with holes.**

General form: compare hidden-point cost (number of windows containing a trigger point × `L`) against tolerance `R_NA − W·L`. Under `c ≥ W` (which implies `L ≥ 2N`) a persistently above-threshold system cannot penetrate. **The hiding analysis targets sparse triggers and `L < 2N`; the exclusion argument targets `L ≥ 2N`. The two objects are not the same and are not to be merged.**

Recommendation: `c ≥ max{2, W}` — a deployment recommendation, **not a decision condition**. (`W ≥ 2`; `W = 1` degenerates to single-window decision, a parameter-side channel for manufacturing convergence — limitation 3.)

**Observation-quality warning (not a decision veto).** The frequency threshold `δ_f` is a reference dimension of the revision record (measured quantity = total revision frequency `f_t`; the measurement protocol is defined at deployment). When `δ_f` is not met an observation-quality warning is issued (the record dimension is degraded). It does **not** enter the three-valued range of liveness element (iv), and it does **not** veto the executability of the procedure. Anti-forgery is carried by the `NA`/`0` distinction and the `R_NA` cap. Deviation of the trigger-rate component (long-run average `≤ 1/(2N)`) is an additional warning reference.

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| **注记机制（三注记均不改变判别）**：活跃性存疑（心跳级"成立·存疑"通过时附注，最弱活跃性证据）；模型外信号（计数起点后有 NA_v 窗时附注，局限 8）；豁免期支撑（心跳级通过窗附注） | **The annotation mechanism. Three annotations; none of them changes the decision.** — liveness provisional … off-model signal … exemption-period support … | **注记机制。三个注记，没有一个改变判定。**——活跃性存疑……模型外信号……豁免期支撑…… | 一致 |
| **"连续"的精确定义**：连续有效观测窗——未观测窗（NA）从序列中剔除；活跃性未定窗等效剔除（处置细节见步骤 3），时长并入未观测时长按 R_NA 处置（保守）。 | **The precise meaning of "consecutive".** *Consecutive valid observation windows.* Unobserved windows (`NA`) are **removed** from the sequence. Windows with undetermined liveness are removed equivalently (handling in step 3), and their duration is added to the unobserved duration and handled under `R_NA` — the conservative direction. | **「连续」的精确含义。***连续的有效观测窗。*未观测窗（NA）从序列中**剔除**。活跃性未定的窗等效地剔除（处置见步骤 3），其时长并入未观测时长、按 R_NA 处置——保守的方向。 | 一致 |
| **判别力依赖声明**：工程收敛的判别力依赖设计者参数诚意——(τ, N) 由设计者选定，过大 N 或贴近误差上界的 τ 会从参数侧制造"无触发"；本框架仅防系统自改参数（3.6 局限 3），不防设计者参数选择 | The discriminating power of engineering convergence **depends on the designer's good faith in choosing parameters**. … An `N` that is too large, or a `τ` close to the error ceiling, manufactures "no trigger" **from the parameter side**. This framework guards only against the system changing its own parameters (limitation 3 in §3.6). It does **not** guard against the designer's parameter choice. | 工程收敛的判别力**取决于设计者选参数时的诚意**。……过大的 N，或贴近误差上界的 τ，会**从参数侧**制造出「无触发」。本框架只防系统改自己的参数（§3.6 局限 3），**不防**设计者的参数选择。 | 一致（「诚意」译为 good faith；原文的讽刺口吻保留在 "manufactures" 上） |
| 故 W·L ≥ 2N 时持续超阈系统（无越界步）**在无 NA 空洞的连续观测下**不可能通过 W 窗判定（确定性排除，非概率降低） | So at `W·L ≥ 2N`, a persistently above-threshold system (with no out-of-range steps) **cannot** pass the W-window decision under continuous observation with no NA holes. This is a **deterministic exclusion, not a probabilistic reduction**. | 因此在 W·L ≥ 2N 时，持续超阈的系统（无越界步）**不可能**在无 NA 空洞的连续观测下通过 W 窗判定。这是**确定性的排除，不是概率上的降低**。 | 一致 |
| **空洞穿透（限定）**：NA 窗剔除后有效窗时间不连续——盲区预算（默认 W·L）> 藏点成本时足以藏全部触发点（等号恰触发盲区率超限；计量见下），缓解=盲区分散约束/抽查随机化入部署设计（与局限 4 同族，承认真实观测缺陷可穿透）。 | **Hole penetration (a limitation, stated).** When `NA` windows are removed, the remaining valid windows are **not contiguous in time**. When the blind-spot budget (default `W·L`) exceeds the cost of hiding a trigger point, the budget suffices to hide **all** trigger points. … Mitigation … is a deployment design matter. This is the same family as limitation 4: **genuine observation defects can penetrate the criterion, and the paper says so.** | **空洞穿透（一项明示的限定）。**NA 窗被剔除后，剩下的有效窗在时间上**不连续**。当盲区预算（默认 W·L）超过藏一个触发点的成本时，该预算足以藏住**全部**触发点。……缓解手段……属部署设计事项。这与局限 4 同族：**真实的观测缺陷可以穿透判据，论文明确这么说。** | 一致（末句加「论文明确这么说」，见说明 2） |
| 藏点成本=触发点所在窗整窗长度——默认（W=3、L=10）下藏点窗数 ≥ W 且同处一个 R_NA 评估周期时整窗成本 W·L 恰触发盲区率超限、穿透被捕获 | **Cost per hidden point** = the full length of the window containing the trigger point. Under the defaults (`W = 3`, `L = 10`), if the number of hidden windows is `≥ W` **and** they fall within one `R_NA` assessment period, the whole-window cost `W·L` exactly exceeds the blind-spot rate limit — penetration is caught. | **每个藏点的成本** = 含触发点的那一窗的整窗长度。在默认值（W=3、L=10）下，若藏点窗数 ≥ W **且**落在同一个 R_NA 评估周期内，整窗成本 W·L 恰好超过盲区率上限——穿透被捕获。 | 一致 |
| 反例 N=13、L=10：触发 t=13/39 分属窗 2/4，藏 2 窗成本 20 < 容限 30，输出工程收敛 | Counter-example: `N = 13`, `L = 10` — triggers at `t = 13` and `t = 39` fall in windows 2 and 4; hiding 2 windows costs 20 `<` tolerance 30, and the output is engineering convergence. | 反例：N=13、L=10——t=13 与 t=39 的触发分别落在窗 2 与窗 4；藏 2 个窗成本 20 < 容限 30，输出为工程收敛。 | 一致 |
| **对象切换声明**：穿透成立适用于触发稀疏系统（部分窗无触发点）与 L < 2N 持续超阈系统……；一般形式：藏点成本=含触发点窗数 × L 与容限 R_NA − W·L 比较——c ≥ W（蕴含 L ≥ 2N）下持续超阈不可穿透；藏点分析针对稀疏触发与 L < 2N、排除论证针对 L ≥ 2N，对象不混同。 | **Object-switching statement.** Penetration holds for **sparse-trigger systems** … and for **`L < 2N` persistently above-threshold systems** … General form: compare hidden-point cost … against tolerance `R_NA − W·L`. Under `c ≥ W` (which implies `L ≥ 2N`) a persistently above-threshold system cannot penetrate. **The hiding analysis targets sparse triggers and `L < 2N`; the exclusion argument targets `L ≥ 2N`. The two objects are not the same and are not to be merged.** | **对象切换声明。**穿透成立，适用于**触发稀疏的系统**……以及 **L < 2N 的持续超阈系统**……一般形式：把藏点成本……与容限 R_NA − W·L 相比。在 c ≥ W（蕴含 L ≥ 2N）下，持续超阈系统无法穿透。**藏点分析针对稀疏触发与 L < 2N；排除论证针对 L ≥ 2N。两个对象不同，不得混同。** | 一致 |
| **观测质量告警（非判定否决）**：……δ_f 不满足时发出观测质量告警（记录维度退化），不进入活跃性 (iv) 三值域、不否决程序可执行性——防伪由 NA/0 区分与 R_NA 上限承担 | **Observation-quality warning (not a decision veto).** … When `δ_f` is not met an observation-quality warning is issued … It does **not** enter the three-valued range of liveness element (iv), and it does **not** veto the executability of the procedure. Anti-forgery is carried by the `NA`/`0` distinction and the `R_NA` cap. | **观测质量告警（不是判定否决）。**……δ_f 不满足时发出观测质量告警……它**不**进入活跃性要素 (iv) 的三值域，也**不**否决程序的可执行性。防伪由 NA/0 的区分与 R_NA 上限承担。 | 一致 |

## 四处说明

1. **加了小标题**：原文「工程收敛（可操作层）」下面是连续四段，没有分节。英文按 A/B/C 切成三块（判定条件 / 输入参数 / 判别力依赖）。内容顺序没动，只是给每块起了名字——因为这一段里「参数表」和「藏点分析」在原文中混在一起，工程读者需要能跳读。

2. **一句加了的话**：空洞穿透那段末尾 `— and the paper says so.` 原文没有。加它是因为这段是全篇最容易被读者当成「作者在掩饰」的地方：一个判据自己承认能被穿透，读者会以为作者在打圆场。加这半句是把话说白：**这不是掩饰，是明示。** **可删。**

3. **参数表是新增形式**：原文的八个参数是写在连续句子里的（「观测窗长（L）、窗口数（W）、修正周期（P：……）、……」）。英文改成表格，加了一列「必需／可选」——**这一列原文没有明说，是从「惯例参数，仅告警参考；其余为必需参数」这句话反推出来的**。如果这个分类不对，表头那一列整个可以删掉，正文句子能独立成立。

4. **没合并任何数值**：`2·W·L`、`W·L ≥ c·(2N)`、`t = N + k·2N`、`c ≥ max{2, W}`、`R_NA − W·L`、反例的 `N=13/L=10/t=13/39/20<30` 全部逐个核过，没有取整、没有约化。
