# 2 Related Work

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

## 回译检验（自检用，不进入正文）

### 2.1

| 原文 | 回译 | 差异判定 |
|---|---|---|
| von Foerster 于 1970 年代提出二阶控制论 [2]，核心命题：观察者进入系统。 | von Foerster 在 1970 年代提出二阶控制论 [2]。其核心命题：观察者进入系统。 | 一致 |
| 其派生概念"本征行为"描述系统稳定自指模式（观察者与系统耦合后）。 | 其中一个派生概念，本征行为，描述系统的稳定自指模式——即观察者与系统耦合之后它所稳定下来的模式。 | 句序差异（可接受） |
| 需要指出：该传统并非没有数学内核——……（作者解读）……（注：Ashby 属一阶传统）。 | 有一点需要说明。该传统并非没有数学内核。……（作者解读）……（注：Ashby 属一阶传统）。 | 一致 |
| 本文增量：把"控制律自我修正"建模为迭代算子并给出可观测收敛判据，而非重复其认识论表述。 | 本文的增量：把"控制律自我修正"建模为迭代算子，并给出可观测的收敛判据。我们不重复其认识论表述。 | 一致 |
| 本文对相关条目的解读均限于标题释义（若其内容如其标题所示；证据强度见 2.5.2）。 | 本文通篇对这类条目的解读，都限于对标题的转述——前提是其内容如其标题所示；证据强度见 2.5.2。 | 一致 |

### 2.2

| 原文 | 回译 | 差异判定 |
|---|---|---|
| 工程侧对"控制控制器"的逼近：元学习自适应控制 | 工程侧对"控制控制器"的逼近是元学习自适应控制 | 初稿作 the closest approach to（"最接近的一条路线"），加了最高级，属**强度差异（需修）**。已改为 the approximation to，去掉最高级；判断这条线是"工程侧逼近"是原文自带的，但"最近"不是。 |
| （OCCAM [7] 据标题转述；[8][9] 已正文精读（2.5.2）——调整对象为连续参数；[9] 含稳定性保证定理（精读确认）） | （OCCAM [7] 据标题转述。[8][9] 已作正文精读（2.5.2）；被调整的对象是连续参数。[9] 含一条稳定性保证定理，经正文精读确认。） | 句序差异（可接受）。括注层级、精读/转述的区分、[9] 的"精读确认"都在。 |
| 其"控制器"调整范围限于连续参数，不涉及控制律的自指结构。 | 其"控制器"的调整范围限于连续参数。它不触及控制律的自指结构。 | 一致 |
| 无门控系统在判据适用域外，但其迭代形态可落入极限收敛论证的成立域（理论可陈述、工程不可判定；成立域限定见 3.3 分层声明）。 | 无门控系统位于判据适用域之外。但其迭代形态可以落入极限收敛论证的成立域之内：理论上可陈述、工程上不可判定；成立域限定见 3.3 的分层声明。 | 一致（拆成两句，两条括注限定各自独立成句，未被合并） |
| 无门控迭代的收敛判定不在本文判据覆盖范围（同族而非同一问题，见 5.1）。 | 对无门控迭代作收敛判定，不在本文判据的覆盖范围内。是同族，不是同一问题（见 5.1）。 | 一致 |

### 2.3

| 原文 | 回译 | 差异判定 |
|---|---|---|
| MAPE-K 环……是工程化的二阶控制：系统监控自身状态并调整自身行为 [10]（代引：[10]；原始出处 IBM 2005 白皮书，详见参考文献注）。 | MAPE-K 环……是工程形态的二阶控制：系统监控自身状态并调整自身行为 [10]（代引：[10]；原始出处为 IBM 2005 白皮书，见参考文献中的注）。 | 一致 |
| 但其"二阶"是架构惯例而非理论判据 | 但其"二阶"是一种架构惯例，而不是一条理论判据 | 一致 |
| 在本文检索范围内未见其给出"什么时候该停止调整自己"的显式判据。 | 在本文的检索范围之内，我们未发现它给出"什么时候该停止调整自己"的显式判据。 | 一致（检索范围这层限定保留在句首，未被吞掉） |
| 本文判据可为该线提供显式的停止条件。 | 本文判据可以为这条线提供那条显式的停止条件。 | 初稿作 can supply that explicit stopping condition，丢了受事"该线"，属**强度或指代差异（需修）**。已补回 this line，恢复"为谁提供"这层指代。 |

### 2.4

| 原文 | 回译 | 差异判定 |
|---|---|---|
| Agent Cybernetics [11] 讨论 "agent 使用 agent" 的问题；皇家学会近期论文 [12] 则将调节器理论 [3,13] 与世界模型关联。 | Agent Cybernetics [11] 讨论"agent 使用 agent"的问题。一篇近期皇家学会论文 [12] 把调节器理论 [3,13] 与世界模型关联起来。 | 句序差异（可接受） |
| 该线热度最高，但以架构宣言为主，缺乏形式化骨架（[11][12] 仅标题层核对）。 | 这条线获得的关注最多。但它以架构宣言为主，缺乏形式化骨架（[11][12] 仅在标题层作过核对）。 | 一致 |

