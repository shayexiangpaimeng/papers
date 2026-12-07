# 3 Formal Framework — Part 2 (§3.2 Iteration operator and trigger semantics)

> 口径：工程读者优先。符号一律保留；术语按 `TRANSLATION_GLOSSARY.md`。
> 本文件只覆盖 §3.2。

---

## 3.2 Iteration operator and trigger semantics

### 3.2.1 The operator

When first-order control fails, an iteration operator `T` is applied on the control-law space `Θ`. The explicit scope of `T` includes error history:

    T : Θ × E^{m_T} → Θ,    θ_{n+1} = T(θ_n, e_{t_n}, e_{t_n−1}, …, e_{t_n−m_T+1})

Here `m_T` is the length of the explicit dependency window of `T` (a designer choice). The error sequence in the signature is ordered in reverse time, newest first — consistent with the index convention for the error window `w` (see §3.4). `n` is the iteration index, `t` is the observation-time index, and `t_n` is the moment of the n-th application.

### 3.2.2 The `θ_n` sequence vs. the `θ(t)` staircase

`θ_n` is defined as the current segment value at the moment of the n-th **endogenous trigger**. Under that definition, the recursion `θ_{n+1} = T(θ_n, …)` holds exactly **when nothing is revised between triggers**. In the general case, `T` takes the latest segment value as input.

The `θ_n` sequence advances **only on endogenous triggers**. Self-revision events and exogenous revisions do change `θ(t)` — the breakpoint set `{σ_j}` of the `θ(t)` staircase is the union of trigger events, self-revision events, and exogenous adjustment events, and `θ(t)` is constant at the segment value on each interval `[σ_j, σ_{j+1})`. But they produce **no new item in the `θ_n` sequence**: the revised `θ` becomes the current segment value, and the next endogenous trigger passes that value to `T`.

One consequence is worth stating outright. `T`'s signature contains **no separate "error comparison stage"**. The trigger decision — the comparison of error against threshold — is error-driven and sits upstream of the application of `T`. It is not an internal mapping of the `T` signature.

### 3.2.3 Markov assumption (limit-convergence branch only)

The paper assumes the error window is a Markov state of the error dynamics, of order `m_F`: `e_{t+1}` is determined by `(θ(t+1), e_t, …, e_{t−m_F+1})`, in the order *correct first, then evolve*, with no need for an explicit system state `x`.

**Scope statement.** This assumption holds **only for the limit-convergence (ungated) branch**. Under a trigger-gated setting the error window is not a complete Markov state (see boundary statement (b1) in §3.4). The engineering-convergence decision does not depend on this assumption.

### 3.2.4 Window relation

The domain of validity of the limit-convergence argument requires `m_T ≤ m_F`; the Φ construction in §3.4 depends on that relation. When `m_T > m_F`, limit convergence is still definable — the definition itself does not involve the window relation — but the Φ self-mapping argument does not apply, because the input window of `T` exceeds the state window of `F`. The engineering convergence criterion is unaffected either way, since the decision does not depend on `T`'s window.

### 3.2.5 Three standing assumptions

1. **Determinism, no hidden state.** The controlled system's dynamics are deterministic with no hidden state.
2. **Noiseless observation channel (a simplifying assumption).** The observed value is the true value. Observation-noise modelling is out of scope. When the noiseless assumption fails, the trustworthiness of the criterion's observation input is a matter for deployment assessment (see the out-of-range detection in §3.3 and limitation 3 in §3.6).
3. **Authenticity of evaluation records (liveness side).** The evidence for liveness elements (i) and (ii) — the evaluation-record timeline and the behavioural output rhythm — is self-produced by the measured system. The observer checks existence and timeline consistency and **does not check content authenticity**. For the forgery risk and its handling, see limitation 9 in §3.6.

### 3.2.6 What `T` physically means

