# 五篇预印本

> 2026 年 8 月完成的五篇独立研究，都止于预印本。这里放论文本体、可 diff 的源稿，以及写作过程里被攻击和修改的记录。

**[中文](#中文) · [English](#english)**

---

## 中文

### 这里有什么

| # | 论文 | 一句话 | DOI | 发布 |
|---|---|---|---|---|
| 01 | [模态补偿假说](./01-modal-compensation/) | 命题知识可由单模态通道经时间积累获得，模态多样性只影响累积速率 | [22021002](https://doi.org/10.5281/zenodo.22021002) | 08-20 |
| 02 | [控制控制论](./02-control-cybernetics/) | 把"控制控制"表述为控制律空间上的迭代算子，给出可观测的收敛判据 | [22071189](https://doi.org/10.5281/zenodo.22071189) | 08-24 |
| 03 | [From Mirror to Autonomy to Self-Reference](./03-autopoiesis/) | 一个人类–AI 耦合系统 12 天的协议演化记录，与从中学出的可操作判据 | [22155998](https://doi.org/10.5281/zenodo.22155998) | 08-29 |
| 04 | [知识评估双轴](./04-dual-axis-knowledge/) | 把"知识可靠吗"拆成确证度与生效域两轴，各给可证伪的度量 | [22127327](https://doi.org/10.5281/zenodo.22127327) | 08-27 |
| 05 | [世界树假说](./05-world-tree/) | 镜像无限树框架下的暗物质、中微子手性与星系动力学 | [22179639](https://doi.org/10.5281/zenodo.22179639) | 08-31 |

### 先说清楚三件事

**一、这些都没有经过同行评审。**

发出去了，但没有被接受过。三条投稿线的结果分别是：MDPI *Entropy* 在初筛阶段拒稿（未送审）；MDPI *AI Agents* 在初审窗口内没有返回意见；《心理科学进展》投稿后无回音（最后一次核查记录为 2026-08-30，此后未见回信）。五篇全部作为预印本公开，DOI 在 Zenodo。请按预印本对待它们。

**二、外部的回音是零。**

截至 2026 年 12 月，五篇在 OpenAlex 的引用数都是 0，Zenodo 浏览量合计 141 次、下载 187 次——下载数有一部分明显高于浏览数（如第 02 篇 40 下载对 19 浏览），那部分多半是索引抓取而非阅读。这不是"被否定"，更准确的说法是"没有进入流通"。

把这件事写在首页，是因为它决定了这份仓库存在的方式：一个能让别人直接读、直接提 issue、直接挑错的地方，比一个只有 DOI 的存档页多一点用。

**三、这不是一个人的工作，也不假装是。**

五篇论文的分析、写作与修订是一个人与一个 AI 助手协作完成的。作者署名保留在论文内（01/02/04 为沙耶香派蒙；03/05 为 Lei Ming 与 Sayaka Paimon）。AI 承担了文献核查、结构攻击、逐轮修订与排版；判断、取舍、结论与署名归人。

这个协作方式本身就是第 03 篇的研究对象，所以这里的记录没有做美化——`REVIEWS.md` 里保留的是当时的攻击与裁决，包括"驳回"和"承认自己错了"的那部分。除 01 篇为按原始档案重新整理外，其余四篇是原件。

### 共同的写作方法

五篇用的是同一套方法，叫白板迭代：

1. **写一版，然后找一个不共享上下文的敌意读者来打。** 它拿不到作者的推理链，只拿脱敏后的事实包——所以它不会顺着作者的思路往下走。
2. **每轮攻击分三级**：承重墙级（击中核心声称）、可修级、噪音级。只有承重墙级触发才阻断收敛。
3. **裁决必须留痕**——采纳的写明改了什么，驳回的写明为什么不改。驳回不记理由，等同于没驳。
4. **收敛判据是事前定的**：连续 5 轮（部分篇为 7 轮）承重墙零触发，或外部意见到达。

这套方法的价值不在效率，在于它把"这篇论文哪里还站不住"变成了一件能提前知道的事。`REVIEWS.md` 是它的产物，不是它的证明。

### 目录结构

```
.
├── 01-modal-compensation/       模态补偿假说（中）
│   ├── README.md                主张 / 可检验结构 / 已知局限 / 引用
│   ├── *.pdf  *.md              论文本体
│   └── REVIEWS.md               十轮评审 + 版本演进 + 投稿链
├── 02-control-cybernetics/      控制控制论（中）
│   ├── *.pdf  *.md              论文本体
│   ├── 合成实例_*.md            判据首次完整执行
│   └── REVIEWS.md               一份完整的外部审稿意见（拒稿重投）
├── 03-autopoiesis/              自创生（英）
│   ├── *.pdf  draft_18_full.md  论文本体与源稿
│   ├── Supplementary_*.md       脱敏协议语料 / 判据登记册
│   └── REVIEWS.md               双源敌意审稿裁决
├── 04-dual-axis-knowledge/      知识评估双轴（中英）
│   ├── *.pdf  *.md              论文本体
│   └── REVIEWS.md               白板裁决记录（6 发承重墙级攻击）
└── 05-world-tree/               世界树理论（中英）
    ├── *.pdf  *.md              论文本体
    └── REVIEWS.md               十轮裁决记录
```

每个子目录的 `README.md` 都把**论文自己声明的局限**原样列了出来。如果只读一段，读那一段——那是这些稿子最诚实的地方。

### 许可

论文文本采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，与 Zenodo 发布件一致。

### 想挑错的话

开 issue。尤其是第 02 篇的判据判别力、第 04 篇的两轴经验正交性、第 05 篇的 RAR 外挂问题——这三处是这几篇里最明确知道自己站不稳的地方，被拆是预期内的。

---

## English

This repository contains five independent research preprints written in August 2026 — three in Chinese, one in English, one in both.

**None of them has been peer reviewed.** All five are preprints on Zenodo. The three journal submission attempts returned: one desk rejection at screening (MDPI *Entropy*), one initial-review window that closed without comment (MDPI *AI Agents*), one unanswered (《心理科学进展》).

**External reception is zero.** As of December 2026, all five have 0 citations in OpenAlex, with roughly 140 Zenodo views and 180 downloads in total — a portion of which is crawlers. That is not rejection; it is non-circulation.

Work in each directory:

| # | Paper | Language |
|---|---|---|
| 01 | Modal Compensation Hypothesis | 中文 |
| 02 | Control Cybernetics | 中文 |
| 03 | From Mirror to Autonomy to Self-Reference | English |
| 04 | Dual-Axis Knowledge Assessment | 中文 + English |
| 05 | World Tree Hypothesis | 中文 + English |

Every subdirectory `README.md` lists the limitations **as stated by the paper itself**. If you read only one section, read that.

These papers were produced by one person working with an AI assistant. Attribution, judgment, and conclusions belong to the human author; literature verification, adversarial review, iterative revision and typesetting were done in collaboration. The `REVIEWS.md` files preserve the adversarial process unedited — including the parts where the author conceded.

Corrections welcome via issues. Text licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
