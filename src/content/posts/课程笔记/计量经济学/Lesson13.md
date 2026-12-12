---
title: Econometrics-Lesson13：模型设定偏误检验与序列相关性
published: 2026-12-08
description: RESET检验、序列相关性、DW检验、BG检验、GLS、广义差分法与Newey-West标准误
tags: [计量经济学]
category: 课程笔记
draft: false
---

## 课程通知

**大作业（录音 02:28:05—02:28:34）**

- 上一次课已经布置大作业，本次再次提醒：下下周前完成（按12月8日课堂表述，指12月21日所在周之前，准确提交时刻需以课程通知为准）。
- 每位同学独立完成，使用真实数据。
- 回归结果不显著也可以，如实报告；不能为追求显著性编造数据。

课后答疑：实验报告应展示中间过程；选题可以围绕经济增长或企业利润率等，数据可以是单个地区的多年时间序列，也可以是同一时期不同企业的截面数据。应根据研究问题与已学方法选择合适的数据。此为答疑建议，并非统一规定的选题。

---

## 概述

本节课的核心：

> 先检查模型有没有设定错，再检查随机误差项在时间上有没有相互联系；如果存在序列相关，要进一步选择合适的估计或统计推断方法。

- §4.4：模型设定偏误的检验（续）。
- §5.1：时间序列模型的序列相关性。

## 目录

