# 4.1-1 (多项式的谱映射定理)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. 对于 $C$ 上的一个多项式 $p(z)=\sum_{k=0}^{n}a_kz^k$, 定义 $p(T)=\sum_{k=0}^{n}a_kT^k$. 证明: $\sigma(p(T))=p(\sigma(T))$.

# 4.1-2 (幂范小于 1 蕴含 $I-T$ 可逆)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. 若存在正整数 $m$ 使得 $\|T^m\|<1$, 证明 $I-T$ 可逆.

# 4.1-3 (不同特征值对应的特征向量线性无关)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. $\lambda_1,\lambda_2,\ldots,\lambda_n$ 为 $T$ 的特征值, 对每个 $i$, 设 $x_i$ 是对应于 $\lambda_i$ 的特征向量. 证明: $x_1,x_2,\ldots,x_n$ 线性无关.

# 4.1-4 ($I-AB$ 与 $I-BA$ 可逆性等价)

设 $A,B$ 是复 Banach 空间 $X$ 上的有界线性算子. 证明: $I-AB$ 可逆当且仅当 $I-BA$ 可逆.

# 4.1-5 ($L^2[0,1]$ 上乘法算子的谱分类)

对 Lebesgue 可测函数 $\phi\in{}L^\infty[0,1]$ 定义 $L^2[0,1]$ 上的有界线性算子 $M_\phi$ 为 $M_\phi(f)=\phi{}f$. 求 $\sigma(M_\phi)$, $\sigma_p(M_\phi)$, $\sigma_c(M_\phi)$, $\sigma_r(M_\phi)$.

# 4.1-6 ($l^2$ 上对角乘法算子的谱分类)

对于有界序列 $\{a_n\}$ 定义 $l^2$ 上的有界线性算子 $T$ 为

$$
T(x_1,x_2,\ldots)=(a_1x_1,a_2x_2,\ldots).
$$

求 $\sigma(T)$, $\sigma_p(T)$, $\sigma_c(T)$, $\sigma_r(T)$.

# 4.1-8 (自伴算子的谱含于实数轴)

设 $T$ 是复 Hilbert 空间 $H$ 上的有界算子. 若 $T$ 为自伴算子, 即 $T=T^*$, 证明:

(i) 对任意 $x\in{}H$, 成立 $\|(T+iI)x\|\ge\|x\|$, $\|(T-iI)x\|\ge\|x\|$;

(ii) $T\pm{}iI$ 均是可逆的;

(iii) $\sigma(T)\subset{}R$.

# 4.1-10 (预解集边界上预解式的范数发散)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子. 若预解集 $\rho(T)$ 中的一个点列 $\{\lambda_n\}$ 收敛于点 $\lambda$, 证明: $\lambda\in\sigma(T)$ 当且仅当 $\|(\lambda_n{}I-T)^{-1}\|\to\infty$ ($n\to\infty$).

# 4.1-11 (谱在算子序列扰动下的稳定性)

设 $T$ 是复 Banach 空间 $X$ 上的有界线性算子, $\lambda\in\rho(T)$. 若 $B(X)$ 中算子列 $\{T_n\}$ 收敛于 $T$, 证明: 当 $n$ 充分大时, $\lambda\in\rho(T_n)$.

# 4.1-15 (乘积与和的谱半径)

设 $A,B$ 是复 Banach 空间 $X$ 上的有界线性算子. 证明:

(i) $r(AB)=r(BA)$;

(ii) 当 $A,B$ 可交换时, $r(A+B)\le{}r(A)+r(B)$, 并举例说明, 对不可交换的情况不等式不成立.
