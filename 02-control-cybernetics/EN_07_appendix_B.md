# Appendix B — Degenerate branches, boundary rules and the necessary-condition extension

> Detail for §3.4 ③. The complete derivation and itemisation of §3.4 ③; **the mathematics is identical to the main text.**
> 口径：工程读者优先。**所有不等式、区间、反例数值原样保留。**

---

## B.1 Derivation of the induced norm (3.4-1)

Method: sign-combination decomposition plus **diamond-vertex maximisation**. The object being maximised is a convex piecewise-linear functional (a combination of absolute values). On the diamond `|θ| + λ|e| = 1` the maximum is attained at the vertices `(±1, 0)` and `(0, ±1/λ)`; interior breakpoints are excluded.

The induced-norm structure for `m_F ≥ 2` and the analysis of the `β_i` terms are **open content** (agenda 1); exploration record in the supplementary material (`范数正例探索`) §1.2 / §3.2.

## B.2 Degenerate branches

**Notation.** `α` = the lower bound on the `g` side; `β'` = the **untruncated** upper bound on the `f` side; `β = min{1, β'}`.

### `|a| ≥ 1`

Then `(1/|a| − 1) ≤ 0` and `I = ∅` — there is no contracting weighted norm within `λ ∈ (0,1)`. Consistent with the necessary condition `L_T^θ < 1`.

### `c = 0` (the sub-case `c = 0 ∧ b = 0` is folded into this item)

The `f`-side upper bound is `+∞` (the `I` upper bound takes 1), so `I = (|b|/(1 − |d|), 1)` — requiring `|a| < 1` and `|b| + |d| < 1`.

The balance equation degenerates to a linear one: `λ* = |b|/(|a| − |d|)`, which exists when `|a| > |d|`; otherwise there is no positive root and the optimum is only an infimum. Disposal aligns with the general three cases:

- `λ* ∈ I` is optimal. (At `c = 0`, `f = |a|` is constant; the optimal set is the interval `[λ*, 1) ∩ I`.)
- `λ* ≥ 1` with `α < 1` is disposed by case (ii): `I` non-empty, infimum `g(1) = |b| + |d| < 1` approached as `λ → 1⁻`.
  - Counter-example: `a = 0.5, b = 0.3, c = 0, d = 0.2` → `λ* = 1`, `I = (0.375, 1)`; at `λ = 0.9`, `κ = 0.533 < 1` — contraction exists.
- Sub-case `c = 0 ∧ b = 0`: `λ* = 0`, `κ ≡ max{|a|, |d|} < 1`; `I = (0, 1)` — the whole interval contracts and the whole interval is optimal.
  - Counter-example: `a = 0.5, b = 0, c = 0, d = 0.3` → `κ ≡ 0.5`.

### `a = 0`

`(1/|a| − 1)` is undefined (division by zero). With `T(θ, e) = be`, `L_T^θ = 0 < 1` holds automatically, and `κ(λ) = |b|/λ + |cb + d|` (`λ > 0`). The interval degenerates to `I = (|b|/(1 − |cb + d|), 1)`; non-emptiness needs `α < 1` ⟺ `|b| + |cb + d| < 1` (for `b ≠ 0`; at `b = 0`, `α = 0` always holds and the only premise is `|cb + d| < 1`), which implies `|cb + d| < 1` — the same as necessary condition (a) (see B.4).

The balance equation degenerates to `−|cb + d|λ − |b| = 0`, which has no positive root. **The optimal λ has no balance point** and is attained at the `λ → 1⁻` boundary (infimum `|b| + |cb + d|`).

### `b = 0` (with `c ≠ 0`; the case `c = 0 ∧ b = 0` goes to the `c = 0` branch)

The balance equation degenerates to a linear one; a positive root `λ = (|cb + d| − |a|)/(|a||c|)` exists **only when** `|cb + d| > |a|`.

When `|cb + d| ≤ |a| < 1` there is no positive root, and `κ(λ) = max{|a|(1 + λ|c|), |cb + d|}` increases monotonically (weakly) in `λ`. **No "optimal λ" exists**; only the infimum `|a|`, approached as `λ → 0⁺`. (Contraction still holds: for `λ` small enough, `κ → |a| < 1`.)

Sub-case `b = 0` with `|cb + d| > |a|`: a positive root `λ₀` exists, and `κ ≡ |cb + d|` on `λ ∈ (0, λ₀]`. The optimal set is an interval: when `λ₀ ≥` the upper bound (`min{1, β}`), the whole `I` is optimal; otherwise the optimal set is `(0, λ₀] ∩ I`, with `κ` increasing to the right of `λ₀`.

