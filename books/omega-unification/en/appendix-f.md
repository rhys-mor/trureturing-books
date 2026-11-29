# Appendix F Finite-Spectrum Heat and Vacuum Ambiguities

**Heat readings at two cutoffs (hand derivation, `ARGUED`).** Take two finite spectra with positive real weights totaling $27$ each, zero bare vacuum term, and squared masses in $[1/2,4]$. The spectra can agree on the heat trace and its first four derivatives at inverse cutoff $1$ and on the heat trace and its first derivative at inverse cutoff $2$ while giving different $F(1)$. Distinct spectra must have nonzero weight differences at nine or more squared masses. The heat-trace difference has zeros of orders at least $1,5,2$ at $0,1,2$, respectively. An $m$-term exponential sum has at most $m-1$ real zeros counted with multiplicity. Dividing by one exponential and differentiating removes one term, and Rolle's theorem reduces the total zero count by at most one. With exactly nine masses in the difference, the zero at $2$ is double. The heat-trace difference has the same strict sign on $(1,2)$ and $(2,\infty)$, so its integral also differs.

Set $q=2/3$ and $z_i=1/2+i\log(3/2)$ for $0\le i\le8$. Use the coefficients of $X^i$ in the following expression as signed weight differences, and take the two parts of opposite sign as the two positive spectra.

$$
\frac{54P(X)}{P(-1)},\qquad P(X)=(X-1)(X-q)^5(X-q^2)^2.
$$

