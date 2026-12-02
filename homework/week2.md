# week2

> **定义 1.1.2 (极限)**
> 
> 设 $(X,d)$ 是度量空间, $\{x_n\}_{n=1}^\infty$ 是 $X$ 中点列, $x_0\in{}X$, 若 $\lim_{n\to\infty}d(x_n,x_0)=0$, 则称点列 $\{x_n\}_{n=1}^\infty$ 按照度量 $d$ 收敛于 $x_0$, 记为 $\lim_{n\to\infty}x_n=x_0$.

> **定义 1.2.2 (半范数与范数)**
> 
> 记 $\bb{K}$ 是实数域 $\bb{R}$ 或复数域 $\bb{C}$. 对于 $\bb{K}$ 上的线性空间 $X$, 若每个向量 $x$ 都对应一个实数 $\lV{}x\rV$, 满足: (i) $\lV{}x\rV\ge0$; (ii) $\lV\alpha{}x\rV=\lv\alpha\rv\lV{}x\rV$; (iii) $\lV{}x+y\rV\le\lV{}x\rV+\lV{}y\rV$, 则称 $\lV\cdot\rV$ 为半范数. 若还满足 $\lV{}x\rV=0$ 当且仅当 $x=0$, 则称 $\lV\cdot\rV$ 为范数, $(X,\lV\cdot\rV)$ 称为赋范线性空间. 范数诱导度量 $d(x,y)=\lV{}x-y\rV$.

> **定理 1.2.2 (勾股定理, Pythagoras 定理)**
> 
> 对内积空间 $H$ 中两个元素 $x,y$, 若 $x\perp{}y$, 则 $\lV{}x+y\rV^2=\lV{}x\rV^2+\lV{}y\rV^2$.

> **定义 1.2.3 (内积空间)**
> 
> 记 $\bb{K}$ 是实数域 $\bb{R}$ 或复数域 $\bb{C}$. 对于 $\bb{K}$ 上的线性空间 $H$, 如果任何两个向量 $x,y$ 都对应一个数 $\lang{}x,y\rang\in\bb{K}$, 满足: (i) 共轭对称性 $\lang{}x,y\rang=\bar{\lang{}y,x\rang}$; (ii) 对第一变元的线性性 $\lang\alpha{}x+\beta{}y,z\rang=\alpha\lang{}x,z\rang+\beta\lang{}y,z\rang$; (iii) 正定性 $\lang{}x,x\rang\ge0$ 且 $\lang{}x,x\rang=0$ 当且仅当 $x=0$, 则称 $\lang\cdot,\cdot\rang$ 是 $H$ 中的内积, 称 $H$ 是内积空间.

> **引理 1.2.3 (Cauchy-Schwarz 不等式)**
> 
> 设 $H$ 是内积空间, $x,y\in{}H$, 则 $\lv\lang{}x,y\rang\rv^2\le\lang{}x,x\rang\lang{}y,y\rang$.

> **引理 1.2.4 (内积的连续性)**
> 
> 设 $H$ 是内积空间, 则内积关于两个变元是连续的: 当 $x_n\to{}x$, $y_n\to{}y$ 时, 有 $\lang{}x_n,y_n\rang\to\lang{}x,y\rang$.

> **例 1.2.8 ($L^p(E)$ 是 Banach 空间)**
> 
> 设 $E$ 是 Euclid 空间 $\bb{R}^k$ 的 Lebesgue 可测集, $1\le{}p<\infty$, 则 $L^p(E)$ 按范数 $\lV{}f\rV_p=(\int_E\lv{}f\rv^p\,\rm{d}m)^{1/p}$ 是赋范线性空间, 且该范数诱导的度量是完备的, 即 $L^p(E)$ 是 Banach 空间.

> **定义 1.3.1 (正交系与标准正交系)**
> 
> 设 $\mathfrak{F}$ 是内积空间 $H$ 中的一族非零向量. (i) 如果 $\mathfrak{F}$ 中任何两个不同的向量都正交, 就称 $\mathfrak{F}$ 是 $H$ 的正交系; (ii) 如果正交系 $\mathfrak{F}$ 中每个向量的范数都等于 $1$, 就称 $\mathfrak{F}$ 是标准正交系 (规范正交系).

> **定理 1.3.1 (Bessel 不等式)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系. 对每个 $x\in{}H$, 其 Fourier 系数 $\{\lang{}x,e_\lambda\rang:\lambda\in\Lambda\}$ 中最多只有可列个不为零, 且 $\sum_{\lambda\in\Lambda}\lv\lang{}x,e_\lambda\rang\rv^2\le\lV{}x\rV^2$.

> **定理 1.3.2 (标准正交基的等价条件)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系, 下列命题等价: (i) 对任意 $x\in{}H$, $x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda$; (ii) $\bar{\op{span}\{e_\lambda:\lambda\in\Lambda\}}=H$; (iii) $\mathfrak{F}$ 是完全的, 即若 $x\in{}H$ 满足 $x\perp{}e_\lambda$ ($\forall\lambda\in\Lambda$), 则 $x=0$; (iv) $\mathfrak{F}$ 是完备的, 即对任意 $x\in{}H$, Parseval 等式 $\lV{}x\rV^2=\sum_{\lambda\in\Lambda}\lv\lang{}x,e_\lambda\rang\rv^2$ 成立. 满足上述条件之一的标准正交系称为 $H$ 中的标准正交基.

> **例 1.3.3 (三角多项式标准正交系)**
> 
> 在实 (或复) 周期函数空间 $L^2[0,2\pi]$ 中, 规定内积 $\lang{}f,g\rang=\fr{1}{2\pi}\int_0^{2\pi}f(x)\bar{g(x)}\,\rm{d}x$, 则 $\{1,\sqrt2\cos{}x,\sqrt2\sin{}x,\sqrt2\cos2x,\sqrt2\sin2x,\cd,\sqrt2\cos{}nx,\sqrt2\sin{}nx,\cd\}$ 组成 $L^2[0,2\pi]$ 的标准正交系.

