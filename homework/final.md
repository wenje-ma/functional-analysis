# 复习提纲

## 主要概念

- 度量空间, 赋范空间, 希尔伯特空间, 三大收敛.

## 重要定理叙述

- 线性算子三大定理.

## 第一章

- 度量空间, 赋范线性空间, 内积空间的定义与性质.
- 正交基, 帕塞瓦尔不等式, 等式.
- 不动点定理, Arzela-Ascoli 定理.
- 注重定理的应用: 用不动点定理证明不动点存在, 证明方程有唯一解.
- 里斯表示定理.
- （原笔记此处另有一个定理名, 字迹不清, 待核.）

## 第二章

- 有界算子的性质与定义.
- Hahn-Banach 延拓定理的应用.
- 凸集分离, 自反性的概念.
- 三大收敛.

## 第三章

- 三大定理: 开映射定理, 逆算子定理, 闭图像定理, 共鸣定理. 条件与结论要说清楚.
- 共轭算子: 给一个算子, 求其共轭.

## 第四章

- 书上的概念, 定理的证明.
- 剩余谱, 连续谱的概念.
- 谱的域解释.

- 重点是经典定理的简单应用.

# 习题与解答

## 1. 度量空间不一定是赋范线性空间

叙述度量空间的定义, 举例说明度量空间不一定是赋范线性空间.

### 解答

度量公理:

- 正定性: $d(x,y)=0\iff{}x=y$;
- 对称性: $d(x,y)=d(y,x)$;
- 三角不等式: $d(x,y)\le{}d(x,z)+d(z,y)$.

关键在于赋范线性空间还有齐次性: $\|\alpha{}x\|=|\alpha|\|x\|$.

$\mathbb{R}^n$ 上

$$
d(x,y)=\sqrt{(x_1-y_1)^2+\cdots+(x_n-y_n)^2}
$$

是由范数诱导的度量; 根号去掉后, $(x_1-y_1)^2+\cdots+(x_n-y_n)^2$ 不再是范数, 因为不满足齐次性, 但它仍然是度量.

## 2. $l^\infty$ 是 Banach 空间

证明 $l^\infty$ 在 $\|x\|_\infty=\sup_{j\ge1}|x_j|$ 下是 Banach 空间.

### 解答

先证 $\|\cdot\|_\infty$ 是范数: 正定性, 齐次性, 三角不等式.

完备性. 设 $x^{(n)}=((x^{(n)})_1,\ldots,(x^{(n)})_j,\ldots)$ 是 $l^\infty$ 中的 Cauchy 列, 即 $\|x^{(n)}-x^{(m)}\|_\infty\to0$. 对每个 $j$,

$$
|x_j^{(n)}-x_j^{(m)}|\le{}\|x^{(n)}-x^{(m)}\|_\infty\to0,
$$

故存在 $x_j=\lim_{n\to\infty}x_j^{(n)}$, 记 $x=(x_j)_{j\ge1}$.

取 $N_0$, 当 $n\ge{}N_0$ 时 $\|x^{(n)}-x^{(N_0)}\|_\infty\le1$, 于是 $|x_j^{(n)}|\le{}\|x^{(n)}\|_\infty<M$, 故 $x\in{}l^\infty$.

给定 $\epsilon>0$, 取与 $j$ 无关的 $N$, 对任意 $m,n\ge{}N$, 任意 $j\ge1$, 都有

$$
|x_j^{(n)}-x_j^{(m)}|\le{}\|x^{(n)}-x^{(m)}\|_\infty<\epsilon/2.
$$

固定 $n\ge{}N$, 令 $m\to\infty$, 得 $|x_j^{(n)}-x_j|\le{}\epsilon/2$. 对 $j$ 取上确界:

$$
\|x^{(n)}-x\|_\infty\le{}\epsilon/2<\epsilon.
$$

## 3. 有界线性算子的刻画

设 $X,Y$ 是赋范线性空间, $T:X\to{}Y$. 证明: $T$ 是有界线性算子当且仅当 $T$ 线性, 且把 $X$ 中任意有界集合映成 $Y$ 中有界集.

### 解答

必要性. 设 $T$ 有界. 任取有界集 $B\subset{}X$, 存在 $R>0$, 使 $B$ 包含于以 $0$ 为中心, 半径为 $R$ 的闭球. 对任意 $x\in{}B$,

$$
\|Tx\|_Y\le{}\|T\|\|x\|_X\le{}R\|T\|.
$$

