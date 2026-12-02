# week11

> **推论 2.3.2 (对偶空间分离空间中的点)**
> 
> 对赋范线性空间 $X$ 中两个不同元素 $x_1,x_2$, 存在 $f\in{}X^*$ 使得 $f(x_1)\ne{}f(x_2)$.

> **推论 2.3.3 (范数是对偶单位球上的最大模)**
> 
> 对赋范线性空间 $X$ 中的元素 $x$, 有 $\lV{}x\rV=\max_{\lV{}f\rV=1}\lv{}f(x)\rv$.

> **定理 3.2.1 (开映射定理)**
> 
> 设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$. 如果 $TX=Y$, 那么 $T$ 是开映射, 即 $T$ 将 $X$ 的开集映射成 $Y$ 的开集.

> **注 3.2.1 (满射算子的有界右逆)**
> 
> 设 $X,Y$ 都是 Banach 空间, $T\in{}B(X,Y)$, 并且 $TX=Y$. 那么存在 $M>0$, 使得对任意的 $y\in{}Y$, 都存在 $x\in{}X$ 满足 $Tx=y$ 且 $\lV{}x\rV\le{}M\lV{}y\rV$.

> **定义 3.2.2 (范数的强弱与等价)**
> 
> 设 $X$ 是线性空间, 其上赋有两个范数 $\lV\cdot\rV_1,\lV\cdot\rV_2$. 如果存在正数 $c$ 使 $\lV{}x\rV_1\le{}c\lV{}x\rV_2$ 对一切 $x\in{}X$ 成立, 就称 $\lV\cdot\rV_1$ 弱于 $\lV\cdot\rV_2$, 也称 $\lV\cdot\rV_2$ 强于 $\lV\cdot\rV_1$; 如果两个范数互相弱于对方, 就称它们等价.

> **定理 3.2.2 (Banach 逆算子定理)**
> 
> 设 $X,Y$ 都是 Banach 空间, $T$ 是 $X$ 到 $Y$ 上的有界线性算子, 并且实现 $X$ 到 $Y$ 上的一一对应. 那么逆算子 $T^{-1}$ 是有界算子.

> **引理 3.2.4 (闭算子的序列刻画)**
> 
> 设 $X,Y$ 是两个度量空间, $T$ 是 $\rm{D}(T)\subset{}X$ 到 $Y$ 中的算子. 那么 $T$ 是闭算子当且仅当对任何点列 $\{x_n\}\subset\rm{D}(T)$, 当 $x_n\to{}x_0$, $y_n=Tx_n\to{}y_0$ 时, 有 $x_0\in\rm{D}(T)$ 且 $Tx_0=y_0$.

> **定理 3.2.5 (闭图像定理)**
> 
> 设 $X,Y$ 是两个 Banach 空间, $T$ 是 $\rm{D}(T)\subset{}X$ 到 $Y$ 的闭线性算子. 如果 $\rm{D}(T)$ 是 $X$ 中的闭线性子空间, 那么 $T$ 是连续的.

> **定理 3.2.6 (共鸣定理)**
> 
> 设 $X$ 是 Banach 空间, $Y$ 是赋范线性空间, $\{T_\lambda:\lambda\in\Lambda\}$ 是从 $X$ 到 $Y$ 的一族有界线性算子. 如果对每个 $x\in{}X$, $\sup_{\lambda\in\Lambda}\lV{}T_\lambda{}x\rV<\infty$, 那么数集 $\{\lV{}T_\lambda\rV:\lambda\in\Lambda\}$ 有界.

## 3.2-4 (满射算子与闭映射)

设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$, $T$ 是满射. $T$ 是否一定为闭映射 (即 $T$ 将 $X$ 中的闭集映成 $Y$ 中的闭集)? 说明理由.

### 解答 3.2-4

不一定.

取 $X=\ell^2\oplus\ell^2$ 按范数 $\lV(u,v)\rV=\sqrt{\lV{}u\rV^2+\lV{}v\rV^2}$, $Y=\ell^2$. 定义算子

$$
S(x)=(x_1,\fr{x_2}{2},\fr{x_3}{3},\ld),\quad{}T(u,v)=Su+v.
$$

