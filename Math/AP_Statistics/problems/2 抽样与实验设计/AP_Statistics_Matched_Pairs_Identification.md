---
title: AP Statistics Matched Pairs Identification — Paired vs Two-Sample
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-15
---

# AP Statistics Matched Pairs Identification — Paired vs Two-Sample

> [!abstract] 概述
> 配对设计的判据是「**每个观测能否找到唯一配对伙伴**」，不是「数据排成几行」。同一批对象测两次（前后测、两种姿势、两种方法）必须配对作差，两样本 t 检验的独立组前提直接违约。两题同犯：Q12 方向对（单尾）设计错，Q13 双尾对、σ 未知排 z 对、$H_0:\mu_d=0$ 都写出来了，仍选了两样本——「符号与方法」的联系未焊死。正确答案：Q12 = C（paired t, $\mu_d>0$）；Q13 = D（matched-pairs t, $\mu_d\neq0$）。

## 1. 游泳剃头实验：选检验与备择假设（答案 C）

> [!question] 题目
> **12.** An amateur men's swimming association is trying to decide whether times in the 100-meter breaststroke will be reduced if the men shave their heads. From the population of swimmers, six were selected at random and agreed to swim two races—one before shaving their heads and one after shaving their heads. The results for each race, with times in seconds, are given in the table below.
>
> | Swimmer | I | II | III | IV | V | VI |
> |---|---|---|---|---|---|---|
> | Time before shaving | 66.2 | 67.5 | 64.3 | 68.0 | 67.2 | 63.9 |
> | Time after shaving | 65.9 | 67.0 | 66.3 | 67.1 | 67.5 | 64.2 |
>
> Let $\mu_1$ represent the population mean of swimming times before shaving and $\mu_2$ represent the population mean of swimming times after shaving. Let $\mu_d$ represent the population mean of the differences, $\bar{x}_1 - \bar{x}_2$. These differences follow a normal distribution. Which of the following would be the most appropriate test and alternative hypothesis to use in testing this theory?
>
> (A) A two-sample t-test with $H_a: \mu_1 > \mu_2$
>
> (B) A two-sample t-test with $H_a: \mu_1 \neq \mu_2$
>
> (C) A paired t-test with $H_a: \mu_d > 0$
>
> (D) A paired t-test with $H_a: \mu_d \neq 0$

> [!info] 我的答案: A — 错误 | 正确答案: **C**
> 卷面手写 $\mu_2 < \mu_1$——方向判断（剃头后更快，单尾）完全正确；错误**仅**发生在设计识别上：把同一批人测两次当成了两个独立样本。

### 解答

**第 1 步：设计识别——找配对伙伴。**

判据：每个观测能否找到**唯一配对伙伴**？泳手 I 的「剃头前 66.2」与「剃头后 65.9」是同一个人的两场成绩，天然成对；6 人共 6 对。同一批对象测两次 → 两组观测**不独立**（游得快的人剃头前后都快，个体差异贯穿两列）。

**第 2 步：写出正确统计量。**

逐人作差 $d_i = x_{1i} - x_{2i}$，对差值做单样本 t 检验：

$$t = \frac{\bar d}{s_d/\sqrt{n_d}}, \qquad n_d = 6,\quad df = 5$$

若误用两样本：个体差异全部灌进标准误，$SE$ 被高估、$|t|$ 被压小、p 值偏大——本该检出的效应检不出来，且方法本身在「独立组」前提上就是错的。

**第 3 步：方向识别——单尾。**

研究问题 "whether times will be **reduced**" 有明确方向。$d = \text{前} - \text{后} > 0 \Leftrightarrow$ 剃头后时间变短（成绩提高），故 $H_a: \mu_d > 0$。

**第 4 步：合并结论。** 配对 + 单尾 → **C**。

### 数值自洽检验（用真实差值验一遍）

| Swimmer | I | II | III | IV | V | VI |
|---|---:|---:|---:|---:|---:|---:|
| $d = $ 前 − 后 | 0.3 | 0.5 | −2.0 | 0.9 | −0.3 | −0.3 |

