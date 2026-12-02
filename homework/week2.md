# week2

> **定义 1.1.2 (极限)**
> 
> 设 $(X,d)$ 是度量空间, $\{x_n\}_{n=1}^\infty$ 是 $X$ 中点列, $x_0\in{}X$, 若 $\lim_{n\to\infty}d(x_n,x_0)=0$, 则称点列 $\{x_n\}_{n=1}^\infty$ 按照度量 $d$ 收敛于 $x_0$, 记为 $\lim_{n\to\infty}x_n=x_0$.

> **定义 1.2.2 (半范数与范数)**
> 
> 记 $\mathbb{K}$ 是实数域 $\mathbb{R}$ 或复数域 $\mathbb{C}$. 对于 $\mathbb{K}$ 上的线性空间 $X$, 若每个向量 $x$ 都对应一个实数 $\left\|x\right\|$, 满足: (i) $\left\|x\right\|\ge0$; (ii) $\left\|\alpha{}x\right\|=\left|\alpha\right|\left\|x\right\|$; (iii) $\left\|x+y\right\|\le\left\|x\right\|+\left\|y\right\|$, 则称 $\left\|\cdot\right\|$ 为半范数. 若还满足 $\left\|x\right\|=0$ 当且仅当 $x=0$, 则称 $\left\|\cdot\right\|$ 为范数, $(X,\left\|\cdot\right\|)$ 称为赋范线性空间. 范数诱导度量 $d(x,y)=\left\|x-y\right\|$.

> **定理 1.2.2 (勾股定理, Pythagoras 定理)**
> 
> 对内积空间 $H$ 中两个元素 $x,y$, 若 $x\perp{}y$, 则 $\left\|x+y\right\|^2=\left\|x\right\|^2+\left\|y\right\|^2$.

> **定义 1.2.3 (内积空间)**
> 
> 记 $\mathbb{K}$ 是实数域 $\mathbb{R}$ 或复数域 $\mathbb{C}$. 对于 $\mathbb{K}$ 上的线性空间 $H$, 如果任何两个向量 $x,y$ 都对应一个数 $\lang{}x,y\rang\in\mathbb{K}$, 满足: (i) 共轭对称性 $\lang{}x,y\rang=\overline{\lang{}y,x\rang}$; (ii) 对第一变元的线性性 $\lang\alpha{}x+\beta{}y,z\rang=\alpha\lang{}x,z\rang+\beta\lang{}y,z\rang$; (iii) 正定性 $\lang{}x,x\rang\ge0$ 且 $\lang{}x,x\rang=0$ 当且仅当 $x=0$, 则称 $\lang\cdot,\cdot\rang$ 是 $H$ 中的内积, 称 $H$ 是内积空间.

> **引理 1.2.3 (Cauchy-Schwarz 不等式)**
> 
> 设 $H$ 是内积空间, $x,y\in{}H$, 则 $\left|\lang{}x,y\rang\right|^2\le\lang{}x,x\rang\lang{}y,y\rang$.

> **引理 1.2.4 (内积的连续性)**
> 
> 设 $H$ 是内积空间, 则内积关于两个变元是连续的: 当 $x_n\to{}x$, $y_n\to{}y$ 时, 有 $\lang{}x_n,y_n\rang\to\lang{}x,y\rang$.

> **例 1.2.8 ($L^p(E)$ 是 Banach 空间)**
> 
> 设 $E$ 是 Euclid 空间 $\mathbb{R}^k$ 的 Lebesgue 可测集, $1\le{}p<\infty$, 则 $L^p(E)$ 按范数 $\left\|f\right\|_p=(\int_E\left|f\right|^p\,\mathrm{d}m)^{1/p}$ 是赋范线性空间, 且该范数诱导的度量是完备的, 即 $L^p(E)$ 是 Banach 空间.

> **定义 1.3.1 (正交系与标准正交系)**
> 
> 设 $\mathfrak{F}$ 是内积空间 $H$ 中的一族非零向量. (i) 如果 $\mathfrak{F}$ 中任何两个不同的向量都正交, 就称 $\mathfrak{F}$ 是 $H$ 的正交系; (ii) 如果正交系 $\mathfrak{F}$ 中每个向量的范数都等于 $1$, 就称 $\mathfrak{F}$ 是标准正交系 (规范正交系).

> **定理 1.3.1 (Bessel 不等式)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系. 对每个 $x\in{}H$, 其 Fourier 系数 $\{\lang{}x,e_\lambda\rang:\lambda\in\Lambda\}$ 中最多只有可列个不为零, 且 $\sum_{\lambda\in\Lambda}\left|\lang{}x,e_\lambda\rang\right|^2\le\left\|x\right\|^2$.

> **定理 1.3.2 (标准正交基的等价条件)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系, 下列命题等价: (i) 对任意 $x\in{}H$, $x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda$; (ii) $\overline{\operatorname{span}\{e_\lambda:\lambda\in\Lambda\}}=H$; (iii) $\mathfrak{F}$ 是完全的, 即若 $x\in{}H$ 满足 $x\perp{}e_\lambda$ ($\forall\lambda\in\Lambda$), 则 $x=0$; (iv) $\mathfrak{F}$ 是完备的, 即对任意 $x\in{}H$, Parseval 等式 $\left\|x\right\|^2=\sum_{\lambda\in\Lambda}\left|\lang{}x,e_\lambda\rang\right|^2$ 成立. 满足上述条件之一的标准正交系称为 $H$ 中的标准正交基.

> **例 1.3.3 (三角多项式标准正交系)**
> 
> 在实 (或复) 周期函数空间 $L^2[0,2\pi]$ 中, 规定内积 $\lang{}f,g\rang=\frac{1}{2\pi}\int_0^{2\pi}f(x)\overline{g(x)}\,\mathrm{d}x$, 则 $\{1,\sqrt2\cos{}x,\sqrt2\sin{}x,\sqrt2\cos2x,\sqrt2\sin2x,\cdots,\sqrt2\cos{}nx,\sqrt2\sin{}nx,\cdots\}$ 组成 $L^2[0,2\pi]$ 的标准正交系.