则 $T\in{}B(X,Y)$, 且 $T(0,v)=v$, 故 $T$ 满射. 由**定理 3.2.1 (开映射定理)**, $T$ 是开映射.

令 $F=\{(u,0):u\in\ell^2\}$. $F$ 是连续线性算子 $(u,v)\mapsto{}v$ 的核, 故为 $X$ 的闭子空间. 而

$$
T(F)=R(S)=\{y\in\ell^2:\sum_{n=1}^{\infty}n^2\lv{}y_n\rv^2<\infty\}.
$$

取 $y^{(k)}=(1,2^{-3/2},\ld,k^{-3/2},0,\ld)$, 则 $y^{(k)}=Sx^{(k)}$, 其中 $x^{(k)}=(1,2^{-1/2},\ld,k^{-1/2},0,\ld)\in\ell^2$, 故 $y^{(k)}\in{}T(F)$. 而 $y^{(k)}\to{}y=(n^{-3/2})$ 于 $\ell^2$, 且

$$
\sum_{n=1}^{\infty}n^2\lv{}y_n\rv^2=\sum_{n=1}^{\infty}n^{-1}=\infty,
$$

故 $y\notin{}R(S)$. 于是 $T(F)$ 不是闭集, $T$ 不是闭映射.

$\bq$

## 3.2-5 (满射算子的有界原像)

设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$, 且 $TX=Y$. 证明: 存在常数 $N$, 使得对 $Y$ 中任何收敛于 $y_0$ 的点列 $\{y_n\}$, 都可找到 $X$ 中的一个点列 $\{x_n\}$, $\lV{}x_n\rV\le{}N\lV{}y_n\rV$, $Tx_n=y_n$ ($n=0,1,2,\ld$), 且 $x_n\to{}x_0$.

### 解答 3.2-5

由**注 3.2.1 (满射算子的有界右逆)**, 存在 $M>0$, 使每个 $y\in{}Y$ 都有原像 $x$ 满足 $\lV{}x\rV\le{}M\lV{}y\rV$.

先设 $y_0=0$. 取 $x_0=0$; 对 $n\ge1$ 取 $x_n$ 使 $Tx_n=y_n$ 且 $\lV{}x_n\rV\le{}M\lV{}y_n\rV$. 则 $\lV{}x_n\rV\le{}M\lV{}y_n\rV\to0$, 故 $x_n\to{}x_0$, 取 $N=M$ 即可.

再设 $y_0\ne0$. 若某个 $y_n=0$, 条件 $\lV{}x_n\rV\le{}N\lV{}y_n\rV$ 迫使 $x_n=0$, 与 $x_n\to{}x_0\ne0$ 相悖, 故以下设各 $y_n\ne0$.

取 $x_0$ 使 $Tx_0=y_0$ 且 $\lV{}x_0\rV\le{}M\lV{}y_0\rV$. 对 $n\ge1$ 取 $z_n$ 使 $Tz_n=y_n-y_0$ 且 $\lV{}z_n\rV\le{}M\lV{}y_n-y_0\rV$, 令 $x_n=x_0+z_n$. 则 $Tx_n=y_n$, 且 $\lV{}z_n\rV\to0$, 故 $x_n\to{}x_0$.

存在 $N_0$ 使 $n\ge{}N_0$ 时 $\lV{}y_0\rV\le2\lV{}y_n\rV$ 且 $\lV{}y_n-y_0\rV\le\lV{}y_n\rV+\lV{}y_0\rV\le3\lV{}y_n\rV$, 于是

$$
\lV{}x_n\rV\le{}M\lV{}y_0\rV+M\lV{}y_n-y_0\rV\le5M\lV{}y_n\rV.
$$

对 $\{0,1,\ld,N_0-1\}$ 这有限个下标另定常数, 令 $N=\max\{5M,\max_{n<{}N_0}\lV{}x_n\rV/\lV{}y_n\rV\}$, 则 $\lV{}x_n\rV\le{}N\lV{}y_n\rV$ 对一切 $n$ 成立.

$\bq$

## 3.2-7 (Fourier 变换的非满射性)

在**习题 2.5-6** 中证明了 Fourier 变换 $\cal{F}:f\mapsto\hat{f}$ 是从 $L^1(\bb{R})$ 到 $c_0(\bb{R})$ 的单射.

