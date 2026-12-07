# 3 Formal Framework — Part 7 (§3.4 Outcome labeling and convergence sufficiency)

> 口径：工程读者优先。公式编号 (3.4-1)…(3.4-5) 原样保留；数学术语按标准译法。
> 本文件＝§3.4 全部。理论论证部分**仅指极限收敛分支与命题 L1**。

---

## 3.4 Outcome labeling and convergence sufficiency

> Scope note: the theoretical argument in this section refers **only** to the limit-convergence branch and to Proposition L1.

### ① Outcome labeling (the criterion-output layer)

**Object domain**: systems that are **live and have entered the second-order layer**. Systems that never entered it, and criterion-invalid systems, do not participate — **criterion invalid is not divergence**, and is not mapped to an outcome.

The classification has two levels: **idealised configuration labels** (theoretical naming, based on observable proxies) and **operational discrimination** (currently covering only the convergence class; limit-cycle and divergence discrimination are not implemented).

1. **Convergence** — label: the configuration satisfying the criterion; discrimination: engineering convergence (the operational path; limit convergence belongs to idealised labeling only). The label holds **only while convergence is output**; once overturned, the label is withdrawn (becomes unlabeled; see the scale statement for conflict handling).

2. **Limit cycle** — label: triggers and revisions do not tend to zero but are periodic — "periodic overturn and restart". Discrimination requires an error-pattern signal to judge whether "the same problem" has recurred. The error pattern is a **derived signal extracted from the observation input `e_t`** (e.g. periodicity of the error sequence). **The discrimination procedure is not implemented**; it is research agenda 4.

3. **Divergence** — an **off-model placeholder**. Error out-of-range (beyond the domain `E`) is an off-model event. **The codomain of `F` is `E`** (§3.3), so in-model error does not go out of range; out-of-range is an (iii-b) model-assumption violation, and `K` consecutive out-of-range observations trigger criterion invalidity (§3.3 detection item; unrecoverable; a single occurrence only records an `NA_v` warning).

   **There is no dedicated divergence-discrimination protocol.** Out-of-range is identified by the (iii-b) `K`-threshold detection, and that identifies only off-model events. Divergence is an off-model placeholder — so the outcome labels are in fact **two configurations (convergence / limit cycle) plus an off-model placeholder**.

   If out-of-range occurs, the premise of the Φ argument fails. That failure is an **assumption-dependency item** (`F` codomain = `E` is the premise for the self-map closure of Φ). It is **not the same class** as the gating-related obstruction, and is listed separately in boundary statement (d).

**Completeness and applicability statement.** The outcome classification is an idealised configuration labeling, **not a complete partition of phase space**. Many non-convergent intermediate states exist in reality; the criterion's output on intermediate states is "not converged (monitoring)", with no further subdivision.

**Scale statement.** Engineering convergence is a **within-window observation statement** — quiet inside W windows. Discrimination of longer-scale signals (e.g. the long period of a limit cycle) does not exist until research agenda 4 is implemented. At the current scale, **when the engineering-convergence output conflicts with an outcome label, the criterion output governs**.

**Transience of the label.** An outcome label is a **transient configuration tag**; it does not constitute a taxonomic assertion about long-run system behaviour. The cycle "engineering convergence → trigger → engineering convergence" (a descriptive limit cycle) repeatedly earns the "convergence" label during silent window periods. **That conflict has no independent expression at the output layer.**

### ② Convergence sufficiency (the theoretical argument)

#### Single-window no-trigger note (practical branch; a corollary of trigger semantics)

If every observation step in a whole window is in-band (`|e_t| ≤ τ` throughout the window, with no out-of-range steps — an out-of-range step counts as above-threshold, see §3.3 (iii-b)), then that window has no trigger.

Careful: entering the band **only resets the trigger count**. After entering the band, if the error again exceeds the threshold for `N` steps, a trigger still occurs. This implication is a direct corollary of the trigger definition; it is a **single-window** condition only and **is not a sufficient condition for convergence**.

#### W-window-level sufficient condition (practical branch; deployed through an optional deployment-side pre-check)

Suppose the deployment side has configured **per-observation-step error monitoring** — an optional pre-check, decoupled from the decision procedure.

**Pre-check reliability assumption**: the per-step error monitoring misses nothing. Its validity is verified on the deployment side. (Sampling review can only **falsify** "no misses", never confirm it. The pre-check does not assume the system self-certifies — consistent with the position in §3.3.)

If:

