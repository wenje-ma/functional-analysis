# week4

> **定义 1.1.1 (度量空间)**
> 
> 设 $X$ 是一个非空集合, 若对于 $X$ 中任意两个元素 $x,y$, 有一个实数 $d(x,y)$ 与它们对应, 而且满足: (i) $d(x,y)\ge0$, $d(x,y)=0$ 当且仅当 $x=y$; (ii) $d(x,y)=d(y,x)$; (iii) $d(x,y)\le{}d(x,z)+d(z,y)$, 则称 $(X,d)$ 是度量空间.

> **定义 1.1.2 (极限)**
> 
> 设 $(X,d)$ 是度量空间, $\{x_n\}\subset{}X$, $x_0\in{}X$. 若 $\lim_{n\to\infty}d(x_n,x_0)=0$, 则称点列 $\{x_n\}$ 按度量 $d$ 收敛于 $x_0$.

> **习题 1.2-13 (内积空间的可数直和)**
> 
> 设 $R_n$ 都是内积空间, $R=\{\{x_n\}:x_n\in{}R_n,\sum_n\left\|x_n\right\|^2<\infty\}$ 按 $\lang\{x_n\},\{y_n\}\rang=\sum_n\lang{}x_n,y_n\rang$ 成为内积空间; 若每个 $R_n$ 是 Hilbert 空间, 则 $R$ 也是 Hilbert 空间.

> **定义 1.2.1 (Hamel 基与维数)**
> 
> 线性空间 $X$ 上的一个极大线性无关组称为 $X$ 的一组 Hamel 基; 若 Hamel 基中只有有限个元素, 则称 $X$ 是有限维线性空间.

> **定义 1.2.2 (半范数与范数)**
> 
> 设 $X$ 是 $\mathbb{K}$ 上的线性空间. 若每个 $x\in{}X$ 对应实数 $\left\|x\right\|$, 满足 (i) $\left\|x\right\|\ge0$; (ii) $\left\|\alpha{}x\right\|=\left|\alpha\right|\left\|x\right\|$; (iii) $\left\|x+y\right\|\le\left\|x\right\|+\left\|y\right\|$, 则称 $\left\|\cdot\right\|$ 为半范数. 若还满足 $\left\|x\right\|=0\Leftrightarrow{}x=0$, 则称 $\left\|\cdot\right\|$ 为范数, $(X,\left\|\cdot\right\|)$ 称为赋范线性空间. 范数诱导度量 $d(x,y)=\left\|x-y\right\|$, 且 $\left\|\cdot\right\|$ 在该度量拓扑下连续.

> **定理 1.2.2 (Pythagoras 定理)**
> 
> 对内积空间 $H$ 中两个元素 $x,y$, 若 $x\perp{}y$, 则 $\left\|x+y\right\|^2=\left\|x\right\|^2+\left\|y\right\|^2$.

> **定义 1.2.3 (内积空间)**
> 
> 记 $\mathbb{K}$ 是实数域 $\mathbb{R}$ 或复数域 $\mathbb{C}$. 对于 $\mathbb{K}$ 上的线性空间 $H$, 如果任何两个向量 $x,y$ 都对应一个数 $\lang{}x,y\rang\in\mathbb{K}$, 满足: (i) 共轭对称性 $\lang{}x,y\rang=\overline{\lang{}y,x\rang}$; (ii) 对第一变元的线性性 $\lang\alpha{}x+\beta{}y,z\rang=\alpha\lang{}x,z\rang+\beta\lang{}y,z\rang$; (iii) 正定性 $\lang{}x,x\rang\ge0$ 且 $\lang{}x,x\rang=0$ 当且仅当 $x=0$, 则称 $\lang\cdot,\cdot\rang$ 是 $H$ 中的内积, 称 $H$ 是内积空间.

> **引理 1.2.3 (Cauchy-Schwarz 不等式)**
> 
> 对内积空间中任意 $x,y$, 成立 $\left|\lang{}x,y\rang\right|^2\le\lang{}x,x\rang\lang{}y,y\rang$.

> **例 1.2.12 ($C[a,b]$ 是 Banach 空间)**
> 
> 有限闭区间 $[a,b]$ 上的连续函数空间 $C[a,b]$ 按范数 $\left\|f\right\|=\max_{x\in[a,b]}\left|f(x)\right|$ 是 Banach 空间.

> **定理 1.3.2 (标准正交基的等价条件)**
> 
> 设 $\mathfrak{F}=\{e_\lambda:\lambda\in\Lambda\}$ 是 Hilbert 空间 $H$ 中的标准正交系, 下列命题等价: (i) 对任意 $x\in{}H$, $x=\sum_{\lambda\in\Lambda}\lang{}x,e_\lambda\rang{}e_\lambda$; (ii) $\overline{\operatorname{span}\{e_\lambda:\lambda\in\Lambda\}}=H$; (iii) $\mathfrak{F}$ 是完全的, 即若 $x\in{}H$ 满足 $x\perp{}e_\lambda$ ($\forall\lambda\in\Lambda$), 则 $x=0$; (iv) $\mathfrak{F}$ 是完备的, 即对任意 $x\in{}H$, Parseval 等式 $\left\|x\right\|^2=\sum_{\lambda\in\Lambda}\left|\lang{}x,e_\lambda\rang\right|^2$ 成立. 满足上述条件之一的标准正交系称为 $H$ 中的标准正交基.

> **定理 1.3.3 (标准正交系可扩张为标准正交基)**
> 
> Hilbert 空间 $H$ 中的任意标准正交系都可扩张为 $H$ 的一组标准正交基.

> **例 1.3.9 (Hermite 多项式构成完备正交系)**
> 
> 令 $H_n(t)=(-1)^n\mathrm{e}^{t^2}\frac{\mathrm{d}^n}{\mathrm{d}t^n}\mathrm{e}^{-t^2}$ 为 Hermite 多项式, 则加权多项式族 $\psi_n(t)=(2^nn!\sqrt\pi)^{-1/2}\mathrm{e}^{-t^2/2}H_n(t)$ 组成 $L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 中的完备标准正交系; 特别地, 多项式族关于权 $\mathrm{e}^{-t^2}$ 正交且完备.

> **定义 1.4.1 (内点, 内部与开集)**
> 
> 设 $A$ 是度量空间 $(X,d)$ 的点集, $x_0\in{}A$. 若存在 $r>0$ 使 $\{x:d(x,x_0)<{}r\}\subset{}A$, 则称 $x_0$ 是 $A$ 的内点; $A$ 的内点全体称为 $A$ 的内部; 若 $A$ 中每点都是内点, 则称 $A$ 是开集.

> **引理 1.4.1 (基本点列与完备性)**
> 
> 设 $X$ 是度量空间, 则: (i) 基本点列是有界的; (ii) 若 $X$ 完备, 则点列收敛当且仅当它是基本点列; (iii) 完备度量空间的闭子集是完备的.

> **命题 1.4.1 (可分空间的子空间可分)**
> 
> 设 $(X,d)$ 可分, $A\subset{}X$, 则 $(A,d)$ 也是可分的.

> **定理 1.4.1 (连续映射的等价条件)**
> 
> 设 $f:X\to{}Y$ 是度量空间之间的映射, 下列条件等价: (i) $f$ 连续; (ii) $Y$ 中任一开集 $O$ 的原像 $f^{-1}(O)$ 是 $X$ 中的开集; (iii) $Y$ 中任一闭集 $F$ 的原像 $f^{-1}(F)$ 是 $X$ 中的闭集.

> **注 1.4.1 ($L^{p}$ 中的稠密子集)**
> 
> (i) $L^p(\mathbb{R}^n)$ ($1\le{}p<\infty$) 中的简单函数全体, 阶梯函数全体以及 $C_c^\infty(\mathbb{R}^n)$ 均是稠密子集; (ii) 在 $L^\infty[a,b]$ 中只有简单函数全体稠密.

> **例 1.4.1 (开球是开集)**
> 
> 度量空间中开球 $O(x_0,r)=\{x:d(x,x_0)<{}r\}$ 是开集.

> **例 1.4.2 (闭球是闭集)**
> 
> 度量空间中闭球 $B(x_0,r)=\{x:d(x,x_0)\le{}r\}$ 是闭集.

> **定义 1.4.3 (极限点, 导集, 闭包与闭集)**
> 
> (i) 若存在异于 $x_0$ 的点列 $x_n\to{}x_0$, 则 $x_0$ 是 $A$ 的极限点; (ii) 极限点全体记为导集 $A'$, 闭包 $\overline{A}=A\cup{}A'$; (iii) 若 $A'\subset{}A$, 则称 $A$ 是闭集.

> **例 1.4.3 (距离函数连续)**
> 
> 设 $F$ 是度量空间 $(X,d)$ 的非空子集, $d(x,F)=\inf_{z\in{}F}d(x,z)$. 由三角不等式得 $\left|d(x_1,F)-d(x_2,F)\right|\le{}d(x_1,x_2)$, 故 $x\mapsto{}d(x,F)$ 连续且一致连续.

> **定义 1.4.5 (稠密性)**
> 
> 在度量空间 $(X,d)$ 中, 对于 $X$ 中一个子集 $A$, 称 $A$ 在 $X$ 中稠密是指 $X\subset\overline{A}$ (即 $\overline{A}=X$).

> **例 1.4.5 (Weierstrass 第一逼近定理)**
> 
> 有界闭区间 $[a,b]$ 上, 多项式全体 $P$ 在 $C[a,b]$ 中稠密.

> **定义 1.4.6 (可分性)**
> 
> 若度量空间 $X$ 中存在可数稠密子集, 则称 $X$ 是可分空间.

> **定义 1.4.7 (完备性)**
> 
> (i) 若 $\{x_n\}$ 满足: 对任意 $\varepsilon>0$, 存在 $N$, 使 $n,m\ge{}N$ 时 $d(x_n,x_m)<\varepsilon$, 则称 $\{x_n\}$ 是基本点列 (Cauchy 点列); (ii) 若每个基本点列都收敛, 则称 $X$ 完备; (iii) 完备赋范线性空间称为 Banach 空间; (iv) 完备内积空间称为 Hilbert 空间.

> **例 1.4.9 ($C$ 与 $L^{p}$ 的可分性)**
> 
> $C[a,b]$ 和 $L^p[a,b]$ ($1\le{}p<\infty$) 是可分空间.

> **例 1.4.10 ($l^{\infty}$ 不可分)**
> 
> 有界数列空间 $l^\infty$ 是不可分的.

> **例 1.4.11 ($L^{\infty}$ 不可分)**
> 
> $L^\infty[a,b]$ 是不可分的.

> **例 1.4.13 ($L^{p}(E)$ 是 Banach 空间)**
> 
> 设 $E$ 是 $\mathbb{R}^n$ 的 Lebesgue 可测集, 则 $L^p(E)$ ($1\le{}p<\infty$) 是 Banach 空间; 特别地, $L^2(E)$ 是 Hilbert 空间.