> **例 1.3.7 ($e^{inx}$ 构成标准正交基)**
> 
> 在复空间 $L^2[0,2\pi]$ 中, $\{e^{inx}:n\in\bb{Z}\}$ 是一组标准正交基.

> **注 1.4.1 ($L^p(\bb{R})$ 中的稠密子集)**
> 
> 类似地, 可得 $L^p(\bb{R})$ ($1\le{}p<\infty$) 中的简单函数全体, 阶梯函数全体以及 $C_c^\infty(\bb{R})$ 均是稠密子集.

> **定义 1.4.5 (稠密性)**
> 
> 在度量空间 $(X,d)$ 中, 对于 $X$ 中一个子集 $A$, 称 $A$ 在 $X$ 中稠密是指 $X\subset\bar{A}$ (即 $\bar{A}=X$).

> **例 1.4.6 ($L^p$ 中的稠密子集)**
> 
> 对直线上有界闭区间 $[a,b]$ 及 $1\le{}p<\infty$, $L^p[a,b]$ 中的简单函数全体, 阶梯函数全体, $C_c^\infty(a,b)$, $C[a,b]$ 以及多项式全体 $P$ 均是 $L^p[a,b]$ 的稠密子集.

## 1.4-8 ($C_c^\infty$ 在 $L^p$ 中稠密)

在直线 $\bb{R}$ 上, 证明 $C_c^\infty(\bb{R})$ 在 $L^p(\bb{R})$ ($1\le{}p<\infty$) 中稠密.

### 解答 1.4-8

先化归为逼近简单函数. 由**定义 1.4.5 (稠密性)**, 只需证明: 对任意 $f\in{}L^p(\bb{R})$ 与任意 $\ep>0$, 存在 $\varphi\in{}C_c^\infty(\bb{R})$ 使 $\lV{}f-\varphi\rV_p<\ep$. 由**注 1.4.1 ($L^p(\bb{R})$ 中的稠密子集)**, 简单函数全体在 $L^p(\bb{R})$ 中稠密. 于是由稠密的传递性, 只需证明每个简单函数都能被 $C_c^\infty(\bb{R})$ 中函数以任意 $L^p$ 精度逼近.

再用卷积磨光逼近特征函数. 设 $E\subset\bb{R}$ 是有限测度 Lebesgue 可测集. 由可测集的紧-开逼近与卷积磨光, 存在紧集 $K\subset{}E$, 开集 $U\supset{}E$ 以及 $\psi\in{}C_c^\infty(\bb{R})$, 使 $m(U\setminus{}K)<(\fr{\ep}{2})^p$, 且 $0\le\psi\le1$, $\psi\equiv1$ 于 $K$, $\op{supp}\psi\subset{}U$. 于是 $\chi_E-\psi$ 只可能在 $U\setminus{}K$ 上非零, 且 $\lv\chi_E-\psi\rv\le1$, 故

$$
\lV\chi_E-\psi\rV_p^p=\int_{U\setminus{}K}\lv\chi_E-\psi\rv^p\,\rm{d}m\le{}m(U\setminus{}K)<(\fr{\ep}{2})^p,
$$

即 $\lV\chi_E-\psi\rV_p<\fr{\ep}{2}$. 故特征函数可被 $C_c^\infty$ 函数逼近.

最后用线性性逼近一般简单函数. 设 $\Phi=\sum_{i=1}^sc_i\chi_{E_i}$ 是简单函数, 其中每个 $E_i$ 有限测度. 对每个 $i$, 按上面的逼近取 $\psi_i\in{}C_c^\infty(\bb{R})$ 使 $\lV\chi_{E_i}-\psi_i\rV_p<\fr{\ep}{2s(\lv{}c_i\rv+1)}$. 令 $\varphi=\sum_{i=1}^sc_i\psi_i$, 则 $\varphi\in{}C_c^\infty(\bb{R})$ (有限个紧支集光滑函数的线性组合仍紧支光滑). 由**定义 1.2.2 (半范数与范数)** (iii) 范数的三角不等式,

$$
\lV\Phi-\varphi\rV_p=\lV\sum_{i=1}^sc_i(\chi_{E_i}-\psi_i)\rV_p\le\sum_{i=1}^s\lv{}c_i\rv\lV\chi_{E_i}-\psi_i\rV_p<\fr{\ep}{2}.
$$

故每个简单函数都可被 $C_c^\infty$ 函数以任意精度逼近.

$\bq$

## 1.2-3 (乘积空间上两范数与非奇异矩阵映射的拓扑同胚)

设 $L$ 是赋范线性空间, $L\times{}L$ 按照线性运算

$$
\alpha(x_1,y_1)+\beta(x_2,y_2)=(\alpha{}x_1+\beta{}x_2,\alpha{}y_1+\beta{}y_2)
$$

成为线性空间. 在 $L\times{}L$ 上定义两个范数如下:

$$
\lV(x,y)\rV_1=\sqrt{\lV{}x\rV^2+\lV{}y\rV^2},\quad\lV(x,y)\rV_2=\max\{\lV{}x\rV,\lV{}y\rV\}.
$$

(i) 证明: $(L\times{}L,\lV\cdot\rV_1)$ 和 $(L\times{}L,\lV\cdot\rV_2)$ 都是赋范线性空间.

(ii) 作 $(L\times{}L,\lV\cdot\rV_1)$ 到 $(L\times{}L,\lV\cdot\rV_2)$ 的映射:

$$
\varphi:(x,y)\mapsto(x',y'),\quad(x',y')=(x,y)\begin{bmatrix}a&b\\c&d\end{bmatrix},
$$

