# 附录 E 可见谱的共同截止标定

这里沿用[第十一章的固有时读数与截止约定](ch11-induced-gravity-and-dark-energy.md#sec-ch11-uv-cliff-gram)，考察同一组有符号权重和截止位置在多条可见谱上的标定代价。

## E.1 三条谱的共同标定与标尺偏移

三条谱共用一组截止位置与权重。仍在电弱对称原点取零裸项和无隐场。令 $r$ 为共同尺度因子，$D=r\,d/dr$。在下述谱线条件下，对任意整数 $N\ge1$，可从 $(0,1)$ 的任意非空开子区间内选取至多 $6(N+1)+1$ 个有理截止位置，使同一归一化有符号测度在 $r=1$ 对三条谱给出 $K=1$、$W=10^{-122}$，且 $D^jK=D^jW=0$（$1\le j\le N$）。由 $C=W/K^2$，曲率也同时驻定到第 $N$ 阶。

**手工推导。** 对校准行的任一线性关系求一次对数导数，换元 $t=1/x$ 后乘以 $t^2$，原热核积分便化成按质量平方分组的指数多项式。沿 $t\to\infty$ 依次抽出最慢衰减的指数，得到每组的多项式系数恒为零。若在合并同质量项后，每条谱各有两条本谱独有的正质量线，且两线上均有 $g\ne0$、$\alpha/(zg)$ 互异，则每条线都给出本谱的真空多项式等于牛顿多项式乘以一次单项式后的常数倍。两种比例不同，故这两个多项式都为零。全部校准行连同归一化由此线性无关。由有理点的稠密性，可在所选区间内取有理节点使评估矩阵可逆。固定三谱的研究说明报告了上述谱线条件。 [谱线条件与驻定构造](https://github.com/the-omega-institute/trureturing-books/issues/2798#issuecomment-7250406586) · [固定可见谱的质量平方区间算法](https://github.com/the-omega-institute/trureturing-experiments/blob/53b87f9bd8d5b6ab5dfa6f02dfdf10351a556a59/experiments/ch39-omega-research/replay/ch39-cutoff-total-variation-attainment.py#L268)

取测度支撑于 $x\in(0,1]$，固定的抵消预算给驻定阶设定上限。记 $A_i=\sum_k|\alpha_{ik}|$，任何实现第 $N$ 阶的共同测度对每条谱 $i$ 都满足 $\|\mu\|_{\rm TV}\ge 2\pi(N+1)/A_i$。令 $t=1/r$，将 $tK_i(1/t)$ 用 $\eta=(t-1)/(t+1)$ 写到单位圆盘上。在 $\operatorname{Re}t>0$，热核积分与 $x\le1$ 将函数模控制在 $A_i\|\mu\|_{\rm TV}/(2\pi)$ 以内。驻定条件使前 $N+1$ 个泰勒系数为 $1,2,\ldots,2$，非负 Fejér 核的加权和为 $N+1$，给出所需下界。把《OMEGA 数学》的截断系数换成 $\log r=0$ 处的实热核导数除以阶乘，圆盘坐标复合保留齐次消失的阶数。Fejér 平均在此控制解析函数的圆周值，半平面的模界由本节的热积分给出。 [《OMEGA 数学》§8.1 的射流](https://github.com/the-omega-institute/trureturing-books/blob/265384e74068a7b43938443a5052bfb37dc7e03b/books/omega-math/zh/ch08-dfinite-jets-and-cayley-unification.md#sec-ch08-dfinite-jet-ring) · [§10.1 的非负平滑核](https://github.com/the-omega-institute/trureturing-books/blob/265384e74068a7b43938443a5052bfb37dc7e03b/books/omega-math/zh/ch10-peter-weyl-rational-spin-shells.md#sec-ch10-flat-fourier-pathology) · [热核换元与 Fejér 估计](https://github.com/the-omega-institute/trureturing-books/issues/2798#issuecomment-7250406586)

对于一阶驻定，十三点构造的总变差约为 $2.022\times10^9$。把三条谱的读数组成同一个对偶函数，在全截止区间控制其绝对值，可得任何一阶共同测度的总变差都超过 $1.9658\times10^9$。共同标定的代价超过逐谱最优代价中最大者的 $5976$ 倍。 [共同权重及全区间下界](https://github.com/the-omega-institute/trureturing-books/issues/2798#issuecomment-7245635148)

若三条谱的物理质量标尺共同偏移，这组双驻定还能保护牛顿标定吗？固定上述十三点的权重与相对布局，把所有平方质量乘以 $e^\lambda$，再把所有截止 $x$ 乘以 $e^t$，保持外部 $M_P$ 固定。记 $s=t-\lambda$，原谱在共同截止位移 $s$ 处的读数为 $K_i(s),W_i(s)$。新的读数分别为 $e^\lambda K_i(s)$ 与 $e^{2\lambda}W_i(s)$。当 $0<\lambda\le10^{-26}$、$|s|\le10^{-12}$ 且 $t\le0$ 时，任何共同截止重标都不能恢复三条谱的精确牛顿标定。即使允许在该邻域内选最好的 $t$，最大牛顿误差 $\max_i|e^\lambda K_i(s)-1|$ 的最小值仍介于 $0.01803(e^\lambda-1)$ 与 $0.01804(e^\lambda-1)$ 之间。若 $-10^{-26}\le\lambda<0$，最小值恰为 $1-e^\lambda$，在 $t=\lambda$ 处达到。

**手工推导与区间计算。** 双驻定给出 $K_i(s)=1-A_i(s)s^2/2$。由三谱的二阶导数及整段三阶导数界，$A_i(s)$ 依次落在 $(1.48752613,1.48752616)$、$(1.54050822,1.54050824)$、$(1.48593329,1.48593332)$。对后两谱，消去共同的 $s^2$ 项即得最大误差至少为 $(A_2-A_3)(e^\lambda-1)/(A_2+A_3)$。选 $s=-\sqrt{4(1-e^{-\lambda})/3.02644}$ 给出上界，且始终满足截止上限。整段内各 $W_i''<-4.8\times10^{-8}$。因此对 $10^{-114}\le\lambda\le10^{-26}$，若重标后最大牛顿误差不超过 $0.019(e^\lambda-1)$，便必有 $s^2>0.63\lambda$，三条真空读数全部转负。此处保持固定的一圈谱形和有符号权重，检验的是共同质量标尺的局部漂移及单一共同截止的补偿能力。 《OMEGA 数学》§7.1.1 的二阶射流给出复合展开的系数。从同一十三节点系统解出的权重出发，对每条实谱在中心计算二阶导数，在 $|s|\le10^{-12}$ 上包住三阶导数，将这些界代入积分余项，便得到上面的 $A_i$ 区间和 $W_i^{\prime\prime}$ 上界。 [十三节点权重、三谱导数及区间复算](https://github.com/the-omega-institute/trureturing-books/issues/2798#issuecomment-7250712017)

## E.2 第四条谱的留出检验与共同标定

第 $11431$ 枚零点由规范与味窗口选出，未参与这组三谱的引力标定。保持十三个截止和权重，在该枚的可见谱上得到 $K\approx1.15794$、$W\approx-1.96462\times10^{-7}$、$DK\approx-1.44554$、$DW\approx1.32206\times10^{-6}$，四项均失配。原三谱的矩方程已唯一确定这十三个位置的权重。在原位置之外增加四个正截止，并把第四条谱也纳入标定，十七项约束可以同时精确满足，这组新权重的总变差约为 $1.0654\times10^{12}$。[味候选的独立预测与四谱重新标定](https://github.com/the-omega-institute/trureturing-books/issues/2809#issuecomment-7245668463)

若允许十七个截止位置一起移动，同样的四谱约束可以用总变差约 $2.93222\times10^{10}$ 的权重满足。记 $T_3$、$T_4$ 为在三条、四条谱上共同标定时，对所有正截止归一化有符号测度取的总变差下确界。全截止区间上的对偶界与这组可行权重给出 $2.8175\times10^{10}<T_4<2.9323\times10^{10}$。结合三谱的上下界，得到 $13.9<T_4/T_3<15$。因此，即使重新选择所有位置，加入味候选的四项引力读数仍使最低抵消代价增加到原来的近十四倍。[十七个正截止与连续对偶界](https://github.com/the-omega-institute/trureturing-books/issues/2819#issuecomment-7245709384)

第四条谱上的哪项约束最费代价？保持前三条谱的标定，每次只增加第四条谱的一项读数，四种情形都有总变差低于 $2.446\times10^9$ 的解。同时要求 $W$ 和 $DK$ 时，总变差仍可低于 $2.4566\times10^9$。同时要求 $W$ 和 $K$ 时，全区间下界却超过 $1.22837\times10^{10}$。这两个组合共用同一项真空读数；将牛顿读数的尺度导数换成牛顿读数本身，最小总变差便增加到五倍以上。各次比较都允许重新选择截止与权重。[逐项和成对标定的区间复算](https://github.com/the-omega-institute/trureturing-books/issues/2819#issuecomment-7245781183)

若截止权重的总变差至多为 $10^{10}$，保持前三条谱的全部标定，在第 $11431$ 枚上仍精确要求 $K=1$、$DK=DW=0$，真空读数 $W$ 能到哪里？所有可行测度都给出 $W<c=10^{-122}$，最小可能偏差的下确界满足 $4.2225\times10^{-8}<\inf(c-W)<4.3828\times10^{-8}$。十七点测度达到给定预算并给出上界。下界来自一个在全截止区间上有界的对偶函数，其积分随 $W-c$ 线性增加。因而在此预算下，第四条谱的真空读数甚至无法保持为正。[有方向的真空误差与十七点构造](https://github.com/the-omega-institute/trureturing-books/issues/2834#issuecomment-7245839013)

若允许四条谱共用一个裸真空常数 $h$，要求改为 $W_i+h=c$。这个常数与共同截止标度无关，各谱的 $K_i=1$ 和 $DK_i=DW_i=0$ 照旧。此时只需令四个诱导真空读数相等，再选 $h$。用三个压力差消去 $h$ 后，在所有正截止测度与所有实数 $h$ 上，精确标定所需的总变差下确界落在 $1.7916\times10^{10}$ 与 $1.8164\times10^{10}$ 之间。因此一个可自由选择的共同常数仍无法把四谱精确标定纳入 $10^{10}$ 的抵消预算。[共同裸真空项的区间复算](https://github.com/the-omega-institute/trureturing-books/issues/2834#issuecomment-7245863860)
