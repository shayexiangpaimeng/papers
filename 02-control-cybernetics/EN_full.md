# Control Cybernetics: An Iterative Operator and Convergence Criterion for Second-Order Control

## A criterion-based framework with a preliminary case

> English edition of the preprint [10.5281/zenodo.22071189](https://doi.org/10.5281/zenodo.22071189) — Chinese original, v1.78.
>
> **Register: engineering.** This translation is written for people who will deploy the criterion, not for reviewers who will score it. Sentences are split, nested qualifiers unfolded, symbols left untouched.
>
> **Auditing the translation.** Every section has a companion file `EN_*.md` containing a verbatim back-translation check. If you want to know whether the translation held, that is where to look — the main text here contains no such apparatus.
>
> **What this translation did not do.** It added no claim the Chinese text does not make. Where a translator's addition was necessary — a transition sentence, a consequence spelled out for engineering readers — it is marked as such in the corresponding source file, and every such addition is individually deletable.
>
> The reference list is not translated; bibliographic entries stay in their published form.

---

> 口径：工程读者优先。**为读者重排了信息顺序**：原文是 Motivation → Method → Results → Boundaries → 输出定位；英文版把「这东西能用来干什么」提到第二段，因为工程读者看前三段决定读不读。
> 重排只动顺序，不动任何一条限定。

---

**Motivation.** Cybernetics studies how to control a target system. Second-order cybernetics (cybernetics of cybernetics; von Foerster, 1970s) asks a different question: how is the controller itself controlled? Within the search range of this paper, at the title/abstract level, we found no work of the same type on the trigger-gated reading — no iteration operator, no observable convergence criterion, no outcome labeling. For what that limit means, see §2.5.

**What you can actually use.** The main output of this paper is a deployment checklist and an enumeration of failure modes for one criterion: the decision procedure, the liveness preconditions, and blind spots B1–B9. It is **not** a validated general-purpose criterion.

**What we add.** We model "controlling the control" as an iteration operator `T` on the space of control laws, and we give a criterion for convergence. The criterion has two layers.

- **Engineering convergence** (the operational layer). The signal is the sequence of endogenous trigger events. The condition is W consecutive valid observation windows with no endogenous trigger, given that liveness holds and the system has entered the second-order layer.
- **Limit convergence** (the theoretical layer). Defined for idealised iteration without trigger gating. The convergence argument is a **conditional statement**: contraction yields a positive example and a necessary-and-sufficient characterisation in the linear minimal case (§3.4; Proposition L1, **not a committed conclusion of this paper**; for what the characterisation does and does not cover, see §3.4). The general case remains open.
- **Outcome labeling**: two configurations plus an off-model placeholder. The labels carry no discrimination beyond what the criterion outputs (§3.4).

**What we ran.** As a preliminary case we report raw timeline observations from a real, running self-improving protocol system (the voluntary correction protocol). These observations are self-attesting; for the independence boundary see §4.1/§4.3. The case sits outside the applicability domain of the criterion, and the criterion outputs "criterion invalid" for it. The evidential value of that example is a demonstration that the refusal path can be executed.

The criterion has completed its first full execution on a minimal synthetic instance (SYN-2026-08-22-01, Appendix A), and a semi-synthetic execution on real system data (SEMI-01, Appendix C, retrospective). The full decision procedure, steps 0–5, outputs "engineering convergence" — which shows executability only; for discriminating power see agenda 2. The paper's own revision sequence serves as a same-shape structural comparison.

**What this is not.** We state the nature of the evidence plainly. Systematic verification of the criterion's discriminating power — including predictions on real systems and parameter-unfriendly negative cases — is listed as research agenda 2. What this paper empirically contributes is **a demonstration of executability and a mapping of the applicability boundary**, not a confirmation of discriminating power.

**Boundaries.** The criterion answers one question: has the control-law layer stopped triggering (trigger-layer convergence)? It does not answer whether the system is well controlled, nor whether the control law is stable — those are decoupled. The criterion needs a single-scalar error-metric channel; systems without one are limited to observational encoding. We also discuss what the AI-era shift in knowledge-trust mechanisms — from pre-screening to post-audit — means for engineering practice.

**Keywords:** second-order cybernetics; convergence criterion; eigenbehavior; self-improving systems; knowledge verification

---

---

## 1 Introduction

> 补译：§1 在首轮分节里被跳过（摘要后面直接接了 §2），合并全文时才发现。补上，按同一套术语与口径。

---

"Control cybernetics" — this paper's name for the criterion-based treatment of second-order cybernetics (relation to the von Foerster tradition in §2.1) — studies the control of the controller itself.

**Global terminology convention.** Wherever "convergence" appears unqualified in this paper it means **criterion-layer convergence**: engineering convergence = no endogenous trigger across W consecutive valid observation windows (with liveness holding and the system having entered the second-order layer — full conditions in §3.3.2); limit convergence = idealised fixed-point convergence. **"Convergence" is not an assertion that the control law is stable** (limitation 1).

Cybernetics, since Wiener founded it [1], has been about feedback: perturb → observe → correct → observe again. Control-law revision can be seen as black-box trial and error on the control-law / error relation.

Then the second-order problem follows. When feedback does not converge — when it oscillates or diverges — the problem is often **not in the controlled object but in the control law itself**. What needs revising is not the output but the rule that produces the output. von Foerster named this layer second-order cybernetics [2]; its core proposition is "the observer must enter the system".

Two properties matter for anything deployed from this:

- **External observability.** The criterion's signal can be read by an external observer.
- **Conditional validity.** The criterion's validity depends on applicability-domain conditions — specifically an error-metric channel (§3.3 / §5.1).

**On the gap.** At the title/abstract level of search, no formalised result has been found for second-order cybernetics (method and limits in §2.5; **this is an observation at the search level, not an assertion of structural necessity**).

Meanwhile three engineering lines have each approached the same or an adjacent problem independently:

- control engineering (meta-learning adaptive control);
- autonomic computing (MAPE-K);
- AI alignment (agents controlling agents).

Their differences are in §2.2–2.4 / §5.1. **None of them has a unified convergence criterion.**

### What this paper contributes

1. **A criterion-based framework for second-order control**: an iteration operator `T` on the space of control laws, a convergence criterion (engineering convergence at the operational layer, limit convergence at the theoretical layer), and the boundaries within which the sufficiency condition holds. Details in §3. The linear-case characterisation in §3.4 ③ is a stage result, marked **"not a committed conclusion of this paper"**.
2. **Theoretical configuration labels for outcomes, with applicability notes** (discrimination semantics in §3.4) — naming coordinates for later work (discriminating power: agendas 4 / 2), plus the analogy between the convergence state and the concept of eigenbehavior (§3.5).
3. **An out-of-domain case report**: raw timeline observations from a voluntary correction protocol (an instantiation of the criterion's refusal path) in §4; a demonstration of decision-procedure executability on a synthetic instance (Appendix A); and a same-shape structural comparison against the paper's own revision sequence (§4.5).

### How this paper is organised, and how to read it by role

- §2 surveys the related lines.
- §3 is the formal framework.
- §4 maps the applicability boundary and demonstrates executability.
- §5 discusses the boundaries.
- §6 concludes and lists the agenda.

**Read by what you came for:**

| If you are… | Read |
|---|---|
| **A criterion user** (deploying the decision procedure) | §3.3, §3.6, §5.1, Appendix A |
| **A theory explorer** (contraction, nonlinear extension) | §3.4, Appendix B, agenda 1 |
| **A methodology reader** (self-reference, the in-circle position) | §4, §5.2, §5.3 |

---

---

## 2 Related Work

### 2.1 Second-order cybernetics (the home-discipline line)

> [editor's lead] This is the line the framework grows out of. It supplies the vocabulary — observer, eigenbehavior — but not an observable criterion.

von Foerster proposed second-order cybernetics in the 1970s [2]. Its core proposition: the observer enters the system. One derived concept, eigenbehavior, describes a system's stable self-referential patterns — the patterns it settles into once observer and system are coupled.

One point needs stating. This tradition is not without a mathematical core. von Foerster's account of eigenbehavior implicitly contains a characteristic-equation structure (the authors' reading). Ashby's variety calculus [3] also has a mathematical form (note: Ashby belongs to the first-order tradition).

Our increment: we model "the control law revising itself" as an iteration operator, and we give an observable convergence criterion. We do not restate its epistemological formulation.

Recent relevant items turned up in the search. Kybernetes carries a paper on recursive observation [4] and one on interaction axioms [5]. MDPI Systems carries recent work named "meta-cybernetics" [6] (its title contains "Higher-Order Cybernetics"; whether it belongs in the same grouping remains to be verified against the original text). Throughout this paper, our reading of such items is limited to a paraphrase of the title — on the assumption that their content is as their titles indicate; for evidence strength see 2.5.2.

### 2.2 Meta-learning adaptive control (the control-engineering line)

> [editor's lead] This is the engineering line that tries to control the controller. It is also where our criterion stops. This line updates on every step, so there is no trigger for a gate to act on.

On the engineering side, the approximation to "controlling the controller" is meta-learning adaptive control: a meta-learner adjusts the controller's parameters. (OCCAM [7] is paraphrased from its title. [8][9] have been read in full text (2.5.2); the object being adjusted is continuous parameters. [9] contains a stability-guarantee theorem, confirmed by full-text reading.)

This line has a tradition of stability analysis. But the range its "controller" adjusts is limited to continuous parameters. It does not touch the self-referential structure of the control law.

Relation to our framework. Meta-learning adaptive control updates parameters at each observation step, with no trigger gating. Our criterion — the decision procedure — applies only to systems that carry trigger semantics (3.3). An ungated system sits outside the applicability domain of the criterion. Its iteration form can nevertheless fall inside the domain of validity of the limit-convergence argument: statable in theory, undecidable in engineering; for the domain-of-validity restriction see the layered statement in 3.3.

Deciding convergence for ungated iteration is not covered by our criterion. It is the same family, not the same problem (see 5.1).

### 2.3 Autonomic computing (the engineering-architecture line)

> [editor's lead] This line turns second-order control into engineering practice: the system monitors and adjusts itself. What it does not carry is a criterion for when the loop should stop revising itself.

The MAPE-K loop (Monitor–Analyze–Plan–Execute–Knowledge) is second-order control in engineered form: the system monitors its own state and adjusts its own behavior [10] (secondary citation: [10]; original source the IBM 2005 white paper, see the note in the references).

This line is mature (self-aware computing, self-healing systems). But its "second order" is an architectural convention, not a theoretical criterion. Within the search range of this paper, we did not find it giving an explicit criterion for "when to stop adjusting itself". Our criterion can supply this line with that explicit stopping condition.

### 2.4 AI alignment and self-evolving agents (the AI line)

> [editor's lead] This line carries the most attention and the least formal skeleton. Relative to it, our contribution is small, but it is checkable.

Agent Cybernetics [11] discusses the problem of "agents using agents". A recent Royal Society paper [12] links regulator theory [3,13] to world models. This line draws the most attention. But it consists mainly of architectural manifestos and lacks a formal skeleton ([11][12] were checked at title level only).

### 2.5 Gap judgment and search method

> [editor's lead] This subsection is not a claim that nobody has done the work. It states what was searched, how, and how far the evidence reaches. Read it as an audit trail, not as a priority claim.

#### 2.5.1 Search method

The search for this paper ran as follows (method: general web search plus Google Scholar/arXiv at the title/abstract level; date 2026-08-22; **reproducibility statement**: the named search engines, a snapshot of the search environment, and the full keyword combinations are published with the supplementary material; retrieval rule = per line, deduplicate by title and keep 1–4 items). At the title/abstract level, nothing was found to explicitly give the three items (definitions in the abstract).

That judgment is "not found within the search range at the title level". A title that does not contain the word criterion does not imply that the body has no criterion. It is not an exhaustive negation.

**This paper does not claim exhaustiveness. It reports only the range that was checked — any omission is for later work to correct.**

#### 2.5.2 Evidence strength and the gap judgment

**Evidence base (bibliographic metadata verification complete, 2026-08-22).** Three terms are used with fixed meanings throughout this paper:

- **Metadata verification** = checked at the author / volume-issue / DOI level. 9 items: [4]–[9], [11]–[13]. ([1][2][3][10] are books or secondary citations; [14][15] belong to none of the four search lines and are therefore not counted.)
- **Full-text close reading** = content checked at the full-text level. Only [8][9].
- **Content-level use** (2.1 on [2]) = an interpretive application of part of a single reference's content, marked as the authors' reading. The latter two are both content-level; they differ in depth.

The evidence base for the gap judgment = 9 items with metadata verification (including 2 read in full text, [8][9]) — 7 paraphrased at the title level, 2 read in full text (counts as above). Not one of them, at the title level, commits to a convergence criterion.

**Evidence strength (weak evidence)**: on the second-order cybernetics line ([2][4][5][6]), not one item has been read in full text ([6] was access-restricted; the full-text close-reading checks for [4][5][6] are registered as to be done before submission). So the gap support for this line rests mainly on title-level paraphrase ([2]'s content-level use is in 2.1, and it does not change the judgment that no criterion was found at the title level). The full-text-level evidence on the meta-learning line ([8][9], which covers only the same-family line, 2.2) does not directly support the gap on the second-order line.

**Component-wise support**: the conclusion for the three items holds at the line level — for each line, at the title level, no item was found committing to any one of the three. The gap judgment as a whole is not undermined (for the search restriction see 2.5.1).

---

---

## 3 Formal Framework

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

---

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

---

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

---

> 口径：工程读者优先。符号与编号保留；术语按 `TRANSLATION_GLOSSARY.md`。
> §3.3.2 分三块落笔：**本文件＝工程收敛 + 参数 + 判别力**；极限收敛见 part5，判定程序见 part6。

---

## 3.3.2 Convergence criterion and decision procedure

### A. Engineering convergence (the operational layer)

Operability here is confined to two things: counting the trigger sequence, and annotating observation states. Core signals are in §3.2 / §3.3.1.

**Precondition:** the system has entered the second-order layer. Definition and handling are in steps 1/2.

**Decision condition.** All of the following:

- no endogenous trigger within **W consecutive valid observation windows** (valid window defined in step 3; "all observation states are confirmed-`0`" is a corollary of that definition, not an independent condition);
- **liveness holds** — fully live, including heartbeat-grade holds;
- **the precondition is met**.

For output rules and annotation variants, see step 4. If the condition is not satisfied, handle per steps 2–4 (output mapping in steps 2/4). Where b/c discrimination is not deployed, classify conservatively as **c** (for the resulting blind spot see limitation 7 in §3.6).

**The annotation mechanism. Three annotations; none of them changes the decision.**

- **liveness provisional** — attached when a heartbeat-grade "holds (provisional)" passes. This is the weakest liveness evidence.
- **off-model signal** — attached when any window after the counting start carries `NA_v` (limitation 8).
- **exemption-period support** — attached to windows that passed at heartbeat grade.

**The precise meaning of "consecutive".**

*Consecutive valid observation windows.* Unobserved windows (`NA`) are **removed** from the sequence. Windows with undetermined liveness are removed equivalently (handling in step 3), and their duration is added to the unobserved duration and handled under `R_NA` — the conservative direction.

**Convergence-capability constraint.** Parameters must satisfy `R_NA > W·L` (a checked item; see step 0). When they do, the convergence-capability condition — "unobserved duration within each `R_NA` period < `R_NA − W·L`" — has a **positive tolerance**. The blind-spot rate check is in step 3.

**Signal semantics and output semantics.** See the decision condition above, and the observation-state distinction in §3.2.

### B. Input parameters

| Parameter | Meaning | Status |
|---|---|---|
| `L` | observation window length | required |
| `W` | number of windows | required |
| `P` | correction period (a **correction-period assumption**; used for the `W·L ≥ P` check and reserved for b/c deployment) | required |
| `R_NA` | blind-spot retention cap; **default `2·W·L`** | required |
| `R_beat` | heartbeat exemption threshold, in units of heartbeat period, accumulated independently (see the unit anchor below) | required |
| `(τ, N)` | trigger parameters | required |
| `K` | out-of-range threshold | required |
| `δ_f` | observation-quality warning frequency threshold — a **conventional parameter, warning reference only** | optional |

A missing required parameter triggers the missing-parameter branch of step 0.

**`R_beat` unit anchor.** The unit is the mean of the most recent `n_beat` heartbeat periods before the gap (`n_beat` = deployment constant 3). With no history, fall back to the deployment default. The rhythm baseline is defined by (ii); for how the circular dependency is resolved, see §3.3.1.

**`R_beat` counting rule.** Accumulate from entering the exemption period. Any heartbeat resumption **resets** the count. Leaving the exemption period — a trigger occurs, or the element returns to the regular baseline — clears the count; re-entry starts it over. This accumulation is **independent** of `R_NA`, which counts from the most recent convergence-counting start and resets after a convergence output.

**Setup rules.** The observation-step-to-time conversion rate **must be defined explicitly at deployment**; this paper presets nothing. `W·L ≥ P` (a unified time base; `P` comes from prior or historical observation).

**Parameter-consistency check.** Checked items and output semantics are in step 0. Failure outputs **"configuration error"**.

### C. Discriminating power depends on the designer's parameters

Say this plainly, because it is the weakest point of anything deployed from this paper.

The discriminating power of engineering convergence **depends on the designer's good faith in choosing parameters**. `(τ, N)` are chosen by the designer. An `N` that is too large, or a `τ` close to the error ceiling, manufactures "no trigger" **from the parameter side**. This framework guards only against the system changing its own parameters (limitation 3 in §3.6). It does **not** guard against the designer's parameter choice.

Deployment recommendation: `W·L ≥ c·(2N)` — `c` a deployment constant, recommended `≥ 2`. (Excluding coincidences needs only `c ≥ 1`; `c ≥ 2` adds no further decision guarantee. Excluding hidden trigger points needs `c ≥ W`; see below.)

**Why the recommendation works.** Trigger semantics are deterministic (§3.2). A persistently above-threshold system triggers at `t = N + k·2N` (`k ≥ 0`). Any consecutive observation segment of length `≥ 2N` therefore **must** contain a trigger point. So at `W·L ≥ 2N`, a persistently above-threshold system (with no out-of-range steps) **cannot** pass the W-window decision under continuous observation with no NA holes. This is a **deterministic exclusion, not a probabilistic reduction**.

**Hole penetration (a limitation, stated).** When `NA` windows are removed, the remaining valid windows are **not contiguous in time**. When the blind-spot budget (default `W·L`) exceeds the cost of hiding a trigger point, the budget suffices to hide **all** trigger points. (`NA` window removal makes the effective observation non-contiguous; at equality the blind-spot rate is exceeded exactly — measurement below.) Mitigation — distributed blind-spot constraints, randomised spot-checking — is a deployment design matter. This is the same family as limitation 4: **genuine observation defects can penetrate the criterion, and the paper says so.**

**Hidden-point accounting.**

- **Whole-window register.** Unobserved duration inside the procedure is counted in whole windows: any NA step in a window voids that window and adds its full length to unobserved duration. Gap-level accounting is a theoretical comparison only.
- **Cost per hidden point** = the full length of the window containing the trigger point. Under the defaults (`W = 3`, `L = 10`), if the number of hidden windows is `≥ W` **and** they fall within one `R_NA` assessment period, the whole-window cost `W·L` exactly exceeds the blind-spot rate limit — penetration is caught.
- **When it is not caught.** If the number of hidden windows is `< W`, or they are dispersed across periods, the cost is `L`-scale and stays below the tolerance `R_NA − W·L`; the blind-spot rate check does not fire and penetration succeeds.

**Object-switching statement.** Penetration holds for **sparse-trigger systems** (some windows contain no trigger point) and for **`L < 2N` persistently above-threshold systems** (trigger points spread across 2–3 windows). Counter-example: `N = 13`, `L = 10` — triggers at `t = 13` and `t = 39` fall in windows 2 and 4; hiding 2 windows costs 20 `<` tolerance 30, and the output is engineering convergence.

For `L ≥ 2N` persistently above-threshold systems, every window contains a trigger-completion point (pigeonhole). Hiding a point then requires voiding **all** valid windows, so either the blind-spot rate is exceeded or an `R_NA` reset fires — necessarily. **The pigeonhole exclusion argument still holds under observation with holes.**

General form: compare hidden-point cost (number of windows containing a trigger point × `L`) against tolerance `R_NA − W·L`. Under `c ≥ W` (which implies `L ≥ 2N`) a persistently above-threshold system cannot penetrate. **The hiding analysis targets sparse triggers and `L < 2N`; the exclusion argument targets `L ≥ 2N`. The two objects are not the same and are not to be merged.**

Recommendation: `c ≥ max{2, W}` — a deployment recommendation, **not a decision condition**. (`W ≥ 2`; `W = 1` degenerates to single-window decision, a parameter-side channel for manufacturing convergence — limitation 3.)

**Observation-quality warning (not a decision veto).** The frequency threshold `δ_f` is a reference dimension of the revision record (measured quantity = total revision frequency `f_t`; the measurement protocol is defined at deployment). When `δ_f` is not met an observation-quality warning is issued (the record dimension is degraded). It does **not** enter the three-valued range of liveness element (iv), and it does **not** veto the executability of the procedure. Anti-forgery is carried by the `NA`/`0` distinction and the `R_NA` cap. Deviation of the trigger-rate component (long-run average `≤ 1/(2N)`) is an additional warning reference.

---

---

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

---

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

---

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

**Completeness and applicability statement.** The outcome labeling is an idealised configuration label, **not a complete partition of phase space**. Many non-convergent intermediate states exist in reality; the criterion's output on intermediate states is "not converged (monitoring)", with no further subdivision.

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

---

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

---

## 4 Mapping the Applicability Boundary and Demonstrating Executability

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

---

> 口径：工程读者优先。术语按 `TRANSLATION_GLOSSARY.md`。
> **§5.4 原文明确按句标注了“作者推测”与“文献结论”的区别。英文必须保住这个区别——把推测译成结论，比译错术语严重。**

---

## 5 Discussion

### 5.1 Framework boundary and applicability domain

This framework does **not** aim for a complete explanation of itself, and does **not** claim an exhaustive formalisation of second-order cybernetics. Criterion-ising is an **engineering attitude**: the demand is only that something be computable within a finite window.

**Applicability-domain statement** (details in §3.3 liveness preconditions and §3.6 limitations): the criterion applies to systems with **trigger semantics and a single-scalar error-metric channel**. Systems without that channel — including this paper's case, and many self-improving AI systems — have their liveness **definitely negated**, the criterion is invalid, and only **observational encoding** applies (scale and timeline records). Proxy-signal feasibility is a deployment design matter. Vector-error extension is future work. Relation to the adjacent engineering lines is in §2.2 (the criterion covers the subclass of systems with trigger semantics).

**"Half a century without mathematisation"** — an author's observation, **not a literature conclusion** (search limits in §2.5): second-order cybernetics has been conducted mainly in epistemological discourse; within the limited search, the two lines do not read each other's literature.

### 5.2 Bootstrapping and the accountability anchor

"Who verifies the verifier" recurses all the way down, and at the bottom there is always a **human anchor**. The convergence of `T` needs an external reference; the trust chain can be outsourced, but the **end of the responsibility chain must be an accountable subject**.

The following is an **author's observation — a normative position, not an empirical assertion**: punishment can only be applied to an entity capable of experiencing deprivation. Whether AI can experience deprivation is an open question. Automation of trust mechanisms must therefore **retain a human accountability layer** — AI can be the executor, not the responsible subject.

**In-circle declaration (a meta-level position).** This is the paper's meta-level claim about itself: the legitimacy of its contribution, the reasonableness of the criterion's being "the right criterion", and the validity of the convergence statement for this paper's own writing loop (the whiteboard-adjudication mechanism) are **all in-circle declarations**. The criterion is produced by iteration; convergence is announced by the criterion; the criterion's legitimacy is underwritten by the same mechanism. **The external reference — an independent perspective — is an externality dug from inside the circle.**

A fully self-referential system cannot prove from within that it is not self-referential. Hence the position taken: **institutionalise self-doubt, and draw the circle where it can be seen.** The criterion's application to itself is conditional on independent external confirmation; until that confirmation is complete, **this paper's convergence statement has internal force only**.

**Engineering consequence.** The direct corollary of the in-circle declaration: the nature of this paper's contribution is **an externally checkable criterion proposal** — applicability is to be verified by independent external confirmation, not self-certified here. This is consistent with the "verification-nature statement" in the abstract.

### 5.3 Adversarial verification

The forger facing a verifier is an **active adversary** — one who optimises a forgery strategy against the verifier specifically.

The original GAN paper proves the existence of an optimum for a minimax game (global optimum attained exactly when the generative distribution equals the data distribution) [14]. **"Forging and training are two halves of the same loop" is the author's analogy, not a conclusion of the GAN paper.** That adversarial training raises the verification threshold is a common theme in the machine-learning adversarial literature — **an author's observation, not asserted as a conclusion here**. The formal mapping of the analogy (the correspondence between game structure and fixed-threshold triggering, including the structural relation between GAN minimax and the trigger decision) is future work; this section claims only that **the institutional layer needs an adversarial structure**.

Conclusion: a verification system needs **game-theoretic structure** — unpredictable spot-checking, an audit of the audit — not merely more compute.

That recommendation sits at the **review-institution layer** (adversarial design at the organisational level) and is **layered apart from the criterion-deployment layer** (the fixed-window observation system, §3.3). The criterion layer assumes the observation channel is reliable (sampling blind spots are counted as `NA`, and the `NA`/`R_NA` mechanism already charges them as consumption of the convergence-capability tolerance). **The institutional layer's unpredictable spot-checking exists to prevent the observation channel itself from being manipulated.**

The trade-off between the two layers can be made explicit. The §3.3 convergence-capability constraint — "unobserved duration within each `R_NA` period `< R_NA − W·L`" — is equivalent to an **upper bound on the unobserved-duration share**: `(R_NA − W·L)/R_NA`. The institutional layer's spot-checking intensity (the unobserved share caused by spot-checking) **must fall below that bound**; otherwise engineering convergence is unreachable at the given spot-checking intensity.

**Tolerance-allocation inequality.** Unobserved duration comprises three kinds: spot-checking unobserved, criterion-invalid-period unobserved, and liveness-undetermined/negated-period unobserved. All three are counted together as in step 3 (measurement register in the §3.3.2 hidden-point accounting statement):

    spot-checking unobserved + invalid-period unobserved + undetermined/negated-period unobserved  <  R_NA − W·L

The expected invalid-period unobserved duration serves as a deployment parameter for tolerance allocation (convergence-capability constraint in §3.3.2). **This upper bound is the coordination interface between anti-manipulation strength and criterion reachability.** The concrete design of the spot-checking scheme is a deployment design matter; a scheme exceeding the bound **directly violates the convergence-capability constraint**, and parameters must be adjusted first (increase `R_NA`, or rebalance `W`/`L`) before it is enabled.

**This paper's own verification loop takes this form (§4.1) and is not exempt.**

### 5.4 The era shift in knowledge-trust mechanisms

> A normative discussion. Source is marked sentence by sentence.

[15] (a review of the science of science) records the **quantitative dynamics of knowledge production** — productivity, collaboration, citation patterns — and can be used to understand the macro-level function of review institutions.

**The following is the author's conjecture**, not a conclusion of [15]; specific claims would need verification against the sociology-of-science / STS literature, and must be checked before submission:

- The essence of peer review is **attention rationing** — a necessary filter in an era of information scarcity.
- Its mechanism of **institutional co-optation** — when an outsider result is accepted, the narrative is rewritten as "luck" or "a low-hanging fruit" — serves the self-consistency of the credit system.
- Academic credit recognises only the "peer-validated" channel; acknowledging the legitimacy of knowledge production outside the institution would destabilise the credit system.

When AI can process the entire literature instantly, review should **retreat from pre-screening to post-audit**: publish first, verify after, AI executes, humans retain accountability. Preprints, open review, and the replication-crisis movement are all prototypes of this shift.

**That transformation is itself a system requiring second-order control**, and the framework here can serve as a design principle for it — provided a verification-quality error metric is first constructed (see the applicability-domain statement in §5.1).

---

## 6 Conclusion and research agenda

The writing and revision process of this paper **is itself** a process instance of a human–AI coupled system self-iterating under the second-order control logic described here. For what the decision procedure outputs on this paper itself (outside the applicability domain), and what that output means, see §4.5.

This paper proposes a criterion-based framework for second-order control: an iteration operator `T`, a two-layer convergence criterion, the liveness applicability precondition, and outcome labeling (§3). It then uses a voluntary correction protocol and the paper's own revision sequence as preliminary **out-of-domain** observations (self-attesting; for a successfully executed instance see Appendix A), showing that observational encoding can be instantiated and mapping the applicability boundary of the decision procedure. The continued running of the paper's revision loop (§4.5) is itself **process evidence** that the framework can be instantiated.

**Validity boundary.** The framework's claims here — the legitimacy of the contribution, the reasonableness of the criterion's being "the right criterion" — are **conditional on independent external confirmation** (§5.2 in-circle declaration). Until that confirmation, they have **internal force only**.

**Empirical-suspension statement.** This paper's empirical contribution is currently confined to **a demonstration of executability**. Confirmation of discriminating power depends on the completion of agenda 2. **Readers who need a criterion whose discriminating power is already confirmed: this paper does not currently offer you one.**

### Research agenda

1. **From properties of `T` to outcomes** (the core unresolved proposition): how do the contraction constant, window `m_T`, cooldown `N` and trigger threshold `τ` determine convergence versus limit cycle? Includes recovery paths for fixed-point arguments under trigger gating (§3.4, five boundary obstructions). **The linear minimal case (`m_F = m_T = 1`) already has a necessary-and-sufficient characterisation and a constructive positive example** (§3.4 stage-progress note; not a committed conclusion, consistent with the abstract and §3.4 labeling) — characterisation in §3.4, degenerate branches and optimal-λ boundary rules in Appendix B. The open problem upgraded: λ existence for the general case (multi-dimensional `Θ`, nonlinear `T`/`F`), a numerical algorithm for the optimal λ at `m_F ≥ 2`, and local contraction for nonlinear systems.

2. **Independent verification**: make ex-ante predictions on other self-improving systems (open-source protocols, community norms, AI training pipelines) and test the criterion — reproduced **independently of this paper's author**. The decision procedure's first full execution is complete (an executability demonstration on the synthetic instance SYN-2026-08-22-01 — which shows only that the program path runs); the next target is a **prediction record on a real system**. A **parameter-unfriendly negative test** (Appendix A): construct parameter-side "manufactured no-trigger" negatives (an oversized `N`, a `τ` close to the upper bound) and check the criterion's output behaviour. **A draft independent-verification protocol**: executor = an independent third-party research group; system selection = a self-improving system with `τ`/`N` trigger semantics and a single-scalar error metric; ex-ante prediction = predict by the decision procedure before deployment (engineering convergence / not converged / criterion invalid, plus outcome label); agreement record = item-by-item comparison of predicted output against the actual behaviour sequence; preliminary acceptance threshold = **suggested ≥ 80% prediction hit rate over ≥ 3 complete decision cycles** (the exact value to be set by the third party per domain convention — this paper presets nothing); prediction records and agreement data published with the supplementary material. **The semi-synthetic instance SEMI-01 (complete, retrospective, Appendix C)**: an error metric and `τ`/`N` trigger channel were implanted into a real system (the paper revision sequence) and the decision procedure executed, outputting engineering convergence (matching the real perturbation phase transition); next, a **non-retrospective** implanted prediction on a protocol system.

3. **Measurement research for Register B**: sensitivity of the ordinal scale on discrete control-law spaces.

4. **An error-pattern signal for limit cycles**: a discrimination procedure extracting error patterns (periodicity) from `e_t`.

5. **Designing knowledge-verification mechanisms**: using the criterion as a design principle for the stopping condition of a post-audit institution in the AI era (including construction of the error metric).

6. **Divergence out-of-range detection and a liveness audit protocol**: systematic detection of off-model events (error out-of-range / model-assumption violation) and the model-assumption revision flow (out-of-range is a terminal state not automatically recoverable inside the procedure, see §3.3 (iii-b)); plus the design of audit channels for anti-forgery on liveness elements (the handling direction for the evaluation-record authenticity blind spot, see §3.6 limitation 9).

7. **Quantifying self-referential observation bias**: modelling the adjudicator's response to observation coupling, and the bias from sequence-frozen versus text-evolving misalignment (quantification of the bias declared in §4.5).

---

---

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

---

## Appendix B — Degenerate branches, boundary rules and the necessary-condition extension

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
