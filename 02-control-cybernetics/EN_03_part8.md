# 3 Formal Framework — Part 8 (§3.5 Eigenbehavior analogy, §3.6 Nine limitations)

> 口径：工程读者优先。术语按 `TRANSLATION_GLOSSARY.md`。
> §3.6 是全篇最诚实的一节。翻译原则只有一条：**不能比原文更乐观。**

---

## 3.5 Convergence state and eigenbehavior (an analogical discussion)

The form of a convergence state is not stasis but **settling**: the system stops revising its own control law, i.e. it reaches the `θ*` component of the coupled fixed point `(θ*, w*)`.

**That statement holds only for limit convergence** (fixed-point convergence; the premises are carried by the §3.4 contraction assumption). Engineering convergence is merely a **within-window observational proxy** for "no trigger" (decoupling statement: limitation 1 in §3.6).

This is **structurally analogous** to von Foerster's eigenbehavior [2] (definition in §2.1): eigenbehavior is the stable pattern of a coupled system; the convergence state is a fixed point of the control-law / error coupling.

**Analogy, not identity.** And the analogy has a failure mode worth naming: eigenbehavior can arise in systems with **no explicit control law at all** (biological rhythms, for instance). This paper's criterion does not apply to those.

**The paper does not claim to "operationalise" eigenbehavior.** Doing that would require an observable definition of the "stable signature" that is independent of the criterion — future work. The §3.3 criterion is an **observable proxy for the convergence state**, nothing more.

---

## 3.6 Limitations of the criterion

### 1. Decoupling from error

The criterion answers "has the control-law layer stopped triggering" (trigger-layer convergence). It does **not** answer "is the system well controlled".

The liveness precondition excludes only a missing error metric and off-model failure. It does **not** exclude **"error bounded but persistently above target"** — such a system **can** be output as convergence by the criterion.

This decoupling is **deliberate** (§3.5 argument). The cost: the criterion cannot assert performance on its own.

**Positioning.** The stopping condition is the operational target; performance evaluation is carried by **state-layer metrics**. "Convergence" is the operational definition of trigger-layer silence.

**Boundary statement.** Engineering convergence **claims no relation to any system property** — it does not imply θ stability, error reduction, or the existence of a fixed point. The criterion's correctness semantics **is the output semantics of the decision procedure itself**; discriminating-power validation is agenda 2. The two domains of applicability are disjoint, and this paper provides no connecting argument (layer statements in §3.3/§3.4).

### 2. Discriminating the liveness precondition

Separating convergence from **abandoning correction** depends on the liveness decision — including element (v), the declaration that the revision mechanism is in place — and on the (ii) rhythm-baseline definition and the silent-period exemption (heartbeat-grade standard; both (i) and (ii) exempt, for systems where (iv) holds; consecutive heartbeat-missing beyond `R_beat` exits the exemption).

**The inherent cost of the exemption period.** The exemption period decides by the **weakest standard** (heartbeat grade). Within it, a silent convergence state and a state of "evaluation logic dead but process heartbeat alive" are **indistinguishable**. The period in which "abandoning correction" most needs to be detected is precisely the period in which the standard is weakest. (Handling is borne by state-layer metrics.)

**Element shrinkage during silent periods.** Once (i) and (ii) are downgraded to heartbeat grade during the exemption period, the effective load-bearing elements of the liveness decision shrink to **(iii)(iv)(v)** — five elements become three. Liveness judgment during silent periods is therefore **weaker against forgery** than in regular periods. This structural degradation **compounds** with the exemption-period indistinguishability; handling as above.

Implementing these checks in engineering observation (monitoring logs, evaluation records, designer declarations) requires **explicit design at deployment**.

### 3. The second-order problem of threshold choice

Thresholds are set by an external designer following domain convention and **do not enter the system's self-reference**. `τ`/`N` cannot be changed by the system (§3.2) — there is no channel through which a system could "raise its own cooldown / widen its own tolerance" to forge convergence.

The configuration review (element iv) exists to **detect designer-side configuration errors**, not to prevent system self-modification (a system's self-modification channel falls outside the framework's setting).

**Designer-side dependency statement.** The framework does **not** guard against the designer's parameter choice itself — for the mechanism by which the parameter side manufactures "no trigger", see the discriminating-power dependency statement in §3.3.2. Observation-channel quality (the validity of the noiseless assumption) is likewise a deployment-side assessment.

### 4. Right-censoring and the invalidity-period observation blind spot

The observation (no trigger within the window) is subject to **right-censoring**: "no trigger occurred within the observation window" is not "no trigger will occur". Defences are written into the decision procedure (pre-check in step 0); the provenance of `P`/`R_NA` must be declared explicitly.

