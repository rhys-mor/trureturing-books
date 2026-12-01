# 双探测器的增益比与首次点击

由冻结的临界线定理 [@thm-ou-ch03-imported-rh]，每个非平凡零点可写成 $1/2+ig$，其中 $g\in\mathbb R$。`MODEL` 对 Hopf 相位为 $J$ 的路程取延迟 $\tau=2\lambda|\sin(J/2)|$。两台探测器的正增益 $u,v$ 满足 $u^2+v^2=1$，每对试验共享同一带符号零点纵坐标 $g$。初始纵坐标取自以零为中心的全谱泊松制备 $\mu_a(g)\propto(a^2+g^2)^{-1}$，按重数计。每对试验后独立地以概率 $r=\rho\tau^2$ 决定是否重抽，其中 $a,\rho>0$ 固定，时延须满足 $0\le r\le1$。决定重抽时，从 $\mu_a$ 抽取新值，与所有重抽决定及此前各次抽样独立。其余时候保留原值。给定整条纵坐标路径，所有探测结果相互独立，包括同一对中的两次探测和不同对之间的探测。在纵坐标 $g$ 处，两台探测器的点击概率分别为 $\sin^2(u\tau g/2)$ 与 $\sin^2(v\tau g/2)$，故一对均未点击的概率是 $q_g=\cos^2(u\tau g/2)\cos^2(v\tau g/2)$。记 $S_N$ 为前 $N$ 对试验均无点击的概率。 $\tau=0$ 时每对均无点击。$r=1$ 时，有 $S_N=(\mathbb E_{\mu_a}q_g)^N$。 [单探测器规律与对数观测时长](ch03-s04-s02-four-leg-orthogonal-routes.md#ou-first-click-log-horizon)

## 哪些衰减速率可以出现？ {#ou-paired-gain-rates}

`ARGUED` 固定任一纵坐标，缩放后的点击概率 $d_g^\tau=(1-q_g)/\tau^2$ 趋于 $d_g=g^2/4$。因而各增益比有相同的连续极限速率 $\kappa$，由 $\rho\mathbb E_{\mu_a}[(\rho-\kappa+d_g)^{-1}]=1$ 和 $\rho-\kappa>-\min d_g$ 确定。 取 $\tau\downarrow0$，同时令 $N\tau^2/\log(1/\tau)\to c\in(0,\infty)$。置 $\alpha=v/u$，并记 $F(b)=\min(\kappa,\rho+b/c)$。对正有理 $\alpha$，速率 $-\log S_N/(N\tau^2)$ 趋于 $F(2)$。若 $\alpha$ 无理，令 $\nu$ 为其无理性指数，即使 $|\alpha-p/q|<q^{-w}$ 有无穷多既约有理解的 $w$ 的上确界。全部子列极限填满闭区间

$$
\left[F\!\left(2+\frac{2}{\nu-1}\right),F(4)\right],
\qquad \frac1{\infty-1}=0 .
$$

取 $a=1/2,\rho=1,c=1/10$，单探测器的 Arb 标定（`CERT`）给出 $\kappa\approx50.73048101073114>50$。此时等增益给出 $21$，增益比 $\sqrt2$ 给出 $41$，而刘维尔增益比可在不同子列上达到 $[21,41]$ 中的每个速率。对 $\sqrt2$，由 $|p^2-2q^2|\ge1$ 与狄利克雷逼近得 $\nu=2$。[速率标定](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297358749)

`CERT` 两个有限算例均取固定延迟 $\tau=1/16$，考察中心 $2\pi k/(u\tau)$ 上方的首个零点。增益比为一、$k=1$ 时，中心以下按重数计有 $49$ 个正纵坐标，第 $50$ 个在 $(143.1118458076,143.1118458077)$ 内，并有 $0.2206289<d_g^\tau<0.2206290$。增益比为 $\sqrt2$、$k=70$ 时，中心以下有 $12{,}747$ 个，第 $12{,}748$ 个在 $(12189.4980653378,12189.4980653379)$ 内，并有 $0.0524147<d_g^\tau<0.0524148$。Arb 在每个区间的两端给出的零点计数恰差一，因此所包围的两个零点各为单重。[编号零点计数与区间计算](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297482829)

## 同时返回的计数

置 $L=\log(1/\tau)$，令 $Q(x)=\min\{k\ge1:\|k\alpha\|\le x\}$，这里的范数是到最近整数的距离。固定 $D>0$。若 $|u\tau g|>\pi$ 且 $d_g^\tau\le D$，两个正弦的平方均不超过 $1-q_g$。因此该高度与某个 $2\pi k/(u\tau)$ 的距离一致有界，其中 $k\ne0$ 且 $\|k\alpha\|\le C_D\tau$。第一个正编号至少为 $M=Q(2C_D\tau)$，不同正编号也至少相距 $M$。黎曼–冯·曼戈尔特公式给出每带至多有 $O_D(\log(2+|k|/\tau))$ 个零点，每个的质量为 $O(\tau^2/k^2)$。狄利克雷逼近给出 $M=O_D(1/\tau)$。利用编号间距求和，这些例外高度的总质量满足 $\delta_D\ll_D\tau^2L/M^2$。

为求下界，固定 $\epsilon>0$，取 $k=Q(b\tau)$，其中常数 $b>0$ 充分小。在 $2\pi k/(u\tau)$ 附近选一个充分窄而宽度固定为正的区间，可使两个正弦的绝对值均不超过 $\tau\sqrt{\epsilon/2}$，故 $d_g^\tau\le\epsilon$。冻结的临界线定理 [@thm-ou-ch03-imported-rh] 提供文献估计 $S(T)=O(\log T/\log\log T)$ 所需的 RH 条件。将这一余项界代入黎曼–冯·曼戈尔特公式，固定宽度区间的计数便由主项支配。该区间的零点数按重数计至少为 $\log(k/\tau)$ 的一个正常数倍，故其制备质量至少为 $\tau^2 L/k^2$ 的一个正常数倍。[E. Carneiro、V. Chandee 与 M. B. Milinovich，*Bounding $S(t)$ and $S_1(t)$ on the Riemann hypothesis*（2013），$S(t)$ 的估计定理](https://doi.org/10.1007/s00208-012-0876-z)

## 由返回带得到生存指数

给定纵坐标路径 $(g_j)_{j=1}^N$，各对均无点击的条件概率为 $\prod_{j=1}^N q_{g_j}$。 假定每个固定 $h>0$ 都有 $\log Q(h\tau)/L\to s$。从下界所用的带中抽取初态，并在整个过程中保留同一高度，其极限指数代价至多为 $(2+2s)/c+\rho+\epsilon$。令 $\epsilon\downarrow0$。和单探测器情形一样，先将所有抽样限制在有限高度集，再穷尽零点谱，可得另一个上界 $\kappa$。反向不等式使用 $L^2(\mu_a)$ 上的单步算子 $T=(1-r)\operatorname{diag}(q_g)+r|\sqrt q\rangle\langle\sqrt q|$。若 $\kappa>\rho$，取 $\rho<h_0<\kappa$ 和 $D>h_0-\rho$。在主带内，缩放后的点击概率有界，由第一台探测器的正弦界可知 $|g|$ 有界。因此在例外集之外 $d_g^\tau\ge\min(D,\min d_g-o(1))$。对秩一方程用支配收敛，压缩算子的范数至多为 $1-h_0\tau^2$。例外块的范数至多为 $1-r+r\delta_D$，非对角块至多为 $r\sqrt{\delta_D}$。按单探测器的两子空间估计，对 $t=(N-1)\tau^2$ 有

$$
S_N\ll e^{-h_0t}+\delta_D e^{-(\rho-O(\delta_D))t}.
$$

让 $h_0\uparrow\kappa$ 即得所需的指数下界。若 $\kappa\le\rho$，用全空间秩一方程检验低于 $\kappa$ 的任一正速率即可。所得速率为 $F(2+2s)$。若返回尺度随序列改变，两条质量不等式仍可分别用于限制所有子列极限。

## 连分数与速率闭区间

对有理增益比，$Q$ 最终等于其既约分母。对无理增益比，记连分数收敛分母为 $q_n$，置 $s_0=1/(\nu-1)$。最佳逼近给出 $(q_n+q_{n+1})^{-1}<\|q_n\alpha\|<q_{n+1}^{-1}$ 和 $\min_{1\le j<q_n}\|j\alpha\|=\|q_{n-1}\alpha\|$。在相邻收敛分母间使用这些界，并用收敛分数逼近无理性指数，即得 $s_0=\liminf\log q_n/\log q_{n+1}$。对每个固定 $h>0$，指数的定义与狄利克雷逼近给出 $s_0-o(1)\le\log Q(h\tau)/L\le1+o(1)$，故各子列极限都落在所述区间内。

取 $\tau=e^{-\sqrt{\log q_n}}/q_n$。其任一固定倍数最终都小于 $\|q_{n-1}\alpha\|$，结合全尺度上界即可达到端点 $s=1$。对 $s_0<s<1$，取一条满足 $\log q_n/\log q_{n+1}<s-\eta$ 的子列，其中 $\eta>0$。取 $\tau=q_n^{-1/s}$，则任一固定倍数最终都位于 $\|q_n\alpha\|$ 与 $\|q_{n-1}\alpha\|$ 之间，从而 $Q(h\tau)=q_n$，指数趋于 $F(2+2s)$。用对角子列可达下端点。若 $s_0=1$，两界已经一致。[完整返回尺度证明](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297482829)

## 单探测器的生存概率估计 {#ou-single-detector-survival-estimates}

`ARGUED` 对[单探测器重抽模型](ch03-s04-s02-four-leg-orthogonal-routes.md#ou-first-click-refreshed-zero)，给定纵坐标路径 $(g_j)_{j=1}^N$，全程无点击的条件概率为 $\prod_{j=1}^N q_{g_j}$。 在有界的折算时间内，刷新时刻趋于速率为 $\rho$ 的泊松过程。纵坐标固定、时长为 $u$ 的一段给无点击概率贡献因子 $e^{-ud_g}$。取平均得到作用于谱概率空间的算子 $H=\operatorname{diag}(d_g)+\rho(I-|1\rangle\langle1|)$。它的最低本征向量正比于 $(\rho+d_g-\kappa)^{-1}$，与常数初态的内积非零。固定时延时记 $q_g=\cos^2(\tau g/2)$，无点击的单步算子为 $(1-r)\operatorname{diag}(q_g)+r|\sqrt q\rangle\langle\sqrt q|$。冻结的临界线定理 [@thm-ou-ch03-imported-rh] 给出零点 $1/2+ig$，故朗道和中的幂为 $x^{1/2+ig}=\sqrt{x}e^{ig\log x}$。它也提供[朗道相位和上界](lean:D5/S3/Weil/ZetaExplicit/LandauUniformCutoff.actual_cutoff_landau_envelope)的显式 RH 参数。对每个固定非零频率，相位和为 $O(T)$，而高度 $T$ 以下的正纵坐标数为 $\asymp T\log T$。由韦尔判据，任一固定非零时延下，正权重的任意高处都可使 $q_g$ 任意接近一。对 $0\le r<1$，全程没有刷新的事件因而给出每次试验的指数上界 $-\log(1-r)$。高于对角部分谱上端的本征值 $z$ 满足 $r\mathbb E[q_g/(z-(1-r)q_g)]=1$。令 $z=1-k\tau^2$ 且 $k<\rho$，由有界收敛，左端趋于 $\rho A(\rho-k)$。在根的两侧取值便得到两种极限指数。 [迭代极限证明](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7296984808)

对[对数观测时长](ch03-s04-s02-four-leg-orthogonal-routes.md#ou-first-click-log-horizon)，沿用 $t=N\tau^2$ 与 $L=\log(1/\tau)$。 置 $d_g^\tau=(1-q_g)/\tau^2$。固定 $D>0$，例外集合 $B=\{|\tau g|>\pi,\ d_g^\tau\le D\}$ 落在非零整数 $j$ 对应的 $2\pi j/\tau$ 附近，距离一致有界。由黎曼–冯·曼戈尔特计数，各带内按重数计至多有 $O_D(\log(2+|j|/\tau))$ 个零点，每个零点的泊松权重为 $O_a(\tau^2/j^2)$。求和得 $\delta=\mu(B)=O_{a,D}(\tau^2L)$。反过来，固定 $\epsilon>0$，在带 $|g-2\pi/\tau|<\epsilon$ 内，零点计数的主项为 $\epsilon L$ 量级，超过 $O(L/\log L)$ 的余项。此处使用上述由冻结定理提供 RH 条件的文献估计 $S(T)=O(\log T/\log\log T)$。其中每个权重与 $\tau^2$ 同阶，故带内质量至少是 $\tau^2L$ 的一个正常数倍，且 $d_g^\tau\le\epsilon^2/4$。从带内出发并一直保留最初的零点，给出生存率下界，为 $\tau^2L(1-r)^{N-1}(1-\tau^2\epsilon^2/4)^N$ 的正常数倍。令 $\epsilon\downarrow0$，可知指数的上极限至多为 $\rho+2/c$。[Carneiro、Chandee 与 Milinovich，$S(t)$ 的估计定理](https://doi.org/10.1007/s00208-012-0876-z)

另一个生存率下界来自固定有限集 $F$。令其包含一个最低零点高度，将单步算子压缩到 $F$，一旦离开该集合即计作损失。其最大本征值为 $1-\kappa_F\tau^2+o(\tau^2)$，其中 $\rho\mathbb E[\mathbf1_F/(\rho+d_g-\kappa_F)]=1$。对压缩算子 $T_F$，矩阵 $(I-T_F)/\tau^2$ 趋于相应的对角项减秩一项的生成元。其最低本征向量各分量均严格为正，正比于 $(\rho+d_g-\kappa_F)^{-1}$，与初态重叠的模平方因而有正下界。让有限集逐步扩张并穷尽所有高度，由标量方程得 $\kappa_F\downarrow\kappa$。所以指数的上极限也不超过 $\kappa$。

求反向界时，若 $\kappa>\rho$，取 $\rho<k<\kappa$ 和 $D>k-\rho$。由主带内的单调性，在 $G=B^c$ 上 $d_g^\tau$ 的下界为 $\min(D,d_1-o(1))>k-\rho$。在 $z=1-k\tau^2$ 处，压缩到 $G$ 的秩一方程左端由支配收敛趋于 $\rho A(\rho-k)<1$。故该压缩算子的范数至多为 $1-k\tau^2$。在 $B$ 上范数至多为 $1-r+r\delta$，两空间间耦合的范数至多为 $r\sqrt\delta$。每一步分别估计两个空间内的范数，得到 $S_N$ 的上界，为这三个元素组成的对称矩阵的 $(N-1)$ 次幂在向量 $(1,\sqrt\delta)$ 上的二次型。

两对角元之差至少为 $(k-\rho)\tau^2$。较大本征值至多为 $1-r+C\tau^2\delta$，其单位本征向量与该向量重叠的模平方为 $O(\delta)$。当 $\tau$ 充分小时，较小本征值为正且不超过 $1-k\tau^2$。故 $S_N\le C[e^{-k(N-1)\tau^2}+\delta e^{-(\rho-C\delta)(N-1)\tau^2}]$。代入 $\delta$ 的界，令 $k\uparrow\kappa$，便得到所述指数的下极限。若 $\kappa\le\rho$，则对每个 $0<k<\kappa$，整个对角谱的上端均低于 $1-k\tau^2$，且全空间的秩一方程左端趋于 $\rho A(\rho-k)<1$。此时同一范数界在全空间成立。[同时极限证明与区间复算](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297358749)