> **例 1.3.7 ($e^{inx}$ 构成标准正交基)**
> 
> 在复空间 $L^2[0,2\pi]$ 中, $\{e^{inx}:n\in\mathbb{Z}\}$ 是一组标准正交基.

> **注 1.4.1 ($L^p(\mathbb{R})$ 中的稠密子集)**
> 
> 类似地, 可得 $L^p(\mathbb{R})$ ($1\le{}p<\infty$) 中的简单函数全体, 阶梯函数全体以及 $C_c^\infty(\mathbb{R})$ 均是稠密子集.

> **定义 1.4.5 (稠密性)**
> 
> 在度量空间 $(X,d)$ 中, 对于 $X$ 中一个子集 $A$, 称 $A$ 在 $X$ 中稠密是指 $X\subset\overline{A}$ (即 $\overline{A}=X$).

> **例 1.4.6 ($L^p$ 中的稠密子集)**
> 
> 对直线上有界闭区间 $[a,b]$ 及 $1\le{}p<\infty$, $L^p[a,b]$ 中的简单函数全体, 阶梯函数全体, $C_c^\infty(a,b)$, $C[a,b]$ 以及多项式全体 $P$ 均是 $L^p[a,b]$ 的稠密子集.

## 1.4-8 ($C_c^\infty$ 在 $L^p$ 中稠密)

在直线 $\mathbb{R}$ 上, 证明 $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R})$ ($1\le{}p<\infty$) 中稠密.

### 解答 1.4-8

先化归为逼近简单函数. 由**定义 1.4.5 (稠密性)**, 只需证明: 对任意 $f\in{}L^p(\mathbb{R})$ 与任意 $\varepsilon>0$, 存在 $\varphi\in{}C_c^\infty(\mathbb{R})$ 使 $\left\|f-\varphi\right\|_p<\varepsilon$. 由**注 1.4.1 ($L^p(\mathbb{R})$ 中的稠密子集)**, 简单函数全体在 $L^p(\mathbb{R})$ 中稠密. 于是由稠密的传递性, 只需证明每个简单函数都能被 $C_c^\infty(\mathbb{R})$ 中函数以任意 $L^p$ 精度逼近.

再用卷积磨光逼近特征函数. 设 $E\subset\mathbb{R}$ 是有限测度 Lebesgue 可测集. 由可测集的紧-开逼近与卷积磨光, 存在紧集 $K\subset{}E$, 开集 $U\supset{}E$ 以及 $\psi\in{}C_c^\infty(\mathbb{R})$, 使 $m(U\setminus{}K)<(\frac{\varepsilon}{2})^p$, 且 $0\le\psi\le1$, $\psi\equiv1$ 于 $K$, $\operatorname{supp}\psi\subset{}U$. 于是 $\chi_E-\psi$ 只可能在 $U\setminus{}K$ 上非零, 且 $\left|\chi_E-\psi\right|\le1$, 故

$$
\left\|\chi_E-\psi\right\|_p^p=\int_{U\setminus{}K}\left|\chi_E-\psi\right|^p\,\mathrm{d}m\le{}m(U\setminus{}K)<(\frac{\varepsilon}{2})^p,
$$

即 $\left\|\chi_E-\psi\right\|_p<\frac{\varepsilon}{2}$. 故特征函数可被 $C_c^\infty$ 函数逼近.

最后用线性性逼近一般简单函数. 设 $\Phi=\sum_{i=1}^sc_i\chi_{E_i}$ 是简单函数, 其中每个 $E_i$ 有限测度. 对每个 $i$, 按上面的逼近取 $\psi_i\in{}C_c^\infty(\mathbb{R})$ 使 $\left\|\chi_{E_i}-\psi_i\right\|_p<\frac{\varepsilon}{2s(\left|c_i\right|+1)}$. 令 $\varphi=\sum_{i=1}^sc_i\psi_i$, 则 $\varphi\in{}C_c^\infty(\mathbb{R})$ (有限个紧支集光滑函数的线性组合仍紧支光滑). 由**定义 1.2.2 (半范数与范数)** (iii) 范数的三角不等式,

$$
\left\|\Phi-\varphi\right\|_p=\left\|\sum_{i=1}^sc_i(\chi_{E_i}-\psi_i)\right\|_p\le\sum_{i=1}^s\left|c_i\right|\left\|\chi_{E_i}-\psi_i\right\|_p<\frac{\varepsilon}{2}.
$$

故每个简单函数都可被 $C_c^\infty$ 函数以任意精度逼近.

$\blacksquare$

## 1.2-3 (乘积空间上两范数与非奇异矩阵映射的拓扑同胚)

设 $L$ 是赋范线性空间, $L\times{}L$ 按照线性运算

$$
\alpha(x_1,y_1)+\beta(x_2,y_2)=(\alpha{}x_1+\beta{}x_2,\alpha{}y_1+\beta{}y_2)
$$

成为线性空间. 在 $L\times{}L$ 上定义两个范数如下:

$$
\left\|(x,y)\right\|_1=\sqrt{\left\|x\right\|^2+\left\|y\right\|^2},\quad\left\|(x,y)\right\|_2=\max\{\left\|x\right\|,\left\|y\right\|\}.
$$

(i) 证明: $(L\times{}L,\left\|\cdot\right\|_1)$ 和 $(L\times{}L,\left\|\cdot\right\|_2)$ 都是赋范线性空间.

(ii) 作 $(L\times{}L,\left\|\cdot\right\|_1)$ 到 $(L\times{}L,\left\|\cdot\right\|_2)$ 的映射:

$$
\varphi:(x,y)\mapsto(x',y'),\quad(x',y')=(x,y)\begin{bmatrix}a&b\\c&d\end{bmatrix},
$$

其中矩阵 $\begin{bmatrix}a&b\\c&d\end{bmatrix}$ 是非奇异的. 证明: $\varphi$ 是拓扑同胚 (即 $\varphi$ 是到上的一一对应, 且 $\varphi$ 和 $\varphi^{-1}$ 都是连续的).

### 解答 1.2-3

