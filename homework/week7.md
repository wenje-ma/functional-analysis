# week7

> **引理 1.2.3 (Cauchy-Schwarz 不等式)**
> 
> 对内积空间中任意 $x,y$, 成立 $\left|\lang{}x,y\rang\right|^2\le\lang{}x,x\rang\lang{}y,y\rang$.

> **定理 1.3.2 (标准正交基的等价条件)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系, 下列命题等价:
>
> (i) 对任意 $x\in{}H$, $x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda$;
>
> (ii) $\overline{\operatorname{span}\{e_\lambda:\lambda\in\Lambda\}}=H$;
>
> (iii) $\mathfrak{F}$ 是完全的, 即若 $x\in{}H$ 满足 $x\perp{}e_\lambda$ ($\forall\lambda\in\Lambda$), 则 $x=0$;
>
> (iv) $\mathfrak{F}$ 是完备的, 即对任意 $x\in{}H$, Parseval 等式 $\left\|x\right\|^2=\sum_{\lambda\in\Lambda}\left|\lang{}x,e_\lambda\rang\right|^2$ 成立.
> 
> 满足上述条件之一的标准正交系称为 $H$ 中的标准正交基.

> **推论 1.3.3 (正交补与稠密性)**
> 
> 设 $H$ 是 Hilbert 空间, $M$ 是 $H$ 的线性子空间, 那么 $\overline{M}=(M^\perp)^\perp$. 特别地, $M^\perp=\{0\}$ 的充要条件是 $M$ 在 $H$ 中稠密.

> **例 1.3.9 (Hermite 多项式构成完备正交系)**
> 
> 令 $H_n(t)=(-1)^n\mathrm{e}^{t^2}\frac{\mathrm{d}^n}{\mathrm{d}t^n}\mathrm{e}^{-t^2}$ 为 Hermite 多项式, 则 $\psi_n(t)=(2^nn!\sqrt\pi)^{-1/2}\mathrm{e}^{-t^2/2}H_n(t)$ 组成 $L^2(\mathbb{R},\mathrm{e}^{-x^2}\mathrm{d}m(x))$ 中的完备标准正交系.

> **注 1.4.1 ($L^{p}$ 中的稠密子集)**
> 
> (i) $L^p(\mathbb{R}^n)$ ($1\le{}p<\infty$) 中的简单函数全体, 阶梯函数全体以及 $C_c^\infty(\mathbb{R}^n)$ 均是稠密子集;
> 
> (ii) 在 $L^\infty[a,b]$ 中只有简单函数全体稠密.

> **定义 1.4.5 (稠密性)**
> 
> 在度量空间 $(X,d)$ 中, 对于 $X$ 中一个子集 $A$, 称 $A$ 在 $X$ 中稠密是指 $X\subset\overline{A}$ (即 $\overline{A}=X$).

> **定义 1.4.7 (完备性)**
> 
> (i) 若 $\{x_n\}$ 满足: 对任意 $\varepsilon>0$, 存在 $N$, 使 $n,m\ge{}N$ 时 $d(x_n,x_m)<\varepsilon$, 则称 $\{x_n\}$ 是基本点列 (Cauchy 点列);
> 
> (ii) 若每个基本点列都收敛, 则称 $X$ 完备;
> 
> (iii) 完备赋范线性空间称为 Banach 空间;
> 
> (iv) 完备内积空间称为 Hilbert 空间.

> **例 1.4.13 ($L^{p}(E)$ 是 Banach 空间)**
> 
> 设 $E$ 是 $\mathbb{R}^n$ 的 Lebesgue 可测集, 则 $L^p(E)$ ($1\le{}p<\infty$) 是 Banach 空间; 特别地, $L^2(E)$ 是 Hilbert 空间.

> **定理 2.1.1 (线性算子有界与连续的等价条件)**
> 
> 设 $(X,\left\|\cdot\right\|),(Y,\left\|\cdot\right\|)$ 是赋范线性空间, $T:X\to{}Y$ 是线性映射, 则下列命题等价:
> 
> (i) $T$ 是连续映射;
> 
> (ii) $T$ 在点 $0$ 连续;
> 
> (iii) 存在 $M>0$, 使得 $\left\|Tx\right\|\le{}M\left\|x\right\|$.
> 
> 如果算子 $T$ 满足定理中任一条件, 就称 $T$ 是有界算子; 否则就称 $T$ 为无界算子.

> **例 2.1.1 (矩阵表示的线性算子)**
> 
> 设 $\mathbb{K}^n$ 是 $n$ 维 (实或复系数) 向量空间, 在 $\mathbb{K}^n$ 中取一组基 $\{e_1,e_2,\cdots,e_n\}$. 相应于任意一个 $n$ 阶方阵 $(t_{ji})$, 作 $\mathbb{K}^n\to\mathbb{K}^n$ 的算子 $T$ 如下: 当 $x=\sum_{i=1}^{n}x_ie_i$ 时, $y=Tx=\sum_{j=1}^{n}y_je_j$, 其中 $y_j=\sum_{i=1}^{n}t_{ji}x_i$ ($j=1,2,\cdots,n$). 这样定义的 $T$ 是一个线性算子, 这个算子在线性代数中称为线性变换. 算子 $T$ 显然由矩阵 $(t_{ji})$ 唯一确定, 有时就直接记为 $T=(t_{ji})$.

> **定义 2.1.2 (算子范数)**
> 
> 设 $T$ 为赋范线性空间 $X$ 到赋范线性空间 $Y$ 的有界算子, 称 $\left\|T\right\|=\sup_{x\neq0}\frac{\left\|Tx\right\|}{\left\|x\right\|}$ 为算子 $T$ 的范数. 对有界线性算子 $T$, 成立 $\left\|Tx\right\|\le\left\|T\right\|\left\|x\right\|,\quad\forall{}x\in{}X$.

> **例 2.1.6 (Fourier 变换)**
> 
> 对 $f\in{}L^1(\mathbb{R})$, 定义它的 Fourier 变换 $\mathcal{F}(f)$ (或记作 $\widehat{f}$) 为 $\mathcal{F}(f)(t)=\int_{\mathbb{R}}f(x)\mathrm{e}^{-2\pi\mathrm{i}tx}\,\mathrm{d}x,\quad{}f\in{}L^1(\mathbb{R})$. 则 $\widehat{f}$ 是 $\mathbb{R}$ 上的连续函数, 且当 $\left|t\right|\to\infty$ 时 $\widehat{f}(t)\to0$; 因此 $\mathcal{F}:f\mapsto\widehat{f}$ 是 $L^1(\mathbb{R})$ 到 $c_0(\mathbb{R})$ 的线性算子.

> **例 2.1.8 (有限维赋范空间上的线性算子连续)**
> 
> 有限维赋范空间中的线性算子是连续算子.