(i) 令 $f(x)=\chi_{[-n,n]}(x)\sin{}x$, 计算它的 Fourier 变换 $\hat{f}$.

(ii) 证明 $\cal{F}:f\mapsto\hat{f}$ 不是满射.

### 解答 3.2-7

这里 $\hat{f}(t)=\int_{\bb{R}}f(x)\rm{e}^{-\rm{i}2\pi{}tx}\rm{d}x$.

(i)

$$
\hat{f}(t)=\int_{-n}^{n}\sin{}x\,\rm{e}^{-\rm{i}2\pi{}tx}\rm{d}x=\fr1{\rm{i}}(\fr{\sin{}n(1-2\pi{}t)}{1-2\pi{}t}-\fr{\sin{}n(1+2\pi{}t)}{1+2\pi{}t}),\quad{}t\ne\pm\fr1{2\pi},
$$

在 $t=\pm\fr1{2\pi}$ 处按连续性补值, 即 $\hat{f}(\fr1{2\pi})=\fr1{\rm{i}}(n-\fr{\sin2n}{2})$, $\hat{f}(-\fr1{2\pi})=-\fr1{\rm{i}}(n-\fr{\sin2n}{2})$.

$\bq$

(ii) 若 $\cal{F}$ 满射, 则它是 Banach 空间 $L^1(\bb{R})$ 与 $c_0(\bb{R})$ 之间的有界线性双射, 由**定理 3.2.2 (Banach 逆算子定理)** 存在 $C>0$ 使

$$
\lV{}f\rV_1\le{}C\lV\hat{f}\rV_\infty,\quad\forall{}f\in{}L^1(\bb{R}).
$$

对 $L>0$ 取 $f_L(x)=\rm{e}^{\rm{i}x^2}\chi_{[0,L]}(x)$, 则 $\lV{}f_L\rV_1=L$, 而

$$
\hat{f}_L(t)=\int_0^L\rm{e}^{\rm{i}x^2-2\pi\rm{i}tx}\rm{d}x=\rm{e}^{-\rm{i}\pi^2t^2}\int_{-\pi{}t}^{L-\pi{}t}\rm{e}^{\rm{i}y^2}\rm{d}y.
$$

设 $a<{}b$ 为实数. 把 $[a,b]$ 分成落在 $[-1,1]$ 内的部分 (长度不超过 $2$) 与落在 $\lv{}y\rv\ge1$ 的部分; 在后一部分上取 $a,b$ 为该部分的端点, 则 $\lv{}a\rv,\lv{}b\rv\ge1$, 且由 $\rm{d}(\rm{e}^{\rm{i}y^2})=2\rm{i}y\,\rm{e}^{\rm{i}y^2}\rm{d}y$ 分部积分得

$$
\int_a^b\rm{e}^{\rm{i}y^2}\rm{d}y=[\fr{\rm{e}^{\rm{i}y^2}}{2\rm{i}y}]_a^b+\int_a^b\fr{\rm{e}^{\rm{i}y^2}}{2\rm{i}y^2}\rm{d}y,
$$

其模不超过 $\fr1{2\lv{}a\rv}+\fr1{2\lv{}b\rv}+\lv\int_a^b\fr{\rm{d}y}{2y^2}\rv\le\fr1{\lv{}a\rv}\le1$. 而这类部分至多两段, 于是

$$
\lv\int_a^b\rm{e}^{\rm{i}y^2}\rm{d}y\rv\le4,
$$

从而 $\lV\hat{f}_L\rV_\infty\le4$, 代入不等式得 $L\le4C$ 对一切 $L>0$ 成立, 矛盾. 故 $\cal{F}$ 不是满射.

$\bq$

## 3.2-9 (幂等算子的分解)

设 $X$ 为线性空间, $P$ 为 $X$ 上幂等算子.

(i) 证明: $I-P$ 也是 $X$ 上幂等算子.

(ii) 记 $L_P=\{x:Px=x\}$, $L_{I-P}=\{x:Px=0\}$. 证明:

$$
X=L_P\oplus{}L_{I-P}.
$$

