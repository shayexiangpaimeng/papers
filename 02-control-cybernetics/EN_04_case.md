# 4 Mapping the Applicability Boundary and Demonstrating Executability

> 口径：工程读者优先。术语按 `TRANSLATION_GLOSSARY.md`；§3 的术语与语气以 `EN_03_part1`–`part8` 为准，§5/§6 交叉引用与 `EN_05_discussion.md` 对齐。
> 本节是案例叙述，时间戳、天数、轮次、窗口数一律原样保留（08-20 / 08-22 05:25 / 05:35 / 06:34 / 12:00 / 22:08 / 23:45 / 30 / 15 / 11 / 4 / 20 / 88 / 357 …）。

---

## 4.1 System background and methodological positioning

The voluntary correction protocol (hereafter "the protocol") is a self-improving mechanism running in a "human–language-model" collaboration environment. It launched on 2026-08-20; on 2026-08-22 it completed an upgrade and went into live operation for the first time. Goal: to make an AI assistant perform process-auditable self-correction on "high-consequence relational adjudication" (adjudication that bears on the evaluation of a person, on memory archiving, on behavioural correction).

**Term conventions (minimal definitions).** "Archive entry" = the persistent record of a major event (with timestamp and key points). "Whiteboard" = an independent review agent with no context (context boundary: it cannot read the historical attack counts or the adjudication records; it reads this paper and the mechanism files only), which attacks an adjudication.

**Deployment-layer deviation declaration (in force from the mechanism-upgrade period; accepted).** In this case's deployment environment, the runtime environment of the whiteboard session had a runtime memory card injected into it (containing historical attack counts and adjudication details) — "no context" held at the file layer, and at the deployment layer it was partially penetrated by memory injection. Root cause: a subagent inheriting the parent session's preset made the injection determination over-inclusive. Fixed on 2026-08-22 22:08 (subagents excluded from injection; regression 6/6). Acceptance status: dual evidence passed (2026-08-22 23:45, confirmed by an independent inspector); the injection-log audit is overdue (mechanism 10.2) — downgraded to "provisional acceptance (pending log audit)" (the earlier declaration that "formal acceptance holds" has been rolled back). Before the fix, whiteboard output was marked "context partially penetrated".

`maintain` = the periodic audit script, which checks the completeness of the process markers.

**Methodological positioning and same-origin declaration.** This case is a design verification conducted under the framework's guidance (the design is the case, the case is the design); it is not independent-sample verification — the protocol's architecture and the criterion framework share the same origin, so its evidential force can show only that the framework is **instantiable in a self-built system** (**self-attestation strength**), and it cannot be taken as independent confirmation.

Further: this paper's revision process (the whiteboard–adjudication loop) and the case system are a **same-shape structural** reproduction — that same-shapedness is a phenomenological observation only, **unargued**; and the adjudication behaviour is **differently shaped** (this paper's loop: 0 rejections; the protocol in live operation: 4 rejections) — whether the two constitute the same mechanism is left for examination. Accordingly, in §4.5 this paper reports **this paper's own revision sequence** as a qualitative comparison for the second instance.

**The limitations of this paper's verification loop need a separate declaration**: the paper's whiteboard loop has a **single adjudicator**, no adversarial structure, and adopts attacks in full (limited to the round-1-to-20 sequence period; from the mechanism-upgrade period on, adjudications include rejections, see §4.5; it is isomorphic to the critique form in §5.3, is not exempted, and does not constitute a form common to both instances).

**Persona same-origin declaration (in force from the mechanism-upgrade period).** Before the upgrade period, the whiteboard and the adjudicator shared the same persona preset (the attack agent and the adjudicator came from the same generative distribution) — "no context" isolated historical information only, not the persona prior. From the upgrade period on, the whiteboard uses an independent persona mode (persona isolation); the full definition of "independent review agent" is **context isolation + persona isolation**. The criterion's independent verification requires **ex-ante prediction records from other systems** (see §6).

