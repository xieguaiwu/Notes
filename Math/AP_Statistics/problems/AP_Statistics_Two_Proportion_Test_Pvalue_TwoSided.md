---
title: AP Statistics Two-Proportion Test: p-value of a Two-Sided Test
tags:
  - Statistics
  - 方法性
  - 基本原理
created: 2026-12-09
---

# AP Statistics Two-Proportion Test: p-value of a Two-Sided Test

> [!abstract] 概述
> 两比例双侧检验的完整链条：**合并比例 → SE → z → 单尾面积 → ×2**。链上任何一步跳过都会把**中间量**（单尾面积）当成最终答案——本题选项 D 就是链上的中间量 $0.1082$，正确答案 C 是它的两倍 $0.2164$。

## 0. 方法骨架：双侧 p 值的五步链

$$\hat p_c=\frac{x_1+x_2}{n_1+n_2} \;\to\; SE=\sqrt{\hat p_c(1-\hat p_c)\Big(\frac{1}{n_1}+\frac{1}{n_2}\Big)} \;\to\; z=\frac{\hat p_1-\hat p_2}{SE} \;\to\; \text{单尾面积} \;\to\; \boxed{\times 2}$$

最后一步的触发判据只有一个：$H_a$ 里是否含 $\neq$。

## 1. 狗公园：郊区 vs 市区（答案 C）

> [!question] 题目
> **6.** A county manager selected a random sample of 200 residents from a suburban area of the county and a separate random sample of 200 residents from an urban area of the same county. The residents in the samples were asked whether they thought the county should create dog parks where residents can take their dogs to play. From those who were sampled, 41 percent of the suburban residents and 35 percent of the urban residents thought the county should create dog parks.
>
> Let $p_S$ represent the population proportion of suburban residents who think the county should create dog parks, and let $p_U$ represent the population proportion of urban residents who think the county should create dog parks. The county manager will test the following hypotheses.
>
> $$H_0: p_S = p_U \qquad H_a: p_S \neq p_U$$
>
> Assuming the conditions for inference were met, which of the following is closest to the $p$-value of the county manager's test?
>
> (A) 0.4444  (B) 0.2222  (C) 0.2164  (D) 0.1082

> [!info] 我的答案: A — 错误 | 正确答案: **C**
> 错因：计算滑失（$z$ 算成约 0.14）+ 只取单尾，两层错叠加得到 $1-\Phi(0.14)\approx 0.4444$。

### 已知条件

| 组 | $n$ | $\hat p$ | 成功数 $x$ |
|---|---|---|---|
| 郊区 S | 200 | 0.41 | 82 |
| 市区 U | 200 | 0.35 | 70 |

$H_0: p_S = p_U$，$H_a: p_S \neq p_U$（**双侧**）。

### 解答（五步链，每步单独成行）

**第 1 步：合并比例。**

$$\hat p_c = \frac{82+70}{200+200} = \frac{152}{400} = 0.38$$

**第 2 步：标准误。**

$$SE = \sqrt{(0.38)(0.62)\left(\frac{1}{200}+\frac{1}{200}\right)} = \sqrt{0.2356 \times 0.01} = \sqrt{0.002356} = 0.04854$$

**第 3 步：z 统计量。**

$$z = \frac{0.41-0.35}{0.04854} = \frac{0.06}{0.04854} = 1.236$$

**第 4 步：单尾面积。** $P(Z > 1.24) = 1 - 0.8925 = 0.1082$

**第 5 步：双侧翻倍。**

$$p = 2 \times 0.1082 = 0.2164 \quad\Rightarrow\quad \text{(C)}$$

### 数值自洽检验（独立第二把尺）

- **量纲核验**：观测差 0.06 ≈ 1.2 个标准差（$0.06/0.0485$）——不到 1.5 个 SD 的偏离，p 值必然在 0.2 量级（双侧包含两尾），$0.2164$ 与此吻合 ✓
- **结构核验**：$0.1082$ 恰为 $0.2164$ 的一半、$0.4444$ 恰为 $0.2222$ 的两倍——选项矩阵由「单尾/双尾」与「表值/错值」交叉生成，正确答案必须是唯一带 ×2 的链 ✓
- **极限核验**：若样本量翻倍而 $\hat p$ 不变，$SE$ 缩小 $\sqrt{2}$ 倍、$z$ 增大，p 值应变小——方向自洽 ✓

### 四个选项的诊断（示意图替代：干扰项结构表）

| 选项 | 数值 | 来源 | 诊断 |
|---|---|---|---|
| (A) 0.4444 | $\approx 1-\Phi(0.14)$ | $z$ 算错一档 + **单尾** | 两层错叠加（本题我的答案） |
| (B) 0.2222 | 接近 0.2164 | 凑数干扰项 | 数值邻近但不是本链产物 |
| **(C) 0.2164** ✓ | $2 \times 0.1082$ | 完整五步链 | 正确 |
| (D) 0.1082 | $1-\Phi(1.24)$ | 链上第 4 步 | **漏双侧翻倍**，把中间量当答案 |

> [!warning] 陷阱命名：中间量当答案（漏双侧翻倍）
> 规则：$H_a$ 含 $\neq$ 的检验，p 值 = 单尾面积 ×2；查表得到的 $1-\Phi(z)$ 只是链上中间量，直接交卷即错。
> 防法：动笔前把 $H_a$ 的方向写在大号字里（$\neq$ ⇒ 双侧），并在草稿上预留「×2 = ___」的空行——空行没填，题没做完。

> [!warning] 配套陷阱：SE 链条滑失（z 掉档）
> 规则：$z = \dfrac{\hat p_1 - \hat p_2}{SE}$ 的分母是 $\sqrt{0.2356\times 0.01} \approx 0.049$，不是 0.43 量级的数——分母一旦算错一档，$z$ 从 1.24 掉到 0.14，p 值差出 4 倍。
> 防法：算 $z$ 前先估数量级——差 0.06、SE 约 0.05，$z$ 必在 1 上下；$z \approx 0.14$ 说明分母错了 10 倍量级，当场重算。

## 解题决策树

```mermaid
flowchart TD
    A["两比例 p 值题"] --> B["合并 p̂c = (x1+x2)/(n1+n2)"]
    B --> C["SE = sqrt(p̂c(1-p̂c)(1/n1+1/n2))"]
    C --> D["z = 差值 / SE"]
    D --> E["单尾 = 1 - Φ(|z|)"]
    E --> F{"Ha 含 ≠ ？"}
    F -->|"是（双侧）"| G["p = 单尾 × 2"]
    F -->|"否（单侧）"| H["p = 单尾"]
```

## 相关链接

- [[AP_Statistics_Two_Proportion_Z_Test_Pooled]] — 姊妹题：同一检验的统计量选择（检验合并、区间各算）
- [[AP_Statistics_Simulated_Pvalue_Dotplot]] — 单比例 p 值的模拟读法
- [[Significance_Tests_Proportions]] — 显著性检验四步流程
- [[AP_Statistics_MOC]] — AP 统计学知识地图

> [!summary] 一句话收束
> 双侧两比例检验的 p 值走五步链：合并 $0.38$ → $SE=0.0485$ → $z=1.24$ → 单尾 $0.1082$ → **×2 = 0.2164**；$0.1082$ 是中间量不是答案，$0.4444$ 是 z 掉档后又漏翻倍的叠加产物。
