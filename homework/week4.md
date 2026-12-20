# 1.4.2 (定理: 有限维赋范线性空间与 $\mathbb{R}^{n}$ 的等价)

设 $X$ 是 $n$ 维赋范线性空间 (数域为 $\mathbb{R}$), 证明 $X$ 与 $\mathbb{R}^n$ 在范数意义下等价.

# 1.4-2 (闭集的递减开集邻域列)

设 $B$ 是度量空间中的闭集, 证明存在一个递减开集列 $\{O_1,O_2,\cdots,O_n,\cdots\}$, 使得每个 $O_n$ 包含 $B$ 且 $\bigcap_{n=1}^{\infty}O_n=B$.

# 1.4-4 (两不相交集合的分离开集)

设 $E,F$ 是度量空间 $X$ 中的两个子集并且 $d(E,F)\stackrel{\mathrm{def}}{=}\inf_{x\in{}E,y\in{}F}d(x,y)>0$. 证明: 存在两个互不相交的开集 $O,G$ 分别包含 $E$ 和 $F$.

# 1.4-5 (上半连续与水平集闭)

设 $f(x)$ 是度量空间 $X$ 上的实函数. 如果对于任意点 $x_0\in{}X$, 有

$$
\lim_{r\to0}\sup_{x\in{}O(x_0,r)}f(x)\le{}f(x_0),
$$

就称 $f(x)$ 在 $X$ 上是上半连续的. 证明: 当 $f(x)$ 是 $X$ 上的上半连续函数时, 对任何常数 $a$, 集合 $X(f\ge{}a)\stackrel{\mathrm{def}}{=}\{x:f(x)\ge{}a\}$ 是闭集. 反之也真.

# 1.4-7 (可分空间开覆盖有可列子覆盖)

设 $X$ 是可分的度量空间, $A\subset{}X$, $\{O_\lambda:\lambda\in\Lambda\}$ 是 $A$ 的开覆盖. 证明: 可从 $\{O_\lambda:\lambda\in\Lambda\}$ 中选出至多可列个开集 $\{O_{\lambda_n}\}$, 使得 $\bigcup_nO_{\lambda_n}\supset{}A$.

# 1.4-9 ($C_{c}^{\infty}$ 在加权 $L^{p}$ 中稠密)

对 $1\le{}p<\infty$, 定义 Banach 空间

$$
L^p(\mathbb{R},e^{-t^2}dt)=\{f\;\text{在}\;\mathbb{R}\;\text{上~Lebesgue~可测}:\|f\|_p=(\int_{\mathbb{R}}|f(t)|^pe^{-t^2}dt)^{1/p}<\infty\}.
$$

证明: $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R},e^{-t^2}dt)$ 中稠密. 判断多项式全体是否为稠密集 (无须证明).

# 1.4-10 ($C_{2\pi}$ 中的稠密性)

设 $C_{2\pi}=\{f\in{}C[0,2\pi]:f(0)=f(2\pi)\}$, 并按范数 $\|f\|=\max_{0\le{}t\le2\pi}|f(t)|$ 成一赋范空间. 证明:

(i) 令 $\mathcal{P}=\{f\in{}C_{2\pi}:\text{存在多项式}\;P\;\text{使得}\;f(t)=P(t),\forall0\le{}t\le2\pi\}$, 则 $\mathcal{P}$ 在 $C_{2\pi}$ 中稠密.

(ii) $C_{2\pi}$ 在 $L^p[0,2\pi]$ ($1\le{}p<\infty$) 中稠密, 但不在 $L^\infty[0,2\pi]$ 中稠密.

(iii) 将 $C_{2\pi}$ 中函数零延拓为 $[0,4\pi]$ 上的函数, 则 $C_{2\pi}$ 在 $L^p[0,4\pi]$ ($1\le{}p<\infty$) 中不稠密.

# 1.4-12 ($C_{0}$ 可分而 $C_{b}$ 不可分)

令 $C_b(\mathbb{R})$ 为 $\mathbb{R}$ 上有界的连续函数全体构成的 Banach 空间, 它的范数 $\|x\|=\sup_{t\in\mathbb{R}}|x(t)|$. 令 $C_0(\mathbb{R})=\{f\in{}C_b(\mathbb{R}):\lim_{t\to\pm\infty}x(t)=0\}$ 为 $C_b(\mathbb{R})$ 的线性子空间. 证明:

(i) $C_0(\mathbb{R})$ 是可分的.

(ii) $C_b(\mathbb{R})$ 不是可分的.

# 1.4-13 (Hilbert 空间可分等价于可数正交基)

设 $H$ 是 Hilbert 空间, 证明 $H$ 可分等价于 $H$ 存在一组可数的正交基.

