# 3 Formal Framework — Part 1 (§3.0 Notation, §3.1 Setup and Dual Register)

> 口径：工程读者优先。符号一律保留；术语按 `TRANSLATION_GLOSSARY.md`。
> 本文件只覆盖 §3.0–§3.1。§3.2 起另文件。

---

## 3.0 Notation and abbreviations (quick reference)

Every symbol used in this paper is defined here in one place. Full definitions appear again at first occurrence in the body.

**Error and observation**

- `e_t` — the observed error value
- `τ` — trigger threshold
- `N` — number of consecutive above-threshold steps
- `K` — out-of-range termination count threshold
- `NA` — not-observed annotation
- `NA_v` — out-of-range warning annotation (single occurrence)
- `NA_r` — blind-spot-rate-exceeded annotation
- `0` — confirmed-observation state (no NA; **not** "zero triggers")

**Windows and criterion**

- `L` — observation window length
- `W` — number of windows
- `P` — correction period
- `R_NA` — blind-spot retention cap
- `R_beat` — heartbeat exemption threshold
- `δ_f` — observation-quality warning frequency threshold

**System and operator**

- `T` — iteration operator
- `F` — error evolution
- `m_T` / `m_F` — error-window lengths of `T` and `F`
- `θ` — control-law parameter
- `Θ` — control-law space
- `E` — error range
- **Register A** — continuous-parameter type (norm metric)
- **Register B** — discrete-rule type (ordinal scale, 0/1/2 = max rule)

**Events and output**

- class **b** / **c** — self-revision / exogenous revision events
- annotation *variant* — a standalone output string that replaces the primary output
- annotation *field* — an attachment; not counted
- **8-state** — the output enumeration of the decision procedure

**Which side of the wire**

The NA family (`NA` / `NA_v` / `NA_r`) and the blind-spot-rate warning live on the **observation-configuration side**. The 8-state is an output on the **system side**. The two are never merged, and a paper that merges them has lost the ability to tell "we could not see" from "there was nothing to see".

**Symbols defined later in the text, collected here for reference.**

