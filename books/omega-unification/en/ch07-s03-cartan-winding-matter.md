# Identifying a matter representation from Cartan windings

Which left-handed matter content can give the observed static Wilson winding form? Assume the compact group $G=S(U(3)\times U(2))$, total complex dimension fifteen, and arbitrary finite-dimensional unitary irreducible summands, including neutral singlets. For the determinant-one diagonal flux and toron vectors $m,n$ assume the winding form $4\sum_{a=1}^5m^a\cdot n^a$. Require cancellation of the local gauge and mixed gravitational-hypercharge anomalies. Exactly three representation classes meet these observations. A directed hypercharge phase and a complex trace can distinguish all three. The choice of representation uses these observational inputs. Deriving the matter action and its calibration requires further dynamics. [Cartan flux-winding law](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297733764)

## From 53 multisets to three matter spectra {#ou-cartan-matter-candidates}

Use integral charge $Q=6Y$ and label a summand $(R,w)_Q$ by its colour representation and weak dimension $w=n+1$. The covering map $(C,V,h)\mapsto(h^{-2}C,h^3V)$ imposes $2t-3n+Q\equiv0\pmod6$, where $t$ is the colour triality. Squaring the colour coroot $(1,-1,0,0,0)$, weak coroot $(0,0,0,1,-1)$ and integral hypercharge $(-2,-2,-2,3,3)$ in the observed form gives the trace budgets $8,8,120$. Mixed simple-factor traces vanish. The invariant quadratic form on each simple factor is unique up to scale, so these three traces determine the full form. The physical weak and hypercharge generators have traces of their squares equal to $2,10/3$, giving the ratio $5/3$. Converting it to a gauge kinetic term would require a dynamical normalization and threshold corrections.

For colour highest weight $(p,q)$ and dimension $d=(p+1)(q+1)(p+q+2)/2$, the colour coroot trace before weak multiplicity is $d(p^2+q^2+pq+3p+3q)/6$. A sextet already contributes ten and an adjoint twelve. Only $1,3,\bar3$ remain. The weak coroot trace is $wn(n+2)/3$ before colour multiplicity, restricting $w$ to $1,2,3$. The hypercharge contribution is $dwQ^2$. The three trace budgets and the quotient congruence leave fourteen irreducible rows. Enumerate their multisets by adding one row at a time in nondecreasing row order, discarding a branch when any trace or the dimension exceeds its budget. There are 53 multisets attaining the required four totals.

Impose the anomalies successively in the order $SU(3)^3,SU(3)^2U(1),SU(2)^2U(1),U(1)^3$ and mixed gravity. The surviving counts are $15,9,5,3,3$. The colour cubic term has opposite signs on the fundamental and its conjugate. The next two terms multiply the corresponding coroot traces by $Q$. The last two sum $dwQ^3$ and $dwQ$. The weak global sign is also trivial in all three cases since the weak trace divided by two is four. The resulting lists are $W$, $\overline W$ and $W'$, with

$$
\begin{aligned}
 W &= (3,1)_{-2}+(1,2)_3+(3,1)_4+(\bar3,2)_{-1}+(1,1)_{-6},\\
 W'&= (3,1)_{-2}+(\bar3,1)_2+(3,1)_4+(\bar3,1)_{-4}+(1,3)_0 .
\end{aligned}
$$

Here $W=E_5\oplus(\Lambda^2E_5)^*$, while $W'$ contains two vectorlike colour pairs and a real neutral weak triplet. The weak centre has traces $-1,-1,15$ in that order. The oriented hypercharge characters are $\chi_W(h)=3h^{-2}+2h^3+3h^4+6h^{-1}+h^{-6}$, its conjugate, and $\chi_{W'}(h)=3(h^{-2}+h^2+h^4+h^{-4})+3$. Their values at $h=i$ are respectively $-1-8i,-1+8i,3$. A measurement of magnitude alone gives $\sqrt{65}$ for both conjugate spectra.

## Preparing the oriented phase with two gates

