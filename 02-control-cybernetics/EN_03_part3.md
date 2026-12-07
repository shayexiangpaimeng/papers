# 3 Formal Framework — Part 3 (§3.3.1 Applicability precondition: liveness)

> 口径：工程读者优先。符号与编号一律保留（i–v / i-a / ①②③ / 步骤 0–5 / 边界 (a)–(d)）；术语按 `TRANSLATION_GLOSSARY.md`。
> 本文件只覆盖 §3.3.1。§3.3.2 判定程序另文件。

---

## 3.3.1 Applicability precondition: liveness (five elements and the decision function)

### Numbering systems in this section

Several independent numbering systems coexist, and a bare reference such as "rule ①" is ambiguous without its qualifier. They are:

- the liveness decision function's rules ①②③;
- the sub-rules ①②③ inside (iii-b) — independently numbered (restored on revision);
- the decision procedure's steps 0–5;
- the outcome labels 1–3;
- the boundary statements (a)–(d);
- the necessary conditions (a)–(c);
- the optimal-λ boundary rules, cases (i)(ii)(iii);
- and the §3.4 subsection markers ①②③ (① outcome labeling / ② convergence sufficiency / ③ progress in the linear case).

They live in §3.3.1, §3.3.2 and §3.4 respectively. **Every bare reference in this paper carries a qualifier.** If one does not, that is a defect in the text, not an ambiguity to be resolved by the reader.

### Observation input

The observation input to the criterion consists of the trigger-event sequence, the revision record (merged observation, with self-revision / exogenous markers; derived records `a_n`/`δ_j` and `f_t`), and the error sequence `e_t` (defined in §3.2).

- The **error sequence** is used for the liveness check (element iii). It does **not** enter the convergence decision itself.
- The **in-window counting part** consumes the trigger-event sequence only (with NA / `0` annotations). Out-of-range steps affect trigger-event production via (iii-b) sub-rules ② ③; the out-of-range value itself is not counted into the in-window trigger-event count.
- **Liveness is a parallel precondition** — it consumes the error sequence and the designer's declarations.

### Revision-source statement

The trigger-event sequence contains **endogenous triggers only** (see the three event classes in §3.2; for output semantics see the decision conditions in §3.3.2 and blind spot 7 in §3.6).

### The precondition: liveness

Convergence decisions are meaningful only under the premise that the system is live. **Liveness = the following five elements all hold simultaneously** (fully live; re-evaluated every observation window — for drift see step 5).

---

**(i) The evaluation mechanism keeps evaluating, and the evaluation heartbeat carries event content.**

The evaluation mechanism exists independently of the trigger mechanism — it can run without depending on the trigger channel, and it is a **different mechanism** from the upstream error-comparison stage in §3.2. What is required is that it keeps producing evaluation records **with content**, not merely that a process stays alive.

**(i-a) / (ii-a) Exemption-period exemption** — applies to both (i) and (ii), and only to systems in which (iv) holds.

During a **silent target state**, the heartbeat-grade standard applies: heartbeat alive is sufficient (holds, *heartbeat-grade* — a sub-class of "holds"). The "provisional" annotation arises **only** through the heartbeat-missing path in (i-b)/(ii-b); "holds (provisional)" is still a case of holds and does not change the truth value.

"Silent" means the previous observation window had no trigger **and** was in the confirmed-`0` observation state. **This is not the same meaning as the engineering-convergence W-window decision output.** If the previous window was `NA`, the exemption condition is treated as not met; re-evaluate after the confirmed-`0` state is restored.

**(i-b) Heartbeat-missing mapping and the exit path.**

During the exemption period, a missing evaluation heartbeat makes (i) record as *holds (provisional)* — same as (ii). If the consecutive heartbeat-missing duration exceeds `R_beat` (threshold in units of heartbeat period, below), both (i) and (ii) turn **undetermined**, and any convergence statement already emitted is **withdrawn** (the exit path).

The inherent cost of the exemption period: a silent convergence state and a state of "evaluation logic dead but process heartbeat alive" are **indistinguishable** (see limitation 2 in §3.6).

---

**(ii) The system keeps producing behavioural output.**

For event-driven systems the decision convention is "produces events or evaluation records at the expected rhythm". The rhythm baseline **must be explicitly defined** (e.g. a minimum number of evaluation records per window, or a quantile threshold).

**Baseline independence**: the baseline must not take the measured system's own historical distribution as its sole source. This is to prevent self-reference contamination.

**(ii-b) Exemption-period mapping.**

