---
title: AP Statistics Two-Proportion z-Test: Pooled vs Unpacked SE
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-09
---

# AP Statistics Two-Proportion z-Test: Pooled vs Unpacked SE

> [!abstract] 概述
> 两比例推断的**检验**与**置信区间**用不同的标准误：检验 $H_0: p_1 = p_2$ 时两样本来自同一总体，必须用**合并比例** $\hat p_c$ 算 SE；置信区间无公共值可合并，用各样本自身的 $\hat p_1,\hat p_2$。本题四个选项恰好把这三种错误各摆一个：不合并（A、B）、合并但不加权（C）。

## 0. 方法骨架：检验 vs 区间的 SE 选择

| 场合 | 分子 | SE 公式 | 理由 |
|---|---|---|---|
| **假设检验** $H_0: p_1 = p_2$ | $\hat p_1 - \hat p_2$ | $\sqrt{\hat p_c(1-\hat p_c)\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}$，$\hat p_c = \dfrac{x_1+x_2}{n_1+n_2}$ | $H_0$ 断言两比例相等 ⇒ 两样本是同一公共 $p$ 的两次观测，用合并估计更准 |
| **置信区间** | $\hat p_1 - \hat p_2$ | $\sqrt{\dfrac{\hat p_1(1-\hat p_1)}{n_1}+\dfrac{\hat p_2(1-\hat p_2)}{n_2}}$ | 区间不假定相等，无公共 $p$ 可合并，各用各的 |

合并比例**必须按样本量加权**（成功数之和 ÷ 样本量之和），不是两个 $\hat p$ 的简单平均。

## 1. 培根消费：选检验统计量（答案 D）

> [!question] 题目
> **2.** In 2011, 17 percent of a random sample of 200 adults in the United States indicated that they consumed at least 3 pounds of bacon that year. In 2016, 25 percent of a random sample of 600 adults in the United States indicated that they consumed at least 3 pounds of bacon that year.
>
> Assuming all conditions for inference are met, which of the following is the most appropriate test statistic to use to investigate whether the proportion of all adults in the United States who consume at least 3 pounds of bacon in 2016 is different from that of 2011?
>
> (A) $z = \dfrac{0.17-0.25}{\sqrt{\dfrac{(0.17)(0.83)}{200}+\dfrac{(0.25)(0.75)}{600}}}$
> (B) $z = \dfrac{0.17-0.25}{\sqrt{\dfrac{(0.17)(0.83)}{600}+\dfrac{(0.25)(0.75)}{200}}}$
> (C) $z = \dfrac{0.17-0.25}{\sqrt{(0.21)(0.79)\left(\dfrac{1}{200}+\dfrac{1}{600}\right)}}$
> (D) $z = \dfrac{0.17-0.25}{\sqrt{(0.23)(0.77)\left(\dfrac{1}{200}+\dfrac{1}{600}\right)}}$

> [!info] 我的答案: A — 错误 | 正确答案: **D**
> 错因：把置信区间的未合并 SE 公式直接搬进了假设检验。

### 已知条件

| 年份 | $n$ | $\hat p$ | 成功数 $x$ |
|---|---|---|---|
| 2011 | 200 | 0.17 | 34 |
| 2016 | 600 | 0.25 | 150 |

题干 "is **different** from" ⇒ 双侧检验：$H_0: p_{2016} = p_{2011}$，$H_a: p_{2016} \neq p_{2011}$。

### 解答

**第 1 步：识别场合。** 假设检验 + $H_0$ 断言两比例相等 ⇒ 必须用合并比例。

**第 2 步：算合并比例（按样本量加权）。**

$$\hat p_c = \frac{x_1 + x_2}{n_1 + n_2} = \frac{34 + 150}{200 + 600} = \frac{184}{800} = 0.23$$

**第 3 步：组装统计量。**

$$z = \frac{0.17 - 0.25}{\sqrt{(0.23)(0.77)\left(\frac{1}{200}+\frac{1}{600}\right)}} \quad\Rightarrow\quad \text{(D)}$$

**数值自洽检验（独立第二把尺）：**

$$SE = \sqrt{0.23 \times 0.77 \times 0.006667} = \sqrt{0.001181} = 0.0344,\qquad z = \frac{-0.08}{0.0344} \approx -2.33$$

$p \approx 0.02$，与「6 个百分点差、合计 $n = 800$」的直觉量级一致 ✓。对照未合并 SE（选项 A）：$\sqrt{0.000706+0.000313} = 0.0319$，$z \approx -2.51$——两条公式数值确实不同，选项设计不是摆设。

### 四个选项的诊断（示意图替代：干扰项结构表）

| 选项 | SE 结构 | 诊断 |
|---|---|---|
| **(A)** ❌ 我选的 | 未合并：$\hat p_1,\hat p_2$ 各配各自 $n$ | **区间公式搬进检验**。置信区间这么做对，检验错 |
| (B) | 未合并 + $n$ 配对颠倒 | 同 A 的错，外加张冠李戴（0.17 配 600） |
| (C) | "合并"成简单平均 $\frac{0.17+0.25}{2}=0.21$ | 想合并但**忘了按样本量加权**；2016 样本大 3 倍，权重应大 3 倍 |
| **(D)** ✓ | 合并 0.23 + $\frac{1}{200}+\frac{1}{600}$ | 正确 |

> [!warning] 陷阱命名：区间公式搬进检验（未合并 SE 进检验）
> 规则：凡 $H_0$ 是「两比例相等」的假设检验，统计量分母必须含合并比例 $\hat p_c$；未合并 SE 只属于置信区间。
> 防法：动笔前先判定场合——题干出现 "test statistic / $H_0$" ⇒ 合并；出现 "confidence interval" ⇒ 不合并。一句口诀：**检验合并、区间各算**。

> [!warning] 配套陷阱：合并忘了加权
> 规则：$\hat p_c = \dfrac{x_1+x_2}{n_1+n_2}$，等价于按 $n$ 加权的 $\hat p$ 平均；$\frac{\hat p_1+\hat p_2}{2}$ 在 $n_1 \neq n_2$ 时必错（本题 $0.21 \neq 0.23$）。
> 防法：合并永远走「成功数之和 ÷ 样本量之和」，不要在比例层面做平均。

## 解题决策树

```mermaid
flowchart TD
    A["两比例推断题"] --> B{"检验还是区间？"}
    B -->|"test statistic / H0"| C["合并：p̂c = (x1+x2)/(n1+n2)<br/>SE = sqrt(p̂c(1-p̂c)(1/n1+1/n2))"]
    B -->|"confidence interval"| D["不合并：SE = sqrt(p̂1(1-p̂1)/n1 + p̂2(1-p̂2)/n2)"]
    C --> E{"题干方向词"}
    E -->|"different"| F["双侧 p 值 = 2 × 单尾"]
    E -->|"higher / less"| G["单尾"]
```

## 相关链接

- [[AP_Statistics_Simulated_Pvalue_Dotplot]] — 单比例检验的模拟版与 p 值门槛
- [[Significance_Tests_Proportions]] — 显著性检验四步流程
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 两比例**检验**（$H_0: p_1=p_2$）的统计量分母用合并比例 $\hat p_c = \frac{x_1+x_2}{n_1+n_2} = 0.23$（加权，非平均）；未合并 SE 是**置信区间**的公式——本题 A 是区间公式误入检验场，C 是合并忘了加权，正确答案 D。