> **定义 1.5.1 (不动点)**
> 
> 设 $X$ 为集合, $\varphi:X\to{}X$. 若 $x^*\in{}X$ 使 $\varphi(x^*)=x^*$, 则称 $x^*$ 是 $\varphi$ 的不动点.

> **定理 1.5.1 (Banach 不动点定理)**
> 
> 设 $X$ 是完备度量空间, $\varphi:X\to{}X$ 是压缩映射, 则 $\varphi$ 在 $X$ 中有唯一不动点 $x^*$; 对任意初值 $x_0$, 迭代 $x_n=\varphi^n(x_0)$ 收敛于 $x^*$, 且 $d(x^*,x_n)\le\frac{\alpha^n}{1-\alpha}d(x_1,x_0)$.

> **注 1.5.1 (迭代法的误差估计)**
> 
> 在**定理 1.5.1 (Banach 不动点定理)** 的证明中, 令误差不等式两端取极限可得 $d(x^*,x_n)\le\frac{\alpha^n}{1-\alpha}d(x_1,x_0)$.

> **定义 1.5.2 (压缩映射)**
> 
> 设 $(X,d)$ 是度量空间, $\varphi:X\to{}X$. 若存在 $0\le\alpha<1$, 使对一切 $x,y\in{}X$ 有 $d(\varphi(x),\varphi(y))\le\alpha{}d(x,y)$, 则称 $\varphi$ 是 $X$ 上的压缩映射, $\alpha$ 称为压缩系数.

> **定理 1.5.2 ($\varphi^{n}$ 压缩蕴含唯一不动点)**
> 
> 设完备度量空间 $X$ 上的映射 $\varphi$ 存在自然数 $n$, 使 $\varphi^n$ 是压缩映射, 则 $\varphi$ 在 $X$ 中有唯一不动点.

> **定理 1.5.3 (初值问题解的存在唯一性)**
> 
> 设 $f(x,y)$ 在区域 $D$ 上连续且关于 $y$ 满足 Lipschitz 条件 $\left|f(x,y_1)-f(x,y_2)\right|\le{}L\left|y_1-y_2\right|$, 则当 $h<\min\{a,\frac{\lambda}{M},\frac{1}{L}\}$ 时, 初值问题 $y'=f(x,y)$, $y(x_0)=y_0$ 在 $[x_0-h,x_0+h]$ 上有唯一解.

> **例 1.6.1 (有限维空间中相对列紧等价于有界)**
> 
> 在 $\mathbb{R}^n$ (及任意有限维赋范线性空间) 中, 子集 $A$ 是相对列紧集当且仅当 $A$ 是有界集; 有界闭集因此是紧集.

> **推论 1.6.3 (连续函数达到上下确界)**
> 
> 度量空间 $X$ 的紧子集 $K$ 上的连续函数 $f$ 有界, 且上, 下确界在 $K$ 上达到.

## 1.4.2 (定理: 有限维赋范线性空间与 $\mathbb{R}^{n}$ 的等价)

设 $X$ 是 $n$ 维赋范线性空间 (数域为 $\mathbb{R}$), 证明 $X$ 与 $\mathbb{R}^n$ 在范数意义下等价.

### 解答 1.4.2

欲证明 $X$ 与 $\mathbb{R}^n$ 在范数意义下等价, 即要证明存在正实数 $c_1,c_2$, 使得对 $X$ 中每个 $x=\sum_{i=1}^nx_ie_i$ 成立

$$
c_1\sqrt{\sum_{i=1}^n\left|x_i\right|^2}\le\left\|x\right\|\le{}c_2\sqrt{\sum_{i=1}^n\left|x_i\right|^2}.
$$

先建立坐标同构. 因 $X$ 是 $n$ 维线性空间, 依据**定义 1.2.1 (Hamel 基与维数)**, 可取 $X$ 的一组基 $e_1,e_2,\cdots,e_n$. 定义线性映射

$$
T\colon\mathbb{R}^n\to{}X,\quad{}T((x_1,x_2,\cdots,x_n))=\sum_{i=1}^nx_ie_i.
$$

由于 $\{e_i\}$ 是基, $T$ 是 $\mathbb{R}^n$ 到 $X$ 上的一一对应, 即线性同构.

再证明范数 $\left\|T(\cdot)\right\|$ 在 $\mathbb{R}^n$ 的单位球面上连续且恒正. 在 $\mathbb{R}^n$ 的单位球面 $S^{n-1}=\{(x_i):\sum_{i=1}^nx_i^2=1\}$ 上定义函数

$$
f((x_i))=\left\|T((x_i))\right\|=\left\|\sum_{i=1}^nx_ie_i\right\|.
$$

依据**定义 1.2.2 (半范数与范数)** 的说明, 范数 $\left\|\cdot\right\|$ 在所诱导的度量拓扑下连续. 下证 $T$ 连续: 对任意 $u,v\in\mathbb{R}^n$, 由**定义 1.2.2 (半范数与范数)** (iii) 的三角不等式与 (ii) 的齐次性,

$$
\left\|T(u-v)\right\|=\left\|\sum_{i=1}^n(u_i-v_i)e_i\right\|\le\sum_{i=1}^n\left|u_i-v_i\right|\left\|e_i\right\|.
$$

再由**引理 1.2.3 (Cauchy-Schwarz 不等式)** 应用于向量 $(\left|u_i-v_i\right|)$ 与 $(\left\|e_i\right\|)$, 右端不超过 $\sqrt{\sum_i\left\|e_i\right\|^2}\cdot\left\|u-v\right\|_2$, 故 $T$ 是 $\mathbb{R}^n$ 到 $X$ 的 Lipschitz 映射, 从而连续. 于是复合函数 $f=\left\|\cdot\right\|\circ{}T$ 是 $\mathbb{R}^n$ 上的连续函数. 又因 $\{e_i\}$ 线性无关, 对一切 $(x_i)\ne0$ 有 $\sum_ix_ie_i\ne0$, 故在 $S^{n-1}$ 上 $f>0$.

然后用紧性取上下确界. 由**例 1.6.1 (有限维空间中相对列紧等价于有界)**, $\mathbb{R}^n$ 中有界集相对列紧, 而 $S^{n-1}$ 是有界闭集, 故 $S^{n-1}$ 是紧集. 依据**推论 1.6.3 (连续函数达到上下确界)**, 连续函数 $f$ 在 $S^{n-1}$ 上同时达到下确界与上确界: 存在 $(x_i^0),(x_i^1)\in{}S^{n-1}$ 使

$$
c_1:=f((x_i^0))=\min_{(x_i)\in{}S^{n-1}}f((x_i))>0,\quad
c_2:=f((x_i^1))=\max_{(x_i)\in{}S^{n-1}}f((x_i)).
$$

于是对一切 $(x_i)\in{}S^{n-1}$ 有 $c_1\le{}f((x_i))\le{}c_2$.

最后由齐性推广到全空间. 对任意 $(x_i)\ne0$, 记 $r=\sqrt{\sum_ix_i^2}$, 则 $(x_i)/r\in{}S^{n-1}$. 依据**定义 1.2.2 (半范数与范数)** 中的齐次性 $\left\|\alpha{}x\right\|=\left|\alpha\right|\left\|x\right\|$, 有

$$
\left\|T((x_i))\right\|=r\left\|T((x_i)/r)\right\|,\quad{}c_1\le\left\|T((x_i)/r)\right\|\le{}c_2,
$$

故 $c_1r\le\left\|T((x_i))\right\|\le{}c_2r$, 即

$$
c_1\sqrt{\sum_{i=1}^n\left|x_i\right|^2}\le\left\|\sum_{i=1}^nx_ie_i\right\|\le{}c_2\sqrt{\sum_{i=1}^n\left|x_i\right|^2}.
$$

该不等式对 $(x_i)=0$ 也平凡成立. 故 $X$ 上的范数与 $\mathbb{R}^n$ 上的 Euclid 范数互相控制, 即二者在范数意义下等价.

$\blacksquare$

## 1.4-2 (闭集的递减开集邻域列)

设 $B$ 是度量空间中的闭集, 证明存在一个递减开集列 $\{O_1,O_2,\cdots,O_n,\cdots\}$, 使得每个 $O_n$ 包含 $B$ 且 $\bigcap_{n=1}^{\infty}O_n=B$.

### 解答 1.4-2

对每个正整数 $n$, 令

$$
O_n=\{x\in{}X:d(x,B)<\frac1n\}.
$$

先证每个 $O_n$ 是开集. 依据**例 1.4.3 (距离函数连续)**, 函数 $x\mapsto{}d(x,B)$ 是 $X$ 上的连续函数. 而区间 $(-\infty,\frac1n)$ 是 $\mathbb{R}$ 中的开集, 依据**定理 1.4.1 (连续映射的等价条件)**, 开集的原像 $O_n=(d(\cdot,B))^{-1}((-\infty,\frac1n))$ 是 $X$ 中的开集.

再证 $\{O_n\}$ 递减且每个 $O_n$ 包含 $B$. 因 $\frac1{n+1}<\frac1n$, 故 $d(x,B)<\frac1{n+1}$ 蕴含 $d(x,B)<\frac1n$, 即 $O_{n+1}\subset{}O_n$, 故 $\{O_n\}$ 是递减开集列. 又对任意 $x\in{}B$, 由下确界定义 $d(x,B)=\inf_{z\in{}B}d(x,z)\le{}d(x,x)=0$, 故 $d(x,B)=0<\frac1n$, 从而 $x\in{}O_n$, 即 $B\subset{}O_n$ 对一切 $n$ 成立.

最后证 $\bigcap_nO_n\subset{}B$. 设 $x\in\bigcap_{n=1}^{\infty}O_n$, 则 $d(x,B)<\frac1n$ 对一切 $n$ 成立, 令 $n\to\infty$ 得 $d(x,B)=0$. 由下确界定义, 对每个 $n$ 存在 $z_n\in{}B$ 使 $d(x,z_n)<\frac1n$, 故 $z_n\to{}x$. 依据**定义 1.4.3 (极限点, 导集, 闭包与闭集)**, $x$ 是 $B$ 的极限点, 故 $x\in{}B'$. 又 $B$ 是闭集, 依据**定义 1.4.3 (极限点, 导集, 闭包与闭集)** (iii), 闭集满足 $B'\subset{}B$, 故 $x\in{}B$. 于是 $\bigcap_nO_n\subset{}B$.

综合上面两段, $B\subset\bigcap_nO_n\subset{}B$, 故 $\bigcap_{n=1}^{\infty}O_n=B$.

$\blacksquare$

## 1.4-4 (两不相交集合的分离开集)

设 $E,F$ 是度量空间 $X$ 中的两个子集并且 $d(E,F)\stackrel{\mathrm{def}}{=}\inf_{x\in{}E,y\in{}F}d(x,y)>0$. 证明: 存在两个互不相交的开集 $O,G$ 分别包含 $E$ 和 $F$.

