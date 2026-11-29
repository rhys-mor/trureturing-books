# Hecke Special Values, Norm Descent, and the GRH Frontier

This section expands the Hecke special values used by [the theta lifts in Chapter 3](ch03-riemann-zeros-fejer-and-landau.md#sec-ou-3-1-1-rallis-bridge), separating finite-order characters that descend through the norm to Dirichlet GRH from characters requiring new zero control.

**The boundary between Hecke special values and Hecke GRH.** [@thm-ou-ch03-rallis-bridge] supplies the lift inner-product mechanism; [`LValueData.inner_trivialLift_self_eq_L`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L191) in the same compact-edition module applies it to a lift from $U(1)$. The following is the concrete interface in that external source (`EXT-LEAN`), without an additional theorem-box badge. The target has rank $2k$, with $k>1$; the [data definition](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L91) requires $\mu$ to have weight $-(a_\tau+k)$ at each infinite place $\tau$, where $a_\tau=\operatorname{jetDeg}(\tau)\ge0$, with finite ramification confined to the specified places. Let $\Xi$ be the library's lift normalized by the level index, $h_X$ the hook factor, $d_X$ the weight representation's dimension, and $M_X,Q_X$ the index sets of chosen and twist places. Then

$$
\begin{aligned}
\langle\Xi,\Xi\rangle&=C_X A_Xh_Xd_X L^S(k,\mu^{-1})B_X^{2k-1},\\
A_X&=\prod_{i\in M_X}(Nw_i-1),\\
B_X&=\prod_{i\in Q_X}Nw_i,\qquad C_X\ne0.
\end{aligned}
$$

$C_X$ retains the source's quotient volumes and Euler-product normalization; $L^S$ omits the Euler factors at the specified places and their conjugates, and its underlying Hecke character is $x\mapsto\mu(x/\bar x)^{-1}$. The integer $k$ uses the library's unitary normalization. In particular, a constant source form $1$ does not make the kernel character $\mu$ trivial; a finite-order auxiliary twist also leaves its nonzero archimedean weights intact.

Finite-order characters themselves expose a different boundary. The following is a manual derivation (`ARGUED`). Let $E$ be a CM field of degree $2g$ and $\psi$ any finite-order Hecke character. At each complex infinite place, $\mathbb C^\times$ is connected, so its continuous finite image is trivial. Thus

$$
L_\infty(s,\psi)=\Gamma_{\mathbb C}(s)^g,\qquad
\Gamma_{\mathbb C}(s)=2(2\pi)^{-s}\Gamma(s).
$$

An integer $j$ is critical in Deligne's sense only when both $L_\infty(s,\psi)$ and the dual factor $L_\infty(1-s,\psi^{-1})$ have no pole at $s=j$. Since $\Gamma$ has poles precisely at the nonpositive integers, these conditions require $j\ge1$ and $j\le0$, respectively. No integer satisfies both. Finite-order CM Hecke characters have no critical integers; increasing the finite conductor, multiplying by a finite-order character, or removing finitely many Euler factors leaves this archimedean obstruction intact. This allows $L(j,\psi)$ to be nonzero by an absolutely convergent Euler product for integers $j>1$, and does not refute its GRH.

**Imaginary-quadratic cases already covered by Dirichlet GRH.** Norm pullback gives a class of Hecke $L$-functions that factor into two Dirichlet factors. [`QuadField.eulerProd_one_eq_zeta_mul`](lean:D5/S3/Zeros/GRH/Lib/CM/Genus/QuadraticZeta.QuadField.eulerProd_one_eq_zeta_mul) already supplies the untwisted step: for a prime $d\equiv7\pmod8$, $K=\mathbb Q(\sqrt{-d})$, and real $\sigma>1$, the library's $\operatorname{eulerProd}(1,\sigma)=\zeta(\sigma)L(\sigma,\chi_d)$, where $\chi_d(n)=(n/d)$. The general formula below is a manual derivation (`ARGUED`). Let $K$ be any imaginary-quadratic field with discriminant $D_K$ and primitive quadratic character $\eta=\chi_K$. Regard a primitive Dirichlet character $\chi$ as a finite-order idele class character and put $\theta=\chi\circ N_{K/\mathbb Q}$. Then

$$
L_K(s,\theta)=L(s,\chi)L\bigl(s,(\chi\eta)^{\rm prim}\bigr).
$$

Here $(\chi\eta)^{\rm prim}$ is the primitive character inducing the product, and each function retains its primitive Euler factors. Class field theory identifies norm pullback with restriction of Galois characters. The index-two permutation representation splits into symmetric and antisymmetric lines $1\oplus\eta$, giving $\operatorname{Ind}_{G_K}^{G_{\mathbb Q}}\theta\simeq\chi\oplus\chi\eta$, where $G_F=\operatorname{Gal}(\overline{\mathbb Q}/F)$ and the same notation denotes a character and its Galois counterpart. Artin $L$-functions are invariant under induction (Milne, [Class Field Theory](https://www.jmilne.org/math/CourseNotes/CFT.pdf), VIII §10). At each prime, the Frobenius determinant on inertia invariants multiplies under direct sums, retaining ramified factors. Euler products give the identity for $\operatorname{Re}s>1$; meromorphic continuation extends it throughout the plane.

Primitive reduction is essential. If $\chi=\eta$, then $\theta=1$ and $(\chi\eta)^{\rm prim}=1$, yielding $\zeta_K(s)=\zeta(s)L(s,\eta)$. Using the principal character modulo $|D_K|$ instead would introduce the spurious factor $\prod_{p\mid D_K}(1-p^{-s})$. In $0<\operatorname{Re}s<1$, both factors are holomorphic and zero multiplicities add. Thus the Dirichlet GRH cited in this chapter covers these norm-pullback $L$-functions, including $\zeta_K$ for every imaginary-quadratic field; this critical-strip consequence remains a manual deduction.

For a finite-order Hecke character $\psi$ of $K$, the norm-pullback condition is exactly $\psi^\tau=\psi$, where $\tau$ is the nontrivial automorphism of $K/\mathbb Q$. One direction follows from $N(\tau x)=N(x)$. Conversely, in Galois notation complex conjugation $c$ has order $2$ and lies outside $G_K$, so $G_{\mathbb Q}=G_K\rtimes\langle c\rangle$. Invariance lets $\psi$ extend to a continuous finite-order $G_{\mathbb Q}$-character by setting $\chi(c)=1$. Kronecker–Weber identifies it with a primitive Dirichlet character; class field theory then identifies restriction with norm pullback. The two extensions differ by $\eta$.

Characters failing conjugation invariance give the new boundary. If $\psi^\tau\ne\psi$, the induced representation restricts to two distinct $G_K$-character lines exchanged by $\tau$. It therefore has no $G_{\mathbb Q}$-invariant one-dimensional subspace and is an irreducible representation of dihedral type, so the displayed decomposition into two Dirichlet-character lines does not apply. These Hecke/Artin cases still need critical-strip zero control; neither special-value nonvanishing nor the quadratic $\zeta_K$ case supplies it, and neither implies simplicity of zeros.

Consequently, replacing the character of nonzero weight in the lift formula directly by finite-order $\psi$ does not preserve its hypotheses. Approaching a finite-order character through special values of varying-weight characters would additionally require proofs controlling limits, periods, and denominators. The existing special-value and volume mechanism serves the Dirichlet-GRH endgame of the roughly $76\,000$-line compact proof; it supplies no general Hecke critical-strip zero control, no self-adjoint operator with the Riemann zeros as its spectrum, and no independent human-readable RH proof on its own. General Dedekind, Hecke, and Artin GRH and simplicity of zeros each require further arguments.
