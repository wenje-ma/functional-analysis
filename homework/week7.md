# 2.1-1 (零空间闭并不蕴含算子有界)

设 $T$ 是赋范线性空间 $X$ 到赋范线性空间 $Y$ 的线性算子. 如果零空间 $\ker(T)=\{x:Tx=0\}$ 是闭集, 问 $T$ 是否有界?

# 2.1-2 (稠密子空间上算子范数的双变量表示)

设 $E$ 是 Hilbert 空间 $H$ 的一个稠密的线性子空间, $T\in\mathfrak{B}(H)$. 证明:

$$
\|T\|=\sup\{|\lang{}Tx,y\rang|:\,x,y\in{}E,\|x\|=\|y\|=1\}.
$$

# 2.1-3 (矩阵算子在两种范数下的范数)

在**例 2.1.1 (矩阵表示的线性算子)** 中, 如果规定向量 $x=\sum_{i=1}^{n}x_ie_i$ 的范数为 $\|x\|=\max_{1\le{}i\le{}n}|x_i|$, 求出其中算子 $T$ 的范数; 如果规定向量 $x$ 的范数为 $\|x\|=(\sum_{i=1}^{n}|x_i|^2)^{\frac12}$, 证明其中算子的范数满足

$$
\max_{1\le{}j\le{}n}(\sum_{i=1}^{n}|t_{ji}|^2)^{\frac12}\le\|T\|\le(\sum_{j=1}^{n}\sum_{i=1}^{n}|t_{ji}|^2)^{\frac12}.
$$

# 2.1-4 ($l^{p}$ 上由矩阵给定的算子)

作赋范线性空间 $l^p$ ($1<{}p<\infty$) 中算子 $T$ 如下: 当 $x=\{x_\nu\}\in{}l^p$ 时, $Tx=\{y_\mu\}$, 其中

$$
y_\mu=\sum_{\nu=1}^{\infty}t_{\mu\nu}x_\nu,\quad\mu=1,2,\cdots,
$$

且

$$
\sum_{\mu=1}^{\infty}(\sum_{\nu=1}^{\infty}|t_{\mu\nu}|^q)^{\frac{p}q}<\infty,\quad\frac1p+\frac1q=1.
$$

证明 $T$ 是 $l^p$ 上有界线性算子. 又问 $l^p$ 上有界线性算子是否都是这种形式?

# 2.1-5 (积分算子的范数)

$T$ 是 $C[a,b]$ 到自身的积分算子:

$$
(T\phi)(s)=\int_a^bK(s,t)\phi(t)dt,\quad\phi\in{}C[a,b],
$$

其中 $K(s,t)$ 是 $[a,b]\times[a,b]$ 上二元连续函数. 证明

$$
\|T\|=\max_{a\le{}s\le{}b}\int_a^b|K(s,t)|dt.
$$

# 2.1-6 (微分算子的范数)

证明 $\frac{d}{dx}$ 是 $C^{(k)}[a,b]$ ($k\ge1$) 到 $C[a,b]$ 的连续线性算子, 并求出它的范数. 其中 $C^{(k)}[a,b]$ 是区间 $[a,b]$ 中具有连续的 $k$ 阶导函数的函数全体, 以

$$
\|x\|=\max_{0\le{}j\le{}k}\max_{t\in[a,b]}|x^{(j)}(t)|
$$

为范数.

# 2.1-7 (一致有界算子列在稠密子空间上收敛则可延拓)

令 $X$ 是赋范线性空间, $L$ 是 $X$ 的稠密线性子空间, $Y$ 是 Banach 空间. 设 $\{T_n\}$ 是 $\mathfrak{B}(X,Y)$ 中的一致有界算子列: 即存在 $M>0$ 使得 $\|T_n\|\le{}M$. 且对每个 $x\in{}L$, $T_nx$ 都在 $Y$ 中收敛. 那么, 存在 $T\in\mathfrak{B}(X,Y)$, 使得对 $x\in{}X$, 都有 $\lim_{n\to\infty}\|T_nx-Tx\|=0$.

# 2.1-8 (阶梯函数的 Fourier 变换与 $L^{2}$ 上的等距延拓)