### 解答 1.4-4

记 $\delta=d(E,F)>0$, 令

$$
O=\{x\in{}X:d(x,E)<\frac{\delta}{2}\},\quad
G=\{x\in{}X:d(x,F)<\frac{\delta}{2}\}.
$$

先验证 $O,G$ 是开集且分别包含 $E,F$. 依据**例 1.4.3 (距离函数连续)**, $x\mapsto{}d(x,E)$ 与 $x\mapsto{}d(x,F)$ 都是连续函数. 依据**定理 1.4.1 (连续映射的等价条件)**, 开区间 $(-\infty,\frac{\delta}{2})$ 在这两个连续函数下的原像 $O,G$ 都是 $X$ 中的开集. 对任意 $x\in{}E$, 由下确界定义 $d(x,E)=\inf_{z\in{}E}d(x,z)\le{}d(x,x)=0$, 故 $d(x,E)=0<\frac{\delta}{2}$, 即 $x\in{}O$, 从而 $E\subset{}O$; 同理 $F\subset{}G$.

再证 $O\cap{}G=\emptyset$. 反设存在 $x\in{}O\cap{}G$, 则 $d(x,E)<\frac{\delta}{2}$ 且 $d(x,F)<\frac{\delta}{2}$. 由下确界定义, 存在 $y\in{}E$ 与 $z\in{}F$ 使 $d(x,y)<\frac{\delta}{2}$ 与 $d(x,z)<\frac{\delta}{2}$. 依据**定义 1.1.1 (度量空间)** (iii) 中的三角不等式,

$$
d(y,z)\le{}d(y,x)+d(x,z)<\frac{\delta}{2}+\frac{\delta}{2}=\delta.
$$

但 $y\in{}E$, $z\in{}F$, 故 $\delta=\inf_{u\in{}E,v\in{}F}d(u,v)\le{}d(y,z)$, 这与 $d(y,z)<\delta$ 矛盾. 故 $O\cap{}G=\emptyset$.

于是 $O,G$ 是分别包含 $E,F$ 的两个互不相交的开集.

$\blacksquare$

## 1.4-5 (上半连续与水平集闭)

设 $f(x)$ 是度量空间 $X$ 上的实函数. 如果对于任意点 $x_0\in{}X$, 有

$$
\lim_{r\to0}\sup_{x\in{}O(x_0,r)}f(x)\le{}f(x_0),
$$

就称 $f(x)$ 在 $X$ 上是上半连续的. 证明: 当 $f(x)$ 是 $X$ 上的上半连续函数时, 对任何常数 $a$, 集合 $X(f\ge{}a)\stackrel{\mathrm{def}}{=}\{x:f(x)\ge{}a\}$ 是闭集. 反之也真.

### 解答 1.4-5

先证 $\Rightarrow$ (上半连续蕴含 $X(f\ge{}a)$ 闭). 固定常数 $a$. 依据闭集与补集开集, 要证 $X(f\ge{}a)$ 闭, 只须证其补集 $X\setminus{}X(f\ge{}a)$ 是开集. 任取 $x_0\notin{}X(f\ge{}a)$, 即 $f(x_0)<{}a$. 由上半连续定义,

$$
\lim_{r\to0}\sup_{x\in{}O(x_0,r)}f(x)\le{}f(x_0)<{}a.
$$

由上式左端的极限严格小于 $a$, 存在 $r_0>0$ 使 $\sup_{x\in{}O(x_0,r_0)}f(x)<{}a$, 即对一切 $x\in{}O(x_0,r_0)$ 有 $f(x)<{}a$, 故 $O(x_0,r_0)\subset{}X\setminus{}X(f\ge{}a)$. 依据**例 1.4.1 (开球是开集)**, $O(x_0,r_0)$ 是开集, 故 $x_0$ 是其内点 (依据**定义 1.4.1 (内点, 内部与开集)**). 由于 $x_0$ 任取, $X\setminus{}X(f\ge{}a)$ 是开集, 故 $X(f\ge{}a)$ 是闭集.

再证 $\Leftarrow$ (水平集对一切 $a$ 闭蕴含上半连续). 固定 $x_0\in{}X$. 对任意实数 $a>f(x_0)$, 因 $f(x_0)<{}a$, 故 $x_0\notin{}X(f\ge{}a)$. 由假设 $X(f\ge{}a)$ 是闭集, 依据闭集与补集开集, 其补集 $X\setminus{}X(f\ge{}a)$ 是开集; 而 $x_0$ 属于该开集, 依据**定义 1.4.1 (内点, 内部与开集)**, 存在 $r_0>0$ 使 $O(x_0,r_0)\subset{}X\setminus{}X(f\ge{}a)$, 即对一切 $x\in{}O(x_0,r_0)$ 有 $f(x)<{}a$, 从而

$$
\sup_{x\in{}O(x_0,r_0)}f(x)\le{}a.
$$

注意 $\lim_{r\to0}\sup_{x\in{}O(x_0,r)}f(x)=\inf_{r>0}\sup_{x\in{}O(x_0,r)}f(x)$, 它关于 $r_0$ 是递减的, 故

$$
\lim_{r\to0}\sup_{x\in{}O(x_0,r)}f(x)\le\sup_{x\in{}O(x_0,r_0)}f(x)\le{}a.
$$

上式对一切 $a>f(x_0)$ 成立, 令 $a\downarrow{}f(x_0)$ 得 $\lim_{r\to0}\sup_{x\in{}O(x_0,r)}f(x)\le{}f(x_0)$, 这正是 $f$ 在 $x_0$ 处上半连续. 由 $x_0$ 任取, $f$ 在 $X$ 上上半连续.

$\blacksquare$

## 1.4-7 (可分空间开覆盖有可列子覆盖)

设 $X$ 是可分的度量空间, $A\subset{}X$, $\{O_\lambda:\lambda\in\Lambda\}$ 是 $A$ 的开覆盖. 证明: 可从 $\{O_\lambda:\lambda\in\Lambda\}$ 中选出至多可列个开集 $\{O_{\lambda_n}\}$, 使得 $\bigcup_nO_{\lambda_n}\supset{}A$.

### 解答 1.4-7

先取可数稠密子集. 因 $X$ 可分, 依据**定义 1.4.6 (可分性)**, 存在可数子集 $D=\{x_1,x_2,\cdots\}$ 在 $X$ 中稠密, 即依据**定义 1.4.5 (稠密性)**, $\overline{D}=X$.

再证明可数开球族构成开基. 断言: 对任意开集 $G\subset{}X$ 及任意 $x\in{}G$, 存在 $x_n\in{}D$ 与正有理数 $r$ 使 $x\in{}O(x_n,r)\subset{}G$. 事实上, 由 $G$ 是开集及**定义 1.4.1 (内点, 内部与开集)**, 存在 $\varepsilon>0$ 使 $O(x,\varepsilon)\subset{}G$. 由 $\overline{D}=X$ 及 $x\in{}X$, $x$ 是 $D$ 的闭包中的点, 故存在 $x_n\in{}D$ 使 $d(x,x_n)<\frac{\varepsilon}{2}$. 依据有理数在实数中稠密, 可取有理数 $r$ 使 $d(x,x_n)<{}r<\frac{\varepsilon}{2}$. 对任意 $y\in{}O(x_n,r)$, 依据**定义 1.1.1 (度量空间)** (iii) 的三角不等式,

$$
d(y,x)\le{}d(y,x_n)+d(x_n,x)<{}r+\frac{\varepsilon}{2}<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon,
$$

故 $y\in{}O(x,\varepsilon)\subset{}G$, 即 $O(x_n,r)\subset{}G$, 且 $x\in{}O(x_n,r)$. 断言得证.

最后构造至多可列子覆盖. 考虑可数族

$$
\mathscr{B}=\{O(x_n,r):n=1,2,\cdots;r\in\mathbb{Q},r>0\}.
$$

因 $\mathbb{N}$ 与 $\mathbb{Q}$ 皆可数, 故 $\mathscr{B}$ 可数. 对每个 $B\in\mathscr{B}$, 若存在 $\lambda\in\Lambda$ 使 $B\subset{}O_\lambda$ 且 $B\cap{}A\ne\emptyset$, 则任取一个这样的 $\lambda$, 记为 $\lambda_B$. 令 $\mathscr{B}'=\{B\in\mathscr{B}:\text{存在这样的~}\lambda_B\}$, 则 $\{O_{\lambda_B}:B\in\mathscr{B}'\}$ 是至多可列集.

对任意 $x\in{}A$, 因 $\{O_\lambda\}$ 覆盖 $A$, 存在 $\lambda$ 使 $x\in{}O_\lambda$, 且 $O_\lambda$ 是开集. 由上面的断言, 存在 $B=O(x_n,r)\in\mathscr{B}$ 使 $x\in{}B\subset{}O_\lambda$, 且 $B\cap{}A\ni{}x\ne\emptyset$, 故 $B\in\mathscr{B}'$ 且 $x\in{}B\subset{}O_{\lambda_B}$. 因此 $\bigcup_{B\in\mathscr{B}'}O_{\lambda_B}\supset{}A$, 即从原开覆盖中选出了至多可列个开集覆盖 $A$.

$\blacksquare$

## 1.4-9 ($C_{c}^{\infty}$ 在加权 $L^{p}$ 中稠密)

对 $1\le{}p<\infty$, 定义 Banach 空间

$$
L^p(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)=\{f\;\text{在}\;\mathbb{R}\;\text{上~Lebesgue~可测}:\left\|f\right\|_p=(\int_{\mathbb{R}}\left|f(t)\right|^p\mathrm{e}^{-t^2}\mathrm{d}t)^{1/p}<\infty\}.
$$

证明: $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 中稠密. 判断多项式全体是否为稠密集 (无须证明).

### 解答 1.4-9

先把 $f$ 截断为支集有界的函数. 对 $f\in{}L^p(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$, 令 $f_N=f\cdot\chi_{[-N,N]}$. 因 $\left|f\right|^p\mathrm{e}^{-t^2}$ 非负可积, 依据可积函数尾积分趋于零,

$$
\left\|f-f_N\right\|_p^p=\int_{\left|t\right|>N}\left|f(t)\right|^p\mathrm{e}^{-t^2}\mathrm{d}t\to0\quad(N\to\infty).
$$

故对给定 $\varepsilon>0$, 可取 $N$ 使 $\left\|f-f_N\right\|_p<\frac{\varepsilon}{2}$.

这类支集有界的函数可用 $C_c^\infty$ 在普通 $L^p(\mathbb{R})$ 中逼近. 在 $[-N,N]$ 上有 $\mathrm{e}^{-t^2}\ge\mathrm{e}^{-N^2}>0$, 故

$$
\int_{\mathbb{R}}\left|f_N\right|^p\mathrm{d}t\le\mathrm{e}^{N^2}\int_{\mathbb{R}}\left|f_N\right|^p\mathrm{e}^{-t^2}\mathrm{d}t\le\mathrm{e}^{N^2}\int_{\mathbb{R}}\left|f\right|^p\mathrm{e}^{-t^2}\mathrm{d}t<\infty,
$$

即 $f_N\in{}L^p(\mathbb{R})$. 依据**注 1.4.1 ($L^{p}$ 中的稠密子集)**, $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R})$ 中稠密; 依据**定义 1.4.5 (稠密性)**, 存在 $\varphi\in{}C_c^\infty(\mathbb{R})$ 使 $\left\|f_N-\varphi\right\|_{L^p(\mathbb{R})}<\frac{\varepsilon}{2}$. 又因 $\mathrm{e}^{-t^2}\le1$ 对一切 $t$ 成立,

