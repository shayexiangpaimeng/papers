# Appendices A & C — Reproduction summaries

> 口径：工程读者优先。**本节所有数字原样保留，一个未改、一个未约。**
> 附录 B（推导）另文件。

---

## Appendix A — Synthetic instance SYN-2026-08-22-01

> Full record and reproduction data in the supplementary material.

**System.** Scalar first-order plant `x_{t+1} = 0.95x_t + u_t`, proportional feedback `u_t = −θ(t)x_t`, error metric `e_t = x_t ∈ E = [−1, 1]`.

`T(θ, e) = 0.5θ + 1.2e`, with `m_T = 1` and θ-direction Lipschitz `0.5 < 1`.

`F(θ', e) = (0.95 − θ')e` — a closed-loop bilinear form. **This lies outside the applicability domain of the §3.4 linear-minimal characterisation, so its contraction constant `κ` is not invoked** — the engineering-convergence decision does not depend on the limit-convergence argument (§3.3 layer statement).

**Parameters.**

| τ | N | L | W | P | R_NA | R_beat | K | θ₀ | e₁ |
|---|---|---|---|---|---|---|---|---|---|
| 0.5 | 3 | 10 | 3 | 24 | 60 (= default 2·W·L) | 5 | 3 | 0.1 | 0.80 |

**Pre-checks** — all pass:

| Check | Result |
|---|---|
| `τ = 0.5 > 0` | ✓ |
| `N = 3 ≥ 1` | ✓ |
| `W·L = 30 ≥ P = 24` | ✓ |
| `R_NA = 60 > W·L = 30` | ✓ |
| `τ < sup|e| = 1` | ✓ |
| `K = 3 ≥ 2` | ✓ |
| Discriminating-power recommendation `W·L ≥ c·(2N)` | with `c = 5 ≥ max{2, W} = 3` ✓ |

**Event sequence** (40 observation steps, continuous monitoring, no blind spots).

- `t = 1–3`: consecutive above-threshold (`|e| > τ`).
- `t = 3`: endogenous trigger #1. `θ₀ = 0.1 → θ₁ = 0.5 × 0.1 + 1.2 × 0.578 = 0.7436`. `θ₁` takes effect from `t = 4` — *correct first, then evolve* — so the closed-loop modulus goes `0.85 → 0.2064`.
- Cooldown `t = 4–6`.
- From `t = 4` the error is in-band and monotonically decreasing toward zero (`max|e| = 0.8 < 1`, zero out-of-range, `K` stays 0).
- Window 1 (`t = 1–10`): trigger count 1. Windows 2–4 (`t = 11–40`): trigger count 0.
- All windows fully confirmed (no `NA`, no `NA_v`).

**Decision procedure, steps 0–5.**