In the 64-gate clock each left and right letter is a signed rotor $(1\pm i\pm j\pm k)/2$. Its six signs label a gate by multiplying the primes $2,3,5,7,11,13$ in the positive positions. Apply gate $30030$ followed by $6$. Their signs are $(+++,+++)$ and $(++-,---)$. Multiplying the second rotor into the first on each side gives the directed pair $(i,1)$, acting by left multiplication by $i$. In the doubled integer Hurwitz representatives the two numerator products are $4i,4$. No single gate has right rotor one, since every right letter has real part $1/2$. [Native Hurwitz rotor definitions](https://github.com/the-omega-institute/trureturing/blob/a93ac745c3afb58d6ec61d9a0a8ba002948f43b7/src/OmegaMath/Matrix/Mat2/Hurwitz.lean)

Of the 4096 ordered gate pairs, 32 give $(i,1)$ and 32 give $(-i,1)$. For a first left rotor $g$, the second must be $i\bar g$ to give the positive orientation. Four of the eight choices for $g$ yield an allowed second letter. Each first right rotor has exactly one inverse among the eight right letters. The count for the negative orientation is the same. Under RH, when positive zeta zeros up to $T$ are counted with analytic multiplicity, the six-prime two-step word law gives each oriented class frequency $(1/128)(1+O(1/\log T))$. To obtain a word from a zero of ordinate $\gamma$, read the six signs of $\cos(\gamma\log p)$ for the first gate and of $\cos(2\gamma\log p)$ for the second. The first negative preparation is zero 4 with labels $(5,1001)$. The first positive one is zero 70 with labels $(6,2002)$. [Individual gate-word law](ch03-s04-s16-individual-gate-word-frequencies.md) · [Indexed zero check and exact character enumeration](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7297966168)

To use the clock as the matter test, calibrate its signed $U(1)$ orientation against hypercharge holonomy in the covering map, and read the complex trace of transport on the entire fifteen-dimensional multiplet. Reversing that calibration interchanges the two conjugate spectra. The gate counts and indexed zeros specify the clock preparation. The coupling and the trace measurement are additional inputs to the proposed experiment.

## Identifying three copies in 45 dimensions {#ou-cartan-three-copies}

Take any complex 45-dimensional left-handed representation of the same quotient group. Assume the full Cartan winding form $12\sum_a n^a\cdot m^a$ and the same anomaly cancellations. The square traces for the colour coroot, weak coroot and integral hypercharge are now $24,24,360$. No generation labels are supplied. Use the same directed phase $i$ prepared at zero 70 for two experiments. Couple it first to integral hypercharge alone, then to the colour coroot $C=\operatorname{diag}(i,-i,1)$ with trivial weak and hypercharge holonomies. If the hypercharge trace is $-3-24i$, exactly two spectra survive. Both contain

$$
3(\bar3,2)_{-1}+3(1,2)_3+3(1,1)_{-6}.
$$

The complementary summands are either $3(3,1)_{-2}+3(3,1)_4$ or $(6,1)_2+(\bar3,1)_{-4}+6(1,1)_0+3(1,1)_6$. The former gives $3W$. The latter contains a colour sextet. The colour traces at the chosen phase are $21$ and $25$, respectively. Thus the ordered observations $(-3-24i,21)$ select $3W$ from all representations under the stated dimension, winding and anomaly assumptions.

To see why only two remain, a weak irrep of dimension $w$ contributes $dw(w^2-1)/3$ to the weak trace, where $d$ is the colour dimension. The quotient condition makes $Q$ odd exactly for even $w$. A weak doublet then contributes at most its dimension to the magnitude of the imaginary hypercharge trace, equal to its weak square-trace cost. Higher weak irreps use strictly more of the weak budget than they can contribute to that magnitude. The observed imaginary part $-24$ saturates the weak budget. Therefore all weak nontrivial summands are doublets of total dimension 24, each with $Q\equiv3\pmod4$. Among the 21 weak singlet components the real part $-3$ fixes nine with $Q\equiv0\pmod4$ and twelve with $Q\equiv2\pmod4$.

The colour cutoff leaves $1,3,\bar3,6,\bar6,8$, with square-trace costs $0,2,2,10,10,12$ before weak multiplicity. The decuplet already costs 30. The corresponding cubic anomaly indices are $0,1,-1,7,-7,0$ in fundamental units. The inequality $dwQ^2\le360$ makes the list finite. Enumerate doublet multisets of dimension 24 with vanishing mixed weak anomaly and singlet multisets with their two dimension counts. Join them when their colour and hypercharge costs add to the required budgets and their anomaly vectors cancel. This gives the two spectra above.

Subtracting the pure hypercharge character of $3W$ from the sextet alternative gives $3h^{-4}(h^2-1)^4(h^2+1)$, which vanishes at every integer power of $i$. The pure weak characters are also identical. For colour holonomy $\operatorname{diag}(z,\bar z,1)$, the fundamental and its conjugate have trace $s=1+z+\bar z$ and the sextet has trace $s^2-s$. The two spectra's difference on this subgroup is $(s-3)^2$, equal to four at $z=i$. The pure colour measurement by itself allows overall complex conjugation. Both couplings and the orientation of the hypercharge trace are part of the identification. [Character polynomials and exhaustive 45-dimensional enumeration](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7298042746)

## Three measurements at order three identify any number of copies {#ou-cartan-cubic-identification}

Let $V$ be a finite-dimensional unitary representation of $S(U(3)\times U(2))$. The dimension $15N$ and the sum $16N$ of squared weight lengths, counted with multiplicity, are given. The lengths use the Euclidean metric on the trace-zero plane in five coordinates. The following three complex traces identify $V$ with $N$ copies of $W$ for every integer $N\ge1$. Set $\omega=e^{2\pi i/3}$ and use each exponent tuple as the powers of $\omega$ on the three colour and two weak channels.

| Setting | Exponent tuple | Trace |
|---|---|---|
| $A$ | $(0,0,0,1,2)$ | $3N$ |
| $B$ | $(0,0,1,1,1)$ | $-3N$ |
| $C$ | $(1,1,1,1,2)$ | $N(-3+9i\sqrt3)/2$ |

The weights lie in $P=\mathbb Z^5/\mathbb Z(1,1,1,1,1)$. For an integral lift $v$, put $E(v)=5\|v\|^2=\sum_{j<k}(v_j-v_k)^2$, where the norm projects away the mean of the coordinates. The weights of $W$ are the five $e_a$ and the ten $-e_a-e_b$ with $a<b$. Their energies are four and six. Every nonconstant integral vector has at least four unequal pairs, so the shortest nonzero lattice vector has length $2/\sqrt5$. Each target weight has length strictly below half the minimum spacing in $3P$. It is therefore the unique shortest lift of its residue, and the fifteen target residues are distinct.

With all cubic settings, finite Fourier inversion on the 81 elements of $P/3P$ recovers the multiplicity of each residue. Weyl symmetry and conjugation leave eleven nonidentity settings to measure. The target total energy forces every lift to be shortest. Restriction to a maximal torus determines the character of a compact connected group. At order two, $W$ and its conjugate have identical real traces and squared lengths. [Fourier reconstruction, native gate count and indexed zero](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7298146798)

To reduce the eleven settings to three, let $R_s(v)$ and $I_s(v)$ be twice the real part and $2/\sqrt3$ times the imaginary part of the mean of $\omega^{s\cdot v}$ over the distinct permutations of the setting by $S_3\times S_2$. Use the linear combination
$$
L=(3R_A-30R_B+12I_B+3R_C+59I_C)/9 .
$$
For each of the 20 Weyl orbits in $P/3P$, minimize $E$ over its lifts. At a minimum, changing any coordinate by three in either direction gives $|v_i-\bar v|\le6/5$. A common shift puts the entries in $\{0,1,2\}$, so 243 tuples suffice for the calculation. The minimum of $E-L$ is zero on the five target orbits and at least $8/3$ elsewhere. In each orbit all weights have equal multiplicity under Weyl permutations. The three observed traces thus give $\sum L=80N=\sum E$. Equality forces the five target orbits and their shortest lifts. On these orbits the rows $(1,R_A,I_A,R_B,I_B,R_C,I_C)$ have rank five, fixing all five multiplicities.

Fewer settings cannot give a uniform test with these inputs. Already at $N=132$, each of the 55 pairs among the eleven settings admits an inequivalent representation with the same dimension, total weight norm and two complex traces. The finite certificate lists an integral change of irreducible multiplicities for every pair. Its negative coefficients remove at most 132 copies of each summand of $W$ and its six changes of measured real numbers vanish. Repeated settings impose fewer equations. For an adaptive choice, use the pair chosen on $132W$ to obtain an alternative with both replies identical. [Rational separation, rank calculation and 55 integer counterexamples](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7298282614)

The three settings use one directed phase. With $(i+j+k)/\sqrt3$ as the positive imaginary unit, $g=(1+i+j+k)/2$ has $g^2=(-1+i+j+k)/2=\omega$. At the 3537th positive zeta zero the two clock gates have labels $(30,30030)$ and signed product $(g^2,1)$. Eight of the 4096 ordered gate pairs give this product. The RH word-frequency law assigns it mass $(1/512)(1+O(1/\log T))$. Coupling powers of this phase to the five Cartan channels requires an orientation calibration. The dimension, quadratic weight and trace values are inputs to the identification. Their dynamical selection remains open. [Two-harmonic gate-word law](ch03-s04-s16-individual-gate-word-frequencies.md) · [Signed product and first indexed preparation](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7298146798)