$$
\left\|f_N-\varphi\right\|_{L^p(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)}\le\left\|f_N-\varphi\right\|_{L^p(\mathbb{R})}<\frac{\varepsilon}{2}.
$$

最后用三角不等式合拢. 依据**定义 1.2.2 (半范数与范数)** (iii) 的三角不等式,

$$
\left\|f-\varphi\right\|_p\le\left\|f-f_N\right\|_p+\left\|f_N-\varphi\right\|_p<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon.
$$

故对任意 $f$ 与 $\varepsilon>0$, 存在 $\varphi\in{}C_c^\infty(\mathbb{R})$ 使 $\left\|f-\varphi\right\|_p<\varepsilon$, 依据**定义 1.4.5 (稠密性)**, $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 中稠密.

$\blacksquare$

关于多项式全体: 多项式全体也是稠密集. 依据**例 1.3.9 (Hermite 多项式构成完备正交系)**, Hermite 多项式族关于权 $\mathrm{e}^{-t^2}$ 正交且完备, 因而它在 $L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 中按该范数张成的闭包为全空间, 故多项式全体在 $L^2(\mathbb{R},\mathrm{e}^{-t^2}\mathrm{d}t)$ 中稠密; 对一般 $1\le{}p<\infty$ 亦然.

$\blacksquare$

## 1.4-10 ($C_{2\pi}$ 中的稠密性)

设 $C_{2\pi}=\{f\in{}C[0,2\pi]:f(0)=f(2\pi)\}$, 并按范数 $\left\|f\right\|=\max_{0\le{}t\le2\pi}\left|f(t)\right|$ 成一赋范空间. 证明:

(i) 令 $\mathcal{P}=\{f\in{}C_{2\pi}:\text{存在多项式}\;P\;\text{使得}\;f(t)=P(t),\forall0\le{}t\le2\pi\}$, 则 $\mathcal{P}$ 在 $C_{2\pi}$ 中稠密.

(ii) $C_{2\pi}$ 在 $L^p[0,2\pi]$ ($1\le{}p<\infty$) 中稠密, 但不在 $L^\infty[0,2\pi]$ 中稠密.

(iii) 将 $C_{2\pi}$ 中函数零延拓为 $[0,4\pi]$ 上的函数, 则 $C_{2\pi}$ 在 $L^p[0,4\pi]$ ($1\le{}p<\infty$) 中不稠密.

### 解答 1.4-10

(i) $\mathcal{P}$ 在 $C_{2\pi}$ 中稠密. 设 $f\in{}C_{2\pi}$, $\varepsilon>0$. 依据**例 1.4.5 (Weierstrass 第一逼近定理)**, 多项式全体在 $C[0,2\pi]$ 中稠密, 故存在多项式 $Q$ 使 $\left\|f-Q\right\|_{C[0,2\pi]}<\frac{\varepsilon}{4}$. 记 $\delta=Q(2\pi)-Q(0)$, 则

$$
\left|\delta\right|\le\left|Q(2\pi)-f(2\pi)\right|+\left|f(2\pi)-f(0)\right|+\left|f(0)-Q(0)\right|<\frac{\varepsilon}{4}+0+\frac{\varepsilon}{4}=\frac{\varepsilon}{2}.
$$

作多项式 $P(t)=Q(t)-\frac{\delta}{4\pi^2}t^2$. 则 $P(0)=Q(0)$, 且 $P(2\pi)=Q(2\pi)-\delta=Q(0)$, 故 $P(0)=P(2\pi)$, 即 $P\in\mathcal{P}$. 又

$$
\left\|P-Q\right\|_{C[0,2\pi]}=\max_{0\le{}t\le2\pi}\left|\frac{\delta}{4\pi^2}t^2\right|=\left|\delta\right|<\frac{\varepsilon}{2}.
$$

依据**定义 1.2.2 (半范数与范数)** (iii), $\left\|f-P\right\|\le\left\|f-Q\right\|+\left\|Q-P\right\|<\frac{\varepsilon}{4}+\frac{\varepsilon}{2}<\varepsilon$. 依据**定义 1.4.5 (稠密性)**, $\mathcal{P}$ 在 $C_{2\pi}$ 中稠密.

$\blacksquare$

(ii) 第一部分: $C_{2\pi}$ 在 $L^p[0,2\pi]$ 中稠密. 设 $f\in{}L^p[0,2\pi]$, $\varepsilon>0$. 依据**注 1.4.1 ($L^{p}$ 中的稠密子集)**, $C[0,2\pi]$ 在 $L^p[0,2\pi]$ 中稠密, 故存在 $g\in{}C[0,2\pi]$ 使 $\left\|f-g\right\|_p<\frac{\varepsilon}{2}$. 现把 $g$ 在左端点附近稍作修改以令其满足 $h(0)=h(2\pi)$: 取 $\eta>0$ 充分小, 令

$$
h(t)=
\begin{cases}
(1-\frac{t}{\eta})g(2\pi)+\frac{t}{\eta}g(\eta),&0\le{}t<\eta,\\
g(t),&\eta\le{}t\le2\pi.
\end{cases}
$$

则 $h$ 连续, 且 $h(0)=g(2\pi)$, $h(2\pi)=g(2\pi)$, 故 $h(0)=h(2\pi)$, 即 $h\in{}C_{2\pi}$. 又 $g,h$ 在 $[0,\eta]$ 上有界, 设 $\left|g\right|,\left|h\right|\le{}M$, 则 $\left\|g-h\right\|_p^p\le\int_0^\eta(2M)^p\mathrm{d}t=(2M)^p\eta$, 取 $\eta$ 足够小即得 $\left\|g-h\right\|_p<\frac{\varepsilon}{2}$. 依据**定义 1.2.2 (半范数与范数)** (iii), $\left\|f-h\right\|_p\le\left\|f-g\right\|_p+\left\|g-h\right\|_p<\varepsilon$. 依据**定义 1.4.5 (稠密性)**, $C_{2\pi}$ 在 $L^p[0,2\pi]$ 中稠密.

$\blacksquare$

(ii) 第二部分: $C_{2\pi}$ 不在 $L^\infty[0,2\pi]$ 中稠密. 因 $C_{2\pi}\subset{}C[0,2\pi]$, 依据**例 1.4.9 ($C$ 与 $L^{p}$ 的可分性)**, $C[0,2\pi]$ 可分; 依据**命题 1.4.1 (可分空间的子空间可分)**, 其子空间 $C_{2\pi}$ 亦可分, 即存在可数稠密子集 $D\subset{}C_{2\pi}$. 若 $C_{2\pi}$ 在 $L^\infty[0,2\pi]$ 中稠密, 则依据稠密关系的传递性, $D$ 在 $L^\infty[0,2\pi]$ 中稠密, 从而 $L^\infty[0,2\pi]$ 可分; 但依据**例 1.4.11 ($L^{\infty}$ 不可分)**, $L^\infty[0,2\pi]$ 不可分, 矛盾. 故 $C_{2\pi}$ 不在 $L^\infty[0,2\pi]$ 中稠密.

$\blacksquare$

(iii) 零延拓不稠密. 记 $Z=\{\widetilde{f}:f\in{}C_{2\pi}\}$, 其中 $\widetilde{f}$ 是 $f$ 零延拓到 $[0,4\pi]$ 所得, 故 $\widetilde{f}\equiv0$ 于 $(2\pi,4\pi]$. 取 $h=\chi_{[3\pi,4\pi]}\in{}L^p[0,4\pi]$. 对任意 $\widetilde{f}\in{}Z$, 因 $\widetilde{f}\equiv0$ 于 $(2\pi,4\pi]$,

$$
\left\|h-\widetilde{f}\right\|_p^p\ge\int_{[3\pi,4\pi]}\left|1-\widetilde{f}\right|^p\mathrm{d}t\ge\int_{[3\pi,4\pi]}1\,\mathrm{d}t=\pi,
$$

故 $\left\|h-\widetilde{f}\right\|_p\ge\pi^{1/p}>0$ 对一切 $\widetilde{f}\in{}Z$ 成立, 即 $h$ 不在 $Z$ 的闭包中. 依据**定义 1.4.5 (稠密性)**, $Z$ 在 $L^p[0,4\pi]$ 中不稠密.

$\blacksquare$

## 1.4-12 ($C_{0}$ 可分而 $C_{b}$ 不可分)

令 $C_b(\mathbb{R})$ 为 $\mathbb{R}$ 上有界的连续函数全体构成的 Banach 空间, 它的范数 $\left\|x\right\|=\sup_{t\in\mathbb{R}}\left|x(t)\right|$. 令 $C_0(\mathbb{R})=\{f\in{}C_b(\mathbb{R}):\lim_{t\to\pm\infty}x(t)=0\}$ 为 $C_b(\mathbb{R})$ 的线性子空间. 证明:

(i) $C_0(\mathbb{R})$ 是可分的.

(ii) $C_b(\mathbb{R})$ 不是可分的.

### 解答 1.4-12

(i) $C_0(\mathbb{R})$ 可分.

先证紧支撑连续函数 $C_c(\mathbb{R})$ 在 $C_0(\mathbb{R})$ 中稠密. 设 $f\in{}C_0(\mathbb{R})$, $\varepsilon>0$. 因 $\lim_{t\to\pm\infty}f(t)=0$, 存在 $M>0$ 使 $\left|t\right|\ge{}M$ 时 $\left|f(t)\right|<\varepsilon$. 取连续函数 $\varphi$ 满足 $0\le\varphi\le1$, $\varphi\equiv1$ 于 $[-M,M]$, $\varphi\equiv0$ 于 $(-\infty,-M-1]\cup[M+1,\infty)$ (例如分段线性函数). 令 $g=f\varphi$, 则 $g\in{}C_c(\mathbb{R})$, 且

$$
\left\|f-g\right\|_\infty=\sup_t\left|f(t)\right|\left|1-\varphi(t)\right|<\varepsilon,
$$

因为在 $[-M,M]$ 上 $1-\varphi=0$, 在 $\left|t\right|\ge{}M$ 上 $\left|f(t)\right|<\varepsilon$. 依据**定义 1.4.5 (稠密性)**, $C_c(\mathbb{R})$ 在 $C_0(\mathbb{R})$ 中稠密.

