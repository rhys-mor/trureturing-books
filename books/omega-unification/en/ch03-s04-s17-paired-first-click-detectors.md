# Gain ratios of two first-click detectors

Assume RH. Give a route of Hopf phase $J$ the delay $\tau=2\lambda|\sin(J/2)|$. The two detectors have positive gains $u,v$ normalized by $u^2+v^2=1$. In each pair of trials they see the same signed zeta ordinate $g$ and click independently conditional on that ordinate. The probability of two misses is $q_g=\cos^2(u\tau g/2)\cos^2(v\tau g/2)$. Initially sample from the centred Poisson preparation $\mu_a(g)\propto(a^2+g^2)^{-1}$, counting multiplicities. After each pair redraw independently with probability $r=\rho\tau^2$ and keep the ordinate otherwise, with $a,\rho>0$ fixed. Write $S_N$ for the probability of no clicks in the first $N$ pairs. The scaled probability of at least one click, $d_g^\tau=(1-q_g)/\tau^2$, tends to $d_g=g^2/4$ at each fixed ordinate. All gain ratios consequently have the continuum rate $\kappa$ determined by $\rho\mathbb E[(\rho-\kappa+d_g)^{-1}]=1$ with $\rho-\kappa>-\min d_g$. [Single-detector law and logarithmic observation length](ch03-s04-s02-four-leg-orthogonal-routes.md#ou-first-click-log-horizon)

## Which rates can occur? {#ou-paired-gain-rates}

Take $\tau\downarrow0$ with $N\tau^2/\log(1/\tau)\to c\in(0,\infty)$, put $\alpha=v/u$ and write $F(b)=\min(\kappa,\rho+b/c)$. For positive rational $\alpha$ the rate $-\log S_N/(N\tau^2)$ tends to $F(2)$. For irrational $\alpha$ let $\nu$ be its irrationality exponent, the supremum of $w$ for which $|\alpha-p/q|<q^{-w}$ has infinitely many reduced rational solutions. The full set of subsequential rates is the closed interval

$$
\left[F\!\left(2+\frac{2}{\nu-1}\right),F(4)\right],
\qquad \frac1{\infty-1}=0 .
$$

For $a=1/2,\rho=1,c=1/10$ the single-detector calibration gives $\kappa>50$. Equal gains then give $21$, a ratio of $\sqrt2$ gives $41$, and a Liouville ratio realizes every subsequential rate in $[21,41]$. For $\sqrt2$, the inequality $|p^2-2q^2|\ge1$ and Dirichlet approximation give $\nu=2$. At the fixed delay $\tau=1/16$ with ratio one, the first zero above the first joint-return centre is zero 50, with $0.2206289<d_g^\tau<0.2206290$. For ratio $\sqrt2$ at index $k=70$ the first zero above the selected centre is zero 12,748 with $0.0524147<d_g^\tau<0.0524148$. [Rate calibration](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7296984808) · [Numbered-zero enclosures and paired rates](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297482829)

## Counting simultaneous returns

Put $L=\log(1/\tau)$ and let $Q(x)=\min\{k\ge1:\|k\alpha\|\le x\}$, with distance to the nearest integer. Fix $D>0$. If $|u\tau g|>\pi$ and $d_g^\tau\le D$, both squared sines are bounded by $1-q_g$. The ordinate is therefore within a fixed distance of $2\pi k/(u\tau)$ with $k\ne0$ and $\|k\alpha\|\le C_D\tau$. The first positive index is at least $M=Q(2C_D\tau)$ and distinct positive indices are at least $M$ apart. Riemann–von Mangoldt gives $O_D(\log(2+|k|/\tau))$ zeros per band, each of mass $O(\tau^2/k^2)$. Dirichlet gives $M=O_D(1/\tau)$. Summing with the index spacing bounds the total mass of these exceptional ordinates by $\delta_D\ll_D\tau^2L/M^2$.

For a lower bound fix $\epsilon>0$ and take $k=Q(b\tau)$ with a sufficiently small constant $b>0$. In a sufficiently narrow interval of fixed positive width about $2\pi k/(u\tau)$, both sines have magnitude at most $\tau\sqrt{\epsilon/2}$, hence $d_g^\tau\le\epsilon$. The RH error in the zero count is $O(\log T/\log\log T)$ at height $T$. The interval contains at least a constant times $\log(k/\tau)$ zeros with multiplicity, giving preparation mass at least a constant times $\tau^2 L/k^2$. [RH estimate for the zero-counting remainder](https://doi.org/10.1007/s00208-012-0876-z)

## From return bands to the survival exponent

Suppose $\log Q(h\tau)/L\to s$ for each fixed $h>0$. Starting in the lower-bound band and retaining that draw for the full run costs at most $(2+2s)/c+\rho+\epsilon$ in the limiting exponent. Let $\epsilon\downarrow0$. Restricting all draws to a finite set of ordinates and then exhausting the spectrum gives the other upper bound $\kappa$ as in the single-detector calculation. For the reverse inequality use the one-step operator $T=(1-r)\operatorname{diag}(q_g)+r|\sqrt q\rangle\langle\sqrt q|$ on $L^2(\mu_a)$. If $\kappa>\rho$, take $\rho<h_0<\kappa$ and $D>h_0-\rho$. In the principal strip, bounded scaled killing forces bounded $|g|$ by the sine bound for the first detector. Outside the exceptional set we thus have $d_g^\tau\ge\min(D,\min d_g-o(1))$. Dominated convergence in the rank-one equation bounds the compressed norm by $1-h_0\tau^2$. The exceptional block has norm at most $1-r+r\delta_D$ and the off-diagonal block at most $r\sqrt{\delta_D}$. The two-sector comparison of the single-detector calculation gives, for $t=(N-1)\tau^2$,

$$
S_N\ll e^{-h_0t}+\delta_D e^{-(\rho-O(\delta_D))t}.
$$

Taking $h_0\uparrow\kappa$ gives the lower limiting rate. For $\kappa\le\rho$ the full rank-one equation at any test rate below $\kappa$ suffices. The resulting rate is $F(2+2s)$. For varying return scales the two mass inequalities apply separately to confine all possible limits.

## Continued fractions and the closed interval of rates

For a rational ratio, $Q$ is eventually its reduced denominator. For an irrational ratio, write $q_n$ for its convergent denominators and $s_0=1/(\nu-1)$. Best approximation gives $(q_n+q_{n+1})^{-1}<\|q_n\alpha\|<q_{n+1}^{-1}$ and $\min_{1\le j<q_n}\|j\alpha\|=\|q_{n-1}\alpha\|$. In particular $s_0=\liminf\log q_n/\log q_{n+1}$, by applying the inequalities between consecutive convergents and using the convergents themselves to attain the approximation exponent. For each fixed $h>0$, the definition of the exponent and Dirichlet approximation give $s_0-o(1)\le\log Q(h\tau)/L\le1+o(1)$. Thus no limiting rate falls outside the stated interval.

Take $\tau=e^{-\sqrt{\log q_n}}/q_n$. Every fixed multiple eventually lies below $\|q_{n-1}\alpha\|$, and the all-scale upper bound then gives the endpoint $s=1$. For $s_0<s<1$ select a subsequence with $\log q_n/\log q_{n+1}<s-\eta$ for some $\eta>0$. At $\tau=q_n^{-1/s}$, each fixed multiple eventually lies between $\|q_n\alpha\|$ and $\|q_{n-1}\alpha\|$, so $Q(h\tau)=q_n$ and the exponent tends to $F(2+2s)$. A diagonal subsequence reaches the lower endpoint. When $s_0=1$ both bounds already agree. [Full return-scale proof](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297482829)