## 4.2 Second-order structure

The protocol **did** exhibit observable clause-revision behaviour (at the observational-encoding level: revision events and the revision-magnitude scale (Register B) are observable; the revision initiator cannot be independently confirmed (its relation to the evaluation stage is unargued), and under the §3.2 conservative rule the observation is classed as class c (exogenous revision)); **`T`'s operator instantiation does not hold** — the protocol has no explicit error metric and no `τ`/`N` parameters, and no endogenous trigger mechanism. Accordingly the protocol falls in the applicability domain of **observational encoding** (liveness definitely negated, criterion invalid; see §4.4/§5.1):

- **First-order control**: on a high-consequence adjudication the AI assistant corrects its own behaviour (adjusts its output);
- **Second-order control (the evaluation stage)**: the "whiteboard" (the context-free independent review agent) is enabled by default to attack the adjudication, and the adjudication record is kept on file; the maintenance script (`maintain`) scans the 30 most recent archive entries and audits whether relational-adjudication records carry the marker "whiteboard: enabled/skipped" — this evaluation stage is **additional structure on the protocol side**, and its correspondence to the framework's trigger determination is **unargued** (left for later);
- **Second-order control (revision behaviour, at the observational-encoding level)**: revision of the protocol's clauses (the 08-22 upgrade: default enablement + external audit + expression discipline).

**Audit-boundary statement.** The `maintain` audit checks whether the process markers are complete (formal compliance); it does **not** verify the substantive correctness of an adjudication.

## 4.3 Raw timeline observations