> **例 2.1.9 (微分算子的无界性)**
> 
> 设 $X=C^{(1)}[a,b]$, 视 $X$ 为 $C[a,b]$ 的子空间 (就是说, $X$ 中的范数取为 $C[a,b]$ 中的范数) 时, $X$ 也成为一个赋范线性空间. 定义算子 $D:X\to{}C[a,b]$ 如下: $(Dx)(t)=\frac{\mathrm{d}}{\mathrm{d}t}x(t),\quad\forall{}x\in{}X$. 那么 $D$ 显然是线性算子. $D$ 是无界的: 取 $x_n(t)=\mathrm{e}^{-n(t-a)}$, 则 $\left\|x_n\right\|=1$, 但 $(Dx_n)(t)=-n\mathrm{e}^{-n(t-a)}$, 故 $\left\|Dx_n\right\|=n\to\infty$.

> **例 2.2.1 (线性泛函的核 (iv))**
> 
> 设 $1\le{}q\le\infty$, $\frac1q+\frac1p=1$. 对于 $\varphi\in{}L^q[a,b]$, 令 $F_\varphi(\psi)=\int_{[a,b]}\psi(t)\overline{\varphi(t)}\,\mathrm{d}t$, 由 Hölder 不等式, $F_\varphi$ 为 $L^p[0,1]$ 上的有界线性泛函, 且 $\left\|F_\varphi\right\|=\left\|\varphi\right\|_q$. 它的核 $\ker{}F_\varphi=\{\psi\in{}L^p[0,1]:\,\int_0^1\psi(t)\overline{\varphi(t)}\,\mathrm{d}t=0\}$.

> **定义 2.2.2 (保范算子与同构)**
> 
> 设 $X,Y$ 是两个赋范线性空间, $U$ 是 $X$ 到 $Y$ 的映射.
>
> (i) 如果对一切 $x\in{}X$, 有 $\left\|Ux\right\|=\left\|x\right\|$, 那么称 $U$ 是 $X$ 到 $Y$ 的保范算子;
>
> (ii) 如果 $U$ 不但是保范的, 又是线性的, 而且还实现 $X$ 到 $Y$ 上的一一对应, 那么我们就称 $U$ 是 $X$ 到 $Y$ 上的 (保范) 同构映射;
>
> (iii) 若空间 $X,Y$ 之间存在一个从 $X$ 到 $Y$ 上的 (保范) 同构映射, 就称 $X$ 和 $Y$ 同构, 记为 $X\cong{}Y$.

> **定理 2.2.2 (Riesz 表示定理)**
> 
> 设 $H$ 是 Hilbert 空间, $F$ 是 $H$ 上的连续线性泛函, 那么存在唯一的向量 $y\in{}H$, 使得 $F(x)=\lang{}x,y\rang,\quad\forall{}x\in{}H$, 并且 $\left\|F\right\|=\left\|y\right\|$.

> **例 2.2.2 (算子导出的共轭双线性泛函)**
> 
> 设 $T$ 是 $H$ 上的线性算子, 则 $T$ 导出的泛函 $\varphi(x,y)=(Tx,y)$ 是共轭双线性泛函. 如果 $T$ 还是有界的, 那么 $\varphi$ 也是有界的共轭双线性泛函且 $\left\|\varphi\right\|=\left\|T\right\|$.

> **定义 2.2.3 (共轭双线性泛函)**
> 
> 设 $H$ 是内积空间, $\varphi(x,y)$ 是 $H$ 上的二元泛函.
>
> (i) 如果对于任何 $x,y,z\in{}H$ 及 $\alpha,\beta\in\mathbb{C}$, 都成立 $\varphi(\alpha{}x+\beta{}y,z)=\alpha\varphi(x,z)+\beta\varphi(y,z)$, $\varphi(z,\alpha{}x+\beta{}y)=\overline\alpha\varphi(z,x)+\overline\beta\varphi(z,y)$, 那么称 $\varphi(\cdot,\cdot)$ 是 $H$ 上的共轭双线性泛函.
>
> (ii) 如果对于任何 $x,y\in{}H$ 成立 $\varphi(x,y)=\overline{\varphi(y,x)}$, 那么称 $\varphi(x,y)$ 是 $H$ 上的 Hermite 泛函.
>
> (iii) 对共轭双线性泛函 $\varphi$, 如果有正常数 $c$ 使得 $\left|\varphi(x,y)\right|\le{}c\left\|x\right\|\left\|y\right\|$, $\forall{}x,y\in{}H$, 那么称 $\varphi$ 是 $H$ 上有界的共轭双线性泛函, $\left\|\varphi\right\|=\sup_{\left\|x\right\|=\left\|y\right\|=1}\left|\varphi(x,y)\right|$ 称为泛函 $\varphi$ 的范数.

> **定理 2.2.6 (Hermite 泛函的有界性)**
> 
> 设 $\varphi(\cdot,\cdot)$ 是复 Hilbert 空间 $H$ 上的共轭双线性 Hermite 泛函, 且存在常数 $c$ 使得 $\left|\varphi(x,x)\right|\le{}c\left\|x\right\|^2,\quad\forall{}x\in{}H$, 那么 $\varphi$ 是有界的, 且 $\left\|\varphi\right\|\le{}c$.

## 2.1-1 (零空间闭并不蕴含算子有界)

设 $T$ 是赋范线性空间 $X$ 到赋范线性空间 $Y$ 的线性算子. 如果零空间 $\ker(T)=\{x:Tx=0\}$ 是闭集, 问 $T$ 是否有界?

### 解答 2.1-1

不一定. 反例取自**例 2.1.9 (微分算子的无界性)**: 取 $X=C^{(1)}[a,b]$ 按 $C[a,b]$ 的范数 $\left\|x\right\|=\max_{t\in[a,b]}\left|x(t)\right|$, $Y=C[a,b]$, $T=D$, 其中 $$(Dx)(t)=\frac{\mathrm{d}}{\mathrm{d}t}x(t),\quad{}x\in{}X.$$ 先证 $\ker{}D$ 是 $X$ 的闭集. 由 $Dx=0$ 当且仅当 $x'$ 在 $[a,b]$ 上恒为 $0$, 而闭区间上导数恒为 $0$ 的函数是常值函数, 故 $$\ker{}D=\{x\in{}X:\,\exists\,c\in\mathbb{R},x(t)=c,\forall\,t\in[a,b]\}.$$ 设 $\{x_n\}\subset\ker{}D$ 且 $x_n\to{}x$ 于 $X$, 则 $x_n\equiv{}c=x$, $\forall\,n\in\mathbb{N}$. 故 $x\in\ker{}D$, 即 $\ker{}D$ 闭.

$\blacksquare$

再证 $D$ 无界. 取 $x_n(t)=\mathrm{e}^{-n(t-a)}$, 则 $\left\|x_n\right\|=\max_t\mathrm{e}^{-n(t-a)}=1$, 而 $(Dx_n)(t)=-n\mathrm{e}^{-n(t-a)}$, 故 $\left\|Dx_n\right\|=n$ 无界.

$\blacksquare$

## 2.1-2 (稠密子空间上算子范数的双变量表示)

设 $E$ 是 Hilbert 空间 $H$ 的一个稠密的线性子空间, $T\in\mathfrak{B}(H)$. 证明:

$$
\left\|T\right\|=\sup\{\left|\lang{}Tx,y\rang\right|:\,x,y\in{}E,\left\|x\right\|=\left\|y\right\|=1\}.
$$

