# week12

> **极化恒等式 (1.13)**
> 
> 当 $H$ 是复内积空间时, 对 $x,y\in{}H$ 成立 $\lang{}x,y\rang=\frac14(\lVert{}x+y\rVert^2+i\lVert{}x+iy\rVert^2-\lVert{}x-y\rVert^2-i\lVert{}x-iy\rVert^2)$.

> **定理 1.3.4 (投影定理)**
> 
> 设 $M$ 是 Hilbert 空间 $H$ 的闭线性子空间, 那么对任何 $x\in{}H$ 存在唯一 $x_0\in{}M$, $x_1\perp{}M$ 使 $x=x_0+x_1$; 这种分解称为正交分解, $x_0$ 称为 $x$ 在 $M$ 上的正交投影.

> **定理 2.2.2 (Hilbert 空间上的 Riesz 表示定理)**
> 
> 设 $H$ 是 Hilbert 空间, $F$ 是 $H$ 上的连续线性泛函, 那么存在唯一的向量 $y\in{}H$, 使得 $F(x)=\lang{}x,y\rang$ 对一切 $x\in{}H$ 成立, 并且 $\lVert{}F\rVert=\lVert{}y\rVert$.

> **定理 2.2.3 ($l^p$ 空间上的 Riesz 表示定理)**
> 
> 设 $1\le{}p<\infty$, $\frac1p+\frac1q=1$. 若 $f$ 是 $l^p$ 上的连续线性泛函, 那么存在唯一的向量 $\eta\in{}l^q$, 使得 $f(x)=\sum_{\nu=1}^\infty{}x_\nu\eta_\nu$ 对一切 $x\in{}l^p$ 成立, 并且 $\lVert{}f\rVert=\lVert\eta\rVert_q$.

> **定理 2.2.5 (Hermite 泛函的判据)**
> 
> 设 $H$ 是复 Hilbert 空间, $\varphi(\cdot,\cdot)$ 是 $H$ 上共轭双线性泛函. 那么 $\varphi$ 是 Hermite 泛函的充要条件是 $\varphi(x,x)$ 对一切 $x\in{}H$ 都是实数.

> **推论 2.3.3 (范数是对偶单位球上的最大模)**
> 
> 对赋范线性空间 $X$ 中的元素 $x$, 有 $\lVert{}x\rVert=\max_{\lVert{}f\rVert=1}\lvert{}f(x)\rvert$.

> **推论 2.3.5 (稠密性的对偶判据)**
> 
> 设 $M$ 为赋范线性空间 $(X,\lVert\cdot\rVert)$ 中一个子集, 则元素 $x\in\overline{\operatorname{span}M}$ 当且仅当对任意满足 $f(M)=0$ 的线性泛函 $f\in{}X^*$, 有 $f(x)=0$.

> **注 3.2.1 (满射算子的有界右逆)**
> 
> 设 $X,Y$ 都是 Banach 空间, $T\in{}B(X,Y)$, 并且 $TX=Y$. 那么存在 $M>0$, 使得对任意的 $y\in{}Y$, 都存在 $x\in{}X$ 满足 $Tx=y$ 且 $\lVert{}x\rVert\le{}M\lVert{}y\rVert$.

> **定理 3.2.2 (Banach 逆算子定理)**
> 
> 设 $X$ 和 $Y$ 都是 Banach 空间, $T$ 是 $X$ 到 $Y$ 上的有界线性算子, 并且实现 $X$ 到 $Y$ 上的一一对应. 那么逆算子 $T^{-1}$ 是有界算子.

> **定义 3.3.1 (共轭算子)**
> 
> 设 $T$ 是赋范线性空间 $X$ 到赋范线性空间 $Y$ 的有界线性算子, 如果有 $Y^*$ 到 $X^*$ 的算子 $T^*$, 使得 $(T^*f)(x)=f(Tx)$ 对一切 $x\in{}X$, $f\in{}Y^*$ 成立, 那么就称 $T^*$ 是 $T$ 的共轭算子, 或伴随算子.

