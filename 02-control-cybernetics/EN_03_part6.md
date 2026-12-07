# 3 Formal Framework — Part 6 (§3.3.2, block 3: the decision procedure, steps 0–5, 8 states)

> 口径：工程读者优先。编号与符号保留。
> §3.3.2 三块到此完成：part4＝工程收敛｜part5＝极限收敛｜**本文件＝判定程序**。

---

## 3.3.2 (continued) — The decision procedure

> Operability is demonstrated in Appendix A; §4.4 is a partial-path invocation.

**Input** = the trigger-event sequence (with `NA` / `0` observation-state annotations), the revision record (with self-revision / exogenous markers), the inputs needed for the liveness decision (§3.3.1 observation input, consumed by step 2), and the parameters (list and definitions above).

**Output** = 6 base states + 2 annotation variants = **8 output strings**:

| Base state | Annotation variant |
|---|---|
| engineering convergence | trigger absent (carries no convergence information) |
| not converged (monitoring) | not entered second-order layer (liveness undetermined: insufficient observation) |
| criterion invalid | |
| undecided (insufficient observation) | |
| not entered second-order layer | |
| configuration error | |

**Reachability notes.**

- If observation-configuration parameters are missing, only *criterion invalid* and *configuration error* are reachable. Missing `K` / `R_beat` alone is handled at the element layer (see step 0).
- The blind-spot-rate warning outputs **"not converged (blind-spot rate exceeded)"** — an independent string on the **observation-configuration side**, not counted among the 8 states. It is deliberately distinguished from the system-side "not converged (monitoring)".
- **Downstream parsing rule**: match on the **complete string**, not on a prefix, and split by output source (system side / observation-configuration side). The two strings come from different sources and carry different names; a shared prefix is not a parsing ambiguity.
- The "configuration error" family carries **three sub-semantics** (defined in step 0) and counts as **1** toward the family count.
- The annotation field: engineering convergence may carry annotations; they do not affect the 8-state count.

**A terminology point.** "Criterion invalid" is a *procedure output string* — it is what the procedure emits after a liveness negation passes into it, and it is **not at the same level** as the three-valued element state. "Undecided (insufficient observation)", by contrast, is an element-layer value (rule ②) that passes through to the procedure layer under the **same name**. The two are not parallel cases: the first conversion carries a level change, the second is a same-name pass-through. The level rules are applied symmetrically; the outputs are not.

---

### Step 0 — Parameter consistency pre-check

**Missing-parameter branch.** If any required parameter object is missing (`τ`/`N`, `L`, `W`, `P`, `R_NA`, `R_beat`, `K` — any one; partial and total absence are handled identically by this branch), mark **"parameter missing (list the missing items)"** and **skip the numeric checks**, going directly to step 1.

A missing parameter does **not** output "configuration error". Its consequences are carried by the elements:

- no `τ`/`N` parameter object → (iv) negation in step 2 → *criterion invalid*;
- no `L`/`W`/`P`/`R_NA` → the observation configuration cannot be instantiated; windows during the parameter-missing period are handled as `NA` after parameters are restored;
- no `K` → the (iii-b) out-of-range termination check is unavailable; treat (iii) as undetermined (either declare it disabled at deployment or complete the configuration; until handled, register the channel as unavailable, truthfully);
- no `R_beat` → the exemption-period exit path is explicitly disabled (deployment declaration).

**The `τ`-check exception.** Under the missing branch, if the `τ` parameter object **is** present, still run `τ < sup_{e∈E}|e|` independently. Failure outputs **"configuration error (τ structurally empty)" and terminates**. τ-structurally-empty is a **terminating configuration error** and does not proceed to steps 1–2. (A terminating 8-state output occurs at most once per run — "not converged (monitoring)" is a transient per-window output that does not terminate the run. Observation-configuration-side warnings coexist independently.)

**What the missing-parameter path defines downstream.** On this path, step 3's window partitioning and blind-spot rate check cannot be executed (they depend on `L`/`W`/`R_NA` values; a missing `P` makes the check inexecutable). The procedure's outputs after step 2 are therefore defined as:

- liveness negated → output **"criterion invalid"** (with the failing-element diagnosis);
- otherwise → output **"configuration error (observation configuration missing)"** and terminate.

That output is configuration-layer semantics: **on the observation-configuration-parameter-missing path (`L`/`W`/`P`/`R_NA` — step 3 inexecutable)**, the step-2 *undecided* and *not-entered-second-order* branches are unreachable and map to the two outputs above.

**Missing `K` / `R_beat` alone is *not* observation-configuration missing**: (iii) is treated as undetermined, the undetermined branch outputs "undecided (insufficient observation)" as usual, and a missing `R_beat` disables the exemption exit (above). Neither falls into the configuration-error mapping.

**No-window-granularity statement.** On the missing-parameter branch (with `L` missing), the liveness decision runs on **a single window from the decision start to the current moment** (single-window length = observation steps from decision start to now). The (iii) window boundedness and exemption are evaluated under single-window semantics; rhythm-type elements ((ii) depends on a window-length baseline) are treated as **undetermined**. The output mapping targets the liveness state of that single window.

**When the parameters are present**, check: `τ > 0`, `N ≥ 1`, `W·L ≥ P`, `R_NA > W·L`, `τ < sup_{e∈E}|e|`, `K ≥ 2`. Failure outputs **"configuration error"**; after reconfiguration, re-enter step 0.

**Discriminating-power pre-check (a suggestion, not a veto).** When `L < 2N`, output an observation-configuration-side note: **"discriminating power limited"** (hiding-point analysis and defences in §3.3.2; limitation 3).

**After reconfiguration, the convergence-counting start is preserved** as the observation start. Windows during the parameter-missing period are handled as `NA` and retroactively counted into the unobserved duration.

**The start-reset trigger set** = {convergence output (the decision condition; new start = the output moment; the `W` count is retained and carried over, see step 3 — deliberately distinct from the step-5 overturn re-anchoring, which **resets** `W`), overturn (step 5, endogenous trigger), `R_NA` reset (step 3)}.

**The trigger set is closed**: events not listed do **not** trigger a start reset.

- The annotation variant "trigger absent" does **not** trigger a start reset — re-anchoring would break the structural-unreachability statement of step 4.
- Drift withdrawal does not re-anchor (step 5).
- Criterion-invalid recovery is handled as `NA` and keeps the original start (step 3).
- Reconfiguration is a deployment event handled by the reconfiguration path above; it is not an in-procedure reset.

---

### Step 1 — Second-order-layer check (a non-terminating marking step)

Has the system had **at least one endogenous trigger or at least one self-revision event**? Exogenous revisions do **not** count toward this decision; b/c attribution follows the conservative rule of §3.2.

The mark is consumed by steps 2/4. If `NA` windows exist since the observation start, the mark carries a **"contains unobserved interval"** annotation — triggers inside an `NA` interval are invisible, so the confidence of "never occurred" is limited.

**Prerequisite declarations.**