### 解答 2.1-2

记右端为 $S$.

先证 $S\le\left\|T\right\|$. 任取 $x,y\in{}E$ 且 $\left\|x\right\|=\left\|y\right\|=1$. 由**引理 1.2.3 (Cauchy-Schwarz 不等式)** 与**定义 2.1.2 (算子范数)**,

$$
\left|\lang{}Tx,y\rang\right|\le\left\|Tx\right\|\left\|y\right\|=\left\|Tx\right\|\le\left\|T\right\|\left\|x\right\|\le\left\|T\right\|.
$$

对这样的 $x,y$ 取上确界即得 $S\le\left\|T\right\|$.

$\blacksquare$

再证 $S\ge\left\|T\right\|$. 任给 $\varepsilon>0$. 由**例 2.2.2 (算子导出的共轭双线性泛函)**, $\left\|T\right\|=\sup_{\left\|x\right\|=\left\|y\right\|=1}\left|\lang{}Tx,y\rang\right|$, 故存在 $x_0,y_0\in{}H$ 满足 $\left\|x_0\right\|=\left\|y_0\right\|=1$ 且

$$
\left|\lang{}Tx_0,y_0\rang\right|>\left\|T\right\|-\varepsilon.\tag{2.1-2-1}
$$

由 $E$ 在 $H$ 中稠密, 依据**定义 1.4.5 (稠密性)**, 存在 $\{x_n\},\{y_n\}\subset{}E$ 使 $\left\|x_n-x_0\right\|\to0$, $\left\|y_n-y_0\right\|\to0$. 令 $\widetilde{x}_n=x_n/\left\|x_n\right\|$, $\widetilde{y}_n=y_n/\left\|y_n\right\|$; 则 $\widetilde{x}_n,\widetilde{y}_n\in{}E$, $\left\|\widetilde{x}_n\right\|=\left\|\widetilde{y}_n\right\|=1$, 得 $\lang{}T\widetilde{x}_n,\widetilde{y}_n\rang\to\lang{}Tx_0,y_0\rang$. 结合 (2.1-2-1), 当 $n$ 充分大时 $\left|\lang{}T\widetilde{x}_n,\widetilde{y}_n\rang\right|>\left\|T\right\|-\varepsilon$. 因 $\widetilde{x}_n,\widetilde{y}_n$ 是 $E$ 中的单位向量, 故左侧取上确界有 $S\ge\left\|T\right\|-\varepsilon$; 令 $\varepsilon\to0$ 得 $S\ge\left\|T\right\|$.

$\blacksquare$

## 2.1-3 (矩阵算子在两种范数下的范数)

在**例 2.1.1 (矩阵表示的线性算子)** 中, 如果规定向量 $x=\sum_{i=1}^{n}x_ie_i$ 的范数为 $\left\|x\right\|=\max_{1\le{}i\le{}n}\left|x_i\right|$, 求出其中算子 $T$ 的范数; 如果规定向量 $x$ 的范数为 $\left\|x\right\|=(\sum_{i=1}^{n}\left|x_i\right|^2)^{\frac12}$, 证明其中算子的范数满足

$$
\max_{1\le{}j\le{}n}(\sum_{i=1}^{n}\left|t_{ji}\right|^2)^{\frac12}\le\left\|T\right\|\le(\sum_{j=1}^{n}\sum_{i=1}^{n}\left|t_{ji}\right|^2)^{\frac12}.
$$

### 解答 2.1-3

由**例 2.1.1 (矩阵表示的线性算子)**, $Tx=y$, 其中 $(Tx)_j=y_j=\sum_{i=1}^{n}t_{ji}x_i$ ($j=1,\cdots,n$).

(1) 范数为 $\left\|x\right\|=\max_i\left|x_i\right|$ 时.

上界: 对任意 $x$ 与任意 $j$,

$$
\left|(Tx)_j\right|=\left|\sum_{i=1}^{n}t_{ji}x_i\right|\le\sum_{i=1}^{n}\left|t_{ji}\right|\left|x_i\right|\le(\max_{1\le{}i\le{}n}\left|x_i\right|)\sum_{i=1}^{n}\left|t_{ji}\right|\le\left\|x\right\|\max_{1\le{}j\le{}n}\sum_{i=1}^{n}\left|t_{ji}\right|,
$$

对 $j$ 取最大值得 $\left\|Tx\right\|\le\left\|x\right\|\max_j\sum_i\left|t_{ji}\right|$, 故由**定义 2.1.2 (算子范数)** 有 $\left\|T\right\|\le\max_j\sum_i\left|t_{ji}\right|$.

$\blacksquare$

下界: 取指标 $j_0$ 使 $\sum_{i=1}^{n}\left|t_{j_0i}\right|=\max_j\sum_i\left|t_{ji}\right|$, 并令

$$
x_i=\begin{cases}\overline{t_{j_0i}}/\left|t_{j_0i}\right|,&t_{j_0i}\neq0,\\1,&t_{j_0i}=0.\end{cases}
$$

则 $\left|x_i\right|=1$ ($\forall{}i$), 故 $\left\|x\right\|=1$, 且 $t_{j_0i}x_i=\left|t_{j_0i}\right|$, 于是 $(Tx)_{j_0}=\sum_{i=1}^{n}\left|t_{j_0i}\right|$. 因而

$$
\left\|T\right\|\ge\frac{\left\|Tx\right\|}{\left\|x\right\|}\ge\left|(Tx)_{j_0}\right|=\sum_{i=1}^{n}\left|t_{j_0i}\right|=\max_{1\le{}j\le{}n}\sum_{i=1}^{n}\left|t_{ji}\right|.
$$

$\blacksquare$

> 依据范数的定义, 先看 $\left\|Tx\right\|$ 最大能放大多少, 分离出 $\left\|x\right\|$ 后得到 $\left\|T\right\|$ 的上界; 再亲自构造一套 $T$ 与 $x$ 证明此上界真的能达到.

(2) 范数为 $\left\|x\right\|=(\sum_i\left|x_i\right|^2)^{\frac12}$ 时.

上界: 对每个 $j$, 把 $(t_{ji})_{i=1}^n$ 与 $(x_i)_{i=1}^n$ 都看作 $\mathbb{C}^n$ 中的向量, 由**引理 1.2.3 (Cauchy-Schwarz 不等式)**,

$$
\left|(Tx)_j\right|^2=\left|\sum_{i=1}^{n}t_{ji}x_i\right|^2\le(\sum_{i=1}^{n}\left|t_{ji}\right|^2)(\sum_{i=1}^{n}\left|x_i\right|^2).
$$

对 $j$ 求和得

$$
\left\|Tx\right\|^2=\sum_{j=1}^{n}\left|(Tx)_j\right|^2\le(\sum_{j=1}^{n}\sum_{i=1}^{n}\left|t_{ji}\right|^2)\left\|x\right\|^2,
$$

故 $\left\|T\right\|\le(\sum_{j}\sum_{i}\left|t_{ji}\right|^2)^{\frac12}$.

$\blacksquare$