> **定理 3.3.1 (共轭算子的性质)**
> 
> 设 $X$ 和 $Y$ 是赋范线性空间, 那么
> 
> (i) 对每个 $T\in{}B(X,Y)$, 共轭算子 $T^*$ 存在且唯一;
> 
> (ii) 映射 $T\mapsto{}T^*$ 是由 $B(X,Y)$ 到 $B(Y^*,X^*)$ 的保范线性算子;
> 
> (v) 若 $T\in{}B(X,Y)$ 可逆, 则共轭算子 $T^*$ 也可逆, 它的逆为 $(T^{-1})^*$.

> **定义 3.3.2 (Hilbert 空间中的共轭算子)**
> 
> 设 $H$ 和 $G$ 是两个 Hilbert 空间, $T\in{}B(H,G)$, 又设 $T^*\in{}B(G,H)$ 适合 $\lang{}Tx,y\rang=\lang{}x,T^*y\rang$ 对一切 $x\in{}H$, $y\in{}G$ 成立, 那么称 $T^*$ 是 $T$ 的共轭算子或伴随算子.

> **例 3.3.5 (正规算子, 自伴算子与酉算子)**
> 
> 设 $T\in{}B(H)$. (i) 如果 $T^*T=TT^*$, 则称 $T$ 是正规算子; (ii) 如果 $T^*=T$, 则称 $T$ 是自伴算子 (或共轭算子, Hermite 算子); (iii) 如果 $T^*T=TT^*=I$, 则称 $T$ 是酉算子.

> **引理 3.3.1 (共轭算子的核与值域)**
> 
> 若 $X$ 和 $Y$ 是 Banach 空间, $T\in{}B(X,Y)$, 则 $\ker{}T^*=R(T)^\perp$, $\ker{}T={}^\perp{}R(T^*)$, 从而 $\overline{R(T)}={}^\perp\ker{}T^*$.

> **引理 3.3.2 (共轭算子单射且值域闭蕴含满射)**
> 
> 设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$. 若 $T^*$ 是单射, 且 $R(T^*)$ 是闭的, 则 $T$ 是满射.

> **定理 3.3.5 (闭值域定理)**
> 
> 若 $X$ 和 $Y$ 是 Banach 空间, $T\in{}B(X,Y)$, 则下列命题等价:
> 
> (i) $R(T)$ 是闭的;
> 
> (ii) $R(T^*)$ 是闭的;
> 
> (iii) $R(T)={}^\perp\ker(T^*)$;
> 
> (iv) $R(T^*)=\ker{}T^\perp$.

## 3.3-2 ($L^2[0,1]$ 上积分算子的共轭)

设 $K(s,t)\in{}C([0,1]\times[0,1])$, 作 Banach 空间 $L^2[0,1]$ 上有界线性算子

$$
(Kf)(s)=\int_0^1K(s,t)f(t)\,dt,\quad{}f\in{}L^2[0,1].
$$

求出 $K^*$ 的表达式, 并将结果与**例 3.3.4** 比较.

### 解答 3.3-2

记 $c=\max_{0\le{}s,t\le1}\lvert{}K(s,t)\rvert$. 对 $s\in[0,1]$,

$$
\lvert(Kf)(s)\rvert\le{}c\int_0^1\lvert{}f(t)\rvert{}dt\le{}c\lVert{}f\rVert_2,
$$

故 $K\in{}B(L^2[0,1])$, $\lVert{}K\rVert\le{}c$.

由**定理 2.2.2 (Hilbert 空间上的 Riesz 表示定理)**, $(L^2[0,1])^*$ 的每个元素唯一写成 $F_g$, 其中 $F_g(f)=\int_0^1f\bar{g}$, 且 $g\mapsto{}F_g$ 是保范的共轭线性双射. 按**定义 3.3.1 (共轭算子)**, 对 $f\in{}L^2[0,1]$,

$$
(K^*F_g)(f)=F_g(Kf)=\int_0^1(Kf)(s)\overline{g(s)}\,ds=\int_0^1\int_0^1K(s,t)f(t)\overline{g(s)}\,dt\,ds,
$$