再证 $C_c(\mathbb{R})$ 可分. 记 $C_c([-n,n])=\{f\in{}C[-n,n]:\text{支集}\subset[-n,n]\}$, 则 $C_c(\mathbb{R})=\bigcup_{n=1}^{\infty}C_c([-n,n])$. 依据**例 1.4.9 ($C$ 与 $L^{p}$ 的可分性)**, $C[-n,n]$ 可分; 依据**命题 1.4.1 (可分空间的子空间可分)**, 其子空间 $C_c([-n,n])$ 可分. 因可数多个可分空间之并仍可分, 故 $C_c(\mathbb{R})$ 可分.

最后合成 $C_0(\mathbb{R})$ 的可分性. 上面已证 $C_c(\mathbb{R})$ 在 $C_0(\mathbb{R})$ 中稠密, 且 $C_c(\mathbb{R})$ 可分, 依据稠密关系的传递性, 稠密于 $C_0(\mathbb{R})$ 中的可分空间 $C_c(\mathbb{R})$ 的可数稠密子集也是 $C_0(\mathbb{R})$ 的可数稠密子集, 故 $C_0(\mathbb{R})$ 可分.

$\blacksquare$

(ii) $C_b(\mathbb{R})$ 不可分.

先证 $l^\infty$ 等距嵌入 $C_b(\mathbb{R})$. 对 $a=(a_n)_{n\in\mathbb{Z}}\in{}l^\infty$, 定义 $f_a\in{}C_b(\mathbb{R})$ 为分片线性函数: $f_a(n)=a_n$ ($n\in\mathbb{Z}$), 且 $f_a$ 在每个区间 $[n,n+1]$ 上为线性. 则 $f_a$ 连续且有界. 依据分片线性延拓保最大模, $\left\|f_a\right\|_\infty=\sup_{t\in\mathbb{R}}\left|f_a(t)\right|=\sup_{n\in\mathbb{Z}}\left|a_n\right|=\left\|a\right\|_{l^\infty}$, 故 $a\mapsto{}f_a$ 是 $l^\infty$ 到 $C_b(\mathbb{R})$ 的某个子空间的等距映射.

再反证推出矛盾. 若 $C_b(\mathbb{R})$ 可分, 则依据**命题 1.4.1 (可分空间的子空间可分)**, 其上述子空间 (即 $l^\infty$ 的等距像) 也可分, 从而 $l^\infty$ 可分. 但依据**例 1.4.10 ($l^{\infty}$ 不可分)**, $l^\infty$ 不可分, 矛盾. 故 $C_b(\mathbb{R})$ 不可分.

$\blacksquare$

> $C_b(\mathbb{R})$ 相较于 $C_0(\mathbb{R})$, 放宽了边界条件, 这导致了 $C_b(\mathbb{R})$ 中可以嵌入任意有界的数列, 从而导致其不可分; 反观 $C_0(\mathbb{R})$ 中当然嵌入不进去.

## 1.4-13 (Hilbert 空间可分等价于可数正交基)

设 $H$ 是 Hilbert 空间, 证明 $H$ 可分等价于 $H$ 存在一组可数的正交基.

### 解答 1.4-13

先证 $\Leftarrow$ (存在可数正交基蕴含 $H$ 可分). 设 $\{e_n:n=1,2,\cdots\}$ 是 $H$ 的一组可数标准正交基. 依据**定理 1.3.2 (标准正交基的等价条件)** (ii), $\overline{\mathrm{span}\{e_n\}}=H$. 令

$$
D=\{\sum_{k=1}^m(a_k+\mathrm{i}b_k)e_k:m\ge1,a_k,b_k\in\mathbb{Q}\}.
$$

因 $\mathbb{Q}$ 可数而 $m$ 可数, 故 $D$ 可数. 对任意 $x\in{}H$ 与 $\varepsilon>0$, 由 $\mathrm{span}\{e_n\}$ 在 $H$ 中稠密 (依据**定义 1.4.5 (稠密性)**), 存在有限线性组合 $y=\sum_{k=1}^mc_ke_k$ 使 $\left\|x-y\right\|<\frac{\varepsilon}{2}$. 依据有理数在实数中稠密, 可取 $c'_k=a_k+\mathrm{i}b_k$ ($a_k,b_k\in\mathbb{Q}$) 使 $\left|c_k-c'_k\right|$ 充分小, 从而

$$
\left\|y-\sum_{k=1}^mc'_ke_k\right\|=\left\|\sum_{k=1}^m(c_k-c'_k)e_k\right\|\le\sum_{k=1}^m\left|c_k-c'_k\right|<\frac{\varepsilon}{2},
$$

其中不等式依据**定义 1.2.2 (半范数与范数)** (iii) 的三角不等式与 $\left\|e_k\right\|=1$. 于是 $\left\|x-\sum{}c'_ke_k\right\|<\varepsilon$, 即 $D$ 在 $H$ 中稠密. 依据**定义 1.4.6 (可分性)**, $H$ 可分.

$\blacksquare$

再证 $\Rightarrow$ ($H$ 可分蕴含存在可数正交基). 依据**定理 1.3.3 (标准正交系可扩张为标准正交基)**, $H$ 存在一组标准正交基 $\mathcal{E}=\{e_\lambda:\lambda\in\Lambda\}$. 下面证明 $\mathcal{E}$ 可数. 对 $\lambda\ne\mu\in\Lambda$, 有 $e_\lambda\perp{}e_\mu$ 且 $\left\|e_\lambda\right\|=\left\|e_\mu\right\|=1$, 依据**定理 1.2.2 (Pythagoras 定理)**, $\left\|e_\lambda-e_\mu\right\|^2=\left\|e_\lambda\right\|^2+\left\|e_\mu\right\|^2=2$, 故 $\left\|e_\lambda-e_\mu\right\|=\sqrt2$.

因 $H$ 可分, 依据**定义 1.4.6 (可分性)**, 存在可数稠密子集 $\{x_n:n\in\mathbb{N}\}$. 对每个 $\lambda\in\Lambda$, 依据**定义 1.4.5 (稠密性)** 与 $\{x_n\}$ 的稠密性, 可取 $n(\lambda)\in\mathbb{N}$ 使 $\left\|e_\lambda-x_{n(\lambda)}\right\|<\frac13$. 现证映射 $\lambda\mapsto{}n(\lambda)$ 是单射: 若 $\lambda\ne\mu$ 而 $n(\lambda)=n(\mu)$, 则依据**定义 1.2.2 (半范数与范数)** (iii),

$$
\left\|e_\lambda-e_\mu\right\|\le\left\|e_\lambda-x_{n(\lambda)}\right\|+\left\|x_{n(\mu)}-e_\mu\right\|<\frac13+\frac13=\frac23,
$$

这与 $\left\|e_\lambda-e_\mu\right\|=\sqrt2$ 矛盾. 故 $\Lambda$ 单射入可数集 $\mathbb{N}$, 从而 $\Lambda$ 可数, 即 $H$ 存在一组可数 (标准) 正交基.

$\blacksquare$

## 1.4-14 (Fourier 变换的 Riemann-Lebesgue 引理)

对 $f\in{}L^1(\mathbb{R})$, 证明:

$$
\lim_{\left|t\right|\to\infty}\int_{\mathbb{R}}f(x)\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x=0.
$$

### 解答 1.4-14

记 $F(t)=\int_{\mathbb{R}}f(x)\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x$.

先对区间特征函数验证. 对 $f=\chi_{[a,b]}$, 直接计算

$$
F(t)=\int_a^b\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x=\frac{\mathrm{e}^{-\mathrm{i}2\pi{}tb}-\mathrm{e}^{-\mathrm{i}2\pi{}ta}}{-\mathrm{i}2\pi{}t},
$$

故 $\left|F(t)\right|\le\frac{2}{2\pi\left|t\right|}\to0$ ($\left|t\right|\to\infty$).

再对阶梯函数验证. 设 $s=\sum_{k=1}^mc_k\chi_{[a_k,b_k]}$ 是有限个区间特征函数的线性组合 (阶梯函数). 由上面的计算及积分关于被积函数的线性性, $\int_{\mathbb{R}}s(x)\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x=\sum_kc_k\int_{a_k}^{b_k}\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x\to0$ ($\left|t\right|\to\infty$).

最后对一般 $f\in{}L^1(\mathbb{R})$ 证. 依据**注 1.4.1 ($L^{p}$ 中的稠密子集)**, 阶梯函数全体在 $L^1(\mathbb{R})$ 中稠密; 依据**定义 1.4.5 (稠密性)**, 对任意 $\varepsilon>0$ 存在阶梯函数 $s$ 使 $\left\|f-s\right\|_1<\varepsilon$. 依据积分三角不等式,

$$
\left|F(t)\right|\le\int_{\mathbb{R}}\left|f-s\right|\mathrm{d}x+\left|\int_{\mathbb{R}}s(x)\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x\right|<\varepsilon+\left|\int_{\mathbb{R}}s(x)\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x\right|.
$$

由上面的阶梯函数情形, 右端第二项当 $\left|t\right|\to\infty$ 时趋于 $0$, 故 $\limsup_{\left|t\right|\to\infty}\left|F(t)\right|\le\varepsilon$. 因 $\varepsilon>0$ 任意, 令 $\varepsilon\to0$ 得 $\lim_{\left|t\right|\to\infty}\left|F(t)\right|=0$, 即 $\lim_{\left|t\right|\to\infty}\int_{\mathbb{R}}f(x)\mathrm{e}^{-\mathrm{i}2\pi{}tx}\mathrm{d}x=0$.

$\blacksquare$

## 1.4-15 (平均连续性)

对 $f\in{}L^p(\mathbb{R})$, $1\le{}p<\infty$, 证明:

$$
\lim_{\left|h\right|\to0}\int_{\mathbb{R}}\left|f(x+h)-f(x)\right|^p\mathrm{d}x=0.
$$

### 解答 1.4-15

记平移算子 $(\tau_hf)(x)=f(x+h)$, 并记 $\left\|g\right\|_p=(\int_{\mathbb{R}}\left|g\right|^p\mathrm{d}x)^{1/p}$.

先对 $C_c^\infty$ 函数验证. 设 $\varphi\in{}C_c^\infty(\mathbb{R})$, 其支集含于 $[-M,M]$. 不妨设 $\left|h\right|<1$, 则 $\varphi$ 在紧集 $[-M-1,M+1]$ 上连续; 依据紧区间上连续函数一致连续, $\varphi$ 在 $[-M-1,M+1]$ 上一致连续, 即对任意 $\varepsilon>0$ 存在 $\delta>0$, 当 $\left|h\right|<\delta$ 时 $\sup_x\left|\varphi(x+h)-\varphi(x)\right|<\varepsilon$. 对 $\left|h\right|<1$, 被积函数仅在 $[-M-1,M+1]$ 上可能非零, 故