下界: 取指标 $j_0$ 使 $\sum_{i=1}^{n}\left|t_{j_0i}\right|^2=\max_{1\le{}j\le{}n}\sum_{i=1}^{n}\left|t_{ji}\right|^2$, 并令 $x_i=\overline{t_{j_0i}}$. 则

$$
\left\|x\right\|=(\sum_{i=1}^{n}\left|t_{j_0i}\right|^2)^{\frac12},\quad(Tx)_{j_0}=\sum_{i=1}^{n}t_{j_0i}\overline{t_{j_0i}}=\sum_{i=1}^{n}\left|t_{j_0i}\right|^2,
$$

于是

$$
\left\|T\right\|\ge\frac{\left\|Tx\right\|}{\left\|x\right\|}\ge\frac{\left|(Tx)_{j_0}\right|}{\left\|x\right\|}=\frac{\sum_{i=1}^{n}\left|t_{j_0i}\right|^2}{\left\|x\right\|}=(\sum_{i=1}^{n}\left|t_{j_0i}\right|^2)^{\frac12}.
$$

$\blacksquare$

## 2.1-4 ($l^{p}$ 上由矩阵给定的算子)

作赋范线性空间 $l^p$ ($1<{}p<\infty$) 中算子 $T$ 如下: 当 $x=\{x_\nu\}\in{}l^p$ 时, $Tx=\{y_\mu\}$, 其中

$$
y_\mu=\sum_{\nu=1}^{\infty}t_{\mu\nu}x_\nu,\quad\mu=1,2,\cdots,
$$

且

$$
\sum_{\mu=1}^{\infty}(\sum_{\nu=1}^{\infty}\left|t_{\mu\nu}\right|^q)^{\frac{p}q}<\infty,\quad\frac1p+\frac1q=1.
$$

证明 $T$ 是 $l^p$ 上有界线性算子. 又问 $l^p$ 上有界线性算子是否都是这种形式?

### 解答 2.1-4

记

$$
C=\sum_{\mu=1}^{\infty}(\sum_{\nu=1}^{\infty}\left|t_{\mu\nu}\right|^q)^{\frac{p}q}<\infty.
$$

$T$ 的线性性由矩阵乘法的线性性直接得到. 再证 $T$ 有界. 记 $c_\mu=(\sum_{\nu}\left|t_{\mu\nu}\right|^q)^{\frac1q}$, 由上面的 Hölder 不等式

$$
\left|y_\mu\right|=\left|\sum_{nu}t_{\mu\nu}x_\nu\right|\le(\sum_\nu\left|t_{\nu\mu}\right|^q)^{1/q}(\sum_\nu\left|x_\nu\right|^p)^{1/p}=c_\mu\left\|x\right\|_p.
$$

于是

$$
\left\|Tx\right\|_p^p=\sum_{\mu=1}^{\infty}\left|y_\mu\right|^p\le\sum_{\mu=1}^{\infty}c_\mu^p\left\|x\right\|_p^p=C\left\|x\right\|_p^p,
$$

即 $\left\|Tx\right\|_p\le{}C^{\frac1p}\left\|x\right\|_p$; 由**定义 2.1.2 (算子范数)** 得 $\left\|T\right\|\le{}C^{\frac1p}<\infty$.

$\blacksquare$

每个 $l^p$ 上的有界线性算子都有矩阵形式. 设 $T\in\mathfrak{B}(l^p)$, 记 $e_\nu$ 为第 $\nu$ 个标准单位向量, $t_{\mu\nu}=(Te_\nu)_\mu$. 因 $\sum_{\nu>N}\left|x_\nu\right|^p\to0$, 有 $x^{(N)}=\sum_{\nu\le{}N}x_\nu{}e_\nu\to{}x$ ($N\to\infty$); 由**定理 2.1.1 (线性算子有界与连续的等价条件)** $T$ 连续, 故

$$
Tx=\lim_{N\to\infty}Tx^{(N)}=\lim_{N\to\infty}\sum_{\nu=1}^{N}x_\nu{}Te_\nu.
$$

于是

$$
y_\mu=(Tx)_\mu=\lim_{N\to\infty}\sum_{\nu=1}^{N}x_\nu(Te_\nu)_\mu=\sum_{\nu=1}^{\infty}t_{\mu\nu}x_\nu,
$$

$\blacksquare$

求和条件不一定都满足. 取恒等算子 $T=I$, 其矩阵为 $t_{\mu\nu}=\delta_{\mu\nu}$, 此时 $\sum_{\nu}\left|t_{\mu\nu}\right|^q=1$, 从而 $\sum_{\mu}(\sum_{\nu}\left|t_{\mu\nu}\right|^q)^{\frac{p}q}=\sum_{\mu}1=\infty$.

$\blacksquare$

## 2.1-5 (积分算子的范数)

$T$ 是 $C[a,b]$ 到自身的积分算子:

$$
(T\varphi)(s)=\int_a^bK(s,t)\varphi(t)\mathrm{d}t,\quad\varphi\in{}C[a,b],
$$

其中 $K(s,t)$ 是 $[a,b]\times[a,b]$ 上二元连续函数. 证明

$$
\left\|T\right\|=\max_{a\le{}s\le{}b}\int_a^b\left|K(s,t)\right|\mathrm{d}t.
$$

### 解答 2.1-5

记 $M=\max_{a\le{}s\le{}b}\int_a^b\left|K(s,t)\right|\mathrm{d}t$. 上界. 对任意 $\varphi\in{}C[a,b]$ 与 $s\in[a,b]$,

$$
\left|(T\varphi)(s)\right|\le\int_a^b\left|K(s,t)\right|\left|\varphi(t)\right|\mathrm{d}t\le\left\|\varphi\right\|\int_a^b\left|K(s,t)\right|\mathrm{d}t\le{}M\left\|\varphi\right\|,
$$

对 $s$ 取最大值得 $\left\|T\varphi\right\|\le{}M\left\|\varphi\right\|$, 故 $\left\|T\right\|\le{}M$.

$\blacksquare$

下界. 取 $s_0\in[a,b]$ 使 $\int_a^b\left|K(s_0,t)\right|\mathrm{d}t=M$. 由**注 1.4.1 ($L^{p}$ 中的稠密子集)(i)** (取 $n=1$, $p=1$), 存在 $g_n\in{}C_c^\infty(\mathbb{R})$ 使

$$
g_n\to\chi_{[a,b]}(t)\operatorname{sign}(K(s_0,t))\quad\text{于~}L^1(\mathbb{R}).
$$

令 $\varphi_n=g_n|_{[a,b]}$, 则 $\varphi_n\in{}C[a,b]$ 且 $\left\|\varphi_n\right\|\le1$.

由于被积函数被可积函数 $\left|K(s_0,t)\right|$ 控制, 由控制收敛定理,

$$
(T\varphi_n)(s_0)=\int_a^bK(s_0,t)\varphi_n(t)\mathrm{d}t\to\int_a^b\left|K(s_0,t)\right|\mathrm{d}t=M,\quad{}n\to\infty.
$$

由**定义 2.1.2 (算子范数)**