The timeline (the protocol's clause-revision sequence; scale rule in §3.1) carries these declarations on its observation metadata:

- **Observation cut-off = 08-22 12:00**; the basis for that choice is that the observer stopped checking.
- **Revision detection = sampling at two check points (06:34 / 12:00).**
- **Source of revision confirmation**: the two revisions at 05:25 and 05:35 are confirmed by archive entries and the operation log (earlier than the first check point — established **retrospectively from records**). **Independence-gap declaration**: both the archive entries and the operation log are recording media of the protocol system itself; confirmation of revision events therefore rests on the system's self-report, and there is no independent audit channel — this gap is an inherent limitation at the observational-encoding level.
- **Starting blind-spot declaration**: nothing was checked between the 08-20 launch and 05:25; unknown revisions may exist in that interval.
- **Deployment-gap declaration**: the observation-step-to-time conversion rate and the observation-window length `L` are undefined, and `f_t` is not quantified — the case does not meet the minimal configuration the framework requires for deployment (see the conclusion limitation in §4.4).

| Time | Event | Magnitude `a_n` | Basis for classification (dominant-content determination) |
|------|------|----------|----------|
| 08-20 | Protocol launched | — | Creation (not counted into the iteration sequence) |
| 08-22 05:25 | Upgrade: default enablement + external audit + expression discipline | 2 (structural) | Change to the whiteboard enablement mechanism (from optional to mandatory) |
| 08-22 05:35 | First live operation (15 attacks, 11 adopted, 4 rejected) + the archive-entry marker discipline added as clause 10 of the protocol | 1 (clause-level) | New clause added |
| 08-22 06:34 to the observation cut-off | Checks confirm no revision (two check points, 06:34 and 12:00); unobserved revisions may exist in the interval blind spot | — | The number of sequence items is undetermined; no placeholder value is assigned |

Note (classification sensitivity): the 05:35 revision is scored 2 if it is read as a "process change"; the 05:25 revision is scored 1 if read entirely as clause-level. This paper uses the "dominant-content determination" (new clause / mechanism change), and re-checks mixed cases under the §3.1 max rule — the re-check result for this example: 05:35 is a new clause (1), with no mixed component, consistent with the dominant-content determination. **The shape of the sequence is sensitive to the classification reading.**

## 4.4 Observation conclusions (with limitations)

As of the observation cut-off (§4.3), the criterion status of the protocol system is determined as follows.

**Liveness determination** — five elements × three values, fully calibrated. The exemption-period branch does not apply: in this case (iv) is **definitely negated** (the exemption is limited to systems where (iv) holds, §3.3), so (i)(ii) are calibrated against the normal baseline:

| Element | Truth value | Basis |
|------|------|------|
| (i) The evaluation mechanism keeps evaluating | Undetermined | Downgraded: the mechanism is in place (design confirmation) + the records have content (sampling confirmation); the evaluation-record timeline data is incomplete, so "keeps producing" cannot be independently reviewed |
| (ii) Records are produced at the expected rhythm | Undetermined | Downgraded to a designer declaration; whether the rhythm baseline is met cannot be independently reviewed |
| (iii) An error metric exists | **Negated ((iii-a) observation-channel absence)** | By design there is no explicit error metric (no proxy signal deployed) |
| (iv) The trigger channel is available | **Negated** | By design there is no `τ`/`N` parameter object (definite absence; trigger semantics not instantiated) |
| (v) The revision mechanism is in place | Holds | Negative-declaration standard (the designer has not declared abandonment) |

Per rule ① of the §3.3 decision function, a definite negation of elements exists ((iii-a)(iv)) → **liveness negated; the decision procedure outputs "criterion invalid" (ordered per v > (iii-b) > iv > (iii-a) > i/ii) — the decision terminates, and no per-window decision was executed**; what follows is raw timeline observation (**not procedure output**).

That determination executed decision-procedure **steps 0–2** (the missing-parameter branch, the second-order-layer check, the liveness decision function) and constitutes **one actual invocation of the liveness-determination path**. **The meaning of "successfully executed instance"**: the decision procedure executes steps 0–5 in full and outputs a terminating convergence verdict ("engineering convergence"); "not converged (monitoring)", the blind-spot-rate warning and state outputs are **not** counted — this case terminates at step 2 and does not meet that standard; the annotation variant "trigger absent" carries no convergence information and does not meet it either; instantiation coverage = the self-revision-event instance of agenda 2.

**Path-coverage statement.** A successfully executed instance covers the **main path only**; execution of the criterion-invalid / missing-parameter branch **has** been instantiated by this case (steps 0–2, terminating at "criterion invalid"), and its output is not a convergence verdict — the coverage asymmetry is declared as it stands; the successfully executed instance is supplied by the minimal synthetic instance (SYN-2026-08-22-01, Appendix A) — **the preliminary case does not constitute one**.

**Raw timeline observation**: the revision-magnitude sequence (2, 1), together with the blind-spot and right-censoring constraints, is in the §4.3 table and note.

**The conclusions are downgraded as they stand:**

1. **The scale is partly instantiable** in a self-built system — the magnitude signal maps onto the observed revision events ((2, 1)); the number of items over the remaining interval is undetermined; **the observation configuration is not instantiated** (conversion rate / `L` undefined, no per-window decision executed).
2. **The protocol mechanism itself runs** (the full loop closes end to end).
3. **No convergence assertion can be given** (criterion invalid, outside the applicability domain); for how a successfully executed instance of the criterion is to be obtained, see **research agenda 2**.
4. **Outcome labeling outputs no discrimination whatsoever in this paper's case** (systems outside the applicability domain do not participate in outcome labeling) — the labels remain a purely theoretical configuration.
5. **The reviser is the designer** (exogenous revision class, conservatively classed c, §4.2); the protocol has no `τ`/`N` trigger mechanism — **the criterion outputs "criterion invalid" for this case** (not the "trigger absent" variant: that variant requires a self-revision event **and** deployment of the b/c criterion, see steps 1/4).

## 4.5 This paper's revision sequence (same-shape structural comparison · falsifiability-fulfilment record)

**Positioning of the falsifiability-fulfilment record.** For this paper itself (**outside the applicability domain**) the criterion outputs **"criterion invalid"** — an output direction predicted ex ante by the theory (the definite-liveness-negation path, §3.3). The continued running of this paper's revision sequence (whiteboard → adjudication → revision → next round, **88 rounds** in total) is the record of that prediction being fulfilled on a real, running system: the predicted direction is correct (criterion invalid rather than convergence), and the system keeps self-iterating under the criterion framework's liveness-negation determination. This positioning turns §4.5 from a disclaimer-style downgrade into **process evidence that a theoretical prediction was fulfilled** — consistent with the in-circle declaration in §5.2: the criterion's application to itself is conditional on independent external confirmation, and this record is the internal fulfilment prior to that confirmation.

The writing of this paper is itself an instance of the whiteboard–adjudication loop: v0.1 (23 attacks) → v0.2 (24) → v0.3 (24) → v0.4 (20) → v0.5 (29) → v0.6 (17) → v0.7 (26) → v0.8 (27) → v0.9 (17) → v0.10 (21) → v0.11 (24) → v0.12 (29) → v0.13 (17) → v0.14 (18) → v0.15 (16) → v0.16 (25). **Label semantics**: the version-k label marks the number of attacks launched against v0.k itself; **counting register**: the attack count is the number the whiteboard generated. **Observation cut-off: the sequence labeling cut-off is fixed at v0.16** — an anti-forgery choice against rolling rewrite (changes from v0.17 on are not counted into the sequence). **Version-naming note**: v0.x are the sequence-observation-period versions (rounds 1–20; round k corresponds to the v0.k label (k = 1–16), and rounds 17–20 carry their own version labels v0.17–v0.21 but are **not counted into the statistical sequence**, which is frozen at v0.16); v1.x are the mechanism-upgrade-period versions (from round 21 on). **Cumulative register**: the sum of all attack rounds from v0.1 up to the last recorded version (v0.16) — **357 in total**.

**Mechanism-layer observations are listed separately.** From round 21 on the iteration mechanism itself becomes an object of attack (a meta-layer attack); those observations (attacks / adjudications / version evolution — the counting register "attack count (adopted / partially adopted / rejected)" applies to the mechanism layer only) are recorded in the project archive (the mechanism files and status files) and are **not** merged into this sequence — consistent with the sequence-freeze declaration (dimension definitions below).

**Deviation declaration: sequence freeze versus text evolution.** The sequence numbers are frozen while the text keeps evolving; the misalignment between observation object and observation sequence is itself a source of deviation (independent of the coupling deviation).

**This comparison is an unscaled qualitative comparison — the author's judgement, not a decision-procedure output.** The analogy between the paper's text and the protocol's control law is unargued (the scale mapping serves as qualitative reference only); the criterion (including the scale rule) did not yet exist when the early versions were revised — **the calibration rule lags the events it calibrates**; and the paper has no error metric (same as the case), the criterion is invalid, and the decision procedure was **not** executed on this paper's revision sequence.

**Self-referential observation-bias declaration.** The attack count is used as an observation signal, and the adjudicator (which has context and is responsible for assessing whether a whiteboard attack is adopted or not) **knows** that the attack count is being observed — the adjudicator's behaviour and the attack-count observation are potentially correlated (the adjudication tendency may be affected by the observation coupling); the mechanism is unclear and quantification is future work (**research agenda 7**) (for the whiteboard's context-free and persona-isolated properties, and for the acceptance status of the deployment-layer memory-injection deviation, see §4.1; the deviations are mutually independent and unquantified).