**The invalidity-period blind spot.** Trigger and revision events during a criterion-invalid period are **entirely invisible**. The decision may output engineering convergence as usual while the system is genuinely not converging during the invalid period. (Valid windows exclude invalid windows from the count; the `R_NA` carry-over cap partly mitigates this.) **This blind spot is an inherent cost of the criterion**; handling is borne by state-layer metrics.

The choice of observation cut-off time likewise affects the conclusion: **the basis for the choice and the revision-detection method (continuous monitoring or sampling) should be declared**. Under sampling, `NA` windows do not satisfy the decision condition (§3.3), so the strength of the observational conclusion is correspondingly limited.

### 5. Dependence on the observational register

The constructedness of the scale and the non-transferability across registers are in §3.1. Conclusions need a statement of **sensitivity to the scale** (for this paper's case, see the classification-sensitivity note in §4.3).

### 6. Signal roles and the intensity blind spot

Signal roles are in §3.2/§3.3.1. The consequence of that structure: **the criterion does not distinguish revision intensity** — a large revision and a small revision are equivalent before the decision. Intensity information survives only in the observation record (max aggregation, for joint use with state-layer metrics).

### 7. Reviser attribution blind spot

The revision-source statement is in §3.3.

- **When b/c discrimination is deployed and a self-revision event exists** (after the current convergence-counting start): for a system whose trigger sequence carries no endogenous trigger, the ordinary "engineering convergence" string is **unreachable** — step 4 gives priority to the annotation variant "trigger absent". That output means only "no endogenous trigger"; it carries **no information about the control law having converged**. (Timeliness limitation in step 4.) On such systems the criterion degrades into an **endogenous-trigger detector**.
- **When b/c is not deployed**: self-revision events are conservatively classed as c (§3.2), the step-1 mark is never set true, and the variant never arises. Such systems output ordinary "engineering convergence" as usual, and that output **carries no self-revision information**. This is the truthful declaration of the blind spot, consistent with steps 1/4.

Systems with **no trigger mechanism by design** ((iv) negated) do not produce the variant — their criterion invalidity was already output in step 2.

### 8. Dispersed out-of-range blind spot (two paths)

`NA_v` annotations do not enter the window-level decision (warning only; they do not change the confirmed-`0`); out-of-range steps enter the trigger decision through (iii-b) ②③ (the suppression path below); and the `K` count **is reset by any normal observation step**.

Consequence: **chronic dispersed out-of-range** — each out-of-range step separated by a normal step, so that `K` consecutive is unreachable — can output engineering convergence as usual **while the model assumption is persistently failing**. The model-violation signal does not enter the decision.

**The suppression path (a direct corollary of (iii-b) sub-rule ③).** Out-of-range steps count as above-threshold toward `N` **and** suppress the trigger. When out-of-range steps are dense enough that **the `m_T` suffix of every `N`-completing window contains an out-of-range step**, triggers are suppressed, the in-window trigger count stays 0, and engineering convergence can be output.

**Under dispersed out-of-range, suppression does not guarantee "always 0".** Counter-example (`m_T = 1`, `N = 3`): step 1 normal above-threshold, step 2 out-of-range, step 3 normal above-threshold → the trigger completes; the suppression window is step 3, which is **not** out-of-range → no suppression, and the trigger is produced. The "always 0" of the suppression path holds **only under the dense condition above**. And it is **not caught by the `K`-reset semantics** — suppression events have no independent output; they are registered as a default-executed observation-record item (see (iii-b)).

**Both paths are inherent costs of the (iii-b) threshold semantics.** **There is no mandatory mitigation inside the framework**; output semantics are carried by annotations. The deployable option is below.

`NA_v` frequency and suppression-event frequency enter the observation-quality warning and **merely inform the deployer** (§3.3.2); the convergence output is unaffected. But for any window carrying `NA_v` after the convergence-counting start, the output is annotated **"off-model signal present"** (§3.3.2 decision condition; reuses the annotation mechanism, introduces no new revocable parameter). Downstream users therefore know the convergence was obtained against a background containing out-of-range signals.

**Deployable option (suppression-event hold).** The deployer may choose to place windows whose suppression-event frequency exceeds a deployment threshold — reusing the `δ_f`-type frequency-threshold mechanism, introducing no new parameter system — under a **W-count hold** (treated equivalently to `NA`). The cost of this option: the convergence decision then **consumes off-model signals**, which is in tension with the decoupled architecture in which "the decision consumes the trigger-event sequence only" (see §3.3.1 observation input). The deployer decides whether to enable it.

Substantive handling — withdrawing the convergence output or vetoing the decision — would introduce a **new revocable parameter**, which is outside the current framework. It is left to state-layer metrics and deployment design (requiring explicit deployment configuration).

### 9. Evaluation-record forgery blind spot

The evidence for liveness elements (i) and (ii) is **self-produced by the measured system** (§3.2 evaluation-record authenticity assumption).

When the system continuously produces **forged evaluation records and behavioural output**, (i) is judged holding in both the regular period and the exemption period (heartbeat grade), and **the liveness decision is penetrated by the system's own self-report**: a false convergence output can be supported by forged records.

Limitation 2 covers only "evaluation logic dead but process heartbeat alive" (no forgery). It does **not** cover **record forgery**.

This blind spot is **the structural boundary of anti-forgery on the liveness side** (anti-forgery on the trigger-sequence side does not cover this channel). Handling: a **deployment-side independent audit channel** (checking the consistency of evaluation records against external facts), plus joint use of state-layer metrics. **The framework does not detect it automatically.**

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 收敛态的形式不是静止，而是"转稳"：系统不再修改自身的控制律，即达到耦合不动点 (θ*, w*) 的 θ* 分量——该表述仅对极限收敛（不动点收敛）成立（前提由 3.4 收缩假设承载）；工程收敛仅为窗口内无触发的观测代理 | The form of a convergence state is not stasis but **settling**: the system stops revising its own control law, i.e. it reaches the `θ*` component of the coupled fixed point `(θ*, w*)`. **That statement holds only for limit convergence** … Engineering convergence is merely a **within-window observational proxy** for "no trigger". | 收敛态的形式不是静止，而是**转稳**：系统停止修改自身的控制律，即达到耦合不动点 (θ*, w*) 的 θ* 分量。**该表述仅对极限收敛成立**……工程收敛仅仅是"无触发"的一个**窗内观测代理**。 | 一致 |
| **本文不声称"操作化"本征行为**——那需要给"稳定签名"给出独立于判据的可观测定义，属后续工作；3.3 的判据是收敛态的可观测代理。 | **The paper does not claim to "operationalise" eigenbehavior.** Doing that would require an observable definition of the "stable signature" that is independent of the criterion — future work. The §3.3 criterion is an **observable proxy for the convergence state**, nothing more. | **本文不声称「操作化」本征行为。**要做到那点，需要给出一个独立于判据的「稳定签名」的可观测定义——那是后续工作。§3.3 的判据是收敛态的一个**可观测代理**，仅此而已。 | 一致（nothing more 为语气收束） |
| 判据定位：停止条件是操作性目标，性能评价由状态层指标承担——"收敛"是触发层静默的操作性定义。**边界声明**：工程收敛不声称与任何系统性质相关（不蕴含 θ 稳定/误差减小/不动点存在）——判据的正确性语义=判定程序输出语义本身 | **Positioning.** The stopping condition is the operational target; performance evaluation is carried by **state-layer metrics**. "Convergence" is the operational definition of trigger-layer silence. **Boundary statement.** Engineering convergence **claims no relation to any system property** — it does not imply θ stability, error reduction, or the existence of a fixed point. The criterion's correctness semantics **is the output semantics of the decision procedure itself** | **定位。**停止条件是操作性目标；性能评价由**状态层指标**承担。「收敛」是触发层静默的操作性定义。**边界声明。**工程收敛**不声称与任何系统性质相关**——它不蕴含 θ 稳定、误差减小或不动点存在。判据的正确性语义**就是判定程序的输出语义本身** | 一致 |
| **豁免期固有代价**：豁免期以最弱标准（心跳级）判定，静默收敛态与"评估逻辑死亡但进程心跳存活"态在豁免期内不可区分——"放弃修正"最需被检测的时期恰是标准最弱时期 | **The inherent cost of the exemption period.** The exemption period decides by the **weakest standard** (heartbeat grade). Within it, a silent convergence state and a state of "evaluation logic dead but process heartbeat alive" are **indistinguishable**. The period in which "abandoning correction" most needs to be detected is precisely the period in which the standard is weakest. | **豁免期的固有代价。**豁免期以**最弱的标准**（心跳级）判定。在豁免期内，静默收敛态与「评估逻辑已死但进程心跳还活着」这一状态**不可区分**。「放弃修正」最需要被检测的时期，恰恰是标准最弱的时期。 | 一致 |
| **静默期要素缩水**：豁免期 (i)(ii) 降为心跳级后，活跃性判定的实质承载要素缩水为 (iii)(iv)(v)（五要素缩水为三要素）——静默期活跃性判定的抗伪造强度低于常规期，该结构性退化与豁免不可区分性叠加，处置同上。 | **Element shrinkage during silent periods.** Once (i) and (ii) are downgraded to heartbeat grade during the exemption period, the effective load-bearing elements of the liveness decision shrink to **(iii)(iv)(v)** — five elements become three. Liveness judgment during silent periods is therefore **weaker against forgery** than in regular periods. This structural degradation **compounds** with the exemption-period indistinguishability; handling as above. | **静默期要素缩水。**豁免期 (i)(ii) 降为心跳级之后，活跃性判定实质承载的要素缩水到 **(iii)(iv)(v)**——五个要素变成三个。因此静默期的活跃性判定比常规期**更弱于抵抗伪造**。这一结构性退化与豁免期的不可区分性**叠加**；处置同上。 | 一致 |
| 偶发**散布越界盲区**：……慢性散布越界（每次越界被正常步隔断、连续 K 不可达）可在模型假设持续失效的情形下照常输出工程收敛（模型违反信号不进入判定）。 | **chronic dispersed out-of-range** — each out-of-range step separated by a normal step, so that `K` consecutive is unreachable — can output engineering convergence as usual **while the model assumption is persistently failing**. The model-violation signal does not enter the decision. | **慢性散布越界**——每个越界步都被一个正常步隔开，使得连续 K 不可达——可以在**模型假设持续失效**的情形下照常输出工程收敛。模型违反信号不进入判定。 | 一致 |
| **散布形态下的阻断不保证"恒 0"**——反例（m_T = 1、N = 3：步 1 正常超阈、步 2 越界、步 3 正常超阈→触发完成，阻断窗口=步 3 非越界→不阻断、触发产出） | **Under dispersed out-of-range, suppression does not guarantee "always 0".** Counter-example (`m_T = 1`, `N = 3`): step 1 normal above-threshold, step 2 out-of-range, step 3 normal above-threshold → the trigger completes; the suppression window is step 3, which is **not** out-of-range → no suppression, and the trigger is produced. | **在散布形态下，阻断不保证「恒为 0」。**反例（m_T = 1、N = 3）：步 1 正常超阈、步 2 越界、步 3 正常超阈 → 触发完成；阻断窗口是步 3，而步 3 **不**越界 → 不阻断，触发被产出。 | 一致 |
| **框架内无强制缓解（输出语义由注记承担；可部署选项见下）** | **There is no mandatory mitigation inside the framework**; output semantics are carried by annotations. The deployable option is below. | **框架内没有强制缓解**；输出语义由注记承担。可部署选项见下。 | 一致 |
| 系统持续产出伪造评估记录与行为输出时，(i) 常规期与豁免期（心跳级）均判成立，活跃性判定被系统自报穿透，伪收敛输出可被伪造记录支撑；局限 2 只覆盖"评估逻辑死亡但进程心跳存活"（不伪造），未覆盖"记录伪造"。该盲区为活跃性侧防伪的结构边界 | When the system continuously produces **forged evaluation records and behavioural output**, (i) is judged holding in both the regular period and the exemption period (heartbeat grade), and **the liveness decision is penetrated by the system's own self-report**: a false convergence output can be supported by forged records. Limitation 2 covers only "evaluation logic dead but process heartbeat alive" (no forgery). It does **not** cover **record forgery**. This blind spot is **the structural boundary of anti-forgery on the liveness side** | 当系统持续产出**伪造的评估记录与行为输出**时，(i) 在常规期与豁免期（心跳级）都被判为成立，**活跃性判定被系统自己的自报穿透**：一个伪收敛输出可以由伪造记录支撑。局限 2 只覆盖「评估逻辑已死但进程心跳还活着」（不涉及伪造）。它**不**覆盖**记录伪造**。该盲区是**活跃性侧防伪的结构边界** | 一致 |

## 三处说明

1. **九条局限的编号保持 1–9，与原文一一对应**。§3.4 写过「边界声明 (d)」、「局限 3/7/8/9」，全部指向这九条——**编号一旦错位，前面所有交叉引用都会指空**。核过：9 条齐全，编号顺序未变。

2. **一处译法选择**：「散布越界盲区」译成 `dispersed out-of-range blind spot`。这里的「散布」指越界事件在时间上分散出现、彼此被正常步隔开——不是「散布谣言」的 spread。英文用 dispersed（分散的）而非 scattered，因为下文紧接着论证的是“密度不足导致 K 不可达”，dispersed 与 dense 构成对立的量化语义。

3. **没有做的事**：原文局限 1 那句「判据的正确性语义=判定程序输出语义本身」，直译是 “the criterion's correctness semantics = the decision procedure's output semantics itself”。这读起来像一句空话，但它其实是全篇最硬的一句——**它是在说：这个判据不声称对外部世界说了什么，它只声称自己按规则输出了**。我没有替它加解释，因为任何解释都会让这句话显得比原意更强。它就该这么干。