### 2.5.1

| 原文 | 回译 | 差异判定 |
|---|---|---|
| 据本文检索（方法：通用 web 搜索+Google Scholar/arXiv 标题/摘要层，日期 2026-08-22；**复现性声明**：搜索引擎具名与检索环境快照、关键词组合明细随补充材料公开；取数规则=每线标题去重保留 1-4 条） | 本文的检索是这样做的（方法：通用 web 搜索加 Google Scholar/arXiv 的标题/摘要层；日期 2026-08-22；**复现性声明**：具名的搜索引擎、检索环境快照、关键词组合明细随补充材料公开；取数规则＝每条线按标题去重、保留 1–4 条） | 一致（四项要素——方法、日期、复现性声明、取数规则——均未压缩） |
| 据标题/摘要层面未见明确给出三件（定义见摘要）。 | 在标题/摘要层面，未发现有任何条目明确给出这三件（定义见摘要）。 | 初稿作 we found nothing that...，把施事换成"我们"、且语气偏向结论，属**强度或指代差异（需修）**。已改为非人称被动，让限定落在"标题/摘要层面"上。 |
| 该判断为"标题层面检索范围内未见"（标题不含判据字样不推正文无判据），非穷举性否定。 | 该判断是"在标题层面的检索范围内未见"。标题里不含判据字样，推不出正文里没有判据。它不是穷举性否定。 | 一致（括注里那条推理被完整保留，未被吸收成一句更顺的断言） |
| **本文不声称穷举，仅报告已检查的范围——任何遗漏由后续研究补正。** | **本文不声称自己穷举。它只报告实际检查过的范围——任何遗漏都由后续研究补正。** | 一致 |

### 2.5.2

| 原文 | 回译 | 差异判定 |
|---|---|---|
| 术语区分：'元数据核对'=作者/卷期/DOI 级核对（9 条：[4]-[9]、[11]-[13]，[1][2][3][10] 为书籍/代引、[14][15] 非四条检索线条目故不在列） | 术语区分："元数据核对"＝在作者/卷期/DOI 层面的核对（9 条：[4]-[9]、[11]-[13]；[1][2][3][10] 是书籍或代引，[14][15] 不是四条检索线条目，故不计入） | 一致（引用编号未合并、未重排；排除 [1][2][3][10] 与 [14][15] 的两个理由分别保留） |
| '内容级使用'（2.1 对 [2]）=单条文献部分内容的解读性应用（作者解读标注）——两者同属内容级但深度不同 | "内容级使用"（2.1 对 [2]）＝对单条文献部分内容的解读性应用（标注为作者解读）——两者同属内容级，但深度不同 | 一致 |
| 缺口判断的证据基础=元数据核对 9 条（含正文精读 2 条 [8][9]）——标题层转述 7 条、正文精读 2 条（计数同前），无一条在标题层承诺收敛判据。 | 缺口判断的证据基础＝经元数据核对 9 条（其中正文精读 2 条 [8][9]）——标题层转述 7 条、正文精读 2 条（计数同上）。它们之中没有任何一条，在标题层承诺了收敛判据。 | 初稿作 Not one of them commits to a convergence criterion at the title level，句末的 at the title level 修饰位置含混，可能被读成"整体没有承诺"，属**强度或指代差异（需修）**。已把 at the title level 移到动词前，钉死它修饰"承诺"这一动作。 |
| 二阶控制论线（[2][4][5][6]）无一篇正文精读（[6] 访问受限；[4][5][6] 正文精读核对项登记投稿前）——该线缺口支撑以标题层转述为主（[2] 内容级使用见 2.1，不改变标题层未见判据判断） | 二阶控制论线（[2][4][5][6]）中没有任何一篇作过正文精读（[6] 访问受限；[4][5][6] 的正文精读核对项登记为投稿前完成）。故该线缺口的支撑以标题层转述为主（[2] 的内容级使用见 2.1，它不改变"标题层未见判据"这一判断）。 | 一致（"不改变判断"这层自我限制保留） |
| 元学习线正文级证据（[8][9]，仅覆盖同族线，2.2）不直接支撑二阶线缺口。 | 元学习线的正文级证据（[8][9]，仅覆盖同族线，见 2.2）不直接支撑二阶线的缺口。 | 一致（"不直接支撑"未被弱化成"部分支撑"） |
| 分件支撑：三件同线级结论——各线标题层均未见任一件承诺，缺口判断总体未受冲击（检索限定见 2.5.1）。 | 分件支撑：三件在"线"这一层各自成立——对每条线而言，在标题层都未见有任何条目承诺三件中的任何一件。缺口判断总体未受冲击（检索限定见 2.5.1）。 | 句序差异（可接受）。"分件"这一分解方式保留在句首，未与后半句合并。 |

