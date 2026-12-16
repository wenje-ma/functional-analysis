# week13

> **定义 4.1.1 (特征值与特征向量)**
>
> 设 $X$ 是赋范线性空间, $\lambda$ 为一数, $T\in{}B(X,X)$. 若存在 $X$ 中非零向量 $x$ 使 $Tx=\lambda{}x$, 则称 $\lambda$ 是 $T$ 的特征值, 称 $x$ 为 $T$ 相应于 $\lambda$ 的特征向量; $E_\lambda=\{x:Tx=\lambda{}x\}$ 为特征向量空间, 是闭子空间.

> **定义 4.1.2 (正则点, 预解集与谱集)**
>
> 设 $X$ 是复赋范线性空间, $T\in{}B(X)$, $\lambda\in{}C$. 若 $\lambda{}I-T$ 是 $X$ 上的可逆算子 (双射且逆有界), 则称 $\lambda$ 是 $T$ 的正则点, 称 $R_\lambda(T)=(\lambda{}I-T)^{-1}$ 为预解算子; 正则点全体记为 $\rho(T)$, 谱点全体记为 $\sigma(T)$.

> **引理 4.1.2 (Neumann 级数)**
>
> 设 $X$ 为 Banach 空间, $T\in{}B(X)$. 如果 $\|T\|<1$, 那么 $I-T$ 可逆, 并且 $(I-T)^{-1}=\sum_{n=0}^{\infty}T^n$.

> **定理 4.1.1 (谱集的紧性)**
>
> 设 $X$ 为 Banach 空间, $T\in{}B(X)$, 则当 $|\lambda|>\|T\|$ 时 $\lambda\in\rho(T)$; $\rho(T)$ 是开集; $\sigma(T)$ 是紧集.