## B.3 Optimal-λ boundary rules (general)

The balance equation has a unique positive root `λ*`. (For `b ≠ 0` the two roots have product `−|b|/(|a||c|) < 0`; for `b = 0` see B.2.)

**(i) `λ* ∈ I`** — the optimal λ is `λ*`.

**(ii) `λ* ≥ 1`** ⟺ `|a|(1 + |c|) ≤ |b| + |cb + d|` (at `λ* = 1`, `f(1) = g(1)`; for `λ* > 1`, `f(1) < g(1)`; the infimum in both cases is `g(1) = |b| + |cb + d| < 1` — the crossing is unique: `g` decreases while `f` increases, so `λ ∈ (α, 1)` all lies to the left, hence `κ = g`), **and** `α < 1` (⟺ `|b| + |cb + d| < 1`).

Then **no optimal λ exists**; only the infimum `g(1)`, approached as `λ → 1⁻`.

This implicitly uses the untruncated `β' > λ* ≥ 1`: case (ii) implies `|a|(1 + |c|) < 1` ⟹ `β' > 1`; `f(λ*) = g(λ*) < 1 = f(β')` and `f` increases ⟹ `λ* < β'`; the `I` upper bound takes the truncation `min{1, β'} = 1`.

**(iii) all remaining `λ* ∉ I`** (disposal scope = `λ*` does not exist, or `λ* ∉ I`).

- When `λ* ≥ 1` and `α ≥ 1`, `I = (α, 1)` is empty.
- When there is no positive root (`|a| ≤ |d|`): if `α < 1` then `I` is non-empty and the optimum is only the infimum `g(1)`; if `α ≥ 1` then `I` is empty.
- When `|cb + d| ≥ 1`, `I = ∅`. (At `= 1` the `g`-side lower-bound denominator is zero and undefined; for `> 1`, `|b|/λ + |cb + d| > 1` always, so contraction is impossible.)

Provable, given the premise `|cb + d| < 1` that makes `α` defined (otherwise the degenerate branch has already listed `I = ∅`): **`λ* ≤ α` ⟺ `λ* ≥ β'`** — an algebraic equivalence; **for `β' ≤ 1`** the in-scope `β = min{1, β'} = β'`.

Hence `β' ≤ λ* ≤ α`, and the `I` upper bound falls below its lower bound, i.e. `I` is empty.

*Branch argument.* When `λ* ∉ I`, both branches give `β' ≤ λ* ≤ α`. (Branch 2 relies on the equivalence chain: `λ* > α` ⟺ `g(λ*) < 1` ⟺ `f(λ*) < 1` ⟺ `λ* < β'`; hence `λ* ≥ β'` implies `λ* ≤ α`.)

*Sub-case `β' > 1`.* The equivalence holds unconditionally: `λ* ≤ α` ⟹ `λ* ≥ β' > 1` and `α ≥ λ* > 1` (`α > 1`; the emptiness of `I` is covered by the closing "`α ≥ 1` case" of B.3); `λ* ≥ β' > 1` directly gives `λ* ∉ I` (`λ* > 1` = the `I` upper bound); `λ* ≥ 1` with `α < 1` belongs to case (ii), so anything falling into case (iii) must have `α ≥ 1`.

**The `α ≥ 1` case.** `I = (α, min{1, β'})` — the lower bound exceeds the upper bound, i.e. empty. Counter-example `a = 0.9, b = 0.6, c = 0.1, d = 0.4` falls here: `λ* = α = β' = 10/9 ≈ 1.11` (`β'` untruncated; the `I` upper bound takes `min{1, β'}`).

## B.4 Necessary-condition extension and boundary statements

**The necessary-condition extension.** `L_T^θ < 1` is **necessary but not sufficient**.

Counter-example: `a = 0.9, b = 0.6, c = 0.1, d = 0.4`, `Θ = [−6, 6]`, `E = [−1, 1]`. Self-map holds at the edge — the range of `T` is exactly `[−6, 6]` (`|0.9θ + 0.6e| ≤ 5.4 + 0.6 = 6.0`), the range of `F` is `[−1, 1]`. So `|a| < 1` and self-map invariance both hold, yet `κ > 1.06` for every `λ ∈ (0, 1)`.

**Additional necessary conditions.** Notation: linear `T(θ, w) = aθ + Σ_{i=1}^{m_T} b_i w_i`, where `b_i` is the gain of `T` on the i-th entry of the error window (`i = 1` is the newest); at `m_F = 1`, `b₁ = b`. (Domain restriction as in the §3.4 characterisation-domain statement.)