(iii) 设 $E,L$ 是 $X$ 的线性子空间, 并且 $X=E\oplus{}L$, 作 $X$ 上的算子 $P_E$: 当 $x=y+z$ ($y\in{}E$, $z\in{}L$) 时规定 $P_Ex=y$. 证明: $P_E$ 是 $X$ 上幂等算子, 并且 $E=R(P_E)$, $L=\ker{}P_E$.

### 解答 3.2-9

(i) 由 $P^2=P$,

$$
(I-P)^2=I-2P+P^2=I-P,
$$

故 $I-P$ 幂等.

$\bq$

(ii) 任取 $x\in{}X$, 令 $y=Px$, $z=x-Px$. 则 $Py=P^2x=Px=y$, 故 $y\in{}L_P$; $Pz=Px-P^2x=0$, 故 $z\in{}L_{I-P}$; 且 $x=y+z$.

若 $x=y'+z'$, $y'\in{}L_P$, $z'\in{}L_{I-P}$, 则 $Px=Py'+Pz'=y'$, 故 $y'=Px$, $z'=x-Px$. 分解唯一, 即 $X=L_P\oplus{}L_{I-P}$.

$\bq$

(iii) $x$ 在 $E\oplus{}L$ 中的分解唯一, 故 $P_E$ 良定义. 若 $x=y+z$, $x'=y'+z'$, 则 $\alpha{}x+\beta{}x'=(\alpha{}y+\beta{}y')+(\alpha{}z+\beta{}z')$ 是 $\alpha{}x+\beta{}x'$ 的分解, 故 $P_E$ 线性.

对 $x=y+z$, $P_Ex=y=y+0$ 是 $y$ 的分解, 故 $P_E(P_Ex)=y=P_Ex$, 即 $P_E^2=P_E$.

$R(P_E)\subset{}E$ 显然; 反之 $y\in{}E$ 有 $P_Ey=y$, 故 $E\subset{}R(P_E)$. 又 $P_Ex=0$ 当且仅当 $x$ 的分解中 $y=0$, 即 $x\in{}L$, 故 $\ker{}P_E=L$.

$\bq$

## 3.2-12 (对偶泛函连续蕴涵算子有界)

设 $X,Y$ 都是 Banach 空间, $T$ 是 $X\mapsto{}Y$ 的线性算子. 证明: 如果对每个 $f\in{}Y^*$, $f(Tx)$ 作为空间 $X$ 上的泛函是连续线性泛函, 那么 $T\in{}B(X,Y)$.

### 解答 3.2-12

先证 $T$ 是闭算子. 设 $x_n\to{}x_0$ 于 $X$, $Tx_n\to{}y_0$ 于 $Y$. 对 $f\in{}Y^*$, 泛函 $x\mapsto{}f(Tx)$ 连续, 故 $f(Tx_n)\to{}f(Tx_0)$; 又 $f$ 连续, 故 $f(Tx_n)\to{}f(y_0)$. 于是 $f(Tx_0)=f(y_0)$ 对一切 $f\in{}Y^*$ 成立, 由**推论 2.3.2 (对偶空间分离空间中的点)** 得 $Tx_0=y_0$.

按**引理 3.2.4 (闭算子的序列刻画)**, $T$ 是闭算子. 其定义域 $X$ 是闭线性子空间, 由**定理 3.2.5 (闭图像定理)**, $T$ 连续, 即 $T\in{}B(X,Y)$.

$\bq$

## 3.2-13 (强范数下的算子有界性)

设 $(E,\lV\cdot\rV)$ 是 Banach 空间, $(F,\lV\cdot\rV_1)$ 是赋范线性空间. 若 $F$ 上有第二个范数 $\lV\cdot\rV_2$ 使得 $(F,\lV\cdot\rV_2)$ 是 Banach 空间, 且 $\lV\cdot\rV_2$ 强于 $\lV\cdot\rV_1$, 证明: 任何 $E\mapsto(F,\lV\cdot\rV_1)$ 的有界线性算子 $T$ 也是 $E\mapsto(F,\lV\cdot\rV_2)$ 上的有界线性算子.

### 解答 3.2-13

设 $T$ 关于 $\lV\cdot\rV_1$ 有界. 由**定义 3.2.2 (范数的强弱与等价)**, 存在 $c>0$ 使