**Qualitative-comparison conclusion** (**valid only for v0.1–v0.16**): the external-review attack count shows no monotone downward trend (sequence above; **no statistical test was performed**), and the framework's convergence semantics is **not** applied to it. **Observation-dimension declaration**: this comparison observes the total attack count; the dimension consumed by mechanism-structure criterion (b) (the share of new attacks that no longer point at already-fixed problems, introduced from the mechanism-upgrade period on) belongs to mechanism observation (from round 21 on, recorded in the project archive) and is not merged into this sequence — **a non-falling total attack count and convergence can hold at the same time** (new attacks point at new problems); the two dimensions are orthogonal, and this comparison supports the "total attack count" dimension only. This comparison is **displaced in time** from the protocol case and **does not constitute a single time series**; it serves only as the observation record of the same-shape structural comparison (a phenomenological observation). **Process-evidence note**: although the attack count does not fall, the mechanism's continued running (the whiteboard → adjudication → revision loop does not break and can repair itself) is itself evidence that the criterion framework can be instantiated — **evidence from the process, not from the output**.

---

## 回译检验（逐字原文）

| 中文原文（逐字摘录，不得转述） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 本案例是框架指导下的设计验证（设计即案例，案例即设计），非独立样本验证 | This case is a design verification conducted under the framework's guidance (the design is the case, the case is the design); it is not independent-sample verification | 本案例是在框架指导下进行的设计验证（设计即案例，案例即设计）；它不是独立样本验证 | 一致 |
| 其支持力度仅能说明框架可实例化于自建系统（自证强度），不能视为独立确认。 | so its evidential force can show only that the framework is **instantiable in a self-built system** (**self-attestation strength**), and it cannot be taken as independent confirmation. | 因此它的证据力度只能说明框架**可实例化于自建系统**（**自证强度**），不能被视为独立确认。 | 一致 |
| 该同形态仅为现象学观察、未经论证 | that same-shapedness is a phenomenological observation only, **unargued** | 那一同形态只是现象学观察，**未经论证** | 一致 |
| **独立性缺口声明**：写档与操作日志均为协议系统自身的记录媒介，修订事件确认依赖系统自报、无独立审计通道——该缺口为观测编码层面的固有局限 | **Independence-gap declaration**: both the archive entries and the operation log are recording media of the protocol system itself; confirmation of revision events therefore rests on the system's self-report, and there is no independent audit channel — this gap is an inherent limitation at the observational-encoding level. | **独立性缺口声明**：写档记录与操作日志两者都是协议系统自己的记录媒介；因此修订事件的确认依赖系统的自报，且不存在独立审计通道——这一缺口是观测编码层面的固有局限。 | 一致 |
| 05:25 与 05:35 两笔修订经写档记录与操作日志确认（早于第一核查时点，凭记录回溯 | the two revisions at 05:25 and 05:35 are confirmed by archive entries and the operation log (earlier than the first check point — established **retrospectively from records**) | 05:25 与 05:35 两笔修订由写档记录与操作日志确认（早于第一核查时点——**凭记录回溯**确认） | 一致（「回溯」保留 retrospective，未降为“事后推断”） |
| **T 的算子实例化不成立**——协议无显式误差度量与 τ/N 参数，无内生触发机制。 | **`T`'s operator instantiation does not hold** — the protocol has no explicit error metric and no `τ`/`N` parameters, and no endogenous trigger mechanism. | **`T` 的算子实例化不成立**——协议没有显式误差度量，也没有 `τ`/`N` 参数，且没有内生触发机制。 | 一致 |
| 该评估环节为协议侧额外结构，与框架触发判定的对应关系未论证（留待后续） | this evaluation stage is **additional structure on the protocol side**, and its correspondence to the framework's trigger determination is **unargued** (left for later) | 这一评估环节是**协议侧的额外结构**，它与框架触发判定的对应关系**未经论证**（留待后续） | 一致 |
| 按 3.3 判定函数规则 ①：存在要素确定否定（(iii-a)(iv)）→ **活跃性否定，判定程序输出"判据失效"（按 v > (iii-b) > iv > (iii-a) > i/ii 排序）——判定终止，未执行逐窗判定** | Per rule ① of the §3.3 decision function, a definite negation of elements exists ((iii-a)(iv)) → **liveness negated; the decision procedure outputs "criterion invalid" (ordered per v > (iii-b) > iv > (iii-a) > i/ii) — the decision terminates, and no per-window decision was executed** | 按 §3.3 判定函数规则 ①，存在要素的确定否定（(iii-a)(iv)）→ **活跃性否定；判定程序输出「判据失效」（按 v > (iii-b) > iv > (iii-a) > i/ii 排序）——判定终止，未执行逐窗判定** | 一致 |
| 该次判定执行了判定程序步骤 0-2（参数缺失分支、进入二阶层检查、活跃性判定函数），构成活跃性判定路径的一次实际调用 | That determination executed decision-procedure **steps 0–2** (the missing-parameter branch, the second-order-layer check, the liveness decision function) and constitutes **one actual invocation of the liveness-determination path** | 该次判定执行了判定程序的**步骤 0–2**（参数缺失分支、进入二阶层检查、活跃性判定函数），并构成**活跃性判定路径的一次实际调用** | 一致 |
| 判定程序完整执行步骤 0-5 并输出终止性收敛判别（"工程收敛"） | the decision procedure executes steps 0–5 in full and outputs a terminating convergence verdict ("engineering convergence") | 判定程序完整执行步骤 0–5，并输出一个终止性的收敛判别（「工程收敛」） | 一致 |
| 初步案例不构成成功执行实例。 | **the preliminary case does not constitute one**. | **初步案例并不构成这样一个实例。** | 一致（"one" 回指 successfully executed instance，指代已核） |
| 收敛性断言无法给出（判据失效，适用域外）；判据成功执行实例的获取路径见研究议程 2 | **No convergence assertion can be given** (criterion invalid, outside the applicability domain); for how a successfully executed instance of the criterion is to be obtained, see **research agenda 2**. | **无法给出收敛性断言**（判据失效，在适用域外）；判据的一个成功执行实例要怎么获得，见**研究议程 2**。 | 一致（"仅证明可执行性"的对应句在摘要已定稿；本节只到“获取路径”，未加结论） |
| 该对照为**未经标度的定性对照，作者判断，非判定程序输出** | **This comparison is an unscaled qualitative comparison — the author's judgement, not a decision-procedure output.** | **这一对照是未经标度的定性对照——作者的判断，不是判定程序的输出。** | 一致 |
| 判据（含标度规则）在早期版本修订时尚不存在，标定规则滞后于被标定事件；且论文无误差度量（同案例），判据失效，判定程序对本文修订序列未执行。 | the criterion (including the scale rule) did not yet exist when the early versions were revised — **the calibration rule lags the events it calibrates**; and the paper has no error metric (same as the case), the criterion is invalid, and the decision procedure was **not** executed on this paper's revision sequence. | 早期版本被修订时，判据（含标度规则）尚不存在——**标定规则滞后于它所标定的事件**；且论文没有误差度量（与案例相同），判据失效，判定程序**未**对本文的修订序列执行。 | 一致 |
| 外部评审攻击数未见单调下降趋势（序列见上，未做统计检验），不套用框架收敛语义。 | the external-review attack count shows no monotone downward trend (sequence above; **no statistical test was performed**), and the framework's convergence semantics is **not** applied to it. | 外部评审的攻击数没有呈现单调下降趋势（序列见上；**未做统计检验**），并且**不**对其套用框架的收敛语义。 | 一致 |
| **可证伪性应验记录定位**：判据对本文自身（适用域外）输出"判据失效" | **Positioning of the falsifiability-fulfilment record.** For this paper itself (**outside the applicability domain**) the criterion outputs **"criterion invalid"** | **可证伪性应验记录的定位。**对本文自身（**在适用域外**），判据输出**「判据失效」** | 一致 |
| 定性对照结论（**时效：仅对 v0.1-v0.16 成立**） | **Qualitative-comparison conclusion** (**valid only for v0.1–v0.16**) | **定性对照的结论**（**仅对 v0.1–v0.16 成立**） | 一致 |
| 判据的独立验证需其他系统的事前预测记录（见第 6 节）。 | The criterion's independent verification requires **ex-ante prediction records from other systems** (see §6). | 判据的独立验证需要**来自其他系统的事前预测记录**（见 §6）。 | 一致 |