$$\bar d = \frac{0.3+0.5-2.0+0.9-0.3-0.3}{6} = \frac{-0.9}{6} = -0.15$$

平均差为负 → 剃头后平均反而略慢 0.15 秒，数据**不支持**理论。本题只问检验选型，不问结论；但检验选错（两样本），连「不支持」这个合法结论都算不出来——设计错误比方向错误更上游、更致命。

### 配对判据判定表（示意图替代）

| 数据产生方式 | 配对？ | 正确检验 |
|:---|:---:|:---|
| 同一个体测两次（前后测、两种姿势、两种方法） | ✓ | 配对 t / 单样本 t on $d$ |
| 同一对象的两个部分（同一片叶子的两半） | ✓ | 配对 t |
| 天然成对（双胞胎、配偶、同批样品两份） | ✓ | 配对 t |
| 两组互不相关的对象（随机分组、两个总体） | ✗ | 两样本 t |

```mermaid
flowchart TD
    A["两组数据"] --> B{"每个观测有唯一配对伙伴？"}
    B -->|"是"| C["逐人作差 d"]
    C --> D["单样本 t on d, df = n_d − 1"]
    D --> E{"题干问法有方向？"}
    E -->|"reduced / greater / higher"| F["单尾: μ_d > 0 或 < 0"]
    E -->|"difference / differs"| G["双尾: μ_d ≠ 0"]
    B -->|"否"| H["两样本 t（独立组）"]
```

> [!warning] 陷阱命名：两样本条件反射（Two-Sample Reflex）
> 规则：配对的判据是「数据是否**成对产生**」，不是「表里有几行」也不是「有没有随机」。题面出现「同一批对象测两次」（each person / each specimen / before and after），两样本 t 检验的独立组前提即告违约——哪怕方向判断全对，选型也是零分。
> 防法：①读题第一步问「**每个观测能否找到唯一配对伙伴？**」，在选项出现之前完成判定；②看到 "random"（如随机抽样、抛硬币定顺序）不要自动升级成「两个独立组」——随机化 ≠ 随机分组；③见到 $\mu_d$ 这个符号当场锁定 paired/matched-pairs 选项（我这次在题旁写了 $\mu_d$ 相关记号却仍选了两样本——符号与方法的联系尚未焊死）。

## 2. 坐/站脉搏：选检验与假设（答案 D）

> [!question] 题目
> **13.** From a random sample of 50 people, sitting pulse rates and standing pulse rates were measured for each person. A coin was flipped to determine whether the sitting or the standing pulse rate would be measured first. Let $\mu_{\text{sitting}}$ represent the mean sitting pulse rate in the population, $\mu_{\text{standing}}$ represent the mean standing pulse rate in the population, and $\mu_d$ represent the mean of the differences between the sitting and standing (sitting $-$ standing) pulse rates in the population. Which of the following represents an appropriate test and hypotheses to determine if there is a difference in mean pulse rates between sitting and standing in the population?
>
> (A) A two-sample t-test with $H_0: \mu_{\text{sitting}} = \mu_{\text{standing}}$ and $H_a: \mu_{\text{sitting}} > \mu_{\text{standing}}$
>
> (B) A two-sample t-test with $H_0: \mu_{\text{sitting}} = \mu_{\text{standing}}$ and $H_a: \mu_{\text{sitting}} \neq \mu_{\text{standing}}$
>
> (C) A two-sample z-test with $H_0: \mu_{\text{sitting}} = \mu_{\text{standing}}$ and $H_a: \mu_{\text{sitting}} \neq \mu_{\text{standing}}$
>
> (D) A matched-pairs t-test with $H_0: \mu_d = 0$ and $H_a: \mu_d \neq 0$

> [!info] 我的答案: B — 错误 | 正确答案: **D**
> 卷面手写 "σ unknown"——z 检验已正确排除；双尾也选对了；页面右下角还写出了 $H_0: \mu_d = 0$——恰好是选项 D 的原假设。三步都对，唯独没把「写出 $\mu_d$」和「该选配对检验」焊在一起，仍选了两样本。

### 解答