(i) 先验证 $\left\|\cdot\right\|_1$. 由**定义 1.2.2 (半范数与范数)** 逐条验证. 非负性: 由 $L$ 的范数非负, $\left\|(x,y)\right\|_1=\sqrt{\left\|x\right\|^2+\left\|y\right\|^2}\ge0$. 正定性: $\left\|(x,y)\right\|_1=0$ 当且仅当 $\left\|x\right\|=\left\|y\right\|=0$, 当且仅当 $x=0$ 且 $y=0$, 当且仅当 $(x,y)=(0,0)$. 齐次性: 由 $L$ 中范数的齐次性 (**定义 1.2.2 (半范数与范数)** (ii)),

$$
\left\|\alpha(x,y)\right\|_1=\sqrt{\left\|\alpha{}x\right\|^2+\left\|\alpha{}y\right\|^2}=\sqrt{\left|\alpha\right|^2\left\|x\right\|^2+\left|\alpha\right|^2\left\|y\right\|^2}=\left|\alpha\right|\left\|(x,y)\right\|_1.
$$

三角不等式: 由 $L$ 中范数的三角不等式 (**定义 1.2.2 (半范数与范数)** (iii)), $\left\|x+x'\right\|\le\left\|x\right\|+\left\|x'\right\|$, $\left\|y+y'\right\|\le\left\|y\right\|+\left\|y'\right\|$. 由 Euclid 范数的三角不等式,

$$
\left\|(x,y)+(x',y')\right\|_1=\sqrt{\left\|x+x'\right\|^2+\left\|y+y'\right\|^2}\le\sqrt{(\left\|x\right\|+\left\|x'\right\|)^2+(\left\|y\right\|+\left\|y'\right\|)^2}\le\sqrt{\left\|x\right\|^2+\left\|y\right\|^2}+\sqrt{\left\|x'\right\|^2+\left\|y'\right\|^2}.
$$

故 $\left\|\cdot\right\|_1$ 满足**定义 1.2.2 (半范数与范数)** 的全部条件, 是范数.

再验证 $\left\|\cdot\right\|_2$. 非负性与正定性: $\left\|(x,y)\right\|_2=\max\{\left\|x\right\|,\left\|y\right\|\}\ge0$, 且它为零当且仅当 $\left\|x\right\|=\left\|y\right\|=0$, 当且仅当 $(x,y)=(0,0)$. 齐次性:

$$
\left\|\alpha(x,y)\right\|_2=\max\{\left\|\alpha{}x\right\|,\left\|\alpha{}y\right\|\}=\left|\alpha\right|\max\{\left\|x\right\|,\left\|y\right\|\}=\left|\alpha\right|\left\|(x,y)\right\|_2.
$$

三角不等式: 由 $L$ 中范数的三角不等式 (**定义 1.2.2 (半范数与范数)** (iii)), $\left\|x+x'\right\|\le\left\|x\right\|+\left\|x'\right\|$, $\left\|y+y'\right\|\le\left\|y\right\|+\left\|y'\right\|$, 故

$$
\left\|(x,y)+(x',y')\right\|_2=\max\{\left\|x+x'\right\|,\left\|y+y'\right\|\}\le\max\{\left\|x\right\|+\left\|x'\right\|,\left\|y\right\|+\left\|y'\right\|\}\le\max\{\left\|x\right\|,\left\|y\right\|\}+\max\{\left\|x'\right\|,\left\|y'\right\|\}.
$$

故 $\left\|\cdot\right\|_2$ 也是范数. 因此 $(L\times{}L,\left\|\cdot\right\|_1)$ 与 $(L\times{}L,\left\|\cdot\right\|_2)$ 都是赋范线性空间.

$\blacksquare$

(ii) 先证 $\varphi$ 是到上的一一对应. 记 $A=\begin{bmatrix}a&b\\c&d\end{bmatrix}$. 由非奇异矩阵可逆, $A$ 非奇异蕴含 $A^{-1}$ 存在. 对任意 $(x',y')\in{}L\times{}L$, 令 $(x,y)=(x',y')A^{-1}$, 则 $\varphi(x,y)=(x,y)A=(x',y')A^{-1}A=(x',y')$, 故 $\varphi$ 是到上的. 又若 $\varphi(x,y)=\varphi(u,v)$, 则 $(x,y)A=(u,v)A$, 两边右乘 $A^{-1}$ 得 $(x,y)=(u,v)$, 故 $\varphi$ 是一一的.

再证 $\varphi$ 连续. 由**定义 1.1.2 (极限)**, 只需证明: 若 $(x_n,y_n)\to(x,y)$ 按 $\left\|\cdot\right\|_1$, 则 $\varphi(x_n,y_n)\to\varphi(x,y)$ 按 $\left\|\cdot\right\|_2$. 由 $\left\|\cdot\right\|_1$ 的定义, $\left\|x_n-x\right\|\to0$ 且 $\left\|y_n-y\right\|\to0$, 故 $\delta_n=\max\{\left\|x_n-x\right\|,\left\|y_n-y\right\|\}\to0$. 由 $L$ 中范数的三角不等式与齐次性 (**定义 1.2.2 (半范数与范数)** (ii)(iii)),

$$
\left\|\varphi(x_n,y_n)-\varphi(x,y)\right\|_2=\max\{\left\|a(x_n-x)+b(y_n-y)\right\|,\left\|c(x_n-x)+d(y_n-y)\right\|\}\le\max\{(\left|a\right|+\left|b\right|)\delta_n,(\left|c\right|+\left|d\right|)\delta_n\}\to0.
$$

故 $\varphi$ 连续. 最后证 $\varphi^{-1}$ 连续: $\varphi^{-1}(x',y')=(x',y')A^{-1}$, 而 $A^{-1}$ 也是非奇异矩阵, 对 $\varphi^{-1}$ 重复上面 $\varphi$ 的论证即得 $\varphi^{-1}$ 连续. 综上, $\varphi$ 是到上的一一对应且 $\varphi,\varphi^{-1}$ 均连续, 故 $\varphi$ 是拓扑同胚.

$\blacksquare$

## 1.2-6 ($C_b(0,1]$ 上的上确界范数)

设 $C_b(0,1]$ 表示在半开半闭区间 $(0,1]$ 上处处连续且有界的函数全体. 对于每个 $x\in{}C_b(0,1]$, 令

$$
\left\|x\right\|=\sup_{0<{}t\le1}\left|x(t)\right|.
$$