**判定合计：18 行，需修 0 行。** 两处“句序差异（可接受）”已经就地保留在译文中、不单列为需修：①4.3 的时间线元数据原文是嵌在括号里的长串，英文拆成 5 条子弹——限定成分逐条保留（截止时点及其选取依据、抽查方式、确认来源+独立性缺口、起始盲区、部署缺项），无删减；②4.4 的 `步骤 0-2` 段原文是两个括号嵌套在一个句子里，英文拆成“调用 + 语义定义 + 路径覆盖声明”三段。

---

## 新增术语（表外）

| 中文 | 我选的英文 | 理由 |
|---|---|---|
| 自愿纠错协议 | voluntary correction protocol | 沿用 `EN_00_abstract.md` 已定稿译法，不另起 |
| 写档 | archive entry | 项目术语，指重大事件的持久化记录。选 entry 而非 record：4.2 要数「最近 30 条写档」，entry 天然可计数；写档/归档二义在英文里用一个词不够，故固定为“档案条目” |
| 白板 | whiteboard | 沿用 `EN_05_discussion.md`（“the whiteboard-adjudication mechanism”）。不译 blank slate：这里指的是具体的评审代理实例，不是一个“空白状态”的隐喻 |
| 裁决 / 裁决者 / 驳回 / 采纳 | adjudication / adjudicator / rejected / adopted | 与 §5、§6 已用 adjudicator 对齐；采纳-驳回是对评审结论的二值处置，adopted/rejected 与“攻击被接受”方向一致，不会读成“攻击被发起” |
| 关系重大裁决 / 关系裁决类 | high-consequence relational adjudication / relational-adjudication records | 「关系」在此是裁决的一个类别（评价人、记忆归档、行为修正），不是“事关重大”的同义反复；详见给作者的确认项 |
| 部署层偏差声明 | deployment-layer deviation declaration | 声明类标题统一用 declaration（与 §3.6 的 boundary statement / statement 体系一致） |
| 人格预设 / 人格隔离 / 上下文隔离 | persona preset / persona isolation / context isolation | preset 是原文自带的英文词，保留；isolation 与 4.1 的 penetrat(ion) 构成对照 |
| 结构同形态 | same-shape structural | 沿用 `EN_00_abstract.md` 的 “same-shape structural comparison”；不译 isomorphic（4.2/4.5 已经用 isomorphic 指“与 5.3 批判形态同构”，两者不是一回事，不能共用一个词） |
| 可证伪性应验记录 | falsifiability-fulfilment record | 应验=预测被兑现（不是被“验证”）。用 fulfilment 避免 verification 一词与“验证/确认”混淆 |
| 未经论证 / 未论证 | unargued | 比 not yet demonstrated 更硬：原文说的是“没有论证”，不是“还没论证完” |
| 异形 | differently shaped | heteromorphic 是生物学词，工程读者会读偏；用 differently shaped + 括号内给两个计数，语义不弱化 |
| 单审判师 | single judge | 原文“审判师”疑为“审判者/裁决员”的笔误（见交付说明「原文自身的问题」一项）；英文按“单人裁判”译，不引入新机制含义 |
| 定性对照 | qualitative comparison | 与“定量”对立，且 4.5 明确“未做统计检验”，不能译成 comparison 而丢掉 qualitative |
| 观测步-时间换算率 | observation-step-to-time conversion rate | 沿用 `EN_03_part4.md` 已定稿译法 |
| 应验 / 兑现（预测） | fulfilment / fulfilled | 同“可证伪性应验记录”。应验=预测被兑现，用 fulfil 而不用 verify/confirm：后者会被读成“已验证” |