$$
\left\|\tau_h\varphi-\varphi\right\|_p^p=\int_{\mathbb{R}}\left|\varphi(x+h)-\varphi(x)\right|^p\mathrm{d}x\le(2M+2)\varepsilon^p\to0.
$$

即 $\lim_{h\to0}\left\|\tau_h\varphi-\varphi\right\|_p=0$.

再对一般 $f\in{}L^p(\mathbb{R})$ 证. 依据**注 1.4.1 ($L^{p}$ 中的稠密子集)**, $C_c^\infty(\mathbb{R})$ 在 $L^p(\mathbb{R})$ 中稠密; 依据**定义 1.4.5 (稠密性)**, 对任意 $\varepsilon>0$ 存在 $\varphi\in{}C_c^\infty(\mathbb{R})$ 使 $\left\|f-\varphi\right\|_p<\varepsilon$. 依据 Lebesgue 测度平移不变性, $\left\|\tau_h(f-\varphi)\right\|_p=\left\|f-\varphi\right\|_p$. 再依据 Minkowski 不等式,

$$
\left\|\tau_hf-f\right\|_p\le\left\|\tau_hf-\tau_h\varphi\right\|_p+\left\|\tau_h\varphi-\varphi\right\|_p+\left\|\varphi-f\right\|_p=2\left\|f-\varphi\right\|_p+\left\|\tau_h\varphi-\varphi\right\|_p.
$$

令 $h\to0$, 由上面的 $C_c^\infty$ 情形 $\lim_{h\to0}\left\|\tau_h\varphi-\varphi\right\|_p=0$, 故 $\limsup_{\left|h\right|\to0}\left\|\tau_hf-f\right\|_p\le2\varepsilon$. 因 $\varepsilon>0$ 任意, 令 $\varepsilon\to0$ 得 $\lim_{\left|h\right|\to0}\left\|\tau_hf-f\right\|_p=0$, 即 $\lim_{\left|h\right|\to0}\int_{\mathbb{R}}\left|f(x+h)-f(x)\right|^p\mathrm{d}x=0$.

$\blacksquare$

## 1.4-16 (完备性等价于绝对收敛级数收敛)

对赋范线性空间 $X$, 证明: $X$ 是完备的当且仅当对任意 $X$ 中点列 $\{x_n\}$, 当 $\sum_{n=1}^{\infty}\left\|x_n\right\|<\infty$ 时, $\sum_{n=1}^{\infty}x_n$ 在 $X$ 中收敛.

### 解答 1.4-16

先证 $\Rightarrow$ (完备则 $\sum\left\|x_n\right\|<\infty$ 蕴含级数收敛). 设 $\{x_n\}$ 满足 $\sum_{n=1}^{\infty}\left\|x_n\right\|<\infty$, 记部分和 $S_n=\sum_{k=1}^nx_k$. 对 $m>n$, 依据**定义 1.2.2 (半范数与范数)** (iii) 的三角不等式,

$$
\left\|S_m-S_n\right\|=\left\|\sum_{k=n+1}^mx_k\right\|\le\sum_{k=n+1}^m\left\|x_k\right\|\le\sum_{k=n+1}^{\infty}\left\|x_k\right\|\to0\quad(n\to\infty),
$$

因为正项级数收敛时其余项趋于零. 故 $\{S_n\}$ 是基本点列 (依据**定义 1.4.7 (完备性)** (i)). 因 $X$ 完备 (依据**定义 1.4.7 (完备性)** (ii)), $\{S_n\}$ 收敛, 即 $\sum_{n=1}^{\infty}x_n$ 收敛.

$\blacksquare$

再证 $\Leftarrow$ (绝对收敛级数恒收敛蕴含 $X$ 完备). 设 $\{y_n\}$ 是 $X$ 中的基本点列. 由**定义 1.4.7 (完备性)** (i), 对 $\varepsilon=\frac{1}{2^k}$ 依次归纳选取下标 $n_1<{}n_2<\cdots$: 取 $n_1=1$; 已取 $n_k$, 由基本点列定义存在 $N_k$ 使 $n,m\ge{}N_k$ 时 $\left\|y_n-y_m\right\|<\frac{1}{2^k}$, 取 $n_{k+1}>\max\{n_k,N_k\}$, 则

$$
\left\|y_{n_{k+1}}-y_{n_k}\right\|<\frac{1}{2^k},\quad{}k=1,2,\cdots.
$$

令 $z_1=y_{n_1}$, $z_k=y_{n_k}-y_{n_{k-1}}$ ($k\ge2$), 则 $\sum_{k=1}^{\infty}\left\|z_k\right\|\le\left\|y_{n_1}\right\|+\sum_{k=1}^{\infty}\frac1{2^k}<\infty$ (几何级数收敛). 由题设条件, 级数 $\sum_{k=1}^{\infty}z_k$ 在 $X$ 中收敛; 而其部分和恰为 $\sum_{k=1}^mz_k=y_{n_m}$, 故子列 $\{y_{n_m}\}$ 收敛于某点 $x\in{}X$. 依据**引理 1.4.1 (基本点列与完备性)** (ii), 基本点列若有收敛子列则自身收敛于同一极限, 故 $\{y_n\}$ 收敛于 $x$. 由 $\{y_n\}$ 任取, $X$ 中每个基本点列都收敛, 依据**定义 1.4.7 (完备性)** (ii), $X$ 完备.

$\blacksquare$

## 1.4-18 (Sobolev 型空间 $H$ 是 Hilbert 空间)

设 $H$ 是直线上 Lebesgue 平方可积, 且导函数也平方可积的绝对连续函数全体. 按通常的线性运算及范数

$$
\left\|f\right\|=\sqrt{\int_{\mathbb{R}}\left|f(t)\right|^2\mathrm{d}t+\int_{\mathbb{R}}\left|f'(t)\right|^2\mathrm{d}t},
$$

$H$ 成为赋范线性空间. 证明: $H$ 是 Hilbert 空间.

### 解答 1.4-18

先验证 $H$ 是内积空间. 对 $f,g\in{}H$, 定义

$$
\lang{}f,g\rang=\int_{\mathbb{R}}f(t)\overline{g(t)}\mathrm{d}t+\int_{\mathbb{R}}f'(t)\overline{g'(t)}\mathrm{d}t.
$$

由 $f,f'\in{}L^2(\mathbb{R})$ 及 $g,g'\in{}L^2(\mathbb{R})$, 依据**引理 1.2.3 (Cauchy-Schwarz 不等式)**, 上式右端两项均有限, 故 $\lang{}f,g\rang$ 有限. 它显然满足**定义 1.2.3 (内积空间)** 的共轭对称性与对第一变元的线性性; 正定性方面, $\lang{}f,f\rang=0$ 蕴含 $\int\left|f\right|^2=0$ 与 $\int\left|f'\right|^2=0$, 即 $f=0$ 且 $f'=0$ 几乎处处; 依据绝对连续函数的常数性, $f$ 几乎处处为常数, 而 $f\in{}L^2(\mathbb{R})$ 迫使该常数为零, 即 $f\equiv0$. 又 $\lang{}f,f\rang^{1/2}=\left\|f\right\|$, 故 $H$ 是内积空间且其范数为题给范数. 依据**定义 1.4.7 (完备性)** (iv), 只须证 $H$ 完备, 即为 Hilbert 空间.

再把 $H$ 等距嵌入 $L^2(\mathbb{R})\times{}L^2(\mathbb{R})$. 令乘积空间的范数为 $\left\|(u,v)\right\|=\sqrt{\left\|u\right\|_2^2+\left\|v\right\|_2^2}$. 依据**例 1.4.13 ($L^{p}(E)$ 是 Banach 空间)**, $L^2(\mathbb{R})$ 是 Hilbert 空间; 依据**习题 1.2 第 13 题 (内积空间的可数直和)** (取 $R_1=R_2=L^2(\mathbb{R})$), $L^2(\mathbb{R})\times{}L^2(\mathbb{R})$ 是 Hilbert 空间. 作映射

