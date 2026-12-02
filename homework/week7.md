# week7

> **引理 1.2.3 (Cauchy-Schwarz 不等式)**
> 
> 对内积空间中任意 $x,y$, 成立 $\lv\lang{}x,y\rang\rv^2\le\lang{}x,x\rang\lang{}y,y\rang$.

> **定理 1.3.2 (标准正交基的等价条件)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系, 下列命题等价:
>
> (i) 对任意 $x\in{}H$, $x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda$;
>
> (ii) $\bar{\op{span}\{e_\lambda:\lambda\in\Lambda\}}=H$;
>
> (iii) $\mathfrak{F}$ 是完全的, 即若 $x\in{}H$ 满足 $x\perp{}e_\lambda$ ($\forall\lambda\in\Lambda$), 则 $x=0$;
>
> (iv) $\mathfrak{F}$ 是完备的, 即对任意 $x\in{}H$, Parseval 等式 $\lV{}x\rV^2=\sum_{\lambda\in\Lambda}\lv\lang{}x,e_\lambda\rang\rv^2$ 成立.
> 
> 满足上述条件之一的标准正交系称为 $H$ 中的标准正交基.

> **推论 1.3.3 (正交补与稠密性)**
> 
> 设 $H$ 是 Hilbert 空间, $M$ 是 $H$ 的线性子空间, 那么 $\bar{M}=(M^\perp)^\perp$. 特别地, $M^\perp=\{0\}$ 的充要条件是 $M$ 在 $H$ 中稠密.

> **例 1.3.9 (Hermite 多项式构成完备正交系)**
> 
> 令 $H_n(t)=(-1)^n\rm{e}^{t^2}\fr{\rm{d}^n}{\rm{d}t^n}\rm{e}^{-t^2}$ 为 Hermite 多项式, 则 $\psi_n(t)=(2^nn!\sqrt\pi)^{-1/2}\rm{e}^{-t^2/2}H_n(t)$ 组成 $L^2(\bb{R},\rm{e}^{-x^2}\rm{d}m(x))$ 中的完备标准正交系.

> **注 1.4.1 ($L^{p}$ 中的稠密子集)**
> 
> (i) $L^p(\bb{R}^n)$ ($1\le{}p<\infty$) 中的简单函数全体, 阶梯函数全体以及 $C_c^\infty(\bb{R}^n)$ 均是稠密子集;
> 
> (ii) 在 $L^\infty[a,b]$ 中只有简单函数全体稠密.

> **定义 1.4.5 (稠密性)**
> 
> 在度量空间 $(X,d)$ 中, 对于 $X$ 中一个子集 $A$, 称 $A$ 在 $X$ 中稠密是指 $X\subset\bar{A}$ (即 $\bar{A}=X$).

> **定义 1.4.7 (完备性)**
> 
> (i) 若 $\{x_n\}$ 满足: 对任意 $\ep>0$, 存在 $N$, 使 $n,m\ge{}N$ 时 $d(x_n,x_m)<\ep$, 则称 $\{x_n\}$ 是基本点列 (Cauchy 点列);
> 
> (ii) 若每个基本点列都收敛, 则称 $X$ 完备;
> 
> (iii) 完备赋范线性空间称为 Banach 空间;
> 
> (iv) 完备内积空间称为 Hilbert 空间.

> **例 1.4.13 ($L^{p}(E)$ 是 Banach 空间)**
> 
> 设 $E$ 是 $\bb{R}^n$ 的 Lebesgue 可测集, 则 $L^p(E)$ ($1\le{}p<\infty$) 是 Banach 空间; 特别地, $L^2(E)$ 是 Hilbert 空间.

> **定理 2.1.1 (线性算子有界与连续的等价条件)**
> 
> 设 $(X,\lV\cdot\rV),(Y,\lV\cdot\rV)$ 是赋范线性空间, $T:X\to{}Y$ 是线性映射, 则下列命题等价:
> 
> (i) $T$ 是连续映射;
> 
> (ii) $T$ 在点 $0$ 连续;
> 
> (iii) 存在 $M>0$, 使得 $\lV{}Tx\rV\le{}M\lV{}x\rV$.
> 
> 如果算子 $T$ 满足定理中任一条件, 就称 $T$ 是有界算子; 否则就称 $T$ 为无界算子.

> **例 2.1.1 (矩阵表示的线性算子)**
> 
> 设 $\bb{K}^n$ 是 $n$ 维 (实或复系数) 向量空间, 在 $\bb{K}^n$ 中取一组基 $\{e_1,e_2,\cd,e_n\}$. 相应于任意一个 $n$ 阶方阵 $(t_{ji})$, 作 $\bb{K}^n\to\bb{K}^n$ 的算子 $T$ 如下: 当 $x=\sum_{i=1}^{n}x_ie_i$ 时, $y=Tx=\sum_{j=1}^{n}y_je_j$, 其中 $y_j=\sum_{i=1}^{n}t_{ji}x_i$ ($j=1,2,\cd,n$). 这样定义的 $T$ 是一个线性算子, 这个算子在线性代数中称为线性变换. 算子 $T$ 显然由矩阵 $(t_{ji})$ 唯一确定, 有时就直接记为 $T=(t_{ji})$.

> **定义 2.1.2 (算子范数)**
> 
> 设 $T$ 为赋范线性空间 $X$ 到赋范线性空间 $Y$ 的有界算子, 称 $\lV{}T\rV=\sup_{x\neq0}\fr{\lV{}Tx\rV}{\lV{}x\rV}$ 为算子 $T$ 的范数. 对有界线性算子 $T$, 成立 $\lV{}Tx\rV\le\lV{}T\rV\lV{}x\rV,\quad\forall{}x\in{}X$.

> **例 2.1.6 (Fourier 变换)**
> 
> 对 $f\in{}L^1(\bb{R})$, 定义它的 Fourier 变换 $\cal{F}(f)$ (或记作 $\hat{f}$) 为 $\cal{F}(f)(t)=\int_{\bb{R}}f(x)\rm{e}^{-2\pi\rm{i}tx}\,\rm{d}x,\quad{}f\in{}L^1(\bb{R})$. 则 $\hat{f}$ 是 $\bb{R}$ 上的连续函数, 且当 $\lv{}t\rv\to\infty$ 时 $\hat{f}(t)\to0$; 因此 $\cal{F}:f\mapsto\hat{f}$ 是 $L^1(\bb{R})$ 到 $c_0(\bb{R})$ 的线性算子.

> **例 2.1.8 (有限维赋范空间上的线性算子连续)**
> 
> 有限维赋范空间中的线性算子是连续算子.