令 $A$ 为 $L^2(\mathbb{R})$ 中阶梯函数全体. 对 $f\in{}L^1(\mathbb{R})$, 定义它的 Fourier 变换 $T(f)$ (或记作 $\hat{f}$) 为 $T(f)(t)=\int_{\mathbb{R}}f(x)e^{-2\pi{}itx}\,dx,\quad{}f\in{}L^1(\mathbb{R})$. 则 $\hat{f}$ 是 $\mathbb{R}$ 上的连续函数, 且当 $|t|\to\infty$ 时 $\hat{f}(t)\to0$; 因此 $T:f\mapsto\hat{f}$ 是 $L^1(\mathbb{R})$ 到 $c_0(\mathbb{R})$ 的线性算子.

(i) 证明: 存在有界线性算子 $T:L^2(\mathbb{R})\to{}L^2(\mathbb{R})$, 使得 $T$ 是等距的: 即 $\|Tf\|=\|f\|$, 且对于 $f\in{}A$ 有 $T(f)=\hat{f}$.

(ii) 对 $L^2(\mathbb{R})$ 中函数 $f$, 如何合理定义 $\hat{f}$?

# 2.2-1 ($L^{q}$ 诱导的有界线性泛函的范数)

设 $1\le{}q\le\infty$, $\frac1q+\frac1p=1$. 对于 $\phi\in{}L^q[a,b]$, 令 $F_\phi(\psi)=\int_{[a,b]}\psi(t)\bar{\phi(t)}\,dt$, 由 Hölder 不等式, $F_\phi$ 为 $L^p[0,1]$ 上的有界线性泛函. 证明 $\|F_\phi\|=\|\phi\|_q$.

# 2.2-3 (零集包含关系给出线性泛函的线性组合)

对线性空间 $L$ 上的线性泛函 $f,f_1,f_2,\cdots,f_n$, 假设由 $f_1(x)=0,f_2(x)=0,\cdots,f_n(x)=0$ 可推得 $f(x)=0$. 证明: 存在常数 $a_1,a_2,\cdots,a_n$, 使得 $f=\sum_{k=1}^na_kf_k$.

# 2.2-4 ($(l^{1})^{*}=l^{\infty}$)

证明 $(l^1)^*=l^\infty$.

# 2.2-7 (多项式在加权 $L^{2}$ 空间中稠密)

令 $L^2(\mathbb{R},e^{-t^2}dt)$ 为 Hilbert 空间:

$$
L^2(\mathbb{R},e^{-t^2}dt)\overset{\text{def}}{=}\{f\;\text{在}\;\mathbb{R}\;\text{上~Lebesgue~可测}:\,\|f\|_2=(\int_{\mathbb{R}}|f(t)|^2e^{-t^2}dt)^{\frac12}<+\infty\}.
$$

证明: 多项式全体在 $L^2(\mathbb{R},e^{-t^2}dt)$ 中稠密.

# 2.2-9 (共轭双线性泛函有界 $\Leftrightarrow$ 二元连续)

证明: Hilbert 空间 $H$ 上共轭双线性泛函 $\phi(\cdot,\cdot)$ 有界的充要条件是 $\phi$ 是 $H$ 上二元连续函数 (即当 $x_n\to0$, $y_n\to0$ 时, $\phi(x_n,y_n)\to0$).

# 2.2-10 (实空间上仅控制对角项不足以得到有界性)

设 $\phi(\cdot,\cdot)$ 是实 Hilbert 空间 $H$ 上的共轭双线性泛函. 如果

$$
\sup_{\|x\|=1}|\phi(x,x)|<\infty,
$$

问 $\phi$ 是否为有界的? 并说明理由.

# 2.2-12 (拉克斯-米尔 Gram 定理)

设 $\phi(x,y)$ 是 Hilbert 空间 $H$ 上的一个共轭双线性泛函, 且满足下面两个条件:

(1) 连续性: 存在 $M>0$, 使得 $|\phi(x,y)|\le{}M\|x\|\|y\|$, $\forall{}x,y\in{}H$;

(2) 强制性: 存在 $c>0$, 使得 $|\phi(x,x)|\ge{}c\|x\|^2$,

则对任意 $f\in{}H^*$, 存在唯一 $y_f\in{}H$, 使得 $\phi(x,y_f)=f(x)$.
