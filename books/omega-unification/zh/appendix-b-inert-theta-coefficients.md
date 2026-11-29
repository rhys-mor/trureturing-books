# 惯性素数处的局部系数界

[第三章的小素数分裂判据](ch03-riemann-zeros-fejer-and-landau.md#thm-ou-ch03-small-prime-splitting)说明，将辅助模数改为 1680 时，素数 11 可以惯性。此处考察紧凑形式参数构造中的局部系数步骤，并说明较弱的级数假设对素数范围的限制。

::: {.theorem #thm-ou-ch03-inert-theta-coefficients title="惯性指数下的系数界" lean="D5/S3/Zeros/GRH/New/Curve/FormalParameterInertCoefficient.norm_coeff_le_of_deriv_inert_coefficient"}
设 $p\ge5$ 为素数，$Q=p^2-1$，取 $\varpi\in\mathbb C_p$ 并记 $P=\varpi^Q$，满足 $\|P\|^2=p^{-2}$。设 $m,n,Z,\mu$ 是 $\mathbb C_p$ 上的形式幂级数，并设 $n'$ 和 $Z'$ 的每个系数范数都不超过 $1$、$m'=nZ'$，且对每个满足 $Q\nmid j$ 的自然数 $j$，$Z$ 的 $j+1$ 次系数为零。令 $\widetilde m$ 为 $m$ 中次数模 $Q$ 余 $p+1$ 的部分，设 $\mu(X)=(\varpi^{p+1}/p)^{-1}\widetilde m(\varpi X)$。记 $\mu_k=[X^k]\mu$，则 $\mu_{p+1}$ 和 $\mu_{p+p^2}$ 的范数都不超过 $1$。下列级数的每个系数范数也不超过 $1$。

$$
P^{-1}\bigl(\mu-\mu_{p+1}X^{p+1}-\mu_{p+p^2}X^{p+p^2}\bigr)
$$
:::

::: proof
在次数 $k=p+1+QI$，缩放带来因子 $pP^I$。卷积中可能非零的项由 $Z'$ 的 $QJ$ 次系数与 $n$ 的 $i=p+Q(I-J)$ 次系数组成，其中 $0\le J\le I$。从导数恢复系数时要除以 $k$ 和 $i$。在 $I=0,1$ 时，两者赋值之和至多为 $I+1$，在 $I\ge2$ 时至多为 $I$。当 $I\ge6$，两个指标都小于 $p^{\lfloor I/2\rfloor+1}$。这个界由步长为二的归纳和小指标的整除核对给出。超度量不等式把逐项界传给整条系数，并在 $I\ge2$ 的项中保留一个因子 $P$。完整证明由 Lean 内核检查。
:::

在 $p=3$ 处，同样的假设允许反例（手工推导）。取 $\varpi^8=3$，令 $Z=X^9/9$、$n=X^{27}/27$、$m=X^{36}/(27\cdot36)$。此时 $Z'=X^8$、$n'=X^{26}$ 且 $m'=nZ'$。同余筛选保留次数 $36$，缩放后 $\mu=X^{36}/4$。前两个系数为零，除以 $P$ 的余项在第 $36$ 次的系数为 $1/12$，范数为 $3$。这里 $[X^9]Z=1/9$，而紧凑版的较强归一化要求 $[X^9]Z=-1/3$。

## 紧凑形式参数与统一的翻译分解 {#sec-ou-appb-inert-normal-form}

系数上界用于给余项除去一层尺度。要构造指数正规形，还要对同一首项给出下界，并把所得级数用于全部平移。

::: {.theorem #thm-ou-appb-inert-normal-form title="惯性素数处的紧凑 theta 正规形" lean="D5/S3/Zeros/GRH/New/Curve/FormalParameterInertNormalForm.exists_formal_parameter_inert"}
设 $d\equiv7\pmod8$ 为素数，$C$ 为 $\mathbb Q(\sqrt{-d})$ 的 CM 格。固定素数 $p\ge5$ 的一个 $p$ 进处，设 $\chi_K(d,p)=-1$，并记 $q=p^2$。记 $\mathcal O$ 为 $\mathbb C_p$ 的赋值环。存在 $\varpi\in\mathbb C_p$、$\pi\in\mathcal O$ 与 $S,E\in\mathcal O[[X]]$，使 $\|\varpi\|=p^{-1/(q-1)}$、$\|\pi\|=p^{-1}$、$S(0)=0$、$S-S^q=X+\pi E$。同一 $S$ 由 $C$ 的 $\phi$ 级数环中的某个 $T$ 实现，即 $T(\varpi X)=\varpi S(X)$。

存在 $u_0,u_1,u_2\in\mathcal O$ 与 $R\in\mathcal O[[X]]$，满足 $u_0=0$、$\|u_1\|=1$。令 $\psi=u_0X^2+u_1S^{p+1}+u_2S^{p+q}+\pi R$，则 $\psi(0)=0$。对每个与 $p$ 互素的自然数 $n$，存在 $N,\kappa\in\mathbb C_p$，满足 $\|N\|=1$ 和 $\|\kappa\|=p^{1-1/(p-1)}$。对每个满足 $ny\in C.\Lambda$ 的复数 $y$，存在 $V\in\mathcal O[[X]]$，使一次扭曲 theta 平移的 $p$ 进泰勒级数在 $\varpi X$ 处，等于形式级数 $\exp(\kappa\psi)V$ 在 $NX$ 处的值。
:::

::: proof
对 $\phi$ 的 $p$ 进泰勒级数，取次数模 $q-1$ 余 $1$ 的部分并作代入逆，得到正规化的形式参数。上述局部估计控制两项系数与除后余项。把对数级数的二阶导数与平移的 Weierstrass 函数对应后，后者的 $p-1$ 次系数除以单位 $p+1$，给出归一化指数级数的 $p+1$ 次系数。局部估计与该系数的范数下界合成 $\|u_1\|=1$。平移的乘积恒等式把同一 $\psi$ 用于每个许可的 $y$。完整证明由 Lean 内核检查。
:::

对 $d=839$，上述两条定理给出惯性素数 $11$ 处的系数界与紧凑正规形，包括首个保留系数的单位性。若采用 $N_0=1680$ 并允许 $11$ 惯性，深度对和标记素数算子仍需各自的下界。
