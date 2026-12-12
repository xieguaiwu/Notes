---
title: AP Statistics Confidence Interval Interpretation
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-12
---

# AP Statistics Confidence Interval Interpretation

> [!abstract] 概述
> 置信区间的**解释题**两连错，根源同一个：置信水平的概率话只许说给「方法」听，不许说给「参数」「个体」「样本均值」听。第 11 题把 95% 说成了样本均值的覆盖率（选 B），第 12 题把 95% 说成了固定参数的概率（选 A）。合起来记一条铁律：**概率属于重复抽样，参数固定无概率；区间内的值 = 合理值（quite likely），区间外 = 不太可能**。

## 0. 方法骨架：四类解释语句的合法性

| 语句类型 | 合法？ | 模板 |
|---|:---:|---|
| 方法覆盖率：约 95% 的区间抓得住 $\mu$ | ✓ | "95% of intervals constructed this way contain the true mean" |
| 置信陈述：We are 95% confident that the true mean is between $L$ and $U$ | ✓ | 参数固定，"confident" 不是概率 |
| 个体覆盖率：约 95% 的**个体值**落在区间内 | ✗ | 区间估的是 $\mu$，不是总体分布的分位点 |
| 参数概率化：$\mu$ 有 95% 的概率落在区间内 / $\mu_A>\mu_B$ with probability 0.95 | ✗ | 参数是固定常数，无概率可言 |

---

## 1. 农场规模：95% 置信水平的正确解释（答案 C）

> [!question] 题目
> **11.** An agricultural engineer selected a random sample of 30 farms in a country to construct a 95% confidence interval for the mean size, in acres, of farms in the country. The resulting interval was (367, 558). Which of the following is a correct interpretation of the 95% confidence level?
>
> (A) Approximately 95% of all farm sizes in the country are between 367 acres and 558 acres.
>
> (B) Approximately 95% of all random samples of size 30 from the population will produce a sample mean farm size between 367 acres and 558 acres.
>
> (C) Approximately 95% of all random samples of size 30 from the population will produce intervals that contain the true mean farm size, in acres, from the country.
>
> (D) Approximately 95% of all random samples of size 30 from the population will produce intervals that contain the sample mean farm size, in acres, from the country.

![[ci_interpretation_repeat_sampling_20261212.png]]

> [!info] 我的答案: B — 错误 | 正确答案: **C**
> 错因：把置信水平的作用对象从「区间抓没抓住 $\mu$」错位到「样本均值落没落在区间里」。

### 解答

**第 1 步：置信水平描述的是「方法」的长期成功率。**

95% confidence level 的定义：同一总体反复抽 $n=30$ 的随机样本，每次都按同一方法构造 95% 区间，则**约 95% 的区间会覆盖真实均值 $\mu$**。主语是「区间」，宾语是「true mean」——这正是 (C)。

**第 2 步：逐项排除。**

| 选项 | 陈述对象 | 诊断 |
|:---:|---|---|
| (A) | 95% 的**农场个体**落在 (367, 558) | ✗ 区间估的是均值 $\mu$；个体值的 95% 范围要用 $\bar{x}\pm z s$ 型的分布分位，与置信区间是两回事 |
| (B) ❌ 我选的 | 95% 的**样本均值**落在 (367, 558) | ✗ 张冠李戴：$\bar{x}$ 的分布由总体与 $n$ 决定，跟「这一个区间」的边界没有这种对应；且把「区间的性质」说成了「均值的性质」 |
| (C) ✓ | 95% 的**区间**包含 true mean | ✓ 方法覆盖率的正确定义 |
| (D) | 95% 的区间包含**各自的 sample mean** | ✗ 每个区间的中心就是它自己的 $\bar{x}$，所以这个比例是 **100%**，不是 95% |

**第 3 步：数值自洽检验（中心 = $\bar{x}$ 这把尺）。**

区间 (367, 558) 的中心 $\dfrac{367+558}{2} = 462.5$ 就是这次抽到的 $\bar{x}$，半宽 $95.75 = t^* \cdot SE$。由此立刻看出两件事：