$$
\left\|T\right\|\ge\frac{\left\|T\varphi_n\right\|}{\left\|\varphi_n\right\|}\ge\left|(T\varphi_n)(s_0)\right|,
$$

令 $n\to\infty$ 得 $\left\|T\right\|\ge{}M$.

$\blacksquare$

## 2.1-6 (微分算子的范数)

证明 $\frac{\mathrm{d}}{\mathrm{d}x}$ 是 $C^{(k)}[a,b]$ ($k\ge1$) 到 $C[a,b]$ 的连续线性算子, 并求出它的范数. 其中 $C^{(k)}[a,b]$ 是区间 $[a,b]$ 中具有连续的 $k$ 阶导函数的函数全体, 以

$$
\left\|x\right\|=\max_{0\le{}j\le{}k}\max_{t\in[a,b]}\left|x^{(j)}(t)\right|
$$

为范数.

### 解答 2.1-6

线性. 记 $T=\frac{\mathrm{d}}{\mathrm{d}x}$, 即 $(Tx)(t)=x'(t)$. 因求导是线性运算, 故 $T$ 是从 $C^{(k)}[a,b]$ 到 $C[a,b]$ 的线性算子.

连续性与 $\left\|T\right\|\le1$. 对任意 $x\in{}C^{(k)}[a,b]$,

$$
\left\|Tx\right\|=\max_{t\in[a,b]}\left|x'(t)\right|\le\max_{0\le{}j\le{}k}\max_{t\in[a,b]}\left|x^{(j)}(t)\right|=\left\|x\right\|,
$$

故由**定理 2.1.1 (线性算子有界与连续的等价条件)** ($(\mathrm{iii})\Rightarrow(\mathrm{i})$), $T$ 连续, 且由**定义 2.1.2 (算子范数)** 有 $\left\|T\right\|\le1$.

$\left\|T\right\|=1$. 取 $x(t)=\sin(t-a)$, 则 $\left\|x\right\|=1$. 且

$$
\left\|Tx\right\|=\max_{t\in[a,b]}\left|\cos(t-a)\right|=1,
$$

故 $\left\|T\right\|\ge1$. 结合得 $\left\|T\right\|=1$.

$\blacksquare$

## 2.1-7 (一致有界算子列在稠密子空间上收敛则可延拓)

令 $X$ 是赋范线性空间, $L$ 是 $X$ 的稠密线性子空间, $Y$ 是 Banach 空间. 设 $\{T_n\}$ 是 $\mathfrak{B}(X,Y)$ 中的一致有界算子列: 即存在 $M>0$ 使得 $\left\|T_n\right\|\le{}M$. 且对每个 $x\in{}L$, $T_nx$ 都在 $Y$ 中收敛. 那么, 存在 $T\in\mathfrak{B}(X,Y)$, 使得对 $x\in{}X$, 都有 $\lim_{n\to\infty}\left\|T_nx-Tx\right\|=0$.

### 解答 2.1-7

由 $L$ 在 $X$ 中稠密 (**定义 1.4.5 (稠密性)**), $\{T_nx\}$ 对每个 $x\in{}X$ 都是 $Y$ 中的基本点列. 由 $Y$ 是 Banach 空间 (**定义 1.4.7 (完备性)**), $\{T_nx\}$ 收敛; 定义

$$
Tx=\lim_{n\to\infty}T_nx,\quad{}x\in{}X.
$$

$T$ 线性且 $T\in\mathfrak{B}(X,Y)$. 线性由极限的线性性成立; 在 $\left\|T_nx\right\|\le{}M\left\|x\right\|$ 中令 $n\to\infty$ 得 $\left\|Tx\right\|\le{}M\left\|x\right\|$. 故 $T$ 有界, 且 $\left\|T\right\|\le{}M$.

$\blacksquare$

$T_nx\to{}Tx$ 对一切 $x\in{}X$ 成立. 对 $x\in{}X$ 与 $z\in{}L$,

$$
\left\|T_nx-Tx\right\|\le\left\|T_n(x-z)\right\|+\left\|T_nz-Tz\right\|+\left\|T(z-x)\right\|\le2M\left\|x-z\right\|+\left\|T_nz-Tz\right\|.\tag{2.1-7-2}
$$

任给 $\varepsilon>0$. 由 $L$ 在 $X$ 中稠密 (**定义 1.4.5 (稠密性)**), 故 $2M\left\|x-z\right\|<\frac{\varepsilon}{2}$. 对 $z\in{}L$, 由 (1) 知 $\left\|T_nz-Tz\right\|<\frac{\varepsilon}{2}$. 代入 (2.1-7-2) 得 $\left\|T_nx-Tx\right\|<\varepsilon$. 故 $\lim_{n\to\infty}\left\|T_nx-Tx\right\|=0$.

$\blacksquare$

## 2.1-8 (阶梯函数的 Fourier 变换与 $L^{2}$ 上的等距延拓)

令 $A$ 为 $L^2(\mathbb{R})$ 中阶梯函数全体. 对 $f\in{}L^1(\mathbb{R})$, 定义它的 Fourier 变换 $T(f)$ (或记作 $\widehat{f}$) 为 $T(f)(t)=\int_{\mathbb{R}}f(x)\mathrm{e}^{-2\pi\mathrm{i}tx}\,\mathrm{d}x,\quad{}f\in{}L^1(\mathbb{R})$. 则 $\widehat{f}$ 是 $\mathbb{R}$ 上的连续函数, 且当 $\left|t\right|\to\infty$ 时 $\widehat{f}(t)\to0$; 因此 $T:f\mapsto\widehat{f}$ 是 $L^1(\mathbb{R})$ 到 $c_0(\mathbb{R})$ 的线性算子.

(i) 证明: 存在有界线性算子 $T:L^2(\mathbb{R})\to{}L^2(\mathbb{R})$, 使得 $T$ 是等距的: 即 $\left\|Tf\right\|=\left\|f\right\|$, 且对于 $f\in{}A$ 有 $T(f)=\widehat{f}$.

(ii) 对 $L^2(\mathbb{R})$ 中函数 $f$, 如何合理定义 $\widehat{f}$?

### 解答 2.1-8

(i) $f\mapsto\widehat{f}$ 在 $A$ 上线性且保范. 线性由积分对 $f$ 的线性性得到. 因 $A$ 中每个函数是有限个区间指示函数的线性组合, 因此保范性只需对 $f=\chi_{[\alpha,\beta]}$ 验证. 对 $t\neq0$,

$$
\widehat{f}(t)=\int_\alpha^\beta\mathrm{e}^{-2\pi\mathrm{i}tx}\,\mathrm{d}x=\mathrm{e}^{-\pi\mathrm{i}t(\alpha+\beta)}\frac{\sin(\pi{}t(\beta-\alpha))}{\pi{}t},
$$

故

$$
\left|\widehat{f}(t)\right|^2=\frac{\sin^2(\pi{}tL)}{\pi^2t^2},\quad{}L=\beta-\alpha>0.
$$

令 $u=\pi{}tL$, 则 $\mathrm{d}t=\mathrm{d}u/(\pi{}L)$, $\pi^2t^2=u^2/L^2$, 于是

