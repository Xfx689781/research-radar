# Research digest · 2026-12-02
<!-- {% raw %} -->

New papers posted from about 2026-12-01 to 2026-12-02 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[SCapyNetworks: a web server for single-cell transcriptomics data analysis pipeline for inferring gene regulatory networks](https://www.biorxiv.org/content/10.64898/2026.11.30.768344v1)** (Computational and systems biology): Single-cell experiments measure which genes are active in thousands of individual cells, but turning that raw data into a map of how genes control one another usually requires strong programming skills and several separate tools. This paper describes SCapyNetworks, a web platform and downloadable program meant to handle the whole sequence of steps in one place, from cleaning the data to estimating the gene regulatory network. The text presents the tool's features, how it is built, and one representative example of its use.
- **[Ramsey theory for trees without amalgamation](https://arxiv.org/abs/2612.00253)** (Combinatorics): A研究 of infinite-dimensional Ramsey theory for trees, applied to spaces of copies of the rationals and the Rado graph, with a topological characterization behind a known result on big Ramsey degrees of the rationals and an abstract Ramsey theorem for a weaker notion of Ramsey property that does not satisfy amalgamation.</one_liner>
<parameter name="plain">This paper is about Ramsey theory, the study of how order is forced to appear inside large structures. It works with tree-shaped objects and with two standard infinite structures, the rational numbers and the Rado graph. The text says the authors prove several theorems in this area, give a topological description that supports a known result about the rationals, and identify one natural case where a general Ramsey principle still holds under a weaker condition.
- **[CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models](https://arxiv.org/abs/2612.01116)** (AI safety and alignment): Chatbots are trained to refuse harmful requests, but people can try to get around that by rephrasing the request. This paper tests a rephrasing method that hides harmful intent inside local cultural references, symbols, and figures of speech in English, Bengali, Hindi, Marathi, Punjabi, and Urdu. The authors report that this approach got many models to comply, with some models refusing very rarely.

## Probability

### [Absorbing Empirical Strata for Interacting Particle Systems](https://arxiv.org/abs/2612.02435)
*Jean-Gabriel Attali* · `math.PR` · arXiv:2612.02435v1 · relevance 0.21

- **In one sentence**: The paper proves that, almost surely, limit sets of spatial empirical profiles of finite-spin interacting particle systems evolve under the measure semigroup, yielding absorbing stationary strata, moving tunnels, and isolated sectors for low-temperature 2D Glauber–Ising and voter dynamics.
- **In plain words**: The paper studies large grids of simple on/off or up/down "particles" that flip randomly according to local rules, and asks how the overall pattern of states across the grid behaves over time. The authors prove that, with probability one, the possible long-run patterns (the "empirical limit sets") move in a predictable way governed by the averaged dynamics. Under extra conditions they show some groups of patterns cannot be entered or left at finite times, and they apply this to the low-temperature Ising model and the voter model.
- **Why it matters**: The result gives a precise, path-by-path description of how large-scale patterns in random systems can stay trapped or separated, which bears on metastability and phase coexistence. The text does not show how far these ideas extend beyond the two models named, so broader significance is unclear from this abstract alone.
- **Background needed**: - Interacting particle system: many randomly updating sites on a lattice, each with a finite set of possible states, where each update depends on neighbours.
- Empirical profile: the spatial picture of how often each state appears in regions of the lattice, as the system evolves.
- Measure semigroup: the rule that pushes a probability distribution forward in time under the dynamics.
- Glauber–Ising model: a standard model of magnetism in which spins flip at random, with a temperature parameter; at low temperature it has two stable "pure" phases (mostly up or mostly down).
- Voter model: a simple opinion model where each site copies a random neighbour.
- Absorbing / invariant set: a set of configurations that, once entered, the dynamics cannot leave (or cannot enter, for isolation).
- Topological entropy and pressure: measures of how many distinct patterns a system can produce, from dynamical systems and statistical mechanics. · level: research-level

<details><summary>Original abstract</summary>

We prove a pathwise transport principle for spatial empirical profiles of finite-spin interacting particle systems: almost surely, empirical limit sets evolve under the measure semigroup. This yields absorbing stationary strata, moving empirical tunnels, and historic classes. When local observables evolve analytically under the measure semigroup, the associated pathwise macroscopic cores are dynamically isolated: they can neither be entered nor left at finite time. Under finite-time injectivity, this rigidity extends to complete empirical profiles: distinct tunnels cannot merge and stationary strata are dynamically isolated. For low-temperature two-dimensional Glauber--Ising dynamics, this gives three invariant sectors associated with the two pure empirical phases and their complement. The centered sector contains both a stationary coexistence stratum and a nonstationary Bernoulli tunnel which never reaches it at finite time. The centered core is equilibrium-null but has full topological entropy and full Ising pressure. We also obtain absorbing historic regions and analogous confined empirical tunnels for the voter model.

</details>

### [Elephant random walks and fractional Brownian motions](https://arxiv.org/abs/2612.01525)
*Yuzaburo Nakano* · `math.PR` · arXiv:2612.01525v1 · relevance 0.15

- **In one sentence**: The paper gives sufficient conditions under which the scaling limit of nearest-neighbor elephant random walks is a Gaussian Volterra process, and shows that suitable parameter choices yield fractional Brownian motion and Riemann–Liouville fractional Brownian motion with Hurst parameter H > 1/2.
- **In plain words**: This paper studies a simple random walk in which each step tends to copy the walker's own past moves, so the walk has a long memory. The authors ask which smooth, bell-curve-type random paths arise when such walks are zoomed out to a large scale. They give a set of conditions under which the limit is a known family of Gaussian processes, and show that certain parameter choices produce fractional Brownian motion and a closely related variant.
- **Why it matters**: Fractional Brownian motion is a standard model for random paths with long-range memory, used in fields such as finance, hydrology and physics. The paper connects a discrete, memory-driven walk to this continuous model, which may help explain where such memory comes from; the text does not go beyond this claim.
- **Background needed**: - Random walk: a path made of repeated random steps; its large-scale limit is often Brownian motion.
- Elephant random walk: a discrete walk whose next step depends on the sign of a randomly chosen earlier step, so the past strongly influences the future.
- Scaling limit: the continuous random path obtained by rescaling a discrete walk as the number of steps grows.
- Gaussian process: a random function whose values follow jointly normal (bell-curve) distributions.
- Fractional Brownian motion: a Gaussian process with long-range dependence, governed by the Hurst parameter H (H = 1/2 gives ordinary Brownian motion; H > 1/2 means positively correlated increments).
- Volterra process: a Gaussian process written as a weighted integral of white noise with a kernel; the Riemann–Liouville variant is one such kernel. · level: research-level

<details><summary>Original abstract</summary>

We investigate what class of Gaussian processes appears as the scaling limit of nearest-neighbor elephant random walks (ERWs), and consider the problem of how to obtain a long-range memory Gaussian process as the limiting process. We provide a set of sufficient conditions for the scaling limit of nearest-neighbor ERWs to be a Gaussian Volterra process. As an application, we show that nearest-neighbor ERWs with an appropriate choice of parameters scale to a fractional Brownian motion and the Riemann--Liouville fractional Brownian motion with Hurst parameter $H>1/2$.

</details>

## Differential geometry

### [Ricci flow from Reshetnyak surfaces](https://arxiv.org/abs/2612.02291)
*Marco Flaim, Andoni Royo Abrego* · `math.DG` · arXiv:2612.02291v1 · relevance 0.27

- **In one sentence**: The paper proves existence and uniqueness of Ricci flow starting from compact Reshetnyak surfaces (surfaces with bounded integral curvature), extending earlier results for Alexandrov surfaces by combining the Topping–Yin construction with Chen–Li convergence results and an a priori estimate from monotonicity of the L^1 norm of scalar curvature.
- **In plain words**: This paper studies how a curved surface can smoothly evolve over time under Ricci flow, a process that tends to smooth out curvature, when the starting surface is rough rather than smooth. These rough starting surfaces are Reshetnyak surfaces, where curvature is only controlled in an averaged sense and may be concentrated at points. The authors show that such a flow exists and is unique, extending earlier work done for the related Alexandrov surfaces.
- **Why it matters**: It extends the reach of Ricci flow to less regular surfaces, which matters for understanding how geometric flows behave when the input is not smooth. The text does not say more about wider applications, so the broader connections are unclear from the abstract alone.
- **Background needed**: - Riemannian surface: a smooth curved two-dimensional space, with curvature measuring how it bends.
- Ricci flow: an evolution equation that deforms a surface's metric over time, tending to even out its curvature (introduced by Hamilton; used by Perelman in 3D).
- Alexandrov surface: a surface whose curvature is bounded below or above in a synthetic sense, without needing smoothness.
- Bounded integral curvature: the total curvature in any region is controlled, even if curvature is not bounded pointwise. Reshetnyak surfaces are the limits of such surfaces.
- Radon measure: a generalized way of assigning "amount of curvature" to regions, allowing point concentrations.
- A priori estimate: a bound on the solution derived before knowing it exists, used to show existence via limits.
- Scalar curvature: a single number at each point summarizing curvature; its L^1 norm is the total absolute size over the surface. · level: research-level

<details><summary>Original abstract</summary>

Reshetnyak surfaces, or Alexandrov surfaces with bounded integral curvature, are a natural generalization of Alexandrov surfaces with curvature bounded below or above, and they arise as limits of Riemannian surfaces with uniformly bounded integral curvature. In this paper, we address the existence and uniqueness of Ricci flow starting from compact Reshetnyak surfaces, thereby extending previous results on Alexandrov surfaces. We combine the construction of Topping--Yin for Ricci flows from general Radon measures with recent convergence results for Reshetnyak surfaces by Chen--Li, and use the monotonicity of the $L^1$ norm of the scalar curvature along Ricci flow to obtain the main a priori estimate.

</details>

### [Morse Index and Multiplicity One in One-Parameter Anisotropic Min--Max Theory](https://arxiv.org/abs/2612.00891)
*Xiaoxiang Jiao, Wenduo Zou* · `math.DG` · arXiv:2612.00891v1 · relevance 0.12

- **In one sentence**: In a closed three-dimensional Riemannian manifold, the paper proves existence of an even elliptic integrand-minimal embedded surface of Morse index at most one, and for a residual set of integrands that the first anisotropic width is realized by a two-sided surface with multiplicity one and Morse index exactly one, via anisotropic min-max theory.
- **In plain words**: This paper is about finding special surfaces, the kind that look like soap films, inside a closed three-dimensional curved space. The surfaces are minimal with respect to a generalized notion of area, called an anisotropic integrand, where different directions can be weighted differently. The authors show that such a surface exists with very little instability, and that for a generic choice of weighting it is a simple, one-layer surface that is stable in only one direction.
- **Why it matters**: Min-max constructions of minimal surfaces are a central tool in geometry, and sharp control of Morse index (the number of independent ways a surface can be shrunk to lower its area) is a key step in understanding them. The text suggests the work extends this theory to anisotropic settings, but its wider consequences are not described in the text, so I cannot say more with confidence.
- **Background needed**: - Closed Riemannian three-manifold: a compact curved three-dimensional space with no boundary.
- Minimal surface: a surface that is locally area-minimizing under small deformations, like a soap film with zero mean curvature.
- Anisotropic integrand (elliptic integrand): a rule for measuring area that depends on the direction of the surface's tangent plane, so some orientations cost more than others.
- Min-max theory: a method for finding minimal surfaces by sweeping a family of surfaces across the space and tracking the largest area reached along the best sweep.
- Morse index: the number of independent directions in which a surface can be perturbed to decrease area; index one means it is unstable in just one direction.
- Multiplicity one: the surface covers its image exactly once, not as several sheets stacked on each other.
- Residual set: a set that is generic in the Baire-category sense, meaning it holds for most but not necessarily all integrands. · level: research-level

<details><summary>Original abstract</summary>

Let $(M^3,g)$ be a closed Riemannian three-manifold. We prove that every smooth even elliptic integrand $\Phi$ admits a nonempty smooth closed embedded $\Phi$-minimal surface of Morse index at most one. For a residual set of smooth elliptic integrands, we also show that the first anisotropic width is realized by a smooth closed embedded two-sided boundary with multiplicity one and Morse index exactly one. Our proof is based on the min--max theory for prescribed anisotropic mean curvature. We establish compactness theorems for surfaces of bounded Morse index and develop interpolation and deformation results that preserve uniform mass-ratio bounds. We also prove a bumpy integrand theorem and use prescribed anisotropic mean curvature surfaces to obtain multiplicity one. Finally, we establish the exact Morse index by ruling out stability of the surface realizing the first width.

</details>

## Partial differential equations

### [Notes on Eigenvalue Problems Associated with a Wave Equation on Open Domains](https://arxiv.org/abs/2612.01808)
*Jeffrey W. Banks, William D. Henshaw, Ngan Le et al.* · `math.NA` · arXiv:2612.01808v1 · relevance 0.19

- **In one sentence**: A short note studying eigenvalue problems for the wave equation on open (unbounded) domains, their truncated bounded versions with radiation boundary conditions, and discrete finite-difference analogues, with energy estimates implying eigenvalues lie in a half of the complex plane.
- **In plain words**: This note looks at the wave equation, which describes how waves like sound or light spread, when it is set up on an unbounded space where waves can escape to infinity. The author examines the mathematical "resonant modes" of this setup, and also of versions cut off at an artificial boundary, as used in computer simulations. The text reports that some continuous versions have no finite eigenvalues, while their computer-discretized counterparts always do.
- **Why it matters**: Understanding these eigenvalues matters for judging whether numerical schemes for wave simulations stay stable, and for the convergence theory of the WaveHoltz method for Helmholtz problems, as the text states. The text does not go beyond this, so its wider practical impact is unclear from the excerpt alone.
- **Background needed**: - Wave equation: a PDE describing how waves propagate in time and space.
- Eigenvalue problem: finding special frequencies (modes) at which a system oscillates in a fixed pattern.
- Open or unbounded domain: a region extending to infinity, so waves can leave it.
- Sommerfeld radiation condition: a far-field rule saying waves should travel outward, not arrive from infinity.
- Absorbing / radiation boundary conditions: artificial edge conditions that let waves exit a truncated simulation box without reflecting.
- Finite difference: approximating derivatives on a grid to turn the continuous problem into a computable one.
- Energy decay and the complex plane: if energy shrinks over time, the modes' complex frequencies must lie in a particular half of the complex plane.
- Helmholtz problem: a steady-state wave equation at a fixed frequency. · level: research-level

<details><summary>Original abstract</summary>

This note contains a brief discussion of eigenvalue problems associated with the wave equation on open domains. These eigenvalue problems play an important role in understanding the stability of numerical schemes for solving the wave equation, as well as the convergence theory of the WaveHoltz algorithm for solving Helmholtz problems. We consider continuous problems on infinite or semi-infinite domains subject to a far-field condition such as the Sommerfeld radiation condition. For numerical simulations, unbounded domains are often truncated using absorbing boundary conditions (ABCs) or radiation boundary conditions (RBCs). Thus, we also consider associated eigenvalue problems for these bounded domains subject to RBCs, and their discrete counterparts using finite difference approximations. Some of the continuous problems are shown to have no finite eigenvalues whereas the discrete versions always have eigenvalues. Energy estimates for the wave equation on domains with open boundaries are also given. These estimates show that the energy generally decays for problems on open domains, and for problems on bounded domains with RBCs. This implies that, in general, the eigenvalues are expected to lie in a certain half of the complex plane.

</details>

### [Partial segregation of arbitrary order: regularity and free boundaries](https://arxiv.org/abs/2612.01239)
*Lorenzo Giaretto, Nicola Soave* · `math.AP` · arXiv:2612.01239v1 · relevance 0.17

- **In one sentence**: This paper studies minimizers of the Dirichlet energy for R^d-valued configurations under partial segregation constraints (at most k-1 components positive at each point), proving a sharp free-boundary structure theorem for d=k, Hölder regularity results for k=4 in the plane, and new singular behavior for (d,k)=(4,3).</one_liner>
<parameter name="plain">The paper looks at several substances or populations that must stay mostly apart: at any point, only a limited number of them may be present, and the setup asks for the arrangement with the least "tension" (Dirichlet energy). It asks how smooth these optimal arrangements are and what their boundaries between regions look like when the numbers of components and dimensions change. The main results are a sharp boundary-structure theorem when the number of dimensions equals the number of components, Hölder smoothness for four components in the plane, and an example with a branching boundary point.
- **Why it matters**: Segregation problems connect partial differential equations to models of competing populations and multi-phase materials, and the paper shows that increasing the number of components does not always change regularity in the way one might expect. The summary is based only on the abstract, so the strength and reach of the results beyond the stated cases are not something I can assess here.
- **Background needed**: - Dirichlet energy: a measure of how much a function "bends" or varies; minimizers are the smoothest-possible configurations under constraints.
- Segregation problem: several vector-valued components compete so that they tend to occupy disjoint regions; "partial" segregation allows some overlap, but caps how many components can be nonzero at once.
- Free boundary: the interface between regions where a component is positive and where it is zero; its shape is part of what is studied.
- Regularity: how smooth (e.g., Hölder continuous with exponent alpha, a measure of how finely a function can change) the minimizer is; a sharper exponent means smoother.
- Homogeneous profile and blow-up: simple self-similar solutions used to zoom in on singular points and classify behavior.
- Branching point: a place where a boundary splits into several pieces. · level: research-level

<details><summary>Original abstract</summary>

We consider nonnegative $\mathbf{R}^d$-valued configurations minimizing the Dirichlet energy under partial segregation constraints, which allow at most $k-1$ components to be positive at each point. Previous studies of optimal regularity and free-boundary structure have focused on the cases $k=2$ (total segregation) and $d=k=3$ (three-component partial segregation). In this paper, we investigate how more general choices of $d$ and $k$ affect the optimal regularity of minimizing configurations and the structure of their free boundaries, establishing general results and identifying new phenomena in selected cases. For $d=k$, we prove a sharp structure theorem for the free boundary in arbitrary space dimension. For $k=4$ in the plane, we establish H\"older regularity for every exponent below the sharp threshold $3/4$, for all $d\ge4$, and prove $C^{0,3/4}$ regularity when $d=4$. Thus, the four-component problem has the same optimal regularity as the three-component case; the key point is that energy minimality now excludes the homogeneous profile with the lowest admissible degree, in contrast to what happens for $k=2$ or $k=3$. Finally, for $(d,k)=(4,3)$, we show that a one-dimensional blow-up limit does not imply regularity of the free boundary, and describe the possible behaviors at singular points. We also construct an extremal configuration with a branching point, a further new phenomenon in segregation problems.

</details>

## Harmonic analysis

### [Dimension-free estimates for Stein's maximal functions](https://arxiv.org/abs/2612.00719)
*Panwang Wang, Xudong Nie* · `math.CA` · arXiv:2612.00719v1 · relevance 0.25

- **In one sentence**: The paper proves dimension-free L^p bounds for Stein's maximal functions M^α on R^d for 3/2 < p ≤ 2 and Re α > (3−d)/2, with constants that do not depend explicitly on the dimension d ≥ 3.
- **In plain words**: The paper studies a way of averaging a function over spheres of many sizes and asks whether the sizes of the resulting bounds stay under control as the number of dimensions grows. It shows that, for a certain range of exponents p and a parameter α, the averaging operator is bounded in a norm whose constant does not depend explicitly on the dimension. The text given is only the abstract, so the proof methods and any further results are not visible here.
- **Why it matters**: Constants that do not blow up as dimension grows matter in harmonic analysis because many problems in high dimensions need bounds that stay uniform. The text does not say what specific applications it connects to, so its wider significance is unclear from this abstract alone.
- **Background needed**: - Maximal function: an operator that takes the largest local average of a function around each point; it measures how a function's averages behave.
- L^p norm: a way of measuring the size of a function; the bound ||Mf|| ≤ C||f|| says the averaging operator does not blow up the size of f in the L^p sense.
- Stein's maximal function M^α: a family of averaging operators over spheres, with a fractional parameter α that controls smoothing; Re α means the real part of α.
- Dimension-free estimate: a bound whose constant does not depend explicitly on the number of dimensions d.
- Exponent p: 3/2 < p ≤ 2 is the range of L^p spaces considered here. · level: research-level

<details><summary>Original abstract</summary>

We mainly study the dimension-free $L^p$-inequalities of Stein's maximal functions ${M}^{\alpha}$. We prove that there is a constant $C_{p,\alpha}$ such that $$ \left\|{M}^{\alpha}f\right\|_{L^p(\mathbb{R}^{d})}\leq C_{p,\alpha}\|f\|_{L^p(\mathbb{R}^{d})} $$ for $3/2<p\leq2$, ${\rm{Re}}\,\alpha>\frac{3-d}{2}$, where $C_{p,\alpha}$ is a constant which may depend on $p$ and $\alpha$, but not explicitly on the dimension $d\geq3$.

</details>

### [Sharp logarithmic bounds and endpoint estimates for multilinear rough singular integral operators](https://arxiv.org/abs/2612.01785)
*Xi Cen* · `math.CA` · arXiv:2612.01785v1 · relevance 0.14

- **In one sentence**: The paper settles the remaining range of logarithmic-power bounds for multilinear rough singular integral operators and their maximal truncations, including a single-L^1 endpoint result on the real line posed by Honzík.
- **In plain words**: The paper studies a family of averaging operators from harmonic analysis, which are tools for measuring how functions behave under oscillating, cancelling kernels. It asks under what size conditions on the kernel and on the input functions these operators stay bounded between function spaces. The authors give sharp answers: the needed condition is an L log L size condition on the kernel, and they show that weaker conditions can fail, with matching lower bounds.
- **Why it matters**: The result pins down exactly how much extra integrability is needed, which matters for a specialist audience working on singular integrals and their multilinear versions. The text does not claim wider applications, so any connection to other areas is unclear from the abstract alone.
- **Background needed**: - Singular integral operator: an averaging operator with a kernel that is not absolutely integrable, defined as a principal value (a limit that cancels the singularity).
- Rough kernel: a kernel Omega with only integrability on the sphere, not smooth.
- Mean-zero condition: the kernel averages to zero over the sphere, which provides cancellation.
- Multilinear: the operator takes several input functions at once; Holder-type exponents satisfy 1/p equals the sum of the 1/p_i.
- L^p spaces, weak L^{p,infty}, BMO, and L log L: standard function-size classes; L log L is a slightly stronger integrability condition than L^1.
- Maximal truncation: a supremum over truncated versions of the operator. · level: research-level

<details><summary>Original abstract</summary>

We resolve the remaining range of the logarithmic-power question of Dosidis, Park, and Slav\'ikov\'a~\Fullcite[Trans. Amer. Math. Soc., 2026, (1.16)]{DPS}. For arbitrary $m\ge2$ and $d\ge1$, we establish $\prod_{i=1}^m L^{p_i}\to L^p$ estimates for the principal-value multilinear rough singular integral operator $T_\Omega$ and its classical maximal truncation $T_\Omega^{*}$ under the mean-zero condition on $\Omega\in L\log L(\Sph^{md-1})$, where $1<p_i\le\infty$, $1\le p<\infty$, and $1/p=\sum_{i=1}^m1/p_i$. We obtain matching quantitative lower bounds and show that for $p<1$ even weak boundedness can fail for a fixed kernel belonging to every $L(\log L)^A$, $A\ge0$. For a fixed continuous odd kernel, the principal-value and maximal truncated operators fail the bound $(L^\infty)^m\to\BMO$. We also resolve the single-$L^1$ problem for these operators posed by Honz\'ik~\Fullcite[2026, Section~5]{Honzik} on the real line, establishing $L^1\times\prod_{i=2}^m L^{p_i}\to L^{p,\infty}$ for bounded mean-zero kernels with $1<p_i\le\infty$ $(i\ge2)$ and $1/p=1+\sum_{i=2}^m1/p_i$. At $p=1$, the sharp condition is again $L\log L$. Radial square-function averaging and local Fourier decay reduce the frequency sum to one logarithm. For the weak endpoint, cancellation-weighted logarithmic Fourier sampling combines modes of equal total frequency to obtain summable decay away from the bad intervals.

</details>

## Complex analysis

### [Face-Constraint Independence, a Hall Criterion, and the Combinatorial Immersion C_{g-1} -> C_g for Hyperelliptic Surfaces of Arbitrary Genus](https://arxiv.org/abs/2612.02288)
*Armando Rodado Amaris* · `math.GT` · arXiv:2612.02288v1 · relevance 0.11

- **In one sentence**: The paper extends Delaunay realizability of hyperelliptic Riemann surfaces from genus two to all genera g ≥ 2, reducing realizability to a strict Hall-type matching condition on dual planar graphs, with a combinatorial immersion between successive genera and a parity criterion for vertex expansions.
- **In plain words**: The paper studies a question about which shapes of curved surfaces (hyperelliptic Riemann surfaces, a special family of surfaces with a 'two-sheeted' symmetry) can be built from a given pattern of cells on a sphere. It extends earlier results that were worked out only for genus two (surfaces with two holes) to surfaces of every genus. The author reports that the existence question reduces to a checkable matching condition on a graph, and that the resulting cell decomposition reproduces known orbifold Euler characteristics for genus 2 and 3, with parts of the counting and matching checks verified in the Lean 4 proof assistant.
- **Why it matters**: It gives a combinatorial criterion for a classical geometric existence question across all genera, and the computations for genus 2 and 3 are checked against known values. Its wider significance depends on whether the general claims hold up; the text alone does not show how broadly the methods apply beyond this family.
- **Background needed**: - Riemann surface: a surface with a complex structure, here viewed through its shape.
- Hyperelliptic surface: a surface with a two-to-one map to a sphere; its branch points are the Weierstrass points.
- Delaunay decomposition: a way of cutting a surface into triangles/cells determined by its metric, dual to a planar graph.
- Circle-pattern system (Springborn): a set of equations on angles that decide whether a graph can be realized.
- Fractional perfect matching and Hall's condition: graph-theory tests for pairing up vertices/edges with weights; a 'strict' version requires strictly positive weights.
- Orbifold Euler characteristic: a weighted count of a space's symmetric cells, used as an invariant.
- Lean 4: a proof assistant used to machine-check mathematical statements. · level: research-level

<details><summary>Original abstract</summary>

We extend the Delaunay realizability theory of hyperelliptic Riemann surfaces, developed in genus two in the author's thesis and in companion papers, to every genus g >= 2. The Weierstrass points of a hyperelliptic surface of genus g give a Delaunay decomposition of the quotient sphere, which has 2g+2 cone points of angle pi; it is dual to a planar graph G, and its realizability is governed by Springborn's circle-pattern system. We prove: (i) the face inequalities of this system follow from the vertex equations and positivity, by one Euler-characteristic argument valid in every genus and at every level of degeneracy; (ii) hence G is realizable if and only if its dual triangulation has a strictly positive fractional perfect matching, which by Berge's theorem on regularizable graphs is a strict Hall condition, with a bipartite exception exactly at the degenerate levels where all vertex degrees are even; (iii) a realization theorem identifying the solutions with the Delaunay decompositions of hyperelliptic surfaces with respect to their Weierstrass points, and a homeomorphism between the solution polytope and the realization space; (iv) a combinatorial immersion C_{g-1} -> C_g by chord insertion, with an exact criterion, through a demand-weighted Hall theorem, for which chords lift a realizable solution; and (v) a parity criterion for one-step vertex expansions: the graphs with no realizable expansion are exactly the realizable 4-regular ones, which generalizes the exceptional graph CE(160) of the thesis. A computation of the resulting cell decomposition of the hyperelliptic locus in genus 2 and 3 recovers the orbifold Euler characteristics -1/240 and -1/672 and the rational cohomology. The genus-2 and genus-3 instances of the counting lemma and of the Hall criterion are verified in Lean 4.

</details>

### [Cyclic functions in polydiscs and balls via free polynomials and Fourier spectral smoothness](https://arxiv.org/abs/2612.00397)
*Evgeny Abakumov, Nikolai Nikolski* · `math.FA` · arXiv:2612.00397v1 · relevance 0.10

- **In one sentence**: The paper studies cyclicity (whether a function's multiples by polynomials can approximate every function in a given function space) for holomorphic functions on Reinhardt domains, including weighted ℓ^p-type spaces, using free polynomials, Fourier spectra, and weighted Drury–Arveson spaces on ℓ^{p'}-balls.
- **In plain words**: This paper is about a question of "building blocks" for certain families of complex-valued functions of several variables: when can a single function, multiplied by polynomials and approximated in size, generate the whole space? The authors show that having no zeros in the domain is necessary, and for products of certain structured "free" functions it is also sufficient in suitable settings. In a second part, for a specific family of spaces on balls, they show that a function is such a building block exactly when it has no zeros on the closed ball.
- **Why it matters**: Cyclicity questions sit at the heart of function-space theory and operator theory, where they link to how shift-type operators behave on these spaces. The text gives the results but not their wider impact, so I cannot say more about how far they reach.
- **Background needed**: - Holomorphic function: a complex-valued function of complex variables that is differentiable in the complex sense, roughly one given by a power series.
- Polydisc and balls: higher-dimensional analogues of the unit disc, given by products of discs or by norm-bounded regions.
- Reinhardt domain: a region invariant under rotating each coordinate separately.
- Cyclic function: a function f such that polynomials times f are dense in the space; intuitively, f alone can "generate" the whole space.
- Non-vanishing: the function has no zeros in the domain; this is necessary for cyclicity.
- Banach space / reflexive space: complete normed vector space with good duality properties.
- Fourier (Bohr) spectrum: the set of exponents appearing in a power series, used to describe function structure.
- Drury–Arveson space: a standard reproducing-kernel space of functions on the ball used in multivariable operator theory. · level: research-level

<details><summary>Original abstract</summary>

We study cyclicity in Banach spaces $BX$ of holomorphic functions on Reinhardt domains, obtained as Fourier--Bohr transforms of invariant sequence lattices $X$. Our framework extends beyond the Hilbert space setting and includes weighted $\ell^p$ spaces for arbitrary $p$. Non-vanishing in the domain is a necessary condition for cyclicity. In the first part, we introduce the Wiener algebra $W(\Omega)$ of absolutely bounded power series over a complete Reinhardt domain $\Omega \subset \mathbb{C}^N$ and show that, unlike the classical case of the polydisc $\mathbb{D}^N$, it is non-separable for domains with strictly convex modulus image (e.g. $\ell^p$-balls, $1<p<\infty$); this is why we work with its polynomially generated subalgebra $W_0(\Omega)$. We define free functions and free polynomials, characterize free polynomials in terms of the Fourier spectrum and the arguments of the coefficients, and discuss the dependence of this property on $\Omega$. We prove that for a finite product of free functions non-vanishing in $\Omega$ is also sufficient for the weak cyclicity in $W(\Omega)$, and hence for the norm cyclicity in reflexive spaces $BX \supset W_0(\Omega)$, in particular in weighted Hardy-type spaces of the polydisc. In the second part, we consider the weighted Drury--Arveson spaces $\mathfrak{D}^p_s$ on $\ell^{p'}$-balls and their ``spectral subalgebras'' generated by monomials from a restricted subgroup of $\mathbb{Z}_+^N$. In the one-generator case, we identify such a subalgebra with a one-variable weighted space and obtain an explicit range of parameters in which it is a Banach algebra of functions extending continuously to the boundary, so that a function is cyclic if and only if it has no zeros on the closed ball. The same reduction transfers known results on Bergman, Dirichlet and Korenblum-type spaces of the disc to subspaces of $\mathfrak{D}^p_s$.

</details>

## Operator algebras and spectral theory

### [Cotype $2$ for Hardy quotients of noncommutative $L^1$-spaces](https://arxiv.org/abs/2612.01294)
*Yi Gao, Jinghao Huang, Ran Xu et al.* · `math.OA` · arXiv:2612.01294v1 · relevance 0.26

- **In one sentence**: The paper proves that Hardy quotients L^1(M)/H^1(M) attached to subdiagonal algebras in an arbitrary von Neumann algebra M have cotype 2, answering questions of Randrianantoanina (1998) and Pisier and Xu (2003).
- **In plain words**: This paper studies a certain quotient space built from noncommutative integrability (an extension of the classical L^1 space of integrable functions to operator settings) modulo a "Hardy" subspace of analytic-type elements. The authors show that this space has a geometric property called cotype 2, which constrains how its vectors can be averaged in a norm-controlled way. The result settles two open questions that earlier researchers had posed.
- **Why it matters**: The text settles questions raised by two earlier papers in this area, which is the main reason it matters to specialists. Beyond that, the text does not say what further applications it has; the connection to wider operator theory or harmonic analysis is not stated in the given passage.
- **Background needed**: - Von Neumann algebra: a large algebra of bounded operators on a Hilbert space, the noncommutative analogue of measurable functions.
- Noncommutative L^1 space: the operator-algebra version of the space of integrable functions, built from a von Neumann algebra and a trace or state.
- Subdiagonal algebra: a subalgebra with an analyticity-type structure, generalising the algebra of bounded analytic functions on the disc.
- Hardy space H^1: the subspace of L^1 consisting of "analytic" elements; the quotient L^1/H^1 is the object studied.
- Cotype: a Banach-space geometry notion measuring how much averages of vectors can be controlled in norm; cotype 2 is a specific, fairly mild and well-behaved level of this. · level: research-level

<details><summary>Original abstract</summary>

We prove that for every subdiagonal algebra in an arbitrary von Neumann algebra $M$, the associated Hardy quotient $L^1(M)/H^1(M)$ has cotype $2$. This answers questions posed by Randrianantoanina (1998) and by Pisier and Xu (2003).

</details>

### [Solidity and ultrapowers of tracial von Neumann algebras](https://arxiv.org/abs/2612.01201)
*Xinyan Cao* · `math.OA` · arXiv:2612.01201v1 · relevance 0.22

- **In one sentence**: The paper studies solidity and semisolidity of II_1 factors and tracial von Neumann algebras, their behaviour under taking ultrapowers, and related rigidity properties of subfactors.
- **In plain words**: This paper is about a classification-style question in the theory of operator algebras, which are infinite-dimensional analogues of matrix algebras with a notion of "trace" playing the role of averaging. The authors ask whether a structural property called solidity can be checked using a single "ultrapower" construction instead of all of them, and how that property constrains smaller pieces sitting inside such algebras. The text reports that the answers are yes for several of these questions, and it also gives an example of an algebra that fails to be solid while still having a specific rigidity feature.
- **Why it matters**: The results sharpen the relationships between solidity, semisolidity, and their ultrapower versions, which are central tools for deciding when subalgebras of these algebras are rigid. The text does not discuss applications beyond this area, so its wider significance is uncertain to me.
- **Background needed**: - Von Neumann algebra: a self-adjoint algebra of bounded operators on a Hilbert space, the setting for quantum probability and operator theory.
- II_1 factor: a von Neumann algebra with a faithful, finite trace that has no nontrivial centre and no minimal projections in the usual sense; a continuous, "infinite-dimensional matrix" type object.
- Tracial von Neumann algebra: a von Neumann algebra equipped with a faithful normal tracial state, which gives a way to measure size and define a 2-norm.
- Amenable vs nonamenable: a loose notion of "averageable" symmetry; amenable algebras are the tame ones, nonamenable ones are the more rigid, complicated ones.
- Solidity and semisolidity: structural properties saying that the relative commutant or certain subalgebras are amenable in a controlled way.
- Ultrapower (with respect to a free ultrafilter): a limit construction that builds a larger algebra from a sequence of copies, used to test properties "at infinity".
- Subfactor and weak spectral gap: a smaller II_1 factor inside a larger one, and a rigidity condition on how its unitaries behave. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we first prove that a type $\mathrm{II}_1$ factor is solid if and only if it is $\omega$-solid for any free ultrafilter $\omega$ on $\N$. We also prove that semisolidity and $\omega$-semisolidity are equivalent for tracial von Neumann algebras. Among $\mathrm{II}_1$ factors with separable predual, we show that unitary orbits of embeddings of nonamenable factors into solid factors are closed in the pointwise $\|\cdot\|_2$-topology and that every unital nonamenable subfactor of a solid factor has weak spectral gap. Finally, we construct a non-solid type $\mathrm{II}_1$ factor $M$ such that for every nonzero projection $p\in M$, each irreducible nonamenable subfactor of $pMp$ remains irreducible in $(pMp)^\omega$.

</details>

## Algebra

### [Stable wildness and tame quotients of free metabelian Lie algebras](https://arxiv.org/abs/2612.01590)
*Alexei G. Miasnikov, Ivan P. Shestakov* · `math.RA` · arXiv:2612.01590v1 · relevance 0.17

- **In one sentence**: The paper defines a GL(V)-equivariant invariant ω from IA automorphisms of the free metabelian Lie algebra M_n to Λ²V, uses it to detect stably wild automorphisms, and identifies the quotient of IA automorphisms by tame ones with Λ²V for n ≥ 5.
- **In plain words**: This paper studies symmetry-like transformations of a particular algebraic structure built from n letters, the free metabelian Lie algebra, and asks which of them can be built from simple elementary steps ("tame") and which cannot ("wild"). The authors attach to each transformation an invariant, an element of a fixed vector space, that is zero exactly when the transformation is tame in a stable sense. Using this invariant, they show that certain specific transformations are wild, and that for n at least 5 the wild part is exactly measured by that vector space.
- **Why it matters**: Whether an automorphism is tame is a classical, hard question in algebra, and the paper gives a computable invariant that settles many cases, including showing that some explicit maps are not tame and that lifting to a larger solvable Lie algebra is possible only for tame maps. The connections to group and algebra automorphism theory are stated in the text, but the wider significance beyond this specialist setting is not something the text itself establishes.
- **Background needed**: - Lie algebra: a vector space with a bracket operation [x,y] satisfying antisymmetry and the Jacobi identity; "free" means generated by letters with no extra relations.
- Metabelian: the commutator of commutators vanishes (the algebra is two steps from abelian).
- Automorphism: a structure-preserving bijection of an algebra onto itself; IA automorphisms act trivially on the abelianization V = M_n/M_n'.
- Tame: generated by a standard set of elementary automorphisms; wild: not so generated.
- Stably tame: remains tame after adding extra free generators.
- Equivariant homomorphism: a map that commutes with the linear change-of-basis action GL(V).
- Exterior square Λ²V: a standard vector-space construction built from V.
- K_1 class and Fox Jacobian: algebraic tools for measuring the invariant; not needed in detail for the main message.
- Derived length: how many nested commutator steps until the algebra becomes abelian. · level: research-level

<details><summary>Original abstract</summary>

Let $M_n$ be the free metabelian Lie algebra of rank $n$ over a field $F$, and let $V=M_n/M_n'$. To every IA automorphism $\varphi$ of $M_n$ we attach an element $\omega(\varphi)\in\Lambda_F^2V$: the trace of a relative $K_1$ class of a noncommutative Fox Jacobian whose coefficient algebra has square-zero commutator ideal. The map $\omega$ is a $GL(V)$-equivariant homomorphism, vanishes on tame automorphisms, and is compatible with adjoining free generators. Consequently the cubic Chein automorphism $w\mapsto w+[[t,z],w]$, fixing the other free generators, is stably wild for every $n\geq 3$, and so is the four-variable Lie analogue of Anick's automorphism. An exponential automorphism $exp(\operatorname{ad}m)$ has invariant $-(n-1)m_2$, where $m_2$ is the quadratic component of $m$. For $n\geq 5$, explicit finite commutator identities together with Umirbaev's generation theorem show that $\omega$ identifies the quotient of IA automorphisms by tame IA automorphisms with $(\Lambda_F^2V,+)$; in particular, $exp(\operatorname{ad}m)$ is then tame exactly when $(n-1)m_2=0$. In every rank, an automorphism is stably tame if and only if $\omega$ vanishes on its IA part; for $n\geq 5$ every primitive element of $M_n$ is tame, whereas some primitive systems of $n-1$ elements are not. For free Lie algebras and free metabelian groups the analogous invariants vanish identically, and $\omega$ obstructs lifting automorphisms of $M_n$ already to the free solvable Lie algebra of derived length three; for $n\geq 5$, an automorphism of $M_n$ lifts to that algebra if and only if it is tame. Finally, for $n\geq 4$ we approximate the cubic Chein automorphism to every finite degree by words of eight elementary automorphisms, all fixing $t$ and $z$. All results hold over arbitrary fields.

</details>

### [Brauer's problem 21](https://arxiv.org/abs/2612.02126)
*Xiang Fan* · `math.GR` · arXiv:2612.02126v1 · relevance 0.14

- **In one sentence**: The paper gives an explicit bound on the order of defect groups of a finite group block in terms of its number of ordinary irreducible characters (answering Brauer's Problem 21), and proves the Hethelyi–Külshammer conjecture for primes p ≥ 14401.
- **In plain words**: This is about the internal structure of finite symmetry-like groups, studied through modular representation theory, which splits a group's behaviour into pieces called blocks. The paper shows that if a block has only a given number of basic "character" building blocks, then its defect groups (a measure of how much prime-power symmetry it carries) cannot be too large, and it gives an explicit size limit. It also proves a lower bound on how many such characters a block must have when its defect is positive, for sufficiently large primes.
- **Why it matters**: Brauer's problems are a long-standing list of central questions in representation theory, so settling one with an explicit bound is a meaningful step. The text does not describe wider applications, so its reach beyond this area is unclear.
- **Background needed**: - Finite group: a group with finitely many elements, such as the symmetries of a finite object.
- Prime p and p-groups: groups whose size is a power of a prime p.
- Block: an indivisible piece of a group's modular representation theory, grouping related representations.
- Defect group: a p-subgroup attached to a block that measures its p-part "size".
- Ordinary irreducible characters: basic building blocks of how a group acts as linear transformations over the complex numbers.
- Brauer's problems: a list of open questions posed by Richard Brauer that guide the field.
- Hethelyi–Külshammer conjecture: a proposed lower bound on the number of characters in a block of positive defect, here given as 2√(p−1).
- Quasisimple groups and primitive linear groups: standard building-block families of finite groups used in the proof. · level: research-level

<details><summary>Original abstract</summary>

For a block of a finite group, we bound the order of its defect groups explicitly in terms of the number of its ordinary irreducible characters, answering Brauer's Problem~21. We also establish the H\'ethelyi--K\"ulshammer conjecture for $p\geqslant14401$: every $p$-block of positive defect contains at least $2\sqrt{p-1}$ ordinary irreducible characters. The proof uses primitive linear groups and blocks of quasisimple groups.

</details>

## Representation theory

### [On the structure of simple and Verma modules for the tetrahedron small quantum group](https://arxiv.org/abs/2612.00259)
*Juan David Ferreira, Agust\'in Garc\'ia Iglesias* · `math.QA` · arXiv:2612.00259v1 · relevance 0.16

- **In one sentence**: The paper computes dimensions, Hilbert series, graded characters, Verma module structure and blocks for the 56 simple modules of the small quantum group of the tetrahedron rack (a Drinfeld double built from a 72-dimensional Nichols algebra over F_4 ⋊ C_6), and shows a weight permutation is induced by a braided autoequivalence.
- **In plain words**: This is a specialist paper on the symmetry-like structure of a particular algebra built from a small finite "tetrahedron" combinatorial object, which arises in the study of quantum groups and Hopf algebras. The authors work out the sizes and shape-patterns of all 56 basic building-block representations of this algebra, and sort the larger "Verma" representations into groups (blocks) that cannot be separated from one another. They also show that a certain rearrangement of labels is explained by a structure-preserving symmetry of the associated category.
- **Why it matters**: The paper gives a concrete, fully computed example of representation theory for a non-trivial finite-dimensional Hopf algebra, and it provides GAP algorithms that the authors say can be reused for other examples. Its link to wider work is through braided autoequivalences and the classification of such categories, but the text does not claim broader consequences beyond this example.
- **Background needed**: - Representation: a way of letting an algebra act on a vector space; simple (irreducible) modules are the smallest such building blocks.
- Quantum group / Hopf algebra: an algebraic structure generalising symmetry groups, used in the algebra of quantum symmetries.
- Nichols algebra and rack: combinatorial data (here the tetrahedron rack) used to build Hopf algebras.
- Drinfeld double: a standard construction producing a Hopf algebra whose modules form a braided category.
- Hilbert series and graded character: generating functions that record dimensions by degree and weight.
- Verma module and blocks: standard building blocks of highest-weight-type theory; blocks are indecomposable pieces of the category.
- Braided autoequivalence: a self-equivalence of a braided monoidal category that preserves its braiding.
- GAP: a computer algebra system used for the computations. · level: research-level

<details><summary>Original abstract</summary>

We study the irreducible representations of the small quantum group attached to the tetrahedron rack, namely the Drinfeld double of the bosonization of the $72$-dimensional Nichols algebra $\mathfrak{B}(\operatorname{Aff}(4,\omega),-1)$ over $G=\mathbb{F}_4\rtimes C_6$. We compute the dimensions, Hilbert series and graded characters of its $56$ simple modules and show that all the Hilbert series are palindromic. We express the characters of the Verma modules as $\mathbb{Z}_{\ge0}[q^{-1}]$-combinations of shifted irreducible characters, which yields the blocks of the representation category. Finally, we show that the permutation of the weights sending the top weight of each simple module to its bottom weight is induced by a braided autoequivalence of the category of $\mathrm{D}(\Bbbk G)$-modules. Along the way we survey the algebraic framework, propose a systematic approach to these computations, and provide GAP algorithms that can be applied to other examples.

</details>

### [Classification of spherical nilcones](https://arxiv.org/abs/2612.01908)
*Eric Yen-Yo Chen* · `math.RT` · arXiv:2612.01908v1 · relevance 0.10

- **In one sentence**: The paper classifies the irreducible representations V of a semisimple group G' (complexified, with an extra scalar G_m factor) for which the nilcone N(V) is a spherical G-variety.
- **In plain words**: The paper studies a geometric object built from a symmetry group acting on a vector space: the set of "nilpotent" vectors, meaning those that collapse to zero under repeated application of the group's action. It asks for which symmetry actions this set has a particularly tidy structure, called sphericity, where the group has a dense orbit of a special kind. The text states that the authors determine exactly which cases have this property.
- **Why it matters**: The motivation given is automorphic period computations in relative Langlands duality, a large program in number theory that links symmetry groups to prime-number-type data. The text does not say more about specific applications, so any wider connection should be treated as the authors' stated motivation rather than established results.
- **Background needed**: - Semisimple group over the complex numbers: a symmetry group of matrices with no abelian "solvable" part, the basic building block of Lie theory.
- Irreducible representation: a basic, non-decomposable way the group acts on a vector space.
- Nilcone: the set of vectors in the representation whose orbit closure contains zero (nilpotent elements).
- Spherical variety: a space with a group action that has an open orbit of a Borel subgroup (a maximal solvable subgroup), a notion of "almost homogeneous" symmetry.
- G_m: the multiplicative group of nonzero scalars, here acting by scalar multiplication.
- Relative Langlands duality and automorphic periods: research program in number theory relating symmetry groups to L-functions and period integrals. · level: research-level

<details><summary>Original abstract</summary>

Let $G'$ be a semisimple group over $\mathbf{C}$, $V$ an irreducible representation of $G'$, and $G = G' \cdot \mathbf{G}_m$, with $\mathbf{G}_m$ acting on $V$ by scalars. Motivated by automorphic period computations in relative Langlands duality, we determine when the nilcone $\mathcal{N}(V)$ is a spherical $G$-variety.

</details>

## Number theory

### [Moments of the number of integral points on quadratic twists of elliptic curves](https://arxiv.org/abs/2612.01601)
*Seokhyun Choi* · `math.NT` · arXiv:2612.01601v1 · relevance 0.21

- **In one sentence**: The paper studies moments of the number of integral points on the quadratic twists of a fixed elliptic curve over Q, proving that the analytic rank one contribution to each fixed moment vanishes in the limit, unconditionally for the family excluding rational 2-torsion and conditionally on Goldfeld's conjecture for the full family.
- **In plain words**: The paper looks at a family of curves built by rescaling one fixed curve with a number D, and asks how many whole-number points these curves have on average. It shows that the part of that average coming from curves with exactly one independent rational point (the "analytic rank one" part) goes to zero as the family grows. It also gives results about counting such points in given size ranges.
- **Why it matters**: Counting points on families of curves is a central theme in number theory, and results about averages over families bear on conjectures such as Goldfeld's about how often ranks are zero or one. The text does not say more about wider applications, so the wider significance is uncertain.
- **Background needed**: - Elliptic curve: a smooth cubic curve y^2 = x^3 + Ax + B, whose rational points form a finite-generated group.
- Rational points and integral points: points with rational coordinates, and those with whole-number coordinates.
- Quadratic twist: a related curve E_D obtained by rescaling by a number D; varying D gives a family.
- Rank: the number of independent rational points of infinite order; rank zero and rank one are the simplest cases.
- Analytic rank: a value from the L-function of the curve that is conjectured to equal the rank.
- Moments: averages of a quantity raised to a fixed power, taken over a family.
- Goldfeld's conjecture: a conjecture that in a typical quadratic twist family, half the curves have rank zero and half have rank one.
- 2-torsion: points of order 2 on the curve; these are excluded in the unconditional result. · level: research-level

<details><summary>Original abstract</summary>

We study moments of the number of integral points on the quadratic twists $E_D : y^2=x^3+D^2Ax+D^3B$ of a fixed elliptic curve $E:y^2=x^3+Ax+B$ over $\mathbb{Q}$. Excluding rational $2$-torsion points, we prove that the analytic rank one contribution to every fixed moment tends to zero. Under Goldfeld's conjecture, we prove the same conclusion over the full family. We also estimate moments of the number of integral points in prescribed height ranges.

</details>

### [L-functions from nothing](https://arxiv.org/abs/2612.02193)
*Andrew R. Booker, Andrew V. Sutherland* · `math.NT` · arXiv:2612.02193v1 · relevance 0.17

- **In one sentence**: The paper refines the Farmer–Koutsoliotas–Lemurell method for enumerating L-functions of abelian surfaces over Q with small conductor, giving a complete list up to conductor 1500 under standard conjectures and partial results up to 3125, including a proof that exactly two isogeny classes of modular abelian surfaces have good reduction outside {7}.
- **In plain words**: The paper is about cataloguing a specific family of mathematical objects, called L-functions, that are tied to two-dimensional shapes defined by polynomial equations over the rational numbers. The authors improve an existing computer-assisted search method and use it to list all such objects with a "conductor" (a number measuring how simple their arithmetic behaviour is) up to 1500, with partial coverage up to 3125. One specific result stated in the text is that exactly two such surfaces arise from modular forms and are unramified everywhere except at the prime 7.
- **Why it matters**: Lists like this are used to test and find patterns in conjectures about L-functions and modularity, which sit at the centre of modern number theory. The text does not say more specifically what follow-on work it feeds into, and the completeness claims depend on standard conjectures that are assumed rather than proven.
- **Background needed**: - Rational numbers (Q): fractions; the setting for the problem.
- Abelian surface: a two-dimensional geometric object (a higher-dimensional analogue of a torus) defined by polynomial equations.
- Conductor: an integer that measures how much a object's arithmetic deviates from being "nice" at each prime; small conductor means simpler behaviour.
- L-function: an infinite series built from counting solutions to equations modulo primes; it encodes arithmetic information about the object.
- Good reduction outside {p}: the object's equations stay well-behaved modulo every prime except p.
- Isogeny class: a group of objects that are related by maps preserving their arithmetic structure; counting classes avoids double-counting.
- Modular: the L-function matches one coming from a modular form, a symmetric function on the complex plane.
- Standard conjectures: widely believed but unproven statements the completeness results rely on. · level: research-level

<details><summary>Original abstract</summary>

We make several improvements to the method of Farmer, Koutsoliotas, and Lemurell for enumerating L-functions associated to abelian surfaces over Q of small conductor. Subject to standard conjectures, we provide a complete enumeration for all conductors N <= 1500, and partial results for some N as large as 3125. In particular, we prove that there are exactly two isogeny classes of modular abelian surfaces with good reduction outside of {7}.

</details>

## Algebraic geometry

### [Finite generation of Cox rings of Kontsevich spaces of rational quartics](https://arxiv.org/abs/2612.02266)
*Alex Massarenti* · `math.AG` · arXiv:2612.02266v1 · relevance 0.20

- **In one sentence**: The paper proves that the Cox ring of the Kontsevich moduli space of degree-4 rational curves in P^r is finitely generated for every r ≥ 1, by showing these spaces are of Fano type (Mori dream spaces with log terminal total coordinate spaces).
- **In plain words**: The paper studies a geometric space that catalogues all the rational curves of a given degree (here degree 4) drawn in projective space of dimension r. It shows that a certain algebraic "bookkeeping ring" attached to this space, called its Cox ring, can be described by a finite list of generators, for every dimension r. The text is a short abstract, so the detailed method is not visible here.
- **Why it matters**: Finite generation of Cox rings is a strong structural property that makes a space much easier to analyze, and this result extends it to a family of moduli spaces for all dimensions. The text does not say what further consequences follow, so its wider significance beyond this family is unclear from the abstract alone.
- **Background needed**: - Moduli space: a space whose points each represent a geometric object of a given type (here, rational curves of degree 4 in projective space P^r).
- Projective space P^r: the standard space of lines, planes and higher analogues used in geometry.
- Rational curve: a curve that can be parametrized by a single rational function; degree 4 means it has degree 4 in the ambient space.
- Cox ring: an algebraic ring built from a variety that encodes its divisors and symmetries; a variety is studied through it.
- Finitely generated: the ring can be built from a finite list of elements.
- Mori dream space: a variety whose Cox ring is finitely generated, so its birational behaviour is well-controlled.
- Fano type and log terminal singularities: technical conditions on the singularities of a variety that, here, guarantee the finiteness property. · level: research-level

<details><summary>Original abstract</summary>

We prove that the Cox ring of the Kontsevich moduli space $\overline M_{0,0}(\mathbb{P}^r,4)$ is finitely generated for every $r\ge1$. More precisely, these spaces are of Fano type; that is, they are Mori dream spaces and their total coordinate spaces have log terminal singularities.

</details>

### [The categorical Hilbert square and the two double EPW sextics of a Gushel-Mukai fourfold](https://arxiv.org/abs/2612.00526)
*Lucas Li Bassi* · `math.AG` · arXiv:2612.00526v1 · relevance 0.17

- **In one sentence**: The paper shows that the derived category of each smooth double EPW sextic attached to an ordinary Gushel-Mukai fourfold is equivalent to the categorical Hilbert square of the fourfold's Kuznetsov component, realizes these covers as moduli spaces of stable objects, and builds Fourier-Mukai equivalences between such covers, including one for some discriminant-twenty fourfolds that has no vector bundle kernel in degree zero.
- **In plain words**: The paper studies a fourfold (a four-dimensional shape of the kind studied in algebraic geometry) of a special type called a Gushel-Mukai fourfold, which has two associated smooth "covers," which are related spaces built from it. The authors show that the mathematical description of each cover matches a construction called the categorical Hilbert square, built from a smaller piece of the fourfold's structure. They also show that each cover can be described as a space of stable objects, meaning a family of well-behaved mathematical objects indexed by a parameter space.
- **Why it matters**: It links two different ways of encoding the same geometry, the derived category view and the moduli-space view, and gives a new kind of equivalence between related spaces. The text does not say how far these results reach beyond this family of fourfolds, so the wider significance is uncertain.
- **Background needed**: - Algebraic variety: a space defined by polynomial equations; a fourfold is one of complex dimension four.
- Derived category: a large algebraic bookkeeping structure that records the objects of a variety and their relations; two varieties with equivalent derived categories share deep geometric properties.
- Kuznetsov component: a piece of the derived category of a Fano fourfold, carrying much of its information.
- Gushel-Mukai fourfold: a specific class of Fano fourfolds, defined as intersections inside a Grassmannian.
- EPW sextic: a hyperkähler (special symplectic) variety of dimension four, here a double cover of a sextic-type space.
- Moduli space of stable objects: a parameter space whose points are well-behaved objects, such as sheaves, under a chosen stability condition.
- Fourier-Mukai equivalence: a standard transform that identifies two derived categories; a vector bundle kernel is a simpler, specific form of this transform.
- Discriminant: an integer invariant of the lattice of algebraic classes attached to the fourfold. · level: research-level

<details><summary>Original abstract</summary>

A smooth ordinary complex Gushel-Mukai fourfold determines two double EPW sextics. We show that the derived category of each smooth cover is equivalent to the categorical Hilbert square of the Kuznetsov component of the fourfold. We realize each such cover, with its hyperplane polarization, as a moduli space of stable objects. When both covers are smooth, the same stability condition realizes both. More generally, for every primitive algebraic Mukai class v of square two and every v-generic stability condition in the distinguished component, we construct an untwisted Fourier-Mukai equivalence from the derived category of the moduli space to the categorical Hilbert square. It sends the ideal of each point to the determinant-normalized equivariant square of the corresponding stable object. For some fourfolds of discriminant twenty, a suitable choice of stability condition and phase lifts gives an equivalence between the smooth covers that admits no vector bundle kernel in degree zero and hence differs from the known rank-eight transform.

</details>

## Topology

### [Decomposing Persistence Modules Efficiently in Theory and Practice](https://arxiv.org/abs/2612.00575)
*Tamal K. Dey, Maksim Lavrenko* · `math.AT` · arXiv:2612.00575v1 · relevance 0.20

- **In one sentence**: The paper gives polynomial-time preprocessing and a refined grading that let the AIDA algorithm decompose finitely generated persistence modules over a fixed finite field, with experiments reported as several times faster than the prior state of the art.
- **In plain words**: The paper is about sorting a large, tangled algebraic object, called a persistence module, into its simplest independent pieces, which is a core step in topological data analysis of shape-like data. The existing general-purpose software is slow on typical large inputs, and a faster method from the same field has a cost that grows exponentially with a parameter tied to how many relations share the same grade. The authors add polynomial-time preprocessing that splits the input and sets aside pieces that are already simple, then makes the remaining pieces easier to handle so the faster method can finish the job.
- **Why it matters**: Decomposing persistence modules is a bottleneck for software used in topological data analysis, so a speedup of the reported size could matter to practitioners. The text reports experimental speedups of several times over the state of the art, but I cannot judge from the abstract alone how broadly these gains hold across other inputs.
- **Background needed**: - Persistence module: an algebraic structure that records how topological features (such as loops or clusters) appear and disappear across a sequence of scales.
- Indecomposable: a piece that cannot be split further into smaller independent parts; a decomposition writes the module as a direct sum of such pieces.
- Presentation: a description of a module by generators (basic elements) and relations (rules they satisfy), usually given as a matrix.
- Grade: the scale or position at which a generator appears.
- Finite field: a number system with finitely many elements, here used for computation.
- Polynomial-time vs exponential: polynomial time means running cost grows at a manageable rate with input size; exponential means it grows explosively.
- Meat-Axe and AIDA: named algorithms/software; Meat-Axe is general-purpose, AIDA was designed for topological data analysis. · level: research-level

<details><summary>Original abstract</summary>

We consider the problem of computing a decomposition of a finitely generated persistence module into indecomposables from its presentation. Over a fixed finite field, a polynomial-time algorithm for the problem is known, but the existing general-purpose software (Meat-Axe) runs slowly on typical large inputs in topological data analysis (TDA). On the other hand, a recent algorithm (AIDA) designed in topological data analysis runs much faster in practice but has exponential complexity in terms of a parameter dictated by the maximum number of relations sharing a grade. This exponential dependence slows down its associated software when this parameter reaches a modest value. We propose polynomial-time preprocessing techniques that split the input module into smaller direct summands and identify summands that are already indecomposable. For each remaining summand, we compute a change of generator basis and refine its grading to make the generator grades distinct while preserving an indecomposable decomposition. Applying AIDA to the resulting anti-transposed matrices then recovers the remaining indecomposables in polynomial time. Our experiments show that this entire polynomial-time pipeline beats the state of the art severalfold.

</details>

### [Cup-length of oriented Grassmann manifolds $\widetilde G_{n,4}$](https://arxiv.org/abs/2612.00495)
*Antonije Suboti\'c* · `math.AT` · arXiv:2612.00495v1 · relevance 0.12

- **In one sentence**: The paper computes the exact Z_2-cup-length of the oriented Grassmannian G̃_{n,4} (oriented 4-planes in R^n) for every n ≥ 4.
- **In plain words**: This paper is about a geometric shape called the oriented Grassmann manifold: the space of all ways to pick a flat 4-dimensional slice through the origin of n-dimensional space, with a direction assigned to it. The author works out a precise number, the "cup-length," which measures how many nontrivial algebraic features of the shape can be multiplied together before the product vanishes. The result gives the exact value of this number for every size of ambient space with n at least 4.
- **Why it matters**: Cup-length is a standard invariant that gives lower bounds on how complicated a space is, so an exact value for this family of spaces is a concrete addition to the known calculations. The text does not say what further applications it has, so its wider significance is unclear from the text alone.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, such as a sphere or torus.
- Grassmann manifold G_{n,k}: the space of all k-dimensional flat planes through the origin in n-dimensional space; the oriented version G̃_{n,k} also records a direction (orientation) on each plane.
- Cohomology: an algebraic bookkeeping system that assigns rings of invariants to a space and detects its shape.
- Z_2 coefficients: calculations done using only the numbers 0 and 1, where 1+1=0.
- Cup product: a way of multiplying cohomology classes; the cup-length is the longest nonzero product of positive-degree classes. · level: research-level

<details><summary>Original abstract</summary>

In this paper we calculate the exact value of the $\mathbb{Z}_2$-cup-length of the Grassmann manifold $\widetilde G_{n,4}$ of oriented $4$-planes in $\mathbb R^n$ for all $n\ge 4$.

</details>

## Dynamical systems

### [Characterizations of Amenable $W^{*}$-Dynamical Systems via Furstenberg Entropy](https://arxiv.org/abs/2612.01306)
*Beomrae Jang, Hun Hee Lee, Ebrahim Samei* · `math.OA` · arXiv:2612.01306v1 · relevance 0.18

- **In one sentence**: The paper relates amenability of W*-dynamical systems (noncommutative analogues of group actions on spaces) to the maximality of their Furstenberg entropy, proving partial converses and a noncommutative counterexample.
- **In plain words**: This paper is about a question of when a mathematical system that mixes a group's symmetries with a noncommutative (quantum-style) algebra of measurements is "amenable," meaning it is well behaved in a technical averaging sense. The authors use a measure of randomness called Furstenberg entropy to test this. They show one direction holds under a stated condition on the group, and that the reverse direction can fail in the noncommutative setting, which contrasts with the classical case.
- **Why it matters**: It sharpens the link between an averaging property and a randomness measure, and it shows that a known classical equivalence does not carry over unchanged to noncommutative settings. The text does not say how far these results reach beyond this setting, so the wider significance is uncertain.
- **Background needed**: - Group action: a group (a set of symmetries) acting on a space or algebra.
- Amenability: a property of groups or actions that allows an approximately invariant averaging; central to operator algebra theory.
- W*-dynamical system: a noncommutative analogue of a measure-preserving group action, built from a von Neumann algebra (an algebra of bounded quantum-style observables).
- Crossed product: a larger algebra built from an action and a group, encoding both.
- Furstenberg entropy: a randomness or information measure for group actions, defined via a boundary (Poisson boundary) of a random walk on the group.
- Rapid decay property: a technical growth condition on a group's functions, used to control norms.
- Radon–Nikodym factor: a density-type quantity relating two states or measures. · level: research-level

<details><summary>Original abstract</summary>

We study characterizations of amenable $W^{*}$-dynamical systems via Furstenberg entropy. We first show that, if a countable discrete group has the rapid decay property, then the Furstenberg entropy of the associated crossed product is maximal. Conversely, we prove that maximality of the Furstenberg entropy implies amenability under different assumption. In contrast to the classical setting, however, we also show that the converse fails in general by constructing a genuinely noncommutative counterexample. Finally, we obtain several equivalent characterizations of the maximality of Furstenberg entropy in terms of the Poisson boundary and the noncommutative Radon--Nikodym factor.

</details>

### [A Poincar\'e-Birkhoff Theorem for Non-Convex Billiard Tables](https://arxiv.org/abs/2612.00462)
*Tobias Witt* · `math.SG` · arXiv:2612.00462v1 · relevance 0.18

- **In one sentence**: For disk-shaped billiard tables with possibly non-convex boundaries, the paper proves infinitely many primitive periodic orbits with prescribed linkings and quadratic growth under a sharp condition on a pair of intersecting 2-bounce orbits, using a generalized Morse index tied to symplectic field theory.
- **In plain words**: This paper studies balls bouncing inside a flat table with a curved edge, where the edge may bend inward as well as outward. It looks for closed paths that repeat after several bounces, and shows that under a precise condition on two special bouncing paths that cross each other, there are infinitely many such closed paths, with more bounces needed as they get more complicated. The authors say these paths differ from those the classical Poincaré-Birkhoff theorem predicts for elliptic tables.
- **Why it matters**: Periodic orbits in billiards are a standard test case for understanding how rigid or chaotic a system is, and the text indicates the result goes beyond the classical counting theorem for elliptic tables. The method links billiard geometry with holomorphic curve techniques from symplectic field theory, which may be of interest to researchers working across these areas; the text does not discuss wider applications.</why>
<parameter name="background">- Billiard table: a region in which a point-like ball moves in straight lines and reflects off the boundary with equal angles in and out.
- Periodic orbit: a path that closes on itself after some number of bounces.
- 2-bounce orbit: a path that hits the boundary twice and returns to its start.
- Convex vs non-convex boundary: convex curves bulge outward everywhere; non-convex ones have inward dips, which change the dynamics.
- Elliptic table: a table whose dynamics are regular in a specific sense, where the classical Poincaré-Birkhoff theorem guarantees some periodic orbits.
- Linking: how closed paths wind around each other or around the center of the table, which distinguishes orbits topologically.
- Morse index: a counting tool that measures how a path can be deformed, used to locate critical points of a function.
- Symplectic field theory and holomorphic curves: advanced tools from geometry used here to count and control solutions.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Consider a disk-like billiard table with smooth, possibly non-convex boundary, admitting an intersecting pair of 2-bounce orbits A and B. Under a sharp condition on the lengths and endpoint curvatures of A and B, we prove the existence of infinitely many primitive periodic orbits with prescribed linkings and quadratic growth in the number of bounce points. For elliptic billiard tables, these are distinct from the orbits predicted by the classical Poincar\'e-Birkhoff theorem. The proof builds on a generalization of the Morse index that ties the billiard geometry and holomorphic curve methods from symplectic field theory in a sharp quantitative way.

</details>

## Combinatorics

### [Ramsey theory for trees without amalgamation](https://arxiv.org/abs/2612.00253)
*Stevo Todorcevic, Spencer Unger* · `math.LO` · arXiv:2612.00253v1 · relevance 0.29

- **In one sentence**: A研究 of infinite-dimensional Ramsey theory for trees, applied to spaces of copies of the rationals and the Rado graph, with a topological characterization behind a known result on big Ramsey degrees of the rationals and an abstract Ramsey theorem for a weaker notion of Ramsey property that does not satisfy amalgamation.</one_liner>
<parameter name="plain">This paper is about Ramsey theory, the study of how order is forced to appear inside large structures. It works with tree-shaped objects and with two standard infinite structures, the rational numbers and the Rado graph. The text says the authors prove several theorems in this area, give a topological description that supports a known result about the rationals, and identify one natural case where a general Ramsey principle still holds under a weaker condition.
- **Why it matters**: The text gives only the abstract, so its importance is hard to judge from here. It appears to connect combinatorics of infinite structures with topology and with Devlin's theorem on the rationals, which is a recognized result in the field.
- **Background needed**: - Ramsey theory: in any sufficiently large structure, some regular sub-pattern must appear.
- Infinite structures: the rational numbers and the Rado graph are standard countable examples.
- Big Ramsey degrees: a count of how many distinct "types" a substructure can take under colouring; Devlin proved these are finite for the rationals.
- Amalgamation: a property saying that finite pieces can be consistently glued together; its failure is the main obstacle the paper addresses.
- Trees: branching structures used here as the basic objects for the infinite-dimensional theory. · level: research-level

<details><summary>Original abstract</summary>

We prove some theorems about the infinite dimensional Ramsey theory of trees and apply the ideas to the study of spaces of copies of the rationals and the Rado graph. We also prove a topological characterization underlying the first author's proof of Devlin's theorem that the rationals have finite big Ramsey degrees. Finally, we give a natural instance where a version of the first author's ``Abstract Ramsey Theorem" holds for a weak notion of Ramsey where underlying finite approximations fail the amalgamation axiom.

</details>

### [A new characterization of designs and an associated LP bound](https://arxiv.org/abs/2612.00648)
*Michael Kiermaier, Lukas Klawuhn* · `math.CO` · arXiv:2612.00648v1 · relevance 0.19

- **In one sentence**: The paper characterizes t-designs in regular semilattices via an averaged intersection distribution and a Cauchy--Schwarz-derived inequality system, yielding a combinatorial LP bound on simple t-design size and relating it to Delsarte's LP bound in the Delsarte-regular case.
- **In plain words**: The paper studies "designs," which are carefully balanced collections of objects (such as sets of blocks or codewords) spread so that certain overlap patterns occur evenly. The authors show that a balance condition at a given level can be checked with a single equality taken from a family of inequalities, a criterion they say appears new even for classical designs. They use this to build a bound on how large such a balanced collection can be, obtained purely by counting rather than by spectral (eigenvalue) methods.
- **Why it matters**: The result gives a counting-based route to size limits for designs, and in the Delsarte-regular setting the paper says this bound is never stronger than Delsarte's LP bound. It is also said to apply to regular semilattices that lack an association scheme structure, where spectral tools may not be available, though the text does not show how broadly it applies in practice.
- **Background needed**: - Design (t-design): a family of objects where every small group of t points, or every overlap pattern up to level t, appears equally often.
- Semilattice: a partially ordered structure of subsets, used here to organize how objects intersect.
- Intersection distribution: the fractions of pairs of objects that overlap in each possible amount.
- Cauchy--Schwarz inequality: a basic inequality bounding averages of products, used to derive the constraints.
- Linear programming (LP) bound: an upper limit on a set's size found by optimizing a linear objective under linear constraints.
- Delsarte's LP bound: a classical, spectral-method version of this kind of limit for codes and designs, based on an association scheme.
- Association scheme: a symmetric structure with eigenvalue data that the spectral method uses. · level: research-level

<details><summary>Original abstract</summary>

We study designs in regular semilattices through their averaged intersection distribution. By a Cauchy--Schwarz argument, we obtain a system of inequalities such that equality at level $t$ is equivalent to the $t$-design property. This single-equality criterion appears to be new even for classical combinatorial designs. It also leads to an entirely combinatorial linear programming bound on the size of a simple $t$-design, analogous to Delsarte's spectral bound. In the more restrictive Delsarte-regular setting, we identify the averaged intersection distribution as the $\nu$-transform of the inner distribution and relate the resulting $\nu$-distribution explicitly to Delsarte's dual distribution. This shows that Delsarte's LP bound is at least as strong as the new combinatorial bound. The latter can nevertheless yield non-elementary results and remains available for regular semilattices without an association scheme structure.

</details>

## Numerical analysis

### [Regularized Learning for Partial Differential Equations by Nonlinear-Functional Data](https://arxiv.org/abs/2612.01693)
*Qi Ye* · `math.NA` · arXiv:2612.01693v1 · relevance 0.16

- **In one sentence**: The paper extends regularized learning in Banach spaces from linear-functional data to nonlinear-functional data, proving weak* convergence of learned solutions and local error bounds, and illustrating the approach on steady-state Allen-Cahn, Lane-Emden, and Monge-Ampère PDEs.
- **In plain words**: This paper is about teaching a computer model to find solutions of equations that describe physical systems, such as heat or shape-related problems, using measurements taken at local points rather than global ones. The authors extend an existing mathematical framework so it can handle observations that come from nonlinear models, which are harder to work with than linear ones. They prove that the learned solutions converge in a specified weak sense and give bounds on how large the error can be when testing on data from different parts of a problem domain.
- **Why it matters**: Partial differential equations underpin many areas of science and engineering, so reliable learning-based methods for them matter. The text supports the mathematical claims with theorems and several example equations, but it does not report comparisons with other methods, so its practical standing is unclear from this text alone.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function to its rates of change across several variables, used to model physical processes.
- Nonlinear model: a model where outputs do not scale proportionally with inputs; contrasts with linear models.
- Banach space: a complete space of mathematical objects with a notion of size (norm), used to set up function-level analysis.
- Weak* convergence: a weaker notion of a sequence of functions approaching a limit, tested against a limited family of probes.
- Regularization: adding a penalty or constraint to a learning problem to keep solutions stable and well-behaved.
- Error bound: a guaranteed upper limit on how wrong a learned answer can be. · level: research-level

<details><summary>Original abstract</summary>

In this article, we extend the theory of regularized learning in Banach spaces from linear-functional data to nonlinear-functional data. Nonlinear-functional data are interpreted as information obtained from local observations of nonlinear models. By extending the pseudo-approximation and convergence theorems, we establish the weak* convergence of learning solutions trained on nonlinear-functional data. Moreover, we derive local error bounds for learning solutions using testing data arising from distinct subdomains of application problems. Finally, we illustrate the construction of learning solutions to nonlinear partial differential equations through several representative examples, including steady-state Allen-Cahn equations, Lane-Emden equations, and Monge-Ampere equations.

</details>

### [Improving the accuracy of the fictitious domain method in domains with embedded inclusions](https://arxiv.org/abs/2612.00346)
*Gregorio Casella, Francesco Regazzoni* · `math.NA` · arXiv:2612.00346v1 · relevance 0.16

- **In one sentence**: A new unfitted finite element method, built on the augmented boundary Lagrange multiplier fictitious domain approach, improves accuracy for elliptic problems with embedded inclusions by using a more regular extension of the solution, with well-posedness, quadrature-error estimates, and 2D/3D experiments.
- **In plain words**: This paper is about simulating physical problems, such as heat or stress flow, in a region that contains smaller embedded shapes, without building a mesh that fits exactly to their boundaries. The authors propose a modified version of an existing "fictitious domain" technique that makes the computed solution smoother in the surrounding area, which helps it stay accurate. They report that the method is simple to implement and, according to their analysis and experiments in two and three dimensions, it matches the expected accuracy better than standard versions of the technique.
- **Why it matters**: Many engineering and science simulations involve inclusions or holes inside a domain, and meshing around them is often the costly step. The work offers a possible route to more accurate results from simpler meshes, though the text alone does not show how it compares on large industrial problems.
- **Background needed**: - Finite element method: a standard way to approximate solutions of partial differential equations by splitting a region into small pieces (a mesh).
- Elliptic problems: a class of steady-state equations (such as heat distribution or elasticity without time change) that model many physical systems.
- Fictitious domain / unfitted methods: the mesh covers a simple larger region, and the shape of the embedded object is enforced through extra coupling conditions, instead of meshing its exact boundary.
- Lagrange multiplier: an extra unknown used to enforce a constraint, here the coupling on the embedded boundary.
- Saddle-point problems: systems with both primary and constraint unknowns, whose well-posedness (existence and stability of a unique solution) must be proven.
- Quadrature: numerical approximation of integrals; inexact quadrature introduces extra error, which the paper bounds.
- Convergence rate: how quickly the error shrinks as the mesh is refined. · level: research-level

<details><summary>Original abstract</summary>

We introduce a novel unfitted finite element method for elliptic problems posed on domains with embedded inclusions. Building upon the augmented boundary Lagrange multiplier fictitious domain (A-BLM/FD) approach originally developed for interface problems, the proposed approach extends the standard fictitious domain framework by enforcing a more regular extension of the solution inside the fictitious region. This property allows the method to attain optimal convergence rates in settings where classical fictitious domain formulations usually exhibit reduced accuracy. The method is simple to implement, does not require any enrichment of the finite element space, and provides an improved trade-off between computational cost and accuracy. We analyze the method within the framework of generalized saddle-point problems, establishing the well-posedness of both the continuous and discrete formulations. Two different inexact integration strategies are presented for the coupling terms, and analytical estimates for the resulting quadrature errors are derived. Although these strategies introduce additional quadrature errors, the corresponding estimates show that, for continuous piecewise linear finite elements, the global convergence of the method is not affected by the inexact integration. These theoretical findings are supported by numerical experiments in two and three dimensions, which confirm the predicted convergence behavior and demonstrate the improved accuracy of the proposed method compared with standard fictitious domain formulations.

</details>

## Logic and foundations

### [Homotopy Type Theory and Elementary $\infty$-Toposes: Proof of the Internal Language Conjecture](https://arxiv.org/abs/2612.00624)
*Yoshihiro Maruyama* · `cs.LO` · arXiv:2612.00624v1 · relevance 0.16

- **In one sentence**: The paper proves an equivalence between elementary ∞-toposes (a higher-categorical generalization of toposes) and models of homotopy type theory with enough univalent universes, via context localization, and extends this to coherent diagrams and to models with a specified universe or classifier.
- **In plain words**: This paper is about two different ways of doing mathematics: one based on geometric-style "toposes" and one based on a formal language of types in which equal things can be treated as paths between them. The authors show that these two frameworks correspond exactly, so each can be translated into the other. They also show that this correspondence works for diagrams of such structures and for versions that come with a specified "universe" of types.
- **Why it matters**: The result settles the internal language conjecture, which asks whether the type-theoretic language can fully describe these ∞-toposes, and it links abstract category theory with the foundations used in computer-checked mathematics. The abstract only states the claims, so the reach of the result beyond this specialist setting is something a reader should check in the full paper.
- **Background needed**: - Category theory: objects and structure-preserving maps between them, organized as a "category".
- ∞-category: a version where maps can have higher-dimensional "homotopies" (ways for two maps to be equal), so equalities themselves carry structure.
- Topos: a mathematical universe with logic and sets-like behavior, generalizing the category of sets and sheaves on spaces.
- Elementary ∞-topos: an axiomatic, higher-categorical version of a topos, defined by finite limits, a closure property for dependent products, and a classifier for certain maps.
- Homotopy type theory: a formal foundation in which types behave like spaces and equality is a path; univalence says equivalent types can be identified.
- Universe and classifier: a type or object whose elements stand for all small types (or maps) of a given kind.
- Internal language: the logical language that a categorical structure can interpret, and the correspondence between syntax and semantics. · level: research-level

<details><summary>Original abstract</summary>

We prove an exact correspondence between elementary $\infty$-toposes and homotopy type theory with enough univalent universes. We define an elementary $\infty$-topos as a finitely complete, locally cartesian closed $\infty$-category in which every morphism belongs to a pullback-stable class $S_p$ that is classified by a univalent morphism $p$, contains the identity of the terminal object and the relative diagonal of $p$, and is closed under composition and dependent products. Specifically, we prove that context localization induces an equivalence between the $\infty$-category of elementary $\infty$-toposes and the $\infty$-category of models of homotopy type theory with enough univalent universes. Every small coherent diagram of elementary $\infty$-toposes lifts, up to natural equivalence, to the localization of strict models. For an ordinary indexing category, a strict realization on a full sieve extends, up to objectwise weak equivalence, to a strict realization of the whole diagram. The equivalence induced by context localization extends to models with a specified universe and elementary $\infty$-toposes with a specified closed univalent classifier. The mapping space between such objects is the union of components represented by locally cartesian closed functors that preserve the specified classifier up to equivalence.

</details>

### [On a fragment of the universal theory of the real exponential field and $x^y$-integer parts of its models](https://arxiv.org/abs/2612.01938)
*Konstantin Kovalyov* · `math.LO` · arXiv:2612.01938v1 · relevance 0.13

- **In one sentence**: The paper shows that a specific axiom system T2 for real closed exponential fields captures a large fragment of the universal theory of (R, e^x), and proves a Shepherdson-type characterization of the x^y-integer parts of its models.
- **In plain words**: The paper studies a set of logical rules that describe the real numbers together with the exponential function e^x. It shows that these rules prove every true statement of a certain simple form, where the exponential appears only as e^x for one fixed variable x. It also describes which structures can arise as "integer parts" for models of these rules, in a form similar to a classical result of Shepherdson.
- **Why it matters**: The work sharpens what is known about the decidability and axiomatization of the real exponential field, a central topic in mathematical logic. It is not clear from the text whether the full universal theory is covered; the authors state this remains open.
- **Background needed**: - First-order logic: statements built from variables, quantifiers and symbols; a "universal" sentence has only "for all" quantifiers.
- Real closed field: an ordered field of real-number type where every odd-degree polynomial has a root and the field is maximal in this sense; RCF is its axiom system.
- Exponential field: a real closed field with an added exponential function exp(x) = e^x.
- Axiomatization: a finite or recursive list of rules from which all true statements of a theory can be proved.
- Integer part: in a model that is not the standard integers, the "integer-like" elements; Shepherdson's theorem describes such parts for models of arithmetic.
- Open induction (IOpen): the induction principle restricted to quantifier-free formulas.
- Bernoulli inequality: the bound (1+x)^n >= 1+nx type, generalized here. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the theory of exponential fields augmented by the axioms \[ \exp(x) \geq 1 + x + \dots + \frac{x^n}{n!} \] for each odd $n \in \mathbb N$, studied in [1], where it is denoted by $\mathsf{T_2}$. We prove that $\mathsf{T_2}$ axiomatizes a substantial fragment of the universal theory of the real exponential field $(\mathbb R, e^x)$. Namely, every true purely universal sentence in which exponentiation occurs only in subterms of the form $\exp(x)$ for a fixed variable $x$ is provable in $\mathsf{T_2}$. It remains unknown whether the universal theory of $(\mathbb R, e^x)$ is provable in $\mathsf{T_2}$. Based on this result, we establish an analogue of Shepherdson's Theorem for real closed exponential fields satisfying $\mathsf{T_2}$. Namely, the $x^y$-integer parts (that is, integer parts whose positive parts are closed under $x^y=\exp(y\log x)$) of models $\mathsf{RCF} + \mathsf{T_2}$ are exactly the models of the theory of quantifier-free induction $\mathsf{IOpen}$ together with a finite set of natural axioms for $x^y$ and a scheme of generalized Bernoulli inequalities.

</details>

## Mathematical physics

### [The single-trace BPS cohomology in 4d and 3d](https://arxiv.org/abs/2612.00271)
*Connor Behan, Davide Gaiotto* · `hep-th` · arXiv:2612.00271v1 · relevance 0.14

- **In one sentence**: The paper uses ideas from twisted holography to organize and simplify counting BPS states (protected, minimal-energy operators) in several 4d N=1 and 3d N=2 supersymmetric gauge theories, matching them to closed strings in a B-model.
- **In plain words**: The paper looks at a family of quantum field theories that have extra symmetry, and asks which of their basic building blocks sit at the lowest possible energy, where they are protected from change. Counting these states is usually a long calculation, so the authors use a geometric correspondence to organize it. At large numbers of particles and at the simplest level of approximation, they report that the counts match the string-theory description of the same systems.
- **Why it matters**: The approach offers a shortcut for a counting problem that is otherwise laborious, and the text says the results agree with known supergravity spectra for three specific theories (Leigh-Strassler, conifold and ABJM). Its wider significance beyond these checks is not established in the text.
- **Background needed**: - Gauge theory: a quantum field theory whose particles interact through symmetry-based forces, as in the Standard Model.
- Supersymmetry (N=1, N=2): an extra symmetry relating particles of different spin; the number indicates how many such symmetry generators there are.
- BPS states: special states whose energy is fixed by their charges, so they stay put as couplings change; they act as a protected census.
- Single-trace operators: gauge-invariant combinations of fields built from a single closed loop of matrix indices.
- Large N and tree level: a limit with many colors and no quantum loop corrections, where the counting simplifies.
- Holography / B-model: a correspondence that relates a field theory to a string theory on a related geometry; the B-model is one specific version of the string side.
- Superpotential and Chern-Simons couplings: terms in the theory's action that the authors match to deformations of the string background. · level: research-level

<details><summary>Original abstract</summary>

We apply ideas from twisted holography to organize and simplify the calculation of spaces of BPS states in several 4d ${\cal N}=1$ and 3d ${\cal N}=2$ gauge theories. At large $N$ and tree level, single-trace BPS operators match B-model closed strings, and superpotential and Chern-Simons couplings match deformations of the B-model background. Our results agree with the supergravity BPS spectra of the Leigh-Strassler, conifold and ABJM theories.

</details>

### [Anomaly cancellation and the existence of gauge-invariant Weyl measures on the lattice](https://arxiv.org/abs/2612.01398)
*Xing-Bo Yuan* · `hep-lat` · arXiv:2612.01398v1 · relevance 0.11

- **In one sentence**: The paper proves that, on rectangular lattice four-tori with Wilson and kernel mass set to one, a smooth, local, gauge-invariant integration measure for overlap Weyl fermions exists exactly when the cubic anomaly (including mixed terms) and Witten's SU(2) anomaly on the long-root SU(2) of each simple factor cancel, extending Craig's construction to all such spectra.
- **In plain words**: Physicists want to put "chiral" particles, which have a built-in handedness, onto a computer lattice, a grid-based stand-in for spacetime, without breaking the gauge symmetry that governs their forces. The key missing ingredient is a rule for weighting the possible field configurations, called a measure. This paper finds exactly when such a rule can be built on a lattice torus: it can be built precisely when the relevant anomalies (quantum inconsistencies in the symmetry) cancel, and the authors construct it explicitly.
- **Why it matters**: It gives a precise, checkable condition for when lattice chiral gauge theories can be defined, and it covers the Standard Model and a single 16 of Spin(10) directly. The text does not say how this bears on physical predictions, and the lattice result is restricted to specific lattices, so its broader reach is unclear from this text alone.
- **Background needed**: - Weyl fermion: a particle with a definite handedness (chirality), the basic building block of the Standard Model's matter.
- Gauge theory: a theory of forces (such as electromagnetism) built on a symmetry group; here a compact connected gauge group.
- Lattice: discretising spacetime onto a grid so calculations can be done numerically; a torus is a grid with periodic edges.
- Anomaly: a quantum inconsistency that appears when a symmetry is applied to chiral particles; if it does not cancel, the theory is inconsistent.
- Cubic and mixed anomalies: the anomaly conditions involving three gauge charges, including mixed terms across the whole Lie algebra.
- Witten's SU(2) anomaly: a global anomaly of SU(2) gauge theories with an odd number of Weyl doublets.
- Overlap fermions, Wilson parameter, kernel mass: specific lattice formulations of fermions; here they are fixed at value one.
- Integration measure: the rule that weights field configurations in the path integral.
- Locality and integrability: the measure must depend only on nearby field values and be well-defined when summed over configurations. · level: research-level

<details><summary>Original abstract</summary>

Overlap Weyl fermions define chiral gauge theories on the lattice once a smooth, local and gauge-invariant integration measure is found. L\"uscher constructed such a measure for anomaly-free abelian theories, under an additional odd-charge multiplicity assumption in sectors with magnetic flux. We show that, for every compact connected gauge group, on rectangular lattice four-tori at Wilson parameter and kernel mass one and for sufficiently smooth gauge fields, such a measure exists if and only if two anomalies cancel: the cubic anomaly on the whole Lie algebra, including its mixed terms, and Witten's $\mathrm{SU}(2)$ anomaly on the long-root $\mathrm{SU}(2)$ of every simple factor. The proof constructs the current explicitly, and its key steps do not depend on the representation: ordered colour traces control locality, and a reduction of five-dimensional histories to long-root subgroups controls integrability. Every spectrum that is anomaly-free in the continuum thus admits the lattice measure, but the converse fails: lattice tori do not detect the mixed gauge-gravitational anomaly and, when the torsion of the fundamental group is not cyclic, certain further global anomalies; for example, a trifundamental Weyl fermion admits a lattice measure on every lattice torus but is anomalous on other spacetimes. The result extends Craig's recent construction to every spectrum satisfying the two anomaly-cancellation conditions. In particular, it treats the Standard Model directly and establishes the existence of a local measure for a single $\mathbf{16}$ of $\mathrm{Spin}(10)$.

</details>

## Optimization and control

### [Super- and Quadratic-Hedging Mean-Field Games as Risk Aversion Limits of Portfolio Games](https://arxiv.org/abs/2612.00558)
*Dirk Becherer, Stefanie Hesse, Ludovic Tangpi* · `q-fin.MF` · arXiv:2612.00558v1 · relevance 0.30

- **In one sentence**: The paper defines a superhedging mean-field game and a quadratic hedging mean-field game as limiting cases of an exponential-utility portfolio-and-hedging mean-field game, and links their equilibria to McKean-Vlasov and standard backward stochastic differential equations (BSDEs).
- **In plain words**: This paper studies a large population of investors who each choose how to invest and how to hedge a financial obligation, with each investor's choices influenced by the average behaviour of everyone else. The authors look at two extreme limits of how cautious the investors are: when they become infinitely risk-averse, the game becomes a superhedging game, and when risk aversion vanishes, it becomes a quadratic hedging game. For all three versions they prove that a equilibrium exists and is unique, and they show that each equilibrium can be built by solving a simpler single-investor problem.
- **Why it matters**: The work ties together several models of competitive financial decision-making under one framework, which may help in understanding how large markets of hedging agents behave. The text does not report practical applications or numerical results, so its wider impact is uncertain.
- **Background needed**: - Mean-field game: a model where a very large number of agents each optimise while reacting to the average behaviour of the population.
- Exponential utility: a way of scoring gains and losses that captures risk aversion; a higher risk-aversion parameter means more caution.
- Hedging: taking positions that offset the risk of a liability or loss.
- Superhedging: choosing a strategy whose payoff is guaranteed to cover the obligation in every scenario.
- Backward stochastic differential equation (BSDE): an equation solved backward in time from a future target value, widely used in finance and control.
- McKean-Vlasov BSDE: a BSDE whose coefficients depend on the distribution of the solution, not just its current value.
- Supersolution: a bound that stays above the required payoff; a minimal supersolution is the smallest such bound.
- Equilibrium: a state where no agent can improve their outcome by changing strategy alone. · level: research-level

<details><summary>Original abstract</summary>

We introduce a novel superhedging mean-field game and show that it arises as an infinite risk aversion limit of a mean-field game of competitive investment and hedging under exponential utility preferences, as relevant mean-field quantities converge. In the opposite regime of vanishing risk aversion, we identify another limiting game, namely a quadratic hedging mean-field game. Moreover, we reveal a further connection between the exponential and quadratic hedging games through an analytic expansion of equilibrium strategies under liability perturbations. For each of the three games, we establish existence and uniqueness of the mean-field equilibrium. Our analysis reveals one-to-one connections between equilibria of the superhedging mean-field game, minimal supersolutions of an associated McKean-Vlasov BSDE, and minimal supersolutions of a corresponding non-McKean-Vlasov BSDE. The latter characterize the solution of an associated single-agent control problem, from which the mean-field equilibrium can be constructed directly. Analogous correspondences and single-agent characterizations are established for the other two mean-field games.

</details>

### [Optimal control of chaotic systems with state constraints and target objectives: Application to the Lorenz-63 system](https://arxiv.org/abs/2612.00789)
*Ihtisham Ul Haq, Serge Richard* · `math.OC` · arXiv:2612.00789v1 · relevance 0.22

- **In one sentence**: The paper applies optimal control with state and control constraints to the chaotic Lorenz-63 system, testing a reference-tracking formulation and two state-constraint variants (zero-triggered and early-triggered) against control simulation experiments and model predictive control.
- **In plain words**: The paper looks at how to steer a chaotic system, a system whose behaviour is very sensitive to small changes, so that it stays in a chosen region or follows a chosen path. The authors use a standard textbook model of such a system and design control rules that push it with only small nudges. They report that an "early-triggered" version of their method succeeded more often and needed smaller nudges than the alternatives they compared against.
- **Why it matters**: Keeping chaotic systems on a desired course with small corrections is a long-standing problem in control, and the comparison with model predictive control gives a concrete benchmark. The text does not show how far the results carry beyond this one simplified model, so applications elsewhere remain an open question.
- **Background needed**: - Chaotic system: a deterministic system whose long-term behaviour is hard to predict because tiny differences in starting conditions grow quickly.
- Lorenz-63: a simple three-variable set of equations, introduced to model atmospheric convection, that is a standard test case for chaos.
- Optimal control: choosing inputs that best achieve a goal (such as following a path) while minimising a cost, here the size of the control effort.
- State and control constraints: limits on where the system may go and how large the inputs may be.
- Model predictive control: a method that repeatedly plans future inputs over a short horizon and applies only the first step.
- Success rate and perturbation magnitude: the fraction of runs that achieve the goal and the size of the nudges used to do so. · level: research-level

<details><summary>Original abstract</summary>

In this work, we apply optimal control (OPC) theory with state and control constraints to the Lorenz--63 system. Firstly, we develop an OPC framework to guide the system along a reference trajectory while minimizing the control effort. Secondly, we provide an OPC setting with state and control constraints to keep the system within a desired region. We consider two state-constraint functions that correspond to zero-triggered optimal control and early-triggered optimal control. The performance of these methods is examined for different perturbation limits and control-window lengths. We also compare the success rates and perturbation magnitudes of our methods with those of control simulation experiments and model predictive control. The results show that the early-triggered optimal control increases the success rate and reduces the required perturbation magnitude.

</details>

## Statistics theory

### [Volatility of volatility and leverage under infinite-variation jumps: a square-root law](https://arxiv.org/abs/2612.00542)
*Yi Liu* · `math.ST` · arXiv:2612.00542v1 · relevance 0.13

- **In one sentence**: Minimax rates for estimating volatility of volatility and leverage of an Itô semimartingale from high-frequency data when the jump compensator is bounded in a Blumenthal-Getoor norm of index β<2, with rates depending on how the compensator may vary in time.
- **In plain words**: This paper studies how accurately two hidden features of a randomly moving price process can be estimated when it is sampled very frequently. The features are how much the price's volatility itself fluctuates, and how strongly the price and its volatility move together. The main finding is that the achievable accuracy depends on how jumpy the process is: over the standard class, the rate is n to the power -1/4 or n to the power -(2-β)/4, so jumps hurt unless β is at most 1.
- **Why it matters**: The result gives matching upper and lower bounds, so it settles the best possible accuracy for these quantities under the stated assumptions. It may matter for financial risk modelling with high-frequency data, though the text alone does not show how far the results carry beyond this setting.
- **Background needed**: - High-frequency data: many observations over a fixed time span, so n is the number of samples.
- Itô semimartingale: a continuous-time random process with drift, diffusion (continuous random wiggles) and jumps.
- Volatility: the size of the process's random fluctuations; volatility of volatility is how much that size itself varies.
- Leverage: the covariation between price moves and volatility moves.
- Blumenthal-Getoor index β: a measure of how frequent small jumps are; smaller β means jumps are less intense at small scales.
- Compensator: the predictable average part of the jump activity.
- Minimax rate: the best worst-case error rate any estimator can achieve.
- Characteristic-function estimator: a statistical method that works with the Fourier transform of the data. · level: research-level

<details><summary>Original abstract</summary>

We determine the minimax rates for estimating the volatility of volatility $\langle c,c\rangle_1$ (under a standard regularity condition on the volatility coefficients) and the leverage $\langle X,c\rangle_1$ from $n$ high-frequency observations of an It\^o semimartingale whose jump compensator is bounded in the Blumenthal-Getoor norm of index $\beta<2$. The rates depend on how the compensator may vary in time. Over the standard nonparametric class, which leaves this variation unrestricted, the minimax rate is $n^{-1/4}\vee n^{-(2-\beta)/4}$. Its jump term is the square root of the jump bias of spot-variance estimation at a fixed frequency, so the jump-free rate $n^{-1/4}$ is attained only for $\beta\le1$. If the compensator is an It\^o process this critical index rises to $3/2$, and L\'evy jumps impose no barrier. Whether the logarithm of the Jacod-Reiss rate for integrated volatility enters these rates is determined by the regularity of the compensator at the sampling scale. Jumps that react to the price within a sampling interval also show that, for indices above one, the Jacod-Reiss rate is not attainable over their general class. The lower bounds over the standard class use a hidden spot-variance shift that moves both functionals by the square root of its size, and characteristic-function estimators on blocks of class-dependent length attain the rates.

</details>

### [Central Limit Theorem for Linear Spectral Statistics of High-Dimensional Separable Covariance Matrices under General Conditions](https://arxiv.org/abs/2612.01336)
*Jinyi Ren, Xiao Han, Qing Yang et al.* · `math.ST` · arXiv:2612.01336v1 · relevance 0.09

- **In one sentence**: Proves a joint central limit theorem for linear spectral statistics of separable sample covariance matrices with only finite fourth moments, non-diagonal population matrices, and an indefinite T_2n, using a new linearization argument for Stieltjes transforms.
- **In plain words**: The paper studies large tables of random data, where the number of variables grows along with the number of observations, and asks how summary totals computed from the eigenvalues of the resulting covariance matrix behave. It shows that these totals fluctuate in a predictable bell-curve pattern, under weaker assumptions than before: the data need not be Gaussian, and the structural matrices involved need not be diagonal. Two simulation experiments are reported as checks that the theory matches numerical behaviour.
- **Why it matters**: Central limit results of this kind let statisticians attach error bars and hypothesis tests to spectral summaries of large random matrices, which matter for high-dimensional data analysis. The text does not discuss specific applications, so its practical reach beyond the theory is not established here.
- **Background needed**: - Sample covariance matrix: a matrix built from data that summarizes how variables vary together.
- Eigenvalues: the characteristic "stretching" values of a matrix; their collection is its spectrum.
- Linear spectral statistic: a sum of a fixed function applied to every eigenvalue (e.g., a trace).
- Central limit theorem: the result that suitably centred and scaled sums look approximately normal (bell-shaped).
- High-dimensional regime: the number of variables is comparable to the number of observations, so classical asymptotics can fail.
- Separable model: the data's row and column dependence are modelled by two separate matrices T_1n and T_2n.
- Fourth moment: a measure of how heavy the tails of the entries' distribution are; "finite fourth moment" is a mild tail condition.
- Stieltjes transform: an analytic tool that encodes a spectrum and is used to derive limit theorems.
- Linearization: a technique that rewrites a nonlinear matrix problem as a larger linear one, making it easier to analyse. · level: research-level

<details><summary>Original abstract</summary>

We establish a joint central limit theorem for linear spectral statistics of high-dimensional separable sample covariance matrices \[ \mathbf S_n=n^{-1}\mathbf{T}_{1n}\mathbf{X}_n\mathbf{T}_{2n}\mathbf{X}_n^*\mathbf{T}_{1n}^*. \] Our result allows for general finite fourth moments of the entries of $\mathbf X_n$ without imposing Gaussian moment-matching conditions. In addition, neither $\mathbf T_{1n}^*\mathbf T_{1n}$ nor $\mathbf T_{2n}$ is required to be diagonal, and $\mathbf T_{2n}$ may be indefinite. The proof relies on a novel linearization technique for the analysis of the Stieltjes transform. Two Monte Carlo experiments illustrate the accuracy of our theoretical results.

</details>

## Statistical methods and applications

### [Multilevel Markov Chain Monte Carlo for a Class of Partially Observed Diffusions with Noiseless Observations](https://arxiv.org/abs/2612.00241)
*Riccardo Saporiti, Fabio Nobile, Ajay Jasra* · `stat.CO` · arXiv:2612.00241v1 · relevance 0.27

- **In one sentence**: The paper develops multilevel Markov chain Monte Carlo methods, built on a particle filter from Zhumekenov et al., for Bayesian inference on partially observed diffusions observed through noiseless, low-frequency linear data, and conjectures a computational cost of O(ε^-2 log(ε)^2) for mean-square error O(ε^2).
- **In plain words**: The paper looks at a statistical estimation problem: we have a randomly evolving system (a diffusion, such as a drifting price or a moving particle) that we cannot see directly, and we only get exact readings of some function of it at widely spaced times. The authors design a computational method for estimating the most plausible values of the system's parameters and states given those readings. They state a conjecture about how much computing effort the method needs for a target accuracy, and say that numerical examples support it.
- **Why it matters**: Estimating hidden states from exact but sparse measurements is a recurring problem in finance, physics, and biology, and cost-reduction methods like multilevel estimation can matter when simulations are expensive. The result is a conjecture backed by numerical examples, not a proven theorem, so its strength should be judged accordingly.
- **Background needed**: - Diffusion: a random process that evolves continuously over time, like a jittering particle or a fluctuating asset price.
- Partially observed: only some quantities are measured, not the full state.
- Noiseless observation: the measurement is exact, with no added measurement error, which forces the hidden process onto a constrained set at observation times.
- Time-discretization: approximating a continuous process by steps in time, which introduces simulation error.
- Bayesian estimation / posterior distribution: combining prior beliefs with data to get a probability distribution over unknown parameters and states.
- Markov chain Monte Carlo (MCMC): a method that generates random samples from a complicated probability distribution by a chain of random moves.
- Particle filter: a method that tracks many weighted guesses ("particles") of a hidden state as data arrive.
- Multilevel method: combining cheap coarse approximations with fewer expensive fine ones to reduce total computing cost.
- Mean-square error and computational effort: the typical squared error of the estimate, and the total computing work needed to reach it. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we consider Bayesian estimation of partially observed diffusions and associated parameters when the data are observed at regular and low-frequency time intervals as linear and noiseless functions of the diffusion at the given time point. This problem is particularly challenging because it constrains the diffusion process, at observation times, to particular manifolds defined by the noiseless data. Moreover, in most applications one must also time-discretize the diffusion process, further complicating matters. Using the particle filter of Zhumekenov et al. (arXiv:2601.08411), we develop new multilevel Markov chain Monte Carlo algorithms to estimate expectations of the posterior distribution. We conjecture that to achieve a mean-square error in estimation of $\mathcal{O}(\epsilon^2)$ for $\epsilon>0$, the computational effort required is $\mathcal{O}(\epsilon^{-2}\log(\epsilon)^2)$. Several numerical examples support this claim.

</details>

### [Forecasting Network-Linked Functional Time Series](https://arxiv.org/abs/2612.01135)
*Wenjun Yang, Haixu Wang, Han Lin Shang et al.* · `stat.ME` · arXiv:2612.01135v1 · relevance 0.20

- **In one sentence**: Proposes a graph-temporal functional additive model (GTFAM) that forecasts collections of functional time series linked by a graph, splitting predictions into within-node temporal and cross-node graph components, with an estimation error bound and simulation and Japanese mortality experiments.
- **In plain words**: This paper looks at forecasting data where each observation is a whole curve, such as age-specific death rates, recorded over time for many connected places like neighboring regions. The authors build a model that predicts each region's future curve using both its own history and the patterns of nearby regions. Their method is shown to beat several benchmark approaches in simulations and is applied to Japanese prefecture mortality data, where it performs competitively and gives an easy-to-read breakdown of the prediction.
- **Why it matters**: Many real datasets (health, climate, economics) combine curves with geographic or network structure, and existing forecasting tools often ignore that structure. The approach is a methodological contribution; the text does not indicate its adoption beyond the presented experiments.
- **Background needed**: - Functional time series: each time point's data is an entire curve (e.g., mortality rate as a function of age), not a single number.
- Graph/network: a set of nodes (regions) with links between pairs that are neighbors or otherwise related.
- Additive model: the prediction is written as a sum of separate parts, here a within-region temporal part and a cross-region graph part, which makes the decomposition interpretable.
- Regularization: a penalty added during fitting that discourages overly complex solutions and helps the two parts capture different information.
- Estimation error bound: a mathematical guarantee on how far the estimate may be from the truth in finite samples; the text says the bound shrinks as the number of forecast time points grows, under stated assumptions. · level: research-level

<details><summary>Original abstract</summary>

Functional time series often arise in network-linked settings. A representative example is the collection of age-specific mortality curves observed over time across geographically connected regions. Each region corresponds to a node in a graph, and connections between neighboring regions represent potential dependence in the mortality patterns. We refer to collections of functional time series connected through a graph as network-linked functional time series. Existing forecasting methods, however, typically either ignore the network structure or are not designed for functional observations on a graph. To address this, we develop a graph-temporal functional additive model (GTFAM) that combines a within-node temporal component with a cross-node graph component to forecast future functional observations. Regularization encourages the two components to capture distinct predictive information. We study the finite-sample properties of the proposed estimator by establishing an estimation error bound. Under suitable assumptions, this bound decreases as the number of forecast time points increases. Simulation studies show that GTFAM improves forecasting accuracy relative to several benchmarks. In an application to Japanese prefecture-level age-specific mortality data, the model achieves competitive forecasting performance while providing an interpretable decomposition.

</details>

## AI industry news

### [Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
*Julie Bort* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.26

- **In one sentence**: Amazon Web Services (AWS) has released Ergo, its first in-house open-weight AI model, which the article presents as a U.S.-made alternative meant to keep enterprise prompts and data away from proprietary model makers.
- **In plain words**: Amazon's cloud division has put out a new AI model called Ergo, and says it is its first model built in-house that anyone can download and run. The article says the aim is to give businesses an American option that does not require them to send their questions and data to companies that keep their models private.
- **Why it matters**: Companies worry that the data they type into AI tools may be collected or reused, so a downloadable model they can run themselves could matter to them. The text is short and does not give details on how Ergo performs or how it is licensed, so its wider significance is unclear.
- **Background needed**: - "Open-weight" model: the trained model's learned settings are published, so others can download, inspect, and run it on their own computers or servers, instead of only using it through a company's website or API.
- "Proprietary" model: a model kept private by its maker, accessed only through the maker's service.
- "Prompts" and "data": the questions, instructions, and documents a user feeds into an AI system.
- "Enterprise exhaust": the article's term for the data trail a business leaves when using AI tools, such as prompts and usage information.
- AWS (Amazon Web Services): Amazon's cloud computing arm, which rents computing and software services to businesses.
- The article's framing of a "U.S. (not Chinese)" model reflects a wider competition among AI developers across countries. · level: introductory

<details><summary>Original abstract</summary>

AWS's first internally developed open weight AI model is intended to be a U.S. (not Chinese) model that will protect enterprises from sharing their prompts and data with proprietary model makers.

</details>

### [Ambani’s Jio takes aim at the U.S. enterprise AI market in $480M venture with Accenture](https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture/)
*Jagmeet Singh* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.15

- **In one sentence**: Reliance Jio and Accenture are forming a $480M venture that would use Reliance's businesses to build and test AI products and use Accenture's global customer base to sell them, with Jio reportedly targeting the U.S. enterprise AI market.
- **In plain words**: Jio, the telecom arm of India's Reliance group led by Mukesh Ambani, is teaming up with the consulting and technology firm Accenture on a joint business worth $480 million. The idea, as described, is that Reliance's own companies would serve as a testing ground for new AI tools, and Accenture's large roster of corporate clients would be the sales channel. The article's headline says the target is businesses in the United States.
- **Why it matters**: It shows how a large Indian conglomerate is trying to move into business-focused AI services in the U.S., a market where big consulting firms are already active. The article is short and gives few details, so it is unclear how the venture will work in practice or how large its returns might be.
- **Background needed**: - Reliance Industries is a large Indian conglomerate; Jio is its telecom and digital services unit, chaired by Mukesh Ambani.
- Accenture is a global consulting and IT services company that works with many large companies.
- "Enterprise AI" means AI tools sold to businesses (for example, for operations or customer work), not to consumers.
- A "venture" here means a joint business arrangement between two companies; the article does not say how ownership is split.
- The article is brief and gives no product names, timelines, or revenue figures beyond the $480M total. · level: introductory

<details><summary>Original abstract</summary>

The venture will use Reliance's businesses to develop and test AI products and tap Accenture's global customer base to sell them.

</details>

### [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)
** · `openai.com` · OpenAI News · relevance 0.14

- **In one sentence**: A short announcement says OpenAI and Amazon Web Services (AWS) are expanding their partnership to help enterprises improve cyber defenses and move AI into production use.
- **In plain words**: Two large tech companies, OpenAI (maker of ChatGPT) and Amazon's cloud division AWS, say they are widening their working relationship. The stated goals are helping businesses protect themselves against cyber threats and getting AI tools running in real day-to-day operations. The text gives no details on how this will work.
- **Why it matters**: Partnerships like this show where large AI providers and cloud hosts are putting their effort, especially into security and business adoption. The text is too thin to say what the expansion concretely includes, so its real significance is unclear.
- **Background needed**: - OpenAI develops AI models such as the GPT series behind ChatGPT.
- AWS is Amazon's cloud computing service, where companies rent computing power and software.
- "Enterprises" means large businesses and organizations.
- "Cyber defenses" means protections against hacking, data theft and similar attacks.
- "Bringing AI into production" means moving AI from testing into everyday, live use.
- re:Invent is AWS's large annual conference, where this was announced. · level: introductory

<details><summary>Original abstract</summary>

OpenAI and AWS are expanding their partnership to help enterprises strengthen cyber defenses and bring AI into production.

</details>

### [Huang defends China chip strategy, denies national security violations](https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.13

- **In one sentence**: Nvidia CEO Jensen Huang, in congressional testimony, defended his company's sales of AI chips to China and denied export-control violations, while addressing his ties to a suspected Chinese intelligence asset.
- **In plain words**: Nvidia's chief executive, Jensen Huang, told a U.S. congressional hearing that selling advanced AI chips to China was justified and that his company did not break rules limiting such exports. He also responded to questions about his relationship with someone suspected of working for Chinese intelligence. The article is brief and does not give details of the testimony beyond these points.
- **Why it matters**: Lawmakers are scrutinizing how the most powerful AI chips reach China, which bears on U.S. trade policy and national security. The article gives no detail on any formal findings or charges, so its outcome is unclear.
- **Background needed**: - Nvidia is a major maker of graphics processors (GPUs) used to train and run AI systems.
- Export controls are U.S. government rules that limit sending advanced technology to certain countries, including China, to protect national security.
- Congressional testimony is sworn or formal statements given to lawmakers during a hearing; it is not a court verdict.
- A "suspected intelligence asset" means a person believed by investigators to be secretly helping a foreign government's spy agency; the article does not establish that this is true.
- The article is a short news summary, so specifics of the allegations and Huang's full answers are not available here. · level: introductory

<details><summary>Original abstract</summary>

Nvidia CEO Jensen Huang defended selling AI chips to China in congressional testimony, denying export control violations and addressing his relationship with a suspected Chinese intelligence asset amid national security scrutiny.

</details>

### [SpaceX is planning to launch $19 billion of chips into space every year](https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.11

- **In one sentence**: A short news item reporting that SpaceX and Nvidia disclosed the chip setup planned for Elon Musk's proposed "Starmind" satellite constellation, with a headline claim of about $19 billion of chips launched into space each year.
- **In plain words**: The article is about a plan to put large numbers of computer chips into orbit as part of a future network of satellites called Starmind. According to the text, SpaceX and the chipmaker Nvidia have now said which chip arrangement they intend to use. The text itself is only two sentences long, so it gives no details on how the chips would work, how many satellites there would be, or how the figures were calculated.
- **Why it matters**: Plans to run computing hardware in orbit would be a notable shift in where AI processing happens, if they go ahead. The text is too thin to judge how realistic the plan is, so treat the headline dollar figure and the timeline as unconfirmed.
- **Background needed**: - Starmind: the name given in the article for a planned constellation (a large group of coordinated satellites); the text does not describe its purpose beyond this.
- SpaceX: the rocket and satellite company run by Elon Musk.
- Nvidia: a major maker of the graphics processors (chips) widely used to train and run AI systems.
- Chip configuration: the particular mix and arrangement of chips planned for the satellites; the article does not specify it.
- The $19 billion figure is a headline claim about yearly spending or value on chips launched; the article does not explain its basis.
- Source is a single brief news item with no quoted officials or primary documents provided. · level: introductory

<details><summary>Original abstract</summary>

SpaceX and Nvidia revealed the chip configuration for Elon Musk's future Starmind constellation.

</details>

## Model architectures and training

### [Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)](https://arxiv.org/abs/2612.00738)
*Jei Blanchard* · `cs.LG` · arXiv:2612.00738v1 · relevance 0.31

- **In one sentence**: A preliminary study of Qwen3-30B-A3B, a mixture-of-experts language model, finds that which experts are active depends mainly on the task function (reading, reasoning, writing, tool use) and secondarily on domain (math or code), measured by each expert's contribution to layer output.
- **In plain words**: Large language models are built from many smaller specialist sub-networks, and for each word only a few of them are switched on. This paper asks whether that switching follows the meaning of the text or the kind of job the model is doing. The authors gave the model 400 math and coding problems under four job types (reading, reasoning, writing, tool use), producing 1,600 runs, and tracked which specialists mattered most in each run.
- **Why it matters**: If the specialists used for a given kind of task are consistent, a system could keep only those in fast memory, which may make these models easier to run outside large data centers. The text only proposes this link as a possibility; the study itself does not test caching or memory use.
- **Background needed**: - Mixture of Experts (MoE): a model design where a router sends each token to a small subset of sub-networks called experts.
- Routing: the step that decides which experts handle a given token.
- Layer output: the result a layer passes onward; here, each expert's contribution is measured by how much it changes that output, not just how often it is picked.
- Variance explained (48% for function, 37% for domain): the share of differences in expert use accounted for by each factor.
- Expert caching: keeping frequently needed experts in fast memory so the rest can stay in slower storage.
- Preliminary report: an early write-up that has not yet been fully checked or peer reviewed. · level: research-level
- Matched keywords: mixture of experts

<details><summary>Original abstract</summary>

Mixture of Experts (MoE) language models route tokens to a subset of experts, but it is not yet clear whether routing follows the meaning of the text or what the model does with it. To investigate this, we identified and tested four common functions a model can perform when working on a problem - reading, reasoning, writing, and tool use - across two domains, mathematics (math) and programming (code). We ran Qwen3-30B-A3B on 400 problems under each of the four functions, generating 1,600 traces. We measured expert use by each expert's contribution to layer output, rather than by frequency of selection. We found that function accounted for 48% of the variation in expert use and domain for 37%; experts used for different functions within the same problem overlapped less than chance would predict, and the difference persisted for identical tokens. Our results suggest that expert use is organized by function and stable enough across items to support expert caching mechanisms, which would reduce the memory needed to serve these models outside high-performance data centers.

</details>

### [Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014)
*BoHao Chen* · `cs.AI` · arXiv:2612.02014v1 · relevance 0.28

- **In one sentence**: Proposes Architectural Post-Training (APT), which inserts new modules into a frozen pretrained reasoning LLM to change its computation structure rather than only its weights or prompts, and illustrates it with a decision head and a looped middle core.
- **In plain words**: Today, most ways of adapting AI reasoning models either adjust the model's internal numbers on new data or tweak the instructions wrapped around it, without changing how the model actually computes. This paper proposes a third route: keep the trained model's core frozen and wire in new small components that change its processing structure. The authors show two examples: one that makes a model decide quickly over a few options instead of writing long step-by-step reasoning, and one that loops a middle section of the model several times to do more hidden computation.
- **Why it matters**: It reframes post-training around changing the architecture, which could make it cheaper to give an existing model new capabilities. The text is a position-style proposal with two examples and a planned evaluation protocol, so it does not yet show measured gains in the excerpt provided, and the strength of the claim should be judged once results are available.
- **Background needed**: - Pretraining: the large initial training run that gives a model its general knowledge.
- Post-training: further training or tuning after pretraining, such as on task data or human feedback.
- Chain-of-thought: a model writing out intermediate reasoning steps as text, which costs many tokens.
- Tokens: the chunks of text a model reads and writes; token count is a proxy for cost and time.
- Frozen backbone: the pretrained model's weights are kept fixed while only new added parts are trained.
- Looped or recursive model: a network that reuses the same block of layers several times on its input.
- Decision head: an added output layer that scores a small set of possible actions.
- SWE-bench Verified: a public benchmark of software-engineering tasks drawn from real code repositories. · level: research-level
- Matched keywords: transformer, pretraining, architecture

<details><summary>Original abstract</summary>

Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Training (APT), a post-training paradigm whose primary free variable is the architecture rather than the data: APT rewires the pretrained computation graph in place, freezes the backbone, and trains only the inserted modules, preserving the world knowledge and behavioral conventions acquired during pretraining and post-training while costing orders of magnitude less data and compute than training a new architecture from scratch. We validate the paradigm on two model families that are otherwise trained from scratch. Attaching a decision head to a long-context reasoning model turns it into an instant decision model that emits explicit probabilities over a small action set in a single step, replacing verbose chain-of-thought generation with committed decisions. Splitting the Transformer into three stages and iterating a frozen middle core a variable number of times turns it into a looped reasoner, trading explicit chain-of-thought tokens for latent computation. These instantiations are evidence for the paradigm, not its definition. We separate the loosely related work that circulates under the "System One model" and "Recursive Language model" labels, formulate APT as constrained adaptation of new modules, specify an evaluation protocol on a public leaderboard and on SWE-bench Verified in both wall-clock time and token consumption, and provide a reference implementation.

</details>

## Machine learning theory

### [Fine-Grained Analysis of Adam's Implicit Bias Near the Minimizer Manifold](https://arxiv.org/abs/2612.00236)
*Kaixin Zhang, Haodong Wen, Xinghan Li et al.* · `cs.LG` · arXiv:2612.00236v1 · relevance 0.28

- **In one sentence**: This paper derives the limiting dynamics and implicit bias of Adam and related adaptive methods when the second-moment decay scales as 1-β2 = Θ(η^α) with 1 ≤ α < 2, extending prior work on the α = 2 regime and analyzing convergence near a manifold of loss minimizers.
- **In plain words**: Training a neural network means nudging its settings until the error is small, and many settings can achieve that. This paper studies which of those low-error settings Adam, a widely used training method, tends to settle into, and how fast it gets there. It covers a range of how Adam's internal averaging speed is tied to the step size, and it finds the typical behavior in those settings, with a special case at one boundary showing a different outcome.
- **Why it matters**: Adam is used almost everywhere in practice, yet its implicit bias (which solution it tends to pick among many) is much less understood than that of plain stochastic gradient descent. The work extends an existing characterization to a wider and more practical parameter regime, and it introduces an analysis framework for coupled processes on different timescales that may apply beyond Adam.</why>
<parameter name="background">- Loss minimizer manifold: a set of parameter settings that all fit the training data equally well, rather than a single point.
- Implicit bias: the tendency of a training algorithm to prefer certain solutions among those that fit the data.
- Sharpness: how steeply the loss curves around a solution; flatter solutions are often linked to better generalization.
- Adam: an adaptive optimizer that keeps running averages of gradients (β1) and squared gradients (β2) to scale each parameter's step.
- Learning rate η: the step size; β2 decay scaling with η controls how fast the squared-gradient average changes relative to the parameters.
- Timescales: the parameters and Adam's preconditioner move at different speeds, which makes analysis harder.
- Stochastic differential equation limits: continuous-time approximations of noisy training, used to describe long-run behavior as η shrinks.</background>
<parameter name="difficulty">research-level
- Matched keywords: implicit bias

<details><summary>Original abstract</summary>

The implicit bias of stochastic gradient descent (SGD) has been widely studied. But the implicit bias of Adam, one of the most widely used adaptive gradient methods (AGMs), remains less well understood. A key difficulty is that the model parameters and the adaptive preconditioner evolve on different timescales, depending on how $1-\beta_2$ scales with the learning rate $\eta$, where $\beta_2$ is the second-moment decay coefficient. Under the scaling $1-\beta_2=\Theta(\eta^2)$, termed the "2-scheme", Li et al. (2025) characterized Adam's dynamics near a manifold of loss minimizers and showed that Adam implicitly reduces a form of sharpness different from that associated with SGD. In practice, however, $1-\beta_2$ can be much larger than $\eta^2$, motivating the study of the scaling $1-\beta_2=\Theta(\eta^\alpha)$ with $\alpha < 2$. In this work, we resolve the case where $1 \leq \alpha < 2$. We derive the limiting dynamics of AGMs, including Adam, over $O(\eta^{-2})$ iterations and characterize the resulting implicit bias with $1 \leq \alpha < 2$, along with the convergence guarantees for approaching and remaining near the minimizer manifold. Under label noise, we recover the sharpness characterization of the 2-scheme for $1 < \alpha < 2$, while an additional drift arising from third-order terms leads to a different implicit bias at $\alpha=1$. To obtain these results, we develop a new framework for analyzing coupled stochastic dynamics with multiple timescales near a manifold. Technically, this framework generalizes the ideas of Katzenberger (1991) and sheds light on the limiting behavior characterization of a broader class of stochastic processes.

</details>

### [Conformal Structure Optimisation under a Matched Guarantee](https://arxiv.org/abs/2612.00622)
*Fanyi Wu, Zihan Yu, Samuel Kaski et al.* · `cs.LG` · arXiv:2612.00622v1 · relevance 0.22

- **In one sentence**: The paper proposes a framework for Bayesian conformal prediction that builds prediction sets from highest predictive density regions of multimodal posterior predictive distributions, and compares conformal optimisation strategies under a shared PAC coverage guarantee.
- **In plain words**: Prediction tools often return a range of likely outcomes rather than a single guess, and the question is how to make that range as tight as possible while still being reliable. This paper studies a way of shaping those ranges using Bayesian models that can express several distinct possible outcomes at once. It reports that, in the four settings tested, these shapes cut the range size by up to 47%, with the biggest gains when the possible outcomes are clearly separated.
- **Why it matters**: Smaller yet still reliable prediction ranges matter wherever uncertainty must be stated, such as in medical or engineering decisions. The text does not show how the results would carry over to real applications beyond the simulated or tested settings it describes, so that link remains unclear.
- **Background needed**: - Conformal prediction: a model-agnostic method that wraps any predictor to produce sets of possible answers with a guaranteed long-run coverage rate.
- Prediction set size (efficiency): smaller sets that still meet the coverage target are better.
- Bayesian posterior predictive distribution: a probability distribution over future outcomes, obtained by combining a model with observed data.
- Highest predictive density (HPD) region: the smallest set of outcomes that holds a chosen share of the probability; it can split into several pieces when the distribution has multiple peaks (multimodal).
- PAC guarantee: a promise that coverage holds with high probability over the data sample, not just on average.
- Data splitting: dividing data into training and calibration parts, which affects both model quality and guarantee strength.
- Model misspecification: when the assumed model does not match the true data-generating process. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Conformal prediction (CP) is a widely used model-free uncertainty quantification technique that provides prediction sets with finite sample statistical coverage guarantees. While CP guarantees marginal coverage, the size and shape of its prediction sets depend on the choice of non-conformity scores and the underlying predictive model. When the underlying predictive model is complex or multimodal, incorporating the highest predictive density (HPD) regions derived from Bayesian posterior predictive distributions can give more adaptive and substantially smaller prediction sets. However, it remains unclear when and to what extent HPD regions improve CP set efficiency, and how different conformal optimisation strategies affect this improvement. Here, we provide a systematic construction and optimisation framework for Bayesian CP under multimodal predictive distribution, and study when HPD set geometry produces material efficiency gains. We also evaluate different conformal optimisation approaches under the same PAC coverage guarantee and quantify their relative efficiency across unimodal, multimodal, overlapping distributions, and under model misspecification. Across the four settings, HPD candidates reduce CP set size by up to 47%. The gain will be the most obvious when the multimodal distribution is well-separated. Our results also demonstrate that Bayesian CP-set efficiency depends jointly on HPD geometry, statistical coverage, data splitting allocation, and the characteristics of the optimisation parameters.

</details>

## Large language models

### [Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering](https://arxiv.org/abs/2612.01982)
*Aneegha Thithiesha Mahabaduge, Nisansa de Silva* · `cs.CL` · arXiv:2612.01982v1 · relevance 0.16

- **In one sentence**: A controlled comparison of sparse (BM25), dense (BGE-M3), and hybrid retrieval for retrieval-augmented question answering in Sinhala, across three datasets and three language models, with paired bootstrap significance testing and human evaluation of answers.
- **In plain words**: Language models often answer questions better when they first look up relevant passages from a document collection, a method called retrieval-augmented generation. This paper asks whether that works well for Sinhala, a language with far fewer digital resources than English. The authors tested three ways of finding passages across three Sinhala question-answering datasets and found that combining search methods generally worked best.
- **Why it matters**: Most retrieval-augmented systems are developed and tested on English, so results for lower-resource languages like Sinhala are useful for checking whether the same design choices carry over. The paper also reports that retrieval mistakes remain a major limit, which matters for anyone building question-answering tools for such languages; the text does not indicate broader impact beyond these experiments.
- **Background needed**: - Question answering: a system reads a question and produces an answer.
- Retrieval-augmented generation (RAG): before answering, the system searches a collection of texts and gives the best matches to a language model.
- Sparse retrieval (BM25): ranks documents by matching the exact words in the question.
- Dense retrieval (BGE-M3): converts text into numerical vectors so that passages with similar meaning can be found even with different wording.
- Hybrid retrieval: combines the two kinds of search.
- Oracle condition: the system is given the known correct passage, showing the best case if retrieval were perfect.
- Paired bootstrap test: a statistical method for judging whether one system's score advantage is likely real rather than chance.
- Lexical metrics: scores that count overlapping words between a system's answer and a reference answer; the paper says these can miss answer quality in Sinhala. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation (RAG) can improve question answering by providing language models with relevant external context, but its effectiveness for Sinhala remains underexplored. This study evaluates sparse, dense, and hybrid retrieval strategies for Sinhala question answering across three datasets: SQAD, SiQuAD, and SinhalaMMLU. We compare BM25, dense retrieval using BGE-M3, and hybrid retrieval, alongside no-retrieval and oracle conditions where applicable, and evaluate downstream generation using three language models. On SQAD and SiQuAD, BGE-M3 substantially outperformed BM25, while hybrid retrieval achieved the strongest overall retrieval performance. Hybrid retrieval also generally achieved the best non-oracle generation performance across all three datasets. Paired bootstrap analysis found that 87 of 126 generation-level comparisons were statistically significant, with hybrid retrieval outperforming the no-retrieval baseline in all 27 comparisons. Oracle retrieval significantly outperformed hybrid retrieval in 16 of 18 comparisons where available, indicating that retrieval errors remain an important limitation. Human evaluation further highlighted the limitations of automatic lexical metrics for Sinhala answers. These findings demonstrate the importance of retrieval quality for Sinhala RAG.

</details>

### [Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation](https://arxiv.org/abs/2612.00801)
*Wenyun Li, Guiping Cao, Xiangyuan Lan et al.* · `cs.CL` · arXiv:2612.00801v1 · relevance 0.14

- **In one sentence**: TCACS is a black-box attack that uses a topic tree and feedback-driven frontier search to extract more corpus chunks from retrieval-augmented generation (RAG) systems under a limited query budget, and the paper also tests how well defenses at different RAG stages hold up.
- **In plain words**: Many AI chatbots look up documents in a private database before they answer. This paper studies how someone could abuse that lookup step by asking many carefully chosen questions and piecing together the private text that comes back. The authors propose a method that explores a general topic tree, checks which branches seem to touch the hidden data, and focuses effort on promising areas, and they report it recovers more content than prior approaches across three datasets and three commercial systems.
- **Why it matters**: The work points to a practical privacy risk: leakage can build up gradually through ordinary-looking questions, and the authors report that defenses at different stages did not easily stop it. It matters for anyone deploying RAG systems on sensitive documents, though the text does not show how it would fare against all real-world safeguards.
- **Background needed**: - Retrieval-augmented generation (RAG): an AI model fetches passages from an external document store before writing an answer.
- Knowledge extraction attack: repeatedly querying a system to reconstruct the documents it holds, without seeing them directly.
- Black-box: the attacker sees only inputs and outputs, not the model's internals.
- Chunk Recovery Rate: the share of the private document pieces (chunks) that the attack successfully recovers.
- Shadow response: a comparison answer generated without retrieval, used to spot where the target's answer reveals retrieved content.
- Query budget: the limited number of questions an attacker can send.
- Long-tail knowledge: rare or less common content that is hard to reach by generic questions. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-augmented generation (RAG) enhances the reliability of large language models by grounding their outputs in external knowledge bases. However, the same retrieval interface can be exploited by knowledge extraction attacks (KEAs) to systematically recover sensitive corpus content. Existing KEAs often assume prior knowledge of corpus topics and lack an effective mechanism for balancing broad exploration with focused exploitation, leaving long-tail knowledge poorly covered under limited query budgets. To address these limitations, we propose Tree-Constrained Adaptive Coverage Search (TCACS), a black-box extraction framework that probes a dataset-agnostic taxonomy and uses semantic discrepancies between target and retrieval-free shadow responses to identify corpus-relevant branches. TCACS then performs feedback-aware frontier search, combining structural priors with novelty--redundancy signals to prioritize promising regions and progressively refine saturated nodes. Experiments across three datasets and three commercial RAG backbones show that TCACS achieves the best or tied-best results in 24 of 27 settings, improving the Chunk Recovery Rate by up to 12.07% over the strongest baseline. Its resilience to defenses at different RAG stages further exposes the difficulty of preventing cumulative leakage through natural interactions, highlighting practical privacy risks in deployed RAG systems.

</details>

## Computer vision

### [Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models](https://arxiv.org/abs/2612.00656)
*Hikaru Shijo, Yutaka Yoshihama, Yasunori Ishii et al.* · `cs.CV` · arXiv:2612.00656v1 · relevance 0.13

- **In one sentence**: A fine-tuning method for CLIP-style vision-language models that uses soft, LVLM-predicted concept visibility scores in a contrastive loss to suppress confident matches to attributes absent from the image, evaluated on CUB and Oxford-IIIT Pet.
- **In plain words**: AI systems that pair pictures with text can sometimes claim an image shows a feature it does not actually show, such as a bird with a red wing patch when there is none. This paper proposes a way to retrain such a model so it is penalized for matching images to features that are likely not visible. The authors report that, on two image datasets (bird species and pet breeds), this reduces these false claims while also improving classification accuracy.
- **Why it matters**: Hallucination, confidently asserting things that are not there, is a central reliability concern for vision-language models, and this paper targets it directly at the level of individual visual attributes. The text does not say how well the approach transfers beyond the two datasets it tests, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Vision-language models (such as CLIP) learn to match images and text descriptions by placing them close together in a shared numerical space.
- Zero-shot recognition means classifying images into categories without training on examples of those categories, using text labels instead.
- Contrastive learning trains a model to pull matching image-text pairs together and push mismatched pairs apart.
- Hallucination here means the model gives high confidence to attributes that are not actually in the image.
- A large vision-language model (LVLM) is a bigger model that can answer questions about images; this paper uses it to estimate how visible each concept is.
- Soft visibility means each concept gets a graded score rather than a simple yes or no.
- CUB and Oxford-IIIT Pet are standard image datasets of bird species and pet breeds. · level: intermediate

<details><summary>Original abstract</summary>

Vision-Language Models (VLMs) such as CLIP achieve strong performance in zero-shot recognition, but often suffer from hallucination, assigning high confidence to visual attributes absent from the image. This issue arises because conventional contrastive learning optimizes only relative similarity between positive and negative pairs and does not explicitly penalize alignment with absent concepts. In this work, we propose a fine-tuning framework to mitigate hallucination in VLMs. Based on concept visibility scores predicted by a large vision-language model (LVLM), we introduce a contrastive learning objective with soft concept visibility that aligns image embeddings with visually supported concepts while suppressing responses to likely invisible ones. Experiments on CUB and Oxford-IIIT Pet show that the proposed method effectively reduces hallucinated attributes while improving classification performance.

</details>

### [Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution](https://arxiv.org/abs/2612.00983)
*Luyang Xiao, Zijiu Yang, Yong Liu et al.* · `cs.CV` · arXiv:2612.00983v1 · relevance 0.12

- **In one sentence**: Proposes XSR, a one-step diffusion model for real-world image super-resolution that uses x-prediction (predicting the clean signal directly) and is distilled from a multi-step, low-resolution-guided DiT-based model, aiming to improve fidelity to the input.
- **In plain words**: This paper is about making blurry or low-quality photos sharper while staying true to the original content. Current AI methods can produce sharp-looking results but often invent textures that do not match the low-resolution input. The authors build a model that predicts the clean image directly and compresses a slow, multi-step process into a single step, and they report state-of-the-art results on several benchmarks.
- **Why it matters**: Fidelity, meaning how faithfully a restored image matches what the input actually shows, is a known tension with the perceptual sharpness that generative models provide. Single-step inference also matters for practical speed, so the approach may be of interest to people working on fast image restoration; the text alone does not show how large the gains are or how well they hold outside the reported benchmarks.
- **Background needed**: - Image super-resolution: recovering a high-resolution image from a low-resolution one.
- Diffusion models: generative models that create images by gradually removing noise, usually over many steps.
- Denoising target: a model can be trained to predict the noise, the velocity (a combined direction of change), or the clean image itself ("x-prediction").
- DiT (Diffusion Transformer): a diffusion model built on transformer attention blocks.
- LoRA adapters: small add-on weight modules that fine-tune a large model cheaply.
- Distillation: training a fast student model to mimic a slower teacher model, here reducing many steps to one.
- Fidelity vs. perceptual quality: how closely the output matches the input versus how natural it looks to a viewer. · level: research-level

<details><summary>Original abstract</summary>

Diffusion models substantially improve perceptual quality in real-world image super-resolution through rich generative priors. However, existing methods still struggle to preserve fidelity to the low-resolution input, often leading to inconsistencies in reconstructed textures. Recently, JiT has demonstrated that x-prediction, which directly predicts clean features, enables more accurate denoising than velocity prediction, offering a new perspective for improving reconstruction fidelity. Motivated by this insight, we propose XSR, a one-step x-prediction diffusion model for faithful image super-resolution. Specifically, we introduce a training-friendly three-stage training pipeline: (i) training a multi-step super-resolution model by integrating low-resolution guidance into the attention mechanism of a pre-trained DiT-based diffusion model; (ii) developing an x-Predict transformation block alongside LoRA adapters in the model, enabling it to directly predict clean features from noisy ones; and (iii) distilling the multi-step super-resolution model into a one-step super-resolution model. As a result, XSR achieves state-of-the-art performance in both reconstruction fidelity and perceptual quality across multiple benchmark datasets while enabling efficient inference with only a single diffusion step.

</details>

## Reinforcement learning

### [$\delta$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning](https://arxiv.org/abs/2612.02008)
*Thanh-Dat Truong, Huu-Thien Tran, Vinh-Tiep Nguyen et al.* · `cs.LG` · arXiv:2612.02008v1 · relevance 0.30

- **In one sentence**: The paper proposes δ-APO, a reward-based policy optimization method that adapts large multimodal models to unlabeled target domains using sequence-level rewards derived from Maximum Mean Discrepancy objectives, without a learned reward model.
- **In plain words**: Large AI models that handle both images and text often perform worse when deployed on data that looks different from their training data, and the new data has no answer labels. This paper describes a way to adjust such a model using labeled examples from the original data and unlabeled examples from the new setting. The authors report state-of-the-art results on several multimodal adaptation benchmarks, though the text does not give the detailed numbers.
- **Why it matters**: Adapting models to new settings without labels is a practical problem for deployed AI systems, so the approach may be of interest to that community. The text does not show how large the gains are or how the method compares beyond the summary claim, so its significance should be judged after reading the full experiments.
- **Background needed**: - Large multimodal models (LMMs): AI systems that take in images and text and generate text responses.
- Distribution shift: when the data a model meets at deployment differs from what it was trained on.
- Unsupervised domain adaptation: adjusting a model to a new data setting using no labels for the new data.
- Reinforcement learning and policy gradients: updating a model based on reward signals for its outputs.
- Group Relative Policy Optimization (GRPO): a training method that scores a group of sampled responses against each other rather than using a separate value model.
- Maximum Mean Discrepancy (MMD): a statistical distance that measures how different two sets of data representations are.
- Reward model: a learned scoring function; this method avoids needing one. · level: research-level
- Matched keywords: policy gradient, reward model

<details><summary>Original abstract</summary>

Large Multimodal Models (LMMs) encounter distribution shifts when deployed in environments without target response annotations. Unsupervised domain adaptation addresses this setting, but adapting variable-length responses requires feedback that guides transfer while preserving multimodal correctness. To address this problem, we propose Domain-Adaptive Policy Optimization DAPO or ($\delta$-APO), which derives sequence-level rewards from labeled source pairs and unlabeled target inputs without a learned reward model. Our $\delta$-APO approach presents two complementary signals: a domain discrepancy reward that guides target behavior toward correct source behavior, and a compatibility reward that discourages input-inconsistent alignment. Both arise as analytical witnesses of explicit Maximum Mean Discrepancy objectives over frozen reference-model representations. Group Relative Policy Optimization uses these rewards to update the LMM without human preferences or a learned value function. We establish that the dual rewards recover the adaptation policy gradient, characterize compatibility separation, and derive a target-risk bound under behavior sufficiency. Experimental results across different multimodal domain adaptation benchmarks show the State-of-the-Art (SOTA) performance of our proposed method.

</details>

### [Instability of Meta-Learning Intrinsic Rewards for Policy Gradient Reinforcement Learning](https://arxiv.org/abs/2612.00694)
*Dilith Jayakody, Domenic Rosati, Janarthanan Rajendran* · `cs.LG` · arXiv:2612.00694v1 · relevance 0.23

- **In one sentence**: The paper shows that meta-learned intrinsic rewards (LIRPG-style) can collapse policy learning in high-dimensional domains with a shared policy-value encoder, and that decoupling policy and value optimization via phasic policy gradient methods is one simple remedy.
- **In plain words**: Some AI training methods let a program learn its own "bonus" signals, called intrinsic rewards, to guide it when real rewards are rare or late. This paper finds that these learned bonuses can fail badly in complex, high-dimensional settings: when training relies on the bonuses alone, the agent's performance falls to near-random. The authors trace the cause to the bonuses changing constantly and densely, which creates large, noisy value-estimate errors that drown out the updates that should improve the agent's policy.
- **Why it matters**: Meta-learned intrinsic rewards are a growing research direction, and this paper points to a specific, reproducible failure mode in methods built on LIRPG. The proposed fix, separating the policy and value updates, is simple, though the text alone does not show how broadly it generalizes.
- **Background needed**: - Reinforcement learning: an agent learns by trying actions and getting reward signals.
- Policy gradient: a method that directly adjusts the agent's action-choosing rule based on reward.
- Extrinsic vs. intrinsic reward: real task reward from the environment vs. an internally generated bonus meant to encourage exploration or learning.
- Meta-learning: learning the learning signal itself, here the intrinsic reward function.
- Value function: a learned estimate of future reward, used to judge actions; its errors produce the "value loss."
- Shared encoder: one neural network component feeding both the policy and value networks, so their updates interact.
- Phasic policy gradient: a variant that separates policy and value training to reduce such interference. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Meta-learned intrinsic rewards are a powerful tool for shaping policy learning in reinforcement learning, particularly when extrinsic rewards are sparse, delayed, or unavailable. Learning Intrinsic Rewards for Policy Gradient (LIRPG) RL methods introduced this paradigm and serves as the foundation on which subsequent meta-learned intrinsic reward methods are built. While LIRPG and LIRPG-based methods have shown strong results in low-dimensional domains, their behavior in high-dimensional domains, where the policy and value networks use a shared encoder, remains poorly understood. In this work, we analyze meta-learned intrinsic rewards in high-dimensional domains and uncover a consistent failure mode, particularly when training with intrinsic rewards alone, where performance collapses to near-random behavior. We identify the root cause as dense, non-stationary intrinsic rewards inducing large and high-variance value losses that dominate shared encoder updates, suppressing policy learning. We further demonstrate that decoupling policy and value optimization, using existing phasic policy gradient methods, is one simple and effective approach to addressing this issue.

</details>

## AI safety and alignment

### [CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models](https://arxiv.org/abs/2612.01116)
*Saikat Mondal, Deeksha Varshney, Mamta et al.* · `cs.CL` · arXiv:2612.01116v1 · relevance 0.25

- **In one sentence**: CulturaVerse is a black-box, single-turn jailbreak framework that rewrites harmful requests using culturally grounded figurative language in six Indian languages and reports high attack success rates across 13 LLMs.
- **In plain words**: Chatbots are trained to refuse harmful requests, but people can try to get around that by rephrasing the request. This paper tests a rephrasing method that hides harmful intent inside local cultural references, symbols, and figures of speech in English, Bengali, Hindi, Marathi, Punjabi, and Urdu. The authors report that this approach got many models to comply, with some models refusing very rarely.
- **Why it matters**: It points to a gap in safety testing: defenses that work on translated or stylistically disguised prompts may miss harm expressed through culture-specific language, which matters for the many non-English users of these systems. The text does not say how these results would transfer to real-world misuse or to other cultures, so the practical reach is unclear.
- **Background needed**: - Jailbreak attack: a prompt crafted to get an AI model to ignore its safety training.
- Alignment and refusal: post-training methods that teach models to decline harmful requests.
- Black-box, single-turn: the attacker sees only inputs and outputs, and gets one message per attempt.
- Attack Success Rate (ASR): the share of attempts that produce a harmful, non-refused answer.
- Figurative language: metaphor, symbolism, and idiom, where meaning is not literal.
- Indian languages: the paper covers several widely spoken languages; the text does not describe the evaluation details beyond the headline figures. · level: intermediate
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Large language models (LLMs) are aligned through instruction tuning, preference optimization, and other post-training techniques intended to align their behavior with human values and safety policies. These techniques aim to make models refuse requests for harmful content. However, aligned LLMs still remain vulnerable to jailbreak attacks that preserve harmful intent while altering the surface form of a request. While prior work has examined multilingual jailbreaks, most approaches rely on translated prompts or generic stylistic obfuscation, and overlook harmful intent expressed through culturally grounded figurative language. In this work, we introduce CulturaVerse, the first multilingual attack framework to evaluate robustness of LLM safety alignment using culturally grounded figurative transformations across Indian languages. CulturaVerse transforms harmful queries using language-specific cultural references, symbolism, and figurative expression across English, Bengali, Hindi, Marathi, Punjabi, and Urdu. We evaluate 12 open-source and one proprietary LLMs under a black-box single-turn setting. Our experiments demonstrate that CulturaVerse significantly weaken the safety alignment across models and languages. Large models such as Gemma3-27B and Gemini2.0-Flash frequently achieve more than 93% Attack Success Rates (ASR) on average with very low refusal behavior, while models focused on Indian languages such as Krutrim-1 and Sarvam-M also exhibit substantial vulnerabilities across Indian languages

</details>

### [Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior](https://arxiv.org/abs/2612.00242)
*Daniel Vennemeyer, Saptarshi Ghosh, Yidan Jin et al.* · `cs.CL` · arXiv:2612.00242v1 · relevance 0.19

- **In one sentence**: Proposes Natural Language Dictionaries (NLD), a method that learns natural-language descriptions of sub-behaviors within a broad LLM behavior (e.g., sycophancy) via trainable soft prompts, then links each description to activation directions that track and steer it, and reports better description-direction matching, selectivity, and cross-dataset detection than PCA, sparse autoencoders, and expert taxonomies on social sycophancy, deception, and emotion.
- **In plain words**: Large language models often show a broad trait such as flattering the user, but the same trait can come in different forms, like agreeing with someone versus praising them. This paper proposes a way to automatically find a small set of plain-language labels for these separate forms and to tie each label to a pattern inside the model that can be measured and adjusted. The authors report that their labels match the internal patterns more closely than those from standard analysis tools, and that they still detect the behavior on new datasets.
- **Background needed**: - Large language models (LLMs): AI systems trained on text that generate responses.
- Sycophancy: a model telling users what they want to hear.
- Activations: the numerical values inside a model's network when it processes input.
- Steering: nudging a model's internal activations along a direction to change its behavior.
- PCA (principal component analysis): a standard method that finds the main axes of variation in data.
- Sparse autoencoders (SAEs): tools that try to break a model's internal signals into separate, interpretable features.
- Soft prompt: a learned sequence of numerical vectors used in place of written words to steer a model.
- Expert taxonomy: a human-written classification of behaviors. · level: research-level
- Matched keywords: deception, sycophancy

<details><summary>Original abstract</summary>

Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) produce descriptions that often sound plausible but fail to track their directions. We propose Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions directly from examples of the behavior. Each description starts as a trainable soft prompt that the model uses to rate how strongly a response expresses it. NLD trains these prompts so that their ratings together explain how responses with the behavior differ from one another, and then finds directions in the model's activations that track and steer each one. Across social sycophancy, deception, and emotion, NLD's descriptions consistently match their directions more closely than those of PCA and SAEs. NLD dictionaries are also more selective, as steering along one entry changes its own behavior more than the others. Finally, both NLD's descriptions and its directions detect the behavior in new datasets, matching or exceeding PCA, SAEs, and expert taxonomies.

</details>

## Interpretability

### [A Time Series is Worth 24 Features: Reading Time Series Shapes with Sparse Autoencoders](https://arxiv.org/abs/2612.01593)
*Ilya Kuleshov, Artyom Sabitov, Alexey Zaytsev* · `cs.LG` · arXiv:2612.01593v1 · relevance 0.25

- **In one sentence**: The paper trains a sparse autoencoder on a vision-language model's internal activations for time-series plots, using palette augmentations to split features into content (signal shape) and style (colour) banks, and finds the content bank carries most of the information used for question answering.
- **In plain words**: Some AI models answer questions about charts by looking at pictures of data, such as a line graph of a stock price. This paper asks which parts of the model's internal representation actually track the data's shape and which track the colours used in the plot. The authors recolour the same plots to teach a tool to separate these two kinds of variation, and then test which part the model relies on.
- **Why it matters**: Models that read charts can be swayed by cosmetic choices like colour, which matters for trusting their answers about data. The work offers a way to pull apart content from style inside a model's internals, and it may be relevant to interpretability more broadly, though the abstract alone does not show how far the method generalises.
- **Background needed**: - Vision-language model: an AI system that takes both images and text and answers questions about them.
- Time series: a sequence of measurements over time, such as daily temperatures or prices.
- Sparse autoencoder: a tool that re-expresses a model's internal signals as a small set of readable features, each ideally meaning one thing.
- Palette augmentation: redrawing the same plot with different colours to create training variation.
- Zero-out intervention: switching off a group of features and checking how much the model's answers change, to gauge how much it depends on them.
- Content vs. style bank: the two groups of features the authors aim to separate, one for the data's shape and one for its appearance. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Plots let vision-language models answer questions about time series by reading patterns such as trends, cycles, and spikes. The model sees those patterns alongside the colors used to draw them, so a simple change of palette can alter its visual representation even when the underlying signal is identical. In fact, the very features that respond to a change in the signal often respond to recoloring as well. We use palette augmentations to train a sparse autoencoder to separate these two sources of variation into content and style banks. Zero-out interventions show that the content bank carries most of the information the reconstructed model uses to answer questions about the time series, with little contribution from the style bank.

</details>

### [Exact Solutions and Topological Phase Transitions to Boolean Logic in Minimal RNNs](https://arxiv.org/abs/2611.38168)
*Damiano Anselmi* · `cs.LG` · arXiv:2611.38168v1 · relevance 0.25

- **In one sentence**: A minimal tanh RNN trained on binary addition with carry is reported to converge to exact, Boolean-like latent regions, with claimed zero-error behavior over arbitrary sequence lengths for latent dimensions d=2, 3, 4, plus a shift-and-add multiplier built on it.
- **In plain words**: The paper asks whether a small neural network that learns to add binary numbers digit by digit can end up doing the job exactly, rather than approximately. The authors report that, with a special training penalty (a "repulsive dead-zone loss"), training settles into compact regions of the network's internal state that behave like clean logic gates. They also report using this adder as a fixed building block for multiplication.
- **Why it matters**: Getting neural networks to execute exact algorithms rather than approximate them matters for interpretability and reliability, so the question is worth attention. However, the text is a single abstract with broad claims (such as "Super AI" and infinite-horizon reasoning) that go well beyond a toy addition task, so those should be treated as the authors' aspirations rather than established results.
- **Background needed**: - Recurrent neural network (RNN): a network that processes a sequence one step at a time, carrying a hidden "memory" vector between steps.
- Binary addition with carry: adding two binary numbers bit by bit, passing a carry to the next position, as in grade-school addition.
- tanh activation: a smooth squashing function that keeps values between -1 and 1.
- Latent space: the network's internal vector of numbers at each step.
- Dyadic rationals: numbers like 1/2, 3/4, 5/8, which have exact finite binary representations.
- Zero-error generalization: the claim that the network stays correct for any input length, not just the lengths seen in training.
- Arithmetic Logic Unit (ALU): the part of a processor that performs arithmetic and logic operations.
- Shift-and-add multiplication: multiplying by repeatedly shifting and adding partial results, as in long multiplication. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

The mechanistic interpretability of Recurrent Neural Networks (RNNs) executing exact algorithmic tasks remains challenging, as continuous latent spaces typically entangle logic within approximate, non-convex manifolds. We study continuous binary addition with carry using a minimal RNN with hyperbolic tangent activation. Introducing a saturated penalty---the repulsive dead-zone loss---on datasets of 256, 64, and even 16 additions, we show that the optimization landscape abruptly undergoes a topological phase transition to Boolean logic. Rather than stagnating in local minima, this transition quantizes the dynamics into compact, infinitely stable logical regions separated by a finite gap and mapped into their interiors, guaranteeing zero error over arbitrary sequence lengths. We prove exact invariance and zero-error execution in latent dimensions $d=2,3,4$. Crucially, the domain of structurally stable exact solutions includes nonempty open subsets in parameter space encompassing a dense set of dyadic rationals, ensuring that an appropriately optimized RNN inevitably converges into error-absorbing logical regions with infinite zero-error stability without requiring infinite precision. We further demonstrate hierarchical composability by using the exact neural adder as an immutable Arithmetic Logic Unit directed by a lightweight, memoryless neural controller to orchestrate sequential shift-and-add multiplication with absolute zero error over arbitrary lengths. Decomposing complex tasks into a hierarchy of topologically protected, statistically certain micro-tasks thus enables continuous dynamical systems to construct exact logical scaffolding. Serving as a proof of concept for the verticalization of AI via structurally stable neural modules, this result provides a robust path toward a "Super AI'' capable of infinite-horizon reasoning.

</details>

## AI for mathematics

### [Formal Semantics and Machine-Checked Metatheory for General Fault Trees in Lean 4](https://arxiv.org/abs/2612.02057)
*Adnan Rashid* · `cs.LO` · arXiv:2612.02057v1 · relevance 0.38

- **In one sentence**: A reusable Lean 4 formalization of Boolean semantics for general fault trees (AND, OR, NOT, NAND, NOR), with machine-checked proofs of algebraic laws, semantic equivalence, and monotonicity of positive trees, illustrated on a satellite solar-array deployment case study.
- **In plain words**: Fault trees are diagrams engineers use to work out how a combination of component failures can cause a system-level failure, such as a satellite panel that does not unfold. This paper builds a shared, computer-checked set of definitions for these diagrams inside the Lean 4 proof assistant, so that separate analyses can reuse the same foundations. The authors prove that fault trees using only the basic gates are "monotone," meaning more failures can never make the top-level failure go away, and they show the framework on a satellite solar-array deployment model.
- **Why it matters**: Safety-critical engineering relies on fault-tree analyses, and machine-checked foundations could make such analyses more trustworthy and easier to reuse. The text presents this as a framework and case study rather than a broad empirical result, so its practical impact is best judged once others build on it.
- **Background needed**: - Fault tree: a logic diagram where basic component failures are combined by AND/OR gates to predict a top-level system failure.
- Boolean logic: statements that are simply true or false; AND, OR, NOT, NAND, NOR are standard logic operations.
- Monotonicity: a property where adding more failures can only keep or trigger the top failure, never cancel it. NOT gates can break this, which is why the positive (NOT-free) fragment matters.
- Interactive theorem prover (Lean 4): software where mathematical statements and their proofs are written and checked by the computer.
- Formal semantics: a precise mathematical meaning assigned to a diagram so that its behavior can be proven rather than just argued. · level: research-level
- Matched keywords: Lean, theorem proving, theorem prover

<details><summary>Original abstract</summary>

Fault Tree Analysis (FTA) is widely used to model and analyze failure propagation in safety-critical systems. While interactive theorem proving has been applied to formalize fault-tree analyses, comparatively less attention has been devoted to reusable semantic foundations upon which multiple verified analyses can be systematically developed. This paper presents an executable semantic framework for general fault trees in the Lean 4 interactive theorem prover. The framework defines a unified abstract syntax supporting AND, OR, NOT, NAND, and NOR gates, together with Boolean semantics over finite sets of failed basic events. We develop a machine-checked metatheory covering structural properties, Boolean algebraic laws, semantic equivalence, and monotonicity. The positive fragment is characterized within the general language, and we formally prove that every positive fault tree is semantically monotone. The effectiveness of the framework is demonstrated through the formalization of a satellite solar-array mechanical deployment. The case study shows that realistic engineering fault trees can be represented, executed, and verified using the generic semantic infrastructure without requiring model-specific semantic definitions or monotonicity proofs.

</details>

### [LeanExplore Bench: A Benchmark for Lean 4 Declaration Search](https://arxiv.org/abs/2612.00494)
*Justin Asher, Pietro Pellegrino* · `cs.LG` · arXiv:2612.00494v1 · relevance 0.26

- **In one sentence**: LeanExplore Bench is a 3,200-query benchmark for evaluating search engines over Lean 4 Mathlib declarations, covering name, natural-language, formal-statement, and Zulip-derived queries, and it scores four hosted engines, a BM25 baseline, and the authors' development system Lumen.
- **In plain words**: Mathematicians who use the Lean proof assistant store many results as named entries in a large shared library called Mathlib. This paper builds a test set of 3,200 questions that people might ask to find the right entry, and uses it to compare several search tools. The authors report that the best hosted tool, Lean Finder, scored 83.4 on their ranking measure, while their own tool Lumen scored 92.5, though Lumen was tuned on the same benchmark's development split.
- **Why it matters**: Finding the right existing result is a daily bottleneck when formalizing mathematics, and a shared, public benchmark makes search tools comparable. The authors' own tool was designed on part of the benchmark, so its lead is less clear-cut than the raw number suggests; the finding that many queries have more than one correct answer also matters for fair scoring.
- **Background needed**: - Lean 4: a programming language and proof assistant in which mathematical statements and proofs are checked by computer.
- Mathlib: Lean's large community library of formalized mathematics, organized into named declarations (theorems, definitions).
- Search engine benchmark: a fixed set of queries with known correct answers, used to score tools on the same test.
- BM25: a classic keyword-matching ranking method, used here as a simple baseline.
- MRR@10 (mean reciprocal rank at 10): a score for how high the first correct answer appears in the top 10 results; higher is better.
- Lean Zulip: the Lean community's discussion forum, source of some queries. · level: intermediate
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We present LeanExplore Bench, a benchmark for search engines that index Lean 4 declarations. It consists of 3,200 queries about Mathlib, split evenly across four types of query: names and keywords; natural language; formal statements and proof states; and questions derived from Lean Zulip threads. Every query is paired with one or more Mathlib declarations that answer it. We report scores for four hosted engines, a BM25 baseline, and Lumen, the development version of LeanExplore. Among the hosted engines, Lean Finder leads with an MRR@10 of 83.4, ahead of LeanSearch at 73.6, Octo Search at 67.0, and LeanExplore at 48.4. Lumen, which we designed on the benchmark's development split and which searches the descriptions that the query writer saw, scores 92.5. A query often has correct answers beyond the declaration it was written for, and counting them raises the scores of the hosted engines by 8 to 12 points. The dataset and the code are public.

</details>

## Robotics and embodied AI

### [DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation](https://arxiv.org/abs/2612.00916)
*Yuheng Zhao, Jianshu Hu, Zhiyuan Guan et al.* · `cs.RO` · arXiv:2612.00916v1 · relevance 0.16

- **In one sentence**: DexLaWAM is a language-conditioned bimanual dexterous manipulation policy that predicts future visual features with a pretrained latent action model and uses future object poses and hand-object relations as training-time geometric supervision, reporting 42.7% overall task performance on DexJoCo.
- **In plain words**: Robots with multi-fingered hands find it hard to handle objects precisely, partly because the compressed visual summaries they learn from lose fine detail about how hands touch objects. This paper proposes a robot policy that imagines future visual features from the current scene and instruction, and during training it is also taught to predict where objects will be and how they relate to the hands. At run time it acts without needing object pose inputs, and the authors report 42.7% overall task performance on their DexJoCo bimanual benchmark, above the comparison systems pi0.5, GR00T-N1.5, and LaWAM.
- **Why it matters**: Dexterous two-handed manipulation is a hard open problem for robots, and this work suggests that adding geometric supervision to learned world models may help close the gap between coarse visual features and fine hand-object control. The text reports only one benchmark and a single headline number, so how well the gains transfer to real robots or other tasks is not shown here.
- **Background needed**: - Robot policy: a learned mapping from camera observations and instructions to motor commands.
- World model: a model that predicts how the scene will look after actions; a latent version predicts compressed features instead of raw pixels.
- Latent action model: a model that learns compact action-like codes from video, often pretrained on large egocentric (first-person) datasets.
- Dexterous manipulation: using multi-fingered hands rather than simple two-jaw grippers.
- Bimanual: using both arms or hands together.
- Action chunk: a short sequence of future actions produced at once.
- VLM (vision-language model): a model that links images and text, used here for semantic understanding.
- Object pose: an object's position and orientation in space.
- Baselines: pi0.5 and GR00T-N1.5 are other robot foundation models; LaWAM is the prior latent world-action model this builds on. · level: research-level

<details><summary>Original abstract</summary>

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature representations makes it difficult to fully model the fine details of interactions between dexterous hands and objects. To better incorporate object-awareness into action generation, we introduce DexLaWAM, a geometry-supervised latent world-action framework for language-conditioned bimanual dexterous manipulation. Building on a pretrained latent action model, the policy predicts future visual features from the current observation and instruction. A joint interaction encoder aggregates the predicted future features into compact tokens via learnable queries, which are then applied to the action expert. During policy training, future object poses and their relation with end-effectors are used as supervision for grounding the generation of tokens with geometric knowledge. Conditioned on the combination of generated visual tokens, predicted world states, and semantics from VLM, an object-aware action expert would be able to generate action chunks without explicit object pose inputs at inference time. On the bimanual tasks of DexJoCo, DexLaWAM reaches 42.7$\%$ in terms of overall task performance, significantly surpassing $\pi_{0.5}$, GR00T-N1.5, and LaWAM.

</details>

### [Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?](https://arxiv.org/abs/2612.02001)
*Simon Idoko, Arun Kumar Singh* · `cs.RO` · arXiv:2612.02001v1 · relevance 0.16

- **In one sentence**: A learned cross-entropy-method trajectory optimizer, trained with imitation and reinforcement learning only on straight roads in a lightweight simulator, transfers zero-shot to CARLA and is evaluated on Longest6 v2 and custom traffic scenarios.
- **In plain words**: Self-driving systems are usually trained in detailed, expensive simulators on many road types. This paper asks whether a well-designed control structure can make up for training in a much simpler virtual world that only has straight roads. The authors train a driving policy in that simple world, use privileged information such as exact positions and speeds of nearby vehicles, and then run it unchanged in the more realistic CARLA simulator.
- **Why it matters**: It suggests that cheaper training setups might still yield driving controllers that work on harder scenarios, which matters for the cost of developing autonomous driving systems. The text reports that the transferred policy is comparable to several baselines on the benchmark, and that preprocessing route waypoints closes much of the gap to the top methods; the broader significance beyond this benchmark is not established here.
- **Background needed**: - Autonomous driving policy: a rule or learned function that chooses steering and speed from what the car senses.
- Simulator: a virtual environment used to train and test driving software before real roads.
- CARLA: a widely used open-source driving simulator; Longest6 v2 is a benchmark of long routes in it.
- Cross-entropy method: a sampling-based optimization technique that repeatedly samples candidate plans and keeps the best ones; here it is learned.
- Imitation learning: training by copying examples from an expert driver. Reinforcement learning: training by trial and reward.
- Privileged information: exact state data (e.g., true positions of other vehicles) that a real car would not have directly.
- Zero-shot transfer: running a policy in a new environment without any further training.
- Driving score and route completion: standard CARLA metrics for how well and how far a car completes its route. · level: research-level

<details><summary>Original abstract</summary>

Autonomous driving requires policies that can handle different road layouts, traffic conditions, and the behavior of surrounding vehicles. However, training across these diverse scenarios in an advanced simulator can be computationally expensive. In this work, we investigate whether the policy structure can compensate for simplified training environments and support transfer to more complex driving conditions. We propose a structured, continuous-action driving policy modeled as a learned trajectory optimizer. Specifically, we develop a learned variant of the cross-entropy method (LCEM), trained exclusively in a lightweight simulator containing only straight roads using a combination of Imitation and Reinforcement Learning. Operating on privileged information---specifically instantaneous actor positions, velocities, and lane boundaries---the policy transfers directly to CARLA without fine-tuning. On the standard Longest6 v2 benchmark, the transferred policy achieves a driving score of 61 and 91\% route completion, with results comparable to other evaluated baselines and higher scores than Think2Drive and Roach on both metrics. Moreover, in custom scenarios involving slow-moving traffic and static parked vehicles, our approach substantially outperforms all evaluated baselines. We also discuss several factors that help or prevent the successful transfer from simple training environments to more complex CARLA scenarios. Specifically, we show that route reference waypoints play a key role -- preprocessing the agent's reference lines on Longest6 v2 improves the driving score to 68 and route completion to 98\%, leaving a five-point driving score gap to PDM-Lite and CaRL.

</details>

## Security and cryptography

### [zk-Sable: Per-Client Zero-Knowledge Proofs of Batched, Bit-Exact LLM Inference with Open Weights](https://arxiv.org/abs/2612.01392)
*Tomer Solberg* · `cs.CR` · arXiv:2612.01392v1 · relevance 0.17

- **In one sentence**: zk-Sable adds a zero-knowledge recursive layer on top of the Sable proof system so that each client of a batched, bit-exact integer LLM inference run gets a roughly 0.8 MiB proof that hides other clients' prompts and replies, with the main proof and recursion timed on RTX PRO 6000 and 8-GPU setups.
- **In plain words**: The paper addresses how a user can be shown that a publicly known AI language model really produced a given reply to a given prompt, without the proof leaking other users' conversations from the same batch. The authors wrap an existing proof system in extra layers of recursion, which means proofs that check other proofs, so each client receives a compact proof of only their own request. They report proof sizes and timings for several 32B-class models and a 45-layer model, and note that the integer-quantized version of the model is less accurate than the BF16 original.
- **Why it matters**: Verifiable AI inference, where a provider cannot quietly swap in a different model, is a live question, and this work targets the privacy gap of earlier proofs that revealed whole batches. Its security claims rest on stated assumptions (an ideal-permutation model of the hash function, Fiat-Shamir behaving as expected, and circuits matching their verifiers), so how well these hold in practice is for specialists to judge.
- **Background needed**: - Zero-knowledge proof: a way to prove a statement is true while revealing nothing beyond its truth.
- Recursive proofs: a proof that verifies another proof, used to shrink or repackage proofs in stages.
- Quantization: storing model weights as low-precision integers to make models cheaper to run; here the proved computation is the integer version, which is slightly less accurate than the original.
- Bit-exact: the proof checks the exact computed output, not an approximation.
- Batch: several users' requests processed together, so one proof covers several conversations.
- Random oracle and Fiat-Shamir: standard idealized tools that turn interactive proofs into non-interactive ones; the security claims depend on them.
- Perplexity and MMLU: standard measures of language-model quality (lower perplexity is better; MMLU is a multiple-choice knowledge test). · level: research-level

<details><summary>Original abstract</summary>

Sable proves that a committed, integer-quantized transformer produced a given reply from a given prompt, bit for bit, but its proofs are hundreds of MiB, are not zero-knowledge, and reveal every sequence of a batch. zk-Sable turns a Sable proof of a batch into a zero-knowledge proof of about 0.8 MiB per client, which reveals that client's own statement and hides the other clients' prompts and replies, the trace and the main proof; the model and its weights are public. Two recursive layers in Sable's proof system prove the main verifier, then the first layer's verifier and the batch statement; a third proves the second's verifier in zero knowledge. We prove the final layer statistical zero-knowledge (honest-verifier; non-interactive in the programmable random-oracle model; computational as implemented with ChaCha20) and knowledge sound in the random-oracle model. Each layer's round-by-round soundness error is at most 2^-103.4 per hash evaluation, and the composition's 2^-101.4 in an ideal-permutation model of Poseidon2, assuming that the recorded circuits compute their verifiers, which we test, and that Fiat-Shamir keeps the per-layer bound for the main proof and the inner layers. On one RTX PRO 6000 GPU, for Qwen2.5-32B, Qwen3-32B and Qwen3-30B-A3B with up to four sequences of 4,096 tokens or one of 16,384, each ending in a 16-token greedy reply, the main proof takes 99 to 713 s and the recursion adds a median of 17 to 32%, after a one-time preparation per model and shape; each client's proof verifies in about 1 s. On eight GPUs, under the same assumptions and our argument for forked transcripts, the 45-layer GLM-5.3-Flash is proved at 4K and 16K tokens in 147 to 396 s, and warm recursion adds 186 to 316 s per batch. The proved integer function loses accuracy: WikiText-2 perplexity is 1.9 to 8.3% above BF16 (up to 9.9% on 16K-token PG-19 windows) and MMLU 1.4 to 1.6 points lower.

</details>

### [Verifiable Tabular Foundation Models](https://arxiv.org/abs/2612.00649)
*Ulrich A\"ivodji, L\'eo Gagnon, Marc-Olivier Killijian et al.* · `cs.CR` · arXiv:2612.00649v1 · relevance 0.13

- **In one sentence**: The paper presents a SNARK-based verifiable computation system that proves correct inference (and in-context learning) of TabPFN v2, an open-weight tabular foundation model, with an offline/online split and a proposed "Proof of In-Context Learning" notion.
- **In plain words**: The paper asks whether a machine-learning model that predicts from spreadsheet-style tables can come with a short cryptographic receipt proving its answer was computed correctly. The authors build such a proof system for TabPFN v2 and report that a prediction can be proved in under about two seconds, with proofs under 2 MB that check in hundreds of milliseconds. They split the work into a one-time step per training set and a faster step per prediction.
- **Why it matters**: As AI systems get deployed, there is growing interest in ways for outsiders to check that a service actually ran the claimed model. The paper reports speedups of up to 50x, 12x and 100x over prior work on proving LLM inference, and its offline/online split also yields a proof of training-like behaviour; how much this matters beyond the prototype is not established by the text.
- **Background needed**: - Verifiable computation: a way for a prover to convince a verifier that a computation was run correctly, without the verifier redoing it.
- SNARK: a short, quickly checked proof of this kind (succinct non-interactive argument of knowledge).
- Zero-knowledge: the proof reveals nothing beyond correctness; the authors explicitly do not claim this.
- Tabular foundation model: a large pretrained model that makes predictions on table data, here TabPFN v2, with weights publicly available.
- In-context learning: the model learns from the training examples supplied as input at prediction time, without updating its weights.
- Context compression: shrinking the training data fed into the model to speed things up, at some cost in accuracy. · level: research-level

<details><summary>Original abstract</summary>

With the increasing ubiquity of AI systems comes the need for more robust guarantees with respect to those deployed systems. Cryptographic primitives such as Verifiable Computation are appropriate tools for certifying critical properties about deployed services in general. In this work, we demonstrate for the first time that Tabular Foundation Models (TFMs) can be subjected to Verifiable Computation techniques while maintaining practical performance levels. More precisely, our prototype proves correct classification in the order of seconds. To achieve this, we build off of TabPFN v2, an open-weight TFM, and design an efficient SNARK system to prove its correct execution. Practical efficiency is attained by exploiting the structure of TabPFN v2 to separate our protocol in offline/online phases, where the offline phase proves in-context learning and may be executed once per training set while the online phase supplies proofs of correct inference. Interestingly and of independent interest, this separation yields a new notion of Proof of Learning for free. We provide a detailed discussion on this matter highlighting properties specific to this new notion, which we call Proof of In-Context Learning. We also make use of recent advances in context compression to make gains in online efficiency at a small cost in offline efficiency and accuracy. Our experiments demonstrate online proving times in less than $2$ seconds with proofs smaller than $2$MB verifiable in hundreds of milliseconds. We do not claim zero-knowledge for these proofs. Compared to prior art focused on proving LLM inference in zero-knowledge, this represents an improvement of up to $50\times$, $12\times$ and $100\times$ respectively.

</details>

## Algorithms and complexity

### [Circuit complexity of $\operatorname{CLIQUE}$ with a logarithmic negation budget](https://arxiv.org/abs/2611.41792)
*Bruno Andrades* · `cs.CC` · arXiv:2611.41792v1 · relevance 0.21

- **In one sentence**: The paper proves that any polynomial-size circuit computing the CLIQUE function on n-vertex graphs with clique size floor(n/2) needs at least about (1/2)log n − log log n − O(1) NOT gates, which matches an earlier upper bound by Fischer up to a constant factor.
- **In plain words**: The paper studies a graph problem: given a network of n nodes, decide whether it contains a fully connected group (a clique) of half its size. It asks how many "negation" steps (NOT gates, which flip a yes/no signal) a efficient computing circuit for this problem must use at minimum. The result is a lower bound of roughly half the logarithm of n, and the text says this is tight up to a constant factor because of an earlier result by Fischer.
- **Why it matters**: Lower bounds on circuit size and on the number of NOT gates are central questions in theoretical computer science, since they measure how much a problem needs beyond simple monotone (negation-free) computation. The text only states the bound and its optimality; it does not say what broader consequences follow, so I cannot say more about its wider impact.
- **Background needed**: - A Boolean circuit is a network of AND, OR and NOT gates that computes a yes/no function of its inputs.
- CLIQUE(n,k) asks whether an n-vertex graph contains k vertices that are all pairwise connected; here k is about n/2.
- "Polynomial-size" means the circuit's gate count grows only as a polynomial in n.
- NOT gates are the negations; counting them measures how far a circuit is from using only negation-free (monotone) logic.
- Logarithms here are base 2 in the usual convention; O(1) denotes a bounded constant term.
- "Optimal up to a constant factor" means the lower and upper bounds differ only by a fixed multiplicative constant. · level: research-level

<details><summary>Original abstract</summary>

We show that any polynomial-size circuit computing $\operatorname{CLIQUE}(n,\lfloor n/2\rfloor)$ uses at least $\frac12\log n-\log\log n-O(1)$ $\operatorname{NOT}$ gates. This is optimal up to a constant factor by a result of Fischer.

</details>

### [Exponential Lower Bounds on Semidefinite Programming Relaxations for CSPs](https://arxiv.org/abs/2612.02300)
*Pravesh K. Kothari, Andrew D. Lin* · `cs.CC` · arXiv:2612.02300v1 · relevance 0.14

- **In one sentence**: The paper proves that semidefinite extended formulations approximating Max 3-XOR within a factor of 2-ε need size exp(√n), improving the earlier exp(log²n/loglog n) bound of [LRS15], and extends the result to CSPs whose predicates support a pairwise uniform distribution.
- **In plain words**: The paper studies how large a computer program must be to solve certain hard puzzle-like optimization problems approximately. It shows that a particular family of such programs, based on semidefinite programming, must grow very large, at least exponentially in the square root of the problem size, which is a stronger limit than was previously known. The authors also say the argument covers a broader class of constraint problems.
- **Why it matters**: Showing that a widely used family of approximation methods cannot scale beyond a certain size is a useful limit on what such methods can achieve. The text does not say how it bears on practical algorithms or other complexity questions, so its wider significance is uncertain.
- **Background needed**: - CSP (constraint satisfaction problem): a set of yes/no rules on variables; the goal is to satisfy as many as possible.
- Max 3-XOR: a CSP where each rule involves three variables and their parity (XOR); approximating it means getting close to the best possible fraction of satisfied rules.
- Approximation factor: how close a method guarantees to get to the optimum; 2-ε is a specific, slightly-better-than-random guarantee.
- Semidefinite programming (SDP): a convex optimization technique for relaxing hard combinatorial problems into tractable ones.
- Extended formulation: a way of encoding an optimization problem as a linear-type problem over a larger, auxiliary structure; its "size" is the number of extra variables or constraints.
- Positive semidefinite rank: a matrix measure that lower-bounds the size of such formulations; the paper improves a lower bound on it.
- Exp(√n): grows like e raised to the square root of n, far faster than polynomial growth.
- Fourier moments: a way of decomposing functions on binary strings into parity components, used here as a technical tool.
- Note on method: the text states the proof was developed with an AI system (GPT "Astra Pro") working from the earlier paper's argument, with the authors directing the plan. The text does not give details on how much the human authors verified it. · level: research-level

<details><summary>Original abstract</summary>

We prove that every semidefinite extended formulation that approximates Max 3-XOR to within a factor of $2-\epsilon$ requires $\exp(\sqrt{n})$ size, improving the previous lower bound of $\exp(\log^2 n/\log\log n)$ [LRS15]. More generally, our lower bound extends to approximating any constraint satisfaction problem to a factor better than a uniformly random assignment whenever the predicate supports a pairwise uniform probability distribution. Our results follow from improving the lower bound of [LRS15] on the positive semidefinite rank of a matrix associated with a CSP instance. The proof was developed by trying to tinker with the argument of [LRS15] with GPT-6 Astra Pro. We asked GPT to factorize the noisy $\mathrm{T}_\rho Q$ factor in the positive semidefinite decomposition of the pattern matrix and bound the separating functional in terms of the high-degree Fourier moments of the factor. All technical ideas in executing this plan are due to GPT Astra Pro.

</details>

## Programming languages and formal methods

### [Quantum Program Verification Needs a New SAT/SMT Solver](https://arxiv.org/abs/2612.00595)
*Mingsheng Ying* · `cs.PL` · arXiv:2612.00595v1 · relevance 0.21

- **In one sentence**: The paper identifies a new SAT/SMT-style satisfiability problem for quantum predicates arising in quantum program verification, gives a logical syntax and laws for quantum predicates, establishes an additive normal form, and develops algorithms for solving the problem on that normal form.
- **In plain words**: Computer tools that check whether classical programs are correct rely on solvers that decide yes-or-no logical questions. This paper argues that checking quantum programs needs a different kind of question, because quantum properties are described by "quantum predicates" rather than simple true/false statements. The authors set up a logic for these predicates, show how to rewrite them into a standard combined form, and describe algorithms for answering the satisfiability questions in that form.
- **Why it matters**: Verification tools for quantum programs are an emerging need as quantum computing develops, and the paper claims the lack of suitable solvers is a bottleneck for them. The text presents this as a foundation for future solver design; it does not report implemented solvers or benchmark results, so the practical impact is still unclear.
- **Background needed**: - SAT/SMT solver: a program that decides whether a logical formula can be made true, widely used to check classical software.
- Program verification: mathematically proving that a program behaves as intended.
- Quantum predicate (also called an "effect"): a quantum analogue of a true/false condition, represented by operators that give a degree of truth in a quantum setting, rather than a simple yes or no.
- Boolean propositional logic: ordinary and/or/not logic, the classical baseline the paper mirrors.
- Normal form: a standard rewritten shape for expressions, making them easier to compare and manipulate.
- Additive normal form: a standard shape built from sums of simpler terms. · level: research-level

<details><summary>Original abstract</summary>

SAT/SMT solvers have become an enabling technology in classical program verification. In this paper, we show that a new form of SAT/SMT problem arises naturally in quantum program verification and has become a key bottleneck in the development of efficient verification tools. We then formalise this problem in a logical language of quantum predicates (also called effects in the quantum foundations literatures), analogous to Boolean propositional logic. Technically, we introduce the syntax of quantum predicates and develop a series of logical laws that enable their symbolic manipulation and reasoning. In particular, we establish an additive normal form for quantum predicates. Building on these results, we develop algorithms for solving the SAT/SMT problems for quantum predicates in additive normal form. We hope that these ideas and results lay a theoretical and algorithmic foundation for the design and implementation of dedicated SAT/SMT solvers for quantum program verification.

</details>

### [Software Engineering After Human Comprehension? Review the Checks Instead of Code](https://arxiv.org/abs/2612.01434)
*Christoph Treude* · `cs.SE` · arXiv:2612.01434v1 · relevance 0.15

- **In one sentence**: The paper argues that AI coding agents outpace human code review and proposes "review by exception," where code is accepted against independently established verification checks and humans review only changes to specifications, verification mechanisms, or changes outside pre-authorized classes.
- **In plain words**: AI coding tools can now write software faster than people can read and check it. The authors say simply speeding up human review will not fix two old problems: people watching an automated system often miss rare failures, and they slowly lose the skill to step in when the automation breaks. Their proposed alternative is to trust code that passes independently defined checks, and to have people look closely only at the checks themselves and at changes that fall outside pre-approved categories.
- **Why it matters**: As AI writing of code grows, the bottleneck shifts from writing to verifying, which affects software quality, safety, and oversight rules. The text is a position paper that proposes an approach and discusses its limits; it does not report experimental results, so how well the approach works in practice is not shown here.
- **Background needed**: - Coding agents: AI systems that write and modify software with little step-by-step human input.
- Code review: a developer reading someone else's changes before they are accepted into a project.
- Verification criteria: automated or formal tests and specifications that define what correct behaviour means, independent of how the code was written.
- Bainbridge's 1983 "Ironies of Automation" paper: argues that automating a task can leave the human supervisor poorly prepared to take over when the automation fails, because they are rarely practising the task and are bad at spotting rare faults.
- Specifications: precise descriptions of what software must do. · level: intermediate

<details><summary>Original abstract</summary>

Coding agents can write code faster than developers can review it. Simply attempting to accelerate code review does not address two problems that Bainbridge identified more than 40 years ago: human operators struggle to detect infrequent failures and gradually lose the skills required to intervene when automation fails. To establish a more scalable approach to accepting agent-written code, we argue that acceptance should be based on independently established verification criteria rather than manual review of every change. We propose \emph{review by exception}, in which human review is required for changes to specifications and verification mechanisms and for changes outside predefined, authorized classes. We also discuss the limitations of review by exception and its implications for software engineering practice, AI safety, and AI governance.

</details>

## Systems and networking

### [Multi-Tier Autonomic Resource Orchestration Framework for Dynamic Service Elasticity across Federated Cloud Environments](https://arxiv.org/abs/2612.00723)
*Nitin Sikri* · `cs.DC` · arXiv:2612.00723v1 · relevance 0.15

- **In one sentence**: Proposes Cloud-SAP, a five-layer autonomic (self-adjusting) resource orchestration framework that uses feedback control loops at each layer to scale tenant applications across hybrid and federated clouds, with a proof-of-concept on OpenNebula.
- **In plain words**: Cloud providers rent out computing capacity, and a customer's application has to keep running well when demand goes up and down. This paper describes a framework that manages that capacity in five stacked layers, from individual machines up to negotiation between different cloud companies. Each layer adjusts resources automatically, and the authors report that in their tests and simulations this cut deployment cost by 20% compared with scaling at a single layer.
- **Why it matters**: Keeping applications responsive while controlling cloud bills matters to any organisation that runs services on rented infrastructure. The text reports only a single cost figure from the authors' own experiments and simulations, so the result should be read as preliminary until independent tests confirm it.
- **Background needed**: - Cloud computing: renting computing power, storage and networking from remote data centres instead of owning servers.
- Autoscaling: automatically adding or removing resources as load changes.
- Horizontal vs. vertical scaling: adding more machines versus giving existing machines more capacity.
- Containers: lightweight packages that bundle an application with what it needs to run.
- Feedback control loop: measure a system, compare it to a target, and adjust, repeatedly.
- Hybrid and federated clouds: mixes of private and public clouds, or several providers cooperating.
- OpenNebula: an open-source platform for managing cloud infrastructure.
- Quality of Service (QoS): the level of performance a customer is promised. · level: intermediate

<details><summary>Original abstract</summary>

The Cloud-SAP framework employs a layered autonomic computing strategy to retain Quality of Service (QoS) of tenant applications in heterogeneous and distributed cloud environments. Cloud computing uses a layered architecture composed of five levels: first, execution environment controllers (EAC); second, containerised workload orchestrators (CWO); third, application stack managers (AS); fourth, cloud instance provisioners (CP); and fifth, "federated cloud" (FC) manager for negotiating between providers. Adaptive scaling through horizontal and vertical provisioning is facilitated by feedback control loops at all levels. A proof-of-concept implementation on OpenNebula and extensive experiments and simulations validate the approach. The results indicate that the solution reduces the cost of deployment by 20% as compared to single-layer scaling solutions, while enabling consistent application performance through coordinated decisions made across abstraction layers. The architecture is ideal for hybrid and federated clouds with efficient collaboration of multiple providers for dynamic workloads. This approach offers an agnostic federation model for providers and a reference architecture that can be reused for enterprise cloud systems with complex multi-layered resource management.

</details>

### [Effective Parallel Discrete Event Simulation on NUMA Machines through Ubiquitous Simulation-Object State](https://arxiv.org/abs/2612.01528)
*Francesco Quaglia* · `cs.DC` · arXiv:2612.01528v1 · relevance 0.10

- **In one sentence**: The paper proposes replicating the state of every simulation object across all (or several) NUMA nodes of a shared-memory machine so that parallel discrete event simulation workers can always read local copies, and reports integrating this into the PARSIR platform.
- **In plain words**: Large multi-processor computers split their memory into zones that are fast for some processors and slow for others. This paper studies how to run large computer simulations on such machines when the work shifts unpredictably over time. The authors keep a copy of each simulated object's state in every memory zone, so whichever processor handles an object can read it locally, and they note that because real workloads mostly read rather than write, keeping these copies up to date costs little.
- **Why it matters**: Memory placement on NUMA hardware is a practical performance limit for parallel software, and the approach targets cases where static or dynamic placement of objects cannot be optimized. The text only describes the design and its integration into PARSIR; it gives no measured results in the excerpt, so its actual benefit is not shown here.
- **Background needed**: - NUMA (Non-Uniform Memory Access): in multi-processor machines, each processor reaches nearby memory faster than distant memory.
- Parallel discrete event simulation (PDES): a method for running a simulation split into objects that exchange timed events, spread across many processors.
- Simulation object state: the data an object holds at a given simulated time, which must be read and updated as events are processed.
- Replication: keeping several copies of the same data so each processor can use a nearby one; updates must be propagated to all copies.
- Shared-memory multiprocessor and POSIX/Linux: the hardware and operating-system setting in which PARSIR runs. · level: research-level

<details><summary>Original abstract</summary>

One of the characteristics of modern multiprocessor machines is Non-Uniform-Memory-Access (NUMA). It has been integrated in the chipset in order to enable scalability of memory accesses by different CPUs to different RAM zones, in particular the NUMA-local ones. At the same time, NUMA-remote zones of memory are accessed with higher latency and imposing higher traffic on the interconnection network across memory components. We face this problem in the context of Parallel Discrete Event Simulation (PDES) by proposing a ubiquity-based solution where the state of any simulation object is present at any time instant in all (or multiple) NUMA-nodes. It can therefore be accessed by the CPU running a worker thread of the PDES engine exploiting NUMA locality. Our solution provides the support for managing the object-state replicas transparently via instrumentation and operating system services. Also, it allows the exploitation of the natural read-intensiveness of real-world workloads for making the cost to update the state replicas negligible. Our solution addresses the core problem related to the impossibility of optimizing (either statically or dynamically) the placement of simulation objects (their states) on the different NUMA-nodes. This is typical in scenarios of non-isotropic variable workloads along the simulation time axis. We integrated our NUMA-ubiquity proposal in the open source PARSIR (PARallel SImulation Runner) platform, which has been recently developed for effectively running PDES on top of shared-memory multiprocessor machines and Posix/Linux operating systems.

</details>

## Human-computer interaction

### [Practice improves performance with uncertainty visualization tasks](https://arxiv.org/abs/2612.00309)
*Benjamin T. Files, Laura R. Marusich, Mark S. Dennison* · `cs.HC` · arXiv:2612.00309v1 · relevance 0.18

- **In one sentence**: A short review arguing that practice with an uncertainty visualization can substantially improve task performance, and that the ranking of visualizations by performance can shift before versus after practice.
- **In plain words**: Charts that show how uncertain a forecast or estimate is can be hard to read well. This short paper reviews evidence that people get noticeably better at using such charts after deliberate practice, and that which chart looks best can change once people have practiced. The authors suggest that evaluations of these visualizations should measure performance over time, not just at a single first attempt.
- **Why it matters**: If people's scores on a chart mostly reflect how much they have practiced, comparing charts on a first try may point to the wrong winner. This matters for anyone choosing how to show risk or forecast uncertainty to decision-makers. The text is a brief review, so the strength of the evidence behind its claims is not detailed here.
- **Background needed**: - Uncertainty visualization: graphics that show how reliable an estimate is, such as error bars or spread of possible outcomes.
- Decision-making with uncertain information: people must act on estimates that may be wrong.
- Evaluation of visualizations: researchers usually test charts by measuring how accurately people use them in tasks.
- Practice effect (learning curve): performance usually improves with repeated use, so a single test can misrank designs.
- The paper is short and reviews evidence rather than reporting a new large study; details of the experiments are not in the given text. · level: intermediate

<details><summary>Original abstract</summary>

Uncertainty visualization is an important tool for helping people make decisions based on estimates, predictions, and other sources of uncertain information. Designing and evaluating the extent to which different visualizations support optimal decision-making is an ongoing effort. In this short paper, we review evidence that purposeful practice with a visualization can substantially improve task performance, and that the rank ordering of task performance using visualizations can change before and after practice. Providing opportunities for practice might not always be practical in every application, but during evaluation it can be helpful to characterize how performance changes with practice to provide a fuller understanding of performance attributable to the visualization used.

</details>

### [Visualizing distributions of vehicle trajectories through naturalistic environments](https://arxiv.org/abs/2612.00233)
*Benjamin T. Files, Laura R. Marusich, Mark S. Dennison* · `cs.HC` · arXiv:2612.00233v1 · relevance 0.14

- **In one sentence**: Two online experiments (N=256 and N=250) compare five ways of visualizing distributions of vehicle trajectories in mixed urban/rural settings, measuring how well people perform a trajectory interception task with each display across practice.
- **In plain words**: The paper asks how best to draw many possible routes that cars might take through towns and countryside, so that people can make good decisions based on them. Participants did a task of predicting where a vehicle would be intercepted, with one of five display styles. Showing all the possible paths (as a spaghetti plot or a density contour) did better than showing just one most likely path, and both did far better than showing only start and end points.
- **Why it matters**: Designers of driver-assistance and traffic displays need ways to show uncertainty about where vehicles will go, and this work offers evidence from controlled experiments that showing the full spread of possibilities helps people. The text does not say how these results transfer to real vehicle interfaces, so that link remains an open question.
- **Background needed**: - Vehicle trajectory: the path a vehicle is predicted or observed to follow over time.
- Spaghetti plot: many thin lines, one per possible path, drawn together on one map.
- Density contour plot: shaded or outlined regions showing where paths are concentrated.
- Single most likely trajectory: a display showing only the one path considered most probable, hiding the uncertainty.
- Online experiment: participants complete a task remotely through a web browser; N is the number of participants.
- Interception task: participants judge where or when they would need to act to meet a moving vehicle.
- Practice effects: performance improves with repeated trials and feedback, which the authors say narrowed differences between the two best displays. · level: intermediate

<details><summary>Original abstract</summary>

Distributions of vehicle trajectories through mixed urban/rural environments are challenging to visualize for a number of reasons. To assess which candidate visualizations of trajectories might support better task performance across the course of practice, we conducted two online experiments with human participants. In each experiment, participants completed a trajectory interception task in one of five possible visualization conditions. In the first experiment (N=256), after substantial improvements in task performance due to practice, the spaghetti plot and density contour plot slightly out-performed two visualizations that showed a single most likely trajectory, with all four far out-performing a visualization that showed only the start- and end-points for each trajectory. Experiment 2 (N=250) used a more complex version of the task, with results indicating that the spaghetti and density contour visualizations substantially out-performed the others. Taken together, these findings illustrate the advantages of visualizations that explicitly represent the distribution of trajectories, rather than showing only a single most likely trajectory. The surprisingly similar performance of the spaghetti and density contour visualizations following practice suggest that performance differences among distributional displays might be short-lived when participants have the opportunity to learn from iterated task performance with feedback.

</details>

## Information theory

### [Approaching the Bit Limit: Lossless Latent Compression with Rate-Verifiable Environments](https://arxiv.org/abs/2612.01165)
*Yu-Chieh Chao, Weyl Lu, Yubei Chen et al.* · `cs.CV` · arXiv:2612.01165v1 · relevance 0.13

- **In one sentence**: The paper builds controlled visual environments with exactly computable semantic entropy and uses them to test Progressive Lossless Latent Compression (PLLC), a latent-space method that compresses the intermediate representations of downstream task models while preserving their performance.
- **In plain words**: The paper asks how much a compressor can shrink the internal data a vision model uses, without hurting the model's task, and how close that can get to the true minimum. Because natural images have an unknown minimum size, the authors first made simple synthetic image sets where the minimum amount of task-relevant information is known exactly. They then propose a method that gradually tightens compression, and report that it keeps task accuracy near the original model's level at rates near that known minimum, and also keeps performance on real Caltech-101 classification and Cityscapes segmentation.
- **Why it matters**: Learned compression has mostly been judged by comparing methods against each other, not against a known limit, so a test setting where the limit is known could make such comparisons more precise. The real-data results only show that performance was kept; the text does not establish how far the rates are from the true minimum there, so the wider significance is still uncertain.
- **Background needed**: - Entropy (in information theory): the average amount of information, in bits, needed to describe data; it sets a floor on how much lossless compression can achieve.
- Coding rate: the number of bits used per input after compression.
- Lossless compression: reconstructing the exact original information, with no loss in what matters.
- Latent representation: the compact internal numbers a neural network computes from an input.
- Quantized bottleneck: a narrow layer that rounds its values to a finite set, so they can be stored as bits.
- Rate regularization: a training penalty that pushes the model to use fewer bits.
- Semantic segmentation and classification: tasks of labeling each pixel of an image, or assigning an image one category. · level: research-level

<details><summary>Original abstract</summary>

Classical compression theory follows a rate-verification paradigm: prove a lower bound on the achievable coding rate, then design codes that approach this bound. Learned image compression has largely advanced through empirical comparison instead, partly because the entropy of natural images is unknown and the distance to the optimal rate cannot be directly measured. This paper proposes a step toward bringing rate verification back into learned compression. We construct a series of simple controlled visual environments whose task-relevant semantic entropy is exactly computable, making it possible to evaluate learned compressors by their distance to a known lower bound. These environments are not intended to match the full complexity of natural images; rather, they provide rate-verifiable testbeds for developing and diagnosing compression methods before transferring them to real-world data. Within this framework, we propose Progressive Lossless Latent Compression (PLLC), a unified latent-space method that compresses latent representations of downstream task models. PLLC first learns a quantized bottleneck that meets reference performance, defined as the downstream performance of the original task model before the compression module is inserted. It then progressively strengthens rate regularization. In controlled classification and segmentation environments, this strategy preserves reference performance at coding rates approaching the known semantic entropy lower bounds. We then apply PLLC to real-world Caltech-101 classification and Cityscapes segmentation, where the exact minimum rates for preserving task performance are unknown. On both benchmarks, PLLC compresses the latent representations while maintaining the original task models' downstream performance.

</details>

### [Weight-$6$ Generalized Bicycle Codes with Growing Dimension and Minimum Distance](https://arxiv.org/abs/2611.37930)
*Thamadathil Aswanth, Sakshi Dang, Gyanendra K. Verma et al.* · `quant-ph` · arXiv:2611.37930v1 · relevance 0.13

- **In one sentence**: The paper gives a polynomial description of generalized bicycle quantum codes, derives a minimum-distance formula in terms of polynomial weights, and constructs infinite weight-6 families with dimension and distance both growing as n^{1/3}.
- **In plain words**: This paper is about a family of error-correcting codes meant to protect information stored in quantum computers. The authors rewrite these codes using polynomials, which lets them describe exactly which checks and logical operations exist and how small the smallest undetectable error can be. They use this to build infinite families of codes where each check involves only six bits, and where both the number of protected bits and the error-correction strength grow with the code length.
- **Why it matters**: Codes whose checks touch few bits (low-density) are easier to build in hardware, so families with growing distance and dimension are a relevant step for quantum error correction. The text does not compare these codes to other known families or report hardware or performance results, so its practical significance is unclear from this text alone.
- **Background needed**: - Quantum error-correcting codes: schemes that spread one logical quantum bit over many physical qubits so that errors can be detected and fixed.
- CSS framework: a construction that builds quantum codes from two classical parity-check matrices.
- Block-circulant matrices: matrices made of cyclic shift blocks, which allow compact algebraic description.
- Stabilizers and logical operators: the checks the code measures, and the operations that act on the protected information.
- Minimum distance: the smallest number of errors that can turn one valid codeword into an undetectable logical error; larger distance means stronger protection.
- LDPC (low-density parity-check): codes where each check involves only a few bits.
- Dimension and blocklength: the number of logical bits encoded and the total number of physical bits; Theta(n^{1/3}) means both grow at that rate as n increases. · level: research-level

<details><summary>Original abstract</summary>

Generalized Bicycle (GB) codes form an important class of quantum error-correcting codes constructed within the Calderbank-Shor-Steane (CSS) framework using block-circulant matrices. In this work, we study the polynomial description of GB codes to obtain explicit characterizations of their stabilizers and logical operators, and derive a formula for the minimum distance in terms of polynomial weights. Using this framework, we prove a distance lower bound for a broader construction and prove equality in two parameter regimes. We present explicit constructions of infinite families of GB codes with weight-$6$ stabilizer generators, arising from an asymmetric $(2,4)$ split of row weights in the two circulant blocks. These constructions preserve the low-density parity-check (LDPC) property and achieve dimension and minimum distance both growing as $\Theta(n^{1/3})$, where $n$ denotes the blocklength.

</details>

## High-energy theory and gravity

### [A Variational Approach to Quantum Field Theory](https://arxiv.org/abs/2612.01827)
*Mart\'i Rovira, Vincenzo Greco, Robert Perry et al.* · `hep-th` · arXiv:2612.01827v1 · relevance 0.20

- **In one sentence**: The paper tests whether a neural network can serve as the trial wave function in the variational method to obtain upper bounds on energy eigenstates of scalar quartic field theories, as a step toward strongly coupled theories such as QCD.
- **In plain words**: Physicists want to know the lowest-energy states of particle theories where the usual approximation method (adding up small corrections) fails because the forces are strong. This paper uses a non-perturbative method, the variational method, which guesses a trial description of the system and gets a rigorous upper limit on its energy. The authors check whether a neural network, a flexible pattern-fitting computer model, can be a good enough guess, using simple scalar particle theories as a test case.
- **Why it matters**: Strongly coupled theories like QCD, which governs the particles inside atomic nuclei, are hard to solve, so new numerical tools matter. The text presents this as a first, feasibility-style step; it does not report that the approach matches QCD or yields new physical results, so its wider payoff remains uncertain.
- **Background needed**: - Quantum field theory: a framework where particles are excitations of underlying fields.
- Coupling strength: how strongly particles interact; weak coupling allows perturbation theory (expansion in small terms), strong coupling does not.
- Energy eigenstates: the stable energy levels a quantum system can occupy; the lowest is the ground state.
- Variational method: choose a trial wave function with adjustable parameters and minimize its energy; the result is always an upper bound on the true lowest energy.
- Wave function ansatz: the assumed functional form of the trial state; the quality of the bound depends on this choice.
- Neural network: a flexible function with many tunable weights, here used as the trial wave function.
- Scalar field theory with quartic coupling: a simple toy model of spinless particles with a four-field interaction, used as a testbed.
- QCD: quantum chromodynamics, the strong-force theory of quarks and gluons. · level: research-level

<details><summary>Original abstract</summary>

In strongly coupled field theories, perturbation theory cannot be employed to study the low-energy spectrum. Thus, non-perturbative techniques are required. We employ the variational method, a rigorous, non-perturbative approach which provides variational upper bounds on the energy eigenstates of the theory. An essential step in the variational method is the choice of trial wave function. In this work, we study the viability of employing a neural network as our variational ansatz. As a first step towards phenomenologically interesting strongly coupled theories like quantum chromodynamics, we study scalar field theories with quartic couplings.

</details>

### [The Proper-Time Geometry of Scattering Amplitudes](https://arxiv.org/abs/2612.00178)
*Yingxuan Xu* · `hep-ph` · arXiv:2612.00178v1 · relevance 0.20

- **In one sentence**: The paper proposes representing multiloop scattering amplitudes in Schwinger proper-time space, where different Feynman diagrams share one geometric description, and uses it to compute two-loop Higgs-pair and triple-Higgs contributions with exact masses.
- **In plain words**: Physicists predict particle collisions by adding up many Feynman diagrams, each of which is a hard integral to evaluate on its own. This paper reformulates that sum in a different mathematical language, called Schwinger proper time, where the diagrams sit in one shared geometric space. The authors use this to compute two-loop corrections to Higgs-pair and triple-Higgs production, reporting that the calculations run in seconds and minutes on a laptop.
- **Why it matters**: Two-loop Higgs production calculations are a practical bottleneck for collider predictions, so a faster route with exact masses could matter if it holds up. The text itself is only an abstract, so the claimed generality (gauge invariance, singularities, causality in one framework) and the speed claims are not checked here and would need the full paper and independent reproduction.
- **Background needed**: - Scattering amplitude: the quantity whose square gives the probability of a particle collision outcome.
- Feynman diagram: a pictorial bookkeeping device for one way a collision can happen; each contributes a mathematical integral.
- Loop: a closed internal path in a diagram; "two-loop" means a more refined, harder-to-compute correction.
- Higgs boson: the particle that gives others their mass; Higgs-pair and triple-Higgs production are processes probing its self-interaction and its coupling to the top quark (top-Yukawa coupling).
- Proper time: an auxiliary parameter from a standard integral trick that turns certain integrals into a different form.
- Exact masses / physical region: computing with the real particle masses at real collision energies, where the integrals are usually hardest.
- Gauge invariance, UV/IR singularities, causality: consistency conditions and divergences that any correct amplitude must respect. · level: research-level

<details><summary>Original abstract</summary>

The simplicity of scattering amplitudes is lost when they are expressed in terms of individual Feynman integrals. We show that this simplicity can be preserved in Schwinger proper time, where different Feynman diagrams form a common geometric space. Gauge invariance, ultraviolet and infrared singularities, and causality can thus be understood within a unified geometric framework. By eliminating the need to solve individual Feynman integrals, this representation turns otherwise intractable multiloop amplitude calculations into routine numerical computations. We demonstrate its power by calculating two-loop top-Yukawa and Higgs self-coupling contributions to Higgs-pair and triple-Higgs production with exact masses in the physical scattering region, requiring only seconds and minutes, respectively, on a personal laptop.

</details>

## Statistical physics

### [Phase transitions of centrally grafted copolymers and formation of aggregates by the segments](https://arxiv.org/abs/2612.00533)
*Binghao Tian, Michael Bachmann* · `cond-mat.stat-mech` · arXiv:2612.00533v1 · relevance 0.14

- **In one sentence**: Coarse-grained simulations of a centrally grafted branched copolymer on a substrate, analyzed with microcanonical inflection-point analysis, identify expanded, desorbed/adsorbed globular, and crystalline phases and composite aggregates formed by polymer segments.
- **In plain words**: This study looks at a long molecular chain whose middle link is attached to a solid surface, so it branches into two arms. The authors used computer simulations of a simplified model and tracked how the chain's energy and disorder change with temperature-like conditions. They report distinct shifts between loose, stuck-down compact, and ordered crystal-like states, and that some segments group together into stable clusters.
- **Why it matters**: Surface-attached polymers matter for coatings, biological interfaces, and materials design, so understanding when they switch between states is useful. The text does not indicate specific applications, and the work is a theoretical model rather than a tested material, so its relevance beyond this model is uncertain.
- **Background needed**: - Polymer: a long chain of repeated units (monomers).
- Copolymer: a chain made of more than one type of monomer; here the two types have different attraction strengths.
- Grafted: one end or point of the chain is permanently attached to a surface.
- Coarse-grained model: a simplified representation that treats groups of atoms as single beads.
- Phase transition: an abrupt change in the overall state of a system, like water freezing.
- Microcanonical analysis: studying a system at fixed energy, looking at how its entropy (a measure of disorder or number of possible arrangements) changes with energy to locate transitions.
- Replica-exchange Monte Carlo: a simulation method that runs copies of the system at different conditions and swaps them to explore states more efficiently. · level: research-level

<details><summary>Original abstract</summary>

The branched copolymer-substrate system we investigate in this study represents a hybrid interface where the central monomer of a flexible polymer chain is grafted to a solid substrate. The presence of two subchains extending from the grafted monomer introduces additional structural complexity compared to end-grafted polymers. Different energy scales for interchain and intrachain monomer-monomer interactions cause even more heterogeneity. We employ the microcanonical inflection-point analysis method to study the phase behavior of a coarse-grained model for this system. For this purpose, extensive replica-exchange Monte Carlo simulations of the model were performed. Microcanonical statistical analyses of the entropy and its derivatives, combined with a detailed analysis of structural phase parameters, reveal distinct transitions between expanded, desorbed/adsorbed globular, and crystalline phases. This combined analysis uncovers the emergence of stable composite aggregates in several structural phases.

</details>

### [Yang-Lee zeros in machine learning: speciation and collapse in generative diffusion models](https://arxiv.org/abs/2612.02062)
*McKinley K. Paul* · `cond-mat.stat-mech` · arXiv:2612.02062v1 · relevance 0.11

- **In one sentence**: The paper computes complex-time zero loci of the speciation and memorization-collapse transitions in a two-class Gaussian-mixture generative diffusion model, mapping them onto Curie-Weiss and random-energy-model partition functions and applying Yang-Lee zero analysis.
- **In plain words**: Generative diffusion models create new data by gradually removing noise, and along the way a generated sample can commit to one category and then to one specific training example, which hurts its ability to generalize. This paper uses the mathematics of phase transitions from physics, specifically where a system's partition-function zeros lie in the complex plane, to classify these two commitment events. The author reports that speciation behaves like a second-order transition and that collapse, the onset of memorization, behaves like a first-order transition.
- **Why it matters**: It applies a established physics tool to a question about how machine-learning models generalize versus memorize, which is a live practical concern. The text is a theoretical analysis of one simplified model, so its relevance to real diffusion models rests on the claim that the leading zero sets the memorization width at finite training-set sizes; that claim is not independently tested in the text.
- **Background needed**: - Phase transition: an abrupt qualitative change in a system, such as water freezing, controlled by a parameter like temperature.
- Partition function: a sum over all configurations of a system that encodes its thermodynamic behavior; in Yang-Lee theory, phase transitions appear as its zeros approaching the real axis in the large-system limit.
- Yang-Lee zeros: zeros of the partition function in the complex plane; how they approach the real axis indicates the order of a transition (second-order vs first-order).
- Curie-Weiss magnet: a solvable model of magnetism where all spins interact equally, serving as a standard example of a second-order transition.
- Random energy model (REM): a disordered model where energy levels are random, used here as a stand-in for the competing training points.
- Generative diffusion model: a method that generates data by reversing a gradual noising process; "speciation" means choosing a class, and "collapse" means choosing one training image.
- Gaussian mixture: a simple synthetic data distribution made of several bell-shaped clusters, used as a testbed.
- Second-order vs first-order transition: second-order transitions change smoothly (continuous), first-order transitions show a jump. · level: research-level

<details><summary>Original abstract</summary>

Yang and Lee showed that phase transitions are signaled by zeros of the partition function that approach the physical axis in the thermodynamic limit. Later work showed that the way in which the zeros approach the axis gives the order of the transition. However, partition-function zeros have not been located for any statistical-mechanics model of machine learning. Biroli and coworkers showed that the backward trajectories of a generative diffusion model on a two-class Gaussian mixture, with the exact empirical score, pass through two transitions: speciation, at which a trajectory commits to a class, and collapse, at which it commits to a single training image and can no longer generalize. This work presents the first computation of the zero loci of these transitions in complex diffusion time, thus extending Yang-Lee analysis to models of learning. For speciation, the joint density of $N$ cloned backward trajectories, introduced here, is shown to be identical to the partition function of the Curie-Weiss magnet and thus shares its well-known zero locus. These zeros approach the real axis along $45^\circ$ rays, identifying speciation as a second-order transition. The rays also follow from K.C. Lee's two-phase cumulant expansion of the zero condition, which was developed for first-order transitions and is here extended to a second-order transition. For collapse, the training point on which a trajectory ends competes with a time-parameterized random energy model (REM) formed by the rest of its class, as found by Biroli and coworkers. The zeros show that collapse, which heralds the onset of memorization, is a first-order transition. Furthermore, its leading zero determines the width of the memorization regime at the finite training-set size conditions relevant to real diffusion models.

</details>

## Condensed matter

### [Scatterings of ultracold atoms in mixed dimensions](https://arxiv.org/abs/2612.01370)
*Chenzheng Yu, Shina Tan* · `cond-mat.quant-gas` · arXiv:2612.01370v1 · relevance 0.21

- **In one sentence**: A theoretical study of two-body collisions between ultracold atoms where one atom moves freely in three dimensions and the other is trapped in a quasi-two- or quasi-one-dimensional harmonic well, computing elastic and inelastic cross sections and scattering parameters at low energy.
- **In plain words**: The paper looks at what happens when two atoms cooled to near absolute zero collide, but one atom is confined by a trap so it can only move freely in fewer dimensions, while the other roams in three. The authors define the collision measures for this "mixed-dimension" setup and compute them numerically. They report a series of resonances (sharp peaks in the collision response) as the strength of the interaction is varied, and give approximate formulas for where these peaks occur.
- **Why it matters**: Mixed-dimension collisions are a setting where cold-atom experiments can probe few-body physics in controlled geometries, so the results may guide such experiments. The text does not describe specific experiments, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Ultracold atoms: atomic gases cooled to within millionths of a degree of absolute zero, used as controllable quantum test systems.
- Scattering: how two particles deflect or change state when they collide; a cross section measures how likely that is.
- Scattering length (a): a single number summarizing the strength of the short-range interaction between two atoms; its inverse 1/a tunes the interaction.
- Resonance: a sharp enhancement of a collision quantity at particular interaction strengths.
- Harmonic trap: a confining potential shaped like a spring, which can squeeze motion to two or one effective dimensions when the trap is tight.
- Elastic vs. inelastic: whether colliding particles keep their internal energy state or change it.
- Low-energy regime: collisions at very small kinetic energy, where only the simplest scattering parameters matter. · level: research-level

<details><summary>Original abstract</summary>

Based on previous studies in Y. Nishida and S. Tan, Phys. Rev. Lett. 101, 170401 (2008) and Phys. Rev. A 82, 062713 (2010), we investigate the scatterings of two ultracold atoms in mixed dimensions (with one atom being free to move in three dimensions, while the other atom being confined by some harmonic potential to quasi-two-dimensions or quasi-one-dimension), with particular emphasis on the low-energy regime. We define the elastic and the inelastic scattering cross sections and many scattering parameters in mixed dimensions, find their relationships, and numerically compute them. These numerical results demonstrate the presence of a series of resonances as one varies $1/a$, where $a$ is the atomic scattering length. We show approximate formulas for the resonance positions when $a$ is positive and much smaller than the harmonic confinement length $l_\perp$. For $|a|\ll l_\perp$ we expand the scattering cross sections and the scattering parameters in powers of $a$.

</details>

### [Half-integer non-Abelian topological insulators](https://arxiv.org/abs/2612.01899)
*Hanchao Wu, Huisheng Xu, Luqi Yuan et al.* · `cond-mat.mes-hall` · arXiv:2612.01899v1 · relevance 0.17

- **In one sentence**: The paper introduces "half-integer" non-Abelian topological phases in band structures that lack inversion or related symmetries, using a unified framework that pairs a Hamiltonian with its inversion counterpart, a quantized geometric-phase sum rule, and a gap-resolved bulk-boundary correspondence counting edge states.
- **In plain words**: The paper studies a kind of topological order in the energy bands of electrons in crystals, which can force special states to appear on the edges of a material. Earlier methods could not handle these cases without extra symmetry because the relevant geometric phases were not quantized. The authors pair a system with its mirror-image (inversion) version, show that a combined quantity is a whole number, and test the idea on a tunable multiband lattice model.
- **Why it matters**: It extends non-Abelian topological band theory to settings without the symmetries that previously made it tractable, and it links edge-state counts to a gap-by-gap rule. The text reports model-level predictions such as switching of edge-state localization and temporal-interface scattering signatures, but it does not show experimental realization, so practical impact is uncertain.
- **Background needed**: - Topological insulator: a material that is an insulator in its interior but conducts along its edges or surfaces, with the edge behavior protected by the bulk band structure.
- Energy bands and gaps: electron energies in a crystal form bands separated by gaps; topology is classified per gap.
- Bloch bands and geometric (Berry-type) phase: a phase acquired by electron wavefunctions as the crystal momentum is varied around a loop; it can be used to define topological invariants.
- Non-Abelian: the band states can mix under transformations, so the phases do not simply commute; this makes the invariants richer than the simple abelian case.
- Inversion symmetry: a spatial mirror-like symmetry through a point; many known topological classifications rely on it.
- Half-integer topology: an invariant that takes half-whole-number values, so a single Hamiltonian can have unpaired edge states; the combined pair gives a whole number.
- Bulk-boundary correspondence: the principle that bulk topological invariants predict edge states.
- Non-Hermitian analytic continuation: extending a Hamiltonian into complex or non-Hermitian form to reveal hidden structure.
- Temporal interface: a sudden change in the system over time, used to study scattering of waves. · level: research-level

<details><summary>Original abstract</summary>

Integer non-Abelian topological phases with inversion symmetry or related combined symmetries have expanded the scope of topological band theory; however, further exploration of non-Abelian topology without these symmetries has been hindered by non-quantized geometric phases arising from tangled Bloch bands. Here, we discover half-integer non-Abelian topological phases and develop a unified framework by treating a Hamiltonian and its inversion counterpart on equal footing. We demonstrate that the geometric phases of corresponding bands obey a quantized sum rule; the combined description admits an integer-valued topological characterization, whereas either Hamiltonian alone can exhibit half-integer topology associated with unpaired edge states. Through non-Hermitian analytic continuation, we reveal the geometric origin of half-integer topology and establish a gap-resolved bulk-boundary correspondence predicting the number of edge states in each band gap. Applying this framework to a tunable multiband lattice model, we demonstrate unique half-integer topological phenomena, including topological-phase-transition-induced switching of edge state localization and arrangement-dependent interface phenomena. Temporal-interface scattering provides signatures of these transitions. Our findings pave the way for the characterization and manipulation of half-integer non-Abelian topology, opening new opportunities for engineering topological matter.

</details>

## Particle physics

### [Fermionic Dark Matter Absorption: Supernova Bounds and the Geochemical Ceiling](https://arxiv.org/abs/2612.00994)
*Nicole F. Bell, Jayden L. Newstead, Michael B. G. Verde* · `hep-ph` · arXiv:2612.00994v1 · relevance 0.23

- **In one sentence**: A proposed light fermionic dark matter particle coupled to nucleons and electrons via a dimension-six charged current operator is constrained using supernova 1987A and projected sensitivity from a geochemical detection method using LOREX.
- **In plain words**: This paper looks at a hypothetical type of dark matter, a light particle that might interact with protons, neutrons and electrons in a way similar to neutrinos. It uses the 1987 supernova, a star that collapsed and was observed on Earth, as a natural laboratory: if such particles were produced in the collapse, the supernova's behaviour limits how strongly they can couple to matter. The authors also suggest detecting the particles through changes in long-lived elements in ancient minerals.
- **Why it matters**: The authors claim the supernova limits are much stronger than existing bounds and reach lower dark matter masses, which would narrow the search space for light dark matter. Whether the claims hold depends on the detailed calculations, which the summary text does not show, and the geochemical idea is a new proposal rather than a demonstrated measurement.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its particle identity is unknown.
- Fermion: a class of particles (like electrons and neutrinos) that obey the Pauli exclusion principle.
- Charged current interaction: a process where a particle converts one particle into another by exchanging a charged W boson; neutrinos do this in beta decay.
- Nucleon: a proton or neutron.
- Dimension-six operator: a standard way of writing the simplest effective interaction at a given energy scale; it is a model-independent shorthand, not a specific theory.
- Supernova 1987A: a nearby star collapse whose neutrino burst was observed; energy loss in it constrains new particles that could escape the star.
- Geochemical detection: looking for traces of rare nuclear transformations accumulated in old rock over geological time. · level: research-level

<details><summary>Original abstract</summary>

Fermionic dark matter absorption on nucleons through the charged current operator permits processes which mimic neutrino-induced beta decay. These processes can result in the transmutation of long lived elements in detectors and ancient terrestrial minerals. However, the same operator permits the production of dark matter through electron capture in supernovae. In this work, we use supernova 1987A to derive stringent constraints on dimension-six charged current operators which couple nucleons, electrons, and a new dark fermion. These constraints are much stronger, and extend to much lower dark matter masses, when compared to existing bounds. We also propose a new detection method based on the geochemical detection of dark matter and provide sensitivity projections using the solar neutrino experiment LOREX. Together, the supernova constraints and LOREX projections provide sensitivity to a large region of previously inaccessible parameter space of light dark matter.

</details>

### [Supernova 1987A strongly constrains light dark matter-nucleon scattering](https://arxiv.org/abs/2612.01000)
*Jayden L. Newstead* · `hep-ph` · arXiv:2612.01000v1 · relevance 0.21

- **In one sentence**: The paper argues that the cooling of the proto-neutron star left by SN1987A can be used to exclude light dark matter (MeV mass) with spin-independent nucleon scattering cross sections down to about 4×10^-48 cm², for Dirac-fermion dark matter with a heavy scalar mediator, via emission of dark matter pairs.
- **In plain words**: In 1987 a star exploded as supernova SN1987A, and the hot dense core left behind cooled in a way that matches what physicists expect from known particle physics. This paper asks whether that cooling would be noticeably faster if a hypothetical light dark matter particle were being produced inside the core and escaping. The authors find that, under their assumptions, the cooling record rules out dark matter that interacts with ordinary nuclear matter more strongly than a very small threshold.
- **Why it matters**: Dark matter that is very light and interacts only weakly is hard to test with standard detectors, so a constraint from a real astrophysical event in this range is useful for models such as freeze-in production. The text does not show how robust the astrophysical modelling is, so the strength of the bound should be checked against the full paper.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its particle nature is unknown.
- Nucleon: a proton or neutron, the building blocks of atomic nuclei.
- Cross section: a measure of how likely two particles are to interact when they meet; smaller means weaker interaction.
- Spin-independent scattering: a type of interaction whose strength does not depend on the particles' spin orientation, which is the usual target of direct-detection searches.
- Proto-neutron star: the very hot, dense newborn neutron star formed right after a core-collapse supernova, which cools by emitting particles.
- Light particle emission: if a new particle is light enough, the hot core can produce pairs of it that stream out and carry away energy, speeding cooling.
- Mediator: a hypothetical intermediate particle that carries the force between dark matter and ordinary matter; a heavy scalar here.
- Trapping: at high cross sections, particles scatter many times inside the star and cannot escape, so the cooling bound no longer applies.
- Freeze-in: a production mechanism in which dark matter is made slowly in the early universe from very weak couplings.
- Kaon decays: an independent laboratory constraint from particle decays, cited as complementary. · level: research-level

<details><summary>Original abstract</summary>

The cooling rate of SN1987A provides a sensitive probe of new light particles coupled to the Standard Model. If dark matter scatters from nucleons, then the proto-neutron star could radiate light dark matter pairs. Using the leading production channel, we show that this mechanism can place strong constraints on the spin-independent dark matter-nucleon cross section at MeV masses. We find that cross sections down to $\sigma_{\chi N} \simeq 4 \times 10^{-48}~{\rm cm^2}$ can be probed for Dirac-fermion dark matter with $m_\chi \sim 1~{\rm MeV}$, coupled via a heavy scalar mediator. This is far below the reach of future direct-detection experiments and complements bounds from kaon decays, which exclude larger cross sections where trapping precludes the supernova bound. This mechanism can be used to constrain models of dark matter produced by freeze-in, which are otherwise difficult to test.

</details>

## Nuclear physics

### [Sub-Threshold $\mathrm{^{99m}Tc}$ Production Suggests Formation of a Bound Dineutron State](https://arxiv.org/abs/2612.01361)
*Lars Eggimann, Borys Bondar, Gaia Dellepiane et al.* · `nucl-ex` · arXiv:2612.01361v1 · relevance 0.18

- **In one sentence**: Sub-threshold measurements of 100Mo(p,2n)99mTc activity are interpreted as possible evidence for a bound two-neutron (dineutron) state, with the binding energy constrained to about 1.5–2.5 MeV using Big Bang nucleosynthesis limits from earlier studies.
- **In plain words**: The paper asks whether two neutrons can stick together as a short-lived pair inside atomic nuclei. The authors bombarded enriched molybdenum-100 targets with protons at energies too low for the usual reaction to make technetium-99m, and still detected a clear amount of it. They say this extra signal, after subtracting all known background reactions, points toward a bound pair of neutrons and gives an estimate of how tightly they would be held together.
- **Why it matters**: Whether two neutrons can form a bound state has long been debated, and a confirmed bound state would change how nuclear forces are modeled. The text does not show how firm the result is: the conclusion depends on background subtraction and on combining with limits from earlier cosmology calculations, so independent checks would matter.
- **Background needed**: - Nuclear reaction threshold: the minimum beam energy needed for a reaction to occur; here 7.8 MeV for the usual route.
- Sub-threshold: measured below that minimum energy, where the standard route should be forbidden.
- Dineutron: a pair of neutrons treated as a single unit; a bound one would be a very short-lived state.
- Binding energy: the energy needed to pull the pair apart; the paper's estimate is 1.5–2.5 MeV.
- Tc-99m: a metastable form of technetium that emits detectable radiation and is widely used in medical imaging.
- Big Bang nucleosynthesis: the early-universe chemistry of light elements, used here to set upper limits on the binding energy. · level: research-level

<details><summary>Original abstract</summary>

We investigate the possible formation of a bound dineutron $^2\mathrm{n}$ via the $\mathrm{^{100}Mo(p,\,^{2}n)^{99m}Tc}$ nuclear reaction by performing sub-threshold cross-section measurements of the $\mathrm{^{100}Mo(p,{2n})^{99m}Tc}$ nuclear reaction. The escape of a dineutron in the outgoing channel would effectively lower the $7.8 \, \text{MeV}$ threshold of the $\mathrm{^{100}Mo(p,{2n})^{99m}Tc}$ reaction by its binding energy. Following the irradiation of highly enriched $\mathrm{^{100}Mo}$ targets with proton beams below the threshold energy, significant $\mathrm{^{99m}Tc}$ activity was observed, after accounting for all known proton and neutron-induced nuclear reactions as background contributions. This observation suggests the formation of a bound dineutron state. Combining our experimental observations with upper limits obtained from Big Bang nucleosynthesis calculations reported in previous studies, we constrain the dineutron binding energy to $1.5(7) \, \text{MeV} \lesssim B_{^2\mathrm{n}} \lesssim 2.5 \, \text{MeV}$.

</details>

### [Dyson-Schwinger equation studies of neutron star matter: Roles of vertex corrections and momentum dependence of renormalization functions](https://arxiv.org/abs/2612.02134)
*Zhao-Kun Yang, Jie Huang, Hao-Fu Zhu et al.* · `nucl-th` · arXiv:2612.02134v1 · relevance 0.18

- **In one sentence**: This paper extends a Dyson-Schwinger many-body framework for neutron-star matter by solving the full frequency-momentum dependence of the renormalization functions together with lowest-order vertex corrections, refitting quantum hadrodynamics parameters, and matching to a realistic crust equation of state.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and predicting their size and maximum mass depends on how nuclear matter behaves at high density. This study improves an earlier theoretical calculation by including effects it had previously left out, and then computes how large neutron stars of different masses should be. The authors report that their models give radii consistent with a very small neutron star (HESS J1731-347) and a maximum mass near 2.5 solar masses, which they say can accommodate all currently known massive neutron stars.
- **Why it matters**: Neutron-star radii and maximum masses are key observables that constrain the behavior of dense matter, and the paper claims its refined model addresses earlier overestimates of radius and tidal deformability. Whether this holds up depends on how the approximations and fitted parameters are tested, which the summary text alone does not show; the link to observations should be read as a reported agreement, not a settled result.
- **Background needed**: - Neutron stars: collapsed stellar cores about 1.4 times the Sun's mass packed into roughly 10–12 km across; their size and maximum mass depend on the equation of state (how pressure relates to density).
- Equation of state: the rule linking pressure, density and energy in matter, used to build neutron-star models.
- Dyson-Schwinger equations: a nonperturbative method from quantum field theory that describes how particles' effective properties are dressed by interactions in a many-body medium.
- Renormalization functions and vertex corrections: mathematical quantities describing how particle propagation and interactions are modified by the surrounding medium; the paper now keeps their full dependence on energy and momentum.
- Quantum hadrodynamics: a relativistic effective model of nuclear matter with parameters fixed by known nuclear properties such as saturation density.
- Tidal deformability: how easily a neutron star is stretched by a companion's gravity, inferred from gravitational-wave observations.
- Crust: the thin outer layer of a neutron star with a different, lower-density equation of state, which must be joined smoothly to the dense core. · level: research-level

<details><summary>Original abstract</summary>

Dyson-Schwinger equations provide a nonperturbative field-theoretical framework to incorporate quantum many-body effects in dense matter beyond conventional relativistic mean-field theory. In a recent work, this framework was adopted to investigate the influence of nuclear quantum many-body effects on the equation of state of neutron stars, where the momentum dependence of renormalization functions $A_{0,1,2}(p_0,|\mathbf{p}|)$ and the vertex corrections to the nucleon self-energy were omitted. Those calculations gave rise to predictions broadly consistent with astrophysical observations but tended to yield overly large neutron-star radii and excessively high tidal deformabilities, in part due to the lack of a self-consistent core-crust treatment. To quantify the uncertainties from such approximations and improve the theoretical description, here we relax both simplifications and solve the coupled equations of $A_{0,1,2}(p_0,|\mathbf{p}|)$ with full frequency-momentum dependence together with the lowest-order vertex corrections. We refit the parameters of quantum hadrodynamics models, constrained by the empirical saturation properties of nuclear matter. We furthermore implement smooth matching between the core and realistic crust equations of state. With the resulting unified equation of state, we compute the mass--radius relation of neutron stars and the tidal deformability $\Lambda_{1.4}$. Our theoretical results are in reasonable agreement with astrophysical observations. In particular, our models produce neutron-star radii compatible with the extremely small radius ($R \approx 10.4\,\mathrm{km}$) of the recently observed ultra-low-mass neutron star HESS J1731-347 ($M \approx 0.77\,M_\odot$). Remarkably, the same models support a maximum neutron-star mass up to $M_{\mathrm{TOV}} \approx 2.5\,M_\odot$, which can accommodate all currently known massive neutron stars.

</details>

## Quantum information and computing

### [Scaling Laws for Neural Quantum Error Decoding](https://arxiv.org/abs/2612.02250)
*Zhai Wang, Muchun Yang, Boyu Jin et al.* · `quant-ph` · arXiv:2612.02250v1 · relevance 0.20

- **In one sentence**: The paper derives low-noise scaling laws for the mutual information between syndromes and logical outcomes in CSS quantum codes under independent Pauli noise, and uses the geometric coefficient to motivate memory (RNN width) choices for generative neural decoders.
- **In plain words**: Quantum computers make errors, and a decoder must read the error-check measurements (syndromes) to infer what went wrong and whether the stored logical information was affected. This paper asks how much information those checks carry about the logical outcome as the physical error rate changes, and how that depends on the layout of the code. It reports that, at low noise, this information scales like p·log2(1/p), with a coefficient that counts single faults touching both sides of a chosen cut in the code.
- **Why it matters**: Choosing how large a neural decoder needs to be is a practical question for quantum error correction, and the paper proposes a link between code geometry, noise and decoder memory. The text does not show how well the proposed width relations perform beyond the calibration described, so their practical value remains to be tested.
- **Background needed**: - Quantum error correction (QEC): encoding logical information across many noisy physical qubits so errors can be detected and fixed.
- Syndrome: the pattern of parity-check measurement results that signals where errors likely occurred.
- CSS codes: a family of quantum codes built from two classical parity-check codes, with bit-flip and phase-flip checks handled separately.
- Independent Pauli noise: each qubit independently suffers simple bit-flip, phase-flip or both errors with some probability p.
- Mutual information: a measure, in bits, of how much knowing one variable reduces uncertainty about another.
- Toric, 2D color and bivariate-bicycle codes: specific code constructions tested in the paper.
- Recurrent neural network (RNN): a neural network with internal memory, used here as a decoder; its width is the size of that memory.
- Scaling law: a formula showing how a quantity changes with a parameter, here the noise rate p. · level: research-level

<details><summary>Original abstract</summary>

We derive geometric and noise scaling laws for predictive information in quantum error correction (QEC) and use them to guide the design of generative neural decoders. For finite Calderbank-Shor-Steane (CSS) codes under independent Pauli noise, the mutual information across a cut in the joint syndrome-logical distribution has a leading low-noise term proportional to $p\log_2(1/p)$. Its coefficient is a channel-weighted count of single faults affecting both sides of the cut, linking code geometry and noise to a necessary memory bound for recurrent neural network (RNN) decoders. Exact and Monte Carlo calculations test the information scaling for toric, 2D color, and bivariate-bicycle (BB) codes. We use the geometric coefficient and noise dependence to calibrate empirical RNN-width relations and select candidate widths for generative decoding under specified likelihood-based performance criteria. Together, these scaling law results connect the physical fault structure of quantum error correction codes to practical choices of neural decoder capacity.

</details>

### [Quantum Machine Learning for State Tomography Using Classical Data](https://arxiv.org/abs/2507.01246)
*Shabnam Jabeen, Dmytro Kurdydyk, Aadi Palnitkar et al.* · `quant-ph` · arXiv:2507.01246v2 · relevance 0.17

- **In one sentence**: A variational quantum circuit is trained on classical measurement outcomes to reconstruct unknown quantum states, with simulation and hardware tests on IBM and IonQ devices and a partial-basis variant.
- **In plain words**: Quantum computers need a way to figure out what quantum state they have produced, which is done by "tomography": measuring the system many ways and piecing the results together. This paper proposes a machine-learning method that works only from ordinary measurement results, rather than needing direct access to the quantum state, so it can run on today's noisy hardware. The authors report simulated reconstructions of several kinds of states and tests on real IBM and IonQ machines, with fidelities (a closeness score, where 1 is perfect) of 90% or higher in various scenarios.
- **Why it matters**: State reconstruction gets harder as systems grow, so a method that runs on current hardware and uses only classical data is relevant to practical quantum computing. The text does not give details on how well the approach scales beyond the small cases tested, so its long-term significance is unclear.
- **Background needed**: - Quantum state: the full description of a quantum system, which grows exponentially in size with the number of qubits.
- Quantum state tomography: reconstructing that state from repeated measurements in different bases.
- Variational quantum circuit: a parameterized quantum circuit whose settings are tuned by a classical optimizer, as in machine learning.
- NISQ (noisy intermediate-scale quantum) devices: current quantum hardware with limited qubits and substantial errors.
- Fidelity: a 0-to-1 score of how closely the reconstructed state matches the true one.
- GHZ state and spin chain ground state: standard benchmark states of multiple entangled qubits.
- Measurement basis: the set of directions in which a qubit is measured; "incomplete" bases means not all standard directions are used. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing quantum states from measurement data represents a formidable challenge in quantum information science, especially as system sizes grow beyond the reach of traditional tomography methods. While recent studies have explored quantum machine learning (QML) for quantum state tomography (QST), nearly all rely on idealized assumptions, such as direct access to the unknown quantum state as quantum data input, which are incompatible with current hardware constraints. In this work, we present a QML-based tomography protocol that operates entirely on classical measurement data and is fully executable on noisy intermediate-scale quantum (NISQ) devices. Our approach employs a variational quantum circuit trained to reconstruct quantum states based solely on measurement outcomes. We test the method in simulation, achieving high-fidelity reconstructions of diverse quantum states, including GHZ states, spin chain ground states, and states generated by random circuits. The protocol is then validated on quantum hardware from IBM and IonQ. Additionally, we demonstrate accurate tomography is possible using incomplete measurement bases, a crucial step towards scaling up our protocol. Our results in various scenarios illustrate successful state reconstruction with fidelity reaching 90% or higher. To our knowledge, this is the first QML-based tomography scheme that has been implemented on real quantum processors using exclusively classical measurements. This work establishes the feasibility of QML-based tomography on current quantum platforms and offers a scalable pathway for practical quantum state reconstruction.

</details>

## Optics and atomic physics

### [Single-pixel computational spectroscopy via reconfigurable multimode-fiber encoding](https://arxiv.org/abs/2612.00883)
*Dongxu Zhu, Sen Geng, Yuanhao Li et al.* · `physics.optics` · arXiv:2612.00883v1 · relevance 0.13

- **In one sentence**: A single-pixel spectrometer that reconfigures modal excitation in a multimode fiber to encode wavelength-dependent patterns, enabling computational reconstruction of broadband spectra and sub-correlation-width resolution of closely spaced laser lines.
- **In plain words**: This paper describes a way to measure the colors of light using a single light detector instead of an array of many. The team sends light through a multimode optical fiber, changes how that light is excited inside the fiber, and records how much light gets through each time. A computer then rebuilds the spectrum from these recordings. They report reconstructing a 60 nm-wide band using only 2.5% of the available settings, and separating two laser lines about 0.24 picometers apart.
- **Why it matters**: The work reports measuring spectral detail finer than the fiber's own correlation width, which is a notable resolution result for a single-detector design. Its practical reach beyond the lab (for example in molecular spectroscopy or remote sensing) is not established in the text.
- **Background needed**: - Spectroscopy: measuring how much light is absorbed or transmitted at each wavelength (color), which reveals what a material or gas is made of.
- Single-pixel detection: using one light sensor rather than a camera-like array, with the scene or spectrum encoded through a series of patterns and then computationally decoded.
- Multimode fiber: an optical fiber wide enough to carry many light paths (modes) at once; each mode responds differently to wavelength.
- Correlation width: roughly the smallest wavelength difference over which the fiber's response pattern stays similar; resolving features below it is the "super-resolution" claim.
- Picometer: one trillionth of a meter; 0.24 pm is a tiny wavelength shift, corresponding to about 30 MHz in frequency at this wavelength range.
- Residual standard deviation: a measure of how far the reconstructed spectrum deviates from the reference, here reported as below 8%. · level: research-level

<details><summary>Original abstract</summary>

Single-pixel computational spectroscopy offers a powerful approach to molecular spectroscopy and remote sensing, yet achieving sub-picometer spectral resolution remains challenging. Here, we demonstrate single-pixel computational spectroscopy with sub-correlation-width super-resolution enabled by reconfigurable multimode-fiber (MMF) encoding. By reconfiguring the modal excitation while maintaining a fixed projection onto a single-mode fiber, we generate diverse wavelength-dependent intensity responses that serve as encoding patterns for computational spectral reconstruction. In a broadband configuration, we reconstruct spectra spanning 60 nm (1540-1600 nm) using only 2.5% of the available modulation states, with a residual standard deviation below 8%. In a separate high-resolution configuration, we track single-frequency laser shifts in 2 MHz increments and resolve two spectral lines separated by 30 MHz (0.24 pm), corresponding to approximately half the nominal MMF correlation width. These results demonstrate both broadband spectral reconstruction and sub-correlation-width resolution in a single-pixel architecture, offering a versatile approach to high-resolution computational spectroscopy.

</details>

### [A zero-dead-time optical lattice clock with continuously renewed atoms](https://arxiv.org/abs/2612.00620)
*Ryoto Takeuchi, Koki Nishida, Shigenori Tsuji et al.* · `physics.atom-ph` · arXiv:2612.00620v1 · relevance 0.12

- **In one sentence**: A two-zone optical lattice clock in which a moving lattice transports 88Sr atoms past interrogation and detection regions, so a continuously renewed atom stream steers the clock laser with no dead time, and the stabilised laser resolves Ramsey fringes on an independent 87Sr transition.
- **In plain words**: Atomic clocks keep time by locking a laser to the vibration frequency of atoms, but in most designs the atoms are prepared, probed and read out one batch at a time, leaving gaps when the laser is not being checked. This paper describes a clock where a moving beam of light carries a continuous stream of strontium atoms through the measurement steps, so the laser gets feedback without those gaps. The authors report a stability of 5 parts in 10^18 after a few hundred seconds, and a laser noise floor of 1 part in 10^15 at higher transport speed.
- **Why it matters**: Gaps between measurements let laser noise leak into clock errors (the Dick effect), so removing them is a known route to better clocks. The text suggests the approach could enable compact clocks with centimetre-scale reference cavities aiming for 10^-18 stability, but that is a stated target, not a demonstrated result.
- **Background needed**: - Optical clock: uses the frequency of light absorbed by atoms (here strontium) as a very steady timekeeper.
- Optical lattice: a standing light pattern that holds atoms in place, like an egg tray of light.
- Fractional frequency instability: how much the measured frequency wobbles, as a fraction of the total; 10^-18 is extremely small.
- Dick effect: errors caused by laser noise during the gaps when the atoms are not being probed.
- Dead time: the idle period between measurements in which the laser is not corrected.
- Ramsey fringes: interference patterns from two light pulses separated in time, used to pin down the atomic frequency.
- Flicker floor: a noise level that does not average down further with longer measurement time.
- Two isotopes: 88Sr is used for transport and stabilisation; 87Sr provides the independent clock transition. · level: research-level

<details><summary>Original abstract</summary>

Optical clocks use atomic transitions to control laser frequency and resolve fractional frequency shifts at the $10^{-18}$ level, enabling precision tests and gravitational sensing. Their performance relies on an ultrastable laser preserving phase between atomic measurements. In conventional optical lattice clocks, atoms are prepared, interrogated and detected serially in time; the gaps alias laser noise through the Dick effect. Existing zero-dead-time clocks fill these gaps by alternating between independently prepared ensembles. Longitudinal interrogation of transported atoms offers a single-stream alternative, but its ability to stabilise a clock laser has not been demonstrated. Here we show that a moving optical lattice maps the clock sequence from time into space, providing uninterrupted feedback from a continuously renewed stream of $^{88}\mathrm{Sr}$ atoms. The stabilised light resolves Ramsey fringes with a 12-s dark time on an independent $^{87}\mathrm{Sr}$ clock transition and reaches a fractional comparison instability of $5\times10^{-18}$ after a few hundred seconds. At higher transport speed, feedback suppresses added laser noise with a $1\times10^{-15}$ flicker floor. These modes demonstrate the complementary functions of a two-zone clock: narrow-linewidth frequency discrimination and rapid stabilisation. Together, these results provide an experimental blueprint for compact optical clocks targeting $10^{-18}$-level stability using centimetre-scale reference cavities.

</details>

## Fluids and plasma

### [A Variational Lattice Boltzmann Approach to Quantum Computational Fluid Dynamics: Platform, Error Budget, and Verification](https://arxiv.org/abs/2612.02030)
*Madhava Syamlal, Carter Copen, Prakash Saini et al.* · `quant-ph` · arXiv:2612.02030v1 · relevance 0.13

- **In one sentence**: The paper presents QubitFlux, a platform for a variational quantum lattice Boltzmann fluid solver, a nine-level error budget for separating quantum-specific errors, and a verification on plane Couette flow on a 4x4 lattice using simulated quantum backends.
- **In plain words**: Computers that simulate how fluids flow usually need huge amounts of memory. This paper tests whether a quantum computer, which can store a flow field on N grid points using only about log2 N quantum bits, could help. The authors built a software platform and a method for tracking each source of error, then ran a small, simple flow case on simulated quantum computers.
- **Why it matters**: It is a careful, self-critical status report: it shows that the quantum formulation can match classical results when errors are removed, and that finite measurement sampling (shots) and simulated device noise degrade the answer quickly. The authors explicitly claim no quantum advantage, so its value is as a verified baseline and a way to measure progress, not as evidence that quantum fluid solvers are faster.
- **Background needed**: - Lattice Boltzmann Method (LBM): a way to simulate fluid flow by tracking particle-like distributions on a grid, using simple local steps.
- Qubit: the basic unit of quantum information; n qubits can encode 2^n values in a quantum state.
- Hybrid quantum-classical computation: part of the work runs on a quantum circuit and part on a normal computer.
- Shots: the number of repeated measurements on a quantum circuit; each measurement gives only a random sample, so fewer shots means noisier estimates.
- Representation error and device noise: errors from encoding the data in quantum states and from imperfect real hardware, respectively.
- Plane Couette flow: a simple benchmark flow between two parallel plates, one moving relative to the other.
- Quantum advantage: a practical speed or cost gain over the best classical method, which this paper does not claim. · level: research-level

<details><summary>Original abstract</summary>

High-fidelity Computational Fluid Dynamics (CFD) on classical computers is limited by memory and data movement. Quantum computers offer a different trade: a flow field on N grid points can be held in log_2 N qubits. Whether this compact representation can yield a faster solver is an open question. This paper reports the status of one approach, Variational Quantum Computational Fluid Dynamics (VQCFD), which casts the Lattice Boltzmann Method (LBM) as a hybrid quantum-classical computation. We describe QubitFlux, a platform that hosts VQCFD solvers and runs an OpenFOAM-compatible case on classical, simulated-quantum, and quantum-hardware backends. The solver studied here holds each distribution function as M cosine modes and needs no optimizer. We also introduce a nine-level error budget that lets the errors of a quantum CFD solution be switched on one at a time, and apply it to plane Couette flow on a 4x4 lattice on simulated-quantum backends. For this case, the reformulation reproduces classical LBM to machine precision, and with an exact state preparation the representation error is at round-off. In contrast, the sampling error from a finite number of repetitions (shots) per circuit accumulates along the trajectory: at 10^5 shots per circuit, the velocity error after 100 steps is about 10%. Simulated device noise adds a bias that takes the solution past a pre-specified acceptance threshold within five steps. For this case the solver also has a cheap classical counterpart, so the case is a testbed, not a route to advantage. Quantum advantage is realizable only if both errors are under control, the mode count grows slowly enough with N, the quantities of interest stay few as N grows, and the representation has no classical counterpart of similar cost. We claim none here. The results establish a verified baseline, a platform, and a method for measuring progress toward advantage.

</details>

### [Hidden wave turbulence of a fragmenting fluid interface](https://arxiv.org/abs/2612.01322)
*Saini Jatin Rao, Akhil Aravind, Akarsh Choudhary et al.* · `physics.flu-dyn` · arXiv:2612.01322v1 · relevance 0.10

- **In one sentence**: The paper reports that the edge of liquid jets fragmented by blast waves contains both sparse shock-like jumps (giving k^-2 spectra and Burgers-like intermittency) and a nearly Gaussian background that appears to follow the capillary Kolmogorov–Zakharov spectrum k^-15/4, suggesting capillary wave turbulence may persist during catastrophic fragmentation.
- **In plain words**: When a blast wave hits a liquid jet, the liquid surface breaks into droplets, and this paper asks whether the rippling surface before breakup behaves like turbulence. The authors describe two components on the jet edge: rare sharp, shock-like jumps formed as the surface steepens and folds, and a calmer, more random background between them. They report that this background seems to follow a known statistical pattern for small ripples driven by surface tension, which suggests this kind of wave turbulence may continue even under violent breakup.
- **Why it matters**: Violent fragmentation is central to spray, atomization and blast-related engineering, and the text suggests that orderly small-scale wave turbulence may coexist with it rather than being replaced. The connection to practical breakup models is not established in the text, so its implications for those models remain unclear.
- **Background needed**: - Liquid interface: the boundary between a liquid and surrounding gas, here a jet's edge.
- Blast wave: a sudden pressure shock in air that pushes on the liquid.
- Weber number (We ~ 10^3–10^5): ratio of aerodynamic inertia to surface tension; large values mean violent forcing.
- Wavenumber spectrum: a breakdown of how much ripple energy sits at each spatial scale; k^-2 and k^-15/4 are power-law slopes.
- Capillary waves: small ripples whose restoring force is surface tension.
- Wave turbulence: a statistical state where many interacting waves exchange energy across scales, described by Kolmogorov–Zakharov spectra.
- Intermittency: energy concentrated in rare, strong events rather than spread evenly; Burgers-like refers to shock-forming behavior.
- Gaussian: here, a statistically "ordinary" random signal without rare large excursions. · level: research-level

<details><summary>Original abstract</summary>

Whether a liquid interface fragmenting under strong aerodynamic forcing is turbulent remains unclear. The edge of liquid jets fragmented by blast waves (Weber number $We \sim 10^{3}-10^{5}$) reveals two components. Sparse shock-like jumps, formed by interface steepening and folding, set $k^{-2}$ wavenumber spectra and Burgers-like intermittency. Between them, the interface is nearly Gaussian and relaxes toward the capillary Kolmogorov--Zakharov spectrum $k^{-15/4}$, with intrinsic frequency spectra that follow capillary dispersion. Capillary wave turbulence may therefore persist beneath catastrophic fragmentation.

</details>

## Biological physics

### [GPU-parallel flicker spectroscopy of red blood cell populations](https://arxiv.org/abs/2612.02317)
*Jorge Barcenilla Gonz\'alez, Sandra Montalvo-Quir\'os, Claudia Varela-Guisasola et al.* · `physics.bio-ph` · arXiv:2612.02317v1 · relevance 0.12

- **In one sentence**: A GPU-parallel extension of contour-based flicker spectroscopy that tracks membrane fluctuations of all eligible red blood cells in a brightfield video and fits a confined Helfrich model to each cell, applied to 4,729 cells from six donors with a quercetin perturbation test.
- **In plain words**: Red blood cells constantly shimmer in a way that reveals how stiff and tense their outer membranes are. This paper describes a method that measures this shimmer in many cells at once from a standard microscope video, instead of one cell at a time. The authors used it on 4,729 cells from six healthy donors and report differences between donors and a measurable change after a membrane-altering compound, quercetin.
- **Why it matters**: Measuring cell mechanics one cell at a time has limited how many cells can be studied, so a population-scale version could make such measurements practical for large comparisons. The text reports speed and donor-level results, but its relevance to clinical diagnostics or disease is not established here and would need further work.
- **Background needed**: - Red blood cells have a flexible membrane wrapped around a mesh-like cytoskeleton (a protein scaffold under the membrane).
- "Flickering" means the small, spontaneous wobbling of the cell outline, visible in brightfield microscopy.
- Helfrich's model is a standard physics description of how curved membranes bend, using a bending rigidity (resistance to bending) and a tension.
- "Confinement" here refers to how much the cytoskeleton restricts membrane motion.
- Contour tracking follows the cell edge to sub-pixel precision; GPU batching runs many such calculations in parallel on graphics hardware.
- Quercetin is a plant-derived compound used here as a controlled perturbation of the membrane.
- The text is an abstract-level summary; methodological details and validation are not included here. · level: research-level

<details><summary>Original abstract</summary>

The spontaneous membrane fluctuations of red blood cells (RBCs), known as flickering, provide access to membrane mechanics within Helfrich's curvature-elasticity framework. However, contour-based flicker spectroscopy has remained predominantly a single-cell technique, limiting its applicability to population-scale studies. Here, we introduce GPU-parallel flicker spectroscopy to interrogate simultaneously all eligible RBCs within a conventional brightfield recording. Combining deep-learning-based cell selection with GPU-batched sub-pixel contour tracking and motion correction, the method preserves the spatial, temporal and modal structure of individual membrane fluctuations. Increasing the number of tracked cells from one to seven increases the tracking time by only 11%. An instrument-corrected, confined Helfrich model yields cell-resolved estimates of effective bending rigidity, tension and cytoskeletal confinement, complemented by spatially resolved descriptors of membrane dynamics. This multiscale representation transforms conventional videomicroscopy into mechanical maps of cell populations. We demonstrate the method on 4,729 RBCs from six healthy donors, resolving donor-dependent mechanical heterogeneity and detecting the response to a controlled membrane perturbation by quercetin. By extending Helfrich-based membrane fluctuation spectroscopy to the population scale, this technology provides a framework for fluctuation-based mechano-cytometry.

</details>

### [Spheroid rounding conceals lasting changes in cell contacts](https://arxiv.org/abs/2612.01642)
*Liyang Wang, Tao Zhang* · `cond-mat.soft` · arXiv:2612.01642v1 · relevance 0.07

- **In one sentence**: In a three-dimensional vertex model of spheroids, cell-neighbor rearrangements persist after the outline recovers its round shape, with the amount of lasting contact change depending on tissue fluidity, pulse pattern, and early contact measurements that improve forecasts of late remodeling.
- **In plain words**: A round clump of cells can look the same after being pushed and released, even though its cells have swapped some of their neighbors inside. This study uses a computer model of a cell ball to track how much of that hidden reshuffling survives a push-and-recover cycle. The authors report that the leftover contact changes are larger in solid-like tissue than in fluid-like tissue, and that measuring them early can help predict later reshuffling.
- **Why it matters**: Shape alone can hide changes in which cells touch, so a simple early contact measurement may be a more informative readout of tissue memory. The text also reports a forecast check in mouse mammary organoid movies, which suggests possible relevance to real tissues, though the text does not establish how general this is.
- **Background needed**: - Vertex model: a simulation method that represents each cell as a shape (here 3D polyhedra) whose edges and faces can move, used to study tissue mechanics.
- Spheroid / organoid: a roughly spherical clump of cells; organoids are grown from stem cells and resemble small organs.
- Topological memory: a record of which cells are neighbors, which can change even when the overall shape looks unchanged.
- Solid-like vs fluid-like tissue: solid-like tissue keeps cell neighbors fixed; fluid-like tissue lets cells slide and swap partners.
- Pulse: a brief motility-driven push that deforms the tissue; the study compares continuous and interrupted pulses.
- Held-out: data withheld from fitting a forecast model, used to test how well it predicts on new samples. · level: research-level

<details><summary>Original abstract</summary>

Macroscopic shape and cell-displacement fields are standard readouts of tissue mechanics, yet many internal cell packings share the same spherical outline and cells can slide past one another without swapping partners. What breaks this degeneracy -- what determines how much topological memory survives a deformation cycle, and what minimal observable captures it? As a spheroid in a three-dimensional vertex model regains its round outline after a motility pulse, its cells continue to lose their original neighbors. A weak pulse leaves a stable excess of altered contacts in solid-like tissue relative to age-matched undriven controls. In fluid-like tissue the gap narrows as the controls catch up. Pausing between equal bursts lets cells in fluid-like tissue move farther relative to their neighbors during the second burst while changing fewer partners on balance. Sliding along shared faces could accommodate this extra motion. Measuring excess contact change early in recoil improves forecasts based on pulse parameters and peak deformation. The error in predicting late remodeling falls by more than half after continuous pulses and by over a third after interrupted pulses. In membrane movies of six mouse mammary organoids growing without an imposed pulse, adding the first 33 minutes of contact change to shape and cell count cuts the error in forecasting cumulative remodeling over 132 minutes by 43% across held-out organoids.

</details>

## Climate, atmosphere and Earth

### [Generative emulation of past and near-future climate variability](https://arxiv.org/abs/2612.02227)
*Violette Launeau, Mathieu Vrac, Francesco Immorlano et al.* · `physics.ao-ph` · arXiv:2612.02227v1 · relevance 0.19

- **In one sentence**: The paper trains a flow-matching generative model (Genevra) on an Earth System Model large ensemble to emulate joint monthly temperature and precipitation anomalies conditioned on CO2, aerosols and month, then fine-tunes it on reanalysis to correct mean and rare-event statistics.
- **In plain words**: Climate simulations are expensive to run, so they produce only a limited number of runs, which makes very rare extremes hard to estimate. This paper builds a machine-learning model that learns from existing simulation runs and then adjusts itself using real observation-based records. The authors report that after this adjustment, it matches established statistical correction methods on mean conditions, extreme-value statistics and the link between temperature and precipitation, and can generate far more simulated climate variability than the original runs provide.
- **Why it matters**: Estimating how often rare extremes will occur is central to climate risk planning, and cheap emulators that can produce many samples could help with that. The text does not show how well the extreme-event samples hold up in practice, and the "unprecedented sampling" claim rests on the authors' own evaluation, so its reliability should be judged from the full paper.
- **Background needed**: - Earth System Model (ESM): a computer model of the climate system; a "large ensemble" is many runs of the same model with slightly different starting conditions.
- Reanalysis: a gridded historical climate dataset that blends observations with a model.
- Anomaly: the departure of a value from its typical (average) level for that place and month.
- Bias correction: statistical adjustment that nudges model output toward observed statistics.
- Extreme-value statistics: methods for describing the size and frequency of rare, high or low values.
- Flow-matching generative model: a machine-learning method that learns to transform random noise into samples resembling a target dataset, similar in family to diffusion models.
- Emulator: a fast statistical stand-in for a slower physical model. · level: research-level

<details><summary>Original abstract</summary>

Recent climate extremes have exceeded many historical observational records. Yet, estimating changes in those extremes with Earth System Models is limited by their biases and the cost of those simulations, inherently limiting the sampling of the rarest extreme events. To address this gap, we train Genevra, a flow-matching generative model on an Earth System Model large ensemble to learn the joint distribution of monthly temperature and precipitation anomalies as a function of CO2 concentration, aerosols, and month, and fine-tune on reanalysis correcting both mean and rare-event statistics. On mean state, extreme-value statistics and temperature-precipitation dependence, the fine-tuned model performs on par with established statistical bias correction methods. Whereas these methods are limited to the number of realizations the Earth System Model provides, Genevra is able to achieve unprecedented sampling of past and future climate variability at the global scale, including the simulation of rare extreme events.

</details>

### [A stage-by-stage checklist for responsible AI in weather and climate modelling](https://arxiv.org/abs/2612.01953)
*Amirpasha Mozaffari, Filippo Dainelli, Marina Casta\~no et al.* · `physics.ao-ph` · arXiv:2612.01953v1 · relevance 0.15

- **In one sentence**: A practical, stage-by-stage checklist for weather and climate scientists to assess machine learning projects on environmental sustainability, equity and fairness, and trustworthiness and transparency, with examples drawn from existing literature.
- **In plain words**: Machine learning is now used across weather and climate science, but the ethical and environmental principles often discussed for AI are hard to apply in everyday research. This paper turns those discussions into a checklist that researchers can run through at each step of building a model. The checklist covers three areas: the energy and computing cost of a model, fairness to the people and places it affects, and whether the model can be trusted and explained.
- **Why it matters**: Weather and climate models inform decisions about energy, agriculture, and disaster planning, so how they are built matters beyond the science itself. The text does not report any testing of the checklist, so its practical value is untested from the abstract alone.
- **Background needed**: - Machine learning (ML) / AI: computer methods that learn patterns from data rather than following hand-written physics rules alone.
- Earth system modelling: computer simulations of the atmosphere, oceans, land, and ice, used to forecast weather and project climate.
- Model development pipeline: the sequence of steps from choosing data and designing a model, through training and testing, to deployment.
- Responsible AI: the idea that AI should be built with attention to its environmental cost, who benefits or is harmed, and whether people can understand and rely on it.
- Checklist: a set of questions a practitioner asks themselves at each stage, with suggested actions. · level: introductory

<details><summary>Original abstract</summary>

As machine learning and artificial intelligence find their way into nearly every aspect of climate, weather, and Earth system modelling, it is worth analysing how our design decisions shape the science, the computational resources required, and the communities affected by our models. A growing body of literature discusses the ethical, equitable, green, transparent, and trustworthy implementation of ML/AI in Earth and environmental sciences, yet translating these principles into day-to-day research practice remains a challenge. Here, we distill these discussions into a practical checklist that ML/AI and Earth science practitioners can use to assess their own applications across three dimensions of responsible AI: environmental sustainability, equity and fairness, and trustworthiness and transparency. For each question, we point to concrete examples and actionable suggestions from recent literature, in order to bridge the gap between aspirational principles and the decisions researchers face at every stage of the model development pipeline.

</details>

## Cosmology

### [Studies on clustering of dynamical dark energy](https://arxiv.org/abs/2612.02032)
*Yunliang Ren, Hoernisa Iminniyaz, Xiaofeng Yang et al.* · `astro-ph.CO` · arXiv:2612.02032v1 · relevance 0.17

- **In one sentence**: A cosmology study testing whether dynamical dark energy (with a CPL equation of state and PPF perturbation framework) clusters, using priors on the rest-frame sound speed and a range of CMB, lensing, supernova, BAO and growth data.
- **In plain words**: Dark energy is the unknown cause of the universe's accelerating expansion, and recent DESI measurements hint that it may change over time. This paper asks whether dark energy also clumps under gravity, a property set by its "sound speed," and tests this against several combined datasets. The authors find the clustering properties are only weakly constrained, with no clear sound speed and no strong sign that dark energy clumps.
- **Why it matters**: If dark energy clustered noticeably, it would change how cosmologists interpret galaxy surveys and the growth of cosmic structure, so the question matters for the dark energy picture. The text reports that the gain over standard ΛCDM comes mainly from letting the equation of state evolve, not from the sound speed, so the result is a limit on the current data rather than a discovery.</why>
<parameter name="background">- Dark energy: the unknown component driving cosmic acceleration; standard ΛCDM treats it as a constant.
- Equation of state w: the ratio of dark energy's pressure to its energy density; the CPL form lets it vary as w0 + wa(1−a).
- Sound speed c_s²: sets how dark energy's density fluctuations spread; a low value means it can clump, a high value means it stays smooth.
- PPF (parameterized post-Friedmann): an approximate way to compute dark energy perturbations in cosmological codes.
- Data sets: Planck and ACT CMB measurements, CMB lensing, supernova compilations (PantheonPlus, DES-Dovekie), DESI baryon acoustic oscillations (galaxy-clustering ruler), and cosmic chronometers (ages of galaxies from their expansion).
- Bayesian model comparison: judging which model the data favour, accounting for extra parameters.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Recent results from the Dark Energy Spectroscopic Instrument (DESI) suggest that the dark energy equation of state may evolve, motivating a test of its clustering properties. We use the Chevallier--Polarski--Linder (CPL) parametrization and the parameterized post-Friedmann (PPF) framework for dark energy perturbations, exploring the rest-frame sound speed with uniform priors on $c_s^2$ and $\log_{10}c_s^2$ and considering the limiting case $c_s^2=0$. The main data combination includes Planck primary cosmic microwave background (CMB) data, the joint CMB lensing likelihood from the Atacama Cosmology Telescope (ACT) DR6 and Planck PR4, PantheonPlus supernovae, DESI DR2 baryon acoustic oscillation (BAO) data, and Weyl potential measurements. Alternative combinations include DES-Dovekie supernovae and a late-time combination with cosmic chronometer (CC) data. For the full data combination, the uniform $c_s^2$ prior gives an almost featureless posterior, while the logarithmic prior yields a broad non-Gaussian distribution with greater weight at larger $c_s^2$, although small values remain allowed. Model comparison indicates that the improvement over the standard $\Lambda$ cold dark matter ($\Lambda$CDM) model arises mainly from allowing the CPL equation of state to evolve, whereas introducing the sound speed as an additional free parameter provides no consistent advantage over smooth $w_0w_a$CDM. Overall, current observations leave the clustering properties of dynamical dark energy only weakly constrained, with no clear determination of a characteristic sound speed and no statistically compelling indication of substantial dark energy clustering.

</details>

### [Charged-lepton asymmetries reshape neutrino flavor evolution in the early Universe](https://arxiv.org/abs/2612.02366)
*Julien Froustey, Cyril Pitrou* · `hep-ph` · arXiv:2612.02366v1 · relevance 0.16

- **In one sentence**: The paper argues that charged-lepton asymmetries, previously neglected, give a mean-field contribution to neutrino oscillations that substantially changes how flavor-dependent neutrino asymmetries evolve before big-bang nucleosynthesis, and it introduces a multi-momentum treatment of this epoch.
- **In plain words**: In the first seconds after the Big Bang, the early universe contained more of some kinds of leptons (particles like electrons and neutrinos) than of their antiparticles, and neutrinos swap between types as they oscillate. This paper says that earlier studies left out a small imbalance in the charged leptons, and that this imbalance changes how the neutrino imbalances get redistributed. The authors build a more detailed model that tracks neutrinos at many different energies and report that the resulting evolution is noticeably different.
- **Why it matters**: These early lepton imbalances affect predicted light-element abundances and cosmic microwave background patterns, so getting their evolution right matters for turning those measurements into constraints on physics. The text does not quantify how large the effect is on observables, so its practical impact remains to be checked against the full paper.
- **Background needed**: - Lepton asymmetry: an excess of particles over antiparticles for a lepton type (electron, muon, tau, or their neutrinos), possibly much larger than the matter excess in the universe.
- Neutrino oscillation: neutrinos change between three flavors (electron, muon, tau) as they travel; in dense early-universe plasma this is modified by a "mean-field" effect, an average push from the surrounding particles.
- Big-bang nucleosynthesis (BBN): the formation of light elements like helium and deuterium in the first few minutes; its predictions depend on neutrino content.
- Cosmic microwave background (CMB): the leftover radiation from about 380,000 years after the Big Bang, used to measure cosmic conditions.
- MeV era: the period, around a second after the Big Bang, when neutrinos were still coupled to the plasma and it was hot enough for these effects to matter.
- Multi-momentum treatment: tracking neutrinos across a range of energies rather than using one representative energy. · level: research-level

<details><summary>Original abstract</summary>

Primordial lepton asymmetries, possibly orders of magnitude larger than the baryon asymmetry, are key properties of particle physics in the early Universe. However, connecting them to cosmological observables, such as light-element abundances or cosmic microwave background anisotropies, requires an accurate treatment of their redistribution by neutrino oscillations prior to big-bang nucleosynthesis. We show that this evolution is dramatically altered when one includes the effect of charged-lepton asymmetries, which were prematurely neglected in previous studies. Indeed, even if small, they have a mean-field contribution to neutrino oscillations that strongly delays and eventually alters flavor conversions in the MeV era. We introduce a consistent, multi-momentum treatment of lepton asymmetries throughout this epoch, obtaining new preferred directions in the parameter space of flavor-dependent asymmetries.

</details>

## Galaxies

### [Formation of supermassive black holes in galactic nuclei. III. Merging intermediate-mass black holes and intermediate-mass ratio inspirals as LISA probes of seed growth](https://arxiv.org/abs/2612.00175)
*Abbas Askar* · `astro-ph.GA` · arXiv:2612.00175v1 · relevance 0.24

- **In one sentence**: A population-synthesis study predicting how many gravitational-wave events from merging intermediate-mass black holes (and intermediate-mass ratio inspirals) the LISA space detector could see, and how gas accretion onto the central black hole changes those predictions.
- **In plain words**: The paper asks whether a future space-based gravitational-wave detector, LISA, could spot collisions between black holes of intermediate mass that sink into the centres of galaxies. These mid-sized black holes may be the seeds that grow into supermassive black holes. The authors simulate galaxies and their central star clusters across 42 models and count the expected detections.
- **Why it matters**: It links a open question about how supermassive black holes form to a specific observable signal that LISA could measure. The text expects only a few detections, so it is a constraint on the scenario rather than a confirmed test, and the authors also warn that other formation routes can produce similar signals.
- **Background needed**: - Intermediate-mass black hole (IMBH): a black hole of roughly 100 to 100,000 times the Sun's mass, between stellar and supermassive sizes.
- Supermassive black hole: a black hole of millions to billions of solar masses, found at galaxy centres.
- Nuclear star cluster (NSC): a dense cluster of stars at the centre of a galaxy.
- Dynamical friction: the drag that makes massive objects sink toward a galaxy's centre over time.
- Eddington rate: the maximum steady growth rate of a black hole when gas pushes outward against its pull; 10% of it means growth well below that limit.
- Gravitational waves: ripples in spacetime from merging black holes; LISA is a planned space detector for them.
- Intermediate-mass ratio inspiral (IMRI): a smaller black hole spiralling into a much larger one, with mass ratio between about 1e-4 and 1e-2.
- Gravitational-wave recoil: a kick that merging black holes can receive, which can eject them from the galaxy centre.
- Population synthesis: statistical simulation of many galaxies to predict the overall population of events. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-mass black holes (IMBHs) formed in dense star clusters can reach galactic centres when their host clusters sink by dynamical friction and merge into nuclear star clusters (NSCs). These IMBHs could seed supermassive black holes or contribute to their growth. We predict the number and properties of mergers detectable with the Laser Interferometer Space Antenna (LISA) when multiple IMBHs reach the same nucleus, and assess whether these observations could constrain this formation and growth scenario. We extend our population synthesis of galaxies and NSCs to follow IMBH delivery, central black hole growth through gas accretion, mergers, and gravitational-wave recoil. We compute expected LISA detections for 42 models. In our fiducial model, the central black hole doubles its mass every 300 Myr, about 10% of the Eddington rate. We expect 2.3 detections in four years using the present-day number density of galaxies, or 0.76 using the observed number density of galaxies of the same stellar mass at the merger redshift. For NSCs assembled between redshifts 4 and 1, our models give 0.1-6 detections, depending mainly on how many IMBHs reach the nucleus and when they arrive. Gas accretion increases the fraction of detected heavy intermediate-mass ratio inspirals (IMRIs; mass ratios $10^{-4} \le q < 10^{-2}$) from 2.3% to 23%. This difference remains when less favourable assumptions are combined, but with six times fewer detections. LISA could constrain this scenario, although few detections are expected. In our fiducial models, the probability of detecting at least one IMRI in four years is 41% with accretion and 5% without it. However, IMBHs merging with a pre-existing massive black hole also produce IMRIs. A high IMRI fraction alone would therefore not establish growth of a delivered seed by gas accretion. Other formation channels and model uncertainties must be considered.

</details>

### [Cosmic Distances from Neutrino Spectra](https://arxiv.org/abs/2612.00166)
*Gonzalo Herrera* · `astro-ph.CO` · arXiv:2612.00166v1 · relevance 0.18

- **In one sentence**: The paper proposes using the energy spectrum of high-energy neutrinos from accreting supermassive black hole coronae, via a luminosity-hardness relation, as a distance indicator that could constrain the Hubble constant and neutrino opacity of the Universe.
- **In plain words**: Astronomers measure how far away objects are using a "ladder" of methods, almost all based on light. This paper proposes a different rung: the energy pattern of neutrinos, tiny particles that pass almost unhindered through space, coming from giant black holes at the centers of galaxies. The authors argue that brighter sources of these neutrinos look "harder" (carry more high-energy particles), which could be used to infer distance, similar to how brighter type Ia supernovae fade more slowly.
- **Why it matters**: If the relation holds, it would give a distance method that does not depend on light, which could help with the ongoing disagreement over the Hubble constant (the rate at which the Universe expands). The text only shows that the two brightest nearby Seyfert galaxies in IceCube data are consistent with the predicted relation, so its value depends on whether a larger sample supports it.
- **Background needed**: - The cosmic distance ladder: a chain of distance methods, each calibrated by the one before, used to measure how fast the Universe expands (the Hubble constant).
- Type Ia supernovae: exploding stars with a known peak brightness, used as standard candles to measure distance.
- Neutrinos: nearly massless, weakly interacting particles; IceCube is a detector in Antarctic ice that records them.
- Accreting supermassive black holes: black holes at galaxy centers that pull in gas; a hot surrounding region called a corona can accelerate protons, which produce neutrinos.
- Spectral index: a number describing how the brightness of a source falls off across energies; a "harder" spectrum has more high-energy output.
- Seyfert galaxies: galaxies with bright, active central black holes; NGC 1068 and NGC 4151 are two examples.
- Calibration: fixing a relation using objects whose distances are already known independently.
- Opacity to neutrinos: whether high-energy neutrinos are absorbed on their way across the Universe. · level: research-level

<details><summary>Original abstract</summary>

The cosmic distance ladder has so far been built almost entirely with photons. Here we show that high-energy neutrinos can measure cosmic distances with their own spectra. In the coronae of accreting supermassive black holes, the maximum proton energy sets both the neutrino luminosity and the spectral index seen by neutrino telescopes, so that brighter sources appear harder, much as brighter type Ia supernovae fade more slowly. The spectrum fixes where the proton cutoff lies but not how much power is injected below it, but in coronal models that normalization is expected to follow the black hole mass. Calibrated on nearby sources with redshift-independent distances, the relation would turn neutrino telescopes into a distance ladder able to measure the Hubble constant below 10% precision and to test the opacity of the Universe to high-energy neutrinos. The two currently brightest Seyfert galaxies in IceCube data, NGC 1068 and NGC 4151, are consistent with the predicted relation. Once established with a larger population of sources, this luminosity-hardness calibration would enable an independent, direct neutrino cosmology.

</details>

## Exoplanets and planetary science

### [The Rarity of Accreting Protoplanets in the Full VLT/MUSE H$\alpha$ Census](https://arxiv.org/abs/2612.00183)
*Zhuhai Li, Ruobing Dong, Jun Hashimoto et al.* · `astro-ph.EP` · arXiv:2612.00183v1 · relevance 0.13

- **In one sentence**: A VLT/MUSE survey of 60 protoplanetary disks searches for H-alpha emission from accreting protoplanets, recovers known companions, reports one new candidate (HD 34282), and gives 14% as a one-sided 95% upper limit on the fraction of disks hosting an H-alpha-bright planet at 40-100 au.
- **In plain words**: Young stars are surrounded by disks of gas and dust, and some baby planets within them pull in gas and glow faintly at a specific red light (H-alpha). This paper reports a large telescope search of 60 such disks for that glow. The team found one new candidate, and the results suggest that planets bright enough to match the known examples are fairly rare, though fainter ones could not be ruled out.
- **Why it matters**: Direct detections of forming planets are still rare, so a statistical limit on how often they occur helps test planet-formation theory. The authors note that the survey is much less sensitive to fainter accreting planets, so the occurrence of those remains poorly constrained.
- **Background needed**: - Protoplanets: young planets still forming and gathering gas from their surrounding disk.
- Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- H-alpha (H$\alpha$): a specific red spectral line of hydrogen; accreting gas emits it, so it can reveal planets that are still growing.
- MUSE: an instrument on ESO's Very Large Telescope (VLT) that records spectra across a wide field, letting astronomers look for this line.
- Millimeter-continuum substructures: rings and gaps seen in dust emission, often hinting at unseen planets.
- Sensitivity limit (5 sigma): the faintest signal that can be detected with high statistical confidence; non-detection only rules out planets brighter than this.
- au (astronomical unit): the Earth-Sun distance, used to measure separations between a star and a planet.
- Upper limit / occurrence rate: a bound on how common something is, not a measured value. · level: intermediate

<details><summary>Original abstract</summary>

Accreting protoplanets embedded in protoplanetary disks provide a direct view of ongoing planet formation. Yet confirmed examples remain rare, and their occurrence rate is poorly constrained. Here we present a systematic VLT/MUSE H$\alpha$ search for accreting protoplanets in 60 protoplanetary disks, the largest survey of this kind to date. Over 85% of the targets show resolved millimeter-continuum substructures. Using a uniform reduction and sensitivity-estimation framework, we recover all previously reported companions in the usable field of view, identify a new H$\alpha$ companion candidate around HD 34282, and derive $5\sigma$ H$\alpha$ line-luminosity limits for all targets. We use three known H$\alpha$-emitting protoplanets, PDS 70 b, PDS 70 c, and WISPIT 2b, as empirical benchmarks for interpreting these limits. Twenty observations are sensitive to planets no fainter in H$\alpha$ than WISPIT 2b throughout projected separations of 40-100 au. No such planet is detected in this sensitivity-selected subsample, yielding a one-sided 95% upper limit of 14% on the fraction of disks hosting at least one such planet. By contrast, only six and two observations reach the H$\alpha$ luminosities of PDS 70 b and c, respectively, throughout the same interval, leaving the occurrence of these fainter accreting planets poorly constrained. For a fiducial PDS 70 c-like planet, our H$\alpha$ limits also imply typical planet-to-star accretion-rate ratio upper limits of $\lesssim 0.01$, assuming negligible local extinction and the adopted H$\alpha$--accretion relations. These results provide a statistical benchmark for the occurrence and growth of H$\alpha$-bright giant planets, while highlighting the limited sensitivity to fainter accretors.

</details>

### [Study of D-region Ionospheric Response to Solar Ionization Using Electron Continuity-Based Modeling and Very Low Frequency Signal Propagation Analysis](https://arxiv.org/abs/2612.00893)
*Sayak Chakraborty* · `astro-ph.SR` · arXiv:2612.00893v1 · relevance 0.11

- **In one sentence**: A thesis that models electron density in Earth's lower ionosphere (the D-region) during solar flares and quiet periods using the electron continuity equation, and links the results to simulated very low frequency (VLF) radio signal propagation, including comparisons with observations over India.
- **In plain words**: This work studies the thin layer of charged particles high in the atmosphere, about 60 to 80 km up, that reflects long-wave radio signals. It uses a physics-based computer model to simulate how that layer responds when intense X-rays from solar flares and ordinary sunlight add ionization, and then checks whether the simulated radio signals match real recordings. The author reports that the model agrees with observations for several flare events and with quiet-time signals across several stations in India.
- **Why it matters**: Changes in this lower layer affect how radio signals travel and how space weather from the Sun reaches the ground, so a model that reproduces observed signals without tuning to them could be useful for monitoring. The text does not give a broader claim about its impact, and the exoplanet label on the field does not match the content, which is entirely about Earth's atmosphere.
- **Background needed**: - Ionosphere: the upper atmosphere, partly ionized by sunlight; the D-region is its lowest part (roughly 60 to 90 km).
- Solar flare: a sudden burst of X-rays and extreme ultraviolet light from the Sun that ionizes the D-region within minutes.
- Electron density: how many free electrons are present per unit volume; it controls how radio waves are reflected.
- Electron continuity equation: a bookkeeping equation that balances how electrons are created, lost, and moved.
- VLF (very low frequency, about 3 to 30 kHz): long-wave radio signals that bounce between the ground and the D-region, so their strength reveals changes there.
- Solar zenith angle: how high the Sun sits in the sky; it sets how much radiation reaches a given place.
- Solar cycle: the roughly 11-year rise and fall of solar activity; the text covers Cycle 24 (2008 to 2019).
- Wait's parameters and LWPC: standard descriptors of the VLF waveguide and a standard propagation model used to compute the signal. · level: research-level

<details><summary>Original abstract</summary>

This thesis presents a comprehensive investigation of the Earth's lower ionosphere (D-region) using a physics-based numerical modeling framework. The Electron Continuity Equation (ECE) is solved to simulate electron density (Ne) variations during solar flares, primarily driven by solar X-ray radiation. The effects of solar zenith angle are incorporated to examine the spatio-temporal evolution of Ne across different latitudes and seasons. A key contribution is the characterization of the D-region electron density response time delay (dt), defined as the time lag between peak solar X-ray flux and the corresponding peak in Ne. Annual variations reveal the influence of solar zenith angle and slant radiation effects. Statistical analysis of 455 solar flares shows a weak and dispersed inverse relationship between dt and peak X-ray flux. Altitude-dependent analysis across 60-80 km reveals a non-monotonic variation in dt, with a transition near 74-75 km. The model is further extended to incorporate solar EUV radiation under quiet conditions during Solar Cycle 24 (2008-2019). The resulting electron density profiles exhibit a dual-peak structure during solar maximum, consistent with the Gnevyshev gap, and are validated against the IRI model. An integrated autonomous framework couples the ECE-based model with log-linear extraction of Wait's parameters and the LWPC propagation model to simulate sub-ionospheric VLF signal amplitudes without observational tuning. The simulations show strong agreement with observations for multiple solar flare events and propagation paths. Finally, the framework is applied to quiet-time multi-station VLF observations over India, reproducing diurnal, seasonal, and geographical variations. This work establishes a physics-based approach linking solar forcing, D-region dynamics, and VLF propagation.

</details>

## High-energy astrophysics

### [Cosmic Rays from High-z Massive Halos](https://arxiv.org/abs/2612.00621)
*Zhi-Qiu Huang, Yutaka Ohira* · `astro-ph.HE` · arXiv:2612.00621v1 · relevance 0.18

- **In one sentence**: A theoretical study of how accretion shocks in massive dark matter halos at redshift about 10 may accelerate cosmic-ray electrons and protons, and what X-ray emission and intergalactic heating these cosmic rays could produce.
- **In plain words**: This paper looks at the very early universe, roughly when it was only a few hundred million years old, and asks whether high-energy particles called cosmic rays could have been produced there. The authors consider gas falling into very massive clumps of dark matter, where shock waves may speed particles up. They estimate the highest energies these particles could reach, and the faint X-rays and gas heating that might follow.
- **Why it matters**: Cosmic rays from the early universe may have changed how the gas between galaxies was heated, ionized, and magnetized, which affects how the first structures formed. The text presents this as a theoretical estimate of a possibly detectable X-ray signal, and it does not claim an observation, so its real-world significance remains uncertain.
- **Background needed**: - Cosmic rays: fast-moving charged particles (electrons and protons) accelerated to very high energies.
- Dark matter halo: a large, invisible clump of dark matter that gravitationally pulls in ordinary gas.
- Accretion shock: a shock wave formed where infalling gas slams into the halo's hot interior; these shocks can accelerate particles.
- Redshift about 10: a time when the universe was roughly 500 million years old; higher redshift means earlier.
- Intergalactic medium (IGM): the thin gas filling space between galaxies.
- Inverse-Compton scattering: a process where high-energy electrons boost low-energy background microwave photons into X-rays.
- Cosmic microwave background (CMB): the leftover glow from the early universe, filling all of space.
- Ionization and heating: knocking electrons off atoms and raising gas temperature. · level: research-level

<details><summary>Original abstract</summary>

The impacts of cosmic rays (CRs) on cosmological evolution at the early universe are still an open question. These first-generation CRs are proposed to heat up and ionize intergalactic medium (IGM) and generate magnetic fields in large scales. In this work, we investigate CR acceleration by accretion shocks in massive dark matter halos at the redshift of $\sim 10$, where the cooling of shocked thermal gas can be ignored. The maximum accelerated energies of both electrons and protons are discussed. A potential detectable X-ray emission is expected, which is produced by inverse-Compton scattering between CR electrons and cosmic microwave background photons. These X ray could heat the IGM. Only CR protons with energy close to the maximum energy could escape into the IGM, whose cooling timescales due to collision with thermal particles are longer than the age of the universe at high redshift. Although two body scattering with these CRs can hardly heat up IGM, collective processes of CRs in IGM could efficiently heat IGM.

</details>

### [Starclashes: X-Ray Bursts from Relativistic Stellar Collisions near Massive Black Holes](https://arxiv.org/abs/2611.40309)
*Huan Yang, Mengqi Yang, Houyi Sun et al.* · `astro-ph.HE` · arXiv:2611.40309v1 · relevance 0.17

- **In one sentence**: Proposes that stars orbiting close to supermassive black holes collide with surrounding stars at relativistic speeds (~0.1c), producing shock-heated fireballs that the authors predict as X-ray bursts lasting hours, with possible optical and radio afterglows.
- **In plain words**: Some galaxies' central black holes flare up in repeated bursts called quasi-periodic eruptions, which may come from a star crashing through a disk of gas. This paper asks whether a companion star near the black hole could also be hit by other stars, and what such crashes would look like. The authors estimate how often these collisions happen using computer models of crowded star clusters, and simulate the resulting hot blast, which they predict would give off X-rays for one to several hours.
- **Why it matters**: If these collisions occur, they would give a new kind of flash from galactic centers and a way to probe the stars packed closest to supermassive black holes, which are hard to observe directly. The link to the eruption-flare observations is an interpretation the authors propose, not something the text confirms.
- **Background needed**: - Supermassive black holes sit at the centers of galaxies and have masses of millions to hundreds of millions of Sun's masses.
- Quasi-periodic eruptions (QPEs) are repeating X-ray flares from some galaxy centers; one proposed cause is a star passing through a gas disk around the black hole.
- A gravitational radius is a natural unit of distance near a black hole, set by its mass; "hundreds" of them means a fairly close orbit.
- Relativistic speed here means a sizable fraction of light speed (0.1c is one tenth of light speed).
- Fokker-Planck models are statistical simulations of how stars in a dense cluster gain or lose energy and move over time.
- Radiation hydrodynamics simulations track both the flow of gas and the light it emits.
- Collision rates are quoted per companion per year; the abstract gives about 10^-5 to 10^-4 per year. · level: research-level

<details><summary>Original abstract</summary>

The star-disk collision interpretation of quasi-periodic eruptions suggests that some supermassive black holes host stellar companions at orbital separations of order hundreds of gravitational radii. Using time-dependent Fokker-Planck models of nuclear star clusters, we estimate that these companions undergo collisions with surrounding stars at rates of $O(10^{-5}-10^{-4})\,\mathrm{yr}^{-1}$ per companion for black hole masses of $10^6-10^8 M_\odot$. With relative velocities of order $0.1c$, such starclashes generate energetic, shock-heated fireballs. Our three-dimensional radiation hydrodynamics simulations predict luminous X-ray bursts lasting one to several hours. Reprocessing of the fireball radiation by nearby gas clouds and interaction of the ejecta with the gaseous medium may produce optical and radio counterparts, respectively. Subsequent tidal disruption and accretion of the collision debris may power additional emission. These transients may provide an independent probe of stellar populations in the immediate vicinity of supermassive black holes.

</details>

## Stars and the Sun

### [Large-sample Statistics of Flares in Eclipsing Binaries Based on TESS and Gaia Data](https://arxiv.org/abs/2612.01822)
*Yu-Fei Chen, Sheng-Bang Qian, Li-Ying Zhu et al.* · `astro-ph.SR` · arXiv:2612.01822v1 · relevance 0.08

- **In one sentence**: A statistical survey of flares in 3420 TESS eclipsing binaries, using Gaia DR3 component parameters, that reports flare rates by spectral type, a flare frequency index near 1.68, and comparisons between binary and single-star flares.
- **In plain words**: Stars sometimes release sudden bursts of light called flares. This paper looks for them in a large set of star pairs that pass in front of each other (eclipsing binaries), using data from NASA's TESS satellite. The authors built an automated method to spot flares and estimate how much energy each one released, then compared flare behavior with the basic properties of the stars.
- **Why it matters**: Most earlier flare studies focused on single stars, especially rare superflares, so a large statistical sample is a useful complement. The results may bear on how stellar magnetic activity evolves and on whether flaring stars are hospitable to planets, though the text itself does not establish those links.
- **Background needed**: - Stellar flare: a sudden brightening of a star's surface, caused by magnetic energy being released.
- Eclipsing binary: two stars orbiting each other so that they periodically block each other's light, producing dips in brightness.
- TESS: a NASA space telescope that measures star brightness over time (light curves).
- Gaia DR3: a catalog of precise star positions, distances and physical properties, used here for each component's parameters.
- Spectral type: a classification (A, F, G, K, M) based on surface temperature; M stars are the coolest and dimmest common dwarfs.
- Flare frequency distribution dN/dE: how often flares of a given energy occur; a steeper slope means small flares are much more common than big ones.
- Superflare: an unusually energetic flare, far larger than typical solar flares. · level: research-level

<details><summary>Original abstract</summary>

Stellar flares are one of the most prominent phenomena on the surface of stars, and they can have a profound impact on the space environment, constrain the stellar magnetic evolution theory, and support livable exoplanet surveys. Limited by observations, previous research was aimed at individual flaring stars, especially those with superflares. Here we searched for flares in a large-scale eclipsing-binary catalog to check their overall behavior. We constructed a new method to automatically recognize flares, extract the flare signal from a light-curve base on the adjacent flux-difference array, and calculate flare energy in terms of the synthetic luminosity of binaries. Utilizing this method, we analyzed 3420 Transiting Exoplanet Survey Satellite (TESS) eclipsing binaries, 1330 of which return 9090 flare signals. Based on the result, we provide statistics that show relations between flare behavior and individual component parameters that are obtained from Gaia DR3. The main conclusions include: (1) the flare rate among different spectral types of stars increases from A to M types, and over 60% of M-type stars in binaries have flares; (2) the frequency of flares $dN/dE \sim 1.68 \pm 0.05$, and this is similar to the most active G-type dwarfs; (3) flares on binaries emit more energy and last longer than those on single stars; (4) the peak ratio of flares is constrained partly by tidal potential, which may lead to multiple nanoflares causing an extended cooling timescale.

</details>

### [The Deep Euclid Bulge Survey: 150 million stars, the IMF across the bulge, and the discovery of wide binaries](https://arxiv.org/abs/2612.00156)
*Cheyanne Shariat, Daniel R. Weisz, Kareem El-Badry et al.* · `astro-ph.GA` · arXiv:2612.00156v1 · relevance 0.06

- **In one sentence**: Using deep Euclid imaging of the Galactic Bulge (about 150 million stars over 5.1 deg²) combined with 2004–2005 HST images, this paper reports the stellar initial mass function, a wide-binary fraction about one-third of the solar neighborhood value, and a catalog meant to support the upcoming Roman Bulge survey.
- **In plain words**: The paper builds a large, deep star catalog of the central bulge of our Milky Way using the Euclid space telescope. From it, the authors estimate how many stars of each mass form and find that this pattern looks nearly the same across the inner bulge. They also find pairs of stars that drift together across the sky at wide separations, and fewer of them than near the Sun, which they attribute to passing stars breaking these pairs apart over billions of years.
- **Why it matters**: The bulge is a hard place to study because it is crowded and dusty, so a catalog that goes deeper and resolves more stars is useful in itself. It also gives the Roman telescope team a reference dataset and early positions for stars Roman will later monitor. The wide-binary deficit links star formation to the dynamical history of dense stellar environments, though the interpretation rests on the authors' modelling and should be checked by others.
- **Background needed**: - Galactic Bulge: the dense, dusty central region of the Milky Way, full of old stars.
- Euclid and HST: space telescopes; Euclid gives wide, deep images, HST gives older images used to measure motion over 20 years.
- Photometry and astrometry: measuring star brightness and precise positions on the sky.
- Completeness: the fraction of real stars a survey actually detects at a given brightness; artificial star tests measure this.
- Initial mass function (IMF): the relative number of stars born at each mass; its slope describes how steeply numbers fall with mass.
- Wide binary: two stars orbiting each other at thousands of astronomical units (one au is the Earth–Sun distance), weakly bound and easily broken apart.
- Proper motion: the apparent drift of a star across the sky over time; comoving pairs drift together.
- Gaia DR3: a star-position reference catalog used to calibrate positions. · level: research-level

<details><summary>Original abstract</summary>

We present a deep photometric and astrometric catalog of the Galactic Bulge with Euclid, containing about 150 million stars over 5.1 deg$^2$ at 0.1 arcsec resolution. By performing crowded-field photometry of all 16 exposures with DOLPHOT, we resolve about three times more stars and reach 2--3 mag deeper than the public Q2 catalog. Using artificial star tests, we quantify the survey sensitivity, finding 50% completeness at $I_E\approx24$ (AB) in crowded fields and $I_E\approx26.5$ in the sparsest (dustiest) regions. We calibrate stellar positions to the Gaia DR3 reference frame, reaching a precision of 0.7 mas at $I_E<20$ and 2.8 mas at $I_E\approx24.3$. After correcting for extinction and incompleteness, the density of G/K stars falls from about 6,500 arcmin$^{-2}$ at 200 pc from the Galactic Center to about 2,700 arcmin$^{-2}$ at 400 pc. Scaling these densities, we predict that the five Roman bulge fields contain 120--260 million stars brighter than F146 = 23--25. The completeness-corrected catalog indicates a nearly uniform initial mass function across the inner bulge. The IMF slope ranges from $\alpha=-2.31$ to $-2.50$ over 0.66--0.84 $M_\odot$, with a mean of $-2.39\pm0.05$. Combining Euclid with HST images from 2004--2005, we measure 20-year proper motions in two small regions with a precision of $\sim0.1$ mas yr$^{-1}$. Both regions show an excess of comoving pairs at 1,000--4,100 au, revealing a population of wide binaries in the bulge. We infer an intrinsic wide binary fraction of about 2% at 1,000--5,000 au, roughly one-third that of the solar neighborhood. This deficit is well explained by disruption from stellar flybys in the dense bulge over about 10 Gyr. The catalog has roughly the resolution and depth of the Roman Galactic Bulge Time Domain Survey and provides an early astrometric epoch, optical reference and short-baseline light curves for stars Roman will monitor.

</details>

## Chemical physics

### [Real-Time TDDFT with the Skala Neural-Network Functional: Excitation Energies and Current-Density Correction](https://arxiv.org/abs/2612.02286)
*Pulkit Joshi, Marek Sierka* · `physics.chem-ph` · arXiv:2612.02286v1 · relevance 0.15

- **In one sentence**: The paper implements the neural-network exchange-correlation functional Skala in TURBOMOLE via GauXC and benchmarks it for real-time TDDFT excitation energies on QUEST valence states, with and without a current-density-corrected kinetic energy density.
- **In plain words**: The paper tests a machine-learned formula for approximating how electrons interact inside molecules, used to predict the energies at which molecules absorb light. The authors added this formula to a standard quantum chemistry program and compared its predictions against reference data for many molecular excitations. They also checked how a correction based on electron current flow shifts those energies.
- **Why it matters**: Predicting excitation energies accurately is central to modelling light absorption and photochemistry, so a learned functional that performs comparably to established hybrid methods without exact exchange is of interest. The paper's results are mixed: it does well on pi-to-pi* states but is weaker on charge-transfer and Rydberg states, so its broader usefulness is not yet settled.
- **Background needed**: - Density functional theory (DFT): a standard way to compute molecular electron behaviour by working with electron density rather than full wavefunctions.
- Exchange-correlation functional: the approximate part of DFT that accounts for electron interactions; Skala is a neural-network version of this.
- Time-dependent DFT (TDDFT): extends DFT to predict how molecules respond to light, giving excitation energies (the energy needed to lift an electron to a higher state).
- Real-time TDDFT: simulates electron motion over time rather than solving for excitations directly.
- Hybrid functionals (e.g. PBE0, CAM-B3LYP): include a share of exact exchange; Skala contains none.
- Benchmark and error metrics: mean absolute error (MAE) in electronvolts (eV) measures average deviation from reference values.
- Pi-to-pi* (π→π*), n-to-pi*, charge-transfer and Rydberg states: classes of electronic excitations with different characters.
- Meta-GGA functionals (TPSS, r2SCAN): intermediate-complexity approximations that use kinetic energy density. · level: research-level

<details><summary>Original abstract</summary>

We report the implementation of the neural-network exchange-correlation functional Skala in TURBOMOLE through GauXC and its use in real-time time-dependent density functional theory with the current-corrected kinetic energy density. Although Skala contains no exact exchange and was trained without molecular excitation energies, it gives a mean absolute error of 0.21 eV for 34 bright valence states selected from the QUEST database, compared with 0.26 eV for CAM-B3LYP and 0.39 eV for the meta-generalized gradient approximations TPSS and r$^2$SCAN, and for the 26 $\pi\to\pi^*$ states among them it has the smallest mean absolute error of the nine functionals tested. It is less accurate than PBE0 and CAM-B3LYP for the compounds of the QUEST charge-transfer set, where its error increases with the charge-transfer character assigned in QUEST, and for Rydberg states in the def2-TZVPD basis set; over all 49 valence states its mean absolute error of 0.24 eV is close to the 0.23 eV of CAM-B3LYP. The current correction lowers all 50 valence excitation energies examined, by 0.022 eV on average for $\pi\to\pi^*$ states and by up to 0.306 eV for $n\to\pi^*$ and $\sigma\to\pi^*$ states of small molecules, in agreement with a first-order estimate, and changes the mean absolute errors by 0.02 eV or less.

</details>

### [Exact virial relation linking kinetic correlation and total energy for approximate density functionals](https://arxiv.org/abs/2612.02427)
*Raina Y. Xu, Viktor N. Staroverov* · `physics.chem-ph` · arXiv:2612.02427v1 · relevance 0.15

- **In one sentence**: The paper shows that the total energy from common density-functional approximations satisfies the virial relation T_s + T_c = -E for atoms and stationary molecules in the complete-basis-set limit, with a nuclear-force correction for nonstationary geometries, so T_c can be extracted from E, T_s and nuclear gradients.
- **In plain words**: Density-functional theory is a standard way chemists compute the energies of atoms and molecules, but its approximate versions are imperfect. This paper checks a rule from exact physics, a balance between kinetic energy (motion of electrons) and total energy, and finds that approximate methods still obey it for atoms and stable molecular shapes when the calculation uses a large enough set of mathematical basis functions. That lets one estimate a hard-to-compute piece of the electron motion directly from quantities the calculation already gives.
- **Why it matters**: It matters because it gives a way to obtain the kinetic correlation energy from routine outputs, which could help in building or testing approximate functionals. The text does not show practical impact beyond this, so the broader significance is uncertain.
- **Background needed**: - Density-functional theory (DFT): a method that computes a system's energy from its electron density rather than from full wavefunctions.
- Approximate functional: a practical formula standing in for the exact, unknown energy rule in DFT.
- Kinetic energy split: total kinetic energy is divided into a noninteracting part (T_s) and a correction from electron interactions (T_c, the kinetic correlation energy).
- Virial relation: an exact balance between kinetic and potential energy for a system at equilibrium; here written as T_s + T_c = -E.
- Coordinate scaling: stretching all electron positions uniformly by a factor, used to define T_c and to test how functionals behave.
- Complete-basis-set limit: the idealized result when the mathematical basis used for the calculation is made arbitrarily large.
- Stationary geometry: a molecular shape where the forces on the nuclei vanish; nonstationary shapes need an extra force term. · level: research-level

<details><summary>Original abstract</summary>

We show that the self-consistent total energy $E$ obtained with common density-functional approximations obeys the virial relation $T_{\rm s}+T_{\rm c}=-E$ for atoms and stationary molecular geometries in the complete-basis-set limit, as though the functional were exact. Here, $T_{\rm s}$ is the noninteracting kinetic energy and $T_{\rm c}$ is the kinetic correlation energy defined by the uniform-coordinate-scaling response of the correlation functional. Although approximate correlation functionals are generally nonhomogeneous under this scaling, the coordinate-scaling expression for $T_{\rm c}$ provides precisely the kinetic$\unicode{x2013}$potential weighting required for the virial relation to hold. For nonstationary molecular geometries, the relation includes an additional nuclear-force term. It follows that, with sufficiently flexible basis sets, $T_{\rm c}$ can be evaluated for approximate density functionals directly from $E$, $T_{\rm s}$, and nuclear gradients when necessary.

</details>

## Materials science

### [Guided wave spectral monitoring for defect detection in moving wires](https://arxiv.org/abs/2612.01441)
*Georg Watzl, Wolfgang Haderer, Klarissa Meirer et al.* · `physics.class-ph` · arXiv:2612.01441v1 · relevance 0.14

- **In one sentence**: A laser-ultrasound study showing that the motion of an aluminum wire can act as a natural scan, so that a local 2D Fourier transform of guided-wave data reveals defect-scattering branches whose wavenumber sums or differences depend on defect position.
- **In plain words**: Wires are often pulled through several drawing stages, and hidden flaws inside them can cause breaks and halt production. This paper proposes checking a moving wire with sound waves sent along it: as a flaw drifts past fixed sensors, the echoes change in a recognizable pattern. Tests on aluminum wires with artificial defects showed that analyzing these patterns in a local frequency-style breakdown makes weak defect signals easier to see than the raw recording.
- **Why it matters**: Catching flaws between drawing stages, rather than after a break, could reduce interruptions in wire manufacturing. The text also suggests the signatures might help locate and classify defects, and that the principle is not tied to laser ultrasound, but these points are only proposed and not tested in the text.
- **Background needed**: - Guided waves: ultrasonic waves that travel along a thin structure such as a wire, confined by its boundaries.
- Wavenumber: how many wave cycles fit per unit length; the spatial counterpart of frequency.
- Space-time data: a recording of signal versus both position and time.
- Two-dimensional Fourier transform: a mathematical breakdown of such data into its component wave patterns, here applied to a short window at a time.
- Scattering: the reflection or redirection of a wave when it meets a flaw.
- Laser ultrasound: generating and detecting ultrasonic waves with pulsed lasers, without contacting the wire.
- Defect localization and classification: finding where a flaw is and what type it is. · level: research-level

<details><summary>Original abstract</summary>

Wire manufacturing commonly relies on multi-stage drawing, during which embedded defects may cause wire breakage and production interruptions. This motivates non-destructive inspection methods capable of detecting defects in moving wires between drawing stages. We present an ultrasonic guided-wave monitoring approach that exploits the inherent motion of the wire as a scanning mechanism. As a defect moves relative to fixed excitation and detection positions, the changing propagation paths of incident and scattered waves produce characteristic position-dependent structures in the measured space-time data. A local two-dimensional Fourier transform yields a spatiotemporal spectrum whose scattering-related branches correspond to sums or differences of the incident and scattered modal wavenumbers, depending on the relative defect position. Laser-ultrasonic measurements on aluminum wires containing artificial defects demonstrate the formation and position-dependent evolution of these spectral signatures. The results show that local spectral analysis can improve the visibility of weak defect-scattered signals compared with the original space-time representation. The finite spatial analysis window enables continuously updated spectral evaluation, providing a basis for future in-line monitoring applications. Beyond defect detection, the resulting spectral signatures may also provide information for defect localization and classification. The underlying monitoring principle is not restricted to laser ultrasound.

</details>

### [Influence of the reduction temperature of TiO2rGO nanotubes on the structural defects studied by Raman spectroscopy](https://arxiv.org/abs/2612.01579)
*T. S. Pinheiro, W. Rondan, M. F. Malateaux et al.* · `cond-mat.mes-hall` · arXiv:2612.01579v1 · relevance 0.11

- **In one sentence**: Study of how the heat-treatment temperature (optimum reported at 420 °C) used to reduce graphene oxide on TiO2 nanotubes changes the defects measured by Raman spectroscopy.
- **In plain words**: Titanium dioxide is a material that can help break down pollutants when exposed to ultraviolet light, but it only responds to UV. This paper coats tiny titanium dioxide tubes with graphene oxide, a carbon-based sheet material, and then heats them to different temperatures. The authors report that about 420 °C gave the best balance, with fewer defects in the carbon layer, as judged by a light-scattering measurement called Raman spectroscopy.
- **Why it matters**: Making titanium dioxide work with more of the light spectrum is a long-standing goal in pollution cleanup, and this paper links a specific heating step to material quality. The text itself does not test pollutant degradation or CO2 storage, so the claimed applications remain possibilities rather than demonstrated results.
- **Background needed**: - Photocatalyst: a material that speeds up chemical reactions, such as breaking down pollutants, when light hits it.
- Band gap: the energy a material needs before it absorbs light; titanium dioxide's larger gap (3.2 eV) means it mainly absorbs ultraviolet light.
- Graphene oxide (GO): a carbon sheet carrying oxygen-containing groups; heating can partly remove these groups, producing "reduced" graphene oxide (rGO).
- Dip-coating: dipping a material into a liquid and withdrawing it to leave a thin layer.
- Raman spectroscopy: shining laser light on a sample and reading the scattered light to identify chemical structure and defects. Key readouts here are the D and G bands, their ratio (ID/IG), and the defect spacing (LD).
- Nanotubes: hollow tubes only nanometers across. · level: intermediate

<details><summary>Original abstract</summary>

Titanium oxide (TiO2) is an excellent photocatalyst, under ultraviolet light irradiation, for the degradation of various organic pollutants. However, TiO2 is limited by its high band gap value (3.2 eV). To overcome this limitation, graphene oxide (GO) and its derivatives, with their high specific surface area and excellent light absorption properties, can enhance the efficiency of the photocatalytic properties of TiO2 nanotubes. In this study, a material with potential use in photocatalysis was prepared by thermally incorporating GO into titanium oxide nanotubes (TiO2NTs) using dip-coating deposition. The samples were characterized by Raman spectroscopy, field emission gun scanning electron microscopy (FEG-SEM), Fourier transform infrared spectroscopy (FTIR), Thermogravimetric analysis/differential scanning calorimetry/differential thermogravimetry and UV Vis spectroscopy. These techniques allowed for the observation of the effect of thermal treatment on the nanocomposite. It was determined that the optimum temperature for the thermal treatment of the TiO2NTs/GO nanocomposite is 420 {\deg}C, evidenced by the analyzed Raman parameters (G-band, FWHM, ID/IG, distance between defects - LD and G-band position), which are consistent with a material that has few defects (increased LD). Furthermore, the characterizations demonstrated the satisfactory formation of a reduction of functional groups for the formation of uniform TiO2/rGO nanotubes, decrease in the edge defects of GO, tuning of the diameter TiO2 and confirming the efficiency of the synthesis process of these nanostructures. Finally, the results are promising for potential applications in devices for photocatalysis and CO2 storage.

</details>

## Soft matter and polymers

### [Topological Origins of the Entanglement Length in Linear Polymers](https://arxiv.org/abs/2612.00051)
*Kasturi Barkataki, Yunqi Li, Benjamin Aspinall et al.* · `cond-mat.soft` · arXiv:2612.00051v1 · relevance 0.14

- **In one sentence**: Molecular dynamics simulations of coarse-grained linear polymer melts use knot and linking invariants (Jones polynomial, second Vassiliev measure, Gauss linking integral, Milnor triple linking) to quantify single-chain, pairwise and triple-chain topological entanglement and relate it to the entanglement length.
- **In plain words**: Long plastic-like molecules in a melt get tangled with each other, and this tangling controls how the material flows. The authors used computer simulations of simplified polymer chains and applied mathematical tools from knot theory to measure how tangled the chains are at several levels. They report that a change in topological behaviour appears at a chain length of about 90 units, which they match to the known entanglement length, and that knots in longer chains become tighter.
- **Why it matters**: Entanglement length is a key parameter in polymer rheology, yet its microscopic origin is hard to pin down, so a quantitative topological measure could help connect molecular structure to flow behaviour. The text does not show how far these findings generalise beyond the simulated coarse-grained model, so their wider significance remains to be tested.
- **Background needed**: - Polymers: long chains of repeated units; a "melt" is many such chains packed together without solvent.
- Entanglement: chains cannot pass through one another, so they act like tangled strings that resist flow.
- Entanglement length (N_e): the typical chain length between effective entanglement points; here about 90 units.
- Rheology: the study of how materials flow and deform.
- Knot theory: a branch of topology that classifies tangles; the Jones polynomial is a standard knot invariant, and the trefoil is the simplest nontrivial knot.
- Linking measures (Gauss linking integral, Milnor triple linking): numerical ways to quantify how loops or chain segments wind around each other, pairwise or in threes.
- Molecular dynamics: computer simulation that moves each particle according to physical forces. · level: research-level

<details><summary>Original abstract</summary>

Polymer entanglement plays a central role in determining the dynamics and rheology of materials. Its microscopic origins however remain challenging to understand, partially due to the lack of meaningful quantitative approaches to account for the interplay of local topological constraints and the global polymer chain conformational complexity. Using molecular dynamics simulations of coarse-grained linear polymers in a melt, we develop a quantitative topological framework for measuring the single chain, pairwise and triple-chain entanglement and its relation to the entanglement length, a key parameter in describing polymer rheology. Our method is based on the Jones polynomial, the second Vassiliev measure, the Gauss linking integral, and the Milnor triple-linking measure, all of which are evaluated directly on linear polymers. We show that topological complexity at all levels grows systematically with molecular weight with a distinct hierarchy showcasing single and triple linking as more relevant to polymer entanglement effects. In particular, we find a topological transition at $N_e \approx 90$ (the entanglement length) which signals the appearance of highly complex chain conformations analogous to classical knots and the emergence of a rare special type of triple linking. We find that knotting becomes tighter with molecular weight, with trefoil knots occupying a progressively smaller fraction of the polymer contour while retaining an approximately constant knot length, equal to $N_e$. These results suggest that the emergence of the entangled regime in linear polymers is accompanied by topological organization across multiple levels, extending beyond pairwise interaction (contacts) of chains alone.

</details>

### [Charged Colloidal Crystals as a Third Soft-Matter Brazovskii Platform](https://arxiv.org/abs/2612.00441)
*Hao Wu* · `cond-mat.soft` · arXiv:2612.00441v1 · relevance 0.11

- **In one sentence**: A theoretical derivation of a Gaussian shell-softening kernel for charged colloidal crystals, using the scalar dilation field as order parameter, showing a Brazovskii-type fluctuation-induced first-order transition with a spinodal at ξ_c=(1+√γ)² and a finite-interval numerical exponent of 0.502 for the structure-factor width.
- **In plain words**: The paper asks whether charged particles suspended in liquid, which arrange themselves into crystal-like lattices, can undergo the same kind of sudden structural change that has been seen in liquid crystals and block copolymers. The authors build a mathematical model from electrostatic screening and the elastic stiffness of the lattice, and they work out where the model becomes unstable and what spacing and decay patterns it predicts. The text presents these as derived predictions; it does not report experiments.
- **Why it matters**: If the model holds, it suggests charged colloidal crystals could be a tunable testbed for fluctuation-driven transitions, with peak position, peak width and real-space decay offering measurable links to one underlying description. The text does not include any experimental comparison, so whether these predictions match real suspensions is unknown from this text alone.
- **Background needed**: Brazovskii mechanism: a theory where thermal fluctuations of a soft mode at a finite wavelength, rather than at zero wavelength, turn a smooth change into an abrupt first-order transition. Colloids: micron-sized particles suspended in a liquid. Screened electrostatics: charges in a salty liquid interact over a short distance, the Debye length λ_D. Structure factor: a measure of how strongly a material scatters waves at each spacing, often probed by X-ray or light scattering. Spinodal: the point where a phase loses stability. Fisher–Widom line: a boundary separating regimes of different decay of correlations in fluids. Dilation field: the local fractional stretching or compression of a lattice, here θ = ∇·u. Gaussian approximation: a simplified treatment that keeps only quadratic terms, so fluctuations are treated as independent waves. · level: research-level

<details><summary>Original abstract</summary>

The Brazovskii mechanism describes fluctuation-induced first-order transitions associated with soft modes on a finite-wave-vector shell. Here we derive a Gaussian shell-softening kernel for charged colloidal crystals from screened electrostatic softening and nonlocal elastic rigidity, using the scalar dilation field $\theta=\nabla\cdot\mathbf u$ as the order parameter. A finite-range central-force lattice supplies the positive strain-gradient term, and Gaussian integration of the electrostatic field supplies the screened softening term. The kernel reaches its Gaussian spinodal at $\xi_c=(1+\sqrt{\gamma})^2$ and yields the onset period $L\approx2\pi\sqrt{\ell\lambda_D}$. The structure-factor width scales as $(\xi_c-\xi)^{1/2}$; a full-kernel numerical fit over a finite interval gives exponent $0.502$. The same kernel predicts a Fisher--Widom boundary and explicit oscillation and decay wave vectors. Peak position, peak width, and real-space decay are therefore related experimental probes of one microscopic action. Since particle charge, ionic strength, and lattice interactions provide distinct controls, these results establish charged colloidal crystals as a third soft-matter Brazovskii platform alongside liquid crystals and block copolymers.

</details>

## AI for chemistry and materials

### [Equivariant Neural Network-Augmented Polarizable Force Fields for Solvent Simulations: Water as an Example](https://arxiv.org/abs/2612.00567)
*Anoop Ajaya Kumar Nair, Moritz Sallermann, Magnus Andreas Hilduberg Christiansen et al.* · `physics.chem-ph` · arXiv:2612.00567v1 · relevance 0.31

- **In one sentence**: SCME-MACE couples a physics-based polarizable multipole water model (SCME) with an equivariant graph neural network (MACE), trained by difference learning from the mace-mp-0 foundation model to correct only short-range residuals, and validates it on water clusters, liquid water, ice and IR spectra.
- **In plain words**: Simulating water accurately on a computer requires capturing both long-range electric effects, where each molecule's charge distribution responds to all the others, and short-range quantum effects such as hydrogen bonds. This paper combines a classical physics model that handles the long-range electric part with a machine-learned model that handles the short-range part. The learned component is trained only to fix what the physics model misses, so the two do not count the same electrostatics twice.
- **Why it matters**: Machine-learned potentials are usually limited by a finite interaction cutoff, so they miss effects that reach farther, and this hybrid is reported to recover the long-range decay that standard MACE gets wrong. The approach may be relevant to simulating other solvents or molecular systems where long-range electrostatics matter, but the text does not establish that wider applicability.
- **Background needed**: - Molecular simulation: computing how atoms move and interact, often using an energy model called a potential or force field.
- Polarizable force field: a model where charge distributions respond to their surroundings; SCME describes molecules with multipole moments (charge, dipole, quadrupole, and higher terms) that depend on geometry.
- Machine-learned interatomic potential: a neural network trained on quantum-chemistry reference data to predict energies and forces.
- Equivariance: the network's predictions rotate consistently with the molecule, so physical behavior is respected.
- Cutoff radius: the distance beyond which a model ignores interactions between atoms; finite cutoffs make long-range effects hard to capture.
- Foundation model and difference learning: a large pretrained model (mace-mp-0) is adjusted with a smaller correction term rather than trained from scratch.
- DFT (density functional theory): a standard quantum-chemistry method used here as the reference.
- Hydrogen bonding, dimers/trimers/hexamers: water clusters of two, three, and six molecules used as test systems. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Accurate molecular simulations of water require a faithful description of both the long-range, self-consistent electrostatic polarization response and the short-range quantum-mechanical interactions that govern hydrogen bonding. Physically motivated polarizable force fields capture the former with well-defined, transferable parameters, while machine-learned interatomic potentials excel at the latter but, due to their finite atomic cutoffs, cannot represent long-range and many-body electrostatic effects without additional architecture-specific machinery. Here we present SCME-MACE, a hybrid potential that combines the Single-Center Multipole Expansion (SCME), a polarizable force field built on geometry-dependent multipole moments up to the hexadecapole and self-consistently induced dipole and quadrupole moments, with an equivariant graph neural network based on the Message Passing Atomic Cluster Expansion (MACE) architecture. The neural network component is trained, via a difference-learning approach starting from the mace-mp-0 foundation model, to correct only the residual short-range interactions not captured by SCME, avoiding double counting of long-range electrostatics. We validate SCME-MACE against density-functional-theory reference data for water dimers, trimers, and clusters up to hexamers, as well as for liquid water and ice. The hybrid model reproduces reference interaction energies with sub-meV-per-atom accuracy, correctly recovers the long-range asymptotic decay of the interaction energy beyond the neural network's cutoff radius, where standard MACE fails, captures the induction-driven anisotropy of cluster polarizabilities, and reproduces infrared vibrational spectra, demonstrating a transferable and interpretable route to combining physical and data-driven potentials.

</details>

### [Dual-Loop Active Learning for Low-Data De Novo Molecular Generation under CNS and Docking Constraints](https://arxiv.org/abs/2612.01907)
*Shahzeb Khan, Chiara Pallara, Barbara Monti et al.* · `q-bio.BM` · arXiv:2612.01907v1 · relevance 0.25

- **In one sentence**: A nested active-learning loop adapts a pretrained chemical language model with 138 SIK3-related seed molecules, using drug-likeness/BBB filters in an inner loop and Glide docking in an outer loop to write selected molecules back into training data.
- **In plain words**: The paper looks at how to design new drug-like molecules aimed at the brain when only a small amount of target-specific data exists. The authors start from 138 known molecules related to a kinase target called SIK3, and use a computer model that proposes new molecules. Over six rounds, candidates are screened for drug-likeness, ease of synthesis, novelty and brain-access properties, then the best are docked (a computer simulation of how well they fit the target), and the chosen ones are added back into the training data.
- **Why it matters**: It offers a way to make useful molecule generation work with little data and several competing goals at once, which matters for hard targets such as brain drugs. The results are computational only, and the text says experimental validation is still required, so its practical value is not yet established.
- **Background needed**: - Chemical language model: a neural network trained on molecule text strings (such as SMILES) to generate new molecules.
- Active learning: a loop where the model's outputs are checked and the best ones are fed back as training data to guide later rounds.
- Docking (Glide): a computer estimate of how strongly a molecule binds a protein target; a proxy, not a lab measurement.
- BBB (blood-brain barrier): the barrier that limits which drugs reach the brain; CNS means central nervous system.
- Drug-likeness and synthetic accessibility (SA): rough computed scores for whether a molecule resembles drugs and can plausibly be made.
- Fixed-corpus control: a comparison run where the training data is not updated, to test whether the feedback loop itself matters.
- Beam search and diversity: decoding methods; diversity means the generated molecules are varied rather than near-copies. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

In drug discovery, designing new molecules for CNS targets is challenging when target-specific data is scarce and desirable properties cannot be reduced to a single reward. We study whether a pretrained chemical language model can be adapted under a constrained regime using nested active learning (AL). Starting with $138$ Salt-Inducible Kinase~3 (SIK3) related molecules, the inner loop filters new chemical entities (NCEs) for drug-likeness, synthetic accessibility (SA), novelty, and BBB-relevant descriptors; an outer loop uses Glide Standard Precision docking to select molecules and write them back into the training corpus. Across six iterations, the model repeatedly improves within fixed constraint levels: property-filter pass rates increase from $54.3\%$ to $60.9\%$ and docking-hit rates from $6.4\%$ to $7.4\%$ in the first iteration pair, with analogous recovery under stricter cutoffs. A fixed-corpus control does not show this recovery, supporting a role for iterative training corpus updating in guiding the search toward the desired chemical space. An alternative Chemformer setup with beam search decoding loses diversity under the same schedule. We therefore present AL as a promising low-data strategy for computationally constrained tasks such as CNS molecular design, while emphasising that the reported evidence is computational and requires experimental validation.

</details>

## Biochemistry

### [Uptake and role of asparagine in the energy metabolism of Trypanosoma cruzi](https://www.biorxiv.org/content/10.64898/2026.11.30.770420v1)
*Marchese, L.; Damasceno, F. S.; Souza, R. O. O. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.30.770420 v1 · relevance 0.08

- **In one sentence**: In Trypanosoma cruzi, the parasite behind Chagas disease, asparagine is taken up by an active, proton-gradient-driven, low-specificity transporter and serves as an energy source that can outperform aspartate, with alanine excreted as a catabolic end-product.
- **In plain words**: This study looks at how the parasite that causes Chagas disease feeds itself using a building-block molecule called asparagine. The researchers found that the parasite pulls asparagine into its cells using a transport system that needs a proton gradient, and that it can use asparagine to stay alive during starvation, keep its energy-producing structures working, and produce energy more effectively than a closely related molecule, aspartate.
- **Why it matters**: Chagas disease affects millions of people, and parasite nutrient pathways are one possible area for new drug targets, though the text does not test any drug. The finding that asparagine is broken down partly through a route that bypasses aspartate is a specific metabolic detail that could matter for understanding how the parasite adapts its fuel use.
- **Background needed**: - Trypanosoma cruzi is a single-celled parasite that causes Chagas disease and passes through several life stages in insects and mammals.
- Amino acids are the building blocks of proteins; cells can also burn some of them for energy.
- Asparagine is a amino acid closely related to aspartate (asparagine is the amide form of aspartate).
- A proton (H+) gradient is a difference in acidity across a cell membrane that some transporters use to pull molecules inside.
- Mitochondria are the cell's energy-producing parts; oxygen consumption and membrane potential are common measures of their activity.
- 1H-NMR is a lab method that identifies molecules in a sample by their magnetic signatures, used here to detect excreted alanine.
- Results come from laboratory cultures of the parasite; the text does not describe animal or human studies. · level: research-level

<details><summary>Original abstract</summary>

The protozoan parasite Trypanosoma cruzi, the causative agent of Chagas disease, depends on amino acids for core bioenergetic and developmental functions, including ATP production and host cell invasion. While aspartate's role in energy metabolism and cell differentiation has been reported, the uptake and bioenergetic potential of its amidated form, asparagine, remain unknown. Here, we investigated asparagine uptake and its metabolic role in T. cruzi. Our results show that the uptake of asparagine in T. cruzi epimastigotes is an active process dependent on the plasma membrane H+ gradient, driven by a low-specificity, non-stereoselective system. Additionally, this transport system retains its activity at up to 50{degrees}C and is more active in T. cruzi mammalian developmental stages. Asparagine was able to sustain cell viability during starvation, trigger mitochondrial O2 consumption, and maintain mitochondrial inner membrane potential. Remarkably, asparagine resulted in a more effective energy source than aspartate. 1H-NMR analysis revealed that asparagine catabolism leads to the excretion of alanine, an end-product not observed during aspartate utilization. These findings establish asparagine as a key bioenergetic substrate in T. cruzi and indicate that its superior bioenergetic performance arises from a markedly more efficient uptake and from a catabolism that can proceed both through conversion to aspartate and through an alternative, aspartate-independent route.

</details>

### [Gestational Estrogen Suppression Alters Serine Racemase Expression in the Nonhuman Primate Placenta and Developing Fetal Brain](https://www.biorxiv.org/content/10.64898/2026.11.30.767447v1)
*Khoshravesh, S.; Liu, A.; Aberdeen, G. W. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.30.767447 v1 · relevance 0.07

- **In one sentence**: In pregnant baboons, blocking estrogen synthesis with letrozole raised serine racemase (the enzyme making D-serine) in the placenta and fetal prefrontal cortex, while estradiol replacement partly reversed this in the placenta.
- **In plain words**: Estrogen is a hormone that helps the placenta and a developing baby's brain grow. In this study, researchers gave pregnant baboons a drug (letrozole) that stops the body making estrogen, with or without estrogen added back, and then measured an enzyme that makes D-serine, a signaling molecule used by brain cells. Blocking estrogen was linked to more of this enzyme in both the placenta and the fetal brain.</plain>
<parameter name="why">The work links a pregnancy hormone to a brain-signaling pathway that matters for neural development, but it only shows an association in expression levels. The paper itself says it is not yet known whether these changes alter D-amino acid metabolism or how the fetal brain develops.</why>
<parameter name="background">- Estrogen (here estradiol, E2): a sex hormone that supports placental function and fetal brain development.
- Letrozole: a drug that blocks the body's own estrogen production (an aromatase inhibitor).
- Placenta: the organ linking mother and fetus; CK7-positive trophoblasts are its outer cell layer.
- D-serine: a mirror-image form of the amino acid serine; it helps activate NMDA receptors, which are involved in brain signaling and learning.
- Serine racemase (SR): the enzyme that converts L-serine into D-serine.
- Western blotting measures how much protein is present; immunofluorescence shows where it sits in tissue and how much area it covers.
- Nonhuman primate model: baboons are used because their pregnancies and brains are closer to humans than rodents are.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Gestational estrogen availability contributes to placental function and fetal brain development, yet its association with D-amino acid metabolism remains poorly understood. Serine racemase (SR) produces D-serine, an endogenous N-methyl-D-aspartate receptor co-agonist involved in neuronal signaling and neurodevelopment. Using a nonhuman primate model, we investigated whether suppression of endogenous estrogen synthesis alters SR expression in the placenta and developing fetal brain. Pregnant baboons received letrozole, letrozole with estradiol (E2) replacement, or no treatment during the second half of gestation. SR expression and localization were assessed in placenta and fetal prefrontal cortex by Western blotting and immunofluorescence. Letrozole increased SR protein abundance in the placenta (3.1-fold) and fetal prefrontal cortex (3.5-fold). E2 replacement attenuated placental SR expression by both methods. In the fetal brain, E2 replacement reduced SR-positive area by immunofluorescence, whereas SR protein abundance did not differ significantly between the letrozole and letrozole + E2 groups by Western blotting. SR was detected in CK7-positive trophoblasts and in neuronal, astrocytic, and vascular compartments of the fetal cortex. These findings show that gestational estrogen suppression is associated with increased SR expression in the primate placenta and developing fetal brain. Whether these changes alter D-amino acid metabolism or fetal neurodevelopment remains to be determined.

</details>

## Pharmacology and drug discovery

### [Development, Physicochemical Characterization of Ocimum tenuiflorum Leaves Extract-Alginate-Gelatin hydrogels and its antimicrobial activity](https://www.biorxiv.org/content/10.64898/2026.12.01.770443v1)
*Barik, S. K.; Ghume, P.; Apsingekar, D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.01.770443 v1 · relevance 0.05

- **In one sentence**: A proposed alginate-gelatin hydrogel loaded with Ocimum tenuiflorum (holy basil) leaf extract, ionically crosslinked with calcium chloride, is characterized for swelling, gel fraction, moisture, biodegradation and FTIR structure, and screened against Staphylococcus aureus by agar well diffusion.
- **In plain words**: This paper describes a gel-like wound dressing made from seaweed-derived alginate and gelatin, with an extract from the holy basil (tulsi) plant added to fight bacteria. The authors set out to test how the gel behaves physically, such as how much water it soaks up and how quickly it breaks down, and whether it kills Staphylococcus aureus, a common skin infection bug. The text describes the planned tests but does not report the measured results, so it is not yet clear how well the gel works.
- **Why it matters**: Plant-based, biodegradable dressings for skin and soft tissue infections are an active area of interest, so the approach is worth noting. However, the text reads as a study plan or abstract without reported findings, so its practical value cannot yet be judged.
- **Background needed**: - Hydrogel: a water-swollen, soft network of polymers, used in wound dressings because it keeps wounds moist.
- Alginate: a polysaccharide from brown seaweed; calcium chloride links its chains into a gel (ionic crosslinking).
- Gelatin: a protein from collagen that makes the gel more biocompatible (safe with body tissue).
- Holy basil (Ocimum tenuiflorum): a medicinal plant whose compounds such as eugenol and rosmarinic acid are linked to antimicrobial effects.
- Swelling, gel fraction, and moisture content: measures of how much water the gel absorbs and how much of it forms a stable network.
- FTIR: infrared spectroscopy that identifies chemical groups in a material.
- Agar well diffusion: a lab test where a substance is placed in a hole in agar with bacteria; a clear zone around it indicates antibacterial activity. · level: introductory

<details><summary>Original abstract</summary>

Ocimum Tenuiflorum commonly known as holy basil is a medicinal plant long valued for its therapeutic properties. It contains bioactive compounds like eugenol, rosmarinic acid, flavonoids, and various phenolic compounds, which together give it well documented antimicrobial, antioxidant, and anti-inflammatory effects. This study sets out to develop and characterize an alginate gelatin hydrogel loaded with Ocimum tenuiflorum leaves extract, aimed at treating skin and soft tissue infections. The hydrogel was prepared by ionic crosslinking using calcium chloride. Once developed, its physicochemical properties will be evaluated, including swelling behavior, surface pH, gel fraction, moisture content, biodegradation, and water uptake capacity. Structural characterization was performed using FTIR spectroscopy. To assess how well the hydrogel performs against infection causing organisms, its antimicrobial activity was tested against Staphylococcus aureus using the agar well diffusion method. Overall, this study hopes to shed light on how Ocimum tenuiflorum-loaded natural hydrogels could serve as a biocompatible, antimicrobial option for wound dressings in managing skin and soft tissue infections. This study investigated the feasibility of using Tulsi leaf extract as a plant-derived antimicrobial agent in an alginate gelatin hydrogel. The findings from the evaluation may contribute to further research on natural polymer based hydrogels and their potential pharmaceutical and biomedical applications

</details>

### [Inverse Design of Multi-Material Nanocarrier Architectures: A Multi-Criteria Distance-Based Framework](https://www.biorxiv.org/content/10.64898/2026.11.30.770202v1)
*Rahdar, A.; Fathi-karkan, S.; Amorim de Alencar, S.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.11.30.770202 v1 · relevance 0.04

- **In one sentence**: A data-driven "inverse design" method ranks 116 literature-derived paclitaxel nanocarrier formulations by normalized distance to a target performance vector, picking the closest multi-material architecture and checking it against 11 unseen formulations.
- **In plain words**: Drug carriers are tiny particles that deliver cancer drugs such as paclitaxel to tumors, and choosing their materials usually means testing many combinations by trial and error. This paper flips that approach: it starts from a desired performance profile and searches a small, curated set of published carrier designs for the one closest to it. The authors report that the closest match was a human serum albumin core with a hyaluronic acid shell, plus a tumor-targeting and pH-triggered release design.
- **Why it matters**: It offers a transparent, reproducible way to narrow down design choices before lab work, which could save time and resources if it holds up. However, the method is only as good as its small literature dataset, and the reported gains come from a surrogate selectivity index and 11 validation cases, so its practical value remains to be shown experimentally.
- **Background needed**: - Nanocarrier: a particle, often tens to hundreds of nanometers wide, that carries a drug to its target.
- Paclitaxel (PTX): a widely used chemotherapy drug.
- Encapsulation efficiency (EE): the share of drug successfully loaded into the carrier.
- Zeta potential: a measure of surface electric charge that affects particle stability.
- Cell viability and IC50: how many healthy or cancer cells survive, and the drug concentration that kills half of them; the selectivity index compares these to judge whether a drug harms cancer cells more than normal ones.
- Active targeting: attaching molecules (here CD44 binding via hyaluronic acid) that help particles find cancer cells.
- Distance-based ranking (TOPSIS-like): scoring options by how close they are to an ideal set of values after scaling.
- The selectivity index here is a surrogate, derived from reported data rather than measured directly in this study. · level: intermediate

<details><summary>Original abstract</summary>

Conventional design of paclitaxel (PTX) nanocarriers relies on iterative empirical screening of an expansive combinatorial space encompassing carrier materials, surface coatings, targeting ligands, and stimuli-responsive mechanisms. This trial-and-error paradigm is resource-intensive and rarely converges on globally optimal multi-material configurations. Here, a data-driven inverse design framework is introduced that reverses the conventional design logic: rather than iteratively testing candidate formulations, the method begins with a desired performance vector and identifies, within a curated dataset, the multi-material architecture closest to it. The formulation is posed as a multi-criteria decision problem and solved by a normalized distance criterion, in the same family as distance-to-ideal-point methods such as TOPSIS, applied here to a discrete, categorically encoded design space. A dataset of 116 unique PTX-loaded nanocarrier formulations, extracted from peer-reviewed literature (2021-2025), was compiled and encoded using a five-phase topology scheme T = (Core, Shell, Targeting, Stimulus, Payload). Each formulation was described by a performance vector P comprising encapsulation efficiency (EE), normal cell viability (NCV), zeta potential, pH-triggered release ratio, and active targeting status. A normalized Euclidean distance between the performance vector of each formulation and a target vector P* was computed, and the architecture minimizing this distance was taken as the inverse solution. A sensitivity analysis quantified how the selected architecture responds to changes in the target vector and in criterion weights. The optimal topology identified was: HSA core, hyaluronic acid (HA) shell, CD44-mediated active targeting, pH-sensitive release, and free PTX payload (HSA-ICG-PTX@HA), achieving EE of 98%, NCV greater than 93%, and zeta potential of -10.3 mV. Validation on 11 unseen formulations demonstrated a surrogate selectivity index (SI = IC50_normal / IC50_cancer) of 11.8, representing a 3.8-fold improvement over the median validation SI of 3.1. The framework reformulates nanocarrier selection as a transparent, reproducible multi-criteria decision problem over a discrete architectural space, and is applicable to any design domain in which candidate configurations are categorically encoded and characterized by a common set of performance criteria.

</details>

## Computational and systems biology

### [SCapyNetworks: a web server for single-cell transcriptomics data analysis pipeline for inferring gene regulatory networks](https://www.biorxiv.org/content/10.64898/2026.11.30.768344v1)
*Basu, S.; Das, T.; Tiwari, S. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.30.768344 v1 · relevance 0.27

- **In one sentence**: SCapyNetworks is a web-based and standalone pipeline that chains single-cell RNA-seq preprocessing, differential gene expression analysis, and gene regulatory network inference into one accessible tool.
- **In plain words**: Single-cell experiments measure which genes are active in thousands of individual cells, but turning that raw data into a map of how genes control one another usually requires strong programming skills and several separate tools. This paper describes SCapyNetworks, a web platform and downloadable program meant to handle the whole sequence of steps in one place, from cleaning the data to estimating the gene regulatory network. The text presents the tool's features, how it is built, and one representative example of its use.
- **Why it matters**: Making network inference from single-cell data accessible to researchers without deep computing expertise could widen who can run these analyses. The text does not report benchmark comparisons with existing tools, so its accuracy and advantages over alternatives cannot be judged from this description alone.
- **Background needed**: - Single-cell RNA-seq (scRNA-seq): a method that measures gene activity (expression) separately in each cell, revealing differences between cell types.
- Gene expression: how strongly a gene is switched on, often read as a level of its messenger RNA.
- Differential gene expression analysis: finding genes whose activity differs between groups of cells, such as healthy versus diseased or one cell type versus another.
- Gene regulatory network (GRN): a map of which genes influence the activity of other genes, typically drawn as nodes and arrows.
- Network inference: estimating such a map statistically from expression data, not directly observing it.
- Preprocessing: cleaning and normalizing raw measurements before analysis, to remove noise and technical artifacts.
- Web server: a tool run through a browser, so users need not install or code software. · level: intermediate

<details><summary>Original abstract</summary>

Analysis of single-cell transcriptomics data (scRNA-seq) provides insight into cellular het-erogeneity and cell type-specific variation in gene expression patterns. However, inference of the un-derlying gene regulatory network is often less investigated. Also, existing tools for single-cell data analysis often require significant computational expertise and cover only limited parts of the analytical pipeline. Here we present SCapyNetworks, a web-based platform and standalone tool that integrates single-cell RNA-seq (scRNA-seq) data analysis steps, from preprocessing and differential gene ex-pression analysis to gene regulatory network (GRN) inference. Designed to be intuitive and easily accessible, our tool simplifies the analysis of diverse single-cell datasets. The key features of our tool, its implementation, and a demonstration of its utility through a representative use case are presented here.

</details>

### [RNA profile selection and reuse in pseudo-multiome construction influence downstream gene regulatory network inference](https://www.biorxiv.org/content/10.64898/2026.11.24.768982v1)
*Zheng, C.; Zhai, T.; Wang, Z. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.24.768982 v1 · relevance 0.15

- **In one sentence**: This paper examines how the choice of which RNA profile is paired with which chromatin accessibility profile, and how often RNA profiles are reused, changes gene regulatory networks inferred by SCENIC+ from pediatric AML single-cell data.
- **In plain words**: Researchers often measure gene activity (RNA) and chromatin openness (ATAC) in different cells and then computationally stitch them together to guess which genes are controlled by which switches. This paper shows that the way the stitching is done, including reusing the same RNA profile for several cells, can change the resulting networks substantially. It also reports that a pairing method that matches cells more accurately did not produce networks that agreed better with the reference.
- **Why it matters**: The work points to a practical risk: a method that looks good on a simple accuracy check may still yield different biological conclusions. The authors apply their pipeline to a longitudinal leukemia cohort and report 55 candidate relapse-associated regulons, though these are computational candidates and the text does not show them have been validated experimentally.
- **Background needed**: - Single-cell RNA sequencing (scRNA-seq) measures which genes are active in each cell.
- scATAC-seq measures which DNA regions are open, a proxy for regulatory switches such as enhancers.
- Because the two are often measured in different cells, computational "pseudo-multiome" pairing assigns RNA profiles to ATAC cells.
- A gene regulatory network (GRN) is a map of which regulators influence which target genes; SCENIC+ is a tool that infers such maps.
- An eRegulon is a regulator plus its linked enhancers and target genes in SCENIC+.
- Reuse means the same RNA profile is assigned to multiple ATAC cells, which can distort results.
- Acute myeloid leukemia (AML) is a blood cancer; relapse means it returns after treatment. · level: research-level

<details><summary>Original abstract</summary>

Computational integration of separately measured single-cell RNA sequencing (scRNA-seq) and chromatin accessibility (scATAC-seq) enables enhancer-linked gene regulatory network (GRN) inference, but the effects of RNA-ATAC partner selection and repeated RNA profile assignments on downstream networks remain incompletely characterized. In this study, we applied two previously published pairing constructions to a longitudinal pediatric acute myeloid leukemia cohort as inputs to SCENIC+ and found that they produced substantially divergent inferred networks: shared eRegulons exhibited median cell-type activity correlations of 0.72 to 0.81, whereas median target-gene Jaccard indices ranged from 0.07 to 0.10 across diagnosis and relapse samples. To separately quantify the effects of RNA partner selection and RNA reuse on the downstream network, we benchmarked pairing constructions against native-pairing SCENIC+ networks in peripheral blood and bone marrow datasets, with reuse multiplicities matched in the bone marrow comparison. In the bone marrow benchmark, inference-based pairing recovered more native RNA-ATAC partners than random pairing (982 versus 209 of 69,249 cells at reuse 2.008) but showed lower agreement across all seven network metrics. Across increasing reuse levels, the relative advantage of inference-based pairing reversed, accompanied by lower retention of within-cell-type AUCell variance than reuse-matched random pairing (94.9% versus 99.9% at reuse 2.008). A low-reuse random pairing approach was subsequently applied to the longitudinal leukemia cohort, substantially altering the inferred networks and yielding 55 candidate relapse-associated eRegulons, whose expression-score changes showed directional agreement in 59 paired adult AML patients. Our study demonstrates that cell-matching accuracy and cell-type activity correlation do not necessarily predict downstream GRN agreement, highlighting the importance of evaluating RNA reuse and input-construction sensitivity in multimodal regulatory inference.

</details>

## Neuroscience

### [Engram neurons retain a causal role in memory retrieval for up to one year](https://www.biorxiv.org/content/10.64898/2026.11.27.769755v1)
*Rashid, A. J.; Golbabaei, A.; Josselyn, S. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.27.769755 v1 · relevance 0.09

- **In one sentence**: Activity-tagged fear-learning neurons (engram cells) in the amygdala and hippocampus are shown, using optogenetic inhibition and activation, to remain causally involved in fear memory expression for up to one year after learning, even as the supporting circuits change.
- **In plain words**: Scientists want to know how a memory stays stored in the brain for a long time when the brain's activity pattern keeps shifting. In this study, mice learned a fear association, the cells active during that learning were tagged so they could be found again, and then those cells were switched off or on with light at different delays. The authors report that these tagged cells still mattered for recalling the fear memory up to a year later.</plain>
<parameter name="why">It bears on a long-standing question of whether a memory depends on the same cells over time or moves elsewhere. The text does not show how broadly the finding applies beyond this fear paradigm, so its wider significance is uncertain.</plain>
<parameter name="background">- Engram: the group of neurons whose activity is thought to encode a specific memory.
- Activity-dependent tagging: a genetic method that marks neurons that were active during a particular experience.
- Optogenetics: using light to switch specific neurons on or off in living animals.
- Amygdala and hippocampus: brain regions involved in emotional memory and in forming and recalling memories of events and places.
- Fear conditioning: a standard lab task where an animal learns to associate a neutral cue with an unpleasant stimulus.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Neural representations change over time, raising questions about how memories persist. Using activity-dependent tagging, we labeled neurons recruited during fear learning and examined their contribution to memory across extended retention intervals. Optogenetic inhibition and activation revealed that amygdala and hippocampal engram neurons retain a causal role in memory expression for up to one year, even as the neural circuits supporting memory evolve over time.

</details>

### [Directional motor encoding captured in human micro-ECoG enables brain-computer interface cursor control](https://www.biorxiv.org/content/10.64898/2026.11.13.766241v1)
*Lehner, K. R.; Greene, R. J.; Luo, S. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.13.766241 v1 · relevance 0.09

- **In one sentence**: A high-density thin-film micro-electrocorticography (micro-ECoG) array on human hand motor cortex captured direction-specific population activity that supported real-time two-dimensional cursor control, and dimensionality-reduction and permutation analyses tie directional encoding to both the timing and spatial coordination of that activity.
- **In plain words**: Brain-computer interfaces read brain signals to let people control things like a cursor, which can help people with paralysis. This paper reports that a very dense, thin electrode sheet resting on the surface of the brain, without going into it, carried information about which direction a person intended to move, not just how fast. Participants were able to steer a cursor in two dimensions in real time after a few minutes of training.
- **Why it matters**: Surface recordings were long thought to carry only movement speed, so showing directional content matters for whether less invasive, longer-lasting brain interfaces can offer intuitive control. The link to dynamical-systems models of motor control is a plausible research direction, but the text alone does not show how far these results generalise beyond the reported participants and task.
- **Background needed**: - Brain-computer interface (BCI): a system that decodes brain signals into commands, such as moving a cursor.
- Electrocorticography (ECoG): electrodes placed on the brain's outer surface, under the skull, without penetrating brain tissue. Less invasive than implanted electrodes that enter the brain.
- Micro-ECoG: a much denser version with tiny electrodes spaced closely together, here on a thin film.
- Motor cortex: the brain region that plans and drives movement.
- Population dynamics: the coordinated activity of many neurons or electrodes over time, analysed as a whole rather than one at a time.
- Dimensionality reduction and permutation analyses: statistical tools that simplify many signals into main patterns and test whether observed patterns exceed chance.
- Closed-loop control: the user sees the result of their brain signals in real time and adjusts accordingly. · level: research-level

<details><summary>Original abstract</summary>

Brain-computer interfaces translate neural activity into control signals, restoring autonomy for people with paralysis. Electrocorticography, in which thin electrodes rest on the cortical surface without penetrating the brain, offers a promising path to long-term neural interfaces, yet prior surface recordings have not achieved continuous, intuitive directional cursor control. Prior approaches required indirect decoding strategies and achieved only modest performance, leading to a prevailing view that surface field potentials encode only movement speed, but not direction. Here we show that a high-density thin-film micro-electrocorticography array captures direction-specific population dynamics in human hand motor cortex that support real-time closed-loop two-dimensional cursor control after minutes of training. Moreover, dimensionality reduction and permutation analyses show that directional encoding depends jointly on the temporal evolution and spatial coordination of distributed population activity. These findings overturn the view that surface recordings lack directional content and extend dynamical-systems models of motor control, previously restricted to intracortical recordings, to mesoscopic population responses at the cortical surface, establishing a platform for the study of human motor computation and the development of clinical neural interfaces.

</details>

## Genetics and genomics

### [exploreSE: interactive exploration of RNA-Seq data in the context of human genetic evidence](https://www.biorxiv.org/content/10.64898/2026.11.25.769159v1)
*Spitzer, J.; Krause, C.; Maniezki, L. M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.11.25.769159 v1 · relevance 0.11

- **In one sentence**: exploreSE is an R package and Shiny app that lets wet-lab and clinical scientists interactively explore processed RNA-seq differential expression results, dimensionality-reduction plots, and their links to human genetic evidence (GWAS, rare-variant burden, and monogenic disease genes).
- **In plain words**: RNA-seq is a method that measures how active each gene is in a sample. Analysts usually do the statistical processing, but the biologists and clinicians who must interpret the results often lack the coding skills to dig into them. This paper presents exploreSE, a software tool with a point-and-click web interface that lets such researchers look at their data, compare results, and check whether their genes of interest also appear in human genetic disease studies.
- **Why it matters**: It targets a practical gap: turning finished gene-activity analyses into interpretable findings and follow-up experiments without needing a bioinformatician. Its value depends on how well it works in real projects, which the text alone does not show.
- **Background needed**: - RNA-seq: a sequencing method that counts how much messenger RNA each gene produces, as a proxy for gene activity.
- Differential expression: statistical comparison of gene activity between conditions (e.g., disease vs. healthy).
- Dimensionality reduction: methods (such as PCA) that compress many measurements into a few plottable axes to show sample similarity.
- R / Shiny: R is a statistical programming language; Shiny turns R code into an interactive web app.
- GWAS: genome-wide association studies linking genetic variants to traits or diseases.
- Rare-variant burden analysis: testing whether rare genetic variants cluster in a gene among people with a disease.
- Monogenic disease: diseases caused by a variant in a single gene. · level: intermediate

<details><summary>Original abstract</summary>

RNA-seq is a central technique for basic and translational biomedical research. While processing and initial analysis are often performed by technology platforms or more specialised analysts, the interpretation and downstream tasks require wet-lab or clinician scientists. We present exploreSE, an R package and Shiny app that helps these scientists make choices about central research questions, results interpretation and follow-up experiments, once a data analyst made the prior statistical choices. Scientists with minimal computational training can explore their data's description, both through dimensionality reduction and expression plotting, investigate and interpret differential expression analysis results, compare effects across results, and integrate their findings in the context of human genetic evidence, i.e. genes implicated by genome-wide association studies, rare-variant burden analyses and monogenic forms of disease.

</details>

### [Memory genes respond strongly to genetic perturbations and have CpG-depleted promoters](https://www.biorxiv.org/content/10.64898/2026.11.28.769752v1)
*Buschel, I.; Nahrstedt, V.; Kuznets-Speck, B. et al.* · `genomics` · bioRxiv doi:10.64898/2026.11.28.769752 v1 · relevance 0.11

- **In one sentence**: Four methods for detecting memory genes (genes whose expression levels persist across cell divisions) converge on a shared set, which show slow mRNA turnover and CpG-depleted promoters and respond more strongly to CRISPR perturbations than matched controls.
- **In plain words**: Cells that are genetically identical can still differ in how active their genes are, and for some genes these differences are passed on when the cell divides. This paper compares several computational methods for finding such "memory" genes on the same cells and finds they agree on a common set. Across many large gene-knockout experiments, these genes tended to react more strongly when disturbed, which the authors link to how slowly their messenger RNA is cleared out of the cell.
- **Why it matters**: It suggests that a gene's tendency to keep its activity state across generations may help predict how strongly it responds to genetic disruption, a potentially useful guide for interpreting perturbation screens. The text does not show how far this generalises beyond the datasets studied, so its wider significance remains to be tested.
- **Background needed**: - Gene expression: how much a gene is turned into RNA and protein in a cell.
- Memory genes: genes whose activity level stays similar in a cell and its daughter cells, rather than resetting.
- mRNA half-life: how long a messenger RNA molecule lasts before being broken down; longer means slower turnover.
- Promoter and CpG: the DNA region that switches a gene on; CpG (a C next to a G in DNA) is a chemical marker, and CpG-depleted promoters have fewer of these.
- Transcriptional bursting: genes switch on and off in short bursts; burst frequency and size are things the paper tested but found not to explain memory.
- CRISPR screen: a method that knocks out or silences many genes in cells and measures the effect on the rest of the cell's gene activity.
- Theoretical model: a mathematical description; here a single "relaxation rate" governs both stability and responsiveness. · level: research-level

<details><summary>Original abstract</summary>

Genetically identical cells in the same environment differ in gene expression. For some genes, differences persist across cell divisions. Available methods identify such memory genes using different statistics and have never been compared on the same cells. What distinguishes memory genes, and how they act within a regulatory network, is unknown. Here we show that four methods converge on a common set of memory genes, which are characterized by slow turnover, with longer mRNA half-lives and CpG-depleted promoters, but not by more frequent or longer bursts. Across 21 CRISPR screens covering 78,210 perturbations and 22 million cells, these genes responded more strongly to perturbation than expression-matched controls, while perturbing them produced no larger response than perturbing any other gene. A theoretical model, validated empirically across datasets, traces their stability and responsiveness to a single relaxation rate. Expression memory therefore has a hitherto unappreciated function: predicting how strongly a gene responds to perturbation.

</details>

## Cell and molecular biology

### [CUSSCO: A clearing method optimised for large and complex organoids](https://www.biorxiv.org/content/10.64898/2026.11.30.770157v1)
*Verger, L.; Gauthier, V.; Moran, D. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.30.770157 v1 · relevance 0.16

- **In one sentence**: CUSSCO is a staining and optical clearing workflow using a new refractive-index matching reagent (OrganoRIM) that makes organoids up to about 3 mm across transparent enough for deep, high-resolution whole-mount imaging, with an extension (E-CUSSCO) to mouse organs and human biopsies.
- **In plain words**: Organoids are lab-grown miniature tissues, and the larger ones are opaque, so light cannot pass through them to show their inner structure. This paper describes a method that treats these samples with a special reagent so they become see-through, and then stains them so their cells can be imaged in three dimensions. The authors report that it works on organoids up to about 3 mm wide, and they also adapt it for whole mouse organs and human tissue samples.
- **Why it matters**: Existing clearing methods were mainly built for samples under about 300 micrometres, so larger organoids were hard to image throughout their volume. A protocol that works on millimetre-scale samples in about four days could help researchers study how cells interact and respond to exposures inside bigger models. The text describes these goals but does not show results beyond the stated size range, so the practical impact is best judged from the full paper.
- **Background needed**: - Organoids: small 3D tissue models grown from stem cells in a dish.
- Optical clearing: chemically treating tissue so it becomes transparent, letting light and microscopes see deep inside.
- Refractive index: how strongly a material bends light; matching it across a sample reduces scattering that makes tissue look cloudy.
- Whole-mount imaging: imaging an entire intact sample rather than thin slices.
- Immuno-labelling: tagging specific proteins with antibodies that glow under a microscope.
- Endogenous reporter fluorescence: natural glowing markers built into cells, which the method reportedly preserves. · level: intermediate

<details><summary>Original abstract</summary>

Organoids are powerful three-dimensional (3D) models of human tissue development, homeostasis, and disease. Advances in organoid engineering, including increased cellular diversity, spatial organisation, and long-term maturation, have yielded larger, more complex structures, routinely reaching several hundred micrometres to multiple millimetres in diameter. While such organoids enable the study of intricate cell-cell interactions and responses to environmental exposures, existing optical clearing techniques are largely optimised for samples under ~300 um, and dedicated protocols allowing deep, high-resolution whole-mount imaging in these larger models remain lacking. Here, we describe a Combined User-Friendly Strategy for the Staining and Clearing of large Organoids (CUSSCO). This clearing protocol leverages a novel refractive-index matching reagent, OrganoRIM, to enable efficient optical clearing of organoids up to ~3 mm in diameter. This low-toxicity approach is compatible with diverse organoid types, preserves endogenous reporter fluorescence, supports immuno-labelling and requires only 4 days from sample fixation to imaging. We further extend the workflow to whole murine organs and human biopsies through E-CUSSCO. Together, CUSSCO and E-CUSSCO provide flexible and scalable optical clearing workflows for large organoids, murine and human tissues, enabling high-resolution 3D imaging across increasingly complex biological systems, supporting investigations of tissue organisation, cellular interactions and responses to environmental perturbations.

</details>

### [Ubiquitination of non-muscle myosins restricts pre-ciliary vesicle transport to determine cilium size](https://www.biorxiv.org/content/10.64898/2026.11.30.770122v1)
*Mukhopadhyay, U.; Ebnicher, G.; Aufdermauer, J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.30.770122 v1 · relevance 0.11

- **In one sentence**: UBE4B-mediated ubiquitination and turnover of non-muscle myosins MYH9/10 limits delivery of pre-ciliary vesicles to the ciliary base, thereby setting primary cilium length in cells and zebrafish.
- **In plain words**: Cells build small hair-like antennae called cilia, and the paper asks how a cell keeps these from growing too long. The authors found that an enzyme, UBE4B, tags a motor protein (MYH9/10, a non-muscle myosin) tagging it for breakdown, which limits how many membrane bubbles reach the base of the cilium. When UBE4B was lost, cilia grew two to three times longer than normal, and removing the myosin reversed this; in zebrafish, losing ube4b produced longer cilia and left-right patterning defects.
- **Why it matters**: It suggests a specific molecular brake on how much material an organelle receives, which may matter for understanding ciliopathies, human developmental disorders linked to cilia. The text does not show how directly these findings apply to human disease, so that connection remains a hypothesis.
- **Background needed**: - Primary cilia: single, immobile hair-like projections on most cells that act as signaling hubs; their length matters.
- Pre-ciliary vesicles: small membrane bubbles carried to the base of the cilium, where they assemble into the cilium.
- Myosins: motor proteins that move cargo along cell tracks; MYH9/10 are non-muscle forms.
- Ubiquitination: attaching a small protein tag (ubiquitin) to a protein, often marking it for degradation; UBE4B is an enzyme that does this.
- Degron: a tag that allows rapid, controlled depletion of a protein, used here to remove UBE4B acutely.
- Ciliopathies: human disorders caused by defective cilia; zebrafish are used as a whole-animal model. · level: research-level

<details><summary>Original abstract</summary>

Organelle growth and size are precisely controlled by coordinated delivery and assembly of cellular cargo, yet how cells restrict cargo supply to prevent excessive organelle growth remains poorly understood. Here, we use primary cilia, dynamic signaling organelles, whose assembly and growth depend on the delivery of pre-ciliary vesicles, as a model for addressing this question. We identify ubiquitin-dependent regulation of non-muscle myosins, MYH9/10, as a conserved mechanism that actively controls pre-ciliary vesicle delivery to determine cilium size. UBE4B mediated ubiquitination and turnover of MYH9/10 limits pre-ciliary vesicle transport to the ciliary base, thereby preventing excessive ciliary growth. Loss or acute degron mediated depletion of UBE4B nearly doubles the pre-ciliary vesicle accumulation at the ciliary base and produces cilia that are two- to threefold longer than normal. Depletion of MYH9/10 rescues the excessive ciliary growth caused by UBE4B loss, establishing UBE4B-MYH9/10 pathway as a critical regulator of cilium size. Overexpression of wild type, but not catalytically-inactive, UBE4B abolishes ciliogenesis. In zebrafish, ube4b-deficiency causes elongation of primary and motile cilia across multiple tissues, including nodal cilia, accompanied by ciliopathy-associated developmental abnormalities such as left-right patterning defects. Together, our findings identify ubiquitin dependent regulation of trafficking motors as a conserved mechanism to actively regulate organelle size and development.

</details>

## Immunology and microbiology

### [An engineered IgG Fc-bearing protein activator of myeloid cells is a potent nucleic acid vaccine adjuvant](https://www.biorxiv.org/content/10.64898/2026.12.01.770205v1)
*Salvador-Mira, M.; Jimenez-Garcia, E.; Rubio-Camacho, M. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.01.770205 v1 · relevance 0.13

- **In one sentence**: The authors build a membrane-anchored IgG Fc adjuvant (NAVA), delivered as DNA, that engages myeloid cells to boost DNA vaccine responses against viral membrane antigens, with human-Fc and mouse-Fc versions behaving differently.
- **In plain words**: Vaccines often need an add-on, called an adjuvant, to wake up the immune system. This paper tests a new kind of add-on: a protein built to sit on the surface of cells and grab onto immune cells that eat invaders and show them to other immune cells. The authors encoded it in DNA and tested it alongside DNA vaccines, finding a boost in one version (human-based) but not in the mouse version.
- **Why it matters**: It explores a less-studied idea, adjuvants that work at the cell membrane rather than as dissolved molecules, which may matter for vaccines against membrane-bound viral proteins. The text is a proof-of-concept in cells and animals, so its practical value for vaccines is not yet established.
- **Background needed**: - Vaccine adjuvant: a substance added to a vaccine to strengthen the immune response.
- DNA vaccine: genetic material that cells take up and use to make an antigen, which triggers immunity.
- Antigen: a molecule the immune system recognises as foreign.
- Myeloid cells: a family of immune cells, including macrophages and dendritic cells, that engulf material and present antigens.
- Phagocytosis: cells engulfing particles or debris.
- Fc region of IgG: the tail portion of an antibody that binds immune cell receptors.
- MHC-II: molecules that display antigen fragments to helper T cells.
- Transmembrane domain: the part of a protein that anchors it in a cell membrane. · level: research-level

<details><summary>Original abstract</summary>

Adjuvants are key components of vaccines that trigger innate immune mechanisms to boost subsequent antigen-specific responses. Yet, the potential of membrane adjuvants or adjuvants specifically designed to boost the immune response to membrane antigens remains largely unexplored. Here, we created nucleic acid vaccine adjuvants (NAVA) to interact with and modulate myeloid cells with the aim of increasing phagocytosis and antigen presentation. To that end, we fused IgG constant heavy chain domains to the transmembrane domain of CD70, resulting in high membrane expression of IgG Fc on transfected cells. In ex vivo cultures of human myeloid cells, an adjuvant bearing the Fc of human IgG1 (hNAVA) significantly increased phagocytosis and CXCL10 and IL-1RA secretion, whereas one bearing mouse Fc IgG2a (mNAVA) partially inhibited phagocytosis in equivalent mouse cells. In combination with DNA vaccines against viral membrane antigens, hNAVA had a boosting effect on antigen-specific humoral and T cell-mediated responses preceded by upregulation of MHC-II expression on skin dendritic cells at the site of injection. In contrast, mNAVA did not improve vaccine responses. Together, our data provide valuable proof-of-concept for the design and use of membrane-anchored adjuvants to interact with and modulate the function of immune cells at the cell-membrane interface.

</details>

### [Multi-Platform Vaccine Comparison Establishes CPS-CRM197 as a Benchmark Protective Antigen for Inhalational Melioidosis](https://www.biorxiv.org/content/10.64898/2026.11.30.770262v1)
*Lasrado, N.; Biryukov, S. S.; Davies, M. L. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.30.770262 v1 · relevance 0.12

- **In one sentence**: In a mouse aerosol challenge model with Burkholderia pseudomallei K96243, a CPS-CRM197 glycoconjugate outperformed Hcp1 across multiple vaccine platforms, and adding Hcp1 did not improve CPS-CRM197-mediated protection.
- **In plain words**: Melioidosis is a serious infection caused by a soil and water bacterium, and no approved vaccine exists yet. This study tested two candidate antigens, a sugar-coat molecule (CPS-CRM197) and a bacterial protein (Hcp1), delivered through several vaccine technologies, then challenged mice with inhaled bacteria. The sugar-based vaccine gave the clearest protection, while Hcp1 alone did not prevent death.
- **Why it matters**: It offers a comparison across many vaccine platforms against one reference antigen, which may help developers choose a baseline for next-generation melioidosis vaccines. The text reports only mouse data, so how well these findings carry over to humans is not established here.
- **Background needed**: - Melioidosis: an infection caused by Burkholderia pseudomallei, often acquired from soil or water, that can be severe, especially when inhaled.
- Biodefense concern: the bacterium is considered a potential bioweapon threat, which drives vaccine research.
- Antigen: a molecule that the immune system learns to recognize; vaccines deliver antigens.
- Capsular polysaccharide (CPS): a sugar coating on the bacterium. CRM197 is a carrier protein attached to it so the immune system responds more strongly.
- Hcp1: a protein the bacterium secretes, studied as a possible protective target.
- Vaccine platforms: different delivery methods, including purified protein, DNA, mRNA, self-amplifying RNA, outer membrane vesicles (tiny bubbles from bacterial membranes), and a viral vector based on rhesus adenovirus.
- Correlate of protection: a measurable immune marker that tracks with survival or lower infection.
- IgG: an antibody type found in blood that binds to targets such as sugars or proteins. · level: research-level

<details><summary>Original abstract</summary>

Burkholderia pseudomallei, a gram-negative bacterium that causes melioidosis, remains a major public health and biodefense concern, and no licensed vaccine is currently available. Previous studies have identified a capsular polysaccharide CPS-CRM197 glycoconjugate and hemolysin co-regulated protein 1 (Hcp1) as among the most advanced protective antigens for melioidosis vaccine development, yet the relative contribution of Hcp1 to protection across vaccine platforms remains incompletely defined. Here, we compared Hcp1 delivered as a recombinant protein, or by DNA, mRNA, self-amplifying RNA (saRNA), as an outer membrane vesicle-associated antigen, or using rhesus adenovirus (RhAd)52 vector, either alone or in combination with CPS-CRM197, in a mouse aerosol challenge model using B. pseudomallei K96243. CPS-CRM197-containing regimens induced robust CPS-specific serum IgG responses and were associated with improved survival and reduced acute bacterial burden compared with Hcp1-only regimens. Hcp1 immunogenicity was platform-dependent, with measurable Hcp1-specific humoral and cellular responses in selected protein-, saRNA-, and RhAd52-based regimens. However, Hcp1-only vaccination did not provide protection against mortality, and addition of Hcp1 did not improve CPS-CRM197-mediated protection in the regimens tested. Correlates of protection analyses showed that CPS-specific IgG consistently correlated with reduced bacterial burden whereas Hcp1-specific IgG or T cell responses did not. These data support CPS-CRM197 as the dominant protective antigen in this platform-comparison study and suggest that next-generation melioidosis vaccines should be benchmarked against CPS-CRM197 alone to identify adjunct antigens and formulations that provide reproducible added protection.

</details>

## Cancer biology

### [Astrocyte-mediated immune shielding protects melanoma brain metastases from microglia/macrophage induced Interferon stress and metabolic collapse](https://www.biorxiv.org/content/10.64898/2026.11.22.767511v1)
*Herrero, A.; Chen, Y.; Soria, F. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.22.767511 v1 · relevance 0.08

- **In one sentence**: In a transgenic mouse model of intracranial melanoma, selective depletion of tumor-reactive proliferating astrocytes (TARA) reduced tumor growth, shifted the brain microenvironment toward inflammatory microglia/macrophages, and induced interferon and p53 stress responses in cancer cells, as reported in a preprint.
- **In plain words**: Melanoma that spreads to the brain grows poorly controlled, and nearby support cells in the brain, called astrocytes, appear to help it grow. This preprint tests what happens when a specific group of dividing, tumor-responsive astrocytes is removed in mice, and reports that tumors then grew much less, with immune cells in the brain becoming more active against the cancer.
- **Why it matters**: The work suggests that the brain's support cells can shield tumors from immune attack, which could point to new ways of treating brain metastases. The text is an abstract only, and the findings come from mice and have not been peer reviewed, so how far they apply to human patients is unknown.
- **Background needed**: - Brain metastasis: cancer that has spread from another site, here melanoma (a skin cancer), into the brain.
- Tumor microenvironment: the surrounding tissue and cells that a tumor interacts with, which can help or hinder it.
- Astrocytes: star-shaped support cells of the brain that normally maintain nerve tissue but can be recruited by tumors.
- Microglia/macrophages: immune cells of the brain and body that can engulf debris and attack threats.
- Interferon response: a set of immune signals that alert cells to viral or other threats and can slow their growth.
- p53 pathway: a cell's built-in stress and damage response that can halt cell division.
- Transgenic mouse model: a mouse engineered to carry a specific genetic change, allowing researchers to target particular cells.
- Spatial transcriptomics: a method that measures which genes are active in each location within a tissue slice. · level: research-level

<details><summary>Original abstract</summary>

Brain metastasis severely limits melanoma prognosis driven by permissive brain tumor microenvironment (TME), wherein astrocytes actively favor progression. Yet the microenvironmental consequences of disrupting tumor-reactive proliferating astrocytes (TARA) remain uncharacterized. Using transgenic mouse model, we selectively eliminated TARA in intracranial melanoma. Immunohistochemistry and spatial transcriptomics uncovered that TARA are essential for early and late tumor growth; notably, TARA depletion reduced 34-fold late melanoma growth. This depletion triggered proinflammatory, antigen presenting microglial/macrophage infiltration leading to melanoma cell tumorostatic reaction. Mechanistically, TARA ablation abrogated melanoma cell cycle machinery, upregulated interferon response and p53 pathways, resulting in stress-mediated, cytostatic and hypertrophic phenotype. Spatial transcriptome identified TARA-melanoma interaction through Lgals1-Itgb1, Vim-Cd44, reduced following TARA depletion. Moreover, increased Mif-Cd74 and Apoe-Scarb1 signaling in surviving cancer cells suggests potential activation feedback loops as a last resort to evade immune clearance. Targeting TARA rewires the metastatic TME, unleashing antitumor immunity to suppress brain metastasis. Graphical abstract O_FIG O_LINKSMALLFIG WIDTH=200 HEIGHT=200 SRC="FIGDIR/small/767511v1_ufig1.gif" ALT="Figure 1"> View larger version (76K): org.highwire.dtl.DTLVardef@1b9a85corg.highwire.dtl.DTLVardef@1dc4464org.highwire.dtl.DTLVardef@e0857org.highwire.dtl.DTLVardef@145c554_HPS_FORMAT_FIGEXP M_FIG C_FIG

</details>

### [Therapy-driven clonal selection links genomic heterogeneity to transcriptional cell-state adaptation in small cell lung cancer.](https://www.biorxiv.org/content/10.64898/2026.11.26.769450v1)
*Kaiser, L. C.; Jaoui, W.; Müller, C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.26.769450 v1 · relevance 0.07

- **In one sentence**: Using 85 patient-derived xenograft (PDX) models of small cell lung cancer (SCLC), with 33 profiled longitudinally by mutation-based phylogenies and single-cell transcriptomics, this study links therapy-driven clonal selection to EMT-associated cell-state adaptation under platinum chemotherapy.
- **In plain words**: Small cell lung cancer often responds to chemotherapy at first and then comes back resistant. This study grew tumors from patients inside mice, sampled them before and after treatment, and tracked how the tumor's genetic lineages and cell behaviors changed. The authors report that resistant subgroups of cells survived and expanded under treatment, and that these survivors shifted toward a more mobile, EMT-like cell state.
- **Why it matters**: Tumor samples from patients are scarce, so an in vivo framework for watching resistance develop over time could be useful for future studies. The reported link between genetic diversity and changes in cell state may help explain why resistance arises, though the text does not show that it leads to new treatments.
- **Background needed**: - Small cell lung cancer (SCLC): an aggressive lung cancer that usually responds first to platinum-based chemotherapy, then often relapses.
- Patient-derived xenograft (PDX): a patient's tumor piece implanted into an immunodeficient mouse so it can be studied and grown.
- Clonal selection and subclones: a tumor is a mix of genetically distinct cell lineages; treatment can kill most and let resistant ones dominate.
- Mutation-based phylogeny: a family-tree reconstruction of cell lineages built from their DNA mutations.
- Single-cell transcriptomics: measuring which genes are active in each individual cell, to classify cell states.
- Epithelial-mesenchymal transition (EMT): a shift in which cells lose firm attachments and become more migratory and drug-tolerant.
- Optimal-transport modeling: a mathematical method for matching how a population of cells changes from one state or time point to another.
- TP73: a gene noted in the text as repeatedly altered under prolonged chemotherapy. · level: research-level

<details><summary>Original abstract</summary>

Platinum-based chemotherapy is the standard first-line treatment for patients with small cell lung cancer (SCLC), yet the scarcity of tumor specimens limits our understanding of how genetic and transcriptional heterogeneity interact to shape therapeutic resistance. To reconstruct tumor evolution in vivo, we leveraged a clinically annotated cohort of 85 SCLC patient-derived xenotransplant (PDX) models, and longitudinally profiled 33 models spanning distinct chemotherapy responses using mutation-based phylogenies and single-cell transcriptomics. Chemotherapy-sensitive tumors underwent extensive genomic evolution following treatment, driven by the selection of pre-existing subclones and the emergence of de novo clones harboring platinum-associated DNA damage. Prolonged chemotherapy exposure repeatedly selected alterations in SCLC-relevant genes, including TP73 implicating these events in therapeutic resistance. Across models, genomic heterogeneity was linked to transcriptional diversification and adaptive changes in tumor cell states. Integrating single-cell analyses of evolutionary dynamics with optimal-transport modeling and experimental interrogation of cell-state dynamics during chemotherapy revealed convergent enrichment of epithelial-mesenchymal transition (EMT)-associated states across distinct models, linking the persistence of resistant clones with transcriptional adaptation. Together, these findings establish an experimental in vivo framework for modelling clinically relevant tumor evolution in SCLC and elucidate how therapy-driven clonal selection links genomic heterogeneity to transcriptional cell-state adaptation to shape SCLC chemotherapy resistance.

</details>

## Ecology and evolution

### [Assessing the effect of biogeography on the evolutionary conservatism of species interactions](https://www.biorxiv.org/content/10.64898/2026.11.30.770173v1)
*Ibos, Y.; Sagnard, A.; Perez-Lamarque, B.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.770173 v1 · relevance 0.20

- **In one sentence**: A permutation framework that shuffles species only within the same biogeographic area tests whether geography alone can produce phylogenetic signal in species interaction networks, illustrated with gut microbiomes and plant-mycorrhizal fungi data and implemented in the R package EVOLI.
- **In plain words**: Species that live close to one another in related groups often interact in similar ways, and this is usually credited to shared traits passed down through evolution. This paper points out that geography can produce the same pattern, because related species tend to share territories and can only interact where they overlap. The authors built a test that reshuffles species only within the same region, so the geographic effect is kept and any remaining pattern can be examined.
- **Why it matters**: Many studies claim that evolved traits shape who interacts with whom, so a way to rule out geography as an explanation matters for interpreting those claims. The text reports that the test separates geographic effects from others in simulations, and that a gut-microbiome pattern survives the correction while a plant-fungus pattern does not; the wider significance beyond these examples is not established in the text.
- **Background needed**: - Phylogenetic signal: the tendency of related species (on an evolutionary family tree) to resemble each other in some trait or behaviour.
- Species interaction network: a map of which species interact (for example, which microbes live in which animal, or which plants partner with which fungi).
- Phylosymbiosis: a pattern where the communities of microbes living in hosts mirror the host species' evolutionary relationships.
- Cophylogenetic signal: a match between the family trees of two groups that interact, such as plants and their fungal partners.
- Biogeography: how species are distributed across geographic areas, which is itself often inherited through evolution.
- Permutation test: a statistical check that compares the observed pattern with many versions created by randomly reshuffling the data under a chosen rule. · level: research-level

<details><summary>Original abstract</summary>

Species interactions between two ecological guilds often exhibit phylogenetic structure, a pattern usually attributed to conserved traits. Yet, because species can only interact if they co-occur, and geographic distributions are themselves phylogenetically conserved, biogeography alone can generate (co)phylogenetic signals in interaction networks. This confounding effect is rarely tested. Here, we develop a permutation-based framework to assess the potential contribution of biogeography to phylogenetic structure in interaction networks, by shuffling species among phylogenetic tips only when they share the same biogeographic area. Simulations show that our framework distinguishes scenarios where biogeography contributes to (co)phylogenetic signal from those where it does not. In vertebrate gut microbiomes, phylosymbiosis persists after accounting for biogeography, whereas the weak cophylogenetic signal between plants and mycorrhizal fungi is no longer significant and could be partly attributed to biogeography. Implemented in the R-package EVOLI, our framework helps separate biogeographic constraints from other processes shaping species interactions.

</details>

### [Founder effects -- the initiation of population dynamics](https://www.biorxiv.org/content/10.64898/2026.11.29.770066v1)
*Scharf, A.; Anderson, A. M.; Kornfeld, W. O. et al.* · `ecology` · bioRxiv doi:10.64898/2026.11.29.770066 v1 · relevance 0.19

- **In one sentence**: Using lab populations of the nematode C. elegans and a matched agent-based simulation, this paper examines how founding population size, food supply, and daf-2 loss-of-function traits (lifespan, dauer formation, egg-laying) shape the early growth of a new population.
- **In plain words**: This paper asks how a small group of animals grows when it first settles into a new place, a situation that matters for reintroducing endangered species. The authors used tiny worms (C. elegans) in lab populations and a computer model that mimics them. They found that the starting number of animals and the amount of food both shape early growth, and that worms with a daf-2 gene mutation took longer to build up their population and peaked lower.
- **Why it matters**: Understanding how a founding population takes off is relevant to reintroduction of species near extinction, though this study uses a single lab organism, so its direct relevance to wild species is not shown here. The combination of lab data with a simulation that reproduces it is a useful way to link individual traits to population-level behavior.
- **Background needed**: - Population dynamics: how the number and age mix of a population change over time through births and deaths.
- Founder effect: the patterns that arise when a population starts from a small number of individuals.
- C. elegans: a small soil roundworm widely used as a lab model organism.
- daf-2 mutation: a change in a gene that affects lifespan, dauer formation (a resistant, non-reproducing larval stage), and egg-laying in worms.
- Agent-based simulation: a computer model in which each individual is simulated separately and population patterns emerge from their behavior.
- Steady-state capacity: the population size the environment can sustain long-term, set here by food. · level: intermediate

<details><summary>Original abstract</summary>

Population dynamics is an emergent property built from the level of individuals; as individuals are born and die, the number, mass, and age structure of individuals in the population fluctuates. Population dynamics are central to some of the most serious and difficult problems faced by humanity, such as the accelerating extinction of species and loss of biodiversity. To understand how traits of individuals and their life course trajectories result in the emergent property of population dynamics, we utilized two tools: 1) A lab population system with the genetic model organism Caenorhabditis elegans; 2) An agent-based computational simulation that realistically models the lab population system. Here we focus on the initiation of a population in a new environment. This phase of population dynamics has many important implications, including reintroduction of species in the wild that are close to extinction. Here we demonstrate that two external factors are important for the initial behavior of the population - the number of animals that initiates the population, and the magnitude of the food in the environment, which establishes the steady state capacity of the system. To address how the traits of individual animals affect this process, we analyzed a loss-of-function mutation of the daf-2 gene; the mutants take much longer to establish a population, and the first maximum peak number is lower. daf-2 mutants display multiple defects, including changes in adult longevity, dauer formation, and egg laying. Using the simulation model, we analyzed virtual worms with some or all of these changes. This analysis suggests that defects in egg-laying and dauer formation are the key drivers of population dynamic changes displayed by the population of daf-2 mutants. This study establishes rigorously how specific traits of individual animals contribute to the emergent property of population dynamics.

</details>

## Plant biology

### [Prime editing validates the major functional variant of the flowering time gene Photoperiod-H1 in barley](https://www.biorxiv.org/content/10.64898/2026.11.30.770425v1)
*Liu, S.; Buchmann, G.; Rütjes, T. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.30.770425 v1 · relevance 0.14

- **In one sentence**: Using the PE5max prime-editing system, the authors introduced a single G-to-T change (G659W) into the CCT domain of barley Ppd-H1 in Golden Promise and show it reproduces the delayed flowering, reduced spike fertility and FT1 downregulation of the natural ppd-H1 allele.
- **In plain words**: Barley varieties grown in Europe often carry a natural version of a gene, called ppd-H1, that makes them flower later and affects how their heads develop and how they cope with heat stress. Several nearby genetic differences could be responsible, so the researchers used a precise gene-editing tool to add just one suspected change, a swap of glycine for tryptophan at position 659, into a barley line. The edited plants showed the same delayed flowering and reduced seed-producing ability as the natural version, which suggests this one change is the main driver.
- **Why it matters**: It gives direct experimental support, rather than only computer predictions, for which single genetic change drives several linked traits in a major crop. It also shows prime editing can move a specific natural variant into a cultivar, which may matter for breeding, though the text does not establish how broadly this would work in other varieties.
- **Background needed**: - Barley is a major cereal crop; flowering time strongly affects yield and adaptation to climate.
- Photoperiod response: plants sense day length, and Ppd-H1 is a gene involved in that response.
- Alleles: different versions of the same gene; the natural ppd-H1 allele is one such version.
- Pleiotropic effects: one gene influencing several unrelated traits at once.
- CCT domain: a conserved protein region involved in regulating gene activity; the change sits here.
- Prime editing: a precise gene-editing method that rewrites a chosen DNA sequence without cutting both strands.
- FT1 (florigen): a gene whose product signals plants to flower; its lower expression is a key readout.
- Core clock genes: genes that keep daily biological rhythms; these were found unchanged. · level: research-level

<details><summary>Original abstract</summary>

Prime editing enables to uncover the functional significance of natural genetic variation and harnessing it for crop improvement. The natural ppd-H1 haplotype of the barley photoperiod-response gene Ppd-H1 selected in European spring barley has pleiotropic effects on developmental timing, shoot and spike architecture, and stress susceptibility. Several linked non-synonymous polymorphisms have been proposed as the functional variants, but their individual contributions to these pleiotropic effects remain unresolved. In silico structural analyses suggested a natural glycine-to-tryptophan change (G659W) within the conserved CCT domain as a primary candidate for altering Ppd-H1 function. Using the PE5max prime-editing system, we introduced the corresponding G-to-T nucleotide substitution into a wild-type Ppd-H1 allele introgressed into the spring barley cultivar Golden Promise. The resulting Ppd-H1G659W line reconstituted the pleiotropic effects associated with the natural ppd-H1 variant, including delayed inflorescence development and flowering, and reduced spike fertility under both control and elevated temperatures. Ppd-H1G659W caused a strong downregulation of the florigen FLOWERING LOCUS T1 (FT1) but did not alter diurnal expression of core clock genes. Together, these findings provide direct experimental evidence that G659W is the major pleiotropic variant within the natural ppd-H1 allele and highlight the potential of prime editing in targeted allele transfer for crop improvement.

</details>

### [Genome-Wide Analysis Reveals an Immune-Response-Like Transcriptional Program in Aluminum-Exposed Arabidopsis thaliana Roots](https://www.biorxiv.org/content/10.64898/2026.11.30.770132v1)
*Zhang, L.; Bao, X.; Ding, Y. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.30.770132 v1 · relevance 0.12

- **In one sentence**: Reanalysis of two public Arabidopsis root RNA-seq datasets shows that aluminum exposure preferentially upregulates core defense/immunity genes, overlapping partly with elicitor (flg22) responses and including the rapid stress response element (RSRE).
- **In plain words**: Aluminum dissolved in soil can harm plant roots, especially in acidic soils. This paper looks at gene activity in the roots of a model plant, thale cress (Arabidopsis), after short aluminum exposures, using data that other researchers had already published. The authors found that many of the genes switched on by aluminum are the same kinds of genes a plant uses to fight off microbes.
- **Why it matters**: It suggests that a metal stress may trigger part of the plant's immune-like alarm system, which could matter for how plants cope with mixed stresses in acidic soils. The text is based only on reanalysis of existing transcriptome data, so the link to real immune protection or to crop field conditions is not established here.
- **Background needed**: - Transcriptome: the set of gene activity levels in a tissue at a given time, measured by RNA sequencing (RNA-seq).
- Upregulated: a gene is switched on or more active than in the control.
- Immune response in plants: when pattern-recognition receptors detect microbial signals such as flg22 (a piece of bacterial flagellin), the plant turns on defense genes.
- Gene Ontology (GO) analysis: a method that checks which biological processes a list of genes belongs to more often than chance.
- Odds ratio: how much more likely a gene is to be upregulated in one group than another; values above 1 mean enrichment.
- Core immunity response (CIR) genes: a reference set of defense genes used for comparison.
- Hypoxia: low oxygen conditions, which aluminum exposure also appeared to involve. · level: research-level

<details><summary>Original abstract</summary>

Previous transcriptomic studies of aluminum (Al) stress have largely focused on toxicity and tolerance, leaving its relationship with plant immune-response signatures poorly understood. We examined genome-wide transcriptional responses in two public Arabidopsis thaliana root RNA-sequencing datasets (25 {micro}M AlCl3 for 3 h and 10 {micro}M AlCl3 for 6 h). Gene Ontology analysis highlighted hypoxia- and defense-related responses at 3 h. Core defense/immune genes were preferentially upregulated in both datasets (odds ratios of 2.76 and 1.95), with enrichment persisting after expression stratification and exclusion of selected hypoxia- and oxidative-stress-associated genes. Immune-associated genes, including BIK1, PBL2, WRKY33, and CERK1, were significantly upregulated in both experiments. Among common elicitor-upregulated genes excluding core immunity response (CIR) members, 84.7% and 43.7% were upregulated, compared with 21.4% and 21.3% of genes outside these reference sets. Nine CIR genes were upregulated in both datasets, with no preferential upregulation relative to other common elicitor-responsive genes. Cross-stress comparisons revealed varying degrees of transcriptional similarity with elicitor and abiotic stress responses. The rapid stress response element (RSRE) was enriched among genes jointly upregulated by Al and flg22. Together, these findings reveal an immune-response-like transcriptional program in aluminum-exposed Arabidopsis roots.

</details>

## Bioengineering and synthetic biology

### [Dual-Enzyme Nanomotors Cross and Remodel the Vitreoretinal Interface to Support Intravitreal mRNA-LNP Delivery within the Retina](https://www.biorxiv.org/content/10.64898/2026.11.26.769474v1)
*Fraire, J. C.; Toulis, V.; de Clerck, K. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.11.26.769474 v1 · relevance 0.11

- **In one sentence**: Biodegradable PLGA nanomotors co-loaded with collagenase and urease move under urea fuel, cross the inner limiting membrane in bovine explants and mouse eyes, and help deliver GFP mRNA-LNPs into inner retina after intravitreal injection.
- **In plain words**: The eye's retina is hard to reach with gene medicines injected into the gel-like fluid inside the eye, because a thin membrane at the retina's surface blocks them. This paper tests tiny, biodegradable particles that carry two enzymes: one that uses urea as fuel to push them along, and one that breaks down collagen, a protein that helps form tissue barriers. In lab tissue and mice, the particles crossed the membrane, and when given together with mRNA-carrying fat particles, they helped the mRNA produce a glowing marker protein in inner retinal cells.
- **Why it matters**: Intravitreal injection is a practical route for eye gene therapy, and this work proposes a way to make non-viral carriers reach the retina more effectively. The text reports short-term safety and 30-day observations in mice, but it does not establish whether the approach would work in people or how it compares with existing delivery methods.
- **Background needed**: - Intravitreal injection: delivering a drug into the vitreous, the clear gel filling the eye.
- Inner limiting membrane (ILM): a thin layer at the retina's inner surface that acts as a barrier.
- Non-viral vector: a delivery carrier that is not a virus, here lipid nanoparticles (LNPs) carrying mRNA.
- mRNA: a short-lived genetic message that cells read to make a protein; here a green fluorescent protein (GFP) marker.
- Nanomotor: a nanoscale particle that moves by converting a chemical fuel into motion; here urease reacts with urea to propel it.
- Enzymes: proteins that speed up chemical reactions; collagenase breaks down collagen, urease breaks down urea.
- PLGA: a biodegradable polymer already used in medical devices.
- Explant: tissue removed from an organism and studied outside the body. · level: research-level

<details><summary>Original abstract</summary>

Intravitreal delivery is an attractive route for retinal gene therapy, but the vitreous and inner limiting membrane restrict how non-viral vectors access and distribute cargo within the retina. Here we report biodegradable dual-enzyme PLGA nanomotors (Col/Ur NMs), co-functionalized with collagenase and urease, that act as active modulators of the vitreoretinal interface to support intravitreal mRNA-loaded lipid nanoparticle (LNP) delivery. NMs combine urease-dependent fuel responsiveness with collagenase-mediated matrix remodeling, enhancing transport in collagen-rich and vitreous environments. In the presence of urea, they displayed fuel-dependent motion and enhanced spreading in bovine vitreous explants. In bovine vitreoretinal explants, fuel-activated NMs accumulated at and crossed the inner limiting membrane (ILM), generating localized discontinuities of the barrier, whereas urease-only and collagenase-only systems failed to efficiently cross the barrier. In mouse, intravitreal administration resulted in nanomotor penetration beyond the ILM, without widespread acute cell death, progressive long-term inflammation, or measurable photoreceptor degeneration after 30 days. Co-administration with GFP mRNA-loaded LNPs preserved LNP stability and resulted in transgene expression in the inner retina and ganglion cell layer. These findings establish enzyme-powered NMs as active barrier-modulating adjuvants for spatially controlled intravitreal non-viral gene delivery.

</details>

### [Comparative Transcriptomic Analysis of a Kluyveromyces marxianus Chassis Expressing Heterologous Proteins with Different Expression Efficiencies](https://www.biorxiv.org/content/10.64898/2026.11.26.769105v1)
*zhao, w.; Ren, H.; Zhou, J. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.11.26.769105 v1 · relevance 0.06

- **In one sentence**: The paper builds an engineered Kluyveromyces marxianus yeast chassis and uses comparative transcriptomics (genome-wide mRNA profiling) across five heterologous proteins with different expression efficiencies to nominate candidate host genes and pathways for rational optimization.
- **In plain words**: Researchers use yeast as a factory to make useful proteins, but some proteins are made easily while others are made poorly. This study engineered a strain of the yeast Kluyveromyces marxianus and tested five foreign proteins, then compared which yeast genes were active when each protein was produced well versus poorly. The authors point to a few candidate genes and pathways, such as amino acid biosynthesis, translation and protein folding, as possible engineering targets.
- **Why it matters**: Difficult-to-express proteins limit yeast-based production of food, medical and industrial proteins, so host-side targets could help. The text reports candidate associations, not proven causes, so the engineering suggestions still need testing in follow-up experiments.
- **Background needed**: - Heterologous protein: a protein the host cell is not naturally built to make, here introduced into yeast.
- Chassis: a standardized host organism engineered to serve as a production platform.
- Transcriptomics: measuring which genes are switched on and how strongly, usually via their messenger RNA.
- Intracellular vs. secreted: the protein either stays inside the cell or is exported out of it, which is easier to purify.
- Soluble vs. insoluble: soluble proteins stay dissolved and folded; insoluble ones clump into aggregates, often a sign of poor folding.
- Translation and protein folding: the cell machinery that builds proteins from amino acids and shapes them into working form.
- Titer (g/L): the amount of product per liter of culture; the 14.73 g/L figure is an estimate from one 5 L fed-batch run. · level: research-level

<details><summary>Original abstract</summary>

Kluyveromyces marxianus (KM) is a promising host for recombinant protein production, yet host transcriptional responses associated with different protein expression efficiencies remain poorly understood. Here, we constructed an engineered KM chassis, FDHY232, by combining multiple expression-enhancing genetic traits and evaluated the production of five heterologous proteins. Human ferritin heavy chain achieved efficient intracellular soluble expression, reaching an estimated titer of 14.73 g/L in 5 L fed-batch cultivation. Feruloyl esterase and {beta}-lactoglobulin variant B were efficiently secreted, whereas bovine lysozyme and human lactoferrin were poorly expressed and predominantly accumulated in intracellular insoluble fractions. Comparative transcriptomic analysis identified 18 candidate genes associated with protein expression efficiency and 29 candidate features distinguishing efficient intracellular expression from secretion. ILV2 and LYS21 were consistently expressed at higher levels in the efficiently expressed protein group, whereas LAA1 and MNN1 were associated with efficient secretion. Functional enrichment analysis revealed negative enrichment of translation and amino acid biosynthesis pathways in the poorly expressed protein group and positive enrichment of protein folding in the efficient secretion subgroup. These findings suggest that enhancing amino acid biosynthesis through ILV2 and LYS21, maintaining translational capacity, and enhancing oxidative folding may improve the production of difficult-to-express proteins. This study provides insights into protein-dependent host transcriptional responses and potential engineering targets for rational chassis optimization in KM.

</details>

## Mathematical biology (arXiv)

### [What's in a contact? Limited contact time reshapes epidemics on networks](https://arxiv.org/abs/2612.00120)
*Akshara Aravinda, Ari S. Freedman, Ulrik Hvid et al.* · `q-bio.PE` · arXiv:2612.00120v1 · relevance 0.12

- **In one sentence**: Using contact-time data, the authors show that for social (scale-free) contact networks total contact time does not scale with the number of contacts, so an epidemic threshold survives, whereas sexual networks stay threshold-free, with a degree-time relation governing degree bias, transmission trees and epidemic curves.
- **In plain words**: Standard models of how diseases spread through networks of people assume that the total time spent with a person grows in step with how many people they know. This paper checks that assumption against social and sexual contact data and finds it holds for sexual contacts but is strongly violated for social contacts. The authors then show that this difference changes the outcome: social contact networks still have a tipping point for spread, while sexual networks do not.
- **Why it matters**: The classic result that epidemics on scale-free networks have no threshold is a well-known idea in network epidemiology, so showing it can fail under realistic contact-time limits matters for how outbreak risk is modelled. The text does not say how far these findings extend beyond the datasets examined, so the wider implications are uncertain.
- **Background needed**: - Contact network: a map where people are points and links are contacts between them.
- Degree: the number of contacts a person has.
- Scale-free network: a network where a few people have very many contacts and most have few.
- Epidemic threshold: the level of transmissibility below which an outbreak dies out instead of spreading widely.
- Edge-based framework: a modelling method that tracks the links (contacts) between people rather than the people themselves.
- Degree-time relation (τ_k): how total contact time with a person grows as their number of contacts grows.
- Transmission tree: the record of who infected whom during an outbreak.
- Epidemic curve: the graph of new cases over time. · level: research-level

<details><summary>Original abstract</summary>

Models of epidemics on networks generally assume total contact time scales with degree. Examining social and sexual contact data, we find this holds for sexual networks but is strongly violated for social contact. Using an edge-based framework, we show that (scale-free) social contact networks retain an epidemic threshold - contradicting the classic result that thresholds vanish - while sexual networks remain threshold-free. The degree-time relation $\tau_k$ emerges as the central object governing degree bias, transmission tree topology and epidemic curve shape.

</details>

### [Vortex-Like Patterns in Coupled-Oscillator Networks and Neuronal Networks](https://arxiv.org/abs/2611.41630)
*Ram\'{o}n Nartallo-Kaluarachchi, David Beers, Elvira G. Guzm\'{a}n et al.* · `q-bio.NC` · arXiv:2611.41630v1 · relevance 0.07

- **In one sentence**: The paper introduces "Hodge vorticity," a vortex measure based on discrete Hodge theory that works on general undirected networks, and applies it to XY-model simulations, structural brain networks, and task versus resting-state functional neuroimaging data.
- **In plain words**: Researchers studying the brain often look for swirling, vortex-like patterns in activity, but existing methods assume the brain is a regular grid of squares. This paper offers a way to measure swirling activity on any network of connected regions, not just a grid. The authors report that activity recorded during tasks shows higher vorticity than resting-state activity, and that task-driven swirling dynamics are more complex.
- **Why it matters**: Brain activity is usually modeled as a network rather than a grid, so a vortex measure that works directly on networks could make these analyses more faithful to the brain's structure. The task-versus-rest finding is suggestive, but the text alone does not show how robust it is or how it relates to cognition.
- **Background needed**: - Coupled phase oscillators: units whose timing (phase) influences their neighbors; used as simple models of neural rhythms.
- XY model: a standard physics model of such oscillators on a lattice; Monte Carlo simulation means estimating behavior by random sampling of configurations.
- Vortex (in this context): a point around which phases rotate, like water swirling around a drain; vorticity measures how much such rotation there is.
- Discrete Hodge theory: a mathematical framework that decomposes flows on networks into rotating (curl-like), gradient, and harmonic parts, extending ideas from calculus to graphs.
- Hodge Laplacian: a matrix operator whose eigenmodes (characteristic patterns) are used here to describe the dynamics and measure complexity.
- Structural vs. functional brain data: structural networks show physical connections; functional data show activity over time, here compared between task and rest. · level: research-level

<details><summary>Original abstract</summary>

The dynamics of brain networks include complex and coordinated spatiotemporal patterns, and it is thus common to model brain dynamics using coupled phase oscillators on networks. They provide an important lens to study vortex-like dynamics in the human brain. Approaches to identify vortices in neuronal dynamics have relied on a geometric picture of the brain, and they have approximated the cortex as a regular grid of plaquettes (i.e., the small regions of a regular lattice), rather than as a network of interconnected regions. The reason for this is that traditional approaches to identify vortices rely on a regular organization of plaquettes. In this paper, we introduce a framework that is based on discrete Hodge theory to identify and quantify the amount of vortex-like dynamics on networks with general undirected topologies. We evaluate our approach, in which we calculate a generalized notion of vorticity that we call \emph{Hodge vorticity}, using Monte-Carlo (MC) simulations of the XY model on a two-dimensional square lattice, MC simulations on structural brain networks of different sizes, and comparisons of} our results with a traditional vortex-identification approach. We then apply our vortex-identification approach to human functional neuroimaging data and provide evidence that task-activated dynamics have higher vorticities than the resting state. Finally, we expand the neuroimaging data in eigenmodes of a normalized Hodge Laplacian, and we use them to calculate a measure of the complexity of the dynamics. We thereby illustrate that task-activated vortex-like neuronal dynamics are more complex than resting-state neuronal dynamics.

</details>

## Epidemiology

### [Prescribing of glucagon-like peptide-1 receptor agonists for type 2 diabetes by severe mental illness status: a UK primary care cohort study, 2005-2025](https://www.medrxiv.org/content/10.64898/2026.11.27.26369133v1)
*Wu, S. M.; Picton, S.; Richards-Belle, A. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.27.26369133 v1 · relevance 0.06

- **In one sentence**: A UK primary care cohort study (2005–2025, Clinical Practice Research Datalink) describing GLP-1 receptor agonist prescribing for type 2 diabetes by severe mental illness status, including odds of initiation at each treatment step by SMI subtype.
- **In plain words**: People with serious mental illnesses such as schizophrenia, bipolar disorder or severe depression tend to develop type 2 diabetes more often. This study looked at how often a newer diabetes drug class, GLP-1 receptor agonists (often used for weight loss as well as blood sugar), was prescribed to UK patients with and without these conditions over 20 years. Overall prescribing was higher in people with severe mental illness, but for people with schizophrenia or other psychosis the chance of starting the drug was lower than for others once their treatment stage was taken into account.
- **Why it matters**: The gap suggests that people with psychotic disorders, who have high heart and metabolic risk, may be missing out on a treatment that could help, which matters for equity in diabetes care. The study is observational, so it shows associations in prescribing records rather than why the gap exists; reasons could include clinician choices, patient preferences or side-effect concerns, and the text does not examine these.
- **Background needed**: - Type 2 diabetes: a long-term condition where the body does not regulate blood sugar well; treated in stages, with extra drugs added at each "intensification" step.
- GLP-1 receptor agonists: a class of injectable or tablet diabetes drugs that also lower weight; they are increasingly prescribed.
- Severe mental illness (SMI): conditions such as schizophrenia, other psychoses, bipolar disorder and severe depression.
- Clinical Practice Research Datalink: a UK database of anonymised GP records used for research.
- Incident vs prevalent: "incident" means newly diagnosed; "prevalence" means how many people have it at a given time.
- Odds ratio (OR): a comparison of the odds of an event between groups; OR above 1 means higher odds, below 1 means lower odds.
- Discontinuation and continuity: stopping the drug after starting, and staying on it over time. · level: research-level

<details><summary>Original abstract</summary>

Abstract Background: People diagnosed with severe mental illness (SMI) have higher rates of type 2 diabetes mellitus (T2DM), but GLP-1 receptor agonist (GLP-1RA) prescribing in this population remains poorly understood. Objective: To describe GLP-1RA prescribing for T2DM in UK primary care by SMI status. Methods: Using Clinical Practice Research Datalink data (2005-2025), we described GLP-1RA initiators, incidence, prevalence, treatment-pathway position, discontinuation and prescribing continuity. Among adults with incident T2DM, logistic regression compared receipt of a GLP-1RA versus another antidiabetic at each treatment intensification, by SMI status. Findings: Among 1,145,907 adults with incident T2DM, 320,751 (27.9%) had SMI and 102,041 (8.9%) initiated GLP-1RAs. Initiators had high metabolic burden (median HbA1c 71 mmol/mol, BMI 36.5 kg/m2). Although crude prescribing was higher in SMI overall, associations differed by subtype. At third-line intensification, adjusted odds of GLP-1RA initiation were higher in severe depression (OR 1.16, 95% CI 1.13-1.20) but lower in schizophrenia (OR 0.72, 95% CI 0.62-0.84) and other psychosis (OR 0.82, 95% CI 0.69-0.96), compared to no SMI. Over half discontinued after initiation, around 60% of whom later restarted. Prescribing continuity was highest in bipolar disorder and schizophrenia. Conclusions: Higher overall prescribing in SMI masked lower GLP-1RA initiation among people with schizophrenia or other psychosis despite substantial cardiometabolic risk. Clinical implications: Services should routinely assess GLP-1RA eligibility in people with SMI, particularly those with psychotic disorders, and monitor prescribing across SMI subtypes as eligibility expands. Shared protocols across primary care, diabetes and mental health services may support equitable initiation and sustained treatment.

</details>

### [Within-Visit Blood Pressure Change Is Mostly State Variation and Does Not Improve Prediction of Hypertension Beyond Blood Pressure Level: A Prospective Cohort Analysis in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.11.28.26369193v1)
*xu, b.; Li, Q.; Yang, T. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.28.26369193 v1 · relevance 0.04

- **In one sentence**: Reanalysis of UK Biobank data finds that the change between two consecutive clinic systolic blood pressure readings is mostly within-person noise, and that its link to incident hypertension is largely explained by blood pressure level and adds no predictive value.
- **In plain words**: Blood pressure is often measured twice at one clinic visit, and an earlier study reported that the gap between those two readings predicted who would later develop high blood pressure. This paper re-tested that claim in a large UK cohort, asking whether the gap is a stable personal trait and whether the link survives proper adjustment for the blood pressure level itself. The authors found the gap mostly reflects changing readings from moment to moment, and that once blood pressure level is accounted for, the gap adds essentially nothing to prediction.
- **Why it matters**: It challenges a published claim that a simple two-reading difference could flag hypertension risk, which matters if clinics or researchers were considering using it. The text does not show how widely that earlier claim was adopted, so its practical reach is unclear.
- **Background needed**: - Systolic blood pressure (SBP): the top number in a blood pressure reading, in mmHg.
- Hypertension: persistently high blood pressure, a major risk factor for heart disease and stroke.
- UK Biobank: a large UK cohort study following many participants over years, with health outcomes recorded.
- Hazard ratio (HR): how much faster an event happens in one group versus another; 1.20 means about 20% higher rate.
- Intraclass correlation (ICC): the share of variation that is stable within a person across repeated measurements; near 0 means mostly noise, near 1 means mostly stable.
- C statistic: a score for how well a model separates people who will and will not have an event; a change under 0.0001 is negligible.
- Pre-specified vs post hoc: whether analyses were planned in advance or decided after seeing data. · level: research-level

<details><summary>Original abstract</summary>

Background: A UK Biobank study reported that the difference between 2 consecutive clinic systolic blood pressure (BP) readings predicts new-onset hypertension independently of BP level. Whether it is a stable trait, or survives appropriate BP adjustment, is unknown. Methods: In this prospective cohort, following a protocol written before analysis (pre-specified gate; robustness analyses as pre-run amendments; later analyses post hoc), we estimated the intraclass correlation (ICC) across visits of ?SBP, the systolic change from reading 1 to 2 (gate, ICC ?0.10), reproduced the published association with incident hypertension, decomposed it by BP adjustment including BP from another visit, and assessed added predictive value. Results: Among 39,699 participants remeasured a median 9.4 years later, the ICC of ?SBP was 0.054 (95% CI, 0.043?0.064; 0.11 [0.09?0.13] extrapolated to zero interval), versus 0.56?0.68 for mean SBP. Among 409,437 participants (97,447 events), the top-versus-bottom-quartile hazard ratio (HR) for |?SBP| was 1.20 (1.18?1.22) without BP (published, 1.19); 1.20 with the original lower-reading adjustment; and 1.02 (1.00?1.04) with mean BP. With BP from a later visit, the pooled HR was 1.00 (0.92?1.09). Adjusting for reading 1 or 2 alone gave 0.87?0.94 and 1.08?1.12, reproduced by a no-effect simulation. A residual association with a later-visit baseline (HR 1.10?1.16) persisted after stricter exclusions. Adding |?SBP| changed the C statistic by <0.0001. Conclusions: The 2-reading difference is mostly within-person variation; its association with hypertension is mostly explained by BP level and adds no predictive value. Within this 2-reading paradigm it should not mark reactivity or hypertension risk.

</details>

## Infectious diseases

### [Pilot long-read amplicon sequencing of clinical malaria infections from the R21/Matrix-M Phase III vaccine trial](https://www.medrxiv.org/content/10.64898/2026.11.24.26368765v1)
*Jennings, L. J.; Forster, A. J.; Docker, J. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.24.26368765 v1 · relevance 0.08

- **In one sentence**: A pilot study applies a long-read amplicon sequencing panel (NOMADS, adapted to PacBio) to dried blood spots from 319 children in the R21/Matrix-M Phase III trial, characterising full-length PfCSP and nine other P. falciparum loci and inferring polyclonality.
- **In plain words**: Malaria vaccines now being rolled out in Africa target a protein on the malaria parasite, and there is a concern that the parasite could evolve versions that the vaccine no longer recognises. In this pilot, researchers read the genetic sequences of the parasite from finger-prick blood spots taken from 319 young children in a vaccine trial in Burkina Faso, Mali and Kenya. They found a lot of genetic variation, including in the vaccine-target region, and about half of the infections appeared to contain more than one parasite strain.
- **Why it matters**: Vaccine escape by parasite genetic change is a question that matters for how long liver-stage malaria vaccines stay useful, and this paper provides a new dataset of parasite genetic variation in the populations where the vaccines are used. The authors state that the pilot is too small to detect real vaccine-escape effects, so the work is best read as a method and resource rather than evidence of resistance.
- **Background needed**: - Malaria is caused by Plasmodium parasites; P. falciparum is the most deadly species.
- The R21/Matrix-M vaccine targets the circumsporozoite protein (CSP), a surface protein the parasite uses early in infection, in its liver stage.
- Vaccine escape means the parasite changing so that vaccine-induced immunity no longer works well.
- Amplicon sequencing: copying and reading specific chosen gene regions rather than whole genomes; long-read platforms (PacBio) read longer stretches, so full-length gene variants can be seen at once.
- Dried blood spots are small blood samples on filter paper, used to store DNA from field studies.
- Polyclonal infection means one person carries several genetically distinct parasite strains at once.
- Haplotype means a combination of variants that sit together on the same DNA molecule.
- NANP/NVDP are repeat motifs of amino acids within CSP; repeats are short sequences that repeat in tandem. · level: research-level

<details><summary>Original abstract</summary>

With the rollout of effective liver-stage vaccines against Plasmodium falciparum (P. falciparum) malaria across sub-Saharan Africa, a major concern is that parasite populations might evolve genetic forms of vaccine resistance. Here, we describe a pilot project to sequence the PfCSP gene, which encodes the major immunological target of the currently approved vaccines, and nine other gene regions in infections of children in the R21/Matrix-M vaccine Phase III trial. Our approach uses DNA extracted from study dried blood spots, and adapts the recently-developed NOMADS long-read amplicon panel to the PacBio platform. We develop a pipeline to call full-length amino acid sequences and infer polyclonality, and apply this to a single clinical infection from each of 319 children recruited at age 5-17 months, from four study sites in Burkina Faso, Mali, and Kenya. Approximately half of these infections are inferred to be polyclonal; we observed lower levels of polyclonality in infections of R21-vaccinated individuals, and in individuals who experienced fewer episodes in the year following vaccination. At CSP, we find that no study haplotype perfectly matches the full CSP reference coding sequence, and only 8% fully match the vaccine-encoded C-terminal sequence. The majority of haplotype variation was observed in the central NANP/NVDP repeat (37-46 repeats), in the Th2R and Th3R epitope regions, and at a common 19-residue deletion variant. No major differences in variant frequencies were observed between R21-vaccinated and control participants, but we caution that these pilot data are not sufficiently powered to detect plausible true vaccine escape effects. Our data provide a new resource of P. falciparum haplotype data across CSP and multiple other loci in these populations, and we illustrate this by analysing antimalarial resistance profiles in detail. The methods described here are now being applied across more than 4,500 trial timepoints in the R21/Matrix-M Phase III study.

</details>

### [Active case finding detects earlier-stage tuberculosis among hard-to-reach people who smoke drugs](https://www.medrxiv.org/content/10.64898/2026.11.28.26369140v1)
*Niemand, N.; Bouton, T.; Malatesta, S. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.28.26369140 v1 · relevance 0.04

- **In one sentence**: A South African observational comparison of tuberculosis (TB) cases among people who smoke drugs, found through active peer-driven case finding versus self-referral, reporting lower bacterial load on smear, longer culture time-to-positivity, and less lung involvement in the actively found group.
- **In plain words**: Tuberculosis is a lung infection that spreads through the air, and people who smoke drugs often reach care late or not at all. This study looked at 188 people with lab-confirmed TB in Worcester, South Africa, comparing 134 who came forward on their own with 54 who were found through peer recruitment, where participants referred others from their networks. The researchers found that the peer-found group had less advanced disease on several measures, though the text describes these as associations from a single study.
- **Why it matters**: The work speaks to whether going to hard-to-reach communities can catch TB earlier, which matters for limiting spread. The text does not show that earlier detection actually reduces transmission; the authors suggest this as a possibility, and the study design cannot confirm it.
- **Background needed**: - Tuberculosis (TB): a bacterial infection, usually of the lungs, that spreads through coughing and breathing.
- Passive case finding: waiting for people with symptoms to come to a clinic.
- Active case finding: going out to look for cases, here through peer referral networks.
- Smear test: a microscope check of sputum for bacteria; "smear positive" means many bacteria were visible.
- Culture time-to-positivity: how many days a sample takes to grow bacteria in the lab; longer times usually mean fewer bacteria.
- Adjusted odds ratio: a measure of how much more or less likely an outcome is in one group after accounting for other factors.
- Subclinical TB: infection with no or few obvious symptoms yet. · level: intermediate

<details><summary>Original abstract</summary>

Introduction Early identification and treatment of tuberculosis (TB) disease are critical to reducing community transmission and improving outcomes. Methods We compared characteristics of people who smoke drugs (PWSD) with microbiologically confirmed TB (N=188) in Worcester South Africa: diagnosed through passive case finding (PCF; self-referral, N=134) or active case finding (ACF; respondent-driven peer recruitment, N=54). Descriptive statistics and adjusted regression models compared participant characteristics, smear grade, culture time-to-positivity (TTP), and radiographic disease burden by approach. Results Participants were predominantly male (N=151, 80.3%), unemployed (N=156, 83.0%), and previously imprisoned (N=115, 61.2%). Compared with PCF, ACF participants were more likely to have a history of imprisonment (adjusted odds ratio [aOR] 7.94, 95%CI 2.97, 21.33), have less education (aOR 0.35, 95%CI 0.16, 0.75), and were less underweight (aOR 0.34, 95%CI 0.16, 0.73). ACF participants were 88% less likely smear positive (aOR 0.12, 95%CI 0.05, 0.28, p<0.01), had 1.43 days longer culture TTP (exp[beta] 1.43, 95%CI 1.21,1.7, p<0.01), and 39% lower percent lung involvement (beta -0.39, 95%CI -0.73,-0.04, p=0.03). Conclusion ACF can identify early, subclinical TB among vulnerable populations such as PWSD, who might otherwise delay care. By reaching different subpopulations and earlier than PCF, ACF could reduce transmission among hard-to-reach groups.

</details>

## Public and global health

### [Factors influencing outbreak and routine vaccination in Nigeria: a qualitative comparative study of adult COVID-19 and childhood measles and malaria programs](https://www.medrxiv.org/content/10.64898/2026.11.27.26369149v1)
*Ojumu, A.; Seale, A. C.; Fayehun, O. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.27.26369149 v1 · relevance 0.07

- **In one sentence**: A qualitative study of 132 participants across three Nigerian states, using focus groups and interviews analyzed through thematic coding and mapped to the socio-ecological model, examines factors shaping adult COVID-19 vaccination and childhood measles and malaria vaccination.
- **In plain words**: This paper looks at why vaccination programs in Nigeria went well or poorly: a COVID-19 vaccine drive for adults, and routine childhood shots for measles and malaria. The researchers held focus group discussions and interviews with 132 people in three states and grouped what they said by level, from individual beliefs to health systems and government policy. They found that some barriers applied to all the programs, while others were specific to one vaccine.
- **Why it matters**: Understanding what helps or hinders each program can guide how future vaccine rollouts are planned in lower-income countries. The paper's own conclusion is that approaches working for one program should not be assumed to transfer to another without changes. The text does not report how well its findings would apply beyond these three states.
- **Background needed**: - Vaccine hesitancy: reluctance or delay in accepting a vaccine, even when it is available.
- Routine vs. outbreak-response vaccination: ongoing childhood immunization schedules versus campaigns launched to respond to a sudden threat such as COVID-19.
- Measles and malaria vaccines: measles is a long-established childhood vaccine; the malaria vaccine is newer and the paper discusses it as a prospective program.
- Focus group discussion and in-depth interview: qualitative methods that collect people's own accounts rather than counting responses.
- Thematic analysis: grouping interview material into recurring themes.
- Socio-ecological model: a framework that organizes influences from individual to community, health system and policy levels.
- LMIC: low- and middle-income country. · level: intermediate

<details><summary>Original abstract</summary>

Evidence on factors influencing implementation and uptake of specific, less-established adult and childhood vaccination programs in LMICs, including Nigeria, is limited. We explored factors influencing implementation and uptake of COVID-19 vaccination for adults, and measles and malaria vaccination for children in Nigeria. We conducted eight focus group discussions and 53 interviews with 132 purposively selected participants across three Nigerian states. Data were analyzed using inductive thematic analysis and subsequently mapped to the socio-ecological model. Factors operated across individual, interpersonal, community, health-system, and policy levels. Some were crosscutting; others were program-specific. Health systems readiness for vaccine delivery and program adaptations influenced the implementation of adult and childhood vaccination. Adaptive service delivery and high-level political commitment shaped the COVID-19 vaccination effort. Vaccine-specific hesitancy emerged among individuals who vaccinated their children against measles but declined COVID-19 vaccination. Additional vaccination touchpoints posed challenges for childhood programs. For prospective malaria vaccination, participants anticipated caregiver interest alongside concerns about completing the dosing schedule. Findings underscore the need to tailor communication and delivery strategies to vaccination programs and contexts. Shared implementation challenges suggest opportunities to strengthen delivery capabilities across routine and outbreak-response vaccination, without assuming that approaches effective for one program will be transferable without modification.

</details>

### [Utilization profile and diagnostic completeness in a hospital emergency service in Medio Paraiba Fluminense, Brazil: an observational study from 2023 to 2025](https://www.medrxiv.org/content/10.64898/2026.11.26.26368978v1)
*Soares, A. R. d. S.; Cardoso, T. S. S.; Lessa, Y. A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.26.26368978 v1 · relevance 0.05

- **In one sentence**: A single-centre observational study of 175,004 emergency visits (2023–2025) at a tertiary hospital in Barra Mansa, Brazil, linking low-complexity demand, Manchester-protocol triage, geographic mapping of nearby Basic Health Units, and a 24.33% medical-record incompleteness rate.
- **In plain words**: This paper looks at a hospital emergency room in a Brazilian city where most patients come in with non-urgent problems that could likely be handled by local primary clinics. The authors counted visits, mapped nearby clinics, and checked how complete the patient records were. They report that about two-thirds of visits were low-complexity cases and nearly a quarter of records were incomplete, with the gaps concentrated in the least severe visits.
- **Why it matters**: Crowded emergency rooms and gaps in patient records both affect care quality and the health data that local officials use to plan services. The paper is a single hospital's experience, so it shows an association and a local pattern rather than a proven cause, though the authors argue that the overload directly drives the record gaps.
- **Background needed**: - Emergency services: hospital departments that treat urgent and non-urgent cases; "low-complexity" means cases that do not need emergency-level treatment.
- Primary Health Care (Basic Health Units): community clinics that are meant to be the first point of contact and to handle routine problems.
- Manchester protocol: a standard triage system that sorts patients by urgency using colour-coded categories.
- Medical record incompleteness: patient charts missing required information, which weakens later health tracking.
- Georeferencing: placing addresses or facilities on a map to study where they are located relative to each other.
- Observational, descriptive and analytical study: records existing data and looks for patterns and links, without assigning treatments.
- Tertiary reference hospital: a large specialist hospital that receives referrals from other facilities. · level: introductory

<details><summary>Original abstract</summary>

High demand for low-complexity care in emergency services reflects structural and operational failures in Primary Health Care, incomplete medical records. This article measures the impact of care overload on the rate of medical record incompleteness in a tertiary reference hospital complex. This is a single-center, observational, descriptive, and analytical study of emergency visits conducted between 2023 and 2025 at Santa Casa de Misericordia in Barra Mansa, RJ, utilizing the Manchester protocol, geoprocessing, and descriptive/analytical statistics. Out of 175,004 total admissions, low-complexity cases accounted for 67.85% of the demand, and georeferencing demonstrated a strong concentration of Basic Health Units in the immediate surroundings of the hospital, exacerbated by a lack of extended-hours care coverage, alongside an alarming medical record incompleteness rate of 24.33%, which was concentrated in lower-severity visits. The study demonstrates that saturation by low- complexity demands and the high rate of incomplete records reflect a direct consequence of the inversion of care flow. This overload degrades the quality of health information, creating critical gaps for epidemiological surveillance and public management.

</details>

## Psychiatry and neurology

### [Incremental value of routine blood markers for cognitive screening in Parkinson's disease: a cross-cohort evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369257v1)
*Wang, J.; Chen, Y.; Xia, K.* · `neurology` · medRxiv doi:10.64898/2026.11.30.26369257 v1 · relevance 0.12

- **In one sentence**: A cross-cohort evaluation finds that adding routine blood markers to basic clinical predictors does not consistently improve discrimination for flagging cognitive impairment in Parkinson's disease across six machine-learning algorithms, with external calibration varying widely.
- **In plain words**: Researchers asked whether cheap, routine blood tests could help doctors spot thinking and memory problems in people with Parkinson's disease. They built prediction models on one group of patients, tested them internally, and then checked them on a separate hospital cohort in China. Across six modelling methods, the blood tests did not reliably improve accuracy over basic information, and in the outside cohort the blood-including models often did worse.
- **Why it matters**: Simple blood tests would be an attractive, low-cost way to screen for cognitive decline in Parkinson's, so a careful negative or mixed result matters for avoiding overstated claims. The paper's own conclusion is cautious: it calls for within-method comparisons and calibration checks before blood markers are treated as useful for screening.
- **Background needed**: - Parkinson's disease: a brain disorder that often involves movement problems and, in some patients, cognitive (thinking and memory) impairment.
- Cognitive screening: a quick test to flag people who may need fuller assessment. Here positivity was defined by a low Montreal Cognitive Assessment score (below 26) or a non-zero score on the cognitive item of the MDS-UPDRS rating scale.
- Prediction model: a statistical or machine-learning rule that estimates the chance a person is positive from their measured data.
- Training, internal test and external validation sets: the model is fit on one group, tuned, checked on held-out data from the same source, and finally checked on a different cohort.
- AUROC (area under the ROC curve): a 0.5 score means chance-level discrimination and 1.0 means perfect ranking of positives above negatives.
- Brier error: a measure of how far predicted probabilities are from actual outcomes; lower is better.
- Calibration: whether predicted probabilities match observed frequencies (for example, a predicted 30% should occur about 30% of the time). Slope values far from 1 signal miscalibration.
- Bootstrap intervals: resampling of participants to estimate how uncertain a difference between two models is. · level: research-level

<details><summary>Original abstract</summary>

Background: Routine blood markers are accessible candidates for cognitive screening in Parkinson's disease (PD), but their added value beyond basic information may depend on algorithm and cohort. Methods: Models used 969 Parkinson's Progression Markers Initiative training participants, 416 internal-test participants, and 197 Luoyang PD cohort external-validation participants. Positivity required Montreal Cognitive Assessment <26 or Movement Disorder Society-sponsored revision of the Unified Parkinson's Disease Rating Scale (MDS-UPDRS) I cognitive-impairment item score [&ge;]1, with both observed. Six algorithms were crossed with age alone (Age-only set), five basic predictors (Basic set), and 21 basic and blood predictors (Full set), yielding 18 strategies. Each used 100 training-only tree-structured Parzen estimator trials. Full set minus Basic set differences used 2,000 paired outcome-stratified participant bootstrap samples. Results: Internally, area under the receiver operating characteristic curve (AUROC) across algorithms was 0.540-0.560 for Age-only set, 0.549-0.588 for Basic set, and 0.513-0.581 for Full set, with all internal Full set minus Basic set intervals including zero. Externally, Full set had lower AUROC point estimates (0.607-0.687) than Basic set (0.701-0.728) and Age-only set (0.693-0.724) across all six algorithms. Difference intervals excluded zero for logistic regression (LR; -0.064, 95% confidence interval -0.124 to -0.004), support vector machine, XGBoost, and neural network. External Brier error decreased in LR, random forest, and CatBoost, increased in XGBoost and neural network, and was uncertain in support vector machine. External probability calibration was uneven across strategies, with LR slopes of 1.193-4.181 and compressed XGBoost probabilities. Conclusions: The routine blood panel showed no consistent discrimination increment beyond basic information across six algorithms, while probability-error changes were algorithm-dependent and external calibration varied widely. Within-algorithm predictor-set comparisons and calibration assessment are needed before inferring screening value from routine-marker models.

</details>

### [Does Nucleus Basalis-Network Functional Connectivity Explain Cognition in Parkinson's Disease Beyond Structural and Free-Water Imaging?](https://www.medrxiv.org/content/10.64898/2026.11.28.26369194v1)
*Negida, A.; Zaman, A.; Wyman-Chick, K. A. et al.* · `neurology` · medRxiv doi:10.64898/2026.11.28.26369194 v1 · relevance 0.10

- **In one sentence**: In 81 people with Parkinson's disease, lower functional connectivity between the nucleus basalis of Meynert (Ch4) and the salience network was associated with poorer global cognition, adding explanatory value beyond Ch4 gray-matter density and free-water measures.
- **In plain words**: Parkinson's disease can affect thinking and memory, and a small brain region called the nucleus basalis of Meynert, which supplies chemical messengers to much of the cortex, is thought to be involved. This cross-sectional study used brain scans from 81 people with Parkinson's, grouped by cognitive status, and 16 healthy controls for reference. The researchers found that how strongly this region's activity is linked to the salience network (a set of brain areas involved in noticing and prioritising important signals) was tied to better overall cognition, and this link added information beyond the region's tissue density and free-water measures.
- **Why it matters**: It suggests that functional brain-scan measures may capture cognitive change in Parkinson's that structural scans miss, which could matter for tracking or characterising impairment. The study is cross-sectional, so it shows association rather than cause, and the dementia group was small (10 people).
- **Background needed**: - Parkinson's disease: a neurological condition mainly known for movement problems, but often with thinking difficulties.
- Nucleus basalis of Meynert (Ch4): a deep forebrain cluster of cells that sends acetylcholine, a chemical messenger, to the cortex; loss of these cells is linked to cognitive decline.
- Gray-matter density: a structural MRI measure of how much nerve-cell tissue is present.
- Free water: an MRI measure of fluid-like tissue spaces, often read as a sign of tissue damage.
- Functional connectivity: how synchronised activity in brain regions is over time, measured from resting-state fMRI.
- Salience network: brain areas that help detect and switch attention to important events.
- Cross-sectional: data collected at one point in time, so it cannot establish what causes what. · level: research-level

<details><summary>Original abstract</summary>

Background: The nucleus basalis of Meynert (Ch4) supplies most cortical cholinergic innervation, including regions supporting attention and executive functions. Previous studies linked lower Ch4 gray-matter density (GMD) and higher free water (FW) to cognitive impairment in Parkinson's disease (PD), but the added value of Ch4 functional connectivity (FC) remains unclear. Objectives: To map Ch4 FC across PD cognitive groups and test whether FC adds to Ch4 GMD and FW in explaining differences in global cognition. Methods: This cross-sectional study included 81 PD participants (37 with normal cognition, 34 with mild cognitive impairment, 10 with dementia); 16 healthy controls served as a descriptive reference. We averaged Ch4 seed-to-voxel FC within 12 brain networks. We tested FC trends across cognitive groups using linear regression with robust standard errors, adjusted for age, sex, and head motion. Models of FC and global cognition (one per network) were further adjusted for education, Ch4 GMD, and Ch4 FW. Results: Ch4 FC with the salience, action-mode, and language networks was lower across the PD cognitive spectrum (q <= 0.034). Higher Ch4-salience FC was associated with better global cognition after adjustment for Ch4 GMD and FW (0.30 per SD; 95% CI 0.13 to 0.47; p < 0.001) and explained 9.2 percentage points more variance (R-squared 0.385 to 0.477; 9.5 points in cross-validation). Conclusions: Ch4-salience FC complemented Ch4 GMD and FW in explaining global cognition. Combining Ch4 functional and structural MRI may better characterize cognitive impairment in PD than structure alone.

</details>

## Oncology

### [Machine-learning inference of alternative lengthening of telomeres (ALT) from tumor sequencing defines the pan-cancer ALT landscape](https://www.medrxiv.org/content/10.64898/2026.11.30.26369337v1)
*Sahay, H.; Koyyalagunta, D.; Rex, M. et al.* · `oncology` · medRxiv doi:10.64898/2026.11.30.26369337 v1 · relevance 0.06

- **In one sentence**: A machine-learning classifier trained on C-circle assay results and applied to off-target reads from the MSK-IMPACT clinical sequencing panel maps ALT (alternative lengthening of telomeres) across 78,709 tumors in 81 cancer types, and relates ALT to ATRX/DAXX status, RB1 loss, genomic instability, metastasis and outcome.
- **In plain words**: Some cancer cells keep their chromosome ends (telomeres) from wearing down by using a backup copying method called ALT, rather than the enzyme telomerase. Doctors currently have no routine, reliable test for this, so the authors built a computer model that spots ALT from genetic data already collected by a standard tumor sequencing panel. Applied to tens of thousands of tumors, they report that ALT prevalence differs widely between cancer types and that the common genetic markers ATRX and DAXX often miss ALT.
- **Why it matters**: If validated, this could let routine tumor sequencing flag which patients might respond to ALT-targeted treatments, without a separate assay. The text does not report how well the classifier performs on independent samples or whether it has been tested clinically, so the practical value remains to be shown.
- **Background needed**: - Telomeres: protective caps at the ends of chromosomes that shorten as cells divide.
- Telomerase: the usual enzyme that maintains telomeres; most cancers use it.
- ALT: a telomerase-independent route that lengthens telomeres through DNA recombination; found in roughly 10-15% of cancers, per the abstract.
- C-circle assay: a lab test that detects the circular DNA fragments characteristic of ALT; used here as the training reference.
- ATRX/DAXX: genes whose loss is commonly used as a stand-in marker for ALT, which the paper argues is unreliable.
- Off-target reads: DNA fragments captured by a sequencing panel that were not aimed at the genes of interest; the authors use these as the model's input.
- Machine-learning classifier: a model trained on labeled examples to predict a category for new samples. · level: research-level

<details><summary>Original abstract</summary>

Alternative lengthening of telomeres (ALT) sustains replicative immortality in 10-15% of cancers, yet clinical detection remains limited by the lack of scalable assays and unreliable ATRX/DAXX genetic surrogates. We developed a machine learning classifier using off-target reads from the FDA-authorized MSK-IMPACT sequencing panel, trained against C-circle measurements, and mapped ALT across 78,709 tumors representing 81 cancer types. Predicted ALT prevalence varied by more than 40-fold across lineages, revealing previously unrecognized ALT-positive subsets in cancers traditionally considered ALT-negative. ATRX/DAXX genotype misclassified ALT in both directions, while ATRX helicase-domain missense variants emerged as an ALT-permissive class beyond truncation mutations. ALT was associated with RB1 loss, genomic instability, and lineage-specific patterns of metastasis and clinical outcome. This pan-cancer atlas establishes a scalable approach to identify ALT in routine tumor sequencing, enabling patient stratification for ALT-targeted therapies while providing a resource to study the genetic determinants and biology of this telomere maintenance mechanism.

</details>

## Health informatics and medical AI

### [LUMEN: Longitudinal Unified Multimodal Foundation Learning with Explainable Integration across Imaging, Wearables, and Genomics](https://www.medrxiv.org/content/10.64898/2026.11.28.26368093v1)
*Liu, R.; Zhang, D.; Wang, Y.* · `health informatics` · medRxiv doi:10.64898/2026.11.28.26368093 v1 · relevance 0.04

- **In one sentence**: LUMEN is a longitudinal multimodal foundation-learning framework that pretrains separate encoders for structural MRI, resting-state connectivity, BOLD time series, wearables and genome-wide variation, then fuses them across visits and modalities to forecast later health and developmental outcomes in ABCD Study participants.
- **In plain words**: Researchers wanted a way to combine many kinds of health data (brain scans, activity and sleep data from wearable devices, and genetic information) collected at different times, when some measurements are missing. They built a system, called LUMEN, that first learns from each data type separately and then combines them to predict later outcomes such as body mass index, thinking ability, emotional symptoms and early substance use in about 11,865 adolescents.
- **Why it matters**: The paper reports that combining modalities generally beat single-data-type models, with LUMEN doing best for cognitive ability (R² = 0.276) and substance-use initiation (AUROC = 0.617), and that the framework includes tools for explaining each modality's contribution and testing robustness to missing inputs. Its relevance to clinical use is not established by the text; the results are modest predictive values in one cohort.
- **Background needed**: - Multimodal data: information from several sources (brain MRI, wearables, genetics) analysed together.
- Longitudinal: repeated measurements of the same people over time, here at irregular visits.
- Foundation model: a large model pretrained on broad data and then reused for specific tasks.
- Encoder: a component that turns raw data into a compact set of numbers (a representation).
- Resting-state functional connectivity and BOLD signal: measures of how brain regions coordinate activity, derived from fMRI scans.
- R²: the share of variation in an outcome that a model explains (0 is none, 1 is all).
- AUROC: a 0.5-to-1 score of how well a model ranks cases above non-cases; 0.5 is chance.
- Shapley attribution: a method for estimating how much each input contributes to a prediction.
- ABCD Study: a large US study following children and adolescents over many years. · level: research-level

<details><summary>Original abstract</summary>

Multimodal biomedical data provide complementary information about human health and development, but longitudinal integration remains challenging when modalities differ in structure, are acquired at irregular visits, and are incompletely observed. We introduce LUMEN, a longitudinal unified multimodal foundation learning framework that integrates imaging, wearable, and genomic data. Modality-specific encoders are first pretrained for structural MRI, resting-state functional connectivity, BOLD time series, wearable measurements, and genome-wide variation, enabling each modality to retain its native spatial, temporal, or genomic structure. The learned representations are subsequently integrated through a longitudinal multimodal fusion module that summarizes available visits within each modality and fuses information across modalities under incomplete observations. We pretrained and evaluated LUMEN using longitudinal data from 11,865 participants in the Adolescent Brain Cognitive Development Study, with additional lifespan neuroimaging data used for modality-specific pretraining. Prospective prediction was evaluated for body mass index, general cognitive ability, internalizing symptoms, externalizing symptoms, and substance-use initiation. LUMEN was evaluated for prospective forecasting of later outcomes from earlier longitudinal multimodal observations. Compared with matched single-modality models and existing foundation-model baselines, multimodal LUMEN achieved the strongest performance for most outcomes, including general cognitive ability ($R^2=0.276$) and substance-use initiation (AUROC $=0.617$). For BMI, the LUMEN structural MRI encoder achieved the best performance ($R^2=0.378$). Exact Shapley attribution, leave-one-modality-out analysis, and demographic and socioeconomic sensitivity analyses further characterized modality contributions, robustness to missing inputs, and predictive information beyond measured covariates. We provides a unified longitudinal representation across imaging, wearable, and genomic data while accommodating incomplete modality and visit availability. Its combination of prospective prediction, modality attribution, missing-modality evaluation, and covariate-adjusted sensitivity analysis enables both predictive and interpretable assessment of heterogeneous longitudinal biomedical data.

</details>

### [Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality](https://www.medrxiv.org/content/10.64898/2026.11.25.26369010v1)
*WEN, J.; Chen, Y.; Song, Z. et al.* · `health informatics` · medRxiv doi:10.64898/2026.11.25.26369010 v1 · relevance 0.03

- **In one sentence**: Introduces EPOCH, a framework that trains organ- and omics-specific "biological clocks" on imaging, proteomic, and metabolomic data to estimate how close a person is to future mortality or disease onset, rather than to chronological age.
- **In plain words**: Biological age clocks estimate how old a body seems compared with its calendar age. This paper proposes a different kind of clock, trained to measure how near a person is to a future bad health event, such as death or the onset of a disease. The authors build these clocks from organ scans and blood-based protein and metabolite measurements, and report that they predict later disease onset and show links to genetic and clinical risk factors.
- **Why it matters**: If these clocks reliably add prognostic information beyond existing aging clocks, they could help flag people at risk for specific conditions and separate people who age quickly from those who are actually more vulnerable. The abstract presents the framework as complementary to existing clocks rather than a replacement, and the strength of these claims depends on validation details not included in the provided text.
- **Background needed**: - Biological aging clock: a statistical model that predicts a measure of aging (often trained on chronological age) from biomarkers such as blood proteins or body scans.
- Organ-specific imaging: scans (for example MRI) used to measure the size or features of individual organs.
- Proteomics and metabolomics: large-scale measurements of proteins and small molecules in blood.
- Mortality/event proximity: the idea of training a model to predict how soon a future event such as death will happen, rather than current age.
- Prognostication: forecasting future health outcomes.
- Longitudinal data: repeated measurements of the same people over time.
- The abstract gives no sample sizes, cohort names, or effect sizes, so the strength of the evidence cannot be judged from this text alone. · level: research-level

<details><summary>Original abstract</summary>

Biological aging clocks1-7 have transformed aging research by quantifying individual variation in aging. However, these clocks are trained to estimate chronological age and therefore capture broad aging variance rather than direct biological proximity to adverse clinical events. Here, we introduce EPOCH (Event-Proximity Organ Clocks in Humans), a general framework that learns organ-and omics-specific signatures of proximity to future disease onset and mortality. We first develop mortality EPOCH clocks from organ-specific imaging, proteomic, and metabolomic features to model proximity to all-cause mortality. These clocks reveal a pervasive, interconnected whole-body genetic and clinical risk architecture linked to systemic disease endpoints. Critically, mortality EPOCH clocks outperform biological aging clocks in predicting future disease onset, while their complementary biology enables the joint modeling of aging resilience, such as individuals with advanced biological aging but unexpectedly low mortality vulnerability. Longitudinal mortality EPOCHs capture within-person longitudinal changes, with longitudinal changes providing information beyond baseline EPOCH. Finally, we demonstrate the broad applicability and generalizability of EPOCH through disease-specific clocks spanning neurodegenerative, respiratory, vascular, and cardiometabolic conditions. Together, EPOCH represents a scalable, organ-and modality-resolved biological clock framework that extends and complements, rather than replaces, existing biological aging clocks for adverse-event prognostication and whole-body modeling.

</details>

## Econometrics and applied economics

### [Efficient learning using U-statistics with a valid instrumental variable](https://arxiv.org/abs/2612.01415)
*Shuyuan Chen, Yifan Cui* · `stat.ML` · arXiv:2612.01415v1 · relevance 0.18

- **In one sentence**: The paper extends U-statistic estimators of rank-type causal effects (probabilistic index, win ratio) to settings with unmeasured confounding by using a valid instrumental variable, and derives semiparametric efficient, asymptotically normal estimators for overall, complier, and nudge populations via debiased machine learning with tailored cross-fitting.
- **In plain words**: Researchers often want to know how likely a treated person's outcome is to beat an untreated person's outcome, not just the average difference. This paper handles that comparison when hidden factors affect both treatment and outcome, using an instrument (a nudge-like factor that encourages treatment but does not affect the outcome directly). The authors state identification results and build estimators that they say reach the best possible precision under their assumptions.
- **Why it matters**: Many trials and observational studies rely on rank-based comparisons, and hidden confounding is a common worry, so a method that works under it could matter for applied work in medicine and policy. The text does not report simulations or real-data applications, so its practical performance is not shown here.
- **Background needed**: - U-statistic: an average over all pairs of observations, used to compare two groups.
- Probabilistic index / win ratio: rank-type measures of how often one group's outcome beats the other's.
- Unmeasured confounding: a hidden factor that influences both treatment and outcome, biasing naive comparisons.
- Instrumental variable: a factor that shifts who gets treated without directly changing the outcome; valid only under structural assumptions.
- Complier / nudge populations: subgroups defined by how they respond to the instrument.
- Semiparametric efficiency: the lowest achievable variance among estimators that make only limited modeling assumptions.
- Debiased machine learning and cross-fitting: methods that use flexible machine learning while keeping valid statistical inference. · level: research-level

<details><summary>Original abstract</summary>

$U$-statistics provide a principled way to compare potential outcomes across treatment groups, especially for rank-type estimands such as the probabilistic index and win ratio. However, most of the existing methods rely on the strong assumption of no unmeasured confounding. In this paper, we extend $U$-statistic estimation to settings with hidden confounders by leveraging instrumental variables. We consider three target populations: overall, complier, and nudge, and present identification results under appropriate structural assumptions. Building upon the framework of debiased machine learning, we derive semiparametric efficient influence functions for these estimands and introduce a tailored cross-fitting strategy that facilitates theoretical analysis. The resulting estimators are asymptotically normal and achieve the semiparametric efficiency bound, thereby enabling valid inference for the target causal estimands.

</details>

### [Defense Dynamics: A Quantitative Model of War](https://arxiv.org/abs/2612.00224)
*Galo Nuno, Philipp Renner, Dominic Rohner et al.* · `econ.GN` · arXiv:2612.00224v1 · relevance 0.11

- **In one sentence**: The paper builds a computational general-equilibrium model of defensive interstate war to jointly track macroeconomic and military variables during and after conflict, and identifies an intertemporal "guns versus butter" trade-off.
- **In plain words**: The paper asks how a major war between countries affects the whole economy, both while it is fought and for years afterward. Earlier research looked at single effects of war, such as on output or on people's lives, but not how those pieces fit together. The authors build a simulation model of an economy under defensive war and find that the government must give up some consumption to make weapons, which in turn reduces the damage the war causes.
- **Why it matters**: Wars are among the largest shocks a country can face, and this paper tries to bring the separate findings on war's effects into one framework. The text claims the model reproduces the empirical evidence on aggregate dynamics during conflicts, but the summary does not show how closely or on which data, so that claim should be checked against the full paper.
- **Background needed**: - General-equilibrium model: a simulation of how all markets and sectors in an economy interact at once, rather than one market in isolation.
- "Guns versus butter": the classic trade-off between spending on the military and spending on civilian goods and living standards.
- Intertemporal trade-off: a choice whose costs and benefits fall at different times, such as spending now to reduce damage later.
- Reduced-form evidence: studies that measure the effect of one event (like war exposure) on one outcome, without modeling the full mechanism.
- Calibration/replication: setting a model's parameters so its outputs match real historical patterns. · level: research-level

<details><summary>Original abstract</summary>

It is hard to think of shocks more consequential in the long run than major interstate wars. Yet, while past research has documented reduced-form effects of war exposure on a series of specific dimensions, we lack an overall understanding of how all bits and pieces fit together. For gaining this big-picture understanding of the short- and long-run macroeconomic effects of interstate war, we build the first computational general-equilibrium framework of defensive war, allowing us to track and quantify the joint evolution of key macroeconomic and military variables during and after conflict. We identify an inter-temporal ``guns versus butter'' trade-off, which forces the government to sacrifice consumption by producing weapons in order to reduce wartime damage. Our model replicates the empirical evidence regarding aggregate dynamics during conflicts.

</details>

## Economic theory

### [Betweenness-based comparability and independence of irrelevant alternatives](https://arxiv.org/abs/2612.01319)
*Hidekazu Anno* · `econ.TH` · arXiv:2612.01319v1 · relevance 0.06

- **In one sentence**: The paper studies social welfare functions when agents compare alternatives via betweenness preferences, introducing a one-sided comparability condition that implies Arrow's independence of irrelevant alternatives and connecting it to strategy-proofness and Wilson's characterization.
- **In plain words**: This paper is about how a group can combine the preferences of its members into one group ranking when each member's preferences are of a particular kind, called betweenness. The authors propose a new condition, "one-sided comparability," and show that it by itself guarantees a well-known fairness property from social choice theory: whether the group ranks two options does not depend on unrelated options. They also work out which group decision rules satisfy this condition together with other requirements.
- **Why it matters**: Arrow's independence of irrelevant alternatives is a central property in social choice, so showing that a weaker-looking comparability condition is enough to imply it, and relating it to strategy-proofness, clarifies how these properties fit together. The text does not discuss applications, so its wider significance beyond this theoretical setting is unclear.
- **Background needed**: - Social welfare function: a rule that turns individual rankings of options into one group ranking.
- Arrow's independence of irrelevant alternatives (IIA): the group's ranking of two options should depend only on individuals' rankings of those two, not on other options.
- Betweenness preferences (Grandmont, 1978): a way of comparing sets of options (lotteries) where a mix of two options is ranked between them, rather than assuming the standard expected-utility form.
- Comparability: a condition on whether preferences over options can be compared at all.
- Strategy-proofness: no agent gains by misreporting their true preferences.
- Non-imposition: every ranking of options is achievable by some profile of individual preferences.
- Dictatorial / null rules: a dictatorial rule follows one fixed agent's preferences; a null rule ignores preferences altogether.
- Wilson's theorem: a classic result characterizing social welfare functions that satisfy IIA with non-imposition. · level: research-level

<details><summary>Original abstract</summary>

We study preference aggregation when agents compare social preferences using betweenness (Grandmont, 1978). We introduce a new comparability condition, one-sided comparability, and show that it alone implies Arrow's independence of irrelevant alternatives. Building on Wilson's theorem, we characterize social welfare functions satisfying one-sided comparability and non-imposition. We further establish that a social welfare function satisfies strong strategy-proofness and non-imposition if and only if it is strongly dictatorial or null. Consequently, under non-imposition, one-sided comparability is equivalent to independence of irrelevant alternatives on the strict preference domain and to strong strategy-proofness on the weak preference domain.

</details>

### [Betweenness-based comparability and dictatorship: Two-agent case](https://arxiv.org/abs/2612.01355)
*Hidekazu Anno* · `econ.TH` · arXiv:2612.01355v1 · relevance 0.05

- **In one sentence**: In the two-agent case, the paper shows that a comparability condition on betweenness-based social preferences, together with unanimity, implies that one agent must be a dictator.
- **In plain words**: This paper asks how a group of people with different rankings of options can combine them into one group ranking. It studies a setting where each person's comparison of rankings follows a "betweenness" rule, meaning one ranking lies between two others. The main result is that, with only two people, a comparability requirement plus unanimity forces the group ranking to follow just one person's view.
- **Why it matters**: Results of this kind, where a fairness-style requirement collapses into dictatorship, mark the limits of what democratic-style aggregation can achieve. The text does not say how far the result extends beyond two agents, so its wider reach is unclear.
- **Background needed**: - Social ordering: a complete ranking of options chosen to represent a group.
- Unanimity: if everyone strictly prefers one option, the group must too.
- Dictatorship: the group ranking always matches one specific person's ranking.
- Betweenness (Grandmont, 1978): a relation where one option is "between" two others in a preference ordering, used here to compare social orderings.
- Comparability: a condition requiring that the relevant orderings can be compared under the stated rule.
- Arrow-style impossibility results: a family of theorems showing that reasonable aggregation rules often force dictatorship. · level: research-level

<details><summary>Original abstract</summary>

We study preference aggregation when agents compare social orderings based on betweenness (Grandmont, 1978). Our main theorem establishes that a comparability condition combined with unanimity implies dictatorship when the number of agents is two.

</details>

## Game theory and algorithmic economics

### [Strategyproof Mechanisms Without Money for 2-Exchange Systems](https://arxiv.org/abs/2612.01278)
*Javier Cembrano, Max Klimm, Martin Knaack et al.* · `cs.GT` · arXiv:2612.01278v1 · relevance 0.12

- **In one sentence**: The paper gives a 6.018-approximate strategyproof (no-money) mechanism for independence systems defined by 2-exchange systems, extending a logarithmic guarantee for matchings and improving bounds for generalized assignment and unit-weight matching.
- **In plain words**: The paper studies how to pick a good set of items when each item is owned by a self-interested agent who may hide some of their items to gain. The mechanism gets no payments; it only chooses which reported items to select. The authors show a selection rule that always gets at least a fixed fraction (about 1/6.018) of the best possible total weight for a broad class of allowed-selection rules, and it is designed so hiding items never helps an agent.
- **Why it matters**: Settings where agents can hide resources and no money changes hands, such as matching jobs to machines or pairing participants, are a central concern in algorithmic economics. The work sharpens known trade-offs, including a separation between deterministic and randomized mechanisms for two agents, but the text alone does not show its practical impact.
- **Background needed**: - Mechanism design: rules for collecting reports from self-interested agents and choosing an outcome.
- Strategyproof: no agent can gain by misreporting, here by withholding items.
- No money: payments are not used; the rule relies only on the choice itself.
- Approximation ratio: the mechanism's result compared with the best possible; a 6.018-approximation gets at least about 1/6.018 of optimum.
- Independence system: a family of sets that are allowed to be chosen together; matroids and matchings are examples.
- Matching: pairing items or nodes in a graph with no overlaps; b-matchings allow multiple slots per node.
- Generalized assignment: assigning jobs to machines with capacity limits.
- Randomized vs deterministic mechanisms: whether the rule may use random coins. · level: research-level

<details><summary>Original abstract</summary>

We study a mechanism design problem in which a ground set of items $E$ is distributed among self-interested agents. The existence of an item is private information of the agent owning it. A mechanism takes as input a set of reported items together with their intrinsic weights and returns a feasible set of items. A mechanism is strategyproof if no agent can increase the total weight of their items in the solution by withholding a subset of their items from the mechanism. It is $\alpha$-approximate if the total weight of items selected is at least a $1/\alpha$-fraction of the total weight of an optimal solution. Our main result is a $6.018$-approximate strategyproof mechanism for feasibility constraints defined by a $2$-exchange system. This class of independence systems is defined by a combinatorial exchange condition and includes, for example, $b$-matchings in general graphs, intersections of strongly base-orderable matroids, and unit interval scheduling. This constant-factor approximation generalizes and improves over a logarithmic approximation for matchings. We also obtain a strategyproof mechanism with logarithmic approximation for generalized assignment instances, where items represent compatibilities between jobs and machines. While prior work focused on the special case in which each agent controls a single job, we provide the first logarithmic approximation guarantee for the general setting in which agents may control multiple jobs. We finally provide improved approximation guarantees for matching instances with unit weights, beating the $2$-approximation given by a simple greedy mechanism for any finite number of agents and showing a strict separation between deterministic and randomized mechanisms for the case of two agents.

</details>

### [When Your Signal Matters to a Rival: Truthful Auctions with Interdependent Values](https://arxiv.org/abs/2612.01633)
*Michal Feldman* · `cs.GT` · arXiv:2612.01633v1 · relevance 0.08

- **In one sentence**: The paper gives tight approximation factors for welfare in truthful single-item auctions with interdependent values, under submodularity over signals, c-single crossing, and a graph-based dependency model, and improves guarantees for several other valuation classes.
- **In plain words**: This paper studies how to sell one item to several bidders when each bidder's sense of the item's worth depends partly on what others privately know. The goal is an auction where bidders have no reason to lie and the total value delivered to society is close to the best possible. The authors pin down exact best-possible guarantees for several classes of such valuations and improve the guarantees for others.
- **Why it matters**: Auction design under interdependent values is a long-studied problem, and the text says the best truthful guarantee was unknown even for some basic valuation classes, so closing those gaps is the main contribution. The text does not discuss practical applications, so its relevance beyond theory is unclear to me.
- **Background needed**: - Single-item auction: one object sold to one of n bidders.
- Interdependent values: a bidder's worth for the item can depend on other bidders' private information (signals), not only her own.
- Truthful mechanism: a rule set so that bidders gain nothing by misreporting what they know.
- Welfare approximation factor: how close the auction's total value comes to the best possible outcome, as a multiplier (smaller is better; 1 is perfect).
- Universally truthful: truthful even when the mechanism uses internal randomness; deterministic means no randomness.
- Submodularity over signals (SOS) and c-single crossing: mathematical conditions on how values change as signals change, limiting how complex the dependencies can be.
- Fractional chromatic number: a graph measure of how many "colours" are needed to label vertices so that linked vertices differ, allowing fractional sharing of colours. · level: research-level

<details><summary>Original abstract</summary>

We study welfare approximation in one of the most basic auction settings, where a single item is sold to one of $n$ bidders. Values are {\em interdependent}, so one bidder's signal can affect a rival's value. Despite extensive work on this problem, the best approximation factor achievable by truthful mechanisms has remained unknown even for some basic valuation classes. We establish tight factors for several of these classes and improve the known guarantees for others. Under submodularity over signals (SOS), we prove that the tight approximation factor for universally truthful mechanisms is $3$, closing the gap between the previous lower bound of $2$ and upper bound of $4$. When valuations also satisfy $c$-single crossing, we give a \emph{deterministic} truthful mechanism that achieves a $c$-approximation, matching the known lower bound for deterministic mechanisms. Under $c$-single crossing alone, we give two universally-truthful mechanisms. For each fixed $c>1$, the first improves the dependence on $n$ from $O_c(\sqrt{n})$ to $O_c(\log n)$ for arbitrary finite signal spaces. The second removes the dependence on $n$ altogether: its approximation factor depends only on $c$ and the maximum number of signal levels per bidder. Finally, when each bidder's value depends on her own signal and on at most one rival's signal, we show that the tight universally-truthful approximation factor equals the fractional chromatic number of the dependency graph. This characterization requires neither SOS nor single crossing.

</details>

## Mathematical finance

### [Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry](https://arxiv.org/abs/2612.01061)
*Xiaoyu Li, Zhizhou Sha, Shuozhe Li* · `math.ST` · arXiv:2612.01061v1 · relevance 0.04

- **In one sentence**: The paper studies uniform estimation of portfolio fourth moments across all weight vectors under sign-symmetry assumptions in a chosen orthogonal basis, giving relative-error rates, matching lower bounds, and a factor-model extension tied to the eigenbasis of a covariance estimate.
- **In plain words**: The paper asks how well one can estimate the "fourth moment" of a portfolio, a measure of how much extreme swings tend to occur together, for every possible mix of assets at once, using a limited number of daily return observations. The authors show that if the returns have a certain symmetry in a suitable coordinate system, the problem reduces to estimating a set of simpler matrix entries, which can be done in polynomial time. They also derive matching lower bounds on the achievable accuracy and test the method on 49 daily industry portfolios.
- **Why it matters**: Portfolio risk models often need fourth-moment (co-kurtosis) information, which is hard to estimate when the number of assets is large relative to the sample size. The paper's relative-error rate and its link to effective rank may be useful for thinking about when such estimates are reliable, though the practical gains on real data are described as modest at moderate sample sizes.
- **Background needed**: - Portfolio weights: the fraction of money put in each asset; a portfolio's return is a weighted sum of asset returns.
- Fourth moment: the average of the portfolio return raised to the fourth power; it captures tail risk and extreme days.
- Co-kurtosis tensor: the multi-way table of fourth-moment relationships among all asset pairs and quadruples; large and costly to estimate.
- Minimax rate: the best accuracy any estimator can guarantee in the worst case, and lower bounds show it cannot be beaten.
- Sign symmetry in a basis: the distribution looks the same when signs of coordinates are flipped, in a chosen set of directions.
- Orthogonal basis / eigenbasis: a set of mutually perpendicular directions, such as those given by principal components of a covariance matrix.
- Median-of-means: a robust averaging method that resists heavy-tailed outliers.
- Factor model: returns driven by a few common factors plus noise; eigengap is the gap between the largest eigenvalues that separates factor directions from the rest.
- Effective rank: a measure of how many directions meaningfully contribute to variation. · level: research-level

<details><summary>Original abstract</summary>

We study uniform estimation of the portfolio fourth moment $m_4(w) = \mathbb{E}\langle w,x\rangle^4$ over weights $w\in\mathbb{R}^n$ of $n$ assets from $T$ i.i.d. observations. Without structure, the minimax rate $\sqrt{n/T}$ is attained only by exponential-time estimators, the sample cokurtosis tensor needs $T$ of order $n^2$ (sub-Gaussian case), and no polynomial-time procedure is known to succeed when $T$ is of order $n$. Motivated by even-core estimators, we analyze laws sign-symmetric in an orthogonal basis. In a known basis, normalizing $m_4(w)$ by the squared variance gives a quadratic form on the probability simplex, reducing uniform tensor control to entrywise matrix control: an $O(n^2T)$ median-of-means estimator attains uniform relative error $\sqrt{\mu\log n/T}$ under eighth moments bounded by $\mu$, matched by minimax lower bounds in $(n,T)$ for fixed $\mu$ and jointly in $(n,\mu,T)$ for $T\ge\mu\log n$. For an eigenbasis of an independent covariance estimate $\widehat{\Sigma}$ in a factor model with $r$ sign-symmetric factors and a rotation-invariant bulk, only the $r$ factor directions matter, adding error $\sqrt{\mu_* r}\|\widehat{\Sigma}-\Sigma\|_{\mathrm{op}}/g$ on the scale $\|\Sigma\|_{\mathrm{op}}^2\|w\|^4$ ($g$ the eigengap). A one-factor Gaussian lower bound of order $\sqrt{n\sigma^2/(\theta T)}$ (for $T$ above a threshold of order $n\sigma^2\theta/g^2$) links the rate to effective rank. We also derive the exact expectation of the HOSVD Gram matrix. Simulations confirm the contrast between relative and absolute scales and the bias floor without bulk rotation invariance, while studies on 49 daily industry portfolios show how non-stationarity and extreme-day concentration keep Gaussian and elliptical baselines competitive at moderate $T$.

</details>

### [A Note on Geometric Spot Response and Smile Transport](https://arxiv.org/abs/2612.01555)
*Tatsuki Nakajima* · `q-fin.MF` · arXiv:2612.01555v1 · relevance 0.03

- **In one sentence**: The paper gives a geometric reading of the short-maturity spot response of the implied-volatility smile for Markov diffusions, and uses a Hamilton–Jacobi relation in translation-invariant one-factor stochastic-volatility models to relate the smile's leading transport coefficients to the least action and the Gaussian curvature of the diffusion metric.
- **In plain words**: Option prices imply a "smile": the volatility needed to match market prices varies with strike. This note studies how that smile shifts when the underlying asset's price moves, for short-dated options, and describes that shift as movement along a geometric direction tied to the model. For one common family of stochastic-volatility models, it shows how the first terms of this shift are constrained, and how the first non-universal term can be written using the curvature of the model's geometry.
- **Why it matters**: It offers a geometric language for a known static-versus-dynamic restriction on smile behaviour in one-factor models, which may help organise model comparisons. The text does not show practical consequences beyond this reformulation, and its claims are limited to the stated model class.
- **Background needed**: - Implied volatility: the volatility that makes a model option price match the market price; its plot against strike is the "smile" or "skew".
- Short-maturity regime: the asymptotic behaviour as time to expiry goes to zero.
- Stochastic volatility: models where volatility is itself random and follows its own process.
- Diffusion and Markov process: a continuously moving random process whose future depends only on its present state.
- Quadratic covariation: a measure of how two random processes jointly fluctuate, used here to define the spot response.
- Hamilton–Jacobi equation: a nonlinear partial differential equation from optimal control and geometry; here it links the smile's transport to a least-action quantity.
- Gaussian curvature: a measure of how a surface bends, here applied to the metric induced by the diffusion.
- Skew-stickiness ratio: a standard summary of how the smile moves when the spot price changes. · level: research-level

<details><summary>Original abstract</summary>

We study the spot response of the implied-volatility smile in the short-maturity regime and relate it to the geometry of the underlying diffusion. A spot response defined through quadratic covariation admits a geometric interpretation, for Markov diffusions, as a directional derivative along the metric normal to log-forward level sets. Applying this response to short-maturity implied volatility defines a model-induced smile transport field. For a translation-invariant one-factor stochastic-volatility (1FSV) model, the Hamilton--Jacobi relation constrains the leading finite-moneyness transport in terms of the least action and its strike derivative. Its at-the-money expansion recovers the known universal short-maturity skew-stickiness ratio and shows that the first non-universal transport coefficient can be expressed using Gaussian curvature of the diffusion metric. The resulting framework provides a geometric reformulation of the known static--dynamic restriction in 1FSV models, linking quadratic-covariation response to short-time diffusion geometry.

</details>

## Financial markets

### [Augmenting LSTM performance on financial time series forecasting via architecture search](https://arxiv.org/abs/2612.01811)
*Gianluca Peri, Francesco D'Angelo, Andrea Nocentini et al.* · `cs.LG` · arXiv:2612.01811v1 · relevance 0.27

- **In one sentence**: The paper argues that neural architecture search applied to LSTM networks can match the performance of hand-designed, domain-specific models (such as DeepLOB) on financial limit-order-book forecasting, and evaluates this with classification-with-rejection.
- **In plain words**: The paper looks at predicting short-term price moves in financial markets from order-book data, the lists of buy and sell offers traders post. Instead of building a custom network for each data format, the authors use an automated search to design a general-purpose type of network (an LSTM, a common model for sequences). They report that this approach works across different kinds of order-book data with only minor losses in accuracy compared with specialised models.
- **Why it matters**: If a single automatically designed model can handle many kinds of market data without hand-tuning, that could lower the effort needed to build forecasting tools. The text does not give enough detail to judge how large the gains or losses are, so its practical value remains unclear.
- **Background needed**: - Time series forecasting: predicting future values from a sequence of past values.
- Limit order book (LOB): the live record of outstanding buy and sell offers at each price level; "top-of-the-book" means only the best prices.
- LSTM (Long Short-Term Memory): a neural network type designed to learn patterns across long sequences.
- Neural Architecture Search (NAS): automated methods that try many network designs and keep the best one.
- Inductive bias: built-in assumptions in a model's structure that suit a certain kind of data; "ad hoc" architectures are tailored to one problem.
- DeepLOB: an existing, specialised deep network for order-book prediction, used here as a reference point.
- Classification with rejection: the model may decline to make a prediction when unsure, and performance is judged with that option included. · level: research-level

<details><summary>Original abstract</summary>

Modern machine learning models for financial time series forecasting, e.g. DeepLOB, leverage ad hoc architectures, characterized by strong inductive biases, to achieve state-of-the-art performance. We show that the architectural tailoring can be avoided, with minimal performance losses, by deploying appropriate NAS (Neural Architecture Search) techniques on LSTM (Long Short-Term Memory) models. The result of this novel paradigm is a machine learning framework capable of working on diverse kinds of financial time series data (e.g. top-of-the-book data, full LOB, etc.) without any adjustments. Furthermore, our benchmarking efforts employ the lens of classification-with-rejection, that to the best of the authors' knowledge has not been used before in this context, despite its relevance for it.

</details>

### [Exposure of Virtual Asset Service Providers to Quantum Cryptanalysis: A Comparative Analysis with the Banking System and Public Blockchains in Brazil and the United](https://arxiv.org/abs/2612.02245)
*Luciano Juvinski* · `cs.CR` · arXiv:2612.02245v1 · relevance 0.06

- **In one sentence**: A comparative policy paper arguing that virtual asset service providers in Brazil and the US resemble banks more than public blockchains in their exposure to quantum cryptanalysis, based on key-exposure estimates for Bitcoin, Ethereum, and Solana and case studies of several named firms.
- **In plain words**: The paper looks at how future quantum computers could break the cryptographic locks that protect digital assets. It compares crypto exchanges and custodians in Brazil and the US with traditional banks and with public blockchains such as Bitcoin, Ethereum and Solana. The authors conclude that the main leftover risk sits in native crypto assets held in custody, which will be updated on each network's own upgrade schedule, while tokenized assets with off-chain ownership records could be reconciled even after a severe event.
- **Why it matters**: Quantum threats to public-key cryptography are a growing concern for anyone holding digital assets, and the paper suggests that who controls the keys changes how exposed an asset is. It may interest readers in financial regulation and custody, though the text alone does not show how regulators or firms have responded to its proposals.
- **Background needed**: - Public-key cryptography: a pair of keys (private and public) used to prove ownership and authorize transfers; the private key must stay secret.
- Quantum cryptanalysis: attempts to break such codes using future quantum computers, which could derive private keys from public information.
- Public blockchain: an open ledger (e.g., Bitcoin, Ethereum, Solana) maintained by many independent participants, where keys and balances are visible.
- VASP (virtual asset service provider): a company that holds, exchanges or moves crypto assets for clients, somewhat like a bank for digital assets.
- Custody: a firm holding keys or assets on behalf of clients.
- Tokenized assets: traditional assets (such as securities) represented as digital tokens, with ownership also recorded off-chain.
- Prudential supervision: regulatory oversight of financial firms' safety and soundness.
- Migration/upgrade: moving assets to new, quantum-resistant cryptography, which requires coordinated protocol or user action. · level: intermediate

<details><summary>Original abstract</summary>

This paper examines the risk that quantum computing poses to public-key cryptography from the perspective of virtual asset service providers, or VASPs, in Brazil and the United States. It argues that, in the face of this risk, these providers have more in common with banks than with the public blockchains where their assets live. Like banks, they operate under prudential supervision, concentrate the migration decision in a single organization, protect keys in their own infrastructure, and can migrate all client assets in a coordinated way. Public blockchains, on the other hand, expose keys permanently and depend on distributed governance and on the individual action of millions of users. The paper compares the three exposure profiles, gathers recent estimates of exposed keys in Bitcoin, Ethereum, and Solana, and analyzes cases such as Anchorage Digital, DTCC, Nuclea, Parfin, and Liqi. It finds that the remaining exposure is concentrated in native crypto assets held in custody, which follow the upgrade schedule of each protocol, while tokenized assets with off-chain ownership records can be reconciled even after a severe event.

</details>

## Signal processing

### [Steering a Hive: Scale-Free Beamforming for Very Large Antenna Arrays](https://arxiv.org/abs/2612.00290)
*Raghu Mudumbai, Bradley Hamilton, Soura Dasgupta* · `eess.SP` · arXiv:2612.00290v1 · relevance 0.18

- **In one sentence**: A distributed, scale-free scheme in which a very large antenna array adaptively learns zero-forcing beamforming weights from only aggregate feedback from the array processor, with no prior channel knowledge.
- **In plain words**: Large groups of antennas can focus on a wanted radio signal and ignore interference, but the central computer that combines their signals becomes a bottleneck as the group grows. This paper proposes a design where each antenna works on its own and the central processor only sees summary information for the whole array, never the raw signals from individual antennas. The authors show, with an iterative algorithm, that the antennas can learn the right combining weights this way using only a small amount of feedback.
- **Why it matters**: As arrays grow, the cost of computing and moving data at a central point rises, so a design whose processing does not depend on array size could matter for very large systems. The text does not show how it performs against classical methods or in real hardware, so its practical significance is uncertain.
- **Background needed**: - Beamforming: combining signals from many antennas so they add up constructively in the direction of a desired signal.
- Antenna array: a set of antennas whose signals are processed together; larger arrays can gain more signal strength.
- Zero-forcing: a beamforming approach that chooses weights to cancel interference from other sources.
- Channel knowledge: information about how the radio signal travels from source to antenna; the method here does not need it in advance.
- Distributed processing: each element computes locally, rather than one central unit handling all the raw data.
- Scale-free: the amount of communication and computation per element and at the center does not grow with the number of elements. · level: research-level

<details><summary>Original abstract</summary>

We consider the general problem of a very large antenna array that seeks to detect a desired signal by optimally combining the signals received by each array element at an array processor without prior channel knowledge. While large arrays can deliver proportionally large beamforming gains, the array size is limited in practice by computational and bandwidth requirements that grow with the number of elements with classical array processing techniques. We propose a novel method to overcome this bottleneck that imposes a constraint that the array must always function as a hive collective. Specifically, we require that the array processor can only access aggregate information from the array as a whole and has no access to the raw received signals or other local information at individual array nodes. Likewise, all information from the array processor must be addressed to the array as a whole and be independent of the array size. Thus individual array nodes are rendered entirely invisible to each other and to the array processor. This ensures that all processing in the array is completely scale-free. We demonstrate this concept with an iterative optimization algorithm that allows the array elements to adaptively learn the optimal zero-forcing beamforming weights in a distributed fashion guided by a small amount of feedback from the array processor without requiring any prior channel knowledge.

</details>

### [Blind Equalization for Underwater Acoustic Channels Using Bernoulli Sparse Variational Autoencoders](https://arxiv.org/abs/2612.00882)
*Kaixuan Cong, Jun Tao, Yulin Wang* · `cs.LG` · arXiv:2612.00882v1 · relevance 0.10

- **In one sentence**: The paper proposes a Bernoulli sparse variational autoencoder (BS-VAE) equalizer for blind equalization of underwater acoustic channels, using a closed-form sparsity term in the training objective and reporting better results than CMA and existing VAE equalizers.
- **In plain words**: Underwater sound is a poor way to send data: echoes and distortion smear signals, especially when the noise is high. This paper tries to undo that smearing without sending known training signals, using a neural-network model that assumes the underwater channel is "sparse," meaning only a few of its paths really matter. The authors report that their method beat a classic baseline (the constant modulus algorithm) and earlier neural versions in their experiments.
- **Why it matters**: Underwater communication matters for ocean monitoring and submarine networks, where pilot signals are costly and channels are hard to model. The text does not give the size of the gains or the test conditions, so the strength of the result is hard to judge from this abstract alone.
- **Background needed**: - Equalizer: a filter at the receiver that cancels distortion introduced by the channel.
- Blind equalization: equalizing without known reference symbols sent for calibration.
- Underwater acoustic (UWA) channel: sound-based link in water, with strong multipath echoes and low signal-to-noise ratio.
- Sparse channel: most of the possible echo delays carry no energy; only a few do.
- Variational autoencoder (VAE): a neural network that learns a compressed probabilistic model of data and is trained by maximizing an evidence lower bound (ELBO).
- Bernoulli variable: a yes/no switch, here indicating whether each channel path is active.
- Constant modulus algorithm (CMA): a classic blind equalizer that exploits the fact that transmitted symbols have constant amplitude. · level: research-level

<details><summary>Original abstract</summary>

Blind equalization for underwater acoustic (UWA) communications remains challenging in highly dispersive and low signal-to-noise ratio (SNR) channels. Motivated by the success of variational autoencoder (VAE) blind equalization in wireless communications, we propose a VAE equalizer tailored for UWA communications. It makes use of the sparse property of UWA channels by introducing Bernoulli-distributed channel-support variables into the physical generative model, and is named the Bernoulli sparse variational autoencoder (BS-VAE) equalizer. An analytically tractable evidence lower bound (ELBO) with a closed-form sparsity regularization term, is derived. It was employed to drive the training of the equalizer. Pool experimental results showed the proposed BS-VAE equalizer consistently outperforms conventional constant modulus algorithm (CMA) and existing VAE blind equalizers.

</details>

## Audio and speech

### [Speaker Separation via Audio Language Modeling](https://arxiv.org/abs/2612.01470)
*Luca A. Lanzend\"orfer, Constantin Pinkl, Florian Gr\"otschla et al.* · `cs.SD` · arXiv:2612.01470v1 · relevance 0.16

- **In one sentence**: LlaSep applies a causal language model over discrete audio codec tokens to generate separate per-speaker token streams from a mixed-speech recording, conditioned on the mixture and pretrained speech-encoder features, and reports competitive separation and diarization on LibriCSS and CallHome.
- **In plain words**: When several people talk at once, a recording becomes a tangle of overlapping voices, and the task is to pull apart who said what. This paper proposes LlaSep, which treats the job like text generation: the mixed audio is converted into a sequence of compact digital "audio tokens," and a language model writes out a separate token stream for each speaker. The authors report that it performs competitively on separation and speaker-labeling tests and produces noticeably higher audio quality than earlier methods.
- **Why it matters**: It suggests that the same kind of sequence modeling behind modern chatbots could be used for audio tasks like separating overlapping speech, rather than relying on specialized signal-processing parts. The text does not show how far this generalizes beyond the two benchmarks it reports, so its broader value remains an open question.
- **Background needed**: - Speaker separation: splitting a mixed recording into one clean audio track per speaker.
- Diarization: working out who spoke when, without necessarily separating the audio.
- Audio tokens (codec tokens): short discrete codes that compress audio into a sequence of symbols, similar to words for sound.
- Causal language model: a model that generates a sequence one step at a time, each step depending only on earlier steps.
- Supervised fine-tuning: further training on example inputs paired with correct outputs.
- Spectral representations: the older approach of describing audio as continuous frequency-based values.
- LibriCSS and CallHome: standard benchmark datasets for overlapping-speech and phone-call speech. · level: research-level

<details><summary>Original abstract</summary>

We propose LlaSep, an autoregressive approach for speaker separation. LlaSep uses discrete audio tokens with a causal language model to generatively separate mixed speech signals. Unlike existing methods that rely on continuous spectral representations and task-specific components our system operates entirely in the discrete token domain. LlaSep generates per-speaker codec token streams in a single decoding pass, conditioned on the tokenized mixture and semantic features from a pretrained speech encoder. LlaSep is trained via supervised fine-tuning on ground-truth speaker tokens from a large-scale synthetic multilingual conversation dataset spanning seven languages and 15k hours. Evaluation on LibriCSS and CallHome demonstrates competitive separation and diarization performance and substantially higher audio quality compared to previous baselines, demonstrating that token-level language modeling is a viable paradigm for multi-speaker speech processing.

</details>

### [UTMOST: A Multi-Task Model for Assessing Emotional Speech Synthesis](https://arxiv.org/abs/2612.00824)
*Joonyong Park, Hounsu Kim, Yoonjeong Park et al.* · `cs.SD` · arXiv:2612.00824v1 · relevance 0.13

- **In one sentence**: UTMOST is a single multi-task predictor that scores emotional text-to-speech samples for overall quality (qMOS), emotion similarity to an intended emotion (eMOS), valence, arousal, dominance, and perceived emotion category, consolidating a VoiceMOS Challenge 2026 Track 2 system.
- **In plain words**: Researchers building computer voices that sound emotional need to know two things about each clip: whether it sounds good, and whether it conveys the emotion it was meant to. People usually answer these questions through listening tests, which are slow and costly. This paper presents UTMOST, one model that predicts both kinds of listener ratings, plus the emotional dimensions and emotion label a listener would hear, from a single recording.
- **Why it matters**: Automatic predictors have mostly covered sound quality, so a tool that also estimates how well a synthetic voice conveys emotion could make evaluation of emotional speech cheaper and faster. The text reports competitive results against baselines and public predictors, but the evidence comes from a challenge setting and the authors' own comparisons, so its wider usefulness is not yet established.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- MOS (Mean Opinion Score): an average listener rating, usually on a 1 to 5 scale; "qMOS" is the quality rating and "eMOS" is the rating of how well the emotion matches the intended one.
- Automatic MOS predictors: models trained to imitate human ratings without new listening tests.
- Valence, arousal, dominance: standard psychology dimensions describing emotion (pleasant versus unpleasant, calm versus excited, and feeling in control versus not).
- Multi-task model: one network trained to predict several related targets at once.
- VoiceMOS Challenge: a community competition benchmarking automatic speech quality prediction.
- emotion2vec+: a pretrained model for emotion in speech, used here as a comparison.
- Rank correlation: a measure of how well predicted orderings match human orderings. · level: research-level

<details><summary>Original abstract</summary>

Subjective evaluation of emotional speech synthesis rates two properties of each sample: its quality and how well it conveys the intended emotion. However, no automatic predictor has covered the second property. This paper presents UTMOST, a single model that returns quality MOS (qMOS), emotion-similarity MOS (eMOS), valence, arousal, dominance, and the perceived emotion category of the input speech. The UTMOST model originates from our T02 system for Track 2 of the VoiceMOS Challenge 2026, which achieved the highest utterance-level rank correlation among submitted systems for both required metrics, qMOS and eMOS. UTMOST consolidates this multi-model system into one model trained on the full training set, with comparable predictive performance. UTMOST outperforms the official qMOS baseline on the challenge evaluation set and five public MOS predictors on the development set, while remaining competitive on general English and Spanish TTS corpora. On the challenge evaluation set, it also outperforms emotion2vec+ in perceived-emotion classification and predicts listener-rated emotion similarity more accurately than an emotion2vec+-based category-probability proxy. We release UTMOST and the T02 system at https://github.com/sarulab-speech/UTMOST.

</details>

## Control systems

### [Robust and Nonsmooth Control Barrier Functions Based on Captivity-Escape Games](https://arxiv.org/abs/2612.00793)
*Manuel Hess, Janne Bosch, Christopher Bohn et al.* · `eess.SY` · arXiv:2612.00793v1 · relevance 0.21

- **In one sentence**: The paper builds nonsmooth control barrier functions from captivity-escape differential games to certify robust control invariance for constraint sets with nonsmooth boundaries, and pairs them with an optimal-decay CBF-QP for runtime safety filtering.
- **In plain words**: Engineers often need a controlled system, such as a robot or vehicle, to stay inside a safe region even when disturbances push it around. The paper addresses safe regions whose edges are not smooth, which existing safety methods handle poorly. The authors construct a barrier function for such a region from a game-theoretic computation, and add a real-time safety filter that adjusts how fast the barrier can change so the controller stays feasible.
- **Why it matters**: Existing smooth barrier functions can be conservative, meaning they certify only smaller safe sets than are truly achievable, so a nonsmooth formulation could recover more of the maximal safe set. The text does not report the size of this gain, so its practical importance rests on the numerical example, which is only described briefly.
- **Background needed**: - Control invariant set: a region from which a system can be kept forever once it starts inside.
- Robust version: the guarantee holds even under unknown bounded disturbances.
- Control barrier function (CBF): a scalar function whose sign separates safe from unsafe states; enforcing a decay condition keeps the system safe.
- CBF-QP: a small optimization solved at each instant that modifies the controller minimally to satisfy the barrier condition.
- Differential game: a two-player model where a controller and a disturbance compete; a "game of kind" asks whether a state is winning, a "game of degree" asks by how much.
- Value function: the game's payoff as a function of the starting state; here it serves as the barrier.
- Nonsmooth: the boundary has corners or kinks, so ordinary derivatives do not exist everywhere. · level: research-level

<details><summary>Original abstract</summary>

This paper presents a method for constructing control barrier functions (CBFs) that ensure robust control invariance for sets with potentially nonsmooth boundaries. In general, the maximal robust control invariant set of constrained systems exhibits a nonsmooth boundary. However, existing approaches rely on smooth CBFs, which induce conservatism, as invariance can only be ensured for subsets with smooth boundaries. This motivates the use of nonsmooth CBFs that have the potential to capture the maximal robust control invariant set. Therefore, we complement an existing method for constructing robust control invariant sets through a captivity-escape differential game of kind to provide a CBF representation of the resulting set. To enable runtime intervention for safety-critical control, we employ an optimal-decay CBF-quadratic program (QP). The optimal-decay CBF-QP determines an admissible rate of change of the barrier function along the system dynamics online, thereby ensuring feasibility of the optimization problem without compromising invariance. In addition, we propose a CBF construction method that uses nested invariant sets obtained via the game of kind. We show that the resulting barrier function coincides with the value function of the related game of degree under given assumptions. We demonstrate the proposed construction methods in a numerical example and illustrate the effectiveness of the runtime intervention.

</details>

### [Recovery-Aware Energy-Limiting Control Barrier Functions for Input-Constrained Quadrotors](https://arxiv.org/abs/2612.00945)
*WangYang Liu, Shuling Wang* · `eess.SY` · arXiv:2612.00945v1 · relevance 0.15

- **In one sentence**: Proposes Budget-CBLF, a two-stage quadratic-program safety filter for input-constrained quadrotors that adds a recovery-aware energy-limiting control barrier function above a lateral control-barrier-Lyapunov function and a vertical high-order CBF, and reports software-in-the-loop comparisons under wind fields.
- **In plain words**: The paper looks at how a small drone can keep away from obstacles and stay at a safe height when it is already close to its maximum motor thrust and turning speed, for example in gusty wind. The authors add a "budget" rule that limits how much tilting and spinning effort the drone uses, temporarily allows more effort during urgent recovery moves, and then gradually lowers the allowance again. In simulation tests with the PX4/AirSim flight stack, the reported results include shorter time in unsafe boundary zones and less motor saturation than several baselines.
- **Why it matters**: Drones often need to brake hard near obstacles, and doing so can push motors to their limits and leave no spare lift, so a method that trades these demands explicitly may matter for safe autonomous flight. The reported gains come from software-in-the-loop simulation only, with no flight hardware results in the text, so their practical strength is not yet established.
- **Background needed**: - Quadrotor: a drone with four rotors whose thrust and tilt are set by motor commands.
- Control barrier function (CBF): a mathematical "safety fence" that a controller must keep the system inside; a safety filter modifies commands only when needed to respect it.
- Control-barrier-Lyapunov function (CBLF) and high-order CBF: variants of the safety fence that handle stability and systems where safety depends on higher derivatives, such as acceleration.
- Quadratic program (QP): a small optimization problem solved at each control step to find the closest safe command.
- Actuator saturation: when a motor is already at its maximum, it cannot respond to further commands.
- Software-in-the-loop (SITL): testing the autopilot software in simulation rather than on a real aircraft.
- PWM: pulse-width modulation, the signal that sets motor power.
- Linear programming duality: a standard optimization technique used here to derive the compatibility conditions. · level: research-level

<details><summary>Original abstract</summary>

Quadrotors near thrust and body-rate limits in corridors must maintain lateral clearance and altitude safety under crosswinds, disturbances, and actuation delays. Urgent lateral braking tilts the airframe to redirect thrust for obstacle avoidance, reducing vertical lift margin and pushing motors toward saturation. We propose Budget-CBLF, a two-stage quadratic program (QP) safety filter that layers a recovery-aware energy-limiting control barrier function (CBF) above a lateral control-barrier-Lyapunov function (CBLF) and a vertical high-order CBF (HOCBF). The energy constraint bounds attitude-and-rate energy while dynamically expanding its budget during urgent recoveries and releasing it at a controlled rate, preserving primary safety slacks. Exploiting the quadrotor's structure, we derive exact closed-form pointwise compatibility conditions via linear programming duality in at most three scalar evaluations, plus an authority-loss bound, a convex tradeoff frontier, and practical invariance and return-time guarantees under execution residuals. In PX4/AirSim software-in-the-loop (SITL) tests under Niigata wind fields, Budget-CBLF achieves 29.8% shorter boundary exposure than HOCBF and over 95% less oscillation than FxT-CBF. Compared with Base-CBLF under adversarial roll, it reduces peak lateral offset by 10.38%, vertical slack by 49.5%, and pulse-width modulation (PWM) saturation by 80.02%. These results confirm that Budget-CBLF provides stronger safety and actuator protection under disturbances.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 52 | 52 | 2 |
| Differential geometry | 43 | 43 | 2 |
| Partial differential equations | 69 | 69 | 2 |
| Harmonic analysis | 64 | 64 | 2 |
| Complex analysis | 17 | 17 | 2 |
| Operator algebras and spectral theory | 28 | 28 | 2 |
| Algebra | 47 | 47 | 2 |
| Representation theory | 37 | 37 | 2 |
| Number theory | 58 | 58 | 2 |
| Algebraic geometry | 44 | 44 | 2 |
| Topology | 48 | 48 | 2 |
| Dynamical systems | 42 | 42 | 2 |
| Combinatorics | 92 | 92 | 2 |
| Numerical analysis | 37 | 37 | 2 |
| Logic and foundations | 13 | 13 | 2 |
| Mathematical physics | 69 | 69 | 2 |
| Optimization and control | 49 | 49 | 2 |
| Statistics theory | 29 | 29 | 2 |
| Statistical methods and applications | 55 | 55 | 2 |
| AI industry news | 43 | 42 | 5 |
| Model architectures and training | 91 | 91 | 2 |
| Machine learning theory | 15 | 15 | 2 |
| Large language models | 67 | 67 | 2 |
| Computer vision | 293 | 293 | 2 |
| Reinforcement learning | 42 | 42 | 2 |
| AI safety and alignment | 68 | 68 | 2 |
| Interpretability | 11 | 11 | 2 |
| AI for mathematics | 11 | 11 | 2 |
| Robotics and embodied AI | 151 | 151 | 2 |
| Security and cryptography | 72 | 72 | 2 |
| Algorithms and complexity | 46 | 46 | 2 |
| Programming languages and formal methods | 61 | 61 | 2 |
| Systems and networking | 36 | 36 | 2 |
| Human-computer interaction | 30 | 30 | 2 |
| Information theory | 37 | 37 | 2 |
| High-energy theory and gravity | 125 | 125 | 2 |
| Statistical physics | 35 | 35 | 2 |
| Condensed matter | 73 | 73 | 2 |
| Particle physics | 86 | 86 | 2 |
| Nuclear physics | 24 | 24 | 2 |
| Quantum information and computing | 133 | 133 | 2 |
| Optics and atomic physics | 42 | 42 | 2 |
| Fluids and plasma | 38 | 38 | 2 |
| Biological physics | 8 | 8 | 2 |
| Climate, atmosphere and Earth | 15 | 15 | 2 |
| Cosmology | 38 | 38 | 2 |
| Galaxies | 48 | 48 | 2 |
| Exoplanets and planetary science | 28 | 28 | 2 |
| High-energy astrophysics | 43 | 43 | 2 |
| Stars and the Sun | 39 | 39 | 2 |
| Chemical physics | 20 | 20 | 2 |
| Materials science | 45 | 45 | 2 |
| Soft matter and polymers | 23 | 23 | 2 |
| AI for chemistry and materials | 21 | 21 | 2 |
| Biochemistry | 31 | 28 | 2 |
| Pharmacology and drug discovery | 13 | 11 | 2 |
| Computational and systems biology | 181 | 176 | 2 |
| Neuroscience | 160 | 157 | 2 |
| Genetics and genomics | 50 | 46 | 2 |
| Cell and molecular biology | 79 | 76 | 2 |
| Immunology and microbiology | 100 | 96 | 2 |
| Cancer biology | 42 | 40 | 2 |
| Ecology and evolution | 95 | 90 | 2 |
| Plant biology | 31 | 29 | 2 |
| Bioengineering and synthetic biology | 38 | 34 | 2 |
| Mathematical biology (arXiv) | 16 | 16 | 2 |
| Epidemiology | 17 | 15 | 2 |
| Infectious diseases | 7 | 5 | 2 |
| Public and global health | 18 | 16 | 2 |
| Psychiatry and neurology | 24 | 22 | 2 |
| Oncology | 4 | 4 | 1 |
| Health informatics and medical AI | 6 | 4 | 2 |
| Econometrics and applied economics | 15 | 15 | 2 |
| Economic theory | 11 | 11 | 2 |
| Game theory and algorithmic economics | 14 | 14 | 2 |
| Mathematical finance | 7 | 7 | 2 |
| Financial markets | 20 | 20 | 2 |
| Signal processing | 39 | 39 | 2 |
| Audio and speech | 23 | 23 | 2 |
| Control systems | 48 | 48 | 2 |

<!-- {% endraw %} -->