$$
T\colon{}H\to{}L^2(\mathbb{R})\times{}L^2(\mathbb{R}),\quad{}f\mapsto(f,f').
$$

由 $\left\|Tf\right\|^2=\left\|f\right\|_2^2+\left\|f'\right\|_2^2=\left\|f\right\|^2$, $T$ 是保范线性映射, $T(H)$ 是 $L^2\times{}L^2$ 的线性子空间.

然后证 $T(H)$ 是闭子空间. 设 $(f_n,f'_n)\to(g,h)$ 于 $L^2\times{}L^2$, 即 $f_n\to{}g$, $f'_n\to{}h$ 于 $L^2(\mathbb{R})$. 对任意 $\varphi\in{}C_c^\infty(\mathbb{R})$, 因每个 $f_n$ 绝对连续, 分部积分给出

$$
\int_{\mathbb{R}}f_n\varphi'\mathrm{d}t=-\int_{\mathbb{R}}f'_n\varphi\mathrm{d}t.
$$

令 $n\to\infty$: 因 $f_n\to{}g$ 于 $L^2$ 且 $\varphi'\in{}L^2$, 依据**引理 1.2.3 (Cauchy-Schwarz 不等式)**, 左端趋于 $\int_{\mathbb{R}}g\varphi'\mathrm{d}t$; 同理右端趋于 $-\int_{\mathbb{R}}h\varphi\mathrm{d}t$. 故

$$
\int_{\mathbb{R}}g\varphi'\mathrm{d}t=-\int_{\mathbb{R}}h\varphi\mathrm{d}t,\quad\forall\varphi\in{}C_c^\infty(\mathbb{R}).
$$

依据弱导数定义, $g$ 的弱导数为 $h\in{}L^2$. 依据弱导数绝对连续, $g$ 绝对连续且 $g'=h$ 几乎处处, 故 $g\in{}H$ 且 $(g,h)=T(g)\in{}T(H)$. 因此 $T(H)$ 是 $L^2\times{}L^2$ 的闭线性子空间.

最后收尾. $L^2\times{}L^2$ 是 Hilbert 空间 (完备), $T(H)$ 是它的闭子集. 依据**引理 1.4.1 (基本点列与完备性)** (iii), 完备度量空间的闭子集是完备子空间, 故 $T(H)$ 完备. 又 $T$ 是保范线性同构: 其单射性由 $T(f)=0$ 即 $f=f'=0$ 几乎处处推出 $f\equiv0$ (与上面的论证相同), 故 $H$ 与完备空间 $T(H)$ 等距同构, 从而 $H$ 完备. 依据**定义 1.4.7 (完备性)** (iv), $H$ 是 Hilbert 空间.

$\blacksquare$

## 1.5-2 ($\alpha_{n}$ 条件下的迭代收敛)

设 $X$ 为完备度量空间, $\varphi$ 是 $X$ 到自身的映射, 记

$$
\alpha_n=\sup_{x\ne{}y}\frac{d(\varphi^n(x),\varphi^n(y))}{d(x,y)}.
$$

(i) 若级数 $\sum_{n=1}^{\infty}\alpha_n<\infty$, 则对任何一个初值 $x_0$, 迭代程序 $\{\varphi^n(x_0)\}$ 收敛于映射 $\varphi$ 的唯一不动点, 并求出第 $n$ 次近似解与准确解 $\varphi(x)=x$ 的逼近程度.

(ii) 若 $\inf_n\alpha_n<1$, 则 $\varphi$ 有唯一的不动点. 并给出一种收敛于准确解 $\varphi(x)=x$ 的迭代程序以及 $n$ 次近似解与准确解的逼近程度.

### 解答 1.5-2

(i) $\sum_n\alpha_n<\infty$ 的情形.

先证不动点的存在与唯一性. 因 $\sum_n\alpha_n<\infty$, 级数收敛故通项 $\alpha_n\to0$, 从而存在正整数 $N$ 使 $\alpha_N<1$. 由 $\alpha_N$ 的定义, $d(\varphi^N(x),\varphi^N(y))\le\alpha_Nd(x,y)$ 对一切 $x,y\in{}X$ 成立, 依据**定义 1.5.2 (压缩映射)**, $\varphi^N$ 是 $X$ 上的压缩映射. 依据**定理 1.5.2 ($\varphi^{n}$ 压缩蕴含唯一不动点)**, $\varphi$ 在 $X$ 中有唯一不动点 $x^*$.

再证迭代列是基本点列并收敛. 记 $x_n=\varphi^n(x_0)$. 对任意 $n\ge1$, 由 $\alpha_n$ 的定义,

$$
d(x_{n+1},x_n)=d(\varphi^n(\varphi(x_0)),\varphi^n(x_0))\le\alpha_nd(\varphi(x_0),x_0)=\alpha_nd(x_1,x_0).
$$

对 $m>n$, 依据**定义 1.1.1 (度量空间)** (iii) 的三角不等式,

$$
d(x_m,x_n)\le\sum_{k=n}^{m-1}d(x_{k+1},x_k)\le{}d(x_1,x_0)\sum_{k=n}^{m-1}\alpha_k\le{}d(x_1,x_0)\sum_{k=n}^{\infty}\alpha_k\to0\quad(n\to\infty),
$$

最后一个 $\to0$ 因正项级数余项趋于零. 故 $\{x_n\}$ 是基本点列 (依据**定义 1.4.7 (完备性)** (i)). 因 $X$ 完备, 依据**定义 1.4.7 (完备性)** (ii), 存在 $y\in{}X$ 使 $x_n\to{}y$.

然后证极限是不动点. 因 $\alpha_1<\infty$, $d(\varphi(x),\varphi(x'))\le\alpha_1d(x,x')$, 故 $\varphi$ 连续. 于是

$$
\varphi(y)=\varphi(\lim_{n\to\infty}x_n)=\lim_{n\to\infty}\varphi(x_n)=\lim_{n\to\infty}x_{n+1}=y,
$$

即 $\varphi(y)=y$, 依据**定义 1.5.1 (不动点)**, $y$ 是 $\varphi$ 的不动点. 由上面已证的不动点唯一性, $y=x^*$, 故 $\{\varphi^n(x_0)\}$ 收敛于唯一不动点 $x^*$.

最后给出逼近程度. 在上面已得的 $d(x_m,x_n)\le{}d(x_1,x_0)\sum_{k=n}^{\infty}\alpha_k$ 中令 $m\to\infty$. 依据**例 1.4.3 (距离函数连续)** (距离关于变元连续), 左端趋于 $d(x^*,x_n)$, 故

$$
d(x^*,x_n)\le{}d(x_1,x_0)\sum_{k=n}^{\infty}\alpha_k.
$$

即第 $n$ 次近似 $x_n=\varphi^n(x_0)$ 与准确解 $x^*$ 的逼近程度为上式.

$\blacksquare$

(ii) $\inf_n\alpha_n<1$ 的情形.

先证 $x^*$ 是 $\varphi$ 的唯一不动点. 因 $\inf_n\alpha_n<1$, 存在正整数 $N$ 使 $\alpha_N<1$, 即 $\varphi^N$ 满足 $d(\varphi^Nx,\varphi^Ny)\le\alpha_Nd(x,y)$, 依据**定义 1.5.2 (压缩映射)**, $\varphi^N$ 是压缩映射. 依据**定理 1.5.1 (Banach 不动点定理)**, $\varphi^N$ 在完备空间 $X$ 中有唯一不动点 $x^*$, 即 $\varphi^N(x^*)=x^*$. 由**定理 1.5.2 ($\varphi^{n}$ 压缩蕴含唯一不动点)**, $\varphi$ 有唯一不动点 $x^*$.

再给出迭代程序与逼近程度. 取迭代程序 $x_{n+1}=\varphi^N(x_n)$, 即考察子列 $\{\varphi^{Nk}(x_0)\}$. 因 $\varphi^N$ 是以 $\alpha_N<1$ 为压缩系数的压缩映射, 且 $X$ 完备, 依据**定理 1.5.1 (Banach 不动点定理)** 与**注 1.5.1 (迭代法的误差估计)** 的式 (1.25), 迭代 $\{(\varphi^N)^k(x_0)\}=\{\varphi^{Nk}(x_0)\}$ 收敛于 $x^*$, 且

$$
d(x^*,\varphi^{Nk}(x_0))\le\frac{\alpha_N^k}{1-\alpha_N}d(\varphi^N(x_0),x_0).
$$

故 $\{\varphi^{Nk}(x_0)\}$ 即是一种收敛于准确解 $\varphi(x)=x$ 的迭代程序, 其 $k$ 次近似与准确解的逼近程度由上式给出.

$\blacksquare$

## 1.5-4 (常微分方程组解的存在唯一性)

写出并利用不动点原理证明, 关于方程组

$$
\frac{\mathrm{d}y_k}{\mathrm{d}x}=f_k(x,y_1,y_2,\cdots,y_n),\quad{}k=1,2,\cdots,n
$$

的解的存在性与唯一性定理.

### 解答 1.5-4

本题要求写出并证明方程组初值问题解的存在唯一性定理, 其陈述如下: 设 $f_k(x,y_1,\cdots,y_n)$ ($k=1,\cdots,n$) 在 $\mathbb{R}^{n+1}$ 的某区域上连续, 且关于 $(y_1,\cdots,y_n)$ 满足 Lipschitz 条件, 即存在常数 $L>0$, 使当 $(x,y),(x,z)$ 在该区域中时,

$$
\sum_{k=1}^n\left|f_k(x,y_1,\cdots,y_n)-f_k(x,z_1,\cdots,z_n)\right|\le{}L\sum_{k=1}^n\left|y_k-z_k\right|,
$$

则初值问题

$$
\frac{\mathrm{d}y_k}{\mathrm{d}x}=f_k(x,y_1,\cdots,y_n),\quad{}y_k(x_0)=y_k^0,\quad{}k=1,\cdots,n
$$

在 $x_0$ 的某个邻域上有唯一解 $y(x)=(y_1(x),\cdots,y_n(x))$.

证明. 取 $h>0$ 充分小, 考虑空间

$$
C_D=\{y=(y_1,\cdots,y_n)\in{}C([x_0-h,x_0+h],\mathbb{R}^n):\left|y_k(x)-y_k^0\right|\le\lambda,\forall{}x,y(x_0)=y_0\},
$$

其中范数 $\left\|y\right\|=\max_{1\le{}k\le{}n}\max_{x\in[x_0-h,x_0+h]}\left|y_k(x)\right|$, $y_0=(y_1^0,\cdots,y_n^0)$.

先把问题化为积分方程. 依据微积分基本定理, 初值问题等价于积分方程组

$$
y_k(x)=y_k^0+\int_{x_0}^xf_k(t,y_1(t),\cdots,y_n(t))\mathrm{d}t,\quad{}k=1,\cdots,n.
$$

再在 $C_D$ 上构造压缩映射. 依据**定理 1.5.3 (初值问题解的存在唯一性)** 的思路, 记

$$
M=\max\{\left|f_k(x,y)\right|:1\le{}k\le{}n,\left|x-x_0\right|\le{}h,\left|y_k-y_k^0\right|\le\lambda\},
$$

因 $f_k$ 连续故在紧集上有界, $M<\infty$. 定义

$$
(Ay)_k(x)=y_k^0+\int_{x_0}^xf_k(t,y_1(t),\cdots,y_n(t))\mathrm{d}t.
$$

取 $h<\min\{\frac{\lambda}{M},\frac1L\}$, 则当 $\left|x-x_0\right|\le{}h$ 时 $\left|(Ay)_k(x)-y_k^0\right|\le{}Mh<\lambda$, 且 $(Ay)_k(x_0)=y_k^0$, 故 $Ay\in{}C_D$, 即 $A:C_D\to{}C_D$. 对 $y,z\in{}C_D$, 由 Lipschitz 条件,

$$
\left\|Ay-Az\right\|=\max_k\max_x\left|\int_{x_0}^x(f_k(t,y)-f_k(t,z))\mathrm{d}t\right|\le{}Lh\left\|y-z\right\|.
$$

因 $Lh<1$, 依据**定义 1.5.2 (压缩映射)**, $A$ 是 $C_D$ 上的压缩映射.

最后应用不动点原理. 由**例 1.2.12 ($C[a,b]$ 是 Banach 空间)**, $C([x_0-h,x_0+h],\mathbb{R}^n)$ 按最大范数是完备的; 而 $C_D$ 由闭条件 $\left|y_k(x)-y_k^0\right|\le\lambda$ 与 $y(x_0)=y_0$ 定义, 是该 Banach 空间的闭子集. 依据**引理 1.4.1 (基本点列与完备性)** (iii), $C_D$ 是完备度量空间. 依据**定理 1.5.1 (Banach 不动点定理)**, $A$ 在 $C_D$ 中有唯一不动点 $y$, 即 $Ay=y$. 由上面的转化, 该 $y$ 满足积分方程组, 从而是初值问题的解; 唯一性亦由不动点唯一性得到.

$\blacksquare$

## 1.5-5 (开球内压缩的不动点)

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

### 解答 1.5-5

(i) 条件为 $\alpha<1-\theta$.

先选取闭子球. 设 $\alpha<1-\theta$, 则 $\frac{\alpha{}r}{1-\theta}<{}r$. 取实数 $\rho$ 使 $\frac{\alpha{}r}{1-\theta}<\rho<{}r$, 作闭球 $B(x_0,\rho)$. 由 $\rho<{}r$ 有 $B(x_0,\rho)\subset{}O(x_0,r)$.

再证 $T$ 把 $B(x_0,\rho)$ 映入自身. 对任意 $x\in{}B(x_0,\rho)$, 依据**定义 1.1.1 (度量空间)** (iii) 的三角不等式, 并注意 $x,x_0\in{}O(x_0,r)$ 故压缩条件适用,

$$
d(Tx,x_0)\le{}d(Tx,Tx_0)+d(Tx_0,x_0)<\theta{}d(x,x_0)+\alpha{}r\le\theta\rho+\alpha{}r.
$$

由 $\rho$ 的选取 $\theta\rho+\alpha{}r<\theta\rho+(1-\theta)\rho=\rho$, 故 $Tx\in{}B(x_0,\rho)$. 同时 $B(x_0,\rho)$ 是完备空间 $X$ 的闭子集 (依据**例 1.4.2 (闭球是闭集)**), 依据**引理 1.4.1 (基本点列与完备性)** (iii), $B(x_0,\rho)$ 完备.

最后得到不动点. 由上面的估计, $T$ 是完备度量空间 $B(x_0,\rho)$ 到自身的映射, 且压缩条件 $d(Tx,Tx')\le\theta{}d(x,x')$ 在其上成立, 依据**定义 1.5.2 (压缩映射)** 与**定理 1.5.1 (Banach 不动点定理)**, $T$ 在 $B(x_0,\rho)$ 内有唯一不动点, 从而在 $O(x_0,r)$ 内存在不动点. 唯一性还可直接看出: 若 $x',x''\in{}O(x_0,r)$ 都是不动点且 $x'\ne{}x''$, 则 $d(x',x'')=d(Tx',Tx'')<\theta{}d(x',x'')<{}d(x',x'')$, 矛盾. 故 $T$ 在 $O(x_0,r)$ 内不动点唯一.

$\blacksquare$

(ii) 当 $\alpha\le1-\theta$ 且 $T$ 在 $B(x_0,r)$ 上连续时, $T$ 在 $B(x_0,r)$ 内有不动点, 且唯一性成立.

先证 $T$ 把 $B(x_0,r)$ 映入自身. 对 $x\in{}O(x_0,r)$, $d(x,x_0)<{}r$, 由压缩条件与 $\alpha\le1-\theta$,

$$
d(Tx,x_0)\le{}d(Tx,Tx_0)+d(Tx_0,x_0)<\theta{}d(x,x_0)+\alpha{}r<\theta{}r+(1-\theta)r=r,
$$

故 $Tx\in{}O(x_0,r)\subset{}B(x_0,r)$. 对边界点 $x\in{}B(x_0,r)\setminus{}O(x_0,r)$, 取 $x_m\in{}O(x_0,r)$ 使 $x_m\to{}x$ (例如沿径向趋近). 由 $T$ 连续, $Tx_m\to{}Tx$; 而 $Tx_m\in{}B(x_0,r)$ 且 $B(x_0,r)$ 闭 (依据**例 1.4.2 (闭球是闭集)**), 故 $Tx\in{}B(x_0,r)$. 于是 $T(B(x_0,r))\subset{}B(x_0,r)$.

再证 $T$ 在 $B(x_0,r)$ 上满足压缩条件. 对任意 $x,y\in{}B(x_0,r)$, 取 $x_m,y_m\in{}O(x_0,r)$ 使 $x_m\to{}x$, $y_m\to{}y$. 由开球内的严格压缩条件, $d(Tx_m,Ty_m)<\theta{}d(x_m,y_m)$. 令 $m\to\infty$, 由 $T$ 连续及距离函数的连续性, 得 $d(Tx,Ty)\le\theta{}d(x,y)$. 依据**定义 1.5.2 (压缩映射)**, $T$ 是 $B(x_0,r)$ 上以 $\theta<1$ 为压缩系数的压缩映射.

最后应用不动点原理. $B(x_0,r)$ 是完备空间 $X$ 的闭子集 (依据**例 1.4.2 (闭球是闭集)**), 依据**引理 1.4.1 (基本点列与完备性)** (iii), $B(x_0,r)$ 完备; 由上面的包含关系, $T$ 把它映入自身. 依据**定理 1.5.1 (Banach 不动点定理)**, $T$ 在 $B(x_0,r)$ 内有唯一不动点, 即唯一性成立.

$\blacksquare$

## 1.5-6 (紧集上严格压缩映射的不动点)

设 $F$ 是 $n$ 维 Euclid 空间 $\mathbb{R}^n$ 中的有界闭集, $\varphi$ 是 $F$ 到自身的映射并且满足如下条件: 对于任何 $x,y\in{}F$ ($x\ne{}y$), 有

$$
d(\varphi(x),\varphi(y))<{}d(x,y),\quad{}x\ne{}y.
$$

证明: 映射 $\varphi$ 在 $F$ 中存在唯一的不动点. 对于不闭的有界集这个事实能否成立?

### 解答 1.5-6

先证 $F$ 是紧集, $\varphi$ 连续. 由**例 1.6.1 (有限维空间中相对列紧等价于有界)**, $\mathbb{R}^n$ 中有界集相对列紧; 而 $F$ 是有界闭集, 相对列紧的闭集即紧集, 故 $F$ 是紧集. 由题设 $d(\varphi(x),\varphi(y))<{}d(x,y)$, 对任意 $x_m\to{}x$ 于 $F$, 有 $d(\varphi(x_m),\varphi(x))<{}d(x_m,x)\to0$, 依据**定义 1.1.2 (极限)**, $\varphi(x_m)\to\varphi(x)$, 故 $\varphi$ 连续.

再在紧集 $F$ 上定义连续函数 $g$ 并取最小值. 令 $g(x)=d(x,\varphi(x))$ ($x\in{}F$). 依据**例 1.4.3 (距离函数连续)**, 距离函数连续; 又 $\varphi$ 连续, 故 $g$ 是紧集 $F$ 上的连续函数. 依据**推论 1.6.3 (连续函数达到上下确界)**, $g$ 在 $F$ 上达到下确界, 即存在 $x_0\in{}F$ 使 $g(x_0)=\min_{x\in{}F}g(x)$.

然后证最小值点必为不动点. 反设 $g(x_0)>0$, 即 $\varphi(x_0)\ne{}x_0$. 因 $\varphi(x_0)\in{}F$ 且 $x_0\ne\varphi(x_0)$, 由题设严格压缩条件,

$$
g(\varphi(x_0))=d(\varphi(x_0),\varphi(\varphi(x_0)))<{}d(x_0,\varphi(x_0))=g(x_0),
$$

这与 $g(x_0)$ 是 $g$ 在 $F$ 上的最小值矛盾. 故 $g(x_0)=0$, 即 $d(x_0,\varphi(x_0))=0$. 依据**定义 1.1.1 (度量空间)** (i) 的正定性, $\varphi(x_0)=x_0$, 即 $x_0$ 是不动点.

最后证唯一性. 若 $x,y\in{}F$ 都是不动点且 $x\ne{}y$, 则由题设 $d(x,y)=d(\varphi(x),\varphi(y))<{}d(x,y)$, 矛盾. 故不动点唯一.

$\blacksquare$

关于不闭的有界集: 该事实不成立. 取 $F=(0,1]$ ($\mathbb{R}$ 中的有界非闭集), 定义 $\varphi(x)=\frac{x}{2}$. 对任意 $x\ne{}y\in{}F$, $d(\varphi(x),\varphi(y))=\frac{\left|x-y\right|}{2}<{}d(x,y)$, 满足题设严格压缩条件; 但方程 $\frac{x}{2}=x$ 的解为 $x=0\notin{}F$, 故 $\varphi$ 在 $F$ 中无不动点. 因而对不闭的有界集, 该结论不成立.

$\blacksquare$

> 不闭自然不完备, 因此多次压缩后的点很容易溜出定义域.

## 1.5-7 (Newton 迭代法的局部收敛性)

(Newton 迭代法) 设 $f$ 是定义在 $[a,b]$ 上的二次连续可微实函数, $[a,b]$ 中点 $\overline{x}$ 满足 $f(\overline{x})=0$, $f'(\overline{x})\ne0$. 证明: 存在点 $\overline{x}$ 的一个邻域 $U$, 使得对任意 $x_0\in{}U$, 迭代序列

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)},\quad{}n=0,1,2,\cdots
$$

都收敛于 $\overline{x}$.

### 解答 1.5-7

先写出 Newton 映射及其在根点处的导数. 令 $N(x)=x-\frac{f(x)}{f'(x)}$, 其定义域为使 $f'(x)\ne0$ 的开集. 因 $f$ 二次连续可微且 $f'(\overline{x})\ne0$, $N$ 在 $\overline{x}$ 的某邻域内连续可微, 且

$$
N'(x)=1-\frac{f'(x)^2-f(x)f''(x)}{f'(x)^2}=\frac{f(x)f''(x)}{f'(x)^2}.
$$

代入 $x=\overline{x}$ 并利用 $f(\overline{x})=0$, 得 $N'(\overline{x})=\frac{f(\overline{x})f''(\overline{x})}{f'(\overline{x})^2}=0$.

