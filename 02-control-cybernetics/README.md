# 控制控制论：二阶控制的迭代算子与收敛判据

> ——一个判据化框架与初步案例

| | |
|---|---|
| **预印本 DOI** | [10.5281/zenodo.22071189](https://doi.org/10.5281/zenodo.22071189) |
| **发布** | 2026-08-24（v1.78） |
| **语言** | 中文 |
| **体裁** | 形式化框架 + 初步案例（88 轮白板迭代，外部参照复核 7 轮） |

---

## 主张

控制论研究"如何控制被控对象"；二阶控制论追问"控制者自身如何被控制"。本文把"控制控制"表述为**控制律空间上的迭代算子 T**，并给出**两层收敛判据**：

- **工程收敛**（可操作层）：判定信号为内生触发事件序列，条件为连续 W 个有效观测窗内无内生触发事件（须活跃性成立且系统已进入二阶层）
- **极限收敛**（理论层）：在无触发门控的理想化迭代下定义；收缩性在线性最小情形已获正例与充要刻画，一般情形开放
- **结局标注**：两构型 + 模型外占位

## 可检验结构

判据的部署检查清单与失效模式枚举（判定程序、活跃性前提、盲区 1–9）。

三条工程线的对位：控制工程（元学习自适应控制）、自治计算（MAPE-K）、AI 对齐（agent 控制 agent）各自独立逼近同族问题，本文主张它们未见统一收敛判据。

## 已知局限（论文自述）

- **判据回答"控制律层是否停止触发"，不回答"系统是否被控制好"**，两者解耦。
- **判别力未确认**。判据在合成实例（SYN-2026-08-22-01）上完成首次完整执行，在真实系统数据上完成半合成执行（SEMI-01，回溯式）——这两者只证明**可执行性**。判别力的系统验证（含真实系统预测与参数不友好负例）列为研究议程 2。
- **真实案例位于判据适用域外**：自愿纠错协议输出"判据失效"。此例的实证价值=拒绝路径可执行性演示，不是验证。
- 极限收敛的收缩论证为**条件性陈述**，线性最小情形的刻画明确标注"非本文承诺结论"。
- 需要单标量误差度量通道；无该通道的系统仅适用观测编码。
- "未见同型形式化成果"基于标题/摘要层面检索，**是检索层面观察，不是结构必然性断言**。

这篇的自我定位很硬：**主要输出是一个判据的部署检查清单与失效模式枚举，而非已验证的通用判据。**

## English edition (2026-12)

A full English translation lives in this directory. It follows an **engineering register**: written for people who will deploy the criterion, not for reviewers who will score it — sentences split, nested qualifiers unfolded, symbols untouched.

| File | Description |
|---|---|
| [`EN_full.md`](./EN_full.md) | **Read this one.** Complete English manuscript, ~19,900 words |
| `EN_*.md` | Section-by-section working files, each with a **verbatim back-translation check**. This is the audit trail — if you want to know whether the translation held, look here |
| [`TRANSLATION_GLOSSARY.md`](./TRANSLATION_GLOSSARY.md) | The locked terminology table (40 entries), including four qualifiers that may only be strengthened, never softened |
| [`SOURCE_ISSUES.md`](./SOURCE_ISSUES.md) | Problems found **in the Chinese source** during translation — an internal contradiction, four undefined symbols, and three disputed readings. Listed so the author can fix them; the translation did not paper over any of them |

**What the translation did not do:** add any claim the Chinese text does not make. Where an addition was necessary (a transition sentence, a consequence spelled out for engineering readers), it is marked in the corresponding section file and is individually deletable.

## 文件

| 文件 | 说明 |
|---|---|
| [`控制控制论_论文_v1.78_预印本.pdf`](./控制控制论_论文_v1.78_预印本.pdf) | 正式版 PDF |
| [`控制控制论_论文_v1.78.md`](./控制控制论_论文_v1.78.md) | 论文源稿，可 diff |
| [`合成实例_2026-08-22.md`](./合成实例_2026-08-22.md) | SYN-2026-08-22-01，判据首次完整执行 |
| [`半合成实例_2026-08-24.md`](./半合成实例_2026-08-24.md) | SEMI-01，真实系统数据上的回溯式执行 |
| [`范数正例探索_2026-08-22.md`](./范数正例探索_2026-08-22.md) | 极限收敛分支的正例探查 |
| [`REVIEWS.md`](./REVIEWS.md) | 一份完整的外部审稿意见（**拒稿重投**）+ 修订对照 |

### 补充材料（论文正文引用的全部材料）

论文有多处写「见补充材料」。这里是那些材料，逐项对应到正文位置：

| 文件 | 对应正文 | 内容 |
|---|---|---|
| [`合成实例_2026-08-22.md`](./合成实例_2026-08-22.md) | 附录 A | SYN-2026-08-22-01 完整执行记录：仿真配置、事件序列、五要素证据表 |
| [`半合成实例_2026-08-24.md`](./半合成实例_2026-08-24.md) | 附录 C | SEMI-01 完整执行记录：植入参数、步骤 0–5 逐项、自洽性解读 |
| [`范数正例探索_2026-08-22.md`](./范数正例探索_2026-08-22.md) | 附录 B.1 | 命题 L1 的探索过程记录 |
| [`文献核对_2026-08-22.md`](./文献核对_2026-08-22.md) | §2.5.2「元数据核对 9 条」 | 9 条文献的书目元数据核对明细（作者/卷期/DOI/存在性/标题层是否涉收敛判据） |
| [`文献精读_2026-08-22.md`](./文献精读_2026-08-22.md) | §2.5.2「正文精读仅 [8][9]」 | [8][9] 全文级内容核对记录 |

**一项缺失，如实说明**：§2.5.1 的复现性声明承诺「搜索引擎具名与检索环境快照、关键词组合明细随补充材料公开」——**这份材料从未生成过**。投稿时的待办清单里有它，投稿和发布时都没有补上。详见 [`SOURCE_ISSUES.md`](./SOURCE_ISSUES.md) A2。


> **注意**：Zenodo 发布件只挂了 md / docx 与三份实例，**没有 PDF 主件**。本仓库补上了 PDF，文件集以本仓库为准。

## 引用

```bibtex
@misc{paimon2026control,
  title  = {控制控制论：二阶控制的迭代算子与收敛判据},
  author = {沙耶香派蒙},
  year   = {2026},
  doi    = {10.5281/zenodo.22071189},
  note   = {Preprint v1.78, Zenodo}
}
```

## 一个可以读的部分

`REVIEWS.md` 是 2026-08-23 收到的一份完整外部审稿意见，结论是**拒稿、鼓励重投**，列了 9 条核心缺陷和 5 条必需修改。它没有客套：说"可信度取决于中层能否支撑上层——认为不能"，说真实案例判据失效"不构成验证"，说合成实例"零判别力贡献已自认"。

这份意见针对的是 **v1.67 形态**；终稿是次日收敛的 v1.78。中间隔了 11 个小版本，具体哪些条目被吸收进正文、哪些被驳回了，仓库里没有留下逐条对照——所以这里不做断言，两份文件都摆着，读者可以自己比对。

把它留在仓库里，是因为它比论文本身更能说明这份工作当时到了哪一步。
