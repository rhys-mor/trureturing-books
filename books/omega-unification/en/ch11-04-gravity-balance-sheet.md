# 11.4 Honest Balance Sheet for Question 4: Model-Internal Proofs vs. First-Principles Gaps {#sec-ch11-honest-synthesis}

With Chapters 10 and 11 side by side, the cartography of Question 4 leaves no room for illusion.

On the side of **rigorously established model-internal results**, we have a solid body of algebraic theorems and exact certificates: zero-axiom simplicial coboundary nilpotency ([@thm-ou-ch10-coboundary-zero]), constructive quadratic right-angle spinor closure ([@thm-ou-ch10-sqrt2-spinor]), and the three-anchor Gram determinant identity ([@thm-ou-ch11-three-anchor-gram]) stand as Lean 4 kernel-verified algebraic foundations; inside specified discrete Regge and marker models, the long-wave conserved-source kernel delivers two positive-residue Lorentzian helicities $\pm 2$, ten primitive slicings with two adjacent layers give $AA^\dagger$ reflection positivity for reflection-symmetric nonnegative local bosonic weights, 25 local deficits invert all 20 curvature and 5 non-metricity components with exact determinant $-2{,}660{,}511{,}744$, and two-update three-marker rules restore two-derivative cubic Ward identities while coupling Riemann zeros directly to the Lorentz scalar $\operatorname{tr}(\mathcal{R}^3)$; on the induced-gravity side, the visible heavy-spectrum floors, the sharp $311 / 436 / 77{,}666$ singlet counts, the $4.22\times 10^{-120}$ UV cliff, are backed by exact rational and Arb interval certificates. The curvature density bound in §11.3.1 applies to the specified symmetric-origin balanced spectrum, four-layer prescription, and two-clock windows.

::: {.film src="four-layer-vacuum"}
**The visible spectrum alone leaves a vacuum energy far too large, hand-placed hidden fields are fragile, and the four-layer $(-1, 3, -3, 1)$ stencil cancels the divergences at every cutoff only to hit the Higgs tree potential (2 min 47 s).** On the logarithmic ladder at the left, magenta marks the visible floor $\Lambda G > 0.01180$ and the $1.5\times 10^{-7}$ forced by at most $310$ real singlets, amber marks the target $10^{-122}$; the screen computes the light-layer polarization $24 + 4 - 90 = -62$ and the visible total $-310$, a grid of $311$ dots turns amber at the $311$th, and the $122$-digit tuning and the $4.22\times 10^{-120}$ cutoff cliff are quoted from the chapter's certificates (cyan NUM). The green label is [@thm-ou-ch11-three-anchor-gram]; for two integer examples the Gram determinant comes out $25$ by the formula and by cofactor expansion, and $0$ when the third vector is the sum of the first two (computed on screen). Four cyan and magenta bars carry the weights $(-1, 3, -3, 1)$, whose moments of order $0$ to $2$ vanish while the third is $6$, and the shaded area is $I(0) = (9\ln 3 - 12\ln 2)/2 \approx 0.78487$; with $D = 4$ and the chosen rule $\mu = v^2/M$ the three zeros read $0.979478$, $0.991359$ and $0.967553$, conditional on those chosen inputs. The Higgs tree drop is recomputed on screen as $-1.3448\times 10^{-67}$, $55$ orders above the four-layer term; the red column is [@prob-ou-ch11-noncircular-gravity].
:::

Detailed quantitative boundary audits covering the universal species-scale floor, nonminimal-scalar unitarity and hybrid bare-Newton bounds, and the universal graded-vacuum Chebyshev ceiling with broken-$SU(2)$ negative-Newton matching (Sections 11.4.1–11.4.3) are collected in [Species-Scale, Nonminimal, and Chebyshev Vacuum Boundaries](ch11-species-nonminimal-and-chebyshev-boundaries.md).

In the induced-gravity model, four neutral scalars can leave a finite vacuum difference even when both full response curves agree. Take $x=M_*^2/m^2\in[a,1]$ with $a>0$, and write $y=1/x$. Let $S,D$ be finite nonnegative spectral measures, allowing continuous weights, for minimally coupled complex scalars and Dirac fields in the same charged representation. Let $L$ count minimally coupled neutral complex scalars with unit weight per field. With a common absolute calibration, the gauge and Newton curves determine $B=D+TS$ and $N=S+D/4+L$, respectively, where $T$ spreads each $x$ uniformly over $[0,x]$. The vacuum weight is $V=S-D/2+L$.

Write $\Delta$ for the second spectrum minus the first and $M_s(P)=\int y^s\,dP$. Uniform spreading gives $M_s(T\Delta S)=M_s(\Delta S)/(1-s)$ for $s<1$. Matching $B$ and $N$ then gives

$$
M_s(\Delta L)=(3/4-s)M_s(\Delta D),\qquad \Delta V=-3\Delta D/4.
$$

The matter moments are entire in $s$, so the identity extends to $s=2$. Matching the quartic, quadratic, and logarithmic divergence coefficients sets the moments of orders $0,1,2$ of $\Delta V$ to zero, and hence those of $\Delta D$ and $\Delta L$. At $p=3/4$, the same identity gives $M_p(\Delta L)=0$.