- **(a)** The unweighted total gain in the `w` direction, `|b| + |cb + d| < 1` — the hard upper bound on `λ`'s compressive power. (`m_F = 1` notation; the `m_F ≥ 2` generalisation is open.)
- **(b)** Coupling compatibility: for `c ≠ 0`, the θ-side `λ` upper bound and the e-side `λ` lower bound must intersect. This condition is **directly implied by the necessary-and-sufficient criterion** (`I ∩ (0,1) ≠ ∅`); it has **no independent discriminating power** and is listed for the completeness of the necessary-condition list. (Completeness = a statement of coverage over each premise dimension of the contraction criterion — **not a discriminating-power commitment**.)
- **(c)** For `m_F ≥ 2`, ageing of the newest term produces the lower bound `2√|b₁|`; this requires `|b₁| < 1/4`.

  **Scope restriction**: this necessary condition holds **only** for "existence of a λ-weighted contracting norm". It does **not** constitute a necessary condition for convergence of the coupled sequence. Counter-example: with `F ≡ 0` the error goes to zero in one step and `θ` contracts under `|a| < 1`; the coupled sequence converges **without** `|b₁| < 1/4`.

  Definition of the `β₁` term = `|b₁|/λ + |cb₁ + d₁| + λ`. (Induced-norm components of the `w₁` path: the `θ'` component `|b₁|/λ`; the new-error component `|cb₁ + d₁|` (`F` expands as `cθ + Σ dᵢwᵢ`, `d₁` = newest-term coefficient); the shift ageing term `λ`. Attained at the test point `(θ, w₁, w₂) = (0, ±1/λ, 0)`; recomputable.)

  The `2√|b₁|` bound comes from its `|b₁|/λ + λ` part via **AM-GM ≥ 2√|b₁|** (equality at `λ = √|b₁|`).

  **Attribution argument**: `κ ≥ β₁ ≥ |b₁|/λ + λ ≥ 2√|b₁|` (AM-GM; equality at `λ = √|b₁|`). Note: `|b₁||c| + |d₁|` is an **upper bound on** `|cb₁ + d₁|`, not the component itself; `β₁` is defined componentwise. Contraction requires this `< 1`.

