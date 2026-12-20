# 1.4-8 ($C_c^\infty$ 在 $L^p$ 中稠密)

在直线 $\mathbb{R}$ 上, 证明 $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R})$ ($1\le{}p<\infty$) 中稠密.

# 1.2-3 (乘积空间上两范数与非奇异矩阵映射的拓扑同胚)

设 $L$ 是赋范线性空间, $L\times{}L$ 按照线性运算

$$
\alpha(x_1,y_1)+\beta(x_2,y_2)=(\alpha{}x_1+\beta{}x_2,\alpha{}y_1+\beta{}y_2)
$$

成为线性空间. 在 $L\times{}L$ 上定义两个范数如下:

$$
\|(x,y)\|_1=\sqrt{\|x\|^2+\|y\|^2},\quad\|(x,y)\|_2=\max\{\|x\|,\|y\|\}.
$$

(i) 证明: $(L\times{}L,\|\cdot\|_1)$ 和 $(L\times{}L,\|\cdot\|_2)$ 都是赋范线性空间.

(ii) 作 $(L\times{}L,\|\cdot\|_1)$ 到 $(L\times{}L,\|\cdot\|_2)$ 的映射:

$$
\phi:(x,y)\mapsto(x',y'),\quad(x',y')=(x,y)\begin{bmatrix}a&b\\c&d\end{bmatrix},
$$

其中矩阵 $\begin{bmatrix}a&b\\c&d\end{bmatrix}$ 是非奇异的. 证明: $\phi$ 是拓扑同胚 (即 $\phi$ 是到上的一一对应, 且 $\phi$ 和 $\phi^{-1}$ 都是连续的).

# 1.2-6 ($C_b\left(0,1\right]$ 上的上确界范数)

设 $C_b\left(0,1\right]$ 表示在半开半闭区间 $\left(0,1\right]$ 上处处连续且有界的函数全体. 对于每个 $x\in{}C_b\left(0,1\right]$, 令

$$
\|x\|=\sup_{0<{}t\le1}|x(t)|.
$$

证明:

(i) $\|x\|$ 是空间 $C_b\left(0,1\right]$ 上的范数; $C_b\left(0,1\right]$ 按 $\|\cdot\|$ 成为赋范线性空间;

(ii) 在 $C_b\left(0,1\right]$ 中点列 $\{x_n\}$ 按范数 $\|\cdot\|$ 收敛于 $x_0$ 的充要条件是 $\{x_n\}$ 在 $\left(0,1\right]$ 上一致收敛于 $x_0$.

# 1.2-10 (标准正交向量组线性无关)

设 $H$ 是内积空间. 如果 $x_1,x_2,\cdots,x_n$ 是 $H$ 中的向量, 它们满足条件 $\lang{}x_i,x_j\rang=\delta_{ij}$, 证明: $x_1,x_2,\cdots,x_n$ 是一组线性无关的向量.

# 1.2-12 (正交补的性质)

设 $H$ 是一个 Hilbert 空间.

(i) 对于 $x\in{}H$, $x\perp{}H$ 的充要条件是 $x=0$.

(ii) 对 $H$ 中的子集 $A$, $A^\perp$ 是闭的线性子空间.

(iii) 若子集 $M\subset{}N\subset{}H$, 则 $M^\perp\supset{}N^\perp$.

(iv) 对线性空间 $M\subset{}H$, $M\cap{}M^\perp=\{0\}$.

(v) 设 $L$ 是由 $H$ 的两个子集 $M$ 和 $N$ 张成的线性子空间, 证明 $L^\perp=M^\perp\cap{}N^\perp$.

# 1.3-1 (标准正交基下内积的展开式)

设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 的标准正交基. 证明: 对任何 $x,y\in{}H$,

$$
\lang{}x,y\rang=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang\bar{\lang{}y,e_\lambda\rang}.
$$

# 1.3-3 (二元三角标准正交基)

令 $L^2([0,2\pi]\times[0,2\pi])$ 上的内积为

$$
\lang{}f,g\rang=\iint_{[0,2\pi]\times[0,2\pi]}f(x,y)\bar{g(x,y)}\frac{dxdy}{4\pi^2}.
$$

证明: $\{e^{imx}e^{iny}:m,n\in\mathbb{Z}\}$ 构成 $L^2([0,2\pi]\times[0,2\pi])$ 的一组标准正交基.

# 1.3-5 (Legendre 多项式构成标准正交基)

在 $L^2[-1,1]$ 中, 函数列 $g_k(x)=x^k$ ($k=0,1,2,\cdots$) 是线性无关的. Legendre 多项式 $P_0(x)=1$, $P_n(x)=\frac{1}{2^nn!}\frac{d^n}{dx^n}(x^2-1)^n$ ($n=1,2,\cdots$) 是 $L^2[-1,1]$ 中的正交多项式系. 证明: 单位化后 $h_0(x)=\frac{1}{\sqrt2}$, $h_n(x)=\frac{1}{2^nn!}\sqrt{\frac{2n+1}{2}}\frac{d^n}{dx^n}(x^2-1)^n$ 是 $\{g_k\}$ 经过 Gram-Schmidt 过程得到的标准正交向量系, 且是一组标准正交基.

# 1.3-7 (带权 $L^2$ 空间是 Hilbert 空间)

设 $\omega(t)$ 是 $\mathbb{R}$ 上 Lebesgue 可积的非负函数. 令

$$
H=\{f\;\text{是}\;\mathbb{R}\;\text{上~Lebesgue~可测函数:}\int_{\mathbb{R}}|f(t)|^2\omega(t)\,dt<\infty\}.
$$

证明: $H$ 按通常函数的线性运算以及内积

$$
\lang{}f,g\rang=\int_{\mathbb{R}}f(t)\bar{g(t)}\omega(t)\,dt,\quad\forall{}f,g\in{}H
$$

成为 Hilbert 空间.

# 1.3-8 (标准正交系重排后 Fourier 级数极限不变)

设 $\mathfrak{F}=\{e_1,e_2,\cdots,e_n,\cdots\}$ 是 Hilbert 空间 $(H,\lang\cdot,\cdot\rang)$ 的一组标准正交系, 将 $\mathfrak{F}$ 重排成另一个序列 $\{e_1',e_2',\cdots,e_n',\cdots\}$. 证明: 对于 $x\in{}H$,

$$
\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k\rang{}e_k=\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k'\rang{}e_k'.
$$

# 1.3-10 (完全但不完备的标准正交系)

令 $f_0=1+\sum_{n=1}^{\infty}\frac{1}{n}(\cos{}nx+\sin{}nx)$. 设 $H$ 是 $L^2[0,2\pi]$ 中由

$$
\{f_0,\cos{}x,\sin{}x,\cdots,\cos{}nx,\sin{}nx,\cdots\}
$$

张成的线性子空间. 给出 $H$ 中的一组完全标准正交系, 但不是完备的.