Heartbeat alive → holds (heartbeat-grade, mapped as fully live with an exemption-period annotation). Heartbeat missing → holds (provisional); mapping details as in (i-b).

**The one difference from (i-b)**: once triggers resume in a window, the element is re-evaluated against the normal baseline. As soon as a trigger appears in a window, that window's liveness is immediately re-evaluated to the normal standard.

**"Idle period"** = a window with no behavioural output (including no evaluation records). The boundary distinguishing it from "silent" (no trigger and confirmed-`0`, per (i-a)) is a **deployment parameter** (same rhythm-baseline register).

**Conservative default**: where the boundary is undefined, an idle period is decided by the normal baseline and does **not** qualify for the heartbeat-grade exemption — only a silent target state enters the exemption. This boundary directly changes the truth value of (ii).

---

**(iii) An error metric exists, and (iii-b) termination has not been triggered.**

This is an operational check. Note that **the codomain of `F` is `E`** — in-model error is bounded by construction. The observation-side boundedness check is carried by the (iii-b) sub-class (out-of-range = model-assumption violation), below. On the *holds* side, the discriminating power of this element is exactly "does an error metric exist".

**Windows containing out-of-range steps.** After an out-of-range step is marked `NA_v` (observation anomaly), that window records (iii) as *holds (provisional)* — annotated `NA_v`, a sub-class of "holds", as with (i-b). It does **not** fall into rule ② (undecided) and does **not** trigger rule ① (negation). The negating semantics of a single out-of-range step is carried by (iii-b), which requires K consecutive occurrences. This is consistent with "`NA_v` does not change the confirmed-`0` state".

**(iii-a) Observation-channel absence** — by design there is no explicit error metric (including the case where no proxy signal has been deployed). This is a **definite negation**, and it is recoverable: after a proxy signal is deployed it turns undetermined / holds.

**(iii-b) Model-assumption violation** — **the observed error is out of range** (the observed value falls outside `E`). Under the noiseless observation channel assumption (§3.2), out-of-range **is** model-assumption violation. `K` consecutive out-of-range observations (`K` is a deployment parameter, `K ≥ 2`; the premise for "a single out-of-range is a warning only"; `K = 1` would terminate on a single step, conflicting with the `NA_v` warning semantics, and is therefore excluded; counting unit = observation step) decides that the **criterion is invalid**.

Note the consequence: this is a **terminal state that cannot be automatically recovered inside the procedure**. Recovery requires revising the model assumption; see decision-procedure step 5 and the divergence placeholder in §3.4.

A single out-of-range step is recorded as the independent out-of-range annotation `NA_v` — an observed event, distinct from the "not observed" `NA`. **`NA_v` does not change the window's confirmed-`0` state; it warns only.** The out-of-range step itself produces no trigger event.

**The three effects of an out-of-range step (sub-rules).**

- **① Counts toward K.** Any normal observation step (one that is not out of range) **resets** the `K` count — aligned with the consecutive semantics of the trigger decision. For out-of-range steps inside a cooldown: cooldown (§3.2) freezes only the trigger count, **not** `K`. Out-of-range is an off-model signal with priority above trigger-side cooldown; `K` and the trigger count accumulate independently.
- **② Counted as above-threshold.** An out-of-range observation step counts as an above-threshold step in the trigger decision (the "off-model signal has priority" convention: any out-of-range value is counted as above-threshold **even if its absolute value is below `τ`** — this case exists when `E` is asymmetric). It accumulates toward `N`. Once the trigger count enters cooldown, it freezes.
- **③ Suppresses the trigger.** Suppression is decided on the input window of `T`: if any value within the `m_T` steps ending at (and **including**) the step that completes the trigger is out of range, that trigger is suppressed — `T` is not applied, no trigger event is produced, and the domain `Θ × E^{m_T}` of `T` stays closed. `T` is never applied to a window containing an out-of-range value.

  **Premise `m_T ≥ 1`**: suppression semantics require an error window. At `m_T = 0` there is no window input, so application is not blocked; out-of-range steps still count toward `K` and still count as above-threshold. After suppression, that trigger decision does not hold and the above-threshold count resets as an interruption (equivalent to no trigger). The `K` count is unaffected and keeps accumulating.

**Race and priority.** `K` and `N` race; whichever arrives first governs. **Within a single step, `K` has priority**: if a step simultaneously reaches `K` consecutive out-of-range and completes `N` above-threshold steps, the criterion is output as invalid and terminates.