证明:

(i) $\left\|x\right\|$ 是空间 $C_b(0,1]$ 上的范数; $C_b(0,1]$ 按 $\left\|\cdot\right\|$ 成为赋范线性空间;

(ii) 在 $C_b(0,1]$ 中点列 $\{x_n\}$ 按范数 $\left\|\cdot\right\|$ 收敛于 $x_0$ 的充要条件是 $\{x_n\}$ 在 $(0,1]$ 上一致收敛于 $x_0$.

### 解答 1.2-6

(i) $C_b(0,1]$ 按通常函数的线性运算成为线性空间, 因为两个有界连续函数的线性组合仍是有界连续函数. 由**定义 1.2.2 (半范数与范数)** 逐条验证范数公理. 非负性: $\left\|x\right\|=\sup_{0<{}t\le1}\left|x(t)\right|\ge0$. 正定性: $\left\|x\right\|=0$ 当且仅当 $\left|x(t)\right|=0$ 对一切 $0<{}t\le1$ 成立, 当且仅当 $x\equiv0$. 齐次性: 由**定义 1.2.2 (半范数与范数)** (ii),

$$
\left\|\alpha{}x\right\|=\sup_{0<{}t\le1}\left|\alpha{}x(t)\right|=\left|\alpha\right|\sup_{0<{}t\le1}\left|x(t)\right|=\left|\alpha\right|\left\|x\right\|.
$$

三角不等式: 对任意 $x,y\in{}C_b(0,1]$ 与 $t\in(0,1]$, 由实数三角不等式,

$$
\left|x(t)+y(t)\right|\le\left|x(t)\right|+\left|y(t)\right|\le\left\|x\right\|+\left\|y\right\|.
$$

右端与 $t$ 无关, 对 $t$ 取上确界即得 $\left\|x+y\right\|\le\left\|x\right\|+\left\|y\right\|$. 故 $\left\|\cdot\right\|$ 是 $C_b(0,1]$ 上的范数, $C_b(0,1]$ 按 $\left\|\cdot\right\|$ 成为赋范线性空间.

$\blacksquare$

(ii) 由**定义 1.1.2 (极限)**, $\{x_n\}$ 按范数 $\left\|\cdot\right\|$ 收敛于 $x_0$ 当且仅当

$$
\left\|x_n-x_0\right\|=\sup_{0<{}t\le1}\left|x_n(t)-x_0(t)\right|\to0.
$$

而该式正是 $\{x_n\}$ 在 $(0,1]$ 上一致收敛于 $x_0$ 的定义. 故按范数收敛与一致收敛等价.

$\blacksquare$

## 1.2-10 (标准正交向量组线性无关)

设 $H$ 是内积空间. 如果 $x_1,x_2,\cdots,x_n$ 是 $H$ 中的向量, 它们满足条件 $\lang{}x_i,x_j\rang=\delta_{ij}$, 证明: $x_1,x_2,\cdots,x_n$ 是一组线性无关的向量.

### 解答 1.2-10

设 $\sum_{i=1}^nc_ix_i=0$, 其中 $c_i\in\mathbb{K}$. 对任意固定的 $j\in\{1,2,\cdots,n\}$, 两边与 $x_j$ 取内积. 由**定义 1.2.3 (内积空间)** (ii) 内积对第一变元的线性性,

$$
0=\lang\sum_{i=1}^nc_ix_i,x_j\rang=\sum_{i=1}^nc_i\lang{}x_i,x_j\rang=\sum_{i=1}^nc_i\delta_{ij}=c_j.
$$

因 $j$ 任意, 故 $\sum_{i=1}^nc_ix_i=0$ 蕴含一切 $c_j=0$. 由线性无关组的定义, $x_1,x_2,\cdots,x_n$ 是一组线性无关的向量.

$\blacksquare$

## 1.2-12 (正交补的性质)

设 $H$ 是一个 Hilbert 空间.

(i) 对于 $x\in{}H$, $x\perp{}H$ 的充要条件是 $x=0$.

(ii) 对 $H$ 中的子集 $A$, $A^\perp$ 是闭的线性子空间.

(iii) 若子集 $M\subset{}N\subset{}H$, 则 $M^\perp\supset{}N^\perp$.

(iv) 对线性空间 $M\subset{}H$, $M\cap{}M^\perp=\{0\}$.

(v) 设 $L$ 是由 $H$ 的两个子集 $M$ 和 $N$ 张成的线性子空间, 证明 $L^\perp=M^\perp\cap{}N^\perp$.

### 解答 1.2-12

由正交补的定义, 以下记 $x\perp{}A$ 为 $x$ 与 $A$ 中每个元素正交, 并记 $A^\perp=\{x\in{}H:x\perp{}A\}$.

(i) 先证充分性: 若 $x=0$, 则对任意 $y\in{}H$, 由内积对第一变元的线性性 (**定义 1.2.3 (内积空间)** (ii)), $\lang0,y\rang=0$, 故 $x\perp{}H$. 再证必要性: 若 $x\perp{}H$, 特别地 $x\perp{}x$, 即 $\lang{}x,x\rang=0$. 由**定义 1.2.3 (内积空间)** (iii) 的正定性, $x=0$. 故 $x\perp{}H$ 当且仅当 $x=0$.

$\blacksquare$

(ii) 先证 $A^\perp$ 是线性子空间: 设 $x_1,x_2\in{}A^\perp$, $\alpha,\beta\in\mathbb{K}$. 对任意 $y\in{}A$, 由内积对第一变元的线性性,

$$
\lang\alpha{}x_1+\beta{}x_2,y\rang=\alpha\lang{}x_1,y\rang+\beta\lang{}x_2,y\rang=\alpha\cdot0+\beta\cdot0=0,
$$

故 $\alpha{}x_1+\beta{}x_2\in{}A^\perp$, 即 $A^\perp$ 对线性组合封闭. 再证 $A^\perp$ 是闭的: 设 $x_n\in{}A^\perp$ 且 $x_n\to{}x$ (按内积诱导的范数). 对任意 $y\in{}A$, 由**引理 1.2.4 (内积的连续性)**, $\lang{}x,y\rang=\lim_{n\to\infty}\lang{}x_n,y\rang=0$, 故 $x\in{}A^\perp$. 故 $A^\perp$ 是闭的线性子空间.