其中交换积分次序用了 Fubini 定理与被积函数在 $[0,1]^2$ 上的有界性. 按 $t$ 整理右端,

$$
(K^*F_g)(f)=\int_0^1f(t)\overline{\int_0^1\overline{K(t,s)}g(s)\,ds}\,dt=F_h(f),\quad{}h(t)=\int_0^1\overline{K(t,s)}g(s)\,ds.
$$

$h$ 连续, 且 $\lVert{}h\rVert_2\le{}c\lVert{}g\rVert_2$, 故 $F_h\in(L^2[0,1])^*$. 于是

$$
K^*F_g=F_h,
$$

把 $F_h$ 与 $h$ 按 $L^2$ 的对应记, 就是

$$
(K^*g)(s)=\int_0^1\overline{K(t,s)}g(t)\,dt.
$$

与**例 3.3.4** 比较: 该例的算子是 $(Tx)(s)=\int_a^bK(s,t)x(t)dt$, 共轭算子的核为 $K^*(s,t)=\overline{K(t,s)}$, 即式 (3.12); 本题正是 $[a,b]=[0,1]$ 的情形, 表达式逐字相同, 当 $K$ 实值时核就是转置 $K(t,s)$. 题面把 $L^2[0,1]$ 只当 Banach 空间, 算出的公式与该例的 Hilbert 共轭一致, 原因是两处的共轭都经由 $(L^2)^*$ 与 $L^2$ 的 Riesz 等同, 共轭落在核上, 两种情形没有分别.

$\blacksquare$

## 3.3-4 ($L^2[0,1]$ 上乘法算子的共轭)

对 Lebesgue 可测函数 $\varphi\in{}L^\infty([0,1])$ 定义 $M_\varphi{}f=\varphi{}f$, $f\in{}L^2([0,1])$, 这里 $L^2([0,1])$ 是 $[0,1]$ 上复值平方可积空间. 分别在 $L^2([0,1])$ 视为 Banach 空间与 Hilbert 空间的两种情况下, 计算 $M_\varphi^*$.

### 解答 3.3-4

先按 Banach 空间算. 由**定理 2.2.2 (Hilbert 空间上的 Riesz 表示定理)**, $(L^2[0,1])^*$ 的每个元素唯一写成 $F_\psi(f)=\int_0^1f\bar{\psi}$, 且 $\psi\mapsto{}F_\psi$ 是保范的共轭线性双射. 按**定义 3.3.1 (共轭算子)**, 对 $f\in{}L^2[0,1]$,

$$
(M_\varphi^*F_\psi)(f)=F_\psi(\varphi{}f)=\int_0^1\varphi{}f\bar{\psi}=\int_0^1f\overline{\bar{\varphi}\psi}=F_{\bar{\varphi}\psi}(f),
$$

故

$$
M_\varphi^*F_\psi=F_{\bar{\varphi}\psi}.
$$

再按 Hilbert 空间算. 由**定义 3.3.2**,

$$
\lang{}M_\varphi{}f,g\rang=\int_0^1\varphi{}f\bar{g}=\int_0^1f\overline{\bar{\varphi}g}=\lang{}f,\bar{\varphi}g\rang,\quad{}f,g\in{}L^2[0,1],
$$

故 $M_\varphi^*g=\bar{\varphi}g$.

两种情形的答案相同, 都是乘 $\bar{\varphi}$. 要紧的是 $(L^2[0,1])^*$ 与 $L^2[0,1]$ 的等同 $\psi\mapsto{}F_\psi$ 是共轭线性的: 把 $F_\psi$ 直接读成 $\psi$, $M_\varphi^*$ 就是 $\psi\mapsto\bar{\varphi}\psi$; 若改按双线性配对 $f\mapsto\int_0^1f\psi$ 记对偶元, 同一算子写成 $\psi\mapsto\varphi\psi$. 后一种写法见于把 $(L^p)^*$ 与 $L^q$ 按积分配对等同的场合, 它与前一种是同一算子的两种记法; 把 $\psi\mapsto{}F_\psi$ 当线性映射, 则会在此处多出或漏掉一个共轭.