# 1.4-14 (Fourier 变换的 Riemann-Lebesgue 引理)

对 $f\in{}L^1(\mathbb{R})$, 证明:

$$
\lim_{|t|\to\infty}\int_{\mathbb{R}}f(x)e^{-i2\pi{}tx}dx=0.
$$

# 1.4-15 (平均连续性)

对 $f\in{}L^p(\mathbb{R})$, $1\le{}p<\infty$, 证明:

$$
\lim_{|h|\to0}\int_{\mathbb{R}}|f(x+h)-f(x)|^pdx=0.
$$

# 1.4-16 (完备性等价于绝对收敛级数收敛)

对赋范线性空间 $X$, 证明: $X$ 是完备的当且仅当对任意 $X$ 中点列 $\{x_n\}$, 当 $\sum_{n=1}^{\infty}\|x_n\|<\infty$ 时, $\sum_{n=1}^{\infty}x_n$ 在 $X$ 中收敛.

# 1.4-18 (Sobolev 型空间 $H$ 是 Hilbert 空间)

设 $H$ 是直线上 Lebesgue 平方可积, 且导函数也平方可积的绝对连续函数全体. 按通常的线性运算及范数

$$
\|f\|=\sqrt{\int_{\mathbb{R}}|f(t)|^2dt+\int_{\mathbb{R}}|f'(t)|^2dt},
$$

$H$ 成为赋范线性空间. 证明: $H$ 是 Hilbert 空间.

# 1.5-2 ($\alpha_{n}$ 条件下的迭代收敛)

设 $X$ 为完备度量空间, $\phi$ 是 $X$ 到自身的映射, 记

$$
\alpha_n=\sup_{x\ne{}y}\frac{d(\phi^n(x),\phi^n(y))}{d(x,y)}.
$$

(i) 若级数 $\sum_{n=1}^{\infty}\alpha_n<\infty$, 则对任何一个初值 $x_0$, 迭代程序 $\{\phi^n(x_0)\}$ 收敛于映射 $\phi$ 的唯一不动点, 并求出第 $n$ 次近似解与准确解 $\phi(x)=x$ 的逼近程度.

(ii) 若 $\inf_n\alpha_n<1$, 则 $\phi$ 有唯一的不动点. 并给出一种收敛于准确解 $\phi(x)=x$ 的迭代程序以及 $n$ 次近似解与准确解的逼近程度.

# 1.5-4 (常微分方程组解的存在唯一性)

写出并利用不动点原理证明, 关于方程组

$$
\frac{dy_k}{dx}=f_k(x,y_1,y_2,\cdots,y_n),\quad{}k=1,2,\cdots,n
$$

的解的存在性与唯一性定理.

# 1.5-5 (开球内压缩的不动点)

设从完备度量空间 $X$ 到自身的映射 $T$ 满足如下条件: 在开球 $O(x_0,r)$ ($r>0$) 内成立

$$
d(Tx,Tx')<\theta{}d(x,x'),\quad0<\theta<1,x\ne{}x',
$$

并且

$$
d(x_0,Tx_0)\le\alpha{}r.
$$

那么,

(i) 当 $\alpha$ 满足怎样的条件时, $T$ 在 $O(x_0,r)$ 内有不动点, 并且唯一?

(ii) 当 $\alpha\le1-\theta$ 时, 若 $T$ 在闭球 $B(x_0,r)$ 上连续, 则 $T$ 在 $B(x_0,r)$ 内有不动点. 这时这唯一性是否成立? 证明你的结论.

# 1.5-6 (紧集上严格压缩映射的不动点)

设 $F$ 是 $n$ 维 Euclid 空间 $\mathbb{R}^n$ 中的有界闭集, $\phi$ 是 $F$ 到自身的映射并且满足如下条件: 对于任何 $x,y\in{}F$ ($x\ne{}y$), 有

$$
d(\phi(x),\phi(y))<{}d(x,y),\quad{}x\ne{}y.
$$

证明: 映射 $\phi$ 在 $F$ 中存在唯一的不动点. 对于不闭的有界集这个事实能否成立?

# 1.5-7 (Newton 迭代法的局部收敛性)

(Newton 迭代法) 设 $f$ 是定义在 $[a,b]$ 上的二次连续可微实函数, $[a,b]$ 中点 $\bar{x}$ 满足 $f(\bar{x})=0$, $f'(\bar{x})\ne0$. 证明: 存在点 $\bar{x}$ 的一个邻域 $U$, 使得对任意 $x_0\in{}U$, 迭代序列

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)},\quad{}n=0,1,2,\cdots
$$

都收敛于 $\bar{x}$.