再选取压缩区间. 因 $N'$ 连续且 $N'(\overline{x})=0$, 存在 $\delta>0$, 使当 $\left|x-\overline{x}\right|\le\delta$ 时 $\left|N'(x)\right|\le\frac12<1$. 对任意 $x,y\in[\overline{x}-\delta,\overline{x}+\delta]$, 依据微分中值定理, 存在 $\xi$ 介于 $x,y$ 之间使

$$
\left|N(x)-N(y)\right|=\left|N'(\xi)\right|\left|x-y\right|\le\frac12\left|x-y\right|.
$$

故 $N$ 在闭区间 $[\overline{x}-\delta,\overline{x}+\delta]$ 上以 $\frac12$ 为压缩系数, 依据**定义 1.5.2 (压缩映射)**, $N$ 是该闭区间上的压缩映射.

最后取不变闭区间并应用不动点定理. 记 $B=[\overline{x}-\delta,\overline{x}+\delta]$. 因 $N(\overline{x})=\overline{x}-\frac{f(\overline{x})}{f'(\overline{x})}=\overline{x}$, 对任意 $x\in{}B$, 由上面的压缩估计,

$$
\left|N(x)-\overline{x}\right|=\left|N(x)-N(\overline{x})\right|\le\frac12\left|x-\overline{x}\right|\le\frac{\delta}{2}<\delta,
$$

故 $N(B)\subset{}B$. 又 $B$ 是完备度量空间 $\mathbb{R}$ 的闭子集, 依据**引理 1.4.1 (基本点列与完备性)** (iii), $B$ 完备. 依据**定理 1.5.1 (Banach 不动点定理)**, $N$ 在 $B$ 内有唯一不动点; 而 $N(\overline{x})=\overline{x}$, 故该不动点即为 $\overline{x}$. 依据**注 1.5.1 (迭代法的误差估计)**, 从任意初值 $x_0\in{}B$ 出发的迭代 $x_{n+1}=N(x_n)$ 收敛于 $\overline{x}$.

故取 $U=B(\overline{x},\delta)$ ($\overline{x}$ 的邻域), 对任意 $x_0\in{}U$, Newton 迭代序列 $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$ 收敛于 $\overline{x}$.

$\blacksquare$