> **例 2.1.9 (微分算子的无界性)**
> 
> 设 $X=C^{(1)}[a,b]$, 视 $X$ 为 $C[a,b]$ 的子空间 (就是说, $X$ 中的范数取为 $C[a,b]$ 中的范数) 时, $X$ 也成为一个赋范线性空间. 定义算子 $D:X\to{}C[a,b]$ 如下: $(Dx)(t)=\fr{\rm{d}}{\rm{d}t}x(t),\quad\forall{}x\in{}X$. 那么 $D$ 显然是线性算子. $D$ 是无界的: 取 $x_n(t)=\rm{e}^{-n(t-a)}$, 则 $\lV{}x_n\rV=1$, 但 $(Dx_n)(t)=-n\rm{e}^{-n(t-a)}$, 故 $\lV{}Dx_n\rV=n\to\infty$.

> **例 2.2.1 (线性泛函的核 (iv))**
> 
> 设 $1\le{}q\le\infty$, $\fr1q+\fr1p=1$. 对于 $\varphi\in{}L^q[a,b]$, 令 $F_\varphi(\psi)=\int_{[a,b]}\psi(t)\bar{\varphi(t)}\,\rm{d}t$, 由 Hölder 不等式, $F_\varphi$ 为 $L^p[0,1]$ 上的有界线性泛函, 且 $\lV{}F_\varphi\rV=\lV\varphi\rV_q$. 它的核 $\ker{}F_\varphi=\{\psi\in{}L^p[0,1]:\,\int_0^1\psi(t)\bar{\varphi(t)}\,\rm{d}t=0\}$.

> **定义 2.2.2 (保范算子与同构)**
> 
> 设 $X,Y$ 是两个赋范线性空间, $U$ 是 $X$ 到 $Y$ 的映射.
>
> (i) 如果对一切 $x\in{}X$, 有 $\lV{}Ux\rV=\lV{}x\rV$, 那么称 $U$ 是 $X$ 到 $Y$ 的保范算子;
>
> (ii) 如果 $U$ 不但是保范的, 又是线性的, 而且还实现 $X$ 到 $Y$ 上的一一对应, 那么我们就称 $U$ 是 $X$ 到 $Y$ 上的 (保范) 同构映射;
>
> (iii) 若空间 $X,Y$ 之间存在一个从 $X$ 到 $Y$ 上的 (保范) 同构映射, 就称 $X$ 和 $Y$ 同构, 记为 $X\cong{}Y$.

> **定理 2.2.2 (Riesz 表示定理)**
> 
> 设 $H$ 是 Hilbert 空间, $F$ 是 $H$ 上的连续线性泛函, 那么存在唯一的向量 $y\in{}H$, 使得 $F(x)=\lang{}x,y\rang,\quad\forall{}x\in{}H$, 并且 $\lV{}F\rV=\lV{}y\rV$.

> **例 2.2.2 (算子导出的共轭双线性泛函)**
> 
> 设 $T$ 是 $H$ 上的线性算子, 则 $T$ 导出的泛函 $\varphi(x,y)=(Tx,y)$ 是共轭双线性泛函. 如果 $T$ 还是有界的, 那么 $\varphi$ 也是有界的共轭双线性泛函且 $\lV\varphi\rV=\lV{}T\rV$.

> **定义 2.2.3 (共轭双线性泛函)**
> 
> 设 $H$ 是内积空间, $\varphi(x,y)$ 是 $H$ 上的二元泛函.
>
> (i) 如果对于任何 $x,y,z\in{}H$ 及 $\alpha,\beta\in\bb{C}$, 都成立 $\varphi(\alpha{}x+\beta{}y,z)=\alpha\varphi(x,z)+\beta\varphi(y,z)$, $\varphi(z,\alpha{}x+\beta{}y)=\bar\alpha\varphi(z,x)+\bar\beta\varphi(z,y)$, 那么称 $\varphi(\cdot,\cdot)$ 是 $H$ 上的共轭双线性泛函.
>
> (ii) 如果对于任何 $x,y\in{}H$ 成立 $\varphi(x,y)=\bar{\varphi(y,x)}$, 那么称 $\varphi(x,y)$ 是 $H$ 上的 Hermite 泛函.
>
> (iii) 对共轭双线性泛函 $\varphi$, 如果有正常数 $c$ 使得 $\lv\varphi(x,y)\rv\le{}c\lV{}x\rV\lV{}y\rV$, $\forall{}x,y\in{}H$, 那么称 $\varphi$ 是 $H$ 上有界的共轭双线性泛函, $\lV\varphi\rV=\sup_{\lV{}x\rV=\lV{}y\rV=1}\lv\varphi(x,y)\rv$ 称为泛函 $\varphi$ 的范数.

> **定理 2.2.6 (Hermite 泛函的有界性)**
> 
> 设 $\varphi(\cdot,\cdot)$ 是复 Hilbert 空间 $H$ 上的共轭双线性 Hermite 泛函, 且存在常数 $c$ 使得 $\lv\varphi(x,x)\rv\le{}c\lV{}x\rV^2,\quad\forall{}x\in{}H$, 那么 $\varphi$ 是有界的, 且 $\lV\varphi\rV\le{}c$.

## 2.1-1 (零空间闭并不蕴含算子有界)

设 $T$ 是赋范线性空间 $X$ 到赋范线性空间 $Y$ 的线性算子. 如果零空间 $\ker(T)=\{x:Tx=0\}$ 是闭集, 问 $T$ 是否有界?

### 解答 2.1-1

不一定. 反例取自**例 2.1.9 (微分算子的无界性)**: 取 $X=C^{(1)}[a,b]$ 按 $C[a,b]$ 的范数 $\lV{}x\rV=\max_{t\in[a,b]}\lv{}x(t)\rv$, $Y=C[a,b]$, $T=D$, 其中 $$(Dx)(t)=\fr{\rm{d}}{\rm{d}t}x(t),\quad{}x\in{}X.$$ 先证 $\ker{}D$ 是 $X$ 的闭集. 由 $Dx=0$ 当且仅当 $x'$ 在 $[a,b]$ 上恒为 $0$, 而闭区间上导数恒为 $0$ 的函数是常值函数, 故 $$\ker{}D=\{x\in{}X:\,\exists\,c\in\bb{R},x(t)=c,\forall\,t\in[a,b]\}.$$ 设 $\{x_n\}\subset\ker{}D$ 且 $x_n\to{}x$ 于 $X$, 则 $x_n\equiv{}c=x$, $\forall\,n\in\bb{N}$. 故 $x\in\ker{}D$, 即 $\ker{}D$ 闭.

$\bq$

再证 $D$ 无界. 取 $x_n(t)=\rm{e}^{-n(t-a)}$, 则 $\lV{}x_n\rV=\max_t\rm{e}^{-n(t-a)}=1$, 而 $(Dx_n)(t)=-n\rm{e}^{-n(t-a)}$, 故 $\lV{}Dx_n\rV=n$ 无界.

$\bq$

## 2.1-2 (稠密子空间上算子范数的双变量表示)

设 $E$ 是 Hilbert 空间 $H$ 的一个稠密的线性子空间, $T\in\mathfrak{B}(H)$. 证明:

$$
\lV{}T\rV=\sup\{\lv\lang{}Tx,y\rang\rv:\,x,y\in{}E,\lV{}x\rV=\lV{}y\rV=1\}.
$$

