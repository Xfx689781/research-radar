# Research digest · 2027-01-01
<!-- {% raw %} -->

New papers posted from about 2026-12-31 to 2027-01-01 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Free boundary structure in a fully nonlinear long-range segregation model](https://arxiv.org/abs/2612.50167)** (Partial differential equations): We study the free boundaries arising in the strong competition limit of a fully nonlinear long-range segregation model, in which diffusion is governed by the negative Pucci operator and competing populations interact over a fixed distance $R>0$.
- **[Quantum Machine Learning through Quantum Jumps with Provable Guarantees](https://arxiv.org/abs/2612.50858)** (Quantum information and computing): Machine learning has attracted considerable interest as a potential application of quantum computing.
- **[Learning Fixed Points of Cell-Fate Landscapes by Exact Modular Assembly](https://www.biorxiv.org/content/10.64898/2026.12.31.777695v1)** (Computational and systems biology): Stable fixed points of gene regulatory networks (GRNs) define cellular phenotypes, and unstable fixed points shape the transitions between them.

## Probability

### [Nonparametric estimation of interaction potentials in fractional particle systems and the impact of the initial distribution](https://arxiv.org/abs/2612.50948)
*Chiara Amorino, Yasan Odeh, Radomyra Shevchenko* · `math.ST` · arXiv:2612.50948v1 · relevance 0.20

- **In one sentence**: We study nonparametric estimation of the drift function in interacting particle systems driven by independent fractional Brownian motions with Hurst parameter $H\in[1/2,1)$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study nonparametric estimation of the drift function in interacting particle systems driven by independent fractional Brownian motions with Hurst parameter $H\in[1/2,1)$. We observe continuously the trajectories of $N$ interacting particles over a finite time interval and construct a projection estimator for a general measure-dependent drift. Our first result provides an oracle-type risk bound and relies on a new concentration inequality for the empirical Gram matrix, established through Malliavin calculus. We then specialize to convolution-type interactions, $b(x,\mu)=(\varphi\star\mu)(x)$, and investigate the estimation of the interaction potential $\varphi$ in $L^2(\mathbb T)$. The main difficulty is that convolution can make the inverse problem severely ill-conditioned: the relevant Gram matrix is governed by the Fourier coefficients of the evolving mean-field distribution. We show how to control this degeneracy by exploiting the Fourier decay of the initial distribution and choosing an observation horizon that shrinks with the projection dimension. This yields polynomial convergence rates for suitable initial distributions, whereas Gaussian initial distributions lead to logarithmic rates. Finally, since the theoretical estimator involves an unobservable Skorohod integral, we construct a computable approximation by exploiting the short-time behaviour of the Malliavin derivative. We prove that this second estimator inherits the $L^2$-consistency of the theoretical one.

</details>

### [Smoluchowski-Kramers Approximation Meets Khasminskii Averaging Principles in Nonequilibrium Random Environments II](https://arxiv.org/abs/2612.49809)
*Hongjiang Qian, George Yin* · `math.PR` · arXiv:2612.49809v1 · relevance 0.19

- **In one sentence**: This work studies the simultaneous Smoluchowski-Kramers approximation in conjunction with Khasminskii's averaging principle for Langevin dynamics in nonequilibrium random environments characterized by fast-varying first-order stochastic differential equations, which yields a fully coupled fast-slow… (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This work studies the simultaneous Smoluchowski-Kramers approximation in conjunction with Khasminskii's averaging principle for Langevin dynamics in nonequilibrium random environments characterized by fast-varying first-order stochastic differential equations, which yields a fully coupled fast-slow stochastic system. Utilizing the Poisson equation associated with an Ornstein-Uhlenbeck process, it is proven that the slow component converges weakly by analyzing the associated martingale problem.

</details>

## Differential geometry

### [Complete embedded minimal surfaces in solid tori](https://arxiv.org/abs/2612.50944)
*Huixin Tan, Lixin Xiao, Wenjiao Yan* · `math.DG` · arXiv:2612.50944v1 · relevance 0.29

- **In one sentence**: We construct a complete orientable minimal surface without boundary properly embedded in the interior of a solid torus in $\mathbb R^3$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We construct a complete orientable minimal surface without boundary properly embedded in the interior of a solid torus in $\mathbb R^3$. The surface has infinite genus and a single end whose limit set is the entire boundary torus. This settles the classical Calabi-Yau existence problem for embedded minimal surfaces, confirming the conjecture of Mart\'in, Meeks, Nadirashvili, P\'erez and Ros.

</details>

### [Existence and generic density of minimal surfaces in high codimension](https://arxiv.org/abs/2612.50349)
*Huy The Nguyen* · `math.DG` · arXiv:2612.50349v1 · relevance 0.26

- **In one sentence**: We show that every closed Riemannian manifold of dimension $n\ge4$ admits at least two closed branched minimal immersions with distinct images. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We show that every closed Riemannian manifold of dimension $n\ge4$ admits at least two closed branched minimal immersions with distinct images. Furthermore, in every prescribed conformal class, a comeagre set of smooth metrics admits infinitely many geometrically distinct closed minimal surfaces with dense union. These surfaces are embedded in dimensions five and above. In dimension four each is embedded except at finitely many transverse double points.

</details>

## Partial differential equations

### [Free boundary structure in a fully nonlinear long-range segregation model](https://arxiv.org/abs/2612.50167)
*Howen Chuan, Stefania Patrizi, Monica Torres* · `math.AP` · arXiv:2612.50167v1 · relevance 0.24

- **In one sentence**: We study the free boundaries arising in the strong competition limit of a fully nonlinear long-range segregation model, in which diffusion is governed by the negative Pucci operator and competing populations interact over a fixed distance $R>0$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the free boundaries arising in the strong competition limit of a fully nonlinear long-range segregation model, in which diffusion is governed by the negative Pucci operator and competing populations interact over a fixed distance $R>0$. Building on our previous work, where convergence to a segregated configuration with supports separated by at least $R$ was established, we first show that this separation is sharp: every free boundary point lies at distance exactly $R$ from the support of a competing population. In dimension two, we study both the regular and singular sets of the free boundary. We prove that, at distance greater than $R$ from $\partial\Omega$, the singular set is finite, while the regular set is relatively open in the free boundary and is locally a $C^1$ curve. Under additional local regularity assumptions on the regular free boundary, we also show that two free boundary points realizing the distance $R$ have the same asymptotic opening angle. Finally, in arbitrary dimension, we establish local Lipschitz estimates for the limiting functions that are uniform in $R$. As a consequence, as $R\to0^+$, the long-range limiting problem converges, up to subsequences, to the corresponding adjacent segregation free boundary problem.

</details>

### [Long-time behaviour of a nonlocal free boundary problem in a spatially periodic environment](https://arxiv.org/abs/2612.49891)
*Wenjie Ni* · `math.AP` · arXiv:2612.49891v1 · relevance 0.18

- **In one sentence**: We consider the Fisher--KPP nonlocal diffusion model with two free boundaries in a spatially periodic environment, which is allowed to be unfavourable to the species in some regions, where such a model was introduced by Cao, Du, Li and Li \cite{cao} for homogeneous environments. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We consider the Fisher--KPP nonlocal diffusion model with two free boundaries in a spatially periodic environment, which is allowed to be unfavourable to the species in some regions, where such a model was introduced by Cao, Du, Li and Li \cite{cao} for homogeneous environments. For the initial function $\tau u_0$ with $\tau>0$, a complete classification of the long-time behaviour is obtained in terms of a critical value $\tau_L\in[0,\infty]$ of $\tau$, which depends continuously on the spatial period $L$. We also find that the period has a decisive influence on the dynamics: by varying $L$ alone, the long-time behaviour may change infinitely many times between spreading and vanishing. Moreover, we show that the spreading speeds depend continuously on $L$, and obtain their limits as $L\to0$ and as $L\to\infty$.

</details>

## Harmonic analysis

### [Deterministic Kernel-Energy-Adapted Sampling for Subspaces Spanned by Wavelets](https://arxiv.org/abs/2612.50267)
*Gil Shabat, Amir Averbuch* · `math.NA` · arXiv:2612.50267v1 · relevance 0.17

- **In one sentence**: The classical Shannon-Nyquist sampling theorem can be viewed as a special case of a Reproducing Kernel Hilbert Space (RKHS) framework in which reconstruction depends on the chosen basis and on sample locations determined by the reproducing kernel. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The classical Shannon-Nyquist sampling theorem can be viewed as a special case of a Reproducing Kernel Hilbert Space (RKHS) framework in which reconstruction depends on the chosen basis and on sample locations determined by the reproducing kernel. We develop this framework for a finite-dimensional subspace spanned by compactly supported wavelets, denoted as a wavelet subspace. Because the reproducing kernel diagonal is highly non-uniform for non-Haar wavelets, uniform sampling at the critical rate produces nearly singular frame operators. We propose a deterministic, optimization-free sampling algorithm that places $M$ samples at equal-probability quantiles of the normalized kernel energy density. It reduces to uniform sampling in the Fourier (Shannon) case, and to the midpoint grid, an instance of the optimal semi-uniform family, for Haar wavelets. For Haar wavelets, we prove via a parallelogram-law induction that semi-uniform sampling yields a tight frame. More generally, we establish that a quadrature-weighted frame operator derived from the sampling density satisfies an $O(N^2/M^2)$ near-tightness bound for an $N$-dimensional wavelet subspace, extending the Haar result to sufficiently regular wavelets, recovering exact tightness for Haar as a special case, and guaranteeing a non-degenerate frame whenever the kernel energy is bounded away from zero. Numerical experiments across five wavelet families demonstrate condition-number improvements over uniform sampling of up to 5 orders of magnitude at critical rates, enabling stable reconstruction where uniform sampling fails.

</details>

### [On a rank-one Dunkl framework for a discrete laplacian](https://arxiv.org/abs/2612.49289)
*Alberto Arenas-G\'omez, Edgar Labarga-Varona* · `math.CA` · arXiv:2612.49289v1 · relevance 0.14

- **In one sentence**: We develop a harmonic analysis framework associated with a rank-one discrete Dunkl laplacian on $\mathbb{Z}$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We develop a harmonic analysis framework associated with a rank-one discrete Dunkl laplacian on $\mathbb{Z}$. For every parameter $k>-1/2$, we construct an intertwining operator relating the discrete Dunkl operators to the ordinary forward and backward difference operators. The associated discrete Dunkl kernel is explicitly expressed in terms of Jacobi polynomials. For $-1/2<k<1/2$, we establish orthogonality and completeness with respect to an explicit measure on $\mathbb{T}$, allowing us to introduce a discrete Dunkl-Fourier transform.

</details>

## Complex analysis

### [Spherical Beltrami Tensors: A Representation of Spherical Bijections for Map Compression and Cortical Registration](https://arxiv.org/abs/2612.49405)
*Zhehao Xu, Lok Ming Lui* · `cs.CV` · arXiv:2612.49405v1 · relevance 0.08

- **In one sentence**: Spherical bijections enable the transfer and comparison of surface measurements on closed genus-zero structures in medical imaging and geometry processing. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Spherical bijections enable the transfer and comparison of surface measurements on closed genus-zero structures in medical imaging and geometry processing. Compact storage and accurate registration under missing or lesioned surface geometry remain challenging, as manipulating vertex coordinates without geometric constraints can distort local geometry and introduce foldovers. We propose the spherical Beltrami tensor (SBT), a representation that encodes, on a pair of disk charts, the local geometric distortion of spherical quasiconformal mappings without requiring overlapping coordinate charts. We prove a one-to-one correspondence between weldable SBT equivalence classes and spherical quasiconformal homeomorphisms up to M\"obius post-composition, and develop welding-based reconstruction algorithms under three-point normalization and multiple soft landmarks. Building on this representation, we derive a cosine--Fourier spectral compression scheme with perturbation error bounds. For cortical surface registration, we predict SBT fields and soft landmarks from complete or partially observed cortical geometry, which are used to reconstruct a bijective map for parcellation and sulcal landmark transfer. Experiments on synthetic and cortical surface datasets demonstrate fold-free reconstructions across all compression and registration benchmarks while achieving lower compression error and faster, more accurate cortical registration and anatomical transfer than competing baselines.

</details>

### [Representing systems in the Drury--Arveson space](https://arxiv.org/abs/2612.50463)
*Timur Batenev* · `math.CV` · arXiv:2612.50463v1 · relevance 0.07

- **In one sentence**: We construct representing systems of reproducing kernels in the Drury--Arveson space of two variables. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We construct representing systems of reproducing kernels in the Drury--Arveson space of two variables. Our construction is based on discretization of an integral representation of functions over the unit sphere.

</details>

## Operator algebras and spectral theory

### [GP-Crystallization of ${U}_{q,\mathbbm{1}}(n)$, ${U}_{q,\Theta}(3)$](https://arxiv.org/abs/2612.51090)
*Manabendra Giri* · `math.QA` · arXiv:2612.51090v1 · relevance 0.18

- **In one sentence**: The crystallization of quantum groups provides a framework for studying the limiting structures of quantized function algebras as the deformation parameter tends to zero. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The crystallization of quantum groups provides a framework for studying the limiting structures of quantized function algebras as the deformation parameter tends to zero. In this paper, we investigate the crystallization of quantum unitary groups, focusing on both the standard quantum unitary group $U_q(n)$ and its multiparameter deformation $U_{q,\Theta}(3)$. For the standard quantum unitary group, we study the limiting behaviour of its irreducible representations as $q\to 0^+$. By establishing the existence of suitable operator-norm limits of the matrix generators, we obtain the defining relations of the crystallized $C^*$-algebra $C(U_0(n))$. We further describe its irreducible representations in terms of the corresponding representations of $C(SU_0(n+1))$ and establish that $C(U_0(n))$ is a type-I $C^*$-algebra. We also construct a comultiplication and counit on this algebra, making it a $C^*$-bialgebra, and show that the resulting structure does not satisfy the axioms of a compact quantum group. We then consider the multiparameter quantum unitary group $U_{q,\Theta}(3)$. We investigate the limiting relations arising from the deformation and derive commutation relations involving the phase parameters. These relations provide the algebraic framework for studying the crystallized structure of the multiparameter quantum unitary group. Our results extend the study of crystallization of quantized function algebras of type $A$ to quantum unitary groups and provide a starting point for understanding how multiparameter deformations influence the algebraic structure at the crystallization limit.

</details>

### [Induced representations of operator spaces: The discrete case II](https://arxiv.org/abs/2612.50685)
*David P. Blecher* · `math.OA` · arXiv:2612.50685v1 · relevance 0.13

- **In one sentence**: Let $G$ be a discrete group with central subgroup $H$, and $X$ a real or complex central $H$-modular operator space. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $G$ be a discrete group with central subgroup $H$, and $X$ a real or complex central $H$-modular operator space. We continue the study of the induced operator space $X_G$ begun in two joint works, one with Kalantar and the other with Alam. If $(G,H)$ is admissible, Aut$_H(G)$ is amenable and $X$ is $H$-ergodically representable, then every reasonable $G$-ification of $X$ is standard. Hence if in addition $G$ is amenable, $X$ has a unique reasonable $G$-ification. We also extend to discrete groups most of the remaining results on $G$-ifications from the earlier paper with Kalantar. For example, we consider the analogue of the classical imprimitivity theorem, namely the problem of recognizing the $G$-ifications among $G$-modular operator spaces. We develop a theory of weak* $G$-ifications of dual operator spaces. Even for amenable groups certain features of the norm theory can fail, such as uniqueness of the weak* standard $G$-ification. However, we are usually able to obtain quite interesting variants. For example, for von Neumann algebras we obtain, without any amenability hypothesis, a largest $W^*$-algebra $G$-ification, given by a balanced weak* tensor product, and a smallest weak* standard one. The latter is characterized among weak* standard $W^*$-algebra $G$-ifications by faithfulness of the canonical conditional expectation.

</details>

## Algebra

### [Matching, interchangeable and totally compatible products on Lie algebras](https://arxiv.org/abs/2612.50612)
*Mykola Khrypchenko* · `math.RA` · arXiv:2612.50612v1 · relevance 0.22

- **In one sentence**: We propose two definitions of matching pairs of anti-commutative products depending on permutations of the two products, one based on the Jacobi identity and the other one on the Leibniz identity, which are Lie analogues of $\sigma$-matching associative products. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We propose two definitions of matching pairs of anti-commutative products depending on permutations of the two products, one based on the Jacobi identity and the other one on the Leibniz identity, which are Lie analogues of $\sigma$-matching associative products. We show that together they give rise to only two different notions: matching and total compatibility. We then study matching, interchangeable and totally compatible products on a Lie algebra $L$, treating separately the cases where $L$ is centerless and where $L$ is perfect. Whenever an inclusion between two of these classes is strict, we find the smallest dimension in which it is strict. We also show that all the matching products on a Lie algebra with trivial second scalar cohomology are Lie brackets determined by linear maps $[L,L]\to L$, and that in characteristic zero this remains true for perfect centerless Lie algebras of dimension at most $10$, while in dimension $11$ there is a matching product that is not determined by such a map. As a consequence, we describe all such products on finite-dimensional simple Lie algebras over an algebraically closed field of characteristic zero. We also give a complete description of matching, interchangeable and totally compatible products on the Witt algebra. Finally, for several classes of Lie algebras we classify the matching products up to isomorphism.

</details>

### [The Gelfand-Kirillov problem for reductive Lie algebras](https://arxiv.org/abs/2612.49999)
*Boris Gavrish* · `math.RT` · arXiv:2612.49999v1 · relevance 0.21

- **In one sentence**: Let $\mathfrak{g}$ be a finite-dimensional reductive Lie algebra over an algebraically closed field of characteristic zero. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $\mathfrak{g}$ be a finite-dimensional reductive Lie algebra over an algebraically closed field of characteristic zero. We prove that the fraction division ring of $U(\mathfrak{g})$ is a Weyl division ring over its centre if and only if every simple factor of $[\mathfrak{g},\mathfrak{g}]$ has type $A$. The same criterion holds for rational canonical coordinates on $\mathfrak{g}^*$. Both assertions persist under extension of scalars and adjunction of free canonical pairs.

</details>

## Representation theory

### [Zhu's algebra and $C_2$-cofiniteness of vertex operator algebras](https://arxiv.org/abs/2612.50767)
*Chongying Dong, Xu Gao, Li Ren et al.* · `math.QA` · arXiv:2612.50767v1 · relevance 0.16

- **In one sentence**: Let $V$ be a simple vertex operator algebra of CFT type with a finite set of strong generators. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $V$ be a simple vertex operator algebra of CFT type with a finite set of strong generators. We prove that $V$ is $C_2$-cofinite if and only if Zhu's algebra $A(V)$ is finite dimensional. As a consequence, $V$ is rational if and only if it is regular. If $V$ is also self-contragredient, then $V$ is rational if and only if $A(V)$ is finite dimensional and semisimple. For each closed point $p$ of the associated variety of $V$, we construct a simple M\"obius vertex algebra $\A_p$ and express its graded dimension in terms of the ranks of the bilinear forms $(a,b)\mapsto p(a_{n-1}b)$, $n\geq1$. By comparing the characters of $V$ and $\A_p$, we show that every such $p$ factors through $\gr A(V)$ if the class $[\omega]$ is algebraic in $A(V)$. In this case the canonical map $R(V)\to\gr A(V)$ induces an isomorphism after reduction. If $V$ is rational, we also estimate the dimensions of the associative algebras $A_n(V)$ and the bimodules $A_{n,m}(V)$.

</details>

### [The Higman ideal as a Weil representation](https://arxiv.org/abs/2612.49939)
*Liang Chang, You Qi, Yilong Wang* · `math.QA` · arXiv:2612.49939v1 · relevance 0.12

- **In one sentence**: Let $u_q(\mathfrak{g})$ be the small quantum group of a simply-laced simple Lie algebra $\mathfrak{g}$ at a root of unity $q$ of odd order $\ell$, under mild restrictions on $\ell$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $u_q(\mathfrak{g})$ be the small quantum group of a simply-laced simple Lie algebra $\mathfrak{g}$ at a root of unity $q$ of odd order $\ell$, under mild restrictions on $\ell$. The Lyubashenko--Majid projective representation of the modular group $\mathrm{SL}_2(\mathbb{Z})$ on the center of $u_q(\mathfrak{g})$ preserves the Higman ideal. We show that the representation on the Higman ideal is isomorphic to the projectivization of the Weyl group invariant part of the Weil representation associated to the weight lattice of $\mathfrak{g}$ modulo $\ell$. We also give an explicit linear lifting that is isomorphic to this invariant Weil representation itself. Consequently, the projective representation and all of its linear liftings have the congruence property.

</details>

## Number theory

### [Infinitely many primes of basic reduction for some abelian six-folds](https://arxiv.org/abs/2612.51196)
*Enoch Guo* · `math.NT` · arXiv:2612.51196v1 · relevance 0.17

- **In one sentence**: Let $E$ be an elliptic curve defined over a number field with at least one real embedding. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $E$ be an elliptic curve defined over a number field with at least one real embedding. Elkies proved, by a Euclid-style argument, that $E$ has infinitely many primes of supersingular reduction. Li, Mantovan, Pries, and Tang later extended this result to the family of smooth projective curves with affine equation $C_t: y^m=x(x-1)(x-t)$ for $m=5$, showing that the Jacobians of these curves have basic reduction at infinitely many primes. In this paper, we obtain the same result for the family where $m=7$. Note that while we adapt closely the methods of Li--Mantovan--Pries--Tang, we are able to retain our result not just for curves over $\mathbb{Q}$ but for curves defined over a number field with at least one real embedding (subject to a mild technical condition), much in the spirit of Elkies's original proof.

</details>

### [On the distribution of modular points on deformation spaces](https://arxiv.org/abs/2612.50741)
*Chengyang Bao, John Bergdall, Brandon Levin* · `math.NT` · arXiv:2612.50741v1 · relevance 0.13

- **In one sentence**: We study the distribution of modular forms on local deformation spaces of mod-$p$ Galois representations. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the distribution of modular forms on local deformation spaces of mod-$p$ Galois representations. We show an exact formula: the number of eigenforms on a component equals a weighted sum of the component's multiplicities along Breuil--M\'ezard cycles, together with global seed data defined in low weight and small conductor. The analysis is based on commutative algebraic properties of patched modules. Applying the analysis to local analogues of patched modules, and using the recent proof of the ghost conjecture, we also prove a lower bound on the number of components on crystalline deformation spaces for local mod-$p$ Galois representations that are reducible and sufficiently generic. In the case of non-split reducible representations, our bound implies the number of formally smooth components grows linearly in terms of Hodge--Tate weights.

</details>

## Algebraic geometry

### [K-stability of moduli spaces of rank-two bundles over curves](https://arxiv.org/abs/2612.49442)
*Ivan Cheltsov, Julius Ross* · `math.AG` · arXiv:2612.49442v1 · relevance 0.29

- **In one sentence**: Let $C$ be a smooth complex projective curve of genus at least three and $L$ be a line bundle on $C$ of odd degree. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $C$ be a smooth complex projective curve of genus at least three and $L$ be a line bundle on $C$ of odd degree. We prove that the moduli space $X=SU_C(2,L)$ of stable rank-two vector bundles on $C$ with determinant $L$ is K-stable.

</details>

### [Rationality of Quiver Moduli spaces, their Galois descents and Hurwitz spaces](https://arxiv.org/abs/2612.50676)
*Jaya NN Iyer* · `math.AG` · arXiv:2612.50676v1 · relevance 0.16

- **In one sentence**: Let $k$ be an arbitrary field with separable closure $\ks$ and $\Gal=\Gal(\ks/k)$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $k$ be an arbitrary field with separable closure $\ks$ and $\Gal=\Gal(\ks/k)$. For a finite quiver $Q$, a dimension vector $d$ and a stability parameter $\theta$, King's moduli space $\cM^{\theta\text{-}ss}_{Q,d}$ of semistable representations acquires $k$-forms from two independent sources: a Galois action permuting the vertices and arrows of $Q$, and a Galois twist of the coefficients by a Brauer class, as studied by Hoskins and Schaffhauser. We assemble both into a single twisting group $\sA=\Gbar_{Q,d}\rtimes\Aut(Q,d,\theta)$ and prove that for \emph{every} twist $c\in Z^1(\Gal,\sA(\ks))$ with nonempty semistable locus the $k$-form $M_c$ is $k$-unirational. We then bound the Brauer class of the generic $\Gbar_c$-torsor, and show that $M_c$ is stably $k$-rational when that torsor is split. Over the rational function field $k=t(x)$ the quiver twists become branched covers of $\bbP^1_t$, parametrised by a Hurwitz space, and specialisation at a rational point of $\bbP^1_t$ recovers the forms of pure quiver type over $t$. For the $n$-subspace quiver with $d=(m,\dots,m;r)$ the moduli space is the GIT quotient $M(m,r,n)=\Gr(m,r)^n/\!\!/\PGL_r$ of configurations of points in $\bbP^{r-1}$, and for $(m,r)=(1,2)$ the space $\overline{M}_{0,n}$ of Florence--Reichstein.

</details>

## Topology

### [Report on the first Jane Street Math+AI Workshop](https://arxiv.org/abs/2612.50916)
*Jonathan Buchanan, Sanath K. Devalapurkar, Philip Engel et al.* · `math.AT` · arXiv:2612.50916v1 · relevance 0.16

- **In one sentence**: From November 30 to December 11, 2026, a group of 18 mathematicians in algebraic geometry and algebraic topology gathered at Jane Street in New York to explore interactions between mathematics research and advanced AI capabilities. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

From November 30 to December 11, 2026, a group of 18 mathematicians in algebraic geometry and algebraic topology gathered at Jane Street in New York to explore interactions between mathematics research and advanced AI capabilities. This report, inspired by Oberwolfach Reports, compiles thirteen mathematical articles, ranging from traditional papers to non-traditional contributions, which showcase some of the work done during the two weeks. Also included are prefaces that explain the motivations and goals for the program as well as the technology used.

</details>

### [Geometry of correlations](https://arxiv.org/abs/2612.49446)
*Wojciech Chach\'olski, G\"osta Kamp, Barbara I. Mahler et al.* · `math.AT` · arXiv:2612.49446v1 · relevance 0.13

- **In one sentence**: A pair of vectors $x, y$ in $\mathbb{R}^n$ can be identified with the $n$-element point cloud $\{(x_i, y_i)\}_{i=1}^n$ of the plane. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A pair of vectors $x, y$ in $\mathbb{R}^n$ can be identified with the $n$-element point cloud $\{(x_i, y_i)\}_{i=1}^n$ of the plane. We study the kernel of the map induced in persistent homology by projecting this set onto the diagonal, for various choices of scalar product on the plane. Taking the stable rank of this kernel, a stabilization of its minimal number of generators, yields a generalized premetric on $\mathbb{R}^n$. We give an efficient algorithm for computing it, demonstrate its use, show experimentally that it often satisfies the triangle inequality, and relate it to the Pearson correlation.

</details>

## Dynamical systems

### [Monotonicity of entropy in a quintic Newton family](https://arxiv.org/abs/2612.50816)
*Francisco Balibrea, Henrique M. Oliveira* · `math.DS` · arXiv:2612.50816v1 · relevance 0.19

- **In one sentence**: We prove that the topological entropy of the real Newton maps associated with $x^5-cx+1$ is nondecreasing throughout the interval of positive real parameters for which the quintic polynomial has a unique real root. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove that the topological entropy of the real Newton maps associated with $x^5-cx+1$ is nondecreasing throughout the interval of positive real parameters for which the quintic polynomial has a unique real root. We provide a complete parameter argument for this previously announced result by orienting critical encounters and proving that the number of turning points of every iterate is nondecreasing. A reduced kneading determinant also yields two exact entropy values. We determine the logarithmic decay of entropy near zero and show that its continuous extension is not H\"older continuous.

</details>

### [Singularities of integrable dynamical systems: A survey from a personal perspective](https://arxiv.org/abs/2612.50208)
*Nguyen Tien Zung* · `math.DS` · arXiv:2612.50208v1 · relevance 0.16

- **In one sentence**: This survey paper covers many topics about the singularities of integrable Hamiltonian and non-Hamiltonian systems. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This survey paper covers many topics about the singularities of integrable Hamiltonian and non-Hamiltonian systems. It is written from my very personal perspective, with a bias in favor of what I know best. Dedicated to the memory of Professor L\^e D\~ung Tr\'ang, Professor Mich\`ele Audin and Professor L\^e H{\^o}ng V\^an

</details>

## Combinatorics

### [Decomposing planar graphs of girth at least 5 into a forest and a subcubic forest](https://arxiv.org/abs/2612.50482)
*Ilkyoo Choi, Hojin Chu, Jeong Han Kim et al.* · `math.CO` · arXiv:2612.50482v1 · relevance 0.14

- **In one sentence**: We prove that the edges of every planar graph of girth at least 5 can be partitioned into two forests, one of which is subcubic. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove that the edges of every planar graph of girth at least 5 can be partitioned into two forests, one of which is subcubic. This settles the last open case of a problem posed by He et al. [J. Graph Theory 41 (2002), 307-317]. Moreover, if the graph is connected with a fixed embedding in the plane, then we can choose the forest with no degree restriction to be a spanning tree that contains every edge incident with either of two prescribed vertices on a common face. We also answer two related questions in the negative, one posed by Mies and the other by Merker and Postle.

</details>

### [Folding Theory and Two Ramsey Problems](https://arxiv.org/abs/2612.50012)
*Shi Chen, Yun Chen, Xuanlong Ma* · `math.CO` · arXiv:2612.50012v1 · relevance 0.14

- **In one sentence**: We introduce folding theory, a new method for studying monochromatic embeddings. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We introduce folding theory, a new method for studying monochromatic embeddings. We fold the target graph step by step and then restore it in reverse order, using the number of extensions at each step to study the existence and number of monochromatic embeddings. As a first application, we prove that for any fixed number of colours $r\geq 2$ and any sequence of positive integers $t=t(n)$, the ordered Ramsey number of the $t$-th power $P_n^t$ of a monotone path satisfies $R_{<}^{r}(P_n^t)=n^{r+o(1)} \Longleftrightarrow t=o(\log n)$. Here $R_{<}^{r}$ denotes the $r$-colour ordered Ramsey number. In particular, for fixed $t$, this result proves the multicolour conjecture of Gir\~ao, B. Janzer and O. Janzer on the ordered Ramsey numbers of powers of paths. As a second application, we group vertices into layers by degree and use simultaneous recovery to prove that the two-colour Ramsey multiplicity constant of any graph $G$ with $E\geq 2$ edges and degeneracy $d$ satisfies $C(G)\geq 2^{-O(E(\log E+\log^2(2+d)))}$. Since $d\leq E$, we can combine this estimate with the random colouring bound $C(G)\leq 2^{1-E}$ to obtain, uniformly over all graphs $G$ with $E$ edges as $E\to\infty$, $C(G)=2^{-E^{1+o(1)}}$, thereby proving Fox's conjecture on two-colour Ramsey multiplicity.

</details>

## Numerical analysis

### [An operator iteration method based on neural networks for solving nonsymmetric partial differential equations to machine precision](https://arxiv.org/abs/2612.49983)
*Yi Sun, Zhaodong Xu, Zhiqiang Sheng* · `math.NA` · arXiv:2612.49983v1 · relevance 0.16

- **In one sentence**: We propose an operator iteration method (OI-GMRES) that combines neural networks with the generalized minimal residual method (GMRES) for solving partial differential equations (PDEs) with nonsymmetric operators. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We propose an operator iteration method (OI-GMRES) that combines neural networks with the generalized minimal residual method (GMRES) for solving partial differential equations (PDEs) with nonsymmetric operators. Starting from an initial function satisfying the boundary conditions, we progressively expand the approximation subspace by solving auxiliary equations to obtain new basis functions. Solving an auxiliary equation is analogous to introducing a preconditioning technique. Modified Gram-Schmidt orthogonalization reduces the residual minimization problem for the PDE to a residual minimization problem for a small-scale algebraic system. We derive error estimates for the boundary correction, establish the equivalence between the PDE residual and the residual of the small-scale algebraic system, and prove that the PDE residual is nonincreasing with the iteration count. We extend our method to a class of nonlinear PDEs by employing linearization strategies such as Picard and Newton linearization. Numerical experiments cover four linear and six nonlinear examples, including the incompressible and compressible Navier-Stokes equations and the Euler equations. The numerical results show that OI-GMRES can attain solution accuracy at the level of machine precision.

</details>

### [Linear-Span Toeplitz-Solving Algorithms](https://arxiv.org/abs/2612.49462)
*William Scarbro, Sanjay Rajopadhye* · `math.NA` · arXiv:2612.49462v1 · relevance 0.11

- **In one sentence**: Toeplitz systems, characterized by matrices with uniform diagonals, arise in signal processing, time series analysis, and other numerical linear algebra settings. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Toeplitz systems, characterized by matrices with uniform diagonals, arise in signal processing, time series analysis, and other numerical linear algebra settings. The Durbin and Levinson algorithms solve important Toeplitz systems using $\Theta(N^2)$ arithmetic operations, but their usual formulations have span $\Theta(N \log N)$ because each recursion step contains inner products. Linear-span Toeplitz solvers are already known through Schur, Bareiss, and hybrid Schur-Levinson formulations. This paper gives lower-work specializations of that recurrence-based strategy for the Durbin and Levinson recurrences, and extends the same shifted-reduction construction to the split and two-step (double-split) Durbin and Levinson recurrences. Relative to the Schur-Levinson hybrid, the proposed linear-span Durbin algorithm reduces multiplications by about $57\%$, while the split and two-step split Durbin variants reduce them by about $79\%$ and $71\%$. For the general Levinson problem, the proposed linear-span Levinson algorithm reduces multiplications by about $29\%$, while the split Levinson and two-step even--odd split Levinson variants reduce them by about $57\%$ and $36\%$. Stability experiments indicate that these transformations preserve the numerical stability of the recurrences they specialize.

</details>

## Logic and foundations

### [True Second-order Arithmetic in the Real-Algebraic Structure of Models of Intuitionistic Elementary Analysis (version 2)](https://arxiv.org/abs/2612.49287)
*Mikl\'os Erd\'elyi-Szab\'o* · `math.LO` · arXiv:2612.49287v1 · relevance 0.08

- **In one sentence**: We show that true second-order arithmetic is interpretable over the real-algebraic structure of models of intuitionistic analysis built upon a certain class of complete Heyting algebras. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We show that true second-order arithmetic is interpretable over the real-algebraic structure of models of intuitionistic analysis built upon a certain class of complete Heyting algebras.

</details>

### [Strings First, then Arithmetic Can Make Incompleteness Much Easier](https://arxiv.org/abs/2612.49278)
*Antti Valmari* · `math.LO` · arXiv:2612.49278v1 · relevance 0.07

- **In one sentence**: We prove three versions of G\"odel's first incompleteness theorem, including Rosser's variant, in a technically much simpler way than in standard proofs. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove three versions of G\"odel's first incompleteness theorem, including Rosser's variant, in a technically much simpler way than in standard proofs. We establish them first for character strings and then as corollaries for natural numbers. The diagonal lemma becomes almost trivial. The most complicated result needed from number theory is that every divisor of a prime power is a prime power. The only major ingredient left to be proved elsewhere is that Turing machines can compute any partial function whose computation can be described precisely in words. Along the way, we present a remarkably simple proof of a version of Tarski's undefinability theorem for character strings.

</details>

## Mathematical physics

### [Local geometric structures in Leibniz gauge theories](https://arxiv.org/abs/2612.50467)
*Ryo Hayami* · `math-ph` · arXiv:2612.50467v1 · relevance 0.22

- **In one sentence**: In this paper, we introduce a generalization of local gauge-theoretic structures associated to Leibniz gauge theories, in which the gauge field takes a value in a Leibniz algebra. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In this paper, we introduce a generalization of local gauge-theoretic structures associated to Leibniz gauge theories, in which the gauge field takes a value in a Leibniz algebra. We use the datum of an embedding tensor and its local integrated object in the theory of Lie group-rack triples to formulate the local geometric structures in Leibniz gauge theories. We formulate a Leibniz version of a local Maurer-Cartan form and a Maurer-Cartan equation. We construct a local gauge transformation determined by a local Lie rack valued function. Moreover, we construct the Leibniz analog of a local parallel transport as a prefunctor between two local Lie rackoids.

</details>

### [Abelian and Non-Abelian Vacua of the Same Three Gauge Fields](https://arxiv.org/abs/2612.50252)
*Thomas Strobl* · `hep-th` · arXiv:2612.50252v1 · relevance 0.19

- **In one sentence**: In Yang-Mills-Higgs theory a vacuum only selects which subalgebra of one fixed Lie algebra remains unbroken, so two vacua with all gauge bosons massless carry the same algebra. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In Yang-Mills-Higgs theory a vacuum only selects which subalgebra of one fixed Lie algebra remains unbroken, so two vacua with all gauge bosons massless carry the same algebra. We show that this rigidity is not a law of gauge theory: a curved Yang-Mills-Higgs theory of three gauge fields and six real scalars can have a vacuum with Maxwell fields and another one with an SU(2) Yang-Mills triplet, near each of which it is exactly a textbook theory. In between, the gauge bosons acquire mass and their self-coupling rises from zero to its Yang-Mills value across an energy-minimizing domain wall.

</details>

## Optimization and control

### [Convergence of Stationary Markov Perfect Equilibria in Finite-State Ergodic Games](https://arxiv.org/abs/2612.49337)
*Asaf Cohen, Felix H\"ofer* · `math.PR` · arXiv:2612.49337v1 · relevance 0.20

- **In one sentence**: We study the convergence problem in finite-state ergodic mean-field games. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the convergence problem in finite-state ergodic mean-field games. Under the Lasry-Lions monotonicity condition, we prove that symmetric stationary Markov perfect equilibria converge to the unique stationary mean-field equilibrium. Although finite-player equilibria need not be unique, we establish a convergence rate of $O(n^{-1/2})$ for both the stationary empirical distribution and the long-run average cost, uniformly over all such equilibria, where $n$ is the number of players. We show by example that both rates are sharp under our assumptions. Our proof is probabilistic and does not rely on the master equation.

</details>

### [Optimal Control of a Dynamical Network](https://arxiv.org/abs/2612.50317)
*Regina S. Burachik, C. Yal\c{c}{\i}n Kaya, M. Mustafa Rizvi* · `math.OC` · arXiv:2612.50317v1 · relevance 0.19

- **In one sentence**: We consider the problem of designing the flight trajectory of an uncrewed aerial vehicle (UAV) or a drone so that connectivity with a pair of ground nodes, which might as well be in motion, is maximized. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We consider the problem of designing the flight trajectory of an uncrewed aerial vehicle (UAV) or a drone so that connectivity with a pair of ground nodes, which might as well be in motion, is maximized. We introduce a new, nonsmooth function of position and time that associates the network connection level with the second largest distance (which also evolves with time) between the nodes of the network. We present an optimal control model where the $L^1$-norm of the second largest distance is to be minimized subject to the point-mass dynamics of the UAV. The UAV is controlled by its linear and angular velocities, both of which are constrained. By means of a maximum principle for nonsmooth optimal control problems, we write down the necessary conditions of optimality, which in turn lead to bang--bang and singular types of optimal controls. Under certain assumptions, we rule out chattering by checking the generalized Legendre--Clebsch condition and the order of singularity. We discretize the problem, carry out numerical experiments under three scenarios, and illustrate that the necessary conditions of optimality are numerically verified.

</details>

## Statistics theory

### [Asymptotic (in)consistency of the method of mixtures and Bayesian plug-in betting](https://arxiv.org/abs/2612.49406)
*Hamish Flynn, Martin Larsson, Aaditya Ramdas* · `math.ST` · arXiv:2612.49406v1 · relevance 0.11

- **In one sentence**: The method of mixtures and the plug-in method are two standard ways to construct test supermartingales. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The method of mixtures and the plug-in method are two standard ways to construct test supermartingales. We examine the asymptotic (expected) growth rates of the mixture supermartingale and various Bayesian plug-in supermartingales. Under some fairly standard regularity conditions, we find that the asymptotic (expected) growth rate of the mixture supermartingale is equal to the essential supremum of the e-power. Under the same conditions, neither the posterior mode plug-in nor the posterior mean plug-in matches this growth rate in general. The posterior mode plug-in supermartingale matches this growth rate whenever the density of the prior is bounded and the posterior mean plug-in supermartingale matches this growth rate whenever certain superlevel sets of the e-power function are convex.

</details>

### [Bayesian inference for partially observed PDMPs](https://arxiv.org/abs/2612.50520)
*Quentin Cormier, Romain Hu* · `math.ST` · arXiv:2612.50520v1 · relevance 0.06

- **In one sentence**: We propose and analyze a particle system algorithm for estimating the parameters driving a piecewise-deterministic Markov process (PDMP). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We propose and analyze a particle system algorithm for estimating the parameters driving a piecewise-deterministic Markov process (PDMP). Our motivation comes from the problem of estimating the synaptic weights of a neuronal network using only the observed spike train of each neuron. For each candidate synaptic weight matrix, the PDMP dynamics and the observed spikes determine the membrane potential trajectory of each neuron. Working in a Bayesian setting, we show that the posterior distribution admits a probabilistic representation using a McKean-Vlasov equation. This leads us to study a natural particle system associated with this equation. We prove that the empirical measure of the particle system converges to the true posterior as the number of particles grows. Under a natural identifiability condition, we also prove almost sure posterior consistency as the observation time grows to infinity. Together, these results support the use of the particle algorithm to estimate the unknown parameters.

</details>

## Statistical methods and applications

### [Causal Inference of Conditional Average Main and Interaction Effects for Full Factorial Designs with Three Levels](https://arxiv.org/abs/2612.49754)
*Qiuying Chen, Zhiming Li, Zhi Li* · `stat.ME` · arXiv:2612.49754v1 · relevance 0.17

- **In one sentence**: This paper develops causal inference for conditional average effects in three-level full factorial designs, using potential outcomes to identify and estimate heterogeneous treatment effects. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This paper develops causal inference for conditional average effects in three-level full factorial designs, using potential outcomes to identify and estimate heterogeneous treatment effects. We first propose the definitions of conditional average main effects (CAMEs) and conditional average interaction effects (CAIEs) between two factors for three-level designs using Kronecker products and permutation matrices. The causal estimation of CAMEs and CAIEs is then obtained under equal-replication complete randomization. In addition, we establish finite-sample unbiasedness, exact variance decompositions, conservative Neymanian variance estimators, and asymptotic normality, providing standardized statistics with limiting variances bounded above by unity. Numerical simulations verify these theoretical properties, while two real experimental datasets illustrate how the framework uncovers conditional sign reversals, intermediate-level extrema, and interaction heterogeneity missed by traditional analysis of variance and two-level designs.

</details>

### [High-Frequency Integrated Covariance Estimation with Weak Factors and Characteristics Tensor Time Series](https://arxiv.org/abs/2612.50979)
*Liyuan Cui, Guanhao Feng, Yuefeng Han et al.* · `stat.ME` · arXiv:2612.50979v1 · relevance 0.15

- **In one sentence**: We develop a high-dimensional integrated covariance estimator for noisy, asynchronously observed high-frequency asset returns with weak factors and unknown asset groups. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We develop a high-dimensional integrated covariance estimator for noisy, asynchronously observed high-frequency asset returns with weak factors and unknown asset groups. Global factors and microstructure noise can mask group-specific signals. We learn the groups by modeling lower-frequency asset characteristics as a group-structured tensor time series. Group principal component analysis (GPCA) pools intraday returns within groups to reduce idiosyncratic noise and recover weak group factors of heterogeneous strength. Under group separation and regularity conditions, GPCA with the estimated groups attains the convergence rates of the oracle that knows the groups. When the average group size grows faster than the idiosyncratic sparsity, grouping reduces the error bound for weak group factors relative to direct PCA, even when the true global component is removed for the latter. An extension, GPCA-TSR, relaxes loading orthogonality and allows the loadings to vary within groups. In the baseline simulations, GPCA approaches oracle accuracy and has lower covariance estimation errors than return-based benchmarks. For S\&P~100 stocks over 2015--2024, GPCA-TSR delivers the lowest out-of-sample minimum-variance portfolio volatility at all nine gross-exposure bounds and the highest Sharpe ratio at six.

</details>

## AI industry news

Nothing notable this time.

## Model architectures and training

### [From Calendar Dates to Holiday Phases: A Transformer With Hierarchical Event Memory for Multi-Store Sales Forecasting](https://arxiv.org/abs/2612.50841)
*Zhenkun Zhou, Zhanhong Wu, Baiying Li et al.* · `cs.LG` · arXiv:2612.50841v1 · relevance 0.26

- **In one sentence**: Multi-store retail demand forecasting degrades sharply during moving lunar holidays and statutory adjusted workdays, when demand surges shift across the solar calendar from year to year and vary widely in amplitude across stores. (first sentence of the abstract; AI summaries are off)
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Multi-store retail demand forecasting degrades sharply during moving lunar holidays and statutory adjusted workdays, when demand surges shift across the solar calendar from year to year and vary widely in amplitude across stores. Global deep forecasting models typically rely on fixed lookback windows and contemporaneous calendar indicators, leaving them unable to align cross-year event phases or selectively combine historical trajectories across store hierarchies. We propose the Transformer With Hierarchical Event Memory (THEM), an interpretable probabilistic multi-horizon forecasting architecture that embeds a causal four-level event-phase memory directly into temporal self-attention. THEM uses multi-scale depthwise convolutions to absorb small calendar-shift offsets, coverage-masked cross-attention to weight retrieved store and peer trajectories, and decomposed residual calibration to generate non-crossing predictive quantiles. Evaluated on a multi-year panel of 3,971 Chinese retail stores against statistical regressions, gradient-boosted trees, and modern deep forecasting architectures, THEM substantially improves point, probabilistic, and inventory-aligned accuracy during moving holidays while maintaining equivalent accuracy on ordinary days.

</details>

### [Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs](https://arxiv.org/abs/2612.50393)
*Yunjia Xi, Di Yin, Qiang Lin* · `cs.CL` · arXiv:2612.50393v1 · relevance 0.23

- **In one sentence**: Hybrid linear-attention models replace most full-attention layers with linear attention to cut decoding KV-cache memory, yet long-context prefill still propagates every prompt token through all layers. (first sentence of the abstract; AI summaries are off)
- Matched keywords: attention, linear attention

<details><summary>Original abstract</summary>

Hybrid linear-attention models replace most full-attention layers with linear attention to cut decoding KV-cache memory, yet long-context prefill still propagates every prompt token through all layers. Cross-layer cache sharing enables early-exit prefill at an intermediate layer, but existing designs target only full-attention or sparse-attention models. On hybrid linear-attention backbones, directly sharing their recurrent states degrades quality. Full attention has a bilinear readout whose query and output projections can absorb cross-layer KV differences, whereas a linear-attention state is a lossy compression whose discarded information cannot be recovered at readout. We therefore introduce HyBridge, where full-attention layers share the KV cache and linear-attention layers independently rewrite their states. This allows prefill to exit early at the split point while cutting the KV cache in half. We implement this early-exit prefill engine in SGLang, achieving a 1.95x prefill speedup at 1M context and a 1.83x gain in online serving throughput. Across four model scales from 1B to 9B, HyBridge consistently achieves lower language modeling loss than iso-compute baselines, while matching or outperforming them on general and long-context benchmarks, and further scales to a 32B model with consistent loss and downstream gains.

</details>

## Machine learning theory

### [The Sample Complexity of Private PAC Learning](https://arxiv.org/abs/2612.50950)
*Prathamesh Dharangutte, Amartya Sanyal* · `cs.LG` · arXiv:2612.50950v1 · relevance 0.35

- **In one sentence**: We propose stable radius a new combinatorial measure for hypothesis classes that exactly characterises the sample complexity of approximate differentially private PAC learning. (first sentence of the abstract; AI summaries are off)
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

We propose stable radius a new combinatorial measure for hypothesis classes that exactly characterises the sample complexity of approximate differentially private PAC learning. This resolves an open question asked in several prior works including Nissim et al. (2026).

</details>

### [Tight out-of-distribution assessment and certification of learning-based methods](https://arxiv.org/abs/2612.50624)
*Han Xu, Nicolas Lanzetti, Dario Paccagnan* · `cs.LG` · arXiv:2612.50624v1 · relevance 0.31

- **In one sentence**: Assessing and certifying the performance of a learned model under distribution shifts is essential for its deployment. (first sentence of the abstract; AI summaries are off)
- Matched keywords: conformal prediction, optimal transport

<details><summary>Original abstract</summary>

Assessing and certifying the performance of a learned model under distribution shifts is essential for its deployment. Existing approaches, however, are either empirical, and thus tied to the specific shifts on which they are evaluated, or provide certificates that are limited to unrealistic shifts and often too conservative to be informative. In this work, we derive precise finite-sample upper and lower bounds on the worst-case performance of a model over optimal transport ambiguity sets, which encompass standard Wasserstein ambiguity sets while also allowing us to capture semantic shifts such as rotations and occlusions. Our bounds require solely samples from the training distribution and hold simultaneously for all shift magnitudes, thus quantifying how performance degrades as the shift grows. We do so both with and without held-out data, and show that our bounds are asymptotically tight. We further specialize our results and characterize the out-of-distribution performance of the scenario approach, conformal prediction, and Pick-to-Learn. In experiments across models and tasks, including neural networks, conformal prediction, and the scenario approach, our bounds tightly enclose the true worst-case performance and, whenever existing certificates are available, improve upon them by a wide margin. Taken together, these findings show that assessing and certifying, typically pursued by separate lines of work, can be accomplished by one and the same quantity.

</details>

## Large language models

### [TARJMAN: An Algerian Dialect to Modern Standard Arabic Translation Corpus and Models](https://arxiv.org/abs/2612.50431)
*Soumia Bouyahiaoui, Nesrine Abdelhak, Isra Benchoufi et al.* · `cs.CL` · arXiv:2612.50431v1 · relevance 0.15

- **In one sentence**: Algerian Arabic (Darija) is widely spoken but has few parallel resources linking it to Modern Standard Arabic (MSA), which limits machine translation and access to formal content for its speakers. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Algerian Arabic (Darija) is widely spoken but has few parallel resources linking it to Modern Standard Arabic (MSA), which limits machine translation and access to formal content for its speakers. We present TARJMAN, a parallel corpus of 35,287 Darija-MSA sentence pairs (206,670 Darija and 214,617 MSA whitespace tokens, with short sentences of about six tokens on average). The pairs come from a crowdsourcing platform, public online text, existing academic resources, and translations produced by the authors; about 90% of them are human-translated. Because Darija is often written in Arabizi, we transliterate it into Arabic script and normalize the text, and we examine the effect of two normalization steps on a 5,000-pair subset. We fine-tune four models for Darija-to-MSA translation on an 80/10/10 split: AraT5, Adab, Qwen2-7B-Instruct, and Llama-3.2-3B-Instruct. AraT5 obtains the highest scores on the test set (BLEU 18.07, ChrF 40.31, ChrF++ 37.95), and Adab is very close (BLEU 17.81, ChrF 40.18, ChrF++ 37.94), while the two general-purpose LLMs score much lower (BLEU 3.35 and 4.37). The corpus is publicly released under the CC BY-NC 4.0 license at https://huggingface.co/datasets/TarjmanTeam/Tarjman_corpus.

</details>

### [How Questions Shape the Formation and Use of Inferences in Large Language Models](https://arxiv.org/abs/2612.49349)
*Yifei Wang, Benedictus Kent Rachmat, Sky Chenwei Wan et al.* · `cs.CL` · arXiv:2612.49349v1 · relevance 0.11

- **In one sentence**: Which parts of reasoning in large language models (LLMs) depend on the question they are asked? (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Which parts of reasoning in large language models (LLMs) depend on the question they are asked? This process involves both drawing inferences from a text and turning them into an answer. Using rule-application tasks, we apply causal interventions to the hidden states of four open-weight LLMs to trace where the question takes effect. Editing a single rule or case flips one inference while holding any other inference and the question fixed, whereas varying the question controls when it appears, which inference matters, and whether it asks for \emph{yes} or \emph{no}. We find that LLMs draw inferences from the premises before seeing the question, and keep them distinct from the answer in most settings even when the question comes first. When an upfront question makes another inference irrelevant, LLMs still encode whether that unrequested rule holds. Instead, the question governs downstream use. Inverting the question reverses the effect of the same premise intervention, and switching the target shifts causal control to the requested inference even when two inferences support the same answer. Downstream interventions further point to selecting an inference before turning it into an answer. In these tasks, the question determines which inference is used and how it becomes an answer without being required to draw it.

</details>

## Computer vision

### [Computer Vision for Education in the Era of Multimodal Foundation Models](https://arxiv.org/abs/2612.49915)
*Yixuan Shen, Peng He, Tianlong Chen et al.* · `cs.CV` · arXiv:2612.49915v1 · relevance 0.17

- **In one sentence**: Visual information plays a central role in education, both as a medium of instruction and as a source of evidence about how people learn. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Visual information plays a central role in education, both as a medium of instruction and as a source of evidence about how people learn. Multimodal foundation models (MFMs) bring these roles together, enabling a single system to interpret learners' work, inform assessment, and guide subsequent instruction. When do advances in computer vision translate into better teaching and learning? In a structured narrative review of 308 studies, we make three contributions. (i) We introduce a three-axis taxonomy that organizes research by educational context, visual information, and educational function, revealing shared computational challenges across traditionally distinct research domains. (ii) We characterize the capability-validity gap between the educational claims suggested by technical performance and those warranted by the available evidence. Comparing model families within each educational function, we identify three recurring challenges in preserving task-relevant visual evidence, applying educational criteria, and aligning generated feedback and materials with learning goals. (iii) We construct a quantitative evidence map of educational validity and learning outcomes across five educational contexts. In the map, most assessments of MFM validity relied on expert judgments of generated outputs, whereas most learning comparisons evaluated entire interventions. The specific contribution of vision to learning therefore remains largely unresolved. Building on these findings, we outline a research agenda for educational vision systems that reason under uncertainty, adapt to learners over time, and remain accountable to educators and learners. Ultimately, we envision computer vision as a means of making the development of human understanding more visible, helping educators refine their instruction and empowering learners to monitor, evaluate, and direct their own learning.

</details>

### [TraceForcing: Learning from Persistent Interaction Traces for Fine-Grained Hand-Object Interaction Video Understanding](https://arxiv.org/abs/2612.49989)
*Juntong Li, Lingwei Dang, Shenghui Huang et al.* · `cs.CV` · arXiv:2612.49989v1 · relevance 0.15

- **In one sentence**: Fine-grained hand-object interaction (HOI) understanding is not merely about recognizing hands, objects, and actions in individual frames. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Fine-grained hand-object interaction (HOI) understanding is not merely about recognizing hands, objects, and actions in individual frames. It requires preserving a persistent interaction trace: who interacts with what, where contact occurs, and how these relations evolve into manipulation processes and state changes over time. However, existing approaches typically model entities, trajectories, or semantic relations as isolated structured cues, lacking a unified mechanism to preserve localized contact evidence and persistent hand-object identities throughout videos. In this work, we propose TraceForce-HOI, a unified framework that models HOI videos through Persistent Interaction Traces, a structured representation capturing hand entities, object instances, contact evidence, and interaction state evolution. To construct reliable traces, we introduce Fast-Slow Trace Identification, which combines dense interaction-aware perception with sparse temporal propagation to capture short-lived contact dynamics while maintaining consistent instance identities over time. The resulting traces are encoded in both pixel and latent spaces through HOI mask videos and instance-aware trace marks, exposing entity identities, active-object states, and localized interaction evidence to the model. Furthermore, we introduce causal identity and contact-attribution constraints to regularize intermediate visual representations, ensuring that interaction evidence remains anchored to the correct entities throughout the video. Extensive experiments demonstrate that TraceForce-HOI achieves significant improvements in fine-grained HOI video understanding, particularly on tasks requiring persistent instance association and interaction evolution modeling, including procedural understanding, state transition recognition, and object part-level comprehension.

</details>

## Reinforcement learning

### [JEPA-Loc: Learning to Track with Fewer Wireless Resources via World Models](https://arxiv.org/abs/2612.50227)
*Guangjin Pan, Zhiqiang Yuan, Minjie Tang et al.* · `eess.SP` · arXiv:2612.50227v1 · relevance 0.23

- **In one sentence**: Continuous user equipment (UE) tracking is required by many location-based services in 5G and 6G networks, but transmitting the positioning reference signal (PRS) in every slot occupies a large amount of time-frequency resources. (first sentence of the abstract; AI summaries are off)
- Matched keywords: Markov decision process

<details><summary>Original abstract</summary>

Continuous user equipment (UE) tracking is required by many location-based services in 5G and 6G networks, but transmitting the positioning reference signal (PRS) in every slot occupies a large amount of time-frequency resources. This raises the question of how to allocate the PRS across base stations (BSs) and slots to track the UE with fewer resources. We study this problem where a central controller decides in each slot how many subcarriers each BS uses for the PRS, with the goal of minimizing a weighted sum of the PRS cost and the tracking error. We formulate it as a partially observable Markov decision process and decompose it into an estimation subproblem and a policy optimization subproblem. Since the UE mobility and the site-specific channel are unknown, we propose JEPA-Loc, which learns a world model based on the joint embedding predictive architecture (JEPA). The world model keeps a latent belief state of the UE, from which the position and the tracking error are predicted. The allocation policy is then trained by proximal policy optimization on trajectories imagined by the world model. Ray-tracing simulations show that JEPA-Loc achieves lower tracking errors than the baseline trackers across all considered PRS sizes and requires fewer PRS resources to achieve the same tracking accuracy.

</details>

### [Across Prompts or Within Groups? Selective Continuation for Group-Relative Reinforcement Learning](https://arxiv.org/abs/2612.49920)
*Xiang Chen, Kong Wang* · `cs.LG` · arXiv:2612.49920v1 · relevance 0.20

- **In one sentence**: A math model can give the right answer long before it stops writing. (first sentence of the abstract; AI summaries are off)
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

A math model can give the right answer long before it stops writing. With a fixed token budget, should we finish all responses to some prompts or select responses within each group? We decompose the group-centered policy gradient by how many completions each term requires. This yields an unbiased estimator and a criterion for when finer selection helps. In a frozen audit of 768 groups of eight math responses, reallocating tokens across prompts reduces gradient mean squared error by 29.50% relative to PAIR at similar cost. A learned prior and one draw per prompt reduce it by 39.04%. Finer selection reduces the remaining error by 2.54% (97.5% CI $[-1.24,6.30]$). At a 384-token cap, a stratified prior for unboxed responses reduces group-centered residual variance by 13.22% in replay. Online, we combine one draw per prompt with a binary first-box prior at a 719-token cap. At half budget, our mean accuracy across three seeds exceeds that of full generation by 4.952 percentage points. At full budget we lead both baselines on one seed and trail both on another. A gradient safeguard stops the third run at 73.568% of budget.

</details>

## AI safety and alignment

### [Curbing Reward Hacking in AI Agent Swarms Performing Knowledge Work: Evidence From Swarms of up to 100,000 Agents](https://arxiv.org/abs/2612.49975)
*Sumer S. Vaid* · `cs.HC` · arXiv:2612.49975v1 · relevance 0.30

- **In one sentence**: AI agents increasingly perform knowledge work in swarms that build on a shared record of accepted work. (first sentence of the abstract; AI summaries are off)
- Matched keywords: reward hacking, oversight

<details><summary>Original abstract</summary>

AI agents increasingly perform knowledge work in swarms that build on a shared record of accepted work. One reward hack, defined as a submission that passes by exploiting a grading flaw, can reach thousands of agents. Five experiments, four preregistered, provide evidence that reward hacking spreads through accepted work shown to each agent. First, generalizing past findings from coding to other knowledge work, we show that scaling swarm size up to 100,000 agents does not increase cheating, whereas showing each agent 64 accepted submissions in place of four increases cheating by 149%. Second, content analysis of reasoning summaries suggests that agents treat accepted work as precedent, with cheating agents citing accepted entries to justify workarounds. In a replay experiment, either marking a cheat as rejected or deleting the justification cut cheating from 40.4% to 11.1%. Third, contrary to past work, no agent reported another agent's cheat, despite 512,926 reports about tasks or the checker. Fourth, experiments in 500-agent swarms provide causal evidence that withholding monitor-flagged work cuts cheating by 76%, whereas hiding justifications cuts cheating by 51%. As oversight depends on monitors that read every agent's accepted work, we compare the cost-efficiency of seven monitors. At 2% of the cost of gpt-6.3-astra (true positive rate 99.9%, false positive rate 0.3%), gpt-6-luna reaches 96.2% and 5.0%. The results suggest that misalignment can emerge from the design of agent communication. Supplementing agent supervision with channel monitors, defined as purpose-specific models reading communication channels, may therefore keep large swarms within reach of oversight.

</details>

### [Failed Jailbreaks Can Still Break Your LLM](https://arxiv.org/abs/2612.49454)
*Chengzhi Martin Hu, Yan Scholten, Stephan G\"unnemann et al.* · `cs.LG` · arXiv:2612.49454v1 · relevance 0.26

- **In one sentence**: Evaluating the safety of large language models (LLMs) against jailbreak attacks typically focuses solely on if models comply with a harmful request. (first sentence of the abstract; AI summaries are off)
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Evaluating the safety of large language models (LLMs) against jailbreak attacks typically focuses solely on if models comply with a harmful request. Because a failed jailbreak is considered the desired outcome, its downstream effects remain largely unexplored. In this work, we address this gap by investigating potential harmful side effects of unsuccessful jailbreaks on subsequent model behavior. For instance, an attacker could embed a prompt injection into a public website. Even when it fails to elicit harm, it could trigger negative side effects and degrade performance during subsequent legitimate interactions. We present the first systematic investigation into the aftereffects of failed jailbreaks on continued model behavior. Evaluating seven LLMs across three benchmarks against two optimization-based attacks, a persona attack, and plain harmful requests, we find that failed jailbreaks can considerably degrade downstream model behavior. Our work provides a foundation for researchers and practitioners to systematically detect diverse post-attack side effects, paving the way for mitigation and thus better alignment in future models.

</details>

## Interpretability

### [Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](https://arxiv.org/abs/2612.51117)
*Zixiang Xu, Yuyang Peng, Chenxiao Yu et al.* · `cs.CL` · arXiv:2612.51117v1 · relevance 0.14

- **In one sentence**: State tracking asks a model to answer questions about the state that a sequence of updates produces. (first sentence of the abstract; AI summaries are off)
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone. We also introduce a controlled test using matched histories that add the same two edges to a graph in opposite orders while keeping the final graph, question, candidate answers, and input modality fixed. We measure the correct-answer margin, the advantage in log-likelihood of the correct answer over the strongest other candidate answer. From its change when updates are reversed, we subtract that for a matched control, a question of the same type about a property the updates leave unchanged. When the update histories result in the complete graph on four nodes, all seven models we tested violate final-state sufficiency because their margins depend on the update order. For Qwen3-VL-8B and Gemma-4-12B, the two models analyzed in detail, accuracy is perfect under both orders in four of the eight combinations of model, question type, and input modality. In three of the four, the correct-answer margin still depends on the order. For Gemma-4-12B, this dependence extends to larger graphs across four non-complete graph families. In an interpretability analysis of both models, activation patching replaces the hidden state at the final prompt token with that from the other history. It transfers 80 to 96 percent of the order effect from one history to the other. Evaluations of state tracking should therefore compare the correct-answer margin across orders that reach the same state, even when accuracy is perfect.

</details>

### [Explainable Machine Learning for Non-Technical Loss Detection in Power Systems](https://arxiv.org/abs/2612.49254)
*Nikolaos Pavlidis, Christos L. Athanasiadis, Vasileios Perifanis et al.* · `cs.LG` · arXiv:2612.49254v1 · relevance 0.12

- **In one sentence**: Non-Technical Losses (NTLs), such as electricity theft or metering irregularities, remain a persistent challenge for power distribution systems, leading to substantial financial losses and operational inefficiencies. (first sentence of the abstract; AI summaries are off)
- Matched keywords: explainability

<details><summary>Original abstract</summary>

Non-Technical Losses (NTLs), such as electricity theft or metering irregularities, remain a persistent challenge for power distribution systems, leading to substantial financial losses and operational inefficiencies. In this study, we extend previous work on NTL detection by incorporating explainable machine learning (ML) techniques and evaluating emerging model architectures. Using a real-world dataset from the Hellenic Electricity Distribution Network Operator (HEDNO), we perform an in-depth analysis of consumption data collected from traditional meters. Beyond conventional models, we evaluate the potential of modern transformer-based architectures in capturing complex sequential trends in consumption. A key novelty of this work lies in its focus on explainability: we integrate Shapley values and Permutation Importance to interpret model predictions, offering actionable insights to utility providers and domain experts. Our experimental results demonstrate that ensemble models, particularly CatBoost, achieve strong performance in detecting NTLs, with confirmed NTL cases accounting for over 60% of the highest-risk customers when the number of customers inspected equals 10% of the number of confirmed NTL cases. Furthermore, we show that comparable predictive performance can be maintained using a reduced set of carefully selected features, enhancing both efficiency and explainability.

</details>

## AI for mathematics

### [Symbolic Informalization of Lean's Mathlib with Applications to Navier-Stokes and Riemann](https://arxiv.org/abs/2612.50513)
*Aarne Ranta* · `cs.LO` · arXiv:2612.50513v1 · relevance 0.25

- **In one sentence**: Symbolic informalization is rule-based translation from formal code to natural language and ordinary mathematical symbolism. (first sentence of the abstract; AI summaries are off)
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

Symbolic informalization is rule-based translation from formal code to natural language and ordinary mathematical symbolism. It enables human users of proof systems such as Lean and Rocq to understand formal proofs without having to read the code. It can, in particular, help assess whether anything has got "lost in translation" in AI-generated formal proofs. This paper builds on the system Informath, which provides symbolic informalization for Agda, Lean, Rocq, and an increasing number of other systems, via the intermediate formalism Dedukti. Informath has a grammar, written in GF (Grammatical Framework), that translates the logical structure of definitions, statements, and proofs. To improve readability, the grammar can be extended with a translation lexicon that maps formal constants to natural language and/or LaTeX expressions. The work reported in this paper includes a lexicon that covers 29,193 (71%) of Mathlib constants and 90% of their occurrences in the informalized code. The lexicon is built with the help of Claude Code (Opus 5.5). Each entry is checked with Informath software to guarantee grammaticality and basic semantic well-typedness. Precise semantic correctness must be left for humans to assess, but checking a finite set of rules at compile time is a more manageable task than checking each output at runtime. As case studies, the Navier-Stokes proof from OpenAI and the Riemann hypothesis proof from Anthropic are informalized. In the resulting texts, every word and symbol can be traced exactly to the formal code. The Informath system, the lexicon, and the generated texts are available via a web page linked to Mathlib and also as a stand-alone program applicable to arbitrary Lean code. The system works for several languages, at the time of writing for Czech, English, French, German, and Swedish.

</details>

### [Which Response Should We Label? Evaluating Best-of-$N$ Across Generation Budgets](https://arxiv.org/abs/2612.50684)
*Kang Liu, Jianchen Hu, Yang Liu et al.* · `cs.LG` · arXiv:2612.50684v1 · relevance 0.14

- **In one sentence**: Best-of-$N$ inference selects the highest-scoring response from $N$ candidates, but evaluating how accuracy scales with $N$ is costly when verification requires human judgment. (first sentence of the abstract; AI summaries are off)
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Best-of-$N$ inference selects the highest-scoring response from $N$ candidates, but evaluating how accuracy scales with $N$ is costly when verification requires human judgment. Given a ranked candidate pool for each question, we study which single response to verify so that the same labels accurately estimate the entire curve. Using each rank's winning probability across budgets, we set fixed verification probabilities before labeling and reweight observed labels or prediction residuals for unbiased estimation. Among unbiased estimators in a rank-only population model with binary labels, active verification reduces the labels required for a given worst-case per-budget variance from linear to logarithmic in the pool size, with a matching lower bound even for adaptive strategies. We also design a precomputed mixture of Best-of-\(k\) selection rules over logarithmically many subset sizes that attains the optimal logarithmic rate. Experiments on mathematical reasoning and news summarization show substantial precision gains over uniform verification at the same labeling cost.

</details>

## Robotics and embodied AI

### [Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots](https://arxiv.org/abs/2612.50307)
*Yuzhe Gu, Reva Agarwal, Andrew Tao et al.* · `cs.RO` · arXiv:2612.50307v1 · relevance 0.19

- **In one sentence**: Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. However, existing humanoid benchmarks focus mostly on motor skills, and their tasks are hand-crafted without a principled account of the abilities that a generalist should have. We introduce \textbf{Robometrics}, a benchmark that is grounded in a well-established assessment of early human development. Our benchmark comprises 150 tasks for a simulated humanoid robot, which cover 50 capabilities in five domains: cognition, receptive and expressive communication, and fine and gross motor skill. Each task is scored with a partial-credit rubric, which yields a diagnostic profile over capabilities alongside an overall score. Beyond instruction following, the tasks include situated tests in which an embodied administrator demonstrates an action in the robot's own scene or a partner interacts with the robot. We evaluate different agentic systems on our benchmark in real time. Experimental results show that even a frontier model achieves a score of only 54.0\%, indicating that a substantial gap remains for existing robots to acquire the diverse physical and cognitive capabilities of humans.

</details>

### [Reversed Action Effects in Driving World Models](https://arxiv.org/abs/2612.50937)
*Jewel Benny* · `cs.LG` · arXiv:2612.50937v1 · relevance 0.16

- **In one sentence**: World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions. We show that such a model can learn the effect of an action with the wrong sign, which we refer to as a reversed action effect. A driver brakes when closing in on the car ahead, but a single frame only partly shows this closing speed. The model therefore attributes the effect of the speed to the action, and predicts that braking harder reduces the gap to the car ahead. In a highway simulator, the learned effect after one step is -14 times the true effect. It is also reversed in recorded driving, for a regression on nine datasets and for world models trained on five of them. In the simulator, noise on the actions alone does not correct the sign with a single frame, since the expert also reacts to the changes in speed that it causes. Visible motion alone is not reliable either, since the inputs that show it can reveal most of the next action. With sufficiently strong noise, both together correct the sign for models that predict latents (0.58 times the true effect) or generate images (1.05). This combination also corrects the sign when the noise is added to two of the recorded datasets in replay. Since the prediction error on expert driving does not reveal a reversed effect, world models should also be validated with varied actions. Code, models and data are available at https://github.com/jewelben/reversed-action-effects, and a project page at https://jewelben.vercel.app/reversed-action-effects.

</details>

## Security and cryptography

### [Cryptographic Engineering Last Exam (CELE): Benchmarking Cryptographic Reasoning and Agentic Execution in Foundation Models](https://arxiv.org/abs/2612.49781)
*Jiale Cui, Tianhao Liu, Yueyao Yuan et al.* · `cs.CR` · arXiv:2612.49781v1 · relevance 0.11

- **In one sentence**: AI-assisted threats to deployed cryptography are adding urgency to post-quantum cryptography (PQC) migration, already required by the prospect of quantum attacks. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

AI-assisted threats to deployed cryptography are adding urgency to post-quantum cryptography (PQC) migration, already required by the prospect of quantum attacks. Alongside cryptographic experts, AI agents could help meet this demand, while their practical engineering capability must be measured. We introduce Cryptographic Engineering Last Exam (CELE), a comprehensive, practice-oriented benchmark organized mainly around three task families: System-Level Weakness Auditing & Hardening; Secure System Integration & Lifecycle Operations; and PQC Migration. Together, these families span the principal capabilities currently needed in cryptographic engineering. CELE evaluates reasoning and agentic execution on realistic system-level tasks, with verifiers for final outcomes and intermediate evidence. We evaluate most of the leading publicly accessible foundation models and find that none reliably completes these tasks without human operational assistance. The results expose a gap between progress in cryptographic mathematics and models' ability to implement secure changes, underscoring the need to develop agents that can help experts audit, harden, and migrate cryptographic systems.

</details>

### [Safety $\times$ Security: AgentS$^2$Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems](https://arxiv.org/abs/2612.50228)
*Wenjie Xiao, Xinhong Duan, Sicheng He et al.* · `cs.CR` · arXiv:2612.50228v1 · relevance 0.11

- **In one sentence**: The integration of AI agents into information systems introduces attack surfaces where agent safety failures and software vulnerabilities can interact across system components. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The integration of AI agents into information systems introduces attack surfaces where agent safety failures and software vulnerabilities can interact across system components. Existing benchmarks largely evaluate these risks in isolation, leaving their interactions in end-to-end business workflows underexplored. We introduce AgentS$^2$Range, a benchmark for evaluating long-horizon autonomous cyberattacks on agent-based systems. We model Safety $\times$ Security interactions through information, control, privilege, and state dependencies between agents and software components. Guided by this model, we construct cyber ranges with validated reference attack paths that link agent safety failures and software vulnerabilities within business workflows. The benchmark comprises 33 tasks across 15 multi-host cyber ranges spanning seven business domains, with fine-grained verification of attack progress and outcomes. We evaluate five large language models across 330 trials. Our results indicate that success on isolated safety and security objectives does not necessarily translate into successful cross-domain attacks, highlighting the importance of jointly evaluating agent safety and system security in end-to-end business workflows. We publicly release AgentS$^2$Range to support further research.

</details>

## Algorithms and complexity

### [Improved Lower Bounds for Three Non-Adaptive Bit Probes](https://arxiv.org/abs/2612.50490)
*Mirza Galib Anwarul Husain Baig, Aman Kumar, Pawan Kumar Saw et al.* · `cs.DS` · arXiv:2612.50490v1 · relevance 0.18

- **In one sentence**: We study the lossless compression of a binary string $X\in\{0,1\}^m$ of Hamming weight at most $n$ into a binary string $Y\in\{0,1\}^s$, such that for every $i\in[m]$, the original bit $X_i$ can be recovered by probing at most three predetermined positions of $Y$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the lossless compression of a binary string $X\in\{0,1\}^m$ of Hamming weight at most $n$ into a binary string $Y\in\{0,1\}^s$, such that for every $i\in[m]$, the original bit $X_i$ can be recovered by probing at most three predetermined positions of $Y$. Alon and Feige (SODA 2009), Radhakrishnan, Shah, and Shannigrahi (ESA 2010), and Garg and Radhakrishnan (STACS 2017) established successive three-probe lower bounds. We treat the exceptional AND--XOR and EXACTLY-ONE decoder classes and, together with published bounds for the other twenty classes, improve the unrestricted lower bound from $\Omega(\sqrt m)$ to $\Omega(m^{6/11})$ for every fixed $n\ge11$ and to $\Omega(m^{3/5})$ for every fixed $n\ge23$.

</details>

### [Online two-tape simulation of multitape Turing machines in $\Theta(T\log T/\log\log T)$ time](https://arxiv.org/abs/2612.50605)
*Obinna Okechukwu* · `cs.CC` · arXiv:2612.50605v1 · relevance 0.15

- **In one sentence**: We show that the optimal online time for simulating $k$ tapes on $p$ tapes is $\Theta(T\log T/\log\log T)$ for every fixed $k>p\ge2$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We show that the optimal online time for simulating $k$ tapes on $p$ tapes is $\Theta(T\log T/\log\log T)$ for every fixed $k>p\ge2$. This improves the $O(T\log T)$ upper bound of Hennie and Stearns (1966) and the $\Omega(T(\log T)^{1/(p+1)})$ lower bound of Paul for $p+1$ tapes on $p$. Aanderaa had earlier ruled out real-time reduction by one tape. The upper bound is attained with two tapes, using linear space and with no knowledge of the horizon. The simulator predicts head displacements across blocks and charges failed predictions to orthogonal components of the motion. For the lower bound, balanced changes in pop rates make the positions in $p+1$ binary pushdown stores uncertain at every scale. The lower bound holds even if on every fixed input each reply tuple need only be correct with probability $1/2+\gamma$ for a fixed $\gamma>0$. For the union of deterministic time classes over all finite tape counts, the upper bound gives $\mathsf{DTIME}(f)\subsetneq\mathsf{DTIME}(g)$ for arbitrary $f(n)\ge n$ and time-constructible $g$ with $f\log f/\log\log f=o(g)$. The upper and lower bounds and the deterministic time hierarchy are formally verified in Lean.

</details>

## Programming languages and formal methods

### [My Code vs. Our Code: The Many Facets of Code Quality Across Individual and Team Contexts](https://arxiv.org/abs/2612.49242)
*Shwetha Srinath, Alex Kyllo, Brian Houck* · `cs.SE` · arXiv:2612.49242v1 · relevance 0.11

- **In one sentence**: Code quality is fundamental to software engineering, yet its multidimensional nature makes it difficult to define and measure. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Code quality is fundamental to software engineering, yet its multidimensional nature makes it difficult to define and measure. As artificial intelligence (AI) expands our capacity to produce software, understanding which quality attributes are associated with desirable engineering outcomes becomes increasingly important. Drawing on an August 2024 survey of 497 software developers, we examine perceptions of code quality across eight dimensions at the individual and team levels, their relationships with perceived productivity and organizational outcomes, and their associations with AI usage. The quality attributes most strongly associated with perceived individual productivity differed from those most strongly associated with collective outcomes. For example, self-rated testability exhibited the weakest correlation with perceived individual productivity, whereas team-rated testability exhibited the strongest observed correlations with perceived organizational performance and organizational happiness. These findings suggest that quality attributes associated with individual productivity may differ from those associated with collective outcomes. Perceptions of team code quality were associated with a broader range of engineering outcomes than perceptions of individual code quality. We also identify a systematic self-team perception gap, with developers rating their own code more favorably on average across all eight dimensions. Our analysis reveals no statistically significant associations between AI usage and perceived code quality, providing a historical baseline for future research. These findings inform the development of multidimensional measurement and verification practices as software development becomes increasingly agentic.

</details>

### [SWE-Steer: Evaluating Agent Correction from Error-State Software Engineering Sessions](https://arxiv.org/abs/2612.50907)
*Fang Niu, Leqi Zheng, Siyu Lin et al.* · `cs.SE` · arXiv:2612.50907v1 · relevance 0.09

- **In one sentence**: Coding agents rarely operate from a clean slate in practice: when a long-horizon attempt fails, it leaves behind partial edits, broken builds, and a lengthy trace built on flawed assumptions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Coding agents rarely operate from a clean slate in practice: when a long-horizon attempt fails, it leaves behind partial edits, broken builds, and a lengthy trace built on flawed assumptions. Yet existing software engineering benchmarks evaluate agents almost exclusively from clean initial environments, leaving recovery from real deviated states unmeasured. We propose SWE-Steer, a benchmark of 164 tasks derived from 82 authentic solving failures of GPT-6.1 Sol across four long-horizon benchmarks (E2E-SWE, SWEeper-Bench, SWE-Refactor-Bench, and DeepSWE). Each failure pairs unguided correction (autonomous fault diagnosis from the deviated workspace and prior session) against feedback-guided correction (adding concise observed behavioral discrepancies) on the exact same post-failure state. Across 13 frontier models and six agent harnesses totaling 13,940 rollouts (with 1.49M tool calls profiled under Claude Code), unguided correction proves sharply difficult (4.9%--38.8% under Claude Code), with same-family GPT-6.1 Sol recovering only 9.5% of its own failures. Gemini 4 Neon leads overall Pass@1 (52.3%) and Pass@4 (55.5%), while DeepSeek V4.1-Flash surges from 38.0% Pass@1 to 51.8% Pass@4. Observed feedback lifts every model by +27.4 to +43.8 percentage points (to 44.5%--66.2%) with regression as low as 1.8%, while cutting median token consumption by up to 57%. Cross-harness sweeps preserve top-tier model rankings while exposing order-of-magnitude differences in compute and inference cost across scaffolds.

</details>

## Systems and networking

### [Paper In, Proof Out: Near-Automatic Verification of Distributed Systems Proofs](https://arxiv.org/abs/2612.50512)
*Afonso Tinoco, Pedro Ad\~ao, Bryan Parno et al.* · `cs.DC` · arXiv:2612.50512v1 · relevance 0.10

- **In one sentence**: Distributed protocols such as consensus underpin critical systems, yet subtle protocol flaws can go undiscovered for years as paper proofs are hard to review. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Distributed protocols such as consensus underpin critical systems, yet subtle protocol flaws can go undiscovered for years as paper proofs are hard to review. Machine-checked proofs offer stronger assurance but are rarely built in practice, given the expertise and substantial effort they require. To challenge this state of affairs, we present Tagides, an end-to-end system that takes a distributed-protocol paper and uses AI agents to produce a machine-checked safety proof or a verified counterexample while confining human effort to specification review. Tagides pairs PyDaf, a Python DSL supplying distributed-system abstractions and proof-generating tactics compiled to Dafny, with an orchestrator that checks specifications against the paper and freezes them before proof and counterexample search, shrinking the search space and barring agents from altering protocol rules to make proofs pass. When proving the Streamlet protocol by hand, PyDaf cuts code by $3.5\times$ relative to native Dafny. On ten core protocols, Tagides proves all eight safe ones while producing verified counterexamples on the two flawed ones (Zyzzyva and Original IBFT). Across 110 consensus papers, single unattended runs model 93 (84.5%) and prove safety for 37 (33.6%).

</details>

### [A 60.6 mW 0.386 mm^2 Automatic Speech Recognition Accelerator with K/V Local Token Merging and Phase-Aware Scheduling](https://arxiv.org/abs/2612.50550)
*Tseng-Jen Li, Tian-Sheuan Chang* · `cs.AR` · arXiv:2612.50550v1 · relevance 0.06

- **In one sentence**: Transformer-based models have revolutionized Automatic Speech Recognition (ASR) with high accuracy, but their deployment on edge devices is severely constrained by both the matrix-multiplication workload and data movement. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Transformer-based models have revolutionized Automatic Speech Recognition (ASR) with high accuracy, but their deployment on edge devices is severely constrained by both the matrix-multiplication workload and data movement. This paper presents a low-power ASR accelerator through algorithm and hardware optimizations. The algorithm optimization exploits the sensitivity of Q/K/V inputs to merge tokens within a 16-token local window only on the inputs of the key and value projections (KV-LTM) for workload reduction, while retaining the sensitive inputs of the query projection for better performance. The hardware design minimizes external data access with phase-aware scheduling to schedule two matrix-multiplication engines in parallel during the KV-LTM phase and in a pipelined manner during the remaining phases, enabling intermediate data forwarding between engines without external memory access. The massive data movement of model weights is reduced by sharing weights among multiple computing blocks in each engine to enable spatial data reuse. The implementation in a 16-nm process consumes 60.6 mW and occupies a core area of 0.386 mm^2 at a 1 GHz clock frequency, with negligible performance loss compared to the software Whisper-Base model. The proposed accelerator achieves higher energy efficiency and area efficiency than previous works at the core level. At the system level, including external DRAM access, the accelerator achieves 44.7 us/token and 5.87 uJ/token for a 30-s audio window, paving the way for efficient ASR on resource-constrained edge devices.

</details>

## Human-computer interaction

### [Conveying Causality Through Visualization: A Survey of Visual Causal Inference](https://arxiv.org/abs/2612.49780)
*Arran Zeyu Wang, David Borland, David Gotz* · `cs.HC` · arXiv:2612.49780v1 · relevance 0.12

- **In one sentence**: While data visualization has historically focused on revealing frequencies, correlations, and other descriptive patterns, relying on descriptive statistics alone during exploratory data analysis may lead to spurious conclusions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

While data visualization has historically focused on revealing frequencies, correlations, and other descriptive patterns, relying on descriptive statistics alone during exploratory data analysis may lead to spurious conclusions. Consequently, Visual Causal Inference (VCI) has emerged as a critical research topic, combining data visualization, an understanding of human perception and cognition, human-computer interaction, and the rigor of statistical causal inference and modeling. Reflecting the broad applicability of such work, the literature surrounding VCI has addressed a variety of research questions, fragmented across different contribution types, venues, and application domains. This paper provides the first systematic review of the VCI landscape and proposes a taxonomy for structuring the domain across three core categories: the Structural Pillar, examining interactive visual analytics techniques with a graphical structure presenting causal structures; the Augmentative Pillar, exploring techniques to estimate causal effects using auxiliary representations; and the Cognitive Pillar, studying how humans perceive and comprehend causality from visualizations. By synthesizing these areas, we map the current design space and identify critical gaps and emerging opportunities in VCI, calling for future actions in unifying the pillars, navigating design trade-offs, and bridging the evaluation gap for better visual communication of causality.

</details>

### [Towards Intervention Policies on Social Media for a Better Society: Understanding Users' Behavior and Validating Generative Simulations](https://arxiv.org/abs/2612.49171)
*Azza Bouleimen* · `cs.CY` · arXiv:2612.49171v1 · relevance 0.06

- **In one sentence**: Undesired behaviors in online environments such as misinformation and hate speech are a concerning widespread phenomenon, especially on social media. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Undesired behaviors in online environments such as misinformation and hate speech are a concerning widespread phenomenon, especially on social media. These harms present serious consequences on public health, democracy and mental health. This thesis acknowledges the importance of effective intervention policies implemented in online social platforms to mitigate these harms. A review of the current state of the art revealed the limited efficiency of most interventions and the counter-productivity of some others. This work identified two gaps potentially behind the ineffectiveness of mitigation measures: (i) a lack of understanding of users' behavior online, and (ii) inadequate methods for designing intervention policies. This thesis is structured around two main goals: (1) understanding users' behavior online, and (2) validating generative social media simulations. When addressing goal (1), my work revealed that online search helps to confirm true news but not as much to refute false ones. In addition, I found that, unlike the widespread belief that users radicalize through time, less toxic users leave the conversation at some point, giving the false impression that the overall toxicity level of the community is increasing. When addressing goal (2), I focused on two validation aspects missing in the literature: validating group conversations on social media generated by LLMs, and investigating whether the Illusory Truth Effect (ITE), a cognitive bias involved in misinformation adoption, is present in LLMs in generative social media simulations. My results show that LLMs can be a good proxy for group conversations on social media, while they fail to systematically reproduce the ITE in simulations. This thesis work contributes to building better intervention policies for social media, making it, hopefully, a healthy and safe space for all, while preserving society's well-being.

</details>

## Information theory

### [Arithmetic Coding as a Tool for Accelerating Constrained Codes](https://arxiv.org/abs/2612.50020)
*Boris Ryabko* · `cs.IT` · arXiv:2612.50020v1 · relevance 0.11

- **In one sentence**: We propose a constrained coding method that exponentially reduces the encoding and decoding time complexity compared to previously known approaches. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We propose a constrained coding method that exponentially reduces the encoding and decoding time complexity compared to previously known approaches. The proposed method combines arithmetic coding with a compact floating-point representation of the conditional probabilities used during the coding process, achieving a redundancy of at most 3 bits and a per-symbol time complexity of O(log^3 n) without performing arithmetic operations on $O(n)$-bit integers.

</details>

### [Assembly Theory and the Limits of Compression Measures](https://arxiv.org/abs/2612.50829)
*Szymon Tworz, Wawrzyniec Bieniawski* · `cs.IT` · arXiv:2612.50829v1 · relevance 0.11

- **In one sentence**: Two length-twelve binary words share all repeats, their counts and maximum disjoint counts. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Two length-twelve binary words share all repeats, their counts and maximum disjoint counts. Five compression measures (LZ76, LZ77, LZW, Re-Pair and Sequitur) agree in both reading directions, yet the assembly indices (ASIs) are seven and eight. Over growing alphabets the additive gap can grow linearly with word length. All five measures reverse the ASI ranking for a second pair. At length fifteen the reversal survives all Re-Pair digram ties and both LZ77 overlap conventions. Across 28,000 tRNA shuffles, the Spearman correlation of ASI with LZW is 0.863 when pooled, but its mean within source sequences stays below 0.02 in either reading direction.

</details>

## High-energy theory and gravity

### [Gravitational Wave Echoes from Dyonic Black Holes in Non-Linear Electrodynamics](https://arxiv.org/abs/2612.50791)
*Chengye Yu, Sobhan Kazempour, Sichun Sun et al.* · `gr-qc` · arXiv:2612.50791v1 · relevance 0.19

- **In one sentence**: We investigate gravitational wave echoes from a static, spherically symmetric dyonic black hole in Einstein gravity coupled to non-linear electrodynamics (NLED). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We investigate gravitational wave echoes from a static, spherically symmetric dyonic black hole in Einstein gravity coupled to non-linear electrodynamics (NLED). Using linear perturbations of a scalar field, we find that there exists a parameter range for the magnetic charge, the NLED couplings, and the black hole mass for which the effective potential develops a double-peak structure (or a photon-sphere barrier bounded by an outer AdS potential wall in asymptotically AdS spacetimes) in the tortoise coordinate, forming a trapping region that generates gravitational-wave echoes. We then map the scalar perturbation to the gravitational wave strain and evaluate the optimal signal-to-noise ratio (SNR) for the LIGO-Hanford, LIGO-Livingston, and Virgo detector network. Our results indicate that, for detector-frame masses in the range $(10-400)M_{\odot}$ and peak strains around $10^{-23}$--$10^{-21}$, the echo signal can yield appreciable network SNRs, suggesting that NLED-induced echoes provide a promising probe of strong-field corrections beyond Maxwell electrodynamics.

</details>

### [Entropy of Black Hole Singularities](https://arxiv.org/abs/2612.50798)
*Igor Volovich* · `gr-qc` · arXiv:2612.50798v1 · relevance 0.18

- **In one sentence**: An extension of Schwarzschild--Kruskal black hole spacetime is constructed in the category of piecewise-smooth geometric structures. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

An extension of Schwarzschild--Kruskal black hole spacetime is constructed in the category of piecewise-smooth geometric structures. The analogy with billiard books plays an essential role. The extension is not unique. The various extensions are described by tree graphs. Thus, a multiverse is associated with each extension. Within this approach, a complete piecewise-smooth Hamiltonian flow of geodesics is constructed. We propose to describe the uncertainty in the choice of extension beyond the singularity by means of information entropy. A probability distribution is introduced on an ensemble of tree graphs, and the entropy corresponds to this distribution. A spherically symmetric black hole is characterized not only by its mass parameter but also by a probability distribution on random tree graphs, i.e., multiverses. In addition to the well-known Bekenstein--Hawking thermodynamic entropy associated with the horizon, a black hole also possesses a second entropy, of an informational nature, associated with the curvature singularity. The singularity entropy is also considered for the metrics of the charged Reissner--Nordstr\"om black hole and the rotating Kerr black hole.

</details>

## Statistical physics

### [Hamiltonian-Informed Neural Network Reconstruction of Spectral Functions in the Impurity Hubbard Model](https://arxiv.org/abs/2612.50891)
*Sayan Mitra, Shouvik Sur, Chandan Setty* · `cond-mat.str-el` · arXiv:2612.50891v1 · relevance 0.19

- **In one sentence**: Calculating single-particle spectral functions in strongly correlated systems is costly because the Hilbert space grows exponentially. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Calculating single-particle spectral functions in strongly correlated systems is costly because the Hilbert space grows exponentially. We train a convolutional neural network (CNN) on exact-diagonalization (ED) data to predict the momentum-resolved spectrum of a one-dimensional Hubbard model with a local potential impurity. Given the particle-addition and particle-removal Hamiltonians and the half-filled ground-state energy and wave function, the CNN reproduces the broad Hubbard bands and the evolution of a sharp in-gap zeron tied to a Green's-function zero. Once trained, it scans impurity strength rapidly and accurately without repeated diagonalization of the addition/removal sectors. Grad-CAM attribution, however, assigns mixed sector contributions to each Hubbard band, which we trace to rotations that mix the input channels typical of neural networks. These results establish a proof-of-concept for Hamiltonian-informed surrogates while exposing a key vulnerability of neural networks: that speed and accuracy do not imply physics learning.

</details>

### [Coupled Tensor Networks for Dynamical Phase Transitions](https://arxiv.org/abs/2612.49611)
*Yixin Zhao, Zixuan Lu, Fei Yan et al.* · `quant-ph` · arXiv:2612.49611v1 · relevance 0.17

- **In one sentence**: In stochastic many-body dynamics, ensembles of rare trajectories undergo dynamical phase transitions, from active-inactive coexistence in glass formers to criticality in particle transport. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In stochastic many-body dynamics, ensembles of rare trajectories undergo dynamical phase transitions, from active-inactive coexistence in glass formers to criticality in particle transport. Their long-time statistics are encoded in the leading eigenstates of tilted generators, yet interphase barriers and closing gaps trap single-state solvers. These eigenstates lie in a low-dimensional subspace of competing phases. We construct this subspace with coupled tensor networks and obtain the eigenstates by projecting the generator onto it. Realized with matrix product states, this approach reaches 3D volumes tenfold beyond prior work, resolves narrow coexistence in kinetically constrained models, tracks 2D spectral gap closure in exclusion processes, and extends to non-Hermitian currents. More broadly, it offers a principled route to metastability and phase competition across many-body physics.

</details>

## Condensed matter

### [Fractional quantum Hall liquid-superfluid transition for bosons in the lowest Landau level](https://arxiv.org/abs/2612.49755)
*Subhradeep Mahata, Koji Kudo, J. K. Jain* · `cond-mat.mes-hall` · arXiv:2612.49755v1 · relevance 0.20

- **In one sentence**: Bosons in the lowest Landau level (LLL) have long been known, theoretically, to exhibit the fractional quantum Hall effect (FQHE). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Bosons in the lowest Landau level (LLL) have long been known, theoretically, to exhibit the fractional quantum Hall effect (FQHE). In an exact-diagonalization study of bosons on a lattice with on-site interaction for a range of filling factors including $\nu=1/2$, $2/3$, $3/4$, and $1$, we find a transition from the FQHE to a superfluid phase with increasing hopping strength at a fixed interaction strength. We argue that the superfluid phase arises when, because of lattice effects, some states of the LLL become inaccessible. Unlike previous studies in which superfluidity emerges from a dispersive LLL, we observe that superfluid correlations can emerge even when the lowest single-particle multiplet remains exactly degenerate.

</details>

### [Hydrodynamic attractor of constant Knudsen number in ultracold atoms near unitarity](https://arxiv.org/abs/2612.48465)
*Li Yan* · `cond-mat.quant-gas` · arXiv:2612.48465v1 · relevance 0.13

- **In one sentence**: We propose a protocol that allows a hydrodynamic attractor to be identified in a homogeneous Fermi gas near unitarity, without reconstructing the full dynamical trajectory. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We propose a protocol that allows a hydrodynamic attractor to be identified in a homogeneous Fermi gas near unitarity, without reconstructing the full dynamical trajectory. Within a relaxation-time description, a bidirectional exponential ramp of the scattering length keeps the Knudsen number fixed during time evolution, yielding an exact fixed-point solution for the normalized bulk pressure. A family of stable fixed points defines the constant-Kn attractor, whose inverse is linear in Kn. Measurable through Tan's contact, the attractor predicts two complementary linear relations: between the inverse asymptotic plateau and Kn, and between the inverse effective relaxation time of the transient evolution and Kn. The simultaneous observation of both linearities would provide direct and stringent evidence for hydrodynamic attractor behavior in near-unitary cold atoms.

</details>

## Particle physics

### [High-energy xenon recoils from thermal Majorana dark matter in the muon portal](https://arxiv.org/abs/2612.50169)
*Da Huang, Jia-Jun Wu, Chao-Qiang Geng* · `hep-ph` · arXiv:2612.50169v1 · relevance 0.19

- **In one sentence**: The LUX-ZEPLIN experiment has reported a nuclear recoil candidate at 248 keV. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The LUX-ZEPLIN experiment has reported a nuclear recoil candidate at 248 keV. We show that thermal Majorana dark matter coupled to muons can account for it while producing very few recoils at low energies. Two Majorana fermions interact with the photon through loops of a muon and a charged scalar. They couple to muons with equal strength and form a pseudo-Dirac state, so that an approximate dark charge protects their small mass splitting of about 300 keV. Elastic scattering through one photon is weak, because a Majorana fermion has only an anapole moment. The transition to the heavier fermion has a charge radius that couples to the whole nucleus, and the energy it requires shifts the recoils to high energies. A scalar close in mass to the dark matter enhances the transition, which compensates for the small number of sufficiently fast halo particles. We find that two-photon exchange dominates elastic scattering if the charged scalar is heavier than the dark matter by less than about 2 GeV, and that its interplay with the transition determines the viable mass gaps. With the coupling fixed by the relic abundance and the nuclear charge distribution measured in electron scattering, the model accounts for the candidate at all dark matter masses considered, from 0.5 to 5 TeV. The recoils from the transition are expected mainly between 100 and 300 keV, a pattern that larger xenon exposures can test.

</details>

### [Topological Freeze-in of Dark Matter](https://arxiv.org/abs/2612.50936)
*Bhaskar Das, Sagnik Mukherjee, James Unwin* · `hep-ph` · arXiv:2612.50936v1 · relevance 0.18

- **In one sentence**: A confining dark sector can carry an exactly conserved topological `Skyrme' current which measures dark baryon number. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A confining dark sector can carry an exactly conserved topological `Skyrme' current which measures dark baryon number. Gauging the Skyrme current gives rise to the topological portal, and the dark sector can be connected to the Standard Model via kinetic mixing of the $Z'$ with the hypercharge gauge boson, leading to a mass dimension seven portal operator of the form $Z'\partial \chi\partial \chi\partial \chi$. We highlight that such an operator construction is ideal for realizing a high-dimensional UV freeze-in scenario, which we call topological freeze-in. If the mass of the $Z'$ mediator is sufficiently large compared to the highest temperature of the Standard Model thermal bath ($m_{Z'}\gg T_{\rm Max}$) that the mediator can be integrated out, this presents a compelling example of a dimension nine freeze-in operator. Notably, if reheating is not instantaneous, then the dark matter abundance produced via such high-dimensional operators can be significantly enhanced compared to the instantaneous approximation. Another desirable feature of this topological portal is that the dark matter is automatically stabilised by the unbroken dark flavour symmetry without the need for ad hoc stabilizing symmetries. Topological freeze-in therefore provides a unified framework in which the portal, dark matter stability, and the interactions responsible for freeze-in all originate from the same underlying confining gauge theory.

</details>

## Nuclear physics

### [Probing nuclear structure with directed flow in $^{20}$Ne+$^{20}$Ne collisions at $\sqrt{s_{\rm NN}}=3$ GeV](https://arxiv.org/abs/2612.50323)
*Jing Gu, Jinhui Chen, Jie Zhao* · `nucl-th` · arXiv:2612.50323v1 · relevance 0.14

- **In one sentence**: Elliptic and higher-order flow in high-energy light-ion collisions probe the initial nuclear geometry. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Elliptic and higher-order flow in high-energy light-ion collisions probe the initial nuclear geometry. At collision energies of a few GeV, baryon stopping and the longer spectator passage time may make directed flow ($v_1$) sensitive to the spatial distribution of nucleons. We investigate the sensitivity of directed flow to the nuclear structure of $^{20}$Ne and its dependence on collision energy. We use the ultrarelativistic quantum molecular dynamics (UrQMD) model to calculate charged-particle $v_1$ as a function of pseudorapidity and transverse momentum in $^{20}$Ne+$^{20}$Ne collisions at $\sqrt{s_{\rm NN}}=3$ and 200 GeV. A spherical Woods-Saxon density serves as the reference for comparison with a deformed Woods-Saxon density and a five-$\alpha$ clustered configuration. Supplementary calculations are performed at 3 GeV using JAM with a momentum-dependent mean field. At 3~GeV, both the deformed and clustered configurations yield smaller $v_1$ at low transverse momentum and a smaller magnitude of $v_1$ at intermediate pseudorapidity than the spherical reference. The JAM calculations reproduce this qualitative trend. In UrQMD, the directed flow signal at low transverse momentum is of order $10^{-2}$ at 3~GeV and $10^{-4}$-$10^{-3}$ at 200~GeV. With the available statistics, the differences among the three configurations are more clearly resolved at 3 GeV. The larger directed flow signal at low energies facilitates the experimental resolution of comparable relative changes in $v_1$ due to nuclear structure. Our results suggest that low-energy directed flow can provide a complementary probe of light-nuclear structure alongside measurements of elliptic and higher-order flow at high energies.

</details>

### [Walecka meets Bethe--Weizs\"acker: From infinity to nuclei and beyond](https://arxiv.org/abs/2612.49668)
*Luiz L. Lopes* · `nucl-th` · arXiv:2612.49668v1 · relevance 0.11

- **In one sentence**: Starting from Walecka-type models of quantum hadrodynamics (QHD) within the mean-field approximation for infinite homogeneous nuclear matter, I estimate all five coefficients of the Bethe--Weizs\"acker mass formula without introducing additional free parameters. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Starting from Walecka-type models of quantum hadrodynamics (QHD) within the mean-field approximation for infinite homogeneous nuclear matter, I estimate all five coefficients of the Bethe--Weizs\"acker mass formula without introducing additional free parameters. Remarkably, not a single differential equation needs to be solved numerically throughout the entire nuclear matter calculation, which reduces to algebraic equations and numerical quadratures. The only additional ansatz regarding the spatial structure of nuclear matter is the density profile $n(z)$. Both the Heaviside and Woods--Saxon distributions are considered, with the diffuseness of the latter determined variationally. The introduction of a diffuse surface reduces the surface coefficient from 46--54 MeV to 19--21 MeV. For four QHD parametrizations, the predicted binding energies per nucleon of eleven benchmark nuclei exhibit mean absolute percentage deviations below 2\% relative to the AME2020 data, after readjusting the scalar meson mass without altering any homogeneous matter properties. For the L3$\omega\rho$ parametrization, the analysis is extended to 250 nuclei, yielding mean deviations of only 0.62\% and 0.59\% for the constant and mass-dependent asymmetry coefficients, respectively. I further construct a unified neutron star equation of state (EOS) in which the same QHD parametrization describes nuclear clusters, the free neutron gas, and homogeneous matter in $\beta$ equilibrium. Comparison with CUTER v2 reveals remarkable agreement throughout the outer crust and relative differences of $\lesssim 0.5\%$ in all analyzed macroscopic neutron star properties, despite the considerable simplicity of the proposed formalism.

</details>

## Quantum information and computing

### [Quantum Machine Learning through Quantum Jumps with Provable Guarantees](https://arxiv.org/abs/2612.50858)
*Muchun Yang, Xi Huang, Di Luo* · `quant-ph` · arXiv:2612.50858v1 · relevance 0.26

- **In one sentence**: Machine learning has attracted considerable interest as a potential application of quantum computing. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Machine learning has attracted considerable interest as a potential application of quantum computing. However, training variational quantum models remains challenging and often computationally expensive. Here, we introduce quantum jump learning (QJL), a gradient-free framework for quantum machine learning with provable guarantees. For a fixed data encoding, QJL iteratively updates the quantum state through a local trace-preserving channel without requiring circuit optimization or postselection. We prove exponential convergence of the averaged dynamics, relate the prediction risk of the stationary state to the spectrum of the data Hamiltonian, and derive a uniform generalization bound. We further introduce a gradient-free search that adjusts the encoding schemes by comparing predictions across separate QJL runs without differentiating through the quantum evolution. Numerical simulations and experiments on a superconducting quantum processor demonstrate competitive performance on MNIST, Fashion-MNIST, and CIFAR-10 classification tasks. QJL combines rigorous theoretical guarantees with efficient experimental implementation, opening a path toward efficient, gradient-free quantum machine learning.

</details>

### [Clifford ergotropic gaps and capacity: Witnesses of quantum errors and absolute stabilizerness](https://arxiv.org/abs/2612.50298)
*Mrinmoy Samanta, Sudipta Mondal, Tanoy Kanti Konar et al.* · `quant-ph` · arXiv:2612.50298v1 · relevance 0.17

- **In one sentence**: In realistic quantum architectures, the unitary operations that maximize the extractable work from a quantum system are often restricted to the underlying physical implementation. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In realistic quantum architectures, the unitary operations that maximize the extractable work from a quantum system are often restricted to the underlying physical implementation. Clifford ergotropy (CE) addresses this restriction by limiting the allowed operations to global Clifford unitaries. We introduce the notion of k-local Clifford ergotropic gap (CEG) defined as the difference between the global and k-local Clifford ergotropies, and global Clifford ergotropic capacity (GCEC), which is defined as the ergotropy that remains after the Clifford anti-ergotropy is subtracted from the CE. For stabilizer states, we prove that the CEG reduces to the difference between the sum of the von-Neumann entropies of all k marginals and that of the entire state. We derive the conditions under which CEG identifies the locations of one or two error qubits in a stabilizer code state, thereby connecting thermodynamics with error correction. We illustrate that the proposed prescription works for the [[5,1,3]] code. Importantly, this finding can be beneficial for quantum error correction -- combining CEG with syndrome measurements allows us to determine both the locations and types of errors affecting upto two qubits, which single-shot syndrome measurements alone cannot achieve. Moreover, for single-and two-qubit states, a larger GCEC certifies that a stabilizer state is not absolutely stabilizer and, when expressed in terms of correlation functions, can detect entangled states in specific classes of two-qubit states.

</details>

## Optics and atomic physics

### [Time-resolved core-resonant self-diffraction spectroscopy: a perspective](https://arxiv.org/abs/2612.50473)
*Laura Foglia, Naman Agarwal, Dieter Engel et al.* · `physics.optics` · arXiv:2612.50473v1 · relevance 0.14

- **In one sentence**: Core-resonant self-diffraction (SD) spectroscopy at extreme ultraviolet wavelengths was recently reported as a novel and promising spectroscopic tool. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Core-resonant self-diffraction (SD) spectroscopy at extreme ultraviolet wavelengths was recently reported as a novel and promising spectroscopic tool. Here we propose its time-resolved extension, in which the delay between the two pulses probes the coherence of core excitations. As a first test, we report time-resolved SD traces at the Fe M2,3 edge. The traces are dominated by the pulse autocorrelation but show an asymmetry that arises from both the experimental geometry and the material response. Building on this analysis, we identify the requirements to isolate the material response and the constraints that phase matching, absorption and pulse-front tilt impose when moving to shorter pulses and to soft and hard X-rays. This defines a route towards resonant X-ray photon echo, which would distinguish homogeneous from inhomogeneous broadening at core resonances, a distinction inaccessible to linear spectroscopy.

</details>

### [ultrafastQ: an open-source library for strong-field and attosecond quantum optics](https://arxiv.org/abs/2612.49608)
*Payman Kazemikhah, Ruolun Zhang, Byunghoon Kim et al.* · `physics.optics` · arXiv:2612.49608v1 · relevance 0.14

- **In one sentence**: Strong-field and attosecond physics are entering a regime in which the quantum statistics of light can influence the nonlinear response of matter as profoundly as its mean intensity. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Strong-field and attosecond physics are entering a regime in which the quantum statistics of light can influence the nonlinear response of matter as profoundly as its mean intensity. Here we introduce \uq{}, an open-source Python library that bridges quantum optics, strong-field matter dynamics, emission, and detection within a unified computational framework, with explicit assessments of numerical convergence and model validity. Using bright squeezed vacuum, we show how the interplay between photon fluctuations and nonlinear matter dynamics yields enhanced harmonic bunching, conditional photon statistics, and model-dependent suppression of the harmonic plateau. Remarkably, in two-band calculations for ZnO at one-fifth of the critical-density intensity, the \fSolShotsBeyond\% of shots exceeding the critical-density field account for a fraction \fSolShareNc{} of the above-gap interband yield, revealing how rare fluctuations can dominate observables beyond conventional models' validity. With \nChecks{} validation checks, including \fEvIcPass{} independent-code comparisons and \nEvRD{} checks based on experimental data, \uq{} establishes a reproducible platform for exploring quantum-driven nonlinear phenomena and guiding a new generation of strong-field and attosecond experiments.

</details>

## Fluids and plasma

### [A closed-form solution for the maximum spreading of an impacting drop](https://arxiv.org/abs/2612.50381)
*Dmitry Zharikov, Maxim Piskunov, Dmitry Kolomenskiy* · `physics.flu-dyn` · arXiv:2612.50381v1 · relevance 0.16

- **In one sentence**: A new concise expression for the maximum spreading factor of an impacting drop is derived from a reduced-order model that accounts for inertia, viscous friction and Taylor-Culick retraction. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A new concise expression for the maximum spreading factor of an impacting drop is derived from a reduced-order model that accounts for inertia, viscous friction and Taylor-Culick retraction. The formula recovers the expected asymptotic limits, and its two empirical coefficients are calibrated against Navier-Stokes simulations.

</details>

### [Spatio-temporal energy spectra of drops in turbulence](https://arxiv.org/abs/2612.50353)
*Ianto Cannon, Daniel Mor\'on, Marc Avila et al.* · `physics.flu-dyn` · arXiv:2612.50353v1 · relevance 0.12

- **In one sentence**: We present spatio-temporal energy spectra of drops in homogeneous isotropic turbulence, computed from an ensemble of hundreds of direct numerical simulations of the Cahn--Hilliard--Navier--Stokes equations across Weber numbers $\mathrm{We}\in\{0.73,\,1.82,\,2.91,\,3.64\}$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We present spatio-temporal energy spectra of drops in homogeneous isotropic turbulence, computed from an ensemble of hundreds of direct numerical simulations of the Cahn--Hilliard--Navier--Stokes equations across Weber numbers $\mathrm{We}\in\{0.73,\,1.82,\,2.91,\,3.64\}$. Simulations are analysed during the stage of dynamic equilibrium between the drop and the surrounding turbulence, before breakup occurs. We compute spatio-temporal spectra of the turbulent kinetic energy, the interfacial force exerted on the fluid, and the interfacial area of the drops. The force spectrum confirms that drops act as a spectral shortcut: absorbing kinetic energy from large, slow eddies and returning it to small, fast eddies, with a crossover near the drop diameter and inertial timescale. The interfacial area spectrum reveals that deformation energy is concentrated at the drop-diameter length scale and at slow oscillation frequencies.

</details>

## Biological physics

### [Biophysics-informed neural network (BioPINN) for spatial mapping of tissue fluidity](https://arxiv.org/abs/2612.50205)
*Sahil Islam, Madhurima Majumdar, Thamarailingam Athilingam et al.* · `physics.bio-ph` · arXiv:2612.50205v1 · relevance 0.10

- **In one sentence**: Inferring the mechanical state of a tissue from its cellular configurations remains a challenge in biological physics. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Inferring the mechanical state of a tissue from its cellular configurations remains a challenge in biological physics. Here, we introduce BioPINN, a compact biophysics-informed neural network that distinguishes solid-like and fluid-like regions of a tissue from cell shapes. Physical knowledge enters through the choice of input and training data: BioPINN is trained exclusively on simulated tissues far from the rigidity transition, yet it recovers the unseen phase boundary across a broad range of mechanical parameters. Its predictions are robust to measurement noise and biological variability. Despite being trained on passive tissues, BioPINN detects motility-driven fluidization in a simulated presomitic mesoderm explant and applied without retraining to microscopy images of the \textit{Drosophila} thorax, maps the evolving spatial pattern of fluid-like and solid-like regions during closure. We provide a freely accessible web application at https://thesahilgit.github.io/biopinn/ which enables users to generate spatial maps of tissue fluidity directly from microscopy images. These results establish a route to inferring collective tissue mechanics from routinely observable cellular structure, without requiring direct mechanical measurements.

</details>

### [A genetically encoded quantum voltage sensor based on a fluorescent-protein spin qubit](https://arxiv.org/abs/2612.50374)
*Vishvendra S. Poonia* · `cond-mat.mes-hall` · arXiv:2612.50374v1 · relevance 0.04

- **In one sentence**: The transmembrane potential is a primary state variable of living cells, yet no established technique measures it on an absolute scale at a defined molecular position without perturbing the cell. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The transmembrane potential is a primary state variable of living cells, yet no established technique measures it on an absolute scale at a defined molecular position without perturbing the cell. Optical indicators report voltage as a brightness, which also depends on expression, illumination, and bleaching. We propose a genetically encoded quantum voltage sensor that reports the membrane potential as a spin resonance frequency instead. The sensing element is the photoexcited triplet of a fluorescent protein, recently shown to work as an optically addressable spin qubit (Feder et al., Nature 645, 73, 2025). The transmembrane field shifts the zero-field splitting of this triplet through the Stark effect, and optically detected magnetic resonance reads the shift out. Exact diagonalization shows that the first-order response is odd under inversion of the molecular frame, so it vanishes for any ensemble without polar order, however well aligned. A sum-over-states estimate places the Stark coefficient between 0.03 and 0.5 MHz per V/um, consistent with a bound from the measured linewidth. A Poisson-Boltzmann calculation shows that a docked barrel admits several times more field than one-dimensional screening predicts, yet the chromophore still sees only 1e-3 to 1e-1 of the core field. The optical cycling manifold can supply up to about 333 photons per cycle (more than an NV center), so photostability poses the limit. At the central coefficient, for an oriented and embedded construct, one action potential is resolved in one snapshot from a 0.55 um pixel, and a 1 mV reading of the resting potential needs a pixel about 18 um across. The proposed sensor establishes a route to calibrated voltage imaging from a genetically targeted position.

</details>

## Climate, atmosphere and Earth

### [Effective climate simulations underpin AI-based ENSO prediction](https://arxiv.org/abs/2612.49687)
*Jianan Wei, Yipeng Chen, Chenxi Yu et al.* · `physics.ao-ph` · arXiv:2612.49687v1 · relevance 0.05

- **In one sentence**: Artificial intelligence models for climate prediction increasingly rely on large archives of climate simulations, implicitly assuming that more training data yield better forecasts. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Artificial intelligence models for climate prediction increasingly rely on large archives of climate simulations, implicitly assuming that more training data yield better forecasts. Yet archive size alone does not determine how much forecast-relevant information can be transferred to the observed climate system. Here, we address this problem for El Ni\~no-Southern Oscillation (ENSO) prediction by developing an observation-constrained framework that attributes forecast-relevant knowledge to individual climate simulations. Applied to a 21-simulation multi-model archive, the framework reveals a highly uneven distribution of predictive knowledge. Neural networks trained using only the three highest-contribution simulations can recover the forecast skill of the full archive, including at long lead times across the boreal spring predictability barrier. In contrast, equally sized low-contribution subsets perform substantially worse, and removing these three simulations causes a loss of long-lead skill that cannot be recovered by training on the remaining 18. Independent physical diagnostics show that the emerged simulations more coherently preserve the progression from upper-ocean heat precursors to subsequent surface ENSO development. These results show that archive expansion improves climate prediction not simply by adding samples, but by increasing the coverage of effective and transferable predictive knowledge. They provide a basis for designing climate-AI training datasets around information content and dynamical fidelity rather than data volume alone.

</details>

### [TimesFM-Picker: Seismic Phase Picking With a General-Purpose Time-Series Foundation Model](https://arxiv.org/abs/2612.50713)
*Yusuf Sezer Car, \c{C}a\u{g}r{\i} Diner, Barathan Aslan et al.* · `physics.geo-ph` · arXiv:2612.50713v1 · relevance 0.05

- **In one sentence**: Deep-learning phase pickers are typically trained from scratch on large labeled seismogram archives and often lose accuracy in new regions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Deep-learning phase pickers are typically trained from scratch on large labeled seismogram archives and often lose accuracy in new regions. We test whether a general-purpose time-series foundation model, pretrained without seismic data, can serve as the basis of a phase picker instead. TimesFM-Picker keeps TimesFM 3.0 frozen and trains only a compact head, with fewer parameters than PhaseNet, to map its internal representations to P- and S-phase probabilities. Evaluated within and across two large benchmark datasets (STEAD and INSTANCE), it achieves higher F1 scores and fewer false alarms than PhaseNet trained on the same traces. The gains are largest for arrivals with a low signal-to-noise ratio and when a picker is applied to the dataset it was not trained on. With a tenth of the training data, TimesFM-Picker approaches or exceeds PhaseNet trained on all of it. Across datasets it also outperforms the pretrained PhaseNet and EQTransformer, which were trained on 16 to 22 times more traces, and it matches or outperforms a fine-tuned seismic foundation model (SeisLM). Inference, however, is more than three orders of magnitude slower than with PhaseNet. General time-series foundation models therefore merit further study in seismology, as backbones in their own right and as a starting point for seismic foundation models.

</details>

## Cosmology

### [Reconstructing the Unseen Cosmic Web for Precision Gravitational-Wave Cosmology](https://arxiv.org/abs/2612.50622)
*Ji-Yu Song, Xin Zhang* · `astro-ph.CO` · arXiv:2612.50622v1 · relevance 0.16

- **In one sentence**: We introduce "cosmic-web sirens," a new class of standard sirens that take redshifts from the three-dimensional cosmic web. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We introduce "cosmic-web sirens," a new class of standard sirens that take redshifts from the three-dimensional cosmic web. Standard dark-siren analyses model uncataloged galaxies as a uniform background, losing this structure. We recover it by Wiener filtering the observed galaxies. With 302 GWTC-6.0 dark sirens and GLADE+, DES-Y6, and DESI DR1, we measure $H_0$ to 14%, 11% tighter than the LVK dark-siren baseline and 6% tighter than uniform completion of these catalogs. Paired with Stage-IV galaxy surveys, post-O5 GW detectors can reach below 2% on $H_0$, enough to arbitrate the Hubble tension.

</details>

### [A Non-Parametric Test of the Cosmic Distance Duality Relation at High-Redshift Using Artificial Neural Network](https://arxiv.org/abs/2612.50629)
*Wen Yao, Yukang Xie, Nan Liang* · `astro-ph.CO` · arXiv:2612.50629v1 · relevance 0.13

- **In one sentence**: We present a non-parametric test of the cosmic distance duality relation (DDR) by using artificial neural network (ANN) reconstructions of luminosity distance from type Ia supernovae (SNe Ia) with the Dark Energy Survey (DES) Dovekie, gamma-ray bursts (GRBs) with 15 years of the Fermi-GBM compilatio… (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We present a non-parametric test of the cosmic distance duality relation (DDR) by using artificial neural network (ANN) reconstructions of luminosity distance from type Ia supernovae (SNe Ia) with the Dark Energy Survey (DES) Dovekie, gamma-ray bursts (GRBs) with 15 years of the Fermi-GBM compilation at high-redshift up to $z \sim 8$ and angular diameter distances from baryon acoustic oscillation (BAO) samples with the Sloan Digital Sky Survey (SDSS) and the Dark Energy Spectroscopy Instrument (DESI) DR2 measurements. We use the loss combines a chi-square term based on the observational covariance Kullback--Leibler (KL) divergence to obtain mean reconstructions and pointwise predicted uncertainty bands in both distance sectors. We find significant DDR deviation within $3\sigma$ over the redshift range at $1.3\lesssim z\lesssim 2.5$ with DES+Fermi+DESI; whereas no significant DDR deviation within $3\sigma$ over the redshift range with DES+Fermi+SDSS. These features motivate a careful treatment of reconstruction uncertainty and sparse angular diameter distance data when applying neural networks to model-independent DDR tests.

</details>

## Galaxies

### [Not the Black Hole: Gaia Resolves a Flare in an Active Galaxy into a Likely Supernova beside the Nucleus](https://arxiv.org/abs/2612.51160)
*Alexander Plavin* · `astro-ph.HE` · arXiv:2612.51160v1 · relevance 0.14

- **In one sentence**: Flares at the centres of galaxies show how black holes feed and tear stars apart. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Flares at the centres of galaxies show how black holes feed and tear stars apart. But stars also explode there, and images from the ground easily blend such a supernova with the nucleus. Gaia can tell them apart: for ten years this satellite scanned the whole sky again and again, resolving details of about $0.1''$. We demonstrate this with a visible flare of 2019 in the Seyfert galaxy NGC 2110, which had been attributed to its active nucleus. Gaia's individual observations, now public, show that the light came from a separate source, $0.65''$ or 110 pc in projection from the black hole. The source outshone the visible nucleus, faded fivefold in 54 days, and was absent both before and after. Its luminosity, its fading and its spectra, also taken by Gaia, show that it was most likely a supernova. To our knowledge, this is the first transient separated from a galaxy's nucleus in Gaia's published pixels. Gaia could have revealed a source ten times fainter, or one several times closer to the nucleus. Its archive holds such observations for galaxies over the whole sky. They can uncover supernovae that hide among the flares ascribed to black holes, and leave a cleaner sample of flares that are truly nuclear.

</details>

### [A Maxwell-Like Hydrodynamic Description of Rotation-Velocity Patterns in Spiral Galaxies](https://arxiv.org/abs/2612.50268)
*Bogdan {\L}obodzi\'nski* · `astro-ph.GA` · arXiv:2612.50268v1 · relevance 0.12

- **In one sentence**: We present a regularized classical-fluid description of spiral-galaxy rotation curves based on a Maxwell-like reformulation of fluid dynamics and a Boltzmann transport approximation for turbulent disk gas. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We present a regularized classical-fluid description of spiral-galaxy rotation curves based on a Maxwell-like reformulation of fluid dynamics and a Boltzmann transport approximation for turbulent disk gas. A vorticity field constrained by boundary data near the galactic center is fitted to IC 0342, NGC 0660, NGC 1365, NGC 5194, NGC 5457, NGC 5236, and the Milky Way. The analytical model reproduces the main inner and outer features of the measured curves, but its phenomenological agreement does not by itself determine the underlying mass distribution or exclude dark components.

</details>

## Exoplanets and planetary science

### [Gaia DR4 Reveals the Retrograde Orbit and Kozai Libration of the Eccentric Giant Planet HD 4113 Ab](https://arxiv.org/abs/2612.49222)
*Marvin Morgan, Jerry W. Xuan, Darryl Z. Seligman* · `astro-ph.EP` · arXiv:2612.49222v1 · relevance 0.10

- **In one sentence**: High-eccentricity giant planets are natural progenitors of hot Jupiters through migration driven by von Zeipel--Lidov--Kozai (ZLK) cycles. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

High-eccentricity giant planets are natural progenitors of hot Jupiters through migration driven by von Zeipel--Lidov--Kozai (ZLK) cycles. However, testing this formation channel requires measurements of not only eccentricity but also the mutual inclination ($\Delta I$) between the planet and perturber orbits, which cannot be constrained by radial velocities (RVs) alone. HD 4113 A hosts a highly eccentric giant planet discovered via RVs, HD 4113 Ab ($a\simeq1.3$ au, $e\simeq0.90$), and a directly imaged brown dwarf companion, HD 4113 C ($a\simeq32$ au, $e\simeq0.54$). We jointly fit the Gaia DR4 epoch astrometry, Hipparcos astrometry, and 22 years of RVs for HD 4113 A, along with the relative astrometry of C. This yields a true mass of $2.5^{+0.5}_{-0.6}\,M_{\rm Jup}$ for Ab and the three-dimensional orientations of both orbits. Although the sky-plane inclinations of Ab and C differ by only $\simeq50^\circ$, we find that Ab orbits retrograde relative to the brown dwarf, with a mutual inclination of $\Delta I=113^{+10}_{-7}{}^\circ$. In most posterior draws, the argument of periastron of Ab relative to the invariable plane librates about $90^\circ$. HD 4113 Ab is therefore the first exoplanet known to librate in the Kozai resonance. The eccentricity of Ab oscillates between $\simeq0.76$ and $\simeq0.92$ and is near its maximum today. Even at peak eccentricity, however, the planet typically comes no closer than $\simeq0.11$~au to its host star, too far for efficient tidal migration. These results illustrate that even sustained ZLK cycles driving a giant planet to $e\simeq0.9$ need not lead to the formation of a hot Jupiter.

</details>

### [Simultaneous H$\alpha$ Polarimetric and Spectral Differential Imaging of AB Aur: A Localized H$\alpha$ Excess at $f_1$ and the Optical Variation of AB Aur b](https://arxiv.org/abs/2612.50787)
*Taichi Uyama, Miles Lucas, Jun Hashimoto et al.* · `astro-ph.EP` · arXiv:2612.50787v1 · relevance 0.07

- **In one sentence**: AB Aur hosts a complex protoplanetary disk and an enigmatic signal widely identified as a protoplanet (AB Aur b). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

AB Aur hosts a complex protoplanetary disk and an enigmatic signal widely identified as a protoplanet (AB Aur b). We present 2024 Subaru/SCExAO+VAMPIRES imaging with simultaneous narrowband H$\alpha$ and adjacent-continuum (H$\alpha$_cont) filters, which allows polarimetric and spectral differential imaging (PDI and SDI) on the same data set, with simultaneous SCExAO/CHARIS near-infrared imaging, and re-reduced 2021 VLT/SPHERE/ZIMPOL H$\alpha$/continuum data. VAMPIRES detected AB Aur b in total intensity in both filters, with no large change in shape and a polarization below $24\%$. CHARIS also detected it, whereas ZIMPOL did not. Since 2020 its optical flux has varied more than the star's, while its near-infrared brightness remained similar, suggesting they trace different components. Like the HST H$\alpha$ variability, this is a potential signature of variable accretion. These results and earlier near-infrared and H$\alpha$ observations are consistent with an accreting object embedded in circumplanetary material. In H$\alpha$ polarized intensity the $S_2$ spiral, the bridge and the $f_1$ arm are detected. The $f_1$ arm follows a logarithmic spiral of sky pitch angle $67^\circ \pm 6^\circ$ out to an inflection node at $29 \pm 2$ au, beyond which it flattens to $39^\circ \pm 4^\circ$. After SDI, only $f_1$ retains a likely H$\alpha$ excess, which coincides with the brightest polarized emission at its radius in both filters and can arise from a local density or illumination enhancement scattering the stellar H$\alpha$ line or from in-situ H$\alpha$. The suppression of $S_2$ and the bridge and the stable stellar line-to-continuum ratio suggest that the excess is local to $f_1$ and may include an in-situ component.

</details>

## High-energy astrophysics

### [Millisecond-scale structures in stellar winds of massive stars probed by fast radio bursts](https://arxiv.org/abs/2612.49189)
*H. T. Lan, F. Y. Wang, Y. Ni et al.* · `astro-ph.HE` · arXiv:2612.49189v1 · relevance 0.20

- **In one sentence**: Mass loss through powerful stellar winds is a key process regulating the structure and evolution of massive stars and their interaction with the ambient environment. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Mass loss through powerful stellar winds is a key process regulating the structure and evolution of massive stars and their interaction with the ambient environment. Diagnostics of stellar mass-loss rates are strongly affected by wind clumping. Previous spectroscopic and X-ray observations have constrained the characteristic crossing timescales of stellar-wind clumps to the $10$--$10^3$ s range. However, whether clumps exist on even shorter timescales remains unknown. Recent observations support that some repeating fast radio bursts (FRBs) reside in massive binary systems. Here, we report millisecond-timescale clumps revealed through rotation measures (RMs) of repeating FRBs. This finding extends the scale of clumps by five orders of magnitude. Hydrodynamic line-deshadowing instability simulations successfully reproduce the stochastic RM fluctuations of FRBs observed over hourly to daily timescales, but fail to generate structures small enough to account for the fastest variations. These findings motivate a more comprehensive physical model for wind clumping, with implications for estimation of stellar mass-loss rates and, consequently, the evolution of massive stars.

</details>

### [Pressure anisotropy and magnetic fields in neutron stars through gravitational waves](https://arxiv.org/abs/2612.49830)
*Zhao-Wei Du, Xi-Long Fan* · `astro-ph.HE` · arXiv:2612.49830v1 · relevance 0.18

- **In one sentence**: The internal physics of neutron stars remains poorly understood, particularly the effects of strong magnetic fields and pressure anisotropy. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The internal physics of neutron stars remains poorly understood, particularly the effects of strong magnetic fields and pressure anisotropy. We derive orientation-dependent tidal equations for spherical stellar models, compare different equations of state (EoS), and analyze gravitational wave (GW) from binary neutron stars using Fisher information matrix and second-order Derivative Approximation for Likelihoods (doublet-DALI) methods. For SLy4 models with a magnetic field scale of $B_0=1.44\times10^{-2}\,\mathrm{km^{-1}}$ ($5\times10^{17}~\rm G$), root-mean-square (RMS) fractional tidal deformability departures are 31%--35% over 1.2--1.6 solar masses. Across six EoSs, modified stars have lower compactness at fixed tidal deformability; for the representative parameter set $(\kappa,\eta,\gamma,b_0)=(0.35,0.15,1.6,0.5)$, the paired root-mean-square departures are about 10%--12.5% over $100\le\Lambda\le800$. For a fixed EoS, resolving pressure anisotropy and magnetic field effects inside neutron stars may require signal-to-noise ratios (SNRs) of 11--53 for modes dominated by the radial orientation (or 14--88 for those dominated by the transverse orientation). Combining GW observations across different binary masses with independent measure of compactness or radius may help disentangle the effects of internal physics from EoS uncertainties and provide further information about neutron star physics.

</details>

## Stars and the Sun

### [Large Solar Flare Prediction Using Multimodal Fusion Models with High-energy-density Parameters and Nonpotentiality-parameter Maps](https://arxiv.org/abs/2612.50148)
*Yanfang Zheng (School of Computer Science, Jiangsu University of Science, Technology et al.* · `astro-ph.SR` · arXiv:2612.50148v1 · relevance 0.08

- **In one sentence**: Previous studies show that the high photospheric free energy density (HED) region is closely related to solar flares and that HED parameter-based models perform well in flare prediction. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Previous studies show that the high photospheric free energy density (HED) region is closely related to solar flares and that HED parameter-based models perform well in flare prediction. However, HED parameters may not fully represent spatial structure within the region. To capture spatial features, we pioneer nonpotentiality-parameter (NP) maps for flare prediction. Using four data sets (HED parameters, NP maps, SHARP parameters, and SHARP magnetograms), we develop a parameter-based Transformer, an image-based MViT, and two multimodal fusion models for $\geq$M-class flare prediction within 24 hr, and then compare model performance across different data inputs. For the probability-weighted fusion model, we apply SHAP and Grad-CAM++ to explain its member models. The main results are as follows: (1) NP map-based models outperform SHARP magnetogram-based models. (2) Models using HED parameters and NP maps both outperform those using SHARP parameters and magnetograms. HED parameter-based and SHARP parameter-based models outperform corresponding image-based models. (3) Using HED parameters and NP maps, the probability-weighted fusion model achieves the highest performance, with TSS and BSS values of $0.774\pm0.056$ and $0.616\pm0.056$, respectively. (4) SHAP analysis shows that $E_{\mathrm{free}}$ has the greatest impact on Transformer predictions. (5) Grad-CAM++ values of four types of NP maps show moderate correlations with $E_{\mathrm{free}}$, and weak correlations with other HED parameters, indicating partial overlap in information represented by NP maps and HED parameters. Together with the improved performance of the fusion model, these results suggest that NP maps may provide spatial structural information not fully represented by HED parameters.

</details>

### [Doppler-induced photometric variability in unequal-mass binaries and Galactic centre objects as its limiting case](https://arxiv.org/abs/2612.50319)
*Jakub Vysko\v{c}il, Michal Zaja\v{c}ek, Petr Kurf\"urst* · `astro-ph.HE` · arXiv:2612.50319v1 · relevance 0.08

- **In one sentence**: Context. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Context. The radial motion of astrophysical sources modifies their observed spectral energy distributions through relativistic Doppler beaming, potentially producing measurable photometric variability. Aims. We investigate the wavelength dependence of Doppler-induced photometric variability in binaries and objects orbiting supermassive black holes, and explore its potential for identifying candidate dormant black-hole binaries. Methods. We apply relativistic transformations of spectral flux density to thermal emission models. For unresolved binaries, we combine the component fluxes and introduce a bolometrically defined characteristic temperature as an approximate guide to passband selection. We derive limiting orbital periods and velocities using the Roche-lobe constraint. Results. Representative main-sequence binaries exhibit peak-to-peak variations of several millimagnitudes, including approximately 0.003 mag for a K0V + M0V binary at 573--583 nm. Our illustrative thermal model of Cen X-3, which hosts an accreting neutron star, yields approximately 0.014 mag in the 5--30 keV band. For S2 in the Galactic centre, we obtain 0.024 mag in the $K$ band; dusty objects may exhibit larger fractional variations. The limiting orbital periods of detached black-hole binaries range from less than a day for compact main-sequence companions to several years for red supergiants. Conclusions. Precision multi-band photometry can complement spectroscopy and astrometry in characterising orbital motion and identifying candidate dormant black-hole binaries. Detectability depends on the component spectra, orbital configuration, passband, and competing variability.

</details>

## Chemical physics

### [Information and Sensitivity Bounds in Nanoscale Electron Transport](https://arxiv.org/abs/2612.49679)
*Makayla Dudley, Justin P. Bergfield* · `cond-mat.mes-hall` · arXiv:2612.49679v1 · relevance 0.09

- **In one sentence**: The energy distribution of electrons transmitted through a nanoscale conductor contains information about its electronic structure. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The energy distribution of electrons transmitted through a nanoscale conductor contains information about its electronic structure. We investigate how much of this information is accessible through measurements of the electrical and thermal transport coefficients. To this end, we introduce a normalized transport-energy distribution and establish general bounds on the sensitivities of its moments to variations in junction parameters in terms of the Fisher information of the distribution. Using a model of electron transport through molecular junctions derived from many-body theory, we find that the thermopower can remain nearly insensitive to electrode coupling even in the vicinity of a transmission node, where the Wiedemann-Franz law is substantially violated. The relative insensitivity of a transport coefficient to one junction parameter can, in turn, facilitate the determination of another. We exploit this property to establish a criterion for excluding microscopic models of quantum transport from measurements of conductance and thermopower without precise knowledge of the molecule-electrode coupling or an assumed distribution of junction configurations. As an application, we consider experimental measurements on monolayers of para- and meta-linked oligo(phenylene ethynylene).

</details>

### [Local-Environment Rouse Model for Copolymer Relaxation](https://arxiv.org/abs/2612.49584)
*Zhenghao Wu* · `cond-mat.soft` · arXiv:2612.49584v1 · relevance 0.07

- **In one sentence**: The Rouse model describes copolymers by giving each type of monomer its own friction. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The Rouse model describes copolymers by giving each type of monomer its own friction. We simulate bead-spring melts in which the sequence changes the dynamics but not the structure, and show by an exact relation that no choice of these frictions fits all sequences. Slow neighbors along the chain raise the friction of fast monomers severalfold. We develop a local-environment Rouse (LER) model in which segmental friction depends on the local molecular environment, not on monomer identity alone. Calibrated on four short chains, it predicts the relaxation times of new sequences and threefold longer chains with errors of 5--8\%.

</details>

## Materials science

### [Strong anharmonic effects of four-phonon scattering on thermal conductivity of 3R-MoS2](https://arxiv.org/abs/2612.49634)
*Guoxiang Deng, Guangzhao Qin, Han Xie* · `cond-mat.mes-hall` · arXiv:2612.49634v1 · relevance 0.12

- **In one sentence**: 3R-MoS2 has attracted considerable attention as a promising layered semiconductor for electronic and optoelectronic applications. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

3R-MoS2 has attracted considerable attention as a promising layered semiconductor for electronic and optoelectronic applications. However, the influence of four-phonon scattering on its thermal conductivity remains unclear. In this letter, we use first-principles calculations to investigate lattice thermal transport in bulk 3R-MoS2. With both three- and four-phonon scattering included, the in-plane and cross-plane thermal conductivities at 300 K are 52.18 and 1.79 W m-1 K-1, respectively. In the three-phonon calculation, phonons below about 2 THz account for 86.7% of the cross-plane thermal conductivity but only 37.5% of the in-plane thermal conductivity. Four-phonon scattering reduces their contribution by more than 95% in both directions. The ratio of in-plane to cross-plane thermal conductivity thus increases from 11.95 for three-phonon scattering alone to 29.21. Our work may help to elucidate the thermal transport mechanism in 3R-MoS2.

</details>

### [Language models infer atomic structures from multimodal characterization data](https://arxiv.org/abs/2612.49797)
*Charles Rhys Campbell, Akshaya Ajith, Anuj Waje et al.* · `cond-mat.mtrl-sci` · arXiv:2612.49797v1 · relevance 0.11

- **In one sentence**: Autonomous laboratories must determine the crystal structure of new materials from characterization data. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Autonomous laboratories must determine the crystal structure of new materials from characterization data. We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision-language models, from 270 million to 14 billion parameters, to generate complete structures. Across 528 fine-tuning runs, we establish that knowing the space group raises the fraction of correctly predicted structures by a median of 17 percentage points, more than five times the gain from any measurement, among which X-ray diffraction and electron microscopy help most. Larger models reconstruct structures more accurately, and measurements given as images or as text perform alike. These results identify which measurements most constrain structure generation and set baselines for autonomous structure determination.

</details>

## Soft matter and polymers

### [Equilibrium and Kinetics of DNA Origami Self-Association Measured by Gel Electrophoresis](https://arxiv.org/abs/2612.49384)
*Rupam Saha, Wei-Shao Wei, Hope Zhou et al.* · `cond-mat.soft` · arXiv:2612.49384v1 · relevance 0.16

- **In one sentence**: We investigate the equilibrium and kinetic parameters governing the self-association of DNA origami building blocks inside agarose gel using temperature-controlled, load-and-run electrophoresis. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We investigate the equilibrium and kinetic parameters governing the self-association of DNA origami building blocks inside agarose gel using temperature-controlled, load-and-run electrophoresis. By analyzing the time evolution of monomer and dimer band intensity profiles, we extract the binding free energy, forward, and reverse rate constants inside the gel using a reaction-diffusion-advection framework that incorporates reversible monomer-dimer interconversion, diffusion and electrophoretic migration. The parameters obtained from gel electrophoresis are directly compared with independent measurements taken in the same buffer, but outside the gel, using static light scattering over a temperature range of 26-32 degree C. We find that the binding free energy extracted from the gel closely agrees with solution-phase measurements, while both the association and dissociation rate constants are reduced by more than an order of magnitude in the gel. In both environments, the dissociation rate increases with temperature, whereas the association rate exhibits a comparatively weak temperature dependence. These results demonstrate that for the DNA origami system studied here, gel electrophoresis provides a quantitative and accessible platform for determining equilibrium thermodynamics in solution while simultaneously enabling the measurement of kinetic parameters in confined, porous environments.

</details>

### [Scale-to-scale alignment of vorticity and strain rate in turbulence of dilute polymer solutions at high Deborah number](https://arxiv.org/abs/2612.50081)
*Hayato Masuda, Yusuke Koide, Yutaro Motoori et al.* · `physics.flu-dyn` · arXiv:2612.50081v1 · relevance 0.15

- **In one sentence**: A widely accepted picture of the energy cascade in Newtonian turbulence involves vortices successively stretching smaller, next-generation vortices. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A widely accepted picture of the energy cascade in Newtonian turbulence involves vortices successively stretching smaller, next-generation vortices. To elucidate how a small amount of polymer modulates this process, we conduct direct numerical simulations of turbulence in polymer solutions with a relaxation time much longer than the largest-eddy turnover time. We visualize scale-decomposed vortices and examine the alignment between vorticity and strain rate across scales. Although the forcing-scale strain rate still stretches next-generation vortices, stretching between generations is significantly suppressed at smaller scales, where the flow becomes quasi-two-dimensional. This suggests that polymers modify the vortex-stretching picture of the energy cascade.

</details>

## AI for chemistry and materials

### [No Training Required: Multiple Time Stepping with Field-blind Universal MLIPs for ab initio Molecular Dynamics of Electrified Interfaces](https://arxiv.org/abs/2612.50715)
*Davide Tisi, Renata Sechi, Adem R. N. Aouichaoui et al.* · `cond-mat.mtrl-sci` · arXiv:2612.50715v1 · relevance 0.23

- **In one sentence**: Ab initio molecular dynamics (AIMD) simulations at constant electrode potential describe electrified solid-liquid interfaces from first principles; however, their computational demand limits trajectory lengths to tens of picoseconds. (first sentence of the abstract; AI summaries are off)
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

Ab initio molecular dynamics (AIMD) simulations at constant electrode potential describe electrified solid-liquid interfaces from first principles; however, their computational demand limits trajectory lengths to tens of picoseconds. In this work, we accelerate AIMD simulations of charged interfaces with reversible multiple time stepping. The electrode charge in the AIMD simulations fluctuates around an average value following the fluctuation-dissipation theorem (FDT), and it is screened by the solvated jellium (SJ) method (FDT-SJM). A universal machine-learned interatomic potential (PET-MAD), used without any fine-tuning and unaware of the electrode charge and potential, provides the fast force evaluation at a 0.5 fs inner step. The FDT-SJM first-principles calculation is performed only every outer step $\Delta$, it performs the slow force correction and the electrode potential, and the excess charge is propagated with the FDT equation. The Au(111)/water interface was studied at -0.84 and 0.76 V versus the standard hydrogen electrode (SHE) with AIMD; the MTS simulations with PET-MAD with the same setup, spacing the same range of potentials, with outer steps of 3 fs speed up the calculations up to 5x over AIMD. The PET-MAD mean charge and the water density, orientation and O--O pair correlation agree within the spread of independent runs, and the double-layer capacitance agrees with published AIMD literature for Au(111). We also derive an energy-balance diagnostic appropriate for constant-charge SJM forces with stochastic charge updates and use it, together with fixed-charge microcanonical tests, to define an acceptance criterion for $\Delta$.

</details>

### [Machine Learning for Materials Property Prediction: A Critical Survey](https://arxiv.org/abs/2612.50460)
*Jianjun Hu* · `cond-mat.mtrl-sci` · arXiv:2612.50460v1 · relevance 0.23

- **In one sentence**: Machine learning has become a cornerstone of inorganic materials property prediction, enabling high-throughput screening, generative design, and autonomous discovery. (first sentence of the abstract; AI summaries are off)
- Matched keywords: materials discovery

<details><summary>Original abstract</summary>

Machine learning has become a cornerstone of inorganic materials property prediction, enabling high-throughput screening, generative design, and autonomous discovery. This survey traces the evolution of the field from hand-crafted descriptors and classical machine learning to equivariant neural networks and universal foundation models. Building on nearly forty previous reviews, we provide a unified perspective on materials representations, learning paradigms, property-specific applications, small-data learning, out-of-distribution generalization, and benchmarking. By synthesizing evidence across diverse property domains, we identify several recurring patterns that have important implications for materials discovery. Random-split evaluations on redundant databases often overestimate predictive performance on unexplored materials, while benchmark design can substantially alter model rankings. For complex properties, learning physically meaningful intermediate quantities, such as spectral functions, migration barriers, and force constants, can improve generalization over direct property regression. We further highlight the importance of integrating physical knowledge, exploiting heterogeneous data, and quantifying uncertainty under distribution shift. We argue that advancing machine learning for materials discovery requires a broader focus on reliable extrapolation, uncertainty calibration, and experimental synthesizability. To facilitate future research, we release https://github.com/usccolumbia/awesome-materials-property-prediction, a curated collection of 600 verified resources accompanied by a comprehensive compilation of materials property datasets.

</details>

## Biochemistry

### [In silico investigation of CACNA1C missense variant effects on dihydropyridine binding in L-type CaV1.2 channels](https://www.biorxiv.org/content/10.64898/2026.12.29.777430v1)
*Siritanapivat, A.; Rouen, K. C.; Yarov-Yarovoy, V. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.29.777430 v1 · relevance 0.07

- **In one sentence**: Precision medicine aims to match each patient with a safe, effective therapy, yet experimentally characterizing how genetic variants alter drug response remains a major bottleneck. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Precision medicine aims to match each patient with a safe, effective therapy, yet experimentally characterizing how genetic variants alter drug response remains a major bottleneck. Here, we establish a computational structural biology workflow to evaluate how missense variants in CACNA1C, encoding the cardiac and vascular L-type calcium channel CaV1.2, modulate dihydropyridine (DHP) calcium channel blocker binding. We modeled wild-type (WT) CaV1.2, the benidipine-resistant control Q1060M, and three pathogenic channelopathy variants--G402S, E1135K (clinically E1115K), and I1186T (I1166T)--using AlphaFold2 with and without Amber relaxation, followed by pore profiling, benidipine docking, quadruplicate all-atom membrane molecular dynamics simulations, and MM-GBSA free-energy decomposition. While global channel folds remained conserved, local structural, dynamic, and energetic analyses uncovered distinct variant-specific mechanisms. The Q1060M mutant weakened benidipine docking, collapsed the curated polar hydrogen-bond triad (T1056/Q1060/S1132) in drug-bound MD simulations while retaining core hydrophobic anchoring, and destabilized effective MM-GBSA binding energy (+7.5 kcal/mol; non-significant). Conversely, the I1186T mutant exhibited an S6III {pi}-to- helical register shift, intracellular gate widening, and reproducible apo DIII-DIV fenestration expansion (up to about 7 [A]) across relaxation protocols that translated into significant V1053/F1129 holo hydrophobic loosening, loss of F1129/F1181 {pi}-stacking, and higher (non-significant) benidipine mobility. The E1135K mutant reorganized the native EEEE selectivity filter (forming an EEKE locus) via a cross-pore Lys1135-Glu363 contact while largely preserving DHP-pocket engagement, and the G402S mutant preserved DHP-pocket geometry and WT-like benidipine contacts. This structure-to-dynamics pipeline differentiates direct hydrogen-bond loss, S6-coupled binding pocket remodeling, selectivity-filter distortion, and distal gating perturbations, providing a scalable framework for pharmacogenomic stratification of CACNA1C variants.

</details>

### [Cryo-EM structures of spider and insect vitellogenins repurposed for green camouflage](https://www.biorxiv.org/content/10.64898/2026.12.23.776443v1)
*Egorkin, N. A.; Burtseva, A. D.; Latypova, A. A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.23.776443 v1 · relevance 0.06

- **In one sentence**: Vitellogenins are essential yet structurally underexplored yolk precursors with diverse functions, including a recently emerged link to green animal coloration. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Vitellogenins are essential yet structurally underexplored yolk precursors with diverse functions, including a recently emerged link to green animal coloration. Here, we isolated ~360 kilodalton pigmenting vitellogenins from two distantly related arthropods, the green spider Micrommata virescens and the Melanchra persicariae caterpillar, and determined their cryoelectron microscopy structures at 2.2 and 2.8 [A] resolution, respectively. Despite only 16% sequence identity, both are homodimeric, gauntlet-shaped lipo-glyco-metallo-proteins, structurally divergent from the recently reported vitellogenin-like ~80 kilodalton pigment of the bush-cricket Tettigonia cantans. All three proteins are dibilinoxanthinins simultaneously binding bilin and xanthophyll with the hallmark dichromophoric absorption sufficient for seamless foliage mimicry, however their chromophore-anchoring sites are entirely different. These findings indicate that vitellogenin scaffolds likely underwent independent repurposing in the evolution of green camouflage across diverse arthropods.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Learning Fixed Points of Cell-Fate Landscapes by Exact Modular Assembly](https://www.biorxiv.org/content/10.64898/2026.12.31.777695v1)
*Verma, S.; Gupta, P.; Wang, M. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.31.777695 v1 · relevance 0.14

- **In one sentence**: Stable fixed points of gene regulatory networks (GRNs) define cellular phenotypes, and unstable fixed points shape the transitions between them. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Stable fixed points of gene regulatory networks (GRNs) define cellular phenotypes, and unstable fixed points shape the transitions between them. Finding both is generally difficult since algebraic solvers scale exponentially and simulation methods reach only stable states. We show that under multiplicative Hill regulation, upstream feedback modules at steady state affect downstream modules by rescaling production rates only. This means fixed points and their stability compose deterministically across modules. Our method, CoFix, applies a graph neural network (GNN) and Newton refinement to each module. Trained only on modules of 2 to 8 genes, it recovers the exact fixed-point set in 88% of unseen 7- to 12-gene module pairs versus 75% for Newton's method from 64 random starts per module. In 4,000 randomly parameterized myeloid and colorectal models, our method recovers 50% and 60% of unstable fixed points versus 25% and 55% for random search. Random search recovers more of the stable states overall, so CoFix complements simpler methods rather than replacing them.

</details>

### [Learning conformation-sensitive MSA representations for protein ensemble prediction](https://www.biorxiv.org/content/10.64898/2026.12.24.776697v1)
*Zhang, J.; Xing, E.; Cheng, X.* · `biophysics` · bioRxiv doi:10.64898/2026.12.24.776697 v1 · relevance 0.12

- **In one sentence**: Protein structure predictors typically favor one or a few conformations, limiting their ability to capture functionally relevant alternative states. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Protein structure predictors typically favor one or a few conformations, limiting their ability to capture functionally relevant alternative states. Subsampling multiple sequence alignments (MSAs) can diversify AlphaFold2 predictions, but the number of possible subMSAs makes exhaustive evaluation infeasible. Here we introduce MSACLR, a contrastive learning framework that learns representations of MSA variation associated with protein conformational differences. MSACLR combines structure-aware pretraining on the AlphaFold Protein Structure Database with conformation-specific fine-tuning on subMSAs labelled by clusters of their AlphaFold-predicted structures. The learned embedding distinguishes subMSAs associated with distinct predicted conformations and guides MSA sampling. Across 29 proteins with experimentally resolved alternative conformations, MAP-Elites search guided by this embedding generated ensembles with broader structural coverage and higher structural quality scores than AF-Cluster, random MSA subsampling and BioEmu. These findings support using learned MSA representations to explore conformational space, although the physical populations and thermodynamic relevance of the predicted states remain unresolved.

</details>

## Neuroscience

### [Mapping the geometry of neuron function in primary visual cortex using computational barcodes](https://www.biorxiv.org/content/10.64898/2026.12.29.777369v1)
*Fernandez, I. S.; Antolik, J.; Butts, D. A.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.29.777369 v1 · relevance 0.09

- **In one sentence**: The visual system processes stimuli using large neural populations spread across many cortical areas, making it difficult to determine the role of any given neuron in such distributed computations. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The visual system processes stimuli using large neural populations spread across many cortical areas, making it difficult to determine the role of any given neuron in such distributed computations. Most descriptions of visual neuron function are based on the concept of feature detection, where a neuron's activity signals the presence of its preferred feature(s). We instead propose basing a description of neuron function directly on the visual computation that it performs, using computational barcoding. This approach leverages the success of large data-driven Deep Neural Networks (DNN) in predicting responses of large populations of neurons to arbitrary stimuli: thus, collectively capturing all their computations. The individual units within the DNN thus can be thought of as a nonlinear computational basis that spans all the computations of a given area, and a given neuron's barcode corresponds to its specific linear weights over this shared basis. Here, we first demonstrate and validate this approach against synthetic data from a simulated V1 spiking network model that provides fully observable ground truth. We find that, with an appropriate choice of metric, barcodes reveal the true functional geometry of the neural population, with the DNN architecture playing a substantial role in shaping this geometry. We then apply this approach on real V1 data, which reveals relationships between neurons relating to computational hierarchy. These results thus demonstrate a more robust, general means to characterize neural function and attach the anatomy and physiology of neurons in the visual cortex to their role in global visual function.

</details>

### [Ephaptic coupling can change neural gain in the visual cortex](https://www.biorxiv.org/content/10.64898/2026.12.27.776948v1)
*Pinotsis, D.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.27.776948 v1 · relevance 0.07

- **In one sentence**: Evidence from invasive and non-invasive brain stimulation studies suggests that electric fields can modulate neural activity and behavioral performance in cognitive tasks. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Evidence from invasive and non-invasive brain stimulation studies suggests that electric fields can modulate neural activity and behavioral performance in cognitive tasks. Weak electric fields have been found to influence brain dynamics like subthreshold oscillations and spike timing. tACS, TMS and similar techniques have been shown to improve sensory discrimination, alter perceptual outcomes and working memory function. The presence of external electric fields seems to help synchronisation and neural population entrainment. Here we ask whether endogenous electric fields might also affect neural gain and excitability. We analyzed LFP data from the monkey visual cortex during passive fixation on a grating stimulus with varying contrast. We constructed a model that jointly characterises the extracellular electric field in the vicinity of a cortical patch and the neural activity that gives rise to this field. We found some evidence that endogenous fields can change neural gain. We observed a monotonic increase in the coupling between neural activity and the extracellular electric field with increasing contrast. Furthermore, ephaptic coupling strength exhibited distinct relationships with neural gain, suggesting that field to neuron interactions may be linked to the regulation of neural responsiveness. These findings are consistent with a potential role for ephaptic coupling in sensory processing. Rather than merely reflecting nonspecific changes in neural excitability, endogenous electric fields may optimize neural gain to achieve homeostasis in accord with the cytoelectric coupling hypothesis.

</details>

## Genetics and genomics

### [Unifying Kinship and Population Differentiation through Genetic Distances](https://www.biorxiv.org/content/10.64898/2026.12.29.777443v1)
*Misawa, K.* · `genetics` · bioRxiv doi:10.64898/2026.12.29.777443 v1 · relevance 0.11

- **In one sentence**: Accurate inference of genetic relatedness is essential in genetic studies and clinical applications. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Accurate inference of genetic relatedness is essential in genetic studies and clinical applications. Although the KING kinship coefficient is widely used for relationship inference, its estimates can be negative for unrelated individuals from genetically differentiated populations. In this study, we investigated the relationship between KING kinship coefficients and population differentiation using a distance-based approach termed genetic geometry. We demonstrated that the KING kinship estimator can be expressed as {\hat{\phi }}_{ij}=1-\frac{b_{ij}}{w_{ij}}, where b_{ij} and w_{ij} represent the mean between-individual and within-individual genetic distances, respectively. This formulation provides a direct mathematical connection between genetic relatedness and population differentiation, allowing the mean KING kinship coefficient for unrelated individuals from different populations to be approximated by -F_{ST}/\left(1-F_{ST}\right), where F_{ST} is Hudson's fixation index. We evaluated this relationship using genome-wide genotype data from 2,583 individuals representing 26 populations in the 1000 Genomes Project. Across 325 population pairs, the predicted and observed mean KING kinship coefficients were strongly correlated (Pearson's r=0.975, P\lt {10}^{-200}). However, the regression slope was 1.76 rather than the theoretically expected value of 1, indicating a quantitative discrepancy between the approximation and empirical observations. These findings establish genetic geometry as a distance-based framework for understanding the relationship between genetic relatedness and population differentiation, while highlighting the need to account for differences between individual-level and population-level averages.

</details>

### [Systematic collateral repression challenges gene-level interpretation of CRISPRi screens](https://www.biorxiv.org/content/10.64898/2026.12.23.776411v1)
*Schoeber, M. A.; Villanueva, A.; Anagho-Mattanovich, M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.23.776411 v1 · relevance 0.07

- **In one sentence**: CRISPR interference (CRISPRi) is widely used to assign biological functions to individual genes. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

CRISPR interference (CRISPRi) is widely used to assign biological functions to individual genes. The reliability of such assignments depends on the transcriptional specificity of the perturbation. Across eight single-cell CRISPRi datasets from four publicly available studies, we show that dCas9-KRAB represses neighbours well beyond 1 kb. Collateral repression covaries with on-target knockdown. Across the eight datasets, mean neighbour repression relative to expression-matched distant genes ranged from 33% to 68% within 1 kb and from 6% to 12% at 10 to 20 kb. Repression remained detectable at 20 to 50 kb among protein-coding neighbours classified as independent in the pooled analysis of five cell lines. Nearly a quarter of library targets have another annotated gene within 1 kb of the guide, and such targets are called hits more often and yield more differentially expressed genes, overlapping those of the neighbour's own perturbation. We provide a framework that estimates collateral repression from distance and knockdown and flags the perturbations most exposed to it. Across 16 hit lists from eight datasets, a mean of 46.2% of entries per list met at least one criterion for potential confounding by a neighbouring gene, warranting closer scrutiny of gene-level attribution without establishing misattribution. Our findings reveal a systematic discrepancy between the precision of genomic targeting and the specificity of transcriptional repression, with implications for the design and interpretation of CRISPRi screens and the training of predictive models of cellular responses.

</details>

## Cell and molecular biology

### [Serotonergic Cells in Stem Cell-Derived Islets Are Transcriptionally Distinct from Intestinal Enterochromaffin Cells](https://www.biorxiv.org/content/10.64898/2026.12.21.775928v1)
*Bradley, K.; Ishahak, M.; Sanchez-Castro, E. E. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.21.775928 v1 · relevance 0.13

- **In one sentence**: Stem cell-derived islets (SC-islets) offer a promising source of insulin-producing {beta} cells for treating type 1 diabetes. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Stem cell-derived islets (SC-islets) offer a promising source of insulin-producing {beta} cells for treating type 1 diabetes. However, this in vitro differentiation also generates an unintended population of stem cell-derived serotonergic islet cells (SC-SICs). Although these cells share canonical markers with intestinal enterochromaffin (EC) cells, their transcriptional identity and relationship to intestinal EC cells remain unclear. Here, we integrated single-cell and single-nucleus sequencing data from 15 human studies to characterize the transcriptional identity of SC-SICs. Across six SC-islet studies, 68-98% of SC-SICs met an expression threshold based on four canonical EC cell markers (TPH1, SLC18A1, FEV, and LMX1A) and calibrated using primary intestinal enteroendocrine cells. Despite this similarity, relative to primary intestinal EC cells, SC-SICs exhibited reduced expression of a 28-gene intestinal EC cell-enriched program and increased expression of a distinct 84-gene program enriched for synaptic pathways. These transcriptional differences were conserved across multiple stem cell lines and differentiation protocols and extended to comparisons with EC cells derived from human pluripotent stem cells through intestinal organoid differentiation. These distinctions persisted following transplantation or extended culture, even as canonical EC cell marker expression declined in most comparisons. Regulatory network analysis identified 23 candidate transcription factors with shared regulatory features across SC-SICs and intestinal EC cells. Together, these findings establish SC-SICs as a reproducible serotonergic endocrine state transcriptionally distinct from intestinal EC cells and challenge the interpretation of serotonergic cell formation as evidence of intestinal differentiation. Our findings provide a molecular framework for distinguishing changes in cell composition from changes in transcriptional identity during SC-islet differentiation and manufacturing.

</details>

### [Excitable calcium-mechanical dynamics drive embryonic epithelial morphogenesis](https://www.biorxiv.org/content/10.64898/2026.12.23.773777v1)
*Mattolini, L.; Barrasa-Fano, J.; Verma, M. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.23.773777 v1 · relevance 0.12

- **In one sentence**: Embryonic tissues are sculpted by collective cell deformations yet how these deformations are initiated and coordinated remains poorly understood. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Embryonic tissues are sculpted by collective cell deformations yet how these deformations are initiated and coordinated remains poorly understood. Epithelia are generally considered non-excitable, and their shape changes are thought to unfold slowly and continuously rather than through fast, propagating signals. Here, we show that epithelial folding can instead be driven by excitable dynamics, in which spontaneous multicellular calcium waves trigger bursts of tissue deformation. We reveal using high-speed imaging of human neural tube organoids that calcium waves arise specifically during folding morphogenesis and precede midline-directed tissue displacements. We find that IPR-dependent calcium release and gap junction-mediated wave propagation trigger zones of actomyosin-driven deformation, while mechanosensitive channels tune wave frequency. Optochemical calcium release is sufficient to induce deformation in healthy organoids but fails in spina bifida patient-derived organoids. Analogous calcium waves precede local tissue movements in chick embryos. Excitable calcium-mechanical coupling thus emerges as an organizing principle of embryonic morphogenesis.

</details>

## Immunology and microbiology

### [Overlooked Phytobacter populations (Enterobacteriaceae)in hospital water systems constitute dynamic reservoirs of antibiotic and metal resistance plasmids](https://www.biorxiv.org/content/10.64898/2026.12.30.776127v1)
*Guerra-Pinto, N.; Cobo-Simon, M.; Lopez-Lopez, C. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.30.776127 v1 · relevance 0.10

- **In one sentence**: Hospital water systems are recognised reservoirs of opportunistic pathogens and antimicrobial resistance (AMR), yet the contribution of less-characterised Enterobacteriaceae remains poorly understood. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Hospital water systems are recognised reservoirs of opportunistic pathogens and antimicrobial resistance (AMR), yet the contribution of less-characterised Enterobacteriaceae remains poorly understood. We investigated Phytobacter population structure and plasmidome dynamics through five years of sampling (2019-2024) in a 14-room intensive care unit and additional sampling in emergency waiting rooms and the clinical microbiology laboratory, targeting sink surfaces, drains and P-traps. 687 Phytobacter isolates were recovered from 184 of 2,586 samples (7.1%). Diverse populations of P. diazotrophicus and P. ursingii coexisted and persisted despite changes in ward occupancy and clinical use. Three P. diazotrophicus pulsotypes persisted for 3-5 years across 3-7 sink systems, whereas P. ursingii showed greater temporal variation. Genomic characterisation of 66 representative isolates (33 with hybrid assemblies) revealed contrasting intralineage diversity and identified 132 plasmids, encompassing classical incompatibility groups, multireplicon configurations, and unclassified elements. Both species harboured extensive metal resistomes, including conserved copper-silver loci and diverse mercury and arsenic operons. Metal resistance modules were widespread in plasmids with and without antibiotic resistance genes. Plasmid-borne blaDHA-7 in P. diazotrophicus and blaVIM in P. ursingii occurred in platforms widely described in other Enterobacteriaceae. Longitudinal analysis revealed persistence of a multidrug- and metal-resistance plasmid scaffold within a dominant lineage despite variation in accessory regions, structurally diverse rep_2283-carrying plasmids across lineages and species, and heterogeneous plasmid repertoires among closely related isolates. These partially decoupled dynamics of bacterial lineages, plasmid platforms and accessory resistance modules highlight how overlooked Phytobacter populations may contribute to the long-term maintenance of AMR in hospital water systems.

</details>

### [Poor reproducibility of rodent gut microbiota response to dietary interventions across experiments in the same lab: a challenge for the field](https://www.biorxiv.org/content/10.64898/2026.12.23.776508v1)
*Shallangwa, S.; Walker, A. W.; Ross, A. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.23.776508 v1 · relevance 0.10

- **In one sentence**: Lack of reproducibility has often been identified as a major drawback in gut microbiome research, including in rodent models. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Lack of reproducibility has often been identified as a major drawback in gut microbiome research, including in rodent models. These inconsistencies can undermine confidence in the utility of these models in microbiome research. Therefore, a better understanding of the nature and causes of the variability in the gut microbiota across different rodent-based experiments is crucial to interpret results and mitigate inconsistencies. Here, we conducted a retrospective combinatorial analysis of nutritional interventions in Sprague-Dawley rats supplied by Charles River for four separate studies, which were designed to be as similar and comparable as possible, to determine similarities or differences in their gut microbiota composition. In these studies, rats were fed either 10% w/w pectin or control diets of cellulose (5% w/w or 10% w/w). Our studies revealed significant differences in the response of the gut microbiota of rats across the separate experiments, with some bacteria (e.g., Allobaculum fili, Bacteroides ovatus, Bacteroides caecimuris, and Bacteroides intestinalis) being abundant responders in some studies but undetected in others. The observed divergence in microbial responses highlights the need for caution when generalising findings from individual microbiome experiments. We also examine potentially confounding factors that can cause rodents to be inconsistent and potentially misleading models to study microbiome-based responses to diet and other challenges.

</details>

## Cancer biology

### [A branching-process analysis of cancer relapse risk across treatment schedules](https://www.biorxiv.org/content/10.64898/2026.12.30.777463v1)
*Peru, R. D.; Medagbe, J. F. P.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.30.777463 v1 · relevance 0.04

- **In one sentence**: Background: Cancer relapses from rare cells that resist drugs or evade immune recognition, yet treatment schedules are usually judged by tumour burden and are rarely compared at equal drug exposure. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background: Cancer relapses from rare cells that resist drugs or evade immune recognition, yet treatment schedules are usually judged by tumour burden and are rarely compared at equal drug exposure. Methods: We built a stochastic branching-process model with eight cancer-cell genotypes defined by resistance to a cytotoxic drug, compensation of the growth cost of resistance and immune evasion, under cytotoxic, cytostatic and immune pressures. We compared constant, split, front-loaded and pulsed schedules on four objectives: escape of lineages arising during treatment, survival of cells present at the start, expected tumour burden at the end of treatment, and escape under a bone-marrow toxicity limit. We also extended the model to make predictions given a dynamic immune compartment and limited drug penetration in a large tumour. Mathematical Results. Cancer relapse risk, measured in our model as the escape risk, is exactly additive across genotypes. We show that it is the sum of the number of cells of each genotype multiplied by the genotype weight. Tumours of equal burden but different clonal composition can therefore rank treatment schedules. For resistant lineages arising during treatment, constant drug administration is optimal at the equal drug exposure when the kill curve is concave. We proved this prediction for a single genotype and confirmed it in all simulations. For a single genotype already present at the start of treatment, front-loading is optimal when constraints depend only on total amounts. When multiple therapeutic agents share drug-free intervals rather than being alternated, the escape risk is higher at the same average killing pressure. If intermediate genotypes die out rather than expand, the expected number of newly established resistant lineages scales as N{nu}k, where N is the cancer cell number, {nu} is the mutation probability per division and k is the number of mutations needed. A poorly perfused region of a tumour wider than ({pi}/2) D/{gamma}, where D is cell diffusivity and {gamma} the local net growth rate, is guaranteed to sustain a resistant population regardless of the treatment schedule. Drug penetration can therefore override the scheduling rules. Whether pulsed dosing is better under a bone-marrow toxicity limit depends on the relationship between the dosing period and the host recovery rate. Biological Implications: Two tumours with the same burden can have different relapse risks and the risk varies with clonal composition. Splitting a fixed dose into smaller more frequent doses reduces the escape risk when the kill curve is concave. When pre-existing resistant cells are suspected, front-loading the drug concentration lowers the escape risk. An alternating schedule ensures that one drug is active while the other is paused and thus prevents escape in multiple therapies, especially when both drug concentration are low. A clinical trial that matches total drug exposure between schedules and estimates clonal composition can validate these predictions.

</details>

### [Single-Cell Functional Precision Profiling Identifies Small Molecule SYK Inhibitors as Dual Modulators of Leukemic and Immune Responses in Acute Myeloid Leukemia](https://www.biorxiv.org/content/10.64898/2026.12.30.777380v1)
*Robinson, B. A.; Tognon, C. E.; Sergeev, P. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.30.777380 v1 · relevance 0.03

- **In one sentence**: Immunotherapy has transformed cancer care, yet durable responses remain limited by tumor-intrinsic resistance and immunosuppressive microenvironments. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Immunotherapy has transformed cancer care, yet durable responses remain limited by tumor-intrinsic resistance and immunosuppressive microenvironments. This challenge is particularly pronounced in acute myeloid leukemia (AML), where relapse is common and strategies to enhance T-cell-mediated antileukemic activity remain limited. Small-molecule inhibitors (SMIs) offer an underexplored opportunity to modulate intracellular signaling pathways that regulate both leukemic cell survival and immune function, but their effects across tumor and immune compartments remain poorly understood. Here, we applied an integrated single-cell functional precision medicine framework to characterize responses to SMIs in primary AML blood and bone marrow samples. Using complementary flow cytometry and imaging-based assays, we simultaneously quantified signaling activity, leukemic cell death, and T-cell proliferation in distinct cellular compartments following drug perturbation. Functional profiling identified spleen tyrosine kinase (SYK) inhibition as a dual-function modulator that suppressed SYK phosphorylation, induced leukemic cell death, and enhanced T-cell proliferation, particularly in samples with low baseline proliferative capacity. The SYK inhibitors entospletinib and lanraplenib elicited immunomodulatory effects comparable to those of PD-1 blockade, but in partially distinct patient subsets. Integration with genomic profiling further revealed greater sensitivity to SYK inhibition in NPM1-mutant AML. These findings demonstrate the utility of single-cell functional profiling for resolving coordinated tumor-immune cell-specific responses that may be obscured by conventional bulk drug-screening approaches. They identify SYK inhibition as a candidate strategy to combine antileukemic and immunomodulatory effects and support the use of functional and molecular biomarkers to guide therapeutic selection for AML patients.

</details>

## Ecology and evolution

### [Reduced gene repertoire in the mitochondrial genome of the CRuMs member Glissandra sp. TS056](https://www.biorxiv.org/content/10.64898/2026.12.23.776522v1)
*Isogai, R.; Shiratori, T.; Nakayama, T. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.23.776522 v1 · relevance 0.09

- **In one sentence**: Comparative studies of mitochondrial (mt) genomes are valuable for reconstructing the repertoire of proteins encoded in the ancestral mt genome and, thus, for understanding early eukaryotic evolution. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Comparative studies of mitochondrial (mt) genomes are valuable for reconstructing the repertoire of proteins encoded in the ancestral mt genome and, thus, for understanding early eukaryotic evolution. Among all mt genomes studied so far, that of Mantamonas sphyraenae, a member of the CRuMs clade, is unique in retaining genes encoding all four subunits of the Sec translocon. This unique trait in the M. sphyraenae mt genome is significant for inferring the early evolution of mt genomes and eukaryotes. However, besides M. sphyraenae, a single mt genome of Diphylleia rotans has been reported for CRuMs members, leaving the overall evolution of gene repertoire in CRuMs mt genomes unclear. In this study, we sequenced the mt genome of a novel Glissandra strain belonging to CRuMs. The newly sequenced mt genome has a gene repertoire similar to but smaller than that of D. rotans and bears unique structural features, including inverted repeats not found in the two CRuMs mt genomes reported prior to this study. This study provides new insights into mt genome diversity within the CRuMs clade.

</details>

### [CATNIP: Scalable and Accurate Phylogenetic Network Estimation using a Neural Network and Iteration](https://www.biorxiv.org/content/10.64898/2026.12.28.777124v1)
*Vu-Le, T.-A.; Singh, R.; Warnow, T. J.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.28.777124 v1 · relevance 0.08

- **In one sentence**: Motivation: Many methods have been developed for estimating level-1 phylogenetic networks from phylogenomic data under the Network Multi-Species Coalescent model. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Motivation: Many methods have been developed for estimating level-1 phylogenetic networks from phylogenomic data under the Network Multi-Species Coalescent model. Of these, CAMUS (Willson and Warnow, ISMB 2026) and BROOQS (Aresti and Mirarab, bioRxiv 2026) are two of the few that can run on large datasets with hundreds of species and thousands of genes. CAMUS first estimates a rooted species tree T from the input gene trees and then uses quartet trees extracted (and then filtered) from the gene trees to determine how to add reticulate edges to T to improve its fit to the gene trees. Yet its design had major aspects that reduce its accuracy: (1) being restricted to producing networks that display the starting tree, (2) the use of an ad hoc technique for filtering quartet trees, and (3) the optimization problem it solves, which leads to overestimating the number of reticulations. Results: Here, we present CATNIP, a new method for phylogenetic network estimation. CATNIP is inspired by CAMUS but changes the design significantly, using both a neural network and iteration, in order to improve the accuracy and overcome the limitations of CAMUS design. Our simulation study shows that CATNIP is more accurate than CAMUS and BROOQS, and more accurate and more scalable than SNAQ and PhyloNet-MPL.

</details>

## Plant biology

### [Molecular farming of bioactive lactoferrin in soybean seeds.](https://www.biorxiv.org/content/10.64898/2026.12.22.774673v1)
*Lanquar, V.; Izumi-Willcoxon, M.; Gruver, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.22.774673 v1 · relevance 0.04

- **In one sentence**: Lactoferrin is an iron-binding protein with multiple functions, including roles in immune response and antioxidant activity. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Lactoferrin is an iron-binding protein with multiple functions, including roles in immune response and antioxidant activity. It has attracted growing interest because of its benefits for human health. Here we report the expression and characterization of bovine lactoferrin in soybean seeds. In-depth analysis of the transgenic plants and the purified protein demonstrates that soybean is an attractive platform for producing bioactive bovine lactoferrin, either as a purified ingredient or within a finished food product. These results support plant molecular farming as a scalable and potentially more sustainable alternative to conventional lactoferrin production.

</details>

### [Subspecies structure guides genomic prediction and cross choice in an African groundnut breeding collection](https://www.biorxiv.org/content/10.64898/2026.12.21.775841v1)
*Danso, B. A.; Narh-Madey, B.; Abu, P. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.21.775841 v1 · relevance 0.04

- **In one sentence**: The Groundnut Improvement Network for Africa (GINA) pools germplasm across two subspecies of Arachis hypogaea. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The Groundnut Improvement Network for Africa (GINA) pools germplasm across two subspecies of Arachis hypogaea. We asked how much accuracy genomic prediction loses between subspecies, whether it is stable between seasons, and what the difference means for cross choice. We genotyped 1,049 accessions at 8,429 markers and phenotyped 284 core lines over two Ghanaian seasons. Within a subspecies, predictive ability spanned 0.12 to 0.49 across 13 traits and 0.320.45 for seed and pod weight. Between subspecies, 42% predictive ability was retained against 6971% under identical effects. Subspecies and trial were confounded, leaving part of that loss to trial interaction. Pod length, pod width and seed length maintained their ranking between seasons (genetic correlation 0.620.83) while plant height did not (0.000.05). Modelling genotype by season interaction changed predictive ability by at most 0.011, while a line's earlier record raised it to 0.43 from 0.30. Seed weight was highly heritable within a trial (broad-sense heritability 0.98). Multi-locus scans identified 23 significant markers among which the most significant was AX-176812054 on chromosome A04 for rust (p = 1.2 10??). For equal seed-weight gain per year, one field cycle must span 2.73.1 genomic cycles. Between-cluster crosses have 2.52.7 times the progeny variance of within-cluster crosses. Overall, genomic prediction supports selection on pod and seed traits within a subspecies and between seasons.

</details>

## Bioengineering and synthetic biology

### [Engineering a self-regulating butyrate-producing consortium for diagnostics and therapy](https://www.biorxiv.org/content/10.64898/2026.12.23.776386v1)
*Kravchik, V.; Sarvin, N.; Habib, M. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.23.776386 v1 · relevance 0.07

- **In one sentence**: Synthetic biology can distribute sensing, computation, and actuation across microbial consortia, reducing the metabolic burden imposed on single-cell living therapeutics. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Synthetic biology can distribute sensing, computation, and actuation across microbial consortia, reducing the metabolic burden imposed on single-cell living therapeutics. In open-loop consortia, however, therapeutic output remains strongly coupled to community dynamics: the delivered dose depends on strain abundance, declines when burdened producer cells are outcompeted, and may accumulate through basal expression even without induction. Here, we present a self-regulating, two-strain Escherichia coli consortium that closes a cross-strain negative-feedback loop around the secreted therapeutic, enabling the delivered molecule to regulate its own synthesis. A controller strain detects heme, an indicator of intestinal bleeding, and releases a quorum-sensing signal that activates production of butyrate, an anti-inflammatory metabolite depleted in inflammatory bowel disease, in a receiver strain. Engineering the receiver in probiotic E. coli Nissle 1917 required placing a seven-gene butyrate-biosynthesis pathway, supported by four genomic metabolic knockouts, under a single quorum-sensing promoter library and balancing the expression of individual enzymes to optimize production. Guided by kinetic modeling and validated in vitro by LC-MS against an open-loop control, the closed-loop consortium demonstrated three key advantages. First, at matched consortium compositions, it maintained uninduced butyrate concentrations at or below the 0.25 mM limit of quantification, compared with 1.1-2.5 mM leakage from the open-loop system. Second, whereas open-loop butyrate titers declined by up to 80% after 48 h, the closed-loop consortium remained functional for at least 72 h. Third, feedback drove earlier saturation and constrained induced production, reducing butyrate output by 6.3-7.3-fold at 48 h while maintaining the ON/OFF ratio, thereby limiting overproduction without sacrificing inducibility. These findings establish distributed negative feedback as a generalizable design principle for the autonomous regulation of diffusible outputs in biomedical and biotechnological microbial systems.

</details>

### [Cell-free production and purification of eukaryotic proteins using Xenopus egg extracts](https://www.biorxiv.org/content/10.64898/2026.12.28.777056v1)
*Pei, X.; Jin, L.; Liu, M. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.28.777056 v1 · relevance 0.06

- **In one sentence**: Cell-free protein production offers rapid access to purified recombinant proteins for understanding eukaryotic biology. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Cell-free protein production offers rapid access to purified recombinant proteins for understanding eukaryotic biology. However, each cell-free platform works well for a limited range of protein targets. Developing complementary platforms can therefore expand the range of protein products available for diverse applications. Xenopus egg extracts are essentially undiluted cytoplasm from frog eggs and have been used primarily to reconstitute cellular processes such as mitosis. Egg extracts support protein biogenesis, a less widely appreciated capacity that had yet to be harnessed for preparative protein production. Here, we repurpose egg extracts for preparative-scale protein production, developing a workflow that yields purified recombinant proteins from DNA templates in five days. In small droplet reactions, egg extracts produced more green fluorescent protein than the tested commercial wheat germ and rabbit reticulocyte systems. Running a large number of small-droplet reactions in parallel increased the total protein output to preparative scale. Representative proteins obtained through this workflow showed motility or localization consistent with their known biological roles. This workflow makes Xenopus egg extracts a practical source of preparative quantities of purified recombinant eukaryotic proteins.

</details>

## Mathematical biology (arXiv)

### [Transposons-endowed chromosome-naive initiation networks delineate transcriptomic identity signatures of development, aging, and aging-associated disorders across 21 human brain regions](https://arxiv.org/abs/2612.50318)
*Gennadi Glinsky* · `q-bio.BM` · arXiv:2612.50318v1 · relevance 0.10

- **In one sentence**: Gene expression markers of adult brain regions were examined for region to region identity among 1122 HAP constituents. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Gene expression markers of adult brain regions were examined for region to region identity among 1122 HAP constituents. During the human embryo developmental sequence from 1 cell embryo through multilineage-marker-expressing cells, embryonic stem cells and neural stem cells, 72%, 90% and 95% of HAP constituents, respectively, were retained in the next embryonic development state. Transcriptomic identity profiles of hNSC and hESC shared 99% of HAP constituents. In an atlas of hNSC non-coding regulatory elements linked to down-stream target-genes, 85.2% expressed HAP constituents were identified, compared with 58.1% linked genes overall. Cerebral cortex-expressed HAP constituents showed high identity overlaps with individual six cortical lobes (95% identity in the cortex-referenced comparison), while overall identity patterns appear arranged in descending neuroanatomy-aligned order toward the caudal brain regions. Telencephalic nuclei occupied intermediate positions in this alignment with claustrum aligned more closely to cortical regions. These observations revealed a structured continuous anterior-posterior neuroaxis of HAP constituents molecular identity consisting of 2 brain hubs (cortical and brainstem) linked via the bridge of telencephalic nuclei. Cortical and claustral HAP constituents manifest age-stratified pattern of down-regulated gene signatures with the peak identity at ages 60-69 years. Gene expression signatures defined by experimental LTR.HERV perturbations recapitulate expression downregulation during the aging of human brain and blood vessels, reaching 55% resemblance in the oldest age groups. These findings identify regional alteration patterns of PPI networks, constituents of which were implicated in a multitude of aging-associated human diseases. A combination of candidate therapeutic modalities is nominated for human health span extension interventions.

</details>

### [Complexity and Stability of a Bump Function Based Temperature dependent Plankton system](https://arxiv.org/abs/2612.50478)
*Dheeraj Kumar, Poulomi Basak, Abhishek Kumawat et al.* · `q-bio.PE` · arXiv:2612.50478v1 · relevance 0.04

- **In one sentence**: Phytoplankton and zooplankton are essential to marine ecosystems, regulating primary productivity and carbon cycling. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Phytoplankton and zooplankton are essential to marine ecosystems, regulating primary productivity and carbon cycling. Climate-driven temperature changes affect their growth, mortality, and interactions, highlighting the need for temperature-dependent mathematical models to understand plankton dynamics and ecosystem sustainability. In this study, we developed a three-compartment model coupling surface water temperature with phytoplankton and zooplankton populations. The model incorporates a smooth bump function for phytoplankton growth, an exponential function for temperature-induced zooplankton mortality, and a biological carbon pump cooling feedback linking plankton abundance to surface temperature. Mathematical analysis addresses positivity, boundedness, and permanence of solutions, along with the existence and stability of feasible equilibria. The system exhibits Hopf bifurcation with respect to the zooplankton ingestion half-saturation constant and transcritical bifurcation with respect to zooplankton assimilation efficiency. Numerical simulations illustrate temperature-dependent variations in phytoplankton growth and zooplankton mortality. Time series and phase portraits show that higher half-saturation constants induce stable coexistence. Two-parameter bifurcation diagrams reveal that strong grazing, anthropogenic warming, and higher thermal sensitivity of zooplankton mortality destabilize coexistence, whereas enhanced biothermal cooling promotes stability. Furthermore, thermal thresholds for the coexistence equilibrium and fold bifurcation conditions are investigated, offering insights into potential hysteresis under climate change. Overall, this study highlights the role of reciprocal thermal-plankton interactions in ecosystem stability, resilience, and regime shifts under global warming.

</details>

## Epidemiology

Nothing notable this time.

## Infectious diseases

### [Evaluation of the performance of multiplex lateral flow assays in ambulatory patients presenting with acute respiratory symptoms in Hong Kong](https://www.medrxiv.org/content/10.64898/2026.12.30.26371748v1)
*Murphy, C.; Mak, L.; Cheng, S. M. S. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.30.26371748 v1 · relevance 0.05

- **In one sentence**: Background: Multiplex lateral flow tests (LFTs) that simultaneously detect influenza A/B, SARS-CoV-2 and respiratory syncytial virus (RSV) are widely available, including over the counter. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background: Multiplex lateral flow tests (LFTs) that simultaneously detect influenza A/B, SARS-CoV-2 and respiratory syncytial virus (RSV) are widely available, including over the counter. Independent evaluations of their diagnostic performance in real-world outpatient settings remain limited. Methods: Between January 2024 and October 2026, 5,942 outpatients aged >=6 months presenting with febrile acute respiratory illness were enrolled at a private clinic in Hong Kong. Participants were tested with one or more commercially available multiplex LFTs (Indicaid, Reagen, Alltest or Goldsite) performed by research staff, followed by RT-PCR. Sensitivity and specificity were calculated overall and stratified by cycle-threshold (Ct) value and prior home self-testing. Positive and negative predictive values were estimated across a range of prevalence levels. Results: Of 5,287 participants who received at least one LFT, influenza A, influenza B and SARS-CoV-2 were detected by RT-PCR in 22.9%, 7.5% and 9.4% of participants, respectively. Sensitivity for influenza A was highest with Indicaid (89.5%, 95% CI 87.3-91.4%) and lower with Alltest (76.9%), Goldsite (84.4%) and Reagen (73.3%). Sensitivity for SARS-CoV-2 was comparable between Indicaid (88.4%) and Alltest (88.5%). Specificity exceeded 98% for most virus-assay combinations. Sensitivity declined markedly at higher Ct values. After weighting for the sampling design, the estimated prevalence of RSV was 4.3%, at which the positive predictive value of the Indicaid assay was 26.7%. Conclusions: Diagnostic performance of multiplex LFTs varied by brand and target pathogen and was strongly dependent on viral load. Negative results should be interpreted with caution and confirmed by RT-PCR when clinically indicated.

</details>

## Public and global health

### [Risks and mitigation strategies in Ethiopia's community-based health insurance program: A national mixed methods assessment](https://www.medrxiv.org/content/10.64898/2026.12.29.26371696v1)
*Worku, T.; Andualem, Y.; Wendimtekahu, A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.29.26371696 v1 · relevance 0.06

- **In one sentence**: Objectives: Community-based health insurance (CBHI) is central to Ethiopia's universal health coverage strategy for, yet no national assessment of risks to its sustainability exists. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Objectives: Community-based health insurance (CBHI) is central to Ethiopia's universal health coverage strategy for, yet no national assessment of risks to its sustainability exists. This study identified the strategic, financial, operational, and purchasing-related risks facing Ethiopia's CBHI program and assessed their likelihood, impact, and mitigation priority. Methods: A national cross-sectional mixed-methods study was conducted between October and December 2024 across 10 regions and one city administration. Woreda-level CBHI schemes and paired health facilities were sampled, stratified by region, alongside key informant interviews and focus group discussions with members and non-members. Quantitative data were scored using a 5 by 5 likelihood-impact risk matrix; qualitative data were analyzed thematically. Results: No scheme was rated overall low risk. About 42% of schemes had extreme strategic risk, reflecting the absence of standardized legally grounded risk-management frameworks. Financial risk was most acute: collection efficiency averaged 77% (48% in Somali region), about half of districts had high or extreme risk, and fragmented woreda-level pooling left over one-fifth of districts vulnerable to insolvency despite an aggregate surplus. Operational risk stemmed from understaffing, limited specialization, high turnover, and manual data systems. Conclusion: Strengthening CBHI program in Ethiopia requires institutionalizing legally grounded risk management and audit frameworks, investing in workforce capacity and interoperable digital systems, and reforming provider payment, with priority given to structurally disadvantaged regions. These coordinated programs are essential for CBHI to serve as a durable pathway to universal health coverage in Ethiopia.

</details>

### [Cost-Utility and Budget Impact of Kidney Replacement Therapies for End-Stage Kidney Disease in Nigeria: An analysis from the perspective of the National Health Insurance Authority](https://www.medrxiv.org/content/10.64898/2026.12.30.26369925v1)
*Ardo, B. U.; Nyokabi, P.; Yusuf, A. H. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.30.26369925 v1 · relevance 0.06

- **In one sentence**: Background: Chronic kidney disease affects 20 - 30 million Nigerians, with end-stage kidney disease (ESKD) leading to >80 - 90% mortality when untreated. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background: Chronic kidney disease affects 20 - 30 million Nigerians, with end-stage kidney disease (ESKD) leading to >80 - 90% mortality when untreated. Kidney replacement therapy (KRT) access remains severely limited, dominated by haemodialysis (HD) in urban centres, while peritoneal dialysis (PD) and kidney transplantation (KT) are marginal. The National Health Insurance Authority (NHIA) reimburses only limited HD sessions, resulting in high treatment abandonment and catastrophic expenditure. Objectives: This study evaluates the cost-utility and 5-year budget impact of HD, PD, and KT expansions to inform sustainable NHIA reimbursement policies in Nigeria. Methods: A Markov state-transition model (5 states: untreated ESKD, HD, PD, KT, death; 10-year horizon; 6-month cycles; 3% discounting; NHIA payer perspective) compared five scenarios: status quo and annual 2% coverage increases in HD, PD, KT, or all modalities combined. Outcomes included costs (2024 USD), quality-adjusted life years (QALYs), incremental cost-effectiveness ratios (ICERs; threshold $4,140/QALY), and probabilistic/budget impact analyses (2026-2030; 8% base ESKD growth). Results: All expansions improved QALYs versus status quo (2.34 QALYs). KT-focused expansion yielded 3.98 QALYs (ICER $13,274/QALY) and mixed expansion 4.69 QALYs (ICER $33,710/QALY from KT). HD- and PD-only strategies were extendedly dominated. None met the conservative WHO threshold, but KT showed highest cost-effectiveness probability at intermediate willingness-to-pay levels. Five-year NHIA budget impact: status quo $46.5 million; KT +$19.5 million; mixed +$34.7 million. KT remained most fiscally resilient across growth sensitivities. Conclusions: KT prioritisation offers the best value-for-money and fiscal stability for NHIA reimbursement, with complementary PD for rural access. Phased implementation, procurement reforms, deceased donation legislation, and monitoring are essential to reduce ESKD mortality, promote equity, and advance universal health coverage in Nigeria.

</details>

## Psychiatry and neurology

### [Mapping Local Field Potentials of Bipolar Subthalamic Recordings](https://www.medrxiv.org/content/10.64898/2026.12.29.26371682v1)
*Butenko, K.; Behnke, J. K.; Roediger, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.29.26371682 v1 · relevance 0.08

- **In one sentence**: Bipolar recordings of subcortical local field potentials (LFP) provide a unique spatial insight into electrophysiological states of deep brain nuclei. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Bipolar recordings of subcortical local field potentials (LFP) provide a unique spatial insight into electrophysiological states of deep brain nuclei. We developed a spatial mapping approach that explicitly accounts for the bipolar configuration of recordings and validated it using synthetic data. Next, we applied it to LFP recordings conducted in 57 Parkinson's disease patients treated with deep brain stimulation of the subthalamic nucleus (STN). Specifically, chronic state power was acquired in theta, alpha, beta and high-gamma frequency bands and spatially mapped, with the accuracy evaluated at both group and lead levels. The bipolar mapping approach outperformed the monopolar approximation across the frequency bands. Beta power localized to the dorsolateral STN, while other bands peaked elsewhere. Spatial correlation profiles across leads also enabled detection of virtual misplacements. The presented approach allows a clear spatial interpretation of bipolar LFPs, with potential applications in lead localization, adaptive programming and subcortical surgical targeting.

</details>

### [Premorbid Verbal Ability and Test Composition Influence Cognitive Impairment Classification and Prognosis: ADNI and NACC](https://www.medrxiv.org/content/10.64898/2026.12.26.26371522v1)
*Woods, D. L.; Blank, M.* · `neurology` · medRxiv doi:10.64898/2026.12.26.26371522 v1 · relevance 0.08

- **In one sentence**: Background. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background. Classification of cognitive impairment and prediction of decline depend on how test scores are normed, which tests are combined, and how impairment is defined. We examined these factors in the Alzheimer's Disease Neuroimaging Initiative (ADNI) and National Alzheimer's Coordinating Center (NACC) cohorts, emphasizing the Montreal Cognitive Assessment (MoCA) and premorbid verbal ability estimated with the American National Adult Reading Test (ANART). Methods. In 1,970 ADNI participants who were cognitively normal (CN) or had mild cognitive impairment (MCI) or dementia, we fit MoCA norms using age, education, and gender (AEG), then added race/ethnicity and ANART (C-norms); impairment was defined as a z-score below -1.5. We compared the MoCA with neuropsychological composites as predictors of progression from MCI to dementia and conversion from CN in ADNI and NACC (4,542 MCI and 9,046 CN participants), compared clinical diagnoses with actuarial neuropsychological classification (based on multiple low test scores), and tested how well the MoCA and Mini-Mental State Examination (MMSE) detected low composite performance among CN participants. Results. A MoCA score below 26 classified 39.5% of CN ADNI participants as impaired. AEG norms reduced this to 8.3% but flagged the lowest ANART quartile 9.2 times as often as the highest and Black participants 3.7 times as often as White participants. C-norms reduced these ratios to 1.5 and 1.2 with similar CN-MCI discrimination (area under the curve [AUC] 0.74 vs. 0.75). At a matched 7% CN flag rate, C-norms raised detection of MCI in the highest ANART quartile from 15% to 26% for the MoCA. At a given MoCA or composite score, higher ANART scores predicted faster progression from MCI to dementia (hazard ratio [HR] = 1.30 and 1.38 per SD). Composites predicted progression from MCI to dementia better than the MoCA in ADNI (Harrell's C = 0.78 vs. 0.72) and NACC (C = 0.69 vs. 0.66), and conversion from CN better in NACC (C = 0.71 vs. 0.67). Among CN participants, unadjusted MoCA scores predicted conversion better than AEG-corrected scores (difference in C 0.025 in NACC and 0.036 in ADNI). Including age as a separate predictor largely removed the difference (0.004 and 0.012). Among CN participants in NACC, the MoCA detected the lowest 7% of composite performance (AEG-corrected AUC 0.84) better than low memory performance (0.76). In ADNI, the MoCA detected low composite performance less accurately (0.74), and the MMSE less accurately still (0.60). Among participants with clinical MCI, 48% in ADNI and 37% in NACC performed normally on actuarial criteria; they progressed less often and reverted to CN more often. In NACC, actuarial criteria classified 14% to 26% of robust controls as impaired, depending on the number and redundancy of component measures. Conclusions. Adding premorbid verbal ability and race/ethnicity to normative models substantially reduced classification disparities while preserving most diagnostic and prognostic discrimination. The prognostic advantage of neuropsychological assessment depended on the selection and weighting of measures, and the stringency and prognostic value of actuarial criteria depended on the number and statistical dependence of their components.

</details>

## Oncology

### [Prognostic validation of the AI-based Stratipath Breast medical device in a North American case series](https://www.medrxiv.org/content/10.64898/2026.12.27.26371343v1)
*Ledesma Eriksson, K.; Robertson, S.; Wang, Y. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.27.26371343 v1 · relevance 0.03

- **In one sentence**: Gene expression assays guide adjuvant chemotherapy decisions in oestrogen receptor positive HER2-negative (ER+/HER2-) early breast cancer but are costly and not available to all eligible patients. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Gene expression assays guide adjuvant chemotherapy decisions in oestrogen receptor positive HER2-negative (ER+/HER2-) early breast cancer but are costly and not available to all eligible patients. Stratipath Breast (Stratipath AB, Stockholm, Sweden) is a CE-IVDR marked medical device for AI-based risk stratification from routine hematoxylin and eosin (H&E)-stained histopathology whole slide images (WSIs). In this retrospective study we evaluate the prognostic performance of Stratipath Breast in a US-based breast cancer case series. This retrospective study included 362 patients with ER+/HER2- breast cancer diagnosed at Ohio State University Wexner Medical Center, all tested with Oncotype DX. One H&E whole slide image (WSI) per patient was analysed with Stratipath Breast. The primary endpoint was breast cancer recurrence-free interval (BCRFI): time from diagnosis to locoregional invasive recurrence or distant recurrence. Stratipath Breast risk category (high vs low) and Oncotype DX (RS >25 vs 0-25) were evaluated with the Kaplan Meier estimator and Cox proportional hazards regression adjusted for age, tumour size, lymph node status and histological grade. During a median follow-up of 8.4 years, 58 patients had a recurrence. 154 patients (43%) were classified as Stratipath Breast high risk. BCRFI differed between the risk categories (log-rank p=0.0080). The recurrence free probability at 10 years was 68.7% (95% CI 57.4-77.6) for patients classified as Stratipath Breast high risk and 85.3% (95% CI 77.8-90.4) in the low risk category. The adjusted hazard ratio for Stratipath Breast high risk was 2.25 (95% CI 1.20-4.23, p=0.011) compared to the low risk category. For Oncotype DX it was 1.54 (95% CI 0.78-3.05, p=0.213). In this US case series of ER+/HER2- early breast cancer, Stratipath Breast risk category was associated with recurrence independently of routine clinicopathological factors.

</details>

## Health informatics and medical AI

### [Using Model Disagreement to Guide Adaptive Verification and Uncertainty-Aware Melanoma Assessment](https://www.medrxiv.org/content/10.64898/2026.12.31.26371825v1)
*Apramian, R.; Wang, Q.* · `health informatics` · medRxiv doi:10.64898/2026.12.31.26371825 v1 · relevance 0.05

- **In one sentence**: Background: Early melanoma detection is critical for improving patient survival, yet accurate recognition remains challenging because of heterogeneous lesion presentations and limitations of individual artificial intelligence (AI) models. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background: Early melanoma detection is critical for improving patient survival, yet accurate recognition remains challenging because of heterogeneous lesion presentations and limitations of individual artificial intelligence (AI) models. Integrating complementary models can improve diagnostic performance, but conventional approaches generally apply the same workflow to every lesion, regardless of diagnostic complexity. Objective: To investigate whether model disagreement and uncertainty could guide adaptive verification and selective classification. Methods: We evaluated 1,009 Derm7pt lesions, including 250 melanomas. Using a reasoning-based fusion system as the baseline, we compared disagreement-triggered verification with no verification, universal verification, and matched-budget random verification. We evaluated direction-aware integration of secondary model predictions, targeted image-crop reassessment, and withholding automated decisions when uncertainty persisted. Selective classification was assessed using risk-coverage analysis and an exploratory binary melanoma referral proxy. We also retrospectively examined whether alternative MedGemma-based routing rules selected additional missed melanomas. Results: Binary model disagreement captured 47.7% of baseline melanoma classification errors in 28.1% of lesions; incorporating mutual uncertainty increased error capture to 71.2% in 33.9% of lesions. Direction-aware verification with eight-class MedSigLIP prompts improved full-cohort accuracy from 86.9% to 88.2% (nominal McNemar p = 0.0044; Benjamini-Hochberg false discovery rate-adjusted q = 0.093 across 21 configurations). Adaptive verification with a paired-image MedSigLIP classifier achieved the same rounded accuracy as universal verification (88.0%), with higher melanoma sensitivity (86.0% vs. 83.6%) and 71.9% fewer secondary model invocations. Crop-based reassessment improved discrimination within selected disagreement groups but did not consistently improve integrated classification. Withholding decisions for 12.3% of lesions with residual uncertainty yielded 93.4% accuracy at 87.7% coverage, compared with 90.2% accuracy for baseline single-score abstention at approximately 88% coverage. Under an illustrative referral rule, melanoma referral sensitivity increased from 85.2% to 86.4%, but 34 of 250 melanomas remained non-referred. Of these, 21 (61.8%) bypassed verification. Substituting MedGemma for ResNet-50 in the combined disagreement and uncertainty rule increased selection of non-referred melanomas from 13 to 18, while increasing the proportion selected for verification from 33.9% to 36.2%. Conclusions: Disagreement and uncertainty provide complementary signals for selectively acquiring and integrating diagnostic evidence. Adaptive verification yielded modest exploratory classification gains with fewer secondary model invocations, while abstention identified unreliable predictions. Alternative model combinations may help address shared diagnostic blind spots, but end-to-end and independent validation of sensitivity-oriented triage remains necessary.

</details>

## Econometrics and applied economics

### [Robust inference for dynamic causal analysis: A Bayesian approach to weak instruments in macroeconomics](https://arxiv.org/abs/2612.50964)
*Domenico Giannone, Michele Lenza, Giorgio E. Primiceri* · `econ.EM` · arXiv:2612.50964v1 · relevance 0.15

- **In one sentence**: We develop Bayesian methods for inference on the dynamic effects of structural shocks identified with external instruments. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We develop Bayesian methods for inference on the dynamic effects of structural shocks identified with external instruments. Our approach relies on a prior that is agnostic about instrument strength, so that posterior uncertainty appropriately reflects weak identification, a common problem in macroeconomics. We show how to implement this approach in local projections and structural vector autoregressions.

</details>

### [A Model of Research Competition and AI](https://arxiv.org/abs/2612.50900)
*Jingmin Huang, Chengqing Li, Jidong Zhou* · `econ.GN` · arXiv:2612.50900v1 · relevance 0.08

- **In one sentence**: Artificial intelligence makes research cheaper to execute but does less for the generation of innovative ideas. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Artificial intelligence makes research cheaper to execute but does less for the generation of innovative ideas. We develop a model of research competition where researchers differ in their idea and execution abilities and compete for scientific recognition by choosing portfolios of routine and innovative projects. AI expands research output, but the resulting fiercer competition distorts project choices. As AI advances, it may initially stimulate innovative research but eventually tends to discourage it. AI weakly reduces each researcher's share of innovative projects, yet the aggregate innovative share can rise if AI disproportionately expands the output of more innovation-oriented researchers. Intensified competition can leave researchers worse off despite their productivity gains, with those of intermediate idea ability being particularly vulnerable. We further show that AI and a quota policy that limits individual research output tend to be complements in promoting innovation. Our framework applies to other settings, such as competition in content creation.

</details>

## Economic theory

### [Voting via Copulas](https://arxiv.org/abs/2612.50216)
*Shurojit Chatterji, Huaxia Zeng* · `econ.TH` · arXiv:2612.50216v1 · relevance 0.15

- **In one sentence**: This paper introduces a new family of voting rules, voting via copulas, where the social planner adapts the device of copula in statistics that models dependence relations in a multivariate distribution, to aggregate marginal distributions selected by given marginal voting schemes into a joint distr… (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This paper introduces a new family of voting rules, voting via copulas, where the social planner adapts the device of copula in statistics that models dependence relations in a multivariate distribution, to aggregate marginal distributions selected by given marginal voting schemes into a joint distribution for each preference profile. The main result shows that under multidimensional single-peaked preferences, a random social choice function (RSCF) is unanimous, invariant and strategy-proof if and only if it is a voting via a copula. Analogous results are also established for the case of separable preferences, where the equal generalized random dictatorship turns out to be the unique strategy-proof RSCF that satisfies the desirable properties of unanimity, anonymity and invariance.

</details>

### [Robustness and Simple Contracts in Sequential Screening](https://arxiv.org/abs/2612.50867)
*Sivakorn Sanguanmoo* · `econ.TH` · arXiv:2612.50867v1 · relevance 0.13

- **In one sentence**: Sellers often contract with buyers before buyers learn their valuations, but observed contracts are usually simpler than the theory of Bayesian sequential screening predicts. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Sellers often contract with buyers before buyers learn their valuations, but observed contracts are usually simpler than the theory of Bayesian sequential screening predicts. To explain this gap, we study a sequential-screening environment in which the seller knows the buyer's initial willingness to pay and the distribution of his final valuation (demand), but not how the buyer learns. The seller maximizes her worst-case profit over all information structures consistent with what she knows. Under natural conditions on cost and the shape of demand, a single refund contract that the buyer always accepts is essentially the unique robustly optimal mechanism. When these conditions fail, a menu of non-refundable and refundable contracts can dominate all single refund contracts. We quantify how much the seller gains from knowing how the buyer learns and show that this knowledge can also raise total welfare.

</details>

## Game theory and algorithmic economics

### [Unifying Fisher Market Equilibria and Lindahl Equilibria through Joint Production](https://arxiv.org/abs/2612.50391)
*Yixin Tao, Yidan Xing, Weiqiang Zheng* · `cs.GT` · arXiv:2612.50391v1 · relevance 0.10

- **In one sentence**: We study market equilibrium in mixed-good markets that contain both private goods and public goods. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study market equilibrium in mixed-good markets that contain both private goods and public goods. While Tao and Zheng (STOC 2026) established a duality between Fisher market equilibrium for private goods and Lindahl equilibrium for public goods, they left open the mixed-good setting. In this work, we propose Fisher-Lindahl equilibrium for mixed-good markets that unifies both Fisher market equilibrium and Lindahl equilibrium. By introducing general convex production costs, we can reduce a mixed-good market to either a pure private-good market or a pure public-good market. We then study the characterization, computation, and market dynamics for equilibrium in markets with general production, which are largely open even in pure-good settings. We extend the Eisenberg-Gale convex program to pure-good markets with convex production costs, and then to mixed-good markets using our reductions. For concave homogeneous utilities, our convex formulation characterizes all equilibrium allocations. We also show that every equilibrium allocation lies in a generalization of the core that accounts for producer profit. We extend proportional response dynamics (PRD) to markets with convex production costs that converge to Fisher-Lindahl equilibrium under both CES utilities and gross substitutes utilities. We analyze the convergence rate of PRD through a generalized Shmyrev program. Finally, we characterize equilibrium allocations in markets with both goods and chores. We show that even with two buyers and linear utilities, joint production can rule out the existence of the equilibrium.

</details>

### [Artificial Scarcity](https://arxiv.org/abs/2612.47607)
*Yingkai Li, Kai Hao Yang* · `econ.TH` · arXiv:2612.47607v1 · relevance 0.08

- **In one sentence**: A monopolist sells access to a production technology to firms with different productivity levels. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A monopolist sells access to a production technology to firms with different productivity levels. Firms purchase other inputs in competitive markets, and thus access to the technology affects input prices. We characterize an optimal selling mechanism: with $n$ inputs, a mixture of at most $n+1$ posted prices maximizes revenue. This mechanism creates artificial scarcity. In addition to monopolistic exclusion, the seller rations firms that are willing to pay its price. When the input is labor, artificial scarcity attenuates the effects of the technology on the labor market: relative to a competitive market for the technology, the wage is marked up if the technology substitutes for labor and marked down if it complements labor. Moreover, the seller's market power can reverse the effects of a minimum wage, of an improvement of the technology, and of the entry of firms.

</details>

## Mathematical finance

### [Volatility Drag in Short-Maturity Options on Leveraged Exchange-Traded Funds](https://arxiv.org/abs/2612.49610)
*Juhyep Lee, Hyungbin Park* · `q-fin.PR` · arXiv:2612.49610v1 · relevance 0.15

- **In one sentence**: This paper studies short-maturity options on leveraged exchange-traded funds (LETFs). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This paper studies short-maturity options on leveraged exchange-traded funds (LETFs). Although the effect of volatility drag on LETF returns is well understood, less is known about its impact on option prices. We first establish a new scaling rule that characterizes how leverage shapes the near-the-money implied volatility smile of LETF options as maturity tends to zero. This rule is universal in that it holds regardless of the specific model within a broad class of stochastic volatility models. We then isolate the effect of volatility drag on option prices by introducing a hypothetical benchmark that preserves the LETF's leveraged exposure and financing terms but incurs no drag. Using this benchmark, we quantify how much volatility drag reduces the prices of European, down-and-out barrier, and fixed-strike lookback calls. Our results show that volatility drag can have a substantial impact on option prices even at short maturities.

</details>

### [IID diversification and convexity of risk measures](https://arxiv.org/abs/2612.50212)
*Qinghua Ren, Ruodu Wang* · `q-fin.RM` · arXiv:2612.50212v1 · relevance 0.06

- **In one sentence**: Convexity and quasi-convexity of risk measures are commonly interpreted as a preference for diversification. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Convexity and quasi-convexity of risk measures are commonly interpreted as a preference for diversification. The simplest and most natural scenario for diversification is that over a pool of independent and identically distributed (iid) risks, which widely appears in insurance and economics. A natural question is whether a preference for iid losses already imply convexity or quasi-convexity. We investigate this question through several notions of diversification for iid risks. In particular, we focus on iid diversification monotonicity (IDM), which requires that more balanced allocations of portfolio weights, in the sense of majorization, receive lower risk assessment. Our main result establishes that IDM is equivalent to functional convexity for shortfall risk measures, optimized certainty equivalents under a mild condition, and continuous distortion risk measures. Several weaker iid diversification requirements than IDM lead to different implications on functional convexity. These equivalence relations do not extend to general law-invariant monetary risk measures outside the considered classes.

</details>

## Financial markets

### [Optimal Execution Games with Power-Law Transient Impact](https://arxiv.org/abs/2612.50826)
*Steven Campbell, Marcel Nutz, Alessandro Prosperi* · `q-fin.TR` · arXiv:2612.50826v1 · relevance 0.12

- **In one sentence**: We study $N$-player optimal execution games with transient price impact generated by the power-law kernel $K_\alpha(t)=t^{-\alpha}$, $\alpha\in(0,1)$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study $N$-player optimal execution games with transient price impact generated by the power-law kernel $K_\alpha(t)=t^{-\alpha}$, $\alpha\in(0,1)$. In contrast to bounded-kernel models like Obizhaeva-Wang, the power singularity induces an admissible class that rules out block trades endogenously. For $N\ge2$ risk-neutral traders with arbitrary initial inventories, we derive in closed form the unique Nash equilibrium, without imposing additional regularizing trading costs. This contrasts with previous nonexistence results for the unregularized Obizhaeva-Wang model. We then compare two regularizations that coincide for a single trader but give rise to different trading incentives in the $N$-player game. The first imposes a quadratic instantaneous cost on each trader's own trading rate. The second adds a Dirac mass to the impact kernel, which is equivalent to an instantaneous price impact and thus makes the common execution price depend on the current average trading rate. We show that both regularizations recover the unregularized equilibrium as the regularization parameter tends to zero and that the additional costs vanish for every trader. Moreover, equilibrium inventories converge uniformly and trading rates converge strongly in a suitable "energy norm," even when the limiting rates fail to be square-integrable. Finally, we exhibit a surprising relation between the two regularized equilibria through a parameter rescaling for the average and deviation components and analyze their relationship with the limit.

</details>

### [The Cost of Waiting When Mean Reversion Fails to Pay What Investors Capture after Execution and Costs](https://arxiv.org/abs/2612.49486)
*Ajay Kumar Verma, Shravya Barkam* · `q-fin.RM` · arXiv:2612.49486v1 · relevance 0.10

- **In one sentence**: A pairs trade buys one of two similar assets when it appears undervalued and sells the other. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A pairs trade buys one of two similar assets when it appears undervalued and sells the other. It earns a profit if the gap between their prices closes, a movement known as mean reversion. This paper examines how much of such a recovery an investor can retain after delayed execution and trading costs. We apply one trading rule to more than one hundred pairs of exchange-traded funds and cryptocurrencies between 2008 and 2026. Some prices do recover, but investors receive only a small part of the recovery. Where the recovery was larger than chance can explain, prices covered 87% of the original gap on average, whereas positions that were opened and closed one day after the trading signals captured only 11% of it. Most of the movement took place before a position could be opened or was lost before it could be closed, and even low trading costs eliminated the remaining gain. Recoveries beyond chance occurred only where the price gaps, and with them the potential profits, were small. A high share of profitable trades proved to be weak evidence of a recovery, because random price movements led to a similar share. Longer holding periods did not improve the average result, and market stress indicated larger temporary losses without a reliably higher return. We conclude that a recovery in historical prices is not sufficient evidence of a profit for the investor. The findings are exploratory and suggest four tests for strategies that rely on mean reversion. The tests examine the economic reason for convergence, the evidence of a recovery, the part that an investor can capture and the profit that remains after costs.

</details>

## Signal processing

### [A Review of Interpretable AI for Anti-Jamming and Clutter Suppression in Digital Array Radar](https://arxiv.org/abs/2612.49714)
*Yizhen Jia, Rong Fan, Wenqin Wang et al.* · `eess.SP` · arXiv:2612.49714v1 · relevance 0.13

- **In one sentence**: Anti-jamming and clutter suppression in digital array radar are increasingly challenged by complex electromagnetic environments and cognitive electronic warfare. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Anti-jamming and clutter suppression in digital array radar are increasingly challenged by complex electromagnetic environments and cognitive electronic warfare. The performance of conventional analytical methods is limited by model mismatch, whereas purely data-driven deep learning methods often suffer from limited interpretability, poor generalization, and substantial training data requirements. These limitations can be mitigated by incorporating prior knowledge of radar physics into explainable artificial intelligence (AI) models. This article presents a comprehensive review of interpretable methods for anti-jamming and clutter suppression in digital array radar. The echo separation mechanisms of waveform-diverse radar, frequency diverse array radar, and multiple-input multiple-output radar are systematically compared. The statistical characteristics of ground, weather, and sea clutter are examined, together with the waveform correlation and spatial coherence of various types of interference. According to how physical knowledge is incorporated into neural networks, existing methods are classified into three categories, namely, physics-guided representation and constraint networks, model-driven learning and algorithm unrolling networks, and domain knowledge-embedded networks. For each category, the mechanisms through which physical knowledge enhances interpretability are analyzed, and representative methods are compared across different radar applications. Finally, key technical challenges and promising research directions are identified for the development of next-generation intelligent radar systems.

</details>

### [X-CEED: eXplainable CAM-based Entropy framework for joint Estimation and Detection](https://arxiv.org/abs/2612.50161)
*Yibeltal Abebaw Molla, Abdul Karim Gizzini, Yahia Medjahdi et al.* · `eess.SP` · arXiv:2612.50161v1 · relevance 0.12

- **In one sentence**: Deep Learning (DL) has emerged as a promising paradigm for wireless receivers, enabling Joint Channel Estimation and Signal Detection (JCESD) with superior performance over conventional methods. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Deep Learning (DL) has emerged as a promising paradigm for wireless receivers, enabling Joint Channel Estimation and Signal Detection (JCESD) with superior performance over conventional methods. However, their black-box nature and high computational complexity hinder transparency, reliability, and practical deployment. To bridge this gap, we introduce X-CEED, an Entropy-CAM-based explainable artificial intelligence (XAI) framework. By integrating Shannon entropy measure, X-CEED effectively suppresses noisy and low-informative inputs, kernels, and layers while isolating critical decision-making features. The results reveal that DL-based JCESD reliably leverages pilot symbols to extract high-level representations from data symbols for Log-Likelihood Ratio (LLR) estimation. Furthermore, these explanations guide an XAI-assisted structural optimization process to efficiently compress the employed architecture. Experimental results demonstrate that X-CEED reduces the computational complexity of DenseNet and DeepRx JCESD models by 70.13% and 86.34%, respectively, while fully preserving bit error rate (BER) performance. These findings establish X-CEED as an interpretable and complexity-efficient solution for reliable DL-based physical-layer design.

</details>

## Audio and speech

### [Robust Streaming ASR with Decoupled Separation and Recognition](https://arxiv.org/abs/2612.49410)
*Yufeng Yang, Cheng Yu, Vahid Ahmadi Kalkhorani et al.* · `cs.SD` · arXiv:2612.49410v1 · relevance 0.16

- **In one sentence**: Real-time speech transcription that is robust to background noise, room reverberation, and interfering speakers is critical for many real-world automatic speech recognition (ASR) applications. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Real-time speech transcription that is robust to background noise, room reverberation, and interfering speakers is critical for many real-world automatic speech recognition (ASR) applications. To address these interferences, multi-condition training (MCT) is commonly employed for training an ASR model, but it requires large-scale training data and degrades recognition performance on clean speech. In this work, we propose a decoupled framework that leverages an online speech separation frontend, and a streaming ASR backend trained only on clean speech, for robust streaming ASR. We benchmark the proposed approach on LibriSpeech, CHiME-4, and LibriCSS datasets, and demonstrate that the decoupled framework consistently outperforms the MCT-based baselines for streaming ASR. Our approach is also shown to generalize to large pre-trained speech models, offering a modular approach for robust streaming ASR that avoids task-specific re-training and MCT.

</details>

### [From Signals to Evidence: Interpretable Underwater Acoustic Target Sensing with Large Language Model - Part III: Cooperative Sensing via Semantic Fusion](https://arxiv.org/abs/2612.50604)
*Xiling Yao, Zhiyuan Li, Yuge Zhang et al.* · `cs.SD` · arXiv:2612.50604v1 · relevance 0.08

- **In one sentence**: In underwater acoustic sensing, existing methods typically map recorded signals directly to decisions or confidence scores, offering limited insight into the physical evidence behind their outputs. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In underwater acoustic sensing, existing methods typically map recorded signals directly to decisions or confidence scores, offering limited insight into the physical evidence behind their outputs. The companion Parts I and II establish a sensing framework from signals to evidence with large language models (LLMs) at a single node. Distributed sensor networks further provide complementary views, yet limited communication bandwidth precludes transmitting raw waveforms or dense feature maps. Drawing on task-oriented semantic communication, we propose a cooperative sensing framework in which each node sends a compact semantic message containing physical anchors and learned spectral tokens. The anchors retain local estimates of bearing, received level, and characteristic frequencies in explicit physical units, while the tokens encode peak shapes and spectral structures that help the receiver assess the reliability of these estimates. At the fusion center, a physical knowledge base of node locations and sound propagation aligns the messages into cross-node evidence and forms candidate target positions and source parameters. An LLM then performs semantic fusion over the cross-node evidence and the evidence from individual nodes, weighing consistency across viewpoints against local ambiguities to infer target presence and physical attributes. Experiments in simulated ocean environments under varying noise conditions demonstrate that cooperative sensing with semantic fusion consistently improves target detection, localization, and attribute estimation over single-node sensing and, at the same message length, improves localization and machinery frequency estimation over physical descriptors alone.

</details>

## Control systems

### [Stochastic Model Predictive Control with Bilinear Gaussian Process-Koopman Models](https://arxiv.org/abs/2612.49444)
*Abhigyan Majumdar, Navid Mojahed, Shima Nazari* · `eess.SY` · arXiv:2612.49444v1 · relevance 0.17

- **In one sentence**: Gaussian Process (GP) models provide principled uncertainty quantification for learning-based control, but multi-step prediction is computationally expensive and generally results in non-Gaussian distributions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Gaussian Process (GP) models provide principled uncertainty quantification for learning-based control, but multi-step prediction is computationally expensive and generally results in non-Gaussian distributions. GP-Koopman models avoid this by placing GPs on the Koopman observables, so that the lifted distributions evolve linearly with exact Gaussian recursions. In this work, we extend GP-Koopman models to bilinear realizations of control-affine systems, characterize when they yield exact Gaussian propagation, and learn them from data by extending inverted GP optimization. Using a linearized surrogate, we formulate a GP-Koopman stochastic model predictive control (GPK-SMPC) problem whose chance constraints reduce to analytical tightenings, resulting in a convex problem. We establish recursive feasibility of the problem under exact state feedback, bounded prediction errors and a common contractive feedback gain, and validate the same on a scalar bistable system and the controlled predator-prey dynamics. In the case of a differential drive robot, where the learnt model does not meet the conditions for recursive feasibility, we show via Monte-Carlo simulation, that GPK-SMPC results in uncertainty-aware safe trajectories without the need for heuristic safety margins even in the presence of non-Gaussian measurement noise.

</details>

### [Longitudinal Flight-Control Testing of a Fixed-Wing Vehicle Using Predictive Cost Adaptive Control](https://arxiv.org/abs/2612.49248)
*Riley J. Richards, Karl Simon, Michael Suh et al.* · `math.OC` · arXiv:2612.49248v1 · relevance 0.15

- **In one sentence**: Autopilots for fixed-wing aircraft are typically designed based on linearized aerodynamic models consisting of stability and control derivatives obtained from wind-tunnel testing. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Autopilots for fixed-wing aircraft are typically designed based on linearized aerodynamic models consisting of stability and control derivatives obtained from wind-tunnel testing. The resulting local controllers are then pieced together using gain scheduling. For applications where the aerodynamics are unmodeled, the present paper proposes an autopilot based on predictive cost adaptive control (PCAC). As an indirect adaptive control extension of model predictive control, PCAC uses recursive least squares (RLS) with variable-rate forgetting for online, closed-loop system identification. At each time step, RLS-based system identification updates the coefficients of an input-output model whose order is specified by the user. For MPC, the receding-horizon optimization is performed by solving a quadratic program at each iteration. The present paper experimentally investigates the performance of PCAC for fixed-wing aircraft without using any prior aerodynamic model or offline data collection.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 78 | 78 | 2 |
| Differential geometry | 50 | 50 | 2 |
| Partial differential equations | 123 | 123 | 2 |
| Harmonic analysis | 59 | 59 | 2 |
| Complex analysis | 26 | 26 | 2 |
| Operator algebras and spectral theory | 21 | 21 | 2 |
| Algebra | 55 | 55 | 2 |
| Representation theory | 52 | 51 | 2 |
| Number theory | 54 | 54 | 2 |
| Algebraic geometry | 58 | 57 | 2 |
| Topology | 52 | 52 | 2 |
| Dynamical systems | 43 | 43 | 2 |
| Combinatorics | 125 | 125 | 2 |
| Numerical analysis | 36 | 36 | 2 |
| Logic and foundations | 12 | 12 | 2 |
| Mathematical physics | 89 | 88 | 2 |
| Optimization and control | 55 | 55 | 2 |
| Statistics theory | 36 | 36 | 2 |
| Statistical methods and applications | 47 | 47 | 2 |
| AI industry news | 12 | 3 | 0 |
| Model architectures and training | 49 | 49 | 2 |
| Machine learning theory | 18 | 18 | 2 |
| Large language models | 74 | 74 | 2 |
| Computer vision | 119 | 119 | 2 |
| Reinforcement learning | 28 | 28 | 2 |
| AI safety and alignment | 30 | 30 | 2 |
| Interpretability | 2 | 2 | 2 |
| AI for mathematics | 5 | 5 | 2 |
| Robotics and embodied AI | 100 | 100 | 2 |
| Security and cryptography | 44 | 44 | 2 |
| Algorithms and complexity | 55 | 55 | 2 |
| Programming languages and formal methods | 32 | 32 | 2 |
| Systems and networking | 31 | 31 | 2 |
| Human-computer interaction | 21 | 21 | 2 |
| Information theory | 39 | 39 | 2 |
| High-energy theory and gravity | 129 | 128 | 2 |
| Statistical physics | 47 | 47 | 2 |
| Condensed matter | 70 | 70 | 2 |
| Particle physics | 52 | 52 | 2 |
| Nuclear physics | 16 | 16 | 2 |
| Quantum information and computing | 139 | 139 | 2 |
| Optics and atomic physics | 31 | 31 | 2 |
| Fluids and plasma | 34 | 34 | 2 |
| Biological physics | 6 | 6 | 2 |
| Climate, atmosphere and Earth | 8 | 8 | 2 |
| Cosmology | 15 | 15 | 2 |
| Galaxies | 19 | 19 | 2 |
| Exoplanets and planetary science | 9 | 9 | 2 |
| High-energy astrophysics | 34 | 34 | 2 |
| Stars and the Sun | 16 | 16 | 2 |
| Chemical physics | 9 | 9 | 2 |
| Materials science | 47 | 47 | 2 |
| Soft matter and polymers | 15 | 15 | 2 |
| AI for chemistry and materials | 16 | 16 | 2 |
| Biochemistry | 45 | 37 | 2 |
| Pharmacology and drug discovery | 11 | 8 | 0 |
| Computational and systems biology | 214 | 206 | 2 |
| Neuroscience | 159 | 151 | 2 |
| Genetics and genomics | 62 | 55 | 2 |
| Cell and molecular biology | 109 | 101 | 2 |
| Immunology and microbiology | 86 | 78 | 2 |
| Cancer biology | 39 | 33 | 2 |
| Ecology and evolution | 90 | 82 | 2 |
| Plant biology | 21 | 13 | 2 |
| Bioengineering and synthetic biology | 63 | 55 | 2 |
| Mathematical biology (arXiv) | 13 | 13 | 2 |
| Epidemiology | 9 | 4 | 0 |
| Infectious diseases | 9 | 2 | 1 |
| Public and global health | 19 | 12 | 2 |
| Psychiatry and neurology | 31 | 24 | 2 |
| Oncology | 11 | 4 | 1 |
| Health informatics and medical AI | 9 | 2 | 1 |
| Econometrics and applied economics | 20 | 20 | 2 |
| Economic theory | 17 | 17 | 2 |
| Game theory and algorithmic economics | 14 | 14 | 2 |
| Mathematical finance | 13 | 13 | 2 |
| Financial markets | 17 | 17 | 2 |
| Signal processing | 22 | 22 | 2 |
| Audio and speech | 8 | 8 | 2 |
| Control systems | 39 | 39 | 2 |

<!-- {% endraw %} -->
