---
title: AP Statistics Chi-Square Expected Counts (2×2 Association Test)
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-10
---

# AP Statistics Chi-Square Expected Counts (2×2 Association Test)

> [!abstract] 概述
> 卡方独立性/关联性检验里，**期望频数 $E = \dfrac{\text{行合计} \times \text{列合计}}{\text{总数}}$**，由两个边际合计**共同**决定，不是「列合计对半平分」也不是「总数÷格子数」。本题四个选项构成「分母对/错 × 自由度对/错」的 $2\times2$ 干扰矩阵：自由度 $(2-1)(2-1)=1$ 我判断对了，却在期望频数上把四个分母全写成 $40$，恰好落入命题人设的「自由度正确、分母错误」陷阱 C。正确答案 D 的分母是 $35,35,45,45$。

## 1. 年级 × 食堂认可度：选检验统计量与自由度（答案 D）

> [!question] 题目
> **5.** The manager of the cafeteria at a local high school wanted to see if there was an association between a student's grade level and whether the student approves of the food choices in the cafeteria. The manager selected a random sample of students and asked if they approved of the food choices and also recorded the grade levels of the students. If a student was in ninth or tenth grade, he or she was labeled as an underclassman, and if the student was in eleventh or twelfth grade, he or she was labeled as an upperclassman. The table shows the results of the survey.
>
> (C) Assuming that all conditions for inference have been met, which of the following equations gives the appropriate chi-square test statistic and the correct number of degrees of freedom to determine if there is an association between grade level and whether a student approves of the food choices in the cafeteria?
>
> (A) $\chi^2 = \dfrac{(50-40)^2}{40} + \dfrac{(20-40)^2}{40} + \dfrac{(30-40)^2}{40} + \dfrac{(60-40)^2}{40}$ with 4 degrees of freedom
>
> (B) $\chi^2 = \dfrac{(50-35)^2}{35} + \dfrac{(20-35)^2}{35} + \dfrac{(30-45)^2}{45} + \dfrac{(60-45)^2}{45}$ with 4 degrees of freedom
>
> (C) $\chi^2 = \dfrac{(50-40)^2}{40} + \dfrac{(20-40)^2}{40} + \dfrac{(30-40)^2}{40} + \dfrac{(60-40)^2}{40}$ with 1 degree of freedom
>
> (D) $\chi^2 = \dfrac{(50-35)^2}{35} + \dfrac{(20-35)^2}{35} + \dfrac{(30-45)^2}{45} + \dfrac{(60-45)^2}{45}$ with 1 degree of freedom

数据表（$2\times2$ 列联表）：

| | Underclassman | Upperclassman | Total |
|---|---:|---:|---:|
| Approves of the Cafeteria Food | 50 | 20 | 70 |
| Does Not Approve | 30 | 60 | 90 |
| Total | 80 | 80 | 160 |

![[chi_square_expected_counts_2x2_20261210.png]]

> [!info] 我的答案: C — 错误 | 正确答案: **D**
> 卷面手写 "C"；A、B 的 "4" 处有涂划、C 的 "degrees of freedom" 旁有叉记号——说明我已在 A/B/C 与 D 之间意识到自由度应为 1，只是没检查分母。自由度判断正确，错误**仅**发生在期望频数上。

### 解答

**第 1 步：确认检验类型。**

两个分类变量（年级 2 水平 × 认可度 2 水平）的关联性检验 → 卡方 test of association/independence，统计量 $\chi^2 = \sum \frac{(O-E)^2}{E}$。

**第 2 步：算期望频数——行合计 × 列合计 ÷ 总数。**

| 格子 | 行合计 | 列合计 | 期望频数 $E$ |
|---|---:|---:|---:|
| Approve & Under | 70 | 80 | $70\times80/160 = \mathbf{35}$ |
| Approve & Upper | 70 | 80 | $70\times80/160 = \mathbf{35}$ |
| Not approve & Under | 90 | 80 | $90\times80/160 = \mathbf{45}$ |
| Not approve & Upper | 90 | 80 | $90\times80/160 = \mathbf{45}$ |

直观看：$H_0$（独立）下「认可」的比例是全样本的 $70/160 = 43.75\%$，不是 $50\%$；两列各 80 人，故期望认可人数 $= 80 \times 43.75\% = 35$、期望不认可 $= 80 \times 56.25\% = 45$。行合计 $70 \ne 90$，期望频数**不可能**均匀。

**第 3 步：自由度。**

