# 3.2-4 (满射算子与闭映射)

设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$, $T$ 是满射. $T$ 是否一定为闭映射 (即 $T$ 将 $X$ 中的闭集映成 $Y$ 中的闭集)? 说明理由.

# 3.2-5 (满射算子的有界原像)

设 $X,Y$ 是 Banach 空间, $T\in{}B(X,Y)$, 且 $TX=Y$. 证明: 存在常数 $N$, 使得对 $Y$ 中任何收敛于 $y_0$ 的点列 $\{y_n\}$, 都可找到 $X$ 中的一个点列 $\{x_n\}$, $\|x_n\|\le{}N\|y_n\|$, $Tx_n=y_n$ ($n=0,1,2,\ldots$), 且 $x_n\to{}x_0$.

# 3.2-7 (Fourier 变换的非满射性)

在**习题 2.5-6** 中证明了 Fourier 变换 $\mathcal{F}:f\mapsto\hat{f}$ 是从 $L^1(\mathbb{R})$ 到 $c_0(\mathbb{R})$ 的单射.

(i) 令 $f(x)=\chi_{[-n,n]}(x)\sin{}x$, 计算它的 Fourier 变换 $\hat{f}$.

(ii) 证明 $\mathcal{F}:f\mapsto\hat{f}$ 不是满射.

# 3.2-9 (幂等算子的分解)

设 $X$ 为线性空间, $P$ 为 $X$ 上幂等算子.

(i) 证明: $I-P$ 也是 $X$ 上幂等算子.

(ii) 记 $L_P=\{x:Px=x\}$, $L_{I-P}=\{x:Px=0\}$. 证明:

$$
X=L_P\oplus{}L_{I-P}.
$$

(iii) 设 $E,L$ 是 $X$ 的线性子空间, 并且 $X=E\oplus{}L$, 作 $X$ 上的算子 $P_E$: 当 $x=y+z$ ($y\in{}E$, $z\in{}L$) 时规定 $P_Ex=y$. 证明: $P_E$ 是 $X$ 上幂等算子, 并且 $E=R(P_E)$, $L=\ker{}P_E$.

# 3.2-12 (对偶泛函连续蕴涵算子有界)

设 $X,Y$ 都是 Banach 空间, $T$ 是 $X\mapsto{}Y$ 的线性算子. 证明: 如果对每个 $f\in{}Y^*$, $f(Tx)$ 作为空间 $X$ 上的泛函是连续线性泛函, 那么 $T\in{}B(X,Y)$.

# 3.2-13 (强范数下的算子有界性)

设 $(E,\|\cdot\|)$ 是 Banach 空间, $(F,\|\cdot\|_1)$ 是赋范线性空间. 若 $F$ 上有第二个范数 $\|\cdot\|_2$ 使得 $(F,\|\cdot\|_2)$ 是 Banach 空间, 且 $\|\cdot\|_2$ 强于 $\|\cdot\|_1$, 证明: 任何 $E\mapsto(F,\|\cdot\|_1)$ 的有界线性算子 $T$ 也是 $E\mapsto(F,\|\cdot\|_2)$ 上的有界线性算子.

# 3.2-14 ($L^2[0,1]$ 上的算子限制到 $C[0,1]$)

设 $T$ 是 $L^2[0,1]$ 上有界线性算子. 如果 $T$ 把 $L^2[0,1]$ 中连续函数映射成连续函数, 证明: $T$ 是 $C[0,1]$ 上有界线性算子.

# 3.2-15 (两个范数的强弱比较)

设 $X$ 为线性空间, $\|\cdot\|_1,\|\cdot\|_2$ 是 $X$ 上的两个范数. 如果凡对 $\|\cdot\|_1$ 为连续的线性泛函, 也为 $\|\cdot\|_2$ 连续, 那么存在数 $c>0$, 使得对一切 $x\in{}X$,

$$
\|x\|_1\le{}c\|x\|_2.
$$

# 3.2-16 (共鸣定理中完备性假设的必要性)

举例说明共鸣定理中空间完备性的假设不可除去.

# 3.2-20 (Fourier 级数部分和的范数)

设 $C_{2\pi}$ 是直线上周期为 $2\pi$ 的连续函数全体组成的 Banach 空间. 对 $x(t)\in{}C_{2\pi}$ 令

$$
a_n=\frac1\pi\int_0^{2\pi}x(t)\cos{}nt\,dt,\quad{}b_n=\frac1\pi\int_0^{2\pi}x(t)\sin{}nt\,dt\quad(n=0,1,2,\ldots),
$$

则 $x(t)$ 有 Fourier 展开

$$
x(t)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}(a_n\cos{}nt+b_n\sin{}nt).
$$

记部分和 $S_n(x)(t)=\frac{a_0}{2}+\sum_{k=1}^{n}(a_k\cos{}kt+b_k\sin{}kt)$, 证明:

(i) $S_n(x)(s)=\frac1{2\pi}\int_0^{2\pi}x(t)\frac{\sin((2n+1)(t-s)/2)}{\sin((t-s)/2)}dt$.

(ii) $S_n$ 是从 $C_{2\pi}$ 到 $C_{2\pi}$ 的有界线性算子, 并且 $\|S_n\|=\frac1\pi\int_0^{\pi}|\frac{\sin(2n+1)t}{\sin{}t}|dt$.

(iii) $\lim_{n\to\infty}\|S_n\|=\infty$.

(iv) 存在连续周期函数, 其 Fourier 级数不是一致收敛的.

(v) 将 $S_n$ 看成从 $L^1[0,2\pi]$ 到 $L^1[0,2\pi]$ 的线性算子, 利用同样的方法证明: 存在可积函数, 其 Fourier 级数在 $L^1[0,2\pi]$ 中不是收敛的.

# 3.2-21 (Fourier 级数映射的非满射性)

在**习题 2.5-15** 中证明了 Fourier 级数 $f\mapsto\{\hat{f}(n)\}_{n\in\mathbb{Z}}$ 是从 $L^1([0,2\pi])$ 到 $c_0(\mathbb{Z})$ 的单射, 证明这个映射不是满射.
