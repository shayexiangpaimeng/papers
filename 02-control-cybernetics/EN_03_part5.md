# 3 Formal Framework — Part 5 (§3.3.2, block 2: limit convergence, the theoretical layer)

> 口径：工程读者优先。符号与编号保留。
> §3.3.2 分三块：part4＝工程收敛 + 参数 + 判别力｜**本文件＝极限收敛**｜part6＝判定程序。

---

## 3.3.2 (continued) — Limit convergence (the theoretical layer)

**Register A only.** The domain of validity of the convergence argument is restricted to `m_T ≤ m_F`. The definition itself does not involve the window relation (§3.2).

### Iteration-index convention (within this branch)

This branch has no trigger gating, so the iteration index **coincides with the observation-time index**: `n ≡ t`, one application of `T` per observation step. (The `n` convention is read per branch context.)

### The definition

The definition applies to the idealised case: **pure continuous iteration with no trigger gating**, `T : Θ × E^{m_T} → Θ` applied at every observation step.

Under that idealisation, the coupled sequence `(θ_n, e_n)` **converges** — meaning `θ_n` is a Cauchy sequence in `Θ` and `e_n` converges in `E`.

- **Precondition**: completeness of `Θ` has been verified.
- **Evolution-order statement**: `e_{n+1} = F(T(θ_n, e_n, …, e_{n−m_T+1}), e_n, …, e_{n−m_F+1})` — *correct first, then evolve*.

### Idealisation assumption

No exogenous adjustment is assumed; it is idealised away together with trigger gating.

If an exception occurs, the iteration sequence **resets**. The convergence statement for the pre-reset sequence fails with the reset — aligned with the withdrawal semantics of step 5. After the reset, the convergence object is the new sequence.

"No exogenous-adjustment window" enters the condition list **alongside contraction and completeness** — it is a condition, not a technical footnote.

### Initial error window

A pre-run scheme supplies the window the recursion needs to start.

- The system **pre-runs `m_F` observation steps with no application of `T`**, holding the deployment-time initial control law `θ₀` (set by the deployer) and collecting errors. This constitutes the initial window; the iteration start index shifts accordingly.
- If an exogenous adjustment occurs **during** the pre-run, reset `θ₀` to the post-adjustment value and restart the pre-run collection from the beginning.
- The pre-run window enters the Φ state space `Ω` at `m_F` dimensions. `m_T ≤ m_F` guarantees the first `m_T` terms that `T` needs are available.
- **If a pre-run is not feasible, fill everything explicitly.** Zero-filling requires `0 ∈ E`; otherwise use an in-band value. By **Banach fixed-point uniqueness**, the filled values do not affect the limit conclusion — declare this at deployment.

### Layer statement

The **domain of validity** of the limit-convergence argument — ungated iteration with `m_T ≤ m_F` — and the **applicability domain** of the criterion (the decision procedure: systems carrying trigger semantics) are **separate layers**. They are not nested, and neither one implies the other.

Consequence, stated plainly: for ungated systems (e.g. meta-learning adaptive control, §2.2), limit convergence is **statable in theory and undecidable in engineering**.

### A trap worth flagging

`lim_{n→∞} d_n = 0` — adjacent distances tending to zero — is a **necessary but not sufficient** observable proxy for convergence.

Counter-example: `θ_n = ln n`. Then `d_n → 0` while `θ_n` diverges. Anyone using `d_n → 0` as the convergence signal will report convergence for a divergent sequence.

### What this branch is, and is not

Limit convergence is a **purely theoretical property**. Real systems carry trigger gating — finite termination by trigger is the normal case — and in that branch limit convergence is **undefined**; convergence semantics there are carried entirely by engineering convergence.