The coefficients alternate in sign in mass order, sum to zero and have absolute sum $54$. Substituting $X=q^u$ and multiplying by $e^{-u/2}$ gives a heat-trace difference that has the required zeros. Interval arithmetic gives an $F(1)$ gap of about $9.61477809808\times10^{-6}$ and a heat-trace gap at inverse cutoff $3$ of about $2.41679646941\times10^{-5}$. A single $F(1)$ reading with absolute error at most $4.8\times10^{-6}$ distinguishes this pair. For a reading of $H(3)$, an error of up to $1.2\times10^{-5}$ still distinguishes them. [Proof and reproduction](https://github.com/the-omega-institute/trureturing-books/issues/1958#issuecomment-7244653679)

**An exceptional inverse cutoff for eight positive squared masses (hand derivation, `ARGUED`).** Set the bare vacuum term to zero and fix eight squared masses $z_i=1/2+i\log(3/2)$, $0\le i\le7$, in $[1/2,4]$. Take the same known total weight in both spectra. Measure derivatives of $H$ of orders $0$ through $4$ at inverse cutoff $1$ and one later heat value $H(v)$, $v>1$. On this fixed grid, adding $F(1)$ determines the layer weights uniquely except at one location $v_*$. There, two spectra of positive real weights, each occupying four layers and totaling $27$, can match all seven readings exactly.

Put $q=2/3$. The differences in layer weights are the coefficients of a polynomial $P$ of degree at most seven, and the heat difference is $e^{-t/2}P(q^t)$. Matching total weight and the six heat readings gives roots of multiplicities $1,5,1$ at $1,q,q^v$, respectively. Thus $P$ is a multiple of $(X-1)(X-q)^5(X-q^v)$. The coefficients alternate in sign, and scaling their positive and negative parts by the same factor gives the two spectra. Define
$$
w(t)=e^{-t/2}(1-q^t)(q-q^t)^5t^{-3},\qquad
q^{v_*}=\frac{\int_1^\infty q^t w(t)\,dt}{\int_1^\infty w(t)\,dt}.
$$
The vacuum difference before normalization is the integral of $w(t)(q^t-q^v)$. Since $w(t)>0$ for $t>1$, the weighted mean lies strictly between $0$ and $q$, so exactly one $v_*>1$ gives a zero vacuum difference. The interval calculation gives $3.82669826089805<v_*<3.82669826089806$. At this cutoff the two spectra of weight $27$ differ in $H'(v_*)$ by about $3.36719\times10^{-4}$. A single slope reading with absolute error at most $1.68\times10^{-4}$ distinguishes this pair. [Derivation, interval calculation and independent quadrature](https://github.com/the-omega-institute/trureturing-books/issues/1958#issuecomment-7244969059)

In the one-loop two-point response, take complex scalars and Dirac fermions in a common representation, with positive slope weights $dS,dD$ and masses $M_*\le m\le2M_*$. Write $y=m^2/M_*^2\in[1,4]$ and impose $J_0=\int(dS-dD/2)=0$ and $J_1=\int y(dS-dD/2)=0$. At $q=Q^2/(4M_*^2)>0$, compare $c_0+WF(q)$ with the known unit-slope pure scalar $K_S(q)$ of mass $M_*$. Here $F$ is the spectrum's response per unit total slope, $W=\int(dS+dD)>0$. The minimum is two exact readings when $W=1$ and $c_0=0$ are known, three when either is free, and four when both are free.

The scalar and Dirac kernels integrate $\log(1+qt)$ against $s(t)=3\sqrt{1-t}/2$ and $d(t)=3t/(4\sqrt{1-t})$ on $(0,1)$, respectively, at mass $M_*$. A single balanced mass with $x=1/y$ and slope fractions $1/3,2/3$ instead gives the density $h_x(t)=1/(2x\sqrt{1-t/x})$ on $(0,x)$. At $x=1/4$, $s<h_x$ on the common support and the excess lies to the right. At $x=1$, $s/h_1=3(1-t)$ decreases. The endpoint responses therefore bracket each reference value and each increment, since the log and the increment of the log both increase with $t$. They also bracket the fraction of the total increment contributed by the first of two adjacent intervals. Indeed, writing $F_p(q)=\int\log(1+qt)p(t)\,dt$ and $k_q(t)=t/(1+qt)$ gives

$$
(\log F_p')'=-\frac{\int k_q^2p}{\int k_qp}.
$$

Weighting by $k_q$ and normalizing preserves the endpoint comparisons. At $x=1/4$ the normalizing integral is larger for $s$, and at $x=1$ the density ratio still decreases. Thus $F_s'/F_{h_{1/4}}'$ decreases and $F_s'/F_{h_1}'$ increases. Averaging these ratios on the adjacent intervals with the denominator derivative as weight gives the bracket for the increment fraction. Varying $x$ continuously can therefore match one value, two values with a free offset, or three values by matching the fraction and fitting the endpoints with a positive scale and an offset. To match two positive readings with only the scale free, use the shared zero at $q=0$ as the first endpoint.

For separation, take successive readings at $q_i=2^iT$, starting at $i=0$, with $T=10^8$. Write $r=\mathbb E_S y=\mathbb E_D y$ and $\mathbb E=(\mathbb E_S+2\mathbb E_D)/3$, with each species expectation normalized separately. Integrating the kernels gives

$$
F(q)=\log q+A+\frac{B\log q+C}{q}+R(q),\qquad |R(q)|\le\frac{16(\log q+5)}{q^2},
$$

where $A=2\log2-2-\mathbb E\log y$, $B=r/2$ and $C=(\log2+1/2)r-\mathbb E_S(y\log y)/2$. The reference coefficients $A_*,B_*,C_*$ are $2\log2-8/3,3/2,3\log2-3/2$. On this grid the difference of readings has the form $a+bi+2^{-i}(P+iZ)$ up to the bounded remainders, where $b=(W-1)\log2$, $TP=(WB-B_*)\log T+WC-C_*$ and $TZ=(WB-B_*)\log2$. With a known zero point, the first reading and a first difference, or a second difference if $W$ is free, constrain $A,B$ to be near the reference values. Yet $\mathbb E\log y\ge(r-1)\log4/3$ keeps $A$ too small when $B$ is near $3/2$. With a free zero point, two first differences for known $W$, or two second differences for free $W$, constrain $P,Z$ separately. The bound $y\log y\le y\log4$ gives $(WC-C_*)-(WB-B_*)\ge3(1-\log2)$, which excludes an exact match. Applying the reading counts requires identifying the physical species and weights and setting the absolute vacuum term independently. [One-loop kernels and reproduction of the reading counts](https://github.com/the-omega-institute/trureturing-books/issues/3410#issuecomment-7252352222)

**Separating the spectra with one fixed reading (hand derivation).** Set the bare vacuum term to zero and compare positive real-weight spectra, each of total weight $27$, on nine squared masses $z_i=1/2-i\log q$ with $q=2/3$ and $0\le i\le8$. Fix the heat derivatives through order four at inverse cutoff $1$ and the heat values at two distinct inverse cutoffs $v_1,v_2>1$. Write $r<y$ for the two values of $q^{v_j}$. If distinct spectra agree on these readings, their heat difference is proportional to $e^{-t/2}P(q^t)$, where $P(X)=(X-1)(X-q)^5(X-r)(X-y)$. Normalizing the positive and negative parts of the alternating coefficients separately to total weight $27$ gives a five-layer spectrum and a four-layer spectrum.

Let $m,b$ be the first two moments of $q^t$ under the density proportional to $e^{-t/2}(1-q^t)(q-q^t)^5t^{-3}$ on $t>1$. The spectra also agree on $F(1)$ exactly when $(r-m)(y-m)=-(b-m^2)$. At the fixed inverse cutoff $v_m=\log m/\log q$, the quadratic factor thus equals the negative variance. Since $P(1)=0$, the positive coefficients sum to $P(-1)/2=(1+q)^5(1+r)(1+y)$. The absolute heat-trace gap there is
$$
G(r,y)=\frac{27e^{-v_m/2}(1-m)(q-m)^5(b-m^2)}
{(1+q)^5(1+r)(1+y)}.
$$
The larger root ranges over $b/m<y<q$, and its partner $r=m-(b-m^2)/(y-m)$ increases strictly with $y$. The gap therefore has a sharp infimum as $y\uparrow q$, approximately $2.8898756284\times10^{-5}$. Normalizing the positive and negative coefficient parts of $P$ separately to total weight $27$ gives two spectra with disjoint supports. One heat measurement at decimal inverse cutoff $3.82669826089806$ with absolute error at most $1.44\times10^{-5}$ distinguishes every pair obtained this way. If a fraction $1-\theta$ of each spectrum is a common background ($0<\theta\le1$), both the heat-trace gap and the guaranteed error tolerance scale by $\theta$. This reading uses the proper-time heat trace. The order-33 readings in Chapter 13 use winding-phase derivatives. [Derivation, interval certificate and independent quadrature](https://github.com/the-omega-institute/trureturing-books/issues/1958#issuecomment-7246161859)
