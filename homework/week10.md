# week10

> **定理 1.3.1 (Bessel 不等式)**
> 
> 设 $\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系, 则对任意 $x\in{}H$ 有 $\sum_{\lambda\in\Lambda}\lv\lang{}x,e_\lambda\rang\rv^2\le\lV{}x\rV^2$.

> **注 1.4.1 (简单函数在 $L^\infty[a,b]$ 中稠密)**
> 
> 在 $L^\infty[a,b]$ 中, 简单函数全体是稠密子集.

> **定理 1.4.2 (有限维赋范线性空间完备)**
> 
> 有限维的赋范线性空间是完备的; 若 $e_1,\ld,e_n$ 是它的一组基, $x=\sum_{i=1}^nx_ie_i$, 则存在 $c_1,c_2>0$ 使 $c_1\sqrt{\sum_{i=1}^n\lv{}x_i\rv^2}\le\lV{}x\rV\le{}c_2\sqrt{\sum_{i=1}^n\lv{}x_i\rv^2}$.

> **例 1.4.6 ($L^p[a,b]$ 的稠密子集)**
> 
> 对 $[a,b]$ 及 $1\le{}p<\infty$, $L^p[a,b]$ 中的简单函数全体, 阶梯函数全体, $C_c^{\infty}(a,b)$, $C[a,b]$ 以及多项式全体都是稠密子集.

> **例 1.4.14 (商空间)**
> 
> 设 $M$ 是赋范线性空间 $X$ 的闭线性子空间, 对 $[x]\in{}X/M$ 定义 $\lV[x]\rV=d(x,M)=\inf_{y\in{}M}\lV{}x+y\rV$, 则 $X/M$ 是赋范线性空间, 商映射 $\pi$ 把 $X$ 的开单位球映成 $X/M$ 的开单位球; 当 $X$ 是 Banach 空间时 $X/M$ 也是 Banach 空间.

> **定理 1.6.9 (连续函数空间 $C(X)$ 的完备性)**
> 
> 设 $X$ 是紧度量空间, 对 $f\in{}C(X)$ 定义 $\lV{}f\rV=\max_{x\in{}X}\lv{}f(x)\rv$, 则 $C(X)$ 是 Banach 空间.

> **定理 1.6.11 (Weierstrass 第二逼近定理)**
> 
> 三角多项式全体在 $C(T)$ 中稠密, 这里 $T$ 是单位圆周.

> **例 2.1.8 (有限维赋范空间中的线性算子)**
> 
> 有限维赋范空间中的线性算子都是连续算子; 有限维赋范线性空间中依范数收敛等价于按坐标收敛.

> **定理 2.2.2 (Hilbert 空间上的 Riesz 表示定理)**
> 
> 设 $H$ 是 Hilbert 空间, $F$ 是 $H$ 上的连续线性泛函, 则存在唯一的 $y\in{}H$ 使 $F(x)=\lang{}x,y\rang$ 对一切 $x\in{}H$ 成立, 且 $\lV{}F\rV=\lV{}y\rV$.

> **定理 2.2.3 ($l^p$ 空间上的 Riesz 表示定理)**
> 
> 设 $1\le{}p<\infty$, $\fr1p+\fr1q=1$. 若 $f$ 是 $l^p$ 上的连续线性泛函, 则存在唯一的 $\eta\in{}l^q$ 使 $f(x)=\sum_{\nu=1}^\infty{}x_\nu\eta_\nu$ 对一切 $x\in{}l^p$ 成立, 且 $\lV{}f\rV=\lV\eta\rV_q$; 特别地 $(l^1)^*=l^\infty$.

> **定理 2.3.1 (Hahn-Banach 延拓定理)**
> 
> 设 $L_0$ 是实赋范线性空间 $L$ 的线性子空间. 若 $f_0$ 是 $L_0$ 上的有界线性泛函, 则存在 $L$ 上的有界线性泛函 $f$, $f|_{L_0}=f_0$, 且 $\lV{}f\rV=\lV{}f_0\rV$.

> **定义 2.3.2 (零化子与预零化子)**
> 
> 对赋范线性空间 $X$ 的子集 $M$, 定义 $M^\perp=\{f\in{}X^*:f(x)=0,\forall{}x\in{}M\}$; 对对偶空间 $X^*$ 的子集 $N$, 定义 ${}^{\perp}N=\{x\in{}X:f(x)=0,\forall{}f\in{}N\}$. $M^\perp$ 是 $X^*$ 的闭线性子空间, ${}^{\perp}N$ 是 $X$ 的闭线性子空间.

> **推论 2.3.4 (闭线性子空间与点的分离)**
> 
> 设 $M$ 是赋范线性空间 $(X,\lV\cdot\rV)$ 的闭线性子空间, $x\notin{}M$, 则存在 $f\in{}X^*$ 使得 $\lV{}f\rV=1$, $f(M)=0$, $f(x)=d(x,M)$.

> **定义 2.5.1 (自反空间)**
> 
> 设 $X$ 是赋范线性空间, $J$ 是典则映射. 如果 $J:X\to{}X^{**}$ 是同构, 就称 $X$ 是自反的.