1. (D) 必然为 100%——区间永远以自己的 $\bar{x}$ 为中心，「抓不抓得住自己的 $\bar{x}$」根本不构成 95% 的说法；
2. (B) 的说法等于要求「95% 的重抽样本均值恰好都落在这个特定区间的边界内」，但**这个区间的边界本身随样本而变**，把随机的边界当成固定的尺，逻辑上就不成立。

> [!warning] 陷阱命名：覆盖对象错位（Coverage-Object Mismatch）
> 规则：置信水平 95% 只描述「区间覆盖**总体参数** $\mu$ 的长期比例」；个体值、样本均值、样本比例都**不是**它覆盖的对象。
> 防法：解释句先找主语宾语——「95% 的什么、包含什么」。主语必须是 intervals（方法产物），宾语必须是 true parameter；出现 individuals / sample mean 作宾语，直接判错。

---

## 2. 阅读项目：配对差置信区间的正确解释（答案 D）

> [!question] 题目
> **12.** Ten students were randomly selected from a high school to take part in a program designed to raise their reading comprehension. Each student took a test before and after completing the program. The mean of the differences between the score after the program and the score before the program is 16. It was decided that all students in the school would take part in this program during the next school year. Let $\mu_A$ denote the mean score after the program and $\mu_B$ denote the mean score before the program for all students in the school. The 95 percent confidence interval estimate of the true mean difference for all students in the school is (9, 23). Which of the following statements is a correct interpretation of this confidence interval?
>
> (A) $\mu_A > \mu_B$ with probability 0.95.
>
> (B) $\mu_A < \mu_B$ with probability 0.95.
>
> (C) For any $\mu_A$ and $\mu_B$ with $(\mu_A - \mu_B) \ge 14$, the sample result is quite likely.
>
> (D) For any $\mu_A$ and $\mu_B$ with $9 < (\mu_A - \mu_B) < 23$, the sample result is quite likely.

![[ci_interpretation_plausible_values_20261212.png]]

> [!info] 我的答案: A — 错误 | 正确答案: **D**（旁注手写 "$\mu_A > \mu_B$"）
> 错因：方向判断（$\mu_A>\mu_B$）是对的，但 A 用**概率语言描述固定参数**，表述本身不合法；且没意识到「区间内的值 = 合理值」才是解释的正宗写法。

### 解答

**第 1 步：先确定方向结论（这步我没错）。**

区间 $(9, 23)$ 整体在 0 右侧，$0$ 不在区间内 ⇒ 有置信证据支持 $\mu_A - \mu_B > 0$，即 $\mu_A > \mu_B$。方向正确，但**这只是解释的一半**。

**第 2 步：A 为什么不合法——参数固定，无概率可言。**

$\mu_A$、$\mu_B$ 是全校学生的固定总体参数，一旦确定就不再随机。对固定常数谈「with probability 0.95」在统计上不成立：重复抽样时变的**不是参数**，而是区间。概率 95% 属于「构造区间的方法」，不属于参数本身。A、B 同罪（B 还方向反了）。

**第 3 步：D 为什么对——区间内的值都是合理值。**

置信区间的另一种等价读法：凡是落在 $(9, 23)$ 内的 $\mu_A-\mu_B$ 取值，都能让观测到的样本结果（$\bar d = 16$）显得「quite likely」；区间外的值则让 $\bar d=16$ 显得不太可能。这正是 (D)。

**第 4 步：C 为什么错——条件边界越过了区间。**

C 的条件是 $\mu_A-\mu_B \ge 14$，它**包含区间外的值**：比如 $\mu_A-\mu_B = 30$ 满足 $\ge 14$，但若真实差异是 30，观测到 $\bar d = 16$ 会非常离谱，谈不上 quite likely。C 与 D 的分界就在于：C 的集合「$[14,\infty)$」伸出区间右侧，D 严格限制在 $(9,23)$ 内部。注意 14 这个数在区间**内**——命题人故意选一个「看似在区间附近」的阈值来掩盖集合越界。

**数值自洽检验（选项设计的对称性）。**