- The self-revision marker depends on a **deployed** b/c discrimination rule.
- **Deployment-time anchoring**: the criterion's deployment moment is either the observation start or a mid-stream deployment. Pre-deployment revisions are conservatively classified as c and **not counted retroactively**; the mark is evaluated from the deployment moment.
- If not deployed: everything is conservatively c, the mark is never set true, and the variant is never produced (this also bounds the step-4 variant's reachability).
- **b/c rule reliability threshold**: when deploying a b/c discrimination rule, the deployer **must declare the basis of its reliability** (e.g. reviewable evidence that the revision decision chain contains an automatic adjudication stage independent of the designer). Where reliability is insufficient, treat it as undeployed (equivalently, conservatively c) — this prevents an unreliable deployment from wrongly stripping convergence information. (For how output semantics flip with deployment state, see limitation 7 in §3.6.)

---

### Step 2 — Liveness decision (per §3.3 the decision function; re-evaluated every observation window)

- **liveness negated** → output **"criterion invalid"** (with the full failing-element diagnosis, ordered per rule ①);
- **truth value undetermined** → if step 1 marked "never occurred", output the annotation variant **"not entered second-order layer (liveness undetermined: insufficient observation)"**; otherwise output **"undecided (insufficient observation)"** (a transient output; recovers automatically once observation is sufficient);
- **fully live and not yet entered second-order layer** → output **"not entered second-order layer"** (a monitoring state; re-enters step 1 when the first endogenous trigger or self-revision event occurs).

---

### Step 3 — Window validation

**Valid window = unobserved windows removed.** Windows during a criterion-invalid period and windows in sampling blind spots are both recorded `NA` and not counted. Windows with undetermined or negated liveness are removed equivalently. After recovery, **the valid-window count already satisfied before the failure is carried over** — the carry-over is capped by `R_NA`: if the cumulative unobserved-and-removed duration (counted from the most recent convergence-counting start; "exceeds" = strictly greater; reset after a convergence output, with the `W` count retained and carried over) **exceeds `R_NA`**, then `W` is re-accumulated from zero and the **timing baseline is reset in step** (timing baseline and convergence-counting start reset together, symmetric with the post-convergence-output reset rule).

A window containing an invalid segment is voided **as a whole** (recorded `NA`, not counted), with window boundaries unchanged. `W·L ≥ P` and `R_NA > W·L` are already guaranteed by step 0.

**Runtime blind-spot rate check.**

*Window semantics*: fixed windows — assessment periods are partitioned from the convergence-counting start by `R_NA`. Cross-period boundary windows are attributed by the same rule as step 5. Period boundaries and fixed observation-window boundaries **may be misaligned** (initially aligned at the default `2WL`).

Within each `R_NA` duration (period-internal register), if the unobserved duration `≥ R_NA − W·L`, output **"not converged (blind-spot rate exceeded)"** and warn — an observation-configuration-side output.

**Control flow after the blind-spot rate is exceeded.** The exceeding window is recorded with the independent annotation `NA_r` (blind-spot-rate-exceeded — distinct from a genuine unobserved `NA`, so anti-forgery semantics are not merged; `NA_r` counts into unobserved duration and is handled under `R_NA`). It does **not** enter the step-4 per-window decision; the next window re-evaluates the blind-spot rate, and after recovery the per-window decision resumes as usual ("after recovery" = from the next assessment period — the period-internal unobserved duration does not decrease on recovery).

**The blind-spot-rate-exceeded output (observation-configuration side) has priority over this window's per-window decision output.**

**Boundary behaviour.**

- The blind-spot rate is exceeded when unobserved duration `≥ R_NA − W·L`.
- **`R_NA` reset** fires when the cumulative removed duration since the convergence-counting start (cumulative register; the period-internal "strictly greater" is unreachable) is **strictly greater than `R_NA`**. "Reaches `2WL`" is executed as strictly-greater.
- A reset **also withdraws any already-emitted convergence statement** — an observation-quality event (observation-configuration-side semantics, the same family as the blind-spot rate excess).

The 1:2 asymmetry between the two thresholds is **intentional**: the warning precedes the reset, and the reset takes effect only under continued deterioration. **The reset is not hollowed out by the warning** — after an exceeding window is handled as `NA`, unobserved duration keeps accumulating, and once it passes `2WL` the `W` count is cleared and re-accumulates.

---

### Step 4 — Per-window decision

Check that the endogenous trigger-event count is 0 in each of **W consecutive valid windows**. (The observation-state item is a corollary of the valid-window definition — `NA` already removed, `NA_v` does not change it.)

- **Satisfied** → output **"engineering convergence"**.
- **Per-window decision fails** → output **"not converged (monitoring)"**, advance to the next window, and continue monitoring (re-evaluating liveness from step 2).

**If a self-revision event exists** (step-1 mark; depends on b/c deployment) **and** the W-window no-trigger condition currently holds (liveness is guaranteed upstream by step 2; **start-reset trigger set in step 0**), output the annotation variant **"trigger absent (carries no convergence information)"**.

**Variant timeliness limitation.** The self-revision event must have occurred **after the current convergence-counting start** (i.e. after a start reset — reset trigger set in step 0). The data source for the timeliness judgment is the **revision-record timestamp** (§3.2), **not** the step-1 mark — the mark records only *whether* an event occurred. A historical self-revision event earlier than the counting start does **not** trigger the variant; the system outputs ordinary engineering convergence, and the blind spot is declared in limitation 7 of §3.6. This aligns with the transience of the convergence statement.

The variant takes priority over the ordinary engineering-convergence branch. **The variant carries no convergence information** (blind spot 7). Systems with no trigger mechanism ((iv) negated) do not reach this step — step 2 has already output *criterion invalid*.

---

### Step 5 — State semantics

A convergence output is a **falsifiable transient statement**. A subsequent endogenous trigger **overturns** the convergence decision: output **"not converged (monitoring)"** and re-enter step 2.

**Re-anchoring after an overturn.** The overturn moment becomes the new convergence-counting start (`R_NA` timing and the step-4 variant timeliness judgment re-anchor in step, symmetric with the post-convergence-output reset rule). Window boundaries stay fixed (§3.2): after re-anchoring, the `W` count accumulates from the next fixed window, and the triggering window already contains a trigger and so does not satisfy 0; `R_NA` assessment periods are partitioned from the new start, with cross-period boundary windows attributed by window start time.

**Three other events also withdraw an already-emitted convergence statement** (and re-enter step 2):

1. **Liveness drift** — a definite element negation or an undetermined truth value. The exemption-period "holds (provisional)" is excluded; it converts only when consecutive heartbeat-missing exceeds `R_beat`.
2. **`R_NA` reset** (step 3 boundary behaviour).
3. **A self-revision event after the current convergence-counting start** (class b, step-1 mark).

**Withdrawal scope** = already-emitted convergence-class statements, including "engineering convergence" and the annotation variant "trigger absent". For b-active systems, re-estimate per the step-4 variant semantics after withdrawal (limitation 7). **Withdrawal does not re-anchor the start** — consistent with drift withdrawal, the `W` count and timing baseline are retained and carried over. Re-anchoring would let the same self-revision event satisfy the step-4 timeliness limitation and output ordinary engineering convergence, contradicting the structural unreachability.

**Counting disposal on withdrawal.** Liveness-drift withdrawal withdraws only the convergence output statement; it does **not** reset the `W` count or timing baseline — the satisfied valid-window count is retained (consistent with step 3). Once liveness recovers and the decision condition is met again, convergence is output again **without re-accumulating `W`**. Withdrawal differs from the step-3 invalidity disposal: drift withdrawal is transient, invalidity voids whole windows as `NA` (counts satisfied before the failure are retained within the `R_NA` cap, and convergence is output again only after the remaining window condition is satisfied post-recovery).

**Exemption-period withdrawal degradation after convergence.** While the system is in a silent target state — including the W-window silent accumulation period **before** the convergence output and the period after (§3.3.1 exemption clauses (i-a)/(ii-a)) — (i) and (ii) are evaluated at the **heartbeat-grade** standard. The power to withdraw a convergence statement therefore runs on a **degraded standard** during a silent target state: only consecutive heartbeat-missing exceeding `R_beat` withdraws. A system whose "evaluation logic is dead but process heartbeat is alive" can **maintain an already-emitted convergence statement until `R_beat` is exceeded**. This causal chain is the inherent cost of the exemption design (limitation 2 in §3.6); the quantitative effect on withdrawal timing is assessed on the deployment side.

**An optional deployment item**: force a normal-baseline re-evaluation of liveness in the first segment after convergence (e.g. one valid observation window). The cost is the risk of misjudging a silent state as not-live; the deployer weighs it. **Recommended default: enabled.**

**Terminal states and recoverable states.**

- **`K` consecutive out-of-range observations** — an (iii-b) model-assumption violation — invalidate the criterion at once: output **"criterion invalid"** (model-assumption-violation annotation) and **terminate** the decision. Out-of-range is a **terminal state that cannot be automatically recovered inside the procedure**; recovery requires revising the model assumption, a flow listed as agenda 6.
- Criterion invalidity from **(iii-a) observation-channel absence** or **(iv) trigger-channel unreachability** is a **recoverable** state: after the liveness element recovers (e.g. an error metric is deployed), re-enter step 0.

**Caller declaration.** The caller of the decision procedure is the **deployment-side observer**, not the system itself. Detection of recovery from recoverable criterion invalidity (liveness is re-evaluated every observation window) and the post-recovery re-entry into step 0 are both executed by the deployment side after the recovery action completes. **The framework does not assume the system bootstraps its own recovery detection.**

---

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| "判据失效"为程序输出字符串（活跃性否定转入程序后的输出；与要素层三值层级不同）；"未判定（观测不足）"为要素层值（规则 ②）经程序层同名直通输出（与"判据失效"的转换不同——后者转换带层级语义变化，前者同名直通，层级规则应用对称）。 | "Criterion invalid" is a *procedure output string* — it is what the procedure emits after a liveness negation passes into it, and it is **not at the same level** as the three-valued element state. "Undecided (insufficient observation)", by contrast, is an element-layer value (rule ②) that passes through to the procedure layer under the **same name**. The two are not parallel cases: the first conversion carries a level change, the second is a same-name pass-through. The level rules are applied symmetrically; the outputs are not. | 「判据失效」是一个*程序输出字符串*——它是活跃性否定传入程序之后程序发出的东西，它**与三值要素状态不在同一层**。「未判定（观测不足）」则不同，它是要素层的值（规则 ②），以**同一个名字**直通到程序层。两者不是平行情形：第一次转换带有层级变化，第二次是同名直通。层级规则对称地应用；输出不对称。 | 一致（末句「输出不对称」为收束，原文的「层级规则应用对称」已在前句） |
| **参数缺失路径的后续定义**：该路径上步骤 3 的窗划分与盲区率检查不可执行……判定程序在步骤 2 之后的输出定义为：活跃性否定→输出"判据失效"（附失效要素诊断）；否则输出"配置错误（观测配置缺失）"并终止 | **What the missing-parameter path defines downstream.** On this path, step 3's window partitioning and blind-spot rate check cannot be executed … The procedure's outputs after step 2 are therefore defined as: liveness negated → **"criterion invalid"** …; otherwise → **"configuration error (observation configuration missing)"** and terminate. | **缺失参数路径下游定义了什么。**在该路径上，步骤 3 的窗划分与盲区率检查无法执行……因此步骤 2 之后的输出定义为：活跃性否定 → **「判据失效」**……；否则 → **「配置错误（观测配置缺失）」**并终止。 | 一致 |
| **起点重置触发集**={收敛输出（判定条件，新起点=输出时刻；W 计数保留沿用，见步骤 3——与步骤 5 推翻重锚定（W 重置）区分）、推翻（步骤 5 内生触发）、R_NA 重置（步骤 3）}——触发集闭合：未列举事件不触发起点重置 | **The start-reset trigger set** = {convergence output (the decision condition; new start = the output moment; the `W` count is retained and carried over, see step 3 — deliberately distinct from the step-5 overturn re-anchoring, which **resets** `W`), overturn (step 5, endogenous trigger), `R_NA` reset (step 3)}. **The trigger set is closed**: events not listed do **not** trigger a start reset. | **起点重置触发集** = {收敛输出（判定条件；新起点＝输出时刻；W 计数保留并沿用，见步骤 3——有意区别于步骤 5 的推翻重锚定，后者**重置** W）、推翻（步骤 5，内生触发）、R_NA 重置（步骤 3）}。**该触发集是封闭的**：未列出的事件**不**触发起点重置。 | 一致 |
| **变体时效限定**：自修正事件须发生于当前收敛计数起点之后（……），早于计数起点的历史自修正事件不触发变体——与收敛声明的暂态性对齐，该系统输出普通工程收敛，盲区由 3.6 局限 7 声明 | **Variant timeliness limitation.** The self-revision event must have occurred **after the current convergence-counting start** … A historical self-revision event earlier than the counting start does **not** trigger the variant; the system outputs ordinary engineering convergence, and the blind spot is declared in limitation 7 of §3.6. | **变体时效限定。**该自修正事件必须发生在**当前收敛计数起点之后**……早于计数起点的历史自修正事件**不**触发该变体；系统输出普通工程收敛，盲区在 §3.6 局限 7 中声明。 | 一致 |
| **撤销不重锚定起点**——与漂移撤销一致，W 计数/计时基线保留沿用；重锚定将使同一自修正事件满足步骤 4 时效限定、输出普通工程收敛，与结构性不可达冲突 | **Withdrawal does not re-anchor the start** — consistent with drift withdrawal, the `W` count and timing baseline are retained and carried over. Re-anchoring would let the same self-revision event satisfy the step-4 timeliness limitation and output ordinary engineering convergence, contradicting the structural unreachability. | **撤销不重锚定起点**——与漂移撤销一致，W 计数与计时基线保留沿用。重锚定会让同一个自修正事件满足步骤 4 的时效限定并输出普通工程收敛，与结构性不可达相矛盾。 | 一致 |
| **收敛后的豁免期撤销降级**：……"评估逻辑死亡但进程心跳存活"的系统在已输出收敛后可维持声明直至 R_beat 超限；该因果链为豁免设计的固有代价（3.6 局限 2），撤销时机的量化影响由部署侧评估 | **Exemption-period withdrawal degradation after convergence.** … A system whose "evaluation logic is dead but process heartbeat is alive" can **maintain an already-emitted convergence statement until `R_beat` is exceeded**. This causal chain is the inherent cost of the exemption design (limitation 2 in §3.6); the quantitative effect on withdrawal timing is assessed on the deployment side. | **收敛后的豁免期撤销降级。**……一个「评估逻辑已死但进程心跳还活着」的系统，**可以把已经发出的收敛声明维持到 `R_beat` 超限为止**。这条因果链是豁免设计的固有代价（§3.6 局限 2）；撤销时机上的量化影响由部署侧评估。 | 一致 |
| **调用者声明**：判定程序的调用者为部署侧观测者（非系统自身）；可恢复型判据失效的恢复检测（活跃性每观测窗重评）与恢复后的重新进入步骤 0，均由部署侧在恢复动作完成后执行——框架不假设系统自举恢复检测。 | **Caller declaration.** The caller of the decision procedure is the **deployment-side observer**, not the system itself. Detection of recovery from recoverable criterion invalidity … and the post-recovery re-entry into step 0 are both executed by the deployment side after the recovery action completes. **The framework does not assume the system bootstraps its own recovery detection.** | **调用者声明。**判定程序的调用者是**部署侧观测者**，不是系统自身。对可恢复型判据失效的恢复检测……与恢复后重新进入步骤 0，都由部署侧在恢复动作完成后执行。**框架不假设系统会自举自己的恢复检测。** | 一致 |

## 五处说明

1. **8 态改成了表格 + 一列「输出源」的隐含信息**：原文是一串 `{…} + {…}` 的花括号列表，并另行说明「盲区率告警是观测配置侧独立字符串，不计入 8 态」。英文把 6 个基本态与 2 个注记变体并列成表，**但「不计入 8 态」的那个字符串没有进表**——它只在正文的 reachability notes 里出现。这是有意的：进了表读者就会以为它是第 9 态。

2. **所有输出字符串按术语表统一，且保留括号**：`not converged (monitoring)` 与 `not converged (blind-spot rate exceeded)` 只差括号里的部分——这是原文的设计（**同前缀不同源**），英文没有为了消歧而改名。原文那段「下游解析规范：按完整字符串匹配（非前缀）」正是为这个设计的，照译才对。

3. **步骤 0 拆了四个子标题**：参数缺失分支 / τ 校验例外 / 缺失路径的后续定义 / 无窗粒度声明。原文是一整段。拆的理由是这一段有四个**互斥的出口**，读者必须能分别定位。**内容顺序未动。**

4. **一句加了的话**：`The two are not parallel cases: … The level rules are applied symmetrically; the outputs are not.` 原句只说「层级规则应用对称」和「（判据失效的转换）带层级语义变化」。英文末句 `the outputs are not` 是把「对称」的适用范围收紧到规则、排除输出。**这个收紧是我的判断**——若你说「输出也对称」，末句要删。

5. **没有合并任何状态机规则**：起点重置的三元触发集、撤销不重锚定、`NA_r` 计入未观测时长、盲区率超限优先于逐窗判定——这四条是全篇最容易在翻译中丢掉条件分支的地方，逐条核过，一条没少。
