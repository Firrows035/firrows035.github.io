---
title: Laplace 变换
date: 2026-12-04 12:00:00
categories: [笔记]
tags: [数学]
mathjax: true
---
# Laplace 变换知识点总结

## 1. 定义与存在条件

### 1.1 单边 Laplace 变换

对定义在 $t \ge 0$ 上的函数 $f(t)$，其单边 Laplace 变换定义为

$$
F(s)=\mathcal{L}\{f(t)\}
=\int_0^\infty e^{-st}f(t)\,\mathrm{d}t,
$$

其中 $s$ 通常为复数，写作 $s=\sigma+j\omega$。

若上述广义积分收敛，则称 $F(s)$ 是 $f(t)$ 的 Laplace 变换。反过来，从 $F(s)$ 求 $f(t)$ 的过程称为 Laplace 逆变换，记作

$$
f(t)=\mathcal{L}^{-1}\{F(s)\}.
$$

### 1.2 存在条件（常见充分条件）

<!-- more -->

若 $f(t)$ 在每个有限区间上分段连续，并且满足指数阶条件：存在常数 $M,a,T$，使得当 $t>T$ 时

$$
|f(t)|\le M e^{at},
$$

则 $f(t)$ 的 Laplace 变换在 $\operatorname{Re}(s)>a$ 时存在。

> **注意：** 存在条件是充分条件，并非必要条件。实际计算时通常关注积分是否收敛以及变换的收敛域。

---

## 2. 基本性质

设

$$
\mathcal{L}\{f(t)\}=F(s), \qquad
\mathcal{L}\{g(t)\}=G(s).
$$

### 2.1 线性性质

$$
\mathcal{L}\{a f(t)+b g(t)\}
=aF(s)+bG(s),
$$

其中 $a,b$ 为常数。

### 2.2 延迟性质（第二平移定理）

若 $a>0$，则

$$
\mathcal{L}\{u(t-a)f(t-a)\}
=e^{-as}F(s),
$$

其中 $u(t-a)$ 为单位阶跃函数：

$$
u(t-a)=
\begin{cases}
0,&t<a,\\
1,&t\ge a.
\end{cases}
$$

常见写法：

$$
\mathcal{L}\{u(t-a)g(t)\}
=e^{-as}\mathcal{L}\{g(t+a)\},
$$

适用时要先将延迟项改写成 $f(t-a)$ 的形式，再使用延迟性质。

### 2.3 $s$ 域平移性质（指数乘积）

$$
\mathcal{L}\{e^{at}f(t)\}=F(s-a).
$$

特别地，

$$
\mathcal{L}\{e^{-at}f(t)\}=F(s+a).
$$

### 2.4 时间伸缩性质

当 $a>0$ 时，

$$
\mathcal{L}\{f(at)\}
=\frac{1}{a}F\!\left(\frac{s}{a}\right).
$$

### 2.5 微分性质

若 $f$ 足够光滑，则