### 解答 2.1-2

记右端为 $S$.

先证 $S\le\lV{}T\rV$. 任取 $x,y\in{}E$ 且 $\lV{}x\rV=\lV{}y\rV=1$. 由**引理 1.2.3 (Cauchy-Schwarz 不等式)** 与**定义 2.1.2 (算子范数)**,

$$
\lv\lang{}Tx,y\rang\rv\le\lV{}Tx\rV\lV{}y\rV=\lV{}Tx\rV\le\lV{}T\rV\lV{}x\rV\le\lV{}T\rV.
$$

对这样的 $x,y$ 取上确界即得 $S\le\lV{}T\rV$.

$\bq$

再证 $S\ge\lV{}T\rV$. 任给 $\ep>0$. 由**例 2.2.2 (算子导出的共轭双线性泛函)**, $\lV{}T\rV=\sup_{\lV{}x\rV=\lV{}y\rV=1}\lv\lang{}Tx,y\rang\rv$, 故存在 $x_0,y_0\in{}H$ 满足 $\lV{}x_0\rV=\lV{}y_0\rV=1$ 且

$$
\lv\lang{}Tx_0,y_0\rang\rv>\lV{}T\rV-\ep.\tag{2.1-2-1}
$$

由 $E$ 在 $H$ 中稠密, 依据**定义 1.4.5 (稠密性)**, 存在 $\{x_n\},\{y_n\}\subset{}E$ 使 $\lV{}x_n-x_0\rV\to0$, $\lV{}y_n-y_0\rV\to0$. 令 $\tilde{x}_n=x_n/\lV{}x_n\rV$, $\tilde{y}_n=y_n/\lV{}y_n\rV$; 则 $\tilde{x}_n,\tilde{y}_n\in{}E$, $\lV\tilde{x}_n\rV=\lV\tilde{y}_n\rV=1$, 得 $\lang{}T\tilde{x}_n,\tilde{y}_n\rang\to\lang{}Tx_0,y_0\rang$. 结合 (2.1-2-1), 当 $n$ 充分大时 $\lv\lang{}T\tilde{x}_n,\tilde{y}_n\rang\rv>\lV{}T\rV-\ep$. 因 $\tilde{x}_n,\tilde{y}_n$ 是 $E$ 中的单位向量, 故左侧取上确界有 $S\ge\lV{}T\rV-\ep$; 令 $\ep\to0$ 得 $S\ge\lV{}T\rV$.

$\bq$

## 2.1-3 (矩阵算子在两种范数下的范数)

在**例 2.1.1 (矩阵表示的线性算子)** 中, 如果规定向量 $x=\sum_{i=1}^{n}x_ie_i$ 的范数为 $\lV{}x\rV=\max_{1\le{}i\le{}n}\lv{}x_i\rv$, 求出其中算子 $T$ 的范数; 如果规定向量 $x$ 的范数为 $\lV{}x\rV=(\sum_{i=1}^{n}\lv{}x_i\rv^2)^{\fr12}$, 证明其中算子的范数满足

$$
\max_{1\le{}j\le{}n}(\sum_{i=1}^{n}\lv{}t_{ji}\rv^2)^{\fr12}\le\lV{}T\rV\le(\sum_{j=1}^{n}\sum_{i=1}^{n}\lv{}t_{ji}\rv^2)^{\fr12}.
$$

### 解答 2.1-3

由**例 2.1.1 (矩阵表示的线性算子)**, $Tx=y$, 其中 $(Tx)_j=y_j=\sum_{i=1}^{n}t_{ji}x_i$ ($j=1,\cd,n$).

(1) 范数为 $\lV{}x\rV=\max_i\lv{}x_i\rv$ 时.

上界: 对任意 $x$ 与任意 $j$,

$$
\lv(Tx)_j\rv=\lv\sum_{i=1}^{n}t_{ji}x_i\rv\le\sum_{i=1}^{n}\lv{}t_{ji}\rv\lv{}x_i\rv\le(\max_{1\le{}i\le{}n}\lv{}x_i\rv)\sum_{i=1}^{n}\lv{}t_{ji}\rv\le\lV{}x\rV\max_{1\le{}j\le{}n}\sum_{i=1}^{n}\lv{}t_{ji}\rv,
$$

对 $j$ 取最大值得 $\lV{}Tx\rV\le\lV{}x\rV\max_j\sum_i\lv{}t_{ji}\rv$, 故由**定义 2.1.2 (算子范数)** 有 $\lV{}T\rV\le\max_j\sum_i\lv{}t_{ji}\rv$.

$\bq$

下界: 取指标 $j_0$ 使 $\sum_{i=1}^{n}\lv{}t_{j_0i}\rv=\max_j\sum_i\lv{}t_{ji}\rv$, 并令

$$
x_i=\begin{cases}\bar{t_{j_0i}}/\lv{}t_{j_0i}\rv,&t_{j_0i}\neq0,\\1,&t_{j_0i}=0.\end{cases}
$$

则 $\lv{}x_i\rv=1$ ($\forall{}i$), 故 $\lV{}x\rV=1$, 且 $t_{j_0i}x_i=\lv{}t_{j_0i}\rv$, 于是 $(Tx)_{j_0}=\sum_{i=1}^{n}\lv{}t_{j_0i}\rv$. 因而

$$
\lV{}T\rV\ge\fr{\lV{}Tx\rV}{\lV{}x\rV}\ge\lv(Tx)_{j_0}\rv=\sum_{i=1}^{n}\lv{}t_{j_0i}\rv=\max_{1\le{}j\le{}n}\sum_{i=1}^{n}\lv{}t_{ji}\rv.
$$

$\bq$

> 依据范数的定义, 先看 $\lV{}Tx\rV$ 最大能放大多少, 分离出 $\lV{}x\rV$ 后得到 $\lV{}T\rV$ 的上界; 再亲自构造一套 $T$ 与 $x$ 证明此上界真的能达到.

(2) 范数为 $\lV{}x\rV=(\sum_i\lv{}x_i\rv^2)^{\fr12}$ 时.

上界: 对每个 $j$, 把 $(t_{ji})_{i=1}^n$ 与 $(x_i)_{i=1}^n$ 都看作 $\bb{C}^n$ 中的向量, 由**引理 1.2.3 (Cauchy-Schwarz 不等式)**,

$$
\lv(Tx)_j\rv^2=\lv\sum_{i=1}^{n}t_{ji}x_i\rv^2\le(\sum_{i=1}^{n}\lv{}t_{ji}\rv^2)(\sum_{i=1}^{n}\lv{}x_i\rv^2).
$$

对 $j$ 求和得

$$
\lV{}Tx\rV^2=\sum_{j=1}^{n}\lv(Tx)_j\rv^2\le(\sum_{j=1}^{n}\sum_{i=1}^{n}\lv{}t_{ji}\rv^2)\lV{}x\rV^2,
$$

故 $\lV{}T\rV\le(\sum_{j}\sum_{i}\lv{}t_{ji}\rv^2)^{\fr12}$.