$\blacksquare$

(iii) 设 $x\in{}N^\perp$, 则 $x\perp{}y$ 对一切 $y\in{}N$ 成立. 由 $M\subset{}N$, $N$ 中每个元素都属于 $M$ 这一条件自动成立 (集合论的直接事实), 故 $x\perp{}y$ 对一切 $y\in{}M$ 也成立, 即 $x\in{}M^\perp$. 故 $N^\perp\subset{}M^\perp$, 即 $M^\perp\supset{}N^\perp$.

$\blacksquare$

(iv) 设 $x\in{}M\cap{}M^\perp$. 则 $x\in{}M$ 且 $x\perp{}M$, 特别地 $x\perp{}x$, 即 $\lang{}x,x\rang=0$. 由**定义 1.2.3 (内积空间)** (iii) 的正定性, $x=0$. 故 $M\cap{}M^\perp=\{0\}$.

$\blacksquare$

(v) 由题设 $L=\operatorname{span}(M\cup{}N)$ 是 $M\cup{}N$ 中元素的有限线性组合全体. 对任意 $z\in{}H$, 由内积对第一变元的线性性 (**定义 1.2.3 (内积空间)** (ii)), $\lang{}z,\cdot\rang$ 在有限线性组合上为零当且仅当它在每个基元上为零, 故

$$
z\in{}L^\perp\Leftrightarrow\lang{}z,w\rang=0\quad(\forall{}w\in{}L)\Leftrightarrow\lang{}z,m\rang=0\,(\forall{}m\in{}M)\;\text{且}\;\lang{}z,n\rang=0\,(\forall{}n\in{}N)\Leftrightarrow{}z\in{}M^\perp\;\text{且}\;z\in{}N^\perp\Leftrightarrow{}z\in{}M^\perp\cap{}N^\perp.
$$

故 $L^\perp=M^\perp\cap{}N^\perp$.

$\blacksquare$

## 1.3-1 (标准正交基下内积的展开式)

设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 的标准正交基. 证明: 对任何 $x,y\in{}H$,

$$
\lang{}x,y\rang=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang\overline{\lang{}y,e_\lambda\rang}.
$$

### 解答 1.3-1

由**定理 1.3.2 (标准正交基的等价条件)** (i), 对任何 $x,y\in{}H$ 有 Fourier 展开

$$
x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda,\quad{}y=\sum_{\mu\in\Lambda}\lang{}y,e_\mu\rang{}e_\mu.
$$

由**引理 1.2.4 (内积的连续性)**, 内积可换入级数. 再由**定义 1.2.3 (内积空间)** (ii) 对第一变元的线性性与 (i) 共轭对称性,

$$
\lang{}x,y\rang=\lang\sum_{\lambda}\lang{}x,e_\lambda\rang{}e_\lambda,\sum_{\mu}\lang{}y,e_\mu\rang{}e_\mu\rang=\sum_{\lambda,\mu}\lang{}x,e_\lambda\rang\overline{\lang{}y,e_\mu\rang}\lang{}e_\lambda,e_\mu\rang.
$$

由 $\mathfrak{F}$ 是标准正交系 (**定义 1.3.1 (正交系与标准正交系)**), $\lang{}e_\lambda,e_\mu\rang=\delta_{\lambda\mu}$, 故上式中仅 $\lambda=\mu$ 的项保留, 得

$$
\lang{}x,y\rang=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang\overline{\lang{}y,e_\lambda\rang}.
$$

$\blacksquare$

## 1.3-3 (二元三角标准正交基)

令 $L^2([0,2\pi]\times[0,2\pi])$ 上的内积为

$$
\lang{}f,g\rang=\iint_{[0,2\pi]\times[0,2\pi]}f(x,y)\overline{g(x,y)}\frac{\mathrm{d}x\mathrm{d}y}{4\pi^2}.
$$

证明: $\{e^{imx}e^{iny}:m,n\in\mathbb{Z}\}$ 构成 $L^2([0,2\pi]\times[0,2\pi])$ 的一组标准正交基.

### 解答 1.3-3

先证标准正交性. 对任意 $m,n,m',n'\in\mathbb{Z}$, 被积函数在乘积测度下绝对可积, 由 Fubini 定理,

$$
\lang{}e^{imx}e^{iny},e^{im'x}e^{in'y}\rang=\frac{1}{4\pi^2}\int_0^{2\pi}\int_0^{2\pi}e^{i(m-m')x}e^{i(n-n')y}\,\mathrm{d}x\mathrm{d}y=(\frac{1}{2\pi}\int_0^{2\pi}e^{i(m-m')x}\,\mathrm{d}x)(\frac{1}{2\pi}\int_0^{2\pi}e^{i(n-n')y}\,\mathrm{d}y).
$$

由**例 1.3.7 ($e^{inx}$ 构成标准正交基)**, $\{e^{ikx}\}_{k\in\mathbb{Z}}$ 是 $L^2[0,2\pi]$ 的标准正交系, 即 $\frac{1}{2\pi}\int_0^{2\pi}e^{ikx}\,\mathrm{d}x=\delta_{k0}$. 故上式 $=\delta_{mm'}\delta_{nn'}$. 由**定义 1.3.1 (正交系与标准正交系)**, $\{e^{imx}e^{iny}:m,n\in\mathbb{Z}\}$ 是 $L^2([0,2\pi]\times[0,2\pi])$ 的标准正交系.

再证完全性. 设 $f\in{}L^2([0,2\pi]\times[0,2\pi])$ 且 $f\perp{}e^{imx}e^{iny}$ 对一切 $m,n\in\mathbb{Z}$ 成立. 由 Fubini 定理,

$$
0=\lang{}f,e^{imx}e^{iny}\rang=\frac{1}{2\pi}\int_0^{2\pi}(\frac{1}{2\pi}\int_0^{2\pi}f(x,y)e^{-imx}\,\mathrm{d}x)e^{-iny}\,\mathrm{d}y.
$$