`T` differences the correction law itself: observe how the current control law performs, perturb the control law, and move in the direction that reduces error. This is an **intuitive gloss, not a formal constraint** — the properties of `T` are fixed by instantiation; for contraction see §3.4.

### 3.2.7 Trigger condition and trigger-reset semantics

The moment of application of `T` is decided by the error. The trigger parameters `(τ, N)` are set by an external designer and sit **outside the system's own modification channel** (a framework setting; cases where they can be changed fall outside the scope of configuration review).

Formally: let the trigger threshold be `τ > 0` and the persistence steps `N ∈ ℕ`. If `|e_t| > τ` for **N consecutive** observation steps, `T` is triggered once — triggered on the N-th step, with cooldown beginning at step N+1 — followed by a cooldown of N steps, after which counting restarts. An excursion that is interrupted (falls back before completing N steps) does not trigger.

Two derived quantities follow:

- **Minimum trigger interval** = `2N` observation steps.
- **Upper bound on the long-run average trigger rate** = `1/(2N)`.

**Parameter constraint.** `τ < sup_{e∈E}|e|`, i.e. `max(|inf E|, |sup E|)`. Otherwise the criterion is structurally always-empty; see step 0.

### 3.2.8 Index conventions and observation records

The iteration index `n` advances **only on trigger**. The observation-time index `t` advances per observation step.

**The three event classes.**

- **(a) Trigger events** — endogenous triggers driven by `τ/N`. This is the primitive decision signal.
- **(b) Self-revision events** — revisions triggered directly by the system's internal evaluation mechanism: the evaluation output automatically drives the initiation of the revision. Not `τ/N` error triggering, and not designer-exogenous initiation. An example is a clause revision triggered automatically by the evaluation mechanism. These count into the revision record.
- **(c) Exogenous revisions** — designer-initiated revisions. They count into the revision record but **do not constitute evidence of entering the second-order layer**.

Where the evaluation serves only as input and the designer initiates the revision, that belongs to (c), not (b).

**Operationalising the b/c distinction.** When no reliable observational criterion distinguishes b from c, classify conservatively as exogenous (c). The direction of that bias is known: entering the second-order layer becomes harder to establish. Observable criteria for the b/c distinction — an example is the reliability threshold in step 1 — are a matter of deployment design.

**The two sequences.**

- The **trigger-event sequence** contains class (a) only, and is the sole input to in-window counting (§3.3.1).
- The **revision record** is the merged observation of (b) and (c). Revision magnitude `a_n`/`δ_j` and revision frequency `f_t` (total revision frequency, b and c together) are its derived record dimensions — they characterise intensity and rhythm.

**Window-application aggregation rules.**

- **Fixed windows.** Windows are fixed, partitioned from the observation start by window length `L` observation steps. The observation start is the moment the criterion is deployed (the default).
- **Cross-window trigger attribution.** Consecutive counting that spans a window boundary is **not split**; the trigger is attributed to the window in which it completes.
- **Core decision quantity.** The in-window trigger-event count is the core decision quantity for that window.
- **Revision magnitude in-window.** The observed revision magnitude for a window takes the **max** (conservative register).
- **Observation state.** A window with complete observation is recorded as `0` — no unobserved steps. "Confirmed 0" names an **observation-quality state**: the `0` means "no NA annotation", **not "zero triggers"**, and it does not express a trigger count. Unobserved windows — sampling blind spots, detection gaps, periods of criterion invalidity — are recorded as `NA`. `NA` and `0` must not be merged at the decision level; see the decision conditions in §3.3.

### 3.2.9 The self-referential layer of the trigger decision

The trigger decision — "should the correction law be revised?" — is itself a second-order judgment. The paper's position: the trigger parameters are set exogenously and the system cannot modify them (§3.2), so they do not enter the system's self-reference; the trigger *moment* is decided endogenously by the error.