**Suppression-event registration.** A count that reaches `N` and is suppressed is registered as a **suppression event** — an observation-record dimension, executed by default, no deployment configuration required. It feeds the observation-quality warning input; see limitation 8 for the blind-spot analysis. A deployable option (**suppression-event hold**, see limitation 8) exists: when enabled, registration proceeds as normal (the hold affects only the `W` count, it does not replace registration).

When the noiseless assumption fails (observation noise produces out-of-range), that case is **indistinguishable at the observation level** from a true model violation. That indistinguishability is the **price of the simplifying assumption**; observation-channel quality must be assessed at deployment.

---

**(iv) The trigger channel is available.**

This is a configuration-reachability review:

- **Parameter-existence check.** No `τ`/`N` parameter object → definite negation. `δ_f` is warning-only and does not enter the three-valued range of (iv). The check `τ < sup_{e∈E}|e|` is in step 0.
- **A designer's empirical declaration on the τ side** — not an operational check. A negative empirical declaration does **not** produce a definite negation; it degrades to undetermined.

---

**(v) The revision mechanism is in place.**

A designer declaration that the system has not actively abandoned revision.

---

### The liveness decision function

Liveness **is not a decision condition**. It is an applicability check: the "liveness holds" clause inside the decision conditions refers to the result of this check.

The decision function outputs three values only: **liveness negated** (the liveness-side cause of criterion invalidity) / **undecided (insufficient observation)** / **fully live**. The "has not entered the second-order layer" determination is handled by a separate step of the decision procedure and is **not mixed into this function**. The function includes the exemption-period branch.

**Rules:**

**①** If any element is definitely negated — including the definite-absence mappings: no explicit error metric → (iii-a) negated = observation channel absent; `K` consecutive out-of-range → (iii-b) negated = model-assumption violation; no `τ`/`N` parameter object → (iv) negated = trigger channel unreachable — then output **"liveness negated"**, and additionally output **all** failed elements with their attribution.

When multiple elements are negated simultaneously, order them **v > (iii-b) > iv > (iii-a) > i/ii**. The ordering is a diagnostic priority: a v negation means second-order correction has been abandoned, the most fundamental case. After that, order by severity of damage: unrecoverable termination > missing mechanism > missing observation means > i/ii.

**②** Otherwise, if any element has undetermined truth value → output **"undecided (insufficient observation)"**.

**③** Otherwise — all five elements hold, including heartbeat-grade holds → **fully live**, proceed to the decision procedure.

### The criterion's position on the halting problem

Liveness judgment is an **operational procedure** (a three-valued decision function, not a philosophical premise). "Cannot confirm the system is live" is explicitly encoded as **"undecided (insufficient observation)"; the criterion refuses to output convergence** rather than pretending to solve the halting problem.

Failure of the liveness monitor itself — the monitor dying — is borne by the deployment-side observer (a declaration by the caller of the decision procedure).

### Evidence-threshold statement