记 $c_m(y)=\frac{1}{2\pi}\int_0^{2\pi}f(x,y)e^{-imx}\,\mathrm{d}x$, 即 $f(\cdot,y)$ 关于 $\{e^{imx}\}$ 的 Fourier 系数. 由**引理 1.2.3 (Cauchy-Schwarz 不等式)**, $\left|c_m(y)\right|^2\le\frac{1}{2\pi}\int_0^{2\pi}\left|f(x,y)\right|^2\,\mathrm{d}x$, 对 $y$ 积分并再次用 Fubini 定理 得

$$
\int_0^{2\pi}\left|c_m(y)\right|^2\,\mathrm{d}y\le\frac{1}{2\pi}\int_0^{2\pi}\int_0^{2\pi}\left|f(x,y)\right|^2\,\mathrm{d}x\mathrm{d}y<\infty,
$$

故 $c_m\in{}L^2[0,2\pi]$. 而上面的等式说明 $c_m\perp{}e^{iny}$ 于 $L^2[0,2\pi]$ 对一切 $n$ 成立. 由**例 1.3.7 ($e^{inx}$ 构成标准正交基)**, $\{e^{iny}\}$ 是 $L^2[0,2\pi]$ 的标准正交基, 由**定理 1.3.2 (标准正交基的等价条件)** (iii), 它完全, 故 $c_m=0$ 几乎处处成立. 此对每个 $m$ 成立. 再由**例 1.3.7 ($e^{inx}$ 构成标准正交基)** 在 $x$ 变量上的完全性 (即**定理 1.3.2 (标准正交基的等价条件)** (iii)), 对几乎处处每个 $y$, $f(\cdot,y)$ 的所有 Fourier 系数为零蕴含 $f(\cdot,y)=0$ 几乎处处于 $x$, 即 $f=0$ 几乎处处于 $[0,2\pi]\times[0,2\pi]$. 故该标准正交系完全, 由**定理 1.3.2 (标准正交基的等价条件)** 它是 $L^2([0,2\pi]\times[0,2\pi])$ 的一组标准正交基.

$\blacksquare$

## 1.3-5 (Legendre 多项式构成标准正交基)

在 $L^2[-1,1]$ 中, 函数列 $g_k(x)=x^k$ ($k=0,1,2,\cdots$) 是线性无关的. Legendre 多项式 $P_0(x)=1$, $P_n(x)=\frac{1}{2^nn!}\frac{\mathrm{d}^n}{\mathrm{d}x^n}(x^2-1)^n$ ($n=1,2,\cdots$) 是 $L^2[-1,1]$ 中的正交多项式系. 证明: 单位化后 $h_0(x)=\frac{1}{\sqrt2}$, $h_n(x)=\frac{1}{2^nn!}\sqrt{\frac{2n+1}{2}}\frac{\mathrm{d}^n}{\mathrm{d}x^n}(x^2-1)^n$ 是 $\{g_k\}$ 经过 Gram-Schmidt 过程得到的标准正交向量系, 且是一组标准正交基.

### 解答 1.3-5

(i) Legendre 多项式 $P_n$ 是 $L^2[-1,1]$ 中的正交多项式系, 而单位化后的 $h_n$ 正是 $\{g_k\}$ 经过 Gram-Schmidt 过程得到的标准正交向量系. 故对 $i\neq{}j$, $\lang{}h_i,h_j\rang=0$, 且 $\left\|h_i\right\|=1$. 由**定义 1.3.1 (正交系与标准正交系)**, $\{h_n:n=0,1,\cdots,N\}$ 是 $L^2[-1,1]$ 中的标准正交系.

$\blacksquare$

(ii) $h_n$ 是 $n$ 次多项式. 由 Gram-Schmidt 过程不改变张成空间, $\operatorname{span}\{h_0,\cdots,h_N\}=\operatorname{span}\{g_0,\cdots,g_N\}=\operatorname{span}\{1,x,\cdots,x^N\}$. 令 $N\to\infty$ 得

$$
\overline{\operatorname{span}\{h_n:n=0,1,\cdots\}}=\overline{\operatorname{span}\{1,x,x^2,\cdots\}}=\overline{P},
$$

其中 $P$ 是多项式全体. 由**例 1.4.6 ($L^p$ 中的稠密子集)**, 多项式全体 $P$ 在 $L^2[-1,1]$ 中稠密, 故 $\overline{\operatorname{span}\{h_n\}}=L^2[-1,1]$. 由**定理 1.3.2 (标准正交基的等价条件)** (ii), $\{h_n:n=0,1,\cdots\}$ 是 $L^2[-1,1]$ 的一组标准正交基.

$\blacksquare$

## 1.3-7 (带权 $L^2$ 空间是 Hilbert 空间)

设 $\omega(t)$ 是 $\mathbb{R}$ 上 Lebesgue 可积的非负函数. 令

$$
H=\{f\;\text{是}\;\mathbb{R}\;\text{上~Lebesgue~可测函数:}\int_{\mathbb{R}}\left|f(t)\right|^2\omega(t)\,\mathrm{d}t<\infty\}.
$$

证明: $H$ 按通常函数的线性运算以及内积

$$
\lang{}f,g\rang=\int_{\mathbb{R}}f(t)\overline{g(t)}\omega(t)\,\mathrm{d}t,\quad\forall{}f,g\in{}H
$$

成为 Hilbert 空间.

### 解答 1.3-7

以下按几乎处处相等的等价类讨论.

先验证 $H$ 是线性空间. 对 $f,g\in{}H$ 与 $\alpha,\beta\in\mathbb{K}$, 由平方展开估计 $(\left|a\right|+\left|b\right|)^2\le2\left|a\right|^2+2\left|b\right|^2$,

$$
\left|\alpha{}f+\beta{}g\right|^2\omega\le2\left|\alpha\right|^2\left|f\right|^2\omega+2\left|\beta\right|^2\left|g\right|^2\omega\in{}L^1(\mathbb{R}),
$$

故 $\int_{\mathbb{R}}\left|\alpha{}f+\beta{}g\right|^2\omega\,\mathrm{d}t<\infty$, 即 $\alpha{}f+\beta{}g\in{}H$. 故 $H$ 是线性空间.

内积的三条公理由**定义 1.2.3 (内积空间)** 逐条验证. (i) 共轭对称性:

