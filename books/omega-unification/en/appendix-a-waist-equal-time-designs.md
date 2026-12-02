# Equal-Time Waist Designs

The two designs refine the intrinsic equal-length construction in the parent chapter. [Equal travel time along intrinsic geodesics](appendix-a-actual-normal-frame-dynamics.md#ou-body-intrinsic-equal-time)

## Meridian and tilted middle-leg comparisons

### Can the route’s own tangents distinguish the two joins? {#ou-waist-developed-triple-handedness}

`MODEL / ARGUED` In the equal-time family with $X=1$ and $M=Y=1/10$, measure each forward unit tangent with the same Levi–Civita connection. Pull it back to the starting point $A$ by inverse parallel transport along the prefix already traversed. For two joins take the three forward legs $AB,BC,CD$. For one join take $AK,KD$ and the direct return $DA$ shared by the routes. Denote the columns by $U_1,U_2,U_3$ and choose the meridian, first latitudinal and second latitudinal directions as the positive orientation. A common rotation of the mount preserves the reading $V=\det(U_1,U_2,U_3)$. Even a reversal of frame preserves $|V|$.

With two joins the columns form an orthonormal frame at every sufficiently small scale and $V=1$. The isometry reversing the first latitudinal direction fixes a totally geodesic surface. Choose $B,C,D$ in this surface. The last two legs meet at a physical right angle at $C$, and the first leg reaches $B$ along the surface normal. The Gauss-overlap product condition follows from Gauss orthogonality in the surface and the reflection symmetry. The Jacobian rows of the two remaining orthogonality conditions in the free vertex coordinates are $-(M,Y)$ and $-(2M,K_aY)$, with latitudinal sectional curvature $K_a\ne2$ at the waist. Thus the symmetric construction is the unique local solution of the original equal-time equations. Parallel transport preserves the tangent plane and its normal. The zero-scale limit fixes the orientation of the three columns.

For one join and the direct return, the limiting triangle is planar while the actual closing tangent has a small out-of-plane component. Put $d=(M,-X,Y)$, $D_0=\|d\|$ and $S=X^2+Y^2$. The limiting lengths of the first and last legs are $a=(6+\sqrt{15})/10$ and $b=(6-\sqrt{15})/10$. Write $W=\pm b\sqrt{S-b^2}$ for the oriented determinant of the latitudinal endpoint and short-leg displacements, and $K_m$ for meridional sectional curvature. At scale $\eta$ the curvature term in the normal-coordinate expansion of the endpoint logarithm has coefficient $1/3$. Pulling the return tangent back along the prefix contributes a loop-area term with coefficient $1/2$. Their difference yields
$$
V=\frac{(K_a-K_m)M b W}{6aD_0}\,\eta^2+O(\eta^4).
$$
The two mirrors give coefficients $\pm0.01224468448\ldots$. If each unit tangent can independently carry the same angular error bound, the smallest bound allowing all three readings to lie in one plane is $\arcsin\min_{\|n\|=1}\max_j|n\cdot U_j|$. For two joins the exact threshold is $\arcsin(1/\sqrt3)$. For one join and the return it is approximately $0.00559583808\,\eta^2$ radians. Recovering the three labeled tangents requires more data than the two total clock readings. [Physical and Gauss right angles, curvature expansion and numerical transport on each leg](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7348804214)

**Can probes along the path distinguish routes whose endpoint transports a material already matches?** Take a connection $\widetilde\nabla_XY=\nabla_XY+\tau X\times Y$ preserving the metric and the same affinely parametrized geodesics. In a Levi–Civita parallel frame its material contribution along a unit tangent $t$ is a rotation about $t$ through $-\int\tau\,ds$. Carry all three probes to the first join, where the first two are orthogonal unit vectors $e,f$. Write the third as $p e+h f+v(e\times f)$ for the original connection. Backward transport through the material adds a rotation about $f$ through the integrated angle $\varphi$ on the second leg. The volume becomes $v\cos\varphi-p\sin\varphi$, while the inner product of the second and third probes remains $h$. In the reflection-symmetric waist family above, the volume for two joins is $\cos\varphi_{BC}$. For one join and the return, $p\to-a/D_0, h\to-b/D_0, v\to0$. For any fixed material bounded in a common waist neighborhood, the two absolute volumes still tend to $1,0$, respectively, even when the material makes the endpoint return transports coincide.

Allow a different material at each scale with $\eta\sup|\tau|\le K$. In the first lobe the smallest limiting absolute volume for two joins is $\cos(MK)$, and the largest for one join is $(a/D_0)\sin(bK)$. The interiors of the controlled second legs can be tuned separately, so the first root at which the two values agree, $K_*=5.15774157\ldots$, gives the asymptotic budget for matching absolute volumes. Even at equal volume the second and third probes can have different inner products, since one set samples the last right-angle join and the other samples the angle between the final leg and the return. If both routes sample the same return tangent at the endpoint and carry it back along their respective complete prefixes, the asymptotic budget for matching all three probes by one rotation becomes $1.13590222\ldots$. The location of the probes determines the geometric quantities being compared. [Integrated material angles, shared reference and angular budgets](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7350326426)

### Transverse separation with a meridian middle leg {#ou-body-equal-time-transverse-maximum}

`ARGUED` In the intrinsic equal-length family use first-order leg lengths $X,Y$ in the two angular directions and $M$ in the meridian direction. By symmetry exchange the angular directions so $0<Y<X$. Put $U=\sqrt{X^2+Y^2}$. In the tangent limit, the pure angular leg of the one-join family has length $0\le x\le U$ from the condition $|q|^2=d_{\rm ang}\cdot q$. The length sum is $x+\sqrt{M^2+U^2-x^2}$. Its stationary maximum lies at $x=\sqrt{(M^2+U^2)/2}$ when $M\le U$, yielding $\sqrt{2(M^2+U^2)}$. For $M>U$ it increases throughout the interval and reaches $M+U$ at $x=U$.

The endpoint $x=0$ gives the minimum $\sqrt{M^2+U^2}$, which is below the three-leg length $M+X+Y$. For $M>U$ the maximum $M+U$ is also below that length. For $M\le U$, subtracting the square of $M+X+Y$ from the squared maximum gives $(M-(\sqrt X-\sqrt Y)^2)(M-(\sqrt X+\sqrt Y)^2)$. The larger root lies above $U$, so an interior bracket exists exactly when $M<(\sqrt X-\sqrt Y)^2$. Any such strict choice gives an actual match at sufficiently small scale by lifting two interior settings on either side of the target with the one-join implicit-function construction.

Put $R=r_0$, $s=\sqrt{Y/X}$, $m=M/X$ and $k=2R^2$. The endpoint clock and leading transverse separation use the same scale. The clock is asymptotic to $\epsilon^2[M^2+(X^2+Y^2)/(2R^2)]$. The inverse-curvature analyzer has denominator $2\|L^{-1}d\|$, with $\|L^{-1}d\|^2=R^4M^2+R^2(X^2+Y^2)/2$. Using the fixed Cayley calibration $\tau\sim1/(8\gamma^2)$, the coefficient of $\gamma^{-2}$ in the separation is therefore
$$
C(s,m)=\frac{\sqrt2\,R\,m s^2}{8(1+s^4+km^2)^{3/2}} .
$$
It increases strictly with $m$ for $0<m<(1-s)^2$, since $1+s^4>2km^2$ there. The supremum over the meridian component is approached at $m=(1-s)^2$.

On this limiting boundary the derivative in $s$ has the sign of
$$
P(s)=1-2s+(s-2)s^4+k(1+s)(1-s)^4 .
$$
The polynomial is strictly decreasing on $[0,1]$. The derivative of $(s-2)s^4$ is $s^3(5s-8)$, and the derivative of $(1+s)(1-s)^4$ is $-(1-s)^3(3+5s)$. Thus the unique root gives the sharp supremum. The optimizing angular ratio is $Y/X=s_*^2$ and the limiting meridian ratio is $M/X=(1-s_*)^2$. Each coefficient uses a fixed strict design whose length-matching family is taken to small scale.

`CERT` Substituting the rational endpoints in $P$ with outward bounds on $k$ encloses the root by $0.46822469<s_*<0.46822470$. Evaluating $C$ on this interval gives $0.00209484<C(s_*,(1-s_*)^2)<0.00209486$. The replay uses integer square roots with denominator $2^{100}$ for the outward bounds.

### A waist-equator construction with tilted outer legs {#ou-body-tilted-intrinsic-equal-time}

`ARGUED` The middle leg can lie on the waist equator. Take its endpoints $N_B,N_C$ on an equatorial great circle of the normal sphere and choose a unit imaginary vector $e$ perpendicular to their two-plane. Let $e_0$ be the unit real direction and choose orthogonal residuals
$$
P=\cos\theta\,e_0+\sin\theta\,e,\qquad
Q=-\sin\theta\,e_0+\cos\theta\,e.
$$
Use consecutive normal angles $A\epsilon,B\epsilon,C\epsilon$ and take $N_A=\cos(A\epsilon)N_B+\sin(A\epsilon)P$ and $N_D=\cos(C\epsilon)N_C+\sin(C\epsilon)Q$. For positive fixed $A,B,C$, all four vertices are regular at sufficiently small scale. The two outer intrinsic short geodesics lie in the meridian–angular sections with underlying imaginary planes $\operatorname{span}\{N_B,e\}$ and $\operatorname{span}\{N_C,e\}$. Each section is the fixed locus of reflection in that plane and is totally geodesic. Its tangent at the join is perpendicular to the middle equatorial geodesic. Thus both actual joins are right. The two local normal joins are right too, and $P\perp Q$ gives the full endpoint cosine product.

In the actual tangent-plane limit put $R=r_0$ and let $M,U$ be the magnitudes of the net meridian and angular displacements divided by $\epsilon$. Then
$$
\begin{aligned}
M&=|A\cos\theta+C\sin\theta|/\sqrt2,\\
U&=R\sqrt{B^2+(C\cos\theta-A\sin\theta)^2},\\
T&=\sqrt{A^2\cos^2\theta/2+R^2A^2\sin^2\theta}
   +RB+\sqrt{C^2\sin^2\theta/2+R^2C^2\cos^2\theta}.
\end{aligned}
$$
Here $T$ is the limiting three-leg intrinsic length sum divided by $\epsilon$.

`CERT` Choose $A=1$, $B=97/100$, $C=8/5$, $\cos\theta=12/13$, and $\sin\theta=5/13$. The rational interval replay gives $M>U>0$ and $\sqrt{M^2+U^2}<T<M+U$.

`ARGUED` The one-join family with angular leg length between zero and $U$ gives two interior settings whose limiting lengths bracket $T$. Its two right conditions lift by the same implicit function argument since the meridian displacement is nonzero, so it supplies an intrinsic right join with exactly the three-leg length at each sufficiently small scale. The common endpoint clock and common travel speed then give equal coordinate and proper durations.

The absolute determinant of the three first-order legs in the physical waist frame is $ABCR^2/\sqrt2$. The endpoint clock obeys $\tau\sim\epsilon^2(A^2+B^2+C^2)/2$, and the inverse-curvature analyzer has $\|L^{-1}d\|^2=R^4M^2+R^2U^2/2$. Thus at the same Cayley calibration the two-join separation has leading coefficient
$$
\frac{ABCR^2}{8\sqrt2(A^2+B^2+C^2)\sqrt{R^4M^2+R^2U^2/2}}
$$
on the $\gamma^{-2}$ scale.

`CERT` For the stated rational-angle choice the coefficient lies in $(0.02031667,0.02031669)$, above the meridian-middle-leg optimum.

`ARGUED` In this construction the coefficient simplifies to $ABC/[8(A^2+B^2+C^2)^{3/2}]$, since $2M^2+U^2/R^2=A^2+B^2+C^2$. For the general near-waist calculation write $v_1,v_2,v_3$ for the oriented first-order physical legs and $d=v_1+v_2+v_3$. Let $S$ be the shape operator in an orthonormal principal frame and put $n_i=Sv_i$ and $Q=\sum_i\|n_i\|^2$. The second-order expansion of the full endpoint normal cosine product gives $\|Sd\|^2=Q$, or $n_1\cdot n_2+n_2\cdot n_3+n_1\cdot n_3=0$.

The Gauss curvature operator on axes is $L=(\det S)S^{-1}$. The curvature-calibrated separation has leading magnitude $\epsilon^2|\det(v_1,v_2,v_3)|/(2\|L^{-1}d\|)$ by the area contraction with $d$. The identity $\|L^{-1}d\|=\|Sd\|/\det S$ cancels the determinant factor from $S$, and the calibrated endpoint clock satisfies $\tau\sim\epsilon^2 Q/2\sim1/(8\gamma^2)$. Thus the coefficient of $\gamma^{-2}$ is
$$
\frac{|\det(n_1,n_2,n_3)|}{8Q^{3/2}}
\le\frac{\|n_1\|\|n_2\|\|n_3\|}{8Q^{3/2}}
\le\frac{1}{24\sqrt3}.
$$
This bound uses Hadamard's inequality and arithmetic–geometric mean and applies with the full endpoint product alone. Equality requires mutually orthogonal normal legs of equal length.

For the equal-angle classification, impose both local normal right joins and the full endpoint product, together with both actual right joins. The two local conditions give $n_1\cdot n_2=n_2\cdot n_3=0$, and the endpoint identity then gives $n_1\cdot n_3=0$. Combining actual and normal orthogonality at each join forces the product of the two joined meridian components to vanish, since the two Gauss scales differ. A middle leg with nonzero meridian component therefore forces both outer legs into the angular plane. They are orthogonal there, so they span that plane and force the middle leg to be pure meridian. The remaining case has a pure angular middle leg. With equal normal angles and a meridian middle leg, the angular actual lengths are equal, and the preceding length threshold excludes a match.

For an angular middle leg and equal unit normal lengths, let $h=1/\sqrt2$ and $t=\sin(2\theta)$. The three-leg actual length and the two displacement magnitudes in the tangent limit become
$$
T(t)=R+\sqrt{h^2+R^2+\sqrt{4h^2R^2+(h^2-R^2)^2t^2}},\qquad
M(t)=h\sqrt{1+t},\qquad U(t)=R\sqrt{2-t}.
$$
For $0\le t\le1$ we have $M>U$. The largest one-join length is $M+U$.

`CERT` On each cell $[i/128,(i+1)/128]$ for $i=0,\dots,127$, use $T(i/128)$ for the lower bound and $M((i+1)/128)+U(i/128)$ for the upper bound. The rational square-root enclosures give $T-(M+U)>0.03$ throughout every cell. Run `python3 books/omega-unification/replay/waist-design-certificates.py` to reproduce the three interval calculations and the tilted length bracket.

`ARGUED` For a negative $t$ with $M>U$, the upper length $M(t)+U(t)$ is at most $M(-t)+U(-t)$, by the difference-of-square-roots formula and $h>R$. When $M\le U$ the upper length is at most $2\sqrt3 R<h+2R\le T$. This exhausts all orientations. The feasible limiting designs, with the sum of squared normal lengths fixed, form a closed subset of the compact set of lengths and orthogonal orientations. It excludes equal normal lengths, so its optimal leading coefficient is strictly below $1/(24\sqrt3)$.