$\bq$

下界: 取指标 $j_0$ 使 $\sum_{i=1}^{n}\lv{}t_{j_0i}\rv^2=\max_{1\le{}j\le{}n}\sum_{i=1}^{n}\lv{}t_{ji}\rv^2$, 并令 $x_i=\bar{t_{j_0i}}$. 则

$$
\lV{}x\rV=(\sum_{i=1}^{n}\lv{}t_{j_0i}\rv^2)^{\fr12},\quad(Tx)_{j_0}=\sum_{i=1}^{n}t_{j_0i}\bar{t_{j_0i}}=\sum_{i=1}^{n}\lv{}t_{j_0i}\rv^2,
$$

于是

$$
\lV{}T\rV\ge\fr{\lV{}Tx\rV}{\lV{}x\rV}\ge\fr{\lv(Tx)_{j_0}\rv}{\lV{}x\rV}=\fr{\sum_{i=1}^{n}\lv{}t_{j_0i}\rv^2}{\lV{}x\rV}=(\sum_{i=1}^{n}\lv{}t_{j_0i}\rv^2)^{\fr12}.
$$

$\bq$

## 2.1-4 ($l^{p}$ 上由矩阵给定的算子)

作赋范线性空间 $l^p$ ($1<{}p<\infty$) 中算子 $T$ 如下: 当 $x=\{x_\nu\}\in{}l^p$ 时, $Tx=\{y_\mu\}$, 其中

$$
y_\mu=\sum_{\nu=1}^{\infty}t_{\mu\nu}x_\nu,\quad\mu=1,2,\cd,
$$

且

$$
\sum_{\mu=1}^{\infty}(\sum_{\nu=1}^{\infty}\lv{}t_{\mu\nu}\rv^q)^{\fr{p}q}<\infty,\quad\fr1p+\fr1q=1.
$$

证明 $T$ 是 $l^p$ 上有界线性算子. 又问 $l^p$ 上有界线性算子是否都是这种形式?

### 解答 2.1-4

记

$$
C=\sum_{\mu=1}^{\infty}(\sum_{\nu=1}^{\infty}\lv{}t_{\mu\nu}\rv^q)^{\fr{p}q}<\infty.
$$

$T$ 的线性性由矩阵乘法的线性性直接得到. 再证 $T$ 有界. 记 $c_\mu=(\sum_{\nu}\lv{}t_{\mu\nu}\rv^q)^{\fr1q}$, 由上面的 Hölder 不等式

$$
\lv{}y_\mu\rv=\lv\sum_{nu}t_{\mu\nu}x_\nu\rv\le(\sum_\nu\lv{}t_{\nu\mu}\rv^q)^{1/q}(\sum_\nu\lv{}x_\nu\rv^p)^{1/p}=c_\mu\lV{}x\rV_p.
$$

于是

$$
\lV{}Tx\rV_p^p=\sum_{\mu=1}^{\infty}\lv{}y_\mu\rv^p\le\sum_{\mu=1}^{\infty}c_\mu^p\lV{}x\rV_p^p=C\lV{}x\rV_p^p,
$$

即 $\lV{}Tx\rV_p\le{}C^{\fr1p}\lV{}x\rV_p$; 由**定义 2.1.2 (算子范数)** 得 $\lV{}T\rV\le{}C^{\fr1p}<\infty$.

$\bq$

每个 $l^p$ 上的有界线性算子都有矩阵形式. 设 $T\in\mathfrak{B}(l^p)$, 记 $e_\nu$ 为第 $\nu$ 个标准单位向量, $t_{\mu\nu}=(Te_\nu)_\mu$. 因 $\sum_{\nu>N}\lv{}x_\nu\rv^p\to0$, 有 $x^{(N)}=\sum_{\nu\le{}N}x_\nu{}e_\nu\to{}x$ ($N\to\infty$); 由**定理 2.1.1 (线性算子有界与连续的等价条件)** $T$ 连续, 故

$$
Tx=\lim_{N\to\infty}Tx^{(N)}=\lim_{N\to\infty}\sum_{\nu=1}^{N}x_\nu{}Te_\nu.
$$

于是

$$
y_\mu=(Tx)_\mu=\lim_{N\to\infty}\sum_{\nu=1}^{N}x_\nu(Te_\nu)_\mu=\sum_{\nu=1}^{\infty}t_{\mu\nu}x_\nu,
$$

$\bq$

求和条件不一定都满足. 取恒等算子 $T=I$, 其矩阵为 $t_{\mu\nu}=\delta_{\mu\nu}$, 此时 $\sum_{\nu}\lv{}t_{\mu\nu}\rv^q=1$, 从而 $\sum_{\mu}(\sum_{\nu}\lv{}t_{\mu\nu}\rv^q)^{\fr{p}q}=\sum_{\mu}1=\infty$.

$\bq$

## 2.1-5 (积分算子的范数)

$T$ 是 $C[a,b]$ 到自身的积分算子:

$$
(T\varphi)(s)=\int_a^bK(s,t)\varphi(t)\rm{d}t,\quad\varphi\in{}C[a,b],
$$

其中 $K(s,t)$ 是 $[a,b]\times[a,b]$ 上二元连续函数. 证明

$$
\lV{}T\rV=\max_{a\le{}s\le{}b}\int_a^b\lv{}K(s,t)\rv\rm{d}t.
$$

### 解答 2.1-5

记 $M=\max_{a\le{}s\le{}b}\int_a^b\lv{}K(s,t)\rv\rm{d}t$. 上界. 对任意 $\varphi\in{}C[a,b]$ 与 $s\in[a,b]$,

$$
\lv(T\varphi)(s)\rv\le\int_a^b\lv{}K(s,t)\rv\lv\varphi(t)\rv\rm{d}t\le\lV\varphi\rV\int_a^b\lv{}K(s,t)\rv\rm{d}t\le{}M\lV\varphi\rV,
$$

对 $s$ 取最大值得 $\lV{}T\varphi\rV\le{}M\lV\varphi\rV$, 故 $\lV{}T\rV\le{}M$.

$\bq$

下界. 取 $s_0\in[a,b]$ 使 $\int_a^b\lv{}K(s_0,t)\rv\rm{d}t=M$. 由**注 1.4.1 ($L^{p}$ 中的稠密子集)(i)** (取 $n=1$, $p=1$), 存在 $g_n\in{}C_c^\infty(\bb{R})$ 使

$$
g_n\to\chi_{[a,b]}(t)\op{sign}(K(s_0,t))\quad\text{于~}L^1(\bb{R}).
$$

令 $\varphi_n=g_n|_{[a,b]}$, 则 $\varphi_n\in{}C[a,b]$ 且 $\lV\varphi_n\rV\le1$.

由于被积函数被可积函数 $\lv{}K(s_0,t)\rv$ 控制, 由控制收敛定理,

$$
(T\varphi_n)(s_0)=\int_a^bK(s_0,t)\varphi_n(t)\rm{d}t\to\int_a^b\lv{}K(s_0,t)\rv\rm{d}t=M,\quad{}n\to\infty.
$$

