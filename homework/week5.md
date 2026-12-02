# week5

> **习题 1.4-15 (平均连续性)**
> 
> 设 $f\in{}L^{p}(\bb{R})$, $1\le{}p<\infty$, 则 $\lim_{h\to0}(\int_{\bb{R}}\lv{}f(x+h)-f(x)\rv^{p}\,\rm{d}m)^{1/p}=0$.

> **引理 1.4.1 (基本点列与完备性)**
> 
> 设 $X$ 是度量空间, 则: (i) 基本点列是有界的; (ii) 若 $X$ 完备, 则点列收敛当且仅当它是基本点列; (iii) 完备度量空间的闭子集是完备的.

> **定理 1.5.1 (Banach 不动点定理)**
> 
> 设 $X$ 是完备的度量空间, $T:X\to{}X$ 是压缩映射, 则 $T$ 在 $X$ 中存在唯一的不动点 $x$; 且对任意的 $x_0\in{}X$, 迭代序列 $x_n=T^{n}x_0$ 收敛于 $x$, 误差估计 $d(x_n,x)\le\fr{\theta^{n}}{1-\theta}d(x_0,Tx_0)$.

> **推论 1.6.1 (相对列紧集可分且有界)**
> 
> 相对列紧集是可分的有界集.

> **注 1.6.1 (网中的点不必属于集合本身)**
> 
> $\ep$-网中的点可以不必属于 $A$ 本身.

> **定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)**
> 
> 度量空间 $X$ 是紧集当且仅当它是列紧集 (即 $X$ 中任意点列都有收敛子列).

> **定义 1.6.3 ($\ep$-网与完全有界集)**
> 
> 设 $A$ 是度量空间 $X$ 的子集, $\ep>0$. 若存在 $X$ 的有限子集 $\{x_1,\dots,x_N\}$, 使得 $A\subset\bigcup_{i=1}^{N}U(x_i,\ep)$, 则称 $\{x_1,\dots,x_N\}$ 是 $A$ 的一个 $\ep$-网. 若对每个 $\ep>0$, $A$ 都有有限的 $\ep$-网, 则称 $A$ 是完全有界集.

> **定理 1.6.3 (Hausdorff 定理)**
> 
> 设 $X$ 是完备的度量空间, $A\subset{}X$, 则 $A$ 是相对列紧集当且仅当 $A$ 是完全有界集.

> **推论 1.6.3 (连续函数达到上下确界)**
> 
> 设 $X$ 是紧度量空间, $f\in{}C(X)$, 则 $f$ 在 $X$ 上达到上确界与下确界.

> **例 1.6.3 ($\bb{R}^n$ 中有界集完全有界)**
> 
> 设 $A$ 是 $\bb{R}^n$ 中的有界集, 则 $A$ 是完全有界集.

> **定理 1.6.5 (Arzelà-Ascoli 定理)**
> 
> 设 $A\subset{}C[a,b]$, 则 $A$ 是相对列紧集当且仅当 $A$ 是有界的且等度连续的.

> **定理 1.6.7 (Kolmogorov-Riesz-Fréchet 定理)**
> 
> 设 $A\subset{}L^{p}(\bb{R})$, $1\le{}p<\infty$. 则 $A$ 是完全有界集当且仅当下列三条件同时成立: (i) $A$ 是有界集; (ii) (等度 $L^{p}$-胎紧) 对每个 $\ep>0$, 存在 $M>0$, 使得 $\int_{\{\lv{}x\rv>M\}}\lv{}f(x)\rv^{p}\,\rm{d}m<\ep^{p}$, $\forall{}f\in{}A$; (iii) (等度 $L^{p}$-范数连续) 对每个 $\ep>0$, 存在 $\delta>0$, 使得 $\lV{}f(x+h)-f(x)\rV_{p}\le\ep$, $\forall{}f\in{}A$, $\forall\lv{}h\rv<\delta$.

> **定理 1.6.9 (紧度量空间上的性质)**
> 
> 设 $X$ 是紧的度量空间, 则: (i) $X$ 上的连续函数是一致连续的; (ii) $C(X)$ 按范数 $\lV{}f\rV=\max_{x\in{}X}\lv{}f(x)\rv$ 构成 Banach 空间; (iii) (Arzelà-Ascoli 定理) $A\subset{}C(X)$ 是相对列紧集当且仅当 $A$ 是有界的且等度连续的.

## 1.5-8 (隐函数存在定理)

设函数 $F:U\times{}V\to\bb{R}^{m}$, 其中 $U$ 和 $V$ 分别是 $\bb{R}^{n}$ 和 $\bb{R}^{m}$ 中的开区域, $(x_0,y_0)\in{}U\times{}V$. 如果 $F$ 在 $U\times{}V$ 中连续, 并且对于任意的 $x\in{}U$, $F(x,\cdot)$ 在 $V$ 中是连续可微的, 同时满足

$$
F(x_0,y_0)=0,\quad\det(\fr{\pa{}F}{\pa{}y})(x_0,y_0)\neq0,
$$

其中 $\fr{\pa{}F}{\pa{}y}$ 是 $F$ 关于 $y$ 的 Jacobi 矩阵. 对于 $r>0$, 令 $C(B(x_0,r),\bb{R}^{m})$ 表示定义在闭球 $B(x_0,r)$ 上, 取值在 $\bb{R}^{m}$ 中的向量值连续函数空间, 它按范数

$$
\lV\varphi\rV=\max_{x\in{}B(x_0,r),1\le{}i\le{}m}\lv\varphi_i(x)\rv,\quad\varphi=(\varphi_1,\dots,\varphi_m),
$$

构成了一个 Banach 空间. 证明:

(i) 存在 $r>0$ 与 $\delta>0$, 使得在 $C(B(x_0,r),\bb{R}^{m})$ 的子集

$$
E=\{\varphi\in{}C(B(x_0,r),\bb{R}^{m}):\,\varphi(x_0)=y_0,\lv\varphi(x)-y_0\rv\le\delta,\forall{}x\in{}B(x_0,r)\}
$$

中, $(T\varphi)(x)=\varphi(x)-(\fr{\pa{}F}{\pa{}y}(x_0,y_0))^{-1}F(x,\varphi(x))$ 是良定义的压缩映射;

(ii) 存在 $x_0$ 的邻域 $U_0\subset{}U$ 以及唯一的连续函数 $\varphi:U_0\to\bb{R}^{m}$, 满足

$$
F(x,\varphi(x))=0,\forall{}x\in{}U_0,\quad\varphi(x_0)=y_0.
$$

### 解答 1.5-8

(i) 记 $A=(\fr{\pa{}F}{\pa{}y})(x_0,y_0)$. 由方阵可逆判据与算子范数, $\det{}A\neq0$ 蕴含 $A$ 是可逆矩阵; 于是 $A^{-1}$ 存在且按算子范数有界, 记其范数为 $\lV{}A^{-1}\rV$.

由于 $F(x_0,y_0)=0$ 且 $F$ 在 $U\times{}V$ 中连续, 故对任意 $\ep>0$, 存在 $r_1>0$, $\delta_1>0$, 使得 $B(x_0,r_1)\subset{}U$, $B(y_0,\delta_1)\subset{}V$, 并且当 $\lv{}x-x_0\rv\le{}r_1$, $\lv{}y-y_0\rv\le\delta_1$ 时有 $\lv{}F(x,y)\rv<\ep$. 取 $\ep=\fr{\delta_1}{2\lV{}A^{-1}\rV}$, 可找到 $r_1,\delta_1>0$ 使

$$
\lV{}A^{-1}\rV\cdot\lv{}F(x,y)\rv<\fr{\delta_1}{2},\quad\lv{}x-x_0\rv\le{}r_1,\lv{}y-y_0\rv\le\delta_1.\tag{1}
$$

另一方面, 由于 $F(x,\cdot)$ 对每个 $x\in{}U$ 连续可微, $\fr{\pa{}F}{\pa{}y}$ 在 $U\times{}V$ 上连续, 且 $\fr{\pa{}F}{\pa{}y}(x_0,y_0)=A$, 故存在 $0<{}r\le{}r_1$, $0<\delta\le\delta_1$, 使得当 $\lv{}x-x_0\rv\le{}r$, $\lv{}y-y_0\rv\le\delta$ 时有

