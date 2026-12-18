---
title: AP Statistics Paired t — Which Change Shrinks the p-value
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-15
---

# AP Statistics Paired t — Which Change Shrinks the p-value

> [!abstract] 概述
> 配对 t 检验里，$t = \dfrac{\bar d}{s_d/\sqrt{n}}$，双侧 p 值随 $|t|$ 增大而单调减小。题目固定 $n$，只允许动分子 $|\bar d|$（信号）和分母 $s_d$（噪声）：信号变大或噪声变小才能压低 p 值。我在「标准差变大」上判断反了方向——把噪声当成了朋友。正确答案 D 是唯一同时「效应变大 + 散布变小」的选项。

## 1. 测角偏差实验：哪种改动使 p 值更小（答案 D）

> [!question] 题目
> **6.** In a physics experiment, two different methods were used to measure the angle of deflection when a subatomic particle collides with a certain material. Ten specimens of the material were used to compare the two methods. For each specimen, the angle of deflection was measured using both methods. The difference between the measured angles was calculated for each specimen. A test of the hypothesis that the population mean difference is zero had a p-value of 0.082.
>
> The hypothesis test described had three components: the number of specimens, the sample standard deviation of the differences, and the magnitude of the sample mean difference.
>
> Compared to the test described, which of the following would have resulted in a smaller p-value?
>
> (A) The number of specimens and the sample standard deviation of the differences remained the same, but the magnitude of the sample mean difference was smaller.
>
> (B) The number of specimens and the magnitude of the sample mean difference remained the same, but the sample standard deviation of the differences was larger.
>
> (C) The number of specimens remained the same, but the magnitude of the sample mean difference was smaller and the sample standard deviation of the difference was larger.
>
> (D) The number of specimens remained the same, but the magnitude of the sample mean difference was larger and the sample standard deviation of the difference was smaller.

题面结构：同一 specimen 两种方法各测一次 → 差值 $d_1,\dots,d_{10}$ → 对 $H_0: \mu_d = 0$ 做配对 t 检验，$n = 10$，观测 $p = 0.082$。

> [!info] 我的答案: B — 错误 | 正确答案: **D**
> 选 B（$s_d$ 变大）说明我把「数据散布大」误读成「证据强」——方向恰好相反。$s_d$ 在统计量的**分母**，变大只会稀释证据。

### 解答

**第 1 步：识别设计，写出统计量。**

每个 specimen 两种方法各测一次 → 配对设计。对差值做单样本 t 检验：

$$t = \frac{\bar d}{s_d/\sqrt{n}}, \qquad df = n - 1 = 9$$

**第 2 步：把「p 更小」翻译成「$|t|$ 更大」。**

df 固定为 9（选项全部保持 $n$ 不变），t 分布不变。双侧 p 值是 $|t|$ 的减函数：$|t|$ 越大，p 越小。所以题目真正在问：**哪种改动使 $|t|$ 变大？**

**第 3 步：拆分量的方向。**

$$|t| \propto \frac{|\bar d|}{s_d} \quad (n \text{ 固定})$$

- $|\bar d|$ = 信号（效应量），在**分子** → 变大 ⇒ $|t|$ 变大 ⇒ p 变小。
- $s_d$ = 噪声（数据散布），在**分母** → 变小 ⇒ $|t|$ 变大 ⇒ p 变小。

**第 4 步：对号入座。**

只有 D 同时做到「信号变大 + 噪声变小」，双重增强，p 必然更小。

### 数值自洽检验（极限第二把尺）

- 若 $s_d \to 0$ 且 $\bar d \neq 0$：$|t| \to \infty$，p $\to 0$ ✓（数据完全一致，差异铁证）。
- 若 $\bar d \to 0$：$t \to 0$，p $\to 1$ ✓（平均差为零，毫无证据，与 $s_d$ 多小无关）。
- 两个极限都指向同一结论：p 只由 $\bar d / s_d$ 的比值驱动，与 B 方向矛盾。

### 选项 × 分量方向矩阵（示意图替代）

| 选项 | $|\bar d|$（信号，分子） | $s_d$（噪声，分母） | $|t|$ | p 值 | 判定 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| A | 变小 ✗ | 不变 | 变小 | 变大 | ✗ |
| B | 不变 | **变大** ✗ | 变小 | 变大 | ✗ 我的答案 |
| C | 变小 ✗ | 变大 ✗ | 变小（双重削弱） | 变大最多 | ✗ |
| D | **变大** ✓ | **变小** ✓ | 变大（双重增强） | 变小 | ✓ |

```mermaid
flowchart TD
    A["smaller p-value?"] --> B["df 固定 → p 是 |t| 的减函数"]
    B --> C["t = d̄ / (s_d/√n)，n 不变"]
    C --> D{"分子 |d̄| 信号"}
    C --> E{"分母 s_d 噪声"}
    D -->|"变大"| F["|t| ↑ → p ↓"]
    D -->|"变小"| G["|t| ↓ → p ↑"]
    E -->|"变小"| F
    E -->|"变大"| G
    F --> H["双重增强 → D"]
```

> [!warning] 陷阱命名：噪声助证陷阱（Noise-Strength Fallacy）
> 规则：$s_d$ 在 $t$ 统计量的分母——散布变大 ⇒ 标准误变大 ⇒ $|t|$ 变小 ⇒ p 变**大**。同样的平均差，落在更散的数据里更可能是运气，证据更弱，不是更强。
> 防法：①把 p 值题先翻译成 $|t|$ 题，再默念口诀「**信号是朋友，噪声是敌人**」——逐项给 $|\bar d|$ 和 $s_d$ 标 ↑/↓，方向反了当场暴露；②见到「standard deviation was larger」直接条件反射「p 变大」，与直觉里的「数据多 = 证据强」划清界限。

## 与相关知识点对照

| 概念 | 本题位置 | 易混点 |
|---|---|---|
| 配对 t 统计量 $\bar d/(s_d/\sqrt n)$ | 第 1 步 | 差值的 $s_d$ 才是分母原料，不是两方法各自的 $s$ |
| p 值 ∝ $|t|$ 减函数 | 第 2 步 | df 固定时才有单调性；选项若动 $n$，df 与 SE 同时变 |
| 信号 / 噪声分工 | 第 3 步 | 效应量在分子、散布在分母——把两者角色记反就选 B |
| 双重增强/削弱 | 第 4 步 | C 是「双重削弱」、D 是「双重增强」，两极端夹出答案 |

## 相关链接

- [[Significance_Tests_Means]] — 均值检验完整流程（含配对 t）
- [[AP_Statistics_Experimental_Design_Selection]] — 配对设计识别铁律「一个实验单元一对处理」
- [[AP_Statistics_Confidence_Interval_Interpretation]] — 配对差区间的解释（同一配对世界观）
- [[AP_Statistics_Two_Proportion_Z_Test_Pooled]] — 族 4 姊妹题：SE 公式结构对号
- [[AP_Formula_Sheet]] — 主公式参考
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 配对 t 检验中 $t = \bar d/(s_d/\sqrt n)$，df 固定时 p 值随 $|t|$ 单调减小——只有「$|\bar d|$ 变大（信号强）」或「$s_d$ 变小（噪声弱）」能压低 p 值，D 双重增强故选 D；把 $s_d$ 变大当增强证据，就是把分母当分子。
