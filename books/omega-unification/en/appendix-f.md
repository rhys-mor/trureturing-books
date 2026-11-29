# Appendix F Finite-Spectrum Heat and Vacuum Ambiguities

**Heat readings at two cutoffs (hand derivation, `ARGUED`).** Take two finite spectra with positive real weights totaling $27$ each, zero bare vacuum term, and squared masses in $[1/2,4]$. The spectra can agree on the heat trace and its first four derivatives at inverse cutoff $1$ and on the heat trace and its first derivative at inverse cutoff $2$ while giving different $F(1)$. Distinct spectra must have nonzero weight differences at nine or more squared masses. The heat-trace difference has zeros of orders at least $1,5,2$ at $0,1,2$, respectively. An $m$-term exponential sum has at most $m-1$ real zeros counted with multiplicity. Dividing by one exponential and differentiating removes one term, and Rolle's theorem reduces the total zero count by at most one. With exactly nine masses in the difference, the zero at $2$ is double. The heat-trace difference has the same strict sign on $(1,2)$ and $(2,\infty)$, so its integral also differs.

Set $q=2/3$ and $z_i=1/2+i\log(3/2)$ for $0\le i\le8$. Use the coefficients of $X^i$ in the following expression as signed weight differences, and take the two parts of opposite sign as the two positive spectra.

$$
\frac{54P(X)}{P(-1)},\qquad P(X)=(X-1)(X-q)^5(X-q^2)^2.
$$