- **W consecutive valid observation windows are each fully in-band**, and
- the system has entered the second-order layer (a decision-condition prerequisite), and
- there is **no self-revision event after the current convergence-counting start** (or b/c discrimination is undeployed and the step-1 mark is not set true), and
- liveness remains holding (fully live),

then the per-window decision outputs engineering convergence.

This condition is a **sufficient condition** for engineering convergence. It is **sufficient, not necessary**: a no-trigger configuration in which the error oscillates near the threshold without exceeding it for `N` consecutive steps passes the per-window decision just as well.

#### The theoretical argument for limit convergence (idealised branch; a conditional statement)

In the idealised case with no trigger gating (T applied at every observation step), let the state space be `Ω = Θ × E^{m_F}` (carrying the error history window; domain of validity restricted to `m_T ≤ m_F`, §3.2). Define the self-map Φ as

```
Φ(θ, w) = ( T(θ, w_{(1):m_T}), shift(w, F(θ', w)) )        (3.4-4)
```

where `w ∈ E^{m_F}` is the error window with **index 1 = newest, m_F = oldest** (consistent with the "newest first" convention of the `T` signature); `w_{(1):m_T}` takes the first (newest) `m_T` entries of the window and passes them directly to `T`; and `θ' = T(θ, w_{(1):m_T})` is the post-correction control law (*correct first, then evolve*). **`shift(w, e') = (e', w₁, …, w_{m_F−1})` is a head-push shift**: the new error `e'` is pushed into the newest slot and the oldest entry `w_{m_F}` is discarded.

The composite norm is

```
‖(θ, w)‖ = ‖θ‖ + ‖w‖_λ,    ‖w‖_λ = Σ_{i=1}^{m_F} λ^{i} |w_i|    (3.4-5)
```

with `0 < λ < 1` a geometric decay weight (newest entry weighted most, i.e. exponential forgetting).

**How λ acts on contraction.** The shift makes the `w`-component's Lipschitz contribution decay by `λ`. The direct `w` gain of `T` is amplified by `|b|/λ` and is **not** suppressed by `λ` (linear-minimal-case notation, see the correction statement), and is constrained by `|b| + |cb + d| < 1`.

**Norm-register statement.** `L_T` and `L_F` are Lipschitz-constant notation **with respect to the composite norm (3.4-5)**, and are to be distinguished from the observation window length `L`. The θ-direction component is written `L_T^θ` (see the correction statement below).

**The condition statement.** If `Ω` is complete — `Θ` completeness verified, plus `E` closed and bounded, premises explicitly listed; the `F` codomain `= E` guarantees the self-map closure of Φ, and is an assumption-dependency item — **and** Φ is a contraction on `Ω` (a contraction constant `κ < 1` exists for the above weighted norm; notation as distinguished above), then by the **Banach fixed-point theorem** Φ has a unique fixed point `(θ*, w*)`, and the iteration sequence `(θ_n, w_n)` converges to it with `d_n → 0`.

**That conclusion is a conditional statement.**

**A note on the unweighted norm.** Under the unweighted `sup|w|` norm the shift is **not** contracting: for `m_F ≥ 2` the `w`-direction Lipschitz constant is exactly 1, with equality attained at `w = (1, 0, …)`. For `m_F = 1` the shift is trivial and the unweighted norm can contract — counter-example `a = 0, b = 0.5, c = d = 0`, `Θ = E = [−1, 1]`, giving `κ = 0.5 < 1`.

#### Necessary condition for contraction (correction statement)

The weighted norm suppresses **only** the `w`-component's Lipschitz contribution. The freedom in `λ` can solve the contraction obstruction **in the `w` direction only** (the one created by the shift); it does not touch the θ component.

`T`'s Lipschitz constant in the θ direction — `L_T^θ`, with the θ component measured in the `Θ` norm, **not scaled by `λ`** — must satisfy **`L_T^θ < 1`** (the necessary condition for θ-direction contraction).

Accordingly, the precise form of the open problem (research agenda 1) is:

> **Given that `T` satisfies θ-direction contraction (`L_T^θ < 1`), does there exist a `λ` making Φ a contraction with respect to the weighted norm?**

This replaces the looser phrasing "can a choice of `λ` manufacture contraction on its own". Derivation of an upper bound on the contraction constant `κ` (an explicit relation among `L_T^θ`, `L_T^w`, `L_F` and `λ`) is part of that agenda (§6) and **is not a conclusion this paper commits to**.

**The weighted-norm scheme is a candidate construction under an open problem.** This paper does **not** claim that general systems satisfy the contraction premise. The linear minimal case has a constructive positive example and an exact characterisation (next subsection), and the norm construction passes internal-consistency checks there. The general case remains an open problem.

