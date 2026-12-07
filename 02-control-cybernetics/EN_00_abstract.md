# Abstract (EN) — 控制控制论 v1.78

> 口径：工程读者优先。**为读者重排了信息顺序**：原文是 Motivation → Method → Results → Boundaries → 输出定位；英文版把「这东西能用来干什么」提到第二段，因为工程读者看前三段决定读不读。
> 重排只动顺序，不动任何一条限定。

---

**Motivation.** Cybernetics studies how to control a target system. Second-order cybernetics (cybernetics of cybernetics; von Foerster, 1970s) asks a different question: how is the controller itself controlled? Within the search range of this paper, at the title/abstract level, we found no work of the same type on the trigger-gated reading — no iteration operator, no observable convergence criterion, no outcome classification. For what that limit means, see §2.5.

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

## 回译对照（关键段，供核意思）

只列四段。**核的是限定强度，不是措辞**。

| 中文原文 | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| 本文的主要输出是一个判据的部署检查清单与失效模式枚举（判定程序、活跃性前提、盲区 1-9），而非已验证的通用判据。 | The main output of this paper is a deployment checklist and an enumeration of failure modes for one criterion: the decision procedure, the liveness preconditions, and blind spots B1–B9. It is **not** a validated general-purpose criterion. | 本文的主要输出是一个判据的部署检查清单与失效模式枚举：判定程序、活跃性前提、盲区 B1–B9。它**不是**已验证的通用判据。 | 一致 |
| 收敛论证为条件性陈述：收缩性在线性最小情形已获正例与充要刻画（3.4；命题 L1，非本文承诺结论，刻画限定见 3.4），一般情形开放。 | The convergence argument is a **conditional statement**: contraction yields a positive example and a necessary-and-sufficient characterisation in the linear minimal case (§3.4; Proposition L1, **not a committed conclusion of this paper**; for what the characterisation does and does not cover, see §3.4). The general case remains open. | 收敛论证是一句**条件性陈述**：收缩性在线性最小情形给出正例与充要刻画（§3.4；命题 L1，**非本文的承诺结论**；该刻画的覆盖与不覆盖见 §3.4）。一般情形仍然开放。 | 一致 |
| 此例实证价值=拒绝路径可执行性演示 | The evidential value of that example is a demonstration that the refusal path can be executed. | 该例的实证价值，是演示拒绝路径可以被执行。 | 一致（中文的「=」展开成陈述句，语义未变） |
| 本文实证贡献的性质为"可执行性演示与适用边界绘制"，而非"判别力确认"。 | What this paper empirically contributes is **a demonstration of executability and a mapping of the applicability boundary**, not a confirmation of discriminating power. | 本文在实证上贡献的，是**可执行性演示与适用边界绘制**，不是判别力的确认。 | 一致 |

## 三处为了工程读者做的改动（全部不动信息）

1. **信息顺序重排**：输出定位从末段提到第二段。原文读者是审稿人（先看你有没有贡献，再看边界）；工程读者反过来（先说这东西能干什么，再说它不能干什么）。
2. **「判据分两层」后面的长句拆成三条项目符号**。原文是一句话里塞两个层次的定义，英文照排会让人读丢。
3. **「结局标注=两构型+模型外占位」里的等号改成冒号**。等号在中文里是"即"的意思，在英文里会被读成数学等式。