> **注 2.5.1 (一般可测空间上 $L^p$ 的对偶)**
> 
> 设 $(X,\cal{R})$ 是可测空间, $\mu$ 是它的一个 $\sigma$-有限测度. 对 $L^p(X,\mu)$ ($1\le{}p<\infty$) 上的连续线性泛函 $\psi$, 存在唯一的 $g\in{}L^q(X,\mu)$ ($\fr1p+\fr1q=1$), 使 $\psi(f)=\int_Xfg\,\rm{d}\mu$ 对一切 $f\in{}L^p(X,\mu)$ 成立, 且 $\lV\psi\rV=\lV{}g\rV_q$; 特别地 $(L^1)^*=L^\infty$.

> **定义 2.5.2 (弱收敛与弱*收敛)**
> 
> 称 $X$ 中的点列 $\{x_n\}$ 弱收敛于 $x$ (记作 $x_n\rightharpoonup{x}$) 是指对任意 $f\in{}X^*$ 有 $f(x_n)\to{}f(x)$; 称 $X^*$ 中的点列 $\{f_n\}$ 弱*收敛于 $f$ (记作 $f_n\overset{w^*}{\longrightarrow}f$) 是指对任意 $x\in{}X$ 有 $f_n(x)\to{}f(x)$.

> **定理 2.5.2 (连续函数空间上的 Riesz 表示定理)**
> 
> 设 $X$ 是紧度量空间, 对 $C(X)$ 上的连续线性泛函 $f$, 存在 $X$ 上唯一的全有限广义测度 (复测度) $\mu$ 使得 $f(x)=\int_Xx(t)\,\rm{d}\mu(t)$ 对一切 $x\in{}C(X)$ 成立, 并且 $\lV{}f\rV=\lv\mu\rv(X)$.

> **定义 2.5.3 (弱拓扑与弱*拓扑)**
> 
> 固定 $x_0\in{}X$, 对 $f_1,\ld,f_n\in{}X^*$ 与 $\ep_1,\ld,\ep_n>0$ 令 $U_{f_1,\ld,f_n}^{\ep_1,\ld,\ep_n}(x_0)=\{x\in{}X:\lv{}f_i(x-x_0)\rv<\ep_i,i=1,\ld,n\}$, 这些集合构成 $x_0$ 的拓扑基, 由此得到的拓扑称为 $X$ 上的弱拓扑.

> **定理 2.5.3 (典则映射的保范性)**
> 
> 设 $X$ 是赋范线性空间, 则典则映射 $J:x\mapsto{}x^{**}$ 是从 $X$ 到 $X^{**}$ 的保范线性算子, 即 $(\alpha{}x+\beta{}y)^{**}=\alpha{}x^{**}+\beta{}y^{**}$, $\lV{}x^{**}\rV=\lV{}x\rV$.

> **定义 3.2.1 (可逆算子)**
> 
> 设 $X,Y$ 是赋范线性空间, $T\in{}B(X,Y)$. 如果 $T$ 既是单射又是满射, 并且 $T^{-1}\in{}B(Y,X)$, 就称 $T$ 是可逆算子.

> **定义 3.2.2 (范数的强弱与等价)**
> 
> 设 $X$ 是线性空间, 其上赋有两个范数 $\lV\cdot\rV_1,\lV\cdot\rV_2$. 如果存在正数 $c$ 使 $\lV{}x\rV_1\le{}c\lV{}x\rV_2$ 对一切 $x\in{}X$ 成立, 就称 $\lV\cdot\rV_1$ 弱于 $\lV\cdot\rV_2$; 如果 $\lV\cdot\rV_1$ 既弱于 $\lV\cdot\rV_2$ 又强于 $\lV\cdot\rV_2$, 就称两个范数等价.

> **定理 3.2.3 (范数等价定理)**
> 
> 设 $\lV\cdot\rV_1,\lV\cdot\rV_2$ 是线性空间 $X$ 上的两个范数. 如果 $X$ 按这两个范数都成为 Banach 空间, 并且 $\lV\cdot\rV_1$ 弱于 $\lV\cdot\rV_2$, 那么 $\lV\cdot\rV_1,\lV\cdot\rV_2$ 等价.

> **定理 3.2.4 (单射算子的值域闭性与下有界性)**
> 
> 设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$. 若 $T$ 为单射, 则 $T$ 的值域 $R(T)$ 是闭的, 当且仅当 $T$ 是下有界的, 即存在 $c>0$ 使得对任意 $x\in{}X$ 有 $\lV{}Tx\rV\ge{}c\lV{}x\rV$.

## 2.5-10 (零化子与预零化子的对合)

设 $X$ 是赋范线性空间, $M$ 是 $X$ 中的线性子空间. 证明:

$$
{}^{\perp}(M^{\perp})=\bar{M}.
$$

### 解答 2.5-10

按**定义 2.3.2 (零化子与预零化子)**, $M^{\perp}=\{f\in{}X^*:f(M)=0\}$, 且

$$
{}^{\perp}(M^{\perp})=\{x\in{}X:f(x)=0,\forall{}f\in{}M^{\perp}\}.
$$