**第 1 步：设计识别。** "measured **for each person**" 是配对的签名：50 人每人坐、站各测一次，每个观测都有唯一配对伙伴（同一人的坐姿配同一人的站姿）。逐人作差 $d_i = \text{sitting}_i - \text{standing}_i$，对 50 个差值做单样本 t 检验。

**第 2 步：自由度。** $df = n_d - 1 = 49$——不是两样本的 $n_1+n_2-2 = 98$，也不是 z 检验的 $\infty$。

**第 3 步：方向识别。** "is there **a difference**"——没说哪边大，无方向 → 双尾：$H_0: \mu_d = 0$，$H_a: \mu_d \neq 0$。

**第 4 步：合并结论。** 配对 + 双尾 → **D**。

### 核验（抛硬币的逻辑检查）

抛硬币是**随机化测量顺序**：消除「先测的姿势受疲劳/适应影响」的顺序效应，属于配对设计**内部**的随机化；它不是把 50 人**随机分成两组**——每人的两次测量仍属同一对。

| 机制 | 随机化什么 | 产生什么结构 |
|:---|:---|:---|
| 抛硬币定顺序（本题） | 同一人两次测量的先后 | 仍是配对，顺序效应被消除 |
| 随机分组 | 把对象分到两个处理组 | 两独立样本（CRD） |

看到 "random / coin flip" 不等于两组独立样本——先问随机化的是**顺序**还是**分组**。

### 选项 × 两要素判定表（示意图替代）

| 选项 | 设计（配对 vs 两样本） | 方向（单尾 vs 双尾） | 公式家族（t vs z） | 判定 |
|:---:|:---:|:---:|:---:|:---:|
| A | 两样本 ✗ | 单尾 ✗ | t ✓ | ✗ |
| B | 两样本 ✗ | 双尾 ✓ | t ✓ | ✗ 我的答案 |
| C | 两样本 ✗ | 双尾 ✓ | z ✗（σ 未知） | ✗ |
| D | **配对 ✓** | **双尾 ✓** | t ✓ | ✓ |

> [!warning] 同陷阱重现：两样本条件反射（Two-Sample Reflex）
> 规则：与第 1 题同源——成对产生 ≠ 两行数据；本题新增一层：**「随机」出现在题干时先问它随机化的是顺序还是分组**。
> 防法：①"for each person/subject" 直接触发配对判定，先于看选项；②写出 $\mu_d$ 的瞬间就要反问自己「$\mu_d$ 只属于哪种检验？」——符号与方法必须当场挂钩；③双尾/单尾与设计判定**分开检查**，别让答对的那半替答错的另一半买单。

## 与相关知识点对照

| 概念 | 本题位置 | 易混点 |
|---|---|---|
| 配对判据「唯一伙伴」 | 第 1 步 | 几行数据 ≠ 几组；成对产生才是判据 |
| 两样本误用的代价 | 第 2 步 | 个体差异灌进 SE → p 偏大 → 功效崩塌 |
| 单尾触发词 | 第 3 步 | reduced/greater/higher 单尾；difference/differ 双尾 |
| 差值定义定方向 | 第 3 步 | $d = $ 前 − 后，"reduced" ⇔ $d > 0$；d 定义反向则不等号跟着翻 |

## 相关链接

- [[AP_Statistics_Experimental_Design_Selection]] — 配对铁律「一个实验单元一对处理」
- [[AP_Statistics_Paired_T_Pvalue_Direction]] — 配对 t 统计量的分量方向（族 4 姊妹题）
- [[Significance_Tests_Means]] — 均值检验完整流程（含配对 t）
- [[AP_Statistics_Confidence_Interval_Interpretation]] — 配对差区间解释
- [[AP_Formula_Sheet]] — 主公式参考
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 两题同一陷阱：成对产生的数据必须配对作差——剃头前后（Q12，$df=5$，单尾 $\mu_d>0$）与坐/站脉搏（Q13，$df=49$，双尾 $\mu_d\neq0$）都各自有唯一配对伙伴；设计判对之后，方向再跟差值定义与题干问法（reduced → 单尾，difference → 双尾）走——把成对当独立两样本，独立组前提即告违约，方向对也救不回来。
