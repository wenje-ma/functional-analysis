# 1.5-8 (隐函数存在定理)

设函数 $F:U\times{}V\to\mathbb{R}^{m}$, 其中 $U$ 和 $V$ 分别是 $\mathbb{R}^{n}$ 和 $\mathbb{R}^{m}$ 中的开区域, $(x_0,y_0)\in{}U\times{}V$. 如果 $F$ 在 $U\times{}V$ 中连续, 并且对于任意的 $x\in{}U$, $F(x,\cdot)$ 在 $V$ 中是连续可微的, 同时满足

$$
F(x_0,y_0)=0,\quad\det(\frac{\partial{}F}{\partial{}y})(x_0,y_0)\neq0,
$$

其中 $\frac{\partial{}F}{\partial{}y}$ 是 $F$ 关于 $y$ 的 Jacobi 矩阵. 对于 $r>0$, 令 $C(B(x_0,r),\mathbb{R}^{m})$ 表示定义在闭球 $B(x_0,r)$ 上, 取值在 $\mathbb{R}^{m}$ 中的向量值连续函数空间, 它按范数

$$
\|\phi\|=\max_{x\in{}B(x_0,r),1\le{}i\le{}m}|\phi_i(x)|,\quad\phi=(\phi_1,\dots,\phi_m),
$$

构成了一个 Banach 空间. 证明:

(i) 存在 $r>0$ 与 $\delta>0$, 使得在 $C(B(x_0,r),\mathbb{R}^{m})$ 的子集

$$
E=\{\phi\in{}C(B(x_0,r),\mathbb{R}^{m}):\,\phi(x_0)=y_0,|\phi(x)-y_0|\le\delta,\forall{}x\in{}B(x_0,r)\}
$$

中, $(T\phi)(x)=\phi(x)-(\frac{\partial{}F}{\partial{}y}(x_0,y_0))^{-1}F(x,\phi(x))$ 是良定义的压缩映射;

(ii) 存在 $x_0$ 的邻域 $U_0\subset{}U$ 以及唯一的连续函数 $\phi:U_0\to\mathbb{R}^{m}$, 满足

$$
F(x,\phi(x))=0,\forall{}x\in{}U_0,\quad\phi(x_0)=y_0.
$$

# 1.6-1 (紧度量空间的有限交性质)

设 $A$ 是紧的度量空间, $\{F_\lambda\}$ 是 $A$ 的一族闭子集, 如果 $\{F_\lambda\}$ 中任意有限个 $F_{\lambda_1},\dots,F_{\lambda_n}$ 的交集都不空, 那么 $\bigcap_\lambda{}F_\lambda$ 也不空. 反之, 如果度量空间 $A$ 具有如下性质: 对于 $A$ 中任意的闭子集族 $\{F_\lambda\}$, 从任意有限交集不空可推出 $\bigcap_\lambda{}F_\lambda$ 不空, 那么 $A$ 是紧的度量空间.

# 1.6-3 ($\mathbb{R}^{n}$ 有界子集的有限 $\epsilon$-网)

对 $\mathbb{R}^{n}$ 的有界子集 $E$ 及数 $\epsilon>0$, 给出它的一个有限 $\epsilon$-网.

# 1.6-5 (完全有界等价于有限维子空间逼近)

设 $L$ 是赋范线性空间, $A$ 是 $L$ 的有界子集. 证明: $A$ 是完全有界集的充要条件是: 对任何 $\epsilon>0$, 存在 $L$ 的有限维子空间 $M$, 使 $A$ 中每个点与 $M$ 的距离都小于 $\epsilon$.

# 1.6-6 (Hölder 空间 $C_\alpha$ 中完全有界集的充分条件)

