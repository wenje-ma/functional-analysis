# 4.2-1 ($L^2(\mathbb{R})$ 上积分算子的紧性判断)

设 $K(s,t)$ 是全平面上 Lebesgue 可测函数, 且

$$
\iint_{\mathbb{R}\times\mathbb{R}}|K(s,t)|^2 dsdt<\infty.
$$

作 $L^2(\mathbb{R})$ 上线性算子 $T$:

$$
(Tf)(s)=\int_{\mathbb{R}}K(s,t)f(t)dt,
$$

问 $T$ 是否 $L^2(\mathbb{R})$ 上的紧算子?

# 4.2-3 ($l^2(\mathbb{Z})$ 上矩阵算子的紧性)

设 $T$ 为 $l^2(\mathbb{Z})$ 上的有界线性算子. 记 $e_n=(0,0,\ldots,0,1,0,\ldots)$ (第 $n$ 个坐标为 $1$, 其他为 $0$), 则

$$
Te_k=\sum_{j=-\infty}^{\infty}a_{jk}e_j,\quad{}k\in\mathbb{Z}.
$$

如果 $\sum_{j,k=-\infty}^{\infty}|a_{jk}|^2<\infty$, 证明: $T$ 是 $l^2(\mathbb{Z})$ 上的紧算子.

# 4.2-4 ($l^p$ 上积分型算子的紧性)

设 $1<p<\infty$, $\frac1p+\frac1q=1$, $K(i,j)$ 满足

$$
\sum_{i=1}^{\infty}\left(\sum_{j=1}^{\infty}|K(i,j)|^q\right)^{p/q}<\infty.
$$

证明: $l^p$ 上的线性算子

$$
(Tx)(i)=\sum_{j=1}^{\infty}K(i,j)x(j),\quad{}\forall{}x\in{}l^p
$$

为 $l^p$ 上的紧算子.

# 4.2-6 ($L^2[0,1]$ 上乘法算子的紧性)

对 Lebesgue 可测函数 $\varphi\in{}L^\infty[0,1]$, 定义 $L^2[0,1]$ 上的有界线性算子 $M_\varphi$ 为

$$
M_\varphi(f)=\varphi{}f.
$$

证明: $M_\varphi$ 是紧算子当且仅当 $\varphi=0$.

# 4.2-8 (紧算子被正交投影逼近)

设 $\{e_1,e_2,\ldots,e_n,\ldots\}$ 是 Hilbert 空间 $H$ 的一个正交基, 令 $P_n(x)=\sum_{k=1}^{n}\lang{}x,e_k\rang{}e_k$ 是到子空间 $\operatorname{span}\{e_1,e_2,\ldots,e_n\}$ 上的投影算子. 若 $H$ 上有界线性算子 $T$ 是紧的, 证明: $P_nT$ 按范数收敛于 $T$.

# 4.2-9 ($L^p[a,b]$ 上积分算子的紧性)

设 $1<p<\infty$, $\frac1p+\frac1q=1$, $K(s,t)$ 是正方形 $[a,b]\times[a,b]$ 上的可测函数且满足

$$
\int_a^b\left(\int_a^b|K(s,t)|^qdt\right)^{p/q}ds<\infty.
$$

证明: $L^p[a,b]$ 上的线性算子

$$
(Tf)(s)=\int_a^bK(s,t)f(t)dt,\quad{}\forall{}f\in{}L^p[a,b]
$$

为 $L^p[a,b]$ 上的紧算子.