**Register B does not define limit convergence** (`a_n` is discrete).

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| **迭代索引约定（分支内）**：该分支无触发门控，迭代索引与观测时间索引重合（n ≡ t，每观测步施加一次 T）（n 约定按分支语境取用）。 | **Iteration-index convention (within this branch).** This branch has no trigger gating, so the iteration index **coincides with the observation-time index**: `n ≡ t`, one application of `T` per observation step. (The `n` convention is read per branch context.) | **迭代索引约定（分支内）。**该分支无触发门控，因此迭代索引**与观测时间索引重合**：n ≡ t，每个观测步施加一次 T。（n 的约定按分支语境读取。） | 一致 |
| 耦合序列 (θ_n, e_n) 收敛（θ_n 在 Θ 中为 Cauchy 列，e_n 在 E 中收敛；前提：Θ 完备性已验证；演化时序声明：……（先修正后演化）） | the coupled sequence `(θ_n, e_n)` **converges** — meaning `θ_n` is a Cauchy sequence in `Θ` and `e_n` converges in `E`. — **Precondition**: completeness of `Θ` has been verified. — **Evolution-order statement**: … *correct first, then evolve*. | 耦合序列 (θ_n, e_n) **收敛**——即 θ_n 是 Θ 中的 Cauchy 列，e_n 在 E 中收敛。——**前提**：Θ 的完备性已验证。——**演化时序声明**：……*先修正后演化*。 | 一致（括号拆成平行条目） |
| **理想化假设**：假定无外生调整（与触发门控一同被理想化掉）；若例外发生则重置迭代序列，重置前序列的收敛声明随重置失效（与步骤 5 撤销语义对齐），重置后收敛对象为新序列；"无外生调整窗口"与收缩性、完备性并列纳入条件清单。 | **Idealisation assumption.** No exogenous adjustment is assumed; it is idealised away together with trigger gating. If an exception occurs, the iteration sequence **resets**. The convergence statement for the pre-reset sequence fails with the reset — aligned with the withdrawal semantics of step 5. After the reset, the convergence object is the new sequence. "No exogenous-adjustment window" enters the condition list **alongside contraction and completeness** — it is a condition, not a technical footnote. | **理想化假设。**假定无外生调整；它与触发门控一同被理想化掉。若发生例外，迭代序列**重置**。重置前序列的收敛声明随重置而失效——与步骤 5 的撤销语义对齐。重置后，收敛对象是新序列。「无外生调整窗口」**与收缩性、完备性并列**进入条件清单——它是条件，不是技术注脚。 | 一致（末句为加，见说明 2） |
| 预运行窗口进入 Φ 状态空间 Ω 时按 m_F 维容纳（m_T ≤ m_F 保证 T 所需前 m_T 项可得）；若预运行不可行，则全部显式填充（零填充需 0 ∈ E，否则用带内值），Banach 不动点唯一性使填充值不影响极限结论——声明于部署。 | The pre-run window enters the Φ state space `Ω` at `m_F` dimensions. `m_T ≤ m_F` guarantees the first `m_T` terms that `T` needs are available. **If a pre-run is not feasible, fill everything explicitly.** Zero-filling requires `0 ∈ E`; otherwise use an in-band value. By **Banach fixed-point uniqueness**, the filled values do not affect the limit conclusion — declare this at deployment. | 预运行窗口以 m_F 维进入 Φ 状态空间 Ω。m_T ≤ m_F 保证 T 所需的前 m_T 项可得。**若预运行不可行，则全部显式填充。**零填充需要 0 ∈ E；否则使用带内值。由 **Banach 不动点的唯一性**，填充值不影响极限结论——在部署时声明。 | 一致 |
| **分层声明**：极限收敛论证的成立域（无门控迭代且 m_T ≤ m_F）与判据（判定程序）的适用域（有触发语义系统）分层——极限收敛对无门控系统（如元学习自适应控制，2.2）理论可陈述、工程不可判定。 | **Layer statement.** The **domain of validity** of the limit-convergence argument … and the **applicability domain** of the criterion … are **separate layers**. They are not nested, and neither one implies the other. Consequence, stated plainly: for ungated systems …, limit convergence is **statable in theory and undecidable in engineering**. | **分层声明。**极限收敛论证的**成立域**……与判据的**适用域**……是**不同的层**。它们不嵌套，也不能互相推出。后果明说：对无门控系统……极限收敛**理论上可陈述，工程上不可判定**。 | 一致（「不嵌套、不能互推」为加，见说明 1） |
| 注意：lim_{n→∞} d_n = 0（相邻距离趋零）是必要而非充分的可观测代理（反例：θ_n = ln n，d_n → 0 但 θ_n 发散）。 | `lim_{n→∞} d_n = 0` … is a **necessary but not sufficient** observable proxy for convergence. Counter-example: `θ_n = ln n`. Then `d_n → 0` while `θ_n` diverges. Anyone using `d_n → 0` as the convergence signal will report convergence for a divergent sequence. | lim_{n→∞} d_n = 0……是收敛的**必要但不充分**的可观测代理。反例：θ_n = ln n。此时 d_n → 0，而 θ_n 发散。任何把 d_n → 0 当作收敛信号的人，都会对一个发散序列报告收敛。 | 一致（末句为加，见说明 2） |
| 极限收敛为纯理论性质：现实系统存在触发门控（触发有限终止是正常情形），该分支下极限收敛无定义，收敛语义由工程收敛承载。口径 B 不定义极限收敛（a_n 离散）。 | Limit convergence is a **purely theoretical property**. Real systems carry trigger gating — finite termination by trigger is the normal case — and in that branch limit convergence is **undefined**; convergence semantics there are carried entirely by engineering convergence. **Register B does not define limit convergence** (`a_n` is discrete). | 极限收敛是**纯理论性质**。现实系统带有触发门控——由触发有限终止是正常情形——在该分支下极限收敛**无定义**；那里的收敛语义完全由工程收敛承载。**口径 B 不定义极限收敛**（a_n 是离散的）。 | 一致（「完全」为语气，未增内容） |

## 三处说明

1. **「分层」译成 "separate layers. They are not nested, and neither one implies the other."** 原文只有「分层」两个字。英文补了「不嵌套、不能互推」——因为 layered 在英文里没有固定含义，读者会问「那到底哪个在上面」。**这两句是我的解释，不是原文的意思延伸。若你的原意是「一个包含另一个」，这两句必须改。**

2. **两处加了面向读者的推论，都标在表里**：
   - `— it is a condition, not a technical footnote.`（呼应原文「并列纳入条件清单」，把「并列」的分量说出来）；
   - `Anyone using d_n → 0 as the convergence signal will report convergence for a divergent sequence.`（把反例的后果说白）。
   两处都可删，正文不依赖它们成立。

3. **又一处源文记号缺口，原样保留**：`Φ` 与 `Ω` 在 §3.0 的记号表里都**没有定义**（`Φ` 直到本节才出现，`Ω` 只在这里出现一次）。英文按原样写作 `the Φ state space Ω`，没有替它们补定义。连同 §3.2 的 `w`，这是第三处记号缺口——**建议你在中文版一并补上**，否则英文读者会在 §3.4 的 Φ 构造那里彻底断线。