设 $0<\alpha\le1$. $C_\alpha[a,b]$ 是由在 $[a,b]$ 上满足 Hölder 条件 $|f(x)-f(x')|\le{}M_f|x-x'|^{\alpha}$, 并且 $f(a)=0$ 的函数组成的线性空间, 其范数定义为

$$
\|f\|=\sup_{x,x'\in[a,b],x\neq{}x'}\frac{|f(x)-f(x')|}{|x-x'|^{\alpha}}.
$$

试写出 $C_\alpha[a,b]$ 中的点集是完全有界集的一些条件.

# 1.6-7 (Kolmogorov-Riesz-Fréchet 定理的必要性)

证明**定理 1.6.7 (Kolmogorov-Riesz-Fréchet 定理)** 中的必要性, 即若 $A\subset{}L^{p}(\mathbb{R})$ ($1\le{}p<\infty$) 是完全有界集, 则:

(i) $A$ 是有界集;

(ii) 对每个 $\epsilon>0$, 存在 $M>0$, 使得 $\int_{\{|x|>M\}}|f(x)|^{p}\,dm<\epsilon^{p}$, $\forall{}f\in{}A$;

(iii) 对每个 $\epsilon>0$, 存在 $\delta>0$, 使得 $\|f(x+h)-f(x)\|_{p}\le\epsilon$, $\forall{}f\in{}A$, $\forall|h|<\delta$.

# 1.6-8 ($C_0(\mathbb{R})$ 中相对列紧的充要条件)

设

$$
C_0(\mathbb{R})=\{f:\,f\;\text{在}\;\mathbb{R}\;\text{上连续且}\;\lim_{|x|\to\infty}f(x)=0\}
$$

按范数 $\|f\|=\sup_{x\in\mathbb{R}}|f(x)|$ 构成 Banach 空间. 证明 $A\subset{}C_0(\mathbb{R})$ 是相对列紧集的充要条件是 $A$ 有界, 等度连续, 且对任意 $\epsilon>0$ 存在 $N>0$, 使得 $|f(x)|\le\epsilon$ ($\forall|x|>N$, $f\in{}A$).

# 1.6-9 (相对列紧集的凸包仍相对列紧)

设 $X$ 是 Banach 空间, $A$ 是 $X$ 中的相对列紧集, 证明它的凸包 $\operatorname{co}(A)$ 也是相对列紧集.

# 1.6-10 (Grothendieck 定理)

设 $X$ 是 Banach 空间, $K$ 是 $X$ 中的相对列紧集. 证明存在 $X$ 中的点列 $\{x_n\}$, 使得 $\lim_{n\to\infty}x_n=0$, 且

$$
K\subset\{\sum_{n=1}^{\infty}a_nx_n:\,\sum_{n=1}^{\infty}|a_n|\le1\}.
$$

# 1.6-11 ($L^1$ 单位球上的线性泛函与上确界不可达)

设 $B_1=\{f\in{}L^{1}[a,b]:\,\|f\|_1\le1\}$ 是实 $L^{1}[a,b]$ 的闭单位球, $g\in{}L^{\infty}[a,b]$ 是实值函数. 对 $f\in{}B_1$, 定义 $F_g(f)=\int_a^{b}fg\,dm$. 证明 $F_g$ 在 $B_1$ 上是连续的, 并且

$$
\sup_{f\in{}B_1}F_g(f)=\|g\|_{\infty};
$$

又说明当 $g(x)=x-a$ 时, $\sup$ 不能达到.

# 1.6-12 (定理 1.6.9 的证明)

证明**定理 1.6.9 (紧度量空间上的性质)**. 即设 $X$ 是紧的度量空间, 证明:

(i) $X$ 上的连续函数是一致连续的;

(ii) $C(X)$ 按范数 $\|f\|=\max_{x\in{}X}|f(x)|$ 构成 Banach 空间;

(iii) $A\subset{}C(X)$ 是相对列紧集当且仅当 $A$ 是有界的且等度连续的.

# 1.6-16 (紧度量空间上连续映射一致连续)

设 $X$ 是紧的度量空间, $f:X\to{}Y$ 是度量空间之间的连续映射. 证明 $f$ 是一致连续的.

# 1.6-17 (Dini 定理)

设 $X$ 是紧的度量空间, $\{f_k\}$ 是 $X$ 上递增的实值连续函数列, 即 $f_k(x)\le{}f_{k+1}(x)$ ($\forall{}x\in{}X$, $k=1,2,\dots$). 若 $\{f_k\}$ 逐点收敛于连续函数 $f$, 则 $f_krightarrows{f}$ (即一致收敛于 $f$).
