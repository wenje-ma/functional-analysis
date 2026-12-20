# 2.3-1 (有限个给定值的线性泛函与范数估计)

设 $E$ 是赋范线性空间, $x_1,x_2,\cdots,x_k\in{}E$, $\alpha_1,\alpha_2,\cdots,\alpha_k$ 是一组数. 在 $E$ 上存在线性泛函 $f$, 使得 $f(x_\nu)=\alpha_\nu$, $\nu=1,2,\cdots,k$, 证明: $\|f\|\le{}M$ 的充要条件是: 对于任意的一组数 $t_1,t_2,\cdots,t_k$, 成立

$$
|\sum_{\nu=1}^{k}t_\nu\alpha_\nu|\le{}M\|\sum_{\nu=1}^{k}t_\nu{}x_\nu\|.
$$

# 2.3-2 (对偶族与线性无关性)

设 $\{x_\alpha:\alpha\in\Lambda\}$, $\{f_\alpha:\alpha\in\Lambda\}$ 分别是赋范线性空间 $X$ 与 $X^{*}$ 中的两族向量. 若满足 $f_\alpha(x_\beta)=\delta_{\alpha\beta}$, $\alpha,\beta\in\Lambda$, 则称 $\{x_\alpha\}$ 和 $\{f_\alpha\}$ 是对偶族. 证明:

(i) 当 $\{x_\alpha\}$, $\{f_\alpha\}$ 是对偶族时, $\{x_\alpha\}$, $\{f_\alpha\}$ 必分别是 $X$ 和 $X^{*}$ 中的线性无关组.

(ii) 若 $\{x_\alpha\}$ 满足: $x_\alpha\notin\operatorname{span}\{x_\beta:\beta\neq\alpha,\beta\in\Lambda\}$, $\forall\alpha\in\Lambda$, 则必存在 $\{f_\alpha\}$, 使得 $\{x_\alpha\}$, $\{f_\alpha\}$ 是对偶族.

(iii) 在 $X$ 是线性空间的情况下, 对任何一族线性无关向量 $\{x_\alpha\}$, 必存在一族相应的线性泛函 $\{f_\alpha\}$, 使得 $f_\alpha(x_\beta)=\delta_{\alpha\beta}$, 并且 $\{f_\alpha\}$ 必也是线性无关的.

# 2.3-3 ($X\times{}Y$ 与等价范数下的对偶分解)

(i) 设 $X,Y$ 是两个赋范线性空间, 在 $X\times{}Y$ 上定义 $\|(x,y)\|=\max(\|x\|,\|y\|)$. 证明: 对于任意的 $F\in(X\times{}Y)^{*}$, 必定存在唯一的一对 $f\in{}X^{*}$, $g\in{}Y^{*}$, 使得 $F(x,y)=f(x)+g(y)$. 如果在 $X^{*}\times{}Y^{*}$ 上定义 $\|(f,g)\|=\|f\|+\|g\|$, 那么 $F\mapsto(f,g)$ 的映射是 $(X\times{}Y)^{*}$ 到 $X^{*}\times{}Y^{*}$ 的保范线性同构.

(ii) 设 $\|\cdot\|_1$, $\|\cdot\|_2$ 是线性空间 $X$ 上的两个范数, 记 $(X,\|\cdot\|_i)$ ($i=1,2$) 的对偶空间为 $X_i^{*}$, 并在 $X$ 上赋范数 $\|x\|=(\|x\|_1^2+\|x\|_2^2)^{\frac12}$. 证明: $F\in(X,\|\cdot\|)^{*}$ 成立的条件是存在 $f_i\in{}X_i^{*}$, 使得 $F=f_1+f_2$.

# 2.3-4 (无穷维空间的对偶空间仍无穷维)

对于赋范线性空间 $X$, 证明: $X$ 是无穷维空间当且仅当 $X^{*}$ 是无穷维空间.

# 2.3-5 (算子空间的完备性传递给值域)

设 $X,Y$ 是两个赋范线性空间. 证明: 若 $X\neq\{0\}$, 并且 $\mathfrak{B}(X,Y)$ 是 Banach 空间, 则 $Y$ 必是 Banach 空间.

# 2.3-6 ($l^{\infty}$ 值算子的保范延拓)

设 $L$ 是赋范线性空间 $X$ 的子空间, $T\in\mathfrak{B}(L,l^{\infty})$, 证明: 存在线性延拓 $\tilde{T}\in\mathfrak{B}(X,l^{\infty})$, 使得 $\tilde{T}\vert_L=T$ 且 $\|\tilde{T}\|=\|T\|$.

# 2.3-11 ($l^{1}$ 给出的 $l^{\infty}$ 上的泛函及其不可表示性)

对于任意的 $\alpha=(\alpha_1,\alpha_2,\cdots)\in{}l^1$, 证明:

$$
f(x)=\sum_{n=1}^{\infty}x_n\alpha_n,\quad\forall{}x=(x_1,x_2,\cdots)\in{}l^{\infty}
$$

给出了 $l^{\infty}$ 上的一个连续线性泛函. 举例说明 $l^{\infty}$ 上存在连续线性泛函不能表示成上述形式.

# 2.3-12 (Green 函数)

令 $\Delta=\frac{\partial^2}{\partial{}x^2}+\frac{\partial^2}{\partial{}y^2}$. 设 $\Omega$ 是平面上的有界开区域, 它的边界 $\partial\Omega$ 是光滑的. 对于带有 Dirichlet 边界值条件的 Laplace 方程

$$
\begin{cases}\Delta{}u(x)=0,&x\in\Omega,\\u\vert_{\partial\Omega}=f,\end{cases}
$$

一个重要的解法是寻找 $\bar{\Omega}$ 上的一类 Green 函数 $G(x,y)$, 使得