$\blacksquare$

## 3.3-5 ($l^p$ 上移位算子的范数与共轭)

设 $T$ 是 $l^p$ ($1\le{}p<\infty$) 上有界线性算子, 且 $Te_n=e_{n+1}$ ($n=1,2,\ldots$), 其中 $e_n$ 为第 $n$ 个位置为 $1$, 其他为 $0$ 的数列. 求出 $\lVert{}T\rVert$ 及 $T^*$.

### 解答 3.3-5

$\{e_n\}$ 是 $l^p$ 的 Schauder 基, 故 $T$ 由它在基上的取值唯一确定, 且

$$
Tx=\sum_{n=1}^{\infty}x_ne_{n+1}=(0,x_1,x_2,\ldots),\quad{}x=(x_1,x_2,\ldots)\in{}l^p.
$$

于是 $\lVert{}Tx\rVert_p=\lVert{}x\rVert_p$; 又 $\lVert{}Te_1\rVert_p=\lVert{}e_2\rVert_p=1=\lVert{}e_1\rVert_p$, 故 $\lVert{}T\rVert=1$.

由**定理 2.2.3 ($l^p$ 空间上的 Riesz 表示定理)**, $(l^p)^*$ 与 $l^q$ 等同, $f_\eta(x)=\sum_{n=1}^{\infty}x_n\eta_n$. 对 $\eta\in{}l^q$ 与 $x\in{}l^p$,

$$
(T^*f_\eta)(x)=f_\eta(Tx)=\sum_{n=1}^{\infty}x_n\eta_{n+1}=f_{S\eta}(x),\quad{}S\eta=(\eta_2,\eta_3,\ldots),
$$

故 $T^*$ 在 $l^q$ 上就是左移位 $S$. 由 $\lVert{}S\eta\rVert_q\le\lVert\eta\rVert_q$ 与 $\lVert{}Se_2\rVert_q=\lVert{}e_1\rVert_q=1$ 得 $\lVert{}T^*\rVert=1$.

$\blacksquare$

## 3.3-6 (酉算子的满射与等距刻画)

设 $U$ 是 Hilbert 空间 $H$ 上的有界算子. 证明: $U$ 是酉算子当且仅当 $U$ 是一个满射且 $U$ 是等距, 即 $\lVert{}Ux\rVert=\lVert{}x\rVert$ 对一切 $x\in{}H$ 成立.

### 解答 3.3-6

设 $U$ 是酉算子, 即 $U^*U=UU^*=I$. 对 $x\in{}H$,

$$
\lVert{}Ux\rVert^2=\lang{}Ux,Ux\rang=\lang{}U^*Ux,x\rang=\lVert{}x\rVert^2,
$$

故 $U$ 等距. 对 $y\in{}H$ 取 $x=U^*y$, 则 $Ux=UU^*y=y$, 故 $U$ 满射.

反之设 $U$ 满射且等距. 等距给出 $Ux=0$ 时 $x=0$, 故 $U$ 单射, 结合满射得 $U$ 是双射. 由**极化恒等式 (1.13)**, 对 $x,y\in{}H$,

$$
\lang{}Ux,Uy\rang=\frac14\sum_{k=0}^3i^k\lVert{}Ux+i^kUy\rVert^2=\frac14\sum_{k=0}^3i^k\lVert{}U(x+i^ky)\rVert^2=\frac14\sum_{k=0}^3i^k\lVert{}x+i^ky\rVert^2=\lang{}x,y\rang,
$$

其中第二步用了 $U$ 的线性, 第三步用了等距. 于是

$$
\lang{}U^*Ux,y\rang=\lang{}Ux,Uy\rang=\lang{}x,y\rang,\quad{}\forall{}x,y\in{}H,
$$

故 $U^*U=I$. 又对 $z\in{}H$ 取 $x$ 使 $z=Ux$,

