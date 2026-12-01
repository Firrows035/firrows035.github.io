---
title: 傅里叶变换的主要性质
date: 2026-12-01 10:00:00
tags: [信号处理, 傅里叶变换, 数学]
categories: [笔记]
mathjax: true
---

## 约定与定义

连续时间信号 $ \(x(t)\) $ 的傅里叶变换记为

$$
X(j\omega) = \int_{-\infty}^{\infty} x(t)\,e^{-j\omega t}\,dt
$$

反变换为

$$
x(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} X(j\omega)\,e^{j\omega t}\,d\omega
$$

以下用 $ \(x(t)\;\longleftrightarrow\;X(j\omega)\) $ 表示一对傅里叶变换。性质表中默认 \(a,b\) 为常数，\(t_0,\omega_0\) 为实数。

---

## 性质总表

| 性质 | 时域 | 频域 |
|---|---|---|
| 线性 | \(ax(t)+by(t)\) | \(aX(j\omega)+bY(j\omega)\) |
| 时移 | \(x(t-t_0)\) | \(e^{-j\omega t_0}X(j\omega)\) |
| 频移 | \(e^{j\omega_0 t}x(t)\) | \(X(j(\omega-\omega_0))\) |
| 时间反转 | \(x(-t)\) | \(X(-j\omega)\) |
| 尺度变换 | \(x(at)\) | \(\frac{1}{\lvert a \rvert}X\left(\frac{j\omega}{a}\right)\) |
| 卷积 | \(x(t)*y(t)\) | \(X(j\omega)Y(j\omega)\) |
| 乘积 | \(x(t)y(t)\) | \(\frac{1}{2\pi}X(j\omega)*Y(j\omega)\) |
| 时域微分 | \(\frac{d}{dt}x(t)\) | \(j\omega X(j\omega)\) |
| 频域微分 | \(tx(t)\) | \(j\frac{d}{d\omega}X(j\omega)\) |
| 积分 | \(\int_{-\infty}^{t}x(\tau)\,d\tau\) | \(\frac{1}{j\omega}X(j\omega)+\pi X(0)\delta(\omega)\) |
| 共轭 | \(x^*(t)\) | \(X^*(-j\omega)\) |
| 帕塞瓦尔定理 | \(\int_{-\infty}^{\infty}\lvert x(t) \rvert^2 dt\) | \(\frac{1}{2\pi}\int_{-\infty}^{\infty}\lvert X(j\omega) \rvert^2 d\omega\) |

---

## 几个需要留意的性质

### 时移与频移的对偶

时移不改变幅度谱，只附加一个线性相位：

$$
x(t-t_0)\;\longleftrightarrow\;e^{-j\omega t_0}X(j\omega)
$$

频移则是将整个频谱搬移 \(\omega_0\)，这在调制中非常基本：

$$
e^{j\omega_0 t}x(t)\;\longleftrightarrow\;X\bigl(j(\omega-\omega_0)\bigr)
$$

两者形式上的“对偶”提示了时域平移与频域调制之间的对称性。

### 卷积定理

时域卷积对应频域乘积：

$$
x(t)*y(t)\;\longleftrightarrow\;X(j\omega)Y(j\omega)
$$

这是 LTI 系统频域分析的核心：输出频谱等于输入频谱乘以系统频率响应。反过来，时域乘积对应频域卷积（带 \(1/(2\pi)\) 因子），两者不要混淆。

### 帕塞瓦尔定理

---

$$
\int_{-\infty}^{\infty}\lvert x(t) \rvert^2 dt
=
\frac{1}{2\pi}\int_{-\infty}^{\infty}\lvert X(j\omega) \rvert^2 d\omega
$$

时域总能量等于频域总能量（按 \(1/(2\pi)\) 折算）。\(\lvert X(j\omega) \rvert^2\) 常被称为能量谱密度。

---

## Hexo + MathJax 书写注意事项

在 Hexo 中使用 MathJax 时，最容易踩的是 **LaTeX 与 Markdown 的语法冲突**。如果渲染器是 `hexo-renderer-marked`，下划线可能被 Markdown 解释为斜体或强调，从而破坏下标。必要时应转义，例如把 `\epsilon_0` 写成 `\epsilon\_0`。

另外：

- 行内公式用 `$...$`，块级公式用 `$$...$$`，前后留空行。
- 若使用 `hexo-filter-mathjax`，需要在文章 Front-matter 中加上 `mathjax: true`。
- 多行对齐环境中的换行在部分渲染器下需要写成两个反斜杠，必要时检查 `\begin{aligned}` 内的转义是否符合当前渲染器要求。
- 如果某个公式始终无法渲染，优先检查下划线、星号、反斜杠这三类字符是否被 Markdown 提前“吃掉”。

---

## 小结

傅里叶变换的性质可以浓缩为一句话：**时域的操作会以对偶的方式映射到频域，卷积与乘积互换角色，能量在变换下保持守恒（差一个 \(2\pi\) 因子）**。把上面这张表当作速查表，再结合具体信号多做几组变换，性质就会变得非常自然。