$$
\int_{\mathbb{R}}\left|\widehat{f}(t)\right|^2\mathrm{d}t=\int_{\mathbb{R}}\frac{L\sin^2u}{\pi{}u^2}\,\mathrm{d}u=\frac{L}{\pi}\cdot\pi=L=\left\|f\right\|_2^2.
$$

其中用了 $\int_{\mathbb{R}}\frac{\sin^2u}{u^2}\,\mathrm{d}u=\pi$ 与 $\left\|f\right\|_2^2=m([\alpha,\beta])=L$.

$\blacksquare$

把 $f\mapsto\widehat{f}$ 延拓到 $L^2(\mathbb{R})$. 由**注 1.4.1 ($L^{p}$ 中的稠密子集)(i)** (取 $n=1$, $p=2$), 阶梯函数全体在 $L^2(\mathbb{R})$ 中稠密. 任取 $f\in{}L^2(\mathbb{R})$, 由**例 1.4.13 ($L^{p}(E)$ 是 Banach 空间)**, $L^2(\mathbb{R})$ 完备, 故它收敛. 定义

$$
Tf=\lim_{n\to\infty}\widehat{f}_n\quad\text{于~}L^2(\mathbb{R}).
$$

由极限的线性性可知 $T$ 线性; 又

$$
\left\|Tf\right\|_2=\lim_n\left\|\widehat{f}_n\right\|_2=\lim_n\left\|f_n\right\|_2=\left\|f\right\|_2,
$$

故 $T$ 是等距的

$\blacksquare$

(ii) 对 $f\in{}L^2(\mathbb{R})$, 定义 $\widehat{f}:=Tf$, 即取 $\{f_n\}\subset{}A$ 使 $\left\|f_n-f\right\|_2\to0$ 后令 $\widehat{f}$ 为 $\widehat{f}_n$ 在 $L^2(\mathbb{R})$ 中的极限.

$\blacksquare$

## 2.2-1 ($L^{q}$ 诱导的有界线性泛函的范数)

设 $1\le{}q\le\infty$, $\frac1q+\frac1p=1$. 对于 $\varphi\in{}L^q[a,b]$, 令 $F_\varphi(\psi)=\int_{[a,b]}\psi(t)\overline{\varphi(t)}\,\mathrm{d}t$, 由 Hölder 不等式, $F_\varphi$ 为 $L^p[0,1]$ 上的有界线性泛函. 证明 $\left\|F_\varphi\right\|=\left\|\varphi\right\|_q$.

### 解答 2.2-1

记 $F=F_\varphi$, 即 $F(\psi)=\int_a^b\psi(t)\overline{\varphi(t)}\,\mathrm{d}t$.

情形 $1<{}q<\infty$ (此时 $p=\frac{q}{q-1}$): 上界: 对任意 $\psi\in{}L^p[a,b]$, 由 Hölder 不等式,

$$
\left|F(\psi)\right|\le\int_a^b\left|\psi(t)\right|\left|\varphi(t)\right|\mathrm{d}t\le\left\|\psi\right\|_p\left\|\varphi\right\|_q,
$$

故 $\left\|F\right\|\le\left\|\varphi\right\|_q$.

$\blacksquare$

下界: 若 $\left\|\varphi\right\|_q=0$, 则 $\varphi=0$ a.e., $F=0$, 等式平凡; 以下设 $\left\|\varphi\right\|_q>0$. 令

$$
\psi(t)=\left|\varphi(t)\right|^{q-2}\varphi(t)\quad(\text{在~}\varphi(t)=0\text{~处取~}0).
$$

则 $\left|\psi\right|=\left|\varphi\right|^{q-1}$, $g\overline\varphi=\left|\varphi\right|^{q-2}\varphi\overline\varphi=\left|\varphi\right|^{q}$. 由 $(q-1)p=q$ 得

$$
\left\|\psi\right\|_p^p=\int_a^b\left|\varphi\right|^{(q-1)p}\mathrm{d}t=\int_a^b\left|\varphi\right|^q\mathrm{d}t=\left\|\varphi\right\|_q^q,\quad{}F(\psi)=\int_a^b\left|\varphi\right|^q\mathrm{d}t=\left\|\varphi\right\|_q^q.
$$

由 $(q-1)p=q$ 得 $\left\|\psi\right\|_p=\left\|\varphi\right\|_q^{\frac{q}p}=\left\|\varphi\right\|_q^{q-1}$, 依据**定义 2.1.2 (算子范数)**,

$$
\left\|F\right\|\ge\frac{\left|F(\psi)\right|}{\left\|\psi\right\|_p}=\frac{\left\|\varphi\right\|_q^q}{\left\|\varphi\right\|_q^{q-1}}=\left\|\varphi\right\|_q.
$$

结合上界得 $\left\|F\right\|=\left\|\varphi\right\|_q$.

$\blacksquare$

情形 $q=1$ (此时 $p=\infty$): 上界: $\left|F(\psi)\right|\le\left\|\varphi\right\|_1\left\|\psi\right\|_\infty$, 故 $\left\|F\right\|\le\left\|\varphi\right\|_1$.

$\blacksquare$

下界: 令

$$
\psi(t)=\begin{cases}\varphi(t)/\left|\varphi(t)\right|,&\varphi(t)\neq0,\\0,&\varphi(t)=0,\end{cases}
$$

则 $\left|\psi\right|\le1$, 故 $\left\|\psi\right\|_\infty\le1$, 且 $\psi\overline\varphi=\left|\varphi\right|$, 于是 $F(\psi)=\int_a^b\left|\varphi\right|\mathrm{d}t=\left\|\varphi\right\|_1$, 从而 $\left\|F\right\|\ge\left\|\varphi\right\|_1$.

$\blacksquare$

情形 $q=\infty$ (此时 $p=1$): 上界: $\left|F(\psi)\right|\le\left\|\varphi\right\|_\infty\left\|\psi\right\|_1$, 故 $\left\|F\right\|\le\left\|\varphi\right\|_\infty$.

$\blacksquare$

下界: 对 $\varepsilon>0$, 由 $\left\|\varphi\right\|_\infty$ 是本质上确界, 集合 $E_\varepsilon=\{t\in[a,b]:\left|\varphi(t)\right|>\left\|\varphi\right\|_\infty-\varepsilon\}$ 有正测度. 令

$$
\psi(t)=\frac{1}{m(E_\varepsilon)}\chi_{E_\varepsilon}(t)\frac{\varphi(t)}{\left|\varphi(t)\right|},
$$

则 $\left\|\psi\right\|_1=1$, 且

$$
F(\psi)=\frac{1}{m(E_\varepsilon)}\int_{E_\varepsilon}\left|\varphi(t)\right|\mathrm{d}t\ge\left\|\varphi\right\|_\infty-\varepsilon,
$$

于是 $\left\|F\right\|\ge\left\|\varphi\right\|_\infty-\varepsilon$; 令 $\varepsilon\to0$ 得 $\left\|F\right\|\ge\left\|\varphi\right\|_\infty$.