With at most three neutral fields per spectrum, the count and the first two power sums determine the multiset of squared masses when there are at most two fields. For three fields, those data fix $e_1=\sum_i y_i$ and $e_2=(e_1^2-\sum_i y_i^2)/2$. The remaining product $e_3$ strictly increases $\int_0^\infty t^{p-1}\log(1+e_1/t+e_2/t^2+e_3/t^3)\,dt$. Factoring inside the logarithm and substituting $t=y_i r$ in each term shows that this integral is a positive constant times $\sum_i y_i^p$. The fractional moment therefore fixes the product and all three masses, including multiplicities. With $\Delta L=0$, taking $s=0,-1,-2,\ldots$ fixes all ordinary $x$ moments of $D$ and $S$, hence the charged spectra and their vacuum contribution at every cutoff.

For a four-field example with $a<1$, start at $y_i=1+i(a^{-1}-1)/5$ for $i=1,2,3,4$. The Jacobian of the sums of $y,y^2,y^p,y^2\log y$ has rows equivalent to evaluations of $1,y,y^{-1/4},y\log y$. A linear combination with four distinct zeros would have a second derivative with at least two zeros. Multiplying that derivative by $y^{9/4}$ gives $A+B y^{5/4}$, so $A=B=0$ and the remaining affine function must also vanish identically. The inverse function theorem lets us preserve the first three sums while increasing the fourth by any sufficiently small $\varepsilon>0$.

To realize the same two curves, obtain $\Delta D$ by spreading each point $x$ of $\Delta L$ along $tx$ with weight $t^{p-1}dt$ for $0<t<1$, and set $\Delta S=-\Delta L-\Delta D/4$. Below $a$ the spread has density $z^{p-1}M_p(\Delta L)=0$. Its ordinary moments satisfy $M_{-k}(\Delta D)=M_{-k}(\Delta L)/(p+k)$, which gives $M_{-k}(T\Delta S)=-M_{-k}(\Delta D)$ for every $k\ge0$. Thus $\Delta B=0$ by moment uniqueness and $\Delta N=0$ by construction. The negative and positive parts of each charged difference give finite nonnegative spectra for the two models.

Under the same proper-time prescription, define the dimensionless difference by $\Delta W(u)=\int_u^\infty H(t)t^{-3}\,dt$, where $H(t)=\int e^{-ty}\,d(\Delta V)$ and the common bare term cancels. The first three moments vanish, so $H(t)=O(t^3)$ at zero, and the mass window gives exponential decay at infinity. Integrating by parts twice and subtracting $y^2e^{-t}$ in the kernel for $H''$ gives

$$
\Delta W(0)=\frac12\int_0^\infty H''(t)\,\frac{dt}{t}=-\frac12M'_2(\Delta V)=-\frac3{10}M'_2(\Delta L)=-\frac3{10}\varepsilon.
$$

Here $\Delta W(0)=\lim_{u\downarrow0}\Delta W(u)$, $\int_0^\infty(e^{-ty}-e^{-t})\,dt/t=-\int_1^y dr/r$, and the factor $-3/10$ follows by differentiating the moment identity at $s=2$, where $M_2(\Delta D)=0$. Predicting the total physical cosmological constant still requires deriving the actual spectrum, the bare vacuum term, and the Higgs tree potential from the underlying dynamics. [Reproduction of the four-field example and its finite vacuum difference](https://github.com/the-omega-institute/trureturing-books/issues/3410#issuecomment-7252667611)

On the side of **non-circular first-principles derivation**, however, the original core problem remains open in full:

::: {.problem #prob-ou-ch11-noncircular-gravity title="Non-Circular Derivation of Covariant Lorentzian Gravity, Newton's Constant, and Dark Energy"}
Starting solely from the single minimal-arc master connection and one discrete partition function—without inserting a bare Regge action by hand, specifying an external area unit $A_*$, appending hundreds of hand-graded gauge singlets, tuning a proper-time cutoff $Q$, or postulating an equal-depth tree-level Higgs potential:

1. Derive an interacting four-dimensional Lorentzian covariant spin-2 theory that fixes the discrete time-transfer shear coefficient, controls the Euclidean conformal-mode instability, and maintains full diffeomorphism invariance;
2. Compute the physical Newton constant $G_N$ (the absolute Planck-to-electroweak scale ratio) with zero fitted parameters;
3. Independently predict both the positive sign and the $\Lambda G \sim 10^{-122}$ magnitude of the total effective cosmological constant after accounting for electroweak symmetry breaking and quantum loops.
:::

Across Volumes I–IV, each of the four grand-unification questions has now been mapped to its exact mathematical boundaries—and each has spotlighted its own favored Riemann zeros (#11661, #11934, #12207, #11366, #11431, #28325). Can a **single shared arithmetic clock** and a **single global weight-selection dynamics** reconcile all four questions simultaneously? Volume V turns to that cross-question reckoning.