$$
\int_{\Omega}h(x)G(x,y)dm(x)=h(y);\quad{}G(x,y)=0,\quad\forall{}y\in\partial\Omega.
$$

令 $B=C(\partial\Omega)$ 是 $\partial\Omega$ 上连续函数全体. 设 $B_0=\{g\in{}B:\Delta{}u(x)=0,u\vert_{\partial\Omega}=g\;\text{有解}\}$, 由调和函数的极大模定理容易得到, 对于 $g\in{}B_0$ 解 $u$ 是唯一的. 对于 $P\in\Omega$, 定义 $B_0$ 上的线性泛函 $l_P$ 如下:

$$
l_P(g)=u(P),
$$

这里 $u$ 是边值为 $g$ 的调和函数.

(i) 证明: $l_P$ 是一个有界线性泛函, 计算其范数.

(ii) 证明: $l_P$ 可以保范地延拓到整个 $B$ 上.

我们仍然用 $l_P$ 来表示这个延拓. 对任意一点 $(a,b)\notin\partial\Omega$, 考虑 $B$ 中的函数

$$
\psi_{(a,b)}(x,y)=\ln{}d((a,b),(x,y)).
$$

这里 $d((a,b),(x,y))=\sqrt{(a-x)^2+(b-y)^2}$ 为 Euclid 空间度量.

(iii) 证明: $\psi$ 关于变量 $(a,b)$ 满足 Laplace 方程 $\frac{\partial^2\psi}{\partial{}a^2}+\frac{\partial^2\psi}{\partial{}b^2}=0$.

(iv) 令 $k_P((a,b))=\frac{1}{2\pi}l_P(\psi_{(a,b)})$. 证明: $k_P((a,b))$ 在 $\partial\Omega$ 的补集上是调和函数.

(v) 当 $(a,b)\notin\bar{\Omega}$ 即在 $\Omega$ 外时, 计算 $k_P((a,b))$.

对于 $\Omega$ 中离边界足够近的点 $Q=(a,b)$, 我们承认: $Q$ 关于边界上到它最近的那一点处的切线的对称点 $Q'$ 在 $\Omega$ 外. 并且当 $Q$ 到边界的距离趋于 $0$ 时,

$$
\frac{d(z,Q)}{d(z,Q')}
$$

在 $z\in\partial\Omega$ 上是一致趋于 $1$ 的 (这一结论来自边界 $\partial\Omega$ 是光滑的).

(vi) 证明: 当 $Q$ 到边界的距离趋于 $0$ 时, $\|\psi_Q-\psi_{Q'}\|$ 趋于 $0$, 且 $k_P(Q)-k_P(Q')$ 趋于 $0$.

(vii) 证明: $k_P(Q)$ 是一个 $\Omega$ 上的调和函数, 并且在 $\bar{\Omega}$ 上连续, 在边界上的值为 $\frac{1}{2\pi}\ln{}d(P,Q)$.

实际上, 由边界的光滑性我们能得到 $k_P(Q)$ 在 $\bar{\Omega}$ 上二阶连续可微. 记 $g_0(P,Q)=k_P(Q)$, 令

$$
G(P,Q)=-\frac{1}{2\pi}\ln{}d(P,Q)+g_0(P,Q).
$$

(viii) 若 $h$ 在 $\bar{\Omega}$ 上二阶连续可微, 且在 $\Omega$ 内 $\Delta{}h=0$, 证明: $h(P)=\int_{\partial\Omega}h(Q)\frac{\partial{}G(P,Q)}{\partial{}n}dQ$ ($\forall{}P\in\Omega$), 其中 $\frac{\partial{}G}{\partial{}n}$ 是沿外法线方向的方向导数.

# 2.4-1 (闭集的凸包与凸集的凸包)

在 Euclid 空间 $\mathbb{R}^{n}$ 中, 闭集的凸包是否一定是闭集? 凸集的凸包是否一定是凸集?

# 2.4-2 (超平面与半空间的凸性, 闭性与开性)

设 $f$ 是实赋范线性空间 $V$ 上的线性泛函, $c$ 为实数. 证明:

(i) 超平面 $V_c(f)=\{x:f(x)=c\}$ 和它决定的半空间 $\{x:f(x)\ge{}c\}$, $\{x:f(x)\le{}c\}$, $\{x:f(x)>c\}$, $\{x:f(x)<{}c\}$ 都是凸集.

(ii) 当 $f$ 连续时, $\{x:f(x)\ge{}c\}$, $\{x:f(x)\le{}c\}$ 是闭的, $\{x:f(x)>c\}$, $\{x:f(x)<{}c\}$ 是开的.

(iii) $V_c(f)$ 和半空间中任一个具有内点时, $f$ 是连续的.

# 2.4-3 (吸收闭凸集的 Minkowski 泛函)

设 $V$ 是实赋范线性空间, $M$ 是 $V$ 的吸收闭凸集, 那么 $0\in{}M$. 如果 $p(x)$ 是 $M$ 的 Minkowski 泛函, 那么 $p(x)$ 是下半连续的, 且有 $M=\{x\in{}X:p(x)\le1\}$. 此外, 如果 $M$ 还是有界的, 那么 $p(x)$ 满足 $p(x)=0\Leftrightarrow{}x=0$.

# 2.4-4 (Minkowski 泛函与内点, 闭包的关系)

设 $V$ 是实赋范线性空间, $M$ 是 $V$ 的真凸子集, $0\in{}M^{\circ}$, $p(x)$ 是 $M$ 的 Minkowski 泛函, 证明:

(i) $x\in{}M^{\circ}\Leftrightarrow{}p(x)<1$;

(ii) $\bar{M^{\circ}}=\bar{M}$.