$$
\lV{}A^{-1}\fr{\pa{}F}{\pa{}y}(x,y)-I\rV<\theta<1\tag{2}
$$

对某个 $0<\theta<1$ 成立 (例如取 $\theta=\fr12$).

现在验证 $T$ 良定义. 取 $\varphi\in{}E$. 因 $F$ 连续, $\varphi$ 连续, 故 $T\varphi=\varphi-A^{-1}F(\cdot,\varphi(\cdot))$ 是 $B(x_0,r)$ 上的连续函数, 即 $T\varphi\in{}C(B(x_0,r),\bb{R}^{m})$. 又因 $F(x_0,y_0)=0$, 故

$$
(T\varphi)(x_0)=\varphi(x_0)-A^{-1}F(x_0,\varphi(x_0))=y_0-A^{-1}F(x_0,y_0)=y_0.
$$

再由 (1), 对一切 $x\in{}B(x_0,r)$ 有 $\lv(T\varphi)(x)-y_0\rv=\lv{}A^{-1}F(x,\varphi(x))\rv\le\lV{}A^{-1}\rV\cdot\lv{}F(x,\varphi(x))\rv<\delta$. 于是 $T\varphi\in{}E$, 即 $T:E\to{}E$ 良定义.

下证 $T$ 是压缩映射. 设 $\varphi_1,\varphi_2\in{}E$, $x\in{}B(x_0,r)$. 由于 $F(x,\cdot)$ 在包含线段 $[\varphi_2(x),\varphi_1(x)]$ 的开集 $V$ 上连续可微, 由向量值函数的微分中值定理 (积分形式),

$$
F(x,\varphi_1(x))-F(x,\varphi_2(x))=(\int_0^{1}\fr{\pa{}F}{\pa{}y}(x,\varphi_2(x)+t(\varphi_1(x)-\varphi_2(x)))\,\rm{d}t)(\varphi_1(x)-\varphi_2(x)).
$$

因为 $\varphi_1,\varphi_2\in{}E$, 故 $\varphi_2(x)+t(\varphi_1(x)-\varphi_2(x))\in{}B(y_0,\delta)$, 故由 (2),

$$
\lv(T\varphi_1)(x)-(T\varphi_2)(x)\rv=\lv(I-A^{-1}\int_0^{1}\fr{\pa{}F}{\pa{}y}(x,\varphi_2(x)t(\varphi_1(x)-\varphi_2(x)))\,\rm{d}t)(\varphi_1(x)-\varphi_2(x))\rv\le\theta\lv\varphi_1(x)-\varphi_2(x)\rv.
$$

对 $x$ 取最大值, 得到 $\lV{}T\varphi_1-T\varphi_2\rV\le\theta\lV\varphi_1-\varphi_2\rV$, 其中 $0<\theta<1$. 故 $T$ 是 $E$ 上的压缩映射.

$\bq$

(ii) 由闭集的交与连续映射原像, $E$ 关于条件 $\varphi(x_0)=y_0$, $\lv\varphi(x)-y_0\rv\le\delta$ ($\forall{}x$) 是闭集, 故 $E$ 是 Banach 空间 $C(B(x_0,r),\bb{R}^{m})$ 的闭子集, 由**引理 1.4.1 (基本点列与完备性)(iii)**, $E$ 是完备的. 由**定理 1.5.1 (Banach 不动点定理)**, $T$ 在 $E$ 中存在唯一的不动点 $\varphi$, 即 $T\varphi=\varphi$. 于是对一切 $x\in{}B(x_0,r)$,

$$
\varphi(x)-A^{-1}F(x,\varphi(x))=\varphi(x)\,\Rightarrow\,A^{-1}F(x,\varphi(x))=0\,\Rightarrow\,F(x,\varphi(x))=0.
$$

其中, 最后一式用到方阵可逆判据与算子范数, $A^{-1}F=0$ 蕴含 $F=0$, 且 $\varphi(x_0)=y_0$.

取 $U_0=B(x_0,r)\cap{}U$, 则 $U_0$ 是 $x_0$ 在 $U$ 中的邻域, $\varphi|_{U_0}$ 连续, 满足 $F(x,\varphi(x))=0$ ($\forall{}x\in{}U_0$) 且 $\varphi(x_0)=y_0$. 唯一性: 若在 $U_0'\subset{}U$ 上还有连续解 $\psi$, 满足 $F(x,\psi(x))=0$, $\psi(x_0)=y_0$, 则由 $\psi$ 的连续性和 $\psi(x_0)=y_0$, 适当缩小邻域可设 $B(x_0,r)\subset{}U_0\cap{}U_0'$ 且 $\lv\psi(x)-y_0\rv\le\delta$ 对 $x\in{}B(x_0,r)$ 成立, 于是 $\psi|_{B(x_0,r)}\in{}E$ 且 $T\psi=\psi$, 由不动点的唯一性得 $\psi=\varphi$ 于 $B(x_0,r)$, 进而于 $U_0\cap{}U_0'$.

$\bq$

## 1.6-1 (紧度量空间的有限交性质)

设 $A$ 是紧的度量空间, $\{F_\lambda\}$ 是 $A$ 的一族闭子集, 如果 $\{F_\lambda\}$ 中任意有限个 $F_{\lambda_1},\dots,F_{\lambda_n}$ 的交集都不空, 那么 $\bigcap_\lambda{}F_\lambda$ 也不空. 反之, 如果度量空间 $A$ 具有如下性质: 对于 $A$ 中任意的闭子集族 $\{F_\lambda\}$, 从任意有限交集不空可推出 $\bigcap_\lambda{}F_\lambda$ 不空, 那么 $A$ 是紧的度量空间.

### 解答 1.6-1

先证第一句. 用反证法, 假设 $\bigcap_\lambda{}F_\lambda=\emptyset$. 由 De Morgan 律, $\{A\setminus{}F_\lambda\}$ 是 $A$ 的开覆盖: 每个 $A\setminus{}F_\lambda$ 都是开集 (因 $F_\lambda$ 是闭集), 且 $\bigcup_\lambda(A\setminus{}F_\lambda)=A\setminus\bigcap_\lambda{}F_\lambda=A$. 由**定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)**, 紧的度量空间 $A$ 的每个开覆盖都有有限子覆盖, 故存在有限个指标 $\lambda_1,\dots,\lambda_n$ 使

$$
A=\bigcup_{i=1}^{n}(A\setminus{}F_{\lambda_i})=A\setminus\bigcap_{i=1}^{n}F_{\lambda_i},
$$

从而 $\bigcap_{i=1}^{n}F_{\lambda_i}=\emptyset$, 这与 $\{F_\lambda\}$ 的任意有限交集不空矛盾. 故 $\bigcap_\lambda{}F_\lambda\neq\emptyset$.

$\bq$

再证第二句. 设度量空间 $A$ 具有所述有限交性质, 证明 $A$ 是紧的. 由**定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)**, 只须证明 $A$ 是列紧的, 即 $A$ 中任意点列都有收敛子列. 用反证法, 设存在点列 $\{x_n\}\subset{}A$ 没有收敛子列. 令 $F_n=\bar{\{x_k:k\ge{}n\}}$ ($A$ 中从第 $n$ 项起的尾集的闭包). 则每个 $F_n$ 是闭集, 且 $F_1\supset{}F_2\supset\cd$, 故任意有限个 $F_{n_1},\dots,F_{n_m}$ (设 $n=\max\{n_i\}$) 的交 $\bigcap_{i=1}^{m}F_{n_i}=F_n\neq\emptyset$ (因为 $x_n\in{}F_n$). 由有限交性质, $\bigcap_{n=1}^{\infty}F_n\neq\emptyset$. 取 $x\in\bigcap_{n=1}^{\infty}F_n$. 由 $x\in{}F_n=\bar{\{x_k:k\ge{}n\}}$ 及闭包的邻域刻画, 对每个 $n$ 与 $\ep=\fr1m$, 存在 $k_m\ge{}n$ 使 $d(x_{k_m},x)<\fr1m$, 于是取子列 $k_1<{}k_2<\cd$ 即得 $x_{k_m}\to{}x$, 这与 $\{x_n\}$ 没有收敛子列矛盾. 故 $A$ 列紧, 由**定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)**, $A$ 是紧的.

