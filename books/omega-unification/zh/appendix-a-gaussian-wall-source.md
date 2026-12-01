# 十九站高斯壳的壁点源

以下计算使用[转移谱的能级回路判据](appendix-a-transfer-spectrum.md#sec-ou-appa-transfer-spectrum)。

**源的可见性（手工推导与区间证书）。** 取第 $2\,306\,888\,100\,085$ 个正零点、空间谱参数零处的十九站标量高斯矩阵 $H$。在周期时间上给每片放同一个壳，加入最近邻时间项 $\|\phi_{n+1}-\phi_n\|^2/a^2$，取 $a=1/4$。时间傅里叶变换使动能贡献 $x_k=2[1-\cos(2\pi k/N)]/a^2$。零起算壁点 $6$ 的单位源 $u=e_6$ 的响应为 $u^*(H+x_k I)^{-1}u$。区间计算给出十九个互异的正本征值 $t_j$，其单位本征向量 $w_j$ 的壁点权 $b_j=|w_j^*u|^2$ 均大于 $1.5\times10^{-21}$。因此 $u,Hu,\ldots,H^{18}u$ 张成全空间。对应无量纲跃迁间隔 $2\operatorname{arsinh}(\sqrt{t_j}/8)$ 的所有 $2^{19}$ 个子集和互异，最小间距大于 $1.4144\times10^{-9}$。依上文的能级回路判据，完整有理自响应 $u^*(H+xI)^{-1}u$ 的十九条谱线要求至少二十个不同转移能级，星形构造达到此数。[固定空间矩阵](https://github.com/the-omega-institute/trureturing-experiments/blob/1ad2ee4727738daf4e1cafec1d2e97beecc0554b/experiments/ch39-omega-research/replay/ch39-arc-relative-determinant.py) · [壳谱和能隙复算](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7255940315)

设保持裸壳二次作用的 $SU(3)$ 内部对称在每个时间片上施加同一个复线性表示 $U(g)$。周期格至少有两片，零动量档和任一 $x_k>0$ 的动量档均满足 $U(g)^*(H+x_kI)U(g)=H+x_kI$。两式相减得 $U(g)^*U(g)=I$，代回得 $HU(g)=U(g)H$。由 $H$ 的单谱性，每条本征线上的作用都是一维字符。字符的微分在交换子上为零，而 $\mathfrak{su}(3)$ 由交换子张成，所以由 $SU(3)$ 的连通性知每个字符恒为 $1$。各自由玻色粒子数扇区继承平凡作用，颜色生成元 $Q$ 均为零，因此对扇区上的任意质量算子 $M$，颜色热迹 $K_c(\tau)=\operatorname{Tr}(Q^2e^{-\tau M^2})$ 都为零。

对七背景共用阈值表中的新增标量，取基本表示中的生成元 $T=\operatorname{diag}(1,-1,0)/2$。伴随表示的非对角矩阵单位 $E_{ab}$ 带荷 $T_{aa}-T_{bb}$，给出 $\pm1$ 各一次、$\pm1/2$ 各两次，两个对角方向的荷为零。因此每个实伴随的荷平方迹为 $2+4/4=3$，色单态的贡献为零。六组实伴随的重数依次为 $n_i=(1,1,2,16,4,6)$，组质量记作 $M_i$，以 $Z$ 玻色子质量 $M_Z$ 定标，则新增标量的一粒子颜色热迹为

$$
K_c(\tau)=3\sum_{i=1}^{6}n_i e^{-\tau M_i^2},\qquad \tau=(M_Ze^{29.2779})^{-2}.
$$

对 $0.117\le\alpha_s(M_Z)\le0.119$ 的一百个校准区间，区间复算给出 $29.35029<K_c<29.35945$。[共用阈值表的区间复算](https://github.com/the-omega-institute/trureturing-books/blob/9f21c222f02b898d64bbc130ee5673439e71930c/books/omega-unification/zh/appendix-a-gaussian-wall-source.md)

即使质量吻合，要从壳模型实现这张表，仍须给出具有指定颜色表示的自由度，并解释这些阈值质量如何产生。

给第二源 $v\perp u$ 允许任意复仿射接触，交叉响应是 $v^*(H+xI)^{-1}u+c_0+c_1x$。若这个有理函数对所有实数 $x>0$ 取零值，无穷远行为迫使接触为零，每一条谱线的留数又迫使 $v^*w_j=0$，于是 $v=0$。十六层周期格只有九个互异的 $x_k$，含零档。取非零 $v$ 同时正交于 $u$ 和这九个 $(H+x_k I)^{-1}u$，即使接触为零，格上的全部读数仍为零。对有限读数，裸正交留下十八个复源坐标（取复共轭），加上两个复接触坐标共二十维。少于二十个互异的正 $x$ 值存在盲源。两档以上时纯接触空间上的测量已单射，一档时可直接用接触抵消任意源读数。反过来，若响应在二十档同时取零，将它通分到 $Q(x)=\prod_j(x+t_j)$。分子次数至多二十，故形如 $b\prod_k(x-x_k)$。记 $e_1,e_2$ 为第一、第二初等对称多项式。其商的 $1/x$ 系数为

$$
b\big[e_2(x)+e_1(x)e_1(t)+e_1(t)^2-e_2(t)\big].
$$

括号严格正，而裸正交要求该系数为零，从而全部响应参数唯一。

若第二源只在其余六个壁点上，八档是维数下界。令 $F_{kj}=[(H+x_kI)^{-1}]_{j6}$，$Y$ 的两列为常数与动量，$P_Y$ 为到其列空间的正交投影。消去接触后，单位源的最小欧氏残差为 $\sigma_{\min}((I-P_Y)F)$。在十六层周期格的全部八档上，此值约为 $8.20672\times10^{-20}>0$，故达到下界。三十二层周期格有十六个严格正的动量档。从中选八档，穷举 $12\,870$ 种选法并比较有向奇异值界，唯一最优选取 $k=(1,2,3,4,5,8,11,16)$。其最小奇异值约为 $3.91293\times10^{-16}$。两种读数都以未加权欧氏范数衡量残差。[动量设计与区间核验](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7256045186)

**循环性何时失效（手工推导与区间证书）。** 一个厄米增量使 $u$ 失去循环性，当且仅当扰后的矩阵出现本征向量 $w\perp u$。到这种矩阵的最近算子距离为

$$
r_*=\min_{\|w\|=1,\,w\perp u,\,\lambda\in\mathbb R}\|(H-\lambda I)w\|.
$$

扰后本征方程给出下界。取最优 $\lambda=w^*Hw$，令 $g=(H-\lambda I)w$，则 $-gw^*-wg^*$ 的范数为 $\|g\|$，并将 $w$ 变成暗态。要验半径 $r$，只需检验 $(H-\lambda I)^2-r^2 I$ 在 $u^\perp$ 上的正性。在 $\lambda=t_j+d$、$|d|\le r$ 的互不重叠窗口中，消去正交约束给出的第 $j$ 个坐标。其余正对角二次型只减去一个秩一项，因此由加权柯西不等式及其取等向量，严格正性等价于

$$
(r^2-d^2)\sum_{i\ne j}\frac{b_i}{(t_i-t_j-d)^2-r^2}<b_j.
$$

这一步使用与《OMEGA 数学》§12.3 的标量舒尔配方相同的平方消元，在此对复谱坐标应用。逐窗估计和活动窗上的严格凹性给出 $2.97188975940\times10^{-5}<r_*<2.97188975941\times10^{-5}$，达到该界的扰动仍保持正定。若以固定 $u$ 的非平凡幺正三重作用 $U^3=I$ 衡量近似对称性，则最小 $\|[H,U]\|_2=\sqrt{3}\,r_*$。取任一非平凡荷的投影 $P$，删去它与其余空间的耦合即产生暗态，且 $\|[H,U]P\|_2=\sqrt{3}\,\|(I-P)HP\|_2$。用达到 $r_*$ 的暗线作唯一的非平凡荷子空间即可取等。[《OMEGA 数学》的舒尔配方](https://github.com/the-omega-institute/trureturing-books/blob/caec051cd203c35c509501348c144ebdd8411b47/books/omega-math/zh/ch12-algebraic-extensions-and-schur-positivity.md#sec-ch12-lagrange-schur-positivity) · [全厄米扰动的区间证书](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7256104414)

单站实势的判据可覆盖整个实轴。若 $H+\eta e_je_j^*$ 在实本征值 $z$ 有暗态 $w$，且 $\eta\ne0$，则 $w_j\ne0$，否则原壳已有暗态。将 $(zI-H)w=\eta e_jw_j$ 乘以伴随矩阵，再与 $u$ 配对，得到 $e_j^*\operatorname{adj}(zI-H)u=0$。这个必要条件也适用于 $z$ 是原谱的情形。源点 $j=6$ 本身由正交性排除。对余下十七个普通站，将余子式首项转到实轴，实部与虚部的 Sylvester 结式均严格离零，故无实根。

极点站 $p=e_{14}$ 是坐标循环置换的不动点。原壳在这项轮换下分成维数 $7,6,6$ 的三块，极点势只作用于平凡块 $H_0$。在该块中，同样的结式排除了块内暗态。两个非平凡块的十二个原极点 $t$ 保持固定，每个跨块交叉都由 $\eta=\langle p,(tI-H_0)^{-1}p\rangle^{-1}$ 给出。十二个候选互异，其中六个负值落在正定区间 $\eta>-\langle p,H_0^{-1}p\rangle^{-1}$ 内，最近的一个是 $\eta\approx-319998.7699512506$。在交叉处，二维本征空间中有一条线与壁点源正交。这个比较固定全部边与两只钟。[旋转分块、实结式和正定区间复算](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7256191691)

[返回复算索引](appendix-a-core-replay-certificates.md#sec-ou-appa-gaussian-wall-source)

## 十九站四次作用的静态源标定 {#sec-ou-appa-quartic-static-exchange}

在第 $11431$ 个正零点处取电荷为五的十九站磁拉普拉斯 $H$。用复标量场 $\phi_n\in\mathbb C^{19}$，取固定时间步长 $h=1/4$ 和周期 $\phi_N=\phi_0$。给每站加入相同强度的四次势，作用为
$$
S=h\sum_{n=0}^{N-1}\left[\left\|\frac{\phi_{n+1}-\phi_n}{h}\right\|^2
+\phi_n^*H\phi_n+\lambda\sum_j|\phi_{nj}|^4\right],\qquad \lambda\ge0.
$$
令 $\Phi_N=\sqrt{h/N}\sum_n\phi_n$，极点源为 $p=e_{14}$，均匀参考源为 $u=e_0+e_3+e_4$。记 $C_{N,\lambda}=\mathbb E[(p^*\Phi_N)\overline{u^*\Phi_N}]$。共同相位对称使两源均值为零，因此这是连通交换。

指定路径源为 $J(w)=we_0+(1-w)(qe_3+\bar q e_4)/2$，其中 $w$ 为实数，$q=((-83+13i\sqrt3)/86)^5$。将它在三重轮换下取平均，得到 $(1-\operatorname{Re}q)(w-w_0)u/3$，其中 $w_0=-\operatorname{Re}q/(1-\operatorname{Re}q)=71672243/365689129$。极点源和作用均保持轮换，所以扣除直接接触后的静态交换是该实系数乘 $C_{N,\lambda}$。[固定空间核与路径源](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7256686057)

手工推导和区间计算给出对所有整数 $N\ge64$ 成立的严格界
$$
\operatorname{Re}C_{N,\lambda}>
\begin{cases}
0.0026030,&0\le\lambda\le10,\\
0.02822\,h/\lambda,&10\le\lambda\le20,\\
0.01896\,h/\lambda,&\lambda\ge20.
\end{cases}
$$
在弱耦合段，令 $v_j^0$ 为 $64$ 层自由场的单层方差。凸四次势与 Brascamp–Lieb 界把有相互作用的协方差压在自由协方差之下。反向估计来自分部积分。全场实坐标 $X$ 和作用梯度的协方差是单位阵，梯度自身的协方差是平均 Hessian。对联合 Gram 作 Schur 补，再投影时间零模，得到
$$
L=\big(H+40\operatorname{diag}(v^0)\big)^{-1}
\preceq\mathbb E[\Phi_N\Phi_N^*]\preceq H^{-1}=G .
$$
对 $0\preceq E\preceq G-L$，写 $E=(G-L)^{1/2}T(G-L)^{1/2}$，其中 $0\preceq T\preceq I$。最小的 $\operatorname{Re}(p^*Eu)$ 由相应厄米外积的负特征空间取得。这样便能从矩阵序中提取交叉实部的下界。[《OMEGA 数学》的 Gram 与舒尔正性](https://github.com/the-omega-institute/trureturing-books/blob/caec051cd203c35c509501348c144ebdd8411b47/books/omega-math/zh/ch12-algebraic-extensions-and-schur-positivity.md#sec-ch12-lagrange-schur-positivity) · [弱耦合复算](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257162463)

对中、强耦合，复场分部积分把交换展开为带磁相位的路径和。同一时空站被访问多次时，按访问次数迭代单站尾积分。保留一组实部为正的路径，另给所有负贡献统一上界。用于控制单站方差的时间平均可按空间谱分解成标量项。若 $a>b>0$，令 $\rho=b/(a+\sqrt{a^2-b^2})$，则
$$
\frac1N\sum_{k=0}^{N-1}\frac{1}{a-b\cos(2\pi k/N)}
=\frac{1+\rho^N}{(1-\rho^N)\sqrt{a^2-b^2}}.
$$
右端随 $N$ 递减，故 $64$ 层的自由方差上界和绝对路径对角上界都可沿用。保留的有限时间路径在所有 $N\ge64$ 上有相同的访问计数。负贡献的界使用时间零模，因此也与 $N$ 无关。[中耦合路径计数](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257162463) · [强耦合界](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257111806) · [任意长周期的复算](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257214427)

固定 $\lambda$ 时，一步时间转移是高斯热核两侧乘以半层势的权重。它是严格保正的非负迹类算子，最大本征值单重且隔离。将热迹中的归一转移幂分成基态投影与其余部分。含一个基态投影的项按几何级数收敛，两端均激发的总贡献随 $N$ 消失，故静态交换有零温极限。上式各数值界都有严格余量，并传到该极限。在固定 $h=1/4$ 下，三条极点直连边给出 $\lambda C_{N,\lambda}\to3h/\pi$，对所有 $N\ge64$ 一致，因而也适用于零温。在连续时间的零温极限中，强耦合缩放另给出 $\lambda^{-4/3}$ 首项，整个耦合轴的连续时间正性仍开放。将这里单独指定的插入和直接接触从物理配分函数导出也是第三问的一项条件。[零温极限与一致首项](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257214427) · [连续时间缩放](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257275933)
