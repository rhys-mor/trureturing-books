# Determinant holonomy of the periodic-time Wilson reference

Use the four-dimensional mass-$-1$ Wilson reference of Chapter 7 with gauge group $S(U(3)\times U(2))$ and full one-generation matter space $W=E_5\oplus(\Lambda^2E_5)^*$. Each spatial direction and the time direction has two sites, with periodic spin conditions in all four directions. Set every time link to the identity. At every site take the three spatial links to be $U_i=\operatorname{diag}(C_i,V_i)$, where

$$
C_1=C_2=I_3,\quad C_3=e^{2\pi i/3}I_3,\qquad
V_i=a_iI+i\sqrt{1-a_i^2}\,\sigma_i,\qquad (a_1,a_2,a_3)=(a,a,w).
$$

Traverse counterclockwise the boundary of the square of half-width $1/8192$ centered at $(7/8,1/4)$ in the $(a,w)$ plane. The spatial links rotate about three distinct Pauli axes and produce static plaquette curvature. At the center the maximum weak plaquette deviation is $\max_{i<j}\|I-V_iV_jV_i^{-1}V_j^{-1}\|_{\rm op}=15/16$. [Chapter 7 reference kernel and Pauli plaquette formula](ch07-s02-lattice-weyl-and-taste-matching.md)

**How does winding enter parallel transport?** `ARGUED` The temporal momenta are $0,\pi$. In the two-spin identification of Chapter 7, set $E_+=\ker(i\gamma_5\gamma_t-I)$ and $B=(\gamma_5H_0)|_{E_+}$. On a gapped loop the unitary polar factor of $B$ given by $q=B(B^*B)^{-1/2}$ gives the positive frame $v\mapsto(v+\gamma_5qv)/\sqrt2$. In its determinant section the connection form is $\tfrac12\operatorname{tr}(q^*dq)$. Since $\det q=\det B/|\det B|$, parallel transport has holonomy $(-1)^{\operatorname{wind}\det B}$. The $\pi$ block satisfies $\operatorname{Re}B_\pi\ge I$. It contracts to the identity through invertible matrices and contributes holonomy $+1$.

**Which spatial block winds?** The spatial links are constant, so the blocks are indexed by three momentum signs $s_i=\pm1$. In the $(1,1,1)$ block of the uncolored weak doublet, put $b=\sqrt{1-a^2}$, $c=\sqrt{1-w^2}$ and $M=2-2a-w$. The two-spin matrix is

$$
B=M I+i[b(\sigma_1\otimes\sigma_1+\sigma_2\otimes\sigma_2)+c\sigma_3\otimes\sigma_3].
$$

The three Pauli tensor products commute and multiply to $-I$, so the four eigenvalues have imaginary parts $2b-c,c,c,-2b-c$. Only $M+i(2b-c)$ vanishes in the square. Its zero satisfies $w=2-2a$ and $4(1-a^2)=1-w^2$, with unique solution at the center. The real Jacobian of $(a,w)\mapsto(M,2b-c)$ there has determinant $-16\sqrt{15}/15$. For the specified traversal and Clifford convention this branch has winding $-1$.

Write $x=a-7/8,\ y=w-1/4$. The identities $8x=-(2b-c)(2b+c)-M(w+2-2a)$ and $y=-M-2x$ give $\max(|x|,|y|)\le(\sqrt{34}/4)|M+i(2b-c)|$, using $2b+c<3$ and $|w+2-2a|<1$ throughout the square. The singular value of this branch on the boundary is therefore at least $4/(8192\sqrt{34})$. For the other seven spatial signs the real part of the uncolored block at the center is at least $1/2$.

**The sign for a full generation.** In the three colored weak doublets of $(\Lambda^2E_5)^*$, pseudoreality of the weak representation gives the same two-spin expression with the third link multiplied by $e^{-2\pi i/3}$. `CERT` At the center, exact evaluation over all eight momentum signs gives minimum squared determinant $|\det B|^2$ equal to $211/4096$. The four-dimensional blocks have norm at most $5$, so their least singular value is at least $\sqrt{211/4096}/125$. Each weak link has derivative of norm $1/\sqrt{1-a_i^2}$ with respect to its parameter. The total variation of the three directional links from the center to any point of the square is less than $6/8192$. The colored blocks and the other uncolored blocks therefore stay gapped throughout the square. Weak singlets see commuting flat links with free gap at least one. All these invertible blocks have determinant winding zero.

The determinant winding of the full generation is odd and its Kato holonomy on the boundary is $-1$. The graph frame itself gives a unit determinant section, while parallel transport changes the phase on return to the base point. Three identical generations still have holonomy $-1$. [Exact spatial blocks, Jacobian and plaquette deviation](https://github.com/the-omega-institute/trureturing-books/issues/4069#issuecomment-7296215323)