$\bq$

## 1.6-3 ($\bb{R}^{n}$ 有界子集的有限 $\ep$-网)

对 $\bb{R}^{n}$ 的有界子集 $E$ 及数 $\ep>0$, 给出它的一个有限 $\ep$-网.

### 解答 1.6-3

因 $E$ 有界, 故存在 $M>0$ 使 $E\subset[-M,M]^{n}$. 把 $\bb{R}^{n}$ 按平行于坐标轴的方向分割成边长为 $a=\fr{\ep}{\sqrt{n}}$ 的小方体

$$
\{\prod_{i=1}^{n}[k_ia,(k_i+1)a]:\,k_i\in\bb{Z},i=1,\dots,n\}.
$$

由$\bb{R}^{n}$ 中方体的直径与有界集的网格覆盖, 每个小方体的 (外接球的) 直径不超过 $\sqrt{n}\,a=\ep$, 且与 $E$ 相交的小方体只有有限多个 (事实上至多 $(\lfloor\fr{2M}{a}\rfloor+2)^{n}$ 个). 对这有限多个小方体, 每个与 $E$ 相交的方体 $Q_j$ 中取一个点 $x_j\in{}E\cap{}Q_j$, 得到有限集 $\{x_1,\dots,x_N\}$. 对任意 $x\in{}E$, $x$ 属于某个与 $E$ 相交的方体 $Q_j$, 故 $\lv{}x-x_j\rv\le\op{diam}Q_j\le\ep$, 即 $x\in{}U(x_j,\ep)$. 所以 $\{x_1,\dots,x_N\}$ 是 $E$ 的有限 $\ep$-网.

$\bq$

## 1.6-5 (完全有界等价于有限维子空间逼近)

设 $L$ 是赋范线性空间, $A$ 是 $L$ 的有界子集. 证明: $A$ 是完全有界集的充要条件是: 对任何 $\ep>0$, 存在 $L$ 的有限维子空间 $M$, 使 $A$ 中每个点与 $M$ 的距离都小于 $\ep$.

### 解答 1.6-5

先证充分性. 设 $A$ 完全有界. 由**定义 1.6.3 ($\ep$-网与完全有界集)**, 对 $\ep>0$, $A$ 有有限的 $\ep$-网 $\{a_1,\dots,a_N\}\subset{}A$. 令 $M=\op{span}\{a_1,\dots,a_N\}$, 则 $M$ 是 $L$ 的有限维子空间. 对任意 $a\in{}A$, 存在 $a_i$ 使 $\lV{}a-a_i\rV<\ep$, 而 $a_i\in{}M$, 故 $d(a,M)=\inf_{m\in{}M}\lV{}a-m\rV\le\lV{}a-a_i\rV<\ep$. 故 $A$ 中每个点与 $M$ 的距离小于 $\ep$.

$\bq$

再证必要性. 设对任何 $\ep>0$ 存在有限维子空间 $M$, 使 $A$ 中每个点与 $M$ 的距离小于 $\ep$. 给定 $\ep>0$, 取 $M$ 使 $d(a,M)<\fr{\ep}{2}$ 对一切 $a\in{}A$ 成立. 对每个 $a\in{}A$, 由 $d(a,M)<\fr{\ep}{2}$ 可取 $m(a)\in{}M$ 使 $\lV{}a-m(a)\rV<\fr{\ep}{2}$. 因 $A$ 有界且由范数公理(三角不等式), $\lV{}m(a)\rV\le\lV{}m(a)-a\rV+\lV{}a\rV$, 故集合 $\{m(a):a\in{}A\}\subset{}M$ 有界. 由**例 1.6.3 ($\bb{R}^n$ 中有界集完全有界)**, 有限维赋范线性空间 $M$ 中的有界集是完全有界集, 故存在有限集 $\{m_1,\dots,m_N\}\subset{}M$ 使 $\{m(a):a\in{}A\}\subset\bigcup_{i=1}^{N}U(m_i,\ep/2)$. 于是对任意 $a\in{}A$, 存在 $i$ 使 $\lV{}m(a)-m_i\rV<\fr{\ep}{2}$, 故

$$
\lV{}a-m_i\rV\le\lV{}a-m(a)\rV+\lV{}m(a)-m_i\rV<\fr{\ep}{2}+\fr{\ep}{2}=\ep.
$$

所以 $\{m_1,\dots,m_N\}$ 是 $A$ 的有限 $\ep$-网 (由**注 1.6.1 (网中的点不必属于集合本身)**, 网点不必属于 $A$). 由 $\ep$ 的任意性, $A$ 完全有界.

$\bq$

## 1.6-6 (Hölder 空间 $C_\alpha$ 中完全有界集的充分条件)