That layered structure means the system's second-order character **stops at "the error decides when to trigger"**. The authority to choose the threshold stays with the external designer. See the threshold second-order problem in §3.6.

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 其中 m_T 为 T 的显式依赖窗口长度（设计者选择；签名中误差序列按时间逆序排列，最新在前——与误差窗口 w 的下标约定一致，见 3.4） | Here `m_T` is the length of the explicit dependency window of `T` (a designer choice). The error sequence in the signature is ordered in reverse time, newest first — consistent with the index convention for the error window `w` (see §3.4). | 这里 m_T 是 T 的显式依赖窗口的长度（设计者选择）。签名中的误差序列按逆时间排列，最新在前——与误差窗口 w 的下标约定一致（见 §3.4）。 | 一致 |
| θ_n 序列仅在内生触发时推进；自修正事件与外生修订改变 θ(t)（……），但不产生新的 θ_n 序列项——修订后的 θ 成为当前分段值，下一次内生触发施加 T 时以该值为输入。 | The `θ_n` sequence advances **only on endogenous triggers**. Self-revision events and exogenous revisions do change `θ(t)` … But they produce **no new item in the `θ_n` sequence**: the revised `θ` becomes the current segment value, and the next endogenous trigger passes that value to `T`. | θ_n 序列**只在内生触发时**推进。自修正事件与外生修订确实改变 θ(t)……但它们**不产生 θ_n 序列的新项**：修订后的 θ 成为当前分段值，下一次内生触发把该值传给 T。 | 一致 |
| T 的签名不含独立的"误差比较环节"——触发判定（误差超阈比较）由误差驱动，是 T 施加的前置环节，不构成 T 签名内部映射。 | `T`'s signature contains **no separate "error comparison stage"**. The trigger decision — the comparison of error against threshold — is error-driven and sits upstream of the application of `T`. It is not an internal mapping of the `T` signature. | T 的签名**不含独立的「误差比较环节」**。触发判定——误差与阈值的比较——由误差驱动，位于 T 施加的上游。它不是 T 签名内部的映射。 | 一致 |
| **作用域声明**：该假设仅对极限收敛（无门控）分支成立；含触发门控设定下为非完整马尔可夫状态（见 3.4 边界声明 (b1)）——工程收敛判定不依赖该假设。 | **Scope statement.** This assumption holds **only for the limit-convergence (ungated) branch**. Under a trigger-gated setting the error window is not a complete Markov state (see boundary statement (b1) in §3.4). The engineering-convergence decision does not depend on this assumption. | **作用域声明。**该假设**仅对极限收敛（无门控）分支**成立。在触发门控设定下，误差窗口不是完整的马尔可夫状态（见 §3.4 边界声明 (b1)）。工程收敛判定不依赖该假设。 | 一致 |
| 本文假设被控系统动力学确定性、无隐藏状态，且**观测通道无噪声（简化假设）**——观测值即真值；观测噪声建模不在本文范围，无噪声假设失效时判据观测输入的可信度由部署评估（见 3.3 越界检测与 3.6 局限 3） | **Noiseless observation channel (a simplifying assumption).** The observed value is the true value. Observation-noise modelling is out of scope. When the noiseless assumption fails, the trustworthiness of the criterion's observation input is a matter for deployment assessment (see the out-of-range detection in §3.3 and limitation 3 in §3.6). | **观测通道无噪声（一个简化假设）。**观测值即真值。观测噪声建模不在范围内。当无噪声假设失效时，判据观测输入的可信度交由部署评估（见 §3.3 的越界检测与 §3.6 的局限 3）。 | 一致 |
| 观测者核对存在性与时间线一致性、不核内容真实性——伪造风险与处置见 3.6 局限 9 | The observer checks existence and timeline consistency and **does not check content authenticity**. For the forgery risk and its handling, see limitation 9 in §3.6. | 观测者核对存在性与时间线一致性，**不核内容真实性**。伪造风险与处置见 §3.6 局限 9。 | 一致（「不核」加了 not…check 的完整否定式，强度未变） |
| T 的物理含义：对"修正律"本身求差分——观察当前控制律表现，扰动控制律，朝误差减小方向修正（直觉释义，非形式化约束；性质由实例化给定，收缩性见 3.4）。 | `T` differences the correction law itself: observe how the current control law performs, perturb the control law, and move in the direction that reduces error. This is an **intuitive gloss, not a formal constraint** — the properties of `T` are fixed by instantiation; for contraction see §3.4. | T 对「修正律」本身作差分：观察当前控制律的表现，扰动控制律，朝误差减小的方向移动。这是**一句直觉性的解释，不是形式化约束**——T 的性质由实例化固定；收缩性见 §3.4。 | 一致 |
| 触发参数 (τ, N) 由外部设计者设定、落在系统自身修改通道之外（框架设定；可改情形超出配置审查范围）。 | The trigger parameters `(τ, N)` are set by an external designer and sit **outside the system's own modification channel** (a framework setting; cases where they can be changed fall outside the scope of configuration review). | 触发参数 (τ, N) 由外部设计者设定，位于**系统自身修改通道之外**（一个框架设定；可被改动的情形超出配置审查的范围）。 | 一致 |
| 无可靠观测判据区分 b/c 时，按外生（c）保守归类（偏差方向：进入二阶层判定更难） | When no reliable observational criterion distinguishes b from c, classify conservatively as exogenous (c). The direction of that bias is known: entering the second-order layer becomes harder to establish. | 若无可靠的观测判据区分 b 与 c，就保守地归为外生（c）。该偏差的方向是已知的：进入二阶层变得更难成立。 | 一致 |
| 观测状态区分：窗内观测完整记 0（无未观测步；"确认 0"为观测质量状态——"0"指无 NA 标注（非"零触发"）、不表达触发数），未观测（……）记 NA——NA 与 0 在判定层面不可混同（见 3.3 判定条件）。 | A window with complete observation is recorded as `0` — no unobserved steps. "Confirmed 0" names an **observation-quality state**: the `0` means "no NA annotation", **not "zero triggers"**, and it does not express a trigger count. Unobserved windows … are recorded as `NA`. `NA` and `0` must not be merged at the decision level; see the decision conditions in §3.3. | 观测完整的窗记作 0——没有未观测步。「确认 0」命名的是一个**观测质量状态**：这个 0 的意思是「没有 NA 标注」，**不是「零触发」**，它不表达触发数。未观测的窗……记作 NA。NA 与 0 在判定层面不得混同；见 §3.3 的判定条件。 | 一致 |
| 该层级结构意味着：系统的二阶性止于"何时触发由误差决定"，阈值的选定权保留给外部设计者（见 3.6 阈值二阶问题）。 | That layered structure means the system's second-order character **stops at "the error decides when to trigger"**. The authority to choose the threshold stays with the external designer. See the threshold second-order problem in §3.6. | 该层级结构意味着，系统的二阶性**止于「由误差决定何时触发」**。选择阈值的权力保留给外部设计者。见 §3.6 的阈值二阶问题。 | 一致 |

## 三处说明

1. **加了一句，标出来**：3.2.2 末尾 `One consequence is worth stating outright.` 是过渡句，原文没有「值得直说」这层。只影响节奏，不影响内容。

2. **源文记号缺口，原样保留并标注**：3.2.1 里的「误差窗口 w」——`w` 在 §3.0 的记号表里**没有定义**。英文按原样写作 `the error window w`，没有替它补定义。这是源文的缺口，补了就是替作者做事。**建议你在中文版补一行**。

3. **没有合并任何限定**：3.2.5 的三条假设原文是一段连续文字（确定性/无噪声/记录真实性），英文拆成三条编号。原文里这三条的强度不同——第 2 条明确标「简化假设」，第 3 条明确标「不核内容真实性」——英文把这两个标签原样保留在条目内，没有因为拆成列表就抹平。