---

## 新增术语（表外）

| 中文 | 我选的英文 | 理由 |
|---|---|---|
| 学科本体线 | home-discipline line | 指本文所属学科自身的传统；home 比 own/basic 更短，且在英文综述里是现成搭配（home discipline）。 |
| 控制工程线 | control-engineering line | 直译保持与 2.1/2.3/2.4 三条线平行的命名。 |
| 工程架构线 | engineering-architecture line | 同上；architecture 指系统结构而非学科。 |
| 自指模式 | self-referential pattern | von Foerster 语境的标准搭配；不译 recursive pattern，以免与 2.1 里的"递归观察"混指。 |
| 特征方程 | characteristic equation | 线性系统标准词，工程读者直接可懂。 |
| 一阶传统 | first-order tradition | 与 second-order 严格对照。 |
| 自指结构 | self-referential structure | 与"自指模式"用同一词根、不同名词，保持区分。 |
| 元学习自适应控制 | meta-learning adaptive control | 该子领域通行写法，便于检索。 |
| 稳定性保证定理 | stability-guarantee theorem | 保留原文"保证"这层（不是稳定性分析，是带保证的定理）。 |
| 触发语义 | trigger semantics | 术语表已锁 触发→trigger、语义→semantics，此处仅组合。 |
| 无门控 | ungated | 短、可作定语，工程读者熟悉（ungated clock/loop）。 |
| 成立域 | domain of validity | 与 applicability domain（适用域）刻意分开：一个是判据管得着的范围，一个是论证站得住的范围。 |
| 分层声明 | layered statement | 指 3.3 中按层给出的限制，statement 保持"陈述"而非"保证"。 |
| 收敛判定 | convergence decision | 与 convergence criterion（收敛判据）区分：一个是判据，一个是拿判据去做判定。 |
| 架构惯例 | architectural convention | 强调"行业习惯做法"，与 theory/criterion 对照。 |
| 停止条件 | stopping condition | 控制与优化里的标准词。 |
| 自感知计算 / 自愈系统 | self-aware computing / self-healing systems | autonomic computing 领域的固定子项名。 |
| 调节器理论 | regulator theory | [3,13] 语境（Ashby/Conant）的标准译名。 |
| 架构宣言 | architectural manifesto | 保留原文的贬抑力度：manifesto 指"主张多、可检验内容少"。 |
| 形式化骨架 | formal skeleton | 与"判据化框架"呼应：缺的是骨架，不是修辞。 |
| 缺口判断 | gap judgment | judgment 与 2.5.2 的"证据强度"配套；不用 gap claim，避免读成主张。 |
| 元数据核对 | metadata verification | 与"正文精读"（full-text close reading）构成两级，verification 对应"核对"。 |
| 正文精读 | full-text close reading | close reading 明确是"逐句读"，比 read in full 更能承载原文的深度分级。 |
| 内容级使用 | content-level use | 与上面两级并列，level 一词保证三级可比。 |
| 标题层转述 | title-level paraphrase | paraphrase 与 2.1 的"标题释义"同词根，标注"非原文核实"。 |
| 弱证据 | weak evidence | 原文自带括注，直译。 |
| 分件支撑 | component-wise support | "分件"指三件各自成立，component-wise 是工程读者熟悉的构词。 |
| 复现性声明 | reproducibility statement | 计算领域现成说法，读者一眼知道是可复现材料清单。 |
| 取数规则 | retrieval rule | 指"每条线保留几条"的采样规则，不用 sampling rule 以免读成统计抽样。 |
| 穷举性否定 | exhaustive negation | 与"不声称穷举"同族词，逻辑读者可辨。 |
| 代引 | secondary citation | 表示"未读原始出处、经二手引用"。 |
| 检索范围 | search range | 按术语表要求避开 scope，与 applicability domain 隔离。 |

**备注（非新增术语，源文一致性问题）**：源文 2.2 写"本文判据（判定程序）"，而术语表与第 4 节标题用"判断程序"。二者按术语表统一译为 decision procedure；建议作者在源文层统一用词，否则英译全文会出现一个概念对应两个中文词的情况。

**符号与引用核对**：第 2 节源文正文不含 T、θ、Θ、e_t、E、τ、N、K、L、W、m_T、m_F、Φ、δ_j、a_n、R_beat、R_NA、δ_f、NA、NA_v、NA_r 中的任何一个（MAPE-K 为专名缩写，未拆）。引用编号 [2]–[15] 全部按源文出现形式原样保留，未合并、未重排、未删除：[2] [3] [4] [5] [6] [7] [8][9] [9] [10] [11] [12] [3,13] [11][12] [4]-[9] [11]-[13] [1][2][3][10] [14][15] [8][9]。