其中矩阵 $\begin{bmatrix}a&b\\c&d\end{bmatrix}$ 是非奇异的. 证明: $\varphi$ 是拓扑同胚 (即 $\varphi$ 是到上的一一对应, 且 $\varphi$ 和 $\varphi^{-1}$ 都是连续的).

### 解答 1.2-3

(i) 先验证 $\lV\cdot\rV_1$. 由**定义 1.2.2 (半范数与范数)** 逐条验证. 非负性: 由 $L$ 的范数非负, $\lV(x,y)\rV_1=\sqrt{\lV{}x\rV^2+\lV{}y\rV^2}\ge0$. 正定性: $\lV(x,y)\rV_1=0$ 当且仅当 $\lV{}x\rV=\lV{}y\rV=0$, 当且仅当 $x=0$ 且 $y=0$, 当且仅当 $(x,y)=(0,0)$. 齐次性: 由 $L$ 中范数的齐次性 (**定义 1.2.2 (半范数与范数)** (ii)),

$$
\lV\alpha(x,y)\rV_1=\sqrt{\lV\alpha{}x\rV^2+\lV\alpha{}y\rV^2}=\sqrt{\lv\alpha\rv^2\lV{}x\rV^2+\lv\alpha\rv^2\lV{}y\rV^2}=\lv\alpha\rv\lV(x,y)\rV_1.
$$

三角不等式: 由 $L$ 中范数的三角不等式 (**定义 1.2.2 (半范数与范数)** (iii)), $\lV{}x+x'\rV\le\lV{}x\rV+\lV{}x'\rV$, $\lV{}y+y'\rV\le\lV{}y\rV+\lV{}y'\rV$. 由 Euclid 范数的三角不等式,

$$
\lV(x,y)+(x',y')\rV_1=\sqrt{\lV{}x+x'\rV^2+\lV{}y+y'\rV^2}\le\sqrt{(\lV{}x\rV+\lV{}x'\rV)^2+(\lV{}y\rV+\lV{}y'\rV)^2}\le\sqrt{\lV{}x\rV^2+\lV{}y\rV^2}+\sqrt{\lV{}x'\rV^2+\lV{}y'\rV^2}.
$$

故 $\lV\cdot\rV_1$ 满足**定义 1.2.2 (半范数与范数)** 的全部条件, 是范数.

再验证 $\lV\cdot\rV_2$. 非负性与正定性: $\lV(x,y)\rV_2=\max\{\lV{}x\rV,\lV{}y\rV\}\ge0$, 且它为零当且仅当 $\lV{}x\rV=\lV{}y\rV=0$, 当且仅当 $(x,y)=(0,0)$. 齐次性:

$$
\lV\alpha(x,y)\rV_2=\max\{\lV\alpha{}x\rV,\lV\alpha{}y\rV\}=\lv\alpha\rv\max\{\lV{}x\rV,\lV{}y\rV\}=\lv\alpha\rv\lV(x,y)\rV_2.
$$

三角不等式: 由 $L$ 中范数的三角不等式 (**定义 1.2.2 (半范数与范数)** (iii)), $\lV{}x+x'\rV\le\lV{}x\rV+\lV{}x'\rV$, $\lV{}y+y'\rV\le\lV{}y\rV+\lV{}y'\rV$, 故

$$
\lV(x,y)+(x',y')\rV_2=\max\{\lV{}x+x'\rV,\lV{}y+y'\rV\}\le\max\{\lV{}x\rV+\lV{}x'\rV,\lV{}y\rV+\lV{}y'\rV\}\le\max\{\lV{}x\rV,\lV{}y\rV\}+\max\{\lV{}x'\rV,\lV{}y'\rV\}.
$$

故 $\lV\cdot\rV_2$ 也是范数. 因此 $(L\times{}L,\lV\cdot\rV_1)$ 与 $(L\times{}L,\lV\cdot\rV_2)$ 都是赋范线性空间.

$\bq$

(ii) 先证 $\varphi$ 是到上的一一对应. 记 $A=\begin{bmatrix}a&b\\c&d\end{bmatrix}$. 由非奇异矩阵可逆, $A$ 非奇异蕴含 $A^{-1}$ 存在. 对任意 $(x',y')\in{}L\times{}L$, 令 $(x,y)=(x',y')A^{-1}$, 则 $\varphi(x,y)=(x,y)A=(x',y')A^{-1}A=(x',y')$, 故 $\varphi$ 是到上的. 又若 $\varphi(x,y)=\varphi(u,v)$, 则 $(x,y)A=(u,v)A$, 两边右乘 $A^{-1}$ 得 $(x,y)=(u,v)$, 故 $\varphi$ 是一一的.

再证 $\varphi$ 连续. 由**定义 1.1.2 (极限)**, 只需证明: 若 $(x_n,y_n)\to(x,y)$ 按 $\lV\cdot\rV_1$, 则 $\varphi(x_n,y_n)\to\varphi(x,y)$ 按 $\lV\cdot\rV_2$. 由 $\lV\cdot\rV_1$ 的定义, $\lV{}x_n-x\rV\to0$ 且 $\lV{}y_n-y\rV\to0$, 故 $\delta_n=\max\{\lV{}x_n-x\rV,\lV{}y_n-y\rV\}\to0$. 由 $L$ 中范数的三角不等式与齐次性 (**定义 1.2.2 (半范数与范数)** (ii)(iii)),

$$
\lV\varphi(x_n,y_n)-\varphi(x,y)\rV_2=\max\{\lV{}a(x_n-x)+b(y_n-y)\rV,\lV{}c(x_n-x)+d(y_n-y)\rV\}\le\max\{(\lv{}a\rv+\lv{}b\rv)\delta_n,(\lv{}c\rv+\lv{}d\rv)\delta_n\}\to0.
$$