由**定义 2.1.2 (算子范数)**

$$
\lV{}T\rV\ge\fr{\lV{}T\varphi_n\rV}{\lV\varphi_n\rV}\ge\lv(T\varphi_n)(s_0)\rv,
$$

令 $n\to\infty$ 得 $\lV{}T\rV\ge{}M$.

$\bq$

## 2.1-6 (微分算子的范数)

证明 $\fr{\rm{d}}{\rm{d}x}$ 是 $C^{(k)}[a,b]$ ($k\ge1$) 到 $C[a,b]$ 的连续线性算子, 并求出它的范数. 其中 $C^{(k)}[a,b]$ 是区间 $[a,b]$ 中具有连续的 $k$ 阶导函数的函数全体, 以

$$
\lV{}x\rV=\max_{0\le{}j\le{}k}\max_{t\in[a,b]}\lv{}x^{(j)}(t)\rv
$$

为范数.

### 解答 2.1-6

线性. 记 $T=\fr{\rm{d}}{\rm{d}x}$, 即 $(Tx)(t)=x'(t)$. 因求导是线性运算, 故 $T$ 是从 $C^{(k)}[a,b]$ 到 $C[a,b]$ 的线性算子.

连续性与 $\lV{}T\rV\le1$. 对任意 $x\in{}C^{(k)}[a,b]$,

$$
\lV{}Tx\rV=\max_{t\in[a,b]}\lv{}x'(t)\rv\le\max_{0\le{}j\le{}k}\max_{t\in[a,b]}\lv{}x^{(j)}(t)\rv=\lV{}x\rV,
$$

故由**定理 2.1.1 (线性算子有界与连续的等价条件)** ($(\rm{iii})\Rightarrow(\rm{i})$), $T$ 连续, 且由**定义 2.1.2 (算子范数)** 有 $\lV{}T\rV\le1$.

$\lV{}T\rV=1$. 取 $x(t)=\sin(t-a)$, 则 $\lV{}x\rV=1$. 且

$$
\lV{}Tx\rV=\max_{t\in[a,b]}\lv\cos(t-a)\rv=1,
$$

故 $\lV{}T\rV\ge1$. 结合得 $\lV{}T\rV=1$.

$\bq$

## 2.1-7 (一致有界算子列在稠密子空间上收敛则可延拓)

令 $X$ 是赋范线性空间, $L$ 是 $X$ 的稠密线性子空间, $Y$ 是 Banach 空间. 设 $\{T_n\}$ 是 $\mathfrak{B}(X,Y)$ 中的一致有界算子列: 即存在 $M>0$ 使得 $\lV{}T_n\rV\le{}M$. 且对每个 $x\in{}L$, $T_nx$ 都在 $Y$ 中收敛. 那么, 存在 $T\in\mathfrak{B}(X,Y)$, 使得对 $x\in{}X$, 都有 $\lim_{n\to\infty}\lV{}T_nx-Tx\rV=0$.

### 解答 2.1-7

由 $L$ 在 $X$ 中稠密 (**定义 1.4.5 (稠密性)**), $\{T_nx\}$ 对每个 $x\in{}X$ 都是 $Y$ 中的基本点列. 由 $Y$ 是 Banach 空间 (**定义 1.4.7 (完备性)**), $\{T_nx\}$ 收敛; 定义

$$
Tx=\lim_{n\to\infty}T_nx,\quad{}x\in{}X.
$$

$T$ 线性且 $T\in\mathfrak{B}(X,Y)$. 线性由极限的线性性成立; 在 $\lV{}T_nx\rV\le{}M\lV{}x\rV$ 中令 $n\to\infty$ 得 $\lV{}Tx\rV\le{}M\lV{}x\rV$. 故 $T$ 有界, 且 $\lV{}T\rV\le{}M$.

$\bq$

$T_nx\to{}Tx$ 对一切 $x\in{}X$ 成立. 对 $x\in{}X$ 与 $z\in{}L$,

$$
\lV{}T_nx-Tx\rV\le\lV{}T_n(x-z)\rV+\lV{}T_nz-Tz\rV+\lV{}T(z-x)\rV\le2M\lV{}x-z\rV+\lV{}T_nz-Tz\rV.\tag{2.1-7-2}
$$

任给 $\ep>0$. 由 $L$ 在 $X$ 中稠密 (**定义 1.4.5 (稠密性)**), 故 $2M\lV{}x-z\rV<\fr{\ep}{2}$. 对 $z\in{}L$, 由 (1) 知 $\lV{}T_nz-Tz\rV<\fr{\ep}{2}$. 代入 (2.1-7-2) 得 $\lV{}T_nx-Tx\rV<\ep$. 故 $\lim_{n\to\infty}\lV{}T_nx-Tx\rV=0$.

$\bq$

## 2.1-8 (阶梯函数的 Fourier 变换与 $L^{2}$ 上的等距延拓)

令 $A$ 为 $L^2(\bb{R})$ 中阶梯函数全体. 对 $f\in{}L^1(\bb{R})$, 定义它的 Fourier 变换 $T(f)$ (或记作 $\hat{f}$) 为 $T(f)(t)=\int_{\bb{R}}f(x)\rm{e}^{-2\pi\rm{i}tx}\,\rm{d}x,\quad{}f\in{}L^1(\bb{R})$. 则 $\hat{f}$ 是 $\bb{R}$ 上的连续函数, 且当 $\lv{}t\rv\to\infty$ 时 $\hat{f}(t)\to0$; 因此 $T:f\mapsto\hat{f}$ 是 $L^1(\bb{R})$ 到 $c_0(\bb{R})$ 的线性算子.

(i) 证明: 存在有界线性算子 $T:L^2(\bb{R})\to{}L^2(\bb{R})$, 使得 $T$ 是等距的: 即 $\lV{}Tf\rV=\lV{}f\rV$, 且对于 $f\in{}A$ 有 $T(f)=\hat{f}$.

(ii) 对 $L^2(\bb{R})$ 中函数 $f$, 如何合理定义 $\hat{f}$?

### 解答 2.1-8

(i) $f\mapsto\hat{f}$ 在 $A$ 上线性且保范. 线性由积分对 $f$ 的线性性得到. 因 $A$ 中每个函数是有限个区间指示函数的线性组合, 因此保范性只需对 $f=\chi_{[\alpha,\beta]}$ 验证. 对 $t\neq0$,

$$
\hat{f}(t)=\int_\alpha^\beta\rm{e}^{-2\pi\rm{i}tx}\,\rm{d}x=\rm{e}^{-\pi\rm{i}t(\alpha+\beta)}\fr{\sin(\pi{}t(\beta-\alpha))}{\pi{}t},
$$

故

$$
\lv\hat{f}(t)\rv^2=\fr{\sin^2(\pi{}tL)}{\pi^2t^2},\quad{}L=\beta-\alpha>0.
$$