### ③ Constructive progress on the linear case (Proposition L1 — a stage result of research agenda 1)

> **On the label "not a committed conclusion of this paper":** it means *not part of this paper's formal contribution*. It does **not** mean the result is unverified.

**Reading guide.** This item is a stage-progress anchor for research agenda 1 — part of the evidence chain for "the framework can be instantiated", not a contribution claim. The main-text conclusions (the necessary-and-sufficient characterisation, the positive example) do **not** depend on the derivation details in Appendix B. Skipping Appendix B does not affect understanding of §3–§6.

For the scalar linear minimal system (`m_F = m_T = 1`, `T(θ, e) = aθ + be`, `F(θ, e) = cθ + de`) an exact characterisation has been obtained. The exact induced norm under the weighted norm `‖(θ, e)‖ = |θ| + λ|e|` is

```
κ(λ) = max{ |a|(1 + λ|c|),  |b|/λ + |cb + d| }        (3.4-1)
```

**Necessary-and-sufficient statement.** For `λ ∈ (0, 1)`, `κ(λ) < 1` **if and only if** `λ ∈ I` (`I` below, eq. (3.4-2)). Hence a contracting weighted norm exists **if and only if** `I ∩ (0,1) ≠ ∅`.

**Premise set**: self-map invariance, completeness of `Θ`/`E`, and `F` codomain `= E`. The necessary-and-sufficient claim holds **with respect to these premises**.

The derivation of (3.4-1), all degenerate branches, the optimal-λ boundary rules, the necessary-condition extension, the boundary statements and the counter-examples are in **Appendix B**.

The λ interval (within the `λ ∈ (0,1)` weighted-norm family):

```
I = ( |b| / (1 − |cb + d|),  min{ 1, (1/|a| − 1)/|c| } )        (3.4-2)
```

**Characterisation-domain statement.** The necessary-and-sufficient characterisation is confined to the **`λ ∈ (0,1)` weighted-norm family**. The exponential-forgetting semantics is inherited from `m_F ≥ 2`. At `m_F = 1`, `λ > 1` also yields a legitimate norm, and out-of-domain contraction is **not covered** by the characterisation.

Counter-example: `a = 0.5, b = 0.55, c = 0.5, d = 0.225`, `Θ = [−3, 3]`, `E = [−2, 2]`. Self-map holds (`|T| ≤ 2.6`, `|F| ≤ 1.75`). In-domain `I = (1.1, 1) = ∅`. At `λ = 1.5`, `κ = 0.875 < 1` — contraction exists. (`|F|` upper bound computed in the composite register: `|ca| sup Θ + |cb + d| sup E = 0.25 × 3 + 0.5 × 2 = 1.75`, consistent with the 10/9 example.)

**Degenerate branches and optimal-λ boundary rules** (four degenerate branches; cases (i)(ii)(iii) and the `α ≥ 1` case; all counter-examples) are stated in full in Appendix B. The main text retains the positive example:

Explicit positive example: `a = 0.5, b = 0.3, c = 0.2, d = −0.2`, `Θ = E = [−1, 1]`. Self-map invariance holds; at `λ = 0.7`, `κ = 0.57`; the fixed point is unique; the iteration-difference norm ratio is verified `≤ κ`.

The positive root of the balance equation

```
|a||c|λ² + (|a| − |cb + d|)λ − |b| = 0        (3.4-3)
```

gives the optimal `λ` (selection rule in Appendix B). The necessary-condition extension (three items (a)(b)(c), with scope restrictions) and the boundary statements (five obstructions (a)(b1)(b2)(c)(d)) are stated in full in Appendix B. **The open problems and recovery paths of this argument are listed as research agenda 1.**

**The Register B counterpart.** Under Register B, contraction is **meaningless** — the scale is not a norm (§3.1). The sufficiency statement for engineering convergence holds across both registers. **The paper's case (§4) does not test sufficiency**; it reports observations only.