故 $\varphi$ 连续. 最后证 $\varphi^{-1}$ 连续: $\varphi^{-1}(x',y')=(x',y')A^{-1}$, 而 $A^{-1}$ 也是非奇异矩阵, 对 $\varphi^{-1}$ 重复上面 $\varphi$ 的论证即得 $\varphi^{-1}$ 连续. 综上, $\varphi$ 是到上的一一对应且 $\varphi,\varphi^{-1}$ 均连续, 故 $\varphi$ 是拓扑同胚.

$\bq$

## 1.2-6 ($C_b\left(0,1\right]$ 上的上确界范数)

设 $C_b\left(0,1\right]$ 表示在半开半闭区间 $\left(0,1\right]$ 上处处连续且有界的函数全体. 对于每个 $x\in{}C_b\left(0,1\right]$, 令

$$
\lV{}x\rV=\sup_{0<{}t\le1}\lv{}x(t)\rv.
$$

证明:

(i) $\lV{}x\rV$ 是空间 $C_b\left(0,1\right]$ 上的范数; $C_b\left(0,1\right]$ 按 $\lV\cdot\rV$ 成为赋范线性空间;

(ii) 在 $C_b\left(0,1\right]$ 中点列 $\{x_n\}$ 按范数 $\lV\cdot\rV$ 收敛于 $x_0$ 的充要条件是 $\{x_n\}$ 在 $\left(0,1\right]$ 上一致收敛于 $x_0$.

### 解答 1.2-6

(i) $C_b\left(0,1\right]$ 按通常函数的线性运算成为线性空间, 因为两个有界连续函数的线性组合仍是有界连续函数. 由**定义 1.2.2 (半范数与范数)** 逐条验证范数公理. 非负性: $\lV{}x\rV=\sup_{0<{}t\le1}\lv{}x(t)\rv\ge0$. 正定性: $\lV{}x\rV=0$ 当且仅当 $\lv{}x(t)\rv=0$ 对一切 $0<{}t\le1$ 成立, 当且仅当 $x\equiv0$. 齐次性: 由**定义 1.2.2 (半范数与范数)** (ii),

$$
\lV\alpha{}x\rV=\sup_{0<{}t\le1}\lv\alpha{}x(t)\rv=\lv\alpha\rv\sup_{0<{}t\le1}\lv{}x(t)\rv=\lv\alpha\rv\lV{}x\rV.
$$

三角不等式: 对任意 $x,y\in{}C_b\left(0,1\right]$ 与 $t\in\left(0,1\right]$, 由实数三角不等式,

$$
\lv{}x(t)+y(t)\rv\le\lv{}x(t)\rv+\lv{}y(t)\rv\le\lV{}x\rV+\lV{}y\rV.
$$

右端与 $t$ 无关, 对 $t$ 取上确界即得 $\lV{}x+y\rV\le\lV{}x\rV+\lV{}y\rV$. 故 $\lV\cdot\rV$ 是 $C_b\left(0,1\right]$ 上的范数, $C_b\left(0,1\right]$ 按 $\lV\cdot\rV$ 成为赋范线性空间.

$\bq$

(ii) 由**定义 1.1.2 (极限)**, $\{x_n\}$ 按范数 $\lV\cdot\rV$ 收敛于 $x_0$ 当且仅当

$$
\lV{}x_n-x_0\rV=\sup_{0<{}t\le1}\lv{}x_n(t)-x_0(t)\rv\to0.
$$

而该式正是 $\{x_n\}$ 在 $\left(0,1\right]$ 上一致收敛于 $x_0$ 的定义. 故按范数收敛与一致收敛等价.

$\bq$

## 1.2-10 (标准正交向量组线性无关)

设 $H$ 是内积空间. 如果 $x_1,x_2,\cd,x_n$ 是 $H$ 中的向量, 它们满足条件 $\lang{}x_i,x_j\rang=\delta_{ij}$, 证明: $x_1,x_2,\cd,x_n$ 是一组线性无关的向量.

### 解答 1.2-10

设 $\sum_{i=1}^nc_ix_i=0$, 其中 $c_i\in\bb{K}$. 对任意固定的 $j\in\{1,2,\cd,n\}$, 两边与 $x_j$ 取内积. 由**定义 1.2.3 (内积空间)** (ii) 内积对第一变元的线性性,

$$
0=\lang\sum_{i=1}^nc_ix_i,x_j\rang=\sum_{i=1}^nc_i\lang{}x_i,x_j\rang=\sum_{i=1}^nc_i\delta_{ij}=c_j.
$$

因 $j$ 任意, 故 $\sum_{i=1}^nc_ix_i=0$ 蕴含一切 $c_j=0$. 由线性无关组的定义, $x_1,x_2,\cd,x_n$ 是一组线性无关的向量.

$\bq$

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

$\bq$

(ii) 先证 $A^\perp$ 是线性子空间: 设 $x_1,x_2\in{}A^\perp$, $\alpha,\beta\in\bb{K}$. 对任意 $y\in{}A$, 由内积对第一变元的线性性,

$$
\lang\alpha{}x_1+\beta{}x_2,y\rang=\alpha\lang{}x_1,y\rang+\beta\lang{}x_2,y\rang=\alpha\cdot0+\beta\cdot0=0,
$$

故 $\alpha{}x_1+\beta{}x_2\in{}A^\perp$, 即 $A^\perp$ 对线性组合封闭. 再证 $A^\perp$ 是闭的: 设 $x_n\in{}A^\perp$ 且 $x_n\to{}x$ (按内积诱导的范数). 对任意 $y\in{}A$, 由**引理 1.2.4 (内积的连续性)**, $\lang{}x,y\rang=\lim_{n\to\infty}\lang{}x_n,y\rang=0$, 故 $x\in{}A^\perp$. 故 $A^\perp$ 是闭的线性子空间.

$\bq$