> [translator's note] Four symbols are used in the body but are missing from the Chinese original's §3.0 table. Three of them **do** have definitions where they first appear; this translation gathers them here so a reader arriving at §3.4 or Appendix B is not stranded. **No definition has been invented.** The fourth (`w`) genuinely has none — see the note at the end.

- `Φ` — the self-map on `Ω`, defined at (3.4-4):
  `Φ(θ, w) = ( T(θ, w_{(1):m_T}), shift(w, F(θ', w)) )`
- `Ω` — the state space, `Ω = Θ × E^{m_F}` (with the error history window), §3.4 ②.
- `α`、`β'`、`β` — Appendix B.2: `α` is the lower bound on the `g` side; `β'` is the **untruncated** upper bound on the `f` side; `β = min{1, β'}`.
- `w` — **not defined anywhere in the source text.** §3.2 refers to "the index convention for the error window `w`", but `w` appears in no definition before that point. It is evidently the error-history window later written `w ∈ E^{m_F}` in §3.4 — but that is an inference, not something the source states. **Left as-is rather than defined here**, because supplying a definition would be the translator deciding what the author meant.

---

## 3.1 Setup, dual register, and scale rule

Let `S` be the controlled system, with state `x ∈ X`. The controller `C` is characterised by control-law parameters `θ` (`θ ∈ Θ`; the time-indexed control law is written `θ(t)`, see §3.2), and emits the control quantity `u = C_θ(x)`. The error `e(x, u)` measures the deviation of the output from the target. **Single-scalar error assumption:** `e` takes scalar values in ℝ; extension to multi-objective or vector-error systems is discussed in §5.1.

The error range `E` is a closed bounded interval of ℝ. A closed subspace of ℝ is complete under the usual metric — this is a property, not an assumption. `E` contains 0 or an in-band filler value; see the initial error window in §3.4.

For Register A, `Θ` is a normed space, and **its completeness is a framework assumption** (automatic in finite dimensions; to be verified for any infinite-dimensional instantiation).

First-order control, for contrast: hold `θ` fixed and adjust `u` to reduce `e`.

### The two registers

`Θ` has to be split into two registers, because the objects being revised are of genuinely different kinds.

**Register A (continuous-parameter).** `θ` is a finite-dimensional real vector and `Θ` is a normed space (e.g. Euclidean). The distance between neighbours, `d_n = ‖θ_{n+1} − θ_n‖`, is defined by the norm (e.g. the Euclidean norm).

**Register B (discrete-rule).** `θ` is a non-numerical object — a rule, a protocol clause, an adjudication standard. `Θ` does not form a normed space, so revision magnitude `a_n` uses an ordinal scale instead (defined immediately below).

### Scale rule (Register B; defined here, used throughout the paper)

| Revision | Code |
|---|---|
| No revision | 0 |
| **Clause-level** — change to the content of the control law (adding a clause, amending a provision) | 1 |
| **Structural** — change to the structure of the control law or to the trigger mechanism (the trigger condition; switching an evaluation procedure between mandatory and optional) | 2 |
| **Mixed** — one revision carrying both clause and structural change | takes the highest level (**max rule**) |

Note the cost of the max rule: mixed and purely structural revisions get the same code (both 2), so the fact that a revision was *mixed* is lost from the magnitude sequence. When that information matters, the revision log supplies it. This is a deliberate trade of resolution for a single comparable number.

The scale is an observational convention the researcher constructs. It is **a heuristic observational encoding, not a metric** — the ordinal assignment does not carry the proportional assumption that a structural change is twice a clause change. Anyone who reads 2 as "twice 1" is reading something that is not there.

### The two registers do not transfer

The two registers are instantiated separately on the same system. They yield different magnitude sequences, and conclusions do not carry over from one to the other: **no correspondence between the two encodings is defined**. (Cross-register consistency is discussed in §3.6.)

### Register A: encoding the revision record

For Register A, a revision event is an event where `θ(t)` changes (event classification and the semantics of the `θ_n` sequence are given in §3.2). Its magnitude is measured as the step across the breakpoint of the `θ(t)` staircase:

    δ_j = ‖θ(σ_j⁺) − θ(σ_j⁻)‖

where `σ_j` is the breakpoint time (§3.2). Recording events without magnitude is also permitted.

Three quantities are easily confused here, so state what each one is for:

- `δ_j` — the magnitude of **one revision**, measured across a single breakpoint.
- `d_n = ‖θ_{n+1} − θ_n‖` — the distance between adjacent terms of the `θ_n` sequence, which measures the **net change across a trigger interval**. Different purpose, different object.
- `a_n` (Register B) — the ordinal revision magnitude. An encoding **independent** of both of the above.

---

## 回译对照（逐字原文，供核意思）

> 原文栏为逐字摘录，未改写。核的是限定强度与指代对象，不是措辞。

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 设被控系统 S，其状态 x ∈ X。控制器 C 由控制律参数 θ 刻画（θ ∈ Θ，时间索引下的控制律记为 θ(t)，见 3.2），输出控制量 u = C_θ(x)。 | Let `S` be the controlled system, with state `x ∈ X`. The controller `C` is characterised by control-law parameters `θ` (`θ ∈ Θ`; the time-indexed control law is written `θ(t)`, see §3.2), and emits the control quantity `u = C_θ(x)`. | 设 S 为被控系统，状态 x ∈ X。控制器 C 由控制律参数 θ 刻画（θ ∈ Θ；带时间索引的控制律写作 θ(t)，见 §3.2），并输出控制量 u = C_θ(x)。 | 一致 |
| 误差值域 E 为 ℝ 的闭有界区间（ℝ 的闭子空间按通常度量完备，此为性质而非假设；E 含 0 或含带内填充值，见 3.4 初始误差窗口） | The error range `E` is a closed bounded interval of ℝ. A closed subspace of ℝ is complete under the usual metric — this is a property, not an assumption. `E` contains 0 or an in-band filler value; see the initial error window in §3.4. | 误差值域 E 是 ℝ 的闭有界区间。ℝ 的闭子空间在通常度量下完备——这是性质，不是假设。E 含 0 或含带内填充值；见 §3.4 初始误差窗口。 | 一致（括号拆成独立句，限定未变） |
| 口径 A 的 Θ 为赋范空间，其完备性为框架假设（有限维自动满足；无限维实例化验证） | For Register A, `Θ` is a normed space, and **its completeness is a framework assumption** (automatic in finite dimensions; to be verified for any infinite-dimensional instantiation). | 对口径 A，Θ 是赋范空间，且**其完备性是框架假设**（有限维自动满足；任何无限维实例化都要验证）。 | 一致（「实例化验证」补成「要验证」，中文的省略式，未增内容） |
| 注意：max 规则使混合修订与纯结构修订同码（均记 2），"混合"信息在幅度序列中丢失——需要时以修订日志补足。 | Note the cost of the max rule: mixed and purely structural revisions get the same code (both 2), so the fact that a revision was *mixed* is lost from the magnitude sequence. When that information matters, the revision log supplies it. | 注意 max 规则的代价：混合修订与纯结构修订得到同一个码（都是 2），因此某次修订是**混合的**这一事实，从幅度序列中丢失了。当这个信息重要时，由修订日志提供。 | 一致 |
| 标度是研究者构造的观测约定（**启发式观测编码，不构成度量**——序数赋值不隐含"结构变更距离=条款变更两倍"的比例假设）。 | The scale is an observational convention the researcher constructs. It is **a heuristic observational encoding, not a metric** — the ordinal assignment does not carry the proportional assumption that a structural change is twice a clause change. Anyone who reads 2 as "twice 1" is reading something that is not there. | 该标度是研究者构造的观测约定。它是**一种启发式观测编码，不是度量**——序数赋值不携带「结构变更是条款变更的两倍」这一比例假设。谁把 2 读成「两倍于 1」，谁就在读不存在的东西。 | 一致（末句为加的解释句，非原文；见下） |
| 两口径对同一系统分别实例化，所得幅度序列不同，结论不可直接互推（两实例化间的编码对应关系未定义，跨口径一致性讨论见 3.6） | The two registers are instantiated separately on the same system. They yield different magnitude sequences, and conclusions do not carry over from one to the other: **no correspondence between the two encodings is defined**. (Cross-register consistency is discussed in §3.6.) | 两个口径在同一系统上分别实例化。它们给出不同的幅度序列，结论不能从一个直接推到另一个：**两种编码之间没有定义对应关系**。（跨口径一致性见 §3.6。） | 一致 |
| δ_j 度量单次修订幅度，与 d_n = ‖θ_{n+1} − θ_n‖（θ_n 序列相邻距离，度量触发间隔净变化）用途不同，与口径 B 的 a_n 序数标度互为独立编码。 | `δ_j` — the magnitude of **one revision**, measured across a single breakpoint. `d_n = ‖θ_{n+1} − θ_n‖` — the distance between adjacent terms of the `θ_n` sequence, which measures the **net change across a trigger interval**. Different purpose, different object. `a_n` (Register B) — the ordinal revision magnitude. An encoding **independent** of both of the above. | δ_j 度量**一次修订**的幅度，在单个断点处量得。d_n = ‖θ_{n+1} − θ_n‖ 是 θ_n 序列相邻两项之间的距离，度量**触发间隔内的净变化**。用途不同，对象也不同。a_n（口径 B）是序数修订幅度，是与以上两者都**独立**的编码。 | 句序差异（可接受）。中文是一句话里并列三件事，英文拆成三条；「三者互为独立」的关系保留 |

## 三处说明

1. **加了一句解释，标出来**：`Anyone who reads 2 as "twice 1" is reading something that is not there.` 这句原文没有。加它的理由是：工程读者看到 0/1/2 的第一反应就是当数值用，而原文明说「不构成度量」——这句是把原文的警告落到最容易犯的那个错上。**如果你觉得这是替作者说话，删掉它，前面那句已经够了。**

2. **「0 = 确认观测态（无 NA，非"零触发"）」补了后半句**：`— and a paper that merges them has lost the ability to tell "we could not see" from "there was nothing to see".` 原文只有「两类不混同」。补的理由同上：工程读者会混，而混了之后判据就废了。**同样可删。**

3. **没做的事**：§3.0 原文是一段连续排比（用分号串起来的），英文拆成了六个小标题 + 列表。信息一条没减，但顺序从「误差与观测 → 窗口与判据 → 系统与算子 → 事件与输出 → 层级别注」原样保留，没有重排。