**What Appendix B is for.** The necessary-and-sufficient characterisation and the boundary rules serve as a **linear benchmark**, against which convergence tests of agenda-1 nonlinear numerical methods can be compared. The exact solution of the linear case is **the validation anchor for nonlinear algorithms**.

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 结局标注的对象域：**活跃且已进入二阶层**的系统（未进入二阶层/判据失效系统不参与——判据失效不等于发散，不映射到结局） | **Object domain**: systems that are **live and have entered the second-order layer**. Systems that never entered it, and criterion-invalid systems, do not participate — **criterion invalid is not divergence**, and is not mapped to an outcome. | **对象域**：**活跃且已进入二阶层**的系统。从未进入二阶层的系统，以及判据失效的系统，不参与——**判据失效不是发散**，也不映射到结局。 | 一致（「criterion-invalid」为误译风险点，见说明 1） |
| **发散无专门判别协议**：越界由 (iii-b) 的 K 阈值检测识别，仅识别模型外事件——发散为模型外占位，结局标注实为两构型（收敛/极限环）+ 模型外占位 | **There is no dedicated divergence-discrimination protocol.** Out-of-range is identified by the (iii-b) `K`-threshold detection, and that identifies only off-model events. Divergence is an off-model placeholder — so the outcome labels are in fact **two configurations (convergence / limit cycle) plus an off-model placeholder**. | **没有专门的发散判别协议。**越界由 (iii-b) 的 K 阈值检测识别，而那只识别模型外事件。发散是模型外占位——因此结局标注实际上是**两个构型（收敛／极限环）加一个模型外占位**。 | 一致 |
| **尺度声明**：工程收敛是窗口内观测声明（W 窗内的安静）；……现有尺度下，工程收敛输出与结局标注冲突时以判据输出为准。 | **Scale statement.** Engineering convergence is a **within-window observation statement** — quiet inside W windows. … At the current scale, **when the engineering-convergence output conflicts with an outcome label, the criterion output governs**. | **尺度声明。**工程收敛是一个**窗内观测声明**——W 个窗之内的安静。……在当前尺度下，**当工程收敛输出与结局标注冲突时，以判据输出为准**。 | 一致 |
| **标注的暂态性**：结局标注为暂态构型标签，不构成对系统长期行为的分类学断言——"工程收敛→触发→工程收敛"循环（描述性极限环）在静默窗期反复获"收敛"标注，该冲突在输出层无独立表达。 | **Transience of the label.** An outcome label is a **transient configuration tag**; it does not constitute a taxonomic assertion about long-run system behaviour. The cycle "engineering convergence → trigger → engineering convergence" (a descriptive limit cycle) repeatedly earns the "convergence" label during silent window periods. **That conflict has no independent expression at the output layer.** | **标注的暂态性。**结局标注是一个**暂态构型标签**；它不构成关于系统长期行为的分类学断言。「工程收敛 → 触发 → 工程收敛」这一循环（一个描述性的极限环）在静默窗期反复获得「收敛」标注。**该冲突在输出层没有任何独立表达。** | 一致 |
| 注意入带仅重置触发计数，入带后误差重新超阈 N 步仍会触发；该蕴含为触发定义的直接推论，仅为单窗条件，不构成收敛的充分条件。 | Careful: entering the band **only resets the trigger count**. After entering the band, if the error again exceeds the threshold for `N` steps, a trigger still occurs. This implication is a direct corollary of the trigger definition; it is a **single-window** condition only and **is not a sufficient condition for convergence**. | 注意：进入带内**只重置触发计数**。进入带内之后，如果误差再次超过阈值达 N 步，仍然会触发。这个蕴含是触发定义的直接推论；它**只是单窗条件**，**不构成收敛的充分条件**。 | 一致 |
| 该条件为工程收敛的充分条件（充分非必要：误差在阈值附近振荡但未连续 N 步超阈的无触发形态同样通过逐窗判定）。 | This condition is a **sufficient condition** for engineering convergence. It is **sufficient, not necessary**: a no-trigger configuration in which the error oscillates near the threshold without exceeding it for `N` consecutive steps passes the per-window decision just as well. | 该条件是工程收敛的**充分条件**。它**充分但不必要**：误差在阈值附近振荡、但未连续 N 步超过阈值的无触发形态，同样能通过逐窗判定。 | 一致 |
| 注：在未加权 sup|w| 范数下 shift 不收缩（m_F≥2 时 w 方向 Lipschitz 恰为 1，w=(1,0,…) 达等号；m_F=1 时 shift 平凡、未加权范数可收缩——反例 a=0、b=0.5、c=d=0、Θ=E=[−1,1]：κ=0.5<1） | **A note on the unweighted norm.** Under the unweighted `sup|w|` norm the shift is **not** contracting: for `m_F ≥ 2` the `w`-direction Lipschitz constant is exactly 1, with equality attained at `w = (1, 0, …)`. For `m_F = 1` the shift is trivial and the unweighted norm can contract — counter-example `a = 0, b = 0.5, c = d = 0`, `Θ = E = [−1, 1]`, giving `κ = 0.5 < 1`. | **关于未加权范数的一点说明。**在未加权的 sup|w| 范数下，shift **不**收缩：当 m_F ≥ 2 时，w 方向的 Lipschitz 常数恰为 1，在 w = (1, 0, …) 处取等号。当 m_F = 1 时 shift 是平凡的，未加权范数可以收缩——反例 a=0、b=0.5、c=d=0、Θ=E=[−1,1]，得 κ=0.5<1。 | 一致 |
| **自由度为**……**λ 的自由度仅能解决 w 方向（shift 造成）的收缩障碍，不改变 θ 分量**；据此，开放问题（研究议程 1）的精确表述为：在 T 满足 θ 方向收缩（L_T^θ < 1）的前提下，是否存在 λ 使 Φ 对加权范数整体收缩——而非"λ 取值能否独立制造收缩" | The freedom in `λ` can solve the contraction obstruction **in the `w` direction only** … Accordingly, the precise form of the open problem (research agenda 1) is: *Given that `T` satisfies θ-direction contraction (`L_T^θ < 1`), does there exist a `λ` making Φ a contraction with respect to the weighted norm?* This replaces the looser phrasing "can a choice of `λ` manufacture contraction on its own". | λ 的自由度**只能解决 w 方向的收缩障碍**……相应地，开放问题（研究议程 1）的精确表述是：*在 T 满足 θ 方向收缩（L_T^θ < 1）的前提下，是否存在一个 λ，使 Φ 关于加权范数成为收缩映射？*这取代了较松的表述「λ 的选取能否自己制造收缩」。 | 一致 |
| **加权范数方案为开放问题下的候选构造**，本文不声称一般系统满足收缩前提 | **The weighted-norm scheme is a candidate construction under an open problem.** This paper does **not** claim that general systems satisfy the contraction premise. | **加权范数方案是一个开放问题之下的候选构造。**本文**不**声称一般系统满足收缩前提。 | 一致 |
| **"非本文承诺结论"=不属本文正式贡献，非结果未验证** | **On the label "not a committed conclusion of this paper":** it means *not part of this paper's formal contribution*. It does **not** mean the result is unverified. | **关于「非本文承诺结论」这个标签**：它的意思是*不属于本文的正式贡献*。它**不**意味着结果未经检验。 | 一致 |
| 若预运行不可行……（见 part5）；**口径 B 对应物**：口径 B 下收缩性无意义（标度非范数，见 3.1），工程收敛的充分性说明两口径通用；本文案例（第 4 节）不检验充分性，仅报告观测。 | **The Register B counterpart.** Under Register B, contraction is **meaningless** — the scale is not a norm (§3.1). The sufficiency statement for engineering convergence holds across both registers. **The paper's case (§4) does not test sufficiency**; it reports observations only. | **口径 B 的对应物。**在口径 B 下，收缩性**没有意义**——标度不是范数（§3.1）。工程收敛的充分性说明在两个口径下都成立。**本文的案例（§4）不检验充分性**；它只报告观测。 | 一致 |

