---
title: AP Statistics Two-Proportion z-Test: Complete Procedure and Observational Study
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-15
---

# AP Statistics Two-Proportion z-Test: Complete Procedure and Observational Study

> [!abstract] 概述
> 两比例 $z$ 检验的**完整自由作答**：研究类型判定 → 假设 → 条件 → 合并比例 → $z$ → $p$ 值 → 结论。计算链全部正确（$z\approx2.14$、双侧 $p\approx0.032<0.05$、拒绝 $H_0$），唯一失分在开头的研究类型：把「只抽样测量壳长」的观察研究误写成 experiment。配套改进：条件清单漏写 10% 条件。

## 0. 方法骨架：研究类型判定 + 检验五步链

| 步骤 | 动作 | 本题取值 |
|---|---|---|
| ① 研究类型 | 有无主动施加处理？无 → 观察研究 | 观察研究 |
| ② 假设 | $H_0:p_D=p_E$；$H_a:p_D\neq p_E$（"significant difference" ⇒ 双侧） | $\alpha=0.05$ |
| ③ 条件 | 随机 + 10% + 大数（检验中用 $\hat p_C$ 查四项） | 全部满足 |
| ④ 统计量 | $\hat p_C \to SE \to z$ | $z\approx2.14$ |
| ⑤ 结论 | 双侧 $p$ 与 $\alpha$ 比较 | $p\approx0.032<0.05$ → 拒绝 $H_0$ |

> [!warning] 先判研究类型，再进检验
> 研究类型不是检验公式的一部分，却是自由作答的**必答项**。判定只看一点：**研究者有没有主动施加处理**。

## 1. 海龟壳长：两比例检验（正确答案：观察研究 + 拒绝 $H_0$）

> [!question] 题目
> A marine biologist investigated whether there is a **significant difference** in the proportions of sea turtles with a shell length greater than 2 feet between Species D and Species E. Both species have populations of **at least 1,000 turtles** each.
>
> The biologist selected a random sample of **40 sea turtles from Species D** and found that **15 turtles** had a shell length greater than 2 feet. Let $p_D$ represent the proportion of sea turtles from Species D with a shell length greater than 2 feet, and $n_D$ represent the sample size of sea turtles from Species D. The biologist also selected a random sample of **60 sea turtles from Species E** and found that **11 turtles** had a shell length greater than 2 feet. Let $p_E$ represent the proportion of sea turtles from Species E with a shell length greater than 2 feet, and $n_E$ represent the sample size of sea turtles from Species E.
>
> **Complete the appropriate inference procedure at the 0.05 level of significance** to determine whether there is a significant difference in the proportions of sea turtles with a shell length greater than 2 feet between Species D and Species E.

> [!info] 我的答案: 计算与结论正确，研究类型误写 experiment | 正确答案: **observational study** + 拒绝 $H_0$
> 错因：只抽样测量、未施加任何处理，却按「实验」作答。

### 解答

**① 研究类型。** 生物学家只做随机抽样与测量，未安排处理 → **观察研究（observational study）**。实验的两个要件（随机分配 + 主动施加处理）缺一不可。

**② 假设。**

$$H_0: p_D = p_E \quad(\text{无差异}), \qquad H_a: p_D \neq p_E \quad(\text{双侧，因题干 "significant difference"})$$

$\alpha = 0.05$。

**③ 条件。**

- 随机样本：题干给定 ✓
- 10% 条件：$10\times40 = 400 \le 1000$；$10\times60 = 600 \le 1000$ ✓
- 大数条件（用合并比例 $\hat p_C = 26/100 = 0.26$）：

| 检查项 | 计算 | $\ge 10$ |
|---|---|---|
| $n_D\cdot\hat p_C$ | $40\times0.26 = 10.4$ | ✓ |
| $n_D\cdot(1-\hat p_C)$ | $40\times0.74 = 29.6$ | ✓ |
| $n_E\cdot\hat p_C$ | $60\times0.26 = 15.6$ | ✓ |
| $n_E\cdot(1-\hat p_C)$ | $60\times0.74 = 44.4$ | ✓ |

**④ 统计量。**

$$\hat p_D = \frac{15}{40} = 0.375, \qquad \hat p_E = \frac{11}{60} = 0.1833$$