令 $u=\pi{}tL$, 则 $\rm{d}t=\rm{d}u/(\pi{}L)$, $\pi^2t^2=u^2/L^2$, 于是

$$
\int_{\bb{R}}\lv\hat{f}(t)\rv^2\rm{d}t=\int_{\bb{R}}\fr{L\sin^2u}{\pi{}u^2}\,\rm{d}u=\fr{L}{\pi}\cdot\pi=L=\lV{}f\rV_2^2.
$$

其中用了 $\int_{\bb{R}}\fr{\sin^2u}{u^2}\,\rm{d}u=\pi$ 与 $\lV{}f\rV_2^2=m([\alpha,\beta])=L$.

$\bq$

把 $f\mapsto\hat{f}$ 延拓到 $L^2(\bb{R})$. 由**注 1.4.1 ($L^{p}$ 中的稠密子集)(i)** (取 $n=1$, $p=2$), 阶梯函数全体在 $L^2(\bb{R})$ 中稠密. 任取 $f\in{}L^2(\bb{R})$, 由**例 1.4.13 ($L^{p}(E)$ 是 Banach 空间)**, $L^2(\bb{R})$ 完备, 故它收敛. 定义

$$
Tf=\lim_{n\to\infty}\hat{f}_n\quad\text{于~}L^2(\bb{R}).
$$

由极限的线性性可知 $T$ 线性; 又

$$
\lV{}Tf\rV_2=\lim_n\lV\hat{f}_n\rV_2=\lim_n\lV{}f_n\rV_2=\lV{}f\rV_2,
$$

故 $T$ 是等距的

$\bq$

(ii) 对 $f\in{}L^2(\bb{R})$, 定义 $\hat{f}:=Tf$, 即取 $\{f_n\}\subset{}A$ 使 $\lV{}f_n-f\rV_2\to0$ 后令 $\hat{f}$ 为 $\hat{f}_n$ 在 $L^2(\bb{R})$ 中的极限.

$\bq$

## 2.2-1 ($L^{q}$ 诱导的有界线性泛函的范数)

设 $1\le{}q\le\infty$, $\fr1q+\fr1p=1$. 对于 $\varphi\in{}L^q[a,b]$, 令 $F_\varphi(\psi)=\int_{[a,b]}\psi(t)\bar{\varphi(t)}\,\rm{d}t$, 由 Hölder 不等式, $F_\varphi$ 为 $L^p[0,1]$ 上的有界线性泛函. 证明 $\lV{}F_\varphi\rV=\lV\varphi\rV_q$.

### 解答 2.2-1

记 $F=F_\varphi$, 即 $F(\psi)=\int_a^b\psi(t)\bar{\varphi(t)}\,\rm{d}t$.

情形 $1<{}q<\infty$ (此时 $p=\fr{q}{q-1}$): 上界: 对任意 $\psi\in{}L^p[a,b]$, 由 Hölder 不等式,

$$
\lv{}F(\psi)\rv\le\int_a^b\lv\psi(t)\rv\lv\varphi(t)\rv\rm{d}t\le\lV\psi\rV_p\lV\varphi\rV_q,
$$

故 $\lV{}F\rV\le\lV\varphi\rV_q$.

$\bq$

下界: 若 $\lV\varphi\rV_q=0$, 则 $\varphi=0$ a.e., $F=0$, 等式平凡; 以下设 $\lV\varphi\rV_q>0$. 令

$$
\psi(t)=\lv\varphi(t)\rv^{q-2}\varphi(t)\quad(\text{在~}\varphi(t)=0\text{~处取~}0).
$$

则 $\lv\psi\rv=\lv\varphi\rv^{q-1}$, $g\bar\varphi=\lv\varphi\rv^{q-2}\varphi\bar\varphi=\lv\varphi\rv^{q}$. 由 $(q-1)p=q$ 得

$$
\lV\psi\rV_p^p=\int_a^b\lv\varphi\rv^{(q-1)p}\rm{d}t=\int_a^b\lv\varphi\rv^q\rm{d}t=\lV\varphi\rV_q^q,\quad{}F(\psi)=\int_a^b\lv\varphi\rv^q\rm{d}t=\lV\varphi\rV_q^q.
$$

由 $(q-1)p=q$ 得 $\lV\psi\rV_p=\lV\varphi\rV_q^{\fr{q}p}=\lV\varphi\rV_q^{q-1}$, 依据**定义 2.1.2 (算子范数)**,

$$
\lV{}F\rV\ge\fr{\lv{}F(\psi)\rv}{\lV\psi\rV_p}=\fr{\lV\varphi\rV_q^q}{\lV\varphi\rV_q^{q-1}}=\lV\varphi\rV_q.
$$

结合上界得 $\lV{}F\rV=\lV\varphi\rV_q$.

$\bq$

情形 $q=1$ (此时 $p=\infty$): 上界: $\lv{}F(\psi)\rv\le\lV\varphi\rV_1\lV\psi\rV_\infty$, 故 $\lV{}F\rV\le\lV\varphi\rV_1$.

$\bq$

下界: 令

$$
\psi(t)=\begin{cases}\varphi(t)/\lv\varphi(t)\rv,&\varphi(t)\neq0,\\0,&\varphi(t)=0,\end{cases}
$$

则 $\lv\psi\rv\le1$, 故 $\lV\psi\rV_\infty\le1$, 且 $\psi\bar\varphi=\lv\varphi\rv$, 于是 $F(\psi)=\int_a^b\lv\varphi\rv\rm{d}t=\lV\varphi\rV_1$, 从而 $\lV{}F\rV\ge\lV\varphi\rV_1$.

$\bq$

情形 $q=\infty$ (此时 $p=1$): 上界: $\lv{}F(\psi)\rv\le\lV\varphi\rV_\infty\lV\psi\rV_1$, 故 $\lV{}F\rV\le\lV\varphi\rV_\infty$.

$\bq$

下界: 对 $\ep>0$, 由 $\lV\varphi\rV_\infty$ 是本质上确界, 集合 $E_\ep=\{t\in[a,b]:\lv\varphi(t)\rv>\lV\varphi\rV_\infty-\ep\}$ 有正测度. 令

$$
\psi(t)=\fr{1}{m(E_\ep)}\chi_{E_\ep}(t)\fr{\varphi(t)}{\lv\varphi(t)\rv},
$$

则 $\lV\psi\rV_1=1$, 且

$$
F(\psi)=\fr{1}{m(E_\ep)}\int_{E_\ep}\lv\varphi(t)\rv\rm{d}t\ge\lV\varphi\rV_\infty-\ep,
$$

于是 $\lV{}F\rV\ge\lV\varphi\rV_\infty-\ep$; 令 $\ep\to0$ 得 $\lV{}F\rV\ge\lV\varphi\rV_\infty$.

$\bq$

## 2.2-3 (零集包含关系给出线性泛函的线性组合)

对线性空间 $L$ 上的线性泛函 $f,f_1,f_2,\cd,f_n$, 假设由 $f_1(x)=0,f_2(x)=0,\cd,f_n(x)=0$ 可推得 $f(x)=0$. 证明: 存在常数 $a_1,a_2,\cd,a_n$, 使得 $f=\sum_{k=1}^na_kf_k$.