**Internal consistency of the norm construction has been checked**: the shift satisfies the exact identity

    ‖shift(w, e')‖_λ = λ‖w‖_λ + λ|e'| − λ^{m_F+1}|w_{m_F}|

which is an exact λ-contraction — a threefold action of ageing discount, injection discount, and out-of-window decay.

The general case and the optimal-λ algorithm for `m_F ≥ 2` remain open. For nonlinear systems the feasible path is **local linearisation in a neighbourhood of the fixed point** (both under research agenda 1).

### Boundary statements

**The argument does not apply under the current setting (with trigger gating).** Four reasons — (b) splitting into two sub-items (b1)(b2):

- **(a) Finite truncation.** Once the error is in-band, triggering stops and the iteration sequence terminates in finitely many terms; the limit is undefined.
- **(b1) Insufficient state space.** The trigger decision depends on cooldown / count state variables that are **not in `Ω`**. A state extension (adding cooldown / count counters) would Markovise it — an extension outside the current setting.
- **(b2) Contraction still requires verification after the state extension** — and **(c) makes contraction fail in principle**: trigger semantics is a hard-threshold switch; an iterative map with gating is **discontinuous at the threshold** and does not satisfy the Lipschitz premise of a contraction mapping. **The state extension cannot repair this obstruction.**
- **(d) Out-of-range breaks closure** (an assumption-dependency item, not gating-related): `F` codomain `= E` is the premise for the self-map property of Φ. Out-of-range ((iii-b) model-assumption violation) makes Φ **not** a self-map, and the argument's premise fails.

Therefore the fixed-point argument cannot be applied directly under the current setting. **Which assumptions could be relaxed to recover it is listed as research agenda 1.**

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 方法：符号组合分解+菱形顶点最大化——被最大化对象为凸分段线性泛函（绝对值组合），在菱形 \|θ\|+λ\|e\|=1 上最大值在顶点 (±1,0)、(0,±1/λ) 达到——内部折点排除 | Method: sign-combination decomposition plus **diamond-vertex maximisation**. The object being maximised is a convex piecewise-linear functional (a combination of absolute values). On the diamond `\|θ\| + λ\|e\| = 1` the maximum is attained at the vertices `(±1, 0)` and `(0, ±1/λ)`; interior breakpoints are excluded. | 方法：符号组合分解加**菱形顶点最大化**。被最大化的对象是一个凸分段线性泛函（绝对值的组合）。在菱形 \|θ\|+λ\|e\|=1 上，最大值在顶点 (±1,0) 与 (0,±1/λ) 处取得；内部折点被排除。 | 一致 |
| **\|a\| ≥ 1**：(1/\|a\|−1)≤0，I=∅——λ∈(0,1) 内无收缩加权范数，与 L_T^θ<1 必要条件一致。 | **`\|a\| ≥ 1`** — Then `(1/\|a\| − 1) ≤ 0` and `I = ∅` — there is no contracting weighted norm within `λ ∈ (0,1)`. Consistent with the necessary condition `L_T^θ < 1`. | **`\|a\| ≥ 1`**——此时 (1/\|a\|−1) ≤ 0，I = ∅——在 λ∈(0,1) 内不存在收缩的加权范数。与必要条件 L_T^θ<1 一致。 | 一致 |
| 平衡方程唯一正根 λ*（b ≠ 0 时两根积=−\|b\|/(\|a\|\|c\|)<0；b=0 见 B.2） | The balance equation has a unique positive root `λ*`. (For `b ≠ 0` the two roots have product `−\|b\|/(\|a\|\|c\|) < 0`; for `b = 0` see B.2.) | 平衡方程有唯一的正根 λ*。（当 b≠0 时两根之积为 −\|b\|/(\|a\|\|c\|)<0；b=0 见 B.2。） | 一致 |
| 可证（前提 \|cb+d\|<1 使 α 有定义，否则退化分支已列 I=∅）：λ*≤α ⟺ λ*≥β'（代数等价——**β'≤1 时**辖域内 β=min{1,β'}=β'）——故 β' ≤ λ* ≤ α，I 上界 ≤ 下界即 I 空 | Provable, given the premise `\|cb + d\| < 1` that makes `α` defined (otherwise the degenerate branch has already listed `I = ∅`): **`λ* ≤ α` ⟺ `λ* ≥ β'`** — an algebraic equivalence; **for `β' ≤ 1`** the in-scope `β = min{1, β'} = β'`. Hence `β' ≤ λ* ≤ α`, and the `I` upper bound falls below its lower bound, i.e. `I` is empty. | 可证，前提是 \|cb+d\|<1 使 α 有定义（否则退化分支已列出 I=∅）：**λ*≤α ⟺ λ*≥β'**——一个代数等价；**当 β'≤1 时**，辖域内 β=min{1,β'}=β'。因此 β'≤λ*≤α，I 的上界低于其下界，即 I 为空。 | 一致 |
| 反例 a=0.9、b=0.6、c=0.1、d=0.4 属此——λ*=α=β'=10/9 ≈ 1.11（β' 未裁剪；I 上界取 min{1,β'}） | Counter-example `a = 0.9, b = 0.6, c = 0.1, d = 0.4` falls here: `λ* = α = β' = 10/9 ≈ 1.11` (`β'` untruncated; the `I` upper bound takes `min{1, β'}`). | 反例 a=0.9、b=0.6、c=0.1、d=0.4 落在此处：λ*=α=β'=10/9≈1.11（β' 未裁剪；I 的上界取 min{1,β'}）。 | 一致 |
| 反例（a = 0.9, b = 0.6, c = 0.1, d = 0.4，Θ = [−6,6]、E = [−1,1]：自映射贴边成立——T 值域恰为 [−6,6]（\|0.9θ+0.6e\| ≤ 5.4+0.6 = 6.0），F 值域 [−1,1]）满足 \|a\| < 1 与自映射不变性，但一切 λ ∈ (0,1) 下 κ > 1.06 | Counter-example: `a = 0.9, b = 0.6, c = 0.1, d = 0.4`, `Θ = [−6, 6]`, `E = [−1, 1]`. Self-map holds at the edge — the range of `T` is exactly `[−6, 6]` (`\|0.9θ + 0.6e\| ≤ 5.4 + 0.6 = 6.0`), the range of `F` is `[−1, 1]`. So `\|a\| < 1` and self-map invariance both hold, yet `κ > 1.06` for every `λ ∈ (0, 1)`. | 反例：a=0.9、b=0.6、c=0.1、d=0.4，Θ=[−6,6]、E=[−1,1]。自映射在边界上成立——T 的值域恰为 [−6,6]（\|0.9θ+0.6e\|≤5.4+0.6=6.0），F 的值域为 [−1,1]。因此 \|a\|<1 与自映射不变性都成立，然而对每一个 λ∈(0,1) 都有 κ>1.06。 | 一致 |
| **作用域限定**：该必要条件仅对"λ-加权收缩范数存在性"成立，不构成耦合序列收敛的必要条件——反例：F ≡ 0 时误差一步归零、θ 按 \|a\| < 1 收缩，耦合收敛无需 \|b₁\| < 1/4 | **Scope restriction**: this necessary condition holds **only** for "existence of a λ-weighted contracting norm". It does **not** constitute a necessary condition for convergence of the coupled sequence. Counter-example: with `F ≡ 0` the error goes to zero in one step and `θ` contracts under `\|a\| < 1`; the coupled sequence converges **without** `\|b₁\| < 1/4`. | **作用域限定**：该必要条件**只**对「λ-加权收缩范数的存在性」成立。它**不**构成耦合序列收敛的必要条件。反例：当 F≡0 时误差一步归零，θ 按 \|a\|<1 收缩；耦合序列**无需** \|b₁\|<1/4 也收敛。 | 一致 |
| 范数构造内部一致性已核验：shift 满足精确恒等式 ‖shift(w,e')‖_λ = λ‖w‖_λ + λ\|e'\| − λ^{m_F+1}\|w_{m_F}\|，为精确 λ-收缩（老化折扣/注入折扣/出窗衰减三重作用） | **Internal consistency of the norm construction has been checked**: the shift satisfies the exact identity … which is an exact λ-contraction — a threefold action of ageing discount, injection discount, and out-of-window decay. | **范数构造的内部一致性已核验**：shift 满足精确恒等式……这是一个精确的 λ-收缩——老化折扣、注入折扣、出窗衰减三重作用。 | 一致 |
| (b2) 扩状态后收缩性仍需验证——且 (c) 使收缩性原则上失效：触发语义为硬阈值开关，含门控的迭代映射在阈值处不连续，不满足收缩映射的 Lipschitz 前提，扩状态无法修复该障碍 | **(b2) Contraction still requires verification after the state extension** — and **(c) makes contraction fail in principle**: trigger semantics is a hard-threshold switch; an iterative map with gating is **discontinuous at the threshold** and does not satisfy the Lipschitz premise of a contraction mapping. **The state extension cannot repair this obstruction.** | **(b2) 扩状态之后收缩性仍需验证**——而 **(c) 使收缩性原则上失效**：触发语义是一个硬阈值开关；带门控的迭代映射**在阈值处不连续**，不满足收缩映射的 Lipschitz 前提。**扩状态无法修复这一障碍。** | 一致 |

## 四处说明

1. **所有代数关系核过，包括我手工复算的**：
   - `0.9 × 6 = 5.4`，`5.4 + 0.6 = 6.0` ✓（反例的贴边自映射）
   - `10/9 ≈ 1.11` ✓
   - `a=0.5, b=0.3, c=0, d=0.2`：`λ* = |b|/(|a|−|d|) = 0.3/0.3 = 1` ✓；`I = (0.3/0.8, 1) = (0.375, 1)` ✓；`κ(0.9) = max{0.5, 0.333+0.2} = 0.533` ✓
   - `a=0.5,b=0,c=0,d=0.3`：`κ ≡ max{0.5, 0.3} = 0.5` ✓
   - 反例 `a=0.9,b=0.6,c=0.1,d=0.4` 在 `λ=1` 时 `κ = max{0.99, 1.06} = 1.06`；`λ<1` 时 `0.6/λ > 0.6`，故 `κ > 1.06` ✓

2. **「未裁剪」译成 untruncated，不是 raw**。这里的 `β'` 是 `min{1, β'}` 里的那个未施加截断的原值——`raw` 在英文数学语境里会被读成"原始数据"，`untruncated` 才准确。

3. **B.3 (iii) 那段证明链是全篇最难读的一句**：`λ*≤α ⟺ λ*≥β'`，然后 `β' ≤ λ* ≤ α`，所以 `I` 的上界不超过下界。中文原文用括号塞了三层分支，英文拆成"引理 + 分支论证 + 子情形"三段。**逻辑一步没变，但读者能跟上了。** 这是本附录唯一做结构性重排的地方。

4. **一处我没有补的**：B.2 的 `α`、`β'`、`β` 三个符号**在 §3.0 的记号表和 §3.4 正文里都没有定义**，只在附录 B.2 的括号里出现（「符号约定：α=g 侧下界、β'=f 侧上界未裁剪、β=min{1,β'}」）。我保留了原文这种就地定义，没有提到前面去。**连同 `w`、`Φ`、`Ω`，这是第四处记号只在局部定义的情况**——英文读者如果从 §3.4 跳进来会找不到 `α` 和 `β'`。建议中文版在 §3.4 或 §3.0 补一句。