$$
\lV{}y\rV_1\le{}c\lV{}y\rV_2,\quad\forall{}y\in{}F.
$$

证 $T$ 关于 $\lV\cdot\rV_2$ 闭. 设 $x_n\to{}x_0$ 于 $E$, $Tx_n\to{}y_0$ 于 $\lV\cdot\rV_2$. 则 $\lV{}Tx_n-y_0\rV_1\le{}c\lV{}Tx_n-y_0\rV_2\to0$, 即 $Tx_n\to{}y_0$ 于 $\lV\cdot\rV_1$; 又 $T$ 关于 $\lV\cdot\rV_1$ 连续, 故 $Tx_n\to{}Tx_0$ 于 $\lV\cdot\rV_1$, 从而 $Tx_0=y_0$.

$E$ 与 $(F,\lV\cdot\rV_2)$ 都是 Banach 空间, 由**定理 3.2.5 (闭图像定理)**, $T$ 关于 $\lV\cdot\rV_2$ 有界.

$\bq$

## 3.2-14 ($L^2[0,1]$ 上的算子限制到 $C[0,1]$)

设 $T$ 是 $L^2[0,1]$ 上有界线性算子. 如果 $T$ 把 $L^2[0,1]$ 中连续函数映射成连续函数, 证明: $T$ 是 $C[0,1]$ 上有界线性算子.

### 解答 3.2-14

记 $S=T|_{C[0,1]}$, 它是 $C[0,1]$ 到自身的线性算子. 由题设 $S$ 的值域含于 $C[0,1]$.

证 $S$ 闭. 设 $f_n\to{}f$ 于 $C[0,1]$, $Sf_n\to{}g$ 于 $C[0,1]$. 由

$$
\lV{}f_n-f\rV_2\le\lV{}f_n-f\rV_\infty\to0,\quad\lV{}Sf_n-g\rV_2\le\lV{}Sf_n-g\rV_\infty\to0,
$$

得 $f_n\to{}f$ 与 $Sf_n\to{}g$ 都于 $L^2[0,1]$ 成立; 又 $T$ 在 $L^2[0,1]$ 上连续, 故 $Tf_n\to{}Tf$ 于 $L^2[0,1]$, 结合极限唯一性得 $Tf=g$, 即 $Sf=g$.

$C[0,1]$ 是 Banach 空间, 由**定理 3.2.5 (闭图像定理)**, $S$ 有界, 于是

$$
\lV{}Tf\rV_\infty=\lV{}Sf\rV_\infty\le\lV{}S\rV\lV{}f\rV_\infty,\quad\forall{}f\in{}C[0,1],
$$

即 $T$ 是 $C[0,1]$ 上的有界线性算子.

$\bq$

## 3.2-15 (两个范数的强弱比较)

设 $X$ 为线性空间, $\lV\cdot\rV_1,\lV\cdot\rV_2$ 是 $X$ 上的两个范数. 如果凡对 $\lV\cdot\rV_1$ 为连续的线性泛函, 也为 $\lV\cdot\rV_2$ 连续, 那么存在数 $c>0$, 使得对一切 $x\in{}X$,

$$
\lV{}x\rV_1\le{}c\lV{}x\rV_2.
$$

### 解答 3.2-15

记 $X_1=(X,\lV\cdot\rV_1)$, $X_2=(X,\lV\cdot\rV_2)$, 其范数分别记 $\lV\cdot\rV_{1^*},\lV\cdot\rV_{2^*}$. 考虑恒等映射

$$
J:X_1^*\to{}X_2^*,\quad{}Jf=f.
$$

由题设 $J$ 的值域含于 $X_2^*$, 且 $J$ 线性.

证 $J$ 闭. 设 $f_n\to{}f$ 于 $X_1^*$, $Jf_n\to{}g$ 于 $X_2^*$. 对 $x\in{}X$,

$$
\lv{}f_n(x)-f(x)\rv\le\lV{}f_n-f\rV_{1^*}\lV{}x\rV_1\to0,\quad\lv{}f_n(x)-g(x)\rv\le\lV{}f_n-g\rV_{2^*}\lV{}x\rV_2\to0,
$$

故 $f(x)=g(x)$ 对一切 $x\in{}X$ 成立, 即 $Jf=g$.

