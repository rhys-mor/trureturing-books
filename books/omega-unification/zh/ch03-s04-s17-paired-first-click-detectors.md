# 双探测器的增益比与首次点击

假设 RH。对 Hopf 相位为 $J$ 的路程取延迟 $\tau=2\lambda|\sin(J/2)|$。两台探测器的正增益 $u,v$ 满足 $u^2+v^2=1$。每对试验共享同一带符号零点高度 $g$，在给定该高度的条件下，两台探测器的点击相互独立。均未点击的概率是 $q_g=\cos^2(u\tau g/2)\cos^2(v\tau g/2)$。初始高度取自中心泊松制备 $\mu_a(g)\propto(a^2+g^2)^{-1}$，按零点重数计数。每对试验后以概率 $r=\rho\tau^2$ 独立重抽高度，其余时候保留原高度，其中 $a,\rho>0$ 固定。记 $S_N$ 为前 $N$ 对试验均无点击的概率。固定任一高度，至少一次点击的概率经缩放后为 $d_g^\tau=(1-q_g)/\tau^2$，它趋于 $d_g=g^2/4$。故各增益比有相同的连续极限速率 $\kappa$，它由 $\rho\mathbb E[(\rho-\kappa+d_g)^{-1}]=1$ 和 $\rho-\kappa>-\min d_g$ 确定。[单探测器规律与对数观测时长](ch03-s04-s02-four-leg-orthogonal-routes.md#ou-first-click-log-horizon)

## 哪些衰减速率可以出现？ {#ou-paired-gain-rates}

取 $\tau\downarrow0$，同时令 $N\tau^2/\log(1/\tau)\to c\in(0,\infty)$。置 $\alpha=v/u$，并记 $F(b)=\min(\kappa,\rho+b/c)$。对正有理 $\alpha$，速率 $-\log S_N/(N\tau^2)$ 趋于 $F(2)$。若 $\alpha$ 无理，令 $\nu$ 为其无理性指数，即使 $|\alpha-p/q|<q^{-w}$ 有无穷多既约有理解的 $w$ 的上确界。全部子列极限填满闭区间

$$
\left[F\!\left(2+\frac{2}{\nu-1}\right),F(4)\right],
\qquad \frac1{\infty-1}=0 .
$$

取 $a=1/2,\rho=1,c=1/10$，单探测器标定给出 $\kappa>50$。此时等增益给出 $21$，增益比 $\sqrt2$ 给出 $41$，而刘维尔增益比可在不同子列上达到 $[21,41]$ 中的每个速率。对 $\sqrt2$，由 $|p^2-2q^2|\ge1$ 与狄利克雷逼近得 $\nu=2$。固定延迟 $\tau=1/16$ 且增益比为一时，首个共同返回带中心上方的第一个零点是第 50 个，满足 $0.2206289<d_g^\tau<0.2206290$。对增益比 $\sqrt2$ 和带编号 $k=70$，所选中心上方的第一个零点是第 12,748 个，满足 $0.0524147<d_g^\tau<0.0524148$。[速率标定](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7296984808) · [编号零点包围与双探测速率](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297482829)

## 同时返回的计数

置 $L=\log(1/\tau)$，令 $Q(x)=\min\{k\ge1:\|k\alpha\|\le x\}$，这里的范数是到最近整数的距离。固定 $D>0$。若 $|u\tau g|>\pi$ 且 $d_g^\tau\le D$，两个正弦的平方均不超过 $1-q_g$。因此该高度与某个 $2\pi k/(u\tau)$ 的距离一致有界，其中 $k\ne0$ 且 $\|k\alpha\|\le C_D\tau$。第一个正编号至少为 $M=Q(2C_D\tau)$，不同正编号也至少相距 $M$。黎曼–冯·曼戈尔特公式给出每带至多有 $O_D(\log(2+|k|/\tau))$ 个零点，每个的质量为 $O(\tau^2/k^2)$。狄利克雷逼近给出 $M=O_D(1/\tau)$。利用编号间距求和，这些例外高度的总质量满足 $\delta_D\ll_D\tau^2L/M^2$。

为求下界，固定 $\epsilon>0$，取 $k=Q(b\tau)$，其中常数 $b>0$ 充分小。在 $2\pi k/(u\tau)$ 附近选一个充分窄而宽度固定为正的区间，可使两个正弦的绝对值均不超过 $\tau\sqrt{\epsilon/2}$，故 $d_g^\tau\le\epsilon$。RH 下高度 $T$ 处的零点计数余项为 $O(\log T/\log\log T)$。该区间的零点数按重数计至少为 $\log(k/\tau)$ 的一个正常数倍，故其制备质量至少为 $\tau^2 L/k^2$ 的一个正常数倍。[RH 下的零点计数余项界](https://doi.org/10.1007/s00208-012-0876-z)

## 由返回带得到生存指数

假定每个固定 $h>0$ 都有 $\log Q(h\tau)/L\to s$。从下界所用的带中抽取初态，并在整个过程中保留同一高度，其极限指数代价至多为 $(2+2s)/c+\rho+\epsilon$。令 $\epsilon\downarrow0$。和单探测器情形一样，先将所有抽样限制在有限高度集，再穷尽零点谱，可得另一个上界 $\kappa$。反向不等式使用 $L^2(\mu_a)$ 上的单步算子 $T=(1-r)\operatorname{diag}(q_g)+r|\sqrt q\rangle\langle\sqrt q|$。若 $\kappa>\rho$，取 $\rho<h_0<\kappa$ 和 $D>h_0-\rho$。在主带内，缩放后的点击概率有界，由第一台探测器的正弦界可知 $|g|$ 有界。因此在例外集之外 $d_g^\tau\ge\min(D,\min d_g-o(1))$。对秩一方程用支配收敛，压缩算子的范数至多为 $1-h_0\tau^2$。例外块的范数至多为 $1-r+r\delta_D$，非对角块至多为 $r\sqrt{\delta_D}$。按单探测器的两子空间估计，对 $t=(N-1)\tau^2$ 有

$$
S_N\ll e^{-h_0t}+\delta_D e^{-(\rho-O(\delta_D))t}.
$$

让 $h_0\uparrow\kappa$ 即得所需的指数下界。若 $\kappa\le\rho$，用全空间秩一方程检验低于 $\kappa$ 的任一正速率即可。所得速率为 $F(2+2s)$。若返回尺度随序列改变，两条质量不等式仍可分别用于限制所有子列极限。

## 连分数与速率闭区间

对有理增益比，$Q$ 最终等于其既约分母。对无理增益比，记连分数收敛分母为 $q_n$，置 $s_0=1/(\nu-1)$。最佳逼近给出 $(q_n+q_{n+1})^{-1}<\|q_n\alpha\|<q_{n+1}^{-1}$ 和 $\min_{1\le j<q_n}\|j\alpha\|=\|q_{n-1}\alpha\|$。在相邻收敛分母间使用这些界，并用收敛分数逼近无理性指数，即得 $s_0=\liminf\log q_n/\log q_{n+1}$。对每个固定 $h>0$，指数的定义与狄利克雷逼近给出 $s_0-o(1)\le\log Q(h\tau)/L\le1+o(1)$，故各子列极限都落在所述区间内。

取 $\tau=e^{-\sqrt{\log q_n}}/q_n$。其任一固定倍数最终都小于 $\|q_{n-1}\alpha\|$，结合全尺度上界即可达到端点 $s=1$。对 $s_0<s<1$，取一条满足 $\log q_n/\log q_{n+1}<s-\eta$ 的子列，其中 $\eta>0$。取 $\tau=q_n^{-1/s}$，则任一固定倍数最终都位于 $\|q_n\alpha\|$ 与 $\|q_{n-1}\alpha\|$ 之间，从而 $Q(h\tau)=q_n$，指数趋于 $F(2+2s)$。用对角子列可达下端点。若 $s_0=1$，两界已经一致。[完整返回尺度证明](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297482829)
