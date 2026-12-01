# G.8 Timing the Hopf Fiber with Native Gates

Spinors on a single Hopf fiber share a reading on the base sphere. The spherical clock in Chapter 3 assigns length density $c/(1+|z|^2)$ in a stereographic chart. We fix the standard horizontal distribution and measure time along prescribed spinor arcs. [Return to the clock experiments in Chapter 3](ch03-s04-s03-native-directions-and-loop-calibration.md#ou-native-fiber-clock-readouts).

## Two length scales from four-gate circuits {#ou-fiber-clock-circuits}

`ARGUED` Does the common base metric fix all timing on the three-dimensional spinor space? On the unit quaternion group choose a left-invariant Berger metric invariant under the right $U(1)$ action. In body coordinates let the tangent vector $q(xi+yj+zk)$ have squared norm $b^2x^2+a^2(y^2+z^2)$ with $a,b>0$. The differential of the Hopf map $q\mapsto qi\bar q$ doubles the $j,k$ directions in the unit base sphere and kills the $i$ direction. Rescaling for a Riemannian submersion thus gives base radius $a/2$, with horizontal plane always $q\,\mathrm{span}(j,k)$. Varying $b$ preserves base lengths, horizontal lifts and geometric loop phases while the fiber circumference is $2\pi b$. The preceding base density has scale $c=a$. This comparison assumes the specified homogeneous metric family.

`CERT` Native words calibrate the two scales separately. Start at $1$. Between consecutive gate outputs prescribe the short round great-circle arc and traverse it at common Berger speed $v>0$. This is an additional path and speed calibration. Three address sequences give the following complete signed vertex lists:

$$
\begin{aligned}
(15,6,15,6)&:\quad 1\to j\to-1\to-j\to1,\\
(6,10,6,10)&:\quad 1\to i\to-1\to-i\to1,\\
(15,6,6,10)&:\quad 1\to j\to-1\to-i\to1 .
\end{aligned}
$$

The body angle per leg is $\pi/2$. The first circuit has body axis $j$ throughout, the second $i$ throughout, and the third $j$ on the first two legs and $i$ on the last two. Direct quaternion products verify all entries. The durations are $2\pi a/v,\,2\pi b/v,\,\pi(a+b)/v$, respectively. The vertical-to-horizontal ratio gives $b/a$, and the mixed duration should equal the arithmetic mean of the first two. The horizontal half of the mixed circuit projects to a whole great circle on the base and lifts to $-1$. The remaining vertical half-circle closes the lift over the same base point. If address $30030$ is additionally required to preserve elapsed time on every path, it sends the fiber tangent $i$ at $1$ to the horizontal tangent $j$, forcing $b=a$. The endpoint matrix alone leaves this metric condition open.

## The small-gap limit near a quarter-turn allocation {#ou-fiber-quarter-turn-crossover}

`ARGUED` The candidate rotations lie in rotation-angle balls of radii $\alpha-t,\pi-\alpha-t$ around the identity and the half-turn about $i$. Two transverse unit probes report their rotated directions in a common laboratory frame. The clean box distance minimizes the maximum absolute coordinate difference over one rotation from each ball. Let $D_{\rm ax}$ be the largest such distance over probe directions and frames with one coordinate line parallel to $i$. The two axial witnesses have signed angles $\pm(\alpha-t)$ and $\pm(\alpha+t)$, with the same sign within each pair. Set $\alpha=\pi/4+\eta\sqrt t$, with $\eta$ fixed. Then

$$
\lim_{t\downarrow0}\frac{2\sin t-D_{\rm ax}(\alpha,t)}{t^2}
=\min\{(2\sqrt2-2)\eta^2,\sqrt2\}.
$$

With the native probes $j,k$ held fixed, the corresponding limit is $\eta^2$ and allowing all laboratory frames gives the same value. The geodesic alignment bound for the two native axes is $2\sin t\cos(\alpha-\pi/4)$ near this angle. The planar frame at azimuth $\pi/4$ attains it for sufficiently small $t$ along the scaling above. Both the joint limit and the exact finite-gap result use the same transverse reports. [Native alignment calculation](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7297632925) · [The finite-gap threshold](https://github.com/the-omega-institute/trureturing-books/pull/4873)

### Two contact coordinates at quadratic order {#ou-fiber-quarter-turn-crossover-contact}

At the orthogonal aligned limit, let $X,Y$ be the transverse components of the two lifts divided by $t$ after removing the common axial quaternion phase. Put $\lambda=1+\sqrt2$, $A=\lambda|X|^2+\lambda^{-1}|Y|^2$, and $B=\operatorname{Im}(Y^2-X^2)$. The two near-saturated coordinates have transverse changes $A+B$ and $A-B$ in units of $t^2$. The opposite signs follow because the probes differ by $\pi/2$, so the anti-linear term changes sign in their two tangent frames. The axial entries require $|\operatorname{Re}(Y-X)|,|\operatorname{Im}(Y-X)|\le1$.

Let $a,b$ denote the geodesic projection losses of the two near-saturated coordinates at one contact, divided by $t^2$. The smallest quadratic readout is the minimum of $\max(A+B-a,A-B-b)$. Its deficit from zero is $(a+b)/2-H(|a-b|/2)$, where

$$
H(z)=
\begin{cases}
(\sqrt2-1)z,&0\le z\le2,\\
z^2/(2\sqrt2)+\sqrt2-z,&2\le z\le2\sqrt2,\\
z-\sqrt2,&z\ge2\sqrt2 .
\end{cases}
$$

By reflecting the diagonal one can take $z=(a-b)/2\ge0$ and minimize $A+|B-z|$. For $0\le\mu\le1$, complete the square in $A-\mu B$ at fixed $U=Y-X$. Its minimum is the quadratic form of $[(1-\mu^2)I-2\mu J]/(2\sqrt2)$ on $U$, where $J$ interchanges the two real coordinates. On the axial square this minimum is zero for $\mu\le\sqrt2-1$, and $(1-\mu^2-2\mu)/\sqrt2$ otherwise. The latter value uses a diagonal corner. Adding $\mu z$ and maximizing gives the displayed lower bound. Up to $z=2$ use $X=0$ and a diagonal $Y$ with $|Y|^2=z$. From $2$ to $2\sqrt2$, take $U$ at the diagonal corner and the square-completing lift pair with $\mu=z/\sqrt2-1$, giving $B=z$. Above $2\sqrt2$ use the pair at that endpoint, for which the cost grows with slope one.

### Passage to the two-contact optimum {#ou-fiber-quarter-turn-crossover-optimum}

Fix the first probe. Write the probe separation as $\pi/2+2v\sqrt t$ and the laboratory azimuth as $\pi/4+(u+v)\sqrt t$. In units of $\sqrt t$, the alignment offsets are $(\eta-u-v,\eta-u+v)$ at one contact and $(-\eta-u-v,-\eta-u+v)$ at the other. Squaring gives the geodesic projection losses in units of $t^2$. Thus the two deficits take the form $f(x,v)=x^2+v^2-H(2x|v|)$ with $x=|\eta-u|$ or $|\eta+u|$.

For $x>0$, put $z=2x|v|$. The first branch of $x^2+z^2/(4x^2)-H(z)$ has unrestricted minimum $(2\sqrt2-2)x^2$, feasible for $x^2\le1+\sqrt2$. The last has minimum $\sqrt2$ when $x^2\ge\sqrt2$ and a larger boundary value otherwise. On the middle branch the expression is concave or affine when $x^2\ge1/\sqrt2$, so an endpoint suffices. For $x^2<1/\sqrt2$ it increases on the middle branch. The two unrestricted minima cross within their joint feasibility interval. At $x=0$ use $v=0$. Hence $\min_v f(x,v)=\min\{(2\sqrt2-2)x^2,\sqrt2\}$. This is nondecreasing in $x$. One contact has $x\ge|\eta|$, and $u=0$ lets both use the same minimizing $v$.

To pass from the contact model to the measured distance, the geodesic witness bounds the minimum report difference by $2\sin t$. When the probe sine stays bounded away from zero, their reports and their cross product reconstruct the rotation with bounded inverse. The rotations in any minimizing pair are therefore $O(t)$ apart and have a common subsequential limit at one of the two axial contacts. Sign-coherent unit lifts are also $O(t)$ apart. Expand a directed near-saturated readout at the exact axial witness for that gap. The first real part is at least $\cos((\alpha-t)/2)$ and the second axial part is at least $\sin((\alpha+t)/2)$. The remaining components are positive square roots near the contact. Their smoothness gives positive inward coefficients and a remainder small relative to the sum of the inward deviations and squared transverse components.

One coordinate with geodesic projection loss $O(t^2)$ suffices to localize the pair. Completing the square in $A+B$ or $A-B$ gives a positive bound on the sum of squared transverse components up to a constant times the squared transverse difference. The difference is $O(t)$ before scaling. Absorbing the smooth remainder yields transverse components $O(t)$ and inward deviations $O(t^2)$. Both directed entries have positive inward coefficients, so discarding those contributions gives a lower bound on the measured norm. Conversely choose a scaled contact pair and set the inward deviations to zero. Each fixed transverse pair gives feasible unit lifts for small enough $t$. Scale the pair towards zero before sending $t$ to zero if it lies on the axial square boundary. The axial entries then have strict first-order slack, and the other planar entries have strict slack at the orthogonal limit.

These comparison designs yield deficit $O(t^2)$, forcing at least one coordinate at each contact of an optimizing design to have alignment error $O(\sqrt t)$. For a nonparallel, nonorthogonal limiting pair the same probe must saturate both contacts because the limiting shift is $\pi/2$ modulo the laboratory lines. Its two alignment offsets differ by $2\eta\sqrt t$, so the geodesic witnesses force deficit coefficient at least $\eta^2$. For an orthogonal limiting pair with an unbounded scaled azimuth or probe displacement, one entry has bounded loss at each contact and the other has divergent loss in units of $t^2$ on a subsequence. Use the one-coordinate minimizing pair from $\mu=1$ with strict axial slack. The suppressed entry has bounded transverse correction and cannot control the maximum. This forces coefficient at least $\sqrt2$.

A parallel limiting pair is excluded by taking successively larger fixed transverse test differences. In the coordinates of its saturated probe, take $Y-X=x+\mathrm{i}y$ at the rescaled level with $0<|y|<1$ fixed and $x$ of the opposite sign. Its axial entries depend only on $y$ in the limit. Both nearly parallel saturated probes have the same quadratic correction $\sqrt2xy$ after sign correction and square completion. Each fixed test is feasible for small enough $t$ and keeps all other entries slack. The coefficient of the deficit can thus exceed any fixed bound, contradicting the comparison designs. The remaining case has bounded scaled offsets and reduces to the two-contact optimum above.

### Persistence for the two native axes at finite gaps {#ou-fiber-quarter-turn-native-persistence}

For every fixed $0<t_0<t_*$, the best box distance over laboratory frames for $j,k$ stays equal to $2\sin t\cos(\alpha-\pi/4)$ near $(\pi/4,t_0)$. Here $t_*$ is the root of $\sqrt2\cos t_*-(\sqrt2-1)\sin t_*=1$. Characterize the central equality pairs in the frame at azimuth $\pi/4$. For the lifts write $a_j,b_j$ for their real and axial parts and $S_j=1-a_j^2-b_j^2$. In this subsection put $\ell=\pi/4-t_0$, $A=\cos(\ell/2)$, $\beta=\sin^2((\pi/4+t_0)/2)$, $Y=b_2^2$, $K=\cos\ell$, $h=\sin\ell$, $m=\sqrt2\sin t_0$, and $\kappa=1+1/\sqrt2$. Thus $Y\ge\beta$. Write $S_Y(a)=1-Y-a^2$. The positive balance root $a_+(Y)$ satisfies $2\sqrt Y\,a_+(Y)-h=S_Y(a_+(Y))/\sqrt2$.

The scaled balance value $m+\kappa S_\beta(a_+(\beta))$ exceeds $2m$. A pair attaining $2m$ satisfies $\kappa S_2+2(Y-\beta)\le m<\kappa S_\beta(a_+(\beta))$. Use the first-lift replacement of the finite-gap calculation with weak upper inequalities. After common conjugation by the half-turn about $j$ if needed, replace the first lift with the positive axial boundary lift at fixed $Y$ and signed difference $2a_2b_2-2a_1b_1$. This weakly decreases $s=|S_2-S_1|$ and strictly decreases $p=(a_1^2-b_1^2)-(a_2^2-b_2^2)$ unless the first lift is already axial at this endpoint. A strict decrease would contradict equality in the scaled planar objective $p+g(s,|2a_2b_2-2a_1b_1|)$. [Planar reduction and first-lift replacement](https://github.com/the-omega-institute/trureturing-books/pull/4873)

With the first lift fixed, the balance points and the $a_2=0$ endpoint have value strictly above $2m$. At the other endpoint $a_2=\sqrt{1-Y}$ the concave value has endpoint values $2m$ at $\beta$ and $2K>2m$ at $A^2$. Thus $Y=\beta$ is required, and concavity on each branch excludes every non-endpoint minimizer. The only two central minimizing pairs are the positive and negative axial geodesic pairs, both also minimizing the full report.

Continuity and compactness then force nearby minimizing pairs for azimuth $\pi/4$ to lie in those two neighborhoods. In the positive neighborhood, write the planar report with probes $j,k$ as its two columns. The lower-left entry minus the upper-right entry divided by two removes the anti-linear terms. In the difference of reports this gives $F_2-F_1$, where $F_j=F(a_j,b_j)$ and $F(a,b)=\sqrt2 ab-(a^2-b^2)/\sqrt2$. Here $\partial_b F>0$ and $\partial_a F<0$, since at both limiting lifts $a>b>0$. Removing the first transverse part at fixed $a_1$ increases $F_1$, and removing the second at fixed $b_2$ decreases $F_2$. The axial angle constraints then bound their difference below by $\sin(\alpha+t-\pi/4)-\sin(\alpha-t-\pi/4)$. Common conjugation handles the negative pair. The geodesic upper bound gives equality, uniformly for $t_0$ in any compact subinterval of $(0,t_*)$ by a finite cover. The same local derivative argument works as $(\alpha,t)\to(\pi/4,0)$ because nonparallel native probes localize the minimizing pair to a contact, proving the native joint limit.

### The native transition curve near the branch tie {#ou-fiber-quarter-turn-native-transition}

Now take $(\alpha,t)$ close to $(\pi/4,t_*)$. Keep the natives $j,k$ and first fix the azimuth $\phi=\pi/4$. Use $B=\sin((\alpha+t)/2)$, $\beta=B^2$, $h=\sin(\alpha-t)$, $M=2\sin\alpha\sin t$, and $N=2\cos\alpha\sin t$. Let $S_+=1-\beta-a_+^2$ with $2Ba_+-h=S_+/\sqrt2$. The canonical frame distance is

$$
\frac{M+\min(N,\kappa S_+)}{\sqrt2}.
$$

At the central parameters the equality argument uses $m=\kappa S_+$. The lower bounds $a_+/B\ge h/(2\beta)$ and $\sqrt2-1$ are both strictly larger than $\tan((\alpha-t)/2)$ there, so the weak inequalities still justify the first-lift replacement. The endpoint comparisons in the planar minimization now retain both the axial and the balance witnesses, with $Y=\beta$ in each. At a balance witness the transverse squared amplitude lies entirely in the smaller planar component and can have either sign there. The axial entries have absolute differences at most one. Therefore compactness localizes any nearby minimizer to an axial or balanced neighborhood. The axial neighborhood gives the geodesic value $(M+N)/\sqrt2$ by the antisymmetric projection estimate above.

In a balanced neighborhood the planar minimum remains $p+g(s,q)$ in the same scaled units, with $p>q>0$ and $q=2a_2b_2-2a_1b_1$. Replacing the first lift at fixed $Y$ and $q$ stays feasible, since the second lift has strictly positive transverse mass and $a_2/\sqrt Y>\tan((\alpha-t)/2)$ at the central witness. The replacement weakly decreases $p,s$. With the first lift axial, put $S=1-Y-a_2^2$. Below the balance point, $S+\sqrt{S^2-q^2}$ decreases with $a_2$ by $S'<0$ and $q'>0$. Above the point, $S+q$ increases locally because $a_2<\sqrt Y$. At the central root the latter inequality follows by testing the balance equation at $a_2=B$ and using $h<1/3$. The positive balance root decreases with $Y$, so $dS/dY\ge-1$ along it. Thus the full scaled balance value increases with $Y$ at rate at least $2-\kappa$ and is minimized at $\beta$. The axial entries of the balance witness remain below the planar value in this neighborhood.

For arbitrary laboratory frames, the upper bound $(M+N)/\sqrt2$ is attainable there exactly when

$$
(\cos\alpha+\sin\alpha)\cos t-
[\sin\alpha-(\sqrt2-1)\cos\alpha]\sin t\ge1 .
$$

For the canonical frame this follows by testing the balance equation at $a_2=\sqrt{1-\beta-\gamma N}$, where $\gamma=1/\kappa$. The balance value lies below the geodesic value exactly when $2B\sqrt{1-\beta-\gamma N}<\sin(\alpha+t)-\gamma N$. Both sides are positive near the tie. Squaring reduces the inequality to $4\beta-2\sin(\alpha+t)+\gamma N>0$, which reverses the displayed criterion.

To see that the criterion also applies when the frame varies, put $\delta=|\alpha-\pi/4|$. Both geodesic pairs must saturate the frame bound. If they use the same laboratory line, the two witnessing tangent lines are $2\delta$ apart in the projective angle, and the laboratory line must be their transverse midpoint. If they use different laboratory lines, the two tangents are $\pi/2-2\delta$ apart. Equality in the triangle inequality for the orthogonal laboratory lines puts both on the transverse circle, extending the arc of the tangents by $\delta$ at each end. These positions give the canonical transverse axes. If only the midpoint line is transverse and the complementary frame is tilted, then only one entry saturates at the positive contact. Vary the second lift at fixed axial part. The quadratic coefficient of the saturated entry can be made $\sin\phi-\cos\phi\tan((\alpha+t)/2)-1<0$ by the transverse phase. The other entries have strict slack, so the norm decreases. The same single-entry perturbation applies at $\delta=0$. Hence a frame attaining the upper bound must be canonical up to signs and coordinate permutations. Compactness of the frame space gives strict loss when the canonical balance branch is smaller.

The equality boundary is a smooth graph $t_c(\alpha)$ through $t_c(\pi/4)=t_*$, since the $t$-derivative of its left side is negative there. Its slope is

$$
t_c'(\pi/4)=-\frac{\sin t_*}{\sqrt2\sin t_*+(\sqrt2-1)\cos t_*}
=-0.4750152029\ldots .
$$

### Optimality of the planar frame on the balance branch {#ou-fiber-quarter-turn-native-frame-optimum}

The same two-branch formula gives the best distance over all frames near the tie. At the positive balance witness, write $F=(M+\kappa S_+)/\sqrt2$, $S=S_+$, and choose a positive real transverse square in laboratory coordinates. The difference of planar reports is then $\left(\begin{smallmatrix}2S-F&-F\\ F&-F\end{smallmatrix}\right)$. Its axial row is $(z_p,z_q)$ with Euclidean norm $2\sqrt{S(1-S)}>0$. The axial row and the upper-left entry are strictly slack.

At fixed $b_2=B$, the derivatives of the two active off-diagonal absolute entries in $a_2$ are $L'=\sqrt2(B-a_+)>0$. The derivative of the active diagonal absolute entry is $H'=-\sqrt2(B+a_+)-2a_+<0$. Varying the squared transverse phase changes the two off-diagonal absolute entries oppositely, with speed $S$, and leaves the active diagonal unchanged to first order. Thus the two equations equalizing the three active entries have invertible derivative in $a_2$ and the phase. The implicit function theorem supplies feasible equalized witnesses in a neighborhood of the frame, with all other entries still slack.

For an infinitesimal laboratory rotation vector $\omega$ in the oriented canonical frame, the report rows change by $-[\omega]_\times$ acting on the report. The mean signed change of the two off-diagonal absolute entries and the signed change of the active diagonal are

$$
L_{\rm fr}=(F-S)\omega_3+(z_p\omega_1+z_q\omega_2)/2,\qquad
H_{\rm fr}=-F\omega_3-z_q\omega_1 .
$$

The equalized witness changes by $\ell(\omega)=(-H'L_{\rm fr}+L'H_{\rm fr})/(L'-H')$. Its transverse part is nonzero since $(z_p,z_q)\ne0$. At the tie $F=(1+\sqrt2)S$, its axial coefficient has numerator $S[(4+3\sqrt2)a_+-\sqrt2 B]>0$. Indeed, $a_+/B\ge\sqrt3-\sqrt2$ from the balance equation with $h\ge0$ and $\beta\le1/2$. Both nonzero components persist near the tie.

Conjugating the witness by quarter turns about $i$ preserves the candidate balls and permutes and signs the probe and laboratory coordinates. Its four copies rotate the transverse part of $\ell$ and preserve its axial part. Conjugating by the half-turn about $j$ reverses the axial part. For $\omega_3\ne0$, the average of the four copies with axial sign opposite $\omega_3$ is negative. For $\omega_3=0$, one of the four rotated transverse parts is negative on $\omega$. On the unit sphere the smallest orbit functional is therefore bounded above by a negative constant. The resulting smooth test pairs give distance at most $F-c\|\omega\|+O(\|\omega\|^2)$ with $c>0$ uniform near the tie.

By continuity and the central equality-frame characterization, every maximizing frame is near the canonical frame up to signed permutations when the parameters approach the tie. The geodesic upper bound gives optimality when its branch is smaller. When the balanced branch is smaller, the strict local descent of its witness bound gives optimality as well. The exact maximum over frames is therefore $(M+\min(N,\kappa S_+))/\sqrt2$ throughout this neighborhood.

## How much can a single gate stretch a path? {#ou-fiber-clock-distortion}

`ARGUED` Even when fiber length varies over the base, one native gate can test whether the three-dimensional timing metric is round. Fix the preceding base scale $a$ and the standard Hopf horizontal distribution. Replace the vertical scale $b$ by $f(H(q))>0$ for a smooth function on the base, where $H(q)=qi\bar q$. For a native gate $F(q)=Lq\bar R$, its differential acts in body coordinates by $u\mapsto Ru\bar R$. On each of the $64$ native gates, $Ri\bar R$ is one of $\pm j,\pm k$. The rotation thus takes the source vertical axis to a target horizontal axis and one source horizontal axis to the target vertical axis.

At $q$ the source fiber direction is stretched by $a/f(H(q))$, the horizontal direction sent to the target fiber by $f(H(F(q)))/a$, and the remaining horizontal direction by $1$. Let $C_F$ be the least constant such that $C_F^{-1}\ell(\sigma)\le\ell(F\sigma)\le C_F\ell(\sigma)$ for every piecewise smooth curve $\sigma$. Integrating along the curve gives the upper bound. Both $H$ and $H\circ F$ are onto, so shrinking probe arcs approach the stretch factors at the largest and smallest fiber scales. Thus $C_F=\max\{(\max f)/a,\,a/(\min f)\}$.

A single gate preserves timing within a factor $C$ at every starting point, for arbitrarily short probe arcs in every tangent direction, exactly when $a/C\le f\le Ca$ on the entire base. Under this condition all native gates satisfy the same length bound. In particular, one gate preserving length everywhere forces $f\equiv a$. The vertical half of the mixed circuit above can resolve the fiber scale at its starting base point. The global test also requires varying the starting point and probe direction.

## The best native laboratory frame across the entire quarter-turn allocation {#ou-fiber-native-all-frame-quarter-turn}

`ARGUED` Fix $\alpha=\pi/4$ and the native transverse probes $j,k$. Take one rotation from each of the rotation-angle balls of radii $\pi/4-t$ and $3\pi/4-t$ about the identity and the half-turn about $i$. A laboratory frame reports both rotated probes in its three orthogonal coordinates. Minimize the maximum absolute difference of these six coordinates over the pair of rotations, then maximize this distance over frames. For every $0<t\le\pi/4$, the planar frame turned by $\pi/4$ about $i$ attains this maximum.

Write $h=\sin(\pi/4-t)$, $\beta=(1-h)/2$, $B=\sqrt\beta$, $m=\sqrt{1-h^2}-h$, and $\kappa=1+1/\sqrt2$. Put

$$
a_*=\sqrt{1+\beta+\sqrt2h}-\sqrt{2\beta},
\qquad S=1-\beta-a_*^2,\qquad F=\frac{m+\kappa S}{\sqrt2}.
$$

The maximum distance is $\min(2\sin t,F)$. The planar aligned calculation proves that this value is attained. The geodesic witnesses bound all frames by $2\sin t$. To bound them by $F$ above the finite threshold $t_*$, the certificate below covers $0\le h\le1/4$. Indeed, at $h=1/4$ the expression $\sqrt2\cos t-(\sqrt2-1)\sin t$ exceeds one because $\sqrt{15}>1+2\sqrt2$. Its strict monotonicity in $t$ gives $h_*=\sin(\pi/4-t_*)<1/4$. For $t\ge t_*$, the strict witness bounds off the aligned frame give uniqueness up to signs and coordinate permutations. Left multiplication by the half-turn exchanges the balls and transfers the result to $\alpha=3\pi/4$. [Exact aligned-frame distance](https://github.com/the-omega-institute/trureturing-books/pull/4873) · [Balanced-witness derivatives](https://github.com/the-omega-institute/trureturing-books/pull/4906)

### Reducing the space of frames {#ou-fiber-native-frame-cover-chart}

A sign change makes a laboratory frame positively oriented while preserving the box norm. Relative to the aligned frame, lift its rotation to a unit quaternion. Among the proper signed laboratory coordinate permutations, choose one maximizing the absolute scalar part $q_0$ of that quaternion and choose its lift with $q_0>0$. Multiplication by signed quarter turns about each coordinate axis cannot increase $q_0$. Hence $|q_0\pm q_j|/\sqrt2\le q_0$ for each imaginary coordinate $q_j$. It follows that the chart

$$
q=\frac{(1,r_1,r_2,r_3)}{\sqrt{1+\|r\|^2}}
$$

satisfies $|r_j|\le\sqrt2-1$. Conjugating by a half-turn about $j$ or quarter turns about $i$ preserves both candidate balls and sends the two probes and the aligned laboratory axes to signed permutations of themselves. It rotates $r$ by the same spatial rotation. The half-turn lets us take $r_3\ge0$, and quarter turns put the first two components in the first quadrant. The replay covers the larger cube $0\le r_j\le27/64$.

### Interval witnesses away from the aligned frame {#ou-fiber-native-frame-cover-outer}

Each accepted box in the four variables $h,r_1,r_2,r_3$ uses one witness family. The first rotor is an axial boundary rotation with a fixed sign. The second has axial component $B$ and real part $\xi\sqrt{1-\beta}$, with a stored binary fraction $\xi\in[-1,1]$. Its transverse radius is $\sqrt{(1-\beta)(1-\xi^2)}$, with direction given by the normalization of two stored binary fractions. These choices produce exact admissible lifts for every $h$ in the box.

Candidate discovery chooses the constants using ordinary floating-point arithmetic. Acceptance encloses the six report differences and $F$ with outward intervals. Each difference must stay strictly between minus the interval lower bound for $F$ and that lower bound. The report rotation in chart coordinates is exact as a rational function of $r$. For a canonical vector $v$ its coordinates in the perturbed frame are

$$
v+\frac{2[r\times(r\times v)-r\times v]}{1+\|r\|^2}.
$$

Bisection retains both closed halves. Every outer box is accepted by these tests or lies wholly inside the local cube $|r_j|\le1/512$.

### A derivative bound on the local cube {#ou-fiber-native-frame-cover-local}

The positive balanced witness at $r=0$ has planar report difference $\left(\begin{smallmatrix}2S-F&-F\\ F&-F\end{smallmatrix}\right)$. Its two off-diagonal entries and its lower-right entry saturate the norm, with axial entries strictly slack. Let $L'$ be the common derivative of the two off-diagonal absolute entries in the second lift's real part, and $H'$ the derivative of the lower-right absolute entry. They have opposite signs, $L'>0>H'$. A change of the squared transverse phase gives opposite derivatives to the two off-diagonal entries, with magnitude $S>0$.

Use the linear changes in the real part and squared transverse phase that equalize the three active derivatives at zero. If the desired phase change is $\delta\theta$, the replay rotates the transverse lift by the exact complex factor $(1-\tau^2+2\mathrm{i}\tau)/(1+\tau^2)$ with $\tau=\delta\theta/4$. This has the prescribed first derivative for the squared phase and keeps the transverse factor unit. The three common gradients in chart coordinates are $2\ell$ at zero, where $\ell$ denotes the derivative in physical rotation-vector coordinates.

The conjugation orbit rotates $\ell_\perp$ through four quarter turns and can reverse $\ell_3$. Consequently for each $r$ there is an orbit copy for which the linear change is bounded above by $-2\min(\|\ell_\perp\|/\sqrt2,\ell_3)\|r\|$, using $\ell_3>0$ for the positive witness. The replay verifies this positive coefficient and bounds the Euclidean norm of the gradient error for each of the three active entries by a strictly smaller number on each of 1024 intervals in $h$. It also verifies positive transverse mass and strict slack for all three other entries throughout the local cube. Integrating the enclosed gradients along the segment from zero to the chosen chart point then gives a witness of distance at most $F$.

The replay uses binary64 round-to-nearest followed by outward `nextafter` on each arithmetic operation. The acceptance tests use no trigonometric library values beyond the stored constants that define feasible witness directions. The checked run has 446,554 accepted outer boxes, 9,081 inner boxes and an empty pending list. The local gradient comparison has margin above $0.1982$. Run from the repository root with a binary64 C++17 toolchain.

```sh
c++ -std=c++17 -O2 -fno-fast-math -ffp-contract=off \
  books/omega-unification/replay/native-quarter-turn-frame-certificate.cpp \
  -o /tmp/native-quarter-turn-frame-certificate
/tmp/native-quarter-turn-frame-certificate
```

## Shrinking a three-gate circuit {#ou-fiber-clock-shrinking}

`ARGUED` Can a shrinking closed route resolve the fiber timing scale? Start at $q_0=w+ri$ with $w=\sqrt{1-r^2}$, $0<r<1$, and apply address $30030$ three times. Its vertices are $w+ri,w+rj,w+rk$ and back to the start. Join them by the prescribed short round great-circle arcs. The body angle of each leg is $\alpha=\arccos(1-r^2)$. Its body axis is the normalized imaginary part of $\bar q_{\rm start}q_{\rm end}$. The squared vertical components of these axes in order are $u,h,u$, where $u=(1-r^2)/(2-r^2)$ and $h=r^2/(2-r^2)$.

With the homogeneous Berger clock, divide the total duration $T_3$ by the nominal duration $a\alpha/v$ of one horizontal arc to obtain

$$
\frac{vT_3}{a\alpha}
=2\sqrt{1+((b/a)^2-1)u}+\sqrt{1+((b/a)^2-1)h}
\ \longrightarrow\ 1+\sqrt{2(1+(b/a)^2)} .
$$

The limit as $r\downarrow0$ is strictly increasing for $b/a>0$, so it determines that ratio. With a continuous variable fiber scale all three arcs shrink to $q=1$, and the same limit uses $b=f(i)$ at the chosen point. Since normalization divides by $\alpha$, recovering this exact limit with an absolute timer requires error $o(\alpha)$ in fixed time units. The prescribed round arcs give experimental paths even when the timing metric is anisotropic.

At $r^2=1/2$ all three weights equal $1/3$ and $\alpha=\pi/3$. Using the preceding horizontal half-circle duration $T_H=\pi a/v$ gives the exact single-loop inversion $b/a=\sqrt{3(T_3/T_H)^2-2}$ in the homogeneous model. This supplies an independent calibration at finite radius.

## The fiber clock gradient from two circuits {#ou-fiber-clock-gradient}

`ARGUED` Prepare two spinors $w\pm ri$ on the same Hopf fiber. Both project to $i$, but their circuits sample opposite sides of that point. To measure the direction in which the fiber clock speeds up, repeat gate $30030$ three times in one experiment and gate $910$ three times in another. Their cycles on imaginary axes are $i,j,k,i$ and $i,k,-j,i$, respectively. Keep the prescribed short round arcs, common metric speed $v$, and horizontal scale $a$. Write $\kappa=f/a$ for the positive fiber ratio on the base and $\kappa_0$ for its value at the pole. Set $B_m^\pm=vT_m^\pm/(a\alpha)$ and $D_m=(B_m^+-B_m^-)/(2r)$. For $\kappa$ of class $C^3$ near the pole,

$$
(D_{30030},D_{910})=
\frac{\kappa_0}{\sqrt{2(1+\kappa_0^2)}}
\bigl(\partial_j\kappa-\partial_k\kappa,\,\partial_j\kappa+\partial_k\kappa\bigr)_i+O(r^2).
$$

The mean of the two normalized readings for either gate is $1+\sqrt{2(1+\kappa_0^2)}+O(r^2)$. Calibrate the scale from the mean, then add and subtract the two differences to obtain independent directional derivatives.

On the first and last legs the squared vertical weight tends to $1/2$. On the middle leg it is $O(r^2)$. Write $q=1+rV+O(r^2)$ along the shrinking positive preparation. Then $H(q)=i+2r(V\times i)+O(r^2)$. The mean displacement coefficients of the first and last legs sum to $j-k$ for the first circuit and $j+k$ for the second. Switching preparation reverses all odd powers, and normalized arc interpolation is smooth in the signed radius. The centered difference therefore has remainder $O(r^2)$. If each duration has absolute error at most $\eta$, the difference incurs a further error $O(\eta/r^2)$ for fixed $a/v$. This sets a cost for shrinking the circuit at finite precision.

## The sharp quadratic loss for two calibrated transverse probes {#ou-fiber-transverse-quadratic-loss}

`ARGUED` Let the two candidates be rotation-angle balls of radii $\alpha-t$ and $\pi-\alpha-t$ about the identity and the half-turn about $i$. Choose any two transverse unit probes and a common orthogonal laboratory frame. Denote the largest achievable clean box distance by $D_{\rm free}(\alpha,t)$. Interchange the balls and rotate the laboratory frame if needed to take $0<\alpha<\pi/2$. For $\alpha\ne\pi/4$, put $a=\sin(2\alpha)$ and $r=\cos(2\alpha)$. Then

$$
\lim_{t\downarrow0}\frac{2\sin t-D_{\rm free}(\alpha,t)}{t^2}
=\frac{2\cos\alpha}{a}\,V(a,r).
$$

The optimizing designs align the two contact tangents with either the same laboratory line or two different lines. In the first family the probe separation is $2\alpha$ modulo $\pi$. The laboratory plane orthogonal to the common line may turn through an angle $\theta$ from the axial frame, with $0\le\theta\le\pi/4$ after changes of coordinate signs and labels. In the second family the probe separation is $2\alpha+\pi/2$ modulo $\pi$, and the third laboratory line is axial.

For $r>0$, the normalized coefficient $V$ and the corresponding design are given below. Define $F_{\rm diag}(a,r)=\max_{0\le y\le\sqrt2}y(\sqrt2-a-r y)$.

| Range | $V(a,r)$ | Aligned laboratory lines |
|---|---:|---|
| $a\le(\sqrt2-1)/2$ | $a(1+a)/r$ | Different lines |
| $(\sqrt2-1)/2\le a\le\sqrt2-1$ | $1/(4r)$ | Same line, $\theta=0$ |
| $a\ge\sqrt2-1$ | $F_{\rm diag}(a,r)$ | Same line, $\theta=\pi/4$ |

For $r<0$, let $b=-r$, and let $b_0\in(1/5,1/4)$ be the positive root of $4b_0^4+4b_0-1=0$. In the second row below, $\sin\theta=(1+b-\sqrt{2b(1+b)})/a$.

| Range | $V(a,r)$ | Aligned laboratory lines |
|---|---:|---|
| $0<b\le1/17$ | $2(1+b)-\sqrt2a$ | Same line, $\theta=\pi/4$ |
| $1/17\le b\le b_0$ | $(1+b+\sqrt{2b(1+b)})/2$ | Same line, variable $\theta$ |
| $b\ge b_0$ and $a\ge1/2$ | $1/(4b)$ | Different lines |
| $a\le1/2$ | $a(1-a)/b$ | Different lines |

### The contact problem {#ou-fiber-transverse-quadratic-contact}

The axial geodesic pairs use angles $\pm(\alpha-t)$ and $\pm(\alpha+t)$ with the same sign in each pair. Their report differences are $2\sin t$ times the corresponding directed contact tangent, which is independent of $t$. A design with leading coefficient one must have a saturated laboratory coordinate at each contact. If one probe supplies both, or if two probes saturate at one contact and either saturates at the other, then $2\alpha$ is a multiple of $\pi/2$. In the given angle range, the two contacts have different saturated probes. Comparing their tangent directions yields the two families above.

In coordinates based on the saturated probe, remove the common axial quaternion phase. Let $X,Y$ be the transverse parts of the two lifts, and let $\lambda=\cot(\alpha/2)$. At the positive contact, the saturated readout above the axial witness has transverse quadratic part

$$
\lambda |X|^2+\lambda^{-1}|Y|^2+\operatorname{Im}(Y^2-X^2).
$$

The two ball boundaries fix the first real part at $\cos((\alpha-t)/2)$ and the second axial part at $\sin((\alpha+t)/2)$. Near the positive contact, the remaining real or axial part is a positive square root. Its expansion gives the limiting coefficients $\lambda,\lambda^{-1}$. The horizontal readout block $z\mapsto w^2z+v^2\bar z$ contributes the last two terms. Deviations $\rho_1,\rho_2\ge0$ in the fixed components towards the interiors enter with strictly positive coefficients. The square roots are smooth in $|X|^2,|Y|^2,\rho_1,\rho_2$ near the contact, so the remainder after the linear and quadratic terms is $o(|X|^2+|Y|^2+\rho_1+\rho_2)$ as $t,X,Y,\rho_1,\rho_2$ tend to zero. For fixed $Y-X$, minimizing over $X$ gives $\cos\alpha\operatorname{Im}((Y-X)^2)$. The two quadratic matrices $\lambda I-J$ and $\lambda^{-1}I+J$ have sum $(\lambda+\lambda^{-1})I$ and product $(\lambda-\lambda^{-1})J$, where $J$ has off-diagonal entries one and diagonal entries zero.

The geodesic witness bounds the minimum report difference by $2\sin t$. Two nonparallel probes recover the rotation continuously with a local Lipschitz bound by taking the cross product of their reports. Thus the rotations in a minimizing pair are $O(t)$ apart and along any convergent subsequence have a common limit at one of the two contacts. Their transverse difference is $O(t)$. Completing the square gives a lower bound with a positive term of order $|X|^2$ plus the inward contributions, up to $O(t|X|+t^2)$ and a remainder that can be absorbed in the positive terms. Comparing with the geodesic bound gives transverse components $O(t)$ and inward deviations $O(t^2)$.

Write $Y-X=t(x+\mathrm{i}y)$ and let $d\in(0,\pi)$ be the probe separation in one family. The axial differences divided by $2t$ are $-y$ at the saturated probe and $u=x\sin d-y\cos d$ at the other. The geodesic displacement of the latter in the complementary transverse direction is $\sin d$ at this scale. For the same-line family with $c=\cos\theta$, $s=\sin\theta$, the non-saturated coordinate constraints are

$$
|y|\le1/c,\qquad |c\sin d+s u|\le1,\qquad |-s\sin d+c u|\le1.
$$

The largest absolute endpoint for $u$ is

$$
U=\max\left\{\frac{1-s\sin d}{c},
\min\left(\frac{1-c\sin d}{s},\frac{1+s\sin d}{c}\right)\right\},
$$

with $U=1$ at $\theta=0$. Because the quadratic term is invariant under simultaneous sign reversal of $x,y$, the worst quadratic loss at this contact is

$$
\frac{2\cos\alpha}{\sin d}\max_{0\le y\le1/c}y(U-y\cos d).
$$

In the different-line family the third line is axial, so $|y|\le1$ and $|u|\le1$. Here $\sin d=|r|$ and $\cos d=-\operatorname{sgn}(r)a$. The coefficient normalized by $2\cos\alpha/a$ is $(a/|r|)\max_{0\le y\le1}y(1+\operatorname{sgn}(r)a y)$.

An interior point of the constraints gives a feasible witness on the ball boundaries for small $t$. Boundary points are limits of interior points, since the geodesic witness has strict slack in each non-saturated entry. Together with the localization of minimizing pairs this gives the coefficient for a fixed design.

### Gap-dependent frames {#ou-fiber-transverse-quadratic-moving-frame}

For a sequence of optimizing designs, take a convergent subsequence. The fixed-frame $O(t^2)$ loss forces its limit to have leading coefficient one. At each contact its saturated coordinate is unique, while all other coordinates have first-order slack. The geodesic witnesses force those saturated laboratory lines to be aligned within $O(\sqrt t)$. The axial component of each line is $O(t)$. A larger component would allow a transverse change of size $t$ with the appropriate sign to yield a loss larger than order $t^2$, while the other entries retain their first-order slack.

After dividing by $t^2$, the limiting axial tilt contributes a linear term in $y$. The nonnegative loss $2\sin t$ times one minus the alignment dot product can also survive at this order. In the different-line family the constraint set at either contact is centrally symmetric, so the larger loss over a point and its negative is at least the untilted loss. In the same-line family the negative contact is obtained by conjugating with a half-turn in the probe plane and exchanging the roles of the two probes. Its directed saturated tangent and its normalized axial direction both reverse, so the coefficient of the linear tilt term is the same. Its complementary transverse direction stays fixed, which reflects the permissible axial interval. Therefore pairing $(x,y)$ at the positive contact and $(-x,-y)$ at the negative contact makes the larger linear contribution nonnegative. Taking the worst pair gives the same lower bound on the loss as at zero tilt. Fixed frames attain the resulting coefficient.

### Minimizing over the laboratory complement {#ou-fiber-transverse-quadratic-tilt}

In the same-line family put $d=2\alpha$, so that the normalized objective is $\max_{0\le y\le1/c}y(U-r y)$. The budget $U$ is $(1+as)/c$ when $c-s\ge a$, $(1-ac)/s$ when $c-s\le a$ and $(c+s)a\le1$, and $(1-as)/c$ when $(c+s)a\ge1$. The first region gives $U\ge1$, so its best value is at $\theta=0$.

For $r>0$, in the second and third regions the unconstrained quadratic maximum $U^2/(4r)$ decreases as $U$ decreases. In the second region $c\ge a$ because reaching $c=a$ for $a>1/\sqrt2$ would already give $a(c+s)\ge1$. In the third region $a\ge1/\sqrt2\ge s$. The derivatives of the two budget formulas then give the stated decrease. For the endpoint value $U/c-r/c^2$, put $z=\tan\theta$. The derivative in the second region has the sign of $z^2-1+a/\sqrt{1+z^2}-2r z^3$. The bounds $a/\sqrt{1+z^2}\le1/(1+z)$ and $r\ge\sqrt{2z}/(1+z)$ make this nonpositive. In the third region the derivative with respect to $s$ has numerator $-a(1+s^2)+2s(1-r)\le-a(1-s)^2$. Hence it suffices to compare $\theta=0,\pi/4$. The frames tie at $a=\sqrt2-1$, where $U(\pi/4)=1$. Comparing with the different-line coefficient gives a tie at $a=(\sqrt2-1)/2$ from $1=4a(1+a)$.

For $r=-b<0$ the optimizing $y$ is $1/c$. Since $U\ge(1-as)/c\ge b$, the same-line value is at least $2b$. The different-line value is already better for $b\ge1/(2\sqrt2)$. For the remaining $b$, the second region ends before $z=1/5$, and its derivative is negative since $z(z+z^2-1)/(1+z)+2b z^3<0$ there. The third region begins at $s<1/5$, where $(1+b-as)/(1-s^2)$ is less than $1+b$ and still decreasing. Its minimum occurs at $s=1/\sqrt2$ up to $b=1/17$. Beyond that value it occurs at the smaller root of $a s^2-2(1+b)s+a=0$. The resulting value meets the different-line value $1/(4b)$ at $b_0$. This yields the listed phases of the optimum.

### What the native gate alphabet preserves {#ou-fiber-transverse-native-mixtures}

The native bilateral words in Quantum Geometry §38.18 act by $q\mapsto Lq\bar R$ with Hurwitz unit factors. The common left factor can be absorbed into the laboratory frame. Each right factor sends the Hopf axis to a signed coordinate axis, so the available transverse directions are $\pm j,\pm k$. A mean of tags independent of the rotor, with a common left factor and a transverse mean direction, is $v=u j+w k$ with $|u|+|w|\le1$. For every pair of candidate rotations and every fixed laboratory coordinate, the absolute report difference on $v$ is bounded by the larger absolute report difference on $j,k$. The two unmixed axes are themselves admissible, so the optimum over fixed mixtures equals that for the two unmixed axes at every gap. [Native gate addresses](https://github.com/the-omega-institute/trureturing-books/blob/main/books/quantum-geometry/en/ch38-s18-taiji-clifford-hopf-and-sixty-four-hexagram-fractran-gates.md#sec-ch38-18-4)

The two native axes have best first-order coefficient $\cos(\operatorname{dist}(2\alpha,(\pi/2)\mathbb Z)/2)$ relative to $2\sin t$. At a generic angle this gives a first-order deficit, while freely calibrated transverse probes have the quadratic deficit above. The calibrated same-clock comparison in §38.18 uses classical RH for the unit Cayley radius. The deficit calculation applies to its two rotation-angle candidate sets once their observation geometry is specified. [Native frame calculation](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7297632925)

## What do three circuits with separate leg timings recover? {#ou-fiber-clock-local-metric}

Three circuits with separate leg timings supply the six directional readings needed to recover the local timing metric. [Calculation and conditioning](appendix-a-two-shape-tangent-clocks.md#ou-three-circuit-metric-recovery)

## Calibrating the fixed-lag comparison with two native rays {#ou-fiber-clock-affine-references}

For the derivation and calibration bounds, see [Calibrating the fixed-lag comparison with two native rays](appendix-a-two-shape-tangent-clocks.md#ou-fiber-clock-affine-references-calculation).

### Height intervals with imperfect reference rays {#ou-fiber-reference-errors}

For the derivation and calibration bounds, see [Height intervals with imperfect reference rays](appendix-a-two-shape-tangent-clocks.md#ou-fiber-reference-errors-calculation).

### When the two reference rays rotate together {#ou-fiber-common-reference-rotation}

For the derivation and calibration bounds, see [When the two reference rays rotate together](appendix-a-two-shape-tangent-clocks.md#ou-fiber-common-reference-rotation-calculation).

## Native Hopf phases and signed gate readouts

- <a id="ou-fiber-clock-connection-alias"></a>[Which fiber timings survive a change of horizontal connection?](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-clock-connection-alias)

## The six exact arithmetic states of the native and half-beat words {#ou-fiber-six-state-native-continuation}

`ARGUED` Extend the 64 bilateral native letters by the rational left and right half-beat multipliers $1+i$ and $1+j$, and their rational inverses. The two sheets are indexed by $s=v_2(N(q))\bmod2$ for a nonzero rational quaternion $q$, where $N(q)=q\cdot q$. Scale the representative by a power of two to make its norm valuation exactly $s$. The remaining odd clearing denominator $D$ is irrelevant to the residue and can be any positive odd integer for which the following coordinates are integral. On sheet zero write $2Dq=B(X)$, and on sheet one write $2Dq=(1+i)B(X)$, with

$$
B(a,b,c,d)=(2a+d,2b+d,2c+d,d),\qquad X=(a,b,c,d)\in\mathbb Z^4.
$$

To justify this chart, express the normalized quaternion with a primitive integral numerator over a denominator $2^j D$. According as one, two, three or four numerator coordinates are odd, its norm valuation is $0,1,0,2$ respectively by squares modulo eight. Thus on sheet zero it has either an odd-norm integral numerator over an odd denominator, or four odd half-integral coordinates over an odd denominator. On sheet one it has two odd integral coordinates over an odd denominator. In the second case multiplication by the conjugate of $1+i$ gives four coordinates of common parity in the doubled chart. The displayed $B$ is the exact common-parity coordinate chart in both cases. Its inverse uses $d=B_z$ and the three even differences $(B_l-d)/2$.

The norm of $B(X)/2$ is $a^2+b^2+c^2+d(a+b+c)+d^2$. Modulo two this is $r+rd+d$ with $r=a+b+c\pmod2$. It is odd exactly when $(r,d\bmod2)\ne(0,0)$. Label the three possibilities $(1,0),(0,1),(1,1)$ by $k=0,1,2$ respectively. Odd rescaling acts trivially on these residues, so $(s,k)$ is intrinsic to the rational ray. Equivalently it records the integral or two strict half-integral Hurwitz residue classes after removing the sheet-one factor $1+i$.

For a native letter $q\mapsto a q\bar b$, let $A,B\in\{1,-1\}\subset\mathbb Z/3$ be the products of the three signs of the respective doubled trigrams $(1,\pm1,\pm1,\pm1)$. The exact continuation rule is

| Letter | Output from $(s,k)$ |
|:--|:--|
| native $(a,b)$ | $(s,k+(-1)^s A-B)$ |
| left multiplication by $1+i$ | $(1-s,k)$ |
| left multiplication by $1+j$ | $(1-s,k+(-1)^s)$ |
| right multiplication by $1+i$ | $(1-s,-k)$ |
| right multiplication by $1+j$ | $(1-s,1-k)$ |

All second coordinates are modulo three; inverse letters use inverse permutations. The normalized connector factor divides by two exactly when the source sheet is one. An inverse literal connector also has its original denominator two, which must be tracked separately in literal execution.

`CERT` The arbitrary-input rule has a finite integer certificate. Define $Q_0(X)=B(X),Q_1(X)=(1+i)B(X)$. The numerator matrix $M$ of a native letter is $Y\mapsto(2a)Y\overline{2b}$ with cleared denominator $E=4$, and for a connector it is the specified left or right integer multiplication with $E=2^s$. For each letter and source sheet, on each coordinate basis vector $e_l$ divide the integer output into the target chart and verify $M Q_s(e_l)=E Q_{s'}(v_l)$. The four decoded column vectors define the integer-linear map $C$ and hence the equality for every integer $X$. The kernel of the residue $(a+b+c,d)\bmod2$ is generated by $e_0+e_1,e_0+e_2$ and twice all integer vectors. Testing the two generators and the three residue representatives $(1,0,0,0),(0,0,0,1),(-1,0,0,1)$ proves the stated output rule for arbitrary $X$. Exact replay with all 64 native addresses and the eight forward/inverse connectors on both sheets gives 576 column identities, 288 kernel checks and 432 representative checks. These are finite cleared integer equalities and residue comparisons. The arbitrary word theorem then follows by induction on letters.

More explicitly, write $P$ for the unreduced integer output numerator on a prefix containing $n$ native letters and $m$ connectors of either direction, starting from $Q_s(X)$. Let $s'=(s+m)\bmod2$, $e=\lfloor(s+m)/2\rfloor$. The repeated chart identity gives $P=4^n2^e Q_{s'}(X')$. Set $T=P$ on sheet zero and $T=\overline{(1+i)}P$ on sheet one, and $L=4^n2^{e+s'}$. Then $T=L B(X')$. All its coordinates are zero modulo $2L$ for $k'=0$ and all are $L$ modulo $2L$ for $k'=1,2$. In the latter two cases their sum is respectively zero or $2L$ modulo $4L$. This recovers the exact residue of every prefix without a real normalization.

The six states are minimal for predicting the normalized residue test $k=0$ under all native continuations. Integer inputs $Q_s(R_k)$ for the six representatives in order $(0,0),(0,1),(0,2),(1,0),(1,1),(1,2)$ give the actual vectors $(2,0,0,0),(1,1,1,1),(-1,1,1,1),(2,2,0,0),(0,2,0,2),(-2,0,0,2)$. Test after each single address in order $(2,1,14,7)$. Their four-bit signatures are $0110,1000,0001,1001,0100,0010$, all distinct. Hence no smaller deterministic quotient can predict all of those tests. In particular addresses 1 and 30030 have identical shift on sheet zero but different shifts on sheet one. The same two native operations after a left $1+i$ connector on input $1$ produce respectively $1+k$ and $1+j$, which a subsequent native residue test distinguishes.

The four native shift pairs on the two sheets are $(0,\pm1),(\pm1,0)$, each from sixteen addresses. Thus the native words generate independent $C_3$ translations on the two sheets. The left $1+i$ connector swaps sheets, so the left-extended permutation group has order 18, isomorphic to $S_3\times C_3$. The right $1+i$ connector swaps sheets and negates the residue. The two commuting involutions act on the independent translation coordinates $(A,B)$ by separate signs, giving the group $S_3\times S_3$ of order 36. This is the exact arithmetic quotient of the corresponding $S_4\times S_4$ projective connector action (kernel the two Klein-four subgroups). Adding the half-beat diamond Householder yields the group of order 72 preserving or exchanging the two triples. These actions refer to specified normalized projective residues.

**Literal integer prefixes also read scale.** On a nonzero fixed rational lift keep $h=v_2(N(q))$ itself. Each forward connector increments $h$ and each inverse decrements it, while native letters preserve it. Membership of all coordinates in the dyadic rationals is invariant under these invertible dyadic matrices. If some coordinate has an odd denominator in lowest terms, every literal integer guard fails. For a dyadic input the endpoint is integral exactly when $h>0$, or $h=0$ and $k=0$, by the primitive norm chart above. Apply this to every prefix, including the initial state, to decide literal all-prefix execution. With forward and inverse connectors this height together with $k$ is necessary for arbitrary endpoint continuation: adjust two equal-height states to height zero by copies of the $1+i$ connector or its inverse (preserving $k$), then use a native shift to send just one residue to zero. For unequal heights adjust the larger to zero and the smaller becomes negative. Thus the finite projective quotient and raw integrality are linked by an exact computable scale counter. The word of four left $1+i$ connectors is $-4I$ and has identity ray action. Appending the inverse connector to input $1$ then gives $-2+2i$, whereas appending it to the empty word gives $(1-i)/2$. Only the former passes the integer guard. The 64-gate word algebra therefore retains additional arithmetic data when actual integer prefixes are part of the physical execution.

- <a id="ou-fiber-phase-native-word-readouts"></a>[Approximating a continuous fiber phase with native words](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-phase-native-word-readouts)
- <a id="ou-fiber-phase-hopf-direction-errors"></a>[Approximating a fiber phase with native words under Hopf observation](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-phase-hopf-direction-errors)
- <a id="ou-fiber-real-spinor-ray-calibration"></a>[Calibration on real spinor rays](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-real-spinor-ray-calibration)
- <a id="ou-fiber-hidden-native-phase"></a>[Recovering a relative phase through a hidden native word](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-hidden-native-phase)
- <a id="ou-same-clock-prime-gate-pairings"></a>[A smoothed prime-power window for a same-clock gate comparison](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-same-clock-prime-gate-pairings)
- <a id="ou-native-continuations-shared-ordinate"></a>[Two continuation readings with a shared ordinate](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-native-continuations-shared-ordinate)
- <a name="thm-ou-native-adaptive-quarter-readout"></a>[Four adaptive quadrature readings identify an oriented rotation](appendix-a-hopf-phase-and-signed-readouts.md#thm-ou-native-adaptive-quarter-readout)

## Raw-clock histories of the same native process {#ou-native-clock-history-identification}

`ARGUED` Under the observation contract for the [persistent native kernel and posterior](appendix-h-native-reflection-and-elapsed-time.md#ou-native-persistent-posterior-detail), a finite record, an exact population law and an infinite history have different identifying power. Use the same $G$-orbit $O$, finite duration set $T_O$, original address multiplicities $c_O(t)$, positive weights and fixed effective mark $z=\kappa\lambda$. Record complete rays and individual raw clocks, without preparing the same geometric point afresh or resampling the mark. The [complete classification and invariance](ch03-s04-s05-integer-squares-and-spinor-reconstruction.md#ou-native-mark-erasure) of $\mathcal E$ determine every strictness condition below.

**A finite legal record never determines the mark.** At every finite supported mark, every original legal edge has strictly positive probability. Each finite legal record therefore has positive likelihood at every supported mark, giving $\pi_n(\lambda)>0$. With at least two marks, this refutes the assertion that every finite exact ray/raw-clock record uniquely determines its persistent ordinate. Even if an observer chooses when to stop from the observed history, a finite stopping prefix has positive probability under other marks and triggers the same stopping decision. Conditional on the initial ray, the countably many finite stopping prefixes thus cannot give a zero-error mark certificate. Single-step conditional distributions may nevertheless differ: statistical identifiability does not identify a parameter from a finite random realization.

**An exact conditional population law identifies the effective mark.** On a nonexceptional orbit choose distinct durations $t_1,t_2$ and put $b_j=c_O(t_j)w(e^{-t_j})$. If the exact conditional duration probabilities $f_j=f_{O,z}(t_j)$ for one fixed mark are known, then

$$
z=\frac{\log(f_1b_2/(f_2b_1))}{t_2-t_1}.
$$

This inverts the probability ratio of the original finite exponential family. For individual address probabilities omit $c_O$; for successor-ray probabilities use their address multiplicities. Known $\kappa$ then gives $\lambda$ by division. A population row already mixed over hidden marks of different paths is not the conditional row of an individual path and does not assign that path's realized mark. On $\mathcal E$ every future law is mark-independent, so even exact population knowledge cannot distinguish the marks.

**Infinite raw clocks identify the mark almost surely.** On one fixed nonexceptional orbit put

$$
m_O(z)=\sum_{t\in T_O}t f_{O,z}(t)=-\frac{d}{dz}\log D_O(z).
$$

Direct differentiation of the finite sum gives $m_O'(z)=-\operatorname{Var}_{O,z}(\tau)<0$. Thus $m_O$ is continuous and strictly decreasing. The conjugation symmetry already proved says that the next duration has the same $f_{O,z}$ law given the entire past and mark. Iterating conditional probabilities proves conditional IID sampling for every initial point, without irreducibility or recurrence to a state.

To justify the limiting passage explicitly, take bounded independent centered variables $Z_j=\tau_j-m_O(z)$. Independence and zero means give

$$
\mathbb E\left(\sum_{j=1}^n Z_j\right)^4
=n\mathbb EZ_1^4+3n(n-1)(\mathbb EZ_1^2)^2=O(n^2).
$$

For each fixed $\varepsilon>0$, the fourth-moment Markov inequality makes $\sum_n\Pr(|S_n/n-m_O(z)|>\varepsilon)<\infty$. The probability that any of these events occurs after $N$ is bounded by the corresponding tail sum. Sending $N\to\infty$ excludes infinitely many occurrences. Taking all positive rational $\varepsilon$ simultaneously yields

$$
S_n/n\longrightarrow m_O(z)\quad\text{almost surely}.
$$

Strict monotonicity recovers the unique $z$ and, with known gain, the same persistent $\lambda$. The proof applies separately to every finite supported mark; summing under the original countable prior retains probability one. Infinite history laws for different marks are mutually singular through their different limiting means, although all finite history laws have common support. This is not a claim for every legal infinite word. For example, choose a legal edge on a nonexceptional orbit and alternate its gate and inverse forever. Every finite prefix has positive likelihood at every mark, but the infinite word has probability zero at each mark. Each selected address has probability below one, so probabilities of the repeated prefixes tend to zero; its constant duration does not represent a typical sample.

The original preparation's exception survives the limiting passage. The Hurwitz orbit has 24 rational unit points and minimum height one, hence original mass $24/Z$. On this event every history, however long, is independent of the mark and the posterior stays $p$. Thus unconditional almost-sure recovery under the full rational height preparation is false; the complement on which the almost-sure identification conclusion applies has mass $1-24/Z$. Under the separately specified real Haar preparation the finite set $\mathcal E$ is null, giving the corresponding almost-sure recovery. On each fixed orbit $\min T_O>0$, so infinitely many instructions consume unbounded accumulated raw time. No infinite observation in finite physical time follows.

**Scope of finite-time and stability guarantees.** Let $t_*=\min T_O$, let $\Delta>0$ be the gap to the next duration, and put

$$
B_t=c_O(t)w(e^{-t}),\qquad C_O=\frac{\sum_{t>t_*}B_t}{B_{t_*}}.
$$

The original normalizer gives $\epsilon_z:=\Pr_z(\tau>t_*)\le C_Oe^{-z\Delta}$. Conditional on choosing a minimum-duration address at any state, all such addresses have equal weight, so their selection is uniform and independent of $z$. Couple the original path step by step to this limiting choice. The total-variation distance between the full addressed/ray path laws of length $n$ is at most $n\epsilon_z$. Two marks therefore have path laws at distance at most $n(\epsilon_z+\epsilon_{z'})$. The complete actual zero support is unbounded. For every fixed $n$, two distinct sufficiently high marks consequently have arbitrarily close laws, and optimal equal-prior binary testing success $(1+\mathrm{TV})/2$ approaches $1/2$. No fixed finite sample size gives a uniform nonzero testing advantage over all marks. A fixed raw-clock budget $T$ records at most $\lfloor T/t_*\rfloor+1$ completed or budget-crossing instructions. A budget-stopped record is a function of that finite prefix, so the same obstruction excludes a uniform finite raw-clock budget across the spectrum. The limiting choice serves as a comparison and does not replace the original process at any finite mark.

On a declared compact parameter interval $I\subset(0,\infty)$, continuous positive variance gives $c_I=\min_{z\in I}\operatorname{Var}_{O,z}(\tau)>0$. Put $R=\max T_O-\min T_O$. Taking expectations in $(\tau-\min T_O)(\max T_O-\tau)\ge0$ gives $\operatorname{Var}(\tau)\le(m_O(z)-\min T_O)(\max T_O-m_O(z))\le R^2/4$. Conditional independence then yields, for every $\varepsilon>0$,

$$
\Pr_z\big(|S_n/n-m_O(z)|\ge\varepsilon\big)
\le\frac{R^2}{4n\varepsilon^2}.
$$

If one additionally assumes error at most $\delta$ in each reported duration, the sample-mean error increases to at most $\varepsilon+\delta$. Project the reported mean onto $m_O(I)$ and invert. The mean value theorem bounds the $z$ error by $(\varepsilon+\delta)/c_I$, and the $\lambda$ error by this quantity divided by known $\kappa$. These bounds require true $z\in I$, calibrated relative weights and the declared duration-error contract. They do not control noisy ray reconstruction near guard boundaries. Variance tends to zero as $z\to\infty$, so this inverse bound has no uniform positive variance floor across the full spectrum.

<a id="ou-native-censored-epoch-filter"></a>

**Age censoring of an unfinished instruction.** [The complete filter and identification argument](appendix-h-native-reflection-and-elapsed-time.md#ou-native-censored-epoch-filter-detail)
extends the epoch posterior above to source-holding cuts, distinguishing observed age,
hidden stationary age, finite records and unbounded elapsed time.

Raw-clock histories concern the persistent spectral mark along one random path. The next experiment uses fresh copies of one calibrated input and known continuations to identify an unknown gate action.

<a id="ou-fiber-timed-native-corner-probe"></a>[Shutter timing for one intermediate Hopf reading](appendix-a-native-gate-calibration-and-clocks.md#ou-native-path-shutter-corner-probe).

<a id="ou-four-projective-continuation-readings"></a>[Identifying a gate action from four scalar readings](ch03-s04-s08-ray-catalogues-and-mirror-contrast.md#mirror-four-projective-continuation-readings).

## How do three native right-corner phases determine one Hopf axis? {#ou-fiber-three-scale-corner-axis}

`MODEL` Use the same oriented unit axis $n$ in three independently prepared trials, with common quaternion coordinates $i,j,k$ fixed by left translation and a consistent phase sign. Give both legs of the right corner length $h$, $2h$ and $3h$ in the three respective trials. Start each trial at $q_t=(1+ti+tj+t^2k)/(1+t^2)$, where $t$ is the tangent of half that trial's leg length. The word endpoints of $W_i=(1,33)$ and $W_j=(1,65)$ specify the two short arcs. Close them with the reverse of the direct arc specified by $W_k=(1,14)$. Take the connection $\langle q^{-1}dq,n\rangle$. At leg length $s$ the signed phase integral is $J_n(s)=V(s)\cdot n$, where
$$
V(s)=(f-s\cos s,\ f\cos s-s,\ s\sin s),\qquad
f=\frac{\arccos(\cos^2 s)}{\sqrt{1+\cos^2 s}} .
$$
Even if the detector records only the complex phase $e^{-iJ_n}$, all three integrals lie in $(-\pi,\pi)$ for sufficiently small $h$, uniformly over unit axes. The principal argument then recovers the signed value with the specified convention. [Loop, connection and edge calculation](ch03-s04-s03-native-directions-and-loop-calibration.md#ou-native-halfturn-spinor-corner)

`ARGUED` Form the matrix $A_h$ with rows $V(mh)^\mathsf{T}$ for $m=1,2,3$. The three readings are $A_h n$. Write $v_r=(1,2^r,3^r)^\mathsf{T}$. In the orthonormal basis $k,(2i-j)/\sqrt5,(i+2j)/\sqrt5$, the edge formula above gives the three columns
$$
h^2v_2+O(h^4),\qquad
\frac{\sqrt5}{3}h^3v_3+O(h^5),\qquad
-\frac{1}{5\sqrt5}h^5v_5+O(h^7).
$$
Since $v_2\times v_3=(36,-18,4)$ and $(v_2\times v_3)\cdot v_5=432$, the determinant satisfies $|\det A_h|\sim144h^{10}/5$. The cross product of the first two columns has order five, and both other column pairs have higher orders. The operator norm of the second exterior power, the product of the two largest singular values, is therefore asymptotic to $(\sqrt5/3)\|v_2\times v_3\|h^5$. Dividing the absolute determinant by that product gives
$$
\sigma_{\min}(A_h)\sim\frac{216}{5\sqrt{2045}}\,h^5 .
$$

Thus the three readings determine $n$ uniquely for every sufficiently small positive $h$. If the three phase integrals have a joint Euclidean error of at most $\varepsilon$, linear inversion has axis error at most $\varepsilon/\sigma_{\min}(A_h)$. Knowing that the axis has unit length still gives the same worst-case error order. Choose a right singular vector $v$ for the smallest singular value and a unit vector $w$ perpendicular to it. The two unit axes $\sqrt{1-r^2}\,w\pm rv$ have readings exactly $2r\sigma_{\min}(A_h)$ apart. At $r=\min(1,\varepsilon/\sigma_{\min}(A_h))$ both allow the same noisy record, giving every estimator a worst-case error of at least $r$. Uniform recovery as $h\to0$ therefore requires and is ensured by $\varepsilon=o(h^5)$. If only two scales $ah,bh$ are retained, their row cross product has leading term $(\sqrt5/3)a^2b^2(b-a)h^5(i+2j)/\sqrt5$. Thus they are independent for sufficiently small positive $h$. The two unit axes along $V(ah)\times V(bh)$ both give two zero readings. This line tends to the line through $i+2j$ as $h\to0$.

`MODEL` If the base scale has rational $t=\tan(h/2)$ with $0<t<2-\sqrt3$, the three preparations use $t$, $2t/(1-t^2)$ and $(3t-t^3)/(1-3t^2)$, all rational and in $(0,1)$. For example, $t=1/20$ gives $40/399$ and $1199/7940$ for the other two settings. This constructs the three initial states, gate endpoints and their inner products exactly. Each initial state is supplied by the preparation. The phase values come from the chosen connection and the signed readout along the arcs.

### Can squared phases from twelve native loops at one scale determine the axis line? {#ou-fiber-tetrahedral-squared-phase-axis}

`MODEL` Keep the detector axis $n$ fixed and prepare twelve conjugates of the preceding right corner with the same leg length $h$. Address $30030$ cycles $i,j,k$. The words $W_i=(1,33)$ and $W_j=(1,65)$ give half-turns about the corresponding axes and generate the even coordinate sign changes. Write $P$ for one of the twelve resulting rotations. For the chosen native conjugation $q\mapsto u q\bar u$, prepare the conjugated initial state and word endpoints and traverse the conjugated short arcs. Conjugation is an isometry, so it preserves leg lengths, endpoint overlaps and logarithmic times. It sends $q^{-1}dq$ to $u(q^{-1}dq)\bar u$, so the loop integral vector becomes $PV(h)$. Rational initial coordinates give rational conjugated endpoints. The experiment rotates each loop with the detector calibration held fixed across trials. Rotating the detector axis along with the loop would preserve every inner product. [Native conjugations and edge convention](ch03-s04-s03-native-directions-and-loop-calibration.md#ou-native-halfturn-spinor-corner)

Suppose the detector reports the square of the real phase integral, $y_P=(n\cdot PV)^2$, where $V=(a,b,c)=V(h)$. A calibrated cosine detector also yields this reading at small phase. With $x=J^2$, the response $2(1-\cos J)=2(1-\cos\sqrt{x})=x+O(x^2)$ has a smooth inverse near zero. These readings require the specified detector response. [Frame readout with seven fixed rays](ch03-s04-s06-periodic-probes-and-rotation-axes.md#periodic-ou-periodic-so3-extension)

`ARGUED` Give symmetric matrices the Frobenius norm and the twelve raw readings the Euclidean norm. Set $(\mathcal L_h D)_P=(PV)^\mathsf T D(PV)$. For each cyclic permutation, averaging over its four even sign changes applies one cyclic permutation of $(a^2,b^2,c^2)$ to the diagonal of $D$. If $C$ has these three rows, the map from the diagonal to all twelve readings has the singular values of $2C$. Since $a\sim2h^3/3$, $b\sim-h^3/3$ and $c\sim h^2$, the matrix $C/h^4$ tends to a permutation matrix. All three singular values of the diagonal map are therefore asymptotic to $2h^4$.

Across each group of four readings, the sign functions of the three cross terms are orthogonal to each other and to the constant. Write $E_{ij}$ for a matrix unit. Each off-diagonal basis direction $(E_{ij}+E_{ji})/\sqrt2$ has coefficient $\sqrt2(PV)_i(PV)_j$. Summing its square over the twelve readings gives each of the three off-diagonal columns the same length
$$
\lambda_h=\sqrt{8(a^2b^2+b^2c^2+c^2a^2)}
\sim \frac{2\sqrt{10}}{3}\,h^5 .
$$
These three columns are mutually orthogonal and orthogonal to all diagonal columns. For every sufficiently small $h>0$, the least singular value is therefore exactly $\lambda_h$. The twelve readings determine $nn^\mathsf T$. Its two signed unit representatives give identical data.

Actual axis lines attain this weakest gain. The lines through $(i+j)/\sqrt2$ and $(i-j)/\sqrt2$ have a purely off-diagonal projector difference of Frobenius length $\sqrt2$. Their readings are exactly $\sqrt2\lambda_h$ apart. More generally, the lines through $\cos\beta\,i\pm\sin\beta\,j$ have projector distance $\sqrt2|\sin(2\beta)|$ and reading distance exactly $\lambda_h$ times this value. At total measurement error at most $\varepsilon$, linear inversion estimates the projector with error at most $\varepsilon/\lambda_h$. Any two lines with reading distance at most $2\varepsilon$ allow the same midpoint record. Uniform recovery of the axis line as $h\to0$ is therefore possible precisely when $\varepsilon=o(h^5)$. This bound concerns absolute squared-phase errors on the twelve shrinking loops.

- <a id="ou-fiber-clock-signed-score-interval"></a>[How much uncertainty does one Hopf direction leave in a signed comparison?](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-clock-signed-score-interval)
- <a id="ou-hopf-radius-camera"></a>[Reading a radius from one Hopf direction](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-hopf-radius-camera)
- <a id="ou-bilateral-gate-continuation-fibers"></a>[Which seeds let a bilateral gate continue along the same oriented great circle?](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-bilateral-gate-continuation-fibers)
- <a id="ou-log-hopf-stationary-laws"></a>[Finite stationary laws for a logarithmic Hopf step](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-log-hopf-stationary-laws)
- <a id="ou-anonymous-gate-turn-spectrum"></a>[Which rotation can be recovered after the gate addresses are erased?](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-anonymous-gate-turn-spectrum)
- <a id="ou-fiber-scalar-triad"></a>[Can dot products from several axes recover the sign?](appendix-a-hopf-phase-and-signed-readouts.md#phase-ou-fiber-scalar-triad)

## A common-clock interval with finite fiber slew {#ou-fiber-clock-finite-slew}

**MODEL falsifiable claim.** Fix the zero-$\pi$ S arc of §38.18.2 at the $R=1$ calibration. Parameterize both paths by common planar arclength $s\in[0,L]$ with $L=\pi$. The outer path has $|z|=1$, the inner path has $|z|=|\cos s|$, both use the same planar speed $v$, the S path stays horizontal, and the outer path adds right phase $\chi$ relative to its horizontal lift and uses $x(s)=-bv\,\chi'(s)\ge0$ to supply net fiber phase $-\pi/2$. Put $\beta=av\in(0,1)$, $A=\sqrt{1-\beta^2/4}$, $\mu=\beta(b/a)/2$, and
$$
m=\frac1L\int_0^L\sqrt{1-\frac{\beta^2}{(1+\cos^2s)^2}}\,ds .
$$
Require $x$ to vanish at both endpoints and take values in $[0,U]$ with $U<A$. Nonnegativity makes the compensating phase monotone. The speed profile $x$ is $\lambda$-Lipschitz. In the range
$$
0<\mu<\frac{\lambda L}{4},\qquad
p_-:=\sqrt{\lambda L\mu}\le U,\qquad
p_+:=\frac{\lambda L-\sqrt{(\lambda L)^2-4\lambda L\mu}}2\le U,
$$
let $f(x)=\sqrt{A^2-x^2}$ and
$$
F(x)=\frac12\left(xf(x)+A^2\arcsin\frac{x}{A}\right).
$$
Then the dimensionless terminal clock ratio $\tau(T)/T=L^{-1}\int_0^L f(x(s))\,ds$ of all admissible outer paths fills exactly the closed interval $[m_-,m_+]$, where
$$
m_+=\frac{2F(p_+)/\lambda+(L-2p_+/\lambda)f(p_+)}L,\qquad
m_- =\frac{2F(p_-)/\lambda+(L-2p_-/\lambda)A}L .
$$
The two paths can therefore have the same terminal clock reading exactly when $m\in[m_-,m_+]$. If the speed cap $U$ and mean $\mu$ are retained but the slope and endpoint constraints are removed, measurable profiles fill $[A+(\mu/U)(f(U)-A),f(\mu)]$. The chord of $f$ between $0$ and $U$ gives the lower bound, attained by spending a fraction $\mu/U$ at $U$ and the rest at zero. The constant profile attains the upper bound by concavity. Interpolating these two profiles preserves their mean and attains every value in between.

**Proof.** Write $\int_0^Lx=L\mu$. Under the endpoint and slope constraints, the flattest admissible profile is
$x_+(s)=\min(p_+,\lambda s,\lambda(L-s))$, whose area is $p_+L-p_+^2/\lambda=L\mu$. The most concentrated admissible profile is
$x_-(s)=\max(0,p_--\lambda|s-L/2|)$, whose area is $p_-^2/\lambda=L\mu$. Strict concavity of $f$ and layer-cake rearrangement, or successive two-level exchanges, place every admissible profile between these two profiles in convex order. Hence $x_-$ gives the lower integral bound and $x_+$ the upper bound. Direct integration gives $\int f=F/\lambda$ on each ramp and yields the displayed formulas. Convex combinations of the two profiles preserve the endpoints, mean, range, and Lipschitz bound. Their integrals vary continuously, so every intermediate value is attained. The action class here is the fixed monotone $U(1)_i$ compensation class. Allowing reverse fiber motion or changing endpoint speeds requires a new interval calculation.

**Independent replay.** Take $\beta=3/5$ and $b/a=1$, hence $\mu=3/10$, and choose $U=3/4$, $\lambda=1/2$. With $z=\tan(s/2)$ the integrand for $m$ becomes a decreasing rationally weighted integral on $[0,1]$. Four thousand ninety-six equal rational rectangles with outward-rounded square roots give
$$
0.897787532716<m<0.898099287069 .
$$
Here $A=0.953939201417$, $p_+=0.403807575162$, and $p_-=0.686468424648$, while the formula gives
$$
[m_-,m_+]=[0.874977035601,0.895297569688].
$$
Thus finite slew with zero endpoint fiber speed cannot match the clocks. With the same cap $U=3/4$ and measurable compensation, the baseline endpoints are approximately $0.808160043301$ and $0.905538513814$. The bound on $m$ lies strictly inside this interval. The half-sum of the two extremal speed profiles has exact mean $3/10$. Sampling its clock integrand at $s_k=(k+1/2)L/65536$, $0\le k<65536$, gives a midpoint average of approximately $0.887926308955$. RH enters only through the frozen Chapter 3 declaration D5/S3/Zeros/GRH.riemannHypothesis, which supplies $\rho=1/2+i\gamma$ and therefore $|(\rho-1)/\rho|=1$. It retains the Cayley radius and discards height, multiplicity, and spectral weights. No prime count, smoothing, or zero-side error term is used.

## Distinguishing the equal-clock S-arc and semicircle by their base tracks {#ou-s-arc-ordered-hopf-tracks}

The preceding section asks when the outer route can match the terminal proper time and fiber phase. Now let the instrument report oriented positions throughout the trip on the Hopf base sphere. Use the symmetric S-arc and upper outer semicircle of §38.18.2 of *Geometric Intuition of Quantum Computing*. The two inner semicircles each have radius $1/2$. The outer semicircle has radius $1$, and both routes have planar arclength $s\in[0,\pi]$. The Cayley calibration gives this same radius. For a nontrivial zero $\rho$, [@thm-ou-ch03-imported-rh] gives $\Re\rho=1/2$, so $|\rho-1|^2-|\rho|^2=1-2\Re\rho=0$ and $R=|(\rho-1)/\rho|=1$. The track calculation uses this radius alone and discards the zero ordinate, multiplicity, and spectral weight.

`MODEL` Use the Berger metric $g_{a,b}$ above, the standard connection $\alpha_q(\dot q)=\langle\dot q,qi\rangle$, and the spacetime metric $-dt^2+g_{a,b}$ with the speed of light set to one. Both routes leave the same signed spinor at the same constant planar speed $v>0$. The endpoint record includes coordinate time $t=s/v$, the proper-time history $\tau(t)$, the oriented base endpoints, and the phase relative to a common terminal fiber reference. The signed phase is read modulo $2\pi$ and the projective phase modulo $\pi$. The full record also includes $H(q(t))=qi\bar q$.

Here $\mathrm{Sp}(1)$ carries the heap $[x,y,z]=xy^{-1}z$ and the comparison $\kappa(x,y)=(1+\langle x,y\rangle)/2$. Unit multiplication on either side preserves the inner product. The Gram quadratic form for real coefficients $c_j$ is $((\sum_j c_j)^2+\|\sum_j c_j q_j\|^2)/2$. The comparison is one on equal spinors and zero at antipodes. Rational unit spinors give rational comparisons, while the continuous metric, connection, and time unit are model inputs. The heap preserves multiplication order, for example $[i,1,j]=k$ and $[j,1,i]=-k$.

A common change of frame $q\mapsto gq\bar u$ with $g\in\mathrm{Sp}(1)$ and $u\in U(1)_i$ preserves the metric and connection and induces one $\mathrm{SO}(3)$ rotation on the base. A bilateral gate $q\mapsto Lq\bar R$ preserves the oriented fiber axis if and only if $\bar R i R=i$. If the probe axis is carried along by the right spinor, the base readings still undergo just the common left rotation. Once the start and finish are aligned at $-e_x$ and $e_x$, the remaining calibration is a single rotation about the $x$ axis. A right fiber phase can vary along the route without affecting the recorded position, since $H(qe^{i\chi})=H(q)$.

**Constructing lifts with matching clocks (derivation within the model).** The section $q=(1+jz)/\sqrt{1+|z|^2}$ gives the connection form $\operatorname{Im}(\bar z\,dz)/(1+|z|^2)$. Its integrals cancel on the two halves of the S-arc. The outer semicircle's polar angle decreases from $\pi$ to $0$, giving integral $-\pi/2$. With horizontal lifts from a common start, the S endpoint is therefore the outer endpoint multiplied on the right by $-i$. The spinors of §38.18.4 satisfy $g_2g_1=i$, so right multiplication by $\bar g_1$ and then $\bar g_2$ realizes this terminal correction.

To match proper time throughout the trip, put $\beta=av\in(0,1)$ and keep the S lift horizontal. The horizontal line element $a|dz|/(1+|z|^2)$ gives it a speed of $\beta/(1+\cos^2s)$, and the outer lift has horizontal speed $\beta/2$. Add a right phase $\chi(0)=0$ to the outer lift with

$$
h(s)=\sqrt{(1+\cos^2s)^{-2}-1/4},\qquad
\chi'(s)=-\frac ab h(s),\qquad
\frac ba=\frac2\pi\int_0^\pi h(s)\,ds .
$$

The magnitude of the outer vertical speed is $bv|\chi'|=\beta h(s)$. The squared spatial speeds agree pointwise and are below one. Integrating $d\tau=\sqrt{1-\|\dot q\|_{g_{a,b}}^2}\,dt$ gives the same proper-time history, while integrating $\chi'$ gives $\chi(\pi)=-\pi/2$, so the signed endpoints also agree. This construction sets the ratio $b/a$ and uses continuous fiber control.

**Sharp gap for order-preserving matching (`ARGUED`).** Measure Euclidean chords on the unit base sphere. For each permitted rotation and matching, take the largest chord between matched positions, then minimize that maximum. Keeping the clock pairs equal values of $s$. Keeping only the order of positions allows any continuous, strictly increasing map $\theta(s)$ fixing the endpoints of the interval. The latter minimum also bounds the equal-clock comparison from below. The lower bound holds for arbitrary pairings of points, so allowing weakly monotone matchings gives the same optimum.

In base coordinates $(-k,-j,i)$, direct quaternion conjugation gives $H(q)=N(z)=(2\Re z,2\Im z,1-|z|^2)/(1+|z|^2)$. The outer chart curve is $z_O(s)=-\cos s+i\sin s$, whose projection is a great semicircle. After alignment it is $C_w(\theta)=-\cos\theta\,e_x+\sin\theta\,w$ with unit $w=(0,w_y,w_z)$ and $\theta\in[0,\pi]$. On the first half of the S-arc take $z_S(s)=-\cos^2s+i\sin s\cos s$. The other half follows from $z_S(\pi-s)=-z_S(s)$. Setting $u=\cos^2s$ gives the base point

$$
P(s)=(X,Y,Z)=\frac{(\mp 2u,\ \pm 2\sqrt{u(1-u)},\ 1-u)}{1+u},
$$

where the upper signs are before the join and the lower signs after it. At the join $u=0$ gives $(0,0,1)$. At the two sites with $u=1/3$ the points are $(\mp1/2,\pm1/\sqrt2,1/2)$.

Write the unit normal to the plane of the outer route as $n=(0,n_y,n_z)$. With $\eta=|n_z|$, the largest absolute normal component among these three points is

$$
\max\left\{\eta,\frac{\sqrt{1-\eta^2}}{\sqrt2}+\frac{\eta}{2}\right\}.
$$

For $\eta>1/\sqrt2$ the first term exceeds $1/\sqrt2$. On $[0,1/\sqrt2]$ the second term is concave and has endpoint values $1/\sqrt2$ and $1/2+1/(2\sqrt2)$, so it reaches the lower bound $1/\sqrt2$ only at $\eta=0$. For a probe point $P$ attaining the largest normal component, every $\theta$ gives $P\cdot C_w(\theta)\le\sqrt{1-(P\cdot n)^2}\le1/\sqrt2$. Even with independent choices of the three outer times, at least one pair has chord distance at least $d_*=\sqrt{2-\sqrt2}$.

Take $w=e_z$. Orthogonally projecting $P(s)$ onto the $xz$ plane and normalizing gives the nearest outer point because $Z\ge0$. The projection has length at least $1/\sqrt2$, since

$$
\frac12-Y^2=\frac{(1-3u)^2}{2(1+u)^2}\ge0 .
$$

On the first half $X/Z=-2u/(1-u)$ increases from $-\infty$ to zero, and on the second half $X/Z=2u/(1-u)$ increases from zero to $+\infty$. The nearest-point parameter $\theta$ therefore increases continuously and strictly from $0$ to $\pi$. The largest chord is $d_*$ at $u=1/3$. Strictness of the normal bound forces the optimal plane to be the $xz$ plane. For $w=-e_z$ the nearest outer point to the join is at distance $\sqrt2$, so the optimal oriented semicircle is unique. This uniqueness concerns the base alignment. Quaternion lifts still have a sign and right fiber freedom. A small order-preserving perturbation of the matching away from the maximum error sites can also be optimal. If the left frame may vary along the route, set $\theta(s)=\arccos(-X(s))$ and then rotate about the endpoint axis separately at each point to align the transverse directions. This makes the positions coincide point by point.

**Keeping the common clock (`ARGUED`).** Set $\theta=s$. Pair the comparisons at $s$ and $\pi-s$ and put $Y_+=2\sqrt{u(1-u)}/(1+u)$. The smaller dot product is $2u^{3/2}/(1+u)+\sqrt{1-u}(w_z Z-|w_y|Y_+)$. Since $Z\ge0$, $w=e_z$ maximizes this expression for every pair at once. The smallest possible maximum chord is thus $d_{\rm clock}=\sqrt{2-2F(u_*)}$, where

$$
F(u)=\frac{2u^{3/2}+(1-u)^{3/2}}{1+u},\qquad
F'(u)=\frac{2\sqrt u(3+u)-\sqrt{1-u}(5+u)}{2(1+u)^2}.
$$

For $0<u<1$ the two terms of the difference in the numerator are positive. Comparing their squares gives the sign of $F'$ as the sign of $5u^3+33u^2+51u-25$. This polynomial is strictly increasing on $[0,1]$ and has opposite signs at the endpoints, so its unique interior root $u_*$ minimizes $F$. At $u_*$ one has $Z>0$, so every $w\ne e_z$ strictly lowers the smaller dot product for that pair. The optimal semicircle is unique here too. Already at $u=1/3$, one finds $F(1/3)=(1+\sqrt2)/(2\sqrt3)<1/\sqrt2$, proving $d_{\rm clock}>d_*$. To reproduce the numbers, bisect from rational endpoints $0,1$ until the sign-changing interval has width $2^{-64}$. This gives $u_*\approx0.387391098136$. Substitution in $F$ gives $d_{\rm clock}\approx0.783348633509$, while $d_*\approx0.765366864730$. For a direct check, set $s=\arccos\sqrt{u_*}$, calculate $qi\bar q$, and measure its chord to $C_{e_z}(s)$.

**Independent replay (`NUM`).** Use standard-library Python component quaternion multiplication to evaluate $qi\bar q$ from $q=(1+jz)/\sqrt{1+|z|^2}$. At the two symmetric sites with $u=1/3$, the three coordinate squares are $1/4,1/2,1/4$. Checking the nearest point on each semicircle for 1441 directions gives the minimum over that direction grid $0.765366864730$. Direct nearest-point checks on $2049+2$ ordered positions give the same value. Sixty-four rational bisection steps for the cubic root give $u_*=0.387391098136$ and the synchronized value $0.783348633509$. Adding any right-fiber phase leaves every base position unchanged and the nearest-point parameter strictly increasing. The numerical grids cross-check the values. The global arguments above establish sharpness.

**Position errors and the join (`ARGUED`).** Keep the oriented endpoint axis and base-sphere unit exactly calibrated. If each position report on either route can differ from its ideal value by at most $\epsilon$ in ambient $\mathbb R^3$, each pairwise chord changes by at most $2\epsilon$. Taking a maximum and then minimizing over alignments preserves this bound. For free matching, the three ordered probes already separate the two report classes when $\epsilon<d_*/2$. The threshold for the full synchronized position record is $d_{\rm clock}/2$. At equality the Euclidean midpoints of matched positions in an optimal alignment give a shared report. These midpoints may lie off the sphere.

The normal component and the orthogonal planar projection have operator norm one. On the optimal plane the projected length is at least $1/\sqrt2$, so the derivative of normalization at these projected points has norm at most $\sqrt2$. For error measured directly between signed unit quaternions, expand $H(q)-H(p)=(q-p)i\bar q+pi(\bar q-\bar p)$ to bound the forward gain by two. With $p=1$ and $q=e^{j\theta}$ the chord ratio tends to two as $\theta\to0$. An entire right fiber shares one reading, so the full quaternion distance has no corresponding inverse bound.

At the join put $\delta=s-\pi/2$. The coordinate formula gives $X=2\operatorname{sgn}(\delta)\delta^2+O(\delta^4)$, $Y=-2\delta+O(\delta^3)$, and $Z=1-2\delta^2+O(\delta^4)$. The common nonzero tangent $(0,-2,0)$ gives a $C^1$ curve. The one-sided accelerations are $(-4,0,-4)$ and $(4,0,-4)$, with difference $8e_x$. Projecting acceleration onto the sphere's tangent plane and dividing by the squared speed $4$ gives one-sided geodesic curvature vectors $-e_x$ and $e_x$. The outer great semicircle has zero geodesic curvature. Regular orientation-preserving reparametrizations and fixed base isometries preserve this distinction.

The same normal projection applies to a [direct arc and two orthogonal geodesic legs](ch03-s04-s02-four-leg-orthogonal-routes.md#ou-right-phase-transport). If the legs meet at a right angle and have lengths $\alpha,\beta\in(0,\pi/2)$ on the unit sphere, resolve the endpoints along the pivot and the two orthogonal tangents there. The absolute scalar triple product is $\sin\alpha\sin\beta$, while the endpoint dot product is $\cos\alpha\cos\beta$. Dividing by the norm of the endpoint cross product gives the pivot's absolute normal component to the plane of the direct arc, $\sin\alpha\sin\beta/\sqrt{1-\cos^2\alpha\cos^2\beta}>0$. The S-arc has a common tangent at its join and is distinguished by its curvature jump.

`MODEL` The comparisons use a specified spacetime metric, connection, and position and phase scales. Implementing the Cayley radius and both clocks as physical measurements, calibrating the endpoint axis and errors, and realizing the allowed frame changes require independent instrument evidence.

### Planar timing, body proper time and native reachability {#ou-s-arc-actual-spindle-metric}

`ARGUED` Transfer the same stereographic report tracks to the selected actual spindle with the perpendicular Hopf chart. A plane point $z=\rho e^{i\phi}$ gives $\theta=\arctan\rho$, up to a common azimuth rotation. The body metric is $d\theta^2/2+r(\theta)^2d\phi^2$, where $r=(\cos\theta+\sin\theta-1)/2$. Let $s$ denote the common planar arclength. On the waist semicircle $\rho=1$ and $|\phi'|=1$, so the body speed per unit $s$ is $r_0=(\sqrt2-1)/2$. On the S-arc halves $\rho=|\cos s|$ and $|\phi'|=1$ almost everywhere. Their common join $\rho=0$ is the registered past tip. In these coordinates the squared body speed per unit $s$ is

$$
U(\rho)^2=\frac{1-\rho^2}{2(1+\rho^2)^2}
+\frac14\left(\frac{1+\rho}{\sqrt{1+\rho^2}}-1\right)^2.
$$

Rationalizing the angular radius deficit gives $r_0-r=(1-\rho)^2/[2(1+\rho^2)(\sqrt2+(1+\rho)/\sqrt{1+\rho^2})]$. Since $r_0+r<1$, the angular squared deficit is strictly below $(1-\rho)^2/[2(1+\rho^2)]$ for $\rho<1$. The radial term is at least this number since $1+\rho\ge(1-\rho)(1+\rho^2)$. Thus $U^2>r_0^2$ off the endpoints. At a common subluminal planar speed the two paths keep the same laboratory duration, but the actual S path has smaller static-product proper time. Both halves extend with bounded metric speed to the tip. Reflecting an entire body path preserves its metric speed and proper time. [Actual-metric proof](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306047373)

If timing is adjustable, the clock comparison has an exact threshold. Let $\ell_{\mathrm S}>\ell_{\mathrm o}$ be the two body lengths, let $T$ be the common duration, and allow body speed in $[0,c]$ with a fixed cap $0<c<1$. For length $\ell\le cT$, the attainable proper-time interval is $[T-\mu\ell,\sqrt{T^2-\ell^2}]$, with $\mu=c/(1+\sqrt{1-c^2})$. The chord and tangent bounds of the concave lapse give the two endpoints by capped motion with rest and by constant speed. Interpolating the speed controls attains the intervening times. The two clocks can agree exactly when

$$
T\ge\frac{\ell_{\mathrm S}^2+\mu^2\ell_{\mathrm o}^2}
{2\mu\ell_{\mathrm o}}.
$$

This is the condition $T-\mu\ell_{\mathrm o}\le\sqrt{T^2-\ell_{\mathrm S}^2}$. The threshold strictly exceeds $\ell_{\mathrm S}/c$, so both paths are feasible there. [Scheduling proof](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306156183)

If the scalar body speed also begins and ends at zero and is Lipschitz with constant $A>0$, use the convex deficit rate $F(u)=1-\sqrt{1-u^2}$. For a feasible length $\ell$, the smallest total deficit is

$$
D_{\min}=(T-2a/A)F(a)+\frac2A\int_0^a F(w)\,dw,\qquad
aT-a^2/A=\ell,\quad 0<a\le\min(c,AT/2).
$$

The optimizer is $\min(a,At,A(T-t))$. At clipped times every feasible speed is below this envelope, so the supporting line of slope $F'(a)$ gives the same integrated lower bound as on the central plateau.

For the largest deficit, let $h_*=\min(c,\sqrt{A\ell})$ and set

$$
B_\ell(h)=\frac{F(h)}h(\ell-h^2/A)+\frac2A\int_0^h F(w)\,dw .
$$

The maximum is $D_{\max}=B_\ell(h_*)$, attained by one saturated ramp to $h_*$, a plateau for the remaining distance and a saturated ramp back to zero. For a candidate with maximum $h$, the nonnegative function $F(h)w/h-F(w)$ must contribute at least twice its integral over $[0,h]$ divided by $A$, because the speed traverses the whole range up and down. This gives the bound $B_\ell(h)$, which increases for $h\le h_*$. The two paths have a common clock once $D_{\min}$ for the longer path falls to $D_{\max}$ for the shorter. The threshold is unique since the former decreases strictly with duration and the latter is fixed. This imposes a bound on scalar speed change along the given paths. [Scalar speed-slew proof](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306473205)

The finite-slew threshold approaches the unrestricted one from above with a positive correction of order $A^{-1}$. At small $A$, the threshold is $(\ell_{\mathrm S}/y+y)/\sqrt A+O(\sqrt A)$, where $y$ is the unique root in $(0,\sqrt{\ell_{\mathrm S}})$ of $3\ell_{\mathrm S}y-y^3=2\ell_{\mathrm o}^{3/2}$. The root follows by expanding $F(w)=w^2/2+O(w^4)$ in the two deficit formulas. [Limits of the speed-slew threshold](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306571612)

At the past tip the limiting registered ambient derivatives are $(-1,-v_-)/2$ and $(1,-v_-)/2$, where $v_-$ is the incoming azimuth. Their dot product is zero. A continuous ambient velocity on this registered S path therefore requires a zero-speed reset at the tip. With that additional reset and scalar slew, the two S halves have equal body length. The smallest total deficit is $2D_{\min}(\ell_{\mathrm S}/2;T/2)$ by convexity of the minimum deficit in duration. The largest is $2D_{\max}(\ell_{\mathrm S}/2)$. The common-clock threshold is strictly later than the one allowing through motion. At large $A$ the leading ramp correction doubles for the S path. [Tip geometry and reset threshold](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306682934)

For symmetric S samples near the tip the azimuths differ by $\pi$ and the common body radial distance is $u=\arctan(\sin t)/\sqrt2$. Their shortest report-sphere distances add through the pole. In the actual body, the tip expansion $r(\sqrt2u)=u/\sqrt2+O(u^2)$ gives cone angle separation $\pi/\sqrt2$. The cone chord and local metric comparison give direct distance $2u\sin(\pi/(2\sqrt2))+O(u^2)$, whereas the folded radial legs have length $2u$. The sampled S halves also have folded length $2u+O(u^3)$. At fixed duration $T$, the direct route gains proper time $(2/T)\cos^2(\pi/(2\sqrt2))u^2+O_T(u^3)$ when each route uses its own constant body speed. [Near-tip distance comparison](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306768517)

Exact rational samples expose a separate feasibility condition for the fixed native gates. The inverse registered ray of the rational stereographic point $z$ is $[1-(\Im z)i+(\Re z)j]$. Both paths start at $1-j$, of squared norm $2$. The S point $z=(-4+2i)/5$ gives ray $5-2i-4j$ of squared norm $45$, a different rational square class. The outer point $z=(-3+4i)/5$ gives ray with norm-$2$ representatives $\pm(1-4i/5-3j/5)$. Every native word preserves the norm and the dyadic coordinate ring of the start. The two stated samples are therefore unreachable by any word in the literal 64-letter alphabet. A rational state-dependent left factor $p\bar q/N(q)$ sends one designated rational representative $q$ to another $p$, with squared norm $N(p)/N(q)$. This makes the arithmetic resources needed for a rational edge explicit. [Exact rational checks](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7306246063)

## How accurately do four readings recover height? {#ou-four-exposure-box-height}

`ARGUED` Use the critical-line coordinates $W(h)=((h^2-p)/(h^2+p),2h\sqrt p/(h^2+p))$ with $p=(\lambda/2)^2>0$. The four single-gate readings at addresses $1,30,1001,30030$ share one unknown right phase. After correcting the known signs, the record is $uW(h)^{\mathsf T}$ with a unit phase vector $u$. Each reported entry has absolute error at most $\epsilon$. For preparations at actual zeros, the frozen theorem [@thm-ou-ch03-imported-rh] gives $\rho=1/2+ih$. Substitution into the calibrated Hopf readout gives $W(h)$. [Critical-line height readouts](ch03-s04-s09-zero-readouts-and-prime-smoothing.md#readout-ou-native-right-frame-rh-clock)

For candidate heights $x,y$, write $D=W(y)-W(x)$, $S=W(y)+W(x)$, $A=\|D\|_2$ and $B=\|S\|_2$. The candidate phase vectors $u$ at $y$ and $v$ at $x$ can differ. Write $u=ce+sf$, $v=ce-sf$ with $e,f$ orthonormal and $c,s\ge0$ satisfying $c^2+s^2=1$. The difference of the records can be written $ceD^{\mathsf T}+sfS^{\mathsf T}$. Each column contributes at least its Euclidean norm divided by $\sqrt2$ to the maximum entrywise difference. The maximum squared column norm is the maximum of the two affine functions $tD_i^2+(1-t)S_i^2$, where $t=c^2$. Its minimum is at an endpoint or at the balance point $t=B^2/4$. In fact $D$ and $S$ are orthogonal and $A^2+B^2=4$, so the balanced columns are orthogonal with length $AB/2$. At an endpoint the nonzero columns share a direction. In both cases a rotation of $e,f$ places the column directions along diagonals and attains the entrywise bound. If $A$ or $B$ vanishes, equal or opposite phases already give identical records. The resulting minimum box distance is

$$
\frac{1}{\sqrt2}\min\{\|D\|_\infty,\ \|S\|_\infty,\ AB/2\}.
$$

For reciprocal heights $xy=p$, take $W(x)=(-k,j)$ and $W(y)=(k,j)$ with $k,j>0$. The distance is $\sqrt2\,kj$. Closed error boxes intersect when the distance is at most $2\epsilon$, and the midpoint of a nearest record pair attains equality. [General box distance](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7289645403) · [Reciprocal-height derivation](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7288512255)

On the band $[H,2H]$ fix a target separation $Hd$ with $0<d\le1$, and put $t=d/(4-d)$. Any pair has chord length $A\le2(y-x)/(y+x)\le2/3$. The first bound follows from $(p+x^2)(p+y^2)-p(x+y)^2=(p-xy)^2$, with equality for distinct heights exactly at $p=xy$. The general distance is bounded above by $A\sqrt{1-A^2/4}/\sqrt2$, which is strictly increasing for $A\le2/3$. The top pair $H(2-d),2H$ therefore bounds the guarantee by $\sqrt2\,t\sqrt{1-t^2}$, with equality possible only at $p=H^2(4-2d)$.

At that scale, the critical-line $k$-coordinate secant bound gives $\|D\|_\infty\ge2t$ for every qualifying pair. It also gives $A\ge2t$. The sum has $\|S\|_\infty\ge B/\sqrt2\ge4/3$ by $A\le2/3$. All three terms of the distance formula reach the needed lower bound, and the top pair attains it. For a gap larger than $Hd$, the $k$-secant bound is strict by monotonicity. Thus the box distance is strictly larger as well. [Secant bound](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7285122865)

For $0<\epsilon\le2/9$, let $t_\epsilon=\sqrt{(1-\sqrt{1-8\epsilon^2})/2}$ and $d_\epsilon=4t_\epsilon/(1+t_\epsilon)$. The top pair at separation $Hd_\epsilon$ can share a report at any scale because its best distance equals $2\epsilon$. Choosing the optimal scale for $d_\epsilon$ excludes any larger separation within the compact set of heights compatible with each report. Its extreme midpoint attains worst-case error $Hd_\epsilon/2$. At zero noise the height is identified exactly. When $\epsilon\ge2/9$, the two band endpoints can share a report at every scale, and returning the band center attains error $H/2$. [Continuous-height derivation](https://github.com/the-omega-institute/trureturing-books/issues/3967#issuecomment-7289894566)

[Actual arc-body registration and tangent transport](appendix-a-actual-body-transport.md#ou-revolved-projective-reflection) continues the geometric construction and its exact normal clock.

## The global rational projective reflection of the minimal arc body {#ou-revolved-projective-reflection}

See [The global rational projective reflection of the minimal arc body](appendix-a-actual-body-transport.md#ou-revolved-projective-reflection).

### Boundary registration and native stationary observations {#ou-boundary-native-observation}

See [Boundary registration and native stationary observations](appendix-a-actual-body-transport.md#ou-boundary-native-observation).

### Geometric reflection and native path pairings {#ou-boundary-native-geometric-reflection}

See [Geometric reflection and native path pairings](appendix-a-actual-body-transport.md#ou-boundary-native-geometric-reflection).

## Normal transport on the actual boundary

For a direct and a folded path with the same starting point, compare boundary transport, its rotor representation, the clock reading, and the Gram deficit.

- <a id="ou-actual-body-holonomy"></a>[The actual boundary transport of a short orthogonal pair](appendix-a-actual-body-transport.md#ou-actual-body-holonomy)
- <a id="ou-body-normal-bilateral-rotor"></a>[Bilateral rational rotors for the actual normal connection](appendix-a-actual-body-transport.md#ou-body-normal-bilateral-rotor)
- <a id="ou-body-normal-right-join"></a>[Exact right-join normal clocks on actual arc paths](appendix-a-actual-body-transport.md#ou-body-normal-right-join)
- <a id="ou-s3-transport-gram-deficit"></a>[The Gram determinant measures direct and folded tangent transport](appendix-a-actual-body-transport.md#ou-s3-transport-gram-deficit)