### 解答 2.2-3

定义线性映射

$$
\Lambda:L\to\bb{K}^n,\quad\Lambda{}x=(f_1(x),f_2(x),\cd,f_n(x)),
$$

其线性性由各 $f_k$ 的线性性得到; 记 $M=\Lambda(L)\subset\bb{K}^n$, 它是 $\bb{K}^n$ 的线性子空间.

在 $M$ 上定义泛函 $g$ 为

$$
g(\Lambda{}x)=f(x),\quad{}x\in{}L.
$$

验证 $g$ 良定义: 若 $\Lambda{}x=\Lambda{}y$, 则 $f_k(x-y)=0$ ($k=1,\cd,n$), 由假设 $f(x-y)=0$, 即 $f(x)=f(y)$. $g$ 的线性性: 对 $x,y\in{}L$ 与 $\alpha,\beta\in\bb{K}$,

$$
g(\Lambda(\alpha{}x+\beta{}y))=f(\alpha{}x+\beta{}y)=\alpha{}f(x)+\beta{}f(y)=\alpha{}g(\Lambda{}x)+\beta{}g(\Lambda{}y).
$$

把 $g$ 延拓为 $\bb{K}^n$ 上的线性泛函 $\tilde{g}$, 则有 $\tilde{g}|_M=g$. 由于 $\bb{K}^n$ 上每个线性泛函都有 $\tilde{g}(y)=\sum_{k=1}^{n}a_ky_k$ 的形式, 于是对一切 $x\in{}L$,

$$
f(x)=g(\Lambda{}x)=\tilde{g}(\Lambda{}x)=\sum_{k=1}^{n}a_k(\Lambda{}x)_k=\sum_{k=1}^{n}a_kf_k(x),
$$

$\bq$

## 2.2-4 ($(l^{1})^{*}=l^{\infty}$)

证明 $(l^1)^*=l^\infty$.

### 解答 2.2-4

记 $l^1$ 上的范数为 $\lV{}x\rV_1=\sum_{n=1}^{\infty}\lv{}x_n\rv$, $l^\infty$ 上的范数为 $\lV\eta\rV_\infty=\sup_n\lv\eta_n\rv$.

先由 $l^\infty$ 中的元素作出 $(l^1)^*$ 中的元素. 对 $\eta=(\eta_n)\in{}l^\infty$, 令

$$
f_\eta(x)=\sum_{n=1}^{\infty}x_n\eta_n,\quad{}x=(x_n)\in{}l^1.
$$

该级数绝对收敛, 且

$$
\lv{}f_\eta(x)\rv\le\sum_{n=1}^{\infty}\lv{}x_n\rv\lv\eta_n\rv\le\lV\eta\rV_\infty\lV{}x\rV_1,
$$

故 $f_\eta\in(l^1)^*$ 且 $\lV{}f_\eta\rV\le\lV\eta\rV_\infty$.

$\bq$

另一方面, 取 $x=e_m$ (第 $m$ 个标准单位向量), 则 $\lV{}e_m\rV_1=1$ 且 $f_\eta(e_m)=\eta_m$, 故 $\lV{}f_\eta\rV\ge\lv\eta_m\rv$; 对 $m$ 取上确界得 $\lV{}f_\eta\rV\ge\lV\eta\rV_\infty$. 于是

$$
\lV{}f_\eta\rV=\lV\eta\rV_\infty.
$$

$\bq$

再证每个 $f\in(l^1)^*$ 都如此得到. 设 $f\in(l^1)^*$, 令 $\eta_n=f(e_n)$. 由 $f$ 连续 (**定理 2.1.1 (线性算子有界与连续的等价条件)**) 得

$$
f(x)=\sum_{n=1}^{\infty}x_nf(e_n)=\sum_{n=1}^{\infty}x_n\eta_n=f_\eta(x),
$$

$\bq$

最后得到同构. 记 $\Phi:l^\infty\to(l^1)^*$, $\Phi(\eta)=f_\eta$. 由上面两段, $\Phi$ 是线性双射且保范, 由**定义 2.2.2 (保范算子与同构)** 它是 $l^\infty$ 到 $(l^1)^*$ 上的保范同构映射, 故 $(l^1)^*=l^\infty$.

$\bq$

## 2.2-7 (多项式在加权 $L^{2}$ 空间中稠密)

令 $L^2(\bb{R},\rm{e}^{-t^2}\rm{d}t)$ 为 Hilbert 空间:

$$
L^2(\bb{R},\rm{e}^{-t^2}\rm{d}t)\overset{\text{def}}{=}\{f\;\text{在}\;\bb{R}\;\text{上~Lebesgue~可测}:\,\lV{}f\rV_2=(\int_{\bb{R}}\lv{}f(t)\rv^2\rm{e}^{-t^2}\rm{d}t)^{\fr12}<+\infty\}.
$$

证明: 多项式全体在 $L^2(\bb{R},\rm{e}^{-t^2}\rm{d}t)$ 中稠密.

### 解答 2.2-7

记 $H=L^2(\bb{R},\rm{e}^{-t^2}\rm{d}t)$, $P$ 为多项式全体. **推论 1.3.3 (正交补与稠密性)**, 只需证明对任意 $f\in{}H$, 若 $f\perp{}P$ 则 $f=0$. 由**例 1.3.9 (Hermite 多项式构成完备正交系)**, $\{\psi_n\}$ 关于 Lebesgue 测度标准正交, 且是完备的. 由**定理 1.3.2 (标准正交基的等价条件)(iii)**, $f\perp{}P$ 推出 $f=0$ 于 $H$.

$\bq$

## 2.2-9 (共轭双线性泛函有界 $\Leftrightarrow$ 二元连续)

证明: Hilbert 空间 $H$ 上共轭双线性泛函 $\varphi(\cdot,\cdot)$ 有界的充要条件是 $\varphi$ 是 $H$ 上二元连续函数 (即当 $x_n\to0$, $y_n\to0$ 时, $\varphi(x_n,y_n)\to0$).

### 解答 2.2-9

必要性. 设 $\varphi$ 有界, 即存在 $C>0$ 使 $\lv\varphi(x,y)\rv\le{}C\lV{}x\rV\lV{}y\rV$ (**定义 2.2.3 (共轭双线性泛函)(iii)**). 若 $x_n\to0$, $y_n\to0$, 则

$$
\lv\varphi(x_n,y_n)\rv\le{}C\lV{}x_n\rV\lV{}y_n\rV\to0,
$$

即 $\varphi(x_n,y_n)\to0$.

$\bq$

充分性. 用反证法. 若 $\varphi$ 无界. 则

$$
\sup_{\lV{}x\rV=\lV{}y\rV=1}\lv\varphi(x,y)\rv=\infty,
$$

故存在 $\{x_n\},\{y_n\}\subset{}H$ 满足 $\lV{}x_n\rV=\lV{}y_n\rV=1$ 且 $\lv\varphi(x_n,y_n)\rv\ge{}n$. 令