> **定理 4.1.5 (Gel'fand 谱半径公式)**
>
> 设 $A$ 是 Banach 代数, $T\in{}A$, 那么 $r(T)=\lim_{n\to\infty}\|T^n\|^{1/n}$.

> **定理 4.1.7 (多项式与解析函数的谱映射定理)**
>
> 设 $T$ 是带单位元的 Banach 代数 $A$ 中元素, $\Omega$ 包含 $\{z\in{}C:|z|\le{}r(T)\}$, $f$ 在 $\Omega$ 上解析, 那么 $\sigma(f(T))=f(\sigma(T))$.

> **引理 3.3.1 (共轭算子的核与值域)**
>
> 若 $X$ 和 $Y$ 是 Banach 空间, $T\in{}B(X,Y)$, 则 $\ker{}T^*=R(T)^\perp$, $\ker{}T={}^\perp{}R(T^*)$, 从而 $\overline{R(T)}={}^\perp\ker{}T^*$.

## 4.1-1 (多项式的谱映射定理)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. 对于 $C$ 上的一个多项式 $p(z)=\sum_{k=0}^{n}a_kz^k$, 定义 $p(T)=\sum_{k=0}^{n}a_kT^k$. 证明: $\sigma(p(T))=p(\sigma(T))$.

### 解答 4.1-1

先证 $p(\sigma(T))\subset\sigma(p(T))$. 任取 $z_0\in\sigma(T)$, 由复变函数因式分解, 多项式 $p(z)-p(z_0)$ 以 $z_0$ 为零点, 存在多项式 $q(z)$ 使

$$
p(z)-p(z_0)=(z-z_0)q(z).
$$

把 $z$ 换成 $T$, 代入算子得

$$
p(T)-p(z_0)I=(T-z_0I)q(T)=q(T)(T-z_0I),
$$

其中后一等式用了 $q(T)$ 与 $T$ 可交换. 反设 $p(z_0)\in\rho(p(T))$, 即 $p(T)-p(z_0)I$ 可逆, 则

$$
(T-z_0I)^{-1}=q(T)(p(T)-p(z_0)I)^{-1},
$$

于是 $T-z_0I$ 可逆, 与 $z_0\in\sigma(T)$ 矛盾. 故 $p(z_0)\in\sigma(p(T))$, 即 $p(\sigma(T))\subset\sigma(p(T))$.

再证 $\sigma(p(T))\subset{}p(\sigma(T))$. 设 $\lambda\notin{}p(\sigma(T))$, 即多项式 $\lambda-p(z)$ 在 $\sigma(T)$ 上无零点. 在 $C$ 上将其分解为

$$
\lambda-p(z)=a_n(z-z_1)(z-z_2)\cdots(z-z_n),
$$

其中 $z_j$ 是 $\lambda-p(z)$ 的全部零点, 由 $\lambda\notin{}p(\sigma(T))$ 知 $z_j\notin\sigma(T)$, 即 $z_j\in\rho(T)$, 每个 $T-z_jI$ 可逆. 代入 $T$ 得

$$
\lambda{}I-p(T)=a_n(T-z_1I)(T-z_2I)\cdots(T-z_nI).
$$

右端是有限个可逆算子的乘积, 因而可逆, 故 $\lambda\in\rho(p(T))$. 于是 $\sigma(p(T))\subset{}p(\sigma(T))$.

两向包含合起来, $\sigma(p(T))=p(\sigma(T))$.

$\blacksquare$

## 4.1-2 (幂范小于 1 蕴含 $I-T$ 可逆)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. 若存在正整数 $m$ 使得 $\|T^m\|<1$, 证明 $I-T$ 可逆.

### 解答 4.1-2

由 $T$ 与 $T^m$ 可交换, 因式分解给出

$$
I-T^m=(I-T)(I+T+T^2+\cdots+T^{m-1}).
$$

由**引理 4.1.2 (Neumann 级数)**, $\|T^m\|<1$ 时 $I-T^m$ 可逆, 其逆为 $\sum_{j=0}^{\infty}T^{mj}$. 令

$$
S=(\sum_{j=0}^{\infty}T^{mj})(I+T+T^2+\cdots+T^{m-1}),
$$

则

$$
S(I-T)=(\sum_{j=0}^{\infty}T^{mj})(I-T^m)=I,
$$

同理 $(I-T)S=I$. 故 $I-T$ 可逆, 且

$$
(I-T)^{-1}=(\sum_{j=0}^{\infty}T^{mj})(I+T+T^2+\cdots+T^{m-1}).
$$

$\blacksquare$

## 4.1-3 (不同特征值对应的特征向量线性无关)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. $\lambda_1,\lambda_2,\ldots,\lambda_n$ 为 $T$ 的特征值, 对每个 $i$, 设 $x_i$ 是对应于 $\lambda_i$ 的特征向量. 证明: $x_1,x_2,\ldots,x_n$ 线性无关.

### 解答 4.1-3

对个数 $n$ 作归纳. $n=1$ 时 $x_1\ne0$, 结论成立. 设结论对 $n-1$ 个特征向量成立, 考虑 $n$ 个向量 $x_1,\ldots,x_n$. 设有数 $c_1,\ldots,c_n$ 使

$$
\sum_{i=1}^{n}c_ix_i=0.
$$

两端作用 $T$, 由 $Tx_i=\lambda_ix_i$ 得

$$
\sum_{i=1}^{n}c_i\lambda_ix_i=0.
$$

用第二式减去 $\lambda_n$ 乘第一式,

$$
\sum_{i=1}^{n-1}c_i(\lambda_i-\lambda_n)x_i=0.
$$

由 $\lambda_i\ne\lambda_n$ ($i<n$) 与归纳假设, $\{x_1,\ldots,x_{n-1}\}$ 线性无关, 故 $c_i=0$ ($i=1,\ldots,n-1$). 代回原式得 $c_nx_n=0$, 又 $x_n\ne0$, 故 $c_n=0$. 于是所有系数为零, $\{x_1,\ldots,x_n\}$ 线性无关.

$\blacksquare$

## 4.1-4 ($I-AB$ 与 $I-BA$ 可逆性等价)

设 $A,B$ 是复 Banach 空间 $X$ 上的有界线性算子. 证明: $I-AB$ 可逆当且仅当 $I-BA$ 可逆.

### 解答 4.1-4

设 $I-AB$ 可逆, 记其逆为 $C$. 注意到恒等式

$$
A(I-BA)=(I-AB)A.
$$

令 $D=I+BCA$. 由 $C(I-AB)=(I-AB)C=I$, 即 $C-CAB=I$ 与 $C-ABC=I$, 直接相乘验证:

$$
\begin{aligned}
D(I-BA)&=(I+BCA)(I-BA)=I-BA+BCA-BCABA,\\
(I-BA)D&=(I-BA)(I+BCA)=I+BCA-BA-BABCA.
\end{aligned}
$$

在第一式中用 $CA=BACA$ 代换 $BCABA=B(CAB)CA$, 在第二式中用 $BC=BCABC$ 代换 $BABCA=A(BAB)C$, 两式均化为 $I$. 故

$$
D(I-BA)=(I-BA)D=I,
$$

即 $I-BA$ 可逆, 逆为 $I+BCA$.

反之, $I-BA$ 可逆时, 把上述论证中 $A,B$ 的位置对换, 即得 $I-AB$ 可逆, 逆为 $I+ACB$, 其中 $B$ 端的逆记为 $C$.

两向合起来, $I-AB$ 可逆当且仅当 $I-BA$ 可逆.

$\blacksquare$

## 4.1-5 ($L^2[0,1]$ 上乘法算子的谱分类)

对 Lebesgue 可测函数 $\phi\in{}L^\infty[0,1]$ 定义 $L^2[0,1]$ 上的有界线性算子 $M_\phi$ 为 $M_\phi(f)=\phi{}f$. 求 $\sigma(M_\phi)$, $\sigma_p(M_\phi)$, $\sigma_c(M_\phi)$, $\sigma_r(M_\phi)$.

### 解答 4.1-5

记 $E=\{z\in{}C:\mu(\{t\in[0,1]:\phi(t)=z\})>0\}$ 为 $\phi$ 的取值中取正测度集的点, $M(\phi)$ 为 $\phi$ 的本质值域, 即包含 $\phi$ 几乎处处取值的最小闭集.

先看点谱. $\lambda\in\sigma_p(M_\phi)$ 等价于存在非零 $f\in{}L^2[0,1]$ 使 $(\phi-\lambda)f=0$ 几乎处处成立, 亦即 $\phi=\lambda$ 在 $f\ne0$ 的集合上成立. 这样的非零 $f$ 存在当且仅当 $\mu(\{\phi=\lambda\})>0$, 故

$$
\sigma_p(M_\phi)=E.
$$

再看全谱. 若 $\lambda\notin{}M(\phi)$, 则存在 $\delta>0$ 使 $|\phi(t)-\lambda|\ge\delta$ 几乎处处成立, 于是 $1/(\phi-\lambda)\in{}L^\infty[0,1]$, 乘以它就是 $M_\phi-\lambda{}I$ 的有界逆, 故 $\lambda\in\rho(M_\phi)$.

若 $\lambda\in{}M(\phi)$, 反设 $\lambda\in\rho(M_\phi)$, 则 $M_\phi-\lambda{}I$ 可逆, 逆记为 $S$. 对 $g\in{}L^2[0,1]$, 由 $S(\phi-\lambda)g=g$, 记 $S$ 的乘法元为 $\psi$, 则 $\psi(\phi-\lambda)=1$ 几乎处处, 故 $|\psi|=1/|\phi-\lambda|$. 而 $\lambda\in{}M(\phi)$ 时 $|\phi-\lambda|$ 在正测度集上可任意小, $|\psi|$ 无界, 与 $S\in{}B(L^2[0,1])$ 矛盾. 故 $\lambda\in\sigma(M_\phi)$, 即

$$
\sigma(M_\phi)=M(\phi).
$$

对 $\lambda\in{}M(\phi)\setminus{}E$, $\phi-\lambda$ 几乎处处非零, 故 $M_\phi-\lambda{}I$ 单射. 对任意 $g\in{}L^2[0,1]$, 取

$$
f_n=\frac{g}{\phi-\lambda}\chi_{\{|\phi-\lambda|\ge{}1/n\}},
$$

则 $f_n\in{}L^2[0,1]$ 且 $(M_\phi-\lambda{}I)f_n=g\chi_{\{|\phi-\lambda|\ge{}1/n\}}\to{}g$ 几乎处处; 由被积函数被 $|g|$ 控制, 控制收敛定理给出 $L^2$ 收敛, 故值域在 $L^2[0,1]$ 中稠密. 值域又不等于全空间, 即 $\lambda$ 属连续谱.

剩余谱为空: 由**引理 3.3.1 (共轭算子的核与值域)**, 若值域不稠密, 则 $M_\phi^*$ 有非零核; 本题 $M_\phi^*=M_{\bar\phi}$, 其核非零当且仅当某个 $\bar\phi=0$ 在正测度集上, 相应的 $\phi=0\in{}E$ 已归入点谱. 于是

$$
\sigma_r(M_\phi)=\varnothing,
$$

$$
\sigma_c(M_\phi)=M(\phi)\setminus{}E.
$$

综上,

$$
\sigma(M_\phi)=M(\phi),\qquad
\sigma_p(M_\phi)=E,\qquad
\sigma_c(M_\phi)=M(\phi)\setminus{}E,\qquad
\sigma_r(M_\phi)=\varnothing.
$$

$\blacksquare$

## 4.1-6 ($l^2$ 上对角乘法算子的谱分类)

对于有界序列 $\{a_n\}$ 定义 $l^2$ 上的有界线性算子 $T$ 为

$$
T(x_1,x_2,\ldots)=(a_1x_1,a_2x_2,\ldots).
$$

求 $\sigma(T)$, $\sigma_p(T)$, $\sigma_c(T)$, $\sigma_r(T)$.

### 解答 4.1-6

记 $\overline{\{a_n\}}$ 为序列 $\{a_n\}$ 取值集合的闭包, $E=\{a_n:n=1,2,\ldots\}$ 为其取值全体.

先看点谱. $\lambda\in\sigma_p(T)$ 等价于存在非零 $x=(x_n)\in{}l^2$ 使 $(a_n-\lambda)x_n=0$ 对一切 $n$ 成立. 若 $\lambda=a_k$ 对某个 $k$, 取 $x=e_k$ (第 $k$ 位为 $1$, 其余为 $0$), 则 $Tx=\lambda{}x$, 故 $\lambda\in\sigma_p(T)$; 若 $\lambda$ 不等于任何 $a_n$, 则 $x_n=0$ 对一切 $n$, 无特征向量. 故

$$
\sigma_p(T)=E.
$$

再看全谱. 若 $\lambda\notin\overline{\{a_n\}}$, 则存在 $\delta>0$ 使 $|a_n-\lambda|\ge\delta$ 对一切 $n$ 成立, 序列 $(1/(a_n-\lambda))$ 有界, 定义对角算子 $Sx=((a_n-\lambda)^{-1}x_n)$, 则 $S(\lambda{}I-T)=(\lambda{}I-T)S=I$, 故 $\lambda\in\rho(T)$.

若 $\lambda\in\overline{\{a_n\}}$, 反设 $\lambda\in\rho(T)$, 则 $\lambda{}I-T$ 可逆, 逆有界, 记为 $S=(s_{n}\delta_{nm})$. 由 $S(\lambda{}I-T)=I$ 得 $s_n(a_n-\lambda)=1$, 故 $|s_n|=1/|a_n-\lambda|$. 而 $\lambda$ 是 $\{a_n\}$ 的闭包点, $|a_n-\lambda|$ 可任意小, $|s_n|$ 无界, 与 $S$ 有界矛盾. 故 $\lambda\in\sigma(T)$, 即

$$
\sigma(T)=\overline{\{a_n\}}.
$$

剩余谱为空: 由**引理 3.3.1 (共轭算子的核与值域)**, 若值域不稠密, 则 $T^*$ 有非零核; 本题 $T^*$ 是对角元为 $\bar{a_n}$ 的对角算子, 其核非零当且仅当某个 $\bar{a_n}=0$, 相应的 $a_n\in{}E$ 已归入点谱. 故

$$
\sigma_r(T)=\varnothing,
$$

$$
\sigma_c(T)=\overline{\{a_n\}}\setminus{}E.
$$

综上,

$$
\sigma(T)=\overline{\{a_n\}},\qquad
\sigma_p(T)=E,\qquad
\sigma_c(T)=\overline{\{a_n\}}\setminus{}E,\qquad
\sigma_r(T)=\varnothing.
$$

$\blacksquare$

## 4.1-8 (自伴算子的谱含于实数轴)

设 $T$ 是复 Hilbert 空间 $H$ 上的有界算子. 若 $T$ 为自伴算子, 即 $T=T^*$, 证明:

(i) 对任意 $x\in{}H$, 成立 $\|(T+iI)x\|\ge\|x\|$, $\|(T-iI)x\|\ge\|x\|$;

(ii) $T\pm{}iI$ 均是可逆的;

(iii) $\sigma(T)\subset{}R$.

### 解答 4.1-8

**(i)** 对 $x\in{}H$, 由 $T=T^*$,

$$
\lang{}Tx,x\rang=\lang{}x,Tx\rang=\overline{\lang{}Tx,x\rang},
$$

故 $\lang{}Tx,x\rang$ 是实数. 展开内积,

$$
\begin{aligned}
\|(T+iI)x\|^2&=\lang{}Tx+i{}x,Tx+i{}x\rang\\
&=\|Tx\|^2+\|x\|^2+i\lang{}x,Tx\rang-i\lang{}Tx,x\rang\\
&=\|Tx\|^2+\|x\|^2,
\end{aligned}
$$

其中后两项相消用了 $\lang{}Tx,x\rang$ 为实数. 同理,

$$
\|(T-iI)x\|^2=\|Tx\|^2+\|x\|^2.
$$

两式均不小于 $\|x\|^2$, 故 $\|(T\pm{}iI)x\|\ge\|x\|$.

**(ii)** 由 (i), $(T\pm{}iI)x=0$ 时 $\|x\|=0$, 故 $T\pm{}iI$ 单射. 再由**引理 3.3.1 (共轭算子的核与值域)**,

$$
\ker(T+iI)^*={}^\perp{}R(T+iI),\qquad
\ker(T-iI)^*={}^\perp{}R(T-iI).
$$

而 $(T+iI)^*=T^*-iI=T-iI$, 由 $T-iI$ 单射得 $\ker(T+iI)^*=\{0\}$, 于是 $R(T+iI)$ 在 $H$ 中稠密; 同理 $R(T-iI)$ 稠密.

另一方面 (i) 的估计给出 $T\pm{}iI$ 下有界, 由**定理 3.3.5 (闭值域定理)**, 下有界算子的值域是闭的. 既稠密又闭, 故 $R(T\pm{}iI)=H$, 即 $T\pm{}iI$ 满射. 单射加满射, 由**定理 3.2.2 (Banach 逆算子定理)**, 逆算子有界, 故 $T\pm{}iI$ 可逆.

**(iii)** 任取 $\lambda=\alpha+i\beta\in{}C$, $\beta\ne0$. $T-\alpha{}I$ 仍是自伴算子, 记 $S=T-\alpha{}I$. 对 $x\in{}H$, 展开内积得

$$
\|(S-i\beta{}I)x\|^2=\|Sx\|^2+\beta^2\|x\|^2,
$$

故 $S-i\beta{}I$ 下有界且单射. 由**引理 3.3.1 (共轭算子的核与值域)**, $(S-i\beta{}I)^*=S+i\beta{}I$ 也单射, 故值域稠密; 下有界算子值域闭 (**定理 3.3.5 (闭值域定理)**), 因而值域为全空间. 由**定理 3.2.2 (Banach 逆算子定理)**, $S-i\beta{}I$ 可逆, 即 $T-\lambda{}I$ 可逆, 故 $\lambda\in\rho(T)$.

于是虚部非零的复数均不在 $\sigma(T)$ 中, 即 $\sigma(T)\subset{}R$.

$\blacksquare$

## 4.1-10 (预解集边界上预解式的范数发散)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. 若预解集 $\rho(T)$ 中的一个点列 $\{\lambda_n\}$ 收敛于点 $\lambda$, 证明: $\lambda\in\sigma(T)$ 当且仅当 $\|(\lambda_n{}I-T)^{-1}\|\to\infty$ ($n\to\infty$).

### 解答 4.1-10

先设 $\lambda\in\sigma(T)$. 反设 $\|(\lambda_n{}I-T)^{-1}\|$ 有界, 记上界为 $M$. 由 $\lambda_n\to\lambda$, 对充分大的 $n$ 有 $\|T-\lambda_nI\|<1/M$. 把 $\lambda{}I-T$ 写成

$$
\lambda{}I-T=(\lambda_n{}I-T)+(\lambda-\lambda_n)I,
$$

于是

$$
(\lambda{}I-T)(\lambda_n{}I-T)^{-1}=I+(\lambda-\lambda_n)(\lambda_n{}I-T)^{-1}.
$$

右端与 $I$ 的差的范数不超过 $|\lambda-\lambda_n|M<1$, 由**引理 4.1.2 (Neumann 级数)**, 右端可逆. 左端中 $(\lambda_n{}I-T)^{-1}$ 可逆, 故 $\lambda{}I-T$ 可逆, 与 $\lambda\in\sigma(T)$ 矛盾. 故 $\|(\lambda_n{}I-T)^{-1}\|\to\infty$.

再设 $\lambda\in\rho(T)$, 即 $\lambda{}I-T$ 可逆. 预解式关于 $\lambda$ 在 $\rho(T)$ 上连续 (见**推论 4.1.1** 后的讨论), 而 $\lambda_n\in\rho(T)$ 且 $\lambda_n\to\lambda$, 故

$$
(\lambda_n{}I-T)^{-1}\to(\lambda{}I-T)^{-1}
$$

依算子范数收敛, 因而范数有界, 不趋于无穷.

两向合起来, $\lambda\in\sigma(T)$ 当且仅当 $\|(\lambda_n{}I-T)^{-1}\|\to\infty$.

$\blacksquare$

## 4.1-11 (谱在算子序列扰动下的稳定性)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子, $\lambda\in\rho(T)$. 若 $B(X)$ 中算子列 $\{T_n\}$ 收敛于 $T$, 证明: 当 $n$ 充分大时, $\lambda\in\rho(T_n)$.

### 解答 4.1-11

记 $R_\lambda(T)=(\lambda{}I-T)^{-1}$, 由 $\lambda\in\rho(T)$ 知 $R_\lambda(T)\in{}B(X)$. 把 $\lambda{}I-T_n$ 写成

$$
\lambda{}I-T_n=(\lambda{}I-T)-(T_n-T)=(\lambda{}I-T)(I-(\lambda{}I-T)^{-1}(T_n-T)).
$$

由 $\|T_n-T\|\to0$, 对充分大的 $n$,

$$
\|(\lambda{}I-T)^{-1}(T_n-T)\|\le\|R_\lambda(T)\|\|T_n-T\|<1.
$$

由**引理 4.1.2 (Neumann 级数)**, 括号内的算子 $I-(\lambda{}I-T)^{-1}(T_n-T)$ 可逆, 其逆为

$$
\sum_{k=0}^{\infty}((\lambda{}I-T)^{-1}(T_n-T))^k.
$$

于是 $\lambda{}I-T_n$ 是两个可逆算子的乘积, 因而可逆, 即 $\lambda\in\rho(T_n)$.

故存在 $N$, 当 $n>N$ 时 $\lambda\in\rho(T_n)$.

$\blacksquare$

## 4.1-15 (乘积与和的谱半径)

设 $A,B$ 是复 Banach 空间 $X$ 上的有界线性算子. 证明:

(i) $r(AB)=r(BA)$;

(ii) 当 $A,B$ 可交换时, $r(A+B)\le{}r(A)+r(B)$, 并举例说明, 对不可交换的情况不等式不成立.

### 解答 4.1-15

**(i)** 对任意正整数 $n$,

$$
(AB)^n=A(BA)^{n-1}B,
$$

反复展开即得. 取范数,

$$
\|(AB)^n\|\le\|A\|\|(BA)^{n-1}\|\|B\|.
$$

由**定理 4.1.5 (Gel'fand 谱半径公式)**,

$$
r(AB)=\lim_{n\to\infty}\|(AB)^n\|^{1/n}
\le\lim_{n\to\infty}(\|A\|\|B\|\|(BA)^{n-1}\|)^{1/n}=r(BA).
$$

把 $A,B$ 位置对换, 同理得 $r(BA)\le{}r(AB)$. 故 $r(AB)=r(BA)$.

**(ii)** 设 $AB=BA$. 对正整数 $n$, 二项式展开给出

$$
(A+B)^n=\sum_{k=0}^{n}\binom{n}{k}A^kB^{n-k},
$$

其中 $A,B$ 可交换保证二项式定理可用. 取范数,

$$
\|(A+B)^n\|\le\sum_{k=0}^{n}\binom{n}{k}\|A^k\|\|B^{n-k}\|.
$$

对任意 $\varepsilon>0$, 由谱半径公式, 存在 $N_0$, 当 $k\ge{}N_0$ 时

$$
\|A^k\|\le(r(A)+\varepsilon)^k,\qquad \|B^{n-k}\|\le(r(B)+\varepsilon)^{n-k}.
$$

$k<N_0$ 或 $n-k<N_0$ 的项只有有限个, 其范数不超过 $\|A\|^{N_0}\|B\|^{n-N_0}$ 等, 开 $n$ 次方后极限不超过 $\max\{\|A\|,\|B\|\}$; 谱半径 $r(A)\le\|A\|$, $r(B)\le\|B\|$, 这部分不抬高上界. 对其余项代入,

$$
\sum_{k=0}^{n}\binom{n}{k}\|A^k\|\|B^{n-k}\|
\le(r(A)+r(B)+2\varepsilon)^n+O(n^{N_0}).
$$

开 $n$ 次方后令 $n\to\infty$, 有限项与多项式增长项的 $n$ 次方根趋于 $1$, 再令 $\varepsilon\to0$, 得

$$
r(A+B)=\lim_{n\to\infty}\|(A+B)^n\|^{1/n}\le{}r(A)+r(B).
$$

不可交换时不等式可不成立. 取 $X=C^2$ 按标准 Euclid 范数,

$$
A=\begin{pmatrix}0&1\\0&0\end{pmatrix},\qquad B=\begin{pmatrix}0&0\\1&0\end{pmatrix}.
$$

$A^2=B^2=0$, 故 $r(A)=r(B)=0$. 而

$$
A+B=\begin{pmatrix}0&1\\1&0\end{pmatrix},
$$

其特征值为 $\pm1$, 故 $r(A+B)=1$. 此时

$$
r(A+B)=1>0=r(A)+r(B),
$$

不等式不成立.

$\blacksquare$