$\blacksquare$

## 2.2-3 (零集包含关系给出线性泛函的线性组合)

对线性空间 $L$ 上的线性泛函 $f,f_1,f_2,\cdots,f_n$, 假设由 $f_1(x)=0,f_2(x)=0,\cdots,f_n(x)=0$ 可推得 $f(x)=0$. 证明: 存在常数 $a_1,a_2,\cdots,a_n$, 使得 $f=\sum_{k=1}^na_kf_k$.

### 解答 2.2-3

定义线性映射

$$
\Lambda:L\to\mathbb{K}^n,\quad\Lambda{}x=(f_1(x),f_2(x),\cdots,f_n(x)),
$$

其线性性由各 $f_k$ 的线性性得到; 记 $M=\Lambda(L)\subset\mathbb{K}^n$, 它是 $\mathbb{K}^n$ 的线性子空间.

在 $M$ 上定义泛函 $g$ 为

$$
g(\Lambda{}x)=f(x),\quad{}x\in{}L.
$$

验证 $g$ 良定义: 若 $\Lambda{}x=\Lambda{}y$, 则 $f_k(x-y)=0$ ($k=1,\cdots,n$), 由假设 $f(x-y)=0$, 即 $f(x)=f(y)$. $g$ 的线性性: 对 $x,y\in{}L$ 与 $\alpha,\beta\in\mathbb{K}$,

$$
g(\Lambda(\alpha{}x+\beta{}y))=f(\alpha{}x+\beta{}y)=\alpha{}f(x)+\beta{}f(y)=\alpha{}g(\Lambda{}x)+\beta{}g(\Lambda{}y).
$$

把 $g$ 延拓为 $\mathbb{K}^n$ 上的线性泛函 $\widetilde{g}$, 则有 $\widetilde{g}|_M=g$. 由于 $\mathbb{K}^n$ 上每个线性泛函都有 $\widetilde{g}(y)=\sum_{k=1}^{n}a_ky_k$ 的形式, 于是对一切 $x\in{}L$,

$$
f(x)=g(\Lambda{}x)=\widetilde{g}(\Lambda{}x)=\sum_{k=1}^{n}a_k(\Lambda{}x)_k=\sum_{k=1}^{n}a_kf_k(x),
$$

$\blacksquare$

## 2.2-4 ($(l^{1})^{*}=l^{\infty}$)

证明 $(l^1)^*=l^\infty$.

### 解答 2.2-4

记 $l^1$ 上的范数为 $\left\|x\right\|_1=\sum_{n=1}^{\infty}\left|x_n\right|$, $l^\infty$ 上的范数为 $\left\|\eta\right\|_\infty=\sup_n\left|\eta_n\right|$.

先由 $l^\infty$ 中的元素作出 $(l^1)^*$ 中的元素. 对 $\eta=(\eta_n)\in{}l^\infty$, 令

$$
f_\eta(x)=\sum_{n=1}^{\infty}x_n\eta_n,\quad{}x=(x_n)\in{}l^1.
$$

该级数绝对收敛, 且

$$
\left|f_\eta(x)\right|\le\sum_{n=1}^{\infty}\left|x_n\right|\left|\eta_n\right|\le\left\|\eta\right\|_\infty\left\|x\right\|_1,
$$

故 $f_\eta\in(l^1)^*$ 且 $\left\|f_\eta\right\|\le\left\|\eta\right\|_\infty$.

$\blacksquare$

另一方面, 取 $x=e_m$ (第 $m$ 个标准单位向量), 则 $\left\|e_m\right\|_1=1$ 且 $f_\eta(e_m)=\eta_m$, 故 $\left\|f_\eta\right\|\ge\left|\eta_m\right|$; 对 $m$ 取上确界得 $\left\|f_\eta\right\|\ge\left\|\eta\right\|_\infty$. 于是

$$
\left\|f_\eta\right\|=\left\|\eta\right\|_\infty.
$$

$\blacksquare$

再证每个 $f\in(l^1)^*$ 都如此得到. 设 $f\in(l^1)^*$, 令 $\eta_n=f(e_n)$. 由 $f$ 连续 (**定理 2.1.1 (线性算子有界与连续的等价条件)**) 得

$$
f(x)=\sum_{n=1}^{\infty}x_nf(e_n)=\sum_{n=1}^{\infty}x_n\eta_n=f_\eta(x),
$$

$\blacksquare$

最后得到同构. 记 $\Phi:l^\infty\to(l^1)^*$, $\Phi(\eta)=f_\eta$. 由上面两段, $\Phi$ 是线性双射且保范, 由**定义 2.2.2 (保范算子与同构)** 它是 $l^\infty$ 到 $(l^1)^*$ 上的保范同构映射, 故 $(l^1)^*=l^\infty$.

$\blacksquare$

## 2.2-7 (多项式在加权 $L^{2}$ 空间中稠密)

令 $L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 为 Hilbert 空间:

$$
L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)\overset{\text{def}}{=}\{f\;\text{在}\;\mathbb{R}\;\text{上~Lebesgue~可测}:\,\left\|f\right\|_2=(\int_{\mathbb{R}}\left|f(t)\right|^2\mathrm{e}^{-t^2}\mathrm{d}t)^{\frac12}<+\infty\}.
$$

证明: 多项式全体在 $L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 中稠密.

### 解答 2.2-7

记 $H=L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$, $P$ 为多项式全体. **推论 1.3.3 (正交补与稠密性)**, 只需证明对任意 $f\in{}H$, 若 $f\perp{}P$ 则 $f=0$. 由**例 1.3.9 (Hermite 多项式构成完备正交系)**, $\{\psi_n\}$ 关于 Lebesgue 测度标准正交, 且是完备的. 由**定理 1.3.2 (标准正交基的等价条件)(iii)**, $f\perp{}P$ 推出 $f=0$ 于 $H$.

$\blacksquare$

## 2.2-9 (共轭双线性泛函有界 $\Leftrightarrow$ 二元连续)

证明: Hilbert 空间 $H$ 上共轭双线性泛函 $\varphi(\cdot,\cdot)$ 有界的充要条件是 $\varphi$ 是 $H$ 上二元连续函数 (即当 $x_n\to0$, $y_n\to0$ 时, $\varphi(x_n,y_n)\to0$).

### 解答 2.2-9

必要性. 设 $\varphi$ 有界, 即存在 $C>0$ 使 $\left|\varphi(x,y)\right|\le{}C\left\|x\right\|\left\|y\right\|$ (**定义 2.2.3 (共轭双线性泛函)(iii)**). 若 $x_n\to0$, $y_n\to0$, 则

$$
\left|\varphi(x_n,y_n)\right|\le{}C\left\|x_n\right\|\left\|y_n\right\|\to0,
$$

即 $\varphi(x_n,y_n)\to0$.

$\blacksquare$

充分性. 用反证法. 若 $\varphi$ 无界. 则

$$
\sup_{\left\|x\right\|=\left\|y\right\|=1}\left|\varphi(x,y)\right|=\infty,
$$