The coefficients alternate in sign in mass order, sum to zero and have absolute sum $54$. Substituting $X=q^u$ and multiplying by $e^{-u/2}$ gives a heat-trace difference that has the required zeros. Interval arithmetic gives an $F(1)$ gap of about $9.61477809808\times10^{-6}$ and a heat-trace gap at inverse cutoff $3$ of about $2.41679646941\times10^{-5}$. A single $F(1)$ reading with absolute error at most $4.8\times10^{-6}$ distinguishes this pair. For a reading of $H(3)$, an error of up to $1.2\times10^{-5}$ still distinguishes them. [Proof and reproduction](https://github.com/the-omega-institute/trureturing-books/issues/1958#issuecomment-7244653679)

**Four gauge-response derivatives in a bounded mass range (hand derivation).** Set the bare vacuum term to zero. Take minimally coupled complex scalars and Dirac fields in the same charged representation, with masses in $[M_*,2M_*]$. Allow arbitrary nonnegative real slope weights $S,D$, normalized to unit total ultraviolet slope, and set $x=M_*^2/m^2$. The one-loop Euclidean kernels average $\log(1+qx(1-y^2))$, where $q=Q^2/(4M_*^2)$, against $3y^2\,dy$ and $\tfrac32(1-y^2)\,dy$ on $[0,1]$, respectively. Integrating the derivative of $y(1-y^2)^{k+1}$ gives $\int_0^1(1-y^2)^{k+1}dy=2(k+1)\int_0^1 y^2(1-y^2)^kdy$. Thus matching the first four derivatives at zero momentum to a single scalar of mass $M_*$ requires $A_k=1$ for $1\le k\le4$, where $A_k=\int x^k\,dS+(k+1)\int x^k\,dD$ and $A_0=1$ fixes the slope. With $J_j=\int x^{-j}\,d(S-D/2)$, the heat trace is $J_0-tJ_1+t^2J_2/2+O(t^3)$. Integration against $t^{-3}dt$ gives the quartic, quadratic and logarithmic cutoff terms. Now set

$$
\begin{aligned}
P_S(x)&=(1-x)(4x-1)^2[x(60032x^2-113452x+54636)+2367],\\
P_D(x)&=(1-x)(4x-1)(4x-3)^2(75040x^2+2860x+263/2).
\end{aligned}
$$

Both polynomials are nonnegative on $[1/4,1]$. The quadratic in $P_S$ has a positive leading coefficient and a negative discriminant. Expanding under $J_0=J_1=J_2=0$ and $A_0=A_1=A_2=A_3=1$ gives

$$
0\le\int \frac{P_S(x)}{x^2}\,dS+\int \frac{P_D(x)}{x^2}\,dD=956632-960512A_4.
$$

Hence $A_4\le119579/120064<1$. The first three derivatives can match exactly while the vacuum contribution cancels at every positive cutoff. Take $S=\mu/3$, $D=2\mu/3$, with $\mu$ assigning weights $1/2\pm\sqrt{70}/100$ to $x_\pm=5/9\pm2\sqrt{70}/63$, using matching signs. The mean is $3/5$, and the node equation $x^2-10x/9+5/21=0$ gives the second and third moments $3/7$ and $1/3$. Thus $A_1=A_2=A_3=1$ and $S-D/2=0$. A microscopic model still has to realize the spectrum with whole numbers of fields and account for the finite vacuum contributions from other sectors. [Reproduction of the two-mass match](https://github.com/the-omega-institute/trureturing-books/issues/3410#issuecomment-7252060770)

**An exceptional inverse cutoff for eight positive squared masses (hand derivation, `ARGUED`).** Set the bare vacuum term to zero and fix eight squared masses $z_i=1/2+i\log(3/2)$, $0\le i\le7$, in $[1/2,4]$. Take the same known total weight in both spectra. Measure derivatives of $H$ of orders $0$ through $4$ at inverse cutoff $1$ and one later heat value $H(v)$, $v>1$. On this fixed grid, adding $F(1)$ determines the layer weights uniquely except at one location $v_*$. There, two spectra of positive real weights, each occupying four layers and totaling $27$, can match all seven readings exactly.

Put $q=2/3$. The differences in layer weights are the coefficients of a polynomial $P$ of degree at most seven, and the heat difference is $e^{-t/2}P(q^t)$. Matching total weight and the six heat readings gives roots of multiplicities $1,5,1$ at $1,q,q^v$, respectively. Thus $P$ is a multiple of $(X-1)(X-q)^5(X-q^v)$. The coefficients alternate in sign, and scaling their positive and negative parts by the same factor gives the two spectra. Define
$$
w(t)=e^{-t/2}(1-q^t)(q-q^t)^5t^{-3},\qquad
q^{v_*}=\frac{\int_1^\infty q^t w(t)\,dt}{\int_1^\infty w(t)\,dt}.
$$
The vacuum difference before normalization is the integral of $w(t)(q^t-q^v)$. Since $w(t)>0$ for $t>1$, the weighted mean lies strictly between $0$ and $q$, so exactly one $v_*>1$ gives a zero vacuum difference. The interval calculation gives $3.82669826089805<v_*<3.82669826089806$. At this cutoff the two spectra of weight $27$ differ in $H'(v_*)$ by about $3.36719\times10^{-4}$. A single slope reading with absolute error at most $1.68\times10^{-4}$ distinguishes this pair. [Derivation, interval calculation and independent quadrature](https://github.com/the-omega-institute/trureturing-books/issues/1958#issuecomment-7244969059)

**Separating the spectra with one fixed reading (hand derivation).** Set the bare vacuum term to zero and compare positive real-weight spectra, each of total weight $27$, on nine squared masses $z_i=1/2-i\log q$ with $q=2/3$ and $0\le i\le8$. Fix the heat derivatives through order four at inverse cutoff $1$ and the heat values at two distinct inverse cutoffs $v_1,v_2>1$. Write $r<y$ for the two values of $q^{v_j}$. If distinct spectra agree on these readings, their heat difference is proportional to $e^{-t/2}P(q^t)$, where $P(X)=(X-1)(X-q)^5(X-r)(X-y)$. Normalizing the positive and negative parts of the alternating coefficients separately to total weight $27$ gives a five-layer spectrum and a four-layer spectrum.

Let $m,b$ be the first two moments of $q^t$ under the density proportional to $e^{-t/2}(1-q^t)(q-q^t)^5t^{-3}$ on $t>1$. The spectra also agree on $F(1)$ exactly when $(r-m)(y-m)=-(b-m^2)$. At the fixed inverse cutoff $v_m=\log m/\log q$, the quadratic factor thus equals the negative variance. Since $P(1)=0$, the positive coefficients sum to $P(-1)/2=(1+q)^5(1+r)(1+y)$. The absolute heat-trace gap there is
$$
G(r,y)=\frac{27e^{-v_m/2}(1-m)(q-m)^5(b-m^2)}
{(1+q)^5(1+r)(1+y)}.
$$
The larger root ranges over $b/m<y<q$, and its partner $r=m-(b-m^2)/(y-m)$ increases strictly with $y$. The gap therefore has a sharp infimum as $y\uparrow q$, approximately $2.8898756284\times10^{-5}$. Normalizing the positive and negative coefficient parts of $P$ separately to total weight $27$ gives two spectra with disjoint supports. One heat measurement at decimal inverse cutoff $3.82669826089806$ with absolute error at most $1.44\times10^{-5}$ distinguishes every pair obtained this way. If a fraction $1-\theta$ of each spectrum is a common background ($0<\theta\le1$), both the heat-trace gap and the guaranteed error tolerance scale by $\theta$. This reading uses the proper-time heat trace. The order-33 readings in Chapter 13 use winding-phase derivatives. [Derivation, interval certificate and independent quadrature](https://github.com/the-omega-institute/trureturing-books/issues/1958#issuecomment-7246161859)