$$
\mathcal{L}\{f'(t)\}
=sF(s)-f(0^+),
$$

$$
\mathcal{L}\{f''(t)\}
=s^2F(s)-s f(0^+)-f'(0^+).
$$

一般地，

$$
\mathcal{L}\{f^{(n)}(t)\}
=s^nF(s)-s^{n-1}f(0^+)-s^{n-2}f'(0^+)
-\cdots-f^{(n-1)}(0^+).
$$

其中 $0^+$ 表示从右侧取初值。

### 2.6 积分性质

$$
\mathcal{L}\left\{\int_0^t f(\tau)\,\mathrm{d}\tau\right\}
=\frac{F(s)}{s}.
$$

### 2.7 乘以 $t^n$ 的性质

$$
\mathcal{L}\{t f(t)\}
=-\frac{\mathrm{d}F(s)}{\mathrm{d}s},
$$

更一般地，

$$
\mathcal{L}\{t^n f(t)\}
=(-1)^n\frac{\mathrm{d}^n F(s)}{\mathrm{d}s^n}.
$$

### 2.8 除以 $t$ 的性质

在相应积分收敛时，

$$
\mathcal{L}\left\{\frac{f(t)}{t}\right\}
=\int_s^\infty F(\xi)\,\mathrm{d}\xi.
$$

### 2.9 卷积定理

定义卷积

$$
(f*g)(t)=\int_0^t f(\tau)g(t-\tau)\,\mathrm{d}\tau.
$$

则

$$
\mathcal{L}\{(f*g)(t)\}=F(s)G(s),
$$

并且

$$
\mathcal{L}^{-1}\{F(s)G(s)\}
=(f*g)(t).
$$

### 2.10 初值定理

在适用条件满足时，

$$
f(0^+)=\lim_{s\to\infty}sF(s).
$$

### 2.11 终值定理

在适用条件满足时，

$$
\lim_{t\to\infty}f(t)=\lim_{s\to 0}sF(s).
$$

**使用限制：** 不能仅凭右侧极限存在就使用终值定理。通常要求 $sF(s)$ 的所有极点都位于左半平面；在原点处至多允许有适当的单极点。若函数持续振荡、发散，或存在右半平面极点，终值定理通常不适用。

---

## 3. 常用 Laplace 变换对

下表默认 $t\ge 0$，并要求参数位于对应的收敛范围内。

| $f(t)$ | $F(s)=\mathcal{L}\{f(t)\}$ |
|---|---|
| $1$ | $\displaystyle \frac{1}{s}$ |
| $t$ | $\displaystyle \frac{1}{s^2}$ |
| $t^n$，$n=0,1,2,\ldots$ | $\displaystyle \frac{n!}{s^{n+1}}$ |
| $e^{at}$ | $\displaystyle \frac{1}{s-a}$ |
| $\sin(bt)$ | $\displaystyle \frac{b}{s^2+b^2}$ |
| $\cos(bt)$ | $\displaystyle \frac{s}{s^2+b^2}$ |
| $\sinh(bt)$ | $\displaystyle \frac{b}{s^2-b^2}$ |
| $\cosh(bt)$ | $\displaystyle \frac{s}{s^2-b^2}$ |
| $e^{at}\sin(bt)$ | $\displaystyle \frac{b}{(s-a)^2+b^2}$ |
| $e^{at}\cos(bt)$ | $\displaystyle \frac{s-a}{(s-a)^2+b^2}$ |
| $u(t-a)$ | $\displaystyle \frac{e^{-as}}{s}$ |
| $\delta(t-a)$ | $\displaystyle e^{-as}$ |
| $\displaystyle \int_0^t f(\tau)\,\mathrm{d}\tau$ | $\displaystyle \frac{F(s)}{s}$ |

### 常用广义公式

对于 $\alpha>0$，

$$
\mathcal{L}\{t^{\alpha-1}\}
=\frac{\Gamma(\alpha)}{s^\alpha},
\qquad \operatorname{Re}(s)>0,
$$

其中 $\Gamma(\alpha)$ 为 Gamma 函数。整数 $n\ge 0$ 时，

$$
\Gamma(n+1)=n!,
$$

因此可以得到 $t^n$ 的变换公式。

---

## 4. 逆变换与常见求法

### 4.1 查表与性质配合

先尝试把待求逆变换的表达式整理成标准形式，再使用基本变换对、平移性质或微分性质。

例如：

$$
\mathcal{L}^{-1}\left\{\frac{1}{(s-a)^2+b^2}\right\}
=\frac{1}{b}e^{at}\sin(bt).
$$

### 4.2 部分分式分解

若 $F(s)$ 是有理函数，通常先将其分解为简单分式，再逐项查表。

例如：

$$
\frac{1}{s(s+1)}
=\frac{1}{s}-\frac{1}{s+1},
$$

因此

$$
\mathcal{L}^{-1}\left\{\frac{1}{s(s+1)}\right\}
=1-e^{-t}.
$$

若有重复因子，应使用

$$
\mathcal{L}\{t^n e^{at}\}
=\frac{n!}{(s-a)^{n+1}}.
$$

### 4.3 配方

遇到二次分母时，将其配成

$$
(s-a)^2+b^2
$$

或

$$
(s-a)^2-b^2,
$$

以匹配指数正弦、余弦或双曲函数的变换。

### 4.4 利用卷积定理

若表达式是两个已知变换的乘积 $F(s)G(s)$，可使用

$$
\mathcal{L}^{-1}\{F(s)G(s)\}
=\int_0^t f(\tau)g(t-\tau)\,\mathrm{d}\tau.
$$

有时直接卷积比部分分式分解更方便。

---

## 5. 应用技巧

### 5.1 用于求解常系数线性微分方程

对于带有初值的微分方程，通常按以下步骤处理：

1. 对方程两边取 Laplace 变换。
2. 使用导数变换公式，把微分方程转化为 $s$ 域代数方程。
3. 将初始条件代入。
4. 解出未知函数的变换 $Y(s)$。
5. 对 $Y(s)$ 做部分分式分解等化简。
6. 查表或使用卷积定理求逆变换。
7. 检查初值或将结果代回原方程验证。

例如，对

$$
y''+3y'+2y=0,\qquad y(0)=1,\quad y'(0)=0,
$$

设 $Y(s)=\mathcal{L}\{y(t)\}$，则

$$
\bigl(s^2Y(s)-s\bigr)+3\bigl(sY(s)-1\bigr)+2Y(s)=0.
$$

解得

$$
Y(s)=\frac{s+3}{(s+1)(s+2)}
=\frac{2}{s+1}-\frac{1}{s+2},
$$

所以

$$
y(t)=2e^{-t}-e^{-2t}.
$$

### 5.2 处理分段函数和延迟输入

先将分段函数改写成包含单位阶跃函数的形式，再使用延迟性质。

例如，若某输入在 $t=a$ 时开始作用，可写为

$$
f(t)=u(t-a)g(t-a),
$$

从而

$$
\mathcal{L}\{f(t)\}=e^{-as}G(s),
$$

其中 $G(s)=\mathcal{L}\{g(t)\}$。

### 5.3 处理冲激输入

单位冲激函数满足

$$
\mathcal{L}\{\delta(t-a)\}=e^{-as}.
$$

若系统输入含有冲激，变换后通常会出现 $e^{-as}$ 因子，逆变换时使用延迟性质。

### 5.4 处理周期函数

若 $f(t)$ 的周期为 $T$，则

$$
\mathcal{L}\{f(t)\}
=\frac{\displaystyle \int_0^T e^{-st}f(t)\,\mathrm{d}t}
{1-e^{-sT}},
$$

适用于积分和表达式收敛的情形。计算时只需先处理一个周期。

### 5.5 系统与信号分析

在线性时不变系统中，若输入、输出和系统函数分别为 $X(s)$、$Y(s)$ 和 $H(s)$，零初始条件下有

$$
H(s)=\frac{Y(s)}{X(s)},
\qquad
Y(s)=H(s)X(s).
$$

系统的极点可帮助分析自然响应、稳定性和瞬态特性；系统的零点会影响频率响应和输入到输出的传递特性。具体结论需结合系统类型、收敛域和初始条件判断。

---

## 6. 容易出错的地方

1. **漏掉初始条件：** 求导数的 Laplace 变换会产生初值项。
2. **混淆平移性质：** $e^{at}f(t)$ 对应 $F(s-a)$；时域延迟 $u(t-a)f(t-a)$ 对应 $e^{-as}F(s)$。
3. **忽略收敛条件：** 变换公式和初值、终值定理都有适用条件。
4. **终值定理误用：** 振荡、发散或不稳定情形通常不能直接使用。
5. **部分分式展开前未约分：** 先检查分子、分母是否有公因式，并确认分式适合展开。
6. **把单边与双边变换混为一谈：** 本总结采用单边 Laplace 变换，尤其适合带初值的微分方程。

---

## 7. 速记

- 微分：在 $s$ 域乘以 $s$，并减去初值项。
- 积分：在 $s$ 域除以 $s$。
- 乘以 $e^{at}$：变换表达式中的 $s$ 替换为 $s-a$。
- 延迟 $a$：变换表达式乘以 $e^{-as}$。
- 时域卷积：对应 $s$ 域乘积。
- $t f(t)$：对应 $-F'(s)$。
- 解微分方程：变换、代初值、代数求解、逆变换。