设 $0<\alpha\le1$. $C_\alpha[a,b]$ 是由在 $[a,b]$ 上满足 Hölder 条件 $\lv{}f(x)-f(x')\rv\le{}M_f\lv{}x-x'\rv^{\alpha}$, 并且 $f(a)=0$ 的函数组成的线性空间, 其范数定义为

$$
\lV{}f\rV=\sup_{x,x'\in[a,b],x\neq{}x'}\fr{\lv{}f(x)-f(x')\rv}{\lv{}x-x'\rv^{\alpha}}.
$$

试写出 $C_\alpha[a,b]$ 中的点集是完全有界集的一些条件.

### 解答 1.6-6

我给出如下的充分条件: 若 $A\subset{}C_\alpha[a,b]$ 满足:

(i) $A$ 在 $C_\alpha[a,b]$ 中有界, 即存在 $M>0$ 使 $\lV{}f\rV\le{}M$ ($\forall{}f\in{}A$) ;

(ii) 对每个 $\ep>0$, 存在 $\delta>0$, 使得

$$
\sup_{f\in{}A}\,\sup_{0<\lv{}x-x'\rv<\delta}\fr{\lv{}f(x)-f(x')\rv}{\lv{}x-x'\rv^{\alpha}}<\ep,
$$

则 $A$ 是完全有界集.

先由 (i) 推出 $A$ 在 $C[a,b]$ 中一致有界且等度连续. 事实上, 对 $f\in{}A$ 与 $x\in[a,b]$, 由 $f(a)=0$ 得 $\lv{}f(x)\rv=\lv{}f(x)-f(a)\rv\le\lV{}f\rV\lv{}x-a\rv^{\alpha}\le{}M(b-a)^{\alpha}$, 故 $A$ 在 $C[a,b]$ 中一致有界; 且 $\lv{}f(x)-f(x')\rv\le\lV{}f\rV\lv{}x-x'\rv^{\alpha}\le{}M\lv{}x-x'\rv^{\alpha}$, 故 $A$ 在 $C[a,b]$ 中等度连续. 由**定理 1.6.5 (Arzelà-Ascoli 定理)**, $A$ 在 $C[a,b]$ 中相对列紧. 由**定理 1.6.3 (Hausdorff 定理)**, 因 $C[a,b]$ 完备, 故其是完全有界的.

下面用 $\ep$-网直接证明 $A$ 在 $C_\alpha[a,b]$ 中完全有界. 给定 $\ep>0$, 由条件 (ii) 取 $\delta>0$ 使

$$
\sup_{f\in{}A}\,\sup_{0<\lv{}x-x'\rv<\delta}\fr{\lv{}f(x)-f(x')\rv}{\lv{}x-x'\rv^{\alpha}}<\fr{\ep}{4}.\tag{1}
$$

取 $[a,b]$ 的一个分划 $a=t_0<{}t_1<\cd<{}t_N=b$, 使网格长 $h=\max_j(t_{j+1}-t_j)<\delta$, 且 $h$ 小到

$$
\fr{\ep{}h^{\alpha}}{\delta^{\alpha}}<\fr{\ep}{4}.\tag{2}
$$

由 (i) 得到的一致有界性, 求值向量集 $\{(f(t_0),\dots,f(t_N)):f\in{}A\}\subset\bb{R}^{N+1}$ 有界, 由**例 1.6.3 ($\bb{R}^n$ 中有界集完全有界)** 它在 $\bb{R}^{N+1}$ (按最大坐标范数) 中完全有界, 故存在有限集 $\{f_1,\dots,f_K\}\subset{}A$ 使: 对每个 $f\in{}A$, 存在 $i$ 满足

$$
\max_{0\le{}j\le{}N}\lv{}f(t_j)-f_i(t_j)\rv<\fr{\ep\delta^{\alpha}}{8}.\tag{3}
$$

下证 $\{f_1,\dots,f_K\}$ 是 $A$ 在 $C_\alpha[a,b]$ 中的有限 $\ep$-网. 任取 $f\in{}A$, 取 $i$ 使 (3) 成立, 对任意 $x\neq{}x'\in[a,b]$ 估计 $\fr{\lv(f-f_i)(x)-(f-f_i)(x')\rv}{\lv{}x-x'\rv^{\alpha}}$.

若 $\lv{}x-x'\rv<\delta$, 则由 (1) 分别用于 $f$ 与 $f_i$ (均属于 $A$):

$$
\lv(f-f_i)(x)-(f-f_i)(x')\rv\le\lv{}f(x)-f(x')\rv+\lv{}f_i(x)-f_i(x')\rv<\fr{\ep}{4}\lv{}x-x'\rv^{\alpha}+\fr{\ep}{4}\lv{}x-x'\rv^{\alpha}=\fr{\ep}{2}\lv{}x-x'\rv^{\alpha}.
$$

若 $\lv{}x-x'\rv\ge\delta$, 先估计 $\lv(f-f_i)(z)\rv$ ($z\in[a,b]$). 设 $z\in[t_j,t_{j+1}]$, 则 $\lv{}z-t_j\rv\le{}h<\delta$, 由 (1) 得 $\lv{}f(z)-f(t_j)\rv<\fr{\ep}{4}\lv{}z-t_j\rv^{\alpha}\le\fr{\ep}{4}h^{\alpha}$, 同理 $\lv{}f_i(z)-f_i(t_j)\rv<\fr{\ep}{4}h^{\alpha}$; 再由 (3) 得 $\lv{}f(t_j)-f_i(t_j)\rv<\fr{\ep\delta^{\alpha}}{8}$. 故

$$
\lv(f-f_i)(z)\rv\le\lv{}f(z)-f(t_j)\rv+\lv{}f(t_j)-f_i(t_j)\rv+\lv{}f_i(t_j)-f_i(z)\rv<\fr{\ep}{2}h^{\alpha}+\fr{\ep\delta^{\alpha}}{8}.
$$

于是由 (2),

$$
\fr{\lv(f-f_i)(x)-(f-f_i)(x')\rv}{\lv{}x-x'\rv^{\alpha}}\le\fr{\lv(f-f_i)(x)\rv+\lv(f-f_i)(x')\rv}{\delta^{\alpha}}\le\fr{2(\fr{\ep}{2}h^{\alpha}+\fr{\ep\delta^{\alpha}}{8})}{\delta^{\alpha}}=\fr{\ep{}h^{\alpha}}{\delta^{\alpha}}+\fr{\ep}{4}<\fr{\ep}{2}.
$$

综合两情形, $\lV{}f-f_i\rV_{C_\alpha[a,b]}<\ep$, 故 $\{f_1,\dots,f_K\}$ 是 $A$ 的有限 $\ep$-网. 由 $\ep$ 的任意性, $A$ 完全有界.

$\bq$

## 1.6-7 (Kolmogorov-Riesz-Fréchet 定理的必要性)

证明**定理 1.6.7 (Kolmogorov-Riesz-Fréchet 定理)** 中的必要性, 即若 $A\subset{}L^{p}(\bb{R})$ ($1\le{}p<\infty$) 是完全有界集, 则:

(i) $A$ 是有界集;

(ii) 对每个 $\ep>0$, 存在 $M>0$, 使得 $\int_{\{\lv{}x\rv>M\}}\lv{}f(x)\rv^{p}\,\rm{d}m<\ep^{p}$, $\forall{}f\in{}A$;

(iii) 对每个 $\ep>0$, 存在 $\delta>0$, 使得 $\lV{}f(x+h)-f(x)\rV_{p}\le\ep$, $\forall{}f\in{}A$, $\forall\lv{}h\rv<\delta$.

### 解答 1.6-7

先证 (i). 由**定理 1.6.3 (Hausdorff 定理)**, $L^{p}(\bb{R})$ 完备且 $A$ 完全有界, 故 $A$ 相对列紧; 由**推论 1.6.1 (相对列紧集可分且有界)**, 相对列紧集是有界的, 故 $A$ 有界.

$\bq$

再证 (ii). 由**定义 1.6.3 ($\ep$-网与完全有界集)**, $A$ 完全有界, 故对给定的 $\ep>0$, $A$ 有有限的 $\fr{\ep}{2}$-网 $\{f_1,\dots,f_N\}\subset{}A$. 由$L^{p}$ 函数的积分尾项趋于零 (胎紧性), 每个 $f_i\in{}L^{p}(\bb{R})$ 满足 $\int_{\{\lv{}x\rv>M\}}\lv{}f_i(x)\rv^{p}\,\rm{d}m\to0$ ($M\to\infty$), 故存在 $M>0$ 使对一切 $i$ 有

$$
(\int_{\{\lv{}x\rv>M\}}\lv{}f_i(x)\rv^{p}\,\rm{d}m)^{1/p}<\fr{\ep}{2}.
$$

对任意 $f\in{}A$, 存在 $i$ 使 $\lV{}f-f_i\rV_{p}<\fr{\ep}{2}$. 由 Minkowski 不等式,

$$
(\int_{\{\lv{}x\rv>M\}}\lv{}f(x)\rv^{p}\,\rm{d}m)^{1/p}\le(\int_{\{\lv{}x\rv>M\}}\lv{}f(x)-f_i(x)\rv^{p}\,\rm{d}m)^{1/p}+(\int_{\{\lv{}x\rv>M\}}\lv{}f_i(x)\rv^{p}\,\rm{d}m)^{1/p}\le\lV{}f-f_i\rV_{p}+\fr{\ep}{2}<\ep.
$$

于是 $\int_{\{\lv{}x\rv>M\}}\lv{}f(x)\rv^{p}\,\rm{d}m<\ep^{p}$ ($\forall{}f\in{}A$), (ii) 得证.

$\bq$

最后证 (iii). 对给定的 $\ep>0$, 由**定义 1.6.3 ($\ep$-网与完全有界集)**, $A$ 有有限的 $\fr{\ep}{3}$-网 $\{f_1,\dots,f_N\}\subset{}A$. 由**习题 1.4-15 (平均连续性)**, 每个 $f_i$ 满足 $\lV{}f_i(x+h)-f_i(x)\rV_{p}\to0$ ($h\to0$), 故存在 $\delta>0$ 使 $\lv{}h\rv<\delta$ 时对一切 $i$ 有 $\lV{}f_i(x+h)-f_i(x)\rV_{p}<\fr{\ep}{3}$. 对任意 $f\in{}A$, 存在 $i$ 使 $\lV{}f-f_i\rV_{p}<\fr{\ep}{3}$; 由$L^{p}$ 范数的平移不变性和 Minkowski 不等式,

$$
\lV{}f(x+h)-f(x)\rV_{p}\le\lV{}f(x+h)-f_i(x+h)\rV_{p}+\lV{}f_i(x+h)-f_i(x)\rV_{p}+\lV{}f_i(x)-f(x)\rV_{p}<\fr{\ep}{3}+\fr{\ep}{3}+\fr{\ep}{3}=\ep
$$

对一切 $\lv{}h\rv<\delta$ 成立. 故 (iii) 得证. 综上, 必要性成立.

$\bq$

## 1.6-8 ($C_0(\bb{R})$ 中相对列紧的充要条件)

设

$$
C_0(\bb{R})=\{f:\,f\;\text{在}\;\bb{R}\;\text{上连续且}\;\lim_{\lv{}x\rv\to\infty}f(x)=0\}
$$

按范数 $\lV{}f\rV=\sup_{x\in\bb{R}}\lv{}f(x)\rv$ 构成 Banach 空间. 证明 $A\subset{}C_0(\bb{R})$ 是相对列紧集的充要条件是 $A$ 有界, 等度连续, 且对任意 $\ep>0$ 存在 $N>0$, 使得 $\lv{}f(x)\rv\le\ep$ ($\forall\lv{}x\rv>N$, $f\in{}A$).

### 解答 1.6-8

先证必要性. 设 $A\subset{}C_0(\bb{R})$ 相对列紧. 由**定理 1.6.3 (Hausdorff 定理)** ($C_0(\bb{R})$ 完备), $A$ 完全有界, 故由**推论 1.6.1 (相对列紧集可分且有界)**, $A$ 有界.

由**定义 1.6.3 ($\ep$-网与完全有界集)**, 对 $\ep>0$, $A$ 有有限的 $\fr{\ep}{2}$-网 $\{f_1,\dots,f_N\}\subset{}A$. 每个 $f_i\in{}C_0(\bb{R})$ 连续且 $\lim_{\lv{}x\rv\to\infty}f_i(x)=0$, 故存在 $M_i>0$ 使 $\lv{}f_i(x)\rv<\fr{\ep}{2}$ 当 $\lv{}x\rv>M_i$. 令 $M=\max_iM_i$, 则 $\lv{}f_i(x)\rv<\fr{\ep}{2}$ 对 $\lv{}x\rv>M$ 及一切 $i$ 成立. 对任意 $f\in{}A$, 存在 $i$ 使 $\lV{}f-f_i\rV<\fr{\ep}{2}$, 于是当 $\lv{}x\rv>M$ 时

$$
\lv{}f(x)\rv\le\lv{}f(x)-f_i(x)\rv+\lv{}f_i(x)\rv<\fr{\ep}{2}+\fr{\ep}{2}=\ep.
$$

故对任意 $\ep>0$ 存在 $N=M$ 使 $\lv{}f(x)\rv\le\ep$ ($\forall\lv{}x\rv>N$, $f\in{}A$).

再证 $A$ 等度连续. 由$C_{0}(\bb{R})$ 函数在 $\bb{R}$ 上一致连续, 每个 $f_i\in{}C_0(\bb{R})$ 在 $\bb{R}$ 上一致连续, 故存在 $\delta>0$ 使 $\lv{}x-x'\rv<\delta$ 时 $\lv{}f_i(x)-f_i(x')\rv<\fr{\ep}{3}$ 对一切 $i$ 成立. 对任意 $f\in{}A$, 存在 $i$ 使 $\lV{}f-f_i\rV<\fr{\ep}{3}$, 故 $\lv{}x-x'\rv<\delta$ 时

$$
\lv{}f(x)-f(x')\rv\le\lv{}f(x)-f_i(x)\rv+\lv{}f_i(x)-f_i(x')\rv+\lv{}f_i(x')-f(x')\rv<\fr{\ep}{3}+\fr{\ep}{3}+\fr{\ep}{3}=\ep.
$$

故 $A$ 等度连续. 必要性得证.

$\bq$

再证充分性. 设 $A$ 有界, 等度连续, 且对任意 $\ep>0$ 存在 $N$ 使 $\lv{}f(x)\rv\le\ep$ 对 $\lv{}x\rv>N$, $f\in{}A$. 证明 $A$ 完全有界, 再由**定理 1.6.3 (Hausdorff 定理)** ($C_0(\bb{R})$ 完备) 得 $A$ 相对列紧.

给定 $\ep>0$, 由假设取 $N>0$ 使 $\lv{}f(x)\rv\le\fr{\ep}{3}$ 对 $\lv{}x\rv>N$, $f\in{}A$. 在紧区间 $[-N,N]$ 上, $A$ 作为 $C[-N,N]$ 的子集有界且等度连续, 由**定理 1.6.5 (Arzelà-Ascoli 定理)**, $A|_{[-N,N]}$ 在 $C[-N,N]$ 中相对列紧, 从而是完全有界的, 故存在有限个函数 $g_1,\dots,g_K$ 使: 对每个 $f\in{}A|_{[-N,N]}$, 存在 $k$ 满足

$$
\max_{\lv{}x\rv\le{}N}\lv{}f(x)-g_k(x)\rv<\fr{\ep}{3}.
$$

把每个 $g_k$ 线性延拓为 $\tilde{g}_k\in{}C_0(\bb{R})$: $\tilde{g}_k=g_k$ 于 $[-N,N]$, 在 $[N,N+1]$ 与 $[-N-1,-N]$ 上从 $g_k(\pm{}N)$ 线性过渡到 $0$, 在 $\lv{}x\rv\ge{}N+1$ 上取 $0$. 则 $\{\tilde{g}_1,\dots,\tilde{g}_K\}\subset{}C_0(\bb{R})$. 当 $\lv{}x\rv\le{}N$ 时 $\lv{}f(x)-\tilde{g}_k(x)\rv=\lv{}f(x)-g_k(x)\rv<\fr{\ep}{3}$; 当 $\lv{}x\rv>N$ 时 $\lv{}f(x)\rv\le\fr{\ep}{3}$, 且 $\lv\tilde{g}_k(x)\rv\le\max\{\lv{}g_k(N)\rv,\lv{}g_k(-N)\rv\}$, 而 $\lv{}g_k(\pm{}N)\rv\le\lv{}f(\pm{}N)-g_k(\pm{}N)\rv+\lv{}f(\pm{}N)\rv<\fr{\ep}{3}+\fr{\ep}{3}=\fr{2\ep}{3}$, 故 $\lv{}f(x)-\tilde{g}_k(x)\rv\le\lv{}f(x)\rv+\lv\tilde{g}_k(x)\rv<\fr{\ep}{3}+\fr{2\ep}{3}=\ep$. 于是 $\lV{}f-\tilde{g}_k\rV<\ep$, 故 $\{\tilde{g}_1,\dots,\tilde{g}_K\}$ 是 $A$ 的有限 $\ep$-网. 由 $\ep$ 的任意性, $A$ 完全有界, 从而相对列紧.

$\bq$

## 1.6-9 (相对列紧集的凸包仍相对列紧)

设 $X$ 是 Banach 空间, $A$ 是 $X$ 中的相对列紧集, 证明它的凸包 $\op{co}(A)$ 也是相对列紧集.

### 解答 1.6-9

因 $X$ 完备且 $A$ 相对列紧, 由**定理 1.6.3 (Hausdorff 定理)**, $A$ 完全有界. 故对 $\ep>0$, $A$ 有有限的 $\ep$-网 $\{a_1,\dots,a_N\}\subset{}A$.

下证 $\op{co}(A)\subset\op{co}\{a_1,\dots,a_N\}+B(0,\ep)$. 由凸包, 任取 $z\in\op{co}(A)$, 则存在 $x_1,\dots,x_m\in{}A$ 与非负实数 $\lambda_1,\dots,\lambda_m$ ($\sum_{j=1}^{m}\lambda_j=1$) 使 $z=\sum_{j=1}^{m}\lambda_jx_j$. 对每个 $j$, 由 $\{a_1,\dots,a_N\}$ 是 $A$ 的 $\ep$-网, 存在 $i_j\in\{1,\dots,N\}$ 使 $\lV{}x_j-a_{i_j}\rV<\ep$. 于是

$$
z=\sum_{j=1}^{m}\lambda_ja_{i_j}+\sum_{j=1}^{m}\lambda_j(x_j-a_{i_j}),
$$

其中 $\sum_{j=1}^{m}\lambda_ja_{i_j}\in\op{co}\{a_1,\dots,a_N\}$, 且由范数公理(三角不等式),

$$
\lV\sum_{j=1}^{m}\lambda_j(x_j-a_{i_j})\rV\le\sum_{j=1}^{m}\lambda_j\lV{}x_j-a_{i_j}\rV<\sum_{j=1}^{m}\lambda_j\ep=\ep.
$$

故 $z\in\op{co}\{a_1,\dots,a_N\}+B(0,\ep)$.

记 $K=\op{co}\{a_1,\dots,a_N\}=\{\sum_{i=1}^{N}\lambda_ia_i:\lambda_i\ge0,\sum_{i=1}^{N}\lambda_i=1\}$. 由单 (纯) 形, 它是 $\bb{R}^{N}$ 中的单形 $\Delta_{N-1}=\{\lambda_i\ge0,\sum\lambda_i=1\}$ 在连续映射 $(\lambda_1,\dots,\lambda_N)\mapsto\sum\lambda_ia_i$ 下的像, 故 $K$ 是紧集, 由**例 1.6.3 ($\bb{R}^n$ 中有界集完全有界)** 知 $K$ 完全有界, 故对 $\ep>0$, $K$ 有有限的 $\ep$-网 $\{y_1,\dots,y_M\}\subset{}K$. 于是对任意 $z\in\op{co}(A)$, 存在 $u\in{}K$ 使 $\lV{}z-u\rV<\ep$, 且存在 $l$ 使 $\lV{}u-y_l\rV<\ep$, 故 $\lV{}z-y_l\rV<2\ep$. 所以 $\{y_1,\dots,y_M\}$ 是 $\op{co}(A)$ 的有限 $2\ep$-网. 由 $\ep$ 的任意性, $\op{co}(A)$ 完全有界, 再由**定理 1.6.3 (Hausdorff 定理)** ($X$ 完备) 得 $\op{co}(A)$ 相对列紧.

$\bq$

## 1.6-10 (Grothendieck 定理)

设 $X$ 是 Banach 空间, $K$ 是 $X$ 中的相对列紧集. 证明存在 $X$ 中的点列 $\{x_n\}$, 使得 $\lim_{n\to\infty}x_n=0$, 且

$$
K\subset\{\sum_{n=1}^{\infty}a_nx_n:\,\sum_{n=1}^{\infty}\lv{}a_n\rv\le1\}.
$$

### 解答 1.6-10

因 $K$ 相对列紧, 由**定理 1.6.3 (Hausdorff 定理)** ($X$ 完备) $K$ 完全有界, 故由**定义 1.6.3 ($\ep$-网与完全有界集)**, 对每个 $n$, $K$ 有有限的 $\fr{1}{n}$-网, 记作 $\{y_{n,1},\dots,y_{n,m_n}\}\subset{}K$. 令

$$
B=\bigcup_{n=1}^{\infty}\{y_{n,1},\dots,y_{n,m_n}\},
$$

则 $B$ 是可数集, 且 $B$ 在 $K$ 中稠密 (因 $B$ 以任意精度逼近 $K$ 中每个点). 把 $B$ 依序排列成点列 $\{z_1,z_2,\dots\}$, 使先排 $\fr{1}{n}$-网, 再排 $\fr{1}{n+1}$-网... 由于后加入的点属于更细的网, 与已有点的距离至多约 $\fr{1}{n}+\fr{1}{n-1}$, 故可排得相邻点距离递减且满足

$$
\lV{}z_k-z_{k-1}\rV\to0,\quad\sum_{k=2}^{\infty}\lV{}z_k-z_{k-1}\rV<\infty.\tag{1}
$$

若有必要, 在每层网间插入更细的有限点使 (1) 成立, 这不改变 $B$ 的稠密性. 因 $B$ 在 $K$ 中稠密, 故 $B$ 在 $\bar{K}$ 中稠密, 于是

$$
\bar{K}\subset\bar{B}\subset\bar{\op{co}}(B)=\bar{\op{co}}\{z_k\}.\tag{2}
$$

定义点列 $\{x_n\}$:

$$
x_1=z_1,\quad{}x_n=z_n-z_{n-1}\,(n\ge2).
$$

由 (1), $\lV{}x_n\rV=\lV{}z_n-z_{n-1}\rV\to0$, 故 $\lim_{n\to\infty}x_n=0$; 且 $\sum_{n=1}^{\infty}\lV{}x_n\rV\le\lV{}z_1\rV+\sum_{n=2}^{\infty}\lV{}z_n-z_{n-1}\rV<\infty$, 即 $\{x_n\}$ 绝对可和.

下面证明 $K\subset\bar{\op{co}}\{\pm{}x_n\}$. 任取 $w\in\bar{K}$, 由 (2), 存在 $w^{(m)}\in\op{co}\{z_k\}$ 使 $w^{(m)}\to{}w$. 每个 $w^{(m)}$ 形如有限凸组合 $w^{(m)}=\sum_{k=1}^{p_m}\lambda_k^{(m)}z_k$, 其中 $\lambda_k^{(m)}\ge0$, $\sum_k\lambda_k^{(m)}=1$. 由于 $z_k=\sum_{i=1}^{k}x_i$ (望远镜求和), 故

$$
w^{(m)}=\sum_{k=1}^{p_m}\lambda_k^{(m)}\sum_{i=1}^{k}x_i=\sum_{i=1}^{p_m}(\sum_{k=i}^{p_m}\lambda_k^{(m)})x_i.
$$

记 $c_i^{(m)}=\sum_{k=i}^{p_m}\lambda_k^{(m)}$, 则 $0\le{}c_i^{(m)}\le\sum_k\lambda_k^{(m)}=1$, 故 $c_i^{(m)}\in[0,1]$. 于是每个 $w^{(m)}$ 是 $\{\pm{}x_i\}$ 的有限凸组合 (系数在 $[-1,1]$ 内), 即

$$
w^{(m)}\in\op{co}\{\pm{}x_1,\dots,\pm{}x_{p_m}\}\subset\bar{\op{co}}\{\pm{}x_n\}.
$$

因 $w^{(m)}\to{}w$ 且 $\bar{\op{co}}\{\pm{}x_n\}$ 是闭集, 故 $w\in\bar{\op{co}}\{\pm{}x_n\}$. 所以 $\bar{K}\subset\bar{\op{co}}\{\pm{}x_n\}$, 特别地 $K\subset\bar{\op{co}}\{\pm{}x_n\}$.

最后说明 $\bar{\op{co}}\{\pm{}x_n\}=\{\sum_{n=1}^{\infty}a_nx_n:\,\lv{}a_n\rv\le1\}$. 一方面, $\{\pm{}x_n\}$ 的每个有限凸组合 $\sum\ep_i\lambda_ix_i$ ($\lambda_i\ge0,\sum\lambda_i=1,\ep_i\in\{\pm1\}$) 满足 $\lv\ep_i\lambda_i\rv\le1$, 且由绝对收敛级数必收敛, $\sum\lV{}x_n\rV<\infty$ 保证级数绝对收敛, 故 $\bar{\op{co}}\{\pm{}x_n\}\subset\{\sum{}a_nx_n:\lv{}a_n\rv\le1\}$. 另一方面, $\{\sum{}a_nx_n:\lv{}a_n\rv\le1\}$ 是闭集 (若 $u^{(m)}=\sum{}a_n^{(m)}x_n\to{}u$, $\lv{}a_n^{(m)}\rv\le1$, 则由对角抽取与有界数列的收敛子列可选取子列 $m_k$ 使对每个 $n$, $a_n^{(m_k)}\to{}a_n$ ($\lv{}a_n\rv\le1$); 再由绝对收敛级数必收敛(级数被 $\sum\lV{}x_n\rV$ 一致控制) 逐项取极限得 $u=\sum{}a_nx_n$), 且含 $\{\pm{}x_n\}$ 的凸包, 故 $\bar{\op{co}}\{\pm{}x_n\}\supset\{\sum{}a_nx_n:\lv{}a_n\rv\le1\}$. 两方向合起来得等号. 于是

$$
K\subset\bar{\op{co}}\{\pm{}x_n\}=\{\sum_{n=1}^{\infty}a_nx_n:\,\lv{}a_n\rv\le1,n=1,2,\dots\},\quad\lim_{n\to\infty}x_n=0.
$$

$\bq$

## 1.6-11 ($L^1$ 单位球上的线性泛函与上确界不可达)

设 $B_1=\{f\in{}L^{1}[a,b]:\,\lV{}f\rV_1\le1\}$ 是实 $L^{1}[a,b]$ 的闭单位球, $g\in{}L^{\infty}[a,b]$ 是实值函数. 对 $f\in{}B_1$, 定义 $F_g(f)=\int_a^{b}fg\,\rm{d}m$. 证明 $F_g$ 在 $B_1$ 上是连续的, 并且

$$
\sup_{f\in{}B_1}F_g(f)=\lV{}g\rV_{\infty};
$$

又说明当 $g(x)=x-a$ 时, $\sup$ 不能达到.

### 解答 1.6-11

先证 $F_g$ 连续. 对 $f,h\in{}B_1$, 由$L^{\infty}$ 范数的定义 ($\lv{}g\rv\le\lV{}g\rV_{\infty}$ a.e.) 与 $L^{1}$-范数定义,

$$
\lv{}F_g(f)-F_g(h)\rv=\lv\int_a^{b}(f-h)g\,\rm{d}m\rv\le\int_a^{b}\lv{}f-h\rv\lv{}g\rv\,\rm{d}m\le\lV{}g\rV_{\infty}\int_a^{b}\lv{}f-h\rv\,\rm{d}m=\lV{}g\rV_{\infty}\lV{}f-h\rV_1.
$$

由于 $\lV{}g\rV_\infty$ 与 $f$, $h$ 无关, 故认为是常数. 即 $F_g$ 是 $B_1$ 上的 Lipschitz 映射, 从而是连续的.

$\bq$

再证 $\sup_{f\in{}B_1}F_g(f)=\lV{}g\rV_{\infty}$. 先看上界: 对任意 $f\in{}B_1$, 同样有

$$
F_g(f)=\int_a^{b}fg\,\rm{d}m\le\int_a^{b}\lv{}f\rv\lv{}g\rv\,\rm{d}m\le\lV{}g\rV_{\infty}\lV{}f\rV_1\le\lV{}g\rV_{\infty},
$$

故 $\sup_{f\in{}B_1}F_g(f)\le\lV{}g\rV_{\infty}$.

再看下界. 对 $\ep>0$, 因 $\lV{}g\rV_{\infty}$ 是 $g$ 的本质上确界, 集合 $E_\ep=\{x\in[a,b]:\,\lv{}g(x)\rv>\lV{}g\rV_{\infty}-\ep\}$ 具有正测度 $m(E_\ep)>0$. 取

$$
f_\ep(x)=\fr{\op{sign}(g(x))}{m(E_\ep)}\chi_{E_\ep}(x),
$$

其中 $\op{sign}(g)$ 是 $g$ 的符号函数 (可测). 则 $\lV{}f_\ep\rV_1=\int_{E_\ep}\fr{\lv\op{sign}(g)\rv}{m(E_\ep)}\,\rm{d}m=\fr{m(E_\ep)}{m(E_\ep)}=1$, 故 $f_\ep\in{}B_1$. 于是

$$
F_g(f_\ep)=\int_{E_\ep}\fr{g(x)\op{sign}(g(x))}{m(E_\ep)}\,\rm{d}m=\fr{1}{m(E_\ep)}\int_{E_\ep}\lv{}g(x)\rv\,\rm{d}m\ge\fr{(\lV{}g\rV_{\infty}-\ep)\,m(E_\ep)}{m(E_\ep)}=\lV{}g\rV_{\infty}-\ep.
$$

故对任意 $\ep>0$ 有 $\sup_{f\in{}B_1}F_g(f)\ge\lV{}g\rV_{\infty}-\ep$, 令 $\ep\to0$ 得 $\sup_{f\in{}B_1}F_g(f)\ge\lV{}g\rV_{\infty}$. 综合上下界, $\sup_{f\in{}B_1}F_g(f)=\lV{}g\rV_{\infty}$.

$\bq$

最后说明 $g(x)=x-a$ 时 $\sup$ 不能达到. 此时 $\lV{}g\rV_{\infty}=b-a$. 若存在 $f\in{}B_1$ 使 $F_g(f)=\lV{}g\rV_{\infty}=b-a$, 则由 $x-a\le{}b-a$ 对一切 $x\in[a,b]$ 成立,

$$
b-a=F_g(f)=\int_a^{b}(x-a)f\,\rm{d}m\le\int_a^{b}(b-a)\lv{}f\rv\,\rm{d}m=(b-a)\lV{}f\rV_1\le{}b-a.
$$

上式必须处处取等号, 特别地 $\lV{}f\rV_1=1$ 且 $\int_a^{b}(x-a)f\,\rm{d}m=\int_a^{b}(b-a)\lv{}f\rv\,\rm{d}m$. 由 $x-a<{}b-a$ 在除点 $b$ 外的一切点成立, 被积函数 $(b-a)\lv{}f\rv-(x-a)f\ge0$ 但积分为 $0$, 由非负可测函数积分为零则几乎处处为零, 最后这个等式迫使 $f$ 几乎处处为零 ($f\neq0$ 的点只能落在单点集 $\{b\}$ 上, 其测度为 $0$), 这与 $\lV{}f\rV_1=1$ 矛盾. 故不存在 $f\in{}B_1$ 使 $F_g(f)=\lV{}g\rV_{\infty}$, 即 $\sup$ 不能达到.

$\bq$

> 直观理解 $\sup$ 不能达到的原因是, 一次函数 $x-a$ 取到上确界当且仅当 $x=b$, 而单点集测度为 $0$, 因此其本性上确界必然达不到 $b-a$.

## 1.6-12 (定理 1.6.9 的证明)

证明**定理 1.6.9 (紧度量空间上的性质)**. 即设 $X$ 是紧的度量空间, 证明:

(i) $X$ 上的连续函数是一致连续的;

(ii) $C(X)$ 按范数 $\lV{}f\rV=\max_{x\in{}X}\lv{}f(x)\rv$ 构成 Banach 空间;

(iii) $A\subset{}C(X)$ 是相对列紧集当且仅当 $A$ 是有界的且等度连续的.

### 解答 1.6-12

先证 (i). 设 $f\in{}C(X)$, $\ep>0$. 由 $f$ 的连续性, 对每个 $x\in{}X$ 存在 $\delta_x>0$, 使得 $d(x,x')<\delta_x$ 蕴含 $\lv{}f(x)-f(x')\rv<\fr{\ep}{2}$. 开球族 $\{U(x,\fr{\delta_x}{2}):x\in{}X\}$ 覆盖紧空间 $X$, 由**定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)** 它有有限子覆盖 $\{U(x_i,\fr{\delta_{x_i}}{2})\}_{i=1}^{m}$. 令 $\delta=\min_i\fr{\delta_{x_i}}{2}>0$. 若 $d(x,x')<\delta$, 取 $i$ 使 $x\in{}U(x_i,\fr{\delta_{x_i}}{2})$, 则 $d(x,x_i)<\fr{\delta_{x_i}}{2}<\delta_{x_i}$, 故 $\lv{}f(x)-f(x_i)\rv<\fr{\ep}{2}$; 且 $d(x',x_i)\le{}d(x',x)+d(x,x_i)<\delta+\fr{\delta_{x_i}}{2}\le\fr{\delta_{x_i}}{2}+\fr{\delta_{x_i}}{2}=\delta_{x_i}$, 故 $\lv{}f(x')-f(x_i)\rv<\fr{\ep}{2}$. 于是 $\lv{}f(x)-f(x')\rv<\ep$. 所以 $f$ 一致连续, (i) 得证.

$\bq$

再证 (ii). 由**推论 1.6.3 (连续函数达到上下确界)**, 连续函数在紧空间上达到上确界, 故 $\lV{}f\rV=\max_{x\in{}X}\lv{}f(x)\rv$ 良定义, 且由范数公理, 它满足范数公理 (非负性, 齐次性, 三角不等式), 故 $C(X)$ 是赋范线性空间. 证其完备: 设 $\{f_n\}\subset{}C(X)$ 是 Cauchy 列, 则对每个 $x\in{}X$, $\lv{}f_n(x)-f_m(x)\rv\le\lV{}f_n-f_m\rV\to0$, 故 $\{f_n(x)\}$ 是 $\bb{R}$ 中的 Cauchy 列, 由实数系完备而收敛, 记 $f(x)=\lim_nf_n(x)$. 对 $\ep>0$, 取 $N$ 使 $\lV{}f_n-f_m\rV<\ep$ ($n,m\ge{}N$), 则对一切 $x$ 与 $m\ge{}N$, $\lv{}f_n(x)-f_m(x)\rv<\ep$, 令 $m\to\infty$ 得 $\lv{}f_n(x)-f(x)\rv\le\ep$ ($\forall{}x$), 故 $\lV{}f_n-f\rV\le\ep$, 即 $f_n\to{}f$ 于 $C(X)$ 范数. 又由一致收敛极限保持连续性: 对 $\ep>0$ 取 $n$ 使 $\lV{}f_n-f\rV<\fr{\ep}{3}$, 由 $f_n$ 连续取 $\delta$ 使 $d(x,y)<\delta$ 蕴含 $\lv{}f_n(x)-f_n(y)\rv<\fr{\ep}{3}$, 则 $\lv{}f(x)-f(y)\rv\le\lv{}f(x)-f_n(x)\rv+\lv{}f_n(x)-f_n(y)\rv+\lv{}f_n(y)-f(y)\rv<\ep$, 故 $f$ 连续, $f\in{}C(X)$. 于是 Cauchy 列收敛, $C(X)$ 完备, 是 Banach 空间, (ii) 得证.

$\bq$

最后证 (iii). 先证充分性: 设 $A$ 有界且等度连续, 证明 $A$ 相对列紧. 因 $X$ 紧, 由紧度量空间的性质, $X$ 完备且完全有界; 由 (ii), $C(X)$ 完备. 故由**定理 1.6.3 (Hausdorff 定理)**, 只须证 $A$ 完全有界. 给定 $\ep>0$, 由 $A$ 等度连续, 存在 $\delta>0$ 使 $d(x,y)<\delta$ 蕴含 $\lv{}f(x)-f(y)\rv<\fr{\ep}{3}$ ($\forall{}f\in{}A$). 因 $X$ 完全有界, $X$ 有有限的 $\delta$-网 $\{x_1,\dots,x_N\}\subset{}X$. 考虑求值映射 $\Phi:A\to\bb{R}^{N}$, $\Phi(f)=(f(x_1),\dots,f(x_N))$. 因 $A$ 有界, $\Phi(A)$ 在 $\bb{R}^{N}$ 中有界, 由**例 1.6.3 ($\bb{R}^n$ 中有界集完全有界)** 它完全有界, 故有有限的 $\fr{\ep}{3}$-网, 即存在有限个 $f_1,\dots,f_K\in{}A$ 使: 对每个 $f\in{}A$ 存在 $i$ 满足 $\max_j\lv{}f(x_j)-f_i(x_j)\rv<\fr{\ep}{3}$. 对任意 $x\in{}X$, $x$ 落在某个 $x_j$ 的 $\delta$-邻域内, 故 $d(x,x_j)<\delta$, 由等度连续性 $\lv{}f(x)-f(x_j)\rv<\fr{\ep}{3}$, $\lv{}f_i(x)-f_i(x_j)\rv<\fr{\ep}{3}$, 于是

$$
\lv{}f(x)-f_i(x)\rv\le\lv{}f(x)-f(x_j)\rv+\lv{}f(x_j)-f_i(x_j)\rv+\lv{}f_i(x_j)-f_i(x)\rv<\ep.
$$

对 $x$ 取上确界得 $\lV{}f-f_i\rV<\ep$, 故 $\{f_1,\dots,f_K\}$ 是 $A$ 的有限 $\ep$-网. 故 $A$ 完全有界, 由**定理 1.6.3 (Hausdorff 定理)** 得 $A$ 相对列紧.

$\bq$

再证必要性: 设 $A$ 相对列紧. 由**定理 1.6.3 (Hausdorff 定理)** ($C(X)$ 完备), $A$ 完全有界, 由**推论 1.6.1 (相对列紧集可分且有界)** 得 $A$ 有界. 证等度连续: 对 $\ep>0$, 由 $A$ 完全有界, $A$ 有有限的 $\fr{\ep}{3}$-网 $\{f_1,\dots,f_N\}$. 由 (i), 每个 $f_i$ 一致连续, 故存在 $\delta>0$ 使 $d(x,y)<\delta$ 蕴含 $\lv{}f_i(x)-f_i(y)\rv<\fr{\ep}{3}$ ($\forall{}i$). 对任意 $f\in{}A$, 存在 $i$ 使 $\lV{}f-f_i\rV<\fr{\ep}{3}$, 故 $d(x,y)<\delta$ 时

$$
\lv{}f(x)-f(y)\rv\le\lv{}f(x)-f_i(x)\rv+\lv{}f_i(x)-f_i(y)\rv+\lv{}f_i(y)-f(y)\rv<\ep.
$$

故 $A$ 等度连续. 必要性得证. 综上, (iii) 成立.

$\bq$

## 1.6-16 (紧度量空间上连续映射一致连续)

设 $X$ 是紧的度量空间, $f:X\to{}Y$ 是度量空间之间的连续映射. 证明 $f$ 是一致连续的.

### 解答 1.6-16

设 $\ep>0$. 由 $f$ 的连续性, 对每个 $x\in{}X$ 存在 $\delta_x>0$, 使得 $d_X(x,x')<\delta_x$ 蕴含 $d_Y(f(x),f(x'))<\fr{\ep}{2}$. 开球族 $\{U(x,\fr{\delta_x}{2}):x\in{}X\}$ 覆盖紧空间 $X$, 由**定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)** 它有有限子覆盖 $\{U(x_i,\fr{\delta_{x_i}}{2})\}_{i=1}^{m}$. 令 $\delta=\min_i\fr{\delta_{x_i}}{2}>0$. 若 $d_X(x,x')<\delta$, 取 $i$ 使 $x\in{}U(x_i,\fr{\delta_{x_i}}{2})$, 则 $d_X(x,x_i)<\fr{\delta_{x_i}}{2}<\delta_{x_i}$, 故 $d_Y(f(x),f(x_i))<\fr{\ep}{2}$; 且 $d_X(x',x_i)\le{}d_X(x',x)+d_X(x,x_i)<\delta+\fr{\delta_{x_i}}{2}\le\delta_{x_i}$, 故 $d_Y(f(x'),f(x_i))<\fr{\ep}{2}$. 于是 $d_Y(f(x),f(x'))\le{}d_Y(f(x),f(x_i))+d_Y(f(x_i),f(x'))<\ep$. 所以 $f$ 一致连续.

$\bq$

## 1.6-17 (Dini 定理)

设 $X$ 是紧的度量空间, $\{f_k\}$ 是 $X$ 上递增的实值连续函数列, 即 $f_k(x)\le{}f_{k+1}(x)$ ($\forall{}x\in{}X$, $k=1,2,\dots$). 若 $\{f_k\}$ 逐点收敛于连续函数 $f$, 则 $f_krightarrows{f}$ (即一致收敛于 $f$).

### 解答 1.6-17

记 $g_k=f-f_k$. 因 $f$, $f_k$ 连续且 $f_k\le{}f_{k+1}\le{}f$, 故每个 $g_k\in{}C(X)$, $g_k\ge0$, 且对每个 $x$, $\{g_k(x)\}$ 单调递减趋于 $0$ (因 $f_k(x)\uparrow{}f(x)$).

给定 $\ep>0$. 由 $g_k(x)\to0$, 对每个 $x\in{}X$ 存在 $k_x$ 使 $g_{k_x}(x)<\fr{\ep}{2}$. 由 $g_{k_x}$ 的连续性, 存在 $x$ 的开邻域 $O_x$, 使 $y\in{}O_x$ 时 $g_{k_x}(y)<\ep$. 开集族 $\{O_x:x\in{}X\}$ 覆盖紧空间 $X$, 由**定理 1.6.2 (列紧 $\Leftrightarrow$ 覆盖紧)** 它有有限子覆盖 $\{O_{x_1},\dots,O_{x_m}\}$. 令 $N=\max\{k_{x_1},\dots,k_{x_m}\}$. 对任意 $k\ge{}N$ 与 $y\in{}X$, $y$ 属于某个 $O_{x_j}$, 且 $k\ge{}k_{x_j}$, 由 $\{g_k(y)\}$ 关于 $k$ 单调递减得

$$
g_k(y)\le{}g_{k_{x_j}}(y)<\ep.
$$

于是 $\lV{}g_k\rV=\max_{y\in{}X}g_k(y)<\ep$ 对一切 $k\ge{}N$ 成立, 故 $\lV{}f_k-f\rV=\lV{}g_k\rV\to0$, 即 $f_krightarrows{f}$.

$\bq$