(iii) 设 $x\in{}N^\perp$, 则 $x\perp{}y$ 对一切 $y\in{}N$ 成立. 由 $M\subset{}N$, $N$ 中每个元素都属于 $M$ 这一条件自动成立 (集合论的直接事实), 故 $x\perp{}y$ 对一切 $y\in{}M$ 也成立, 即 $x\in{}M^\perp$. 故 $N^\perp\subset{}M^\perp$, 即 $M^\perp\supset{}N^\perp$.

$\bq$

(iv) 设 $x\in{}M\cap{}M^\perp$. 则 $x\in{}M$ 且 $x\perp{}M$, 特别地 $x\perp{}x$, 即 $\lang{}x,x\rang=0$. 由**定义 1.2.3 (内积空间)** (iii) 的正定性, $x=0$. 故 $M\cap{}M^\perp=\{0\}$.

$\bq$

(v) 由题设 $L=\op{span}(M\cup{}N)$ 是 $M\cup{}N$ 中元素的有限线性组合全体. 对任意 $z\in{}H$, 由内积对第一变元的线性性 (**定义 1.2.3 (内积空间)** (ii)), $\lang{}z,\cdot\rang$ 在有限线性组合上为零当且仅当它在每个基元上为零, 故

$$
z\in{}L^\perp\Leftrightarrow\lang{}z,w\rang=0\quad(\forall{}w\in{}L)\Leftrightarrow\lang{}z,m\rang=0\,(\forall{}m\in{}M)\;\text{且}\;\lang{}z,n\rang=0\,(\forall{}n\in{}N)\Leftrightarrow{}z\in{}M^\perp\;\text{且}\;z\in{}N^\perp\Leftrightarrow{}z\in{}M^\perp\cap{}N^\perp.
$$

故 $L^\perp=M^\perp\cap{}N^\perp$.

$\bq$

## 1.3-1 (标准正交基下内积的展开式)

设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 的标准正交基. 证明: 对任何 $x,y\in{}H$,

$$
\lang{}x,y\rang=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang\bar{\lang{}y,e_\lambda\rang}.
$$

### 解答 1.3-1

由**定理 1.3.2 (标准正交基的等价条件)** (i), 对任何 $x,y\in{}H$ 有 Fourier 展开

$$
x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda,\quad{}y=\sum_{\mu\in\Lambda}\lang{}y,e_\mu\rang{}e_\mu.
$$

由**引理 1.2.4 (内积的连续性)**, 内积可换入级数. 再由**定义 1.2.3 (内积空间)** (ii) 对第一变元的线性性与 (i) 共轭对称性,

$$
\lang{}x,y\rang=\lang\sum_{\lambda}\lang{}x,e_\lambda\rang{}e_\lambda,\sum_{\mu}\lang{}y,e_\mu\rang{}e_\mu\rang=\sum_{\lambda,\mu}\lang{}x,e_\lambda\rang\bar{\lang{}y,e_\mu\rang}\lang{}e_\lambda,e_\mu\rang.
$$

由 $\mathfrak{F}$ 是标准正交系 (**定义 1.3.1 (正交系与标准正交系)**), $\lang{}e_\lambda,e_\mu\rang=\delta_{\lambda\mu}$, 故上式中仅 $\lambda=\mu$ 的项保留, 得

$$
\lang{}x,y\rang=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang\bar{\lang{}y,e_\lambda\rang}.
$$

$\bq$

## 1.3-3 (二元三角标准正交基)

令 $L^2([0,2\pi]\times[0,2\pi])$ 上的内积为

$$
\lang{}f,g\rang=\iint_{[0,2\pi]\times[0,2\pi]}f(x,y)\bar{g(x,y)}\fr{\rm{d}x\rm{d}y}{4\pi^2}.
$$

证明: $\{e^{imx}e^{iny}:m,n\in\bb{Z}\}$ 构成 $L^2([0,2\pi]\times[0,2\pi])$ 的一组标准正交基.

### 解答 1.3-3

先证标准正交性. 对任意 $m,n,m',n'\in\bb{Z}$, 被积函数在乘积测度下绝对可积, 由 Fubini 定理,

$$
\lang{}e^{imx}e^{iny},e^{im'x}e^{in'y}\rang=\fr{1}{4\pi^2}\int_0^{2\pi}\int_0^{2\pi}e^{i(m-m')x}e^{i(n-n')y}\,\rm{d}x\rm{d}y=(\fr{1}{2\pi}\int_0^{2\pi}e^{i(m-m')x}\,\rm{d}x)(\fr{1}{2\pi}\int_0^{2\pi}e^{i(n-n')y}\,\rm{d}y).
$$

由**例 1.3.7 ($e^{inx}$ 构成标准正交基)**, $\{e^{ikx}\}_{k\in\bb{Z}}$ 是 $L^2[0,2\pi]$ 的标准正交系, 即 $\fr{1}{2\pi}\int_0^{2\pi}e^{ikx}\,\rm{d}x=\delta_{k0}$. 故上式 $=\delta_{mm'}\delta_{nn'}$. 由**定义 1.3.1 (正交系与标准正交系)**, $\{e^{imx}e^{iny}:m,n\in\bb{Z}\}$ 是 $L^2([0,2\pi]\times[0,2\pi])$ 的标准正交系.

再证完全性. 设 $f\in{}L^2([0,2\pi]\times[0,2\pi])$ 且 $f\perp{}e^{imx}e^{iny}$ 对一切 $m,n\in\bb{Z}$ 成立. 由 Fubini 定理,

$$
0=\lang{}f,e^{imx}e^{iny}\rang=\fr{1}{2\pi}\int_0^{2\pi}(\fr{1}{2\pi}\int_0^{2\pi}f(x,y)e^{-imx}\,\rm{d}x)e^{-iny}\,\rm{d}y.
$$

