# Hecke 特殊值、范数下降与 GRH 边界

本节展开[第三章的 theta 提升](ch03-riemann-zeros-fejer-and-landau.md#sec-ou-3-1-1-rallis-bridge)所用的 Hecke 特殊值，并区分可经范数下降到 Dirichlet GRH 的有限阶角色与仍需新零点控制的角色。

**Hecke 特殊值与 Hecke GRH 的边界。** [@thm-ou-ch03-rallis-bridge] 提供提升内积的机制；同一紧凑版模块中的 [`LValueData.inner_trivialLift_self_eq_L`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L191) 将其用于来自 $U(1)$ 的提升。以下是该外部源码的具体接口（`EXT-LEAN`），不另沿用定理盒的徽章。目标秩为 $2k$、$k>1$；[数据定义](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L91)要求 $\mu$ 在每个无穷处 $\tau$ 的权重为 $-(a_\tau+k)$，其中 $a_\tau=\operatorname{jetDeg}(\tau)\ge0$，有限处的分歧限于指定处集。令 $\Xi$ 为库中按等级指数归一化的提升，$h_X$ 为钩长因子，$d_X$ 为权表示维数，$M_X,Q_X$ 为数据中选定处与扭曲处的指标集，则

$$
\begin{aligned}
\langle\Xi,\Xi\rangle&=C_X A_Xh_Xd_X L^S(k,\mu^{-1})B_X^{2k-1},\\
A_X&=\prod_{i\in M_X}(Nw_i-1),\\
B_X&=\prod_{i\in Q_X}Nw_i,\qquad C_X\ne0.
\end{aligned}
$$

$C_X$ 保留源码中的商体积与 Euler 乘积归一化；$L^S$ 删除指定处及其共轭处的 Euler 因子，底层 Hecke 角色为 $x\mapsto\mu(x/\bar x)^{-1}$。整数 $k$ 使用库的酉归一化。特别地，源形式为常值 $1$ 并不使核中的 $\mu$ 平凡；有限阶辅助扭曲也不改变其非零无穷权重。

有限阶角色本身呈现另一种边界。以下为手工推导（`ARGUED`）：设 $E$ 为次数 $2g$ 的 CM 域，$\psi$ 为任意有限阶 Hecke 角色。每个复无穷处的 $\mathbb C^\times$ 连通，其连续有限像只能为 $1$，故

$$
L_\infty(s,\psi)=\Gamma_{\mathbb C}(s)^g,\qquad
\Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s).
$$

Deligne 意义下的临界整数 $j$ 要求 $L_\infty(s,\psi)$ 在 $s=j$ 及对偶因子 $L_\infty(1-s,\psi^{-1})$ 在 $s=j$ 都无极点。$\Gamma$ 恰在非正整数有极点，因此两项条件分别为 $j\ge1$ 与 $j\le0$，不可能同时成立。有限阶 CM Hecke 角色没有临界整数；增加有限导子、乘有限阶角色或删除有限个 Euler 因子，都不改变这项无穷处障碍。这并不妨碍 $L(j,\psi)$ 在整数 $j>1$ 由绝对收敛 Euler 乘积非零，也不否定其 GRH。

**Dirichlet GRH 已覆盖的虚二次特例。** 范数拉回给出一类可分解为两个狄利克雷因子的 Hecke $L$ 函数。[`QuadField.eulerProd_one_eq_zeta_mul`](lean:D5/S3/Zeros/GRH/Lib/CM/Genus/QuadraticZeta.QuadField.eulerProd_one_eq_zeta_mul)已经给出其中未扭曲的一步：对素数 $d\equiv7\pmod8$、$K=\mathbb Q(\sqrt{-d})$ 及实数 $\sigma>1$，库中的 $\operatorname{eulerProd}(1,\sigma)=\zeta(\sigma)L(\sigma,\chi_d)$，$\chi_d(n)=(n/d)$。更一般的公式以下为手工推导（`ARGUED`）：设 $K$ 为任意虚二次域，判别式为 $D_K$，本原二次特征为 $\eta=\chi_K$；把本原狄利克雷特征 $\chi$ 视为有限阶 idele 类特征，令 $\theta=\chi\circ N_{K/\mathbb Q}$，则