设 $x\in{}M$. 对任意 $f\in{}M^{\perp}$ 有 $f(x)=0$, 故 $x\in{}^{\perp}(M^{\perp})$, 即 $M\subset{}^{\perp}(M^{\perp})$. 每个 $f\in{}X^*$ 连续, 故 $f^{-1}(0)$ 是闭集, 从而

$$
{}^{\perp}(M^{\perp})=\bigcap_{f\in{}M^{\perp}}f^{-1}(0)
$$

是闭集. 于是 $\bar{M}\subset{}^{\perp}(M^{\perp})$.

反之设 $x_0\notin\bar{M}$. $M$ 是线性子空间, 故 $\bar{M}$ 是 $X$ 的闭线性子空间. 距离函数 $\rho(x)=d(x,M)$ 连续, 故 $d(x_0,\bar{M})=d(x_0,M)>0$. 由**推论 2.3.4 (闭线性子空间与点的分离)** (用于闭子空间 $\bar{M}$), 存在 $f\in{}X^*$ 使得 $\lV{}f\rV=1$, $f(\bar{M})=0$, $f(x_0)=d(x_0,\bar{M})>0$. 因 $M\subset\bar{M}$, 有 $f(M)=0$, 即 $f\in{}M^{\perp}$; 而 $f(x_0)\ne0$, 故 $x_0\notin{}^{\perp}(M^{\perp})$. 于是

$$
{}^{\perp}(M^{\perp})\subset\bar{M}.
$$

两式合并即得 ${}^{\perp}(M^{\perp})=\bar{M}$.

$\bq$

## 2.5-11 (商空间的自反性)

设 $X$ 是自反空间, $M$ 是 $X$ 的闭子空间. 证明: 商空间 $X/M$ 也是自反的.

### 解答 2.5-11

按**定义 2.5.1 (自反空间)**, 只需证明典则映射 $J_{X/M}:X/M\to(X/M)^{**}$ 是满射; 按**定理 2.5.3 (典则映射的保范性)**, 它已是保范线性的.

记 $\pi:X\to{}X/M$ 为商映射, $\pi^*:(X/M)^*\to{}X^*$ 为它的共轭, 即 $\pi^*h=h\circ\pi$.

先说明 $\pi^*$ 是 $(X/M)^*$ 到 $M^{\perp}$ 的等距同构. 由**例 1.4.14 (商空间)**, $\pi$ 把 $X$ 的开单位球映成 $X/M$ 的开单位球, 故

$$
\lV\pi^*h\rV=\sup_{\lV{}x\rV<1}\lv{}h(\pi{}x)\rv=\sup_{\lV[x]\rV<1}\lv{}h([x])\rv=\lV{}h\rV.
$$

