# Research digest · 2026-12-23
<!-- {% raw %} -->

New papers posted from about 2026-12-22 to 2026-12-23 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Large time behaviour of solutions to nonlinear Fokker-Planck equations and the convergence to equilibrium](https://arxiv.org/abs/2612.37110)** (Partial differential equations): This work is concerned with longtime behaviour of solutions to nonlineare Fokker-Planck equations.
- **[Arrow groupoid-graded Hopf algebras and the hidden symmetries of quiver gauge theories](https://arxiv.org/abs/2612.37571)** (Mathematical physics): Motivated by the planar spectral problem of supersymmetric quiver gauge theories obtained as abelian orbifolds of $\mathcal{N} = 4$ super Yang-Mills theory, we study Hopf algebras graded by the arrow groupoid $\mathcal{G}^2$ of a groupoid $\mathcal{G}$, in the sense of Ani\'c and Felder.
- **[A proof of the Hakimi-Schmeichel-Thomassen Conjecture on Hamiltonian cycles](https://arxiv.org/abs/2612.37713)** (Combinatorics): We prove that every 4-connected planar triangulation on $n$ vertices has at least $2(n-2)(n-4)$ Hamiltonian cycles, with equality if and only if it is a double wheel.

## Probability

### [Continuous symmetry breaking in discrete interacting particle systems: a Mermin--Wagner theorem and massless correlation bounds](https://arxiv.org/abs/2612.36902)
*Jonas K\"oppl* · `math.PR` · arXiv:2612.36902v1 · relevance 0.20

- **In one sentence**: We consider interacting particle systems on $\mathbb{Z}^d$ with finite local state space whose dynamics admits a stationary Gibbs measure for a quasilocal specification. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We consider interacting particle systems on $\mathbb{Z}^d$ with finite local state space whose dynamics admits a stationary Gibbs measure for a quasilocal specification. Neither reversibility nor translation invariance is assumed. In this setting, we ask under which conditions the system can maintain sufficient spatial order to move coherently along a time-periodic orbit, thereby breaking the time-translation invariance of the underlying dynamical equation. The main findings are twofold. First, we prove a Mermin--Wagner-type theorem: in dimensions one and two, if the dependence of the rates and of the specification on distant spins decays at least like $\lvert x\rvert^{-2d}$, then every Gibbs measure for the specification is stationary. This excludes time-translation symmetry breaking, such as non-trivial time-periodic orbits, for translation-invariant, non-degenerate dynamics and translation-invariant initial distributions. Second, in dimensions $d\geq3$, we show that if time-periodic behaviour occurs, then the system must exhibit strong spatial order, expressed in terms of an algebraic lower bound of the order $\lvert x\rvert^{2-d}$ on point-to-set correlations, as predicted via non-rigorous arguments in the physics literature. Our arguments in particular apply to the examples of time-periodic orbits constructed by Jahnel and K\"ulske.

</details>

### [Poisson approximation for windows around visits to a rare set by a conditioned Markov chain](https://arxiv.org/abs/2612.36796)
*Thomas van Vuren, Jaron Sanders* · `math.PR` · arXiv:2612.36796v1 · relevance 0.18

- **In one sentence**: We study fixed-length windows around visits to a rare set in a finite trajectory of a Markov chain. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study fixed-length windows around visits to a rare set in a finite trajectory of a Markov chain. The underlying chain is stationary and irreducible on a finite state space, and is conditioned on (i) its values at prescribed times and (ii) avoiding a second rare set on the rest of the horizon. We show that the windows are close in total variation to independent stationary windows of the chain, each conditioned on the state it visits at its center. The number of visits is approximately Poisson for each state in the rare set. The challenge is that the visits, the surrounding windows, and the conditioning all depend on the same trajectory. We disentangle them through mixing and visitation bounds for conditioned chains. The approximation's error is controlled by the $\psi$-mixing coefficient and another quantifying the effect of conditioning at nearby times. This error is small when the mixing time and window length are short compared to a lower bound, uniform in the chain's values at nearby times, on the time it takes to reach the rare sets.

</details>

## Differential geometry

### [Nonuniqueness of four-dimensional Ricci flow through a quotient neckpinch](https://arxiv.org/abs/2612.36462)
*Dylan Adams* · `math.DG` · arXiv:2612.36462v1 · relevance 0.20

- **In one sentence**: For each integer $k\geq 3$, we exhibit a smooth warped product metric on $S^1\times L(k,1)$ whose Ricci flow develops a Type I quotient neckpinch at its first singular time $T$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

For each integer $k\geq 3$, we exhibit a smooth warped product metric on $S^1\times L(k,1)$ whose Ricci flow develops a Type I quotient neckpinch at its first singular time $T$. We construct two continuations as four-dimensional metric Ricci flows in the sense of Haslhofer's Definition 1.4, interpreted below for a single flow. A marked isometry on $[0,T]$ intertwines their conjugate heat kernels for all $0\leq s\leq t\leq T$, yet no time slice after $T$ of one continuation is homeomorphic to any time slice after $T$ of the other. As $t\downarrow T$, the rescaled cap metrics at both ends converge in the pointed smooth sense to Appleton's steady soliton in the smooth continuation and, equivariantly on the cover, to Bryant's steady soliton in the cyclic orbifold continuation. This proves Haslhofer's nonuniqueness conjecture in the sense specified here. At each of the two tips at time $T$, the unique tangent flow up to isometry is the shrinking quotient cylinder $\mathbb{R}\times L(k,1)$. We approximate each tangent flow in these examples separately by smooth Ricci flows on closed four-manifolds in the measured transport sense described below. I worked closely with publicly available AI models from Anthropic and OpenAI to develop the mathematics, write this proof sketch and prove the precise joint statement in Lean. In the coming months, I plan to post a revised version with a full proof written entirely by me and an updated Lean formalization.

</details>

### [Direct Sums of Transitive Lie Algebroids and Constructions of Gauge Field Theories](https://arxiv.org/abs/2612.37006)
*Serge Lazzarini, Thierry Masson, Leandre Portela* · `math-ph` · arXiv:2612.37006v1 · relevance 0.17

- **In one sentence**: In this paper, we introduce and study two notions of direct sums of transitive Lie algebroids and we investigate the mathematical structures on top of them required to construct gauge field theories. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In this paper, we introduce and study two notions of direct sums of transitive Lie algebroids and we investigate the mathematical structures on top of them required to construct gauge field theories. The first construction is defined over the disjoint union of the underlying manifolds, while the second one relies on a pull-back along the anchor maps of transitive Lie algebroids defined over the same base manifold. We study and compare the mathematical structures involved in the construction of gauge field theories in both situations, namely differential calculi, representations, metrics, Hodge star operators, connections, curvature and action. We show that, in the case of the direct sum along the anchors, ordinary connections decompose into families of ordinary connections on the individual Lie algebroids, whereas generalized connections exhibit additional degrees of freedom relating the different summands. We investigate the contributions of these new scalar fields to the corresponding Yang-Mills-Higgs action functionals. The particular case of Atiyah Lie algebroids associated with principal fiber bundles whose structure groups are direct products of Lie groups is also investigated.

</details>

## Partial differential equations

### [Large time behaviour of solutions to nonlinear Fokker-Planck equations and the convergence to equilibrium](https://arxiv.org/abs/2612.37110)
*Viorel Barbu, Michael Rockner* · `math.AP` · arXiv:2612.37110v1 · relevance 0.40

- **In one sentence**: This work is concerned with longtime behaviour of solutions to nonlineare Fokker-Planck equations. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This work is concerned with longtime behaviour of solutions to nonlineare Fokker-Planck equations.

</details>

### [Gradient flows of quasiconvex energies: Existence and weak-strong uniqueness](https://arxiv.org/abs/2612.37093)
*Tim Laux* · `math.AP` · arXiv:2612.37093v1 · relevance 0.29

- **In one sentence**: We introduce a notion of weak solutions to gradient flows of quasiconvex energies, prove their global existence and weak-strong uniqueness. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We introduce a notion of weak solutions to gradient flows of quasiconvex energies, prove their global existence and weak-strong uniqueness. These new solutions are Young-measure valued and satisfy an energy dissipation relation in the spirit of De Giorgi. We show that they are generated by minimizing movements, the natural time-discretization of a gradient flow; and they satisfy a weak--strong uniqueness and stability principle.

</details>

## Harmonic analysis

### [Hilbert space operators with prescribed power bounds and no non-trivial closed invariant subsets](https://arxiv.org/abs/2612.37598)
*Catalin Badea* · `math.FA` · arXiv:2612.37598v1 · relevance 0.13

- **In one sentence**: For a subset $E$ of positive integers, suppose that $E\cup\{0,1\}$ is not an additive basis of finite order. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

For a subset $E$ of positive integers, suppose that $E\cup\{0,1\}$ is not an additive basis of finite order. We construct a Hilbert space operator $T$ such that neither $T$ nor its adjoint has a non-trivial closed invariant subset, while the norms of iterates of $T$ are arbitrarily close to one on $E$ and grow arbitrarily slowly in terms of the additive length of $k$. The spectrum of $T$ is the closed unit disc, and its powers approximate every element of the norm-closed algebra generated by $T$ with the best possible norms. For arbitrary prescribed bounds for the iterates, we show that these counterexamples to the Hilbert space invariant subset problem are strong-$*$ dense in the class of all operators satisfying the bounds, as soon as the bounds do not force power boundedness. We also show that these counterexamples are nevertheless not typical, in the sense of Baire category, when the bounds tend to infinity, and that the orbits of all non-zero vectors can be dense along a set of exponents which fails the arithmetic condition characterising the approximation of operators along that set. The proofs use a modification of the recent counterexample by the author, Calderaro, Noor and Reis to the Hilbert space invariant subset problem.

</details>

### [Mean shadows of Borel sets: sharp stability and Petty's projection inequality](https://arxiv.org/abs/2612.37526)
*Omri Abas* · `math.MG` · arXiv:2612.37526v1 · relevance 0.12

- **In one sentence**: Karasev, Petrunin and Plakhov proved that, among sets of given volume, balls minimize the mean shadow, that is, the average measure of the orthogonal projections onto hyperplanes. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Karasev, Petrunin and Plakhov proved that, among sets of given volume, balls minimize the mean shadow, that is, the average measure of the orthogonal projections onto hyperplanes. We prove a stability estimate with sharp exponent for this inequality and extend Petty's projection inequality to Borel sets of finite positive volume in $\mathbb R^n$. Both results concern the measures of the projections themselves. We characterize equality in each, including the effect of changes on null sets. Let $M$ be the mean shadow of a set and $M_B$ that of a ball of equal volume. For the shadow deficit $e=(M/M_B)^{n/(n-1)}-1$, the Fraenkel asymmetry is at most $C_n\sqrt e$ with explicit $C_n$ and optimal exponent. Pairing chord endpoints controls the convex hull of a selected subset and yields a proof of the sharp quantitative isoperimetric inequality that assumes neither the isoperimetric nor the Alexandrov-Fenchel inequalities. In the plane the optimal coefficient as $e\downarrow0$ is $2\sqrt{(4-\pi)/\pi}$, the sharp perimeter coefficient divided by $\sqrt2$. We determine the leading term of the least deficit near maximal asymmetry for $n\ge3$ and prove that the planar behavior differs. For positive continuous directional weights we prove stability relative to the associated zonoid, again with the optimal exponent $1/2$. The weighted inequality combined with the convex case of Petty's inequality answers Gardner's question for hyperplane projections of compact sets in dimensions $n\ge3$.

</details>

## Complex analysis

### [The Second Goldberg Constant and Its Extremal Functions](https://arxiv.org/abs/2612.36718)
*Xiang Ji, Long Wang, Wensheng Yu* · `math.CV` · arXiv:2612.36718v1 · relevance 0.14

- **In one sentence**: How small a closed disk centered at the origin can contain all the zeros and $1$-points of a holomorphic function in the unit disk if their total multiplicities are finite, positive and unequal? (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

How small a closed disk centered at the origin can contain all the zeros and $1$-points of a holomorphic function in the unit disk if their total multiplicities are finite, positive and unequal? This question arises in the study of simultaneous stabilization of linear systems through holomorphic interpolation and avoidance. We prove the conjecture of Bergweiler and Eremenko that the least radius $A_2$ equals the radius $\mu$ of their two-puncture covering. We express $A_2$ in terms of harmonic measure and classify all extremal functions. A monodromy argument on an outer annulus and a Dirichlet energy estimate for radial slits leave three possible pairs of multiplicities, up to interchange. We estimate logarithmic derivatives and count the same critical points in two ways to reduce the list to $(2,1)$. A holomorphic variation at a critical point then forces the two zeros of every minimizer to coalesce. We solve the unrestricted and real-symmetric three-point problems and prove $A_2<t_*$, where $t_*$ is the critical disk parameter in the Belgian chocolate problem of simultaneous stabilization. The main theorem and all three corollaries have been formally verified in Lean 4.

</details>

### [Truncated $H$-defects for Gauss-Pl\"ucker maps of complete pluriharmonic immersions in $\mathbb R^n$](https://arxiv.org/abs/2612.37115)
*Xianjing Dong, Yanda Lv, Zuxing Xuan* · `math.CV` · arXiv:2612.37115v1 · relevance 0.13

- **In one sentence**: We establish the truncated $H$-defect relations for Gauss-Pl\"ucker maps of pluriharmonic immersions $X\colon M\to\mathbb{R}^{n},$ in which $M$ is a complete K\"ahler manifold under the associated metric. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We establish the truncated $H$-defect relations for Gauss-Pl\"ucker maps of pluriharmonic immersions $X\colon M\to\mathbb{R}^{n},$ in which $M$ is a complete K\"ahler manifold under the associated metric. Such class of immersions includes complete real K\"ahler minimal immersions and weakly complete harmonic surfaces. While the classical $H$-defect theory was primarily established for complete Riemann surfaces, this is the first systematical work to develop it to the higher-dimensional setting by using a curve-fiber reduction method. Our results recover Fujimoto's four-point theorem and the classical $H$-defect relations for complete immersed minimal surfaces in $\mathbb R^n.$ We construct an example of pluriharmonic immersions attaining our $H$-defect bounds, which demonstrates the sharpness of the main theorems.

</details>

## Operator algebras and spectral theory

### [Subfactor planar algebras and ergodic actions of compact quantum groups](https://arxiv.org/abs/2612.36027)
*Frank Taipe, Simeng Wang* · `math.OA` · arXiv:2612.36027v1 · relevance 0.29

- **In one sentence**: We establish an equivalence of categories between the category of subfactor planar algebras and that of a natural class of ergodic actions of compact quantum groups - more precisely, of planar-type braided commutative Yetter-Drinfeld C*-algebras over free orthogonal quantum groups. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We establish an equivalence of categories between the category of subfactor planar algebras and that of a natural class of ergodic actions of compact quantum groups - more precisely, of planar-type braided commutative Yetter-Drinfeld C*-algebras over free orthogonal quantum groups. Based on the Tannaka-Krein reconstruction techniques in Pinzari-Roberts and Freslon-Taipe-Wang, our approach is purely combinatorial and diagrammatic, using simply the data of partition categories and subfactor planar algebras.

</details>

### [Semi-Doubly Stochastic Operators and Majorization on the Preduals of Von Neumann Algebras](https://arxiv.org/abs/2612.35980)
*Seyed Mahmoud Manjegani, Mehdi Nemati, Sima Soltani Renani* · `math.OA` · arXiv:2612.35980v1 · relevance 0.21

- **In one sentence**: In this paper, we extend the study of semi-doubly stochastic operators and majorization on classical $L^1$-spaces to the preduals of semifinite von Neumann algebras. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In this paper, we extend the study of semi-doubly stochastic operators and majorization on classical $L^1$-spaces to the preduals of semifinite von Neumann algebras. We consider Markov, semi-doubly stochastic, and doubly stochastic operators on the predual $M_*$, and characterize semi-doubly stochastic operators in terms of majorization in the sense of Hiai. For positive elements $x$ and $y$ of $L^1(M,\tau)$, we show that $y$ is majorized by $x$ if and only if $y$ belongs to the norm closure of the semi-doubly stochastic orbit of $x$, or equivalently, to the norm closure of its doubly stochastic orbit. The proof is based on finite-trace corner approximation and a separation argument. No factoriality or $\sigma$-finiteness assumption on the algebra is required. These results extend the earlier work of Manjegani and Moein on semi-doubly stochastic operators and majorization on $L^1(X,\mu)$ to the noncommutative setting. As an application, we give a formulation of the generalized Nielsen theorem for semifinite factors in terms of closed stochastic orbits.

</details>

## Algebra

### [On the existence of Cartan subalgebras over finite fields](https://arxiv.org/abs/2612.35936)
*Fabrizio Durante, Salvatore Siciliano* · `math.RA` · arXiv:2612.35936v1 · relevance 0.25

- **In one sentence**: The existence of Cartan subalgebras for finite-dimensional Lie algebras over small finite fields is a long-standing problem in modular Lie theory. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The existence of Cartan subalgebras for finite-dimensional Lie algebras over small finite fields is a long-standing problem in modular Lie theory. We settle this question for every finite field of characteristic $p>3$, proving that every finite-dimensional Lie algebra over such a field admits a Cartan subalgebra with no restriction on the dimension. The main step is to show that, over any perfect field of characteristic $p>3$, every minimal ideal of a semisimple Lie algebra contains a nonzero element whose adjoint action on the whole algebra is semisimple.

</details>

### [Thompson's conjecture for alternating groups](https://arxiv.org/abs/2612.35543)
*Jinbao Li, Wujie Shi, Yong Yang* · `math.GR` · arXiv:2612.35543v1 · relevance 0.18

- **In one sentence**: Let $A_n$ be the alternating group of degree $n\ge5$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $A_n$ be the alternating group of degree $n\ge5$. We prove that a finite group with trivial center and the same set of conjugacy class sizes as $A_n$ is isomorphic to $A_n$. Together with the known results for the other finite nonabelian simple groups, this completes the proof of Thompson's conjecture.

</details>

## Representation theory

### [Subregular tensor categories of type $G_2$](https://arxiv.org/abs/2612.36096)
*Justin Greenough* · `math.QA` · arXiv:2612.36096v1 · relevance 0.27

- **In one sentence**: We prove Conjectures 6.1 and 6.2 of Ostrik and Utiralova on subregular tensor categories of type $G_2$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove Conjectures 6.1 and 6.2 of Ostrik and Utiralova on subregular tensor categories of type $G_2$. We extend their identification of the M\"uger center with Rep$(S_3)$ from level seven to every admissible level, including those divisible by three. As an application we calculate $76$ pairwise distinct Witt classes not admitting a fusion representative.

</details>

### [Failure of Chiral Formality](https://arxiv.org/abs/2612.36115)
*Ahsan Z. Khan* · `math.QA` · arXiv:2612.36115v1 · relevance 0.18

- **In one sentence**: By Kontsevich's formality theorem, every Poisson bracket on affine space admits a deformation quantization. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

By Kontsevich's formality theorem, every Poisson bracket on affine space admits a deformation quantization. We show that the chiral analogue of this formality statement fails. For $N\ge6$, we construct a Poisson vertex bracket on the algebra $A_N$ of differential polynomials in $N$ variables which can be quantized to third order in $\hbar$, but not to fourth order. Consequently, the dg Lie algebra of vertex algebra cochains of $A_N$ is not formal. In our example the obstruction arises because the normally ordered $\mathfrak{sl}_2$ Casimir fails to be primary at the critical level. We reproduce the same obstruction as a two-loop anomaly in the Poisson vertex sigma model.

</details>

## Number theory

### [Shifted convolutions, cycle integrals and nearly holomorphic modular forms](https://arxiv.org/abs/2612.37630)
*Soumya Das, Vaibhav Kalia* · `math.NT` · arXiv:2612.37630v1 · relevance 0.25

- **In one sentence**: In this paper, we establish the modularity properties of the generating series of automorphic objects (with integral weights) in the following two situations: (i) A suitably weighted generating series of the shifted convolution of an elliptic cusp form with a nearly holomorphic form (at special valu… (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In this paper, we establish the modularity properties of the generating series of automorphic objects (with integral weights) in the following two situations: (i) A suitably weighted generating series of the shifted convolution of an elliptic cusp form with a nearly holomorphic form (at special values) under mild conditions -- this is a weakly holomorphic modular form of integral weight. (ii) Certain generating series of traces of cycle integrals of nearly holomorphic modular forms -- this is a holomorphic modular form of half integral weight. In both cases, we employ the method of holomorphic projection. We work out several special cases and examples where e.g. one gets explicit (or asymptotic) values of the traces. The holomorphic nature of the generating series plays an important role here.

</details>

### [Congruences for Cubic Partition Triples](https://arxiv.org/abs/2612.36872)
*M. P. Thejitha, S. N. Fathima* · `math.NT` · arXiv:2612.36872v1 · relevance 0.13

- **In one sentence**: Zhao and Zhong defined the cubic partition pairs as the partition pairs $(\pi_1, \pi_2)$ where $\pi_1$ and $\pi_2$ are cubic partitions such that sum of parts in $\pi_1$ and $\pi_2$ is $n$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Zhao and Zhong defined the cubic partition pairs as the partition pairs $(\pi_1, \pi_2)$ where $\pi_1$ and $\pi_2$ are cubic partitions such that sum of parts in $\pi_1$ and $\pi_2$ is $n$. We extend the definition of cubic partition pairs to cubic partition triples and denote the number of such partitions by $b_3(n)$. We establish congruences for $b_3(n)$ modulo primes $5$ and $7$. We construct holomorphic modular forms and use Sturm's criterion to prove our congruences.

</details>

## Algebraic geometry

### [Projectivity of Bridgeland moduli spaces](https://arxiv.org/abs/2612.36353)
*Yuki Mizuno, Tomoki Yoshida* · `math.AG` · arXiv:2612.36353v1 · relevance 0.28

- **In one sentence**: Let $X$ be a projective scheme over $\mathbb{C}$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Let $X$ be a projective scheme over $\mathbb{C}$. For every stability condition in the distinguished component of the stability manifold $\mathrm{Stab}(X)$, we prove that the Bayer--Macr\`i divisor is ample on each nonempty good moduli space of semistable objects of a fixed numerical class. In particular, these moduli spaces are projective.

</details>

### [Analytic Good Moduli Spaces](https://arxiv.org/abs/2612.35767)
*Yung-Chen Li* · `math.AG` · arXiv:2612.35767v1 · relevance 0.23

- **In one sentence**: We introduce analytic good moduli spaces and prove that they are stable under arbitrary base change. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We introduce analytic good moduli spaces and prove that they are stable under arbitrary base change. For quotient stacks, we identify them with analytic Hilbert quotients. Let $\mathcal{X}$ be an algebraic stack of finite type over $\mathbb{C}$ with affine diagonal and let $Y$ be a separated algebraic space of finite type over $\mathbb{C}$. We prove a GAGA-type theorem: a morphism $\pi\colon\mathcal{X}\to Y$ is a good moduli space if and only if its analytification is an analytic good moduli space. As a key ingredient in the proof, we establish an analytic version of Luna's fundamental lemma.

</details>

## Topology

### [Mapping Class Groups and Teichm\"uller Spaces of Digraphs via GLMY Homotopy](https://arxiv.org/abs/2612.37143)
*Pravin Kumar, Jie Wu, Shing-Tung Yau* · `math.AT` · arXiv:2612.37143v1 · relevance 0.12

- **In one sentence**: The aim of this paper is to bring techniques of geometric topology, mapping class groups and Teichm\"uller-type spaces, into the GLMY homotopy theory of digraphs. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The aim of this paper is to bring techniques of geometric topology, mapping class groups and Teichm\"uller-type spaces, into the GLMY homotopy theory of digraphs. We define the mapping class group of a locally finite digraph as the group of GLMY-homotopy classes of its self-homotopy equivalences. For a finite connected GLMY-core digraph $D$ and an integer $N\geq | V_{D}|$, we construct, in analogy with the Outer space of a free group, a space $\mathcal{T}_{N}(D)$ of marked metric digraphs with at most $N$ vertices, on which the mapping class group of $D$ acts. The space $\mathcal{T}_{N}(D)$ is a finite union of orbifold cells, and it deformation retracts onto a finite spine. The space $\mathcal{T}_{N}(D)$ is homotopy equivalent to the quotient of the order complex of a finite poset of marked digraphs by the symmetric group $S_{N}$. We prove that $\mathcal{T}_{N}(D)$ is simply connected for every $N\geq | V_{D}|$, and contractible for $N=| V_{D}|$ and $N=| V_{D}|+1$. A Mayer--Vietoris spectral sequence for coinvariant homology shows that $\mathcal{T}_{6}(C_{3})$, for the directed $3$-cycle $C_{3}$, has the rational homotopy type of the $2$-sphere, so $\mathcal{T}_{N}(D)$ is not contractible in general.

</details>

### [The Gromov-Landweber-Adachi problem concerning complex structures on open manifolds](https://arxiv.org/abs/2612.37064)
*Chao Qian, Zizhou Tang* · `math.GT` · arXiv:2612.37064v1 · relevance 0.11

- **In one sentence**: A fundamental problem in complex geometry is to determine if a given almost complex structure on an open manifold is homotopic to a complex one. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A fundamental problem in complex geometry is to determine if a given almost complex structure on an open manifold is homotopic to a complex one. Since 1973, M. Gromov, P. S. Landwenber and M. Adachi made important contributions. They solved the problem for dimensions $4$ and $6$. Very recently, the problem for dimension $8$ was solved. The present paper completely solves the problem for arbitrary dimensions. That is, we show that every almost complex structure on an open manifold is homotopic to a complex one.

</details>

## Dynamical systems

### [Nonlinear thermodynamic formalism and entropy spectra for random dynamical systems](https://arxiv.org/abs/2612.37352)
*Cunyi Nan* · `math.DS` · arXiv:2612.37352v1 · relevance 0.18

- **In one sentence**: We develop a nonlinear thermodynamic formalism for continuous random dynamical systems with finite fiber topological entropy over an invertible ergodic base. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We develop a nonlinear thermodynamic formalism for continuous random dynamical systems with finite fiber topological entropy over an invertible ergodic base. Assuming either the abundance of ergodic measures or convexity of the nonlinearity, we establish a variational principle and express the nonlinear fiber pressure almost surely via the fiber Bowen entropy of Birkhoff level sets. We prove a conditional variational principle and characterize nonlinear equilibrium states. Under the abundance property, nonlinear and classical pressures recover the same upper semicontinuous envelope of the entropy spectrum, though we construct distinct spectra with identical nonlinear pressures.

</details>

### [Exponential mixing for the measure of maximal entropy of finite horizon Sinai billiards](https://arxiv.org/abs/2612.37343)
*Yuri Lima, Carlos Matheus* · `math.DS` · arXiv:2612.37343v1 · relevance 0.16

- **In one sentence**: This article shows exponential decay of correlations for H\"older observables with respect to the measure of maximal entropy of every finite horizon Sinai billiard map. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This article shows exponential decay of correlations for H\"older observables with respect to the measure of maximal entropy of every finite horizon Sinai billiard map. The proof uses a symbolic criterion for $\beta$-mixing of the measure of maximal entropy of a subshift on a finite alphabet, which is of independent interest.

</details>

## Combinatorics

### [A proof of the Hakimi-Schmeichel-Thomassen Conjecture on Hamiltonian cycles](https://arxiv.org/abs/2612.37713)
*Xiaonan Liu, Zhiyu Wang, Xingxing Yu* · `math.CO` · arXiv:2612.37713v1 · relevance 0.18

- **In one sentence**: We prove that every 4-connected planar triangulation on $n$ vertices has at least $2(n-2)(n-4)$ Hamiltonian cycles, with equality if and only if it is a double wheel. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove that every 4-connected planar triangulation on $n$ vertices has at least $2(n-2)(n-4)$ Hamiltonian cycles, with equality if and only if it is a double wheel. This settles a conjecture of Hakimi, Schmeichel, and Thomassen [J. Graph Theory, 1979].

</details>

### [Separating Online and Private Learnability Using Random Graphs](https://arxiv.org/abs/2612.36889)
*Shay Moran, Alexander Shlimovich, Chao Yan* · `cs.LG` · arXiv:2612.36889v1 · relevance 0.13

- **In one sentence**: We resolve three open problems in differentially private PAC learning. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We resolve three open problems in differentially private PAC learning. First, we construct a total multiclass concept class with an unbounded label space and Littlestone dimension two that is not approximately privately PAC learnable. In contrast, every total multiclass class of Littlestone dimension at most one is approximately privately PAC learnable, even with no bound on the label space. Second, we construct a partial binary concept class of Littlestone dimension one that is not approximately privately PAC learnable, whereas every such class of dimension zero is. These two results show that the equivalence between online and private learnability for total binary classes does not extend to either setting, resolving two questions left open by Fioravanti et al. (2024). Finally, we answer a question of Hanneke et al. (2025) by showing that finite $k$-Littlestone and $k$-monotone dimensions do not together suffice for private $k$-list learning. All three separations follow from a direct construction based on cliques in random graphs. We developed this construction to give a simpler proof of a theorem of Alon, Hanneke, Holzman, and Moran (2021): a partial binary class of VC dimension one can have no total disambiguation of finite VC dimension. Our construction achieves this with Littlestone dimension one as well.

</details>

## Numerical analysis

### [Stability of residual-based error estimators for quasilinear PDEs beyond lowest-order FEM](https://arxiv.org/abs/2612.36914)
*Philipp Bringmann, Christoph Lietz, Dirk Praetorius* · `math.NA` · arXiv:2612.36914v1 · relevance 0.17

- **In one sentence**: We prove stability of residual-based error estimators for quasilinear PDEs with gradient-dependent nonlinearities using conforming Lagrange finite elements of arbitrary polynomial degree. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove stability of residual-based error estimators for quasilinear PDEs with gradient-dependent nonlinearities using conforming Lagrange finite elements of arbitrary polynomial degree. This removes the persistent restriction to lowest-order finite elements in the existing stability results for such problems. Our result holds for a class of globally Lipschitz continuous flux functions that are bounded perturbations of a linear flux and satisfy a second-derivative decay condition. This result allows the generalization of the convergence analysis for adaptive finite element methods to higher-order discretizations of strongly monotone problems within this class. Numerical experiments illustrate the theoretical findings.

</details>

### [A nonlinear differential inequality and its applications to the error analysis of LDG methods](https://arxiv.org/abs/2612.36040)
*Yutaro Himeki, Norikazu Saito* · `math.NA` · arXiv:2612.36040v1 · relevance 0.16

- **In one sentence**: We establish an estimate for a class of nonlinear differential inequalities involving a small parameter, which frequently arise in the error analysis of numerical methods for nonlinear partial differential equations. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We establish an estimate for a class of nonlinear differential inequalities involving a small parameter, which frequently arise in the error analysis of numerical methods for nonlinear partial differential equations. By combining a bootstrap argument with Gronwall's inequality, we derive the desired estimate under an explicit condition on the small parameter and the exponents appearing in the nonlinear differential inequality. Both the sufficient condition for the size of small parameter and the resulting bound are given quantitatively. As applications, we revisit the error analyses of existing local discontinuous Galerkin (LDG) methods for the Burgers--Poisson equation, the Novikov equation, and Fornberg--Whitham-type equations. Our result provides a unified and simpler approach to deriving the error estimates and clarifies certain steps in the proofs given in the literature that appear to be insufficiently justified. In addition, we establish optimal-order approximation error estimates for the central Gauss--Radau projection under an additional global regularity assumption.

</details>

## Logic and foundations

### [Prelinearity and Russell's Paradox: The Inconsistency of Cantor--{\L}ukasiewicz Set Theory](https://arxiv.org/abs/2612.36986)
*Takahiro Sanada* · `math.LO` · arXiv:2612.36986v1 · relevance 0.24

- **In one sentence**: We prove that MTLset, the naive set theory obtained by adding rules for universal quantification and unrestricted comprehension to monoidal t-norm logic MTL, is inconsistent. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove that MTLset, the naive set theory obtained by adding rules for universal quantification and unrestricted comprehension to monoidal t-norm logic MTL, is inconsistent. As a corollary, we answer the consistency question for Cantor--{\L}ukasiewicz set theory in the negative. The key observation is that prelinearity can partially substitute for contraction. More precisely, if $B$ is derivable from finitely many copies of $\neg A\to A$, then $B$ is derivable from two copies of $A$. We use this observation to reconstruct Russell's paradox and derive a contradiction without contraction.

</details>

### [The failure of the Ultimate-L conjecture](https://arxiv.org/abs/2612.36019)
*Alejandro Poveda* · `math.LO` · arXiv:2612.36019v1 · relevance 0.12

- **In one sentence**: We prove Tower Sealing from a supercompact cardinal and a proper class of Woodin cardinals. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove Tower Sealing from a supercompact cardinal and a proper class of Woodin cardinals. This implies that under Woodin's $V=\mathrm{Ultimate}$-$L$ there are no supercompact cardinals. In particular, Woodin's $\mathrm{Ultimate}$-$L$ conjecture fails. This constitutes a major shift in paradigm in the foundations of mathematics.

</details>

## Mathematical physics

### [Arrow groupoid-graded Hopf algebras and the hidden symmetries of quiver gauge theories](https://arxiv.org/abs/2612.37571)
*Raschid Abedin, Elli Pomoni, Ana L. Retore et al.* · `math-ph` · arXiv:2612.37571v1 · relevance 0.19

- **In one sentence**: Motivated by the planar spectral problem of supersymmetric quiver gauge theories obtained as abelian orbifolds of $\mathcal{N} = 4$ super Yang-Mills theory, we study Hopf algebras graded by the arrow groupoid $\mathcal{G}^2$ of a groupoid $\mathcal{G}$, in the sense of Ani\'c and Felder. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Motivated by the planar spectral problem of supersymmetric quiver gauge theories obtained as abelian orbifolds of $\mathcal{N} = 4$ super Yang-Mills theory, we study Hopf algebras graded by the arrow groupoid $\mathcal{G}^2$ of a groupoid $\mathcal{G}$, in the sense of Ani\'c and Felder. These are the natural symmetry algebras of the spin chains governing this spectral problem, whose state spaces are $\mathcal{G}$-graded vector spaces. Orbifolding breaks part of the symmetry algebra of $\mathcal{N} = 4$ super Yang-Mills theory, which is however recovered in the groupoid graded setting. For an abelian group $\Gamma$ acting on a finite set $I$ and a $(\Gamma \times \Gamma)$-graded Hopf algebra $A$, we construct a $\mathcal{G}^2$-graded Hopf algebra $A_{\mathcal{G}/\Gamma}$ for $\mathcal{G} = \Gamma \ltimes I$. For $A = U(\mathfrak{sl}_2(\mathbb{C}))$ and $\Gamma = \mathbb{Z}_2$ acting on $I = \{1,2\}$, this gives a mathematical formulation of (a subalgebra of) the symmetry algebra of the $\mathbb{Z}_2$ orbifold spin chain, which was previously found on physical grounds. We then study deformations of this Hopf algebra, aiming to describe the marginal deformation of the gauge theory away from the orbifold point (where the two gauge couplings coincide). The natural coassociative candidate turns out to describe a doubled XXZ spin chain and not the gauge theory. We therefore propose a $\mathcal{G}^2$-graded quasi-Hopf algebra, obtained from $U_\kappa(\mathfrak{sl}_2(\mathbb{C}))_{\mathcal{G}/\Gamma}$ by a twist, whose coproduct commutes with the two-site Hamiltonian. It is the symmetry algebra of a twisted XXZ Hamiltonian which differs from the spin chain Hamiltonian of the gauge theory by an explicit nilpotent operator. We regard this as a first step towards the full symmetry algebra away from the orbifold point.

</details>

### [Exact Static Potential at Second Self-Force Order in General Relativity: Elliptic Structure and Gauge Collapse](https://arxiv.org/abs/2612.37374)
*Zhengwen Liu, Yong Zhang* · `hep-th` · arXiv:2612.37374v1 · relevance 0.15

- **In one sentence**: We derive the static gravitational potential of two masses in general relativity at second order in the mass ratio and to all orders in Newton's constant $G$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We derive the static gravitational potential of two masses in general relativity at second order in the mass ratio and to all orders in Newton's constant $G$. This correction is quadratic in the gauge parameter of a family of harmonic gauges. When the harmonic condition holds exactly, the linear response to the lighter mass leaves the Schwarzschild rod undeformed and the second-order potential is algebraic. In the standard harmonic gauge, adjacent multipoles generate a new function expressed as an integral over products of complete elliptic integrals. The expansion coefficients are rational whenever the gauge parameter is rational. A separate calculation in the standard harmonic gauge matches the result through $G^{54}$.

</details>

## Optimization and control

### [Error analysis of PINNs for HJB equations via forward-backward splitting](https://arxiv.org/abs/2612.37292)
*Samuele Cipriani, Philipp Schmocker* · `math.OC` · arXiv:2612.37292v1 · relevance 0.13

- **In one sentence**: We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity. Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian minimization error. We extend consistency and stability to viscosity solutions via suitable recovery sequences. By analyzing stochastic gradient descent with inexact Hamiltonian minimization, we derive a total error bound accounting for network approximation, optimization, gradient bias, and generalization. Numerical experiments illustrate the accuracy of the method on three stochastic control problems.

</details>

### [Two-Sided L-BFGS: Safeguarded Quasi-Newton Optimization with Convergence Rates for Ill-Conditioned Problems](https://arxiv.org/abs/2612.36017)
*Don Li* · `math.OC` · arXiv:2612.36017v1 · relevance 0.13

- **In one sentence**: Two-Sided L-BFGS improves standard L-BFGS on large-scale, ill-conditioned nonconvex problems by filtering secant pairs $(s_k, y_k)$ through a two-sided geometric envelope, $\epsilon \le y_k^T s_k / \|s_k\|^2$ and $\|y_k\|^2 / (y_k^T s_k) \le M$, while preserving $O(mn)$ space and per-iteration time… (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Two-Sided L-BFGS improves standard L-BFGS on large-scale, ill-conditioned nonconvex problems by filtering secant pairs $(s_k, y_k)$ through a two-sided geometric envelope, $\epsilon \le y_k^T s_k / \|s_k\|^2$ and $\|y_k\|^2 / (y_k^T s_k) \le M$, while preserving $O(mn)$ space and per-iteration time complexities and ensuring $\kappa(H_k) \le \kappa_{\max} < \infty$ for all $k$. Building on prior trace-determinant analysis in the style of Byrd and Nocedal, we restrict the argument to the active low-rank subspace spanned by the stored curvature pairs. This yields a bound $\kappa_{\max}$ depending solely on the memory depth $m$ and envelope parameters $(\epsilon, M)$, sidestepping the curse of dimensionality in full-space spectral bounds. Leveraging this dimension-independent conditioning guarantee under strong Wolfe line searches, we derive an explicit $O(1/\sqrt{T})$ non-asymptotic ergodic convergence rate for general smooth nonconvex objectives, an $R$-linear rate of $O(\rho^{T/2})$ with $\rho \in (0, 1)$ under local strong convexity, and an eventual envelope-acceptance guarantee near nondegenerate local minimizers. We evaluate Two-Sided L-BFGS on two scientific computing benchmarks: 2D Ginzburg--Landau superconducting vortex lattice minimization across refined meshes and 3D Lennard-Jones molecular cluster relaxation with $r^{-12}$ steric singularities. Empirical results demonstrate strong performance in preventing line-search stagnation, controlling inverse Hessian approximation conditioning, and achieving fast wall-clock convergence compared to L-BFGS with Oren-Spedicato scaling, Li-Fukushima cautious L-BFGS, and Hager-Zhang conjugate gradient (HZ-CG).

</details>

## Statistics theory

### [Sample rates for covariance estimation on the sphere](https://arxiv.org/abs/2612.37746)
*Felipe Marceca, Jose Luis Romero, Michael Speckbacher* · `math.ST` · arXiv:2612.37746v1 · relevance 0.14

- **In one sentence**: We study the problem of estimating the covariance of a rotation-invariant Gaussian process on the sphere from a single observation taken on a restricted observation domain. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the problem of estimating the covariance of a rotation-invariant Gaussian process on the sphere from a single observation taken on a restricted observation domain. Importantly, we consider domains with potentially intricate geometry, as needed in applications to geophysics. We find precise minimax rates for the estimation of spherical spectral coefficients depending on the spectral regularity (moderately colored spectra) and the geometry of the acquisition domain. Specifically, we identify different regimes depending on whether the domain contains pairs of points realizing all possible distances on the sphere. We also find that optimal minimax rates are achieved by appropriately calibrating the Simons--Dahlen--Wieczorek multi-taper estimator, which is the estimator preferred by practitioners. The number of estimation tapers in the resulting calibration rule lies below the so-called Shannon-number (supporting the practice of short multi-tapering). To prove the results, we develop precise non-asymptotic estimates for the eigenvalues of concentration operators, which quantify the extent to which functions with bounded spherical harmonic degree can be concentrated on a given spherical domain.

</details>

### [Minimax estimation in entropic optimal transport](https://arxiv.org/abs/2612.36049)
*Pui Kuen Leung, Riku Okada, Samuel Lok-Hei Wong* · `math.ST` · arXiv:2612.36049v1 · relevance 0.12

- **In one sentence**: We study the minimax risk of estimating the entropic optimal transport cost and the density of its optimal coupling jointly in the sample size $n$ and the regularization parameter $\varepsilon$. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the minimax risk of estimating the entropic optimal transport cost and the density of its optimal coupling jointly in the sample size $n$ and the regularization parameter $\varepsilon$. For the cost $\|x-y\|^p$ on $[0,1]^d$ with $p>0$, $s=p\wedge2$, and $d>2s$, we establish the minimax rates $n^{-s/d}\wedge n^{-1/2}\varepsilon^{1-d/(2s)}$ and $1\wedge n^{-1/2}\varepsilon^{-d/(2s)}$ for estimating the cost under absolute loss and the coupling density under squared Hellinger loss, respectively, up to logarithmic factors in the lower bounds. The former holds for $0<\varepsilon\leq1$ and the latter for $0<\varepsilon\leq c_{d,p}/\log n$ where $c_{d,p} >0$ is a sufficiently small constant. Thus, both problems exhibit a phase transition at $\varepsilon\asymp n^{-s/d}$. In particular, uniformly consistent estimation of the coupling density is possible if and only if $n\varepsilon^{d/s}\to\infty$. By relating the growth of the Bregman divergence of the entropic optimal transport cost functional to the geometry of its approximate subdifferential, we reduce the construction of a minimax lower bound to solving a tractable constrained optimization problem.

</details>

## Statistical methods and applications

### [A Human-Augmenting Agentic Workflow for Observational Causal Inference](https://arxiv.org/abs/2607.22443)
*Winston Chou, Adrien Alexandre, Lars Olds et al.* · `stat.CO` · arXiv:2607.22443v2 · relevance 0.21

- **In one sentence**: Data analysis agents are becoming increasingly common tools for applied and scientific research. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Data analysis agents are becoming increasingly common tools for applied and scientific research. Yet, for highly specialized tasks such as Observational Causal Inference (OCI), human oversight remains essential to ensuring the validity of results. We introduce oci-agent, an open-source Python package that implements a human-in-the-loop agentic workflow for observational causal inference. oci-agent is designed to automate vital but laborious aspects of applied causal inference, such as covariate balance checking, propensity score trimming, and sensitivity analysis, so that humans can focus on more nuanced tasks, such as framing questions, scrutinizing assumptions, and evaluating diagnostics and results. We initially open-sourced oci-agent in June 2026 with support for doubly robust learning of the average treatment effect of a single binary treatment. Since then, we have added support for heterogeneous treatment effect estimation and for multiple continuous treatments via partially linear models. In this paper, we describe the principles behind oci-agent and illustrate its capabilities through internal Netflix case studies and evaluations on public data. Across numerous evaluations, oci-agent outperforms less structured baselines while remaining competitive with hand-tuned benchmarks. oci-agent is used extensively for causal inference at Netflix and presently orchestrates all new analyses on our internal OCI platform.

</details>

### [Monte Carlo Estimation of Earliest Activation Sites and Scar Assessment in Electrocardiographic Imaging](https://arxiv.org/abs/2612.37371)
*Luc de Montella, Emma Lagracie, Laura R Bear* · `stat.AP` · arXiv:2612.37371v1 · relevance 0.19

- **In one sentence**: Non-invasively recovering the sources of cardiac arrhythmias, such as premature ventricular contractions (PVCs), can guide their ablation and shorten the invasive procedure. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Non-invasively recovering the sources of cardiac arrhythmias, such as premature ventricular contractions (PVCs), can guide their ablation and shorten the invasive procedure. Existing inverse approaches typically return a single deterministic solution, and therefore do not quantify the uncertainty arising from the ill-posedness of the inverse problem, uncertain biophysical parameters and measurement noise. We propose a Bayesian framework, based on a reversible-jump Markov chain Monte Carlo sampler, that jointly reconstructs the earliest activation sites, quantifies the uncertainty on their number and locations, and assesses the presence of a scar. The method was first evaluated on synthetic data with increasing levels of modeling error, then on in-vivo datasets. On real data, the method reduced the localization error of epicardial ectopies compared with a deterministic baseline. Our method provides clinically relevant indicators to help clinicians plan the ablation of ventricular arrhythmias. Posterior probability maps of the earliest activation sites delineate candidate regions for the arrhythmia origin, whose size reflects the confidence in the localization. We also assess the presence of tissue scars, by estimating the posterior probability of several candidate scar configurations. For proposed sets of earliest activation sites, the activation front is represented as a union of geodesic balls centered on these sites. Their time-varying radii form a low-dimensional hidden state, which is marginalized with an unscented Kalman filter to approximate the likelihood of this set. This likelihood is embedded in a reversible-jump Markov chain Monte Carlo sampler, allowing posterior inference on both the number and the locations of the sites. Candidate geodesic metrics incorporating possible scars are added to the sampler state, yielding the posterior probability of each scar hypothesis.

</details>

## AI industry news

### [Inside Anthropic, AI agents run the show and humans try to catch up](https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.17

- **In one sentence**: Anthropic, the first publicly-traded AI company is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers embedded inside the frontier lab. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Anthropic, the first publicly-traded AI company is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers embedded inside the frontier lab.

</details>

### [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: In two preprints, physicists describe how GPT-Ada helped them model an accelerating universe and move closer to simulating the Standard Model in real time. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In two preprints, physicists describe how GPT-Ada helped them model an accelerating universe and move closer to simulating the Standard Model in real time.

</details>

### [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](https://openai.com/index/introducing-gpt-6-2-cyber)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, with early access through Daybreak Red. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, with early access through Daybreak Red.

</details>

### [Have your Muse talk to my Muse, and we’ll get something on the calendar](https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.06

- **In one sentence**: Meta's vision for the future of social networking involves your AI agent making connections with those of your friends and family. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Meta's vision for the future of social networking involves your AI agent making connections with those of your friends and family.

</details>

### [Earendil releases Pi Roam, an open source agentic operating system](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.06

- **In one sentence**: Earendil, the makers of the coding harness Pi, has raised $25 million in seed funding and launched Pi Roam, an open source agentic operating system. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Earendil, the makers of the coding harness Pi, has raised $25 million in seed funding and launched Pi Roam, an open source agentic operating system.

</details>

## Model architectures and training

### [Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](https://arxiv.org/abs/2612.37545)
*Andrea Miele, Riccardo Tripodi, Robin Faro et al.* · `cs.LG` · arXiv:2612.37545v1 · relevance 0.43

- **In one sentence**: We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. (first sentence of the abstract; AI summaries are off)
- Matched keywords: transformer, pretraining, diffusion language model

<details><summary>Original abstract</summary>

We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped, and self-conditioning between denoising passes. After supervised fine-tuning, we post-train it with reinforcement learning, train three domain experts and merge them, rescaling each merged update so that the sum does not break the model. On four reasoning benchmarks, Basil matches diffusion models of 1.7B to 8B parameters trained with 55 to 185 times more compute, and outperforms autoregressive models of its size. Self-speculative decoders and a dedicated inference engine let it commit several tokens per forward pass: it generates about 900 tokens per second on one H200 at its best accuracy, and more than 1,400 in FP8. We describe the full recipe: the training mixtures, what each stage cost, and the role of each component.

</details>

### [Multigenerational dynamics of safety mechanism contamination in cross-border AI distillation](https://arxiv.org/abs/2612.37084)
*Miao-Miao Yi, C. P. Sun* · `cs.AI` · arXiv:2612.37084v1 · relevance 0.32

- **In one sentence**: Safety policies for artificial intelligence (AI) models vary by deployment region, so cross-border knowledge distillation poses a risk of safety mechanism contamination that warrants attention. (first sentence of the abstract; AI summaries are off)
- Matched keywords: attention, scaling law, distillation

<details><summary>Original abstract</summary>

Safety policies for artificial intelligence (AI) models vary by deployment region, so cross-border knowledge distillation poses a risk of safety mechanism contamination that warrants attention. We develop a joint statistical-mechanical model with three coarse-grained input states and use a renormalization-group approach to study how AI safety contamination evolves over successive generations of distillation and under what conditions it can be resisted. We first extend the reliability-safety trade-off we discovered in our previous work to the case of two policies that disagree on some inputs. The resulting inequality bounds the trade-off in terms of the common and policy-specific hazard discrimination capacities. We then consider a process in which each student learns from both its predecessor and a fixed external teacher. For inputs that the two policies classify differently, we derive a renormalization-group-like flow that describes the evolution and steady states of the student's safety. This flow reveals distinct phases. We find that reliability and safety can both improve on inputs the policies classify in the same way, even as safety declines on those they classify differently. When the external teacher's reliability and safety are both high, we obtain the safety threshold that the student must exceed in generation $0$ to resist contamination over successive generations. We also derive a testable square-root scaling law near the phase boundary. If the student's safety on inputs the two policies classify differently is low in generation $0$, distilling from a teacher with moderate reliability and safety can also improve it.

</details>

## Machine learning theory

### [Conformal Prediction for Time-Series Forecasting: A Large-Scale Empirical Study](https://arxiv.org/abs/2612.37053)
*Valery Manokhin, Bek-Myrza Nurmatov, Prajwal Sreenivas et al.* · `stat.AP` · arXiv:2612.37053v1 · relevance 0.27

- **In one sentence**: Conformal prediction has become the most successful way to put prediction intervals around time-series forecasts. (first sentence of the abstract; AI summaries are off)
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Conformal prediction has become the most successful way to put prediction intervals around time-series forecasts. Many conformal methods for time series have appeared since 2021, but each was tested on a few datasets, against a few rivals, under its own protocol. We report the first large-scale study of them: 33 published methods in 58 configurations, plus eight non-conformal baselines, 66 configurations in all, run on 50,143 series from 158 public datasets at eleven interval levels under one rolling-origin protocol. Methods that wrap a point forecaster share the same one, so their differences come from the conformal layer. We introduce a metric for the comparison, the relative conformal weighted interval score (rcWIS). Like RMSSE in the M5 competition, it divides a method's error by that of a simple reference on the same series; here the reference is split conformal prediction on the same point forecasts. Its complement, the probabilistic forecast value added (PFVA = 1 - rcWIS), is the share by which a method improves on split conformal prediction. Missing, infinite or inverted forecasts and declined levels are scored as failures, not dropped. We find, first, that many methods of the last five years do not beat split (inductive) conformal prediction, which Papadopoulos et al. introduced in 2002 for data that are not time series: 18 configurations have a 95% bootstrap interval of rcWIS entirely below one, 8 have one that contains one, and 39 are worse. Second, 65 of 66 configurations cover less than they promise at the 90% level (median coverage 84%). Third, the scoring of failures decides rankings: widely used implementations leave failed cells out of their scores; when the series a method fails on are dropped, the adaptive method of the R package conformalForecast moves from 64th place to first. Fourth, a training-free method, Conformal Seasonal Pools, ranks first.

</details>

### [Online Conformal Risk Control with Regret Guarantees via Constrained Online Optimization](https://arxiv.org/abs/2612.35662)
*Christopher Yeh, Natalia Zhang, Yisong Yue et al.* · `cs.LG` · arXiv:2612.35662v1 · relevance 0.23

- **In one sentence**: We study online decision-making under conformal risk constraints, where decisions must remain safe despite potentially adversarial distribution shift. (first sentence of the abstract; AI summaries are off)
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

We study online decision-making under conformal risk constraints, where decisions must remain safe despite potentially adversarial distribution shift. Existing online conformal prediction and online conformal risk control methods provide long-run guarantees on miscoverage or a safety loss, but generally do not account for the quality of the decisions used to achieve them. We introduce an explicit objective for decision quality and characterize performance by regret on this objective, which we call decision regret. Our key perspective is to optimize decision quality while treating risk control as a constraint, connecting online conformal risk control to constrained online optimization and yielding simultaneous sublinear decision regret and long-run safety guarantees for convex decision and safety losses. We further develop algorithms for monotone, potentially discontinuous safety losses, including indicator-type losses common in conformal prediction, and show that the resulting decision-regret and safety guarantees extend to optimized certainty equivalent risk measures such as conditional value-at-risk (CVaR). Experiments across several online decision-making tasks show that explicitly optimizing decision quality can substantially reduce cost while maintaining long-run risk control.

</details>

## Large language models

### [Experience-Guided Behavior Adaptation for Large Language Models](https://arxiv.org/abs/2612.37377)
*Iknoor Singh, Harjot Singh, Abhishek Tripathi et al.* · `cs.CL` · arXiv:2612.37377v1 · relevance 0.13

- **In one sentence**: Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. Retrieval-augmented generation and memory-based approaches attempt to leverage past interactions but typically rely on semantic similarity alone and ignore whether experiences actually improve performance. We introduce an uncertainty-aware guidance framework that distills compact guidance from past failures and selects it via a contextual bandit formulation. Each guidance item maintains a Beta posterior over effectiveness, and Thompson sampling balances exploration and exploitation, allowing the model to downweight unhelpful guidance over time. Across benchmarks, our method corrects up to 69.5% of prior errors and improves Haiku 4.5 accuracy by up to 26%. Notably, guidance distilled from a weaker open-weight model (Qwen3 4B) transfers effectively to a stronger proprietary model (Haiku 4.5), demonstrating experience exchange across models in the context space.

</details>

### [Quality- and Difficulty-Aware Data Selection for Multilingual Extraction](https://arxiv.org/abs/2612.37620)
*Duong Minh Le, Wei Xu, Alan Ritter* · `cs.CL` · arXiv:2612.37620v1 · relevance 0.13

- **In one sentence**: Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are made over words or phrases and must be precisely grounded in the input text. Such tasks pose a particular challenge for translation: label annotations may become invalid after translation even when sentence-level translation quality is high. We find that standard machine translation metrics fail to capture such errors, motivating the use of label transfer accuracy, which we assess using an LLM-as-a-judge. We evaluate our selection strategies by fine-tuning an LLM on English extraction tasks and their translations into 20 languages. Our results show that selection based on quality alone generally outperforms random selection, while additionally prioritizing high-quality instances within a target difficulty range yields further improvements on 8 evaluation datasets. Finally, fine-tuning on translated data remains beneficial even for LLMs with strong multilingual capabilities, outperforming few-shot prompting on 6 of 8 datasets.

</details>

## Computer vision

### [Does GPT-6.3 Astra End the Era of Task-Specific Models in Medical Imaging? An Empirical Study Across Multiple Tasks and Datasets](https://arxiv.org/abs/2612.36356)
*Bangwei Guo, Guoning Zhang, Yang Zhou et al.* · `cs.CV` · arXiv:2612.36356v1 · relevance 0.18

- **In one sentence**: Medical image analysis has long relied on specialist models developed for individual tasks. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Medical image analysis has long relied on specialist models developed for individual tasks. The emergence of increasingly capable general-purpose multimodal large language models (MLLMs), such as GPT-6.3 Astra, raises a fundamental question: Do we still need task-specific models in medical imaging? To investigate this question, we conduct a large-scale, multi-dataset empirical study across 19 public datasets and a private clinical cohort, comparing GPT-6.3 Astra with 41 medical baselines across multimodal question answering, radiology report generation, image classification, and segmentation. Without task-specific fine-tuning, Astra demonstrates remarkable capabilities across all four tasks, outperforming several medical MLLMs and competing with specialized models. Perhaps most surprisingly, Astra can directly generate anatomical contours, approaching the best specialists on several large organs and surpassing multiple dedicated segmentation models. This capability also extends to previously unreleased clinical data. Although specialists retain considerable advantages in classification and fine-grained segmentation, our findings suggest that general-purpose MLLMs are beginning to overcome the long-standing barriers to medical image analysis without explicit task-specific training, opening new possibilities for the development of medical AI.

</details>

### [A Survey of 3D CT Report Generation: From Volume to Text](https://arxiv.org/abs/2612.35529)
*Renjie Liang* · `cs.CV` · arXiv:2612.35529v1 · relevance 0.13

- **In one sentence**: Computed tomography (CT) is a widely used medical imaging technique that produces three-dimensional images of the internal structures of the human body. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Computed tomography (CT) is a widely used medical imaging technique that produces three-dimensional images of the internal structures of the human body. Radiologists examine the entire CT volume, consider the patient's clinical history and compare the scan with prior examinations when available. They communicate their findings and clinical interpretation through radiology reports. As the number of CT examinations grows, radiology services face increasing pressure to deliver timely reports. Automated CT report generation aims to translate rich volumetric information into accurate, coherent and clinically meaningful radiology reports. Its primary clinical goal is to reduce radiologists' reporting workload by providing drafts they can efficiently verify, correct and finalize. This survey provides a comprehensive overview of 3D CT report generation across medical imaging, machine learning and clinical practice. We present a unified framework for understanding how automated systems transform 3D CT images into radiology reports. We review the available datasets and supervision strategies, examine how models represent and compress volumetric information, and discuss how they generate and revise reports. We also examine training and inference strategies, automated evaluation and clinical validation. Our review covers 142 papers on 3D CT report generation, including quantitative results from 124 papers. We show how differences in model inputs, test populations, reporting targets and evaluation protocols can complicate comparisons across studies, even when they use the same dataset. We discuss the challenges of preserving clinically relevant information, verifying generated reports and integrating these systems into clinical workflows.

</details>

## Reinforcement learning

### [Data-Driven Policy Gradient Learning for Continuous-Time Stochastic Control under Recursive Utility](https://arxiv.org/abs/2612.36407)
*Lijun Bo, Yijie Huang, Jingfei Wang* · `math.OC` · arXiv:2612.36407v1 · relevance 0.24

- **In one sentence**: This paper develops a model-free reinforcement learning (RL) algorithm for continuous-time stochastic control with recursive utility objective. (first sentence of the abstract; AI summaries are off)
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

This paper develops a model-free reinforcement learning (RL) algorithm for continuous-time stochastic control with recursive utility objective. Unlike the classical additive setting, the objective is given by the initial value of a backward stochastic differential equation (BSDE) whose driver depends on unobservable utility processes. Using the stochastic maximum principle (SMP), we derive a policy-gradient formula that factorizes the Hamiltonian gradient into a marginal utility process and a Markovian normalized gradient. The former is learned by minimizing a penalized dual objective derived from the dual representation of recursive utility, while the latter is estimated through minimizing a weighted $L^2$ approximation error using an SMP-based perturbation target. These two learning procedures form the inner loops of a policy-gradient algorithm, with an outer loop for policy optimization. We establish the convergence of the algorithm and derive quantitative error estimates that separately characterize the contributions from the two inner loops, numerical differentiation, and Monte Carlo samplings. We further develop a variant based on the unpenalized dual representation to accommodate settings in which the initial utility is unobservable. Finally, numerical experiments demonstrate the effectiveness of the proposed approach.

</details>

### [PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models](https://arxiv.org/abs/2612.36206)
*Aleksandar Krnjaic, Guodong Long, Dinh Dang Khoa Le et al.* · `cs.RO` · arXiv:2612.36206v1 · relevance 0.20

- **In one sentence**: Vision-language-action (VLA) models have demonstrated strong performance in robotic manipulation, yet the conditions under which a given execution horizon maximises task success are an open research question. (first sentence of the abstract; AI summaries are off)
- Matched keywords: reinforcement learning, Markov decision process

<details><summary>Original abstract</summary>

Vision-language-action (VLA) models have demonstrated strong performance in robotic manipulation, yet the conditions under which a given execution horizon maximises task success are an open research question. The execution horizon sets how many actions the robot takes before incorporating a new observation, resulting in a trade-off between timely corrections at short horizons and coordinated motion with less frequent inference at long horizons. State-of-the-art methods for adapting VLA execution horizons often use visual or motion cue heuristics derived from demonstrations to predict a horizon or trigger replanning during execution. We introduce PlanSpan, a horizon policy trained with reinforcement learning to select how many actions to execute from each sequence proposed by a frozen VLA. We formulate horizon selection as a Semi-Markov decision process in which each decision spans the execution of a selected action prefix. We train a lightweight horizon policy conditioned on the proposed action sequence, visual features and proprioceptive information to select an optimal execution horizon, using a single undiscounted terminal reward. We introduce the Horizon Wager, an analytically solvable task, and prove that a policy optimised for success alone outperforms the best fixed baseline while making fewer queries. Across two VLA backbones on 50 MetaWorld tasks, PlanSpan achieves a 7.9-10.5% higher success rate with 71.4-74.1% fewer VLA calls per episode than the most successful baseline for each backbone. Project page: https://alek5k.github.io/plan_span/

</details>

## AI safety and alignment

### [Nonmonotone Scaling of Best-of-N under Reward Misalignment](https://arxiv.org/abs/2612.37479)
*Ujval Misra, Nivasini Ananthakrishnan, Meena Jagadeesan* · `cs.AI` · arXiv:2612.37479v1 · relevance 0.35

- **In one sentence**: Optimizing an imperfect proxy reward can lead to a decline in the true reward (i.e., reward hacking), or even lead to richer nonmonotonicities. (first sentence of the abstract; AI summaries are off)
- Matched keywords: alignment, reward hacking

<details><summary>Original abstract</summary>

Optimizing an imperfect proxy reward can lead to a decline in the true reward (i.e., reward hacking), or even lead to richer nonmonotonicities. We study this phenomenon in best-of-N selection, asking more generally how often expected true reward can change direction as the number of candidates N increases. We characterize the number of such turning points using the tail alignment between proxy quantile and true reward. Specifically, the number of sign changes in the tail alignment upper bounds the number of turning points, while sustained sign changes provide a lower bound on the number of significant turning points. We then show that a suitable coarsening of the proxy reward, obtained by pooling scores within selected intervals, eliminates these nonmonotonicities without sacrificing performance at any budget. In fact, a single choice of such intervals maximizes expected true reward for all N among a broad class of score-monotone selection rules. Finally, we empirically evaluate best-of-N on two open-ended tasks with LLM judges. We find instances where the best-of-N curve exhibits two turning points, demonstrating that richer nonmonotonicities than reward hacking emerge empirically. Together, this work takes a step toward understanding and controlling how reward misalignment interacts with inference-time scaling.

</details>

### ['AI Alignment' Encompasses Competing Technical Priorities](https://arxiv.org/abs/2606.14315)
*Tushita Jha, Rory Svarc, Mateusz Bagi\'nski* · `cs.CY` · arXiv:2606.14315v1 · relevance 0.24

- **In one sentence**: The ML literature contains many distinct concepts falling under the heading of 'AI alignment'. (first sentence of the abstract; AI summaries are off)
- Matched keywords: alignment

<details><summary>Original abstract</summary>

The ML literature contains many distinct concepts falling under the heading of 'AI alignment'. After noting three concepts of AI alignment in the context of their corresponding research programs, we claim that realistic interventions may promote 'AI alignment' under one conception while being actively counterproductive from the perspective of others. We suggest that tensions between alignment ideals emerge due to differences in background threat-models, alongside differences in normative orientations. In light of our analysis, researchers aiming to further the goal of 'AI alignment' should do five things. First, they should not conflate distinctions of policy and distinctions of scientific scope; second, methodological disagreements should be acknowledged explicitly; third, researchers should distinguish between 'AI alignment' as a high-level ideal and specific 'alignment proxies' used in empirical research; fourth, they should use more granular concepts to identify both the source and nature of possible AI harms/benefits; fifth, they should explicitly acknowledge the diversity of 'alignment' concepts in both empirical work and in communication with non-technical audiences.

</details>

## Interpretability

### [Measuring and Improving Sparse Autoencoder Monosemanticity](https://arxiv.org/abs/2612.36745)
*Yunhang Yao, Shijie Ren, Haoyang Zhou et al.* · `cs.LG` · arXiv:2612.36745v1 · relevance 0.38

- **In one sentence**: Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and… (first sentence of the abstract; AI summaries are off)
- Matched keywords: interpretability, mechanistic interpretability, sparse autoencoder

<details><summary>Original abstract</summary>

Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and interpretable features. However, the training objectives of most existing SAEs primarily focus on reconstruction fidelity and sparsity, without explicitly encouraging semantic disentanglement. As a result, many SAE features are not monosemantic in a strict sense: a single feature often responds to multiple unrelated patterns, which limits both interpretability of SAE features and the effectiveness of feature-level model interventions. In this paper, we investigate the monosemanticity of features learned by SAEs. Specifically, we first introduce a simple monosemanticity metric that measures the monosemanticity of a feature by computing the similarity among context-aware embeddings of all tokens that strongly activate a given feature. We then propose the Contrastive Latents Sparse Autoencoder (CLSAE), which imposes contrastive learning constraints on SAE latent representations and jointly optimizes reconstruction and contrastive objectives. This training paradigm encourages polysemous latent units to decompose into a larger set of semantically purer latent units, thereby improving the monosemanticity of the learned features. Extensive experiments conducted on Llama-3.2-1B-Instruct demonstrate that CLSAE extracts more interpretable features and achieves higher monosemanticity scores. Moreover, CLSAE enables more effective control of model behavior in downstream model steering tasks. The code is available at https://anonymous.4open.science/r/CLSAE-C621

</details>

### [Evolutionary Search for Epistatic Circuits in LLMs](https://arxiv.org/abs/2612.35760)
*Aviral Chawla, Giorgio Boccarella, Juniper Lovato* · `cs.LG` · arXiv:2612.35760v1 · relevance 0.25

- **In one sentence**: We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. (first sentence of the abstract; AI summaries are off)
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find that exhaustive search is unnecessary: the circuit fitness landscape is structured enough for local search to succeed. Our method, attribution-guided evolutionary search (AES), refines attribution-derived circuits under a fixed edge budget through simple edge swaps, or mutations. Across all nine model-task pairs we test from the Mechanistic Interpretability Benchmark (MIB), AES achieves the lowest circuit-model distance (CMD) of the compared methods, tied with EAP-IG in three, while remaining robust to unseen prompt templates and name orderings. On indirect object identification (IOI) in Qwen-2.5, AES raises held-out faithfulness from 0.33 to 0.83 while retaining only 0.1% of the model's edges, and independent runs uncover distinct, comparably faithful circuits. Using this circuit as a case study, we find two things. First, mutations are epistatic: a swap that improves a circuit late in search can worsen it at the start, so scoring edges in isolation can mislead. Second, independent attribution-derived circuits lie on a slope leading to a common basin of high faithfulness, where diverse solutions are linked by near-neutral paths. These results provide an evolutionary framework for understanding how faithful circuits are organized within a model.

</details>

## AI for mathematics

### [CS-OPD: On-Policy Distillation with Calibrated Set Supervision](https://arxiv.org/abs/2612.36722)
*Bingxiao Wu, Lei Ye, Tao Wu et al.* · `cs.LG` · arXiv:2612.36722v1 · relevance 0.16

- **In one sentence**: Sampled-token negative feedback in on-policy distillation (OPD) suppresses teacher-disfavored actions without specifying which alternatives should receive probability or how much they should receive. (first sentence of the abstract; AI summaries are off)
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Sampled-token negative feedback in on-policy distillation (OPD) suppresses teacher-disfavored actions without specifying which alternatives should receive probability or how much they should receive. We introduce CS-OPD, which reformulates negative feedback as calibrated set supervision for directed probability redistribution. Our diagnostics reveal that uncalibrated mass targets are sensitive to teacher concentration, while adding within-set teacher matching improves conditional fit yet lowers task accuracy. CS-OPD adapts the teacher reference to the student's local score scale, selects under-supported teacher candidates, and matches their collective probability through a Bernoulli objective. The student retains freedom over within-set allocation, while positive feedback continues to reinforce sampled tokens. We establish an information-projection interpretation and derive an exact relationship between the local logit-gradient $L_1$ norm and the residual mass gap. Across two Qwen3 Base students and four mathematical reasoning benchmarks, CS-OPD outperforms Vanilla OPD on every benchmark for both students and achieves the highest four-benchmark average among the compared systems. Without supervised warm-start, absolute average-accuracy gains over Vanilla OPD reach 4.82% at 1.7B and 14.11% at 0.6B.

</details>

### [FinLean: Towards Autonomous Discovery and Formal Verification of Financial Theories](https://arxiv.org/abs/2612.36966)
*Wentao Zhang, Yilei Zhao, Guangyan Gan et al.* · `cs.AI` · arXiv:2612.36966v1 · relevance 0.12

- **In one sentence**: Financial theories predict how changes in market rules affect prices and incentives. (first sentence of the abstract; AI summaries are off)
- Matched keywords: Lean

<details><summary>Original abstract</summary>

Financial theories predict how changes in market rules affect prices and incentives. Automated theorem provers can help researchers explore these predictions and verify their derivations. Translating a financial claim into formal language can erase a distinction that determines the answer. A record may preserve every holding and every risk tolerance yet omit which investor holds which position. Two markets consistent with that record can then disagree on whether a short-sale ban raises the price above a threshold. We introduce FinLean, a framework for discovering and verifying the conditions under which financial claims hold. FinLean-Bench links tasks to their sources in financial economics and classifies them by what a solver must discover. The FinLean language makes information, payment dates and trading constraints explicit in Lean. FinLean-Agent selects tests that distinguish a proposed rule from competing explanations. Lean checks a proof of the rule or a counterexample that guides its revision. In a market with quadratic utility, we derive the minimum number of holdings needed to resolve the price question. The agent recovers the rule within a supplied grammar, yet we show that any finite sample admits a rival that fails in a larger market. In a separate experiment using calculations from FinQA, a dataset of financial report questions, the agent matches a greedy policy's accuracy while asking fewer questions under the same budget.

</details>

## Robotics and embodied AI

### [Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model](https://arxiv.org/abs/2612.37544)
*Ciem Cornelissen, David Vander Mijnsbrugge, Pieter Simoens* · `cs.RO` · arXiv:2612.37544v1 · relevance 0.18

- **In one sentence**: World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way. Existing methods answer both by training additional models. We show that two components suffice. A diffusion planner, trained on observations without actions, proposes several paths to the goal, and a frozen world model turns them into actions through standard model predictive control. Combining the two is not trivial: the planner does not know the dynamics, and the actions can move the learned state in only a few directions at a time. We address this with two signals computed while acting. How much the planner's paths disagree tells the controller which parts of a path to follow closely. The world model tells which part of the gap to the path the actions can close within their limits, which sets how far ahead to aim and which path the system is on. On four simulated tasks with goals a full demonstration away and a DROID 3D robotic manipulation benchmark in Isaac Lab, the method reaches the highest average success, recovers from mid-episode perturbations, gains further from a better world model, and runs faster than searching over actions.

</details>

### [DexDual: Coordination-Aware and Contact-Guided Action Generation for High-DoF Bimanual Dexterous Manipulation](https://arxiv.org/abs/2612.36161)
*Di Wu, Hongqing Liu, Jiahao Zhu et al.* · `cs.RO` · arXiv:2612.36161v1 · relevance 0.15

- **In one sentence**: Existing methods typically treat both hands' multi-joint actions as a unified whole, without explicitly modeling dynamic inter-hand coordination or intra-hand finger-object contact, limiting adaptation to changing global coordination and local physical-interaction demands. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Existing methods typically treat both hands' multi-joint actions as a unified whole, without explicitly modeling dynamic inter-hand coordination or intra-hand finger-object contact, limiting adaptation to changing global coordination and local physical-interaction demands. To address this issue, we propose DexDual, an action-generation framework for high-DoF bimanual dexterous manipulation. First, we propose Bimanual Collaboration Pattern Embedding, which maps bimanual coordination patterns to action-token embeddings to explicitly model dynamic functional coordination between the two hands. Second, we propose a contact-guided action-dimension-adaptive generation mechanism that uses predicted future per-finger contact probabilities to dynamically adjust the Flow Matching loss weights of the corresponding finger joints. In addition, we design a contact-prediction-guided asynchronous Flow Matching mechanism that assigns local denoising clocks to different action dimensions according to per-frame, per-finger contact probabilities, thereby prioritizing the denoising of action dimensions associated with critical physical interactions. Across the five bimanual tasks in DexJoCo, DexDual achieves average success rates of 56.67% and 41.73% under object- and full-randomization settings, respectively, exceeding $\pi_{0.5}$ by 24.77 and 23.43 percentage points. It also achieves favorable closed-loop performance on selected bimanual tasks in DexJoCo-X and Bench2Dex and is validated on two real-robot bimanual dexterous manipulation tasks.

</details>

## Security and cryptography

### [Can You Track Your Post-Quantum Migration? Lessons from a Ground-Truth Testbed for PQC Readiness Tools](https://arxiv.org/abs/2612.35590)
*Ferhat Ozgur Catak, Murat Kuzlu* · `cs.CR` · arXiv:2612.35590v1 · relevance 0.17

- **In one sentence**: In recent years, organizations have widely used assessment tools and cryptographic inventories to track their migration to post-quantum cryptography (PQC). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In recent years, organizations have widely used assessment tools and cryptographic inventories to track their migration to post-quantum cryptography (PQC). This study aims to investigate and evaluate well-known assessment tools on an open testbed of 16 TLS, SSH, and MQTT server configurations with 108 predefined properties. It also measured the default key exchange of client applications along with merged network, certificate, and source-code scans into a Cryptography Bill of Materials (CBOM). Results indicated that several tools did not report supported post-quantum groups, especially on servers with NIST-curve hybrid groups, pure ML-KEM groups, or an ML-DSA certificate. While 13 of the 16 services support post-quantum key exchange, no post-quantum algorithms were identified among the 66 algorithm entries in the combined inventory of 112 assets. This suggests that organizations relying only on assessment reports or cryptographic inventories may underestimate their progress toward post-quantum migration. This study also discusses the implications for network operators and makes the testbed along with the experimental results publicly available.

</details>

### [S3C2 Summit 2026-02: Industry Secure Supply Chain Summit](https://arxiv.org/abs/2612.37007)
*Ranindya Paramitha, Michel Cukier, William Enck et al.* · `cs.CR` · arXiv:2612.37007v1 · relevance 0.12

- **In one sentence**: The software supply chain enables practitioners to engineer scalable software systems, yet it also presents attack vectors. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The software supply chain enables practitioners to engineer scalable software systems, yet it also presents attack vectors. The recent rise of Artificial Intelligence (AI) and Large Language Models (LLMs) has brought benefits for securing the software supply chain, but also poses security risks. At the same time, software supply chain attacks are not only becoming more frequent but also more sophisticated. These opportunities and challenges encouraged efforts to strengthen software supply chain security by both the software industry and the U.S. government. Various practices and initiatives have been implemented to address the rapidly evolving software supply chain landscape. To foster collaborations and facilitate a focused discussion among industry practitioners on software supply chain security, three researchers from the NSF-backed Secure Software Supply Chain Center (S3C2) organized an Industry Secure Software Supply Chain Summit on February 12th, 2026. This Summit focused on six major topics in software supply chain security: malicious commits, LLMs and the software supply chain, end-of-life/deprecated/unmaintained/abandoned components, vulnerable dependencies, build infrastructure, and culture. This report summarizes the main ongoing themes that build on previous summits and highlights the new ideas/themes that have emerged in this particular Summit.

</details>

## Algorithms and complexity

### [On Throughput with a Span Budget](https://arxiv.org/abs/2612.36657)
*Adrian Calinescu, Gruia Calinescu* · `cs.DS` · arXiv:2612.36657v1 · relevance 0.14

- **In one sentence**: We consider two variants of the following scheduling maximization problem. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We consider two variants of the following scheduling maximization problem. The input consists of a set J of jobs and a budget K. Each job j in J is defined by its release time deadline, processing time, and a weight (which we call gain). We have access to one machine that can process an unlimited number of jobs in parallel, but it can only be turned on for at most K units of time (the so-called span, or active time, or busy time is bounded by K). The objective is to select at most K units of time to maximize the total gain of the jobs that can be scheduled during the selected time slots, the so-called throughput. In the first variant, the jobs must be scheduled without preemption. We observe that this problem is NP-hard obtain pseudopolynomial algorithms and a fully polynomial-time approximation scheme (FPTAS). In the second variant, preemption is allowed for free at integer time slot boundaries. Previous results consist of a Strong NP-hardness proof and an Omega(1/log K) approximation algorithm. We provide APX-hardness and a constant-factor approximation algorithm with running time polynomial in nK.

</details>

### [Fine-Grained Complexity of Finding Collinear Points and Arithmetic Progressions](https://arxiv.org/abs/2612.35694)
*Sayan Dutta, Adam Polak, Jonas Schmidt* · `cs.DS` · arXiv:2612.35694v1 · relevance 0.14

- **In one sentence**: For every $k \geq 3$, one can decide in time $O(n^2)$ whether $n$ given points in the plane contain $k$ that are collinear. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

For every $k \geq 3$, one can decide in time $O(n^2)$ whether $n$ given points in the plane contain $k$ that are collinear. For $k=3$, the seminal reduction from the 3SUM problem by Gajentaan and Overmars gives a conditional lower bound. Since the recent truly subquadratic, $O(n^{1.998})$-time algorithm for 3SUM, this lower bound is no longer tight, but it still gives us some understanding of the complexity of the problem. For $k \geq 4$ we have no such understanding: to our best knowledge, the true complexity of finding four collinear points can be anything between $\Theta(n)$ and $\Theta(n^2)$, and there are no natural barriers; moreover, it can be the case that finding, say, five collinear points is easier than finding four, but the opposite can also be true. Another problem with a similar complexity landscape is that of deciding whether a given set of $n$ integers contains an arithmetic progression of length $k$. For $k=3$ this problem is equivalent to 3SUM, but for every $k \geq 4$ we have only an $O(n^2)$-time algorithm and no conditional lower bounds. In this paper we explain this apparent similarity between the two problems with a fine-grained reduction. We show that, for every $k \geq 3$, if $k$ collinear points can be detected in time $T(n)$ then an arithmetic progression of length $k$ can be detected in time $T(n)\cdot n^{o(1)}$. Our second result is a truly subquadratic time algorithm for finding three collinear points that works for integer coordinates bounded by $n^c$ for any $c < 3/2$. Our algorithm uses as a black box the subquadratic 3SUM algorithm, and can be seen as a fine-grained reduction in the opposite direction to Gajentaan-Overmars, albeit only in a restricted parameter regime. To prove our result, we develop a new structure-vs-randomness approach that relies on the Bombieri-Pila bound on the number of integer zeros of algebraic curves.

</details>

## Programming languages and formal methods

### [Submodel Enumeration of Kripke Structures in Modal Logic](https://arxiv.org/abs/2612.37070)
*Nicolas Fr\"ohlich, Arne Meier* · `cs.LO` · arXiv:2612.37070v1 · relevance 0.11

- **In one sentence**: Enumeration complexity (Johnson et al. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Enumeration complexity (Johnson et al. 1988) is about finding algorithms that produce all solutions to a given problem. Moreover, one strives for a stream of solutions that should be as uniform as possible without much waiting time in between two output solutions and avoiding duplicates. In this paper, we study the problem of model checking in modal logic from this point of view. We consider a particular submodel satisfaction relation that keeps the reference to the transition relation of the original model. Then, we distinguish between enumerating subtrees and subgraphs of Kripke structures that satisfy a modal logic formula. We devise enumeration algorithms for both problems that sort them into the class DelayP.

</details>

### [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731)
*Zhiyang Chen, Fan Long, Zhendong Su* · `cs.PL` · arXiv:2612.37731v1 · relevance 0.09

- **In one sentence**: LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically while CPU execution remains an essential physical check whose feedback is sparse, delayed, and noisy with undefined behavior. We formulate this two-level orchestration problem and present FARM, a decoupled compiler-testing framework combining soft-doubling Thompson Sampling, validity-gated scheduling, event-triggered builder callbacks, and four-level lazy online deduplication. Across 28 paired dual-rater GCC runs, decoupled short-context execution consistently cuts per-run LLM cost by 42%-47% compared to standalone Claude Code. In our 16-run end-to-end comparison, 2-worker FARM leads every arm under exact single-commit bisection in mean yield, cross-run bug union, and cost per valid bug (\$2.84 vs. \$13.16 for standalone Claude Code), though small-sample variance remains wide. Across our project, our agents filed 218 real-world bug reports (156 confirmed, 68 fixed), including 107 GCC wrong-code reports (87 confirmed, 36 fixed), 71 LLVM reports (44 confirmed, 15 fixed), and 40 reports across Solidity compilers, SMT solvers, and the formally verified C compiler CompCert (2 fixed).

</details>

## Systems and networking

### [Conformal Packet Delay Budget Estimation for TSN-5G Networks](https://arxiv.org/abs/2612.37468)
*Gourav Prateek Sharma* · `cs.NI` · arXiv:2612.37468v1 · relevance 0.07

- **In one sentence**: Integrating 5G into Time-Sensitive Networking (TSN) requires the wireless network to expose a packet delay budget (PDB) for TSN schedule computation. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Integrating 5G into Time-Sensitive Networking (TSN) requires the wireless network to expose a packet delay budget (PDB) for TSN schedule computation. A static PDB either over-provisions the schedule or fails to stay reliable as wireless conditions change. We formulate PDB estimation for a mobile TSN-5G endpoint as an epoch-updated quantile estimation problem and propose a conformal prediction based estimator. We show that a condition-agnostic conformal estimator provides only marginal coverage and under-covers after the channel condition changes, and propose a localized variant that conditions its calibration window on the operating condition to restore per-condition coverage. On a 5G delay trace from a simulated warehouse scenario, the localized estimator is the only method meeting the 99.9\% target in every operating condition, while also achieving a lower average delay budget than static allocation.

</details>

### [RTA-SMA: Harnessing Ray Tracing Accelerators for Learned Speculative Memory Access in GPUs](https://arxiv.org/abs/2612.35546)
*Xinjin Gao, Wei Chen, Sen Yang et al.* · `cs.AR` · arXiv:2612.35546v1 · relevance 0.06

- **In one sentence**: GPU applications can be limited by memory accesses while leaving substantial bandwidth unused, because the requests that could use this bandwidth are exposed too late. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

GPU applications can be limited by memory accesses while leaving substantial bandwidth unused, because the requests that could use this bandwidth are exposed too late. Idle ray tracing accelerators (RTAs) offer the concurrency to issue such requests earlier. However, exploiting this capacity is challenging. Traversal-oriented RTA reuse relies on an explicitly supplied structure that determines what to access and how to proceed, whereas speculative application accesses have no such input. Our key insight is that the execution structure an RTA needs can be constructed online from demand accesses. Learned successor rules describe likely future accesses, while per-stream contexts track progress. Together, they provide executable memory work without an application-defined traversal structure. We present RTA-SMA, an architecture that learns these rules and combines them with progression contexts to drive concurrent speculative memory streams on idle RTAs. RTA-SMA reuses RTA state storage and asynchronous execution resources, with event-driven control advancing requests ahead of shader execution while keeping speculative work subordinate to demand traffic. Useful requests thus reach the memory system before demand execution exposes them, using otherwise idle bandwidth and reducing demand stalls. Across 20 workloads, RTA-SMA achieves a 1.46x geometric-mean speedup over the baseline GPU without RTA-SMA, with 0.8% additional modeled RTA area.

</details>

## Human-computer interaction

### [When Cognitive Behavioural Therapy Becomes Interaction: A Scoping Review of CBT-based interactive systems](https://arxiv.org/abs/2612.36533)
*Dongyijie Primo Pan, Mandi Yang, Rui Yu et al.* · `cs.HC` · arXiv:2612.36533v1 · relevance 0.12

- **In one sentence**: Cognitive behavioural therapy (CBT) helps patients adjust potentially distorted thinking and learn coping skills to reduce symptoms and support physical and mental recovery. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Cognitive behavioural therapy (CBT) helps patients adjust potentially distorted thinking and learn coping skills to reduce symptoms and support physical and mental recovery. We conducted a scoping review of 234 reports across human-computer interaction, psychology, and clinical research, identified through six databases searched in July 2026. We identified most commonly used CBT practices and contribute five interaction configurations to describe how systems support CBT practices through: guided progression, dialogic reflection, embodied rehearsal, human-mediated bridges, and situated practice. We translate CBT practices into a language of user actions, system responses, and human responsibilities and provide examples to show how evaluations of a whole programme can leave the contribution of individual interactions unresolved. Finally we provide discussion to guide HCI researchers in future design and evaluation of CBT interactive systems.

</details>

### [BioSET: Interactive Visual Analysis of Biomarker Co-localization in Large Multi-Volume Tissue Data](https://arxiv.org/abs/2612.35829)
*Chahat Kalsi, Hossein Fathollahian, Luca Reichmann et al.* · `cs.HC` · arXiv:2612.35829v1 · relevance 0.09

- **In one sentence**: We present BioSET, a set-based visual analytics approach for exploring and analyzing terabyte-scale biological multi-volume tissue data at cellular resolution. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We present BioSET, a set-based visual analytics approach for exploring and analyzing terabyte-scale biological multi-volume tissue data at cellular resolution. Advances in 3D immunofluorescence microscopy enable detailed observation of protein biomarkers that reflect cellular functions. Regions where these biomarkers co-localize can reveal cellular interactions and mechanisms underlying diseases such as cancer. BioSET enables the analysis of these co-localizations through visual guidance methods integrated with scalable, interactive multi-volume visualization. Our workflow quantifies intersections of biomarkers across spatial scales, from direct overlap to broader neighborhoods, and presents them through two complementary approaches: UpSet plots summarize marker expressions and co-localizing marker sets, while spatial visual cues embedded in the volume guide users to the corresponding regions of interest (ROIs). A user-steered lens can display optimal viewing angles of an ROI, maximizing co-localization clarity. To enrich these regions with semantic context and assist users in interpretation, BioSET queries vision-language models (VLMs) that evaluate the scene to generate two forms of textual output: labels rendered directly into the volume, and reports for bookmarked ROIs. We validate our approach through hands-on user studies that evaluate the guidance functionality, case studies with domain experts on cancerous tissues, biological validation through comparison with published findings and a VLM ablation study.

</details>

## Information theory

### [Sum-Rate of Two-Terminal Source Coding with Doubly Symmetric Binary Sources and Equal Hamming Distortion](https://arxiv.org/abs/2612.36420)
*Jun Chen, Haoyu Sun, Yinfei Xu* · `cs.IT` · arXiv:2612.36420v1 · relevance 0.07

- **In one sentence**: We study the minimum sum-rate for two-terminal source coding of a memoryless doubly symmetric binary source under equal Hamming distortion constraints. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study the minimum sum-rate for two-terminal source coding of a memoryless doubly symmetric binary source under equal Hamming distortion constraints. We derive an upper bound by time-sharing between two Berger-Tung coding constructions. In the binary symmetric channel (BSC) construction, both encoders use binary symmetric test channels with independent noises. In the one-encoder construction, only one encoder describes its source and the decoder uses that description for both reconstructions. For the lower bound, we specialize the Wagner-Anantharam sum-rate inequality to a one-parameter family of remote sources. For fixed remote-source and reference-measure parameters and a fixed supporting slope, we reduce the optimization over all local test channels and reconstruction functions to two scalar maximizations. We establish necessary and sufficient conditions for the two bounds to coincide, with one condition corresponding to each achievable construction. The BSC condition determines the operational sum rate for all sufficiently small distortions at each fixed crossover probability $0<p<1/2$, and for every distortion if $p\geq 1/3$. The one-encoder condition determines the operational sum rate for $p<(9-\sqrt{33})/12$ and distortions sufficiently close to $1/2$. When both conditions fail, we prove a strict gap between the stated bounds. The operational sum rate in that region remains open.

</details>

### [Achieving Optimal Age of Information in Discontinuous Reception Devices](https://arxiv.org/abs/2612.37621)
*Hung-Chun Lin, Kuang-Hsun Lin, Hung-Yu Wei* · `cs.NI` · arXiv:2612.37621v1 · relevance 0.06

- **In one sentence**: The variety of low latency applications in 6G makes the issue of maintaining data freshness increasingly important. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The variety of low latency applications in 6G makes the issue of maintaining data freshness increasingly important. However, due to battery life limitations, User Equipment (UE) should also apply power-saving procedures, such as Discontinuous Reception (DRX), which may result in additional latency. Therefore, this paper aims to study the relationship between data freshness and power-saving performance. To capture the information freshness, we use Age of Information (AoI) as the performance metric. To the best of our knowledge, unlike previous studies that primarily focus on the trade-off between power saving and delay, this is the first study to consider the impact of DRX on the Age of Information (AoI). We have derived the closed-form solutions for both the peak-average AoI (PAoI) and time-average AoI (TAoI) under the DRX mechanism, along with their respective parameter adjustment strategies. Based on our simulation validation, these proposed strategies enable the UE to maintain the average AoI close to the theoretical lower bound while simultaneously achieving high power-saving efficiency. This positions our approach at the forefront of balancing information freshness and energy conservation in mobile and IoT networks.

</details>

## High-energy theory and gravity

### [Massive scattering amplitudes from Carroll CFT](https://arxiv.org/abs/2612.35754)
*Sudipta Dutta* · `hep-th` · arXiv:2612.35754v1 · relevance 0.24

- **In one sentence**: We study massive scattering amplitudes in the framework of Carrollian holography in three-dimensional Minkowski spacetime. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We study massive scattering amplitudes in the framework of Carrollian holography in three-dimensional Minkowski spacetime. Using a complex parametrisation of the momentum shell, we construct Carrollian primary operators associated with massive spinning particles and establish how their scaling dimensions and boost charges are determined by the mass and helicity of the corresponding bulk particles. We develop a prescription for expressing scattering amplitudes as Carrollian correlation functions and illustrate it through three-point amplitudes involving scalars, Maxwell--Chern--Simons gauge bosons and gravitons in topologically massive gravity. We further consider four-point scalar amplitudes mediated by scalar and spin-one exchange, demonstrating how the bulk dynamics are encoded in functions of Carrollian cross-ratios. These results provide a unified framework for describing massive and massless scattering in terms of Carrollian correlators at null infinity.

</details>

### [Landscape of Advanced Quantum Field Theory](https://arxiv.org/abs/2612.36426)
*Boris Latosh* · `hep-th` · arXiv:2612.36426v1 · relevance 0.20

- **In one sentence**: We review how quantum field theory connects the classification of relativistic particles to predictions for their interactions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We review how quantum field theory connects the classification of relativistic particles to predictions for their interactions. Poincar\'e symmetry characterises one-particle states independently of the fields chosen to describe them. Colombeau generalised functions provide a setting for multiplying embedded distributions, and perturbative examples show how local subtractions yield renormalised distributions while leaving finite couplings to be fixed. Effective field theory and renormalisation-group flow place renormalisable and non-renormalisable models in a common theory space, where power counting explains why finitely many inputs suffice at a given order in the low-energy expansion. For both massive and massless particles, spinor-helicity variables make the symmetry constraints on scattering explicit, while locality and factorisation relate amplitudes to lower-point interactions. We apply these ideas to gravity, where quantum field theory gives controlled predictions for low-energy graviton scattering. Quadratic gravity and string theory illustrate what further information a predictive ultraviolet description must supply about the physical spectrum and its interactions.

</details>

## Statistical physics

### [A stochastic refrigerator at the human scale](https://arxiv.org/abs/2612.36714)
*Lagoin Marc, Naert Antoine, G\'eminard Jean-Christophe* · `cond-mat.stat-mech` · arXiv:2612.36714v1 · relevance 0.19

- **In one sentence**: We report the experimental realization of a stochastic refrigerator that provides direct access to thermodynamic fluctuations far from the thermodynamic limit. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We report the experimental realization of a stochastic refrigerator that provides direct access to thermodynamic fluctuations far from the thermodynamic limit. The working fluid is reduced to a single Brownian degree of freedom successively coupled to two thermal baths, while an electronic circuit imposes the refrigeration cycles through controlled transformations, analogous to expansions and compressions. As a result, the exchanged heat, supplied work, and cycle efficiency fluctuate strongly from one realization to the next and can be measured directly over thousands of cycles. We show that a statistical-thermodynamic description accounting for the non-Gaussian energy fluctuations of the nonequilibrium reservoirs quantitatively reproduces both the average performance of the refrigerator and the full probability distributions of its stochastic thermodynamic observables.

</details>

### [Counting Fixed Points in Partially Symmetric Randomly Coupled Dynamics: A Replica Approach](https://arxiv.org/abs/2612.36818)
*Shuta Takeuchi, Takashi Takahashi, Yoshiyuki Kabashima* · `cond-mat.dis-nn` · arXiv:2612.36818v1 · relevance 0.16

- **In one sentence**: We count all and stable fixed points in random recurrent neural networks characterized by coupling strength and correlations between reciprocal couplings. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We count all and stable fixed points in random recurrent neural networks characterized by coupling strength and correlations between reciprocal couplings. Assuming self-averaging of the Jacobian log-determinant, we combine the Kac-Rice formula and the replica method to derive the growth exponent of the mean fixed-point count. For nonnegative correlations, we count stable fixed points by fixing the Jacobian spectral edge; for negative correlations, a conditional bound excludes their exponential growth. Fixed points can be exponentially numerous even when stable ones are not.

</details>

## Condensed matter

### [Only Time Can Tell: Zero-Frequency vs. Equal-Time Magnetic Correlations in the Triangular Lattice Fermi-Hubbard model and Cold Atoms Simulators](https://arxiv.org/abs/2612.37406)
*M. O. Malcolms, Dominik Kiese, Henri Menke et al.* · `cond-mat.str-el` · arXiv:2612.37406v1 · relevance 0.16

- **In one sentence**: Ultracold atoms in optical lattices offer a controlled platform to simulate quantum many-body systems. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Ultracold atoms in optical lattices offer a controlled platform to simulate quantum many-body systems. Recent experiments have investigated the interplay of geometric frustration and itinerant magnetism in triangular Fermi-Hubbard models, uncovering ferromagnetic correlations driven by particle doping, even under conditions deviating from the Nagaoka limit. In this work, we study the doped triangular lattice Hubbard model using a suite of advanced numerical methods, including (cluster) dynamical mean-field theory, the dynamical vertex approximation, and numerically exact diagrammatic Monte Carlo simulations. We compute the evolution of real-space spin correlations upon particle doping, demonstrating the onset of nearest-neighbor ferromagnetic correlations and showing quantitative agreement with the experiment. Further, we point out that the physics revealed by the actual zero-frequency response can differ substantially from an analysis based on equal-time correlations. This motivates further experiments on ultracold atoms with two-photon spin-sensitive Bragg spectroscopy to determine the nature of magnetic ordering tendencies.

</details>

### [Valley-balanced reentrant integer quantum Hall effect in bilayer graphene](https://arxiv.org/abs/2612.36667)
*Gibril Aissani, Eric Anderson, Aifei Zhang et al.* · `cond-mat.mes-hall` · arXiv:2612.36667v1 · relevance 0.15

- **In one sentence**: Electron solids in partially filled Landau levels compete with fractional quantum Hall liquids, and internal degrees of freedom such as layer or valley can change how they form. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Electron solids in partially filled Landau levels compete with fractional quantum Hall liquids, and internal degrees of freedom such as layer or valley can change how they form. In Bernal bilayer graphene, the valley index of electrons in the zero energy Landau level largely determines the layer they occupy, so that a displacement field continuously tunes the valley balance. Here we report a reentrant integer quantum Hall state in ultra-clean bilayer graphene, where the nu=-2 plateau reappears inside a partially filled sub-Landau level, consistent with an electron solid. This state forms only near the crossing of two specific sub-Landau levels of opposite valleys. It survives within a displacement field window several times smaller than the field driving the nearby orbital transitions, yet an order of magnitude wider than the valley transition of the surrounding liquid. Its boundary in filling factor, displacement field and temperature follows an elliptic form. This form is captured by a phenomenological Ginzburg-Landau model in which charge order competes with valley polarization, and which predicts a reduced valley polarizability of the solid. As the magnetic field increases, the state shifts toward half filling of the sub-Landau level while its onset temperature barely changes. Our results establish valley balance as an in situ control parameter for the competition between electron solids and fractional quantum Hall liquids.

</details>

## Particle physics

### [Bremsstrahlung Flashes from Captured Protons as a Probe of Compact Dark Stars](https://arxiv.org/abs/2612.36776)
*Sourav Gope, Tirtha Sankar Ray* · `hep-ph` · arXiv:2612.36776v1 · relevance 0.21

- **In one sentence**: Dissipative, self-interacting dark matter can collapse into compact dark stars, containing an extremely hot stellar core. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Dissipative, self-interacting dark matter can collapse into compact dark stars, containing an extremely hot stellar core. We study the diffuse X-ray and $\gamma$-ray emission from a cosmological population of dark stars, in which captured ambient protons are heated in the core and produce a bremsstrahlung flash. This emission competes with the loss of dark matter from the stellar envelope, which we treat as a parametrized, conduction-limited heat loss. The resulting constraints on the fraction of dark matter confined within compact dark stars are competitive with microlensing limits. For a dark matter mass of 100 MeV, we find this fraction is constrained to be below $3\times10^{-5}$ from diffuse X-ray and soft $\gamma$-ray measurements at HEAO-1, Swift/BAT, SMM and COMPTEL.

</details>

### [One-loop scotogenic models with a $\mathbb{Z}_N$ symmetry](https://arxiv.org/abs/2612.37160)
*Carlos E. Yaguna, \'Oscar Zapata* · `hep-ph` · arXiv:2612.37160v1 · relevance 0.19

- **In one sentence**: Neutrino masses and dark matter are two of the clearest indications of physics beyond the Standard Model. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Neutrino masses and dark matter are two of the clearest indications of physics beyond the Standard Model. Scotogenic models account for both: neutrino masses are generated radiatively by new particles that are charged under a symmetry, which also stabilizes the dark matter. We classify one-loop scotogenic models for Majorana neutrino masses in which this symmetry is an unbroken $\Z{N}$, with $3\le N\le8$, instead of the usual $\Z2$, and the new fields are up to five $SU(2)$ singlets and doublets. We find 378 field contents with viable dark matter; with one copy of each field, 212 of them give at least two massive neutrinos. Unlike a $\Z2$, a $\Z{N}$ allows neutrino masses to arise from loops with Dirac fermions, in which the $\Z{N}$ charge flows unbroken around the loop. For odd $N$ this is the only possibility, and with one copy of each field it leaves the lightest neutrino massless at one loop. The dark sector displays features that a single $\Z2$ does not allow: in most models the dark matter necessarily contains a particle that does not take part in neutrino masses, many models have semi-annihilations that produce a monochromatic neutrino, and up to four dark matter particles can be stable. We give benchmark models for each $N$ and the complete catalog, with the main features of each model, also as an interactive file. To our knowledge, most of these models have not been studied before, so the catalog provides a starting point for exploring new scenarios that link neutrino masses and dark matter.

</details>

## Nuclear physics

### [Melting of Deuteron and Antideuteron in Hot Hadronic Matter](https://arxiv.org/abs/2612.37108)
*Zhanduo Tang, Li-Yuan Zhang, Kai-Jia Sun et al.* · `nucl-th` · arXiv:2612.37108v1 · relevance 0.16

- **In one sentence**: Whether deuterons and antideuterons, with a binding energy of merely $2.22\,\mathrm{MeV}$, can emerge from a hot hadronic medium with temperatures at the order of $T\sim 100~\mathrm{MeV}$, constitutes a long-standing puzzle in high-energy nuclear collisions. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Whether deuterons and antideuterons, with a binding energy of merely $2.22\,\mathrm{MeV}$, can emerge from a hot hadronic medium with temperatures at the order of $T\sim 100~\mathrm{MeV}$, constitutes a long-standing puzzle in high-energy nuclear collisions. Here, we provide a microscopic resolution to this puzzle by investigating the in-medium properties of the deuteron with an analytical continuation of the thermodynamic nucleon-nucleon $T$-matrix into the complex energy plane. By tracking the deuteron pole in the complex energy plane, we determine the deuteron melting boundary across the plane of temperature and baryon chemical potential ($\mu_B$) and find that it is close to the chemical freeze-out line from heavy-ion collisions. At $\mu_B=0$, the (anti-)deuteron persists as a broad resonance beyond the temperature at which its binding energy vanishes and melts only at about $T=135~\mathrm{MeV}$, which is much larger than its vacuum binding energy but below the chiral crossover temperature from lattice quantum chromodynamics (LQCD). For large $\mu_B$, the deuteron dissolves more readily due to Pauli blocking. Our results provide a basis for incorporating deuteron dissolution and regeneration into dynamical descriptions of heavy-ion collisions and are particularly useful for understanding and modeling the production of light (anti-)nuclei and other more exotic states.

</details>

### [Measuring dense nuclear matter parameters with supernova gravitational waves](https://arxiv.org/abs/2612.36234)
*Y. S. Abylkairov, A. Akhmetali, P. Cerd\'a-Dur\'an et al.* · `astro-ph.HE` · arXiv:2612.36234v1 · relevance 0.12

- **In one sentence**: The equation of state of hot, dense nuclear matter remains poorly constrained. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The equation of state of hot, dense nuclear matter remains poorly constrained. We present the first Bayesian inference of individual nuclear matter parameters from the core-bounce gravitational-wave signals of rapidly rotating core-collapse supernovae, using 2135 simulations with 97 parametrized equations of state and real LIGO--Virgo noise. For a Galactic event, the nucleon effective mass and the symmetry energy are constrained out to $\sim$10 kpc, while the slope and curvature of the symmetry energy require nearby events. These results establish Galactic CCSNe as a probe of dense matter.

</details>

## Quantum information and computing

### [Fast Quantum Algorithms for Collision Finding Require Exponential Memory](https://arxiv.org/abs/2612.37740)
*Matthew Ding, Fangqi Dong, Qipeng Liu et al.* · `quant-ph` · arXiv:2612.37740v1 · relevance 0.18

- **In one sentence**: We prove that any quantum algorithm making \(T\) queries to a uniformly random function \(H:[N]\to[N]\) and using \(S\) qubits of workspace finds a collision with probability at most \(O(T^{5/2}S/N)\). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We prove that any quantum algorithm making \(T\) queries to a uniformly random function \(H:[N]\to[N]\) and using \(S\) qubits of workspace finds a collision with probability at most \(O(T^{5/2}S/N)\). From a standard reduction, this also gives a quantum time-space lower bound of \(T^{5/2}S=\Omega(M^2)\) for solving element distinctness with constant probability on functions $f:[M]\rightarrow[M^2]$. Our work gives the first improvements in the space-bounded setting over the query-only lower bounds of $T=\Omega(N^{1/3})$ and $T=\Omega(M^{2/3})$, respectively, and the first time-space lower bounds against general quantum attacks for a natural short-output problem.

</details>

### [Reducing Measurement Overhead for Near-Term Quantum Error Correction Demonstrations](https://arxiv.org/abs/2612.36532)
*Pei-Hao Liou, Hsin-Yu Yao, Ching-Yi Lai* · `quant-ph` · arXiv:2612.36532v1 · relevance 0.15

- **In one sentence**: Repeated syndrome measurements are essential to fault-tolerant quantum error correction (QEC). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Repeated syndrome measurements are essential to fault-tolerant quantum error correction (QEC). However, the relatively long measurement durations on superconducting processors can lead to additional error accumulation on data qubits. This motivates the investigation of simplified QEC circuits that retain repeated parity-check interactions while omitting intermediate measurements and resets. Under matched local Pauli noise, we show that this circuit reduction preserves the terminal data-error distribution and spatial fault-correction radius. For repetition codes, we derive exact logical error probabilities and demonstrate that terminal decoding can outperform optimal decoding with intermediate syndrome records when measurement-induced idle errors are sufficiently large. The circuit reduction also extends to individual Pauli sectors of CSS codes. To facilitate QEC experiments on cloud quantum processors, we develop a QPU--HPC hybrid execution framework and a layout optimization algorithm that combines device calibration data with a geometric penalty to avoid densely folded qubit chains. Experiments on the Rigetti Cepheus-1-108Q processor with a distance-nine repetition code achieve a terminal logical bit-flip error rate of approximately $10^{-5}$ after executing 144 controlled-Z gates on 17 physical qubits. Our results provide a methodology for near-term QEC demonstrations with reduced measurement overhead while preserving selected error-correction properties.

</details>

## Optics and atomic physics

### [An exact analytic solution for the 3D target problem of a two-mirror laser scanner](https://arxiv.org/abs/2612.35783)
*Rudi Penne, Ivan De Boi, Steve Vanlanduit* · `physics.optics` · arXiv:2612.35783v1 · relevance 0.13

- **In one sentence**: We investigate the 3D target problem for a two-mirror galvanometric laser scanner (2M-GLS), where the target is a given spatial point and where we aim to find a pair of mirror angles that deflect the laser such that it hits the target. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We investigate the 3D target problem for a two-mirror galvanometric laser scanner (2M-GLS), where the target is a given spatial point and where we aim to find a pair of mirror angles that deflect the laser such that it hits the target. We assume no knowledge about the specific geometry of the 2M-GLS, but we assume that we can measure the outgoing lasers. Our main contribution is an exact analytic solution of the target problem from a minimal given set of five outgoing lasers, assuming that three of them are generated by the same first mirror angle, and that three of them share the same second mirror angle. Our solution requires solving a quartic equation, which can be analytically solved in a closed form. In addition, we extend our minimal solution to a practical and robust algorithm, which is validated by synthetic and real experiments.

</details>

### [Heralded Spontaneous Raman Spectroscopy](https://arxiv.org/abs/2612.37132)
*Andrew A. Voitiv, Hilton B. de Aguiar* · `physics.optics` · arXiv:2612.37132v1 · relevance 0.12

- **In one sentence**: Spontaneous Raman spectroscopy is a label-free and minimally-invasive modality of optical microscopy for the molecular fingerprinting and chemical analysis of materials. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Spontaneous Raman spectroscopy is a label-free and minimally-invasive modality of optical microscopy for the molecular fingerprinting and chemical analysis of materials. The strengths of spontaneous Raman are in its experimental simplicity and material non-intrusiveness, which also comes with weaknesses in low signal levels and susceptibility to parasitic background sources. Typically, coherent Raman effects and techniques are employed to overcome this signal limitation but at the cost of experimental complexity and, often, loss of chemical quantitation--the quantitative determination of relative chemical concentrations. In this work, we show how the intrinsic quantum correlations in spontaneous Raman scattering can be exploited to enhance the chemical and quantitative capabilities of Raman spectroscopy, using commercial single-photon detectors and common structured-light technologies. By heralding spectrally-resolved Stokes photons with their correlated antiStokes photons, originating from shared quanta of molecular vibrations under a single-beam laser excitation, we demonstrate chemical-specific and noise-suppressed spontaneous Raman spectroscopy. Our results establish these spontaneous Raman correlations as a promising resource for applications in robust chemical imaging and microspectroscopy.

</details>

## Fluids and plasma

### [The density spectrum does not trace the cascade in magnetized turbulence](https://arxiv.org/abs/2612.35610)
*Ish Kaul, James R. Beattie, S. Peng Oh* · `astro-ph.GA` · arXiv:2612.35610v1 · relevance 0.17

- **In one sentence**: The density spectrum of a turbulent plasma is widely used to infer how turbulence transfers energy across scales. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The density spectrum of a turbulent plasma is widely used to infer how turbulence transfers energy across scales. We derive density variance transfer functions and apply them to an exhaustive ensemble of 65 simulations of magnetic turbulence driven on large scales. Compression generates density fluctuations at every scale we probe, even in subsonic flows. At Mach 2--3, compression of existing fluctuations becomes dominant, explaining why density spectra flatten as the Mach number increases. Density spectra alone therefore cannot uniquely reveal where turbulence is driven or dissipated.

</details>

### [Dynamical Low-Rank Approximation of the Non-Linear Vlasov-Poisson-Fokker-Planck Equation for Weakly Collisional Plasmas](https://arxiv.org/abs/2612.36842)
*Omar Malik, Katharina Kormann* · `math.NA` · arXiv:2612.36842v1 · relevance 0.09

- **In one sentence**: High-dimensional problems have system sizes that increase exponentially with increasing resolution, such that resolutions in practical applications give rise to systems with exorbitant storage costs. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

High-dimensional problems have system sizes that increase exponentially with increasing resolution, such that resolutions in practical applications give rise to systems with exorbitant storage costs. An example of such a system is that of a collisional plasma described by the kinetic, non-linear Vlasov-Poisson-Fokker-Planck (VPFP) equation in the Rosenbluth form, where the phase space consists of position and velocity. Given $N_x$ and $N_v$ degrees of freedom along each of the $d_{\mathbf{x}}$ and $d_{\mathbf{v}}$ dimensions in position and velocity, respectively, the highest computational cost in solving the VPFP equation is due to evaluating the collision term, which is expressed as a convolution in velocity space, growing as $\mathcal{O}(N_x^{d_{\mathbf{x}}}N_v^{2d_{\mathbf{v}}})$ for a naive evaluation. We solve the 3D3V VPFP equation ($d_{\mathbf{x}} = d_{\mathbf{v}} = 3$) using dynamical low-rank approximation (DLRA), where the starting high-dimensional problem is projected into several lower-dimensional problems, the size of each of which is subject to the system rank $r$. These lower-dimensional problems can then be solved using standard methods. Several aspects are addressed to ensure the scalability of our method. For example, the Rosenbluth form of the collision term admits efficient evaluation via solving auxiliary Poisson equations in velocity space. Moreover, local basis functions are employed in velocity space, allowing for sparse tensor calculations, where the number of non-zero elements is a function of the parameter $k$. Our scheme reduces the computational bottleneck to $\mathcal{O}(N_v^{d_{\mathbf{v}}}(r^3 + k^{d_{\mathbf{v}}} r^2) + N_x^{d_{\mathbf{x}}} r^3)$, where $k,r \ll \min\{N_x^{d_{\mathbf{x}}},N_v^{d_{\mathbf{v}}}\}$, and can be applied to problems with general boundary conditions. We conclude with numerical experiments for benchmarks in plasma physics.

</details>

## Biological physics

### [Competition between propulsion and membrane adhesion in deformable active rings](https://arxiv.org/abs/2612.36735)
*Walas Silva-Oliveira, Vanessa Coelho-Santos, Marcos Gouveia et al.* · `cond-mat.soft` · arXiv:2612.36735v1 · relevance 0.10

- **In one sentence**: The motion of cells in crowded tissue depends on the force generated within each cell and on the mechanical interactions between neighbors. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The motion of cells in crowded tissue depends on the force generated within each cell and on the mechanical interactions between neighbors. We study this coupling in two-dimensional Langevin simulations of deformable rings containing self-propelled trimers. We compare their motion at matched contour area fractions to account for changes in the area enclosed by the rings. Adding membrane attraction while keeping a fixed short-range repulsion slows weakly driven rings, and the speed difference between adhesive and repulsive rings decreases at stronger propulsion. Crowding also narrows the rings and increases internal rod order. At fixed propulsion, the resultant active force increases in magnitude even as the displacement along the initial polarization falls. Our results show how internal propulsion modulates the mechanical effect of adhesion and how crowding changes the displacement produced by the active force.

</details>

### [Hydrodynamic simulations of swimming deformable cells by localized surface activity](https://arxiv.org/abs/2612.37042)
*Johannes Pichler, Jan Timo Bachmann, Andreas Z\"ottl* · `cond-mat.soft` · arXiv:2612.37042v1 · relevance 0.06

- **In one sentence**: Experiments have demonstrated that various eukaryotic cells, including immune cells, amoebae and fat body cells, can swim in viscous fluids while undergoing dynamic changes in cell shape. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Experiments have demonstrated that various eukaryotic cells, including immune cells, amoebae and fat body cells, can swim in viscous fluids while undergoing dynamic changes in cell shape. Here, we use a minimal model and coarse-grained hydrodynamic simulations to assess how locally induced non-reciprocal shape deformations generate cell swimming. Across a range of active surface-force strengths and frequencies, we find a universal, geometry-based scaling in which the swimming velocity increases quadratically with the resulting cell deformation amplitude. The resulting velocities are significant and comparable in order of magnitude to recent experimentally observed cell migration speeds in fluids. These findings suggest that non-reciprocal shape deformations could contribute to the motion of non-adhering cells swimming in viscous environments.

</details>

## Climate, atmosphere and Earth

### [Are thermals getting stronger? Insights from soaring data in a warming France](https://arxiv.org/abs/2612.36589)
*Cesar Hernandez-Aguayo, Michael Benzaquen* · `physics.flu-dyn` · arXiv:2612.36589v1 · relevance 0.07

- **In one sentence**: Paraglider pilots follow rising air; their flight logs record how it is changing. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Paraglider pilots follow rising air; their flight logs record how it is changing. We combine French competition data with ERA5 reanalysis to quantify changes in summer thermals over 2010--2025 and compare sites with contrasting regional warming rates. At faster-warming sites, mostly in the Alps, midday thermal ceilings rose by 25 m yr$^{-1}$, mean climb rates by 15 mm s$^{-1}$ yr$^{-1}$ and within-climb variability by 14 mm s$^{-1}$ yr$^{-1}$, consistent with higher, stronger and more turbulent thermals. At slower-warming sites, ceiling and variability trends were smaller, with no significant climb-rate trend. Within every terrain class, climb-rate trends were also steeper at faster-warming sites. Air dryness and boundary-layer depth track year-to-year thermal variations more closely than temperature alone, while adjusting separately for either variable or soil moisture accounts for roughly half of the ceiling and climb-rate trends, but only a quarter of the variability trend. Overall these findings reveal substantial changes in summer convection and establish soaring records as a valuable record of individual thermals in a warming climate.

</details>

### [CarboSAMY: An automated deep-learning workflow for characterizing carbonaceous particles in transmission electron microscopy images](https://arxiv.org/abs/2612.37530)
*Ethan T. Xiong (Department of Mechanical Engineering, University of British Columbia), Nishan Sapkota (Department of Mechanical Engineering et al.* · `physics.ao-ph` · arXiv:2612.37530v1 · relevance 0.06

- **In one sentence**: Transmission electron microscopy (TEM) images provide direct information on nanoparticle morphology, but quantitative analysis remains labor-intensive, with image segmentation being particularly challenging for heterogeneous particles and complex grid backgrounds. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Transmission electron microscopy (TEM) images provide direct information on nanoparticle morphology, but quantitative analysis remains labor-intensive, with image segmentation being particularly challenging for heterogeneous particles and complex grid backgrounds. Carbonaceous particles, displaying complex morphologies, often with low contrast on carbon substrates, are especially challenging. Recent advances in machine learning have opened new opportunities for automated image processing. Here, we present CarboSAMY, two-stage deep-learning technique combining You Only Look Once (YOLO) with the Segment Anything Model for Microscopy (${\mu}$SAM) to address these challenges in TEM image analysis. YOLO identifies particle-containing regions of interest and classifies objects (e.g., tar balls and aggregates), after which CarboSAM, a ${\mu}$SAM model fine-tuned for nanoparticle aggregates, generates binary segmentation masks. CarboSAMY is implemented at two levels, namely CarboSAMY-agg and CarboSAMY-pp. CarboSAMY-agg segments the images at the aggregate level with a mean intersection-over-union (IoU) score of ~93\% on carbon film grids and ~89\% on lacey carbon grids. CarboSAMY-pp segments individual primary particles with a mean bias of 11\% in primary particle diameter relative to manual measurements, compared to 40\% and 57\% for the CHT and SAGE, respectively. The novel 2-stages workflow appears to be adaptable to other nanoparticle systems with complex morphologies, such as welding fumes and metal oxide nanoparticles, with modest additional training data.

</details>

## Cosmology

### [Galactic constraints on dark matter forces](https://arxiv.org/abs/2612.35891)
*P. B. Barbosa, E. Boero, S. Landau et al.* · `hep-ph` · arXiv:2612.35891v1 · relevance 0.17

- **In one sentence**: Astrophysical tests of the stability of nature's dimensionless fundamental couplings, such as the fine-structure constant, $\alpha$, and the proton-to-electron mass ratio, $\mu$, are among the most sensitive tests of our standard particle cosmology paradigm, and of possible extensions thereof. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Astrophysical tests of the stability of nature's dimensionless fundamental couplings, such as the fine-structure constant, $\alpha$, and the proton-to-electron mass ratio, $\mu$, are among the most sensitive tests of our standard particle cosmology paradigm, and of possible extensions thereof. Here we rely on measurements of both couplings within our Galaxy to provide constraints on long range fifth forces which mainly couple to dark matter. We find that if only $\alpha$ data is used the current astrophysical constraints on the model's parameters are much weaker than local laboratory constraints, while if $\mu$ data is also used (under additional assumptions) the astrophysical constraints are significantly improved and become comparable to the laboratory ones. We also show how these constraints depend on the assumed dark matter profile,

</details>

### [Cosmological Implications of the Interacting Metastability in Emergent Dark Energy](https://arxiv.org/abs/2612.35744)
*Himanshu Chaudhary, Salvatore Capozziello, Dhruba Jyoti Gogoi et al.* · `gr-qc` · arXiv:2612.35744v1 · relevance 0.17

- **In one sentence**: The nature of dark energy remains one of the most fundamental open questions in modern cosmology. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The nature of dark energy remains one of the most fundamental open questions in modern cosmology. Among the proposed extensions of the standard cosmological model, interacting dark energy scenarios provide a physically motivated framework for exploring possible energy exchange within the dark sector and the dynamical evolution of cosmic acceleration. In this work, we present a comprehensive observational study of the Interacting Metastable Emergent Dark Energy (IMEDE) model using the Dark Energy Spectroscopic Instrument Data Release 2 (DESI DR2) baryon acoustic oscillation measurements, together with Planck PR4 CamSpec cosmic microwave background observations and three independent Type Ia supernova compilations: Pantheon$+$, DES-Dovekie, and Union3. We find that the IMEDE model provides a better fit than the standard $\Lambda$CDM cosmology for all dataset combinations, with Gaussian significances ranging from $2.37\sigma$ to $3.14\sigma$. Both information criteria (AIC and DIC) and Bayesian model comparison favour the IMEDE model over $\Lambda$CDM, even after accounting for the additional model parameters. The IMEDE model shows better agreement with several DESI DR2 BAO distance measurements, particularly in the intermediate redshift range $0.51\leq z\leq1.32$. The reconstructed dark energy equation of state shows a transition from a phantom phase to a quintessence phase, crossing the phantom divide at $z\simeq0.45$-$0.48$, characteristic of a Quintom-B dark energy scenario. Despite the statistical preference for the IMEDE model over $\Lambda$CDM, the $H_0$ tension remains unsolved. More importantly, the interaction parameter $Q$ remains consistent with zero within $1\sigma$ for all dataset combinations, indicating no statistical evidence for a non-zero dark-sector interaction ($Q\neq0$).

</details>

## Galaxies

### [A kink in the Orphan-Chenab stream constrains the past orbit of the LMC](https://arxiv.org/abs/2612.37648)
*Denis Erkal, Sergey E. Koposov, Ting S. Li et al.* · `astro-ph.GA` · arXiv:2612.37648v1 · relevance 0.20

- **In one sentence**: The Orphan-Chenab (OC) stream is a poster child for the effect of the Large Magellanic Cloud (LMC) on structures in the Milky Way. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The Orphan-Chenab (OC) stream is a poster child for the effect of the Large Magellanic Cloud (LMC) on structures in the Milky Way. In this work, we report the discovery of a previously predicted kink in the OC stream at the location of the closest passage of the LMC $\sim240$ Myr ago at a distance of $\sim15$ kpc. We fit the stream with a triaxial Milky Way and LMC potential, and we reproduce the positions and kinematics of the $\sim 210^\circ$ extent of the stream. We explore how the kink is formed and find that it is due to a precise flyby of the LMC as the stream is approaching apocenter. We find that the Milky Way halo must be substantially flattened and triaxial ($c/a \sim 0.38$, $b/a \sim 0.83$) with symmetry axes significantly misaligned with the Milky Way disk ($\sim45^\circ$ from normal to the disk). Interestingly, the long axis of our halo is close to the long axis needed to maintain the Gaia-Sausage-Enceladus debris. However, the orientation of this dark halo differs significantly from the orientation inferred from previous fits to the Sagittarius stream. This suggests that the streams may be experiencing a different effective potential due to the mutual deformation of the Milky Way and the LMC. We infer a Milky Way mass of $4.72^{+0.13}_{-0.12}\times10^{11} {\rm M}_\odot$ within 50 kpc, and a total LMC mass of $(1.64\pm0.28)\times10^{11} {\rm M}_\odot$, comparable to recent measurements. As forming the kink feature requires a precise flyby of the LMC, it enables a more precise localization of the LMC's past orbit, and we use this feature to measure how much dynamical friction the LMC has experienced. We find that the LMC requires $3.1^{+0.9}_{-0.7}$ times as much dynamical friction as expected from the Chandrasekhar dynamical friction formalism.

</details>

### [Fast intermediate-mass black hole growth via repeated mergers of Population III and II stellar black holes](https://arxiv.org/abs/2612.35667)
*Manuel Arca Sedda, Alessandro Lupi* · `astro-ph.GA` · arXiv:2612.35667v1 · relevance 0.17

- **In one sentence**: Observations of supermassive black hole (SMBH) candidates at redshifts ($z>7$), enabled by the James Webb Space Telescope, challenge current theoretical models of SMBH formation and early-galaxy evolution. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Observations of supermassive black hole (SMBH) candidates at redshifts ($z>7$), enabled by the James Webb Space Telescope, challenge current theoretical models of SMBH formation and early-galaxy evolution. Light black-hole seeds, possibly the remnants of massive Population III stars, represent viable building blocks for SMBHs. However, most theoretical models predict that these seeds form in environments whose gravitational potentials are too shallow to ensure their retention and sustain efficient long-term growth. In this work, we explore an alternative scenario in which black holes formed during early episodes of Population III star formation are captured by star clusters that subsequently form in the same protogalaxy. We show that Population III seeds with masses $>100$ M$_\odot$ can grow to $10^3-10^4$ M$_\odot$ over timescales of $10-300$ Myr through repeated mergers with black holes originating from Population II stars, provided that their host clusters have masses $> 10^6$ M$_\odot$ and half-mass radii $\lesssim 1$ pc. We apply this scenario to Cosmic Gems Arc and globular cluster models, showing that it can lead to the rapid formation of IMBHs as massive as $10^4$ M$_\odot$. This scenario reduces the need for sustained accretion at or above the Eddington limit and circumvents some of the uncertainties associated with the formation of heavy black-hole seeds.

</details>

## Exoplanets and planetary science

### [Validating Gaia's Cold Jupiters around Hot Stars with Pulsation Timing](https://arxiv.org/abs/2612.37695)
*Caleb Lammers (Princeton University), Joshua N. Winn (Princeton University)* · `astro-ph.EP` · arXiv:2612.37695v1 · relevance 0.11

- **In one sentence**: The demographics of giant planets as a function of orbital separation and stellar mass provide clues about the physics of planet formation. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The demographics of giant planets as a function of orbital separation and stellar mass provide clues about the physics of planet formation. Surveys have discovered hundreds of giant planets orbiting Sun-like stars at distances from 1-10 au, a range spanning the water-ice line of protoplanetary disks. However, little is known about such planets orbiting intermediate-mass main-sequence stars. Gaia's fourth data release includes 178 astrometric planet candidates around stars with effective temperatures of 7000-8500 K. Confirming them with the Doppler method is challenging because of the stars' rapid rotation. Fortunately, the coherent pulsations of delta Scuti stars can serve as clocks, betraying the stars' line-of-sight motion through variations in light-travel time. We searched TESS photometry of 52 of these stars for pulsation timing variations. We confirmed one planet, ASOI-06624 b, with a mass of $12.4^{+1.7}_{-1.3}\,M_\mathrm{J}$. Although two orbital periods are compatible with the data (4.3 and 9.2 years), the inferred planet mass is nearly identical in the two solutions. We also identified five likely stellar binaries masquerading as planets, accounting for 9.6% of our timing sample. In 19 additional systems, the data favor a dark substellar companion over a stellar twin.

</details>

### [Leaky Dust Traps in Planet-Embedded Protoplanetary Disks: Robust Leakage across Codes and Dust-Diffusion Closures](https://arxiv.org/abs/2612.35594)
*Fangyuan Yu, Rixin Li, Eve J. Lee* · `astro-ph.EP` · arXiv:2612.35594v1 · relevance 0.10

- **In one sentence**: Pressure maxima outside planet-opened gaps can trap drifting dust, but global disk simulations show that these traps leak substantially. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Pressure maxima outside planet-opened gaps can trap drifting dust, but global disk simulations show that these traps leak substantially. We test how strongly this leakage depends on the numerical scheme and on the dust-diffusion closure, using FARGO3D and Athena++ to simulate a planet of mass ratio $q \equiv M_p/M_\star = 3\times 10^{-4}$ embedded in a disk with $\alpha=10^{-2}$, over a range of grain Stokes number ${\rm St}=0.01$--$0.1$. We find the two codes are consistent within a few percent for the ring mass, dust flux, and trapping efficiency. Like previous finding, we recover high level of leakage through the trap, passing through $\gtrsim$97\% of the inflowing supply by the end of the simulation (1500 periods) reaching a steady state (flux in = flux out) while maintaining the visibility of the rings. We further find the leakage to be consistent within sub-percent whether dust diffusion is explicitly carrying momentum changes or not, demonstrating the robustness of leaky traps. Physically, the leak is initially carried by diffusion across the ring's inner side. While the larger spiral-driven advection mostly cancels in the azimuthal average, it is able to carry the escaped dust on through the gap to the inner orbits. Two-dimensional simulations overestimate the efficacy of dust trapping as they lose the vertical variance of the radial pressure gradient profile, which stays negative at the midplane---as large grains settle closely to the midplane, they are sensitive to the midplane pressure gradient which locally slows down the grains but never completely halts them.

</details>

## High-energy astrophysics

### [A unified framework for regular black holes and their thermodynamics](https://arxiv.org/abs/2612.35652)
*Athanasios Bakopoulos, Thanasis Karakasis* · `gr-qc` · arXiv:2612.35652v1 · relevance 0.18

- **In one sentence**: In this work, we investigate the construction and thermodynamics of regular black holes in the framework of shift and parity symmetric beyond Horndeski gravity. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In this work, we investigate the construction and thermodynamics of regular black holes in the framework of shift and parity symmetric beyond Horndeski gravity. Starting from a family of black holes featuring primary scalar hair, we regularize the spacetime by appropriately relating the scalar parameter to the ADM mass of the black hole. As a result, the scalar hair becomes secondary, while the mass remains a free parameter of the solution. For particular choices of the action functionals, we recover the Bardeen, Dymnikova and Lorentzian-smeared Schwarzschild geometries, as well as a subclass of the Zhao density profiles. The Gaussian-smeared Schwarzschild geometry is also recovered in an appropriate limit. Utilizing Euclidean methods, we show that, although the scalar hair is secondary, the scalar field contributes nontrivially to the boundary terms of the action, resulting in a thermodynamic energy different from the ADM mass of the black hole. The entropy respects Bekenstein's area law, while the temperature is determined entirely by the spacetime geometry. Finally, we examine the thermal stability of these black holes and show that their temperature exhibits a single maximum for all the configurations examined.

</details>

### [Weighing neutron stars and white dwarfs in wide accreting binaries](https://arxiv.org/abs/2612.35582)
*Sayantan Bhattacharya (TIFR, Mumbai), Sudip Bhattacharyya (TIFR et al.* · `astro-ph.HE` · arXiv:2612.35582v1 · relevance 0.17

- **In one sentence**: Neutron-star masses probe cold matter at several times nuclear density and the supernovae that form them, and white-dwarf masses decide whether accreting white dwarfs explode as type Ia supernovae. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Neutron-star masses probe cold matter at several times nuclear density and the supernovae that form them, and white-dwarf masses decide whether accreting white dwarfs explode as type Ia supernovae. Precise masses come mostly from short-period binaries with measurable inclinations, yet many accreting neutron stars and white dwarfs orbit Be stars or red giants with periods of months to years. There only the companion star's velocity or the pulsar's orbit is measurable, so compact-object masses have been assumed or modelled. Here we use Gaia epoch astrometry to trace the companion star's orbit on the sky in fourteen such binaries, giving the first astrometric masses for their compact objects. The masses, validated on interferometric and eclipsing binaries, show that the best-measured accreting neutron stars remain near their birth masses (1.3-1.4 M$_\odot$). The companions of at least three $\gamma$ Cassiopeiae stars are lighter than any precisely weighed neutron star. The white-dwarf mass of the overdue recurrent nova T Coronae Borealis (1.23 M$_\odot$) lies below near-Chandrasekhar model predictions. This first demonstration establishes astrometry as a way to weigh compact objects in wide accreting binaries, which future Gaia data will extend to population level.

</details>

## Stars and the Sun

### [Solar radio burst observations: first results from Uzbekistan CALLISTO](https://arxiv.org/abs/2612.36992)
*Diyorbek Pulatov, Zavkiddin Mirtoshev, Nandita Srivastava et al.* · `astro-ph.SR` · arXiv:2612.36992v1 · relevance 0.11

- **In one sentence**: The Compound Astronomical Low-frequency Low-cost Instrument for Spectroscopy and Transportable Observatory (CALLISTO) spectrometer at Samarkand State University, Uzbekistan, was installed during the Committee on Space Research (COSPAR) Capacity Building Workshop in August 2024 and expands solar radi… (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The Compound Astronomical Low-frequency Low-cost Instrument for Spectroscopy and Transportable Observatory (CALLISTO) spectrometer at Samarkand State University, Uzbekistan, was installed during the Committee on Space Research (COSPAR) Capacity Building Workshop in August 2024 and expands solar radio observations in Central Asia (CA). This study presents the first scientific results of the station through a type II radio burst recorded on August 30, 2024, between 12:21 and 12:26 UT. The event was associated with an M3.9 solar flare in NOAA active region 13806 (S12E55) and a partial-halo coronal mass ejection (CME). The type II burst consists of a harmonic lane split into two bands with a frequency ratio of 1.24-1.28 and the fundamental of its upper band, which drift continuously from 12:21:45 to 12:25:25 UT. For a 2.75-fold Newkirk density model these lanes give shock speeds of 687-790 km/s, and a short fundamental lane at the start of the burst gives $950 \pm 142$ km/s. These speeds are comparable to the speeds of the CME and of the shock front observed in EUV. Extreme Ultraviolet Imager (EUVI) images from the Solar TErrestrial RElations Observatory Ahead (STEREO-A) place the shock front at $\sim 1.44 R_\odot$ at the burst onset, and coronagraph images show that the CME erupted between two streamers and that its southern flank approached the southern streamer during the burst. These results suggest that the type II burst was produced by the CME-driven shock and demonstrate that the Uzbekistan CALLISTO station provides reliable solar radio observations for space weather research in CA.

</details>

### [Overlapping twins: Mapping the stellar overlap and probing the kinematics of $h$ and $\chi$ Persei](https://arxiv.org/abs/2612.37021)
*Yufei Cai, Qingshun Hu, Yu Dai et al.* · `astro-ph.GA` · arXiv:2612.37021v1 · relevance 0.08

- **In one sentence**: The iconic binary cluster NGC~869 ($h$~Persei) and NGC~884 ($\chi$~Persei) is an archetypal system in the Milky Way. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The iconic binary cluster NGC~869 ($h$~Persei) and NGC~884 ($\chi$~Persei) is an archetypal system in the Milky Way. Yet traditional membership schemes assign each star exclusively to one cluster, imposing artificial spatial boundaries that prevent the discovery of any shared stellar population and preclude a unified dynamical treatment of the pair. We present the comprehensive multi-dimensional study of this system without enforcing spatial segregation, aiming to map its overlapping stellar population, probe the internal expansion and rotation states of both clusters, and characterize their dynamical properties. We applied \texttt{HDBSCAN} clustering in the proper-motion plane combined with parallax constraints to \textit{Gaia}~DR3 astrometry to identify the overlapping population, corrected proper motions for projection effects using \textit{LAMOST} and \textit{APOGEE} radial velocities to obtain expansion and rotation diagnostics, and compared the spatial structure, kinematic fields, mass segregation, and binary-star distributions of both clusters to constrain their dynamical evolution. We identified 1166 members for NGC~869, 627 for NGC~884, and for the first time, 333 high-probability common members forming a projected overlapping region. Both clusters are coeval ($14\pm1$ and $12\pm1$~Myr) with solar metallicity, but have developed divergent dynamical states. NGC~869 exhibits a quadrupolar azimuthal anisotropy, a diffuse outer halo requiring a two-component density model, no significant velocity gradient, and a rotation pattern dominated by the quadrupolar. NGC~884 preserves tangential anisotropy for almost all radius but the rotation signature is weak. NGC~869 also shows a higher binary fraction of 63.72\% $\pm$ 1.32\%, compared with 51.52\% $\pm$ 1.97\% for NGC~884, and more evident mass segregation.

</details>

## Chemical physics

### [The Role of a Multicenter Target in Hard Electron Scattering by Dressed Ions](https://arxiv.org/abs/2612.36567)
*S. Nanos, M. A. Quinto, G. Spithakis et al.* · `physics.atom-ph` · arXiv:2612.36567v1 · relevance 0.18

- **In one sentence**: We report on a target-induced reversal of the characteristic zero-degree binary-encounter electron (BEe) response in an extended molecular target. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We report on a target-induced reversal of the characteristic zero-degree binary-encounter electron (BEe) response in an extended molecular target. Absolute double-differential cross sections for electron emission in 9 MeV C$^{q+}$ ($q=3$-$5$) collisions with He and CH$_4$ show a striking target dependence: whereas helium exhibits the characteristic non-Rutherford charge-state dependence of dressed-ion collisions, methane recovers the Rutherford-like ordering of the BEe yield. Continuum distorted-wave calculations reproduce this contrasting behavior and indicate that the spatially extended multicenter electronic structure of CH$_4$ plays a central role in the reversal. These results show that localization of the hard electron-projectile encounter does not eliminate sensitivity to the target electronic structure, which can qualitatively alter the response to the screened projectile potential.

</details>

### [What is the best density functional for adsorption? Assessment on CADS36](https://arxiv.org/abs/2612.37047)
*Giaan Kler-Young, Flaviano Della Pia, Timo Lebeda et al.* · `physics.chem-ph` · arXiv:2612.37047v1 · relevance 0.15

- **In one sentence**: Density functional theory has provided insight into a multitude of chemical and physical questions, but its accuracy depends on the density functional approximation (DFA) and dispersion treatment. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Density functional theory has provided insight into a multitude of chemical and physical questions, but its accuracy depends on the density functional approximation (DFA) and dispersion treatment. This is particularly relevant for adsorption of molecules on surfaces, where the opposing requirements imposed by molecules and solids challenge the reliability of DFAs. However, assessments of DFAs for adsorption remain scattered across the literature, and several modern DFAs that have shown promise in other domains remain unassessed. This work curates two decades of high-accuracy calculations for surface adsorption into a unified reference set, CADS36 (Computed Adsorption on Diverse Surfaces), and evaluates 29 DFAs against its 36 adsorbate-surface combinations. The five best-performing DFAs, with similar performance, are HSE06-D3(0), HSE06-MBDNL, PBE-MBDNL, B86bPBE-XDM and PBE-XDM. While the best-performing DFA is a hybrid, we see no systematic improvement in performance at higher rungs of Jacob's ladder. The best-performing DFAs achieve a mean absolute percentage error (MAPE) of 15-20% and a mean absolute error (MAE) of 55-65 meV. Accuracy varies substantially across systems for all DFAs, as reflected in the sizable standard deviations of absolute errors. Moreover, we find that errors on CADS36 are only moderately correlated with those on two related molecular benchmarks, indicating that CADS36 probes aspects of DFA performance not captured elsewhere. Our findings highlight the need for additional reference data to enable improved assessments of DFA performance for interfaces, and for interacting surfaces to be routinely considered in the design and assessment of DFAs.

</details>

## Materials science

### [Surface defect-driven nucleation of dislocations in coherent Ge films on Si(001): A classical molecular dynamics study](https://arxiv.org/abs/2612.36583)
*Luis Mart\'in-Encinar, Luis A. Marqu\'es, Lourdes Pelaz* · `cond-mat.mtrl-sci` · arXiv:2612.36583v1 · relevance 0.13

- **In one sentence**: Classical molecular dynamics simulations were used to investigate the atomic-scale origin of dislocation nucleation in coherently strained Ge films on Si(001), comparing defect-free films with films containing controlled hemispherical surface defects. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Classical molecular dynamics simulations were used to investigate the atomic-scale origin of dislocation nucleation in coherently strained Ge films on Si(001), comparing defect-free films with films containing controlled hemispherical surface defects. In defect-free Ge films well above the critical thickness, dislocations nucleated from sufficiently large amorphous regions that spontaneously formed at the surface through thermal agitation. They were predominantly 90$^{\circ}$ misfit dislocations with a random location, propagating mostly perpendicular to the surface dimer rows. In contrast, amorphous, vacancy-rich, or cavity-type surface defects induced the nucleation of dislocations at smaller film thicknesses, always starting at the defective region. The trigger was a strong distortion of the stress field caused by these defects, which produces intense compressive stress at their bottom and promotes an order-to-disorder transition. The resulting amorphous region acted as a transient high-energy state with enhanced atomic mobility, which favored diffusion toward the film surface and recrystallization into a dislocation half-loop that relaxes the film as it evolved. Localized defects allow for control over the nucleation site and, through defect channels, over the propagation direction, offering a route to deterministic defect engineering in strained epitaxial films.

</details>

### [Surface structures on Te(0001) observed by STM](https://arxiv.org/abs/2612.35842)
*Michael Dreyer, Pengke Li, Robert E. Butera* · `cond-mat.mtrl-sci` · arXiv:2612.35842v1 · relevance 0.09

- **In one sentence**: We imaged various surface reconstruction on two semiconducting tellurium (0001) single crystals using a low-temperature scanning tunneling microscopy (LT-STM) system. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We imaged various surface reconstruction on two semiconducting tellurium (0001) single crystals using a low-temperature scanning tunneling microscopy (LT-STM) system. One of the crystals was heated to the point of tellurium sublimation. It reveals a $2\times 2$ reconstruction on small hexagonal terraces, predominantly a $4\times 3$ and a novel, apparently compressed $6\times 2$ reconstruction. The $6\times 2$ reconstructed surface exhibits 1~\AA\ high steps between terraces which is not feasible within the established crystal structure. We thus propose a novel modified structure which accommodates 1~\AA\ steps. A second crystal displayed widely spaced atomic rows with a quasi-random atomic arrangement in between. Furthermore, scanning tunneling spectroscopy data show in-gap states tied to these rows. In this study, neither crystal ever showed a clear $2\times 1$ reconstruction as expected from an earlier \hl{low-energy electron diffraction (LEED)} study. Also, despite multiple rounds of preparation in ultra-high vacuum amorphous regions remained on both crystals.

</details>

## Soft matter and polymers

### [A network-based framework for inclusion-driven mechanical strengthening in particulate gels](https://arxiv.org/abs/2612.37257)
*Robert A. Campbell, Ziye Zhuang, Ali Mohraz et al.* · `cond-mat.soft` · arXiv:2612.37257v1 · relevance 0.11

- **In one sentence**: Adding a small amount of a second phase is one of the oldest routes to strengthening a material. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Adding a small amount of a second phase is one of the oldest routes to strengthening a material. In particulate gels, however, attractive inclusions can either stiffen or soften the network, and the network features that decide between the two remain unresolved. Here, we combine particle-resolved network analysis with rheology of bimodal depletion gels at a fixed total particle volume fraction of 0.20 and a small-to-large diameter ratio of approximately 1:2. Comparing the full contact network with the small-particle subgraph left behind when large particles are removed, we follow how edge-betweenness centrality (EBC) redistributes between the two. Large particles act as topological shortcuts and carry the highest EBC bonds. The difference lies in what is left without them. At low inclusion content, near the observed modulus maximum, the shortcuts are local: the small-particle matrix stays connected, high EBC bonds re-emerge within a few contacts of the removed inclusions, and connected pairs need only a few additional contacts. At equal small and large particle volume fractions, the shortcuts are global, the remaining matrix fragments, and paths between the surviving pairs grow by tens of contacts. Across all mixed compositions, the cycle structure of the small-particle matrix alone, quantified by its first Betti number, follows the measured elastic modulus. In other words, inclusions reinforce a gel when the matrix they bridge has redundant paths of its own. While static graph connectivity is not itself a measure of load sharing, these results provide a network-based framework for inclusion-driven strengthening in amorphous particulate materials.

</details>

### [Topological Consequences of Symmetry-based Scalar Heterogeneity in Polar Active Matter](https://arxiv.org/abs/2612.37063)
*Chung Wing Chan, Marie Tani, Masatoshi Ichikawa et al.* · `cond-mat.soft` · arXiv:2612.37063v1 · relevance 0.10

- **In one sentence**: Can a scalar landscape organize a vectorial ordered state without prescribing a local direction? (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Can a scalar landscape organize a vectorial ordered state without prescribing a local direction? We study polar active particles whose alignment strength varies in space and derive the corresponding effective hydrodynamic theory, in which the landscape modulates only scalar ordering and advection coefficients. In both particle and continuum models, a square lattice of alignment-free vacancies shifts the onset of flocking and supports a charge-neutral quadrupole of $\pm1$ polarization defects without boundary anchoring. The critical vacancy radius for this topological transition grows linearly with the polarization healing length, revealing a competition between landscape geometry and the recovery of polar order. The landscape symmetry also selects the direction of collective motion: strip and lattice landscapes reduce the continuous rotational degeneracy to discrete, symmetry-related headings. Scalar heterogeneity thus provides a non-conjugate route to controlling the onset, topology, and direction of polar flocks.

</details>

## AI for chemistry and materials

### [Scaling Hessian Interatomic Potentials via Self-Distillation](https://arxiv.org/abs/2612.36853)
*Andreas Burger, Nikolaj R{\o}nne, Luca Thiede et al.* · `physics.chem-ph` · arXiv:2612.36853v1 · relevance 0.26

- **In one sentence**: Molecular Hessians, the second derivatives of energy, are essential for geometry optimization, vibrational spectra, free energies, and transition-state search. (first sentence of the abstract; AI summaries are off)
- Matched keywords: molecular, protein

<details><summary>Original abstract</summary>

Molecular Hessians, the second derivatives of energy, are essential for geometry optimization, vibrational spectra, free energies, and transition-state search. Yet no method combines accuracy, speed, and chemical breadth. Semiempirical methods are fast yet inaccurate, whereas automatic differentiation of foundation potentials reaches density functional theory (DFT) accuracy but scales poorly with system size. Prior Hessian Interatomic Potentials (HIP) provide speed, yet cover only small neutral organics due to the prohibitive cost of generating DFT Hessians at scale. We find that potentials trained only on energies and forces already yield Hessians more accurate than semiempirical and low-cost DFT methods, so existing potentials can supply both representations and training labels. We present HIP-UMA and HIP-Orb, which attach equivariant Hessian heads to frozen UMA and OrbMol backbones without altering energies or forces. To achieve broad chemical coverage, we pretrain on 11 million Hessians generated by automatic differentiation. Fine-tuning on a few thousand DFT Hessians further reduces error below automatic differentiation. The resulting HIP models run over 1,000x faster than automatic differentiation at 350 atoms, scale past 100,000 atoms on one GPU, cut reaction discovery from hours to minutes, and enable second-order protein relaxation and normal-mode analysis where force differentiation runs out of memory. We release all weights, datasets, and code.

</details>

### [AlphaSurf: On-the-Fly Surface Computations for Protein Representation Learning](https://arxiv.org/abs/2612.37254)
*Victor Gertner, Fr\'ed\'eric Cazals, Vincent Mallet* · `q-bio.BM` · arXiv:2612.37254v1 · relevance 0.21

- **In one sentence**: Learning from protein surfaces is a powerful paradigm comprising two stages: constructing a geometric representation and learning from it. (first sentence of the abstract; AI summaries are off)
- Matched keywords: molecular, protein

<details><summary>Original abstract</summary>

Learning from protein surfaces is a powerful paradigm comprising two stages: constructing a geometric representation and learning from it. Triangulated molecular surfaces have played a central role in the former, enabling strong predictive performance at the cost of computationally demanding preprocessing. To remove this bottleneck, we introduce AlphaSurf, a simplicial complex proxy for molecular surfaces derived from the boundary of the $\alpha$-complex. Our proxy is optimal in size and computational time, while preserving the essential geometric and semantic information. AlphaSurf integrates on-the-fly computation of tufted complexes with a learning pipeline. It effectively shifts the computational bottleneck from geometric preprocessing to learning, without compromising predictive performance. We illustrate this efficiency with new opportunities for protein surface encoders, including large-scale learning, learning from molecular dynamics trajectories, and on-the-fly data augmentation. The code is available at https://github.com/VictorGtn/AlphaSurf

</details>

## Biochemistry

### [Cytomegalovirus US11 exploits Derlin-1 oligomerization and unconventional ubiquitin ligase recruitment to mediate MHC class I degradation](https://www.biorxiv.org/content/10.64898/2026.12.18.775347v1)
*Pfitzner, A.-K.; Rapoport, T.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.18.775347 v1 · relevance 0.05

- **In one sentence**: Human cytomegalovirus exploits its US11 protein to trigger proteasomal degradation of MHC class I heavy chains (HC), thereby evading cytotoxic T cell immunosurveillance. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Human cytomegalovirus exploits its US11 protein to trigger proteasomal degradation of MHC class I heavy chains (HC), thereby evading cytotoxic T cell immunosurveillance. US11 acts together with Derlin1, a rhomboid family protein, and the RING finger ubiquitin ligase TMEM129, but the molecular mechanism of HC degradation remains unclear. Using cryo-EM, we show that Derlin1 assembles into a trimer whose lateral gates face a central thinned membrane region. Unlike ubiquitin ligases that associate with the lateral gate of monomeric rhomboid-like proteins, TMEM129 binds the exterior of the Derlin1 trimer and positions its RING finger above the lateral gate, converting Derlin1 into a quasi-ubiquitin ligase. US11 engages Derlin1's lateral gate and promotes the formation of Derlin1 oligomers that enable HC translocation through the membrane. Together, our findings lead to a mechanistic model for Derlin1-dependent protein degradation and define oligomerizing Derlin family proteins as a distinct, ubiquitous branch of protein quality control.

</details>

### [Inverted substrate specificity in a thermostable NylB-type nylonase: structural basis and engineering for nylon-6 degradation](https://www.biorxiv.org/content/10.64898/2026.12.20.775558v1)
*Hu, Z.; Lee, J.; Rota, G. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.20.775558 v1 · relevance 0.05

- **In one sentence**: Presumed to hydrolyse only chain ends, NylB-type nylonases have been less studied than the endohydrolytic NylC enzymes. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Presumed to hydrolyse only chain ends, NylB-type nylonases have been less studied than the endohydrolytic NylC enzymes. Sequence similarity networks identified TmbB, a NylB-type enzyme from a Thermomicrobiales bacterium, more thermostable than NylBp2 (Tm = 59.7 vs. 45.7 {degrees}C) and retaining activity over seven days at 40 {degrees}C, where NylBp2 is completely inactivated within 3 hours. Against nylon oligomers and mimics, TmbB inverts NylBp2 specificity, disfavouring substrates with terminal amines, and preferring longer oligomers over the nylon-6 dimer. Structures of the apoenzyme and four enzyme-substrate complexes, the first for a natural NylB-type enzyme, reveal the molecular basis for these differences. In TmbB, H212 replaces the aspartate that anchors the dimer substrate's ammonium group in NylBp2, so TmbB cannot bind this substrate productively, while compounds lacking terminal ammonium groups bind with their scissile carbonyl positioned in TmbB's oxyanion hole. A tetrameric nylon-6 analogue adopts two binding registers, one positioning an internal amide in the active site, consistent with the observed cleavage of this bond in solution. The NylB family is therefore not strictly exohydrolytic. Structure-guided substitutions increased monomer release from nylon-6 film 23-fold, making the NylB family, with no member discovered since 1993, a credible starting point for nylon biorecycling catalysts.

</details>

## Pharmacology and drug discovery

### [An immune-competent 3D vascular microphysiological model for preclinical assessment of drug-induced vascular injury](https://www.biorxiv.org/content/10.64898/2026.12.21.775893v1)
*Wang, E.; Kamperschroer, C.; Adkins, K. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.21.775893 v1 · relevance 0.06

- **In one sentence**: Drug-induced vascular injury (DIVI) is a safety liability for small-molecule and biologic therapeutics. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Drug-induced vascular injury (DIVI) is a safety liability for small-molecule and biologic therapeutics. A subset of agents causes immune-mediated DIVI (iDIVI) by activating circulating immune cells, an injury that endothelial monocultures, 2D monolayers and static Transwell(R) cocultures are poorly suited to detect. Existing in vitro and in vivo platforms are limited by physiological fidelity, throughput or ethical feasibility, which motivates human-relevant new approach methodologies (NAMs). Here, the OrganoPlate(R) 3-Lane 64, a perfused three-dimensional (3D) microphysiological platform with gravity-driven, bidirectional flow, was adapted to combine a human endothelial tubule with peripheral blood mononuclear cells (PBMCs). Unlike static systems, the membrane-free, glass-bottom 64-chip format combined plate-level throughput with real-time trans-endothelial electrical resistance (TEER) monitoring, high-content imaging of endothelial activation and PBMC adhesion, and cytokine measurements in the same chips. R848, a TLR7/8 agonist, reduced TEER, altered endothelial morphology, increased ICAM-1 fluorescence intensity and elevated proinflammatory cytokines, responses that were largely absent in endothelial-only chips although these responded to direct cytokine stimulation. Barrier loss occurred at lower R848 concentrations than in Transwell(R) cocultures. A panel of small molecules and biologics associated with vasculitis in clinical reports showed both direct and PBMC-dependent effects on barrier function. Daclizumab, an anti-IL-2R antibody withdrawn in 2018 after immune-mediated adverse events, caused concentration- and PBMC-dependent endothelial injury below reported clinical peak serum levels, an effect that endothelial-only chips did not detect. Inhibition of the nodal inflammatory kinase TAK1 attenuated daclizumab-induced TEER loss, cytokine release, ICAM-1 fluorescence intensity, morphological change and PBMC adhesion, showing that the model can interrogate mechanism. These findings provide proof of concept for a human, immune-competent NAM that detects iDIVI missed by endothelial monocultures and with greater sensitivity than Transwell(R) cocultures. Used as an early filter in preclinical safety assessment, this model could flag immune-mediated vascular liabilities before animal studies, focus in vivo testing on the compounds that need it and help reduce animal use.

</details>

### [Preclinical development of IN-002, a shelf-stable, inhaled biologic effective against RSV infections even at peak viral titer](https://www.biorxiv.org/content/10.64898/2026.12.21.775807v1)
*McSweeney, M. D.; Alnajjar, S.; Farmer, E. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.21.775807 v1 · relevance 0.05

- **In one sentence**: Respiratory syncytial virus (RSV) remains a leading cause of bronchiolitis and hospitalization in infants and high-risk populations, yet no approved treatment exists for infected individuals. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Respiratory syncytial virus (RSV) remains a leading cause of bronchiolitis and hospitalization in infants and high-risk populations, yet no approved treatment exists for infected individuals. RSV spreads through a continuous cycle of apical infection and shedding that concentrates progeny virions in airway mucus, a pathophysiology well suited to inhaled therapy. IN-002 is an inhalable neutralizing tetra-Fab mAb with picomolar potency. In neonatal lambs infected with human RSV and treatment initiated only at peak lung viral titers, nebulized IN-002 reduced infectious virus in lung tissue and bronchial alveolar lavage fluid by >5,000-fold within 3 days, and improved gross lesions scores and histopathology to levels approaching those in uninfected animals over the same time frame. Importantly, IN-002 remains stable for at least 12 months at room temperature, and retains full activity after nebulization with a handheld vibrating mesh nebulizer. A 14-day GLP inhalation toxicology study in rats identified no test article-related adverse effects, supporting clinical development of IN-002 for RSV.

</details>

## Computational and systems biology

### [Data-driven mathematical modeling of sensitive, resistant, and fibroblast interactions informs adaptive cisplatin scheduling in ovarian cancer](https://www.biorxiv.org/content/10.64898/2026.12.21.775833v1)
*Del Pino Herrera, A.; Lehel, A. L.; Adams, K. E. et al.* · `systems biology` · bioRxiv doi:10.64898/2026.12.21.775833 v1 · relevance 0.09

- **In one sentence**: Ovarian cancer is the fifth-deadliest cancer in women in the US with 1 in 6 patients dying within the first 3 months of diagnosis. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Ovarian cancer is the fifth-deadliest cancer in women in the US with 1 in 6 patients dying within the first 3 months of diagnosis. Standard of care involves surgery, targeted therapies, and platinum-based chemotherapies delivered at the maximum tolerated dose (MTD), which kills treatment-sensitive cells, allowing resistant clones to dominate. As a result, resistant disease emerges contributing to recurrence in up to 80% of ovarian cancer patients. Mathematical oncology leverages population dynamics models of tumor ecology to determine alternative treatment schedules. Instead of MTDs, lower doses with treatment holidays can be used to control overall tumor size, while allowing sensitive cells to outcompete resistant cells. The effectiveness of this treatment strategy for ovarian cancer remains unresolved due to the lack of models explaining sensitive and resistant interactions and the difficulty of complex model parameterization. In this work, we developed ovarian cancer mathematical models using data collected in vitro from the Tyk-nu ovarian cancer cell line with both cisplatin-sensitive and cisplatin-resistant phenotype varieties, which were then cultured in vitro under no-treatment, cisplatin-treated, mono-culture, and co-culture conditions. These different datasets were then used to parameterize multiple candidate mathematical models with different structures. Bayesian information criterion was used to select the most-parsimonious model structures. Parameter sensitivity and identifiability analyses were used to determine the most-influential parameters that could be estimated from data, which were re-estimated using the most-parsimonious model structure and all of the data. The final model was used to test novel treatment schedules on growth dynamics, which were evaluated by ability to delay dominance of resistant populations, reduction in average daily drug dose, and speed at which the total population approached the system's carrying capacity. Adaptive therapy schedules were able to delay resistance dominance and average daily drug dosages compared to MTD. While able to delay resistance, certain schedules still allowed population growth, highlighting the potential benefit of adaptive therapy regimens and the importance of determining treatment threshold selection for optimizing efficacy for personalizing ovarian cancer treatments.

</details>

### [Efficient exact stochastic simulation of large biochemical networks and rule-based models on CPUs and GPUs](https://www.biorxiv.org/content/10.64898/2026.12.15.772956v1)
*Danko, R. P.; Kutuva, A. R.; Faeder, J. R.* · `systems biology` · bioRxiv doi:10.64898/2026.12.15.772956 v1 · relevance 0.08

- **In one sentence**: Gillespie's stochastic simulation algorithm (SSA) models cell signalling at low copy numbers, where molecular noise matters. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Gillespie's stochastic simulation algorithm (SSA) models cell signalling at low copy numbers, where molecular noise matters. Fitting single-cell data and sampling rare events require large trajectory ensembles whose cost grows with network size. Combinatorial complex formation in rule-based models often generates tens of thousands of reactions or networks too large to enumerate. Network-based simulators keep per-trajectory states growing with network size, limiting graphics processing unit (GPU) concurrency, whereas network-free simulators perform graph operations at every event. We present ezgillespz, an engine that accelerates exact network-based and network-free simulation through three core elements. First, a compact state stores partial propensities only for present species, so memory and work follow present species. Second, 64-bit fixed-point arithmetic exceeds double-precision choice accuracy at consumer-GPU speed without hardware double precision, running natively on NVIDIA CUDA and Apple Metal GPUs while reproducing CPU trajectories identically across platforms. Third, for rule-based models, including ungeneratable networks, a rule-level kernel computes rates over species counts and fills a shared dictionary on the fly, restricting graph operations to unseen species and reactant pairs. Past the gel point of aggregating systems, a graph store tracks molecules and bonds directly. Across BioNetGen and Systems Biology Markup Language (SBML) networks, CPU throughput stays nearly flat with network size, outpacing pSSAlib, bngsim, COPASI, libRoadRunner and JumpProcesses over tenfold on the largest networks. GPUs multiply that throughput 2 to 5 times on Apple Silicon and 3 to 71 times on NVIDIA GPUs, exceeding 10 billion events per second on both platforms. On network-free BioNetGen and Kappa benchmarks, the rule-level kernel beats NFsim, KaSim and RuleMonkey by geometric means of 36 to 224 times on CPU and 237 to 1,015 times on GPU. In aggregating systems, the graph store outperforms NFsim on CPU and by 7 to 48 times on GPU. Large exact ensembles thus become practical for large networks and combinatorially complex models.

</details>

## Neuroscience

### [Synaptic depotentiation underlies a form of memory decay](https://www.biorxiv.org/content/10.64898/2026.12.21.775782v1)
*Moreno, A.; Mosqueira, A.; Kong, R. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.21.775782 v1 · relevance 0.10

- **In one sentence**: It is widely accepted that memories are encoded through synaptic plasticity. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

It is widely accepted that memories are encoded through synaptic plasticity. The underlying mechanism for memory decay, however, remains unresolved. Here, we show that the thalamo-amygdala synapses encoding an optogenetically cued aversive memory potentiate with learning and depotentiate as the memory decays. Inducing long-term potentiation (LTP) restored both synaptic strength and memory after decay. Local network activity mirrored these synaptic changes: gamma power rose with learning, returned toward baseline as the memory decayed, and rose again after LTP. Notably, using gamma power alone, we could predict the state of a memory in a new mouse, even without recall. Based on these findings, we propose that some forms of memory decay are a reversal of the synaptic plasticity that implements learning.

</details>

### [Dissociation of correlative and causal brain-wide interactions with a multiscale read-write system](https://www.biorxiv.org/content/10.64898/2026.12.21.775867v1)
*Li, A.; Matveev, P.; Ye, Z. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.21.775867 v1 · relevance 0.08

- **In one sentence**: Dynamics of activity across the cerebral cortex at the mesoscopic scale, which reflect coordinated fluctuations of local populations of neurons, are essential to perception and cognition and relevant to computations like sensorimotor integration and goal-directed task engagement. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Dynamics of activity across the cerebral cortex at the mesoscopic scale, which reflect coordinated fluctuations of local populations of neurons, are essential to perception and cognition and relevant to computations like sensorimotor integration and goal-directed task engagement. However, understanding direct causal links between population dynamics and behavior requires the ability to manipulate mesoscale activity and observe the effect of manipulation across multiple brain regions simultaneously. Here, we develop a novel system for simultaneous cortex-wide optogenetic manipulation, cortex-wide imaging, and brain-wide electrophysiology in awake mice. We designed a genetic strategy to simultaneously express GCaMP8s and the red-shifted opsin ChrimsonR across cortex, achieving spectral separation between imaging and stimulation modalities. We also developed a microscope that combines the light paths of widefield single-photon calcium imaging and galvanometer-targeted laser stimulation, enabling whole-cortex access for both modalities. A long working distance facilitates combination with electrophysiology. The optical preparation remained stable over months, with spatial and temporal resolution suitable for targeting specific cortical regions and time windows in behavioral tasks. Using our approach, we discovered a striking disparity between correlational and causal measures of interaction between cortical regions, at both population and single-neuron resolution. Specifically, we demonstrate that strong unilateral silencing of most cortical regions has minimal detectable effect on ongoing mesoscopic activity and single neuron activity at the matched location in the opposite hemisphere. This technique enables determining the effect of cortical perturbations on cortex-wide activity and on subcortical spiking activity during active behavior, and designing systems to control activity in closed-loop.

</details>

## Genetics and genomics

### [The bovine blood epigenome provides complementary information to the genome for predicting complex traits](https://www.biorxiv.org/content/10.64898/2026.12.16.774480v1)
*Sanchez, M.-P.; Besnard, F.; Costes, V. et al.* · `genetics` · bioRxiv doi:10.64898/2026.12.16.774480 v1 · relevance 0.07

- **In one sentence**: Background DNA methylation is an important layer of biological regulation that may contribute to phenotypic variation beyond genetic differences. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background DNA methylation is an important layer of biological regulation that may contribute to phenotypic variation beyond genetic differences. However, its contribution to complex traits and potential value as a complementary source of information for prediction remain poorly characterized in livestock. This study investigated the contribution of blood DNA methylation in explaining phenotypic variability and in predicting economically important traits in Holstein dairy cattle, and its added value beyond genomic information. Results Blood DNA methylation was measured with the RUMIGEN EpiChip for 4,484 Holstein cows, all genotyped and phenotyped for 35 traits related to milk production, fertility, udder health, type traits, and functional longevity. Bayesian RKHS models were used to partition phenotypic variance and evaluate prediction accuracy using genomic and methylation similarity matrices. A Bayesian variable selection model was further used to identify individual genomic and methylation markers with high posterior inclusion probabilities. When genomic and methylation information were jointly modelled, methylation profiles accounted on average for 10.1% of phenotypic variance (5.8% to 16.1% across traits), with its contribution generally higher for milk yields, fertility, and type traits. The proportion of phenotypic variance associated with methylation was substantially higher when this component was modelled alone, than with the full model for all traits, suggesting that part of the information captured by methylation profiles was shared with genomic information. The extent of this overlap was highly trait-dependent. Adding methylation information improved prediction accuracy for 19 of the 35 traits, with the largest improvements observed for several type traits and cow non-return rate. The number of informative methylation markers was not consistently associated with the additional percentage of variance provided by methylation. Several genomic regions contained both associated genetic and methylation markers and overlapped previously reported QTL for production and fertility traits. Conclusions Blood DNA methylation captures a measurable and trait-dependent component of phenotypic variation in dairy cattle. Although part of this information overlaps with genomic variation, methylation profiles can provide additional predictive information for specific traits. Further studies are needed to determine whether stable and heritable methylation features can improve the prediction of genetic merit and ultimately contribute to genomic selection.

</details>

### [Transcriptomic and genomic evidence is consistent with a putative S-RNase-based gametophytic self-incompatibility system in Spondias tuberosa](https://www.biorxiv.org/content/10.64898/2026.12.15.774189v1)
*Silva, D. K.; Marques, A.; Almeida, C.* · `genomics` · bioRxiv doi:10.64898/2026.12.15.774189 v1 · relevance 0.06

- **In one sentence**: Self-incompatibility (SI) is an important reproductive mechanism that promotes outcrossing in flowering plants, but its molecular basis remains poorly characterized in many tropical species. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Self-incompatibility (SI) is an important reproductive mechanism that promotes outcrossing in flowering plants, but its molecular basis remains poorly characterized in many tropical species. Spondias tuberosa, a native species of the Brazilian Caatinga, exhibits reproductive evidence consistent with self-incompatibility, although the genetic and molecular mechanisms underlying pollen rejection remain unknown. Here, we investigated the transcriptional landscape of S. tuberosa pollen to identify molecular components potentially associated with gametophytic self-incompatibility (GSI). Single-nucleus RNA sequencing was performed using 10x Genomics technology, and 11,551 pollen nuclei were retained after quality control. Unsupervised clustering identified 14 transcriptional clusters, which were described using the functions of their top marker genes. Trajectory inference (Monocle3) did not establish a developmental order of the clusters. The discrete cluster 12 (180 nuclei; 1.6%) showed enriched expression of candidate genes selected a priori, namely pollen-expressed F-box/SLF-related genes and components of the SCF ubiquitin-ligase complex, including SKP1, CUL1, and RBX1. Genomic analysis further identified a putative S-locus on chromosome 3 containing a putative S-RNase gene flanked by ten F-box-related genes, including SLF8 and SLF9. A phylogeny of RNase T2 proteins placed the S-RNase candidate in a major clade that also contains known S-RNases, although the deep nodes had low support. Together, these transcriptomic and genomic patterns are consistent with an S-RNase-mediated GSI system in S. tuberosa, providing molecular evidence for candidate components of the male SI response and a framework for further functional validation.

</details>

## Cell and molecular biology

### [A Suv420H2 Splice Variant regulates gene expression independent of methyltransferase activity](https://www.biorxiv.org/content/10.64898/2026.12.21.775801v1)
*Hussain, M.; Hermance, N. M.; Manning, A. L.* · `cell biology` · bioRxiv doi:10.64898/2026.12.21.775801 v1 · relevance 0.13

- **In one sentence**: The KMT5C/Suv420H2 histone methyltransferase promotes trimethylation of lysine 20 on Histone H4, a repressive mark that is a hallmark of constitutive heterochromatin. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The KMT5C/Suv420H2 histone methyltransferase promotes trimethylation of lysine 20 on Histone H4, a repressive mark that is a hallmark of constitutive heterochromatin. Working alongside H3K9me3 and HP1, H4K20me3 promotes chromatin compaction and helps stabilize condensed chromatin structure that functions to silence repetitive DNA and transposable elements and has been implicated in lineage-specific gene silencing and cellular senescence. However, the extent to which Suv420H2 influences cellular pathways through its enzymatic activity or through protein- protein interactions remain unclear. Here, we describe an alternatively spliced KMT5C transcript that encodes for a Suv420H2 variant that retains its C terminal heterochromatin targeting module (HTM) but lacks methyltransferase activity. We demonstrate that overexpression of the canonical or alternatively spliced isoforms leads to similar gene expression changes, suggesting a methyltransferase- independent role for Suv420H2 in gene regulation.

</details>

### [Restoration of NRG-ERBB signalling rescues cardiac functional deficits in paediatric dilated cardiomyopathy](https://www.biorxiv.org/content/10.64898/2026.12.21.775638v1)
*Sande-Melon, M.; Ianprintsev, V.; Rahmani Mehdiabadi, N. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.21.775638 v1 · relevance 0.11

- **In one sentence**: Paediatric dilated cardiomyopathy (pDCM) is the leading cause of heart failure in children. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Paediatric dilated cardiomyopathy (pDCM) is the leading cause of heart failure in children. pDCM has few treatment options available, and its broad genetic diversity hampers therapeutic development. We hypothesized that despite this genetic heterogeneity, pDCM may converge on shared signalling networks amenable to targeted intervention. Here, we develop an integrated phosphoproteomic platform combining human heart tissue and patient-derived iPSC models, spanning diverse genetic aetiologies, to define perturbed signalling cascades in pDCM. We quantified 51,403 unique phosphosites across 133 phosphoproteomes, with 8,890 differentially phosphorylated sites captured among human myocardium, 2D iPSC-derived cardiac monolayers and 3D iPSC-derived cardiac organoids. These data sets uncover highly complex and temporally resolved signalling programmes during the development of pDCM in vitro and in vivo. Integrated kinase activity inference and pathway analysis revealed suppression of ERBB/PI3K/AKT and cyclic-nucleotide (PKA/PKG) kinase signalling as a convergent feature of pDCM. Treatment with Neuregulin-1B; (NRG1B) improved cardiac contractility across four independent iPSC genetic models of pDCM harbouring disease-causing variants in TTN, TPM1, TNNT2 and DSP. NRG1B treatment reactivated ERBB signalling and cell cycle activity, restoring contractile force toward isogenic control levels in an ERBB2-dependent manner. Thus, this work delineates signalling alterations underlying pDCM and identifies the NRG1/ERBB/PI3K/AKT signalling axis as a tractable therapeutic target in pDCM of diverse genetic origins.

</details>

## Immunology and microbiology

### [A Stalk-Truncated Nipah Virus G Immunogen Elicits Durable Neutralizing Antibody Responses in Thermostable Protein and mRNA-LNP Vaccine Platforms](https://www.biorxiv.org/content/10.64898/2026.12.18.775405v1)
*Nag, M.; Sharma, C.; Rajmani, R. S. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.18.775405 v1 · relevance 0.11

- **In one sentence**: Nipah virus (NiV) is a highly pathogenic bat-associated zoonotic virus responsible for recurrent outbreaks in South and Southeast Asia. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Nipah virus (NiV) is a highly pathogenic bat-associated zoonotic virus responsible for recurrent outbreaks in South and Southeast Asia. It remains a WHO priority pathogen, with no licensed vaccine. Although both attachment (G) and fusion (F) glycoproteins have been explored as vaccine antigens, the relative contributions of each to protective immunity remain unclear, and recombinant G production is limited by low yield. Here, we engineered head domain-focused G immunogens for recombinant protein and mRNA-LNP vaccine platforms. A stalk-truncated construct (NsGdel; residues 97-146 deleted) showed improved protein yield (98 mg/L), retained thermal stability, and, in the mRNA-LNP format, exhibited reduced mRNA length, enhanced hydrolytic stability, and increased in vitro expression. In mice, NsGdel elicited significant neutralizing antibody responses after a single immunization, unlike F-only or clinically evaluated prefusion F-G (PreF/G) mRNA-LNP formulations. Following boosting, it induced neutralization of a heterologous, recently circulating Indian NiV isolate, with titres comparable to those elicited by F-only and G-plus-F formulations. Except for F-specific CD8 plus IFN-gamma plus responses, inclusion of F-based immunogens provided no consistent additional advantage in the T-cell responses evaluated. In summary, we identify a stalk-truncated G immunogen as a promising candidate for further development in both protein subunit and mRNA vaccine platforms.

</details>

### [Oxygen concentration alters host-pathogen dynamics during Salmonella infection of intestinal epithelial cells](https://www.biorxiv.org/content/10.64898/2026.12.18.775162v1)
*Haenel, M.; Sey, A. A.; Meurer, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.18.775162 v1 · relevance 0.10

- **In one sentence**: The intestinal epithelium resides within a steep oxygen gradient, yet standard in vitro infection models typically utilize atmospheric oxygen levels that fail to replicate this physiological environment. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The intestinal epithelium resides within a steep oxygen gradient, yet standard in vitro infection models typically utilize atmospheric oxygen levels that fail to replicate this physiological environment. To address this discrepancy, we investigated how oxygen tension influences Salmonella Typhimurium (STm) infection dynamics using human colonic HT29-MTX-E12 cells under normoxia (~21% O2), hypoxia (1% O2), and anoxia (0% O2). We found that low oxygen concentration significantly enhanced STm invasiveness. In contrast, intracellular bacterial survival and replication were markedly impaired under oxygen limitation, associated with elevated host production of reactive nitrogen species (RNS). Infection induced HIF-1 stabilization, nuclear translocation and activity independent of oxygen levels; however, chemical stabilization of HIF-1 with CoCl2 significantly reduced intracellular bacterial loads, pointing towards an involvement of HIF-1 in bactericidal response in a context dependent manner. Furthermore, oxygen availability dictated intracellular STm morphology; while bacteria formed long filaments under normoxia, this filamentation was absent under oxygen limitation, indicating oxygen-dependent regulation of cell division. These findings underscore the critical impact of oxygen tension on bacterial virulence and host defense, highlighting the necessity of employing physiologically relevant oxygen conditions to accurately recapitulate host-pathogen interactions in vitro.

</details>

## Cancer biology

Nothing notable this time.

## Ecology and evolution

### [Phenotype bias can overpower natural selection during protein evolution](https://www.biorxiv.org/content/10.64898/2026.12.21.775889v1)
*Papkou, A.; Wagner, A.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.21.775889 v1 · relevance 0.10

- **In one sentence**: Protein evolution occurs in a vast space of DNA sequences, in which some proteins can be easier to find than others, because they are encoded by more DNA sequences. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Protein evolution occurs in a vast space of DNA sequences, in which some proteins can be easier to find than others, because they are encoded by more DNA sequences. As a result, evolution may be biased towards proteins that are easier to find even when such proteins convey lower fitness than rare proteins. We demonstrate that this is the case, with experimental data from a recently mapped E. coli fitness landscape. In this landscape fitness was measured for 14,853 DNA sequences (genotypes) encode 800 amino acid sequences (phenotypes) of the antibiotic resistance protein dihydrofolate reductase (DHFR). We computationally studied the adaptive evolution of populations on this landscape, and find that amino acid sequences encoded by more synonymous genotypes evolve up to 500 times more frequently than rare sequences. This holds even when rare amino acid sequences convey higher fitness. This phenotype bias persists in very small and very large populations, at both low and high mutation rates. Our work shows that phenotype bias can overpower selection across a broad range of evolutionary conditions, and dominate the outcome of adaptive evolution. Because this bias is caused by the degeneracy of the genetic code, it may be important for the evolution of all proteins.

</details>

### [Deformed algebra for non-additive species interactions: a step-by-step theory, from functional responses to chaos, tested on Gause's Paramecium experiments](https://www.biorxiv.org/content/10.64898/2026.12.17.774873v1)
*Mundim, K. C.; Mundim, B. P.* · `ecology` · bioRxiv doi:10.64898/2026.12.17.774873 v1 · relevance 0.09

- **In one sentence**: Population models usually treat the effects of multiple competitors or predators on a focal population as additive. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Population models usually treat the effects of multiple competitors or predators on a focal population as additive. We relax this assumption with the deformed sum x (+)d y = x + y + d*x*y, whose single dimensionless parameter d describes super-additive (d > 0) or sub-additive (d < 0) aggregation of positive effects and recovers ordinary addition at d = 0. We first develop the theory step by step. The same rule yields a non-additive Lotka-Volterra competition model for two or more species; a survival function, S_d(x) = (1 + d*x)^(-1/d), that converts deformed sums of predation pressures into products of survival probabilities and, for d > 0, describes gamma-distributed attack rates; and a family of functional responses that contains the capped type I, Ivlev and Holling type II responses at d = -1, 0 and 1 and approaches a logarithmic form as d -> infinity. In two-species competition the deformation leaves the mutual-invasibility conditions unchanged but alters isoclines, equilibrium densities, local stability and transients. Using numerical continuation, Floquet multipliers and Lyapunov exponents, we show that d shifts the enrichment-induced Hopf bifurcation of a predator-prey model. In the Hastings-Powell food chain it produces a Hopf bifurcation at d = 0.060, a period-doubling bubble over 0.41 < d < 0.61, a fold of cycles at d = 0.665 and chaos for d of about 0.69 and above; in four-species competition, sub-additive interactions suppress chaos through a reverse period-doubling cascade that accumulates near d = -0.035. We then confront the framework with data at three levels of organisation. In 486 leaf-litter mixtures, departures from additivity were small and constant rather than product-scaled. In five functional-response experiments, the logarithmic limit outperformed both Ivlev and Holling type II for Gammarus pulex, whereas two sigmoidal responses lay outside the family. In four of Gause's experiments with Paramecium aurelia and P. caudatum, the deformed model improved the fit in two (Delta AIC = -5.4 and -18.8), the experiments jointly rejected additivity (p < 0.001), and d changed sign between low (d = -0.72) and high (d = 2.46) food supply. Non-additivity is therefore a measurable, context-dependent property of interactions that shapes both abundances and dynamics. A documented Python package supports reuse of the methods.

</details>

## Plant biology

### [Dyskerin-associated factors influence telomerase activity, photosynthetic performance, and reproduction in Arabidopsis thaliana](https://www.biorxiv.org/content/10.64898/2026.12.18.775130v1)
*Rudolf, J.; Rudolfova, A.; Mlynarova, K. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.18.775130 v1 · relevance 0.08

- **In one sentence**: The dyskerin complex is a conserved ribonucleoprotein machinery involved in RNA pseudouridylation, ribosome biogenesis, and telomerase function, yet the composition and functional specialization of its associated factors remain incompletely understood in plants. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The dyskerin complex is a conserved ribonucleoprotein machinery involved in RNA pseudouridylation, ribosome biogenesis, and telomerase function, yet the composition and functional specialization of its associated factors remain incompletely understood in plants. Here, we combined affinity purification-mass spectrometry with genetic, biochemical, and phenotypic analyses to characterize dyskerin-associated factors in Arabidopsis thaliana. Proteomic profiling identified conserved H/ACA ribonucleoprotein components and assembly factors, including NOP10, NHP2, GAR1, and NAF1, alongside additional associated proteins, including TCAB1, nucleolin, and fibrillarin. Enrichment of telomerase RNA and co-purification of enzymatically active telomerase established an association between dyskerin and the active plant telomerase complex. Mutant analyses revealed distinct contributions of individual dyskerin-associated factors to telomere homeostasis, plant development and reproduction, and photosynthetic performance. Whereas disruption of NAF1 reduced telomerase activity, TCAB1 deficiency increased telomerase activity and the abundance of telomerase RNA and TERT transcripts and resulted in longer telomeres. Homozygous mutants of dyskerin, nop10, and nhp2 could not be recovered, and heterozygous mutants exhibited reproductive defects. Analysis of three independent nhp2 alleles and reciprocal crosses revealed that impaired reproductive success was predominantly attributable to female gametophyte defects occurring prior to fertilization. In contrast to heterozygous dyskerin, nop10, and nhp2 mutants, homozygous gar1-1, naf1, and tcab1 mutants exhibited distinct alterations in rosette development, pigmentation, and photosystem II quantum yield. Together, our findings reveal functional specialization among conserved dyskerin-associated factors in plants, identify NHP2 as a critical determinant of female gametophyte development, and establish TCAB1 as a regulator of telomerase homeostasis.

</details>

### [Distinct levels of chloroplast ppGpp differentially affect photosynthesis, metabolism and biomass in Arabidopsis](https://www.biorxiv.org/content/10.64898/2026.12.14.773801v1)
*Nemoto, T.; Sakoda, K.; Omata, Y. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.14.773801 v1 · relevance 0.08

- **In one sentence**: The chloroplast alarmone guanosine 5'-diphosphate 3'-diphosphate (ppGpp) regulates plastid gene expression, photosynthesis and plant growth, but how different levels of ppGpp affect plant physiology remains poorly understood. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

The chloroplast alarmone guanosine 5'-diphosphate 3'-diphosphate (ppGpp) regulates plastid gene expression, photosynthesis and plant growth, but how different levels of ppGpp affect plant physiology remains poorly understood. Here, we generated two Arabidopsis thaliana lines (OX1 and OX2) overexpressing RSH3, encoding a chloroplast ppGpp synthetase, in an rsh1-rsh2-rsh3 background lacking major ppGpp hydrolase activity. OX1 showed strong RSH3 expression and substantial ppGpp accumulation, accompanied by a pale-green phenotype, reduced photosystem II efficiency and enhanced non-photochemical quenching. By contrast, OX2 showed more moderate RSH3 expression and ppGpp accumulation, maintained near-wild-type photosynthetic performance and exhibited increased biomass. Transcriptome and metabolome profiling revealed both shared and distinct responses between the two lines. Both accumulated polyamine-related metabolites and exhibited hypoxia-related transcriptional signatures, whereas the identities of differentially expressed genes and several metabolic responses differed markedly. Notably, OX2 preferentially accumulated S-methylmethionine and showed higher S-adenosylmethionine abundance than OX1. Exogenous S-methylmethionine affected plant growth and chlorophyll a content, supporting a possible contribution of altered SMM metabolism to the physiological phenotype of OX2, although SMM supplementation did not reproduce its enhanced-biomass phenotype. Together, these findings demonstrate that different states of RSH3 overexpression and chloroplast ppGpp homeostasis are associated with distinct transcriptional, metabolic and photosynthetic outcomes rather than simply graded physiological responses. Our results suggest that controlled modulation of chloroplast ppGpp homeostasis may provide a means to alter plant metabolism and biomass while avoiding severe impairment of photosynthetic performance.

</details>

## Bioengineering and synthetic biology

### [Bridging in vitro, organoid, ex vivo, and in vivo models reveals divergent lipid nanoparticle performance for mRNA delivery](https://www.biorxiv.org/content/10.64898/2026.12.18.775160v1)
*Li, W.; Pulman, J.; Paoletti, L. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.18.775160 v1 · relevance 0.09

- **In one sentence**: Lipid nanoparticles (LNPs) are the leading nonviral carriers for messenger RNA (mRNA) delivery and are now being adapted for retinal gene therapy. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Lipid nanoparticles (LNPs) are the leading nonviral carriers for messenger RNA (mRNA) delivery and are now being adapted for retinal gene therapy. Candidate formulations are typically selected in immortalized cell lines, on the assumption that monolayer transfection predicts delivery to the intact retina. Here, we have screened ten mRNA-LNPs, composed of five ionizable lipids each paired with helper lipid DSPC or DOPE, in retinal cell lines, human retinal organoids, and bovine retinal explants, and compared each model against mouse retina after subretinal injection. DOPE-containing LNPs transfected cell lines best, whereas DSPC-containing LNPs were superior in organoids, explants, and in vivo. Cell uptake was efficient throughout, but in explants it was uncoupled from protein expression, indicating intact tissue imposes post-uptake barriers that monolayers do not. In vivo, expression localized to retinal pigment epithelium and Muller glia, with some formulations also reaching photoreceptors without targeting ligands. Inflammatory and structural responses were formulation-dependent and were anticipated by no in vitro model, although 20 ng mRNA per eye achieved expression without overt toxicity. Tissue-based models, unlike cell lines, ranked formulations concordantly with in vivo, although tolerability was revealed only in vivo. We propose a tiered screening cascade that selects on delivery in tissue models and confirms safety in vivo.

</details>

### [Engineering Human XIST-Derived RNA-RBP Architectures in Yeast Reveals Combinatorial Design Rules for RNA-Guided Repression](https://www.biorxiv.org/content/10.64898/2026.12.19.775515v1)
*Sharma, S.; Kim, S. H.; Eusse, B. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.19.775515 v1 · relevance 0.08

- **In one sentence**: Long noncoding RNAs (lncRNAs) can organize chromatin-associated proteins to regulate gene expression, but how lncRNA sequence, architecture, and protein recruitment combine to encode regulatory activity remains poorly understood. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Long noncoding RNAs (lncRNAs) can organize chromatin-associated proteins to regulate gene expression, but how lncRNA sequence, architecture, and protein recruitment combine to encode regulatory activity remains poorly understood. Here, we describe the development of a two-component synthetic system in Saccharomyces cerevisiae to reconstruct these interactions in an orthogonal context, and couple them to yeast growth. Using a MS2 RNA/MCP protein system we first show that co-expression of a nascent MS2 transcript and an MCP-Sir2 histone deacetylase fusion is sufficient to induce URA3 reporter gene silencing and growth delay, supporting a minimal model for lncRNA-mediated regulation. We then reconstructed regulatory features of human XIST by pairing synthetic repeat motif arrays with cognate RNA-binding proteins fused to Sir2. A-motif arrays containing eight repeats, consistent with the endogenous XIST repeat number, supported stronger growth delay than four or twelve motifs. Combinatorial screening, wherein we rearrange XIST repeat domains, results in altered silencing, suggesting that linear RNA architecture contributes to regulatory function. Together, these findings support a model in which epigenetic lncRNAs encode function through an ordered RNA architecture, providing principles for both understanding and engineering RNA-directed chromatin regulation.

</details>

## Mathematical biology (arXiv)

### [A Distributed Parameter Identification Approach for Habitat-Modulated Population Dynamics via Physics-Informed Neural Networks](https://arxiv.org/abs/2612.35883)
*Ashraf Alassani, Ayoub Farkane, David Lassounon et al.* · `q-bio.QM` · arXiv:2612.35883v1 · relevance 0.15

- **In one sentence**: Identifying distributed-parameter models of population dynamics from sparse, noisy observations is a difficult inverse problem. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Identifying distributed-parameter models of population dynamics from sparse, noisy observations is a difficult inverse problem. The unknown coefficients interact with both the spatial structure of the state and the observation process. We study a habitat-modulated reaction--diffusion--advection model with Robin boundary conditions. Diffusivity, advective velocity, growth rate, and carrying capacity depend on a habitat-suitability index. We analyze the qualitative properties of its weak solutions and derive a persistence--extinction criterion. The inverse problem is solved for the reaction--diffusion case. A physics-informed neural network jointly reconstructs the population field and estimates the habitat-dependent coefficients. An adaptive observation model couples the latent state to single-visit counts, extending the framework to count prediction. We apply it to French Breeding Bird Survey data for the Yellowhammer (Emberiza citrinella), a passerine bird in France. The reconstructed field achieves a coefficient of determination of $R^2 = 0.716$ relative to the denoised reference. A diffusion-misfit profile leaves the diffusivity weakly constrained and favors a reaction-dominated regime. Count prediction is competitive with a Random Forest baseline. This comparison is conditional on habitat and initial-state maps built from the same data source.

</details>

### [Structuring contact matrices only by age biases epidemic model outcomes](https://arxiv.org/abs/2612.37596)
*Tom Britton, Leon Danon, Nick Golding et al.* · `q-bio.PE` · arXiv:2612.37596v1 · relevance 0.10

- **In one sentence**: Social contact surveys have established that mixing patterns differ substantially between age groups, but systematic differences in contact rates also exist between individuals within the same age group. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Social contact surveys have established that mixing patterns differ substantially between age groups, but systematic differences in contact rates also exist between individuals within the same age group. Both forms of heterogeneity influence the potential for infectious disease spread, yet standard age-structured contact matrices capture only the former. We analyse social contact survey data from France and Hong Kong with repeat measurements on the same participants. This enables us to partition the total variance in individual contact rates into three components: differences between age groups (5-10% of total variance), stable differences between individuals within the same age group (30-40%), and day-to-day variation within individuals (50-65%). We use this decomposition to parameterise an augmented contact matrix model in which individuals are assigned an activity level drawn from a lognormal distribution, in addition to their age class. We calculate the basic reproduction number $R_0$ and the final epidemic size under this model and show that these depend on both between-individual heterogeneity (after accounting for age) and an assortativity parameter governing the extent to which individuals preferentially contact others with a similar activity level. While between-individual heterogeneity can be estimated from repeat-measurement surveys, activity assortativity cannot be directly inferred from contact data, as the activity levels of contacts are not recorded. We quantify how uncertainty of the estimated between-individual heterogeneity scales with survey sample size, providing design guidance for future social contact studies. Our work offers: (1) a way to quantify the degree of heterogeneity between individuals in the same age group from contact survey data; and (2) a method for incorporating the effects of this heterogeneity into infectious disease transmission models.

</details>

## Epidemiology

### [Genetic Interaction with Cardiometabolic Risk Factors Implicates Neurovascular Pathways in Alzheimer's Disease](https://www.medrxiv.org/content/10.64898/2026.12.22.26371249v1)
*Lee, A. J.; Liu, M.; Yilmaz, E. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.22.26371249 v1 · relevance 0.14

- **In one sentence**: Cardiovascular and cerebrovascular risk factors (CVRFs) contribute to Alzheimer's disease (AD), but the underlying genetic factors and pathways remain unclear. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Cardiovascular and cerebrovascular risk factors (CVRFs) contribute to Alzheimer's disease (AD), but the underlying genetic factors and pathways remain unclear. Genome-wide gene by CVRF score interaction analysis for AD in 28,591 non-Hispanic White, African American and Hispanic individuals (13,088 AD cases and 15,503 controls) prioritized CALM3, POMP, COL4A2 and CALD1. COL4A2 and CALD1 variants interacting with the CVRF score for AD were also associated with their expression in brain. CALM3 expression was decreased in participants with acute infarcts. Higher POMP expression was associated with lower odds of pathological AD and mediated infarct associations with lower AD pathology. Higher COL4A2 expression, including in vascular cells and astrocytes, was associated with acute infarcts. CALD1 expression was associated with infarcts, particularly in individuals without pathological AD, and mediated infarct associations with amyloid-{beta} and tau pathology. These findings implicate calcium signaling, proteostasis, vascular basement membrane organization and cytoskeletal remodeling in vascular contributions to AD.

</details>

### [Estimating the hospital burden of respiratory viruses after adjustment for partial virological testing](https://www.medrxiv.org/content/10.64898/2026.12.22.26370830v1)
*Shirreff, G.; Diallo, A. B.; Abou Chakra, C. N. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.22.26370830 v1 · relevance 0.12

- **In one sentence**: Introduction Respiratory viruses cause significant morbidity and mortality, but estimates of virus-specific burden are often biased by non-systematic virological testing and imperfect attribution of disease to individual pathogens. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Introduction Respiratory viruses cause significant morbidity and mortality, but estimates of virus-specific burden are often biased by non-systematic virological testing and imperfect attribution of disease to individual pathogens. We developed a framework to improve estimation of respiratory virus burden from hospital data. Methods We analysed routine clinical, laboratory and administrative data from patients with respiratory signs and symptoms visiting a multisite university hospital between 2016 and 2025. Hospital indicators including emergency department (ED) visits, hospital admissions and deaths were attributed to viruses present at admission based on PCR test. To improve ascertainment, we developed dynamic viral clearance and classification models to adjust burden estimates for delayed testing, absence of testing and deaths occurring after discharge. Results Routine testing was limited across all respiratory viruses, particularly among patients attending the ED only. Overall adjusted incidence increased by approximately 20% for influenza viruses but by 100% or higher for rhinovirus/enterovirus, adenovirus and parainfluenza virus. After adjustment, the relative contribution of SARS-CoV-2 and influenza to overall burden decreased. Conclusion Non-systematic virological testing underestimates the contribution of less frequently tested viruses. This analytical approach provides the means of generating more accurate disease burden estimates from routine hospital data, which may improve prioritisation.

</details>

## Infectious diseases

### [Durability and Cross-Neutralising Antibody Responses to Bundibugyo Virus following Zaire Ebolavirus-specific Prime and Boost Vaccinations](https://www.medrxiv.org/content/10.64898/2026.12.22.26371164v1)
*Basu, N.; Fontannaz, P.; Sarmiento, Y. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.22.26371164 v1 · relevance 0.09

- **In one sentence**: Background. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background. In the absence of a Bundibugyo virus (BDBV)-specific vaccine, the 2026 BDBV outbreak in the Democratic Republic of the Congo underlines the need for better understanding of the cross-reactive antibody responses elicited by existing vaccines designed against Zaire ebolavirus (EBOV), particularly the durability of these responses, and their capacity to be recalled by booster immunisation. Methods. We assessed neutralising antibody responses against EBOV (1976)-GP and BDBV (2026)-GP using vesicular stomatitis virus-based pseudovirus neutralisation assays in three cohorts of EBOV vaccine recipients: 19 participants from the 2014 phase 1 trial of rVSV{Delta}G-ZEBOV-GP, followed up for 5 years; 30 participants primed with rVSV{Delta}G-ZEBOV-GP followed by an intradermal INO-4201 DNA-based vaccine booster; and four health-care workers primed and boosted with rVSV{Delta}G-ZEBOV-GP. Mean interval between prime and boost was approximately 6.5 years. Findings. Following a single dose of rVSV{Delta}G-ZEBOV-GP, BDBV-neutralising titres peaked at day 84, with detectable responses in 7 out of 19 (36.8%) participants, before declining substantially, with detectable activity present in 2 out of 19 (10.5%) participants at each of years 2 and 5. Heterologous boosting with DNA-based vaccine increased the proportion of participants with detectable BDBV cross-neutralisation from 3 out of 30 (10.0%) before boosting to 17 out of 30 (56.7%) at day 14, although number of responders subsequently waned to 6 out of 30 (20.0%) by day 168. In the four individuals who received an rVSV{Delta}G-ZEBOV-GP booster, BDBV neutralisation was detectable in all four at year 1. Interpretation. Cross-neutralising antibody responses against BDBV following a single dose of rVSV{Delta}G-ZEBOV-GP vaccination are detectable but limited in magnitude and durability. Booster vaccination can substantially increase these responses, although the extent and durability appear to differ according to vaccine regime. Although no direct inference about protection can be drawn from these data, boosting with an EBOV-specific vaccine may offer an interim measure to restore cross-neutralising antibodies until BDBV-specific vaccines become available.

</details>

### [Dose--/time-- escalation and safety of an outpatient controlled human Staphylococcus aureus skin infection model in the United Kingdom: The STARS study protocol.](https://www.medrxiv.org/content/10.64898/2026.12.21.26370848v1)
*Beaumont, M.; Willan, O. C.; Chisala, W. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.21.26370848 v1 · relevance 0.06

- **In one sentence**: Introduction Staphylococcus aureus is a leading opportunistic human pathogen and the predominant cause of bacterial skin and soft tissue infections (SSTI) worldwide. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Introduction Staphylococcus aureus is a leading opportunistic human pathogen and the predominant cause of bacterial skin and soft tissue infections (SSTI) worldwide. Rates of S. aureus SSTI (SaSSTI) are increasing and with the advancing threat of antimicrobial resistance and consistently poor clinical outcomes after invasive infection, new prevention and treatment approaches are urgently needed. The STARS study aims to establish a controlled human infection model for S. aureus to characterise the earliest human responses to localised skin infection, providing a novel platform to develop and evaluate new interventions for SaSSTI. Methods and analysis Up to 60 healthy participants aged 18--55 years will be enrolled into this dose--/time--escalation and safety study. After nasal and skin decolonisation, participants will receive microneedle epidermal abrasion of the anterior forearm and challenge with a well-characterised methicillin--sensitive S. aureus strain, herein termed SAUCHAL16. SAUCHAL16, belonging to sequence type (ST) 45, is a widely circulating strain in UK adults associated with colonisation and infection. S. aureus ST45 is encountered worldwide and contains globally relevant methicillin--resistant S. aureus (MRSA) lineages including USA600, ST45--MRSA--IV and --V. The study primary objective is to determine the dose of SAUCHAL16 (colony-forming units) and duration of exposure required to produce local infection in 60--75% of participants. The co--primary objective is to assess the safety and tolerability of this model. Continual Reassessment Methodology will be utilised to conduct the dose/time finding and escalation plan and to minimise the exposure and risk to participants. Secondary objectives include characterisation of the microbiological, clinical and immunological responses to S. aureus challenge. Exploratory objectives will assess infection related changes in the skin architecture and the experience and motivations of participants. Ethics and dissemination Ethical approval has been granted by NHS HRA (North East -- Tyne and Wear South Research Ethics Committee, 26/NE/0175). Dissemination will include participant and public engagement, conference presentations and peer-reviewed publications and open--access repository. Trial registration number: ISRCTN38860497

</details>

## Public and global health

### [Health equity was not at the forefront: Characterizing the role of Health Equity in COVID-19 to support pandemic preparedness](https://www.medrxiv.org/content/10.64898/2026.12.22.26371148v1)
*Fahim, C.; Sweet, S. J.; Danok, L. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.22.26371148 v1 · relevance 0.15

- **In one sentence**: Background: In a pandemic response, operationalizing health equity means that policies and resources address disproportionate risks of infection, of disease, and of onward transmission. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Background: In a pandemic response, operationalizing health equity means that policies and resources address disproportionate risks of infection, of disease, and of onward transmission. To facilitate pandemic preparedness in Canada, this study evaluated how public health policies aligned with disproportionate risks in response to a recent emergent infectious disease pandemic. Methods: We conducted a comparative case study. Between May 2024 and March 2025, we conducted semi-structured interviews with decision-makers, advisors, and community representatives involved in COVID-19 public health measure or vaccine policy development or implementation in Ontario. Data were analyzed thematically to describe the response; identify perceptions of health equity; barriers and facilitators to integrating equity into health policy; and suggestions for future public health emergency preparedness. Results: We interviewed 60 participants. Health equity was perceived as broadly important but inconsistently operationalized. Participants perceived health equity as being considered reactively rather than proactively, particularly for early public health measures, which were commonly implemented as one-size-fits-all policies. The vaccine response demonstrated the benefits of shifting towards equity-rooted policy design and implementation. Health equity integration was hindered by data gaps, underuse of public health expertise, lack of community engagement, unclear governance, and lack of implementation planning; these gaps were exacerbated by structurally inequitable systems. Facilitators to health equity integration in policy included equity-oriented leadership, public health expertise, strong data systems, flexible resources, trusted community partnerships, cross-sector collaboration and local decision-making. Interpretation: Equity considerations were often introduced after disparities became visible. Preparedness should specify how equity principles can be operationalized at emergency onset.

</details>

### [Household Water Insecurity, Adult Undernutrition, and HIV Vulnerability in Rwanda: A Nationally Representative Cross-Sectional Analysis of the 2019-2020 and 2025 Demographic and Health Surveys](https://www.medrxiv.org/content/10.64898/2026.12.21.26371178v1)
*Whittaker, V.* · `public and global health` · medRxiv doi:10.64898/2026.12.21.26371178 v1 · relevance 0.08

- **In one sentence**: Abstract. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Abstract. Background: Climate variability and water scarcity threaten nutrition and infectious disease control in East Africa. Evidence linking household water insecurity with nutritional and HIV outcomes remains limited in Rwanda. Methods: We analyzed pooled, nationally representative cross-sectional data from women aged 15-49 years in the 2019-2020 (n = 14,629) and 2025 (n = 14,276) Rwanda Demographic and Health Surveys (N = 28,905). Household water insecurity was defined as reliance on an unimproved drinking water source or round-trip collection time [&ge;]30 minutes. Survey-weighted logistic regression estimated adjusted odds ratios (aORs) for underweight (n = 13,643), anemia (n = 7,296; 2019-2020 only), laboratory-confirmed HIV seropositivity (n = 14,415), and never having been tested for HIV (n = 28,890). Models adjusted for sociodemographic, household asset, geographic, and survey-wave characteristics. Urban-rural stratification and sensitivity analyses were conducted. Results: Overall, 53.0% (95% CI: 51.4%-54.6%) of women experienced water insecurity, declining from 54.4% in 2019-2020 to 51.7% in 2025. Prevalence was higher in rural than urban areas (63.5% vs. 22.8%) and in Eastern Province than Kigali (63.9% vs. 21.6%). Associations with underweight (aOR = 1.12, 95% CI: 0.94-1.34) and never having been tested for HIV (aOR = 1.03, 95% CI: 0.94-1.13) were nonsignificant after adjustment. Urban-rural residence modified the association with never having been tested (p for interaction = 0.010). Water insecurity was inversely associated with HIV seropositivity (aOR = 0.78, 95% CI: 0.62-0.98), with a stronger inverse association among severely water-insecure women (aOR = 0.60, 95% CI: 0.42-0.87). Conclusions: Household water insecurity remains widespread and geographically unequal in Rwanda. Its inverse association with HIV seropositivity should not be interpreted causally. Climate-resilient water infrastructure and integrated nutrition and HIV services are important priorities for equitable public health.

</details>

## Psychiatry and neurology

### [Video-based digital measures are more sensitive than clinical ratings for monitoring progression of the bradykinesia complex in early Parkinson's disease](https://www.medrxiv.org/content/10.64898/2026.12.21.26371109v1)
*Zarrat Ehsan, T.; Tangermann, M.; Shin, S. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.21.26371109 v1 · relevance 0.16

- **In one sentence**: Objective: We evaluated whether interpretable video-based measures of the bradykinesia complex in Parkinson's disease capture disease progression and dopaminergic medication effects more sensitively than clinical ratings. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Objective: We evaluated whether interpretable video-based measures of the bradykinesia complex in Parkinson's disease capture disease progression and dopaminergic medication effects more sensitively than clinical ratings. Methods: We analyzed 5,999 videos from 419 individuals with early-stage Parkinson's disease assessed annually across three visits in both OFF- and ON-medication states. Bayesian linear mixed-effects models compared the sensitivity of video-based measures derived from finger-tapping and leg-agility tasks with that of clinical ratings. Results: For finger tapping, three video-based measures in the OFF state and one in the ON state showed significantly greater annual worsening (OFF range: 0.12-0.23, ON: 0.25) than clinical ratings (OFF: 0.06, ON: 0.14). For leg agility, six measures in the OFF state and eight in the ON state showed significantly greater annual worsening (OFF range: 0.18-0.32, ON range: 0.10-0.21) than clinical ratings (OFF: 0.05, ON: 0.00). All progression effects are expressed in standard deviation units per year. In contrast, video-based measures did not show greater sensitivity to dopaminergic medication. Hesitation-halt measures consistently worsened over time but showed limited medication responsiveness. Bradykinesia improved after medication intake and, unexpectedly, longitudinally. Longitudinal improvements were associated with worsening hypokinesia, suggesting a shift toward faster but smaller movements. Sequence-effect measures showed little evidence of change. Interpretation: Computer vision-based quantification of motor tasks, particularly of hesitations-halts, offers increased sensitivity to disease progression. Accounting for strategy shifts and familiarization during data collection could further improve reliability. Video-derived motor assessments offer scalable approaches for future home-based monitoring and for providing more sensitive outcome measures in disease-modifying trials.

</details>

### [Free-living wrist accelerometry detects gait alterations years before Parkinson's disease diagnosis in a population cohort](https://www.medrxiv.org/content/10.64898/2026.12.22.26371246v1)
*Zhou, L.; Brill, A.; Wickramaratne, S. D. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.22.26371246 v1 · relevance 0.13

- **In one sentence**: Parkinson's disease (PD) develops over years before clinical diagnosis is made, yet scalable approaches for detecting early motor alterations remain limited. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Parkinson's disease (PD) develops over years before clinical diagnosis is made, yet scalable approaches for detecting early motor alterations remain limited. Wrist-worn accelerometers offer a low participant-burden method for capturing gait patterns in free-living conditions, but their ability to identify pre-diagnostic PD-related motor features has not been demonstrated at population scale. Here, we validated a walking-bout detection algorithm using two independent datasets (Capture-24, n = 151; WearGait-PD, n = 185) and applied it to wrist accelerometry data from 74,147 UK Biobank subjects (73,687 controls, 132 prevalent PD, 328 incident PD). From detected walking periods, we extracted clinically interpretable gait-related features: arm swing amplitude, cadence, and movement micro-irregularity. Individuals with prevalent PD exhibited trends toward reduced arm swing amplitude, variability, and increased cadence. Prospectively, lower arm swing amplitude and higher cadence were associated with incident PD risk over a mean follow-up of 5.5 years. A survival random forest model incorporating gait-related features achieved a time-dependent AUROC of 0.77 and AUPRC of 0.03 by year 7. These findings suggest that single-wrist accelerometry can detect subtle gait alterations in free-living conditions several years before diagnosis, providing clinically interpretable, walking-derived markers for phenotyping pre-diagnostic motor alterations beyond broader accelerometry-based measures.

</details>

## Oncology

### [Robust cancer outcome prediction across tumor types with bulk gene expression embeddings](https://www.medrxiv.org/content/10.64898/2026.12.22.26371247v1)
*Iranpour, A.; Garcia Fernandez, C. M.; de Groot, L. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.22.26371247 v1 · relevance 0.09

- **In one sentence**: Gene-expression profiling has long promised to personalize cancer treatment, yet many classifiers struggle to make clinical impact: performance collapses once the population, platform or protocol changes. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Gene-expression profiling has long promised to personalize cancer treatment, yet many classifiers struggle to make clinical impact: performance collapses once the population, platform or protocol changes. Foundation models were expected to close this gap and have not. We show that the transfer step is a central reason: pooling a model's gene embeddings into one vector discards the gene axis that carries the signal. We introduce FoundationDX, which combines reconstructive and joint-embedding pretraining with matrix factorization based transfer learning that can leverage the entire embedding and retain gene identity. Without any batch correction, and pretrained on ~23.000 unlabeled tumor profiles, FoundationDX retains prognostic performance across external cohorts in multiple cancer types where baseline models and published expression foundation models fail, and transfers between measurement platforms. Its predictions resolve into gene-level signals that recover recognizable tumor biology. This robust and interpretable prediction offers a realistic path to clinically applicable gene expression classifiers.

</details>

### [BRACE: Biologically grounded Recommendation And Causal Estimation for personalised breast cancer chemotherapy](https://www.medrxiv.org/content/10.64898/2026.12.22.26371229v1)
*Parkinson, D. E.; Le, T. D.; Pinero, S. L.* · `oncology` · medRxiv doi:10.64898/2026.12.22.26371229 v1 · relevance 0.07

- **In one sentence**: Chemotherapy decisions in breast cancer are made for individual patients, yet most machine learning models in oncology predict outcomes only under the treatment a patient actually received. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Chemotherapy decisions in breast cancer are made for individual patients, yet most machine learning models in oncology predict outcomes only under the treatment a patient actually received. These models therefore cannot indicate whether the alternative treatment would have been better. In this study, we present BRACE, a decision support framework that estimates the individual effect of chemotherapy on survival and converts this estimate into a treatment recommendation. BRACE represents each patient by the PAM50 genes and ten routinely recorded clinical variables. It estimates treatment effects with CausalPFN, a pretrained causal foundation model that requires no task-specific training, and it abstains when a recommendation changes across refits. Because the evaluation cohorts are observational, we also introduce an evaluation protocol. It compares the doubly robust estimate of survival under each recommended policy with observed care and with two reference policies (chemotherapy for all and no chemotherapy for all), in patients for whom both treatments were realistic options. The protocol is repeated over seven training and test splits and verified on a semi-synthetic benchmark with known effects. In METABRIC, the BRACE policy performed as well as observed care and better than withholding chemotherapy from all patients in every split. Untreated patients whose care agreed with BRACE lived on average 17.9 months longer than those it would have treated. On the benchmark, CausalPFN correctly identified the direction of the treatment effect for 78% of patients and outperformed the causal survival forest in most settings. The protocol also shows that a trivial policy can match conventional alignment metrics, making it useful for any treatment recommender evaluated on observational data.

</details>

## Health informatics and medical AI

### [The Johns Hopkins Research Enclave for Analyzing Clinical Health Data (REACH): A Governed Electronic Health Record Resource for Reproducible Clinical Research](https://www.medrxiv.org/content/10.64898/2026.12.21.26371131v1)
*Barrett, R. B.; Davoodi, M.; Liu, S. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.21.26371131 v1 · relevance 0.14

- **In one sentence**: Objectives To describe the Johns Hopkins Research Enclave for Analyzing Clinical Health Data (REACH), a governed, multimodal, deidentified electronic health record (EHR) research resource designed to support reproducible research within an academic medical center (AMC). (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Objectives To describe the Johns Hopkins Research Enclave for Analyzing Clinical Health Data (REACH), a governed, multimodal, deidentified electronic health record (EHR) research resource designed to support reproducible research within an academic medical center (AMC). Materials and Methods REACH integrates 11 years of longitudinal EHR data from six Johns Hopkins Health System hospitals and 40 practice sites in a secure enclave. Multimodal structured and unstructured data, including tabular, note, and imaging data are extracted from corresponding source data warehouses (e.g. Epic Clarity, Vendor Neutral Archive) into derived tables. Data are additionally transformed into an Observational Medical Outcomes Partnership (OMOP) common data model (CDM). Deidentification used re-identification risk measures and natural language processing (NLP) based PHI redaction. Access is governed through technical controls and administrative oversight. Results As of November 2026, REACH includes 8.4 million unique patients, 324 million encounters, 381 million clinical notes, and >1 billion records spanning 2015-2026. Available domains include demographics, encounters, diagnoses, procedures, medications, laboratory results, vitals, and clinical notes. Discussion REACH addresses barriers to EHR research in AMCs by pairing a governed enclave with dual representations (derived and OMOP CDM). By documenting provenance, deidentification, data composition, and validation, this manuscript provides a reference for REACH users to cite in future work. Conclusion REACH provides governed access to longitudinal EHR data in two complementary representations: derived tables preserving EHR fidelity and an OMOP CDM supporting standardized analytics. Investigators using REACH should cite this manuscript and REACH data resource directly, as well as the representation(s) used, the data coverage window, and modalities included.

</details>

### [Are Post-COVID Conditions Equally Predictable? A Machine Learning Study Across Body Systems and Follow-up Periods](https://www.medrxiv.org/content/10.64898/2026.12.22.26371143v1)
*Phan, T. T. D.; Dzomba, B. J.* · `health informatics` · medRxiv doi:10.64898/2026.12.22.26371143 v1 · relevance 0.09

- **In one sentence**: Post-COVID conditions (PCCs) are heterogeneous and include a wide range of health problems, but prediction studies on specific PCC outcomes remain limited. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Post-COVID conditions (PCCs) are heterogeneous and include a wide range of health problems, but prediction studies on specific PCC outcomes remain limited. We aimed to assess the predictability of specific PCC across thirdteen body systems and four follow-up periods after initial COVID-19 infection from 31 to 365 days, compare the composite "Any PCC" outcome with specific outcomes, and examine important features by body system and period using SHAP analysis. We retrospectively analyzed 78,010 eligible patients in the Track PCC Temple EHR dataset, between March 01, 2020 and January 31, 2025. Using machine learning approaches, composite any PCC, congestive heart failure, kidney disease, type 2 diabetes, and cognitive disorders were more consistently predictable than other outcomes across periods. SHAP analysis showed age at initial COVID-19 diagnosis, pre-existing condition burden, and body-system-specific pre-existing conditions were important predictors, with variation across PCC outcomes and follow-up periods. Acute-phase clinical features were more prominent in the 31-90-day period, while insurance-related features were more prominent in later periods. Our findings may improve understanding of specific PCC predictability and support earlier identification, intervention, and personalized post-COVID care.

</details>

## Econometrics and applied economics

### [Spectrally Residualized Shift-Share Instruments](https://arxiv.org/abs/2612.36073)
*Mengsi Gao, Menglu Xu* · `econ.EM` · arXiv:2612.36073v1 · relevance 0.08

- **In one sentence**: Shift-share instrumental variables (SSIV) are widely used in empirical economics. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Shift-share instrumental variables (SSIV) are widely used in empirical economics. Standard shock-based approaches to identification and inference allow endogenous exposure shares but rely on exogenous shocks and sufficiently dispersed aggregate exposure across shocks. We propose a spectral residualization approach that relaxes both requirements by exploiting an approximately low-rank structure of systematic variation in exposure shares. The method projects the instrument onto the orthogonal complement of the leading left singular space of the share matrix. Under suitable conditions, including sufficient first-stage relevance of the residualized instrument, this adjustment can restore consistency when conventional SSIV fails and yield faster convergence when it is already consistent. We further allow latent characteristics that shape exposure shares to predict shocks. When the resulting conditional shock means are sufficiently aligned with the leading right singular space, the same adjustment can mitigate shock endogeneity without directly estimating these means. In both settings, we establish consistency and asymptotic normality of the residualized SSIV estimator and develop a unified procedure for feasible inference. Monte Carlo simulations illustrate the theoretical results. In empirical applications, residualization yields smaller estimated standard errors.

</details>

### [Blended Finance: From First Principles to Practice](https://arxiv.org/abs/2612.35568)
*Muhammad Izzatullah* · `q-fin.GN` · arXiv:2612.35568v1 · relevance 0.07

- **In one sentence**: Blended finance uses public or philanthropic capital to improve the risk-return profile of investments that advance sustainable development and to mobilise additional commercial finance. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Blended finance uses public or philanthropic capital to improve the risk-return profile of investments that advance sustainable development and to mobilise additional commercial finance. This monograph develops a first-principles framework for deciding when such intervention is justified and how it should be designed, priced, governed, monitored and exited. It connects project and corporate finance fundamentals with development additionality, minimum concessionality, capital-stack design, guarantees, risk-sharing facilities, local-currency finance, mobilisation accounting and impact verification. The framework separates economic viability from financial viability and requires a diagnosed market failure, an explicit counterfactual, proportionate support and transparent allocation of risks and returns. Worked examples show how expected loss, attachment and detachment points, weighted average cost of capital, net present value, debt-service capacity, foreign-exchange stress and leverage metrics affect transaction design. Institutional and transaction case studies are used to distinguish announced commitments and sponsor-reported mobilisation from disbursements and independently evaluated outcomes. The monograph also addresses governance, environmental and social risk, moral hazard, fiscal exposure, data quality and the conditions under which grants, public provision or policy reform are preferable to blending. It concludes with a transaction-design sequence, diligence and term-sheet templates, review questions with answers, and a source-audit protocol. The intended audience includes researchers, practitioners, public officials and students working in development finance, infrastructure, climate finance, impact investing and catalytic philanthropy.

</details>

## Economic theory

### [Mechanism design with a status quo game](https://arxiv.org/abs/2612.36886)
*Marcin P\k{e}ski* · `econ.TH` · arXiv:2612.36886v1 · relevance 0.21

- **In one sentence**: I study a mechanism design problem in which a rejection of the principal's offer leads to a status quo game whose payoffs depend on the beliefs about the agent's type. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

I study a mechanism design problem in which a rejection of the principal's offer leads to a status quo game whose payoffs depend on the beliefs about the agent's type. The principal evaluates a mechanism by the worst equilibrium of the induced accept--reject game and there is no revelation principle. Nevertheless, I show that often her problem reduces to a maximization over incentive compatible allocations subject to a new individual rationality constraint, which depends on the status quo payoffs at all beliefs. The reduction holds if, for example, the status quo game is played with a delay and the principal can offer its allocations without the delay.

</details>

### [Congestion Games with Resource-Dependent Weights and Weight-Scaled Payoff Functions](https://arxiv.org/abs/2612.37137)
*Grigorii Siialov, Alex Suzdaltsev, Iakov Zhukov* · `econ.TH` · arXiv:2612.37137v1 · relevance 0.08

- **In one sentence**: We consider the question of pure equilibrium existence in a class of weighted congestion games where each player's payoff is scaled by her weight and this weight may be resource-dependent. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

We consider the question of pure equilibrium existence in a class of weighted congestion games where each player's payoff is scaled by her weight and this weight may be resource-dependent. A prominent example of such a game is the proportional resource allocation game. First, we show that, with two resources and any number of players, a pure-strategy Nash equilibrium (PNE) exists under appropriate monotonicity assumptions despite the possibility of improvement cycles. Second, we provide an example showing that in general a PNE need not exist even in the (singleton) resource allocation game, thus providing a counterexample to a conjecture in Gusev et al. (2024). Third, we show that, when the payoffs are sub-exponential, an approximate PNE with vanishing relative error exists for every fixed number of resources when the number of players is large. We discuss some unexpected differences between utility-maximization and cost-minimization games along the way.

</details>

## Game theory and algorithmic economics

### [EFX exists for four agents along a cycle or at most ten goods](https://arxiv.org/abs/2612.36871)
*Yaqiao Li* · `cs.GT` · arXiv:2612.36871v1 · relevance 0.15

- **In one sentence**: Whether an EFX allocation always exists for four additive agents dividing indivisible goods is a major open problem in fair division. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Whether an EFX allocation always exists for four additive agents dividing indivisible goods is a major open problem in fair division. We prove two existence results for complete allocations. First, if the four agents sit around a round table and EFX is required only between neighbors, we prove an EFX allocation always exists. In fact, our result is stronger. Second, we give a partially computer-assisted proof that an EFX allocation exists when there are at most ten goods.

</details>

### [The Welfare-Stability Equilibrium: Escaping the Prisoner's Dilemma via Individual Subsidies](https://arxiv.org/abs/2612.37030)
*Huaiguang Cai* · `cs.GT` · arXiv:2612.37030v1 · relevance 0.07

- **In one sentence**: In the Prisoner's Dilemma, rational agents converge to mutual defection even though cooperation benefits everyone. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

In the Prisoner's Dilemma, rational agents converge to mutual defection even though cooperation benefits everyone. We introduce a new solution concept, the Welfare-Stability Equilibrium (WSE): a coordinator commits to a public rule that pays conditional subsidies to offset players' unilateral deviation gains. Under this rule, complying with any recommended or independently chosen strategy profile becomes each player's best response. A single parameter alpha >= 1, the empirically measured marginal cost of public funds (MCPF), trades a profile's welfare gain against the subsidy needed to sustain it. We develop a basic theory of WSE: a WSE exists for every finite game; a Nash equilibrium is a WSE exactly when the MCPF meets or exceeds a profile-dependent threshold; and a WSE is a Nash equilibrium of the induced exact potential game. Exploiting that structure, our BlockAscent algorithm finds an epsilon-WSE from any initialization in polynomial time, and from a Nash start it never regresses in welfare. Unlike the search for an approximate Nash equilibrium, which is PPAD-complete, an approximate WSE is an approximate block-coordinate maximum, found by simple coordinate ascent. We demonstrate WSE on the Braess paradox, a two-player matrix game, and smart-grid demand response, tracing BlockAscent's computation and the welfare gains over Nash.

</details>

## Mathematical finance

### [What is a robust stochastic volatility model? Measure changes, martingality and a common pricing method](https://arxiv.org/abs/2612.36323)
*Artur Sepp, Parviz Rakhmonov* · `q-fin.MF` · arXiv:2612.36323v1 · relevance 0.14

- **In one sentence**: A stochastic-volatility model that is estimated under the physical measure must support the changes of measure for valuation of derivative securities under pricing measures. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

A stochastic-volatility model that is estimated under the physical measure must support the changes of measure for valuation of derivative securities under pricing measures. The standard price of volatility risk is proportional to volatility, so the Girsanov kernel is unbounded and the martingale property of the asset price can differ between pricing measures. We classify kernels as proportional, deterministic and inverse, and we reduce the closure of a polynomial drift family to one exponent for each type. We call a specification robust when its drift family is closed with valid densities and its asset price is a true martingale under each pricing measure, also when the return--volatility dependence is positive. We also require a positive volatility state and a stationary variance with a finite second moment under the pricing measure. Among seven one-factor specifications of stochastic volatility, only lognormal volatility with the quadratic drift $A+B\sigma-C\sigma^2$ and return loading $\beta$ is closed under all three kernel types. Its asset price is a true martingale under a pricing measure if and only if $C\geq\beta$, and only the proportional part of a kernel moves $C$. We develop a spectral semi-analytic method that prices European options in all seven specifications. We calibrate the seven specifications under the robustness conditions on 38 option surfaces of four asset classes. Among the six specifications with a positive volatility state, quadratic-drift lognormal volatility has the lowest root-mean-square implied-volatility error on 24 surfaces. The choice among one-factor specifications can therefore rest on admissibility, because one method prices them all.

</details>

### [Neural De-Americanisation for Implied Volatility](https://arxiv.org/abs/2612.37692)
*Ruben Wiedemann, Antoine Jacquier, Lukas Gonon* · `q-fin.CP` · arXiv:2612.37692v1 · relevance 0.09

- **In one sentence**: De-Americanisation estimates the early-exercise premium in American option quotes to obtain pseudo-European prices for implied volatility surface construction. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

De-Americanisation estimates the early-exercise premium in American option quotes to obtain pseudo-European prices for implied volatility surface construction. The classical procedure fits a separate constant volatility to each contract and requires repeated numerical American pricing within a carry estimation loop. In theory, a shared local volatility function accounts for the smile and term structure when valuing early exercise, but its calibration entails a coupled, computationally demanding, and ill-conditioned inverse problem. We propose a neural approach that directly learns the map from an American option chain to pseudo-European implied volatilities and residual carry under this local volatility assumption. We formulate a prior for American option chains by combining a generative volatility surface model learned from historical market data with samplers for interest rate and carry curves, discrete dividends, and bid-ask quotes. A transformer trained on this prior approximates marginal posterior quantiles of implied volatility and carry. After training, the transformer de-Americanises a real option chain in a single forward pass. On out-of-sample 2025 chains across nineteen US equities, over 99% of contracts reprice inside the quoted spread. On near-the-money Puts beyond three months, where assuming constant volatility introduces the largest bias, this share is 98%, compared with 88% under the classical procedure. At the same time, inference on CPU is more than an order of magnitude faster, by moving numerical American pricing to offline training data generation.

</details>

## Financial markets

### [Entropy and Randomness of Financial Time Series: Models, Tests, Applications](https://arxiv.org/abs/2612.36754)
*Silvia Onofri, Andrey Shternshis, Stefano Marmi* · `q-fin.ST` · arXiv:2612.36754v1 · relevance 0.22

- **In one sentence**: Entropy offers a quantitative way to study the uncertainty and temporal organization of financial time series. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Entropy offers a quantitative way to study the uncertainty and temporal organization of financial time series. From the historical connection between information and capital growth, we introduce the principal entropy and complexity measures used in finance and examine what they reveal about price predictability, market efficiency and liquidity. Standard stochastic models illustrate how dependence, volatility and sampling affect the entropy of return signs. We then survey empirical evidence from daily to transaction-level data, with particular emphasis on microstructure and the emergence of randomness under temporal aggregation. Entropy-based statistical tests and methods developed for random-number generators provide complementary ways to detect regularities. Finally, we discuss the use of financial markets as sources of public randomness, where statistical uncertainty, the rate at which entropy is produced and resistance to adversarial manipulation become essential. The resulting perspective connects information theory, financial econometrics and cryptography through the study of randomness across time scales.

</details>

### [The Liquidity Engine: Engineering Financial Markets as Complex Adaptive Systems](https://arxiv.org/abs/2612.37698)
*James B. Glattfelder* · `q-fin.TR` · arXiv:2612.37698v1 · relevance 0.13

- **In one sentence**: Liquidity is the first concern of any financial market and the last thing it can take for granted: it is supplied by a few specialized firms whose commitment evaporates when it is needed most, and nearly every crash is at heart a liquidity event. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Liquidity is the first concern of any financial market and the last thing it can take for granted: it is supplied by a few specialized firms whose commitment evaporates when it is needed most, and nearly every crash is at heart a liquidity event. This document asks whether liquidity can instead be engineered as an intrinsic property of a market, guided by insights from complexity theory. We present a closed simulated market of 2n agents (n = 7,500 per side for the analysis, and the engine runs up to n = 100,000) with no memory, no strategy, no information, and no market maker. Each agent follows four simple mechanical rules, with no parameters tuned. The emergent limit order book is almost always two-sided, quotes a median spread of 0.03-0.04%, and reproduces the stylized facts of real markets and partial scaling laws. In other words, much of the structure and function of real-world currency pairs arises from order-book mechanics alone, with zero-intelligence agents. This null model's code is public, and its engine is deployed as a simulated trading terminal that runs in any browser. Furthermore, giving each agent its own event-driven clock at its own scale moves the scaling laws towards the exponents of real markets and yields a book that is two-sided in every snapshot, with a median spread of 0.0035%, a tenth of the null model's. The Liquidity Engine is a proof-of-concept of an agent-based market-maker able to supply liquidity to markets that have none.

</details>

## Signal processing

### [Shape from Radar: Panoramic Point Splatting for 3D Geometry and Novel Views from Rotating mmWave Radar Apertures](https://arxiv.org/abs/2612.37699)
*Adnan Armouti, Rajalakshmi Nandakumar* · `cs.CV` · arXiv:2612.37699v1 · relevance 0.13

- **In one sentence**: Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry. Rotating radar apertures instead record hundreds of 360-degree views. Existing differentiable radar renderers synthesize novel views and geometry but render only real-valued power and ignore the rotating aperture's phase coherence and image formation. Signal processing methods recover geometry but cannot synthesize novel views. We present Panoramic Point Splatting (PPS), a differentiable renderer co-designed for the rotating aperture. We render the complex returns of oriented points through the radar's own image formation and fit their positions, normals and materials to every rotation. As the render follows the radar's acquisition, fitting moves points toward the scatterers that produce the returns, and the radar reconstruction and geometry improve together. To fit hundreds of rotations, PPS splats each point only into the azimuth beams and range bins where focusing makes it compact. On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. On 42 sequences from two radars, its Chamfer distance is 29.0/24.7 cm, against 131.2/132.9 cm for prior renderers and 40.5/37.6 cm for back-projection. Project page: https://shape-from-radar.github.io

</details>

### [Target Detection using Denoising Score Matching](https://arxiv.org/abs/2612.37353)
*Shir Schneorson, Ami Wiesel* · `eess.SP` · arXiv:2612.37353v1 · relevance 0.12

- **In one sentence**: Target detection under general background distri- butions requires expressive statistical models and detection rules suited to the target regime of interest. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Target detection under general background distri- butions requires expressive statistical models and detection rules suited to the target regime of interest. Learning a background model independently of the detection rule enables its reuse across target signatures and statistical tests. Diffusion-based score models provide an appealing framework for this separation: denoising score matching flexibly estimates the scores of general background distributions for use in classical detectors. We focus on the one-sided Rao test for additive targets, which depends directly on the score, and bound its local detection regret in terms of directional score error. A score-integrated generalized likelihood ratio test (GLRT) on the same background model separates the effects of background estimation from those of the detection rule. Despite its local optimality, the exact Rao test can lose power at larger amplitudes. We investigate spatial context mixing as a mechanism underlying this behavior and demonstrate how conditioning on neighboring observations can mitigate it. We further show that the smoothing level, beyond regularizing score estimation, tunes the test to a target amplitude, at which it becomes most powerful for a class of conditionally Gaussian backgrounds, and propose a tuning rule applied prior to detection. The resulting hyperspectral background model, DARTS, estimates conditional scores through denoising score matching with a blind-spot convolutional encoder. At the selected level, its Rao test generally outperforms its GLRT for weaker targets at substantially lower evaluation cost and attains the highest detection probability on three of four scenes with real or implanted targets, while remaining competitive on the fourth.

</details>

## Audio and speech

### [An end-to-end speech accent recognition method based on hybrid CTC/attention transformer ASR](https://arxiv.org/abs/2612.37259)
*Qiang Gao, Haiwei Wu, Yanqing Sun et al.* · `eess.AS` · arXiv:2612.37259v1 · relevance 0.19

- **In one sentence**: This paper proposes a novel accent recognition system in the framework of a transformer-based end-to-end speech recognition system. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

This paper proposes a novel accent recognition system in the framework of a transformer-based end-to-end speech recognition system. To incorporate the pronunciation and linguistic knowledge into the network, we first pre-train an ASR model in a hybrid CTC/attention manner. Then, focusing on accent recognition, we extend the output token list by inserting accent labels to the transcripts and finetune the network parameters with an accented speech dataset. Our work is evaluated on the Interspeech 2020 Accented English Speech Recognition Challenge. Experiments show that our method achieves an accuracy of 72.39% on the test set and 80.98% on the development set, outperforming the baseline system by a very large margin. Our submitted system ranked second in the accent recognition task in the challenge.

</details>

### [dots.scribe Technical Report](https://arxiv.org/abs/2612.37240)
*Yufeng Ma, Jing Peng, Junfeng Tian et al.* · `cs.SD` · arXiv:2612.37240v1 · relevance 0.09

- **In one sentence**: Real-world multi-party speech transcription requires jointly determining who spoke, what was said, and when across natural conversations with frequent speaker turns, heavy overlapping speech, and varying durations. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Real-world multi-party speech transcription requires jointly determining who spoke, what was said, and when across natural conversations with frequent speaker turns, heavy overlapping speech, and varying durations. We present dots$.$scribe, a unified end-to-end bilingual (English and Chinese) speaker-attributed ASR (SA-ASR) model fine-tuned from Qwen3-Omni-30B-A3B-Instruct, coupling a 0.65B audio tower with a 30B-parameter (3B active) Mixture-of-Experts (MoE) language model. Primarily targeting 2-8 speaker conversations, dots$.$scribe processes recordings in a single inference pass without sliding windows and extrapolates to 12+ speakers and an estimated 25-30 minutes within its 64K token context. We introduce interleaved decimal timestamps for accurate temporal grounding without vocabulary expansion, and post-train the MoE language model with GSPO-token stabilized by Rollout Routing Replay (R3) and truncated importance correction (IcePOP). To expose overlap avoidance in evaluation, we pair standard transcription and diarization metrics with frame-level overlap F1 (ovF1) and Sustained Overlap Recall at 0.6 s (SOR@0.6s). Evaluated single-pass on the official blind CHiME-8 NOTSOFAR-1 single-channel test set, dots$.$scribe reaches 23.25% tcpWER@5s and 5.43% DER@0.25s. Across six standardized bilingual meeting splits covering short (<=60 s) and long (~10 min) sessions on AMI, AliMeeting, and AISHELL-4, it achieves state-of-the-art joint transcription and diarization accuracy over open-weight and proprietary baselines. On a human-annotated out-of-domain test set spanning 18 conversational scenarios, it achieves the lowest diarization error and lowest English cpWER. Across every evaluated suite, dots$.$scribe obtains the highest suite-level ovF1 and overlap recall, demonstrating reliable resolution of heavy overlapping speech.

</details>

## Control systems

### [Benchmarking Data-Driven Models for Feedback Control of a Soft Fabric-Based Pneumatic Elbow Actuator](https://arxiv.org/abs/2612.35951)
*Mehrnoosh Ayazi, Konstantinos Karydis* · `cs.RO` · arXiv:2612.35951v1 · relevance 0.13

- **In one sentence**: Soft pneumatic actuators are promising for wearable assistive devices, but their nonlinear dynamics and hysteresis make model-based control challenging. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Soft pneumatic actuators are promising for wearable assistive devices, but their nonlinear dynamics and hysteresis make model-based control challenging. Data-driven models offer a practical alternative to analytical models, yet their predictive accuracy alone does not indicate how well they support feedback control. This work compares autoregressive models with exogenous input (ARX) and Koopman operator-based models within linear quadratic integral (LQI) and model predictive integral (MPCI) controllers, against a proportional-integral-derivative (PID) baseline. All controllers were tuned to a common closed-loop specification and evaluated in setpoint regulation, disturbance rejection, and step tracking experiments on an infant-scale elbow test rig with six fabric-based pneumatic actuators. At matched rise time and overshoot, the model-based controllers required up to $25\%$ lower root-mean-square (RMS) pressure than PID during setpoint regulation and $7-15\%$ lower during step tracking, consistent with their effort-penalizing costs. However, PID reached and held the target ($\pm1.5^\circ$) in the most tracking steps ($52.8\%$ over $32.8-41.1\%$), and no model-based controller recovered from disturbances faster than PID, with MPCI settling roughly three to four times more slowly. Although the ARX model predicted more accurately than the Koopman model over seven steps, neither model performed best across tests; their relative performance depended on the control formulation.

</details>

### [Model Predictive Online Trajectory Planning for Transient-Aware Energy Management of Fuel Cell Plug-in Hybrid Electric Vehicles](https://arxiv.org/abs/2612.36601)
*Hikaru Hoshino, Katsuki Iwai, Katsuya Shigematsu et al.* · `eess.SY` · arXiv:2612.36601v1 · relevance 0.12

- **In one sentence**: Energy management of Fuel Cell (FC) plug-in hybrid electric vehicles involves long-term planning of battery utilization over a trip as well as short-term power allocation between the FC and the battery. (first sentence of the abstract; AI summaries are off)

<details><summary>Original abstract</summary>

Energy management of Fuel Cell (FC) plug-in hybrid electric vehicles involves long-term planning of battery utilization over a trip as well as short-term power allocation between the FC and the battery. At both time scales, existing approaches generally overlook the effects of fast FC air-supply dynamics on energy efficiency. Studies on dynamic FC control address these dynamics but typically treat the FC power demand as exogenous. To bridge this gap, this paper proposes a Nonlinear Model Predictive Control (NMPC)-based online trajectory planner that jointly optimizes short-term power allocation and FC air-supply operation while coordinating with long-term State-of-Charge (SOC) planning. To enable this coordination, a new scheme, termed Interval Discharge Coordination (IDC), is introduced, which allows the higher-level SOC planner to specify interval-level battery discharge budgets and obtain the corresponding transient-aware efficiency information. At the shorter time scale, the proposed joint optimization reduces hydrogen consumption at comparable battery utilization levels. For real-time execution of the proposed NMPC, a differential dynamic programming-based algorithm is developed by incorporating a non-uniformly spaced prediction horizon through variational-equation-based discretization, improving the trade-off between hydrogen consumption and power tracking accuracy while maintaining real-time computational feasibility.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 58 | 58 | 2 |
| Differential geometry | 58 | 58 | 2 |
| Partial differential equations | 94 | 94 | 2 |
| Harmonic analysis | 42 | 42 | 2 |
| Complex analysis | 24 | 24 | 2 |
| Operator algebras and spectral theory | 22 | 22 | 2 |
| Algebra | 43 | 43 | 2 |
| Representation theory | 35 | 35 | 2 |
| Number theory | 47 | 47 | 2 |
| Algebraic geometry | 55 | 55 | 2 |
| Topology | 36 | 36 | 2 |
| Dynamical systems | 44 | 44 | 2 |
| Combinatorics | 123 | 123 | 2 |
| Numerical analysis | 30 | 30 | 2 |
| Logic and foundations | 13 | 13 | 2 |
| Mathematical physics | 77 | 77 | 2 |
| Optimization and control | 50 | 49 | 2 |
| Statistics theory | 18 | 18 | 2 |
| Statistical methods and applications | 71 | 71 | 2 |
| AI industry news | 38 | 28 | 5 |
| Model architectures and training | 87 | 87 | 2 |
| Machine learning theory | 13 | 13 | 2 |
| Large language models | 72 | 72 | 2 |
| Computer vision | 166 | 166 | 2 |
| Reinforcement learning | 32 | 32 | 2 |
| AI safety and alignment | 38 | 38 | 2 |
| Interpretability | 8 | 8 | 2 |
| AI for mathematics | 4 | 4 | 2 |
| Robotics and embodied AI | 112 | 112 | 2 |
| Security and cryptography | 52 | 52 | 2 |
| Algorithms and complexity | 52 | 52 | 2 |
| Programming languages and formal methods | 34 | 34 | 2 |
| Systems and networking | 49 | 49 | 2 |
| Human-computer interaction | 35 | 35 | 2 |
| Information theory | 27 | 27 | 2 |
| High-energy theory and gravity | 134 | 134 | 2 |
| Statistical physics | 58 | 58 | 2 |
| Condensed matter | 79 | 79 | 2 |
| Particle physics | 93 | 93 | 2 |
| Nuclear physics | 21 | 21 | 2 |
| Quantum information and computing | 160 | 160 | 2 |
| Optics and atomic physics | 38 | 38 | 2 |
| Fluids and plasma | 33 | 33 | 2 |
| Biological physics | 13 | 13 | 2 |
| Climate, atmosphere and Earth | 9 | 9 | 2 |
| Cosmology | 33 | 33 | 2 |
| Galaxies | 44 | 44 | 2 |
| Exoplanets and planetary science | 23 | 23 | 2 |
| High-energy astrophysics | 39 | 39 | 2 |
| Stars and the Sun | 32 | 32 | 2 |
| Chemical physics | 13 | 13 | 2 |
| Materials science | 57 | 57 | 2 |
| Soft matter and polymers | 23 | 23 | 2 |
| AI for chemistry and materials | 22 | 22 | 2 |
| Biochemistry | 27 | 24 | 2 |
| Pharmacology and drug discovery | 5 | 4 | 2 |
| Computational and systems biology | 73 | 69 | 2 |
| Neuroscience | 90 | 88 | 2 |
| Genetics and genomics | 33 | 29 | 2 |
| Cell and molecular biology | 63 | 58 | 2 |
| Immunology and microbiology | 90 | 85 | 2 |
| Cancer biology | 15 | 10 | 0 |
| Ecology and evolution | 81 | 75 | 2 |
| Plant biology | 40 | 37 | 2 |
| Bioengineering and synthetic biology | 20 | 17 | 2 |
| Mathematical biology (arXiv) | 17 | 17 | 2 |
| Epidemiology | 39 | 35 | 2 |
| Infectious diseases | 17 | 13 | 2 |
| Public and global health | 34 | 30 | 2 |
| Psychiatry and neurology | 46 | 42 | 2 |
| Oncology | 13 | 10 | 2 |
| Health informatics and medical AI | 23 | 19 | 2 |
| Econometrics and applied economics | 11 | 11 | 2 |
| Economic theory | 6 | 5 | 2 |
| Game theory and algorithmic economics | 14 | 13 | 2 |
| Mathematical finance | 11 | 11 | 2 |
| Financial markets | 13 | 13 | 2 |
| Signal processing | 25 | 25 | 2 |
| Audio and speech | 16 | 16 | 2 |
| Control systems | 34 | 34 | 2 |

<!-- {% endraw %} -->