记 $c_m(y)=\fr{1}{2\pi}\int_0^{2\pi}f(x,y)e^{-imx}\,\rm{d}x$, 即 $f(\cdot,y)$ 关于 $\{e^{imx}\}$ 的 Fourier 系数. 由**引理 1.2.3 (Cauchy-Schwarz 不等式)**, $\lv{}c_m(y)\rv^2\le\fr{1}{2\pi}\int_0^{2\pi}\lv{}f(x,y)\rv^2\,\rm{d}x$, 对 $y$ 积分并再次用 Fubini 定理 得

$$
\int_0^{2\pi}\lv{}c_m(y)\rv^2\,\rm{d}y\le\fr{1}{2\pi}\int_0^{2\pi}\int_0^{2\pi}\lv{}f(x,y)\rv^2\,\rm{d}x\rm{d}y<\infty,
$$

故 $c_m\in{}L^2[0,2\pi]$. 而上面的等式说明 $c_m\perp{}e^{iny}$ 于 $L^2[0,2\pi]$ 对一切 $n$ 成立. 由**例 1.3.7 ($e^{inx}$ 构成标准正交基)**, $\{e^{iny}\}$ 是 $L^2[0,2\pi]$ 的标准正交基, 由**定理 1.3.2 (标准正交基的等价条件)** (iii), 它完全, 故 $c_m=0$ 几乎处处成立. 此对每个 $m$ 成立. 再由**例 1.3.7 ($e^{inx}$ 构成标准正交基)** 在 $x$ 变量上的完全性 (即**定理 1.3.2 (标准正交基的等价条件)** (iii)), 对几乎处处每个 $y$, $f(\cdot,y)$ 的所有 Fourier 系数为零蕴含 $f(\cdot,y)=0$ 几乎处处于 $x$, 即 $f=0$ 几乎处处于 $[0,2\pi]\times[0,2\pi]$. 故该标准正交系完全, 由**定理 1.3.2 (标准正交基的等价条件)** 它是 $L^2([0,2\pi]\times[0,2\pi])$ 的一组标准正交基.

$\bq$

## 1.3-5 (Legendre 多项式构成标准正交基)

在 $L^2[-1,1]$ 中, 函数列 $g_k(x)=x^k$ ($k=0,1,2,\cd$) 是线性无关的. Legendre 多项式 $P_0(x)=1$, $P_n(x)=\fr{1}{2^nn!}\fr{\rm{d}^n}{\rm{d}x^n}(x^2-1)^n$ ($n=1,2,\cd$) 是 $L^2[-1,1]$ 中的正交多项式系. 证明: 单位化后 $h_0(x)=\fr{1}{\sqrt2}$, $h_n(x)=\fr{1}{2^nn!}\sqrt{\fr{2n+1}{2}}\fr{\rm{d}^n}{\rm{d}x^n}(x^2-1)^n$ 是 $\{g_k\}$ 经过 Gram-Schmidt 过程得到的标准正交向量系, 且是一组标准正交基.

### 解答 1.3-5

(i) Legendre 多项式 $P_n$ 是 $L^2[-1,1]$ 中的正交多项式系, 而单位化后的 $h_n$ 正是 $\{g_k\}$ 经过 Gram-Schmidt 过程得到的标准正交向量系. 故对 $i\neq{}j$, $\lang{}h_i,h_j\rang=0$, 且 $\lV{}h_i\rV=1$. 由**定义 1.3.1 (正交系与标准正交系)**, $\{h_n:n=0,1,\cd,N\}$ 是 $L^2[-1,1]$ 中的标准正交系.

$\bq$

(ii) $h_n$ 是 $n$ 次多项式. 由 Gram-Schmidt 过程不改变张成空间, $\op{span}\{h_0,\cd,h_N\}=\op{span}\{g_0,\cd,g_N\}=\op{span}\{1,x,\cd,x^N\}$. 令 $N\to\infty$ 得

$$
\bar{\op{span}\{h_n:n=0,1,\cd\}}=\bar{\op{span}\{1,x,x^2,\cd\}}=\bar{P},
$$

其中 $P$ 是多项式全体. 由**例 1.4.6 ($L^p$ 中的稠密子集)**, 多项式全体 $P$ 在 $L^2[-1,1]$ 中稠密, 故 $\bar{\op{span}\{h_n\}}=L^2[-1,1]$. 由**定理 1.3.2 (标准正交基的等价条件)** (ii), $\{h_n:n=0,1,\cd\}$ 是 $L^2[-1,1]$ 的一组标准正交基.

$\bq$

## 1.3-7 (带权 $L^2$ 空间是 Hilbert 空间)

设 $\omega(t)$ 是 $\bb{R}$ 上 Lebesgue 可积的非负函数. 令

$$
H=\{f\;\text{是}\;\bb{R}\;\text{上~Lebesgue~可测函数:}\int_{\bb{R}}\lv{}f(t)\rv^2\omega(t)\,\rm{d}t<\infty\}.
$$

证明: $H$ 按通常函数的线性运算以及内积

$$
\lang{}f,g\rang=\int_{\bb{R}}f(t)\bar{g(t)}\omega(t)\,\rm{d}t,\quad\forall{}f,g\in{}H
$$

成为 Hilbert 空间.

### 解答 1.3-7

以下按几乎处处相等的等价类讨论.

先验证 $H$ 是线性空间. 对 $f,g\in{}H$ 与 $\alpha,\beta\in\bb{K}$, 由平方展开估计 $(\lv{}a\rv+\lv{}b\rv)^2\le2\lv{}a\rv^2+2\lv{}b\rv^2$,

$$
\lv\alpha{}f+\beta{}g\rv^2\omega\le2\lv\alpha\rv^2\lv{}f\rv^2\omega+2\lv\beta\rv^2\lv{}g\rv^2\omega\in{}L^1(\bb{R}),
$$