又 $\pi^*h$ 在 $M$ 上为 $0$, 故 $R(\pi^*)\subset{}M^{\perp}$. 反之设 $f\in{}X^*$ 且 $f(M)=0$. 令 $h([x])=f(x)$; 若 $[x]=[x']$, 则 $x-x'\in{}M$, $f(x)=f(x')$, 故 $h$ 良定义. 对 $y\in{}M$ 有 $f(x)=f(x+y)$, 取 $y$ 使 $\lV{}x+y\rV$ 接近 $d(x,M)$, 得

$$
\lv{}h([x])\rv=\lv{}f(x)\rv\le\lV{}f\rV{}d(x,M)=\lV{}f\rV\lV[x]\rV,
$$

故 $h\in(X/M)^*$ 且 $\pi^*h=f$. 于是 $R(\pi^*)=M^{\perp}$.

再说明 $(\pi^*)^*:X^{**}\to(X/M)^{**}$ 是满射. 一般地, 设 $T\in{}B(Y,Z)$ 满足 $\lV{}Ty\rV=\lV{}y\rV$, 则 $T^*:Z^*\to{}Y^*$ 是满射: 任给 $g\in{}Y^*$, 在子空间 $T(Y)$ 上令 $\varphi(Ty)=g(y)$, 由等距性 $\varphi$ 良定义且 $\lv\varphi(Ty)\rv\le\lV{}g\rV\lV{}Ty\rV$, 即 $\varphi$ 是 $T(Y)$ 上的有界线性泛函; 由**定理 2.3.1 (Hahn-Banach 延拓定理)** (复情形对其实部应用), 把 $\varphi$ 保范延拓为 $\psi\in{}Z^*$, 则 $T^*\psi=g$. 取 $Y=X/M$, $Z=X$, $T=\pi^*$, 即得 $(\pi^*)^*$ 满射.

任取 $\Lambda\in(X/M)^{**}$. 由上一段, 存在 $x^{**}\in{}X^{**}$ 使 $(\pi^*)^*(x^{**})=\Lambda$. 由 $X$ 自反, 存在 $x\in{}X$ 使 $x^{**}=J_Xx$. 于是对任意 $h\in(X/M)^*$,

$$
\Lambda(h)=(\pi^*)^*(x^{**})(h)=x^{**}(\pi^*h)=(\pi^*h)(x)=h([x])=J_{X/M}([x])(h).
$$

故 $\Lambda=J_{X/M}([x])$, 即 $J_{X/M}$ 满射. 结合保范性, $J_{X/M}$ 是 $X/M$ 到 $(X/M)^{**}$ 的同构, 按**定义 2.5.1 (自反空间)**, $X/M$ 自反.

$\bq$

## 2.5-12 (连续函数列弱收敛的逐点刻画)

对 $C[a,b]$ 中一致有界点列 $\{x_n\}$, 证明: $x_n$ 弱收敛于 $x_0$ 的充要条件是对任意的 $t\in[a,b]$,

$$
\lim_{n\to\infty}x_n(t)=x_0(t).
$$

### 解答 2.5-12

设 $\sup_n\lV{}x_n\rV\le{}M$.

必要性. 固定 $t\in[a,b]$, 令 $\delta_t(x)=x(t)$. 则 $\lv\delta_t(x)\rv\le\lV{}x\rV$, 故 $\delta_t\in{}C[a,b]^*$. 由**定义 2.5.2 (弱收敛与弱*收敛)**, $x_n\rightharpoonup{x}_0$ 给出 $\delta_t(x_n)\to\delta_t(x_0)$, 即 $x_n(t)\to{}x_0(t)$.

充分性. 设 $x_n(t)\to{}x_0(t)$ 对一切 $t\in[a,b]$ 成立. 任给 $f\in{}C[a,b]^*$, 由**定理 2.5.2 (连续函数空间上的 Riesz 表示定理)**, 存在 $[a,b]$ 上唯一的全有限广义测度 $\mu$ 使得

$$
f(x)=\int_a^bx(t)\,\rm{d}\mu(t),\quad\forall{}x\in{}C[a,b],
$$

且 $\lV{}f\rV=\lv\mu\rv([a,b])$. 因 $\lv{}x_n\rv\le{}M$ 且 $x_n(t)\to{}x_0(t)$ 逐点, 由控制收敛定理,

$$
\lv{}f(x_n)-f(x_0)\rv\le\int_a^b\lv{}x_n(t)-x_0(t)\rv\,\rm{d}\lv\mu\rv(t)\to0.
$$

故 $f(x_n)\to{}f(x_0)$ 对一切 $f\in{}C[a,b]^*$ 成立, 即 $x_n\rightharpoonup{x}_0$.

$\bq$

## 2.5-13 ($L^1$ 中弱收敛的测度刻画)

设 $\{f_n\}$ 是 $L^1[0,1]$ 中的一致有界点列. 证明: $f_n$ 弱收敛于一个可积函数 $f$, 当且仅当对任意 $[0,1]$ 中 Lebesgue 可测集 $E$ 成立

$$
\lim_{n\to\infty}\int_Ef_n\,\rm{d}m=\int_Ef\,\rm{d}m.
$$

### 解答 2.5-13

设 $\sup_n\lV{}f_n\rV_1\le{}M<\infty$.

必要性. 设 $f_n\rightharpoonup{f}$. 对可测集 $E$, $\chi_E\in{}L^{\infty}[0,1]$. 由**注 2.5.1 (一般可测空间上 $L^p$ 的对偶)** (取 $p=1$), $L^{\infty}[0,1]=(L^1[0,1])^*$, 故 $\chi_E$ 是 $L^1[0,1]$ 上的连续线性泛函, 由**定义 2.5.2 (弱收敛与弱*收敛)** 得 $\int_Ef_n\,\rm{d}m\to\int_Ef\,\rm{d}m$.

充分性. 设对一切可测集 $E$ 有 $\int_Ef_n\,\rm{d}m\to\int_Ef\,\rm{d}m$. 取 $E=[0,1]$, $E_+=\{f>0\}$, $E_-=\{f<0\}$, 则

$$
\lV{}f\rV_1=\int_{E_+}f\,\rm{d}m-\int_{E_-}f\,\rm{d}m=\lim_{n\to\infty}(\int_{E_+}f_n\,\rm{d}m-\int_{E_-}f_n\,\rm{d}m)\le2M,
$$

故 $\lV{}f_n-f\rV_1\le3M$ 对一切 $n$ 成立.

任给 $g\in{}L^{\infty}[0,1]$. 由**注 1.4.1 (简单函数在 $L^\infty[a,b]$ 中稠密)**, 存在简单函数 $\varphi$ 使 $\lV{}g-\varphi\rV_\infty<\ep$. 简单函数是示性函数的有限线性组合, 故由假设 $\int{}f_n\varphi\,\rm{d}m\to\int{}f\varphi\,\rm{d}m$. 于是

$$
\limsup_{n\to\infty}\lv\int(f_n-f)g\,\rm{d}m\rv\le\limsup_{n\to\infty}\lv\int(f_n-f)\varphi\,\rm{d}m\rv+\lV{}f_n-f\rV_1\lV{}g-\varphi\rV_\infty\le3M\ep.
$$

令 $\ep\to0$, 得 $\int{}f_ng\,\rm{d}m\to\int{}fg\,\rm{d}m$ 对一切 $g\in{}L^{\infty}[0,1]$ 成立; 由**注 2.5.1 (一般可测空间上 $L^p$ 的对偶)** (取 $p=1$), 这正是 $f_n\rightharpoonup{f}$.

$\bq$

## 2.5-14 ($l^\infty$ 中元素由 $c_0$ 弱*逼近)

对 $l^\infty$ 中元素 $x$, 给出 $l^\infty$ 中的一个点列 $\{x_n\}$, 使得 $x_n\in{}c_0$ 且 $x_n$ 弱*收敛于 $x$.

### 解答 2.5-14

对 $x=(x_1,x_2,\ld)\in{}l^\infty$, 令

$$
x_n=(x_1,\ld,x_n,0,0,\ld),\quad{}n=1,2,\ld.
$$

每个 $x_n$ 只有有限个非零分量, 故 $x_n\in{}c_0$.

由**定理 2.2.3 ($l^p$ 空间上的 Riesz 表示定理)** (取 $p=1$), $(l^1)^*=l^\infty$, 即 $l^\infty$ 是 $l^1$ 的对偶, 其上弱*收敛就是与一切 $\eta\in{}l^1$ 配对后收敛. 对 $\eta=(\eta_k)\in{}l^1$,

$$
\lv\lang{}x_n-x,\eta\rang\rv=\lv\sum_{k=n+1}^\infty{}x_k\eta_k\rv\le\lV{}x\rV_\infty\sum_{k=n+1}^\infty\lv\eta_k\rv\to0,
$$

最后一步因为 $\sum_k\lv\eta_k\rv$ 收敛, 其余项趋于 $0$. 按**定义 2.5.2 (弱收敛与弱*收敛)**, $x_n$ 弱*收敛于 $x$.

$\bq$

## 2.5-15 ($L^\infty$ 的弱*逼近与 Fourier 系数的唯一性)

(i) 对一个 $L^\infty[a,b]$ 函数 $f$, 给出一个 $C[a,b]$ 中的函数列 $\{f_n\}$, 使得 $\{f_n\}$ 在 $L^\infty[a,b]$ 弱*收敛于 $f$.

(ii) 在第 6 题中, 我们证明了: 若一个 $L^1[0,2\pi]$ 函数 $f$ 的 Fourier 系数全为零, 则 $f$ 是零函数. 使用 (i) 给出这个结果的直接证明.

### 解答 2.5-15

(i) 记 $M=\lV{}f\rV_\infty$. 对每个 $n$, 由**例 1.4.6 ($L^p[a,b]$ 的稠密子集)** (取 $p=1$), $C[a,b]$ 在 $L^1[a,b]$ 中稠密, 故存在 $g_n\in{}C[a,b]$ 使 $\lV{}g_n-f\rV_1<\fr1n$. 令

$$
f_n=g_n\min\{1,\fr{M}{\lv{}g_n\rv}\}
$$

($g_n=0$ 处取值 $0$), 即把 $g_n$ 径向截断到闭圆盘 $\lv{}z\rv\le{}M$. 圆盘上的度量投影是 $1$-Lipschitz 的, 故 $\lv{}f_n-f\rv\le\lv{}g_n-f\rv$ 逐点; 又 $f_n\in{}C[a,b]$ 且 $\lV{}f_n\rV_\infty\le{}M$, 于是 $\lV{}f_n-f\rV_1<\fr1n$.

任给 $h\in{}L^1[a,b]$ 与 $K>0$, 记 $h_K=h\chi_{\{\lv{}h\rv\le{}K\}}$. 则

$$
\lv\int_a^b(f_n-f)h\,\rm{d}m\rv\le\int\lv{}f_n-f\rv\lv{}h_K\rv\,\rm{d}m+\int\lv{}f_n-f\rv\lv{}h-h_K\rv\,\rm{d}m\le{}K\lV{}f_n-f\rV_1+2M\lV{}h-h_K\rV_1.
$$

先令 $n\to\infty$, 得 $\limsup\le2M\lV{}h-h_K\rV_1$; 再令 $K\to\infty$, 由 $\lv{}h\rv\in{}L^1$ 得右端趋于 $0$. 故 $\int{}f_nh\,\rm{d}m\to\int{}fh\,\rm{d}m$ 对一切 $h\in{}L^1[a,b]$ 成立. 由**注 2.5.1 (一般可测空间上 $L^p$ 的对偶)** (取 $p=1$), $L^\infty[a,b]=(L^1[a,b])^*$, 故 $\{f_n\}$ 在 $L^\infty[a,b]$ 中弱*收敛于 $f$.

$\bq$

(ii) 把 $[0,2\pi]$ 上的 $f$ 按 $2\pi$ 周期延拓, 看作 $T$ 上的可积函数, 于是 $\hat{f}(n)$ 就是它在 $T$ 上的 Fourier 系数, 且题设即

$$
\fr1{2\pi}\int_0^{2\pi}f(t)\rm{e}^{-\rm{i}nt}\,\rm{d}t=0,\quad\forall{}n\in\bb{Z}.
$$

对三角多项式 $p(t)=\sum_{k=-N}^Na_k\rm{e}^{\rm{i}kt}$,

$$
\fr1{2\pi}\int_0^{2\pi}f(t)\bar{p(t)}\,\rm{d}t=\sum_{k=-N}^N\bar{a_k}\hat{f}(k)=0.
$$

由**定理 1.6.11 (Weierstrass 第二逼近定理)**, 三角多项式在 $C(T)$ 中稠密, 故对任意 $g\in{}C(T)$, 取 $p$ 使 $\lV{}g-p\rV_\infty<\ep$, 得

$$
\lv\fr1{2\pi}\int_0^{2\pi}f(t)\bar{g(t)}\,\rm{d}t\rv\le\lV{}f\rV_1\lV{}g-p\rV_\infty\to0,
$$

即 $\fr1{2\pi}\int{}f\bar{g}=0$ 对一切 $g\in{}C(T)$ 成立.

任给 $g\in{}L^\infty(T)$. 连续函数在 $L^1(T)$ 中稠密 (由**例 1.4.6 ($L^p[a,b]$ 的稠密子集)** 与 $T$ 上函数的周期延拓得到), 与 (i) 的论证相同 (把 $[a,b]$ 换成 $T$), 存在 $g_n\in{}C(T)$ 使 $\lV{}g_n\rV_\infty\le\lV{}g\rV_\infty$, $\lV{}g_n-g\rV_1\to0$, 且对一切 $h\in{}L^1(T)$ 有 $\fr1{2\pi}\int(g_n-g)\bar{h}\to0$. 取 $h=f$ 得

$$
\fr1{2\pi}\int_0^{2\pi}f(t)\bar{g_n(t)}\,\rm{d}t\to\fr1{2\pi}\int_0^{2\pi}f(t)\bar{g(t)}\,\rm{d}t.
$$

而 $g_n\in{}C(T)$, 由上一段 $\fr1{2\pi}\int{}f\bar{g_n}=0$, 故 $\fr1{2\pi}\int{}f\bar{g}=0$ 对一切 $g\in{}L^\infty(T)$ 成立.

取 $g=\op{sgn}f$ ($f(t)\ne0$ 时取值 $f(t)/\lv{}f(t)\rv$, 否则取值 $0$), 则 $g\in{}L^\infty(T)$ 且 $\fr1{2\pi}\int{}f\bar{g}=\lV{}f\rV_1$. 于是 $\lV{}f\rV_1=0$, 即 $f=0$ 几乎处处.

$\bq$

## 2.5-16 (Hilbert 空间弱拓扑与范数拓扑一致的条件)

对 Hilbert 空间 $H$, 证明: $H$ 上的范数拓扑和弱拓扑是一致的, 当且仅当 $H$ 是有限维空间.

### 解答 2.5-16

先设 $\dim{}H=n<\infty$. 取 $H$ 的一组基 $e_1,\ld,e_n$, 记 $f_i$ 为相应的坐标泛函, 即 $x=\sum_{i=1}^nf_i(x)e_i$. 由**例 2.1.8 (有限维赋范空间中的线性算子)**, $f_1,\ld,f_n\in{}H^*$; 由**定理 1.4.2 (有限维赋范线性空间完备)** 中的范数估计, 存在 $c>0$ 使

$$
\lV{}x\rV\le{}c\max_{1\le{}i\le{}n}\lv{}f_i(x)\rv.
$$

按**定义 2.5.3 (弱拓扑与弱*拓扑)**, 弱拓扑由形如 $U_{g_1,\ld,g_m}^{\ep_1,\ld,\ep_m}(x_0)$ 的集合生成. 每个 $g\in{}H^*$ 连续, 故每个弱开集是范数开集. 反之, 对 $\ep>0$, 集合 $U=\{x:\max_i\lv{}f_i(x)\rv<\fr{\ep}{c}\}$ 是 $0$ 的弱邻域且 $U\subset\{\lV{}x\rV<\ep\}$; 平移后每个范数开球都含一个弱邻域, 故每个范数开集是弱开集. 两种拓扑一致.

$\bq$

再设 $\dim{}H=\infty$. 取 $H$ 中线性无关点列, 经 Gram-Schmidt 正交化得标准正交列 $\{e_n\}$. 由**定理 1.3.1 (Bessel 不等式)**, 对任意 $y\in{}H$,

$$
\sum_{n=1}^\infty\lv\lang{}e_n,y\rang\rv^2\le\lV{}y\rV^2,
$$

故 $\lang{}e_n,y\rang\to0$. 由**定理 2.2.2 (Hilbert 空间上的 Riesz 表示定理)**, 每个 $f\in{}H^*$ 形如 $f=\lang\cdot,y\rang$, 故 $f(e_n)\to0=f(0)$, 即 $e_n\rightharpoonup0$. 但 $\lV{}e_n\rV=1$, 故 $\{e_n\}$ 不依范数收敛于 $0$.

若两种拓扑一致, 则依弱拓扑收敛的点列必依范数拓扑收敛到同一极限; $\{e_n\}$ 给出矛盾. 故两种拓扑不一致.

$\bq$

## 2.5-17 (弱*极限的范数下半连续)

若赋范线性空间 $X$ 上的有界线性泛函序列 $f_n$ 弱*收敛于 $f$, 证明:

$$
\liminf_{n\to\infty}\lV{}f_n\rV\ge\lV{}f\rV.
$$

### 解答 2.5-17

若 $\lV{}f\rV=0$ 则结论显然, 故设 $\lV{}f\rV>0$. 任给 $\ep>0$, 由 $\lV{}f\rV=\sup_{\lV{}x\rV\le1}\lv{}f(x)\rv$, 存在 $x\in{}X$, $\lV{}x\rV\le1$, 使 $\lv{}f(x)\rv>\lV{}f\rV-\ep$. 由**定义 2.5.2 (弱收敛与弱*收敛)**, $f_n(x)\to{}f(x)$, 故

$$
\liminf_{n\to\infty}\lV{}f_n\rV\ge\liminf_{n\to\infty}\lv{}f_n(x)\rv=\lv{}f(x)\rv>\lV{}f\rV-\ep.
$$

令 $\ep\to0$ 即得 $\liminf_{n\to\infty}\lV{}f_n\rV\ge\lV{}f\rV$.

$\bq$

## 2.5-18 (Hilbert 空间中范数收敛的弱收敛刻画)

对 Hilbert 空间 $X$ 中点列 $\{x_n\}$, 证明: $\{x_n\}$ 按范数收敛于 $x$, 当且仅当 $\{x_n\}$ 弱收敛于 $x$ 且

$$
\lim_{n\to\infty}\lV{}x_n\rV=\lV{}x\rV.
$$

### 解答 2.5-18

必要性. 若 $\lV{}x_n-x\rV\to0$, 则对任意 $f\in{}X^*$,

$$
\lv{}f(x_n)-f(x)\rv\le\lV{}f\rV\lV{}x_n-x\rV\to0,
$$

即 $x_n\rightharpoonup{x}$; 又 $\lv\lV{}x_n\rV-\lV{}x\rV\rv\le\lV{}x_n-x\rV\to0$.

$\bq$

充分性. 设 $x_n\rightharpoonup{x}$ 且 $\lV{}x_n\rV\to\lV{}x\rV$. 由**定理 2.2.2 (Hilbert 空间上的 Riesz 表示定理)**, $y\mapsto\lang{}y,x\rang$ 是 $X$ 上的连续线性泛函, 故 $\lang{}x_n,x\rang\to\lang{}x,x\rang=\lV{}x\rV^2$. 于是

$$
\lV{}x_n-x\rV^2=\lV{}x_n\rV^2-2\op{Re}\lang{}x_n,x\rang+\lV{}x\rV^2\to\lV{}x\rV^2-2\lV{}x\rV^2+\lV{}x\rV^2=0.
$$

故 $x_n$ 按范数收敛于 $x$.

$\bq$

## 3.2-1 (值域闭的商空间刻画)

设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$. 证明: $R(T)$ 是闭的当且仅当存在 $c>0$, 使得对任意 $x\in{}X$ 有

$$
c\lV{}Tx\rV\ge{}d(x,\ker{}T).
$$

### 解答 3.2-1

$\ker{}T=T^{-1}(0)$ 是 $X$ 的闭线性子空间. 按**例 1.4.14 (商空间)**, $X/\ker{}T$ 是 Banach 空间, 且 $\lV[x]\rV=d(x,\ker{}T)$.

令 $\tilde{T}([x])=Tx$. 若 $[x]=[x']$, 则 $x-x'\in\ker{}T$, $Tx=Tx'$, 故 $\tilde{T}$ 良定义; 它显然线性, 且 $\lV\tilde{T}([x])\rV=\lV{}Tx\rV$. 又 $T$ 在 $\ker{}T$ 上为零, 故 $\lV{}Tx\rV=\lV{}T(x+y)\rV\le\lV{}T\rV\lV{}x+y\rV$ 对一切 $y\in\ker{}T$ 成立, 取 $y$ 使 $\lV{}x+y\rV$ 接近 $d(x,\ker{}T)$, 得 $\lV{}Tx\rV\le\lV{}T\rV{}d(x,\ker{}T)=\lV{}T\rV\lV[x]\rV$, 故 $\tilde{T}$ 有界. 于是 $\tilde{T}\in{}B(X/\ker{}T,Y)$, $R(\tilde{T})=R(T)$. 又 $\tilde{T}([x])=0$ 蕴含 $Tx=0$, 即 $x\in\ker{}T$, $[x]=0$, 故 $\tilde{T}$ 是单射.

由**定理 3.2.4 (单射算子的值域闭性与下有界性)**, $R(\tilde{T})$ 闭当且仅当存在 $c_0>0$ 使 $\lV\tilde{T}([x])\rV\ge{}c_0\lV[x]\rV$ 对一切 $[x]$ 成立, 即

$$
\lV{}Tx\rV\ge{}c_0d(x,\ker{}T),\quad\forall{}x\in{}X.
$$

因 $R(\tilde{T})=R(T)$, 上式等价于 $R(T)$ 闭; 取 $c=\fr1{c_0}$ 即得所证形式.

$\bq$

## 3.2-2 ($C[0,1]$ 按 $L^1$ 范数不完备)

用范数等价定理证明: $C[0,1]$ 按范数

$$
\lV{}f\rV_1=\int_{[0,1]}\lv{}f(t)\rv\,\rm{d}m(t)
$$

不是 Banach 空间.

### 解答 3.2-2

记 $\lV{}f\rV_\infty=\max_{t\in[0,1]}\lv{}f(t)\rv$. 因 $\int_0^1\lv{}f\rv\,\rm{d}m\le\lV{}f\rV_\infty$, 按**定义 3.2.2 (范数的强弱与等价)**, 范数 $\lV\cdot\rV_1$ 弱于 $\lV\cdot\rV_\infty$. 由**定理 1.6.9 (连续函数空间 $C(X)$ 的完备性)** (取 $X=[0,1]$), $(C[0,1],\lV\cdot\rV_\infty)$ 是 Banach 空间.

若 $(C[0,1],\lV\cdot\rV_1)$ 也是 Banach 空间, 则由**定理 3.2.3 (范数等价定理)**, 两个范数等价, 特别存在 $C>0$ 使

$$
\lV{}f\rV_\infty\le{}C\lV{}f\rV_1,\quad\forall{}f\in{}C[0,1].
$$

取 $f_n(t)=\max\{0,1-nt\}$, 则 $f_n\in{}C[0,1]$, $\lV{}f_n\rV_\infty=1$, 而

$$
\lV{}f_n\rV_1=\int_0^{1/n}(1-nt)\,\rm{d}t=\fr1{2n}.
$$

于是 $1=\lV{}f_n\rV_\infty\le\fr{C}{2n}\to0$, 矛盾. 故 $(C[0,1],\lV\cdot\rV_1)$ 不是 Banach 空间.

$\bq$

## 3.2-3 (乘子算子的范数与可逆性)

对 Lebesgue 可测函数 $\varphi\in{}L^\infty[0,1]$, 定义 $L^2[0,1]$ 上的有界线性算子 $M_\varphi$ 为

$$
M_\varphi(f)=\varphi{}f,\quad\forall{}f\in{}L^2[0,1].
$$

证明: $\lV{}M_\varphi\rV=\lV\varphi\rV_\infty$, 并且 $M_\varphi$ 是可逆算子当且仅当存在正数 $c>0$, 使得对几乎处处的 $x\in[0,1]$ 成立不等式 $\lv\varphi(x)\rv>c$.

### 解答 3.2-3

先证范数等式. 因 $\lv\varphi(x)f(x)\rv\le\lV\varphi\rV_\infty\lv{}f(x)\rv$ 几乎处处, $\lV{}M_\varphi{}f\rV_2\le\lV\varphi\rV_\infty\lV{}f\rV_2$, 故 $\lV{}M_\varphi\rV\le\lV\varphi\rV_\infty$.

反之设 $\ep>0$, 令 $E_\ep=\{x\in[0,1]:\lv\varphi(x)\rv>\lV\varphi\rV_\infty-\ep\}$. 由 $\lV\varphi\rV_\infty=\inf\{M:m(\lv\varphi\rv>M)=0\}$ 知 $m(E_\ep)>0$. 取 $f=\chi_{E_\ep}/\sqrt{m(E_\ep)}$, 则 $\lV{}f\rV_2=1$ 且

$$
\lV{}M_\varphi{}f\rV_2\ge\lV\varphi\rV_\infty-\ep.
$$

故 $\lV{}M_\varphi\rV\ge\lV\varphi\rV_\infty$, 结合上一段得 $\lV{}M_\varphi\rV=\lV\varphi\rV_\infty$.

$\bq$

再证可逆性的等价.

充分性. 设存在 $c>0$ 使 $\lv\varphi(x)\rv>c$ 几乎处处成立. 则 $1/\varphi$ 可测且 $\lV1/\varphi\rV_\infty\le\fr1c$, 故 $M_{1/\varphi}\in{}B(L^2[0,1])$, 且

$$
M_{1/\varphi}M_\varphi{}f=f,\quad{}M_\varphi{}M_{1/\varphi}f=f,\quad\forall{}f\in{}L^2[0,1].
$$

按**定义 3.2.1 (可逆算子)**, $M_\varphi$ 可逆.

$\bq$

必要性. 设 $M_\varphi$ 可逆, 记 $S$ 为其有界逆. 则对一切 $f\in{}L^2[0,1]$,

$$
\lV{}f\rV_2=\lV{}SM_\varphi{}f\rV_2\le\lV{}S\rV\lV\varphi{}f\rV_2.
$$

令 $E=\{\lv\varphi\rv<\fr1{\lV{}S\rV}\}$. 若 $m(E)>0$, 取 $f=\chi_E/\sqrt{m(E)}$, 则 $\lV\varphi{}f\rV_2<\fr1{\lV{}S\rV}\lV{}f\rV_2$, 与上式矛盾. 故 $\lv\varphi\rv\ge\fr1{\lV{}S\rV}$ 几乎处处; 取 $c=\fr1{2\lV{}S\rV}>0$, 即得 $\lv\varphi(x)\rv>c$ 对几乎处处的 $x$ 成立.

$\bq$