$$
u_n=\fr{x_n}{\sqrt{n}},\quad{}v_n=\fr{y_n}{\sqrt{n}},
$$

则 $\lV{}u_n\rV=\lV{}v_n\rV=\fr{1}{\sqrt{n}}\to0$; 又 $\varphi$ 关于第一变元线性, 关于第二变元共轭线性, 而 $\fr1{\sqrt{n}}$ 是实数, 故

$$
\lv\varphi(u_n,v_n)\rv=\fr{1}{n}\lv\varphi(x_n,y_n)\rv\ge1,
$$

这与 $x_n\to0$, $y_n\to0$ 时 $\varphi(x_n,y_n)\to0$ 矛盾. 故 $\varphi$ 有界.

$\bq$

## 2.2-10 (实空间上仅控制对角项不足以得到有界性)

设 $\varphi(\cdot,\cdot)$ 是实 Hilbert 空间 $H$ 上的共轭双线性泛函. 如果

$$
\sup_{\lV{}x\rV=1}\lv\varphi(x,x)\rv<\infty,
$$

问 $\varphi$ 是否为有界的? 并说明理由.

### 解答 2.2-10

不一定有界. 不妨设 $H$ 无限维 (否则由**例 2.1.8 (有限维赋范空间上的线性算子连续)**, $H$ 上的线性泛函都连续, 从而一切双线性泛函都有界), 取 $H$ 的一组 Hamel 基, 并把基向量单位化, 记为 $\mathfrak{B}$; 从中取出一列互不相同的向量 $b_1,b_2,\cd$.

定义 $f(b_n)=n$, 再令 $\varphi(x,y)=f(x)-f(y)$, 则题设条件成立. 由 $f$ 线性, $\varphi$ 对第一个变元线性, 且对第二个变元也是线性的 (实空间中共轭线性即线性), 故 $\varphi(x,y)=f(x)-f(y)$ 是双线性泛函; 且

$$
\varphi(x,x)=f(x)-f(x)=0,\quad\forall{}x\in{}H,
$$

故 $\sup_{\lV{}x\rV=1}\lv\varphi(x,x)\rv=0<\infty$.

$\bq$

但 $\varphi$ 无界. 对每个 $n$, 由 $f$ 线性,

$$
\lv\varphi(b_n,-b_n)\rv=\lv{}f(b_n)-f(-b_n)\rv=\lv{}n-(-n)\rv=2n,
$$

而 $\lV{}b_n\rV=\lV-b_n\rV=1$, 故 $\lV\varphi\rV\ge2n$ 对一切 $n$ 成立, 即 $\varphi$ 无界.

所以题设条件不能保证 $\varphi$ 有界.

$\bq$

> 实际上, 依据**定理 2.2.6 (Hermite 泛函的有界性)**, 只有加上对称性 $\varphi(x,y)=\varphi(y,x)$ 后, 通过极化恒等式推出非对角线项可由对角线项控制, 此时才能推出有界性.

## 2.2-12 (拉克斯-米尔 Gram 定理)

设 $\varphi(x,y)$ 是 Hilbert 空间 $H$ 上的一个共轭双线性泛函, 且满足下面两个条件:

(1) 连续性: 存在 $M>0$, 使得 $\lv\varphi(x,y)\rv\le{}M\lV{}x\rV\lV{}y\rV$, $\forall{}x,y\in{}H$;

(2) 强制性: 存在 $c>0$, 使得 $\lv\varphi(x,x)\rv\ge{}c\lV{}x\rV^2$,

则对任意 $f\in{}H^*$, 存在唯一 $y_f\in{}H$, 使得 $\varphi(x,y_f)=f(x)$.

### 解答 2.2-12

先定义算子 $C:H\to{}H$. 固定 $y\in{}H$, 映射 $x\mapsto\varphi(x,y)$ 是 $H$ 上的线性泛函 (由**定义 2.2.3 (共轭双线性泛函)(i)**, $\varphi$ 对第一个变元线性), 且由条件 (1) 有 $\lv\varphi(x,y)\rv\le(M\lV{}y\rV)\lV{}x\rV$, 故它连续. 由**定理 2.2.2 (Riesz 表示定理)**, 存在唯一的 $v\in{}H$ 使

$$
\varphi(x,y)=\lang{}x,v\rang,\quad\forall{}x\in{}H.
$$

令 $Cy=v$; 由 $v$ 的唯一性, $C$ 是 $H$ 到自身的映射, 且 $\lV{}Cy\rV=\sup_{\lV{}x\rV=1}\lv\varphi(x,y)\rv$, 从而

$$
\lV{}Cy\rV\le{}M\lV{}y\rV.
$$

$\bq$

再证 $C$ 线性. $C$ 继承了 $\varphi$ 的线性且满足 $\lV{}C\rV\le{}M$.

$\bq$

接着证 $C$ 的下界估计. 对 $y\in{}H$, 条件 (2) 与 (1) 前的表示式给出

$$
c\lV{}y\rV^2\le\lv\varphi(y,y)\rv=\lv\lang{}y,Cy\rang\rv\le\lV{}y\rV\lV{}Cy\rV,
$$

故当 $y\neq0$ 时 $\lV{}Cy\rV\ge{}c\lV{}y\rV$ (对 $y=0$ 显然成立).

$\bq$

然后证 $C$ 的值域是闭的. 设 $Cy_n\to{}z$ ($n\to\infty$). 则

$$
\lV{}y_n-y_m\rV\le\fr1c\lV{}C(y_n-y_m)\rV=\fr1c\lV{}Cy_n-Cy_m\rV\to0\quad(n,m\to\infty),
$$

故 $\{y_n\}$ 是 Cauchy 列, $H$ 是 Hilbert 空间故极限存在. $C$ 连续故 $C(H)$ 的极限也存在, 即 $z\in{}C(H)$, $C(H)$ 是闭集.

$\bq$

再证 $C$ 的值域在 $H$ 中稠密. 设 $z\perp{}C(H)$, 即 $\lang{}z,Cy\rang=0$ 对一切 $y$ 成立, 则 $\varphi(z,y)=0$ 对一切 $y$ 成立. 取 $y=z$ 并用条件 (2):

$$
c\lV{}z\rV^2\le\lv\varphi(z,z)\rv=0,
$$

故 $z=0$. 于是 $(C(H))^\perp=\{0\}$, 由**推论 1.3.3 (正交补与稠密性)** 得 $C(H)$ 在 $H$ 中稠密.

$\bq$

最后证 $C$ 是满射. 由上面两段, $C(H)$ 既闭又稠密, 故 $C(H)=H$, 即对任意 $f\in{}H^*$, 存在唯一的 $y_f\in{}H$ 使 $Cy_f=v$; 于是对一切 $x\in{}H$,

$$
\varphi(x,y_f)=\lang{}x,Cy_f\rang=\lang{}x,v\rang=f(x).
$$

$\bq$