$$
UU^*z=UU^*Ux=Ux=z,
$$

故 $UU^*=I$, 即 $U$ 是酉算子.

$\blacksquare$

## 3.3-7 (自伴算子的实值刻画)

设 $T$ 是复线性 Hilbert 空间 $H$ 上的有界算子. 证明: $T$ 是自伴算子当且仅当对任意 $x\in{}H$, $\lang{}Tx,x\rang$ 都是实值的.

### 解答 3.3-7

设 $T=T^*$. 对 $x\in{}H$,

$$
\lang{}Tx,x\rang=\lang{}x,Tx\rang=\overline{\lang{}Tx,x\rang},
$$

故 $\lang{}Tx,x\rang$ 是实数.

反之设 $\lang{}Tx,x\rang$ 对一切 $x\in{}H$ 为实数. 令 $\varphi(x,y)=\lang{}Tx,y\rang$, 则 $\varphi$ 是 $H$ 上的共轭双线性泛函, 且 $\lvert\varphi(x,y)\rvert\le\lVert{}T\rVert\lVert{}x\rVert\lVert{}y\rVert$; 由题设 $\varphi(x,x)$ 实值, 按**定理 2.2.5 (Hermite 泛函的判据)**, $\varphi$ 是 Hermite 泛函, 即

$$
\lang{}Tx,y\rang=\overline{\lang{}Ty,x\rang}=\lang{}x,Ty\rang=\lang{}T^*x,y\rang,\quad{}\forall{}x,y\in{}H,
$$

故 $T=T^*$.

$\blacksquare$

## 3.3-8 (正交投影的自伴性)

设 $P$ 是 Hilbert 空间 $H$ 到闭线性子空间 $L$ 的投影, 证明 $P$ 是自伴算子.

### 解答 3.3-8

由**定理 1.3.4 (投影定理)**, 每个 $x\in{}H$ 唯一分解为 $x=Px+(x-Px)$, 其中 $Px\in{}L$, $x-Px\perp{}L$. 于是

$$
\lVert{}x\rVert^2=\lVert{}Px\rVert^2+\lVert{}x-Px\rVert^2\ge\lVert{}Px\rVert^2,
$$

故 $P$ 有界, $\lVert{}P\rVert\le1$; 又 $Px\in{}L$ 给出 $P(Px)=Px$, 即 $P^2=P$.

对 $x,y\in{}H$, 由 $Px\in{}L$ 与 $y-Py\perp{}L$ 得 $\lang{}Px,y-Py\rang=0$, 故

$$
\lang{}Px,y\rang=\lang{}Px,Py\rang+\lang{}Px,y-Py\rang=\lang{}Px,Py\rang.
$$

再由 $Py\in{}L$ 与 $x-Px\perp{}L$ 得 $\lang{}x-Px,Py\rang=0$, 故

$$
\lang{}x,Py\rang=\lang{}Px,Py\rang+\lang{}x-Px,Py\rang=\lang{}Px,Py\rang.
$$

两式合起来, $\lang{}Px,y\rang=\lang{}x,Py\rang$ 对一切 $x,y\in{}H$ 成立, 按**定义 3.3.2 (Hilbert 空间中的共轭算子)** 得 $P^*=P$.

$\blacksquare$

## 3.3-11 (可逆性与共轭算子的可逆性)

设 $X$ 和 $Y$ 是 Banach 空间, $T\in{}B(X,Y)$, 则 $T$ 是可逆的当且仅当 $T^*$ 是可逆的.

### 解答 3.3-11

设 $T$ 可逆, 则 $R(T)=Y$, $\ker{}T=\{0\}$. 由**引理 3.3.1 (共轭算子的核与值域)**, $\ker{}T^*=R(T)^\perp=Y^\perp=\{0\}$; 又 $R(T)$ 闭, 由**定理 3.3.5 (闭值域定理)** 的 (i) 推出 (iv) 得 $R(T^*)=\ker{}T^\perp=X^*$. 故 $T^*$ 是 $Y^*$ 到 $X^*$ 的双射, 由**定理 3.2.2 (Banach 逆算子定理)**, $(T^*)^{-1}\in{}B(X^*,Y^*)$, 即 $T^*$ 可逆.