- [上节课回顾：内生性](#上节课回顾内生性)
- [模型设定偏误的检验](#模型设定偏误的检验)
- [一、序列相关性概念](#一序列相关性概念)
- [二、实际经济问题中的序列相关性](#二实际经济问题中的序列相关性)
- [三、序列相关性的后果](#三序列相关性的后果)
- [四、序列相关性的检验](#四序列相关性的检验)
- [五、序列相关的补救](#五序列相关的补救)
- [六、虚假序列相关问题](#六虚假序列相关问题)
- [七、案例：中国居民消费总量模型](#七案例中国居民消费总量模型)
- [总结](#总结)

---

## 上节课回顾：内生性

如果解释变量与随机误差项相关，即 $\operatorname{Cov}(X_j,\mu)\ne 0$，便出现内生性问题。

老师复习了互为因果（含联立方程）、遗漏变量、测量误差以及样本选择偏误。时间序列中还应区分同期相关与跨期相关；跨期相关是否影响一致性，需要结合外生性、平稳性和大样本条件判断。

典型例子：

- 需求函数中的价格由供给与需求共同决定，价格与需求冲击可能相关。
- 遗漏的变量进入误差项，若它同时与保留的解释变量相关，就产生遗漏变量偏误。

内生性通常使 OLS 有偏且不一致，增大样本量不能自动解决同期内生性。工具变量法利用与内生解释变量相关、且满足外生性与排除限制的工具变量进行估计；2SLS 是常见实现方式。内生性检验与过度识别检验分别针对解释变量的外生性与额外工具变量的有效性限制，后者不能证明全部工具变量必然有效。

---

## 模型设定偏误的检验

### RESET 检验（Regression Specification Error Test）

对应教材 §4.4 第三部分（教材第141页起）。

模型可能遗漏重要解释变量，也可能把本来非线性的函数关系设为线性。RESET 利用原模型的拟合值的高次幂充当可能遗漏的非线性成分的代理。

原模型：

$$
Y_i=\beta_0+\beta_1X_{i1}+\cdots+\beta_kX_{ik}+\mu_i
$$

步骤：

1. OLS 估计原模型，保存残差平方和 $RSS_R$、拟合值 $\hat Y_i$。
2. 根据残差图或检验设定，加入拟合值的平方、立方等。
3. 估计扩展模型并检验新增项是否联合显著。

例如加入三个高次项：

$$
Y_i=\beta_0+\sum_{j=1}^{k}\beta_jX_{ij}+\gamma_2\hat Y_i^2+\gamma_3\hat Y_i^3+\gamma_4\hat Y_i^4+v_i
$$

$$
H_0:\gamma_2=\gamma_3=\gamma_4=0
$$

设新增变量数为 $q$，扩展模型共有 $m$ 个参数（含截距），则在经典检验条件下：

$$
F=\frac{(RSS_R-RSS_U)/q}{RSS_U/(n-m)}
$$

- 拒绝原假设：模型存在设定偏误的证据。
- 不拒绝原假设：本次检验未发现显著的设定偏误。

为什么用拟合值的平方？以两个解释变量为例：

$$
\hat Y_i^2=(\hat\beta_0+\hat\beta_1X_{i1}+\hat\beta_2X_{i2})^2
$$

展开后包含原变量的平方及交互项。因此只引入一个拟合值平方，就可以间接检验一组非线性组合是否具有额外解释力。

**注意：** RESET 无法指出具体漏掉哪个变量，也无法证明模型完全正确。拟合值的原始一次项与原解释变量完全共线，所以扩展模型使用高次项。

### 例：双对数生产函数

课件第4页，数据 `p77.dta`，样本量39。

$$
\ln Y_i=\beta_0+\beta_1\ln K_i+\beta_2\ln L_i+\mu_i
$$

加入 $(\widehat{\ln Y_i})^2$ 后：

![双对数模型RESET检验](/images/econometrics/lesson13/slide_04.jpg)

$$
\widehat{\ln Y_i}=1.647501+0.6427331\ln K_i+0.2821924\ln L_i+0.0069754(\widehat{\ln Y_i}^{\,R})^2
$$

其中上式右侧带上标 $R$ 的拟合值来自原模型。

扩展模型 $RSS_U=4.37165714$，残差自由度35。课件手算得到 $F=0.2321$、$p=0.633$。

在5%显著性水平下，不拒绝新增项系数为0的原假设。

```stata
use p77.dta, clear
gen lny = log(y)
gen lnk = log(k)
gen lnl = log(l)
reg lny lnk lnl
scalar rss1 = e(rss)
predict lny_hat, xb
gen lny_hat2 = lny_hat^2
reg lny lnk lnl lny_hat2
scalar rss2 = e(rss)
scalar df_r2 = e(df_r)
scalar f = ((rss1-rss2)/1)/(rss2/df_r2)
scalar p_f = Ftail(1,df_r2,f)
display f
display p_f
test lny_hat2
qui reg lny lnk lnl
linktest
estat ovtest
```

三个方法的区别：

| 方法 | 检验内容 | 课件结果 |
| --- | --- | --- |
| 手动 RESET / `test` | 原变量加拟合值平方 | F=0.2321，p=0.633 |
| `linktest` | 用拟合值 `_hat` 与平方 `_hatsq` 回归原因变量 | 平方项 p=0.630 |
| `estat ovtest` | 默认加入拟合值二、三、四次幂并联合检验 | F(3,33)=1.78，p=0.1709 |

`linktest` 的辅助模型与手动扩展模型的解释变量集合不同，所以数值可以略有差别。

### 例：单边对数生产函数

$$
\ln Y_i=\beta_0+\beta_1K_i+\beta_2L_i+\mu_i
$$

![单边对数模型Ramsey检验](/images/econometrics/lesson13/slide_06.jpg)

| 检验 | 结果 |
| --- | --- |
| 新增拟合值平方 | F(1,35)=15.26，p=0.0004 |
| linktest 的平方项 | p=0.001 |
| 新增二、三、四次幂联合检验 | F(3,33)=12.51，p显示为0.0000 |

均在5%水平拒绝原假设。与双对数模型相比，单边对数形式存在更明确的设定偏误证据。

```stata
reg lny k l
predict lny1_hat, xb
gen lny1_hat2 = lny1_hat^2
gen lny1_hat3 = lny1_hat^3
gen lny1_hat4 = lny1_hat^4
reg lny k l lny1_hat2
test lny1_hat2
qui reg lny k l
linktest
qui reg lny k l
estat ovtest
qui reg lny k l lny1_hat2 lny1_hat3 lny1_hat4
test lny1_hat2 lny1_hat3 lny1_hat4
```

软件显示 p=0.0000 是四舍五入后的显示结果。

---

## 一、序列相关性概念

对应教材 §5.1（第150页起）。

### 定义

对于时间序列模型：

$$
Y_t=\beta_0+\beta_1X_{t1}+\cdots+\beta_kX_{tk}+\mu_t,\quad t=1,\ldots,T
$$

经典假设要求不同观测的误差项互不相关：

$$
\operatorname{Cov}(\mu_i,\mu_j)=0,\quad i\ne j
$$

若存在某对不同的观测使协方差不为0，则存在**序列相关性（Serial Correlation / Autocorrelation）**。

- 时间序列数据：时间上的自相关。
- 截面数据：若相关性由空间关系产生，称空间自相关（Spatial Autocorrelation）。

序列相关讨论的是**误差项之间的关系**，与解释变量之间的多重共线性、解释变量与误差项之间的内生性应区分。

### 矩阵形式

假设仍满足同方差性：

$$
\operatorname{Var}(\boldsymbol\mu)=\sigma^2\Omega\ne\sigma^2I
$$

![随机误差项协方差矩阵](/images/econometrics/lesson13/slide_09.jpg)

同方差意味着对角元素相等；序列相关意味着至少部分非对角元素非零。

### 一阶自相关 AR(1)

$$
\mu_t=\rho\mu_{t-1}+\varepsilon_t,\quad |\rho|<1
$$

其中 $\rho$ 为一阶自相关系数，$\varepsilon_t$ 为白噪声：

$$
E(\varepsilon_t)=0,\quad \operatorname{Var}(\varepsilon_t)=\sigma_\varepsilon^2
$$

$$
\operatorname{Cov}(\varepsilon_t,\varepsilon_{t-s})=0,\quad s\ne0
$$

- $\rho>0$：误差容易延续上期的方向，正自相关。
- $\rho<0$：误差容易在正负之间交替，负自相关。
- $\rho=0$：在该 AR(1) 设定下没有自相关。

直观例子（补充）：若 $\rho=0.8$，上期误差为10，本期新冲击为2，则本期误差为10；如果下一期新冲击为0，则下一期误差为8。一次冲击会逐步衰减。

### AR(1) 的方差和协方差

在平稳初始化且新冲击与过去误差不相关的条件下：

$$
\operatorname{Var}(\mu_t)=\rho^2\operatorname{Var}(\mu_{t-1})+\sigma_\varepsilon^2
$$

利用平稳性，两期方差相同，解得：

$$
\sigma_\mu^2=\frac{\sigma_\varepsilon^2}{1-\rho^2}
$$

进一步：

$$
\operatorname{Cov}(\mu_t,\mu_{t-s})=\rho^s\sigma_\mu^2,\quad s\geq 0
$$

$$
\operatorname{Var}(\boldsymbol\mu)=\frac{\sigma_\varepsilon^2}{1-\rho^2}
\begin{pmatrix}
1&\rho&\cdots&\rho^{T-1}\\
\rho&1&\cdots&\rho^{T-2}\\
\vdots&\vdots&\ddots&\vdots\\
\rho^{T-1}&\rho^{T-2}&\cdots&1
\end{pmatrix}
$$

![一阶自相关模型与协方差矩阵](/images/econometrics/lesson13/slide_10.jpg)

**易错点：** AR(1) 中的一阶指误差的直接递推只包含上一期；更远期仍可能通过递推形成相关。例如二阶自协方差为 $\rho^2\sigma_\mu^2$。因此不能将课件中的“仅存在相邻期相关”理解为所有高阶自协方差均为零。

一般的 AR(p) 模型为：

$$
\mu_t=\rho_1\mu_{t-1}+\cdots+\rho_p\mu_{t-p}+\varepsilon_t
$$

其平稳性需要额外满足特征根条件。

---

## 二、实际经济问题中的序列相关性

### 1. 经济变量固有的惯性

绝对收入假设下的居民消费函数：

$$
C_t=\beta_0+\beta_1Y_t+\mu_t
$$

消费习惯具有持续性，如果模型仅考虑当期收入，消费习惯的持续影响就可能留在误差项中，形成正自相关。

![经济变量固有的惯性](/images/econometrics/lesson13/slide_11.jpg)

### 2. 模型设定偏误

**遗漏变量：**

真实模型：

$$
Y_t=\beta_0+\beta_1X_{t1}+\beta_2X_{t2}+\beta_3X_{t3}+\mu_t
$$

错误设定：

$$
Y_t=\beta_0+\beta_1X_{t1}+\beta_2X_{t2}+v_t
$$

$$
v_t=\beta_3X_{t3}+\mu_t
$$

如果被遗漏的变量本身有序列相关性，就可能传递给新的误差项。

![遗漏变量造成序列相关](/images/econometrics/lesson13/slide_12.jpg)

**函数形式错误：**

真实边际成本函数：

$$
Y_t=\beta_0+\beta_1X_t+\beta_2X_t^2+\mu_t
$$

若仅拟合直线，则 $v_t=\beta_2X_t^2+\mu_t$。产出的平方若有持续的时间变化，残差也可能出现系统性变化。

![错误的函数形式](/images/econometrics/lesson13/slide_13.jpg)

### 3. 数据的“编造”

这里指用已有数据通过平均、插值等方法生成新观测，并非指允许伪造数据。

例如用季度数据的简单平均值生成月度数据，会削弱月度变化；两时间点之间的插值也可能使相邻观测产生机械联系，进而导致误差项相关。

![数据加工引起的序列相关](/images/econometrics/lesson13/slide_14.jpg)

---

## 三、序列相关性的后果

在严格外生性等其他条件仍成立时：

- OLS 仍无偏；在适当大样本条件下仍一致。
- OLS 通常不再有效（失去最小方差性及通常的渐近有效性）。
- 传统标准误的计算不正确，t 检验、F 检验及置信区间可能失真。
- 预测区间可能不准确，忽略可预测的误差动态也可能降低预测精度。

### 为什么方差发生变化？

一元回归中令 $x_t=X_t-\bar X$，则：

$$
\hat\beta_1=\beta_1+\sum_{t=1}^{T}a_t\mu_t,\quad a_t=\frac{x_t}{\sum_{j=1}^{T}x_j^2}
$$

在误差互不相关时：

$$
\operatorname{Var}(\hat\beta_1\mid X)=\frac{\sigma_\mu^2}{\sum_{t=1}^{T}x_t^2}
$$

若误差服从平稳 AR(1)：

$$
\operatorname{Var}(\hat\beta_1\mid X)=\frac{\sigma_\mu^2}{\sum_{t=1}^{T}x_t^2}+\frac{2\sigma_\mu^2}{(\sum_{t=1}^{T}x_t^2)^2}\sum_{s=1}^{T-1}\rho^s\sum_{t=1}^{T-s}x_tx_{t+s}
$$

第二项就是经典公式忽略的跨期协方差贡献。

![一元回归一阶自相关时的方差推导](/images/econometrics/lesson13/slide_16.jpg)

矩阵形式：

$$
\operatorname{Var}(\hat{\boldsymbol\beta}_{OLS}\mid X)=\sigma^2(X'X)^{-1}X'\Omega X(X'X)^{-1}
$$

只有当 $\Omega=I$ 时，才恢复经典的 $\sigma^2(X'X)^{-1}$。

正自相关时，若解释变量也具有正的时间持续性，传统标准误常被低估，显著性可能被夸大；但方向并非在所有设计下都相同。

**与异方差性对比：** 两者都破坏误差协方差矩阵的球形性。异方差改变对角元素，序列相关改变非对角元素。若存在内生性或非平稳伪回归，则不能继续保证 OLS 一致性。

---

## 四、序列相关性的检验

基本思路：真实误差 $\mu_t$ 不可直接观测，先用 OLS 得到残差 $e_t=Y_t-\hat Y_t$，再观察、检验残差之间的时间相关性。

### 1. 图示法

两种图：

- 横轴为时间 $t$、纵轴为残差 $e_t$：观察是否长时间位于零线同一侧或频繁交替。
- 横轴为滞后一期残差 $e_{t-1}$、纵轴为当期残差 $e_t$：观察散点是否有正斜率或负斜率趋势。

![正自相关与负自相关图示](/images/econometrics/lesson13/slide_18.jpg)

课件消费与收入数据例子：

![消费收入模型残差时间图](/images/econometrics/lesson13/slide_19.jpg)

可以看到残差连续多期偏正或偏负，提示正自相关。

```stata
use consumption.dta, clear
tsset t
reg lconsumption lincome
predict e, residuals
twoway (scatter e t) (line e t), yline(0, lp(dash) lc(blue)) legend(off)
graph save consumption.gph, replace
```

图示法只能提供初步线索，不能代替正式检验。

### 2. 回归检验法

以残差为被解释变量，滞后残差为解释变量：

$$
e_t=\rho e_{t-1}+\varepsilon_t
$$

或：

$$
e_t=\rho_1e_{t-1}+\rho_2e_{t-2}+\varepsilon_t
$$

也可以尝试其他合理函数形式，如滞后残差的平方。若相关项显著，说明有序列依赖的线索，并可以帮助识别相关形式。

![回归检验法](/images/econometrics/lesson13/slide_20.jpg)

注意残差是估计出来的，简单残差回归的常规显著性检验并非普遍有效；正式推断优先使用后面的 BG 检验。

### 3. 杜宾—瓦森检验（Durbin-Watson，DW）

课件列出的适用条件：

- 解释变量严格外生。
- 随机误差项为一阶自回归形式。
- 回归不含滞后被解释变量。
- 回归含截距项。

![DW检验适用条件](/images/econometrics/lesson13/slide_21.jpg)

原假设：

$$
H_0:\rho=0
$$

统计量：

$$
DW=\frac{\sum_{t=2}^{T}(e_t-e_{t-1})^2}{\sum_{t=1}^{T}e_t^2}
$$

将分子展开：

$$
DW=\frac{\sum_{t=2}^{T}e_t^2+\sum_{t=2}^{T}e_{t-1}^2-2\sum_{t=2}^{T}e_te_{t-1}}{\sum_{t=1}^{T}e_t^2}
$$

当样本较大且首尾残差的影响较小：

$$
DW\approx 2(1-\hat\rho)
$$

![DW统计量与一阶自相关系数的关系](/images/econometrics/lesson13/slide_24.jpg)

- 完全正相关的极限：DW 接近0。
- 无一阶相关：DW 接近2。
- 完全负相关的极限：DW 接近4。

**正式判断：** 给定显著性水平，按样本量及解释变量个数查出下界 $d_L$ 和上界 $d_U$（注意所用表格是否计入截距）。

| DW 所处区间 | 判定 |
| --- | --- |
| $0<DW<d_L$ | 正自相关 |
| $d_L\le DW\le d_U$ | 无法确定 |
| $d_U<DW<4-d_U$ | 不拒绝无一阶自相关 |
| $4-d_U\le DW\le4-d_L$ | 无法确定 |
| $4-d_L<DW<4$ | 负自相关 |

![DW检验五个判断区间](/images/econometrics/lesson13/slide_23.jpg)

DW 的精确分布依赖解释变量矩阵，因而使用上下界。老师强调 DW 更适合作为辅助判断，正式检验重点掌握 BG。

### 4. 拉格朗日乘数检验（LM / BG）

Breusch-Godfrey 检验可检验高阶序列相关，也适用于满足相应外生性条件、含滞后被解释变量的动态回归。

假设原模型误差存在 AR(p)：

$$
\mu_t=\rho_1\mu_{t-1}+\cdots+\rho_p\mu_{t-p}+\varepsilon_t
$$

$$
H_0:\rho_1=\cdots=\rho_p=0
$$

步骤：

1. OLS 估计原模型，取得残差 $e_t$。
2. 将残差对原模型的全部解释变量和前 p 阶滞后残差做辅助回归。
3. 取得辅助回归的决定系数 $R^2$。
4. 构造 LM 统计量并与卡方临界值比较。

$$
e_t=\alpha_0+\sum_{j=1}^{k}\alpha_jX_{tj}+\rho_1e_{t-1}+\cdots+\rho_pe_{t-p}+v_t
$$

$$
LM=nR^2\overset{a}{\sim}\chi^2(p)
$$

其中 $n$ 是辅助回归有效样本量，若将初始缺失的滞后残差设为0则可保留原样本量。课件采用 Davidson-MacKinnon 的初始残差置零说明。

![BG检验的辅助回归与LM统计量](/images/econometrics/lesson13/slide_26.jpg)

为什么仍加入原解释变量？因为应控制原回归中的解释变量，检验滞后残差所提供的额外解释力。

**阶数判断：** 可以从一阶、二阶逐步检验；二阶联合检验显著只说明前两阶至少存在一项相关，不能单凭该结果断言恰好存在二阶相关。可进一步考察新增滞后项、残差图与理论设定。

```stata
reg y x
estat bgodfrey, lags(1)
estat bgodfrey, lags(2)
```

若希望使用手动辅助回归：

```stata
reg y x
predict e, residuals
reg e x L.e L2.e
```

手动回归因滞后缺失可能减少样本量，与软件默认置零处理结果不完全一致。每次运行 `estat bgodfrey` 前应保证最近一次估计为原模型。

---

## 五、序列相关的补救

两条路线：

- 改变估计方法：GLS、广义差分法，尝试提高估计效率。
- 保留 OLS 系数：Newey-West 标准误法，修正统计推断。

如果序列相关来自遗漏变量或函数形式错误，应优先重新设定模型。

### 1. 广义最小二乘法 GLS

与异方差中的 GLS 思想完全相同：通过矩阵变换将原模型的误差转换成具有球形协方差矩阵的误差。

$$
Y=X\boldsymbol\beta+\boldsymbol\mu,\qquad \operatorname{Var}(\boldsymbol\mu\mid X)=\sigma^2\Omega
$$

若 $\Omega$ 为对称正定矩阵，则可分解：

$$
\Omega=DD'
$$

![GLS的矩阵分解](/images/econometrics/lesson13/slide_29.jpg)

两边左乘 $D^{-1}$：

$$
D^{-1}Y=D^{-1}X\boldsymbol\beta+D^{-1}\boldsymbol\mu
$$

令 $Y^*=D^{-1}Y$，$X^*=D^{-1}X$，$\mu^*=D^{-1}\mu$。

$$
\operatorname{Var}(\boldsymbol\mu^*\mid X)=D^{-1}\sigma^2\Omega(D^{-1})'=\sigma^2I
$$

对转换后的模型做 OLS：

$$
\hat{\boldsymbol\beta}_{GLS}=(X'\Omega^{-1}X)^{-1}X'\Omega^{-1}Y
$$

![GLS变换与估计量推导](/images/econometrics/lesson13/slide_30.jpg)

在协方差结构已知、其他经典条件成立时，GLS 为最佳线性无偏估计。实际中通常需要估计 $\Omega$，即可行广义最小二乘法（FGLS），其良好性质一般是渐近的。

AR(1) 情况下：

$$
\Omega^{-1}=\frac{1}{1-\rho^2}
\begin{pmatrix}
1&-\rho&0&\cdots&0\\
-\rho&1+\rho^2&-\rho&\cdots&0\\
0&-\rho&1+\rho^2&\cdots&0\\
\vdots&\vdots&\vdots&\ddots&-\rho\\
0&0&0&-\rho&1
\end{pmatrix}
$$

此处 $\Omega$ 是相关矩阵，方差尺度为 $\sigma_\mu^2$。

![AR(1)的GLS矩阵](/images/econometrics/lesson13/slide_31.jpg)

### 2. 广义差分法

GLS 在 AR(1) 情况下可通过简单的时间变换实现。

原模型：

$$
Y_t=\beta_0+\beta_1X_t+\mu_t
$$

滞后一期：

$$
Y_{t-1}=\beta_0+\beta_1X_{t-1}+\mu_{t-1}
$$

第一式减去第二式的 $\rho$ 倍：

$$
Y_t-\rho Y_{t-1}=\beta_0(1-\rho)+\beta_1(X_t-\rho X_{t-1})+\mu_t-\rho\mu_{t-1}
$$

由 AR(1) 假设，最后两项恰好等于白噪声：

$$
\mu_t-\rho\mu_{t-1}=\varepsilon_t
$$

于是定义：

$$
Y_t^*=Y_t-\rho Y_{t-1},\quad X_t^*=X_t-\rho X_{t-1}
$$

得到：

$$
Y_t^*=\beta_0(1-\rho)+\beta_1X_t^*+\varepsilon_t
$$

对新模型做 OLS 即可。若新模型的截距估计值为 $\hat\beta_0^*$，则原截距为 $\hat\beta_0^*/(1-\rho)$。

![一元回归广义差分的推导](/images/econometrics/lesson13/slide_32.jpg)

**为什么叫广义差分？** 普通一阶差分为 $Y_t-Y_{t-1}$，广义差分则为 $Y_t-\rho Y_{t-1}$。后者使用估计的相关系数；普通差分对应形式上的 $\rho=1$，但此时平稳 AR(1) 条件不成立。

**首期观测处理：**

- Cochrane-Orcutt：舍弃首期观测。
- Prais-Winsten：保留首期，将 $Y_1$、所有解释变量及截距列乘以 $\sqrt{1-\rho^2}$。

Prais-Winsten 首期变换后截距列与后续期不同，所以应把原截距列也参与变换。

对于多元回归、AR(p) 误差，分别对因变量与每个解释变量施加相同的滞后变换：

$$
Y_t^*=Y_t-\sum_{s=1}^{p}\rho_sY_{t-s}
$$

$$
X_{tj}^*=X_{tj}-\sum_{s=1}^{p}\rho_sX_{t-s,j}
$$

$$
Y_t^*=\beta_0(1-\sum_{s=1}^{p}\rho_s)+\sum_{j=1}^{k}\beta_jX_{tj}^*+\varepsilon_t
$$

![多元回归与高阶广义差分](/images/econometrics/lesson13/slide_33.jpg)

### 3. 随机误差项相关系数的估计

**Cochrane-Orcutt（科克伦—奥科特）迭代法**

实际问题中 $\rho$ 未知，需要先估计。以一阶为例：

1. 对原模型做 OLS，得到残差 $e_t$。
2. 对残差做不含截距的 AR(1) 回归，得到 $\hat\rho^{(1)}$。
3. 代入广义差分模型，做 OLS，得到新的原模型参数估计。
4. 将新参数代回原模型，重新计算原模型残差。
5. 用新残差再次估计 $\rho$，不断重复，直到参数变化足够小或达到迭代上限。

$$
\hat\rho^{(1)}=\frac{\sum_{t=2}^{T}e_te_{t-1}}{\sum_{t=2}^{T}e_{t-1}^2}
$$

![迭代法第一步](/images/econometrics/lesson13/slide_35.jpg)

![迭代法后续步骤](/images/econometrics/lesson13/slide_36.jpg)

关键：每次重新计算的是**原模型残差**，而非已完成差分的白噪声残差。

### 4. 广义差分法在软件中的实现

EViews 可以在回归方程中加入 `AR(1)`、`AR(2)` 等误差自回归项，由软件估计相关系数与回归系数。课件以迭代广义差分解释其思想；具体算法随软件设置而异。

![EViews中的AR误差模型](/images/econometrics/lesson13/slide_37.jpg)

Stata 一阶相关的实现：

```stata
tsset year
prais y x, corc
prais y x
```

第一条采用 Cochrane-Orcutt，第二条采用 Prais-Winsten。

### 5. 序列相关稳健标准误法

Newey-West（1987）提出一种异方差与自相关一致的协方差估计方法（HAC）。

OLS 系数维持不变；重新估计系数的协方差矩阵，从而修正标准误、检验和置信区间。

![Newey-West稳健标准误法](/images/econometrics/lesson13/slide_38.jpg)

**补充理解：** 普通 White 稳健标准误考虑不同观测的误差方差不同；Newey-West 进一步考虑不同期之间的协方差。

设 $z_t=X_t'e_t$（此处 $X_t$ 为含截距的行向量），则常用 Bartlett 权重的 HAC 估计核心为：

$$
S=\sum_{t=1}^{T}z_tz_t'+\sum_{s=1}^{L}\left(1-\frac{s}{L+1}\right)\sum_{t=s+1}^{T}(z_tz_{t-s}'+z_{t-s}z_t')
$$

$$
\widehat{\operatorname{Var}}_{HAC}(\hat{\boldsymbol\beta})=(X'X)^{-1}S(X'X)^{-1}
$$

这里省略软件可能采用的有限样本调整。$L$ 为最大滞后阶数。该公式用于理解思想，并非课件要求逐项手算的内容。

```stata
newey y x, lag(1)
```

Newey-West 不改变 OLS 点估计，也不消除真实误差的序列相关；在适当外生性和弱依赖等条件下，它提供渐近有效的统计推断。不能修复内生性或伪回归。

| 方法 | 是否改变系数 | 核心目的 |
| --- | --- | --- |
| GLS / FGLS | 通常改变 | 利用协方差结构提高效率 |
| 广义差分 | 通常改变 | 将相关误差变换为白噪声 |
| Newey-West | 不改变（同一样本） | 修正标准误 |

---

## 六、虚假序列相关问题

教材 §5.1 第六部分（第159页），课堂截图没有单独展开，本段为教材框架补充。

若序列相关来自函数形式错误或遗漏具有时间趋势、动态效应的变量，应首先检查经济机制和模型设定；单纯通过差分或稳健标准误处理表面症状可能掩盖原问题。

例如遗漏消费习惯的动态作用，可以考虑具有理论依据的滞后变量模型；但引入滞后被解释变量后，需要重新判断外生性，且普通 DW 检验的适用条件不再满足。

---

## 七、案例：中国居民消费总量模型

课件使用1978—2023年的数据（46期），与教材第160页案例的1978—2018年数据版本不同，应以本次课件的数值为准。

### 1. 模型设定

依据绝对收入假说，假定居民总消费 $Y_t$ 由实际可支配收入 $X_t$ 解释，使用剔除价格因素后的数据（CPI以2000年为100）。

$$
Y_t=\beta_0+\beta_1X_t+\mu_t
$$

![中国居民消费总量模型背景](/images/econometrics/lesson13/slide_39.jpg)

### 2. OLS 估计

$$
\hat Y_t=3482.8+0.4440X_t
$$

| 指标 | 课件结果 |
| --- | --- |
| 样本量 | 46 |
| 收入系数 | 0.4440388 |
| 截距 | 3482.794 |
| 收入系数标准误 | 0.0032849 |
| 收入系数 t 值 | 135.18 |
| 决定系数 | 0.9976 |

收入每增加一个数据单位，拟合消费增加约0.444个同口径单位。该解释是回归关联；若收入内生或序列非平稳，不宜直接解释为因果效应。

![消费总量OLS结果、残差关系图及DW检验](/images/econometrics/lesson13/slide_40.jpg)

### 3. 序列相关检验

残差散点图中，横轴为 $e_{t-1}$，纵轴为 $e_t$，呈明显正向趋势。

取显著性水平5%，课件查表：$d_L=1.29$、$d_U=1.38$。

$$
DW=0.6589<d_L
$$

按 DW 判别规则，存在正自相关证据（须注意严格外生性等适用条件）。

由近似关系可得（补充计算）：

$$
\hat\rho\approx1-\frac{DW}{2}=0.67055
$$

这是粗略诊断值，不应代替软件迭代估计的相关系数。

### 4. 完整 Stata 操作流程

下面根据课件命令整理，补全了重新估计原模型和 Prais-Winsten 的实际执行步骤：

```stata
use p160.dta, clear
tsset year
reg y x
estimates store ols
predict e, residuals

twoway (scatter e L.e), legend(off) ///
    xtitle(RESID(-1)) ytitle(RESID) ysize(3) xsize(4)

qui reg y x
estat dwatson

reg e x L.e
reg e x L.e L2.e
qui reg y x
estat bgodfrey, lags(1)
estat bgodfrey, lags(2)

prais y x, corc
estimates store Corc
prais y x
estimates store Pwin
newey y x, lag(1)
estimates store newey

estimates table ols Corc Pwin newey, b se
```

课件最后一页展示了这些命令与 OLS、DW 的实际结果。录音结束于残差图分析附近，未获得各修正模型的具体输出表，且未提供原始 `.dta` 数据，因此这里保留操作方法，不编造 BG 检验值或修正后的估计结果。

---

## 总结

| 问题 | 违反的条件 | 检验或处理 |
| --- | --- | --- |
| 多重共线性 | 解释变量之间过强的线性联系 | VIF 等 |
| 异方差性 | 误差方差相同 | BP、White；WLS、稳健标准误 |
| 内生性 | 解释变量与误差项不相关 | 内生性检验；IV、2SLS |
| 模型设定偏误 | 条件均值函数正确设定 | RESET；重新设定 |
| 序列相关性 | 不同期误差互不相关 | 图示、DW、BG；GLS、HAC |

本节最应掌握的逻辑：

1. 先估计原模型，获取残差。
2. 使用图示法观察，使用 BG 等正式检验判断。
3. 检查序列相关是否源于模型设定偏误。
4. 如果误差结构具有合理的 AR 形式，可考虑 FGLS / 广义差分；若主要目标是保留 OLS 并修正推断，可考虑 HAC。
5. 处理之后重新检查模型假设，避免仅凭高决定系数或显著的 t 值得出结论。

## 资料来源与作业说明

- 孔伟杰，2026-12-08，计量经济学课堂课件（41张截图）及录音转写。
- 李子奈、潘文卿，2020，《计量经济学》（第五版），高等教育出版社，§4.4（第138—144页）与 §5.1（第150—164页）。
- 本次录音未发现新指定的教材习题题号；大作业为此前布置的独立实证报告，因而未附未经指定的教材习题答案。
- 笔记中的额外推导、注意事项及补全的 Stata 命令用于自学；没有声称重新运行原始数据。