## 三处说明

1. **一个我差点漏掉的误译**：「判据失效系统」我初稿写成了 `error-invalid systems`，现已全部改为 `criterion-invalid systems`（正文与回译表两处）。**这类词的混淆后果很重**——`error-invalid` 会被读成"误差无效"，而原文说的是"判据失效"，两者在本文里是完全不同的东西。凡本文出现 invalid，一律指 **criterion invalid**，没有其他含义。

2. **公式符号一律未动**：`Φ(θ, w) = ( T(θ, w_{(1):m_T}), shift(w, F(θ', w)) )`、`‖w‖_λ = Σ_{i=1}^{m_F} λ^{i} |w_i|`、`κ(λ) = max{…}`、`I = ( … )`、`|a||c|λ² + … − |b| = 0` —— 逐字符核过，包括上下标、负号（U+2212）、区间括号的开闭。**这是全文最容易"看着差不多就过"的地方**，也是唯一能让人照着复现的地方。

3. **数值全部原样**：`m_F = m_T = 1`、`λ = 0.7 / κ = 0.57`、`λ = 1.5 / κ = 0.875`、反例的 `a=0.5, b=0.55, c=0.5, d=0.225`、`|T| ≤ 2.6 / |F| ≤ 1.75`、`0.25 × 3 + 0.5 × 2 = 1.75`、`m_F = 1 时 κ = 0.5` —— 一个没改、一个没约。附录 B 里还有一份更完整的，那里的数字要单独核一次。