故存在 $\{x_n\},\{y_n\}\subset{}H$ 满足 $\left\|x_n\right\|=\left\|y_n\right\|=1$ 且 $\left|\varphi(x_n,y_n)\right|\ge{}n$. 令

$$
u_n=\frac{x_n}{\sqrt{n}},\quad{}v_n=\frac{y_n}{\sqrt{n}},
$$

则 $\left\|u_n\right\|=\left\|v_n\right\|=\frac{1}{\sqrt{n}}\to0$; 又 $\varphi$ 关于第一变元线性, 关于第二变元共轭线性, 而 $\frac1{\sqrt{n}}$ 是实数, 故

$$
\left|\varphi(u_n,v_n)\right|=\frac{1}{n}\left|\varphi(x_n,y_n)\right|\ge1,
$$

这与 $x_n\to0$, $y_n\to0$ 时 $\varphi(x_n,y_n)\to0$ 矛盾. 故 $\varphi$ 有界.

$\blacksquare$

## 2.2-10 (实空间上仅控制对角项不足以得到有界性)

设 $\varphi(\cdot,\cdot)$ 是实 Hilbert 空间 $H$ 上的共轭双线性泛函. 如果

$$
\sup_{\left\|x\right\|=1}\left|\varphi(x,x)\right|<\infty,
$$

问 $\varphi$ 是否为有界的? 并说明理由.

### 解答 2.2-10

不一定有界. 不妨设 $H$ 无限维 (否则由**例 2.1.8 (有限维赋范空间上的线性算子连续)**, $H$ 上的线性泛函都连续, 从而一切双线性泛函都有界), 取 $H$ 的一组 Hamel 基, 并把基向量单位化, 记为 $\mathfrak{B}$; 从中取出一列互不相同的向量 $b_1,b_2,\cdots$.

定义 $f(b_n)=n$, 再令 $\varphi(x,y)=f(x)-f(y)$, 则题设条件成立. 由 $f$ 线性, $\varphi$ 对第一个变元线性, 且对第二个变元也是线性的 (实空间中共轭线性即线性), 故 $\varphi(x,y)=f(x)-f(y)$ 是双线性泛函; 且

$$
\varphi(x,x)=f(x)-f(x)=0,\quad\forall{}x\in{}H,
$$

故 $\sup_{\left\|x\right\|=1}\left|\varphi(x,x)\right|=0<\infty$.

$\blacksquare$

但 $\varphi$ 无界. 对每个 $n$, 由 $f$ 线性,

$$
\left|\varphi(b_n,-b_n)\right|=\left|f(b_n)-f(-b_n)\right|=\left|n-(-n)\right|=2n,
$$

而 $\left\|b_n\right\|=\left\|-b_n\right\|=1$, 故 $\left\|\varphi\right\|\ge2n$ 对一切 $n$ 成立, 即 $\varphi$ 无界.

所以题设条件不能保证 $\varphi$ 有界.

$\blacksquare$

> 实际上, 依据**定理 2.2.6 (Hermite 泛函的有界性)**, 只有加上对称性 $\varphi(x,y)=\varphi(y,x)$ 后, 通过极化恒等式推出非对角线项可由对角线项控制, 此时才能推出有界性.

## 2.2-12 (拉克斯-米尔 Gram 定理)

设 $\varphi(x,y)$ 是 Hilbert 空间 $H$ 上的一个共轭双线性泛函, 且满足下面两个条件:

(1) 连续性: 存在 $M>0$, 使得 $\left|\varphi(x,y)\right|\le{}M\left\|x\right\|\left\|y\right\|$, $\forall{}x,y\in{}H$;

(2) 强制性: 存在 $c>0$, 使得 $\left|\varphi(x,x)\right|\ge{}c\left\|x\right\|^2$,

则对任意 $f\in{}H^*$, 存在唯一 $y_f\in{}H$, 使得 $\varphi(x,y_f)=f(x)$.

### 解答 2.2-12

先定义算子 $C:H\to{}H$. 固定 $y\in{}H$, 映射 $x\mapsto\varphi(x,y)$ 是 $H$ 上的线性泛函 (由**定义 2.2.3 (共轭双线性泛函)(i)**, $\varphi$ 对第一个变元线性), 且由条件 (1) 有 $\left|\varphi(x,y)\right|\le(M\left\|y\right\|)\left\|x\right\|$, 故它连续. 由**定理 2.2.2 (Riesz 表示定理)**, 存在唯一的 $v\in{}H$ 使

$$
\varphi(x,y)=\lang{}x,v\rang,\quad\forall{}x\in{}H.
$$

令 $Cy=v$; 由 $v$ 的唯一性, $C$ 是 $H$ 到自身的映射, 且 $\left\|Cy\right\|=\sup_{\left\|x\right\|=1}\left|\varphi(x,y)\right|$, 从而

$$
\left\|Cy\right\|\le{}M\left\|y\right\|.
$$

$\blacksquare$

再证 $C$ 线性. $C$ 继承了 $\varphi$ 的线性且满足 $\left\|C\right\|\le{}M$.

$\blacksquare$

接着证 $C$ 的下界估计. 对 $y\in{}H$, 条件 (2) 与 (1) 前的表示式给出

$$
c\left\|y\right\|^2\le\left|\varphi(y,y)\right|=\left|\lang{}y,Cy\rang\right|\le\left\|y\right\|\left\|Cy\right\|,
$$

故当 $y\neq0$ 时 $\left\|Cy\right\|\ge{}c\left\|y\right\|$ (对 $y=0$ 显然成立).

$\blacksquare$

然后证 $C$ 的值域是闭的. 设 $Cy_n\to{}z$ ($n\to\infty$). 则

$$
\left\|y_n-y_m\right\|\le\frac1c\left\|C(y_n-y_m)\right\|=\frac1c\left\|Cy_n-Cy_m\right\|\to0\quad(n,m\to\infty),
$$

故 $\{y_n\}$ 是 Cauchy 列, $H$ 是 Hilbert 空间故极限存在. $C$ 连续故 $C(H)$ 的极限也存在, 即 $z\in{}C(H)$, $C(H)$ 是闭集.

$\blacksquare$

再证 $C$ 的值域在 $H$ 中稠密. 设 $z\perp{}C(H)$, 即 $\lang{}z,Cy\rang=0$ 对一切 $y$ 成立, 则 $\varphi(z,y)=0$ 对一切 $y$ 成立. 取 $y=z$ 并用条件 (2):

$$
c\left\|z\right\|^2\le\left|\varphi(z,z)\right|=0,
$$

故 $z=0$. 于是 $(C(H))^\perp=\{0\}$, 由**推论 1.3.3 (正交补与稠密性)** 得 $C(H)$ 在 $H$ 中稠密.

$\blacksquare$

最后证 $C$ 是满射. 由上面两段, $C(H)$ 既闭又稠密, 故 $C(H)=H$, 即对任意 $f\in{}H^*$, 存在唯一的 $y_f\in{}H$ 使 $Cy_f=v$; 于是对一切 $x\in{}H$,

$$
\varphi(x,y_f)=\lang{}x,Cy_f\rang=\lang{}x,v\rang=f(x).
$$

$\blacksquare$