故 $\int_{\bb{R}}\lv\alpha{}f+\beta{}g\rv^2\omega\,\rm{d}t<\infty$, 即 $\alpha{}f+\beta{}g\in{}H$. 故 $H$ 是线性空间.

内积的三条公理由**定义 1.2.3 (内积空间)** 逐条验证. (i) 共轭对称性:

$$
\lang{}f,g\rang=\int_{\bb{R}}f\bar{g}\,\omega=\bar{\int_{\bb{R}}g\bar{f}\,\omega}=\bar{\lang{}g,f\rang}.
$$

$\bq$

(ii) 对第一变元的线性性: 由积分的线性性, $\lang\alpha{}f+\beta{}g,h\rang=\alpha\lang{}f,h\rang+\beta\lang{}g,h\rang$. (iii) 正定性: $\lang{}f,f\rang=\int_{\bb{R}}\lv{}f\rv^2\omega\,\rm{d}t\ge0$, 且

$$
\lang{}f,f\rang=0\Leftrightarrow\int_{\bb{R}}\lv{}f\rv^2\omega\,\rm{d}t=0\Leftrightarrow\lv{}f\rv^2\omega=0\;\text{a.e.}\Leftrightarrow{}f=0\;\text{a.e.},
$$

其中倒数第二个等价用 Lebesgue 积分的性质. 故 $\lang\cdot,\cdot\rang$ 是 $H$ 上的内积.

最后验证完备性. 设 $\{f_n\}$ 是 $H$ 中的基本点列, 即 $\lV{}f_n-f_m\rV_H^2=\int_{\bb{R}}\lv{}f_n-f_m\rv^2\omega\,\rm{d}t\to0$. 定义映射 $T:H\to{}L^2(\bb{R})$, $Tf=f\sqrt{\omega}$. 则

$$
\lV{}Tf_n-Tf_m\rV_{L^2}^2=\int_{\bb{R}}\lv{}f_n-f_m\rv^2\omega\,\rm{d}t=\lV{}f_n-f_m\rV_H^2\to0,
$$

故 $\{Tf_n\}$ 是 $L^2(\bb{R})$ 中的基本点列. 由**例 1.2.8 ($L^p(E)$ 是 Banach 空间)**, $L^2(\bb{R})$ 完备, 故存在 $g\in{}L^2(\bb{R})$ 使 $\lV{}Tf_n-g\rV_{L^2}\to0$. 令

$$
f(t)=\begin{cases}g(t)/\sqrt{\omega(t)},&\omega(t)>0,\\0,&\omega(t)=0.\end{cases}
$$

则 $f$ 可测, 且 $\int_{\bb{R}}\lv{}f\rv^2\omega\,\rm{d}t=\int_{\bb{R}}\lv{}g\rv^2\,\rm{d}t<\infty$, 故 $f\in{}H$. 又 $\lV{}f_n-f\rV_H=\lV{}Tf_n-g\rV_{L^2}\to0$, 即 $\{f_n\}$ 在 $H$ 中收敛于 $f$. 故 $H$ 按内积诱导的度量完备. 由 Hilbert 空间的定义, $H$ 是 Hilbert 空间.

$\bq$

## 1.3-8 (标准正交系重排后 Fourier 级数极限不变)