$$
\lang{}f,g\rang=\int_{\mathbb{R}}f\overline{g}\,\omega=\overline{\int_{\mathbb{R}}g\overline{f}\,\omega}=\overline{\lang{}g,f\rang}.
$$

$\blacksquare$

(ii) 对第一变元的线性性: 由积分的线性性, $\lang\alpha{}f+\beta{}g,h\rang=\alpha\lang{}f,h\rang+\beta\lang{}g,h\rang$. (iii) 正定性: $\lang{}f,f\rang=\int_{\mathbb{R}}\left|f\right|^2\omega\,\mathrm{d}t\ge0$, 且

$$
\lang{}f,f\rang=0\Leftrightarrow\int_{\mathbb{R}}\left|f\right|^2\omega\,\mathrm{d}t=0\Leftrightarrow\left|f\right|^2\omega=0\;\text{a.e.}\Leftrightarrow{}f=0\;\text{a.e.},
$$

其中倒数第二个等价用 Lebesgue 积分的性质. 故 $\lang\cdot,\cdot\rang$ 是 $H$ 上的内积.

最后验证完备性. 设 $\{f_n\}$ 是 $H$ 中的基本点列, 即 $\left\|f_n-f_m\right\|_H^2=\int_{\mathbb{R}}\left|f_n-f_m\right|^2\omega\,\mathrm{d}t\to0$. 定义映射 $T:H\to{}L^2(\mathbb{R})$, $Tf=f\sqrt{\omega}$. 则

$$
\left\|Tf_n-Tf_m\right\|_{L^2}^2=\int_{\mathbb{R}}\left|f_n-f_m\right|^2\omega\,\mathrm{d}t=\left\|f_n-f_m\right\|_H^2\to0,
$$

故 $\{Tf_n\}$ 是 $L^2(\mathbb{R})$ 中的基本点列. 由**例 1.2.8 ($L^p(E)$ 是 Banach 空间)**, $L^2(\mathbb{R})$ 完备, 故存在 $g\in{}L^2(\mathbb{R})$ 使 $\left\|Tf_n-g\right\|_{L^2}\to0$. 令

$$
f(t)=\begin{cases}g(t)/\sqrt{\omega(t)},&\omega(t)>0,\\0,&\omega(t)=0.\end{cases}
$$

则 $f$ 可测, 且 $\int_{\mathbb{R}}\left|f\right|^2\omega\,\mathrm{d}t=\int_{\mathbb{R}}\left|g\right|^2\,\mathrm{d}t<\infty$, 故 $f\in{}H$. 又 $\left\|f_n-f\right\|_H=\left\|Tf_n-g\right\|_{L^2}\to0$, 即 $\{f_n\}$ 在 $H$ 中收敛于 $f$. 故 $H$ 按内积诱导的度量完备. 由 Hilbert 空间的定义, $H$ 是 Hilbert 空间.

$\blacksquare$

## 1.3-8 (标准正交系重排后 Fourier 级数极限不变)