若把 C 的条件改成 $(9 < \mu_A-\mu_B < 23)$ 就变成 D——C 的错只可能出在「$\ge 14$ 让集合包含 $[23,\infty)$」这一处；而 14 在区间内、与中心 16 相距仅 2，选项设计正好检验「看集合、不看中心」的习惯。✓

### 四个选项的诊断

| 选项 | 表述类型 | 诊断 |
|:---:|---|---|
| (A) ❌ 我选的 | 固定参数 + 概率 | ✗ 参数概率化，不合法；方向对但表述非法 |
| (B) | 固定参数 + 概率 | ✗ 同 A，且方向反 |
| (C) | 合理值读法 | ✗ 条件 $\ge 14$ 包含区间外的值（如 30），那些值下样本结果**不** likely |
| (D) ✓ | 合理值读法 | ✓ 严格限制在区间 $(9,23)$ 内部的值都合理 |

> [!warning] 陷阱命名：固定参数概率化（Parameter Probability Fallacy）
> 规则：$\mu$、$\mu_A-\mu_B$、$p$ 等总体参数是固定常数，永远不能带 "with probability 0.95"；95% 属于构造区间的方法，参数在不在区间内是已定的事实。
> 防法：看见「参数 + with probability」直接判错；合法替换词是 "We are 95% confident that…" 或「区间内的值都是 plausible / quite likely」。

> [!warning] 配套陷阱：条件集合越界（C 型干扰项）
> 规则：「quite likely」的集合必须**完全落在置信区间内部**；干扰项常用「区间附近」的阈值（本题 14）做不等号方向，让集合偷偷吞下区间外的大值。
> 防法：把选项条件的集合画在数轴上，与区间求交——交不全等（有越界部分）即排除。

## 解题决策树

```mermaid
flowchart TD
    A["置信区间解释题"] --> B{"问的是 confidence level<br/>还是区间本身的含义？"}
    B -->|"confidence level"| C["找方法覆盖率句<br/>95% of intervals contain the true mean"]
    C --> D{"主语宾语检查"}
    D -->|"intervals + true mean"| E["✓ 正确"]
    D -->|"individuals / sample mean"| F["✗ 覆盖对象错位"]
    B -->|"interval (L,U) 含义"| G["先看 0 在不在区间内<br/>定方向结论"]
    G --> H{"选项话术"}
    H -->|"参数 + with probability"| I["✗ 固定参数概率化"]
    H -->|"quite likely 集合"| J{"集合 ⊆ (L,U)？"}
    J -->|"完全在内部"| K["✓ 合理值读法"]
    J -->|"越界"| L["✗ 条件集合越界"]
```

## 与相关知识点对照

| 概念 | 本组两题的位置 | 易混点 |
|---|---|---|
| 置信水平 = 方法覆盖率 | 第 11 题 (C) | 不是个体覆盖率、不是样本均值覆盖率 |
| 参数固定无概率 | 第 12 题 (A)(B) | 「We are 95% confident」≠「95% probability」 |
| 区间内 = 合理值 | 第 12 题 (D) | 合理值集合必须完全落在区间内部 |
| 区间方向推断 | 第 12 题 $\mu_A>\mu_B$ | 区间不含 0 ⇒ 方向有据，但方向结论 ≠ 完整解释 |
| 区间中心 = $\bar{x}$ | 第 11 题 (D) 的 100% | 区间永远抓得住自己的 $\bar{x}$，谈不上 95% |

## 相关链接

- [[Confidence_Intervals_Means]] — 均值置信区间的构造与条件
- [[Sampling_Distribution_Means]] — 样本均值分布：置信水平长期成功率的理论来源
- [[Matched_Pairs_T_Test]] — 配对设计（第 12 题的 before/after 结构）
- [[AP_Statistics_Two_Proportion_Z_Test_Pooled]] — 检验与区间用不同 SE 的姊妹篇
- [[Unit_7_Inference_for_Means]] — 均值推断单元总览
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 置信区间的概率话只许说给「方法」：约 95% 的区间抓得住真参数（11 选 C）；解释单个区间时，参数固定无概率（12 的 A 非法），正确读法是「区间内的参数值都让样本结果 quite likely」（12 选 D），且「quite likely」的集合必须完整落在区间内。