$$
L_K(s,\theta)=L(s,\chi)L\bigl(s,(\chi\eta)^{\rm prim}\bigr).
$$

这里 $(\chi\eta)^{\rm prim}$ 是乘积诱导的本原特征，各函数保留其本原 Euler 因子。类域论把范数拉回对应到 Galois 特征的限制；指数为二的置换表示分成对称、反对称两条线 $1\oplus\eta$，故 $\operatorname{Ind}_{G_K}^{G_{\mathbb Q}}\theta\simeq\chi\oplus\chi\eta$，其中 $G_F=\operatorname{Gal}(\overline{\mathbb Q}/F)$，角色与其 Galois 对应使用同一记号。Artin $L$ 函数在诱导下不变（Milne，[Class Field Theory](https://www.jmilne.org/math/CourseNotes/CFT.pdf)，VIII §10），而每个素数处惯性不变子空间上的 Frobenius 行列式随直和相乘，因此分歧因子也保留。先在 $\operatorname{Re}s>1$ 比较 Euler 乘积，再由亚纯延拓得到全平面恒等式。

本原化不可省略。若 $\chi=\eta$，则 $\theta=1$、$(\chi\eta)^{\rm prim}=1$，公式给出 $\zeta_K(s)=\zeta(s)L(s,\eta)$；若改用模 $|D_K|$ 的主特征，会误多出 $\prod_{p\mid D_K}(1-p^{-s})$。在 $0<\operatorname{Re}s<1$ 内，两因子均全纯，零点重数相加，故本章引述的 Dirichlet GRH 已覆盖这些范数拉回 $L$ 函数，特别是每个虚二次域的 $\zeta_K$；这个临界带推论仍是手工组合。

对 $K$ 上的有限阶 Hecke 角色 $\psi$，范数拉回条件恰等价于 $\psi^\tau=\psi$，其中 $\tau$ 为 $K/\mathbb Q$ 的非平凡自同构。一个方向由 $N(\tau x)=N(x)$ 得到。反方向在 Galois 记号下，复共轭 $c$ 的阶为 $2$，且 $c\notin G_K$，故 $G_{\mathbb Q}=G_K\rtimes\langle c\rangle$；共轭不变性使 $\psi$ 可通过指定 $\chi(c)=1$ 延拓为连续有限阶 $G_{\mathbb Q}$ 特征。Kronecker–Weber 定理将其识别为本原狄利克雷特征，类域论再把限制识别为范数拉回；两个延拓相差 $\eta$。

新边界由不满足共轭不变性的角色给出。若 $\psi^\tau\ne\psi$，诱导表示限制回 $G_K$ 后为被 $\tau$ 交换的两条不同特征线。因此它没有 $G_{\mathbb Q}$ 不变的一维子空间，是不可约的二面体型表示，不能使用上述两条狄利克雷特征线的分解。这些 Hecke/Artin 情形仍需临界带零点控制；特殊值非消失与上述二次 $\zeta_K$ 特例都不补上这一步，也不推出零点单重性。

因此，把提升公式中带非零权重的角色直接换成有限阶 $\psi$，不能沿用原假设；若要经变权角色的特殊值逼近有限阶角色，还须另证极限、周期与分母控制。现有特殊值与体积机制服务于约 $76\,000$ 行紧凑证明的 Dirichlet GRH 终局，尚未给出一般 Hecke $L$ 函数的临界带零点控制，也不构造以黎曼零点为谱的自伴算子或单独构成独立的人类可读 RH 证明。一般 Dedekind、Hecke、Artin GRH 与零点单重性仍各需新的论证。