$$\hat p_C = \frac{15+11}{40+60} = \frac{26}{100} = 0.26$$

$$SE = \sqrt{0.26\times0.74\times\left(\frac{1}{40}+\frac{1}{60}\right)} = 0.0895$$

$$z = \frac{0.375-0.1833}{0.0895} = 2.14$$

**⑤ $p$ 值与结论。**

$$p = 2\times P(Z>2.14) \approx 0.032 < 0.05 \;\Rightarrow\; \text{拒绝 } H_0$$

有令人信服的证据表明，Species D 与 Species E 中壳长超过 2 英尺的海龟总体比例存在差异。

### 数值自洽检验（独立第二把尺）

- **合并比例的加权直觉**：$\hat p_C$ 必须等于按 $n$ 加权的平均。$\dfrac{0.375\times40 + 0.1833\times60}{100} = \dfrac{15+11}{100} = 0.26$ ✓；样本量大的是 E 组（$60>40$），合并值应偏向 E 的 $0.183$ 而非两比例的简单平均 $0.279$——$0.26$ 符合。
- **$z$ 的量级**：观测差 $0.1917$ 约等于 $2.1$ 个标准误（$0.1917/0.0895$），偏离约 2 个标准差 → 双侧 $p$ 应在 $0.03$ 量级，$0.032$ 吻合 ✓。
- **未合并 $SE$ 对照**：$\sqrt{\dfrac{0.375\times0.625}{40}+\dfrac{0.1833\times0.8167}{60}} = 0.0914$，$z = 0.1917/0.0914 = 2.10$，$p \approx 0.036$——与合并版同档，结论稳健（检验须用合并，此对照只验量级）。

> [!warning] 陷阱命名：观察研究误判为实验（Treatment-Absence Misread）
> 规则：实验 = **随机分配 + 主动施加处理**，两者缺一不可；只抽样、只测量、只问卷，一律是观察研究。
> 防法：下笔前问一句「研究者有没有对对象**动手**（施加处理）？」——没有就是 observational study。题干出现 "investigated whether…" 配 "selected a random sample" 是观察研究的高频措辞。

> [!warning] 配套陷阱：条件清单漏项（10% Condition Omission）
> 规则：两比例检验的三个条件（随机 / 10% / 大数）必须逐条写全；大数条件在检验中用 $\hat p_C$ 查四项。
> 防法：固定默写顺序「随机 → 10% → 大数四项」，再进计算；漏一条即扣条件分。

## 解题决策树

```mermaid
flowchart TD
    A["自由作答：两比例推断"] --> B{"研究者施加处理？"}
    B -->|"否"| C["观察研究 observational"]
    B -->|"是 + 随机分配"| D["实验 experiment"]
    C --> E["H0: p1=p2, Ha: p1≠p2"]
    D --> E
    E --> F["条件：随机 / 10% / 大数 p̂C 四项"]
    F --> G["p̂C = x1+x2 / n1+n2（加权）"]
    G --> H["SE = sqrt(p̂C(1-p̂C)(1/n1+1/n2))"]
    H --> I["z = p̂1-p̂2 / SE"]
    I --> J{"Ha 含 ≠ ?"}
    J -->|"是"| K["p = 单尾 × 2"]
    J -->|"否"| L["p = 单尾"]
    K --> M{"p < α ?"}
    L --> M
    M -->|"是"| N["拒绝 H0"]
    M -->|"否"| O["不拒绝 H0"]
```

## 相关链接

- [[AP_Statistics_Two_Proportion_Test_Pvalue_TwoSided]] — 姊妹题：同一条五步链的 $p$ 值读法（狗公园）
- [[AP_Statistics_Two_Proportion_Z_Test_Pooled]] — 检验合并 vs 区间各算的 SE 选择
- [[AP_Statistics_Experimental_Design_Selection]] — 实验设计三类型与「有无施加处理」判定
- [[Significance_Tests_Proportions]] — 显著性检验四步流程
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 两比例 $z$ 检验自由作答 = 研究类型（无处理 → 观察研究）→ 假设 → 三条件（大数用 $\hat p_C=0.26$ 查四项）→ $z=2.14$ → 双侧 $p\approx0.032<0.05$ 拒绝 $H_0$；本题唯一失分是把观察研究误写成 experiment。