$X_1^*,X_2^*$ 都是 Banach 空间, 由**定理 3.2.5 (闭图像定理)**, $J$ 有界, 即存在 $K>0$ 使

$$
\lV{}f\rV_{2^*}\le{}K\lV{}f\rV_{1^*},\quad\forall{}f\in{}X_1^*.
$$

对 $x\in{}X$, 由**推论 2.3.3 (范数是对偶单位球上的最大模)**,

$$
\lV{}x\rV_1=\max_{\lV{}f\rV_{1^*}=1}\lv{}f(x)\rv\le\max_{\lV{}f\rV_{1^*}=1}\lV{}f\rV_{2^*}\lV{}x\rV_2\le{}K\lV{}x\rV_2,
$$

取 $c=K$ 即得所证.

$\bq$

## 3.2-16 (共鸣定理中完备性假设的必要性)

举例说明共鸣定理中空间完备性的假设不可除去.

### 解答 3.2-16

取 $X=\{x\in\ell^2:\text{只有有限个非零坐标}\}$ 按 $\ell^2$ 范数, $Y=\bb{R}$. $X$ 不完备: 点列

$$
x^{(k)}=(1,\fr12,\ld,\fr1k,0,\ld)
$$

是 $X$ 中的 Cauchy 列, 它于 $\ell^2$ 收敛于 $x=(n^{-1})\notin{}X$.

在 $X$ 上定义线性泛函 $f_n(x)=nx_n$. 由 $\lv{}f_n(x)\rv\le{}n\lV{}x\rV_2$ 得 $f_n\in{}B(X,Y)$ 且 $\lV{}f_n\rV=n$, 因为 $f_n(e_n)=n$ 而 $\lV{}e_n\rV_2=1$; 故 $\sup_n\lV{}f_n\rV=\infty$.

另一方面, 任给 $x\in{}X$, 存在 $N$ 使 $n>N$ 时 $x_n=0$, 于是

$$
\sup_{n}\lv{}f_n(x)\rv=\max_{1\le{}n\le{}N}n\lv{}x_n\rv<\infty.
$$

即 $\{f_n\}$ 在每个 $x$ 处有界而算子范数无界. 这说明**定理 3.2.6 (共鸣定理)** 中 $X$ 的完备性不能去掉.

$\bq$

## 3.2-20 (Fourier 级数部分和的范数)

设 $C_{2\pi}$ 是直线上周期为 $2\pi$ 的连续函数全体组成的 Banach 空间. 对 $x(t)\in{}C_{2\pi}$ 令

$$
a_n=\fr1\pi\int_0^{2\pi}x(t)\cos{}nt\,\rm{d}t,\quad{}b_n=\fr1\pi\int_0^{2\pi}x(t)\sin{}nt\,\rm{d}t\quad(n=0,1,2,\ld),
$$

则 $x(t)$ 有 Fourier 展开

$$
x(t)\sim\fr{a_0}{2}+\sum_{n=1}^{\infty}(a_n\cos{}nt+b_n\sin{}nt).
$$

记部分和 $S_n(x)(t)=\fr{a_0}{2}+\sum_{k=1}^{n}(a_k\cos{}kt+b_k\sin{}kt)$, 证明:

(i) $S_n(x)(s)=\fr1{2\pi}\int_0^{2\pi}x(t)\fr{\sin((2n+1)(t-s)/2)}{\sin((t-s)/2)}\rm{d}t$.

(ii) $S_n$ 是从 $C_{2\pi}$ 到 $C_{2\pi}$ 的有界线性算子, 并且 $\lV{}S_n\rV=\fr1\pi\int_0^{\pi}\lv\fr{\sin(2n+1)t}{\sin{}t}\rv\rm{d}t$.

(iii) $\lim_{n\to\infty}\lV{}S_n\rV=\infty$.

(iv) 存在连续周期函数, 其 Fourier 级数不是一致收敛的.

(v) 将 $S_n$ 看成从 $L^1[0,2\pi]$ 到 $L^1[0,2\pi]$ 的线性算子, 利用同样的方法证明: 存在可积函数, 其 Fourier 级数在 $L^1[0,2\pi]$ 中不是收敛的.

### 解答 3.2-20

(i) 由 $\cos$ 的和差公式,