- **(v)** uses a **negative declaration standard**: the designer has not declared abandonment → holds.
- **(i) and (ii)** use a **positive continuous-evidence standard**: a reviewable evaluation-record timeline is required. During the exemption period, the heartbeat-grade standard substitutes for it.

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 活跃性（判定函数）不是判定条件，是适用域检查——判定条件中的"活跃性成立"引用本检查结果。 | Liveness **is not a decision condition**. It is an applicability check: the "liveness holds" clause inside the decision conditions refers to the result of this check. | 活跃性**不是判定条件**。它是一次适用域检查：判定条件里的「活跃性成立」这一分句，引用的是本检查的结果。 | 一致 |
| "未进入二阶层"的判定由判定程序独立步骤处理，不混入本函数；含豁免期分支 | The "has not entered the second-order layer" determination is handled by a separate step of the decision procedure and is **not mixed into this function**. The function includes the exemption-period branch. | 「未进入二阶层」的判定由判定程序的一个独立步骤处理，**不混入本函数**。本函数包含豁免期分支。 | 一致 |
| 多要素否定并存时按 **v > (iii-b) > iv > (iii-a) > i/ii** 排序（排序=诊断优先级：v 否定=放弃二阶修正，最根本；其后按破坏严重度：不可恢复终止 > 机制缺失 > 观测手段缺失 > i/ii） | When multiple elements are negated simultaneously, order them **v > (iii-b) > iv > (iii-a) > i/ii**. The ordering is a diagnostic priority: a v negation means second-order correction has been abandoned, the most fundamental case. After that, order by severity of damage: unrecoverable termination > missing mechanism > missing observation means > i/ii. | 当多个要素同时被否定时，按 **v > (iii-b) > iv > (iii-a) > i/ii** 排序。该排序是诊断优先级：v 被否定意味着二阶修正被放弃，是最根本的情形。其后按破坏严重度排序：不可恢复终止 > 机制缺失 > 观测手段缺失 > i/ii。 | 一致 |
| 判据回答……判据拒绝输出收敛，而非假装解决停止问题 | **"undecided (insufficient observation)"; the criterion refuses to output convergence** rather than pretending to solve the halting problem. | 「未判定（观测不足）」；**判据拒绝输出收敛**，而不是假装解决了停止问题。 | 一致 |
| (iii-b) 判定判据失效（**程序内不可自动恢复终止态**，恢复须修订模型假设，见判定程序步骤 5 与 3.4 发散占位） | this is a **terminal state that cannot be automatically recovered inside the procedure**. Recovery requires revising the model assumption; see decision-procedure step 5 and the divergence placeholder in §3.4. | 这是一个**在程序内无法自动恢复的终止态**。恢复需要修订模型假设；见判定程序步骤 5 与 §3.4 的发散占位。 | 一致 |
| 无可靠观测判据……**保守默认**：边界未定义时空闲期按正常基准判定、不适用心跳级豁免（仅静默目标态进入豁免）——判别边界直接影响 (ii) 真值； | **Conservative default**: where the boundary is undefined, an idle period is decided by the normal baseline and does **not** qualify for the heartbeat-grade exemption — only a silent target state enters the exemption. This boundary directly changes the truth value of (ii). | **保守默认**：边界未定义时，空闲期按正常基准判定，**不**适用心跳级豁免——只有静默目标态进入豁免。该边界直接改变 (ii) 的真值。 | 一致 |
| 豁免期固有代价：静默收敛态与"评估逻辑死亡但进程心跳存活"态不可区分（见 3.6 局限 2） | The inherent cost of the exemption period: a silent convergence state and a state of "evaluation logic dead but process heartbeat alive" are **indistinguishable** (see limitation 2 in §3.6). | 豁免期的固有代价：静默收敛态与「评估逻辑已死但进程心跳还活着」这一状态**不可区分**（见 §3.6 局限 2）。 | 一致 |
| 无噪声假设失效（观测噪声导致越界）与真实模型违反在观测层面不可区分，该不可区分性为简化假设的代价，部署时须评估观测通道质量。 | When the noiseless assumption fails (observation noise produces out-of-range), that case is **indistinguishable at the observation level** from a true model violation. That indistinguishability is the **price of the simplifying assumption**; observation-channel quality must be assessed at deployment. | 当无噪声假设失效时（观测噪声产生越界），该情形在**观测层面**与真实的模型违反**不可区分**。这种不可区分性是**简化假设的代价**；部署时必须评估观测通道质量。 | 一致 |
| (v) 采用消极声明标准（设计者未声明放弃→成立）；(i)(ii) 采用积极持续证据标准（需可复核的评估记录时间线；豁免期以心跳级标准替代）。 | **(v)** uses a **negative declaration standard**: the designer has not declared abandonment → holds. **(i) and (ii)** use a **positive continuous-evidence standard**: a reviewable evaluation-record timeline is required. During the exemption period, the heartbeat-grade standard substitutes for it. | (v) 采用**消极声明标准**：设计者未声明放弃 → 成立。(i) 与 (ii) 采用**积极的持续证据标准**：需要可复核的评估记录时间线。豁免期内以心跳级标准替代。 | 一致 |

## 三处说明

1. **加了一句，标出来**：编号体系那段末尾 `If one does not, that is a defect in the text, not an ambiguity to be resolved by the reader.` 原文没有。加的理由是工程读者的实际处境——他们看到裸引「规则 ①」会以为是自己漏读了。**可删。**

2. **一句警示性补充**： (iii-b) 那句 `Note the consequence:` 是过渡句，原文没有。**只是节奏。**

3. **一个译法判断，值得知道**：原文的「成立 / 未定 / 否定」是三个要素级状态值，判定函数的三值却是「活跃性否定 / 未判定 / 完全活跃」。英文把前者译为 `holds / undetermined / negated`，后者译为 `liveness negated / undecided / fully live`——**有意用了两套词**。理由是这两组值**不能互换**：要素级「否定」和函数级「活跃性否定」是因果两端，混用会让读者以为它们是同一个状态。中文里靠上下文能分开，英文不能。