$$df = (\text{rows}-1)(\text{cols}-1) = (2-1)(2-1) = 1$$

**第 4 步：对号入座。**

分母 $35,35,45,45$ + df $=1$ → **D**。代入数值：$\chi^2 = \frac{225}{35}\times2 + \frac{225}{45}\times2 = 12.86 + 10 = 22.86$（df $=1$ 时远超临界值 $3.84$，结论是「有关联」——合理，因 50/80 vs 20/80 差异悬殊）。

### 数值自洽检验（独立第二把尺）

期望频数的定义性质：**按行、按列加总必须还原边际合计**。

- 正解：$35+35 = 70$ ✓（认可行）、$45+45 = 90$ ✓、$35+45 = 80$ ✓（每列）、$70+90 = 160$ ✓。
- 我的分母：$40+40 = 80 \ne 70$ ✗（认可行对不上）——当场暴露。
- 量纲自洽：若真按均分 $40$，等于强行把「认可的 70 人」和「不认可的 90 人」都当成 80 人，破坏了行合计，与期望频数「保持边际不变」的定义矛盾。

### 四个选项的 $2\times2$ 干扰矩阵

| 选项 | 分母 | df | 诊断 |
|:---:|---|:---:|---|
| A | 40, 40, 40, 40 ✗ | 4 ✗ | 均分陷阱 + df 错 |
| B | 35, 35, 45, 45 ✓ | 4 ✗ | 分母对，df 错（$r\times c$ 不是 $rc-1$ 或 $n-1$） |
| **C** | 40, 40, 40, 40 ✗ | 1 ✓ | **本题陷阱**：df 对，分母错 |
| **D** | 35, 35, 45, 45 ✓ | 1 ✓ | ✓ |

命题人专门造了「自由度正确、期望频数算错」的 C——用来区分「背熟 df 公式」和「真懂期望频数」两档学生。

> [!warning] 陷阱命名：期望频数均分陷阱（Uniform-Split Fallacy）
> 规则：期望频数 $E = \dfrac{\text{行合计}\times\text{列合计}}{\text{总数}}$，由**两个**边际合计共同决定；「列合计对半平分」「总数÷格子数」只有在所有边际恰好相等时才碰巧成立，而本题行合计 $70\ne90$，均匀分布的假设直接违约。
> 防法：①算完立刻把 $E$ 按行、按列加总，对不上边际合计就是错的（本题 $40+40=80\ne70$，一秒识破）；②看到选项里四个分母是同一个数，先警觉——除非边际真均匀，否则这就是均分陷阱的签名。

## 解题决策树

```mermaid
flowchart TD
    A["卡方统计量选择题"] --> B["确认检验类型<br/>两个分类变量 → association/independence"]
    B --> C["算期望频数<br/>E = 行合计 × 列合计 ÷ 总数"]
    C --> D{"E 按行/列加总<br/>还原边际合计？"}
    D -->|"否"| E["重算——多半掉进均分陷阱"]
    D -->|"是"| F["df = (rows−1)(cols−1)"]
    F --> G{"逐项匹配选项"}
    G --> H["分母 ✓ 且 df ✓ → 正确选项"]
```

## 与相关知识点对照

| 概念 | 本题位置 | 易混点 |
|---|---|---|
| 期望频数公式 | 分母 $35/45$ | 不是均分 $40$；必须保边际 |
| 自由度 $(r-1)(c-1)$ | $(2-1)(2-1)=1$ | 2×2 表 df 只有 1，不是 4（$rc-1$）也不是 $n-1$ |
| $H_0$ = 独立/无关联 | 期望频数的来源 | $E$ 是在 $H_0$ 下按边际比例「分配」出来的，不是观测本身 |
| 边际合计守恒 | 自洽检验 | 期望频数行和 = 行合计、列和 = 列合计 |

## 相关链接

- [[Chi-Square_Homogeneity_and_Independence]] — 卡方同质/独立性检验的完整流程与条件
- [[Two-Way_Tables]] — 列联表与边际分布的基础
- [[Unit_8_Chi-Square_Tests]] — 卡方检验单元总览
- [[AP_Statistics_Relative_Frequency]] — 相对频率与边际比例
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 卡方关联性检验的期望频数 = 行合计 × 列合计 ÷ 总数（本题 $35,35,45,45$），df $=(r-1)(c-1)=1$，故选 D——把 $E$ 当成「总数÷格子数」的均分 $40$ 会破坏边际合计，用「行/列加总还原边际」一验即破。