设 $T^*$ 可逆, 则 $\ker{}T^*=\{0\}$, 由**引理 3.3.1 (共轭算子的核与值域)** 得 $R(T)^\perp=\{0\}$. 于是满足 $f(R(T))=0$ 的 $f\in{}Y^*$ 只有零, 按**推论 2.3.5 (稠密性的对偶判据)** (取 $M=R(T)$), 每个 $y\in{}Y$ 都落在 $\overline{\operatorname{span}R(T)}=\overline{R(T)}$ 中, 即 $R(T)$ 在 $Y$ 中稠密.

另一方面 $R(T^*)=X^*$ 闭, 由**定理 3.3.5 (闭值域定理)** 的 (ii) 推出 (i) 得 $R(T)$ 闭. 既稠密又闭, 故 $R(T)=Y$, $T$ 满射.

再由**引理 3.3.1 (共轭算子的核与值域)** 的第二式, $\ker{}T={}^\perp{}R(T^*)={}^\perp{}X^*=\{0\}$, 故 $T$ 单射. $T$ 是 Banach 空间之间的有界线性双射, 由**定理 3.2.2 (Banach 逆算子定理)**, $T^{-1}\in{}B(Y,X)$, 即 $T$ 可逆.

$\blacksquare$

## 3.3-12 (满射与共轭算子的下有界性)

设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$. 证明: $T$ 是满射当且仅当 $T^*$ 是下有界的, 即存在正数 $c$ 使得对任意 $y^*\in{}Y^*$, 有 $\lVert{}T^*y^*\rVert\ge{}c\lVert{}y^*\rVert$.

### 解答 3.3-12

设 $T$ 满射. 由**注 3.2.1 (满射算子的有界右逆)**, 存在 $M>0$, 使每个 $y\in{}Y$ 都有原像 $x$ 满足 $\lVert{}x\rVert\le{}M\lVert{}y\rVert$. 任取 $y^*\in{}Y^*$, $y^*\ne0$. 由**推论 2.3.3 (范数是对偶单位球上的最大模)**, 存在 $\lVert{}y_0\rVert=1$ 使 $\lvert{}y^*(y_0)\rvert=\lVert{}y^*\rVert$; 乘以模为 $1$ 的数后不妨设 $y^*(y_0)=\lVert{}y^*\rVert$. 取 $x$ 使 $Tx=y_0$, 则 $\lVert{}x\rVert\le{}M$, 且

$$
\lVert{}T^*y^*\rVert=\sup_{\lVert{}z\rVert\le1}\lvert{}y^*(Tz)\rvert\ge\frac{\lvert{}y^*(Tx)\rvert}{\lVert{}x\rVert}=\frac{\lVert{}y^*\rVert}{\lVert{}x\rVert}\ge\frac1M\lVert{}y^*\rVert.
$$

$y^*=0$ 时不等式平凡, 取 $c=\frac1M$ 即得 $T^*$ 下有界.

反之设 $\lVert{}T^*y^*\rVert\ge{}c\lVert{}y^*\rVert$ 对一切 $y^*\in{}Y^*$ 成立. $T^*y^*=0$ 给出 $\lVert{}y^*\rVert=0$, 故 $T^*$ 单射. 又设 $T^*y_n^*\to{}z$, 则

$$
\lVert{}y_n^*-y_m^*\rVert\le\frac1c\lVert{}T^*y_n^*-T^*y_m^*\rVert\to0,
$$

故 $\{y_n^*\}$ 收敛于某 $y^*\in{}Y^*$, 由 $T^*$ 连续得 $z=T^*y^*$, 即 $R(T^*)$ 闭. 按**引理 3.3.2 (共轭算子单射且值域闭蕴含满射)**, $T$ 是满射.

$\blacksquare$