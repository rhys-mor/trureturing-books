# A wall-site source on the nineteen-site Gaussian shell

The calculation uses the [energy-level cycle criterion for transfer spectra](appendix-a-transfer-spectrum.md#sec-ou-appa-transfer-spectrum).

**Visibility of the spectral lines (hand derivation and interval certificate).** Let $H$ be the nineteen-site scalar Gaussian matrix at spatial spectral parameter zero and the $2\,306\,888\,100\,085$th positive zero. Put the same shell on each periodic time slice with nearest-neighbor time term $\|\phi_{n+1}-\phi_n\|^2/a^2$ and take $a=1/4$. The time Fourier transform gives the kinetic term $x_k=2[1-\cos(2\pi k/N)]/a^2$. The response of the unit source $u=e_6$ at zero-based wall site $6$ is $u^*(H+x_k I)^{-1}u$. Interval computation gives nineteen distinct positive eigenvalues $t_j$ with unit eigenvectors $w_j$ and wall weights $b_j=|w_j^*u|^2>1.5\times10^{-21}$. Hence $u,Hu,\ldots,H^{18}u$ span the full space. All $2^{19}$ subset sums of the dimensionless transition gaps $2\operatorname{arsinh}(\sqrt{t_j}/8)$ are distinct and have minimum spacing greater than $1.4144\times10^{-9}$. By the cycle criterion above, the nineteen lines in the complete rational self-response $u^*(H+xI)^{-1}u$ require at least twenty distinct transfer eigenvalues. The star construction attains this count. [Fixed spatial matrix](https://github.com/the-omega-institute/trureturing-experiments/blob/1ad2ee4727738daf4e1cafec1d2e97beecc0554b/experiments/ch39-omega-research/replay/ch39-arc-relative-determinant.py) · [Spectrum and gap certificate](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7255940315)

Suppose the same complex-linear $SU(3)$ action $U(g)$ acts on each time slice of the bare shell and preserves the quadratic action. On a periodic lattice with at least two slices, the zero momentum and a momentum with $x_k>0$ both satisfy $U(g)^*(H+x_kI)U(g)=H+x_kI$. Subtracting the two identities gives $U(g)^*U(g)=I$. Substituting back gives $HU(g)=U(g)H$. Since $H$ has simple spectrum, each eigenline carries a one-dimensional character. Its differential vanishes on commutators. Since commutators span $\mathfrak{su}(3)$ and $SU(3)$ is connected, each character is identically $1$. Every free bosonic particle-number sector inherits the trivial action. Its color generator $Q$ therefore vanishes, so the color heat trace $K_c(\tau)=\operatorname{Tr}(Q^2e^{-\tau M^2})$ is zero for any mass operator $M$ on that sector.

For the added scalars in the threshold table shared by the seven backgrounds, choose $T=\operatorname{diag}(1,-1,0)/2$ in the fundamental representation. In the adjoint, each off-diagonal matrix unit $E_{ab}$ has charge $T_{aa}-T_{bb}$. The charges are $\pm1$ once each and $\pm1/2$ twice each, with two neutral diagonal directions. Each real adjoint thus contributes a charge-squared trace of $2+4/4=3$. The color singlets contribute zero. With multiplicities $n_i=(1,1,2,16,4,6)$, group masses $M_i$, and $M_Z$ the $Z$ boson mass, the one-particle trace is

$$
K_c(\tau)=3\sum_{i=1}^{6}n_i e^{-\tau M_i^2},\qquad \tau=(M_Ze^{29.2779})^{-2}.
$$

The interval replay gives $29.35029<K_c<29.35945$ across the 100 calibration intervals for $0.117\le\alpha_s(M_Z)\le0.119$. [Interval replay for the shared threshold table](https://github.com/the-omega-institute/trureturing-books/blob/9f21c222f02b898d64bbc130ee5673439e71930c/books/omega-unification/zh/appendix-a-gaussian-wall-source.md)

Even if the masses agree, reproducing this table from a shell model still requires degrees of freedom in the specified color representations and a mechanism that gives them the threshold masses.

Allow an arbitrary complex affine contact for a second source $v\perp u$. The cross-response is $v^*(H+xI)^{-1}u+c_0+c_1x$. If this rational function vanishes for every real $x>0$, its behavior at infinity forces the contact to vanish, and the residue at each spectral line forces $v^*w_j=0$. Hence $v=0$. A sixteen-slice periodic lattice has only nine distinct $x_k$, including zero. A nonzero $v$ orthogonal to $u$ and to all nine vectors $(H+x_k I)^{-1}u$ makes every lattice reading zero with zero contact. For finite readings, bare orthogonality leaves eighteen conjugate source coordinates, for a total of twenty complex coordinates with the two contact coefficients. Fewer than twenty distinct positive $x$ values leave a blind source. With at least two readings the measurement is injective on the contact space alone. With one reading the contact can cancel the response of any source. Conversely, suppose the response vanishes at twenty such momenta. Its numerator over $Q(x)=\prod_j(x+t_j)$ has degree at most twenty and must be of the form $b\prod_k(x-x_k)$. Write $e_1,e_2$ for the first two elementary symmetric polynomials. The coefficient of $1/x$ in the quotient is

$$
b\big[e_2(x)+e_1(x)e_1(t)+e_1(t)^2-e_2(t)\big].
$$

The factor in brackets is strictly positive, and bare orthogonality makes this coefficient zero. The full set of response parameters is therefore unique.

If the second source lies on the other six wall sites, the dimension lower bound is eight readings. Let $F_{kj}=[(H+x_kI)^{-1}]_{j6}$, and let $P_Y$ be the orthogonal projection onto the span of the constant and momentum columns of $Y$. After fitting the contact, the least Euclidean residual over unit sources is $\sigma_{\min}((I-P_Y)F)$. All eight positive momenta of a sixteen-slice lattice attain the lower bound with a strictly positive singular value of about $8.20672\times10^{-20}$. A thirty-two-slice periodic lattice has sixteen strictly positive momentum readings. Among the $12\,870$ choices of eight from these readings, interval bounds give the unique optimum $k=(1,2,3,4,5,8,11,16)$, with minimum singular value about $3.91293\times10^{-16}$. Both designs use the unweighted Euclidean norm of the readings. [Momentum design and interval check](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7256045186)

**Loss of cyclicity (hand derivation and interval certificate).** A Hermitian perturbation makes $u$ noncyclic exactly when the perturbed matrix has an eigenvector $w\perp u$. The least operator-norm distance to such a matrix is

$$
r_*=\min_{\|w\|=1,\,w\perp u,\,\lambda\in\mathbb R}\|(H-\lambda I)w\|.
$$

The perturbed eigenvalue equation gives the lower bound. With the optimal $\lambda=w^*Hw$ and $g=(H-\lambda I)w$, the perturbation $-gw^*-wg^*$ has norm $\|g\|$ and makes $w$ a dark eigenvector. Testing a radius $r$ reduces to positivity of $(H-\lambda I)^2-r^2 I$ on $u^\perp$. Inside a disjoint window $\lambda=t_j+d$, $|d|\le r$, eliminate coordinate $j$ using the orthogonality constraint. The resulting quadratic form is a positive diagonal form minus a rank-one term. Weighted Cauchy–Schwarz, including its equality case, makes strict positivity equivalent to

$$
(r^2-d^2)\sum_{i\ne j}\frac{b_i}{(t_i-t_j-d)^2-r^2}<b_j.
$$

This applies the same square completion as the scalar Schur identity in *OMEGA MATH* §12.3 to complex spectral coordinates. Bounds over the windows and strict concavity in the active window give $2.97188975940\times10^{-5}<r_*<2.97188975941\times10^{-5}$. The minimizing perturbation keeps the matrix positive definite. Among nontrivial unitary triality actions $U^3=I$ that fix $u$, the minimum $\|[H,U]\|_2$ is $\sqrt{3}\,r_*$. For any nontrivial charge projection $P$, deleting the coupling between its image and complement produces a dark eigenvector, and $\|[H,U]P\|_2=\sqrt{3}\,\|(I-P)HP\|_2$. The minimizing dark line can serve as the only nontrivial charge sector and attains equality. [Schur square completion in *OMEGA MATH*](https://github.com/the-omega-institute/trureturing-books/blob/caec051cd203c35c509501348c144ebdd8411b47/books/omega-math/en/ch12-algebraic-extensions-and-schur-positivity.md#sec-ch12-lagrange-schur-positivity) · [General Hermitian perturbation certificate](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7256104414)

The one-site test covers the whole real axis. If $H+\eta e_je_j^*$ has a dark eigenvector $w$ of real eigenvalue $z$ and $\eta\ne0$, then $w_j\ne0$, since otherwise $w$ would already be a dark eigenvector of $H$. Multiplying $(zI-H)w=\eta e_jw_j$ by the adjugate and pairing with $u$ gives the necessary condition $e_j^*\operatorname{adj}(zI-H)u=0$, valid even at an original eigenvalue. Orthogonality itself rules out the source site $j=6$. For each of the seventeen other ordinary sites, rotating the leading coefficient to the real axis gives real and imaginary polynomials whose Sylvester resultant is bounded away from zero. Thus neither part can share a real root with the other.

The apex $p=e_{14}$ is fixed by cyclic coordinate permutation. The original shell splits into blocks of dimensions $7,6,6$, and the apex potential acts only on the trivial block $H_0$. The same resultant test excludes dark eigenvectors inside that block. The twelve original eigenvalues $t$ of the two nontrivial blocks stay fixed, and a crossing with the trivial block occurs at $\eta=\langle p,(tI-H_0)^{-1}p\rangle^{-1}$. The twelve candidates are distinct. Six negative values lie in the positive-definite range $\eta>-\langle p,H_0^{-1}p\rangle^{-1}$, with the nearest at $\eta\approx-319998.7699512506$. Each crossing gives a two-dimensional eigenspace with a line perpendicular to the wall source. The comparison holds all edges and both clocks fixed. [Rotation blocks, resultants, and positivity certificate](https://github.com/the-omega-institute/trureturing-books/issues/3102#issuecomment-7256191691)

[Return to the replay index](appendix-a-core-replay-certificates.md#sec-ou-appa-gaussian-wall-source)

## Static Source Calibration in the Nineteen-Site Quartic Action {#sec-ou-appa-quartic-static-exchange}

Take the charge-five nineteen-site magnetic Laplacian $H$ at the $11431$st positive zero. Use a complex scalar field $\phi_n\in\mathbb C^{19}$ with fixed time step $h=1/4$ and periodic condition $\phi_N=\phi_0$. Add the same quartic potential at each site to obtain the action
$$
S=h\sum_{n=0}^{N-1}\left[\left\|\frac{\phi_{n+1}-\phi_n}{h}\right\|^2
+\phi_n^*H\phi_n+\lambda\sum_j|\phi_{nj}|^4\right],\qquad \lambda\ge0.
$$
Set $\Phi_N=\sqrt{h/N}\sum_n\phi_n$. The pole source is $p=e_{14}$ and the uniform reference source is $u=e_0+e_3+e_4$. Write $C_{N,\lambda}=\mathbb E[(p^*\Phi_N)\overline{u^*\Phi_N}]$. The common phase symmetry makes both source means zero, so this is the connected exchange.

The prescribed path source is $J(w)=we_0+(1-w)(qe_3+\bar q e_4)/2$, with real $w$ and $q=((-83+13i\sqrt3)/86)^5$. Its average under the threefold rotation is $(1-\operatorname{Re}q)(w-w_0)u/3$, where $w_0=-\operatorname{Re}q/(1-\operatorname{Re}q)=71672243/365689129$. Both the pole source and the action are invariant under rotation, so the static exchange after contact subtraction is this real coefficient times $C_{N,\lambda}$. [Fixed spatial kernel and path source](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7256686057)

A direct derivation with interval calculations gives strict bounds for every integer $N\ge64$.
$$
\operatorname{Re}C_{N,\lambda}>
\begin{cases}
0.0026030,&0\le\lambda\le10,\\
0.02822\,h/\lambda,&10\le\lambda\le20,\\
0.01896\,h/\lambda,&\lambda\ge20.
\end{cases}
$$
In the weak-coupling range, let $v_j^0$ be the single-layer free variance for $64$ layers. Convexity of the quartic potential and the Brascamp–Lieb bound put the interacting covariance below the free covariance. Integration by parts gives the lower estimate. The covariance between the full real field coordinates $X$ and the action gradient is the identity, and the covariance of the gradient is the mean Hessian. Taking the Schur complement of this joint Gram matrix and projecting onto the time zero mode gives
$$
L=\big(H+40\operatorname{diag}(v^0)\big)^{-1}
\preceq\mathbb E[\Phi_N\Phi_N^*]\preceq H^{-1}=G .
$$
For $0\preceq E\preceq G-L$, write $E=(G-L)^{1/2}T(G-L)^{1/2}$ with $0\preceq T\preceq I$. The minimum of $\operatorname{Re}(p^*Eu)$ is attained on the negative eigenspace of the associated Hermitian outer product. This extracts a lower bound on the real cross term from the matrix order. [Gram matrices and Schur positivity in OMEGA MATH](https://github.com/the-omega-institute/trureturing-books/blob/caec051cd203c35c509501348c144ebdd8411b47/books/omega-math/en/ch12-algebraic-extensions-and-schur-positivity.md#sec-ch12-lagrange-schur-positivity) · [Weak-coupling calculation](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257162463)

At intermediate and strong coupling, complex-field integration by parts gives a path sum with magnetic phases. A spacetime site visited several times contributes an iterated single-site tail integral, with the order of iteration set by the visit count. The lower bound keeps a collection of paths with positive real part and subtracts a uniform upper bound on the negative contributions. The time averages needed for the single-site variance bounds can be decomposed into scalar terms using the spatial spectrum. For $a>b>0$, set $\rho=b/(a+\sqrt{a^2-b^2})$. Then
$$
\frac1N\sum_{k=0}^{N-1}\frac{1}{a-b\cos(2\pi k/N)}
=\frac{1+\rho^N}{(1-\rho^N)\sqrt{a^2-b^2}}.
$$
The right-hand side decreases with $N$, so the free variance and absolute path diagonal bounds for $64$ layers apply to longer periods. The retained finite time paths have the same visit counts for all $N\ge64$. The bound on negative contributions uses the time zero mode and is also independent of $N$. [Intermediate-coupling path counts](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257162463) · [Strong-coupling bound](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257111806) · [Bounds for longer periods](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257214427)

For fixed $\lambda$, the one-step time transfer operator is the Gaussian heat kernel weighted on both sides by half a layer of potential. It is a positivity-improving, nonnegative trace-class operator with a simple, isolated largest eigenvalue. Split the normalized transfer powers in each thermal trace into the ground-state projection and the remainder. Terms with one ground-state projection sum geometrically, and the total contribution with excitations on both sides vanishes as $N$ grows. The static exchange therefore has a zero-temperature limit. Each certified numerical bound has a strict margin that passes to this limit. At fixed $h=1/4$, the three direct edges from the pole give $\lambda C_{N,\lambda}\to3h/\pi$ uniformly for $N\ge64$, hence also at zero temperature. At zero temperature in continuous time, the strong-coupling leading term is proportional to $\lambda^{-4/3}$. Positivity over its full coupling range remains open. Deriving the prescribed insertion and direct contact from the physical partition function remains part of the third question. [Zero-temperature limit and uniform leading term](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257214427) · [Continuous-time scaling](https://github.com/the-omega-institute/trureturing-books/issues/3716#issuecomment-7257275933)