$$
a_k\cos{}ks+b_k\sin{}ks=\fr1\pi\int_0^{2\pi}x(t)\cos{}k(t-s)\rm{d}t\quad(k\ge1),
$$

且 $\fr{a_0}{2}=\fr1{2\pi}\int_0^{2\pi}x(t)\rm{d}t$, 故

$$
S_n(x)(s)=\fr1{2\pi}\int_0^{2\pi}x(t)[1+2\sum_{k=1}^{n}\cos{}k(t-s)]\rm{d}t.
$$

由几何和

$$
\sum_{k=-n}^{n}\rm{e}^{\rm{i}ku}=\fr{\rm{e}^{\rm{i}(n+1)u}-\rm{e}^{-\rm{i}nu}}{\rm{e}^{\rm{i}u}-1}=\fr{\sin((2n+1)u/2)}{\sin(u/2)}
$$

取实部得

$$
1+2\sum_{k=1}^{n}\cos{}ku=\fr{\sin((2n+1)u/2)}{\sin(u/2)},\quad{}u\notin2\pi\bb{Z},
$$

右端在 $u\in2\pi\bb{Z}$ 处按连续性取值为 $2n+1$. 记 $D_n(u)=1+2\sum_{k=1}^{n}\cos{}ku$, 代入得所证等式.

$\bq$

(ii) 由 (i), $S_n$ 是线性算子. 任给 $x\in{}C_{2\pi}$,

$$
\lv{}S_nx(s)\rv\le\fr1{2\pi}\int_0^{2\pi}\lv{}x(t)\rv\lv{}D_n(t-s)\rv\rm{d}t\le\lV{}x\rV_\infty\fr1{2\pi}\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u,
$$

其中末一步对 $t$ 作代换 $u=t-s$ 并用 $D_n$ 的 $2\pi$ 周期性.
故 $S_n$ 有界; $S_nx$ 连续且以 $2\pi$ 为周期, 即 $S_n$ 是 $C_{2\pi}$ 到 $C_{2\pi}$ 的有界线性算子.

反之设 $\ep>0$. $D_n$ 在 $[0,2\pi]$ 上连续, 故存在连续函数 $g$, $\lv{}g\rv\le1$, 使

$$
\int_0^{2\pi}\lv{}g(t)-\op{sgn}{}D_n(t-s_0)\rv\lv{}D_n(t-s_0)\rv\rm{d}t<\ep.
$$

由 $\lv\op{sgn}{}D_n\rv\le1$ 得

$$
\lv{}S_ng(s_0)-\fr1{2\pi}\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u\rv<\ep.
$$

于是

$$
\lV{}S_n\rV\ge\lv{}S_ng(s_0)\rv\ge\fr1{2\pi}\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u-\ep.
$$

令 $\ep\to0$ 得

$$
\lV{}S_n\rV=\fr1{2\pi}\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u=\fr1\pi\int_0^{\pi}\lv\fr{\sin(2n+1)u}{\sin{}u}\rv\rm{d}u,
$$

最后一步作代换 $u=2v$ 并用 $D_n(2v)=\fr{\sin(2n+1)v}{\sin{}v}$.

$\bq$

(iii) 由 $\lv\sin{}t\rv\le{}t$ ($0\le{}t\le\pi$) 得

$$
\lV{}S_n\rV\ge\fr1\pi\int_0^{\pi}\fr{\lv\sin(2n+1)t\rv}{t}\rm{d}t\overset{s=(2n+1)t}{=}\fr1\pi\int_0^{(2n+1)\pi}\fr{\lv\sin{}s\rv}{s}\rm{d}s.
$$

在每个 $[k\pi+\pi/6,k\pi+5\pi/6]$ ($k=0,1,\ld,2n$) 上有 $\lv\sin{}s\rv\ge\fr12$, 故

$$
\int_0^{(2n+1)\pi}\fr{\lv\sin{}s\rv}{s}\rm{d}s\ge\sum_{k=0}^{2n}\fr12\cdot\fr{\pi/3}{(k+1)\pi}=\fr16\sum_{k=0}^{2n}\fr1{k+1}\ge\fr16\ln(2n+2).
$$

于是 $\lV{}S_n\rV\ge\fr1{6\pi}\ln(2n+2)\to\infty$.

