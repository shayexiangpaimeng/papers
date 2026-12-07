# 1 Introduction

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

## 回译对照（逐字原文，供核意思）

| 中文原文（逐字） | 英文定稿 | 回译 | 判定 |
|---|---|---|---|
| **术语约定（全局）**：全文"收敛"未限定时均指判据层收敛——工程收敛=连续 W 个有效观测窗无内生触发（且活跃性成立、已进入二阶层——完整条件见 3.3.2），极限收敛=理想化不动点收敛；"收敛"不作为控制律稳定的断言（局限 1）。 | **Global terminology convention.** Wherever "convergence" appears unqualified in this paper it means **criterion-layer convergence**: engineering convergence = no endogenous trigger across W consecutive valid observation windows (with liveness holding and the system having entered the second-order layer — full conditions in §3.3.2); limit convergence = idealised fixed-point convergence. **"Convergence" is not an assertion that the control law is stable** (limitation 1). | **全局术语约定。**本文中凡「收敛」不加限定时，都指**判据层收敛**：工程收敛＝连续 W 个有效观测窗内无内生触发（且活跃性成立、系统已进入二阶层——完整条件见 §3.3.2）；极限收敛＝理想化的不动点收敛。**「收敛」不是对控制律稳定的断言**（局限 1）。 | 一致 |
| 二阶问题随之而来：当反馈不收敛、振荡或发散时，问题往往不在被控对象，而在控制律本身。此时需要修正的不是输出，而是修正输出的规则。 | Then the second-order problem follows. When feedback does not converge — when it oscillates or diverges — the problem is often **not in the controlled object but in the control law itself**. What needs revising is not the output but the rule that produces the output. | 接着二阶问题就来了。当反馈不收敛时——当它振荡或发散时——问题往往**不在被控对象，而在控制律本身**。需要修正的不是输出，而是产生输出的那条规则。 | 一致 |
| 据标题/摘要层面检索，二阶控制论未见形式化成果（方法/限定见 2.5；检索层面观察，非结构必然性断言）。 | At the title/abstract level of search, no formalised result has been found for second-order cybernetics (method and limits in §2.5; **this is an observation at the search level, not an assertion of structural necessity**). | 在标题／摘要层面检索时，二阶控制论未见到形式化成果（方法与限定见 §2.5；**这是检索层面的观察，不是结构必然性的断言**）。 | 一致 |
| 3.4 ③ 的线性情形刻画为阶段性进展、标注"非本文承诺结论" | The linear-case characterisation in §3.4 ③ is a stage result, marked **"not a committed conclusion of this paper"**. | §3.4 ③ 的线性情形刻画是一个阶段性成果，标注为**「非本文承诺结论」**。 | 一致 |
| **本文结构与分层阅读指南**：……按阅读目的分层：**判据使用者**（部署判定程序）读 3.3、3.6、5.1 与附录 A；**理论探索者**（收缩性与非线性扩展）读 3.4、附录 B 与议程 1；**方法论读者**（自指与圆内立场）读 4、5.2 与 5.3。 | **Read by what you came for:** … A criterion user (deploying the decision procedure) → §3.3, §3.6, §5.1, Appendix A. A theory explorer (contraction, nonlinear extension) → §3.4, Appendix B, agenda 1. A methodology reader (self-reference, the in-circle position) → §4, §5.2, §5.3. | **按你来的目的读：**……判据使用者（部署判定程序）→ §3.3、§3.6、§5.1、附录 A。理论探索者（收缩性、非线性扩展）→ §3.4、附录 B、议程 1。方法论读者（自指、圆内立场）→ §4、§5.2、§5.3。 | 一致（「分层阅读指南」改成了表格，见说明 2） |

## 两处说明

1. **补译声明**：这一节在首轮分节里被漏掉了——摘要之后直接接 §2，中间少一节。是在合并全文、检查章节连续性时发现的。**漏译不是"少翻了一段"这么轻**：§1 里那句「收敛不作为控制律稳定的断言」是全文最重要的一条术语约定，没有它，读者进入 §3 时会把 "engineering convergence" 理解成一个更强的断言。

2. **「分层阅读指南」做成了表格**：原文是一段连续文字（"判据使用者读…；理论探索者读…；方法论读者读…"）。英文改成了三行表格。理由：这是全篇唯一一处**直接告诉读者该跳去哪**的地方，连续文字在英文里会被跳过，而它恰恰是工程读者最需要的入口。**内容一字未改，只换了呈现。**

3. **一处加了的话**：`Two properties matter for anything deployed from this:` 是过渡句，原文是直接罗列（"判据信号可被外部观测者读取…，判据有效性依赖适用域条件…"）。加这一句只是给那两条起个名字，不增内容。