设 $\mathfrak{F}=\{e_1,e_2,\cd,e_n,\cd\}$ 是 Hilbert 空间 $(H,\lang\cdot,\cdot\rang)$ 的一组标准正交系, 将 $\mathfrak{F}$ 重排成另一个序列 $\{e_1',e_2',\cd,e_n',\cd\}$. 证明: 对于 $x\in{}H$,

$$
\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k\rang{}e_k=\lim_{n\to\infty}\sum_{k=1}^n\lang{}x,e_k'\rang{}e_k'.
$$

### 解答 1.3-8

记 $S_n=\sum_{k=1}^n\lang{}x,e_k\rang{}e_k$, $S_n'=\sum_{k=1}^n\lang{}x,e_k'\rang{}e_k'$.

先证两个极限都存在. 由**定理 1.3.1 (Bessel 不等式)**, $\sum_{k=1}^{\infty}\lv\lang{}x,e_k\rang\rv^2\le\lV{}x\rV^2<\infty$. 对 $m<{}n$, 由标准正交性 (**定义 1.3.1 (正交系与标准正交系)**) 与**定理 1.2.2 (勾股定理, Pythagoras 定理)**,

$$
\lV{}S_n-S_m\rV^2=\lV\sum_{k=m+1}^n\lang{}x,e_k\rang{}e_k\rV^2=\sum_{k=m+1}^n\lv\lang{}x,e_k\rang\rv^2\to0\quad(m,n\to\infty).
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

两式相减得 $\lang{}S-S',e_j\rang=0$ 对一切 $j$ 成立. 由**引理 1.2.4 (内积的连续性)**, $\lang{}S-S',z\rang=0$ 对一切 $z\in\bar{\op{span}\{e_k\}}$ 成立. 而每个 $S_n\in\op{span}\{e_k\}$, 故 $S\in\bar{\op{span}\{e_k\}}$; 同理 $S'\in\bar{\op{span}\{e_k\}}$. 于是 $S-S'\in\bar{\op{span}\{e_k\}}$, 特别地 $\lang{}S-S',S-S'\rang=0$. 由**定义 1.2.3 (内积空间)** (iii) 的正定性, $S-S'=0$, 即 $S=S'$.

$\bq$

## 1.3-10 (完全但不完备的标准正交系)

令 $f_0=1+\sum_{n=1}^{\infty}\fr{1}{n}(\cos{}nx+\sin{}nx)$. 设 $H$ 是 $L^2[0,2\pi]$ 中由

$$
\{f_0,\cos{}x,\sin{}x,\cd,\cos{}nx,\sin{}nx,\cd\}
$$

张成的线性子空间. 给出 $H$ 中的一组完全标准正交系, 但不是完备的.

### 解答 1.3-10

取 $\cal{E}=\{\sqrt2\cos{}nx,\sqrt2\sin{}nx:n=1,2,\cd\}$.

先证 $\cal{E}$ 是 $H$ 中的标准正交系. 由**例 1.3.3 (三角多项式标准正交系)**, $\{1,\sqrt2\cos{}nx,\sqrt2\sin{}nx:n\ge1\}$ 是 $L^2[0,2\pi]$ 的标准正交系. 由**定义 1.3.1 (正交系与标准正交系)**, 标准正交系的子集仍是标准正交系, 故 $\cal{E}$ 是 $L^2[0,2\pi]$ 的标准正交系. 又 $\sqrt2\cos{}nx,\sqrt2\sin{}nx\in{}H$ (因为 $\cos{}nx,\sin{}nx\in{}H$ 且 $H$ 是线性子空间), 故 $\cal{E}$ 是 $H$ 中的标准正交系.

再证 $\cal{E}$ 在 $H$ 中完全. 设 $x\in{}H$ 且 $x\perp\cal{E}$. 由 $H=\op{span}\{f_0,\cos{}nx,\sin{}nx:n\ge1\}$ 是有限线性组合全体, 存在 $c_0\in\bb{K}$ 与有限个 $c_k,d_k$ 使

$$
x=c_0f_0+\sum_{k=1}^{N}(c_k\cos{}kx+d_k\sin{}kx).
$$

对 $k\ge1$, 由 $x\perp\cal{E}$ 与 $\cal{E}$ 中元素分别与 $\cos{}kx,\sin{}kx$ 只相差常数倍, 故 $x\perp\cos{}kx$ 且 $x\perp\sin{}kx$. 由**例 1.3.3 (三角多项式标准正交系)** 计算得 $\lang\cos{}kx,\cos{}kx\rang=\fr12$, 且 $f_0$ 展开式中 $\cos{}kx$ 的系数为 $\fr{1}{k}$, 故 $\lang{}f_0,\cos{}kx\rang=\fr{1}{k}\cdot\fr{1}{2}=\fr{1}{2k}$. 于是

$$
0=\lang{}x,\cos{}kx\rang=c_0\lang{}f_0,\cos{}kx\rang+c_k\lang\cos{}kx,\cos{}kx\rang=\fr{c_0}{2k}+\fr{c_k}{2},
$$

即 $c_k=-\fr{c_0}{k}$. 同理, $0=\lang{}x,\sin{}kx\rang$ 给出 $d_k=-\fr{c_0}{k}$. 由于 $x$ 是有限线性组合, 当 $k>N$ 时 $c_k=d_k=0$, 代入 $c_k=-c_0/k$ 得 $c_0=0$, 从而一切 $c_k=d_k=0$, 即 $x=0$. 由**定理 1.3.2 (标准正交基的等价条件)** (iii), $\cal{E}$ 在 $H$ 中完全.

最后证 $\cal{E}$ 不完备. 取 $x=f_0\in{}H$. 由**例 1.3.3 (三角多项式标准正交系)** 计算得 $\lang1,1\rang=1$, $\lang\cos{}nx,\cos{}nx\rang=\lang\sin{}nx,\sin{}nx\rang=\fr12$, 且不同项互相正交, 故

$$
\lV{}f_0\rV^2=\lang1,1\rang+\sum_{n=1}^{\infty}\fr{1}{n^2}(\lang\cos{}nx,\cos{}nx\rang+\lang\sin{}nx,\sin{}nx\rang)=1+\sum_{n=1}^{\infty}\fr{1}{n^2}.
$$

由巴塞尔问题, $\sum_{n=1}^{\infty}\fr{1}{n^2}=\fr{\pi^2}{6}$, 故 $\lV{}f_0\rV^2=1+\fr{\pi^2}{6}$. 另一方面, $\lang{}f_0,\sqrt2\cos{}nx\rang=\fr{1}{n}\lang\cos{}nx,\sqrt2\cos{}nx\rang=\fr{\sqrt2}{2n}=\fr{1}{\sqrt2\,n}$, 同理 $\lang{}f_0,\sqrt2\sin{}nx\rang=\fr{1}{\sqrt2\,n}$, 故

$$
\sum_{e\in\cal{E}}\lv\lang{}f_0,e\rang\rv^2=\sum_{n=1}^{\infty}(\fr{1}{2n^2}+\fr{1}{2n^2})=\sum_{n=1}^{\infty}\fr{1}{n^2}=\fr{\pi^2}{6}<1+\fr{\pi^2}{6}=\lV{}f_0\rV^2.
$$

即 Parseval 等式不成立. 由**定理 1.3.2 (标准正交基的等价条件)** (iv), $\cal{E}$ 不完备.

综上, $\cal{E}=\{\sqrt2\cos{}nx,\sqrt2\sin{}nx:n=1,2,\cd\}$ 是 $H$ 中的一组完全但不完备的标准正交系.

$\bq$

> 由于 $H$ 是张成的线性子空间, 不是闭包, 因此并不是 Hilbert 空间, 这样完全与完备就不强捆绑了, 本题目就是一个反例. 实际上, 我们构造的这个反例, 其不完备很好理解, 因为相较于标准的正交基缺少了 $1$, 因此分解 $f_0$ 必然能得出 Parseval 等式不成立; 而其符合完全性的原因是, 题目中的 $H$ 中, 我们拿不出一个完全 "干净" 的 $1$, 即不带附加项的 $1$, 这就导致了很大的 $k$ 对应的 $c_k=0$ 连坐了 $c_0=0$, 进而全为 $0$. 反观正规的 Hilbert 空间中, 若完备性不满足, 则完全性也不满足, 因为此时的 $1\ne0$ 便是反例.