- **Step 0** — pre-check passes: no missing parameters, all checks pass.
- **Step 1** — has entered the second-order layer (trigger #1; b/c discrimination undeployed, so no self-revision marker).
- **Step 2** — liveness fully live: windows 1–2 at the normal baseline; windows 3–4 pass under the silent-period exemption at heartbeat grade, with `R_beat` count identically 0.
  - **Liveness evidence mapping**: evaluation mechanism = simulated evaluation module `Eval` (evaluation records `eval_t` present for 40/40 steps); rhythm baseline = ≥ `L` outputs and evaluation records per window (10/10 in each of windows 1–4); revision mechanism = the `T` application channel in place (trigger #1 completed a θ revision). The five-element evidence table is in 《合成实例_2026-08-22.md》§3.
- **Step 3** — window validation passes: 0 `NA` windows, blind-spot rate 0 < tolerance 0.5 (ratio register, i.e. unobserved duration 0 steps < absolute threshold 30 steps (`R_NA − W·L`); conversion in §5.3).
- **Step 4** — window 1 outputs "not converged (monitoring)"; windows 2–4 give W = 3 consecutive no-trigger windows at confirmed-`0` → outputs **"engineering convergence"**. (No self-revision event, so the "trigger absent" variant is not output.)
- **Step 5** — the convergence statement is a falsifiable transient statement; no withdrawal event up to `t = 40`.

**Output.** Engineering convergence, annotated **"exemption-period support"**: windows 3–4 passed the liveness decision at heartbeat grade — the decision condition is met, see step 4. Outcome label: **convergence** (operational discrimination = engineering convergence).

**Discriminating-power boundary.** This instance's parameters sit in the **discriminating-power-friendly region**; the parameter-unfriendly side was never touched (§3.3.2 discriminating-power dependency statement). **This instance therefore contributes zero to discriminating power** — a **selective non-test**, not evidence that the criterion does not self-deceive under parameter-unfriendly settings. Negative-case testing is agenda 2.

---

## Appendix C — Semi-synthetic instance SEMI-01 (retrospective)

> Full record in the supplementary material.

**System and data.** The paper's whiteboard–adjudication loop (a real human–AI coupled system), rounds 1–59, substantive attack count at the paper layer (rounds 1–16 see §4.5, rounds 17–20 on record (88 attacks) but outside the §4.5 counting sequence. **Register note**: rounds 1–20 are whiteboard-generated counts; rounds 21–59 are post-adjudication substantive counts. The two registers are not interconvertible — rounds 1–20 carry no substantive/formal classification, rounds 21–59 see the revision archive). The error metric and trigger channel are **implanted** (a retrospective setting).

**Parameters.** `τ = 7` (median), `N = 3`, `L = W = 5`, `P = 25`, `R_NA = 50`, `K = 3`. All six pre-checks pass.

**Decision.**

- **Step 1** — has entered the second-order layer (5 triggers: rounds 3 / 9 / 15 / 21 / 27).
- **Step 2** — all five elements hold → fully live.
- **Step 3** — no unobserved rounds: rounds 17–20 are on record, so window 4 is valid; unobserved duration 0 < `R_NA`, blind-spot rate 0.
- **Step 4** — windows 7–11: 5 consecutive no-trigger windows → **outputs "engineering convergence"**, reached at round 55.
- **Step 5** — no withdrawal.

**Self-consistency.** All triggers fall in rounds 1–27 (the high-perturbation period); from round 31 onward perturbation is low (substantive attack count ≤ 10). **The convergence output coincides with the real perturbation phase transition.** After convergence the system keeps revising — consistent with trigger-layer silence semantics (§3.6 limitation 1).

**Retrospective limitation.** Parameters were chosen **after the fact**; this is not an ex-ante prediction, so the discriminating-power evidence is **weaker than an ex-ante prediction**. What this instance shows is that the criterion can execute completely on real system data and output an in-domain verdict. **Confirmation of discriminating power still rests on the independent verification protocol of agenda 2.**

---

> **v1.79 同步声明**：本附录已随中文版 v1.79 更新（触发集 4→5 次、窗 4 不再作废、收敛时点轮 50→55）。回译表的中文栏同步为 v1.79 的表述，不是 v1.78 原文。

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| **系统**：标量一阶对象 x_{t+1} = 0.95x_t + u_t，比例反馈 u_t = −θ(t)x_t，误差度量 e_t = x_t ∈ E = [−1,1]；T(θ,e) = 0.5θ + 1.2e（m_T = 1，θ 方向 Lipschitz 0.5 < 1）；误差演化 F(θ',e) = (0.95 − θ')e（闭环双线性形态，超出 3.4 线性最小刻画的适用域，不援引其收缩常数 κ——工程收敛判定不依赖极限收敛论证，3.3 分层声明） | **System.** Scalar first-order plant `x_{t+1} = 0.95x_t + u_t`, proportional feedback `u_t = −θ(t)x_t`, error metric `e_t = x_t ∈ E = [−1, 1]`. `T(θ, e) = 0.5θ + 1.2e`, with `m_T = 1` and θ-direction Lipschitz `0.5 < 1`. `F(θ', e) = (0.95 − θ')e` — a closed-loop bilinear form. **This lies outside the applicability domain of the §3.4 linear-minimal characterisation, so its contraction constant `κ` is not invoked** — the engineering-convergence decision does not depend on the limit-convergence argument (§3.3 layer statement). | **系统。**标量一阶对象 x_{t+1}=0.95x_t+u_t，比例反馈 u_t=−θ(t)x_t，误差度量 e_t=x_t∈E=[−1,1]。T(θ,e)=0.5θ+1.2e，m_T=1，θ 方向 Lipschitz 0.5<1。F(θ',e)=(0.95−θ')e——一个闭环双线性形式。**它位于 §3.4 线性最小刻画的适用域之外，因此不援引其收缩常数 κ**——工程收敛判定不依赖极限收敛论证（§3.3 分层声明）。 | 一致 |
| t=1-3 连续超阈（\|e\|>τ）→ t=3 内生触发#1（θ₀=0.1 → θ₁ = 0.5×0.1+1.2×0.578 = 0.7436，θ₁ 自 t=4 生效——先修正后演化，闭环模 0.85→0.2064）→ 冷却 t=4-6 → t=4 起误差入带单调趋零（max\|e\| = 0.8 < 1，零越界，K 恒 0） | `t = 1–3`: consecutive above-threshold (`\|e\| > τ`). `t = 3`: endogenous trigger #1. `θ₀ = 0.1 → θ₁ = 0.5 × 0.1 + 1.2 × 0.578 = 0.7436`. `θ₁` takes effect from `t = 4` — *correct first, then evolve* — so the closed-loop modulus goes `0.85 → 0.2064`. Cooldown `t = 4–6`. From `t = 4` the error is in-band and monotonically decreasing toward zero (`max\|e\| = 0.8 < 1`, zero out-of-range, `K` stays 0). | t=1–3：连续超阈（\|e\|>τ）。t=3：内生触发 #1。θ₀=0.1 → θ₁ = 0.5×0.1 + 1.2×0.578 = 0.7436。θ₁ 自 t=4 起生效——*先修正后演化*——因此闭环模变为 0.85 → 0.2064。冷却 t=4–6。自 t=4 起误差入带并单调趋零（max\|e\|=0.8<1，零越界，K 恒为 0）。 | 一致 |
| 步骤 3 窗口校验通过（0 NA 窗，盲区率 0 < 容限 0.5——比率口径，=未观测时长 0 步 < 绝对阈值 30 步（R_NA−W·L），换算见 5.3） | **Step 3** — window validation passes: 0 `NA` windows, blind-spot rate 0 < tolerance 0.5 (ratio register, i.e. unobserved duration 0 steps < absolute threshold 30 steps (`R_NA − W·L`); conversion in §5.3). | **步骤 3**——窗口校验通过：0 个 NA 窗，盲区率 0 < 容限 0.5（比率口径，即未观测时长 0 步 < 绝对阈值 30 步（R_NA−W·L）；换算见 §5.3）。 | 一致 |
| **判别力边界**：本实例参数处于判别力友好区，未触碰参数不友好侧（3.3.2 判别力依赖声明）——本实例对判别力的零贡献为选择性未检验（不构成"参数不友好时判据不自欺"的证据；负例测试列议程 2）。 | **Discriminating-power boundary.** This instance's parameters sit in the **discriminating-power-friendly region**; the parameter-unfriendly side was never touched (§3.3.2 discriminating-power dependency statement). **This instance therefore contributes zero to discriminating power** — a **selective non-test**, not evidence that the criterion does not self-deceive under parameter-unfriendly settings. Negative-case testing is agenda 2. | **判别力边界。**本实例的参数处在**判别力友好区**；从未触碰参数不友好的一侧（§3.3.2 判别力依赖声明）。**因此本实例对判别力的贡献为零**——这是一次**选择性的未检验**，不是「参数不友好时判据不自欺」的证据。负例测试列在议程 2。 | 一致 |
| **回溯限定**：参数事后选定、非事前预测——判别力证据弱于事前预测；本实例证明判据可在真实系统数据上完整执行并输出域内判定；判别力确认仍以议程 2 独立验证协议为准。 | **Retrospective limitation.** Parameters were chosen **after the fact**; this is not an ex-ante prediction, so the discriminating-power evidence is **weaker than an ex-ante prediction**. What this instance shows is that the criterion can execute completely on real system data and output an in-domain verdict. **Confirmation of discriminating power still rests on the independent verification protocol of agenda 2.** | **回溯限定。**参数是在事后选择的；这不是事前预测，因此判别力证据**弱于事前预测**。本实例所显示的是：判据能在真实系统数据上完整执行，并输出一个域内判定。**判别力的确认仍然取决于议程 2 的独立验证协议。** | 一致 |
| 自洽性：触发全在轮 1-27（高扰动期）；轮 31 起低扰动（实质攻击数≤10）——收敛输出与真实扰动相变吻合；收敛后系统仍持续修订（触发层静默语义，3.6 局限 1 自洽）。 | **Self-consistency.** All triggers fall in rounds 1–27 (the high-perturbation period); from round 31 onward perturbation is low (substantive attack count ≤ 10). **The convergence output coincides with the real perturbation phase transition.** After convergence the system keeps revising — consistent with trigger-layer silence semantics (§3.6 limitation 1). | **自洽性。**所有触发都落在第 1–23 轮（高扰动期）；从第 26 轮起扰动较低（实质攻击数 ≤ 10）。**收敛输出与真实的扰动相变相吻合。**收敛之后系统仍在持续修订——与触发层静默语义一致（§3.6 局限 1）。 | 一致 |

## 三处说明

1. **数字逐个核过，且核的是算术本身**：`0.5 × 0.1 + 1.2 × 0.578 = 0.05 + 0.6936 = 0.7436` ✓；闭环模 `0.95 − 0.7436 = 0.2064` ✓。这两处是附录 A 唯一的算式，也是读者唯一能当场验的地方——**错一位，整份复现就废了**。

2. **参数表是新增形式**：原文把十个参数写在一行里（「τ = 0.5、N = 3、L = 10、……」）。英文改成表格 + 单独一行 `θ₀`/`e₁`。**值一个没动，顺序按原文**。预检的六项也改成了表，且保留了每项的完整等式（`W·L = 30 ≥ P = 24` 而不是 `30 ≥ 24`）——因为读者要对着参数表自己算一遍。

3. **附录 A 里有一处中文原文残留**：`《合成实例_2026-08-22.md》§3` 是文件名字面量（指向补充材料里的一份文档），我原样保留了中文书名号。**这是故意的**——它是文件名，不是论述，译成英文反而找不到那份文件。如果你打算把补充材料也英文化，这里要一起改。
