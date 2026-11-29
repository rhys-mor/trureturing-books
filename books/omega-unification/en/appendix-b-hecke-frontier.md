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

## A Dihedral Cubic-Field Example {#sec-ou-appb-cubic-hecke}

A concrete number field tests this boundary. The following is a manual derivation (`ARGUED`), using Artin induction for $L$ functions from Milne's [Class Field Theory, VIII §10](https://www.jmilne.org/math/CourseNotes/CFT.pdf). Take $f(x)=x^3-x-1$, let $\alpha$ be its real root, and put $F=\mathbb Q(\alpha)$. The only possible rational roots are $\pm1$, neither of which is a root; hence $f$ is irreducible. Its discriminant is

$$
\operatorname{disc}(f)=-4(-1)^3-27(-1)^2=-23.
$$

Square-freeness forces the integer-ring index to be $1$, so $\mathcal O_F=\mathbb Z[\alpha]$. The splitting field $H$ has group $S_3$: irreducibility gives transitivity, and the nonsquare discriminant excludes $A_3$. Its quadratic subfield is $K=\mathbb Q(\sqrt{-23})$; $H/K$ is cyclic of degree $3$.

The only possible ramified finite prime is $23$. Modulo $23$, $f=(x-3)(x-10)^2$, and $23\nmid6$, so inertia in the splitting field is generated by a transposition. Its intersection with $A_3=\operatorname{Gal}(H/K)$ is trivial, making $H/K$ unramified at finite places; $K$ has only complex infinite places. A reduced positive definite primitive binary quadratic form has $a\le\sqrt{23/3}<3$. Enumeration gives exactly $(1,1,6),(2,1,3),(2,-1,3)$, so $h_K=3$. Class field theory therefore identifies $H$ as the Hilbert class field of $K$. Choose any nontrivial class character $\psi$, of order three. Conjugation inverts ideal classes, hence $\psi^c=\psi^{-1}\ne\psi$. By the descent criterion above, it is not a norm pullback of a Dirichlet character.

**Cubic-field, Hecke, and Artin descriptions.** The permutation representation of $S_3$ on the three roots splits into the trivial line and the two-dimensional standard representation $\rho$, with $\rho=\operatorname{Ind}_{G_K}^{G_{\mathbb Q}}\psi$. Both two-dimensional representations have traces $2,0,-1$ on the identity, transpositions, and three-cycles, proving this identification. Artin factorization and induction invariance give

$$
\zeta_F(s)=\zeta(s)L(s,\rho)
          =\zeta(s)L_K(s,\psi).
$$

Compare Euler products first for $\operatorname{Re}s>1$, then extend by meromorphic continuation; Hecke theory makes $L_K(s,\psi)$ entire because $\psi$ is nontrivial. For the unramified local factors, put $t=p^{-s}$:

| Irreducible factor degrees of $f$ modulo $p\ne23$ | Frobenius type | $L_p(s,\rho)=\zeta_{F,p}/\zeta_p$ |
| --- | --- | --- |
| $1+1+1$ | Identity | $(1-t)^{-2}$ |
| $1+2$ | Transposition | $(1-t^2)^{-1}$ |
| $3$ | Three-cycle | $(1+t+t^2)^{-1}$ |

A prime inert in $K$ corresponds to a transposition. Its unique prime ideal has norm $p^2$, and the squared Frobenius is $1$, giving the middle row. Split primes correspond to the identity or a three-cycle; the values of $\psi$ on the two prime ideals are inverse, giving the other rows.

**The ramified factor must remain.** At $23$, the equality $\mathcal O_F=\mathbb Z[\alpha]$ makes the displayed modular factorization give two primes of residue degree $1$, one ramified, so $\zeta_{F,23}=(1-23^{-s})^{-2}$. The unique prime $\mathfrak p=(\sqrt{-23})$ of $K$ is principal, so $\psi(\mathfrak p)=1$ and

$$
\frac{\zeta_{F,23}(s)}{\zeta_{23}(s)}
=L_{K,23}(s,\psi)=(1-23^{-s})^{-1}.
$$

Here $F$ is the non-normal cubic field; the degree-six splitting field instead satisfies $\zeta_H=\zeta_K L_K(s,\psi)L_K(s,\bar\psi)$. Conjugate ideals have the same norm, making the two Hecke series equal even though their characters differ. The [LMFDB number-field entry](https://www.lmfdb.org/NumberField/3.1.23.1) lists the discriminant and Galois group of the same cubic field; its normalized polynomial $y^3-y^2+1$ follows by setting $y=-1/\alpha$.

This example identifies the same factor requiring new zero control in three languages: cubic Dedekind, imaginary-quadratic Hecke, and two-dimensional dihedral Artin. Both factors are holomorphic in the open critical strip, so zero multiplicities of $\zeta_F$ are the sum of those of $\zeta$ and $L_K(s,\psi)$; the established Dirichlet GRH controls the former. These identities do not resolve GRH for the new factor, general Hecke/Dedekind/Artin GRH, simplicity of zeros, or the independent human-proof problem.