设 $\mathfrak{F}=\{e_1,e_2,\cdots,e_n,\cdots\}$ 是 Hilbert 空间 $(H,\lang\cdot,\cdot\rang)$ 的一组标准正交系, 将 $\mathfrak{F}$ 重排成另一个序列 $\{e_1',e_2',\cdots,e_n',\cdots\}$. 证明: 对于 $x\in{}H$,

$$
\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k\rang{}e_k=\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k'\rang{}e_k'.
$$

### 解答 1.3-8

记 $S_n=\sum_{k=1}^n\lang{}x,e_k\rang{}e_k$, $S_n'=\sum_{k=1}^n\lang{}x,e_k'\rang{}e_k'$.

先证两个极限都存在. 由**定理 1.3.1 (Bessel 不等式)**, $\sum_{k=1}^{\infty}\left|\lang{}x,e_k\rang\right|^2\le\left\|x\right\|^2<\infty$. 对 $m<{}n$, 由标准正交性 (**定义 1.3.1 (正交系与标准正交系)**) 与**定理 1.2.2 (勾股定理, Pythagoras 定理)**,

$$
\left\|S_n-S_m\right\|^2=\left\|\sum_{k=m+1}^n\lang{}x,e_k\rang{}e_k\right\|^2=\sum_{k=m+1}^n\left|\lang{}x,e_k\rang\right|^2\to0\quad(m,n\to\infty).
$$

故 $\{S_n\}$ 是 $H$ 中的基本点列. 由 Hilbert 空间的定义 ($H$ 完备), $S_n$ 收敛, 记 $S=\lim_{n\to\infty}S_n$; 同理 $S_n'$ 收敛, 记 $S'=\lim_{n\to\infty}S_n'$.

再证 $S=S'$. 对任意固定的 $j$, 由**引理 1.2.4 (内积的连续性)** 与标准正交性,

$$
\lang{}S,e_j\rang=\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k\rang\lang{}e_k,e_j\rang=\lang{}x,e_j\rang.
$$

同理, 因 $\{e_k'\}$ 是 $\{e_k\}$ 的重排, 序列 $\{e_k'\}$ 中恰有一项等于 $e_j$, 其余各项均与 $e_j$ 正交, 故

$$
\lang{}S',e_j\rang=\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k'\rang\lang{}e_k',e_j\rang=\lang{}x,e_j\rang.
$$

两式相减得 $\lang{}S-S',e_j\rang=0$ 对一切 $j$ 成立. 由**引理 1.2.4 (内积的连续性)**, $\lang{}S-S',z\rang=0$ 对一切 $z\in\overline{\operatorname{span}\{e_k\}}$ 成立. 而每个 $S_n\in\operatorname{span}\{e_k\}$, 故 $S\in\overline{\operatorname{span}\{e_k\}}$; 同理 $S'\in\overline{\operatorname{span}\{e_k\}}$. 于是 $S-S'\in\overline{\operatorname{span}\{e_k\}}$, 特别地 $\lang{}S-S',S-S'\rang=0$. 由**定义 1.2.3 (内积空间)** (iii) 的正定性, $S-S'=0$, 即 $S=S'$.

$\blacksquare$

## 1.3-10 (完全但不完备的标准正交系)

令 $f_0=1+\sum_{n=1}^{\infty}\frac{1}{n}(\cos{}nx+\sin{}nx)$. 设 $H$ 是 $L^2[0,2\pi]$ 中由

$$
\{f_0,\cos{}x,\sin{}x,\cdots,\cos{}nx,\sin{}nx,\cdots\}
$$

张成的线性子空间. 给出 $H$ 中的一组完全标准正交系, 但不是完备的.

### 解答 1.3-10

取 $\mathcal{E}=\{\sqrt2\cos{}nx,\sqrt2\sin{}nx:n=1,2,\cdots\}$.

先证 $\mathcal{E}$ 是 $H$ 中的标准正交系. 由**例 1.3.3 (三角多项式标准正交系)**, $\{1,\sqrt2\cos{}nx,\sqrt2\sin{}nx:n\ge1\}$ 是 $L^2[0,2\pi]$ 的标准正交系. 由**定义 1.3.1 (正交系与标准正交系)**, 标准正交系的子集仍是标准正交系, 故 $\mathcal{E}$ 是 $L^2[0,2\pi]$ 的标准正交系. 又 $\sqrt2\cos{}nx,\sqrt2\sin{}nx\in{}H$ (因为 $\cos{}nx,\sin{}nx\in{}H$ 且 $H$ 是线性子空间), 故 $\mathcal{E}$ 是 $H$ 中的标准正交系.

再证 $\mathcal{E}$ 在 $H$ 中完全. 设 $x\in{}H$ 且 $x\perp\mathcal{E}$. 由 $H=\operatorname{span}\{f_0,\cos{}nx,\sin{}nx:n\ge1\}$ 是有限线性组合全体, 存在 $c_0\in\mathbb{K}$ 与有限个 $c_k,d_k$ 使

$$
x=c_0f_0+\sum_{k=1}^{N}(c_k\cos{}kx+d_k\sin{}kx).
$$

对 $k\ge1$, 由 $x\perp\mathcal{E}$ 与 $\mathcal{E}$ 中元素分别与 $\cos{}kx,\sin{}kx$ 只相差常数倍, 故 $x\perp\cos{}kx$ 且 $x\perp\sin{}kx$. 由**例 1.3.3 (三角多项式标准正交系)** 计算得 $\lang\cos{}kx,\cos{}kx\rang=\frac12$, 且 $f_0$ 展开式中 $\cos{}kx$ 的系数为 $\frac{1}{k}$, 故 $\lang{}f_0,\cos{}kx\rang=\frac{1}{k}\cdot\frac{1}{2}=\frac{1}{2k}$. 于是

$$
0=\lang{}x,\cos{}kx\rang=c_0\lang{}f_0,\cos{}kx\rang+c_k\lang\cos{}kx,\cos{}kx\rang=\frac{c_0}{2k}+\frac{c_k}{2},
$$

即 $c_k=-\frac{c_0}{k}$. 同理, $0=\lang{}x,\sin{}kx\rang$ 给出 $d_k=-\frac{c_0}{k}$. 由于 $x$ 是有限线性组合, 当 $k>N$ 时 $c_k=d_k=0$, 代入 $c_k=-c_0/k$ 得 $c_0=0$, 从而一切 $c_k=d_k=0$, 即 $x=0$. 由**定理 1.3.2 (标准正交基的等价条件)** (iii), $\mathcal{E}$ 在 $H$ 中完全.

最后证 $\mathcal{E}$ 不完备. 取 $x=f_0\in{}H$. 由**例 1.3.3 (三角多项式标准正交系)** 计算得 $\lang1,1\rang=1$, $\lang\cos{}nx,\cos{}nx\rang=\lang\sin{}nx,\sin{}nx\rang=\frac12$, 且不同项互相正交, 故

$$
\left\|f_0\right\|^2=\lang1,1\rang+\sum_{n=1}^{\infty}\frac{1}{n^2}(\lang\cos{}nx,\cos{}nx\rang+\lang\sin{}nx,\sin{}nx\rang)=1+\sum_{n=1}^{\infty}\frac{1}{n^2}.
$$

由巴塞尔问题, $\sum_{n=1}^{\infty}\frac{1}{n^2}=\frac{\pi^2}{6}$, 故 $\left\|f_0\right\|^2=1+\frac{\pi^2}{6}$. 另一方面, $\lang{}f_0,\sqrt2\cos{}nx\rang=\frac{1}{n}\lang\cos{}nx,\sqrt2\cos{}nx\rang=\frac{\sqrt2}{2n}=\frac{1}{\sqrt2\,n}$, 同理 $\lang{}f_0,\sqrt2\sin{}nx\rang=\frac{1}{\sqrt2\,n}$, 故

$$
\sum_{e\in\mathcal{E}}\left|\lang{}f_0,e\rang\right|^2=\sum_{n=1}^{\infty}(\frac{1}{2n^2}+\frac{1}{2n^2})=\sum_{n=1}^{\infty}\frac{1}{n^2}=\frac{\pi^2}{6}<1+\frac{\pi^2}{6}=\left\|f_0\right\|^2.
$$

即 Parseval 等式不成立. 由**定理 1.3.2 (标准正交基的等价条件)** (iv), $\mathcal{E}$ 不完备.

综上, $\mathcal{E}=\{\sqrt2\cos{}nx,\sqrt2\sin{}nx:n=1,2,\cdots\}$ 是 $H$ 中的一组完全但不完备的标准正交系.

$\blacksquare$

> 由于 $H$ 是张成的线性子空间, 不是闭包, 因此并不是 Hilbert 空间, 这样完全与完备就不强捆绑了, 本题目就是一个反例. 实际上, 我们构造的这个反例, 其不完备很好理解, 因为相较于标准的正交基缺少了 $1$, 因此分解 $f_0$ 必然能得出 Parseval 等式不成立; 而其符合完全性的原因是, 题目中的 $H$ 中, 我们拿不出一个完全 "干净" 的 $1$, 即不带附加项的 $1$, 这就导致了很大的 $k$ 对应的 $c_k=0$ 连坐了 $c_0=0$, 进而全为 $0$. 反观正规的 Hilbert 空间中, 若完备性不满足, 则完全性也不满足, 因为此时的 $1\ne0$ 便是反例.