$\bq$

(iv) 设每个 $x\in{}C_{2\pi}$ 的 Fourier 级数都一致收敛, 则每个 $\{S_nx\}$ 在 $C_{2\pi}$ 中收敛, 从而 $\sup_n\lV{}S_nx\rV_\infty<\infty$. 由**定理 3.2.6 (共鸣定理)** (取 $X=Y=C_{2\pi}$, $T_n=S_n$), 有 $\sup_n\lV{}S_n\rV<\infty$, 与 (iii) 矛盾. 故存在连续周期函数, 其 Fourier 级数不是一致收敛的.

$\bq$

(v) 对 $x\in{}L^1[0,2\pi]$,

$$
\lV{}S_nx\rV_1\le\fr1{2\pi}\int_0^{2\pi}\int_0^{2\pi}\lv{}x(t)\rv\lv{}D_n(t-s)\rv\rm{d}t\,\rm{d}s=\lV{}x\rV_1\fr1{2\pi}\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u,
$$

故 $S_n$ 是 $L^1[0,2\pi]$ 到自身的有界线性算子.

取 $x_\ep=\fr1{2\ep}\chi_{(-\ep,\ep)}$, 则 $\lV{}x_\ep\rV_1=1$. $D_n$ 在 $[0,2\pi]$ 上一致连续, 故

$$
\lV{}S_nx_\ep-\fr1{2\pi}D_n\rV_1\to0\quad(\ep\to0),
$$

于是

$$
\lV{}S_n\rV_{L^1\to{}L^1}\ge\lim_{\ep\to0}\lV{}S_nx_\ep\rV_1=\fr1{2\pi}\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u=\lV{}S_n\rV,
$$

右端由 (iii) 趋于 $\infty$.

设每个 $f\in{}L^1[0,2\pi]$ 的 Fourier 级数都在 $L^1[0,2\pi]$ 中收敛, 则 $\sup_n\lV{}S_nf\rV_1<\infty$ 对每个 $f$ 成立. 由**定理 3.2.6 (共鸣定理)** (取 $X=Y=L^1[0,2\pi]$), $\sup_n\lV{}S_n\rV_{L^1\to{}L^1}<\infty$, 与上式矛盾. 故存在可积函数, 其 Fourier 级数在 $L^1[0,2\pi]$ 中不收敛.

$\bq$

## 3.2-21 (Fourier 级数映射的非满射性)

在**习题 2.5-15** 中证明了 Fourier 级数 $f\mapsto\{\hat{f}(n)\}_{n\in\bb{Z}}$ 是从 $L^1([0,2\pi])$ 到 $c_0(\bb{Z})$ 的单射, 证明这个映射不是满射.

### 解答 3.2-21

记该映射为 $\tau$, $\hat{f}(n)=\fr1{2\pi}\int_0^{2\pi}f(t)\rm{e}^{-\rm{i}nt}\rm{d}t$. 由 $\lv\hat{f}(n)\rv\le\lV{}f\rV_1/(2\pi)$ 知 $\tau$ 是有界线性算子.

若 $\tau$ 满射, 则由**定理 3.2.2 (Banach 逆算子定理)**, 存在 $C>0$ 使

$$
\lV{}f\rV_1\le{}C\lV\hat{f}\rV_\infty,\quad\forall{}f\in{}L^1([0,2\pi]).
$$

取 $f=D_n$ ($n\ge1$). 由

$$
D_n(u)=\sum_{k=-n}^{n}\rm{e}^{\rm{i}ku}=\fr{\sin((2n+1)u/2)}{\sin(u/2)}
$$

得 $\hat{D}_n(k)=1$ ($\lv{}k\rv\le{}n$), 其余 Fourier 系数为零, 故 $\lV\hat{D}_n\rV_\infty=1$. 而由**习题 3.2-20** 的 (ii) 与 (iii),

$$
\lV{}D_n\rV_1=\int_0^{2\pi}\lv{}D_n(u)\rv\rm{d}u=2\pi\lV{}S_n\rV\to\infty,
$$

取 $n$ 充分大即与 $\lV{}D_n\rV_1\le{}C$ 矛盾. 故 $\tau$ 不是满射.

$\bq$
