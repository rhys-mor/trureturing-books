# Taiji Subarc Transport and Clocks

## Hopf phase and excess length of a Taiji subarc {#ou-taiji-subarc-holonomy-excess-details}

`ARGUED` Use the fixed-axis Hopf connection on the unit $S^3$ and the [Taiji S-divider](https://github.com/the-omega-institute/trureturing-books/blob/5dece6a073cb842917b01ebe3283a73e0125280c/books/quantum-geometry/en/ch38-s18-taiji-clifford-hopf-and-sixty-four-hexagram-fractran-gates.md#sec-ch38-18-2). With chart $z=2u-1+2iw$, its upper half satisfies $|z|^2+\operatorname{Re}z=0$. Under inverse stereographic projection this is a small circle at colatitude $b=\pi/4$. In the Cayley calibration, classical RH [@thm-ou-ch03-imported-rh] supplies the unit chart scale through $|(\rho-1)/\rho|=1$.

More generally, let a small-circle arc have colatitude $0<b<\pi/2$ and half-longitude span $0<d<\pi/2$. Set $c=\cos b$, $s=\sin b$. Close the arc by the shorter great-circle return. Its plane through the sphere center gives $\tan b_g(\varphi)=\tan b\cos d/\cos\varphi$ at longitude $\varphi$. In the chart orientation, the Hopf curvature is half the unit solid-angle form. Traverse the loop clockwise, so the horizontal lift has positive phase $\Phi$. Measure path lengths in the round base of radius $r$, with $r=1/2$ for the unit $S^3$ submersion. Then

$$
\Phi=\arctan(c\tan d)-cd,\qquad
\Delta=2r\bigl(sd-\arcsin(s\sin d)\bigr),
$$

where $\Delta$ is the small-circle length minus the return length. Integrating the curvature over the intervening strip gives $\Phi=\tfrac12\int_{-d}^d(\cos b_g-c)\,d\varphi$. Substituting $\sin\varphi$ evaluates the first integral term as $\arcsin(\sin d/\sqrt{1+\tan^2 b\cos^2d})=\arctan(c\tan d)$. The endpoint dot product is $1-2s^2\sin^2d$, giving the shorter return length $2r\arcsin(s\sin d)$.

Set $A=\sqrt{1-s^2\sin^2 d}$. The derivative ratio is $\Phi'/\Delta'=\frac{s}{2rc}(1+\cos d/A)$. The derivative of $\cos d/A$ is $-c^2\sin d/A^3<0$. Since both measurements vanish at $d=0$ and $\Delta'>0$, the ratio $\Phi/\Delta$ is the $\Delta'$-weighted mean of this decreasing derivative ratio. It decreases strictly from $\tan b/r$ to $(\pi/2)(1-c)/(2r((\pi/2)s-b))$. Both measurements vanish cubically as $d$ tends to zero, with $\Phi=cs^2d^3/3+O(d^5)$ and $\Delta=rsc^2d^3/3+O(d^5)$.

For the S-divider endpoints $(u,w)=(1/8,\sqrt3/8)$ and $(3/8,\sqrt3/8)$, the unit base directions have dot product $27/35$, so $\tan d=2\sqrt6/9$. The phase is $\arctan(2\sqrt3/9)-\arctan(2\sqrt6/9)/\sqrt2$, between $0.0149430072310882017639$ and $0.0149430072310882017641$ radians by interval quadrature. Reversing traversal negates the phase. In the static product metric with the round base as space, at common positive speed $v<1$, the coordinate and proper time differences have magnitudes $\Delta/v$ and $\sqrt{1-v^2}\Delta/v$. These lengths use the round base metric. The planar zero-$\pi$ arclength clock needs a metric conversion for this comparison.

### Equal arrival with the planar and round clocks {#ou-taiji-planar-round-clock-details}

`ARGUED` Parameterize the upper S-divider arm by $(u,w)=(1+\cos\theta,\sin\theta)/4$ for $0\le\theta\le\pi$. The chart $z=(e^{i\theta}-1)/2$ gives planar length $d\ell_P=d\theta/4$. In the round base of radius $r$, stereographic projection gives $d\ell_B=2r|dz|/(1+|z|^2)$. The exact conversion and increasing longitude on the small circle are

$$
\frac{d\ell_B}{d\ell_P}=\frac{8r}{3-\cos\theta},
\qquad \varphi(\theta)=2\arctan\!\left(\sqrt2\tan\frac{\theta}{2}\right),
$$

with $\varphi(\pi)=\pi$ by continuity. The multiplier decreases from $4r$ to $2r$. The unit $S^3$ submersion uses $r=1/2$. A constant round speed makes $\varphi$ linear in clock time. At a positive constant planar speed $v_P$ the round speed is $V(\theta)=8rv_P/(3-\cos\theta)$.

Use the proper-time functional in the static product metric $-dt^2+g_B$, where $g_B$ is the round spatial metric and the speed of light is $1$. Let the small-circle traveller keep constant planar speed with round speed below $1$. Choose the shorter geodesic between the same endpoints and let its traveller arrive at the same coordinate time $T$ using constant round speed. Write $L_a,L_g$ for the two round lengths. The small-circle mean speed is $L_a/T$ and $L_g<L_a$. For $g(v)=\sqrt{1-v^2}$, concavity and strict decrease give

$$
\tau_a/T=\mathbb E g(V)\le g(L_a/T)<g(L_g/T)=\tau_g/T.
$$

For a symmetric planar interval $[\theta_0-\eta,\theta_0+\eta]$ inside the open arm put $\omega=4v_P$, $V_0=V(\theta_0)<1$ and $C=r\varphi'(\theta_0)^3/(6\sqrt2)$. Then $T=2\eta/\omega$ and $L_a-L_g=C\eta^3+O(\eta^5)$ by the subarc formula. Averaging uniformly in $\theta$ gives $\operatorname{Var}V=V'(\theta_0)^2\eta^2/3+O(\eta^4)$. Expand $g$ about the mean speed, using $g'=-v/\sqrt{1-v^2}$ and $g''=-(1-v^2)^{-3/2}$. The symmetric interval gives even averaged expansions, so for fixed $V_0<1$,

$$
\tau_g-\tau_a
=\left(\frac{V_0C}{\sqrt{1-V_0^2}}
+\frac{V'(\theta_0)^2}{3\omega(1-V_0^2)^{3/2}}\right)\eta^3+O(\eta^5).
$$

The first summand comes from the geodesic length saving. The second comes from the variation in round speed induced by the planar preparation.

The two contributions also split at finite arc size. Set $\mu=L_a/T$, $v_g=L_g/T$, $\Delta=L_a-L_g$, $\sigma^2=\operatorname{Var}V$, and $m=\min V$, $M=\max V$. Then

$$
\tau_g-\tau_a=\Delta\,\frac{\mu+v_g}{g(\mu)+g(v_g)}+D,\qquad
\frac{T\sigma^2}{2(1-m^2)^{3/2}}\le D\le\frac{T\sigma^2}{2(1-M^2)^{3/2}} .
$$

Here $D=T[g(\mu)-\mathbb E g(V)]$. Taylor's formula with integral remainder about $\mu$ bounds the concavity loss using the minimum and maximum of $-g''$ on $[m,M]$. On a finite interval $[\theta_a,\theta_b]$ the second moment follows from $\bigl(\sin\theta/(3-\cos\theta)\bigr)'=8/(3-\cos\theta)^2-3/(3-\cos\theta)$. Both contributions are positive on the open arm.

### Native gate words and the planar clock {#ou-taiji-gate-planar-clock-details}

`ARGUED` Use the directed Hopf quotient $\pi_i(q)=qi\bar q$ and the 64 bilateral gates $H(q)=aq\bar b$, where the left and right spinors are independently chosen from the eight trigrams. For a fixed gate word the same form holds with the corresponding ordered products $a,b$. The output of the Hopf quotient is $\operatorname{Ad}_a(q\bar b i b\bar q)$. It is constant on each right fibre $qS^1_i$ exactly when $\bar b i b=\epsilon i$, $\epsilon=\pm1$. The descended map is $G(N)=\epsilon\operatorname{Ad}_a N$ and preserves round lengths. For the connection $A_i=\langle i,q^{-1}dq\rangle$ the word satisfies $H^*A_i=\epsilon A_i$. A transported horizontal loop has its phase multiplied by $\epsilon$ modulo $2\pi$. [Native bilateral gates, §38.18.3](https://github.com/the-omega-institute/trureturing-books/blob/5dece6a073cb842917b01ebe3283a73e0125280c/books/quantum-geometry/en/ch38-s18-taiji-clifford-hopf-and-sixty-four-hexagram-fractran-gates.md#sec-ch38-18-3)

The eight trigram actions are the two nontrivial cosets of the diagonal subgroup $V_4$ in $A_4$. A right two-factor product lies in $V_4$ exactly when its cosets are different. Each of the four diagonal actions has eight ordered realizations. No single native gate descends to the fixed-axis quotient. Of 4096 ordered two-step words, 2048 descend, split equally between $\epsilon=+1$ and $\epsilon=-1$. [Same-fibre gate-depth experiment](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7292753389)

`ARGUED` A gate that leaves every base point fixed can serve as a phase reference. Send one arm along an upper Taiji subarc and back along the shorter great circle, starting it and the stationary reference arm from the same spinor. Match the arrival times, dynamical phases and terminal frames. If the loop contributes the right fibre phase $e^{i\Phi}$, the probability difference between the two ports of a balanced recombiner is $\cos\Phi$. Repeat the experiment, applying addresses $1,330$ in that order to the returning arm alone. The first address has $---$ on both sides. The second has $+++$ on the inner side and $-+-$ on the outer side. Multiplying the second factor by the first gives left product $1$ and right product $-i$. The bilateral action on every input is therefore $q\mapsto qi$. It fixes the base point and gives the second port difference $-\sin\Phi$. This requires two gates because no single left trigram spinor is central. Each gate is a signed permutation in the basis $1,i,j,k$. The scalar address macro $330/17$ takes the initial token and address $17\cdot1$ to $330$ and halts. The decoder applies the two addressed spinor gates in sequence. The coherent reference arm makes the common fibre phase of a single ray observable. [Bilateral products, integer-coordinate gates and port signs](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7333439726)

This second reading, a quarter turn out of phase, reduces the number of directions that must be scanned. In gnomonic projection the upper small-circle arm becomes the upper unit semicircle and the great-circle return becomes a straight chord. Suppose the chart density of the curvature two-form is a real polynomial $P$ of total degree at most $d$. Use actual critical-line zeros to set the chord slopes to their Cayley half-angle values $m=1/(2\gamma)$. Scan continuously through all offsets with both endpoints on the upper arm in each direction. The two port differences recover the signed cap flux by unwrapping the angle from tangency. This requires exactly $d+1$ distinct directions. Indeed, the chord integral divided by $\sqrt{1-h^2}$ is a polynomial of degree at most $d$ in the unit-normal offset $h$. Vanishing cap fluxes imply vanishing chord integrals. At any order $k\le d$, vanishing projected moments at these slopes force every planar moment of that order to vanish. Conversely, the top-degree space orthogonal on the disk to all lower polynomials has dimension $d+1$, and each direction supplies just one chord-integral coefficient on this space. [Direction bounds and finite cap settings](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7333002522)

With all directions fixed before measurement and only the cosine port available, identifying $P$ up to an overall sign requires exactly $2d+1$ distinct directions. Along each direction the real fluxes for candidates $P,Q$ are real analytic throughout the open interval of admissible $h$ and tend to zero at tangency. Equal cosines force the product of the half-angle sines of the sum and difference fluxes to vanish identically. One factor must vanish on the entire interval, and the tangent limit fixes its flux at zero. Each direction therefore carries one consistent sign. Among $2d+1$ directions at least $d+1$ carry the same sign, and signed identification establishes the global sign relation. Split any list of at most $2d$ directions into two groups of at most $d$ each. Choose nonzero densities $U,V$ invisible to the respective groups. Then $U+V$ and $U-V$ give opposite real fluxes in the first group and equal real fluxes in the second, without agreeing up to a single sign. For affine densities at the first two positive zeros, take $U=x+m_1y$ and $V=x+m_2y$. Each integrates to zero along every full chord of its respective direction. At the sixth positive zero and $h=1/4$, the two cosine readings differ by approximately $-0.000169406$. [Two-direction ambiguity checked at actual zeros](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7333439726)

For a finite-degree model the continuous scans can be reduced to discrete loops. Let $D=(d+1)(d+2)/2$ be the dimension of the coefficient space. Choose $d+1$ different admissible offsets in each direction. If the signed cap flux vanishes at these positions as well as at tangency, Rolle's theorem forces the polynomial of degree at most $d$ in the chord integral to vanish identically. The candidate measurement rows in the $d+1$ distinct directions above therefore span the $D$-dimensional space. One can select $D$ independent rows before measurement, attaining the dimensional lower bound for signed readings. Finite phase readings require a unique lift, for instance by restricting every candidate cap flux to $\Phi\in[-\pi/2,\pi/2]$. With only $D$ isolated circular phases and no flux bound, adding any integer vector of multiples of $2\pi$ to the reports of an invertible matrix still gives a polynomial by inversion. [Discrete signed measurements and winding ambiguity](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7333002522)

Within this closed flux band, exactly $2D-1$ fixed discrete loops measured at the cosine port are necessary and sufficient to recover the polynomial up to an overall sign. Any nonzero density is invisible along the entire offset function in at most $d$ directions. When selecting successive measurement rows, take one nonzero orthogonal polynomial for each subset of fewer than $D$ previously selected rows. Avoid their finitely many bad directions and then choose an offset outside their zero sets. This ensures that any $D$ rows are independent. Equal cosines imply equal or opposite signed fluxes on each row, with at least $D$ rows carrying the same sign. Conversely, partition at most $2D-2$ rows into two groups of at most $D-1$ rows each. Take nonzero kernel vectors $U,V$ for the two groups and scale $U+V,U-V$ together to obtain an ambiguity within the flux band.

`CERT` For an affine density, choose the five positions (positive zero index, unit-normal offset) $(1,1/2),(2,1/4),(2,3/4),(6,1/4),(11,1/2)$. The coefficient matrix formed by any three rows has inverse infinity norm below $600$. If each reported cosine probability difference has absolute error at most $\epsilon$, the distance between two compatible coefficient vectors in the maximum norm modulo overall sign is at most $600\pi\sqrt{\epsilon}$. Indeed, for $a,b\in[0,\pi/2]$, $|\cos a-\cos b|\ge 2|a-b|^2/\pi^2$, and three rows of consistent sign suffice for inversion. In a model containing the zero density, the square-root exponent is necessary because scaling a nonzero density toward zero changes the cosine quadratically. The readout protocol and flux band are observational conditions. The physical origin of the actual connection remains open. [Discrete cosine count, error proof, and interval checks on ten minors](https://github.com/the-omega-institute/trureturing-books/issues/4090#issuecomment-7337298427)

Let $P=-i$ be the pole at infinity of the unit planar chart, with $z=0$ lifted to $q=1$. From the stereographic metric, $d\ell_B=2r(1-P\cdot N)d\ell_P$. For a descended word the planar rate at corresponding path points is multiplied by $(1-P\cdot N)/(1-(G^{-1}P)\cdot N)$ away from the chart poles. The vectors on any open Taiji small-circle arc span $\mathbb R^3$. Their differences span the circle plane, which has nonzero offset. Hence preserving the planar rate on an open arc requires and suffices for $GP=P$. For each of the 32 ordered right products that descend, exactly two elements of $V_4$ give the requisite sign of $\operatorname{Ad}_a i$, each with eight ordered left realizations. There are $512$ ordered words satisfying both conditions.

The transported pole $Q=G^{-1}P$ takes six signed coordinate values. Use the section $q=(1+jz)/\sqrt{1+|z|^2}$ and axes $(i,-j,k)$. At the two points $\tan(\theta_A/2)=2/3$ and $\tan(\theta_B/2)=1/2$, the directions are $(9,12,8)/17$ and $(2,2,1)/3$. In pole order $(+i,-i,-j,+j,+k,-k)$ the rate multipliers are

$$
u_A=(26/8,1,26/5,26/29,26/9,26/25),\qquad
u_B=(5,1,5,1,5/2,5/4).
$$

One calibrated rate at $\theta_A$ separates the six poles by at least $1/25$. The six ratios at the two points have the same minimum gap and cancel a common positive gain. If the gain is unknown and bounded below by $g_0>0$, the raw speed pairs with signatures $u,v$ form half-rays. Their sup-norm distance is $g_0|u_1v_2-u_2v_1|/\min(u_1+u_2,v_1+v_2)$. To minimize over both gains, scale them down until one equals $g_0$. Fix that gain for the signature with the larger coordinate sum, then choose the other gain so the two coordinate errors are equal and opposite. With the smaller-sum gain fixed instead, the minimum is at both gains equal to $g_0$. The closest of the six pairs comes from $+j,-k$. Its distance is $117g_0/2750$, so the sharp radius for additive error in each raw speed is $117g_0/5500$. At equality their midpoint is ambiguous.

For a fixed gate, tracking the target axis $i'=bi\bar b$ gives $\pi_{i'}(H(q))=\operatorname{Ad}_a\pi_i(q)$ and preserves the corresponding horizontal spaces. With time-dependent factors the comparison of connection readings includes $\langle\pi_i(q),a^{-1}\dot a\rangle-\langle i,b^{-1}\dot b\rangle$ from differentiating $aqb^{-1}$. A time-dependent transport comparison therefore needs the interpolating paths as well as the gate word.

### One Taiji direction report and the descended gate action {#ou-taiji-gate-action-direction-inverse-details}

`ARGUED` The two-step words descending through the fixed Hopf axis induce the 24 maps $G=\epsilon A$, with $\epsilon=\pm1$ and $A$ in the tetrahedral rotation group $A_4$. They are the three cyclic coordinate permutations followed by all choices of coordinate signs. The eight diagonal maps have 128 ordered realizations each, and the other sixteen maps have 64 each.

Fix one probe point $N$ on the Taiji upper arm for all candidate poles before reading either the phase sign or the transport pole. The sign of the phase on a calibrated closed subarc gives $\epsilon$. The planar rate profile gives $Q=G^{-1}P$, where $P=-i$ is the chart pole. For each $(\epsilon,Q)$ two maps remain. Their quotient on the output is the half-turn about $P$, since the proper tetrahedral stabilizer of a signed coordinate direction has two elements. A directed report at a chosen point $N$ has candidate separation $2\sqrt{1-(Q\cdot N)^2}$. In axes $(i,-j,k)$ the unit Taiji upper arm has $N=(x,y,z)$ with $x+z=1$ and $y=\sqrt{2xz}$. Minimizing the largest coordinate magnitude gives $2/3$, for instance at $N=(2,2,1)/3$, the second rate probe above. The resulting sharp raw Euclidean error radius for the direction report is $\sqrt5/3$.

With $Q$ alone given, the four candidates independently change the signs of the two transverse output coordinates. The worst-pole separation at $N$ is $2\min(x,y,z)$. The optimal radius is $1/2$, attained at $(1/2,1/\sqrt2,1/2)$. With just a directed report and no given clock data, the minimum separation among all 24 actions is

$$
\min\!\left(2\min(x,y,z),\sqrt{(x-y)^2+(y-z)^2+(z-x)^2}\right).
$$

The first entry comes from sign changes at the same permutation. Between distinct cyclic permutations, aligning the signs maximizes their dot product and gives the second entry. Set $a=\min(x,z)$. The first gap increases as $2a$, and the second decreases as $\sqrt{3-(1+\sqrt{2a(1-a)})^2}$. Their unique balance gives the optimal radius $a_*\approx0.282942$, where $a_*\in(0,1/2)$ solves

$$
a_*^4+2a_*^3+a_*^2-4a_*+1=0.
$$

All raw radii guarantee recovery for strict error bounds. A midpoint of closest candidates is ambiguous at equality. The reports recover the induced base map, whose ordered word realizations may have identical reports.

Ignoring the overall sign of an image identifies $G$ and $-G$. The twelve quotient actions have the same sharp single-probe radius in the raw Euclidean sign quotient. For the same permutation, flipping one coordinate up to overall sign has distance twice the smaller of that coordinate magnitude and the norm of the other two. For different permutations the best absolute dot product is again the aligned sum. A signed nonzero phase resolves the last antipodal choice. An unknown positive image gain bounded below by $g_0$ multiplies the raw error radii by $g_0$, since two unit centers $u,v$ satisfy $\|gu-hv\|^2=(g-h)^2+2gh(1-u\cdot v)\ge g_0^2\|u-v\|^2$, with equality at $g=h=g_0$.
