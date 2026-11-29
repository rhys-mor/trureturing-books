# Local Coefficient Bounds at Inert Primes

The [small-prime splitting criterion in Chapter 3](ch03-riemann-zeros-fejer-and-landau.md#thm-ou-ch03-small-prime-splitting) explains how 11 can remain inert at auxiliary modulus 1680. The local coefficient step in the compact formal-parameter construction isolates the role of the prime in the weaker power-series assumptions.

::: {.theorem #thm-ou-ch03-inert-theta-coefficients title="Coefficient bounds for the inert exponent" lean="D5/S3/Zeros/GRH/New/Curve/FormalParameterInertCoefficient.norm_coeff_le_of_deriv_inert_coefficient"}
Let $p\ge5$ be prime, $Q=p^2-1$ and $P=\varpi^Q$ for $\varpi\in\mathbb C_p$ with $\|P\|^2=p^{-2}$. Let $m,n,Z,\mu$ be formal power series over $\mathbb C_p$. Suppose all coefficients of $n'$ and $Z'$ have norm at most $1$, $m'=nZ'$, and the coefficient of $Z$ in degree $j+1$ vanishes for each $j\in\mathbb N$ with $Q\nmid j$. Write $\widetilde m$ for the part of $m$ in degrees congruent to $p+1$ modulo $Q$ and set $\mu(X)=(\varpi^{p+1}/p)^{-1}\widetilde m(\varpi X)$. With $\mu_k=[X^k]\mu$, the coefficients $\mu_{p+1}$ and $\mu_{p+p^2}$ have norm at most $1$. Every coefficient of the following series also has norm at most $1$.

$$
P^{-1}\bigl(\mu-\mu_{p+1}X^{p+1}-\mu_{p+p^2}X^{p+p^2}\bigr)
$$
:::

::: proof
In degree $k=p+1+QI$, the rescaling contributes $pP^I$. The surviving convolution terms use degree $QJ$ from $Z'$ and degree $i=p+Q(I-J)$ from $n$, where $0\le J\le I$. The two derivative denominators are $k$ and $i$. Their valuations sum to at most $I+1$ for $I=0,1$ and at most $I$ for $I\ge2$. For $I\ge6$ both indices are below $p^{\lfloor I/2\rfloor+1}$. The bound follows by induction in steps of two and by divisibility checks at the smaller indices. The ultrametric inequality transfers the termwise bound to the coefficient and leaves one factor of $P$ in the terms with $I\ge2$. The full proof is checked by the Lean kernel.
:::

At $p=3$, the same hypotheses yield a counterexample (hand derivation). Choose $\varpi^8=3$ and set $Z=X^9/9$, $n=X^{27}/27$ and $m=X^{36}/(27\cdot36)$. Then $Z'=X^8$, $n'=X^{26}$ and $m'=nZ'$. The residue test retains degree $36$ and rescaling gives $\mu=X^{36}/4$. The two leading terms vanish, and the divided remainder has degree-$36$ coefficient $1/12$ of norm $3$. Its input coefficient $[X^9]Z=1/9$ is outside the compact theorem's stronger normalization $[X^9]Z=-1/3$.

For $d=839$, the theorem covers the local coefficient bounds at the inert prime $11$. Using $N_0=1680$ while allowing this prime to remain inert still requires the compact formal-parameter construction, the unit property of the first retained coefficient, and the lower bounds used in the depth pairs and marked-prime operator.