充分性. $T$ 线性, 且把有界集映成有界集. 取单位球 $B_X=\{z\in{}X:\|z\|_X\le1\}$, $T(B_X)$ 有界, 故存在 $M$, 使得对任意 $z\in{}B_X$ 有 $\|Tz\|_Y\le{}M$. 于是

$$
\|Tx\|_Y=\|x\|_X\left\|T\left(\frac{x}{\|x\|_X}\right)\right\|_Y\le{}M\|x\|,
$$

即

$$
\sup_{x\ne0}\frac{\|Tx\|_Y}{\|x\|_X}=\|T\|<\infty.
$$

## 4. $l^\infty$ 值算子的保范延拓

设 $L$ 为赋范线性空间 $X$ 的线性子空间, $T\in{}B(L,l^\infty)$. 证明存在 $\tilde{T}\in{}B(X,l^\infty)$, 使得 $\tilde{T}\vert_L=T$ 且 $\|\tilde{T}\|=\|T\|$.

### 解答

对 $n\ge1$, 令 $\pi_n:l^\infty\to\mathbb{K}$ 为第 $n$ 个坐标映射, $\pi_n(a)=a_n$. 令 $f_n=\pi_n\circ{}T$, 即 $f_n(x)=(Tx)_n$. 由

$$
|f_n(x)|\le{}\|Tx\|_\infty\le{}\|T\|\|x\|,
$$

对每个 $f_n$ 应用 Hahn-Banach 延拓定理, 得 $\tilde{f}_n\in{}X^*$, 满足 $\tilde{f}_n\vert_L=f_n$, 且 $\|\tilde{f}_n\|=\|f_n\|\le{}\|T\|$.

定义

$$
\tilde{T}(x)=(\tilde{f}_1(x),\ldots,\tilde{f}_n(x),\ldots).
$$

对任意 $x\in{}X$,

$$
\sup_{n\ge1}|\tilde{f}_n(x)|\le{}\sup_{n\ge1}\|\tilde{f}_n\|\|x\|\le{}\|T\|\|x\|<\infty,
$$

故 $\tilde{T}x\in{}l^\infty$ 且 $\|\tilde{T}\|\le{}\|T\|$.

设 $x\in{}L$, 对每个 $n$, $(\tilde{T}x)_n=f_n(x)=(Tx)_n$, 故 $\tilde{T}\vert_L=T$. 又

$$
\|T\|=\sup_{x\in{}L,\|x\|\le1}\|\tilde{T}x\|
\le{}\sup_{x\in{}X,\|x\|\le1}\|\tilde{T}x\|_\infty=\|\tilde{T}\|,
$$

从而 $\|\tilde{T}\|=\|T\|$.

## 5. $X^*$ 中的三种收敛

设 $X$ 是赋范线性空间, $f_k,f\in{}X^*$. 叙述 $f_k$ 按范数收敛, 弱收敛, 弱*收敛到 $f$ 的定义, 并举例说明 $X^*$ 中弱收敛不一定依范数收敛.

### 解答

- 范数收敛: $\|f_k-f\|_{X^*}=\sup_{\|x\|\le1}|f_k(x)-f(x)|\to0$.
- 弱收敛: $f_k\to{}f$ 当且仅当对任意 $F\in{}X^{**}$, $F(f_k)\to{}F(f)$.
- 弱*收敛: $f_k\to{}f$ 当且仅当对任意 $x\in{}X$, $f_k(x)\to{}f(x)$.

例子. 取 $X=l^2$, 对 $x=(x_j)_{j\ge1}$ 令 $f_k(x)=x_k$. 由 $|x_k|\le{}\|x\|_2$, 取 $e_k$ 满足 $\|e_k\|_2=f_k(e_k)=1$, 得 $\|f_k\|=1$. 固定 $x\in{}l^2$, $\sum_j|x_j|^2<\infty$, 故 $x_k\to0$, 即 $f_k$ 弱*收敛到 $0$. $l^2$ 是希尔伯特空间, 自反, 对任意 $F\in{}X^{**}$, 存在 $x\in{}X$, 使

$$
F(f_k)=(J_x)(f_k)=x_k\to0,
$$

故 $f_k\to0$. 若 $f_k$ 依范数收敛, 极限应为 $0$, 与 $\|f_k\|=1$ 矛盾.

## 6. 正交补的性质

设 $H$ 为希尔伯特空间, $A,M,N\subset{}H$, $L=\operatorname{span}(M\cap{}N)$. 证明 $A^\perp$ 是 $H$ 的闭线性子空间, 且 $L^\perp=M^\perp\cap{}N^\perp$.

### 解答

设 $x_n\in{}A^\perp$ 且 $x_n\to{}x$. 固定 $a\in{}A$, $\lang{}a,x_n\rang=0$, 于是

$$
|\lang{}x,a\rang|=|\lang{}x-x_n,a\rang|\le{}\|x_n-x\|\|a\|\to0,
$$

故 $x\in{}A^\perp$, 即 $A^\perp$ 闭.

$M,N\subset{}L$, 与 $L$ 正交的向量与 $M,N$ 都正交, 因此 $L^\perp\subset{}M^\perp\cap{}N^\perp$.

反过来, 取 $x\in{}M^\perp\cap{}N^\perp$, 任取 $z\in{}L$, 有线性组合 $z=\sum_{j=1}^m k_j a_j$, $a_j\in{}M\cap{}N$, 则

$$
\lang{}x,z\rang=\sum_{j=1}^m\bar{k}_j\lang{}x,a_j\rang=0.
$$

故 $x\in{}L^\perp$, 即 $M^\perp\cap{}N^\perp\subset{}L^\perp$.

## 7. 正交投影的幂等性与自伴性

设 $M$ 为希尔伯特空间 $H$ 的闭线性子空间, $P_M$ 为到 $M$ 的正交投影. 证明 $P_M^2=P_M$, 且对任意 $x,y\in{}H$, $\lang{}P_Mx,y\rang=\lang{}x,P_My\rang$.

### 解答

$H=M\oplus{}M^\perp$, $R(P_M)=M$. 若 $z\in{}M$, 其正交分解为 $z=z+0$, 故 $P_Mz=z$. 对任意 $x\in{}H$,

$$
P_M^2x=P_M(P_Mx)=P_Mx,
$$

即 $P_M^2=P_M$.

设 $x,y\in{}H$, 作正交分解 $x=x_M+x_\perp$, $y=y_M+y_\perp$, 则

$$
\lang{}P_Mx,y\rang=\lang{}x_M,y_M+y_\perp\rang=\lang{}x_M,y_M\rang
=\lang{}x,P_My\rang.
$$

## 8. $L^2$ 上积分算子的有界性, 共轭与紧性

设 $\Omega\subset\mathbb{R}^n$ 为有界区域, $K\in{}L^2(\Omega\times\Omega)$, 在复希尔伯特空间 $L^2(\Omega)$ 上定义

$$
(Tu)(x)=\int_\Omega K(x,y)u(y)dy.
$$

证明 $T$ 有界线性, 求共轭算子 $T^*$, 并证明 $T$ 是紧算子.

### 解答

固定 $x$, 由 Cauchy-Schwarz 不等式,

$$
|(Tu)(x)|^2=\left(\int_\Omega K(x,y)u(y)dy\right)^2
\le{}\left(\int_\Omega|K(x,y)|^2dy\right)\|u\|_2^2,
$$

即

$$
\frac{|(Tu)(x)|^2}{\|u\|_2^2}\le{}\int_\Omega|K(x,y)|^2dy\le{}M,
$$

故 $T$ 有界线性.

由共轭算子定义 $\lang{}Tu,v\rang=\lang{}u,T^*v\rang$,

$$
\lang{}Tu,v\rang=\int_\Omega u(y)\left(\int_\Omega K(x,y)v(x)dx\right)dy
=\iint_{\Omega\times\Omega}K(x,y)u(y)\bar{v}(x)dydx.
$$

于是

$$
\overline{T^*v(y)}=\int_\Omega K(x,y)\bar{v}(x)dx,
$$

即

$$
T^*v(y)=\overline{\int_\Omega K(x,y)\bar{v}(x)dx}.
$$

紧性. $L^2(\Omega\times\Omega)$ 可分, 由简单函数逼近, 可用有限秩核逼近 $K$, 设 $\|K_n-K\|_{L^2(\Omega\times\Omega)}\to0$. $K_n$ 写成

$$
K_n(x,y)=\sum_{i=1}^{N_n}a_i^{(n)}(x)b_i^{(n)}(y),
$$

则

$$
(T_nu)(x)=\sum_{i=1}^{N_n}a_i^{(n)}(x)\int_\Omega b_i^{(n)}(y)u(y)dy.
$$

$T_n$ 有限秩, 且 $\|T_n-T\|\le{}\|K_n-K\|_{L^2}\to0$, 故 $T$ 紧.
